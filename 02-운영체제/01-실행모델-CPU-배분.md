# 실행 모델과 CPU 배분 개념지도

[운영체제 전체 개념지도](00-전체.md)에서 실행 주체의 구성과 상태, CPU 배분 및 실행 전환의 관계를 이해한다.

## 0. 전체 구조

```text
실행 모델과 CPU 배분
├─ ① 실행 단위 — 무엇이 실행되는가?
│  ├─ Process → 주소 공간 / 자원 / PCB
│  ├─ Thread → 실행 흐름 / TCB / Stack / 실행 문맥 / ULT·KLT 매핑
│  └─ 다중 실행
│     ├─ CPU 활용 → Multiprogramming / Multitasking
│     ├─ 실행 단위 → Multi Process / Multithreading
│     ├─ 하드웨어 자원 → Multiprocessing
│     └─ 실행 특성 → Concurrency / Parallelism
├─ ② 상태 전이 — 실행 상태는 어떻게 바뀌는가?
│  └─ New / Ready / Running / Waiting / Terminated
├─ ③ CPU 배분 — 누구에게 CPU를 배정하는가?
│  ├─ 관리 범위 → 장기 / 중기 / 단기 스케줄러
│  ├─ 선점 여부 → 선점 / 비선점
│  ├─ 평가 기준 → 처리량 / 응답시간 / 공정성
│  └─ 알고리즘 → 기본 스케줄링 / 다중 큐 / 실시간
└─ ④ 실행 전환 — 실행 주체와 권한은 어떻게 바뀌는가?
   ├─ 실행 주체 전환 → Dispatch / Context Switch
   └─ 실행 권한 전환 → Mode Switch
```

프로그램이 실행 주체가 되면 상태에 따라 CPU를 기다리거나 실행한다. 단기 스케줄러가 다음 작업을 선택하고 Dispatcher가 실행 제어권을 넘긴다.

## 1. 실행 단위

```text
실행 단위
├─ Process — 실행에 필요한 자원은 무엇인가?
│  ├─ PCB → 관리 정보
│  └─ 독립 가상주소 공간 / 파일 접근 정보 등
├─ Thread — 무엇을 공유하고 독립적으로 유지하는가?
│  ├─ 공유 → Text / Data / Heap 등
│  ├─ 독립 → TCB / 실행 문맥 / Stack
│  └─ 실행 모델 → ULT / KLT / N:1·1:1·M:N
└─ 다중 실행 — 여러 작업을 어떻게 처리하는가?
   ├─ CPU 활용 → Multiprogramming / Multitasking
   ├─ 실행 단위 → Multi Process / Multithreading
   ├─ 하드웨어 자원 → Multiprocessing
   └─ 실행 특성 → Concurrency / Parallelism
```

### Process

**Program:** 저장된 코드와 실행에 필요한 정적 정보.

**Process:** 실행을 위해 주소 공간과 자원을 할당받은 프로그램의 인스턴스. 현재 CPU에서 실행 중이지 않아도 프로세스다.

**PCB(Process Control Block):** PID, 상태, 메모리·자원 등 프로세스 관리 정보를 보관하는 자료구조.

**자원 격리:** 프로세스는 자원 관리와 보호의 경계이며, 기본적으로 독립적인 가상주소 공간을 가진다.

**자원 공유:** 자원을 독점하는 것은 아니다. 운영체제를 통해 같은 물리 메모리(Shared Memory)나 파일을 공유할 수 있다.

**IPC(Inter-Process Communication):** 독립된 프로세스 간 데이터 교환과 협업을 위한 통신 방식이다.

### Thread

**Thread:** 프로세스 내부의 실행 흐름이다. 같은 프로세스의 스레드는 주소 공간과 여러 자원을 공유하지만 각자의 Stack과 실행 문맥을 유지한다.

```text
Process
├─ PCB
├─ 가상주소 공간 → Text(Code) / Data / Heap / 스레드별 Stack
├─ Thread A
│  ├─ TCB → 관리 정보·실행 문맥 관리
│  └─ Stack → 함수 호출 정보 (주소 공간 내)
└─ Thread B
   ├─ TCB → 관리 정보·실행 문맥 관리
   └─ Stack → 함수 호출 정보 (주소 공간 내)
```

