---
name: init-base
description: Scaffold the base project structure for the AI Assistants personal assistant app. Sets up backend (FastAPI + uv) and frontend (React + Vite + TypeScript + pnpm) from scratch, following the architecture in docs/. Safe to run on a partially-initialized project — skips files that already exist.
---

# init-base

Scaffold the base Hello World foundation for the AI Assistants project. Follow every step in order. Do not skip steps.

## Step 1 — Read the docs

Before touching any file or running any command, read these files in full:

- `backend/docs/BE-ARCHITECTURE.md`
- `backend/docs/BE-PROJECT-RULES.md`
- `frontend/docs/FE-ARCHITECTURE.md`
- `frontend/docs/FE-PROJECT-RULES.md`
- `01-share-docs/DATABASE.md`
- `01-share-docs/API_SPEC.md`

Internalize the conventions, folder structure, naming rules, and response formats. Every file you create must conform to them.

## Step 2 — Check what already exists

Use Glob/Bash to inspect the project root. Note which of the following already exist so you skip them later:

- `backend/` folder
- `backend/pyproject.toml`
- `backend/src/main.py`
- `backend/src/__init__.py`
- `backend/src/config/`
- `backend/src/common/`
- `frontend/` folder
- `frontend/package.json`
- `frontend/vite.config.ts`
- `frontend/src/App.tsx`
- `.gitignore`
- `.env.example`

**Rule:** Never overwrite a file that already exists. Only create what is missing.

## Step 3 — Scaffold the backend

### 3a. Initialize with uv (skip if `backend/pyproject.toml` exists)

Run from the project root:

```bash
uv init backend --python 3.12
```

Then install dependencies:

```bash
cd backend && uv add fastapi "uvicorn[standard]" python-dotenv pydantic-settings
```

### 3b. Create `backend/src/__init__.py` (if missing)

Empty file — signals to Python that `src` is a package.

### 3c. Create `backend/src/config/__init__.py` (if missing)

Empty file.

### 3d. Create `backend/src/config/settings.py` (if missing)

```python
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8")

    app_name: str = "AI Assistant"
    app_version: str = "0.1.0"
    debug: bool = True
    allowed_origins: list[str] = ["http://localhost:5173"]


settings = Settings()
```

### 3e. Create `backend/src/common/__init__.py` (if missing)

Empty file.

### 3f. Create `backend/src/common/middleware/__init__.py` (if missing)

Empty file.

### 3g. Create `backend/src/common/exceptions/__init__.py` (if missing)

Empty file.

### 3h. Create `backend/src/common/exceptions/handlers.py` (if missing)

```python
from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse


def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(Exception)
    async def unhandled_exception_handler(request: Request, exc: Exception) -> JSONResponse:
        return JSONResponse(
            status_code=500,
            content={
                "error": {
                    "code": "SYS_001",
                    "message": "An unexpected error occurred.",
                    "details": None,
                }
            },
        )
```

### 3i. Create `backend/src/main.py` (if missing)

Follow the API_SPEC.md response format: single item responses use `{ "data": ..., "message": ... }`.

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from src.config.settings import settings
from src.common.exceptions.handlers import register_exception_handlers

app = FastAPI(
    title=settings.app_name,
    version=settings.app_version,
    debug=settings.debug,
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.allowed_origins,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

register_exception_handlers(app)


@app.get("/api/v1/health")
async def health_check() -> dict:
    return {
        "data": {
            "status": "ok",
            "version": settings.app_version,
        },
        "message": f"Hello from {settings.app_name}!",
    }
```

### 3j. Update `backend/pyproject.toml` entrypoint (if not already set)

Add the FastAPI CLI entrypoint under `[tool.fastapi]`:

```toml
[tool.fastapi]
entrypoint = "src.main:app"
```

### 3k. Create `backend/.env` (if missing)

```
APP_NAME=AI Assistant
APP_VERSION=0.1.0
DEBUG=true
ALLOWED_ORIGINS=["http://localhost:5173"]
```

## Step 4 — Scaffold the frontend

### 4a. Initialize with pnpm + Vite (skip if `frontend/package.json` exists)

Run from the project root:

```bash
pnpm create vite frontend -- --template react-ts
cd frontend && pnpm install
```

Then install additional dependencies per the architecture docs:

```bash
pnpm add react-router-dom zustand zod
pnpm add -D tailwindcss @tailwindcss/vite
```

### 4b. Create `frontend/vite.config.ts` (overwrite the generated one)

Adds the `/api` proxy so all `fetch('/api/...')` calls go to the FastAPI backend without CORS issues in development.

```typescript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: {
    port: 5173,
    proxy: {
      '/api': {
        target: 'http://localhost:8000',
        changeOrigin: true,
      },
    },
  },
})
```

### 4c. Update `frontend/src/index.css` (if missing Tailwind import)

Replace its contents with:

```css
@import "tailwindcss";
```

### 4d. Create `frontend/src/App.tsx` (overwrite generated)

Calls the health endpoint on mount and displays the response.

```tsx
import { useEffect, useState } from 'react'

