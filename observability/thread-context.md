# 다른 스레드로 넘어가면 trace는 어떻게 될까?

[목차](README.md) · [이전: HTTP가 아닌 길로 넘어가면 trace는 왜 끊길까?](cross-process-propagation.md) · [다음: Collector는 왜 두고, Agent와 Gateway는 어떻게 나눌까?](collector-agent-gateway.md)

## 다루는 범위

같은 앱 안에서 일이 다른 스레드로 넘어갈 때 Context가 왜 사라지는지, Agent가 이어 주는 경우(Executor에 작업 제출)와 못 하는 경우(직접 만든 큐 + 전용 스레드)를 나눈다. 직접 만든 큐에서 Context를 넘기고 되살리는 코드와 `startSpan`·`makeCurrent`가 각각 하는 일을 정리한다. 마지막으로 비동기 작업을 trace에 붙였을 때 생기는 "trace 길이 ≠ 응답 시간" 착시를 본다.

세미나 4회차 강의안 PDF(`04-distributed-trace-context-propagation.pdf`)와 `sessions/04-propagation/solution`의 `OrderAuditWorker.java`를 보고 정리했다. 실습은 직접 돌리지 않았다.

## 시작한 질문

13장에서는 다른 서비스로 넘어갈 때 `traceparent`를 실어 보냈다. 그런데 같은 앱 안에서 다른 스레드로 일을 넘기면 어떻게 될까? 그때는 무엇을 넘기고, 받는 스레드는 무엇을 해야 할까?

## 내가 이해한 내용

### 1. 같은 앱이어도 스레드가 바뀌면 사원증이 안 보인다

Context(사원증)는 ThreadLocal, 즉 **스레드마다 따로 있는 주머니**에 들어 있다(13장). 그래서 다른 스레드는 요청 스레드의 Context를 볼 수 없다.

세미나 상황:

| 항목 | 내용 |
| --- | --- |
| 구조 | 요청 스레드가 감사 기록을 `LinkedBlockingQueue`에 넣으면, 전용 스레드(`order-audit-worker`)가 `take()`로 꺼내 로그를 쓴다 |
| 문제 | 전용 스레드에는 사원증이 없어서 감사 로그 9줄 중 trace_id가 붙은 줄이 0줄이었다 |
| 13장과 차이 | 다른 서비스로는 문자열(`traceparent`)로 바꿔 보냈지만, 같은 앱 안에서는 Context **객체를 그대로** 넘기면 된다 |

전용 스레드 구조 (`OrderAuditWorker`):

| 하는 일 | 코드 |
| --- | --- |
| 큐를 들고 있다 | `LinkedBlockingQueue<OrderAuditRecord> queue` |
| 요청 스레드가 넣는 입구 | `enqueue(record)` → `queue.offer(record)` |
| 앱이 뜰 때 스레드를 띄운다 | `@PostConstruct start()`. 생성자로 객체가 다 만들어진 뒤에 띄운다. `setDaemon(true)` |
| 계속 꺼내서 쓴다 | `drain()` → `queue.take()`(비어 있으면 기다림) → `sink.write(record)` |
| 앱이 꺼질 때 멈춘다 | `@PreDestroy stop()` → `running = false`, `interrupt()` |

요청 스레드는 큐에 넣고 바로 응답하러 간다. 큐에 들어가는 건 로그 문장이 아니라 **감사 기록 데이터**(주문 id, 상태, 금액)이고, 로그는 전용 스레드가 꺼낸 뒤에 찍는다.

### 2. Agent는 "일을 맡기는 순간"만 알아본다

| 경우 | 요청 스레드가 하는 일 | Agent가 사원증을 넘겨주나 |
| --- | --- | --- |
| `ExecutorService`에 작업 제출 | `executor.submit(() -> ...)`처럼 **할 일(Runnable/Callable)**을 넘긴다 | 넘겨준다. 제출 순간 그 작업을 감싸서 지금 Context를 붙여 둔다 |
| 직접 만든 큐 | `queue.offer(record)`처럼 **데이터**만 넣고, 다른 스레드가 알아서 꺼낸다 | 못 한다. 감쌀 작업이 없다 |

