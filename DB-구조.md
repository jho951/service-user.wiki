### [`BaseEntity`](https://github.com/jho951/User-server/blob/main/domain/src/main/java/com/domain/entity/BaseEntity.java)을 상속하여 구성합니다.

**`id`**
  - `@GeneratedValue(strategy = GenerationType.UUID)`
  - `UUID` 타입 기본키

**`createdAt`**
  - `@CreatedDate`
  - `nullable = false`
  - `updatable = false`

**`updatedAt`**
  - `@LastModifiedDate`
  - `nullable = false`

## `users` 테이블
### 역할
사용자(user) 도메인의 기준 정보 저장

### 구조
| 컬럼명 | 타입 예시 | NULL | 제약 조건 | 설명 |
| --- | --- | --- | --- | --- |
| `user_id` | `CHAR(36)` | `NOT NULL` | PK | 사용자 UUID 식별자 |
| `email` | `VARCHAR(100)` | `NOT NULL` | UNIQUE | 사용자 이메일 |
| `role` | `VARCHAR(30)` | `NOT NULL` |  | [사용자 역할](https://github.com/jho951/User-server/blob/main/domain/src/main/java/com/domain/constant/UserRole.java) |
| `status` | `VARCHAR(30)` | `NOT NULL` |  | [사용자 상태](https://github.com/jho951/User-server/blob/main/app/src/main/java/com/app/user/constant/UserStatus.java) |
| `created_at` | `DATETIME` | `NOT NULL` |  | 생성 시각 |
| `updated_at` | `DATETIME` | `NOT NULL` |  | 수정 시각 |


### [`role`](https://github.com/jho951/User-server/blob/main/domain/src/main/java/com/domain/constant/UserRole.java)
- `authority` 문자열은 내부 권한 체크용으로 애플리케이션 내부에서 사용됩니다.
- DB에는 enum name 기준으로 저장하여 `ADMIN` 같은 형태로 저장됩니다.

**종류**
- `SUPER_ADMIN`: 시스템 전체 관리자. 모든 유저 관리, 결제 수단 관리, 시스템 설정
- `ADMIN`: 워크스페이스(조직) 관리자. 멤버 초대/강퇴, 워크스페이스 설정 변경
- `USER`: 일반 사용자. 개인 페이지 생성 및 협업 참여
- `GUEST`: 외부 협업자. 초대받은 특정 페이지에만 접근 가능

### [`status`](https://github.com/jho951/User-server/blob/main/app/src/main/java/com/app/user/constant/UserStatus.java) 

- `ACTIVE` 같은 enum 이름은 API와 애플리케이션 내부에서 사용됩니다.
- DB에는 [`converter`](https://github.com/jho951/User-server/blob/main/app/src/main/java/com/app/user/converter/UserStatusConverter.java)를 통해 `A`, `P`, `S`, `D` 코드만 저장된다.

**종류**
- `ACTIVE`: 정상. DB 저장 코드(`A`)
- `PENDING`: 승인대기. DB 저장 코드(`A`)
- `SUSPENDED`정지. DB 저장 코드(`S`)
- `DELETED`탈퇴. DB 저장 코드(`D`)

**참고**
 - [`status`](https://github.com/jho951/User-server/blob/main/app/src/main/java/com/app/user/constant/UserStatus.java)를 DB에서는 저장 포맷을 단순화하고 고정시켜 크기를 줄입니다. 
 - [`role`](https://github.com/jho951/User-server/blob/main/domain/src/main/java/com/domain/constant/UserRole.java)은 조회/운영 시 사람이 직접 읽는 일이 많아 자체로 저장하여 유지보수성을 높힙니다.

### [`Entity`](https://github.com/jho951/User-server/blob/main/app/src/main/java/com/app/user/entity/User.java)맵핑

**`email`**
  - `nullable = false`
  - `unique = true`
  - `length = 191`

**`role`**
  - `@Enumerated(EnumType.STRING)`
  - `nullable = false`
  - `length = 20`

**`status`**
  - `@Convert(UserStatusConverter.class)`
  - `nullable = false`
  - `length = 1`

### DDL

```sql
CREATE TABLE users (
    user_id CHAR(36) NOT NULL,
    email VARCHAR(191) NOT NULL,
    role VARCHAR(20) NOT NULL,
    status CHAR(1) NOT NULL,
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT uk_users_email UNIQUE (email)
);
```


## `user_social_accounts` 테이블

### 역할
사용자의 소셜 로그인 연동 정보 저장

### 구조
| 컬럼명 | 타입 예시 | NULL | 제약 조건 | 설명 |
| --- | --- | --- | --- | --- |
| `user_social_id` | `CHAR(36)` | `NOT NULL` | PK | 소셜 연동 UUID 식별자 |
| `user_id` | `CHAR(36)` | `NOT NULL` | FK | 연결된 사용자 ID |
| `social_type` | `CHAR(3)` | `NOT NULL` |  | [소셜 제공자 코드](https://github.com/jho951/User-server/blob/main/app/src/main/java/com/app/constant/UserSocial.java)  |
| `provider_id` | `VARCHAR(150)` | `NOT NULL` |  | 소셜에서 제공하는 사용자 식별값 |
| `created_at` | `DATETIME` | `NOT NULL` |  | 생성 시각 |
| `updated_at` | `DATETIME` | `NOT NULL` |  | 수정 시각 |

### [`social_type`](https://github.com/jho951/User-server/blob/main/app/src/main/java/com/app/constant/UserSocial.java) 

- `ACTIVE` 같은 enum 이름은 API와 애플리케이션 내부에서 사용됩니다.
- DB에는 [`converter`](https://github.com/jho951/User-server/blob/main/app/src/main/java/com/app/user/converter/UserSocialTypeConverter.java)를 통해 `DEF`, `GGL`, `KKO`, `GHB` 코드만 저장된다.

**종류**
- `DEFAULT`: 일반 가입. DB 저장 코드(`DEF`)
- `GOOGLE`: 구글. DB 저장 코드(`GGL`)
- `KAKAO`: 카카오. DB 저장 코드(`KKO`)
- `GITHUB`: 깃허브. DB 저장 코드(`GHB`)

### [`Entity`](https://github.com/jho951/User-server/blob/main/app/src/main/java/com/api/user/entity/UserSocial.java) 맵핑

**`socialType`**
- `@Enumerated(EnumType.STRING)`
- `nullable = false`
- `length = 30`

**`providerId`**
- `nullable = false`
- `length = 30`

**`user`**
- `@ManyToOne(fetch = FetchType.LAZY, optional = false)`
- `@JoinColumn(name = "user_id")`
- `nullable = false`

### 제약 조건

**`uk_user_social_provider_key (social_type, provider_id)`**
- 복합 유니크 제약 조건을 통해 같은 소셜 제공자 안에서 같은 외부 계정은 한 번만 연결하게 합니다.
- 사용자 A가 Google 로그인으로 가입 후 나중에 사용자 B가 또 같은 Google 계정으로 가입 또는 연동 시도할 때 복합 유니크가 아니면 하나의 계정이 내부 사용자 2명에 연결된 상태가 될 수 있습니다.

**Foreign Key**
- `user_social_accounts.user_id -> users.id`
- 한 소셜 계정 연동 정보는 반드시 하나의 사용자에 속합니다.

### [`BaseEntity`](/Users/jhons/Downloads/BE/User-server/domain/src/main/java/com/core/entity/BaseEntity.java)에서 상속

**`id`**
- `@GeneratedValue(strategy = GenerationType.UUID)`
- `UUID` 타입 기본키

**`createdAt`**
- `@CreatedDate`
- `nullable = false`
- `updatable = false`

**`updatedAt`**
- `@LastModifiedDate`
- `nullable = false`

### DDL

```sql
CREATE TABLE user_social_accounts (
    id CHAR(36) NOT NULL,
    social_type CHAR(3) NOT NULL,
    provider_id VARCHAR(150) NOT NULL,
    user_id CHAR(36) NOT NULL,
    created_at DATETIME NOT NULL,
    updated_at DATETIME NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT uk_user_social_provider_key UNIQUE (social_type, provider_id),
    CONSTRAINT fk_user_social_accounts_user FOREIGN KEY (user_id) REFERENCES users(id)
);
```

