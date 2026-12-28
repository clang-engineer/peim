# DBMS 내부 구조와 성능 개념지도

DBMS는 SQL을 실행계획으로 변환하고, 저장 구조와 버퍼를 이용해 데이터를 처리한다. 성능 관리는 전 과정의 비용을 개선한다.

## 0. 전체 구조

```text
DBMS 내부 구조와 성능
├─ ① 질의 처리 — 요청을 어떻게 실행하는가?
│  ├─ Parser / Preprocessor / Optimizer / Executor
│  └─ Optimizer → 결정 대상(Access Path·Join Order·Algorithm) / 결정 방법(RBO·CBO)
├─ ② 데이터 접근 — 어떻게 찾고 읽는가?
│  ├─ 접근 경로 → 테이블 기반 / 인덱스 기반
│  └─ 인덱스 → 탐색 구조 / 클러스터링 / 밀도 / 키 구성 / 질의 활용
├─ ③ 저장 및 버퍼 관리 — 어떻게 배치하고 관리하는가?
│  ├─ 저장 계층 → File·Page·Record
│  ├─ 파일 조직 → Heap·Sequential·Hash
│  ├─ 저장 레이아웃 → Row·Column
│  ├─ 데이터 분할 → Partition / Pruning
│  └─ 버퍼 관리 → Buffer Pool / Hit·Miss / 교체 / Dirty Page·Flush
└─ ④ 성능 관리 — 처리 비용을 어떻게 개선하는가?
   └─ 측정 / 분석 / SQL·Schema·System Tuning / 검증
```

### DBMS 구성과 연결

```text
SQL
 ↓
Query Engine
├─ Parser / Preprocessor
├─ Optimizer ← 통계 / Index / Partition 정보
└─ Executor → 실행계획의 연산 수행
       ↕ 데이터 접근
Storage 영역
├─ Index Manager → 인덱스 관리
├─ Buffer Manager → Buffer Pool 관리
└─ File Manager → File / Page / Record 관리

성능 관리 → 전체 영역의 병목 개선
```

질의·저장 영역의 개념적 구성도이며, 실제 모듈 경계는 DBMS마다 다르다. 트랜잭션·회복은 별도 지도에서 다룬다.

## 1. 질의 처리

SQL은 원하는 결과를 기술하므로 DBMS가 실행 방법을 결정해야 한다.

```text
질의 처리
├─ 질의 처리 과정 → 해석·검증·변환 / 최적화 / 실행
└─ Optimizer: 실행계획과 JOIN → 결정 대상 / 결정 방법
```

### 질의 처리 과정

```text
SQL
 ↓
Parser       → 구문 해석
 ↓
Preprocessor → 유효성 검증
 ↓ 논리적 계획·질의 변환
Optimizer    → 실행계획 결정
 ↓ 실행계획
Executor     → 실행계획 수행
 ↕
Storage 영역
```

**해석·검증:** Parser는 문법을, Preprocessor는 객체·컬럼 참조 등을 검사한다. 권한 확인·질의 변환의 위치는 DBMS마다 다르다.

**논리·물리 계획:** 관계대수에 기반한 논리적 질의계획을 바탕으로 물리적 실행전략을 선택한다. Rewriting은 질의의 의미를 유지하며 표현을 변환한다.

**실행:** Executor는 실행계획 연산자를 수행하며 저장 영역에서 데이터를 읽거나 변경한다.

### Optimizer: 실행계획과 JOIN

```text
Optimizer
├─ 결정 대상 — 무엇을 결정하는가?
│  ├─ Access Path → 읽는 방법
│  ├─ Join Order → 결합 순서
│  └─ Join Algorithm → 결합 방식
│     └─ Nested Loop / Hash / Sort Merge
└─ 결정 방법 — 어떻게 결정하는가?
   ├─ RBO → 규칙 기반
   └─ CBO → 비용 기반
      └─ Statistics / Selectivity / Cardinality / Cost
```

**Access Path:** 조건과 데이터 분포에 따라 Table Scan, Index Scan 등의 접근 경로를 선택한다.

