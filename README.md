# Hyeongseop Kim

**AI Engineer & Instructor**

AI 시스템을 구현하고, 선택한 방법과 실험에서 확인한 점을 기록합니다.
AI 엔지니어링과 AI 교육을 연결하며, 코드·근거(evidence)·설명을 함께 남기는 작업을 지향합니다.

코드잇(Codeit) AI 엔지니어 부트캠프 주강사로 LLM·RAG·AI Agent·vLLM 추론 서빙·GPU 학습 환경 구축과 AI 커리큘럼 설계를 맡아 왔습니다. 지금은 프리랜서 AI 엔지니어·AI 강사로 같은 영역의 구현과 강의 교안 작업을 이어가고 있습니다.

## 직접 만드는 프로젝트

| 프로젝트 | 다루는 문제 | 먼저 볼 자료 |
|---|---|---|
| [rfp-rag](https://github.com/hskim-solv/rfp-rag) | 한국어 제안요청서(RFP)의 원문 파싱(parsing), 검색(retrieval), 출처를 연결하는 RAG 시스템 | [시스템 구조](https://github.com/hskim-solv/rfp-rag/blob/master/docs/architecture/system-architecture.md) · [사례 기록](https://github.com/hskim-solv/rfp-rag/blob/master/docs/portfolio/case-study.md) |
| [dessert-ad-studio](https://github.com/hskim-solv/dessert-ad-studio) | 상품 사진과 요청으로 광고 문구·이미지·한글 텍스트가 포함된 배너를 만드는 서비스 프로젝트 | [기능과 실행 방법](https://github.com/hskim-solv/dessert-ad-studio#readme) |
| [BidMate-DocAgent](https://github.com/hskim-solv/BidMate-DocAgent) | RFP 검색 실패, 근거 부족, 비교 질의 편향을 다루는 검색 증강 생성(RAG) 실험 | [문서 안내](https://github.com/hskim-solv/BidMate-DocAgent/blob/main/docs/README.md) · [설계 결정](https://github.com/hskim-solv/BidMate-DocAgent/tree/main/docs/adr) |

`rfp-rag`는 원문 처리부터 서비스 흐름까지, `BidMate-DocAgent`는 검색·근거·평가(evaluation)의 선택과 실패 사례를 살펴보는 출발점입니다. 성능과 실행 조건은 각 저장소의 기록을 기준으로 확인할 수 있습니다. 프로필은 실서비스 운영 실적이나 모든 실험의 재검증을 주장하지 않습니다.

## LLM 시스템 공개학습

[cs336-learning-lab](https://github.com/hskim-solv/cs336-learning-lab)은 Stanford CS336의 공개 자료를 바탕으로 언어 모델의 기초를 학습 구조와 실험 계획으로 정리한 공개 학습 저장소입니다. 구현과 실험 결과가 쌓이는 대로 기록을 추가할 예정입니다.

- **현재 상태:** 기록 구조와 첫 실험 계획을 정리한 단계입니다. 강의 학습·과제 구현·모델 학습 결과는 아직 기록되지 않았습니다.
- **기록 단위:** 질문 → 개념 설명 → 직접 구현 → 비교 실험 → 결과와 한계.
- **학습과 교육:** 이해한 개념을 예제와 함께 한국어로 설명하고, 설명되지 않는 부분은 미해결 질문으로 남깁니다.
- **공개 범위:** 직접 작성한 개념 노트와 독립 실험. 강의 정답 복제나 공식 과제 해설 저장소가 아닙니다.

## 기록 원칙

- 수치에는 실행 조건과 결과 파일을 연결합니다.
- 계획, 실행한 결과, 해석을 구분합니다.
- 실패한 접근과 설계의 이유도 남깁니다.
- AI 도움을 받은 부분과 직접 확인한 부분을 구분합니다.

저장소별 역할과 고정 후보는 [프로젝트 안내](docs/portfolio-map.md)에 정리했습니다.
