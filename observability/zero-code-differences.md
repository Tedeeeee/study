# 같은 요청인데 왜 이름·단위·Resource가 다를까?

[목차](README.md) · [이전: Java Agent·Boot 내장·OTel Starter는 구조가 어떻게 다를까?](zero-code-paths.md) · [다음: Agent가 못 잡는 비즈니스 로직은 어떻게 계측할까?](manual-span.md)

## 다루는 범위

10장에서 본 세 경로(Boot 내장, OTel Starter, Java Agent)로 **같은 요청**을 계측했을 때, 결과 데이터가 어떻게 달라지는지 정리한다. span·metric 이름과 단위, 라벨, Resource, 로그 연결 방식이 다르다. 경로를 바꾸거나 섞을 때 생기는 함정도 같이 본다.

세미나 2회차 강의안 PDF(`docs/02-zero-code-instrumentation.pdf`)의 실측 비교표와 "흔한 함정" 쪽을 보고 정리했다. 실습은 직접 돌리지 않았다.

## 시작한 질문

세 경로 모두 OTLP로 Collector에 보내는데, 받은 데이터도 똑같을까? 경로를 바꾸면 대시보드와 알람은 그대로 쓸 수 있을까?

## 내가 이해한 내용

한 줄로 줄이면 이렇다. **Boot 내장은 Micrometer 규칙으로, Starter·Agent는 OTel semconv 규칙으로 이름을 붙인다.** 보내는 통로(OTLP)는 같아도 데이터에 붙은 이름과 단위와 꼬리표가 다르다.

### 1. span·metric 이름과 단위

| 항목 | Boot 내장 | Starter / Agent |
| --- | --- | --- |
| 루트 span 이름 | `http get /api/orders/{orderId}` | `GET /api/orders/{orderId}` |
| client span 이름 | `http get` | `GET` |
| span 속성 | `method` · `uri` · `status` · `outcome` · `exception` | `http.request.method` · `http.route` · `http.response.status_code` · `url.path` · `server.address` |
| metric 이름 (OTLP) | `http.server.requests` | `http.server.request.duration` |
| 단위 | **ms** | **s** |
| Prometheus 이름 | `http_server_requests_milliseconds_*` | `http_server_request_duration_seconds_*` |

span 개수는 둘 다 5개로 같았다. 잡는 범위는 같고 **이름 붙이는 규칙**이 다르다.

**단위 함정:** 같은 0.3초 요청이 Boot에서는 300, Starter·Agent에서는 0.3이다. "500보다 크면 알람"을 그대로 옮기면 500초가 돼서 알람이 안 울린다. 지표 이름도 바꾸고 기준값도 0.5로 바꿔야 한다. 저울 하나는 g, 하나는 kg으로 표시하는 것과 같다.

### 2. 이름이 같아도 라벨이 다르다

JVM 메모리 지표는 Prometheus 이름이 `jvm_memory_used_bytes`로 같다. 그 밑의 라벨(꼬리표) 이름이 다르다.

| | Boot 내장 | Starter / Agent |
| --- | --- | --- |
| heap / non-heap 구분 | `area` | `jvm_memory_type` |
| 메모리 영역 | `id` | `jvm_memory_pool_name` |

```text
Boot  : jvm_memory_used_bytes{area="heap"}            500MB
Agent : jvm_memory_used_bytes{jvm_memory_type="heap"} 500MB
```

Boot 시절 쿼리 `{area="heap"}`를 Agent 데이터에 쓰면 **에러 없이 빈 화면**이 나온다. `area`가 붙은 데이터가 없어서다. 에러가 안 나서 알아채기 어렵다. 서랍 이름표를 "옷"에서 "의류"로 바꿔 단 것과 같다. 안의 옷은 그대로인데 "옷" 서랍을 찾으면 안 나온다.

http 지표 라벨도 다르다. Boot는 `method` · `uri` · `status` · `outcome`, Starter·Agent는 `http_request_method` · `http_route` · `http_response_status_code`다.

지표 개수도 다르다. gateway 기준 Boot는 지표 이름이 69개, Agent는 25개였다. "예전에 보던 지표가 새 경로에도 다 있겠지"라고 가정하면 안 된다.

### 3. Resource(보낸 사람 정보)의 양

