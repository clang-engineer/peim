# VPN — 공용망 위의 논리적 사설 연결

## 0. 전체 구조

```text
VPN — 공유망 위의 논리적 사설 연결
├─ ① 필요성 → 전용망 구축·운영 부담
├─ ② 연결 구성
│  ├─ 대상 → Remote Access / Site-to-Site
│  └─ 형태 → Hub-and-Spoke / Mesh (제어·데이터 경로)
├─ ③ 사설 연결 → 터널링 / L2·L3 VPN
├─ ④ 트래픽 전달
│  ├─ 경로 → 라우팅 / Full·Split Tunnel
│  └─ 접근 경계 → 네트워크 정책 / 서비스 인증·인가
└─ ⑤ 구현·보호 → GRE·IP-in-IP / PPTP·L2TP / IPsec / TLS / WireGuard
```

전달 대상·보호 방식·연결 구성·전달 정책은 서로 독립적인 분류축이다.

## 1. 왜 VPN이 필요한가?

떨어진 사용자나 네트워크를 전용선으로 연결하려면 구축·운영 비용이 든다.

VPN(Virtual Private Network)은 **공유망 위에 논리적 사설 연결을 구성하는 기술**이다. 전용망을 직접 구축하지 않고도 사설망처럼 통신할 수 있다.

```text
사설망 A ─ VPN 종단 ═ 공유망 위 논리적 연결 ═ VPN 종단 ─ 사설망 B
```

## 2. 누구와 누구를 연결하는가?

```text
연결 구성
├─ 연결 대상
│  ├─ Remote Access → 사용자 ↔ 조직망
│  └─ Site-to-Site → 망 ↔ 망
└─ 연결 형태
   ├─ Hub-and-Spoke → 중앙 허브 경유
   └─ Mesh → 피어 간 직접 연결 지향
```

| 구분 | Remote Access | Site-to-Site |
|---|---|---|
| 연결 대상 | 사용자 단말 ↔ 조직망 | 네트워크 ↔ 네트워크 |
| 대표 목적 | 외부에서 내부 서비스 접근 | 지사 간 사설망 연결 |

```text
Remote Access : Laptop ═ VPN ═ Gateway ─ 조직망
Site-to-Site  : 본사망 ─ Gateway ═ VPN ═ Gateway ─ 지사망
```

### 어떤 형태로 연결하는가? — Hub-and-Spoke와 Mesh

Hub-and-Spoke는 중앙 허브를 경유하고, Mesh는 피어 간 직접 연결을 지향한다. 직접 연결이 어려우면 중계 서버를 사용할 수 있다. 제어 경로(Control Plane)는 피어의 주소·공개키와 접근 정책을 관리하고, 데이터 경로(Data Plane)는 실제 패킷을 전달한다. 중앙 제어 서버가 있어도 데이터는 피어 간 직접 전달할 수 있다.

```text
기기 A ── 제어 정보 교환 ── 제어 서버 ── 제어 정보 교환 ── 기기 B
기기 A ═══════════════ 암호화 데이터 직접 전달 ═══════════════ 기기 B
```

WireGuard는 암호화 터널 프로토콜이며, Tailscale과 NetBird는 여기에 피어 탐색, 키 관리, 접근 정책 등을 결합한 솔루션이다.

## 3. 공유망 위에서 어떻게 사설 연결을 만드는가?

```text
사설 연결
├─ 터널링 → 캡슐화·복원
└─ 전달 대상
   ├─ L2 VPN → 프레임 / 가상 링크
   └─ L3 VPN → IP 패킷 / 라우팅
```

터널링은 원래 프레임이나 패킷을 다른 전달 형식으로 캡슐화해 공유망을 통과시키는 방식이다.

```text
원래 트래픽
     ↓
VPN 종단
     ↓
캡슐화 / 필요시 보호
     ↓
공유망
     ↓
VPN 종단
     ↓
원래 트래픽 복원
     ↓
사설망 목적지
```

터널링은 전달 경로를 구성하고, 암호화·무결성·인증은 각각 도청·변조·위장에 대응한다. **터널링 자체가 암호화를 보장하지는 않는다.**

