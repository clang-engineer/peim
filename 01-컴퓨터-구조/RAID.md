# RAID 개념지도

RAID는 여러 저장장치의 데이터 배치와 중복성으로 성능·용량 효율·장애 허용을 절충한다.

## 0. 전체 구조

```text
RAID
├─ ① 기본 원리 → Striping / Mirroring / Parity
├─ ② 구성 → RAID 0 / 1 / 5 / 6 / 10
└─ ③ 선택·운영 → 성능 / 용량 / 장애 허용 / Write Penalty / Rebuild
```

## 1. 기본 원리

```text
Striping    → D1: A C / D2: B D    (병렬 입출력)
Mirroring   → D1: A B / D2: A B    (복제)
Parity      → D1: A / D2: B / D3: P(A,B) (복구 정보)
```

Striping은 서로 다른 블록을 여러 장치에 배치한다. Mirroring은 같은 내용을 복제한다. Parity는 전체 복제 없이 복구 정보를 유지한다. RAID 5의 단일 Parity는 XOR로 한 블록의 손실을 복구할 수 있다.

## 2. 구성

| RAID | 구성 | 최소 디스크 | 장애 허용 | 사용 가능 용량 |
|---|---|---:|---|---|
| 0 | Striping | 2 | 없음 | N×C |
| 1 | Mirroring | 2 | 복제본 하나만 남으면 동작 | C(단일 Mirror Set) |
| 5 | 분산 단일 Parity | 3 | 1개 | (N−1)×C |
| 6 | 분산 이중 Parity | 4 | 2개 | (N−2)×C |
| 10 | Mirror Set 간 Striping | 4 | 장애 조합에 따라 다름 | N×C/2 |

N은 디스크 수, C는 동일한 디스크의 용량이다. RAID 10은 2중 복제의 일반적 구성을 가정한다.

4×1TB 예: RAID 0=4TB, RAID 1(4중 복제)=1TB, RAID 5=3TB, RAID 6·10=2TB. 메타데이터 등 오버헤드는 제외한다.

```text
RAID 10
       Striping
        /    \
 [D1 ↔ D2] [D3 ↔ D4]
    Mirror     Mirror

D1·D3 장애 → 각 Mirror에 정상 디스크 존재
D1·D2 장애 → 한 Mirror 전체 소실
```

RAID 1은 복제, RAID 10은 복제 그룹 사이의 병렬 배치를 함께 제공한다.

## 3. 선택·운영

**쓰기 성능:** RAID 0은 서로 다른 데이터의 병렬 쓰기에 모든 디스크를 활용한다. RAID 10은 일부 I/O를 복제에 사용하므로 동일한 디스크 수의 RAID 0과 항상 같은 성능이 아니다.

**Write Penalty:** RAID 5·6에서 일부 데이터가 바뀌면 Parity도 갱신해야 한다.

```text
RAID 5 작은 쓰기 (Read-Modify-Write 예)
기존 Data·Parity 읽기 → 새 Parity 계산
                      → 새 Data·Parity 쓰기
```

RAID 6은 이중 Parity를 관리한다. 전체 Stripe 쓰기나 캐시·컨트롤러 최적화에 따라 실제 비용은 달라진다.

**Rebuild:** 장애 장치 교체 후 미러나 패리티로 데이터 재구성. RAID 10은 미러 복사를 활용하고 RAID 5/6은 남은 데이터와 Parity를 활용한다. 복구 시간과 성능은 매체·용량·부하에 따라 달라진다.

**선택:** RAID 10은 작은 Random Write가 많은 환경에 유리할 수 있고, RAID 5/6은 용량 효율과 장애 허용을 절충한다. RAID는 장치 장애 대응 수단이며 삭제·오염·재해에 대한 백업을 대체하지 않는다.

← [보조기억장치와 저장 시스템](03-보조기억장치-저장시스템.md)
