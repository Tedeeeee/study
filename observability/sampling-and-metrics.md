# 샘플링하면 지표는 어떻게 세나?

[목차](README.md) · [이전: processor 체인은 어떤 순서로 쌓을까?](processor-chain.md) · [다음: 백엔드가 죽으면 데이터는 어디서 사라질까?](backend-failure-queue.md)

## 다루는 범위

[17장](processor-chain.md)에서 tail_sampling으로 trace를 골라 저장했다. 이 장은 그 뒤에서 지표(RED)를 세면 숫자가 틀어지는 문제에서 출발한다. 해법은 파이프라인을 둘로 나누고 connector(`forward`, `spanmetrics`)로 잇는 것이다. 이어서 spanmetrics 설정, cardinality(기준 3개로 96줄), exemplar가 "trace not found"를 내는 이유, `decision_wait`보다 늦게 오는 span, 0.161의 이름 변경 경고, 실습 6-4의 구성과 목표를 정리한다.

세미나 6회차 강의안 PDF(`06-pipeline-design.pdf`) p14~p16, p23~p25와 함정 목록, `sessions/06-pipeline`의 solution `gateway.yaml`을 보고 정리했다. 실습은 직접 돌리지 않았다.

## 시작한 질문

- 샘플링으로 trace를 버렸는데, 에러율 같은 지표는 무엇으로 세야 맞나?
- 지표용으로 데이터를 복사하면 저장 공간이 또 엄청 필요한 거 아닌가?
- 앱과 agent도 데이터를 요리할 수 있는데, 왜 gateway에 다 모으나?

## 내가 이해한 내용

### 1. 샘플링한 뒤에 세면 지표가 틀어진다

tail_sampling은 에러와 느린 요청은 전부 남기고, 빠르고 멀쩡한 요청은 20%만 남긴다. 남은 trace로 에러율을 세면 **분모(정상 요청)만 줄어서** 에러율이 부풀어 오른다.

```
보낸 요청 60건: 에러 20, 느림 20, 빠른 200 20      → 실제 에러율 33%
Tempo에 남은 41건: 에러 20, 느림 20, 빠른 200 1    → 41건으로 세면 49%
```

> 확인 수준: 60건과 41건은 세미나 실측이다. 33%와 49%는 그 숫자로 직접 계산한 값이다.

샘플링의 목적(볼 가치가 있는 trace만 남기기)과 지표의 목적(전부 세기)이 서로 다르기 때문이다.

### 2. 버리기 전에 복사해서 두 갈래로 보낸다

공통 가공까지만 하는 파이프라인을 하나 두고, **샘플링하기 전에** 같은 데이터를 두 갈래로 복사한다.

```
① traces/ingest (접수·정리)
   otlp → memory_limiter → filter → transform → resource
                                                   │ exporters: [forward, spanmetrics]
                        ┌──────────────────────────┴─────────────────────────┐
                        ▼ (복사)                                               ▼ (복사)
② traces/sampled (보관)                              ③ metrics/spanmetrics (집계)
   tail_sampling → batch → Tempo                       batch → Prometheus
   (41건만 저장)                                         (60건 전부 셈)
```

- **복사는 exporter 목록이 한다.** `exporters`에 두 개를 나란히 적으면 양쪽에 똑같이 들어간다. [16장](collector-self-monitoring.md)의 debug exporter 팬아웃과 같은 원리다.
- **가공은 갈라지기 전에 한다.** 헬스체크 버리기, 개인정보 가리기, 환경 표시를 공통 구간에서 해서 저장본과 지표가 같은 기준으로 처리된다. 17장의 "판단한 데이터 = 저장된 데이터 = 지표로 센 데이터"다.
- **지표 갈래는 원본을 저장하지 않는다.** 복사하는 순간 trace 전부가 Collector 메모리에 잠깐 복사되지만, spanmetrics가 센 뒤 원본은 버리고 **집계된 숫자만** Prometheus에 보낸다. 요청이 60건이든 6만 건이든 줄 수는 같고 숫자만 커진다. "시험지 60장을 다 채점해서 평균 점수 쪽지만 남기고 시험지는 버린다"와 같다.

### 3. connector: 파이프라인과 파이프라인을 잇는 부품

