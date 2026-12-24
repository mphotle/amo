# Adapters & External Sync

> [Docs Home](../README.md) · [Backend Overview](./overview.md) · [Frontend Overview](../frontend/overview.md) · [Stack Decisions](./stack-decisions.md) · [Database Schema (V1)](./data-schema.md) · **Adapters & External Sync**

**Amogelang** isolates every external messaging channel and calendar provider behind two contracts: **`ChannelAdapter`** and **`CalendarAdapter`**. Core services, BullMQ workers, and the AI Orchestrator talk strictly to these contracts, never to Meta's or Google's SDKs directly.

---

## 1. `ChannelAdapter`

Every messaging integration converts incoming provider webhooks into one normalized **inbound message** shape and delivers replies from one normalized **outbound message** shape.

```mermaid
flowchart TB
    CORE["Core Backend (Channel-Agnostic)<br/>Webhook Controller & Message Worker"]
    CONTRACT["ChannelAdapter Contract<br/>verifySignature · parseInbound · sendMessage"]

    subgraph IMPL["Channel Implementations"]
        direction LR
        WA["WhatsAppAdapter (V1)<br/>Meta Cloud API"]
        WEB["WebChatAdapter (Future)<br/>Widget & Session ID"]
        EM["EmailAdapter (Future)<br/>Headers & Quote Stripping"]
    end

    CORE -->|"Normalized inbound / outbound"| CONTRACT
    WA -.->|"implements"| CONTRACT
    WEB -.->|"implements"| CONTRACT
    EM -.->|"implements"| CONTRACT
```

### Contract Operations

| Operation | Purpose | Inputs | Output |
| :--- | :--- | :--- | :--- |
| **`verifySignature`** | Proves the webhook actually came from the provider before any processing runs | HTTP request headers + unmodified raw request body | Pass / fail |
| **`parseInbound`** | Turns a raw provider webhook payload into normalized messages (returns empty for delivery/read pings) | Raw provider payload | List of normalized inbound messages |
| **`sendMessage`** | Sends a reply out through the channel using that business's credentials | Decrypted channel credentials + outbound message | Delivery confirmation (or error) |

### Normalized Message Shapes

| Message | Key Fields | Maps To / Notes |
| :--- | :--- | :--- |
| **Inbound** | `channelType` | `'whatsapp'`, `'web'`, or `'email'` |
| **Inbound** | `channelExternalId` | Business channel ID (e.g. Meta `phone_number_id`, widget key) used by `resolve_channel_tenant()` |
| **Inbound** | `externalMessageId` | Provider idempotency key (e.g. Meta `wamid`, RFC `Message-ID`) → `messages.external_message_id` |
| **Inbound** | `externalThreadId` *(optional)* | Upstream thread/session ID (e.g. email thread ID, web session ID) → saved in `conversations.metadata` |
| **Inbound** | `senderIdentifier` & `senderName` | Customer handle (phone, BSUID, or email) → `customer_identities.external_identifier` |
| **Inbound** | `text` & `timestamp` | Clean, newly written message text only (email quotes already stripped) → `messages.content` |
| **Inbound** | `metadata` & `rawPayload` | Channel-specific extras (e.g. email headers, `cc`, attachment refs) → `messages.metadata` / `conversations.metadata` |
| **Outbound** | `recipientIdentifier`, `text` | Destination handle and reply body |
| **Outbound** | `replyToMessageId` & `metadata` *(optional)* | Reply context and channel extras (e.g. email subject, `in_reply_to`, `references`, `cc`) |

> **Stateless by design:** Decrypted credentials from `tenant_channels` (app-level encrypted at rest with AES-256-GCM using an env-provided key, not Postgres-level `pgcrypto`, with a version prefix such as `v1:` for future key rotation, and decrypted only in the service/worker layer right before calling the adapter) are passed in by the worker/service layer so adapters hold no database repositories, encryption helpers, or LLM logic.

