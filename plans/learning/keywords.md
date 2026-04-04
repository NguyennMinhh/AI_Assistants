# Keywords & Concepts Glossary

> Your dictionary for this project. Look things up here when you hit an unfamiliar term. Organized by stage.

---

## Stage 1 — Foundation

**FastAPI**
A Python web framework. Faster than Django/Flask, async by default, auto-generates API docs at `/docs`. Built on top of Starlette (the HTTP layer) and Pydantic (the validation layer).

**Pydantic**
A Python library that uses type hints for data validation. You define a class with typed fields, Pydantic automatically validates incoming data and raises clear errors if types are wrong. Used for request bodies, response models, and config.

**Uvicorn**
The web server that runs your FastAPI app. Like Gunicorn for Django, but async. Command: `uvicorn src.main:app --reload`.

**ASGI**
Asynchronous Server Gateway Interface. The standard that lets async Python web frameworks (FastAPI, Starlette) communicate with web servers (Uvicorn). Django uses WSGI (sync version). FastAPI uses ASGI.

**CORS** (Cross-Origin Resource Sharing)
A browser security mechanism. Browsers block JavaScript from calling APIs on different origins (domain + port combos). The server must send `Access-Control-Allow-Origin` headers to permit it. Your CORS middleware does this automatically.

**async/await**
Python's way to write non-blocking code. `async def` marks a function as a coroutine. `await` pauses execution until an async operation completes, letting other code run meanwhile. Like JavaScript's async/await — same concept, same syntax.

**Event loop**
The engine behind async code. It manages all pending coroutines, resuming them when their awaited operations complete. One event loop runs your entire FastAPI app. Never block it with slow sync code.

**Coroutine**
A function defined with `async def`. It doesn't run until you `await` it or schedule it.

**Pydantic BaseModel**
The class you inherit from to define a Pydantic schema: `class UserOut(BaseModel): ...`

**Vite**
A dev server and build tool for frontend code. Extremely fast because it uses native ES modules. Replaces webpack for most modern projects.

**Vite proxy**
A Vite dev config that forwards requests from `/api/...` to your backend. Prevents CORS issues in development by making the browser think everything is on the same origin.

**TypeScript**
JavaScript with types. Types are checked at compile time (not runtime), then stripped out. Helps you catch bugs before running the code.

**Interface (TypeScript)**
Describes the shape of an object: `interface User { name: string; age: number }`. Similar to Pydantic BaseModel but for TypeScript — it's purely a compile-time contract, no runtime behavior.

**useState**
A React hook that stores a value and triggers re-renders when it changes: `const [count, setCount] = useState(0)`. Vue equivalent: `ref(0)`.

**useEffect**
A React hook that runs code after rendering. `useEffect(() => {}, [])` with empty deps array = runs once on mount. Vue equivalent: `onMounted()`.

**REST**
Representational State Transfer. An architectural style for APIs. Resources are nouns (e.g., `/users`, `/conversations`), HTTP verbs are actions (GET = read, POST = create, PATCH = update, DELETE = remove).

**HTTP status codes**
Numbers that describe the result of an HTTP request:
- `200 OK` — success
- `201 Created` — resource created
- `400 Bad Request` — client sent bad data
- `404 Not Found` — resource doesn't exist
- `422 Unprocessable Entity` — FastAPI's validation error code
- `500 Internal Server Error` — something broke on the server

---

## Stage 2 — Database

**ORM** (Object-Relational Mapper)
A library that lets you work with databases using Python objects instead of raw SQL. Django has its own ORM. FastAPI uses SQLAlchemy.

**SQLAlchemy**
The most popular Python ORM. Version 2.x has full async support. More explicit than Django ORM — you write more code but have more control.

**Mapped / mapped_column**
SQLAlchemy 2.x syntax for defining columns:
```python
class User(Base):
    id: Mapped[UUID] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
```

**AsyncSession**
SQLAlchemy's async database session. You use it to run queries: `await session.get(User, id)`.

**Alembic**
Database migration tool for SQLAlchemy. Tracks schema changes and applies them to the database. Two commands: `alembic revision --autogenerate -m "message"` (generate), `alembic upgrade head` (apply).

**Migration**
A file that describes a database schema change. Like a git commit but for your database structure.

**Repository pattern**
A design pattern where all database queries live in a `Repository` class. Routes/services never write raw queries — they call the repository. Makes code testable and separates concerns.

