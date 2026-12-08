# 여러 요청이 동시에 오면?

[목차](README.md) · [이전: 캐시는 어떻게 붙일까?](caching-strategies.md) · [다음: 메시지 전달에도 쓸 수 있을까?](pubsub-and-streams.md)

## 다루는 범위

Redis 명령 하나는 원자적인데, 왜 여러 명령을 묶을 때는 동시성 문제가 생기는지에서 시작한다. 명령을 묶는 두 가지 방법인 `MULTI/EXEC`와 Lua 스크립트를 비교하고, `SET NX EX` 기반 분산 락과 그 함정, Redisson의 watchdog과 `leaseTime`, 요청 수 제한(fixed window, sliding window)까지 연결한다.

## 시작한 질문

Redis는 싱글 스레드라 명령이 줄지어 실행되는데, 왜 동시성을 따로 신경 써야 할까? 여러 명령을 하나처럼 실행하려면 무엇을 쓰고, 분산 락은 어떻게 안전하게 걸고 풀까?

## 내가 이해한 내용

### 1. 명령 하나는 원자적, 여러 개는 아니다

- Redis는 명령을 하나씩 순서대로 실행한다. `INCR` 하나는 중간에 다른 명령이 끼어들 수 없다.
- 문제는 앱이 "읽고 → 판단하고 → 쓰는" 흐름을 명령 여러 개로 보낼 때다. 명령과 명령 사이에 다른 서버의 명령이 끼어든다.
- 즉 Redis 내부에 락이 필요한 게 아니라, 앱 쪽에서 여러 명령을 하나로 묶고 싶을 때 동시성을 고려해야 한다.

```
서버 A: GET stock → 1
서버 B: GET stock → 1
서버 A: DECR stock → 0
서버 B: DECR stock → -1   (재고가 음수)
```

### 2. `MULTI/EXEC`

- `MULTI` 뒤의 명령은 바로 실행되지 않고 큐에 쌓인다. 각 명령의 응답은 `QUEUED`다.
- `EXEC` 때 한 번에 실행되고, 그 사이에 다른 명령이 끼어들지 않는다.
- 중간 결과를 볼 수 없다. MULTI 안의 `GET` 결과는 `EXEC`가 끝나야 나오므로, 그 값을 보고 다음 명령을 정할 수 없다.
- 롤백이 없다. 실행 중 한 명령이 실패해도 나머지는 실행된다. 단, 명령 이름이 틀리는 등 큐에 넣을 때 실패하면 `EXEC` 전체가 취소된다.
- `DISCARD`로 큐를 버린다.
- `WATCH key`는 낙관적 락이다. `EXEC` 전에 그 키가 바뀌었으면 `EXEC`가 실패하고 앱이 다시 시도한다. JPA `@Version`과 비슷하다.
- DB의 `BEGIN/COMMIT`과 비슷하지만 롤백이 없는 트랜잭션이라고 보면 된다.

쓰는 곳은 "조건 없이 함께 실행만 되면 되는" 경우다.

| 예 | 명령 |
|---|---|
| 세션 저장과 만료 | `HSET` + `EXPIRE` |
| 좋아요와 카운트 | `SADD` + `HINCRBY` |
| 포인트 이동 | `DECRBY` + `INCRBY` |
| 여러 키를 같은 시점으로 읽기 | `GET` 여러 개 |

### 3. Lua 스크립트

- `EVAL "script" numkeys key... arg...`로 실행한다. 스크립트 안에서 `KEYS[1]`, `ARGV[1]`로 값을 받고 `redis.call()`로 명령을 부른다.
- 스크립트 전체가 원자적으로 실행된다. 중간 결과를 보고 조건 분기를 할 수 있다. 이게 `MULTI/EXEC`와의 가장 큰 차이다.
- 롤백이 없으므로 확인은 먼저, 쓰기는 마지막에 둔다.
- 실행되는 동안 다른 요청이 모두 기다리므로 짧게 쓴다. Redis 밖(DB, HTTP)은 부를 수 없다.
- Spring은 `DefaultRedisScript`로 스크립트를 등록하고 내부적으로 `EVALSHA`(스크립트 해시로 호출)를 쓴다. Redis 7부터는 Functions로 서버에 등록해 둘 수도 있다.

