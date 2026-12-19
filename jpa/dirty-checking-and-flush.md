# 변경 감지는 UPDATE를 어떻게 만들고, flush는 언제 일어날까?

[목차](README.md) · [이전: 영속성 컨텍스트는 무엇을 들고 있고, 같은 엔티티를 두 번 조회하면 왜 쿼리가 한 번만 나갈까?](persistence-context.md) · [다음: 지연 로딩은 프록시로 어떻게 동작하고, 트랜잭션 밖에서는 왜 예외가 날까?](lazy-loading.md)

## 다루는 범위

[1번](persistence-context.md)에서 영속성 컨텍스트가 엔티티를 Map에 들고 있다는 것까지 봤다. 이 노트는 그 Map 옆에 무엇이 더 있어서 `save()` 없이 UPDATE가 나가는지, 그 SQL이 언제 DB로 가는지 정리한다.

- 스냅샷: Map과 무엇이 다른가
- 변경 감지: flush 때 객체와 스냅샷을 비교, 기본은 모든 컬럼 UPDATE
- flush와 commit의 차이
- flush가 일어나는 세 시점, "EntityManager를 거치는 쿼리"
- 쓰기 지연과 `IDENTITY` 예외
- 한 메서드를 처음부터 끝까지 따라가 보기
- `save()`: persist와 merge, merge가 위험한 경우
- `@Transactional(readOnly = true)`

## 시작한 질문

1. `save()`를 부르지 않았는데 왜 UPDATE가 나갈까?
2. flush는 쿼리를 보내는 거라면, commit은 뭘 할까?
3. flush는 언제 일어날까?

## 내가 이해한 내용

### 1. 스냅샷: 처음 읽어 온 값의 복사본

엔티티를 DB에서 읽어 올 때, 영속성 컨텍스트는 Map에 객체를 넣는 것 말고도 **그 순간의 필드 값을 복사해 따로 둔다.** 이게 스냅샷이다(Hibernate는 `EntityEntry`의 loaded state로 들고 있다).

| | Map이 가리키는 객체 | 스냅샷 |
| --- | --- | --- |
| 정체 | 코드가 쓰는 바로 그 객체 | 읽어 온 순간의 값 복사본 |
| 코드가 값을 바꾸면 | 같이 바뀐다(같은 객체니까) | 그대로다 |
| 언제 바뀌나 | 코드가 바꿀 때마다 | flush로 UPDATE를 보낸 뒤, 보낸 값으로 갱신 |

Map이 먼저 바뀌는 게 아니다. 코드가 객체를 바꾸면, Map은 그 객체를 가리키고 있을 뿐이라 자연스럽게 바뀐 상태가 된다. 스냅샷만 가만히 있다.

### 2. 변경 감지: flush 때 객체와 스냅샷을 비교한다

flush가 일어나면 Hibernate는 Map의 엔티티마다 **지금 객체의 값과 스냅샷을 비교**한다. 다른 게 있으면 UPDATE를 만든다. 이게 변경 감지(dirty checking)다. 그래서 영속 엔티티는 값만 바꾸면 되고 `save()`가 필요 없다.

- 기본 UPDATE는 바뀐 컬럼만이 아니라 **모든 컬럼**을 SET한다. 엔티티마다 미리 만들어 둔 UPDATE 문을 재사용하기 위해서다.
- 바뀐 컬럼만 SET하고 싶으면 엔티티에 `@DynamicUpdate`를 붙인다.

### 3. flush와 commit은 다르다

- **flush**: 모아 둔 SQL을 DB로 보낸다. DB는 그 변경을 실제로 적용하지만, 아직 커밋 전이다.
- **commit**: `connection.commit()`으로 DB에 `COMMIT`을 보내 확정한다.

커밋 전에 적용된 변경은 이렇게 보인다(MVCC).

- 같은 트랜잭션 안에서는 바뀐 값이 보인다.
- 다른 트랜잭션에서는 커밋 전까지 예전 값이 보인다.
- 롤백하면 없던 일이 된다.

