# 김형섭 · Hyeongseop Kim

**LLM · RAG · Agent 시스템과 시각 생성 AI를 만드는 AI 엔지니어 겸 강사**

- **코드잇 AI 엔지니어 부트캠프 주강사** (4·9·16기, 누적 약 100명) · LLM · RAG · AI Agent · vLLM 추론 서빙 · GPU 학습 환경 · 커리큘럼 설계
- 지금은 **프리랜서**로 같은 영역의 구현과 강의 교안을 함께 만들고 있습니다.

`Python` · `LangGraph` · `RAG` · `vLLM` · `FastAPI` · `Qdrant / pgvector` · `Docker · Kubernetes` · `PyTorch`

만든 것은 근거와 함께 남깁니다. 무엇을 확인했고 무엇을 아직 주장하지 않는지 구분해서 적는 편입니다.

## 대표 프로젝트

| 프로젝트 | 만든 것 | 엔지니어링 초점 | 확인 |
|---|---|---|---|
| **[rfp-rag](https://github.com/hskim-solv/rfp-rag)** | 한국어 제안요청서(RFP) 100건의 원본 HWP/PDF를 파싱해 출처가 붙은 답을 내는 Agentic RAG 백엔드 | 섹션 인식 청킹, 벡터·BM25·하이브리드 검색 비교, LangGraph 제한 워크플로(재작성·검증·중단/재개), FastAPI 서비스, 근거 산출물 게이트 | [구조](https://github.com/hskim-solv/rfp-rag/blob/master/docs/architecture/system-architecture.md) · [사례 기록](https://github.com/hskim-solv/rfp-rag/blob/master/docs/portfolio/case-study.md) · [설계 결정 18건](https://github.com/hskim-solv/rfp-rag/tree/master/docs/adr) |
| **[BidMate-DocAgent](https://github.com/hskim-solv/BidMate-DocAgent)** | RFP 검색 실패·근거 부족·비교 질의 편향을 실패 모드로 정의하고 평가·CI로 막은 추출형 RAG | 메타데이터 우선 검색, 비교 질의 balanced top-k, 인용 고정(citation lock), ablation + PR 회귀 게이트 | [모듈 맵](https://github.com/hskim-solv/BidMate-DocAgent/blob/main/docs/architecture/module-map.md) · [실패 모드 케이스](https://github.com/hskim-solv/BidMate-DocAgent/blob/main/docs/case-studies/failure-modes.md) · [라이브 데모](https://huggingface.co/spaces/hskim-solv/bidmate-docagent) |
| **[dessert-ad-studio](https://github.com/hskim-solv/dessert-ad-studio)** | 상품 사진 한 장으로 광고 문구·이미지·한글 배너를 만드는 생성형 AI 서비스 | Streamlit 스튜디오 + FastAPI, LangGraph 승인·중단 워크플로, 결정형 한글 오버레이, pgvector, Docker/Kubernetes·Triton 배포 | [아키텍처](https://github.com/hskim-solv/dessert-ad-studio/blob/main/README.md#architecture) · [증거 색인](https://github.com/hskim-solv/dessert-ad-studio/blob/main/docs/evidence/README.md) |

## 성능과 운영 판단

- **[vLLM Serving Lab](https://github.com/hskim-solv/vllm-serving-lab)** · L4 한 장에서 동시성을 16에서 64로 올리자 출력 처리량은 약 1.5배가 됐지만 첫 토큰 지연 p95는 2.32초에서 8.45초로 늘었습니다. [측정 자료](https://github.com/hskim-solv/vllm-serving-lab/tree/main/results/table1/20261218-1048) · 조건별 1회, 완료 요청 수가 다릅니다.
- **[제조 일정 최적화 실습](https://github.com/hskim-solv/hskim-solv/tree/main/projects/production-scheduling-lab)** · 주문 순서를 바꾸면 총 지각이 6분에서 4분으로 줄지만 한 주문은 더 늦어집니다. 어느 주문이 손해를 보는지 표시하고 검토를 요청합니다. [예시 결과](https://github.com/hskim-solv/hskim-solv/blob/main/projects/production-scheduling-lab/evidence/tradeoff.json) · 단일 설비 합성 실습, 실제 ERP 연동 없음.

## 확인 가능한 이력

| 항목 | 내용 |
|---|---|
| 자격 | **SQLD** (국가공인 SQL개발자) · **NCS 확인강사** (직업능력심사평가원) |
| 저서 | **『JAX/Flax로 딥러닝 레벨업』 공저** (제이펍, 2024.09) |
| 학력 | 인천대학교 (2012.03–2018.02) |
| 멘토링 | 모두의연구소 멘토 (2022.01–2024.12) |

## 기록 원칙

- 수치에는 실행 조건과 결과 파일을 연결합니다.
- 계획, 실행한 결과, 해석을 구분합니다.
- 실패한 접근과 설계의 이유도 남깁니다.
- AI 도움을 받은 부분과 직접 확인한 부분을 구분합니다.

비공개로 진행 중인 학습·실험은 이 소개에 싣지 않습니다. 공개할 수 있게 정리가 끝난 것만 여기에 올립니다.
저장소별 역할 정리: [프로젝트 안내](docs/portfolio-map.md)
