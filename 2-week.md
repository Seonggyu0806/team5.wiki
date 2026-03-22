# 돈킴이: 시스템 아키텍처 및 프로젝트 명세

본 문서는 **돈킴이** 웹 서비스의 전체적인 기능 기획, 시스템 동작 흐름, 데이터 규격 및 통합 폴더 구조를 정의합니다.

## 1.  서비스 개요 및 확장 기능 (Core & Advanced Features)

돈킴이는 단순한 피싱 검사를 넘어, 파인튜닝된 AI 기반의 정밀 진단과 챗봇 상담을 결합한 통합 피싱 방지 플랫폼입니다.

###  기본 메뉴 구조
| 홈 화면 (Depth 1) | 세부 기능 (Depth 2) | 메인 콘텐츠 영역 |
| :--- | :--- | :--- |
| **진단 및 조회 센터** | URL 피싱 분석<br>전화번호 조회<br>음성 녹음 검사 | - 선택한 기능의 입력 폼, 결과 및 안내 문구 표시<br>- OCR 기능으로 이미지 제출<br>- STT 기능으로 음성 검사 |
| **대시보드** | 진단 통계 및 트렌드 확인 | - 진단 타입별 통계<br>- 위험도 분포<br>- 최근 7일 트렌드 |
| **필터링 관리** | 의심 전화번호 차단 | - 전화/링크 차단 권장 내역<br>- 권장 차단 내역 관리 |
| **마이 페이지** | 내 정보<br>분석 이력 조회<br>대화 이력 조회 | - 사용자 정보 보기<br>- AI 대화 내역 보기<br>- 조회 내역 보기 |

---

## 2.  프로젝트 기획 및 요구사항 정의서  (Sequence Diagram)

파인튜닝된 AI의 정밀 분석 결과를 바탕으로, 끊김 없는 대화형 상담을 제공하는 핵심 아키텍처입니다.

```mermaid
graph TD
  %% Style Definitions
  classDef root fill:#2c3e50,stroke:#2c3e50,color:white,font-weight:bold,rx:10,ry:10;
  classDef goal fill:#e7f1ff,stroke:#0056b3,color:#0056b3,rx:5,ry:5;
  classDef value fill:#d4edda,stroke:#155724,color:#155724,rx:5,ry:5;
  classDef menu fill:#f8f9fa,stroke:#343a40,color:#343a40,font-weight:bold,rx:5,ry:5;
  classDef func fill:#fff,stroke:#adb5bd,color:#495057,rx:2,ry:2,stroke-dasharray: 5 5;
  classDef content fill:#fff,stroke:#dee2e6,color:#6c757d,rx:2,ry:2;

  %% 1. Root: Project Definition
  돈킴이(🪙🛡️ 돈킴이 프로젝트<br/>지능형 웹 기반 올인원 피싱 대응 플랫폼)

  %% 2. Requirements & Purpose (from image_1.png)
  subgraph Project_Rationale [프로젝트 선정 이유 및 목적]
    direction LR
    Goal1[점차 고도화되는 피싱위협] --> Value1[사용자를 보호하기 위해 기획된 지능형 웹 기반 플랫폼]
    Goal2[통합형 방어 체계 부재] --> Value2[진단, 원인 분석, 사후 대처 통합 솔루션]
    Goal3[사용자 맞춤형 정보 제공] --> Value3[ 파인튜닝된 AI 기반의 정밀 진단과 대화형 챗봇 상담을 결합하여 비전문가도 쉽게 피싱에 대응]
  end
  Project_Rationale -.-> 돈킴이

  %% 3. Main Menu Structure (Depth 1) (from image_2.png)
  돈킴이 ===> Menu1(📊 대시보드)
  돈킴이 ===> Menu2(🔍 진단 및 조회 센터)
  돈킴이 ===> Menu3(🛑 필터링 관리)
  돈킴이 ===> Menu4(👤 마이 페이지)

  %% 4. Detailed Functions (Depth 2) & Content Areas (from image_2.png)
  
  %% Diagnosis Center Details (이미지/음성 분리)
  subgraph DiagnosticsCenter [진단 및 조회 센터]
    Menu2 --> Sub1[🔗 URL 피싱 분석]
    Menu2 --> Sub2[📱 전화번호 조회]
    Menu2 --> Sub3[🖼️ 이미지 피싱 분석] 
    Menu2 --> Sub4[🎙️ 음성 녹음 검사]

    Sub1 --> Sub1_C[선택 기능 입력 폼, 결과 및 안내 문구 표시]
    Sub2 --> Sub1_C
    Sub3 --> Sub3_C[OCR 기능으로 이미지 제출 및 진단]
    Sub4 --> Sub4_C[STT 기능으로 음성 검사 및 진단]
  end

  %% Filtering Management Details
  subgraph FilteringMgmt [필터링 관리]
    Menu3 --> Sub5[🚫 의심 전화번호 차단]
    Sub5 --> Sub5_C[전화/링크 차단 권장 내역 및 관리]
  end

  %% My Page Details
  subgraph MyPage [마이 페이지]
    Menu4 --> Sub6[ℹ️ 내 정보]
    Menu4 --> Sub7[📜 분석 이력 조회]
    Menu4 --> Sub8[💬 대화 이력 조회]

    Sub6 --> Sub6_C[사용자 정보 보기]
    Sub7 --> Sub7_C[조회 내역 보기]
    Sub8 --> Sub8_C[AI 대화 내역 보기]
  end

%% Dashboard Details
  subgraph Dashboard [대시보드]
    Menu1 --> Sub9[📊진단 타입별 통계]
    Menu1 --> Sub10[⭕위험도 분포]
    Menu1 --> Sub11[📈최근 7일간 트렌드]

    Sub9 --> Sub9_C[피싱 유형 확인]
    Sub10 --> Sub10_C[피싱 위험도 확인]
    Sub11 --> Sub11_C[일자별 피싱 건수 확인]
  end

  %% Formatting and Styling Assignments
  class 돈킴이 root;
  class Goal1,Goal2,Goal3 goal;
  class Value1,Value2,Value3 value;
  class Menu1,Menu2,Menu3,Menu4 menu;
  class Sub1,Sub2,Sub3,Sub4,Sub5,Sub6,Sub7,Sub8,Sub9,Sub10,Sub11 func;
  class Sub1_C,Sub3_C,Sub4_C,Sub5_C,Sub6_C,Sub7_C,Sub8_C,Sub9_C,Sub10_C,Sub11_C content;
```
## 3.  핵심 서비스 흐름 (Sequence Diagram)

