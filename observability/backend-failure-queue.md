# 백엔드가 죽으면 데이터는 어디서 사라질까?

[목차](README.md) · [이전: 샘플링하면 지표는 어떻게 세나?](sampling-and-metrics.md)

## 다루는 범위

앱은 멀쩡한데 백엔드(저장소)가 죽으면, 이미 만들어진 관측 데이터가 어디서 어떤 길로 사라지는지를 정리한다. 실습에서 멈춘 저장소는 Tempo다. gateway exporter의 sending_queue와 재시도, Tempo를 멈춘 실측 표, 큐의 단위(배치)와 일꾼(`num_consumers`), 두 가지 손실 경로, 큐 100과의 비교와 긴 장애 대책, back pressure가 gateway에서 멈춘 이유, 큐 알림을 만들 때의 함정, 실습 6-5의 구성과 목표를 다룬다.

[15장](collector-agent-gateway.md)에서 짚은 앱 BSP 큐(2048)와 [16장](collector-self-monitoring.md)의 셀프 모니터링 메트릭이 이 장에서 이어진다. 세미나 6회차 강의안 PDF(`06-pipeline-design.pdf`) p26~p32, p35와 `sessions/06-pipeline` solution `gateway.yaml`을 보고 정리했다. 실습은 직접 돌리지 않았다.

## 시작한 질문

- Tempo가 죽으면 gateway는 받은 데이터를 어떻게 하나? 어디서 버리나?
- 큐를 크게 잡으면 해결되나?
- gateway의 장애가 agent와 앱까지 번지나?

## 내가 이해한 내용

### 1. 백엔드가 죽으면 exporter가 먼저 버틴다

백엔드(저장소)와 직접 이야기하는 건 gateway라서 1차 충격은 gateway의 exporter가 받는다. exporter는 못 보낸 데이터를 **대기열(sending_queue)**에 쌓아 두고 **재시도(retry_on_failure)**로 계속 다시 보내 본다. 대기열은 메모리이고 크기가 정해져 있어서, 장애가 길어지면 결국 버린다.

```yaml
otlphttp/tempo:
  endpoint: http://tempo:4318
  timeout: 5s
  sending_queue:
    enabled: true
    queue_size: 10            # 대기열 칸 수 (일부러 작게)
  retry_on_failure:
    enabled: true
    initial_interval: 1s      # 처음엔 1초 뒤 재시도
    max_interval: 5s          # 간격은 늘어나도 최대 5초
    max_elapsed_time: 30s     # 30초 동안 못 보내면 포기
```

| 설정 | 역할 | 비유 |
|---|---|---|
| `sending_queue` | 못 보낸 걸 잠깐 쌓아 두는 곳 | 택배 기사가 문 닫힌 집 앞에서 들고 있는 상자들 |
| `retry_on_failure` | 다시 보내 보는 규칙 | 최대 30초까지 초인종을 다시 누름 |
| `queue_size: 10` | 들고 있을 수 있는 상자 수 | 손이 10개뿐 |

큐를 10으로 작게 잡은 건 실습에서 장애가 **빨리 보이게** 하려는 것이다. 비교용으로 100짜리도 돌렸다.

### 2. 실측: Tempo를 멈추고 60초 부하

Tempo를 멈추고 60초 동안 부하(2,582 요청)를 주면서 셀프 모니터링 메트릭을 지켜봤다. 아래 표의 "큐"는 전부 **gateway의 `otlphttp/tempo` exporter 큐**다.

```
agent ──▶ gateway [ receiver → processor → batch → otlphttp/tempo exporter ] ──X──▶ Tempo(정지)
            ↑                                          │
     ⑤ 입구 거부                               ① 큐(배치 10칸)
                                              ② 큐에 못 들어가 버림
                                              ③ 재시도 끝에 포기
                                              ④ Tempo로 보냄
```

