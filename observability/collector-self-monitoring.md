# Collector가 잘 돌고 있는지 어떻게 볼까?

[목차](README.md) · [이전: Collector는 왜 두고, Agent와 Gateway는 어떻게 나눌까?](collector-agent-gateway.md) · [다음: processor 체인은 어떤 순서로 쌓을까?](processor-chain.md)

## 다루는 범위

Collector 자신을 지켜보는 셀프 모니터링(internal telemetry)을 정리한다. 살아 있는지 보는 health_check, 설정대로 떠 있는지 보는 zpages, 데이터가 잘 흐르는지 보는 자체 메트릭(accepted vs sent)을 나누고, 지나가는 데이터 내용을 보는 debug exporter(팬아웃)와 띄우기 전 검사인 `otelcol validate`를 본다. 마지막으로 세미나가 꼽은 흔한 함정 네 가지를 정리한다.

세미나 5회차 강의안 PDF(`05-collector-architecture.pdf`) p20~p28과 `sessions/05-collector`의 `gateway.yaml`, `compose.yaml`, 저장소의 `compose/*.yaml`을 보고 정리했다. 실습은 직접 돌리지 않았다.

## 시작한 질문

Collector는 모든 데이터가 지나가는 길목이다. 여기서 조용히 데이터를 잃으면 Grafana에는 그냥 "없음"으로 보인다. 모니터링을 모니터링하려면 무엇을 봐야 할까? 그리고 그 감시자는 누가 감시할까?

## 내가 이해한 내용

### 1. 셀프 모니터링: 세 가지 창문

```
앱 ──▶ Agent ──▶ Gateway ──▶ Tempo
                    ↑
         여기서 span이 사라지면 Grafana엔 그냥 "없음"
         → 앱이 안 보낸 건지, Collector가 잃은 건지 구분이 안 된다
```

"문제가 없다"와 "문제를 못 보고 있다"가 화면에서 똑같이 보이므로 Collector 자신도 관측한다. OTel 문서는 이를 internal telemetry라고 부르고, 일반적으로 self-monitoring, meta-monitoring이라고도 한다.

| 창문 | 주소 (Gateway) | 답해 주는 질문 | 우체국 비유 |
| --- | --- | --- | --- |
| health_check | `:13133` | 프로세스가 **살아 있나?** | 문 열려 있나? |
| zpages | `:55679` | **설정대로 떠** 있나? | 창구 배치도 |
| 자체 메트릭 | `:8888/metrics` | 데이터가 **잘 흐르나?** | 입출고 장부 |

살아 있어도 데이터가 쌓이기만 하고 안 나갈 수 있어서 셋을 같이 본다.

세 창문 모두 **Collector 프로세스 안의 기능**이라 서버를 더 띄우지 않는다. Collector가 보내는 게 아니라 문(포트)을 열어 두면 밖에서 와서 본다.

| 창문 | 누가 와서 보나 |
| --- | --- |
| health_check | k8s liveness/readiness probe, 사람 |
| zpages | 사람(브라우저) |
| 자체 메트릭 | Prometheus가 긁어 감(pull) |

**어디를 보나.** 세 기능은 Gateway 전용이 아니라 Collector 기능이라 Agent에서도 켤 수 있다. 세미나는 Gateway만 호스트 포트를 열었고, Prometheus(`compose/prometheus.yml`의 `otelcol-self` job)도 Gateway 8888만 긁는다. Agent도 8888은 열려 있어서 긁는 대상에 추가하면 같이 볼 수 있다. Agent에서 잃은 건 Gateway가 모르니 운영에서는 Agent도 보는 게 좋다(일반 운영 관점).

| | Agent | Gateway |
| --- | --- | --- |
| health_check (13133) | 켜짐 | 켜짐 |
| zpages (55679) | 없음 | 켜짐 |
| 자체 메트릭 (8888) | 열려는 있음 | 열림 |
| Prometheus가 긁나 | 안 긁음 | 긁음 |
| 호스트 포트 | 없음 | `4317, 4318, 9464, 13133, 8888, 55679, 1777` |

