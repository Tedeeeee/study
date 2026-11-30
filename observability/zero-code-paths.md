# Java Agent·Boot 내장·OTel Starter는 구조가 어떻게 다를까?

[목차](README.md) · [이전: Collector는 데이터를 어떻게 처리할까?](collector-pipeline.md) · [다음: 같은 요청인데 왜 이름·단위·Resource가 다를까?](zero-code-differences.md)

## 다루는 범위

Java(Spring Boot) 앱에 코드 수정 없이 OTel을 붙이는 세 가지 길을 비교한다. Java Agent, OpenTelemetry Spring Boot Starter, Spring Boot 내장 OpenTelemetry(Micrometer)다. 각 방식이 앱의 어디에 끼어드는지, 어디까지 잡는지, 설정과 로그 연결이 어떻게 다른지를 정리한다.

세미나 2회차(`sessions/02-zero-code`)의 설정 파일을 읽고 정리했다. 실습은 직접 돌리지 않았다.

## 시작한 질문

코드를 안 고치고 계측하는 방법이 세 가지나 있다는데, 결과가 똑같다면 왜 셋이나 있고 뭐가 다를까?

## 내가 이해한 내용

### 1. 세 가지 길

| | Java Agent | OTel Starter | Boot 내장 |
| --- | --- | --- | --- |
| 만든 곳 | OTel | OTel | Spring |
| 붙이는 법 | JVM 옵션 한 줄 (`-javaagent:...jar`) | Gradle 의존성 | Gradle 의존성 |
| 계측 창구 | OTel API | OTel API | **Micrometer** |
| 설정 | `OTEL_*` 환경변수 | `OTEL_*` 환경변수 (Agent와 같음) | `management.*` 프로퍼티 |
| 쓸 수 있는 앱 | Java 앱 전부 | Spring Boot | Spring Boot |

Agent와 Starter는 **OTel 가족**이라 설정이 똑같다. 세미나의 `agent.env`와 `starter.env`는 `JAVA_TOOL_OPTIONS=-javaagent:...` 한 줄만 다르다. Boot 내장은 **Spring 가족**이라 이름 체계가 다르다.

### 2. Agent는 JVM에서, Starter는 Spring 안에서 끼어든다

**Java Agent**는 별도 jar 파일(`opentelemetry-javaagent.jar`) 하나다. 안에 API, SDK, Exporter, 계측 모듈이 다 들어 있다.

```text
.java ─컴파일→ .class ─묶기→ app.jar ─실행→ 클래스 로딩(.class를 JVM 메모리에 올림)
                                              ↑ Agent가 여기서 바이트코드에 계측 코드를 끼워 넣음
```

- 앱을 하나 더 띄우는 게 아니다. **JVM 프로세스 하나에 jar 두 개가 같이 올라간다.** Agent jar는 혼자 실행되는 프로그램이 아니라 앱 JVM에 붙는 부품이다.
- 코드는 **jar 파일이 아니라 메모리에 올라간 클래스**에 끼워진다. `app.jar`는 그대로라서 Agent를 빼면 원래 앱으로 돌아간다.
- AspectJ의 **로드 타임 위빙**과 같은 방식이다. 컴파일 타임 위빙은 `.class` 파일 자체를 바꾸고, Spring AOP는 프록시 Bean을 만든다.
- 같은 JVM 안에서 돌아서 앱 메모리를 같이 쓴다. 시작 시간과 CPU도 조금 늘어난다. Starter·Boot도 SDK가 앱 안에서 도는 건 같다.

**Starter**는 앱의 의존성이다. Spring이 Bean을 만들 때 계측을 끼운다. Spring AOP 쪽에 가깝다.

그래서 잡히는 범위가 다르다.

```java
@Bean RestClient.Builder builder() { ... }   // Bean
RestTemplate legacy = new RestTemplate();    // 그냥 new
```

| | Bean | 그냥 `new` |
| --- | --- | --- |
| Agent | 잡힘 | 잡힘 (클래스 자체를 고쳐 놔서) |
| Starter | Spring이 자동 설정한 Bean이면 잡힘 | 안 잡힘 (Spring이 모르는 객체라서) |

