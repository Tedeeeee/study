# processor 체인은 어떤 순서로 쌓을까?

[목차](README.md) · [이전: Collector가 잘 돌고 있는지 어떻게 볼까?](collector-self-monitoring.md) · [다음: 샘플링하면 지표는 어떻게 세나?](sampling-and-metrics.md)

## 다루는 범위

Gateway에 가공 단계를 쌓는 원칙(순서 = 비용)과 processor들이 같이 쓰는 OTTL, 문장이 실패할 때의 `error_mode`를 정리한다. 이어서 네 가지 가공인 filter(헬스체크 버리기), transform(개인정보 가리기와 그 한계), resource(출처 정보와 insert·upsert), tail_sampling(정책과 실측)을 본다. 마지막으로 신호별로 processor를 골라 조립한 모양과, 샘플링 뒤에서 지표를 세면 틀어지는 문제([18장](sampling-and-metrics.md)으로 이어짐)를 짚는다.

[9장](collector-pipeline.md)에서 개념으로 본 processor 순서와 2차 방어선을 실제 설정과 실측으로 다시 확인하는 장이다. 세미나 6회차 강의안 PDF(`06-pipeline-design.pdf`) p2~p13, p24와 `sessions/06-pipeline`의 start·solution `gateway.yaml`을 보고 정리했다. 실습은 직접 돌리지 않았다.

## 시작한 질문

5회차 Gateway는 `memory_limiter → batch`만 있어서 최근 trace 20개가 전부 `GET /health`였다. 헬스체크를 버리고, 개인정보를 가리고, 환경을 붙이고, 중요한 trace만 남기려면 어떤 순서로 쌓아야 할까? 순서는 왜 중요할까?

## 내가 이해한 내용

### 1. 순서 = 비용 순서

```
memory_limiter → filter → transform / resource → tail_sampling → batch
  (맨 앞)        싸고 많이 버림   고치기(샘플링 전)       비쌈(뒤로)        (맨 뒤)
```

| 단계 | 왜 그 자리인가 |
| --- | --- |
| `memory_limiter` | 맨 앞에서 거절 (5회차와 같음) |
| `filter` | 조건 하나로 버려서 싸다. 앞에서 버리면 뒤의 모든 단계가 일을 덜 한다 |
| `transform` / `resource` | 샘플링 **전에** 해야 판단한 데이터, 저장된 데이터, 지표로 센 데이터가 같은 모양이 된다 |
| `tail_sampling` | trace를 `decision_wait` 동안 메모리에 들고 있어 비싸다. 들어오는 양이 적을수록 싸다 |
| `batch` | 맨 뒤에서 묶기 (5회차와 같음) |

택배 분류장 비유: 광고 전단(헬스체크)은 입구에서 빼고, 개인정보 스티커를 가리고, 정밀 검사할 상자를 고르고, 트럭 단위로 묶는다.

transform을 샘플링 뒤에 두면 고칠 trace가 줄어 오히려 싸다. 그래도 앞에 두는 이유는 비용이 아니라 **모양 맞추기**다. 뒤에 두면 샘플링은 원문(`notify=alice%40...`)을 보고 판단하고 Tempo에는 가려진 값(`notify=***`)이 저장돼서, 왜 그 trace를 남겼는지 기준을 못 보게 된다. 원문 개인정보가 `decision_wait` 동안 샘플링 메모리에 머무는 것도 문제다.

### 2. OTTL: processor들이 같이 쓰는 작은 언어

OTTL(OpenTelemetry Transformation Language)은 "어떤 데이터를 골라서 어떻게 할지"를 한 줄로 적는다.

```
# 조건식 (filter: 참이면 버림)
attributes["url.path"] == "/health"
name == "GET /health"

# 함수 (transform: 값을 고침)
replace_pattern(attributes["url.query"], "notify=[^&]*", "notify=***")
```

context에 따라 접근할 수 있는 필드가 다르다. span context에는 `name`, `attributes`, `resource.attributes`, `status`, `kind` 등이 있고, `resource`, `datapoint`, `log` context가 따로 있다. 여기 context는 Java SDK의 Context(사원증)와 이름만 같다. 엑셀의 필터와 수식에 가깝다.

