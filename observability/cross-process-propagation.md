# HTTP가 아닌 길로 넘어가면 trace는 왜 끊길까?

[목차](README.md) · [이전: Agent가 못 잡는 비즈니스 로직은 어떻게 계측할까?](manual-span.md) · [다음: 다른 스레드로 넘어가면 trace는 어떻게 될까?](thread-context.md)

## 다루는 범위

Context가 무엇이고 어디에 있는지, 다른 프로세스로 넘어갈 때 Context를 `traceparent` 문자열로 실어 나르는 방법(Propagator의 `inject`·`extract`)을 정리한다. Agent가 자동으로 이어 주는 길과 못 하는 길을 나누고, Kafka 자동 계측을 끈 상태에서 직접 잇는 방법과 그때의 함정을 본다. 같은 앱 안의 다른 스레드로 넘어가는 경우는 다음 장에서 다룬다.

세미나 4회차 강의안 PDF(`04-distributed-trace-context-propagation.pdf`)를 보고 정리했다. 실습은 직접 돌리지 않았다.

## 시작한 질문

HTTP와 Kafka는 Agent가 알아서 trace를 이어 주는데, Agent가 모르는 길로 메시지를 보내면 어떻게 될까? 그때 무엇을 어떻게 넘겨야 할까?

## 내가 이해한 내용

### 1. Context는 스레드에 건 사원증이다

Context는 **"어느 trace의, 지금 어느 span 안에서 일하는가"**를 담은 OTel 객체다. 목에 거는 사원증과 같다.

```text
Context = {
  현재 span : order.evaluate   (→ trace_id와 span_id가 들어 있다)
  baggage   : {}
}
```

| 코드 | 뜻 |
| --- | --- |
| `Context.current()` | 이 스레드가 지금 건 사원증. ThreadLocal에서 읽는다. 스레드마다, 시점마다 다르다 |
| `Context.root()` | 아무것도 안 적힌 빈 사원증. OTel이 미리 만들어 둔 고정값이다. 스레드에 아무것도 없으면 `current()`도 이걸 돌려준다 |
| `span.makeCurrent()` | 이 span이 든 사원증으로 바꿔 건다 (12장) |

**ThreadLocal에는 이름표만 있다.** 끝난 span, 로그, 메트릭이 거기 쌓이는 게 아니다.

| 무엇 | 어디에 |
| --- | --- |
| Context (현재 span, trace_id) | ThreadLocal. 스레드마다 따로 |
| 끝난 span (`end()`된 것) | SDK의 보내기 대기열. 앱 전체가 같이 쓴다 |
| 로그 | 찍을 때 Context에서 trace_id를 읽어 붙인 뒤 대기열로 (11장) |
| 메트릭 | 앱 메모리에 쌓였다 주기적으로 나간다. Context와 무관 |

ThreadLocal에는 **지금 맨 위 span 하나**만 있다. 스택처럼 동작하는데, 되돌아갈 부모는 ThreadLocal에 쌓이는 게 아니라 **각 Scope가 기억**한다.

```text
요청 들어옴      현재 = SERVER          (SERVER의 Scope: "비어 있음"으로 돌아갈 것)
evaluate 시작    현재 = evaluate        (evaluate의 Scope: "SERVER")
pricing 시작     현재 = pricing         (pricing의 Scope: "evaluate")
pricing 끝       → 보내짐, 현재 = evaluate
evaluate 끝      → 보내짐, 현재 = SERVER
응답 나감        → SERVER 보내짐, 현재 = 비어 있음
```

Agent가 만든 span도 내가 만든 span도 같은 SDK가 처리해서 생명주기가 같다. 다른 건 누가 시작·끝을 부르느냐뿐이다.

### 2. 경계를 넘는 두 가지 방법

Context는 이 스레드 메모리에만 있어서 다른 곳에서는 안 보인다. 누군가 실어 날라야 한다.

| 경계 | 넘기는 방법 |
| --- | --- |
| 프로세스 경계 (다른 서비스, 다른 서버) | Context를 **문자열로 바꿔** 메시지 헤더에 싣는다 (이번 장) |
| 스레드 경계 (같은 앱의 다른 스레드) | Context **객체를 그대로** 들고 가서 그 스레드에서 `makeCurrent()` (14장) |

