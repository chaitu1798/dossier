# Repository Audit

## 1. Repository Identification & Provenance

| Attribute | Value |
|---|---|
| Upstream Repository | `https://github.com/AienTech/dossier.git` (`upstream` remote) |
| Independent Repository | `https://github.com/chaitu1798/dossier.git` (`origin` remote) |
| Upstream Base Release | `v1.16.0` (commit `4810ce9`) |
| Local Working Directory | `e:\dossier\repo` (plus companion Docker wrapper in `e:\dossier\desktop`) |
| Active Development Branch | `develop` (branched from preserved `main`) |
| Submodules | None (`git submodule status` returned empty) |
| Total Preserved Tags | 27 (`v1.0.0` through `v1.16.0`) |

## 2. Git History & Contributor Audit

All commit history and release tags from upstream were preserved intact before creating the `develop` branch. `git shortlog -sn --all` recorded 43 commits across 3 contributors:

| Commits | Author | Email |
|---|---|---|
| 40 | Alien | `hi@aien.me` |
| 2 | Nilu | `nilu.shahmoradi@gmail.com` |
| 1 | Ali Hassan | `alih.qureshi@hotmail.com` |

## 3. Repository Structure

### 3.1 Core Application (`e:\dossier\repo`)
- **`src/app/`**: Next.js 16.4.6 App Router pages, layouts, Server Actions, and API Route Handlers.
  - `(app)/`: Authenticated workspace (`/`, `/agent`, `/applications`, `/applications/[id]`, `/inbox`, `/jobs`, `/new`, `/profile`, `/profile/import`, `/resume`, `/settings`, `/startups`, `/usage`).
  - `(setup)/welcome/`: First-run onboarding.
  - `api/`: 20 REST/OAuth/MCP/SSE/PDF route handlers (`health`, `session`, `export`, `import`, `pdf`, `pdf/[id]`, `downloads/[id]`, `jobs/[id]`, `jobs/[id]/events`, `profile/import`, `google/connect`, `google/callback`, `mcp`, `oauth/*`, `desktop/*`).
  - `print/`: Token-protected print views (`/print/base`, `/print/[doc]/[id]`) rendered by headless Chromium.
  - `dev/`: Development-only galleries (`/dev/documents`, `/dev/jobs`, `/dev/languages`, `/dev/ui`); gated via `if (process.env.NODE_ENV === "production") notFound();`.
- **`src/lib/`**: Domain logic, AI providers, job-search engine, portal DSL, scoring, OAuth/MCP server, notifications, crypto, backups, and Prisma database abstraction.
- **`src/fonts/`**: 23 self-hosted WOFF2 font families (SIL OFL 1.1) loaded via `next/font/local`.
- **`prisma/` & `prisma/sqlite/`**: Dual-engine Prisma 7.10.1 schemas and migrations (PostgreSQL primary + derived SQLite schema).
- **`desktop/`**: Official upstream Electron desktop app (`v1.16.0`) running standalone Next.js + SQLite + Electron Chromium without Docker.
- **`site/`**: Static landing page built by `site/build.sh` and deployed via `.github/workflows/pages.yml`.
- **`.github/workflows/`**: `ci.yml`, `image.yml`, `release.yml`, `desktop.yml`, `pages.yml`.

### 3.2 Companion Wrapper (`e:\dossier\desktop`)
- Custom Electron `35.7.5` Windows NSIS wrapper created before upstream `v1.16.0` introduced native SQLite desktop support.
- Orchestrates `compose.yml` (`postgres:18-alpine` + `ghcr.io/aientech/dossier:latest`) via Docker Desktop CLI.

## 4. Incomplete Modules, Mocks, Hardcoded Configs & Bugs Found

