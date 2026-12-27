# VPC 네트워크 구성과 통신 경로

[클라우드 전체지도](../00-전체.md#2-서비스-제공)의 Network 구성 보충학습. AWS형 웹 서비스 예시로 논리망·경로·접근 정책을 구분한다.

## 1. 전체 구조

```text
Internet
   │
Internet Gateway
   │
VPC
├─ Public Subnet
│  ├─ 외부용 Load Balancer
│  └─ NAT Gateway
└─ Private Subnet
   ├─ Application
   └─ Database
```

VPC 내부의 Subnet은 주소 범위를 나누고, Route Table은 목적지별 전달 경로를 정한다. Internet Gateway나 NAT Gateway는 망의 연결 지점이다. Security Group·Network ACL은 통신 허용 정책이다. 위 그림은 대표 구성일 뿐 필수 구성은 아니다.

## 2. 외부 요청과 내부의 외부 접속

```text
외부 요청
Client → Internet Gateway → Load Balancer → Application → Database

내부에서 외부로 접속
Application → NAT Gateway → Internet Gateway → Internet
```

- **Public Subnet:** Internet Gateway로 향하는 라우팅 경로가 있는 Subnet. 인터넷 접근에는 공인 주소·접근 정책 등 추가 조건이 필요하다.
- **Private Subnet:** Internet Gateway로 직접 나가는 경로가 없는 Subnet. NAT Gateway를 통해 외부 방향 연결을 구성할 수 있다.
- **NAT Gateway:** 내부 자원의 아웃바운드 연결을 지원한다. 외부에서 임의의 새 연결을 생성하는 수단은 아니다.
- **Load Balancer:** 요청을 여러 대상에 분산한다. NAT Gateway와 역할이 다르다.

경로가 있어도 보안 정책에서 차단하면 통신할 수 없다. DNS는 이름 해석이며 경로 선택·접근 통제와 다르다.

## 3. 구분할 관점

| 관점 | 확인 대상 |
|---|---|
| 주소·망 경계 | VPC / CIDR / Subnet |
| 전달 경로 | Route Table / Gateway |
| 허용 정책 | Security Group / Network ACL |
| 망 연결 | Peering / VPN / 전용 연결 |
| 서비스 연결 | DNS / Load Balancer |

사용자의 논리망 구성과 사업자의 SDN·NFV 구현은 다른 관점이다. AWS 사례를 다른 클라우드의 서비스명·세부 동작과 동일하게 일반화하지 않는다.

→ [네트워크 전달 구조](../../03-네트워크/02-네트워크-전달-구조.md) · [네트워크 전체지도](../../03-네트워크/00-전체.md)