```lua
-- 선착순 쿠폰: 중복 확인 → 재고 확인 → 차감과 기록
if redis.call('SISMEMBER', KEYS[2], ARGV[1]) == 1 then return -1 end
if tonumber(redis.call('GET', KEYS[1]) or '0') <= 0 then return 0 end
redis.call('DECR', KEYS[1])
redis.call('SADD', KEYS[2], ARGV[1])
return 1
```

| | `MULTI/EXEC` | Lua |
|---|---|---|
| 원자성 | 있음 | 있음 |
| 중간 값으로 조건 분기 | 불가 | 가능 |
| 롤백 | 없음 | 없음 |
| 쓰는 곳 | 조건 없이 묶기 | 읽고 판단하고 쓰기 |

Redis는 빠르기 위해 롤백, 긴 트랜잭션 같은 기능은 포기하고, 대신 `WATCH`, Lua 같은 빠져나갈 길을 남겨 둔다.

### 4. 분산 락

서버가 여러 대면 JVM의 `synchronized`로는 막을 수 없어서 Redis 키를 락으로 쓴다.

```
SET lock:order:1 <UUID> NX EX 10
```

- `NX`: 키가 없을 때만 저장한다. 성공한 서버가 락을 얻는다.
- `EX 10`: 서버가 죽어도 10초 뒤 락이 풀린다.
- value에 UUID를 넣어 누가 건 락인지 표시한다.

#### 직접 만든 락의 함정

`finally { DEL lock }`으로 확인 없이 풀면 문제가 된다.

1. 서버 A가 락을 잡고(10초) 15초 걸리는 작업을 한다.
2. 10초에 락이 만료되고, 서버 B가 락을 잡고 같은 작업을 시작한다.
3. 15초에 A가 끝나고 `finally`에서 `DEL`한다. 이건 B의 락이다.
4. 서버 C도 락을 잡는다.

에러는 나지 않는다. 조용히 여러 서버가 같은 작업을 겹쳐 실행한다.

풀 때는 내 락인지 확인하고 지운다. 두 단계라 Lua로 묶는다.

```lua
if redis.call('GET', KEYS[1]) == ARGV[1] then
  return redis.call('DEL', KEYS[1])
end
return 0
```

#### Redisson

직접 만들지 않고 Redisson을 쓰면 위 문제를 처리해 준다.

- 락을 Hash에 저장하고 field에 클라이언트 ID와 스레드 ID를 넣는다. `unlock()`은 Lua로 내 락인지 확인하고 푼다. 내 락이 아니면 `IllegalMonitorStateException`이 난다.
- watchdog: `leaseTime`을 지정하지 않으면 기본 30초로 걸고, 10초마다 30초로 다시 늘린다. 작업이 끝날 때까지 락이 유지되고, 서버가 죽으면 연장이 멈춰 30초 뒤 풀린다.

```java
RLock lock = redisson.getLock("lock:order:1");
// 최대 3초 기다리고, 잡으면 10초 뒤 자동으로 풀린다
if (lock.tryLock(3, 10, TimeUnit.SECONDS)) {
    try {
        pay();
    } finally {
        if (lock.isHeldByCurrentThread()) lock.unlock();
    }
}
```

- `tryLock(waitTime, leaseTime, unit)`: `waitTime`은 락을 기다리는 최대 시간, `leaseTime`은 락 유지 시간이다. `leaseTime`을 지정하면 watchdog이 꺼진다.

| | watchdog | `leaseTime` 지정 |
|---|---|---|
| 장점 | 작업이 길어도 락이 안 풀린다 | 정해진 시간 뒤에는 반드시 풀린다 |
| 위험 | 스레드가 멈추면(외부 호출 무한 대기 등) 락이 계속 잡혀 있다 | 작업이 길어지면 겹쳐 실행된다 |
| 쓰는 곳 | 결제처럼 엄격한 작업. 외부 호출에는 timeout을 건다 | 조금 겹쳐도 큰일 없는 작업 |

