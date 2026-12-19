# 지연 로딩은 프록시로 어떻게 동작하고, 트랜잭션 밖에서는 왜 예외가 날까?

[목차](README.md) · [이전: 변경 감지는 UPDATE를 어떻게 만들고, flush는 언제 일어날까?](dirty-checking-and-flush.md) · [다음: N+1은 왜 생기고, fetch join·@EntityGraph·batch size는 각각 무엇을 바꿀까?](n-plus-one.md)

## 다루는 범위

엔티티끼리 연관관계를 걸면, 연관된 엔티티를 언제 가져올지 정해야 한다. 이 노트는 연관관계를 적는 법, 지연 로딩이 프록시와 Hibernate 컬렉션으로 동작하는 방식, 트랜잭션 밖에서 예외가 나는 이유와 OSIV를 정리한다.

- 1:N 연관관계 매핑: `@ManyToOne`과 `@OneToMany(mappedBy)`, 어노테이션을 읽는 방향
- 기본 fetch 전략: ToOne은 EAGER, ToMany는 LAZY
- 프록시: id만 들고 있다가 처음 쓸 때 초기화, `getId()`는 초기화 안 함
- 컬렉션 지연 로딩: `PersistentBag`
- 트랜잭션 밖의 `LazyInitializationException`
- OSIV와 커넥션
- 트랜잭션이 스레드에 묶어 두는 것들

예시는 회원(`Member`)·팀(`Team`), 주문(`Order`)·회원이고 설명용이다.

## 시작한 질문

1. 나(회원)와 팀이 N:1이면 양쪽 클래스에 연관관계를 어떻게 적어야 할까?
2. 지연 로딩이면 연관된 엔티티 자리에 무엇이 들어 있을까?
3. 트랜잭션 밖에서는 왜 예외가 날까? OSIV는 뭘까?

## 내가 이해한 내용

### 1. 1:N 연관관계 매핑

```java
@Entity
public class Member {
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "team_id")
    private Team team;              // 연관관계의 주인: team_id 컬럼을 관리
}

@Entity
public class Team {
    @OneToMany(mappedBy = "team")
    private List<Member> members = new ArrayList<>();  // 읽기 전용: Member.team이 주인
}
```

- FK(`team_id`)가 있는 쪽, `Member.team`이 **연관관계의 주인**이다. 이 필드를 바꿔야 DB의 `team_id`가 바뀐다.
- `Team.members`는 `mappedBy`로 "주인은 `Member.team`"이라고 알려 주는 **읽기 전용** 필드다. 필요 없으면 아예 안 만들어도 된다(단방향).

어노테이션은 **그 어노테이션이 붙은 클래스 쪽에서** 읽는다.

```
@ManyToOne (Order 클래스 안)   Many = 지금 클래스 Order,  One = 필드 타입 Member
@OneToMany (Member 클래스 안)  One  = 지금 클래스 Member, Many = 필드 타입 List<Order>
```

"주문당 회원은 하나"가 당연해 보여도 어노테이션은 꼭 붙여야 한다. 엔티티 타입 필드에 어노테이션이 없으면 JPA가 연관관계로 인식하지 못해 서버가 켜질 때 오류가 난다. 필드 모양(`Member member`)이 같은 `@ManyToOne`과 `@OneToOne`을 구분할 수도 없다.

연관관계 대신 id만 들고 있는 방식(`private Long memberId;`)도 많이 쓴다. 지연 로딩·N+1·준영속 예외를 신경 쓸 일이 없는 대신, 필요할 때마다 직접 조회해서 조립해야 한다. 어느 쪽을 감수할지 고르는 문제다. 흔한 절충은 이렇다.

- `@ManyToOne`은 LAZY로 건다.
- `@OneToMany` 양방향은 꼭 필요할 때만 만든다.
- 서로 다른 도메인끼리는 id로만 참조한다.

### 2. 기본 fetch 전략

| 어노테이션 | 기본값 |
| --- | --- |
| `@ManyToOne`, `@OneToOne` | EAGER (즉시 로딩) |
| `@OneToMany`, `@ManyToMany` | LAZY (지연 로딩) |

흔한 설명은 "상대가 한 행뿐이라 같이 가져와도 싸다"는 것이다. 실무에서는 ToOne도 LAZY로 바꿔 둔다. EAGER는 [4번](n-plus-one.md)에서 보듯 JPQL에서 N+1을 그대로 일으키고, 안 쓰는 코드에서도 조회가 나가기 때문이다.

EAGER로 `findById(member)`를 하면 `em.find`가 회원과 팀을 조인 한 번으로 가져와서 둘 다 Map에 넣는다.

