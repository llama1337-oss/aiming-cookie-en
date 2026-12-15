> **[Translation]** Unofficial English translation of [`telemetry_capture/README.md`](https://github.com/Clickist/Aiming-cookie/blob/main/telemetry_capture/README.md) (Clickist/Aiming-cookie, branch `main`, fetched 2026-12-14). Structure, code blocks, file names and identifiers are kept as in the source; relative file references resolve against `telemetry_capture/`. `[TN: …]` marks translator notes that are not part of the original.

# telemetry_capture — KovaaK's target ground-truth capture tool

> Status: **committed to the repository and wired in (2026-09-06)**. This directory was copied wholesale from the research workspace
> `Desktop\FPSAimTrainer\analysis\external\` (decided by Diandian [TN: 点点 "Diandian" is the project founder's nickname]: the capture tools are distributed with the product;
> copied rather than moved, so the research-workspace workflow and the RUNBOOK's original paths are unaffected).
> The desktop backend `webapp/backend/telemetry_capture_service.py` launches the three channels as resident processes for as long as the runtime is running
> (the scripts have built-in `--wait`/re-attach, so capture starts as soon as the game appears); after the game exits, the cleaner automatically splits the capture into rounds +
> merges the sidecars into the managed cleaned root; when the watch root is not configured, it automatically points to that root. Safety valve:
> `AIMING_COOKIE_TELEMETRY_CAPTURE=0` disables it entirely; the diagnostic snapshot is at
> `diagnostics/telemetry-capture.json`.

## What it is

Purely external `ReadProcessMemory` reading of KovaaK's target/camera telemetry (zero injection, zero writes to the game,
zero crash risk), combined with an OS Raw Input logger, producing the cleaned round directories consumed by Aiming Cookie's external
telemetry importer (the ExternalTelemetryRun pipeline described in `EXTERNAL_TELEMETRY_IMPORT.md`). Windows-only, Python 3.9+, **standard-library dependencies only**.

## Pipeline and entry points

```text
target_poll2.py --run         Target telemetry (channel A, ~50Hz)               → target_poll_out_<ts>.jsonl
camera_probe.py --run         Camera/POV (channel B)                            → camera_probe_out_<ts>.jsonl
camera_probe.py --calibrate   L2 runtime self-calibration (run this first after a game version change)
input_logger.py               OS Raw Input (channel C, ≥500Hz)                  → input_log*.jsonl
cleaner.py                    Clean and split into rounds                       → cleaned/<source>/round_NN.jsonl + rounds_index.json
merge_channels.py             Merge camera/input sidecars into the round dir    → views_NN.jsonl / inputs_NN.jsonl / merge_manifest.json
reoffset.py                   8-item offset health check (the verdict tool after a game update)
```

Upstream format contracts: `FORMAT.md` (cleaned v2), `SIDECARS.md` (sidecars).
Version offset recovery runbook: `RUNBOOK_OFFSETS.md`.

## Version maintenance obligations (important)

`offsets.json` selects the offset table by the sha256 of KovaaK's main program exe. Resolution goes through a four-level chain
(`offset_resolver.py`, since 2026-09-12):

1. Bundled table `offsets.json` (manually curated, distributed with the repository/package);
2. User cache `offsets.local.json` (written after a successful automatic location; the desktop service points it at DATA_ROOT via
   `AIMING_COOKIE_OFFSETS_CACHE`, because the table embedded in the packaged build is read-only);
3. Cloud table `https://offsets.aimingcookie.com` (ac-offsets worker; read-only, manually curated,
   table embedded in the script — an update = a redeploy; on a 3-second timeout or failure it silently yields to the next level; `AIMING_COOKIE_OFFSETS_URL=0`
   disables it explicitly);
4. Runtime self-location of GUObjectArray (signature scan in the main-menu state + acceptance requires an FName probe readability rate ≥60%;
   once passed, it writes the user cache).

**Invariant: never silently guess offsets** — if level 4 does not meet the acceptance criteria, or the whole chain fails (e.g., the game is not running),
it still fails fast and points to `RUNBOOK_OFFSETS.md`. The auto-derived table contains only the GUObjectArray required for recording
(class slots are not on the recording main path); when they are missing, `tp1.calibrate` reports an error pointing back to the runbook. Major engine-level updates
(where the L1/L2 self-scans also fail) still require offsets to be re-derived manually per `RUNBOOK_OFFSETS.md` §3 (target ≤30 minutes;
done for real twice, on 2026-09-01 and 2026-09-12).

## Content deliberately not copied

- All capture artifacts (`*_out_*.jsonl`, `input_log*.jsonl`, `rec_cam*.log`, `cleaned/`,
  `validation_*`, etc.) — runtime data, not committed to the product repository;
- Research snapshots (`_a2_calib_*`, `_a2_watch_anchors.json`, `thunk_map.json`,
  `_fix0830_snapshot/`) — not referenced by any runtime code;
- Offline research tools (`restart_marker.py` and its `analysis/perf/perf_probe` dependency,
  `sce_bb.py` and `scenario_meta/`, `target_poll.py` v1, the `ai_input.py` SendInput
  test injector, and "archaeology" scripts such as census/dump/enum/gvas).