택배 창구(Executor)는 접수할 때 직원이 송장을 붙여 주지만, 문 앞에 상자만 내려놓으면(직접 만든 큐) 송장을 붙여 줄 사람이 없다.

12장 계산 메서드와 뿌리가 같다. "Agent는 남들이 다 쓰는 길목만 알고, 내가 직접 만든 건 모른다." 다만 12장은 막대(span) 하나가 **빠지는** 정도이고, 14장은 사원증이 안 넘어가서 **줄이 끊긴다**. 일 자체는 같은 요청의 일인데, 하는 사람(스레드)이 바뀐 것이다.

확인 수준: "제출된 작업만 감싼다"는 세미나 4회차 자료(p.26) 내용이다. `@Async`·`ExecutorService`가 자동으로 이어진다는 건 공식 문서 기준이고 세미나에서 측정하지는 않았다.

### 3. 세 가지 동작: 읽기, 만들기, 쥐기

스레드는 손에 쪽지(Context) 한 장을 쥐고 있다. 쪽지에는 trace_id와 "지금 하는 span"의 id가 적혀 있다.

| 동작 | 코드 | 하는 일 | 쥔 쪽지가 바뀌나 |
| --- | --- | --- | --- |
| 읽기 | `Context.current()` | 지금 쥔 쪽지를 본다 | 아니다 |
| 만들기 | `tracer.spanBuilder(...).startSpan()` | span **하나**를 만든다. 만드는 순간 쥔 쪽지를 읽어 trace_id를 물려받고 **부모를 정한다** | 아니다 |
| 쥐기 | `xxx.makeCurrent()` | 이 스레드의 ThreadLocal에 넣는다. 따로 넘겨줄 필요 없이 그 뒤 같은 스레드에서 읽는 쪽이 다 이걸 본다 | 그렇다 |

- **바꾸는 건 `makeCurrent()`뿐**이다. `startSpan()`과 로그는 쥔 걸 읽기만 한다.
- 우리 코드는 쪽지 안을 직접 들여다보지 않는다. `startSpan()`, 로그(MDC·로그 전송), Agent의 HTTP·Kafka 계측이 각자 알아서 읽어 간다.
- `makeCurrent()`는 이전 쪽지를 Scope에 기억해 두고, Scope가 닫히면 되돌린다. 그래서 `try (Scope ...)`로 쓴다. Scope 변수는 닫히는 것 말고 할 일이 없어서 이름이 `ignored`다.
- `context.makeCurrent()`는 그 Context를, `span.makeCurrent()`는 "지금 Context + 이 span"을 쥔다. trace_id는 그대로고 span 칸만 바뀐다. 결과로 보면 "그 안의 일을 이 span에 묶어 준다"(12장).
- Tracer는 OTel **API**에 있는 span 만드는 기계다(`io.opentelemetry.api.trace.Tracer`).

### 4. 고치는 법: 넣을 때 읽고, 꺼낼 때 쥔다

**① 봉투(기록)에 사원증 칸 추가**

```java
record OrderAuditRecord(String orderId, String status, long totalCents,
                        Context context) {}
```

**② 요청 스레드: 넣을 때 지금 쪽지를 같이 담기**

```java
auditWorker.enqueue(
    new OrderAuditRecord(orderId, status, totalCents, Context.current())
);
```

**③ 전용 스레드: 쥐기 → 만들기 → 쥐기**

