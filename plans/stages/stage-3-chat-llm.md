# Stage 3 — Chat + LLM: The AI Talks Back

> **Goal:** A real chat interface. You type a message, the AI streams a response back token by token, using Ollama.

---

## What you'll build

```
React chat UI → POST /conversations/{id}/messages → FastAPI → Ollama API
                                                            ↓
React displays tokens ← SSE stream ← FastAPI streams back ←
```

This is the most exciting stage. Your app will feel alive.

---

## New concepts

### 1. SSE — Server-Sent Events

**Keywords:** `SSE`, `Server-Sent Events`, `streaming`, `EventSource`

Most APIs work like this: client asks → server answers once → done.

Streaming is different: client asks → server sends a little at a time → client shows it as it arrives.

Think of ChatGPT's typing effect. That's SSE.

**How it works:**
- The connection stays open
- Server sends chunks: `data: {"token": "Hello"}\n\n`
- Client reads each chunk as it arrives
- When server is done, it sends: `data: [DONE]\n\n`

**FastAPI side:**
```python
from fastapi.responses import StreamingResponse

async def token_generator():
    async for chunk in ollama_stream:
        yield f"data: {chunk}\n\n"  # SSE format

@router.post("/conversations/{id}/messages")
async def send_message(id: UUID):
    return StreamingResponse(
        token_generator(),
        media_type="text/event-stream"
    )
```

**React side:**
```typescript
// Not fetch() — use EventSource or a custom reader
const response = await fetch('/api/v1/conversations/123/messages', {
  method: 'POST',
  body: JSON.stringify({ content: userMessage }),
})

const reader = response.body!.getReader()
const decoder = new TextDecoder()

while (true) {
  const { done, value } = await reader.read()
  if (done) break
  const chunk = decoder.decode(value)
  // append chunk to displayed message
}
```

---

### 2. Ollama API

**Keywords:** `Ollama`, `LLM`, `model`, `chat completion`, `system prompt`

Ollama runs LLMs locally. It exposes an API very similar to OpenAI's.

```python
import httpx

async with httpx.AsyncClient() as client:
    async with client.stream(
        "POST",
        "http://localhost:11434/api/chat",
        json={
            "model": "llama3.2",
            "messages": [
                {"role": "system", "content": "You are a helpful assistant."},
                {"role": "user", "content": "Hello!"}
            ],
            "stream": True
        }
    ) as response:
        async for line in response.aiter_lines():
            # each line is a JSON chunk
            chunk = json.loads(line)
            yield chunk["message"]["content"]
```

**Key concepts:**
- `model` — which LLM to use (llama3.2, mistral, etc.)
- `messages` — the conversation history as a list of `{role, content}` pairs
- `system` message — instructions to the model ("You are a helpful assistant who...")
- `stream: true` — send tokens as they're generated
- You send the **entire conversation history** on every request (LLMs are stateless)

---

### 3. Conversation history — why you store messages

**Keyword:** `context window`, `stateless LLM`

LLMs have no memory. Every time you call the API, you must send all previous messages.

That's why you store messages in the database:
1. User sends message → save to DB
2. Load all previous messages for this conversation
3. Send them all to Ollama + the new message
4. Stream back response → save assistant response to DB

This is the entire chat loop.

---

### 4. Zustand — React state management

**Keywords:** `Zustand`, `global state`, `store`

You know Vue's Vuex/Pinia. Zustand is the React equivalent but simpler.

```typescript
// store.ts
import { create } from 'zustand'

interface ChatStore {
  activeConversationId: string | null
  setActiveConversation: (id: string) => void
  isStreaming: boolean
  setIsStreaming: (v: boolean) => void
}

export const useChatStore = create<ChatStore>((set) => ({
  activeConversationId: null,
  setActiveConversation: (id) => set({ activeConversationId: id }),
  isStreaming: false,
  setIsStreaming: (v) => set({ isStreaming: v }),
}))

// In any component:
const { isStreaming, setIsStreaming } = useChatStore()
```

**Rule from your docs:** Zustand is for **UI state only** (which sidebar is open, is something loading). Server data (messages, conversations) lives in custom hooks, not the store.

---

### 5. Custom hooks — your data layer

