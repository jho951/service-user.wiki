### Source Of Truth

최종 기준은 [ErrorCode.java](https://github.com/jho951/User-server/blob/main/domain/src/main/java/com/domain/exception/ErrorCode.java) 입니다.

문서와 코드가 다르면 코드를 수정하기 전에 이 문서를 먼저 갱신합니다.

### 필드

- `httpStatus`: HTTP 상태 코드
- `success`: 항상 `false`
- `message`: 사용자/클라이언트가 해석할 수 있는 메시지
- `code`: user-service 비즈니스 오류 코드
- `data`: 오류 응답에서는 항상 `null`

### 응답 구조

```json
{
  "httpStatus": 401,
  "success": false,
  "message": "인증이 필요합니다.",
  "code": 7003,
  "data": null
}
```

### 코드 체계

- `7000`번대는 user-service의 공통 에러 코드 대역입니다.
- `7100`번대는 사용자 도메인 에러 코드 대역입니다.
- `7200`번대는 JWT/보안 설정 관련 에러 코드 대역입니다.

### Fixed Error Codes

| Enum | HTTP | Code | Message | Meaning |
|---|---:|---:|---|---|
| `BAD_REQUEST` | 400 | 7000 | 잘못된 요청입니다. | 일반적인 잘못된 요청 |
| `VALIDATION_ERROR` | 400 | 7001 | 요청 필드 유효성 검사에 실패했습니다. | 요청 검증 실패 |
| `METHOD_NOT_ALLOWED` | 405 | 7002 | 허용되지 않은 HTTP 메서드입니다. | 지원하지 않는 HTTP 메서드 |
| `UNAUTHORIZED` | 401 | 7003 | 인증이 필요합니다. | 인증이 없거나 토큰 검증 실패 |
| `FORBIDDEN` | 403 | 7004 | 접근 권한이 없습니다. | internal scope 부족 또는 접근 정책 위반 |
| `NOT_FOUND` | 404 | 7005 | 리소스를 찾을 수 없습니다. | 매핑되지 않은 리소스 요청 |
| `INTERNAL_SERVER_ERROR` | 500 | 7099 | 서버 오류가 발생했습니다. | 분류되지 않은 내부 예외 |
| `USER_NOT_FOUND` | 404 | 7100 | 사용자를 찾을 수 없습니다. | 사용자 조회 결과 없음 |
| `EMAIL_ALREADY_EXISTS` | 400 | 7101 | 이미 사용 중인 이메일입니다. | 이메일 중복 생성 시도 |
| `SOCIAL_ACCOUNT_ALREADY_EXISTS` | 400 | 7102 | 이미 연결된 소셜 계정입니다. | 소셜 계정 중복 연동 시도 |
| `NOT_FOUND_SECRET` | 400 | 7200 | 비밀키가 비어있습니다. | JWT 시크릿 누락 |
| `INVALID_SECRET` | 401 | 7201 | 최소 32바이트 이상의 문자열이여야합니다. | JWT 시크릿 형식 오류 |
| `INVALID_TOKEN` | 401 | 7202 | 유효하지 않은 토큰입니다. | JWT 자체가 유효하지 않음 |

### Mapping Rules

- `UNAUTHORIZED`: JWT가 없거나 유효하지 않아 인증이 성립하지 않을 때 사용합니다.
- `FORBIDDEN`: 인증은 되었지만 internal scope 또는 접근 정책을 만족하지 못할 때 사용합니다.
- `VALIDATION_ERROR`: `@Valid` 기반 요청 검증에 실패했을 때 사용합니다.
- `METHOD_NOT_ALLOWED`: 지원하지 않는 HTTP 메서드로 엔드포인트를 호출했을 때 사용합니다.
- `USER_NOT_FOUND`: 사용자 조회 또는 소셜 계정 역조회 결과가 없을 때 사용합니다.
- `EMAIL_ALREADY_EXISTS`: 이미 존재하는 이메일로 사용자를 생성하려고 할 때 사용합니다.
- `SOCIAL_ACCOUNT_ALREADY_EXISTS`: 동일한 소셜 계정을 다시 연동하려고 할 때 사용합니다.
- `INTERNAL_SERVER_ERROR`: 위 규칙으로 분류되지 않은 내부 예외에 사용합니다.
