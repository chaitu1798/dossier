# Deployment Guide

Dossier can be deployed independently of the upstream `AienTech/dossier` repository in three ways: **Docker Compose (PostgreSQL)**, **Standalone Node.js / SQLite**, or the **Native Desktop App**.

## 1. Prerequisites & Required Environment Variables

Generate your password hash and 32+ character secret before starting:

```bash
# Password hash (argon2id)
yarn hash-password

# Random secret (32+ chars)
openssl rand -base64 32
```

Required variables in `.env` (see `.env.example`):
- `DOSSIER_PASSWORD`: Argon2id hash (`argon2id:...`) — never the plaintext password.
- `DOSSIER_SECRET`: ≥ 32 random characters for session JWEs and AES-256-GCM key derivation.
- `DATABASE_URL`: PostgreSQL URL (`postgresql://user:pass@host:5432/dossier`) or absolute SQLite path (`file:/data/dossier.db`).

Recommended independent / offline controls:
- `DOSSIER_OFFLINE_MODE=on`: Disables all outbound requests to `api.dossier.aien.me`, `telemetry.dossier.aien.me`, and GitHub release checks.
- `DOSSIER_RELEASES_REPO=chaitu1798/dossier`: Checks your independent GitHub repository for releases when `DOSSIER_OFFLINE_MODE` is not `on`.

## 2. Option A: Docker Compose (Recommended for Self-Hosting)

1. Ensure Docker Engine / Docker Desktop is running.
2. Build locally from this repository (independent of upstream GHCR) or pull your own GHCR image (`ghcr.io/chaitu1798/dossier:latest`):

```bash
# Build local image directly from source
docker build --target production -t dossier-local:latest .
```

3. Set `DOSSIER_IMAGE=dossier-local:latest` and `POSTGRES_PASSWORD=...` in `.env`, then start:

```bash
docker compose -f compose.production.yml up -d
```

4. Optional local AI with Ollama (stays 100% offline once model is pulled):

```bash
# Add COMPOSE_PROFILES=ai to .env
docker compose -f compose.production.yml up -d
docker compose -f compose.production.yml exec ollama ollama pull qwen2.5:7b
```

5. Put a TLS reverse proxy (Caddy, nginx, or Traefik) in front of `127.0.0.1:3000` for HTTPS access.

## 3. Option B: Standalone Node.js + SQLite (No Docker)

```bash
yarn install --immutable
yarn generate
yarn build

# Copy static assets into Next.js standalone output (Linux/macOS or PowerShell Copy-Item)
# Set DATABASE_URL="file:/absolute/path/to/dossier.db", DOSSIER_PASSWORD, DOSSIER_SECRET, DOSSIER_DATA_DIR
node node_modules/prisma/build/index.js migrate deploy --schema prisma/sqlite/schema.prisma
node .next/standalone/server.js
```

## 4. Option C: Desktop Apps

- **Official Docker-Free Desktop (`e:\dossier\repo\desktop`)**: Packages standalone Next.js + SQLite + Electron 45 Chromium (`yarn package:windows` / `yarn package:linux` after `prepare-server`).
- **Legacy Docker Desktop Wrapper (`e:\dossier\desktop`)**: NSIS installer at `e:\dossier\desktop\release\Dossier-Setup-x64.exe` (`v1.16.0`, verified with `SHA256SUMS.txt`); stores runtime `.env` and `compose.yml` in `%APPDATA%\dossier-desktop\dossier-runtime\` (preserved across upgrades and uninstalls) and requires Docker Desktop (`com.docker.service`) running on Windows. When launching `Dossier.exe` from developer shells that export `ELECTRON_RUN_AS_NODE=1`, clear that variable first.

## 5. CI/CD Workflow (Independent GitHub Actions)

The workflows in `.github/workflows/` are ready for your `chaitu1798/dossier` repository:
- `ci.yml`: Runs lint, typecheck, Vitest (Postgres + SQLite), and Playwright E2E on pushes to `main`, `develop`, `release/**`, and pull requests.
- `image.yml`: Builds multi-arch (`amd64` + `arm64`) Docker images to `ghcr.io/chaitu1798/dossier` on pushes to `main`.
- `release.yml` & `desktop.yml`: Pushing a `v*` tag creates a GitHub release, tags the GHCR image, and attaches Linux/Windows desktop installers.
