# Stage 4 — RAG + Memory: The AI Remembers

> **Goal:** The AI can remember things you tell it, and retrieve them intelligently in future conversations. This is where the app becomes genuinely smart.

---

## What you'll build

```
User says: "Remember that I prefer concise answers"
    → Extract memory → Generate embedding → Store in PostgreSQL with pgvector

Later, user asks: "How should you respond to me?"
    → Embed the question → Find similar memories → Inject into system prompt → AI responds using context
```

This is RAG (Retrieval Augmented Generation).

---

## New concepts — start here before coding

### 1. What is RAG?

**Keyword:** `RAG`, `Retrieval Augmented Generation`

LLMs know a lot, but they don't know *you*. RAG fixes this:

1. **Store** knowledge as vectors in a database
2. When the user asks something, **search** for relevant stored knowledge
3. **Inject** that knowledge into the prompt
4. LLM answers with your context added

**ELI5:** Imagine you have a friend who's very smart but has no memory. Before each conversation, you slip them a notecard with relevant facts about you. RAG is the notecard system.

---

### 2. Embeddings — numbers that capture meaning

**Keywords:** `embedding`, `vector`, `semantic search`

An embedding is a list of numbers (e.g., 768 numbers) that represents the **meaning** of text.

```
"I love dogs"    → [0.2, 0.8, -0.3, 0.1, ...]  (768 numbers)
"I enjoy pets"   → [0.21, 0.79, -0.28, 0.12, ...] (similar numbers!)
"The moon orbits earth" → [0.9, -0.4, 0.6, ...]  (very different numbers)
```

Similar meaning → similar numbers → close together in "vector space."

**How you generate them:**

```python
# Using Ollama's embedding model
async with httpx.AsyncClient() as client:
    response = await client.post(
        "http://localhost:11434/api/embed",
        json={"model": "nomic-embed-text", "input": "I love dogs"}
    )
    embedding = response.json()["embeddings"][0]  # list of floats
```

---

### 3. pgvector — vector search in PostgreSQL

**Keywords:** `pgvector`, `cosine similarity`, `HNSW index`, `vector column`

pgvector is a PostgreSQL extension that lets you store embeddings and search by similarity.

```sql
-- Find the 5 memories most similar to a query vector
SELECT content, 1 - (embedding <=> '[0.2, 0.8, -0.3, ...]') AS similarity
FROM memories
ORDER BY embedding <=> '[0.2, 0.8, -0.3, ...]'
LIMIT 5;
```

`<=>` is the cosine distance operator. Lower distance = more similar.

**In SQLAlchemy:**
```python
from pgvector.sqlalchemy import Vector

class Memory(Base):
    __tablename__ = "memories"
    
    id: Mapped[UUID] = ...
    content: Mapped[str] = ...
    embedding: Mapped[list[float]] = mapped_column(Vector(768))  # 768-dim vector
```

**HNSW index** — the fast lookup index for vectors (like a B-tree index but for vectors). You create it once and search is fast even with millions of memories.

---

### 4. Celery + Redis — background tasks

**Keywords:** `Celery`, `Redis`, `task queue`, `worker`, `background job`

Some work should not happen during an HTTP request — it's too slow.

**The problem:**
```
User sends message → FastAPI calls Ollama → streams response → DONE
                                           ↓
                         Also extract memories? Generate embeddings?
                         That takes 2-5 seconds. User shouldn't wait.
```

**The solution: task queue**
```
User sends message → FastAPI streams response (fast)
                   → also enqueues background task

Meanwhile, Celery worker picks up task → extracts memories → generates embeddings → saves to DB
```

**Components:**
- **Redis** — the message queue (a fast in-memory database used as a message broker). Like a "mailbox" for tasks.
- **Celery** — the worker process that reads from Redis and runs the tasks.

```python
# tasks/memory_tasks.py
from worker.celery_app import celery

@celery.task
def extract_and_embed_memories(conversation_id: str, message_content: str):
    # This runs in a separate process, not in your web server
    memories = extract_memories_from_text(message_content)
    for memory in memories:
        embedding = generate_embedding(memory)
        save_to_db(memory, embedding)
```

