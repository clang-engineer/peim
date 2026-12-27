# Java 비동기 프로그래밍

Java/JVM/Spring에서 실행 작업·실행 자원·결과·완료 이후 처리의 역할을 구분한다. 공통 원리는 [비동기 실행 모델](../비동기-실행-모델.md), C++ 비교 관점은 [학습원칙](../프로그래밍-언어-학습원칙.md) 참고.

## 0. 전체 구조

```text
Java 비동기
├─ ① 작업과 실행 위임 — 무엇을 누가 실행하는가?
│  ├─ Runnable / Callable
│  └─ Executor / ExecutorService
├─ ② 결과와 완료 흐름 — 어떤 결과를 어떻게 연결하는가?
│  ├─ Future
│  └─ CompletableFuture / CompletionStage
├─ ③ 실행 자원 — 대기 비용을 어떻게 낮추는가?
│  ├─ Platform Thread / Thread Pool
│  └─ Virtual Thread / Carrier
└─ ④ 프레임워크 활용 — 어떤 실행 모델인가?
   ├─ Spring @Async
   └─ WebFlux / Reactive
```

## 1. 작업과 실행 위임

```text
Task 표현(Runnable / Callable)
        ↓ 직접 실행 또는 제출
Executor → 실행 정책·Worker 등 → Thread
        └─ ExecutorService → 결과·수명 관리
```

```java
Runnable task = () -> doWork();
Callable<Integer> taskWithResult = () -> compute();
```

Runnable은 반환값이 없는 작업, Callable은 결과와 checked exception을 허용하는 작업이다. C++ Lambda/Function Object와 비교할 수 있다.

```java
Thread thread = new Thread(() -> doWork());
thread.start();
```

Thread를 직접 시작할 수도 있지만 Executor는 실행 방법을 호출부에서 분리한다. Executor 구현은 호출 스레드에서 직접 실행하거나 다른 스레드·풀에 위임할 수도 있다.

```java
executor.execute(task);
```

```java
ExecutorService executor = Executors.newFixedThreadPool(4);
Future<Integer> future = executor.submit(() -> compute());
```

ExecutorService는 submit(Future), shutdown(신규 작업 접수 중단, 기존 제출 작업은 수행), invokeAll 등 작업·수명 관리 기능을 확장한다. C++의 std::thread와 Task Scheduler/Thread Pool은 직관을 돕는 기준점이지 동일한 표준 API를 뜻하지 않는다.

## 2. 결과와 완료 흐름

```text
Task 실행 → Future → get(필요 시 Blocking)
               └─ CompletableFuture → 완료 Stage 연결
                                    → Executor 등에서 실제 실행
```

```java
Future<Integer> future = executor.submit(() -> compute());
doSomethingElse();
int value = future.get();
```

Future는 미래 결과와 완료 상태를 나타내며 `get()`은 완료되지 않았다면 호출 스레드를 Blocking한다. CompletableFuture는 완료 이후 Stage를 조합할 수 있다(C++ std::future + Continuation 직관).

```java
CompletableFuture
    .supplyAsync(() -> loadData())
    .thenApply(data -> transform(data))
    .thenAccept(result -> save(result));
```

```java
loadUser().thenApply(user -> user.getName());
loadUser().thenCompose(user -> loadOrder(user));
```

thenApply는 일반 값을 반환하는 변환, thenCompose는 다른 CompletionStage를 반환하는 작업을 평탄화해 연결한다.

```text
CompletableFuture<User>
├─ thenApply(User → String)                 → CompletableFuture<String>
├─ thenApply(User → CompletableFuture<Order>) → CompletableFuture<CompletableFuture<Order>>
└─ thenCompose(User → CompletableFuture<Order>) → CompletableFuture<Order>
``` 완료 Stage 표현과 실제 실행 Thread/Executor는 다른 축이다.

```java
CompletableFuture.supplyAsync(
    () -> loadData(),
    executor
);
```