```java
// 전용 스레드, 쥔 쪽지: (빈손)
try (Scope ignored = record.context().makeCurrent()) {        // 1차 쥐기
    // 쥔 쪽지: [abc | 주문 요청]
    Span span = tracer.spanBuilder("order.audit.write")        // 만들기
        .setSpanKind(SpanKind.INTERNAL)
        .setAttribute("order.id", record.orderId())
        .startSpan();
    // 감사 span 생김 (trace = abc, 부모 = 주문 요청), 쥔 쪽지는 그대로
    try (Scope spanScope = span.makeCurrent()) {                // 2차 쥐기
        // 쥔 쪽지: [abc | 감사 기록]
        sink.write(record);   // 이 안의 로그 → trace=abc, span=감사 기록
    } finally {
        span.end();
    }
    // 쥔 쪽지: [abc | 주문 요청]
}
// 쥔 쪽지: (빈손). 다음 take()는 빈손으로 시작해서 앞 요청 쪽지가 섞이지 않는다
```

들어갈 때 1차 → 2차로 쌓이고, 나올 때 2차 → 1차로 풀린다.

12장 코드와 비교하면 안쪽(`startSpan` → `span.makeCurrent()`)은 똑같고, **앞에 1차 쥐기 한 줄이 더 붙었다.** 12장은 요청 스레드라 Agent가 이미 쪽지를 쥐여 줬지만, 전용 스레드는 빈손이라 내가 먼저 쥐여야 한다.

13장과 비교:

| | 13장 (다른 서비스) | 14장 (같은 앱 다른 스레드) |
| --- | --- | --- |
| 받은 것 | 헤더에 적힌 **글자** (`traceparent`) | **Context 객체** 그 자체 |
| 쪽지 만들기 | `extract(Context.root(), headers, GETTER)`. 빈 용지(root)에 글자를 옮겨 적는다 | 필요 없다. 이미 쪽지다 |
| 쪽지 쥐기 | `makeCurrent()` | `makeCurrent()` |

`Context.root()`는 쪽지를 거는 게 아니라 빈 용지다.

### 5. 어디서 빼먹으면 어떻게 보이나

| 경우 | 1차 쥐기 | 만들기 + 2차 쥐기 | trace 이어짐 | 감사 막대 | 감사 로그 소속 |
| --- | --- | --- | --- | --- | --- |
| 아무것도 안 함 | X | X | X | X | 없음 (trace_id 빈칸) |
| 1차 쥐기만 | O | X | O | X | `POST /orders` |
| 1차 쥐기 없이 만들기 + 2차 쥐기 | X | O | X | 새 trace로 떨어짐 | 새 trace의 감사 span |
| 1차 쥐기 + 만들기, 2차 쥐기 빠짐 | O | 만들기만 | O | 제자리지만 텅 빔 | `POST /orders` |
| 다 함 (세미나 실습) | O | O | O | O | `order.audit.write` |

span의 **자리(부모)는 `startSpan()` 순간 쥐고 있던 쪽지로 정해진다.** 2차 쥐기는 자리와 상관없고, 그 뒤에 찍히는 로그와 하위 작업의 소속만 바꾼다.

부모·자식 관계는 "누구 때문에 생긴 일이냐"만 뜻한다. 부모가 자식이 끝날 때까지 기다린다는 뜻이 아니다. 자식이 부모보다 늦게 끝나도 자식이다.

### 6. 함정: `Context.current()`는 요청 스레드에서 불러야 한다

`Context.current()`는 "지금 **이 코드를 실행하는 스레드**가 쥔 쪽지"를 돌려준다.

```java
// O 요청 스레드에서 읽음 → [abc | 주문 요청]
auditWorker.enqueue(new OrderAuditRecord(..., Context.current()));

// X 람다 안은 나중에 전용 스레드가 실행 → 빈 쪽지를 복사
auditWorker.run(() -> {
    Context ctx = Context.current();
    ...
});
```

봉투에 쪽지를 넣는 건 보내는 사람이 자기 자리에서 해야 한다. 세미나 4회차 자료(p.25) 내용이다.

