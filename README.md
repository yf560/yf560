**한국어** · [English](https://github.com/yf560/yf560/blob/main/README.en.md)

# 김병조 · AI 서비스 기획

금융과 현장 업무를 다루는 서비스를 기획하고 직접 구현합니다. 사용자가 같은 정보를 다시 입력하는 지점, 결정을 내리기 전에 근거를 확인해야 하는 지점에 관심이 있습니다.

## [iM your mate](https://github.com/Seongmin1223/iM_Your_Mate) · iM뱅크 금융 상담 프로토타입

2030 고객이 일상적인 대화에서 시작해 대출 신청을 준비하는 팀 프로젝트입니다. 제가 맡은 핵심 과제는 **상담에서 나온 정보를 신청서에 활용하면서, 사용자가 직접 확인할 내용과 은행이 판단할 일을 구분하는 것**이었습니다.

![메이트 선택부터 전세대출 초안 확인까지](images/mate-ko.png)

전세대출을 준비하는 고객은 대화에서 이미 소득을 알려줬더라도 신청서를 열면 같은 내용을 다시 적어야 할 수 있습니다. 반대로 AI가 채운 신청서를 보고 심사까지 끝났다고 오해할 수도 있습니다. 이 두 문제를 다음과 같이 화면에 반영했습니다.

| 단계 | 구현한 내용 |
| --- | --- |
| 신청 준비 | [대화에서 기억한 소득 정보를 초안에 반영하고](https://github.com/Seongmin1223/iM_Your_Mate/commit/a40c35f), 빈 항목은 사용자가 선택해 채우도록 했습니다. |
| 확인과 동의 | [전세대출과 예금담보대출 초안](https://github.com/Seongmin1223/iM_Your_Mate/commit/e30203c)에 동의 절차를 넣고 AI가 준비할 수 있는 범위를 표시했습니다. |
| 진행 상황 | [단계별 진행 화면](https://github.com/Seongmin1223/iM_Your_Mate/commit/ea7ed6a)에서 AI의 서류 준비, 공공기관을 통한 확인, 은행 심사를 구분했습니다. |

계좌와 대출 조건은 시연용 예시이며 실제 신청이나 심사는 진행되지 않습니다.

## 프로젝트별 설계와 검증

![GRAY 기사 분석 예시, PhotoNav 촬영 지점, 배당나침반 자산 화면](images/work-ko.png)

*모바일 시연 화면입니다. GRAY는 수동 작성 예시이며 배당나침반은 가상 자산 데이터를 사용합니다.*

### [GRAY](https://github.com/yf560/gray-news) · 같은 사건을 두고 왜 기사마다 말이 다를까?
기사의 쟁점마다 입장별로 자료를 검색하고, AI가 제시한 인용문을 수집한 문서와 대조합니다. 완료된 분석 4건에서 인용 17개가 모두 저장 문서와 일치했습니다. 그중 6개는 검색 요약에서 찾은 문장이어서 기사 원문과 맥락을 별도로 확인해야 합니다.

[실행 기록과 한계](https://github.com/yf560/gray-news/blob/main/docs/saved-results.md) · [화면 시연용 예시](https://github.com/yf560/gray-news/blob/main/docs/gray-demo.gif)

### [BORAMAE](https://github.com/yf560/Borame_Demo) · 로봇 정비 이력 관리

![QR과 일련번호 대조 후 정비 완료를 확정하고 로봇별 이력 조회](images/ops-ko.png)

현장 작업자가 포장 QR을 읽는 시점과 실제 부품 교체를 마치는 시점을 분리했습니다. 작업자가 부품을 확인하고 정비를 완료하면 관리자가 해당 로봇의 이력에서 작업을 찾을 수 있습니다.

[전시용 웹](https://boramae-raas-demo.graphic0930.chatgpt.site/) · [QR 판별 테스트](https://github.com/yf560/Borame_Demo/blob/main/tests/part-scan.test.mjs)

### [PhotoNav](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp) (리뉴얼 예정) · 사진으로 정하는 목적지
같은 명소에서도 원하는 구도에 따라 서야 할 위치가 달라집니다. 예시 사진과 촬영 시간대를 먼저 고른 뒤 해당 촬영 지점으로 이동하는 과정을 설계했습니다.

[클릭형 데모](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/) · [기획서](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/)

### [배당나침반 · 쓱브리프](https://github.com/yf560/dividend-compass) · iM증권 팀 프로젝트
연간 목표 배당금 범위를 정하는 화면과 원하는 시간대에 브리핑을 받도록 설정하는 화면을 한 데모에서 살펴볼 수 있습니다.

[팀 데모](https://jyleo2k2.github.io/dividend-compass/) · [원본 저장소](https://github.com/jyleo2k2/dividend-compass)
