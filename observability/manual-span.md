# Agent가 못 잡는 비즈니스 로직은 어떻게 계측할까?

[목차](README.md) · [이전: 같은 요청인데 왜 이름·단위·Resource가 다를까?](zero-code-differences.md) · [다음: HTTP가 아닌 길로 넘어가면 trace는 왜 끊길까?](cross-process-propagation.md)

## 다루는 범위

Agent가 자동으로 만드는 span의 범위와 빈 곳, span을 직접 만드는 두 가지 방법(`@WithSpan`, Tracer API), `makeCurrent()`로 부모-자식을 잇는 방법, span에 붙이는 정보(attribute·event·status·exception)를 정리한다. Tracer를 어디서 받아 오는지, Agent가 없으면 어떻게 되는지, 수동 계측의 흔한 함정도 다룬다.

세미나 3회차 강의안 PDF(`03-manual-trace-instrumentation.pdf`)를 보고 정리했다. 실습은 직접 돌리지 않았다.

## 시작한 질문

Agent를 붙였는데 서비스 안에서 어느 단계가 느린지는 왜 안 보일까? 내 비즈니스 로직은 어떻게 trace에 넣을까?

## 내가 이해한 내용

### 1. Agent는 입구와 출구만 잡는다

Agent는 Tomcat, HTTP 클라이언트, JDBC, Kafka처럼 **누구나 쓰는 라이브러리**에 계측을 미리 심어 둔다. 내가 만든 클래스는 모른다.

```text
Controller      ← ✅ 요청이 들어올 때 SERVER span (Agent)
  └ Service     ← ❌ 비어 있음
      ├ 가격 계산 같은 내 코드         ← ❌
      ├ Repository → DB 쿼리          ← ✅ DB CLIENT span (Agent)
      ├ 외부 API 호출                  ← ✅ HTTP CLIENT span (Agent)
      └ Kafka send                    ← ✅ PRODUCER span (Agent)
```

세미나 2회차 Agent trace를 다시 열면 span 이름은 HTTP span 4종(`GET /api/orders/{orderId}`, `GET`, `GET /internal/orders/{orderId}`, `GET /internal/inventory/{sku}`)뿐이다. order가 느리면 "order 안에서 오래 걸렸다"까지만 안다. 건물 출입문 CCTV는 있는데 방 안 CCTV는 없는 것과 같다. 방마다 CCTV를 다는 게 수동 계측이다.

### 2. 직접 만드는 두 가지 방법

| | A. `@WithSpan` | B. Tracer API |
| --- | --- | --- |
| 쓰는 법 | 메서드 위에 어노테이션 한 줄 | `startSpan` → `makeCurrent` → `end`를 코드로 |
| span 범위 | 메서드 전체 | 내가 정한 아무 구간 |
| 누가 span 코드를 만드나 | Agent가 클래스 로딩 때 메서드 앞뒤에 끼워 넣는다 | 내 코드 |
| 할 수 있는 것 | 이름, 파라미터를 attribute로 | 위에 더해 event, 실패 판정까지 |

```java
// A
@WithSpan("order.pricing")
Pricing price(@SpanAttribute("customer.tier") String customerTier, ...) { ... }

// B
Span span = tracer.spanBuilder("order.evaluate").startSpan();
try (Scope s = span.makeCurrent()) {
    ...
} finally {
    span.end();
}
```

어느 쪽이든 만들어진 span은 Agent 안의 SDK가 똑같이 처리해 Collector로 보낸다. 보통은 A로 충분하고, 메서드 중간 구간만 재거나 event·실패 판정이 필요할 때 B를 쓴다. 세미나도 가격 계산(`order.pricing`)은 A, 주문 판정 전체(`order.evaluate`)는 B로 만든다. A는 방문 자동 센서, B는 직접 누르는 스톱워치다.

**Agent의 `@WithSpan`은 Spring AOP가 아니다.** 프록시가 아니라 메서드 코드 자체를 클래스 로딩 때 바꾼다(10장의 로드 타임 위빙). 그래서 같은 클래스 안에서 직접 부르는 self-invocation에도 걸린다. `@Transactional` 같은 Spring AOP 어노테이션은 안 걸린다.

### 3. `startSpan()`은 만들기만, `makeCurrent()`가 현재로 올린다

