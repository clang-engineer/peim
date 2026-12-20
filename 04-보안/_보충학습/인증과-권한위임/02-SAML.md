# SAML

[인증과 권한 위임](00-전체.md) · [보안 전체 지도](../../00-전체.md)

## 0. 전체 구조

```text
SAML(Security Assertion Markup Language)
├─ 목적 : 외부 인증 결과 신뢰(연합 인증)
├─ 참여 주체 : User / IdP / SP
├─ 신뢰 구조 : 공개키 사전 등록 / 전자서명 검증
├─ 교환 정보 : AuthnRequest / Assertion / Response
├─ 인증 절차 : SP 요청 → IdP 인증 → SP 검증
└─ SSO : IdP 세션 재사용 / 서비스별 증명 발급
```

## 1. 목적과 참여 주체

서비스가 사용자 비밀번호를 직접 검증하지 않고 신뢰하는 외부 인증 기관의 인증 결과를 수용한다.

| 주체 | 역할 |
|---|---|
| User / Browser | 인증 대상 / 메시지 전달 |
| IdP(Identity Provider) | 사용자 인증·증명 발급 |
| SP(Service Provider) | 증명 검증·서비스 제공 |

## 2. 신뢰 구조

```text
사전 설정 : IdP ↔ SP Metadata 교환
           └─ 식별자 / 엔드포인트 / 인증서 등록

IdP : 사용자 인증 → Assertion 생성 → 개인키로 서명
                                      ↓
SP  : 사전에 신뢰한 IdP 공개키로 서명 검증
      → 발급자·대상·유효기간·요청 연계·재사용 여부 검증
```

전자서명은 무결성·진정성을 제공하고 부인방지를 지원한다. SAML의 주목적은 인증 결과의 출처와 무결성 검증이다. 개인키로 메시지 전체를 암호화하는 것이 아니며, 기밀성이 필요하면 HTTPS 및 별도의 Assertion 암호화를 활용한다.

## 3. 교환 정보

```text
AuthnRequest : SP가 생성하는 인증 요청
Response     : IdP의 응답 메시지
└─ Assertion
   ├─ Issuer : 발급자
   ├─ Subject : 사용자
   ├─ Conditions : 유효기간 / Audience
   ├─ AuthnStatement : 인증 사실·시각
   ├─ AttributeStatement : 사용자 속성(선택)
   └─ Signature : 전자서명(Assertion 서명 시)
```

Response 또는 Assertion에 서명할 수 있다. 대표 웹 SSO는 XML 메시지를 HTTP Redirect·POST 등으로 전달한다.

## 4. 인증 절차와 SSO

### 최초 서비스 접속

```text
Browser                  SP A                     IdP
   ├─ 접속 ──────────────→│                        │
   │                      ├─ AuthnRequest 생성     │
   │←─ Redirect ──────────┤                        │
   ├─ AuthnRequest ───────────────────────────────→│
   ├─ ID / Password ──────────────────────────────→│
   │                                               ├─ 사용자 인증
   │                                               ├─ IdP 세션 생성
   │                                               └─ Assertion A 서명
   │←─ IdP Cookie + SAML Response ──────────────────┤
   ├─ SAML Response ─────→│                        │
   │                      ├─ 서명·유효성 검증      │
   │                      └─ SP A 세션 생성        │
   │←─ SP A Cookie ───────┤                        │
```

### 다른 서비스 접속

```text
Browser                  SP B                     IdP
   ├─ 접속 ──────────────→│                        │
   │                      ├─ AuthnRequest B 생성   │
   │←─ Redirect ──────────┤                        │
   ├─ AuthnRequest B + IdP Cookie ─────────────────→│
   │                                               ├─ 요청 서비스 B 확인
   │                                               ├─ 기존 세션 사용자 확인
   │                                               └─ Assertion B 서명
   │←─ SAML Response ───────────────────────────────┤
   ├─ SAML Response ─────→│                        │
   │                      ├─ 서명·유효성 검증      │
   │                      └─ SP B 세션 생성        │
   │←─ SP B Cookie ───────┤                        │
```

AuthnRequest는 요청 서비스, IdP Cookie는 기존 인증 상태를 확인하는 데 쓰인다. IdP 세션이 유효하고 재인증 정책이 요구하지 않으면 비밀번호 재입력을 생략한다. Assertion은 서비스별 Audience 등으로 사용 대상이 제한된다.

## 5. 인증 증명과 세션의 관계

```text
IdP 세션·쿠키 : 중앙 로그인 상태 유지
       ↓ 재사용
SAML Assertion : 서비스별 인증 결과 전달
       ↓ 검증
SP 세션·쿠키 : 개별 서비스 로그인 상태 유지
```

| 정보 | 사용 대상 | 역할 |
|---|---|---|
| IdP Cookie | IdP | 기존 사용자 인증 상태 확인 |
| Assertion | SP | IdP 인증 결과 증명 |
| SP Cookie | SP | 이후 HTTP 요청의 사용자 식별 |

HTTP는 무상태이므로 SP가 최초 인증 결과를 검증했더라도 이후 요청과 연결할 수단이 필요하다. IdP 쿠키는 일반적으로 SP에 전달되지 않는다. SP는 자체 세션을 생성하여 이후 요청에서 세션 ID를 조회한다. 자체 토큰을 발급하는 구현도 가능하다.

```text
Browser → SP : SAML Response
SP : 검증 → user01 확인 → 세션 생성
SP → Browser : Set-Cookie
Browser → SP : API 요청 + SP Cookie
SP : 세션 조회 → 사용자 확인 → 인가 → 응답
```

SAML 증명을 매 요청마다 제출하는 것이 아니다. 직접 사용자 인증은 IdP에서, 외부 인증 결과 검증은 SP에서 수행한다. SSO는 두 검증 지점을 없애는 것이 아니라 사용자 자격 증명의 반복 입력을 줄인다.

## 6. Kerberos 비교

| 구분 | Kerberos | SAML 웹 SSO |
|---|---|---|
| 신뢰 주체 | KDC | IdP |
| 사전 신뢰 | 서비스 장기 비밀키 공유 | IdP 공개키 등록 |
| 증명 | Service Ticket | Assertion |
| 검증 | 티켓 복호화·세션키 소유 증명 | 전자서명·유효성 검증 |
| SSO 재사용 | TGT | IdP 로그인 세션 |
| 통신 기반 | TCP/UDP, ASN.1/DER | 주로 HTTP, XML |

[Kerberos](01-Kerberos.md)와 달리 일반적인 SAML 웹 SSO는 클라이언트 세션키 소유 증명보다 IdP가 서명한 증명의 검증을 중심으로 한다.

## 7. 보안 고려사항

IdP 장애·침해의 영향, 개인키 보호·인증서 갱신, Audience·Recipient·유효기간·요청 연계 및 재사용 방지 검증을 고려한다. IdP와 SP 세션의 만료·로그아웃은 별도로 관리될 수 있다.
