# PostgreSQL & SQLite Database Test Report (Phase 7)

**Date:** 2026-12-19  
**Repository:** `chaitu1798/dossier` (`develop`, commit `22a6c7a`)  
**Engine Versions Verified:** PostgreSQL `18.7` (`postgres:18-alpine` in GitHub Actions CI), SQLite (`better-sqlite3` `12.11.1` in CI & local standalone runtime)

---

## 1. Execution Summary

| Suite | Environment | Outcome | Files | Tests | Duration | Reference |
| --- | --- | --- | --- | --- | --- | --- |
| Full Vitest suite with V8 coverage (`yarn test:coverage`) | GitHub Actions `ubuntu-latest` + `postgres:18-alpine` (`PostgreSQL 18.7`) | **Passed** | `345 passed \| 5 skipped (350)` | `3220 passed \| 28 skipped (3248)` | `329.39s` | [CI Run `50469739395` / Job `155727811063`](https://github.com/chaitu1798/dossier/actions/runs/50469739395/job/155727811063) |
| Database tests on SQLite (`yarn vitest run --project db`) | GitHub Actions `ubuntu-latest` (`DATABASE_URL=file:/home/runner/work/_temp/dossier.db`) | **Passed** | `91 passed (91)` | `946 passed \| 3 skipped (949)` | `158.21s` | [CI Run `50469739395` / Job `155727811063`](https://github.com/chaitu1798/dossier/actions/runs/50469739395/job/155727811063) |
| Local SQLite Standalone Migration, Seed & API Smoke (`node .next\standalone\server.js`) | Windows local (`DOSSIER_OFFLINE_MODE=on`) | **Passed** | 33 SQLite migrations + `prisma/seed.ts` | Live health, desktop JWE sign-in, session auth, JSON export (`200`) | Interactive smoke | Verified prior to lockfile patch; `src/lib/env.test.ts` (`17/17`) re-verified post-patch |

---

## 2. Local Docker PostgreSQL Infrastructure Blocker

Attempting to start Docker Desktop locally (`C:\Program Files\Docker\Docker\Docker Desktop.exe`) timed out after 90 seconds (`DOCKER_TIMEOUT`):
- Windows Service `com.docker.service` is `Stopped` (`Manual`), and `Start-Service com.docker.service` failed in the non-elevated session (`Cannot open com.docker.service service on computer '.'`).
- `wsl -l -v` showed both `Ubuntu` and `docker-desktop` WSL2 distributions in `Stopped` state.
- **Mitigation & Verification:** All PostgreSQL-backed Vitest and Prisma migration suites executed cleanly on GitHub Actions against `postgres:18-alpine` (`PostgreSQL 18.7`), providing authoritative automated evidence on commit `22a6c7a`. Local Docker Compose configuration syntax and env interpolation were verified statically with `docker compose config --quiet` (exit `0`).

---

## 3. Code Coverage Breakdown (`yarn test:coverage` on PostgreSQL)

Reported by Vitest V8 coverage in CI job `155727811063`:

| Metric | Covered / Total | Percentage |
| --- | --- | --- |
| **Statements** | `20296 / 23572` | **86.10%** |
| **Branches** | `16300 / 20225` | **80.59%** |
| **Functions** | `6100 / 7223` | **84.45%** |
| **Lines** | `16847 / 19090` | **88.25%** |

---

## 4. Conditional & Skipped Test Accounting

No assertions were relaxed or silently dropped; skips correspond strictly to hardware/network-gated live AI provider suites or dialect-specific concurrency tests:

### PostgreSQL Run (`3220 passed | 28 skipped`)
- **27 live external AI / scoring tests** (`*.live.test.ts`, skipped in CI when live API credentials are absent):
  - `src/lib/ai/providers.live.test.ts` — 23 skipped
  - `src/lib/scoring/models.live.test.ts` — 2 skipped (`describe.skipIf`)
  - `src/lib/ai/tasks/tasks.live.test.ts` — 1 skipped
  - `src/lib/scoring/jev.live.test.ts` — 1 skipped (`describe.skipIf`)
- **1 SQLite-only concurrency test**:
  - `src/lib/agent/scan-lock.db.test.ts:23` (`it.runIf(sqlite)`) — skipped on PostgreSQL because Postgres exercises advisory locks (`pg_advisory_lock`) in line 11 (`it.skipIf(sqlite)`) instead.

### SQLite Run (`946 passed | 3 skipped`)
- **3 PostgreSQL-only concurrency/row-lock tests** cleanly guarded with `skipIf`:
  - `src/lib/agent/searches.db.test.ts:189` (`it.skipIf(testsUseSqlite())`)
  - `src/lib/agent/scan-lock.db.test.ts:11` (`it.skipIf(sqlite)` — advisory lock disconnect recovery)
  - `src/lib/document-units.db.test.ts:48` (`it.skipIf(testsUseSqlite())`)

---

## 5. Verdict

Both **PostgreSQL 18.7** and **SQLite** database layers pass all applicable schema, migration, transaction, repository, and server-action integration suites cleanly (`0` failures).
