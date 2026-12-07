# Collector는 왜 두고, Agent와 Gateway는 어떻게 나눌까?

[목차](README.md) · [이전: 다른 스레드로 넘어가면 trace는 어떻게 될까?](thread-context.md) · [다음: Collector가 잘 돌고 있는지 어떻게 볼까?](collector-self-monitoring.md)

## 다루는 범위

앱이 Collector 주소 하나만 알면 되는 이유와 Collector 없이 바로 보낼 때 생기는 문제 세 가지를 정리한다. 이어서 Collector 배포판, 앱 → Agent Collector → Gateway Collector → 백엔드(저장소)로 이어지는 데이터 길과 구간별 전송 방식, Agent와 Gateway의 역할 분담을 본다. 마지막으로 `resourcedetection`의 `override: false`가 실제로 무엇을 붙이고 무엇을 안 건드리는지, Agent와 Gateway의 메모리 한도가 왜 다른지를 정리한다.

[9장](collector-pipeline.md)에서 개념으로 본 Agent·Gateway(우체통·우체국)를 세미나 실제 설정과 실측으로 다시 확인하는 장이다. 세미나 5회차 강의안 PDF(`05-collector-architecture.pdf`)와 `sessions/05-collector`의 `agent.yaml`, `gateway.yaml`, `compose.yaml`을 보고 정리했다. 실습은 직접 돌리지 않았다.

## 시작한 질문

9장에서 Collector를 Agent와 Gateway로 나눠 둔다고 배웠다. 그런데 앱 하나 보려고 Collector를 두 대나 세우는 게 맞나? 실제 설정은 어떻게 생겼고, Agent는 데이터에 정확히 무엇을 붙일까?

## 내가 이해한 내용

### 1. 앱은 Collector 주소 하나만 안다

세미나 앱 설정(`sessions/05-collector/compose.yaml`)은 이 한 줄이다.

```
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-agent-order:4318
```

| 앱이 모르는 것 | 누가 맡나 |
| --- | --- |
| 백엔드가 Tempo인지 다른 건지 | Collector |
| 인증이 필요한지 | Collector |
| 백엔드가 잠깐 죽었을 때 버티는 법(버퍼링, 재시도) | Collector |

회사 우편실과 같다. 직원(앱)은 편지를 우편실에 던지기만 하고, 택배사 선택과 재발송은 우편실이 한다. 세미나는 Micrometer에 빗댔다. 앱마다 `PrometheusMeterRegistry`, `OtlpMeterRegistry`를 따로 설정하던 것을, 앱은 OTLP 하나로 내보내고 "어디로 보낼지"는 프로세스 밖 공용 부품이 정한다. 그래서 백엔드나 인증 방식을 바꿔도 앱은 재배포하지 않는다.

Collector는 받아서 넘기기만 하지 않는다. 중간에서 묶고(batch), 버리고(filter), 민감 정보를 지우고, 백엔드가 아프면 대신 버틴다.

백엔드는 OTel 문서와 세미나가 쓰는 용어로, 데이터를 저장하고 조회하는 곳이다. 뜻으로는 "저장소"가 가깝다. 데이터를 만드는 Java Agent jar 같은 계측(instrumentation)과는 다른 쪽이다.

| 백엔드(저장소) | 신호 |
| --- | --- |
| Tempo | 트레이스(span의 묶음) |
| Loki | 로그 |
| Prometheus | 메트릭(숫자의 시계열) |

Grafana는 데이터를 저장하지 않고, 세 백엔드를 데이터 소스로 연결해 한 화면에서 보여 준다.

### 2. Collector 없이 바로 보내면 생기는 문제

