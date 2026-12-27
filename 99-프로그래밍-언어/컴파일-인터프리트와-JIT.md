# 컴파일·인터프리트와 JIT

프로그래밍 언어는 문법과 의미론을 정의한다. 구현체는 그 프로그램을 언제·무엇으로 변환하고 어떤 실행환경에서 실행할지 정한다.

→ [전체 지도](00-전체.md) · [학습원칙](프로그래밍-언어-학습원칙.md)

## 0. 전체 구조

```text
언어 구현과 실행환경
├─ ① 변환·실행 방식 — 어떻게 처리하는가?
│  ├─ Compile / Interpret
│  └─ AOT / JIT (컴파일 시점)
├─ ② 변환 대상 — 무엇으로 바꾸는가?
│  ├─ Native Code
│  └─ AST / Bytecode / IR 등
├─ ③ 실행 주체 — 누가 실제 실행하는가?
│  ├─ CPU / Interpreter / VM
│  └─ 구현 사례 → C++ / Java / JS / CPython
└─ ④ Runtime — 지원 기능은 어디에 있는가?
   ├─ 별도 실행환경 / Binary 포함 / 얇은 지원
   └─ GC / Scheduling / 예외·타입 지원 등
```

## 1. 변환·실행 방식

```text
프로그램 처리
├─ Compile → 다른 코드 표현으로 변환
│  ├─ AOT → 실행 전에 컴파일
│  └─ JIT → 실행 중 컴파일
└─ Interpret → 프로그램 표현을 해석하여 실행
```

### Compile과 Interpret

Compile은 소스나 중간 표현을 다른 표현으로 바꾸는 작업이다. Interpreter는 명령·AST·Bytecode 등을 해석하며 실행한다. 소스를 한 줄씩 읽는 것만 의미하지 않는다.

```cpp
while (running) {
    Instruction inst = fetch();

    switch (inst.opcode) {
        case ADD:
            execute_add();
            break;
        case CALL:
            execute_call();
            break;
    }
}
```

### AOT와 JIT

```text
Program 시작
   ↓
Interpreter / Baseline Code로 실행
   ↓
Runtime Profile 수집
   ↓
자주 실행되는 Hot Path 발견
   ↓
JIT Compiler가 최적화된 Native Code 생성
   ↓
이후 해당 Native Code 실행
```

AOT(Ahead-of-Time)는 실행 전 변환 비용을 지불해 실행 시 준비된 코드를 활용한다. JIT(Just-in-Time)는 실행 중 컴파일하며 경우에 따라 자주 실행되는 코드, 실제 타입이나 분기 정보를 이용해 최적화할 수 있다. 모든 JIT에 프로파일링이 필수인 것은 아니다. 가정이 깨지면 최적화한 코드를 폐기하거나 다시 컴파일하는 구현도 있다.

| 구분 | AOT | JIT |
|---|---|---|
| 시점 | 실행 전 | 실행 중 |
| 강점 | 실행 중 변환 비용 감소, 예측 가능한 시작 | 실제 실행 정보 기반 최적화 가능 |
| 고려사항 | 빌드 비용·대상 환경별 산출물 | Warm-up·컴파일 비용·실행 중 메모리 |

Interpreter와 JIT, AOT와 JIT를 함께 사용할 수 있다. 예: Interpreter → Baseline JIT → Profile → Optimizing JIT. 실행 방식은 정적/동적 타입과 별도 관점이다. → [타입 시스템과 타입 검사](타입-시스템과-타입-검사.md)

## 2. 변환 대상

```text
Source → 분석(예: Lexer / Parser → AST)
             ↓ 필요 시 IR·최적화
     ┌───────┴────────┐
 Native Code       Bytecode 등
     ↓                ↓
    CPU           VM(해석·JIT 등)
```

| 표현 | 역할 |
|---|---|
| AST(Abstract Syntax Tree) | 구문의 계층적 구조 |
| IR(Intermediate Representation) | 변환·최적화 등을 위한 중간 표현 |
| Bytecode | VM용 명령 형태의 중간 표현 |
| Native Code | 실제 CPU의 명령 집합으로 실행되는 코드 |