**TCB(Thread Control Block):** 스레드 ID, 상태, 실행 문맥 등을 관리하는 자료구조.

**실행 문맥(Context):** 중단된 실행을 재개하기 위한 PC·Register 등의 상태 정보다. PC는 명령어 실행 위치, SP(Stack Pointer)는 Stack의 현재 위치를 가리킨다. TCB 등을 통해 관리하며 실제 저장 위치는 OS 구현마다 다르다.

**Stack:** 함수 호출 시 지역 변수·반환 주소 등을 저장하는 메모리 영역이다.

- 위치: 같은 프로세스의 가상주소 공간 내에 스레드별로 할당된다. 별도 보호 영역이라는 뜻은 아니다.
- TCB와 관계: Stack은 TCB와 별도 영역이며, SP는 Stack의 위치를 가리키는 값이다.
- 문맥 교환: 실행 문맥을 저장·복원하며 Stack 전체를 복사하지 않는다.

스레드마다 PC·Register의 값은 독립적으로 보존되지만 CPU의 물리 레지스터나 TLB를 각각 소유한다는 뜻은 아니다.

| 구분 | Multi Process | Multi Thread |
|---|---|---|
| 자원 | 독립 주소 공간, 필요시 메모리·파일 공유 | 주소 공간·자원 공유 |
| 생성·전환 | 상대적으로 비용이 큼 | 일반적으로 비용이 작음 |
| 격리 | 유리 | 공유 상태 충돌·장애 영향에 주의 |

멀티스레드는 자원 공유로 비용을 줄이며 동시 실행 흐름을 확보한다. 실제 병렬 실행 여부는 CPU 자원과 스레드 구현에 따라 달라진다.

**데이터 교환:** 같은 프로세스의 스레드는 별도의 IPC 없이 공유 주소 공간을 통해 데이터를 교환한다.

**동기화:** 프로세스 간 공유 메모리와 스레드 간 공유 데이터 모두 동시 수정 시 충돌할 수 있다. IPC와 동기화의 상세 원리는 동시성과 자원 공유 영역에서 다룬다.

#### Thread 실행 모델 (ULT·KLT 매핑)

```text
User-level Thread (ULT)
        ↓ Runtime / Thread Library가 매핑
Kernel-level Thread (KLT)
        ↓ Kernel Scheduler가 배분
CPU
```

ULT는 사용자 수준에서 관리하는 실행 단위, KLT는 커널이 관리·스케줄링하는 실행 단위다. 매핑 방식은 ULT와 KLT의 대응 관계를 뜻한다.

| 모델 | 대응 | 병렬성·Blocking | 비용 |
|---|---|---|---|
| Many-to-One (N:1) | 여러 ULT → KLT 1개 | 코어 간 병렬성 제한, KLT 대기 시 다른 ULT도 영향 | 사용자 수준 전환이 가벼움 |
| One-to-One (1:1) | ULT 1개 → KLT 1개 | 병렬 실행 가능, Blocking 영향이 해당 스레드 중심 | KLT 수 증가 |
| Many-to-Many (M:N) | 여러 ULT → 여러 KLT | 병렬 실행 가능, Blocking 영향 완화 가능 | Runtime 스케줄링 복잡 |

세 모델은 발전 순서가 아니라 병렬성·비용·대기 영향 사이의 선택이다. Java Platform Thread는 1:1, Virtual Thread와 Go goroutine은 M:N 성격을 이해하는 사례다. 구체적인 구현은 서로 다르다.

→ [Java Virtual Thread·Carrier Thread](_보충학습/Java-Virtual-Thread-Carrier-JVM-Scheduling.md): JVM과 OS의 스케줄링 경계.

### 다중 실행

다중 실행은 CPU 활용, 실행 단위, 하드웨어 자원, 실행 특성이라는 서로 다른 관점으로 구분한다.