```mermaid
sequenceDiagram
    autonumber
    actor User as 사용자
    participant App as 돈킴이 앱/웹
    participant AI as 파인튜닝된 분석 AI
    Note over User,App: 1. 진단 요청 단계
    User->>App: 데이터 입력 (URL, 번호, 이미지, 음성)
    App->>AI: 데이터 분석 요청 (OCR/STT 결과 전달)
    Note over AI,App: 2. 정밀 분석 단계
    AI-->>App: 분석 결과 전송 (피싱 확률 %, 유형 분류)
    App->>User: 결과 리포트 표시 (예: "검사결과 높음" 사칭 피싱입니다") 및 대화 내용 진단결과 챗형식으로 제공
    Note over User,AI: 3. 심층 상담 단계
    User->>App: "추가 질문" 슬라이드 챗형식 제공 (챗봇 창 열림)
    App->>AI: 진단 결과 공유 (Context 전달)
    loop 챗봇 대화 (대화형 인터페이스)
        User->>AI: "어떤 조치를 취해야 하나요?" 등 질문
        AI-->>User: 맞춤형 대응 가이드 답변
    end
    Note over AI,App: 4. 종료 및 기록
    AI->>App: 대화 내용 저장
    App->>User: 대응 완료 및 마이페이지 기록 확인 안내
```
##  ER 다이어그램 (ERD)

```mermaid
erDiagram
    USERS {
        INT user_id PK "사용자 고유 번호"
        VARCHAR username "사용자 이름/닉네임"
        VARCHAR email "이메일 (아이디)"
        VARCHAR password_hash "암호화된 비밀번호"
        TIMESTAMP created_at "가입일시"
    }
    
    DIAGNOSES {
        INT diagnosis_id PK "진단 고유 번호"
        INT user_id FK "요청한 사용자 ID"
        ENUM input_type "URL, PHONE, IMAGE, VOICE"
        TEXT input_data "분석할 원본 데이터"
        ENUM status "PENDING, ANALYZING, COMPLETED"
        DECIMAL phishing_probability "피싱 확률"
        VARCHAR phishing_type "피싱 유형"
        TIMESTAMP created_at "진단 요청일시"
    }
    
    CHAT_SESSIONS {
        INT session_id PK "채팅방 고유 번호"
        INT user_id FK "참여 사용자 ID"
        INT diagnosis_id FK "연결된 진단 ID"
        TIMESTAMP created_at "채팅방 생성일시"
    }
    
    CHAT_MESSAGES {
        INT message_id PK "메시지 고유 번호"
        INT session_id FK "속한 채팅방 ID"
        ENUM sender_type "USER, SYSTEM, CHATBOT"
        TEXT message_content "메시지 내용"
        TIMESTAMP sent_at "메시지 전송일시"
    }
    
    BLOCK_LISTS {
        INT block_id PK "차단 내역 고유 번호"
        INT user_id FK "사용자 ID"
        VARCHAR blocked_value "차단한 번호/URL"
        TEXT block_reason "차단 사유 및 메모"
        TIMESTAMP created_at "차단 설정일시"
    }

    %% 테이블 간의 관계(Relationships) 정의
    USERS ||--o{ DIAGNOSES : "요청 (1:N)"
    USERS ||--o{ CHAT_SESSIONS : "참여 (1:N)"
    USERS ||--o{ BLOCK_LISTS : "관리 (1:N)"
    DIAGNOSES ||--|| CHAT_SESSIONS : "진단-채팅 연결 (1:1)"
    CHAT_SESSIONS ||--o{ CHAT_MESSAGES : "메시지 포함 (1:N)"
```
