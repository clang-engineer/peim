# 인덱스와 데이터 저장 구조 개념지도

Tree 종류는 탐색 구조를, Clustered 여부는 인덱스와 실제 Row의 저장 관계를 나타낸다. 두 분류축은 독립적이다.

## 0. 전체 구조

```text
인덱스와 데이터 저장 구조
├─ ① 인덱스 구조 — 무엇을 탐색하는가?
│  └─ Key / Entry / Child Pointer / Row Locator
├─ ② Row 조직 — 실제 Row는 어디에 있는가?
│  └─ Heap / Clustered / Non-clustered
├─ ③ 인덱스 활용 — 접근 비용을 어떻게 줄이는가?
│  └─ PK / Lookup / Covering
└─ ④ 구현 차이 — DBMS마다 어떻게 배치하는가?
   └─ SQL Server / InnoDB / PostgreSQL
```

## 1. 인덱스 구조

```text
Search Key
     ↓ 탐색
Internal Entry → Child Pointer
     ↓
Leaf Entry → Row 또는 Row Locator
```

**Search Key:** 탐색 기준이 되는 컬럼 값(복합 키 포함). **Entry:** Key와 탐색 또는 결과 접근에 필요한 정보를 담는 단위다.

**Child Pointer:** 하위 노드로 이어지는 참조다. **Row Locator:** 실제 행에 접근하기 위한 물리 위치 식별자 또는 키 참조다. 두 포인터의 목적은 다르다.

B-Tree는 내부에도 결과 엔트리를 둘 수 있고 B+Tree는 Leaf에 결과 엔트리를 집중시킨다. 어느 경우나 그것이 실제 Row인지 Locator인지는 별도 분류다.

→ [탐색트리와 DB 인덱스](탐색트리와-DB인덱스-BTree-BPlusTree-BStarTree-TTree.md): 탐색·균형·분할 규칙.

## 2. Row 조직

```text
Table
├─ Heap → 인덱스 키 순으로 조직하지 않은 Row 저장 구조
└─ Clustered → 인덱스 키를 기준으로 Row 조직

Non-clustered Index → 별도의 탐색 구조
                      └─ Row Locator로 Row 접근
```

SQL Server의 주요 접근 구조를 예로 들면 다음과 같다.

```text
Heap
Secondary Entry (Key, RID) → Heap의 File:Page:Slot

Clustered Table
Secondary Entry (Key, Clustered Key)
    → Clustered Index 탐색 → Leaf의 Row
```

RID는 행의 물리 위치를 나타내고 Clustered Key는 다시 탐색할 논리 키다. SQL Server Heap의 행 이동에는 Forwarding Record가 생길 수 있다. Clustered Index의 Row 키 순서 조직은 디스크 주소가 연속이라는 뜻은 아니다. 페이지 분할·할당으로 물리적 위치는 떨어질 수 있다.

| 조직 | 검색 | 비용·제약 |
|---|---|---|
| Heap | RID로 접근 | 순차 키 조직 없음, 행 이동 처리 가능 |
| Clustered | Key로 탐색 | 범위 조회에 유리, 키 변경·분할 비용 |
| Non-clustered | 별도 Key로 탐색 후 Locator | 추가 Lookup·공간·갱신 비용 |

## 3. 인덱스 활용

```text
분류축
├─ 탐색 구조 → B / B+
├─ Row 저장 관계 → Clustered / Non-clustered
├─ 제약 → PK / Unique
└─ 질의 접근 → Lookup / Covering
```

| 개념적 조합 | 결과 Entry |
|---|---|
| B-Tree + Clustered | 실제 Row가 내부·Leaf에 위치할 수 있음 |
| B-Tree + Non-clustered | 내부·Leaf의 Locator |
| B+Tree + Clustered | Leaf의 실제 Row |
| B+Tree + Non-clustered | Leaf의 Locator |

이는 개념 비교이며 모든 조합이 실제 제품에 구현되는 것은 아니다. PK는 논리적 식별 제약이고 Clustered는 저장 구조다. SQL Server에서는 PK와 별개로 Clustered Index를 선택할 수 있다.

**Covering Index:** 특정 질의에 필요한 컬럼을 인덱스에서 모두 얻어 원본 행 Lookup을 피할 수 있는 성질이다. 질의에 따라 달라진다.

```text
SELECT name FROM users WHERE email = ?
(email)        → Index 탐색 + Row Lookup
(email, name)  → Index에서 결과 획득 가능
```

포함 컬럼을 늘리면 읽기 비용을 줄일 수 있지만 저장량·쓰기 비용이 늘어난다. DBMS의 가시성 검사나 추가 접근 여부도 고려한다.

## 4. DBMS별 구현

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

**InnoDB:** 기본키를 Clustered Index로 사용하고 Secondary Index에 Clustered Key를 저장한다. 적절한 명시적 키가 없으면 내부 생성 키가 사용될 수 있다.

**PostgreSQL:** Heap에 Row를 저장하고 인덱스가 TID로 참조한다. CLUSTER는 인덱스 순서에 맞춰 재배치하지만 이후 변경에도 정렬 상태를 지속적으로 유지하는 구조는 아니다.

← [DBMS 내부 구조와 성능](03-DBMS-내부구조와-성능.md)