`forward`와 `spanmetrics`는 exporter가 아니라 **connector**라는 네 번째 부품이다. 한 파이프라인에서는 **exporter 자리**에, 다음 파이프라인에서는 **receiver 자리**에 같은 이름으로 적힌다. 지하철 환승 통로처럼, 2호선 입장에서는 나가는 문이고 3호선 입장에서는 들어오는 문이다.

```yaml
connectors:                     # receivers, processors, exporters와 같은 높이의 칸
  forward: {}
  spanmetrics: { ... }

service:
  pipelines:
    traces/ingest:
      exporters: [forward, spanmetrics]   # 여기선 출구
    traces/sampled:
      receivers: [forward]                # 여기선 입구
    metrics/spanmetrics:
      receivers: [spanmetrics]            # 여기선 입구
```

| connector | 하는 일 | 들어갈 때 → 나올 때 |
|---|---|---|
| `forward` | 받은 걸 **그대로** 넘긴다 | trace → trace |
| `spanmetrics` | span을 **세서 메트릭으로 바꿔** 넘긴다 | trace → metric |

`forward`는 통로일 뿐이고, 고르는 건 도착한 ②의 `tail_sampling`이다. receiver → processor → exporter를 잇는 건 파이프라인 자체가 하는 일이고, connector는 **파이프라인 사이**를 잇는다. 일자로 이을 수도 있고(① → ②), 갈래를 칠 수도 있다(① → ②, ③).

### 4. gateway 안의 파이프라인 다섯 개

Collector 하나 안에 파이프라인이 여러 개 있다. 15~17장 gateway에는 신호마다 하나씩 3개였고, 18장에서는 trace 쪽이 셋으로 쪼개져 5개가 된다. `traces/ingest`처럼 `/` 뒤에 이름을 붙이면 같은 종류의 파이프라인을 여러 개 만들 수 있다.

| # | 파이프라인 | 성격 | receiver | processor | exporter |
|---|---|---|---|---|---|
| ① | `traces/ingest` | 접수·정리 | otlp | memory_limiter, filter, transform, resource | **forward, spanmetrics** |
| ② | `traces/sampled` | 보관 | **forward** | tail_sampling, batch | Tempo |
| ③ | `metrics/spanmetrics` | 집계 | **spanmetrics** | batch | Prometheus |
| ④ | `metrics` | 앱·agent 메트릭 | otlp | memory_limiter, filter, resource, batch | Prometheus |
| ⑤ | `logs` | 로그 | otlp | memory_limiter, resource, batch | Loki |

- 굵게 쓴 게 connector다. 위에서는 exporter 칸, 아래에서는 receiver 칸에 나온다.
- 바깥(agent)에서 직접 받는 건 ①, ④, ⑤뿐이다. ②와 ③은 ①한테서만 받는다.
- ③과 ④는 둘 다 Prometheus로 가지만, ③은 **trace를 세서 만든** 숫자이고 ④는 **앱이 처음부터 메트릭으로 보낸** 숫자(JVM, CPU 등)다.
- metrics와 logs에는 샘플링(버리기)이 없어서 갈래를 칠 이유가 없다. 그래서 한 줄로 끝난다.

### 5. spanmetrics 설정: 무엇을, 어떤 기준으로 세나

```yaml
connectors:
  spanmetrics:
    namespace: traces.span.metrics          # 메트릭 이름 앞에 붙는 말
    histogram:
      explicit:
        buckets: [50ms, 100ms, 250ms, 500ms, 1s, 2s, 5s]   # 응답 시간 구간
    dimensions:                             # 어떤 기준으로 나눠 셀지
      - name: http.request.method
      - name: http.route
      - name: http.response.status_code
    exemplars:
      enabled: true
    metrics_flush_interval: 5s              # 기본 60s, 실습에서 결과를 빨리 보려고 5s
```

만들어지는 메트릭은 두 개다.

| Prometheus 이름 | 종류 | 답하는 질문 | RED |
|---|---|---|---|
| `traces_span_metrics_calls_total` | 카운터 | 몇 건이었나? 에러는 몇 건? | Rate, Errors |
| `traces_span_metrics_duration_milliseconds_bucket` | 히스토그램 | 몇 ms 구간에 몇 건이 들어갔나? | Duration |

