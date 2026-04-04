# ARCHITECTURE.md — Backend (Feature-based)

## 1. System Overview

A modular monolith built with FastAPI, designed for a single-user self-hosted AI assistant. Each feature is a self-contained module that can be extracted into a separate service later.

```mermaid
graph TD
    Client["React Dashboard"]

    subgraph Backend["FastAPI Backend"]
        MW["Middleware<br/>(logging, CORS, timing)"]
        API["Routers"]

        subgraph Features
            USER["user/"]
            PERS["personality/"]
            CHAT["chat/"]
            MEM["memory/"]
            SCHED["scheduler/"]
            NOTIF["notification/"]
            LLM["llm/"]
        end

        COMMON["common/<br/>(DB, schemas, utils)"]
    end

    subgraph Workers["Celery Workers"]
        EMB["Embedding tasks"]
        SUM["Summarization tasks"]
        REM["Reminder polling"]
    end

    DB[("PostgreSQL<br/>+ pgvector")]
    REDIS[("Redis<br/>(broker + cache)")]
    OLLAMA["Ollama / OpenAI API"]
    EMAIL["SMTP / Email"]

    Client -->|HTTP / SSE| MW --> API
    API --- Features
    Features --- COMMON
    COMMON -->|async| DB
    Features -->|enqueue| REDIS
    REDIS -->|consume| Workers
    Workers -->|async| DB
    CHAT -->|stream| OLLAMA
    LLM -->|route| OLLAMA
    Workers -->|embed| OLLAMA
    NOTIF --> EMAIL
    REM -->|trigger| NOTIF
```

**Why feature-based monolith:**
- Each feature = 1 Python package with its own router, service, repository, models, schemas
- Features communicate via dependency injection (`Depends()`) or Celery tasks — never direct internal imports
- Any feature can be extracted to a standalone FastAPI service by replacing `Depends()` with HTTP/gRPC calls

---

## 2. Folder Structure

```
src/
├── main.py                          # FastAPI app bootstrap, mount routers
├── config/
│   └── settings.py                  # pydantic-settings BaseSettings (.env)
├── common/
│   ├── database/
│   │   ├── session.py               # create_async_engine, get_db dependency
│   │   ├── base.py                  # DeclarativeBase, TimestampMixin
│   │   └── mixins.py                # SoftDeleteMixin, IDMixin
│   ├── middleware/
│   │   ├── logging.py               # request/response logging
│   │   └── timing.py                # X-Process-Time header
│   ├── dependencies/
│   │   └── common_deps.py           # get_db, get_settings
│   ├── schemas/
│   │   ├── base.py                  # BaseSchema (ConfigDict)
│   │   ├── response.py              # SuccessResponse[T], PaginatedResponse[T]
│   │   └── pagination.py            # PaginationParams
│   ├── exceptions/
│   │   └── handlers.py              # global exception handlers
│   └── utils/
│       ├── encryption.py            # Fernet encrypt/decrypt for API keys
│       ├── datetime_helpers.py      # timezone-aware utilities
│       └── text.py                  # truncate, slugify
├── worker/
│   ├── celery_app.py                # Celery instance + config
│   └── tasks/
│       ├── memory_tasks.py          # extract_memories, generate_embedding
│       ├── summary_tasks.py         # summarize_conversation
│       └── reminder_tasks.py        # poll_pending_reminders
├── features/
│   ├── user/                        # profile, settings
│   ├── personality/                 # AI personalities CRUD
│   ├── chat/                        # conversations, messages, SSE streaming
│   ├── memory/                      # short-term + long-term RAG (pgvector)
│   ├── scheduler/                   # tasks, reminders, recurrence
│   ├── notification/                # in-app + email delivery
│   └── llm/                         # provider config, model routing
└── tests/
    ├── conftest.py                  # shared fixtures (async engine, test DB)
    └── factories/                   # model factories for testing
```

---

## 3. Feature Anatomy

### Simple feature — `user/`
```
features/user/
├── __init__.py
├── router.py                # GET/PATCH /users/me
├── service.py               # profile logic
├── repository.py            # user queries
├── models.py                # User model
├── schemas.py               # UserResponse, UserUpdate
├── types.py                 # (empty for now)
├── tests/
│   ├── test_router.py
│   └── test_service.py
└── CONTEXT.md
```

### Complex feature — `chat/`
```
features/chat/
├── __init__.py
├── router.py                # CRUD conversations + POST /chat (SSE stream)
├── service.py               # orchestrates: personality → context → LLM → stream
├── stream.py                # async generator for SSE streaming
├── repository.py            # conversation + message queries
├── models.py                # Conversation, Message
├── schemas.py               # ChatRequest, MessageResponse, ConversationResponse
├── dependencies.py          # get_chat_service (composes personality + llm)
├── types.py                 # RoleEnum (user/assistant/system)
├── tests/
│   ├── test_router.py
│   └── test_service.py
└── CONTEXT.md
```

### Multi-entity feature — `scheduler/`
```
features/scheduler/
├── __init__.py
├── router.py                # /tasks + /reminders endpoints
├── services/
│   ├── task_service.py
│   └── reminder_service.py
├── repositories/
│   ├── task_repository.py
│   └── reminder_repository.py
├── models.py                # Task, Reminder
├── schemas.py               # TaskCreate, TaskResponse, ReminderCreate, ...
├── types.py                 # PriorityEnum, StatusEnum, recurrence constants
├── tests/
└── CONTEXT.md
```

---

## 4. Request Flow