**Keywords:** `custom hook`, `useSomething`

In React, you extract data-fetching logic into custom hooks so components stay clean.

```typescript
// hooks/useConversation.ts
function useConversation(id: string) {
  const [messages, setMessages] = useState<Message[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    fetch(`/api/v1/conversations/${id}/messages`)
      .then(res => res.json())
      .then(data => {
        setMessages(data.data)
        setLoading(false)
      })
  }, [id])

  return { messages, loading }
}

// In the component:
const { messages, loading } = useConversation(conversationId)
```

**Vue equivalent:** A composable (`useConversation.ts`). Exact same concept.

---

### 6. React Router — navigation

**Keywords:** `React Router`, `route`, `useParams`, `useNavigate`

```typescript
// routes/index.tsx
<Routes>
  <Route path="/" element={<DashboardLayout />}>
    <Route path="chat" element={<ConversationsListPage />} />
    <Route path="chat/:conversationId" element={<ChatPage />} />
    <Route path="profile" element={<ProfilePage />} />
  </Route>
</Routes>

// In ChatPage.tsx:
const { conversationId } = useParams()  // reads :conversationId from URL
```

---

### 7. httpx — async HTTP client for Python

**Keyword:** `httpx`

Django often uses `requests` (sync). In FastAPI, you use `httpx` because it supports async.

```bash
uv add httpx
```

```python
# Sync (don't use in FastAPI routes)
import requests
response = requests.get("http://localhost:11434/api/tags")

# Async (correct for FastAPI)
import httpx
async with httpx.AsyncClient() as client:
    response = await client.get("http://localhost:11434/api/tags")
```

---

## What to build (step by step)

### Important note — Personality comes later

The architecture says chat loads the active personality's system prompt. But we build Personalities in Stage 5. For now, **hardcode a default system prompt** in the chat service:

```python
DEFAULT_SYSTEM_PROMPT = "You are a helpful personal AI assistant."
DEFAULT_TEMPERATURE = 0.7
```

In Stage 5, you'll replace these hardcoded values with the active personality from the database. This is normal — build the simple version first, then make it dynamic.

### Step 1 — Backend: Conversations + Messages models
```
src/features/chat/
├── models.py       — Conversation, Message SQLAlchemy models
├── schemas.py      — ConversationOut, MessageOut, MessageCreate
├── repository.py   — ConversationRepository, MessageRepository
├── service.py      — ChatService (create conversation, send message)
├── llm.py          — OllamaClient (streaming wrapper)
└── router.py       — GET/POST /conversations, POST /conversations/{id}/messages (SSE)
```

### Step 2 — Alembic migration
```bash
alembic revision --autogenerate -m "add conversations and messages tables"
alembic upgrade head
```

### Step 3 — Test streaming in Swagger
Hit `POST /conversations/{id}/messages` in `/docs`. You won't see streaming in Swagger, but you'll see the response come back.

### Step 4 — Frontend: Chat UI
```
src/features/chat/
├── ConversationsListPage.tsx   — sidebar with list of conversations
├── ChatPage.tsx                — message thread + input box
├── components/
│   ├── MessageBubble.tsx       — renders a single message
│   └── ChatInput.tsx           — text input + send button
└── hooks/
    ├── useConversations.ts     — fetches conversation list
    └── useStreamingMessage.ts  — handles SSE reading
```

### Step 5 — Wire up React Router
Add routes for `/chat` and `/chat/:conversationId`.

---

## Done when

- [ ] Can create a new conversation via the API
- [ ] Sending a message streams back a response from Ollama
- [ ] React chat UI shows messages bubbles
- [ ] New tokens appear one by one (streaming visible in UI)
- [ ] Conversation history is saved and retrieved from PostgreSQL
- [ ] You understand why the entire message history is sent to the LLM on every request
- [ ] You can explain SSE vs regular fetch in one sentence

---

## Keywords for this stage

`SSE`, `StreamingResponse`, `Ollama`, `httpx`, `context window`, `system prompt`, `Zustand`, `custom hook`, `React Router`, `useParams`, `ReadableStream`

---

## Next: [Stage 4 — RAG + Memory](stage-4-rag-memory.md)
