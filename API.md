# API

## Public API

공개 API는 `features.public-user-api.enabled=true` 일 때만 노출됩니다.

| Method | Path | 설명 | 인증 |
|---|---|---|---|
| `POST` | `/api/users/signup` | 공개 회원가입 | 필요 없음 |
| `GET` | `/api/users/me` | 현재 사용자 조회 | JWT 필요, 사용자 상태가 `ACTIVE`여야 함 |

## Internal API

내부 API는 `features.internal-user-api.enabled=true` 일 때 노출됩니다.
기본값은 활성화이며, 서비스 토큰에 내부 scope가 있어야 접근할 수 있습니다.

| Method | Path | 설명 | 인증 |
|---|---|---|---|
| `POST` | `/internal/users` | 내부 사용자 생성 | 내부 서비스 JWT 필요 |
| `POST` | `/internal/users/social` | 사용자 소셜 계정 연동 정보 생성 | 내부 서비스 JWT 필요 |
| `PATCH` | `/internal/users/{userId}/status` | 사용자 상태 변경 | 내부 서비스 JWT 필요 |
| `GET` | `/internal/users/{userId}` | 사용자 ID로 조회 | 내부 서비스 JWT 필요 |
| `GET` | `/internal/users/by-email?email=...` | 이메일로 사용자 조회 | 내부 서비스 JWT 필요 |
| `GET` | `/internal/users/by-social?socialType=...&providerId=...` | 소셜 계정 정보로 사용자 조회 | 내부 서비스 JWT 필요 |

## Notes

- 현재 코드 기준으로 별도 `Health Check` 엔드포인트는 정의되어 있지 않습니다.
- 현재 코드 기준으로 `Admin API`는 정의되어 있지 않습니다.
- 현재 코드 기준으로 `auth`, `blocks`, `documents`, `permissions` 도메인 라우트는 이 저장소에 없습니다.
