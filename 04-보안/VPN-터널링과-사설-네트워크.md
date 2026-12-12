# VPN — 공용망 위의 논리적 사설 연결

## 주제 개념지도

```text
VPN — 공유망 위의 논리적 사설 연결
├─ 전달 대상 → L2 프레임 / L3 IP 패킷
├─ 구현 방식 → 터널링·논리적 격리 / 인증·암호화
├─ 연결 대상 → Remote Access / Site-to-Site
├─ 연결 형태 → Hub-and-Spoke / Mesh
└─ 전달 정책 → Full / Split Tunnel
                 ↓
         접근 정책·라우팅·서비스 인증
```

각 가지는 독립적인 분류축이다. 성안당 Vol.3의 MPLS·VPLS·VPN(85·86·88), Vol.4의 VPN·IPsec(93·94)과 연결된다.

## 1. 왜 VPN이 필요한가?

떨어진 사용자나 네트워크를 전용선으로 연결하려면 구축·운영 비용이 든다.

VPN(Virtual Private Network)은 **공유망 위에 논리적 사설 연결을 구성하는 기술**이다.

물리적으로는 공유망을 지나지만 허용된 상대와 사설망처럼 통신할 수 있다.

```text
사설망 A ─ VPN 종단 ═ 공유망 위 논리적 연결 ═ VPN 종단 ─ 사설망 B
```

## 2. 공유망 위에서 어떻게 사설 연결을 만드는가?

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

여기서 두 개를 구분한다.

```text
터널링
→ 원래 트래픽을 다른 전달 구조 안에 넣어
  논리적인 경로를 구성

암호화 / 무결성 / 인증
→ 그 경로의 트래픽을
  도청·변조·위장으로부터 보호
```

**터널링 자체가 암호화를 보장하지는 않는다.**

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

L2 VPN은 이더넷 등을 원격 링크처럼 연결할 수 있고, L3 VPN은 IP 네트워크 간 도달성을 제공한다. MPLS(Multiprotocol Label Switching)는 레이블 기반 전달 기술로 L2 VPN(VPLS: Virtual Private LAN Service 등)과 L3 VPN을 모두 구현할 수 있다. MPLS VPN의 논리적 격리는 암호화와 별개다.

L2TP(Layer 2 Tunneling Protocol)의 이름에 L2가 들어간다고 모든 L2TP 기반 원격 접속이 이더넷 LAN 확장을 제공하는 것은 아니다. L2TPv2는 주로 PPP(Point-to-Point Protocol) 프레임을 운반하며, L2TPv3는 이더넷 등 다양한 L2 연결을 운반할 수 있다.

## 3. 터널링만으로 안전한가? — 구현 기술과 IPsec

전달 대상과 별개로 터널을 구현하고 보호할 기술을 선택한다.

IPsec(Internet Protocol Security)은 VPN 자체가 아니라 IP 패킷을 보호하는 프로토콜군이다. 터널링과 보호 기능은 서로 다른 기술을 결합하거나 하나의 프로토콜에서 제공할 수 있다.

### 대표 구현 기술과 관계

| 기술 | 원어 | 역할 및 관계 |
|---|---|---|
| PPTP | Point-to-Point Tunneling Protocol | PPP 터널링과 MPPE(Microsoft Point-to-Point Encryption) 등을 결합한 구형 VPN. 보안 취약으로 신규 사용 비권장 |
| L2F | Layer 2 Forwarding | 초기 PPP 터널링 기술. L2TP의 선행 기술 |
| L2TP | 앞서 설명 | PPTP·L2F의 기술을 바탕으로 PPP 터널링 제공. 자체 암호화 없음 |
| L2TP/IPsec | 두 기술의 결합 | L2TP의 터널링과 IPsec의 통신 보호를 결합 |
| IPsec | 앞서 설명 | IP 패킷의 인증·무결성·기밀성을 제공하는 프로토콜군 |
| SSTP | Secure Socket Tunneling Protocol | TLS(Transport Layer Security)로 보호되는 HTTPS 연결을 통해 PPP 전달 |
| OpenVPN | — | TLS 기반 제어 채널과 암호화 데이터 채널. TUN(L3)·TAP(L2) 지원 |
| WireGuard | — | UDP 기반 암호화 IP 터널(L3) |
| MPLS VPN | 앞서 설명 | 사업자 망의 논리적 격리. 암호화 자체는 보장하지 않음 |

