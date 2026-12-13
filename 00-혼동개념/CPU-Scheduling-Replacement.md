# CPU 스케줄링과 페이지·캐시 교체

## 1. 무엇을 결정하는가?

```text
한정된 자원 관리
├─ CPU 배분 → 누구를 실행할까?
│  └─ Scheduling
│     ├─ 비선점 → FCFS / SJF / HRRN
│     └─ 선점   → RR / SRTF
└─ 저장 공간 확보 → 무엇을 내보낼까?
   └─ Replacement → FIFO / LRU / LFU / OPT
```

## 2. 알고리즘 비교

| CPU 스케줄링 | 기준 |
|---|---|
| FCFS (First Come First Served) | 도착 순서 |
| SJF (Shortest Job First) | 짧은 실행 시간 |
| HRRN (Highest Response Ratio Next) | 높은 응답률 |
| RR (Round Robin) | 시간 할당량에 따른 순환 |
| SRTF (Shortest Remaining Time First) | 짧은 잔여 실행 시간 |

| 교체 정책 | 희생 대상 |
|---|---|
| FIFO (First In First Out) | 먼저 적재된 항목 |
| LRU (Least Recently Used) | 가장 오래 전에 사용한 항목 |
| LFU (Least Frequently Used) | 사용 빈도가 가장 낮은 항목 |
| OPT (Optimal) | 미래에 가장 늦게 사용할 항목 |

교체 알고리즘의 적용 범위는 페이지·캐시 구현에 따라 다르다. 우선순위 스케줄링은 선점·비선점 모두 가능하다.

## 3. 백지복습

- FCFS와 FIFO는 각각 무엇을 선택하는가?
- RR과 LRU·LFU는 왜 다른 영역에 속하는가?

**CPU는 실행 대상 선택, 메모리·캐시는 교체 대상 선택.**

관련 학습: [실행 모델과 CPU 배분](../02-운영체제/01-실행모델-CPU-배분.md) · [메모리 관리](../02-운영체제/03-메모리-관리.md)
