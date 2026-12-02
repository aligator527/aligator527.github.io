# Verified Public Facts

> **This file is published.** The repository is public, so everything below is readable by anyone,
> including the notes about what must *not* appear on the site. Record the publishable fact and the
> decision here; put anything whose own wording is sensitive — unapproved measurements, the reason
> behind a restriction, a detail of a client system — in `CLAUDE.local.md`, which is gitignored.

Last reviewed: 2026-10-08. Primary sources: Ivan Dolgov's current English CV and his Japanese SkillSheet (reviewed 2026-10-07; it is not updated for the Frameworx role, which the CV covers). Reconfirm before publication when career information changes.

## Identity and contact

- Name: Ivan Dolgov. Confirmed by Ivan on 2026-10-08: «Иван Долгов» in Russian and 「イワン・ドルゴフ」 in Japanese, used for the hidden full name and search metadata. The visible wordmark stays Latin in every locale.
- Location: Tokyo, Japan.
- Public email: `ivan.d@wanya.group`.
- GitHub: `https://github.com/aligator527`.
- LinkedIn: `https://linkedin.com/in/aligator527`.
- Languages: Russian (native), Japanese (professional working proficiency, JLPT N1), English (professional working proficiency).
- Do not publish a telephone number in site copy.
- Exception, confirmed by Ivan on 2026-09-18: the downloadable CV PDF (`public/resume/ivan-dolgov-cv.pdf`) may be published as supplied, including the telephone number, photo, and its generator metadata.

## Current positioning

- Tech Lead and Full-Stack Engineer.
- 5+ years of experience as stated in the current CV.
- Strongest public technical themes: React, TypeScript, Go, AWS, system architecture, requirements definition, technical leadership, code review, and enterprise software.

## Current role

