# 인덱스가 있는데도 안 타는 건 언제이고, EXPLAIN에서 어떻게 확인할까?

[목차](README.md) · [이전: 복합 인덱스는 컬럼 순서에 따라 무엇이 달라질까?](index-composite.md)

## 다루는 범위

인덱스 공부 네 단계 중 마지막 4단계다. DB가 고른 실행 계획을 EXPLAIN으로 읽는 법, 실제로 실행해서 예상과 비교하는 법, 그리고 인덱스가 있는데도 안 타는 두 가지 경우(DB가 일부러 안 쓰는 경우, 조건 모양 때문에 못 쓰는 경우)를 정리한다.

- EXPLAIN 읽는 법: 안쪽부터, 단계 이름, `Index Cond`와 `Filter`, cost와 rows
- EXPLAIN ANALYZE: 예상과 실제 비교, 예상이 틀리면 계획도 틀린다
- 맞는 행 수에 따라 바뀌는 계획: `Index Scan`, `Bitmap`, `Seq Scan`
- 컬럼을 가공하면 인덱스를 못 쓴다: 함수·연산, 타입 변환, 앞에 `%`가 붙은 LIKE
- MySQL EXPLAIN 표 읽는 법과 먼저 찾을 네 가지

실행 계획은 DB마다 모양이 달라서, 예시는 PostgreSQL 출력으로 보고 MySQL·Oracle에서 같은 걸 어디서 읽는지는 5절에 모았다. 이 PC에는 DB가 없어서 실행 계획은 모두 설명용으로 만든 예시이고, 숫자도 대략이다. 예시 테이블은 1~3단계와 같은 `orders`(주문 100만 건, 약 12,500장)다.

## 시작한 질문

1. DB가 인덱스를 썼는지, 어떤 계획을 골랐는지는 어떻게 확인할까?
2. 인덱스가 있는데도 DB가 안 쓰는 건 언제일까?
3. 조건을 어떻게 쓰면 인덱스를 쓰고 싶어도 못 쓸까?

## 내가 이해한 내용

### 1. EXPLAIN은 DB가 고른 계획을 보여 준다

DB는 쿼리마다 인덱스를 쓸지 풀 스캔을 할지 비용을 따져 고른다. EXPLAIN은 그 고른 결과(실행 계획)를 **실행하지 않고** 보여 준다.

```sql
EXPLAIN SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;
```

같은 "내 주문 목록" 쿼리를 인덱스가 다른 세 경우로 보면 1~3단계 내용이 그대로 나온다.

```
-- 인덱스 없음
Limit  (cost=25541.10..25541.15 rows=20 width=40)
  ->  Sort  (cost=25541.10..25541.23 rows=50 width=40)
        Sort Key: created_at DESC
        ->  Seq Scan on orders  (cost=0.00..25040.00 rows=50 width=40)
              Filter: (user_id = 42)

-- (user_id) 인덱스
Limit  (cost=200.45..200.50 rows=20 width=40)
  ->  Sort  (cost=200.45..200.58 rows=50 width=40)
        Sort Key: created_at DESC
        ->  Index Scan using idx_orders_user on orders  (cost=0.42..199.12 rows=50 width=40)
              Index Cond: (user_id = 42)

-- (user_id, created_at) 인덱스
Limit  (cost=0.42..80.90 rows=20 width=40)
  ->  Index Scan Backward using idx_orders_user_created on orders  (cost=0.42..201.62 rows=50 width=40)
        Index Cond: (user_id = 42)
```

#### 모양: 가장 안쪽부터 읽는다

들여쓰기된 한 줄 한 줄이 처리 단계다. 가장 안쪽 단계가 먼저 데이터를 읽고, `->`를 따라 결과를 바깥 단계로 넘긴다. 첫 번째 계획이면 "풀 스캔 → 정렬 → 20건 자르기"다.

- 흐름은 안쪽 → 바깥이지만, 요청은 바깥 → 안쪽이다. 바깥 단계가 한 줄씩 달라고 하면 안쪽이 넘긴다. 그래서 `Limit`이 20건을 받으면 요청을 멈추고, 안쪽 `Index Scan`도 20건에서 멈춘다.
- 같은 깊이에 `->`가 두 개 있으면 형제다. 조인처럼 입력이 둘인 단계에서 나온다.
- 실무 쿼리는 조인, 집계 등이 붙어 수십 줄이 되기도 하지만 읽는 법은 같다. 가장 안쪽에서 테이블을 어떻게 읽었는지 보고, 조건이 어떻게 쓰였는지 보고, 올라오면서 비싼 단계가 끼어 있는지 본다.

#### 단계 이름

| 이름 | 뜻 | 어느 단계에서 봤나 |
| --- | --- | --- |
| `Seq Scan` | 풀 스캔. 테이블을 처음부터 끝까지 읽는다 | 1단계 |
| `Index Scan` | 인덱스로 찾고 테이블에 가서 행을 가져온다 | 2단계 |
| `Index Scan Backward` | 인덱스를 거꾸로 읽는다. `DESC` 정렬에 쓴다 | 1·3단계 |
| `Sort` | 정렬 단계. `Sort Key`가 정렬 기준이다 | 1·3단계 |
| `Limit` | 앞에서부터 N건만 넘기고 멈춘다 | 3단계 |

풀 스캔(full table scan)과 `Seq Scan`은 같은 것이고, 이름만 DB마다 다르다. 풀 **인덱스** 스캔은 테이블이 아니라 인덱스 전체를 읽는 것이라 다르다(3단계에서 앞 컬럼 조건이 없을 때 "리프를 전부 읽는다"고 한 것).

#### 조건이 어디서 쓰였나

| 표시 | 뜻 |
| --- | --- |
| `Index Cond` | 인덱스로 **범위를 좁히는 데** 쓴 조건 |
| `Filter` | 읽은 다음 **하나씩 확인한** 조건 |

