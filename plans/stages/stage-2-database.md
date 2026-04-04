# Stage 2 — Database: Real Data with PostgreSQL

> **Goal:** Connect FastAPI to PostgreSQL. Build your first real CRUD feature: User Profile.

---

## What you'll build

A User Profile API:
- `GET /api/v1/users/me` — get the profile
- `PATCH /api/v1/users/me` — update the profile (name, settings)

And the React page that displays and edits it.

---

## New concepts

### 1. SQLAlchemy (async) — FastAPI's way to talk to databases

**Keywords:** `SQLAlchemy`, `ORM`, `async session`, `model`

You know Django ORM. SQLAlchemy is the same idea, just more explicit.

| Django ORM | SQLAlchemy |
|-----------|-----------|
| `class User(models.Model)` | `class User(Base)` |
| `User.objects.get(id=1)` | `await session.get(User, 1)` |
| `user.save()` | `session.add(user); await session.commit()` |
| `makemigrations` / `migrate` | `alembic revision --autogenerate` / `alembic upgrade head` |

**Why not Django ORM?** Django ORM is sync-only. FastAPI is async. SQLAlchemy 2.x has full async support.

**The async session pattern:**
```python
async with async_session() as session:
    user = await session.get(User, user_id)
    user.name = "New Name"
    await session.commit()
```

---

### 2. Alembic — database migrations

**Keyword:** `Alembic`, `migration`, `schema`

Same concept as Django's `makemigrations` + `migrate`, just two separate steps:

```bash
# 1. Generate migration file from your model changes
alembic revision --autogenerate -m "add users table"

# 2. Apply it to the database
alembic upgrade head
```

**Why migrations matter:** Your database schema is code. You can track changes in git, roll back mistakes, and share schema changes with teammates.

---

### 3. Repository Pattern

**Keyword:** `Repository pattern`, `separation of concerns`

This is a design pattern your docs require. It feels like extra work at first, but it pays off in Stage 3+.

```
Router (HTTP layer) → Service (business logic) → Repository (database queries)
```

- **Router:** Handles HTTP in/out. Knows nothing about the database.
- **Service:** Business logic (validation, combining data). Knows nothing about HTTP.
- **Repository:** Only talks to the database. No business logic.

**Django comparison:** Django views often mix all three. FastAPI enforces separation.

```python
# repository.py — only database operations
class UserRepository:
    async def get_by_id(self, session, user_id: UUID) -> User | None:
        return await session.get(User, user_id)

# service.py — business logic
class UserService:
    def __init__(self, repo: UserRepository):
        self.repo = repo

    async def get_profile(self, session, user_id: UUID) -> UserOut:
        user = await self.repo.get_by_id(session, user_id)
        if not user:
            raise HTTPException(status_code=404)
        return UserOut.model_validate(user)

# router.py — HTTP
@router.get("/users/me")
async def get_profile(service: UserServiceDep) -> UserOut:
    return await service.get_profile(...)
```

---

### 4. Pydantic Schemas — In vs Out

**Keywords:** `schema`, `request body`, `response model`

You'll have two Pydantic models for every feature:

```python
# What comes IN from the client (for PATCH)
class UserUpdate(BaseModel):
    name: str | None = None
    display_name: str | None = None

# What goes OUT to the client (always)
class UserOut(BaseModel):
    id: UUID
    name: str
    created_at: datetime

    model_config = ConfigDict(from_attributes=True)  # converts SQLAlchemy model → Pydantic
```

**Why separate?** You never want to accidentally return internal fields (password hashes, internal IDs, etc.) to the client. The `Out` schema is your security boundary.

---

### 5. Dependency Injection — FastAPI's superpower

**Keywords:** `Depends()`, `dependency injection`

FastAPI's `Depends()` is like Django's middleware, but surgical — you inject exactly what each route needs.

```python
# Get a database session injected automatically
async def get_db_session():
    async with AsyncSession(engine) as session:
        yield session  # ← "yield" gives the session, cleanup happens after

DBSession = Annotated[AsyncSession, Depends(get_db_session)]

@router.get("/users/me")
async def get_profile(session: DBSession):
    # session is automatically created and cleaned up
    ...
```

You never manually create or close a session. FastAPI handles it.

---

