# VPN — 공용망 위의 논리적 사설 연결

## 0. 전체 구조

```text
VPN — 공용망 위의 논리적 사설 연결
├─ ① 필요성 — 왜 필요한가?
│  └─ 전용망 구축·운영 부담 → 공유망 활용
├─ ② 터널링 원리 — 어떻게 사설 연결을 만드는가?
│  ├─ 캡슐화·역캡슐화 → 원본을 다른 전달망으로 운반
│  └─ 전달 대상 : L2 프레임 / L3 IP 패킷
├─ ③ L2 터널링 — PPP 링크를 어떻게 원격으로 확장하는가?
│  ├─ PPP : 링크 협상 / 인증 / 네트워크 설정
│  └─ PPTP·L2F → L2TPv2 : PPP 프레임 대리 전달
├─ ④ IP 계층 보안(IPsec) — IP 패킷을 어떻게 보호하는가?
│  ├─ 보호 기능 : AH(인증·무결성) / ESP(기밀성 등)
│  ├─ 캡슐화 : 전송(기존 IP 헤더 유지) / 터널(외부 IP 헤더 추가)
│  └─ 사전 협상 : IKE → 키·SA
├─ ⑤ 구현 기술과 조합 — 터널링과 보호를 어떻게 실현하는가?
│  ├─ 터널링 자체 : GRE / IP-in-IP
│  ├─ 결합 : L2TP + ESP 전송 모드
│  └─ 보호 터널 : IPsec 터널 모드 / TLS VPN / WireGuard
├─ ⑥ 연결 구성 — 누구를 어떤 형태로 연결하는가?
│  ├─ 대상 : Remote Access(단말↔망) / Site-to-Site(망↔망)
│  └─ 형태 : Hub-and-Spoke(중앙 경유) / Mesh(직접 연결 지향)
└─ ⑦ 전달 정책과 운영 — 무엇을 전달하고 어떻게 통제하는가?
   ├─ 경로 : Full Tunnel / Split Tunnel
   ├─ 접근 : VPN 인증 / 망 정책 / 서비스 인증·인가
   └─ 운영 : 캡슐화 오버헤드 / NAT 통과 / 키 관리
```

전달 대상, 보호 방식, 연결 구성, 전달 정책은 서로 다른 분류축이다. 구현 기술에 따라 지원 가능한 조합은 달라진다. 번호는 설명 순서이며 역사적 발전 순서를 뜻하지 않는다.

## 1. 필요성 — 왜 필요한가?

떨어진 사용자나 네트워크를 전용선으로 연결하려면 구축·운영 비용이 든다.

VPN(Virtual Private Network)은 **공유망 위에 논리적 사설 연결을 구성하는 기술**이다. 전용망을 직접 구축하지 않고도 사설망처럼 통신할 수 있다.

```text
사설망 A ─ VPN 종단 ═ 공유망 위 논리적 연결 ═ VPN 종단 ─ 사설망 B
```

## 2. 터널링 원리 — 어떻게 사설 연결을 만드는가?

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

### 전달 대상 — L2 VPN과 L3 VPN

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

## 3. L2 터널링 — PPP 링크를 어떻게 원격으로 확장하는가?

회선 교환은 통화 동안 회선 자원을 확보하고, 패킷 교환은 전달 자원을 공유한다. 패킷 교환은 가상 회선과 데이터그램으로 구분된다. PPP는 교환 방식이 아니라 두 지점 사이의 L2 통신 규칙이다.

```text
PC ─ 모뎀 ═ 전화망(회선 교환) ═ 모뎀 ─ ISP ─ 인터넷
 └──────────── PPP 링크 ──────────────┘
```

PPP(Point-to-Point Protocol)는 LCP(Link Control Protocol)로 링크를 협상하고, 필요시 PAP(Password Authentication Protocol) 또는 CHAP(Challenge Handshake Authentication Protocol)으로 인증한다. 이후 NCP(Network Control Protocol)로 네트워크 계층 설정을 협상한다. IP 주소 설정에는 IPCP(IP Control Protocol)를 사용한다. 이후 IP 패킷을 PPP 프레임으로 전달한다. 전용선이나 전화 회선뿐 아니라 다른 전달망에서도 사용할 수 있다.

인터넷이 보급되면서 회사에 직접 전화를 걸지 않고 기존 IP망 위에서 PPP 링크를 재현하려는 요구가 생겼다. 터널 종단이 PPP 프레임을 포장하고 상대 종단이 복원한다.

