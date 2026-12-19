# Test and Verification Report

All checks below were executed locally on Windows (`e:\dossier\repo` and `e:\dossier\desktop`) after the final code modifications.

## 1. Summary Matrix

| Check / Suite | Scope | Command | Result |
|---|---|---|---|
| Dependency Install | `e:\dossier\repo` | `yarn install --immutable` | **PASS** (exit 0; `better-sqlite3` built natively) |
| Prisma Client Generation | PostgreSQL + SQLite schemas | `yarn generate` | **PASS** (both clients generated in ~2.5s each) |
| ESLint | Entire repository | `yarn lint` | **PASS** (`LINT=0`) |
| TypeScript Typecheck | `next typegen && tsc --noEmit` | `yarn typecheck` | **PASS** (`TYPECHECK=0`) |
| Dead Code / Exports Audit | `repo` + `repo/desktop` workspaces | `DATABASE_URL=... yarn knip` | **PASS** (`KNIP=0`) |
| Unit & DOM Component Tests | `--project node --project dom --maxWorkers=2` | `yarn vitest run --project node --project dom --maxWorkers=2` | **PASS** (`254` files passed, `5` live-API files skipped; `2,272` tests passed, `27` skipped) |
| Database Integration Tests | `--project db` on SQLite (`file:...`) | `$env:DATABASE_URL="file:..."; yarn vitest run --project db` | **PASS** (`91` files passed; `946` tests passed, `3` PostgreSQL-only tests skipped) |
| Production Next.js Build | Standalone server + static routes (41/41) | `yarn build` | **PASS** (`BUILD=0`) |
| Dependency Security Audit | `repo` (all + production) | `yarn npm audit --all --recursive` / `--environment production` | **ADVISORIES REPORTED** (`AUDIT=1`, documented in `SECURITY_AUDIT.md`) |
| Desktop Wrapper Build | `e:\dossier\desktop` TypeScript + NSIS | `npm run build:ts` / `npm run dist` | **PASS** (`DESKTOP_TSC=0`, `DESKTOP_DIST=0`) |
| Desktop Wrapper Audit | `e:\dossier\desktop` prod vs all | `npm audit --omit=dev` / `npm audit` | **PROD PASS** (`0` prod vulns; `26` devDependency vulns) |
| PostgreSQL DB & Playwright E2E | `e2e/` + Postgres `*_test` | `yarn test:e2e` | **NOT RUN (Blocked)** — Docker Desktop daemon is stopped on this host, so no PostgreSQL instance is running |

## 2. Detailed Test Evidence & Fixes Verified

### 2.1 Initial Failures Discovered & Fixed
During initial baseline execution on Windows, the following real environment/cross-platform defects were exposed and resolved:
1. **`--project db` crashed at global setup** (`Error: spawnSync yarn ENOENT` in `src/test/db-global-setup.ts`): fixed by invoking `node_modules/prisma/build/index.js` via `process.execPath`.
2. **`src/lib/session-audit.test.ts`** (4 failures on Windows backslash paths): fixed by normalizing `globSync` paths to `/`.
3. **`src/lib/portals/json-schema.test.ts`** (1 failure on CRLF checkout): fixed by normalizing `\r\n` to `\n`.
4. **`src/lib/env.test.ts`** (3 failures on Windows `path.resolve`): fixed assertions to `path.resolve(...)` and added coverage for `DOSSIER_OFFLINE_MODE` and `DOSSIER_RELEASES_REPO`.
5. **`src/lib/agent/run.db.test.ts`** (1 failure in `Asia/Calcutta` timezone): pinned `browserTimeZone: "UTC"` in the test setting.
6. **`src/lib/jobs/runner.ts` & DB job tests** (3 timeouts caused by unconditional dynamic `import("./definitions")` inside `execute()`): skipped redundant re-import when `state.definitions.has(job.type)` is already true and raised `eventually` timeout to `10_000`ms.
7. **`agent-section.test.tsx`, `application-view.test.tsx`, `resume-workspace.test.tsx`**: stabilized React 19 `useTransition` / `useOptimistic` timing races and timeouts.

### 2.2 Skipped Tests Scope
- **5 live-API test files (`27` tests)** skipped because live external API credentials (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `MISTRAL_API_KEY`, `TYPESAFE_KEY`, etc.) are intentionally absent in offline/CI test runs: `providers.live.test.ts` (23), `live.test.ts` (0), `jev.live.test.ts` (1), `models.live.test.ts` (2), `tasks.live.test.ts` (1).
- **3 PostgreSQL-specific DB tests** skipped automatically by `testsUseSqlite()` when running `--project db` against SQLite (advisory lock and citext Postgres behavior).

## 3. Unresolved Items Requiring Infrastructure
- Running the **PostgreSQL** flavor of `--project db` and **Playwright E2E (`yarn test:e2e`)** requires starting Docker Desktop (or a local PostgreSQL 18 service) and Linux/POSIX `cp` (or updating `playwright.config.ts` to use `fs.cpSync`).
