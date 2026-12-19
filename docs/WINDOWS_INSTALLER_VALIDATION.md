# Windows Installer Lifecycle Validation Report (Phase 7)

**Date:** 2026-12-19  
**Installer Tested:** `e:\dossier\desktop\release\Dossier-Setup-x64.exe` (NSIS x64, version `1.16.0`)  
**Companion Repo Wrapper:** `e:\dossier\repo\desktop` (Docker-free Electron 45 SQLite wrapper — built via `.github/workflows/desktop.yml` in CI Wine container on tagged releases)

---

## 1. Release Artifact Integrity (`e:\dossier\desktop\release\`)

Generated in `e:\dossier\desktop\release\SHA256SUMS.txt`:

| Artifact | Size (bytes) | SHA-256 |
| --- | --- | --- |
| `Dossier-Setup-x64.exe` | `85,804,866` | `ffd971100a2c0844bdbf8c836c7b0389e24588240aebe060ced620755e4f6123` |
| `Dossier-Setup-x64.exe.blockmap` | `90,332` | `29542fd1e90547baacc1c8fe367e5c7aaed7a876159d96931d8c882a3473c20e` |

*(Code-signing note: `electron-builder` skipped Authenticode signing locally because no code-signing certificate was configured; SmartScreen warnings will appear on untrusted Windows hosts unless signed.)*

---

## 2. Findings Resolved Before Final Validation

1. **`userData` Directory Documentation / NSIS Uninstaller Notice Mismatch Fixed:**
   - `e:\dossier\desktop\package.json` sets `"name": "dossier-desktop"` without `app.setName('Dossier')` in `src\main.ts`, so Electron stores `userData` in `%APPDATA%\dossier-desktop` (preserving existing user data in `C:\Users\CHAITANYA\AppData\Roaming\dossier-desktop\dossier-runtime`).
   - Updated JSDoc in `e:\dossier\desktop\src\config.ts` and `DetailPrint` message in `e:\dossier\desktop\build\installer.nsh` from `%APPDATA%\Dossier` to `%APPDATA%\dossier-desktop` so documentation and uninstaller UI match actual runtime behavior without breaking upgrades for existing users.
2. **IDE Environment Variable Caveat (`ELECTRON_RUN_AS_NODE=1`):**
   - Launching `Dossier.exe` from an IDE or Node-hosted terminal that exports `ELECTRON_RUN_AS_NODE=1` runs Electron as plain Node instead of launching Chromium. Normal Windows Explorer / Start Menu launches are unaffected; automated harnesses must unset `ELECTRON_RUN_AS_NODE`.
3. **Isolated Testing Technique on Windows:**
   - Overriding `$env:APPDATA` alone does not redirect Electron on Windows (Chromium calls `SHGetKnownFolderPath`). Passing `--user-data-dir=<temp-dir>` isolates Electron `userData` completely without touching the user's real `%APPDATA%\dossier-desktop` profile. Overriding `$env:LOCALAPPDATA` also triggers Docker Desktop to initialize temp WSL `.vhdx` files, so test isolation uses `--user-data-dir` only.

---

## 3. Lifecycle Execution Evidence (Clean Isolated Profile)

Executed silent NSIS install, first launch, simulated upgrade, rollback snapshot restore, and silent uninstall using isolated directories (`%TEMP%\dossier-win-phase7\install` and `--user-data-dir=%TEMP%\dossier-win-phase7\userdata`):

| Lifecycle Stage | Checks Executed | Observed Result |
| --- | --- | --- |
| **1. Clean Install** | `Dossier-Setup-x64.exe /S /D=<installDir>` | `1_CLEAN_INSTALL_EXIT=0` |
| **2. Installed Layout & Registry** | `Dossier.exe`, `Uninstall Dossier.exe`, `resources\resources\compose.yml`, `resources\resources\.env.example`, `resources\LICENSE`, `HKCU\...\Uninstall` | `2_FILES_EXIST exe=True uninst=True compose=True envExample=True license=True`; `3_REG DisplayName=Dossier Version=1.16.0` |
| **3. First Launch & Provisioning** | Launch `Dossier.exe --user-data-dir=<userdata>` for 5s | `4_FIRST_LAUNCH alive=True runtimeExists=True envExists=True composeExists=True` |
| **4. In-Place Upgrade & Config Sync** | Append `# USER_CUSTOM_KEEP=1` to `.env`, downgrade `compose.yml` tag `ollama:0.40.16` -> `ollama/ollama:0.1.0`, re-run `Dossier-Setup-x64.exe /S /D=<installDir>`, launch 5s | `5_UPGRADE_INSTALL_EXIT=0`; `6_UPGRADE_VERIFY alive=True userEnvPreserved=True composeSynced=True` |
| **5. Rollback Simulation** | Reinstall + restore backed-up `.env` and `compose.yml` snapshot into `dossier-runtime` | `7_ROLLBACK exit=0 envRestored=True composeRestored=True` |
| **6. Uninstall & Data Preservation** | `"Uninstall Dossier.exe" /S` | `8_UNINSTALL exit=0 exeRemoved=True regRemoved=True userDataPreserved=True`; temp root cleaned (`9_CLEANUP_DONE=True`) |

---

## 4. Known Runtime Scope Limitation (Local Environment)

- The companion wrapper `e:\dossier\desktop` provisions runtime config cleanly and runs the Electron shell cleanly, but live Docker container startup inside it could not complete locally because Windows service `com.docker.service` requires Administrator/elevated start (`Cannot open com.docker.service`).
- For Docker-free Windows operation, Dossier standalone Node.js + SQLite (verified live with `DOSSIER_OFFLINE_MODE=on`) and the repo-integrated `e:\dossier\repo\desktop` Electron 45 app provide offline execution without Docker Desktop.
