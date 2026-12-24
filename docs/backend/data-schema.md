# Database Schema (V1)

> [Docs Home](../README.md) · [Backend Overview](./overview.md) · [Frontend Overview](../frontend/overview.md) · [Stack Decisions](./stack-decisions.md) · **Database Schema (V1)** · [Adapters & External Sync](./adapters.md)

**Amogelang** uses a single multi-tenant PostgreSQL database with **Row-Level Security (RLS)**:

- **1 global root table** (`tenants`, no RLS) - every client/business in the platform.
- **11 tenant-scoped tables** (all carry `tenant_id REFERENCES tenants(id) ON DELETE CASCADE`, with `ENABLE` and `FORCE ROW LEVEL SECURITY`).

Exact dependency versions live in `package.json` and `docker-compose.yml` - only PostgreSQL extension notes that affect schema behavior are called out here.

---

## 1. Full PostgreSQL Schema (SQL)

This SQL is the complete V1 blueprint (enums, constraints, indexes, RLS policies, and pre-tenant lookup functions). In code, Drizzle ORM schema files and `.sql` migrations own the live version.

```sql
-- ============================================================================
-- Prerequisites & Enums
-- ============================================================================
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TYPE tenant_status       AS ENUM ('onboarding', 'active', 'paused');
CREATE TYPE member_role         AS ENUM ('owner', 'admin', 'staff');
CREATE TYPE channel_type        AS ENUM ('whatsapp', 'web', 'email');
CREATE TYPE calendar_provider   AS ENUM ('google', 'outlook');
CREATE TYPE conversation_status AS ENUM ('ai_active', 'human_takeover', 'closed');
CREATE TYPE message_role        AS ENUM ('user', 'assistant', 'human_agent', 'system');
CREATE TYPE booking_status      AS ENUM ('confirmed', 'rescheduled', 'cancelled', 'completed');

-- ============================================================================
-- 1. Tenants, Admin Access & Channels
-- ============================================================================
-- Global root table (no RLS). Every tenant-scoped table references tenants.id.
CREATE TABLE tenants (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name        text NOT NULL,
  -- URL-safe unique business identifier, e.g. 'lerato-hair-studio'
  slug        text NOT NULL UNIQUE,
  status      tenant_status NOT NULL DEFAULT 'onboarding',
  -- Keys: timezone, personaName, aiDisclosureMessage, optOutKeywords, optInKeywords,
  --       transcriptRetentionDays, sessionTimeoutMinutesByChannel
  settings    jsonb NOT NULL,
  created_at  timestamptz NOT NULL DEFAULT now()
);

-- Admin portal users (Availability Settings, Catalog Editor, Bookings Table).
-- Normalize email to lowercase on write/lookup so uniqueness behaves consistently.
CREATE TABLE tenant_members (
  id             uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id      uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  email          text NOT NULL,
  password_hash  text NOT NULL, -- Argon2id hash
  full_name      text,
  role           member_role NOT NULL DEFAULT 'owner',
  is_active      boolean NOT NULL DEFAULT true,
  created_at     timestamptz NOT NULL DEFAULT now(),

  -- Allows one email to belong to multiple businesses later
  CONSTRAINT tenant_members_tenant_email_uidx UNIQUE (tenant_id, email)
);

-- Inbound webhooks resolve tenant_id via resolve_channel_tenant().
CREATE TABLE tenant_channels (
  id                     uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id              uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  channel_type           channel_type NOT NULL,
  external_id            text NOT NULL, -- e.g. Meta phone_number_id or widget key
  credentials_encrypted  text NOT NULL, -- app-level AES-256-GCM (env key, e.g. 'v1:' prefix; not pgcrypto)
  is_active              boolean NOT NULL DEFAULT true,
  created_at             timestamptz NOT NULL DEFAULT now(),

  CONSTRAINT tenant_channels_type_external_uidx UNIQUE (channel_type, external_id)
);

-- ============================================================================
-- 2. Customers & Platform-Agnostic Identities
-- ============================================================================
-- Internal person record scoped to a single tenant (UI label may vary per industry).
CREATE TABLE customers (
  id          uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id   uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  full_name   text, -- nullified on data erasure requests
  created_at  timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX customers_tenant_idx ON customers (tenant_id);

-- Links one customer across WhatsApp, web chat, and email handles.
CREATE TABLE customer_identities (
  id                   uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id            uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  customer_id          uuid NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
  channel_type         channel_type NOT NULL,
  external_identifier  text NOT NULL, -- e.g. '+27821234567' or email address
  opted_out_at         timestamptz,   -- set on optOutKeywords (e.g. STOP); cleared on optInKeywords (e.g. START) or consented admin reset
  created_at           timestamptz NOT NULL DEFAULT now(),

  CONSTRAINT customer_identities_tenant_channel_uidx
    UNIQUE (tenant_id, channel_type, external_identifier)
);

-- ============================================================================
-- 3. Conversations & Messages (Lazy-Rollover Session Model)
-- ============================================================================
CREATE TABLE conversations (
  id                        uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id                 uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  customer_id               uuid NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
  customer_identity_id      uuid NOT NULL REFERENCES customer_identities(id) ON DELETE CASCADE,
  channel_type              channel_type NOT NULL,
  status                    conversation_status NOT NULL DEFAULT 'ai_active',
  -- Channel-specific extras (e.g. email thread_id, subject)
  metadata                  jsonb NOT NULL DEFAULT '{}'::jsonb,
  -- Drives Meta 24h CSW; equals last_message_at when the customer sent the latest message
  last_customer_message_at  timestamptz NOT NULL DEFAULT now(),
  last_message_at           timestamptz NOT NULL DEFAULT now(),
  created_at                timestamptz NOT NULL DEFAULT now()
);

-- Guards WhatsApp (which has no incoming thread ID) against split chats and
-- duplicate-webhook race conditions. Email/web pass thread/conversation IDs
-- and may run parallel open threads.
CREATE UNIQUE INDEX conversations_one_open_whatsapp_uidx
  ON conversations (tenant_id, customer_identity_id)
  WHERE status <> 'closed' AND channel_type = 'whatsapp';

CREATE INDEX conversations_tenant_last_msg_idx
  ON conversations (tenant_id, last_message_at DESC);

CREATE TABLE messages (
  id                   uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id            uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  conversation_id      uuid NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  role                 message_role NOT NULL,
  -- Clean newly written text only (adapters strip quoted email history)
  content              text NOT NULL,
  -- Meta wamid / RFC Message-ID for webhook idempotency (multiple NULLs allowed)
  external_message_id  text,
  -- Channel-specific extras (e.g. email headers, cc, attachment refs)
  metadata             jsonb NOT NULL DEFAULT '{}'::jsonb,
  created_at           timestamptz NOT NULL DEFAULT now(),

  CONSTRAINT messages_tenant_ext_id_uidx UNIQUE (tenant_id, external_message_id)
);

CREATE INDEX messages_conversation_created_idx ON messages (conversation_id, created_at);
CREATE INDEX messages_tenant_created_idx       ON messages (tenant_id, created_at);

-- ============================================================================
-- 4. Hybrid Catalog & RAG Knowledge Base
-- ============================================================================
-- Structured exact facts queried via deterministic AI tools.
-- duration_minutes = NULL marks non-bookable items (e.g. product listings / unit types).
CREATE TABLE catalog_items (
  id                uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id         uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  name              text NOT NULL,
  description       text NOT NULL,
  duration_minutes  integer CHECK (duration_minutes IS NULL OR duration_minutes > 0),
  price_cents       integer CHECK (price_cents IS NULL OR price_cents >= 0),
  currency          text NOT NULL DEFAULT 'ZAR',
  attributes        jsonb NOT NULL DEFAULT '{}'::jsonb, -- static industry-specific specs
  is_active         boolean NOT NULL DEFAULT true,
  created_at        timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX catalog_items_tenant_idx ON catalog_items (tenant_id);

-- Unstructured FAQs (1 row per Q&A pair) and policy/guide chunks for pgvector RAG.
CREATE TABLE knowledge_chunks (
  id            uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id     uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  source_title  text NOT NULL,
  content       text NOT NULL,
  -- Placeholder dimension: match to chosen production embedding model (HNSW vector cap: 2,000 dims;
  -- use halfvec if switching to a larger model such as 3,072 dims).
  embedding     vector(1536) NOT NULL,
  created_at    timestamptz NOT NULL DEFAULT now()
);

-- Critical for multi-tenant RLS + pgvector: lets Postgres run exact filtered scans for small tenants.
CREATE INDEX knowledge_chunks_tenant_idx ON knowledge_chunks (tenant_id);
CREATE INDEX knowledge_chunks_embedding_idx
  ON knowledge_chunks USING hnsw (embedding vector_cosine_ops);

-- ============================================================================
-- 5. Calendar Connections, Availability & Bookings
-- ============================================================================
-- Push webhook lookup uses resolve_calendar_watch_tenant().
-- See docs/backend/adapters.md for how watch_* and sync_token work.
CREATE TABLE tenant_calendar_connections (
  id                 uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id          uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  provider           calendar_provider NOT NULL DEFAULT 'google',
  calendar_id        text NOT NULL, -- e.g. 'primary'
  tokens_encrypted   text NOT NULL, -- app-level AES-256-GCM (env key, e.g. 'v1:' prefix; not pgcrypto)
  sync_token         text,          -- incremental sync cursor from events.list
  watch_channel_id   text UNIQUE,   -- app-generated UUID echoed in X-Goog-Channel-ID
  watch_resource_id  text,          -- provider ID required to call channels.stop
  watch_expires_at   timestamptz,   -- drives BullMQ renewal job
  is_active          boolean NOT NULL DEFAULT true,
  created_at         timestamptz NOT NULL DEFAULT now()
);

CREATE INDEX calendar_conn_watch_expiry_idx
  ON tenant_calendar_connections (watch_expires_at)
  WHERE watch_expires_at IS NOT NULL;

-- Defines when a business is willing to accept bookings (intersected with Calendar freeBusy).
-- No unique constraint on (calendar_connection_id, day_of_week) so split shifts / lunch breaks work.
CREATE TABLE availability_rules (
  id                      uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id               uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  calendar_connection_id  uuid NOT NULL REFERENCES tenant_calendar_connections(id) ON DELETE CASCADE,
  day_of_week             smallint NOT NULL CHECK (day_of_week BETWEEN 0 AND 6), -- 0=Sun, 6=Sat
  start_time              time NOT NULL, -- tenant local wall-clock time (tenants.settings.timezone)
  end_time                time NOT NULL,
  buffer_minutes          integer NOT NULL DEFAULT 0 CHECK (buffer_minutes >= 0),
  min_notice_minutes      integer NOT NULL DEFAULT 60 CHECK (min_notice_minutes >= 0),
  is_active               boolean NOT NULL DEFAULT true,

  CHECK (end_time > start_time)
);

-- Appointment system of record, synced two-way with Google Calendar.
CREATE TABLE bookings (
  id                      uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id               uuid NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  -- RESTRICT protects booking history during customer data erasure requests
  customer_id             uuid NOT NULL REFERENCES customers(id) ON DELETE RESTRICT,
  catalog_item_id         uuid REFERENCES catalog_items(id) ON DELETE SET NULL,
  calendar_connection_id  uuid REFERENCES tenant_calendar_connections(id) ON DELETE SET NULL,
  external_event_id       text, -- Google Calendar event.id
  start_time              timestamptz NOT NULL,
  end_time                timestamptz NOT NULL,
  status                  booking_status NOT NULL DEFAULT 'confirmed',
  notes                   text,
  created_at              timestamptz NOT NULL DEFAULT now(),

  CHECK (end_time > start_time),
  CONSTRAINT bookings_tenant_ext_event_uidx UNIQUE (tenant_id, external_event_id)
);

CREATE INDEX bookings_tenant_start_idx ON bookings (tenant_id, start_time);

-- ============================================================================
-- 6. Row-Level Security (RLS) on All 11 Tenant-Scoped Tables
-- ============================================================================
DO $$
DECLARE
  tbl text;
BEGIN
  FOREACH tbl IN ARRAY ARRAY[
    'tenant_members',
    'tenant_channels',
    'customers',
    'customer_identities',
    'conversations',
    'messages',
    'catalog_items',
    'knowledge_chunks',
    'tenant_calendar_connections',
    'availability_rules',
    'bookings'
  ]
  LOOP
    EXECUTE format('ALTER TABLE %I ENABLE ROW LEVEL SECURITY', tbl);
    EXECUTE format('ALTER TABLE %I FORCE ROW LEVEL SECURITY', tbl);
    EXECUTE format(
      $policy$CREATE POLICY %I ON %I FOR ALL
        USING (tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid)
        WITH CHECK (tenant_id = NULLIF(current_setting('app.current_tenant_id', true), '')::uuid)$policy$,
      'tenant_isolation_' || tbl,
      tbl
    );
  END LOOP;
END $$;

-- ============================================================================
-- 7. Pre-Tenant Lookup Helpers (SECURITY DEFINER)
-- ============================================================================
-- Used strictly before app.current_tenant_id is known (webhooks & admin login).
-- Functions should be owned by a migration/admin role able to bypass RLS,
-- and EXECUTE granted only to the application DB role (revoke from PUBLIC).

CREATE OR REPLACE FUNCTION resolve_channel_tenant(
  p_channel_type channel_type,
  p_external_id  text
)
RETURNS TABLE (tenant_id uuid, credentials_encrypted text)
LANGUAGE sql
SECURITY DEFINER
SET search_path = public
AS $$
  SELECT tc.tenant_id, tc.credentials_encrypted
  FROM tenant_channels tc
  WHERE tc.channel_type = p_channel_type
    AND tc.external_id = p_external_id
    AND tc.is_active = true
  LIMIT 1;
$$;

CREATE OR REPLACE FUNCTION resolve_calendar_watch_tenant(
  p_watch_channel_id text
)
RETURNS TABLE (tenant_id uuid, calendar_connection_id uuid)
LANGUAGE sql
SECURITY DEFINER
SET search_path = public
AS $$
  SELECT c.tenant_id, c.id
  FROM tenant_calendar_connections c
  WHERE c.watch_channel_id = p_watch_channel_id
    AND c.is_active = true
  LIMIT 1;
$$;

-- Returns a set (no LIMIT 1) because UNIQUE (tenant_id, email) allows one email
-- to belong to multiple businesses; UI shows a tenant picker if >1 row matches.
CREATE OR REPLACE FUNCTION resolve_member_by_email(
  p_email text
)
RETURNS TABLE (
  member_id     uuid,
  tenant_id     uuid,
  password_hash text,
  full_name     text,
  role          member_role
)
LANGUAGE sql
SECURITY DEFINER
SET search_path = public
AS $$
  SELECT m.id, m.tenant_id, m.password_hash, m.full_name, m.role
  FROM tenant_members m
  WHERE lower(m.email) = lower(p_email)
    AND m.is_active = true;
$$;
```

