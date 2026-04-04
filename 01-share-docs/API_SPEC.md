# API_SPEC.md — Personal AI Assistant

## 1. Overview

| Item              | Value                        |
|-------------------|------------------------------|
| Base URL          | `/api/v1`                    |
| Versioning        | URL path (`/api/v1/`, `/api/v2/`) |
| Content-Type      | `application/json`           |
| Streaming         | `text/event-stream` (SSE)    |
| Encoding          | UTF-8                        |
| Authentication    | None (single-user instance)  |

---

## 2. Request Conventions

### Pagination (query params)
```
GET /api/v1/memories?page=2&limit=20
```
| Param  | Type | Default | Max | Description      |
|--------|------|---------|-----|------------------|
| page   | int  | 1       | —   | Page number      |
| limit  | int  | 20      | 100 | Items per page   |

### Sorting
```
GET /api/v1/tasks?sort=due_at&order=asc
```
| Param | Type   | Default      | Values              |
|-------|--------|--------------|---------------------|
| sort  | string | `created_at` | Any sortable column |
| order | string | `desc`       | `asc` / `desc`      |

### Filtering
```
GET /api/v1/tasks?status=pending,in_progress&priority=high
GET /api/v1/memories?memory_type=long_term&source=chat
```
- Single value: `?status=pending`
- Multiple values: `?status=pending,in_progress`

### Request body
- JSON format, **snake_case** field names (Python convention)
- Validated by Pydantic schemas at router level

---

## 3. Response Format

**Single item:**
```json
{
  "data": { "id": "a1b2c3d4-5678-9abc-def0-1234567890ab", "title": "Buy groceries", "status": "pending" },
  "message": "Task created"
}
```

**Paginated list:**
```json
{
  "data": [ ... ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 85,
    "total_pages": 5
  }
}
```

**Error:**
```json
{
  "error": {
    "code": "SCHED_001",
    "message": "Task not found",
    "details": null
  }
}
```

**SSE stream (chat):**
```
event: token
data: {"content": "Hello"}

event: token
data: {"content": ", how"}

event: done
data: {"message_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479", "token_count": 156}

event: error
data: {"code": "LLM_001", "message": "Provider unavailable"}
```

---

## 4. Error Codes

**Format:** `[FEATURE]_[NUMBER]`

| Code      | HTTP | Description                                |
|-----------|------|--------------------------------------------|
| CHAT_001  | 404  | Conversation not found                     |
| CHAT_002  | 400  | Conversation is archived                   |
| CHAT_003  | 400  | Empty message content                      |
| MEM_001   | 404  | Memory not found                           |
| MEM_002   | 400  | Embedding generation failed                |
| MEM_003   | 400  | Invalid memory type                        |
| PERS_001  | 404  | Personality not found                      |
| PERS_002  | 409  | Personality name already exists            |
| PERS_003  | 400  | Cannot delete active personality           |
| SCHED_001 | 404  | Task not found                             |
| SCHED_002 | 400  | Invalid recurrence rule (bad cron)         |
| SCHED_003 | 404  | Reminder not found                         |
| SCHED_004 | 400  | Remind time is in the past                 |
| NOTIF_001 | 404  | Notification not found                     |
| LLM_001   | 503  | LLM provider unavailable                   |
| LLM_002   | 404  | Provider not found                         |
| LLM_003   | 400  | Invalid model for provider                 |
| LLM_004   | 400  | Cannot delete default provider             |
| SYS_001   | 500  | Internal server error                      |
| SYS_002   | 400  | Validation error                           |
| SYS_003   | 422  | Unprocessable entity                       |

**HTTP status usage:** 200 (GET/PATCH), 201 (POST create), 204 (DELETE), 400 (bad request), 404 (not found), 409 (conflict), 422 (validation), 500 (server error), 503 (LLM down).

---

## 5. Endpoints by Feature

### User
| Method | Path              | Description              |
|--------|-------------------|--------------------------|
| GET    | /users/me         | Get profile & settings   |
| PATCH  | /users/me         | Update profile/settings  |

### Personality
| Method | Path                          | Description                      |
|--------|-------------------------------|----------------------------------|
| GET    | /personalities                | List all personalities           |
| POST   | /personalities                | Create personality               |
| GET    | /personalities/{id}           | Get personality detail           |
| PATCH  | /personalities/{id}           | Update personality               |
| DELETE | /personalities/{id}           | Soft delete personality          |
| POST   | /personalities/{id}/activate  | Set as active personality        |