| | Boot 내장 | Starter / Agent |
| --- | --- | --- |
| 채우는 정보 | `service.name`, `telemetry.sdk.*` | 왼쪽 + `service.instance.id`, `service.version`, `host.*`, `os.*`, `process.*`, `container.id` |
| 송장 비유 | "보내는 사람: 주문팀" | "보내는 사람: 주문팀, 3번 서버, 컨테이너 abc, 버전 1.2" |

같은 서비스를 컨테이너 3개로 띄웠을 때 Starter·Agent는 `service.instance.id`로 어느 인스턴스가 느린지 찾을 수 있다. Boot는 셋 다 같은 이름이라 구분이 안 된다.

Boot는 한 서비스 안에서도 signal마다 보낸 SDK가 다르다. metric은 `io.micrometer 1.17.0`, trace·로그는 `opentelemetry 1.62.0`이다. 10장에서 본 것처럼 metric만 Micrometer가 직접 보내서다.

### 4. 서비스 이름을 정하는 곳

| 경로 | 서비스 이름을 정하는 곳 |
| --- | --- |
| Boot 내장 | `spring.application.name` |
| Agent | ① `OTEL_SERVICE_NAME` → ② 없으면 직접 추측(`spring.application.name`, jar 정보 등) → ③ 그것도 실패하면 `unknown_service:java` |

추측에 실패하면 모든 서비스가 `unknown_service:java` 하나로 뭉친다. `service.name`은 세 signal을 묶는 열쇠라서(5장) 이게 틀어지면 "어느 서비스 데이터인가"부터 헷갈린다. 택배 보낼 때 발신인 칸을 비워 두는 것과 같다.

그래서 Agent는 서비스마다 **환경변수 `OTEL_SERVICE_NAME`**(또는 `-Dotel.service.name`)으로 이름을 직접 정한다. `application.yml`의 `spring.application.name`은 Agent가 추측할 때 쓰는 재료일 뿐이다. 세미나 compose도 서비스마다 `OTEL_SERVICE_NAME`을 적는다.

### 5. 로그를 Collector로 보내는 연결선

| 경로 | 연결선 |
| --- | --- |
| Boot 내장 | 직접 꽂는다. `logback-spring.xml`에 appender를 선언하고, 앱이 뜬 뒤 `OpenTelemetryAppender.install(openTelemetry)`를 한 번 부른다 |
| Starter | 선언된 appender에 SDK를 자동으로 연결한다 |
| Agent | appender 없이, logback이 로그를 찍는 코드 자체를 바이트코드로 바꿔서 사본을 보낸다 |

연결만 되면 셋 다 로그에 `trace_id` · `span_id`가 정식 필드로 붙어서 도착한다. 멀티탭(appender)을 벽에 붙여 놓고 플러그를 안 꽂으면 전기가 안 오는 것과 같다. Starter·Agent는 꽂힌 채로 오는 제품이다.

이건 **MDC와 다른 얘기**다.

| | MDC에 넣기 (5장) | OTel로 보내기 (이번 장) |
| --- | --- | --- |
| 하는 일 | 현재 trace_id를 MDC에 넣는다 | 로그 한 줄 한 줄을 Collector로 보낸다 |
| 결과 | 콘솔·파일 로그 **글자 안에** trace_id가 찍힌다 | Loki 같은 곳에 로그가 **OTLP로 도착**한다 |

### 6. 두 경로를 같이 켜면 두 번 나간다

Boot 내장 OTLP 설정을 켜 둔 채 Agent를 붙이면, 두 경로가 서로를 모른 채 각자 계측한다. 같은 요청에 trace가 두 벌, 지표도 두 벌 생기고, 이름과 단위까지 달라서 `..._milliseconds_*`와 `..._seconds_*`가 나란히 쌓인다. 회의록을 두 사람에게 따로 맡긴 것과 같다.

해결은 **한 경로만 고르는 것**이다. Agent로 가면 Boot 쪽 `management.*` OTLP 내보내기를 끈다.

### 7. Starter는 Spring Boot 버전에 묶인다

세미나에서 Starter는 고칠 게 3개였고 Agent는 하나도 없었다.

| Starter에서 고친 것 | 무슨 일이었나 |
| --- | --- |
| 버전 충돌 | Boot BOM이 OTel 라이브러리를 1.62로 끌어내려서, Starter가 찾는 새 클래스가 없어 `ClassNotFoundException`(`InstrumentationUtil`, `ExtendedAttributeKey`)이 났다 |
| 모듈 누락 | Boot 4에서는 `spring-boot-restclient` 모듈을 따로 넣어야 했다 |
| 직접 만든 빈 | `RestClient.builder()`로 직접 만든 `RestClient.Builder` 빈이 Boot 자동 설정 빈을 대신해서, 계측이 안 붙고 서비스 경계에서 trace가 끊겼다 (10장) |

