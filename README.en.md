[한국어](https://github.com/yf560) · **English**

# 김병조 · AI Product Planning

I design and build prototypes for financial services and field operations. I focus on the moments when people have to enter the same information twice or need to check the evidence behind a recommendation.

## [iM your mate](https://github.com/Seongmin1223/iM_Your_Mate/blob/docs/product-walkthrough/README.en.md) · Defining the role of AI in the iM Bank app

![Choose a character, open the housing loan topic and review the prefilled draft](images/mate-en.png)

**If my balance is already on the home screen, when do I need AI in a banking app?**

[Product design and implementation report (Korean)](https://github.com/yf560/yf560/blob/main/docs/im-your-mate.md) · Personal commentary by 김병조

*This prototype was produced as a team project in the 2026 Future Tomorrow Youth Work Experience Program (미래내일 일경험, 프로젝트형).*

“Should I switch from monthly rent to a lump-sum deposit lease?” Finding the loan menu only gets a renter so far. They still need to compare rent with loan interest and check the lease before signing.

Our team reviewed eight financial AI services in Korea and abroad alongside the existing iM Bank app. We proposed keeping familiar controls for tasks such as transfers and balance checks, and using AI to help people weigh options and prepare an application.

In the rental deposit loan flow I built, the draft reuses information from the conversation and shows where customer consent and bank review are required.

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

**“Can you take one like this?” For anyone who freezes when a friend hands them a phone.**

Even with a reference photo, it can be hard to tell how far to step back or how much background to include. PhotoNav turns the people in that photo into outlines over the camera view. Line up your friend’s face and feet, take the shot, then compare it with the original before trying again.

*The two-person outline and 77.9% similarity score come from one pair of AI-generated examples. The redesign will first be tested on full-body portraits of one person.*

[Interactive demo](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/prototype/) · [Product brief](https://yf560.github.io/NaverAiAgent_Photo-navigation-mvp/) · [Redesign proposal (Korean)](https://github.com/yf560/NaverAiAgent_Photo-navigation-mvp/blob/m2/docs/renewal.md)

### [Dividend Compass and Briefing](https://github.com/yf560/dividend-compass/blob/main/README.en.md) · iM Securities team project

![Sample portfolio, Dividend Compass and annual target slider](images/dividend-en.png)

**“If I want this year’s dividends to pay for a trip, how far am I from my goal?”**

Dividend Compass shows estimated income from current holdings. Set a target range to match a travel budget, such as KRW 1 million to 1.5 million. In Briefing, choose a time to catch up on market news, such as the morning commute.

*Sample portfolio data.*

[Team demo](https://jyleo2k2.github.io/dividend-compass/) · [Original repository](https://github.com/jyleo2k2/dividend-compass)
