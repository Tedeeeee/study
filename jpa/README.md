# JPA

[전체 목차](../README.md)

JPA가 객체와 DB 사이에서 무슨 일을 하는지 공부한다. 중심은 영속성 컨텍스트이고, 변경 감지·지연 로딩·N+1이 모두 여기서 이어진다. 기준은 Spring Boot 3.x(Spring Data JPA, 구현체 Hibernate 6)이다. 예시 엔티티는 모두 설명용으로 만든 커머스 회원(`Member`)·주문(`Order`)·주문 상품(`OrderItem`)이다.

## 읽는 순서

1. [영속성 컨텍스트는 무엇을 들고 있고, 같은 엔티티를 두 번 조회하면 왜 쿼리가 한 번만 나갈까?](persistence-context.md)
   - `EntityKey` → 엔티티의 Map, 1차 캐시와 동일성 보장(JPQL도 있던 객체를 돌려줌), 트랜잭션 하나에 하나, 준영속, EntityManager와 공유 EntityManager 프록시를 정리한다.
2. [변경 감지는 UPDATE를 어떻게 만들고, flush는 언제 일어날까?](dirty-checking-and-flush.md)
   - 스냅샷과 변경 감지, flush와 commit, flush의 세 시점과 EntityManager를 거치는 쿼리, 쓰기 지연과 `IDENTITY`, `save()`의 persist·merge, `readOnly`를 정리한다.
3. [지연 로딩은 프록시로 어떻게 동작하고, 트랜잭션 밖에서는 왜 예외가 날까?](lazy-loading.md)
   - 1:N 매핑과 어노테이션 읽는 법, 기본 fetch 전략, 프록시와 `getId()`, 컬렉션의 `PersistentBag`, `LazyInitializationException`, OSIV와 커넥션, 트랜잭션이 스레드에 묶는 것을 정리한다.
4. [N+1은 왜 생기고, fetch join·@EntityGraph·batch size는 각각 무엇을 바꿀까?](n-plus-one.md)
   - N+1이 생기는 이유, EAGER로 안 고쳐지는 이유(JPQL과 `em.find`), `join`과 `join fetch`, 컬렉션 fetch join의 행 증가·메모리 페이징·`MultipleBagFetchException`, batch size, `@EntityGraph`를 정리한다.

## 공부 계획

주제를 통과하면 체크하고, 노트를 위 "읽는 순서"에 올린다.

**영속성 컨텍스트** — 스터디 발표 "save()를 부르지 않았는데 UPDATE가 나가고, 주문 목록 하나를 조회했는데 쿼리가 101번 나간다면, JPA는 안에서 무슨 일을 하고 있을까요?"를 함께 준비한다.

- [x] 1. 영속성 컨텍스트 — 무엇을 들고 있고 언제 생기고 사라지나, 1차 캐시와 동일성 보장
- [x] 2. 변경 감지와 flush — 스냅샷 비교, 쓰기 지연, flush 시점과 `@Transactional` 커밋
- [x] 3. 지연 로딩 — 프록시가 동작하는 방식, 트랜잭션 밖의 `LazyInitializationException`, OSIV
- [x] 4. N+1 — 생기는 이유, fetch join·`@EntityGraph`·batch size, 컬렉션 fetch join과 페이징

## 기록 기준

- 설명을 듣고 문제를 풀어 통과한 뒤 노트를 쓰고, "확인 문제와 내 답"을 남긴다.
- 이번에는 네 주제 설명을 먼저 다 듣고, 마지막에 주제마다 두 문제씩(5지선다 하나, 서술형 하나) 모두 8문제를 풀었다(2026-12-19).
- 예제는 모두 설명용이고 실행하지 않았다. 실행했다면 버전과 환경을 적는다.
- 공식 문서로 확인한 내용과 일반 지식으로 적은 내용을 노트의 "예제와 확인 결과"에서 나눠 적는다.
