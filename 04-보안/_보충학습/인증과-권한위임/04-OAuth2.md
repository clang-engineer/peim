# OAuth 2.0

[인증과 권한 위임](00-전체.md) · [OIDC](03-OIDC.md)

## 0. 전체 구조

```text
OAuth 2.0 — 다른 서비스에 제한된 자원 접근 권한을 어떻게 부여하는가?
├─ 참여 주체 : Resource Owner / Client / AS / RS
├─ 권한 범위 : Scope / 동의·정책
├─ 발급 : Authorization Code → Token 교환
├─ 교환 보호 : Client 인증 / PKCE / Redirect URI
└─ 자원 접근 : Access Token / Refresh Token
```

## 1. 목적과 참여 주체

서비스 A가 사용자의 Google Calendar 일정을 조회하려는 경우, Google 비밀번호를 서비스 A에 제공하지 않고 일정 조회 권한만 위임한다.

| 주체 | 역할 |
|---|---|
| Resource Owner | 자원 소유자(사용자) |
| Client | 권한을 위임받는 서비스 A |
| Authorization Server(AS) | 사용자 인증·권한 부여·토큰 발급 |
| Resource Server(RS) | 보호 자원 제공(Google Calendar API) |

AS와 RS는 논리적 역할이며 같은 시스템에 구현될 수도 있다. OAuth는 인가 프레임워크로, 사용자를 어떻게 인증할지는 자체적으로 규정하지 않는다.

## 2. 최초 권한 요청과 토큰 교환

사전 등록: Client ID, Redirect URI, 기밀 클라이언트의 인증 정보(Client Secret 등)를 설정한다.

```text
Browser             Client A                 AS
  │──① 일정 가져오기→│                        │
  │←─② Redirect ─────│                        │
  │──③ 권한 요청(Client ID, Scope, URI)──────→│
  │                   │                        ├─ 사용자 인증
  │                   │                        ├─ 동의·정책 확인
  │←─④ Code 발급 ─────────────────────────────│
  │──⑤ Code 전달────→│                        │
  │                   │──⑥ Code + 검증 정보──→│
  │                   │                        ├─ Code 검증
  │                   │←─⑦ Access Token ──────│
  │                   │   Refresh Token(선택)  │
```

사용자 인증은 누구의 자원인지 확인하고, 동의·정책은 어떤 접근을 허용할지 결정한다. 이미 승인된 권한이라면 동의 화면을 생략할 수 있다.

AS는 Code를 발급한 Client ID 및 Redirect URI와 연결하고 유효기간·일회성 등을 검증한다. Client ID는 식별자이지 비밀값이 아니다. 기밀 클라이언트는 Client Secret 등으로 자신의 신원을 인증한다.

## 3. Code 교환 보호

```text
Client Secret : 등록된 클라이언트 인증
PKCE          : 최초 요청과 토큰 교환의 연결
```

PKCE(S256)는 요청마다 임의의 Verifier를 만들고 SHA-256 해시를 Base64URL로 인코딩한 Challenge를 먼저 보낸다.

```text
Client                         AS
  ├─ 권한 요청 + Challenge ───→│ Challenge를 요청에 연결
  │←─ Code ────────────────────┤
  ├─ Code + Verifier ──────────→│ Challenge 재계산·비교
  │←─ Token ───────────────────┤
```

Code만 탈취하면 Verifier 없이 교환할 수 없다. PKCE는 장기 Client 인증을 대체하지 않는다. 공개 클라이언트(SPA 직접 교환·모바일 앱)는 공통 Secret을 보호하기 어렵다. SPA도 백엔드(BFF)가 교환하면 기밀 클라이언트로 구성할 수 있다. PKCE는 기밀 클라이언트에도 권장된다. Redirect URI 정확한 검증, HTTPS, 요청 연계·CSRF 방어(state 등)를 함께 적용한다.

## 4. 자원 접근과 갱신

```text
Client ── Access Token + API 요청 ──→ RS
                                     ├─ 토큰 유효성·대상 확인
                                     ├─ Scope·권한 확인
       ←──────── 일정 데이터 ────────┘

Client ── Refresh Token ──→ AS
       ←─ 새 Access Token ─┘
```

Access Token은 [JWT](../JWT.md) 또는 불투명 토큰일 수 있다. RS는 서명·클레임 검증 또는 토큰 상태 조회(Introspection) 등을 사용한다. Refresh Token은 AS에 제출하며 RS에 전달하지 않는다. Bearer Token 탈취 위험, 만료·폐기·갱신 정책을 고려한다.

→ [Refresh Token](../Refresh-Token.md): 자체 로그인에도 적용되는 토큰 수명·폐기·회전·재사용 감지 원리.

## 5. OIDC와의 관계

```text
OAuth 2.0 : Code 교환 → Access Token → API 접근
OIDC      : 같은 교환 → ID Token 추가 → RP 사용자 인증
```

OAuth 2.0에서 AS가 사용자를 인증하더라도 Access Token 자체는 RP에 대한 표준화된 사용자 인증 증명이 아니다. OIDC는 scope=openid, ID Token 및 인증 결과 검증 규칙을 추가한다. 상세 인증·세션 흐름은 [OIDC](03-OIDC.md)를 참조한다.

이 지도는 사용자 권한 위임에 쓰이는 Authorization Code 방식 중심이다. 다른 방식(Client Credentials 등)은 필요시 확장한다.
