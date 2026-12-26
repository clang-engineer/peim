# Java Virtual Thread · Carrier Thread · JVM Scheduling 개념지도

[실행 모델과 CPU 배분](../01-실행모델-CPU-배분.md)의 ULT/KLT 매핑을 Java와 다른 Runtime의 실행 구조에 대입한다.

## 0. 전체 구조

```text
Runtime 실행 모델
├─ ① 실행 단위와 매핑 → Platform / Virtual / Carrier Thread
├─ ② 스케줄링과 대기 → JVM / Kernel / Mount·Unmount
└─ ③ 비교 → Thread Pool / Go / Node.js / Python
```

## 1. 실행 단위와 매핑

```text
Platform Thread ─────────────────┐
                                 ↓ 거의 1:1
Virtual Thread 다수              OS Native Thread (KLT)
        ↓ JVM Scheduler           ↓ Kernel Scheduler
Carrier Platform Thread 다수 ────┘
                                 ↓
                                CPU
```

**Platform Thread:** 일반적으로 OS Native Thread와 1:1 대응한다.

**Virtual Thread:** JVM이 관리하는 경량 실행 단위다. 자신만의 OS Thread를 계속 점유하지 않고 여러 Carrier 위에서 다중화된다.

**Carrier Thread:** Virtual Thread를 실제로 실행하는 Platform Thread의 역할이다. 별개의 종류의 OS Thread가 아니다.

고전적 매핑과 비교하면 Platform Thread는 1:1, Virtual Thread는 M:N 성격이다. 고전 모델과 현대 JVM 구현이 완전히 같다는 의미는 아니다.

## 2. 스케줄링과 대기

```text
VT A → Mount → Carrier 1에서 실행
         ↓ 대기 시 Unmount 가능한 경우
       Carrier 1 해제 → VT B 실행
         ↓ VT A 실행 가능
       사용 가능한 Carrier에 다시 Mount
```

JVM은 어떤 Virtual Thread를 Carrier에서 실행할지 결정한다. 커널은 대응하는 OS Thread를 언제 어느 CPU에서 실행할지 결정한다.

Virtual Thread가 대기할 때마다 Carrier가 반드시 해제되는 것은 아니다. I/O 종류와 JVM 구현에 따라 Carrier도 대기할 수 있다. 따라서 모든 Blocking이 자동으로 비차단화된다고 이해하지 않는다.

## 3. 비교

| 모델 | 실행 단위와 OS 자원의 관계 |
|---|---|
| Fixed Platform Thread Pool | 작업 다수 → 제한된 Worker → OS Thread 1:1 |
| Java Virtual Thread | 작업별 경량 Thread → JVM → 여러 Carrier/OS Thread |
| Go goroutine | Goroutine → Go Scheduler(G·M·P) → 여러 OS Thread |
| Node.js | Callback/Task → Event Loop, 일부 작업은 Worker Pool |
| Python threading | Native Thread 기반, GIL 사용 여부에 따라 Python 코드 병렬성 달라짐 |
| Python asyncio | Coroutine/Task → 협력적 Event Loop |
| Python multiprocessing | 여러 OS Process |

Go의 G는 Goroutine, M은 OS Thread, P는 Go 코드를 실행하기 위한 스케줄러 자원이다. Java Virtual Thread와 Go는 M:N이라는 공통점이 있으나 스케줄러·GC·메모리·배포·생태계 등에서 차이가 있다. OS Thread 절감만으로 Runtime 전환을 판단하지 않는다.

Event Loop는 Thread 매핑과 다른 실행 전략이다. 모든 Runtime을 N:1·1:1·M:N 세 종류로 억지 분류하지 않는다. → [I/O Multiplexing·Event Loop·Reactor](IO-Multiplexing-EventLoop-Reactor.md)
