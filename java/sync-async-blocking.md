# 기다리는 동안 스레드는 무엇을 할까? — 동기·비동기, 블로킹·넌블로킹

[목차](README.md)

## 다루는 범위

동기·비동기와 블로킹·넌블로킹을 구분하고, 같은 "카페 주문" 예제를 Node와 Java로 옮겨 가며 기다리는 동안 스레드가 무엇을 하는지 따라간다.

- 네 용어를 가르는 두 질문
- Node: 콜백, `Promise`, `await`, 이벤트 루프
- Java: 스레드 → 스레드 풀 → `Future` → `CompletableFuture`
- Netty(boss·worker), WebFlux, Spring Cloud Gateway(SCG)의 관계

톰캣이 요청을 스레드에 맡기는 과정은 [스프링 1장](../spring/request-to-thread.md), `epoll`의 자세한 동작은 [레디스 1장](../redis/why-redis-fast.md)에 있다.

## 시작한 질문

1. 동기·비동기와 블로킹·넌블로킹은 무엇이 다를까? Node는 싱글 스레드니까 동기 블로킹일까?
2. Java는 기본이 블로킹인데, 그걸 어떻게 풀어 왔을까?
3. 뒤쪽 서비스가 동기 블로킹이어도 SCG는 어떻게 스레드를 안 묶고 응답을 받아서 전달할까?

## 내가 이해한 내용

### 1. 두 질문으로 나눈다

| 구분 | 질문 | 답 |
| --- | --- | --- |
| 블로킹 / 넌블로킹 | 맡긴 직후, 나는 멈춰 있나? | 멈춰 있으면 블로킹, 바로 다음 일로 가면 넌블로킹 |
| 동기 / 비동기 | 결과를 어떻게 받나? | 내가 챙겨서 받으면 동기, 누군가 알려 줘서 받으면 비동기 |

블로킹은 **얼마나 오래 걸리느냐가 아니라, 그동안 스레드가 서 있느냐**의 문제다. 이 용어는 자료마다 경계가 조금씩 달라서, 이 노트는 위의 두 질문을 기준으로 쓴다.

### 2. Node: 스레드 하나가 멈추지 않는다

```js
console.log('1. 주문 받음');
setTimeout(() => console.log('3. 커피 나옴'), 2000);
console.log('2. 다음 손님 받음');
```

`1 → 2 → 3` 순서로 찍힌다. `setTimeout`은 예약만 하고 바로 돌아오고(넌블로킹), 시간이 되면 맡겨 둔 콜백이 실행된다(비동기).

**`Promise`** 는 "결과는 아직 없지만 나오면 알려 줄게"라는 진동벨이다. 상태는 `pending`, `fulfilled`, `rejected` 셋이다. 안의 값은 직접 꺼낼 수 없고 `then`이나 `await`로 받는다.

**`await`** 는 자기가 적힌 함수만 멈춘다. 스레드는 함수에서 빠져나와 바깥 코드를 계속 실행하고, 끝나면 멈춘 자리부터 이어 간다. 함수 안은 동기 코드처럼 순서대로 흘러가지만 스레드는 묶이지 않는다.

### 3. 이벤트 루프는 메인 스레드가 돌리는 반복문이다

```js
내_코드_실행();
while (할_일이_남았으면) {          // 이벤트 루프
  const 콜백 = 준비된_것_기다리기(); // 없으면 잠든다. 커널이 깨워 준다
  콜백();
}
```

- 메인 스레드는 일꾼이고, 이벤트 루프는 그 일꾼이 하는 반복 동작이다. 나란히 있는 둘이 아니다.
- 이벤트 루프는 할 일을 **적어 두는 곳이 아니라, 확인하고 실행하는 쪽**이다. 적혀 있는 곳은 타이머 목록과 대기 줄이다.
- 쉬지 않고 확인하는 게 아니라, 커널(리눅스는 `epoll`)에 맡기고 자다가 깨어난다.
- 콜백 하나가 오래 걸리면 다음 바퀴로 못 넘어가서 전부 밀린다. 그래서 `setTimeout(…, 1000)`은 "정확히 1초"가 아니라 "최소 1초 뒤"다.

### 4. Java: 기본은 블로킹, 그래서 스레드를 늘렸다

`Thread.sleep`이나 JDBC 조회를 부르면 **부른 스레드가 그 자리에서 멈춘다.** Java는 이걸 단계적으로 풀어 왔다.

| 단계 | 좋아진 것 | 남은 문제 |
| --- | --- | --- |
| `new Thread` | 기다리는 일을 다른 스레드에 넘긴다 | 만들고 버리는 비용, 메모리, 전환 비용 |
| 스레드 풀 | 정해진 수를 재사용한다 | 기다리는 스레드는 풀로 못 돌아간다. 다 차면 줄을 선다 |
| `Future` | 다른 스레드의 결과를 받을 수 있다 | 알려 주지 않아서 `get()`에서 내가 멈춘다 |
| `CompletableFuture` | `thenAccept`로 끝난 뒤 할 일을 맡긴다. `Promise`와 비슷하다 | 일을 맡은 풀의 스레드는 여전히 기다리며 묶인다 |

