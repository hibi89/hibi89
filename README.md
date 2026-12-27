<img align="right" width="128" height="128" src="./naon-together.gif" alt="게임하는 나온이에서 AI와 함께하는 나온이로 바뀌는 모습" />

# Haein Lee · IL LABS

**Backend Engineer · AI Automation · Workflow Reliability**  
🟢 **Available for freelance projects worldwide** · Based in South Korea (UTC+9)

I build tools that help teams catch duplicate orders, explain invoice discrepancies, and decide when an AI agent needs human approval.

**[Discuss a project](https://il-labs.pages.dev/en/#contact)** · [LinkedIn](https://www.linkedin.com/in/haein-lee-68ab97456/) · [Try the demos](https://il-labs.pages.dev/en/) · [10 badges](#badges) · [한국어](#한국어)

<br clear="right" />

## One order. Two receipts.

A buyer approved **76 sensors**. The supplier recorded **152**. The first order went through, but its reply never arrived. On retry, one character changed in the request ID.

In [TRACEBACK](https://github.com/hibi89/SOVIA-TRACEBACK), I used Sentry to trace the second purchase in a simulated order. Reusing the original ID and checking the supplier first both kept the order at 76 units. The difference was whether the agent had to submit it again.

[Watch the 56-second story](https://youtu.be/VZV_Mg52H0k) · [Read the experiment](https://dev.to/yewfcjqxomln/134-tokens-two-tool-calls-twice-the-order-2fe2) · [Inspect the evidence](https://github.com/hibi89/SOVIA-TRACEBACK)

## What I can build for you

| Your problem | What I deliver | See it in action |
| --- | --- | --- |
| Webhooks arrive twice or time out | An n8n workflow with PostgreSQL duplicate checks, bounded retries and a failure log | [Run the lab](https://github.com/hibi89/self-hosted-n8n-reliability-lab) |
| An invoice doesn't match the goods received | A reconciliation report that links the difference to individual receipts and returns | [Trace a ₩120,000 gap](https://il-labs.pages.dev/purchase/) |
| An agent wants to act on an outdated approval | A check that sends changed requests back for review | [Try ActionGate](https://il-labs.pages.dev/control/) |
| A booking update could invite someone to a cancelled class | A replay tool that finds a shortest failing subsequence in a booking scenario | [Try KEEPWORD](https://keepword-studio.amplify.app/) · [Code](https://github.com/hibi89/AWS-Amplify-Your-Ideas-2026-2027) |

## Recent experiments

**[TWIN](https://github.com/hibi89/SOVIA-TWIN) · Why was a ₩20,000 return worth only ₩17,000?**  
I tested three shipping rules across 37 synthetic return scenarios. The original rule underpaid in 26 cases. The proposed rule underpaid in none. [Watch the 54-second investigation](https://youtu.be/k8YSueAgh94) · [Compare the runs](https://github.com/hibi89/SOVIA-TWIN/blob/main/receipt.json)

**[ONE QUESTION](https://github.com/hibi89/Future-AGI-Hacks-2026-2027) · How much should a customer have to repeat?**  
A support agent checks which speaker already has a replacement on the way. Across 72 synthetic cases, the adaptive policy asked 166 fewer questions than a fixed script and made 42 more record reads. [Watch the walkthrough](https://youtu.be/r8jmOqUeifs)

These are independent demos and controlled tests with synthetic inputs. The numbers describe test runs. I use ChatGPT and Codex for implementation and debugging, and verify outcomes against the expected records.

<details>
<summary>More work · voice, Jira, data and interactive apps</summary>

- [Second Count](https://github.com/hibi89/second-count-voice) · A simulated Twilio call where correcting a quantity invalidates the previous proposal.
- [HAE TrustFlow for Jira](https://devpost.com/software/hae-trustflow) · Find the reviews affected by a changed test result. [84-second video](https://www.youtube.com/watch?v=qrVIldPMJK8) · [Code](https://github.com/hibi89/Atlassian_Codegeist2026)
- [AFTERIMAGE](https://github.com/hibi89/Diagrid-Advent-of-Workflow-2026/blob/main/REPORT.md) · Distinguish a duplicate shipment from a repeated observation.
- [CITYFIT](https://github.com/hibi89/Kaggle-GovTech-Match-AI-Hackathon-2026-2027) · Test what happens when a city needs 201 reports and a free pilot covers 200.
- [Same Spot](https://hibi89.github.io/PetFinder.my-AI-Fur-Good-2026-2027/) · Match pet poses in the browser while keeping photos on the device. [Code](https://github.com/hibi89/PetFinder.my-AI-Fur-Good-2026-2027)
- [Project archive](https://hibi89.github.io/backend.html?lang=en#history) · [IL LABS Motion](https://il-labs-motion.pages.dev/)

</details>

## Start a project

[Send a project brief](https://il-labs.pages.dev/en/#contact) with the tools you use, one example of what goes wrong, and the result you want. A made-up example is enough. Please leave out credentials and customer data.

## 한국어

**이해인 · IL LABS**　국내외 프리랜서 프로젝트를 받고 있습니다.

같은 주문이 두 번 들어오거나, 반품한 수량이 청구서에 그대로 남거나, 승인 후에 요청 내용이 바뀌는 문제를 다룹니다. 현재 쓰는 도구와 오류 사례 한 가지, 원하는 처리 결과를 알려주세요. 실제 고객 자료 없이 가상 예시로 시작할 수 있습니다.

[프로젝트 문의](https://il-labs.pages.dev/#contact) · [업무 도구 체험](https://il-labs.pages.dev/#work) · [전체 작업 이력](https://hibi89.github.io/backend.html#history)

## Badges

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

<details>
<summary>View 4 Kaggle badges and 4 Devpost achievements</summary>

### Kaggle

<p>
  <a href="https://www.kaggle.com/progression/badges"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2Fb05e17f63f2eead904a1f04d05bb51a6%2FBadge.svg?generation=1727458564383731&amp;alt=media" width="48" height="48" alt="Kaggle · Competitor" title="Kaggle · Competitor" /></a>
  <a href="https://www.kaggle.com/progression/badges"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2F09e1f99bdf3222934ad7769409ec3f6d%2FBadge-26.svg?generation=1727468059623106&amp;alt=media" width="48" height="48" alt="Kaggle · Python Coder" title="Kaggle · Python Coder" /></a>
  <a href="https://www.kaggle.com/progression/badges"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F1488634%2F1e4546d427340e1495b9ee02261e2dc6%2FBadge-34.svg?generation=1727468126171650&amp;alt=media" width="48" height="48" alt="Kaggle · Code Uploader" title="Kaggle · Code Uploader" /></a>
  <a href="https://www.kaggle.com/progression/badges"><img src="https://www.googleapis.com/download/storage/v1/b/kaggle-user-content/o/inbox%2F10489106%2F8235ef48b7e37d36d6e081d112f303de%2FBadge-62.svg?generation=1758039755687969&amp;alt=media" width="48" height="48" alt="Kaggle Community Member" title="Kaggle Community Member" /></a>
</p>

**Competitor** · **Python Coder** · **Code Uploader** · **Kaggle Community Member**  
Activity badges for participation and notebook work. [Kaggle profile](https://www.kaggle.com/illabshibi89)

[Badge criteria](https://www.kaggle.com/progression/badges) · [CITYFIT notebook](https://github.com/hibi89/Kaggle-GovTech-Match-AI-Hackathon-2026-2027/blob/main/CITYFIT.ipynb) · [Same Spot notebook](https://github.com/hibi89/PetFinder.my-AI-Fur-Good-2026-2027/blob/main/Same-Spot.ipynb)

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
