# 영속성 컨텍스트는 무엇을 들고 있고, 같은 엔티티를 두 번 조회하면 왜 쿼리가 한 번만 나갈까?

[목차](README.md) · [다음: 변경 감지는 UPDATE를 어떻게 만들고, flush는 언제 일어날까?](dirty-checking-and-flush.md)

## 다루는 범위

JPA가 하는 일은 거의 다 영속성 컨텍스트에서 시작한다. 이 노트는 그 영속성 컨텍스트가 무엇을 들고 있고, 언제 생기고 사라지며, 싱글톤 Repository에서 어떻게 요청마다 따로 쓰이는지 정리한다.

- 영속성 컨텍스트의 정체: `EntityKey` → 엔티티 참조의 Map
- 1차 캐시: `findById`가 Map을 먼저 보는 이유
- 동일성 보장: JPQL은 SQL을 보내지만, 이미 있는 id면 있던 객체를 돌려준다
- 생기고 사라지는 시점: 트랜잭션 하나에 영속성 컨텍스트 하나
- 준영속: Map에서 빠진 엔티티, `detach`·`clear`·`close`
- EntityManager와 영속성 컨텍스트의 관계
- 공유 EntityManager 프록시와 `ThreadLocal`
- Spring Data JPA가 Repository 구현체를 만드는 방식

기준은 Spring Boot 3.x(Spring Data JPA, Hibernate 6)이다. 예시 엔티티 회원(`Member`)·주문(`Order`)은 설명용으로 만든 것이다.

## 시작한 질문

1. 영속성 컨텍스트는 정확히 무엇을 들고 있을까?
2. 같은 엔티티를 두 번 조회하면 왜 쿼리가 한 번만 나갈까?
3. Repository는 싱글톤이라 `EntityManager` 필드도 하나뿐인데, 동시에 들어온 요청들은 어떻게 각자 따로 쓸까?

## 내가 이해한 내용

### 1. 영속성 컨텍스트는 Map이다

영속성 컨텍스트는 결국 Map 하나다. 키는 `EntityKey`(엔티티 이름 + id)이고, 값은 그 엔티티 객체의 참조다.

```
영속성 컨텍스트 (Map)
  (Order, 1)  ──▶  Order 객체 {id = 1, address = "부산"}   ← 힙에 있는 객체
  (Member, 7) ──▶  Member 객체 {id = 7, name = "김"}
```

값은 복사본이 아니라 **코드의 변수가 가리키는 바로 그 힙 객체**를 가리키는 참조다. 그래서 코드에서 `order.changeAddress("서울")`을 하면 Map이 가리키는 객체도 같이 바뀐 상태가 된다(같은 객체니까).

이 Map에 들어 있는 엔티티를 **영속 상태**라고 부른다.

### 2. 1차 캐시: `findById`는 Map부터 본다

`em.find(Order.class, 1L)`(Spring Data의 `findById`)는 이렇게 동작한다.

1. Map에서 `(Order, 1)`을 찾는다.
2. 있으면 SQL 없이 그 객체를 돌려준다.
3. 없으면 `SELECT`로 DB에서 가져와 객체를 만들고, Map에 넣은 뒤 돌려준다.

그래서 한 트랜잭션 안에서 같은 id를 두 번 `findById`하면 SELECT는 한 번만 나간다. 이걸 1차 캐시라고 부른다.

### 3. 동일성 보장: JPQL도 있던 객체를 돌려준다

JPQL(`findByStatus`, `findAll`, `@Query`, QueryDSL)은 Map을 먼저 보지 않고 **항상 SQL을 보낸다.** Map은 id로만 찾을 수 있는데, "PAID인 주문 전부" 같은 조건은 어떤 id를 물어봐야 할지 알 수 없고, DB에 Map에 없는 주문이 더 있을 수도 있기 때문이다.

다만 결과 행을 객체로 만들 때는 Map을 본다.

```
findByStatus(PAID)
  1. SQL 전송 → 행들을 받음 (그중 하나가 id = 1)
  2. 행마다 Map 확인
       (Order, 1)이 이미 있음 → 받은 행은 버리고 있던 객체를 돌려줌
       없음 → 새 객체를 만들어 Map에 넣고 돌려줌
```