### 무엇을 터널링하는가? — L2 VPN과 L3 VPN

L2(Layer 2)는 데이터 링크 계층, L3(Layer 3)는 네트워크 계층이다.

| 구분 | L2 VPN | L3 VPN |
|---|---|---|
| 제공 서비스 | 가상의 링크 또는 LAN | 가상의 IP 네트워크 |
| 전달 단위 | L2 프레임 | IP 패킷 |
| 대표 사례 | VPLS, L2TPv3 | MPLS L3 VPN, WireGuard |
| 고려사항 | 브로드캐스트 범위, MAC 학습 | 주소·라우팅 정책 |

```text
L2 VPN: LAN A ── 가상 L2 연결 ── LAN B
L3 VPN: Subnet A ── IP 라우팅 ── Subnet B
```

MPLS(Multiprotocol Label Switching)는 레이블 기반 전달 기술로 L2 VPN(VPLS: Virtual Private LAN Service 등)과 L3 VPN을 구현할 수 있다. 논리적 격리는 제공하지만 자체적으로 암호화를 보장하지 않는다.

L2TPv2는 PPP(Point-to-Point Protocol) 프레임을, L2TPv3는 이더넷 등 다양한 L2 연결을 운반한다. 따라서 L2TP 기반 원격 접속이 항상 LAN 확장을 의미하지는 않는다.

## 4. 실제 트래픽은 어떻게 전달되는가?

```text
트래픽 전달
├─ 경로 선택 → 라우팅 / Full·Split Tunnel
├─ SSH 터널링과 VPN의 경계 → 연결 전달 / 망 연결
└─ 연결과 접근 권한 → VPN 인증 / 망 정책 / 서비스 인증·인가
```

대표적인 L3 클라이언트 VPN은 OS에 가상 인터페이스를 만들고 라우팅 정책으로 전달 범위를 결정한다.

```text
애플리케이션
   ↓
OS 라우팅 테이블
   ├─ VPN 가상 인터페이스 → 터널 → VPN 게이트웨이
   └─ 물리 네트워크 인터페이스 → 기존 네트워크 경로
```

| 정책 | 전달 범위 | 고려사항 |
|---|---|---|
| Full Tunnel | 일반 인터넷 트래픽까지 VPN 경유 | 중앙 통제에 유리, 게이트웨이 부하 증가 |
| Split Tunnel | 지정된 목적지·트래픽만 VPN 경유 | 부하 감소, 외부 통신 통제 범위 변화 |

Full Tunnel은 기본 경로까지 VPN으로 지정하고, Split Tunnel은 예를 들어 회사망 경로만 VPN으로 지정한다.

### SSH 터널링과 VPN의 경계

일반적인 SSH 포트 포워딩은 특정 TCP 연결이나 SOCKS 프록시를 SSH 채널로 전달한다. VPN은 네트워크 트래픽을 위한 논리적 경로를 제공한다. 자세한 동작은 [SSH 터널링과 포트 포워딩](SSH-Tunneling-Port-Forwarding.md)을 참고한다.

### 연결과 접근 권한은 별개다

```text
VPN 인증 → 연결 허용
    ↓
라우팅·방화벽·ACL(Access Control List) → 목적지 도달 및 접근 허용
    ↓
서비스 인증·인가 → 실제 서비스 사용 허용
```

VPN 연결 성공은 목적지 도달이나 서비스 사용 권한을 보장하지 않는다.

## 5. 터널링만으로 안전한가? — 구현 기술과 IPsec

```text
구현·보호
├─ 대표 구현 기술과 관계
│  ├─ 일반 캡슐화 → GRE / IP-in-IP
│  ├─ PPP 터널링 → PPTP / L2F / L2TP
│  ├─ IP 계층 보호 → IPsec (L2TP와 결합 가능)
│  ├─ TLS 기반 → SSTP / OpenVPN
│  └─ 암호화 IP 터널 → WireGuard
├─ IPsec의 핵심 구성 → AH·ESP / 보호 모드 / IKE
└─ 적용과 한계 → MTU / 처리 부담 / 키 관리
```

전달 대상과 별개로 터널을 구현하고 보호할 기술을 선택한다.

