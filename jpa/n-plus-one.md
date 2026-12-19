# N+1은 왜 생기고, fetch join·@EntityGraph·batch size는 각각 무엇을 바꿀까?

[목차](README.md) · [이전: 지연 로딩은 프록시로 어떻게 동작하고, 트랜잭션 밖에서는 왜 예외가 날까?](lazy-loading.md)

## 다루는 범위

[3번](lazy-loading.md)에서 본 지연 로딩이 목록 조회와 만나면 쿼리가 목록 건수만큼 늘어난다. 이 노트는 그 N+1이 생기는 이유와, 고치는 세 방법이 각각 무엇을 바꾸고 무엇을 대가로 내는지 정리한다.

- N+1: 쿼리 횟수 문제, 생기는 이유
- EAGER로는 안 고쳐지는 이유(JPQL과 `em.find`의 차이)
- fetch join: `join`과 `join fetch`의 차이
- fetch join의 대가: 컬렉션의 행 증가, 페이징을 메모리에서 하기, `MultipleBagFetchException`
- batch size: N번을 IN으로 묶기
- `@EntityGraph`: LEFT JOIN으로 하는 fetch join
- 실무에서 고르는 기준

예시는 주문(`Order`)·회원(`Member`), 팀(`Team`)·회원·프로젝트이고 설명용이다.

## 시작한 질문

1. 주문 목록 하나를 조회했는데 왜 쿼리가 101번 나갈까?
2. EAGER로 바꾸면 해결될까?
3. fetch join, `@EntityGraph`, batch size는 각각 무엇을 바꿀까? 단점은 없을까?

## 내가 이해한 내용

### 1. N+1: 목록 1번 + 목록 건수만큼 N번

```java
@Transactional(readOnly = true)
public List<String> orderList() {
    List<Order> orders = orderRepository.findAll();   // SELECT * FROM orders → 주문 100건   (1번)
    return orders.stream()
        .map(o -> o.getMember().getName())            // 주문마다 회원 프록시 초기화
        .toList();                                    // SELECT * FROM members WHERE id = ? (최대 100번)
}
```

N+1은 가져오는 데이터 양이 아니라 **쿼리 횟수** 문제다. 원한 건 주문 100건과 회원 이름을 한 번에 가져오는 것이었는데, 주문 목록 1번 뒤에 주문마다 회원 SELECT가 따로 나가서 DB 왕복이 101번 생긴다.

"최대" 100번인 건 [1번](persistence-context.md)의 Map 때문이다. 회원 7이 주문 다섯 건의 주인이면 처음 한 번만 SELECT하고 나머지는 Map에서 꺼낸다. 실제 횟수는 1 + (서로 다른 회원 수)다.

### 2. 왜 생기나: 목록 쿼리는 적힌 것만, 프록시는 각자 따로

1. `findAll()`은 `select o from Order o`라서 orders 테이블만 SELECT한다. 이 시점의 JPA는 나중에 회원 이름을 쓸 거라는 걸 모른다. 그래서 각 주문의 `member` 자리에는 `member_id`만 아는 프록시가 들어간다.
2. 프록시는 자기 id만 알고, 다른 99개의 프록시가 곧 쓰일 거라는 건 모른다. 그래서 `getName()`이 불릴 때마다 각자 `WHERE id = 자기 id`로 SELECT를 보낸다.

### 3. EAGER로는 안 고쳐진다

`member`를 EAGER로 바꿔도 `findAll()`은 여전히 1 + N번이다.

1. JPQL은 적힌 대로 orders만 SELECT한다. JPQL을 SQL로 바꿀 때 EAGER 설정을 보고 조인을 붙이지 않는다.
2. 주문을 받은 뒤에야 `member`가 EAGER인 걸 보고, 프록시를 넣을 수 없으니 바로 채운다.
3. 그래서 주문마다 회원 SELECT를 그 자리에서 보낸다.

| | `findAll()` 시점 | 회원 이름을 쓸 때 | 회원을 안 쓰는 코드라면 |
| --- | --- | --- | --- |
| LAZY | 1번 | N번 | 1번 |
| EAGER | 1 + N번 | 0번 | 1 + N번 |

EAGER는 "언제 가져오느냐"만 바꾼다. 회원을 다 채워 주긴 하지만 조인으로 깔끔하게 짜 주는 게 아니라, 주문을 먼저 가져오고 돌면서 하나씩 보내는 건 똑같다. 회원이 필요 없는 코드에서도 N번이 무조건 나간다.

갈리는 기준은 목록이냐 하나냐가 아니라 **JPQL이냐 `em.find`냐**다.

