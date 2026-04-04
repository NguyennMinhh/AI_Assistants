# DATABASE.md — Personal AI Assistant

## 1. Overview

| Item               | Value                                    |
|--------------------|------------------------------------------|
| Database           | PostgreSQL 16 + pgvector extension       |
| ORM                | SQLAlchemy 2.x (async)                   |
| Migration          | Alembic                                  |
| Vector dimension   | Default 768 (nomic-embed-text), configurable via `EMBEDDING_DIM` env var |
| Target             | Single-user, self-hosted                 |

**Naming conventions:**

| Element      | Convention                  | Example                        |
|--------------|-----------------------------|--------------------------------|
| Tables       | snake_case, plural          | `messages`, `llm_providers`    |
| Columns      | snake_case                  | `created_at`, `user_id`        |
| Foreign keys | `[singular_table]_id`       | `personality_id`, `task_id`    |
| Indexes      | `idx_[table]_[column(s)]`   | `idx_memories_embedding`       |
| Enums        | Stored as VARCHAR strings   | `'short_term'`, `'pending'`    |

---

## 2. Entities by Feature

### User Profile

> No auth system — single-user instance with a profile row for settings & preferences.
> **Auto-seed:** A default user row is created on first application startup (via FastAPI `lifespan` event) if the `users` table is empty.

**Table: `users`**

| Column     | Type          | Constraints              | Description                  |
|------------|---------------|--------------------------|------------------------------|
| id         | UUID          | PK, DEFAULT gen_random_uuid()     |                              |
| username   | VARCHAR(50)   | NOT NULL, UNIQUE         | Display name                 |
| email      | VARCHAR(255)  | NULLABLE                 | For email notifications      |
| avatar_url | VARCHAR(500)  | NULLABLE                 | Profile picture URL/path     |
| timezone   | VARCHAR(50)   | DEFAULT `'UTC'`          | Used by scheduler            |
| settings               | JSONB         | DEFAULT `'{}'`           | UI prefs, theme, locale      |
| active_personality_id  | UUID          | FK → personalities, NULLABLE | Currently selected AI personality |
| created_at             | TIMESTAMPTZ   | DEFAULT NOW()            |                              |
| updated_at             | TIMESTAMPTZ   | DEFAULT NOW()            |                              |

---

### Personality

**Table: `personalities`**

| Column        | Type          | Constraints              | Description                          |
|---------------|---------------|--------------------------|--------------------------------------|
| id            | UUID          | PK, DEFAULT gen_random_uuid()     |                                      |
| user_id       | UUID          | FK → users, NOT NULL     |                                      |
| name          | VARCHAR(100)  | NOT NULL                 | "Friendly Coder", "Strict Tutor"     |
| avatar_url    | VARCHAR(500)  | NULLABLE                 | Per-personality avatar               |
| system_prompt | TEXT          | NOT NULL                 | Full system prompt sent to LLM       |
| tone          | VARCHAR(50)   | DEFAULT `'friendly'`     | friendly / formal / playful / direct |
| traits        | JSONB         | DEFAULT `'[]'`           | `["curious","patient","humorous"]`   |
| temperature   | FLOAT         | DEFAULT `0.7`            | LLM temperature override             |
| is_active     | BOOLEAN       | DEFAULT TRUE             | Soft delete                          |
| created_at    | TIMESTAMPTZ   | DEFAULT NOW()            |                                      |
| updated_at    | TIMESTAMPTZ   | DEFAULT NOW()            |                                      |

---

### Chat

**Table: `conversations`**

| Column         | Type          | Constraints                  | Description                    |
|----------------|---------------|------------------------------|--------------------------------|
| id             | UUID          | PK, DEFAULT gen_random_uuid()         |                                |
| user_id        | UUID          | FK → users, NOT NULL         |                                |
| personality_id | UUID          | FK → personalities, NULLABLE | NULL = default personality     |
| title          | VARCHAR(255)  | NULLABLE                     | Auto-generated or user-set     |
| summary        | TEXT          | NULLABLE                     | Running summary for context    |
| is_archived    | BOOLEAN       | DEFAULT FALSE                |                                |
| created_at     | TIMESTAMPTZ   | DEFAULT NOW()                |                                |
| updated_at     | TIMESTAMPTZ   | DEFAULT NOW()                |                                |

**Table: `messages`**

| Column          | Type          | Constraints                    | Description                        |
|-----------------|---------------|--------------------------------|------------------------------------|
| id              | UUID          | PK, DEFAULT gen_random_uuid()           |                                    |
| conversation_id | UUID          | FK → conversations, NOT NULL   |                                    |
| role            | VARCHAR(20)   | NOT NULL                       | `user` / `assistant` / `system`    |
| content         | TEXT          | NOT NULL                       | Message body                       |
| token_count     | INTEGER       | NULLABLE                       | Tracked for cost / context mgmt    |
| model_used      | VARCHAR(100)  | NULLABLE                       | `llama3.2`, `gpt-4o`, etc.         |
| created_at      | TIMESTAMPTZ   | DEFAULT NOW()                  |                                    |

