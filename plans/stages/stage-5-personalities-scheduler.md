# Stage 5 — Personalities + Scheduler

> **Goal:** Give the AI different personas. Add a task manager with reminders. By now, the patterns repeat — you'll go faster.

---

## What you'll build

**Personalities:** Create "Assistant", "Socratic Teacher", "Code Reviewer" personas with different system prompts, tones, and temperatures. Switch between them in the chat.

**Scheduler:** A task list + reminders. Celery Beat polls every 60s and sends notifications for due reminders.

---

## New concepts (fewer — patterns are repeating)

### 1. Personalities — just a system prompt on steroids

**Keyword:** `temperature`, `system prompt`

A personality is a row in the database:

```python
class Personality(Base):
    name: str                    # "Code Reviewer"
    description: str             # "Gives blunt, technical feedback"
    system_prompt: str           # "You are a senior engineer reviewing code..."
    temperature: float           # 0.0 = deterministic, 1.0 = creative
    traits: dict                 # {"tone": "direct", "verbosity": "low"}
    is_active: bool
```

When the chat service builds the LLM request, it reads the active personality's `system_prompt` and `temperature`.

**Nothing fundamentally new here.** You've already done CRUD (Stage 2). Personalities are just another CRUD feature. The difference is that your chat service now *uses* the personality data.

---

### 2. Cron expressions

**Keywords:** `cron`, `cron expression`, `Celery Beat`

Cron is a way to express "run this at a specific time."

```
"0 9 * * 1"  = every Monday at 9am
"*/30 * * * *" = every 30 minutes
"0 8 1 * *"  = first day of every month at 8am
```

Format: `minute hour day-of-month month day-of-week`

Your tasks have a `recurrence` field (a cron string). Celery Beat reads these and triggers reminders.

**You don't need to master cron syntax.** Just know what it is. Use [crontab.guru](https://crontab.guru) when you need to write one.

---

### 3. Celery Beat — the scheduler

**Keyword:** `Celery Beat`

Regular Celery runs tasks on-demand (user triggers them). Celery Beat runs tasks on a schedule.

```python
# celery_app.py
from celery.schedules import crontab

app.conf.beat_schedule = {
    "check-reminders-every-minute": {
        "task": "worker.tasks.reminder_tasks.check_and_deliver_reminders",
        "schedule": 60.0,  # every 60 seconds
    }
}
```

You run it as a separate process:
```bash
celery -A worker.celery_app beat --loglevel=info
```

---

### 4. Notifications

**Keyword:** `in-app notification`

When a reminder fires, it creates a `Notification` row in the database. The frontend polls for unread notifications (or you can use WebSockets in a future enhancement).

```
Celery Beat (every 60s)
  → check reminders table for due reminders
  → for each due reminder: create Notification row, mark reminder as delivered
  
Frontend
  → every 30s: GET /notifications?unread=true
  → show badge count
```

This is polling, not real-time push. Simple and good enough for a personal app.

---

## What to build

### Personalities feature
```
src/features/personality/
├── models.py       — Personality model
├── schemas.py      — PersonalityOut, PersonalityCreate, PersonalityUpdate
├── repository.py   — PersonalityRepository
├── service.py      — PersonalityService (CRUD + activate)
└── router.py       — GET/POST/PATCH/DELETE/POST-activate
```

Update `ChatService` to load active personality and inject into LLM call.

Frontend:
```
src/features/personality/
├── PersonalitiesPage.tsx     — list + create/edit/delete
└── PersonalitySwitcher.tsx   — dropdown in chat header
```

### Scheduler feature
```
src/features/scheduler/
├── models.py     — Task, Reminder
├── schemas.py    — TaskOut, TaskCreate, ReminderOut, ReminderCreate
├── repository.py — TaskRepository, ReminderRepository
├── service.py    — SchedulerService
└── router.py     — CRUD for tasks + reminders

src/features/notification/
├── models.py
├── schemas.py
├── repository.py
├── service.py
└── router.py

src/worker/tasks/
└── reminder_tasks.py — check_and_deliver_reminders Celery task
```

---

## Done when

- [ ] Can create personalities with different system prompts
- [ ] Switching the active personality changes how the AI responds
- [ ] Tasks CRUD works (create, list, update status, delete)
- [ ] A reminder set 1 minute in the future fires a notification
- [ ] Notification badge appears in the React UI
- [ ] You recognize that Personalities and Tasks are just Stage 2 patterns repeated
- [ ] You can write a simple cron expression (or look it up and understand what you're reading)

---

## Keywords for this stage

`temperature`, `system prompt`, `cron`, `Celery Beat`, `polling`, `in-app notification`, `CRUD mastery`

---

## Next: [Stage 6 — Docker + Polish](stage-6-docker-polish.md)
