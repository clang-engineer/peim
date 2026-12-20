# 트랜잭션 동시성 제어 개념지도

직렬 가능성은 정확성 기준, 격리수준은 보장 수준, Lock·MVCC 등은 이를 구현하는 수단이다.

## 0. 전체 구조

```text
트랜잭션 동시성 제어
├─ ① 동시 실행과 직렬 가능성 → 충돌·이상현상 / Conflict·View
├─ ② 격리수준 → RU / RC / RR / Serializable
├─ ③ Lock과 2PL → 모드 / 범위 / 규약
└─ ④ MVCC → Version / Snapshot / Visibility
```

## 1. 동시 실행과 직렬 가능성

```text
동시 실행
├─ Conflict → 동일 항목에 대한 R/W · W/R · W/W
├─ 이상현상 → Lost Update / Dirty Read / Non-repeatable Read / Phantom
└─ Serializability → Conflict / View
```

**충돌:** 서로 다른 트랜잭션이 같은 항목을 접근하고 하나 이상이 쓰기인 관계다. R/R은 충돌하지 않는다. 충돌 자체가 오류는 아니다.

| 이상현상 | 대표 실행 |
|---|---|
| Lost Update | T1·T2가 X=100을 읽고 각각 110·120을 쓴다. T1의 증가분이 사라진다. |
| Dirty Read | T1이 X=200으로 변경, T2가 읽은 뒤 T1이 Rollback한다. |
| Non-repeatable Read | T1이 같은 행을 재조회할 때 T2의 Commit된 변경을 읽는다. |
| Phantom | T1이 같은 조건으로 재조회할 때 T2가 삽입·삭제한 행으로 결과 집합이 달라진다. |

**직렬 가능성:** 연산이 섞여 실행되어도 어떤 순차 실행과 동등해야 한다. 충돌 직렬 가능성은 충돌 순서를 보존하는 직렬 순서의 존재로 판단하며 선행 그래프에 Cycle이 없어야 한다. 뷰 직렬 가능성은 초기값 읽기, 읽기 출처, 최종 쓰기를 보존하며 충돌 직렬 가능성을 포함한다.

## 2. 격리수준

```text
Isolation Level
├─ RU → 미확정 읽기 허용
├─ RC → Commit된 값만 읽기
├─ RR → 같은 행의 반복 읽기 보장
└─ Serializable → 직렬 가능성 보장
```

| 격리수준 | Dirty Read | Non-repeatable Read | Phantom |
|---|---|---|---|
| RU | 허용 | 허용 | 허용 |
| RC | 방지 | 허용 | 허용 |
| RR | 방지 | 방지 | 허용 |
| Serializable | 방지 | 방지 | 방지 |

SQL 표준의 대표 현상별 구분이며 실제 DBMS는 더 강한 보장을 제공할 수 있다. Phantom 방지만으로 직렬 가능성이 보장되는 것은 아니다. 아래 수준에서도 직렬 가능한 실행이 발생할 수 있지만 항상 보장하지는 않는다.

## 3. Lock과 2PL

```text
Lock
├─ 모드 → S / X
├─ 범위 → Row / Page / Table / Range
└─ 규약 → 2PL(Growing → Shrinking)
   ├─ Basic / Conservative
   └─ Strict / Rigorous
```

**모드:** S Lock은 공유 읽기, X Lock은 배타적 접근에 사용한다.

| 보유 / 요청 | S | X |
|---|---|---|
| S | 허용 | 대기 |
| X | 대기 | 대기 |

**범위:** Row Lock은 기존 행을 보호하지만 새 행 삽입에 의한 Phantom은 막지 못할 수 있다. Range·Predicate 보호는 조회 조건의 대상 집합을 보호한다.

**Lock 기반 격리 구현:** RC는 읽기 보호를 문장 단위로 해제하고, RR은 읽은 행을 트랜잭션 종료까지 보호할 수 있다. Serializable을 구현하려면 필요한 범위 보호와 트랜잭션 수준의 순서 제어가 함께 필요하다. 실제 구현은 DBMS마다 다르다.

**2PL:** 첫 Lock 해제 후에는 새 Lock을 획득하지 않는다. 개별 연산을 보호하는 것만으로는 올바른 트랜잭션 순서를 보장할 수 없기 때문이다.

```text
Growing(획득) ── 최초 해제 ── Shrinking(해제)
                                새 획득 금지
```

| 유형 | 추가 규칙·효과 |
|---|---|
| Basic | 충돌 직렬 가능성 보장 |
| Conservative | 필요한 Lock을 미리 일괄 확보해 교착 예방 |
| Strict | X Lock을 종료까지 유지해 연쇄 롤백 방지 |
| Rigorous | S/X Lock을 모두 종료까지 유지 |

예를 들어 T1이 X를 읽고 해제한 후 Y를 새로 잠그면 T2가 X를 변경한 뒤 Y에 접근하는 순서가 섞일 수 있다. 2PL은 첫 해제 이후 Y의 새 Lock 획득을 금지한다.

2PL의 기본형은 교착상태를 막지 못한다. Wait-for Graph로 대기 Cycle을 탐지하고 희생 작업을 취소할 수 있다. 선행 그래프의 충돌 순서와는 다르다.

## 4. MVCC

```text
MVCC
├─ Version → 변경 이력 유지
├─ Snapshot → 읽기 기준 시점
├─ Visibility → 읽을 수 있는 버전 판정
└─ 충돌 조정 → 쓰기 충돌 / 직렬성 검증 / 버전 정리
```

**버전과 가시성:** 전체 DB를 복제하지 않고 변경 데이터 버전을 관리한다. 독자는 Snapshot과 Visibility 규칙에 맞는 버전을 선택해 읽기·쓰기 경합을 줄인다.

```text
T1 읽기 → v1=100
T2 변경 → v2=200 (Commit)
T1 재조회
├─ RC의 새 Snapshot → v2 가능
└─ RR의 동일 Snapshot → v1 유지 가능
```

위는 Snapshot 기반 읽기의 대표 동작이다. 예를 들어 InnoDB의 consistent read에서는 RC는 문장별, RR은 트랜잭션 내 consistent read가 Snapshot을 공유한다. 쓰기나 locking read 동작은 별도로 봐야 한다.

**한계:** Write-Write 충돌은 조정해야 하며 Snapshot Isolation에서도 Write Skew(서로 다른 행을 변경했지만 공동 제약을 위반하는 현상)가 발생할 수 있다. Serializable을 위해 SSI(Serializable Snapshot Isolation) 같은 추가 검증을 사용할 수 있다. 오래된 버전도 정리해야 한다.

MVCC와 Lock은 배타적이지 않다. Timestamp Ordering은 충돌 순서를 강제하고 OCC는 실행 후 검증하는 별도 제어 접근이며 MVCC와 결합할 수 있다.

← [트랜잭션·동시성·회복 지도](02-트랜잭션-동시성-회복.md)