Indexes: `idx_messages_conversation_id` (conversation_id), `idx_messages_created_at` (created_at)

---

### Memory (pgvector)

> Unified table — `memory_type` distinguishes short-term summaries from long-term RAG knowledge.

**Table: `memories`**

| Column           | Type                | Constraints              | Description                               |
|------------------|---------------------|--------------------------|-------------------------------------------|
| id               | BIGINT              | PK, GENERATED ALWAYS     |                                           |
| user_id          | BIGINT              | FK → users, NOT NULL     |                                           |
| content          | TEXT                | NOT NULL                 | Raw memory text                           |
| summary          | VARCHAR(500)        | NULLABLE                 | One-line summary for display              |
| memory_type      | VARCHAR(20)         | NOT NULL                 | `short_term` / `long_term`                |
| source           | VARCHAR(20)         | NOT NULL                 | `chat` / `manual` / `system`              |
| source_id        | BIGINT              | NULLABLE                 | FK-like ref to conversation or message    |
| embedding        | VECTOR(*)           | NULLABLE                 | Dimension set by `EMBEDDING_DIM` env var  |
| importance_score | FLOAT               | DEFAULT `0.5`            | 0.0–1.0, used for retrieval ranking       |
| metadata         | JSONB               | DEFAULT `'{}'`           | Extra context: tags, entities, dates      |
| last_accessed_at | TIMESTAMPTZ         | NULLABLE                 | Updated on retrieval (for decay logic)    |
| is_active        | BOOLEAN             | DEFAULT TRUE             | Soft delete                               |
| created_at       | TIMESTAMPTZ         | DEFAULT NOW()            |                                           |
| updated_at       | TIMESTAMPTZ         | DEFAULT NOW()            |                                           |

Indexes:
- `idx_memories_embedding` — HNSW index on `embedding` column (cosine distance) for fast vector search
- `idx_memories_user_type` — (user_id, memory_type) for filtered retrieval
- `idx_memories_importance` — (importance_score DESC) for top-k selection

**pgvector note:** The `VECTOR(*)` dimension is set at migration time via the `EMBEDDING_DIM` environment variable (common values: 384, 768, 1536). Change requires re-migration + re-embedding.

---

### Scheduler

**Table: `tasks`**

| Column          | Type          | Constraints              | Description                                |
|-----------------|---------------|--------------------------|--------------------------------------------|
| id              | UUID          | PK, DEFAULT gen_random_uuid()     |                                            |
| user_id         | UUID          | FK → users, NOT NULL     |                                            |
| title           | VARCHAR(255)  | NOT NULL                 |                                            |
| description     | TEXT          | NULLABLE                 |                                            |
| due_at          | TIMESTAMPTZ   | NULLABLE                 | Deadline                                   |
| completed_at    | TIMESTAMPTZ   | NULLABLE                 | Set when status → completed                |
| priority        | VARCHAR(20)   | DEFAULT `'medium'`       | `low` / `medium` / `high` / `urgent`       |
| status          | VARCHAR(20)   | DEFAULT `'pending'`      | `pending` / `in_progress` / `done` / `cancelled` |
| is_recurring    | BOOLEAN       | DEFAULT FALSE            |                                            |
| recurrence_rule | VARCHAR(100)  | NULLABLE                 | Cron expression: `0 9 * * MON`             |
| created_at      | TIMESTAMPTZ   | DEFAULT NOW()            |                                            |
| updated_at      | TIMESTAMPTZ   | DEFAULT NOW()            |                                            |

Indexes: `idx_tasks_status_due` (status, due_at) for upcoming task queries

**Table: `reminders`**

| Column    | Type          | Constraints              | Description                    |
|-----------|---------------|--------------------------|--------------------------------|
| id        | UUID          | PK, DEFAULT gen_random_uuid()     |                                |
| user_id   | UUID          | FK → users, NOT NULL     |                                |
| task_id   | UUID          | FK → tasks, NULLABLE     | NULL = standalone reminder     |
| title     | VARCHAR(255)  | NOT NULL                 | Shown in notification          |
| remind_at | TIMESTAMPTZ   | NOT NULL                 | When to fire                   |
| is_sent   | BOOLEAN       | DEFAULT FALSE            |                                |
| sent_at   | TIMESTAMPTZ   | NULLABLE                 | Actual delivery time           |
| channel   | VARCHAR(20)   | DEFAULT `'in_app'`       | `in_app` / `email`            |
| created_at| TIMESTAMPTZ   | DEFAULT NOW()            |                                |

Indexes: `idx_reminders_pending` (is_sent, remind_at) for Celery polling

---

### Notifications

**Table: `notifications`**

