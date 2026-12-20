# IAM — 신원 및 접근 관리

[보안 전체 지도](../00-전체.md) · [인증과 권한 위임](인증과-권한위임/00-전체.md)

IAM(Identity and Access Management)은 신원과 권한의 생명주기를 관리하고 접근 시점에 인증·인가를 수행하는 체계다.

## 0. 전체 구조

```text
IAM
├─ ① 신원 관리 — 누구의 정보를 어떻게 관리하는가?
│  ├─ 신원 정보 관리
│  │  ├─ 일반 DB : 사용자 / 그룹 / 권한
│  │  └─ Directory Service
│  │     ├─ 정보 구조 : DIT / Entry / DN / Attribute
│  │     └─ 접근 프로토콜 : LDAP
│  └─ 생명주기 : 계정·그룹·권한 생성 / 변경 / 회수
├─ ② 접근 관리 — 누가 무엇에 접근할 수 있는가?
│  ├─ 식별 / 인증 / 인가 / 기록
│  ├─ 인증 : LDAP Bind / Kerberos / SAML / OIDC
│  ├─ 상태 유지 : Session / Token
│  └─ 인가 : DAC / MAC / RBAC / ABAC / OAuth 2.0
└─ ③ 구현 및 연계
   ├─ 디렉터리 서비스 : OpenLDAP
   └─ 통합 신원·접근 관리
      ├─ 기업 인프라·도메인 중심 : AD DS / FreeIPA
      └─ 애플리케이션 중심 : Keycloak / Okta / Microsoft Entra ID
```

IAM은 목적·체계, 신원·접근 관리는 기능, LDAP·Kerberos 등은 프로토콜, OpenLDAP·AD DS·Keycloak은 구현체다. 기능과 기술은 1:1로 대응하지 않는다. 제품 분류는 대표 역할을 기준으로 하며 기능 범위는 겹친다.

## 1. 신원 관리

신원 정보는 일반 DB 또는 디렉터리 서비스 등으로 관리할 수 있다. DB는 범용 저장소이며, 디렉터리 서비스는 정보 관리·접근 기능을 제공하는 서비스이므로 서로 배타적인 구현 방식은 아니다.

| 관점 | 관계형 DB | Directory Service |
|---|---|---|
| 정보 구조 | 테이블 | 계층적 Entry |
| 접근 | SQL | LDAP 등 |
| 대표 활용 | 애플리케이션 계정·권한 관리 | 여러 시스템의 중앙 신원·자원 정보 조회 |

Directory Service는 사용자·그룹·컴퓨터 등 자원의 정보를 조직적으로 관리하고 조회할 수 있게 한다. IAM에서는 신원 정보의 기반으로 활용한다. 디렉터리 자체가 IAM에만 쓰이는 것은 아니다.

```text
DIT (Directory Information Tree)
└─ dc=example,dc=com
   ├─ ou=People
   │  └─ uid=user01
   └─ ou=Groups
```

| 개념 | 역할 |
|---|---|
| Entry | 속성의 집합으로 표현한 객체 |
| Attribute | 객체의 속성(이름·이메일 등) |
| DN (Distinguished Name) | 디렉터리 내 객체의 고유 이름 |
| DIT | 계층적인 디렉터리 정보 구조 |
| LDAP | 디렉터리 접근 프로토콜(Bind / Search / Add / Modify / Delete) |
| OpenLDAP | LDAP 기반 디렉터리 서비스 구현체 |

LDAP은 정보 접근이 주목적이며 Bind를 통한 인증도 지원한다. Kerberos는 네트워크 인증이 주목적이다. LDAP 통신은 TLS 등으로 보호한다.

디렉터리 서비스의 가치는 여러 제품이 공통 정보 모델과 접근 프로토콜을 활용하는 상호운용성에 있다. 일반 DB와 자체 API로도 구현할 수 있지만 LDAP 연동을 지원하는 OS·VPN·업무 시스템 등을 연결할 때 별도 인터페이스 개발을 줄일 수 있다.

```text
OpenLDAP
└─ slapd 서버 프로세스
   ├─ LDAP 요청 처리 : Bind / Search / Modify 등
   ├─ 논리적 정보 모델 : DIT / Entry / DN / Attribute
   └─ 저장 엔진 : LMDB(대표 mdb 백엔드)
      └─ 디스크 : data.mdb / lock.mdb
```

