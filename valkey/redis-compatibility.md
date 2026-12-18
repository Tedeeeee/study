# Redis와 무엇이 같을까?

[목차](README.md) · [이전: Valkey는 왜 생겼을까?](why-valkey.md) · [다음: 싱글 스레드는 그대로일까?](io-threads.md)

## 다루는 범위

Valkey가 Redis 7.2.4에서 갈라져 나온 뒤 무엇이 그대로이고 무엇이 달라졌는지 정리한다. Spring 앱에서 Valkey에 연결하는 방법을 Redis 연결과 비교하고, 클라이언트 드라이버(Lettuce, GLIDE)가 하는 일까지 연결한다. 갈라진 뒤에 생긴 기능은 3장부터 하나씩 자세히 다룬다.

## 시작한 질문

Redis를 쓰던 앱을 Valkey로 바꾸면 무엇을 고쳐야 할까? 둘은 얼마나 같고 어디서부터 다를까?

## 내가 이해한 내용

### 1. 그대로인 것

Redis 7.2까지의 내용은 거의 그대로다. 공통 뿌리에서 시작해서 그 뒤로 각자 다르게 발전하는 구조다.

| 항목 | 내용 |
|---|---|
| 프로토콜 | RESP2·RESP3 그대로. Redis 7.2용 클라이언트가 그대로 붙는다 |
| 명령·자료구조 | 7.2까지 있던 명령과 자료구조는 똑같이 쓴다 |
| 복제·Sentinel·Cluster | 구조와 동작이 같다 ([Redis 8장](../redis/replication-and-sentinel.md), [Redis 9장](../redis/cluster.md)) |
| 실행 파일·설정 파일 | 이름만 바뀜: `valkey-server`, `valkey-cli`, `valkey-sentinel`, `valkey.conf` |

### 2. 갈라진 뒤에 달라진 것

버전 번호는 각자 따로 매긴다. Redis 8.0과 Valkey 8.0은 숫자만 같고 서로 상관없는 버전이다.

| | Redis (7.4 이후) | Valkey (8 이후) |
|---|---|---|
| 방향 | 기능 확장: JSON·검색·벡터 같은 모듈을 본체에 기본 포함, 새 명령 다수 | 성능·운영 개선: I/O 스레드, 새 해시 테이블, Cluster 개선 |
| Hash 필드 만료 | 7.4에서 먼저 추가 | 9.0에서 추가 |
| 그 밖 | `HGETEX`, `HSETEX` 같은 명령 | `DELIFEQ`, atomic slot migration, cluster에서 여러 DB |

실무에서 걸리는 차이:

- 명령: 한쪽에만 있는 명령을 다른 쪽에 보내면 unknown command 에러가 난다.
- 데이터 파일: Redis 7.4 이후 버전이 만든 RDB 파일은 Valkey가 못 읽는다고 한다. Redis 7.2에서 옮기는 건 괜찮다.
- 에러 메시지: Valkey 9.0부터 인증 검사를 명령 확인보다 먼저 해서, 로그인 안 한 클라이언트가 없는 명령을 보내면 인증 에러를 받는다. 9.1부터 에러 메시지에서 "Redis"라는 단어가 빠진다.

정리하면 7.2까지의 기능은 양쪽 다 쓸 수 있고, 그 뒤에 생긴 기능은 쓰려는 쪽에 있는지 확인해야 한다.

### 3. Spring에서 연결하기

| | Redis에 연결 | Valkey에 연결 (기존 방식 그대로) | Valkey에 연결 (Spring Data Valkey) |
|---|---|---|---|
| 의존성 | `spring-boot-starter-data-redis` | `spring-boot-starter-data-redis` (같음) | `io.valkey.springframework.boot:spring-boot-starter-data-valkey` |
| 설정 | `spring.data.redis.*` | `spring.data.redis.*` (host만 바꿈) | `spring.data.valkey.*` |
| 드라이버 | Lettuce | Lettuce | Valkey GLIDE (기본) |
| 템플릿 | `RedisTemplate` | `RedisTemplate` | `ValkeyTemplate`(추정) |

- RESP가 같아서 Lettuce는 상대가 Redis인지 Valkey인지 구분하지 않는다. 대부분은 host만 바꾸면 된다.
- Spring Data Valkey는 Spring Data Redis를 포크한 것이라 구조는 같고 이름의 redis가 valkey로 바뀐 형태다.