### `WhatsAppAdapter` (V1)

* **Raw body for HMAC verification:** Meta signs webhooks using the raw HTTP payload bytes. Keep raw body parsing enabled on webhook routes so `verifySignature` inspects unmodified bytes. *(Meta Cloud API signs with the platform's global App Secret, which runs before `resolve_channel_tenant()`.)*
* **Ignore non-message events cleanly:** Delivery receipts, read statuses, and typing callbacks hit the same webhook URL. Return an empty list from `parseInbound` so the controller responds `200 OK` without enqueueing empty jobs.
* **Webhook idempotency:** Map Meta's `wamid` to `externalMessageId`. PostgreSQL enforces `UNIQUE (tenant_id, external_message_id)` on `messages`, allowing workers to drop duplicate retries safely.
* **24-hour customer service window (CSW):** Meta only allows free-form outbound replies within 24 hours of the customer's last inbound message. Before sending a business-initiated reply (such as from the [human-takeover reply box](../frontend/overview.md#3-v1-screen-map-login--3-screens)), check `conversations.last_customer_message_at`. Outside the window, a pre-approved WhatsApp template is required.
* **Username-only users (`BSUID`):** WhatsApp users who hide their phone number arrive with a Business-Scoped User ID instead of a phone number. Store whichever identifier arrives in `customer_identities.external_identifier`, and never assume it is always a dialable number when generating optional `wa.me/` links in the UI.

### `EmailAdapter` (Future - Design Hooks)

Traditional mail servers leave quoted reply history intact so DKIM signatures stay valid and forwarded messages stay self-contained, relying on headers for threading. For an AI receptionist, duplicated quotes waste LLM tokens, add latency, and blur what the customer *just* asked.

When adding `EmailAdapter`:

1. **Thread via headers, not body text:** Read `Message-ID`, `In-Reply-To`, `References`, or a provider `threadId` into `externalThreadId` / `conversations.metadata`. Because `conversations_one_open_whatsapp_uidx` constrains only WhatsApp, email customers can hold multiple open threads at once.
2. **Strip quoted replies inside `parseInbound`:** Store only the newly written text in `messages.content` (stripping HTML markers like `.gmail_quote`, `blockquote.gmail_quote`, Outlook `divRplyFwdMsg`, and plain-text `On ... wrote:` / `>` lines).
3. **Keep raw emails out of PostgreSQL:** Either discard stripped quotes after parsing (leanest; keep threading headers and `cc` in `metadata`), or compress the raw email into object storage and store a pointer in `metadata` (subject to the same retention purge window).
4. **Handle the 3 stripping edge cases:**
   * **First message in a thread (0 prior messages):** Do *not* strip quoted text, as it is often forwarded context the customer meant to share.
   * **Inline replies / empty parse fallback:** If stripping leaves an empty string (or detects text injected inside a quote), fall back to the unstripped body and set `metadata.quote_stripped = false`.
   * **Attachments & signature images:** Never store base64 blobs or inline signature logos in PostgreSQL; store metadata references (filename, MIME type, size) or object storage keys.
5. **Human-CC escalation:** Store `from` and `cc` inside `messages.metadata` so looping in a human team member requires no extra participant table.

### `WebChatAdapter` (Future)

The widget passes a client-generated session ID as `externalThreadId` (stored in `conversations.metadata`, allowing parallel sessions later) and its widget key as `channelExternalId` to resolve `tenant_id`. Idle timeouts come from `tenants.settings.sessionTimeoutMinutesByChannel`.

---

## 2. `CalendarAdapter`

Unlike `ChannelAdapter`, `CalendarAdapter` does **not** decide which slots are bookable. It returns raw *busy blocks* from the provider and manages calendar events and push subscriptions. Business rules (`availability_rules`, buffers, minimum notice, and service duration) live in **`AvailabilityService`**.

```mermaid
flowchart TB
    subgraph CORE["Core Scheduling Layer (Provider-Agnostic)"]
        direction LR
        AS["AvailabilityService<br/>Rules · Buffers · Notice · Duration"]
        SYNC["Calendar Sync Worker<br/>Bookings & Delta Sync"]
    end

    CONTRACT["CalendarAdapter Contract<br/>getBusyBlocks · createBooking · cancelBooking<br/>registerWatch · stopWatch · listChangedEvents"]

    subgraph IMPL["Calendar Implementations"]
        direction LR
        GC["GoogleCalendarAdapter (V1)<br/>freeBusy & Events API"]
        OL["OutlookCalendarAdapter (Future)<br/>Microsoft Graph"]
    end

    AS -->|"Requests raw busy blocks"| CONTRACT
    SYNC -->|"Events & push watches"| CONTRACT
    GC -.->|"implements"| CONTRACT
    OL -.->|"implements"| CONTRACT
```

### Contract Operations

| Operation | Purpose | Inputs | Output |
| :--- | :--- | :--- | :--- |
| **`getBusyBlocks`** | Returns occupied start/end blocks (e.g. Google `freeBusy`); *not* filtered by opening hours | Connection context + date range (`start`, `end`) | List of occupied time ranges |
| **`createBooking`** | Creates an appointment event on the external calendar | Connection context + title, description, start, end, timezone, optional attendee email | `externalEventId` (e.g. Google event ID) |
| **`cancelBooking`** | Removes or cancels an existing external calendar event | Connection context + `externalEventId` | Completion confirmation |
| **`registerWatch`** | Opens a push-notification subscription for two-way sync | Connection context + webhook URL + app-generated `channelId` | `channelId`, `resourceId`, `expiresAt` |
| **`stopWatch`** | Unsubscribes an expiring or disconnected push subscription | Connection context + `channelId` + `resourceId` | Completion confirmation |
| **`listChangedEvents`** | Pulls incremental changes since the previous sync (or full sync when cursor is empty) | Connection context + saved `sync_token` (or empty) | Changed events (`confirmed` / `cancelled`) + new `nextSyncToken` |

* **Connection context passed to every call:** `calendarConnectionId`, `calendarId` (e.g. `'primary'`), and decrypted OAuth tokens from `tenant_calendar_connections.tokens_encrypted` (app-level encrypted at rest with AES-256-GCM, env-provided key, `v1:` prefix for key rotation; not `pgcrypto`).
* **Provider scope:** Matches `calendar_provider` (`'google' | 'outlook'`) in [Database Schema (V1)](./data-schema.md).
* **Naming note:** `getBusyBlocks` replaces the earlier `checkAvailability` label so it is unmistakably clear that provider adapters only report occupied time, while `AvailabilityService` calculates open bookable slots.
* **OAuth token refresh:** Google access tokens expire regularly while refresh tokens persist until revoked. The adapter or OAuth client wrapper refreshes tokens automatically and hands any updated token set back to the calling service to re-encrypt and save in `tenant_calendar_connections.tokens_encrypted`.

---

## Two-Way Calendar Sync (Push Watches & Incremental Sync)

Rather than polling Google Calendar every few seconds to ask *"did anything change?"*, Amogelang registers a **push-notification subscription** (a *watch channel*) using Google's `events.watch` API. Whenever a business owner blocks personal time, moves an appointment, or deletes a booking on their phone, Google pings our webhook URL so we can pull the update right away.

Because push subscriptions are temporary, need to be matched back to the right tenant, and must be stopped cleanly on disconnect, `tenant_calendar_connections` stores four sync columns.

### Column Reference (`tenant_calendar_connections`)

| Column | Who generates it | Purpose |
| :--- | :--- | :--- |
| `watch_channel_id` | **Amogelang** (UUID) | Sent to Google when creating the watch and echoed back in the `X-Goog-Channel-ID` webhook header. Marked `UNIQUE` so `resolve_calendar_watch_tenant()` identifies the tenant and calendar before RLS context is set. |
| `watch_resource_id` | **Google** (API response) | Identifies the watched resource on Google's side. Google's `channels.stop` API requires **both** `watch_channel_id` and `watch_resource_id` to unsubscribe cleanly. |
| `watch_expires_at` | **Google** (API response) | Expiration timestamp for the subscription. Push watches are not permanent, so the daily BullMQ renewal job checks this column to rotate watches before they stop firing. |
| `sync_token` | **Google** (`events.list`) | Incremental sync cursor. Passed back on each `events.list` call so Google returns *only* events changed since the previous fetch. |

### How the Lifecycle Works

```mermaid
sequenceDiagram
    participant Owner as Business Owner (Phone)
    participant Google as Google Calendar API
    participant API as NestJS Webhook / API
    participant Worker as BullMQ Worker
    participant DB as PostgreSQL (RLS)

    Note over API,Google: 1. Setup (during calendar onboarding)
    API->>Google: events.watch (channelId = new UUID, webhook URL)
    Google-->>API: resourceId, expiration
    API->>DB: Save watch_channel_id, watch_resource_id, watch_expires_at
    API->>Google: Initial events.list
    Google-->>API: nextSyncToken
    API->>DB: Save sync_token

    Note over Owner,DB: 2. Owner edits calendar on phone
    Owner->>Google: Blocks time / moves / deletes event
    Google->>API: POST webhook (X-Goog-Channel-ID, no event body)
    API->>DB: resolve_calendar_watch_tenant(watch_channel_id)
    API->>Worker: Enqueue calendar-sync job & return 200 OK
    Worker->>Google: events.list (using saved sync_token)
    Google-->>Worker: Changed events + new nextSyncToken
    Worker->>DB: Update bookings & overwrite sync_token

    Note over Worker,Google: 3. Renewal (scheduled BullMQ job before watch_expires_at)
    Worker->>Google: events.watch (new channelId)
    Google-->>Worker: New resourceId, expiration
    Worker->>DB: Update watch_* columns
    Worker->>Google: channels.stop (old channelId + old resourceId)
```

### Sync Conflict Rules (Google Calendar -> DB, V1)

* **Direction rule:** Google Calendar edits win for time and status changes; Amogelang always re-checks `freeBusy` right before inserting a new booking.
* **Moved or resized event** (matching `bookings.external_event_id`): Update `start_time` and `end_time`, and set `status = 'rescheduled'` (only if currently `'confirmed'` or `'rescheduled'`).
* **Deleted or cancelled event:** Set `status = 'cancelled'` (never delete the booking row, to preserve history).
* **Unmatched events** (not in `bookings`, e.g. personal blocks): Ignore in `bookings`; `getBusyBlocks` / `freeBusy` excludes them automatically.
* **Ignore no-op echoes:** When Amogelang writes or cancels an event and Google sends a watch ping back, skip updates if `start_time`, `end_time`, and `status` already match DB state.
* **Customer notice on external move/cancel:** Send a free-form WhatsApp reply only if the 24-hour customer service window is open; outside the window, require a pre-approved utility template (or flag the booking for manual follow-up in V1).

### Implementation Gotchas

* **Webhooks carry no event details:** Google sends only a lightweight "something changed" ping. Actual changes are always pulled via `events.list` using `sync_token`.
* **Handle the initial `sync` ping:** Right after `events.watch` is registered, Google sends a handshake webhook with `X-Goog-Resource-State: sync`. Acknowledge it with `200 OK` and skip enqueueing a sync job.
* **Never hardcode watch lifetime:** Always rely on the `expiration` timestamp returned when registering the watch and schedule renewals ahead of that deadline.
* **Handle expired `sync_token` (`410 Gone`):** If Google rejects a stale `sync_token` with `410 Gone`, clear it, run a full `events.list` sync, and save the new `nextSyncToken`.
