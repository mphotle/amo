# Roadmap & Collaboration Guide

> Back to [Docs Home](./README.md) · Related: [Backend Overview](./backend/overview.md) · [Stack Decisions](./backend/stack-decisions.md) · [Database Schema](./backend/data-schema.md) · [Adapters & External Sync](./backend/adapters.md) · [Frontend Overview](./frontend/overview.md)

This is a lightweight milestone map for building **Amogelang** V1 with two builders. Once a bullet becomes a GitHub Issue, **GitHub is the source of truth**, not this file.

---

## 1. Repo Layout

`docs/roadmap.md` sits beside `docs/README.md` because it covers backend, frontend, and infrastructure. Only add folders when the milestone actually needs them.

```text
amo/
├── README.md                     # Optional: short intro + local setup
├── docs/
│   ├── README.md
│   ├── roadmap.md                # This file
│   ├── pre-prod-checklist.md     # Add before M4
│   ├── backend/
│   │   ├── overview.md
│   │   ├── stack-decisions.md
│   │   ├── data-schema.md
│   │   └── adapters.md
│   └── frontend/
│       └── overview.md
├── docker-compose.yml            # M0: Postgres (pgvector) + Redis only; expand for prod in M4
├── apps/
│   ├── api/                      # M0: NestJS API + Drizzle (drizzle/ migrations) + in-process BullMQ in M1
│   └── web/                      # M3: React + Vite + Tailwind + Zod
├── seeds/                        # M1: tenant FAQ Markdown files
└── caddy/
    └── Caddyfile                 # M4: mount the directory, not the single file
```

---

## 2. How We Work

No sprints, story points, or time estimates. Keep everything inside GitHub.

- **Repo ownership:** Stay on the personal account for now; transfer to a shared GitHub Org later if needed (history, issues, and PRs move over cleanly).
- **Tracking:** 5 Milestones (`M0` to `M4`), 1 board (`Todo`, `In Progress`, `In Review`, `Done`), and 5 labels (`area:ai`, `area:web`, `area:core-cal`, `area:msg`, `area:infra`).
- **On-demand issues:** Neither of us pre-creates tickets upfront. Whoever grabs a bullet below opens the issue, assigns themselves, and pings if it blocks the other person.
- **Weekly sync:** One 15-minute (or less) call or voice note: what moved to Done, what is next, and any blockers.

### Git Workflow (Direct Push + Heads-Up PRs)

| Change Type | How to Land It | Wait for Review? |
| :--- | :--- | :--- |
| **Isolated work & docs** | Push straight to `main` (add `Closes #<n>` when finishing an issue) | No |
| **Shared touchpoints** (schema/migrations, RLS, contracts, `package.json`, `docker-compose.yml`, `.env.example`) | Open a PR, merge it | No |
| **Tricky / high-risk logic** (first RLS wrapper, first worker pattern, security/auth once live) | Open a PR for a quick 2-minute sanity check | Yes |

Turn on branch protection once a paying pilot goes live.

### Issue Format (~0.5 to 2 days each)

```markdown
**Goal:** Brief description on what changes or gets unlocked.

**Done when:**
- [ ] Concrete, testable outcome
```

---

## 3. Equal 50/50 Split (AI & Frontend)

AI and Frontend are split evenly by feature so we stay out of the same files. Everything else (`area:core-cal`, `area:msg`, `area:infra`) is grabbed freely.

| Area | Lane A (50%) | Lane B (50%) | Sync Once Upfront |
| :--- | :--- | :--- | :--- |
| **AI (`M1` to `M2`)** | Vercel AI SDK runner, `human_takeover` gate, deterministic tools (catalog, availability, booking), handoff | FAQ seed script, embeddings + pgvector search, system prompt/disclosure, golden FAQ test set | Tool-result shape and prompt constants path |
| **Frontend (`M3`)** | App shell, routing/404, TanStack Query, `Login` + Business Picker, `Availability Settings` | `Catalog Editor` (with key/value attributes), `Bookings Table`, `Transcript Drawer` | API client pattern and layout shell |