### 4. 드라이버가 하는 일

Lettuce는 앱에서 Redis로 명령을 보내고 응답을 받는 클라이언트 드라이버다. 복잡한 일을 드라이버가 해 줘서 앱은 `RedisTemplate`으로 get/set만 하면 된다.

| 상황 | 드라이버가 하는 일 |
|---|---|
| Sentinel | Sentinel에 현재 master 주소를 묻고 직접 연결, `+switch-master`를 받으면 새 master로 다시 연결 |
| Cluster | slot 지도를 들고 맞는 master로 바로 보내고, `MOVED`를 받으면 지도를 고친다 |

Spring Data Valkey를 쓰면 이 역할을 GLIDE가 맡는다.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
|---|---|
| Claude 하네스 유출 뒤 파생된 하네스들(omo, omc, omx)처럼, 어디까지는 같고 그 뒤 발전이 다른 거다 | 공통 뿌리에서 갈라져 각자 발전한다는 구조는 맞다. 다만 Valkey는 BSD로 공개된 코드를 가져간 정식 포크라, 고치고 배포할 권리가 처음부터 있었다. |
| 그럼 갈라진 뒤의 차이만 확인하면 된다 | 맞다. 그 차이를 3~6장에서 하나씩 본다. |
| Valkey는 Lettuce를 쓰는 게 아니다 | Spring Data Valkey로 갈아타면 기본 드라이버가 GLIDE다. 기존 Spring Data Redis + Lettuce로 Valkey에 붙는 것도 된다. |
| Lettuce의 역할을 GLIDE가 해 주는 건가 | 맞다. 둘 다 클라이언트 드라이버다. |
| 저번에 Sentinel·Cluster와 연결해서 확인한다던 게 Lettuce인가 | 맞다. master 주소 조회, slot 지도, `MOVED` 처리를 Lettuce가 한다. |

### 확인 문제와 내 답

이번 주제는 사용자 선택으로 확인 문제 없이 학습만 했다.

## 예제와 확인 결과

- 위 설정 예시는 설명용이며 실행하지 않았다.
- Redis 7.4 이후 RDB를 Valkey가 못 읽는다는 내용은 블로그 한 곳에서 본 것으로, 공식 문서로 확인하지 못했다.
- 확인하지 못한 것: Valkey 9에 `HGETEX`가 있는지, `ValkeyTemplate`이라는 정확한 클래스 이름, Spring Data Valkey에서 Lettuce를 고를 수 있는지, GLIDE의 Sentinel 지원 여부, Spring Data Valkey와 GLIDE의 실무 사용 정도, 실행 파일에 redis 이름의 심볼릭 링크를 남기는지.

## 남은 질문

- Redis 7.4 이후에 Redis 쪽에서 추가된 기능(JSON·검색 모듈 기본 포함, 새 명령)은 구체적으로 무엇일까?
- GLIDE는 Lettuce와 비교해 무엇이 나을까?

## 참고 자료

- [Redis 블로그: what is valkey](https://redis.io/blog/what-is-valkey/)
- [AWS ElastiCache: Valkey 버전 관리 고려사항](https://docs.amazonaws.cn/en_us/AmazonElastiCache/latest/dg/VersionManagementConsiderations-valkey.html)
- [RedisShake 버전 호환표](https://tair-opensource.github.io/RedisShake/en/others/compatibility.html)
- [DEV: Valkey vs Redis 호환성 심층 비교](https://dev.to/deploynix/valkey-vs-redis-api-protocol-data-format-compatibility-the-technical-deep-dive-4m2e)
- [Fork yeah: Valkey 9 (The Register)](https://www.theregister.com/2025/09/29/valkey_9/)
- [Spring Data Valkey: Spring Boot](https://spring.valkey.io/commons/spring-boot/)
- [MvnRepository: spring-boot-starter-data-valkey](https://mvnrepository.com/artifact/io.valkey.springframework.boot/spring-boot-starter-data-valkey)
- [AWS Database Blog: Spring Data Valkey로 ElastiCache 연동](https://aws.amazon.com/blogs/database/integrate-your-spring-boot-application-with-amazon-elasticache-using-spring-data-valkey/)

## 정리 이력

- 2026-12-18: Claude와의 학습 대화를 바탕으로 정리했다. 확인 문제는 풀지 않았다.
