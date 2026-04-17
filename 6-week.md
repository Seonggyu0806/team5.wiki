# 프론트엔드 작업 내역

---

## 1. 미사용 파일 정리
프로젝트 내 쓰레기 파일을 분석하고 삭제하여 프로젝트 구조를 정리했습니다.

---

## 2. 백엔드 연동 문서 통합
작업 중 생성된 분산된 문서 파일 5개를 최신 엔드포인트 기준으로 하나로 통합했습니다.

---

## 3. 위험 등급 한글 라벨 수정
백엔드 응답값(영문)을 사용자에게 표시하는 한글 라벨을 직관적으로 통일했습니다.

| 백엔드 등급 | 수정 전 | 수정 후 |
|---|---|---|
| SAFE | 안전 | 안전 |
| LOW | 낮음 | 낮음 |
| MEDIUM | 주의 | **중간** |
| HIGH | 위험 | **주의** |
| CRITICAL | 매우위험 | **위험** |

---

## 4. 피싱 확률 범위 재정의 및 표시 추가

### 4.1. 확률 범위 재정의
| 등급 | 수정 전 | 수정 후 |
|---|---|---|
| SAFE | 5% 미만 | **0~20%** |
| LOW | 약 20~40% | **20~40%** |
| MEDIUM | 약 40~60% | **40~60%** |
| HIGH | 약 60~80% | **60~80%** |
| CRITICAL | 80% 이상 | **80~100%** |


---

## 5. riskScore 백엔드 연동 준비
전화번호, 음성, 이미지 탭도 URL처럼 특정 수치(%)로 표시하기 위해 백엔드 연동 준비 작업을 완료했습니다.
* **수정 파일:** `src/types/api.ts`

```typescript
// 백엔드 riskScore 추가 시 자동 전환됩니다
riskScore?: number  // TODO [백엔드 연동]: riskScore(0~100) 추가 필요
```
---

## 프론트 작업 최종
[📝프론트 최종 위키](https://github.com/Seonggyu0806/team5/wiki/Front%E2%80%90end-work)

# 백엔드 작업 내역
## Repository (UserRepository.java)

`JpaRepository`를 상속받아 기본 CRUD 기능을 자동으로 제공합니다.

| 메서드 | 반환 타입 | 설명 |
|--------|-----------|------|
| `findByEmail(String email)` | Optional<User> | 이메일로 유저 조회 |
| `existsByEmail(String email)` | boolean | 이메일 중복 확인 (true = 존재, false = 없음) |

> `JpaRepository<User, Long>` — User 엔티티, PK 타입 Long

---

## Service (UserService.java)

비즈니스 로직을 처리합니다.

| 메서드 | 설명 |
|--------|------|
| `join(JoinRequest)` | 이메일 중복 확인 → 비밀번호 암호화 → DB 저장 |
| `login(LoginRequest)` | 이메일 조회 → 비밀번호 확인 → JWT 토큰 발급 |
| `getMyInfo(userId)` | userId로 유저 조회 → 정보 반환 |
| `withdraw(userId, WithdrawRequest)` | 비밀번호 확인 → DB에서 유저 삭제 |

### 주요 처리 흐름

**회원가입**
1. 이메일 중복 확인 (`existsByEmail`)
2. 비밀번호 BCrypt 암호화 (`passwordEncoder.encode`)
3. DB 저장 (`userRepository.save`)

**로그인**
1. 이메일로 유저 조회 (`findByEmail`)
2. 비밀번호 일치 확인 (`passwordEncoder.matches`)
3. JWT accessToken 발급 (`jwtUtil.generateToken`)

**회원 탈퇴**
1. userId로 유저 조회
2. 비밀번호 확인
3. DB에서 삭제 (`userRepository.delete`)

> `@Transactional` — DB 작업 중 오류 발생 시 자동 롤백

> `@Transactional(readOnly = true)` — 조회 전용 트랜잭션 (성능 최적화)

## STT(Speech to text) 기능 

보이스피싱 의심 통화 녹음 파일에서 대화 내용을 텍스트로 추출하기 위해 기능 구현

** 사용 기술 **

Naver Cloud Clova Speech Recognition API

**처리 흐름 ** 

음성 파일(.mp3, .m4a) 업로드 ➡️ 바이트 배열 변환 ➡️ Naver API 호출 ➡️ 대본 텍스트 추출

**주요 서비스 (`SttService`) 핵심 로직 **
  * `RestTemplate`을 활용하여 파일을 `APPLICATION_OCTET_STREAM` 형태로 분할 전송합니다.
  * 보이스피싱 대응에 맞춰 언어 설정을 한국어(`Kor`)로 특화하여 인식률을 높였습니다.
  * 대용량 파일 처리를 위해 `application.properties`에 `max-file-size=10MB` 설정을 추가하여 서버 입구컷 에러를 방지했습니다.



## OCR(Optical Character Recognition) 기능

문자 메시지나 가짜 은행 앱의 캡처 화면에서 텍스트 단서를 찾아내기 위해 기능 구현

** 사용 기술 **

Google Cloud Vision API

** 처리 흐름 ** 

캡처 이미지 업로드 ➡️ Base64 인코딩 ➡️ Google API 호출 ➡️ 문서 텍스트 추출

**주요 서비스 (`OcrService`) 핵심 로직 **
  * `MultipartFile`로 들어온 이미지를 구글 API가 읽을 수 있도록 `Base64` 문자열로 암호화(인코딩)하여 전송합니다.
  * 구글이 응답한 방대한 JSON 데이터 속에서, 전체 문장이 합쳐져 있는 `fullTextAnnotation` 필드의 데이터만 쏙 뽑아내어 정제된 텍스트(String)로 반환합니다.
  * 사진에 글자가 없을 경우를 대비한 방어 로직(`isEmpty()`)을 추가하여 서버 오류를 방지했습니다.