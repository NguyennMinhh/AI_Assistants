# PROJECT-RULES.md — Frontend (Feature-based)

## Tech Stack
- Framework: React 19 + Vite
- Language: TypeScript (strict mode)
- Styling: Tailwind CSS
- State: Zustand (global) + custom hooks (server state)
- Routing: React Router v6
- Validation: Zod
- Package Manager: pnpm

---

## 1. Feature Structure

```
src/
├── features/
│   ├── chat/              # conversations, messages, SSE streaming
│   ├── memory/            # memory viewer, editor, vector search
│   ├── personality/       # personality CRUD, switcher
│   ├── scheduler/         # tasks, reminders
│   ├── notification/      # notification list, unread badge
│   └── settings/          # user profile, LLM provider config
├── shared/
│   ├── components/        # Button, Input, Modal, Skeleton, Toast
│   ├── hooks/             # useFetch, useSSE, useDebounce
│   ├── layouts/           # DashboardLayout (sidebar + main)
│   ├── lib/               # api.ts (fetch wrapper), utils
│   └── types/             # common types, API response types
├── config/
│   └── constants.ts       # API_BASE_URL, ROUTES, limits
├── routes/
│   ├── index.tsx          # createBrowserRouter config
│   └── routes.ts          # route path constants
├── stores/
│   └── global.store.ts    # Zustand: active personality, sidebar state
├── App.tsx
└── main.tsx
```

Each feature folder:
```
features/[feature]/
├── components/
│   ├── ChatBubble.tsx
│   └── MessageInput.tsx
├── hooks/
│   └── useConversations.ts   # fetch + state for this feature
├── services/
│   └── chat.service.ts       # API call functions (plain fetch)
├── types/
│   └── chat.types.ts
├── pages/
│   └── ChatPage.tsx
├── index.ts                  # barrel exports
└── CONTEXT.md
```

---

## 2. Naming Conventions

| Element          | Convention          | Example                                 |
|------------------|---------------------|-----------------------------------------|
| Feature folders  | kebab-case          | `chat/`, `scheduler/`, `settings/`      |
| Components       | PascalCase          | `ChatBubble.tsx`, `TaskCard.tsx`         |
| Hooks            | camelCase + `use`   | `useConversations.ts`, `useTasks.ts`    |
| Services         | camelCase + `.service` | `chat.service.ts`, `memory.service.ts` |
| Types            | camelCase + `.types`   | `chat.types.ts`, `task.types.ts`       |
| Pages            | PascalCase + `Page` | `ChatPage.tsx`, `MemoryPage.tsx`        |
| Stores           | camelCase + `.store` | `global.store.ts`                       |
| Constants        | UPPER_SNAKE_CASE    | `API_BASE_URL`, `MAX_MESSAGE_LENGTH`    |
| Route paths      | UPPER_SNAKE_CASE    | `ROUTES.CHAT`, `ROUTES.TASK_DETAIL`     |

---

## 3. Feature Rules

**Feature must be self-contained.** Each feature owns its components, hooks, services, types, and pages.

**Export only via `index.ts`.** Other features import from the barrel file, never from internal paths.

**Cross-feature communication uses:**
- Zustand store for shared client state (active personality, notification count)
- URL params / search params for page state (filters, pagination, selected conversation)
- Props passed down from layout or route level

**Feature boundaries:**

| Feature       | Owns                                       | Uses from other features    |
|---------------|--------------------------------------------|-----------------------------|
| chat          | Conversation list, message thread, SSE     | personality (active), memory (context display) |
| memory        | Memory list, editor, search UI             | —                           |
| personality   | Personality cards, create/edit form        | —                           |
| scheduler     | Task list, task form, reminder list        | —                           |
| notification  | Notification dropdown, badge, list page    | —                           |
| settings      | Profile form, LLM provider config          | —                           |

```typescript
// ✅ DO: import from barrel
import { PersonalitySwitcher } from '@/features/personality';

// ✅ DO: import from shared
import { Button } from '@/shared/components';
import { useFetch } from '@/shared/hooks';

// ❌ DON'T: reach into another feature's internals
import { PersonalityCard } from '@/features/personality/components/PersonalityCard';
```

---

## 4. Component Rules

- One component per file, max **150 lines** (split if larger)
- Co-locate: component + test in same folder
- Props always typed with `interface Props {}`
- Prefer composition over prop drilling