| 개념 | 핵심 원리 | 목적·특성 |
|---|---|---|
| Multiprogramming (다중 프로그래밍) | 여러 프로그램을 메모리에 두고 I/O 대기 시 다른 작업 실행 | CPU 이용률 향상 |
| Multitasking (멀티태스킹) | 여러 작업의 실행을 전환하며 진행 | 동시 실행·응답성 (대표적으로 시분할) |
| Multi Process (다중 프로세스) | 독립된 여러 프로세스를 실행 | 자원 격리 |
| Multithreading (멀티스레딩) | 한 프로세스에서 여러 스레드를 실행 | 자원 공유·실행 비용 절감 |
| Multiprocessing (다중 처리) | 여러 CPU·코어를 활용 | 실제 병렬 실행 가능 |

다중 프로세스(Multi Process)와 다중 처리(Multiprocessing)는 구분한다. 여러 프로세스나 스레드는 하나의 CPU 실행 자원에서도 번갈아 실행할 수 있다.

```text
동시성 (Concurrency)
Core 1 : [A][B][A][B] → 시간

병렬성 (Parallelism)
Core 1 : [A][A][A][A] → 시간
Core 2 : [B][B][B][B] → 시간
```

**동시성:** 여러 작업의 진행 구간이 겹치는 특성. 하나의 실행 자원에서도 스케줄링으로 구현할 수 있다.

**병렬성:** 여러 작업이 실제 같은 시점에 수행되는 특성. 복수의 실행 자원이 필요하다.

위 그림은 스레드 수준의 단순화된 예다. SMT 등으로 한 코어에서도 여러 스레드의 병렬 실행이 가능하다. 다중 실행에서 발생하는 공유 충돌과 자원 대기 문제는 동시성과 자원 공유 영역에서 다룬다.

## 2. 상태 전이

```text
New ── 수용 ──→ Ready ── Dispatch ──→ Running ── 종료 ──→ Terminated
                 ↑                     │
                 ├──── 선점 ───────────┤
                 │                     ↓ I/O·이벤트 대기
                 └──── I/O 완료 ─── Waiting
```

| 상태 | 의미 |
|---|---|
| New | 생성 중 |
| Ready | CPU 배정을 기다림 |
| Running | CPU에서 실행 중 |
| Waiting (Blocked) | I/O·이벤트 완료를 기다림 |
| Terminated | 실행 종료 |

**Ready와 Waiting의 차이:** Ready는 CPU를 기다리고, Waiting은 I/O·이벤트 완료를 기다린다.

I/O 요청으로 실행을 계속할 수 없으면 Waiting으로 이동한다. I/O가 완료되면 일반적으로 Ready로 복귀하여 CPU 배정을 기다린다.

이 5상태 모델은 개념적 모델이며 실제 OS의 상태 분류는 다를 수 있다. Ready 작업이 여럿이면 다음 실행 대상을 결정하는 Scheduling이 필요하다.

## 3. CPU 배분

```text
CPU 배분
├─ 관리 범위 — 스케줄러는 어떤 역할을 담당하는가?
│  ├─ 장기 → 작업 수용
│  ├─ 중기 → Suspend / Resume
│  └─ 단기 → 다음 CPU 실행 대상 선택
├─ 선점 여부 — 실행 중 CPU를 회수할 수 있는가?
│  └─ 선점 / 비선점
├─ 평가 기준 — 무엇을 우선하는가?
│  └─ 처리량 / 대기·반환·응답시간 / 공정성 / 마감시간
└─ 알고리즘 — 어떻게 CPU를 배분하는가?
   ├─ 기본 스케줄링 → FCFS / SJF / HRRN / SRTF / RR / Priority
   ├─ 다중 큐 스케줄링 → MLQ / MLFQ
   └─ 실시간 스케줄링 → RM / EDF
```

### 관리 범위

| 스케줄러 | 역할 |
|---|---|
| 장기(Long-term) | 작업 수용 및 시스템 내 작업 수 조절 |
| 중기(Medium-term) | 작업 일시 중단·재개, 필요시 Swapping |
| 단기(Short-term) | Ready 작업 중 다음 CPU 실행 대상 선택 |