히스토그램은 Prometheus와 다른 곳이 아니라 **Prometheus에 저장되는 메트릭의 한 종류**다. 두 메트릭이 나란히 쌓인다.

**앱은 아무것도 안 바꾼다.** 앱은 원래대로 trace만 보내고, 메트릭은 Collector 설정만으로 만들어진다. "경로별 에러율도 보고 싶다"면 앱 재배포 없이 `dimensions`만 고치면 된다.

`metrics_flush_interval`을 기본값(60초)으로 두면 지표가 최대 1분 늦게 나온다.

### 6. cardinality: 조합마다 히스토그램 구간 수만큼 줄이 생긴다

Prometheus에서 시계열 하나는 "이름 + 라벨 조합 하나"이고, 옆으로 시간마다 숫자가 쌓인다. 엑셀로 치면 **행 = 조합, 열 = 시간, 칸 = 그때까지 센 숫자**다.

```
줄(조합)                                     10:00:05  10:00:10  10:00:15
calls_total{GET, /orders/{id}, 200}            2         5         9
calls_total{GET, /orders/{id}, 500}            1         1         2
```

히스토그램은 구간마다 `le`(이하) 라벨이 달라서 **조합 하나가 구간 수만큼 줄**이 된다. 구간이 누적 방식이라 80ms 요청 하나는 "~100ms 이하"부터 "그 이상(전체)"까지 칸마다 +1을 한다.

| | 줄이 늘어나나 |
|---|---|
| 같은 조합의 요청이 40건에서 4만 건으로 늘어남 | 안 늘어남. 숫자만 커짐 |
| 새 조합이 생김(예: 상태코드 404 첫 등장) | 구간 수만큼 늘어남 |

세미나 실측은 `/api/orders/{orderId}` 200 = 40건, 502 = 20건이고, `duration_milliseconds_bucket`은 **96 series**였다. 구간이 8칸(7개 경계 + 그 이상)이라 96 ÷ 8 = 조합 12개로 볼 수 있다. spanmetrics는 내가 적은 3개 외에도 서비스 이름, span 이름, span 종류로 기본으로 나눠 세서 조합이 늘어난다.

그래서 `dimensions`는 **적게, 값이 몇 개로 정해진 것만** 넣는다. `http.route`(`/orders/{id}`)는 괜찮지만, `url.full`(`/orders/1`, `/orders/2`…), `order.id`, `url.query`는 요청마다 새 조합이 되어 정말로 요청마다 8줄씩 생긴다. 집계표를 "창구별"이 아니라 "손님 이름별"로 나누면 명부가 되는 것과 같다. 주문별로 보고 싶으면 trace(Tempo)에서 본다.

> 확인 수준: 96 series, 40/20, 위험한 dimension 예시는 세미나 실측과 함정 목록이다. "96 = 8칸 × 12조합"과 기본 dimension은 내 계산과 일반 지식이다. 히스토그램은 `_bucket` 말고도 조합마다 `_sum`, `_count` 시계열이 하나씩 더 생긴다(Prometheus 일반 지식). 96은 `_bucket`만 센 숫자다.

### 7. exemplar: 메트릭 점에서 trace로 건너가는 다리, 일부는 끊겨 있다

exemplar는 메트릭 점(줄 하나, 시점 하나)마다 **그 칸에 들어간 요청 중 하나의 trace ID**를 메모해 두는 spanmetrics의 옵션이다. Grafana에서 점을 클릭하면 그 ID로 Tempo의 trace를 연다. 저장하는 건 trace가 아니라 **ID(주소)뿐**이다.

문제는 메모하는 시점이다.

```
① ingest ─┬─▶ ③ spanmetrics : 60건 전부 세면서 아무 요청 하나의 ID를 exemplar로 적음 ← 샘플링 전
          └─▶ ② tail_sampling : 빠른 200은 20%만 Tempo에 남김

빠른 200 점 클릭 → 그 ID의 trace가 버려진 쪽이면 → "trace not found"
```

| exemplar가 가리키는 trace | ② 샘플링에서 | 클릭하면 |
|---|---|---|
| 에러 | 100% 남음 | 열림 |
| 느림 | 100% 남음 | 열림 |
| 빠른 200 | 대부분 버려짐 | **약 80%가 trace not found** |