| | 하는 일 | 비유 |
| --- | --- | --- |
| `startSpan()` | span을 만들고 시간 재기를 시작한다 | 회의를 잡는다 |
| `makeCurrent()` | 그 span을 Context의 "현재 span"으로 올린다 | 회의실 팻말을 내 회의로 바꿔 건다 |
| Scope 닫기 | 현재 span을 원래 부모로 되돌린다 | 팻말을 원래대로 돌려놓는다 |
| `end()` | 끝 시각을 찍고 보낼 대기열에 넣는다 | 회의록을 낸다 |

새 span은 Context의 현재 span을 부모로 잡는다(3장). A든 B든 Agent 자동 span이든 Context는 하나라서, 현재 span만 바꾸면 다 그 아래로 붙는다. A는 이 네 가지를 Agent가 알아서 한다.

세 경우를 비교한 예시다(설명용). 주문 API 1500ms, 단계는 `order.validate`(DB 2번, 80ms), `order.discount`(쿠폰 DB 20번, 1050ms), `order.price`(계산만, 350ms)다.

```text
1) span 없음 (Agent만)
POST /orders            SERVER   1500ms
├ SELECT users                     20ms
├ SELECT stock                     30ms
└ SELECT coupon × 20             1000ms

2) startSpan만
POST /orders            SERVER   1500ms
├ order.validate                   80ms
├ order.discount                 1050ms
├ order.price                     350ms
├ SELECT users                     20ms
├ SELECT stock                     30ms
└ SELECT coupon × 20             1000ms

3) startSpan + makeCurrent
POST /orders            SERVER   1500ms
├ order.validate                   80ms
│ ├ SELECT users                   20ms
│ └ SELECT stock                   30ms
├ order.discount                 1050ms
│ └ SELECT coupon × 20           1000ms   ← 원인(N+1)
└ order.price                     350ms   ← 아래에 DB 없음 = 순수 계산 시간
```

| | 느린 단계 찾기 | 왜 느린지 | 계산만 한 시간 |
| --- | --- | --- | --- |
| 1) span 없음 | ❌ | ❌ | ❌ |
| 2) `startSpan`만 | ✅ | 짐작해야 한다 | ✅ |
| 3) + `makeCurrent` | ✅ | ✅ | ✅ |

2)는 겹친 시간을 한 줄로 늘어놔서 잘못 읽기 쉽다. 전부 더하면 2530ms라 "합이 안 맞는다"고 보이고, discount 1050ms를 계산 코드 탓으로 오해해 엉뚱한 곳을 고칠 수 있다. `startSpan`은 안 보이던 구간을 보이게 하고, `makeCurrent`는 그 안에서 일어난 일을 묶는다. 그래서 둘을 세트로 쓴다.

### 4. span에 붙이는 정보 네 가지

| 이름 | 뭔가 | 예 |
| --- | --- | --- |
| attribute | 검색용 꼬리표 | `customer.tier=VIP`, `order.id=ORDER-1000` |
| event | span 안의 한 순간 기록 | `inventory.checked` (`inventory.available=42`) |
| status | 성공/실패 판정 | `UNSET`(기본) / `OK` / `ERROR` |
| exception | 예외를 남기는 event의 한 종류 | `recordException(e)` |

```java
Span span = tracer.spanBuilder("order.evaluate")
        .setAttribute("order.id", "ORDER-1000")
        .setAttribute("customer.tier", "VIP")
        .startSpan();
try (Scope s = span.makeCurrent()) {
    int stock = inventory.check("SKU-1");
    span.addEvent("inventory.checked",
        Attributes.of(longKey("inventory.available"), (long) stock));
    if (stock == 0) throw new OutOfStockException("재고 없음");
} catch (RuntimeException e) {
    span.recordException(e);
    span.setStatus(StatusCode.ERROR, e.getMessage());
    throw e;
} finally {
    span.end();
}
```

**span 이름에는 바뀌는 값을 넣지 않는다.** `order.evaluate ORDER-1000`이 아니라 `order.evaluate` + attribute `order.id`다. 이름이 하나여야 같은 단계끼리 모아 평균·p99를 낸다. 특정 주문은 attribute로 찾는다. 서류철 이름은 "주문 판정"으로 두고 주문 번호는 서류 안에 적는 것과 같다. 이름을 안 주면 `@WithSpan`은 `<클래스>.<메서드>`가 된다.

attribute로 Tempo에서 이렇게 거른다.

```text
{ name="order.pricing" && span.customer.tier="VIP" }
```

### 5. Tracer는 Agent가 채워 둔 보관함에서 꺼낸다

```java
Tracer tracer = GlobalOpenTelemetry.getTracer("com.seminar.otel.order", "0.1.0");
```