| 어디 | OTTL |
| --- | --- |
| `filter/traces` | span 조건 2개 |
| `filter/metrics` | datapoint 조건 `attributes["http.route"] == "/health"` |
| `transform/pii` | `replace_pattern` 문장 2개 |

### 3. `error_mode`: 문장이 실패하면

| error_mode | 동작 | 로그 |
| --- | --- | --- |
| `ignore` | 그 문장만 건너뛰고 데이터는 계속 흐른다 | 남긴다 |
| `propagate` | 오류를 파이프라인에 돌려준다. 그 데이터는 처리되지 않는다 | |
| `silent` | ignore처럼 건너뛴다 | 안 남긴다 |

세미나 권장은 `ignore` + Collector 로그 감시다. 규칙 하나 때문에 관측 데이터가 멈추면 더 큰 사고다. 그런데 ignore면 마스킹이 실패한 span이 **원문 그대로 저장**될 수 있으니, "반드시 적용돼야 하는" 규칙은 결과를 따로 검사한다. 세미나는 새 trace의 Gateway server span에 `url.query=notify=***`가 찍혔는지 확인했다. solution의 `filter/traces`, `transform/pii`는 모두 `ignore`다.

여기서 로그는 debug exporter 출력이 아니라 **Collector 자체 로그**다. 둘 다 같은 콘솔(`docker compose logs otel-collector`)에 나오지만, 자체 로그는 Collector가 자기 상태(시작, 에러, 경고)를 말하는 것이고 debug는 지나가는 데이터 내용이다. 운영에서는 Collector 로그를 그 Collector 자신의 파이프라인이 아닌 다른 길(노드 로그 수집기 등)로 모으는 게 안전하다(일반 지식).

### 4. filter: 헬스체크 버리기

```yaml
filter/traces:
  error_mode: ignore
  traces:
    span:
      - 'attributes["url.path"] == "/health"'
      - 'name == "GET /health"'     # 조건은 OR, 하나라도 참이면 버림
```

- health-poller가 3초마다 서비스 4개를 불러서 진짜 trace가 묻혔다. 세미나 실측: `GET /health` 114 → 0.
- `filter/metrics`는 datapoint 조건 `attributes["http.route"] == "/health"`로 응답 시간 메트릭에서 헬스체크 점만 뺀다.
- `memory_limiter` 바로 뒤에 둔다.

**span을 버리면 trace에 구멍이 날 수 있다.** 기준은 SERVER냐가 아니라 그 span이 다른 trace의 일부냐다.

```
주문 trace의 중간 span을 버리면           헬스체크 trace는
POST /orders                              GET /health   ← root 하나짜리
  ├─ (버려진 span) ❌                       → 통째로 버려도 구멍 없음 ✅
  │    └─ INSERT orders  ← 고아
```

자식이 없는 span(예: `INSERT orders`)을 버려도 고아는 안 생기지만, 부모 span 시간에 설명되지 않는 빈칸이 생기고 느린 원인을 찾을 핵심 정보가 사라진다. 버리기 좋은 건 양은 많고, 가치는 없고, 혼자 끝나는 것이다.

### 5. transform: 개인정보 가리기와 그 한계

```yaml
transform/pii:
  error_mode: ignore
  trace_statements:
    - context: span
      statements:
        - replace_pattern(attributes["url.query"], "notify=[^&]*", "notify=***")
        - replace_pattern(attributes["url.full"],  "notify=[^&]*", "notify=***")   # 방어용
```

```
url.query=notify=alice%40example.com    # start
url.query=notify=***                    # solution
```

`url.full` 문장은 지금 바뀌는 게 없지만, 다른 서비스가 쿼리를 그대로 넘기기 시작해도 새지 않게 둔 방어 규칙이다. Collector에서 하는 이유는 앱 코드를 안 고치고 조직 규칙을 한 곳에서 강제하기 위해서다.

**한계:** 이미 Collector에 도착한 뒤다.

```
앱 (원문 생성) ──원문──▶ Agent (메모리에 원문) ──원문──▶ Gateway transform ──***──▶ Tempo
 1차 방어선                                              2차 방어선
```