**Agent는 넓게 잡고, Starter는 Spring 안에서 다루기 편하다.** Starter는 `-javaagent`를 못 쓰는 환경(GraalVM 네이티브 이미지)에서도 되고, 설정을 `application.yml`에 둘 수 있다. Spring이 주는 빌더 Bean으로 만들면 잡히고, 빠진 곳은 수동 계측(12장)으로 채운다.

주의할 점이 있다. Bean이면 다 잡히는 게 아니라 **Spring Boot가 자동 설정한 Bean**에만 계측이 붙는다. 세미나 starter 실습에는 `@Bean RestClient.Builder restClientBuilder() { return RestClient.builder(); }`가 들어 있다. 이 빈이 Boot의 자동 설정 빌더를 대신하면서(`@ConditionalOnMissingBean`) OTel 계측이 안 붙고, 서비스 경계에서 trace가 끊긴다. 이 함정은 공부하다 어려워서 넘어갔다.

Agent는 설정 파일 없이도 기본값으로 돈다(7장: Agent 2.x는 `http/protobuf`로 `localhost:4318`, `parentbased_always_on`, `unknown_service:java`). Agent 1.x와 SDK 단독은 gRPC `4317`이 기본이다. 보통 보낼 주소와 서비스 이름은 바꾼다. 방법은 환경변수, `-D` JVM 옵션, 별도 properties 파일 세 가지다. 세미나는 환경변수를 쓴다.

### 3. Boot 내장은 "Micrometer 창구 + OTLP 출구"다

Spring 앱은 오래 **Actuator + Micrometer + Prometheus + Grafana**로 메트릭을 모았다.

- Micrometer는 **메트릭용 SLF4J**다. 앱은 Micrometer에 기록하고, 어디로 보낼지는 **registry**(구현체)가 정한다.
- 흔한 조합은 `micrometer-registry-prometheus`다. 앱이 `/actuator/prometheus`에 숫자를 열어 두면 Prometheus가 주기적으로 긁어 간다(pull).
- 이 조합은 메트릭만 다룬다. trace는 따로(예전엔 Sleuth + Zipkin) 붙였다.

이미 짜 둔 Micrometer 코드를 OTel API로 바꾸긴 부담스럽다. 그래서 Boot 내장은 **창구(Micrometer)는 그대로 두고 출구만 OTLP로 바꾼다.** SLF4J 코드는 두고 Logback만 바꾸는 것과 같다. 중간 부품은 직접 만들지 않고 Spring이 만든 것을 의존성으로 넣는다.

| signal | 길 | 우리가 할 일 |
| --- | --- | --- |
| metric | Micrometer → `micrometer-registry-otlp` → Collector | 의존성 + 주소 설정 |
| trace | Micrometer Tracing → 다리(bridge) → OTel SDK → Collector | 의존성 + 주소 설정 |
| 로그 | Logback → `OpenTelemetryAppender` → OTel → Collector | 의존성 + 주소 설정 + **연결 코드** |

대가는 세 가지다.

1. **설정이 signal마다 흩어진다.** 주소를 세 군데에 따로 적는다. Collector 주소가 바뀌면 세 줄을 다 고쳐야 하고, 하나 빠뜨리면 그 signal만 옛 주소로 간다. Agent·Starter는 `OTEL_EXPORTER_OTLP_ENDPOINT` 한 줄이다.
2. **로그는 연결 코드가 더 필요하다.** Boot는 OTel 로그 통로(LoggerProvider)는 만들지만, Logback appender를 거기에 꽂지는 않는다. 의존성은 콘센트를 사 온 것이고, `OpenTelemetryAppender.install(openTelemetry)`가 벽에 꽂는 것이다. Starter는 선언된 appender에 SDK를 자동으로 install한다. Agent는 appender 없이 logback 로그 호출을 **바이트코드로 계측**해서 자동으로 보낸다(11장에서 강의안으로 고침).
3. **메트릭 이름이 Micrometer식으로 남는다.** 출구만 바뀌어서 `http.server.requests`(Micrometer)가 그대로 나간다. OTel semconv는 `http.server.request.duration`이다. 맞추려면 대시보드를 맞추거나 Collector processor에서 이름을 바꾼다(11장).

### 4. 강의안으로 보충한 것

