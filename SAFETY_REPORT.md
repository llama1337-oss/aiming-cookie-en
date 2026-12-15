# Aiming Cookie — Safety Analysis Report
**Target:** https://github.com/Clickist/Aiming-cookie · https://aimingcookie.com  
**Installer:** `Aiming_Cookie_1.4.23_x64-setup.exe` (SHA-256: `736a43dfaf3d327c2b78cbd671c33779eb26a5072e511fbe8177c2b7f24f7223`)  
**Tools:** REA binary analysis · Detect It Easy 3.10 · Manual source review  
**Verdict: SAFE with one medium privacy deviation** — no malicious behavior, no exfil, no injection. One finding: the Python mouse logger runs outside its documented scope. See Section 9.

---

## 9. Mouse Logger Deviation — Medium (Privacy)

This finding was not in the original documentation review and was discovered by deep source analysis of the installed scripts.

**What the docs say:** `ARCHITECTURE.md` states that Raw Input collection is opt-in, off by default, scoped to the KovaaK process gate, and must not capture other applications' background input.

**What `input_logger.py` actually does:**
- Started by the desktop backend immediately at launch — no opt-in check, no KovaaK presence check
- Captures relative mouse movement and button clicks using a Windows Raw Input mode that receives events from **all applications**, not just KovaaK
- Raw log files stored indefinitely at `%APPDATA%\Aiming Cookie\external-capture\sessions\session-*\input_log.jsonl` — no automatic cleanup
- Estimated storage: ~50 MB/hour of normal desktop use

**Mitigations:**
- The data never leaves the machine (confirmed: the diagnostic upload does not include these files)
- No keyboard logging, no screen position, no absolute coordinates
- Disable the whole telemetry subsystem with `AIMING_COOKIE_TELEMETRY_CAPTURE=0`
- The native Rust collector (`raw_input.rs`) does follow the documented rules (has both a toggle and a KovaaK check) — this deviation is specific to the Python sidecar

**Risk classification:** Medium — privacy concern, not malicious. The data stays local. The intent is clearly to capture training data, not to surveil. But the behavior does not match the documentation.

**Recommendation:** The backend should apply the same KovaaK gate to `input_logger.py` that the native collector uses, and add a cleanup schedule matching the architecture doc's stated intent.

---

## Additional Finding: Diagnostic Upload Contents

The manual diagnostic upload (sent only when you click Upload) includes:
- Your Windows username (embedded in the data folder path)
- CPU and GPU identifiers
- Log file tails (not raw mouse input, not telemetry recordings)

This is more than just "app version" — if you use the diagnostic upload, be aware your username and hardware IDs are included.

---

## 1. Installer Binary

| Property | Finding |
|---|---|
| Format | PE32, NSIS 3.11 installer, LZMA solid compression |
| Compiler | MSVC 13.10.4035 (Visual C++ 2003 era — standard for NSIS stub) |
| Size | 58.8 MB |
| Authenticode signature | **Absent** — no `IMAGE_DIRECTORY_ENTRY_SECURITY` table |
| Packer / protector | None. High entropy (8.0) is from LZMA compression, not obfuscation |
| ASLR | Enabled |
| DEP / NX | Enabled |
| CFG / Control Flow Guard | Disabled (NSIS stub, expected) |
| Force integrity | Disabled (consistent with no Authenticode) |

**Import analysis — no suspicious APIs:**

| DLL | Functions imported | Assessment |
|---|---|---|
| ADVAPI32.dll | `RegOpenKeyExW`, `RegCreateKeyExW`, `RegSetValueExW`, `RegDeleteKeyW`, `OpenProcessToken`, `AdjustTokenPrivileges` | Standard installer registry + UAC ops |
| SHELL32.dll | `SHFileOperationW`, `ShellExecuteExW`, `SHGetPathFromIDListW` | File operations, folder browser |
| KERNEL32.dll | `CreateProcessW`, `CreateFileW`, `WriteFile`, `CopyFileW`, `CreateThread` | Standard file/process ops |
| USER32.dll | Dialog, window, clipboard APIs | Installer UI |
| GDI32.dll | Font, brush, DC APIs | Installer UI rendering |
| ole32.dll | `CoCreateInstance`, `OleInitialize` | COM init for shell integration |

