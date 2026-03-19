## 개요

- 테이블 명: `users`
- 역할: 사용자 도메인의 기준 정보 저장
- 주요 정보: 이메일, 이름, 역할, 상태, 생성일시, 수정일시


### 테이블 구조
| 컬럼명 | 타입 예시 | NULL | 제약 조건 | 설명 |
| --- | --- | --- | --- | --- |
| `id` | `CHAR(36)` | `NOT NULL` | PK | 사용자 UUID 식별자 |
| `email` | `VARCHAR(100)` | `NOT NULL` | UNIQUE | 사용자 이메일 |
| `name` | `VARCHAR(100)` | `NOT NULL` |  | 사용자 이름 |
| `role` | `VARCHAR(30)` | `NOT NULL` |  | 사용자 역할 enum 문자열 |
| `status` | `VARCHAR(30)` | `NOT NULL` |  | 사용자 상태 enum 문자열 |
| `created_at` | `DATETIME` | `NOT NULL` |  | 생성 시각 |
| `updated_at` | `DATETIME` | `NOT NULL` |  | 수정 시각 |