**Join Order:** 여러 테이블의 결합 순서에 따라 중간 결과의 크기와 처리 비용이 달라진다.

**Join Algorithm:**

| 알고리즘 | 동작·유리한 조건 | 주요 비용 |
|---|---|---|
| Nested Loop | 외부(Outer) 행마다 내부(Inner)를 탐색. 작은 Outer + 빠른 Inner 접근 | 반복 Lookup |
| Hash Join | Build 입력으로 해시 테이블을 만들고 Probe 입력의 Key로 탐색·매칭. 등가 JOIN | 해시 생성, 메모리 부족 시 Spill |
| Sort Merge Join | 두 정렬 입력의 Key를 순차 비교·전진 | 정렬, 중복 Key 그룹 처리 |

논리적 JOIN 종류(Inner/Outer 등)와 실행 알고리즘은 다른 분류다.

**선택 기준:** RBO(Rule-Based Optimizer)는 정해진 규칙을, CBO(Cost-Based Optimizer)는 통계 기반 비용 추정을 활용한다. 선택도(Selectivity)는 조건을 만족하는 비율, 카디널리티(Cardinality)는 여기서 예상 행 수를 뜻한다.

```text
Statistics (행 수·NDV·히스토그램·NULL 비율)
    ↓
Selectivity (조건 만족 비율)
    ↓
Estimated Cardinality (예상 행 수)
    ↓
Cost (I/O·CPU·정렬·메모리) → 후보 비교
    ↓
Execution Plan
```

**추정:** 100만 행에 선택도 0.01을 적용하면 예상 행 수는 1만 행이다. NDV(Number of Distinct Values)는 서로 다른 값의 수다. 통계 노후화·컬럼 상관관계로 추정 오차가 커질 수 있다. Cost는 DBMS 내부의 상대적 추정치이지 실측 시간은 아니다.

## 2. 데이터 접근

Optimizer가 접근 경로를 선택하면 Executor가 그 경로로 데이터를 읽는다.

```text
데이터 접근
├─ 접근 경로 → 테이블 기반 / 인덱스 기반
└─ 인덱스 → 탐색 구조 / 클러스터링 / 밀도 / 키 구성 / 질의 활용
```

### 2.1 접근 경로

| 방식 | 동작 |
|---|---|
| 테이블 기반 | 전체 스캔(Table Scan) 또는 Hash 파일의 직접 탐색(지원 엔진) |
| 인덱스 기반 | 검색 키로 인덱스를 탐색하고 필요한 경우 원본 행에 접근 |

소수 행을 찾을 때는 인덱스 탐색이, 많은 행을 읽을 때는 순차 스캔이 유리할 수 있다. 인덱스 기반 접근은 Index Scan·Seek·Index-only Scan 등으로 구현되며, Hash 인덱스도 인덱스 기반 접근에 해당한다.

```text
Executor → 선택된 접근 경로
  ├─ 테이블 탐색 ─────────────────┐
  └─ 인덱스 탐색 → 필요하면 행 Lookup ┤
                                  ↓ 페이지 요청
                            Buffer Manager
                            ├─ Hit  → 메모리
                            └─ Miss → 저장장치에서 적재
```

### 2.2 인덱스

전체 데이터를 순회하는 비용을 줄이기 위해 검색 키와 데이터 위치를 연결하는 탐색 구조를 사용한다.

```text
Index
├─ 탐색 구조 — 어떻게 탐색하는가?
│  ├─ B-Tree·B+Tree·B*Tree
│  │  └─ B-Tree/B+Tree 차이 → 결과 엔트리의 노드 위치
│  └─ Hash / Bitmap / R-Tree
├─ 클러스터링 — 실제 Row와 어떤 관계인가?
│  └─ Clustered / Nonclustered
├─ 인덱스 밀도 — 어떤 키 값에 엔트리를 두는가?
│  └─ Dense / Sparse
├─ 키 구성 — 어떤 컬럼 조합으로 구성하는가?
│  └─ Single / Composite
└─ 질의 활용 — 인덱스만으로 결과를 얻을 수 있는가?
   └─ Covering / Non-covering
```

