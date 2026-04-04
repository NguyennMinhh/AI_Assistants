# PROJECT-RULES.md — Backend (Feature-based)

## Tech Stack
- Language: Python 3.12
- Framework: FastAPI
- ORM: SQLAlchemy 2.x (async) + Alembic
- Database: PostgreSQL 16 + pgvector
- Task Queue: Celery + Redis
- Package Manager: uv
- LLM: Ollama / OpenAI-compatible API

---

## 1. Feature Structure

```
src/
├── features/
│   ├── user/            # profile, settings (no auth)
│   ├── personality/     # AI personalities CRUD, switching
│   ├── chat/            # conversations, messages, streaming
│   ├── memory/          # short-term summaries, long-term RAG (pgvector)
│   ├── scheduler/       # tasks, reminders, recurrence
│   ├── notification/    # in-app + email delivery
│   └── llm/             # provider config, model routing
├── common/
│   ├── database/        # session, base model, mixins
│   ├── middleware/       # request logging, timing
│   ├── dependencies/    # shared DI (get_db, get_current_user)
│   ├── schemas/         # PaginatedResponse, BaseSchema
│   └── utils/           # datetime helpers, encryption
├── worker/              # Celery tasks (reminders, memory jobs)
├── config/              # settings.py (pydantic-settings)
└── main.py
```

Each feature folder:
```
features/[feature]/
├── __init__.py
├── router.py            # API endpoints only
├── service.py           # business logic
├── repository.py        # DB queries (SQLAlchemy)
├── models.py            # SQLAlchemy ORM models
├── schemas.py           # Pydantic request/response schemas
├── dependencies.py      # feature-specific DI
├── types.py             # enums, type aliases, constants
├── tests/
│   ├── test_router.py
│   └── test_service.py
└── CONTEXT.md           # feature scope & decisions log
```

---

## 2. Naming Conventions

| Element            | Convention          | Example                                   |
|--------------------|---------------------|--------------------------------------------|
| Feature folders    | snake_case          | `user/`, `memory/`, `scheduler/`           |
| Files              | snake_case          | `chat_service.py`, `memory_repository.py`  |
| Classes            | PascalCase          | `ChatService`, `CreateTaskSchema`          |
| Functions/Methods  | snake_case          | `find_by_id`, `create_conversation`        |
| Variables          | snake_case          | `user_id`, `cart_items`                    |
| Constants          | UPPER_SNAKE_CASE    | `MAX_CONTEXT_TOKENS`, `MEMORY_DECAY_RATE`  |
| Pydantic schemas   | PascalCase + suffix | `TaskCreate`, `TaskUpdate`, `TaskResponse` |
| SQLAlchemy models  | PascalCase singular | `User`, `Conversation`, `Memory`           |
| Router tags        | kebab-case          | `tags=["chat"]`, `tags=["llm-providers"]`  |

---

## 3. Feature Rules

**Feature must be self-contained.** Each feature owns its router, service, repository, models, and schemas.

**No direct imports between features.** Cross-feature communication uses:
- Shared dependencies in `common/dependencies/`
- Service injection via FastAPI `Depends()`
- Celery tasks for async cross-feature work (e.g., chat triggers memory extraction)

**Feature boundaries:**
| Feature        | Owns                                      | Depends on         |
|----------------|-------------------------------------------|---------------------|
| user           | users table, profile settings              | —                   |
| personality    | personalities table, CRUD + switching      | user                |
| chat           | conversations, messages, streaming         | personality, llm    |
| memory         | memories table, embedding, RAG retrieval   | chat (via Celery)   |
| scheduler      | tasks, reminders                           | notification        |
| notification   | notifications table, email dispatch        | —                   |
| llm            | llm_providers table, model routing         | —                   |

```python
# ✅ DO: import from common
from src.common.dependencies import get_db
from src.common.schemas import PaginatedResponse

# ✅ DO: cross-feature via Depends injection
from src.features.llm.service import LLMService

class ChatService:
    def __init__(self, llm_service: LLMService = Depends()):
        self.llm = llm_service

# ❌ DON'T: reach into another feature's internals
from src.features.memory.repository import MemoryRepository  # WRONG
```

---

## 4. Code Patterns

### Response Format (Consistent wrapping)
```python
# All responses are wrapped — consistent for frontend parsing.

# Single item → { data: {...}, message: "..." }
@router.get("/{id}", response_model=SuccessResponse[TaskResponse])
async def get_task(id: UUID): ...

# List/paginated → { data: [...], meta: { page, limit, total, total_pages } }
@router.get("/", response_model=PaginatedResponse[TaskResponse])
async def list_tasks(page: int = 1, limit: int = 20): ...

# Mutations → { data: {...}, message: "..." }
@router.post("/", response_model=SuccessResponse[TaskResponse], status_code=201)
async def create_task(body: TaskCreate): ...
```

