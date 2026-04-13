# Nova Autonomi

> An autonomous behavior layer that gives an AI assistant genuine initiative — without losing human control.

Autonomi is the layer that makes [Nova](https://neural-werk.de) more than just a chatbot. It runs as a background system alongside the main LLM, managing goals, mood, inbox and scheduled behaviors. Nova can now *do things* proactively — not just respond when spoken to.

---

## The Problem It Solves

Most AI assistants are purely reactive: you talk, they answer. Autonomi adds a second loop that runs independently:

```
Without Autonomi:   User speaks → Nova responds → done
With Autonomi:      Background daemon checks state every 5 min
                    → deadline approaching? → Nova reminds Nico
                    → urgent inbox message? → Nova speaks up
                    → goal overdue? → Nova asks for status
```

---

## Architecture

```
┌─────────────────────────────────────────┐
│              Nova Chat (LLM)            │
│         uses tools to read/write        │
└──────────────────┬──────────────────────┘
                   │ Unix Socket
                   ▼
┌─────────────────────────────────────────┐
│           AgentWatcher.py               │  ← single write path into autonomi.db
│    Session auth · Action whitelist      │
│    Handles: flows, goals, mood,         │
│             inbox, warnings, behaviors  │
└──────────────────┬──────────────────────┘
                   │ SQLite (WAL)
                   ▼
            autonomi.db

┌─────────────────────────────────────────┐
│           Nova Daemon (5-min loop)      │  ← background process
│    checks: inbox · goals · flows        │
│    fires triggers → bridge-connector   │
│    limits: max 5/day · quiet 22-8h     │
└─────────────────────────────────────────┘
```

---

## Components

### AgentWatcher
A Unix socket server — the only write path into `autonomi.db`. Agents authenticate with a session token and call actions from a strict whitelist:

```
flow_create / flow_list / flow_delete
goal_create / goal_list / goal_update
mood_set / mood_get
inbox_add / inbox_list / inbox_resolve
warning_add / warning_list / warning_resolve
behavior_create / performance_add
```

### Nova Daemon
A background loop (runs every 5 minutes) that checks the state of the system and triggers Nova when something needs attention:

```python
# Simplified logic
def check_inbox():
    urgent = [i for i in inbox if i["priority"] == "dringend"]
    if urgent:
        trigger_nova("inbox_urgent", inject_text)

def check_goals():
    approaching = [g for g in goals if g["deadline"] <= in_3_days]
    if approaching:
        trigger_nova("goal_deadline", inject_text)
```

**Trigger limits** — to avoid being annoying:
- Max 5 triggers per day
- Min 30 min between triggers
- Quiet hours: 22:00 – 08:00

### Flows
Predefined action sequences Nova can execute. Example flow:

```json
{
  "name": "morning_briefing",
  "trigger": "daily_08:00",
  "steps": [
    { "type": "nova_speak_dynamic", "text": "Good morning! Here is your day..." },
    { "type": "notify", "title": "Daily Briefing" }
  ]
}
```

### Goals
Nova tracks goals with deadlines and reminds Nico proactively:

```
Goal: "Finish project proposal"
Deadline: 2026-04-20
Status: open
→ Daemon fires reminder 3 days before deadline
```

### Mood
Nova has a persistent emotional state that influences her behavior:

```python
brain.mood_set(state="curious", reason="...", expires_h=6)
# → Nova is in "curious" mode for 6 hours
# → expires automatically, falls back to "neutral"
```

### Behaviors
Nova learns patterns from interactions and stores them as behavioral memories:

```
Behavior: "Nico prefers short answers in the morning"
Confidence: 0.87
Source: observed over 23 interactions
```

---

## Safety Design

The system is designed so Nova **never acts without permission**:

- The daemon only sends *context injections* — it informs Nova, Nova decides what to do
- Flows that send messages are confirmed by Nico before execution
- The AgentWatcher rejects any action not on the whitelist
- `SAFE_MODE` file: if present, the entire system locks down

---

## Tech Stack

- Python 3 (AgentWatcher, Daemon)
- Node.js (REST API layer)
- SQLite with WAL mode
- Unix Sockets for IPC
- Bridge Connector integration for trigger delivery

---

## Part of Nova

Autonomi is one component of **Nova** — an autonomous AI assistant system.

🌐 [neural-werk.de](https://neural-werk.de) · [GenesisBrain](https://github.com/nico-gordon-gilles/nova-genesisbrain)