### 6. Docker for PostgreSQL (just the database)

This is the first time Docker is actually useful. Instead of installing PostgreSQL on Windows (painful), run:

```bash
docker run --name ai-postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=ai_assistant \
  -p 5432:5432 \
  -d postgres:16
```

One command, PostgreSQL is running. No installation, no configuration files.

**Note:** This is "Docker for one container," not full Docker Compose yet. That's Stage 6.

---

### 7. UUID vs Integer IDs

**Keyword:** `UUID`

Your docs use UUIDs as primary keys, not auto-increment integers. Why?

- Integers are guessable: `/users/1`, `/users/2`, `/users/3`
- UUIDs are not: `/users/f47ac10b-58cc-4372-a567-0e02b2c3d479`
- For a personal app this matters less, but it's good practice

```python
import uuid
from sqlalchemy import UUID

class User(Base):
    id: Mapped[uuid.UUID] = mapped_column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
```

---

### 8. TypeScript — more patterns you'll need

**Keywords:** `type assertion`, `optional chaining`, `nullish coalescing`

```typescript
// Optional chaining — safe access on possibly-null values
const name = user?.profile?.name   // Vue equivalent: user?.profile?.name

// Nullish coalescing — default value if null/undefined
const displayName = user?.name ?? 'Anonymous'

// Type assertion — tell TypeScript "trust me, this is X type"
const data = response as UserProfile

// Partial<T> — all fields optional (useful for update forms)
type UserUpdate = Partial<UserProfile>
```

---

## What to build (step by step)

### Step 1 — Start PostgreSQL with Docker
```bash
docker run --name ai-postgres \
  -e POSTGRES_PASSWORD=password \
  -e POSTGRES_DB=ai_assistant \
  -p 5432:5432 \
  -d pgvector/pgvector:pg16
```

**Why `pgvector/pgvector:pg16` instead of `postgres:16`?** You'll need the pgvector extension in Stage 4 for memory embeddings. Using the right image now avoids re-creating the container later.

### Step 2 — Install new backend deps
```bash
cd backend
uv add sqlalchemy asyncpg alembic psycopg2-binary
```

### Step 3 — Create `src/common/database/` 
- `__init__.py`
- `base.py` — declarative base, `TimestampMixin`
- `session.py` — async engine, session factory, `get_db` dependency

### Step 4 — Create `src/features/user/` 
- `models.py` — `User` SQLAlchemy model
- `schemas.py` — `UserOut`, `UserUpdate` Pydantic models
- `repository.py` — `UserRepository` class
- `service.py` — `UserService` class
- `router.py` — GET/PATCH endpoints

### Step 5 — Alembic setup
```bash
alembic init alembic
alembic revision --autogenerate -m "create users table"
alembic upgrade head
```

### Step 5b — Auto-seed the default user
Since this is a single-user app, all queries assume a user exists. Add a **lifespan event** to `main.py` that creates a default user on first startup if the `users` table is empty:

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI):
    # On startup: seed default user if none exists
    async with async_session() as session:
        user = await session.execute(select(User).limit(1))
        if not user.scalar():
            session.add(User(username="admin"))
            await session.commit()
    yield

app = FastAPI(lifespan=lifespan)
```

This is idempotent — running it multiple times won't create duplicates.

### Step 6 — Frontend: User Profile page
- `ProfilePage.tsx` — displays and edits the profile
- `useUser.ts` — custom hook that fetches `/api/v1/users/me`
- React Router route for `/profile`

---

## Done when

- [ ] PostgreSQL is running via Docker
- [ ] `alembic upgrade head` creates the `users` table
- [ ] `GET /api/v1/users/me` returns a user profile
- [ ] `PATCH /api/v1/users/me` updates name/settings
- [ ] React profile page displays and edits data
- [ ] You can explain the Router → Service → Repository flow
- [ ] You understand why you have separate `UserIn`/`UserOut` schemas
- [ ] You've used `Depends()` at least once and understand what it does

---

## Keywords for this stage

`SQLAlchemy`, `async session`, `Alembic`, `migration`, `Repository pattern`, `Pydantic schema`, `Depends()`, `UUID`, `CRUD`, `Docker run`

---

## Next: [Stage 3 — Chat + LLM](stage-3-chat-llm.md)