IPsec은 VPN 자체가 아니라 IP 패킷을 보호하는 프로토콜군이다. 터널링과 보호 기능은 서로 다른 기술을 결합하거나 하나의 프로토콜에서 제공할 수 있다.

### 대표 구현 기술과 관계

| 기술 | 원어 | 역할 및 관계 |
|---|---|---|
| GRE | Generic Routing Encapsulation | 다양한 네트워크 프로토콜을 IP 위에 캡슐화. 자체 암호화 없음 |
| IP-in-IP | IP encapsulation within IP | IP 패킷을 다른 IP 패킷에 캡슐화. 자체 암호화 없음 |
| PPTP | Point-to-Point Tunneling Protocol | PPP 터널링과 MPPE(Microsoft Point-to-Point Encryption) 등을 결합한 구형 VPN. 보안 취약으로 신규 사용 비권장 |
| L2F | Layer 2 Forwarding | 초기 PPP 터널링 기술. L2TP의 선행 기술 |
| L2TP | Layer 2 Tunneling Protocol | PPTP·L2F의 기술을 바탕으로 PPP 터널링 제공. 자체 암호화 없음 |
| L2TP/IPsec | 두 기술의 결합 | L2TP의 터널링과 IPsec의 통신 보호를 결합 |
| IPsec | Internet Protocol Security | IP 패킷의 인증·무결성·기밀성을 제공하는 프로토콜군 |
| SSTP | Secure Socket Tunneling Protocol | TLS(Transport Layer Security)로 보호되는 HTTPS 연결을 통해 PPP 전달 |
| OpenVPN | — | TLS 기반 제어 채널과 암호화 데이터 채널. TUN(L3)·TAP(L2) 지원 |
| WireGuard | — | UDP 기반 암호화 IP 터널(L3) |

```text
PPTP ─┐
      ├─ 선행 기술 → L2TP ── IPsec과 결합 → L2TP/IPsec
L2F ──┘

TLS 기반 보호 → SSTP / OpenVPN
독자 암호화 IP 터널 → WireGuard
```

초기 원격 접속 터널링, IP 계층 보호, TLS 기반 원격 접속, 경량 암호화 터널은 서로 다른 문제를 해결하며 발전했다. WireGuard가 IPsec이나 TLS VPN을 모두 대체한 것은 아니다.

### IPsec의 핵심 구성

```text
IPsec
├─ 패킷 보호
│  ├─ AH(Authentication Header) : 인증·무결성 (기밀성 없음)
│  └─ ESP(Encapsulating Security Payload) : 설정에 따라 기밀성·무결성·인증
├─ 보호 범위
│  ├─ Transport Mode : 원래 IP 헤더 유지, 상위 데이터 보호(AH는 일부 IP 헤더도 인증)
│  └─ Tunnel Mode    : 원래 IP 패킷을 새 IP 패킷에 캡슐화
└─ 보안 연결 협상 → IKE(Internet Key Exchange) / IKEv2 (키·SA 협상)
```

SA(Security Association)는 알고리즘과 키 등 보안 매개변수의 집합이다. IKEv2는 SA를 협상하며, 실제 패킷 보호는 AH 또는 ESP가 담당한다.

### 적용과 한계

캡슐화는 패킷 크기를 늘려 MTU(Maximum Transmission Unit, 최대 전송 단위) 문제를 일으킬 수 있다. 암호화 처리와 중앙 게이트웨이는 병목이 될 수 있으며, 키와 접근 정책 관리도 필요하다.

참조: [GRE RFC 2784](https://www.rfc-editor.org/rfc/rfc2784), [IP-in-IP RFC 2003](https://www.rfc-editor.org/rfc/rfc2003), [L2TP RFC 2661](https://www.rfc-editor.org/rfc/rfc2661), [L2TPv3 RFC 3931](https://www.rfc-editor.org/rfc/rfc3931), [IPsec RFC 4301](https://www.rfc-editor.org/rfc/rfc4301), [IKEv2 RFC 7296](https://www.rfc-editor.org/rfc/rfc7296), [VPLS RFC 4762](https://www.rfc-editor.org/rfc/rfc4762), [WireGuard](https://www.wireguard.com/).
