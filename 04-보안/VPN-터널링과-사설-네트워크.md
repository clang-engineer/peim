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

각 가지는 독립적인 분류축이다. VPN의 필요성에서 출발해 전달 대상과 보호 방식, 실제 연결 및 운영 경계를 이해한다. 성안당 Vol.3의 MPLS·VPLS·VPN(85·86·88), Vol.4의 VPN·IPsec(93·94)과 연결된다.

## 이 문서에서 되짚을 질문

- VPN은 단순히 Traffic을 암호화하는 기술인가?
- 공용 Internet을 사용하는데 왜 "Private Network"라고 부르는가?
- VPN에서 Tunnel은 무엇을 의미하는가?
- Remote Access VPN과 Site-to-Site VPN은 무엇이 다른가?
- Full Tunnel과 Split Tunnel은 무엇을 기준으로 나뉘는가?
- VPN과 SSH Tunneling은 무엇이 다른가?
- IPsec은 VPN 자체인가, VPN을 구현하는 기술인가?

## 1. 왜 VPN이 필요한가?

서로 떨어진 사용자나 Network를 전용선처럼 연결하고 싶지만 실제 물리망을 직접 구축하는 것은 비용과 운영 부담이 크다.

```text
떨어진 사용자 / 사설 Network
        ↓
직접 전용 Network 구축은 부담
        ↓
Internet 같은 공용 Network 사용
        ↓
그 위에 논리적인 사설 연결 구성
        ↓
VPN
```

VPN(Virtual Private Network)은 **공용 Network 위에 논리적인 Private Network 연결을 만드는 큰 개념**이다.

따라서 VPN을 단순히 "암호화 통신"이라고만 외우지 않는다.

```text
Public Network
────────────────────────────────

Private Network A
      │
      │   ===== VPN Tunnel =====
      │  /                      \
      ▼ /                        \ ▼
 VPN Endpoint                 VPN Endpoint
                                  │
                                  ▼
                           Private Network B
```

물리적으로는 공용망을 지나지만, 사용자나 조직 입장에서는 허용된 상대와 사설 Network처럼 통신할 수 있는 논리적 경로를 만든다.

## 2. 공유망 위에서 어떻게 사설 연결을 만드는가?

VPN에서는 원래 전달하려던 Packet이나 Traffic을 VPN Endpoint 사이의 전달 형식 안에 넣어 공용망을 통과시킬 수 있다.

```text
원래 Traffic
     ↓
VPN Endpoint
     ↓
Tunnel용 Encapsulation / 보호
     ↓
Public Network
     ↓
VPN Endpoint
     ↓
원래 Traffic 복원
     ↓
Private Destination
```

여기서 두 개를 구분한다.

```text
Tunneling
→ 원래 Traffic을 다른 전달 구조 안에 넣어
  논리적인 경로를 구성

Encryption / Integrity / Authentication
→ 그 경로의 Traffic을
  도청·변조·위장으로부터 보호
```

VPN 구현 방식에 따라 제공되는 보안 속성은 달라질 수 있으므로 **Tunnel = Encryption**이라고 동일시하지 않는다.

### 무엇을 터널링하는가? — L2 VPN과 L3 VPN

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

L2 VPN은 Ethernet 등을 원격 링크처럼 연결할 수 있고, L3 VPN은 IP 네트워크 간 도달성을 제공한다. MPLS는 Label 기반 전달 기술로 L2 VPN(VPLS 등)과 L3 VPN을 모두 구현할 수 있다. MPLS VPN의 논리적 격리는 암호화와 별개다.

L2TP의 이름에 L2가 들어간다고 모든 L2TP 기반 원격 접속이 Ethernet LAN 확장을 제공하는 것은 아니다. L2TPv2는 주로 PPP 프레임을 운반하며, L2TPv3는 Ethernet 등 다양한 L2 연결을 운반할 수 있다.

## 3. 터널링만으로 안전한가? — 구현 기술과 IPsec

전달 대상이 L2 프레임인지 L3 패킷인지 정했다면, 다음으로 그 연결을 어떤 기술로 구현하고 보호할지 결정해야 한다.

VPN은 **논리적인 사설 연결이라는 목적/구조**이고, IPsec은 IP Packet을 보호하기 위한 Protocol Suite다.

```text
VPN
→ 공용망 위 논리적 사설 연결

IPsec
→ IP 계층에서 인증·무결성·기밀성 등을 제공하는
  대표적인 VPN 구현 기술
```

따라서 다음처럼 관계를 잡는다.

```text
VPN
├─ IPsec 기반 VPN
├─ TLS 기반 VPN
└─ 기타 Tunnel / Overlay 방식
```

### 대표 구현 기술과 관계

