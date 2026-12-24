# Frontend Overview (Admin Portal V1)

> [Docs Home](../README.md) · [Backend Overview](../backend/overview.md) · **Frontend Overview** · [Stack Decisions](../backend/stack-decisions.md) · [Database Schema (V1)](../backend/data-schema.md) · [Adapters & External Sync](../backend/adapters.md)

The **Amogelang** admin portal is a thin, login-walled dashboard for business owners. It exists only to configure rules and inspect or take over conversations. Day-to-day scheduling stays in Google Calendar, and customer chats happen on WhatsApp.

Because neither builder wants heavy frontend overhead, V1 stays intentionally minimal: **Login plus 3 screens**, zero custom design system, zero SEO requirements, and zero extra Node.js server container in production.

---

## 1. Tech Stack at a Glance

| Layer | Choice | Why It Fits V1 |
| :--- | :--- | :--- |
| **App Framework** | React + Vite (SPA) | Builds into static HTML/JS/CSS served directly by Caddy; simple client-side mental model |
| **Routing** | Client-side router (e.g. React Router or TanStack Router) | Protects dashboard routes and handles deep links like `/bookings/:id` |
| **Styling & Components** | Tailwind CSS (optional: `shadcn/ui` primitives) | Fast utility styling; copy-in accessible tables, drawers, dialogs, and forms when needed |
| **Forms & Validation** | React Hook Form + Zod (`@hookform/resolvers/zod`) | Same Zod schema habit as the NestJS backend with typed field errors |
| **Server State & API Calls** | TanStack Query | Caching, loading/error states, and automatic list refreshes after edits or cancellations |
| **Hosting & Reverse Proxy** | Caddy (same domain via Docker Compose) | Serves static SPA files, proxies `/api/*` to NestJS, manages automatic HTTPS |

**Version note:** Exact package and image versions live in `package.json`, the lockfile, and `docker-compose.yml`.

---

## 2. Routing, Hosting & Auth Boundary

Caddy serves the built React app and proxies API calls under the **same domain**. Because browser requests to `/api/*` are same-origin, the NestJS backend can issue **HTTP-only, `Secure`, `SameSite=Lax` session cookies backed by Redis** without CORS gymnastics or storing tokens in `localStorage`.

```mermaid
flowchart TB
    B["Business Owner Browser"]
    C["Caddy (HTTPS, single domain)<br/>Static SPA files · Reverse proxy"]

    subgraph DOCKER["Internal Docker Compose Network"]
        direction LR
        STATIC["Built React + Vite Files<br/>(dist/ static bundle)"]
        API["NestJS API (api)<br/>Redis session cookies · Argon2id"]
        R[("Redis<br/>Sessions + BullMQ")]
        DB[("PostgreSQL (RLS)")]
    end

    B -->|"HTTPS requests"| C
    C -->|"Page routes (/* fallback to index.html)"| STATIC
    C -->|"/api/* (same-origin cookie)"| API
    API -->|"Validate / revoke session"| R
    API -->|"withTenant(tenantId)"| DB
```

### Caddy Routing Pattern

```caddyfile
app.example.com {
    handle /api/* {
        reverse_proxy api:3000
    }

    # Missing hashed Vite bundles return a true 404 instead of index.html
    handle /assets/* {
        root * /srv/admin
        file_server
    }

    # Everything else falls back to the React SPA (router handles unknown pages)
    handle {
        root * /srv/admin
        try_files {path} /index.html
        file_server
    }
}
```