**감시자의 감시자는?** 감시자를 계속 쌓지 않고 끊는다. 아래는 세미나 내용이 아니라 일반적인 운영 방식이다.

| 방법 | 어떻게 끊나 |
| --- | --- |
| 다른 길로 감시 | Prometheus가 Collector를 직접 긁는다. Collector가 죽으면 긁기 실패로 `up == 0`이 뜬다 |
| 없음을 알람으로 | "값이 안 들어온다"도 알람으로 건다(`absent(...)`) |
| 마지막은 바깥에 | 항상 울리는 heartbeat를 외부 서비스로 보내고, 안 오면 외부 서비스가 사람에게 알린다(dead man's switch) |

자체 메트릭을 OTLP로 밀어 보내는(push) 방법도 있지만, 죽으면 "나 죽었어"를 못 보내고, 자기 파이프라인으로 보내면 고장 난 Collector가 자기 고장 보고서를 자기 손으로 배달하는 꼴이다. 그래서 Claude는 자체 메트릭만큼은 pull이 기본으로 낫다고 봤다(의견). 자체 메트릭은 Gateway의 데이터 파이프라인을 안 거치고 Prometheus가 직접 긁는다.

### 2. health_check: 살아 있나만 알려 준다

```yaml
extensions:
  health_check:
    endpoint: 0.0.0.0:13133
service:
  extensions: [health_check]    # Agent, Gateway 둘 다 켜져 있다
```

브라우저로 열면 JSON 한 줄이 화면의 전부다.

```json
{"status":"Server available","upSince":"...","uptime":"..."}
```

| 상황 | 응답 | 실제 |
| --- | --- | --- |
| 정상 | Server available | 정상 |
| Tempo가 죽어 보내기 실패 중 | **Server available** | 쌓이거나 버려지는 중 |
| 프로세스가 죽음 | 응답 없음 | 죽음 |

켜 둔 Collector마다 자기 생사만 대답한다. k8s probe가 "재시작해야 하나?"를 판단하는 곳이다.

### 3. zpages: 설정대로 떠 있나

```yaml
# ① 정의
extensions:
  health_check:
    endpoint: 0.0.0.0:13133
  zpages:
    endpoint: 0.0.0.0:55679
  pprof:
    endpoint: 0.0.0.0:1777
# ② 사용: 여기 적어야 켜진다
service:
  extensions: [health_check, zpages, pprof]
```

```yaml
# ③ compose.yaml: 컨테이너 포트를 내 PC 포트로
otel-collector:
  ports:
    - "13133:13133"
    - "55679:55679"
```

| 단계 | 빠지면 |
| --- | --- |
| ① 정의 | 시작할 때 없는 extension이라고 에러 |
| ② 사용 | 정의만 있고 안 켜진다 |
| ③ compose 포트 | Collector 안에서는 열려도 내 PC 브라우저로 못 들어간다 |

`0.0.0.0`은 컨테이너 밖에서 오는 접속도 받으라는 뜻이다.

| 페이지 | 보여 주는 것 | 언제 보나 |
| --- | --- | --- |
| `/debug/pipelinez` | 파이프라인별 receiver → processor → exporter | 고친 processor가 진짜 들어갔나 |
| `/debug/servicez` | 빌드 버전, 켜진 시각 | 새 버전으로 재시작됐나 |
| `/debug/extensionz` | 켜진 extension 목록 | health_check가 켜져 있나 |
| `/debug/featurez` | feature gate(실험 기능 스위치) | 버전별 동작 차이 |

세미나 실측: `/debug/pipelinez`에 `traces`, `metrics`, `logs` 세 파이프라인이 보였다. 옛 자료의 `/debug/tracez`는 0.161.0에서 **404**다.

zpages는 **데이터 흐름이 아니라 설정이 실제로 그렇게 떠 있는지**를 본다. 숫자는 세지 않는다. 구성 정보가 노출되니 운영에서는 끄거나 외부에 안 열어 두기도 한다(일반 지식).

health_check, zpages, 자체 메트릭 모두 **보기 전용**이다. Collector에는 설정을 바꾸는 웹 페이지가 없고, YAML을 고친 뒤 다시 띄워야 한다.

### 4. 자체 메트릭: 잘 흐르나

```yaml
service:
  telemetry:
    metrics:
      level: detailed            # Agent는 normal
      readers:
        - pull:
            exporter:
              prometheus:
                host: 0.0.0.0    # 기본은 localhost라 다른 컨테이너가 못 긁는다
                port: 8888
```

extension이 아니라 `service.telemetry`에 적는다. Collector가 자기 자신에 대해 세는 장부다.

세미나 실측(켠 지 약 190초):

```
otelcol_receiver_accepted_spans{receiver="otlp",transport="grpc"} 366
otelcol_exporter_sent_spans{exporter="otlphttp/tempo",server_address="tempo",...} 366
otelcol_process_uptime 190.221669701
```

| 메트릭 | 뜻 |
| --- | --- |
| `otelcol_receiver_accepted_spans` | receiver가 받아들인 span 수. `transport="grpc"`로 Agent → Gateway가 gRPC임도 확인된다 |
| `otelcol_exporter_sent_spans` | exporter가 백엔드로 보낸 span 수 |
| `otelcol_process_memory_rss` | Collector 메모리. 세미나 실측 약 250MB(6회차 solution 스택 Gateway) |
| `otelcol_process_uptime` | 켜진 시간 |

**accepted = sent = 366 → Gateway에서 잃은 게 없다.** 세미나는 이 비교를 "Collector 운영의 첫 번째 대시보드"로 꼽았다. 누적 숫자는 커지기만 하니 `rate`로 초당 속도를 나란히 그린다.

```promql
rate(otelcol_receiver_accepted_spans[1m])
rate(otelcol_exporter_sent_spans[1m])
otelcol_process_memory_rss
```

| 보이는 모양 | 의심할 것 (Claude 정리) |
| --- | --- |
| 두 선이 겹침 | 정상 |
| sent만 떨어짐 | 백엔드 문제, 큐에 쌓이는 중 |
| 둘 다 0 | 앞쪽(Agent, 앱)에서 안 오고 있음 |
| 메모리가 계속 오름 | 쌓이기만 하고 안 빠짐 |

**accepted와 sent가 다르다고 꼭 잃은 건 아니다.** 아직 큐에서 기다리는 중일 수 있고, `filter`나 샘플링으로 일부러 버리면 sent가 작은 게 정상이다. "의도해서 버린 것"과 "사고로 잃은 것"을 구분해서 읽는다.

**알 수 있는 것과 없는 것.** 자체 메트릭은 개수를 세는 장부라 데이터 내용(span 이름, trace_id)은 없다.

| 알 수 있는 것 | 알 수 없는 것 |
| --- | --- |
| 지난 1분간 span 300개가 덜 나갔다 | 빠진 300개가 어떤 trace였는지 |
| 원인이 큐가 꽉 찬 건지, 보내다 실패한 건지 | 주문 1001번 trace가 그 안에 있었는지 |
| 어느 exporter에서 생겼는지 | 빠진 데이터를 되살리는 법 |

그래서 셀프 모니터링은 정확한 원인보다 "지금 이상한가, 어디쯤인가"를 빨리 아는 게 먼저다. 다만 거절 수, 큐 넣기 실패 수, 전송 실패 수처럼 실패를 종류별로 세는 메트릭도 있어서 원인을 꽤 좁혀 준다([19장](backend-failure-queue.md)).

| 단계 | 질문 | 도구 |
| --- | --- | --- |
| 알아채기 | 이상한가? | health_check, accepted vs sent |
| 위치 좁히기 | 어느 Collector, 어느 구간? | Collector별 자체 메트릭, zpages |
| 원인 찾기 | 왜? | Collector 로그, 실패 종류별 메트릭, debug exporter |

### 5. debug exporter: 지나가는 데이터 내용 보기

```yaml
exporters:
  debug:
    verbosity: basic
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [otlphttp/tempo, debug]
```

```
                         ┌──▶ otlphttp/tempo → Tempo        (원래 흐름 그대로)
otlp → memory_limiter → batch
                         └──▶ debug → Collector 콘솔(stdout) (같은 데이터 복사본)
```

**팬아웃:** 한 파이프라인에 exporter를 여러 개 적으면 같은 데이터를 **각 exporter에 복사**해서 준다. 나눠 갖지 않는다. debug exporter는 다른 서버가 아니라 Collector 자기 콘솔에 찍고, `docker compose logs -f otel-collector`로 본다.

| verbosity | 찍히는 것 (대략, 일반 지식) |
| --- | --- |
| `basic` | 몇 개 지나갔는지 한 줄 요약 |
| `normal` | span마다 한 줄 정도 |
| `detailed` | span 이름, trace_id, 속성, Resource 전부 |

**성능 영향이 없지 않다.** 영향받는 건 앱이 아니라 Collector다. protobuf 바이트를 글자로 풀어 쓰느라 CPU를 쓰고, 도커가 콘솔 출력을 파일로 저장해서 디스크가 차고, 출력이 밀리면 파이프라인 처리도 느려질 수 있다(일반 원리, 세미나에서 재지는 않음). 확인할 때만 켜고, 세미나도 끝나면 `git checkout`으로 되돌린다.

| | 자체 메트릭 | debug exporter |
| --- | --- | --- |
| 보여 주는 것 | 개수 | 내용 |
| 계속 켜 두나 | 네 | 확인할 때만 |

### 6. `otelcol validate`: 띄우기 전 검사

```bash
docker run --rm \
  -v $PWD/sessions/05-collector/gateway.yaml:/etc/otelcol/config.yaml:ro \
  otel/opentelemetry-collector-contrib:0.161.0 \
  validate --config=/etc/otelcol/config.yaml
```

정상이면 종료 코드 0. 정의하지 않은 processor를 쓰면(세미나 실측):

```
Error: service::pipelines::traces: references processor "batch" which is not configured
```

| 잡는 것 | 못 잡는 것 |
| --- | --- |
| YAML 문법 | 백엔드가 진짜 떠 있나 |
| 정의 안 한 부품 사용 | 주소 오타(형식만 맞으면 통과) |
| 잘못된 키 | TLS·인증이 맞아 연결되나 |

`validate`는 Collector에 원래 들어 있는 명령이다. 설정이 틀리면 Collector가 아예 안 떠서, Gateway라면 Agent들이 보낼 곳을 잃고 관측 공백이 생긴다. 그래서 고칠 때마다 돌리고, 보통 배포 전 CI에 걸어 둔다(CI는 일반 운영 방식).

설정 바꿀 때 순서: 고치기 → `validate` → 띄우기 → zpages로 반영 확인 → 자체 메트릭으로 흐름 확인.

### 7. 흔한 함정 네 가지

| 함정 | 빠뜨리면 | 세미나 설정 |
| --- | --- | --- |
| `memory_limiter` 없이 운영 | 백엔드가 느려지면 큐·재시도 버퍼가 메모리를 먹다 **OOM으로 죽고**, 메모리의 데이터가 통째로 사라진다 | 맨 앞에 `memory_limiter` |
| `otlp` exporter의 TLS | 기본이 TLS라 평문 `otel-collector:4317`에 붙으면 핸드셰이크 실패 | `tls.insecure: true` |
| 컨테이너 안의 hostmetrics | 컨테이너가 보는 /proc, 파일시스템만 읽는다 | 안 했음. 값은 "그 컨테이너에서 보이는 값"으로만 읽는다 |
| 자체 메트릭 주소 | 기본 localhost라 다른 컨테이너의 Prometheus가 못 긁는다 | `host: 0.0.0.0` |

- `memory_limiter`의 거절은 손실이라기보다 앞쪽에 "잠깐 기다려"를 알려 재시도하게 만드는 보호다.
- 서버 전체를 보려면 서버 루트를 `/hostfs`로 마운트하고 hostmetrics에 `root_path: /hostfs`를 준다.
- 자체 메트릭 이름에 `_total`이 없다. 인터넷 예제의 `..._spans_total`을 쓰면 빈 결과가 나온다.

## 헷갈렸던 점

| 처음 생각 | 고친 생각 |
| --- | --- |
| Gateway만 보면 되나? | 세 기능은 Collector 기능이라 Agent에도 있다. 세미나가 Gateway만 모아 볼 뿐이고, 운영에서는 Agent도 보는 게 좋다. |
| 모니터링을 모니터링하는 게 도르마무 아닌가? 그 감시자도 죽을 수 있잖아 | 쌓지 않고 끊는다. 다른 길로 긁고, "없음"을 알람으로 걸고, 마지막은 시스템 밖 외부 서비스에 맡긴다. (일반 운영 방식) |
| 따로 서버를 두지 않고 뭘 보내기만 하는 거지? | 서버를 안 두는 건 맞지만 보내는 게 아니라 Collector가 포트를 열어 두면 밖에서 와서 본다. |
| 꼭 이 방식이어야 하나? | 아니다. push도 있지만 죽으면 보고를 못 한다. 자체 메트릭은 pull, health_check는 k8s면 사실상 필수, zpages는 선택이 Claude의 추천이다. |
| 모니터링을 모니터링하는 건 백엔드가 Gateway를 감시하는 방향이지? | 맞다. Prometheus가 Gateway에 직접 찾아가 긁고, 이건 Gateway 파이프라인을 안 거친다. |
| 18080 설정 페이지도 있었잖아 | 세미나 저장소에 18080은 없었다. 말한 건 13133(health_check)이었다. Collector에는 설정을 바꾸는 페이지가 없고 다 보기 전용이다. |
| health_check는 Gateway의 생사 구분만 하는 거지? | 맞다. 켜 둔 Collector마다 자기 생사만 대답한다. |
| zpages는 Collector 안에서 데이터가 어떻게 흐르는지가 아니라 설정이 잘 됐는지 보는 거구나 | 맞다. 데이터 개수는 자체 메트릭 몫이다. |
| 들어온 수, 나간 수 비교는 zpages에서 하는 거 아니었나? | zpages는 구성만, 개수는 자체 메트릭이다. |
| 자체 메트릭은 Gateway로 들어오는 계측 데이터 자체를 보여 주는 게 아니구나 | 맞다. 개수만 센다. 내용은 debug exporter나 Grafana로 본다. |
| health_check는 생사, zpages는 설정, 자체 메트릭은 받은 수와 보낸 수로 얼마나 놓쳤는지 확인하는 거지? | 맞다. 다만 Agent에도 있고, 차이가 꼭 손실은 아니다(큐 대기, filter·샘플링). |
| 이 단계는 정확한 실패 이유보다 현재 상황을 대략 아는 게 중요하네? | 맞다. 알아채기 → 위치 좁히기 → 원인 찾기 순서다. 이름은 셀프 모니터링(internal telemetry)으로 부르기로 했다. |
| 이상한 걸 감지하는 거지, 어떤 데이터가 빠졌는지까지는 아니구나 | 맞다. 몇 개, 어느 단계, 어떤 종류의 실패까지만 알고 어떤 trace였는지는 모른다. |
| debug exporter는 그 데이터를 그대로 어디 따로 보내는 거야? | 다른 서버가 아니라 Collector 자기 콘솔에 찍는다. |
| Gateway가 Tempo로 보내면서 자기 콘솔에 찍는 것도 가능하구나 | 맞다. 양은 `verbosity`로 조절한다. |
| 콘솔에 찍는 건 성능에 영향을 줄까? | 준다. CPU, 디스크, 파이프라인 속도. 영향받는 건 앱이 아니라 Collector다. |
| 설정이 많아서 오류가 있을 수 있으니 문법 검사 과정을 하나 만들어야 하나? | 만드는 게 아니라 Collector에 들어 있는 `validate`를 돌리면 된다. 틀리면 Collector가 아예 안 뜨기 때문이다. |

### 확인 문제

**Q1.** 새벽에 "최근 10분간 trace가 하나도 안 보인다"는 연락을 받았다. 앱은 정상이다. ① Gateway health_check가 `Server available`인데 문제없다고 봐도 되나 ② 무엇을 보면 Gateway에서 잃고 있는지 알 수 있나 ③ 동료가 어제 `filter`를 추가했는데 반영돼 돌고 있는지 어디서 보나

내 답:

> 1. 단순하게 문제가 없다고 판단하기는 어렵다 gateway 서버는 정상적으로 돌고 있어도 내부의 문제는 따로 보고 하지 않기 때문ㅇ
> 2. 자체 메트릭을 보면 receiver 에서 받은 데이터와 exprter 를 통해 전달한 데이터의 갯수를 보는 방식으로 대부분 판단을 하긴하지만 갯수의 차이가 무조건 적인 문제라고 삼지 않는다 아직 처리 중인 데이터가 있을 수 있기 때문에 하지만 너무 크게 차이나면 한 번 의심해볼만 하다
> 3. zpages 는 설정이 collector 에 제대로 반영되었는지 확인하는 페이지이다. 그래서 이곳에서 각각의 설정이 제대로 되어 입력되고 있는지 확인할 수 있다

채점: 셋 다 통과. ②는 이 상황의 `filter`도 차이의 이유가 되고, accepted 자체가 0이면 앞쪽 문제라는 점, `rate`로 보면 좋다는 점을 보충했다. ③의 정확한 페이지는 `/debug/pipelinez`다.

**Q2.** 동료가 Gateway traces 파이프라인 exporters를 `[otlphttp/tempo, debug]`(debug는 `verbosity: detailed`)로 고쳤다. ① Tempo로 가는 데이터가 줄어드나 ② 운영에 계속 켜 두면 ③ `validate`를 통과했으면 Tempo로 잘 간다고 장담할 수 있나

내 답:

> 1. 전혀 줄어들지 않지. exporter 의 debug는 해당 collector 의 콘솔을 찍는거지 데이터를 다른 곳으로 보내는 행위가 아니기때무네
> 2. 다만 현재 보여주는 내용이 detail 이라서 바이트 단위로 넘어온 데이터를 다시 인간이 쉽게 볼 수 있게 문자로 인코딩하는 방식으로 인해 성능을 먹는다
> 3. 잘가지 않을까...? 뭐...문제 될 곳이 없는데?

채점: ① 결론은 맞지만 이유는 팬아웃(각 exporter에 복사)이다. 다른 서버로 보내는 exporter를 붙여도 Tempo 쪽은 안 준다 ② CPU는 맞고, 로그가 쌓여 디스크가 차는 점을 보충 ③ 틀림. `validate`는 문법과 참조만 본다.

③을 다시 풀었다. 주소를 `http://tempoo:4318`로 잘못 적고 validate를 돌리면 통과하나, 어디서 무엇을 보고 알아채나.

> 아 그렇구나...문서로만 보면 문제가 없어서 문법 통과는 되겠지만 실제로 그 설정을 기반으로 연결이 잘 되는지는 올려보면서 오류를 봐야 한다

채점: 통과. 구체적으로는 Collector 로그의 전송 실패 에러, 자체 메트릭에서 accepted는 오르는데 sent가 안 오르는 것으로 알아챈다.

## 예제와 확인 결과

아래 zpages 화면은 세미나 Gateway 설정을 기준으로 **설명용으로 그린 것**이다. 글자와 배치는 실제와 다를 수 있고, 세미나에서 확인된 건 "pipelinez에 traces, metrics, logs 세 개가 보였다"까지다.

```
/debug/pipelinez
| Name    | Receivers | Processors            | Exporters      |
|---------|-----------|-----------------------|----------------|
| traces  | otlp      | memory_limiter, batch | otlphttp/tempo |
| metrics | otlp      | memory_limiter, batch | prometheus     |
| logs    | otlp      | memory_limiter, batch | otlphttp/loki  |

/debug/servicez
| Command | otelcol-contrib | Version | 0.161.0 |
| StartTimestamp | 2026-12-04T05:00:00Z | Uptime | 3m10s |

/debug/extensionz
| health_check | zpages | pprof |
```

debug exporter `detailed` 출력 모양(설명용):

```
Span #0
    Trace ID   : b62870b57984833d...
    Name       : POST /orders
    Kind       : Server
    Attributes :
         -> http.route: Str(/orders)
```

**5회차 환경에서 브라우저로 열 수 있는 포트** (세미나 compose와 p21에서 확인)

| 포트 | 무엇 |
| --- | --- |
| 8080~8083 | 앱 4개 |
| 3000 / 9090 / 3200 / 3100 | Grafana / Prometheus / Tempo / Loki |
| 4317 / 4318 | Gateway 데이터 입구 |
| 13133 / 55679 / 8888 | Gateway health_check / zpages / 자체 메트릭 |
| 9464 | Gateway prometheus exporter(앱 메트릭) |
| 1777 | Gateway pprof |

**실습 체크포인트**(직접 돌리지 않음): `verify.sh`가 `system_memory_usage_bytes` 24 series(Agent 4개 × 6)와 `otelcol_receiver_accepted_spans` 1 series를 확인하고, 4-서비스 trace가 Agent 4개와 Gateway를 거쳐도 한 trace로 이어지는지 본다(Collector는 trace context를 건드리지 않는다). 최근 trace 20개가 전부 `GET /health`라는 노이즈는 6회차 첫 과제다. Grafana에서 `count by (collector_agent_name) (system_memory_usage_bytes)`가 Agent마다 6으로 나오는데, Gateway의 prometheus exporter가 `resource_to_telemetry_conversion`으로 Resource 속성을 라벨로 펼쳤기 때문이다.

## 남은 질문

- ~~실패를 종류별로 세는 자체 메트릭(거절, 큐 넣기 실패, 전송 실패)은 각각 이름이 뭐고 어떻게 읽나~~ → [19장](backend-failure-queue.md)에서 정리했다. `otelcol_receiver_refused_spans`, `otelcol_exporter_enqueue_failed_spans`, `otelcol_exporter_send_failed_spans`이고, 실패 카운터는 첫 실패 전에는 시계열이 없다.
- Agent 자체 메트릭까지 Prometheus로 긁으려면 `prometheus.yml`을 어떻게 고치나
- k8s에서 health_check를 liveness와 readiness에 각각 어떻게 연결하나

## 참고 자료

- [OpenTelemetry 세미나(VSFe/otel-seminar)](https://github.com/VSFe/otel-seminar) — 5회차 강의안 `05-collector-architecture.pdf` p20~p28, `sessions/05-collector`, `compose/`
- [OpenTelemetry — Collector Internal telemetry](https://opentelemetry.io/docs/collector/internal-telemetry/)
- [OpenTelemetry — Collector Configuration](https://opentelemetry.io/docs/collector/configuration/)
- [hostmetrics receiver](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/receiver/hostmetricsreceiver)
