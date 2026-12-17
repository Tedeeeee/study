# 서버가 죽으면?

[목차](README.md) · [이전: 꺼지면 데이터는 어떻게 될까?](persistence.md) · [다음: 데이터가 서버 한 대를 넘으면?](cluster.md)

## 다루는 범위

Redis가 있는 컴퓨터 자체가 망가졌을 때를 대비하는 복제(replication)와, master가 죽으면 자동으로 replica를 올려 주는 Sentinel을 정리한다. 전체 복사·명령 전달·부분 복사, 비동기 복제와 `WAIT`·`min-replicas-to-write`, failover, Sentinel의 역할과 투표, split-brain까지 연결한다. 이 문서에서 "컴퓨터"는 물리 머신, "Redis"와 "Sentinel"은 그 위에 뜬 프로세스를 말한다.

## 시작한 질문

RDB와 AOF가 있는데도 컴퓨터가 통째로 망가지면 어떻게 될까? master가 죽으면 누가, 어떻게 대신할까?

## 내가 이해한 내용

### 1. 왜 컴퓨터를 여러 대 두나

| 상황 | RDB·AOF 파일 | 남는 문제 |
|---|---|---|
| Redis 프로세스만 꺼짐 | 그대로 있다 | 다시 켜서 복구하는 동안 멈춘다 |
| 컴퓨터가 꺼졌지만 디스크는 멀쩡함 | 그대로 있다 | 컴퓨터가 살아날 때까지 못 쓴다 |
| 컴퓨터 디스크가 고장 남 | 같이 사라진다 | 데이터를 못 살린다 |

RDB·AOF는 내 노트북에 저장하는 것, 복제는 다른 사람 노트북에도 실시간으로 복사해 두는 것이다. 복제는 데이터를 지키고, 멈추는 시간도 줄인다.

### 2. master와 replica

| 역할 | 하는 일 |
|---|---|
| master | 원본. 앱의 쓰기를 받는다. 하나뿐이다 |
| replica | master를 따라 복사한다. 기본은 읽기만 받는다(`replica-read-only yes`). 여러 대일 수 있다 |

```
REPLICAOF 10.0.0.1 6379     # replica 쪽에서 한 줄. master 쪽은 설정할 게 없다
```

- 실제로 쓸 때는 master와 replica를 다른 컴퓨터에 둔다. 한 컴퓨터에 포트만 다르게 띄우면 그 컴퓨터가 망가질 때 같이 죽는다. 더 떨어뜨리면 다른 랙, 다른 가용 영역(AZ)에 둔다.
- replica의 데이터는 앱이 직접 쓰는 게 아니라 master가 처리한 쓰기 명령을 전달받아 그대로 실행한 결과다.

### 3. 처음 연결할 때: 전체 복사(full sync)

1. replica가 `REPLICAOF`로 연결하고 처음부터 달라고 요청한다.
2. master가 `fork()`해서 RDB 스냅샷을 만든다(7장의 fork와 Copy-on-Write).
3. 만드는 동안 들어온 쓰기 명령은 따로 모아 둔다.
4. RDB를 보내면 replica는 기존 데이터를 지우고 올린다.
5. 모아 둔 명령을 보내면 replica가 실행해서 따라잡는다.

- RDB는 처음 전체 복사할 때만 쓴다. 평소에는 명령을 보낸다.
- Redis 7부터는 기본(`repl-diskless-sync yes`)으로 RDB를 디스크에 쓰지 않고 바로 네트워크로 흘려보낸다.
- 데이터가 10GB면 10GB를 보내서 비싸다.

### 4. 평소: 쓰기 명령 전달

master가 쓰기 명령을 실행할 때마다 같은 명령을 replica들에게 보낸다. 읽기 명령은 보내지 않는다.

- replica마다 연결이 따로 있고 모두 같은 명령을 받는다. replica가 많으면 master 부담이 늘어서 replica 밑에 replica를 달기도 한다.
- AOF가 명령을 파일에 덧붙인다면, 복제는 명령을 네트워크로 다른 컴퓨터에 보낸다.
- master가 밀어 보내는 push 방식이다. Kafka consumer처럼 가져가는 pull이 아니다. RabbitMQ처럼 push지만, 나눠 주지 않고 모두에게 같은 걸 보낸다는 점은 Pub/Sub에 가깝다.