인덱스가 없을 때는 `user_id = 42`가 `Filter`다. 100만 건을 다 읽으며 확인했다는 뜻이다. 3단계의 "끊긴 뒤 컬럼은 읽으면서 확인만 한다"도 `Filter` 쪽으로 나온다.

#### 괄호 안 숫자

| 숫자 | 뜻 |
| --- | --- |
| `cost=시작..전체` | DB가 계산한 비용. 왼쪽은 첫 행을 내보내기까지, 오른쪽은 끝까지. 단위는 시간이 아니라 "순서대로 한 장 읽기 = 1"을 기준으로 한 상대 점수다 |
| `rows` | 그 단계에서 나올 거라고 **예상한** 행 수. 통계로 계산한 값이다 |
| `width` | 한 행의 평균 바이트 수 예상 |

| | 인덱스 없음 | `(user_id)` | `(user_id, created_at)` |
| --- | --- | --- | --- |
| 테이블 읽는 법 | `Seq Scan` + `Filter` | `Index Scan` + `Index Cond` | `Index Scan Backward` + `Index Cond` |
| `Sort` 단계 | 있음 | 있음 | 없음 |
| 전체 cost | 약 25,500 | 약 200 | 약 81 |

세 번째는 `Sort`가 사라졌고, `Limit`의 cost(80.90)가 그 아래 `Index Scan`의 전체 cost(201.62)보다 작다. 50건 중 20건만 읽고 멈출 거라고 계산한 것이다.

어떤 인덱스를 탔는지는 `using` 뒤의 인덱스 이름까지 봐야 한다. `Index Scan`이어도 `(user_id)` 단일 인덱스면 created_at 순서가 아니라서 `Sort`가 붙는다.

### 2. EXPLAIN ANALYZE: 예상과 실제를 나란히 본다

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 42 ORDER BY created_at DESC LIMIT 20;
```

```
Limit  (cost=0.42..80.90 rows=20 width=40) (actual time=0.031..0.085 rows=20 loops=1)
  ->  Index Scan Backward using idx_orders_user_created on orders
        (cost=0.42..201.62 rows=50 width=40) (actual time=0.029..0.078 rows=20 loops=1)
        Index Cond: (user_id = 42)
Planning Time: 0.120 ms
Execution Time: 0.110 ms
```

앞 괄호가 예상, 뒤 괄호 `actual`이 실제다.

| 항목 | 뜻 |
| --- | --- |
| `actual time=시작..끝` | 그 단계가 첫 행을 내보낸 시각과 끝난 시각(ms) |
| `rows` (actual 쪽) | 실제로 나온 행 수 |
| `loops` | 그 단계가 몇 번 실행됐나 |
| `Execution Time` | 쿼리 전체 실행 시간 |

`Index Scan Backward`가 예상 50건, 실제 20건인 건 예상이 틀린 게 아니라 바깥 `Limit`이 20건에서 멈췄기 때문이다.

ANALYZE는 쿼리를 **진짜로 실행**한다. 오래 걸리는 쿼리는 그만큼 기다려야 하고, `UPDATE`·`DELETE`에 붙이면 데이터가 실제로 바뀐다. 그런 쿼리는 트랜잭션 안에서 보고 되돌린다.

```sql
BEGIN;
EXPLAIN ANALYZE UPDATE orders SET status = 'SHIPPED' WHERE id = 500;
ROLLBACK;
```

#### 예상이 크게 틀리면 계획도 틀린다

7번 손님이 B2B 거래처라 방금 주문 30만 건이 한꺼번에 들어왔고, 통계는 아직 옛날 그대로라고 하자. 이 예시는 `(user_id)` 단일 인덱스만 있는 상황이다.

```sql
EXPLAIN ANALYZE SELECT * FROM orders WHERE user_id = 7 ORDER BY created_at DESC;
```

```
Sort  (cost=200.45..200.58 rows=50 width=40) (actual time=1850.2..1990.7 rows=300000 loops=1)
  Sort Key: created_at DESC
  Sort Method: external merge  Disk: 14112kB
  ->  Index Scan using idx_orders_user on orders
        (cost=0.42..199.12 rows=50 width=40) (actual time=0.04..1210.5 rows=300000 loops=1)
        Index Cond: (user_id = 7)
Execution Time: 2010.3 ms
```

1. 예상 rows=50, 실제 rows=300000. 통계가 "손님 한 명당 50건쯤"이라고 알고 있어서 크게 틀렸다.
2. 그래서 계획을 잘못 골랐다. 핵심은 "오래 걸렸다"보다 이거다. 50건이면 맞는 계획이지만, 30만 건을 인덱스로 찾아 테이블에 30만 번 가는 건 2단계에서 본 손해다.
3. `Sort Method: external merge Disk`: 정렬할 양이 정렬용 메모리 한도를 넘어서, 디스크에 임시 파일을 쓰며 나눠 정렬하고 합쳤다. 14MB는 데이터를 저장한 크기가 아니라 정렬하다 쓴 임시 파일이고, 쿼리가 끝나면 지워진다.
4. `Index Scan`인데 `Sort`가 붙은 건 `(user_id)` 단일 인덱스라 7번 묶음 안이 날짜순이 아니기 때문이다. 복합 인덱스였다면 `Sort`와 디스크 정렬은 없었겠지만, `LIMIT`이 없어서 테이블에 30만 번 가는 건 그대로다.

정렬용 메모리 한도는 DB 메모리 전체가 아니라 정렬 한 번에 쓸 수 있는 양이다. 동시에 실행되는 쿼리마다 정렬을 하니 크게 잡지 않고, 넘치면 디스크를 쓰게 둔다. 통계를 새로 모으면(`ANALYZE orders;`) DB가 7번이 유독 많다는 걸 알게 되어 그 양에 맞는 계획으로 바뀐다.

#### EXPLAIN ANALYZE에서 먼저 볼 것

| 볼 것 | 이상 신호 |
| --- | --- |
| 예상 rows와 실제 rows | 몇십 배 이상 차이 나면 통계가 틀렸거나 예상하기 어려운 조건이다. 계획이 잘못 골라졌을 수 있다 |
| 시간이 크게 뛰는 단계 | 안쪽과 바깥 단계의 `actual time`을 비교해 어디서 늘었는지 찾는다 |
| `Rows Removed by Filter` | `Filter`로 읽고 버린 행 수. 크면 인덱스로 좁히지 못하고 많이 읽었다는 뜻이다 |
| `Sort Method: external merge Disk` | 정렬이 디스크로 넘쳤다 |

`EXPLAIN (ANALYZE, BUFFERS)`로 보면 단계마다 읽은 페이지 수도 나온다. 메모리(버퍼)에서 찾은 장수(`shared hit`)와 읽어 와야 했던 장수(`read`)가 따로 나와서, 1단계의 "몇 장 읽느냐"를 직접 확인할 수 있다. PostgreSQL 18부터는 `ANALYZE`만 써도 같이 나온다.

### 3. DB가 일부러 안 쓰는 경우: 맞는 행 수에 따라 계획이 바뀐다

인덱스가 있는데도 안 타는 원인은 두 가지다. DB가 계산해 보고 일부러 안 쓰는 경우(이 절)와, 조건 모양 때문에 쓰고 싶어도 못 쓰는 경우(4절)다. 이 절은 `idx_orders_status (status)`가 있다고 가정한다.

```
-- 적을 때: user_id = 42 (50건)
Index Scan using idx_orders_user on orders  (cost=0.42..199.12 rows=50 width=40)
  Index Cond: (user_id = 42)