```text
PPTP (대표적인 단말 시작형)
PC ─── ISP ─── 인터넷 ─── 회사 VPN 서버
 └──────── PPTP 터널 ─────────┘
 └──────── PPP 링크 ──────────┘

L2F (대표적인 ISP 시작형)
PC ─ 전화망 ─ ISP ─ 인터넷 ─ 회사 VPN 서버
               └──── L2F 터널 ────┘
 └──────────── PPP 링크 ──────────┘

PPTP ─┐
      ├─ L2TPv2 (두 구성 지원)
L2F ──┘
```

PPTP도 ISP 측에서 시작할 수 있으므로 위 구분은 대표 구성이다. PPP 링크와 터널의 종단은 반드시 일치하지 않는다.

```text
PPP  : [ PPP | 내부 IP | 데이터 ]
PPTP : [ 외부 IP | GRE | PPP | 내부 IP | 데이터 ]
L2TP : [ 외부 IP | UDP | L2TP | PPP | 내부 IP | 데이터 ]
```

PPTP는 별도 TCP 제어 연결과 확장 GRE를 사용한다. L2TPv2는 UDP 기반 제어·데이터 전달을 사용한다. 세 기술의 핵심은 PPP 프레임의 대리 전달이며, L2TP 자체는 암호화하지 않는다. PPTP의 MPPE는 취약하여 신규 사용에 적합하지 않다.

## 4. IP 계층 보안(IPsec) — IP 패킷을 어떻게 보호하는가?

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

### 보안 기능과 전달 방식

IPsec은 PPP 링크를 재현하는 기술이 아니라 IP 계층 통신을 보호하는 독립적인 기술이다. 터널 모드에서는 PPP 없이 원본 IP 패킷을 직접 운반할 수 있다.

| 조합 | 인증·무결성 | 암호화 | 터널링 |
|---|---|---|---|
| AH 전송 | O | X | X |
| AH 터널 | O | X | O |
| ESP 전송 | O | O | X |
| ESP 터널 | O | O | O |

ESP는 암호화와 무결성 보호를 모두 적용한 일반적 구성 기준이다. 모드는 캡슐화 방식, AH/ESP는 보안 방식이다. 기능상 터널 모드는 보안 + 터널링으로 기억하되 전송 모드를 먼저 적용하는 것은 아니다.

```text
원본      [ IP | TCP | 데이터 ]
AH 전송   [ IP | AH | TCP | 데이터 ]
AH 터널   [ 외부 IP | AH | 내부 IP | TCP | 데이터 ]
ESP 전송  [ IP | ESP | 암호화(TCP | 데이터) | 인증값 ]
ESP 터널  [ 외부 IP | ESP | 암호화(내부 IP | TCP | 데이터) | 인증값 ]
```

AH는 암호화하지 않으며 외부 IP 헤더의 변경되지 않는 필드 등도 인증한다. ESP는 외부 IP 헤더를 인증하지 않는다. 위 그림은 세부 트레일러 등을 생략했다. AH는 NAT와 호환되기 어려워 현대 VPN에서는 ESP가 일반적이다.

### 터널 모드의 실제 전달 경로

```text
PC A ─ 게이트웨이 A ═ 인터넷 ═ 게이트웨이 B ─ PC B
          └──────── IPsec 터널 ────────┘

내부 IP : 10.0.1.10 → 10.0.2.20
외부 IP : 203.0.113.1 → 198.51.100.1
```

게이트웨이 A는 원본 패킷을 외부 IP 헤더로 감싸고, B는 검증·복원 후 내부 목적지로 라우팅한다. 외부 주소는 터널 종단 주소이지 PC에 새로 할당하는 주소가 아니다. 실제 라우팅 및 접근 정책도 필요하다. 전송 모드는 기존 IP 경로를 보호할 뿐 새 터널을 만들지 않는다.

### 인증·무결성·키 협상

- 기밀성: 내용을 읽지 못하게 한다.
- 무결성: 변조된 패킷을 탐지하고 폐기한다.
- 인증: 통신 상대 또는 데이터 출처를 검증한다.

HMAC(Hash-based Message Authentication Code)은 공유 비밀키와 해시를 이용해 검증값을 만드는 방식이다.

```text
송신: HMAC(비밀키, 보호 대상 데이터) → 검증값
수신: HMAC(비밀키, 수신 데이터)     → 재계산
      두 검증값 비교 → 일치하면 수용, 불일치하면 폐기
```