### Chat
| Method | Path                                      | Description                        |
|--------|-------------------------------------------|------------------------------------|
| GET    | /conversations                            | List conversations (paginated)     |
| POST   | /conversations                            | Create new conversation            |
| GET    | /conversations/{id}                       | Get conversation with summary      |
| PATCH  | /conversations/{id}                       | Update title, archive              |
| DELETE | /conversations/{id}                       | Delete conversation + messages     |
| GET    | /conversations/{id}/messages              | List messages (paginated, asc)     |
| POST   | /conversations/{id}/messages              | Send message → SSE stream response |

### Memory
| Method | Path                  | Description                               |
|--------|-----------------------|-------------------------------------------|
| GET    | /memories             | List memories (paginated, filterable)     |
| POST   | /memories             | Create manual memory                      |
| GET    | /memories/{id}        | Get memory detail                         |
| PATCH  | /memories/{id}        | Update content / importance               |
| DELETE | /memories/{id}        | Soft delete memory                        |
| POST   | /memories/search      | Vector similarity search                  |

### Scheduler
| Method | Path                  | Description                    |
|--------|-----------------------|--------------------------------|
| GET    | /tasks                | List tasks (filterable)        |
| POST   | /tasks                | Create task                    |
| GET    | /tasks/{id}           | Get task detail                |
| PATCH  | /tasks/{id}           | Update task                    |
| DELETE | /tasks/{id}           | Delete task + reminders        |
| GET    | /reminders            | List reminders (filterable)    |
| POST   | /reminders            | Create standalone reminder     |
| DELETE | /reminders/{id}       | Delete reminder                |

### Notification
| Method | Path                        | Description                  |
|--------|-----------------------------|------------------------------|
| GET    | /notifications              | List notifications (paged)   |
| PATCH  | /notifications/{id}/read    | Mark as read                 |
| POST   | /notifications/read-all     | Mark all as read             |
| DELETE | /notifications/{id}         | Delete notification          |
| GET    | /notifications/unread-count | Get unread badge count       |

### LLM Provider
| Method | Path                          | Description                         |
|--------|-------------------------------|-------------------------------------|
| GET    | /llm/providers                | List configured providers           |
| POST   | /llm/providers                | Add new provider                    |
| PATCH  | /llm/providers/{id}           | Update provider config              |
| DELETE | /llm/providers/{id}           | Remove provider                     |
| POST   | /llm/providers/{id}/default   | Set as default provider             |
| GET    | /llm/providers/{id}/models    | List available models from provider |
| POST   | /llm/providers/{id}/test      | Test connection to provider         |

---

## 6. Endpoint Details (Complex Endpoints)

### POST /conversations/{id}/messages — Chat with SSE streaming

```
Request:
{
  "content": "Remind me to exercise every morning at 7am"
}

Response: SSE stream (text/event-stream)

event: token
data: {"content": "I'll"}

event: token
data: {"content": " set"}

event: token
data: {"content": " that"}

...

event: done
data: {
  "message_id": "e2a1b3c4-5678-9abc-def0-1234567890ab",
  "conversation_id": "c4d5e6f7-8901-2abc-def3-4567890abcde",
  "model_used": "llama3.2",
  "token_count": 84
}
```

**Internal flow:**
1. Validate conversation exists and is not archived → `CHAT_001` / `CHAT_002`
2. Load active personality → system prompt
3. Retrieve top-k relevant memories via vector search → context
4. Build prompt: system + memories + recent messages + user input
5. Stream LLM response token-by-token via SSE
6. Save user message + full assistant response to `messages` table
7. Enqueue Celery: `extract_memories(conversation_id)`, `summarize_if_needed(conversation_id)`

**Error cases:**
- `CHAT_001`: Conversation not found (404)
- `CHAT_002`: Conversation is archived (400)
- `CHAT_003`: Empty message content (400)
- `LLM_001`: Provider unavailable — sent as SSE error event (503)

---

### POST /memories/search — Vector similarity search

```
Request:
{
  "query": "What do I usually eat for breakfast?",
  "top_k": 5,
  "memory_type": "long_term",
  "min_importance": 0.3
}

Response (200):
{
  "data": [
    {
      "id": "a3b4c5d6-7890-1abc-def2-345678901234",
      "content": "User mentioned they eat oatmeal with banana every weekday morning",
      "summary": "Breakfast habit: oatmeal + banana",
      "memory_type": "long_term",
      "source": "chat",
      "importance_score": 0.82,
      "similarity": 0.91,
      "created_at": "2025-03-10T08:15:00Z"
    },
    {
      "id": "b4c5d6e7-8901-2abc-def3-456789012345",
      "content": "User said they skip breakfast on weekends and have brunch instead",
      "summary": "Skips breakfast on weekends",
      "memory_type": "long_term",
      "source": "chat",
      "importance_score": 0.65,
      "similarity": 0.78,
      "created_at": "2025-04-01T10:30:00Z"
    }
  ]
}
```