```tsx
// Component file structure:
// 1. Imports
// 2. Types
// 3. Component
// 4. Export

interface Props {
  message: Message;
  isStreaming?: boolean;
}

export function ChatBubble({ message, isStreaming = false }: Props) {
  return (
    <div className={cn("rounded-lg p-3", message.role === "user" ? "bg-blue-100" : "bg-gray-100")}>
      <p>{message.content}</p>
      {isStreaming && <span className="animate-pulse">▊</span>}
    </div>
  );
}
```

---

## 5. Code Patterns

### API calls — plain fetch wrapper

```typescript
// shared/lib/api.ts
const API_BASE = import.meta.env.VITE_API_URL || "http://localhost:8000/api/v1";

export async function api<T>(path: string, options?: RequestInit): Promise<T> {
  const res = await fetch(`${API_BASE}${path}`, {
    headers: { "Content-Type": "application/json", ...options?.headers },
    ...options,
  });
  if (!res.ok) {
    const error = await res.json().catch(() => ({ error: { message: "Unknown error" } }));
    throw new ApiError(res.status, error.error?.code, error.error?.message);
  }
  return res.json();
}
```

```typescript
// ✅ DO: API calls live in service files
// features/scheduler/services/task.service.ts
export const taskService = {
  list: (params?: TaskFilters) =>
    api<PaginatedResponse<Task>>(`/tasks?${toSearchParams(params)}`),

  create: (data: TaskCreate) =>
    api<SuccessResponse<Task>>("/tasks", { method: "POST", body: JSON.stringify(data) }),

  update: (id: string, data: TaskUpdate) =>
    api<SuccessResponse<Task>>(`/tasks/${id}`, { method: "PATCH", body: JSON.stringify(data) }),

  delete: (id: string) =>
    api<void>(`/tasks/${id}`, { method: "DELETE" }),
};

// ❌ DON'T: fetch inside components
function TaskPage() {
  const [tasks, setTasks] = useState([]);
  useEffect(() => { fetch("/api/v1/tasks")... }, []); // WRONG
}
```

### Custom hooks for data fetching

```typescript
// ✅ DO: custom hook per resource
// features/scheduler/hooks/useTasks.ts
export function useTasks(filters?: TaskFilters) {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [meta, setMeta] = useState<PaginationMeta | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const fetch = useCallback(async () => {
    setLoading(true);
    setError(null);
    try {
      const res = await taskService.list(filters);
      setTasks(res.data);
      setMeta(res.meta);
    } catch (e) {
      setError(e instanceof ApiError ? e.message : "Failed to load tasks");
    } finally {
      setLoading(false);
    }
  }, [filters]);

  useEffect(() => { fetch(); }, [fetch]);

  return { tasks, meta, loading, error, refetch: fetch };
}
```

### SSE streaming for chat

```typescript
// features/chat/hooks/useChat.ts
export function useChat(conversationId: string) {
  const [streaming, setStreaming] = useState(false);
  const [streamContent, setStreamContent] = useState("");

  const sendMessage = useCallback(async (content: string) => {
    setStreaming(true);
    setStreamContent("");

    const res = await fetch(`${API_BASE}/conversations/${conversationId}/messages`, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ content }),
    });

    const reader = res.body!.getReader();
    const decoder = new TextDecoder();

    // Parse SSE events from stream
    // Accumulate tokens, handle done/error events
    // ...

    setStreaming(false);
  }, [conversationId]);

  return { streaming, streamContent, sendMessage };
}
```

### State management — Zustand (minimal)

```typescript
// stores/global.store.ts
interface GlobalState {
  activePersonalityId: string | null;
  sidebarOpen: boolean;
  unreadCount: number;
  setActivePersonality: (id: string) => void;
  toggleSidebar: () => void;
  setUnreadCount: (n: number) => void;
}

export const useGlobalStore = create<GlobalState>((set) => ({
  activePersonalityId: null,
  sidebarOpen: true,
  unreadCount: 0,
  setActivePersonality: (id) => set({ activePersonalityId: id }),
  toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
  setUnreadCount: (n) => set({ unreadCount: n }),
}));
```

