# 데이터가 서버 한 대를 넘으면?

[목차](README.md) · [이전: 서버가 죽으면?](replication-and-sentinel.md)

## 다루는 범위

데이터나 쓰기가 컴퓨터 한 대를 넘을 때 쓰는 Redis Cluster를 정리한다. Sentinel 구성과의 차이, 해시 슬롯, `MOVED`와 클라이언트의 슬롯 지도, 여러 key 명령의 제약(`CROSSSLOT`)과 해시 태그, 리샤딩과 `ASK`, cluster 모드의 감시와 failover, master와 replica 배치까지 연결한다. 이 문서에서 "컴퓨터"는 물리 머신, "Redis"는 그 위에 뜬 프로세스를 말한다.

## 시작한 질문

데이터가 컴퓨터 한 대의 메모리를 넘거나 쓰기가 너무 많으면 어떻게 할까? 데이터를 나누면 어떤 제약이 생길까?

## 내가 이해한 내용

### 1. 왜 Cluster가 필요한가

8장의 Sentinel 구성은 master 한 대가 모든 걸 떠안는다.

| 한계 | 이유 |
|---|---|
| 메모리 | replica는 master와 똑같은 전체 복사본이라, 전체 데이터가 master 한 대 메모리에 들어가야 한다 |
| 쓰기 | 쓰기는 master 한 대만 받는다. replica를 늘려도 읽기만 나눠진다 |

Cluster는 전체 데이터를 master n개가 나눠 가진다. DB 샤딩과 같은 개념인데, 나누는 규칙(해시 슬롯)을 Redis가 직접 갖고 있다. key 하나는 master 하나에만 저장되고, 각 master에 replica가 붙어 그 master 몫만 복사한다. 보통 master 3 + replica 3이다.

```
┌ 컴퓨터 1 ─────────┐   ┌ 컴퓨터 2 ─────────┐   ┌ 컴퓨터 3 ─────────┐
│ master A          │   │ master B          │   │ master C          │
│ 슬롯 0~5460       │   │ 슬롯 5461~10922   │   │ 슬롯 10923~16383  │
└────────┬──────────┘   └────────┬──────────┘   └────────┬──────────┘
         ↓ 복제                  ↓ 복제                  ↓ 복제
┌ 컴퓨터 4 ─────────┐   ┌ 컴퓨터 5 ─────────┐   ┌ 컴퓨터 6 ─────────┐
│ replica A'        │   │ replica B'        │   │ replica C'        │
└───────────────────┘   └───────────────────┘   └───────────────────┘
  ↔ 6개 Redis가 cluster bus로 서로 감시 (Sentinel 없음)
```

| | Sentinel 구성 | Cluster 구성 |
|---|---|---|
| master 수 | 1 | 3 이상 |
| 데이터 | master 하나가 전부 | master들이 나눠서 |
| replica가 복사하는 것 | 전체 | 자기 master 몫 |
| 감시와 failover | Sentinel 프로세스 | Redis들이 직접 |
| 언제 | 데이터가 한 대에 들어가고 장애 대비만 필요할 때 | 데이터나 쓰기가 한 대를 넘을 때 |

둘은 같이 쓰지 않고 하나를 고른다. Cluster에 failover 기능이 들어 있어서 겹친다.

### 2. cluster 모드는 Redis에 켜는 기능

따로 뜨는 Cluster 프로그램은 없다. 같은 Redis 프로그램에 cluster 모드를 켜서 서로 연결한 묶음을 Cluster라고 부른다.

```
# 각 Redis의 redis.conf
cluster-enabled yes
cluster-config-file nodes.conf

# 연결하면서 슬롯을 나누고 master·replica를 정한다
redis-cli --cluster create 10.0.0.1:6379 ... --cluster-replicas 1
```

- 각 Redis는 누가 master이고 누가 replica인지, 슬롯은 누구 몫인지를 `nodes.conf`에 적어 둔다.
- 서로 cluster bus 포트(보통 원래 포트 + 10000, 6379면 16379)로 핑을 주고받는다. 방화벽에서 이 포트도 열어야 한다.

