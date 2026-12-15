# aiming-cookie: RE + safety analysis + EN translation

Static analysis of [Clickist/Aiming-cookie](https://github.com/Clickist/Aiming-cookie) — a Tauri 2 + Python FastAPI + Bun Coach sidecar AI aim coach for KovaaK's FPS Aim Trainer. Original codebase is Simplified Chinese. This repo contains the binary teardown, full threat model, and English translations of all documentation.

**TL;DR:** not malware. one HIGH-severity design flaw (LLM agent + unrestricted shell + admin elevation = RCE surface via prompt injection), one undisclosed mouse logger deviation. full details below.

---

## toolchain

| tool | version | purpose |
|---|---|---|
| REA (binary analysis MCP) | — | PE hardening, imports, certs, entropy, resources |
| Detect It Easy | 3.10 | compiler/packer/installer fingerprint |
| x64dbg | snapshot 2025-08-19 | available but not needed — NSIS unpack + string scan covered it |
| Strix | 1.8.0 (agent) | SAST via bandit + semgrep; Strix proper blocked (no Docker, no key) |
| manual source review | — | all Cloudflare Workers, telemetry scripts, Rust shell, Coach runtime |

---

## installer — `Aiming_Cookie_1.4.23_x64-setup.exe`

```
sha256   736a43dfaf3d327c2b78cbd671c33779eb26a5072e511fbe8177c2b7f24f7223
size     58,844,755 bytes
type     NSIS 3.11 Unicode, LZMA solid, standard Tauri 2 template
packer   none — DIE "heuristic packer" is the LZMA payload, not obfuscation
signed   no Authenticode (SmartScreen warns); update path: minisign ed25519 (key 1D8A20E8BB3C49F1)
```

NSIS stub is byte-identical to the official 3.11 release. `nsis_tauri_utils.dll` matches upstream v0.5.3. All 67 Microsoft + PSF runtime DLLs carry valid signatures. No process injection APIs (`VirtualAllocEx`, `WriteProcessMemory`, `CreateRemoteThread`), no network imports, no anti-debug. Privilege escalation imports (`AdjustTokenPrivileges`, `OpenProcessToken`) are stock NSIS install behavior.

Payload decompresses to 846 files: Rust/Tauri shell, Bun-compiled Coach sidecar, PyInstaller-bundled Python backend. No protectors. Entropy is clean outside the compressed sections.

Install scope: per-user, `%LOCALAPPDATA%\Aiming Cookie`, HKCU only. No services, no scheduled tasks, no autostart entries, no Defender/firewall changes.

---

## findings

### HIGH — LLM agent + unrestricted shell + admin elevation

The app manifest declares `requireAdministrator`. Every child process (Python backend, Bun Coach sidecar) inherits that elevation with no privilege drop.

The Coach runtime registers `bash`, `read`, `write`, `edit`, `ls`, `grep`, `find` as agent tools and passes them to Pi's `AgentHarness` at `turn.ts:923`. `coach-system.md` explicitly instructs the model to use `write`/`edit` for profile updates and `bash` for general tasks. `coach-env-facts.ts` injects `bash available: true` into every turn context.

`FORBIDDEN_TOOL_NAMES` is defined in `contracts.ts:23` as:
```ts
new Set(["bash","shell","exec","read","write","edit","read_file","write_file","apply_patch","filesystem","coding-agent","coding_agent"])
```
Nothing references this set. It is decorative.

The Coach fetches live web content via DuckDuckGo, `r.jina.ai`, and Wikipedia, and routes all paid/trial turns through `token.gearclickist.com:8443` (58.60.231.76, China Telecom, Guangzhou), which then proxies to DeepSeek. Any of these surfaces — a malicious search result, a poisoned knowledge pack, or the vendor's own relay — can inject a prompt that runs arbitrary shell commands as Administrator on the user's machine.

**patched in fork:** `FORBIDDEN_TOOL_NAMES` enforced at dispatch in `turn.ts`; `write`/`edit`/`bash` wrappers removed from `fs-tools.ts`; references purged from `coach-system.md` and `coach-env-facts.ts`.

---

### MEDIUM — `input_logger.py` captures all-app mouse input, undisclosed

`telemetry_capture_service.py` launches `input_logger.py` at backend startup with no KovaaK presence check and no user consent gate. The logger registers `RIDEV_INPUTSINK` — this flag receives input regardless of which window is in the foreground, capturing all relative mouse movement and button state from every application on the desktop.

```python
RIDEV_INPUTSINK = 0x00000100
# registered immediately, no process gate
```

Logs accumulate indefinitely at `%APPDATA%\Aiming Cookie\external-capture\sessions\*\input_log.jsonl` (~50 MB/hr under normal desktop use). They are excluded from the diagnostic upload bundle.

`ARCHITECTURE.md` explicitly states collection is opt-in, off by default, and scoped to the KovaaK process gate. The native Rust collector in `raw_input.rs` correctly enforces this. The Python sidecar does not.

**patched in fork:** KovaaK process gate added to `input_logger.py`; 7-day log rotation added.

---

### MEDIUM — install path writable without elevation; bare-name process launches

App installs to `%LOCALAPPDATA%\Aiming Cookie` (user-writable, no admin required). The backend launches `taskkill`, `tasklist`, `powershell`, `cmd`, and `reg` by bare name. Rust's PATH resolution checks the app's own directory before `System32`. Any process running as the current user can plant a trojanized `tasklist.exe` in the install directory; on next launch, the elevated app executes it.

**patched in fork:** all bare names replaced with absolute `%SystemRoot%\System32\` paths.

---

### MEDIUM — `storage-migration.json` arbitrary privileged file ops

The elevated Tauri process reads `sourceRoot`/`targetRoot` from `storage-migration.json`, which sits in the default data root and is writable by the current user without elevation. It copies then deletes whatever path the file names, with no validation that the paths belong to the app.

**patched in fork:** `storage_location.rs` now validates both paths are under `%APPDATA%` or `%LOCALAPPDATA%` before proceeding.

---

### LOW — undisclosed network surface

Endpoints present in the shipped binary but absent from `ARCHITECTURE.md`:

| endpoint | trigger | data |
|---|---|---|
| `offsets.aimingcookie.com/{sha256}` | on KovaaK attach | KovaaK exe SHA-256 |
| `token.gearclickist.com:8443` | every paid/trial Coach turn | full prompt + tool output |
| `accounts.gearclickist.com` | 60s heartbeat (members) | session JWT |
| `html.duckduckgo.com`, `r.jina.ai`, `en.wikipedia.org` | Coach web search | user queries |
| `kovaaks.com`, `steamcommunity.com` | score sync (user-initiated) | Steam ID |

Real account and gateway domains are injected at build time and are not in the public source. Recovered from the installed binary strings.

---

### INFO — diagnostic upload sends more than disclosed

The UI says it uploads "errors, environment, capture status." The bundle also contains:
- last 8 KB of the 3 most recent Coach conversations (user messages, AI replies, tool output)
- `%APPDATA%` path (contains Windows username)
- CPU and GPU identifiers
- 10 recent run/analysis summaries

---

## phone-home map

```
startup     → dl.aimingcookie.com/latest.json         (version check, no body)
kovaak gate → offsets.aimingcookie.com/{exe_sha256}   (offset table fetch, disableable)
coach turn  → user LLM provider or gearclickist relay  (prompt + context)
members     → accounts.gearclickist.com               (60s heartbeat)
on demand   → duckduckgo / jina / wikipedia            (web search)
manual      → logs.aimingcookie.com/upload             (diagnostic bundle)
```

mouse traces, MP4 recordings, raw telemetry, and API keys never leave the machine.

---

## translated docs

| document | original | translation |
|---|---|---|
| README | [README.md](https://github.com/Clickist/Aiming-cookie/blob/main/README.md) | [README.en.md](./README.en.md) (official) |
| Architecture | [ARCHITECTURE.md](https://github.com/Clickist/Aiming-cookie/blob/main/docs/ARCHITECTURE.md) | [ARCHITECTURE.en.md](./ARCHITECTURE.en.md) |
| PRD | [PRD.md](https://github.com/Clickist/Aiming-cookie/blob/main/docs/PRD.md) | [PRD.en.md](./PRD.en.md) |
| Telemetry capture | [telemetry_capture/README.md](https://github.com/Clickist/Aiming-cookie/blob/main/telemetry_capture/README.md) | [telemetry_capture_README.en.md](./telemetry_capture_README.en.md) |
| Full safety report | — | [SAFETY_REPORT.md](./SAFETY_REPORT.md) |

---

## patched fork

[llama1337-oss/aiming-cookie-patched](https://github.com/llama1337-oss/aiming-cookie-patched) — all security patches applied, full codebase translated to English.

**Install and go:** Groq Llama 3.3 70B pre-connected via NSIS post-install hook. No account or API key needed on first launch. Additional providers (Gemini 2.5 Flash, DeepSeek Chat) available in Settings.

patches: `FORBIDDEN_TOOL_NAMES` enforced · `input_logger.py` scoped to KovaaK process · bare process names → absolute System32 paths · `storage-migration.json` path validation · 7-day mouse log rotation

---

*analysis commit: `ab6bca73` (2026-12-09) · installer sha256: `736a43df…7223` · December 2026*