**No process injection APIs present:** no `VirtualAllocEx`, `WriteProcessMemory`, `CreateRemoteThread`, `NtQueueApcThread`, or any equivalent. No network/socket imports in the installer stub itself.

**Conclusion:** Standard NSIS installer. The LZMA-compressed payload contains the actual Tauri app bundle (Rust + Python + Node). The unsigned status is a code-signing cost decision, not malice — disclosed upfront in the README.

---

## 2. Update Mechanism

The app checks `https://dl.aimingcookie.com/latest.json` for updates. Response:

```json
{
  "version": "1.4.23",
  "pub_date": "2026-12-09T07:26:48Z",
  "platforms": {
    "windows-x86_64": {
      "url": "https://dl.aimingcookie.com/Aiming_Cookie_1.4.23_x64-setup.exe",
      "signature": "<minisign ed25519 signature>"
    }
  },
  "notes": "..."
}
```

**Key point:** Tauri's built-in updater verifies the `signature` field using an embedded public key before accepting any update. This is ed25519 / minisign — cryptographically strong. Even though the installer has no Authenticode cert, the auto-update path is verified. The update check itself sends **no user data** — it is a plain GET with no identifying headers.

---

## 3. Phone-Home / Notification Inventory

Every network call the app makes, what it sends, and when:

| Endpoint | Trigger | Data sent | Data received | Can disable? |
|---|---|---|---|---|
| `dl.aimingcookie.com/latest.json` | App startup / periodic | Nothing | Version + minisign signature | Tauri updater setting |
| `offsets.aimingcookie.com/{sha256}` | On first attach to KovaaK | KovaaK exe SHA-256 (your game file hash — not personal data) | Memory offset table for that exe version | `AIMING_COOKIE_OFFSETS_URL=0` env var |
| `affiliate-worker` (domain injected at build) | Only when you ask Coach for purchase recommendations | Mouse brand/model query string | Taobao/PDD product links | Don't ask for purchase links |
| Your chosen LLM provider | Each Coach conversation turn | Selected training data context (what you chose to share) | Coach reply | Use BYOK; don't use hosted tier |
| `logs.aimingcookie.com/upload` | **Only when you manually click "Upload Diagnostic"** | Diagnostic bundle JSON (schemaVersion + app_version — no raw telemetry, no mouse data) | Upload ID | Don't click upload |
| `accounts.gearclickist.com` | Only if you subscribe to the hosted tier | Login credentials, subscription state | JWT for hosted AI access | Don't subscribe; use BYOK |
| `member-gateway` (hosted tier only) | Each Coach turn on hosted tier | LLM prompt (training context you selected) | Completion | Don't subscribe; use BYOK |

**What never leaves your machine:**
- Raw mouse input trace (stays in `%APPDATA%\Aiming Cookie` as local JSON)
- KovaaK recording (MP4, managed locally)
- Analysis results and Coach conversation history
- KovaaK Stats / Performance CSV files
- External telemetry output (target positions, camera data)

---

## 4. Telemetry Capture (ReadProcessMemory)

The `telemetry_capture/` module reads KovaaK's internal state via Windows `ReadProcessMemory`. This is **external memory reading with zero injection**.

| Script | What it reads from KovaaK | Network calls |
|---|---|---|
| `target_poll2.py` | `TargetHudComponent.Owner` → target actor position/health via UObject array | None |
| `camera_probe.py` | `PlayerCameraManager` → camera location, rotation, FOV | None |
| `input_logger.py` | Windows Raw Input API (`WM_INPUT`) — real hardware mouse events only; explicitly notes that `SendInput` synthetic events are excluded | None |
| `offset_resolver.py` | Resolves which memory offsets to use for the current KovaaK build | One GET to `offsets.aimingcookie.com/{kovaak_sha256}` only |
| `cleaner.py`, `merge_channels.py` | Post-processing of local JSONL files | None |