---

## 2. Key Invariants & Implementation Gotchas

### Multi-Tenancy & RLS

- **Non-owner application role:** `FORCE ROW LEVEL SECURITY` removes the table-owner bypass, and the NestJS API / BullMQ worker must still connect as a dedicated **non-owner role without `BYPASSRLS`**. (Note: `drizzle-kit` generates `ENABLE ROW LEVEL SECURITY` without `FORCE`, so keep `FORCE` in your custom SQL migration.)
- **Transaction-scoped tenant context:** Always set `app.current_tenant_id` via `SELECT set_config('app.current_tenant_id', $1, true)` inside an explicit transaction (`withTenant()`), never as a bare session-level `SET`, so pooled connections never leak across tenants.
- **Cross-tenant cron jobs:** Scheduled tasks (watch renewals, transcript retention purges) query `tenants` (no RLS) and run one separate `withTenant()` transaction per business.
- **Drizzle release line:** Targets **Drizzle 0.x stable** (the v1 pre-release deprecates `.enableRLS()` in favor of `pgTable.withRLS()`).

### Messaging & Session Behavior

- **Lazy rollover:** No delayed closing jobs. When an inbound message arrives, if the existing thread has `status = 'ai_active'` and has exceeded the tenant's idle timeout (`tenants.settings.sessionTimeoutMinutesByChannel`), close it and open a new one. `human_takeover` threads stay open until manually closed.
- **Timestamp equality invariant (`last_customer_message_at` vs. `last_message_at`):**
    - **Inbound customer message:** Write the **exact same timestamp value** to both columns (e.g., reuse one `message.created_at` or a single `now()` in the same `UPDATE`) - never call `new Date()` twice, or millisecond drift breaks equality checks (`last_customer_message_at = last_message_at` in SQL, or comparing `.getTime()` in JS/TS).
    - **Outbound message (`assistant` / `human_agent`):** Update **only** `last_message_at`.
    - Equality tells you whether the customer spoke last; `last_customer_message_at` alone drives Meta's 24-hour customer service window check.