```typescript
// ✅ DO: Zustand for global UI + active selections only
const personality = useGlobalStore((s) => s.activePersonalityId);

// ❌ DON'T: put server data in Zustand
const tasks = useGlobalStore((s) => s.tasks); // WRONG — use useTasks() hook
```

### Routing — React Router v6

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

// routes/index.tsx
export const router = createBrowserRouter([
  {
    element: <DashboardLayout />,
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

```typescript
// ✅ DO: use route constants
navigate(ROUTES.CONVERSATION.replace(":id", String(conv.id)));

// ❌ DON'T: hardcode paths
navigate(`/c/${conv.id}`); // WRONG
```

### Form handling — controlled inputs + Zod

```typescript
// ✅ DO: Zod schema for validation, controlled inputs
const TaskSchema = z.object({
  title: z.string().min(1, "Title is required").max(255),
  priority: z.enum(["low", "medium", "high", "urgent"]),
  due_at: z.string().datetime().optional(),
});

type TaskFormData = z.infer<typeof TaskSchema>;

function TaskForm({ onSubmit }: { onSubmit: (data: TaskCreate) => void }) {
  const [form, setForm] = useState<TaskFormData>({ title: "", priority: "medium" });
  const [errors, setErrors] = useState<Record<string, string>>({});

  const handleSubmit = () => {
    const result = TaskSchema.safeParse(form);
    if (!result.success) {
      setErrors(formatZodErrors(result.error));
      return;
    }
    onSubmit(result.data);
  };
  // ...
}
```

### Error handling

```typescript
// Layered approach:
// 1. API errors     → ApiError class, caught in hooks, shown via toast
// 2. Component errors → React ErrorBoundary wrapping each feature route
// 3. SSE errors     → error event in stream, shown inline in chat

// shared/lib/api.ts
export class ApiError extends Error {
  constructor(public status: number, public code?: string, message?: string) {
    super(message || "Something went wrong");
  }
}
```

---

## 6. Anti-patterns

| ❌ DON'T                                             | ✅ DO                                                   |
|------------------------------------------------------|----------------------------------------------------------|
| `fetch()` inside components                          | Call services from custom hooks                          |
| Server data in Zustand                               | Server data in custom hooks, Zustand for UI state only   |
| Import from another feature's internal files          | Import from `index.ts` barrel                            |
| `any` type                                           | Typed everything, strict mode on                         |
| Inline styles                                        | Tailwind classes                                         |
| Hardcoded API URLs or route paths                    | Use `config/constants.ts` and `ROUTES`                   |
| `useEffect` → `setState` for derived data            | Compute during render                                    |
| Giant 300+ line components                           | Split into smaller composable components (≤150 lines)    |
| Prop drilling 3+ levels deep                         | Composition, Zustand, or context                         |
| `index` as list key                                  | Use unique `id` from data                                |

---

## 7. Git Workflow

**Branch naming:** `[type]/[feature]-[short-description]`
```
feature/chat-sse-streaming
feature/memory-search-ui
fix/notification-badge-count
style/sidebar-responsive
```

**Commit messages:** `[type]: [description]`
```
feat: add SSE streaming for chat messages
fix: correct unread count on notification dismiss
style: improve task form layout on mobile
refactor: extract message parser to shared hook
```

**Types:** `feat`, `fix`, `style`, `refactor`, `docs`, `test`, `chore`

---

## 8. Testing

- Tools: **Vitest** + **React Testing Library**
- Test files: co-located as `[Component].test.tsx`
- Focus testing on: chat SSE flow, task CRUD, personality switching, notification badge
- Skip testing: pure presentational components, layout wrappers

```tsx
// Arrange → Act → Assert
describe("TaskCard", () => {
  it("shows overdue badge when past due date", () => {
    render(<TaskCard task={{ ...mockTask, due_at: "2020-01-01T00:00:00Z" }} />);
    expect(screen.getByText("Overdue")).toBeInTheDocument();
  });
});
```

---

## 9. Tailwind + UI Conventions

- Use `cn()` utility (clsx + tailwind-merge) for conditional classes
- Color palette: define in `tailwind.config.ts` under `extend.colors`
- Dark mode: `class` strategy, toggle via Zustand store
- Responsive: mobile-first (`sm:`, `md:`, `lg:` breakpoints)
- Reusable primitives in `shared/components/`: Button, Input, Modal, Skeleton, Toast, Badge
- No component library dependency — build what you need, keep it lean
