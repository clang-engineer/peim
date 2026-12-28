# Sniffing · Snooping · Spoofing · Scanning

## 1. 왜 구분하는가?

모두 네트워크 보안에서 접하는 용어지만, 관찰·위조·탐색이라는 행위의 차이와 정상적인 관리 기능인지 비인가 행위인지를 구분해야 한다. 특히 Sniffing과 Snooping은 의미가 겹치며 엄밀하게 분리된 기술 분류가 아니다.

## 2. 핵심 비교

| 개념 | 기억 단서 | 대상과 행위 | 대표 사례 |
|---|---|---|---|
| Sniffing(스니핑) | 도청 | 네트워크 패킷을 포착·분석 | Wireshark 패킷 캡처, 평문 정보 도청 |
| Snooping(스누핑) | 엿보기·관찰 | 통신 메시지나 정보를 관찰 | IGMP Snooping, DHCP Snooping, 비인가 정보 열람 |
| Spoofing(스푸핑) | 위조·가장 | 주소·신원·출처 등을 거짓으로 표현 | IP·ARP·DNS Spoofing |
| Scanning(스캐닝) | 탐색 | 대상 호스트·서비스·취약점 등의 상태 조사 | 포트 스캔, 취약점 점검 |

**Sniffing과 Snooping:** 전자는 주로 네트워크 패킷 캡처에 초점을 두고, 후자는 더 포괄적인 정보 관찰을 뜻한다. 같은 패킷 관찰 행위가 두 용어로 설명될 수 있다. Snooping이 반드시 정보를 활용하거나 제어까지 한다는 뜻은 아니다.

Sniffing·Snooping·Scanning 자체가 항상 공격인 것은 아니다. 정상적인 분석·운영·보안 점검에도 쓰이며, 권한과 목적에 따라 보안 위협이 될 수 있다. Spoofing은 위조·가장 행위를 뜻한다.

## 3. 정상적인 Snooping의 활용

스위치가 자신을 최종 목적지로 하지 않는 프로토콜 메시지를 관찰하고, 얻은 정보를 전달 또는 보안 정책에 활용하는 경우다.

```text
스위치를 통과하는 프로토콜 메시지
├─ IGMP 그룹 가입 정보 관찰
│  └─ 그룹별 수신 포트 학습 → 멀티캐스트 전달 최적화
└─ DHCP 주소 할당 메시지 관찰·검증
   ├─ 비신뢰 포트의 비인가 서버 응답 차단
   └─ IP·MAC·VLAN·포트·임대 정보 기록
```

| 기술 | 관찰 대상 | 활용 목적 |
|---|---|---|
| IGMP Snooping | IGMP(Internet Group Management Protocol, IPv4 멀티캐스트 그룹 관리) 메시지 | 그룹 가입자가 있는 포트 등 필요한 포트로 전달 |
| DHCP Snooping | DHCP(Dynamic Host Configuration Protocol, IP 주소 자동 설정) 메시지 | 비인가 DHCP 서버 응답 차단 및 Binding Table 관리 |

IGMP는 호스트와 인접 라우터 간 그룹 멤버십을 관리하는 프로토콜이다. IGMP Snooping은 L2 스위치가 이러한 L3 제어 메시지를 관찰해 전달을 최적화하는 기능이다.

LocalSend의 기본 기기 발견 주소(224.0.0.167)는 링크 로컬 멀티캐스트 범위(224.0.0.0/24)에 속한다. RFC 4541 §2.1.2는 이 범위의 비-IGMP 패킷을 모든 전달 가능 포트로 전달하도록 권고한다. 따라서 이 사례는 응용의 그룹 수신을 이해하는 데 적합하지만, 스위치의 포트별 전달 제한까지 항상 적용된다고 보면 안 된다.

## 4. 백지복습

- Sniffing과 Snooping은 어떻게 다르며, 왜 의미가 겹치는가?
- Spoofing과 Scanning은 각각 무엇을 하는 행위인가?
- IGMP Snooping과 DHCP Snooping은 각각 무엇을 관찰하고 어떤 목적으로 활용하는가?
- IGMP와 IGMP Snooping은 무엇이 다른가?

## 5. 핵심 기억 공식

**도청(Sniffing) · 관찰(Snooping) · 위조(Spoofing) · 탐색(Scanning)**

참고: [RFC 4541 — IGMP/MLD Snooping](https://datatracker.ietf.org/doc/html/rfc4541) · [LocalSend Protocol](https://github.com/localsend/protocol) · [Cisco DHCP Snooping](https://www.cisco.com/c/en/us/td/docs/switches/datacenter/sw/4_0/dcnm/security/configuration/guide/sec_dcnm_config/sec_dhcpsnoop.pdf).