| 주문 하나를 가져오는 방법 | EAGER | LAZY |
| --- | --- | --- |
| `findById(1)` (`em.find`) | Hibernate가 SQL을 직접 짜서 조인 한 번 | 주문만. 회원은 쓸 때 1번 더 |
| `findByOrderNo("A-1")` (JPQL) | 주문 1번 + 회원 1번 | 주문만. 회원은 쓸 때 1번 더 |

### 4. fetch join: JPQL에 "회원도 같이"를 직접 적는다

```java
@Query("select o from Order o join fetch o.member")
List<Order> findAllWithMember();
```

```sql
SELECT o.*, m.* FROM orders o JOIN members m ON o.member_id = m.id   -- 이 한 번으로 끝
```

주문과 회원을 한 쿼리로 가져와 둘 다 Map에 넣고, `o.member`에는 프록시가 아니라 진짜 Member를 넣는다. 그 뒤 `getName()`에서 SQL이 안 나가서 101번이 1번이 된다. `@Query`라고 자동으로 fetch되는 게 아니라 `join fetch`를 직접 적어야 한다.

| JPQL | SELECT에 들어가는 것 | `o.member` |
| --- | --- | --- |
| `join o.member m` (`left join`, `where m.name …` 포함) | 주문 컬럼만. 조인은 조건 거는 데만 쓴다 | 프록시. 쓰면 N+1 그대로 |
| `join fetch o.member` | 주문 + 회원 컬럼 | 진짜 Member |

엔티티 설정은 LAZY로 두고, 회원까지 필요한 조회에서만 fetch join을 쓴다. "기본은 LAZY, 필요한 곳에서 fetch join"이 보통의 원칙이다.

### 5. fetch join의 대가는 컬렉션에서 생긴다

기준은 쿼리가 복잡한지가 아니라 **컬렉션이 끼는지**다. ToOne(`@ManyToOne`, `@OneToOne`)은 상대가 하나라 조인해도 행 수가 그대로고, 컬렉션(`@OneToMany`, `@ManyToMany`)은 상대가 여럿이라 행이 불어난다.

```
ToOne: 주문 → 회원                       컬렉션: 팀 → 회원들
o.id | o.address | m.id | m.name         t.id | t.name | m.id | m.name
1    | 부산      | 7    | 김             1    | A팀    | 1    | 김
2    | 서울      | 12   | 이             1    | A팀    | 2    | 이
3    | 대구      | 7    | 김             1    | A팀    | 3    | 박
→ 주문 3건 = 행 3개                        2    | B팀    | 4    | 최
                                          → 팀 2개인데 행 4개
```

Hibernate는 이 4행을 받아 "A팀 = [김, 이, 박], B팀 = [최]"로 다시 묶는다. Team 객체는 `t.id`마다 하나만 만든다.

| fetch join 대상 | 대가 |
| --- | --- |
| ToOne 하나나 여러 개 | 거의 없다. 이어 붙여도, 페이징을 걸어도 괜찮다 |
| 컬렉션 하나 | 행이 컬렉션 크기만큼 늘어난다. 페이징을 걸면 메모리에서 자른다 |
| 컬렉션 둘 이상 | List 둘이면 예외. Set으로 피하면 행이 두 컬렉션의 곱만큼 늘어난다 |

**컬렉션 + 페이징.** "팀 10개"를 자르려고 SQL에 `LIMIT 10`을 붙이면, 팀 10개가 아니라 **행 10개**가 잘려서 팀 수도 모자라고 마지막 팀의 회원도 중간에 잘린다. 그래서 Hibernate는 **SQL에 LIMIT을 아예 안 붙이고**, 모든 행을 가져와 메모리에서 팀 10개를 자른다. 팀 1,000개 × 회원 50명이면 5만 행을 다 읽고 10개만 쓴다. 로그에는 경고가 남는다.

```
HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory
```

**컬렉션 둘.** 팀의 회원 3명과 프로젝트 2개를 같이 fetch join하면 3 × 2 = 6행이 나온다. 김이 두 번 나오는데, 이게 "목록에 김이 두 번 들어 있는 것"인지 "프로젝트 때문에 반복된 것"인지 구분할 수 없다. Bag(List)은 중복을 허용하는 자료구조라 반복을 지울 근거가 없다. 그래서 Hibernate는 쿼리를 보내기 전에 막는다.

```
MultipleBagFetchException: cannot simultaneously fetch multiple bags
```