### 5. 잠깐 끊겼다 다시 붙을 때: 부분 복사(partial sync)

| 무엇 | 누가 | 뜻 |
|---|---|---|
| offset | master, replica 둘 다 | 지금까지 주고받은 명령이 몇 바이트째인지 |
| replication backlog | master | 최근에 보낸 쓰기 명령을 담아 두는 메모리 공간. 기본 1MB(`repl-backlog-size`) |

- 다시 붙으면 replica가 "offset 5000까지 받았어"라고 말하고, master는 backlog에서 그 뒤만 보낸다.
- backlog는 master에 하나만 두고 모든 replica가 같이 쓴다. 평소 통로가 아니라 끊겼을 때를 대비한 최근 기록이다.
- 빠진 부분이 이미 밀려났으면 전체 복사를 다시 한다. 그래서 "초당 쓰기량 × 끊길 수 있는 시간"만큼 넉넉히 키운다(예: 초당 1MB, 60초면 60MB 이상).

### 6. 복제는 비동기

```
1. 앱 → master: SET price 2000
2. master 실행 → 앱에 OK       ← 앱은 여기서 저장 끝났다고 생각한다
3. master → replica: SET price 2000   ← 그다음에 보낸다
```

- 기다리지 않는 이유는 속도다.
- 2와 3 사이에 master 컴퓨터가 죽으면 그 쓰기는 replica에 없다. replica가 새 master가 되면 사라진다.
- 쓰기 직후 replica에서 읽으면 옛날 값이 보일 수 있다(복제 지연).

### 7. 확인이 필요할 때: `WAIT`와 `min-replicas-to-write`

replica는 1초마다 master에게 "offset 몇까지 받았어"라고 ACK를 보낸다. 이 주기는 정해져 있다.

| | `WAIT 1 100` | `min-replicas-to-write 1` + `min-replicas-max-lag 10` |
|---|---|---|
| 어디서 정하나 | 명령에 직접 | master `redis.conf` (기본 꺼짐) |
| 확인하는 것 | 이번 쓰기를 replica 1대 이상이 받았나 | 최근 10초 안에 ACK를 보낸 replica가 1대 이상 있나 |
| 쓰기마다 기다리나 | 최대 100ms 기다린다 | 안 기다린다. 출석부만 본다 |
| 조건을 못 채우면 | 받은 replica 수(예: 0)를 돌려준다. `SET`은 취소되지 않는다 | 쓰기를 거부한다(`NOREPLICAS`) |
| 용도 | 중요한 쓰기 뒤에 골라서 붙인다 | 고립된 master가 혼자 쓰기를 받는 것을 막는다 |

- `WAIT`는 전달을 시키는 명령이 아니다. 전달은 원래 하고, 받았는지 확인하려고 그 앱 연결만 기다린다.
- `min-replicas-to-write`를 쓰면 replica가 다 죽거나 느려질 때 master 쓰기가 멈출 수 있다. 그래서 replica를 요구 수보다 여유 있게 둔다.
- `WAIT`도 replica 메모리에 도착했다는 뜻일 뿐이다. 결제처럼 절대 잃으면 안 되는 데이터는 DB에 둔다.

Kafka와 비교하면 다음과 같다.

| Kafka | Redis |
|---|---|
| `acks=1` | 기본 동작 |
| `acks=all` | `WAIT` (Redis는 쓰기마다 직접 붙여야 한다) |
| `min.insync.replicas` | `min-replicas-to-write` (Redis는 이번 쓰기를 받았는지가 아니라 최근 ACK만 본다) |

### 8. master 컴퓨터가 죽으면: failover

복제만 해 두면 데이터는 남지만 자동으로 이어받지 않는다. replica는 다시 연결만 시도하고, 여전히 쓰기를 거부한다.

failover는 죽은 master 대신 replica 하나를 새 master로 바꿔 끼우는 작업이다.

1. replica 하나를 골라 `REPLICAOF NO ONE`으로 승격(promote)한다.
2. 나머지 replica가 `REPLICAOF <새 master>`로 따라가게 한다.
3. 앱이 새 master 주소를 알게 한다.