- Frameworx, Daiwa House Group. (Spelling confirmed by Ivan on 2026-09-18; the CV's "Frameworks / FRAMEWORX" is superseded.)
- Tech Lead — WMS.
- Started September 2026.
- Publicly approved scope from CV: technical planning and architecture across frontend, backend, cloud, security, and WMS/WCS integration; technology selection; architecture standardization; engineering guidelines; architecture decisions.
- **Restriction, confirmed by Ivan on 2026-12-02:** the title and the scope published above are
  deliberately narrower than the current CV's. Part of what the CV says about this role is
  employer-confidential (社外秘) and must not appear on the site, anywhere in this repository, or
  in any outbound document — a platform profile, a pitch, a conference abstract, an email.
  `CLAUDE.local.md` names what is held back. Do not restore this section from the CV without
  reading that file first.
- The downloadable CV PDF has **not** been verified against this restriction. It is published as
  supplied under the exception recorded above, which now needs re-checking.

Do not publish unreleased product screenshots, internal roadmaps, confidential diagrams, security details, customer names, or private delivery dates without explicit approval.

### Japanese company names

Confirmed by Ivan on 2026-10-08, for the Japanese locale only. The English and Russian pages keep
the Latin names.

- Frameworx — 株式会社フレームワークス (also published by Daiwa House on its group-company page).
- Ikigai Co., Ltd. — 株式会社Ikigai.
- Nagashima Konpo Co., Ltd. — 長島梱包株式会社.
- Flaretech Co., Ltd. (formerly Marvel) — FLARETECH株式会社（旧Marvel株式会社）.

## Previous experience

### Ikigai Co., Ltd. — Project Lead / Full-Stack Engineer, contract

- July 2025 – May 2026.
- Led 0→1 development of an AI chat game platform in a 20-person cross-functional team.
- Confirmed by Ivan on 2026-09-18: the platform was consumer-facing.
- React and TypeScript frontend; Go backend; AWS infrastructure with Terraform, Lambda, and API Gateway.
- Database: PostgreSQL. Confirmed by Ivan on 2026-10-07 from his SkillSheet; this supersedes the CV's DynamoDB for this engagement.
- Keycloak authentication and authorization; planning, technical decisions, code reviews, standards, and release work.
- Case-study detail, confirmed by Ivan on 2026-09-18:
  - Product: users converse with AI characters inside a game scenario. The scenario adapts to the player's replies while its overall flow stays as designed. The central product concern was realistic conversation: responses are computed by a small ecosystem of AI agents, balancing response speed against realism, including the ability of a character to refuse rather than agree with everything.
  - Starting point: an earlier codebase existed, written by one developer more than a year before; it provided little foundation for the new project.
  - Team: engineers, designers, content, AI developers, and a PM. Ivan reported directly to the company director and the PM. Confirmed by Ivan on 2026-10-08: that director's title was 代表取締役社長 — the company's president and representative director, its most senior officer.
  - Go was selected after several PoCs, on the balance of scalability, maintainability, speed, and suitability for AI-assisted development. Other stack choices were made in a similar PoC-based way (no further detail supplied).
  - Keycloak was selected over Cognito and Auth0 because the B2C product was planned for a potentially very large user base, where per-user managed-identity pricing would have become a major cost. Do not publish a planned user count.
  - Architecture at publishable abstraction: user → web client (Vite) → platform-level Keycloak → API server → database. Keycloak ran on a separate domain as a shared sign-in entry point for a planned platform of multiple AI-interactive applications with one database and one entry point. The wider platform was planned, not delivered; present it as design intent.
  - Retrospective: today Ivan would standardize the workflow for AI-assisted development; its absence lowered overall output quality and caused rework that did not meet shared expectations.
  - SkillSheet detail (Ivan's own Japanese SkillSheet, reviewed 2026-10-07): chat UI, game-progress screens, and state-management logic in React and TypeScript; TanStack for data fetching and state; chat-history storage and session control; AI response API integration; LLM-based chat experience design and prompt engineering; Terraform IaC improving reproducibility of development and verification environments; agile delivery with sprint planning, task management, code review, technology selection, and release management.

### Nagashima Konpo Co., Ltd. — Full-Stack Engineer, contract

- December 2024 – December 2025.
- Production web and mobile SaaS for the packaging industry.
- Current CV states usage by more than 10 Japanese companies and a project team of approximately 10 people.
- Confirmed by Ivan on 2026-09-18: publish this as adoption during the engagement (December 2024 – December 2025), not as a present-tense figure.
- React, Next.js, React Native, Expo, AWS Amplify, Lambda, AppSync, DynamoDB, and S3.
- Search and large-data performance work; Node.js 16→20 migration; PoCs, reviews, external developer support, releases.
- Problem context, confirmed by Ivan on 2026-09-18: as stored data grew, loading times and general responsiveness degraded across the SaaS for all customers. The original database structure had been created quickly, without planning for expansion to further companies, and its documentation was not current, so team members lacked a shared understanding of how it already worked. No quantitative measurement of the degradation or the improvement is approved for publication.
- Case-study detail, confirmed by Ivan on 2026-09-18:
  - Diagnosis: reading code, profiling queries, and CloudWatch; hard-to-follow parts were drawn as diagrams.
  - Causes: DynamoDB Scan used where Query was appropriate, missing GSIs, poorly chosen keys, N+1 patterns in AppSync resolvers, loading all data to the client, and no pagination.
  - Changes: new indexes and access patterns, pagination, a separate search mechanism (technology not stated), caching, resolver changes, and data migration. No alternative approaches were formally evaluated.
  - Release safety: each milestone verified step by step on staging, team code review in parallel, production releases at night outside customer usage hours.
  - Ivan updated the data-model documentation after the work.
  - Node.js 16→20: difficulties with dependencies and Lambda; verified with tests and manually against a predefined workflow of tenant setup and normal SaaS use.
  - External developers were contractors; support covered review, onboarding, documentation, and explaining their first tasks.
  - Terminology, confirmed by Ivan on 2026-10-08: a tenant in this SaaS is one packing company; the 案件 (jobs) are created inside it. "Information and communications" in the Flaretech project list is the Japanese industry classification 情報通信業, not an English industry name.
  - System detail, confirmed by Ivan on 2026-10-29, from his own working notes on the codebase.
    Publishable at this level of abstraction only; nothing below it is approved — not the issue
    tracker, the integrations, the licence tiers, the role model, the entity names beyond those
    already listed here, or the repository organisation.
    - What it replaced: paper and spreadsheets. A quotation took days to produce, material use was
      estimated by eye, and the customer could not see how far their job had got.
    - Each packing phase must be photographed before the next begins. That is what the mobile
      client is for.
    - The shop floor works on a warehouse mobile network, so dropped connections and repeated
      submissions are the normal case rather than the edge case.
    - Why the six patterns existed, confirmed 2026-10-29: in that generation of Amplify each model
      is its own table and an access path exists only where a key was declared for it, with no
      planner to find another route — so a question with no key behind it can only be answered by
      reading everything and filtering afterwards. The missing index and the Scan are one defect
      seen twice.
    - Why the slowdown grew with the business, confirmed 2026-10-29: every row carries the company
      it belongs to, so filtering after the read cost more with each company added. This is the
      mechanism behind the published symptom — degradation for every customer at once, worsening
      over time.
    - One further observation from those notes is **not approved for publication** and is not
      restated here, because this file is published. It is recorded in `CLAUDE.local.md`.
  - Domain detail, confirmed by Ivan on 2026-10-08: the SaaS covers the whole job lifecycle for a packing order — 案件作成 (creating the job) → 見積 (quotation) → 梱包設計 (packing design) → 梱包作業 (the packing work itself) → 請求書 (invoice) → コンテナ設計 (container loading plan) → loading onto the truck. The "Case" table is this 案件 entity: the job, not an English common noun.
  - Architecture: frontend, backend, and mobile in separate repositories, each with its own Amplify app and dev/staging/production environments. GraphQL (AppSync) over DynamoDB. The web frontend acted mostly as a BFF; the backend held specific heavy processing unsuitable for the frontend.
  - Retrospective: plan how to return production to its previous state for each change, since dev → staging → production does not guarantee a successful production release; assess impact on other components in advance.
  - Outcome, qualitative wording approved for publication: search timeouts decreased and customer complaints decreased substantially.
  - SkillSheet detail (reviewed 2026-10-07): index design for faster search; timeout improvements when exporting large volumes of data; migration of the Case data table; refactoring of the formula modal; removal of unnecessary requests; feature work including schedule reload, quotation/invoice/packing creation flows, automatic transitions, and notifications; UI fixes for mobile layout, list navigation, and searchability; validation and bug-fix work; PoCs for the move to a mobile application.

### Flaretech Co., Ltd. — formerly Marvel — Software Engineer / Project Lead

- March 2023 – May 2025.
- Led multiple client projects with teams of approximately five people.
- Requirements, documentation, React/Next.js development, AWS deployment, production support, and client coordination.
- Project detail from Ivan's SkillSheet, confirmed by Ivan on 2026-10-07 to have been delivered through Flaretech. Client names are not approved for publication; industries are.
  - Insurance, 2025/01–2025/04, approximately 40 people, Full-Stack Engineer (not lead): sales-support and application-management system. Confirmed by Ivan on 2026-10-08: the "agents" in this system are insurance sales representatives (募集人), the licensed people who sell policies — not agencies, and not software agents. JavaScript frontend; Java and Spring Framework backend. Screens for proposal documents, agents, and application/proposal search; customization work; testing; support for coordinating outsourced development. Azure DevOps.
  - Recruitment agency, 2024/12–2025/01, approximately 5 people, Project Lead: new corporate site. Client negotiation, requirements, specification work, Next.js/React frontend, AWS setup, launch and operation, SEO. Japanese-language requirements interviews and design documentation.
  - Information and communications, 2024/08–2024/12, approximately 5 people, Project Lead: multilingual corporate site in Japanese, English, Chinese, and Russian. Same end-to-end scope, including UI/UX and SEO.
  - Electricity and gas, 2023/10–2024/08, approximately 5 people, Full-Stack Engineer: CRM for a company that connects electricity consumers with suppliers. Confirmed by Ivan on 2026-10-08: the CRM held not only customers but the supply-point identification numbers (供給地点特定番号), the voltage class of each connection (低圧 / 高圧 / 特別高圧), and the tariff structure (基本料金 and 電力量料金, including seasonal rates). React frontend; PHP/Laravel backend; call-management and content features; investigation, testing, and implementation support for introducing a call system.
  - Information and communications, 2023/04–2024/02, approximately 5 people, Frontend Engineer: SaaS for freelance job matching and career support. Next.js, React, TypeScript; new features, UI improvement, refactoring of the existing codebase from Figma mockups.
- Team sizes therefore range from approximately 5 to approximately 40; do not state a single figure for all projects.

### Independent freelance — Full-Stack Engineer

- August 2021 – January 2023.
- Delivered web applications and business systems in one- to two-person delivery environments.
- React, Vue.js, Python/Django, PHP, automation, data collection, e-commerce improvements, and client-facing requirements work.

## Education and certifications

- MBA in progress, GLOBIS University, April 2026 – present.
- Matsuo–Iwasawa Laboratory Global Consumer Intelligence program, The University of Tokyo, 2026 — in progress (confirmed 2026-09-18).
- Fundamental Information Technology Engineer Examination, IPA Japan.
- Information Security Management Examination, IPA Japan.
- JLPT N1.

## Technology inventory

Treat this as experience inventory, not a claim of equal mastery:

- Frontend: React, Next.js, TypeScript, JavaScript, React Native, TanStack, MUI, Tailwind CSS.
- Backend: Go, Java/Spring, PHP/Laravel, Python/Django, Node.js.
- Cloud/infrastructure: AWS, Terraform, Lambda, API Gateway, AppSync, DynamoDB, Amplify, S3, CloudFront.
- Data/security: PostgreSQL, MySQL, DynamoDB, Keycloak.
- AI: LLM integration, RAG, workflow automation, prompt engineering, AI-driven R&D.

## Public projects (Ivan's own repositories)

Verified from the repositories and their GitHub metadata on 2026-10-23. These are personal
projects on open data, not employer or client work, so the repository and the live site are the
source for every claim about them. Confirm against the repository before changing a published
description.

- **logistics-map** — 総合物流マップ / Japan Logistics Map.
  `https://github.com/aligator527/logistics-map`, live at
  `https://aligator527.github.io/logistics-map/`. First-pass site screening for warehouse location
  in Japan. Vite, Svelte 5, TypeScript, D3/TopoJSON, Web Workers, Node ETL scripts, GitHub Actions;
  no backend. Created 2026-09-26, 92 commits to 2026-10-21. Non-commercial: several 国土数値情報
  layers are licensed for non-commercial use, and are published as picture tiles only, after the
  operating office confirmed with the ministry (2026-10) that display is not redistribution while
  handing over the data may be.
  - **Restriction, confirmed by Ivan on 2026-10-23:** this project's description on the site names
    neither its developer-site layer nor any employer. The reasoning is in `CLAUDE.local.md`.
- **career-map** — キャリアマップ / Career Map. `https://github.com/aligator527/career-map`, live at
  `https://aligator527.github.io/career-map/`. Public wage statistics from eleven jurisdictions
  (JP, US, UK, CA, DE, FR, IT, NL, AU, SG, KR) normalised by a Python pipeline into a static React
  site; all computation in the browser. Created 2026-09-30, last commit 2026-10-01.
- **zairyu-map** — 在留外国人統計. `https://github.com/aligator527/zairyu-map`, live at
  `https://aligator527.github.io/zairyu-map/`. e-Stat crawler and normalised datasets on foreign
  residents in Japan, with a Svelte map over them. Created and last committed 2026-09-25. The
  architecture logistics-map was then built on.

Not published, by decision on 2026-10-23: `CDIEXT-firefox`, `nasm-learn`, `mood-tracking`,
`audio-interactive`, `dev-dashboard`, `esim-cart-sample`, `pixelit`, `vue-searchmusic`. A gallery
of every repository is a documented non-goal.

## Unverified or approval-required

Do not publish without a direct source and explicit approval:

- financial impact beyond the published service floors. Ivan approved publishing a price per
  engagement on 2026-10-23, derived from market rates rather than from a rate he has charged, and
  revised the figures downward the same day. They are floors, in JPY, before consumption tax, and
  they are a position rather than a record of past invoices.
  `src/content/services/services.yaml` holds them and is the only place to change them. This file
  deliberately does not restate them: the copy kept here was 25% above the published figure within
  a week of being written, and a second copy of a number is a second number;
- conversion, performance, or revenue percentages;
- named client relationships not already public;
- user counts other than the CV-approved SaaS adoption claim above;
- employer-internal promotion plans;
- future degrees, certifications, titles, or projects;
- confidential WMS architecture and release information.