- exemplar는 빠른 요청도 **골라 빼지 않는다.** 점마다 대표 하나를 뽑을 뿐이고, 그 trace가 샘플링에서 남을지는 모른다.
- 버그가 아니라 세미나가 말하는 **"forward 분기의 대가"**다. 전부 세는 걸 얻은 대신 다리 일부가 끊긴다. 정말 보고 싶은 에러와 느린 요청은 다 열린다.
- [5장](connecting-signals.md)에서는 "Exemplar는 남은 trace 중에서 고르니 샘플링이 먼저"라고 정리했다. 그건 앱(SDK)에서 처음에 샘플링(head sampling)할 때 얘기다. gateway에서 tail_sampling과 spanmetrics를 나란히 두면 **exemplar가 먼저**고 샘플링이 나중이다.

샘플링과 exemplar는 서로 모른 채 따로 움직인다.

| | exemplar | 샘플링 |
|---|---|---|
| 어디서 | ③ spanmetrics 갈래 | ② traces/sampled 갈래 |
| 하는 일 | 점에 trace ID를 메모 | trace를 남길지 버릴지 결정 |
| 남기는 것 | ID 한 줄(도서관 청구번호 메모) | trace 원본(서가에 꽂힌 책) |

샘플링한 trace는 **왜**를 찾는 증거물이고, spanmetrics는 **얼마나**를 보는 통계다.

### 8. `decision_wait` 함정: 결정이 끝난 뒤 늦게 온 span

tail_sampling은 같은 trace ID의 span을 `decision_wait`(5초) 동안 모은 다음 결정한다. 5초가 지나서 도착한 span은 결정을 따르지 못할 수 있다.

| 상황 | 문제 |
|---|---|
| A를 **남기기**로 했는데 늦은 span이 옴 | 같이 못 들어가면 Tempo에 반쪽 trace |
| A를 **버리기**로 했는데 늦은 span이 에러였음 | 미리 봤으면 남겼을 에러 trace를 놓침 |

- 세미나 기준: 4회차 `order.confirmed process`는 root가 끝나고 0.4~0.6초 뒤에 온다. 5초 안이라 지금은 괜찮지만, Kafka 지연이 수 초로 늘면 깨진다.
- 대응: `decision_wait`와 `num_traces`를 **같이** 늘린다. 오래 기다릴수록 메모리에 동시에 들고 있는 trace가 늘어서 자리(`num_traces`)도 넓혀야 한다. 단체 사진의 "5초 뒤 찰칵"을 늘리면 서 있을 공간도 넓혀야 하는 것과 같다.
- `decision_wait`는 gateway의 tail_sampling 설정에 있는 **값 하나**이고, 지나가는 모든 trace에 똑같이 적용된다. trace별로 정할 수 없다. 얼마나 늦는지는 미리 알 수 없어서 Tempo에서 "root 끝 ~ 마지막 span 끝" 차이를 재 보고, 평소가 아니라 **밀릴 때 값**에 여유를 둔다.

제일 느린 흐름 하나 때문에 전부 오래 기다리는 게 싫다면 생각해 볼 방법(일반 지식, 우선순위는 Claude 의견):

| 방법 | 내용 | 대가 |
|---|---|---|
| ① 적당히 잡고 감수 | 대부분이 들어오는 시간으로 잡는다. 지표는 spanmetrics가 전부 세니 안 틀어진다 | 드물게 반쪽 trace |
| ② 비동기 구간을 다른 trace로 끊기 | Kafka 뒤 처리를 새 trace로 시작하고 span link로만 잇는다 | 한 화면에 전체 흐름이 안 보이고 링크를 따라가야 한다. 두 trace가 따로 샘플링된다. 앱 쪽 설정이나 코드를 고쳐야 할 수 있다 |
| ③ 결정을 기억해 두기 | tail_sampling 옵션인 결정 캐시를 켠다. Collector 메모리에 "trace ID → 남김/버림"을 일정 개수 기억한다 | 이미 버린 결정은 되돌리지 못한다. 캐시에서 밀려난 ID는 처음 보는 trace로 다시 판단한다 |

