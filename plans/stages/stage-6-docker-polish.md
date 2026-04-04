# Stage 6 — Docker + Polish

> **Goal:** Everything runs with one command. The app is clean, consistent, and ready to show off.

---

## What you'll build

A single `docker-compose.yml` that runs all services together:

```bash
docker compose up
# → PostgreSQL, Redis, FastAPI backend, React frontend, Celery worker — all running
```

---

## New concepts

### 1. Dockerfile — packaging your app

**Keywords:** `Dockerfile`, `image`, `container`, `layer`

A Dockerfile is a recipe for building a container image.

**Backend Dockerfile:**
```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Copy dependency files first (layer caching)
COPY pyproject.toml uv.lock ./
RUN pip install uv && uv sync --frozen

# Copy source code
COPY src/ ./src/

CMD ["uv", "run", "uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

**Frontend Dockerfile** (multi-stage build):
```dockerfile
# Stage 1: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package.json pnpm-lock.yaml ./
RUN npm install -g pnpm && pnpm install --frozen-lockfile
COPY . .
RUN pnpm build  # outputs to /app/dist

# Stage 2: Serve
FROM nginx:alpine
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

**Multi-stage build:** The final image only contains Nginx + the built files. No Node.js, no node_modules. Tiny and fast.

---

### 2. Docker Compose — orchestrating everything

**Keywords:** `docker compose`, `service`, `volume`, `network`, `depends_on`

```yaml
# docker-compose.yml
services:
  db:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ai_assistant
    volumes:
      - postgres_data:/var/lib/postgresql/data  # persist data between restarts
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7-alpine

  backend:
    build: ./backend
    env_file: .env
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy  # wait for DB to be ready

  worker:
    build: ./backend
    command: uv run celery -A src.worker.celery_app worker --loglevel=info
    env_file: .env
    depends_on:
      - db
      - redis

  beat:
    build: ./backend
    command: uv run celery -A src.worker.celery_app beat --loglevel=info
    env_file: .env
    depends_on:
      - redis

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend

volumes:
  postgres_data:
```

**Key concepts:**
- `volumes` — data persists when containers restart (otherwise DB data is lost!)
- `depends_on` — start order, optionally wait for health check
- `env_file` — load environment variables from a file
- All services share a Docker network by default — they talk to each other by service name (`db`, `redis`, etc.)

---

### 3. Environment management

**Keywords:** `.env`, `.env.example`, `environment variables`

Never hardcode config. Use environment variables for anything that changes between dev/prod.

```
# .env (never commit this)
DATABASE_URL=postgresql+asyncpg://postgres:password@db:5432/ai_assistant
REDIS_URL=redis://redis:6379/0
APP_NAME=AI Assistant
DEBUG=false

# .env.example (commit this — shows what variables are needed, no real values)
DATABASE_URL=postgresql+asyncpg://user:password@localhost:5432/ai_assistant
REDIS_URL=redis://localhost:6379/0
APP_NAME=AI Assistant
DEBUG=true
```

**Note:** In Docker, `localhost` doesn't work inside containers. The hostname is the service name from `docker-compose.yml` (e.g., `db` instead of `localhost`).

---

### 4. Nginx — serving the frontend

**Keyword:** `Nginx`, `reverse proxy`, `static files`

In development, Vite serves your React app. In production, you build React to static files and serve them with Nginx.

Nginx also acts as a **reverse proxy** — routes `/api/` requests to the backend:

```nginx
server {
    listen 80;

    # Serve React static files
    location / {
        root /usr/share/nginx/html;
        try_files $uri /index.html;  # needed for React Router
    }

    # Proxy /api/ to FastAPI backend
    location /api/ {
        proxy_pass http://backend:8000;
    }
}
```

This replaces the Vite dev proxy you used in development.

---

### 5. Polish checklist

Beyond Docker, "polish" means:

**Backend:**
- [ ] All endpoints return consistent `{ data, message }` / `{ error: { code, message } }` format
- [ ] Error handlers return proper error codes (not raw 500s)
- [ ] Sensitive data (API keys) is encrypted with Fernet
- [ ] Pagination on list endpoints

**Frontend:**
- [ ] Loading states on all async operations
- [ ] Error states (what happens when API is unreachable)
- [ ] Responsive layout (works on smaller screens)
- [ ] Empty states (what does the page look like with no data?)

**Both:**
- [ ] `README.md` with setup instructions
- [ ] `.env.example` is complete

---

## What to build (step by step)

### Step 1 — Backend Dockerfile
Write `backend/Dockerfile`. Test: `docker build -t ai-backend backend/`

### Step 2 — Frontend Dockerfile + nginx.conf
Write `frontend/Dockerfile` and `frontend/nginx.conf`. Test: `docker build -t ai-frontend frontend/`

### Step 3 — docker-compose.yml
Write at project root. Test: `docker compose up`

### Step 4 — Run migrations in Docker
```bash
docker compose run --rm backend uv run alembic upgrade head
```

### Step 5 — Polish pass
Go through every page in the frontend. Does it handle errors? Empty states? Loading?

### Step 6 — Write README.md
```markdown
## Quick Start
1. Clone the repo
2. Copy `.env.example` to `.env` and fill in values
3. `docker compose up`
4. Open http://localhost
```

---

## Done when

- [ ] `docker compose up` starts everything
- [ ] App works at `http://localhost` (not localhost:5173)
- [ ] Database data persists when you `docker compose down` and `docker compose up` again
- [ ] README explains how to set it up from scratch
- [ ] You understand the difference between dev setup (Vite + uvicorn) and prod setup (Nginx + Docker)

---

## You've shipped it.

The app is done. Here's what you've learned:

| Topic | Where you learned it |
|-------|---------------------|
| FastAPI, Pydantic, async/await | Stage 1–2 |
| SQLAlchemy, Alembic, Repository pattern | Stage 2 |
| LLM API, SSE streaming | Stage 3 |
| RAG, embeddings, pgvector | Stage 4 |
| Celery, Redis, background jobs | Stage 4–5 |
| TypeScript, React hooks, Zustand | Stage 1–3 |
| Docker, Docker Compose, Nginx | Stage 6 |

---

## What's next (after Stage 6)

- Add Ollama model management UI (already in the API spec)
- Add LLM provider switching (OpenAI, Anthropic, etc.)
- Add WebSockets for real-time notifications (instead of polling)
- Write tests (pytest for backend, Vitest for frontend)
- Add a CI/CD pipeline (GitHub Actions)