| 시점 | ① 큐 대기 (배치) | ② 못 들어가 버림 (span) | ③ 재시도 포기 (span) | ④ 보냄 (span) | ⑤ 입구 거부 |
|---|---|---|---|---|---|
| 정지 전 | 0 | (없음) | (없음) | 121 | 0 |
| +10s | 0 | – | – | 121 | 0 |
| +20s | 5 | – | – | 121 | 0 |
| +30s | **10 (가득)** | – | – | 121 | 0 |
| +40s | 10 | **680** | – | 121 | 0 |
| +50s | 9 | 680 | **792** | 121 | 0 |
| +60s | 10 | 680 | 1,407 | 121 | 0 |
| 부하 끝 | 7 | 1,339 | 1,934 | 121 | 0 |
| Tempo 재기동 +10s | 0 | 1,339 | 2,326 | **645** | 0 |

메트릭은 순서대로 `otelcol_exporter_queue_size`, `otelcol_exporter_enqueue_failed_spans`, `otelcol_exporter_send_failed_spans`, `otelcol_exporter_sent_spans`, `otelcol_receiver_refused_spans`다.

- 잃은 것 = ② 1,339 + ③ 2,326 ≈ **3,665 span**, 영구 유실이다.
- **①만 배치 단위**이고 나머지(`..._spans`)는 span 단위다. 버려지는 건 배치 통째지만 세는 건 그 안의 span 수라서, 큐는 10인데 버린 건 680처럼 크다. 680은 10초 동안 약 5개 배치가 튕긴 것으로 보면 배치당 약 136 span이다(내 계산).
- **⑤ 입구 거부가 끝까지 0이다.** 안에서는 버리는데 입구는 계속 "잘 받았다"고 답해서 agent와 앱은 장애를 몰랐다.
- ②와 ③은 첫 실패 전에는 시계열 자체가 없다(표의 "없음"). 알림을 만들 때 함정이 된다(7번).

### 3. 큐는 배치를 세고, 재시도 중인 배치는 따로 있다

**단위가 배치다.** `queue_size: 10`은 span 10개가 아니라 batch processor가 묶은 덩어리(export 요청) 10개다.

```
agent ──span 수백 개/초──▶ gateway
                            ├ receiver → processor들
                            ├ batch: 2초 동안 모아 "한 덩어리"로 묶음
                            ▼
                         exporter 큐  ← 2초마다 덩어리 1개씩 (0.5개/초)
```

물건(span)은 계속 쏟아지지만 포장 담당(batch)이 2초마다 상자 하나에 몰아 담아서, 선반(큐)에는 상자가 2초에 하나씩만 올라간다. 그래서 큐는 **느리게 찬다.** `queue_size`를 span 수로 읽으면 용량을 10~1000배 잘못 잡는다.

**재시도 중인 배치는 큐 숫자에 안 들어간다.** 일꾼(`num_consumers`, 기본 10)이 배치를 하나씩 쥐고 재시도하는데, 쥔 배치는 `queue_size`에 안 잡힌다.

| 구간 | 큐 숫자 | 일어난 일 |
|---|---|---|
| 0~20초 | 0 | 일꾼 10명이 배치를 하나씩 쥐고 재시도 중. 0.5개/초 × 20초 = 10개가 일꾼 손으로 감 |
| 20~30초 | 0 → 10 | 일꾼 손이 다 차서 큐에 쌓이기 시작 → 10초 만에 가득 |

은행 창구 직원 10명이 손님을 한 명씩 붙잡고 있으면 대기석은 비어 있다가, 직원이 다 바빠진 뒤에야 대기석(10자리)이 금방 차는 것과 같다.

### 4. 손실 경로 두 가지

```
                   ┌──────────────── otlphttp/tempo exporter ────────────────┐
batch ──배치──▶  [문]  ──▶  [큐 10칸]  ──▶  [일꾼 10명: 재시도]  ──X──▶ Tempo
                   │                                │
                   ▼                                ▼
          ① 큐가 가득 → 문 앞에서 즉시 거부   ② 30초 재시도해도 실패 → 포기
```