| 문제 | 앱에서 바로 보내면 | Collector를 두면 |
| --- | --- | --- |
| 설정 중복 | 앱마다 exporter, 인증, 재시도를 복붙한다. 백엔드 주소 하나 바꾸려면 전 서비스 재배포 | Collector 파일 하나만 고친다 |
| 장애 전이 | 백엔드(Tempo 등)가 느려지면 못 보낸 데이터가 앱 큐에 쌓인다. 그 메모리와 스레드는 앱 것이라 서비스 전체가 영향을 받는다 | 버퍼링, 재시도가 앱 밖에서 일어난다 |
| 벤더 종속 | 벤더(Datadog, New Relic 같은 APM 회사) SDK를 넣으면 코드가 묶이고, 바꾸는 비용이 앱 수에 비례한다 | 앱은 OTLP만 쓰고 exporter 한 줄만 바꾼다 |

셋 다 앱 안에 두면 비용이 앱 개수만큼 늘고, Collector로 빼면 한 곳에서 끝난다.

Collector가 있어도 앱 안에 작은 큐(SDK의 BatchSpanProcessor, 기본 2048개)는 있다. Collector까지 죽으면 이 큐가 차고, 넘친 데이터는 **앱이 기다리지 않고 버린다.** 주문 처리가 멈추는 것보다 관측 데이터 일부를 잃는 게 낫다는 설계다. 그래서 앱 쪽에서 따로 대비할 건 거의 없고, 앱 옆 Agent를 잘 살려 두는 게 대비다. (기본 2048개는 세미나 6회차 자료, "넘치면 버린다"는 OTel SDK 일반 동작. 자세한 건 [19장](backend-failure-queue.md))

### 3. Collector 배포판

| 배포판 | 실행 파일 | 특징 |
| --- | --- | --- |
| core | `otelcol` | 핵심 부품만, 약 20MB |
| contrib | `otelcol-contrib` | 커뮤니티 부품 대부분 포함, 300MB 이상. 세미나가 쓰는 것(0.161.0) |
| k8s | | 쿠버네티스용 |
| 벤더 | | ADOT(AWS), DDOT(Datadog) 등 |

세미나 이미지는 `otel/opentelemetry-collector-contrib:0.161.0`이다. 실제로 쓰는 부품은 10개 남짓이라, 가볍게 하려면 OCB(OpenTelemetry Collector Builder)로 필요한 부품만 넣어 빌드한다(세미나 7회차). 공부할 땐 contrib, 운영에서 가볍게 하려면 OCB, 특정 벤더를 쓰면 벤더 배포판을 고른다. 부품이 적으면 취약점이 나올 구석도 줄어든다(이건 일반 지식).

### 4. 데이터가 지나가는 길

```
[order-service 컨테이너]        [otel-agent-order 컨테이너]   [otel-collector 컨테이너]
 앱 + Java Agent(jar)  ──①──▶  Agent Collector     ──②──▶   Gateway Collector  ──③──▶ Tempo
 데이터를 "만듦"                 앱 옆, 실습은 4개              중앙, 1개                ├─▶ Loki
                                                                                     └─▶ Prometheus
```

| 구간 | 운반 방식 | 이유 |
| --- | --- | --- |
| ① 앱 → Agent Collector | HTTP, 4318 | `OTEL_EXPORTER_OTLP_PROTOCOL=http/protobuf`. Java Agent 2.x 기본값이기도 하다(일반 지식). 간편하고 디버깅이 쉽다 |
| ② Agent → Gateway | gRPC, 4317 | Collector끼리 대량으로 계속 주고받으니 HTTP/2 스트림과 바이너리를 쓰는 gRPC가 자연스럽다. Collector의 `otlp` exporter는 이름 자체가 gRPC용이고, HTTP용은 `otlphttp`다 |
| ③ Gateway → 백엔드 | otlphttp / prometheus | 받는 쪽에 맞춘다. Loki의 OTLP 입구는 HTTP만 있다 |

헷갈리기 쉬운 이름 정리:

