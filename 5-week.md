# [Donkimmi] 5주차 진행 상황 정리   
> **참여자:** 프론트엔드 및 백엔드 팀원 전체

## 1. 프론트엔드 (Front-end)
* **로고 및 UI 결정**
  * 로고에 맞는 UI로 변경 전체적인 UI형식은 모바일 중심적
 
* **API 세팅**
  * 유지보수에 맞는 API 세팅

* **로그인 구현 및 홈/진단/마이페이지 UI 구현 진행도 90%정도 진행**

## 2. 백엔드 (Back-end)
* **데이터 수집**
  * AI 기반 피싱 탐지를 위한 기초 데이터 확보
* **대화 이력 조회**
  * 사용자의 과거 대화 내역을 불러오는 API 구현 및 데이터베이스 연동
* **URL 피싱 분석**
  * 입력받은 URL의 위험도 및 피싱 여부를 분석하는 핵심 로직 구현 및 API 연동
* **분석 이력 조회**
  * 과거에 진행했던 URL 분석 결과 기록을 조회할 수 있는 기능 개발

* **👤 User 도메인**

개요

회원가입, 로그인, 로그아웃, 내 정보 조회, 회원 탈퇴 기능을 담당하는 도메인입니다.

---
**패키지 구조**

```markdown


com.phishing
├── domain/
│   └── User.java
├── controller/
│   └── UserController.java
└── dto/
└── UserDto.java

---

```

**도메인 (User.java)**

`users` 테이블과 매핑되는 JPA 엔티티입니다.

| 필드 | 타입 | 제약조건 | 설명 |
|------|------|----------|------|
| `id` | Long | PK, AUTO_INCREMENT | 사용자 고유 번호 |
| `email` | String | NOT NULL, UNIQUE | 이메일 (로그인 아이디) |
| `password` | String | NOT NULL | 비밀번호 (BCrypt 암호화 저장) |
| `nickname` | String | NOT NULL | 닉네임 |
| `createdAt` | LocalDateTime | NOT NULL | 가입 시간 (자동 설정) |

> `@PrePersist` 를 사용하여 DB 저장 직전 `createdAt` 을 자동으로 현재 시간으로 설정합니다.

---

**API 명세 (UserController.java)**

기본 경로: `/api/v1/users`

인증 방식: JWT `accessToken` (Authorization 헤더)

---

1. 회원가입

- **Method**: `POST`
- **URL**: `/api/v1/users`
- **인증 불필요**

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "비밀번호",
  "nickname": "닉네임"
}
```

**Response**
```json
{
  "success": true,
  "message": "회원가입이 완료되었습니다",
  "data": {
    "email": "user@example.com",
    "nickname": "닉네임",
    "createdAt": "2025-01-01T12:00:00"
  }
}
```

---

2. 로그인

- **Method**: `POST`
- **URL**: `/api/v1/users/login`
- **인증 불필요**

**Request Body**
```json
{
  "email": "user@example.com",
  "password": "비밀번호"
}
```

**Response**
```json
{
  "success": true,
  "message": "로그인 성공했습니다",
  "data": {
    "accessToken": "eyJhbGci...",
    "email": "user@example.com",
    "nickname": "닉네임"
  }
}
```

---

### 3. 로그아웃

- **Method**: `POST`
- **URL**: `/api/v1/users/logout`
- **인증 필요**

> JWT 방식이므로 서버에서 토큰을 삭제하지 않습니다. 클라이언트에서 토큰을 삭제하면 됩니다.

**Response**
```json
{
  "success": true,
  "message": "로그아웃 되었습니다",
  "data": null
}
```

---

### 4. 내 정보 조회

- **Method**: `GET`
- **URL**: `/api/v1/users/me`
- **인증 필요**

**Response**
```json
{
  "success": true,
  "message": "성공했습니다",
  "data": {
    "email": "user@example.com",
    "nickname": "닉네임",
    "createdAt": "2025-01-01T12:00:00"
  }
}
```

---

### 5. 회원 탈퇴

- **Method**: `DELETE`
- **URL**: `/api/v1/users/me`
- **인증 필요**

**Request Body**
```json
{
  "password": "본인확인용 비밀번호"
}
```

**Response**
```json
{
  "success": true,
  "message": "회원 탈퇴가 완료되었습니다",
  "data": null
}
```

---

**DTO 구조 (UserDto.java)**

모든 DTO는 `UserDto` 클래스 안에 `static class` 로 관리합니다.

| DTO | 용도 |
|-----|------|
| `JoinRequest` | 회원가입 요청 (email, password, nickname) |
| `JoinResponse` | 회원가입 응답 (email, nickname, createdAt) |
| `LoginRequest` | 로그인 요청 (email, password) |
| `LoginResponse` | 로그인 응답 (accessToken, email, nickname) |
| `MyInfoResponse` | 내 정보 조회 응답 (email, nickname, createdAt) |
| `WithdrawRequest` | 회원 탈퇴 요청 (password) |

---

**공통 응답 형식**

모든 API는 아래 형식으로 응답합니다.

```json
{
  "success": true,
  "message": "메시지",
  "data": { }
}
```