#### 락만으로 다 막히지는 않는다

GC pause, 네트워크 단절로 락이 풀린 걸 모르고 작업을 이어 갈 수 있다. 그래서 마지막 방어선을 둔다.

- DB 조건: `UPDATE orders SET status = 'PAID' WHERE id = ? AND status = 'PENDING'`
- 결제 대행사(PG)의 멱등키(idempotency key)

### 5. 요청 수 제한

#### fixed window

```lua
local count = redis.call('INCR', KEYS[1])
if count == 1 then redis.call('EXPIRE', KEYS[1], ARGV[1]) end
return count
```

- `INCR`과 `EXPIRE`를 따로 보내면, 사이에서 앱이 죽었을 때 키에 TTL이 없이(`-1`) 남는다. `EXPIRE`는 `count == 1`일 때 한 번만 보내니 다시 걸 기회도 없다. 카운트가 초기화되지 않아 사용자가 영원히 차단된다. 그래서 Lua로 묶는다.
- 약점: 0분 59초에 5번, 1분 0초에 5번이면 약 1초 사이에 제한의 2배가 통과한다.

#### sliding window

Sorted Set에 요청 시각을 score로 넣고 Lua로 묶는다.

1. `ZREMRANGEBYSCORE key 0 (now - 60초)`로 오래된 요청을 지운다.
2. `ZCARD`로 최근 1분 요청 수를 센다.
3. 제한보다 적으면 `ZADD`로 이번 요청을 넣고 허용한다.

경계 문제가 없지만 요청마다 member가 쌓여 메모리를 더 쓴다.

실무에서는 Redisson `RRateLimiter`, Bucket4j, Spring Cloud Gateway `RequestRateLimiter` 같은 도구를 쓴다.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
|---|---|
| 결국 동시성 얘기다 | 맞다. Redis 안은 싱글 스레드라 락이 필요 없지만, 앱이 여러 명령을 하나로 묶고 싶을 때 동시성을 고려해야 한다. |
| `MULTI`는 별로 좋아 보이지 않는데 어디에 쓰나 | 조건 없이 함께 실행만 되면 되는 경우(`HSET` + `EXPIRE`, 포인트 이동, 같은 시점 읽기)에 쓴다. |
| Lua와 크게 다르지 않아 보인다 | 둘 다 원자적이지만, MULTI는 중간 값을 보고 분기할 수 없고 Lua는 할 수 있다. |
| DB의 BEGIN/END 같은데 트랜잭션이 안 걸리는 느낌 | 맞다. 묶어서 실행은 하지만 롤백이 없다. |
| Redis는 편법은 많아도 "빠른 걸 포기하지 않는다"는 지조는 지킨다 | 맞다. 롤백 같은 기능은 포기하고 `WATCH`, Lua 같은 빠져나갈 길을 둔다. |
| "DEL로 풀지 마라"는 만료시간을 걸라는 뜻인가, DEL 자체를 쓰지 말라는 뜻인가 | 확인 없이 DEL하지 말라는 뜻이다. 내 락인지 확인하고 지워야 한다. |
| 다른 서버가 락을 지운다는 게 말이 되나, 일부러 DEL을 시키는 건가 | 일부러가 아니다. 내 락이 만료된 뒤 다른 서버가 잡은 락을, 내 `finally`의 DEL이 지운다. |
| 만료만 기다리면 되지 않나 | 작업이 일찍 끝나도 만료까지 다른 서버가 기다려야 해서 낭비다. 그래서 끝나면 풀되, 내 락인지 확인한다. |
| 락을 잃은 요청이 오류를 낸다 | 오류가 나지 않는다. 조용히 여러 서버가 겹쳐 실행된다. |
| Redisson도 그냥 DEL하나 | 아니다. Lua로 내 락인지 확인하고 푼다. 이 함정은 직접 만든 락의 이야기다. |
| `tryLock(3, 10, …)`이 뭔지 | 3초 기다리고, 10초 뒤 풀리는 락이다. `leaseTime`을 지정하면 watchdog이 꺼진다. (설명 없이 먼저 보여 준 건 설명 순서 실수) |
| `leaseTime`은 웬만하면 안 쓰는 게 좋다 | 각각 위험이 다르다. 엄격한 작업은 watchdog, 덜 중요한 작업은 `leaseTime`이 운영에 편하다. |