**Dependency Injection (DI)**
A pattern where objects declare what they need, and a framework provides it automatically. FastAPI's `Depends()` is the DI mechanism. You declare `session: DBSession` in a route and FastAPI creates and closes the session for you.

**Depends()**
FastAPI's dependency injection function. `Annotated[AsyncSession, Depends(get_db)]` means "inject a database session here."

**UUID**
Universally Unique Identifier. A 128-bit random ID like `f47ac10b-58cc-4372-a567-0e02b2c3d479`. Used as primary keys instead of auto-increment integers to avoid guessable IDs. **This project uses UUID for all primary keys** — defined as `UUID` with `DEFAULT gen_random_uuid()` in PostgreSQL and `uuid.uuid4` in Python.

**Lifespan event**
A FastAPI startup/shutdown hook. Code in the lifespan runs once when the app starts (e.g., seed a default user) and cleans up when it stops. Replaces the older `@app.on_event("startup")` pattern.

**CRUD**
Create, Read, Update, Delete. The four basic database operations every feature implements.

**Pydantic ConfigDict + from_attributes**
`model_config = ConfigDict(from_attributes=True)` tells Pydantic to read data from SQLAlchemy model attributes (instead of dict keys). Required when converting SQLAlchemy objects to Pydantic response models.

**Schema (in context of this project)**
A Pydantic model used to define the shape of API input (`UserCreate`) or output (`UserOut`). Not to be confused with database schema (the structure of your tables).

**Soft delete**
Instead of deleting a row, you set `is_active = False`. The row stays in the database for audit/recovery purposes. Your queries filter by `is_active = True`.

---

## Stage 3 — Chat + LLM

**SSE** (Server-Sent Events)
A protocol where the server sends a stream of events to the client over a single HTTP connection. The client reads them one by one. Used for streaming AI responses token by token. One-way (server → client only).

**StreamingResponse**
FastAPI's response class for SSE and other streaming. Takes an async generator that yields chunks.

**Async generator**
A function with `async def` that uses `yield` instead of `return`. FastAPI's `StreamingResponse` consumes one.

```python
async def generate():
    for chunk in chunks:
        yield f"data: {chunk}\n\n"
```

**LLM** (Large Language Model)
A neural network trained on huge amounts of text. Can generate, summarize, and answer questions. Examples: GPT-4, Claude, Llama 3.

**Ollama**
A tool that runs open-source LLMs locally on your machine. Exposes an HTTP API compatible with OpenAI's API format.

**Model (LLM context)**
The specific trained neural network you're using: `llama3.2`, `mistral`, `phi3`, etc. Each has different capabilities, speed, and size.

**Context window**
The maximum number of tokens (words/pieces) an LLM can process in one request. Modern models: 4k–128k tokens. Your full conversation history must fit within this limit.

**Token**
The basic unit of text for LLMs. Roughly 0.75 words. "Hello world" ≈ 2 tokens. You pay for API calls (and hit limits) by token count.

**System prompt**
A special message sent to the LLM before the conversation. Sets the AI's persona, rules, and context. Role: `"system"`.

**Temperature**
A setting (0.0–1.0+) controlling LLM randomness. 0 = deterministic, always the same answer. 1.0 = creative/random. For code generation: use 0.1–0.3. For creative writing: 0.7–1.0.

**httpx**
Async-compatible Python HTTP client. Use instead of `requests` in FastAPI code. `requests` is sync and blocks the event loop.

**Zustand**
A tiny React state management library. Like Pinia/Vuex but simpler. Creates a global store with state and actions.

**Custom hook**
A React function starting with `use` that encapsulates stateful logic. You extract data-fetching into custom hooks to keep components clean. Vue equivalent: composable.

**React Router**
The standard routing library for React. Declarative — you define routes as JSX: `<Route path="/chat/:id" element={<ChatPage />} />`.

**useParams**
A React Router hook that reads URL parameters: `const { conversationId } = useParams()`.

**ReadableStream**
A browser API for reading streaming data. `response.body.getReader()` gives you a reader you call `.read()` on repeatedly.

---

## Stage 4 — RAG + Memory

**RAG** (Retrieval Augmented Generation)
A technique that retrieves relevant context from a database and injects it into the LLM prompt before generating a response. Makes the LLM respond using your specific knowledge.

**Embedding**
A vector (list of numbers) that represents the semantic meaning of text. Generated by an embedding model. Similar texts produce similar vectors.

