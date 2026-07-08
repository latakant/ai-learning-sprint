# M1 · Build Inventory — evidence for the resume

> Grounded in the actual repos (read 2026-07-08), not guesses. Each project lists
> real, resume-ready bullets and the JD theme it proves. Fabricate nothing — every
> claim here is demonstrable in code.

---

## 1. agently-platform  ⭐ flagship — "production multi-agent SaaS backend"

**Path:** `C:\luv\agently-platform` · **Stack (real, from pyproject):** FastAPI ·
SQLModel · Alembic · PostgreSQL (psycopg2) · Pydantic v2 · **Celery + Redis** ·
**LangGraph + langchain-core** · **Groq** · JWT (python-jose) · passlib/bcrypt ·
pytest + pytest-asyncio · ruff.

**What it actually is:** an AI-agent marketplace backend. REST API (`api/` —
auth, agents, requests routers), typed data models (user/agent/request/artifact),
JWT auth, a **Celery worker tier** for async agent execution, **LangGraph
workflows**, and a tiered agent system: **8 domain agents** (marketing,
engineering, finance, operations, design, consulting, IT-ops, content), a
**capability agent** (research), and a dedicated **evaluator agent**.

**Resume bullets (JD themes in brackets):**
- Built a production FastAPI backend for an AI-agent platform with JWT auth,
  SQLModel + Alembic migrations, and a **Celery/Redis worker tier** for
  asynchronous agent execution. *[backend eng · async · production]*
- Designed a **tiered multi-agent architecture** (domain → capability →
  evaluator agents) orchestrated with **LangGraph** over Groq-hosted LLMs.
  *[agent engineering · orchestration]*
- Added an **evaluator-agent** pass that scores agent output before it is
  returned — an explicit quality gate. *[responsible AI · evals]*

## 2. social-intel  ⭐ "layered multi-agent content system w/ human-in-the-loop"

**Path:** `C:\luv\social-intel` · **Stack (real):** Python · **Groq
`llama-3.3-70b-versatile`** (JSON-mode structured outputs) · asyncio +
ThreadPoolExecutor · Playwright (HTML→PNG) · Jinja2 · SQLite · Telegram Bot API ·
LinkedIn UGC API + Instagram Graph API.

**What it actually is:** an end-to-end agentic content pipeline —
`ContextEngine → StrategistAgent → InformationArchitect → LayoutAgent →
Renderer → ReviewAgent → Telegram human approval → Publishers`, plus a
knowledge-graph curriculum (50 nodes) that picks the next topic by prerequisite
ordering. Strict layered architecture (agents/services/renderers/workflows/
publishers) with one responsibility per layer.

**Resume bullets:**
- Built a **multi-agent content pipeline** (5–7 coordinated LLM agents) that
  runs end-to-end in **<30 s** on Groq (700+ tok/s), using **JSON-mode
  structured outputs** as inter-agent contracts. *[multi-agent · structured output · prompt eng]*
- Implemented **human-in-the-loop approval** via a Telegram bot with
  approve/reject/redraft (up to 4 feedback cycles injected back into prompts).
  *[HITL · responsible AI]*
- Separated **deterministic vs. probabilistic** work — LLMs only where reasoning
  is needed; rule-based transforms elsewhere — to control token cost.
  *[cost/latency awareness · architecture]*
- Built a **section-scoped prompting** engine (per-section constraints + full
  resume/JD/brand-voice context) for role-targeted generation. *[prompt engineering]*

**Bonus:** social-intel already contains a **LinkedIn Profile Optimizer** that
takes `resume.md + target JD → tailored profile sections`. We can literally run
it on your own resume during the rewrite step.

## 3. Lore  — "governed learning / eval layer" (differentiator for M5)

**Repo:** github.com/latakant/lore (Python CLI). Event → outcome → variance →
promote → history. This is the *evaluation & institutional-learning* story most
candidates cannot tell — leverage it heavily in **M5 (Responsible AI / evals)**.

**Resume bullet:**
- Built a Python **evaluation/learning layer** that logs decisions, compares
  predicted vs. actual outcomes (variance), and promotes validated patterns —
  a lightweight LLM-ops feedback loop. *[evals · observability · LLMOps]*

## 4. Supporting (breadth, mention briefly)

- **Cortex** — governance/records framework (governed AI workflows). *[AI governance]*
- **exena** (NestJS/Prisma/Postgres, 103 endpoints, 378 tests) + other SaaS —
  proves you ship real, tested production systems. *[software engineering depth]*

---

## Honest gap analysis — what the JD will want that you DON'T yet have

These are exactly what M3/M5/M6 build this week. Naming them keeps us honest:

| Gap | Fill in | Why it matters |
|-----|---------|----------------|
| **RAG over a vector DB** (pgvector, embeddings, retrieval eval) | **M3** | Center of most AI-Eng JDs; you have agents but no real RAG yet |
| **Tracing + eval tooling** (Langfuse, Promptfoo) | **M5** | JD wants observability; Lore is the concept, these are the tools |
| **Cloud deploy + live URL** (Docker → Railway/cloud LLM) | **M6** | "Production" claims need a link recruiters can open |

**Verdict:** you're strong on agents/backend/HITL/structured-output *already*.
The week's real work is RAG (M3), eval tooling (M5), and a live deploy (M6).
Everything else is framing.
