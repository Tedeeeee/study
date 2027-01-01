# System Design

[전체 목차](../README.md)

서버 1대에서 대규모 트래픽까지 확장하는 시스템 설계 원리와 실전 아키텍처를 정리한다.

## 참고 자료

- [Designed to Scale (System Design — an interactive course)](https://designed-to-scale.vercel.app/?lang=ko) (Dilum Sanjaya, 한국어 지원)
  - 로드밸런싱, 캐싱, 샤딩, 합의(Consensus), 메시지 큐, 분산 트랜잭션부터 전체 시스템 설계까지 총 9개 챕터·39개 레슨을 단계별 애니메이션 다이어그램으로 직접 넘겨 보며 학습할 수 있는 인터랙티브 코스다.
  - **활용 방법**: 시스템 디자인 주제를 새로 공부하거나 기존 단원([Network](../network/), [Database](../database/), [Redis](../redis/), [Kafka](../kafka/), [Observability](../observability/))과 연결되는 아키텍처 흐름이 궁금할 때 해당 챕터 시뮬레이션을 함께 확인한다.

### Designed to Scale 9개 챕터 지도

| 챕터 | 주요 주제 | 연관 폴더 |
| --- | --- | --- |
| 01. Foundations | 요청 수명주기, Latency & Throughput, 개략적 수치 계산(Napkin Math) | [Network](../network/), [Spring](../spring/) |
| 02. Scaling | 수직/수평 확장, 로드밸런싱, Stateless, 캐싱, CDN | [Redis](../redis/) |
| 03. Data & Storage | SQL vs NoSQL, 인덱스, 스토리지 엔진, 복제·샤딩, Consistent Hashing, Unique ID, CAP·합의, 트랜잭션, 파일/미디어 | [Database](../database/), [Redis](../redis/) |
| 04. Communication | REST·RPC·GraphQL, 메시지 큐, Pub/Sub, 실시간 업데이트 | [Kafka](../kafka/), [Network](../network/) |
| 05. Reliability | 이중화·페일오버, Rate Limiting, 타임아웃·재시도, 관측성 | [Observability](../observability/) |
| 06. Architecture | 모놀리스 vs MSA, 서비스 디스커버리, Saga·분산 트랜잭션, 배치/스트림 처리 | — |
| 07. Security | 인증(Authentication), 인가(Authorization), 암호화·시크릿 | — |
| 08. Shipping | 테스트, CI/CD & 배포 전략 | [Docker](../docker/) |
| 09. Whole Systems | HLD & LLD, URL 단축기, 뉴스 피드, 채팅 시스템 설계 | 종합 실전 |
