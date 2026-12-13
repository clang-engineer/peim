# VPN — 공용망 위의 논리적 사설 연결

## 0. 전체 구조

```text
VPN
├─ ① 목적 — 왜 필요한가?
│  └─ 전용망 구축 부담 → 논리적 사설 연결
├─ ② 원리 — 어떻게 구현하는가?
│  ├─ 터널링 : 캡슐화 / 역캡슐화
│  └─ 보안 : 인증 / 무결성 / 기밀성
├─ ③ 구현 기술 — 어떤 기술을 사용하는가?
│  ├─ L2 터널링 : PPP → PPTP·L2F → L2TP
│  ├─ IPsec VPN : AH / ESP, 전송 / 터널, IKE
│  ├─ 기술 결합 : L2TP/IPsec
│  ├─ SSL/TLS VPN : TLS 보호 채널
│  └─ 현대 VPN : WireGuard
├─ ④ 연결 구성 — 누구를 연결하는가?
│  ├─ Remote Access : 단말 ↔ 조직망
│  └─ Site-to-Site : 망 ↔ 망
└─ ⑤ 전달 정책 — 무엇을 전달하는가?
   └─ Full Tunnel / Split Tunnel
```

## 1. 목적 — 왜 필요한가?

VPN(Virtual Private Network)은 공유망 위에 논리적 사설 연결을 구성하는 기술이다. 전용망 구축 비용을 줄이고 원격 사용자나 조직망을 연결한다. 공용망을 이용할 때는 통신 보호와 접근 통제도 필요하다.

## 2. 원리 — 어떻게 구현하는가?

```text
원본 패킷 → 캡슐화·필요시 암호화 → 공유망
          → 검증·복호화·역캡슐화 → 원본 복원
```

터널링은 원본 프레임이나 패킷을 다른 전달 형식으로 감싸 운반하는 방식이다. L2 VPN은 프레임, L3 VPN은 IP 패킷 전달을 제공한다. 터널링 자체는 암호화를 보장하지 않는다.

- 인증: 통신 상대 또는 데이터 출처 확인
- 무결성: 데이터 변조 탐지
- 기밀성: 암호화를 통한 내용 보호

## 3. 구현 기술 — 어떤 기술을 사용하는가?

### L2 터널링 — PPP에서 L2TP로

PPP(Point-to-Point Protocol)는 두 지점 사이의 데이터 링크 계층 통신 규칙이다. 과거에는 전화 회선으로 ISP에 연결하고 PPP로 링크 설정, 인증, IP 설정을 협상한 뒤 IP 패킷을 전달했다.

```text
PC ─ 모뎀 ═ 전화망 ═ 모뎀 ─ ISP ─ 인터넷
 └──────── PPP 링크 ─────────┘
```

인터넷이 보급되면서 회사에 직접 전화를 걸지 않고 기존 IP망을 통해 PPP 연결을 확장할 필요가 생겼다. PPTP와 L2F는 PPP 프레임을 터널 종단까지 대신 전달하는 기술이다.

```text
PPTP : PC ─ ISP ─ 인터넷 ─ 회사 VPN 서버
       └──────── 터널 ─────────┘
L2F  : PC ─ 전화망 ─ ISP ─ 인터넷 ─ 회사 VPN 서버
                      └──────── 터널 ─────────┘

PPTP ─┐
      ├─ L2TP
L2F ──┘
```

PPTP(Point-to-Point Tunneling Protocol)는 단말 시작형, L2F(Layer 2 Forwarding)는 ISP 시작형이 대표적이다. PPTP도 ISP에서 시작할 수 있다. L2TP(Layer 2 Tunneling Protocol)는 두 기술을 바탕으로 개발되었으며 자체 암호화는 제공하지 않는다.

```text
PPP  : [ PPP | 내부 IP | 데이터 ]
L2TP : [ 외부 IP | UDP | L2TP | PPP | 내부 IP | 데이터 ]
```

PPTP는 보안 취약으로 신규 사용에 적합하지 않다. IPsec은 이 계보의 후속 기술이 아니라 독립적인 IP 계층 보안 기술이다.

### IPsec VPN

IPsec(Internet Protocol Security)은 IP 계층에서 패킷을 보호하는 프로토콜군이다.

| 보호 기능 | 역할 |
|---|---|
| AH(Authentication Header) | 인증·무결성, 암호화 없음 |
| ESP(Encapsulating Security Payload) | 설정에 따라 기밀성·인증·무결성 |

보호 기능(AH/ESP)과 캡슐화 방식(전송/터널)은 별개의 분류축이다.

```text
원본      [ IP | 데이터 ]
ESP 전송  [ IP | ESP | 암호화(데이터) ]
ESP 터널  [ 외부 IP | ESP | 암호화(내부 IP | 데이터) ]
```

