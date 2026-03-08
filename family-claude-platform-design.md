# Family Claude AI Platform — Design Document

**Version:** 1.1
**Date:** 2026-03-01
**Author:** James
**Status:** Draft

---

## Table of Contents

1. [Overview](#overview)
2. [Top-Level Architecture](#top-level-architecture)
3. [Phase 1 — PWA Chat App](#phase-1--pwa-chat-app)
4. [Phase 2 — Persistent Multi-User App](#phase-2--persistent-multi-user-app)
5. [Phase 3 — Electron Desktop Agent](#phase-3--electron-desktop-agent)
6. [Educational Mode — Class Projects & Task-Aware Model Routing](#educational-mode--class-projects--task-aware-model-routing)
7. [Cost Model](#cost-model)
8. [Open Questions](#open-questions)

---

## Overview

A self-hosted, family-grade Claude AI platform built in three progressive phases: a lightweight PWA proxy, a persistent multi-user web app, and a fully capable Electron desktop agent. Each phase is designed to be independently deployable and to serve as a foundation for the next.

**Design principles:**
- API key is never exposed to any client
- Per-user system prompts act as a parental control layer
- Kids get safer models and restricted tooling; adults get full capability
- Cost is optimised from day one via pay-as-you-go API rather than flat-rate seats
- Free-tier infrastructure (Vercel + Supabase) keeps operating costs near zero outside of Claude usage

---

## Top-Level Architecture

```mermaid
graph TB
    subgraph Clients["Client Layer"]
        PWA["📱 PWA / Browser\n(Phase 1 & 2)"]
        Electron["🖥️ Electron App\n(Phase 3)"]
    end

    subgraph Edge["Edge / Serverless (Vercel)"]
        Proxy["🔒 API Proxy\nServerless Function\n(key injection + user auth)"]
        StaticFE["⚡ Static Frontend\n(Next.js / React)"]
    end

    subgraph Backend["Backend Services (Phase 2+)"]
        SupabaseAuth["🔑 Supabase Auth\n(magic link)"]
        SupabaseDB["🗄️ Postgres DB\n(conversations, users, prompts)"]
    end

    subgraph Anthropic["Anthropic Platform"]
        Claude["🤖 Claude API\n(Haiku / Sonnet)"]
        Workspaces["📊 Console Workspaces\n(per-user spend caps)"]
    end

    subgraph Agent["Agent Layer (Phase 3 — Electron Main Process)"]
        AgentLoop["🔄 Agent Loop\n(tool-use orchestration)"]
        Tools["🛠️ Tool Suite\nfile · script · web · scheduler"]
        IPC["↔️ IPC Bridge"]
    end

    PWA -->|HTTPS| Proxy
    Electron -->|HTTPS| Proxy
    Electron <-->|IPC| IPC
    IPC <--> AgentLoop
    AgentLoop --> Tools
    AgentLoop -->|API calls| Claude

    Proxy -->|Injects API key +\nsystem prompt| Claude
    Proxy <-->|Validates session| SupabaseAuth
    Proxy <-->|Reads/writes| SupabaseDB

    StaticFE --> PWA
    Claude --> Workspaces
```

---

## Phase 1 — PWA Chat App

### Goals

- Zero-friction family access via bookmarkable URL
- No login system — secret URL token per family member
- Server-side model and prompt selection (parental controls)
- Per-user Claude Console Workspace with a monthly spend cap

### Architecture Flowchart

```mermaid
flowchart TD
    A["👤 Family Member\nOpens bookmarked URL\n/chat?user=<token>"] --> B

    B{"Token valid?\n(checked server-side)"}
    B -- No --> C["❌ 403 — Access Denied"]
    B -- Yes --> D["Resolve user profile\n(model, system prompt, workspace key)"]

    D --> E["Serve PWA Shell\n(Next.js static export)"]
    E --> F["User types message"]
    F --> G["POST /api/chat\n{token, messages}"]

    G --> H["Serverless Function\n(Vercel Edge)"]
    H --> I["Validate token\nLookup user config"]
    I --> J{"User type?"}

    J -- Kids --> K["Model: claude-haiku\nSystem: kids-prompt.txt\nWorkspace: kids-workspace-key"]
    J -- Adults --> L["Model: claude-sonnet\nSystem: adult-prompt.txt\nWorkspace: adult-workspace-key"]

    K --> M["Inject system prompt\nSet API key from env"]
    L --> M
    M --> N["Stream response\nfrom Claude API"]
    N --> O["🔁 Stream back to PWA\n(SSE / ReadableStream)"]
    O --> P["📱 Render in chat UI"]

    subgraph PWAFeatures["PWA Features"]
        Q["📲 Add to Home Screen\n(iOS Safari)"]
        R["🎨 App Manifest\n(icon, theme colour, standalone)"]
        S["💾 Service Worker\n(offline shell caching)"]
    end
```

### Key Design Decisions

**Token-based access** — each family member receives a unique, hard-to-guess URL token (e.g. a UUID or short random string). Tokens are stored in server-side environment config on Vercel. No password UI needed.

**API key isolation** — the Anthropic API key lives only in Vercel environment variables, never in client-side code or responses.

**Per-user Console Workspaces** — each family member maps to a dedicated Claude Console Workspace with an independent monthly spend cap. This provides both billing isolation and the ability to audit usage per person in the Anthropic Console.

**PWA configuration** — a `manifest.json` with `display: standalone` and appropriate icons allows the app to be added to an iPhone home screen, where it launches full-screen with no browser chrome.

---

## Phase 2 — Persistent Multi-User App

### Goals

- Real authentication replacing the URL token approach
- Private, persistent conversation history per user
- Admin panel for the owner (James) to manage system prompts and review spend metadata
- Conversation summaries injected into new sessions for continuity across long-term usage

### Architecture Flowchart

```mermaid
flowchart TD
    A["👤 User visits app"] --> B["Supabase Magic Link Auth\n(email → one-time link)"]
    B --> C{"Session valid?"}
    C -- No --> D["🔒 Auth wall\n(request magic link)"]
    C -- Yes --> E["Load user profile\n(role, model, system prompt)"]

    E --> F{"User role?"}
    F -- owner --> G["👑 Admin Panel\n+ Chat UI"]
    F -- adult --> H["💬 Chat UI\n(Sonnet)"]
    F -- kid --> I["💬 Chat UI\n(Haiku)"]

    G --> J["View: spend metadata\nEdit: system prompts\nManage: users"]

    H --> K["Load conversation history\nfrom Postgres"]
    I --> K
    K --> L["Fetch most recent summary\n(if history > threshold)"]
    L --> M["Inject summary as\nassistant preamble"]
    M --> N["User sends message"]
    N --> O["POST /api/chat\n(with auth session)"]
    O --> P["Serverless: validate session\nappend to DB\nstream from Claude"]
    P --> Q["Save assistant reply\nto conversations table"]
    Q --> R["Background job:\nSummarise if session long"]
    R --> S["💾 Store summary\nin summaries table"]

    subgraph Admin["Admin Panel (owner only)"]
        J
    end
```

### Database ERD

```mermaid
erDiagram
    USERS {
        uuid id PK
        text email
        text display_name
        text role "owner | adult | kid"
        text model "claude-haiku | claude-sonnet"
        text workspace_key "Anthropic workspace API key ref"
        timestamptz created_at
    }

    SYSTEM_PROMPTS {
        uuid id PK
        uuid user_id FK
        text content
        boolean is_active
        timestamptz updated_at
        uuid updated_by FK
    }

    CONVERSATIONS {
        uuid id PK
        uuid user_id FK
        text title
        timestamptz started_at
        timestamptz last_message_at
        boolean is_archived
    }

    MESSAGES {
        uuid id PK
        uuid conversation_id FK
        text role "user | assistant"
        text content
        integer input_tokens
        integer output_tokens
        text model_used
        timestamptz created_at
    }

    SUMMARIES {
        uuid id PK
        uuid conversation_id FK
        text content
        integer message_count_at_summary
        timestamptz created_at
    }

    SPEND_METADATA {
        uuid id PK
        uuid user_id FK
        date month "YYYY-MM"
        integer total_input_tokens
        integer total_output_tokens
        numeric estimated_cost_usd
        timestamptz updated_at
    }

    USERS ||--o{ SYSTEM_PROMPTS : "has"
    USERS ||--o{ CONVERSATIONS : "owns"
    USERS ||--o{ SPEND_METADATA : "tracked by"
    CONVERSATIONS ||--o{ MESSAGES : "contains"
    CONVERSATIONS ||--o{ SUMMARIES : "summarised into"
    SYSTEM_PROMPTS }o--|| USERS : "updated_by"
```

### Schema Notes

- `MESSAGES.content` is **not** visible in the admin panel — the admin can only see `SPEND_METADATA` and `CONVERSATIONS` metadata (title, message count, dates).
- `SPEND_METADATA` is updated via a lightweight background function after each API call, aggregated by user and month.
- `SUMMARIES` store a condensed natural-language recap of a conversation once it exceeds a configurable message count threshold (e.g. 30 messages). The summary is prepended to new sessions to preserve continuity without inflating context window costs.
- Row-Level Security (RLS) in Supabase ensures users can only read their own rows. The admin bypasses RLS via a service-role key used only in server-side functions.

---

## Phase 3 — Electron Desktop Agent

### Goals

- Wrap the Phase 2 chat UI in an Electron shell for desktop use
- Add a Node.js agent loop in the main process with tool-use (file, script, web, scheduler)
- Enforce confirmation dialogs for all destructive operations
- Restrict tool availability based on user type (kids vs adults)
- Package and distribute as `.dmg` / `.exe` per family member

### Electron Process Diagram

```mermaid
flowchart TB
    subgraph Renderer["Renderer Process (Chrome / React UI)"]
        ChatUI["💬 Chat UI\n(Phase 2 web app)"]
        ToolConf["⚠️ Tool Confirmation\nDialog Component"]
        TaskDash["📋 Scheduled Task\nDashboard"]
    end

    subgraph IPC["IPC Bridge (contextBridge / ipcMain + ipcRenderer)"]
        MsgChan["message channel"]
        ToolReq["tool-request channel"]
        ToolResp["tool-response channel"]
        ConfReq["confirmation-request channel"]
        ConfResp["confirmation-response channel"]
    end

    subgraph Main["Main Process (Node.js)"]
        AgentLoop["🔄 Agent Loop\nTool-use orchestration\n(Claude API streaming)"]
        ToolRouter["🗂️ Tool Router\n(validates + dispatches)"]
        Scheduler["⏰ Cron Scheduler\n(node-cron)"]

        subgraph Tools["Tool Implementations"]
            FileRW["📁 File Read/Write\n(fs / path)"]
            ScriptExec["⚙️ Script Exec\n(child_process, sandboxed)"]
            WebFetch["🌐 Web Fetch\n(node-fetch / cheerio)"]
            SysInfo["💻 System Info\n(os, disk stats)"]
        end
    end

    subgraph External["External"]
        ClaudeAPI["🤖 Claude API\n(Anthropic)"]
        FileSystem["📂 Local File System"]
        Internet["🌍 Internet"]
    end

    ChatUI <-->|sends/receives messages| MsgChan
    ChatUI <-->|renders dialog| ToolConf
    ChatUI <-->|shows scheduled tasks| TaskDash

    MsgChan <-->|ipc| AgentLoop
    AgentLoop -->|tool_use block| ToolRouter
    ToolRouter -->|destructive?| ConfReq
    ConfReq --> ToolConf
    ToolConf -->|user approves/denies| ConfResp
    ConfResp --> ToolRouter
    ToolRouter --> FileRW
    ToolRouter --> ScriptExec
    ToolRouter --> WebFetch
    ToolRouter --> SysInfo
    AgentLoop <-->|API calls| ClaudeAPI
    ToolRouter --> ToolResp
    ToolResp --> ChatUI

    FileRW <--> FileSystem
    ScriptExec <--> FileSystem
    WebFetch <--> Internet
    Scheduler -->|triggers agent with task spec| AgentLoop

    subgraph KidBuild["Kids Build (restricted)"]
        KidTools["✅ Allowed:\nFile read (sandboxed dir)\nWeb fetch (allowlist)\n❌ Blocked:\nScript exec\nFile write outside sandbox\nSystem info"]
    end
```

### Tool Permission Matrix

| Tool | Adults | Kids |
|---|---|---|
| File read (any path) | ✅ | ❌ |
| File read (sandbox dir only) | ✅ | ✅ |
| File write | ✅ with confirmation | ❌ |
| File delete | ✅ with confirmation | ❌ |
| Script execution | ✅ with confirmation | ❌ |
| Web fetch (open) | ✅ | ❌ |
| Web fetch (allowlist only) | ✅ | ✅ |
| System info | ✅ | ❌ |
| Cron scheduler | ✅ | ❌ |

### Confirmation Dialog Policy

All tool calls that mutate state require a confirmation dialog in the renderer before the main process executes them. Specifically:

- **File write / delete** — shows path, size estimate, and a diff preview where available
- **Script execution** — shows the exact command to be run, working directory, and a warning banner
- **Web fetch (adults)** — no confirmation required (read-only)
- **Cron task creation** — shows the schedule, the task description, and the tool calls it will invoke

Confirmation dialogs cannot be pre-approved in bulk; each individual destructive call requires a fresh user acknowledgement.

### Packaging

Each family member's build is compiled from the same codebase using a per-user config file (`user.config.json`) baked in at build time. This config specifies:

```json
{
  "userId": "uuid",
  "userType": "kid | adult | owner",
  "allowedTools": ["file_read_sandbox", "web_fetch_allowlist"],
  "sandboxDir": "~/ClaudeFiles/kid1",
  "webFetchAllowlist": ["en.wikipedia.org", "khanacademy.org"]
}
```

Output artifacts: `.dmg` (macOS via `electron-builder`) and `.exe` (Windows via NSIS installer).

---

## Cost Model

### Comparison: Team Plan vs API Pay-As-You-Go

```mermaid
xychart-beta
    title "Estimated Monthly Cost: Team Plan vs API (Family of 4)"
    x-axis ["Team Plan (flat)", "API Light Use", "API Moderate Use", "API Heavy Use"]
    y-axis "USD / month" 0 --> 120
    bar [100, 10, 25, 50]
```

### Detailed Breakdown

```mermaid
graph LR
    subgraph TeamPlan["Option A: Claude Team Plan"]
        T1["$30/seat × 4 members"]
        T2["= $120/month flat"]
        T3["✅ Unlimited usage\n✅ Priority access\n❌ No per-user caps\n❌ Expensive if usage is low\n❌ Requires 5-seat minimum\n   (confirm with Anthropic)"]
        T1 --> T2 --> T3
    end

    subgraph API["Option B: API Pay-As-You-Go (Recommended)"]
        A1["Haiku: $0.80 / 1M input tokens\n$4 / 1M output tokens"]
        A2["Sonnet: $3 / 1M input tokens\n$15 / 1M output tokens"]
        A3["Light: ~$10/month\nModerate: ~$25/month\nHeavy: ~$50/month"]
        A4["✅ Per-user spend caps\n✅ Scales with actual use\n✅ Kids on cheaper Haiku\n✅ Free infra (Vercel + Supabase)\n❌ Variable billing\n❌ No volume discount at low scale"]
        A1 --> A3
        A2 --> A3
        A3 --> A4
    end
```

### Infrastructure Cost Summary

| Service | Phase 1 | Phase 2 | Phase 3 |
|---|---|---|---|
| Vercel (hosting) | Free | Free | Free (web) / N/A (Electron) |
| Supabase (DB + auth) | N/A | Free tier | Free tier |
| Anthropic API | ~$10–50/mo | ~$10–50/mo | ~$10–50/mo |
| Anthropic Team Plan | $100–120/mo | $100–120/mo | $100–120/mo |
| **API total (estimated)** | **~$10–50/mo** | **~$10–50/mo** | **~$10–50/mo** |
| **Team Plan total** | **~$100–120/mo** | **~$100–120/mo** | **~$100–120/mo** |

**Recommendation:** Start with API pay-as-you-go. The break-even point against a Team Plan is approximately 250–300 hours of heavy adult usage per month, which is unlikely for a family of 4. Re-evaluate if usage grows substantially.

---

## Open Questions

The following items require decisions or external confirmation before or during development.

### 1. Admin Panel — Metadata Only vs Message Content Visibility

**Current design:** Admin (James) can view spend metadata, conversation titles, and message counts, but not message content.

**Question:** Should the owner have read access to message content for safety/moderation purposes?

- **Metadata-only** — stronger privacy for family members, simpler trust model, sufficient for spend oversight
- **Full content access** — enables parental review of kids' conversations, but requires clear disclosure to all users and a more cautious RLS policy

*Decision needed before Phase 2 schema is finalised.*

---

### 2. Kids' Permitted Tool Set (Phase 3)

Before building the Phase 3 kids' Electron config, define the approved tool list and sandbox boundaries:

- Which directories are accessible for file read? (e.g. `~/ClaudeFiles/kid1` only)
- Which domains are on the web fetch allowlist?
- Is clipboard read/write in scope?
- Are there time-of-day restrictions on tool use?

*Decision needed before Phase 3 build config is authored.*

---

### 3. Apple App Store Refund — Existing Annual Pro Plan

An active annual Pro plan subscription needs to be refunded before committing to the API-only approach to avoid paying for both.

- Refund eligibility depends on time elapsed since last renewal
- Apple refunds are requested via [reportaproblem.apple.com](https://reportaproblem.apple.com)
- If outside the refund window, consider running Phase 1 in parallel during the remaining subscription period before cutting over

*Action: Initiate refund request as soon as Phase 1 is confirmed viable.*

---

### 4. Anthropic Team Org — Dual-Seat Under Different Emails

**Question:** Can one person hold two seats in a Claude Team organisation under different email addresses (e.g. to separate a personal and admin identity)?

- This is relevant if choosing the Team Plan route
- Anthropic's terms may prohibit this or require seats to map to unique individuals
- Contact Anthropic support at [support.anthropic.com](https://support.anthropic.com) to confirm before purchasing

*Action: Email Anthropic support with the specific question before committing to the Team Plan.*

---

## Educational Mode — Class Projects & Task-Aware Model Routing

> **Status:** Partially scoped (Phase 2 / Phase 3 future consideration). Core ideas captured here for architecture planning.

### Motivation

The current model selection is binary — Haiku for kids, Sonnet for adults. This is too coarse for a student like Bella (age 15, AP classes), where the right model depends not just on *who is asking* but *what kind of task is being performed*. A vocabulary quiz has very different quality requirements than a structured essay review or an AP Chemistry problem set.

This section introduces a **task-context model routing** layer and a **class project scoping** concept that can be layered on top of the Phase 2 user profile system.

---

### Class Project Scoping

Each kid user can have one or more **Class Projects** — named contexts that carry their own system prompt, model preference, allowed tools, and (in Phase 3) a dedicated file sandbox.

```mermaid
erDiagram
    USERS ||--o{ CLASS_PROJECTS : "enrolled in"
    CLASS_PROJECTS {
        uuid id PK
        uuid user_id FK
        text subject "e.g. AP Chemistry, English Lit"
        text grade_level "e.g. AP, standard"
        text default_model "overrides user default"
        text system_prompt_addendum "appended to base prompt"
        boolean tools_enabled
        text sandbox_dir "Phase 3 file scope"
        boolean is_active
        timestamptz created_at
    }
    CLASS_PROJECTS ||--o{ CONVERSATIONS : "scopes"
    CLASS_PROJECTS ||--o{ CLASS_RESOURCES : "has"
    CLASS_RESOURCES {
        uuid id PK
        uuid class_project_id FK
        text label "e.g. Chapter 5 Notes"
        text content_type "text | file_ref | url"
        text content
        timestamptz uploaded_at
    }
```

**Class Resources** are the known information — teacher notes, textbook excerpts, syllabus content — that Bella or another kid uploads into a project. These become the ground-truth corpus for quizzing, summarisation, and revision assistance.

---

### Task-Context Model Routing

Rather than a single model per user, the system selects a model based on the **task type** declared (or inferred) at the start of a conversation. Routing is resolved server-side before the first API call.

```mermaid
flowchart TD
    A["Bella opens Class Project:\nAP Chemistry"] --> B["Select task type"]

    B --> C1["📝 Quiz me"]
    B --> C2["✍️ Essay review / feedback"]
    B --> C3["💬 Explain a concept"]
    B --> C4["🔍 Problem set walkthrough"]
    B --> C5["📚 Summarise my notes"]

    C1 --> D1["Haiku\n(generate quiz questions\nfrom class resources)"]
    C2 --> D2["Sonnet\n(structured feedback,\nrubric-aware)"]
    C3 --> D3["Sonnet\n(depth + accuracy matter)"]
    C4 --> D4["Sonnet\n(step-by-step reasoning)"]
    C5 --> D5["Haiku\n(fast, cheap, sufficient)"]

    D1 -->|future| E1["🔮 Opus subagent review\n(validates quiz accuracy\nbefore delivery to student)"]
    D2 -->|future| E2["🔮 Opus subagent review\n(checks feedback quality\nagainst rubric)"]

    E1 --> F["✅ Deliver to Bella"]
    E2 --> F
    D3 --> F
    D4 --> F
    D5 --> F
```

---

### Future: Opus Subagent Review Pattern

The most sophisticated pattern — worth capturing now even though it is a Phase 3+ feature. The idea is a two-model pipeline:

```mermaid
sequenceDiagram
    participant Bella as 👩‍🎓 Bella (UI)
    participant Orchestrator as 🔄 Orchestrator (server)
    participant Haiku as ⚡ Haiku (producer)
    participant Opus as 🧠 Opus (reviewer)

    Bella->>Orchestrator: "Quiz me on Chapter 5 — cell respiration"
    Orchestrator->>Haiku: Generate 10 quiz questions\nfrom class resource corpus
    Haiku-->>Orchestrator: Draft quiz (10 questions + answers)
    Orchestrator->>Opus: Review draft quiz:\n• Factual accuracy vs source material\n• Age/level appropriateness\n• Question quality and variety
    Opus-->>Orchestrator: Revised quiz + review notes\n(corrected 2 questions, flagged 1 ambiguity)
    Orchestrator-->>Bella: Deliver reviewed quiz\n(Opus-verified, Haiku-speed cost for production)
```

**Why this pattern is worth the cost:** Haiku is fast and cheap for bulk generation; Opus catches factual errors and hallucinations before they reach a student studying for a real AP exam. The review only runs on the draft output, not the full conversation, so Opus token consumption stays bounded.

**Cost estimate for this pattern (per quiz session):**
- Haiku generation: ~2,000 tokens → ~$0.003
- Opus review of draft: ~3,000 tokens → ~$0.045
- Total per quiz: ~$0.05 — very acceptable for high-stakes study sessions

---

### Model Routing Config (Phase 2 Schema Addition)

The task-type routing table would be stored as a JSON config per class project (or as a global default overridable per project):

```json
{
  "task_model_routing": {
    "quiz_generate":      "claude-haiku",
    "quiz_review":        "claude-opus",
    "essay_feedback":     "claude-sonnet",
    "essay_review":       "claude-opus",
    "concept_explain":    "claude-sonnet",
    "problem_walkthrough":"claude-sonnet",
    "summarise":          "claude-haiku"
  },
  "opus_review_enabled": true,
  "opus_review_tasks":   ["quiz_generate", "essay_feedback"]
}
```

This config lives in the `CLASS_PROJECTS` table and is editable by the owner via the admin panel. Opus review can be toggled per task type independently of the producer model.

---

### Open Question: Spend Cap for Opus Usage

Opus is ~15× more expensive than Haiku. The per-user monthly spend cap in the Anthropic Console Workspace applies to all models combined. Before enabling Opus review for Bella's projects, consider:

- Setting a separate, higher cap on Bella's workspace vs younger kids'
- Or tracking Opus calls in `SPEND_METADATA` and enforcing a soft cap in application logic before invoking the review step
- Alternatively: Opus review as an explicit opt-in button per session ("Review this with Opus — ~$0.05"), keeping the default path Sonnet only

---

```mermaid
gantt
    title Family Claude Platform — Build Phases
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y

    section Phase 1 · PWA
    Next.js project setup         :p1a, 2026-03-01, 3d
    Serverless API proxy          :p1b, after p1a, 3d
    Per-user token config         :p1c, after p1b, 2d
    PWA manifest + service worker :p1d, after p1c, 2d
    Deploy to Vercel              :p1e, after p1d, 1d
    Console Workspace setup       :p1f, after p1e, 2d

    section Phase 2 · Persistent
    Supabase project + schema     :p2a, after p1f, 4d
    Auth integration (magic link) :p2b, after p2a, 3d
    Conversation history UI       :p2c, after p2b, 4d
    Summary injection logic       :p2d, after p2c, 3d
    Admin panel                   :p2e, after p2d, 4d

    section Phase 3 · Electron
    Electron shell scaffold       :p3a, after p2e, 3d
    IPC bridge + agent loop       :p3b, after p3a, 5d
    Tool implementations          :p3c, after p3b, 5d
    Confirmation dialog system    :p3d, after p3c, 3d
    Cron scheduler                :p3e, after p3d, 3d
    Per-user build configs        :p3f, after p3e, 2d
    Package dmg + exe             :p3g, after p3f, 2d
```

---

*Document maintained by James · FamilyClaudeApp project · Last updated 2026-03-01*
