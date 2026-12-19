# Dependency Audit & Safe Remediation Report (Phase 7)

**Date:** 2026-12-19  
**Scope:**
1. Core Dossier web application (`e:\dossier\repo`)
2. Integrated Docker-free Desktop workspace (`e:\dossier\repo\desktop`)
3. Companion Windows Docker Desktop wrapper (`e:\dossier\desktop`)

---

## 1. Upgrades Applied (Semver-Compatible, Zero Breaking Changes)

### A. Core Repository (`e:\dossier\repo/yarn.lock`)
Applied via `yarn up -R cross-spawn` and `yarn up -R semver`:
- **`cross-spawn`**: `7.0.6` -> **`7.1.2`**
  - Remediates **Critical** `GHSA-ghv9-86vm-4v8m` (Windows batch command injection), **High** `GHSA-m6qr-m48x-3xhh` (Windows argument injection), and **High** `GHSA-w3gc-668g-rf8f`.
- **`semver`**: `6.3.1` -> **`6.3.2`** and `7.8.5` -> **`7.8.6`**
  - Remediates **Moderate** `GHSA-rfgr-cjwv-66j6` (ReDoS in range parsing).
- Local verification after lockfile updates:
  - `yarn lint` — **passed** (`0`)
  - `yarn typecheck` — **passed** (`0`)
  - `yarn vitest run src/lib/env.test.ts` — **17 passed (1 file)**

### B. Companion Windows Desktop Wrapper (`e:\dossier\desktop/package-lock.json`)
Applied via `npm audit fix` (non-forcing):
- **`cross-spawn`**: `7.0.6` -> **`7.1.2`** (resolves Critical + High advisories)
- **`semver`**: `6.3.1` -> **`6.3.2`** and `7.8.5` -> **`7.8.6`** (resolves Moderate advisories)
- Reduced total `devDependencies` advisories from **26** (`12` moderate, `12` high, `2` critical) to **24** (`11` moderate, `12` high, `1` critical).
- Production dependencies (`npm audit --omit=dev`): **0 vulnerabilities**.
- Rebuilt `Dossier-Setup-x64.exe` via `npm run dist` (`exit 0`) and verified clean install, upgrade, rollback, and uninstall.

---

## 2. Residual Advisories & Risk Disposition

### A. Core Repository (`e:\dossier\repo`) — Post-Remediation Audit
Command results (`yarn npm audit`):
- **`--environment production --all --recursive`**: **28 advisories** (`0` critical, `23` high, `5` moderate)
- **`--all --recursive` (including devDependencies)**: **31 advisories** (`0` critical, `23` high, `8` moderate)

| Package & Version | Dependent Chain | Severity (Count) | Disposition & Why Not Major-Upgraded Now |
| --- | --- | --- | --- |
| `tar@7.5.22` | `node-gyp@13.0.2` (native addon build helper) | High (22), Moderate (1) | **Build/install-time only; never processes untrusted runtime archives.** Remediation requires `tar@>=8.0.2` breaking major bump inside `node-gyp`. |
| `effect@3.20.0` | `@prisma/config@7.10.1` | High (1) — `GHSA-7589-6fvf-x4pw` | **Prisma CLI configuration schema parser; not exposed to user HTTP input.** Fixed in `effect@>3.22.0` once Prisma bumps `@prisma/config`. |
| `css-what@6.2.2` | `css-select@5.2.2` | Moderate (3) | **Requires breaking major `css-what@8.1.0`.** Not user-supplied raw CSS selector evaluation in core server paths. |
| `prebuild-install@7.1.3` | `better-sqlite3@12.11.1` | Moderate (1 — deprecation notice) | Upstream maintenance notice in `better-sqlite3` prebuilt binary downloader; safe while using vetted npm registry/offline mirror. |
| `eslint@9.39.5` | Dev dependency | Moderate (1 — deprecation notice) | ESLint 9 EOL notice; ESLint 10 migration deferred until Next.js `eslint-config-next` supports it cleanly. |
| `minimatch@10.2.6` | `@typescript-eslint/typescript-estree@8.72.0` | Moderate (2) | Dev-only linter glob matcher; requires `minimatch@11.x` major bump. |

### B. Integrated Desktop Workspace (`e:\dossier\repo\desktop`)
- **`yarn npm audit --environment production --all --recursive`**: **0 advisories** (`No audit suggestions`).
- Dev/packaging toolchain (`builder-util@26.18.1`, `app-builder-lib@26.18.1`, `@electron/asar@3.4.1`, `@electron/universal@2.0.3`) includes build-time advisories in `cross-spawn@7.0.6`, `tar@7.5.22`, `minimatch@9.0.9/10.2.6`, `semver@7.7.4`, `glob@7.2.3`, `boolean@3.2.0`, and `inflight@1.0.6`. None ship inside the runtime Electron application (`npm` production tree is clean).

### C. Companion Wrapper (`e:\dossier\desktop`) Build Toolchain
- Remaining `24` advisories are strictly inside `devDependencies` (`electron@^35.0.0`, `electron-builder@^25.1.8`, `tar`, `minimatch`, `app-builder-lib`, `builder-util-runtime`). Upgrading requires a breaking `electron-builder@26+` / Electron major upgrade or transitioning Windows users to the Docker-free `e:\dossier\repo\desktop` (Electron 45) wrapper.
