# Valkey

[전체 목차](../README.md)

Valkey는 2024년 Redis 라이선스 변경 뒤 Redis 7.2.4에서 갈라져 나온 오픈소스 프로젝트다. [Redis 노트](../redis/README.md)에서 배운 내용을 바탕으로, Redis와 무엇이 같고 무엇이 달라졌는지를 중심으로 공부한다. 기준 버전은 Valkey 9.x이며, 기능마다 처음 들어온 버전을 함께 적는다.

## 읽는 순서

1. [Valkey는 왜 생겼을까?](why-valkey.md)
   - Redis 라이선스 변경(RSALv2·SSPLv1)과 7.2.4에서의 포크, Linux Foundation 아래의 운영 방식, 버전 흐름, ElastiCache·배포판에서의 사용을 정리한다.
2. [Redis와 무엇이 같을까?](redis-compatibility.md)
   - 7.2까지 같은 부분과 갈라진 뒤 달라진 부분, Spring에서 Redis·Valkey 연결 비교, Lettuce·GLIDE의 역할을 정리한다.
3. [싱글 스레드는 그대로일까?](io-threads.md)
   - 병목이 네트워크 I/O라는 점, Redis 6 `io-threads`와 Valkey 8.0 I/O 스레드 비교, 실무에서 좋아지는 경우와 그대로인 경우를 정리한다.

## 공부 계획

주제를 통과하면 체크하고, 노트를 위 "읽는 순서"에 올린다.

- [x] 1. Valkey는 왜 생겼을까? — Redis 라이선스 변경, 포크, 누가 만드나
- [x] 2. Redis와 무엇이 같을까? — 명령·설정·클라이언트 호환, Spring에서 연결
- [x] 3. 싱글 스레드는 그대로일까? — 8.0 I/O 스레드 (Redis 1장과 연결)
- [ ] 4. 메모리를 어떻게 아꼈을까? — 8.1 새 해시 테이블 (Redis 2장과 연결)
- [ ] 5. 새로 생긴 명령은? — Hash 필드 만료, `DELIFEQ` (Redis 2장, 5장과 연결)
- [ ] 6. Cluster는 무엇이 나아졌을까? — atomic slot migration, cluster에서 여러 DB (Redis 9장과 연결)
- [ ] 7. 옮겨 갈까? — Redis에서 Valkey로 마이그레이션과 선택 기준

## 기록 기준

- 각 문서는 시작한 질문, 이해한 내용, 헷갈렸던 점, 예제와 확인 결과, 남은 질문, 참고 자료를 연결한다.
- 헷갈렸던 점에는 공부하며 실제로 헷갈린 것과 확인 문제·내 답을 남긴다.
- Redis 노트와 겹치는 내용은 다시 쓰지 않고 해당 Redis 노트로 링크한다.
- 버전·출시일·성능 수치는 확인한 출처를 함께 적고, 확인하지 못한 내용은 표시한다.
