# ARP Cache와 MAC Address Table

## 1. 왜 두 종류의 테이블이 필요한가?

- PC·라우터는 어떤 MAC 주소로 프레임을 보내야 하는가? → ARP Cache
- 스위치는 어느 포트로 프레임을 내보내야 하는가? → MAC Address Table

## 2. 전체 구조

```text
다음 홉 IPv4
   │ ARP Cache (PC·라우터)
   ▼
MAC 주소
   │ MAC Address Table (스위치)
   ▼
스위치 출력 포트
```

```text
 PC A          스위치          PC B
   │        ┌─────────┐         │
   └────────┤ P1   P2 ├─────────┘
            └─────────┘

 PC A의 ARP Cache (동일 서브넷)
 └─ PC B의 IP → MAC B

 스위치의 MAC Address Table
 ├─ MAC A → P1
 └─ MAC B → P2
```

다른 네트워크로 전달할 때는 목적지 IP가 아니라 다음 홉 라우터의 IP에 대응하는 MAC을 조회한다.

## 3. 비교

| 구분 | ARP Cache | MAC Address Table |
|---|---|---|
| 관리 주체 | PC, 라우터 등 | 스위치 |
| 매핑 관계 | IPv4 → MAC | MAC·VLAN → Port |
| 목적 | 다음 전달 대상 식별 | 출력 포트 식별 |
| 학습 방식 | ARP 통신 | 수신 프레임의 출발지 MAC 학습 |
| 정보가 없으면 | ARP Request | Unknown Unicast Flooding |

## 4. 정보가 없으면 어떻게 하는가?

**ARP Cache**

- ARP Request를 브로드캐스트한다.
- 해당 IP를 가진 장비가 일반적으로 유니캐스트로 응답한다.
- IP와 MAC의 매핑 정보를 저장한다.

**MAC Address Table**

- 수신 프레임의 출발지 MAC과 수신 포트를 학습한다.
- 목적지 MAC에 해당하는 포트를 모르면 수신 포트를 제외한 동일 VLAN의 전달 가능한 포트로 프레임을 내보낸다.
- 이를 Unknown Unicast Flooding이라고 한다.

## 5. 백지복습

- PC는 왜 ARP Cache가 필요한가?
- 스위치는 왜 MAC Address Table이 필요한가?
- 각각 무엇을 매핑하는가?
- 각각 어떻게 학습하는가?
- 테이블에 정보가 없으면 어떻게 처리하는가?

## 6. 핵심 기억 공식

- ARP Cache: 누구에게 보낼까?
- MAC Address Table: 어느 포트로 보낼까?

**IP → MAC → Port**

관련 학습: [네트워크 전달 구조](../03-네트워크/01-네트워크-전달-구조.md) · [물리적 연결과 스위칭](../03-네트워크/02-물리적-연결과-스위칭.md)
