# ARCHITECTURE.md — Frontend (Feature-based)

## 1. Overview

A feature-based React SPA serving as the dashboard for a single-user AI assistant. Each feature is a self-contained module with its own components, hooks, services, and pages.

**Tech stack rationale:**

| Choice               | Why                                                        |
|----------------------|------------------------------------------------------------|
| React 19 + Vite      | Fast HMR, modern React features, minimal config            |
| TypeScript (strict)   | Catch errors early, self-documenting code                  |
| Tailwind CSS          | Utility-first, fast iteration, no CSS files to manage      |
| Zustand               | Minimal global state with zero boilerplate                 |
| Plain fetch + hooks   | Full control, no extra deps, learn fundamentals            |
| React Router v6       | Stable, well-documented, simple nested layouts             |
| Zod                   | Schema validation shared between forms and API types       |

---

## 2. Folder Structure

```
src/
├── main.tsx                          # Entry point, render App
├── App.tsx                           # Providers: RouterProvider, Toaster
├── config/
│   └── constants.ts                  # API_BASE_URL, APP_NAME, limits
├── routes/
│   ├── index.tsx                     # createBrowserRouter config
│   └── routes.ts                     # ROUTES path constants
├── stores/
│   └── global.store.ts              # Zustand: personality, sidebar, unread
├── shared/
│   ├── components/
│   │   ├── ui/                       # Button, Input, Select, Badge
│   │   ├── feedback/                 # Toast, Skeleton, Spinner, EmptyState
│   │   └── layout/                   # Sidebar, Header, PageHeader
│   ├── hooks/
│   │   ├── useFetch.ts              # Generic fetch wrapper hook
│   │   ├── useSSE.ts               # Generic SSE stream hook
│   │   └── useDebounce.ts
│   ├── lib/
│   │   ├── api.ts                    # fetch wrapper + ApiError class
│   │   └── cn.ts                     # clsx + tailwind-merge utility
│   ├── types/
│   │   ├── api.types.ts              # SuccessResponse, PaginatedResponse, PaginationMeta
│   │   └── common.types.ts           # ID, Timestamp
│   └── utils/
│       ├── format.ts                 # formatDate, formatRelativeTime
│       └── params.ts                 # toSearchParams helper
├── layouts/
│   └── DashboardLayout.tsx           # Sidebar + Header + Outlet
├── features/
│   ├── chat/                         # Conversations, messages, SSE
│   ├── memory/                       # Memory viewer, editor, search
│   ├── personality/                  # Personality CRUD, switcher
│   ├── scheduler/                    # Tasks, reminders
│   ├── notification/                 # Notification list, badge
│   └── settings/                     # Profile, LLM provider config
└── assets/
    └── icons/
```

---

## 3. Feature Anatomy

### Core feature — `chat/`
```
features/chat/
├── components/
│   ├── ConversationList.tsx      # Sidebar conversation list
│   ├── ConversationItem.tsx      # Single conversation row
│   ├── MessageThread.tsx         # Scrollable message area
│   ├── ChatBubble.tsx            # Single message bubble
│   ├── MessageInput.tsx          # Text input + send button
│   └── StreamingIndicator.tsx    # Typing animation during SSE
├── hooks/
│   ├── useConversations.ts       # List + CRUD for conversations
│   ├── useMessages.ts            # Load messages for a conversation
│   └── useChat.ts                # SSE streaming: send message → stream response
├── services/
│   └── chat.service.ts           # API calls for conversations + messages
├── types/
│   └── chat.types.ts             # Conversation, Message, RoleEnum
├── pages/
│   └── ChatPage.tsx              # Main chat view (list + thread)
├── index.ts
└── CONTEXT.md
```

### CRUD feature — `scheduler/`
```
features/scheduler/
├── components/
│   ├── TaskList.tsx
│   ├── TaskCard.tsx
│   ├── TaskForm.tsx              # Create + edit (shared form)
│   ├── ReminderList.tsx
│   └── TaskFilters.tsx           # Status, priority filter bar
├── hooks/
│   ├── useTasks.ts
│   └── useReminders.ts
├── services/
│   └── scheduler.service.ts      # taskService + reminderService
├── types/
│   └── scheduler.types.ts
├── pages/
│   └── TaskPage.tsx
├── index.ts
└── CONTEXT.md
```

### Config feature — `settings/`
```
features/settings/
├── components/
│   ├── ProfileForm.tsx
│   ├── LLMProviderList.tsx
│   ├── LLMProviderForm.tsx
│   └── LLMProviderTestButton.tsx
├── hooks/
│   ├── useProfile.ts
│   └── useLLMProviders.ts
├── services/
│   └── settings.service.ts
├── types/
│   └── settings.types.ts
├── pages/
│   └── SettingsPage.tsx
├── index.ts
└── CONTEXT.md
```

---

## 4. Data Flow