### 7. trace 길이 ≠ 응답 시간

다른 스레드나 다른 서비스로 넘긴 일도 같은 trace에 붙이고 나면, 응답이 나간 **뒤에** 끝나는 일까지 trace에 들어간다.

| 이름 | 재는 구간 | 알려 주는 것 |
| --- | --- | --- |
| trace 길이 | 가장 먼저 시작한 span ~ 가장 늦게 끝난 span | 뒷정리까지 포함한 전체 작업 시간 |
| 응답 시간 | 맨 위 SERVER span 하나의 길이 | 사용자가 응답을 기다린 시간 |

세미나 측정값:

- 알림 Kafka 소비가 붙은 trace는 약 500ms, 나머지는 약 10ms였다.
- Kafka 소비자는 root가 끝나고 0.4~0.6초 뒤에 끝났다.
- 감사 작업은 root보다 약 2ms 먼저 끝났다. 이번엔 우연히 응답 안에 들어온 것이다.

붙인 게 잘못은 아니다. 붙여야 알림이 어느 주문 때문에 돌았는지 보인다. 고칠 대상이 아니라 **읽을 때 조심할 점**이다. trace 목록을 길이순으로 정렬해 "느린 API"를 찾거나 trace 길이로 알람을 걸면, 응답은 10ms인데 느린 API처럼 보인다. 응답 속도는 SERVER span 길이로 본다.

### 8. 실습 4-3 설정과 목표

| 항목 | 내용 |
| --- | --- |
| 목표 | 전용 스레드로 넘어간 감사 작업을 원래 주문 trace에 다시 붙이기 |
| 고치는 파일 | `OrderAuditRecord`, `OrderService`, `OrderAuditWorker` |
| 주의 1 | 기록이 인자 4개로 바뀌므로 `new OrderAuditRecord(...)`를 부르는 `OrderService`도 같이 고쳐야 컴파일된다. 세미나는 고칠 파일만 덮어쓰는 구조라 둘 다 덮어쓸 목록에 넣는다 |
| 주의 2 | `OrderAuditWorker` 생성자가 두 개가 되어, Spring이 쓸 쪽에 `@Autowired`를 붙인다 |
| 확인 | Loki에서 감사 로그 trace_id 0 → 9줄, Tempo에서 `order.audit.write`가 `order.confirmed process`와 형제로 주문 SERVER span 밑에 붙음 |

생성자 두 개는 **Tracer를 어디서 가져오느냐**만 다르다. Context와는 상관없다. Context는 기록마다 담겨 온다.

```java
@Autowired                                  // 앱용: Spring이 이걸로 만든다
OrderAuditWorker(OrderAuditSink sink) {
    this(sink, GlobalOpenTelemetry.getTracer("com.seminar.otel.order", "0.1.0"));
}

OrderAuditWorker(OrderAuditSink sink, Tracer tracer) {   // 테스트용: Tracer를 직접 넣는다
    this.sink = sink;
    this.tracer = tracer;
}
```

테스트에서 Tracer를 바꿔 끼울 필요가 없으면 `(sink)` 하나로 충분하다. 두 개로 만들면 Spring은 어느 걸 쓸지 몰라서 `@Autowired`로 알려 줘야 한다.

## 헷갈렸던 점