| 기술 | 역할 및 관계 |
|---|---|
| PPTP | PPP 터널링과 MPPE 등을 결합한 구형 VPN. 보안 취약으로 신규 사용 비권장 |
| L2F | 초기 PPP 터널링 기술. L2TP의 선행 기술 |
| L2TP | PPTP·L2F의 기술을 바탕으로 PPP 터널링 제공. 자체 암호화 없음 |
| L2TP/IPsec | L2TP의 터널링과 IPsec의 통신 보호를 결합 |
| IPsec | IP 패킷의 인증·무결성·기밀성을 제공하는 프로토콜군 |
| SSTP | TLS로 보호되는 HTTPS 연결을 통해 PPP 전달 |
| OpenVPN | TLS 기반 제어 채널과 암호화 데이터 채널. TUN(L3)·TAP(L2) 지원 |
| WireGuard | UDP 기반 암호화 IP 터널(L3) |
| MPLS VPN | 사업자 망의 논리적 격리. 암호화 자체는 보장하지 않음 |

```text
PPTP ─┐
      ├─ 선행 기술 → L2TP ── IPsec과 결합 → L2TP/IPsec
L2F ──┘

TLS 기반 보호 → SSTP / OpenVPN
독자 암호화 IP 터널 → WireGuard
Label 기반 전달·격리 → MPLS VPN
```

위 관계는 모든 기술이 순차적으로 대체된다는 뜻이 아니다. 구현 목적과 보호 방식에 따라 공존한다.

### IPsec의 핵심 구성

```text
IPsec
├─ 패킷 보호
│  ├─ AH  : 인증·무결성 (기밀성 없음)
│  └─ ESP : 기밀성 및 설정에 따른 무결성·인증
├─ 보호 범위
│  ├─ Transport Mode : 원래 IP 헤더 유지, 상위 데이터 보호
│  └─ Tunnel Mode    : 원래 IP 패킷을 새 IP 패킷에 캡슐화
└─ 보안 연결 협상 → IKE / IKEv2 (키·SA 협상)
```

SA(Security Association)는 보호에 사용할 알고리즘, 키 등 보안 매개변수를 정의한다. IKEv2는 이러한 보안 연결을 협상하는 프로토콜이지 별도의 패킷 암호화 방식이 아니다. AH·ESP 헤더 필드나 IKE 메시지 교환의 상세 암기는 현재 범위에서 제외한다.

### 적용과 한계

VPN은 전용망 구축 부담을 줄이고 접근 범위와 통신 보호를 관리할 수 있다. 반면 캡슐화·암호화 오버헤드, MTU 문제, 게이트웨이 병목, 키 관리 및 접근 정책 오류를 고려해야 한다. Full Tunnel은 중앙 통제에 유리하지만 게이트웨이 부하가 커질 수 있고, Split Tunnel은 부하를 줄이지만 단말의 외부 통신에 대한 통제 범위가 달라진다.