`@Transactional`은 SQL을 직접 쓸 때의 `BEGIN … COMMIT`과 같은 역할이다. 트랜잭션을 시작할 때 `setAutoCommit(false)`가 `BEGIN` 역할을 하고, 끝날 때 `commit()`을 부른다. flush는 그 사이에서 SQL을 보내는 일이다.

DB마다 커밋 전 변경을 들고 있는 방식은 다르다. PostgreSQL은 새 행 버전을 만들어 `xmin`(그 행을 만든 트랜잭션)으로 구분하고, MySQL InnoDB는 행을 제자리에서 바꾸고 예전 값을 undo 로그에 남긴다.

### 4. flush가 일어나는 세 시점

1. **커밋 직전**: 트랜잭션이 커밋되기 전에 반드시 flush한다.
2. **JPQL 실행 직전**(FlushMode `AUTO`): 조회할 테이블에 아직 안 보낸 변경이 있으면 먼저 flush한다. 안 그러면 DB는 바뀌기 전 값으로 조회 결과를 돌려주기 때문이다. Spring Data의 이름 쿼리, `@Query`, QueryDSL(`JPAQueryFactory(em)` → JPQL → `em.createQuery`)이 다 여기에 들어간다. `findById`(`em.find`)는 Map을 먼저 보는 조회라 여기에 들어가지 않는다.
3. **직접 부를 때**: `em.flush()`, `repository.flush()`, `saveAndFlush()`.

flush가 일어나는지를 가르는 기준은 쿼리를 어디에 적었느냐가 아니라 **실행할 때 EntityManager를 거치느냐**다.

| 쿼리 | EntityManager를 거치나 | 자동 flush |
| --- | --- | --- |
| JPQL, 이름 쿼리, `@Query`, QueryDSL | 거친다 | 된다 |
| 네이티브 쿼리(`em.createNativeQuery`, `@Query(nativeQuery = true)`) | 거친다 | 어떤 테이블을 읽는지 몰라서, JPA 방식으로 띄운 Hibernate는 보통 전부 flush한다 |
| JdbcTemplate, MyBatis | 안 거친다 | 안 된다 |

JdbcTemplate과 MyBatis는 JPA와 같은 커넥션·같은 트랜잭션을 쓰지만, EntityManager를 모르니 flush를 일으킬 수 없다. 그래서 JPA로 바꾼 값을 MyBatis로 바로 읽어야 하면, 읽기 전에 `flush()`를 직접 불러야 한다.

flush는 영속성 컨텍스트를 **비우지 않는다.** flush 뒤에도 엔티티는 그대로 영속 상태이고, 이후 변경도 계속 감지된다.

### 5. 쓰기 지연

`persist`도 바로 INSERT하지 않는다.

1. 객체를 Map에 넣는다.
2. 스냅샷을 뜬다.
3. INSERT를 쓰기 지연 저장소(Hibernate `ActionQueue`)에 넣어 둔다.

flush 때 모아 둔 SQL이 INSERT, UPDATE 순서로 나간다. 모아서 보내니 JDBC 배치로 묶을 수도 있다.

예외가 **`IDENTITY` 전략**이다. id를 DB의 auto increment가 만들면, INSERT를 해 봐야 id를 알 수 있다. 그런데 Map의 키에는 id가 필요하다. 그래서 `persist` 순간 INSERT가 바로 나가고, INSERT를 배치로 묶을 수도 없다.

### 6. 한 메서드를 처음부터 끝까지 따라가 보기

```java
@Transactional
public void change() {
    Order a = orderRepository.findById(1L).get();         // DB: address = "부산"
    a.changeAddress("서울");
    List<Order> list = orderRepository.findByStatus(PAID); // JPQL, orders 조회
    a.changeAddress("부산");
}
```

