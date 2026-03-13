# 🛡️ SafeGuard AI: AI 피싱 상담 챗봇

## 📌 1. 프로젝트 개요 (Overview)
본 프로젝트는 점차 지능화되는 피싱(Phishing) 및 사이버 범죄로부터 사용자를 보호하기 위한 종합 웹 기반 보안 플랫폼입니다. 
사용자가 의심스러운 메시지, 링크, 또는 캡처 화면을 웹 서비스에 업로드하면, 파인튜닝(Fine-Tuning)된 보안 특화 AI가 실시간으로 분석하여 위험도를 측정하고 맞춤형 대처 방안을 제공합니다. 

---

## ✨ 2. 주요 기능 (Core Features)
* **💬 전문 수사관 AI 상담 챗봇**: 보안 도메인 지식과 수사관 페르소나로 파인튜닝된 AI가 사용자의 불안감을 해소하고, 실제 수사관과 상담하는 듯한 전문적인 대응책을 실시간으로 제시.
* **🔍 텍스트 및 링크 정밀 수동 진단**: 의심스러운 카카오톡 메시지나 URL을 텍스트 입력창에 붙여넣어 위험도(%) 수치화 및 분석 결과 확인.
* **📸 스크린샷 이미지 분석 (OCR)**: 스미싱 의심 문자나 메신저 화면을 캡처하여 업로드하면, 이미지 내 텍스트를 자동 추출(OCR)하여 AI가 문맥의 위험도를 즉각 진단.

---

## 💡 3. 프로젝트 독창성 (Originality)
* **[Fine-Tuning] 도메인 특화 및 진술서 자동 생성**: 수많은 피싱 사례와 실제 ECRM(사이버범죄 신고시스템) 진술서 양식을 AI에 파인튜닝하여, 피해 발생 시 대화만으로 완벽한 포맷의 경찰 제출용 피해 진술서를 자동 생성.
* **[RAG] 기반 최신 범죄 수법 실시간 학습**: 모델 재학습에 시간이 걸리는 파인튜닝의 단점을 RAG로 보완. Jsoup 등을 활용한 웹 크롤링으로 최신 보안 뉴스 및 KISA 공지사항을 실시간으로 검색하여, 신종 스미싱 수법까지 판별 및 경고.

---

## 🏗️ 4. 시스템 아키텍처 및 기술 스택
| 구분 | 기술 스택 | 주요 역할 |
| :--- | :--- | :--- |
| **Frontend** | Vue.js | 사용자 웹 UI/UX 제공, 컴포넌트 기반 SPA 구성, 비동기 API 통신 |
| **Backend** | Java, Spring Boot, Spring Data JPA | 안정적인 REST API 서버 구축, 비즈니스 로직 및 DB 트랜잭션 처리 |
| **AI / OCR** | OpenAI API (Java Client), Tess4J | 파인튜닝 모델 API 호출, 이미지 내 텍스트 추출 (Tesseract Java Wrapper) |
| **Database** | MySQL / PostgreSQL | 진단 기록, 챗봇 대화 내역, 파인튜닝 데이터셋 및 크롤링 데이터 저장 |
| **External API**| Google Safe Browsing, VirusTotal | 악성 URL 및 피싱 사이트 교차 검증 |
| **Version Control**| Git, GitHub | 소스코드 버전 관리 및 협업 |

---

## 🗓️ 5. 개발 일정 (15주 마일스톤)

### Phase 1: 기획 및 프로토타입 개발 (1~7주차) - 중간 발표 목표
| 주차 | 단계 | 핵심 목표 |
| :--- | :--- | :--- |
| **1~2주차** | 기획 및 아키텍처 설계 | 요구사항 정의, 화면 UI/UX 와이어프레임, DB 스키마 및 API 명세서 설계 |
| **3~4주차** | 백엔드 기본 API 및 DB 연동 | Spring Boot 프로젝트 세팅, Spring Data JPA 설정, 기본 진단 REST API 구현 |
| **5~6주차** | 프론트 연동 및 AI/OCR 도입 | Vue.js 기반 챗봇/진단 UI 개발, Tess4J(OCR) 연동 및 OpenAI 기본 API 호출 |
| **7주차** | **중간 점검 및 발표** | **Vue.js와 Spring Boot 간 API 통신 및 기본 AI 분석이 동작하는 프로토타입(MVP) 시연** |

### Phase 2: 기능 고도화 및 서비스 완성 (8~15주차) - 최종 마감 목표
| 주차 | 단계 | 핵심 목표 |
| :--- | :--- | :--- |
| **8~9주차** | 독창성 1: 파인튜닝 적용 | 파인튜닝된 OpenAI 모델을 Spring Boot에 연동, 진술서 자동 생성 기능 완성 |
| **10~11주차**| 독창성 2: RAG 및 크롤링 | KISA/보안 뉴스 웹 크롤러 스케줄링(Spring Batch/Quartz 등), RAG 기반 검색 연동 |
| **12~13주차**| 테스트 및 예외 처리 | 프론트엔드/백엔드 통합 테스트, Spring Security 적용 및 전역 예외 처리 |
| **14주차** | 서비스 배포 | 클라우드 환경(AWS EC2, RDS 등) 배포, 프론트엔드는 Vercel/Netlify 배포 연동 |
| **15주차** | **최종 마감 및 회고** | **GitHub Wiki 최종 문서화, 시연 영상 제작, 최종 프로젝트 발표** |

---

## 👨‍💻 6. 프로젝트 팀원 (Contributors)

## 👨‍💻 6. 프로젝트 팀원 및 역할 분담 (Contributors)

총 5인의 팀원이 프론트엔드, 백엔드, AI/데이터 파트로 역할을 세분화하여 프로젝트를 진행합니다.

| 이름 | 담당 파트 | 주요 역할 및 담당 업무 |
| :--- | :--- | :--- |
| **[팀원 1 이름]** | **Frontend Lead** | • 전체 웹 서비스 UI/UX 디자인 및 기획<br>• Vue.js 컴포넌트(Header, Footer, Main 등) 구조 설계<br>• 메인 진단 페이지, 입력창, 이미지 업로드 UI 구현 |
| **[팀원 2 이름]** | **Frontend & API** | • AI 사이버 보안 챗봇 전용 UI(실시간 채팅창) 구현<br>• Vuex 또는 Pinia를 활용한 프론트엔드 전역 상태 관리<br>• Axios 활용 백엔드 REST API 비동기 통신 연동 |
| **[팀원 3 이름]** | **Backend Core** | • Java Spring Boot 프로젝트 환경 세팅 및 아키텍처 구축<br>• 프론트엔드 연동용 RESTful API 명세서 작성 및 엔드포인트 개발<br>• Spring Security 적용 및 전역 예외 처리(Global Exception) |
| **[팀원 4 이름]** | **Backend & Infra** | • Spring Data JPA 활용 DB 스키마 및 테이블 연관관계 설계<br>• AWS(EC2, RDS) 등 클라우드 서버 인프라 구축 및 통합 배포<br>• 팀 GitHub 레포지토리 관리 및 브랜치 전략(Git Flow) 수립 |
| **[팀원 5 이름]** | **AI & Data Eng.** | • OpenAI 파인튜닝용 피싱/진술서 데이터 수집 및 전처리(JSONL)<br>• Jsoup/Python 활용 KISA 최신 보안 뉴스 웹 크롤링(RAG) 구축<br>• 백엔드 내 Tess4J(OCR) 및 AI 모델 API 연동 모듈 통합 |