- **WhatsApp-only partial unique index:** Web chat (client-supplied `externalThreadId`, stored in `conversations.metadata`) and email (`In-Reply-To` / `References` headers) can carry parallel open threads. WhatsApp sends only a flat stream from a phone number, so `conversations_one_open_whatsapp_uidx` prevents concurrent webhooks from splitting one chat into two open rows.
- **Opt-out & opt-in reversal:** Check inbound messages for `tenants.settings.optInKeywords` (e.g., `START`) *before* skipping opted-out threads; when matched, clear `customer_identities.opted_out_at` to `NULL` and send a short confirmation. Admins may also reset `opted_out_at` manually only after explicit customer consent.

### Auth & Secrets

- **Admin portal sessions:** HTTP-only, `Secure`, `SameSite=Lax` session cookies backed by Redis (served on the same domain via Caddy — see [Frontend Overview](../frontend/overview.md#2-routing-hosting--auth-boundary)), avoiding `localStorage` tokens and allowing immediate revocation if a member is disabled or a tenant is paused. Passwords are hashed with **Argon2id**.
- **At-rest secret encryption:** `tenant_channels.credentials_encrypted` and `tenant_calendar_connections.tokens_encrypted` are app-level encrypted using **AES-256-GCM** with an encryption key loaded from env vars (not Postgres-level `pgcrypto`), decrypted only in the service/worker layer right before calling an adapter. Prefixing ciphertexts with a version tag (e.g., `v1:`) enables future key rotation without breaking existing rows.

### Hybrid RAG & `pgvector`

- **FAQ chunking:** Store individual FAQs as **one row per Q&A pair** inside `knowledge_chunks`. Split long policies/guides into sections (roughly 400–800 tokens with 10–20% overlap). Never duplicate exact prices or durations in FAQ text; those belong strictly in `catalog_items`.
- **HNSW filtering trap:** Shared HNSW indexes pull candidates (`hnsw.ef_search`, default `40`) *before* applying `WHERE tenant_id = ...` / RLS, which can starve smaller tenants of matching chunks. `knowledge_chunks_tenant_idx` lets PostgreSQL run fast, exact per-tenant scans while tenants are small; once the table scales, run `SET LOCAL hnsw.iterative_scan = relaxed_order;` inside the tenant transaction (requires `pgvector` `0.8.0+`) alongside cosine ordering (`ORDER BY embedding <=> $1 LIMIT $k`).

### Retention Purge vs. Erasure Requests

- **Retention purge (automatic, time-based):** Recurring BullMQ job loops per tenant and deletes `messages` older than `tenants.settings.transcriptRetentionDays` (plus any closed `conversations` left empty). `bookings` stay untouched.
- **Erasure request (on-demand, per person):** Set `customers.full_name = NULL` and delete the customer's `customer_identities` rows. Because `conversations.customer_identity_id` and `messages.conversation_id` use `ON DELETE CASCADE`, their transcripts are wiped automatically while `bookings` remain protected by `ON DELETE RESTRICT`.

---

## 3. Intentionally Deferred Beyond V1

- **`staff_members`** - Multi-staff assignment (V1 relies on `tenant_calendar_connections`; `calendar_connection_id` is already wired into `availability_rules` and `bookings`).
- **Live inventory & orders** - No `stock_quantity`, `orders`, or `order_items`. Non-bookable products/listings use `catalog_items.duration_minutes = NULL` for read-only Q&A, viewing bookings, and human-confirmed order requests.
- **Raw email archive** - Email adapters will strip quoted history before writing to `messages.content`; any raw backup belongs in object storage, not PostgreSQL.