-- 중간: status = 'REFUNDED' (1%, 1만 건)
Bitmap Heap Scan on orders  (cost=112.00..6900.00 rows=10000 width=40)
  Recheck Cond: (status = 'REFUNDED'::text)
  ->  Bitmap Index Scan on idx_orders_status  (cost=0.00..109.50 rows=10000 width=0)
        Index Cond: (status = 'REFUNDED'::text)

-- 많을 때: status = 'PAID' (70%, 70만 건)
Seq Scan on orders  (cost=0.00..25040.00 rows=700000 width=40)
  Filter: (status = 'PAID'::text)
```

70%일 때 인덱스가 있는데도 `Seq Scan`인 건, 2단계에서 본 대로 테이블에 70만 번 건너뛰며 가느니 12,500장을 순서대로 한 번 읽는 게 싸서 DB가 일부러 고른 것이다.

#### 중간일 때: Bitmap

```
1. Bitmap Index Scan: 인덱스에서 맞는 항목의 행 위치를 전부 모은다
     (13,7) (900,12) (13,2) (4012,5) (900,3) ...
2. 페이지 번호 순서로 정리한다. 같은 페이지는 하나로 합친다
     p13 → p900 → p4012 → ...
3. Bitmap Heap Scan: 테이블을 페이지 순서대로, 페이지당 한 번씩 읽는다
```

2단계에서 본 인덱스의 약점(테이블을 건너뛰며 오가고 같은 페이지를 여러 번 간다)을 줄이는 방법이다. 1만 건이면 "1만 번 건너뛰며 오가기엔 많고, 12,500장을 다 읽기엔 아깝다"는 판단이다.

- `Recheck Cond`: 맞는 위치가 아주 많으면 행 대신 "이 페이지에 있다"로만 기억할 때가 있어서, 그때는 페이지를 읽으며 조건을 다시 확인한다는 표시다.
- 대가는 인덱스의 정렬 순서를 잃는다는 것이다. 페이지 순서로 읽으니 `ORDER BY`가 있으면 `Sort`가 따로 붙는다.

| 맞는 행 | DB가 고르는 계획 | 이유 |
| --- | --- | --- |
| 적음 | `Index Scan` | 테이블에 몇 번만 가면 된다 |
| 중간 | `Bitmap Index Scan` → `Bitmap Heap Scan` | 위치를 모아 페이지 순서로 한 번씩 읽는다 |
| 많음 | `Seq Scan` | 순서대로 한 번 다 읽는 게 제일 싸다 |

셋은 실행 중에 바뀌는 게 아니라, 실행 전에 예상 행 수로 각각의 비용을 계산해 보고 처음부터 하나를 고르는 것이다. 테이블이 아주 작을 때도 같은 이유로 풀 스캔을 고른다.

그래서 `Seq Scan`이 보인다고 다 문제는 아니다. 예상 rows가 실제와 맞고 행이 정말 많다면 제대로 고른 것이고, 예상이 크게 틀렸다면 2절의 통계 문제다.

### 4. 쓰고 싶어도 못 쓰는 경우: 컬럼을 가공하면 안 된다

인덱스는 컬럼에 저장된 값 그대로의 순서로 줄 서 있다. 조건에서 컬럼 값을 가공하면, 가공한 결과의 순서는 인덱스가 모르니 시작점을 정할 수 없다.

#### 경우 1. 컬럼에 함수나 연산을 씌울 때

```sql
EXPLAIN SELECT * FROM orders WHERE DATE(created_at) = '2026-12-01';
```

```
Seq Scan on orders  (cost=0.00..27540.00 rows=5000 width=40)
  Filter: (date(created_at) = '2026-12-01'::date)
```

`idx_orders_created (created_at)`가 있어도 못 쓴다. 인덱스에 있는 건 `2026-12-01 09:13:22` 같은 시각 값이고 `DATE()` 결과는 없어서, 100만 건을 다 읽으며 행마다 `DATE()`를 계산해 비교한다.

컬럼은 그대로 두고 값 쪽을 범위로 바꾸면 쓴다.

```sql
SELECT * FROM orders
 WHERE created_at >= '2026-12-01' AND created_at < '2026-12-02';
```

```
Index Scan using idx_orders_created on orders  (cost=0.42..1203.10 rows=3300 width=40)
  Index Cond: ((created_at >= '2026-12-01 ...') AND (created_at < '2026-12-02 ...'))
