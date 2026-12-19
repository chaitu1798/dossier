# System Architecture

## 1. High-Level Overview

Dossier is a single-user, self-hosted career and job-application platform built on **Next.js 16 (App Router, `output: "standalone"`)**, **React 19**, **Prisma 7** (dual-target **PostgreSQL 18** or **SQLite**), **Playwright Chromium** for PDF rendering, and pluggable **AI Providers** (local Ollama / LM Studio or hosted OpenAI-compatible / Anthropic / Mistral).

```
┌────────────────────────────────────────────────────────────────────────┐
│ Browser / Electron Desktop Shell (desktop/ or e:\dossier\desktop)      │
└───────────────────────────────┬────────────────────────────────────────┘
                                │ HTTPS (via reverse proxy) or 127.0.0.1
                                ▼
┌────────────────────────────────────────────────────────────────────────┐
│ Next.js 16 Standalone Server (src/proxy.ts + App Router + Server Acts) │
│  ├─ Auth & Session: Argon2id + HKDF-SHA256 + JWE (A256GCM)             │
│  ├─ Background Job Runner (in-process queue, Job table persistence)    │
│  ├─ AI Layer (src/lib/ai/): Fact Guard, Prompts, Provider Adapters     │
│  ├─ Portal DSL Engine (src/lib/portals/): JSON-configured job search   │
│  ├─ MCP Server & OAuth 2.1 (/api/mcp, /api/oauth/*)                    │
│  └─ PDF Print Pipeline (/print/* -> Playwright Chromium or Electron)   │
└───────────────┬────────────────────────────────┬───────────────────────┘
                │                                │
                ▼                                ▼
┌───────────────────────────────┐  ┌─────────────────────────────────────┐
│ Database (Prisma 7 Adapters)  │  │ External / Local Integrations       │
│  ├─ PostgreSQL 18 (@prisma/pg)│  │  ├─ Ollama / LM Studio (local/LAN)  │
│  └─ SQLite (better-sqlite3)   │  │  ├─ OpenAI / Anthropic / Mistral    │
│     via OneAtATime serializer │  │  ├─ JSearch / Adzuna / FreeHire / BA│
└───────────────────────────────┘  │  ├─ Gmail & Google Calendar OAuth2  │
                                   │  └─ Optional project feeds (disabled│
                                   │     when DOSSIER_OFFLINE_MODE=on)   │
                                   └─────────────────────────────────────┘
```

## 2. Frontend Architecture (`src/app/`, `src/components/`, `src/hooks/`)

- **App Router & Layouts**:
  - `src/app/layout.tsx`: Per-request rendering (`await connection()`) to support CSP nonces; injects local font CSS variables (`src/fonts/index.ts`) and theme scheme (`dossier_theme` cookie).
  - `src/app/(app)/layout.tsx`: Enforces `await verifySession()`, renders sidebar navigation, Jump-to command palette (`Ctrl+K`), update/announcement banners, and schedules daily background checks (`after()`).
  - `src/app/print/`: Dedicated print-layout routes (`/print/base`, `/print/[doc]/[id]`) authenticated via signed print tokens (`x-dossier-print-token`).
- **Styling & Fonts**: Tailwind CSS v4 + Radix UI primitives + `@dnd-kit` drag-and-drop; 23 static WOFF2 font families bundled locally (no Type 3 variable-font PDF glitches, zero font CDNs).

## 3. Backend & API Architecture

- **Defense-in-Depth Auth (`src/proxy.ts`, `src/lib/action.ts`, `src/lib/route.ts`)**:
  - `proxy.ts` enforces optimistic cookie verification (`dossier_session` JWE) and attaches per-request CSP nonces.
  - Every Server Action wraps handlers with `action(schema, handler)` (Zod validation + session check + generic error masking).
  - Every Route Handler wraps handlers with `route(handler)` (same-origin `Sec-Fetch-Site`/`Origin` CSRF check + session check + `Cache-Control: private, no-store`).
  - `src/lib/session-audit.test.ts` statically audits the entire codebase so no unprotected route or Server Action can be merged.
- **Background Job Queue (`src/lib/jobs/runner.ts`)**:
  - Single-instance in-process queue backed by the `Job` table, streaming updates via Server-Sent Events (`/api/jobs/[id]/events`).
  - Limits concurrency (`LOCAL_CONCURRENCY = 1` for local LLMs, `HOSTED_CONCURRENCY = 3` for hosted APIs), supports `beside` non-AI jobs, and recovers interrupted jobs on startup (`recoverInterruptedJobs`).
- **AI & Fact Guard (`src/lib/ai/`)**:
  - Translates profile/resume/letter drafting, refinement, posting extraction, scoring, and email drafting into structured outputs checked against Zod schemas.
  - Fact Guard (`fact-guard.ts`) flags claims not grounded in the user's profile or posting.
- **Portal Search DSL (`src/lib/portals/`)**:
  - Declarative JSON portal definitions (`built-in/jsearch.json`, `adzuna.json`, `freehire.json`, `arbeitsagentur.json`) validated against `portal-config.schema.json`.
- **MCP Connector (`src/app/api/mcp/route.ts`, `src/lib/connector/`)**:
  - Streamable HTTP MCP server with OAuth 2.1 Dynamic Client Registration + PKCE (`S256`) and revocable hashed personal tokens (`PersonalToken`).

## 4. Database Layer (`prisma/` & `src/lib/database.ts`)

- **Schema**: `prisma/schema.prisma` (PostgreSQL) and derived `prisma/sqlite/schema.prisma` (`yarn sqlite-schema`) share identical models across Profile (`Profile`, `ProfileField`, `Skill`, `Language`, `Experience`, `Project`, `Education`, `Certification`, `Publication`, `Reference`, `CustomSection`, `CustomItem`, `Fact`), Applications (`Application`, `StatusEvent`, `Document`, `DocumentVersion`, `ChatMessage`, `Offer`, `Interview`, `KnownGap`, `Note`), Job Discovery (`Posting`, `InstalledPortal`, `PortalCatalog`, `PostingFind`, `PostingScore`, `PostingSearch`, `AgentSearch`, `AgentCandidate`, `Startup`, `StartupBlock`), Integrations (`GoogleAccount`, `EmailMessage`, `PersonalToken`, `ClaudePaste`, `NotificationChannel`, `NotificationDelivery`), and System (`Setting`, `LoginThrottle`, `Job`, `AiUsage`).
- **SQLite Concurrency Guard (`OneAtATime`)**: Wraps `PrismaBetterSqlite3` in `src/lib/database.ts` to serialize queries around active transactions so `better-sqlite3`'s single connection cannot interleave external queries into an open transaction.

## 5. Desktop & Infrastructure

- **Docker Production (`Dockerfile`, `compose.production.yml`, `docker/start.sh`)**: Multi-stage Node 24 Trixie Slim build running `prisma migrate deploy`, `seed.mjs`, and `.next/standalone/server.js` alongside headless Chromium (`mem_limit: 1g`).
- **Official Standalone Desktop (`repo/desktop/`)**: Electron 45 app packaging Next.js standalone, Node binary, `better-sqlite3` native binary, SQLite migrations (`server-tools/migrate.mjs`), and Electron-native PDF printing (`print-service.ts`).
- **Legacy Docker Desktop Wrapper (`e:\dossier\desktop/`)**: Electron 35 NSIS wrapper managing Docker Desktop + `compose.yml` via CLI.