그래서 같은 트랜잭션 안에서 같은 id로 얻은 엔티티는 어떤 방법으로 가져왔든 `a == b`가 true다. 이게 동일성 보장이다. 이미 Map에 있는 객체를 새로 받은 행으로 덮어쓰지도 않는다.

| 조회 방법 | Map을 먼저 보나 | SQL |
| --- | --- | --- |
| `findById(id)` (`em.find`) | 본다 | Map에 없을 때만 |
| `findAll()`, 이름 쿼리, `@Query`, QueryDSL (JPQL) | 안 본다 | 항상. 결과는 Map 기준으로 바꿔치기 |

id 하나로 찾는 `findById`만 `em.find`이고, 조건으로 찾는 나머지는 JPQL이라고 보면 된다. SQL이 실제로 나가는지는 `logging.level.org.hibernate.SQL=debug`로 확인할 수 있다.

### 4. 트랜잭션 하나에 영속성 컨텍스트 하나

Spring에서 영속성 컨텍스트는 기본적으로 **트랜잭션이 시작될 때 만들어지고, 커밋이나 롤백으로 끝날 때 닫힌다.** 요청끼리 공유하지 않는다. 그래서 1차 캐시도 한 트랜잭션 안에서만 의미가 있다. 다른 요청이 같은 id를 조회하면 그 요청의 영속성 컨텍스트가 따로 SELECT한다.

(OSIV가 켜져 있으면 이 범위가 요청 끝까지 늘어난다. [3번 노트](lazy-loading.md)에서 정리한다.)

### 5. 준영속: Map에서 빠진 엔티티

**준영속(detached)**은 엔티티가 Map에서 빠진 상태다. 객체와 그 안의 값은 그대로 남아 있지만, 영속성 컨텍스트가 더 이상 관리하지 않는다. 그래서 값을 바꿔도 UPDATE가 나가지 않는다.

| 메서드 | 하는 일 |
| --- | --- |
| `em.detach(entity)` | 그 엔티티 하나를 Map에서 뺀다 |
| `em.clear()` | Map을 통째로 비운다 |
| `em.close()` | EntityManager를 닫는다. 안의 엔티티는 모두 준영속이 된다 |

트랜잭션이 끝나면 EntityManager가 닫히므로, 서비스 메서드가 돌려준 엔티티를 컨트롤러에서 받으면 그 엔티티는 준영속이다.

### 6. EntityManager = JPA 메서드 + 자기 영속성 컨텍스트

EntityManager와 영속성 컨텍스트는 같은 것이 아니다.

- JPA는 `EntityManager` **인터페이스**(`find`, `persist`, `merge`, `createQuery` …)만 정의한다.
- Hibernate가 그걸 구현한다(`SessionImpl`).
- 진짜 EntityManager 하나는 **JPA 메서드 구현 + 자기만의 영속성 컨텍스트 하나**를 가진다.

```
진짜 EntityManager (Hibernate SessionImpl)
  ├─ 메서드: find, persist, merge, createQuery …
  └─ 영속성 컨텍스트: (Order, 1) → …, (Member, 7) → …
```

### 7. 공유 EntityManager: 지금 스레드의 진짜 EntityManager로 넘겨준다

Repository는 싱글톤 빈이라 `em` 필드도 하나뿐이다. 그런데 요청 A와 B는 각자 자기 영속성 컨텍스트를 써야 한다. 이걸 세 부분이 나눠서 해결한다.

| 부분 | 언제 생기나 | 하는 일 |
| --- | --- | --- |
| 공유 EntityManager (프록시) | 서버가 켜질 때 한 번. `@PersistenceContext` 자리에 들어간다 | 영속성 컨텍스트가 없다. 호출을 받으면 지금 스레드의 진짜 EntityManager에게 넘긴다 |
| 진짜 EntityManager | 트랜잭션이 시작될 때마다 `JpaTransactionManager`가 새로 만든다 | 실제로 `find`를 실행하고, 자기 영속성 컨텍스트를 가진다 |
| `ThreadLocal` | 스레드마다 하나 | 그 스레드의 진짜 EntityManager를 보관한다 |

공유 EntityManager가 `find`를 받으면 하는 일을 줄이면 이렇다(설명용 코드).