```

| 조건 | 인덱스 | 결과 |
| --- | --- | --- |
| `DATE(created_at) = '2026-12-01'` | 못 쓴다 | 12월 1일 주문 전부 |
| `created_at = '2026-12-01'` | 쓴다 | 정확히 `00:00:00`인 주문만. 틀린 결과다 |
| `created_at >= '2026-12-01' AND created_at < '2026-12-02'` | 쓴다 | 12월 1일 주문 전부 |

"함수를 쓰지 말라"가 아니라 "**컬럼에** 함수를 씌우지 말라"다. 값 쪽 함수는 괜찮다. 둘 다 DB 안에서 계산하지만 몇 번, 무엇을 계산하느냐가 다르다.

| | 값 쪽 `created_at >= now() - INTERVAL '7 days'` | 컬럼 쪽 `created_at + INTERVAL '7 days' >= now()` |
| --- | --- | --- |
| 계산 횟수 | 실행 시작할 때 한 번 | 행마다 100만 번 |
| 결과 | 상수 하나 | 행마다 다른 값 |
| 인덱스 | 그 값으로 자리를 찾아 내려간다 | 결과의 순서를 몰라서 못 쓴다 |

`user_id + 1 = 43`도 `user_id = 42`로 바꾸면 쓴다. 가공한 값으로 꼭 찾아야 한다면 가공한 결과로 인덱스를 만드는 방법(함수 인덱스, 표현식 인덱스)도 있다. 예를 들어 `CREATE INDEX ... ON users (LOWER(email));`을 만들고 조건도 `WHERE LOWER(email) = ...`로 같은 식을 쓴다. 지난 동시성 발표의 MySQL 함수 키 파트가 이것이다.

#### 경우 2. 컬럼과 값의 타입이 다를 때

```sql
WHERE order_no = 20261201001      -- 문자열 컬럼에 숫자를 넘김
WHERE order_no = '20261201001'    -- 문자열로 넘김
```

타입이 다르면 DB가 한쪽을 변환해 비교한다. 바인딩할 때 바뀌는 게 아니라, 비교할 때 **행마다 컬럼 값을 꺼내 넘긴 값의 타입(숫자)으로 바꾼다.** 컬럼에 `CAST()`를 씌운 것과 같아서 경우 1이 된다.

DB가 값 쪽(숫자)을 문자열로 바꾸지 않는 이유는 결과가 틀릴 수 있어서다. 숫자 123과 같다고 볼 문자열이 `'123'`, `'0123'`, `' 123'`처럼 여러 개다. 그리고 컬럼을 숫자로 바꾼 뒤에는 인덱스 순서도 쓸모가 없다.

```
문자열 순서:  '10' < '100' < '9'     ← 앞 글자부터 비교
숫자 순서:     9  <  10   <  100
```

반대 경우는 괜찮다. 숫자 컬럼 `user_id`를 문자열 `'42'`와 비교하면 값 쪽만 한 번 숫자로 바꾸면 된다. 핵심은 "어느 쪽이 변환되느냐"다. 실무에서는 Java에서 `Long`으로 바인딩한 값이 문자열 컬럼과 비교될 때 잘 생기고, 쿼리만 봐서는 티가 안 나서 실행 계획을 보고서야 알아채는 경우가 많다.

#### 경우 3. LIKE가 `%`로 시작할 때

| 패턴 | 인덱스로 좁히는 부분 |
| --- | --- |
| `LIKE '%1001'` | 없음. 시작점이 없다 |
| `LIKE '2026%01'` | 2026으로 시작하는 범위까지. 나머지는 그 범위 안에서 읽으며 확인한다 |
| `LIKE '202612%'` | 202612로 시작하는 범위 |

`%`가 맨 뒤에 있을 때만이 아니라, 맨 앞에 없어서 앞부분이 정해진 만큼 쓴다. `%`가 가운데 있으면 풀 스캔이 아니라 앞부분으로 좁힌 범위 안에서만 확인한다. 3단계의 "앞에서부터 정해진 만큼만 좁힌다"와 같은 원리이고, 앞 단어가 길고 구체적일수록 범위가 좁아진다.

#### 정리

| 조건 | 왜 못 쓰나 | 고치는 법 |
| --- | --- | --- |
| `DATE(created_at) = '12/01'` | 가공한 값은 인덱스에 없다 | `created_at >= '12/01' AND created_at < '12/02'` |
| `user_id + 1 = 43` | 같은 이유 | `user_id = 42` |
| 문자열 컬럼 `= 숫자` | 컬럼 쪽이 변환되면 가공한 것과 같다 | 값의 타입을 컬럼에 맞춘다 |
| `LIKE '%1001'` | 앞부분이 없어서 시작점이 없다 | 앞부분을 정하거나 전문 검색 같은 다른 방법 |
| 복합 인덱스의 앞 컬럼 조건 없음 | 3단계에서 본 대로 시작점이 없다 | 앞 컬럼 조건을 넣거나 순서에 맞는 인덱스 |

한 줄로 줄이면 "컬럼은 가만히 두고 값 쪽을 바꿔라"다.

| DB | 다른 점 |
| --- | --- |
| PostgreSQL | DB가 C 로캘이 아니면 일반 인덱스로는 `LIKE '앞부분%'`도 못 써서, `text_pattern_ops` 같은 연산자 클래스로 만든 인덱스가 필요하다. 문자열 컬럼과 정수를 비교하면 변환 대신 에러를 내는 쪽이다 |
| MySQL | 문자열 컬럼을 숫자와 비교하면 둘 다 부동소수점 수로 바꿔 비교해서, 그 컬럼의 인덱스로 값을 빠르게 찾지 못한다 |
| Oracle | 문자와 숫자를 비교하면 문자 쪽을 숫자로 바꾼다. 컬럼이 문자 쪽이면 컬럼에 변환이 씌워진다 |

### 5. MySQL EXPLAIN은 표 모양이다

MySQL의 기본 EXPLAIN은 들여쓰기 트리가 아니라 테이블 하나당 한 줄짜리 표다. 1절의 세 경우를 중요한 칸만 남기면 이렇다.

| 인덱스 | type | key | key_len | rows | filtered | Extra |
| --- | --- | --- | --- | --- | --- | --- |
| 없음 | `ALL` | NULL | NULL | 996520 | 10.00 | Using where; Using filesort |
| `(user_id)` | `ref` | idx_orders_user | 8 | 50 | 100.00 | Using filesort |
| `(user_id, created_at)` | `ref` | idx_orders_user_created | 8 | 50 | 100.00 | Backward index scan |

**type**: 테이블을 어떻게 읽었나. 위에서 아래로 갈수록 많이 읽는다.

| 값 | 뜻 |
| --- | --- |
| `const` | PK나 유니크 인덱스를 상수와 비교해서 많아야 한 행 |
| `ref` | 인덱스로 `=` 조건에 맞는 행들 |
| `range` | 인덱스로 범위 (`BETWEEN`, `>`, `LIKE '앞%'`) |
| `index` | 인덱스 전체를 처음부터 끝까지 (풀 인덱스 스캔) |
| `ALL` | 테이블 전체 (풀 스캔) |

**key**: 실제로 고른 인덱스. `possible_keys`는 쓸 수 있었던 후보 목록이다. 후보에는 있는데 key가 NULL이면 쓸 수 있었지만 안 골랐다는 뜻(3절)이다.

**key_len**: 복합 인덱스를 몇 번째 컬럼까지 찾는 데 썼나. user_id(`BIGINT`)가 8바이트, created_at(`DATETIME`)이 5바이트(두 컬럼 다 NOT NULL 가정. NULL을 허용하면 컬럼마다 1바이트씩 더 붙는다)라면 `user_id = 42`는 8, `user_id = 42 AND created_at >= '12/01'`은 13이다. 위 표의 세 번째 줄이 8인 건 created_at이 찾는 데가 아니라 정렬에 쓰였기 때문이다.

**rows와 filtered**: rows는 읽을 것으로 예상하는 행 수, filtered는 그중 조건을 통과할 것으로 예상하는 비율(%)이다.

**Extra**

| 값 | 뜻 | PostgreSQL에서는 |
| --- | --- | --- |
| `Using where` | 읽은 뒤 조건을 하나씩 확인했다 | `Filter` |
| `Using filesort` | 정렬 단계가 있다 | `Sort` |
| `Backward index scan` | 인덱스를 거꾸로 읽었다 | `Index Scan Backward` |
| `Using index` | 인덱스만 읽고 테이블에 안 갔다 (커버링) | `Index Only Scan` |
| `Using index condition` | 테이블에 가기 전에 인덱스 안에서 조건을 먼저 확인했다 | 3단계의 "리프에서 거른다" |

`Using filesort`는 "디스크를 썼다"가 아니라 정렬 단계가 있다는 뜻이다. 메모리에서 끝났는지 디스크로 넘쳤는지는 EXPLAIN만으로는 알 수 없다. 정렬용 메모리 한도는 PostgreSQL `work_mem`, MySQL `sort_buffer_size`다.

| 보고 싶은 것 | PostgreSQL | MySQL |
| --- | --- | --- |
| 테이블을 어떻게 읽었나 | `Seq Scan`, `Index Scan`, `Bitmap ...` | `type` |
| 어떤 인덱스를 썼나 | `using 인덱스이름` | `key` (후보는 `possible_keys`) |
| 복합 인덱스를 어디까지 썼나 | `Index Cond`에 나온 조건 | `key_len` |
| 읽고 나서 확인한 조건 | `Filter` | `Extra: Using where` |
| 정렬 단계 | `Sort` | `Extra: Using filesort` |
| 커버링 | `Index Only Scan` | `Extra: Using index` |
| 예상 행 수 | `rows` | `rows` × `filtered` |
| 실제로 실행해서 비교 | `EXPLAIN ANALYZE` | `EXPLAIN ANALYZE` (항상 트리 모양) |

Oracle은 `EXPLAIN PLAN FOR 쿼리` 다음에 `SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);`로 보고, PostgreSQL처럼 들여쓰기 모양이다. `TABLE ACCESS FULL`(풀 스캔), `INDEX RANGE SCAN`(인덱스 범위), `TABLE ACCESS BY INDEX ROWID`(인덱스로 찾고 테이블 가기), `SORT ORDER BY`(정렬) 같은 이름으로 나온다.

PostgreSQL의 `Bitmap`처럼 행 위치를 모아 정렬한 뒤 테이블을 읽는 방식은 MySQL에도 비슷한 최적화(Multi-Range Read)가 있다. 키를 정렬해 PK 순서로 테이블 행을 읽어서 건너뛰는 디스크 읽기를 줄인다.

### 6. 용어를 다 외울 필요는 없다: 먼저 찾을 네 가지

| 먼저 찾을 것 | PostgreSQL | MySQL | 왜 보나 |
| --- | --- | --- | --- |
| 1. 풀 스캔인가 | `Seq Scan` | `type: ALL` | 테이블을 다 읽었나 (1단계) |
| 2. 어떤 인덱스를 탔나 | `using 이름` | `key` | 생각한 인덱스가 맞나 (3단계) |
| 3. 정렬 단계가 있나 | `Sort` | `Using filesort` | 인덱스로 정렬을 못 없앴나 (3단계) |
| 4. 예상과 실제가 맞나 | `rows` vs `actual rows` | `rows` vs `EXPLAIN ANALYZE` | 통계가 틀려서 계획을 잘못 골랐나 (2·4단계) |

처음 보는 이름은 그때 찾아보고, "왜 이걸 보는지"를 기억한다.

## 헷갈렸던 점

| 처음의 생각 | 정리한 내용 |
| --- | --- |
| 예시 쿼리가 상당히 쉬워서 이해는 했다 | 일부러 단계가 2~3개뿐인 쿼리를 골랐다. 실무 계획은 훨씬 길지만 읽는 법(안쪽부터, 테이블 읽는 법, 조건, 비싼 단계)은 같다 |
| 평균 50건이라 50건으로 예상했는데 한 명이 30만 건이라 오래 걸리고, 데이터 크기도 엄청 많이 썼다 | 핵심은 "오래 걸렸다"보다 예상이 틀려서 계획을 잘못 골랐다는 것이다. `Disk: 14112kB`는 데이터 크기가 아니라 정렬하다 쓴 임시 파일이다 |
| `Index Scan`을 탔으면 인덱스로 이미 정렬된 거 아닌가? | `using` 뒤 인덱스 이름을 봐야 한다. `(user_id)` 단일 인덱스라 7번 안이 날짜순이 아니어서 `Sort`가 붙었다. 예시에서 복합 인덱스가 없는 상황이라고 분명히 말하지 않았던 탓도 있다 |
| 정렬하다 데이터가 너무 커서 메모리뿐 아니라 디스크도 빌려 썼다 | 맞다. 여기서 메모리는 DB 메모리 전체가 아니라 정렬 한 번에 쓸 수 있는 한도다(`work_mem`, `sort_buffer_size`) |
| full scan과 seq scan은 다른가? | 같다. 이름만 DB마다 다르다. 풀 인덱스 스캔은 인덱스 전체를 읽는 것이라 다르다 |
| 실행 계획은 가장 안쪽부터 읽는 게 맞나? | 맞다. 다만 요청은 바깥에서 안쪽으로 가서, `Limit`이 다 받으면 안쪽도 멈춘다 |
| 70%가 넘는 데이터는 DB가 Bitmap 형식으로 알아서 변환해 준다 | 70%면 `Seq Scan`이다. Bitmap은 중간 건수일 때 고르고, 변환이 아니라 처음부터 따로 있는 선택지다 |
| 너무 많으면 풀 스캔, 1만 건처럼 줄여 볼 만하면 Bitmap으로 변경된다 | 맞다. 다만 실행 중에 바뀌는 게 아니라 실행 전에 처음부터 고른다 |
| 시간까지 저장된 값을 날짜 단일로 `=` 검색하면 인덱스를 못 쓰고, 수식이 붙으면 성능이 좋지 않다 | 문제는 컬럼에 `DATE()`를 씌운 것이다. 컬럼 쪽에 수식이 붙으면 좋지 않은 정도가 아니라 아예 못 쓰고, 값 쪽 수식은 괜찮다 |
| 값 쪽 수식은 쿼리가 날아갈 때 계산된 값으로 날아가서 괜찮고, `DATE()`는 DB 안에서 작업해서 다르다 | 둘 다 DB 안에서 계산한다. 값 쪽은 한 번 계산해 상수가 되고, 컬럼 쪽은 행마다 계산해야 해서 다르다 |
| 바인딩하면서 값의 타입이 바뀌니까 인덱스를 못 쓴다 | 바인딩할 때 바뀌는 건 없다. 비교할 때 DB가 컬럼 쪽을 바꾼다 |
| 컬럼 쪽을 바꾼다는 게 뭐지? 컬럼의 타입에 맞게 변환하나? | 행마다 컬럼 값을 꺼내 넘긴 값의 타입(숫자)으로 바꾼다. 방향이 반대였다. 바꾼 뒤에는 문자열 순서와 숫자 순서가 달라 인덱스 순서도 쓸모없다 |
| LIKE는 `%`가 맨 뒤에 있을 때만 인덱스 효과가 있다 | 맨 앞에 없어서 앞부분이 정해진 만큼 쓴다. 가운데 있어도 앞부분까지는 범위로 쓴다 |
| `%`가 중간에 있으면 `%` 뒤 값부터는 따로 풀 스캔하면서 읽나? | 풀 스캔이 아니라 앞부분으로 좁힌 범위 안에서만 확인한다 |
| `%단어` → `단어%단어` → `단어%` 순으로 인덱스를 잘 활용한다 | 맞다. `단어%단어`는 앞 단어가 길고 구체적일수록 좋아진다 |
| 이 많은 용어를 외우기는 쉽지 않겠다 | 외울 필요 없다. 풀 스캔인가, 어떤 인덱스인가, 정렬 단계가 있나, 예상과 실제가 맞나, 이 네 가지만 먼저 찾는다 |

### 확인 문제

**문제 1. (5지선다)** `orders`에 주문 100만 건, `idx_orders_created (created_at)` 인덱스가 있다(PostgreSQL). "12월 1일 최근 주문 20건"의 실행 계획을 바르게 읽은 것은?

```
EXPLAIN ANALYZE
SELECT * FROM orders WHERE DATE(created_at) = '2026-12-01' ORDER BY created_at DESC LIMIT 20;

