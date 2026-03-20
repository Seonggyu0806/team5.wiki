# 돈킴이: 시스템 아키텍처 및 프로젝트 명세

본 문서는 **돈킴이** 웹 서비스의 전체적인 기능 기획, 시스템 동작 흐름, 데이터 규격 및 통합 폴더 구조를 정의합니다.

## 1.  서비스 개요 및 확장 기능 (Core & Advanced Features)

돈킴이는 단순한 피싱 검사를 넘어, 파인튜닝된 AI 기반의 정밀 진단과 챗봇 상담을 결합한 통합 피싱 방지 플랫폼입니다.

###  기본 메뉴 구조
| 홈 화면 (Depth 1) | 세부 기능 (Depth 2) | 메인 콘텐츠 영역 |
| :--- | :--- | :--- |
| **진단 및 조회 센터** | URL 피싱 분석<br>전화번호 조회<br>음성 녹음 검사 | - 선택한 기능의 입력 폼, 결과 및 안내 문구 표시<br>- OCR 기능으로 이미지 제출<br>- STT 기능으로 음성 검사 |
| **필터링 관리** | 의심 전화번호 차단 | - 전화/링크 차단 권장 내역<br>- 권장 차단 내역 관리 |
| **마이 페이지** | 내 정보<br>분석 이력 조회<br>대화 이력 조회 | - 사용자 정보 보기<br>- AI 대화 내역 보기<br>- 조회 내역 보기 |

---

## 2. 프로젝트 및 요구사항 정의서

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
  SafeGuardAI(🪙🛡️ 돈킴이 프로젝트<br/>지능형 웹 기반 올인원 피싱 대응 플랫폼)

  %% 2. Requirements & Purpose (from image_1.png)
  subgraph Project_Rationale [프로젝트 선정 이유 및 목적]
    direction LR
    Goal1[점차 고도화되는 피싱위협] --> Value1[사용자를 보호하기 위해 기획된 지능형 웹 기반 플랫폼]
    Goal2[통합형 방어 체계 부재] --> Value2[진단, 원인 분석, 사후 대처 통합 솔루션]
    Goal3[사용자 맞춤형 정보 제공] --> Value3[ 파인튜닝된 AI 기반의 정밀 진단과 대화형 챗봇 상담을 결합하여 비전문가도 쉽게 피싱에 대응]
  end
  Project_Rationale -.-> 돈킴이

  %% 3. Main Menu Structure (Depth 1) (from image_2.png)
  SafeGuardAI ===> Menu1(🏠 홈 화면)
  SafeGuardAI ===> Menu2(🔍 진단 및 조회 센터)
  SafeGuardAI ===> Menu3(🛑 필터링 관리)
  SafeGuardAI ===> Menu4(👤 마이 페이지)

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

  %% Formatting and Styling Assignments
  class SafeGuardAI root;
  class Goal1,Goal2,Goal3 goal;
  class Value1,Value2,Value3 value;
  class Menu1,Menu2,Menu3,Menu4 menu;
  class Sub1,Sub2,Sub3,Sub4,Sub5,Sub6,Sub7,Sub8 func;
  class Sub1_C,Sub3_C,Sub4_C,Sub5_C,Sub6_C,Sub7_C,Sub8_C content;

```



## 2.  핵심 서비스 흐름 (Sequence Diagram)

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
  SafeGuardAI(🪙🛡️ 돈킴이 프로젝트<br/>지능형 웹 기반 올인원 피싱 대응 플랫폼)

  %% 2. Requirements & Purpose (from image_1.png)
  subgraph Project_Rationale [프로젝트 선정 이유 및 목적]
    direction LR
    Goal1[점차 고도화되는 피싱위협] --> Value1[사용자를 보호하기 위해 기획된 지능형 웹 기반 플랫폼]
    Goal2[통합형 방어 체계 부재] --> Value2[진단, 원인 분석, 사후 대처 통합 솔루션]
    Goal3[사용자 맞춤형 정보 제공] --> Value3[ 파인튜닝된 AI 기반의 정밀 진단과 대화형 챗봇 상담을 결합하여 비전문가도 쉽게 피싱에 대응]
  end
  Project_Rationale -.-> SafeGuardAI

  %% 3. Main Menu Structure (Depth 1) (from image_2.png)
  SafeGuardAI ===> Menu1(🏠 홈 화면)
  SafeGuardAI ===> Menu2(🔍 진단 및 조회 센터)
  SafeGuardAI ===> Menu3(🛑 필터링 관리)
  SafeGuardAI ===> Menu4(👤 마이 페이지)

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

  %% Formatting and Styling Assignments
  class SafeGuardAI root;
  class Goal1,Goal2,Goal3 goal;
  class Value1,Value2,Value3 value;
  class Menu1,Menu2,Menu3,Menu4 menu;
  class Sub1,Sub2,Sub3,Sub4,Sub5,Sub6,Sub7,Sub8 func;
  class Sub1_C,Sub3_C,Sub4_C,Sub5_C,Sub6_C,Sub7_C,Sub8_C content;
```


##  ER 다이어그램 (ERD)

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
```