전송 모드는 기존 IP 헤더를 유지하고, 터널 모드는 원본 IP 패킷 전체를 새 IP 패킷에 캡슐화한다. AH는 변경되지 않는 IP 헤더 필드도 인증하지만 ESP는 외부 IP 헤더를 인증하지 않는다. 터널 모드의 외부 IP 주소는 터널 종단의 주소이며 내부 목적지 주소를 대체하지 않는다. 그림은 인증값 등 세부 필드를 생략했다.

IKE(Internet Key Exchange)는 상대 인증, 알고리즘 및 SA(Security Association, 보안 매개변수) 협상, 키 도출을 담당한다. 실제 패킷 보호는 AH 또는 ESP가 수행한다. 공유 비밀키를 이용한 HMAC은 수신 측이 검증값을 다시 계산하여 변조와 데이터 출처를 확인하는 방식이다. 복호화 성공 자체가 인증을 의미하지는 않는다.

### L2TP/IPsec — 왜 전송 모드를 사용하는가?

```text
L2TP     [ 외부 IP | UDP | L2TP | PPP | 내부 IP | 데이터 ]
ESP 전송 [ 외부 IP | ESP | 암호화(UDP | L2TP | PPP | 내부 IP | 데이터) ]
ESP 터널 [ 외부 IP | ESP | 암호화(내부 IP | 데이터) ]
```

L2TP가 이미 외부 IP 헤더를 갖추고 있으므로 ESP 전송 모드로 내부 내용을 보호할 수 있다. 반대로 IPsec 단독 터널 모드는 외부 IP 헤더를 직접 추가한다. 위 그림은 데이터 캡슐화의 비교이며 실제 연결 수립에서는 IPsec 보호를 먼저 준비한다.

### SSL/TLS VPN

TLS(Transport Layer Security) 보호 채널을 이용하는 VPN이다. SSL VPN은 관용적 명칭이며 현대 구현은 TLS를 사용한다. 웹 포털로 특정 서비스에 접근하거나 클라이언트로 네트워크 트래픽을 전달할 수 있다.

| 비교 | IPsec VPN | SSL/TLS VPN |
|---|---|---|
| 보호 위치 | IP 계층 | 전송 연결 위 TLS 보호 채널 |
| 대표 적용 | 망 간 연결, 원격 접속 | 원격 사용자·서비스 접근 |
| 고려사항 | 보안 정책·키 협상·망 구성 | 접속 방식·클라이언트·인증 정책 |

대표 적용은 경향이며 두 기술의 용도가 배타적인 것은 아니다.

### 현대 VPN과 기타 터널링

WireGuard는 공개키 기반 인증과 암호화된 IP 터널을 제공한다. GRE(Generic Routing Encapsulation)는 다양한 프로토콜을 IP로 감싸 전달하지만 자체 암호화는 제공하지 않는다.

PPP 협상 절차, 상세 패킷 구조, MPLS·VPLS 및 운영 세부 사항은 [VPN 터널링 프로토콜과 패킷 구조](_보충학습/VPN-터널링-프로토콜과-패킷-구조.md)에서 필요한 경우 확인한다.

## 4. 연결 구성 — 누구를 연결하는가?

```text
Remote Access : 사용자 PC ═ VPN ═ 게이트웨이 ─ 조직망
Site-to-Site  : 사설망 A ─ GW ═ VPN ═ GW ─ 사설망 B
```

연결 대상은 아키텍처의 선택이며 프로토콜과 일대일로 대응하지 않는다. 여러 지점을 중앙 허브로 연결하는 Hub-and-Spoke 또는 피어 간 직접 연결을 지향하는 Mesh로 구성할 수도 있다.

## 5. 전달 정책 — 무엇을 전달하는가?

| 정책 | 전달 범위 | 고려사항 |
|---|---|---|
| Full Tunnel | 일반 인터넷 트래픽까지 VPN 경유 | 중앙 통제, 게이트웨이 부하 |
| Split Tunnel | 지정된 트래픽만 VPN 경유 | 부하 감소, 통제 범위 제한 |

VPN 연결이 서비스 접근 권한을 보장하지는 않는다. 사용자 인증, 라우팅·방화벽 정책, 서비스 인가를 함께 적용해야 한다. 암호화 처리와 캡슐화 오버헤드, 키 관리도 운영 시 고려한다.

참조: [IPsec RFC 4301](https://www.rfc-editor.org/rfc/rfc4301), [IKEv2 RFC 7296](https://www.rfc-editor.org/rfc/rfc7296), [TLS 1.3 RFC 8446](https://www.rfc-editor.org/rfc/rfc8446), [L2TP/IPsec RFC 3193](https://www.rfc-editor.org/rfc/rfc3193).
