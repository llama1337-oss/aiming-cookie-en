# telemetry_capture — KovaaK's Target Ground-Truth Capture Tool

> Status: **In-repo, wired up (2026-09-06).** This directory was copied wholesale from the research workspace `Desktop\FPSAimTrainer\analysis\external\` (maintainer decision: capture tools ship with the product; copied, not moved, so the research workspace workflow and RUNBOOK paths are unaffected).
> The desktop backend `webapp/backend/telemetry_capture_service.py` starts all three channels as persistent sidecars at runtime (each script supports `--wait` / re-attach so they activate as soon as the game appears). After the game exits, the backend automatically runs the cleaner to split rounds and merge sidecars into the managed `cleaned` root; if no watch root is configured, it defaults to that root. Kill switch: `AIMING_COOKIE_TELEMETRY_CAPTURE=0` disables the whole subsystem. Diagnostic snapshot lives at `diagnostics/telemetry-capture.json`.

## What it is

Pure external `ReadProcessMemory` to read KovaaK's target/camera telemetry — zero injection, zero writes to the game, zero crash risk — combined with an OS Raw Input logger. Output is a cleaned-round directory consumed by the Aiming Cookie external telemetry importer (the `ExternalTelemetryRun` pipeline described in `EXTERNAL_TELEMETRY_IMPORT.md`). Windows only, Python 3.9+, **stdlib-only dependencies**.

## Pipeline and entry points

```text
target_poll2.py --run    Target telemetry (channel A, ~50 Hz)  → target_poll_out_<ts>.jsonl
camera_probe.py --run    Camera / POV       (channel B)         → camera_probe_out_<ts>.jsonl
camera_probe.py --calibrate   L2 runtime self-calibration (run this after a game update)
input_logger.py          OS Raw Input       (channel C, ≥500 Hz) → input_log*.jsonl
cleaner.py               Round-splitting                         → cleaned/<src>/round_NN.jsonl + rounds_index.json
merge_channels.py        Merge camera/input sidecars into round dirs → views_NN.jsonl / inputs_NN.jsonl / merge_manifest.json
reoffset.py              8-item offset health check (run after a game update)
```

Upstream format contracts: `FORMAT.md` (cleaned v2), `SIDECARS.md` (sidecars).  
Version / offset recovery runbook: `RUNBOOK_OFFSETS.md`.

## Offset versioning obligation (important)

`offsets.json` selects the offset table by SHA-256 of the KovaaK's main executable. Resolution follows a four-level chain (`offset_resolver.py`, in effect since 2026-09-12):

1. **Bundled table** `offsets.json` — hand-curated, ships with the repo/package.
2. **User cache** `offsets.local.json` — written after a successful auto-locate; the desktop service points this to `DATA_ROOT` via `AIMING_COOKIE_OFFSETS_CACHE`. The bundled table in a packaged build is read-only.
3. **Cloud table** `https://offsets.aimingcookie.com` — ac-offsets Worker, read-only, hand-curated, updated by redeployment. 3-second timeout; silently falls through on failure. Disable with `AIMING_COOKIE_OFFSETS_URL=0`.
4. **Runtime auto-locate** of `GUObjectArray` — main-menu-state signature scan + FName probe pass rate ≥60% acceptance threshold; writes to the user cache on success.

**Invariant: never silently guess offsets.** If level 4 fails its acceptance criterion, or the whole chain fails (e.g. the game is not running), the tool fails fast and points to `RUNBOOK_OFFSETS.md`. The auto-derived table only contains `GUObjectArray` (class slots are not on the main recording path). If slots are missing, `tp1.calibrate` errors out and refers back to the runbook. Major engine updates (where L1/L2 auto-scan also fails) still require manual re-extraction per `RUNBOOK_OFFSETS.md` §3 (target ≤30 minutes; done twice in practice: 2026-09-01 and 2026-09-12).

## Intentionally not copied

- All capture output (`*_out_*.jsonl`, `input_log*.jsonl`, `rec_cam*.log`, `cleaned/`, `validation_*`, etc.) — runtime data, not committed to the product repo.
- Research snapshots (`_a2_calib_*`, `_a2_watch_anchors.json`, `thunk_map.json`, `_fix0830_snapshot/`) — no runtime code references.
- Offline research tools (`restart_marker.py` and its `analysis/perf/perf_probe` dependency, `sce_bb.py` and `scenario_meta/`, `target_poll.py` v1, `ai_input.py` SendInput injection tester, census/dump/enum/gvas archaeology scripts).