**탐색 구조:** B-Tree 계열은 한 페이지에 여러 키와 포인터를 담아 분기 폭(Fan-out)을 높이고 탐색 높이를 줄인다. 분할·재분배·병합으로 균형을 유지한다.

- B-Tree: 내부 노드에도 결과 엔트리 저장.
- B+Tree: 내부 노드는 탐색 경계 키와 Child Pointer, 리프는 결과 엔트리(Row 또는 Row Locator와 검색 키)를 저장.
- B*Tree: 형제 재분배와 2→3 분할로 노드 점유율 향상.

```text
                 [30 | 50]         ← 내부 노드
                /    |    \
리프:     [10,20] → [30,40] → [50,60]
```

B+Tree는 시작 키를 찾은 뒤 연결된 리프를 순차적으로 읽으므로 범위 검색에 유리하다. 페이지 접근이 항상 디스크 I/O를 뜻하지는 않으며, 원본 행 Lookup 비용도 고려해야 한다.

Hash는 등가 검색, Bitmap은 조건 결합, R-Tree는 공간 탐색에 유리하다.

**클러스터링:** 대표적인 B+Tree 기반 Row Store에서 Clustered Index의 리프는 실제 Row를 키 순으로 조직한다. Heap Table은 키 순서로 조직하지 않는다. Nonclustered Index는 검색 키와 Row Locator를 저장한다. Heap Table도 Nonclustered Index를 가질 수 있다. 구현과 물리 배치는 DBMS마다 다르다.

```text
Nonclustered Index 탐색
 └─ 리프 엔트리 (검색 키 + Row Locator + 선택적 추가 컬럼)
     ├─ 질의에 필요한 컬럼 충분 → 결과 획득 (Covering)
     └─ 부족 → 원본 행 Lookup
         ├─ Heap의 RID → 데이터 페이지·슬롯 접근
         └─ Clustered Key → Clustered Index 재탐색 → 리프의 Row

Clustered Index 직접 탐색 → 리프의 Row
```

RID(Row ID)는 페이지·슬롯 등의 저장 위치, Clustered Key는 행을 다시 찾기 위한 논리 키다. 위 경로는 SQL Server의 대표적인 구현이며 트리 탐색 횟수와 디스크 I/O 횟수는 다르다.

**인덱스 밀도:** Dense는 모든 탐색 키 값에, Sparse는 정렬된 데이터의 일부 대표 키에 엔트리를 둔다.

**키 구성:** 복합 인덱스(Composite Index)는 키 순서에 따라 탐색 범위가 달라진다.

**질의 활용:** Covering은 질의에 필요한 컬럼을 인덱스에서 모두 얻어 원본 행 Lookup을 생략할 수 있는 성질이다. 저장 구조의 분류와 달리 질의에 따라 달라진다. 가시성 검사 등으로 추가 접근할 수 있다.

→ [DB 인덱스](DB-인덱스.md): B-Tree·B+Tree·B*Tree 비교, 분할·병합, Lookup·Covering 및 DBMS별 구현.

## 3. 저장 및 버퍼 관리

데이터의 물리적 배치와 메모리 캐싱은 접근 비용을 결정한다.

```text
저장 및 버퍼 관리
├─ 저장 계층 — 어떤 단위로 구성하는가?
│  └─ File > Page > Record (대표적 페이지 기반 구조)
├─ 파일 조직 — 레코드 위치를 어떻게 정하는가?
│  └─ Heap / Sequential / Hash
├─ 저장 레이아웃 — 어떤 값을 함께 저장하는가?
│  └─ Row Store / Column Store
├─ 데이터 분할 → Partition / Pruning
└─ 버퍼 관리 → 캐싱 / 교체 / Flush
```

### 3.1 저장 계층

레코드는 개별 데이터의 저장 단위, 페이지는 대표적인 저장·버퍼 관리 단위, 파일은 영속 저장 단위다. 실제 구성은 엔진마다 다르다.