### 3. 프록시: id만 들고 있다가 처음 쓸 때 초기화

LAZY인 `@ManyToOne` 자리에는 진짜 `Team` 대신 **Hibernate 프록시**가 들어간다.

- `Team`을 상속한 하위 클래스로, Hibernate가 ByteBuddy로 만든다.
- 처음부터 **id**와 자기를 만든 EntityManager(세션) 참조를 들고 있다. id는 members 행의 `team_id`로 이미 알고 있다.
- 프록시가 모르는 값을 처음 물으면(`getName()` 등) 초기화한다. Map에서 `(Team, 3)`을 찾고, 없으면 SELECT해서 진짜 Team을 연결한 뒤, 그 뒤로는 진짜 객체에게 넘긴다.
- `getId()`는 이미 아는 값이라 초기화하지 않는다.

```
findById(7) 직후    member.team = Team 프록시 {id = 3, 진짜 = 없음}
getName() 처음 호출  → SELECT … FROM teams WHERE id = 3
                    member.team = Team 프록시 {id = 3, 진짜 = Team 객체}
```

### 4. 컬렉션 지연 로딩: `PersistentBag`

`Team.members` 같은 컬렉션 자리에는 프록시가 아니라 **Hibernate의 List 구현체 `PersistentBag`**이 들어간다. 엔티티에 `= new ArrayList<>()`라고 적어 둬도, 조회된 엔티티의 필드에는 `PersistentBag`이 들어 있다.

ToOne과 갈리는 이유는 필드 타입이다. ToOne 필드는 엔티티 타입이라 그 하위 클래스인 프록시가 들어가고, ToMany 필드는 `List`라 Hibernate가 만든 `List`가 들어간다.

```
team.members = PersistentBag {채워짐 = 아니오}
size() 처음 호출 → SELECT … FROM members WHERE team_id = ?
team.members = PersistentBag {채워짐 = 예, [Member 1, Member 2, …]}  ← 이 회원들도 Map에 들어감
```

| 동작 | SQL |
| --- | --- |
| `team.getMembers()`: List 객체(참조) 받기 | 안 나간다 |
| `Hibernate.isInitialized(members)` | 안 나간다 |
| `members.add(member)` (`mappedBy` 쪽 Bag) | 안 나간다. 기억해 뒀다가 나중에 채울 때 합친다 |
| `size()`, `isEmpty()`, `get()`, `contains()`, 반복문 | 나간다. 전부 불러온다 |

Bag은 중복을 허용해서 `add`할 때 확인할 게 없다. `Set`이면 중복을 확인해야 해서 `add`만 해도 전부 불러온다.

결국 컬렉션은 **쓰면 거의 무조건 나간다.** 지연 로딩이 아껴 주는 건 "안 쓰는 경우"의 조회이고, 쓰더라도 처음 한 번만 나간다.

### 5. 트랜잭션 밖의 `LazyInitializationException`

```java
@Transactional(readOnly = true)
public Member getMember(Long id) { return memberRepository.findById(id).get(); }

// Controller (OSIV 꺼짐)
Member member = memberService.getMember(7L);
member.getName();              // 괜찮다: 회원은 진짜 객체
member.getTeam();              // 괜찮다: 프록시를 받기만 함
member.getTeam().getId();      // 괜찮다: 프록시가 이미 아는 id
member.getTeam().getName();    // 예외
```

```
LazyInitializationException: could not initialize proxy [Team#3] - no Session
```

트랜잭션이 끝나 프록시를 만든 EntityManager가 닫혔는데, 프록시가 그 EntityManager로 초기화하려 해서 난다. 프록시는 새 EntityManager를 열지 않는다. 기준은 "밖에서 추가 작업을 하느냐"가 아니라 **프록시가 모르는 값을 꺼내느냐**다.

고치는 법은 트랜잭션 안에서 필요한 걸 다 준비하는 것이다.

- 트랜잭션 안에서 DTO로 바꿔서 돌려준다.
- fetch join으로 처음부터 같이 가져온다([4번](n-plus-one.md)).

### 6. OSIV (Open Session In View)

Spring Boot는 기본값이 `spring.jpa.open-in-view=true`다.

```
요청 시작 ── EntityManager 열림 (OSIV) ─────────────────────────── 요청 끝: 닫힘, 커넥션 반납
               └ getMember() ── 트랜잭션 시작 … 커밋 ┘
                                                    getName() → 열려 있는 EM으로 SELECT
                                                    외부 API 3초 → 커넥션 계속 붙잡음
```