### 4.1 Upstream References & Hardcoded Endpoints
1. **`src/lib/releases.ts`**: Hardcoded `RELEASES_REPOSITORY = "AienTech/dossier"`, `COFFEE_URL`, `DISCORD_URL`. Fixed server-side update checks to support `DOSSIER_RELEASES_REPO`.
2. **`src/lib/announcements/check.ts` & `src/lib/portals/catalog.ts`**: Defaulted to `https://api.dossier.aien.me/v1` without a strict offline kill-switch. Added `DOSSIER_OFFLINE_MODE=on` support across `env.ts`, `update-check.ts`, `announcements/check.ts`, `portals/catalog.ts`, and `usage-ping.ts`.
3. **`src/lib/usage-ping.ts`**: Opt-in daily telemetry targeting `https://telemetry.dossier.aien.me/ping`. Now also suppressed when `DOSSIER_OFFLINE_MODE=on`.
4. **`site/build.sh`**: Hardcoded `https://github.com/AienTech/dossier/pkgs/container/dossier` for download count scraping. Updated to use `${GITHUB_REPOSITORY:-chaitu1798/dossier}`.

### 4.2 Test Mocks vs. Production Code
- **No production mock stubs found**: `src/lib/ai/providers/mock.ts` and `src/lib/ai/test-http.ts` are test helpers (`e2e/fake-ai.mts`, `e2e/fake-jobs.mts`, `e2e/fake-google.mts` are E2E test servers).
- **No `TODO`/`FIXME`/`HACK` placeholders** blocking production flows were found in `src/` or `desktop/`.

### 4.3 Cross-Platform (Windows) & Test Bugs Identified & Fixed
1. **`src/test/db-global-setup.ts`**: Failed on Windows with `spawnSync yarn ENOENT` when invoking `"yarn"` without `.cmd`/Node CLI path. Fixed by invoking `node_modules/prisma/build/index.js` directly with `process.execPath`.
2. **`src/lib/session-audit.test.ts`**: Failed on Windows because `globSync` returned backslash paths (`src\...`) while allowlists used `/`. Fixed by normalizing paths to POSIX slashes.
3. **`src/lib/portals/json-schema.test.ts`**: Failed on Windows due to `\r\n` CRLF checkout line endings in `portal-config.schema.json`. Normalized `\r\n` to `\n` in test comparison.
4. **`src/lib/env.test.ts`**: Expected literal `"/data"` and `"/srv/dossier"`, whereas `path.resolve(...)` produces `"E:\\data"` on Windows. Updated assertions to `path.resolve(...)`.
5. **`src/lib/agent/run.db.test.ts`**: Line 524 assumed the host OS timezone was `UTC`, failing in `Asia/Calcutta` (`IST`). Set `browserTimeZone: "UTC"` in the test fixture.
6. **`src/lib/jobs/runner.ts` & `runner.db.test.ts` / `events/route.db.test.ts`**: Unconditionally awaited `import("./definitions")` even when a job type was already registered in `state.definitions`, causing >3s cold-import timeouts on Windows. Guarded with `if (!state.definitions.has(job.type))` and increased test timeouts.
7. **`src/app/(app)/settings/agent-section.test.tsx` & `applications/[id]/application-view.test.tsx`**: Exposed React 19 `useTransition` / `useOptimistic` timing races under jsdom load; stabilized with explicit `waitFor` settlement checks.
8. **`knip.json` & `desktop/src/{address,bar-colors}.ts`**: Contained stale workspace entries (`desktop/dev`, `design/**`, `telemetry/*`), unlisted `server-only` (Next.js built-in), and 2 unused exports (`isDossierHealth`, `toHex`). Cleaned up so `yarn knip` passes with exit code `0`.
9. **`e:\dossier\desktop\src\config.ts`**: Hardcoded `'E:\\dossier\\.env'` and `'E:\\dossier\\compose.yml'` in packaged mode and did not refresh `compose.yml` on upgrades. Removed hardcoded `E:\dossier` fallbacks in packaged mode and synced `compose.yml` from bundled resources.