**Vector**
A list of numbers. In ML context, typically 384–3072 floating point numbers representing meaning.

**Vector space**
The mathematical space where embeddings live. Similar meanings cluster together. Distance between vectors = semantic similarity.

**Cosine similarity**
A measure of similarity between two vectors. Range: -1 to 1. 1 = identical meaning, 0 = unrelated, -1 = opposite. Most embedding searches use cosine distance: `1 - cosine_similarity`.

**pgvector**
A PostgreSQL extension that adds a `vector` column type and similarity search operators (`<=>` for cosine distance, `<->` for L2 distance, `<#>` for inner product).

**HNSW index**
Hierarchical Navigable Small World. An efficient approximate nearest neighbor index for vectors. Makes similarity search fast even with millions of rows.

**Semantic search**
Search by meaning, not keywords. "I enjoy animals" finds "I love pets" because their embeddings are close, even with no shared words.

**nomic-embed-text**
An Ollama embedding model. Generates 768-dimensional embeddings. Run locally, free, good quality. This is the project default (configured via `EMBEDDING_DIM=768` env var). To use a different model, change the dimension to match.

**pgvector Docker image**
Use `pgvector/pgvector:pg16`, NOT `postgres:16`. The standard PostgreSQL image doesn't include the pgvector extension. The pgvector image is identical to the official postgres image but with the extension pre-installed.

**Celery**
A Python distributed task queue. Runs background tasks (jobs) in separate worker processes. Tasks are defined as Python functions decorated with `@celery.task`.

**Redis**
An in-memory data store. Used by Celery as a message broker (queue). Also commonly used for caching.

**Message broker**
A system that routes messages between producers (tasks being queued) and consumers (workers picking them up). Redis and RabbitMQ are common choices.

**Task queue**
A list of jobs waiting to be processed. Producers add tasks, workers consume them asynchronously.

**Celery Beat**
Celery's scheduler. Runs tasks on a cron schedule. Used for polling reminders every 60 seconds.

**`delay()`**
Celery method to enqueue a task: `my_task.delay(arg1, arg2)`. Returns immediately — the task runs later in a worker.

---

## Stage 6 — Docker

**Docker**
A platform for running applications in containers — isolated environments that package your code with everything it needs.

**Container**
A running instance of a Docker image. Isolated from the host OS. Consistent across machines.

**Image**
A snapshot/template for a container. Built from a Dockerfile. You `docker build` an image, then `docker run` it as a container.

**Dockerfile**
A text file with instructions to build a Docker image. Each instruction creates a layer.

**Layer caching**
Docker caches each build step (layer). If a layer hasn't changed, it reuses the cache. Put rarely-changing steps first (dependency installation) and frequently-changing steps last (source code copy).

**Docker Compose**
A tool for running multiple containers together. Defined in `docker-compose.yml`. `docker compose up` starts everything.

**Volume**
A persistent storage mount for containers. Without volumes, data is lost when the container stops. `postgres_data:/var/lib/postgresql/data` persists your database.

**`depends_on`**
A Docker Compose setting that controls startup order. `depends_on: db` means "don't start me until `db` is running."

**Nginx**
A high-performance web server. Used to serve React static files and as a reverse proxy (forward `/api/` requests to the backend).

**Reverse proxy**
A server that sits in front of your backend and forwards requests. Nginx receiving a request for `/api/v1/users` and forwarding it to `http://backend:8000/api/v1/users`.

**Multi-stage build**
A Dockerfile technique that uses multiple `FROM` stages. The final image only includes artifacts from previous stages (not build tools), resulting in a smaller, more secure image.

**Environment variable**
A configuration value injected at runtime, not hardcoded in source code. Stored in `.env` files, never committed to git.

---

## General software concepts

**Separation of concerns**
Each piece of code has one job. Router handles HTTP, service handles business logic, repository handles database. They don't cross over.

**DRY** (Don't Repeat Yourself)
If you're writing the same logic twice, extract it into a function/class. But don't over-abstract early — wait until you've repeated it at least 3 times.

**Feature flag**
A config toggle that enables/disables a feature at runtime without code changes. You won't use these in this project.

**Idempotent**
An operation that produces the same result no matter how many times you run it. `alembic upgrade head` is idempotent — running it twice is safe.

**Hot reload**
Dev server automatically restarts when you save a file. `--reload` for uvicorn, default for Vite.