네트워크와 Agent 메모리에는 원문이 지나가고, 넣기 전에 저장된 trace도 그대로다. 그래서 진짜 민감한 정보는 계측 단계에서 막는다(attribute로 안 만들거나 캡처 옵션에서 뺀다). 보통 **둘 다** 한다. 앱(1차)은 원문이 아예 안 나가게, Collector(2차)는 새어 나온 걸 저장 직전에 한 번 더 막는다. 서비스가 많으면 하나쯤 빠뜨리기 쉬워서다(심층 방어, 일반 원칙).

### 6. resource: 출처 정보 심기와 insert·upsert

이름이 겹쳐서 헷갈리지만 층이 다르다.

| 이름 | 정체 |
| --- | --- |
| Resource | 데이터 안의 **칸**(출처 정보 묶음, 8장 OTLP 맨 위) |
| `deployment.environment`, `service.version` 등 | 그 칸에 들어가는 **키**(이름표) |
| `resource` processor (`resource/env` 등) | 그 칸에 키를 넣고 고치는 **도구**. receiver·processor·exporter 같은 종류가 아니라 processor 중 하나 |

```yaml
resource/env:
  attributes:
    - key: deployment.environment
      value: seminar
      action: upsert
```

| action | 이미 값이 있으면 | 없으면 | 한 마디로 |
| --- | --- | --- | --- |
| `insert` | 그대로 | 넣음 | 빈칸만 채우기 |
| `update` | 바꿈 | 안 넣음 | 있는 것만 고치기 |
| `upsert` | 바꿈 | 넣음 | 덮어쓰기 (update + insert) |

**차이는 같은 이름표를 앱도 쓰고 Gateway도 쓸 때, 즉 부딪힐 때만 생긴다.** 앱은 `OTEL_RESOURCE_ATTRIBUTES=service.version=1.2.0,deployment.environment=dev`처럼 앱 컨테이너 환경변수로 Resource 이름표를 직접 넣을 수 있다. 부딪히면 "누구 값이 사실에 더 가깝나(정답을 누가 아나)"로 고른다.

| 이름표 | 정답을 아는 쪽 | action | 이유 |
| --- | --- | --- | --- |
| `deployment.environment` | Gateway | `upsert` | 지나간 Gateway가 곧 환경. 앱이 실수로 `dev`를 보내도 바로잡는다 |
| `cloud.region` (예시) | Gateway | `upsert` | 서울 리전에만 뜬 Gateway면 지나는 건 다 서울 데이터 |
| `service.version` | 앱 | `insert` (`unknown` 기본값) | 앱 4개가 같이 지나는 Gateway는 버전을 모른다. 덮으면 진짜 버전이 지워진다 |
| `team` (예시) | 앱 | `insert` | Gateway는 모든 팀이 같이 쓴다 |
| `host.name` (15장) | 앱 | `override: false` | insert와 같은 원리 |
| `collector.agent.name` (15장) | Agent | `upsert` | Agent만 아는 정보 |

세미나에서는 실제로 부딪히는 일이 없다. `service.name`은 앱, `collector.agent.name`은 Agent, `deployment.environment`는 Gateway가 각자 한 곳에서만 쓴다. 그래서 지금은 insert든 upsert든 결과가 같고, action은 "나중에 누가 같은 이름표를 보내기 시작할 때"를 대비한 약속이다.

한 span의 Resource가 지나가는 길 (6회차 기준, `1f69`는 설명용 hostname):

```
① 앱:     service.name=order-service, host.name=1f69, os.type=linux
② Agent:  + collector.agent.name=otel-agent-order   (resourcedetection은 이미 있어서 안 건드림)
③ Gateway: + deployment.environment=seminar
```

Resource는 trace 하나에 하나가 아니라 **서비스마다** 붙는다. 한 trace 안에서 `service.name`, `host.name`, `collector.agent.name`은 서비스마다 다르고, `deployment.environment`는 같은 Gateway를 지났으니 모두 같다.

백엔드별 모양(세미나 실측): Tempo는 Resource 속성 `deployment.environment=seminar`, Prometheus는 라벨 `deployment_environment`, Loki는 index 라벨이라 `{deployment_environment="seminar"}`로 조회한다. 최신 semconv는 `deployment.environment.name`을 권장하지만 세미나 Loki 설정에 맞춰 `deployment.environment`를 썼다.