- `OpenEntityManagerInViewInterceptor`가 요청이 들어올 때 EntityManager를 열어 스레드에 묶고, 요청이 끝날 때 닫는다.
- `@Transactional`은 이 EntityManager를 이어서 쓴다. **트랜잭션은 여전히 서비스 메서드가 끝날 때 커밋된다.** 요청 끝까지 늘어나는 건 EntityManager(영속성 컨텍스트)뿐이다.
- 그래서 컨트롤러에서 `getName()`을 불러도, 열려 있는 EntityManager로 SELECT해서 예외가 안 난다. 이 조회는 트랜잭션 밖에서 실행된다.

대가는 커넥션이다. EntityManager는 처음 DB 작업을 할 때 잡은 커넥션을 **요청이 끝날 때까지** 쥐고 있다. 컨트롤러에서 느린 외부 API를 부르면 그동안 커넥션이 반납되지 않는다. 요청이 몰리면 커넥션 풀(기본 10개)이 금방 바닥나고, 다른 요청은 커넥션을 기다린다([Spring 4장](../spring/transaction-and-db.md)의 "스레드 200개, 연결 10개"와 같은 문제). Boot도 켜질 때 `spring.jpa.open-in-view is enabled by default` 경고를 남긴다. 트래픽이 많은 API는 보통 끈다.

### 7. 트랜잭션이 스레드에 묶어 두는 것

JPA 트랜잭션이 시작되면 `TransactionSynchronizationManager`의 `ThreadLocal`에 이런 것들이 들어간다.

| 묶이는 것 | 키 | 쓰임 |
| --- | --- | --- |
| EntityManagerHolder | EntityManagerFactory | 공유 EntityManager가 진짜 EntityManager를 꺼낸다 |
| ConnectionHolder | DataSource | 같은 커넥션이라 JdbcTemplate·MyBatis도 같은 트랜잭션에 들어온다 |
| 트랜잭션 정보 | | 이름, `readOnly`, 격리 수준, 활성 여부 |
| 동기화 콜백 | | 커밋 전후에 할 일(예: `@TransactionalEventListener`) |

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
| --- | --- |
| 나와 팀이 1:N이면 양쪽에 어떻게 적어야 하나? | `Member.team`에 `@ManyToOne` + `@JoinColumn`(주인), `Team.members`에 `@OneToMany(mappedBy = "team")`(읽기 전용) |
| 왜 `@ManyToOne`은 기본이 EAGER일까? | 상대가 한 행뿐이라는 게 흔한 설명이다. 실무에서는 LAZY로 바꾼다 |
| 내가 나의 팀을 조회할 때(EAGER) 한 번에 Map에 매핑되나? | `findById`(`em.find`)면 조인 한 번으로 회원과 팀이 둘 다 Map에 들어간다 |
| OSIV가 뭐야? | EntityManager를 요청 끝까지 열어 두는 설정이다. 내 말로는 "범위 내부에서 작업하는 게 맞다" |
| EntityManager가 열려 있는 동안 DB 연결을 쥐고 있다? 트랜잭션이 스레드에 저장하는 건 커넥션, EntityManager 말고 또 뭐가 있나? | 트랜잭션 정보와 동기화 콜백까지 넷이다 |
| 프록시와 컬렉션이 "대충은 가는데 명확하게 분리는 안 된다" | 필드 타입으로 나뉜다. 엔티티 타입이면 하위 클래스 프록시, `List`면 Hibernate의 `PersistentBag` |
| 그 List는 우리가 아는 컬렉션의 List가 아니라 Hibernate의 List인가? | 맞다. `java.util.List`를 구현한 `PersistentBag`이다 |
| `getMembers()`만 해도 지연 로딩이 일어나나? | 참조만 받는 거라 안 일어난다. 안을 볼 때(`size()` 등) 일어난다 |
| `PersistentBag`이라서 쿼리 없이 할 수 있는 일은? | 참조 받기, `isInitialized`, `mappedBy` 쪽 `add` 정도로 단순하다. 그래서 "쓰면 거의 무조건 나간다" |
| (문제 5) `getId()`도 초기화가 필요해서 먼저 예외가 난다 | 프록시는 FK 값으로 id를 이미 알고 있어서 `getId()`는 초기화하지 않는다 |
| 밖에서 단순 조회하면 괜찮고, 추가 작업이 있어야 예외가 난다 | 기준은 프록시가 모르는 값을 꺼내느냐다. `getName()`도 단순 조회지만 예외가 난다 |
| (문제 6) OSIV를 켜면 요청 범위를 트랜잭션 범위로 본다 | 트랜잭션은 그대로 서비스 메서드에서 끝난다. 요청 끝까지 가는 건 EntityManager뿐이다 |

