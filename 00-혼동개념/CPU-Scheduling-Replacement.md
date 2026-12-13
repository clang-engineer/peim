# CPU 스케줄링과 메모리 교체 알고리즘

## 1. 전체 비교

```text
한정된 자원 관리
├─ CPU Scheduling — 누구를 실행할까?
│  ├─ 기본 → FCFS / SJF / SRTF / RR / Priority
│  ├─ 다중 큐 → MLQ / MLFQ
│  └─ 실시간 → RM / EDF
└─ Page Replacement — 무엇을 내보낼까?
   ├─ FIFO / LRU / OPT
   └─ 추가 비교 → LFU (캐시 등에도 사용)
```

## 2. 알고리즘 한눈에 비교

| CPU 스케줄링 | 선택 기준 | 페이지·캐시 교체 | 희생 기준 |
|---|---|---|---|
| FCFS | 먼저 도착한 작업 | FIFO | 먼저 적재된 항목 |
| SJF | 실행 시간이 짧은 작업 | LRU | 가장 오래 미참조 |
| SRTF | 잔여 실행 시간이 짧은 작업 | LFU | 사용 빈도가 가장 낮음 |
| RR | 시간 할당량에 따른 순환 | OPT | 미래에 가장 늦게 참조 |
| Priority | 높은 우선순위 | — | — |
| MLQ | 고정 큐별 정책 | — | — |
| MLFQ | 실행 특성에 따른 큐 이동 | — | — |
| RM | 짧은 반복 주기 우선 | — | — |
| EDF | 가까운 마감시간 우선 | — | — |
| HRRN (추가) | 높은 응답률 | — | — |

좌우 열은 독립적인 목록이다. FCFS와 FIFO의 순서 기준 외에는 행별 대응 관계를 뜻하지 않는다. 기존 개념지도에 없는 LFU·HRRN은 혼동 방지를 위한 추가 비교다.

## 3. 약어와 분류

| 약어 | 전체 명칭 | 분류 |
|---|---|---|
| FCFS | First Come First Served | 비선점 |
| SJF | Shortest Job First | 비선점 |
| SRTF | Shortest Remaining Time First | 선점 |
| RR | Round Robin | 선점 |
| HRRN | Highest Response Ratio Next | 비선점 |
| MLQ | Multi-Level Queue | 다중 큐 |
| MLFQ | Multi-Level Feedback Queue | 다중 큐 |
| RM | Rate Monotonic | 실시간 |
| EDF | Earliest Deadline First | 실시간 |
| FIFO | First In First Out | 교체 |
| LRU | Least Recently Used | 교체 |
| LFU | Least Frequently Used | 교체 |
| OPT | Optimal Page Replacement | 교체 |

Priority는 선점·비선점 모두 가능하다. 다중 큐·실시간은 선점 여부와 별도의 분류축이다.

## 4. 백지복습

- CPU 스케줄링과 페이지 교체 알고리즘을 각각 인출한다.
- FCFS와 FIFO는 각각 무엇을 선택하는가?
- LRU와 LFU는 최근 사용 시점과 사용 빈도 중 무엇을 기준으로 하는가?

**CPU는 실행 대상 선택, 메모리·캐시는 교체 대상 선택.**

관련 학습: [실행 모델과 CPU 배분](../02-운영체제/01-실행모델-CPU-배분.md) · [메모리 관리](../02-운영체제/03-메모리-관리.md)