- 데이터는 복제로 넘어오지만 설정(`maxmemory`, 축출 정책, RDB·AOF, 비밀번호)은 넘어오지 않는다. replica도 언젠가 master가 될 수 있으니 같은 설정 파일로 띄우고 `replicaof` 한 줄만 더한다.
- 앱은 지금 누가 master인지 알아야 한다. 설정 파일에 적거나, 앞에 고정 주소(DNS, 가상 IP, 프록시)를 두거나, Sentinel에게 묻는다.

### 9. Sentinel

Sentinel은 Redis와 별개의 프로세스(`redis-sentinel`)다.

| 하는 일 | 내용 |
|---|---|
| 감시 | master와 replica에 `PING`을 보낸다 |
| 자동 failover | master가 죽었다고 판단하면 8번 작업을 대신한다 |
| 주소 알려 주기 | 앱이 "master 누구야?"라고 물으면 알려 준다 |

- gateway처럼 앞단에서 요청을 중계하지 않는다. 옆에서 지켜보는 전화번호 안내, 또는 Eureka 같은 서비스 디스커버리에 가깝다.
- 앱은 처음 뜰 때 한 번 묻고, 받은 주소로 연결을 열어 둔 채 `GET`, `SET`을 master에 직접 보낸다.
- 다시 묻는 건 앱을 재시작할 때, master가 바뀌었을 때다. 클라이언트는 Sentinel의 Pub/Sub 채널 `+switch-master`를 구독하거나, 연결이 끊긴 걸 보고 다시 묻는다.
- 그래서 Sentinel이 꺼져도 이미 연결된 앱은 계속 동작한다. 그 사이 master까지 죽으면 failover를 못 하고, 새로 뜨는 앱은 주소를 못 받는다.
- failover 도중에 물으면 아직 옛 master 주소를 알려 주므로, 기본 설정이면 30초 남짓은 쓰기가 실패한다. 앱에 재시도를 둔다.
- Spring Boot는 `spring.data.redis.sentinel.master`, `spring.data.redis.sentinel.nodes`를 적으면 Lettuce가 처리한다.
- Kafka에 비유하면 broker가 Redis, ZooKeeper·KRaft 컨트롤러가 Sentinel이다. 일하는 쪽은 데이터만 다루고, 머리끼리 투표하고 누가 대장인지 관리한다.

### 10. Sentinel은 왜 3대, 투표는 어떻게

Sentinel 하나만 두면 오판(Sentinel 쪽 네트워크만 끊김)과 Sentinel 자체의 죽음을 막을 수 없다. 그래서 서로 다른 컴퓨터 3곳에 두고 투표한다. 가벼워서 보통 Redis 컴퓨터에 같이 띄운다.

| 컴퓨터 | Redis | Sentinel |
|---|---|---|
| 컴퓨터 1 | Redis-1 (master) | Sentinel-1 |
| 컴퓨터 2 | Redis-2 (replica) | Sentinel-2 |
| 컴퓨터 3 | Redis-3 (replica) | Sentinel-3 |

같은 컴퓨터에 있어도 서로 독립적이다. Sentinel-1이 Redis-1 전담인 게 아니라 모든 Sentinel이 모든 Redis를 감시한다.

```
sentinel monitor mymaster 10.0.0.1 6379 2     # 마지막 2가 quorum
```

투표는 두 번이다.

1. **master가 죽었나 (quorum)**: Sentinel-2가 30초(`down-after-milliseconds`) 동안 응답을 못 받으면 혼자 의심한다(SDOWN). 다른 Sentinel에게 묻고 quorum 2를 채우면 확정한다(ODOWN).
2. **failover 작업 담당 (과반)**: Sentinel-2가 "나 뽑아 줘"라고 요청한다. 한 회차(epoch)에 한 번만 표를 줄 수 있고, 전체 Sentinel의 과반 표를 받아야 담당이 된다. 1:1로 갈리면 다음 회차에 다시 한다.

새 master는 투표로 정하지 않는다. 권한을 받은 담당 Sentinel 혼자 고른다. 여럿이 동시에 고르면 서로 다른 replica를 올릴 수 있어서 먼저 한 명에게 권한을 몰아준다.