③에서 남긴 trace의 늦은 span은 그냥 Tempo로 보내면 된다. Tempo가 **같은 trace ID의 span을 알아서 합친다.** 중요한 건 gateway가 "보낼지"를 아는 것이고, 캐시가 없으면 그 span 하나만 보고 다시 판단해서 빠른 span이면 baseline 20%로만 남는다. 세미나는 지연이 5초 안이라 캐시를 쓰지 않았다.

놓치고 있는지 알아채는 곳: tail_sampling 셀프 모니터링 메트릭(늦게 도착한 span 관련 값), Tempo에서 빠진 span이나 부모 없는 span, Kafka consumer lag. [16장](collector-self-monitoring.md)처럼 "어떤 span을 놓쳤나"보다 **"늦은 span이 늘고 있나"라는 이상 신호**를 먼저 잡는다.

### 9. 0.161의 이름 변경 경고

solution gateway를 띄우면 기동 로그에 경고가 뜬다. 동작에는 지장이 없다.

```
"otlphttp" alias is deprecated; use "otlp_http"
"spanmetrics" alias is deprecated; use "span_metrics"
resource_to_telemetry_conversion is deprecated; use resource_constant_labels
```

| 지금 설정 | 새 이름 |
|---|---|
| `otlp` | `otlp_grpc` |
| `otlphttp` | `otlp_http` |
| `hostmetrics` | `host_metrics` |
| `resourcedetection` | `resource_detection` |
| `spanmetrics` | `span_metrics` |

바뀌는 건 설정에 적는 타입 이름뿐이고 OCB의 모듈 경로(`gomod`)는 그대로다. 함정은 **셀프 모니터링 라벨**이다. 이름을 바꾸면 컴포넌트 ID가 바뀌어 `exporter="otlphttp/tempo"`가 `exporter="otlp_http/tempo"`가 된다. Prometheus는 계속 잘 긁어 가지만, 옛 이름으로 찾던 대시보드와 알림이 데이터를 못 찾는다. "보낸 수가 0이면 알림" 같은 규칙은 데이터가 아예 없어져 울리지도 않을 수 있다. 그래서 설정과 쿼리를 같이 고친다. 도로명 주소로 바꾸면 단골 목록도 같이 고쳐야 하는 것과 같다.

### 10. 역할 정리: 앱과 agent는 재고, gateway가 요리한다

이 장을 하며 정리한 역할 분담이다.

| 단계 | 역할 | 비유 |
|---|---|---|
| 앱 | Java Agent jar(+ OTel API)로 trace, 메트릭, 로그를 빠짐없이 만들어 보냄 | 현장 측정 기사 |
| agent | 그 서버만 아는 정보(CPU, 메모리, 호스트, agent 이름)를 붙여 넘김 | 원산지 표시 |
| gateway | 버리기, 가리기, 환경 표시, 세기, 골라서 저장, 보낼 곳 결정 | 본사 분석실 |

- tail_sampling은 trace 하나의 span이 여러 agent에서 오니까 전부 모이는 gateway에서만 된다. spanmetrics도 앞단에서 하나라도 버리면 전부 셀 수 없다.
- 그래서 **앱에서 미리 줄이면(head sampling) 이 구조가 깨진다.** 앱이 20%만 보내면 spanmetrics가 12건만 세서 1번의 왜곡이 돌아오고, 시작할 때 정하는 head sampling은 에러가 날지 몰라서 "에러 100% 보관"도 깨진다. 보통 앱은 전부 보내고(Java Agent 기본 `parentbased_always_on`), 고르는 건 gateway에서만 한다. 대가는 앱 → agent → gateway 구간의 네트워크와 Collector 부하다.
- 앱의 개인정보 1차 가리기는 "요리"가 아니라 **네트워크로 나가기 전에 막는 보안** 때문이다. agent의 memory_limiter도 데이터가 필요 없어서가 아니라 앱 서버를 지키는 안전장치다.
- 처리 방식을 바꾸고 싶으면(샘플링 비율, 버릴 대상, 새 지표) gateway 설정만 고친다.

> 확인 수준: 역할 분담은 세미나 설정과 일치한다. Java Agent 기본 sampler와 "보통 앱은 100%"는 일반 지식이고, 세미나 앱의 sampler 설정은 직접 확인하지 않았다(60건이 다 세진 걸 보면 줄이지 않은 것으로 보인다).

