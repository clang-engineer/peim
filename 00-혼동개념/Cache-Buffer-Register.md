# Cache · Buffer · Register

## 1. 왜 구분해야 하는가?

세 개념 모두 정보를 일시적으로 저장할 수 있지만, 구분 기준은 저장 위치나 소재가 아니라 **주된 역할**이다.

- Cache: 반복 접근에서 발생하는 비용을 어떻게 줄일까?
- Buffer: 생산자와 소비자의 처리·전송 속도 차이를 어떻게 완화할까?
- Register: CPU가 현재 명령을 실행하는 데 필요한 값과 상태를 어디에 둘까?

## 2. 전체 구조

```text
정보의 임시 저장
├─ 접근 비용 감소 → Cache
├─ 전달 속도 차이 완화 → Buffer
└─ 연산·제어 상태 보관 → CPU Register
```

## 3. 비교

| 구분 | Cache | Buffer | CPU Register |
|---|---|---|---|
| 목적 | 반복 접근 비용 감소 | 데이터 전달·처리 속도 차이 완화 | 현재 연산·제어 상태 저장 |
| 보관 정보 | 재사용할 데이터·조회 결과 | 전달·처리할 데이터 | 피연산자·주소·실행 상태 |
| 주요 관리 | Hit/Miss, 교체, 일관성 | 용량, Overflow/Underflow, 흐름 조율 | 명령어 실행 및 문맥 저장·복원 |

Register는 여기서 CPU Register를 의미한다. Device Controller의 Control/Status Register는 장치 제어·상태 확인용으로 구분한다.

## 4. 동작과 적용 분야

```text
Buffering
Producer → Buffer → Consumer
           임시 대기
           (처리 속도 차이 완화)

Caching
요청 → Cache
       ├─ Hit  → 재사용
       └─ Miss → 원본 조회 → 필요시 Cache 저장
```

| 분야 | Buffering | Caching |
|---|---|---|
| 컴퓨터 구조 | Write Buffer, 장치 I/O Buffer | CPU Cache, TLB |
| 운영체제 | I/O Buffer | Page Cache |
| 네트워크 | Socket 송수신 Buffer | ARP Cache, DNS Cache |
| 데이터베이스 | Log/Write Buffer | Buffer Pool |
| 애플리케이션 | 스트리밍 재생 Buffer | Local Cache, Redis Cache(캐시 용도) |

CPU Cache는 명령어·데이터, TLB는 주소 변환 정보, ARP Cache는 IPv4·MAC 매핑, DNS Cache는 이름 해석 결과를 재사용한다. 저장 대상은 달라도 조회 비용을 줄이는 목적은 같다. Register는 Cache의 다른 이름이 아니다.

**Buffer Pool:** DB Page를 RAM에 보관하여 반복 디스크 접근을 줄이는 Cache 역할과 변경된 페이지를 나중에 저장할 수 있도록 보관하는 Buffer 역할을 함께 한다. 하나의 구성요소가 두 역할을 겸할 수 있으므로 이름만으로 구분하지 않는다.

## 5. 백지복습

- Cache·Buffer·Register는 어떤 목적에서 사용하는가?
- CPU Cache·TLB·ARP Cache·DNS Cache는 무엇을 재사용하는가?
- Socket Buffer와 OS Page Cache는 각각 어떤 문제를 해결하는가?
- DB Buffer Pool이 Buffer와 Cache 역할을 함께 하는 이유는?

## 6. 핵심 기억 공식

**Cache = 재사용 / Buffer = 전달·완충 / Register = 연산·제어**

관련 지도: [컴퓨터 구조](../01-컴퓨터-구조/00-전체.md) · [운영체제](../02-운영체제/00-전체.md) · [네트워크](../03-네트워크/00-전체.md) · [DBMS 내부구조와 성능](../08-데이터베이스/04-DBMS-내부구조와-성능.md).