```text
New / Job Pool
     ↓ 장기 스케줄러 (수용)
Ready Queue ←── 중기(중단·재개) ──→ Ready Suspended
     ↓ 단기 스케줄러 (정책에 따른 선택)
Dispatcher (제어권 전달, 필요시 Context Switch)
     ↓
Running
```

**중기 스케줄러:** 자원 관리를 위해 Ready 또는 Waiting 작업을 중단(Suspend)하거나 재개(Resume)한다. 필요하면 Swapping으로 메모리 부담을 줄인다.

Waiting → Ready는 I/O·이벤트 완료에 따른 상태 전이이며, 중기 스케줄러의 역할과 구별한다.

세 스케줄러는 관리 범위의 구분이며 현대 OS에 항상 독립적인 구성요소로 구현되는 것은 아니다.

### 선점 여부

**선점형(Preemptive):** 실행 중인 작업의 CPU 제어권을 회수할 수 있다.

**비선점형(Non-preemptive):** 작업이 종료하거나 대기 등으로 CPU를 반납할 때까지 실행한다.

비선점형에서는 긴 CPU 작업이 다른 작업의 응답을 지연시킬 수 있다. 선점형은 시간 할당량 만료나 우선순위 등에 따라 CPU를 회수하여 응답성과 공정성을 개선할 수 있지만 문맥 교환 비용이 발생한다.

### 평가 기준

- **처리량:** 단위 시간당 완료 작업 수.
- **대기시간:** Ready Queue에서 기다린 시간.
- **반환시간:** 작업 도착부터 완료까지의 시간.
- **응답시간:** 최초 응답까지의 시간.

공정성과 실시간 마감시간 준수도 중요한 목표이며, 목표에 따라 적합한 알고리즘이 달라진다.

### 알고리즘

| 분류 | 알고리즘 | 선택 기준 | 선점 여부 |
|---|---|---|---|
| 기본 스케줄링 | FCFS (First Come First Served) | 도착 순서 | 비선점형 |
| | SJF (Shortest Job First) | 실행 시간이 짧은 작업 | 비선점형 |
| | HRRN (Highest Response Ratio Next) | 응답률 (대기시간+예상 실행시간)/예상 실행시간이 가장 높은 작업 | 비선점형 |
| | SRTF (Shortest Remaining Time First) | 남은 시간이 짧은 작업 | 선점형 |
| | RR (Round Robin) | Time Quantum에 따른 순환 | 선점형 |
| | Priority | 우선순위 | 둘 다 가능 |
| 다중 큐 스케줄링 | MLQ (Multi-Level Queue) | 작업별 고정 큐 | 큐 내부·큐 간 정책에 따라 다름 |
| | MLFQ (Multi-Level Feedback Queue) | 실행 특성에 따른 큐 이동 | 일반적으로 선점형 |
| 실시간 스케줄링 | RM (Rate Monotonic) | 반복 주기가 짧은 작업 우선 | 표준 모델은 선점형 |
| | EDF (Earliest Deadline First) | 마감시간이 가까운 작업 우선 | 둘 다 가능 (대표 모델은 선점형) |

기본·다중 큐·실시간은 학습용 묶음이다. 다중 큐 내부에서 FCFS·RR을, 실시간 정책에서 우선순위를 활용할 수 있다. SRTF는 SJF의 선점형 방식이며, 표는 대표 모델 기준이다.

**FCFS:** 긴 작업 뒤에 짧은 작업이 기다리는 Convoy Effect가 발생할 수 있다.

**SJF·Priority:** 특정 작업이 장기간 실행 기회를 얻지 못하는 Starvation(기아 현상)이 발생할 수 있다. 우선순위 정책에서는 대기 시간이 길어질수록 우선순위를 높이는 Aging으로 완화할 수 있다.

**HRRN:** 대기시간이 길수록 응답률이 증가하여 짧은 작업 우선 정책의 기아 문제를 완화한다.