잘못 묶인 데이터를 조용히 돌려주는 것보다 처음부터 실패시키는 쪽을 택한 것이다. Set으로 바꾸면 중복을 지워 맞게 묶어 주지만, SQL은 여전히 곱만큼 행을 돌려준다(회원 100명 × 프로젝트 50개 = 팀 하나에 5,000행).

컬렉션이 아니어도 걸리는 점이 두 가지 있다.

- 엔티티째 가져온다. 이름 하나만 필요해도 회원의 모든 컬럼을 가져온다. 필요한 컬럼만 원하면 DTO로 바로 조회한다.
- 화면마다 필요한 조합("주문만", "주문 + 회원", "주문 + 회원 + 배송")이 다르면 메서드가 늘어난다.

### 6. batch size: N번을 IN 쿼리로 묶는다

```yaml
spring:
  jpa:
    properties:
      hibernate:
        default_batch_fetch_size: 100   # 전체에 적용 (엔티티·필드마다 @BatchSize로도 가능)
```

코드는 그대로인데 SQL이 이렇게 바뀐다.

```
batch size 없음                              batch size 100
SELECT * FROM orders                         SELECT * FROM orders
SELECT * FROM members WHERE id = 7           SELECT * FROM members WHERE id IN (7, 12, 15, …)
SELECT * FROM members WHERE id = 12          → 끝
… (최대 100번)
→ 1 + 100번                                   → 1 + 1번
```

첫 프록시가 초기화될 때, Hibernate가 영속성 컨텍스트에서 아직 초기화 안 된 Member 프록시의 id를 최대 100개까지 모아 IN 한 번으로 같이 가져온다. 컬렉션도 같다(`WHERE team_id IN (1, 2, 3, …)`). N을 0으로 만들지는 못하고 N ÷ 100으로 줄인다. 주문 1,000건이면 1 + 10번이다.

컬렉션에서는 fetch join보다 낫다. 목록 쿼리가 바뀌지 않아 LIMIT이 그대로 들어가고, 컬렉션마다 IN 쿼리가 따로 나가서 곱하기도 없다.

### 7. `@EntityGraph`: 어노테이션으로 적는 fetch join

```java
@EntityGraph(attributePaths = {"member"})
List<Order> findAll();

@EntityGraph(attributePaths = {"member"})
List<Order> findByStatus(OrderStatus status);
```

```sql
SELECT o.*, m.* FROM orders o LEFT JOIN members m ON o.member_id = m.id
```

- 하는 일은 fetch join과 같다. JPQL을 직접 쓰지 않아도 돼서 `findAll()`이나 이름 쿼리에 그대로 붙일 수 있다.
- 조인은 항상 **LEFT JOIN**이다. 회원이 없는 주문도 결과에 나오고, 회원 컬럼은 NULL이다. `join fetch`는 쓴 대로라 그냥 쓰면 INNER JOIN이고, 회원이 없는 주문은 빠진다.
- 안에서는 fetch join이라 컬렉션에 쓰면 행 증가와 페이징 문제가 똑같이 생긴다.

LEFT JOIN이 행을 불리는 건 아니다. 짝이 없는 행마다 NULL 행이 딱 한 줄 생길 뿐이다. 행을 불리는 건 컬렉션끼리의 곱이다. 둘 다 LEFT JOIN이면 팀 하나의 행 수는 `(회원 수, 없으면 1) × (프로젝트 수, 없으면 1)`이고, 그 행마다 팀 컬럼이 반복해서 붙는다.

### 8. 고르는 기준

| | fetch join | `@EntityGraph` | batch size |
| --- | --- | --- | --- |
| 적는 곳 | JPQL (`join fetch`) | Repository 메서드 위 어노테이션 | 설정 파일이나 `@BatchSize` |
| 쿼리 수 | 1번 | 1번 | 1 + N ÷ 크기 |
| ToOne | 좋음 | 좋음 | 괜찮음 |
| 컬렉션 | 대가 큼 | 대가 큼 (같음) | 좋음 |