**아무 키나 넣을 수 있지만 몇 개만 넣는다.** 키 이름은 semconv 표준을 따르고, Gateway의 prometheus exporter가 `resource_to_telemetry_conversion`으로 Resource 키를 전부 메트릭 라벨로 펼치니 많이 넣으면 시계열이 늘어난다(2장 카디널리티). 세미나도 Agent의 `collector.agent.name`, Gateway의 `deployment.environment` 두 개만 넣었다. 원칙은 "모든 데이터에 공통으로 필요한, 값 종류가 적은 출처 정보만"이다.

**개발과 운영을 나누면** 보통 환경마다 Gateway를 따로 두고 `value: ${env:DEPLOY_ENV}`처럼 값만 바꿔 `upsert`한다. 개발 부하가 운영 Collector에 영향을 안 준다. Gateway를 같이 쓰면 Gateway가 환경을 모르니 앱이 정답이 되고 `insert`로 둔다. Grafana에서는 데이터 소스를 나누거나, 같은 백엔드에서 `deployment_environment` 라벨로 거르는 드롭다운 변수(`$env`)를 둔다. (세미나 밖, 일반 지식)

### 7. tail_sampling: 다 모아 보고 고르기

| | head sampling | tail sampling |
| --- | --- | --- |
| 언제 | trace 시작할 때 | span을 다 모은 뒤 |
| 어디서 | 앱(`OTEL_TRACES_SAMPLER`) | Gateway |
| 약점 | 에러가 날지, 느릴지 모른다 | 기다리는 동안 메모리 |

```yaml
tail_sampling:
  decision_wait: 5s
  num_traces: 20000
  expected_new_traces_per_sec: 100
  policies:
    - name: errors
      type: status_code
      status_code: { status_codes: [ERROR] }
    - name: slow
      type: latency
      latency: { threshold_ms: 500 }
    - name: baseline
      type: probabilistic
      probabilistic: { sampling_percentage: 20 }
```

- 정책은 OR다. 하나라도 남기라고 하면 남긴다.
- baseline은 "나머지 중 20%"가 아니라 **모든 trace에 각각 20%**다. 에러 trace도 baseline 주사위를 따로 굴린다.
- baseline이 있어야 "정상일 땐 어떤 모양이었나"를 비교할 수 있다. errors, slow만 있으면 문제 있는 trace만 쌓인다.
- 실제로는 trace_id를 숫자로 바꿔 그 값으로 정해서, 같은 trace_id면 어느 Gateway에서도 같은 결과가 나온다(일반 지식).
- 한 trace의 span이 여러 Agent로 흩어지니 Gateway에서만 가능하고, Gateway가 여러 대면 앞단 `loadbalancing` exporter로 같은 trace_id를 같은 Gateway로 보낸다.
- 비용: 평균 trace 크기 × `num_traces`가 메모리 예산이다.

세미나 실측(주문별 20건, 총 60건):

| 요청 | 보냄 | Tempo에 남음 | 남긴 정책 |
| --- | --- | --- | --- |
| 502 (ORDER-BOOM) | 20 | 20 | errors |
| 느림 800ms (ORDER-BULK) | 20 | 20 | slow |
| 빠른 200 (ORDER-1000) | 20 | 1 | baseline |
| `GET /health` | 계속 | 0 | filter |

baseline은 60건 중 11건(약 18%)을 뽑았고 그중 10건은 errors·slow가 이미 뽑은 것이라, baseline만 살린 빠른 200은 1건이었다. 기댓값은 4건이지만 표본이 작아 0~8 어디든 나올 수 있고, 다른 실행(30건)에서는 10건 중 3건이었다. 그래서 세미나는 "에러와 느림이 100% 남는다"를 확인 기준으로 삼는다.

### 8. 다 쌓은 모양과 신호별 조립

```
otlp → memory_limiter → filter/traces → transform/pii → resource/env → tail_sampling → batch → Tempo
```

processor는 위에 한 번 정의하고 파이프라인마다 필요한 것만 골라 넣는다(정의 ≠ 사용).

| 신호 | processors (solution) |
| --- | --- |
| traces | 위 순서 전부 |
| metrics | `memory_limiter, filter/metrics, resource/env, batch` |
| logs | `memory_limiter, resource/env, batch` |

`resource/env`는 셋 다 들어간다. 아무 신호에나 넣을 수는 없다. `tail_sampling`은 trace 전용이고, `filter`는 신호마다 조건 칸(`traces: span:`, `metrics: datapoint:`)이 달라서 따로 정의했다.