| 처음 생각 | 고친 생각 |
| --- | --- |
| Context는 스레드 고유 저장소고, `@Async`처럼 스레드가 바뀌면 이전 Context를 못 보지? | 맞다. (`@Async`는 예시로 든 것이다. `@Async` 자체는 공식 문서 기준으로 Agent가 이어 준다) |
| 로그 전용 스레드가 있을 수 있지? 이걸 안 겪어 봐서 더 자세히 알려 줘 | 전용 스레드 구조(큐, `take()`, `@PostConstruct`·`@PreDestroy`)를 따로 정리했다. |
| `LinkedBlockingQueue`에 로그를 넣어 두고 쓰라는 거지? | 큐에 들어가는 건 로그 문장이 아니라 감사 기록 데이터다. 로그는 전용 스레드가 꺼낸 뒤 찍는다. |
| `@PostConstruct`는 객체가 다 만들어진 뒤에 하라는 뜻이고, 스레드는 계속 켜져 있다가 앱이 꺼질 때 끄겠네? | 맞다. `@PreDestroy`에서 멈춘다. |
| 응답에 영향 안 주게 스레드를 분리해 앱 로딩 때 따로 돌리고, 로직에서는 큐에 넣기만 하는 상황이지? | 맞다. 응답 속도 때문에 빼는 건 일반적인 이유이고 세미나에 적힌 이유는 아니다. |
| 해결하려면 넣는 스레드의 Context를 큐에 같이 넣어 주면 되지? | 반쪽이다. 꺼내는 쪽이 `makeCurrent()`로 쥐어야 로그에 trace_id가 붙는다. |
| 꺼내는 쪽에서 Tracer로 span을 열고 그 안에서 `makeCurrent()`해야 span이 제대로 보이지? | `makeCurrent()`가 두 번 나온다. 받은 Context를 먼저 쥐고, span을 열고, span을 다시 쥔다. trace_id만 이으려면 첫 번째로 충분하다. |
| 다른 스레드 대신 Kafka로 쏘는 방법도 있지? | 있다. 앱이 죽어도 남고, Agent가 헤더로 자동 전파해 준다. 대신 Kafka를 운영해야 한다. (일반 지식) |
| 12장에서 계산 메서드를 따로 잰 것과 비슷한 예시지? | 뿌리는 같다(Agent는 직접 만든 걸 모른다). 12장은 span 하나가 빠지고, 14장은 줄이 끊긴다. |
| 계산기는 같은 줄기라 측정 기준만 알려 주면 되고, 큐는 줄기가 달라서 사원증을 넣어 줘야 하나? | 맞다. 다만 큐 쪽도 원래는 같은 요청의 일이고, 하는 스레드만 바뀐 것이다. |
| 12장 예시는 `spanBuilder`가 먼저고 그 밑에 `makeCurrent()`였는데 바뀌었네? | 바뀐 게 아니라 앞에 `record.context().makeCurrent()` 한 줄이 더 붙었다. 전용 스레드는 빈손이라서다. |
| 큐에서 사원증을 찾는 거야? 그걸로 span을 여는 거야? 사원증을 왜 새로 걸어? | 봉투에서 꺼낸 쪽지를 쥐고, 그걸 부모로 삼아 내 span을 열고, 업무가 바뀌었으니 업무 칸만 바뀐 쪽지로 바꿔 쥔다. |
| Context에 든 trace_id, span_id를 기반으로 진행하는 거 아니었어? | 맞다. 사원증 비유가 곧 Context다. |
| trace가 변하면 안 되는데 사원증을 새로 거는 게 말이 돼? | trace는 안 바뀐다. 새 span은 부모의 trace_id를 물려받고, span 칸만 바뀐다. trace가 새로 생기는 건 빈손으로 span을 열 때뿐이다. |
| `makeCurrent()`는 span을 묶어 주는 역할 아니었어? | 같은 얘기다. "지금 것을 정한다"가 원인이고, "그 안의 일이 묶인다"가 결과다. |
| 받아 온 명찰을 거는 방법은 `Context.root()` 아니었어? | `root()`는 빈 용지다. 거는 건 13장에서도 `makeCurrent()`였다. 14장은 객체를 그대로 받아서 용지에 옮겨 적는 단계가 없다. |
| 받을 때 span까지 같이 받아서 여는 거야? | 받은 쪽지 안의 "주문 요청" span은 부모로 참고만 한다. 다시 여는 게 아니라 내 span을 새로 연다. |
| `ignored`로 받는데 쓰지는 않네? | Scope는 닫히는 것 말고 할 일이 없다. `try ( )` 문법 때문에 변수가 필요할 뿐이다. |
| 코드에서 명찰을 쥐기만 하지 뭘 꺼내 쓰는지 모르겠다 | 우리가 아니라 `startSpan()`, 로그, Agent 계측이 알아서 읽어 간다. |
| 다른 스레드 작업도 하나의 trace_id로 묶이는데, trace 응답 시간이 그 전부를 포함한 게 아니라는 거야? | trace 길이에는 다 포함된다. 그건 응답 시간이 아니라 "이 요청으로 벌어진 일이 다 끝난 시간"이다. 응답 시간은 SERVER span 길이다. |
| 전부 붙어서 문제가 된다는 거구나? 이걸 방지해야 하나? | 붙인 건 맞다. 고칠 대상이 아니라 읽을 때 조심할 점이다. |
| `OrderAuditWorker`가 뭐야? | 큐와 전용 스레드를 가진 클래스다. `makeCurrent()`와 span 코드가 들어가는 곳이다. |
| 이 클래스를 생성할 때 Context를 받을 수 있게 세팅해야 하나? 생성자는 왜 두 개야? | 생성자로 받는 건 Tracer다. Context는 기록마다 담겨 온다. 두 개는 앱용(`GlobalOpenTelemetry`에서 꺼냄)과 테스트용(직접 넣음)이다. Claude가 처음에 `@Autowired` 위치를 반대로 예시를 들었다가, 세미나 코드를 열어 보고 고쳤다. |
| 생성자가 꼭 두 개여야 하나? | 아니다. 테스트에서 Tracer를 바꿔 끼우려고 두 개로 만든 것이다. |
| 2차 `makeCurrent()`를 빼면 원래 주문 요청 span은 끝났는데, 표만 보면 로그 찍기까지 끝나야 주문이 끝나는 것처럼 보이겠네? | 로그 목록에서는 감사 로그가 주문 요청 일처럼 섞여 보인다. 시간 막대는 그대로라 주문이 길어 보이지는 않는다. 감사 span이 주문 요청 밑에 붙는 건 원래 정답이고, 부모·자식은 시간 포함 관계가 아니다. |
| `makeCurrent()`와 `startSpan()`이 뭘 하고, Context를 어떻게 주고받고 꺼내 쓰는지 개념이 안 잡혔다. Tracer는 OTel API 기능이야? | 읽기·만들기·쥐기 세 동작으로 다시 정리했다(위 3절). Tracer는 OTel API의 span 만드는 기계다. |
| 쪽지를 쥐면 뭘 안 해도 알아서 바뀌나? `makeCurrent()`하면 스레드한테 들어가는 거지? | 맞다. 그 스레드의 ThreadLocal에 들어가고, 같은 스레드에서 읽는 쪽이 다 그걸 본다. |
| `startSpan()`이 span들의 묶음을 만드는 거구나? | `startSpan()`은 막대 하나를 만든다. 묶음이 되게 하는 건 2차 `makeCurrent()`다. |
| `INSERT order_audit`이 로그를 찍는 span 아냐? | 차이를 보이려고 가정으로 넣은 DB span이다. 로그는 span이 아니라 span에 딸려 붙는 기록이다. |

