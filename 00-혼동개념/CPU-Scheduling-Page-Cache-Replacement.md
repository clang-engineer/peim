# CPU 스케줄링·페이지 교체·캐시 교체 알고리즘

## 1. 전체 구조

```text
한정된 자원 관리
├─ CPU 배분 → 누구를 실행할까?
│  ├─ 기본 → FCFS / SJF / SRTF / RR / Priority
│  ├─ 다중 큐 → MLQ / MLFQ
│  └─ 실시간 → RM / EDF
├─ RAM 페이지 교체 → 어느 페이지를 내보낼까?
│  └─ FIFO / LRU / OPT
└─ CPU 캐시 교체 → 어느 캐시 라인을 내보낼까?
   └─ FIFO / LRU / Random
```

## 2. 세 영역 비교

| 구분 | CPU Scheduling | Page Replacement | CPU Cache Replacement |
|---|---|---|---|
| 대상 | 실행 주체 | 메모리 페이지 | 캐시 라인 |
| 목적 | CPU 시간 배분 | 물리 프레임 확보 | 캐시 공간 확보 |
| 주체 | OS 스케줄러 | OS 메모리 관리자 | 캐시 하드웨어 |
| 대표 정책 | FCFS·SJF·SRTF·RR 등 | FIFO·LRU·OPT | FIFO·LRU·Random |

## 3. 알고리즘별 적용 영역

| 알고리즘 | CPU 배분 | 페이지 교체 | CPU 캐시 교체 | 판단 기준 |
|---|---|---|---|---|
| FCFS | O | — | — | 먼저 도착 |
| SJF | O | — | — | 짧은 실행 시간 |
| SRTF | O | — | — | 짧은 잔여 실행 시간 |
| RR | O | — | — | 시간 할당량에 따른 순환 |
| Priority | O | — | — | 우선순위 |
| MLQ | O | — | — | 고정 큐 |
| MLFQ | O | — | — | 실행 특성에 따른 큐 이동 |
| RM | O | — | — | 짧은 반복 주기 |
| EDF | O | — | — | 가까운 마감시간 |
| FIFO | — | O | O | 먼저 적재된 항목 |
| LRU | — | O | O | 가장 오래 미참조 |
| OPT | — | O | — | 미래에 가장 늦게 참조 |
| Random | — | — | O | 무작위 |

O는 기존 개념지도에서 다루는 영역을 뜻하며, 다른 영역에 적용 불가능하다는 뜻은 아니다. OPT는 미래 참조를 알아야 하는 이론적 기준이다. 직접 매핑 캐시는 교체 위치가 정해져 있다.

추가 혼동 방지: LFU(Least Frequently Used)는 사용 빈도가 낮은 항목을 교체하는 정책으로 페이지·소프트웨어 캐시 등에서 활용 가능하다. HRRN은 높은 응답률을 우선하는 비선점 CPU 스케줄링이다.

## 4. 약어와 분류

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

## 5. 백지복습

- CPU·페이지·캐시의 관리 대상과 대표 알고리즘을 각각 인출한다.
- FCFS와 FIFO는 각각 무엇을 선택하는가?
- FIFO와 LRU가 페이지와 캐시 양쪽에 등장하는 이유는?
- LRU와 LFU의 기준은 어떻게 다른가?

**CPU는 실행 대상 선택, 페이지와 캐시는 교체 대상 선택.**

관련 학습: [CPU 배분](../02-운영체제/01-실행모델-CPU-배분.md) · [메모리 관리](../02-운영체제/03-메모리-관리.md) · [메모리 계층과 가상 메모리](../01-컴퓨터-구조/02-메모리-계층-가상메모리.md)
