# AI Tooling Guide — Claude Code, CLAUDE.md, Skills, and More

> How to use Claude Code like a power user. Most people use it like a chatbot. You can use it like a senior engineer on your team.

---

## The mental model

Claude Code is not a search engine. It's a **pair programmer** that:
- Reads your actual files
- Understands your project's context
- Can run commands
- Remembers context within a conversation

The better you describe what you want (and the more context you give), the better the output.

---

## CLAUDE.md — standing instructions

**What it is:** A file at the root of your project that Claude reads automatically at the start of every conversation. Think of it as a briefing document for a new team member.

**Where it lives:** `d:/MinhApp/Projects/AI_Assistants/CLAUDE.md`

**What to put in it:**
- What this project is
- Tech stack and versions
- Coding conventions that aren't obvious from reading the code
- What NOT to do (e.g., "never use requests library, always use httpx")
- How to run the project locally
- Any decisions you've made and why

**Example for your project:**
```markdown
# AI Assistant — Project Context

Personal AI assistant. Single user. Self-hosted. No auth.

## Stack
- Backend: Python 3.12, FastAPI, SQLAlchemy 2.x async, PostgreSQL 16 + pgvector, Celery + Redis
- Frontend: React 19, TypeScript, Vite, Tailwind, Zustand, React Router v6
- Package managers: uv (Python), pnpm (Node)

## Key conventions
- Feature-based monolith: each feature in `src/features/{feature}/`
- Each feature has: models.py, schemas.py, repository.py, service.py, router.py
- Response format: `{ "data": ..., "message": ... }` for single items
- Error format: `{ "error": { "code": "FEATURE_001", "message": "..." } }`
- Never use `requests` library — always `httpx` (async)
- All IDs are UUIDs, not integers
- Run backend: `uv run uvicorn src.main:app --reload` (from backend/)
- Run frontend: `pnpm dev` (from frontend/)
- Docs live in docs/ — read them before making architecture decisions
```

**Pro tip:** Update CLAUDE.md as you make decisions. "We decided to use X because Y" — future you (and Claude) will thank you.

---

## Skills — custom slash commands

**What they are:** Markdown files in `.claude/skills/{name}/SKILL.md` that Claude reads when you type `/{name}`.

**You already have:** `/init-base` — scaffolds the full project structure.

**Other skills you should create as you go:**

### `/new-feature`
When you want to scaffold a new backend feature following your exact patterns.

Prompt it should tell Claude:
1. Read `docs/BE-ARCHITECTURE.md` first
2. Ask what the feature name is
3. Create `src/features/{name}/` with all 5 files (models, schemas, repository, service, router)
4. Add router to `main.py`
5. Generate Alembic migration
6. Print what was created

### `/new-component`
Scaffold a React feature following your frontend architecture.

### `/explain-stage`
Explain what stage you're on and what you're about to build — gives Claude context fast.

### `/debug`
Tell Claude: "Read the error, look at the relevant file, diagnose before suggesting a fix. Do not just guess."

**How to create a skill:**
1. Create folder: `.claude/skills/{skill-name}/`
2. Create `SKILL.md` with YAML frontmatter + instructions
3. Type `/{skill-name}` in any conversation

---

## Hooks — automated actions

**What they are:** Shell commands that run automatically before/after Claude does something (creates a file, runs a bash command, etc.).

**Configured in:** `.claude/settings.local.json`

**Useful hooks for this project:**

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "echo 'File changed: check for lint errors'"
          }
        ]
      }
    ]
  }
}
```

More useful: run linter after every file edit:
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit",
        "hooks": [
          {
            "type": "command",
            "command": "cd backend && uv run ruff check src/ --fix"
          }
        ]
      }
    ]
  }
}
```

**For now:** Don't over-engineer hooks. Set them up when you feel the pain they'd solve.

---

## Memory system — what Claude remembers

Claude Code has a file-based memory at `~/.claude/projects/{project}/memory/`. It stores:
- What it has learned about you
- Feedback you've given
- Project context it should remember

**You don't manage this directly.** Just tell Claude things naturally ("remember that I prefer concise explanations") and it saves them.

---

## Effective prompting patterns

### Pattern 1: Give the context first
Bad: "Fix this error"
Good: "I'm in Stage 2 working on the User repository. I got this SQLAlchemy error: [error]. Here's the relevant file. What's wrong?"

### Pattern 2: Tell Claude what you know and don't know
"I understand that `Depends()` injects a session, but I don't understand why we use `yield` instead of `return`. Explain using the restaurant analogy."

### Pattern 3: Ask for the why, not just the what
"Why does SQLAlchemy need `async with session` instead of just `session = AsyncSession()`?"

### Pattern 4: Pair programming mode
"Let's build the Memory repository together. Read `docs/BE-ARCHITECTURE.md` first, then ask me what fields I want before writing any code."

### Pattern 5: The rubber duck
"I think I understand embeddings but I'm not sure. Let me explain it to you and you tell me if I'm wrong: [your explanation]"

### Pattern 6: Controlled complexity
"Show me the minimal working version first. I don't need the full implementation yet — just enough to see it work."

---

## Things Claude Code can do that most people don't use

**Read your entire codebase before answering:**
"Read all the files in `src/features/chat/` before answering."

**Run terminal commands for you:**
"Run the Alembic migration and tell me what tables were created."

**Cross-reference your docs:**
"Check `docs/API_SPEC.md` and tell me if this endpoint matches the spec."

**Catch things you missed:**
"Review this file for any violations of the patterns in `docs/BE-PROJECT-RULES.md`."

**Write tests:**
"Write pytest tests for the UserRepository. Read the actual repository file first."

**Explain your own code back to you:**
"I wrote this 3 days ago and don't remember why. Explain what this function does."

---

## When to start a new conversation vs. continue

**Start a new conversation when:**
- You're starting a new feature from scratch
- The previous conversation got confusing or went down a wrong path
- You want Claude to approach something fresh without prior context

**Continue the same conversation when:**
- You're debugging the same problem
- You're building on what was just created
- Context from earlier messages is needed

**Pro tip:** At the start of a new conversation, say: "I'm working on [project], Stage [N], building [feature]. Here's the current state: [brief summary]."

---

## Slash commands worth knowing

| Command | What it does |
|---------|-------------|
| `/init-base` | Scaffold the full project (your custom skill) |
| `/help` | Show available commands |
| `/clear` | Clear conversation context (start fresh) |
| `/compact` | Summarize context to save space |

You can create more with skills. Skills you might want to create:
- `/new-feature [name]` — scaffold a backend feature
- `/check-docs` — verify your code matches the architecture docs
- `/explain [topic]` — get a tailored explanation for your level

---

## The most important habit

**After each session, write a quick note to yourself** (or tell Claude):

> "We built the User repository today. SQLAlchemy sessions with `yield` still confusing. Next: Alembic migrations and running the first query."

This takes 30 seconds and is worth 20 minutes of re-orientation next time.
