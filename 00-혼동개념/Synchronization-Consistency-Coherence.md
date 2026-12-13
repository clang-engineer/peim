# 동기화·일관성·복제·무효화

## 1. 무엇을 맞추는가?

```text
독립적인 실행 또는 분산된 정보
├─ 실행 조율 → Synchronization
│  ├─ OS → Mutex / Semaphore / Barrier
│  └─ DB → Concurrency Control / Serializability
├─ 정보 일관성
│  ├─ 분산 DB → Replication / Consistency
│  ├─ 캐시와 하위 메모리 → Write Policy
│  ├─ 코어별 캐시 → Cache Coherence
│  └─ Page Table과 TLB → Invalidation / Shootdown
└─ 시간·신호·파일 → Time / Signal / File Synchronization
```

공통 문제를 기준으로 연결한 지도이며 모든 기술을 동기화라고 부르는 것은 아니다.

## 2. 분야별 실제 용어

| 분야 | 대상 | 실제 용어 | 목적 |
|---|---|---|---|
| OS | Process / Thread | Process Synchronization | 접근·실행 순서 조율 |
| DB | Transaction | Concurrency Control | 동시 실행의 정합성 |
| 분산 DB | Primary / Replica 등 | Replication / Data Synchronization | 변경 전파 및 복제본 관리 |
| CPU 캐시 | Cache / 하위 메모리 | Write Policy | 변경 내용의 반영 시점 결정 |
| 멀티코어 | 코어별 Cache Line | Cache Coherence | 동일 메모리 위치의 값과 쓰기 순서 일관성 |
| 가상 메모리 | Page Table / TLB | TLB Invalidation / Shootdown | 오래된 주소 변환 제거 |
| 네트워크 | 장비 시계 | Time Synchronization | 시간 기준 조율 |
| 파일 | 파일 복제본 | File Synchronization | 파일 상태 일치 |

## 3. 특히 혼동하는 세 영역

```text
분산 DB: Primary ── 변경 전파 ──> Replica
캐시:    CPU ── 쓰기 ──> Cache ── 반영 ──> 하위 메모리
TLB:     Page Table 변경 ──> 기존 TLB 항목 무효화
```

| 비교 | 정책 A | 정책 B |
|---|---|---|
| DB 복제 | Synchronous: 필요한 복제 확인 후 성공 응답 | Asynchronous: 복제 확인을 기다리지 않고 응답 |
| 캐시 쓰기 | Write-through: 쓰기 시 하위 계층에도 반영 | Write-back: Dirty 상태로 유지하다 교체 등 필요 시 반영 |
| TLB | Invalidation: 오래된 변환 항목 무효화 | Shootdown: 다른 코어의 관련 TLB 항목도 무효화 |

동기식 복제와 Write-through는 유사한 면이 있지만 동일한 기술은 아니다. Write-through도 쓰기 버퍼를 사용할 수 있고, 동기식 복제의 확인 조건은 제품 설정에 따라 다르다. Write-back은 캐시 일관성 프로토콜과 함께 사용할 수 있다. TLB는 데이터 자체가 아니라 주소 변환 정보를 캐싱한다.

## 4. 실제 사례로 이해하기

### 4.1 OS 실행 동기화 — 왜 접근 순서를 조율하는가?

공유 변수 x=100에 두 스레드가 각각 10을 더한다고 가정한다.

```text
A: read 100 ─ add 10 ─ write 110
B:    read 100 ─ add 10 ─ write 110
결과: 110 (기대: 120)
```

읽기·수정·쓰기가 하나의 원자적 연산이 아니므로 실행 순서에 따라 결과가 달라진다(Race Condition). 해당 코드 구간(Critical Section)을 Mutex로 보호하면 A가 잠금을 해제한 후 B가 110을 읽어 120을 기록한다. Mutex는 소유권 기반 상호배제, Semaphore는 카운터 기반 자원 수 제한이나 실행 순서 제어에 사용한다. 동기화는 모든 동시 실행을 금지하는 것이 아니다.