**RR:** Time Quantum(한 번에 배정하는 CPU 시간)이 너무 짧으면 문맥 교환 비용이 증가하고, 너무 길면 FCFS에 가까워진다.

**MLQ·MLFQ:** MLQ는 소속 큐가 고정되고 MLFQ는 실행 특성을 반영해 큐 간 이동이 가능하다.

**RM·EDF:** 마감시간 준수가 중요한 실시간 시스템의 정책이다. RM은 반복 주기 기반 고정 우선순위, EDF는 마감시간 기반 동적 우선순위를 사용한다. 계산법은 이 지도에서 다루지 않는다.

공유 자원과 우선순위가 만나 발생하는 Priority Inversion은 동시성·자원 공유 영역에서 다룬다.

## 4. 실행 전환

```text
실행 전환
├─ 실행 주체 전환 — 선택된 작업을 어떻게 실행시키는가?
│  └─ Dispatch → CPU 제어권 전달
│     └─ Context Switch (필요시) → 기존 문맥 저장 / 새 문맥 복원
└─ 실행 권한 전환 — CPU의 권한 모드는 어떻게 바뀌는가?
   └─ Mode Switch → User Mode / Kernel Mode
```

### 실행 주체 전환

#### Dispatch

**단기 Scheduler**는 Ready 작업 중 다음 실행 대상을 선택하고, **Dispatcher**는 그 결정에 따라 CPU 제어권을 전달한다. 두 기능이 반드시 독립 프로세스로 존재하는 것은 아니다.

#### Context Switch

다른 실행 주체로 전환할 때 기존 문맥을 저장하고 새 문맥을 복원한다.

```text
Task A 실행
   ↓ 단기 스케줄러: B 선택
Dispatcher
   ├─ A 문맥 저장
   ├─ B 문맥 복원
   └─ 제어권 전달
   ↓
Task B 실행
```

잦은 선점은 반응성과 공정성에 유리할 수 있지만 문맥 교환 비용을 늘린다.

| 개념 | 역할 |
|---|---|
| Scheduling | 다음 실행 대상 선택 |
| Dispatch | 선택된 대상에 CPU 제어권 전달 |
| Context Switch | 기존 실행 문맥 저장 및 새 문맥 복원 |
| Context Switch Overhead | 문맥 교환에 따른 시간·성능 비용 |

문맥 교환은 전환 행위이며 비용 자체가 아니다.

### 실행 권한 전환

**Mode Switch:** CPU의 권한 모드를 전환하는 동작이다.

User Mode와 Kernel Mode는 CPU가 실행하는 코드의 권한 수준이다. Application은 보호된 자원에 접근할 때 System Call로 Kernel의 서비스를 요청한다.

```text
Thread A의 사용자 코드 (User Mode)
          ↓ System Call
Thread A의 요청을 처리하는 커널 코드 (Kernel Mode)
          ↓ 처리 결과 반환
Thread A의 사용자 코드 (User Mode)
```

**권한 전환:** 사용자 프로그램에 커널 권한을 부여하는 것이 아니라 CPU가 권한 모드를 바꾸어 커널 코드를 실행한다.

**실행 주체:** 같은 스레드의 요청을 처리할 수 있다. I/O 완료를 기다려야 한다면 다른 실행 주체로 Context Switch할 수도 있다.

**Dispatch와의 관계:** Mode Switch는 Dispatcher 없이도 발생한다. Dispatcher가 사용자 작업에 제어권을 넘기는 과정에서 권한 모드 전환이 발생할 수도 있지만, Mode Switch 자체가 Dispatcher의 전용 기능은 아니다.

| 구분 | Context Switch | Mode Switch |
|---|---|---|
| 변경 대상 | 실행 주체의 문맥 | CPU 권한 모드 |
| 대표 예 | Thread A → B | User → Kernel |
| 실행 주체 | 다른 Process / Thread로 변경 | 같은 Thread 유지 가능 |

→ [커널 구조](00-전체.md#커널-구조): 커널 서비스 배치와 성능·격리의 관계.
