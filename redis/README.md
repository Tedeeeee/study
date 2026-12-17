# Redis

[전체 목차](../README.md)

Redis의 동작 원리와 사용법을 서버 한 대 → 애플리케이션에서 쓰기 → 운영 순서로 공부한다. 기준 버전은 Redis 8.x이며, 이전 버전과 달라진 내용은 바뀐 버전과 함께 적는다. 실습은 Docker로 띄운 Redis와 `redis-cli`로 한다.

## 읽는 순서

1. [Redis는 왜 빠를까?](why-redis-fast.md)
   - 메모리와 MySQL 버퍼 풀, 단순한 처리 과정, 싱글 스레드와 동시성, epoll과 이벤트 루프, RTT와 파이프라이닝을 정리한다.
2. [자료구조는 언제 무엇을 쓸까?](data-structures.md)
   - String, Hash, List, Set, Sorted Set의 쓰임과 내부 구조, 만료시간, 자료구조 고르는 법, 시간복잡도와 큰 키 문제를 정리한다.
3. [키는 언제 사라질까?](ttl-and-eviction.md)
   - TTL 확인과 TTL이 사라지는 경우, lazy·active 삭제, `maxmemory`, 축출 정책(LRU, LFU)과 상황별 정책 고르는 법을 정리한다.
4. [캐시는 어떻게 붙일까?](caching-strategies.md)
   - Cache-aside와 Spring 캐시 어노테이션, 캐시를 지우는 이유와 순서, 커밋 후 삭제(`AFTER_COMMIT`), Write-through·Write-behind, 캐시 스탬피드와 상황별 대책을 정리한다.
5. [여러 요청이 동시에 오면?](atomicity-and-locks.md)
   - 명령 묶기와 원자성, `MULTI/EXEC`와 Lua 비교, `SET NX EX` 분산 락과 안전하게 푸는 법, Redisson watchdog과 `leaseTime`, 요청 수 제한(fixed·sliding window)을 정리한다.
6. [메시지 전달에도 쓸 수 있을까?](pubsub-and-streams.md)
   - Pub/Sub의 동작과 한계, Streams와 Consumer Group·`XACK`, 처리 중 죽은 메시지 재처리, Kafka·RabbitMQ와 비교, 큐로 Redis를 쓸 때의 판단 기준을 정리한다.
7. [꺼지면 데이터는 어떻게 될까?](persistence.md)
   - RDB와 AOF, AOF rewrite와 Redis 7 파일 구성, `appendfsync`와 기본 설정, `fork()`와 Copy-on-Write, 페이지 테이블, 두 방식 조합과 `maxmemory` 여유를 정리한다.
8. [서버가 죽으면?](replication-and-sentinel.md)
   - 복제가 필요한 이유, master와 replica, 전체·부분 복사와 backlog, 비동기 복제와 `WAIT`·`min-replicas-to-write`, failover, Sentinel의 역할과 과반 투표, split-brain을 정리한다.
9. [데이터가 서버 한 대를 넘으면?](cluster.md)
   - Sentinel 구성과 Cluster 비교, cluster 모드, 해시 슬롯, `MOVED`와 슬롯 지도, `CROSSSLOT`과 해시 태그, 리샤딩과 `ASK`, failover와 master·replica 배치를 정리한다.

## 공부 계획

주제를 통과하면 체크하고, 노트를 위 "읽는 순서"에 올린다.

**Part 1. 서버 한 대로 이해하기**

- [x] 1. Redis는 왜 빠를까? — 메모리 저장, 단순한 처리 과정, 싱글 스레드와 이벤트 루프, 파이프라이닝
- [x] 2. 자료구조는 언제 무엇을 쓸까? — String, Hash, List, Set, Sorted Set, 시간복잡도, 큰 키 문제
- [x] 3. 키는 언제 사라질까? — TTL 삭제 방식, `maxmemory`와 축출 정책(LRU, LFU)

**Part 2. 애플리케이션에서 쓰기**

- [x] 4. 캐시는 어떻게 붙일까? — Cache-aside, Write-through, DB와 캐시의 정합성, 캐시 스탬피드
- [x] 5. 여러 요청이 동시에 오면? — 원자성, `MULTI/EXEC`, Lua 스크립트, 분산 락, 요청 수 제한
- [x] 6. 메시지 전달에도 쓸 수 있을까? — Pub/Sub와 Streams, Kafka와 비교

**Part 3. 운영하기**

- [x] 7. 꺼지면 데이터는 어떻게 될까? — RDB와 AOF, fork와 Copy-on-Write
- [x] 8. 서버가 죽으면? — 복제와 Sentinel
- [x] 9. 데이터가 서버 한 대를 넘으면? — Cluster와 해시 슬롯, 리샤딩, 멀티 키 명령의 제약

## 기록 기준

- 각 문서는 시작한 질문, 이해한 내용, 헷갈렸던 점, 예제와 확인 결과, 남은 질문, 참고 자료를 연결한다.
- 헷갈렸던 점에는 공부하며 실제로 헷갈린 것과 확인 문제·내 답을 남긴다.
- 설명용 예제와 실제로 실행한 결과를 구분한다. 실행했다면 Redis 버전과 실행 환경을 적는다.
