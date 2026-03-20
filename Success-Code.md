
### Source Of Truth

최종 기준은 [SuccessCode.java](https://github.com/jho951/User-server/blob/main/app/src/main/java/com/app/common/code/SuccessCode.java) 입니다.

문서와 코드가 다르면 코드를 수정하기 전에 이 문서를 먼저 갱신합니다.

### 필드

- `httpStatus`: HTTP 상태 코드
- `success`: 항상 `true`
- `code`: user-service 비즈니스 성공 코드
- `message`: 사용자/클라이언트가 해석할 수 있는 메시지

### 응답 구조

```json
{
  "httpStatus": 200,
  "success": true,
  "message": "사용자 조회 성공",
  "code": 3005,
  "data": {
    "email": "user@example.com"
  }
}
```

### 코드 체계

- `3000`번대는 `user-service`가 실제로 책임지는 API 유즈케이스 기준 성공 코드 대역입니다.
- HTTP 메서드 기준 공통 성공 코드가 아니라, `signup`, `status update`, `social create`, `get by email` 같은 실제 책임 단위로 코드를 분리합니다.
- 운영 로그, 디버깅, 클라이언트 처리에서 어떤 유즈케이스의 성공인지 바로 식별할 수 있도록 설계합니다.

### Fixed Success Codes

| Enum | HTTP | Code | Message | Meaning |
|---|---:|---:|---|---|
| `USER_ME_GET_SUCCESS` | 200 | 3000 | 내 사용자 정보 조회 성공 | `GET /api/users/me` 성공 |
| `USER_SIGNUP_SUCCESS` | 201 | 3001 | 회원가입 성공 | `POST /api/users/signup` 성공 |
| `USER_CREATE_SUCCESS` | 201 | 3002 | 사용자 생성 성공 | `POST /internal/users` 성공 |
| `USER_STATUS_UPDATE_SUCCESS` | 200 | 3003 | 사용자 상태 변경 성공 | `PATCH /internal/users/{userId}/status` 성공 |
| `USER_SOCIAL_CREATE_SUCCESS` | 201 | 3004 | 사용자 소셜 계정 연동 성공 | `POST /internal/users/social` 성공 |
| `USER_GET_SUCCESS` | 200 | 3005 | 사용자 조회 성공 | `GET /internal/users/{userId}` 성공 |
| `USER_GET_BY_EMAIL_SUCCESS` | 200 | 3006 | 이메일 기준 사용자 조회 성공 | `GET /internal/users/by-email` 성공 |
| `USER_GET_BY_SOCIAL_SUCCESS` | 200 | 3007 | 소셜 계정 기준 사용자 조회 성공 | `GET /internal/users/by-social` 성공 |

### Mapping Rules

- `USER_ME_GET_SUCCESS`: 인증된 사용자의 내 정보 조회가 정상 처리되고 결과를 반환할 때 사용합니다.
- `USER_SIGNUP_SUCCESS`: 회원가입이 완료되고 생성 결과를 반환할 때 사용합니다.
- `USER_CREATE_SUCCESS`: 내부 API에서 사용자를 생성하고 생성 결과를 반환할 때 사용합니다.
- `USER_STATUS_UPDATE_SUCCESS`: 사용자 상태를 수정하고 수정 결과를 반환할 때 사용합니다.
- `USER_SOCIAL_CREATE_SUCCESS`: 사용자 소셜 계정 연동을 생성하고 결과를 반환할 때 사용합니다.
- `USER_GET_SUCCESS`: 사용자 단건 조회가 정상 처리되고 결과를 반환할 때 사용합니다.
- `USER_GET_BY_EMAIL_SUCCESS`: 이메일 기준 사용자 조회가 정상 처리되고 결과를 반환할 때 사용합니다.
- `USER_GET_BY_SOCIAL_SUCCESS`: 소셜 계정 기준 사용자 조회가 정상 처리되고 결과를 반환할 때 사용합니다.
