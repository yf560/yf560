# 김병조 · AI 서비스 기획

사용자가 어떤 순간에 도움을 필요로 하는지 살피고, 서비스 정책과 프로토타입으로 구체화합니다.

## [iM뱅크 · iM your mate](https://github.com/Seongmin1223/iM_Your_Mate)

**“그거 우디 담당 아니야?”라고 물으면 상담 상대가 바로 바뀌어야 할까요?**

2030 사용자를 위한 금융 대화 서비스 팀 프로토타입입니다. 일상적인 돈 관리는 사용자가 고른 메이트가 돕고, 전문 상담은 사용자가 제안을 수락할 때 이어집니다.

### 내가 구현한 대화 흐름

- **상담 전환** · 캐릭터의 역할을 묻는 질문과 실제 상담 요청을 구분해, 이름을 언급하기만 해도 담당자가 바뀌던 문제를 고쳤습니다. [변경 코드](https://github.com/Seongmin1223/iM_Your_Mate/commit/82ab025)
- **일상 금융** · 모임 비용 나누기, 커피값 아끼기, 월급 관리처럼 생활 속 표현을 인식하도록 대화 패턴을 넓혔습니다. [변경 코드](https://github.com/Seongmin1223/iM_Your_Mate/commit/7c8155d)

실제 은행 서비스와 구분되는 시연용 프로젝트로, 계좌와 금융 조건에는 예시 데이터를 사용합니다.

## 다른 대표 프로젝트

| 프로젝트 | 설계할 때 던진 질문 | 살펴보기 |
| --- | --- | --- |
| [BORAMAE](https://github.com/yf560/Borame_Demo) | 정비사가 같은 내용을 두 번 기록하지 않도록 QR과 자산 이력을 어떻게 연결할까? | [전시용 웹](https://boramae-raas-demo.graphic0930.chatgpt.site/) |
| [GRAY](https://github.com/yf560/gray-news) | 기사의 쟁점마다 서로 다른 주장을 찾고 인용이 실제 근거인지 어떻게 확인할까? | [검색과 인용 검증 코드](https://github.com/yf560/gray-news/blob/main/harness.py) · [수동 데모 GIF](https://github.com/yf560/gray-news/blob/main/docs/gray-demo.gif) |
| [PhotoNav](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp) | 원하는 사진을 먼저 고르면 촬영할 위치까지 더 쉽게 찾아갈 수 있을까? | [클릭형 데모](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/) |
| [배당나침반](https://github.com/yf560/dividend-compass) | 개인 투자자가 배당 정보를 어떻게 비교할 수 있을까? | [팀 데모](https://jyleo2k2.github.io/dividend-compass/) |

## 설계 과정 더 보기

- **업무 정책** · [BORAMAE의 정비 흐름과 자산 모델](https://github.com/yf560/Borame_Demo#readme)에서 QR을 읽은 뒤 어떤 조건에서 기록을 남기는지 설명합니다.
- **사용자 경험** · [PhotoNav 기획서](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/)에서 촬영 장소를 고르고 이동하는 과정을 따라갈 수 있습니다.