### 4.2 DB 동시성 제어 — 왜 직렬 가능성이 필요한가?

두 트랜잭션이 같은 잔액을 읽고 각각 10을 더해 저장하면 앞의 예처럼 Lost Update가 발생할 수 있다. DB는 개별 연산이 아니라 트랜잭션 단위의 격리와 정합성을 관리한다.

```text
직렬 실행: T1(read 100, write 110, commit)
           → T2(read 110, write 120, commit)
직렬 가능: 동시 실행하더라도 어떤 직렬 순서와 동등
```

2PL(Two-Phase Locking)은 잠금 획득·해제 단계를 분리하여 충돌 직렬 가능성을 보장한다. MVCC(Multi-Version Concurrency Control)는 여러 버전을 이용해 읽기와 쓰기의 경합을 줄인다. MVCC 자체가 항상 직렬 가능성을 보장하지는 않으며 격리 수준과 구현에 따라 달라진다. OS 동기화와 공통 문제는 공유 자원 경쟁이지만 보호 단위와 보장 조건이 다르다.

### 4.3 분산 DB 복제 — 언제 성공으로 응답할까?

```text
동기식:   Client → Primary → Replica
                    ↑          │
                    └── ACK ───┘
          Client ← 성공 응답

비동기식: Client → Primary → 성공 응답
                      └──→ Replica (별도 진행)
```

동기식은 설정된 복제 확인 조건을 충족할 때까지 기다려 응답 지연이 늘 수 있지만 확인된 쓰기의 손실 위험을 줄인다. 비동기식은 복제 지연 중 Primary 장애가 발생하면 아직 전파되지 않은 변경을 잃을 수 있다. ACK가 수신·영속 저장·적용 중 무엇을 뜻하는지는 구현에 따라 다르다. 복제 확인만으로 모든 읽기의 강한 일관성이 보장되는 것은 아니다.

### 4.4 캐시 쓰기 정책 — 하위 메모리에 언제 반영할까?

```text
초기: Cache=100 / Memory=100
CPU가 120을 기록
Write-through: Cache=120 → Memory=120 (쓰기 전파)
Write-back:    Cache=120(Dirty) / Memory=100
               → 교체 등 필요 시 Memory=120
```

Write-through는 매 쓰기를 하위 계층에도 전파하므로 쓰기 트래픽이 증가할 수 있다(쓰기 버퍼 사용 가능). Write-back은 변경된 라인을 Dirty Bit로 표시하고 나중에 반영하여 반복 쓰기 비용을 줄인다. Dirty는 하위 계층과 값이 다를 수 있음을 뜻한다. 분산 DB 복제와 유사한 질문은 반영 시점이지만, 캐시 쓰기 정책은 DB 트랜잭션의 성공 응답 조건과 동일하지 않다.

### 4.5 캐시 일관성 — 여러 코어가 같은 주소를 캐싱하면?

```text
Core A Cache: x=100    Core B Cache: x=100
A가 x=120으로 변경
→ B의 기존 x=100을 무효화하지 않으면 오래된 값 사용 가능
→ Coherence Protocol로 쓰기 권한·무효화·데이터 전달 조율
```

MESI는 Modified(변경된 독점 라인), Exclusive(변경되지 않은 독점 라인), Shared(공유 가능한 깨끗한 라인), Invalid(무효) 상태를 이용한다. 예를 들어 두 코어가 Shared 상태라면 A가 쓰기 권한을 얻을 때 B의 복제본을 무효화하고 A는 Modified가 될 수 있다. B의 다음 읽기는 일관성 프로토콜을 통해 최신 데이터를 얻는다. 이때 Main Memory가 즉시 갱신될 필요는 없다. Coherence는 동일 주소에 대한 일관성, Memory Consistency Model은 여러 메모리 연산의 관측 순서에 대한 규칙이다.