```java
public <T> T find(Class<T> type, Object id) {
    EntityManager real = 지금_스레드의_ThreadLocal에서_꺼내기();  // 트랜잭션 시작 때 넣어 둔 것
    return real.find(type, id);  // 같은 메서드를 같은 인자로 부르고, 결과를 그대로 돌려준다
}
```

공유 EntityManager는 JDK 동적 프록시이고, 하는 일은 **연결해 주는 것**뿐이다. 요청 A의 스레드에서 부르면 A의 EntityManager가, B의 스레드에서 부르면 B의 EntityManager가 꺼내져서 각자 자기 영속성 컨텍스트를 쓴다. 트랜잭션이 끝나면 진짜 EntityManager는 닫히고 `ThreadLocal`에서 풀린다.

### 8. Repository 구현체는 Spring Data JPA가 만든다

`interface OrderRepository extends JpaRepository<Order, Long>`만 선언해도 동작하는 이유는 이렇다.

1. JPA 의존성을 넣으면 Spring Boot 자동 구성이 `EntityManagerFactory`를 만든다.
2. Spring Data JPA가 `JpaRepository`를 상속한 인터페이스를 찾아, `SimpleJpaRepository`를 바탕으로 구현체를 만든다.
3. `SimpleJpaRepository`의 `em` 필드에는 공유 EntityManager가 들어간다.
4. `findById(id)`는 안에서 `em.find(Order.class, id)`를 부른다.

그래서 Repository 코드에 `em`을 직접 적지 않아도, 실행할 때는 지금 스레드의 진짜 EntityManager로 연결된다. 공유 EntityManager가 생기는 계기는 `@Repository`가 아니라 `@PersistenceContext`(또는 그에 해당하는) 주입 지점이다.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
| --- | --- |
| 영속성 컨텍스트는 결국 Map 형식인가? | 맞다. `EntityKey`(엔티티 이름 + id) → 엔티티 참조다 |
| Map의 값에 실제 객체가 저장되어 있나? | 코드의 변수가 가리키는 **같은 힙 객체**의 참조가 들어 있다 |
| "닫힌다"는 건 Map에서 지워졌다는 뜻일까? | 준영속은 Map에서 빠진 상태다. 객체와 값은 남아 있고, 관리만 안 받는다 |
| EntityManager와 영속성 컨텍스트는 같은 것이다 | 다르다. EntityManager 하나 = JPA 메서드 구현 + 자기 영속성 컨텍스트 |
| 스레드마다 자기 EntityManager를 `ThreadLocal`에 갖고, 그 EntityManager를 통해 공유 프록시에 접근한다 | 앞부분은 맞고 방향이 반대다. 코드는 공유 프록시를 부르고, 프록시가 `ThreadLocal`에서 진짜 EntityManager를 꺼내 넘긴다 |
| 영속성 컨텍스트(데이터)는 요청끼리 공유하나? | 공유하는 건 프록시뿐이다. 영속성 컨텍스트는 진짜 EntityManager마다 따로다 |
| `@Repository`를 붙이면 공유 em이 생긴다 | 계기는 주입 지점(`@PersistenceContext`)이다. Spring Data JPA에서는 `SimpleJpaRepository` 안에 있다 |
| JPA 라이브러리만 등록했는데 em이 자동으로 생기나? | Spring Boot 자동 구성이 `EntityManagerFactory`와 Repository 구현체를 만들어 준다 |
| (문제 1) JPQL도 영속성 컨텍스트를 먼저 봐서 SQL을 안 보낸다 | JPQL은 항상 SQL을 보낸다. 결과 행의 id가 Map에 있으면 있던 객체로 바꿔치기할 뿐이다 |
| JPQL로 조회한 건지 어떻게 아나? | `findById`만 `em.find`이고, 조건으로 찾는 나머지(이름 쿼리, `findAll`, `@Query`, QueryDSL)는 JPQL이다 |

정리하면 "공유 em은 연결해 주는 정도"이고, "EntityManager = 메서드 + 자기 컨텍스트"로 잡으니 편했다.

### 확인 문제

**문제 1 (5지선다).** 한 트랜잭션에서 `findById(1)`을 두 번, 이어서 JPQL `findByStatus(PAID)`(결과 첫 번째가 id = 1)를 부른다. 옳은 설명은?

