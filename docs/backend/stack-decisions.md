# Stack Decisions

> [Docs Home](../README.md) · [Backend Overview](./overview.md) · [Frontend Overview](../frontend/overview.md) · **Stack Decisions** · [Database Schema (V1)](./data-schema.md) · [Adapters & External Sync](./adapters.md)

This page records **why** we picked each backend technology for **Amogelang**, what alternatives we ruled out, and the guardrails we agreed on to keep the codebase clean for both builders.

Exact package and image versions are intentionally omitted here; let `package.json`, the lockfile, and `docker-compose.yml` own pinned versions. The only exceptions below are rough notes where a release line affects licensing or API syntax.

---

## 1. Backend Framework - NestJS

Our backend workload is almost entirely **I/O-bound orchestration**: receiving webhooks, enforcing tenant isolation, calling LLMs and Google Calendar APIs, and running background jobs. It has no heavy JVM dependencies or CPU-bound numeric workloads.

### Why NestJS Won

- **Shared mental model:** Mirrors Java Spring Boot concepts (modules, controllers, providers, guards, interceptors, DI) while keeping the codebase in TypeScript.
- **Built for our adapter pattern:** `@Injectable()` providers and module tokens make swapping `ChannelAdapter` and `CalendarAdapter` implementations straightforward and testable.
- **Unified API + worker + cron:** `@nestjs/bullmq` and `@nestjs/schedule` let HTTP webhook controllers, background workers, and scheduled jobs (watch renewals, transcript purging) share the same modules and database layer.
- **Centralized guardrails:** Guards and interceptors give us one place for HMAC webhook signature checks, `tenant_id` resolution, and RLS context setup.
- **Decoupled from UI:** Runs as a standalone container alongside PostgreSQL and Redis so webhook ingestion and background workers never tangle with frontend builds.

### Alternatives Ruled Out

- **Next.js Route Handlers:** Great for single-container speed, but lacks DI and fits poorly with long-running background workers and cron jobs.
- **Express:** Familiar and lowest ramp-up, with solid async support in modern releases, but doesn't enforce module structure, DI, or built-in schema validation.
- **Fastify / Hono:** Faster and leaner than NestJS with great TypeScript ergonomics, but require assembling DI and architectural conventions manually.
- **Encore.ts / ElysiaJS:** Code-first infrastructure (Encore) adds platform coupling we don't need alongside Docker Compose; ElysiaJS ties tightly to the Bun runtime.

### Team Guardrails

- Keep controllers thin - don't bury simple admin CRUD endpoints under unnecessary mappers and boilerplate.
- Keep strict interface contracts focused on `ChannelAdapter`, `CalendarAdapter`, and `AiOrchestratorService`.

---

## 2. ORM & Database Layer - Drizzle ORM + PostgreSQL (`pgvector`)

Our database combines **Row-Level Security (RLS)**, **`pgvector` semantic search**, and **`JSONB` catalogs** inside one PostgreSQL instance.

### Why Drizzle Won

- **No fighting PostgreSQL features:** Cleanly runs `SET LOCAL app.current_tenant_id` inside explicit transactions and offers typed definitions for `pgvector` and `JSONB`.
- **Plain `.sql` migrations:** `drizzle-kit` emits readable SQL files, making it easy to place `ENABLE`/`FORCE ROW LEVEL SECURITY`, policies, partial unique indexes, `CHECK` constraints, and `SECURITY DEFINER` helpers right alongside table definitions.
- **Zero codegen & minimal footprint:** Types are inferred straight from TypeScript schema files with no build-time generator step or heavy runtime engine.
- **Syntax note:** Targets **Drizzle 0.x stable** (the v1 pre-release changes RLS helper syntax, e.g. deprecating `.enableRLS()`).

### Alternatives Ruled Out

- **Prisma:** Clean schema DSL and built-in Studio browser, and newer releases removed the heavy Rust query engine - but `pgvector` similarity queries and per-transaction RLS session variables still push us into untyped `$queryRaw` workarounds.
- **TypeORM:** Closest decorator feel to Hibernate/JPA (`@Entity`, `@InjectRepository`), but brings weaker compile-time type safety, uneven maintenance, and awkward RLS/extension wiring.

### Keeping the OOP / Spring Boot Feel

Instead of mixing entities and business logic inside ORM decorators, all Drizzle queries and RLS transaction helpers live strictly inside `@Injectable()` **Repository classes** (`BookingsRepository`, `CatalogRepository`, `CustomersRepository`). Services and adapters work purely with clean domain interfaces, and explicit Drizzle transactions replace `@Transactional`, with no hidden lazy-loading proxies or surprise N+1 queries.

---

## 3. Async Queues & Scheduling - Redis + BullMQ (`@nestjs/bullmq`)

