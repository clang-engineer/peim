# DB 인덱스 개념지도

인덱스는 탐색 Key로 데이터 접근 범위를 좁혀 필요한 페이지 접근과 디스크 I/O를 줄이는 구조다. 탐색 방식, 실제 Row와의 저장 관계, 인덱스 구성은 서로 다른 분류축이다.

## 0. 전체 구조

```text
DB 인덱스
├─ ① 기본 구조 → Root·Internal·Leaf / Search Key / Entry / Child Pointer / Row Locator
├─ ② 탐색 방식 → B-Tree 계열·T-Tree / Hash / Bitmap / R-Tree
├─ ③ 데이터 저장 관계 → Heap / Clustered / Non-clustered
├─ ④ 인덱스 구성과 활용 → Dense·Sparse / Single·Composite / PK·Unique / Lookup·Covering
├─ ⑤ DBMS별 구현 → SQL Server / InnoDB / PostgreSQL
└─ ⑥ 인덱스 설계 → 접근 패턴 / 데이터 특성 / 구성 / 유지 비용 / 검증
```

## 1. 기본 구조

```text
Search Key
     ↓ 탐색
Internal Entry → Child Pointer
     ↓
Leaf Entry → Row 또는 Row Locator
```

**Node:** Root는 탐색 시작점, Internal Node는 자식 노드로 분기하는 중간 노드, Leaf Node는 자식이 없는 단말 노드다. Root 자체가 Leaf일 수도 있다.

**Search Key:** 탐색 기준이 되는 컬럼 값(복합 키 포함). **Entry:** Key와 탐색 또는 결과 접근에 필요한 정보를 담는 단위다. 결과 엔트리(Record Entry)는 실제 Row 또는 Row Locator와 연결된다.

**Child Pointer:** 하위 노드로 이어지는 참조다. **Row Locator:** 실제 행에 접근하기 위한 물리 위치 식별자 또는 키 참조다. 두 포인터의 목적은 다르다.

Tree의 탐색 경로와 결과 엔트리의 저장 위치는 2절에서, 엔트리가 실제 Row인지 Locator인지는 3절에서 다룬다.

## 2. 탐색 방식

```text
Index 탐색
├─ Tree → 정렬·균형 탐색
│  ├─ B-Tree / B+Tree
│  ├─ B*Tree → 점유율 강화
│  └─ T-Tree → 메모리 환경
├─ Hash → 등가 검색
├─ Bitmap → 비트 연산을 통한 조건 결합
└─ R-Tree → 공간 영역 탐색
```

### 탐색트리의 규칙

```text
탐색트리
├─ Binary Search Tree → 좌·우 분기 / AVL·Red-Black 균형
└─ M-way Search Tree → 여러 Key / 여러 Child
   └─ B-Tree → 균형 + 최소 점유 규칙
```

**탐색 규칙:** 정렬된 Key가 자식 서브트리의 값 범위를 구분한다. 단순히 자식이 여러 개라고 B-Tree인 것은 아니다.

```text
              [20 | 40 | 60]
           /      |       |       \
        <20     20~40   40~60     >60
```

**Fan-out:** 한 노드에서 내려갈 수 있는 자식 수다. DB Page에 Key와 포인터를 많이 담으면 분기 폭을 높여 탐색 높이를 줄일 수 있다. Key가 크면 같은 페이지에 담을 수 있는 엔트리가 감소한다. Page 접근 횟수와 실제 디스크 I/O 횟수는 Buffer Pool 때문에 다르다.

### B-Tree

```text
B-Tree
├─ 탐색 → Key 순서 / 자식 범위
├─ 균형 → 모든 Leaf가 같은 깊이
├─ 점유 → 최소·최대 Key 수
└─ 변경 → Split / Redistribution / Merge
```

차수 m을 최대 자식 수로 정의할 때:

| 노드 | 자식 수 | Key 수 |
|---|---|---|
| Root 이외 내부 노드 | ceil(m/2) ~ m | ceil(m/2)-1 ~ m-1 |
| Root 이외 Leaf | 0 | ceil(m/2)-1 ~ m-1 |
| 내부 Root | 2 ~ m | 1 ~ m-1 |