내 답 (첫 시도): 3번 "`findByStatus`는 영속성 컨텍스트를 먼저 보기 때문에, id = 1 주문에 대해서는 SQL을 보내지 않는다."

채점: 오답. 정답은 4번 "`a == b`와 `a == c`가 모두 true이고, SQL은 `findById`에서 1번, `findByStatus`에서 1번 나간다." Map은 id로만 찾을 수 있어서, 조건 조회인 JPQL은 일단 SQL로 DB에 물어본다. 결과는 Map에 있는 객체로 바꿔치기된다.

내 답 (재시도): `findByStatus(PAID)`(결과 id 1, 2, 3) → `findById(2)` → `findAll()`(결과 id 1~5)에서 2번 "SELECT는 2번이다. `findById(2)`는 Map에서 꺼내고, `findAll`은 SQL을 보내며, `all` 안의 id = 2 객체는 `x`와 같은 객체다."

채점: 정답. JPQL로 가져온 결과도 Map에 들어가서 `findById(2)`는 Map에서 꺼낸다. `findAll`은 id 1~3은 있던 객체를, 4·5는 새 객체를 돌려준다.

**문제 2 (서술형).** 싱글톤 `OrderQueryRepository`의 `@PersistenceContext EntityManager em` 필드는 하나뿐인데, 요청 A와 B가 동시에 `find()`를 불러도 각자 자기 영속성 컨텍스트를 쓴다. 왜 그런가?

내 답:

> 왜냐하면 repository는 jpa의 repository 를 사용하면서 프록시 객체가 만들어지고 이때 em 가 등록이된다
>
> 근데 각자의 요청에 따라 다루는 객체의 값이 달라야하기 때문에 스레드가 진행하면서 트랜잭션을 만나면 본인의 엔티티 매니저를 만든다 그래서 해당 find를 만나면 프록시에 있는 공유 em은 해당 트랜잭션이 가지고 있는 em과 연결을 해주고 그 em 을 사용해서 find 메서드를 실행한다. 그리고 트랜젹션이 끝나면 모두 반환한다

채점: 통과. 다듬을 곳은 세 가지다. ① `em` 필드에 들어 있는 것 **자체가** 공유 em(프록시)이다. 이 문제의 Repository는 직접 만든 클래스라 Spring Data의 Repository 프록시와는 상관없다. ② 진짜 EntityManager가 있는 곳은 "트랜잭션"보다 정확히 **그 스레드의 `ThreadLocal`**이다. 그래서 A와 B가 각자 자기 것을 받는다. ③ "모두 반환"은 EntityManager가 닫히고 `ThreadLocal`에서 풀리며, 안의 엔티티는 준영속이 되고 커넥션은 풀로 돌아간다는 뜻이다.

## 예제와 확인 결과

- 코드는 모두 설명용이고 실행하지 않았다.
- 공유 EntityManager의 `find` 코드는 동작을 줄여 적은 의사 코드다. 실제 클래스는 Spring ORM의 `SharedEntityManagerCreator`, 스레드 보관은 `TransactionSynchronizationManager`다.

## 남은 질문

- 이번 범위에서 물어본 것은 모두 정리했다. 이어서 본다면 두 가지다.
  - 트랜잭션 없이 공유 EntityManager를 부르면(예: `@Transactional` 없는 서비스에서 `findById`) 어떤 EntityManager가 쓰이고 언제 닫히나?
  - 벌크 연산(`@Modifying` UPDATE)은 영속성 컨텍스트를 거치지 않는다는데, 그때 Map에 남은 객체와 DB 값이 어떻게 어긋나나?

## 참고 자료

이번 공부는 Claude와 대화로 진행했다(2026-12-16 ~ 2026-12-19).

- 김영한, 인프런 "자바 ORM 표준 JPA 프로그래밍 - 기본편" - [영속성 컨텍스트 2 - 1차 캐시와 동일성 보장](https://www.inflearn.com/courses/lecture?courseId=324109&unitId=550977)
- [Spring Framework - JPA (EntityManager 주입)](https://docs.spring.io/spring-framework/reference/data-access/orm/jpa.html)
- [Spring Data JPA - Reference](https://docs.spring.io/spring-data/jpa/reference/)

## 정리 이력

- 2026-12-19: 네 주제를 이어서 공부한 뒤 확인 문제를 풀어 통과하고 정리했다.
