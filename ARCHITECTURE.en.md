> **[Translation]** Unofficial English translation of [`docs/ARCHITECTURE.md`](https://github.com/Clickist/Aiming-cookie/blob/main/docs/ARCHITECTURE.md) (Clickist/Aiming-cookie, branch `main`, fetched 2026-12-14; all 422 source lines). Structure, tables, code blocks, identifiers and link targets are kept as in the source; relative links resolve against `docs/`. Passages that were already in English in the source are reproduced verbatim. `[TN: …]` marks translator notes that are not part of the original.

# Aiming Cookie — Overall Architecture

> **Positioning: stable system contract.** This document expands on the product direction of [`PRD.md`](PRD.md), defining system boundaries, data ownership, dependency direction, security boundaries and evolution constraints. Current completion status, test figures and dated handoffs are written into [`PROGRESS.md`](PROGRESS.md) and are not maintained in this document.

## 1. Architectural conclusion

The target form of Aiming Cookie is a **Desktop-first local product**: analysis, History, the Coach relationship, the long-term profile and the main data stay on the user's machine; cross-device migration currently uses explicit export/import (§4.1). The product has launched and operates two optional official online services (formally acknowledged as a fait accompli by a decision on 2026-10-11; product semantics follow PRD §9.1): its own membership system (accounts Worker: login, subscriptions, quotas and trial grants — the only official online surface that carries user identity) and the official member AI relay (member-gateway: the LLM request proxy for the official hosted tier); both serve only model supply and do not carry a product cloud identity, and training records, Coach materials and local credentials do not enter this boundary. Using the product does not require registration or login; by default it runs locally without login, and the bring-your-own-key path is fully usable.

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
                 ├─ affiliate link service (affiliate.example.invalid)
                 └─ capture diagnostics bundle upload (logs.aimingcookie.com)
```

The current repository can also be used to develop and validate the shared UI/API in Web form, but the Web validation form must not, in the reverse direction, introduce product accounts or cloud data ownership, nor can it replace Desktop release acceptance.

### 1.1 Six areas of responsibility

| Area of responsibility | Responsible for | Not responsible for |
|---|---|---|
| **Domain Core** | Deterministic input-native analysis, optional visual evidence, video compatibility fallback, metrics, diagnosis, prescriptions, report models | HTTP, UI, product accounts, queues, file lifecycle |
| **Local Analysis Runtime** | Capture Coordinator, jobs, worker, KovaaK Run finalization, input time alignment, managed workspace, local History, analysis contracts | Product accounts, Provider inference, general Agent behavior |
| **Coach Agent Runtime** | The local long-term Coach relationship, Agent run/event, orchestration of product commands aligned with local profile capabilities, context continuity | Redefining deterministic diagnosis, bypassing local ownership/capability, directly owning `KovaaKRun` or analysis files |
| **Client Surfaces** | Desktop/Web UI, onboarding, interaction state, presentation of Provider authentication state, native bridge | Data truth, business rules, secret persistence |
| **Online Distribution Surfaces** | landing, documentation, release distribution (download-counting front at `dl.aimingcookie.com`, ac-downloads Worker), optional peripheral catalog and a transparent affiliate link-conversion service (`affiliate.example.invalid`; holds the Taobao Affiliate/Pinduoduo keys; consumed by the Coach's `purchase_links.lookup`), diagnostic bundle upload intake (`logs.aimingcookie.com/upload`, ac-logs Worker: light token gate, R2 14-day lifecycle + D1 ledger; if the client upload fails it degrades to local export) | Coach, History, training records or LLM request proxying |
| **Official Hosted Membership Service** (official hosted model service, optional subscription) | The account system and AI request proxy of the official hosted tier (retroactively documented 2026-10-11): the accounts Worker (client base URL `accounts.example.invalid`; the real domain is injected at build time and not committed to the repository) handles login, subscriptions and refunds, quota pools and trial grants, and membership entitlements are delivered in real time by `/api/me`; member-gateway (client endpoint `member-gateway.example.invalid:8443`) verifies the JWT, then injects a relay token according to the pool and passes the request through OpenAI-compatibly, with the model locked to `deepseek-v4-flash`; the JWT is stored in the local relay-profile credential (see §5.2) | Training records, Coach materials, History, custody of local credentials; it does not carry a product cloud identity and does not put a paywall on product capabilities |

Dependency direction should face the domain contracts: the UI and runtimes adapt to the Domain Core; Providers and online distribution surfaces plug in through explicit boundaries, so that domain logic does not depend on FastAPI, Tauri, a specific LLM provider or a remote identity. Any new online surface must first be registered in this section before it may be implemented (established during the 2026-10-11 retroactive documentation).

## 2. Runtime forms

### 2.1 Desktop

The current Desktop technical baseline is Tauri 2 + Next.js WebView + a local Node Coach sidecar + a Python Analysis runtime. Tauri manages the two local runtimes of the current launch: the WebView's Coach sessions, context and Agent Runs call the Node sidecar directly; the regular Analysis API, KovaaK ingestion and the worker are still handled by the Python runtime. Tauri provides the frontend with dynamic loopback connection information through a native command.

The following belong to the already-adopted architectural baseline:

- Local path import is initiated through the native picker; source files are not modified, and at runtime they are copied into the managed workspace;
- Desktop can automatically discover KovaaK Stats / Performance and save the parsed `KovaaKRun` metadata in local JSON files (`runs/{id}/meta.json`); the source files remain owned by the user;
- A Node Coach product command can, based on an owner-scoped `KovaaKRun`, atomically reserve an Analysis Session, freeze the Run's inputs and push the Session into `queued`; canonical Run finalization, the Analysis file lifecycle, deterministic analysis and the terminal result remain owned by the Local Analysis Runtime / Python worker;
- The Windows release build requests standard UAC authorization before launch through `requireAdministrator` in the application manifest; the shell and the runtime/capture child processes of the current launch inherit the same user privileges, and the default data root still belongs to the Windows user who actually runs the process. Development builds do not force elevation; installation continues to use current-user scope, and the install/uninstall hooks request privileges on demand when closing an already-elevated process is refused;
- Windows Raw Input is enabled opt-in by the Tauri native layer and only captures relative `dx/dy`, timestamps and mouse buttons while a KovaaK process is detected; non-Windows platforms explicitly return unsupported;
- The native layer does not change the mouse device's polling rate. Windows reports are normalized to integer milliseconds before entering the canonical trace: the `dx/dy` of all motion reports within the same millisecond are each summed into at most one motion record, while button-state edges are kept separately, as an exception, in order of receipt; the canonical motion sequence is therefore at most 1000 Hz; there is no zero-filling and no deadzone/low-pass filtering, and sub-millisecond path shape is not written down as a product fact;
- Once automatic capture is enabled, the Capture Coordinator continuously captures Raw within the KovaaK process gate and hands the WGC [TN: Windows Graphics Capture] GPU surface of the KovaaK window to a hardware encoder on the same adapter; the compressed bitstream is kept only in a bounded, transient replay buffer of the most recent 300 seconds. The system does not pretend to have real-time Challenge start/end events; instead, after stable Stats / Performance arrive, it generates Run-owned evidence after the fact according to the canonical Challenge wall-clock window; only normal/timescale-only Challenges with `Pause Count = 0` produce a permanent Run-owned MP4; paused runs with `Pause Count > 0` fail closed, keeping only partial/unavailable evidence, and Raw/Performance are not declared canonical aligned;
- External telemetry capture has been wired into the product since 2026-09-06: the three capture scripts in `telemetry_capture/` (RPM [TN: ReadProcessMemory] target polling, camera POV, OS Raw Input) are hosted as resident companion child processes of the desktop backend; when the game exits, rounds are automatically cleaned and split and the sidecars are written to disk; the import side coarsely pairs the cleaned rounds into an `ExternalTelemetryRun` by challenge window ±1 s, stores it in `{DATA_ROOT}/external/`, and injects it into the KovaaK Run analysis snapshot as `sources.external_telemetry`; for the import and data contract see `docs/EXTERNAL_TELEMETRY_IMPORT.md`;
- L0 Raw Input traces and private parser payloads are not uploaded to the cloud and do not enter Coach requests; run metadata and local parsing results may reach the user's selected Provider only through versioned, field-allow-listed, budget-capped L1–L3 projections;
- In Desktop mode the local API listens only on loopback and requires the current launch's token;
- The token is not written to regular logs;
- When Tauri exits, it must terminate the runtime process trees it manages;
- The Desktop UI calls the two local runtimes through shared versioned contracts; the desktop Coach product path must no longer use Python as a request relay for the Node sidecar.

Packaging, signing, notarization, automatic updates, Python distribution and cross-platform lifecycle strategy, which are not yet stable, belong to the Roadmap/later plans and are not presented in this document as if they were solved.

### 2.2 Web validation form

The Web form can run Next.js + FastAPI + worker + Coach sidecar for shared feature development, controlled previews and regression testing, but it is not a formal delivery form that requires product accounts. Public previews must sit behind environmental access controls such as a VPN, SSO or a trusted reverse proxy; such access controls do not establish an Aiming Cookie user identity. An owner header sent by the browser itself cannot become the root of trust for local ownership; the browser/localStorage must not persist long-term Provider secrets, and the controlled local backend still follows the same profile, credential and redaction contracts as Desktop.

### 2.3 Current product contract boundaries

For a new Coach Run, the Coach automatically selects one evidence-tier path; no mode selector is exposed to the user:

- `telemetry_multimodal`: Stats + Performance + paired external telemetry (ExternalTelemetryRun) + canonical window; video and Raw Input are not required, and target-side evidence comes from the telemetry ground-truth projection;
- `multimodal`: Stats + Performance + Raw Input + managed MP4 + canonical window;
- `input_native`: Stats + Performance + Raw Input + canonical window; without paired telemetry and video there are no visual conclusions;
- `video_fallback`: Stats + managed MP4; no Raw Input provenance or input-kinematics measurement.

The server selects the highest available path in the order `telemetry_multimodal > multimodal > input_native > video_fallback`; when none of the four tiers is available, no Analysis may be created. All paths must freeze an owner-scoped input snapshot, and results must carry evidence provenance and limitations. Old historical results remain readable; orphaned Stats/Performance files from before installation can be imported and shown as historical Runs (lacking Raw/MP4, analyzed as video_fallback). For the external telemetry import and data contract see `docs/EXTERNAL_TELEMETRY_IMPORT.md`.

Paused runs are an explicit fail-closed branch in v1: when Stats indicates `Pause Count > 0`, no permanent MP4 is generated, the Raw/Performance during the pause are not forcibly marked canonical aligned, and the Run is not declared ready; the evidence may be kept as partial/unavailable for diagnosis. normal and timescale-only (`Pause Count = 0`) runs continue to use the current permanent-MP4 path.

Raw Input addresses the factual source for input kinematics; target/crosshair relative error and the visual reaction moment preferably come from the ground-truth projection of paired external telemetry (not via MP4; fail-closed if the alignment receipt is not accepted), while local MP4 preprocessing is demoted to a fallback and a source of behavioral detail, and still requires a unified time window and quality Gate. The initial launch targets coverage of static/dynamic clicking, continuous tracking and target switching; each family may only consume its own verified facts and metrics. Movement aiming without player-movement telemetry remains outcome-only; movement mechanics must not be reverse-inferred from input or results.

Scenario-family routing and the exact ScenarioProfile are two independent layers of contract. Any scenario enters a major-category pipeline through multi-level recognition (2026-08-15 decision): an exact reviewed hash is the precise fast lane for known maps; persistent scenario memory confirmed by the user + Coach (`scenario_override`, stored in app-data `config/scenario-overrides.json`, written by `scenario_memory.set` keyed by scenario hash after the user confirms once; its confidence is confirmed but it only grants that family's baseline) takes precedence over the `.sce` structure, challenge shape and name layers; Run finalization can generate a bounded, path-free, original-text-free `scenario_behavior_descriptor.v1` from the same-named local `.sce` and the frozen Challenge facts, and use it to confirm the static/dynamic family; the challenge shape derived from frozen Stats/Raw facts (`challenge_shape`, a candidate-level statistical criterion whose threshold values are maintained by code and tests) provides a further layer of category candidate above the name candidate; scenario-name keywords only produce category candidates marked `name_heuristic`/candidate, which do not constitute scenario identity; when all recognition fails, the scenario falls back to static clicking baseline analysis and is marked `scenario_family_unresolved`. An exact reviewed profile remains the only license for full visual/scenario analysis (target-relative error, target identity or speed, hit association, scenario prescription), and must not be reused across hashes just because the family is the same; reviewed hashes whose manifest gate is not activated, and all non-exact recognitions, are degraded to that family's baseline analyzer. The baseline may only consume natively verified facts such as Raw Input, Stats and Performance; when paired external telemetry is available, target-relative geometry and target identity/speed may be supplied by telemetry ground truth; when telemetry is unavailable, the limitations of missing target-relative geometry, hit association, target identity/speed and scenario prescription must be explicitly retained; scenarios that genuinely have no analyzable data (e.g., movement aiming lacking player-movement telemetry) stay outcome-only rather than guessing.

The sampling semantics of a Raw Input snapshot must be identified by format version. `ACRI v1` keeps read-only compatibility for historical per-report traces; the new 1 ms canonical motion normalization uses `ACRI v2`. Existing rolling v1 snapshots must be deterministically migrated to v2 before capture continues, and the migration must preserve the per-millisecond X/Y net displacement, the button edges and their order; v1 and v2 records must not be mixed together and labeled with a single semantics. Analysis may keep consuming the same `timestamp_ms/dx/dy/buttons` record shape, but provenance must retain the actual snapshot format version.

### Current Coach Run source gate

The new Coach Run analysis contract uses the highest available evidence tier.
Before enqueue, the server validates the allow-listed sources for each tier and
returns only stable missing-source codes plus a bounded path-free summary:

- `telemetry_multimodal`: Stats, Performance, paired external telemetry, and
  canonical time window; Raw Input and managed KovaaK-window MP4 are not required;
- `multimodal`: Stats, Performance, Raw Input, managed KovaaK-window MP4, and canonical time window;
- `input_native`: Stats, Performance, Raw Input, and canonical time window;
- `video_fallback`: Stats and managed KovaaK-window MP4.

The server selects `telemetry_multimodal > multimodal > input_native >
video_fallback` and rejects the Run only when all four tiers are unavailable.
Every created Analysis freezes an owner-scoped snapshot and exposes its
evidence provenance and limitations.

## 3. Stable data contracts

Contracts must be versioned, serializable and reusable across Web/Desktop; consumers must not depend on internal Python objects or undeclared fields. The mechanism that carries frontend/backend wire types is **hand-written mirroring + parity tests** (acknowledged as the status quo on 2026-10-11): `webapp/frontend/lib/types.ts` manually mirrors the backend Python dataclass fields (snake_case, aligned with the wire JSON); the only consumer of `api-types.generated.ts` is the parity regression test, and the sidecar `/v1` boundary has no OpenAPI generation source. Until generated artifacts are promoted to being the consumed source, mirror consistency is enforced by the parity tests rather than guaranteed by a generation pipeline.

### 3.1 Analysis Result

Minimum semantics:

```text
AnalysisResult
  contract_version
  analysis_type
  input_mode
  analysis_id
  kovaak_run_id (optional)
  owner_id / local_profile
  source metadata
  evidence provenance / availability
  status
  deterministic summary
  diagnosis / prescription
  artifact manifest
  timestamps
  warnings / errors
```

Constraints:

- measured/derived values, events, times, sources, quality and limitations are factual inputs that the Coach must not rewrite or recompute; the deterministic diagnosis/prescription consists of traceable candidate observations and an initial ranking generated by the rule layer, not unchallengeable final causal conclusions. The Coach may combine the complete action-level processed data, counterexamples, history and knowledge to re-rank, keep or reject candidate explanations, but must not fabricate measurements, override formal metrics or write hypotheses as facts;
- `analysis_type` must be explicit; flicking/tracking must not be guessed from the fields present;
- The `input_mode` of both historical reports and new Coach Runs must explicitly distinguish input-native / multimodal / video-fallback / telemetry-multimodal; new Runs use the selection frozen by the source gate, which must not be guessed downstream from whether an MP4 or trace exists;
- `analysis_id` must be bound to a stable reference to its owning Analysis Session (the current wire format is `analysis:{session_id}`); a terminal write must simultaneously verify that the owner/local profile, `analysis_type`, `input_mode` and the optional `kovaak_run_id/ref` all match the claimed request; a result that is structurally valid but belongs to another request must fail closed;
- multimodal must not let video redefine input kinematics that have already been established; when visual validation fails, keep the restricted result and a warning, and do not silently relabel the Analysis as a different input mode;
- Every key metric must be traceable to Raw Input, external telemetry, Performance, Stats, MP4 or a fused computation; when evidence is missing, this is expressed through warning/availability;
- The Coach may obtain versioned, typed, field-allow-listed L1–L3 facts/evidence/diagnosis; it must not obtain L0 raw carriers or private parser payloads;
- Artifacts are exposed through a manifest/stable references and do not leak arbitrary filesystem paths;
- New fields should preferably be backward-compatible; breaking changes bump the contract version.

### 3.2 Job State

```text
created → uploading/importing → queued → running → done | failed
```

Constraints:

- Only terminal analyses (`done`/`failed`) can be deleted by the user;
- State transitions must be idempotent and owner-checked;
- Worker leases, heartbeats or an equivalent mechanism must be able to recover a stale `running`;
- `uploading/importing` likewise needs a crash-recovery contract and must not block the user permanently;
- A retry creates a new attempt or explicitly records the attempt; it does not silently reuse corrupted state.

### 3.3 Error

Errors must distinguish at least:

- validation / unsupported input;
- local CV / worker;
- KovaaK Run ingestion / source alignment / Raw Input;
- storage / disk;
- Coach runtime / tool;
- Provider network / LLM / credential;
- local ownership / capability.

If a frozen Analysis source snapshot is missing, unreadable or has an inconsistent revision before it is consumed, this is
`input_validation / source_unavailable`, and retrying the same snapshot as-is cannot recover; the user must resubmit
to freeze a new input revision. This error must not carry the source file's absolute path, low-level exception text or a traceback.

User-facing copy, retryability and internal diagnostic information are layered separately; keys, tokens and sensitive local paths must not appear in user responses or regular logs.

### 3.4 Artifact Manifest

Each artifact declares at least a stable id, type, owning analysis, generation state and availability. The UI should not locate artifacts on its own from conventional file names; Coach references should likewise point to stable artifact/analysis identifiers.

### 3.5 KovaaKRun and evidence sources

`KovaaKRun` is a local training record independent of the `Analysis Session`:

```text
KovaaKRun
  ├─ Stats / Performance source references
  ├─ parsed scenario / challenge / event summaries
  ├─ optional Run-owned local mouse trace
  ├─ optional Run-owned automatic MP4
  ├─ optional paired ExternalTelemetryRun reference (pairing; weak import-side association)
  ├─ capture / finalization / analysis-readiness state
  └─ zero or more Analysis Session references
```

Constraints:

- A Run can exist even when it has no video, no Raw, or incomplete evidence; an Analysis Session can reference a Run, but a Run does not in turn own Analysis Sessions;
- The original Stats / Performance files remain owned by the user; the local `runs/{id}/meta.json` stores only absolute paths, parse summaries and stable source keys; Aiming Cookie does not automatically copy, move or delete these source files;
- The Raw Input trace is a local managed artifact of the Run, not a cloud artifact; without a valid Performance time anchor, pairing must not be fabricated;
- The MP4 that is recorded automatically and cut by Challenge window is a Run-owned managed artifact; it is not deleted along with a terminal Analysis. Manually imported MP4s are still handled under the existing boundary between user source files and the Analysis-owned managed copy;
- External telemetry is attached to a KovaaKRun through import-side ±1 s challenge-window coarse pairing (`pairing.matched_run_ids`); it is a weakly associated reference, not a Run-owned artifact: the ExternalTelemetryRun and its sidecars are stored in a separate `{DATA_ROOT}/external/` (with an import ledger) and are not owned by the Run or the Analysis; the analysis snapshot injects it as `sources.external_telemetry`; for the contract see `docs/EXTERNAL_TELEMETRY_IMPORT.md`;
- One canonical Performance Challenge window generates exactly one Run; consecutive runs must each be finalized separately, and repeated watcher observations must be idempotent;
- A Run that meets the minimum conditions after finalization but has no Analysis created yet enters `pending_analysis` or an equivalent stable state; unselected Runs do not enter the Analysis job queue;
- The Domain Core must retain evidence provenance and the extent of what is missing in its results, and must not serialize an inference from one source as a measurement from another source;
- Manual storage management of Run-owned Raw / MP4 follows the active automatic capture spec; full deletion of Run metadata, source-file invalidation, unbinding of a Run from an Analysis, exact tombstones and reconciliation must still be frozen by a separate spec/implementation plan before they can be released.

## 4. Persistence and file lifecycle

### 4.1 Canonical store

- Canonical structured data is saved directly as JSON files under `DATA_ROOT`: `runs/{id}/meta.json`
  (KovaaKRun), `sessions/{id}.json` (Analysis Session/job), `analyses/` (progressive-disclosure results),
  `training/`, `config/`, `profile.json`; SQLite is no longer used;
- The JSON files are the single source of truth and are not dual-written with any second database; Coach conversations are persisted by Pi's `JsonlSessionRepo`
  as `conversations/{id}.jsonl`;
- Once an `(owner, command_name, idempotency_key)` record is established in the Coach command journal,
  its `parameters_digest` must not be replaced by a later write; even if the application layer's check-then-write races, it must
  return a stable conflict at the point of writing; a later reservation claimant with the same digest must replay the existing record
  and must not execute the side effects again; a reservation conflict on a confirmed write must roll back the consumption of the confirmation;
- Cross-device migration uses explicit export / import;
- File writes, deletion and crash recovery must be testable and idempotent, and must converge in tombstone / reconciliation order;
  on failure they must not leave half-written state or an orphan workspace.

### 4.2 Managed workspace

The managed root directory contains Run-owned evidence, the Analysis-owned workspace and recoverable incomplete capture data alike. Imports and capture writes must be streaming/bounded, must check the remaining disk space, and must ensure that paths still lie inside the managed root after resolution.

Deletion contract:

- Deleting a terminal analysis deletes its managed inputs/artifacts;
- The user's original source files are not deleted;
- Deleting a terminal Analysis does not delete the Run-owned Raw trace or the automatic MP4;
- Record state and file deletion must follow a recoverable order (e.g., cleanup after commit, tombstones or reconciliation);
- After a crash, orphan/partial workspaces can be identified and reclaimed;
- A KovaaKRun's source files may be moved or deleted by the user outside the app; the UI must express source unavailable and must not treat an invalidated path as analysis success;
- The retention, deletion and orphan cleanup of Raw Input traces and Run metadata must not be derived from current implementation defaults; there must be an explicit contract;
- Storage must be able to report total usage and distinguish at least Run recordings, Raw traces, Analysis artifacts and incomplete capture data;
- In v1 the user manually removes Run-owned MP4s, Run-owned Raw traces or incomplete capture data separately, and the impact of the deletion must be explained first; Run metadata, existing Analyses and user source files are kept, and the related evidence references change to unavailable;
- No silent automatic quota, TTL, oldest-first cleanup or "one-click wipe of all data" is enabled for Run-owned evidence; the low-level Raw / encoded-video capture buffer is not finalized Run evidence. Encoded video is overwritten within a bound of the most recent 300 seconds of wall-clock time; Raw's physical retention may be longer, but the joint guarantee for a complete automatic Run only extends to 300 seconds;
- Exact deletion transactions, tombstones, failure recovery and concurrency semantics must be frozen tests-first by the active implementation plan.

### 4.3 Coach data ownership

The Coach is the user-relationship layer and does not belong to any analysis session:

- The user can have Coach conversations that are not bound to an analysis, and these may reference 0–N analyses;
- Conversations, relationship state and user-visible runs/events must belong to the Coach layer;
- Deleting an analysis only makes references unavailable/deleted; it does not cascade-delete conversations that have already taken place or the long-term profile;
- Analysis-session-scoped chat can only serve as a migration compatibility layer and must not become a dependency of new features;
- If the schema, summary/window rollover, the long-term profile or the Pi session projection need to change, the change must be frozen separately by an active spec/plan.

The persistent state of guided teaching also belongs to the Coach layer, but it does not replace the Training Plan or training facts:

- Each owner has exactly one guided teaching state (`teaching/session.json`, schema `coach_teaching_session.v1`); it stores only the current phase, the restricted fields of the current lesson (observation, candidate explanation, cue, the single changed variable, practice reference), the history of completed lessons and pause reasons; it does not store Raw, paths, Provider secrets or unconfirmed training results;
- The teaching session's candidate explanations, cue, single changed variable and retest intent are teaching-process state. Training Plan items, executions and retests remain independent, owner-scoped formal facts and are persisted only through coach-runtime's typed write commands (`training_plan.item.add` / `training_plan.execution.record` / `training_plan.retest.record`);
- The teaching flow is carried at the prompt layer by the `teaching` skill: the phases of the loop, the single-variable principle and the progression discipline are written in SKILL.md, and every step of progression is persisted through `teaching_session.update`. The `TeachingTurnContract` type serves only as a field reference; no per-run snapshot is required;
- Session progression, pausing and stopping due to discomfort are validated and executed by the `teaching_session.update` write entry point: this command is a native coach-runtime write command that atomically writes `teaching/session.json` and enforces, per the teaching policy, the legality of phase transitions and the lesson field allow-list; there is no planner, confirmation mechanism or contract snapshot. The Provider cannot declare completion, cannot bypass write-entry validation to choose a state transition, and cannot promote a candidate mechanism to a measured fact;
- Analysis/history is the single source of truth for metric comparability and the meaningful-change policy. Without a repeated-measurement error, a worthwhile change and the necessary guardrails registered per exact metric/version/conditions, a non-zero delta must remain inconclusive; the Profile may only display exactly equal comparable values as stable, and must not display any non-zero difference as improving/deteriorating;
- A mathematically equivalent display of a ratio may keep its original unit semantics (e.g., a ratio with an explicit source shown as a percentage). What the local validator blocks is unsourced semantic extension, good/bad judgments, frequency of occurrence or causal explanation — not the equivalent format itself;
- Deleting an Analysis only makes the corresponding evidence refs in the session unavailable; it does not delete the session, messages or training facts that have already been confirmed. If the session can no longer continue teaching safely, the teaching flow must return to intake / unresolved rather than guess at substitute evidence.

### 4.3.1 Limited KovaaK score sync and training-stage progression

- v1 integrates exactly one reviewed, versioned course catalog released with the product. It freezes 39 two-stage item pairings, the source course classification and optional exact local ScenarioProfile refs; it is not a second Scenario Registry, and external names cannot substitute for local hashes. External authors, course codes and stage names are internal provenance and are not used as user-facing feature names;
- A Steam Profile URL or 17-digit ID must be explicitly submitted by the user, who must consent to its use. The user may save one normalized Steam ID of their own in the local owner scope for subsequent explicit manual refreshes; it is independent of the Benchmark snapshot, and deleting the connection does not delete existing scores. A temporary Profile submitted in chat exists only as an in-memory binding for the current turn; it is not written into the Benchmark, messages, trace, audit, confirmation or Training Plan, and does not affect the user's historical scores. Neither type of identity may enter LLM Provider requests, Coach context, regular logs, public exports or telemetry; temporary input must be replaced, before it reaches the LLM, with an opaque ref that is valid only within the loopback bridge.
- The KovaaK web backend has no stable public API contract. The sync must set a timeout, fully validate the 39 known, non-duplicated scenarios in each of the two stages, and atomically write the existing `training/scores.json` (benchmark records). If either stage fails, no half snapshot is written, the last successful data is kept, and the availability of Analysis, History or the Coach is not affected;
- The Coach receives only a versioned, de-identified, size-limited score summary: course version, sync time, completion, item names, high scores, item tiers and the order of items to check. Scores only help choose which item or difficulty to examine first; specific movement problems must still come from the current Analysis and the Registry;
- The lower stage still completes teaching through the existing exact Analysis, Training Plan item, execution confirmation and matched retest. Only when a confirmed retest result is produced by a registered improvement policy with exact metric/version/conditions evidence, or when the user explicitly confirms once that a subjective result is improved, may the Coach suggest the corresponding higher-stage item; an arbitrary non-zero delta in a current Analysis metric does not automatically constitute improved/worsened. That suggestion is the next stress test and a new baseline, not a claim that transfer has succeeded;
- When a higher-stage item has no reviewed exact hash / analyzer contract, only an item-name-level suggestion may be displayed; no formal Training Plan item, comparable Analysis or transfer conclusion may be generated. Once exact identity is obtained, the existing 11-field plan item and confirmation continue to be reused; no course-progress state machine is added.

### 4.4 Coach evidence boundary

- L0 raw carriers and private implementation objects (Raw trace, MP4/frames, raw Stats CSV, Performance protobuf, absolute paths, private parser payloads and unknown fields) remain only in the local Runtime/managed artifacts and must not enter Provider requests, Coach tool results, messages, traces, the regular API or logs;
- L1 CanonicalSourceFacts, L2 DerivedEvidence and L3 diagnosis/profile/plan must be versioned, typed and field-allow-listed, and must carry provenance, completeness and limitations; complete normalized facts are not the same thing as raw carriers or future unknown fields;
- L2 must retain all action-level processed event rows defined by the analyzer: for static, every flick/click; for dynamic, every acquisition/click; for tracking, every episode/change/loss/reacquisition or fixed analysis window; for switching, every leave-to-first-outcome chain. They may stay in local artifacts and be consumed through fixed query operations, but must not be reduced to a few representative segments or a whole-run summary; EvidenceSegments are mainly explanation and local video playback anchors;
- Once the user has enabled the Coach and selected a Provider, bounded L1–L3 context/tool results are ordinary Coach turn data, with no added per-Run consent. Owner, capability, budget and audit boundaries are still enforced at the local bridge;
- Under the current contract, MP4 is used only by the local deterministic preprocessor to generate numeric signals/events/confidence; when paired external telemetry is available, the frozen ground-truth sidecar is projected by the telemetry producer into a visual_result of the same shape as the CV output (the preferred path, not via MP4; fail-closed when the alignment receipt has `alignment.accepted != true`), and only if the producer fails and video exists does it fall back to CV. The Coach references EvidenceSegments, and the user plays the local clip in the UI. Any future vision model must have a separate versioned contract that specifies user authorization, restricted clips, Provider, budget, retention and the `model_inferred` boundary.

#### Backend-to-frontend handoff contract

The production frontend consumes only the following versioned backend boundaries; it does not read Analysis-owned artifact files, does not parse raw carriers, and does not duplicate Coach command logic:

- `GET /api/sessions/{analysis_id}`: reads the owner-scoped, validated `AnalysisResult` summary;
- `GET /api/sessions/{analysis_id}/evidence-segments`: reads `frontend_evidence_segments.v1`, which contains safe EvidenceSegment metadata, coverage/confidence/limitations, and `evidence_segment_playback.v1` seek anchors relative to that Analysis's canonical window; it contains no frames, MP4 bytes, paths or parser payloads;
- `GET /api/sessions/{analysis_id}/video`: streams playback only when an owner-scoped managed MP4 is available; the frontend seeks using the relative-millisecond anchors from the previous endpoint;
- `/api/coach/tools/execute`: for use by the Coach bridge only; all evidence drill-down remains constrained by bridge-reachable refs, owner, cursor and budget;
- `POST /api/benchmarks/sync/kovaaks`: manually refreshes the limited KovaaK scores after the user's explicit consent; a failure does not overwrite the last successful snapshot, and the response does not echo the Steam Profile URL or ID;
- `/api/kovaak-connection`: status, setting and removal of the connected account in the local owner scope; public responses do not echo the Steam Profile URL or ID;
- `POST /api/kovaak-connection/refresh`: manually refreshes the limited KovaaK scores using the connected account; having no connection or an upstream failure does not overwrite the last successful snapshot;
- `POST /api/training-plans/{plan_ref}/items`, `POST /api/training-plan-items/{item_ref}/executions`, `POST /api/training-plan-items/{item_ref}/retests`: removed together with dead coach code during the SQLite→JSON rewrite; **they are no longer existing HTTP boundaries**. Training-fact writes are persisted directly by typed native commands registered in coach-runtime: `training_plan.item.add` writes to the items registry in `DATA_ROOT/training/plan.json`, while `training_plan.execution.record` and `training_plan.retest.record` append to `DATA_ROOT/training/history.jsonl`; `GET /api/current-training` is a read-only projection of the training card. These three kinds of training-fact writes currently have no independent confirmation/grant gate (`decideConfirmation` always returns null, and `/v1/confirmations/:ref/decision` returns 404 for any ref); compliance is constrained by the teaching skill's phase contract and prompt discipline. The model must not disguise inference, silence or conversational tone as completed practice, subjective feedback or retest results.

After an Analysis is deleted, the above Analysis/Evidence refs return unavailable/deleted semantics; existing Coach messages, the player portrait and training history are not cascade-deleted.

### 4.5 Coach Knowledge Registry

- The Coach's official knowledge base is a read-only product asset released with product versions and subject to Git review; it is also the default resident knowledge profile and does not belong to any owner, Analysis, conversation or Provider; users can switch knowledge profiles by locally importing third-party knowledge packs (see below), and this does not change how the official profile is released and reviewed;
- At any given moment exactly one versioned Registry (the official profile or the currently activated knowledge pack) is the canonical knowledge source for both the Python and the Pi TypeScript runtimes; maintaining separate copies of the body text in the two languages is prohibited;
- Markdown research, theory, community and prescription materials serve only as source evidence and editorial-review input; at runtime they are not read directly by the model or injected wholesale into the context;
- Analysis result JSON carries only the registry/entry/version/source refs actually used; it does not copy the Registry body text and is not dual-written with static assets;
- Metric definitions, kinematic mechanisms, the scope of applicability of diagnoses, academic research, community cues, prescription/verification, Tracking, and body/tension candidate hypotheses can all enter the Registry, but they must retain the source level, the highest claim, limitations and counterevidence;
- Content on the body, tension, grip, sensitivity and hardware can, absent direct sensors or comparable experiments, only be an `experimental` candidate hypothesis and must not generate a measured/deterministic root cause;
- Registry capability uses a strictly increasing prefix: `explanation_only` → `diagnosis_support` → `candidate_experiment` → `scenario_prescription`. Consumers must explicitly request the capability they need; the Provider may phrase things naturally, but must not promote a low-privilege entry into a diagnosis, experiment or prescription;
- `explanation_only` carries no cue, dose or retest; `candidate_experiment` must carry a reversible cue, a dose guardrail, a matched retest and a stop rule; only `scenario_prescription` may bind an exact local scenario and a near-transfer retest;
- Registry version, schema and entry refs must be explicitly validated and fail closed; changes to an entry's body text, fields or capability semantics must bump `entry_version`, and an existing `knowledge:<id>@<version>` must not be reused; historical v1/v2/v3 remain exactly readable by their original version, and new versions may only be released through the same loader/query API. An online knowledge store / automatic distribution, resolvers and Provider-authored knowledge state remain prohibited — third-party knowledge packs are only imported locally by the user and do not enter any online catalog or silent distribution (see below);
- Third-party knowledge packs and the official profile form a "profile" switch: exactly one knowledge profile is active at any time, and activation means wholesale replacement — the materialized knowledge artifacts are rebuilt as a whole directory from that pack's registry (and its mapping, if any), with no layering, merging or per-entry mixing; when the activation config is missing, corrupted or points to a bad pack that fails validation, it fails closed back to the official profile and leaves a user-visible fallback record. The local contract for the pack format, manifest and import validation is frozen by [`sdk/knowledge-pack/SPEC.md`](../sdk/knowledge-pack/SPEC.md);
- The scenario registry (`knowledge/scenarios/`, the measurement contract: hash → allowed_analyzers / allowed_metric_families) is not replaced by knowledge packs and is always official; `scenario_prescription` entries in third-party packs may only reference scenario refs already reviewed in the official scenario registry, and must not invent their own scenario profiles;
- The official diagnostic rules are carried by versioned mapping data under `knowledge/mapping/` + evaluation by a deterministic engine; the built-in Python rules from before the migration are frozen as a fallback: they only guarantee that the analysis loop is not interrupted when the mapping is missing or corrupted, they no longer evolve, and threshold and rule adjustments change only the official mapping data;
- The mapping vocabulary freeze commitment has two tiers: `signals` / `metric_keys` / `observation_refs` are a hard contract with third-party authors — add only, never change or delete; a rename or deletion is breaking; `limitation_tokens` / `row_fields` / `row_classifications` / `row_filters` are product-owned and only referenced by authors; product-side renames or deletions are handled explicitly as breaking changes, with no silent drift;
- A new `analysis_result.v2` issue may carry an `observation_ref` and a paired `knowledge_registry_version` / `knowledge_entry_refs`. A producer may only reuse observation refs already declared in the Registry; local observations without exact coverage can still be displayed, but do not obtain authorization for Coach teaching or Training Plan writes;
- The Coach resolves preferentially by exact version, a single entry ref and the observation ref; an explicit `metric:*` serves only as a consistency check. Unknown, deactivated or mismatched references fail closed; historical signals lacking refs may only be displayed as legacy data and cannot be used to compile a new prepared Training Plan item;
- Analysis does not copy the Registry's definition/cue/dose/retest body text. After obtaining Registry content that passes the capability check, the Provider may rephrase it naturally, but must not raise its capability or generate new knowledge refs;
- The first version only allows bounded deterministic retrieval based on explicit topic/signal alias/metric/use; embeddings, online search or LLM similarity must not trigger a formal diagnosis.

## 5. Coach Agent Runtime

The Coach runtime is based on the in-project Pi source baseline; it is maintained and productized directly by Aiming Cookie and is not constrained by ongoing compatibility with upstream.

Boundaries:

- It queries, creates, modifies and executes the capabilities available to the current local profile through stable product commands shared with the UI; the Coach is not a read-only projection, and must not bypass local ownership, capability or confirmation policy;
- The Coach has overall judgment authority over diagnosis: it should be able to inspect the coverage, condition distribution, supporting evidence and counterexamples of the complete processed event table, and explicitly accept, downgrade or reject the rule layer's candidate diagnoses; it does not have the authority to recompute formal metrics, and cannot write chat inferences back as measured facts;
- Tool calls, failures, confirmations and result localization must produce visible events;
- The only body-text source for knowledge retrieval is the versioned Registry. At runtime it is materialized as `DATA_ROOT/knowledge/index.json` and `knowledge/entries/`; the Coach uses a restricted `read` to locate entries by the index's signals / metric_refs / topics and then reads the full entry text; no second knowledge store is set up, and research Markdown is not injected wholesale into the context. The Python-side `query_registry` scored matching **is not a conversational retrieval path** — it only generates deterministic knowledge-reference annotations on the analysis-artifact side (static references in the diagnosis and narrowing of the expected_entry_ref for family candidates), consumed by the overview and by regression tests; the two are a division of labor of "model-chosen retrieval + local deterministic annotation", not dual-track retrieval;
- General coding-agent permissions must not be exposed to product users without bounds;
- workspace, filesystem, shell, network and secret permissions follow least privilege;
- Without an LLM, or when the Coach is unavailable, the deterministic diagnosis loop remains complete.

### 5.1 Product command authority

- Registered product operations that the user's current message explicitly and unambiguously requests (including consequential operations such as deletion) are executed directly; no second confirmation is added just because the operation has consequences;
- Consequential operations that the Coach proactively infers or proposes, but that the user's current message did not explicitly request, must first have their impact explained and obtain confirmation;
- Command handlers independently perform ownership, capability, state transition, stable-ref reachability, idempotency and audit checks;
- secret/credential input, OAuth/device-code interaction, system/privacy permissions, file selection, real-world training and subjective facts do not enter Agent execution; they can only be received by the trusted UI, with the Coach waiting for verification;
- The Coach may use restricted file tools to read and write the current `DATA_ROOT` (`read` / `ls` / `edit` / `grep` / `find` / `write` for non-managed files); it must not escape to arbitrary paths, nor use `write` to rewrite managed product state (training plans, teaching sessions, scenario memory, calibration, peripheral configuration, KovaaK connection). Such state must go through registered typed product commands. On top of this, the product registers the general-purpose tool `bash` and the networking tools `web_search` / `fetch_page` (decided 2026-10-10: accepted as a legitimate tool surface at the local single-user security scale). The resulting known, accepted exposure: `bash` can read any file on the host (including the plaintext Provider key and member JWT in `config/provider.json`, whose plaintext persistence is itself the local-first trade-off accepted in §5.2), and `fetch_page` can send HTTP to any address — both are treated at the scale of a local single-user desktop app, with no cloud-service-grade isolation; arbitrary Tauri invoke and simulated input remain unregistered.

The Guidance layer only performs deterministic product orchestration (guiding the user to the correct UI control, pre-filling non-sensitive values, waiting for and verifying state); it is not a second Agent runtime.

### 5.2 Provider, model and authentication

Whether the Coach is available depends on whether the current local profile has selected and connected a working LLM Provider/model. A Provider may require no authentication, or may require an API key, OAuth, device-code or another authentication method supported by Pi; authentication takes place only between the user and the model service.

Stable boundaries:

- The pinned Pi built-in provider/model catalog is the product catalog; Aiming Cookie does not maintain a second provider/model allow-list, and every built-in supported by Pi must be dynamically exposed and wired up as a selectable option; on top of this, the selectable set of the built-in profiles adds a "discovery layer": a built-in Provider with configured credentials uses those credentials to read its official `/models` in real time, and the discovered ids are persisted to the local `config/discovered-builtin-models.json` and merged into the catalog (metadata is still inherited by id from the pinned Pi catalog; ids not found get default capabilities); this does not constitute a second, manually maintained allow-list (decided by Diandian [TN: 点点 "Diandian" is the project founder's nickname] on 2026-10-10; a magpie-style dynamic list);
- Beyond the sources above, the product catalog has one fixed injected official membership profile, `Aiming Cookie (Recommended)` (`aiming-cookie-relay`; contract frozen 2026-09-19, implemented in WP-C; retroactively documented 2026-10-11): a JWT is obtained through browser login + deep-link ticket exchange and stored in that profile's credential (following the existing plaintext local contract of `config/provider.json`; the frontend never touches the JWT plaintext at any point); AI requests are always sent to member-gateway's OpenAI-compatible membership endpoint, with the model locked to `deepseek-v4-flash`; membership entitlements (subscription/quota pool/trial) are as delivered in real time by the accounts Worker's `/api/me`, and must not be inferred from the JWT contents or the URL. This profile is a parallel supply option, not a trimming of the built-in catalog nor a second allow-list; the old official relay's per-key-billed balance endpoint has been retired into a `@deprecated` compatibility path, and the membership profile's quota is now delivered by `/api/me`;
- Custom profiles use an explicit `OpenAI-compatible` or `Anthropic-compatible` protocol and store at least the provider name, base URL, API key configuration state and model ID; the protocol must not be guessed from the URL text. The Anthropic-compatible base URL is the service root, and Pi is responsible for appending the `/v1` path; a trailing `/v1` in historical input is normalized to the root on save and at runtime. Before connecting, the model list may be read briefly using the corresponding protocol, but the API key must not enter public responses, logs or browser storage; the selected provider/model of the current owner/profile is the local canonical selection;
- As a local-first trade-off, API keys may be persisted in plaintext in the app-owned local `config/provider.json`; an OS secure store may be a later enhancement, but it is not a prerequisite for implementation or release;
- The UI/API allows set/replace/delete/read of credentials; in the local app the API key can be read back so that the user can confirm the configuration. States such as `configured`, `auth_mode`, `credential_source`, `needs_reauth` and `last_test` are still returned;
- The completion write of an auth/refresh operation to the credential state must be bound to the revision at the time the operation started; neither a successful credential nor a failure `needs_reauth` flag from an old operation may overwrite or pollute a new credential that the user subsequently substituted;
- `LLM_PROVIDER` is retained only as a legacy-environment compatibility entry point and must no longer act as the source of truth for provider/model; migration must preserve explicit selections and must not silently rewrite the obsolete `deepseek-chat` into another model;
- An active Coach turn may only use the owner's currently selected local profile; the Analysis worker must not load a Provider or generate narration; the new `analysis_result.v2` retains only a `not_requested` / `null` compatibility envelope, and old v1/unversioned narration remains readable; the fixed DeepSeek unit-price estimate, `LLM_DAILY_BUDGET_CNY` and the legacy `llm_cost_cny` must not gate or account for selected-provider requests, unless a provider-specific usage/currency contract is established first in the future;
- The provider/model catalog, API key/ambient auth, OAuth/device-code, and OpenAI-compatible / Anthropic-compatible calls are carried by Pi's provider/model/auth abstraction; Aiming Cookie is responsible for local profile/credential persistence, owner/profile selection, the turn/sidecar bridge, readiness, migration, error presentation and redaction;
- A tested selected Provider must exist at first onboarding and before each Analysis is created; when later Provider requests fail, saved records are kept, and the Coach shows the error and guides the user to fix it in Settings, without switching to local Provider-less analysis; Provider-to-Provider fallback is not enabled for now;
- The Pi coding-agent and general workspace tools belong to a separate capability boundary and are not automatically registered or exposed just because the Pi provider/runtime is adopted; the product only registers an explicitly signed-off set: restricted app-data file tools, typed product commands, and `bash` / `web_search` / `fetch_page` (see §5.1, decided 2026-10-10);
- First launch takes non-skippable Provider onboarding as its main path; the Provider, and authorizing and enabling Windows Raw Input/window replay capture, are all hard gates for entering the main workspace. A later Provider failure does not fall back to onboarding; the Coach conversation provides the error and a Settings recovery entry point.

### 5.3 Coach explanation rich-presentation contract (coach_presentation.v1, 2026-10-28)

Coach replies may carry restricted rich UI segments (Generative UI; for the product semantics see PRD §7, Phase B). Stable contract:

- **Format and splitting**: the model outputs DSL in the body text as a ` ```openui-lang ` fenced block (OpenUI's official inlineMode), mixed with text; it is projected directly from the raw reply, without introducing a `]]>openui:` host wrapper line. The sidecar's display normalization (`normalizeUserFacingText`) does not apply to openui segments — the segments are first cut out by a **stateful splitter**, and the existing normalization and secret redaction are applied only to the text segments; the DSL is exempt only from formatting cleanup, not from redaction, budgets or component restrictions. The splitter and the frontend use the same frozen grammar fixture (CRLF, unclosed fences, fence-like text and similar language identifiers must not be misrecognized).
- **Presentation projection**: the presentation boundary consumed by the UI is `coach_presentation.v1`: `{schema_version, message_id, run_id, revision, generation_status, cause?, segments}`; `generation_status ∈ streaming|completed|stopped|interrupted|failed` (the generation status, which is not the same as successful rendering in the frontend); a segment is `{id, kind:"text", text}` or `{id, kind:"openui", library_id, library_version, source}`. Every update transmits a full snapshot, `revision` increases monotonically, and an old revision must not overwrite newer state; the four paths — SSE, polling, completion response and history replay — use the same projection semantics. The model's raw output is still persisted as a whole to JSONL, and historical messages require zero migration.
- **Component deny-list (library contract; on 2026-11-02 Diandian decided to flip it from an allow-list regime to a deny-list regime)**: the frontend registers **all display components** of the base library (@openuidev/react-ui genui-lib) — the entire chart family (Bar/Line/Pie/Scatter/Area/Radar/HorizontalBar/Radial/SingleStackedBar + Series/Point/Slice), tables, tabs, accordions, steppers, tags, lists, the card family, the Image trio, the form-input family, Modal, etc. — and new safe components added upstream take effect automatically; the only banned component = `MarkDownRenderer` (it renders arbitrary HTML/scripts, and this app's webview holds the Tauri IPC bridge while the CSP does not restrict script-src, so an injected script is equivalent to taking over the application). Three restricted override components must be kept: Markdown presentation in TextContent/Callout goes through the frontend sanitizer (the CoachMessageText restricted node tree, not via MarkDownRenderer), and Button/IconButton only carry `@ToAssistant` actions. `library_id + library_version` are still driven from a single constant source for prompt generation and transport validation. Zero iframes (a sandboxed rendering origin is the proper solution for future fully open HTML, to be scoped as a separate project), CSP unchanged. The action layer is unchanged: the host onAction only recognizes continue_conversation, Query/Mutation statements are rejected by the rendering state machine (read/write boundary = user gesture), and @OpenUrl/@Run/@Set/@Reset/$binding are not included in the model guide. On the dependency side, @openuidev/react-lang and react-ui must resolve to a single React instance and a single react-lang instance.
- **Budget**: a single UI segment ≤64 KiB; by default 1 openui segment per reply and ≤2 charts; exceeding the limits is not silently dropped — truncation/rejection must be presented with a cause. The existing text-truncation budget of the streaming display pipeline must not break legitimate segments (openui segments use an independent budget; see the agent-runs partial handling).
- **Failure presentation and diagnostics** (decided by Diandian 2026-10-28): generation status and rendering status are kept separate. cause distinguishes at least `parse_error / unknown_component / render_error / unsupported_library / budget_exceeded / process_interrupted / stopped`; the interface keeps the valid content plus a brief, neutral notice, without piling technical errors onto the user. Development diagnostics must record the session, message/run/segment, revision, library version, generation/rendering status, failure stage and a stable error code, written to the existing local `logs/frontend.log` and exported with the diagnostic bundle; DSL, user body text, credentials and raw exception content are not recorded. Unfinished content interrupted by a process restart must not be presented as a final result; displays of old snapshots must be marked incomplete. The frontend maintains a local rendering state `rendering|ready|degraded|failed`; client-side rendering errors must not masquerade as sidecar generation failures.
- **Action permissions**: `@ToAssistant` is "a user gesture initiating a new turn" — a click goes through the existing message-sending flow with user-confirmation semantics, carrying the provenance marker `{schema_version:"coach_ui_action.v1", interaction_id, message_id, segment_id, kind:"to_assistant", message}`; it is not a general-purpose action bus and must not directly execute product commands. Buttons are disabled in the streaming/degraded/interrupted states; history replay does not auto-execute actions; `@OpenUrl`, @Run/@Set/@Reset, Query/Mutation and the action context are not opened up (input controls such as forms can be rendered, but their submission surface will be opened as a separate project when the action layer is extended).
- **Data honesty**: UI segments may only carry analysis data the Coach has already read; chart numbers share the same source as the text explanation and keep their units and definitions; using DSL expressions to recompute formal metrics or to generate new measurement conclusions is prohibited. The acceptance endpoint is reconciling the final presentation on the user path against the official data, not merely testing that rendering succeeds.

## 6. Local ownership and security

- Desktop local data belongs by default to the current OS user/local profile; the internal `owner/profile` fields express local data isolation and stable references and do not represent a cloud user identity;
- Windows Raw Input is off by default; enabling it for the first time requires an explicit opt-in and an explanation of the capture scope;
- Raw Input permits only relative mouse input within the KovaaK process gate; it must not capture the keyboard, absolute desktop coordinates or background input from other applications;
- Automatic screen recording may only capture the KovaaK application window; it must not capture the full desktop, other application windows or system notifications;
- The automatic video main path must keep the WGC surface, color conversion and hardware encoding within the GPU path; it degrades independently when hardware encoding is unavailable, the adapter does not match or the video queue has backpressure; when both levels of hardware encoder enumeration (global and capture-adapter LUID) are empty or unsuitable, the automatic path degrades in a controlled manner to a third level, software encoding (Microsoft H264 Encoder MFT, SYNCMFT|SORTANDFILTER) — the encoder path is recorded in the diagnostic bundle, the replay buffer stays bounded, and the known limit is an encoding tail latency of about 267 ms; beyond this, it must not silently fall back to any other sustained CPU encoding;
- Raw Input traces, MP4, raw CSV/protobuf and private parser payloads do not enter Provider requests or regular logs; the Coach may only consume the bounded normalized results returned by the local broker within the L1–L3 contract;
- Exposure of the Desktop loopback API is restricted by host/origin; on each launch Tauri generates a random, high-entropy, launch-scoped token (`AIMING_COOKIE_DESKTOP_TOKEN`), which is not persisted and not written to regular logs;
- Web previews may only be accessed in controlled environments; external VPN/SSO/proxy access control is not dressed up as a product account;
- All artifact, Coach and History reads/writes uniformly validate the local profile, stable references and capability;
- Provider secrets do not enter AnalysisResult, Coach context/messages, regular logs, diagnostics or exports. The app-owned local `config/provider.json` is persisted in plaintext under the local-first contract, and the API key can be read back so that the user can confirm it. OAuth/API key state must be recoverable and auditable.
- Queries, navigation and registered product operations that the user explicitly requests in the current instruction may be executed directly, without adding a second confirmation because of a deletion, overwrite or other consequential classification;
- Consequential operations that the Coach proactively infers or proposes, but that the user's current message did not explicitly request, must first have their impact explained and obtain confirmation;
- credential/secret input, Provider OAuth/device-code interaction, system and privacy permissions, file selection, real-world training and subjective facts are not registered as Agent-executable operations; they can only be received by the trusted UI, with the Coach waiting for verification; all Agent operations and guidance results must retain safe, auditable results.

## 7. Operations and observability

The stable release baseline should cover:

- Lifecycle management of the API, worker, Coach runtime and Desktop child processes;
- liveness/readiness;
- Structured logs with correlation ids;
- queue depth, running age, failure, duration, disk usage;
- Recovery from stale jobs, partial imports, orphan workspaces and runtime crashes;
- Capture Coordinator / Run Finalizer status, incomplete capture data, disk usage by type;
- Separate counting of process detection, window capture, Raw Input, Stats/Performance, finalization/alignment, CV, storage, Coach, LLM, Provider auth and local capability errors;
- Layered Gates for core/backend/frontend/Desktop/real footage/E2E.

Specific current gaps and the latest verification results are written only in `PROGRESS.md`.

## 8. Evolution constraints

Ordering principles:

1. First ensure that the Capture Coordinator, after-the-fact Run finalization from Stats/Performance, Raw/MP4 Run-owned evidence, user selection and manual storage management are reliable; then freeze unified time, scenarios, normalized evidence and the bounded Coach broker, and wire up the dedicated analyzers for static/dynamic clicking, continuous tracking and target switching;
2. Complete the full Pi catalog, selected provider/model, local credential persistence, the Provider authentication methods supported at initial launch and first-time onboarding; then restore the user-reachable analysis workspace, training-record selection, video/data linkage, full Provider Settings and the Coach sidebar; OAuth/device-code can be integrated later and does not block the initial-launch loop;
3. Freeze and implement the recovery contracts for source unavailable, Run/trace deletion, import/delete/runtime crash, etc.;
4. Complete Desktop packaging, Windows real-machine verification, static Landing/release distribution and the release chain;
5. Complete the cross-family quality, fixture, real-Run and Coach-usefulness Gates; movement aiming without movement telemetry continues to remain outcome-only;
6. Explicit export/import, cross-platform capture, peripheral recommendations, future vision models and long-term hardware expansion are rolled out after the core loop has been validated.

UI redesigns, the Desktop shell or remote services must not be used to mask local data lifecycle problems; nor may the recommendation ecosystem, future vision models or long-term platform expansion block the complete Coach loop at initial launch.

## 9. Document relationships

- The PRD determines product goals and scope; this document only expands on the system contracts.
- The Roadmap determines implementation order and release Gates; Progress records the current facts.
- Design materials and historical plans serve only as optional references; they do not authorize executors, nor do they constitute development-process gates.
- Code and tests can prove "what has been implemented", but cannot silently modify the long-term boundaries defined in this document.
