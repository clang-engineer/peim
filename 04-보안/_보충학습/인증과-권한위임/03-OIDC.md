# OIDC (OpenID Connect)

[인증과 권한 위임](00-전체.md) · [OAuth 2.0](04-OAuth2.md) · [SAML](02-SAML.md)

## 0. 전체 구조

```text
OIDC — 외부 인증 결과를 어떻게 신뢰하는가?
├─ 기반 : OAuth 2.0의 권한 요청·Code 교환
├─ 참여 주체 : User / RP / OP
├─ 신뢰 : Client 등록 / OP 서명 검증키
├─ 인증 증명 : ID Token(JWT)
├─ 인증 흐름 : 사용자 인증 → Code → Token → 검증
└─ SSO : OP 세션 재사용 / RP별 로그인 상태
```

## 1. 목적과 신뢰 구조

OIDC는 OAuth 2.0에 사용자 인증 결과 전달 및 검증 규칙을 추가한 인증 프로토콜이다. RP(Relying Party)는 서비스를 제공하고 OP(OpenID Provider)는 사용자를 인증하고 ID Token을 발급한다.

```text
사전 등록
RP ↔ OP : Client ID / Redirect URI / Client Secret(기밀 클라이언트 예)
OP → RP : 신뢰할 발급자·공개키(JWKS 등)

검증 방향
OP → RP : Code 교환 시 Client 인증(해당되는 경우)
RP → OP : ID Token의 서명·발급자·대상 등 검증
```

Client Secret은 서비스 인증용 공유 비밀이며 ID Token 서명키와 역할이 다르다. 아래는 백엔드가 토큰을 교환하고 OP가 비대칭키로 서명하는 대표적인 Code Flow다.

## 2. 최초 인증 흐름

```text
Browser                RP                       OP
  │──① 서비스 접속───→│                        │
  │←─② Redirect ──────│                        │
  │──③ 인증 요청(Client ID, scope=openid)─────→│
  │                    │                        ├─ 사용자 인증
  │                    │                        ├─ OP 세션 생성
  │←─④ Code 및 OP 세션 쿠키(최초 로그인)───────│
  │──⑤ Code 전달─────→│                        │
  │                    │──⑥ Code + Client 인증→│
  │                    │                        ├─ Code·요청 검증
  │                    │←─⑦ ID/Access Token ───│
  │                    ├─⑧ ID Token 검증       │
  │                    ├─ RP 세션 생성          │
  │←─⑨ RP 세션 쿠키───│                        │
  │──⑩ 쿠키로 요청───→│                        │
```

④의 쿠키와 Code는 실제로 별도 HTTP 응답에서 발급될 수 있다. Code는 인증 증명이 아니라 일회성 교환 수단이다. ⑥의 Code 귀속·Client 인증·PKCE는 [OAuth 2.0](04-OAuth2.md)에서 다룬다.

⑦ OP는 사용자 인증 결과를 담은 ID Token을 생성하고 서명한다. ⑧ RP는 서명과 iss(발급자), sub(사용자 식별자), aud(대상), exp(만료), nonce(요청에 포함한 경우) 등을 검증한다. 성공하면 인증 결과를 수용하고 자체 세션을 생성할 수 있다.

## 3. SSO와 세션

```text
OP 로그인 세션
├─ RP A 요청 → Code A → ID Token A → RP A 세션
└─ RP B 요청 → Code B → ID Token B → RP B 세션
```

브라우저는 OP에 다시 접근할 때 OP 쿠키를 전달한다. 기존 세션이 유효하고 재인증 정책이 허용하면 로그인 입력을 생략한다. 각 RP의 세션은 독립적이며 ID Token을 그대로 공유하지 않는다.

## 4. SAML·OAuth와의 관계

| 관점 | SAML 웹 SSO(HTTP POST 방식) | OIDC Code Flow |
|---|---|---|
| 인증 증명 | Assertion(XML) | ID Token(JWT) |
| 브라우저 전달 | Response/Assertion | Code |
| 증명 획득 | 브라우저 경유 | RP가 OP와 직접 교환 |
| SSO | IdP 세션 재사용 | OP 세션 재사용 |

Code Flow는 브라우저에 인증 증명 자체를 전달하지 않고 RP가 OP와 직접 토큰을 교환하여 토큰 노출을 줄인다. SAML에도 Artifact Binding으로 서버 간 증명을 조회하는 방식이 있다. 통신 도청 방지는 HTTPS(TLS)가 담당하며 OIDC는 SAML의 도청 취약점을 해결하기 위해 나온 프로토콜이 아니다.

OAuth 2.0의 Access Token은 API 접근용이고 OIDC의 ID Token은 RP의 사용자 인증 결과 확인용이다. ID Token을 API 접근 토큰으로 사용하지 않는다. OIDC는 scope=openid로 요청하며 ID Token 검증 규칙과 UserInfo 등도 정의한다.
