<img align="right" width="128" height="128" src="./naon-together.gif" alt="게임하는 나온이에서 AI와 함께하는 나온이로 바뀌는 모습" />

# Haein Lee · HIBI

**AX Engineer · Backend & Workflow Automation**

반복 업무는 자동화하고, 사람이 다시 판단해야 할 때는 그 이유를 보여주는 도구를 만듭니다.

[백엔드 사례](https://hibi89.github.io/backend.html) · [디자인과 영상](https://hibi89.github.io/) · [작업 문의](https://hibi89.github.io/backend.html#contact) · [English](#english)

<br clear="right" />

## 승인한 다음 날, 테스트가 실패했다면?

**HAE TrustFlow for Jira** · Atlassian Codegeist 2026 개인 출품작

월요일에 승인한 릴리스의 테스트 하나가 화요일에 실패했습니다. 기존 승인을 그대로 믿어도 될까요? TrustFlow는 Jira 이슈에서 바뀐 근거를 따라가며 다시 검토할 항목을 표시합니다.

Atlassian Forge와 TypeScript로 구현했습니다. 두 이슈를 연결한 모의 실험에서 테스트 결과 하나를 바꾸자, 검토 항목 22개 중 11개가 영향을 받았습니다. 나머지 11개는 그대로 유지됐습니다.

[▶ 1분 24초 시연](https://www.youtube.com/watch?v=qrVIldPMJK8) · [Devpost 출품작](https://devpost.com/software/hae-trustflow) · [제출 버전 코드](https://github.com/hibi89/Atlassian_Codegeist2026/tree/143fe71ac32dd8bc2a4c2a42e9621fe13d952d6e)

## 직접 만든 도구들

**[n8n Reliability Lab](https://github.com/hibi89/self-hosted-n8n-reliability-lab) · 주문 요청이 두 번 도착할 때**<br>
PostgreSQL에 요청 ID를 먼저 기록해 중복 실행을 막습니다. 로컬에서 입력 누락과 외부 API 오류도 재현했습니다. [브라우저에서 중복 요청 실험하기](https://hibi89.github.io/backend.html#lab)

**[공백상권](https://github.com/hibi89/gongbaek-sanggwon) · 주소 하나로 상권 보고서 만들기**<br>
전국 상가 공공데이터를 바탕으로 반경 1~5km 안의 점포 분포를 247개 업종별로 비교합니다. Python과 n8n으로 PDF와 엑셀 보고서를 만듭니다.

**[HIBI Voice](https://hibi89.github.io/backend.html#voice) · 긴 영상의 한국어 더빙 검토**<br>
영상을 구간별로 나누고 합성한 음성이 원래 구간을 넘는 곳을 찾습니다. Windows 시제품으로, 반복 대화는 인식 오류가 생길 수 있어 원문 대조가 필요합니다.

**[HIBI Reference](https://hibi89.github.io/backend.html#reference) · 영상에서 기억해 두고 싶은 몇 초**<br>
같은 영상의 다른 장면을 따로 보관하고, 같은 구간을 다시 넣으면 중복을 감지합니다. FastAPI와 SQLite로 만든 내부 도구입니다.

<details>
<summary>연구 프로젝트와 개발 방식</summary>

- [AI Code Checker](https://github.com/hibi89/ai-code-checker) — 소스 코드를 외부로 보내지 않고 Python 코드를 점검하는 로컬 도구
- [Proofline](https://github.com/hibi89/hibi89-paypal-ai-hackathon) — 첫 의뢰를 받으려는 프리랜서가 작업 능력을 보여주는 마켓플레이스 시제품
- [Hackathon Command Center](https://github.com/hibi89/hackathon-command-center-2026) — 여러 프로젝트의 요구사항, 변경 이력과 테스트 근거를 관리하는 작업 공간

문제를 정의하고 설계와 테스트 기준을 정합니다. 구현과 디버깅, 시각 자료 제작에는 ChatGPT와 Codex를 활용하고, 실제 실행 결과를 확인해 다음 버전에 반영합니다.

</details>

## English

I build backend tools that help people decide when to trust an earlier approval and when to check again.

My solo entry for **Atlassian Codegeist 2026**, [HAE TrustFlow](https://devpost.com/software/hae-trustflow), traces how a change in one Jira issue affects a review. In a synthetic test, changing one result affected 11 of 22 review nodes. [Watch the 84-second demo](https://www.youtube.com/watch?v=qrVIldPMJK8).

Explore a [duplicate webhook simulation](https://hibi89.github.io/backend.html?lang=en#lab), a [Korean dubbing prototype](https://hibi89.github.io/backend.html?lang=en#voice), or the [media library](https://hibi89.github.io/backend.html?lang=en#reference) I use to keep track of design decisions.

[Backend portfolio](https://hibi89.github.io/backend.html?lang=en) · [Get in touch](https://hibi89.github.io/backend.html?lang=en#contact)
