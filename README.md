<h1 align="center">Shreya Sherikar</h1>

<p align="center">
  <b>Backend &amp; AI developer</b> · Final-year B.Tech CSE, Amity University Bengaluru<br/>
  I build systems where correctness matters: safety gates, rules engines, concurrency and LLM pipelines with guardrails.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/AWS-Certified%20Cloud%20Practitioner-FF9900?style=flat-square" alt="AWS Certified Cloud Practitioner"/>
  <img src="https://img.shields.io/badge/AWS-Certified%20AI%20Practitioner-FF9900?style=flat-square" alt="AWS Certified AI Practitioner"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/shreya-sherikar">LinkedIn</a> ·
  <a href="mailto:shreyasherikar18@gmail.com">Email</a> ·
  <a href="assets/Shreya_Sherikar_Resume.pdf">Resume</a>
</p>

---

## Featured projects

### 1. [OTA-Gate](https://github.com/shreysherikar/otagate) · safety regression gate for firmware updates
Reads a code diff to an emergency-braking controller, sizes the test budget by risk, and blocks the merge if behaviour regresses in simulation.

<a href="https://github.com/shreysherikar/otagate"><img src="assets/otagate.png" alt="OTA-Gate blocking a faulty release" width="720"/></a>

- **Diff-aware risk:** Python AST analysis and a safety-requirement graph choose 20, 100 or 500 simulation runs.
- **Measured:** 100% detection of rare injected faults at 500 runs, against 81–86% for uniform random sampling.
- **Cheaper:** risk tiers use about 17× fewer runs than always running 500, catching 98.6% of faults instead of 100%.
- **Reproducible:** runs in GitHub Actions and saves a replayable evidence pack for each verdict.

`Python` `FastAPI` `Numba` `React` `TypeScript` `Docker` `GitHub Actions` · *kinematic simulator with self-authored faults*

### 2. [NEXUS](https://github.com/shreysherikar/Nexus) · network incident management
Collapses an alarm storm into one diagnosed incident using topology-aware correlation and explainable root-cause analysis.

- **Benchmarked on 6 synthetic fault scenarios:** 6/6 root causes diagnosed, 94.5% alarm precision, 704 alarms reduced to 38 groups.
- **Production habits:** SLA tracking, Prometheus + Grafana dashboards, 597 backend and 69 frontend tests.

`Python` `FastAPI` `PostgreSQL` `React` `Prometheus` `Grafana` `Docker Compose`

### 3. [ApprovalIQ](https://github.com/shreysherikar/Approval-IQ) · regulatory clearance orchestration · [Live](https://approval-iq-web.vercel.app/)
Tells a business which government approvals to file, in what order, and checks documents before submission. *Team of 4 · 1st Runner-up, Smart India Hackathon 2026 (internal round)*

- **LLM extracts, code decides:** Claude reads the fields; a deterministic validator checks them.
- **Backend:** dependency-graph rules engine and a PostgreSQL job queue (`FOR UPDATE SKIP LOCKED`).

`TypeScript` `NestJS` `React` `PostgreSQL` `Prisma` `Claude API`

## More projects

| Project | Highlight | Stack |
|---|---|---|
| **[Skylark BI](https://github.com/shreysherikar/skylark-monday-bi-agent)** · [Live](https://skylark-monday-bi-agent-sable.vercel.app/) | Analytics copilot over Monday.com: read-only MCP server, all arithmetic done in code | Python · FastAPI · MCP · React |
| **[Scasi AI](https://github.com/shreysherikar/Scasi_AI)** · [Live](https://scasiaiworks-ev3y.vercel.app/) | Multi-agent email assistant with hybrid RAG search. 2nd Runner-up, AlgosQuest 2025 (team of 4) | Next.js · pgvector · LLM APIs |
| **[ThreadForge](https://github.com/shreysherikar/ThreadForge)** | Priority task scheduler: 4.26× speedup on CPU-bound tasks across 8 cores | C++17 · GoogleTest |

## Skills

**Languages:** Python · TypeScript · C++ · SQL<br/>
**Backend:** FastAPI · NestJS · REST · WebSockets · PostgreSQL · concurrency<br/>
**AI:** LLM APIs · RAG · pgvector · MCP · LLM evaluation<br/>
**DevOps:** Docker · GitHub Actions · AWS · Prometheus · Grafana

---

<p align="center"><i>Open to backend, AI and software development roles.</i></p>
