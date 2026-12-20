# 탐색트리와 DB 인덱스 개념지도

탐색 규칙과 균형·점유 규칙은 탐색 경로를 결정한다. DB에서는 페이지의 분기 수와 접근 비용이 중요하다.

## 0. 전체 구조

```text
탐색트리와 DB 인덱스
├─ ① 탐색 구조 — 경로를 어떻게 좁히는가?
│  └─ Binary / M-way / Fan-out
├─ ② B-Tree — 균형과 점유율을 어떻게 유지하는가?
│  └─ Split / Redistribution / Merge
├─ ③ B+Tree — 탐색과 결과 저장을 어떻게 분리하는가?
│  └─ Internal / Leaf / 범위 검색
└─ ④ 다른 구조 — 저장 환경과 목적은 무엇인가?
   └─ B*Tree / T-Tree
```

## 1. 탐색 구조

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

## 2. B-Tree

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

## 3. B+Tree

```text
         [Internal: 탐색 Key·Child Pointer]
                    /        \
Leaf: [10,20] ───→ [30,40] ───→ [50,60]
       Key·결과 Entry / 정렬된 Leaf 연결
```

**역할 분리:** 내부 노드는 탐색 경로를 안내하고 Leaf에는 결과 엔트리가 집중된다. Leaf의 결과는 실제 Row 또는 Row Locator일 수 있으며 Clustered 여부와 구현에 따라 달라진다.

**범위 검색:** 시작 Key를 탐색한 뒤 Leaf 연결을 따라 필요한 범위를 스캔한다.

**Leaf Split:** B-Tree는 분할 기준 Key를 상위로 이동한다. B+Tree의 Leaf 분할에서는 해당 탐색 경계 Key를 상위에 복사하고 결과 엔트리를 Leaf에 남긴다. 내부 노드 분할 규칙은 Leaf 분할과 구분한다.

## 4. 다른 구조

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

→ [인덱스와 데이터 저장 구조](BTree-클러스터드-넌클러스터드-인덱스.md): Leaf 엔트리와 Row Locator 관계.
← [DBMS 내부 구조와 성능](03-DBMS-내부구조와-성능.md)

## 참고 자료

- [OpenDSA B-Tree](https://opendsa-server.cs.vt.edu/ODSA/Books/CS3/html/BTree.html)
- [NIST B*Tree](https://xlinux.nist.gov/dads/HTML/bstartree.html)
- [T-Tree original paper](https://www.vldb.org/conf/1986/P294.PDF)