사무실 화이트보드의 사건 번호는 다른 건물에서 안 보이니, 서류를 보낼 때 봉투에 사건 번호를 적어 보내는 것과 같다.

### 3. 봉투에 적는 것: `traceparent`

3장에서 본 헤더다. Context의 두 값(trace_id, 현재 span)을 그대로 문자열로 옮긴 것이다.

```text
traceparent: 00-c77e443c831d87cf5bb5326e0123b282-cc272033aa661ed1-03
             버전        trace_id (32자리)        parent-id(16자리) flags
```

- parent-id는 **보내는 쪽의 현재 span id**다. 받는 쪽은 이걸 부모로 새 span을 만든다.
- flags `03` = `01`(샘플링됨) + `02`(trace_id를 랜덤으로 만듦, W3C Trace Context Level 2).
- `tracestate`는 벤더 확장용이다. 손으로 파싱하지 않고 Propagator에 맡긴다. 세미나 환경에서는 비어 있어 헤더가 나가지도 않는다.

### 4. 싣고 꺼내는 도구: Propagator

```java
TextMapPropagator p = GlobalOpenTelemetry.getPropagators().getTextMapPropagator();

p.inject(Context.current(), carrier, SETTER);              // 보내는 쪽
Context parent = p.extract(Context.root(), carrier, GETTER); // 받는 쪽
```

| 이름 | 뜻 | 예 |
| --- | --- | --- |
| carrier | 실제로 넘어가는 메시지 | HTTP 헤더, Kafka 헤더, Map, DB 컬럼 |
| SETTER / GETTER | 그 carrier에 쓰는 법 / 읽는 법 | "Kafka 헤더에는 이렇게 넣는다" |

- Propagator는 "traceparent 만드는 규칙"만 안다. 어디에 어떻게 넣는지는 SETTER/GETTER로 알려 준다.
- Tracer와 같은 이유로 `GlobalOpenTelemetry`에서 꺼낸다(Agent가 채움).
- 형식은 `OTEL_PROPAGATORS`로 정한다. 기본값 `tracecontext,baggage`(W3C traceparent). 받는 쪽이 다른 형식(예: B3)만 읽으면 이어지지 않으니 양쪽 형식을 맞춘다. 6장의 "APM마다 헤더가 다르던 문제"를 W3C 표준으로 푼 게 이거다.
- Tracer와 Propagator는 다른 도구다. Tracer는 span을 **만들고**, Propagator는 Context를 **싣고 꺼낸다**. 받는 쪽은 보통 둘을 같이 쓴다.

**보내는 쪽은 `current()`, 받는 쪽은 `root()`다.**

| | 코드 | 이유 |
| --- | --- | --- |
| 보내는 쪽 | `inject(Context.current(), ...)` | 지금 내 사원증에서 trace_id와 현재 span id를 읽어 traceparent로 심는다 |
| 받는 쪽 | `extract(Context.root(), ...)` | 헤더에서 읽어 **빈 종이 위에** 옮긴다. 자기 스레드에 뭐가 걸려 있든 무시하고 헤더만 믿는다 |

`extract`는 헤더가 있으면 기준 Context 위에 얹어 돌려주고, **헤더가 없으면 기준을 그대로** 돌려준다. 헤더 없는 메시지는 가끔 어쩔 수 없이 온다(OTel 없는 옛 서비스, inject 넣기 전에 쌓인 메시지, 외부 시스템).

| 기준 | 헤더 없는 메시지가 오면 |
| --- | --- |
| `Context.root()` | 새 trace로 따로 시작한다. 끊긴 게 그대로 보여서 알아챌 수 있다 |
| `Context.current()` | 리스너 스레드에 우연히 걸린 다른 span이 부모가 된다. 이어진 것처럼 보이는 가짜라 못 알아챈다 |

그래서 받는 쪽은 항상 `root()`로 쓴다. 어느 쪽이든 앱 동작에는 영향이 없고 trace 모양만 달라진다.

### 5. Agent가 자동으로 잇는 길과 못 하는 길

