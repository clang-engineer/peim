# SSD 개념지도

SSD는 반도체 저장장치다. 물리 형태·전송 인터페이스·명령 규약·NAND 특성은 독립적인 분류축이다.

## 0. 전체 구조

```text
SSD
├─ ① 연결 구조
│  ├─ Form Factor → M.2 / 2.5-inch / Add-in Card
│  ├─ Interface → SATA / PCIe
│  └─ 명령·Host Interface → AHCI / NVMe
├─ ② 저장 매체 → NAND / SLC·MLC·TLC·QLC
├─ ③ 내부 관리 → Controller / FTL / GC / Wear Leveling
└─ ④ 성능·비용 → Link / Queue / NAND 병렬성 / SLC Cache / DRAM·HMB
```

## 1. 연결 구조

```text
Application / OS → Storage Driver
      ↓ 명령 전달(AHCI·NVMe 등)
SATA 또는 PCIe 연결 → SSD Controller → NAND Flash
```

| 구분 | 역할 | 대표 기술 |
|---|---|---|
| Form Factor | 물리 형태·크기 | M.2 / 2.5-inch / Add-in Card |
| Interface | 전송 통로 | SATA / PCIe |
| 명령·Host Interface | 저장 요청 전달 | AHCI / NVMe |

M.2 2280은 폭 22mm·길이 80mm의 형태다. M.2는 SATA 또는 PCIe와 결합할 수 있으며, 2.5-inch에도 SATA 및 U.2 계열 NVMe 장치가 있다. 슬롯의 Key·인터페이스 호환성을 확인해야 한다.

| 대표 조합 | 물리 형태 | 연결 | 명령 |
|---|---|---|---|
| M.2 SATA SSD | M.2 | SATA | AHCI/SATA 계열 |
| M.2 NVMe SSD | M.2 | PCIe | NVMe |

AHCI는 SATA 컨트롤러의 Host Interface로 HDD 시대의 요구가 반영되어 있다. NVMe는 비휘발성 메모리의 병렬성을 활용하는 다중 명령 큐를 제공한다. NVMe-oF처럼 PCIe 외의 전송 구조와도 결합할 수 있다.

## 2. 저장 매체

| NAND 유형 | Cell당 Bit | 상태 수 |
|---|---:|---:|
| SLC | 1 | 2 |
| MLC | 2 | 4 |
| TLC | 3 | 8 |
| QLC | 4 | 16 |

동일 조건에서 Cell당 Bit가 증가하면 저장 밀도와 비용 효율은 커지지만 전압 상태 구분 부담이 증가해 지연·수명에 영향을 줄 수 있다. NAND는 보통 Page 단위로 읽고 기록하며 Block 단위로 삭제한다.

## 3. 내부 관리

```text
Host 논리 Block 주소
      ↓ Controller / FTL
NAND 물리 Page·Block
      ├─ Garbage Collection → 유효 데이터 이동·공간 회수
      └─ Wear Leveling → 기록·삭제 수명 분산
```

FTL(Flash Translation Layer)은 논리 주소와 물리 위치를 매핑해 Flash의 물리 제약을 감춘다.

## 4. 성능·비용

**전송:** SATA III Link는 6Gb/s이며 실제 데이터 처리량은 오버헤드 때문에 더 낮다. PCIe는 세대·Lane 수에 따라 대역폭이 달라진다. NVMe의 다중 Queue와 Controller·NAND 병렬성도 성능에 영향을 준다.

**SLC Cache:** TLC/QLC의 일부 NAND를 SLC처럼 사용해 짧은 쓰기를 빠르게 처리할 수 있다. 캐시 소진 후 지속 쓰기 성능이 달라질 수 있다.

**DRAM/HMB:** FTL 매핑 등 메타데이터 캐시에 전용 DRAM 또는 Host Memory Buffer를 활용할 수 있다. NAND 종류와는 독립적인 설계 축이다.

예: M.2 2280 PCIe 4.0 x4 NVMe TLC 2TB

- 물리 형태: M.2 2280
- 연결: PCIe 4.0 x4
- 명령: NVMe
- 매체: TLC / 용량: 2TB

실제 성능·수명은 Controller, Firmware, Over-Provisioning, 발열, 용량, Workload 등에 따라 달라진다.

← [보조기억장치와 저장 시스템](03-보조기억장치-저장시스템.md)
