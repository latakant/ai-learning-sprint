# Foundations — interview cheatsheet (KNOW mode)

> You already ship all of this (agently-platform, social-intel). This is not a
> course — it's ammunition for the interview. Per topic: **key points → likely
> question → sharp answer → your proof.** If you can say the answer in <60s and
> point to your code, check it in `PROGRESS.md` and move on.

---

# PART 1 · PYTHON

## 1.1 Fundamentals & the data model

- Everything is an object; variables are **names bound to objects**, not boxes.
- Mutable (list, dict, set) vs immutable (int, str, tuple, frozenset). Default
  args are evaluated **once** → never use a mutable default (`def f(x=[])` bug).
- `is` = identity (same object), `==` = equality (same value).

**Q: Why is `def f(items=[])` dangerous?**
**A:** The list is created once at definition time and shared across all calls,
so mutations persist between calls. Use `items=None` then `items = items or []`.

**Proof:** you use dataclasses/immutable contracts in social-intel (`ContentContract`).

## 1.2 OOP

- Class = template; instance = object. `__init__` builds state, `self` is the
  instance. Composition > inheritance for most designs.
- **Dunder methods** drive behavior: `__repr__`, `__eq__`, `__enter__/__exit__`
  (context managers), `__call__`.
- `@property` for computed attrs; `@classmethod`/`@staticmethod` for alt
  constructors / namespaced helpers. `Protocol` = structural typing (duck typing
  with type safety), no inheritance needed.

**Q: Composition vs inheritance?**
**A:** Inheritance couples subclass to parent's implementation; composition
injects collaborators, so it's more testable and flexible. I use `Protocol`
interfaces + composition — e.g. social-intel's `Publisher` protocol with
LinkedIn/Instagram implementations.

**Proof:** social-intel layered classes (agents/services/renderers) + `Protocol`.

## 1.3 Functional

- First-class functions, closures, `map`/`filter`/comprehensions, `functools`
  (`reduce`, `lru_cache`, `partial`), generators (`yield`) for lazy streams.
- Prefer comprehensions over `map/filter` for readability; generators for large
  or streaming data (constant memory).

**Q: When a generator over a list?**
**A:** When the sequence is large or streamed and you don't need it all in
memory at once — generators yield lazily. (Directly relevant to **LLM token
streaming**, which is a generator of chunks.)

## 1.4 Typing

- `list[int]`, `dict[str, X]`, `Optional[X]` / `X | None`, `Union`, `Literal`,
  `TypedDict`, `Protocol`, `Generic[T]`. Types are **hints** — not enforced at
  runtime unless a tool (Pydantic) validates them.
- **Pydantic v2** = runtime validation + serialization from type hints; the
  backbone of FastAPI request/response models and structured LLM output.

**Q: Pydantic v1 vs v2?**
**A:** v2 rewrote the core in Rust (pydantic-core) → much faster; `model_validate`
/`model_dump` replace `parse_obj`/`dict`; stricter validation. I use v2 for API
schemas and to validate LLM JSON output.

**Proof:** agently (`api/schemas`), social-intel JSON-mode contracts.

## 1.5 Async

- `async def` → coroutine; `await` yields control at I/O. One event loop, single
  thread, **concurrency not parallelism** — great for I/O-bound (API/LLM/DB
  calls), useless for CPU-bound.
- CPU-bound → `ProcessPoolExecutor`; blocking libs in async code →
  `run_in_executor` / thread pool. `asyncio.gather` for concurrent awaits.

**Q: async vs threads vs processes?**
**A:** async = cooperative concurrency on one thread for I/O-bound work (cheap,
no GIL fight); threads = preemptive, still GIL-bound so no CPU speedup but fine
for blocking I/O; processes = true parallelism for CPU-bound, at memory/IPC cost.

**Proof:** social-intel runs parallel platform generation with `asyncio` +
`ThreadPoolExecutor` (Playwright's sync API blocks the loop, so it's offloaded).

**Q: What's the GIL?**
**A:** The Global Interpreter Lock lets only one thread execute Python bytecode
at a time → threads don't parallelize CPU work. Bypass with multiprocessing or
native/async I/O.

## 1.6 Error handling

- `try/except/else/finally`; catch **specific** exceptions, not bare `except`.
- Custom exception classes for domain errors; `raise ... from e` to preserve
  cause. Context managers (`with`) for guaranteed cleanup. Retries with backoff
  (`tenacity`) for flaky network/LLM calls.

**Q: How do you handle an LLM API that intermittently fails?**
**A:** Wrap in retry-with-exponential-backoff (tenacity), catch the specific
rate-limit/timeout exceptions, cap attempts, then fail gracefully with a typed
error. (agently depends on `tenacity`.)

## 1.7 Packaging & environments

- `pyproject.toml` = single source of project metadata + deps (PEP 621). Virtual
  envs isolate deps. **uv** = fast resolver/installer + lockfile (`uv.lock`) for
  reproducible installs. Editable installs for local dev.

**Q: Why a lockfile?**
**A:** Reproducibility — pins exact transitive versions so every machine/CI
installs identical deps. This sprint uses uv + `uv.lock`.

---

# PART 2 · BACKEND ENGINEERING

## 2.1 HTTP

- Request/response, methods (GET/POST/PUT/PATCH/DELETE), status codes (2xx ok,
  4xx client, 5xx server), headers, idempotency (GET/PUT idempotent, POST not),
  stateless protocol.

