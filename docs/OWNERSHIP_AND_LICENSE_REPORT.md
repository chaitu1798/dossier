# Ownership and License Report

## 1. Executive Summary

Dossier (`https://github.com/AienTech/dossier`) is free software licensed under the **GNU Affero General Public License v3.0 (`AGPL-3.0-only`)**. Commercial use, modification, redistribution, and derivative development are **legally permitted without requesting written permission**, provided that all AGPL-3.0 obligations (copyleft source disclosure, license preservation, copyright/modification notices, and network-interaction source offer under Section 13) and third-party asset licenses are strictly respected.

Copyright to the original codebase remains with the upstream authors (`Alien <hi@aien.me>` and contributors); **no claim of copyright ownership over upstream code is made**.

## 2. Primary License & Copyright Findings

| File / Artifact | Finding |
|---|---|
| `LICENSE` | Full verbatim text of GNU Affero General Public License, Version 3 (19 November 2007). |
| `package.json` | `"license": "AGPL-3.0-only"`, `"name": "dossier.aien.me"`. |
| `desktop/package.json` | `"license": "AGPL-3.0-only"`, `"author": { "name": "Dossier", "email": "dossier.app@pm.me" }`. |
| `desktop/electron-builder.yml` | `copyright: Free software under the AGPL-3.0`. |
| `README.md` | States: *"Dossier is free software under the GNU Affero General Public License v3.0. You may use, change and share it; if you run a changed version for others over a network, you must offer them its source code."* |
| `PRIVACY.md`, `SECURITY.md`, `CONTRIBUTING.md` | Project operational, security, and contribution policies. Note: `CONTRIBUTING.md` applies only to submitting PRs back to upstream `AienTech/dossier`. |
| `NOTICE` (added in fork) | Documents upstream provenance (`AienTech/dossier` v1.16.0), contributors (`Alien`, `Nilu`, `Ali Hassan`), bundled SIL OFL 1.1 fonts, and AGPL-3.0 §5(a) modification notice. |

## 3. Permissions Matrix under AGPL-3.0-only

| Activity | Permitted? | Conditions Required |
|---|---|---|
| Commercial use | **Yes** | Must comply with AGPL-3.0; no additional royalties or written consent required. |
| Modification & derivative works | **Yes** | Must carry prominent notices of modification (`NOTICE`, `CHANGELOG.md`, Git history) and license the whole derivative work under `AGPL-3.0-only` (§5). |
| Redistribution (source or binaries) | **Yes** | Must include `LICENSE`, copyright/attribution notices, and complete Corresponding Source (§4, §6). |
| SaaS / Network hosting (modified version) | **Yes** | **AGPL §13 triggers**: remote users interacting over a network must be given a prominent opportunity to receive the Corresponding Source of the modified server. |
| Private / internal single-user execution | **Yes** | Running unmodified or modified copies privately without conveying or offering network interaction to others does not require publishing private data, though our independent fork repo is public under AGPL-3.0. |
| Sublicensing / proprietary relicensing | **No** | Prohibited by AGPL-3.0. Requires separate written agreement from all copyright holders. |
| Using upstream trademarks / brand endorsement | **Restricted** | AGPL-3.0 §7(e) permits preserving trademark rights. Do not imply endorsement by `AienTech` or `Alien`. |

## 4. Third-Party Dependencies & Assets

### 4.1 Bundled Fonts (`src/fonts/`)
- **23 font families** (Geist, Newsreader, IBM Plex Sans/Mono/Arabic/Devanagari/JP/KR, EB Garamond, Source Serif 4, Lora, Libre Caslon Text, Playfair Display, Fraunces, Inter, Manrope, Work Sans, Space Grotesk, Jost, Archivo, JetBrains Mono, Noto Sans SC, Caveat).
- **License**: **SIL Open Font License 1.1 (`OFL-1.1`)**, verified via `OFL.txt` in each font subdirectory and `src/fonts/README.md`.
- **Attribution / Conditions**: Keep `OFL.txt` files intact; fonts may not be sold by themselves; `NotoSansSC` and `Caveat` subsets comply with OFL Reserved Font Name rules.

### 4.2 Direct Production npm Dependencies (`package.json`)
Verified directly from installed `node_modules/*/package.json`:

| Package | Version | License |
|---|---|---|
| `@anthropic-ai/sdk` | `1.8.0` | `Apache-2.0` |
| `@dnd-kit/core` | `6.3.1` | `MIT` |
| `@dnd-kit/sortable` | `10.0.0` | `MIT` |
| `@dnd-kit/utilities` | `3.2.2` | `MIT` |
| `@modelcontextprotocol/server` | `2.4.0` | `Apache-2.0` |
| `@prisma/adapter-better-sqlite3` | `7.10.1` | `Apache-2.0` |
| `@prisma/adapter-pg` | `7.10.1` | `Apache-2.0` |
| `@prisma/client` | `7.10.1` | `Apache-2.0` |
| `fflate` | `0.8.3` | `MIT` |
| `jose` | `6.2.17` | `MIT` |
| `lucide-react` | `1.72.0` | `ISC` |
| `mammoth` | `1.13.0` | `BSD-2-Clause` |
| `next` | `16.4.6` | `MIT` |
| `node-html-parser` | `9.0.7` | `MIT` |
| `nodemailer` | `10.5.0` | `MIT-0` |
| `ollama` | `0.6.4` | `MIT` |
| `openai` | `7.57.0` | `Apache-2.0` |
| `playwright-core` | `1.65.1` | `Apache-2.0` |
| `radix-ui` | `1.8.1` | `MIT` |
| `react`, `react-dom` | `19.3.1` | `MIT` |
| `undici` | `8.12.4` | `MIT` |
| `unpdf` | `2.1.0` | `MIT` |
| `zod` | `4.6.7` | `MIT` |

### 4.3 Transitive / Special-License Packages (`node_modules`)
Full scan of top-level `node_modules` (673+ packages) found mostly `MIT` (576), `Apache-2.0` (50), `ISC` (44), `BSD-2-Clause` (20), `BSD-3-Clause` (8), `BlueOak-1.0.0` (5), `Unlicense` (3), `CC0-1.0` (1), `0BSD` (1), `MIT-0` (1), and the following non-permissive or attribution licenses:
- **`MPL-2.0`**: `axe-core` / `@axe-core/playwright` (dev/E2E only), `lightningcss` / `lightningcss-win32-x64-msvc` (Tailwind CSS v4 build-time). Compatible with AGPL-3.0.
- **`EPL-2.0`**: `elkjs` (`0.11.1`, transitive dependency).
- **`CC-BY-4.0`**: `caniuse-lite` (`1.0.30001812`, build-time browser data; requires attribution in redistributions).
- **`Apache-2.0 AND LGPL-3.0-or-later`**: `@img/sharp-win32-x64` (`0.35.5`, optional `next/image` native binary; explicitly excluded in `desktop/scripts/prepare-server.mjs` and unused because `images: { unoptimized: true }`).
- **`(MIT OR GPL-3.0-or-later)`**: `jszip` (`3.10.2`, dual-licensed; usable under `MIT`).

## 5. Items Requiring Written Approval from Original Owner
- Relicensing under a permissive or proprietary/closed-source license (not permitted under `AGPL-3.0-only`).
- Using `AienTech` corporate identity or claiming official upstream endorsement.
- Access to closed-source upstream backend services (`api.dossier.aien.me`, `telemetry.dossier.aien.me`) whose server code is not published in this repository.
