# IP 주소 설계·할당 — Subnet·CIDR·VLSM·DHCP

## 0. 주제 개념지도

```text
├─ ① 주소 경계 → Subnet / Prefix
├─ ② 주소 표현·집약 → CIDR
├─ ③ 가변 크기 분할 → VLSM
└─ ④ 자동 설정 → DHCP
```

주소 부족과 NAT·IPv6는 [주소 부족 대응·전환](IPv4-주소부족-NAT-IPv6-전환.md)에서 다룬다.

## 1. Subnet과 Subnetting

하나의 거대한 Network에 모든 단말을 넣으면 Broadcast 범위가 커지고 주소·보안·장애 관리가 어려워진다. 그래서 하나의 IP Network를 여러 작은 논리 Network로 나눈다.

Subnet Mask 또는 Prefix(`/24`)는 IP 주소에서 **Network 부분과 Host 부분의 경계**를 알려준다.

```text
목적지가 같은 Subnet
→ 같은 Network
→ 직접 전달

목적지가 다른 Subnet
→ 다른 Network
→ Default Gateway로 전달
```

즉 송신 단말은 목적지 IP와 자신의 Subnet Mask를 기준으로 같은 Network인지 판단하고, 다른 Network라면 Router 역할을 하는 Default Gateway에 Packet을 보낸다.

> **Subnet = 나누어진 Network 자체**  
> **Subnetting = Network를 여러 Subnet으로 나누는 행위**

## 2. CIDR과 Subnet

CIDR(Classless Inter-Domain Routing, Class 고정 경계 없이 Prefix로 주소 범위를 표현·할당·집약하는 방식)은 Class A·B·C의 고정 경계를 버리고 `/24`, `/26`처럼 Prefix 길이로 Network 범위를 표현한다.

`/24`는 앞 24bit가 Network 부분이라는 뜻이다. Prefix가 길수록 Network 범위는 작아지고 Host 주소 수는 줄어든다.

`/24`에서 `/26`으로 Prefix가 길어졌다는 것은 Host에 쓸 bit를 2개 더 Network 구분에 사용한다는 뜻이다. 따라서 하나의 `/24`를 네 개의 `/26`으로 나눌 수 있다.

Subnetting은 큰 주소 범위를 더 작은 범위로 나누는 작업이고, Route Aggregation은 여러 연속 경로를 짧은 Prefix 하나로 묶는 작업이다.

> **Prefix 숫자가 커질수록 Network 범위는 작아진다.**

## 3. VLSM

VLSM(Variable Length Subnet Mask, Subnet마다 서로 다른 Prefix 길이를 사용해 필요한 크기로 나누는 방식)은 모든 Subnet을 같은 크기로 자르지 않는다.

예를 들어:

```text
큰 주소 Block
├─ 사용자 100명 부서 → /25
├─ 사용자 50명 부서  → /26
└─ 장비 10대 구간    → /28
```

필요 Host 수에 따라 서로 다른 크기의 Subnet을 배정해 주소 낭비를 줄인다.

### 왜 VLSM을 1차·2차 Subnetting이라고 하나

VLSM은 이미 나눈 주소 범위를 다시 필요한 크기로 세분화할 수 있다.

```text
/24
 ↓ 1차 분할
/25 + /25
 ↓ 필요한 한쪽을 다시 분할
/26 + /26
```

그래서 교재에서 1차·2차 Subnetting이라고 표현할 수 있다. 핵심은 단계 수 자체가 아니라 **Subnet마다 서로 다른 Mask를 사용할 수 있다는 것**이다.

### Subnetting / CIDR / VLSM 관계

가장 먼저 다음 차이를 잡는다.

> **CIDR = 주소 체계를 Class 고정 경계에서 Prefix 기반으로 바꾼 것**  
> **VLSM = Prefix를 이용해 Subnet마다 필요한 크기를 다르게 설계하는 것**

조금 더 넓게 보면 다음과 같다.

> **Subnetting = Network를 나누는 행위**  
> **VLSM = 필요한 크기별로 서로 다르게 나누는 설계 방법**  
> **CIDR = Class 없이 Prefix로 주소 범위를 표현·할당·집약하는 체계**

CIDR과 VLSM 모두 `/24`, `/26` 같은 Prefix 표기를 사용하므로 비슷해 보이지만 같은 개념은 아니다. CIDR은 **주소 표현과 Classless Routing 체계**, VLSM은 **Subnet 크기를 가변적으로 설계하는 방법**에 초점이 있다.

## 4. DHCP

DHCP(Dynamic Host Configuration Protocol, 단말에 IP·Gateway·DNS 같은 Network 설정을 자동 제공하는 Protocol)는 단말이 접속할 때 Network 설정을 자동으로 제공한다.

대표 흐름은 Discover → Offer → Request → Acknowledge이며, 앞 글자를 따서 DORA(Discover → Offer → Request → Acknowledge)라고 부른다. 단말은 아직 자기 주소를 모르므로 초기 메시지에 Broadcast를 사용한다. 다른 Subnet의 DHCP Server를 사용하면 Router의 DHCP Relay가 요청을 전달할 수 있다.

```text
Client                         DHCP Server
  │                                 │
  │──── Discover ──────────────────→│
  │←──── Offer ─────────────────────│
  │──── Request ───────────────────→│
  │←── Acknowledge ─────────────────│
```

DHCP가 주는 것은 IP 하나만이 아니다.

- IP Address
- Subnet Mask
- Default Gateway
- DNS Server
- Lease Time

가정 공유기가 휴대폰에 `192.168.x.x` 같은 사설 IP를 주는 것도 DHCP다. DHCP는 사설 IP 전용 기술이 아니므로 ISP가 공인 WAN 주소를 동적으로 할당하는 데도 사용할 수 있다.

임대 갱신은 기존 주소를 계속 사용할 수 있는지 확인하는 절차다. 다른 Network로 이동했거나 잘못된 설정이 남았을 때 Renew DHCP Lease로 IP·Gateway·DNS 정보를 다시 받을 수 있다.

> **DHCP = 주소와 Network 설정을 할당한다.**