단순 해시와 달리 공격자가 비밀키 없이 올바른 검증값을 생성하기 어렵다. 무결성과 데이터 출처 인증을 함께 제공할 수 있다. 복호화 성공 자체가 인증을 뜻하지는 않는다. AES-GCM 같은 AEAD(Authenticated Encryption with Associated Data, 인증된 암호화)는 암호화와 무결성·출처 인증을 함께 제공한다.

IKE는 PSK(Pre-Shared Key, 사전 공유 키) 또는 인증서 등을 이용해 상대를 인증하고, 알고리즘과 SA를 협상하며 Diffie-Hellman 등을 통해 공유 비밀 및 키를 도출한다. 비밀키 자체를 평문으로 보내는 것이 아니다. SA(Security Association)는 방향별 보안 매개변수이며 AH/ESP가 실제 패킷을 보호한다.

## 5. 구현 기술과 조합 — 터널링과 보호를 어떻게 실현하는가?

### 왜 전송 모드인가? — 외부 IP 헤더의 관점

핵심은 **L2TP가 이미 인터넷 전달에 필요한 외부 IP 헤더를 갖추고 있다는 것**이다.

```text
① 원본       [ 내부 IP | 데이터 ]
② PPP        [ PPP | 내부 IP | 데이터 ]
③ L2TP       [ 외부 IP | UDP | L2TP | PPP | 내부 IP | 데이터 ]
④ ESP 전송   [ 외부 IP | ESP | UDP | L2TP | PPP | 내부 IP | 데이터 ]
                              └──────── 암호화 범위 ────────────┘
```

④에서는 ③의 외부 IP 주소를 유지한다. 이 순서는 데이터 캡슐화 과정이며, 실제 연결 수립에서는 IKE로 IPsec 보호를 먼저 준비한 뒤 L2TP 제어 메시지를 보호한다. 수신 측은 ESP 검증·복호화 후 UDP/L2TP를 처리하고 PPP 프레임을 복원한다. 반대로 IPsec 단독 터널 모드는 외부 IP 헤더를 직접 추가한다.

```text
ESP 터널 단독
[ 외부 IP | ESP | 암호화(내부 IP | 데이터) ]
```

RFC 3193은 ESP 전송 모드 지원을 필수로, 터널 모드 지원을 선택 사항으로 규정한다.

```text
L2TP/IPsec : L2TP/UDP/IP가 외부 헤더 구성 → ESP 전송으로 보호
IPsec 단독 : ESP 터널 모드가 외부 헤더 구성 및 보호
```

두 방식 모두 외부 IP 헤더로 터널 종단까지 전달한다. 차이는 누가 터널링을 담당하는가이다. 그림은 NAT-T, ESP 트레일러 및 인증값을 생략한 개념도이며, ESP 암호화·무결성 적용을 전제로 한다.

### 대표 구현 기술과 관계

터널링만 제공하는 기술과 통신 보호까지 제공하는 기술을 구분한다. GRE는 다양한 프로토콜을 IP로 감싸고, IP-in-IP는 IP 패킷을 다른 IP 패킷으로 감싼다. 둘 다 자체 암호화가 없어 보호가 필요하면 IPsec 등을 결합한다.

TLS VPN은 TLS로 통신 상대를 인증하고 보호 채널을 구성하는 방식이다. OpenVPN은 가상 인터페이스(TUN은 IP 패킷, TAP은 이더넷 프레임)를 이용해 네트워크 트래픽을 전달한다. WireGuard는 공개키 기반 피어 인증과 암호화된 IP 패킷 전달을 UDP 위에서 제공한다. 아래 표는 구현 기술의 위치를 비교하기 위한 것이며 모든 기술의 상세 동작을 학습했다는 뜻은 아니다.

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

## 6. 연결 구성 — 누구를 어떤 형태로 연결하는가?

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

### 연결 형태 — Hub-and-Spoke와 Mesh

Hub-and-Spoke는 중앙 허브를 경유하고, Mesh는 피어 간 직접 연결을 지향한다. 직접 연결이 어려우면 중계 서버를 사용할 수 있다. 제어 경로(Control Plane)는 피어의 주소·공개키와 접근 정책을 관리하고, 데이터 경로(Data Plane)는 실제 패킷을 전달한다. 중앙 제어 서버가 있어도 데이터는 피어 간 직접 전달할 수 있다.

```text
기기 A ── 제어 정보 교환 ── 제어 서버 ── 제어 정보 교환 ── 기기 B
기기 A ═══════════════ 암호화 데이터 직접 전달 ═══════════════ 기기 B
```