| 경계 | Agent 2.31.1 | 세미나 실측 |
| --- | --- | --- |
| HTTP (Tomcat, JDK HttpClient) | 자동 | gateway → order → inventory가 한 trace |
| Kafka (`kafka-clients`, `spring-kafka`) | 자동 | notification까지 한 trace |
| `ExecutorService`, `@Async` | 자동 (공식 문서) | 측정 안 함 |
| 직접 만든 큐 + 전용 스레드 | 못 함 | 감사 로그 9줄 중 trace_id 0줄 (14장) |

Agent가 못 하는 예: 직접 만든 큐, 사내 전용 프로토콜, DB에 저장했다가 나중에 처리하는 outbox. 셋 다 Agent가 "여기서 넘어간다"는 걸 알 수 없는 길이다. 12장이 "Agent가 모르는 **단계**는 span을 직접 만든다"였다면, 13장은 "Agent가 모르는 **길**은 Context를 직접 실어 나른다"다.

Kafka 브로커에는 Agent를 안 붙인다. Agent는 Kafka를 쓰는 **앱 쪽**(보내는 order, 받는 notification)에 있고, 브로커는 헤더를 읽지 않고 그대로 저장·전달한다. 우체국이 봉투의 사건 번호를 안 읽고 배달만 하는 것과 같다.

Kafka 메시지는 key와 value만 있는 게 아니라 **헤더 칸이 따로** 있다(Kafka 0.11부터). trace 정보는 본문이 아니라 헤더에 싣는다.

```text
ProducerRecord
├ topic   : order.confirmed
├ key     : ORDER-1000
├ value   : {"orderId":"ORDER-1000",...}   ← 비즈니스 데이터
└ headers : [ traceparent = 00-T-…-03 ]    ← trace 정보
```

outbox라면 carrier를 Map으로 두고 그 값을 컬럼에 저장했다가, 꺼낼 때 Map으로 되돌려 extract한다(일반 지식). outbox는 몇 초·몇 분 뒤에 처리될 수 있어서 부모-자식으로 이으면 trace가 매우 길어진다. 그래서 span link("관련 있음")로만 잇기도 한다.

받는 쪽이 `spanBuilder`를 직접 써야 하는 건 **자동 계측이 안 되는 길로 받을 때만**이다. 평소(Agent가 아는 HTTP·Kafka)에는 Agent가 꺼내고 span까지 만든다. 남의 시스템이면 그쪽이 traceparent를 읽어 줘야 이어진다.

### 6. Kafka 자동 계측을 끄고 직접 잇기

세미나는 Agent가 하던 일을 보려고 일부러 Kafka 자동 계측을 끈다(`OTEL_INSTRUMENTATION_KAFKA_CLIENTS_ENABLED=false`, `OTEL_INSTRUMENTATION_SPRING_KAFKA_ENABLED=false`). 설정값은 **끄는 용도**고, 다시 잇는 건 코드다.

| 상태 | 결과 |
| --- | --- |
| 기본 (자동 켬) | 코드·설정 없이 이어진다 |
| 설정으로 끔 | 헤더가 `NO_HEADERS`, trace가 order에서 끊긴다 |
| 끈 상태 + 코드로 inject/extract | 다시 이어진다 |

```java
// 보내는 쪽 (order)
ProducerRecord<String, String> record = new ProducerRecord<>(TOPIC, key, payload);
propagator.inject(Context.current(), record.headers(), KafkaHeaderCarrier.SETTER);
kafkaTemplate.send(record);

// 받는 쪽 (notification)
Context parent = propagator.extract(Context.root(), record.headers(), KafkaHeaderCarrier.GETTER);
Span span = tracer.spanBuilder("order.confirmed process")
        .setParent(parent)
        .setSpanKind(SpanKind.CONSUMER)
        .startSpan();
try (Scope s = span.makeCurrent()) {
    notificationService.notify(event);
} finally {
    span.end();
}
```

extract만 하고 `makeCurrent()`만 해도 그 안의 span들은 이어지지만, "메시지를 받아 처리한 단계"가 안 보여서 보통 CONSUMER span을 만든다.

실습이 outbox를 흉내 낸 건 아니다. 이미 있는 Kafka에서 계측만 끄면 Agent 입장에선 모르는 길과 같은 상황이 되니, 그걸로 연습하는 것이다(강의안 표현은 "끄고 끊어 본 뒤 직접 복구").

### 7. 함정: inject만 하면 PRODUCER span이 없다