- `GlobalOpenTelemetry`는 `opentelemetry-api`가 제공하는 공용 보관함이다. 앱이 시작할 때 **Agent가 진짜 SDK를 여기 넣는다.** 앱은 API만 의존한다(7장의 API/SDK 분리).
- 첫 인자는 scope 이름이다(8장). 수동 Tracer span은 `com.seminar.otel.order`로, `@WithSpan` span은 `io.opentelemetry.opentelemetry-instrumentation-annotations-1.16`으로 찍힌다.
- 세미나는 이 코드를 `OrderTracing` 클래스 한 곳에 모아 둔다.

**Agent가 없으면 둘 다 기록되지 않고, 에러도 안 난다.**

| | Agent 없을 때 |
| --- | --- |
| `@WithSpan` | 끼워 넣을 주체가 없어 그냥 표시로 남는다 |
| Tracer | 보관함이 비어 no-op Tracer가 나온다. span이 조용히 버려진다 |

공용 사물함에 출근한 직원(Agent)이 진짜 볼펜을 넣어 두는데, 직원이 안 오면 잉크 없는 볼펜만 있어서 써도 아무것도 안 남는 것과 같다. 로컬 IDE에서 `-javaagent` 없이 Run하면 이 상태가 된다.

Starter는 보관함을 채우지 않는다. 그래서 `GlobalOpenTelemetry.getTracer`가 no-op이고, `OpenTelemetry` 빈을 주입받아 써야 한다(강의안 p.15~16). 특별한 사정(네이티브 이미지, PaaS)이 없으면 Agent가 편하다.

### 6. 함정: 닫기 두 가지

| 빠뜨린 것 | 무슨 일이 생기나 |
| --- | --- |
| `span.end()` | span이 안 보내진다. 자식만 부모 없이 떠 있다 |
| Scope 닫기 | 현재 span이 안 돌아온다. Tomcat은 스레드를 재사용해서 **다음 요청**의 span이 엉뚱한 부모 아래 붙을 수 있다 |

B에서는 OTel이 알아서 닫아 주지 않는다. Scope는 try-with-resources(Java 문법)가 닫고, `end()`는 `finally`에 직접 적는다. A는 Agent가 둘 다 한다.

### 7. 함정: 기록과 판정은 따로

| | B. Tracer 직접 | A. `@WithSpan` |
| --- | --- | --- |
| 예외 기록 | 내가 `recordException(e)` | 예외가 메서드 밖으로 나가면 Agent가 자동 |
| ERROR 도장 | 내가 `setStatus(ERROR)` **따로** | Agent가 자동 (일반 지식) |

B에서 `recordException`만 하면 예외 내용은 남지만 status가 UNSET이라 `{ status=error }` 검색과 에러율에 안 잡힌다. 진료 기록을 적어도 입원 도장을 안 찍으면 입원 환자 수에 안 들어가는 것과 같다.

반대로 **모든 실패를 ERROR로 찍는 것도 함정이다.** 품절, 없는 주문 같은 예상된 비즈니스 실패까지 ERROR면 에러율이 오염돼 진짜 장애가 묻힌다. 예상된 실패는 **ERROR를 찍지 않고** attribute(`order.result=out_of_stock`)로만 남기는 식으로 팀 규칙을 정한다. ERROR를 찍은 뒤 attribute를 붙여도 ERROR는 그대로 집계된다. `@WithSpan`은 던져진 예외를 골라낼 수 없어서, 고르고 싶으면 B를 쓴다. 강의안은 "어떻게 분류할지 팀이 논의해야 한다"까지만 말한다.

`@RestControllerAdvice`에서 따로 상태를 찍어야 하나? 수동 span은 그 span을 연 catch에서 찍고, `@WithSpan`은 Agent가 한다. Agent의 SERVER span은 응답 코드로 판단해서 5xx면 ERROR다(일반 지식). Advice에서 `Span.current().setStatus(...)`는 이 기본 판단을 바꾸고 싶을 때만 쓴다.

### 8. 팀이 맞출 것: 키 이름과 버전 순서

