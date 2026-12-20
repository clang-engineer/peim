# IAM — 신원 및 접근 관리

[보안 전체 지도](../00-전체.md) · [인증과 권한 위임](인증과-권한위임/00-전체.md)

IAM(Identity and Access Management)은 신원과 권한의 생명주기를 관리하고 접근 시점에 인증·인가를 수행하는 체계다.

## 0. 전체 구조

```text
IAM
├─ ① 신원 관리 — 누구의 정보를 어떻게 관리하는가?
│  ├─ 신원 정보 : Directory Service
│  │  ├─ 정보 구조 : Entry / DN / DIT
│  │  └─ 접근 프로토콜 : LDAP
│  └─ 생명주기 : 계정·그룹·권한 생성 / 변경 / 회수
├─ ② 접근 관리 — 누가 무엇에 접근할 수 있는가?
│  ├─ 식별 / 인증 / 인가 / 기록
│  └─ 인증 연계 : Kerberos / SAML / OIDC
└─ ③ 구현 및 연계
   ├─ 디렉터리 서비스 : OpenLDAP
   ├─ 도메인 관리 : AD DS / FreeIPA
   └─ 통합 IAM : Keycloak / Okta / Microsoft Entra ID
```

제품 분류는 대표 역할을 기준으로 하며 기능 범위는 겹친다.

## 1. 신원 관리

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
| DN (Distinguished Name) | 디렉터리 내 객체의 고유 이름 |
| DIT | 계층적인 디렉터리 정보 구조 |
| LDAP | 디렉터리 접근 프로토콜(Bind / Search / Add / Modify / Delete) |
| OpenLDAP | LDAP 기반 디렉터리 서비스 구현체 |

LDAP은 정보 접근이 주목적이며 Bind를 통한 인증도 지원한다. Kerberos는 네트워크 인증이 주목적이다. LDAP 통신은 TLS 등으로 보호한다.

계정 생명주기 관리는 입사·이동·퇴사에 따른 계정과 권한의 생성·변경·회수를 포함한다.

## 2. 접근 관리

식별은 신원 주장, 인증은 신원 검증, 인가는 권한 판단, 기록은 책임추적을 담당한다. 인증·인가·기록은 AAA다.

인증 프로토콜 및 토큰 교환의 상세 원리는 [인증과 권한 위임](인증과-권한위임/00-전체.md)에서 다룬다.

## 3. 구현 및 연계

| 구현체 | 대표 역할 |
|---|---|
| OpenLDAP | 디렉터리 정보 관리·LDAP 접근 |
| AD DS | Windows 도메인·디렉터리·인증·정책 관리 |
| FreeIPA | Linux 중심 신원·도메인·정책 관리 |
| Keycloak | 자체 구축형 애플리케이션 인증·인가·SSO |
| Okta / Entra ID | 관리형 신원·접근 관리 및 연합 인증 |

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

### 디렉터리와 IAM 연계

```text
AD DS (사용자·그룹 정보)
        ↕ LDAP 연동
Keycloak (인증·인가 및 토큰 발급)
        ↕ OIDC / SAML
Application (인증 결과 검증·접근 관리)
```

LDAP 연동은 신원 조회 및 구성에 따라 비밀번호 검증에 활용한다. Kerberos 기반 SSO 연동은 별도 구성이다. 애플리케이션은 Keycloak이 발급한 인증 증명을 검증하고 자체 세션을 유지할 수 있다.
