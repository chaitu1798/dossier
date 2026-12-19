# Changelog

All notable changes in this independent derivative repository (`chaitu1798/dossier`) are documented here.
Upstream release history (`v1.0.0` through `v1.16.0`) is preserved in Git tags from `https://github.com/AienTech/dossier`.

## [Unreleased] — Independent Fork Setup & Hardening (based on v1.16.0)

### Added
- `NOTICE`: Added AGPL-3.0 provenance, upstream author attribution (`Alien`, `Nilu`, `Ali Hassan`), bundled SIL OFL 1.1 font notices, and modification notice.
- `DOSSIER_OFFLINE_MODE` (`src/lib/env.ts`, `update-check.ts`, `announcements/check.ts`, `portals/catalog.ts`, `usage-ping.ts`, `.env.example`, `compose.production.yml`): Added strict offline toggle (`on`/`off`) to disable all outbound project-backend network calls.
- `DOSSIER_RELEASES_REPO` (`src/lib/env.ts`, `src/lib/releases.ts`, `src/lib/update-check.ts`): Added configurable `owner/repo` override for GitHub release update checks in independent forks.
- Full audit and engineering deliverables under `docs/`: `REPOSITORY_AUDIT.md`, `OWNERSHIP_AND_LICENSE_REPORT.md`, `ARCHITECTURE.md`, `TECHNICAL_DEBT.md`, `SECURITY_AUDIT.md`, `DEVELOPMENT_ROADMAP.md`, `TEST_REPORT.md`, and `DEPLOYMENT_GUIDE.md`.

### Changed
- `.github/workflows/ci.yml`: Expanded CI triggers to run on `main`, `develop`, `release/**`, and pull requests targeting `main` and `develop`.
- `site/build.sh`: Replaced hardcoded `AienTech/dossier` GHCR URL with `${GITHUB_REPOSITORY:-chaitu1798/dossier}`.
- `src/lib/jobs/runner.ts`: Avoided redundant `import("./definitions")` when a job type is already registered in memory.
- `knip.json`, `desktop/src/address.ts`, `desktop/src/bar-colors.ts`: Cleaned stale workspace entries, added `server-only` ignore, and un-exported internal-only helpers so `yarn knip` passes cleanly.

### Fixed
- `src/test/db-global-setup.ts`: Fixed Windows `spawnSync yarn ENOENT` by invoking Prisma CLI directly via `process.execPath`.
- `src/lib/session-audit.test.ts`, `src/lib/portals/json-schema.test.ts`, `src/lib/env.test.ts`: Fixed Windows path-separator, CRLF line-ending, and `path.resolve` test portability issues.
- `src/lib/agent/run.db.test.ts`: Fixed timezone-dependent assertion by setting `browserTimeZone: "UTC"` in the test fixture.
- `src/lib/jobs/runner.db.test.ts`, `src/app/api/jobs/[id]/events/route.db.test.ts`, `src/app/(app)/settings/agent-section.test.tsx`, `src/app/(app)/applications/[id]/application-view.test.tsx`, `src/app/(app)/resume/resume-workspace.test.tsx`: Resolved React 19 `useTransition`/`useOptimistic` timing races and cold-import timeouts.
- Companion wrapper `e:\dossier\desktop\src\config.ts`: Removed hardcoded `E:\dossier` fallbacks in packaged mode and ensured `compose.yml` syncs on upgrades.
