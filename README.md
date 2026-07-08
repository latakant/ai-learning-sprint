# ai-learning-sprint

The end-to-end workspace for the **AI Engineer Placement Sprint**. Everything we
learn and build for the job hunt lives here — one folder, tracked start to finish.

## Layout

```text
ai-learning-sprint/
├── AiLearning_SPRINT.md   # LOCKED syllabus + stack (the spec)
├── PROGRESS.md            # living tracker: learned vs. to-learn — update every session
├── README.md             # this file
├── pyproject.toml         # Python env (uv) — created at setup
└── modules/
    ├── m1-foundation/     # resume + build inventory
    ├── m2-llm-basics/     # streaming chat API
    ├── m3-rag/            # flagship RAG service
    ├── m4-agents/         # multi-agent (agently showcase)
    ├── m5-reliability/    # eval + tracing pipeline
    ├── m6-deploy/         # dockerized, deployed service
    └── m7-system-design/  # diagrams + interview map
```

## Daily loop

1. Open `PROGRESS.md`, pick the next unchecked item.
2. Learn just enough → **build the artifact** (build-first, always).
3. Check the box only when you can *demo* it. Update the portfolio scoreboard.
4. One module ≈ one day. M3 gets two.

## Environment

```bash
# from this folder
uv sync           # install the locked stack
uv run python -V  # sanity check
```

Secrets go in a local `.env` (never committed): `OPENAI_API_KEY`,
`ANTHROPIC_API_KEY`, `GROQ_API_KEY`, `DATABASE_URL`, `LANGFUSE_*`.

## The rule

This is **Track A** — proof + framing to get hired. Depth (Track B, via ULF)
runs separately, after you apply. Don't let Track B scope-creep into this week.