## 헷갈렸던 점

| 처음 생각 | 고친 생각 |
|---|---|
| 지표용으로 복사하면 저장 공간이 또 엄청 필요하다 | 복사본은 Collector 메모리에서 잠깐 쓰이고, 저장되는 건 집계된 숫자뿐이다 |
| connector는 receiver, processor, exporter를 하나로 잇는다 | 그건 파이프라인이 하는 일이고, connector는 파이프라인과 파이프라인을 잇는다 |
| Collector에 파이프라인은 하나다 | 처음부터 신호별로 여러 개였고, 18장 gateway에는 5개가 있다 |
| 파이프라인이 "트레이스 저장, 트레이스 집계, 메트릭 집계, agent 메트릭, 로그" | "메트릭 집계"는 따로 없고 ③이 그 일이다. 대신 ① 접수·정리(ingest)가 빠졌다 |
| spanmetrics가 데이터를 이원화(복사)한다 | 복사는 `exporters`에 두 개를 적어서 생기는 팬아웃이다. spanmetrics는 metric으로 바꿔 넘길 뿐이다 |
| forward 쪽은 샘플링해서 trace로 간다 | forward는 그대로 넘기는 통로이고, 샘플링은 도착한 ②의 tail_sampling이 한다 |
| 96이라는 숫자는 계산해서 나온 것 | Prometheus에 실제로 쌓인 줄 수를 센 실측이다. 8칸 × 12조합은 그걸 나눠 본 것이다 |
| 요청마다 히스토그램 8줄이 생긴다 / 요청에 메트릭이 붙는다 | 조합마다 8줄이 한 번 생기고, 요청은 그 줄의 숫자를 올린다(요청이 메트릭에 더해진다) |
| Prometheus에 저장되는 것과 히스토그램은 별개 | 히스토그램은 Prometheus에 저장되는 메트릭의 한 종류다 |
| spanmetrics는 대시보드 점을 클릭하면 trace 예시표를 보여 주는 것 | 클릭 기능은 spanmetrics의 옵션인 exemplar이고, 표가 아니라 trace 하나가 열린다 |
| 샘플링이 spanmetrics 같고, spanmetrics도 실패한 걸 버린다 | spanmetrics는 아무것도 안 버리고 전부 센다. 샘플링에서 버려지는 건 실패가 아니라 빠른 200이다 |
| exemplar는 샘플러이고 대표 trace 하나를 남긴다 | exemplar(예시)는 샘플링과 다르고, trace가 아니라 trace ID만 점마다 메모한다 |
| exemplar는 빠른 응답을 안 남긴다 / 가려서 남긴다 | 빠른 응답에도 붙는다. 점마다 대표를 뽑을 뿐 기준이 없고, 버린 건 샘플링이다. 18-6의 표가 "②에서 버려짐"을 exemplar 쪽 얘기처럼 보이게 만들어서 헷갈렸다 |
| exemplar는 샘플링 전이라 샘플링과 관계가 없다 | 만들 때는 상관없지만, 클릭해서 Tempo에 찾으러 갈 때 샘플링 결과에 걸려 not found가 된다 |
| 결정 캐시는 DB에 저장하고, 남긴 trace는 확인해서 없으면 새로 만든다 | Collector 메모리의 캐시이고, 남긴 쪽은 그냥 보내면 Tempo가 trace ID로 합친다 |
| 남긴 trace는 Tempo가 합쳐 주니 상관없다 | gateway가 그 span을 보낼지 알아야 한다. 캐시가 없으면 span 하나로 다시 판단해서 버려질 수 있다 |
| 셀프 모니터링이 뭐지? | 16장의 Collector가 8888에 자기 상태를 내놓고 Prometheus가 긁어 가는 것. 이름을 바꾸면 그 라벨 값이 바뀌어 쿼리가 깨진다 |
| 실습 6-4는 connector, tail_sampling, exemplar를 보는 실습 | exemplar는 체크포인트가 아니고 함정으로만 짚는다. 핵심은 "골라서 저장하면서 숫자는 전부 센다" |

### 확인 문제