Bytecode는 중간 표현의 한 사례이고 IR이 반드시 실행 가능한 VM 명령이나 바이트 단위라는 뜻은 아니다. 다른 소스 언어로 변환하는 컴파일러도 있다. 중간 표현은 정적 분석·최적화·이식성 설계 등에 활용될 수 있다.

## 3. 실행 주체와 구현 사례

```text
CPU가 실행하는 Native Code
├─ 애플리케이션의 Native Code 직접 실행
└─ Interpreter / VM의 Native Code 실행
   └─ VM이 애플리케이션 표현을 해석하거나 JIT로 변환
```

언어 자체를 컴파일 언어·인터프리터 언어로 고정하지 않는다. 동일 언어라도 구현체가 다른 처리 방식을 사용할 수 있다.

### 대표 실행 모델

```text
Source Code
   ↓
Preprocess
   ↓
Compile
   ↓
Object File
   ↓
Link
   ↓
Native Executable
   ↓
OS Loader
   ↓
CPU 실행
```

위 C++ 모델에서 OS Loader가 실행 환경을 준비한다. Compile·Link의 구체 단계는 Toolchain에 따라 달라질 수 있다. → [모듈과 의존관계](모듈과-의존관계.md)

```text
.java Source
   ↓ javac
.class Bytecode
   ↓
JVM
   ├─ Bytecode 실행
   └─ Hot Code JIT Compile
          ↓
       Native Code
```

Java는 javac의 Bytecode 생성과 JVM의 해석·JIT 등이 결합된다.

```text
JavaScript Source
      ↓
Parse
      ↓
AST / Internal Representation
      ↓
Interpreter 또는 Baseline 실행
      ↓
Runtime Profile
      ↓
Optimizing JIT
      ↓
Native Code
```

JavaScript Engine(V8 등)은 파싱·중간 표현·해석·JIT 등을 조합할 수 있다. Node.js·Browser는 Engine 외 실행 API·I/O·Event Loop 등도 제공한다.

```text
.py Source
   ↓
Bytecode
   ↓
CPython VM
   ↓
Instruction Dispatch
```

CPython은 대표적으로 Bytecode를 생성하고 VM에서 실행한다. 다른 Python 구현체는 JIT 등 다른 전략을 사용할 수 있다. 각 흐름은 대표 구현의 개념적 그림이며 모든 버전·구현의 고정된 내부 단계는 아니다.

## 4. Runtime의 위치와 역할

```text
실행 지원 기능의 배치
├─ 별도 환경 → JVM / .NET / Node.js
├─ Native Binary에 포함 → Go Runtime 등
└─ Native 실행 중심 + Library·Runtime 지원 → C/C++ 등
```

Runtime은 메모리·GC·Scheduling·예외·타입 정보 등 실행 중 필요한 기능을 담당한다. Native Binary라고 Runtime 지원이 없다는 뜻은 아니다.

```text
Go Source
   ↓ Compile
Native Binary
├─ Application Code
└─ Go Runtime
   ├─ GC
   ├─ Goroutine Scheduler
   └─ Stack 관리 등
```

| 형태 | 강점 | 고려사항 |
|---|---|---|
| 별도 실행환경·VM | 공통 지원 기능, 중간 표현의 이식성, 동적 최적화 가능 | 설치·버전·Startup·메모리 비용 |
| Native Binary에 포함 | 배포 단순화, 별도 VM 없이 실행 가능 | Binary 크기, 공통 기능 중복·갱신 |
| Native + 비교적 얇은 지원 | 직접 실행·세부 제어 | 자원·수명·스레드 관리 책임 |

이 분류는 대표 배치 방식이며 서로 조합되거나 동적 라이브러리를 사용할 수 있다. Go의 GC·Goroutine Scheduler·Stack 관리처럼 비교적 많은 Runtime 기능을 Native Binary에 포함할 수 있다. 성능은 Startup·Warm-up·최적화·캐시·GC·Dynamic Dispatch·Throughput 등으로 구분한다. 컴파일 방식 하나만으로 성능을 단정하지 않는다.