### 확인 문제와 내 답

| 문제 | 내 답의 요지 | 결과 |
|---|---|---|
| 1. 재고 확인을 MULTI 안에서 `GET` 후 `DECR` | `QUEUED`가 안 들어가서? / 모르겠다 | 다시. MULTI 안의 `GET`은 `QUEUED`만 돌려줘 값을 보고 판단할 수 없다. Lua로 확인과 차감을 묶는다. 설명 후 자기 말로 다시 정리했다. |
| 2. `SET NX EX 10`, 작업 15초, `finally DEL` | 외부 결제 중 DEL로 락이 지워진다 / watchdog이나 조건 확인 후 delete | 부분 통과. 문제는 두 가지(만료 후 다른 서버가 락을 잡음, 내 `finally`가 남의 락을 지움)이고, 해결은 watchdog, Redisson `unlock()`(Lua), DB 조건이라고 다시 정리했다. |
| 3. `INCR`과 `EXPIRE`를 따로 보내는 요청 제한, TTL이 `-1` | 숫자는 남지만 문제없다 / Lua / sliding window(Sorted Set) | 부분 통과. 숫자가 남는 게 문제다. TTL이 없어 초기화되지 않고 영원히 차단된다. 다시 정리하며 "최대 100번"이라고 했는데, 이 문제의 제한은 5번이라 평생 5번이다. |
| 4. 재시험: 세션 `HSET` + `EXPIRE` / 잔액 100 이상일 때만 차감 | A는 조건 없이 묶기만 하니 MULTI / B는 확인 후 판단해야 하니 Lua | 통과. MULTI 안의 `GET`은 `EXEC` 후에야 값이 나오고, 큐의 `DECRBY`는 무조건 실행된다는 점을 보충했다. |

## 예제와 확인 결과

- 이 문서의 명령, Lua 스크립트, Java 코드, 시간과 숫자는 모두 설명용이다. 실제로 실행한 결과는 아니다.
- Redisson 동작(watchdog 30초, 10초마다 연장)은 Redisson 기본 설정 기준이다.

## 남은 질문

- Redis 서버가 여러 대일 때 락은 어떻게 할까? Redlock 알고리즘과 그 논쟁은? (8, 9번 주제)
- Redis Cluster에서 Lua와 `MULTI`가 여러 키를 다룰 때 같은 해시 슬롯이어야 하는 제약은? (9번 주제)
- 락 대신 펜싱 토큰(fencing token)으로 겹쳐 실행을 막는 방법은 어떻게 동작할까?
- token bucket(Bucket4j)과 sliding window는 무엇이 다를까?

## 참고 자료

- [Redis — Transactions](https://redis.io/docs/latest/develop/interact/transactions/)
- [Redis — Scripting with Lua](https://redis.io/docs/latest/develop/interact/programmability/eval-intro/)
- [Redis — Distributed Locks](https://redis.io/docs/latest/develop/use/patterns/distributed-locks/)
- [Redisson — Locks and synchronizers](https://redisson.org/docs/data-and-services/locks-and-synchronizers/)
- 이전 노트: [캐시는 어떻게 붙일까?](caching-strategies.md) — 캐시 스탬피드를 막는 `SET NX EX` 락

## 정리 이력

- 2026-12-08: Claude와의 학습 대화와 확인 문제를 바탕으로 정리했다. 예시는 설명용으로 작성했다.
