# Aiming Cookie — English Translation & Safety Analysis

> English documentation and independent safety review of [Clickist/Aiming-cookie](https://github.com/Clickist/Aiming-cookie) — a local-first AI aim coach for KovaaK's FPS Aim Trainer, originally published in Chinese.

**Safety verdict: SAFE with one medium privacy deviation.** No malicious behavior, no data exfiltration, no injection. One real finding: the Python mouse logger runs outside its documented scope. Details below.

---

## What is Aiming Cookie?

Aiming Cookie is a free, open-source Windows desktop application that acts as an AI coaching layer on top of [KovaaK's FPS Aim Trainer](https://store.steampowered.com/app/824270/FPSAimTrainer/). After each training run it reads your mouse input, session recordings, and KovaaK's internal target data to give you frame-accurate, physics-based feedback — then lets an LLM coach explain what it found and what to practice next.

**What it is not:** it is not an aimbot, not a cheat, and not a game hack. It reads data after training ends and runs entirely outside the game process. The original repo's FAQ explicitly addresses this.

The repo and website ([aimingcookie.com](https://aimingcookie.com)) are almost entirely in Simplified Chinese. This repo provides English translations of the core documentation and an independent safety analysis.

---

## Translations

The original repo already ships `README.en.md`. The documents below are Chinese-only in the original; we translated them here.

| Document | Original | Translation |
|---|---|---|
| System Architecture | [ARCHITECTURE.md](https://github.com/Clickist/Aiming-cookie/blob/main/docs/ARCHITECTURE.md) | [ARCHITECTURE.en.md](./ARCHITECTURE.en.md) |
| Telemetry Capture Tool | [telemetry_capture/README.md](https://github.com/Clickist/Aiming-cookie/blob/main/telemetry_capture/README.md) | [telemetry_capture_README.en.md](./telemetry_capture_README.en.md) |
| Safety Analysis Report | — | [SAFETY_REPORT.md](./SAFETY_REPORT.md) |

---

## What the app actually does (plain English)

**Local — stays on your machine:**
- Records your mouse movements via Windows Raw Input (opt-in, only while KovaaK is running)
- Captures KovaaK's window as an MP4 (last 300 seconds, rolling buffer)
- Reads KovaaK's internal target positions, health, and camera data via `ReadProcessMemory` (read-only, no injection)
- Stores everything as JSON files in `%APPDATA%\Aiming Cookie`

**Sent to the internet — full list:**

| What | When | Data sent | Can you turn it off? |
|---|---|---|---|
| Version check | App startup | Nothing — plain GET | Tauri updater setting |
| KovaaK offset lookup | On first attach to KovaaK | Your KovaaK exe SHA-256 | `AIMING_COOKIE_OFFSETS_URL=0` |
| Affiliate links | Only if you ask Coach to recommend peripherals | Mouse brand + model query | Don't ask for purchase links |
| LLM conversations | Each Coach reply | The training context you selected | Use your own API key (BYOK) |
| Diagnostic upload | Only when you manually click Upload | Diagnostic JSON (no raw mouse data, no recordings) | Don't click upload |
| Account / subscription | Only if you pay for the hosted tier | Login + payment | Don't subscribe; use BYOK |

**Never leaves your machine:** raw mouse trace, KovaaK recordings, analysis results, Coach conversation history.

---

## Safety Analysis

**Tools used:** REA (binary analysis MCP), Detect It Easy 3.10, manual source review of all server-side workers and telemetry capture scripts.

### Installer Binary

```
SHA-256:  736a43dfaf3d327c2b78cbd671c33779eb26a5072e511fbe8177c2b7f24f7223
Size:     58.8 MB
Format:   NSIS 3.11 — standard Tauri Windows packaging, LZMA solid compressed
Packer:   None. High entropy is from LZMA compression.
Signed:   No Authenticode certificate (disclosed in the README)
```

Imports are exclusively standard NSIS installer APIs: registry read/write, file operations, shell integration, UAC privilege adjustment. **No process injection APIs** — no `VirtualAllocEx`, `WriteProcessMemory`, `CreateRemoteThread`, or network/socket imports in the installer stub.

The auto-update path uses **minisign ed25519 signatures** verified by the Tauri runtime before any update is applied — cryptographically strong even without Authenticode.

### Telemetry Capture (ReadProcessMemory)

All three capture scripts (`target_poll2.py`, `camera_probe.py`, `input_logger.py`) were reviewed. Findings:

- Read-only. Zero `WriteProcessMemory`, zero injection, zero crash risk.
- No network calls in any capture script. The only network touch is a single GET to `offsets.aimingcookie.com/{kovaak_sha256}` in `offset_resolver.py` — a lookup table for memory layout offsets, disableable with an env var.
- Writes only to local JSONL files inside the app data directory.

### Server Infrastructure

All backend code runs as Cloudflare Workers with public source:

- **Download worker:** R2 file proxy + download event counter (country, UA, version logged). No PII beyond what CDN analytics normally collect.
- **Logs worker:** Accepts diagnostic bundles. Token-authenticated. Rate-limited to 10 uploads/hour/IP. 14-day R2 retention. Only called on explicit user action.
- **Affiliate worker:** Mouse purchase link lookup using Taobao/PDD affiliate APIs. Keys in Worker Secrets — never exposed to clients. No user purchase data stored.

### Concerns

| # | Finding | Disclosed? | Risk |
|---|---|---|---|
| 1 | No Authenticode signature — SmartScreen warns; update path is minisign-verified | Yes, in README | Low |
| 2 | Admin rights at startup (`requireAdministrator` in Tauri manifest) | Yes, in architecture doc | Low |
| 3 | **Mouse logger runs outside documented scope** | No | **Medium** |

**Finding 3 — Mouse logger (medium, privacy):**

`ARCHITECTURE.md` states that Raw Input collection is opt-in, off by default, and scoped to the KovaaK process gate. The native Rust collector (`raw_input.rs`) follows those rules. The Python sidecar `input_logger.py` does not:

- Starts immediately when the backend launches — no opt-in check, no KovaaK running check
- Captures mouse movement + clicks from **all applications**, not just KovaaK
- Stores logs indefinitely at `%APPDATA%\Aiming Cookie\external-capture\sessions\session-*\input_log.jsonl` (~50 MB/hour)
- **The data stays local** — the diagnostic upload does not include these files
- Disable with `AIMING_COOKIE_TELEMETRY_CAPTURE=0`

**Finding 3a — Diagnostic upload contents (low):**

If you manually click "Upload Diagnostic," the bundle includes your **Windows username** (in the data folder path) and **CPU/GPU identifiers**, in addition to app version and log tails. No raw mouse data or recordings are included, but it is more than the docs suggest.

---

## How to verify yourself

If you want to confirm at runtime:

1. Open **Process Monitor** (Sysinternals) while starting the app.
2. Filter to `Aiming Cookie.exe` and its child processes.
3. Watch **Network** events — should match the table above.
4. Watch **File** events — should write only to `%APPDATA%\Aiming Cookie`.

The source is GPL-3.0 and fully public. The telemetry capture scripts are pure Python with stdlib-only dependencies — readable in any text editor.

---

## Analysis Tools

| Tool | Purpose |
|---|---|
| [REA](https://github.com/morluto/rea) | Binary hardening, PE imports, certificates, entropy, resources |
| [Detect It Easy 3.10](https://github.com/horsicq/Detect-It-Easy) | Compiler/packer/installer identification |
| Manual source review | All Cloudflare Workers, telemetry capture scripts, offset resolver |
| [Strix](https://strix.ai) | AI pentesting platform (browser session) |

---

## Original Project Links

- Repository: [github.com/Clickist/Aiming-cookie](https://github.com/Clickist/Aiming-cookie)
- Website: [aimingcookie.com](https://aimingcookie.com)
- Download: [aimingcookie.com](https://aimingcookie.com) (Windows 10/11, unsigned installer)
- License: GPL-3.0

---

*Analysis performed December 2026. Installer version 1.4.23.*