- **attribute 키 표기를 하나로.** `customer.tier`와 `customerTier`가 섞이면 검색이 서비스마다 갈린다(11장의 라벨 이름 문제와 같다). 점으로 구분한 소문자로 고정한다(semconv).
- **Agent 버전 ≥ 앱의 OTel API 버전.** 앱 API는 Gradle 의존성(`opentelemetry-api`, 버전을 안 적으면 Boot BOM이 정함, 세미나는 1.62)이고, Agent는 Dockerfile 같은 Gradle 밖에서 정한다(2.31.1, 안의 SDK는 1.65). 앱 API가 Agent보다 새로우면 Agent가 모르는 새 기능이 동작하지 않을 수 있다. 그래서 Agent를 먼저 올린다. Boot를 올리면 BOM이 API도 같이 올려서 순서가 어긋나기 쉽다. 통역사가 모르는 유행어를 쓰면 통역이 안 되는 것과 같다.

## 헷갈렸던 점

| 처음 생각 | 고친 생각 |
| --- | --- |
| 외부 API 호출, DB 호출은 span으로 잡히지? Kafka send도? | 잡힌다. 남이 만든 라이브러리라서 CLIENT·PRODUCER span이 자동으로 생긴다. 빈 곳은 그 사이 내 코드다. |
| controller → service → repo에서 service의 repo 말고 다른 곳을 말하는 건가? | 맞다. 입구(Controller)와 출구(DB, 외부 API)는 잡히고, Service가 자기 머리로 처리하는 부분이 빈다. |
| 대부분 A로 간단하게 쓰겠네? | 보통은 A부터. 구간만 재거나 event·실패 판정이 필요하면 B. |
| `startSpan`과 `makeCurrent`는 다른 거야? 직접 만들 때 하는 거야? | 다르다. 만들기와 현재로 올리기다. 둘 다 B에서 내가 부르고, A는 Agent가 한다. |
| 계산만 하는 메서드를 따로 재고 싶을 때 넣는 거구나 | 맞다. 메서드 통째면 `@WithSpan`, 일부 구간이면 Tracer. |
| attribute·event·status 감이 안 잡힌다 | 주문 하나가 품절로 실패하는 예시 코드와 Tempo 화면으로 확인했다. |
| `ORDER-1000`을 evaluate 이름에 넣으면 안 좋나? | 안 좋다. 이름이 하나여야 모아서 평균을 낸다. 주문 번호는 attribute로. |
| (Tracer 받는 곳 설명을 듣고) 이번 단원은 아예 이해가 안 된다 | "Tracer는 Agent가 넣어 둔 걸 꺼내 쓴다. Agent가 없으면 써도 기록이 안 남는다" 하나로 줄였다. |
| `GlobalOpenTelemetry`는 따로 만든 거지? | OTel(`opentelemetry-api`)이 제공한다. 세미나가 만든 건 그걸 감싼 `OrderTracing`이다. |
| span을 직접 만들어도 Agent가 없으면 불가능하다? Starter는? | SDK를 누군가 준비해야 하고, 세미나에선 Agent다. Starter도 되는데 `OpenTelemetry` 빈을 주입받아야 한다. |
| 이건 거의 Agent를 쓰는 게 훨씬 좋네 | 특별한 사정이 없으면 그렇다. 세미나도 Agent를 기본으로 권한다. |
| 자동으로 닫아 주지는 않는구나? | B에서는 안 닫아 준다. Scope는 try-with-resources로, `end()`는 finally로. |
| `@WithSpan`은 AOP 맞지? | 개념은 비슷하지만 Spring AOP(프록시)가 아니라 바이트코드를 바꾼다. 그래서 self-invocation도 잡는다. |
| Agent는 모든 걸 클래스 로딩 단계에서 끼우는구나 | 맞다. 라이브러리, logback, `@WithSpan` 전부. |
| 결국 `@RestControllerAdvice` 쪽에 `span.set`이 필요해지나? | 꼭은 아니다. 수동 span은 자기 catch에서, SERVER span은 Agent가 응답 코드로 판단한다. |
| `@WithSpan`이 자동으로 ERROR를 잡아? 그럼 "예외가 나도 ERROR가 아니다"는 무슨 말? | 그 말은 B 얘기였다. B는 `recordException`과 `setStatus`를 따로 불러야 한다. |
| 이번 단원은 span을 직접 만드는 데 초점을 두면 되나? | 맞다. 함정은 대부분 B에서 생긴다. |
| 앱 API가 OTel API를 말하는 거야? Gradle에서 다루나? | `opentelemetry-api` 의존성이다. Gradle(Boot BOM)에서 정하고, Agent 버전은 Gradle 밖에서 정한다. |
| `makeCurrent` 장점을 예시로 보고 싶다 → 2)번 화면은 셈이 안 맞지 않나? | DB span이 단계 시간과 겹쳐서 일어난 것이라 단계만 더하면 맞다. 한 줄로 늘어놔서 헷갈리는 게 바로 2)의 문제다. |
| 2)처럼 보이면 문제없다고 생각할 수 있겠다 | 맞다. discount를 계산 탓으로 오해해 엉뚱한 곳을 고칠 수 있다. |
| `setStatus(ERROR)`를 붙여도 attribute를 적으면 에러율에서 빠지나? | 아니다. 예상된 실패에는 ERROR를 **안 찍고** attribute만 남긴다는 뜻이었다. |