세미나 2회차 강의안 PDF를 보고 나중에 덧붙였다.

- **Agent는 격리된 클래스로더를 쓴다.** 자기 OTel 라이브러리를 앱 라이브러리와 섞이지 않는 공간에 둔다. 그래서 앱의 Spring Boot 버전과 부딪히지 않는다.
- **Starter는 고칠 게 3개였고 Agent는 없었다.** Boot BOM이 OTel을 1.62로 내려서 `ClassNotFoundException`, Boot 4의 `spring-boot-restclient` 모듈 누락, 직접 만든 `RestClient.Builder` 빈이다(11장).
- **"코드 변경 0"은 전제가 있다.** 앱 코드가 `ObservationRegistry` 같은 경로 전용 빈에 기대면, Agent로 바꿀 때 `UnsatisfiedDependencyException`으로 앱이 안 뜬다(11장).
- **Starter는 `GlobalOpenTelemetry`를 등록하지 않는다.** 그래서 `GlobalOpenTelemetry.getTracer(...)`가 no-op이 된다. Agent는 등록한다.
- **Boot 내장과 Agent를 같이 켜면 모든 데이터가 두 번 나간다.**
- **`OTEL_EXPORTER_OTLP_ENDPOINT`는 기본 URL이다.** SDK가 `/v1/traces` 같은 경로를 붙인다. signal별 변수(`..._TRACES_ENDPOINT`)는 경로까지 포함한 전체 URL을 받는다.
- **고르는 기준(강의안):** 기존 Micrometer 대시보드를 지켜야 하면 Boot 내장, Agent를 못 쓰는 환경(네이티브 이미지, PaaS)이면 Starter, 그 밖에는 Agent다. 세미나는 3회차부터 Agent를 쓴다.

## 헷갈렸던 점

| 처음 생각 | 고친 생각 |
| --- | --- |
| receiver → processor → exporter는 Agent → Gateway → 목적지 같은 건가? (9장 복습 중) | 아니다. Collector **한 대 안**의 처리 과정(입고 → 포장 → 출고)이다. Agent·Gateway는 Collector를 어디에 몇 대 두느냐는 배치 얘기라, Collector마다 세 단계가 따로 다 있다. |
| 서비스 옆 Collector도 tail sampling을 할 수 있나? | 기능상 된다. 하지만 자기 서비스 span만 봐서 trace가 조각나므로 Gateway에서 하는 게 권장이다. |
| Agent는 설정 파일도 없이 그냥 되나? | 기본값으로 돈다. 주소와 서비스 이름은 보통 환경변수로 바꾼다. |
| Agent jar가 또 있어? OTel 전용 jar를 앱에 붙이나? | Agent가 곧 jar 하나다. 파일을 합치는 게 아니라 JVM이 둘을 같이 올린다. |
| jar가 메모리를 더 먹겠네? 같은 컴퓨터에 서버 여러 개 올린 느낌? | 먹는다. 하지만 프로세스가 따로 뜨는 게 아니라 앱 안에 부품이 붙는 것이다. 따로 뜨는 건 Collector Agent 쪽이다. 비유하면 Servlet Filter·AOP에 가깝다. |
| 컨테이너 안에서 jar 2개가 실행되나? | 파일은 2개지만 실행되는 JVM은 1개다. |
| 멀티 모듈은 JVM을 공유하나? | 빌드 단위일 뿐이다. 라이브러리 모듈은 각 jar 안에 복사되고, 실행 모듈은 jar·JVM이 각자 따로다. Gradle 실행은 루트에서 한 번, 의존성은 모듈별 `build.gradle`, 결과물은 모듈 폴더에 나온다. 세미나 `services/`가 이 구조다. |
| 컴파일 단계에서 AOP가 적용되는 느낌이다 | 컴파일이 아니라 **클래스 로딩** 단계다. AspectJ 로드 타임 위빙과 같다. |
| 컴파일은 `.jar` → `.class`다 | `.java` → `.class`다. jar는 `.class`들을 묶은 압축 파일이다. |
| Starter가 편할 것 같은데, 안에서 `new`로 만든 외부 요청은 못 잡는구나 | 맞다. Bean 빌더로 만들거나 수동 계측으로 채운다. 대신 네이티브 이미지·`application.yml` 같은 장점이 있다. |
| Starter는 정석에 맞춰 만들어 유연성이 떨어지고, Agent는 훨씬 유연하다 | "더 많이 잡는다"는 맞다. "유연하다"는 기준에 따라 반대다. Spring 안에서 손보기는 Starter가 쉽다. |
| Micrometer 방식 호출을 잘 모르겠다 | Micrometer는 메트릭용 SLF4J, registry는 구현체다. Boot 내장은 registry만 OTLP용으로 갈아 끼운다. |
| 중간에서 세 signal을 보내 주는 걸 만들어야 하고, 이름도 직접 맞춰야 하나? | 직접 만들지 않고 의존성을 넣는다. 이름은 바꿔 주지 않아서 Micrometer식으로 나간다. |
| Logback은 무슨 말이지? 의존성 말고 또 연결이 필요해? | 로그만 appender를 OTel에 꽂는 코드가 한 번 더 필요하다. |