| 이름 | 정체 | 어디서 도나 | 하는 일 |
| --- | --- | --- | --- |
| Java Agent | `opentelemetry-javaagent.jar` | 앱 JVM 안 | span, 메트릭, 로그를 **만든다** |
| Agent Collector | `otelcol-contrib` | 앱 옆 별도 컨테이너 | 받아서 **넘긴다** |
| Gateway Collector | `otelcol-contrib` | 중앙 | 모아서 백엔드로 보낸다 |

Agent와 Gateway는 같은 Collector 프로그램이고 이미지도 같다. 설정 파일(`agent.yaml`, `gateway.yaml`)만 다르다.

**protobuf.** 구간이 HTTP든 gRPC든 내용물은 같은 OTLP protobuf 바이트다. JSON처럼 `"name"` 같은 key 이름을 글자로 매번 보내지 않고, 짧은 번호표를 붙여 보낸다. 번호가 무슨 key인지는 양쪽이 가진 설계도(`.proto`, OTLP 스펙)에 적혀 있어서 받는 쪽이 원래대로 되돌린다. 그래서 작고 빠르다. 대신 사람이 바로 못 읽어서 디버깅할 때는 debug exporter로 풀어 본다(16장). OTLP는 `http/json`으로도 보낼 수 있다.

**앱 하나에 Collector가 두 대?** 앱이 1~2개면 바로 보내거나 Collector 하나로 충분하다. 실습은 구조를 보여 주려고 앱마다 Agent를 띄웠을 뿐이다. 운영에서는 Gateway를 모든 앱이 같이 쓰고, Agent도 보통 노드(서버)당 1개(k8s DaemonSet)라 한 서버의 앱 여럿이 같이 쓴다. 세미나 자료에도 "앱 수만큼 agent를 띄우는 게 권장 배포라는 뜻은 아니다"라고 적혀 있다.

| 환경 | Agent 위치 |
| --- | --- |
| k8s DaemonSet (가장 흔함) | 노드마다 1개, 앱은 노드 IP로 보낸다 |
| k8s sidecar | 앱 Pod 안에 같이 |
| 세미나 compose | 앱마다 컨테이너 1개. 진짜 사이드카가 아니라 컨테이너 이름(`otel-agent-order:4318`)으로 찾아간다 |

### 5. Agent와 Gateway의 역할 분담

Agent는 **그 서버에서만 알 수 있는 것**, Gateway는 **전체를 봐야 알 수 있는 것**을 맡는다.

| | Agent Collector (앱 옆) | Gateway Collector (중앙) |
| --- | --- | --- |
| 가까운 수신점 | 앱의 export가 같은 서버 안에서 끝난다. 원격 네트워크 문제가 앱 큐에 바로 닿지 않는다 | |
| 서버 정보 | 서버 CPU, 메모리(`hostmetrics`), 서버 이름(`resourcedetection`) | |
| 1차 버퍼 | Gateway로 보내는 exporter에 큐 200, 재시도 최대 30초 | |
| 백엔드 연결 | | 인증, 백엔드 주소가 여기에만 있다 |
| 샘플링 | | tail sampling은 trace의 span이 한 곳에 다 모여야 결정할 수 있다 |
| 비용 통제 | | 버릴 건 버리고(filter), 가릴 건 가린다(transform) |
| 확장 | | 여러 개를 로드밸런서 뒤에 둔다(실습은 1개) |

- Agent만 있으면 샘플링, 마스킹, 인증 정책이 Agent 수만큼 흩어진다.
- Gateway만 있으면 앱이 원격 네트워크에 직접 묶이고, 서버별 정보를 붙일 자리가 없다.

Agent가 서버 상황을 알 수 있는 건 **앱과 같은 서버에 있어서**다. 정확히는 "앱의 상황"이 아니라 "서버의 상황"을 본다. 서버 CPU 73%에는 그 서버의 모든 프로그램이 섞여 있다.

| 받는 방식 | 누가 움직이나 | 무엇 |
| --- | --- | --- |
| `otlp` receiver | 앱이 보내 준다 (push) | span, 로그, 앱 자기 프로세스 지표(JVM 힙, GC) |
| `hostmetrics` receiver | Agent가 10초마다 OS에 직접 묻는다 (pull) | 서버 전체 CPU, 메모리 |