```mermaid
graph LR
    UA["User Action"]
    CMP["Component"]
    HOOK["Custom Hook<br/>(useState + fetch)"]
    SVC["Service<br/>(API call functions)"]
    API["FastAPI Backend"]
    UI["UI Re-render"]

    UA --> CMP --> HOOK --> SVC --> API
    API --> SVC --> HOOK --> CMP --> UI
```

### Standard flow — Task CRUD

```
1. User clicks "Add Task" → TaskForm component
2. TaskForm validates with Zod, calls onSubmit(data)
3. TaskPage calls taskService.create(data)
4. Service calls POST /api/v1/tasks
5. On success → refetch task list, show toast
6. TaskList re-renders with new task
```

### SSE flow — Chat streaming

```mermaid
graph TD
    INPUT["MessageInput<br/>user types + sends"]
    HOOK["useChat hook"]
    FETCH["fetch() POST with stream"]
    SSE["Read SSE events<br/>token / done / error"]
    STATE["streamContent state<br/>accumulates tokens"]
    BUBBLE["ChatBubble<br/>renders streaming text"]
    SAVE["done event →<br/>append final message<br/>to message list"]

    INPUT --> HOOK --> FETCH --> SSE
    SSE -->|"event: token"| STATE --> BUBBLE
    SSE -->|"event: done"| SAVE
```

```
1. User types message, presses Send
2. MessageInput calls sendMessage(content) from useChat hook
3. useChat:
   a. Appends user message to local messages list (optimistic)
   b. Sets streaming = true, streamContent = ""
   c. POST /conversations/{id}/messages with fetch (stream body)
   d. Reads response.body via ReadableStream reader
   e. Parses SSE events: "token" → append to streamContent
   f. On "done" event → append full assistant message, set streaming = false
   g. On "error" event → show error inline in chat
4. ChatBubble renders streamContent with typing indicator
```

### Memory search flow

```
1. User types query in MemorySearch component
2. useDebounce delays 300ms
3. memoryService.search({ query, top_k: 5 }) → POST /memories/search
4. Results render as MemoryCard list with similarity score badges
```

---

## 5. Cross-feature Communication

| Method               | What it carries                    | Example                                        |
|----------------------|------------------------------------|-------------------------------------------------|
| Zustand global store | Active personality, sidebar, unread count | Chat reads activePersonalityId on mount    |
| URL params           | Selected conversation, page state  | `/c/12` → ChatPage loads conversation 12       |
| URL search params    | Filters, pagination                | `/tasks?status=pending&page=2`                 |
| Props (1-2 levels)   | Parent → child data                | TaskPage → TaskList → TaskCard                 |
| Barrel imports       | Shared components between features | Chat imports `PersonalitySwitcher` from personality/index.ts |

### Feature dependency map

```mermaid
graph TD
    CHAT["chat"]
    MEM["memory"]
    PERS["personality"]
    SCHED["scheduler"]
    NOTIF["notification"]
    SET["settings"]
    GLOBAL["Zustand global store"]

    CHAT -->|reads activePersonalityId| GLOBAL
    CHAT -->|imports PersonalitySwitcher| PERS
    NOTIF -->|writes unreadCount| GLOBAL
    SET -->|updates profile + providers| GLOBAL

    style MEM fill:#e8f5e9
    style SCHED fill:#e8f5e9
    style PERS fill:#e8f5e9
```

Green = fully standalone (no cross-feature dependencies).

**Rules:**
- Features import from other features' `index.ts` **only** — never internal paths
- Zustand stores hold **only** UI/client state — server data lives in hooks
- If two features need the same server data, each fetches independently (no shared cache layer)

---

## 6. Routing Structure

All routes are public (single-user, no auth). All nested under `DashboardLayout`.

```typescript
// routes/routes.ts
export const ROUTES = {
  CHAT: "/",
  CONVERSATION: "/c/:id",
  MEMORIES: "/memories",
  TASKS: "/tasks",
  PERSONALITIES: "/personalities",
  NOTIFICATIONS: "/notifications",
  SETTINGS: "/settings",
} as const;
```

```typescript
// routes/index.tsx
const ChatPage = lazy(() => import("@/features/chat/pages/ChatPage"));
const MemoryPage = lazy(() => import("@/features/memory/pages/MemoryPage"));
const TaskPage = lazy(() => import("@/features/scheduler/pages/TaskPage"));
const PersonalityPage = lazy(() => import("@/features/personality/pages/PersonalityPage"));
const NotificationPage = lazy(() => import("@/features/notification/pages/NotificationPage"));
const SettingsPage = lazy(() => import("@/features/settings/pages/SettingsPage"));

export const router = createBrowserRouter([
  {
    element: <DashboardLayout />,
    errorElement: <ErrorPage />,
    children: [
      { path: ROUTES.CHAT, element: <ChatPage /> },
      { path: ROUTES.CONVERSATION, element: <ChatPage /> },
      { path: ROUTES.MEMORIES, element: <MemoryPage /> },
      { path: ROUTES.TASKS, element: <TaskPage /> },
      { path: ROUTES.PERSONALITIES, element: <PersonalityPage /> },
      { path: ROUTES.NOTIFICATIONS, element: <NotificationPage /> },
      { path: ROUTES.SETTINGS, element: <SettingsPage /> },
    ],
  },
]);
```