interface HealthResponse {
  data: {
    status: string
    version: string
  }
  message: string
}

export default function App() {
  const [health, setHealth] = useState<HealthResponse | null>(null)
  const [error, setError] = useState<string | null>(null)

  useEffect(() => {
    fetch('/api/v1/health')
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`)
        return res.json() as Promise<HealthResponse>
      })
      .then(setHealth)
      .catch((err: Error) => setError(err.message))
  }, [])

  return (
    <main className="min-h-screen flex flex-col items-center justify-center gap-4 bg-gray-950 text-white">
      <h1 className="text-4xl font-bold">AI Assistant</h1>

      {error && (
        <p className="text-red-400 text-sm">
          Backend unreachable: {error}
        </p>
      )}

      {health && (
        <div className="text-center text-gray-300 text-sm space-y-1">
          <p>{health.message}</p>
          <p>Status: <span className="text-green-400">{health.data.status}</span></p>
          <p>Version: {health.data.version}</p>
        </div>
      )}

      {!health && !error && (
        <p className="text-gray-500 text-sm animate-pulse">Connecting to backend…</p>
      )}
    </main>
  )
}
```

### 4e. Create `frontend/src/config/index.ts` (if missing)

```typescript
export const API_BASE_URL = '/api/v1'
```

## Step 5 — Root config files

### 5a. Create `.gitignore` at project root (if missing)

```
# Python
__pycache__/
*.py[cod]
*.pyo
.venv/
*.egg-info/
dist/
.env

# Node
node_modules/
dist/
.DS_Store

# IDE
.vscode/
*.code-workspace

# uv
.uv/
uv.lock
backend/uv.lock
```

### 5b. Create `.env.example` at project root (if missing)

```
# Backend
APP_NAME=AI Assistant
APP_VERSION=0.1.0
DEBUG=true
ALLOWED_ORIGINS=["http://localhost:5173"]

# Database (Stage 2)
# DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/ai_assistant

# Redis / Celery (Stage 3)
# REDIS_URL=redis://localhost:6379/0
```

## Step 6 — Verify the scaffold

After all files are created, print a tree of the key files created:

```
AI_Assistants/
├── .gitignore
├── .env.example
├── backend/
│   ├── .env
│   ├── pyproject.toml
│   └── src/
│       ├── __init__.py
│       ├── main.py
│       ├── config/
│       │   ├── __init__.py
│       │   └── settings.py
│       └── common/
│           ├── __init__.py
│           └── exceptions/
│               ├── __init__.py
│               └── handlers.py
└── frontend/
    ├── package.json
    ├── vite.config.ts
    └── src/
        ├── App.tsx
        ├── index.css
        └── config/
            └── index.ts
```

## Step 7 — Print start instructions

After scaffolding completes, output these exact instructions for the user:

---

**To start the backend** (Terminal 1, from `backend/` folder):
```bash
uv run uvicorn src.main:app --reload
```
Then open: http://localhost:8000/api/v1/health and http://localhost:8000/docs

**To start the frontend** (Terminal 2, from `frontend/` folder):
```bash
pnpm dev
```
Then open: http://localhost:5173

Both servers must be running at the same time.

---

## What to explain as you work

As you create each file, add a one-sentence comment to your output explaining what the file does and why it exists. Keep it brief — this project is for learning.