| | ① 못 들어감 | ② 들어갔다가 포기 |
|---|---|---|
| 메트릭 | `enqueue_failed_spans` | `send_failed_spans` |
| 언제 | 큐가 **가득 찼을 때** 새 배치가 옴 | 큐에 들어갔지만 `max_elapsed_time`(30s) 안에 못 보냄 |
| 속도 | 즉시 버림 | 30초 버티다가 버림 |
| 로그 | `Exporting failed. Rejecting data.` + `"error": "sending queue is full"` (실측 20줄) | `Exporting failed. Will retry the request after interval.`가 반복되다 포기 |
| 실측 합계 | 1,339 span | 2,326 span |

①의 새 배치는 들어왔다가 버려지는 게 아니라 **아예 못 들어가고 문 앞에서** 버려진다. 그래서 이름이 enqueue(줄 서기) failed다. ②는 일꾼이 쥐고 있던 배치다. 택배로 치면 ①은 손이 꽉 차서 새 상자를 받지도 못하고 바닥에 둔 것이고, ②는 들고 30초 기다리다 내려놓은 것이다.

### 5. 큐를 100으로 키우면 손실이 사라지는 게 아니라 길만 바뀐다

| | queue_size 10 | queue_size 100 |
|---|---|---|
| 큐 최대 | 10 (가득) | **17** |
| ① 못 들어감 | 1,339 | **0** |
| ② 재시도 포기 | 2,326 | **2,276** |

```
들어옴: batch가 2초에 1개           = 0.5개/초
빠짐:   일꾼 10명 × 각자 30초 재시도 = 10 ÷ 30 ≈ 0.33개/초 (Tempo가 죽었으니 결국 전부 포기)
→ 차이만큼 천천히 늘어 60초 동안 17. 장애가 더 길면 큐 100도 약 10분 뒤 찬다
```

큐가 줄어드는 건 "보내서"가 아니라 "포기해서"다. **"큐가 안 찼다"는 "안 잃었다"가 아니다.** 큐를 키우면 버티는 시간이 조금 늘 뿐, 손실이 ①에서 ②로 옮겨 간다. span 단위로 용량을 잡고 싶으면 exporter의 `sizer` 옵션을 확인한다.

큐 크기에 따라 **보이는 증상도 달라진다.** 큐 10이면 `enqueue_failed`와 `send_failed`가 둘 다 오르고 로그에 `sending queue is full`도 찍히지만, 큐 100이면 `send_failed`만 오른다. 그래서 알림을 한쪽에만 걸면 다른 길로 잃을 때 조용하다. 두 손실 경로 모두에 알림을 건다.

Tempo를 되살리면 10초 안에 큐가 0으로 돌아오고 verify가 PASS다. **이미 버린 건 돌아오지 않는다.**

| 장애 길이 | 대책 |
|---|---|
| 몇 초~수십 초 | 메모리 sending queue와 재시도로 버틴다 (**짧은 장애용**) |
| 수 분 이상 | `file_storage` extension의 **persistent queue**(gateway 디스크에 큐, 재시작해도 남음)나 **Kafka exporter로 앞단 버퍼** |

재시도 시간(`max_elapsed_time`)만 늘리는 건 답이 되기 어렵다. 일꾼이 배치를 더 오래 쥐어서 빠지는 속도가 더 느려지고(큐가 더 빨리 참), 전부 메모리라 재시작하면 날아간다.

Kafka도 문제가 생길 수 있다. 다만 보관 기간만큼 디스크에 남고 여러 대에 복제해서, "절대 안 잃는다"가 아니라 **잃을 확률과 범위를 줄인다.** 대신 운영할 시스템이 하나 늘어난다. (Kafka 비교는 일반 지식이다. 세미나는 "Kafka exporter로 앞단 버퍼"라는 선택지까지만 말한다.)

### 6. back pressure는 이번에 gateway에서 멈췄다

back pressure는 막힌 게 거꾸로 밀려 올라가는 것이다. gateway가 "Tempo가 죽었다"고 알려 주는 게 아니라, **거절하는 방식**으로 앞단에 신호가 갈 수 있다. 각 단계에 메트릭이 있다.

