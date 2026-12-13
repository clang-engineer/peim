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

## 4. 용어 구분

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

## 5. 백지복습

- OS 동기화와 DB 동시성 제어는 무엇이 공통이고 무엇이 다른가?
- 분산 DB 복제, 캐시 쓰기 정책, 캐시 일관성, TLB 무효화의 관리 대상은?
- Write-through와 동기식 복제가 동일한 기술이 아닌 이유는?
- TLB는 무엇을 저장하며 Page Table 변경 시 왜 무효화가 필요한가?

관련 학습: [동시성과 자원 공유](../02-운영체제/02-동시성-자원공유.md) · [메모리 계층과 가상 메모리](../01-컴퓨터-구조/02-메모리-계층-가상메모리.md)