앱이 보내는 건 서버 **이름표**(`host.name`)이고, 서버 **상태**(CPU, 메모리 사용량)는 안 보낸다. 상태는 Agent가 잰다. 컨테이너 안의 Agent가 진짜 서버를 보려면 서버 디스크를 `/hostfs`로 연결해야 한다(16장 함정).

### 6. Agent는 실제로 뭘 붙였나 (`override: false`)

```yaml
processors:
  resourcedetection:            # 서버 정보를 자동으로 찾아 붙이는 processor
    detectors: [env, system]    # env: Collector의 OTEL_RESOURCE_ATTRIBUTES, system: OS에 물어봄
    system:
      hostname_sources: [os]
    override: false             # 앱이 이미 보낸 키는 안 건드린다. 빈칸만 채운다
  resource:                     # 내가 정한 값을 붙이는 processor
    attributes:
      - key: collector.agent.name
        value: ${env:AGENT_NAME}   # Collector 프로세스의 환경변수. compose에서 컨테이너마다 다르게 준다
        action: upsert             # 없으면 넣고 있으면 덮어쓴다
```

파이프라인 순서는 `[memory_limiter, resourcedetection, resource, batch]`라 서버 정보를 먼저 채우고 Agent 이름표를 찍는다. `agent.yaml` 하나를 Agent 4개가 같이 쓰고 `AGENT_NAME`만 다르다.

세미나가 order-service trace의 Resource 키를 실제로 열어 본 결과:

| 키 | 누가 붙였나 |
| --- | --- |
| `service.name`, `service.version`, `service.instance.id` | Java Agent (앱) |
| `host.name`, `host.arch`, `os.type`, `container.id` | Java Agent (앱). 서버 정보인데 앱이 이미 채웠다 |
| `process.*`, `telemetry.sdk.*` | Java Agent (앱) |
| `collector.agent.name` | Agent Collector. **유일하게 새로 더한 키** |

`host.name`은 앱 이름이 아니라 **그 프로그램이 도는 기계의 이름**이다. 도커에서는 컨테이너 하나가 기계처럼 자기 hostname(기본값은 컨테이너 ID)을 가진다. 그래서 같은 PC 위에서도 앱 컨테이너와 Agent 컨테이너의 `host.name`이 다르다. 같은 앱의 여러 인스턴스는 `service.instance.id`로 구분한다.

`collector.agent.name`은 앱 구분용이 아니라 **데이터가 어느 Agent를 거쳐 왔나**를 보는 도장이다. 세미나는 Prometheus에서 `count by (collector_agent_name)`으로 Agent 4개가 다 보내고 있는지 확인했다. 고장 난 Agent를 찾는 데 쓸 수 있다는 건 Claude의 해석이다.

`resourcedetection`이 붙인 값이 제대로 쓰이는 곳은 **Agent가 직접 잰 hostmetrics**다. 거기엔 이름표를 붙여 줄 앱이 없어서, 이름표가 없으면 서버가 여러 대일 때 CPU 숫자끼리 구분이 안 된다. 그래서 `resourcedetection`을 빼면 안 되고, `override: false`로 "앱 데이터는 앱 값 존중, hostmetrics는 Agent가 채움"을 한 번에 해결한다. hostmetrics 파이프라인에만 `resourcedetection`을 거는 방법도 있지만 세미나에는 없는 Claude의 제안이다.

### 7. Agent는 128MiB, Gateway는 384MiB

```yaml
# agent.yaml                   # gateway.yaml
memory_limiter:                memory_limiter:
  check_interval: 1s             check_interval: 1s
  limit_mib: 128                 limit_mib: 384
  spike_limit_mib: 32            spike_limit_mib: 96
```

