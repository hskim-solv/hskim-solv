# 공개 프로젝트 안내

확인일: 2026-10-05 (2026-12-17 공개 범위 갱신). 공개 기본 브랜치의 README와 문서 경로를 확인한 목록입니다. 이번 정리는 각 애플리케이션의 실행이나 성능 재평가를 포함하지 않습니다.

## 추천 고정 순서

| 순서 | 저장소 | 보여주는 작업 | 상태·선정 이유 |
|---|---|---|---|
| 1 | [rfp-rag](https://github.com/hskim-solv/rfp-rag) | 원문 처리, 검색(retrieval), 근거(evidence), 서비스 구조 | 공개 코드·구조·사례 문서가 있어 시스템 전체를 설명하기 좋음 |
| 2 | [dessert-ad-studio](https://github.com/hskim-solv/dessert-ad-studio) | 생성형 AI를 이용한 사용자 작업 흐름과 한글 배너 합성 | 문서 AI와 다른 제품 구현 사례 |
| 3 | [BidMate-DocAgent](https://github.com/hskim-solv/BidMate-DocAgent) | 검색 실패·비교 질의·평가(evaluation) 설계 | RAG의 세부 선택과 근거를 설명하는 사례 |
| 4 | cs336-learning-lab (비공개) | 언어 모델 기초 학습 기록 | 준비 단계이며 아직 비공개입니다. 공개 링크·성과로 소개하지 않습니다 |

고정(pinned) 후보 선정은 문제의 명확성, 공개 근거, 전문성의 상호 보완성, 현재 기록 상태를 기준으로 했습니다. 별 수나 장식 배지는 기준으로 사용하지 않았습니다.

## 기존 활동의 위치

확인 당시 고정 항목은 `KerasKorea/KEKOxTutorial`, `hskim-solv/jax-kr`, `hskim-solv/BidMate-DocAgent`였습니다. 번역 관련 항목은 기존 활동의 맥락으로 유지할 수 있습니다. 특히 `jax-kr`는 포크(fork)이므로 개인 단독 구현으로 소개하지 않습니다. `LeetCode2023-`, `LeetHub`, README가 없는 `session`은 이번 대표 후보에서 제외했습니다. 저장소는 삭제하거나 숨기지 않습니다.

프로필 README에는 공개 저장소 3개(`rfp-rag`, `BidMate-DocAgent`, `dessert-ad-studio`)만 실었습니다. 비공개 저장소는 링크도 소개도 넣지 않습니다(ADR 0001의 "비공개 저장소의 내용을 공개 소개에 사용하지 않는다" 원칙). 실제 고정 항목 변경은 GitHub 프로필의 **Customize your pins**에서 수행해야 합니다. 확인한 공개 GraphQL API에는 프로필 저장소 고정 변경 기능이 없습니다.

## AI 교육을 보여줄 다음 자료

현재 새로 정리한 공개 작업은 시스템 구현 중심입니다. CS336의 첫 학습 노트에 비전공자용 예제, 중간 계산, 오개념, 직접 확인한 결과를 추가하면 교육 설명의 근거가 됩니다. 아직 작성하지 않은 교육 자료나 완료하지 않은 강의 학습을 실적으로 표시하지 않습니다.
