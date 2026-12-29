[한국어](https://github.com/yf560) · **English**

# 김병조 · AI Product Planning

I design and build prototypes for financial services and field operations. I focus on the moments when people have to enter the same information twice or need to check the evidence behind a recommendation.

## [iM your mate](https://github.com/Seongmin1223/iM_Your_Mate/blob/docs/product-walkthrough/README.en.md) · Banking assistant for iM Bank

Our team built a prototype for people in their twenties and thirties. My work focused on turning a conversation into a loan application draft while making it clear which decisions belong to the customer and which require bank review.

![Choose a financial assistant, select a topic, and review a draft loan application](images/mate-en.png)

Someone applying for a rental deposit loan may have already shared their income in chat. Asking again creates extra work. A prefilled form, however, can give the impression that the bank has already approved the loan.

| Stage | What I built |
| --- | --- |
| Prepare | [Reuse income information from the conversation](https://github.com/Seongmin1223/iM_Your_Mate/commit/a40c35f) and let the customer fill in missing details. |
| Review | [Draft forms for rental deposit loans and savings-backed loans](https://github.com/Seongmin1223/iM_Your_Mate/commit/e30203c) show what the assistant can prepare and ask for consent. |
| Track | [A progress tracker](https://github.com/Seongmin1223/iM_Your_Mate/commit/ea7ed6a) separates AI preparation, public agency verification, and bank review. |

All accounts and loan terms are examples. The prototype does not submit applications or make lending decisions.

## Selected projects

![GRAY article review, PhotoNav shooting location, and Dividend Compass dashboard](images/work-en.png)

*Mobile demo screens. GRAY shows a manually written example. Dividend Compass uses sample financial data.*

### [GRAY](https://github.com/yf560/gray-news/blob/main/README.en.md) · Why do news outlets tell different stories about the same event?

The system searches for sources for each position and checks quotations against the collected text. Across four completed runs, all 17 quotations matched stored text. Six matched search summaries, so the wording and context still need to be checked against the original articles.

[Results and limitations](https://github.com/yf560/gray-news/blob/main/docs/saved-results.md) · [Interface walkthrough](https://github.com/yf560/gray-news/blob/main/docs/gray-demo.gif)

### [BORAMAE](https://github.com/yf560/Borame_Demo/blob/main/README.en.md) · Robot maintenance records

![Identify the part, confirm the replacement, and check the robot’s service log](images/ops-en.png)

Scanning a package identifies the part. The technician confirms the replacement separately, so a manager can check the work recorded for each robot.

[Exhibition demo](https://boramae-raas-demo.graphic0930.chatgpt.site/) · [QR recognition tests](https://github.com/yf560/Borame_Demo/blob/main/tests/part-scan.test.mjs)

### [PhotoNav](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/blob/m2/README.en.md) (Redesign planned) · Directions to a camera position

A landmark can look very different from opposite sides of a park. I designed a flow that starts with a reference photo and a suggested time of day, then guides the photographer to the spot where the picture was taken.

[Interactive demo](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/) · [Product brief](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/)

### [Dividend Compass and Briefing](https://github.com/yf560/dividend-compass/blob/main/README.en.md) · iM Securities team project

The demo lets users set a target range for annual dividends and choose when to receive a briefing.

[Team demo](https://jyleo2k2.github.io/dividend-compass/) · [Original repository](https://github.com/jyleo2k2/dividend-compass)