| Sentinel 수 | 과반 | 몇 대까지 죽어도 되나 |
|---|---|---|
| 2 | 2 | 0 |
| 3 | 2 | 1 |
| 5 | 3 | 2 |

- quorum만 낮춰서는 안 된다. 담당을 뽑는 과반 투표는 quorum과 상관없이 전체 수 기준이다.
- 2대 구성이면 세 번째 Sentinel을 앱 컴퓨터 같은 다른 컴퓨터에 띄운다.
- Kafka도 KRaft 컨트롤러·ZooKeeper는 과반 투표 때문에 3대, 토픽 `replication.factor=3`은 복사본 수 때문에 3이다.
- ElastiCache 같은 관리형 서비스를 쓰면 이 구성을 직접 하지 않는다.

### 11. 어떤 replica를 고르나, 옛 master는

담당 Sentinel의 선택 순서:

1. master와 너무 오래 끊겨 있던 replica는 뺀다.
2. `replica-priority`가 낮은 것 (기본 100, 0이면 절대 안 올림).
3. offset이 큰 것, 즉 가장 최신인 것.
4. run ID가 사전순으로 앞선 것.

옛 master가 다시 켜지면 자기가 master인 줄 안다. Sentinel들은 epoch가 큰 정보를 최신으로 믿으므로 금방 새 상태를 공유하고, 살아 있는 Sentinel 누구든 옛 master에 `REPLICAOF <새 master>`를 보낸다. 옛 master는 replica가 되어 덮이고, 죽기 직전 못 넘긴 쓰기는 이때 사라진다.

### 12. split-brain

컴퓨터가 아니라 네트워크만 갈라지는 경우다.

1. 컴퓨터 1이 나머지와 끊긴다. Redis-1은 살아 있고, 컴퓨터 1과 연결된 앱은 계속 쓰기를 보낸다.
2. Sentinel-2, 3이 투표해서 Redis-3을 새 master로 올린다. Sentinel-1은 혼자라 아무것도 못 한다.
3. master가 둘이 된다. 네트워크가 복구되면 Redis-1은 replica로 내려가고, 끊긴 동안 받은 쓰기를 전부 잃는다.

`min-replicas-to-write 1` + `min-replicas-max-lag 10`이면, 고립된 Redis-1은 replica ACK가 10초 넘게 안 와서 스스로 쓰기를 거부한다.

