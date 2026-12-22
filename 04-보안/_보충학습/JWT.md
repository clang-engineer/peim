# JWT (JSON Web Token)

[인증과 권한 위임](인증과-권한위임/00-전체.md) · [MAC](MAC.md) · [Refresh Token](Refresh-Token.md)

JWT는 사용자 식별자, 권한, 만료 등 전달할 정보(Claims)를 JSON으로 표현하는 토큰 형식이다. 인증 프로토콜이 아니며 토큰의 용도는 사용하는 시스템이 결정한다.

## 0. 전체 구조

```text
JWT
├─ ① 구조 : Header / Payload / Signature (JWS 방식)
├─ ② 보호 : JWS(서명·MAC) / JWE(암호화)
├─ ③ 발급·검증 : 공유키(HS256) / 개인키·공개키(RS256)
└─ ④ 활용·한계 : 인증 결과·자원 접근 / 탈취·폐기 관리
```

## 1. 구조

서버 세션은 클라이언트에 식별자를 전달하고 서버에서 상태를 조회한다. JWT를 자체 검증 토큰으로 활용하면 수신 서버가 토큰 자체의 서명과 정보를 검증할 수 있다.

```text
Header      . Payload       . Signature
알고리즘 정보   Claims(JSON)    서명 또는 MAC
```

| 구성 | 대표 정보 |
|---|---|
| Header | alg(알고리즘), typ(유형), kid(키 식별자) |
| Payload | iss(발급자), sub(주체), aud(대상), exp(만료 시각), 권한 등 |
| Signature | 인코딩된 Header와 Payload에 대한 서명 또는 MAC |

예를 들어 Payload에는 사용자 식별자와 권한을 기록할 수 있다. 위 구조의 각 부분은 Base64URL로 인코딩하고 점으로 연결한다. Base64URL은 전달을 위한 표현 변환이며 암호화가 아니다.

## 2. 보호

```text
JWT
├─ JWS(JSON Web Signature)
│  └─ 서명 또는 MAC : 내용 공개 가능, 위변조 검증
└─ JWE(JSON Web Encryption)
   └─ 암호화 : 내용 보호 및 무결성 검증
```

JWS로 보호한 일반적인 JWT는 누구나 Payload를 읽을 수 있다. 기밀성이 필요하면 JWE 등을 사용한다. JWE의 구조는 위의 3부분 JWS 구조와 다르다.

## 3. 발급·검증

HS256을 사용한 경우 발급 서버와 검증 서버가 미리 비밀키를 공유한다. 클라이언트에는 이 키를 전달하지 않는다.

```text
사전 신뢰 : 발급 서버 ←── 공유 비밀키 K ──→ 검증 서버

발급 서버
  Header·Payload 인코딩
       ↓ HMAC-SHA256(인코딩 결과를 점으로 연결한 값, K)
       ↓ 인증값 인코딩
  Header.Payload.Signature 발급
       ↓ 클라이언트가 전체 토큰 전달

검증 서버
  Header.Payload + K → HMAC 재계산
       ↓ 전달받은 인증값과 비교
  발급자·대상·만료·권한 등 확인
```

Payload의 role 값을 바꾸면 인증값 검증에 실패한다. 다만 공유키를 알고 있는 검증 서버도 유효한 MAC을 생성할 수 있다.

| 알고리즘 | 생성 키 | 검증 키 |
|---|---|---|
| HS256 | 공유 비밀키 | 같은 비밀키 |
| RS256 | RSA 개인키 | 신뢰한 RSA 공개키 |

RS256은 전자서명 검증으로 발급 결과를 확인하므로 검증 서버가 개인키를 보유할 필요가 없다. 공개키는 사전 등록이나 신뢰하는 발급자의 JWKS(JSON Web Key Set) 등으로 확보한다. 서명을 검증한다는 것은 Payload를 복호화한다는 뜻이 아니다.

비밀키(Secret Key)는 검증값 생성이나 암호화에 사용되는 비밀값이다. Salt는 해시 결과의 다양화를 위한 값으로 일반적으로 비밀이 아니며, 공유 비밀키와 역할이 다르다.

## 4. 활용·한계

| 용도 | JWT와의 관계 |
|---|---|
| 자체 로그인 | 로그인 상태 유지용 토큰으로 활용 가능 |
| OAuth 2.0 Access Token | JWT 또는 불투명 토큰 가능 |
| OIDC ID Token | 사용자 인증 결과를 담는 JWT |
| Refresh Token | 갱신 수단이며 JWT일 필요는 없음 |

검증할 알고리즘과 키는 서버가 신뢰하는 설정으로 제한하고, 서명뿐 아니라 발급자·대상·만료 및 용도별 검증 규칙도 확인한다. JWT는 탈취된 토큰의 재사용이나 즉시 폐기를 자체적으로 해결하지 않으므로 TLS, 안전한 저장, 만료·폐기 정책이 필요하다. 수명·갱신·회전 전략은 [Refresh Token](Refresh-Token.md)을 참조한다.

참고: [RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html) · [RFC 7515](https://www.rfc-editor.org/rfc/rfc7515.html) · [RFC 8725](https://www.rfc-editor.org/rfc/rfc8725.html).