Starter는 `build.gradle` 안에 들어가서 **앱과 같은 라이브러리 묶음**을 쓴다. 그래서 BOM이 버전을 바꿀 수 있다. Agent는 자기 OTel 라이브러리를 jar 안에 들고 와서 **앱과 분리된 공간(격리된 클래스로더)**에 둔다. BOM이 버전을 맞추는 범위 밖이라 부딪히지 않는다. Agent가 최신이라서가 아니라 **섞이지 않아서** 괜찮은 것이다. Starter는 우리 집 냄비로 요리하는 요리사고, Agent는 자기 냄비를 들고 오는 출장 요리사다.

### 8. "코드 변경 0"의 전제

경로를 바꿀 때 코드를 안 고쳐도 되려면, **핵심 코드가 특정 경로에서만 생기는 빈에 기대지 않아야** 한다.

```java
public OrderService(ObservationRegistry registry) { ... }  // Micrometer 쪽 빈
```

Boot 내장에서는 `ObservationRegistry`가 있지만, Agent로 바꾸면서 Boot 설정을 끄면 이 빈이 없어진다. 그러면 앱이 뜰 때 `UnsatisfiedDependencyException`이 나서 **앱 자체가 안 뜬다.** 가스레인지를 인덕션으로 바꿨는데 냄비가 가스레인지 전용인 것과 같다.

계속 Boot 내장을 쓰면 문제없다. 경로를 **바꿀 때** 생긴다. Micrometer에만 해당하는 얘기도 아니고, 어느 경로든 그 경로 전용 빈을 직접 받아 쓰면 같은 일이 생긴다. 그래서 계측 관련 빈은 핵심 비즈니스 코드와 떼어 둔다.

### 경로를 맞추는 방법

이름과 단위가 섞이는 게 진짜 문제다. order는 Boot, inventory는 Agent면 같은 "응답 시간" 대시보드에 두 이름과 두 단위가 섞인다. 맞추는 방법은 세 가지다(일반 지식).

| 방법 | 설명 |
| --- | --- |
| 계측 방식을 하나로 통일 | 서비스마다 섞어 쓰지 않는다. 가장 단순하다 |
| Collector에서 변환 | processor(`transform` 등)로 이름과 단위를 바꾼다 (9장) |
| 대시보드를 규칙에 맞춤 | 쓰는 규칙에 맞춰 쿼리를 다시 쓴다. 세미나는 semconv 경로로 가면 Micrometer 대시보드 쿼리를 다시 써야 한다고 정리한다 |

## 헷갈렸던 점

| 처음 생각 | 고친 생각 |
| --- | --- |
| Boot 내장은 전부 다르네. 그래서 OTel 방식으로 변환하는 게 필요한 건가? | 꼭 OTel 방식일 필요는 없다. 한 규칙으로 맞추는 게 핵심이다. 통일, Collector 변환, 대시보드 맞추기 중 고른다. 문제는 섞일 때다. |
| 내장은 단순한 데이터만 나오고 Starter·Agent는 훨씬 자세한 정보가 나온다 | Resource(보낸 사람 정보)가 그렇다. Boot는 서비스 이름 정도, Starter·Agent는 서버·컨테이너·버전까지 적어서 인스턴스를 구분할 수 있다. |
| (라벨 설명을 듣고) 무슨 말이지? | 지표 이름까지는 같고, 그 밑의 꼬리표(라벨) 이름이 달라서 예전 쿼리로는 안 보인다. |
| Boot는 ms, Starter·Agent는 s | 맞다. 그래서 지표 이름도 다르고 알람 기준도 1000배 차이로 바꿔야 한다. |
| 서비스 이름은 무조건 정해야겠네? 설정에서 적나? | 사실상 필수다. Agent는 `application.yml`이 아니라 환경변수 `OTEL_SERVICE_NAME`(또는 `-D` 옵션)으로 적는다. |
| Agent가 로그를 잡는다는 건 OTel에서 받아서 MDC로 보내는 걸 말하나? | 다른 일이다. MDC는 내 로그 글자에 trace_id를 찍으려는 것이고, 이건 로그를 Collector로 보내는 것이다. Agent는 둘 다 해 준다. |
| 연결을 install로 한 번 해야 한다는 거지? | Boot 내장일 때만 직접 한다. Starter·Agent는 알아서 한다. |
| "코드 변경 0"의 전제는 Micrometer를 계속 쓰고 싶을 때 얘기인가? | Micrometer 빈을 쓰다가 **다른 경로로 갈아탈 때** 생기는 문제다. 계속 쓰면 문제없다. 어느 경로든 전용 빈에 기대면 같다. |
| Agent는 최신 jar를 붙여 쓰는 거라 버전 문제가 없다 | 최신이라서가 아니라 앱 라이브러리와 분리돼 있어서다. |
| jar를 붙이는 거라 우리가 조작할 수 없어서 문제가 안 된다 | `build.gradle` 밖에 있어서 Boot BOM이 버전을 맞추는 범위 밖이라 문제가 안 된다. |

