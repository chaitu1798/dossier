# Security Audit

## 1. Security Posture Summary

Dossier (`v1.16.0` base + independent fork hardening) exhibits a strong defensive security architecture for a single-user self-hosted web application. No hardcoded credentials, backdoors, or unauthenticated data leaks were found in `src/` or `desktop/`.

## 2. Implemented Security Controls (Verified in Source)

| Control | Implementation | Verification |
|---|---|---|
| **Password Storage** | Argon2id hashes (`DOSSIER_PASSWORD`) validated at startup by `src/lib/env.ts`; server refuses plaintext passwords. | `src/lib/env.test.ts` |
| **Session Tokens** | Stateless JWE (`alg: "dir"`, `enc: "A256GCM"`) derived via HKDF-SHA256 (`src/lib/keys.ts`) with password-fingerprint HMAC (`src/lib/auth/session.ts`), `HttpOnly`, `SameSite=Lax`, `Secure` behind HTTPS. | `src/lib/auth/session.test.ts` |
| **Login Rate Limiting** | Transactional per-IP / per-known-browser / global throttling persisted in `LoginThrottle` (`src/lib/auth/login-throttle.ts`), counted before password verification. | `src/lib/auth/login-throttle.db.test.ts` |
| **Defense-in-Depth Auth** | `src/proxy.ts` gates routes optimistically; every Server Action uses `action()`, every Route Handler uses `route()`, and every page checks `verifySession()`/`verifyPrintAccess()`. | `src/lib/session-audit.test.ts` (static audit test) |
| **CSRF / Cross-Origin Protection** | Same-origin validation via `Sec-Fetch-Site` and `Origin` vs `Host`/`X-Forwarded-Host` in `src/lib/route.ts` + Next.js Server Action origin protection. | `src/lib/route.test.ts` |
| **Content Security Policy & Headers** | Per-request 128-bit cryptographic nonce, `'strict-dynamic'`, `frame-ancestors 'none'`, `object-src 'none'`, `font-src 'self'`, `connect-src 'self'` (`src/lib/csp.ts`); `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: same-origin`, `Permissions-Policy`, `COOP` over HTTPS (`next.config.ts`). | `src/lib/csp.test.ts` |
| **Secrets at Rest** | API keys, Google OAuth secrets, refresh tokens, and notification secrets encrypted with AES-256-GCM + per-purpose HKDF keys + AAD binding (`src/lib/secrets.ts`). | `src/lib/secrets.test.ts` |
| **SSRF Protection** | `guardedLookup` in `src/lib/posting-fetch.ts` uses `node:net` `BlockList` to reject loopback, RFC1918, link-local (`169.254.0.0/16`), CGNAT, IPv6 ULA/link-local, IPv4-mapped IPv6, credentials in URLs, and re-checks up to 5 redirects. | `src/lib/posting-fetch.test.ts` |
| **PDF Print Sandbox** | Headless Chromium (`src/lib/pdf/render.ts`) intercepts all routes (`context.route("**/*", ...)`) and aborts any non-local origin request, preventing SSRF/data exfiltration via resume HTML. | Code review of `render.ts` |
| **Image Optimization Hardening** | `images: { unoptimized: true }` disables `/_next/image` attack surface (`next.config.ts`). | `next.config.ts` |
| **Electron Isolation** | Both `repo/desktop` (`sandbox: true`, `contextIsolation: true`, `nodeIntegration: false`) and `e:\dossier\desktop` enforce renderer isolation and restrict external navigation to `shell.openExternal`. | `desktop/src/main.ts` |
| **Strict Offline Isolation** | Added `DOSSIER_OFFLINE_MODE=on` so air-gapped deployments emit zero outbound requests to GitHub or `*.dossier.aien.me`. | `env.test.ts`, `update-check.db.test.ts`, `announcements/check.db.test.ts`, `usage-ping.db.test.ts` |

## 3. Dependency & Vulnerability Audit

### 3.1 Core Application (`e:\dossier\repo`)
Executed `yarn npm audit --all --recursive` and `yarn npm audit --environment production --all --recursive` (both exited `1` due to transitive advisories):

| Package | Version | Highest Severity | Dependency Path | Runtime Risk Assessment |
|---|---|---|---|---|
| `cross-spawn` | `7.0.6` | Critical / High (`GHSA-ghv9-86vm-4v8m`, `GHSA-m6qr-m48x-3xhh`, `GHSA-w3gc-668g-rf8f`) | `foreground-child` (runtime tree) / `eslint` (dev) | Windows batch-file argument injection; Dossier never spawns batch files with untrusted user input via `cross-spawn`. |
| `tar` | `7.5.22` | High (`GHSA-25mm-r35j-6hgm` et al.) | `node-gyp@13.0.2` | Install/native-build tooling only; never invoked on user uploads (`fflate` handles app zips). |
| `effect` | `3.20.0` | High (`GHSA-7589-6fvf-x4pw`) | `@prisma/config@7.10.1` | Prisma CLI config only; no user input reaches `Schema.TemplateLiteral`. |
| `css-what` | `6.2.2` | Moderate (`GHSA-4x64-245j-54h4` et al.) | `css-select@5.2.2` | Transitive CSS selector parser. |
| `semver` | `7.8.5` / `6.3.1` | Moderate (`GHSA-rfgr-cjwv-66j6`) | `sharp@0.35.5` / `eslint-plugin-import` | `sharp` is excluded/unused (`images: { unoptimized: true }`). |
| `minimatch` | `10.2.6` | Moderate (`GHSA-g3hv-75wg-m249`, `GHSA-c859-jr93-m5j4`) | `@typescript-eslint/typescript-estree` | Dev/lint only. |
| `eslint` / `prebuild-install` | `9.39.5` / `7.1.3` | Moderate (deprecation) | Dev / `better-sqlite3` install | Not loaded at application runtime. |

### 3.2 Legacy Wrapper (`e:\dossier\desktop`)
- **`npm audit --omit=dev`**: **0 vulnerabilities** (`jose@^6.2.13` is clean).
- **`npm audit` (all / devDependencies)**: **26 vulnerabilities** (12 moderate, 12 high, 2 critical) from `electron@35.7.5`, `electron-builder@25.1.8`, `app-builder-lib`, `cross-spawn`, `tar`, `semver`. Upgrade path: migrate to `repo/desktop` (Electron `45.6.1`, `electron-builder@^26`).

## 4. Operational Security Recommendations

1. **Always terminate TLS in a reverse proxy** (Caddy, Traefik, nginx) with HSTS and never expose port `3000` directly to the public internet (`X-Forwarded-For` trust boundary).
2. **Keep `DOSSIER_SECRET` ≥ 32 random bytes** and store it separately from database backups so encrypted keys remain recoverable yet protected.
3. **Never commit `.env`** (`.gitignore` excludes `.env*` except `.env.example`; verified clean before pushing to `chaitu1798/dossier`).
4. **Enable `DOSSIER_OFFLINE_MODE=on`** when running in sensitive/air-gapped environments with local Ollama/LM Studio models.
