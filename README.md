**한국어** · [English](https://github.com/yf560/yf560/blob/main/README.en.md)

# 김병조 · AI 서비스 기획

금융과 현장 업무를 다루는 서비스를 기획하고 직접 구현합니다. 사용자가 같은 정보를 다시 입력하는 지점, 결정을 내리기 전에 근거를 확인해야 하는 지점에 관심이 있습니다.

## [iM your mate](https://github.com/Seongmin1223/iM_Your_Mate) · iM뱅크 인앱 AI 발전 방향 도출

![똑디 선배를 선택하고 전세대출 상담을 열어 사전 입력된 항목을 확인하는 화면](images/mate-ko.png)

**잔액은 앱을 열면 바로 보이는데, 은행 AI는 언제 필요할까?**

[기획·구현 보고서 읽기](https://github.com/yf560/yf560/blob/main/docs/im-your-mate.md) · 김병조 개인 해설

*2026년 미래내일 일경험 사업(프로젝트형)의 청년 일경험 프로젝트 수행 결과물입니다.*

“월세에서 전세로 옮겨도 될까?”라는 고민은 대출 메뉴를 찾는 것만으로 풀리지 않습니다. 매달 내는 월세와 대출 이자를 비교하고, 계약 전에 확인할 사항도 챙겨야 합니다.

iM뱅크 일경험 팀은 국내외 금융 AI 서비스 8개와 iM뱅크 앱의 이용 흐름을 비교했습니다. 조회·송금처럼 고객이 할 일을 이미 아는 경우에는 익숙한 버튼을 유지하고, 여러 조건을 따져야 할 때는 AI가 상담부터 신청 준비까지 이어서 돕는 방안을 제안했습니다.

제가 구현한 전세대출 시나리오에서는 상담 내용을 신청서 초안에 이어 쓰되, 고객의 동의와 은행의 심사가 필요한 지점을 화면에 구분했습니다.

| 단계 | 구현한 내용 |
| --- | --- |
| 신청 준비 | [대화에서 기억한 소득 정보를 초안에 반영하고](https://github.com/Seongmin1223/iM_Your_Mate/commit/a40c35f), 빈 항목은 사용자가 선택해 채우도록 했습니다. |
| 확인과 동의 | [전세대출과 예금담보대출 초안](https://github.com/Seongmin1223/iM_Your_Mate/commit/e30203c)에 동의 절차를 넣고 AI가 준비할 수 있는 범위를 표시했습니다. |
| 진행 상황 | [단계별 진행 화면](https://github.com/Seongmin1223/iM_Your_Mate/commit/ea7ed6a)에서 AI의 서류 준비, 공공기관을 통한 확인, 은행 심사를 구분했습니다. |

계좌와 대출 조건은 시연용 예시이며 실제 신청이나 심사는 진행되지 않습니다.

## 프로젝트별 설계와 검증

### [GRAY](https://github.com/yf560/gray-news) (리뉴얼 예정) · 기사 한 편으로 세상을 봐도 될까?

![기사 입력, 쟁점 선택, 자료 정리에서 근거와 원문 링크 확인](images/gray-ko.png)

*수동으로 작성한 기사 분석 예시입니다.*

기사를 읽고 내린 결론을 어떤 근거가 뒷받침하는지, 다른 입장에서는 무엇을 근거로 드는지 비교할 수 있습니다. GRAY는 쟁점별로 자료를 찾아 각 주장에 인용문과 출처를 연결합니다.

[실행 기록과 한계](https://github.com/yf560/gray-news/blob/main/docs/saved-results.md) · [화면 시연용 예시](https://github.com/yf560/gray-news/blob/main/docs/gray-demo.gif)

### [BORAMAE](https://github.com/yf560/Borame_Demo) · 로봇 정비 이력 관리

![대시보드에서 정비가 필요한 2호기를 선택하고 QR 스캔을 준비하는 과정](images/boramae-ko.png)

현장 작업자가 포장 QR을 읽는 시점과 실제 부품 교체를 마치는 시점을 분리했습니다. 작업자가 부품을 확인하고 정비를 완료하면 관리자가 해당 로봇의 이력에서 작업을 찾을 수 있습니다.

[전시용 웹](https://boramae-raas-demo.graphic0930.chatgpt.site/) · [QR 판별 테스트](https://github.com/yf560/Borame_Demo/blob/main/tests/part-scan.test.mjs)

### [PhotoNav](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp) (리뉴얼 예정) · 마음에 드는 사진을 촬영 가이드로

![대구근대역사관 예시 사진에서 추출한 두 사람의 윤곽과 비교 사진](images/museum-ko.png)

**“나도 이렇게 찍어 줘”라는 부탁이 제일 어려운 사람을 위해.**

친구가 보여준 사진을 보고도 몇 걸음 물러서야 할지, 화면에 배경을 얼마나 담아야 할지 감이 안 올 때가 있습니다. PhotoNav는 그 사진에서 인물의 윤곽을 따서 카메라 화면에 겹쳐 보여줍니다. 친구의 얼굴과 발끝을 가이드에 맞춰 찍고, 원본과 비교해 다음 컷에서 바꿀 점을 찾을 수 있습니다.

*두 사람의 윤곽과 77.9%는 기존 실험의 AI 예시 사진 한 쌍을 비교한 결과입니다. 리뉴얼 첫 검증은 1인 전신 촬영부터 시작합니다.*

[클릭형 데모](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/) · [기획서](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/) · [리뉴얼 기획안](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/blob/m2/docs/renewal.md)

### [배당나침반 · 쓱브리프](https://github.com/yf560/dividend-compass) · iM증권 팀 프로젝트

![내 자산, 배당나침반, 두 손잡이로 연간 목표 범위를 정하는 화면](images/dividend-ko.png)

**“올해 배당금으로 여행 경비를 모으려면, 지금 얼마나 부족할까?”**

배당나침반에서 보유 자산의 예상 배당금을 확인하고, 여행 예산에 맞춰 연간 목표를 100만~150만 원처럼 범위로 정합니다. 쓱브리프에서는 출근길처럼 투자 소식을 확인하기 편한 시간에 맞춰 브리핑 알림을 설정할 수 있습니다.

*시연용 가상 자산입니다.*

[팀 데모](https://jyleo2k2.github.io/dividend-compass/) · [원본 저장소](https://github.com/jyleo2k2/dividend-compass)