```text
Agent 자동                                수동 (inject만)
order SERVER                              order SERVER
└ order.confirmed publish   PRODUCER      └ order.confirmed process   CONSUMER
  └ order.confirmed process CONSUMER
```

inject는 **지금 현재 span**의 id를 싣는다. 수동 코드는 PRODUCER span 없이 inject해서 SERVER id가 실렸고, CONSUMER가 SERVER 바로 아래에 붙는다. Agent처럼 하려면 PRODUCER span을 열고 `makeCurrent()`한 **안에서** inject한다(강의안의 연습 문제).

```java
Span producer = tracer.spanBuilder("order.confirmed publish")
        .setSpanKind(SpanKind.PRODUCER).startSpan();
try (Scope s = producer.makeCurrent()) {
    propagator.inject(Context.current(), record.headers(), SETTER);
    kafkaTemplate.send(record);
} finally {
    producer.end();
}
```

발송 기록을 안 남기고 바로 상자를 보내면, 받는 쪽은 "주문 처리 중 갑자기 수령됨"으로 보이는 것과 같다.

### 8. 함정: 헤더 중복과 계측 두 벌

**① 한 메시지에 traceparent가 두 줄.** Kafka 헤더는 Map이 아니라 **목록**이라 같은 이름을 `add`하면 하나 더 붙는다. 받는 쪽이 어느 줄을 읽느냐에 따라 부모가 달라진다.

| | 규칙 |
| --- | --- |
| SETTER | 같은 키를 **remove 후 add** (덮어쓰기) |
| GETTER | **lastHeader**로 마지막 값을 읽는다 |

```java
static final TextMapSetter<Headers> SETTER = (headers, key, value) -> {
    if (headers == null) return;
    headers.remove(key);
    headers.add(key, value.getBytes(StandardCharsets.UTF_8));
};
```

대표적인 경우는 **재발행**이다. 받은 메시지의 헤더를 통째로 복사해 새 레코드를 만들고 새 traceparent를 add만 하면, 옛 줄 + 새 줄이 된다. 자동과 수동이 같이 inject하는 경우도 있다. 메시지를 두 개 보내는 건 문제가 아니다. 메시지마다 헤더가 따로 있어서, 같은 SERVER에서 보내면 둘 다 같은 traceparent를 갖고 받는 쪽 CONSUMER 둘이 형제로 붙는다.

**② 자동과 수동을 같이 켜면 span이 두 벌.** Agent의 Kafka 계측은 `kafka-clients`(PRODUCER)와 `spring-kafka`(CONSUMER) **두 개**다. 하나만 끄면 남은 쪽이 계속 span을 만들어 수동 span과 두 벌이 된다. 11장의 "Boot와 Agent를 같이 켜면 두 번 나간다"와 같은 이유다. 세미나 `KAFKA_AUTO=false`가 둘을 같이 끄는 이유다.

## 헷갈렸던 점