### 확인 문제

**Q1.** Bean으로 등록한 `RestClient.Builder`(A)와 `new RestTemplate()`(B)가 있다. ① Agent와 Starter에서 A·B가 각각 잡히는지와 이유 ② "Agent는 의존성이 없는데 어떻게 계측이 돼?"에 답하기

내 답:

> 1. agent 를 고르면 A와 B 둘다 트레이스가 잡힐거야 agetn 가 jvm 단위로 돌 고 있기 때문에 요청을 보낸 흔적을 바로 찾거든
> 근데 만약 starter 를 고르면 new 로 개발자가 직접 잡으면 트레이스를 잡을 수 없어 빈으로 등록된 애들만 잡을 수 있기 때문이지
> 2. agetn 는 의존성을 넣어서 맞추는게 아니라 jar파일을 같은 jvm에 띄우는 방식으로 기존의 app 과 합쳐서 계측하기 때문에 설정을 해놓으면 괜찮아

채점: 통과. 결론과 이유가 맞다. 보충할 점이 있다. Agent가 B까지 잡는 건 클래스를 로딩 시점에 고쳐 놓기 때문이다. 의존성이 필요 없는 건 API·SDK·Exporter·계측 모듈이 전부 Agent jar 안에 있어서다. "app과 합쳐서"보다 "같은 JVM에 같이 올라가서"가 정확하다. 채점 뒤에 "jar에 코드를 넣는 건가?"를 물어서, 파일이 아니라 메모리의 클래스에 넣는다는 것과 컴파일·클래스 로딩의 차이를 확인했다.

**Q2.** 원래 문제는 "trace 주소만 바꿨더니 metric은 옛 주소로 간다, 왜?"였다. 그런데 Micrometer 설명 중에 답이 다 나와서 바꿨다.

바꾼 문제: Actuator + Micrometer를 오래 쓴 팀이다. ① Boot 내장을 추천하는 이유와 기존 Micrometer 코드는 어떻게 되나 ② metric·trace는 오는데 로그만 안 온다. 뭐가 빠졌고, Agent였다면 왜 문제가 없었나

내 답:

> 1. 기존의 코드는 그대로 두고 otel 의 다른 의존성을 추가해서 트레이스를 모으고 메트릭은 기존에 모으고 있는 내용을 다시 otel 기준으로 변경하는것도 사용한다 그리고 로그도 다른 의존성을 추가한 다음 연결 통로를 install 하는 방식으로 사용하면 된다
> 2. agent 는 자동으로 logback appender 로 각 signal 을 연결하여 보내주는데 이렇게 기존의 micrometer 는 그걸 해주지 않느다

채점: 통과. 핵심(기존 코드 그대로, 로그는 appender를 install로 연결, Agent는 자동)이 맞다. 나중에 강의안을 보니 Agent는 appender가 아니라 바이트코드 계측으로 로그를 잡는다. 이건 채점할 때 Claude도 틀리게 설명했던 부분이다. 고칠 점이 세 가지 있다. 바뀌는 건 출구(registry)뿐이라 메트릭 이름은 Micrometer식으로 남는다. appender는 로그 전용이다. 연결을 안 해 주는 주체는 Micrometer가 아니라 Spring Boot다.