**남은 문제:** 이대로면 tail_sampling 뒤 Tempo에는 60건 중 41건만 간다. 이 trace로 세면 요청 수는 실제보다 작게, 에러율은 크게 나온다(33% → 49%). 그래서 solution은 trace 파이프라인을 둘로 나눈다([18장](sampling-and-metrics.md) connector).

## 헷갈렸던 점

| 처음 생각 | 고친 생각 |
| --- | --- |
| 중간에 SERVER는 웬만하면 안 버리고, health 같은 상태 체크성 값을 골라서 버리라는 거지? | 거의 맞다. 기준은 SERVER냐가 아니라 자식이 있냐, 다른 trace의 일부냐다. |
| 개인정보는 앱에서도 하고 Collector에서도 한다는 거야? | 보통 둘 다 한다. 앱은 원문이 아예 안 나가게, Collector는 새어 나온 걸 저장 전에 막는다. |
| resource가 뭐지? receive, process, export 아냐? | `resource`는 processor 중 하나의 이름이다. Resource(데이터 칸)를 고치는 도구다. |
| 확률 20%는 뭐야? | trace마다 따로 5번 중 1번꼴로 남긴다. 정상 trace를 비교용으로 조금 남기는 기준선이다. |
| 그럼 빠른 건 무조건 1이 아닐 수도 있겠네? | 맞다. 기댓값 4건, 실행마다 다르다. 그래서 확인 기준으로 안 쓴다. |
| 위 설정을 metrics, traces, logs 단위로 다르게 넣을 수 있어? | 맞다. 한 번 정의하고 파이프라인마다 골라 넣는다. 단 신호에 맞는 processor만 된다. |
| 로그라는 건 debug로 나오는 로그야? | Collector 자체 로그다. 같은 콘솔에 나오지만 Collector 자기 상태 이야기다. |
| 그럼 Collector 로그를 볼 수 있어야겠구나 | 맞다. 운영에서는 Collector 자신의 파이프라인이 아닌 다른 길로 모은다. |
| 앱에서 보내고 Agent, Gateway까지 처리하면 하나의 trace에 이름이 각각 어떻게 설정되나? | Resource는 서비스마다 붙는다. 앱이 기본, Agent가 `collector.agent.name`, Gateway가 `deployment.environment`를 더한다. |
| 개발과 운영 모니터링을 따로 하면 Collector도 2개 두나? | 보통 환경마다 Gateway를 따로 두고 값만 환경변수로 바꾼다. 같이 쓰면 앱이 환경의 정답이 된다. |
| Grafana에서 운영과 개발을 따로 볼 수 있나? | 데이터 소스를 나누거나 환경 라벨 드롭다운으로 거른다. |
| Gateway의 resource는 마지막으로 탄 Collector를 표현하는 게 좋은 거 아냐? | `resource` processor는 경유 도장 전용이 아니라 아무 키나 넣는 범용 도구다. 키마다 누가 정답인지로 action을 고른다. |
| `deployment.environment`랑 resource는 다른 거야? | 층이 다르다. Resource는 칸, `deployment.environment`는 그 칸의 키, `resource` processor는 키를 넣는 도구다. |
| 서울 리전인데 서울 데이터가 뭐야? | 리전은 클라우드 데이터센터 지역이다. 서울에만 뜬 Gateway를 지나는 건 전부 서울 데이터센터의 앱이 보낸 것이다. |
| resource로 넣을 수 있는 데이터가 너무 많은데? | 넣을 수는 있지만 표준 키 위주로 몇 개만 넣는다. 라벨로 펼쳐져 카디널리티가 커진다. 세미나는 두 개뿐이다. |
| 뭘 어디에 어떤 키를 덮어씌우냐는 질문이 이해가 안 간다 | 같은 이름표를 앱도 쓰고 Gateway도 쓰면 부딪힌다. 그때 누구 걸 남길지가 insert·upsert다. |
| 지금은 service 이름, agent 이름, deployment 이름 세 개인데 뭘 덮어쓴다는 거지? | 세미나에서는 각자 한 곳에서만 써서 실제로 부딪히지 않는다. action은 나중을 대비한 약속이다. |
| 덮어쓰는 문제는 뭘 어떻게 덮어쓰는 거고, 앱이 정답이라는 건 뭐지? | 앱도 `OTEL_RESOURCE_ATTRIBUTES`로 같은 키를 보낼 수 있다. 부딪혔을 때 사실에 더 가까운 쪽이 정답이다. |
| 앱을 말하는 거야, Agent Collector를 말하는 거야? | 앱 컨테이너(그 안의 Java Agent jar)다. Agent Collector는 이 예시에서 통과만 한다. |
| 앱이 보낸 데이터가 더 정확한 예시는? | `service.version`. 앱은 자기 버전을 알지만 여러 앱이 같이 지나는 Gateway는 모른다. |
| upsert면 덮어쓰기? 왜? 앱이 더 정확하다며 | upsert는 덮어쓰기가 맞다. 앱이 더 정확한 키(버전)에는 안 쓰고, Gateway가 더 정확한 키(환경)에만 쓴다. |

