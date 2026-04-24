# 백앤드 작업 내역

## 하이브리드 AI 판별 엔진 (STT / OCR / OpenAI)

단순한 텍스트 기반 URL 분석을 넘어, 음성 및 이미지 데이터에서 단서를 추출하고 AI가 문맥을 분석해 피싱 여부를 판별하는 **멀티모달 파이프라인**을 구축했습니다.

### Service (AI & 멀티미디어 분석 로직)

외부 클라우드 API 연동 및 하이브리드 비즈니스 로직을 처리합니다.

| 서비스 클래스 | 핵심 메서드 | 사용 기술 | 설명 |
|---|---|---|---|
| **`SttService`** | `transcribeAudio` | **Naver Clova STT** | 음성 파일(.mp3, .m4a)을 분할 전송하여 한국어 대본 텍스트 추출 |
| **`OcrService`** | `extractTextFromImage` | **Google Vision API** | 캡처 이미지를 Base64로 인코딩 후 전송하여 텍스트만 정제 및 추출 |
| **`OpenAiService`** | `analyzePhishing` | **OpenAI API** | 프롬프트 엔지니어링을 통해 스미싱/가스라이팅 문맥 및 위험도 분석 |
| **`VoiceAnalysisService`** | `analyzeVoice` | STT + OpenAI | Naver STT 추출 대본 ➡️ OpenAI 파이프라인 연결 및 최종 결과 반환 |
| **`ImageAnalysisService`** | `analyzeImage` | OCR + OpenAI | Google Vision 추출 텍스트 ➡️ OpenAI 파이프라인 연결 및 최종 결과 반환 |

> **💡 아키텍처 설계 포인트 (Hybrid Pipeline):** > 무거운 파일 분석을 OpenAI에 전담시키지 않고, **텍스트 추출(빠르고 저렴한 Naver/Google)**과 **문맥 판별(똑똑한 OpenAI)** 역할을 분리하여 서버 성능, 처리 속도, 비용을 모두 최적화했습니다.


[team5.pptx](https://github.com/user-attachments/files/27038442/team5.pptx)