| | 띄우는 방법 | 데이터를 들고 있나 |
|---|---|---|
| Sentinel | `redis-sentinel` (= `redis-server --sentinel`) | 아니다. 감시 전용 프로세스가 따로 뜬다 |
| Cluster | `redis-server` + `cluster-enabled yes` | 그렇다. 데이터 Redis가 감시도 같이 한다 |

Kafka에 비유하면 데이터를 파티션으로 나눠 broker에 흩는 모양은 Cluster에 가깝고, 운영에서 controller를 broker와 따로 두는 방식(dedicated)은 Sentinel과 비슷하다. combined 모드는 Cluster와 같은 모양이다.

### 3. 해시 슬롯

```
슬롯 번호 = CRC16(key) % 16384
```

- 0~16383번 칸(슬롯)을 만들어 master들에게 나눠 준다. A는 0~5460, B는 5461~10922처럼.
- key → 슬롯 → 그 슬롯을 맡은 master 순서로 간다. 같은 key는 항상 같은 슬롯이다.
- 아파트로 보면 master는 동, 슬롯은 호실이다.
- 슬롯은 "어느 master에 둘지"를 정하는 번호다. master 안의 해시 테이블과 separate chaining은 다른 층의 이야기다. 슬롯 하나에 key 수백 개가 들어가는 건 충돌이 아니다.

### 4. `MOVED`와 슬롯 지도

```
앱 → master A: GET user:1
master A → 앱: MOVED 8000 10.0.0.2:6379
```

- 읽기든 쓰기든 그 슬롯을 안 맡은 master로 가면, master는 대신 처리하지 않고 주소만 알려 준다.
- 클라이언트(Lettuce)는 처음에 `CLUSTER SHARDS`로 슬롯 지도를 받아 두고, key의 슬롯을 계산해 맞는 master로 바로 보낸다. `MOVED`를 받으면 지도를 새로 받는다.
- 중간에서 전달해 주는 쪽은 없다. Spring Boot는 `spring.data.redis.cluster.nodes`에 몇 개 주소만 적으면 된다.

### 5. 여러 key 명령의 제약과 해시 태그

한 명령에 들어간 key들은 모두 같은 슬롯이어야 한다. 다르면 에러가 난다.

```
MGET user:1 user:2
→ (error) CROSSSLOT Keys in request don't hash to the same slot
```

| 명령 | Cluster에서 |
|---|---|
| `GET`, `SET`, `HGETALL`, `ZRANGE` 등 key 하나 | 그냥 된다 |
| `MGET`, `MSET`, 여러 key `DEL` | 같은 슬롯이어야 한다 |
| `SUNION`, `SINTER` | 같은 슬롯이어야 한다 |
| `MULTI/EXEC`, Lua `KEYS` | 같은 슬롯이어야 한다 |

- Cluster의 특징이다. Redis 한 대나 Sentinel 구성에서는 제약이 없다.
- 기준이 같은 master가 아니라 같은 슬롯인 이유: 슬롯이 master 사이를 옮겨 다닐 수 있어서다. 지금 같은 master여도 리샤딩 뒤 갈라질 수 있고, 같은 슬롯은 항상 같이 옮겨진다. 같은 master B에 있는 슬롯 8000과 8001도 한 명령으로 묶을 수 없다.
- Lua·`MULTI`는 master 한 대 안에서 원자적으로 실행되니, 다른 master 데이터를 같이 다룰 수 없다.

**해시 태그 `{}`**: key에 `{}`가 있으면 그 안의 글자로만 슬롯을 계산한다.

```
coupon:{event1}:stock
coupon:{event1}:issued    → 같은 슬롯, Lua로 묶을 수 있다
coupon:{event2}:stock     → 다른 이벤트는 다른 슬롯으로 흩어진다
```

- 같이 다뤄야 하는 범위만 묶는다. `{coupon}`이나 `{app}`처럼 넓게 묶으면 한 슬롯, 한 master에 몰린다.
- 5장의 요청 수 제한, 락 해제 Lua는 key 하나라 그대로 쓴다. key 여러 개인 쿠폰 Lua만 해시 태그를 붙인다.

**여러 key를 읽고 싶을 뿐이라면**