| 단계 | 객체 `a` | 스냅샷 | 나가는 SQL |
| --- | --- | --- | --- |
| `findById(1)` | 부산 | 부산 | SELECT |
| `changeAddress("서울")` | 서울 | 부산 | 없음 |
| `findByStatus` 직전 flush | 서울 | 서울로 갱신 | UPDATE … '서울', 이어서 SELECT |
| `changeAddress("부산")` | 부산 | 서울 | 없음 |
| 커밋 직전 flush | 부산 | 부산으로 갱신 | UPDATE … '부산' |
| 커밋 | | | COMMIT |

중간 flush가 없었다면, 커밋 직전 비교가 "부산 vs 부산"이라 UPDATE는 0번이었다. 중간 flush가 스냅샷을 "서울"로 갱신해서 2번이 된다.

### 7. `save()`: persist와 merge

Spring Data JPA의 `save()`를 줄이면 이렇다.

```java
public <S extends T> S save(S entity) {
    if (entityInformation.isNew(entity)) {   // id == null → 새 엔티티
        em.persist(entity);
        return entity;
    } else {                                 // id != null → 이미 있는 엔티티
        return em.merge(entity);
    }
}
```

`save()`는 Map도 DB도 보지 않는다. **넘어온 객체의 `@Id` 필드가 null인지만 본다.** id가 null이면 DB에도 Map에도 있을 수 없는 새 엔티티라고 확신할 수 있어서 persist로 간다. 그래서 `new Order()`로 만든 객체라도 `setId(1L)`을 하면 merge로 간다.

| | 대상 찾기 | Map에 들어가는 것 | 나가는 SQL |
| --- | --- | --- | --- |
| persist | 없음 | 넘긴 객체 그 자체 | flush 때 INSERT |
| merge | Map 확인, 없으면 SELECT | DB에서 불러온 객체 (넘긴 객체는 값만 복사) | SELECT, 그리고 flush 때 UPDATE |

merge의 순서는 이렇다.

```
merge(넘어온 객체 {id = 1, 서울, null, null, null})
  1. 대상 찾기: Map에서 (Order, 1)을 찾음
       있으면 → 그 객체가 대상
       없으면 → SELECT로 DB에서 가져와 Map에 넣고, 그 객체가 대상
  2. 덮어씌우기: 넘어온 객체의 값을 대상 객체에 전부 복사 (null도 복사)
  3. 대상 객체(영속)를 돌려줌. 넘어온 객체는 그대로 준영속
```

넘긴 객체를 Map에 넣지 않고 값을 복사하는 이유는 동일성 보장이다. 같은 id의 영속 객체가 이미 Map에 있을 수 있는데, 같은 id에 객체가 둘이 될 수는 없다.

그래서 merge로 수정하면 위험하다.

- 요청에 없던 필드가 null로 복사돼서 DB 값이 지워진다(NOT NULL 컬럼이면 오류).
- 돌려받은 객체가 아니라 넘긴 객체를 계속 고치면 반영되지 않는다. 변경 감지는 Map에 있는 객체만 본다.

수정은 `findById`로 영속 엔티티를 가져와 바꿀 값만 바꾸는 쪽(변경 감지)이 안전하다.

id를 DB가 만드는(`@GeneratedValue`) 엔티티에 id를 직접 넣고 merge했는데 DB에 그 행이 없으면, Hibernate 6.6부터는 "다른 트랜잭션이 지웠다"고 보고 `OptimisticLockException`을 던진다. 그 전에는 새 행을 INSERT했다.

### 8. `@Transactional(readOnly = true)`

- FlushMode가 `MANUAL`이 되어 자동 flush가 없다. 그래서 값을 바꿔도 UPDATE가 나가지 않는다.
- 엔티티를 읽기 전용으로 읽어서 스냅샷을 남기지 않는다. Map(1차 캐시)은 그대로 쓴다.
- 커넥션도 읽기 전용으로 표시한다. 읽기 복제본으로 보내는 라우팅에 쓸 수 있고, DB에 따라 쓰기를 막거나(PostgreSQL) 트랜잭션 id 발급을 건너뛴다(MySQL InnoDB).

