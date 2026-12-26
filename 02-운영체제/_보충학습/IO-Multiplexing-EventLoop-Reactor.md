# I/O Multiplexing · Event Loop · Reactor 개념지도

[운영체제 전체지도](../00-전체.md#io-방식)의 호출 대기·완료 처리·이벤트 통지 분류를 바탕으로 이벤트 기반 서버의 실행 구조를 확대한다.

## 0. 전체 구조

```text
이벤트 기반 I/O
├─ ① OS 통지 메커니즘 → Readiness / Completion
├─ ② I/O Multiplexing → 여러 FD 감시 / Non-blocking I/O 조합
├─ ③ 실행·처리 구조 → Event Loop / Reactor / Handler·Worker
└─ ④ 상위 추상화 → Runtime / Framework / Application
```

## 1. OS 통지 메커니즘

```text
I/O 통지
├─ Readiness → 지금 I/O를 시도할 수 있음
│  └─ select / poll / epoll / kqueue 등
└─ Completion → 제출한 I/O 요청이 완료됨
   └─ IOCP / io_uring Completion Queue 등
```

| 방식 | 흐름 |
|---|---|
| Readiness | FD 감시 → 준비 상태 반환 → Application이 read/write 시도 |
| Completion | I/O 요청 제출 → OS·I/O subsystem 처리 → 완료 결과 확인 |

Readiness는 I/O 완료가 아니며, 읽기 가능에는 EOF·오류 등의 상태도 포함될 수 있다. Completion은 요청한 I/O의 결과(성공 또는 오류)를 나타낸다.

일반 디스크 파일은 논리적으로 읽기 가능해도 Page Cache Miss 이후 실제 디스크 접근이 필요할 수 있어 Socket과 같은 Readiness 모델만으로 지연을 판단하기 어렵다.

여러 Completion을 함께 수집하는 API도 다중화 성격이 있지만 일반적으로 I/O Multiplexing은 여러 FD의 Readiness 감시를 뜻한다. 소프트웨어 완료 통지와 하드웨어 Interrupt·DMA는 다른 계층이다. → [컴퓨터 구조 입출력](../../01-컴퓨터-구조/03-입출력.md)

## 2. I/O Multiplexing

```text
Socket A ─┐
Socket B ─┼→ FD 감시 (select / poll / epoll)
Socket C ─┘        ↓ Ready 결과
             Event Loop Thread
                   ↓
             accept / read / write
```

하나의 감시 지점에서 여러 FD의 상태를 기다리면 Socket마다 별도의 대기 스레드를 둘 필요를 줄일 수 있다.

| API | 감시 방식 |
|---|---|
| select / poll | 호출 시 감시 FD 집합을 전달 |
| epoll | epoll_ctl()로 관심 FD를 등록하고 epoll_wait()로 대기 |

```text
Application Thread → epoll_wait() → Kernel에서 대기
Network Data → Socket 수신 버퍼 → FD Ready
  → Thread가 실행 가능 상태로 전환
  → OS Scheduler가 실행
  → epoll_wait() 반환 → 실제 read()
```

커널은 FD의 상태를 관리하고 대기 중인 호출을 깨운다. Application Thread가 실제 CPU에서 실행되는 시점은 스케줄러가 결정한다. OS가 임의의 Application을 찾아 통지하는 방식은 아니다.

**Non-blocking과 조합:** Multiplexing은 준비된 FD를 고르는 방식이고 Blocking/Non-blocking은 개별 호출의 대기 여부다. 준비된 FD에서 한 번 읽은 후 추가 read()가 대기하면 전체 Event Loop가 멈출 수 있다. Non-blocking FD는 EAGAIN으로 반환하여 다른 작업을 진행할 수 있다. 반대로 Non-blocking만 사용해 모든 FD를 반복 조회하면 Busy Polling으로 CPU를 낭비할 수 있다.

## 3. 실행·처리 구조

```text
Event Loop
  ↓ 준비 이벤트 대기 → Ready FD 반환
Reactor
  ↓ 이벤트 종류에 따라 Dispatch
  ├─ Accept Handler
  ├─ Read Handler
  └─ Write Handler
      ├─ 같은 Thread가 실행
      └─ 필요시 Worker / Executor에 위임
  ↺ 다시 대기
```

**Event Loop:** 준비된 이벤트를 기다리고 처리하는 반복 실행 구조다. Multiplexing API 자체가 Event Loop는 아니다.

**Reactor Pattern:** Readiness 이벤트를 담당 Handler에 전달하는 설계 패턴이다. Handler는 실행할 로직, Thread는 실행 주체다. Dispatch가 반드시 Worker Thread 위임을 뜻하지 않는다.

커널은 Handler A가 실행되는 동안에도 B·C의 준비 상태를 관리할 수 있다. 그러나 단일 Event Loop의 긴 Handler는 B·C의 처리를 지연시킨다. 여러 Event Loop/Thread를 사용하면 여러 코어를 활용할 수 있으나 공유 상태 조율이 필요하다.

## 4. 상위 추상화

```text
OS → FD Ready / I/O Completion / Timer
        ↓
Runtime → Event Loop / Scheduler
        ↓
Application → Callback / Future / Coroutine Resume / Reactive API
```

OS는 커널 자원과 이벤트를 관리한다. Runtime은 이를 Application의 후속 실행으로 연결하고, Framework는 높은 수준의 비동기 API를 제공한다. 서버가 이벤트 루프를 직접 구현하거나 라이브러리에 맡길 수 있으며, 역할 구분이 별개 프로그램을 의미하지는 않는다.

| 활용 예 | 연결 관계 |
|---|---|
| Node.js | libuv Event Loop → OS 이벤트 API |
| Java Netty | EventLoop·Transport → NIO Selector 또는 Native Transport |
| Python asyncio | Event Loop / Selector 등 |
| WebFlux / Reactor | Reactive API → 하위 I/O Runtime |

모든 비동기 실행이 동일한 방식인 것은 아니다. Virtual Thread처럼 Blocking 코드를 경량 실행 단위로 지원하는 모델도 있다.

→ [Socket 서버 I/O](../../03-네트워크/_보충학습/Socket-서버-IO.md), [Java Network I/O·WebFlux](../../03-네트워크/_보충학습/Java-Network-IO-WebFlux.md): 소켓 원리와 실제 프레임워크 활용.
