# ARP Cache / MAC Table

**질문:** 무엇을 무엇으로 매핑하는가?

**핵심 구분:** 다음 홉 IPv4 → MAC / MAC·VLAN → 스위치 출력 포트

관련 학습: [네트워크 전달 구조](../03-네트워크/01-네트워크-전달-구조.md) · [물리적 연결과 스위칭](../03-네트워크/02-물리적-연결과-스위칭.md)

```text
목적지 IP → 경로 조회 → 다음 홉 IP
          → ARP Cache → 다음 홉 MAC
          → Frame → Switch MAC Table → 출력 포트
```

- ARP Cache: PC·라우터가 다음 홉 IPv4에 대응하는 MAC을 확인한다. 없으면 ARP Request를 브로드캐스트한다.
- MAC Table: 스위치가 수신 프레임의 출발지 MAC과 포트를 학습한다. 목적지 MAC을 모르면 동일 VLAN의 전달 가능한 포트로 Unknown Unicast Flooding한다(수신 포트 제외).