얻는 것은 세 가지다. 스냅샷과 비교를 생략하는 성능, 실수로 값을 바꿔도 UPDATE가 안 나가는 안전, "이 메서드는 읽기만 한다"는 의도 표시.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
| --- | --- |
| 영속성 컨텍스트는 Map에 객체를 저장하기만 하나? 스냅샷도 뜬다는 건가? | 둘 다 한다. Map은 객체를 가리키고, 스냅샷은 읽어 온 순간의 값 복사본이다 |
| Map을 먼저 변경하고 스냅샷이랑 비교한다 | 코드가 객체를 바꾸면, Map은 그 객체를 가리키고 있어서 같이 바뀐 상태가 된다. 스냅샷만 그대로다 |
| flush면 DB는 일단 데이터로 반영하는 거 아닌가? | 반영한다. 다만 커밋 전이라 같은 트랜잭션에서만 보이고, 롤백하면 사라진다. 직접 쓰는 `BEGIN … COMMIT`과 같다 |
| 개발자가 따로 만든 쿼리는 무조건 flush가 일어난다 | 기준은 EntityManager를 거치느냐다. JdbcTemplate·MyBatis는 flush를 일으키지 않는다 |
| JPQL·QueryDSL이 flush를 일으키는 건 Repository에 메서드를 등록해서다 | 등록 위치가 아니라, 실행할 때 `em.createQuery`처럼 EntityManager를 부르기 때문이다 |
| 스냅샷은 쿼리가 나가기 전까지 안 바뀌나? | 맞다. flush로 UPDATE가 나가면 보낸 값으로 갱신된다 |
| merge는 Map 객체에 합친다(덮어씌운다)? | 넘긴 객체의 값을 같은 id의 영속 객체에 복사한다. 대상이 없으면 DB에서 불러오고, DB에도 없으면 새로 만들 수 있어서 "덮어씌운다"만으로는 어색했다 |
| merge가 Map에 들여보내는 건 넘긴 객체다 | 객체가 아니라 값이다. 넘긴 객체는 준영속으로 남는다 |
| persist도 값을 복사해서 넣나? | persist는 넘긴 객체를 통째로 Map에 넣는다 |
| persist 전에 null 체크를 하는 이유가 있을 것 같다 | id가 null이면 DB에도 Map에도 있을 수 없어서, 새 엔티티라고 확신할 수 있다 |
| readOnly면 스냅샷을 안 쓰나? 그러면 왜 쓰나? | 스냅샷을 안 남기고 Map은 쓴다. 성능·실수 방지·의도 표시 때문에 쓴다 |
| (문제 4) `save()`는 Map에 그 id가 없으면 null로 판단해 persist한다 | Map이 아니라 넘긴 객체의 id 필드를 본다. id를 채웠으면 merge다 |
| merge는 Map에 없으면 값을 또 가져오나? | 가져온다. 덮어씌울 영속 객체가 필요해서 SELECT한 뒤 Map에 넣는다 |

### 확인 문제

**문제 3 (5지선다).** `findById(1)`(DB 주소 "부산") → `changeAddress("서울")` → JPQL `findByStatus(PAID)` → `changeAddress("부산")`. 메서드가 끝날 때까지 일어나는 일은?

내 답: 3번 "UPDATE는 2번이다. `findByStatus` 직전 flush에서 '서울'로, 커밋 직전 flush에서 '부산'으로 나간다."

채점: 정답. JPQL 직전 flush가 스냅샷을 "서울"로 갱신해서, 커밋 직전 비교가 "부산 vs 서울"이 된다. flush는 커밋이 아니라 다른 트랜잭션에는 "서울"이 안 보이고, 영속성 컨텍스트를 비우지도 않는다.

**문제 4 (서술형).** 주문 id와 새 주소만 받아 배송지를 바꾸는 두 방식. A는 `new Order()`에 `setId(id)`, `setAddress(address)` 후 `save()`, B는 `findById(id)`로 가져와 `changeAddress(address)`. 각각의 동작과 A가 위험한 이유는?

