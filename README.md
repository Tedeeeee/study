# study

개발 공부 기록을 주제별로 정리합니다.

## 📌 Computer Science

- ### [Operating System](operating-system/)

  - [파일과 I/O](operating-system/file-io.md)

- ### [Network](network/)

  - [IP 주소는 컴퓨터의 어디에 붙을까?](network/ip-and-interface.md)
  - [패킷은 어떤 길로 상대에게 갈까?](network/subnet-switch-gateway.md)

- ### [Database](database/)

  - [인덱스는 어떻게 100만 건에서 몇 장만 읽고 찾을까?](database/index-btree.md)
  - [인덱스로 찾은 다음, 테이블에서는 행을 어떻게 가져올까?](database/index-table-lookup.md)
  - [복합 인덱스는 컬럼 순서에 따라 무엇이 달라질까?](database/index-composite.md)
  - [인덱스가 있는데도 안 타는 건 언제이고, EXPLAIN에서 어떻게 확인할까?](database/index-explain.md)

## 📌 Language

- ### [Java](java/)

  - [기다리는 동안 스레드는 무엇을 할까?](java/sync-async-blocking.md)

## 📌 Framework

- ### [Spring](spring/)

  - [요청은 어떻게 스레드 하나에게 갈까?](spring/request-to-thread.md)
  - [필터는 무엇을 걸러내고, Spring은 어디서부터일까?](spring/filter.md)
  - [DispatcherServlet은 요청을 어떻게 내 메서드까지 보낼까?](spring/dispatcher-servlet.md)
  - [@Transactional은 DB 연결을 어떻게 붙잡고 있을까?](spring/transaction-and-db.md)
  - [응답과 예외는 어떤 길로 나갈까?](spring/response-and-exception.md)
  - [빈은 어떻게 만들어질까?](spring/bean-creation.md)
  - [리플렉션은 어떻게 어노테이션을 읽고 메서드를 부를까?](spring/reflection.md)
  - [AOP 프록시는 어떻게 @Transactional을 감쌀까?](spring/aop-proxy.md)

- ### [JPA](jpa/)

  - [영속성 컨텍스트는 무엇을 들고 있고, 같은 엔티티를 두 번 조회하면 왜 쿼리가 한 번만 나갈까?](jpa/persistence-context.md)
  - [변경 감지는 UPDATE를 어떻게 만들고, flush는 언제 일어날까?](jpa/dirty-checking-and-flush.md)
  - [지연 로딩은 프록시로 어떻게 동작하고, 트랜잭션 밖에서는 왜 예외가 날까?](jpa/lazy-loading.md)
  - [N+1은 왜 생기고, fetch join·@EntityGraph·batch size는 각각 무엇을 바꿀까?](jpa/n-plus-one.md)

## 📌 DevOps

- ### [Docker](docker/)

  - [도커는 왜 나왔을까?](docker/why-docker.md)
  - [컨테이너는 그냥 프로세스일까?](docker/container-is-process.md)
  - [도커 엔진은 어떻게 생겼을까?](docker/docker-engine.md)
  - [이미지와 컨테이너는 뭐가 다를까?](docker/image-and-container.md)
  - [Dockerfile 한 줄은 무엇이 될까?](docker/dockerfile-instructions.md)
  - [이미지를 어떻게 작고 빠르게 만들까?](docker/image-size.md)
  - [이미지는 어디에 어떻게 저장될까?](docker/registry-tag-digest.md)
  - [컨테이너 안의 데이터는 왜 사라질까?](docker/volume-and-mount.md)
  - [컨테이너는 어떻게 시작하고 끝날까?](docker/container-lifecycle.md)
  - [컨테이너는 어떻게 자기만의 네트워크를 가질까?](docker/network-namespace-and-veth.md)
  - [같은 호스트의 컨테이너끼리는 어떻게 통신할까?](docker/docker0-bridge.md)

