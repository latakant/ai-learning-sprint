# AI Engineer — Placement Sprint (LOCKED)

> **Locked spec · 2026-07-08.** The syllabus + stack for the 1-week placement sprint.
> This is the **AI Engineering Curriculum** — one instance of ULF (see
> `C:\luv\LEARNING_FRAMEWORK.md`) applied to the concrete goal: *get the job.*
>
> Two tracks — do not confuse them:
> - **Track A (this folder):** proof + framing to pass the screen. 1 week.
> - **Track B:** true depth via ULF. Months. Runs after you apply.
>
> Principle: **build-first.** Every module ends in a deployable artifact, not notes.
> Progress is tracked live in `PROGRESS.md`.

---

## The 7 modules

| # | Module | Mode | Artifact |
|---|--------|------|----------|
| M1 | Foundation — **frame what you already have** | KNOW ½d | Resume rewritten in JD language |
| M2 | LLM App Basics | BUILD light | Streaming chat API |
| M3 | **Production RAG (flagship)** | BUILD deep 2d | RAG service with a measured retrieval score |
| M4 | Agents | BUILD | agently hardened into a multi-agent repo |
| M5 | Reliability / Responsible AI | BUILD light + KNOW | Eval + tracing pipeline |
| M6 | Serve & Deploy | BUILD | One project live at a public URL |
| M7 | System Design + Interview | KNOW | Talking points + architecture diagrams |

### M1 · Foundation (KNOW, ½ day)

Python · FastAPI · PostgreSQL · Redis · Docker · Git. **Don't relearn** —
inventory agently / Lore / social-intel and translate them into JD language.

### M2 · LLM App Basics (BUILD light)

LLM APIs (OpenAI + Anthropic) · streaming · structured/JSON output · function
calling · prompt patterns. → *Streaming chat API.*

### M3 · Production RAG — the center of gravity (BUILD deep, 2 days)

Ingestion → chunking → embeddings → **pgvector** → semantic + hybrid retrieval →
re-ranking → **eval loop**. LangChain used lightly, by purpose only.
→ *RAG service with a measured retrieval-quality number.*

### M4 · Agents (BUILD — mostly polishing agently)

Tool calling · memory · planning · single → multi-agent with **LangGraph**
(StateGraph, checkpoints, human-in-the-loop). → *Showcase multi-agent repo.*

### M5 · Reliability / Responsible AI — your differentiator (BUILD light + KNOW)

Output validation · guardrails · prompt-injection defense · **evals + tracing**
(Promptfoo / Langfuse). Your **Lore** records/eval work is the edge here.
→ *Eval + tracing pipeline bolted onto M3/M4.*

### M6 · Serve & Deploy (BUILD)

FastAPI packaging · Docker · one cloud (**Azure OpenAI** or **AWS Bedrock** —
match the JD) · logging/monitoring. → *One project deployed, live URL.*

### M7 · System Design + Interview (KNOW)

Whiteboard a RAG/agent platform (scaling, fault tolerance, cost). Map **every
JD bullet → a concrete thing you built.** → *Talking points + 1 diagram/project.*

---

## The stack (single opinionated pick — no menus)

**Spine (everything uses this):**
Python 3.12 · **uv** (env/deps) · **FastAPI + Uvicorn** · **Pydantic v2** ·
**PostgreSQL + pgvector** · **Redis** · **pytest** · **Docker**

**Per module:**

- **M2** — `openai` · `anthropic` · `groq` (fast/free demos) · `ollama` (local fallback)
- **M3** — `langchain` (loaders/splitters only) · embeddings `text-embedding-3-small` or `bge-small` (local) · **pgvector** · rerank `bge-reranker` · eval `ragas`
- **M4** — **LangGraph** (the one framework to master)
- **M5** — Pydantic validation · **Promptfoo** · **Langfuse**
- **M6** — Docker · deploy via **Railway** / **Fly.io** · Azure OpenAI *or* Bedrock
- **M7** — Excalidraw / Mermaid diagrams

**Deliberately OUT (Track B, later):** Kubernetes · dedicated vector DBs
(pgvector covers it) · advanced RAG (Graph/Corrective/Self-RAG) · CrewAI ·
batch/throughput tuning · deep multi-cloud · red-teaming.

**Install once:**

```bash
uv init && uv add fastapi uvicorn pydantic "psycopg[binary]" pgvector redis \
  openai anthropic groq langchain langgraph sentence-transformers \
  langfuse ragas pytest
```

(`promptfoo` is a Node CLI — install separately: `npm i -g promptfoo`.)

---

## Two boxes that flip once you paste the JD

1. **Cloud:** Azure OpenAI vs AWS Bedrock vs Vertex.
2. **Framework:** stays LangGraph unless the JD explicitly names CrewAI / LlamaIndex.

Everything else is fixed. Paste the JD + current resume → M1 (resume rewrite) starts.
