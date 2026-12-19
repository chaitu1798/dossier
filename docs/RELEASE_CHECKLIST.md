# Release Checklist — Dossier Independent Fork (`chaitu1798/dossier`)

**Target Repository:** `https://github.com/chaitu1798/dossier` (`origin`)  
**Upstream Reference:** `https://github.com/AienTech/dossier` (`upstream` — read-only, never overwrite)  
**Target Version Baseline:** `v1.16.0` (`package.json` = `1.16.0`, `desktop/package.json` = `1.16.0`, `e:\dossier\desktop\package.json` = `1.16.0`)  
**Release Tag Status:** Not yet tagged/published (zero releases currently published via `gh release list`)

---

## 1. Pre-Release Mandatory Verification Gates

- [x] **Legal & Attribution Compliance (`AGPL-3.0-only` + `OFL-1.1`)**
  - `LICENSE` (35,184 B) and `NOTICE` (1,482 B) present with upstream copyright (`Alien`, `Nilu`, `Ali Hassan`) and fork modification disclosures.
- [x] **Git Hygiene & Independent Remotes**
  - `origin` -> `https://github.com/chaitu1798/dossier.git`
  - `upstream` -> `https://github.com/AienTech/dossier.git`
  - No `.env` or secret material committed.
- [x] **Documentation Deliverables Verified (`docs/` & root)**
  - `CHANGELOG.md`, `REPOSITORY_AUDIT.md`, `OWNERSHIP_AND_LICENSE_REPORT.md`, `ARCHITECTURE.md`, `TECHNICAL_DEBT.md`, `SECURITY_AUDIT.md`, `DEVELOPMENT_ROADMAP.md`, `TEST_REPORT.md`, `DEPLOYMENT_GUIDE.md`, plus Phase 7 reports (`PHASE_7_REPORT.md`, `POSTGRESQL_TEST_REPORT.md`, `E2E_TEST_REPORT.md`, `DEPENDENCY_REMEDIATION.md`, `WINDOWS_INSTALLER_VALIDATION.md`, `RELEASE_CHECKLIST.md`).
- [x] **CI Suite on `develop` (`Lint, type-check and test` + `End-to-end tests`)**
  - `yarn lint`, `yarn typecheck` — passed.
  - `yarn test:coverage` against `postgres:18-alpine` (`PostgreSQL 18.7`) — `345 passed | 5 skipped` files, `3220 passed | 28 skipped` tests (`86.10%` statements, `88.25%` lines).
  - `yarn vitest run --project db` on SQLite — `91 passed` files, `946 passed | 3 skipped` tests.
  - `yarn test:e2e` Playwright against `postgres:18-alpine` — `256 passed (0 failed)`.
  - *Re-verify new CI run on `develop` after pushing Phase 7 `yarn.lock` + docs commit.*
- [x] **Security & Dependency Remediation**
  - `cross-spawn` upgraded `7.0.6 -> 7.1.2` and `semver` upgraded `6.3.1 -> 6.3.2` / `7.8.5 -> 7.8.6` (`0` critical advisories remaining).
- [x] **Offline Mode & Independent Release Config**
  - `DOSSIER_OFFLINE_MODE=on` and `DOSSIER_RELEASES_REPO=chaitu1798/dossier` verified in live Next.js standalone + SQLite runtime (`/api/health`, `/login`, `/api/desktop/session`, export).
- [x] **Docker Compose Static Packaging Validation**
  - `docker compose -f compose.production.yml --env-file e:\dossier\.env config --quiet` and root `e:\dossier\compose.yml` both exit `0`.
- [x] **Windows Companion Installer Validation (`e:\dossier\desktop`)**
  - Built `Dossier-Setup-x64.exe` (`85,804,866` B, SHA-256 `ffd971100a2c0844bdbf8c836c7b0389e24588240aebe060ced620755e4f6123`) and `Dossier-Setup-x64.exe.blockmap` (`90,332` B, SHA-256 `29542fd1e90547baacc1c8fe367e5c7aaed7a876159d96931d8c882a3473c20e`) with `SHA256SUMS.txt`.
  - Verified clean silent install, isolated `--user-data-dir` runtime init, in-place upgrade config sync + `.env` preservation, rollback restore, and silent uninstall data preservation.

---

## 2. Outstanding Operational Steps Before Creating a Public Release

- [ ] **Merge `develop` -> `main` on `chaitu1798/dossier` and Wait for `image.yml`**
  - Verify `Image` workflow (`image.yml`) completes on `main` and publishes `ghcr.io/chaitu1798/dossier:<sha>`.
- [ ] **Optional Local Elevated Docker Verification**
  - Start Docker Desktop as Administrator (`com.docker.service`) and run `docker compose -f compose.production.yml up -d` + upgrade migration check on Windows host (blocked locally without elevation; schema & Postgres migrations already verified in CI).
- [ ] **Bump Version & Create Annotated Tag (when authorized to publish)**
  - Ensure `package.json` and `desktop/package.json` versions match the intended tag (`vX.Y.Z`, e.g., `v1.16.1-fork.1` or `v1.16.1`).
  - Push annotated tag to `origin` (`git tag -a vX.Y.Z -m "..." && git push origin vX.Y.Z`).
- [ ] **Monitor Automated Release Pipeline (`.github/workflows/release.yml` -> `desktop.yml`)**
  1. `release.yml` waits for `ghcr.io/chaitu1798/dossier:$GITHUB_SHA`, tags `$GITHUB_REF_NAME` and `latest`, and creates a **draft** GitHub release.
  2. `desktop.yml` builds integrated Linux (`.AppImage`, `.deb`) and Windows (`.exe`) installers in Wine container (`electronuserland/builder:wine`), generates `SHA256SUMS.txt`, uploads assets, and publishes the release (`--draft=false --latest`).
  3. *Authenticode note:* Locally built `Dossier-Setup-x64.exe` is unsigned; configure Windows/macOS signing secrets before distributing externally if SmartScreen warnings must be suppressed.

---

## 3. Rollback Procedure

1. **Application / Desktop Binary Rollback:** Re-install the prior signed/checksum-verified installer (`Dossier-Setup-x64.exe`) or re-tag the previous known-good GHCR image digest (`ghcr.io/chaitu1798/dossier:<prev-tag>`).
2. **Configuration Rollback:** Restore backed-up `.env` and `compose.yml` inside `%APPDATA%\dossier-desktop\dossier-runtime\` (`deleteAppDataOnUninstall: false` preserves user configuration and volume references across uninstalls).
3. **Database Rollback:** Restore pre-upgrade `pg_dump` / SQLite file snapshot taken before running `prisma migrate deploy` (since Prisma forward migrations are non-reversible automatically).
