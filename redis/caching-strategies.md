# 캐시는 어떻게 붙일까?

[목차](README.md) · [이전: 키는 언제 사라질까?](ttl-and-eviction.md) · [다음: 여러 요청이 동시에 오면?](atomicity-and-locks.md)

## 다루는 범위

Redis를 DB 앞에 캐시로 붙일 때의 흐름을 읽기, 쓰기, 장애 순서로 따라간다.

- Cache-aside: 읽을 때 캐시를 채우는 기본 방식과 Spring `@Cacheable`
- 데이터가 바뀌면 캐시를 고칠까, 지울까 (`@CacheEvict`, `@CachePut`)
- DB와 캐시가 어긋나는 경우와 `@TransactionalEventListener(AFTER_COMMIT)`
- Write-through, Write-behind
- 캐시 스탬피드: 인기 키 하나가 만료될 때, 여러 키가 한꺼번에 만료될 때

`SET ... NX EX` 락을 제대로 푸는 방법과 Lua는 5번 주제에서 다룬다. Write-behind에서 Redis가 죽었을 때 데이터를 얼마나 잃는지는 7번 주제(RDB, AOF)와 이어진다. 이 문서의 코드와 출력은 모두 설명용이다.

## 시작한 질문

1. DB 앞에 Redis를 두면 코드는 어떤 순서로 캐시와 DB를 오가야 할까?
2. 데이터가 바뀌면 캐시는 언제, 어떻게 맞춰야 할까?
3. 캐시가 만료되는 순간에는 무슨 일이 생길까?

## 내가 이해한 내용

### 1. Cache-aside: 먼저 캐시를 보고, 없으면 DB에서 가져와 넣어 둔다

```text
조회 요청
  ① GET product:1
     ├─ 있다 (캐시 히트) → 바로 응답
     └─ 없다 (캐시 미스)
  ② DB에서 SELECT
  ③ SET product:1 "{...}" EX 600
  ④ 응답
```

- 조회된 데이터만 캐시에 들어가서 메모리를 아낀다.
- Redis가 죽어도 DB로 가면 되니 서비스는 돈다. 대신 DB 부하가 커진다.
- 첫 조회는 DB까지 가야 해서 느리다.
- 넣을 때 TTL을 꼭 건다. 안 쓰는 캐시가 언젠가 사라지고, DB와 어긋난 값도 TTL이 지나면 저절로 맞춰진다.

**Spring `@Cacheable`이 이 흐름을 대신 해 준다.**

```java
@Cacheable(cacheNames = "product", key = "#id")
public ProductDto getProduct(Long id) {
    return ProductDto.from(productRepository.findById(id).orElseThrow());
}
```

- Spring이 메서드를 프록시(AOP)로 감싸서 앞뒤에 캐시 로직을 끼운다. `@Transactional`과 같은 방식이다.
- **메서드 본문이 곧 캐시 미스일 때 DB에서 가져오는 코드다.** 본문은 캐시에 없을 때만 실행되고, 반환값이 캐시에 들어간다.
- 같은 클래스 안에서 `this.getProduct()`로 부르면 프록시를 안 거쳐서 캐시가 안 된다. `@Transactional`의 self-invocation 문제와 같다.

**TTL은 어노테이션이 아니라 설정 클래스에서 캐시 이름별로 정한다.**

```java
@Configuration
@EnableCaching
public class CacheConfig {
    @Bean
    public RedisCacheManager cacheManager(RedisConnectionFactory cf) {
        RedisCacheConfiguration base = RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10));                  // 기본 10분
        return RedisCacheManager.builder(cf)
                .cacheDefaults(base)
                .withCacheConfiguration("product", base.entryTtl(Duration.ofMinutes(30)))
                .withCacheConfiguration("ranking", base.entryTtl(Duration.ofSeconds(30)))
                .build();
    }
}
```

- TTL을 설정하지 않으면 기본값이 만료 없음이다. 3장의 "캐시가 영원히 쌓이는" 문제가 그대로 생긴다.
- 값은 기본이 Java 직렬화라서, 보통 JSON 직렬화로 바꿔 둔다.

**TTL 길이는 개발자가 정한다.** 기준은 "이 데이터가 DB와 얼마나 어긋나도 괜찮은가"다.

| 데이터 | 바뀌는 빈도 | TTL 예 |
|---|---|---|
| 카테고리 목록, 공지 | 거의 안 바뀜 | 수 시간 ~ 하루 |
| 상품 상세 | 가끔 | 10 ~ 30분 |
| 실시간 랭킹, 조회수 | 자주 | 수 초 ~ 1분 |
| 재고, 잔액 | 자주, 어긋나면 안 됨 | 캐시하지 않거나 매우 짧게 |

