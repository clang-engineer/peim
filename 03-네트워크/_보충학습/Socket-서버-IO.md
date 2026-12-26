# Socket과 서버 I/O

## 0. 전체 구조

```text
Socket과 서버 I/O
├─ ① 실행 구조 — 누가 통신 자원을 관리하는가?
│  └─ Application / Thread / Socket API / Kernel / FD
├─ ② 연결·송수신 — 서버는 어떻게 통신하는가?
│  └─ Listening Socket / Connected Socket / Buffer
├─ ③ 대기·동시성 — 여러 연결을 어떻게 처리하는가?
│  └─ Blocking / Non-blocking / I/O Multiplexing
└─ ④ 응용 통신 — 전달된 데이터에 어떻게 의미를 부여하는가?
   └─ HTTP / WebSocket / RPC
```

## 1. 실행 구조

```text
Application / Runtime → 실행 정책
Application Thread → Socket API 호출
OS Kernel → Socket / TCP 상태 / Buffer / Thread 대기·스케줄링
```

Socket은 통신 자원, Thread는 실행 주체, Socket API는 OS 자원에 접근하는 인터페이스다. Unix/Linux의 FD는 프로세스별 자원 참조 번호이며 양쪽 연결의 FD 번호가 같을 필요는 없다.

## 2. 연결·송수신

```text
Server                         Client
socket / bind / listen         socket
       │                          │
accept(Listening FD)           connect(FD)
       │         OS 간 TCP 연결   │
       ↓                          ↓
새 Connected FD                기존 FD
       │                          │
read / send ←── TCP Byte Stream ─→ send / read
```

listen은 연결 수신 상태를 설정하고 반환한다. accept는 완료된 연결을 가져와 새 Connected Socket FD를 반환하며 Listening Socket은 유지된다. 연결 대기열(backlog 및 OS 한도)과 accept 담당 Thread 수는 다른 문제다.

send는 데이터를 자기 OS에 넘기고 read는 수신 Buffer의 데이터를 가져온다.

## 3. 대기·동시성

| 호출 | 대상 | 기다리는 것 |
|---|---|---|
| accept | Listening Socket | 완료된 연결 |
| read | Connected Socket | 수신 데이터 |

Blocking은 결과가 준비되지 않으면 호출 Thread가 대기할 수 있고 Non-blocking은 즉시 반환한다. Non-blocking 호출을 반복하는 Busy Polling과는 구분한다.

```text
Listening FD ─┐
Connected A ──┼→ select / poll / epoll → Ready FD → accept / read
Connected B ──┘
```

I/O Multiplexing은 여러 자원의 준비 상태를 한 대기 지점에서 확인한다. 호출 자체는 Blocking될 수 있으며 실제 I/O는 응용이 수행한다. select는 fd_set, poll은 pollfd 목록, epoll은 커널에 유지되는 관심 FD와 준비 이벤트를 이용한다.

→ [I/O Multiplexing·Event Loop·Reactor](../../02-운영체제/_보충학습/IO-Multiplexing-EventLoop-Reactor.md), [File Descriptor](../../02-운영체제/_보충학습/FD-File-Descriptor.md): OS 실행 구조.

## 4. 응용 통신

Socket은 데이터 전달 자원이며 메시지의 의미는 응용 프로토콜이 정의한다. HTTP/1.1·HTTP/2는 일반적으로 TCP를, HTTP/3은 QUIC·UDP를 사용한다. WebSocket은 양방향 메시지 통신 프로토콜이며 OS Socket과 다르다.