- master가 둘이 되는 것 자체는 막지 못한다. 옛 master의 쓰기만 막아서 잃는 양을 약 10초치로 줄인다.
- 읽기는 계속 받으므로 잠깐 옛날 값이 보일 수 있다. 읽은 값으로 쓰기를 판단하는 곳은 5장처럼 쓰기 쪽에서 한 번 더 확인한다.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
|---|---|
| Redis만 꺼지면 상관없고, 컴퓨터에 문제가 생기면 RDB·AOF 전부 문제다 | 컴퓨터가 망가지면 파일까지 못 믿는 건 맞다. Redis만 꺼져도 켜지는 동안은 멈춘다. |
| 표의 "데이터"는 뭔가 | replica는 앱이 직접 쓰는 게 아니라 master가 보낸 쓰기 명령을 실행해서 데이터를 얻는다. |
| master와 replica는 다른 컴퓨터여야 하나 | 실무에서는 그렇다. "서버" 대신 "컴퓨터"라고 하니 이해가 쉬웠다. |
| replica는 복제할 때 RDB를 쓰나 | 처음 전체 복사할 때만 쓴다. 평소에는 쓰기 명령을 보낸다. |
| replica가 2개면 두 곳에 같은 명령을 보내나 | 맞다. replica마다 연결이 따로 있고 같은 명령을 받는다. |
| 부분 복사면 replica를 위한 저장소가 필요한 것 아닌가 | 맞다. master 메모리의 replication backlog다. replica마다가 아니라 하나를 같이 쓴다. |
| master는 요청을 적어 두고 replica가 offset으로 긁어가나 | 적는 건 쓰기 명령뿐이고, 평소에는 master가 밀어 보낸다. backlog는 다시 연결될 때만 쓴다. |
| Kafka consumer처럼 긁어가는 게 아니라 밀려 들어오는 것 / RabbitMQ 받는 쪽 같다 | push인 건 RabbitMQ와 같다. 모두에게 같은 걸 보낸다는 점은 Pub/Sub에 가깝다. |
| replica가 받았다는 확인은 굳이 필요 없다 | 기본은 안 기다리지만, 잃을 걸 감수하는 선택이다. 필요하면 `WAIT`를 쓴다. |
| ack와 비슷하고 확인은 할 수 있다 | 맞다. replica는 1초마다 ACK를 보내고, `WAIT`가 그걸 이용한다. |
| `min-replicas-to-write`면 replica 상태가 master에 영향을 준다 | 맞다. replica가 다 죽으면 master 쓰기가 멈춘다. 그래서 replica를 여유 있게 둔다. |
| Kafka에도 비슷한 ack 설정이 있었다 | `acks`와 `min.insync.replicas`다. Kafka가 더 엄격하다. |
| `WAIT` 100ms 안에 응답이 없으면 멈추나 | 넘긴다. 받은 replica 수를 돌려주고 쓰기는 취소되지 않는다. |
| replica를 master로 승격하면 master 속성을 다 알아야 하나 | 데이터는 이미 있고, 설정은 처음부터 똑같이 맞춰 둔다. |
| 앱은 모든 Redis 주소를 알아야 하나, master 위치를 어떻게 아나 | Sentinel 주소만 알고, Sentinel에게 묻는다. |
| 중계하는 애가 있구나 / gateway처럼 앞단에 있나 | 중계하지 않는다. 주소만 알려 주고 요청은 master로 직접 간다. |
| Sentinel 컴퓨터를 또 둬서 4대, 6대가 필요한가 | Sentinel은 가벼워서 Redis 컴퓨터에 같이 띄운다. 보통 컴퓨터 3대면 된다. |
| Kafka의 머리 같은 것 / KRaft처럼 머리끼리 투표하고 broker는 일만 한다 | 맞다. Sentinel끼리 의논하고 Redis는 따르기만 한다. |
| S1, S2, S3는 뭔가, master는 그중 하나 아닌가 | S는 Sentinel 프로세스, master는 Redis 프로세스다. 같은 컴퓨터에 있을 뿐 다른 프로그램이다. |
| failover가 무슨 작업인가 | 죽은 master 대신 replica를 새 master로 바꿔 끼우는 작업이다. |
| 권한을 정하는 단계와 master를 정하는 단계가 나뉘나 | 맞다. 담당은 과반 투표, 새 master는 담당 혼자 고른다. |
| 옛 master가 켜지면 같은 컴퓨터의 Sentinel이 알려 주나 | 살아 있는 Sentinel 누구든 알려 준다. 같이 있지만 독립적인 존재다. |
| `min-replicas-to-write`는 네트워크 오류를 막는 데 쓰인다 | 네트워크 오류가 아니라, 고립된 옛 master가 쓰기를 받아 나중에 잃는 걸 줄인다. |
| 이 설정이면 쓰기마다 replica 응답을 받아야 하나 | 아니다. 출석부(최근 ACK)만 본다. 쓰기마다 확인은 `WAIT`다. |
| 이게 어떻게 master 2개를 막나 | 못 막는다. 옛 master의 쓰기만 막는다. (설명에서 "막는 방법"이라고 써서 헷갈리게 했다) |
| 읽기는 똑같고 중요한 건 쓰기다 | 맞다. 다만 읽은 값으로 쓰기를 판단하는 곳은 조심한다. |
| `WAIT`가 replica에 전달하려고 기다리나 | 전달은 원래 한다. `WAIT`는 받았는지 확인하려고 앱이 기다린다. |
| 100ms는 어디서 설정하나 | 설정 파일이 아니라 명령에 직접 적는다. |
| `min-replicas-to-write`는 생존 신고 주기인가 | 아니다. 신고는 1초마다 고정이고, 이 설정은 몇 대가 몇 초 안에 신고해야 하는지다. |
| Sentinel이 죽었으면 어떻게 주소를 알려 주나 | 묻는 건 처음 한 번이다. 이미 받은 주소로 연결을 열어 두고 쓴다. |
| master가 바뀐 걸 앱이 어떻게 아나 | `+switch-master` 구독, 또는 연결이 끊긴 걸 보고 다시 묻는다. 투표 중에 물으면 옛 주소가 와서 그동안은 실패한다. |
| 그래서 최소 3대 / Kafka도 그래서 3대 | 과반 때문이다. Kafka 토픽 복제 3은 복사본 수 때문이다. |

