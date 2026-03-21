새로운 UI/UX 만들기


```mermaid

sequenceDiagram
    autonumber
    actor User as 사용자
    participant App as SafeGuard AI 앱/웹
    participant AI as 파인튜닝된 분석 AI
    participant Chatbot as 상담 챗봇
    Note over User,App: 1. 진단 요청 단계
    User->>App: 데이터 입력 (URL, 번호, 이미지, 음성)
    App->>AI: 데이터 분석 요청 (OCR/STT 결과 전달)
    Note over AI,App: 2. 정밀 분석 단계
    AI-->>App: 분석 결과 전송 (피싱 확률 %, 유형 분류)
    App->>User: 결과 리포트 표시 (예: "95% 확률로 사칭 피싱입니다") 및 대화 내용 진단결과 시각적 제공
    Note over User,Chatbot: 3. 심층 상담 단계
    User->>App: "추가 질문" 슬라이드 챗형식 제공 (챗봇 창 열림)
    App->>Chatbot: 진단 결과 공유 (Context 전달)
    loop 챗봇 대화 (대화형 인터페이스)
        User->>Chatbot: "어떤 조치를 취해야 하나요?" 등 질문
        Chatbot-->>User: 맞춤형 대응 가이드 답변
    end
    Note over Chatbot,App: 4. 종료 및 기록
    Chatbot->>App: 대화 내용 저장
    App->>User: 대응 완료 및 마이페이지 기록 확인 안내

```