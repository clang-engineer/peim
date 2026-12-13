# OS Lock과 DB Lock

Lock은 접근을 통제하는 일반 개념이다. OS Mutex는 소유권 기반 상호배제 잠금이고, Semaphore는 소유권 없는 카운터 기반 동기화 수단이다. Binary Semaphore도 상호배제에 사용할 수 있지만 다른 실행 주체가 Signal할 수 있어 이벤트 통지에도 적합하다.

| 비교 | OS | DB |
|---|---|---|
| 실행 주체 | Process / Thread | Transaction |
| 보호 대상 | 공유 상태·임계 구역 | Row / Page / Table 등 |
| 배타 접근 | Mutex / Write Lock | Exclusive Lock (X) |
| 공유 읽기 | Read Lock | Shared Lock (S) |
| 관리 범위 | 잠금 획득부터 해제까지 | 격리 수준·잠금 프로토콜에 따른 범위 |
| 공통 문제 | Deadlock / Starvation | Deadlock / Starvation |

Read-Write Lock과 DB S/X Lock의 기본 호환성(동일 자원, 서로 다른 요청 주체):

| 기존 잠금 / 신규 요청 | Read / S | Write / X |
|---|---|---|
| Read / S | 허용 | 대기 |
| Write / X | 대기 | 대기 |

```text
공유 자원 접근 제어
├─ OS Synchronization
│  ├─ Mutex → 소유권 기반 상호배제
│  ├─ Spinlock → 잠금 획득까지 반복 확인
│  ├─ RW Lock → 읽기 공유 / 쓰기 배타
│  └─ Semaphore → 허용량 / 실행 순서
└─ DB Concurrency Control
   ├─ Locking
   │  ├─ Mode → S / X
   │  ├─ Granularity → Row / Page / Table
   │  └─ Protocol → 2PL
   └─ MVCC / Timestamp Ordering 등
```

예: OS에서는 공유 변수의 수정 구간을 Mutex로 보호한다. DB에서는 동일 행에 대한 충돌하는 변경을 X Lock으로 조율할 수 있다. DB의 2PL은 잠금 획득·해제 순서를 규정하는 프로토콜이며, Mutex와 같은 단일 잠금 수단이 아니다. MVCC에서는 일반 읽기가 쓰기 잠금과 충돌하지 않을 수 있으며 구체적인 동작은 DB와 격리 수준에 따라 달라진다. Spinlock은 대기 방식, RW Lock은 접근 모드라는 서로 다른 분류축이다.


## 백지복습

- Mutex와 Binary Semaphore의 소유권 차이는?
- OS RW Lock과 DB S/X Lock의 공통 원리 및 보호 범위 차이는?
- DB 2PL은 개별 잠금인가, 잠금 관리 프로토콜인가?

관련 학습: [동기화·일관성·복제·무효화](Synchronization-Consistency-Coherence.md) · [동시성과 자원 공유](../02-운영체제/02-동시성-자원공유.md)