* **Local development:** Configure Vite's dev server proxy to forward `/api/*` to your local NestJS container/port so cookie behavior mirrors production.
* **Container networking:** `api` is the Docker Compose service name, and NestJS must bind to `0.0.0.0` (not `127.0.0.1`) so Caddy does not return `502 Bad Gateway`.
* **Config mount tip:** Mount the **directory** containing `Caddyfile` rather than binding the single file directly, so editor saves never leave `caddy reload` reading a stale file.
* **Immediate session revocation:** Disabling a user in `tenant_members` or pausing a business in `tenants` deletes/invalidates their Redis sessions right away (see [Auth & Secrets](../backend/data-schema.md#auth--secrets) for session and encryption details).

---

## 3. V1 Screen Map (Login + 3 Screens)

```mermaid
flowchart TB
    LOGIN["Login Screen<br/>(email + password)"]
    PICK["Business Picker<br/>(only if email matches >1 tenant)"]

    subgraph APP["Authenticated Admin Shell"]
        direction LR
        AVAIL["1. Availability Settings<br/>Hours · Split shifts · Buffers<br/>Notice · Google Calendar link"]
        CAT["2. Catalog Editor<br/>Services & items · Price/duration<br/>Key/value JSONB attributes"]
        BOOK["3. Bookings Table<br/>Upcoming / Past / Cancelled<br/>Cancel · Opt-out reset"]
        DRAWER["Transcript Drawer<br/>Read-only history · Reply box<br/>Takeover / Hand back to Amo"]
    end

    LOGIN -->|"1 match"| BOOK
    LOGIN -->|"2+ matches"| PICK
    PICK --> BOOK
    BOOK -->|"Click row"| DRAWER
```

### Screen Breakdown

| Screen | Core Actions | Backing Tables / Endpoints | Key UI Edge Cases |
| :--- | :--- | :--- | :--- |
| **Login (& Business Picker)** | Sign in with email + password; pick a business if the account belongs to multiple tenants; sign out | `tenant_members` (via `resolve_member_by_email`), Redis session | Normalize email to lowercase; show neutral error on bad credentials; only show the picker when >1 active match exists |
| **1. Availability Settings** | Edit weekly open windows (multiple rows per weekday for split shifts/lunch breaks), `buffer_minutes`, `min_notice_minutes`, active toggles; connect or disconnect Google Calendar | `availability_rules`, `tenant_calendar_connections` | Display times in `tenants.settings.timezone`; enforce `end_time > start_time` in Zod before saving; show clear status when Calendar is disconnected or needs re-auth |
| **2. Catalog Editor** | Create, edit, and deactivate items (`name`, `description`, `price_cents`, `currency`, optional `duration_minutes`, `is_active`); manage `attributes` via a key/value row editor | `catalog_items` | Leaving `duration_minutes` blank marks an item non-bookable (read-only Q&A / viewing / manual request); format cents to display currency cleanly; never make owners edit raw JSON |
| **3. Bookings Table + Transcript Drawer** | Filter by *Upcoming*, *Past*, or *Cancelled*; cancel a booking; open the linked chat transcript; send a human reply (triggers `human_takeover`); close or hand back to Amo; reset opt-out status | `bookings`, `conversations`, `messages`, `customer_identities` | Fetch messages on drawer open (no WebSockets needed); check `last_customer_message_at` before replying on WhatsApp and warn if the [24-hour customer service window](../backend/adapters.md#whatsappadapter-v1) has expired; only render an optional `wa.me/` fallback link when `external_identifier` is a phone number (not a BSUID); only allow manual opt-out reset after confirmed customer consent |

---

## 4. Shared Contracts, Forms & State Rules

* **Single Zod convention:** Keep form validation schemas aligned with NestJS DTO schemas (`nestjs-zod` — see [Stack Decisions](../backend/stack-decisions.md#why-zod-nestjs-zod-won-validation-layer)). Note that HTTP JSON sends dates as strings, so validate ISO date/time strings at the API boundary rather than assuming raw `Date` objects.
* **No manual type drift:** Either put shared Zod schemas/types in a small workspace package (e.g. `packages/shared`) or generate a typed API client from NestJS's OpenAPI document.
* **Cache invalidation over local state juggling:** Use TanStack Query mutations to invalidate the relevant query key after actions (saving hours, editing a catalog item, cancelling a booking, sending a takeover reply, or resetting `opted_out_at`).
* **Keep forms thin:** Use React Hook Form with the Zod resolver for Login, Availability Settings, and Catalog Editor; keep the transcript reply box as a simple controlled form with optimistic disable-while-sending to prevent double sends.
* **No frontend secrets:** Never expose provider tokens, webhook secrets, or `credentials_encrypted` / `tokens_encrypted` values to the browser. Return only safe display flags (for example, `googleCalendarConnected: true` and the calendar name/ID).

---

## 5. Intentionally Out of Scope (V1)

* **FAQ / Knowledge Base editor (`knowledge_chunks`):** Kept dev-managed via versioned Markdown seed scripts per tenant so the team can tune chunking, prompts, and retrieval quality before exposing raw editing to business owners.
* **Custom calendar grid:** Owners view daily schedules and block personal time directly in Google Calendar on their phones.
* **Real-time inbox / WebSockets:** Opening the transcript drawer runs a standard fetch; live typing indicators and push updates are deferred.
* **White-label theming & custom domains:** Deferred until after pilot launches on one shared UI.
* **Team / staff management UI:** `tenant_members` exists for login and future roles, but invite/role-management screens and multi-staff schedules are deferred.
* **Live inventory, deposits & payments:** No stock counters or checkout flows in V1.

---

## 6. Suggested Repo Placement

```text
<repo-slug>/
├── apps/
│   ├── api/                  # NestJS backend + BullMQ worker + Drizzle
│   └── web/                  # React + Vite + Tailwind + Zod admin portal
├── packages/
│   └── shared/               # Optional shared Zod schemas / API types
├── docs/                     # Architecture & design docs
│   ├── README.md             # Documentation hub
│   ├── backend/              # Backend overview, stack decisions, schema, adapters
│   └── frontend/             # Admin portal overview (this file)
├── seeds/                    # Dev-managed FAQ/policy Markdown seeds per tenant
└── docker-compose.yml        # PostgreSQL (pgvector), Redis, api, worker, Caddy
```