TTL이 길면 DB 부하는 줄지만 오래된 값을 보여줄 수 있고, 짧으면 정확하지만 DB에 자주 간다.

### 2. 데이터가 바뀌면 캐시는 보통 지운다

```text
가격 수정
  ① DB UPDATE (+ COMMIT)
  ② DEL product:1
  다음 조회 → 캐시 미스 → DB의 새 값으로 다시 채움
```

**새 값으로 덮어쓰지 않고 지우는 이유**

1. 두 수정이 동시에 오면 캐시 `SET`의 순서가 DB와 바뀔 수 있다. 지우기는 순서가 바뀌어도 결과가 같다.

```text
요청 A: DB 1000           요청 B: DB 2000
                          SET 2000
SET 1000 (늦게 도착)
→ DB 2000, 캐시 1000 (TTL까지)
```

2. 수정만 잦고 조회는 드문 데이터라면, 매번 캐시를 다시 만드는 게 낭비다.
3. 캐시 값이 여러 테이블을 합친 결과라면, 수정할 때마다 다시 계산하기 복잡하다. 지우면 조회 로직 한 곳에서만 만든다.

**Spring 어노테이션 세 개**

| 어노테이션 | 하는 일 | 메서드 본문 실행 |
|---|---|---|
| `@Cacheable` | 캐시에 있으면 반환, 없으면 실행해서 결과를 넣는다 | 캐시에 없을 때만 |
| `@CacheEvict` | 캐시를 지우기만 한다. 다시 가져오지 않는다 | 항상 |
| `@CachePut` | 실행 결과로 캐시를 덮어쓴다. 캐시를 확인하지 않는다 | 항상 |

- `@CacheEvict`로 지운 캐시는 다음에 `@Cacheable` 메서드가 호출될 때 다시 채워진다. 두 어노테이션이 역할을 나눠 같이 움직인다.
- `@CachePut`은 반환값이 캐시에 들어가므로 `void` 메서드에 붙이면 `null`이 들어간다. 조회용 `@Cacheable`과 반환 타입이 같아야 한다.

### 3. DB와 캐시가 어긋나는 경우

캐시와 DB를 100% 똑같이 맞추는 방법은 없다. 어긋나는 순간을 줄이고, TTL로 언젠가는 반드시 맞춰지게 한다.

**① 캐시를 먼저 지우면**

```text
수정 요청                    조회 요청
  DEL product:1
                               캐시 없음 → DB 조회 → 옛날 값(1000) → 캐시에 넣음
  DB UPDATE 2000
→ DB 2000, 캐시 1000
```

**② `@Transactional` 안에서 지우면 (커밋 전에 지우면)**

```java
@Transactional
@CacheEvict(cacheNames = "product", key = "#id")
public void updatePrice(Long id, int price) { ... }
```

```text
수정 요청 (트랜잭션)               조회 요청
  가격 1000 → 2000 (커밋 전)
  캐시 삭제
                                    캐시 없음 → DB 조회
                                    → 커밋 전이라 1000이 보임 → 캐시에 1000 저장
  COMMIT (DB는 2000)
→ TTL이 끝날 때까지 옛날 가격
```

- 문제는 캐시가 비는 것이 아니라 **빈 캐시에 옛날 값이 다시 들어가는 것**이다.
- 삭제와 커밋 사이의 짧은 틈에 조회가 들어올 때만 생겨서 "가끔", "TTL만큼" 옛날 값이 보인다.

**③ 캐시 삭제가 실패하면**

DB는 커밋됐는데 Redis 연결이 끊겨 `DEL`이 실패하면 TTL까지 옛날 값이 남는다.

| 방어 | 막는 것 |
|---|---|
| DB 먼저, 삭제는 나중에 | ① |
| 커밋 후에 삭제 | ② |
| 삭제 실패 시 로그, 재시도 | ③ |
| TTL | 다 놓쳐도 최대 TTL만큼만 어긋난다 |

잠깐 어긋나도 결국 맞춰지는 것을 최종적 일관성(eventual consistency)이라 한다. 잠깐도 어긋나면 안 되는 데이터는 캐시하지 않거나 DB에서 확인한다.

**커밋 후에 지우기: `@TransactionalEventListener(AFTER_COMMIT)`**

