# 🛡️ SafeGuard AI: 시스템 아키텍처 및 프로젝트 명세

본 문서는 **SafeGuard AI** 웹 서비스의 전체적인 기능 기획, 시스템 동작 흐름, 데이터 규격 및 통합 폴더 구조를 정의합니다.

## 1. 💡 서비스 개요 및 확장 기능 (Core & Advanced Features)

SafeGuard AI는 단순한 피싱 검사를 넘어, 파인튜닝된 AI 기반의 정밀 진단과 챗봇 상담을 결합한 통합 피싱 방지 플랫폼입니다.

### 📌 기본 메뉴 구조
| 홈 화면 (Depth 1) | 세부 기능 (Depth 2) | 메인 콘텐츠 영역 |
| :--- | :--- | :--- |
| **📁 진단 및 조회 센터** | URL 피싱 분석<br>전화번호 조회<br>음성 녹음 검사 | - 선택한 기능의 입력 폼, 결과 및 안내 문구 표시<br>- OCR 기능으로 이미지 제출<br>- STT 기능으로 음성 검사 |
| **🚨 필터링 관리** | 의심 전화번호 차단 | - 전화/링크 차단 권장 내역<br>- 권장 차단 내역 관리 |
| **👤 마이 페이지** | 내 정보<br>분석 이력 조회<br>대화 이력 조회 | - 사용자 정보 보기<br>- AI 대화 내역 보기<br>- 조회 내역 보기 |

---

## 2. 🔄 핵심 서비스 흐름 (Sequence Diagram)

파인튜닝된 AI의 정밀 분석 결과를 바탕으로, 끊김 없는 대화형 상담을 제공하는 핵심 아키텍처입니다.

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant App as SafeGuard AI 앱/웹
    participant AI as 파인튜닝된 분석 AI
    participant Chatbot as 상담 챗봇

    Note over User, App: 1. 진단 요청 단계
    User->>App: 데이터 입력 (URL, 번호, 이미지, 음성)
    App->>AI: 데이터 분석 요청 (OCR/STT 결과 전달)
    
    Note over AI, App: 2. 정밀 분석 단계
    AI-->>App: 분석 결과 전송 (피싱 확률 %, 유형 분류)
    App->>User: 결과 리포트 표시 (예: "95% 확률로 사칭 피싱입니다")

    Note over User, Chatbot: 3. 심층 상담 단계
    User->>App: "추가 질문하기" 버튼 클릭 (챗봇 창 열림)
    App->>Chatbot: 진단 결과 공유 (Context 전달)
    
    loop 챗봇 대화 (대화형 인터페이스)
        User->>Chatbot: "어떤 조치를 취해야 하나요?" 등 질문
        Chatbot-->>User: 맞춤형 대응 가이드 답변
    end

    Note over Chatbot, App: 4. 종료 및 기록
    Chatbot->>App: 대화 내용 저장
    App->>User: 대응 완료 및 마이페이지 기록 확인 안내
```

# 🗄️ SafeGuard AI 데이터베이스 스키마

본 문서는 SafeGuard AI 서비스의 데이터베이스 테이블 구조 및 관계(Relationships)를 정의합니다.

## 📊 ER 다이어그램 (ERD)

```mermaid
erDiagram
    MEMBER ||--o{ DIAGNOSIS_RECORD : "has"
    MEMBER ||--o{ BLOCK_LIST : "manages"
    MEMBER ||--o{ CHAT_SESSION : "participates"
    DIAGNOSIS_RECORD ||--|| CHAT_SESSION : "leads to"
    CHAT_SESSION ||--o{ CHAT_MESSAGE : "contains"

    MEMBER {
        bigint member_id PK "사용자 고유 식별자"
        varchar email UK "로그인 ID (이메일)"
        varchar password "암호화된 비밀번호"
        varchar name "사용자 이름"
        datetime created_at "가입일시"
    }

    DIAGNOSIS_RECORD {
        bigint record_id PK "진단 기록 고유 ID"
        bigint member_id FK "진단 요청자"
        varchar input_type "URL, PHONE, IMAGE_OCR, VOICE_STT"
        text input_data "입력된 원본 데이터 또는 추출된 텍스트"
        decimal probability "피싱 확률 (%)"
        varchar phishing_type "AI가 분류한 피싱 유형"
        text reason "피싱 판단 근거"
        datetime created_at "진단 일시"
    }

    CHAT_SESSION {
        bigint session_id PK "대화방 고유 ID"
        bigint record_id FK, UK "어떤 진단에 대한 상담인지 (1:1)"
        bigint member_id FK "대화 참여자"
        datetime started_at "상담 시작 일시"
    }

    CHAT_MESSAGE {
        bigint message_id PK "메시지 고유 ID"
        bigint session_id FK "속한 대화방 ID"
        varchar sender "발신자 구분 (USER / AI)"
        text content "실제 대화 내용"
        datetime created_at "메시지 전송 시간"
    }

    BLOCK_LIST {
        bigint block_id PK "차단 기록 고유 ID"
        bigint member_id FK "차단 설정한 사용자"
        varchar block_type "차단 유형 (PHONE / URL)"
        varchar block_value "차단된 번호나 링크 값"
        datetime created_at "차단 등록 일시"
    }