### 확인 문제

**Q1.** 팀원이 trace 파이프라인을 `[memory_limiter, tail_sampling, transform/pii, filter/traces, batch]`로 짰고 `transform/pii`는 `error_mode: propagate`다. ① 비용 측면 문제와 바꿀 순서 ② transform이 tail_sampling 뒤에 있으면 생기는 문제 ③ error_mode를 세미나 권장대로 바꾸면 무엇으로, 바꾼 뒤 할 일은

내 답:

> 1. 이렇게 해 놓으면 tail_sampling 으로 인해 뒤에 필터를 모두 진행하기 전에 샘플링을 하는거라서 모든 트레이스를 줄 세워서 진행을 해야하기 때문에 효율이 매우매우 안좋을 수 있습니다. 그래서 tail_sampling 은 batch 앞으로 이동시키는게 좋고 그와 비슷한 형태로 filter 를 통해 버릴 요청?이름? 은 앞단에서 버려주는 것이 좋습니다. 즉, memory -> filter -> transform -> tail -> batch 이런식으로 진행하는것이 좋습니다
> 2. 데이터를 암호화? 비밀화? 하기 위해 하는건 좋지만 샘플링을 미리 할 필요는 없습니다
> 3. 몰라..

채점: ① 통과 ② 틀림. 뒤에 두면 오히려 싸지만, 판단한 데이터(원문)와 저장된 데이터(가려짐)의 모양이 달라진다 ③ 모름. `ignore`로 바꾸고 결과 체크와 로그 감시를 둔다.

②③을 다시 풀었다.

> 1. 아하 샘플링을 하는 기준으로 전부 맞춰서 봤는데 이걸 뒤에서 가려버리면 샘플링을 한 기준을 못보게 될 수 있다
> 2. 언어로 실패할 수는 있지만 그로 인해 데이터 자체가 멈춰버리는 문제가 발생할 수 있다. 그래서 ignore 로 권장을 하는데 문제가 발생한 데이터만 진행하고 나중에 다시 한 번 더 체크하는 방식이 좋다

채점: 둘 다 통과. ignore면 마스킹이 실패한 span이 원문 그대로 저장되니, 저장된 trace의 `notify=***` 확인과 Collector 로그 감시로 보완한다.

**Q2.** ① DB 쿼리 span(`INSERT orders`)을 filter로 전부 버리면 헬스체크와 비교해 왜 위험한가 ② 앱이 실수로 `deployment.environment=dev`를 보낼 때 `insert`와 `upsert`는 어떻게 되고 세미나는 왜 upsert를 썼나 ③ errors·slow(500ms)·baseline(20%)에서 (가) 502 (나) 50ms 정상 (다) 800ms 정상은 남나

내 답:

> 1. 헬스체크는 단순한 자식 span 이 없기 때문에 문제가 크게 되지 않는다. 하지만 단순 db 쿼리를 빼버리게 되면 중간에 자식으로써 span 을 없애버리는 행위가 되어버려서 문제가 될 수 있습니다.
> 2. 이거 몰라
> 3. (가): 남아, (나): 20% 확률로 남아, (다): 남아

채점: ① 통과. `INSERT orders`는 보통 자식이 없어 고아는 안 생기지만 부모 시간에 빈칸이 생기고 느린 원인 정보가 사라진다 ② 모름 ③ 통과(errors, baseline, slow).