### 확인 문제

**Q1.** 주문 API가 2초인데 trace에는 SERVER, inventory CLIENT 50ms, `SELECT orders` 30ms만 보인다. ① 1900ms가 왜 안 보이나 ② `calculateDiscount()` 전체와 `process()` 안의 반복문 구간에 A·B 중 무엇을 쓰나 ③ `startSpan()`만 하고 `makeCurrent()`를 빼먹으면 그 안의 DB span은 어떻게 붙나

내 답:

> 1. trace에서 span 은 http 요청, kafka, db 처럼 외부적으로 누구나 사용하는 곳은 자동으로 계측을 하는데 사용자의 메서드 하나하나를 계측하지는 못하기 때문
> 2. 그냥 전부 @WithSpan 이거 그냥 하면 안되나..?
> 3. 그럼 계측이 안되나..? makeCurrent 를 안하면 실제 계측이 안될태고 그리고 end() 처리도 안되어서 메모리 정리나 이런것도 안되고 막 그러는거 아냐

채점: ① 정답 ② 반만 맞음. 메서드 안의 반복문 구간은 `@WithSpan`으로 못 잰다 ③ 틀림. `end()`와 `makeCurrent()`는 별개라 span은 보내진다. 달라지는 건 부모-자식 관계다.

다시 낸 문제: ② 반복문 구간만 재려면? ③ `makeCurrent()`만 빼먹으면 DB span은 어디에 붙나?

> 2. 반복문의 경우 하나의 반복 과정에서 걸리는 시간을 제대로 알 수 없다? 근데 WithSpan 을 하면 메서드 통째로 하나의 걸리는 시간을 재기 때문에 특정 반복문을 따로 잴수가 없다
> 3. 오호..makeCurrent() 를 빼면 현재 span 팻말이 이어지면서 span 의 변경이 이루어지지 않는다. 그래서 내부 로직을 보면 span 의 event 도 만들어서 분리를 시키는걸 볼 수 있다?

채점: ② 통과. 대신 B로 구간만 감싸거나 반복문을 메서드로 빼서 `@WithSpan`을 붙인다. ③ 팻말이 안 바뀐다는 건 맞지만 DB span의 부모가 빠졌고, event는 이 문제와 상관없다.

> 오호오호 DB Span 은 SERVER span 의 자식이 되지 않을까?

채점: 통과. 내 span과 DB span이 SERVER 아래 형제로 붙어서, "이 DB 호출이 내 단계 안에서 일어났다"는 관계가 trace에서 사라진다.

**Q2.** ① 로컬 IDE에서 그냥 Run하면 `@WithSpan`도 Tracer span도 안 보이고 에러도 없다. 운영에선 보인다 ② 품절 때 `recordException`만 했더니 `{ status=error }`에 안 나오고 에러율 0% ③ 품절도 전부 `setStatus(ERROR)`를 찍었더니 장애 없이 에러율 15%

내 답:

> 1. 정확한 상황을 인지하지는 못했지만 아마도 otel-api 의존성의 버전과 otel-agent 의 버전이 안맞아서 오류를 내고 있을 확률이 있다
> 2. 아마도 span 을 startspan 을 통해서 직접 만든 계측인거 같은데 여기서 error 를 정확히 명시하지 않으면 그런 문제가 발생할 수 있다
> 3. 단순하게 error 만 모두 넣었기 때문에 비즈니스 상 에러라고 판단하지 않는것도 전부 에러라고 잡게 된다. 그래서 이것도 셋팅을 따로 해줘야한다

채점: ② ③ 통과, ① 틀림. IDE Run에는 `-javaagent`가 없어서 Agent가 안 붙는다. 버전 문제였다면 같은 jar의 운영에서도 났을 것이고, span이 전부 사라지지도 않는다. ③의 "세팅"은 예상된 실패를 ERROR 대신 attribute로 남기는 팀 규칙이다.

