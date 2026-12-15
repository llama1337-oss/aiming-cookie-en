# Aiming Cookie — System Architecture (English Translation)

> **Role: stable system contract.** This document expands on the product direction in `PRD.md`, defining system boundaries, data ownership, dependency direction, security boundaries, and evolution constraints. Completion status, test numbers, and dated handoffs are recorded in `PROGRESS.md` and are not maintained here.

## 1. Architecture Conclusions

Aiming Cookie's target form is a **desktop-first local product**: analysis, history, Coach relationship, long-term profile, and primary data stay on the user's machine. Cross-device migration currently uses explicit export/import (§4.1). Two optional official online services are live (acknowledged 2026-10-11; product semantics per PRD §9.1): a membership system (accounts Worker: login, subscription, quota and trial grants — the only official online surface carrying user identity) and an official hosted AI proxy (member-gateway: LLM request proxy for the hosted tier). Both serve only as model supply; they do not carry product cloud identity, and training records, Coach data, and local credentials do not cross that boundary. Using the product does not require registration — the default local no-login, bring-your-own-key path is fully functional.

```text
Desktop Client (Next.js UI in Tauri)
  ├─ Native shell / file picker / media access
  ├─ Capture Coordinator (Windows Raw Input + bounded KovaaK replay buffer
  │    + telemetry_capture external-truth companion service, opt-in)
  ├─ Local Analysis Runtime (Python API + worker)
  ├─ Coach Agent Runtime (Pi-based runtime + product tools)
  ├─ App-owned local Provider profile / credential store
  └─ Local canonical data and managed artifacts
             │
             ├── User-selected LLM Provider or local model
             ├── Official membership tier (opt-in): accounts Worker
             │    (login / subscription / quota / trial grant)
             │    + member-gateway AI proxy (official hosted model service)
             └── Online Surfaces
                 ├─ landing / documentation
                 ├─ release distribution (dl.aimingcookie.com download counting)
                 ├─ optional versioned equipment catalog
                 ├─ affiliate link service (affiliate link domain)
                 └─ capture diagnostics bundle upload (logs.aimingcookie.com)
```

### 1.1 Six Responsibility Domains

| Domain | Owns | Does NOT own |
|---|---|---|
| **Domain Core** | Deterministic native-input analysis, optional visual evidence, video compatibility fallback, metrics, diagnosis, prescription, report model | HTTP, UI, product accounts, queue, file lifecycle |
| **Local Analysis Runtime** | Capture Coordinator, jobs, workers, KovaaK Run finalization, input time alignment, managed workspace, local History, analysis contracts | Product accounts, Provider inference, general agent behavior |
| **Coach Agent Runtime** | Local long-term Coach relationship, Agent run/event, product command orchestration aligned with local profile capabilities, context handoff | Redefining deterministic diagnosis, bypassing local ownership/capability, directly owning `KovaaKRun` or analysis files |
| **Client Surfaces** | Desktop/Web UI, onboarding, interaction state, Provider auth status display, native bridge | Data truth, business rules, secret persistence |
| **Online Distribution Surfaces** | Landing, docs, release distribution (`dl.aimingcookie.com` download counter), optional equipment catalog and transparent affiliate link service (Taobao/PDD keys; consumed by Coach `purchase_links.lookup`), diagnostic upload (`logs.aimingcookie.com/upload`, ac-logs Worker: token gate, R2 14-day lifecycle + D1 ledger) | Coach, History, training records, LLM request proxy |
| **Official Hosted Membership Service** (optional subscription) | Account system and AI request proxy for the hosted tier: accounts Worker (login, subscription, quota pool, trial grants); member-gateway (verifies JWT, injects pool relay token, OpenAI-compatible passthrough, model locked to `deepseek-v4-flash`); JWT stored in local relay credential | Training records, Coach data, History, local credentials; does not carry product cloud identity; no capability paywalling |

## 2. Runtime Forms

### 2.1 Desktop

Current baseline: Tauri 2 + Next.js WebView + local Node Coach sidecar + Python Analysis runtime. Tauri manages both local runtimes for the session. The WebView's Coach session, context, and Agent Runs call the Node sidecar directly; ordinary Analysis API, KovaaK ingestion, and workers remain under the Python runtime. Tauri provides the frontend with dynamic loopback connection info via native commands.

Stable baseline decisions:

- Local path import is initiated by the native file picker; source files are not modified — the runtime copies them to the managed workspace.
- The desktop auto-discovers KovaaK Stats/Performance and saves parsed `KovaaKRun` metadata to local JSON (`runs/{id}/meta.json`); source files remain user-owned.
- The Windows release requests standard UAC elevation via `requireAdministrator` in the app manifest before startup. The shell and all runtime/capture child processes for that session inherit the same user permissions; the default data root still belongs to the actual Windows user running the process. Development builds do not force elevation; installation remains current-user scope.
- Windows Raw Input is opt-in, enabled by the Tauri native layer only when the KovaaK process is detected. It captures relative `dx/dy`, timestamps, and mouse buttons. Non-Windows explicitly returns `unsupported`.
- The native layer does not alter the mouse device polling rate. Reports are normalized to integer milliseconds before entering the canonical trace: all movement reports within the same millisecond are summed to at most one movement record; button-state edges are kept individually in arrival order. The canonical motion sequence is therefore at most 1000 Hz. No zero-padding, no deadzone/low-pass filtering.
- When auto-capture is enabled, the Capture Coordinator continuously captures Raw within the KovaaK process gate and passes the KovaaK window GPU surface via WGC to a hardware encoder on the same adapter. The compressed stream retains only the most recent 300 seconds as a bounded transient replay buffer.
- External telemetry (since 2026-09-06): the three `telemetry_capture/` scripts run as persistent companion processes managed by the desktop backend. After the game exits, the cleaner auto-splits rounds and merges sidecars to disk.
- Raw Input trace and private parser payloads are never uploaded to the cloud or included in Coach requests. Run metadata and local analysis results can only enter the user's chosen Provider via versioned, field-whitelisted, budget-capped L1-L3 projections.
- The desktop local API only listens on loopback and requires a per-session token. The token is not written to ordinary logs.

### 2.2 Current Product Contract Boundaries

The Coach automatically selects the highest available evidence tier for each new run:

- `telemetry_multimodal`: Stats + Performance + paired external telemetry (ExternalTelemetryRun) + canonical window; video and Raw Input are not required.
- `multimodal`: Stats + Performance + Raw Input + managed MP4 + canonical window.
- `input_native`: Stats + Performance + Raw Input + canonical window; no visual conclusions without paired telemetry or video.
- `video_fallback`: Stats + managed MP4.

Selection order: `telemetry_multimodal > multimodal > input_native > video_fallback`. If none is available, no Analysis is created.

## 3. Stable Data Contracts

### 3.5 KovaaKRun and Evidence Sources

`KovaaKRun` is the local training record, independent of `Analysis Session`:

```text
KovaaKRun
  ├─ Stats / Performance source references
  ├─ parsed scenario / challenge / event summaries
  ├─ optional Run-owned local mouse trace
  ├─ optional Run-owned automatic MP4
  ├─ optional paired ExternalTelemetryRun reference (weak import-side association)
  ├─ capture / finalization / analysis-readiness state
  └─ zero or more Analysis Session references
```

## 4. Persistence and File Lifecycle

### 4.1 Canonical Store

- Canonical structured data is stored directly as JSON files under `DATA_ROOT`: `runs/{id}/meta.json` (KovaaKRun), `sessions/{id}.json` (Analysis Session/job), `analyses/`, `training/`, `config/`, `profile.json`. No SQLite.
- JSON files are the single source of truth; no second database is dual-written. Coach conversations are persisted by Pi `JsonlSessionRepo` as `conversations/{id}.jsonl`.

### 4.2 Deletion Contract

- Deleting a terminal analysis deletes its managed inputs/artifacts.
- User source files are never deleted.
- Deleting a terminal Analysis does not delete Run-owned Raw trace or automatic MP4.
- Run-owned Raw/MP4 storage management is handled by explicit user action.

## 6. Local Ownership and Security

- Desktop local data defaults to the current OS user/local profile. The internal `owner/profile` field expresses local data isolation and stable references; it does not represent a cloud identity.
- Windows Raw Input defaults off; first-time enable requires explicit opt-in with a capture scope explanation.
- Raw Input only captures relative mouse input while the KovaaK process gate is active. No keyboard, no desktop absolute coordinates, no background input from other applications.
- Auto-recording only captures the KovaaK application window; no full desktop, no other app windows, no system notifications.
- Raw Input trace, MP4, raw CSV/protobuf, and private parser payloads never enter Provider requests or ordinary logs. The Coach can only consume bounded normalized results via the L1-L3 contract from the local broker.
- The desktop loopback API requires a random high-entropy launch-scoped token (`AIMING_COOKIE_DESKTOP_TOKEN`) generated by Tauri at each startup. It is never persisted or written to ordinary logs.
- Provider secrets never appear in AnalysisResult, Coach context/messages, ordinary logs, diagnostics, or exports.

## 8. Evolution Constraints

1. First: reliable Capture Coordinator, Stats/Performance Run finalization, Run-owned Raw/MP4 evidence, user selection, and manual storage management. Then: freeze unified time/scene/evidence contracts and bounded Coach broker.
2. Complete Pi catalog, selected provider/model, local credential persistence, and first-time onboarding before restoring the analysis workspace.
3. Freeze and implement source-unavailable, deletion, import/delete/runtime-crash recovery contracts.
4. Complete Desktop packaging, Windows device verification, static landing/release distribution, and release pipeline.
5. Complete cross-family quality, fixture, real-Run, and Coach usefulness gates.
6. Explicit export/import, cross-platform capture, peripheral recommendations, future vision models, and long-term hardware expansion come after the core loop is validated.

---
*Translated from the Chinese original at `docs/ARCHITECTURE.md`. Technical terms: 瞄准=aim, 遥测=telemetry, 偏移=offset, 旁车=sidecar, 教练=coach, 采集=capture, 轨迹=trace.*