```
이론상 사슬:
Tempo 정지 → gateway exporter 큐 가득 → gateway receiver가 거부 (memory_limiter 또는 exporter 에러)
→ agent가 실패를 받고 자기 큐에 쌓고 재시도 → agent memory_limiter 거부
→ 앱 BatchSpanProcessor 큐(OTEL_BSP_MAX_QUEUE_SIZE, 기본 2048)가 넘쳐서 버림   ← 사슬의 끝

이번 실측:
Tempo 정지 → gateway exporter 큐 가득 → batch가 버림 ✋ 여기서 끝 (receiver 거부 0, agent·앱은 모름)
```

| 단계 | 한 일 |
|---|---|
| `tail_sampling` | span을 받자마자 버퍼에 넣고 앞에 **"성공"**이라고 답한다. 결정은 5초 뒤 |
| `batch` | exporter의 거부를 받는 건 batch다(로그 `Sender failed`). batch는 그 배치를 버린다 |
| receiver | 뒤에서 에러가 안 올라오니 계속 성공 → `refused` 0 |
| `memory_limiter` | 메모리가 별로 안 차서 발동 안 함 |

"gateway에 아무것도 설정하지 않아서"가 아니라, **설정된 것들이 거절을 안 하는 구조라서** 앞단이 몰랐다.

**버그가 아니라 선택이다.** 비동기 단계(tail_sampling, batch)가 앞단을 백엔드 장애에서 격리해 주는 대신, 그 지점이 손실 지점이 된다. 하류가 막혔을 때 중간 댐(gateway)이 물을 받아 주면 상류 마을(앱)은 홍수를 안 겪지만, 댐이 넘치면 물은 거기서 버려진다. 데이터를 잃지 않으려면 손실 지점에 persistent queue를 두거나, 거부가 앞단으로 올라가게(동기 경로) 짜고 앞단에 버퍼를 둔다. 무엇을 고르든 **"어디서 잃는가"를 메트릭으로 알고 있어야** 한다.

**앱은 어느 쪽이든 멈추지 않는다.** 사슬이 앱까지 와도 BSP 큐는 막히지 않고 새 span을 조용히 버리는 방식이라(15장), 주문 API는 평소처럼 응답한다. 퍼지는 건 장애가 아니라 **"버리는 위치"**다. 그래서 고르는 건 "앱을 보호할까"가 아니라 "어디서 잃게 하고 어디에 버퍼를 둘까"이고, "앱은 보내기만 한다"는 원칙은 어느 쪽이든 지켜진다. (이 정리는 Claude 의견이다.)

### 7. 큐 알림의 함정: 만들었는데 안 울린다

| # | 함정 | 증상 | 대응 |
|---|---|---|---|
| ① | 셀프 모니터링 메트릭 이름이 **Collector 버전**마다 다르다. 0.161에는 `_total`이 없다 (`otelcol_exporter_send_failed_spans`). 예전 자료와 대시보드는 `_total`을 붙인다 | 옛 이름으로 찾으면 빈 화면 | Collector 버전을 올릴 때 대시보드·알림의 메트릭 이름과 설정의 컴포넌트 이름(18장 alias)을 점검 항목에 넣는다 |
| ② | 실패 카운터(`enqueue_failed_spans`, `send_failed_spans`)는 **첫 실패 전에 시계열이 없다** | `rate(...) > 0` 알림이 평소 "0"이 아니라 "데이터 없음" | `(...) or vector(0)`, 그리고 `absent()`·`up == 0`으로 감시 자체를 따로 본다 |
| ③ | 큐는 배치 단위 | 용량을 10~1000배 잘못 잡음 | 배치 수 × 배치당 span으로 읽는다 |
| ④ | 앱 BSP 큐(기본 2048)도 조용히 버린다 | Collector 메트릭에 안 보임 | 앱 로그와 SDK 메트릭을 본다 |

②가 위험한 이유: "아무것도 없음"은 정말 실패가 없을 때뿐 아니라 이름을 잘못 적었을 때, Prometheus가 gateway를 못 긁어 갈 때도 똑같이 나온다. 셋 다 알림이 **안 울린다.** 화재경보기가 조용한 게 불이 안 나서인지 배터리가 죽어서인지 밖에서 구분이 안 되는 것과 같다. 그래서 "배터리 표시등"(`absent()`, `up == 0`)을 따로 단다. 16장의 감시자의 감시자와 같은 이야기다.