### 확인 문제

**Q1.** 주문 서비스는 감사 기록을 `LinkedBlockingQueue`에 넣고, 앱이 뜰 때 띄운 전용 스레드가 `take()`로 꺼내 로그를 찍는다. Agent는 붙어 있는데 감사 로그에 trace_id가 한 줄도 없다. ① 왜 비어 있고, Executor는 이어 주는데 이건 왜 못 하나 ② 넣는 쪽과 꺼내는 쪽에서 할 일 ③ 동료가 `Context.current()`를 전용 스레드가 실행하는 코드 안에서 부르게 짰다면

내 답:

> 1. 전용 스레드라는 것은 스레드 고유의 context 를 넘겨받지 못했다는 뜻, 이유는 서로 두개의 스레드가 달라지면서 발생하는건데 executorservice 는 decorator 와 같은 기능을 사용해서 괜찮은거고 이건 따로 직접 제작한 내용이기 때문에 agent 가 감지할 수 없다
> 2. 우선 큐에 넣어주는 곳에서는 contet.current() 로 큐에 같이 context 를 넣어주고 받는 쪽에서는 해당 context 를 makeCurrent 방식으로 받고 다시 span 을 만들어서 자신의 명찰로 변경하는 makeCurrent 를 해줘야 한다
> 3. 그럼 전용 스레드가 동작하는 context 로 넘어가면서 다른 트레이스로 판별이 되겠지

