# 장르별 글쓰기 가이드 색인

**语言 / Language / 언어：** [中文](./README.md) | [English](./README.en.md) | 한국어 (현재)

이 디렉터리는 글쓰기 장르와 목표 독자에 따라 독립된 **실행 가능한 작문 매뉴얼**로 나뉘어 있다. 모든 문서는 외부 배경지식에 의존하지 않고 평이하고 모호함 없는 언어로 작성되어, 저자 본인이나 참고서를 읽지 않은 AI도 그대로 따라 초고 작성, 수정 및 점검을 수행할 수 있다.

## 1. 목적에 맞는 문서 선택법

| 문서 | 적용 대상 | 목표 독자 | 핵심 작성 목표 |
| :--- | :--- | :--- | :--- |
| [../WRITING_GUIDE.ko.md](../WRITING_GUIDE.ko.md) | **공학 / 수치 기법 / IEEE 논문** | 분야 심사자, 학술 동료 | 제한된 쪽수 안에서 엄밀한 근거로 동료 설득: 방법 유효성, 결론 정확성, 데이터 재현성 |
| [WRITING_GUIDE_SOCIAL_SCIENCE.ko.md](./WRITING_GUIDE_SOCIAL_SCIENCE.ko.md) | **사회과학 논문 (양적 실증 / 질적 연구 / 순수 이론·종설)** | 사회과학 저널 편집자 및 심사자 | 긴 분량 안에서 개념 명확화, 학술 대화 구축, 가설 검증 또는 새 모델 도출 및 수정 대응 |
| [WRITING_GUIDE_TECHNICAL_REPORT.ko.md](./WRITING_GUIDE_TECHNICAL_REPORT.ko.md) | **기술 보고서 / 공학 백서 / 실험·디버깅 회고** | 연구개발팀, 프로젝트 책임자, 검수자, 후임 엔지니어 | 결론 최전방 배치, 매개변수 완전 재현, 실패 시도와 경계의 정직한 기록, 건너뛰며 읽기(발췌 독서) 최적화 |
| [WRITING_GUIDE_TEXTBOOK_AND_CHAPTERS.ko.md](./WRITING_GUIDE_TEXTBOOK_AND_CHAPTERS.ko.md) | **교재 / 강의안 / 입문 튜토리얼 / 단행본 및 학술 서적 장** | 학생, 타 분야 입문자, 독학 독자 | 기초부터 이해 계단 구축, 사례와 계산 예제로 추상 원리 해설 및 혼동 개념 구별 |
| [WRITING_GUIDE_GRANTS_AND_CAREER.ko.md](./WRITING_GUIDE_GRANTS_AND_CAREER.ko.md) | **연구비 제안서 / 연구 계획서 / 학술 커버 레터** | 타 전공 심사위원, 프로그램 담당자, 채용·승진 위원회 | 소집단 전문용어 제거, 연구 가치, 개인 연구 정체성, 대안 위험 계획 및 장기 산출 역량 설득 |
| [SOFT_ROBOTICS_10_PAPERS_SENTENCE_DISSECTION.ko.md](./SOFT_ROBOTICS_10_PAPERS_SENTENCE_DISSECTION.ko.md) | ***Soft Robotics* 논문 10편 문장 단위 해부 및 작문 패턴 매뉴얼** | *Soft Robotics* 투고 저자 및 검수 AI | 게재된 *Soft Robotics* 논문 10편의 문장 순서 공식, 시제 규칙 및 영문 구문 템플릿 24선 해부 |
| [../Pollock_2021_Storytelling_Reading_Guide.ko.md](../Pollock_2021_Storytelling_Reading_Guide.ko.md) | **원전 참고 매뉴얼 (Pollock 2021 전권 정리)** | 원서 출처와 영문 예문을 확인하려는 독자 | 원서 1–14장의 쪽수 색인, 이론 출처 및 공저 관리 세칙 보존 |

## 2. 빠른 판단: 언제 어떤 장르를 쓰는가?

1. **학술 저널에 투고·출판하려는 경우**: 핵심은 “하나의 명확한 문제를 중심으로 가장 탄탄한 논리와 근거로 심사자를 설득하는 것”이므로 핵심 질문과 무관한 곁가지 실험은 반드시 삭제해야 한다. 공학·방법론 분야는 [../WRITING_GUIDE.ko.md](../WRITING_GUIDE.ko.md), 사회과학·이론 분야는 [WRITING_GUIDE_SOCIAL_SCIENCE.ko.md](./WRITING_GUIDE_SOCIAL_SCIENCE.ko.md)를 본다.
2. **팀 인수인계, 프로젝트 검수, 벤치마크 아카이빙 또는 디버깅 기록인 경우**: 핵심은 “반년 뒤 다른 사람이 이 문서만 보고 당신에게 묻지 않고 결과를 재현하며 위험을 이해하고 시행착오를 피하는 것”이다. 이때는 논문처럼 실패 시도를 지우거나 서스펜스를 위해 결론을 뒤에 숨기면 안 되며, [WRITING_GUIDE_TECHNICAL_REPORT.ko.md](./WRITING_GUIDE_TECHNICAL_REPORT.ko.md)를 본다.
3. **기초가 없는 사람에게 지식이나 도구를 가르치려는 경우**: 핵심은 “추상 개념을 직관적 예시, 수치 계산 예제, 혼동 개념 대조표로 풀어내는 것”이며, 여러 위치에서 각도를 바꾸어 반복 복습해도 되고 논문처럼 기초 전제를 건너뛸 수 없다. [WRITING_GUIDE_TEXTBOOK_AND_CHAPTERS.ko.md](./WRITING_GUIDE_TEXTBOOK_AND_CHAPTERS.ko.md)를 본다.
4. **연구비, 교수직 또는 승진 심사에 지원하는 경우**: 핵심은 “세부 전공이 다른 심사자가 몇 분 안에 왜 당신에게 투자하거나 채용해야 하는지 이해하게 만드는 것”이므로 [WRITING_GUIDE_GRANTS_AND_CAREER.ko.md](./WRITING_GUIDE_GRANTS_AND_CAREER.ko.md)를 본다.