```python
# In your router, after streaming:
extract_and_embed_memories.delay(str(conversation_id), message_content)
# .delay() sends the task to Redis queue and returns immediately
```

---

### 5. The RAG pipeline in your app

This is the full flow for the `POST /conversations/{id}/messages` endpoint:

```
1. User sends message
2. Embed the user's message (get its vector)
3. Search memories for top-5 most similar vectors
4. Build system prompt: "You are a helpful assistant. Context: [relevant memories]"
5. Build messages array: [system, ...history, user_message]
6. Stream to Ollama
7. Save assistant response to DB
8. Background: extract new memories, generate embeddings, save
```

Steps 2–4 add about 200ms of latency. Acceptable.
Steps 7–8 background: adds zero latency to the user.

---

### 6. Short-term vs long-term memory

Your docs distinguish two types:

| Type | What | How stored |
|------|------|-----------|
| `short_term` | Summaries of recent conversations | Text in memories table |
| `long_term` | Explicit facts you want remembered | Text + embedding in memories table |

Both use the same table and schema. The `memory_type` column distinguishes them.

For Stage 4, start with `long_term` memories only (things the user explicitly asks to remember). Short-term auto-summarization comes in Stage 5.

---

### 7. Docker Compose — now you need it

By this stage you have three services to run:
- PostgreSQL
- Redis
- Celery worker

Managing three `docker run` commands is annoying. `docker-compose.yml` runs all three with one command:

```bash
docker compose up -d db redis
# Your FastAPI and frontend still run directly (no Docker)
```

```yaml
# docker-compose.yml
services:
  db:
    image: pgvector/pgvector:pg16    # NOT postgres:16 — standard image doesn't include pgvector!
    environment:
      POSTGRES_PASSWORD: password
      POSTGRES_DB: ai_assistant
    ports:
      - "5432:5432"
  
  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
```

**Important:** If you used `postgres:16` in Stage 2, switch to `pgvector/pgvector:pg16` now. It's the same PostgreSQL but with the pgvector extension pre-installed. `CREATE EXTENSION vector` will fail on the standard image.

---

## What to build (step by step)

### Step 1 — Enable pgvector in PostgreSQL
```sql
CREATE EXTENSION IF NOT EXISTS vector;
```

Or in an Alembic migration:
```python
op.execute("CREATE EXTENSION IF NOT EXISTS vector")
```

### Step 2 — Memory model + migration
```
src/features/memory/
├── models.py    — Memory model with Vector column
├── schemas.py   — MemoryOut, MemoryCreate
├── repository.py — MemoryRepository with vector_search method
├── service.py   — MemoryService
└── router.py    — GET/POST/DELETE /memories, POST /memories/search
```

### Step 3 — Embedding service
```
src/common/utils/
└── embeddings.py  — OllamaEmbeddingClient
```

### Step 4 — Celery setup
```
src/worker/
├── celery_app.py
└── tasks/
    └── memory_tasks.py  — extract_and_embed_memories task
```

### Step 5 — Update chat service
Inject memory retrieval into the chat flow.

### Step 6 — Frontend: Memory viewer
```
src/features/memory/
├── MemoryListPage.tsx  — view all memories
└── components/
    └── MemoryCard.tsx  — single memory with delete button
```

---

## Done when

- [ ] Memories can be saved manually via `POST /memories`
- [ ] `POST /memories/search` returns semantically similar memories
- [ ] Chat uses top-5 relevant memories in system prompt (verify in Ollama logs)
- [ ] After chat, memories are extracted in the background (Celery task runs)
- [ ] React memory viewer shows all stored memories
- [ ] You can explain "embedding" to someone using only one analogy
- [ ] You can explain why Celery exists (why not just do it in the request?)

---

## Keywords for this stage

`RAG`, `embedding`, `vector`, `cosine similarity`, `pgvector`, `HNSW index`, `Celery`, `Redis`, `task queue`, `background job`, `semantic search`, `system prompt injection`, `nomic-embed-text`

---

## Next: [Stage 5 — Personalities + Scheduler](stage-5-personalities-scheduler.md)
