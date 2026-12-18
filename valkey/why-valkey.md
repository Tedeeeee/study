# Valkey는 왜 생겼을까?

[목차](README.md) · [다음: Redis와 무엇이 같을까?](redis-compatibility.md)

## 다루는 범위

Redis가 2024년에 라이선스를 바꾼 이유와, 그 직전 버전에서 Valkey가 갈라져 나온 과정을 정리한다. Valkey를 누가 어떻게 만드는지, 버전이 어떻게 이어졌는지, 지금 어디서 쓰이는지까지 연결한다.

## 시작한 질문

Redis를 잘 쓰고 있었는데 왜 Valkey라는 게 따로 생겼을까? 누가 만들고, 어디서 쓰고 있을까?

## 내가 이해한 내용

### 1. Redis 라이선스 변경과 포크

| 시점 | 일어난 일 |
|---|---|
| 2024년 3월 20일 | Redis Inc.가 Redis 7.4부터 BSD에서 RSALv2·SSPLv1로 바꾼다고 발표 |
| 2024년 3월 28일 | Linux Foundation이 Valkey 발표. 바꾸기 전 마지막 버전인 Redis 7.2.4에서 이어 만들고 BSD 3-Clause 유지 |
| 2025년 5월 | Redis 8부터 AGPLv3를 선택지로 추가. RSALv2·SSPLv1·AGPLv3 세 가지 중 고르는 방식 |

| 라이선스 | 쉽게 말하면 |
|---|---|
| BSD 3-Clause (원래 Redis, Valkey) | 가져다 쓰고, 고치고, 팔아도 된다. 출처만 남기면 된다 |
| RSALv2·SSPLv1 (Redis 7.4~) | 내 서비스 안에서 쓰는 건 괜찮지만, Redis 자체를 클라우드 서비스로 팔기는 막히거나 조건이 까다롭다 |

- Redis Inc.가 밝힌 이유는, 클라우드 회사가 Redis를 관리형 서비스로 팔아 큰돈을 벌면서 개발에는 그만큼 기여하지 않는다는 것이다. Redis Inc.도 Redis Cloud를 파는 회사라 경쟁 구조였다.
- 클라우드 회사들은 자기들도 기여해 왔다고 반박했고, Valkey 초기 개발자 중에는 원래 Redis에 기여하던 사람이 많았다. 양쪽 입장이 갈린다.
- BSD에서는 가져다 팔아도 합법이었다. 법적인 문제가 아니라 사업상 불만이었고, 그래서 앞으로 나올 버전부터 막았다. 이미 BSD로 나온 7.2.4까지는 되돌릴 수 없어서 Valkey가 이어 만들 수 있었다.
- 회사 서비스 안에서 캐시로 쓰는 입장에서는 7.4 이후 Redis도 당장 못 쓰는 건 아니다. 크게 바뀐 건 클라우드 서비스 쪽이다.

### 2. 누가, 어떻게 만드나

| | Redis | Valkey |
|---|---|---|
| 주인 | Redis Inc. | 특정 회사 소유가 아님. Linux Foundation이 관리 |
| 방향을 정하는 곳 | Redis Inc. | 여러 회사 출신 메인테이너의 기술 운영 위원회(TSC) |
| 라이선스 변경 | 회사가 결정하면 바뀐다 | 한 회사 마음대로 못 바꾼다 |

참여한 곳은 AWS, Google, Oracle, Ericsson, Snap 등이다.

| Valkey 버전 | 시기 | 한 줄 요약 |
|---|---|---|
| 7.2.x | 2024년 4월 | Redis 7.2.4를 이름만 바꿔 이어 받음 |
| 8.0 | 2024년 9월 | I/O 스레드 재작성으로 처리량 향상 |
| 8.1 | 2025년 | 새 해시 테이블로 메모리 절약 |
| 9.0 | 2025년 가을 | Hash 필드 만료, `DELIFEQ`, atomic slot migration, cluster에서 여러 DB |

Valkey는 7.4를 건너뛰고 8.0으로 갔다. Valkey 8.0과 Redis 8.0은 숫자만 같고 내용이 다른 별개의 버전이다. 갈라진 뒤로 같은 이름의 명령도 한쪽에만 있거나 동작이 다를 수 있다.

### 3. 지금 어디서 쓰이나

