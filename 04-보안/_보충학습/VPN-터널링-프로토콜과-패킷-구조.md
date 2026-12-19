# VPN 터널링 프로토콜과 패킷 구조 — 보충학습

[네트워크 보안](../03-네트워크-보안.md)의 VPN 원리를 실제 캡슐화와 전달 제약으로 확대한다.

## 0. 전체 구조

```text
VPN 패킷 구조
├─ ① 원본 전달 단위와 캡슐화 : L2 / L3
├─ ② PPP 기반 터널 : 링크 설정·PPTP·L2F·L2TP
├─ ③ IPsec : AH / ESP, 전송 / 터널, L2TP/IPsec
├─ ④ 그 밖의 구현 : TUN·TAP·GRE·MPLS·TLS VPN
└─ ⑤ 전달 제약 : 라우팅·MTU/MSS·NAT-T
```

## 1. 원본 전달 단위와 캡슐화

| 전달 단위 | 제공 서비스 | 예시 | 운영 관점 |
|---|---|---|---|
| L2 프레임 | 가상 링크·LAN | VPLS, L2TPv3 | 브로드캐스트·MAC 학습 |
| L3 IP 패킷 | 가상 IP 네트워크 | MPLS L3 VPN, WireGuard | 주소·라우팅 |

L2TPv2는 PPP 프레임을, L2TPv3는 이더넷 등 다양한 L2 연결을 운반한다. PPP 원격 접속이 항상 LAN 확장을 뜻하는 것은 아니다.

## 2. PPP 기반 터널

```text
PPP 링크 협상
LCP(Link Control Protocol) : 링크 설정
  ↓ 필요시 PAP / CHAP 인증
NCP(Network Control Protocol) : 네트워크 계층 설정 (IPCP 등)
  ↓
IP 패킷을 PPP 프레임으로 전달
```

PPP는 회선/패킷 교환 방식이 아니라 L2 링크 프로토콜이다. PPP의 위치와 터널 종단이 반드시 일치하지는 않는다.

```text
PPTP (대표 단말 시작형)
PC ─ ISP ─ 인터넷 ─ 회사 VPN 서버
 └──────── PPTP 터널 ────────┘

L2F (대표 ISP 시작형)
PC ─ 전화망 ─ ISP ─ 인터넷 ─ 회사 VPN 서버
               └──── L2F 터널 ────┘
 └─────────── PPP 링크 ───────────┘

PPP  [ PPP | 내부 IP | 데이터 ]
PPTP [ 외부 IP | GRE | PPP | 내부 IP | 데이터 ]
L2TP [ 외부 IP | UDP | L2TP | PPP | 내부 IP | 데이터 ]
```

PPTP는 별도의 TCP 제어 연결과 확장 GRE를 사용한다. L2TPv2는 UDP 기반 제어·데이터 전달을 사용한다. PAP(Password Authentication Protocol)는 비밀번호 기반, CHAP(Challenge Handshake Authentication Protocol)은 Challenge-Response 방식이다. IPCP(IP Control Protocol)는 IP 계층 설정에 활용된다.

## 3. IPsec

```text
원본      [ IP | TCP | 데이터 ]
AH 전송   [ IP | AH | TCP | 데이터 ]
AH 터널   [ 외부 IP | AH | 내부 IP | TCP | 데이터 ]
ESP 전송  [ IP | ESP | 암호화(TCP | 데이터) | 인증값 ]
ESP 터널  [ 외부 IP | ESP | 암호화(내부 IP | TCP | 데이터) | 인증값 ]
```

ESP는 암호화와 무결성 보호를 모두 적용한 구성 기준이며 트레일러 등을 생략했다. AH는 변경되지 않는 IP 헤더 필드도 인증하나 ESP는 외부 IP 헤더를 인증하지 않는다. IKE에서 방향별 SA(Security Association)를 설정하고 패킷에는 AH 또는 ESP를 적용한다. 키 자체를 평문으로 전송하지 않는다.

```text
PC A ─ Gateway A ══ 터널 ══ Gateway B ─ PC B
내부 IP : PC A → PC B
외부 IP : Gateway A → Gateway B
```

외부 주소는 터널 종단을 나타낸다. Gateway B는 검증·복원 후 내부 목적지로 라우팅한다. 전송 모드는 기존 IP 경로를 보호할 뿐 새 IP 터널을 구성하지 않는다.

### L2TP/IPsec 결합

```text
원본       [ 내부 IP | 데이터 ]
PPP        [ PPP | 내부 IP | 데이터 ]
L2TP       [ 외부 IP | UDP | L2TP | PPP | 내부 IP | 데이터 ]
ESP 전송   [ 외부 IP | ESP | 암호화(UDP | L2TP | PPP | 내부 IP | 데이터) ]
```