| Column    | Type          | Constraints              | Description                          |
|-----------|---------------|--------------------------|--------------------------------------|
| id        | UUID          | PK, DEFAULT gen_random_uuid()     |                                      |
| user_id   | UUID          | FK → users, NOT NULL     |                                      |
| type      | VARCHAR(50)   | NOT NULL                 | `reminder` / `task_due` / `system`   |
| title     | VARCHAR(255)  | NOT NULL                 |                                      |
| body      | TEXT          | NULLABLE                 |                                      |
| is_read   | BOOLEAN       | DEFAULT FALSE            |                                      |
| sent_at   | TIMESTAMPTZ   | NULLABLE                 | NULL = not yet delivered             |
| created_at| TIMESTAMPTZ   | DEFAULT NOW()            |                                      |

Indexes: `idx_notifications_unread` (user_id, is_read) for badge count

---

### LLM Router

**Table: `llm_providers`**

| Column            | Type          | Constraints              | Description                          |
|-------------------|---------------|--------------------------|--------------------------------------|
| id                | UUID          | PK, DEFAULT gen_random_uuid()     |                                      |
| user_id           | UUID          | FK → users, NOT NULL     |                                      |
| name              | VARCHAR(100)  | NOT NULL                 | "Local Ollama", "OpenAI Production"  |
| provider_type     | VARCHAR(20)   | NOT NULL                 | `ollama` / `openai` / `custom`       |
| base_url          | VARCHAR(500)  | NOT NULL                 | `http://localhost:11434`             |
| api_key_encrypted | VARCHAR(500)  | NULLABLE                 | Encrypted at app level, NULL for Ollama |
| default_model     | VARCHAR(100)  | NOT NULL                 | `llama3.2`, `gpt-4o`                |
| is_default        | BOOLEAN       | DEFAULT FALSE            | Only one default per user            |
| is_active         | BOOLEAN       | DEFAULT TRUE             |                                      |
| created_at        | TIMESTAMPTZ   | DEFAULT NOW()            |                                      |
| updated_at        | TIMESTAMPTZ   | DEFAULT NOW()            |                                      |

---

## 3. Relationships

```mermaid
erDiagram
    users ||--o{ personalities   : "creates"
    users ||--o{ conversations   : "starts"
    users ||--o{ memories        : "owns"
    users ||--o{ tasks           : "manages"
    users ||--o{ reminders       : "sets"
    users ||--o{ notifications   : "receives"
    users ||--o{ llm_providers   : "configures"

    personalities ||--o{ conversations : "used in"

    conversations ||--o{ messages : "contains"

    tasks ||--o{ reminders : "triggers"
```

**Key relationships:**
- `users` 1:N → personalities, conversations, memories, tasks, reminders, notifications, llm_providers
- `users.active_personality_id` N:1 → personalities (currently selected personality for chat)
- `personalities` 1:N → conversations (a personality can be used across many chats)
- `conversations` 1:N → messages
- `tasks` 1:N → reminders (a task can have multiple reminders; reminders can also be standalone)
- `memories.source_id` is a **soft reference** (not a DB-level FK) — it may point to a conversation or message depending on `source`

---

## 4. Conventions

| Topic             | Rule                                                                 |
|-------------------|----------------------------------------------------------------------|
| Primary key       | UUID, `DEFAULT gen_random_uuid()`                                    |
| Soft delete       | `is_active` flag (personalities, memories, llm_providers). Other tables (conversations, tasks, reminders, notifications) use hard delete with CASCADE. |
| Timestamps        | `created_at` + `updated_at`, managed by SQLAlchemy `server_default`  |
| Timezone          | All timestamps are `TIMESTAMPTZ` (stored as UTC)                     |
| Enums             | Stored as VARCHAR strings, validated at app level via Python Enums   |
| JSONB defaults    | Always `'{}'` or `'[]'`, never NULL — avoids null-check boilerplate  |
| Vector column     | Dimension controlled by `EMBEDDING_DIM` env var at migration time    |
| Encryption        | `api_key_encrypted` encrypted/decrypted at app layer (Fernet)        |

---

## 5. Migration Rules (Alembic)

- Format: `alembic revision --autogenerate -m "short_description"`
- File naming: auto-generated `[rev_id]_short_description.py`
- Every migration must have both `upgrade()` and `downgrade()`
- pgvector extension created in initial migration: `CREATE EXTENSION IF NOT EXISTS vector`
- Vector dimension changes require: new migration + re-embedding job
- Test rollback locally before committing: `alembic downgrade -1` then `alembic upgrade head`

---

## 6. SQLAlchemy-Specific Notes

- Use `mapped_column()` with `Mapped[]` type hints (SQLAlchemy 2.x style)
- Define relationships with `relationship()` + `back_populates`
- Enable `cascade="all, delete-orphan"` on: conversations → messages, tasks → reminders
- Use `lazy="selectin"` for small related sets (personalities), `lazy="noload"` for large ones (messages)
- pgvector column defined via `from pgvector.sqlalchemy import Vector`
- Index HNSW for vector similarity: `Index('idx_memories_embedding', memories.c.embedding, postgresql_using='hnsw', postgresql_ops={'embedding': 'vector_cosine_ops'})`
- Periodic Celery jobs: prune old short-term memories, re-score importance, clean orphan notifications
