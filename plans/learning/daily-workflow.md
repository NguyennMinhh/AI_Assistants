# Daily Workflow — How to Use 1–2 Hours Effectively

> You have 1–2 hours. Here's how to not waste them.

---

## The session structure (for building stages)

### 1. Orient (5 min)
Open the stage file you're on. Read the "done when" checklist. Decide what you're building today — one small thing, not the whole stage.

### 2. Read first, build second (10–15 min if new concept)
If you're about to use something you haven't seen before (e.g., `Depends()`, `useEffect`, `Celery`), read the explanation in the stage file first. Then open a Claude conversation and ask for a minimal working example.

### 3. Build with Claude as pair programmer (main session)
Open Claude Code. Say something like:

> "I'm in Stage 2, building the User repository. I've read the docs. Let's create `src/features/user/repository.py` together — show me each part as you write it and explain what it does."

Let Claude write. Read each line. If something is unclear, ask **immediately**:
> "Why does `yield` work here instead of `return`?"

Don't let confusion pile up.

### 4. Break things intentionally (10 min)
Pick one thing and deliberately break it:
- Delete an `await` and see what happens
- Remove the `Annotated` type and see what VSCode says
- Change a field name and trace the error

You'll remember it.

### 5. Commit and note (5 min)
```bash
git add -p   # stage changes interactively
git commit -m "feat: add user repository with get_by_id and update"
```

Write one sentence in a scratch note (Notion, txt file, anywhere):
> "Built User repo. `yield` in `get_db` is for cleanup — like a try/finally. Next: service layer."

---

## When you're stuck (not confused — actually stuck)

**Hierarchy:**
1. Read the error message carefully. The answer is usually in there.
2. Search the keywords file ([keywords.md](keywords.md)).
3. Ask Claude: "I got this error: [exact error]. Here's what I've tried: [what you tried]. What am I missing?"
4. If Claude's answer doesn't make sense, say: "That didn't work. Here's what happened: [result]."
5. If still stuck after 20 minutes: take a break. The answer often arrives when you stop forcing it.

**Don't:**
- Paste an error into Claude without trying to read it yourself first
- Accept an answer you don't understand ("just add this line" without knowing why)
- Spend more than 30 minutes on the same error without escalating

---

## Session types

Not every session needs to be "build something." Some valuable session types:

**Build session** (most common)
Add a new endpoint, component, or feature. Follows the structure above.

**Understand session**
You built something last time and don't fully get it. Spend the session asking Claude to explain until you do. No new code.
> "Explain dependency injection to me like I'm coming from Django. Use an analogy. Then show me 3 examples from different angles."

**Debug session**
Something broke. Focus entirely on the error. Read logs, add print statements, isolate the problem.

**Read session**
Open one of the architecture docs and just read it. Notice things you didn't understand before. Now that you've built Stage 1, `BE-ARCHITECTURE.md` will make more sense than when you first read it.

**Refactor session**
Go back to Stage 1 code after completing Stage 2 and clean it up using patterns you now know.

---

## Signs you should slow down

- You're copying code without knowing what it does
- You're skipping the "done when" checklist items
- Claude gave you 5 files and you accepted them all without reading
- You've been on the same bug for 2+ sessions

When these happen, **stop adding and start understanding.** The project will wait.

---

## Signs you should speed up

- The "done when" checkboxes feel trivially easy
- You're thinking "I already know this" for most of a stage
- You're bored

When this happens, go faster. The stage files are guardrails, not speed limits.

---

## Git discipline (good habit to build now)

Commit often. Small commits. This gives you a history to roll back to.

```bash
# One feature at a time
git commit -m "feat: add user repository"
git commit -m "feat: add user service and router"
git commit -m "fix: correct PATCH schema to use Optional fields"
```

If you break something and can't figure out why:
```bash
git diff   # see what changed
git stash  # undo all uncommitted changes
```

---

## How to use Claude for learning (not just building)

**Explain like I'm coming from Django/Vue:**
> "Explain SQLAlchemy's `async with session` pattern using a comparison to Django's ORM."

**Check your understanding:**
> "I think async/await works like this: [your explanation]. Is that right? What am I missing?"

**Get the minimal example:**
> "Show me the smallest possible FastAPI app that demonstrates dependency injection. Just enough to see the concept."

**Ask why, not just how:**
> "I know that I need to add `model_config = ConfigDict(from_attributes=True)` to Pydantic models that read from SQLAlchemy. But why? What problem does it solve?"

**Progressive complexity:**
> "Explain embeddings in one sentence. Then in one paragraph. Then in full detail."

---

## What not to ask Claude to do

- "Build me the entire [feature]" — you won't learn if you don't see it built piece by piece
- "Is this code correct?" — be specific: "Does this match the Repository pattern from the docs?"
- "What should I do next?" — you have this roadmap. Use it.

---

## Your setup checklist for every session

- [ ] Both terminals ready (backend in one, frontend in another)
- [ ] Backend running: `uv run uvicorn src.main:app --reload`
- [ ] Frontend running: `pnpm dev`
- [ ] VSCode has the correct Python interpreter selected (`.venv`)
- [ ] Stage file open to know what you're building
- [ ] Claude Code open for pair programming