### 확인 문제와 내 답

이번 주제는 5지선다와 서술형을 섞어서 풀었다.

| 문제 | 내 답의 요지 | 결과 |
|---|---|---|
| 1. (5지선다) OK 직후 master가 꺼지고 failover, `order:1`은? | 1. OK를 받았으니 replica에도 반드시 있다 | 오답. 비동기라 넘어가기 전에 꺼지면 새 master에 없다(2번). |
| 2. (서술형) 결제 OK 직후 failover, 결제 완료가 안 보임 | 넘기기 전에 꺼져서 새 master에 없다 / `WAIT`와 write 설정으로 생존 신고를 받는다 | 1번 정답, 2번 부분 정답. 이번 쓰기 확인은 `WAIT`, 생존 신고는 `min-replicas-to-write`로 다르다. 결제는 DB에 둔다는 점이 빠졌다. |
| 3. (5지선다) `WAIT`와 `min-replicas-to-write` 중 옳은 것 | 4. 고립된 옛 master는 10초쯤 뒤 쓰기를 거부한다 | 정답 |
| 4. (서술형) 컴퓨터 2대, Sentinel 2개 | 혼자 남아 과반을 못 받는다 / quorum을 1로 / master가 바뀌면 거기서 진행 | 1번 정답. 2번 오답: 과반 투표가 남아서 Sentinel을 3개로 늘려야 한다(문제를 "어떻게 바꾸면"으로 써서 설정 변경으로 읽히게 한 출제 실수). 3번 오답: Sentinel이 죽은 상황인데 master가 죽은 것으로 읽었다. |
| 5. (5지선다) master 컴퓨터가 꺼져도 failover되는 Sentinel 배치 | 3. 컴퓨터 3대에 하나씩 | 정답. 다만 4·5번 보기도 조건상 동작해서 출제 실수였다. "어느 컴퓨터 하나가 꺼져도"라고 물었어야 했다. |
| 6. (서술형) Sentinel 3개만 모두 꺼짐 | 1. master가 누군지 몰라서 작동 안 한다 / 2. failover를 못 해서 먹통 | 1번 오답: 이미 받은 주소로 직접 요청하니 정상 동작. 2번 정답. |
| 7. (5지선다) 재시험: Sentinel만 모두 꺼진 뒤 | 2. 받아 둔 주소로 직접 요청해서 계속 성공 | 정답 |

## 예제와 확인 결과

- 이 문서의 주소, 시간, 숫자는 모두 설명용이다. 실제로 실행한 결과는 아니다.
- Spring에서 `WAIT`를 보내는 방법(Lettuce 직접 호출, Redisson `BatchOptions.syncSlaves`)과 클라이언트가 master 변경을 알아채는 세부 방식은 확인하지 않은 일반적인 동작이다.
- ElastiCache 같은 관리형 서비스의 failover 방식은 확인하지 않았다.

## 남은 질문

- replica에서 읽기를 분산할 때 Lettuce `ReadFrom` 설정은 어떻게 하고, 복제 지연을 어떻게 다룰까?
- `repl-ping-replica-period`(master → replica 핑)와 replica의 1초 ACK는 어떻게 다를까?
- Sentinel 대신 앞에 프록시(HAProxy 등)나 가상 IP를 두는 구성은 언제 쓸까?
- Sentinel 구성은 쓰기가 master 한 대에 몰리는데, 쓰기와 데이터 크기를 나누려면? (9번 주제 Cluster)

## 참고 자료

- [Redis — Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/)
- [Redis — High availability with Redis Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/)
- [Redis — WAIT](https://redis.io/docs/latest/commands/wait/)
- [Spring Data Redis — Redis Sentinel Support](https://docs.spring.io/spring-data/redis/reference/redis/connection-modes.html)
- 이전 노트: [꺼지면 데이터는 어떻게 될까?](persistence.md) — fork, RDB, AOF

## 정리 이력

- 2026-12-17: Claude와의 학습 대화와 확인 문제(5지선다·서술형)를 바탕으로 정리했다. 예시는 설명용으로 작성했다.