- key 이름을 그냥 지으면 같은 슬롯일 확률은 1/16384라 거의 없다.
- Spring(Lettuce)의 `multiGet`은 라이브러리가 슬롯별로 나눠 보내고 합쳐 준다. 대신 원자적이지 않다(버전별 확인 필요).
- 파이프라이닝으로 key마다 보낸다. Lua는 같은 슬롯 제약이 있어서 흩어진 key를 모으는 데 못 쓴다.
- 범위로 읽어야 하면 처음부터 Sorted Set 같은 key 하나에 모으거나(큰 key 주의), DB에 맡긴다. `SCAN`은 master마다 따로 한다.

### 6. 리샤딩

master D를 추가하면 A, B, C가 슬롯 일부를 D에게 넘긴다.

1. 슬롯 하나를 "이사 중"으로 표시한다.
2. 그 슬롯의 key를 새 담당 컴퓨터로 조금씩 복사하고 원래 쪽에서 지운다.
3. 다 옮기면 담당을 바꾸고 모두에게 알린다.

- 옮기는 동안 이미 옮겨진 key를 옛 담당에 요청하면 `ASK`로 "잠깐 저쪽에 물어봐"라고 안내한다. Lettuce가 처리한다.
- 슬롯 번호는 그대로이고 담당만 바뀐다. 다만 그 슬롯의 데이터는 새 담당 컴퓨터로 실제로 복사된다.
- `hash(key) % master 수`로 나눴다면 master 수가 바뀔 때 거의 모든 key가 옮겨지지만, 슬롯 방식은 넘겨주는 슬롯만큼만 옮긴다.
- 명령은 `redis-cli --cluster add-node`, `reshard`, `rebalance`.

### 7. 감시와 failover

| 순서 | 무슨 일 |
|---|---|
| 1 | 다른 Redis들이 master B의 응답을 `cluster-node-timeout`(기본 15초) 동안 못 받는다 |
| 2 | master들이 과반으로 "B 죽음"을 확정한다 |
| 3 | B'가 승격을 요청하고, 살아 있는 master들이 투표해서 과반이면 B'가 master가 된다 |
| 4 | B'가 B의 슬롯을 이어받고 알린다. 앱은 `MOVED`나 지도 갱신으로 새 주소를 안다 |

- 8장과 흐름은 같고, 투표하는 쪽이 Sentinel에서 master들로 바뀌었다. 그래서 master도 최소 3개다.
- 비동기 복제라 B가 죽기 직전 못 넘긴 쓰기는 잃을 수 있다.
- 다른 master가 B의 슬롯을 대신 맡지 않는다. B의 데이터는 B와 B'에만 있다.

**master와 그 replica가 같이 죽으면**

| 설정 | 결과 |
|---|---|
| `cluster-require-full-coverage yes` (기본) | 슬롯이 하나라도 비면 Cluster 전체가 요청을 거부한다 |
| `cluster-require-full-coverage no` | 남은 슬롯은 동작하고, 빈 슬롯의 key만 에러가 난다 |

### 8. 컴퓨터 3대에 배치하기

복제는 네트워크로 명령을 보내는 것이라 replica가 어느 컴퓨터에 있든 상관없다. 오히려 자기 master와 같은 컴퓨터에 있으면 안 된다.

```
컴퓨터 1: master A,  replica C'
컴퓨터 2: master B,  replica A'
컴퓨터 3: master C,  replica B'
```

