<img align="right" width="128" height="128" src="./naon-together.gif" alt="게임하는 나온이에서 AI와 함께하는 나온이로 바뀌는 모습" />

# Haein Lee · IL LABS

**AX Engineer · Backend & Workflow Automation**

구매·입고·정산 데이터를 연결해 금액이 어긋난 이유를 찾고, AI가 업무를 처리할 때 사람이 다시 확인해야 할 지점을 설계합니다.

[업무 도구 5개 체험하기](https://il-labs.pages.dev/#work) · [프로젝트 이력](https://hibi89.github.io/backend.html#history) · [IL LABS Motion · 영상·디자인](https://il-labs-motion.pages.dev/) · [배지 9개](#badges) · [작업 문의](https://hibi89.github.io/backend.html#contact) · [English](#english)

<br clear="right" />

## 100개를 주문하고 100개를 청구받았는데, 왜 12만 원이 더 나왔을까?

60개와 40개로 나눠 받은 뒤 5개를 반품했습니다. 실제로 남은 수량은 95개입니다. 개당 24,000원이니 청구서와 **120,000원** 차이가 납니다.

[정산 검증 데모](https://il-labs.pages.dev/purchase/)에서 차액의 근거가 된 전표를 따라가 보세요. 같은 전표가 두 번 들어오면 계산을 멈추고 확인할 행을 표시합니다.

### IL LABS에서 직접 해볼 수 있는 일

가입 없이 예시 데이터로 시작할 수 있습니다.

| 업무 | 이렇게 해보세요 |
| --- | --- |
| [사내 규정 검색 · RuleLens](https://il-labs.pages.dev/knowledge/) | ‘재택’을 검색하고 11월판과 12월판의 허용 횟수를 비교해 보세요. |
| [AI 실행 통제](https://il-labs.pages.dev/control/) | 승인 후 수량을 바꾸거나 응답이 끊겼을 때 장부를 확인해 보세요. |
| [채널별 경영 보고](https://il-labs.pages.dev/report/) | 매출과 환불이 순매출에 미친 영향을 나눠 보고 CSV로 내려받으세요. |
| [현장 음성 접수](https://il-labs.pages.dev/voice/) | “12개 말고 15개”처럼 수량을 정정하면 어떤 항목이 확인 대상으로 남는지 살펴보세요. |

## 코드로 보는 세 가지 사례

**[Second Count](https://github.com/hibi89/second-count-voice) · 통화 중 말을 정정하면 이전 동의는 어떻게 될까?**  
“24개가 더 왔어요”라는 말을 “같은 상자를 두 번 스캔했어요”로 정정하면 이전 제안을 취소합니다. 최신 제안을 다시 확인해야 검토 요청이 생성됩니다. Twilio ConversationRelay와 Node.js로 만든 모의 통화 시제품입니다.

**[HAE TrustFlow for Jira](https://devpost.com/software/hae-trustflow) · 승인 다음 날 테스트가 실패했다면?**  
Atlassian Codegeist 2026 개인 출품작입니다. Jira 이슈 두 개를 연결한 모의 실험에서 테스트 결과 하나를 바꾸자 검토 항목 22개 중 11개만 다시 확인할 대상으로 표시됐습니다. [84초 시연](https://www.youtube.com/watch?v=qrVIldPMJK8) · [제출 코드](https://github.com/hibi89/Atlassian_Codegeist2026/tree/143fe71ac32dd8bc2a4c2a42e9621fe13d952d6e)

**[n8n Reliability Lab](https://github.com/hibi89/self-hosted-n8n-reliability-lab) · 같은 주문이 두 번 도착하면?**  
PostgreSQL에 요청 ID를 먼저 기록해 중복 실행을 막습니다. 입력 누락과 외부 API 오류도 로컬에서 재현했습니다.

<details>
<summary>데이터 분석, 미디어 도구와 개발 방식</summary>

- [공백상권](https://github.com/hibi89/gongbaek-sanggwon) — 주소 주변의 점포 분포를 247개 업종별로 비교해 PDF와 엑셀 보고서를 만듭니다.
- [AutoML Studio · TRI 504 · Count Once](https://hibi89.github.io/backend.html#history) — 머신러닝 보고 자동화, 진로 탐색, 물류 검증 프로젝트를 소개합니다.
- HIBI Voice와 HIBI Reference — 한국어 더빙이 원래 영상 구간을 넘는 곳을 찾고, 참고할 장면을 구간별로 관리합니다.
- [AI Code Checker](https://github.com/hibi89/ai-code-checker) — 소스 코드를 외부로 보내지 않고 Python 코드를 점검하는 로컬 도구
- [Proofline](https://github.com/hibi89/hibi89-paypal-ai-hackathon) — 첫 의뢰를 받으려는 프리랜서가 작업 능력을 보여주는 마켓플레이스 시제품
- [Hackathon Command Center](https://github.com/hibi89/hackathon-command-center-2026) — 여러 프로젝트의 요구사항, 변경 이력과 테스트 근거를 관리하는 작업 공간

문제를 정의하고 설계와 테스트 기준을 정합니다. 구현과 디버깅, 시각 자료 제작에는 ChatGPT와 Codex를 활용하고, 실제 실행 결과를 확인해 다음 버전에 반영합니다.

</details>

## Badges

<a href="https://www.holopin.io/userbadge/cmy4l7ilx0001l208ro1msjiv"><img align="left" width="88" height="88" src="https://raw.githubusercontent.com/diagrid-labs/advent-of-workflow-leaderboard/71b2ba93a8a38e8823a445c2f9f4258d1711c089/diagrid-advent-of-workflow-2026-small.png" alt="Diagrid Advent of Workflow 2026 · Holopin · 12/12" /></a>

**Diagrid · Advent of Workflow 2026**  
Python과 Dapr로 워크플로 12개를 구현해 [모든 과제를 통과했습니다](https://github.com/diagrid-labs/advent-of-workflow-leaderboard#standings).

[마지막 과제 코드](https://github.com/hibi89/advent-of-workflow/tree/main/challenge-12) · [운영자 리뷰](https://github.com/diagrid-labs/advent-of-workflow-leaderboard/issues/131#issuecomment-8096034494) · [Holopin 발급 기록](https://github.com/diagrid-labs/advent-of-workflow-leaderboard/issues/131#issuecomment-8096035259)

<br clear="left" />

<details>
<summary>Kaggle 배지 4개와 Devpost 업적 4개 보기</summary>

### Kaggle

<p>
  <a href="https://www.kaggle.com/progression/badges"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2Fb05e17f63f2eead904a1f04d05bb51a6%2FBadge.svg?generation=1727458564383731&amp;alt=media" width="48" height="48" alt="Kaggle · Competitor" title="Kaggle · Competitor" /></a>
  <a href="https://www.kaggle.com/progression/badges"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2F09e1f99bdf3222934ad7769409ec3f6d%2FBadge-26.svg?generation=1727468059623106&amp;alt=media" width="48" height="48" alt="Kaggle · Python Coder" title="Kaggle · Python Coder" /></a>
  <a href="https://www.kaggle.com/progression/badges"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2F1e4546d427340e1495b9ee02261e2dc6%2FBadge-34.svg?generation=1727468126171650&amp;alt=media" width="48" height="48" alt="Kaggle · Code Uploader" title="Kaggle · Code Uploader" /></a>
  <a href="https://www.kaggle.com/progression/badges"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F10489106%2F8235ef48b7e37d36d6e081d112f303de%2FBadge-62.svg?generation=1758039755687969&amp;alt=media" width="48" height="48" alt="Kaggle Community Member" title="Kaggle Community Member" /></a>
</p>

**Competitor** · **Python Coder** · **Code Uploader** · **Kaggle Community Member**  
대회 제출, Python 노트북 작성과 업로드, 커뮤니티 참여로 받은 배지입니다.

[배지별 획득 조건](https://www.kaggle.com/progression/badges) · [CITYFIT 노트북](https://github.com/hibi89/Kaggle-GovTech-Match-AI-Hackathon-2026-2027/blob/main/CITYFIT.ipynb) · [Same Spot 노트북](https://github.com/hibi89/PetFinder.my-AI-Fur-Good-2026-2027/blob/main/Same-Spot.ipynb)

### Devpost

<p>
  <a href="https://devpost.com/godls5898"><img src="https://d112y698adiu2z.cloudfront.net/photos/production/achievement_photos/000/905/552/datas/c1387e1971cd2d0e67200d956b460c07_large_silver.png" width="48" height="48" alt="Devpost · X Hackathons – Level 3 (Silver)" title="Devpost · X Hackathons – Level 3 (Silver)" /></a>
  <a href="https://devpost.com/godls5898"><img src="https://d112y698adiu2z.cloudfront.net/photos/production/achievement_photos/001/087/222/datas/2a2cd5de90e8e74016c5e23d387b74e0_large.png" width="48" height="48" alt="Devpost · Generalist" title="Devpost · Generalist" /></a>
  <a href="https://devpost.com/godls5898"><img src="https://d112y698adiu2z.cloudfront.net/photos/production/achievement_photos/000/905/551/datas/ceffdfce970ff3dfa4435ebc5fc7f33a_large.png" width="48" height="48" alt="Devpost · First online hackathon" title="Devpost · First online hackathon" /></a>
  <a href="https://devpost.com/godls5898"><img src="https://d112y698adiu2z.cloudfront.net/photos/production/achievement_photos/001/087/220/datas/d431f7b4f3a71b2b35881ea755e24613_large.png" width="48" height="48" alt="Devpost · Welcome to Devpost" title="Devpost · Welcome to Devpost" /></a>
</p>

**X Hackathons – Level 3 (Silver)** · **Generalist** · **First online hackathon** · **Welcome to Devpost**  
Silver는 여러 해커톤에 각각 다른 프로젝트를 제출해 받은 활동 등급입니다.

[Devpost 출품작 보기](https://devpost.com/godls5898)

</details>

## English

I build tools for purchasing, reporting, and approval workflows. In the [IL LABS demos](https://il-labs.pages.dev/en/), you can trace a ₩120,000 invoice discrepancy back to five returned units or compare two versions of a company policy.

[Second Count](https://github.com/hibi89/second-count-voice) explores what happens when a caller corrects a quantity mid-conversation. [HAE TrustFlow](https://devpost.com/software/hae-trustflow) shows which Jira reviews need another look after a test result changes. [Watch the 84-second demo](https://www.youtube.com/watch?v=qrVIldPMJK8).

[IL LABS Motion](https://il-labs-motion.pages.dev/) · [Project history](https://hibi89.github.io/backend.html?lang=en#history) · [Badges](#badges) · [Get in touch](https://hibi89.github.io/backend.html?lang=en#contact)