L2TP가 외부 IP 헤더를 갖추기 때문에 ESP 전송 모드로 보호할 수 있다. 그림은 데이터 캡슐화 순서이며 실제 연결 수립에서는 IKE로 IPsec 보호를 먼저 준비한다. RFC 3193은 ESP 전송 모드 지원을 필수, 터널 모드는 선택 사항으로 규정한다.

## 4. 그 밖의 구현

| 기술 | 패킷 또는 전달 구조 |
|---|---|
| TUN / TAP | 가상 인터페이스로 IP 패킷 / Ethernet 프레임 전달 |
| GRE / IP-in-IP | 다양한 패킷 / IP 패킷을 IP로 캡슐화(자체 암호화 없음) |
| SSTP | TLS로 보호되는 HTTPS 연결 위 PPP 전달 |
| OpenVPN | TLS 기반 제어 채널, 암호화된 데이터 채널, TUN/TAP |
| WireGuard | UDP 안의 인증·암호화된 원본 IP 패킷 |
| VPLS(Virtual Private LAN Service) | MPLS망 등에서 고객별 가상 L2 LAN 제공 |

```text
IP 터널     [ 외부 IP | 원본 IP 패킷 ]
MPLS L3 VPN [ 전달 라벨 | VPN 라벨 | 원본 IP 패킷 ]
```

대표 MPLS L3 VPN에서 전달 라벨은 출구까지의 전달에, VPN 라벨은 출구의 고객망 전달에 사용된다. 전달 라벨은 중간 장비에서 교체될 수 있다. 사업자망 고객별 전달 정보 분리가 기밀성을 보장하는 것은 아니다.

## 5. 전달 제약

```text
애플리케이션 → OS 라우팅
                 ├─ VPN 가상 인터페이스 → 터널
                 └─ 물리 인터페이스 → 기존 경로
```

- **MTU/MSS:** 캡슐화는 헤더를 추가하므로 MTU(Maximum Transmission Unit)를 초과하면 단편화·폐기가 발생할 수 있다. 터널 MTU 조정 또는 TCP MSS(Maximum Segment Size) 조정이 대응 방법이다.
- **NAT-T(NAT Traversal):** NAT는 주소·포트를 변경하므로 AH의 헤더 인증과 충돌한다. 기본 ESP는 포트가 없는 IP 프로토콜이므로 NAT 통과에 제약이 있을 수 있다. ESP를 UDP로 감싸 전달하는 NAT-T를 사용하면 이 문제를 완화할 수 있다.
- **UDP 기반 터널:** 내부 TCP 위에 외부 TCP 재전송·순서 제어가 중복되는 TCP-over-TCP 문제를 피할 수 있다. WireGuard의 Endpoint Roaming은 인증된 패킷으로 상대 접속 주소를 갱신하며, NAT 통과·피어 탐색·중계는 Tailscale 등 솔루션에서 보완한다.
- **경로·정책:** 터널 인증 → 라우팅·방화벽·ACL → 서비스 인증·인가. 경로 광고·승인과 접근 정책은 별개다. Subnet Router·Exit Node의 경로와 중앙 관리·데이터 전달의 구분은 상위 지도 참조.

참조: [PPP RFC 1661](https://www.rfc-editor.org/rfc/rfc1661), [PPTP RFC 2637](https://www.rfc-editor.org/rfc/rfc2637), [L2F RFC 2341](https://www.rfc-editor.org/rfc/rfc2341), [L2TP RFC 2661](https://www.rfc-editor.org/rfc/rfc2661), [L2TPv3 RFC 3931](https://www.rfc-editor.org/rfc/rfc3931), [GRE RFC 2784](https://www.rfc-editor.org/rfc/rfc2784), [IP-in-IP RFC 2003](https://www.rfc-editor.org/rfc/rfc2003).

참조: [IPsec RFC 4301](https://www.rfc-editor.org/rfc/rfc4301), [AH RFC 4302](https://www.rfc-editor.org/rfc/rfc4302), [ESP RFC 4303](https://www.rfc-editor.org/rfc/rfc4303), [IKEv2 RFC 7296](https://www.rfc-editor.org/rfc/rfc7296), [L2TP/IPsec RFC 3193](https://www.rfc-editor.org/rfc/rfc3193), [VPLS RFC 4762](https://www.rfc-editor.org/rfc/rfc4762), [WireGuard](https://www.wireguard.com/), [Subnet Router](https://tailscale.com/kb/1019/subnets), [Exit Node](https://tailscale.com/kb/1103/exit-nodes).
