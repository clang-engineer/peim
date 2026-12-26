# Java Network I/O와 Spring WebFlux

## 0. 전체 구조

```text
Java Reactive Web
├─ ① Network I/O 실행
│  └─ OS Multiplexing → Java NIO → Netty
├─ ② Reactive 데이터 흐름
│  └─ Reactive Programming → Reactive Streams → Project Reactor
└─ ③ Web 통합
   └─ Spring WebFlux → Network Runtime + Reactive Pipeline
```

두 축은 서로 다른 문제를 해결하며 WebFlux에서 결합한다.

## 1. Network I/O 실행

```text
OS I/O             Java NIO             Netty
Socket / FD        Channel              Channel
Multiplexing       Selector             EventLoop
Ready Event        SelectionKey         Pipeline / Handler
```

**Java NIO:** Channel·Buffer·Selector로 OS I/O를 추상화한다. Selector는 준비 상태를 확인하고 Channel은 실제 I/O를 수행한다.

**Netty:** EventLoop·Pipeline·Handler와 자원 관리를 제공하는 이벤트 기반 네트워크 프레임워크다. Java NIO 등을 활용한다.

```text
EventLoop Thread
├─ Channel A
├─ Channel B
└─ Channel C
```

소수 Thread로 여러 연결을 처리할 수 있지만 한 Handler가 오래 Blocking되면 같은 EventLoop의 다른 연결도 지연될 수 있다.

## 2. Reactive 데이터 흐름

```text
Reactive Programming → 비동기 데이터 변환·조합
Reactive Streams → Publisher / Subscriber / Subscription
Project Reactor → Mono / Flux / Operator / Scheduler
```

**Reactive Streams:** 비동기 스트림의 상호작용과 Backpressure 규약이다. Subscriber가 수요를 전달하여 생산·소비 속도 차이를 제어할 기반을 제공한다.

**Project Reactor:** Reactive Streams 기반 Java 라이브러리다. Mono는 0~1개, Flux는 0~N개의 결과를 표현하며 Operator와 Scheduler로 처리 흐름과 실행 전략을 구성한다.

Reactor Pattern은 I/O 이벤트를 Handler에 전달하는 설계 패턴이며 Project Reactor와 다르다. Mono·Flux를 사용해도 내부의 Blocking DB·File 호출이 자동으로 Non-blocking이 되지는 않는다.

## 3. Web 통합

```text
HTTP Request
    ↓
Network Runtime (Netty 등)
    ↓
Spring WebFlux / Controller·Handler
    ↓
Mono·Flux Pipeline / Application Service
    ↓
HTTP Response
```

WebFlux는 Reactive 모델을 웹 애플리케이션에 적용하는 프레임워크다. 네트워크 실행 구조와 데이터 흐름을 결합하지만 항상 단일 호출 스택이나 Netty만을 사용하는 것은 아니다.

→ [Socket과 서버 I/O](Socket-서버-IO.md), [OS I/O Multiplexing](../../02-운영체제/_보충학습/IO-Multiplexing-EventLoop-Reactor.md): 실행 원리.