다시 낸 문제: ① 무엇이 빠졌고, 왜 에러 없이 사라지나?

> 로컬에서 실행할때 agent 를 붙여야 하는데 agent 는 jar 라서 붙여줘야 한다

채점: 통과. 에러가 없는 이유는 `GlobalOpenTelemetry`가 비어 no-op Tracer가 나오기 때문이다. no-op은 에러 없이 아무것도 안 하도록 만들어져 있다.

## 예제와 확인 결과

세미나 실습은 직접 돌리지 않았다. 아래는 강의안에 실린 설정과 실측 결과다.

**실습 설정과 목표**
- `sessions/03-manual-trace/compose.yaml`로 gateway, order, inventory, notification과 Collector, Tempo를 Agent 방식으로 띄운다.
- 고칠 파일은 order-service의 `PricingCalculator.java`, `OrderService.java`, `OrderTracing.java`다. 빌드할 때 `start` 디렉터리가 `services/` 위에 덮어써진다.

| 실습 | 하는 일 | 보여 주려는 것 |
| --- | --- | --- |
| 시작 | 아무것도 안 고치고 trace를 연다 | HTTP span 4종뿐이다 |
| 3-1 | `price()`에 `@WithSpan("order.pricing")`, `@SpanAttribute` | `order.pricing` span, `{ span.customer.tier="VIP" }` 검색 |
| 3-2 | `getOrder`를 Tracer `order.evaluate`로 감싸고 `inventory.checked` event | 자식 span들이 `order.evaluate` 아래로 모인다 |
| 3-3 | 없는 주문 `ORDER-404` 호출 | `recordException` + `setStatus(ERROR)`로 `{ name="order.evaluate" && status=error }`에 걸린다 |

**3-2 결과 trace (강의안 p.22 실측)**

```text
GET /api/orders/{orderId}                 gateway      SERVER
└ GET                                     gateway      CLIENT
  └ GET /internal/orders/{orderId}        order        SERVER
    └ order.evaluate                      order        INTERNAL  (com.seminar.otel.order)
      ├ GET                               order        CLIENT
      │ └ GET /internal/inventory/{sku}   inventory    SERVER
      ├ order.pricing                     order        INTERNAL  (annotations-1.16)
      └ order.confirmed publish           order        PRODUCER  (Agent Kafka 계측)
        └ order.confirmed process         notification CONSUMER
```

- 3-3 실측: status `ERROR`, message `Order not found for id ORDER-404`, event `exception`(`exception.type` · `exception.message` · `exception.stacktrace`)
- Agent는 수동 span에도 `thread.id` · `thread.name`을 붙이고, `@WithSpan` span에는 `code.namespace` · `code.function`도 붙인다.
- Tempo 2.8의 `/api/search`는 `tags=`와 `q=`를 같이 주면 `can't specify tags and q in the same query`로 거부한다. 조건은 전부 TraceQL 안에 쓴다.

강의안에 없고 일반 지식인 것:
- JDBC 자동 계측(세미나 앱에는 DB가 없다)
- `@WithSpan`이 ERROR 도장까지 자동으로 찍는 것(강의안은 "예외가 기록된다"까지)
- Starter의 `@WithSpan`이 Spring AOP 방식이라 self-invocation에 안 걸리는 것
- SERVER span은 5xx일 때만 ERROR

## 남은 질문

- `@RestControllerAdvice`가 처리한 예외도 SERVER span에 exception event로 남나? (8장부터 이어진 질문)
- 예상된 실패를 팀에서 실제로 어떻게 분류하나 (ERROR 대신 attribute, 아니면 다른 규칙)
- ~~Kafka처럼 HTTP가 아닌 길로 넘어갈 때 Context는 어떻게 넘어가나~~ → [13장](cross-process-propagation.md)에서 정리했다.

## 참고 자료

- [OpenTelemetry 세미나(VSFe/otel-seminar)](https://github.com/VSFe/otel-seminar) 3회차 강의안 `03-manual-trace-instrumentation.pdf`, `sessions/03-manual-trace`
- [OpenTelemetry — Java Instrumentation](https://opentelemetry.io/docs/languages/java/instrumentation/)
- [OpenTelemetry — Java Agent Annotations](https://opentelemetry.io/docs/zero-code/java/agent/annotations/)
- [OpenTelemetry — Trace Exceptions](https://opentelemetry.io/docs/specs/otel/trace/exceptions/)
- [Grafana Tempo — TraceQL](https://grafana.com/docs/tempo/latest/traceql/)