10장 내용 중 고친 것도 있다. 10장 Q2 채점 때 "Agent는 logback appender를 자동으로 붙인다"고 했는데, 강의안을 보니 appender가 아니라 **바이트코드 계측**이었다. 10장 노트도 같이 고쳤다.

### 확인 문제

**Q1.** Boot 내장으로 운영하다 Agent로 갈아탔다(Boot OTLP 설정은 끄고 Agent만 붙임). ① `jvm_memory_used_bytes{area="heap"}` 대시보드가 에러 없이 비었다 ② "응답 시간 500보다 크면 알람"이 1초 요청에도 안 울린다 ③ 세 서비스가 `unknown_service:java` 하나로 뭉쳤다. 각각 원인과 해결은?

내 답:

> 1. boot 내장과, otel 은 서로 jvm 의 상태를 보는게 jvm_memory_used_bytes 로 똑같지만 하위의 jvm 의 상세 데이터를 보기 위한 이름이 다릅니다. area는 boot 내장에서만 사용하기 때문에 otel 과 연동이 되지 않아서 안보입니다. 그래서 otel 에 맞는 이름을 사용하면 됩니다(이름은 못외웠ㄴ어.,...)
> 2. boot 내장 과 otel 의 시간 단위가 다르기 때문입니다. 기존의 boot 는 ms 단위로 시간을 재지만 otel 은 s 단위 이기 때문에 응답시간이 500 보다 크다고 설정하고 otel 로 변경하면 500초 초과를 확인하게 되면서 울리지 않습니다
> 3. 각각의 모니터링은 서비스마다 자신의 이름을 설정해줘야 합니다. 그럼 받는 쪽에서도 누구의 resource 인지 읽을 수 있기 때문입니다

채점: 통과. 원인은 셋 다 맞다. 빠진 것은 해결 쪽이다. ①은 `jvm_memory_type="heap"`으로 바꾼다. ②는 지표 이름을 `..._seconds_*`로 바꾸고 기준을 0.5로 한다. ③은 Boot 때는 `spring.application.name`을 읽었는데 Agent는 `OTEL_SERVICE_NAME`을 보고, 없으면 추측하다 실패해서 `unknown_service:java`가 된다. 서비스마다 환경변수로 정한다. 채점 뒤에 "2번은 0.n으로, 3번은 설정에서 바꾸면 된다"고 보충했다.

**Q2.** Boot 내장 앱을 손보는 중이다. ① Boot OTLP를 켠 채 Agent를 붙였더니 `..._milliseconds_*`와 `..._seconds_*`가 같이 쌓이고 trace도 두 벌이다 ② Agent를 떼고 Boot만 쓰는데 appender 선언은 있는데 로그만 0건이다 ③ Starter로 바꿨더니 `ClassNotFoundException`이 났다. Agent에서는 없었는데 왜?

내 답:

> 1. Boot내장을 없애지 않고 올렸기 때문입니다. 내장을 두고 otel 을 올리면 중복되어서 올라갈 뿐 둘 중 하나가 사라지는 시스템이 아닙니다
> 2. 로그를 연결은 해도 collector 로 보내주는 로직이 빠졌기 때문입니다. 어느 코드에 붙여야 하는지는 모르겠지만 install 을 넣어줘야 내장을 통해 모은 로그를 otel 로 보내줄수 있습니다
> 3. Agent 는 jar 이기 때문에 모니터링에 필요한 모든 class 가 클래스 로딩 시점에서 코드로 합쳐지는 반면 Starter 는 의존을 추가하는 행위라서 빠진 부분이 있을 수 있지만 자세히는 모릅니다