## 예제와 확인 결과

세미나 저장소 파일을 직접 읽었다. 실행하지는 않았다.

- `sessions/02-zero-code/compose.yaml`
  - profile 세 개(`boot`, `starter`, `agent`)로 같은 서비스를 세 방식으로 띄운다.
  - 호스트 포트(8080~8082)를 같이 써서 한 번에 하나만 띄운다.
  - 실습 목표는 같은 요청을 세 방식으로 보내고 결과가 어떻게 다른지 비교하는 것이다(11장).
- `solution/env/agent.env`, `starter.env`: `OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4318`, `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf` 등으로 내용이 같다. agent에만 `JAVA_TOOL_OPTIONS=-javaagent:/otel/opentelemetry-javaagent.jar`가 있다.
- `solution/env/boot.env`: `MANAGEMENT_OPENTELEMETRY_TRACING_EXPORT_OTLP_ENDPOINT`, `MANAGEMENT_OPENTELEMETRY_LOGGING_EXPORT_OTLP_ENDPOINT`, `MANAGEMENT_OTLP_METRICS_EXPORT_URL`로 signal마다 따로 적는다. 주석: "signal마다 설정 위치가 다르고 metric만 Micrometer 네임스페이스".
- `solution/gradle/otel-modes.gradle`
  - `services/build.gradle`의 subprojects 블록에서 `apply from`으로 읽는다.
  - boot는 `spring-boot-starter-opentelemetry`, `micrometer-registry-otlp`, `opentelemetry-logback-appender-1.0`을 넣는다.
  - starter는 `opentelemetry-spring-boot-starter`를 넣는다.
  - none(agent profile)은 의존성이 없다.
- `solution/common/src/boot/.../OtelLogbackConfig.java`: Boot 방식에서 appender를 직접 연결하는 코드다.

  ```java
  @Bean
  ApplicationListener<ApplicationStartedEvent> otelAppenderInstaller(OpenTelemetry openTelemetry) {
      return event -> OpenTelemetryAppender.install(openTelemetry);
  }
  ```
- `services/Dockerfile`
  - 이미지를 만들 때 GitHub 릴리스에서 Agent jar(v2.31.1)를 `/otel/`에 받아 둔다.
  - 실행 명령은 그냥 `java -jar /app/app.jar`다.
  - JVM이 시작할 때 `JAVA_TOOL_OPTIONS` 환경변수를 자동으로 읽어서, 이 변수를 줄 때만 Agent가 켜진다.
  - 빌드는 `./gradlew :${SERVICE_NAME}:bootJar`로 모듈별 jar를 만든다.
- `collector.yaml`: otlp(4317·4318) → batch(2s) → traces는 Tempo·debug, metrics는 Prometheus exporter(9464), logs는 Loki로 보낸다.

공식 문서 기준이고 세미나에서 확인하지 않은 것:
- Starter가 Bean 단위로 계측한다.
- Boot 내장의 metric은 OTel SDK를 거치지 않는다.
- Agent 설정에 `-D` 옵션이나 properties 파일도 쓸 수 있다.

## 남은 질문

- Agent의 Micrometer 다리(bridge)는 기본으로 꺼져 있나? 내 기억이라 확인이 필요하다.
- ~~세 방식에서 같은 요청의 span·메트릭 이름, 단위, Resource가 실제로 어떻게 다른가~~ → [11장](zero-code-differences.md)에서 정리했다.
- Boot 방식에서 `@RestControllerAdvice`로 처리한 예외도 span event로 남나? (8장에서 이어진 질문)
- Agent가 붙었을 때 메모리·시작 시간이 실제로 얼마나 늘어나나

## 참고 자료

- [OpenTelemetry 세미나(VSFe/otel-seminar)](https://github.com/VSFe/otel-seminar) 2회차 `sessions/02-zero-code`
- [OpenTelemetry — Java Agent](https://opentelemetry.io/docs/zero-code/java/agent/)
- [OpenTelemetry — Spring Boot Starter](https://opentelemetry.io/docs/zero-code/java/spring-boot-starter/)
- [Spring Boot — Observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html)
- [Micrometer](https://docs.micrometer.io/micrometer/reference/)
