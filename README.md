# Hi, I'm Majid Ali 👋

**Senior Software Engineer · Vue / Nuxt / React · Python / FastAPI microservices**

I've spent <!--experience:2025-09-15~Present,2025-04-25~2025-09-01,2022-10-24~2025-04-25-->**4Y 1M**<!--/experience--> building business-critical web platforms: I led the front-end migration of a bank's core system from legacy Java to micro front ends, and I now build a multi-tenant marketplace across Nuxt, FastAPI, gRPC and Kafka. Based in Islamabad, Pakistan.

## 💼 Work

### Senior Software Engineer (I) · AZM Development
Sep 2025 – Present (<!--duration:2025-09-15~Present-->1Y 3M<!--/duration-->) · Islamabad

**Tarekat Marketplace**: a multi-tenant platform connecting organizations with licensed service providers, covering bidding, workflows, payments and deliverables.
- Build features end to end: Nuxt and TypeScript front end, FastAPI and gRPC services, SQL Server data layer.
- Implemented **event-driven processing with Kafka** for the order, bidding and notification workflows.
- Built a **shared TypeScript UI library** that standardizes design patterns across squads.
- Added Elasticsearch search, Redis caching, Kong rate limiting and authentication, and monitoring with Prometheus, Grafana and ELK.

**Merath**: an inheritance distribution platform for Saudi Arabia. Fixed production bugs and refactored Pinia state management for consistent data flow.

### Full Stack Web Developer · Aslase Pvt Ltd
Apr 2025 – Sep 2025 (<!--duration:2025-04-25~2025-09-01-->0Y 4M<!--/duration-->) · Lahore

**Mabadla (Takafo+)**: an admin platform for agencies and delivery partners. Designed and built the internship module's **document verification workflow end to end**, and simplified the recruiter and candidate multi-step forms.

### Full Stack Web Developer · Teresol Pvt Ltd
Oct 2022 – Apr 2025 (<!--duration:2022-10-24~2025-04-25-->2Y 6M<!--/duration-->) · Islamabad

**Bank Al-Habib core banking system**: modernizing the front end of a Pakistani bank's core platform.
- **Led the front-end migration** from legacy Java to Vue and React.
- **Architected the micro front ends** with Module Federation, so teams could deploy independently.
- Built a component library adopted by multiple squads, plus Node.js and Express APIs to the core banking services.
- Mentored junior developers on front-end practices.

## 🚀 Things I've built

**[ShadowDev](https://github.com/Majid-Ali-Watto/shadowdev)** · `Python` `SQLite` `Claude Code` `Jira` `GitHub` `Slack`<br>
A self-hosted server that takes a team's Jira tickets to tested pull requests.
- One run can change several repos, checks that their APIs still match, and opens a PR in each.
- Compares test results with the base branch, so a change that adds new failures is sent back.
- Treats ticket text as hostile: the AI and tests run in a sandbox with no access to secrets. [Design decisions](https://github.com/Majid-Ali-Watto/shadowdev#design-decisions)
- Backed by 550 automated tests, with `cryptography` as its only Python dependency beyond the standard library.

**Kharchafy** · [Live](https://kharchafy-khata-application.vercel.app/) · [Details](https://github.com/Majid-Ali-Watto/Kharchafy) · `Vue 3` `Pinia` `Firestore` `Node.js`<br>
Shared expenses, loans and budgets on the web and Android. Sensitive changes need group members' approval, receipts and voice notes fill in the form, and the Urdu interface is fully right-to-left. Source is private.

**[SQLiteMCP Studio](https://github.com/Majid-Ali-Watto/SQLiteMCP-Studio)** · `Rust` `egui` `MCP`<br>
A native SQLite viewer that lets AI clients query the same live database, with per-database access control. Uses about 10 MB of RAM in the tray.

**[Flow Recorder](https://github.com/Majid-Ali-Watto/flow-recorder-fe-and-apis)** · `JavaScript` `Chrome Debugger API`<br>
Records a user's actions with the API calls and errors they caused, then exports HAR files or **ready-made Playwright and Cypress tests**. Secrets are masked by default.

**[API Mock Manager](https://github.com/Majid-Ali-Watto/api-mock-manager-extension)** · `Vue` `Manifest V3` `IndexedDB`<br>
Mocks fetch, XHR, WebSocket and SSE inside the browser, so front-end work continues when the backend isn't ready.

**More:** [Dockcrate](https://github.com/Majid-Ali-Watto/Dockcrate) (Docker and CI/CD generator, [live](https://dockcrate.vercel.app/)) · [Docker Control Panel](https://github.com/Majid-Ali-Watto/docker-control-panel-linux) · npm: [circle-loader](https://www.npmjs.com/package/circle-loader), [cross-port-kill](https://www.npmjs.com/package/cross-port-kill)

## 🛠️ Stack

**Front end:** Vue · Nuxt · React · Next.js · TypeScript · Pinia · Module Federation<br>
**Back end:** Python · FastAPI · Node.js · Express · gRPC · Kafka<br>
**Data:** SQL Server · PostgreSQL · MongoDB · Redis · Elasticsearch<br>
**Infrastructure:** Docker · Kong · GitHub Actions · Prometheus · Grafana · ELK

## 📫 Contact

[Portfolio](https://majidev.netlify.app) · [LinkedIn](https://www.linkedin.com/in/majid-ali-074b97245/) · [Email](mailto:majidaliqau@gmail.com)