| 곳 | 내용 |
|---|---|
| AWS ElastiCache for Valkey | 2024년 10월 출시. 노드 방식은 다른 엔진보다 20%, Serverless는 Redis OSS보다 33% 싸다고 AWS가 발표. Redis Inc.는 전체 비용 차이는 크지 않다고 반박 |
| Google Cloud Memorystore for Valkey | Google의 관리형 Valkey |
| Linux 배포판 | Fedora가 Redis를 Valkey로 바꾸는 안을 냈고, `valkey-compat-redis`로 넘기는 방법을 안내 |

- AWS는 라이선스 변경 전 BSD Redis를 무료로 가져다 ElastiCache로 팔았다. 7.4 이후 새 Redis를 팔려면 Redis Inc.와 조건을 맞춰야 해서, 대신 갈라진 Valkey로 옮겼다.
- Redis 8의 AGPL 추가는 이 흐름에 대한 대응이라는 해석이 많지만, Redis Inc.가 공식으로 밝힌 이유는 아니다.
- 직접 Redis를 설치해 쓰던 회사는 그대로 써도 되지만, 클라우드 관리형이나 배포판 패키지를 쓰는 쪽은 자연스럽게 Valkey로 넘어가는 흐름이다.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
|---|---|
| 회사들이 오픈소스를 입맛대로 바꿔 써서 짜증이 났다 | 고쳐 쓰는 것보다 관리형 서비스로 팔아 돈을 버는 게 핵심이었다. |
| 오픈소스라 이 소스로 사업화한 게 법적으로 문제가 되지 않았다 | 맞다. BSD라 합법이었고, 사업상 불만이라 다음 버전부터 라이선스를 바꿨다. |
| Redis가 돈 받고 팔았는데 그새 Valkey로 옮겨 갔나 | 결국 같은 얘기다. Redis Inc.는 계약하라고 막았고, AWS는 계약 대신 갈라진 Valkey를 택했다. |

### 확인 문제와 내 답

이번 주제는 사용자 선택으로 확인 문제 없이 학습만 했다.

## 예제와 확인 결과

- 날짜와 라이선스, ElastiCache 할인율은 아래 출처로 확인했다.
- 8.1·9.0의 정확한 출시 달, TSC 참여 회사 목록, Fedora가 어느 버전부터 완전히 바꿨는지는 확인하지 못했다.

## 남은 질문

- Redis 8의 AGPLv3를 고르면, 회사 서비스에서 쓸 때 어떤 의무가 생길까?
- Valkey와 Redis가 계속 갈라지면, 클라이언트 라이브러리는 둘을 어떻게 같이 지원할까? (2장)

## 참고 자료

- [Valkey documentation: History](https://valkey.io/topics/history/)
- [Linux Foundation forks the open source Redis as Valkey (The New Stack)](https://thenewstack.io/linux-foundation-forks-the-open-source-redis-as-valkey/?p=22737478)
- [Redis 'returns' to open source with AGPL license (The Register)](https://www.theregister.com/2025/05/01/redis_returns_to_open_source/)
- [Redis AGPL license (InfoQ)](https://www.infoq.com/news/2025/05/redis-agpl-license)
- [Valkey 8.0 Released (Phoronix)](https://phoronix.com/news/Valkey-8.0-Released)
- [Valkey 8.1 GA (valkey.io)](https://valkey.io/blog/valkey-8-1-0-ga/)
- [Fork yeah: Valkey 9 (The Register)](https://www.theregister.com/2025/09/29/valkey_9/)
- [Announcing Amazon ElastiCache for Valkey (AWS)](https://aws.amazon.com/about-aws/whats-new/2024/10/amazon-elasticache-valkey)
- [Amazon ElastiCache pricing (AWS)](https://aws.amazon.com/elasticache/pricing/)
- [Redis vs ElastiCache (Redis)](https://redis.io/blog/redis-vs-elasticache-which-is-more-cost-effective/)
- [Fedora Wiki: Replace Redis With Valkey](https://fedoraproject.org/wiki/Changes/Replace_Redis_With_Valkey)
- [How to move from Redis to Valkey (Fedora Magazine)](https://fedoramagazine.org/how-to-move-from-redis-to-valkey/)

## 정리 이력

- 2026-12-17: Claude와의 학습 대화를 바탕으로 정리했다. 확인 문제는 풀지 않았다.