내 답:

> A 요청은 id 가 새롭기 때문에 map 객체에 해당 id를 가진 객체가 없기 떄문에 null 판단을 하여 persist가 발생하여 map에 해당 id 를 가진 객체 클래스가 함께 저장될 것이다
>
> B 요청은 find 하면 map 객체에 해당 객체에 대한 값이 등록이 되고 스냅샷이 함께 진행된다. 그 당시의 최초에 불러와씅ㄹ때의 값을 저장하고 변경을 하면 map 객체와 연결된 값이 변경이 되면서 트랜잭션이 종료됨에 따라 map 객체가 보는 애의 값과 스냅샷의 값을 비교하여 update 쿼리가 발생한다

채점: B는 맞고 A가 틀렸다. `save()`는 Map이 아니라 넘긴 객체의 id 필드를 보는데, `setId`로 채웠으니 merge다. merge는 SELECT로 영속 엔티티를 가져와 넘긴 객체의 값을 전부 복사하므로, 요청에 없던 상태·금액·회원이 null로 덮여 UPDATE된다.

내 답 (재시도): `new Order()`에 `setId(5L)`, `setAddress("서울")` → `saved = save(order)` → `order.setAddress("대구")`에서 2번 "merge를 부른다. SELECT로 id = 5를 가져와 넘긴 객체의 값을 복사하고, 커밋 때 address = '서울', amount = NULL로 UPDATE가 나간다. 마지막 `order.setAddress("대구")`는 반영되지 않는다."

채점: 정답. 영속 객체는 돌려받은 `saved`이고 `order`는 준영속이라, `order`에 바꾼 "대구"는 변경 감지 대상이 아니다. 내 말로 정리하면 "준영속 상태의 값이니까"다.

## 예제와 확인 결과

- 코드는 모두 설명용이고 실행하지 않았다. `save()` 코드는 Spring Data JPA `SimpleJpaRepository`의 동작을 줄여 적은 것이다.
- Hibernate 6.6의 merge 변경(`@GeneratedValue` id 또는 `@Version`이 있는 엔티티가 준영속으로 판단되는데 행이 없으면 `OptimisticLockException`, 그 전에는 다시 INSERT)은 Hibernate 포럼의 6.6 업그레이드 관련 답변에서 확인했다. 마이그레이션 가이드 원문은 확인하지 못했다.
- 네이티브 쿼리의 자동 flush는 JPA 방식으로 띄운 Hibernate 기준의 일반적인 설명이다. 읽는 테이블(query space)을 지정하면 그 테이블과 관련된 것만 flush한다고 한다. 직접 확인하지 않았다.

## 남은 질문

- 이번 범위에서 물어본 것은 모두 정리했다. 이어서 본다면 `@Version`을 쓰는 낙관적 락이 변경 감지 UPDATE와 어떻게 맞물리는지다.

## 참고 자료

이번 공부는 Claude와 대화로 진행했다(2026-12-16 ~ 2026-12-19).

- 김영한, 인프런 "자바 ORM 표준 JPA 프로그래밍 - 기본편" - [플러시](https://www.inflearn.com/courses/lecture?courseId=324109&unitId=550981), [네이티브 SQL과 JDBC 직접 사용](https://www.inflearn.com/courses/lecture?courseId=324109&unitId=551053)
- [Hibernate ORM 6.6 Migration Guide](https://docs.hibernate.org/orm/6.6/migration-guide/)
- [Hibernate 포럼 - OptimisticLockException when manually setting the ID for the entity](https://discourse.hibernate.org/t/optimisticlockexception-when-manually-setting-the-id-for-the-entity/10975)
- [Vlad Mihalcea - How do JPA and Hibernate define the AUTO flush mode](https://vladmihalcea.com/how-do-jpa-and-hibernate-define-the-auto-flush-mode/)

## 정리 이력

- 2026-12-19: 네 주제를 이어서 공부한 뒤 확인 문제를 풀어 통과하고 정리했다.
