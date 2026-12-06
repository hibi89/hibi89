# AX Engineer Portfolio

**AX Engineer · AI Agents · 업무 자동화 · Forward Deployed Engineering (FDE)**  
업무 현장을 이해하고, 사람이 검토할 수 있는 AI·자동화 흐름을 설계해 실제 사용 맥락과 공개 가능한 근거로 검증합니다.

[한국어](#한국어) · [English](#english) · [데모와 시연](#데모와-시연)

## 한국어

> 이 프로필은 개인 연구개발 및 해커톤 프로젝트를 정리합니다. 정식 근무 경력을 뜻하지 않으며, 공개 근거가 확인되지 않은 출시·수상·출품 실적은 주장하지 않습니다.

### 전문 분야

- **AX / FDE:** 현장 업무 흐름과 예외를 파악하고, 작은 검증 단위로 문제를 구조화
- **AI Agent:** 승인·근거·실패 처리를 포함한 사람 중심 에이전트 워크플로
- **업무 자동화:** API·데이터 수집, 재시도·중복 방지, 감사 기록, 로컬 우선 실행
- **실행과 검증:** 데모와 운영 환경의 차이를 명시하고 재현 가능한 테스트와 증거를 남김

### 대표 프로젝트

- **[Bid Owl](https://github.com/hibi89/Bid_Owl)** — 공공 입찰 공고를 위한 반응형 스크리닝 UI와 자격·증빙 확인 흐름. HTML/CSS/JavaScript, PWA. 기본 브랜치의 공개 데모는 교육용 샘플 데이터 기반이며 실제 공고 수집 서비스가 아닙니다. 별도 [MVP 브랜치](https://github.com/hibi89/Bid_Owl/tree/feature/bid-owl-v1-basic-mvp)는 Python·SQLite·CSV·Excel/PDF 흐름으로 개발 중이며, README에 전체 실행·Windows 배포 검증 미완료가 명시되어 있습니다.
- **[n8n Reliability Lab](https://github.com/hibi89/self-hosted-n8n-reliability-lab)** — Docker Compose, n8n, PostgreSQL로 입력 오류, HTTP 502, 재시도, 멱등성, 오류 워크플로를 로컬 재현. 운영 환경의 SRE 경력을 의미하지 않습니다.
- **[OHORA Trend Catcher](https://github.com/hibi89/ohora-trend-catcher)** — Python·Meta Graph API·SQLite 기반 수집 및 감사 파이프라인. 저장소에 기록된 2026-10-18 로컬 스냅샷은 계정 294개 중 286개, 고유 게시물 1,330개이며 API 실패 8건이 기록되어 있습니다. 무인 수집 승인이나 365일 완전성은 확인되지 않았습니다.
- **[AI AutoML Analyst](https://github.com/hibi89/AI_AutoML_Analyst)** — CSV 프로파일링, 분류·회귀 모델 비교, 교차검증, Markdown/JSON 리포트. Python, pandas, scikit-learn, FastAPI. 공개 README에서 호스팅 배포나 구체적인 테스트 통계는 확인되지 않습니다.
- **[AI Code Checker](https://github.com/hibi89/ai-code-checker)** — 오프라인 정적 검사와 보고서 생성. Python AST/패턴 분석 및 CI; 저장소 기록상 Python 3.11–3.15 CI와 외부 API 없는 실행 확인. 보안 전문가의 수동 감사나 고객 환경의 Windows 배포 검증을 뜻하지 않습니다.
- **[WORKNOVA — PayPal AI Hackathon](https://github.com/hibi89/hibi89-paypal-ai-hackathon/tree/lead/paypal)** — 사람 승인 기반 AI 업무·서비스 거래 개념, Node.js·SQLite. 해당 공개 브랜치의 Actions 기록(2026-11-11)은 Node 테스트 1,319/1,319 및 브라우저 E2E를 통과했습니다. 합성 데이터 데모이며 실제 PayPal 거래·운영 서비스·공식 출품 또는 수상은 확인되지 않았습니다.

### 해커톤·프로토타입 기록

- **PayPal AI Hackathon — WORKNOVA:** 합성 데이터와 오프라인 브라우저 시뮬레이션. 공개 시연 영상은 아래 링크. 실제 PayPal/Gemini 연동이나 수상·출품은 주장하지 않습니다.
- **[UGREEN NAS AI Hackathon — FlowPilot](https://github.com/hibi89/hibi89-ugreen-nas-hackathon/tree/lead/ugreen):** 자연어 목표를 계획·근거 단계로 변환하는 Python CLI 프로토타입. [`lead/ugreen` 브랜치](https://github.com/hibi89/hibi89-ugreen-nas-hackathon/tree/lead/ugreen)의 공개 Actions 기록(2026-10-28)은 486/486 테스트 통과. 실제 UGREEN NAS/UGOS 실행, 공식 등록·출품·수상은 확인되지 않았으며 영상은 콘셉트 프리뷰입니다.
- **[KIC AI Agent Competition — ProofInvest](https://github.com/hibi89/hibi89-kic-proofinvest):** 합성 금융 자료를 쓰는 투자 리서치·공시 검증 프로토타입. Python 표준 라이브러리 기반. README의 2026-10-24 기록에는 입력 게이트 67/67 통과가 적혀 있지만, 공식 출품·수상은 확인되지 않았습니다.
- **[Atlassian Codegeist 2026 — HAE TrustFlow](https://github.com/hibi89/Atlassian_Codegeist2026):** Jira/Forge용 신뢰·승인 흐름의 설계 기준 저장소. P1/P2 검증은 실행되지 않았고, 설치 가능한 앱·실제 Jira 연동·배포·출품은 확인되지 않았습니다.

### 데모와 시연

- [BID INSIGHT — 웹 데모](https://project08-bid-insight.vercel.app/) · 교육용 샘플 데이터
- [OHORA Nail Intelligence v4](https://ohora-v4-review-demo.vercel.app/) · 익명화 스냅샷 데모, 운영 데이터 연결 없음
- [Web REA Studio 프리뷰](https://web-rea-studio-preview.vercel.app/) · 샘플 UI, 원격 분석 기능 없음
- [AXMART³](https://ax-mart.pages.dev/) · PC Care 알파, 다운로드 및 Windows 실기기 검증 미완료
- [WORKNOVA 시연 영상](https://www.youtube.com/watch?v=yM0bgp9jN_0) · 오프라인 합성 데이터 시뮬레이션
- [FlowPilot 콘셉트 영상](https://www.youtube.com/watch?v=QO9ko9TMRGc) · 실제 NAS 시연이 아닌 콘셉트 영상

<details>
<summary>English</summary>

## English

This portfolio documents **independent R&D and hackathon projects**, not formal employment history. I do not claim launches, awards, or submissions without public evidence.

### Focus

- **AX / FDE:** Map real workflows and edge cases, then validate small, usable changes.
- **AI agents:** Human approval, traceable evidence, and explicit failure handling.
- **Workflow automation:** APIs, data pipelines, retries, idempotency, audit trails, and local-first execution.
- **Delivery:** Keep demos distinct from production and record reproducible checks.

### Selected work

- **[Bid Owl](https://github.com/hibi89/Bid_Owl)** — Responsive public-bid screening UI and qualification/evidence flow. HTML/CSS/JavaScript, PWA. The default-branch demo uses educational sample data. A separate [MVP branch](https://github.com/hibi89/Bid_Owl/tree/feature/bid-owl-v1-basic-mvp) uses Python, SQLite, CSV, and Excel/PDF workflows; full-run and Windows release validation are still marked incomplete.
- **[n8n Reliability Lab](https://github.com/hibi89/self-hosted-n8n-reliability-lab)** — Local Docker Compose lab for n8n/PostgreSQL, covering invalid input, HTTP 502, retries, idempotency, and error workflows. This is not production SRE experience.
- **[OHORA Trend Catcher](https://github.com/hibi89/ohora-trend-catcher)** — Python, Meta Graph API, and SQLite collection/audit pipeline. Its README records a local snapshot on 2026-10-18: 286 of 294 accounts, 1,330 unique posts, and 8 API failures. Unattended collection approval and 365-day completeness are unverified.
- **[AI AutoML Analyst](https://github.com/hibi89/AI_AutoML_Analyst)** — CSV profiling, classification/regression comparisons, cross-validation, and Markdown/JSON reports. Python, pandas, scikit-learn, FastAPI. No hosted deployment or specific test totals are documented in the public README.
- **[AI Code Checker](https://github.com/hibi89/ai-code-checker)** — Offline static checks and reports using Python AST/pattern analysis. The repository records CI on Python 3.11–3.15 and an external-API-free run. It is not a human security audit or verified customer Windows release.
- **[WORKNOVA — PayPal AI Hackathon](https://github.com/hibi89/hibi89-paypal-ai-hackathon/tree/lead/paypal)** — Human-approved AI commerce concept using Node.js and SQLite. The public branch records 1,319/1,319 Node tests and browser E2E in Actions (2026-11-11). It is a synthetic-data offline demo; no real PayPal transactions, production service, official submission, or award is verified.

### Hackathon prototypes

- **PayPal AI Hackathon — WORKNOVA:** Offline browser simulation with synthetic data. No live PayPal/Gemini integration or verified award/submission.
- **[UGREEN NAS AI Hackathon — FlowPilot](https://github.com/hibi89/hibi89-ugreen-nas-hackathon/tree/lead/ugreen):** Python CLI prototype for turning natural-language goals into plans and evidence steps. The public [`lead/ugreen` branch](https://github.com/hibi89/hibi89-ugreen-nas-hackathon/tree/lead/ugreen) records 486/486 tests in Actions (2026-10-28). No UGREEN NAS/UGOS execution, official registration, submission, or award is verified; the video is a concept preview.
- **[KIC AI Agent Competition — ProofInvest](https://github.com/hibi89/hibi89-kic-proofinvest):** Investment-research and disclosure-verification prototype using synthetic financial fixtures and Python's standard library. Its README records 67/67 input-gate checks (2026-10-24); no official submission or award is verified.
- **[Atlassian Codegeist 2026 — HAE TrustFlow](https://github.com/hibi89/Atlassian_Codegeist2026):** Design-baseline repository for a Jira/Forge trust and approval flow. P1/P2 checks are not run; no installable app, live Jira integration, deployment, or submission is verified.

### Demos

- [BID INSIGHT web demo](https://project08-bid-insight.vercel.app/) · educational sample data
- [OHORA Nail Intelligence v4](https://ohora-v4-review-demo.vercel.app/) · anonymized snapshot; no production data
- [Web REA Studio preview](https://web-rea-studio-preview.vercel.app/) · sample UI; no remote analysis
- [AXMART³](https://ax-mart.pages.dev/) · PC Care alpha; no download or Windows device validation
- [WORKNOVA video](https://www.youtube.com/watch?v=yM0bgp9jN_0) · offline synthetic-data simulation
- [FlowPilot concept video](https://www.youtube.com/watch?v=QO9ko9TMRGc) · not a live NAS demo

</details>