**Internal flow:**
1. Generate embedding for `query` text via LLM provider
2. Run pgvector cosine similarity search on `memories` table
3. Filter by `memory_type`, `min_importance`, `is_active = true`
4. Return top-k results with `similarity` score appended

**Error cases:**
- `MEM_002`: Embedding generation failed (400) — LLM provider down
- `SYS_002`: Validation error — invalid `memory_type` value (400)

---

### POST /tasks — Create task with optional reminder

```
Request:
{
  "title": "Review project proposal",
  "description": "Check the architecture section and leave comments",
  "due_at": "2025-04-10T09:00:00Z",
  "priority": "high",
  "is_recurring": false,
  "reminder": {
    "remind_at": "2025-04-10T08:30:00Z",
    "channel": "email"
  }
}

Response (201):
{
  "data": {
    "id": "b2c3d4e5-6789-0abc-def1-234567890abc",
    "title": "Review project proposal",
    "description": "Check the architecture section and leave comments",
    "due_at": "2025-04-10T09:00:00Z",
    "priority": "high",
    "status": "pending",
    "is_recurring": false,
    "recurrence_rule": null,
    "reminder": {
      "id": "d4e5f6a7-8901-2bcd-ef34-567890abcdef",
      "remind_at": "2025-04-10T08:30:00Z",
      "channel": "email",
      "is_sent": false
    },
    "created_at": "2025-04-04T14:00:00Z"
  },
  "message": "Task created"
}
```

**Business logic:**
- If `reminder` is provided, create both task + reminder in a single transaction
- If `is_recurring = true`, `recurrence_rule` is required (cron format)
- `remind_at` must be in the future → `SCHED_004`
- Celery beat picks up pending reminders and fires notifications

**Error cases:**
- `SCHED_002`: Invalid recurrence rule (400)
- `SCHED_004`: Remind time is in the past (400)
- `SYS_002`: Validation error (400)

---

### POST /llm/providers — Add LLM provider

```
Request:
{
  "name": "Local Ollama",
  "provider_type": "ollama",
  "base_url": "http://localhost:11434",
  "api_key": null,
  "default_model": "llama3.2"
}

Response (201):
{
  "data": {
    "id": "c5d6e7f8-9012-3abc-def4-567890123456",
    "name": "Local Ollama",
    "provider_type": "ollama",
    "base_url": "http://localhost:11434",
    "has_api_key": false,
    "default_model": "llama3.2",
    "is_default": true,
    "is_active": true,
    "created_at": "2025-04-04T12:00:00Z"
  },
  "message": "Provider added"
}
```

**Notes:**
- `api_key` is accepted in request but **never returned** in responses — only `has_api_key: bool`
- `api_key` is encrypted with Fernet before storage
- First provider added is automatically set as default
- `provider_type` values: `ollama`, `openai`, `custom`

---

### POST /personalities — Create personality

```
Request:
{
  "name": "Study Buddy",
  "system_prompt": "You are a patient and encouraging tutor. Break down complex topics into simple steps. Use analogies and examples. Always check understanding before moving on.",
  "tone": "friendly",
  "traits": ["patient", "encouraging", "clear"],
  "temperature": 0.6,
  "avatar_url": null
}

Response (201):
{
  "data": {
    "id": "d6e7f8a9-0123-4abc-def5-678901234567",
    "name": "Study Buddy",
    "system_prompt": "You are a patient and encouraging tutor...",
    "tone": "friendly",
    "traits": ["patient", "encouraging", "clear"],
    "temperature": 0.6,
    "avatar_url": null,
    "is_active": true,
    "created_at": "2025-04-04T14:00:00Z"
  },
  "message": "Personality created"
}
```

**Error cases:**
- `PERS_002`: Personality name already exists (409)
- `SYS_002`: Validation — temperature must be 0.0–2.0 (400)

---

## 7. FastAPI-Specific Notes

- **Swagger UI** auto-generated at `/docs`, ReDoc at `/redoc`
- Use Pydantic `Field()` for schema docs: `title: str = Field(..., min_length=1, max_length=255, description="Task title")`
- Use `APIRouter(prefix="/api/v1/tasks", tags=["scheduler"])` per feature
- SSE streaming via `StreamingResponse(generate(), media_type="text/event-stream")`
- Pagination params as shared `Depends(PaginationParams)` dependency
- Error codes mapped in `common/exceptions/` — each feature registers its own codes
- Rate limiting: not needed (single-user), but can add `slowapi` later if exposed publicly