```java
public record ProductChangedEvent(Long productId) {}

@Service
@RequiredArgsConstructor
public class ProductService {
    private final ProductRepository productRepository;
    private final ApplicationEventPublisher eventPublisher;

    @Transactional
    public void updatePrice(Long id, int price) {
        Product product = productRepository.findById(id).orElseThrow();
        product.changePrice(price);                                 // DB 수정 (커밋 때 반영)
        eventPublisher.publishEvent(new ProductChangedEvent(id));   // 이벤트만 발행
    }
}

@Slf4j
@Component
@RequiredArgsConstructor
public class ProductCacheEvictListener {
    private final CacheManager cacheManager;

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void evict(ProductChangedEvent event) {
        try {
            Cache cache = cacheManager.getCache("product");
            if (cache != null) cache.evict(event.productId());
        } catch (Exception e) {
            log.warn("상품 캐시 삭제 실패 id={}", event.productId(), e);   // DB는 이미 커밋됨 → TTL에 맡김
        }
    }
}
```

| 상황 | 동작 |
|---|---|
| 커밋 성공 | 리스너 실행 → 캐시 삭제 |
| 롤백 | 리스너가 실행되지 않는다. DB도 원래 값이라 캐시와 맞다 |
| 트랜잭션 없이 이벤트 발행 | 기본으로 실행되지 않는다. 필요하면 `fallbackExecution = true` |
| 리스너에서 예외 | 이미 커밋된 뒤라 DB는 롤백되지 않는다 |

- `@EventListener`는 `publishEvent()`를 부르는 순간 바로 실행된다. 트랜잭션 안이면 커밋 전이라 ②와 같은 타이밍이다.
- `@Cacheable`의 key와 `evict()`의 key가 같아야 한다. 둘 다 `id`면 Redis에는 `product::1`로 저장되고 같은 키로 지워진다.
- 리스너는 커밋한 스레드에서 이어서 실행된다. Redis가 느리면 응답도 늦어지므로, 필요하면 `@Async`로 넘긴다.
- 상품을 바꾸는 곳이 여러 군데여도 이벤트만 발행하면 되고, 캐시를 지우는 코드는 리스너 한 곳에 모인다.
- 캐시 매니저를 트랜잭션 인식(`transactionAware()`)으로 설정하는 방법도 있다.

### 4. Write-through와 Write-behind

| | Cache-aside | Write-through | Write-behind (Write-back) |
|---|---|---|---|
| 캐시 채우는 시점 | 읽을 때 (미스 나면) | 쓸 때 | 쓸 때 |
| 수정할 때 캐시 | 지운다 | 새 값으로 덮어쓴다 | 캐시에만 쓴다 |
| DB 반영 | 즉시 | 즉시 | 나중에 몰아서 |
| 쓰기 속도 | 보통 | 느림 | 매우 빠름 |
| 데이터 유실 위험 | 없음 | 없음 | 있음 |
| 잘 맞는 데이터 | 대부분 (기본 선택) | 수정 직후 많이 읽히는 데이터 | 조회수, 좋아요 수 |

- Write-through는 `@CachePut`에 가깝다. 캐시가 늘 최신이지만 안 읽힐 데이터도 들어가고, 동시 수정 시 순서 문제는 그대로다.
- Write-behind는 `INCR view:post:7`처럼 Redis에만 쓰고, 스케줄러가 1분마다 DB에 몰아서 반영한다. 쓰기가 빠르고 DB 부하가 크게 준다.
- 대신 DB에 반영하기 전에 Redis가 죽으면 그 사이 데이터가 사라진다. 조회수는 몇천 건이 빠져도 괜찮지만, 결제 내역은 "돈은 나갔는데 기록이 없는" 상황이 된다. 결제는 DB에 먼저 쓰고 commit이 끝나야 성공으로 응답한다.
- Redis가 DB에 대신 써 주지는 않는다. 언제 DB에 쓸지는 앱 코드나 별도 도구가 맡는다.

### 5. 캐시 스탬피드

**인기 키 하나가 만료될 때**

```text
"추천 상품 목록" 키 하나, 초당 2,000번 조회, DB 쿼리 2초
TTL 만료 → 캐시를 다시 채우는 2초 동안 약 4,000개 요청이 같은 쿼리를 DB에 보냄
→ DB가 느려짐 → 쿼리가 더 오래 걸림 → 미스 구간이 길어져 더 몰림
```

**여러 키가 한꺼번에 만료될 때**