연관관계를 걸 때는 ToOne은 fetch join이나 `@EntityGraph`로 한 번에, 컬렉션은 batch size로 가져온다. 아니면 연관관계를 걸지 않고 id만 들고 있다가 따로 조회해서 조립한다.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
| --- | --- |
| 회원 이름만 가져오려 했는데 회원에 딸린 데이터까지 조회되는 게 N+1이다 | 데이터 양이 아니라 쿼리 횟수 문제다. 한 번에 가져올 걸 101번에 나눠 가져온다 |
| 주문 100건 쿼리는 의도대로인데 회원 이름에서 문제가 생긴 이유는? | 목록 쿼리는 orders만 가져오고, 프록시는 각자 자기 것만 SELECT한다 |
| 특정 주문 하나만 가져오면 EAGER로 회원까지 오나? | 온다. `findById`는 조인 한 번, JPQL은 따로 한 번 더 |
| `findAll`은 리스트로 받아서 EAGER여도 결과가 같다 | 리스트라서가 아니라 JPQL이라서다. 내 말로는 "발생을 안 하는 게 아니라 시점의 문제" |
| fetch 붙이면 다 해결인가? | ToOne은 거의 문제없다. 문제는 컬렉션이다 |
| ToOne과 컬렉션은 무슨 차이지? | SQL 결과 행을 보면 된다. 상대가 하나면 행 수 그대로, 여럿이면 반복된다 |
| 주문에 회원이 하나인 건 `@ManyToOne`으로 정하나? `@ManyToOne`은 Many = Member, One = Order 아닌가? | 근거는 FK 컬럼이 하나라는 테이블 구조고, 그걸 엔티티에 적은 게 어노테이션이다. 어노테이션은 붙은 클래스 쪽에서 읽어서 Many = Order, One = Member다 |
| 주문당 회원이 하나인 건 자명하니 그냥 `Member member`만 쓰지 않나? | 어노테이션이 없으면 JPA가 연관관계로 인식 못 해 서버가 안 뜬다. `@OneToOne`과도 구분해야 한다 |
| 그래서 JPA 연관관계를 잘 안 쓰는구나 | 둘 다 많이 쓴다. 탐색·fetch join을 얻고 지연 로딩·N+1을 감수할지, id만 들고 직접 조립할지 고르는 문제다 |
| 컬렉션 둘을 fetch join하면 "뭔 소리지" → 6행에서 뭐가 회원이고 프로젝트인지 파악하기 어렵다? | 컬럼은 구분된다. 핵심은 중복이다. List는 반복을 지울 근거가 없어서 에러를 낸다 |
| 그럼 억지로 가져오는 게 아니라 에러를 띄우나? | 쿼리를 보내기 전에 막는다 |
| batch size는 N+1을 완전히 해결할 수는 없지만 N을 최대한 줄인다? | 맞다. N ÷ 크기 번으로 줄인다 |
| fetch join은 복잡한 쿼리에선 거의 효과가 없다 | 효과는 있지만 컬렉션이 끼면 대가가 크다 |
| `@EntityGraph`는 LEFT JOIN인데, LEFT JOIN은 데이터가 맞아야만 가져온다? | 그건 INNER JOIN이다. LEFT JOIN은 짝이 없어도 왼쪽 행을 NULL과 함께 가져온다 |
| LEFT JOIN이라 NULL 데이터를 잔뜩 끌고 와서 행이 엄청나게 생길 수 있다 | NULL 행은 짝 없는 행마다 한 줄뿐이다. 행을 불리는 건 컬렉션끼리의 곱이다 |
| 팀은 팀대로 한 줄을 또 가져오지 않나? | 따로 한 줄이 생기지 않고, 곱해진 행마다 팀 컬럼이 같이 붙는다 |
| (문제 7) `@Query("… join o.member m")`이면 회원까지 같이 온다 | `fetch`가 없으면 SELECT에 주문 컬럼만 들어간다. `@Query`도 `join fetch`를 직접 적어야 한다 |
| (문제 8) 컬렉션 fetch join + 페이징이면 SQL에 LIMIT이 붙어 행 10개만 온다 | 그렇게 되면 결과가 틀리니까 Hibernate는 LIMIT을 아예 안 붙이고 메모리에서 자른다 |

### 확인 문제

**문제 7 (5지선다).** `member`는 LAZY, 주문 100건(회원 모두 다름), `findAll()` 후 회원 이름을 모으는 코드가 101번 나간다. 고치는 방법에 대한 옳은 설명은?

내 답 (첫 시도): 2번 "`@Query("select o from Order o join o.member m")`로 바꾸면 회원까지 같이 가져와서 쿼리가 1번이 된다."

채점: 오답. 정답은 3번 "`default_batch_fetch_size: 100`을 설정하면 orders 1번 + members IN 쿼리 1번, 총 2번이 된다." 일반 join은 SELECT에 주문 컬럼만 넣어서 `o.member`가 여전히 프록시다.

내 답 (재시도): 다섯 가지 `@Query` 중 쿼리가 1번만 나가는 것으로 4번 `select o from Order o join fetch o.member`.

채점: 정답. `join`, `left join`, `join … where m.name …`은 모두 회원이 프록시로 남아 1 + 100번이고, EAGER + `select o from Order o`는 101번이 조회 시점에 한꺼번에 나간다.

