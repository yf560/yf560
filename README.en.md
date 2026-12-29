[한국어](https://github.com/yf560) · **English**

# 김병조 · AI Product Planning

I design and build prototypes for financial services and field operations. I focus on the moments when people have to enter the same information twice or need to check the evidence behind a recommendation.

## [iM your mate](https://github.com/Seongmin1223/iM_Your_Mate/blob/docs/product-walkthrough/README.en.md) · Banking assistant for iM Bank

![Choose a character, open the housing loan topic and review the prefilled draft](images/mate-en.png)

Our team built a prototype for people in their twenties and thirties. My work focused on turning a conversation into a loan application draft while making it clear which decisions belong to the customer and which require bank review.

Someone applying for a rental deposit loan may have already shared their income in chat. Asking again creates extra work. A prefilled form, however, can give the impression that the bank has already approved the loan.

| Stage | What I built |
| --- | --- |
| Prepare | [Reuse income information from the conversation](https://github.com/Seongmin1223/iM_Your_Mate/commit/a40c35f) and let the customer fill in missing details. |
| Review | [Draft forms for rental deposit loans and savings-backed loans](https://github.com/Seongmin1223/iM_Your_Mate/commit/e30203c) show what the assistant can prepare and ask for consent. |
| Track | [A progress tracker](https://github.com/Seongmin1223/iM_Your_Mate/commit/ea7ed6a) separates AI preparation, public agency verification, and bank review. |

All accounts and loan terms are examples. The prototype does not submit applications or make lending decisions.

## Selected projects

### [GRAY](https://github.com/yf560/gray-news/blob/main/README.en.md) (Redesign planned) · Can we see the world through a single article?

![Article input, issue selection and expanded source notes](images/gray-en.png)

*Manually prepared article example.*

What supports the conclusion you drew from the article? What evidence do others cite? GRAY groups claims by issue and links each one to quotations and sources so readers can compare the evidence.

[Results and limitations](https://github.com/yf560/gray-news/blob/main/docs/saved-results.md) · [Interface walkthrough](https://github.com/yf560/gray-news/blob/main/docs/gray-demo.gif)

### [BORAMAE](https://github.com/yf560/Borame_Demo/blob/main/README.en.md) · Robot maintenance records

![Dashboard, robot 02 selected, scanner ready](images/boramae-en.png)

Scanning a package identifies the part. The technician confirms the replacement separately, so a manager can check the work recorded for each robot.

[Exhibition demo](https://boramae-raas-demo.graphic0930.chatgpt.site/) · [QR recognition tests](https://github.com/yf560/Borame_Demo/blob/main/tests/part-scan.test.mjs)

### [PhotoNav](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/blob/m2/README.en.md) (Redesign planned) · Turn a favorite photo into a framing guide

![Two-person outline from the Daegu Modern History Museum reference and a comparison shot](images/museum-en.png)

**“Can you take one like this?” Someone hands you a phone. Where do you stand?**

PhotoNav is designed to turn a favorite photo, such as a travel creator’s post, into an outline over the camera view. Even a first-time photographer can line up the people in the frame, adjust the distance and angle, then compare the shot with the original before trying again.

*The two-person outline and 77.9% similarity score come from one pair of AI-generated examples. The redesign will first be tested on full-body portraits of one person.*

[Interactive demo](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/) · [Product brief](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/) · [Redesign proposal (Korean)](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/blob/m2/docs/renewal.md)

### [Dividend Compass and Briefing](https://github.com/yf560/dividend-compass/blob/main/README.en.md) · iM Securities team project

![Sample portfolio, Dividend Compass and annual target slider](images/dividend-en.png)

*Sample portfolio data.*

The demo lets users set a target range for annual dividends and choose when to receive a briefing.

[Team demo](https://jyleo2k2.github.io/dividend-compass/) · [Original repository](https://github.com/jyleo2k2/dividend-compass)
