# 무선 LAN과 매체 접근

## 0. 전체 구조

```text
무선 LAN과 매체 접근
├─ ① 공유 매체 — 충돌에 어떻게 대응하는가?
│  ├─ 유선 → CSMA/CD
│  └─ 무선 → CSMA/CA / Hidden Node
├─ ② 무선 접속 — 단말이 어떻게 망에 연결되는가?
│  └─ AP 탐색 / 인증·Association / 보안 / IP 설정
└─ ③ 효율·이동성 — 무선 자원과 연결을 어떻게 활용하는가?
   └─ Channel / MIMO / Roaming·Handover
```

## 1. 공유 매체

| 구분 | CSMA/CD | CSMA/CA |
|---|---|---|
| 대표 환경 | 공유 반이중 Ethernet | WLAN |
| 원리 | 충돌 감지 후 재시도 | 충돌 회피 후 전송 |
| 주요 수단 | 매체 감지 / Backoff | 매체 감지 / IFS / Backoff / ACK |

현대 전이중 스위치 기반 Ethernet에서는 CSMA/CD가 필요하지 않다. 무선은 송신 중 다른 신호를 정확히 듣기 어렵고 Hidden Node 문제도 있어 충돌 회피를 사용한다.

```text
CSMA/CA
채널 감지 → IFS·Random Backoff → 전송 → ACK 확인
                                      └─ 실패 시 재시도
```

**Hidden Node:** 서로의 신호는 듣지 못하지만 같은 AP에 도달하는 단말이 동시에 송신할 수 있다.

```text
단말 A ── RTS ──→ AP
단말 A ←─ CTS ─── AP ── CTS ──→ 단말 B
                                 └─ NAV 설정·대기
단말 A ── DATA ─→ AP
단말 A ←─ ACK ─── AP
```

RTS/CTS는 주변 단말에 송신 예정 구간을 알려 충돌을 줄인다. NAV(Network Allocation Vector)는 매체 예약 시간을 기록한다. 제어 프레임 비용이 추가되는 Trade-off가 있다.

## 2. 무선 접속

```text
AP 탐색 (Beacon / Probe)
    ↓
인증 / Association / 보안 설정
    ↓
IP 설정 (DHCP 등)
    ↓
ARP / Neighbor Discovery → IP 통신
```

AP(Access Point)는 무선 단말의 접속 지점이다. AP 발견, 링크 연결, 보안 설정, IP 주소 획득은 서로 다른 문제이며 실제 순서는 보안 방식에 따라 달라질 수 있다. 무선 연결 성공이 IP 통신 성공을 보장하지 않는다.

## 3. 효율·이동성

**Channel:** 같은 채널의 단말은 무선 매체를 공유한다. 채널 분리는 간섭을 줄이는 데 활용한다.

**MIMO(Multiple-Input Multiple-Output):** 다중 송수신 안테나를 활용해 전송 효율 등을 개선한다.

**Roaming / Handover:** AP 또는 Cell 변경 시 통신 연속성을 유지하는 문제다.
