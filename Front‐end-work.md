# 돈킴이 프론트엔드 개발 위키
## 개요

돈킴이(Donkimi)는 AI 기반 피싱 탐지 플랫폼입니다.
사용자가 의심스러운 URL, 전화번호, 음성 파일, 이미지를 업로드하면
AI가 즉시 분석하여 피싱 위험도를 알려주는 서비스입니다.

---

## 기술 스택

| 분류 | 기술 |
|------|------|
| 프레임워크 | React 19 + TypeScript 5.9 |
| 빌드 도구 | Vite 8 |
| 스타일링 | Tailwind CSS 4 |
| 라우팅 | React Router v7 |
| 서버 상태 관리 | TanStack Query v5 |
| HTTP 클라이언트 | Axios |
| 폼 관리 | React Hook Form + Zod |
| 차트 | Recharts |
| 파일 업로드 | React Dropzone |
| 아이콘 | Lucide React |
| 유틸리티 | clsx, tailwind-merge |
| 린터 | ESLint + TypeScript ESLint |

---

```markdown
## 프로젝트 구조


src/
├── api/
│   ├── admin.ts          # 관리자 API
│   ├── auth.ts           # 인증 API
│   ├── chat.ts           # 챗봇 API
│   ├── client.ts         # Axios 인스턴스 (인터셉터 포함)
│   ├── dashboard.ts      # 대시보드 API
│   ├── media.ts          # 음성/이미지 분석 API
│   ├── number.ts         # 전화번호 API
│   ├── phishing.ts       # URL 분석 API
│   └── mock/             # 개발용 Mock 데이터 (8개 파일)
│       ├── admin.ts
│       ├── auth.ts
│       ├── chat.ts
│       ├── dashboard.ts
│       ├── media.ts
│       ├── number.ts
│       ├── phishing.ts
│       └── store.ts      # 신고 데이터 공유 인메모리 스토어
├── components/
│   ├── auth/
│   │   └── ProtectedRoute.tsx
│   ├── common/
│   │   └── RiskBadge.tsx
│   └── layout/
│       ├── BottomNav.tsx
│       ├── Header.tsx
│       └── MainLayout.tsx
├── contexts/
│   └── AuthContext.tsx   # 전역 로그인 상태
├── hooks/
│   └── useFeedback.ts    # AI 답변 평가 훅
├── lib/
│   ├── analysisHistory.ts  # 분석 이력 로컬 저장
│   ├── chatSessions.ts     # 채팅 세션 로컬 저장
│   └── utils.ts            # 공통 유틸 (위험 등급 설정, 세션 ID 생성)
├── pages/
│   ├── admin/
│   │   └── AdminPage.tsx
│   ├── auth/
│   │   ├── LoginPage.tsx
│   │   └── RegisterPage.tsx
│   ├── chat/
│   │   └── ChatPage.tsx
│   ├── diagnosis/
│   │   ├── components/
│   │   │   ├── DiagnosisChatInterface.tsx
│   │   │   └── RiskResultCard.tsx
│   │   ├── tabs/
│   │   │   ├── ImageTab.tsx
│   │   │   ├── PhoneTab.tsx
│   │   │   ├── UrlTab.tsx
│   │   │   └── VoiceTab.tsx
│   │   └── DiagnosisPage.tsx
│   ├── mypage/
│   │   └── MyPage.tsx
│   └── HomePage.tsx
├── types/
│   ├── api.ts            # API 요청/응답 타입
│   ├── chat.ts           # 채팅 UI 메시지 타입 (UIMessage)
│   └── dashboard.ts      # 대시보드 타입
├── assets/
│   └── logo.png
├── App.tsx
├── main.tsx
└── index.css

```




---

## 주요 기능

### 1. 홈 화면
- 서비스 소개 배너와 **신고 번호 TOP 5**가 5초마다 자동 전환되는 캐러셀 구조
- 하단 dot 인디케이터로 수동 전환 가능
- 진단 기능 바로가기 4종 제공

### 2. 진단 센터 (탭 구조)
총 4가지 진단 타입을 지원하며, 결과는 AI 챗봇 형식으로 출력됩니다.

| 탭 | 설명 |
|----|------|
| URL | 의심 URL 피싱 분석 (riskScore 기반 특정 확률 표시) |
| 전화번호 | 번호 조회 및 신고 이력 확인 |
| 음성 | 음성 파일 업로드 → 텍스트 변환 후 분석 |
| 이미지 | 캡처 이미지 업로드 → OCR 후 분석 |

- 분석 결과에 **위험 등급 배지**와 **피싱 확률** 함께 표시
- HIGH / CRITICAL 등급은 자동 신고 처리

### 3. 위험 등급 체계

| 등급 | 한글 | 피싱 확률 |
|------|------|-----------|
| SAFE | 안전 | 0~20% |
| LOW | 낮음 | 20~40% |
| MEDIUM | 중간 | 40~60% |
| HIGH | 주의 | 60~80% |
| CRITICAL | 위험 | 80~100% |

> 백엔드에서 `riskScore`(0~100 수치)를 반환 시 범위 대신 특정 수치로 자동 전환됩니다.
> 현재 전화번호/음성/이미지 탭은 `riskScore` 연동 대기 중입니다.

### 4. AI 챗봇
- 진단 결과 이후 추가 질문 가능한 채팅 인터페이스
- AI 답변마다 **도움이 됐나요? 👍 👎** 평가 버튼 제공
- 중복 평가 방지 처리

### 5. 마이페이지
- 내 대화 이력 조회 및 재진입
- 내 신고 이력 조회
- 회원 탈퇴 (비밀번호 확인 후 처리)

### 6. 관리자 페이지 (`/admin`)
- 별도 레이아웃 (메인 네비게이션 없음)
- 관리자 전용 로그인 및 토큰 분리 관리

---

## 인증 처리 방식

- 로그인 성공 시 `accessToken` → `localStorage("donkimi_user")` 저장
- 모든 API 요청 헤더에 `Authorization: Bearer {accessToken}` 자동 첨부
- 401 응답 시 자동 로그아웃 + `/login` 이동
- 관리자 토큰은 `localStorage("donkimi_admin_token")`에 별도 저장
- 보호된 라우트(`/diagnosis`, `/chat`, `/mypage`) 진입 시 미로그인이면 `/login`으로 리다이렉트 후 로그인 완료 시 원래 경로 복귀

---

## 개발 환경 설정

```env
# .env.development
VITE_USE_MOCK=true                      # Mock 모드 (백엔드 없이 개발)
VITE_API_BASE_URL=http://localhost:8080 # 백엔드 서버 주소
