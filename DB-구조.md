## 개요

### 테이블 명
`users`
### 역할
사용자(user) 도메인의 기준 정보 저장

### 구조
| 컬럼명 | 타입 예시 | NULL | 제약 조건 | 설명 |
| --- | --- | --- | --- | --- |
| `id` | `CHAR(36)` | `NOT NULL` | PK | 사용자 UUID 식별자 |
| `email` | `VARCHAR(100)` | `NOT NULL` | UNIQUE | 사용자 이메일 |
| `name` | `VARCHAR(100)` | `NOT NULL` |  | 사용자 이름 |
| `role` | `VARCHAR(30)` | `NOT NULL` |  | 사용자 역할 [enum](https://github.com/jho951/User-server/blob/main/core/src/main/java/com/core/constant/UserRole.java) |
| `status` | `VARCHAR(30)` | `NOT NULL` |  | 사용자 상태 [enum](https://github.com/jho951/User-server/blob/main/api/src/main/java/com/api/user/constant/UserStatus.java) |
| `created_at` | `DATETIME` | `NOT NULL` |  | 생성 시각 |
| `updated_at` | `DATETIME` | `NOT NULL` |  | 수정 시각 |