**문제 8 (서술형).** `select t from Team t join fetch t.members`에 `Page<Team>`과 `PageRequest.of(0, 10)`을 건다. 왜 문제가 되는지, 대신 어떻게 가져오는지 설명하라.

내 답:

> 이렇게 되면 fetch 로 인해서 팀의 id가 중복되어 회원의 정보가 주르륵 달린 테이블로 만들어지는데 페이지를 원하는건 팀이 중복되지 않는 팀을 기반으로 하는 페이지라서 팀이 중복되고 뭐...표현을 뭐라고 해야하지?? 팀원이 중복되지 않는 리스트가 만들어지게 된다
>
> 그래서 사실 이렇게 하려면 팀을 먼저 조회하고 따로 조회하는 방식이 제일 좋다
>
> 근데 만약 그냥 하고 싶다면 batch size 를 활용하면 된다

채점: 절반. 행이 팀 기준이 아니게 된다는 것과 batch size로 가는 방향은 맞다. 빠진 것은 Hibernate가 LIMIT 없이 전부 가져와 메모리에서 자른다는 점, 그리고 쿼리 수(팀 LIMIT 10 1번 + `Page`라서 count 1번 + 회원 IN 1번 = 3번)다.

내 답 (재시도): 팀 1,000개 × 회원 50명에서 이 호출에 대한 옳은 설명으로 2번 "SQL에 `LIMIT 10`이 붙어서 행 10개만 오고, 결과는 팀 1개(회원 10명)가 된다."

채점: 오답. 정답은 3번 "LIMIT이 붙지 않고 5만 행을 모두 가져온 뒤, 메모리에서 팀 10개를 잘라 돌려준다." 2번은 "LIMIT을 붙였다면"의 가정이고, 그 결과가 틀리니까 Hibernate가 LIMIT을 포기한다. 처음에는 "뭐여...."였고, 한 줄로 줄인 설명("컬렉션 fetch join에 페이징을 걸면 LIMIT을 안 붙이고 전부 가져와 메모리에서 자른다")으로 정리됐다.

내 답 (재시도 2): 실제로 나가는 팀 조회 SQL로 2번 `SELECT t.*, m.* FROM teams t JOIN members m ON …` (LIMIT 없음).

채점: 정답.

## 예제와 확인 결과

- 코드는 모두 설명용이고 실행하지 않았다.
- `HHH90003004` 경고는 Hibernate 6의 코드다(Hibernate 5에서는 `HHH000104`). Vlad Mihalcea의 글에 실린 Hibernate 6 로그에서 확인했다. `hibernate.query.fail_on_pagination_over_collection_fetch=true`로 이 경고를 예외로 바꿀 수 있다.
- `@EntityGraph`가 LEFT JOIN으로 나간다는 것과 batch size가 IN으로 묶는다는 것은 일반 지식으로 적었다.

## 남은 질문

- 김영한 강의 요약에 따르면 Hibernate 7.4는 조건이 맞으면 컬렉션 fetch join + 페이징을 서브쿼리로 처리하고, 조건이 어긋나면 메모리 페이징으로 돌아간다고 한다. 이번 기준(Hibernate 6)과 어떻게 다른지는 확인하지 않았다.
- 필요한 컬럼만 DTO로 바로 조회하는 방법(`select new …`, QueryDSL `Projections`)은 이번에 다루지 않았다.

## 참고 자료

이번 공부는 Claude와 대화로 진행했다(2026-12-16 ~ 2026-12-19).

- 김영한, 인프런 "자바 ORM 표준 JPA 프로그래밍 - 기본편" - [페치 조인 3 - 한계1](https://www.inflearn.com/courses/lecture?courseId=324109&unitId=551068), [페치 조인 4 - 한계2](https://www.inflearn.com/courses/lecture?courseId=324109&unitId=551069), [페치 조인 5 - 한계 극복과 BatchSize](https://www.inflearn.com/courses/lecture?courseId=324109&unitId=551070)
- [Vlad Mihalcea - The best way to use JOIN FETCH and Pagination with Spring](https://vladmihalcea.com/join-fetch-pagination-spring/)
- [Vlad Mihalcea - How to detect HHH000104 issues with hibernate.query.fail_on_pagination_over_collection_fetch](https://vladmihalcea.com/hibernate-query-fail-on-pagination-over-collection-fetch)
- [Spring Data JPA - Reference](https://docs.spring.io/spring-data/jpa/reference/)

## 정리 이력

- 2026-12-19: 네 주제를 이어서 공부한 뒤 확인 문제를 풀어 통과하고 정리했다. 네 주제 완료.