| 처음 생각 | 고친 생각 |
| --- | --- |
| OTel로 적히는 trace, span, 로그 모두 ThreadLocal의 OTel 부분에 있는 거 아냐? | ThreadLocal에는 Context(이름표)만 있다. 끝난 span과 로그는 SDK 대기열, 메트릭은 앱 메모리에 따로 모인다. |
| 그럼 큰 줄기인 trace만 적히는 거구나? | trace_id + 지금 어느 span인지 두 가지가 적힌다. |
| span은 ThreadLocal에 안 넣나? | 진행 중인 현재 span 하나는 Context가 가리킨다. 끝난 span은 대기열로 간다. |
| `end()`된 기본(Agent) span도 마찬가지야? | 같다. 같은 SDK라 생명주기가 같고, 시작·끝을 누가 부르느냐만 다르다. |
| 가장 깊은 span까지만 적고 스택처럼 정리되나? | 맞다. 안쪽이 먼저 끝나 보내지고 바깥이 차례로 정리된다. 되돌아갈 곳은 Scope가 기억한다. |
| SERVER span만 ThreadLocal에 있고 하위는 Scope로 관리? | ThreadLocal에는 그때그때 맨 위가 들어 있다. SERVER도 특별하지 않다. (예시로 말한 것이었다) |
| 외부 시스템에 traceparent를 넘기는 도구가 또 있고, 받는 곳도 이걸로 바로 받나? | 맞다. Propagator의 inject/extract다. 양쪽이 같은 형식이어야 한다. |
| Kafka는 Agent 설치도 안 했는데? | Agent는 Kafka를 쓰는 앱 쪽에 있다. 브로커는 헤더를 그대로 전달만 한다. |
| 아까 Tracer로 만드는 그런 거? | Propagator다. 받는 쪽은 Propagator로 꺼내고 Tracer로 span을 만들어 같이 쓴다. |
| outbox 컬럼에 traceparent를 넣으면 되는 거 아냐? | 맞다. carrier가 DB 컬럼이 되는 것이다. trace가 길어지면 span link도 고려한다. |
| 여기서 계속 나오는 Context는 뭘 뜻해? | "어느 trace의 어느 span"을 담은 사원증. `current()`, `root()`, `makeCurrent()`로 다룬다. |
| Kafka에 메시지를 따로 설정하지 않고 설정값만으로 되나? | 설정값은 자동 계측을 끄는 용도다. 다시 잇는 건 코드다. |
| 호출받은 쪽은 `tracer.spanBuilder`를 써야 하나? | 자동 계측이 안 되는 길로 받을 때만. 평소엔 Agent가 한다. |
| 실습은 outbox를 Kafka 설정을 빼서 흉내 낸 거지? | "Agent가 모르는 길"을 만들려고 끈 것이다. outbox 흉내라는 건 내 해석이다. |
| 끈 상태면 헤더를 직접 메시지에 담아 보내야 하나? | 맞다. 본문은 그대로, 헤더에만 넣는다. |
| 끈 상태면 보내는 행위도 span으로 직접 만들어야 하지? | 맞다. PRODUCER span을 만들고 그 안에서 inject한다. |
| 꺼낼 때 이름이 왜 없어? 뺀 채로 보내야 한다는 건가? | 헤더 없는 메시지가 가끔 오는 경우에 대비하는 것이다. 보내는 쪽은 당연히 inject한다. |
| 없으면 문제가 생기는 거 아냐? 무슨 말을 하고 싶은 거지? | 하고 싶은 말은 "받는 쪽 extract는 항상 `Context.root()`로 쓴다" 하나다. 끊긴 trace가 잘못 붙은 trace보다 낫다. |
| 보내는 쪽에서 root를 안 넣어 주면? | root는 받는 쪽만 쓴다. 보내는 쪽은 `current()`다. |
| (완전히 놓쳤다) Context에 뭐가 있고 누가 넣고 꺼내고 어떻게 전달하나 | 요청 하나가 order → Kafka → notification을 지나는 흐름으로 다시 정리했다. |
| `Context.root()`와 `Context.current()`는 같은 곳에 있는 게 아니야? | current는 ThreadLocal에서 읽고, root는 고정된 빈 값이다. |
| 보내는 쪽은 `current()`만, 받는 쪽은 `root()`만 쓰나? | inject/extract에서는 그렇다. |
| 보내는 쪽은 trace_id, 현재 span id를 보내나? `current()`로 traceparent를 심나? | 맞다. |
| 받는 쪽은 root로 뽑으면 traceparent 값이 나오나? | 헤더에서 뽑아 root 위에 얹는다. root는 빈 종이다. |
| Kafka는 단순 key:value 아냐? | 메시지마다 헤더 칸이 따로 있고, consumer에게 그대로 전달된다. |
| body만 다르게 두 번 보내면 Context가 같나? | 메시지 두 개는 헤더도 두 개라 문제없다. 함정은 메시지 하나에 inject가 두 번인 경우다. |
| 메시지 하나에 헤더가 두 개 있을 수 있나? 실패하면 헤더가 남나? 롤백은? | 있을 수 있다. Claude가 처음에 "같은 레코드로 재시도하면 생긴다"고 예를 들었는데 틀렸다. 보낸 `ProducerRecord`의 헤더는 읽기 전용이 된다. 실제로는 받은 헤더를 복사해 재발행할 때 생긴다. 전송 실패에 롤백 개념은 없다. |
| record 객체가 final이 기본인 Java record? | 아니다. Kafka의 `ProducerRecord` 클래스다. |

### 확인 문제