Collector는 받은 데이터를 잠깐 들고 있어서(묶어 보내기, 재시도 대기), 백엔드가 느려지면 들고 있는 양이 불어난다. 한도가 없으면 끝없이 먹다가 이웃까지 죽인다. `memory_limiter`는 한도를 넘으면 새 데이터를 거절해서, 데이터 일부를 잃는 대신 프로세스와 이웃을 살린다. 그래서 파이프라인 맨 앞에 둔다.

| | Agent | Gateway |
| --- | --- | --- |
| 개수 | 서버마다 | 중앙 1개 |
| 같이 사는 이웃 | 앱 (같은 서버 메모리를 나눠 쓴다) | 없음 |
| 한도 | 128MiB. 앱 몫을 뺏으면 안 된다 | 384MiB. 모든 Agent의 데이터가 모인다 |

128, 384라는 숫자는 실습 환경에 맞춘 값이다. 데이터 크기를 미리 알 수는 없으니, 일단 잡고 Collector 자체 메트릭(메모리 사용량, 거절 개수)을 보며 맞춘다(16장). `memory_limiter`는 데이터 크기를 계산하는 게 아니라 Collector가 지금 실제로 쓰는 메모리를 1초마다 확인하고, `spike_limit_mib`는 1초 사이에 튈 수 있는 양을 여유로 빼 둔다.

## 헷갈렸던 점