**Q: 401 vs 403?** **A:** 401 = not authenticated (who are you?); 403 =
authenticated but not allowed (you can't do this).

## 2.2 REST APIs

- Resources as nouns (`/agents/{id}`), methods as verbs, statelessness, proper
  status codes, versioning (`/v1`), pagination/filtering. DTOs (Pydantic) at the
  boundary; never leak DB models directly.

**Proof:** agently routers (`agents`, `requests`, `auth`) with schema DTOs.

## 2.3 FastAPI

- ASGI framework; Pydantic models = validation + OpenAPI docs for free.
  **Dependency injection** via `Depends()` (auth, db sessions, settings).
  Path/query/body params typed. Auto `/docs` (Swagger).

**Q: How does FastAPI dependency injection work?**
**A:** You declare a dependency callable and add `Depends(fn)` to a route; FastAPI
resolves it per-request, caches within the request, and injects the result —
used for DB sessions, current-user from JWT, settings. Clean and testable.

**Proof:** agently `api/main.py`, `api/auth.py`, routers.

## 2.4 Authentication

- **JWT**: signed token (header.payload.signature), stateless, verified per
  request; put user id + roles in claims, short expiry + refresh tokens.
  Passwords **hashed** (bcrypt), never stored plaintext. AuthN (who) vs AuthZ
  (what you're allowed).

**Q: Why JWT over server sessions?**
**A:** Stateless — no session store to scale/replicate; the signature proves
integrity. Trade-off: can't easily revoke before expiry, so keep expiries short
+ use refresh tokens.

**Proof:** agently uses `python-jose` (JWT) + `passlib[bcrypt]`.

## 2.5 Middleware

- Code that runs on every request/response around handlers: CORS, auth, logging,
  timing, error translation, rate limiting. Order matters (it's a chain/onion).

**Q: A use for middleware?**
**A:** Cross-cutting concerns — e.g. attach a request id + log latency for every
request, or enforce CORS, without touching each route.

## 2.6 Background tasks

- Don't block the request for slow work. FastAPI `BackgroundTasks` for light
  fire-and-forget; **Celery + Redis/broker** for real distributed jobs
  (retries, scheduling, scaling workers). Producer (API) enqueues → worker runs.

**Q: FastAPI BackgroundTasks vs Celery?**
**A:** BackgroundTasks runs in the same process after the response — fine for
sending an email. Celery is a separate worker tier with a broker → durable,
retryable, scalable; use it for long/critical jobs like running an agent.

**Proof:** agently `workers/celery_app.py` + `tasks.py` (Redis broker).

## 2.7 WebSockets  ⚠️ your likely gap → hands-on in M2

- Full-duplex, persistent connection over one TCP socket (vs HTTP's
  request/response). Server can push. Used for chat, live token streaming,
  notifications. FastAPI: `@app.websocket("/ws")`, `await ws.accept()`, loop on
  `receive_text`/`send_text`.
- **Note:** LLM token streaming is often done with **SSE / chunked
  `StreamingResponse`** (simpler, one-way) rather than full WebSockets. Know both.

**Q: WebSocket vs SSE for streaming LLM tokens?**
**A:** SSE (server-sent events) is one-way server→client over HTTP, dead simple —
perfect for streaming tokens. WebSockets are full-duplex, needed when the client
also streams up (voice, collaborative). I'll build the streaming path in M2.

---

# PART 3 · DATABASES — split "memory" from "knowledge"

> Your phrase "databases for memory and knowledge" is really **two jobs**:

## 3.1 Memory = state & history (you HAVE this)

- **PostgreSQL** — relational source of truth; ACID, transactions, indexes,
  foreign keys. ORM: **SQLModel** (Pydantic + SQLAlchemy) + **Alembic**
  migrations. *(agently)*
- **Redis** — in-memory cache / broker / rate-limit / ephemeral state. *(agently
  Celery)*
- **SQLite** — embedded, zero-config local persistence. *(social-intel post
  records + analytics)*

**Q: When Redis vs Postgres?** **A:** Postgres = durable relational truth;
Redis = fast ephemeral cache/queue/session. Different jobs, often both.

**Q: Why migrations (Alembic)?** **A:** Versioned, reviewable, reversible schema
changes so DB structure evolves with code across environments.

## 3.2 Knowledge = retrieval (this is M3 — your real new learning)

- **Vector DB / pgvector** — store embeddings, query by semantic similarity
  (cosine/L2). This is the substrate of **RAG**. You have **not** built this yet.
- Key ideas you'll learn in M3: embeddings, chunking, similarity search, hybrid
  (keyword + vector), re-ranking, retrieval evaluation.

**Q: Vector DB vs relational DB?**
**A:** Relational answers exact/structured queries; a vector DB answers "what's
*semantically* nearest" over embeddings — how you retrieve relevant context for
an LLM. I'm building this in M3 on Postgres + pgvector (one DB for both).

---

## Interview-readiness checklist

- [ ] Python: async vs threads vs processes · GIL · Pydantic v1↔v2 · mutable defaults
- [ ] Backend: FastAPI DI · JWT vs sessions · middleware use · Celery vs BackgroundTasks
- [ ] Streaming: SSE vs WebSocket (finish in M2)
- [ ] DB: Postgres vs Redis · migrations · **vector vs relational** (finish in M3)

Each box = you can answer out loud in <60s AND point to your code.
