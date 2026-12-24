# Amogelang Documentation

> **Amogelang** *(Sotho-Tswana: "welcome / receive")* is a multi-tenant AI receptionist and booking orchestration platform. Its AI assistant persona is **Amo**.

This folder is the architecture and design hub for **Amogelang**. It covers the V1 backend orchestration, multi-tenant database schema, external channel/calendar adapters, and the thin admin portal.

> **Note:** These docs serve as a directional blueprint and big-picture guide rather than a rigid specification. Whoever implements a component is free to adjust, refine, and optimize its design as needed during development.

---

## Documentation Map

### Backend ([`docs/backend/`](./backend/))

| Doc | Summary |
| :--- | :--- |
| [Backend Overview](./backend/overview.md) | V1 product scope, async message flow, core architectural patterns, safety guardrails, and deferred features |
| [Stack Decisions](./backend/stack-decisions.md) | Backend tech choices (NestJS, Drizzle + PostgreSQL, Redis + BullMQ, Vercel AI SDK + Zod, Docker Compose), ruled-out alternatives, and guardrails |
| [Database Schema (V1)](./backend/data-schema.md) | PostgreSQL + `pgvector` SQL schema, Row-Level Security (RLS) policies, pre-tenant lookup helpers, and implementation invariants |
| [Adapters & External Sync](./backend/adapters.md) | `ChannelAdapter` (`WhatsAppAdapter` V1), `CalendarAdapter` (`GoogleCalendarAdapter` V1), and two-way calendar sync |

### Frontend ([`docs/frontend/`](./frontend/))

| Doc | Summary |
| :--- | :--- |
| [Frontend Overview (Admin Portal V1)](./frontend/overview.md) | React + Vite SPA, Caddy routing & same-origin cookie auth boundary, Login + 3-screen map, shared Zod/TanStack Query rules, and V1 scope boundaries |

---

## Suggested Reading Order

1. **[Backend Overview](./backend/overview.md)** and **[Frontend Overview](./frontend/overview.md)** — Start here for the V1 product scope, what stays out of scope, and how the AI receptionist and thin admin portal divide responsibilities.
2. **[Stack Decisions](./backend/stack-decisions.md)** — Understand why NestJS, Drizzle, Redis/BullMQ, Vercel AI SDK + Zod, and Docker Compose were chosen and what guardrails apply.
3. **[Database Schema (V1)](./backend/data-schema.md)** — Review the multi-tenant RLS setup, customer/conversation identity model, hybrid catalog + `pgvector` storage, and encryption/retention rules.
4. **[Adapters & External Sync](./backend/adapters.md)** — Check the `ChannelAdapter` and `CalendarAdapter` contracts before implementing WhatsApp, Google Calendar push watches, or future integrations.

---

## System Snapshot (V1)

```mermaid
flowchart LR
    OWNER["Business Owner Browser"] -->|"HTTPS · / and /api/*"| CADDY["Caddy (Single Domain)<br/>Static React SPA · Reverse Proxy"]
    CUST["Customer (WhatsApp)"] -->|"POST webhook"| API["NestJS API"]
    GCAL["Google Calendar"] -->|"POST watch ping"| API

    CADDY -->|"/api/* (same-origin cookie)"| API
    API -->|"Enqueue jobs"| REDIS[("Redis + BullMQ")]
    REDIS -->|"Async processing"| WORKER["Workers + AI Orchestrator<br/>(ChannelAdapter · CalendarAdapter)"]
    WORKER -->|"withTenant(tenantId)"| DB[("PostgreSQL + pgvector (RLS)")]
    WORKER -->|"Outbound reply"| CUST
    WORKER -->|"freeBusy & Events"| GCAL
```

* For the detailed async message pipeline, see [High-Level Architecture & Message Flow](./backend/overview.md#3-high-level-architecture--message-flow).
* For the Caddy routing config and admin screens, see [Routing, Hosting & Auth Boundary](./frontend/overview.md#2-routing-hosting--auth-boundary).

---

## Directory Layout

```text
docs/
├── README.md                  # Documentation hub (this page)
├── backend/
│   ├── overview.md            # Product scope, architecture, guardrails
│   ├── stack-decisions.md     # Backend stack choices & alternatives
│   ├── data-schema.md         # Full V1 PostgreSQL + pgvector schema & invariants
│   └── adapters.md            # ChannelAdapter, CalendarAdapter & two-way sync
└── frontend/
    └── overview.md            # Admin Portal V1 (React + Vite + Caddy)
```
