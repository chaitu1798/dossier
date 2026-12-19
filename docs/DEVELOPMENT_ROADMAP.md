# Development Roadmap

## Phase A — Completed Foundations (Current Release `v1.16.0-indep.1`)
- Established independent AGPL-3.0 GitHub repository (`chaitu1798/dossier`) with full upstream history and tags (`v1.0.0`–`v1.16.0`) and `upstream` tracking remote (`AienTech/dossier`).
- Added `NOTICE` attribution and AGPL-3.0 modification notice.
- Added `DOSSIER_OFFLINE_MODE=on|off` and `DOSSIER_RELEASES_REPO=owner/repo` for air-gapped and fork-independent operation.
- Expanded `.github/workflows/ci.yml` to run on `main`, `develop`, and PRs; parameterized `site/build.sh` package URL.
- Fixed Windows cross-platform test failures (`db-global-setup.ts`, `session-audit.test.ts`, `json-schema.test.ts`, `env.test.ts`, `run.db.test.ts`), `runner.ts` cold-import optimization, React 19 test races, `knip.json` hygiene, and `e:\dossier\desktop` hardcoded path bug.

## Phase B — Short-Term Hardening & Consolidation (Next 1–2 Weeks)
1. **Desktop Consolidation**:
   - Build and sign/package the official Docker-free SQLite desktop app from `e:\dossier\repo\desktop` (`electron@45.6.1`) for Windows (`Dossier-Setup-x64`) and retire the legacy Docker-dependent Electron 35 wrapper in `e:\dossier\desktop`.
2. **Transitive Security Patching**:
   - Evaluate Yarn `resolutions` for `cross-spawn@^7.1.1` and `css-what@^8.1.0` once verified against `eslint` and `vitest`, and monitor Prisma 7 updates for `effect`.
3. **E2E Cross-Platform & SQLite Support**:
   - Replace POSIX `cp -r` in `playwright.config.ts` with a cross-platform Node copy step (`fs.cpSync`) and add SQLite E2E support to `e2e/support.ts` so full Playwright tests run natively on Windows as well as Linux CI.

## Phase C — Independent Product Enhancements (Next 1–2 Months)
1. **Configurable Brand & Support Links**:
   - Allow optional branding/support URL overrides (or hiding upstream community/donation sidebar links when `DOSSIER_OFFLINE_MODE=on` or in private deployments).
2. **Self-Hosted Portal Catalog & Feed Option**:
   - Provide a static/JSON portal catalog generator script in-repo so independent deployments can host or bundle community job portals without depending on `api.dossier.aien.me`.
3. **PostgreSQL + Docker E2E Verification in Local Dev**:
   - Add a lightweight one-command Windows/Linux script to spin up disposable test PostgreSQL and run the full `yarn test:coverage` + `yarn test:e2e` pipeline locally.
4. **Upstream Sync Cadence**:
   - Periodically `git fetch upstream` and selectively cherry-pick or merge security/feature updates from `AienTech/dossier` onto `develop`, maintaining `NOTICE` and `CHANGELOG.md`.