### 4.6 TLB 무효화 — 주소 변환 정보가 오래되면?

```text
초기 Page Table: VA P → Frame 7
Core A TLB: P → 7    Core B TLB: P → 7
OS가 매핑을 Frame 9로 변경
→ 기존 TLB 항목을 그대로 쓰면 Frame 7에 잘못 접근
→ 관련 항목 Invalidation
→ 다음 접근 시 새 매핑 조회
```

TLB(Translation Lookaside Buffer)는 데이터가 아니라 가상주소→물리주소 변환 및 접근 권한 정보를 캐싱한다. 매핑 해제·변경이나 권한 축소 시 오래된 변환을 제거해야 한다. 다른 코어에도 같은 주소 공간의 변환이 남아 있다면 TLB Shootdown으로 관련 항목을 무효화한다(예: 코어 간 인터럽트와 완료 확인, 또는 아키텍처의 하드웨어 지원). 필요한 무효화가 끝나기 전에 이전 프레임을 재사용하면 보호 문제가 발생할 수 있다. 캐시 일관성이 Page Table 메모리의 값을 일치시키더라도 TLB의 별도 변환 항목까지 자동으로 갱신한다는 뜻은 아니다.

### 4.7 핵심 차이

| 기술 | 직접 해결하는 문제 |
|---|---|
| OS 동기화 | 실행 주체 간 접근·순서 충돌 |
| DB 동시성 제어 | 트랜잭션 간 격리·정합성 |
| DB 복제 | 노드 간 변경 전파 및 확인 |
| 캐시 쓰기 정책 | 하위 계층 반영 시점 |
| Cache Coherence | 코어별 동일 주소 캐시의 일관성 |
| TLB Invalidation | 오래된 주소 변환·권한 제거 |

### 4.8 잠금의 분야별 비교

OS와 DB 모두 공유 자원 접근을 잠금으로 조율할 수 있다. 상세 비교는 [OS Lock과 DB Lock](OS-DB-Locking.md)에서 다룬다.

## 5. 용어 구분

| 용어 | 핵심 질문 |
|---|---|
| Scheduling | 누구를 실행할까? |
| Synchronization | 실행·상태·시간을 어떻게 조율할까? |
| Mutual Exclusion | 어떻게 한 번에 하나만 접근하게 할까? |
| Concurrency Control | 동시 실행의 충돌을 어떻게 제어할까? |
| Serializability | 동시 실행이 어떤 직렬 실행과 동등한가? |
| Synchronous / Asynchronous | 상대 작업의 완료·확인과 진행을 어떻게 연계할까? |
| Replication | 정보를 어떻게 복제할까? |
| Consistency | 어떤 일관성 조건을 보장할까? |
| Coherence | 동일 메모리 위치에 대한 캐시들의 관측을 어떻게 일관되게 유지할까? |
| Invalidation | 오래된 정보를 어떻게 무효화할까? |

OS 동기화는 상호배제뿐 아니라 자원 수 제한과 실행 순서 제어도 포함한다. DB의 직렬 가능성은 실제로 모든 트랜잭션을 순차 실행해야 한다는 뜻이 아니다. 복제 자체가 특정 일관성 수준을 보장하지도 않는다.

## 6. 백지복습


- OS 동기화와 DB 동시성 제어는 무엇이 공통이고 무엇이 다른가?
- 분산 DB 복제, 캐시 쓰기 정책, 캐시 일관성, TLB 무효화의 관리 대상은?
- Write-through와 동기식 복제가 동일한 기술이 아닌 이유는?
- TLB는 무엇을 저장하며 Page Table 변경 시 왜 무효화가 필요한가?

관련 학습: [동시성과 자원 공유](../02-운영체제/02-동시성-자원공유.md) · [메모리 계층과 가상 메모리](../01-컴퓨터-구조/02-메모리-계층-가상메모리.md)