| 처음 생각 | 고친 생각 |
| --- | --- |
| 서버는 측정한 데이터를 Collector에 보내고, Collector는 받아서 전달하기만 하지? | 큰 흐름은 맞다. Collector는 중간에서 묶고, 버리고, 민감 정보를 지우고, 백엔드가 아프면 대신 버틴다. |
| Tempo는 트레이스, Loki는 로그, Prometheus는 span? | Prometheus는 메트릭이다. span은 트레이스를 이루는 조각이라 Tempo에 들어간다. |
| 그걸 다 합쳐서 Grafana에서 보는 거지? | 맞다. Grafana는 저장하지 않고 세 백엔드를 연결해 보여 준다. |
| 앱 쪽에서도 데이터를 못 보냈을 때를 대비해야 하나? | 거의 없다. 앱 안의 작은 큐가 차면 앱은 기다리지 않고 버린다. 대비는 Agent를 살려 두는 것이다. |
| 백엔드가 느려지면 앱의 export 큐가 찬다는 건, 서버가 느려지면 데이터가 늦게 간다는 거지? | 여기서 백엔드는 우리 서버가 아니라 Tempo 같은 저장소다. 핵심은 "늦게 간다"보다 못 보낸 데이터가 앱 안에 쌓여 앱 자원을 잡아먹는다는 것이다. |
| 벤더는 APM을 말하나? | 맞다. Datadog, New Relic, Dynatrace, AWS X-Ray 같은 곳이다. |
| 여기서 말하는 Agent는 jar인가? | 아니다. jar는 앱 안에서 데이터를 만드는 Java Agent, 여기 Agent는 앱 옆 컨테이너에서 받아서 넘기는 Agent Collector다. |
| 앱 → Agent는 HTTP, Agent → Gateway는 gRPC인 건 앱 쪽 데이터가 바뀔 수 있어서? | 데이터는 안 바뀐다. 둘 다 같은 protobuf를 나르고 포장만 다르다. 앱 쪽은 Java Agent 기본값이고, Collector끼리는 대량 통신이라 gRPC가 효율적이다. |
| protobuf는 key:value에서 value만 보내는 거야? | key 이름 대신 짧은 번호표를 붙여 보낸다. 번호가 없으면 받는 쪽이 무슨 값인지 모른다. |
| Gateway에서 넘어가는 곳을 백엔드라고 하니 어색하다. 계측 도구라고 해야 하지 않나? | 계측은 데이터를 만드는 쪽(jar, SDK)이라 더 헷갈린다. OTel 용어는 백엔드이고, 뜻으로는 저장소가 가깝다. |
| 앱 하나 보려고 Collector를 두 대 세우느니 바로 보내면 되지 않나? | 앱이 1~2개면 그래도 된다. 실습은 구조를 보여 주려고 앱마다 Agent를 띄웠고, 운영에선 Gateway는 공용, Agent는 보통 노드당 1개다. |
| 앱 하나의 정보는 앱에 붙은 Collector만 알 수 있지? | Agent가 아는 건 앱보다는 그 앱이 도는 서버의 정보다. 앱 자기 정보(`service.name`)는 앱이 붙인다. |
| `collector.agent.name`은 같은 앱이 여러 개일 수 있어서 붙이나? | 같은 앱 인스턴스는 `service.instance.id`로 이미 구분된다. 이건 어느 Agent를 거쳐 왔는지 보는 도장이다. |
| 이렇게 설정하면 앱이 서버 정보를 안 보내도 Collector가 알아서 계측하나? | 채우는 건 계측이 아니라 이름표이고, Collector 자기 기준이라 이 compose(다른 컨테이너)에서는 틀린 값이 된다. 그래서 빈칸만 채우는 `override: false`를 쓴다. |
| `host.name`이 앱 전용 이름이야? | 아니다. 프로그램이 도는 기계의 이름이고, 도커에서는 컨테이너마다 다르다. |
| `override`는 항상 false로 두고, Collector에서 `host.name`을 아예 안 쓰게 하면 되지 않나? | false가 기본인 건 맞다. 하지만 `resourcedetection`을 빼면 Agent가 잰 hostmetrics에 이름표를 붙일 곳이 없다. |
| 앱이 서버 상태를 보내 준다며? Agent가 앱 서버를 분석하는 게 아니라며? | 앱이 보내는 건 서버 이름표(`host.name`), 서버 상태(CPU, 메모리)는 Agent가 직접 잰다. 둘은 다른 것이다. |
| Agent가 앱의 상황을 보는 거야? | 앱이 아니라 서버의 상황이다. Agent가 OS에 직접 묻는다(pull). |
| Agent가 잰 거니까 이름을 붙여야 하고, 안 그러면 앱이 보낸 것처럼 되나? | 이름표가 빈칸인 주인 없는 숫자가 된다. 앱과 섞이는 게 아니라 서버끼리 구분이 안 되는 게 문제다. |
| 메모리 한도를 왜 그렇게 잡는지 도저히 모르겠다 | 한도는 Collector가 메모리를 끝없이 먹다 이웃까지 죽이는 걸 막는 선이다. Agent는 앱과 같은 서버라 작게, Gateway는 혼자고 다 모이니 크게. |
| Agent Collector는 앱과 같은 서버에 두는 거구나? 그래서 앱 서버 상황을 알 수 있는 거고 | 맞다. 같은 서버라 가깝고 OS에 직접 물을 수 있다. 대신 메모리, CPU를 앱과 나눠 쓴다. |
| 데이터 크기가 어떻게 될 줄 알고 한도를 정하나? | 미리는 모른다. 일단 잡고 자체 메트릭을 보며 맞춘다. `memory_limiter`는 데이터 크기가 아니라 실제 메모리 사용량을 본다. |

### 확인 문제

**Q1.** 주문 서비스 4개가 있는 회사에서 "Collector 없이 앱에서 Tempo로 바로 보내자"는 의견이 나왔다. ① 생기는 문제 두 가지 이상 ② 앱에서 Tempo까지 지나가는 순서, Java Agent(jar)와 Agent Collector가 각각 하는 일 ③ tail sampling은 Agent와 Gateway 중 어디서 해야 하고 왜

내 답:

> 1. 이렇게 되면 각 앱의 서버 상황을 볼 수 없고 tempo 에서 뭐 관측 도구를 변경하거나 하면 4개의 서버 설정을 모두 변경해서 다시 올려야 한다
> 2. 앱 -> agent collector -> gateway collector -> 관측 도구? 백엔드 도구? agent 는 각 앱과 앱 서버의 데이터를 확인해서 gateway 로 라벨과 함께 전달한다
> 3. gateway 에서 진행해야 한다 이유는 각 앱에서 전달하는 모든 데이터가 모이는 곳이 gateway 이기 때문에 전체 데이터에서 자르기 좋다

채점: ① 통과(설정 중복·벤더 종속, 서버 상황을 볼 Agent가 없음. 장애 전이도 있다) ② 순서와 Agent Collector 설명은 맞음, Java Agent(jar)가 데이터를 **만드는** 쪽이라는 구분이 빠짐 ③ 통과. 더 정확히는 한 trace의 span이 서로 다른 Agent로 흩어져 와서 Agent 하나는 일부만 본다. → 통과

**Q2.** `agent.yaml`의 `memory_limiter`(128MiB), `resourcedetection`(`override: false`), `resource`(`collector.agent.name`, `upsert`)를 보고 ① `override: true`로 바꾸면 이 compose에서 앱 span의 `host.name`은 어떻게 되고 왜 문제인가 ② `resourcedetection`의 `host.name`이 제대로 쓰이는 데이터와 이유 ③ Agent 128MiB, Gateway 384MiB인 이유

내 답:

> 1. 그렇게 변경하면 agetn gateway 의 내용이 앱의 이름을 덮어씌워서 span 이 보낸 곳이 앱이 아니라 agent gateway 가 되어버려서 그라파나에서 보면 정확한 해당 작업을 한 앱이 뭔지 알 수 없다
> 2. CPU나 메모리처럼 앱 자체가 돌아가고 있는 서버의 정보를 입력할 수 있다. agetn collector 는 앱과 같은 서버에서 돌기 때문에 계측이 가능하고 앱은 서버의 상태까지 같이 보내지 않아도 되어서 좋다
> 3. Agent는 위에서 말했다시피 앱과 같은 서버에서 돌아가기 때문에 앱의 동작에 방해가 되어선 안된다 그래서 작게 잡는다. gateway 는 하나의 데이터 중앙 처리형식이라서 많은 데이터를 처리할 수 있어야 한다 물론 돌아가는 서버도 다르다

채점: ① 덮어쓰는 방향은 맞지만 대상이 틀림. 바뀌는 건 앱 이름(`service.name`)이 아니라 서버 이름(`host.name`)이고, 덮어쓰는 값은 Gateway가 아니라 Agent Collector 컨테이너의 hostname이다 ② 통과(hostmetrics) ③ 통과

①을 다시 풀었다.

> 아 말을 잘못했구나 이름은 같은데 서버 이름이라고 해야하는구나
> - agent collector 이름으로 변경된다
> - 해당 데이터를 앱이 아닌 agent collector 가 계측한것처럼 된다

채점: `service.name`은 그대로라 "Agent가 계측한 것처럼"보다는 "order-service가 Agent 컨테이너에서 돈 것처럼" 보인다가 정확하다. 누가 했는지는 맞고 **어디서 했는지**가 틀려진다. 핵심은 잡았으니 통과.

## 예제와 확인 결과

아래 그림의 `1f69`, `9ab3`은 설명용으로 줄인 hostname이다. 세미나 실측에서 앱 컨테이너의 `host.name`은 `1f69a4f5bc62`(컨테이너 ID)였고, Agent 쪽 값은 지어냈다.

**span과 hostmetrics가 Agent를 통과할 때 이름표**

```text
A. 앱 span, override: false (세미나 설정)
service.name = order-service  →  service.name = order-service
host.name    = 1f69           →  host.name    = 1f69                    ← 이미 있으니 그대로 ✅
                                  collector.agent.name = otel-agent-order  ← 도장 추가

B. Agent가 잰 hostmetrics, 같은 설정
CPU 73% (이름표 없음)          →  host.name = 9ab3, os.type = linux     ← 빈칸이라 Agent가 채움 ✅
                                  collector.agent.name = otel-agent-order

C. 앱 span, override: true
host.name    = 1f69           →  host.name    = 9ab3                    ← 맞는 값을 덮어씀 ❌

D. 앱이 host.name을 안 보냄, override: false
(host.name 없음)              →  host.name    = 9ab3                    ← 채웠지만 앱 컨테이너가 아님 ⚠️
```

