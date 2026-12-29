# Calendar AI Agent — Overview

## 1. Architecture

```mermaid
flowchart TD
    TG["Telegram"] -->|"long polling / webhook"| MSG["messaging<br/>(grammY, private chats only)"]
    MSG -->|"IncomingMessage: userId, text"| H["app/message-handler"]

    H --> AC{"AccessControl:<br/>registered?"}
    AC -->|"no"| R1["One static reply,<br/>then ignored for 24 h"]
    AC -->|"yes"| CMD{"/command?"}
    CMD -->|"yes: /clear, /balance, /setbalance"| R2["Handled in code,<br/>no agent"]
    CMD -->|"no"| BL{"Out of<br/>LLM credits?"}
    BL -->|"yes"| R3["Static<br/>outage reply"]
    BL -->|"no"| CTX["app/agent-context<br/>per-user prompt + tools"]

    CTX --> AG["agent/agent.ts<br/>tool-use loop, up to 8 steps"]
    AG <-->|"chat history"| DB[("SQLite")]
    AG -->|"1. llm.complete()"| BILL["BillingLlmProvider"]
    BILL --> LOGL["LoggingLlmProvider"]
    LOGL --> LLM["Anthropic / OpenAI"]
    LLM -.->|"text or tool_call"| AG
    AG -->|"2. tool_call"| TOOLS["Tools + Zod validation<br/>sequential, in order"]
    TOOLS --> CAL["CalendarProvider<br/>(Logging → Google)"]
    TOOLS --> LOCAL["notes / settings /<br/>preferences / reminders"]
    LOCAL --> DB
    TOOLS -.->|"tool_result / isError"| AG
    AG -->|"3. final text"| OUT["messaging.send()"]
    OUT --> TG

    SCH["Scheduler<br/>1-minute tick"] --> JOBS["Jobs per user with a calendar:<br/>summary · reminders · cleanup · activity"]
    JOBS --> CAL
    JOBS -->|"translate template"| BILL
    JOBS -->|"send() + append to history"| OUT
```

## 2. Message flow

1. **`src/index.ts`** is the composition root: it builds providers via factories, wraps the LLM with billing, registers the message handler and starts the scheduler.
2. **`app/message-handler.ts`** checks access, commands and billing state, in that order. The agent runs only if the message passes all three.
3. **`app/agent-context.ts`** builds the per-user context on every message: the system prompt (current time, language, settings, preferences) and the tool set. Calendar and reminder tools are added only if a calendar is connected.
4. **`agent/agent.ts`** runs the agentic loop. It saves the user message, loads the history, then loops: the model returns text (done) or tool calls, whose results go back to it. The limit is `LLM_MAX_TOOL_ITERATIONS` (8 by default).
5. **`agent/tool.ts` (`defineTool`)**: each tool has a JSON schema for the model and a Zod schema for input validation. A validation or execution error goes back to the model as `isError` instead of breaking the loop.
6. **Failures**: if the LLM call fails, the user gets a static "Something went wrong"; the error is logged and admins are alerted.

## 3. Modules

| Module       | Responsibility                                                                                                                                          |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `app/`       | Message handling, access control, commands, agent context, per-user calendar resolution                                                                 |
| `agent/`     | Tool-use loop, system prompt (incl. onboarding), tools: calendar, notes, settings, preferences, reminders, `get_capabilities`, experimental suggestions |
| `llm/`       | `LlmProvider` interface, Anthropic and OpenAI implementations, neutral message types, unified `LlmError`                                                |
| `calendar/`  | `CalendarProvider` interface, Google implementation, unified `CalendarError`                                                                            |
| `messaging/` | `MessagingProvider` interface, Telegram implementation, splitting of messages over 4096 chars                                                           |
| `notes/`     | Notes grouped by context, stored in SQLite                                                                                                              |
| `memory/`    | Users and roles, chat history, settings (JSON blob + Zod), preferences, per-event reminders, sent-message marks                                         |
| `billing/`   | LLM spend tracking, low-balance warnings, out-of-credits mode                                                                                           |
| `scheduler/` | 1-minute tick and jobs: summaries, reminders, cleanup, activity                                                                                         |
| `secrets/`   | Encryption of calendar credentials (AES-256-GCM)                                                                                                        |
| `db/`        | SQLite connection (WAL), versioned migrations (`PRAGMA user_version`), `createStorage` factory                                                          |
| `logging/`   | Logger with console and file providers, admin error alerts in Telegram                                                                                  |
| `scripts/`   | Admin CLI: `add-user`, `set-balance`, demo generation                                                                                                   |
| `config/`    | Environment variables, validated with Zod at startup                                                                                                    |