**Q1.** Agent가 모르는 사내 전용 큐로 order가 보내고 shipping이 받는데, shipping span이 따로 떨어져 있다. ① 왜 끊기나 ② 양쪽에서 무엇을 해야 하나, `current()`와 `root()`는 어디에 ③ 메시지의 무엇에 싣고, 안에 무엇이 들어 있나

내 답:

> 1. 앞 단원에서 봤듯이 기본적으로 agent 나 starter 는 http 나 kafka 와 같은 범용적인 내용은 외부 호출에 관해서 모두 자동으로 계측을 진행합니다. 이또한 마찬가지로 외부 서비스를 호출할때 기존에 진행하던 트레이스와 span 을 모두 담아서 보내게 되지만 이를 otel 이 예상할 수 없는 내부 큐를 사용해서 주고 받으면 그 사실을 agent 는 알아차릴 수 없습니다. 때문에 트레이스가 끊기면서 다른 작업 처럼 보이게 됩니다.
> 2. 보내는 쪽에서는 전달을 할때 헤더 설정으로 Context.current() 를 해줘서 헤더에 있는 값을 꺼내어 메세지로 넣어줘야 하고 받는 쪽은 해당 헤더 값을 꺼내는 Context.root() 를 이용해야 합니다.
> 3. 이을때 메시지는 traceparent 에 해당하는 값을 넣어 버전, 트레이스 id, span id, 코드(0, 1, 2, 3) 과 같은 값을 넣어주면 됩니다

채점: ① 정답 ③ 거의 정답(본문이 아니라 헤더, span id는 보내는 쪽의 현재 span id) ② 섞였다. `current()`는 헤더가 아니라 스레드의 Context이고 inject가 헤더에 넣는다. 꺼내는 건 extract이고 root는 빈 종이다. 받는 쪽이 span을 만들고 `makeCurrent()`하는 게 빠졌다.

다시 낸 문제: ② 각 쪽의 메서드, `current()`·`root()`의 역할, 꺼낸 다음 할 일

> current 는 보내는 쪽에서 자신의 현재 정보를 적어주는 역할이고 root는 받는 쪽이 메세지에서 헤더에 있는 정보를 꺼내 입력하는 행위이빈다.
> 받는 쪽에서는 헤더를 기반으로 span 을 분석하고 makeCurrent() 를 통해서 연속되도록한다

채점: 통과. root는 행위가 아니라 꺼낸 걸 적을 빈 종이이고, span은 "분석"이 아니라 꺼낸 Context를 부모로 "만든다".

**Q2.** Kafka 자동 계측을 끄고 수동으로 바꾼 팀. ① PRODUCER span이 사라지고 CONSUMER가 SERVER 바로 아래 ② `KAFKA_CLIENTS`만 끄고 배포했더니 CONSUMER span이 두 개씩 ③ 재발행 서비스에서 한 메시지에 traceparent가 두 줄

내 답:

> 1. span 을 잘 못 가져와서??
> 2. 몰라 일단 해당 설정을 끄면 자동으로 코드를 매기는 쪽에서 정리를 해주는데 이걸 수동으로 하다가 뭔가 문제가 생기면서 중복된 span 이 생기겠지 뭐...뭔가를 안꺼서 두개가 동시에 도는데 이중에 뭐...하나만 끈건가?
> 3. 재발행을 할때 record 에 적힌 첫 발행에 담긴 헤더를 그대로 재사용하면서 문제 발생 그래서 재발행 할때는 기존의 헤더를 지우던 아니면 추가하는 로직을 넣지 말던 둘 중에 하나를 하면 된다

채점: ③ 정답(remove 후 add, GETTER는 lastHeader) ② "하나만 끈 건가"가 정답이지만 이유가 빠짐 ① 틀림.

다시 낸 문제: ① "현재 span"을 넣어 설명하고 해결 ② 두 개가 되는 이유

> 1. 원래 자동으로 진행하면 kafka에 메세지를 발행하는것도 span 으로 측정이 되는데 이 설정을 끄면 측정이 안되기 때문에 수동으로 할 경우 보내는 로직에 span 이 추가되는 로직을 만들어줘야 한다
> 2. kafka 는 계측 방식이 2개로 존재합니다. 하나는 보내는 kafka-clients, 하나는 받는 spring-kafka 이 두개는 각각 측정을 하게 되는데 보내는 곳만 껐으니 받는 쪽에서는 여전히 자동 측정을 진행합니다. 근데 한쪽 만 끄고 안잡힐거라고 생각해서 반대편에서 받는 코드를 작성하면서 2줄이 잡힐 수 있습니다

