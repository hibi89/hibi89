<img align="right" width="128" height="128" src="./naon-together.gif" alt="게임하는 나온이에서 AI와 함께하는 나온이로 바뀌는 모습" />

# Haein Lee · IL LABS

**AI Systems Architecture · Agent Reliability & Evaluation**  
Busan, South Korea (UTC+9) · Open to engineering roles and freelance projects worldwide

I design and test workflows for AI agents. I study what happens when a tool times out, two agents disagree, or a human changes an instruction after approval.

[**Try Count Once**](https://hibi89.github.io/Cognizant-Open-Agentic-Web-2027/) · [Watch the demo · 1:52](https://youtu.be/EFlXSDw2gDw) · [Contact](https://il-labs.pages.dev/en/#contact) · [LinkedIn](https://www.linkedin.com/in/haein-lee-68ab97456/) · [한국어](#한국어) · [Badges](#badges)

<br clear="right" />

## Count Once · Would you sign for 100 laptops?

<a href="https://hibi89.github.io/Cognizant-Open-Agentic-Web-2027/"><img align="right" width="116" height="116" src="./open-agentic-web-challenge-participant-badge.png" alt="Open Agentic Web Challenge participant · Try Count Once" /></a>

Move laptop **035** from supplier A to B on the working copy. The total stays at 100. Every serial appears once. The receiving clerk still needs to know whose paperwork changed.

| Component | Decision |
| --- | --- |
| Reviewer | Routes the question to the auditor. A local classifier chooses which check runs first. Both checks always run. |
| Auditor | Compares serial ranges and verifies each supplier’s signed report. A count-only policy can disagree without releasing the hold. |
| Receiving clerk | Reviews drafts for A and B. If only B’s signature is from another order, only B gets a draft. Nothing is sent automatically. |

**Test result** · On 25 synthetic orders with two edits each, counting missed all 50 changes. Signature checks flagged all 50 and passed the 25 unchanged originals. Physical delivery still requires inspection.

[Replay 035](https://hibi89.github.io/Cognizant-Open-Agentic-Web-2027/receipt.html#v1/PO-1004/move/-1) · [Inspect the agent network](https://hibi89.github.io/Cognizant-Open-Agentic-Web-2027/lens.html) · [Source](https://github.com/hibi89/Cognizant-Open-Agentic-Web-2027/tree/work/january/web) · [Devpost](https://devpost.com/software/count-once-hr4be1)

## Reliability experiments

| Failure | Design decision | Evidence |
| --- | --- | --- |
| **[TRACEBACK](https://github.com/hibi89/SOVIA-TRACEBACK)** · The supplier saved an order but the reply timed out. | Compare a changed retry key, the original key and a lookup before retrying. | Three Sentry traces show **152 / 76 / 76** units recorded for 76 approved. [Watch](https://youtu.be/VZV_Mg52H0k) · [Experiment](https://dev.to/yewfcjqxomln/134-tokens-two-tool-calls-twice-the-order-2fe2) |
| **[LOWTIDE](https://github.com/hibi89/virtax-holiday-hackathon-2026-2027)** · A teammate protected a network after cleanup review. | Identify networks by full ID and recheck the entire plan before deleting anything. | The stale plan removed **0** networks. A fresh review removed one and kept two in the isolated lab. [Watch](https://youtu.be/AcK0cbGqd2g) |
| **[SMAX](https://github.com/hibi89/SMAX/blob/cdefd717bdfe0aecd674828c38818fc497927d39/docs/autonomy/orders/VERIFY.md)** · A local reconciliation job stopped on record eight. | Save progress in batches and separate processing from review. | Restart processed **9** remaining records. All 14 were accounted for. A repeat scan processed **0**. [Test log · KO](https://github.com/hibi89/SMAX/blob/cdefd717bdfe0aecd674828c38818fc497927d39/docs/autonomy/orders/VERIFY.md) |
| **[TWIN](https://github.com/hibi89/SOVIA-TWIN)** · A shipping rule reduced a refund by ₩3,000. | Compare three rules on isolated Fly Sprites copies and leave adoption to the owner. | Short refunds fell from **26 to 0** across 37 synthetic cases. [Results](https://github.com/hibi89/SOVIA-TWIN/blob/main/receipt.json) · [Watch](https://youtu.be/k8YSueAgh94) |

## Research · When should a small model reuse a decision?

[AXI](https://github.com/hibi89/AXI) explores when a local model can safely reuse a procedure and when it should stop. The prototype distinguishes incompatible inputs, damaged data and conflicting amounts. [Windows and Ubuntu test records](https://github.com/hibi89/AXI/blob/f472a4f4187a42b17704ae3897051957655defd2/STATUS.md) cover consistency and recovery.

**Open question** · Can reuse reduce total compute on unfamiliar projects at the same quality, including the cost of discovering and checking the original solution? A controlled model comparison is still pending.

**Scope** · These are independent prototypes and controlled experiments with synthetic data. I use ChatGPT and Codex for implementation and debugging. The figures describe test runs.

<details>
<summary>More projects and freelance services</summary>

## What I can build for you

| Your problem | What I deliver | See it in action |
| --- | --- | --- |
| Webhooks arrive twice or time out | An n8n workflow with PostgreSQL duplicate checks, bounded retries and a failure log | [Run the lab](https://github.com/hibi89/self-hosted-n8n-reliability-lab) |
| An invoice doesn't match the goods received | A reconciliation report that links the difference to individual receipts and returns | [Trace a ₩120,000 gap](https://il-labs.pages.dev/purchase/) |
| An agent wants to act on an outdated approval | A check that sends changed requests back for review | [Try ActionGate](https://il-labs.pages.dev/control/) |
| A booking update could invite someone to a cancelled class | A replay tool that finds a shortest failing subsequence in a booking scenario | [Try KEEPWORD](https://keepword-studio.amplify.app/) · [Code](https://github.com/hibi89/AWS-Amplify-Your-Ideas-2026-2027) |

**[ONE QUESTION](https://github.com/hibi89/Future-AGI-Hacks-2026-2027) · How much should a customer have to repeat?**  
A support agent checks which speaker already has a replacement on the way. Across 72 synthetic cases, the adaptive policy asked 166 fewer questions than a fixed script and made 42 more record reads. [Watch the walkthrough](https://youtu.be/r8jmOqUeifs)

- [Second Count](https://github.com/hibi89/Twilio-Voice-AI-Hackathon-2027/tree/work/january/voice) · A caller corrects an order. A late “yes” must not approve the new version. Offline rehearsal only. [Earlier prototype](https://github.com/hibi89/second-count-voice)
- [HAE TrustFlow for Jira](https://devpost.com/software/hae-trustflow) · Find the reviews affected by a changed test result. [84-second video](https://www.youtube.com/watch?v=qrVIldPMJK8) · [Code](https://github.com/hibi89/Atlassian_Codegeist2026)
- [AFTERIMAGE](https://github.com/hibi89/Diagrid-Advent-of-Workflow-2026/blob/main/REPORT.md) · Distinguish a duplicate shipment from a repeated observation.
- [CITYFIT](https://github.com/hibi89/Kaggle-GovTech-Match-AI-Hackathon-2026-2027) · Test what happens when a city needs 201 reports and a free pilot covers 200.
- [Same Spot](https://hibi89.github.io/PetFinder.my-AI-Fur-Good-2026-2027/) · Match pet poses in the browser while keeping photos on the device. [Code](https://github.com/hibi89/PetFinder.my-AI-Fur-Good-2026-2027)
- [Project archive](https://hibi89.github.io/backend.html?lang=en#history) · [IL LABS Motion](https://il-labs-motion.pages.dev/)

</details>

## Start a project

[Send a project brief](https://il-labs.pages.dev/en/#contact) with the tools you use, one example of what goes wrong, and the result you want. A made-up example is enough. Please leave out credentials and customer data.

## 한국어

**이해인 · IL LABS**　AI 시스템 설계와 에이전트 신뢰성을 연구합니다. 부산을 기반으로 국내외 개발 직무와 프리랜서 프로젝트에 열려 있습니다.

도구 호출이 끊겼을 때 중복 주문을 어떻게 막을지, 승인 뒤에 요청이 바뀌면 어디서 실행을 멈출지 설계하고 실험합니다. [COUNT ONCE](https://hibi89.github.io/Cognizant-Open-Agentic-Web-2027/)에서는 합계가 그대로인 주문에서도 확인이 필요한 공급사를 가려냅니다. [SMAX 검증 기록](https://github.com/hibi89/SMAX/blob/cdefd717bdfe0aecd674828c38818fc497927d39/docs/autonomy/orders/VERIFY.md)에는 작업 중단 후 재처리 범위를 확인한 과정이 담겨 있습니다.

[프로젝트 문의](https://il-labs.pages.dev/#contact) · [업무 도구 체험](https://il-labs.pages.dev/#work) · [전체 작업 이력](https://hibi89.github.io/backend.html#history)

## Badges

[![DEV Community · Author Debut](https://img.shields.io/badge/DEV%20Community-Author%20Debut-6d28d9?logo=devdotto)](https://dev.to/)

Earned for publishing my first development post on DEV Community.

<a href="https://www.holopin.io/userbadge/cmy4l7ilx0001l208ro1msjiv"><img align="left" width="88" height="88" src="https://raw.githubusercontent.com/diagrid-labs/advent-of-workflow-leaderboard/71b2ba93a8a38e8823a445c2f9f4258d1711c089/diagrid-advent-of-workflow-2026-small.png" alt="Diagrid Advent of Workflow 2026 · Holopin · 12/12" /></a>

**Diagrid · Advent of Workflow 2026**  
Built 12 workflows with Python and Dapr. [Passed all 12 challenges](https://github.com/diagrid-labs/advent-of-workflow-leaderboard#standings).

[Final challenge](https://github.com/hibi89/advent-of-workflow/tree/main/challenge-12) · [Reviewer feedback](https://github.com/diagrid-labs/advent-of-workflow-leaderboard/issues/131#issuecomment-8096034494) · [Issuance record](https://github.com/diagrid-labs/advent-of-workflow-leaderboard/issues/131#issuecomment-8096035259)

<br clear="left" />

<a href="badges/tau/Ready-for-2027.png"><img align="left" width="88" height="88" src="badges/tau/Ready-for-2027.png" alt="Test Automation University · Ready for 2027" /></a>

**Test Automation University · Ready for 2027**<br>
[Building Custom MCP Servers for Quality Engineering](https://testautomationu.applitools.com/certificate/?id=4ac1cfea) · [Playwright & Agentic AI](https://testautomationu.applitools.com/certificate/?id=1bac5898)

An AI assistant answered and submitted the quizzes for both courses on my behalf. [View certificate images](badges/tau/)

<br clear="left" />

### Kaggle · 9 badges

<p>
  <a href="https://www.kaggle.com/illabshibi89"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2Fb05e17f63f2eead904a1f04d05bb51a6%2FBadge.svg?generation=1727458564383731&amp;alt=media" width="48" height="48" alt="Kaggle · Competitor" title="Kaggle · Competitor" /></a>
  <a href="https://www.kaggle.com/illabshibi89"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2F33a465e5bfb87721b4d97d899c717eb4%2FBadge-3.svg?generation=1727462497490072&amp;alt=media" width="48" height="48" alt="Kaggle · Research Competitor" title="Kaggle · Research Competitor" /></a>
  <a href="https://www.kaggle.com/illabshibi89"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2F08aa345b8928ae96e21ee3586021500e%2FBadge-8.svg?generation=1727462754402917&amp;alt=media" width="48" height="48" alt="Kaggle · Code Submitter" title="Kaggle · Code Submitter" /></a>
  <a href="https://www.kaggle.com/illabshibi89"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2F09e1f99bdf3222934ad7769409ec3f6d%2FBadge-26.svg?generation=1727468059623106&amp;alt=media" width="48" height="48" alt="Kaggle · Python Coder" title="Kaggle · Python Coder" /></a>
  <a href="https://www.kaggle.com/illabshibi89"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2F1e4546d427340e1495b9ee02261e2dc6%2FBadge-34.svg?generation=1727468126171650&amp;alt=media" width="48" height="48" alt="Kaggle · Code Uploader" title="Kaggle · Code Uploader" /></a>
  <a href="https://www.kaggle.com/illabshibi89"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2F7567026dd0c594f1193b49a98a976056%2FBadge-35.svg?generation=1727468213893504&amp;alt=media" width="48" height="48" alt="Kaggle · Code Forker" title="Kaggle · Code Forker" /></a>
  <a href="https://www.kaggle.com/illabshibi89"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2F2df508502fba7fc8937f3847e46b8ec4%2FBadge-29.svg?generation=1727468233931525&amp;alt=media" width="48" height="48" alt="Kaggle · Notebook Modeler" title="Kaggle · Notebook Modeler" /></a>
  <a href="https://www.kaggle.com/illabshibi89"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2Feb028e2f7e6b3e2bef2b3682f6919224%2FBadge-25.svg?generation=1727468044501552&amp;alt=media" width="48" height="48" alt="Kaggle · Competition Modeler" title="Kaggle · Competition Modeler" /></a>
  <a href="https://www.kaggle.com/illabshibi89"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F10489106%2F8235ef48b7e37d36d6e081d112f303de%2FBadge-62.svg?generation=1758039755687969&amp;alt=media" width="48" height="48" alt="Kaggle Community Member" title="Kaggle Community Member" /></a>
</p>

Competitor · Research Competitor · Code Submitter<br>
Python Coder · Code Uploader · Code Forker · Notebook Modeler · Competition Modeler · Kaggle Community Member

Activity badges for participation and notebook work. [Kaggle profile](https://www.kaggle.com/illabshibi89)

[Badge criteria](https://www.kaggle.com/progression/badges) · [CITYFIT notebook](https://github.com/hibi89/Kaggle-GovTech-Match-AI-Hackathon-2026-2027/blob/main/CITYFIT.ipynb) · [Same Spot notebook](https://github.com/hibi89/PetFinder.my-AI-Fur-Good-2026-2027/blob/main/Same-Spot.ipynb)

<details>
<summary>View 4 Devpost achievements</summary>

### Devpost

<p>
  <a href="https://devpost.com/godls5898"><img src="https://d112y698adiu2z.cloudfront.net/photos/production/achievement_photos/000/905/552/datas/c1387e1971cd2d0e67200d956b460c07_large_silver.png" width="48" height="48" alt="Devpost · X Hackathons – Level 3 (Silver)" title="Devpost · X Hackathons – Level 3 (Silver)" /></a>
  <a href="https://devpost.com/godls5898"><img src="https://d112y698adiu2z.cloudfront.net/photos/production/achievement_photos/001/087/222/datas/2a2cd5de90e8e74016c5e23d387b74e0_large.png" width="48" height="48" alt="Devpost · Generalist" title="Devpost · Generalist" /></a>
  <a href="https://devpost.com/godls5898"><img src="https://d112y698adiu2z.cloudfront.net/photos/production/achievement_photos/000/905/551/datas/ceffdfce970ff3dfa4435ebc5fc7f33a_large.png" width="48" height="48" alt="Devpost · First online hackathon" title="Devpost · First online hackathon" /></a>
  <a href="https://devpost.com/godls5898"><img src="https://d112y698adiu2z.cloudfront.net/photos/production/achievement_photos/001/087/220/datas/d431f7b4f3a71b2b35881ea755e24613_large.png" width="48" height="48" alt="Devpost · Welcome to Devpost" title="Devpost · Welcome to Devpost" /></a>
</p>

**X Hackathons – Level 3 (Silver)** · **Generalist** · **First online hackathon** · **Welcome to Devpost**  
Silver tracks eligible projects submitted to different hackathons.

[Devpost portfolio](https://devpost.com/godls5898)

</details>
