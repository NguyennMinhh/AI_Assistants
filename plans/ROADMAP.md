# AI Assistant — Learning Roadmap

> **Your profile:** Django basics, Vue background, JS-first, basic SQL, Ollama experience, 1–2h/day, side project  
> **Your goal:** Ship the app. Learn FastAPI, RAG, TypeScript, improve React, master AI tooling along the way.  
> **Approach:** Build first → understand why → repeat

---

## The 6 Stages

| Stage | What you build | What you learn |
|-------|---------------|----------------|
| [1 — Foundation](stages/stage-1-foundation.md) | Hello World: FastAPI + React talking to each other | FastAPI basics, async/await, TypeScript, CORS, Pydantic |
| [2 — Database](stages/stage-2-database.md) | User profile CRUD with real PostgreSQL | SQLAlchemy async, Alembic, Repository pattern, Pydantic schemas |
| [3 — Chat + LLM](stages/stage-3-chat-llm.md) | Real chat with Ollama streaming | SSE, React hooks, Zustand, LLM API, conversations/messages |
| [4 — RAG + Memory](stages/stage-4-rag-memory.md) | AI that remembers things | pgvector, embeddings, vector search, Celery, Redis, background tasks |
| [5 — Personalities + Scheduler](stages/stage-5-personalities-scheduler.md) | Custom AI personas + task reminders | CRUD mastery, cron jobs, Celery beat, notification system |
| [6 — Docker + Polish](stages/stage-6-docker-polish.md) | Everything in containers, prod-ready | Docker Compose, environment management, production patterns |

---

## Learning tracks running alongside

| Track | File | When to read |
|-------|------|-------------|
| Keywords & concepts glossary | [learning/keywords.md](learning/keywords.md) | When you hit an unfamiliar term |
| AI tooling (Claude Code, CLAUDE.md, skills) | [learning/ai-tooling.md](learning/ai-tooling.md) | Now, and revisit each stage |
| Daily pair-programming workflow | [learning/daily-workflow.md](learning/daily-workflow.md) | Read once before Stage 1, revisit anytime |

---

## How to use this roadmap

1. **One stage at a time.** Finish Stage 1 before reading Stage 2.
2. **Each stage has a "done when" checklist.** Don't move on until you can check every box.
3. **Keywords file is your dictionary.** Hit a term you don't know? It's probably in there.
4. **Ask Claude as your pair programmer.** Open a new conversation, say what stage you're on, and say "let's build the next piece."
5. **You will get stuck.** That's the job. Stuck = learning.

---

## Realistic timeline at 1–2h/day

| Stage | Estimated sessions | Notes |
|-------|-------------------|-------|
| 1 | 3–5 sessions | You're already mid-way through |
| 2 | 5–8 sessions | Database is where it clicks for most people |
| 3 | 6–10 sessions | Most exciting stage — you'll see the AI respond |
| 4 | 8–12 sessions | Hardest stage. RAG is new to most devs. Take your time. |
| 5 | 4–6 sessions | Patterns repeat from Stage 2, feels faster |
| 6 | 3–5 sessions | Docker will feel satisfying after the hard work |

No deadlines. No pressure. These are estimates, not grades.

---

## Current status

- [x] Docs written
- [x] `backend/` initialized with uv
- [x] `src/main.py` with health endpoint
- [ ] Stage 1 complete (frontend connected to backend)
- [ ] Stage 2 onwards

**Start here:** [Stage 1 — Foundation](stages/stage-1-foundation.md)