**문제 1.** gateway에 tail_sampling(에러 100%, 느림 100%, 나머지 20%)을 걸고, Tempo에 저장된 trace 수로 에러율을 띄웠더니 실제 10%보다 높게 나온다. ① 왜 높게 나오나 ② gateway 파이프라인을 어떻게 나눠야 하나(어디서 갈라지고 각 갈래가 무슨 일을 하나) ③ connector가 뭔지, `forward`와 `spanmetrics`는 어떻게 다른지

> 1. 샘플링이 된 트레이스만 가지고 에러율을 확인했기 때문이지 샘플링이 된 트레이스는 에러만 가지고 얘기를 하니까
> 2. 그래서 원래 spanmetrics 라는 설정을 추가로 설정해서 에러만 샘플링하는 작업과 실제로 들어온 트레이스를 복사해서 실제로 시계열 데이터로 진짜 요청 처리 현황을 봀 ㅜ있는 값을 만들어야 하는거지
> 3. connector 는 다양한 파이프라인이 하나의 흐름으로 이어갈 수 있도록 분류해주는 것이다. forward 는 a파이프와 b파이프가 하나의 파이프처럼 흘러가는걸 말하는거고 spanmetrics는 a파이프에서 분기를 발생시켜 값을 복사해서 넘겨 각 파이프가 다른 작업을 같은 데이터를 이용해서 원하는 결과를 만들 수 있도록 한다

채점: ①은 거의 맞았다. 에러만 남는 게 아니라 에러는 100%, 정상은 20%라서 분모가 줄어드는 것이 정확한 이유다. ②는 "복사해서 전부 센다"는 맞았지만 갈라지는 위치(`traces/ingest`에서 공통 가공 뒤, tail_sampling 전)와 forward 갈래가 빠졌다. ③은 틀렸다. connector는 A의 exporter이면서 B의 receiver이고, 복사는 spanmetrics가 아니라 exporter 목록이 한다. ③만 다시 물었다.

> connector 는 a 의 파이프라인에서 exporter 가 b의 파이프에 receiver 역할을 하게 하는것
> forward 는 받은 트레이스를 그대로 넘기는 것이고 spanmetrics 는 받은 트레이스를 metric 화 해서 넘기는것
> 복사는 설정에서 값을 두개 사용하면 자연적으로 collector 가 복사해서 사용

재채점: 통과. 세 가지 모두 맞았다.

**문제 2.** ① spanmetrics `dimensions`에 `url.full`을 넣으면 무슨 일이 생기고, `http.route`는 왜 괜찮나 ② 빠른 200의 exemplar를 클릭하면 자주 "trace not found"가 뜨는 이유와 버그인지 ③ Kafka 지연으로 알림 span이 root 종료 8초 뒤에 오는데 `decision_wait`가 5초면 어떤 문제가 생기고, 늘린다면 같이 늘릴 값과 이유는

> 1. 그렇게 full 을 사용하면 행의 갯수가 겉잡을수 없이 늘어나게 되어 데이터를 잔뜩 먹게 된다. 그래서 단순하게 /api/orders/{id} 를 사용해서 요청이 들어온 곳에 대한 정보만 남기고 해당 컨트롤러의 평균적인 처리 속도를 확인하는 방향으로 가는것이 좋다 만약 id별로 확인하고 싶다면 로그를 통해 확인하는게 더 좋을듯?
> 2. 기본적으로 샘플링도 spanmetrics 의 examplar 도 빠른 응답에 대한 값을 굳이 남기지 않는다
> 3. 이렇게 되면 kafka 를 통한 외부 요청에 대한 값이 오래 걸리게 되면서 기존의 잘 운영되고 있는 트레이스에 구멍이 생기게 되어 마치 오류처럼 보인다. 그리고 만약 기다리는 시간을 늘리게 되면 num_trace 인가? 그것도 넓혀서 한번에 저장할 수 있는 트레이스 갯수도 늘려야 한다

채점: ①은 맞았다. 주문별로는 로그보다 trace(Tempo)가 더 잘 맞는다. ③도 거의 맞았다. 반쪽 trace 외에 늦게 온 span이 에러인데 이미 버려진 경우 에러 trace를 놓칠 수 있고, `num_traces`는 오래 기다릴수록 동시에 들고 있는 trace가 늘어서 같이 늘린다. ②는 틀렸다. exemplar는 빠른 응답에도 붙고, 버리는 건 샘플링이다. 다시 물었다.

