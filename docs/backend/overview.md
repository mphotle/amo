# Amogelang - Backend Overview

> [Docs Home](../README.md) · **Backend Overview** · [Frontend Overview](../frontend/overview.md) · [Stack Decisions](./stack-decisions.md) · [Database Schema (V1)](./data-schema.md) · [Adapters & External Sync](./adapters.md)

> **Amogelang** *(Sotho-Tswana: "welcome / receive")* is a multi-tenant AI receptionist and booking orchestration platform. Its AI assistant persona is **Amo**.

This page is the entry point for the backend design. It covers **what** we are building, **how** the pieces fit together at a high level, and **where** to find the detailed specs.

> **Note:** These docs serve as a directional blueprint and big-picture guide rather than a rigid specification. Whoever implements a component is free to adjust, refine, and optimize its design as needed during development.

## Table of Contents

| Page | Summary |
| :--- | :--- |
| [Frontend Overview (Admin Portal V1)](../frontend/overview.md) | React + Vite SPA, Caddy routing & auth boundary, and Login + 3-screen map |
| [Stack Decisions](./stack-decisions.md) | Tech choices, alternatives ruled out, and team guardrails |
| [Database Schema (V1)](./data-schema.md) | PostgreSQL + `pgvector` SQL schema, RLS policies, and invariants |
| [Adapters & External Sync](./adapters.md) | `ChannelAdapter`, `CalendarAdapter`, and two-way calendar sync |

---

## 1. Product Scope (V1 / MVP)

- **Business model:** One shared multi-tenant codebase supporting both direct micro-SaaS subscriptions and white-label licensing for small businesses, startups, and individuals.
- **Text-first, WhatsApp-primary:** Launch on the **WhatsApp Business Cloud API**. Core logic talks only to a channel-agnostic `ChannelAdapter` so **web chat** and **email** plug in later without refactoring. Voice calls (WebRTC / WhatsApp Calling API) are out of scope for V1.
- **External calendar as the UI:** Rather than building a custom calendar grid, V1 syncs two-way with **Google Calendar** through `CalendarAdapter` (with **Outlook** reserved for later). Business owners manage their schedule and block personal time on their phones.
- **Minimal admin portal (3 screens):**
    1. **Availability Settings:** Working hours, buffers, minimum notice, and Google Calendar connection.
    2. **Catalog Editor:** Structured services/items plus industry-specific JSONB attributes.
    3. **Bookings Table:** Filterable list of appointments with a read-only chat transcript drawer and a reply box for one-click human takeover.

    → See [Frontend Overview (Admin Portal V1)](../frontend/overview.md)
- **Services first (no live inventory in V1):** V1 targets appointment and viewing bookings. Non-bookable listings or products (e.g., apartment units, retail items) support read-only Q&A, viewing bookings, and human-confirmed order requests, never live stock or payment collection in chat.
- **Regulated-industry boundary:** Avoid regulated advisory verticals (medical, legal, financial advice) in V1. Amo sticks strictly to grounded FAQs and scheduling, routing advice requests straight to human consultations or handoff.

---

## 2. Tech Stack at a Glance

| Layer | Choice | Notes |
| --- | --- | --- |
| **Backend Framework** | NestJS | Modular DI structure bridging Spring Boot and TypeScript conventions |
| **ORM & Database** | Drizzle ORM + PostgreSQL (`pgvector`) | Single multi-tenant DB with Row-Level Security (RLS) and Repository classes |
| **Queues & Scheduling** | Redis + BullMQ | Async webhook processing, retries, retention purges, and calendar watch renewals |
| **AI & Validation** | Vercel AI SDK + Zod | Provider-agnostic tool calling and shared runtime schemas (dev starts on Hugging Face) |
| **Runtime & Hosting** | Docker + Docker Compose | Single VPS running API, worker, PostgreSQL (`pgvector`), Redis, and Caddy for HTTPS |

→ See [Stack Decisions](./stack-decisions.md)

---

## 3. High-Level Architecture & Message Flow

Incoming webhooks are acknowledged immediately and processed asynchronously so Meta and Google never time out and trigger duplicate retries.