참조: [L2TP RFC 2661](https://www.rfc-editor.org/rfc/rfc2661), [L2TPv3 RFC 3931](https://www.rfc-editor.org/rfc/rfc3931), [IPsec RFC 4301](https://www.rfc-editor.org/rfc/rfc4301), [IKEv2 RFC 7296](https://www.rfc-editor.org/rfc/rfc7296), [VPLS RFC 4762](https://www.rfc-editor.org/rfc/rfc4762), [WireGuard](https://www.wireguard.com/).

## 4. 누구와 누구를 연결하는가?

터널과 보호 기술을 선택하는 문제와 실제 연결 대상을 정하는 문제는 별개다.

### Remote Access VPN

개별 사용자 Device가 조직 Network의 VPN Gateway에 접속한다.

```text
Laptop
  │
  │ VPN
  ▼
Internet
  │
  ▼
VPN Gateway
  │
  ▼
Company Network
```

대표적인 목적은 외부 사용자가 내부 시스템에 안전하게 접근하는 것이다.

### Site-to-Site VPN

두 Network의 Gateway가 서로 Tunnel을 구성한다.

```text
Office A
  │
VPN Gateway
  │
  │ ===== Public Network =====
  │
VPN Gateway
  │
Office B
```

개별 Host가 매번 VPN을 직접 구성하기보다 두 Site의 Network를 Gateway 단위로 연결한다.

따라서 먼저 다음 질문을 한다.

```text
User ↔ Network
→ Remote Access VPN

Network ↔ Network
→ Site-to-Site VPN
```

### 어떤 형태로 연결하는가? — Hub-and-Spoke와 Mesh

Remote Access와 Site-to-Site는 연결 대상의 분류이고, Hub-and-Spoke와 Mesh는 연결 형태의 분류다. Mesh VPN은 여러 피어 사이의 직접 연결을 지향하며 필요하면 중계 서버를 사용할 수 있다. Tailscale과 NetBird는 WireGuard 기반 터널에 피어 탐색, 키 관리, 접근 정책 등을 결합한 사례다.

## 5. 어떤 트래픽을 터널로 보낼까?

연결 대상과 형태를 정해도 모든 트래픽이 그 연결을 이용해야 하는 것은 아니다.

Remote Access VPN에서는 모든 Traffic을 VPN으로 보낼 수도 있고 특정 목적지 Traffic만 보낼 수도 있다.

### Full Tunnel

```text
Client Traffic
     ↓
모든 대상
     ↓
VPN Tunnel
     ↓
VPN Gateway
```

Internet Traffic까지 조직의 VPN Gateway를 경유하도록 구성할 수 있다.

### Split Tunnel

```text
Client
├─ Company Network 목적지 → VPN
└─ 일반 Internet 목적지  → 기존 Local 경로
```

즉 차이는 "VPN이 켜졌는가"가 아니라 **어떤 Route가 VPN Interface / Tunnel을 선택하도록 구성되는가**다.

```text
Full Tunnel
→ 기본 경로까지 VPN 쪽으로

Split Tunnel
→ 특정 Private Prefix만 VPN 쪽으로
```

실제 동작을 볼 때는 VPN Client 화면보다 Routing Table을 함께 보는 것이 이해하기 쉽다.

## 6. 운영체제는 VPN 경로를 어떻게 선택하는가?

앞서 본 Full/Split Tunnel 정책은 대표적인 L3 VPN에서 라우팅으로 구체화된다.

많은 Client VPN 구현은 OS에 가상 Network Interface를 만들고 Route를 추가한다.

```text
Application
   ↓
OS Routing Table
   ↓
목적지에 맞는 Route 선택
   ├─ Physical NIC
   └─ VPN Virtual Interface
          ↓
       VPN Tunnel
```

따라서 "VPN을 연결했다"는 것은 모든 Packet이 무조건 Tunnel을 탄다는 뜻이 아니다.

어떤 Traffic이 VPN을 사용하는지는 Route와 VPN 정책에 따라 달라진다.

이 관점은 Split Tunnel을 이해할 때 특히 중요하다.

## 7. SSH 터널링과 VPN은 무엇이 다른가?

둘 다 공용 Network를 통해 다른 곳의 Service에 접근할 수 있어 비슷해 보인다.

하지만 기본 범위를 비교하면 다음과 같다.

```text
SSH Tunneling
Application
   ↓
특정 Local Port / SOCKS
   ↓
SSH Channel
   ↓
Target TCP Connection

VPN
Application
   ↓
OS Routing
   ↓
VPN Virtual Interface / Tunnel
   ↓
대상 Network
```

| 구분 | SSH Tunneling | VPN |
|---|---|---|
| 기본 관점 | Connection Forwarding | Network 연결 |
| 대표 범위 | 특정 TCP Port / SOCKS | IP Traffic / Network Prefix |
| 경로 선택 | Application이 Local Port·Proxy 사용 | OS Routing이 VPN 경로 선택 |
| 대표 목적 | Bastion 뒤 특정 Service 접근 | 사용자·Site를 Private Network처럼 연결 |

따라서 SSH Tunnel을 단순히 "작은 VPN"이라고 외우지 않는다.

```text
SSH Tunnel
→ 특정 Connection을 SSH Channel로 전달

VPN
→ Network Traffic이 사용할 논리적 Network 경로 구성
```

## 8. VPN에 연결하면 서비스 접근도 허용되는가?

VPN에 접속했다고 내부의 모든 Service에 자동으로 접근할 권한이 생기는 것은 아니다.

```text
VPN 인증
→ VPN 연결을 만들 수 있는가?

Network 정책
→ 어떤 Network / Port까지 갈 수 있는가?

Service 인증·인가
→ 최종 Application / DB를 사용할 수 있는가?
```

즉 VPN은 Network 접근 경계를 제공하지만 Application의 인증·인가를 대체하지 않는다.

## 9. 연결됐는데 통신이 안 된다면 무엇을 확인할까?

```text
1. VPN 연결과 인증이 성공했는가?
2. VPN Virtual Interface가 생성됐는가?
3. 필요한 Route가 추가됐는가?
4. 목적지 Traffic이 실제 VPN Route를 선택하는가?
5. VPN Gateway 이후 Target Network까지 전달되는가?
6. Firewall / ACL이 허용하는가?
7. 최종 Service가 정상인가?
```

"VPN은 연결됨"이라는 상태만으로 End-to-End 통신 성공을 보장하지 않는다.

## 10. 핵심 관계 복원

```text
VPN
→ 공용망 위 논리적 사설 Network 연결

Tunnel
→ 원래 Traffic을 다른 전달 구조 안에 넣어 논리적 경로 구성

IPsec
→ IP Traffic을 보호하는 대표 Protocol Suite

Remote Access
→ User ↔ Network

Site-to-Site
→ Network ↔ Network

Full / Split
→ 어떤 Traffic을 VPN Route로 보낼 것인가
```

VPN을 제품이나 Client 프로그램 이름으로 기억하지 않고 **논리적 Network 연결 → Tunnel → Route → 보안 기술**의 순서로 복원한다.

## 기억·인출 장치

먼저 한 줄을 떠올린다.

> **VPN = 공용망 위에 만든 논리적 사설 Network 경로**

그 다음 세 질문으로 내려간다.

```text
무엇을 전달하지?
→ L2 프레임 / L3 IP 패킷

누구와 누구를 연결하지?
→ Remote Access / Site-to-Site

어떤 Traffic을 보낼까?
→ Full / Split Tunnel

어떻게 보호하지?
→ IPsec / TLS / WireGuard 등
```

마지막으로 SSH Tunnel과 헷갈리면:

```text
SSH Tunnel → Connection을 전달
VPN        → Network 경로를 만든다
```