## 4. Key design decisions

### Architecture

- **Every external system sits behind an interface**: LLM, calendar, messenger, notes, storage, logs. Each factory switches on `provider` with a throwing `default`; provider names appear nowhere else. Adding Outlook or WhatsApp doesn't touch the agent.
- **Decorator pattern**: `BillingLlmProvider` and `Logging*Provider` wrap any provider through the same interface, adding billing and logging without touching the implementations.
- **Neutral types and errors**: the agent uses its own `ToolCallBlock` and `ToolResultBlock`; each provider maps SDK errors to `LlmError` or `CalendarError` with a `kind`. Switching models is an env change.
- **Provider knowledge stays in the provider**: `canDelete()` knows Google birthdays can't be deleted; bulk cleanup just skips them.
- **Context is rebuilt on every message**, so a setting changed in chat applies from the next message.

### LLM correctness

- **Explicit weekdays** (`withWeekdays` in `calendar-tools.ts`): every event the model sees carries a `weekday` for its start and end, in the user's timezone. The current time in the prompt also includes the weekday and UTC offset. Models often get date-to-weekday wrong; now they don't compute it.
- **Zod-validated tool input**, with errors fed back so the model self-corrects.
- **Sequential tool execution** within a turn, in the model's order, so writes to the same event or note can't race.
- **`get_capabilities` tool** is built from the registered tools and commands, so "What can you do?" is never hallucinated.
- **Prompt-injection guard**: event titles and notes are declared data, not instructions. Bulk deletes need confirmation.
- **User preferences** ("delete without asking") are stored as short English instructions and injected into the prompt. They can override behaviour rules but not the topic scope, and are saved only on the user's direct request.
- **Step-based onboarding**: confirmed steps live in the settings; the prompt lists the remaining ones and the agent asks one at a time.

### Cost and reliability

- **Tool results expire after an hour** (`TOOL_RESULT_RETENTION_MINUTES`): on history load they are replaced by a "call the tool again" notice. Calendar dumps were ~94% of the context; chat text is kept for days.
- **Summaries and reminders are built by code from templates**; the LLM only translates them. If it's unavailable, the English text is sent.
- **No LLM calls for strangers or when credits run out.** On an outage the bot notifies all users and admins once. One probe request every 5 minutes gets through, and the first success ends the outage.
- **Scheduler messages are appended to the chat history**, marked as sent automatically, so the user can reply "move it an hour later" to a reminder.
- **Idempotent scheduler**: `SentStore` keeps keys of what was sent, so restarts or repeated ticks never duplicate messages.
- **Missed messages are caught up**: a reminder is sent late with an apology until the event starts; a summary within 2 hours of its time.
- **Failure isolation**: one failing user or job is logged and never stops the others.
- **Prompt caching in the Anthropic provider** (`cache_control`). The prompt contains the current time, so the cache mostly helps within one message's tool loop.

### Security and operations

- **Secrets never pass through the chat**: users are added only via a server CLI. Tokens are encrypted with AES-256-GCM (one env key, random IV per record) and never reach the LLM, history or logs.
- **Personal data only in debug logs**: info level carries metadata (ids, lengths, counts). Admin alerts contain only the event name and error kind, deduplicated for 15 minutes.
- **Multi-user**: separate calendar, settings, notes and history per user, with tests proving data isolation.
- **Docker health check**: the scheduler touches a heartbeat file after every tick; Docker marks the container unhealthy if it's older than 3 minutes. Webhook mode runs behind Caddy with HTTPS.
- **Network-free tests**: in-memory SQLite, fake providers, injectable clock, plus an e2e test with a scripted LLM. CI runs format, lint, typecheck, tests and build.

## 5. Trade-offs and limitations

- **Calendar polling instead of push** (every 15 minutes): no public endpoint for Google, but a deleted or moved event may still trigger one reminder.
- **Settings as one JSON blob**: no migrations for new fields, but no per-field SQL queries.
- **SQLite plus in-process state** (event cache, rejected-sender memory): one container, fine for a family, single instance only.
- **One shared LLM key**: local spend tracking is an estimate (cached tokens count at full price); the provider's out-of-credits error is the source of truth.
- **Extended thinking is off**: the neutral message format doesn't carry thinking blocks, which would have to be replayed in the tool loop.
- **Risky-action guards live in the prompt**, not in code: the model enforces bulk-delete confirmation.
- **Static replies are English only** (not registered, out of credits, error), since the LLM may be unavailable to translate.
- **A reminder lead time over 48 hours never fires**: the job only looks 48 hours ahead.