**Lazy loading:** all page components loaded via `React.lazy()` + `<Suspense>` at the layout level. Shared UI components (Button, Input, etc.) are eagerly loaded.

---

## 7. State Management Strategy

| State type         | Tool              | Lives in                     | Example                            |
|--------------------|-------------------|------------------------------|------------------------------------|
| Server data        | Custom hooks      | `features/*/hooks/`          | Tasks, messages, memories          |
| Server loading/error | Custom hooks    | `features/*/hooks/`          | `{ loading, error, refetch }`      |
| Global UI          | Zustand           | `stores/global.store.ts`     | activePersonalityId, sidebarOpen   |
| URL state          | React Router      | URL bar                      | `/c/12`, `?status=pending&page=2`  |
| Form state         | useState + Zod    | Component-local              | TaskForm fields, validation errors |
| Temporary UI       | useState           | Component-local              | Modal open, dropdown, tooltip      |

**Decision tree:**
```
Need this data from the API?
  → Custom hook (useTasks, useMessages, etc.)

Need this across multiple features?
  → Zustand global store (personality, unread count)

Is this filter/pagination state that should survive refresh?
  → URL search params (useSearchParams)

Is this form input or local toggle?
  → useState in the component
```

---

## 8. API Layer

```
shared/lib/api.ts                         ← fetch wrapper, ApiError class
    ↓
features/[x]/services/[x].service.ts      ← endpoint definitions, typed
    ↓
features/[x]/hooks/use[X].ts             ← state + fetch + loading/error
    ↓
features/[x]/components/[X].tsx           ← render data, handle actions
```

```typescript
// Service layer — pure functions, no state
export const memoryService = {
  list: (params?: MemoryFilters) =>
    api<PaginatedResponse<Memory>>(`/memories?${toSearchParams(params)}`),

  search: (data: MemorySearchRequest) =>
    api<{ data: MemorySearchResult[] }>("/memories/search", {
      method: "POST",
      body: JSON.stringify(data),
    }),

  create: (data: MemoryCreate) =>
    api<SuccessResponse<Memory>>("/memories", {
      method: "POST",
      body: JSON.stringify(data),
    }),
};

// Hook layer — manages state, calls service
export function useMemories(filters?: MemoryFilters) {
  const [memories, setMemories] = useState<Memory[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const fetch = useCallback(async () => { /* ... */ }, [filters]);
  useEffect(() => { fetch(); }, [fetch]);

  return { memories, loading, error, refetch: fetch };
}

// Component layer — consumes hook, renders UI
function MemoryPage() {
  const [searchParams] = useSearchParams();
  const filters = { memory_type: searchParams.get("type"), page: searchParams.get("page") };
  const { memories, loading, error, refetch } = useMemories(filters);

  if (loading) return <Skeleton />;
  if (error) return <ErrorMessage message={error} onRetry={refetch} />;
  return <MemoryList memories={memories} />;
}
```

---

## 9. Shared vs Features

| shared/                                      | features/                                      |
|----------------------------------------------|-------------------------------------------------|
| Button, Input, Modal, Toast, Badge           | ChatBubble, TaskCard, PersonalityCard           |
| Skeleton, Spinner, EmptyState, ErrorMessage  | StreamingIndicator, MemorySearchBar             |
| useFetch, useSSE, useDebounce                | useChat, useTasks, useMemories                  |
| api.ts (fetch wrapper), cn.ts                | chat.service.ts, scheduler.service.ts           |
| SuccessResponse, PaginatedResponse           | Message, Task, Memory, Personality              |
| formatDate, toSearchParams                   | (feature-specific utils if needed)              |
| DashboardLayout, Sidebar, Header             | ChatPage, TaskPage, SettingsPage                |

**Import rules:**
- `features/` → can import from `shared/` and other features' `index.ts`
- `shared/` → **never** imports from `features/`
- `layouts/` → can import from `shared/` only
- `stores/` → can import from `shared/types/` only

---

## 10. Error Handling Strategy

| Layer              | Handles                                    | Shows                          |
|--------------------|--------------------------------------------|--------------------------------|
| `api.ts`           | Non-OK responses → throws `ApiError`       | —                              |
| Custom hooks       | Catches `ApiError`, sets error state        | —                              |
| Components         | Reads `error` from hook                     | `<ErrorMessage>` or toast      |
| `ErrorBoundary`    | Uncaught render errors                      | Full-page error fallback       |
| Route `errorElement` | Route-level crashes                       | Error page with retry          |
| SSE stream         | `event: error` from backend                 | Inline error in chat thread    |

```typescript
// Error flows:
// API error    → ApiError → hook catches → component shows toast/inline
// Render crash → ErrorBoundary → fallback UI with "Try Again"
// SSE error    → parsed in useChat → shown as system message in chat
```
