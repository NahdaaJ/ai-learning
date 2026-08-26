# AI-Focused Learning Curriculum

**12 Wednesday sessions (4 hrs each) · ~3 months · Stack: C# / Angular / Python (RAG+DS) / DevOps**

---

## How each week works

1. **Research (60–90 min)** — read 2-4 good sources, take structured notes (this is your "mini dissertation")
2. **Build (2-2.5 hrs)** — small hands-on project applying the concept to your actual stack
3. **Demo artifact** — something you can show/talk about (repo, doc, before/after, recorded workflow)

Keep a running `/learning-log` repo — one folder per week: `notes.md`, `demo/`, `README.md` (what you learned + what you'd do differently).

---

## Phase 1: AI Engineering Fundamentals (Weeks 1-3)
*Goal: stop treating AI as a chat window and start treating it as an engineering component with real failure modes.*

### Week 1 — Context Engineering & Production Prompting
- **Why it matters:** "Prompt engineering" as a hobby skill is dying; **context engineering** (what info/tools/memory you feed the model, how you structure it, how you manage token budget) is the actual 2026 skill.
- **Research:** context windows & degradation, structured prompting (XML/JSON schemas), system vs user prompt separation, few-shot vs zero-shot tradeoffs.
- **Build:** Take a real feature idea from work (or a C# service) and build a small .NET or Python wrapper around an LLM call with: system prompt template, structured output (JSON schema), retry/fallback logic for bad output.
- **Demo:** Before/after — a naive prompt vs. your engineered version, with failure cases you fixed.

### Week 2 — RAG Systems, Properly
- **Why it matters:** You already touch RAG — this week you go from "it works" to "I understand *why* it works and when it breaks." Highest-leverage AI skill for enterprise engineers right now.
- **Research:** chunking strategies, embedding models, vector DB tradeoffs (pgvector/Azure AI Search/Qdrant), hybrid search (keyword + vector), retrieval evaluation (precision/recall on retrieved chunks).
- **Build:** Take a small internal doc set (or public docs) and build a minimal RAG pipeline in Python, then measure retrieval quality with a small eval set (10-20 Q&A pairs you write yourself).
- **Demo:** A retrieval quality report — chunking strategy A vs B, with numbers.

### Week 3 — Agentic Workflows & Tool Use
- **Why it matters:** Function calling / tool use / multi-step agents are becoming standard, not novelty. MCP (Model Context Protocol) is emerging as the "USB-C" for connecting AI to tools/data.
- **Research:** function calling patterns, MCP basics, single-agent vs multi-agent orchestration, when agents are overkill (this is the more senior insight — knowing when *not* to use one).
- **Build:** Build a tiny agent (Python or C# with Semantic Kernel) that can call 2-3 real tools (e.g. query a DB, hit an internal API, do a calculation) to answer a multi-step question.
- **Demo:** Recorded run showing the agent's reasoning/tool-call trace, plus a written note on where it failed.

---

## Phase 2: Architecture & Quality (Weeks 4-6)
*Goal: design AI features like a mid/senior engineer — reliability, testability, maintainability.*

### Week 4 — AI System Architecture Patterns
- **Why it matters:** LLM outputs are non-deterministic — this breaks a lot of standard architecture assumptions. Knowing patterns (caching, fallback chains, circuit breakers for AI calls, streaming) is a real differentiator.
- **Research:** LLM gateway/proxy patterns, response caching strategies, graceful degradation when the model/API fails, streaming responses to Angular frontends.
- **Build:** Design (diagram + short doc) an architecture for adding an AI feature into one of your real Angular/C# apps — include failure handling, timeouts, cost controls.
- **Demo:** An architecture doc/diagram you could present to your team as an actual proposal.

### Week 5 — Evaluation & Testing for Non-Deterministic Systems
- **Why it matters:** You can't unit-test an LLM the old way. "Eval-driven development" is becoming the equivalent of TDD for AI features.
- **Research:** eval harnesses, LLM-as-judge patterns, regression testing for prompts, golden datasets.
- **Build:** Write an eval suite (even simple, in Python or C#) for one of your Week 1-3 builds — a set of test cases + scoring criteria + pass/fail thresholds.
- **Demo:** A CI-runnable eval report showing your AI feature's pass rate, with at least one caught regression.

### Week 6 — LLMOps: Deployment, Versioning, Monitoring Models/Prompts
- **Why it matters:** Prompts and model versions need version control and rollback just like code — this is where a lot of orgs are still immature, which is an opportunity for you.
- **Research:** prompt versioning strategies, model version pinning, canary rollouts for AI features, drift detection.
- **Build:** Add prompt versioning + a changelog to one of your earlier builds; simulate a "bad prompt update" and roll it back.
- **Demo:** A short workflow doc/gif showing your versioning + rollback process.

---

## Phase 3: DevOps Deep Dive (Weeks 7-9)
*Goal: close your stated weak spot — this phase is less "AI" and more "make you dangerous at the infra layer," since AI features raise the stakes on pipelines/observability.*

### Week 7 — CI/CD Pipelines, Properly
- **Why it matters:** You already do pipelines but want to go deeper — this is foundational for safely shipping AI features (which need extra gates: eval checks, cost checks).
- **Research:** pipeline-as-code best practices, multi-stage environments, adding automated quality gates (including AI eval checks from Week 5) into a pipeline.
- **Build:** Take an existing pipeline (Azure DevOps/GitHub Actions) and add a real gate: your Week 5 eval suite must pass before deploy.
- **Demo:** A pipeline run showing the new gate blocking a bad build.

### Week 8 — Observability: Logs, Metrics, Alerting for AI Features
- **Why it matters:** AI features fail silently (bad answers, not crashes) — traditional monitoring misses this. This directly builds on your "occasional" resource/log/alert experience.
- **Research:** structured logging for LLM calls (prompt/response/latency/cost), setting up alerts on things like "hallucination rate" or "fallback rate," dashboards (App Insights/Grafana).
- **Build:** Instrument one of your AI builds with structured logging + a dashboard + one meaningful alert (e.g. cost spike, latency spike, error rate).
- **Demo:** A live dashboard screenshot/recording + the alert firing on a simulated bad scenario.

### Week 9 — Infrastructure as Code
- **Why it matters:** Standing up AI infra (vector DBs, model endpoints, secrets) manually doesn't scale — IaC is table-stakes for mid-level+.
- **Research:** Bicep or Terraform basics, secrets management for API keys, environment parity (dev/staging/prod).
- **Build:** Write IaC to provision the infra for one of your earlier builds (e.g. a vector DB + app service + secrets vault).
- **Demo:** `terraform apply`/`bicep deploy` run — spin the whole thing up from scratch on camera or in notes.

---

## Phase 4: Senior-Track Topics (Weeks 10-12)
*Goal: the stuff that separates mid from senior — risk, cost, and judgment.*

### Week 10 — AI Security & Governance
- **Why it matters:** Prompt injection, data leakage through RAG, and over-permissioned agents are real production incidents happening right now. Understanding this is a strong senior signal.
- **Research:** prompt injection attack patterns, RAG data leakage risks, least-privilege for agent tool access, guardrails/content filtering.
- **Build:** Attempt to prompt-inject your own Week 3 agent, then patch it (input sanitization, permission scoping, output filtering).
- **Demo:** A short "red team report" — attack, impact, fix.

### Week 11 — Cost Engineering & Scaling AI Workloads
- **Why it matters:** AI features have a per-call cost that traditional software doesn't — cost-aware design is a skill most engineers haven't learned yet.
- **Research:** token cost math, caching to cut cost, model tiering (cheap model for easy cases, expensive for hard cases), rate limiting/batching.
- **Build:** Take your most expensive earlier build and optimize it — measure cost before/after (caching, smaller model, batching).
- **Demo:** A cost-reduction report with real before/after numbers.

### Week 12 — Capstone: End-to-End AI Feature
- **Why it matters:** Synthesis — this is your "I built a real thing" story for performance reviews/promo conversations.
- **Build:** Combine everything: a small but complete AI feature (RAG + agent-ish behavior) with proper architecture, evals in CI, observability, IaC, and cost controls.
- **Demo:** Full walkthrough — architecture, live demo, dashboard, cost numbers, and a "what I'd do differently at scale" writeup.

---

## Tech choices that fit your stack
- **C#:** Semantic Kernel (Microsoft's agent/orchestration framework) over raw SDK calls
- **Angular:** streaming responses via SSE/WebSockets for AI features
- **Python:** keep it for RAG pipelines, eval scripts, and data-heavy prototyping
- **DevOps:** Azure DevOps/GitHub Actions + Bicep (fits Azure-leaning C# shops) or Terraform if multi-cloud
- **Observability:** Application Insights (native to your stack) or Grafana if you want broader OSS exposure

## Suggested tracking
At the end of each phase (every 3 weeks), write a 1-page "what changed in how I work" note — this becomes your promo/review evidence trail.