한 줄로: **큐 알림을 만들었으면 그 알림이 진짜 울릴 수 있는지까지 확인한다.**

## 헷갈렸던 점

| 처음 생각 | 고친 생각 |
|---|---|
| 세미나가 병목이 전부 gateway라고 암시하는 것 같다 | 백엔드와 직접 이야기하는 게 gateway라 1차 충격이 거기서 시작되고, 이번 구조에서 손실이 gateway에서 멈췄을 뿐이다. 이론상으로는 앱까지 올라갈 수 있다 |
| 백엔드 = 앱 서버 | 여기서 백엔드는 Tempo, Loki, Prometheus 같은 저장소다 |
| gateway가 agent에 안 알려 주는 건 당연하다 | 지금 구조에서는 맞지만, 원래 "거절"로 앞단에 신호가 갈 수 있다(back pressure) |
| gateway에 아무것도 설정하지 않아서 agent가 모른다 | memory_limiter는 있지만 발동하지 않았고, tail_sampling과 batch가 에러를 안에서 삼키는 구조라서 몰랐다 |
| 배치가 늦게 찬다? | 큐가 느리게 찬다. 큐는 배치를 세고, batch가 2초에 한 덩어리씩만 넣기 때문이다 |
| 실측 표의 큐가 어디 큐인지 모호함 | gateway `otlphttp/tempo` exporter의 sending_queue다 |
| 680 급상승은 일꾼이 쥐던 배치가 한꺼번에 버려져서다 | 680은 ②, 꽉 찬 큐에 새로 들어오려던 배치다. 일꾼이 쥐던 배치는 ③ 재시도 포기 쪽이다 |
| 680 = 배치 수 | span 수다. `_spans`가 붙은 메트릭은 span을 센다. 큐 대기만 배치 수다 |
| 뒤에 오는 배치는 들어왔다가 버려진다 | 아예 못 들어가고 문 앞에서 버려진다 |
| 큐를 늘리면 해결된다 | 들고 있는 양만 늘고 손실은 재시도 포기로 옮겨 간다. 대신 오르는 메트릭이 달라져서, 알림을 한쪽에만 걸면 놓친다 |
| 모니터링 문제가 앱까지 퍼지는 건 이상하다 | 앱 BSP는 막히지 않고 버려서 앱 동작은 그대로다. 퍼지는 건 "버리는 위치"다 |
| 메트릭 이름이 버전마다 다르다 = 메트릭의 버전 | OTel Collector의 버전이다 |
| 실패 메트릭이 없어도 알림이 오나? | 안 온다. 그래서 감시가 고장 나도 조용한 게 위험하다 |
| 장애를 버티려면 재시도 시간을 길게 잡으면 되나? | 일꾼이 더 오래 쥐어 큐가 더 빨리 차고, 메모리라 재시작하면 날아간다. 긴 장애는 persistent queue나 Kafka |
| Kafka도 문제가 생길 수 있지 않나? | 맞다. 절대 안 잃는 게 아니라 잃을 확률과 범위를 줄이는 것이다 |
| 에러를 exporter 내부에서 처리해서 앞단에 안 간다 | 에러를 삼킨 건 그 앞의 비동기 단계다. tail_sampling이 먼저 성공을 답하고, batch가 exporter 에러를 받아 버린다 |
| 실패 메트릭이 없으면 괜찮은데 알림이 울릴 수 있다 | 반대다. 고장 났는데 알림이 안 울리는 게 문제다 |

### 확인 문제

**문제 1.** Tempo가 2분 동안 멈췄다가 살아났다. `queue_size: 10`, `max_elapsed_time: 30s`. ① 데이터가 사라진 두 가지 길(언제 버려지고 어떤 메트릭으로 보이나) ② "큐를 1000으로 늘리면 해결된다"가 왜 충분하지 않고, 2분 넘는 장애를 버티려면 무엇을 고려하나 ③ receiver 거부가 0이고 agent와 앱이 멀쩡했던 이유

