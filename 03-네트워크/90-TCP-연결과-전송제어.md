# TCP 연결과 전송 제어

## 0. 전체 구조

```text
TCP — 신뢰성 있는 종단 간 Byte Stream
├─ ① 연결 관리 — 통신 상태를 어떻게 유지하는가?
│  └─ 4-Tuple / 3-Way Handshake / FIN / TIME_WAIT
├─ ② 전송 제어 — 데이터를 어떻게 안정적으로 전달하는가?
│  ├─ 오류 → Sequence / ACK / 재전송
│  ├─ 흐름 → Sliding Window / rwnd
│  └─ 혼잡 → cwnd / Slow Start / Congestion Avoidance
└─ ③ 연결 활용 — 연결 비용과 상태를 어떻게 관리하는가?
   └─ HTTP Keep-Alive / TCP Keepalive / Connection Pool
```

## 1. 연결 관리

TCP 연결은 전용 회선이 아니라 양쪽 OS가 관리하는 논리적 상태다. 출발지·목적지 IP와 Port의 4-Tuple로 구분하며 순서번호, 버퍼, 윈도우, 타이머 등을 유지한다.

```text
연결 관리
├─ 설정 → SYN / SYN+ACK / ACK
├─ 유지 → ESTABLISHED
└─ 종료 → 양방향 FIN·ACK / TIME_WAIT
```

**3-Way Handshake:** 양쪽 초기 순서번호를 교환하고 수신을 확인한다.

**종료:** 양방향 전송을 독립적으로 닫으므로 일반적으로 FIN·ACK 교환이 두 방향에서 발생한다. ACK와 FIN은 함께 전송될 수도 있으며 어느 쪽이든 종료를 시작할 수 있다.

**TIME_WAIT:** 일반적인 능동 종료 측이 마지막 ACK 유실 시 재응답하고 이전 연결의 지연 세그먼트가 새 연결에 영향을 주는 것을 방지하기 위해 상태를 유지한다.

## 2. 전송 제어

IP가 보장하지 않는 도착·순서·중복 제거를 TCP가 종단에서 보완한다.

| 제어 | 목적 | 수단 |
|---|---|---|
| 오류 | 손실·손상·중복·순서 대응 | Sequence / ACK / Checksum / Timer / 재전송 |
| 흐름 | 수신자 과부하 방지 | rwnd |
| 혼잡 | 네트워크 과부하 완화 | cwnd |

**Sliding Window:** 확인되지 않은 데이터를 허용 범위 안에서 연속 전송한다. ACK는 일반적으로 다음에 기대하는 바이트 번호를 나타낸다. 미확인 데이터량의 상한은 대체로 min(rwnd, cwnd)로 제한된다.

### 혼잡 제어

```text
고전적 Reno 모델
├─ 증가
│  ├─ Slow Start → 빠른 증가
│  └─ Congestion Avoidance → 완만한 증가
└─ 손실 대응
   ├─ 중복 ACK 3회 → Fast Retransmit / Fast Recovery
   └─ Timeout → cwnd 축소 / Slow Start 재진입
```

ssthresh는 증가 방식 전환의 기준이다. 중복 ACK는 뒤쪽 데이터가 도착하고 있다는 단서이므로 Timeout보다 덜 보수적으로 회복할 수 있다. 현대 TCP 구현이 모두 Reno와 동일한 것은 아니다.

→ [제어·품질·운영](04-전송-품질-운영.md): 일반적인 오류·흐름·혼잡 제어와의 관계.

## 3. 연결 활용

| 개념 | 위치 | 목적 |
|---|---|---|
| HTTP Keep-Alive | 응용 프로토콜 | 여러 요청에 연결 재사용 |
| TCP Keepalive | OS TCP | 유휴 연결의 상대 생존 여부 확인 |
| Connection Pool | 응용·라이브러리 | 여러 연결의 생성·대여·반납·폐기 관리 |

HTTP/1.1은 지속 연결이 기본이다. 연결 재사용은 TCP 및 TLS 설정 비용을 줄이지만 유휴 연결이 자원을 점유할 수 있다. Kernel의 TCP 상태 관리와 응용의 Connection Pool은 서로 다른 역할이다.

참고: [RFC 5681](https://www.rfc-editor.org/rfc/rfc5681.html) — 고전적 혼잡 제어와 손실 복구.