- ### [Observability](observability/)

  - [모니터링과 관측성은 뭐가 다를까?](observability/monitoring-vs-observability.md)
  - [Metric·Log·Trace는 각각 어떤 질문에 답할까?](observability/signals-and-cardinality.md)
  - [Trace와 Span은 어떻게 생겼고, 서비스 경계를 어떻게 넘을까?](observability/trace-and-context-propagation.md)
  - [Metric은 무엇으로 잴까?](observability/metric-instruments.md)
  - [세 signal은 어떻게 이어질까?](observability/connecting-signals.md)
  - [APM이 있는데 OTel은 왜 나왔을까?](observability/why-opentelemetry.md)
  - [API·SDK·Collector는 각각 무슨 일을 할까?](observability/api-sdk-collector.md)
  - [OTLP 메시지는 어떻게 생겼을까?](observability/otlp-message.md)
  - [Collector는 데이터를 어떻게 처리할까?](observability/collector-pipeline.md)
  - [Java Agent·Boot 내장·OTel Starter는 구조가 어떻게 다를까?](observability/zero-code-paths.md)
  - [같은 요청인데 왜 이름·단위·Resource가 다를까?](observability/zero-code-differences.md)
  - [Agent가 못 잡는 비즈니스 로직은 어떻게 계측할까?](observability/manual-span.md)
  - [HTTP가 아닌 길로 넘어가면 trace는 왜 끊길까?](observability/cross-process-propagation.md)
  - [다른 스레드로 넘어가면 trace는 어떻게 될까?](observability/thread-context.md)
  - [Collector는 왜 두고, Agent와 Gateway는 어떻게 나눌까?](observability/collector-agent-gateway.md)
  - [Collector가 잘 돌고 있는지 어떻게 볼까?](observability/collector-self-monitoring.md)
  - [processor 체인은 어떤 순서로 쌓을까?](observability/processor-chain.md)
  - [샘플링하면 지표는 어떻게 세나?](observability/sampling-and-metrics.md)
  - [백엔드가 죽으면 데이터는 어디서 사라질까?](observability/backend-failure-queue.md)
  - [OTel과 데이터 수집·관리](observability/opentelemetry-and-collection.md)
  - [APM 서비스와 오픈소스 조합](observability/apm-and-backends.md)

## 📌 Messaging

- ### [Kafka](kafka/)

  - [카프카는 왜 필요하고, 큐와 무엇이 다를까?](kafka/why-kafka.md)
  - [토픽·파티션·오프셋의 관계](kafka/topic-partition-offset.md)
  - [프로듀서의 파티션 선택](kafka/producer-partitioning.md)

## 📌 Data Store

- ### [Redis](redis/)

  - [Redis는 왜 빠를까?](redis/why-redis-fast.md)
  - [자료구조는 언제 무엇을 쓸까?](redis/data-structures.md)
  - [키는 언제 사라질까?](redis/ttl-and-eviction.md)
  - [캐시는 어떻게 붙일까?](redis/caching-strategies.md)
  - [여러 요청이 동시에 오면?](redis/atomicity-and-locks.md)
  - [메시지 전달에도 쓸 수 있을까?](redis/pubsub-and-streams.md)
  - [꺼지면 데이터는 어떻게 될까?](redis/persistence.md)
  - [서버가 죽으면?](redis/replication-and-sentinel.md)
  - [데이터가 서버 한 대를 넘으면?](redis/cluster.md)

- ### [Valkey](valkey/)

  - [Valkey는 왜 생겼을까?](valkey/why-valkey.md)
  - [Redis와 무엇이 같을까?](valkey/redis-compatibility.md)
  - [싱글 스레드는 그대로일까?](valkey/io-threads.md)

## 📌 Architecture

- ### [System Design](system-design/)

## 📌 AI

- ### [Harness](harness/)

  - [모델은 글만 만드는데, 어떻게 파일을 고칠까?](harness/agent-loop.md)
  - ["하네스"는 정확히 어디까지일까?](harness/what-is-harness.md)
  - [AI는 내 규칙을 어떻게 "기억"할까?](harness/instructions-and-memory.md)
  - [컨텍스트가 차면 무슨 일이 생길까?](harness/when-context-fills.md)
  - [도구와 권한은 어떻게 설계할까?](harness/tools-and-permissions.md)
  - [무엇을 글로 안내하고, 무엇을 코드로 막을까?](harness/guides-and-sensors.md)
  - [루프의 어디에 코드를 끼울 수 있을까?](harness/hooks.md)
  - [AI가 검사를 통과해야만 끝나게 하려면?](harness/completion-gate.md)
  - [몇 시간짜리 일은 어떻게 이어 갈까?](harness/long-running-work.md)
  - [여러 에이전트로 나누면 무엇이 좋아지고 무엇이 비싸질까?](harness/multi-agent.md)
  - [하네스가 잘 돌고 있는지 어떻게 알까?](harness/measuring-harness.md)
  - [하네스는 언제 고치고 언제 걷어낼까?](harness/evolving-harness.md)
