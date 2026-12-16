# LAN 구성과 스위칭

## 0. 전체 구조

```text
LAN 구성과 스위칭
├─ ① 물리적 연결 — 장치를 어떻게 연결하는가?
│  └─ Outlet / Patch Panel / Switch
├─ ② 프레임 전달 — 출력 방향을 어떻게 결정하는가?
│  └─ MAC 학습 / Forwarding / Flooding
├─ ③ 논리적 분리 — 전달 범위를 어떻게 나누는가?
│  └─ VLAN / Access·Trunk / Subnet / Inter-VLAN Routing
└─ ④ 망 확장 — 규모 증가에 어떻게 대응하는가?
   └─ MAC Table / Link Aggregation / VLAN / STP
```

## 1. 물리적 연결

```text
PC ─ Outlet ═══ Patch Panel ─ Switch Port
              고정 배선       패치 케이블
```

Patch Panel은 고정 배선을 종단하는 수동 장치이며 프레임을 처리하지 않는다. Switch는 프레임을 전달한다. 점대점 링크는 물리적으로 1:1이지만 한 스위치 포트 너머에 여러 단말이 존재할 수 있다.

## 2. 프레임 전달

```text
Switch A ─ P1 ─ Switch B
                 ├─ Host A (AA)
                 └─ Host B (BB)

Switch A의 MAC Table
AA → P1
BB → P1
```

**학습:** 수신 프레임의 출발지 MAC과 수신 포트를 VLAN별로 기록한다.

**전달:** 목적지 MAC과 VLAN으로 출력 포트를 조회한다. 목적지를 모르면 같은 VLAN의 다른 전달 가능 포트로 Flooding한다. Broadcast도 같은 VLAN 범위에서 전달한다.

MAC은 전달 대상, 스위치 포트는 전달 방향이다. TCP·UDP Port는 전송 계층의 통신 종단 식별자다.

## 3. 논리적 분리

```text
망 분리
├─ L2 → VLAN / Broadcast Domain
│  ├─ Access → 일반적으로 단일 VLAN
│  └─ Trunk → 복수 VLAN / IEEE 802.1Q
└─ L3 → Subnet / Inter-VLAN Routing
```

VLAN은 논리적 L2 망이며 Broadcast Domain은 브로드캐스트가 전달되는 범위다. 스위치 자체가 브로드캐스트 범위를 자동 분리하는 것은 아니다.

**Access / Trunk:** Access는 일반적으로 단말을 하나의 VLAN에 연결한다. Trunk는 하나의 링크에서 여러 VLAN을 운반하며 일반적으로 802.1Q 태그로 구분한다. Trunk 자체는 VLAN 간 라우팅을 하지 않는다.

**Subnet:** IP Prefix로 나눈 L3 주소 범위다. VLAN과 Subnet은 별개 개념이지만 일반적으로 1:1로 대응시켜 L2·L3 경계와 관리 정책을 명확히 한다.

```text
Host A ─ VLAN 10 ─ Router/L3 Switch ─ VLAN 20 ─ Host B
          Subnet A                    Subnet B
```

**Inter-VLAN Routing:** 다른 VLAN 사이의 IP 전달에는 L3 라우팅이 필요하다. 송신자는 다른 Subnet으로 보낼 때 다음 홉의 MAC을 사용한다. 라우터는 다음 링크에 맞게 프레임을 재구성하며 목적지 IP는 일반적으로 유지된다.

VLAN은 망 분리 기반이며 실제 접근 통제에는 ACL·Firewall 등의 정책이 필요하다.

## 4. 망 확장

| 문제 | 대응 |
|---|---|
| MAC 학습량 증가 | 테이블 용량 고려 |
| 공통 링크 병목 | Link Aggregation |
| Broadcast 범위 증가 | VLAN |
| 중복 경로 Loop | STP |

물리적 연결 확장과 논리적 망 분리, 네트워크 간 라우팅은 서로 다른 문제다.

→ [건물 배선과 인터넷 접속](_보충학습/건물-배선과-인터넷-접속.md): 실제 배선 및 접속 구성.