> 1. 한가지는 재시도 끝에 실패한 span 으로써 버려지는것, 그리고 큐가 꽉차서 배치가 더이상 들어오지 못해 실패하는것 그리고 메트릭은 단어를 암기하지 못했지만 큐에 못들어간 실패와 재시도 끝에 실패했다는 경고 였던거 같아
> 2. 그렇지 않다 큐를 잔뜩 늘려도 결국 내부에서 재시도를 시도하고 재시도를 실패하면 버려지는것은 변함이 없다. 장애를 버티려면 재시도 시간도 길게 잡으면 되려나?
> 3. exporter 내부에서 에러 처리를 잡아서해결하기 때문이지 해결이라고 보기엔 그냥 메트릭으로 실패했다고 넘기는거지만 말야 그러니까 장애가 전파되지 않을 수 있었던거지

채점: ①은 맞았다. 메트릭 이름은 몰라도 두 길을 구분했다. ②는 앞부분은 맞았지만 재시도 시간을 늘리는 건 큐를 더 빨리 채우고 메모리라 재시작에 약하다. 긴 장애는 persistent queue나 Kafka다. ③은 gateway 안에서 삼킨다는 방향은 맞았지만, 삼킨 곳이 exporter가 아니라 tail_sampling(먼저 성공을 답함)과 batch(에러를 받고 버림)다. ②, ③을 다시 물었다.

> 2. 큐는 인메모리이 때문에 서버 내부의 용량만 커질뿐 좋지 않다 그래서 거대한 저장소나 kafak 와 같은 방식을 사용해서 실패한 내용을 다른 저장소에 잠시 빼두는것도 낫베드 ( 근데 이렇게 따지면 kafka 도 문제 생길 수 있는거 아닌가? )
> 3. 샘플링을 하는 단계에서 이미 성공이라고 응답을 해버렸기 때문에 위로 올라가지 않고 안에서 처리를 하는데 batch 작업에서 exporter 가 에러를 뱉어도 그냥 실패했네 하고 버리고 메트릭에 입력할 뿐

재채점: 둘 다 통과. gateway 디스크에 두는 건 persistent queue라고 부른다. Kafka도 문제가 생길 수 있지만 잃을 확률과 범위를 줄인다.

**문제 2.** 알림 규칙 `rate(otelcol_exporter_enqueue_failed_spans_total[5m]) > 0`과 대시보드의 `queue_size` 8. ① 규칙의 문제 두 가지(0.161 기준)와 고치는 법 ② 이 규칙만 걸면 놓치는 손실과 큐를 크게 잡은 환경에서 특히 위험한 이유 ③ "큐에 span이 8개밖에 없다"의 틀린 점

> 1. 우선 total 이라는 이름이 변경되었을 즉, 메트릭 전달의 버전이 달라서 문제가 발생할 수 있어서 버전을 맞춰야 한다. 몰라
> 2. 큐에 들어가지 못한것만 보는게 아니라 수번의 재시도 끝에 단순히 버려버리는 값도 모니터링을 걸어야 한다
> 3. 큐에 들어가는건 span 단위가 아니라 span 이 수십 ~ 수백개가 존재하는 배치 갯수이다

채점: ③은 맞았다. ①의 첫 번째(이름)는 맞았다. 다만 메트릭 전달의 버전이 아니라 Collector 버전이다. 두 번째("평소엔 시계열이 없다")는 몰랐다. ②는 send_failed를 놓친다는 건 맞았지만, 큐가 크면 enqueue_failed가 아예 안 생겨 이 규칙이 침묵한다는 부분이 빠졌다. 다시 물었다.

> 1. 이름이 버전에 맞춰서 적기 때문에 _total 이 없을 수 있다. 그래서 버전에 맞춰서 이름을 정확하게 적어줘야 한다
> 2. 큐를 단순하게 크게만 하면 큐가 차지 않고 손실이 전부 재시도포기로 가게 되면서 오히려 알 수 없다