| 경우 | 데이터 | 들어올 때 | 나갈 때 | 맞나 |
| --- | --- | --- | --- | --- |
| A | 앱 span | `1f69` | `1f69` | ✅ |
| B | hostmetrics | 없음 | `9ab3` | ✅ Agent가 잰 것 |
| C | 앱 span, override true | `1f69` | `9ab3` | ❌ |
| D | 앱 span, 앱이 안 보냄 | 없음 | `9ab3` | ⚠️ 이 환경에선 틀림 |

`override: false`는 "빈칸만 채운다"이고, `collector.agent.name`은 `upsert`라 어느 경우든 붙는다. 세미나는 A라서 새로 생긴 키가 `collector.agent.name` 하나뿐이었다.

**메모리 한도가 없을 때와 있을 때** (설명용)

```text
한도 없음: Gateway 느려짐 → Agent에 계속 쌓임 → 같은 서버 앱의 메모리까지 잠식 → 앱이 죽음 💥
한도 128MiB: Gateway 느려짐 → Agent에 쌓임 → 128MiB 도달 → 새 데이터 거절 → 일부 손실, 앱은 무사 ✅
```

**두 설정 파일 비교** (세미나 5회차 p21)

| | agent.yaml | gateway.yaml |
| --- | --- | --- |
| receivers | `otlp`(4317/4318), `hostmetrics`(cpu, memory, 10s) | `otlp`(4317/4318) |
| processors | `memory_limiter`(128MiB) → `resourcedetection` → `resource` → `batch`(1s, 512) | `memory_limiter`(384MiB) → `batch`(2s, 1024) |
| exporters | `otlp` → `otel-collector:4317`, `tls.insecure: true`, queue 200, retry 30s | `otlphttp/tempo`, `otlphttp/loki`, `prometheus`(9464) |
| extensions | `health_check` | `health_check`, `zpages`, `pprof` |

실습 5회차 체크포인트는 컨테이너 15개(앱 4, Agent 4, Gateway 1, kafka, health-poller, 백엔드 4)가 뜨는지 보고, 두 설정 파일을 나란히 읽으며 receiver → processor → exporter 순서를 따라가는 것이다. 직접 돌리지는 않았다.

## 남은 질문

- Gateway를 여러 대로 늘리면 tail sampling을 위해 같은 trace를 한 Gateway로 모으는 방법(9장의 loadbalancing exporter)을 실제로 어떻게 설정하나
- k8s DaemonSet으로 Agent를 띄울 때 `host.name`은 노드 이름이 되나, Pod 이름이 되나
- ~~Collector 자체 메트릭으로 `memory_limiter` 거절을 어떻게 보나~~ → [16장](collector-self-monitoring.md)에서 자체 메트릭(accepted vs sent, 메모리)을 정리했다. 실패 종류별 메트릭은 [19장](backend-failure-queue.md)에서 정리했다.

## 참고 자료

- [OpenTelemetry 세미나(VSFe/otel-seminar)](https://github.com/VSFe/otel-seminar) — 5회차 강의안 `05-collector-architecture.pdf`, `sessions/05-collector`
- [OpenTelemetry — Collector 배포 패턴 (Agent, Gateway)](https://opentelemetry.io/docs/collector/deployment/)
- [OpenTelemetry — Collector 배포판](https://opentelemetry.io/docs/collector/distributions/)
- [resourcedetection processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/resourcedetectionprocessor)
- [memory_limiter processor](https://github.com/open-telemetry/opentelemetry-collector/tree/main/processor/memorylimiterprocessor)
