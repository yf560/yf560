# iM your mate · 은행 앱에서 AI가 필요한 순간

**최종문서 4종 · PDF**

1. [금융 AI 조사보고서](https://github.com/yf560/im-bank-ai/blob/main/reports/01-financial-ai-research.pdf) · 13쪽 · [다운로드](https://raw.githubusercontent.com/yf560/im-bank-ai/main/reports/01-financial-ai-research.pdf)
2. [기획안 핵심요약](https://github.com/yf560/im-bank-ai/blob/main/reports/02-proposal-summary.pdf) · 2쪽 · [다운로드](https://raw.githubusercontent.com/yf560/im-bank-ai/main/reports/02-proposal-summary.pdf)
3. [서비스기획안](https://github.com/yf560/im-bank-ai/blob/main/reports/03-service-plan.pdf) · 12쪽 · [다운로드](https://raw.githubusercontent.com/yf560/im-bank-ai/main/reports/03-service-plan.pdf)
4. [프로토타입 구현검증보고서](https://github.com/yf560/im-bank-ai/blob/main/reports/04-prototype-verification.pdf) · 9쪽 · [다운로드](https://raw.githubusercontent.com/yf560/im-bank-ai/main/reports/04-prototype-verification.pdf)

[팀 원본 코드](https://github.com/Seongmin1223/iM_Your_Mate) · [프로젝트 홈](https://github.com/yf560/im-bank-ai)

2026년 미래내일 일경험 사업(프로젝트형) 청년 일경험 프로젝트 수행 결과물입니다. ㈜아이엠뱅크가 제안한 과제를 수행한 팀의 공개 웹 프로토타입을 바탕으로 참여자 김병조가 작성한 개인 해설입니다.

[팀 프로토타입과 실행 방법](https://github.com/Seongmin1223/iM_Your_Mate) · [김병조의 구현 기록](https://github.com/Seongmin1223/iM_Your_Mate/commits/main/?author=yf560)

## 출발점 · 버튼을 누르기 전에 막히는 순간

잔액을 확인하려는 사람은 이미 할 일을 알고 있다. 이때 대화창을 거치는 과정은 오히려 한 단계가 더 된다. 반면 “월세에서 전세로 옮겨도 될까?”라고 묻는 고객은 어떤 메뉴를 열어야 할지부터 고민한다.

팀은 이 차이에 주목했다. 익숙한 조회와 송금은 기존 화면에 두고, 여러 조건을 비교해 다음 행동을 정해야 할 때 AI가 개입하는 흐름을 제안했다. 아래 전세대출 예시는 이 원칙을 화면으로 옮긴 과정이다.

## 전세대출 상담에서 신청 준비까지

| 고객이 마주치는 질문 | 화면에서 내린 결정 | 확인할 수 있는 작업 |
| --- | --- | --- |
| 방금 말한 소득을 또 써야 하나요? | 대화에서 저장한 정보를 초안에 반영하고, 빈 항목은 직접 채우게 했다. | [기억 노트와 초안 연결](https://github.com/Seongmin1223/iM_Your_Mate/commit/a40c35f) |
| AI가 적어 둔 내용이 맞는지 어디서 보죠? | 전세대출과 예금담보대출 초안에 수정과 동의 절차를 배치했다. | [신청 전 확인 화면](https://github.com/Seongmin1223/iM_Your_Mate/commit/e30203c) |
| 초안이 완성됐으면 심사도 끝난 건가요? | AI의 준비, 공공기관 확인, 은행 심사를 서로 다른 단계로 표시했다. | [진행 단계 화면](https://github.com/Seongmin1223/iM_Your_Mate/commit/ea7ed6a) |

## 시연에서 살펴볼 장면

1. 일상 대화를 담당할 메이트를 고른다. 특정 메이트의 역할을 묻는 질문과 직접 연결을 요청하는 문장을 각각 입력해 상담 상대가 바뀌는 시점을 비교한다. [대화 전환 기준](https://github.com/Seongmin1223/iM_Your_Mate/commit/82ab025)
2. 전세대출 사전 입력 예시를 연다. 초안에서 이미 채워진 값과 본인이 입력해야 할 항목을 구분할 수 있는지 살펴본다.
3. 진행 화면을 열고 현재 단계에서 누가 어떤 일을 맡는지 확인한다.

## 다음에 확인할 가설

상담 내용을 다시 쓰는 수고를 덜면서도 잘못 입력된 값을 고객이 놓치지 않게 할 수 있을까? 같은 예시로 빈 신청서와 사전 입력된 초안을 각각 제시하고, 입력 시간과 함께 오류 발견 여부를 기록하는 방법을 제안한다. 시연 직후에는 신청이 접수됐다고 생각하는지 물어 단계 표시가 충분히 명확했는지도 확인한다.

이 검증은 후속 제안이다. 시연에는 예시 계좌와 가상 조건을 사용하며 실제 은행의 대출 접수·심사·승인이나 고객 대상 성과를 보여주지 않는다.