- 짝(A와 A')을 엇갈려 두면 어느 컴퓨터가 꺼져도 꺼진 master의 짝이 다른 컴퓨터에서 승격된다.
- master끼리도 흩어 둬야 한다. 한 컴퓨터에 master가 둘이면, 그 컴퓨터가 꺼질 때 남은 master가 하나라 과반 투표가 안 된다.
- 컴퓨터 3이 꺼지면 master C와 replica B'가 같이 꺼진다. C의 짝 C'는 컴퓨터 1에 있어서 승격되고, B는 복사본만 잃었을 뿐 멀쩡하다.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
|---|---|
| 이걸 DB 샤딩이라고도 하나 | 같은 개념이다. Redis Cluster는 나누는 규칙을 Redis가 직접 갖는다. |
| 각 컴퓨터의 상태는 어떻게 되나 | master마다 자기 몫, 그 replica는 그 몫의 복사본. Sentinel 없이 서로 감시한다. |
| Sentinel 따로 Cluster 따로인가, 둘 다 써야 하나 | 둘 중 하나를 고른다. 같이 쓰지 않는다. |
| master 데이터를 n개 컴퓨터에 나눠 갖고 1:1로 replica를 갖나 | 맞다. replica는 보통 1:1이고 2개씩 두기도 한다. (설명할 때 괜히 "처음부터 master가 n개"라고 다듬어서 헷갈리게 했다) |
| 값 하나가 들어오면 master 1, 2, 3이 모두 저장하나 | 아니다. key 하나는 master 하나에만 들어간다. |
| 엉뚱한 master로 가면 읽기도 고쳐 주나, 그걸 Lettuce가 하나 | 읽기·쓰기 모두 `MOVED`가 온다. master는 주소만 알려 주고, Lettuce가 다시 보내고 지도를 갱신한다. |
| 가져오는 key가 master A, B에 흩어져 있으면 안 되나 | 맞다. 정확히는 같은 슬롯이어야 한다. |
| 슬롯이 뭔가 / 같은 master와 같은 슬롯의 차이 | 슬롯은 번호 붙은 칸이다. master는 동, 슬롯은 호실이고, 호실은 다른 동으로 이사 갈 수 있어서 같은 호실이어야 보장된다. |
| 범위 검색이면 같은 슬롯일 확률이 매우 낮지 않나 | 맞다. 같이 다뤄야 하는 key만 해시 태그로 묶고, 나머지는 흩어지는 게 정상이다. |
| 범위로 읽으려면 파이프라이닝이나 Lua를 써야 하나 | 파이프라이닝은 되고 Lua는 안 된다. key 하나(Sorted Set)에 모으거나 DB에 맡긴다. |
| 해시 번호가 같으면 separate chaining으로 저장되나 | 관계없다. 슬롯은 master를 정하는 번호, 체이닝은 master 안 해시 테이블의 버킷 처리다. |
| 슬롯 8001도 master B인데 8000과 같이 가져오는 건 다른가 | 맞다. 한 명령으로 묶으면 `CROSSSLOT`, 따로 요청하면 된다. |
| Cluster에서 데이터를 넣고 그냥 가져오면 안 되나 | key 하나짜리 명령은 그냥 된다. 제약은 한 명령에 key가 여러 개일 때만이다. |
| `user:1`~`user:100`을 한 번에 가져오면 | `MGET` 한 명령은 에러, Spring `multiGet`은 라이브러리가 나눠 처리, key마다 보내도 된다. |
| Cluster에서는 Lua, `MULTI`를 잘 안 쓰겠다 | 계속 쓴다. key 하나짜리는 그대로, 여러 개는 해시 태그로 설계한다. |
| 이게 Redis의 특징인가 Cluster의 특징인가 | Cluster의 특징이다. 나누는 기준이 슬롯이라 슬롯까지 맞춰야 한다. |
| 슬롯이 몇으로 분할될지 정해지지 않아 같은 master 보장이 안 되니 슬롯만 보나 | 맞다. 슬롯 수는 고정이지만 master 배정은 바뀔 수 있다. |
| 공간이 이동하는 게 아니라 슬롯은 가만히 있고 담당만 바뀐다 | 맞다. 다만 그 슬롯의 데이터는 새 컴퓨터로 실제로 복사된다. |
| 전에는 각 Redis에 cluster가 붙는 것처럼 들었는데, 지금은 Cluster 안에 Redis가 등록되는 것처럼 들린다 | 따로 뜨는 Cluster 프로그램은 없다. 각 Redis에 cluster 모드를 켜고 서로 연결한 묶음이다. |
| redis-sentinel, redis-cluster 같은 느낌 | 둘 다 같은 Redis의 모드지만, Sentinel은 감시 전용 프로세스가 따로 뜨고 Cluster는 데이터 Redis 자신이 감시한다. `redis-cluster`라는 실행 프로그램은 없다. |
| KRaft의 머리는 Sentinel보다 Cluster에 가깝나 | 데이터를 나누는 모양은 Cluster, controller를 따로 두는 운영은 Sentinel에 가깝다. |
| 복제한 Redis가 같은 컴퓨터에 안 있어도 되나 | 된다. 오히려 같은 컴퓨터에 있으면 안 된다. |

### 확인 문제와 내 답

이번 주제는 5지선다와 서술형을 섞어서 풀었다.

| 문제 | 내 답의 요지 | 결과 |
|---|---|---|
| 1. (5지선다) 데이터 300GB, 쓰기 많음, 컴퓨터 64GB | 3. cluster 모드로 슬롯을 나누고 master마다 replica | 정답 |
| 2. (서술형) 쿠폰 Lua를 Cluster로 옮겼더니 `CROSSSLOT` | 슬롯이 달라서, 체이닝이 아니면 master를 알 수 없어서 / `{}`로 슬롯을 통일해 검색 | 부분 정답. 체이닝은 관계없다. 이유는 Lua가 master 한 대 안에서 원자적으로 돌기 때문이다. key 예시(`coupon:{event1}:stock`)가 빠졌다. |
| 3. (5지선다) 재시험: 에러 없고 이벤트끼리는 흩어지는 key 이름 | 4. `coupon:{event1}:stock`, `coupon:{event1}:issued` | 정답 |
| 4. (서술형) master와 그 replica를 같은 컴퓨터에 둠, 컴퓨터 2가 꺼지면 | replica도 꺼져서 못 가져온다, Cluster가 어떻게 할지 정한다 / 다른 애가 그 슬롯을 담당하게 설정 | 1번 부분 정답: 기본값이면 Cluster 전체가 멈춘다. 2번 오답: 다른 master는 대신 못 맡고, replica를 다른 컴퓨터에 엇갈려 둔다. |
| 5. (5지선다) 엇갈린 배치에서 컴퓨터 3이 꺼지면 | 1. C와 B'가 같이 꺼져서 전체가 멈춘다 | 오답. C의 짝은 B'가 아니라 C'이고, 컴퓨터 1에 있어서 승격된다(2번). |
| 6. (5지선다) 재시험: 어느 컴퓨터가 꺼져도 동작하는 배치 | 2. A+B' / B+C' / C+A' | 정답. master끼리 흩어야 과반이 된다는 점(3·5번 보기)까지 피했다. |

## 예제와 확인 결과

- 이 문서의 주소, 슬롯 번호, 시간, 숫자는 모두 설명용이다. 실제로 실행한 결과는 아니다.
- Lettuce·Spring Data Redis가 cross-slot `multiGet`을 슬롯별로 나눠 처리하는 동작은 일반적인 동작으로 알고 있는 것이고, 버전별로 확인하지 않았다.

## 남은 질문

- Cluster에서 Pub/Sub은 모든 노드로 퍼지는데, Redis 7의 Sharded Pub/Sub(`SPUBLISH`)은 무엇이 다를까? (6장에서 남긴 질문)
- Cluster에서 Streams는 key 하나라 한 master에 몰리는데, Stream을 여러 개로 나눠야 할까? (6장에서 남긴 질문)
- 특정 슬롯에 요청이 몰리는 hot key는 Cluster에서 어떻게 찾고 나눌까?
- Cluster에서는 `SELECT`로 DB 번호를 바꿀 수 없다는데(0번만), 실무에서 문제가 될까?
- ElastiCache 같은 관리형 서비스의 cluster mode는 직접 구성과 무엇이 다를까?

## 참고 자료

- [Redis — Scale with Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
- [Redis — Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Spring Data Redis — Redis Cluster](https://docs.spring.io/spring-data/redis/reference/redis/cluster.html)
- 이전 노트: [서버가 죽으면?](replication-and-sentinel.md) — 복제, Sentinel, 과반 투표

## 정리 이력

- 2026-12-17: Claude와의 학습 대화와 확인 문제(5지선다·서술형)를 바탕으로 정리했다. 예시는 설명용으로 작성했다.