채점: 통과. ①은 PRODUCER span을 `makeCurrent()`한 **안에서** inject해야 parent-id가 PRODUCER가 된다는 점을 보탰다.

## 예제와 확인 결과

세미나 실습은 직접 돌리지 않았다. 아래는 강의안에 실린 설정과 실측 결과다.

**실습 설정과 목표**
- `sessions/04-propagation/compose.yaml`로 gateway, order, inventory, notification과 Kafka를 Agent 2.31.1로 띄운다.
- `KAFKA_AUTO=true|false`가 `x-kafka-instrumentation`으로 order·notification에 두 계측 끄기 변수를 넣는다. `VARIANT=start|solution`으로 실습 코드를 고른다.
- 고칠 곳은 order(보내는 쪽)와 notification(받는 쪽)이다.

| 실습 | 하는 일 | 결과 |
| --- | --- | --- |
| ① 관찰 | 기본값으로 띄운다 | `[propag] OK`, 네 서비스가 한 trace. 헤더에 `traceparent:00-...-03` |
| ② 끄기 | `KAFKA_AUTO=false` | `[propag] FAIL`, 헤더 `NO_HEADERS`. FAIL이 기대 결과다 |
| 4-1 | `KafkaHeaderCarrier.SETTER` + inject | 헤더에 traceparent가 다시 보인다. 아직 FAIL |
| 4-2 | GETTER(lastHeader) + `extract(Context.root(), ...)` + CONSUMER span | `[propag] OK`. CONSUMER의 부모는 order SERVER span |

**Agent 자동 계측의 메시징 span (강의안 p.13 실측)**

```text
GET /internal/orders/{orderId}     order         SERVER
├ GET                              order         CLIENT     (→ inventory)
└ order.confirmed publish          order         PRODUCER   scope io.opentelemetry.kafka-clients-0.11
  └ order.confirmed process        notification  CONSUMER   scope io.opentelemetry.spring-kafka-2.7
```

- span 이름은 `<destination> <operation>`이다.
- Agent 2.31.1은 옛 semconv 키 `messaging.operation`을, 수동 CONSUMER span은 현행 키 `messaging.operation.type`을 쓴다. 같은 의미의 키가 다른 이름이 되지 않게 주의한다(12장의 키 이름 규칙).
- 수동 span의 scope는 `com.seminar.otel.notification`이다.
- Agent의 계측 모듈은 `OTEL_INSTRUMENTATION_<이름>_ENABLED`로 하나씩 끌 수 있다.

강의안에 없고 일반 지식인 것: Kafka 헤더가 0.11부터 생겼다는 것, 보낸 `ProducerRecord` 헤더가 읽기 전용이 된다는 것, 재발행 예시, outbox에 traceparent를 저장하는 코드와 span link.

## 남은 질문

- ~~같은 앱 안에서 다른 스레드로 넘어가면 Context는 어떻게 되나~~ → [14장](thread-context.md)에서 정리했다. Context 객체를 기록에 담아 넘기고 받는 스레드에서 `makeCurrent()`한다.
- outbox처럼 오래 걸리는 비동기 처리는 부모-자식과 span link 중 무엇으로 잇는 게 좋을까
- baggage는 무엇을 담고 언제 쓰나

## 참고 자료

- [OpenTelemetry 세미나(VSFe/otel-seminar)](https://github.com/VSFe/otel-seminar) 4회차 강의안 `04-distributed-trace-context-propagation.pdf`, `sessions/04-propagation`
- [W3C Trace Context](https://www.w3.org/TR/trace-context/), [Level 2](https://www.w3.org/TR/trace-context-2/)
- [OpenTelemetry — Context propagation](https://opentelemetry.io/docs/concepts/context-propagation/)
- [OpenTelemetry — Messaging spans](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/)
- [OpenTelemetry Java Agent — Disable instrumentations](https://opentelemetry.io/docs/zero-code/java/agent/disable/)