LDAP은 프로토콜, slapd는 실행 프로세스, LMDB는 임베디드 DB 엔진이다. 디렉터리 서비스도 내부적으로 DB를 사용하므로 일반 DB와의 차이는 외부에 제공하는 정보 모델과 기능에 있다.

계정 생명주기 관리는 입사·이동·퇴사에 따른 계정과 권한의 생성·변경·회수를 포함한다.

## 2. 접근 관리

식별은 신원 주장, 인증은 신원 검증, 인가는 권한 판단, 기록은 책임추적을 담당한다. 인증·인가·기록은 AAA다.

LDAP Bind 인증 예시(단순 Bind, TLS 보호):

```text
사용자 → 애플리케이션 : ID / Password
애플리케이션 → OpenLDAP : Bind(DN / Password)
OpenLDAP → 애플리케이션 : 성공 / 실패
애플리케이션 : 성공 시 자체 세션 생성
```

동일 계정을 여러 서비스에서 사용할 수 있지만 Bind 자체가 연합 인증이나 SSO를 제공하는 것은 아니다. LDAP은 신원 관리와 접근 관리 양쪽에 활용된다.

인증 프로토콜 및 토큰 교환의 상세 원리는 [인증과 권한 위임](인증과-권한위임/00-전체.md)에서 다룬다.

## 3. 구현 및 연계

| 구현체 | 대표 역할 |
|---|---|
| OpenLDAP | 디렉터리 정보 관리·LDAP 접근 |
| AD DS | Windows 도메인·디렉터리·인증·정책 관리 |
| FreeIPA | Linux 중심 신원·도메인·정책 관리 |
| Keycloak | 자체 구축형 애플리케이션 인증·인가·SSO |
| Okta / Entra ID | 관리형 신원·접근 관리 및 연합 인증 |

| 자체 제공 기능(대표 구성) | OpenLDAP | AD DS | Keycloak |
|---|---|---|---|
| 신원 정보 관리·중앙 인증 | O | O | O |
| LDAP 서버 | O | O | — |
| Kerberos KDC | — | O | — |
| 도메인 OS 정책 관리 | — | O | — |
| SAML·OIDC 인증 서버 | — | — | O |
| OAuth 2.0 권한 위임 | — | — | O |

외부 연동은 제외한다. AD DS와 Keycloak 모두 여러 IAM 기능을 통합한다. AD DS는 사용자·컴퓨터·도메인 자원과 OS 정책, Keycloak은 애플리케이션·API 인증 및 인가가 주력이다. Entra ID·Okta는 더 넓은 기업 IAM 기능도 제공한다.

### Active Directory Domain Services

```text
AD DS
├─ 디렉터리 : 사용자 / 그룹 / 컴퓨터
├─ 정보 접근 : LDAP
├─ 인증 : Kerberos / NTLM
├─ 정책 : Group Policy
└─ 실행 서버 : Domain Controller
```

AD DS는 Kerberos 자체가 아니라 여러 기술을 통합한 도메인 관리 시스템이다. DNS는 도메인 컨트롤러 등 서비스 발견에 활용된다.

### 신원 저장소와 IAM 연계

Keycloak은 내부 관계형 DB(PostgreSQL 등)에 사용자 정보를 관리하거나 외부 LDAP·AD와 연동할 수 있다. 저장소와 인증 프로토콜은 별개의 선택이다. Keycloak은 신원 정보 관리 기능을 대체할 수 있지만 기본 LDAP 서버를 제공하지 않는다. LDAP 연동이 필요 없는 환경에서는 Keycloak과 내부 DB만으로 운영할 수 있다.

### 디렉터리와 IAM 연계

```text
AD DS (사용자·그룹 정보)
        ↕ LDAP 연동
Keycloak (인증·인가 및 토큰 발급)
        ↕ OIDC / SAML
Application (인증 결과 검증·접근 관리)
```

LDAP 연동은 신원 조회 및 구성에 따라 비밀번호 검증에 활용한다. Kerberos 기반 SSO 연동은 별도 구성이다. 애플리케이션은 Keycloak이 발급한 인증 증명을 검증하고 자체 세션을 유지할 수 있다.