Meta expects WhatsApp webhooks to return `200 OK` within seconds. Running an LLM call, tool executions, and an outbound send easily takes several seconds; if processed inline, Meta assumes a timeout and retries, causing duplicate replies.

### Why Redis + BullMQ Won

- **Fast webhook acknowledgement:** Controllers validate HMAC signatures, enqueue a normalized job to Redis, and return `200 OK` immediately.
- **Built-in resilience & scheduling:** Gives us exponential-backoff retries, rate limiting, and scheduled jobs (daily Google Calendar watch renewals, automated transcript retention purges) with native NestJS decorators.
- **Minimal infra cost:** Free to run locally and self-host inside Docker Compose.

### Alternatives Ruled Out

- **Synchronous in-request processing:** Simplest to wire up, but high risk of webhook timeouts, duplicate customer replies, and dropped messages during API blips.
- **`pg-boss` (PostgreSQL-backed queue):** Avoids running a Redis container, but adds polling/write load to the primary database and integrates less natively with NestJS. Kept as a fallback option if we ever decide to drop Redis.

### Licensing Note: Redis vs. Valkey

- **Redis 8+ (tri-licensed: `RSALv2`, `SSPLv1`, `AGPLv3`):** Free for internal use and safe for selling our proprietary SaaS or white-label platform under `RSALv2`, provided we don't resell Redis itself as a managed database/caching service (and `AGPLv3` only triggers if we modify Redis's own source code and expose it over a network).
- **Valkey escape hatch (`BSD-3-Clause`):** If an enterprise or self-hosted white-label client's license scanner flags `RSALv2`/`AGPLv3`, **Valkey** is a permissive, wire-compatible drop-in swap in `docker-compose.yml` requiring zero BullMQ code changes.

---

## 4. AI Orchestration & Runtime Validation - Vercel AI SDK + Zod

TypeScript interfaces vanish at runtime, so webhook payloads, admin API requests, environment variables, and LLM tool arguments all need strict runtime validation alongside a swappable LLM layer.

### Why Vercel AI SDK Won (LLM Layer)

- **Provider-agnostic:** Unified model interface lets us swap providers (open-weight hosts, routers, frontier APIs, or OpenAI-compatible endpoints) inside one `@Injectable()` **`AiOrchestratorService`** without rewriting tool logic.
- **Lean fit for V1:** Built-in tool-calling loops and native Zod parameter schemas cover deterministic tools + `pgvector` FAQ lookups cleanly, with no Next.js dependency.

### Alternatives Ruled Out

- **LangChain.js / LangGraph:** Built for complex multi-agent state graphs and heavy RAG pipelines - more abstraction and churn than V1 needs.
- **Direct single-provider SDKs:** Lowest overhead, but couples our tool-calling loop and prompt wiring to one vendor.

### Why Zod (`nestjs-zod`) Won (Validation Layer)

- **Single source of truth:** Define each schema once to drive NestJS request validation pipes, webhook parsing, env validation, inferred TypeScript types (`z.infer`), Vercel AI SDK tool parameter definitions, and shared form validation in the [Admin Portal](../frontend/overview.md#4-shared-contracts-forms--state-rules).

### Alternative Ruled Out

- **`class-validator` + `class-transformer`:** Familiar to Spring `@Valid` users, but forces duplicating schemas as both decorator classes (HTTP DTOs) and Zod objects (AI tools).

### Dev LLM Provider & Production Comparison

Development starts on **Hugging Face** (`@ai-sdk/huggingface`) for fast, low-friction experimentation with open-weight models. Because inference reliability varies across open-weight hosts and models, production selection will be determined later. The provider-agnostic design makes it easy to change the LLM API and model with minimal code changes.

---

## 5. Hosting & Local Parity - Docker + Docker Compose

### Why Docker Compose on a Single VPS Won

- **Right-sized for MVP:** Runs our entire stack (NestJS API, BullMQ worker, PostgreSQL (`pgvector`), Redis, and Caddy for automatic HTTPS and [admin SPA serving](../frontend/overview.md#2-routing-hosting--auth-boundary)) from one declarative `docker-compose.yml` file.
- **Private internal networking & persistence:** Services talk over an internal Compose network (database and Redis stay unexposed to the public internet), with named volumes preserving PostgreSQL data across container restarts.
- **One-command parity:** Both builders run the same multi-container layout locally that runs in production on a single host.

### Alternatives Ruled Out

- **Plain Docker CLI:** Manages one container at a time - awkward to wire networks, volumes, and multi-service startup manually.
- **Kubernetes:** Built for multi-server clusters, dozens of microservices, and automated node failover. Control-plane resource overhead and operational complexity (Pods, Ingress, RBAC, persistent volumes) don't pay off until we outgrow single-host deployment.