```text
배포 시각 10:00  상품 1만 개를 캐시 워밍, 모두 EX 1800
10:30           1만 개가 거의 같은 순간에 만료 → 상품마다 캐시 미스 → DB로 몰림
```

30분마다 DB에 가는 것 자체는 정상이다. 문제는 같은 순간에 넣어서 같은 순간에 만료된다는 것이다.

**상황별 해결책**

| 상황 | 해결 |
|---|---|
| 여러 키가 같은 TTL로 한꺼번에 들어감 | TTL jitter: `1800 + random(0~300)`초로 만료를 흩뜨린다 |
| 인기 키 하나 | Redis 락, 만료 전에 미리 갱신, 만료 없이 두고 스케줄러로 덮어쓰기 |

jitter는 키가 하나뿐이면 효과가 작다. 무작위 값을 더해도 그 한 키는 결국 어느 한 순간에 만료되고, 그 순간 요청이 몰린다.

**Redis 락으로 한 요청만 DB에 가게 하기**

```text
캐시 미스
  SET lock:recommend 값 NX EX 5
    ├─ OK (딱 1개 요청)  → 캐시를 한 번 더 확인 → 없으면 DB 조회 → 캐시에 넣기 → 락 해제
    └─ (nil) (나머지)    → 잠깐 기다렸다가 캐시 다시 확인
```

- `lock:recommend`가 key, 뒤의 값이 value다. `NX`는 키가 없을 때만 넣고, `EX 5`는 5초 뒤 자동 삭제다. 키를 만드는 데 성공하면 락을 잡은 것이다.
- 락은 DB가 아니라 Redis에 건다. DB 락이면 요청이 일단 DB까지 가서 커넥션 풀이 찬다.
- 서버 여러 대가 같은 Redis를 보므로 분산 락이 된다.
- `EX`로 락에 만료를 걸어야 락을 잡은 서버가 죽어도 풀린다. 쿼리 시간보다 여유 있게 잡는다.
- 기다리는 쪽은 몇 번만 다시 확인하고, 끝까지 없으면 에러나 기본값을 돌려준다.
- value에 요청별 UUID를 넣고, 풀 때 내 값인지 확인해야 남의 락을 지우지 않는다. "확인하고 지우기"는 명령 2개라 Lua로 묶는다(5번 주제).

**Spring `@Cacheable(sync = true)`**는 같은 키에 대해 한 스레드만 메서드를 실행하게 한다. 하지만 서버(JVM) 한 대 안에서만 막는다. 서버가 5대면 최대 5개가 DB로 간다. 1장의 `synchronized`와 같은 한계지만, 4,000개가 5개로 줄어드니 효과는 크다.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
|---|---|
| `@Cacheable`을 쓰면 로직을 따로 안 짜나 | 캐시 확인과 저장 로직은 안 짠다. 메서드 본문에는 DB 조회만 쓰고, 그게 캐시 미스일 때 실행된다. |
| TTL은 어디서, 누가 정하나 | 어노테이션이 아니라 `RedisCacheManager` 설정에서 캐시 이름별로 정한다. 길이는 데이터가 얼마나 어긋나도 되는지 보고 개발자가 정한다. |
| `@CacheEvict`는 지우고 다시 가져온다 | 지우기만 한다. 다시 채우는 건 다음 `@Cacheable` 호출이다. |
| `@CachePut`이 수정이었나 | 맞다. 항상 실행하고 반환값으로 덮어쓴다. 실무에서는 순서 문제 때문에 삭제를 더 많이 쓴다. |
| 커밋 전에 지우면 "캐시가 없는" 게 문제다 | 캐시가 비는 건 괜찮다. 빈 캐시에 커밋 전 옛날 값이 다시 들어가는 게 문제다. |
| 고치는 순서: 지우고 → `AFTER_COMMIT` → DB 값을 지운다 | DB 수정 → commit → 그다음 캐시 삭제다. DB 값은 지우는 게 아니라 수정한다. |
| `@EventListener`로 바꾸면 고쳐지나 | 안 고쳐진다. `publishEvent()` 순간 바로, 즉 커밋 전에 실행된다. |
| `AFTER_COMMIT`인데 롤백되면 캐시는 롤백 대상이 아니라 괜찮다 | 결론은 맞지만, 이유는 리스너가 아예 실행되지 않기 때문이다. Redis는 DB 트랜잭션과 상관없다. |
| Write-behind 이름 | 이름은 몰랐지만 동작(Redis에 먼저 쓰고 주기적으로 DB 반영)과 유실 위험은 설명했다. |
| 스탬피드는 DB 락으로 막는다 | Redis에 `SET NX EX` 락을 건다. DB 락은 요청이 이미 DB까지 간 뒤다. |
| `SET lock:recommend 1 NX EX 5`는 "recommend 락, key는 1" | `lock:recommend`가 key, `1`이 value다. |
| 1만 개 한꺼번에 만료는 변경된 상품만 갱신하면 된다 | 그건 수정할 때의 캐시 처리다. 같은 TTL로 한꺼번에 넣어서 생긴 문제라 jitter로 흩뜨린다. |