②를 `team` 키로 다시 냈다. Gateway가 `team=payments`를 insert로 붙일 때, team이 없는 앱 A와 `team=orders`인 앱 B는? 각 앱이 자기 팀을 제일 잘 안다면 insert와 upsert 중 무엇?

> 1. A에서는 본인의 값으로 넣을테고 B에서는 이미 값이 셋팅되어서 오기 때문에 따로 하지 않는다
> 2. 그래도 upsert 를 사용하는것이 좋다 collector 는 seminor 의 collector 를 최종적으로 탔기 때문에

채점: 첫째는 통과(A=payments, B=orders). 둘째는 반대다. 앱이 정답인 값은 덮으면 안 되니 insert다. "Gateway를 지났으니"는 환경에만 맞는 이유다.

여기서 "무엇을 어디에 덮어쓰는지"가 헷갈려 부딪힘 상황, `OTEL_RESOURCE_ATTRIBUTES`, 버전 예시로 다시 설명했다. 그 뒤 "덮을까, 말까"로만 다시 냈다. ① 서울 리전 전용 Gateway의 `cloud.region` ② 앱이 안 보냈을 때만 채우고 싶은 `service.version=unknown`

> 1. 덮는다?
> 2. 안덮는다

채점: 둘 다 통과. 리전은 Gateway가 정답이라 upsert, 버전은 앱이 정답이라 insert.

## 예제와 확인 결과

세미나 6회차 실습 환경의 주문 세 종류:

| 주문 | 결과 |
| --- | --- |
| `ORDER-1000` | 200, 빠름(수십 ms) |
| `ORDER-BULK` | 200, 느림(inventory 800ms 지연, `INVENTORY_SIMULATION_SLOW_MS=800`) |
| `ORDER-BOOM` | 502(inventory 장애) |

insert와 upsert가 부딪힐 때 (설명용):

```
앱 컨테이너: OTEL_RESOURCE_ATTRIBUTES=service.version=1.2.0,deployment.environment=dev

키                       앱 값    Gateway 규칙         결과
deployment.environment   dev      seminar (upsert)     seminar   ← Gateway가 정답
service.version          1.2.0    unknown (insert)     1.2.0     ← 앱이 정답
service.version          (없음)   unknown (insert)     unknown   ← 빈칸만 채움
```

solution `gateway.yaml`의 실제 trace 파이프라인은 connector로 둘로 나뉘어 있다([18장](sampling-and-metrics.md)).

```yaml
traces/ingest:
  receivers: [otlp]
  processors: [memory_limiter, filter/traces, transform/pii, resource/env]
  exporters: [forward, spanmetrics]
traces/sampled:
  receivers: [forward]
  processors: [tail_sampling, batch]
  exporters: [otlphttp/tempo]
```

새로 프로젝트에 모니터링을 구축한다면(Claude 의견): 앱은 Java Agent와 `OTEL_SERVICE_NAME`, `service.version`만, Collector는 k8s면 Agent(DaemonSet) + Gateway, 이름표 규칙(누가 어떤 키의 정답인지)을 먼저 문서로 정하고, Gateway는 `memory_limiter → filter → transform → resource → batch`로 시작한다. tail_sampling은 비용 문제가 생길 때 connector와 함께 넣고, 셀프 모니터링과 CI `validate`, 개발·운영 Collector 분리는 처음부터 둔다.

## 남은 질문

- `filter`로 버린 span 수는 자체 메트릭으로 어떻게 보나
- OTTL `error_mode: ignore`에서 실패한 문장이 Collector 로그에 실제로 어떤 문구로 찍히나
- 앱의 `OTEL_RESOURCE_ATTRIBUTES`와 Spring 설정으로 넣는 Resource가 같이 있으면 어느 쪽이 이기나

## 참고 자료

- [OpenTelemetry 세미나(VSFe/otel-seminar)](https://github.com/VSFe/otel-seminar) — 6회차 강의안 `06-pipeline-design.pdf` p2~p13·p24, `sessions/06-pipeline` start·solution `gateway.yaml`
- [OTTL](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/pkg/ottl)
- [filter processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/filterprocessor)
- [transform processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/transformprocessor)
- [resource processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/resourceprocessor)
- [tail_sampling processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor)