Leaf인 Root는 예외이며, 차수 정의는 문헌마다 다를 수 있다.

**삽입:** 적절한 Leaf에 Key를 추가하고 용량을 넘으면 분할한다. 가운데 Key를 부모로 올리며 부모도 넘치면 재귀적으로 분할한다.

```text
[10 | 20 | 30] + 25   (최대 3 Key)
→ [10 | 20 | 25 | 30]
→         [20]
          /    \
        [10]  [25 | 30]
```

**삭제:** Leaf에서 제거하거나 내부 Key를 전임·후임 Key로 교체한다. 최소 점유를 위반하면 형제 재분배 또는 병합으로 복구한다. Root 분할·축소로 높이가 달라질 수 있다. 실제 DB는 페이지 크기와 가변 길이 레코드, 동시 접근도 고려한다.

### B+Tree

```text
                 Internal [30 | 50]
                   /       |       \
Leaf:       [10,20] ──→ [30,40] ──→ [50,60]
          Key·결과 Entry / 정렬된 Leaf 연결
```

**역할 분리:** 내부 노드는 탐색 경로를 안내하고 Leaf에는 결과 엔트리가 집중된다. Leaf의 결과는 실제 Row 또는 Row Locator일 수 있으며 Clustered 여부와 구현에 따라 달라진다.

**범위 검색:** 처음 한 번 트리를 탐색해 시작 Key를 찾은 뒤 Leaf 연결을 따라 스캔한다. 같은 페이지의 여러 엔트리는 한 번의 페이지 접근으로 읽을 수 있고, 버퍼에 있으면 디스크 I/O도 발생하지 않는다. Non-clustered Index는 원본 Row에 접근할 때 추가 페이지 접근이 필요할 수 있다.

**Leaf Split:** B-Tree는 분할 기준 Key를 상위로 이동한다. B+Tree의 Leaf 분할에서는 해당 탐색 경계 Key를 상위에 복사하고 결과 엔트리를 Leaf에 남긴다. 내부 노드 분할 규칙은 Leaf 분할과 구분한다.

### B*Tree와 T-Tree

```text
탐색트리 변형
├─ B*Tree → 형제 재분배 우선 / 2→3 분할 / 높은 점유율
└─ T-Tree → 메모리 중심 / 이진 균형 / Node당 여러 Entry
```

| 구조 | 핵심 설계 | 장점·비용 |
|---|---|---|
| B-Tree | 균형·최소 점유 | 높이 제한, 내부에서도 결과 접근 가능 |
| B+Tree | Leaf 집중·연결 | 범위 검색, 내부 Fan-out 증가 가능 |
| B*Tree | 형제 재분배·2→3 분할 | 높은 점유율, 재배치 비용 |
| T-Tree | 이진 균형 및 노드 내 정렬 엔트리 | 메모리 환경에서 활용, 분기 자체는 이진 |

B*Tree는 B+Tree와 다른 개선 축이며 필수 발전 단계가 아니다. T-Tree도 여러 Key를 담지만 분기 수는 이진이다.

### 기타 인덱스

| 구조 | 탐색 방식 | 유리한 조건 |
|---|---|---|
| Hash | 해시값으로 버킷 선택 | 등가 검색; 범위·정렬에 불리 |
| Bitmap | 값별 비트맵을 AND·OR 등으로 결합 | 분석 조건 결합; 잦은 변경 시 비용 고려 |
| R-Tree | 공간 객체의 경계 사각형을 계층화 | 위치·영역 겹침 검색 |

Tree 종류에 따라 지원하는 연산과 비용이 다르다. 제품마다 제공 방식도 다르다.

## 3. 데이터 저장 관계

```text
Table
├─ Heap → 인덱스 키 순으로 조직하지 않은 Row 저장 구조
└─ Clustered → 인덱스 키를 기준으로 Row 조직

Non-clustered Index → 별도의 탐색 구조
                      └─ Row Locator로 Row 접근
```