```mermaid
flowchart TB
    subgraph EXT["1. External Triggers"]
        direction LR
        WA["Customer Message<br/>WhatsApp V1 · Web & Email later"]
        GC["Google Calendar Push<br/>Change ping (no event details)"]
    end

    subgraph INGEST["2. NestJS API (Fast Webhook Path)"]
        API["Webhook Controller<br/>Verify signature · Pre-RLS tenant lookup<br/>Enqueue job immediately"]
    end

    subgraph ASYNC["3. Redis / BullMQ (Async & Scheduled)"]
        direction TB
        Q[("Job Queue & Scheduler<br/>Webhooks · Watch renewals · Retention purges")]
        subgraph WORKERS["Workers (each runs inside a tenant RLS transaction)"]
            direction LR
            W_MSG["Message Worker<br/>Dedupe · Opt-out check<br/>Lazy session rollover"]
            W_SYNC["Calendar Sync Worker<br/>Fetch changed events<br/>using sync_token"]
        end
    end

    subgraph ORCH["4. AI Orchestration"]
        AI["AI Orchestrator (Vercel AI SDK + Zod)<br/>Runs only when status = ai_active"]
    end

    subgraph TARGETS["5. Storage & Outbound Adapters"]
        direction LR
        CH["ChannelAdapter<br/>WhatsApp V1 · Web & Email later<br/>(Sends reply to customer)"]
        subgraph DB["PostgreSQL + pgvector (RLS per tenant_id)"]
            direction LR
            DB_REL[("Relational + JSONB<br/>customers · conversations<br/>catalog_items · bookings")]
            DB_VEC[("pgvector<br/>knowledge_chunks<br/>(FAQs & policies)")]
        end
        CAL["CalendarAdapter<br/>Google V1 · Outlook later<br/>(freeBusy & Events API)"]
    end

    %% Fast acknowledgement before any slow work
    WA -->|"POST webhook"| API
    GC -->|"POST watch ping"| API
    API -.->|"Immediate 200 OK<br/>(prevents retries)"| WA
    API -.->|"Immediate 200 OK"| GC
    API -->|"Enqueue job"| Q

    %% Queue dispatch
    Q -->|"Message job"| W_MSG
    Q -->|"Sync job"| W_SYNC

    %% Message path
    W_MSG -->|"Save msg / load history"| DB_REL
    W_MSG -->|"If ai_active"| AI
    AI -->|"Deterministic tools<br/>(catalog, hours, bookings)"| DB_REL
    AI -->|"RAG search"| DB_VEC
    AI -->|"Check slots / book"| CAL
    W_MSG -->|"Outbound reply"| CH

    %% Calendar sync path
    W_SYNC -->|"Fetch delta events"| CAL
    W_SYNC -->|"Update bookings"| DB_REL

```

→ See [Adapters & External Sync](./adapters.md) for the `ChannelAdapter`, `CalendarAdapter`, and two-way calendar sync contracts.

### Core Architectural Patterns

- **Strict Multi-Tenancy (RLS):** Every tenant-scoped table uses `tenant_id` with `ENABLE` and `FORCE ROW LEVEL SECURITY` under a dedicated non-owner DB role. Pre-tenant entry points (webhooks and login) resolve `tenant_id` through narrow `SECURITY DEFINER` lookup functions before setting `app.current_tenant_id`.
- **Admin Portal Auth:** HTTP-only, `Secure`, `SameSite=Lax` session cookies backed by Redis (already in Docker Compose for BullMQ) and served on the same domain via Caddy (see [Routing, Hosting & Auth Boundary](../frontend/overview.md#2-routing-hosting--auth-boundary)). Passwords use Argon2id (email normalized to lowercase on write and lookup via `resolve_member_by_email`), avoiding `localStorage` tokens and enabling immediate session revocation if a member is disabled or a tenant is paused.
- **Hybrid Data Model:** Exact facts (prices, durations, item specs) live in relational tables (`catalog_items` + `attributes jsonb`) queried by deterministic AI tools. Unstructured FAQs and policies live in `knowledge_chunks` using `pgvector`.
    
    → See [Database Schema (V1)](./data-schema.md)
    
- **Platform-Agnostic Identities & Threads:** Customers are split into `customers` and `customer_identities` so one person maps across channels. Conversations use a **session/thread model** with lazy rollover, channel-agnostic `metadata jsonb`, adapter-level quote stripping for future email support, and a WhatsApp-only partial unique index to guard against concurrent duplicate threads.
- **Domain Split (2-Builder Workflow):**
    - *Core platform & scheduling:* Schema/RLS, `CalendarAdapter`, availability rules, and bookings sync.
    - *Messaging & AI:* `ChannelAdapter` (`WhatsAppAdapter`), BullMQ workers, AI orchestrator, and tools.

---

## 4. Safety & Compliance Guardrails

These are enforced in architecture and code, not just system prompts:

- **Strict context grounding:** Amo never invents prices, slots, or live inventory counts; missing data falls back to booking a consultation or human handoff.
- **Intent routing before reply:** Out-of-scope or regulated advice requests trigger booking or human escalation.
- **Disclosure & opt-out:** Upfront AI disclosure message and keyword-based opt-out tracking (`customer_identities.opted_out_at`). Reversal supports both customer self-service (`optInKeywords`, e.g., `START`, checked before skipping opted-out messages, clearing `opted_out_at` and sending a short confirmation) and manual admin reset only after explicit customer consent.
- **Data minimization & retention:** Zero collection of sensitive identifiers (ID numbers, passwords, card numbers) in chat; automated transcript purging on a configurable retention window; `bookings` preserve history via `ON DELETE RESTRICT` while erasure requests anonymize/remove personal data.
- **Webhook integrity & idempotency:** HMAC signature verification plus unique external message IDs (`external_message_id`) to drop duplicate deliveries safely.
- **Pre-prod safety check:** Dev LLM setup (Hugging Face) is flagged to be replaced before launching pilots.

---

## 5. Deferred Beyond V1

Keeping these out of V1 keeps the schema and backend lean without blocking future expansion:

- **Web chat & email adapters** (interfaces and `metadata jsonb` hooks are already in place)
- **Outlook Calendar adapter** (`outlook` is reserved in `calendar_provider`)
- **Voice calling** (WhatsApp Calling API / WebRTC via LiveKit or Pipecat)
- **Multi-staff assignment** (`staff_members` table; V1 relies on `tenant_calendar_connections`)
- **Live inventory & orders** (via a future `CommerceAdapter` or dedicated `orders` tables)