채점: ①② 통과, ③ 부분 정답. ①은 `management.*` OTLP를 끄고 하나만 남기면 된다. ②의 install은 앱이 뜬 직후(`ApplicationStartedEvent` 리스너)에 부른다. ③은 핵심인 **버전 충돌**이 빠졌고, Agent의 라이브러리가 앱 코드에 합쳐진다는 건 틀렸다. 분리된 공간에 따로 있다.

다시 낸 문제: ③을 "버전"이라는 말을 넣어서 설명하기

> 아 기존에 사용하던 Spring Boot 가 BOM 을 사용해서 라이브러리들의 모두 버전 충돌이 나지 않게 하지만 이때 버전이 묶이면서 오히려 otel 의 계측 도구가 버전 저하로 인해 없어질 수 있기 때문에 발생할 수 있습니다

채점: 통과. Starter 쪽 원인이 정확하다. Agent 쪽을 묻자 "Agent는 최신 jar를 붙여 쓰는 거라 괜찮다", "우리가 조작할 수 없어서 문제가 안 된다"고 답했다. 최신이라서가 아니라 BOM 범위 밖에 따로 있어서라고 고쳤다.

## 예제와 확인 결과

세미나 실습은 직접 돌리지 않았다. 아래는 강의안에 실린 실측 결과다.

**실습 설정과 목표**
- `sessions/02-zero-code/compose.yaml`의 profile 세 개(`boot`, `starter`, `agent`)로 같은 gateway → order → inventory 서비스를 차례로 띄운다.
- 같은 요청을 보내고 `scripts/verify.sh`로 Tempo(trace), Prometheus(metric), Loki(log)에 무엇이 들어왔는지 확인한다.
- 목표는 "같은 서비스, 같은 OTLP, 다른 계측 주체"일 때 결과가 어떻게 다른지 비교하는 것이다.

**강의안 실측 비교 (p.29~30, 35, 37)**

| 항목 | Boot 내장 | Starter / Agent |
| --- | --- | --- |
| span 개수 | 5 | 5 |
| gateway 지표 이름 수 | 69 | 25 |
| Resource SDK | metric `io.micrometer 1.17.0`, trace·log `opentelemetry 1.62.0` | `opentelemetry 1.65.0` + `telemetry.distro.*` |
| trace_id가 붙은 로그 (gateway / order / inventory, 20줄 중) | 20 / 20 / 18 | 20 / 20 / 20 |

- Starter만 Agent와 다른 점: span에 `thread.id` · `thread.name`이 붙고, client span에 `network.protocol.version`이 있다.
- 로그 실습(실습 2-2): Boot로 띄우면 trace·metric은 오는데 Loki 로그가 0건이다(`[log] FAIL no log lines in Loki`). `OtelLogbackConfig.java`에 install 한 줄을 넣고 다시 빌드하면 PASS다.

  ```java
  @Bean
  ApplicationListener<ApplicationStartedEvent> otelAppenderInstaller(OpenTelemetry openTelemetry) {
      return event -> OpenTelemetryAppender.install(openTelemetry);
  }
  ```
- inventory만 18줄인 이유는 강의안에 설명이 없어 확인하지 못했다.

## 남은 질문

- Boot 내장 로그에서 inventory만 trace_id가 붙은 줄이 18개인 이유
- Collector `transform` processor로 Micrometer식 이름·단위를 semconv로 바꾸는 실제 설정은 어떻게 생겼나
- ~~Agent에서 `GlobalOpenTelemetry.getTracer`는 동작하는데 Starter에서는 no-op이 된다. 직접 span을 만들 때 이 차이가 어떻게 드러나나~~ → [12장](manual-span.md)에서 정리했다. Starter는 `OpenTelemetry` 빈을 주입받아야 한다.

## 참고 자료

- [OpenTelemetry 세미나(VSFe/otel-seminar)](https://github.com/VSFe/otel-seminar) 2회차 강의안 `docs/02-zero-code-instrumentation.pdf` (p.16, 29~30, 35, 37), `sessions/02-zero-code`
- [OpenTelemetry — HTTP semantic conventions](https://opentelemetry.io/docs/specs/semconv/http/)
- [OpenTelemetry — Java Agent configuration](https://opentelemetry.io/docs/zero-code/java/agent/configuration/)