### 3.2 파일 조직

 레코드의 저장 위치를 결정하는 방식이다.

**Heap:** 정렬 순서가 없어 삽입이 쉽다.

**Sequential:** 키 순서로 배치하여 순차·범위 접근에 유리하다.

**Hash:** 해시값으로 버킷을 정하므로 등가 검색에 유리하지만 범위 검색에는 부적합하다.

키 30, 10, 40, 20의 배치 예시(페이지·빈 공간 관리 생략):

```text
Heap       [30] [10] [40] [20]  (빈 공간)
Sequential [10] [20] [30] [40]  (키 순서)
Hash       Bucket 0: [30]       (Key % 3)
           Bucket 1: [10] [40]
           Bucket 2: [20]
```

Hash 파일 조직은 레코드를, Hash 인덱스는 검색용 엔트리를 배치한다. 같은 버킷·슬롯에 배정되는 서로 다른 키는 충돌한다. 적재율(저장 엔트리 수 / 버킷 또는 슬롯 수)이 높아지면 탐색 비용이 커질 수 있다.

| 충돌 처리 | 동작·비용 |
|---|---|
| Chaining | 같은 버킷에 엔트리를 연결. 추가 공간과 탐색 필요 |
| Linear Probing | 빈 슬롯까지 순차 탐색. 공간 활용은 쉽지만 군집화 발생 가능 |

Linear Probing은 Open Addressing의 한 방식이며, DBMS의 실제 버킷 구현은 다를 수 있다.

파일 조직과 인덱스는 별개로 구성할 수 있다(예: Heap + B+Tree 인덱스). 클러스터드 인덱스처럼 두 역할이 결합되기도 한다.

### 3.3 저장 레이아웃

관계형 모델은 논리적 표현이고, Row/Column Store는 같은 테이블에도 적용할 수 있는 물리적 저장 방식이다.

```text
Row Store     [1, Kim, 30] [2, Lee, 40]
Column Store  ID[1, 2] Name[Kim, Lee] Age[30, 40]
```

| 구분 | Row Store | Column Store |
|---|---|---|
| 유리 | 개별 행 조회·변경 | 일부 열 대량 조회·집계, 압축 |
| 비용 | 일부 열 조회 시 불필요한 값도 읽을 수 있음 | 전체 행 재구성·개별 변경 비용 |
| 대표 용도 | OLTP | OLAP |

실제 성능은 워크로드와 엔진 구현에 따라 달라진다.

### 3.4 데이터 분할

파티션은 큰 테이블이나 인덱스를 일정 기준으로 분할하는 구조다.

```text
파티션
├─ 분할 기준 — 어떤 조건으로 나누는가?
│  └─ Range / List / Hash / Composite
└─ 활용 — 불필요한 접근을 어떻게 생략하는가?
   └─ Partition Key / Partition Pruning
```

**분할 기준:** Range는 값의 구간, List는 명시한 값의 집합, Hash는 해시값에 따라 나눈다. Composite는 여러 분할 방식을 조합한다.

**Partition Pruning(가지치기):** 분할 키와 조회 조건을 비교해 불필요한 파티션을 계획 또는 실행 중 제외한다. 파티션 내부에서도 인덱스를 사용할 수 있다. 여러 노드에 분할·배치하는 Sharding과는 구분한다.

연도별 주문 파티션에서 `WHERE year = 2025`의 예:

```text
2023 [제외] / 2024 [제외] / 2025 [조회] / 2026 [제외]
```

조회 조건으로 대상 파티션을 판별할 수 있어야 프루닝 효과를 얻는다.

**운영:** 기간 단위 Range 파티션은 오래된 데이터 삭제·보관·인덱스 유지보수 범위를 줄인다. 파티션 수가 과도하면 계획·메타데이터 비용이 증가하며, 유일성 제약 등의 구현 범위는 DBMS마다 다르다. 파티션 키는 조회 조건·데이터 분포·관리 주기를 함께 고려한다.

### 3.5 버퍼 관리