채점: 셋 다 정답. ①에는 큐에 넣는 건 할 일(작업)이 아니라 데이터라서 감쌀 대상이 없다는 점을 보탰다.

**Q2.** 고친 뒤 생긴 일. ① 팀원이 trace 목록을 길이순으로 보고 "주문 API가 500ms라 느리다"고 한다. SERVER span은 10ms, 알림 CONSUMER span은 응답 뒤 0.5초쯤 끝났다 ② `record.context().makeCurrent()` 없이 `startSpan()` → `span.makeCurrent()`만 하면 ③ `record.context().makeCurrent()`와 `startSpan()`까지만 하고 `span.makeCurrent()`를 빼면, trace가 끊기나, `sink.write()` 안의 로그는 어느 소속인가

내 답:

> 1. 맞습니다. 우리가 이렇게 복잡하게 context 를 주고 받고 span 을 연결하는 이유는 하나의 요청에서 서비스 내에서 어떻게 동작하는지 추적을 원활하게 하기 위해서 trace id 를 기반으로 작업 동작을 추적하는건데 이러다보니 특정 작업 하나에 대한 작업이 끝나게 되어 이미 응답이 나갔어도 주문이라는 동작의 전반적인 작업이 끝나지 않았기 때문에 표현상에서는 긴 응답 시간을 가질 수 있습니다. 그래서 실제 단순 주문의 응답 속도만 보려면 해당 api 의 총 시간만 보면 됩니다.
> 2. 큐를 통해 넘어온 context 를 살리지 못하고 본인의 마음대로 이어갔기 때문에 따로 도는 trace id 줄로 나오게 될 것입니다
> 3. 또다시 span 으로 설정만 되었기 때문에 특정 작업 하위로 들어가지 못해 혼자서 트리를 빠져나오게 됩니다. 물론 계측을 못하진 않았지만 사람들이 눈으로 보기에 편한 화면은 되지 못하겠죠

채점: ① 설명은 정확하지만 첫 마디 "맞습니다"는 반대다. 팀원 말은 틀렸다. ② 정답. ③ 틀림. 부모는 `startSpan()` 때 정해지므로 감사 span은 주문 요청 밑 제자리에 붙고 trace도 안 끊긴다. 빠지는 건 그 안의 로그와 하위 작업의 소속이다.

다시 낸 문제: ③ 감사 span은 어디에 보이나, 왜 그 자리인가, 로그는 어느 소속인가

> 1. 주문 요청 하위로...?
> 2. makeCurrent() 를 안해서 아예 따로 보질 않는거 아냐?
> 3. record.context().makeCurrent() 의 소속이 되겠지?

채점: 위치와 로그 소속은 정답. 이유가 틀렸다. 빠진 2차 `makeCurrent()`는 자리와 상관없다. 이 뒤 `startSpan`과 `makeCurrent`를 읽기·만들기·쥐기로 다시 설명했다.

다시 낸 문제: 감사 span이 주문 요청 밑에 붙는 건 어느 단계에서 무엇을 보고 정해졌나