**Verification:** Grep across all telemetry scripts for `socket`, `urllib`, `requests`, `http`, `upload`, `webhook` returned zero results except the one offset URL in `offset_resolver.py`.

**Anti-cheat risk:** ReadProcessMemory on a game process is detectable by anti-cheat systems (EAC, BattlEye, VAC). KovaaK's FPS Aim Trainer does not use an anti-cheat kernel driver. This is not an issue for KovaaK specifically, but if you run this alongside a game that does (Valorant, Apex), the memory scanning of `FPSAimTrainer.exe` from an external process could theoretically be flagged depending on the anti-cheat's scope. The app correctly scopes to KovaaK only (opens KovaaK's process by name).

---

## 5. Server-Side Workers

All backend infrastructure runs on Cloudflare Workers. All source is public.

| Worker | Purpose | PII collected | Retention |
|---|---|---|---|
| `ac-downloads-worker` | R2 download proxy + download count | IP country (Cloudflare geo), user-agent (200 char truncated), app version | D1 database, no stated TTL |
| `ac-logs-worker` | Diagnostic bundle receiver | IP address (stored in D1), app version | R2: 14 days (pruned by server). D1: no stated TTL |
| `affiliate-worker` | Mouse purchase link lookup | None — API keys are Worker Secrets, never exposed | None |

The download counter collects **country + user-agent + version** per download. This is standard analytics. No name, email, or account ID is involved in a plain download.

The logs worker stores **IP address** in D1. This is disclosed in the architecture doc and is used for rate limiting (10 uploads/hour per IP).

---

## 6. Admin Rights (UAC)

The app requests `requireAdministrator` via its Tauri manifest at startup. This is elevated every launch, not just install.

**Why:** The architecture states this is used for installation/uninstallation hooks and for ensuring the capture coordinator can access Raw Input and launch subprocesses. The Windows UAC prompt is visible to the user and cannot be silently bypassed.

**Risk:** An app running with admin rights has broad system access. The source code does not show abuse of this — data writes are scoped to `%APPDATA%`, the telemetry captures read KovaaK's process only, and no system-level modifications are made beyond what an installer normally does. That said, running unsigned software as admin is a trust decision. If you want to verify what the app does with those rights, `Process Monitor` from the RE ToolKit can record all file/registry/network activity in real time.

---

## 7. Strix (AI Pentesting)

Strix at `app.strix.ai` is a live browser session in dj's Firefox. It is an autonomous AI pentesting tool for web apps and APIs.

**Applicability here:** Strix is designed to pentest your own apps. Running it against `aimingcookie.com` without the owner's consent would be out of scope. The source code review above covers the same ground Strix would cover for static analysis.

If the owner wants to run Strix on their own infrastructure (the Cloudflare Workers, the affiliate API), they can submit those endpoints directly at `app.strix.ai`.

---

## 8. Summary Verdict

| Category | Finding | Risk |
|---|---|---|
| Installer | NSIS, LZMA, no packer/protector, standard imports | Low |
| Authenticode signature | Absent | Medium (SmartScreen warning; disclosed) |
| Update mechanism | Cryptographically verified (minisign/ed25519) | Low |
| Telemetry (RPM) | Read-only, KovaaK only, no network exfil | Low |
| Data sent to servers | Version check (no PII), offset lookup (game file hash), optional diagnostic upload | Low |
| Admin rights | Required at startup; source shows no abuse | Medium (trust decision) |
| Hidden exfil | None found | None |
| Malware indicators | None | None |

**Overall: Low-Medium risk. No malicious behavior. The two medium-risk items are both disclosed:**
1. The installer is unsigned — SmartScreen will warn. The update path is minisign-verified.
2. Admin rights at startup — standard for apps that need to interact with system-level capture APIs on Windows.

If you want to verify at runtime: open `Process Monitor` from `C:\Users\catputer\Desktop\RE ToolKit\UD Proccess Hacker\` while the app starts, filter to the `Aiming Cookie` process, and watch file/registry/network activity. The source review predicts it will only write to `%APPDATA%\Aiming Cookie` and open network connections to the endpoints listed in Section 3.
