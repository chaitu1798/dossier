# Technical Debt & Remediation Log

## 1. Debt Resolved During This Engagement

| Area | Issue | Resolution |
|---|---|---|
| Upstream Coupling | `update-check.ts`, `announcements/check.ts`, `portals/catalog.ts`, `usage-ping.ts` had no strict offline kill-switch and hardcoded `AienTech/dossier` for release checks. | Added `DOSSIER_OFFLINE_MODE=on\|off` and `DOSSIER_RELEASES_REPO=owner/repo` in `src/lib/env.ts` and wired across all 4 modules + `.env.example` + `compose.production.yml`. |
| Windows Test Suite Failures | `db-global-setup.ts` (`spawnSync yarn ENOENT`), `session-audit.test.ts` (Windows `\`), `json-schema.test.ts` (CRLF), `env.test.ts` (`path.resolve`), `run.db.test.ts` (non-UTC host TZ). | Fixed all 5 cross-platform test assumptions so node, dom, and SQLite DB suites pass on Windows. |
| Job Runner Cold-Import Latency | `runner.ts` unconditionally executed `await import("./definitions")` on every job execution, causing >3s delays in tests even when the job definition was already registered. | Guarded with `if (!state.definitions.has(job.type))` in `src/lib/jobs/runner.ts`. |
| Async React 19 Test Races | `agent-section.test.tsx`, `application-view.test.tsx`, `resume-workspace.test.tsx` had transition/optimistic-state timing races under jsdom load. | Added explicit settlement `waitFor` assertions and realistic timeouts on heavy DOM renders. |
| Dead Code / Knip Config | `knip.json` contained stale `desktop/dev`, `design/**`, `telemetry/*` references and `desktop/src/{address,bar-colors}.ts` had 2 unused exports. | Cleaned `knip.json`, scoped helpers file-private; `yarn knip` exits `0`. |
| Custom Desktop Wrapper (`e:\dossier\desktop`) | `src/config.ts` hardcoded `E:\dossier` fallbacks in packaged mode and never updated `compose.yml` on upgrade. | Removed `E:\dossier` packaged fallbacks, synced `compose.yml` on upgrade, updated to `v1.16.0`. |

## 2. Remaining Technical Debt

1. **Duplicate Desktop Packaging (`e:\dossier\desktop` vs. `e:\dossier\repo\desktop`)**:
   - The legacy Docker-based Electron 35 wrapper in `e:\dossier\desktop` is superseded by upstream's official Docker-free SQLite Electron 45 app in `e:\dossier\repo\desktop`.
   - `e:\dossier\desktop` also carries 26 devDependency audit advisories (Electron 35.7.5, `electron-builder` 25.1.8) and an unused `$dest/` directory from an earlier build tool artifact.
   - **Recommendation**: Migrate desktop users to `repo/desktop` and archive/retire `e:\dossier\desktop`.
2. **PostgreSQL Dependency in Playwright E2E Harness (`e2e/support.ts`, `playwright.config.ts`)**:
   - `e2e/support.ts` directly uses `pg` `Pool` (`TRUNCATE TABLE ... RESTART IDENTITY CASCADE`) and `playwright.config.ts` uses POSIX `cp -r` in `webServer.command`.
   - **Impact**: E2E tests cannot currently run on SQLite or native Windows without PostgreSQL and POSIX `cp`.
3. **Closed-Source Upstream Feeds (`api.dossier.aien.me`, `telemetry.dossier.aien.me`)**:
   - Server implementations of announcements, reviewed portal catalog, and telemetry are not in this repository. Independent operators should run with `DOSSIER_OFFLINE_MODE=on` or provide their own `DOSSIER_API_URL` compatible with `src/lib/announcements/api-v1.schema.json`.
4. **Hardcoded Sidebar Brand Links (`src/lib/releases.ts`, `src/app/(app)/repository-link.tsx`)**:
   - Sidebar links (`Star on GitHub`, `Buy me a coffee`, `Join us on Discord`) still reference upstream URLs by default. Configurable branding via environment/config is left for Phase 2 of the roadmap if rebranding is desired.
5. **ESLint 9 EOL & Prisma `effect` Advisory**:
   - Blocked by upstream ecosystem (`eslint-config-next` ESLint 10 support and Prisma 7's internal `@prisma/config` dependency on `effect`).