```text
PPTP ─┐
      ├─ 선행 기술 → L2TP ── IPsec과 결합 → L2TP/IPsec
L2F ──┘

TLS 기반 보호 → SSTP / OpenVPN
독자 암호화 IP 터널 → WireGuard
레이블 기반 전달·격리 → MPLS VPN
```

위 관계는 모든 기술이 순차적으로 대체된다는 뜻이 아니다. 구현 목적과 보호 방식에 따라 공존한다.

### IPsec의 핵심 구성

```text
IPsec
├─ 패킷 보호
│  ├─ AH(Authentication Header) : 인증·무결성 (기밀성 없음)
│  └─ ESP(Encapsulating Security Payload) : 기밀성 및 설정에 따른 무결성·인증
├─ 보호 범위
│  ├─ Transport Mode : 원래 IP 헤더 유지, 상위 데이터 보호
│  └─ Tunnel Mode    : 원래 IP 패킷을 새 IP 패킷에 캡슐화
└─ 보안 연결 협상 → IKE(Internet Key Exchange) / IKEv2 (키·SA 협상)
```

SA(Security Association)는 알고리즘과 키 등 보안 매개변수의 집합이다. IKEv2는 이러한 보안 연결을 협상하는 프로토콜이지 별도의 패킷 암호화 방식이 아니다. AH·ESP 헤더 필드나 IKE 메시지 교환의 상세 암기는 현재 범위에서 제외한다.

### 적용과 한계

VPN은 전용망 구축 부담을 줄이고 접근 범위와 통신 보호를 관리할 수 있다. 반면 캡슐화·암호화 오버헤드, MTU(Maximum Transmission Unit, 최대 전송 단위) 문제, 게이트웨이 병목, 키 관리 및 접근 정책 오류를 고려해야 한다.

참조: [L2TP RFC 2661](https://www.rfc-editor.org/rfc/rfc2661), [L2TPv3 RFC 3931](https://www.rfc-editor.org/rfc/rfc3931), [IPsec RFC 4301](https://www.rfc-editor.org/rfc/rfc4301), [IKEv2 RFC 7296](https://www.rfc-editor.org/rfc/rfc7296), [VPLS RFC 4762](https://www.rfc-editor.org/rfc/rfc4762), [WireGuard](https://www.wireguard.com/).

## 4. 누구와 누구를 연결하는가?

구현 기술과 연결 대상은 별개의 분류축이다.

| 구분 | Remote Access | Site-to-Site |
|---|---|---|
| 연결 대상 | 사용자 단말 ↔ 조직망 | 네트워크 ↔ 네트워크 |
| 대표 목적 | 외부에서 내부 서비스 접근 | 지사 간 사설망 연결 |

```text
Remote Access : Laptop ═ VPN ═ Gateway ─ 조직망
Site-to-Site  : 본사망 ─ Gateway ═ VPN ═ Gateway ─ 지사망
```

Site-to-Site는 개별 호스트가 아니라 게이트웨이 단위로 연결한다.

### 어떤 형태로 연결하는가? — Hub-and-Spoke와 Mesh

Hub-and-Spoke는 중앙 허브를 경유하고, Mesh는 피어 간 직접 연결을 지향한다. 직접 연결이 어려우면 중계 서버를 사용할 수 있다. Tailscale과 NetBird는 WireGuard 기반 터널에 피어 탐색, 키 관리, 접근 정책 등을 결합한 사례다.

## 5. 실제 트래픽은 어떻게 전달되는가?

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

예를 들어 Split Tunnel은 회사망 목적지만 VPN으로 보내고 일반 인터넷은 기존 경로로 보낼 수 있다. Full Tunnel은 기본 경로까지 VPN으로 지정하는 방식이 대표적이다. VPN이 연결되어 있어도 실제 경로는 라우팅과 정책에 따라 결정된다.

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

VPN 연결 성공이 종단 간 통신 성공을 보장하지 않는다. 장애가 발생하면 인증, 가상 인터페이스, 경로 선택, 게이트웨이 이후 전달, 방화벽, 최종 서비스 순으로 확인한다.

## 기억·인출 장치

먼저 한 줄을 떠올린다.

> **VPN = 공용망 위에 만든 논리적 사설망 경로**

다음 질문에 자료 없이 답해 본다.

```text
무엇을 전달하지?
→ L2 프레임 / L3 IP 패킷

누구와 누구를 연결하지?
→ Remote Access / Site-to-Site

어떤 트래픽을 보낼까?
→ Full / Split Tunnel

어떻게 보호하지?
→ IPsec / TLS / WireGuard 등
```

