<h1 align="center">Shreya Sherikar</h1>

<p align="center"><i>Architecture is the discipline of making today's decisions withstand tomorrow's complexity.</i></p>

<p align="center">
  <b>Backend &amp; AI developer</b> · Final-year B.Tech CSE, Amity University Bengaluru<br/>
  I build systems where correctness matters: safety gates, rules engines, concurrency, observability and LLM pipelines with guardrails.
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

## How I build

- **Code makes the decision.** In ApprovalIQ and Skylark BI the LLM reads or explains; plain code does the checking and the arithmetic.
- **Honest evaluation.** NEXUS's detectors never see the injected faults they are scored against.
- **Reproducible results.** Every OTA-Gate verdict can be replayed from its git commits.

---

## Featured projects

### 1. OTA-Gate · safety regression gate for firmware updates
*[Source](https://github.com/shreysherikar/otagate) · [Architecture](https://github.com/shreysherikar/otagate/blob/main/docs/ARCHITECTURE.md) · [Limitations](https://github.com/shreysherikar/otagate/blob/main/LIMITATIONS.md)*

A two-line change to a car's emergency-braking code can turn a safe stop into a collision. OTA-Gate reads the diff, decides how much testing the change deserves, hunts for a scenario where the new code does worse, and returns `GO` or `NO-GO` before merge.

<a href="https://github.com/shreysherikar/otagate"><img src="assets/otagate.png" alt="OTA-Gate NO-GO verdict with code diff and risk score" width="720"/></a>

```mermaid
flowchart LR
    A["Git diff"] --> B["AST block mapping"]
    B --> C["Safety impact graph<br/>risk tier"]
    C --> D["Scenario selection<br/>20 / 100 / 500 runs"]
    D --> E["Differential oracle<br/>baseline vs candidate vs no braking"]
    E --> F["GO / NO-GO<br/>+ evidence pack"]
```

- **Diff-aware risk scoring.** AST analysis ignores comments and formatting; a graph traversal links changed code to safety requirements. Unrecognised safety changes escalate to the highest tier.
- **Targeted scenario search.** From a 6,000-scenario corpus, 70% of runs replay near-misses, 20% probe false braking and 10% are fresh samples.
- **Differential oracle.** Each scenario runs three times under identical sensor noise, so only regressions fail the gate.
- **Debuggable failures.** A failing scenario is shrunk by bisection and saved with traces and plots; `otagate replay` rebuilds both revisions from their git SHAs.
- **Benchmarked across 9,158 trials.** 100% detection of rare injected faults at 500 runs, against 81–86% for uniform random sampling. Risk tiers use about 17× fewer runs than always running 500, catching 98.6% of faults instead of 100%.
- **Shipped like a product.** Typer CLI, GitHub Actions merge check, FastAPI with live event streaming, React dashboard and a non-root Docker image.

`Python` `NumPy` `Numba` `FastAPI` `SSE` `React` `TypeScript` `Docker` `GitHub Actions` · *tested on a kinematic simulator with self-authored faults*

---

### 2. NEXUS · network incident management platform
*Solo project · v1.0 · [Source](https://github.com/shreysherikar/Nexus)*

When one fiber link fails in a carrier network, hundreds of downstream cells raise alarms at once. NEXUS collapses that storm into a single diagnosed incident. It ships with its own simulation engine, so it needs no live carrier feeds or hardware: it generates telemetry, injects faults, detects anomalies, correlates alarms by network topology, diagnoses root causes, and tracks incidents against SLAs.

<img src="assets/nexus-incident.png" alt="NEXUS NOC console: incidents with root-cause hypotheses, confidence and SLA status" width="720"/>

```mermaid
flowchart LR
    F["Fault injection<br/>6 scenarios"] --> T["Synthetic telemetry"]
    T --> D["Detection<br/>thresholds, MAD, EWMA"]
    D --> C["Topology-aware<br/>alarm correlation"]
    C --> R["Root-cause analysis"]
    R --> I["Incidents + SLAs<br/>PostgreSQL"]
    I --> W["WebSocket → React NOC dashboard"]
    I --> P["/metrics → Prometheus → Grafana"]
    D --> V["Evaluation"]
    R --> V
    F -.->|ground truth| V
```

- **Alarm storms become one incident.** Correlation clusters alarms by lowest common ancestor in the network tree, with a bounded time window, a hop-distance limit and distant-core suppression, so unrelated branches never merge at the core router.
- **Explainable root-cause analysis.** Rule-based diagnosis scores competing hypotheses, separates a failed node from a failed transport link, cites the telemetry behind each score, and returns an explicit `UNKNOWN` instead of guessing.
- **Detection with no access to ground truth.** Threshold rules with hysteresis, plus rolling-median (MAD) and EWMA detectors that know which direction is bad for each KPI (higher availability is never a fault). Baselines are seeded from nominal profiles, anomalous samples never update them, and alarms clear only after two consecutive healthy samples.
- **Benchmarked against ground truth.** On the 6 built-in scenarios (synthetic, seed 42, fully deterministic): 6/6 faults detected, 94.5% alarm precision, 6/6 root causes diagnosed (cause and target), and 704 alarms reduced to 38 correlation groups. Not validated on real carrier telemetry.
- **Operational lifecycle.** Incident state machine, append-only audit timeline, SLA deadlines, severity set by blast radius rather than model confidence, and MTTA/MTTR tracking.
- **Real-time and observable.** FastAPI REST + WebSocket with backpressure-bounded queues, a React operations dashboard, and 5 auto-provisioned Grafana dashboards fed by low-cardinality Prometheus metrics.
- **Verified end to end.** 597 backend tests, 69 frontend tests, and a live acceptance script that runs all 6 fault scenarios and validates all 23 Grafana panel queries.

`Python` `FastAPI` `SQLAlchemy` `Alembic` `PostgreSQL` `React` `TypeScript` `Prometheus` `Grafana` `Docker Compose` `pytest` `Vitest` · 27-node reference network, 26 transport links, 6 fault scenarios

---

### 3. ApprovalIQ · regulatory clearance orchestration
*Team of 4 · 1st Runner-up, Smart India Hackathon 2026 (internal round) · [Live demo](https://approval-iq-web.vercel.app/) · [Source](https://github.com/shreysherikar/Approval-IQ) · [Architecture docs](https://github.com/shreysherikar/Approval-IQ/tree/HEAD/docs/architecture)*

<a href="https://approval-iq-web.vercel.app/"><img src="assets/approvaliq.png" alt="ApprovalIQ landing page" width="720"/></a>

Setting up a plant in India means clearing a dozen overlapping government bodies, and many of those approvals depend on each other. ApprovalIQ models that as a dependency graph, tells a business what to file and in what order, and checks their documents before submission.

```mermaid
flowchart LR
    A["Business profile"] --> B["Rules engine<br/>DAG + FSM"]
    B --> C["Clearance roadmap"]
    D["Uploaded documents"] --> E["Job queue<br/>PostgreSQL"]
    E --> F["Claude extraction"]
    F --> G["Tolerance validator"]
    G -->|mismatch| H["Flagged before submission"]
    G -->|match| I["Verified in document vault"]
```

- **Rules engine as pure functions.** Approval dependencies are a DAG, ordered with topological sort and cycle detection, with clearance state tracked by a finite state machine. No database access inside the engine, so every evaluation is reproducible.
- **LLM extraction with a deterministic validator.** Claude extracts fields from uploaded documents. A separate comparator checks them against the declared facility profile (for example, ±1% on plot area).
- **Job queue without extra infrastructure.** Document extraction runs on a PostgreSQL queue using `FOR UPDATE SKIP LOCKED`, with retries and backoff, instead of adding Redis or a broker.
- **Mock provider for CI.** A fixture-backed extraction provider keeps the 115-test suite deterministic and free of API calls.
- **One codebase, three targets:** web, Windows desktop (Tauri/Rust) and Android (Capacitor).

`TypeScript` `NestJS` `React` `PostgreSQL` `Prisma` `Claude API` `Tauri` `Capacitor` · pnpm monorepo, 12 packages, 28 data models

---

### 4. Skylark BI · analytics copilot over Monday.com
*[Live demo](https://skylark-monday-bi-agent-sable.vercel.app/) · [Source](https://github.com/shreysherikar/skylark-monday-bi-agent)*

Answers business questions in plain English from live Monday.com boards, without letting the model do the maths.

- **Read-only MCP server** over the Monday.com GraphQL API, with pagination, caching and a guard against writes.
- **Deterministic analytics.** Typed Python computes every total, conversion rate and date boundary; the LLM handles intent and wording.
- **Messy data handled openly.** Normalizes 71 free-text quantity formats and states data-quality caveats alongside answers.
- **Production concerns.** Sliding-window rate limiting, backoff on provider limits and a 169-test suite.

`Python` `FastAPI` `MCP` `GraphQL` `Pandas` `React` `Docker`

---

### 5. Scasi AI · multi-agent email assistant
*Team of 4 · 2nd Runner-up, AlgosQuest 2025 AI/ML Hackathon · [Live demo](https://scasiaiworks-ev3y.vercel.app/) · [Source](https://github.com/shreysherikar/Scasi_AI)*

<a href="https://scasiaiworks-ev3y.vercel.app/"><img src="assets/scasi.png" alt="Scasi AI landing page" width="720"/></a>

An email assistant that classifies, summarizes, prioritizes and drafts replies, coordinated by an orchestrator agent.

- **Agent pipeline:** classify → summarize → extract tasks → draft reply → detect follow-ups.
- **RAG search:** hybrid vector + full-text retrieval over pgvector.
- **LLM routing layer:** multi-provider routing with fallback, response caching and rate limiting.
- **Eval harness:** LLM-as-judge scoring over versioned prompts.

`Next.js` `TypeScript` `Supabase` `pgvector` `Groq` `Gemini` `OpenRouter`

---

### 6. ThreadForge · multithreaded priority task scheduler
*Solo project · [Source](https://github.com/shreysherikar/ThreadForge) · [Design docs](https://github.com/shreysherikar/ThreadForge/tree/HEAD/docs)*

A C++17 task scheduler: priority queue, fixed worker pool, typed futures and a defined shutdown contract.

- **Strict ordering:** four priority levels, with FIFO tie-breaking through a monotonic sequence number.
- **Thread safety by design:** predicate-based condition variables, tasks run outside the locks, exception isolation, and detection of worker self-joins.
- **Benchmarked across workload classes:** **4.26×** speedup on ~120 µs CPU tasks and **7.88×** on latency-bound tasks, on 8 cores.
- 31 unit tests, zero compiler warnings, and ASan/TSan configured in CI.

`C++17` `CMake` `GoogleTest` `GitHub Actions`

---

## Skills

**Languages:** Python · TypeScript · C++ · SQL<br/>
**Backend:** FastAPI · NestJS · REST · WebSockets · PostgreSQL · concurrency<br/>
**AI:** LLM APIs · RAG · pgvector · MCP · LLM evaluation<br/>
**DevOps:** Docker · GitHub Actions · AWS · Prometheus · Grafana

---

<p align="center"><i>Open to backend, AI and software development roles.</i></p>