```mermaid
graph LR
    REQ["HTTP Request"]
    MW["Middleware<br/>(logging, CORS)"]
    DEP["Dependencies<br/>(get_db, get_settings)"]
    RTR["Router<br/>(validate, route)"]
    SVC["Service<br/>(business logic)"]
    REPO["Repository<br/>(SQLAlchemy queries)"]
    DB[("PostgreSQL")]
    RES["Response<br/>(Pydantic schema)"]

    REQ --> MW --> DEP --> RTR --> SVC --> REPO --> DB
    DB --> REPO --> SVC --> RTR --> RES
```

**Layer responsibilities:**

| Layer        | Does                                              | Does NOT                        |
|--------------|---------------------------------------------------|---------------------------------|
| Middleware   | Logging, CORS, timing header                      | Touch business logic            |
| Dependencies | Inject DB session, settings, current user          | Contain logic                   |
| Router       | Validate input (Pydantic), call service, return    | Query DB, contain logic         |
| Service      | Business logic, orchestrate repos, transactions    | Know about HTTP status codes    |
| Repository   | SQLAlchemy queries, raw DB access                  | Contain business rules          |

### Example flow — Chat with streaming

```
1. POST /api/chat/conversations/{id}/messages
   Body: { "content": "Remind me to exercise at 7am" }

2. Middleware logs request

3. Router validates ChatRequest schema

4. ChatService:
   a. Load conversation + recent messages       ← ChatRepository
   b. Load active personality                   ← PersonalityService (injected)
   c. Retrieve relevant long-term memories      ← MemoryService (injected)
   d. Build prompt (system + memories + history + user message)
   e. Stream response from LLM                  ← LLMService (injected)
   f. Save user message + assistant response    ← ChatRepository
   g. Enqueue background jobs                   ← Celery
      - memory_tasks.extract_memories(conversation_id)
      - summary_tasks.summarize_if_needed(conversation_id)

5. Return StreamingResponse (SSE: text/event-stream)
```

### Example flow — Reminder delivery

```
1. Celery beat triggers poll_pending_reminders every 60s

2. reminder_tasks.py:
   a. Query reminders WHERE is_sent=false AND remind_at <= now()
   b. For each reminder:
      - Create notification record                ← NotificationRepository
      - Send email if channel = 'email'           ← SMTP util
      - Mark reminder as sent (is_sent=true)
```

---

## 5. Cross-feature Communication

### Allowed methods

**1. Dependency injection (sync, same request):**
```python
# chat/dependencies.py
from src.features.llm.service import LLMService
from src.features.personality.service import PersonalityService
from src.features.memory.service import MemoryService

def get_chat_service(
    db: AsyncSession = Depends(get_db),
    llm: LLMService = Depends(),
    personality: PersonalityService = Depends(),
    memory: MemoryService = Depends(),
) -> ChatService:
    return ChatService(db, llm, personality, memory)
```

**2. Celery tasks (async, background):**
```python
# After saving a chat message in ChatService:
from src.worker.tasks.memory_tasks import extract_memories
extract_memories.delay(conversation_id=conv.id)
```

**3. Shared utilities (no feature logic):**
```python
from src.common.utils.encryption import encrypt, decrypt
from src.common.schemas.response import PaginatedResponse
```

### Forbidden
```python
# ❌ Direct internal import
from src.features.memory.repository import MemoryRepository

# ❌ Circular: chat imports memory, memory imports chat
# Fix: memory listens via Celery task, not direct import
```

### Feature dependency map

```mermaid
graph TD
    USER["user"]
    PERS["personality"]
    CHAT["chat"]
    MEM["memory"]
    SCHED["scheduler"]
    NOTIF["notification"]
    LLM["llm"]

    PERS -->|Depends| USER
    CHAT -->|Depends| PERS
    CHAT -->|Depends| LLM
    CHAT -->|Depends| MEM
    CHAT -.->|Celery| MEM
    SCHED -->|Depends| NOTIF

    style USER fill:#e8f5e9
    style LLM fill:#e8f5e9
    style NOTIF fill:#e8f5e9
```

Solid arrows = `Depends()` injection (sync). Dashed arrows = Celery task (async).
Green nodes = standalone features (no dependencies).

---

## 6. Common vs Worker

| common/                                  | worker/                                    |
|------------------------------------------|--------------------------------------------|
| Database session + base models           | Celery app instance + config               |
| Shared Pydantic schemas (responses)      | Memory extraction tasks                    |
| Global exception handlers                | Conversation summarization tasks           |
| Middleware (logging, timing)             | Reminder polling tasks                     |
| Utility functions (encryption, datetime) | Embedding generation tasks                 |
| Pagination helpers                       | Periodic cleanup (old memories, notifications) |

**Rule:** `common/` is imported by everything. `worker/` is never imported by features — features only call `.delay()` on task references.

---

## 7. Configuration Management

**Single config source:** `config/settings.py`
```python
class Settings(BaseSettings):
    # App
    APP_NAME: str = "AI Assistant"
    DEBUG: bool = False

    # Database
    DATABASE_URL: str  # postgresql+asyncpg://...

    # Redis
    REDIS_URL: str = "redis://localhost:6379/0"

    # pgvector
    EMBEDDING_DIM: int = 768

    # LLM defaults
    DEFAULT_LLM_BASE_URL: str = "http://localhost:11434"
    DEFAULT_LLM_MODEL: str = "llama3.2"

    # Email (optional)
    SMTP_HOST: str | None = None
    SMTP_PORT: int = 587
    SMTP_USER: str | None = None
    SMTP_PASSWORD: str | None = None

    # Security
    FERNET_KEY: str  # for encrypting API keys in DB

    model_config = ConfigDict(env_file=".env")
```

**Rules:**
- Never commit `.env` — provide `.env.example` as template
- Access settings only via `Depends(get_settings)` or in `config/`
- Feature-specific constants live in that feature's `types.py`, not in settings