Heap과 Clustered Table은 Row 조직 방식이고 Non-clustered Index는 별도 검색 구조다. SQL Server의 주요 접근 구조를 예로 들면 다음과 같다.

```text
Heap
Secondary Entry (Key, RID) → Heap의 File:Page:Slot

Clustered Table
Secondary Entry (Key, Clustered Key)
    → Clustered Index 탐색 → Leaf의 Row
```

RID(Row ID)는 File·Page·Slot 등 행의 저장 위치를 나타내고 Clustered Key는 다시 탐색할 논리 키다. Page ID는 영속적 페이지의 식별자이며 Buffer Frame의 위치와는 별개다. 논리 키를 사용하면 페이지 분할 등으로 행의 물리 위치가 달라져도 키가 유지되는 한 보조 인덱스의 Locator를 변경할 필요가 없다. 대신 원본 행 조회 시 트리 탐색이 추가된다. SQL Server Heap의 행 이동에는 Forwarding Record가 생길 수 있다. Clustered Index의 Row 키 순서 조직은 디스크 주소가 연속이라는 뜻은 아니다. 페이지 분할·할당으로 물리적 위치는 떨어질 수 있다.

| 저장·접근 방식 | 검색 | 비용·제약 |
|---|---|---|
| Heap | RID로 접근 | 순차 키 조직 없음, 행 이동 처리 가능 |
| Clustered | Key로 탐색 | 범위 조회에 유리, 키 변경·분할 비용 |
| Non-clustered | 별도 Key로 탐색 후 Locator | 추가 Lookup·공간·갱신 비용 |

| 개념적 조합 | 결과 Entry |
|---|---|
| B-Tree + Clustered | 실제 Row가 내부·Leaf에 위치할 수 있음 |
| B-Tree + Non-clustered | 내부·Leaf의 Locator |
| B+Tree + Clustered | Leaf의 실제 Row |
| B+Tree + Non-clustered | Leaf의 Locator |

이는 개념 비교이며 모든 조합이 실제 제품에 구현되는 것은 아니다.

## 4. 인덱스 구성과 활용

```text
인덱스 구성
├─ 밀도 → Dense / Sparse
├─ 키 구성 → Single / Composite
├─ 제약 → PK / Unique
└─ 질의 접근 → Lookup / Covering
```

**밀도:** Dense는 저장된 모든 탐색 Key 값에 엔트리를 두고, Sparse는 일부 대표 Key에만 엔트리를 둔다. Sparse는 일반적인 정렬 파일 인덱스에서 정렬된 데이터 배치를 전제로 한다.

```text
데이터: [10,20,30] [40,50,60]
Dense:   10 20 30   40 50 60
Sparse:  10         40

50 탐색 → Sparse의 40 위치에서 순차 탐색
```

Dense는 직접 접근에 유리하지만 공간·갱신 비용이 늘고, Sparse는 엔트리 수를 줄이는 대신 추가 탐색이 필요하다.

**키 구성:** Single Index는 하나의 컬럼, Composite Index는 여러 컬럼을 탐색 Key로 사용한다. 일반적인 복합 B-Tree는 선두 컬럼부터 정렬되므로 Key 순서와 조회 조건이 접근 범위를 결정한다.

```text
Index (department, created_at)
├─ department = 'A' → A 범위 탐색
├─ department = 'A' AND created_at >= 날짜 → 더 좁은 범위
└─ created_at >= 날짜 → 선두 조건이 없어 효율 저하 가능
```

선두 컬럼이 없다고 인덱스 사용이 항상 불가능한 것은 아니며 Skip Scan 등 구현별 차이가 있다.

**PK와 Unique:** PK는 논리적 식별 제약, Unique는 값의 유일성 제약이다. Clustered는 저장 구조이므로 동일한 분류축이 아니다. SQL Server에서는 PK와 별개로 Clustered Index를 선택할 수 있다.

**Covering Index:** 특정 질의에 필요한 컬럼(조건·결과 등)을 인덱스에서 모두 얻어 원본 행 Lookup을 피할 수 있는 성질이다. Clustered/Non-clustered는 실제 Row의 저장 구조, Covering/Non-covering은 질의와 인덱스의 관계다. 같은 Non-clustered Index라도 질의에 따라 Covering 여부가 달라진다.