### Error Handling
```python
# ✅ DO: use FastAPI's HTTPException
from fastapi import HTTPException, status

async def get_task(self, task_id: UUID) -> Task:
    task = await self.repo.find_by_id(task_id)
    if not task:
        raise HTTPException(status_code=404, detail="Task not found")
    return task

# ✅ DO: custom exceptions for domain-specific errors in common/exceptions.py
class LLMProviderUnavailableError(HTTPException):
    def __init__(self, provider: str):
        super().__init__(status_code=503, detail=f"LLM provider '{provider}' is unavailable")
```

### Repository Pattern
```python
# ✅ DO: all DB queries live in repository
class MemoryRepository:
    async def find_similar(self, embedding: list[float], top_k: int = 5) -> list[Memory]:
        stmt = (
            select(Memory)
            .filter(Memory.is_active == True)
            .order_by(Memory.embedding.cosine_distance(embedding))
            .limit(top_k)
        )
        result = await self.session.execute(stmt)
        return list(result.scalars().all())

# ❌ DON'T: raw queries in service
class MemoryService:
    async def search(self, query: str):
        await self.db.execute(text("SELECT * FROM memories ..."))  # WRONG
```

### Logging
```python
import logging
logger = logging.getLogger(__name__)

# ✅ DO: log at service level with context
class ChatService:
    async def create_conversation(self, user_id: UUID) -> Conversation:
        logger.info("Creating conversation", extra={"user_id": user_id})

# ❌ DON'T: log in controllers or repositories
```

### Dependency Injection
```python
# ✅ DO: use Depends() for service composition
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession

class TaskService:
    def __init__(self, db: AsyncSession = Depends(get_db)):
        self.repo = TaskRepository(db)

@router.post("/")
async def create_task(body: TaskCreate, service: TaskService = Depends()):
    return await service.create(body)
```

---

## 5. Anti-patterns

| ❌ DON'T                                           | ✅ DO                                                |
|----------------------------------------------------|------------------------------------------------------|
| Business logic in routers                          | Routers call services, services contain logic         |
| SQLAlchemy queries in services                     | Queries in repositories only                          |
| `import` from another feature's `repository.py`    | Inject via `Depends()` at service level               |
| Hardcode config (`host="localhost"`)               | Use `pydantic-settings` + `.env`                      |
| Store API keys as plain text in DB                 | Encrypt with Fernet, decrypt at runtime               |
| Sync database calls (`Session`)                    | Always `AsyncSession` with `await`                    |
| `from sqlalchemy import create_engine`             | Use `create_async_engine` everywhere                  |
| Embed LLM provider logic in chat service           | Route through `llm/` feature service                  |
| Block event loop with CPU-heavy work               | Offload to Celery (embeddings, summarization)         |
| Catch-all `except Exception`                       | Catch specific exceptions, let 500s propagate         |

---

## 6. Git Workflow

**Branch naming:** `[type]/[feature]-[short-description]`
```
feature/chat-streaming-responses
feature/memory-pgvector-search
fix/scheduler-timezone-offset
refactor/llm-provider-routing
```

**Commit messages:** `[type]: [description]`
```
feat: add vector similarity search for long-term memory
fix: correct reminder timezone conversion
refactor: extract embedding logic to celery task
docs: add CONTEXT.md for memory feature
```

**Types:** `feat`, `fix`, `refactor`, `docs`, `test`, `chore`

---

## 7. Testing

- Framework: **pytest** + **pytest-asyncio** + **httpx** (async test client)
- Test files live inside each feature's `tests/` folder
- Naming: `test_[module].py` → `test_service.py`, `test_router.py`

```python
# Structure: Arrange → Act → Assert
@pytest.mark.asyncio
async def test_create_task_sets_default_priority(task_service, db_session):
    # Arrange
    schema = TaskCreate(title="Buy groceries")

    # Act
    task = await task_service.create(schema)

    # Assert
    assert task.priority == "medium"
    assert task.status == "pending"
```

**Coverage targets:**

| Layer        | Minimum |
|--------------|---------|
| Services     | 80%     |
| Routers      | 70%     |
| Repositories | 60%     |

Mock external deps: database (use test DB or SQLite), LLM calls, Redis, email.

---

## 8. FastAPI / SQLAlchemy Specifics

- **Schemas:** Pydantic v2 with `model_config = ConfigDict(from_attributes=True)` for ORM mode
- **Models:** SQLAlchemy 2.x `DeclarativeBase` + `Mapped[]` + `mapped_column()`
- **Async sessions:** always use `async with session.begin():` for transactions
- **Streaming:** use `StreamingResponse` with `async def generate()` for chat SSE
- **Celery tasks:** defined in `worker/tasks/` — import feature services inside task body to avoid circular imports
- **pgvector:** `from pgvector.sqlalchemy import Vector` — HNSW index created in Alembic migration
- **Config:** single `config/settings.py` using `pydantic-settings.BaseSettings` with `.env` file