재채점: ②는 통과. ①은 다시 첫 번째 문제(이름)를 답해서, 두 번째 문제만 다시 물었다.

> 아 그러네 처음에 올리고 나서 실패가 한 번도 없었다면 그 내용을 알아차리기 쉽지 않아서 지금의 알림이 그냥 실패가 없었기 때문에 괜찮은데 알림이 울릴 수 있기 때문

채점: 방향이 반대다. 괜찮은데 울리는 게 아니라, 감시가 고장 났는데도 "없음"이라 안 울리는 게 문제다. 한 번 더 물었다.

> 아 몰라...뭔소리여 일단 그래그래

①의 두 번째 문제는 자기 말로 설명하지 못했다. 화재경보기 비유(불이 안 나서 조용한지, 배터리가 죽어서 조용한지 구분이 안 되니 배터리 표시등 `absent()`·`up == 0`을 따로 단다)로 정리하고 넘어갔다.

## 예제와 확인 결과

실습 6-5(resilience)는 직접 돌리지 않았다. 아래는 세미나 강의안 p26~p29의 구성과 실측이다.

```bash
# 1) Tempo 정지 + 60초 부하
docker compose -f sessions/06-pipeline/compose.yaml stop tempo
scripts/load-smoke.sh --duration 60 --concurrency 4 --sleep-ms 20 --order-ids ORDER-1000,ORDER-BULK

# 2) Grafana Explore(Prometheus)에서 지켜볼 메트릭
otelcol_exporter_queue_size{exporter="otlphttp/tempo"}
otelcol_exporter_queue_capacity{exporter="otlphttp/tempo"}
otelcol_exporter_enqueue_failed_spans{exporter="otlphttp/tempo"}
otelcol_exporter_send_failed_spans{exporter="otlphttp/tempo"}
otelcol_exporter_sent_spans{exporter="otlphttp/tempo"}
otelcol_receiver_refused_spans

# 3) Tempo 되살리기
docker compose -f sessions/06-pipeline/compose.yaml start tempo
scripts/verify.sh --services gateway-service,order-service,inventory-service,notification-service --window 300
```

| 무엇 | 실측 |
|---|---|
| 큐가 차는 모습 | 20초까지 0 → 30초에 10 (가득) |
| ① 못 들어감 | `enqueue_failed` 1,339 span, 로그 `sending queue is full` 20줄 |
| ② 재시도 포기 | `send_failed` 2,326 span |
| 앞단 전파 | receiver refused 0 → agent, 앱은 모름 |
| 복구 | 10초 안에 큐 0, verify PASS. 버린 건 안 돌아옴 |
| 비교 (큐 100) | 큐 최대 17, `enqueue_failed` 0, 손실은 전부 `send_failed` 2,276 |

## 남은 질문

- persistent queue(`file_storage`)는 실제로 어떻게 설정하고, gateway가 재시작되면 쌓인 배치를 어떻게 다시 보내나
- exporter의 `sizer` 옵션으로 큐를 span 단위로 잡으면 설정이 어떻게 바뀌나
- Java Agent에서 BSP 큐 드롭은 어떤 로그 문구와 SDK 메트릭 이름으로 보이나
- 거부가 앞단으로 올라가게 하는 "동기 경로"는 실제로 어떻게 설계하나 (tail_sampling을 두면서도 가능한가)
- `or vector(0)`, `absent()`, `up == 0`을 넣은 큐 알림 규칙을 실제로 쓰면 어떤 모양이 되나

## 참고 자료

- [OpenTelemetry 세미나(VSFe/otel-seminar)](https://github.com/VSFe/otel-seminar) — 6회차 강의안 `06-pipeline-design.pdf` p26~p32·p35, `sessions/06-pipeline` solution `gateway.yaml`
- [exporterhelper (sending_queue, retry_on_failure)](https://github.com/open-telemetry/opentelemetry-collector/tree/main/exporter/exporterhelper)
- [file_storage extension](https://github.com/open-telemetry/opentelemetry-collector-contrib/tree/main/extension/storage/filestorage)