> - 샘플링 전에 요청에 대한 메트릭을 세는거라서 샘플링과는 관계가 없다
> - 해당 메트릭값에 대한 랜덤한 값을 대표로 exemplar 를 하는거라서 괜찮다
> - 버그가 아니다

재채점: 샘플링 전에 센다, 대표 하나를 붙인다, 버그가 아니다는 맞았다. 하지만 "샘플링과 관계없다"는 틀렸다. not found는 바로 샘플링 때문에 생긴다. 한 문장으로 다시 물었다.

> 아하!! 그러네 샘플링에서 200은 왠만하면 버려지게 되는데 만약 exemplar 에서 남긴 trace id 가 샘플링에서 제외되면 검색이 안되겠구나

재채점: 통과.

## 예제와 확인 결과

실습 6-4(connector + tail_sampling)는 직접 돌리지 않았다. 아래는 세미나 강의안 p23~p25의 구성과 solution 실측이다.

할 일: `traces`를 `traces/ingest` + `traces/sampled`로 쪼개고, `connectors:`에 `forward: {}`와 `spanmetrics`를 추가하고, `tail_sampling` 정의와 `metrics/spanmetrics` 파이프라인을 추가한다.

```bash
scripts/load-smoke.sh --requests 60 --concurrency 4 --order-ids ORDER-1000,ORDER-BULK,ORDER-BOOM --query 'notify=alice%40example.com'
sleep 25   # decision_wait 5s + batch 2s + spanmetrics flush 5s + Prometheus scrape 5s
scripts/verify.sh --services gateway-service,order-service,inventory-service,notification-service --skip-load --window 300 \
  --absent-span "GET /health" --prom-query 'traces_span_metrics_calls_total{http_route="/api/orders/{orderId}"}'
```

```
== pipeline
  [absent] OK  no span named GET /health
  [prom  ] OK  2 series for traces_span_metrics_calls_total{http_route="/api/orders/{orderId}"}
== RESULT: PASS
```

| 어디서 | 확인할 것 | 실측 |
|---|---|---|
| Tempo | 502 (ORDER-BOOM) | 20 / 20 남음 (errors) |
| Tempo | 느림 > 500ms (ORDER-BULK) | 20 / 20 남음 (slow) |
| Tempo | 빠른 200 (ORDER-1000) | 1 / 20 남음 (baseline) |
| Tempo | `GET /health` | 0 (filter가 버림) |
| Prometheus | `calls_total{route=/api/orders/{orderId}}` | 200 = 40, 502 = 20 → 60건 전부 (2 series) |
| Prometheus | `duration_milliseconds_bucket` | 96 series |

빠른 200이 몇 건 남는지는 확률이라 매번 다르다(다른 실행에서는 3건). 그래서 체크포인트는 두 가지다. **에러와 느림은 100% 남는다**, **spanmetrics의 요청 수는 Tempo trace 수와 상관없이 전체다.** 25초를 기다리는 건 18장에서 본 지연이 줄 서 있어서이고, flush가 기본 60초였으면 1분 넘게 기다려야 한다.

## 남은 질문

- tail_sampling의 결정 캐시는 0.161에서 정확히 어떤 설정 이름으로 켜고, 기본으로 켜져 있나
- 늦게 도착한 span을 보여 주는 tail_sampling 셀프 모니터링 메트릭의 실제 이름은 무엇인가
- 세미나 앱(Java Agent)의 sampler 설정은 실제로 `parentbased_always_on`인가
- 96 series를 이루는 조합 12개가 정확히 무엇인가(기본 dimension과 span 종류별 내역)
- spanmetrics exemplar는 점마다 몇 개를 남기나

## 참고 자료

- [OpenTelemetry 세미나(VSFe/otel-seminar)](https://github.com/VSFe/otel-seminar) — 6회차 강의안 `06-pipeline-design.pdf` p14~p16·p23~p25와 함정 목록, `sessions/06-pipeline` solution `gateway.yaml`
- [spanmetrics connector](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/connector/spanmetricsconnector)
- [forward connector](https://github.com/open-telemetry/opentelemetry-collector/tree/main/connector/forwardconnector)
- [tail sampling processor](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/processor/tailsamplingprocessor)