> record.context().makeCurrent() 를 통해서 기존에 넘어온 요청을 잘 받아서 startspan 으로써 span 의 담위..? 라고 해야하나 이걸 뭐라고 해야해 어쨌든 작성이 되고 근데 마지막에 makeCurrent () 를 하지않으면 span 을 변경해서 작성하지를 않지

채점: 통과. 말하려던 단어는 "부모가 정해진다"다. `startSpan()` 순간 1차 쥐기로 쥔 주문 요청 Context를 읽어 부모를 정한다.

## 예제와 확인 결과

아래 trace 그림은 설명용이다. id와 시각은 지어냈고, 트리 모양과 측정값(trace_id 0 → 9줄, 약 500ms/10ms, 0.4~0.6초, 약 2ms)은 세미나 4회차 자료를 따랐다. `INSERT order_audit`은 차이를 보이려고 넣은 가정이다.

**단계마다 쥔 쪽지와 trace 화면**

| 단계 | 동작 | 쥔 쪽지 | 화면에 생기는 것 |
| --- | --- | --- | --- |
| 요청 스레드 | 읽기 `Context.current()` → 봉투에 넣음 | `[abc \| 주문 요청]` | - |
| 전용 스레드 꺼냄 | - | 빈손 | - |
| 1차 쥐기 | `record.context().makeCurrent()` | `[abc \| 주문 요청]` | - |
| 만들기 | `startSpan()` | 그대로 | `order.audit.write` (부모 = 주문 요청) |
| 2차 쥐기 | `span.makeCurrent()` | `[abc \| 감사 기록]` | - |
| 로그 | 읽기 | 그대로 | `trace_id=abc span_id=감사기록 audit written order=1001` |

**2차 쥐기를 빠뜨린 경우와 다 한 경우**

```text
A. startSpan()까지만
trace abc
└─ POST /orders                 로그: "order confirmed", "audit written order=1001"
   ├─ order.confirmed process
   ├─ INSERT order_audit        ← 여기로 옴
   └─ order.audit.write         (텅 빔)

B. 마지막 makeCurrent()까지
trace abc
└─ POST /orders                 로그: "order confirmed"
   ├─ order.confirmed process
   └─ order.audit.write         로그: "audit written order=1001"
      └─ INSERT order_audit
```

**trace 길이와 응답 시간**

```text
시간(ms)               0    10                                         500
 POST /orders (SERVER) ■■■■■                                          0~10ms
  ├ order.confirmed     ■■
  ├ order.audit.write    ■■■ (전용 스레드)
  └ kafka send            ■
 notification kafka process (CONSUMER)          ···········■■■■■■■■■  ~500ms
                       |←10ms→|
                       |←────────────── trace 길이 약 500ms ──────────────→|
```

| trace | 목록에 뜨는 길이 | 응답 시간 (SERVER span) |
| --- | --- | --- |
| 알림이 붙은 주문 | 약 500ms | 약 10ms |
| 알림이 안 붙은 주문 | 약 10ms | 약 10ms |

## 남은 질문

- `@Async`·`ExecutorService` 자동 전파를 세미나 환경에서 직접 확인하면 어떻게 보일까
- outbox처럼 오래 걸리는 비동기 처리는 부모-자식과 span link 중 무엇으로 잇는 게 좋을까 (13장에서 이어짐)
- 세미나 테스트(`OrderAuditWorkerContextTests`)는 Tracer를 넣어서 무엇을 확인할까

## 참고 자료

- [OpenTelemetry 세미나(VSFe/otel-seminar)](https://github.com/VSFe/otel-seminar) 4회차 강의안 `04-distributed-trace-context-propagation.pdf`, `sessions/04-propagation` (실습 4-3, `solution/.../OrderAuditWorker.java`)
- [OpenTelemetry — Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)
- [OpenTelemetry Java — Context](https://opentelemetry.io/docs/languages/java/api/)