저장장치 I/O를 줄이기 위해 페이지를 메모리에 캐시하고 재사용한다.

```text
Buffer Manager
├─ 조회 (Buffer Pool)
│  ├─ Hit  → 해당 Buffer Frame 사용
│  └─ Miss → 저장장치의 Index Page·Data Page를 Frame에 적재
└─ 페이지 관리
   ├─ 공간 부족 → LRU·Clock 계열 등으로 교체 대상 선택
   └─ 변경 페이지 → Dirty Page → Flush (WAL 준수)
```

**Page / Frame:** DB Page는 저장·I/O 관리 단위, Buffer Frame은 메모리에 페이지를 담는 슬롯이다. Page ID와 Frame ID는 별개이며, 데이터와 인덱스 페이지 모두 버퍼 풀에 캐싱할 수 있다.

**교체:** LRU(Least Recently Used)는 가장 오래 사용하지 않은 페이지를, Clock은 참조 정보를 순환 검사해 교체 대상을 선택한다. 사용 중인 페이지는 교체하지 않으며 실제 정책은 엔진마다 다르다.

**변경:** Dirty Page는 메모리에서 변경되어 아직 저장장치에 반영되지 않은 페이지다. WAL(Write-Ahead Logging)은 관련 로그를 데이터 페이지보다 먼저 영속화하는 규칙이다. DBMS 버퍼 풀과 OS 페이지 캐시는 관리 주체가 다르다.

## 4. 성능 관리

질의 처리·데이터 접근·저장 구조에서 발생하는 병목을 측정하고 개선한다.

```text
성능 관리
├─ 측정 — 어디에서 비용이 발생하는가?
│  └─ Latency / TPS / CPU / I/O / Lock Wait
├─ 분석 — 병목의 원인은 무엇인가?
│  └─ 실행계획 / 추정·실측 행 수 / 대기
├─ 개선 — 어떤 수준을 조정하는가?
│  ├─ SQL → 질의 표현·연산
│  ├─ Schema → 인덱스·파티션·저장 구조
│  └─ System → 버퍼·메모리·I/O
└─ 검증 — 개선 효과를 어떻게 확인하는가?
   └─ 동일 조건 재측정 / 부작용 확인
```

**측정:** 대표 워크로드의 지연 시간·처리량(TPS: 초당 트랜잭션 수)과 CPU·I/O·잠금 대기를 확인한다.

**분석:** `EXPLAIN`으로 연산자 트리 형태의 예상 실행계획을 확인한다. 하위 연산자의 결과가 상위 연산자로 전달된다.

```text
Hash Join
├─ Scan orders
└─ Hash
   └─ Scan customers
```

Estimated Rows·Cost와 Actual Rows·Loops·I/O·Spill을 비교한다. Nested Loop는 반복 접근, Hash Join은 Build 크기·메모리, Merge Join은 정렬·중복 Key 처리 비용을 확인한다. 추정 오류 자체가 병목은 아니므로 실제 지연과 자원 사용량을 함께 본다. 실측 통계 및 집계 방식은 제품마다 다르며, PostgreSQL의 `EXPLAIN ANALYZE`는 실제 질의를 실행하므로 변경 질의에 주의한다.

**개선:** 병목의 원인에 맞춰 조정한다.

| 수준 | 대표 기법 |
|---|---|
| SQL | 인덱스 사용이 가능한 검색 조건, JOIN·서브쿼리 개선 |
| Schema | 인덱스·파티션 설계, 반정규화 |
| System | 버퍼·메모리·CPU·저장장치 설정 |

인덱스 추가와 반정규화는 읽기 비용을 줄일 수 있지만 쓰기·공간·정합성 관리 비용이 늘 수 있다.

**검증:** 동일한 워크로드에서 개선 전후를 비교하고 다른 질의와 운영에 미치는 영향도 확인한다.

## 참고 자료

- [PostgreSQL EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL Index Types](https://www.postgresql.org/docs/current/indexes-types.html)
- [SQL Server Index Architecture](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)