마지막 칸의 문제, 즉 **기다리는 스레드까지 풀어 주는 것**이 Netty와 WebFlux다.

### 5. Netty: Node 같은 이벤트 루프가 여러 개

| | 하는 일 |
| --- | --- |
| boss | 새 **연결**을 받아 worker 하나에게 맡긴다. 요청 내용은 보지 않는다 |
| worker | 맡은 연결의 요청을 읽고, 처리하고, 응답한다 |

- 둘 다 이벤트 루프이고 담당 업무만 다르다. 각자 `epoll`에 맡기고 자다가 깨어난다.
- 메모장(대기 줄)은 worker마다 따로 있다. 연결은 끊길 때까지 같은 worker가 맡고, 그 뒤의 요청은 boss를 거치지 않는다.
- 그래서 worker 하나가 막히면 **거기 붙은 손님만** 밀리고, 옆 worker가 대신 봐주지 않는다.
- worker 수의 기본값은 코어 수와 4 중 큰 값이다(Reactor Netty). 스레드가 기다리지 않으니 코어 수보다 많아 봐야 전환 비용만 는다. 톰캣이 200개인 건 대부분 기다리고 있기 때문이다.
- Reactor Netty는 기본적으로 boss를 따로 두지 않고 worker가 연결 받기까지 같이 한다.

### 6. SCG ⊃ WebFlux ⊃ Netty

| | 역할 |
| --- | --- |
| Netty | 뼈대. 넌블로킹으로 실제로 받고 보낸다. boss·worker가 여기 있다 |
| WebFlux | 그 위에서 컨트롤러·서비스를 넌블로킹으로 짜게 해 주는 웹 프레임워크. Node 쪽의 Nest 자리다 |
| SCG | WebFlux로 만든 게이트웨이. 어디로 보낼지 정한다 |

`Mono`는 결과 0~1개, `Flux`는 0개부터 여러 개를 준비되는 대로 하나씩 준다.

| | Spring MVC | Spring WebFlux |
| --- | --- | --- |
| 기본 동작 | 동기 블로킹 | 비동기 넌블로킹 |
| 기본 서버 | 톰캣 | Netty |
| DB를 기다릴 때 | 스레드가 서 있다 | 스레드가 다른 요청을 처리한다 |
| 돌려주는 값 | `User` | `Mono<User>` |
| DB 접근 | JPA, JDBC | R2DBC 같은 넌블로킹 드라이버 |

요청 하나가 빨라지는 건 아니다. DB가 3초 걸리면 둘 다 3초다. WebFlux는 그동안 **다른 요청을 더 받을 수 있다.**

### 7. 서비스가 블로킹이어도 SCG가 안 묶이는 이유

1. worker가 유저 서버로 요청을 보낸다.
2. 커널에 "이 연결로 응답이 오면 깨워 줘"라고 맡기고, "오면 A에게 전달"을 적어 둔다.
3. 함수가 끝나고(return) worker는 다른 손님을 받으러 간다.
4. 응답이 오면 깨어나서 A에게 전달한다.

**연결은 유지되고, 스레드만 떠난다.** 유저 서버가 안에서 블로킹이면 묶이는 건 유저 서버의 스레드다. 블로킹인지는 상대가 아니라 **보내는 쪽이 어떻게 기다리느냐**로 정해진다.

조심할 곳은 내가 만든 필터다.

| 필터에서 다른 서버를 부를 때 | worker는 |
| --- | --- |
| `RestTemplate` | 결과가 와야 줄이 끝나서 갇힌다 |
| `WebClient` | `Mono`를 바로 받고 떠난다. 단 `.block()`을 붙이면 갇힌다 |

WebFlux 안에서 JPA처럼 블로킹하는 코드를 꼭 써야 하면 `subscribeOn(Schedulers.boundedElastic())`으로 따로 둔 풀에 보낸다.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
| --- | --- |
| Node는 싱글 스레드의 동기 블로킹이다 | JS를 실행하는 스레드는 하나지만 I/O는 비동기 넌블로킹이다. 계산이 긴 코드만 스레드를 붙잡는다 |
| `await`를 걸면 함수 안은 동기 블로킹이다 | 함수 안만 보면 그렇게 흘러간다. 다만 스레드는 안 묶이니 "동기 블로킹처럼 순서대로"가 정확하다 |
| `Future`는 값이 아직 없으니 비동기다 | 맡기는 `submit`까지는 비동기다. 결과는 알려 주지 않아서 `get()`으로 내가 받으러 간다 |
| 이벤트 루프는 할 일을 적어 두는 곳이다 | 적힌 것을 확인하고 실행하는 쪽이다 |
| 메인 스레드와 이벤트 루프의 경계를 모르겠다 | 경계가 없다. 이벤트 루프는 코드(반복문)고, 메인 스레드가 그걸 돌린다 |
| boss가 작업마다 worker에게 알려 준다 | 새 연결을 맡길 때 한 번뿐이다. 이후에는 worker가 자기 것을 직접 확인한다 |
| boss는 `epoll`을 본떠 만들었다 | `epoll`은 커널 기능이고, boss와 worker가 그걸 불러다 쓴다 |
| 외부 I/O를 부르면 worker가 막힌다 | 외부 I/O라서가 아니라 응답이 올 때까지 서 있는 방식으로 불러서 막힌다. SCG의 전달도 외부 I/O지만 안 막힌다 |
| SCG가 `WebClient`를 쓴다 | 서로 쓰는 관계가 아니다. SCG의 전달과 `WebClient`가 각각 Netty의 HTTP 클라이언트로 보낸다 |
| Netty가 WebFlux를 기반으로 한다 | 반대다. Netty가 맨 아래에 있다 |

