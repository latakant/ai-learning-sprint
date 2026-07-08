# PROGRESS — learned vs. to-learn (living tracker)

> Update this after every session. `[x]` = done & proven with an artifact.
> `[~]` = partial. `[ ]` = not started. Honesty here is the whole point —
> a `[x]` you can't demo in an interview is a lie to yourself.

**Legend:** ✅ already have (from existing projects) · 🔨 build this week · 📚 learn this week

---

## M1 · Foundation — mostly ✅, just needs FRAMING

- [x] ✅ Python (OOP, async, typing) — *confirmed: agently, social-intel*
- [x] ✅ FastAPI + REST — *agently (auth/agents/requests routers, JWT)*
- [x] ✅ PostgreSQL — *agently (SQLModel + Alembic)*
- [x] ✅ Redis — *agently (Celery broker)*
- [x] ✅ Docker + Git — *have it*
- [x] 🔨 Build inventory written → `modules/m1-foundation/INVENTORY.md` (evidence-based)
- [x] 🔨 Resume skeleton drafted → `modules/m1-foundation/RESUME_SKELETON.md`
- [ ] 🔨 Resume REWRITTEN in JD language ← **blocked on JD + current resume**

## M1.5 · Foundations Audit (KNOW — interview ammo)

Cheatsheet written → `modules/m1.5-foundations/FOUNDATIONS.md`. Check each when
you can answer the interview Q in <60s AND point to your code:

- [ ] Python: async vs threads vs processes · GIL · Pydantic v1↔v2 · mutable defaults
- [ ] Backend: FastAPI DI · JWT vs sessions · middleware · Celery vs BackgroundTasks
- [ ] Streaming: SSE vs WebSocket *(finish hands-on in M2)*
- [ ] DB: Postgres vs Redis · migrations · vector vs relational *(finish in M3)*

## M2 · LLM App Basics

- [ ] 📚 LLM API calls (OpenAI + Anthropic)
- [ ] 📚 Streaming responses
- [ ] 📚 Structured / JSON output (Pydantic)
- [ ] 📚 Function / tool calling
- [ ] 📚 Prompt patterns (few-shot, CoT, tool prompting)
- [ ] 🔨 **Artifact:** streaming chat API

## M3 · Production RAG (flagship — 2 days)

- [ ] 📚 Ingestion + loaders + parsing + cleaning
- [ ] 📚 Chunking strategies
- [ ] 📚 Embeddings + similarity
- [ ] 📚 pgvector indexing
- [ ] 📚 Semantic + hybrid retrieval
- [ ] 📚 Re-ranking
- [ ] 📚 RAG evaluation (Ragas / hit-rate)
- [ ] 🔨 **Artifact:** RAG service with a measured retrieval score

## M4 · Agents

- [ ] ~ Tool calling — *touched in agently*
- [ ] ~ Memory + planning — *touched in agently*
- [ ] 📚 LangGraph: StateGraph, nodes, edges, checkpoints
- [ ] 📚 Human-in-the-loop
- [ ] 🔨 **Artifact:** agently hardened into a showcase multi-agent repo

## M5 · Reliability / Responsible AI (differentiator)

- [ ] 📚 Output validation (Pydantic guards)
- [ ] 📚 Guardrails + prompt-injection defense
- [ ] ~ Evals + records — *Lore already does outcome/variance logging*
- [ ] 📚 Tracing (Langfuse) + Promptfoo eval suite
- [ ] 🔨 **Artifact:** eval + tracing pipeline on M3/M4

## M6 · Serve & Deploy

- [ ] ✅ FastAPI packaging + Docker
- [ ] 📚 One cloud (Azure OpenAI / Bedrock — per JD)
- [ ] 📚 Logging / monitoring
- [ ] 🔨 **Artifact:** one project live at a public URL

## M7 · System Design + Interview

- [ ] 📚 RAG system design (scaling, fault tolerance, cost)
- [ ] 📚 Agent / multi-agent platform design
- [ ] 🔨 **Artifact:** JD-bullet → evidence map
- [ ] 🔨 **Artifact:** one architecture diagram per project

---

## Blocking inputs still needed

- [ ] **Actual JD** pasted (locks cloud + framework choices)
- [ ] **Current resume** pasted or path given
- [ ] **Build inventory** — 5 min per project

## Portfolio scoreboard (the real output)

| Artifact | Repo | Deployed? | JD bullet it proves |
|----------|------|-----------|---------------------|
| Streaming chat API | — | — | LLM app dev |
| RAG service + eval | — | — | RAG / knowledge systems |
| Multi-agent (agently) | — | — | Agent engineering |
| Eval + tracing pipeline | — | — | Responsible AI / evals |
| Deployed service | — | — | Production / MLOps |