---

## 4. Milestones

```mermaid
flowchart LR
    M0["M0<br/>Thin Vertical Slice"]
    M1["M1<br/>Parallel Core"]
    M2["M2<br/>E2E Booking Loop"]
    M3["M3<br/>Admin Portal V1"]
    M4["M4<br/>Pre-Prod & Pilot"]

    M0 --> M1 --> M2 --> M3 --> M4
```

### M0: Thin Vertical Slice

Goal: Get Postgres, Redis, NestJS, multi-tenant RLS, and thin adapter stubs running natively on both laptops.

- `[area:infra]` Add `docker-compose.yml` with only PostgreSQL (`pgvector`) and Redis, plus `.env.example`.
- `[area:infra]` Bootstrap `apps/api` running natively (NestJS, Zod validation, `GET /health` returning `200 OK`).
- `[area:core-cal]` Set up Drizzle (`apps/api/drizzle/`), initial `tenants` migration, and minimal `withTenant()` RLS wrapper.
- `[area:core-cal]` Define thin `ChannelAdapter` and `CalendarAdapter` interfaces (method signatures needed to unblock `M1`).

### M1: Parallel Core Build

Goal: Core database, external adapters, webhook queue (inside the API process), and starter AI pieces work independently (details in `docs/backend/`).

- `[area:infra]` Add minimal GitHub Actions build and typecheck workflow on push.
- `[area:core-cal]` Remaining Drizzle migrations, RLS policies, non-owner DB role, and `SECURITY DEFINER` lookups (per [data-schema.md](./backend/data-schema.md)).
- `[area:core-cal]` `GoogleCalendarAdapter` basics (using env vars or a token helper stub for test accounts) and `AvailabilityService` (per [adapters.md](./backend/adapters.md)).
- `[area:msg]` `WhatsAppAdapter` connected to Meta's free sandbox test number (via HTTPS tunnel) plus BullMQ webhook ingestion running inside the NestJS API process.
- `[area:ai]` Starter AI runner (Lane A) and `seeds/` folder with dev-managed FAQ seed script (Lane B).

### M2: First End-to-End Booking Loop

Goal: First real WhatsApp-to-Google-Calendar booking working on our own phones. We will break down tasks right before starting.

- Wire AI deterministic tools, human handoff, pgvector RAG, and prompt guardrails (50/50 split).
- Add Google Calendar two-way push sync, conflict rules, and watch renewals.

### M3: Thin Admin Portal (Login + 3 Screens)

Goal: Owners can log in, configure hours and services, view bookings, and take over WhatsApp chats (per [frontend/overview.md](./frontend/overview.md)).

- Scaffold `apps/web` (React + Vite + Tailwind + Zod) with Vite's dev proxy mirroring `/api/*`.
- Redis session cookie auth, admin REST endpoints, and AES-256-GCM encryption for stored tenant tokens.
- UI screens (`Login`, `Availability Settings`, `Catalog Editor`, `Bookings Table` + `Transcript Drawer`) split 50/50.

### M4: Pre-Prod & Pilot Readiness

Goal: Package, harden, and deploy V1 on a single VPS for the first real pilot business.

- Write `docs/pre-prod-checklist.md` (prod LLM/embedding swap, FAQ checks, encryption key rotation, retention purge, Meta/Google prod setup).
- Add Dockerfile for `api` (split out a separate `worker` container only if needed), `caddy/Caddyfile` (`/api/*` proxy, `/assets/*` 404, SPA fallback), and full production `docker-compose.yml`.
- Deploy via Docker Compose + Caddy HTTPS, verify DB backups/restore, and enable branch protection.

---

## 5. Out of Scope for V1

- Voice calls, web chat, email, and Outlook adapters.
- Admin UI for `knowledge_chunks` (FAQs stay dev-managed in `seeds/`).
- Custom calendar grid, WebSockets, white-label theming, and team management UI.
- Live inventory, payments/deposits, and regulated advisory verticals.