### 확인 문제와 내 답

| 문제 | 내 답의 요지 | 결과 |
|---|---|---|
| 1. `@Transactional` + `@CacheEvict`인데 가끔 옛날 가격이 보임 | 캐시가 먼저 지워져서 다시 조회하기 전까지 캐시가 없다 / 지우고 `AFTER_COMMIT` 하고 DB 값을 지운다 | 다시. 삭제와 커밋 사이에 옛날 값이 다시 캐시에 들어가고, 순서는 commit 후 삭제다. |
| 2. 조회수와 결제 내역을 둘 다 Write-behind로 | 이름은 모름. Redis에 먼저 쓰고 주기적으로 DB 반영해 빠르다 / 결제는 절대 잃으면 안 된다 | 통과. 이름은 Write-behind, DB 부하가 준다는 장점을 보충했다. |
| 3. 추천 목록 키 하나, 10분마다 DB CPU 급증 | 만료되면 미스 요청이 DB로 몰린다 / DB 락으로 한 명만 채운다 | 부분 통과. 락은 Redis에 `SET NX EX`로 걸고, 미리 갱신·스케줄러·`sync = true`도 있다. |
| 4. 재시험: `@EventListener`로 바꾸면 / 롤백되면 | 안 고쳐진다, 커밋 전까지 옛날 가격이 보인다 / 캐시는 롤백 대상이 아니라 괜찮다 | 통과. `@EventListener`는 즉시 실행, 롤백 시 리스너가 안 돈다는 이유를 보충했다. |
| 5. 재시험: 배포 때 1만 개 캐시 워밍, 30분 뒤 DB 급증 | 30분마다 DB에 간다 / 변경된 상품만 갱신 / 3번 문제가 기억 안 남 | 다시. 같은 순간 만료가 원인이고 jitter가 답이다. 키 하나에는 jitter 효과가 작다. (문제 번호만 말하고 내용을 안 보여 준 건 출제 실수) |
| 6. 재시험: 캐시 5,000개 같은 TTL / 특가 키 하나 | A는 TTL 랜덤 / B는 분산 락으로 한 요청만 DB 조회 | 통과. B는 만료 없이 스케줄러로 덮어쓰는 방법도 있다. |

## 예제와 확인 결과

- 이 문서의 Java 코드, 명령, 시간, 숫자는 모두 설명용이다. 실제로 실행한 결과는 아니다.
- Spring 설정은 `spring-boot-starter-data-redis`와 `spring-boot-starter-cache`를 쓰는 것을 가정했다.

## 남은 질문

- `SET NX EX` 락을 UUID와 Lua로 안전하게 푸는 방법, 그리고 Redisson 같은 라이브러리는 무엇을 더 해 줄까? (5번 주제)
- Write-behind에서 Redis가 죽으면 RDB·AOF 설정에 따라 실제로 얼마나 잃을까? (7번 주제)
- `RedisCacheManager.transactionAware()`는 내부적으로 어떻게 커밋 후에 지울까? `AFTER_COMMIT` 리스너와 무엇이 다를까?
- 캐시 미스가 아니라 "DB에도 없는 데이터"를 계속 조회하면(캐시 관통) 어떻게 막을까? `null`도 캐시할까?
- 로컬 캐시(Caffeine)와 Redis를 2단으로 쓸 때, 여러 서버의 로컬 캐시는 어떻게 함께 지울까? (6번 주제 Pub/Sub와 연결)

## 참고 자료

- [Spring Framework — Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- [Spring Framework — Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [Spring Data Redis — Redis Cache](https://docs.spring.io/spring-data/redis/reference/redis/redis-cache.html)
- 이전 노트: [키는 언제 사라질까?](ttl-and-eviction.md) — TTL이 사라지는 경우와 축출 정책

## 정리 이력

- 2026-12-08: Claude와의 학습 대화와 확인 문제를 바탕으로 정리했다. 예시는 설명용으로 작성했다.
