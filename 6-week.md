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
<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Repository (UserRepository.java)</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">JpaRepository</code>를 상속받아 기본 CRUD 기능을 자동으로 제공합니다.</p>
<div class="overflow-x-auto w-full px-2 mb-6">
메서드 | 반환 타입 | 설명
-- | -- | --
findByEmail(String email) | Optional<User> | 이메일로 유저 조회
existsByEmail(String email) | boolean | 이메일 중복 확인 (true = 존재, false = 없음)

<html>
<body>
<!--StartFragment--><h2 class="text-text-100 mt-3 -mb-1 text-[1.125rem] font-bold">Service (UserService.java)</h2>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]">비즈니스 로직을 처리합니다.</p>
<div class="overflow-x-auto w-full px-2 mb-6">
메서드 | 설명
-- | --
join(JoinRequest) | 이메일 중복 확인 → 비밀번호 암호화 → DB 저장
login(LoginRequest) | 이메일 조회 → 비밀번호 확인 → JWT 토큰 발급
getMyInfo(userId) | userId로 유저 조회 → 정보 반환
withdraw(userId, WithdrawRequest) | 비밀번호 확인 → DB에서 유저 삭제

</div><!--EndFragment-->
</body>
</html>
</div>
<h3 class="text-text-100 mt-2 -mb-1 text-base font-bold">주요 처리 흐름</h3>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>회원가입</strong></p>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">이메일 중복 확인 (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">existsByEmail</code>)</li>
<li class="whitespace-normal break-words pl-2">비밀번호 BCrypt 암호화 (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">passwordEncoder.encode</code>)</li>
<li class="whitespace-normal break-words pl-2">DB 저장 (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">userRepository.save</code>)</li>
</ol>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>로그인</strong></p>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">이메일로 유저 조회 (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">findByEmail</code>)</li>
<li class="whitespace-normal break-words pl-2">비밀번호 일치 확인 (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">passwordEncoder.matches</code>)</li>
<li class="whitespace-normal break-words pl-2">JWT accessToken 발급 (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">jwtUtil.generateToken</code>)</li>
</ol>
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><strong>회원 탈퇴</strong></p>
<ol class="[li_&amp;]:mb-0 [li_&amp;]:mt-1 [li_&amp;]:gap-1 [&amp;:not(:last-child)_ul]:pb-1 [&amp;:not(:last-child)_ol]:pb-1 list-decimal flex flex-col gap-1 pl-8 mb-3">
<li class="whitespace-normal break-words pl-2">userId로 유저 조회</li>
<li class="whitespace-normal break-words pl-2">비밀번호 확인</li>
<li class="whitespace-normal break-words pl-2">DB에서 삭제 (<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">userRepository.delete</code>)</li>
</ol>
<blockquote class="ml-2 border-l-4 border-border-300/10 pl-4 text-text-300">
<p class="font-claude-response-body break-words whitespace-normal leading-[1.7]"><code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">@Transactional</code> — DB 작업 중 오류 발생 시 자동 롤백
<code class="bg-text-200/5 border border-0.5 border-border-300 text-danger-000 whitespace-pre-wrap rounded-[0.4rem] px-1 py-px text-[0.9rem]">@Transactional(readOnly = true)</code> — 조회 전용 트랜잭션 (성능 최적화)</p></blockquote><!--EndFragment-->
</body>
</html>
