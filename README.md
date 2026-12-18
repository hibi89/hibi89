<img align="right" width="148" height="148" src="./naon-together.gif" alt="게임하는 나온이에서 AI와 함께하는 나온이로 바뀌는 모습" />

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

### 대표 실용 프로젝트

실제 데이터 수집·실행 검증·상품 등록에 가까운 프로젝트를 우선 소개합니다. 테스트나 데모는 실고객 운영과 구분합니다.

- **[공백상권 (Gongbaek Sanggwon)](https://github.com/hibi89/gongbaek-sanggwon)** — 공공데이터 기반 상권 분석 및 보고서 자동화. 전국 점포 약 277만 개, 247개 업종을 대상으로 반경별 점포 분포와 희소도를 분석하는 Python·n8n 기반 솔루션. 2026-10-16 복원 검증 기록: 테스트 53/53, 발행 게이트 10/10. 크몽 상품 등록은 본인 보고이며 실제 판매·납품 및 최신 운영 환경은 독립 확인되지 않았습니다. 수요·매출 예측 도구는 아닙니다.
- **가상자산 시장 데이터 수집기** — 공개 거래소 API, SQLite, 증분 수집, 중복 방지 및 장애 복구. 2026-11-05 Windows Server CI 기록: 테스트 147/147, 3종 EXE/ZIP 독립 실행 및 소량 실 API 연결 검증. 소비자 PC와 장기 운영은 미검증이며 상용 이용 권리 확인 전 판매 보류.
- **[Hackathon Command Center](https://github.com/hibi89/hackathon-command-center-2026)** — 개인 개발 프로젝트의 요구사항, 변경 이력 및 검증 근거를 GitHub 기반으로 관리하는 개발 자동화 체계. 운영 성과나 고객사 도입을 주장하지 않습니다.

- **[OHORA Trend Catcher](https://github.com/hibi89/ohora-trend-catcher)** — Python·Meta Graph API·SQLite 기반 수집 및 감사 파이프라인. 저장소에 기록된 2026-10-18 로컬 스냅샷은 계정 294개 중 286개, 고유 게시물 1,330개이며 API 실패 8건이 기록되어 있습니다. 무인 수집 승인이나 365일 완전성은 확인되지 않았습니다.
- **[AI Code Checker](https://github.com/hibi89/ai-code-checker)** — 오프라인 정적 검사와 보고서 생성. Python AST/패턴 분석 및 CI; 저장소 기록상 Python 3.11–3.15 CI와 외부 API 없는 실행 확인. 보안 전문가의 수동 감사나 고객 환경의 Windows 배포 검증을 뜻하지 않습니다.
- **[Bid Owl](https://github.com/hibi89/Bid_Owl)** — 공공 입찰 공고를 위한 반응형 스크리닝 UI와 자격·증빙 확인 흐름. HTML/CSS/JavaScript, PWA. 기본 브랜치의 공개 데모는 교육용 샘플 데이터 기반이며 실제 공고 수집 서비스가 아닙니다. 별도 [MVP 브랜치](https://github.com/hibi89/Bid_Owl/tree/feature/bid-owl-v1-basic-mvp)는 Python·SQLite·CSV·Excel/PDF 흐름으로 개발 중이며, README에 전체 실행·Windows 배포 검증 미완료가 명시되어 있습니다.
- **[n8n Reliability Lab](https://github.com/hibi89/self-hosted-n8n-reliability-lab)** — Docker Compose, n8n, PostgreSQL로 입력 오류, HTTP 502, 재시도, 멱등성, 오류 워크플로를 로컬 재현. 운영 환경의 SRE 경력을 의미하지 않습니다.
- **[AI AutoML Analyst](https://github.com/hibi89/AI_AutoML_Analyst)** — CSV 프로파일링, 분류·회귀 모델 비교, 교차검증, Markdown/JSON 리포트. Python, pandas, scikit-learn, FastAPI. 공개 README에서 호스팅 배포나 구체적인 테스트 통계는 확인되지 않습니다.

### 장기 연구개발 및 출시 준비 — 목표, 구현 범위와 기술적 한계

아래는 제 개인 기획을 바탕으로 생성형 AI 개발 도구를 활용해 설계·구현한 연구개발 프로젝트입니다. 목표 아키텍처와 실제 코드·검증 범위를 분리합니다. 보류는 포기나 상용 완성을 뜻하지 않습니다.

| 프로젝트 | 최종 목표 | 실제 구현·검증 기록 | 남은 과제 / 보류 이유 |
| --- | --- | --- | --- |
| [HAE — Humanized Automation Ecosystem](https://github.com/hibi89/HAE) | 자연어 요청부터 승인, 실행, 감사, 데이터 관리까지 연결하는 업무 자동화 생태계 | 별도 MVP 브랜치의 로컬 Python 프로토타입 및 테스트 기록; 4개 구성요소 전체 통합은 미검증 | 실제 업무 API 연동, 권한 검증, 통합 실행 및 복구 검증 |
| [EAI — Ecosystem Artificial Intelligence](https://github.com/hibi89/EAI) | 로컬 우선 AI 문제 분석·계획·근거 검토와 승인 기반 실행 지원 | 계획 검토, SQLite 기록, 데스크톱 UI 및 개발용 Windows 패키지. [2026-11-20 CI](https://github.com/hibi89/EAI/actions/runs/44571052800): Linux 1,177 PASS/21 SKIP; [Windows Server](https://github.com/hibi89/EAI/actions/runs/44571052880) 1,197 PASS/1 SKIP | 실사용 PC, 실제 외부 실행, 독립 보안 검증 미완료. 신규 명칭은 포트폴리오 표기이며 원본 저장소의 기존 명칭 변경은 별도 작업 |
| [MLA — My Local AI](https://github.com/hibi89/my_local_ai) | 로컬 LLM으로 개발 계획·작업 관리·코드 생성 및 검증을 연결하여 외부 AI 비용 의존을 줄이는 시스템 | 작업 큐, 자원 모니터링, 저메모리 모델 라우팅, SQLite 기록 및 Windows 개발용 EXE. [2026-11-21 Windows CI](https://github.com/hibi89/my_local_ai/actions/runs/44809065514) 성공 기록 | 개발 환경 GTX 1050 Ti 4GB VRAM의 제약 및 안전한 자동 실행의 기술적 난제. 실제 PC 장시간·실모델 E2E 및 보호 기능 검증 미완료. 성능 병목 수치 미측정 |
| AX Web Inspector | 웹 오류·접근성·SEO·성능을 자동 진단하고 보고서를 제공하는 고객용 Windows 솔루션 | Chromium/Playwright/Lighthouse 진단 및 보고서 생성, Windows 개발용 EXE 검증 기록 | 최종 보안·통합 검증 및 출시 보류. 런타임 보안 업데이트 영향 확인 후 재검증 필요 |

**HAE 목표 아키텍처(완성된 통합 제품이 아님):** HAE(자연어 요청·사용자 안내) + LA(Lightning Azent, 자체 워크플로 설계·실행 엔진) + SOVIA Sovereign(AI 권한·위험·행동 감사) + DBVORA(Database Visibility, Optimization, Recovery, Archiving; DB 관제·최적화·복구·보존). 각 구성요소의 구현과 통합 상태는 별개입니다.

**본인 역할:** 문제 정의, 요구사항·수용조건 설정, 기술 조사·선정, 아키텍처 의사결정, AI 보조 구현 관리, 테스트 근거 검토 및 제품화 기획. 모든 코드를 수작업으로 작성했다는 의미는 아닙니다.

### 향후 방향 — AX 대중화와 통합 생태계

GitHub Trending의 오픈소스 기술과 [arXiv 연구 동향](https://github.com/hibi89/hackathon-command-center-2026/tree/kmong-productization/docs/arxiv)을 지속 조사하고, 활용 권리와 기술 적합성을 확인한 뒤 기존 모듈과 조합해 실용 솔루션을 개발할 계획입니다. 단기 목표는 데이터 분석·업무 자동화·웹 진단·품질 검증 도구의 완성과 상품화이며, 장기 목표는 AI 에이전트, 워크플로 실행, 데이터 관리, 검증·보안, 사용자 인터페이스를 연결하는 AX 생태계 구축 도구입니다. 개인과 기업이 AI를 쉽고 합리적인 비용으로 활용할 수 있도록 AX 대중화에 기여하고 싶습니다. 계획은 출시 실적이 아닙니다.

### 해커톤·프로토타입 기록

- **[WORKNOVA — PayPal AI Hackathon](https://github.com/hibi89/hibi89-paypal-ai-hackathon/tree/lead/paypal)** — 사람 승인 기반 AI 업무·서비스 거래 개념, Node.js·SQLite. 해당 공개 브랜치의 Actions 기록(2026-11-11)은 Node 테스트 1,319/1,319 및 브라우저 E2E를 통과했습니다. 합성 데이터 데모이며 실제 PayPal 거래·운영 서비스·공식 출품 또는 수상은 확인되지 않았습니다.

- **PayPal AI Hackathon — WORKNOVA:** 합성 데이터와 오프라인 브라우저 시뮬레이션. 공개 시연 영상은 아래 링크. 실제 PayPal/Gemini 연동이나 수상·출품은 주장하지 않습니다.
- **[UGREEN NAS AI Hackathon — FlowPilot](https://github.com/hibi89/hibi89-ugreen-nas-hackathon/tree/lead/ugreen):** 자연어 목표를 계획·근거 단계로 변환하는 Python CLI 프로토타입. [`lead/ugreen` 브랜치](https://github.com/hibi89/hibi89-ugreen-nas-hackathon/tree/lead/ugreen)의 공개 Actions 기록(2026-10-28)은 486/486 테스트 통과. Round 1 제출은 본인 보고이며 접수증은 독립 확인되지 않았습니다. 실제 UGREEN NAS/UGOS 검증과 수상은 확인되지 않았으며 영상은 콘셉트 프리뷰입니다.
- **[KIC AI Agent Competition — ProofInvest](https://github.com/hibi89/hibi89-kic-proofinvest):** 합성 금융 자료를 쓰는 투자 리서치·공시 검증 프로토타입. Python 표준 라이브러리 기반. README의 2026-10-24 기록에는 입력 게이트 67/67 통과가 적혀 있습니다. [개발 브랜치](https://github.com/hibi89/hibi89-kic-proofinvest/tree/lead/kic)는 후속 KUODRA 상품화 설계와 본인 보고 예선 제출을 기록하며, 공식 접수증·수상은 독립 확인되지 않았습니다.
- **[Atlassian Codegeist 2026 — HAE TrustFlow](https://github.com/hibi89/Atlassian_Codegeist2026):** Jira/Forge용 신뢰·승인 흐름. [실제 개발 브랜치](https://github.com/hibi89/Atlassian_Codegeist2026/tree/feature/forge-p1)의 2026-12-03 [Actions](https://github.com/hibi89/Atlassian_Codegeist2026/actions/runs/47048967677) 기록은 200건 통과 및 로컬 Chrome 6개 시나리오·UI 빌드 성공을 보여줍니다. 전체 실환경 검증, 독립 감사 및 공식 제출은 확인되지 않았습니다.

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

### Selected practical projects

- **[Gongbaek Sanggwon](https://github.com/hibi89/gongbaek-sanggwon)** — Public-data retail density analysis and report automation, covering approximately 2.77 million stores and 247 categories. Python/n8n; recorded 53/53 tests and 10/10 publication-gate scenarios (October 16, 2026). Kmong listing is owner-reported; sales, delivery and current production operation are unverified. Not a demand or revenue prediction tool.
- **Crypto market data collector** — Public exchange APIs, SQLite, incremental collection, deduplication and recovery. Windows Server CI records 147/147 tests, three EXE/ZIP variants and small live API checks (November 5, 2026). Consumer-device and long-running acceptance are pending; commercial distribution is on hold pending rights clearance.
- **[Hackathon Command Center](https://github.com/hibi89/hackathon-command-center-2026)** — GitHub-based management of requirements, changes and verification evidence for personal development projects. No claim of enterprise adoption.

- **[OHORA Trend Catcher](https://github.com/hibi89/ohora-trend-catcher)** — Python, Meta Graph API, and SQLite collection/audit pipeline. Its README records a local snapshot on 2026-10-18: 286 of 294 accounts, 1,330 unique posts, and 8 API failures. Unattended collection approval and 365-day completeness are unverified.
- **[AI Code Checker](https://github.com/hibi89/ai-code-checker)** — Offline static checks and reports using Python AST/pattern analysis. The repository records CI on Python 3.11–3.15 and an external-API-free run. It is not a human security audit or verified customer Windows release.
- **[Bid Owl](https://github.com/hibi89/Bid_Owl)** — Responsive public-bid screening UI and qualification/evidence flow. HTML/CSS/JavaScript, PWA. The default-branch demo uses educational sample data. A separate [MVP branch](https://github.com/hibi89/Bid_Owl/tree/feature/bid-owl-v1-basic-mvp) uses Python, SQLite, CSV, and Excel/PDF workflows; full-run and Windows release validation are still marked incomplete.
- **[n8n Reliability Lab](https://github.com/hibi89/self-hosted-n8n-reliability-lab)** — Local Docker Compose lab for n8n/PostgreSQL, covering invalid input, HTTP 502, retries, idempotency, and error workflows. This is not production SRE experience.
- **[AI AutoML Analyst](https://github.com/hibi89/AI_AutoML_Analyst)** — CSV profiling, classification/regression comparisons, cross-validation, and Markdown/JSON reports. Python, pandas, scikit-learn, FastAPI. No hosted deployment or specific test totals are documented in the public README.

### Long-term R&D and product candidates — target, evidence and limitations

- **HAE (Humanized Automation Ecosystem):** Target: natural-language task intake, approval, workflow execution, audit and data management. Separate local Python MVP records exist; full integration of HAE, Lightning Azent (LA), SOVIA Sovereign and DBVORA is not verified.
- **EAI (Ecosystem Artificial Intelligence):** Local-first planning and evidence-review system. Desktop UI, SQLite and development Windows package; recorded Linux and Windows Server CI on November 20, 2026. Physical-user-device testing, live external execution and independent security acceptance remain incomplete. The new portfolio name has not yet been propagated to the source repository.
- **MLA (My Local AI):** Target: local-LLM-assisted software development and verification. Queue, low-memory routing, resource monitoring, records and development Windows EXE are documented. The 4 GB GPU environment and safe execution constraints limit the project; long-duration real-device/model acceptance remains unverified; performance bottleneck measurements are unavailable.
- **AX Web Inspector:** Web diagnostic and reporting prototype with Windows development builds; final runtime security and integration acceptance, customer deployment and commercial release are pending.

My role includes problem definition, requirements, technical selection, architecture decisions, AI-assisted implementation management and evidence review. Target designs, tested prototypes and production delivery are distinct.

### Roadmap — making AX accessible

I intend to keep exploring GitHub Trending and arXiv research, assess licensing and suitability, and combine open-source technologies with independently developed modules. My near-term focus is practical data analysis, workflow automation, web diagnostics and quality assurance tools. My long-term goal is a toolkit for building an integrated AX ecosystem connecting AI agents, workflow execution, data management, verification, security and user interfaces, making AI transformation accessible and affordable for individuals and businesses. These are future goals, not released products.

### Hackathon prototypes

- **[WORKNOVA — PayPal AI Hackathon](https://github.com/hibi89/hibi89-paypal-ai-hackathon/tree/lead/paypal)** — Human-approved AI commerce concept using Node.js and SQLite. The public branch records 1,319/1,319 Node tests and browser E2E in Actions (2026-11-11). It is a synthetic-data offline demo; no real PayPal transactions, production service, official submission, or award is verified.

- **PayPal AI Hackathon — WORKNOVA:** Offline browser simulation with synthetic data. No live PayPal/Gemini integration or verified award/submission.
- **[UGREEN NAS AI Hackathon — FlowPilot](https://github.com/hibi89/hibi89-ugreen-nas-hackathon/tree/lead/ugreen):** Python CLI prototype for turning natural-language goals into plans and evidence steps. The public [`lead/ugreen` branch](https://github.com/hibi89/hibi89-ugreen-nas-hackathon/tree/lead/ugreen) records 486/486 tests in Actions (2026-10-28). Round 1 submission is owner-reported; receipt, live UGREEN NAS/UGOS execution and award are not independently verified. The video is a concept preview.
- **[KIC AI Agent Competition — ProofInvest](https://github.com/hibi89/hibi89-kic-proofinvest):** Investment-research and disclosure-verification prototype using synthetic financial fixtures and Python's standard library. Its README records 67/67 input-gate checks (2026-10-24). The [development branch](https://github.com/hibi89/hibi89-kic-proofinvest/tree/lead/kic) documents the subsequent KUODRA product design and owner-reported preliminary submission; receipt and award are not independently verified.
- **[Atlassian Codegeist 2026 — HAE TrustFlow](https://github.com/hibi89/Atlassian_Codegeist2026):** Jira/Forge trust and approval flow. The [development branch](https://github.com/hibi89/Atlassian_Codegeist2026/tree/feature/forge-p1) records [200 passing tests, six local Chrome scenarios and UI builds](https://github.com/hibi89/Atlassian_Codegeist2026/actions/runs/47048967677) on December 3, 2026. Full live acceptance, independent audits and official submission are not verified.

### Demos

- [BID INSIGHT web demo](https://project08-bid-insight.vercel.app/) · educational sample data
- [OHORA Nail Intelligence v4](https://ohora-v4-review-demo.vercel.app/) · anonymized snapshot; no production data
- [Web REA Studio preview](https://web-rea-studio-preview.vercel.app/) · sample UI; no remote analysis
- [AXMART³](https://ax-mart.pages.dev/) · PC Care alpha; no download or Windows device validation
- [WORKNOVA video](https://www.youtube.com/watch?v=yM0bgp9jN_0) · offline synthetic-data simulation
- [FlowPilot concept video](https://www.youtube.com/watch?v=QO9ko9TMRGc) · not a live NAS demo

</details>
