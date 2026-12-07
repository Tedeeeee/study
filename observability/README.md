# 모니터링과 옵저버빌리티

[전체 목차](../README.md)

시스템을 이해하기 위해 로그·메트릭·트레이스를 어떻게 남기고 잇는지, OpenTelemetry가 그 생성과 전송을 어떻게 표준화하는지, 코드를 고치지 않고 계측하는 방법은 무엇인지 공부한다. 참고 자료와 실습 환경은 [OpenTelemetry 세미나(VSFe/otel-seminar)](https://github.com/VSFe/otel-seminar) 0~6회차를 쓴다.

## 읽는 순서

1. [모니터링과 관측성은 뭐가 다를까?](monitoring-vs-observability.md)
   - 미리 정한 질문과 정하지 못한 질문, p99, MSA에서 요청이 끊기는 이유와 컨텍스트 전파를 정리한다.
2. [Metric·Log·Trace는 각각 어떤 질문에 답할까?](signals-and-cardinality.md)
   - 세 signal의 질문·비용·약점, Trace 샘플링, Metric이 앱 메모리에서 쌓였다 나가는 방식, 라벨 카디널리티를 정리한다.
3. [Trace와 Span은 어떻게 생겼고, 서비스 경계를 어떻게 넘을까?](trace-and-context-propagation.md)
   - Span 구조와 kind, `traceparent` 헤더, CLIENT·SERVER Span 쌍, ThreadLocal로 부모 찾기, `@Async`와 TaskDecorator를 정리한다.
4. [Metric은 무엇으로 잴까?](metric-instruments.md)
   - Counter, UpDownCounter, Histogram, Gauge의 차이와 p99를 구하는 원리, 동기/비동기를 고르는 기준을 정리한다.
5. [세 signal은 어떻게 이어질까?](connecting-signals.md)
   - MDC와 OTel Context, Agent의 trace_id 복사, Exemplar, Resource의 `service.name`으로 세 signal을 잇는 방법을 정리한다.

**Part 2. OpenTelemetry 구조**

6. [APM이 있는데 OTel은 왜 나왔을까?](why-opentelemetry.md)
   - 계측 모듈·API·SDK·Exporter 부품, APM 벤더 종속과 헤더·전송 양식 문제, OpenTracing과 OpenCensus, OTel이 정한 것과 안 하는 것을 정리한다.
7. [API·SDK·Collector는 각각 무슨 일을 할까?](api-sdk-collector.md)
   - API와 SDK를 나눈 이유(SLF4J 비유)와 no-op, 기본 구현체가 정해지는 방식, Collector의 역할과 배포판, OTel이 만드는 것과 우리 몫을 정리한다.
8. [OTLP 메시지는 어떻게 생겼을까?](otlp-message.md)
   - Resource → Scope → 데이터 구조, Span Event와 LogRecord의 차이, 4317(gRPC)·4318(HTTP)과 protobuf·HTTP/2, semconv와 OTLP의 경계를 정리한다.
9. [Collector는 데이터를 어떻게 처리할까?](collector-pipeline.md)
   - receiver·processor·exporter와 pipeline, processor 순서와 개인정보 지우기, tail sampling, Agent·Gateway 배포와 각각이 보는 범위를 정리한다.

**Part 3. 코드 수정 없이 계측하기**

10. [Java Agent·Boot 내장·OTel Starter는 구조가 어떻게 다를까?](zero-code-paths.md)
    - 세 방식이 끼어드는 곳(JVM 클래스 로딩 vs Spring Bean)과 잡히는 범위, Agent jar가 JVM에 붙는 방식, Micrometer 창구와 OTLP 출구, signal마다 흩어진 Boot 설정과 로그 appender 연결을 정리한다.
11. [같은 요청인데 왜 이름·단위·Resource가 다를까?](zero-code-differences.md)
    - Micrometer와 semconv의 이름·단위(ms/s)·라벨 차이, Resource의 양, `OTEL_SERVICE_NAME`, 로그 연결선, 두 경로 중복, Starter의 Boot 버전 결합, "코드 변경 0"의 전제를 정리한다.

**Part 4. 코드로 직접 계측하기**

12. [Agent가 못 잡는 비즈니스 로직은 어떻게 계측할까?](manual-span.md)
    - Agent가 비워 두는 곳, `@WithSpan`과 Tracer API, `startSpan`과 `makeCurrent`, attribute·event·status·exception, `GlobalOpenTelemetry`와 Agent가 없을 때, `end()`·Scope와 ERROR 판정 함정, 키 이름과 버전 순서를 정리한다.
13. [HTTP가 아닌 길로 넘어가면 trace는 왜 끊길까?](cross-process-propagation.md)
    - ThreadLocal의 Context와 Scope, `traceparent`, Propagator의 `inject(current)`·`extract(root)`, Agent가 잇는 길과 못 잇는 길, Kafka 헤더와 수동 전파, PRODUCER span·헤더 중복·계측 두 벌 함정을 정리한다.
14. [다른 스레드로 넘어가면 trace는 어떻게 될까?](thread-context.md)
    - ThreadLocal과 전용 스레드, Executor 제출만 잇는 Agent, 읽기(`current`)·만들기(`startSpan`)·쥐기(`makeCurrent`), Context를 기록에 담아 넘기기, 2차 `makeCurrent` 누락 함정, trace 길이와 응답 시간의 차이를 정리한다.

**Part 5. Collector 운영**

15. [Collector는 왜 두고, Agent와 Gateway는 어떻게 나눌까?](collector-agent-gateway.md)
    - 앱이 Collector 주소만 아는 구조, 없을 때의 문제 세 가지, 배포판, 앱 → Agent → Gateway → 백엔드 길과 HTTP·gRPC·protobuf, 역할 분담과 hostmetrics, `resourcedetection`의 `override: false` 실측, 메모리 한도 128·384MiB를 정리한다.
16. [Collector가 잘 돌고 있는지 어떻게 볼까?](collector-self-monitoring.md)
    - 셀프 모니터링의 세 창문(health_check 생사, zpages 구성, 자체 메트릭 accepted vs sent), 감시자의 감시자, debug exporter 팬아웃과 성능, `otelcol validate`가 못 잡는 것, 흔한 함정 네 가지를 정리한다.
17. [processor 체인은 어떤 순서로 쌓을까?](processor-chain.md)
    - 순서 = 비용, OTTL과 `error_mode`, filter의 구멍 기준, transform의 2차 방어선 한계, Resource 칸·키·도구 구분과 insert·upsert(누가 정답인가), tail_sampling 정책과 실측, 신호별 조립을 정리한다.
18. [샘플링하면 지표는 어떻게 세나?](sampling-and-metrics.md)
    - 샘플링 뒤 RED 왜곡, 버리기 전 복사(팬아웃)와 connector(`forward`·`spanmetrics`), gateway 파이프라인 다섯 개, spanmetrics 설정, cardinality(96 series), exemplar의 `trace not found`, `decision_wait`보다 늦은 span, 0.161 이름 변경과 라벨 함정, 앱·agent는 재고 gateway가 요리하는 역할 분담을 정리한다.
19. [백엔드가 죽으면 데이터는 어디서 사라질까?](backend-failure-queue.md)
    - exporter의 sending_queue와 재시도, Tempo 정지 실측(약 3,665 span 유실, 입구 거부 0), 큐의 단위(배치)와 `num_consumers`, 두 손실 경로(`enqueue_failed`·`send_failed`), 큐 100 비교와 persistent queue, back pressure가 gateway에서 멈춘 이유, 큐 알림이 안 울리는 함정을 정리한다.

### 기존 정리

공부 계획을 세우기 전에 쓴 노트다. 아래 계획의 해당 주제를 통과하면 새 노트로 바꾼다.

- [관측 데이터를 어떤 형식으로 수집하고 관리할까?](opentelemetry-and-collection.md)
  - 공통 속성과 OTel을 이해하고, 시계열·샘플링·배치·재시도·보관 정책을 살펴본다.
- [APM 서비스와 오픈소스 조합은 어떻게 다를까?](apm-and-backends.md)
  - 대표 제품과 OSS 조합의 수집·저장·조회 흐름, 직접 구현할 때의 책임을 비교한다.

## 공부 계획

주제를 통과하면 체크하고, 노트를 위 "읽는 순서"에 올린다.

**Part 1. 관측 기본**

- [x] 1. 모니터링과 관측성은 뭐가 다를까? — 미리 정한 질문과 정하지 못한 질문, 모니터링이 답하는 범위
- [x] 2. Metric·Log·Trace는 각각 어떤 질문에 답할까? — 비용과 약점, 카디널리티
- [x] 3. Trace와 Span은 어떻게 생겼고, 서비스 경계를 어떻게 넘을까? — 부모-자식 관계, `traceparent`, 컨텍스트 전파
- [x] 4. Metric은 무엇으로 잴까? — Counter, UpDownCounter, Histogram, Gauge, 동기와 비동기 Instrument
- [x] 5. 세 signal은 어떻게 이어질까? — 로그 속 trace_id(appender와 MDC), Exemplar, `service.name`

**Part 2. OpenTelemetry 구조**

- [x] 6. APM이 있는데 OTel은 왜 나왔을까? — 도구마다 제각각인 문제, 벤더 종속, OpenTracing + OpenCensus
- [x] 7. API·SDK·Collector는 각각 무슨 일을 할까? — OTel이 표준화하는 것과 안 하는 것
- [x] 8. OTLP 메시지는 어떻게 생겼을까? — Resource → Scope → 데이터, 4317/4318 포트, semconv
- [x] 9. Collector는 데이터를 어떻게 처리할까? — receiver → processor → exporter, Agent와 Gateway 배포

**Part 3. 코드 수정 없이 계측하기**

- [x] 10. Java Agent·Boot 내장·OTel Starter는 구조가 어떻게 다를까?
- [x] 11. 같은 요청인데 왜 이름·단위·Resource가 다를까? — 실습 비교와 흔한 함정

**Part 4. 코드로 직접 계측하기** (세미나 3·4회차, 2026-11-26 추가)

- [x] 12. Agent가 못 잡는 비즈니스 로직은 어떻게 계측할까? — Tracer로 span 직접 만들기, `@WithSpan`, `addEvent`·`recordException`
- [x] 13. HTTP가 아닌 길로 넘어가면 trace는 왜 끊길까? — Context와 propagator, Kafka 헤더에 `inject`·`extract`
- [x] 14. 다른 스레드로 넘어가면 trace는 어떻게 될까? — Executor 자동 전파와 직접 만든 큐, 요청 스레드에서 Context 잡아 두기

**Part 5. Collector 운영** (세미나 5·6회차, 2026-12-04 추가)

- [x] 15. Collector는 왜 두고, Agent와 Gateway는 어떻게 나눌까? — 앱이 알아야 할 것 줄이기, 없을 때의 문제, 배포판, 역할 분담, `resourcedetection`의 `override`
- [x] 16. Collector가 잘 돌고 있는지 어떻게 볼까? — zpages, health_check, 자체 메트릭(accepted vs sent), debug exporter 팬아웃과 validate, 흔한 함정
- [x] 17. processor 체인은 어떤 순서로 쌓을까? — 순서 = 비용, `error_mode`, OTTL, filter·transform·resource·tail_sampling
- [x] 18. 샘플링하면 지표는 어떻게 세나? — connector(`forward`·`spanmetrics`) 분기, cardinality, exemplar와 `decision_wait` 함정
- [x] 19. 백엔드가 죽으면 데이터는 어디서 사라질까? — exporter 큐와 재시도, 두 가지 손실 경로, back pressure가 멈추는 곳

세미나 실습은 직접 돌리지 않는다. 필요하면 그 단원에서 실습 설정과 목표만 정리한다.

기존 노트와 겹치는 주제: `opentelemetry-and-collection.md`는 7~9번과 겹치지만 실패 지점 구분·보관 기간·재시도 같은 운영 내용이 남아 있어 그대로 둔다. `apm-and-backends.md`는 6번과 일부 겹치지만 제품·저장소 비교가 중심이라 그대로 둔다.

## 기록 기준

- 각 문서는 시작한 질문, 이해한 내용, 헷갈렸던 점, 예제와 확인 결과, 남은 질문, 참고 자료를 연결한다.
- 헷갈렸던 점에는 공부하며 실제로 헷갈린 것과 확인 문제·내 답을 남긴다.
- 설명용 예제와 실제로 실행한 결과를 구분한다. 실행했다면 실행 환경과 관찰한 결과를 적는다.
- 일반적인 개념과 세미나 실습 환경에서 확인한 내용을 구분한다.