### 확인 문제

**문제 5 (5지선다).** `member`는 LAZY, OSIV는 꺼짐. 서비스의 `@Transactional(readOnly = true)` `getOrder(1L)`이 돌려준 주문으로 컨트롤러에서 `order.getMember().getId()`와 `order.getMember().getName()`을 부른다. 옳은 설명은?

내 답 (첫 시도): 5번 "`getId()`와 `getName()` 모두 프록시 초기화가 필요해서, `getId()`에서 먼저 `LazyInitializationException`이 난다."

채점: 오답. 정답은 2번 "`getId()`는 프록시가 들고 있는 id를 돌려줘서 예외가 나지 않고, `getName()`에서 `LazyInitializationException`이 난다." 프록시는 만들어질 때 orders 행의 `member_id`로 id를 이미 알고 있다.

내 답 (재시도): `getMember(7L)` 뒤 (가) `member.getName()` (나) `member.getTeam()` (다) `getTeam().getId()` (라) `getTeam().getName()` 중 예외가 나는 줄을 모두 고르는 문제에서 4번 "(라)만".

채점: 정답. 회원은 `findById`로 가져온 진짜 객체이고, (나)는 프록시를 받기만 하고, (다)는 프록시가 아는 id다.

**문제 6 (서술형).** 같은 코드에서 `open-in-view: true`로 바꾸고, 컨트롤러에서 `getTeam().getName()` 뒤 3초 걸리는 외부 API를 부른다. 왜 예외가 안 나는지, 트래픽이 많을 때 왜 문제가 되는지 설명하라.

내 답:

> osiv 를 키면 트랜잭션이 붙은 메서드에서 뿐만 아니라 요청 자체 범위를 트랜잭션 범위로 보고 엔티티 매니저의 기능이 이어져 간다. 심지어 db 커넥션도 같이 딸려간다
>
> 그래서 외부 api 를 호출하면 위에서 사용한 db 커넥션을 물고 있는다 그리고 getName 시점은 몰라

채점: 거의 통과. EntityManager가 요청 끝까지 살아 있고 커넥션이 외부 API 동안 붙잡힌다는 건 정확하다. 고칠 점은 트랜잭션은 그대로 서비스에서 커밋되고 늘어나는 건 EntityManager뿐이라는 것. 빠진 점은 `getName()` 때 프록시가 아직 열려 있는 EntityManager로 SELECT해서 초기화한다는 것(트랜잭션 밖 조회)이다.

## 예제와 확인 결과

- 코드는 모두 설명용이고 실행하지 않았다.
- 예외 메시지 `could not initialize proxy [Team#3] - no Session`의 형식과 OSIV 경고 문구는 일반적으로 알려진 Hibernate·Spring Boot 동작을 적은 것이다. 직접 띄워 확인하지 않았다.
- 프록시를 ByteBuddy로 만든다는 것, `getId()`가 초기화하지 않는다는 것은 Hibernate 6 기준의 일반 지식이다.

## 남은 질문

- 이번 범위에서 물어본 것은 모두 정리했다. 이어서 본다면 [Spring 8장](../spring/aop-proxy.md)의 `final` 함정이 Hibernate 프록시에도 생기는지(엔티티 메서드나 클래스에 `final`을 붙이면 지연 로딩이 어떻게 되는지)다.

## 참고 자료

이번 공부는 Claude와 대화로 진행했다(2026-12-16 ~ 2026-12-19).

- 김영한, 인프런 "자바 ORM 표준 JPA 프로그래밍 - 기본편" - [즉시 로딩과 지연 로딩 1 - 기본](https://www.inflearn.com/courses/lecture?courseId=324109&unitId=551029), [프록시 3 - 준영속 상태와 프록시 확인 도구](https://www.inflearn.com/courses/lecture?courseId=324109&unitId=551027), [즉시 로딩과 지연 로딩 4 - 준영속 상태와 지연 로딩](https://www.inflearn.com/courses/lecture?courseId=324109&unitId=551032)
- [Spring Boot - Data Properties (`spring.jpa.open-in-view`)](https://docs.spring.io/spring-boot/appendix/application-properties/index.html#appendix.application-properties.data)
- [Hibernate ORM User Guide - Fetching](https://docs.hibernate.org/orm/6.6/userguide/html_single/#fetching)

## 정리 이력

- 2026-12-19: 네 주제를 이어서 공부한 뒤 확인 문제를 풀어 통과하고 정리했다.