Limit  (cost=27640.10..27640.15 rows=20 width=40) (actual time=210.3..210.4 rows=20 loops=1)
  ->  Sort  (cost=27640.10..27652.60 rows=5000 width=40) (actual time=210.3..210.3 rows=20 loops=1)
        Sort Key: created_at DESC
        ->  Seq Scan on orders  (cost=0.00..27540.00 rows=5000 width=40) (actual time=180.2..209.8 rows=3300 loops=1)
              Filter: (date(created_at) = '2026-12-01'::date)
              Rows Removed by Filter: 996700
Execution Time: 210.5 ms
```

① 실행 계획은 위에서부터 읽으므로, 먼저 20건을 자르고(`Limit`) 정렬한 뒤(`Sort`) 테이블을 읽었다.
② 인덱스가 있는데도 `Seq Scan`인 건, 12월 1일 주문이 전체의 대부분이라 DB가 일부러 풀 스캔을 골랐기 때문이다.
③ `Filter`에 조건이 있고 `Rows Removed by Filter`가 99만 건이니, 100만 건을 다 읽으며 행마다 `DATE()`를 계산해 확인했다. 조건을 `created_at >= '2026-12-01' AND created_at < '2026-12-02'`로 바꾸면 인덱스를 쓸 수 있다.
④ 예상 rows=5000과 실제 rows=3300이 다르므로 통계가 틀린 것이고, `ANALYZE orders`를 실행하면 인덱스를 타게 된다.
⑤ `Sort` 단계가 있다는 건 정렬할 양이 메모리를 넘어서 디스크에 임시 파일을 썼다는 뜻이다.

내 답:

> 3

채점: 통과. ①은 거꾸로라 안쪽 `Seq Scan`부터 실행하고, ②는 맞는 행이 0.3%쯤이라 행이 많아서가 아니라 `DATE()` 때문이고, ④는 2배도 안 되는 차이라 계획을 바꿀 정도가 아니며 통계를 새로 모아도 `DATE()` 조건은 그대로이고, ⑤는 디스크로 넘쳤는지 `Sort Method`가 나와야 안다. 범위로 바꾸면 `created_at` 인덱스를 거꾸로 읽어 `Sort`도 사라진다.

**문제 2. (서술형)** MySQL. `orders.order_no`는 `VARCHAR(20)`이고 유니크 인덱스 `uq_orders_order_no (order_no)`가 있다. 주문 번호로 주문 하나를 찾는 API가 느리고, Java 코드에서는 주문 번호를 `Long`으로 바인딩하고 있었다.

```sql
EXPLAIN SELECT * FROM orders WHERE order_no = 20261201001;
```

| type | key | key_len | rows | filtered | Extra |
| --- | --- | --- | --- | --- | --- |
| `ALL` | NULL | NULL | 996520 | 10.00 | Using where |

1. 무슨 일이 일어났다고 읽을 수 있나? 어느 칸을 보고 판단했나?
2. 유니크 인덱스가 있는데도 이렇게 된 원인은 무엇이고, 어떻게 고칠까?
3. 고친 뒤 `type`, `key`, `rows`는 어떻게 바뀔까?

내 답:

> 1. 이 실행계획은 type 이 all 인걸 보니 풀스캔을 진행하고 있다
> 2. 그 이유는 where 문의 order_no 의 타입 문제이다. 타입이 varchar 로써 텍스트 형식의 값을 기대하고 있지만 검색 조건이 숫자이기 때문에 문제가 될 ㅅ ㅜ있다
> 3. 뭐...단어는 기억이 안나는데 인덱스를 사용할테고 key는 당연히 order_no 가 될것이고 orws 는 특정 주문번호가 달린 1 만 나오지 않을까?

채점:

- 1번은 맞다. `key: NULL`, `rows: 996520`, `Extra: Using where`도 같은 얘기를 한다.
- 2번은 원인은 맞고, 왜 못 쓰는지와 고치는 법이 빠졌다. DB가 행마다 컬럼 쪽을 숫자로 바꿔 비교해서 컬럼에 함수를 씌운 것과 같아진다. 값의 타입을 컬럼에 맞춘다.
- 3번은 맞다. key에는 인덱스 이름 `uq_orders_order_no`가 나오고, 기억 안 난 단어는 `type: const`(유니크 인덱스로 한 행)다. 일반 인덱스였다면 `ref`다.

고치는 법을 덧붙인 답:

> 고치는 방법은 당연히 문자열로 수정하는것 '' 붙여줘야지

채점: 통과. 다듬으면 SQL에 따옴표를 직접 붙이는 게 아니라(SQL 인젝션 위험) 바인딩은 그대로 두고 파라미터 타입을 `String`으로 바꾼다. 주문 번호는 계산할 숫자가 아니라 식별자라 코드에서도 문자열로 다루는 게 맞다.

**문제 3. (5지선다)** `orders`에 100만 건, `idx_orders_status (status)`, `idx_orders_user (user_id)`, `uq_orders_order_no (order_no)`가 있다(PostgreSQL). 인덱스가 있는데도 DB가 생각과 다른 계획을 고르는 경우에 대해 맞는 것은?
① `status = 'PAID'`(70%)가 `Seq Scan`이면 인덱스가 망가진 것이니 다시 만들어야 한다.
② `status = 'REFUNDED'`(1%)에 `Bitmap Index Scan` → `Bitmap Heap Scan`이 나왔다면, 인덱스에서 행 위치를 모아 페이지 순서로 정리한 뒤 테이블 페이지를 한 번씩 읽었다는 뜻이다.
③ DB는 일단 `Index Scan`으로 읽다가 실행 중에 행이 많다 싶으면 `Bitmap Heap Scan`으로 바꾼다.
④ `user_id = 7`의 EXPLAIN ANALYZE에서 예상 rows=50, 실제 rows=300000이 나와도 결과만 맞으면 계획에는 문제가 없다.
⑤ `order_no LIKE '%1001'`은 `%`가 앞에 있어도 뒤쪽 `'1001'`로 인덱스 범위를 좁힐 수 있다.

내 답:

> 2

채점: 통과. ①은 DB가 일부러 고른 것이고, ③은 실행 전에 처음부터 하나를 고르고, ④는 예상이 6,000배 틀려 계획을 잘못 골랐을 가능성이 크며(`ANALYZE`로 통계를 새로 모은다), ⑤는 앞부분이 비어 있어 시작점이 없다.

## 예제와 확인 결과

- 이 PC에는 DB가 없어서 실행 계획은 모두 설명용으로 만든 예시이고 실행하지 않았다. cost, rows, 시간 같은 숫자는 대략이고, 실제 출력은 버전과 설정에 따라 더 많은 줄(병렬 읽기 등)이 붙을 수 있다.
- 2026-12-12에 공식 문서로 확인한 것 (PostgreSQL은 현재 문서인 19와 18 릴리스 노트, MySQL은 8.4, Oracle은 23 문서):
  - PostgreSQL EXPLAIN은 노드마다 시작 비용과 전체 비용, 예상 rows, width를 보여 주고, 비용 단위는 임의 단위로 순차 페이지 읽기를 1로 두는 것이 관례다.
  - PostgreSQL EXPLAIN ANALYZE는 쿼리를 실제로 실행하고 actual time(ms), rows, loops를 보여 준다. 데이터를 바꾸는 문장은 `BEGIN; EXPLAIN ANALYZE ...; ROLLBACK;`으로 보라고 한다. 필터로 제거된 행 수도 나온다.
  - PostgreSQL Bitmap Heap Scan은 인덱스가 찾은 행 위치를 물리적 순서로 정렬해서 읽고, 그 대신 원래 인덱스의 순서는 잃어서 `ORDER BY`에는 정렬이 따로 필요하다.
  - PostgreSQL Sort 노드는 메모리 정렬인지 디스크 정렬인지 보여 주고, `work_mem`은 임시 디스크 파일을 쓰기 전에 정렬 등에 쓰는 메모리 한도(작업 하나 기준)다.
  - PostgreSQL 18부터 EXPLAIN ANALYZE에 BUFFERS가 자동으로 포함되고, hit는 캐시에 있어서 읽기를 피한 블록이다.
  - PostgreSQL 표현식 인덱스(`lower(col)` 등)를 만들 수 있고 그 식을 쓰는 쿼리가 인덱스를 쓸 수 있다.
  - PostgreSQL B-tree는 앞에 고정된 `LIKE 'foo%'`에는 쓸 수 있고 `LIKE '%bar'`에는 못 쓴다. C 로캘이 아니면 `text_pattern_ops` 같은 연산자 클래스로 인덱스를 만들어야 한다.
  - MySQL EXPLAIN의 칸(type, possible_keys, key, key_len, rows, filtered, Extra), key_len으로 복합 키를 몇 부분까지 썼는지 알 수 있다는 것, NULL 허용 컬럼은 key_len이 1 크다는 것, DATETIME이 5바이트(+소수 초)라는 것.
  - MySQL type은 좋은 것부터 나쁜 것 순서이고, const는 PK·유니크 인덱스를 상수와 비교해 많아야 한 행이다.
  - MySQL filesort는 메모리에 다 안 들어갈 때만 임시 디스크 파일을 쓰고, EXPLAIN은 메모리 정렬인지 구분하지 않는다.
  - MySQL EXPLAIN ANALYZE는 쿼리를 실행해 시간과 함께 보여 주고 항상 트리 모양이다.
  - MySQL은 문자열 컬럼과 숫자를 비교하면 그 컬럼의 인덱스로 값을 빠르게 찾지 못한다.
  - MySQL Multi-Range Read는 키를 정렬해 PK 순서로 테이블 행을 읽어 무작위 디스크 읽기를 줄인다.
  - Oracle은 문자와 숫자를 비교하면 문자 데이터를 숫자로 바꾼다. `EXPLAIN PLAN FOR` + `DBMS_XPLAN.DISPLAY`로 보고, `TABLE ACCESS FULL`, `INDEX RANGE SCAN`, `TABLE ACCESS BY INDEX ROWID`, `SORT ORDER BY` 같은 이름이 나온다.
- 문서로 확인하지 못했거나 일반 지식인 것:
  - PostgreSQL `Sort Method: external merge Disk` 문구 자체, `Recheck Cond`가 페이지 단위로만 기억하는 경우와 관련된다는 설명.
  - PostgreSQL에서 문자열 컬럼과 정수를 비교하면 에러가 난다는 것.
  - MySQL `Backward index scan`이 나오는 조건. 문서 설명이 짧아서, 위 예시처럼 `Using index` 없이 나오는지는 확인하지 못했다.
  - MySQL filtered의 기본 예상값(예시의 10.00), MySQL EXPLAIN ANALYZE가 생긴 버전.

## 남은 질문

- 1~4단계를 발표 한 편으로 묶을 때, "내 주문 목록"이 느린 상황에서 출발해 실행 계획으로 원인을 보여 주는 흐름을 어떻게 짤까? (발표 준비)

## 참고 자료

이번 공부는 Claude와 대화로 진행했다(2026-12-11 ~ 12-12).

- [PostgreSQL - Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL - EXPLAIN](https://www.postgresql.org/docs/current/sql-explain.html)
- [PostgreSQL - Combining Multiple Indexes (Bitmap)](https://www.postgresql.org/docs/current/indexes-bitmap-scans.html)
- [PostgreSQL - Resource Consumption (work_mem)](https://www.postgresql.org/docs/current/runtime-config-resource.html)
- [PostgreSQL - Indexes on Expressions](https://www.postgresql.org/docs/current/indexes-expressional.html)
- [PostgreSQL - Index Types (B-Tree and LIKE)](https://www.postgresql.org/docs/current/indexes-types.html)
- [PostgreSQL - Operator Classes](https://www.postgresql.org/docs/current/indexes-opclass.html)
- [PostgreSQL 18 Release Notes](https://www.postgresql.org/docs/18/release-18.html)
- [MySQL 8.4 - EXPLAIN Output Format](https://dev.mysql.com/doc/refman/8.4/en/explain-output.html)
- [MySQL 8.4 - EXPLAIN Statement](https://dev.mysql.com/doc/refman/8.4/en/explain.html)
- [MySQL 8.4 - ORDER BY Optimization](https://dev.mysql.com/doc/refman/8.4/en/order-by-optimization.html)
- [MySQL 8.4 - Type Conversion in Expression Evaluation](https://dev.mysql.com/doc/refman/8.4/en/type-conversion.html)
- [MySQL 8.4 - Multi-Range Read Optimization](https://dev.mysql.com/doc/refman/8.4/en/mrr-optimization.html)
- [MySQL 8.4 - Data Type Storage Requirements](https://dev.mysql.com/doc/refman/8.4/en/storage-requirements.html)
- [Oracle - Data Type Comparison Rules](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqlrf/Data-Type-Comparison-Rules.html)
- [Oracle - Generating and Displaying Execution Plans](https://docs.oracle.com/en/database/oracle/oracle-database/23/tgsql/generating-and-displaying-execution-plans.html)

## 정리 이력

- 2026-12-12: 인덱스 4단계를 공부하고 확인 문제를 통과해 정리했다. 문제 2는 고치는 법을 덧붙여 통과했다. 인덱스 공부 네 단계를 모두 마쳤다.
