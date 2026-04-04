# Stage 1 — Foundation: Hello World

> **Goal:** FastAPI and React are running. They talk to each other. You understand why every line exists.

---

## What you'll build

```
Browser → React (localhost:5173) → fetch('/api/v1/health') → FastAPI (localhost:8000) → JSON response → displayed on screen
```

Simple. But every future stage is just this loop with more layers.

---

## Concepts to learn (explain, then build)

### 1. What is FastAPI and why not Django?

You know Django. Here's the mental shift:

| | Django | FastAPI |
|--|--------|---------|
| Style | "Batteries included" — everything built in | Minimal core, you add what you need |
| Speed | Sync by default | Async by default |
| Data validation | Django Forms / DRF Serializers | **Pydantic** (Python type hints become validation) |
| Auto docs | No | Yes — `/docs` is free |
| Learning curve | More magic, less explicit | More explicit, less magic |

Coming from Django: FastAPI has no `models.py` connected to ORM by default, no `admin/`, no `manage.py`. It's just a function that handles HTTP. That's actually simpler.

---

### 2. Pydantic — your new best friend

**Keyword:** `Pydantic`

Pydantic turns Python type hints into validation. You'll use it everywhere.

```python
from pydantic import BaseModel

class User(BaseModel):
    name: str
    age: int
    email: str | None = None  # Optional field
```

If someone sends `age: "hello"`, Pydantic raises a validation error automatically. You never write `if not isinstance(age, int)` manually.

**Where it appears in FastAPI:**
- Request body validation (what the client sends)
- Response serialization (what you send back)
- Settings/config (Stage 2)

---

### 3. async/await — why it matters

**Keywords:** `async`, `await`, `event loop`, `coroutine`

You know JavaScript's async/await. Python's is identical in concept.

```python
# Sync — blocks. Nothing else runs while waiting.
def get_data():
    result = database.query(...)  # everything waits here
    return result

# Async — doesn't block. Other requests can run while waiting.
async def get_data():
    result = await database.query(...)  # yields control while waiting
    return result
```

**The mental model:** A restaurant with one waiter (the event loop). 
- Sync: waiter takes order, stands in kitchen waiting for food, then comes back. One table at a time.
- Async: waiter takes order, goes to next table while kitchen cooks, comes back when food is ready. Many tables at once.

**For now:** Just put `async def` before your route functions. You'll feel why it matters in Stage 3 (streaming).

**Important rule from your docs:** If a function does blocking work (like a slow calculation), use plain `def` — FastAPI runs it in a thread pool. Only use `async def` when you're calling other async functions with `await`.

---

### 4. CORS — why the browser says no

**Keyword:** `CORS`, `Same-Origin Policy`

Your browser has a security rule: JavaScript can only talk to the **same origin** (same domain + port) by default.

- React is on `localhost:5173`
- FastAPI is on `localhost:8000`

Different ports = different origins = **browser blocks the request.**

The fix: FastAPI tells the browser "hey, I allow requests from `localhost:5173`" via special HTTP headers. That's CORS middleware.

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],
    ...
)
```

**Vite proxy shortcut:** In development, we configure Vite to *proxy* `/api` requests to `localhost:8000`. This means the browser thinks it's talking to `localhost:5173` the whole time — so CORS never triggers. CORS middleware is still needed for when you deploy (frontend and backend on different servers).

---

### 5. TypeScript — what you're missing from JS

**Keywords:** `type`, `interface`, `generic`, `union type`

You know JS. TypeScript is JS + types that disappear at runtime.

```typescript
// JavaScript
function greet(name) {
  return "Hello " + name
}

// TypeScript
function greet(name: string): string {
  return "Hello " + name
}
```

Why bother? VSCode tells you when you pass the wrong type **before you run the code**. In a project with API responses, this saves enormous debugging time.

**The ones you'll use most in Stage 1:**

```typescript
// Describe an API response shape
interface HealthResponse {
  data: {
    status: string
    version: string
  }
  message: string
}

// Union type — either a string or null
type ErrorMessage = string | null

// Generic — useState with a type
const [health, setHealth] = useState<HealthResponse | null>(null)
```

---

### 6. React hooks — useEffect and useState

**Keywords:** `useState`, `useEffect`, `hook`, `re-render`

You touched React, know Vue. Here's the mapping:

| Vue | React |
|-----|-------|
| `data()` / `ref()` | `useState()` |
| `mounted()` | `useEffect(() => {}, [])` |
| `computed` | `useMemo` |
| `watch` | `useEffect` with dependencies |

```tsx
const [count, setCount] = useState(0)         // Vue: ref(0)
const [name, setName] = useState<string>('')  // typed useState
```

`useEffect` with empty `[]` = "run once when component mounts":

```tsx
useEffect(() => {
  // This runs once, like Vue's mounted()
  fetch('/api/v1/health').then(...)
}, [])  // ← empty array = run once only
```

---

## What to build (step by step)

### Step 1 — Run `/init-base`

In a Claude Code conversation:
```
/init-base
```

This scaffolds everything. Read each file it creates.

### Step 2 — Start the backend

```bash
# Terminal 1, from backend/ folder
uv run uvicorn src.main:app --reload
```

Open `http://localhost:8000/docs` — you'll see Swagger UI. Click "Try it out" on the health endpoint. This is free with FastAPI.

### Step 3 — Start the frontend

```bash
# Terminal 2, from frontend/ folder  
pnpm dev
```

Open `http://localhost:5173` — you should see the React app displaying the backend response.

### Step 4 — Break things intentionally

Learning exercise:
1. Stop the backend. Refresh the frontend. What do you see? Why?
2. Change the health endpoint to return `{"data": {"status": "degraded"}}`. Does the UI update?
3. Add a new field to the TypeScript interface that doesn't exist in the response. What does VSCode say?
4. Remove `async` from the route function. Does it still work? (It will — for now. Understand why.)

---

## Done when

- [ ] `GET http://localhost:8000/api/v1/health` returns JSON
- [ ] `http://localhost:8000/docs` shows Swagger UI
- [ ] `http://localhost:5173` shows the React page with the backend message
- [ ] You can explain CORS to yourself in one sentence
- [ ] You can explain what `async def` means vs `def`
- [ ] You know what Pydantic does
- [ ] You've seen a TypeScript type error in VSCode

---

## Keywords for this stage

Look these up in [learning/keywords.md](../learning/keywords.md):
`FastAPI`, `Pydantic`, `async/await`, `CORS`, `Uvicorn`, `Vite proxy`, `TypeScript interface`, `useState`, `useEffect`, `REST`, `HTTP status codes`

---

## Next: [Stage 2 — Database](stage-2-database.md)