WireGuard는 암호화 터널 프로토콜이며, Tailscale과 NetBird는 여기에 피어 탐색, 키 관리, 접근 정책 등을 결합한 솔루션이다.

연결 대상과 형태는 아키텍처의 선택이며 프로토콜과 일대일로 대응하지 않는다. 같은 IPsec 터널 모드로도 다음 두 구성을 구현할 수 있다.

```text
Remote Access : 사용자 PC ═ IPsec ═ 게이트웨이 ─ 조직망
Site-to-Site  : 사설망 A ─ 게이트웨이 ═ IPsec ═ 게이트웨이 ─ 사설망 B
```

여러 지점의 게이트웨이를 중앙 허브에 연결하거나 피어 간 연결로 구성할 수도 있다. 프로토콜별 지원 범위와 적합한 용도는 별도로 고려한다.

## 7. 전달 정책과 운영 — 무엇을 전달하고 어떻게 통제하는가?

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

### Mesh VPN의 라우팅 활용 사례

```text
기본 피어 연결 : 단말 ═ VPN ═ 등록 기기
Subnet Router  : 단말 ═ VPN ═ 게이트웨이 ─ 사설망
Exit Node      : 단말 ═ VPN ═ 게이트웨이 ─ 인터넷
```

Tailscale의 Subnet Router는 지정된 서브넷으로의 경로를 제공하고, Exit Node는 일반 인터넷 트래픽의 기본 경로를 제공한다. 각각 Split Tunnel과 Full Tunnel의 대표적인 활용 사례다. 기존 Tailnet 경로와 로컬 접근 예외는 별도로 적용될 수 있다.

Exit Node를 경유하면 외부 서비스에는 일반적으로 출구 네트워크의 공인 IP가 보인다. 이는 IP 위조가 아니라 라우팅과 NAT(Network Address Translation, 네트워크 주소 변환)의 결과다. 경로 광고·승인과 접근 정책은 별개의 제어 절차이며, 터널 연결만으로 모든 목적지에 접근할 수 있는 것은 아니다.

참조: [Subnet Router](https://tailscale.com/kb/1019/subnets), [Exit Node](https://tailscale.com/kb/1103/exit-nodes).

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

### 적용과 한계

캡슐화는 외부 헤더 등을 추가하므로 패킷 크기를 늘린다. MTU(Maximum Transmission Unit, 최대 전송 단위)를 초과하면 단편화 또는 폐기가 발생할 수 있어 터널 MTU를 조정해야 할 수 있다. TCP에서는 MSS(Maximum Segment Size, 최대 세그먼트 데이터 크기) 조정도 대응 방법이다.

NAT는 IP 주소나 포트를 변경한다. AH는 IP 헤더의 일부까지 인증하므로 NAT와 충돌하며, ESP는 TCP/UDP 포트가 없는 IP 프로토콜이라 주소·포트 변환 환경에서 전달 문제가 생길 수 있다. NAT-T(NAT Traversal)는 ESP를 UDP로 감싸 NAT 통과를 돕는다. 암호화 처리와 중앙 게이트웨이는 병목이 될 수 있으며, 키와 접근 정책 관리도 필요하다.

참조: [GRE RFC 2784](https://www.rfc-editor.org/rfc/rfc2784), [IP-in-IP RFC 2003](https://www.rfc-editor.org/rfc/rfc2003), [L2TP RFC 2661](https://www.rfc-editor.org/rfc/rfc2661), [L2TPv3 RFC 3931](https://www.rfc-editor.org/rfc/rfc3931), [IPsec RFC 4301](https://www.rfc-editor.org/rfc/rfc4301), [IKEv2 RFC 7296](https://www.rfc-editor.org/rfc/rfc7296), [VPLS RFC 4762](https://www.rfc-editor.org/rfc/rfc4762), [WireGuard](https://www.wireguard.com/).

참조: [PPP RFC 1661](https://www.rfc-editor.org/rfc/rfc1661), [PPTP RFC 2637](https://www.rfc-editor.org/rfc/rfc2637), [L2F RFC 2341](https://www.rfc-editor.org/rfc/rfc2341), [AH RFC 4302](https://www.rfc-editor.org/rfc/rfc4302), [ESP RFC 4303](https://www.rfc-editor.org/rfc/rfc4303), [L2TP/IPsec RFC 3193](https://www.rfc-editor.org/rfc/rfc3193).
