# 메시지 전달에도 쓸 수 있을까?

[목차](README.md) · [이전: 여러 요청이 동시에 오면?](atomicity-and-locks.md) · [다음: 꺼지면 데이터는 어떻게 될까?](persistence.md)

## 다루는 범위

Redis로 메시지를 전달하는 두 방법인 Pub/Sub와 Streams를 정리한다. Pub/Sub의 동작과 한계, Streams의 저장 방식, Consumer Group과 `XACK`, 처리 중 죽은 메시지를 다시 처리하는 방법을 보고, Kafka·RabbitMQ와 비교해 언제 무엇을 쓰는지 연결한다.

## 시작한 질문

캐시 저장소인 Redis로 메시지도 주고받을 수 있을까? 된다면 Kafka나 RabbitMQ 대신 써도 될까?

## 내가 이해한 내용

### 1. Pub/Sub: 라디오 생방송

```
SUBSCRIBE news                 # 구독자: news 채널을 듣고 기다린다
PUBLISH news "hello"           # 발행자: 지금 듣는 구독자 모두에게 보낸다
→ (integer) 2                  # 받은 구독자 수. 0이어도 에러는 아니다
```

- 채널은 key가 아니다. 미리 만들 필요가 없고, `SUBSCRIBE`는 "이 채널을 듣는 연결 목록"에 내 연결을 추가할 뿐이다. 같은 이름의 key가 있어도 관계없고 `SCAN`에도 나오지 않는다.
- 저장하지 않는다. 그 순간 연결된 구독자만 받는다.
- 모든 구독자가 같은 메시지를 받는다. 나눠 처리하지 않는다.

WebSocket과 비교하면, 둘 다 연결된 상대에게 바로 밀어준다는 점은 비슷하지만 위치가 다르다.

| | WebSocket | Redis Pub/Sub |
|---|---|---|
| 누구와 누구 | 브라우저 ↔ 서버 | 서버 ↔ 서버 (Redis를 거쳐서) |
| 정체 | 통신 프로토콜 | Redis 안의 메시지 전달 기능 |

채팅 서버가 여러 대면 둘을 같이 쓴다. 서버 1에 붙은 A가 보낸 메시지를 `PUBLISH`하면, 모든 서버가 받고 서버 2가 자기에게 붙은 B에게 WebSocket으로 전달한다.

### 2. Pub/Sub의 한계

| 한계 | 상황 | 결과 |
|---|---|---|
| 저장 안 함 | 구독 서버가 재시작하는 동안 발행 | 그 메시지는 영원히 못 받는다 |
| 처리 확인(ACK) 없음 | 받고 처리하다 예외로 죽음 | 다시 보내 주지 않는다 |
| 나눠 처리 불가 | 주문 1,000건을 서버 3대가 나누고 싶음 | 3대가 1,000건을 모두 받는다 |

구독자가 너무 느리면 출력 버퍼 한도(`client-output-buffer-limit pubsub`)에 걸려 연결이 끊기고, 그때도 메시지는 사라진다.

- 쓰는 곳: 여러 서버의 로컬 캐시 지우기, 채팅·알림의 서버 간 전달, 설정 변경 알림처럼 놓쳐도 치명적이지 않은 것
- 안 쓰는 곳: 주문 처리, 결제 후속 작업, 이메일 발송처럼 반드시 한 번은 처리돼야 하는 것

### 3. Streams: 쌓아 두는 로그 (Redis 5.0+)

Java로 보면 `List<Map<String, String>>`에 `add`만 하는 것이다. 읽어도 지우지 않고, 각자 어디까지 읽었는지만 기억한다. 단톡방 대화 기록과 비슷하다.

```
XADD  orders  *  userId 42  item book
      key     ID 메시지 내용(field value 쌍)
→ "1733650000000-0"
```

- `*`이면 Redis가 ID를 `시간(ms)-순번`으로 만든다. 항상 커지는 순서로 쌓인다.
- 메시지 내용은 `HSET`과 같은 field-value 쌍이다.
- 저장하는 자료구조라서 key가 있다. `TYPE orders` → `stream`, `DEL`과 `EXPIRE`도 되고, 메모리를 쓰고, RDB·AOF로 디스크에도 남는다.
- 계속 쌓이니 `XADD orders MAXLEN ~ 10000 * ...`로 대략 최근 1만 개만 남긴다.

| | Pub/Sub | List 큐 (`LPOP`) | Streams |
|---|---|---|---|
| 비유 | 라디오 생방송 | 쪽지함 | 단톡방 대화 기록 |
| 읽고 나면 | 안 듣고 있었으면 끝 | 꺼낸 사람이 가져가 사라진다 | 그대로 남는다 |

### 4. Consumer Group과 `XACK`

여러 서버가 메시지를 나눠 가져가고, 처리하면 완료 표시를 한다. Pub/Sub의 "나눠 처리 불가"와 "처리 확인 없음"을 해결한다.