일반적인 async 계열은 별도 Executor가 없으면 ForkJoinPool.commonPool()을 기본으로 사용한다(구현·설정 예외 가능). non-async Stage는 완료를 발생시킨 스레드 등에서 실행될 수 있다. 명시적 Executor를 지정할 수 있다.

```java
CompletableFuture
    .supplyAsync(() -> jdbcCall(), executor)
    .thenApply(this::transform);
```

supplyAsync로 호출자가 다른 작업을 계속할 수 있더라도 jdbcCall이 Blocking I/O라면 수행 스레드는 대기한다. thenApply는 완료 후 결과를 변환한다. Async ≠ Non-blocking이다.

## 3. 실행 자원

```text
Platform Thread A ─→ OS Thread A
Platform Thread B ─→ OS Thread B

Virtual Thread A ─┐
Virtual Thread B ─┼→ JVM Scheduler → Carrier Platform Thread → OS Thread
Virtual Thread C ─┘
```

```java
Executors.newFixedThreadPool(20);
```

고정 풀의 n은 단순한 숫자가 아니라 OS 스레드와 Stack Memory 등의 자원 한도를 고려하는 값이다. 일반적으로 Platform Thread Worker를 제한·재사용하며 초과 작업은 대기한다. 스레드의 생성·전환·스케줄링·메모리 및 시스템 설정이 현실적 상한에 영향을 준다.

```text
Virtual Thread 실행 → Carrier에 Mount
  ↓ 지원되는 Blocking 대기
Virtual Thread 대기 → Carrier 반환 가능 → 다른 Virtual Thread 실행
  ↓ 완료
다시 스케줄링·Mount → 실행 재개
```

Virtual Thread는 JVM이 관리하는 Thread로, OS 스레드와 1:1 대응하지 않는다. OS는 Carrier의 OS Thread를 스케줄링하고 JVM은 Virtual Thread의 실행 상태를 관리한다. 지원되는 대기에서 Carrier가 다른 작업을 실행할 수 있다. 일부 동작은 Carrier를 점유할 수 있으며 세부는 JDK 버전·연산에 따라 다르다.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> future = executor.submit(() -> blockingCall());
    String result = future.get();
}
```

| 비교축 | Platform Thread Pool | Virtual Thread per Task |
|---|---|---|
| 운영 | 제한된 비싼 Worker 재사용 | Task별 경량 스레드, JVM 다중화 |
| 대기 | OS Thread 대기 가능 | 지원되는 대기에서 Carrier 재사용 가능 |
| 고려 | Queue·Stack·OS 자원 | 메모리·CPU·DB Connection·외부 API 등 실제 병목 |

Virtual Thread는 Blocking을 제거하거나 CPU 계산을 빠르게 하는 기술이 아니다. CompletableFuture는 결과·완료 흐름, Virtual Thread는 실행 자원 비용에 관한 기술이며 조합할 수 있다.

→ [Thread 실행 모델](../../02-운영체제/01-실행모델-CPU-배분.md#thread-실행-모델-ultklt-매핑)

## 4. 프레임워크 활용

```text
@Async → Proxy / Interceptor → TaskExecutor → Method 실행
WebFlux → Publisher(Mono / Flux) → 준비된 데이터·이벤트 → 후속 처리
```

Spring @Async는 JVM 기능이 아니라 Framework 실행 위임이다. 기본 Proxy 방식에서는 같은 객체 내부 호출(Self-invocation)이 Proxy를 통과하지 않아 비동기 Interception이 적용되지 않을 수 있다. 내부 Blocking I/O는 변환하지 않는다.

WebFlux는 Reactive 및 Non-blocking I/O를 중심으로 하는 Web Stack이다. Reactive Streams는 값의 흐름·오류·완료 등을 표현하며 Backpressure로 수요를 조절할 수 있다. 단일 스레드로만 실행되거나 Thread가 없는 모델은 아니다. Scheduler·서버·드라이버 구성과 Blocking 코드 여부를 함께 확인한다.

비교할 때 Task·Executor·실제 Thread·결과 표현·I/O 대기 비용을 각각 확인한다.