### 공부하며 던진 질문

이번에는 문제 풀이 없이 대화로 공부해서, 확인 문제 대신 실제로 물어본 것을 남긴다.

- **`await`가 없으면?** 기다리는 곳이 없어 줄대로 끝까지 실행된다. 변수에는 결과가 아니라 `Promise`가 담긴다.
- **WebFlux는 왜 코어 수에 맞출까?** 스레드가 기다리지 않고 계속 일하기 때문이다. 동시에 일할 수 있는 스레드는 코어 수만큼이다.
- **WebFlux를 쓰면 Nest처럼 생각하면 될까?** 동작은 비슷하다. 다른 점은 코딩 방식(`Mono`로 이어 쓰기), 스레드 수, 그리고 Java에는 블로킹 라이브러리가 많아 골라 써야 한다는 것이다.
- **SCG는 요청을 보내면 끝일까?** 아니다. 응답이 SCG로 돌아와야 손님에게 전달된다. 그래서 타임아웃이 필요하다.

## 예제와 확인 결과

2026-12-30, Windows 11, Node 24.11.1, Java 25.0.2에서 실행했다. Netty·WebFlux·SCG 코드는 실행하지 않았다.

### Node: 스레드 하나로 4초

```js
const wait = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

async function order(name, time) {
  console.log(`${name} 주문 받음`);
  await wait(time);
  console.log(`${name} 커피 나옴`);
  await wait(1000);
  console.log(`${name} 서빙 완료`);
}

order('A', 3000);
order('B', 1000);
console.log('주문 마감');
```

```
0초 A 주문 받음
0초 B 주문 받음
0초 주문 마감
1초 B 커피 나옴
2초 B 서빙 완료
3초 A 커피 나옴
4초 A 서빙 완료
```

1초 뒤로 예약한 콜백도, 스레드가 3초 동안 `while`로 계산하고 있으면 **3초에야** 실행됐다.

### Java: 같은 주문을 네 가지로

| 방법 | 결과 |
| --- | --- |
| `main` 스레드 하나 | A가 4초에 끝난 뒤 B를 시작해 6초 |
| 스레드 풀 2개, 주문 3개(C 추가) | B를 끝낸 `pool-1-thread-2`가 2초에 C를 시작해 모두 4초에 끝남 |
| `a.get()` 다음 `b.get()` | B는 1초짜리인데 `main`이 A 앞에 서 있어서 둘 다 3초에 받음 |
| `thenAccept` | B는 1초, A는 3초에 받음. 콜백은 `main`이 아니라 풀의 스레드가 실행함 |

```java
CompletableFuture.supplyAsync(() -> makeCoffee("A", 3000), pool)
        .thenAccept(coffee -> System.out.println(coffee));
CompletableFuture.supplyAsync(() -> makeCoffee("B", 1000), pool)
        .thenAccept(coffee -> System.out.println(coffee));
System.out.println("다른 일 하기");
```

```
0초 [main] 다른 일 하기
1초 [pool-1-thread-1] B의 커피
3초 [pool-1-thread-2] A의 커피
```

## 남은 질문

- Java 21 가상 스레드는 블로킹 코드를 그대로 두고 이 문제를 어떻게 줄일까? 그러면 WebFlux는 언제 필요할까?
- Node의 타이머, I/O 콜백, `await` 다음 코드는 서로 다른 줄에 선다. 정확히 어떤 순서로 실행될까?
- `map`과 `flatMap`은 언제 무엇을 쓸까?

## 참고 자료

Claude와 대화로 공부했다. worker 수와 boss 기본값은 Reactor Netty 소스에서 확인했다.

- [Reactor Netty - LoopResources.java](https://github.com/reactor/reactor-netty/blob/main/reactor-netty-core/src/main/java/reactor/netty/resources/LoopResources.java)
- [Spring - WebFlux](https://docs.spring.io/spring-framework/reference/web/webflux.html)
- [Node.js - The Node.js Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)

## 정리 이력

- 2026-12-30: 대화로 공부한 내용을 노트로 정리하고, Node와 Java 예제를 실행해 확인했다.