```
XGROUP CREATE orders order-team $ MKSTREAM                           # 그룹 만들기 (한 번)
XREADGROUP GROUP order-team server-1 COUNT 10 BLOCK 5000 STREAMS orders >   # 읽기
XACK orders order-team 1733650000000-0                               # 처리 완료
```

- 그룹은 `XGROUP CREATE`로 한 번 만든다. 그룹을 나눈다는 건 이름을 다르게 해서 여러 개 만드는 것이다.
- 그룹에 들어가는 명령은 따로 없다. `XREADGROUP GROUP 그룹 소비자이름`으로 처음 읽는 순간 소비자가 자동으로 생긴다. 소비자 이름은 보통 호스트명이나 Pod 이름이다.
- `>`는 그룹 안에서 아직 아무도 안 받은 메시지를 달라는 뜻이다.
- 같은 그룹 안에서는 메시지 하나를 한 소비자만 받는다. 그룹이 다르면 각자 모든 메시지를 받는다(`order-team`, `email-team`).
- 받은 메시지는 `XACK` 전까지 PEL(Pending Entries List, 처리 중 목록)에 남는다.
- `XACK`는 PEL에서 그 기록만 뺀다. 메시지는 Stream에 남는다. 다른 그룹이 아직 안 읽었을 수 있기 때문이다. 메시지를 지우려면 `MAXLEN`, `XTRIM`, `XDEL`을 쓴다.
- Spring에서는 `StreamMessageListenerContainer`에 `Consumer.from("order-team", "server-1")`처럼 넘긴다. Kafka의 `group.id`와 같은 역할이다.

### 5. 처리하다 죽은 메시지 (문제로는 다루지 않음)

- `XACK` 전에 서버가 죽으면 메시지는 PEL에 남고, Redis는 자동으로 다시 보내 주지 않는다. `>`는 새 메시지만 주므로 그대로 두면 영원히 남는다.
- 같은 이름으로 재시작하면 `>` 대신 `0`으로 읽어 자기 PEL부터 다시 받는다.
- 돌아오지 않으면 다른 서버가 `XAUTOCLAIM`(6.2+)으로 오래 처리 중인 메시지의 소유권을 가져간다. 보통 스케줄러로 주기적으로 돌린다.
- ACK 직전에 죽으면 두 번 처리될 수 있으니 처리 로직을 멱등하게 만든다(예: `WHERE status = 'PENDING'`).
- 계속 실패하는 메시지는 전달 횟수(delivery count)를 보고 별도 Stream(`orders:dead`)으로 옮긴 뒤 `XACK`한다. Dead Letter Queue다.

### 6. Kafka·RabbitMQ와 비교

Streams는 Kafka의 로그와 Consumer Group 개념을 가져왔고, 메시지별 ACK는 RabbitMQ와 비슷하다.

| 특징 | 비슷한 쪽 |
|---|---|
| 메시지마다 `XACK`, 처리 중 목록(PEL) | RabbitMQ (Kafka는 offset만 commit) |
| ACK해도 메시지가 남음, 그룹마다 각자 전부 읽음 | Kafka (RabbitMQ는 ACK하면 지움) |
| 연결이 끊겨도 자동 재전송 없음 | 둘 다 아님. RabbitMQ는 자동으로 다시 큐에 넣는다 |

| | Pub/Sub | Streams | Kafka |
|---|---|---|---|
| 저장 | 안 함 | 메모리 (RDB·AOF 백업) | 디스크 |
| 놓친 메시지 | 사라짐 | 다시 읽음 | 다시 읽음 |
| 처리 확인 | 없음 | `XACK` | offset commit |
| 보관 | 없음 | 메모리만큼, 보통 `MAXLEN`으로 자름 | 설정한 기간 |
| 운영 부담 | 없음 | 없음 | 큼 |

| 상황 | 선택 |
|---|---|
| 여러 서버의 로컬 캐시 지우기, 채팅 서버 간 전달 | Pub/Sub |
| 주문 후 이메일·알림 발송, 규모가 작고 Redis가 이미 있음 | Streams |
| 하루 수천만 건, 여러 서비스 구독, 오래 보관, 재처리 | Kafka |

Streams를 쓸 때는 `MAXLEN` 없이 두면 메모리가 계속 차서 `maxmemory`·축출에 걸리고, Redis가 죽으면 AOF 설정에 따라 최근 메시지를 잃을 수 있다.

### 7. 큐가 필요할 때 Redis까지 써야 할까

Redis 큐는 서버가 여러 대이거나 재시작해도 작업이 남아 있어야 할 때 의미가 있다.