```text
users (id, name, age, department)

Clustered Index (id)       → 리프: [1004, Kim, 40, R&D]
Non-clustered (name, age)  → 리프: [Kim, 40, 1004]

SELECT age FROM users WHERE name = 'Kim'
 → Non-clustered 탐색 → age 획득 (Covering)

SELECT department FROM users WHERE name = 'Kim'
 → Non-clustered 탐색 → id 획득
 → Clustered Index 탐색 → department 획득 (Non-covering)

SELECT department FROM users WHERE id = 1004
 → Clustered Index 직접 탐색 → department 획득
```

Clustered Index의 리프는 실제 Row이므로 일반 컬럼 조회를 위해 별도 인덱스를 다시 탐색할 필요가 없다. Heap에서는 RID Lookup, Clustered Table에서는 Key Lookup으로 원본 행에 접근할 수 있다(SQL Server 명칭). 트리 탐색 횟수는 디스크 I/O 횟수와 같지 않다.

포함 컬럼을 늘리면 읽기 비용을 줄일 수 있지만 저장량·쓰기 비용이 늘어난다. DBMS의 가시성 검사나 추가 접근 여부도 고려한다.

## 5. DBMS별 구현

```text
DBMS
├─ SQL Server → Heap / Clustered Table
│  └─ Non-clustered → RID / Clustered Key
├─ InnoDB → Clustered PK 기반 저장
│  └─ Secondary Index → Clustered Key
└─ PostgreSQL → Heap + Index
   └─ Index → TID / CLUSTER로 물리 재배치
```

**SQL Server:** Clustered Index의 Leaf가 실제 Row의 저장 구조이며 일반적으로 테이블당 하나다. 비클러스터드 인덱스는 Heap이면 RID, Clustered Table이면 Clustered Key로 연결된다.

**InnoDB:** 기본키 → 모든 키 컬럼이 NOT NULL인 첫 번째 Unique Index → 내부 생성 Row ID 순으로 Clustered Key를 선택한다. Secondary Index는 Clustered Key를 참조한다.

**PostgreSQL:** Heap에 Row를 저장하고 인덱스가 TID로 참조한다. CLUSTER는 인덱스 순서에 맞춰 재배치하지만 이후 변경에도 정렬 상태를 지속적으로 유지하는 구조는 아니다.

## 6. 인덱스 설계

```text
인덱스 설계 — 무엇을 고려하는가?
├─ 접근 패턴 → WHERE / JOIN / ORDER BY
├─ 데이터 특성 → 카디널리티·선택도·분포
├─ 인덱스 구성 → 유형·복합 키 순서·Covering
├─ 유지 비용 → 저장 공간·갱신 비용
└─ 효과 검증 → 실행 계획·접근 비용
```

카디널리티(컬럼의 서로 다른 값 수)와 선택도(조건을 만족하는 행의 비율)를 구분한다. 조회 비율이 높거나 테이블이 작으면 Table Scan이 유리할 수 있다. 낮은 카디널리티만으로 인덱스의 효과를 판단하지 않는다.

인덱스는 읽기 비용을 줄이는 대신 저장 공간과 INSERT·UPDATE·DELETE 시 유지 비용을 추가한다. 실제 실행 계획과 부하를 비교해 필요한 인덱스를 선정한다.

← [DBMS 내부 구조와 성능](04-DBMS-내부구조와-성능.md)

## 참고 자료

- [OpenDSA B-Tree](https://opendsa-server.cs.vt.edu/ODSA/Books/CS3/html/BTree.html)
- [NIST B*Tree](https://xlinux.nist.gov/dads/HTML/bstartree.html)
- [T-Tree original paper](https://www.vldb.org/conf/1986/P294.PDF)
- [Dense·Sparse Index](https://cse.hkust.edu.hk/~leichen/courses/DSAA5012/Lectures/L12Indexing1.pdf)
- [PostgreSQL Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html)
- [SQL Server Index Architecture and Design Guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)
- [InnoDB Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)