| 상황 | 적당한 선택 |
|---|---|
| 서버 1대, 재시작 때 작업이 사라져도 됨 | `@Async`, `ExecutorService` |
| 서버 1대지만 작업을 잃으면 안 됨 | DB 테이블을 큐로 쓰기 |
| 서버 여러 대, Redis가 이미 있음 | Redis Streams |
| 서버 여러 대, 대용량·여러 서비스 구독 | Kafka, RabbitMQ |

판단 기준은 Redis가 왜 이미 떠 있느냐다. 캐시 때문에 이미 운영 중이면 Streams는 추가 인프라 없이 얹을 수 있고, 큐 하나 때문에 새로 띄우는 건 과하다. 이 기준은 실무에서 흔한 판단이고 팀 상황에 따라 다를 수 있다.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
|---|---|
| `SUBSCRIBE news`를 하려면 `news` key를 미리 만들어야 하나 | 채널은 key가 아니라서 만들 필요가 없다. 구독자 목록에 연결을 추가할 뿐이다. |
| Pub/Sub은 단순한 구독 시스템이고 WebSocket과 비슷한가 | 연결된 상대에게 바로 밀어준다는 점은 같다. WebSocket은 브라우저↔서버, Pub/Sub은 서버↔서버이고 실무에서는 같이 쓴다. |
| Streams 설명이 무슨 말인지 모르겠다 | `List<Map>`에 add만 하고 읽어도 지우지 않는 것, 단톡방 대화 기록으로 이해했다. |
| `XADD` 뒤에는 전부 입력인가 | 맞다. key, ID(`*`), field value 쌍 순서이고, 길이 제한 옵션은 key와 `*` 사이에 온다. |
| Stream은 메시지를 저장해서 key가 있는 건가 | 맞다. 저장하는 자료구조라 key가 있고, Pub/Sub은 저장하지 않아 채널 이름만 쓴다. |
| Kafka를 보는 듯하다 / RabbitMQ에 가까운 느낌도 든다 | 둘 다 맞다. 로그와 Consumer Group은 Kafka, 메시지별 ACK와 PEL은 RabbitMQ와 비슷하다. 자동 재전송이 없다는 점은 둘과 다르다. |
| 그룹을 나누고 들어가는 건 어떻게 하나 | 그룹은 `XGROUP CREATE`로 한 번 만들고, `XREADGROUP`으로 읽으면 소비자가 자동으로 들어간다. |
| `XACK`하면 메시지가 지워지나 | 지워지지 않는다. PEL 기록만 빠진다. 지우는 건 `MAXLEN`, `XTRIM`, `XDEL`이다. |
| 서버가 여러 대라는 가정이 있어야 하는 것 아닌가, Redis를 이렇게까지 쓰는 게 맞나 | 서버가 여러 대이거나 작업을 잃으면 안 될 때 의미가 있다. Redis가 이미 떠 있는 이유를 먼저 보면 판단이 쉽다. |
| 명령어는 못 외우겠다 | 쌓기 `XADD`, 나눠 받기 `XREADGROUP`, 완료 `XACK` 흐름만 잡으면 된다. |

### 확인 문제와 내 답

이번 주제는 사용자 선택으로 확인 문제 없이 학습만 했다. PEL 복구(`XAUTOCLAIM`, Dead Letter Queue)는 너무 복잡해서 문제 범위에서 빼기로 했다.

## 예제와 확인 결과

- 이 문서의 명령, ID, 숫자는 모두 설명용이다. 실제로 실행한 결과는 아니다.
- Redis 8.2부터 ACK와 삭제를 한 번에 하는 `XACKDEL` 같은 명령이 있다고 들었지만 공식 문서로 확인하지 않았다.

## 남은 질문

- Redis가 죽으면 AOF `appendfsync` 설정에 따라 Streams 메시지를 얼마나 잃을까? (7번 주제)
- Redis Cluster에서 Stream은 key 하나라 한 노드에 몰리는데, 처리량을 늘리려면 Stream을 여러 개로 나눠야 할까? (9번 주제)
- Pub/Sub은 Cluster에서 모든 노드로 퍼지는데, Redis 7의 Sharded Pub/Sub(`SPUBLISH`)은 무엇이 다를까?
- 6.2 이전 버전에서는 `XPENDING` + `XCLAIM`으로 어떻게 재처리했을까?

## 참고 자료

- [Redis — Pub/Sub](https://redis.io/docs/latest/develop/interact/pubsub/)
- [Redis — Streams](https://redis.io/docs/latest/develop/data-types/streams/)
- [Spring Data Redis — Redis Streams](https://docs.spring.io/spring-data/redis/reference/redis/redis-streams.html)
- 이전 노트: [여러 요청이 동시에 오면?](atomicity-and-locks.md) — 멱등 처리를 위한 DB 조건

## 정리 이력

- 2026-12-08: Claude와의 학습 대화를 바탕으로 정리했다. 확인 문제는 풀지 않았다. 예시는 설명용으로 작성했다.
