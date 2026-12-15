> **[Translation]** Unofficial English translation of [`README.md`](https://github.com/Clickist/Aiming-cookie/blob/main/README.md) (Clickist/Aiming-cookie, branch `main`, fetched 2026-12-14). Structure, tables, code blocks, identifiers and link targets are kept as in the source; relative links resolve against the repository root. `[TN: …]` marks translator notes that are not part of the original.

<div align="center">

<img width="96" src="design/opendesign-landing/logo.png" alt="Aiming Cookie logo" />

# Aiming Cookie

**An AI aim coach for FPS that runs locally**

[![License](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Release](https://img.shields.io/badge/release-v1.3.2-green.svg)](https://aimingcookie.com)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-0078D6.svg)](#quick-start)
[![Website](https://img.shields.io/badge/website-aimingcookie.com-FF6B2C.svg)](https://aimingcookie.com)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](docs/DEVELOPMENT.md)

**Simplified Chinese (original)** · [English](README.en.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="design/opendesign-landing/hero-shot-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="design/opendesign-landing/hero-shot-light.png">
  <img width="820" alt="Aiming Cookie main interface: Coach conversation, video timestamps and data citations" src="design/opendesign-landing/hero-shot-dark.png">
</picture>

| ⬇️ [Download the latest version](https://aimingcookie.com) | 🚀 [Quick Start](#quick-start) | 📚 [Development docs](docs/DEVELOPMENT.md) | 🧩 [Knowledge Base SDK](sdk/knowledge-pack/SPEC.md) |
| :---: | :---: | :---: | :---: |

</div>

---

For serious trainers on KovaaK's FPS Aim Trainer: by the time you finish a run, it has already gone through your mouse trajectory, in-game telemetry, kill records and recording, and can tell you where things went wrong, how many degrees you were off, and what to practice next.

No scoring, no mysticism — all evidence comes from your own machine, and both the analysis and the data stay local.

## 🆕 Knowledge Base SDK now open (2026-09-20)

The Coach's aiming knowledge is no longer limited to the one official set. We have turned the entire knowledge system into a **replaceable open format**: if you know aiming — a coach, a video creator ("UP主", i.e. a Bilibili uploader), a hardcore player — you can package your own knowledge as a "knowledge pack"; once imported into Aiming Cookie it **replaces the official knowledge base wholesale**. What the Coach teaches and which training it recommends will follow your system entirely; the official knowledge base always remains the built-in default profile — switch back in one click, broken packs automatically fall back, and analysis is unaffected.

- Want to build your own knowledge base: start from the [Knowledge Base SDK specification](sdk/knowledge-pack/SPEC.md) ([English](sdk/knowledge-pack/SPEC.en.md)); tweak the [template pack](sdk/knowledge-pack/template/) a little and it is ready to import
- Data reference documentation: what data AC collects, where it comes from and what it reflects, spelled out category by category — the prerequisite for writing "data → symptom" mapping rules ([Chinese](sdk/knowledge-pack/docs/data-reference.md) / [English](sdk/knowledge-pack/docs/data-reference.en.md))
- The official diagnostic rules ship with the product in the same format (`knowledge/mapping/`) and are the best reference sample; a validator CLI is provided with the repository

---

## Why we built this

Aiming tools on the market come in only two kinds: **data dashboards** (they give you KPS/hit rate, but don't tell you why) and **feel-based coaching** (it can tell you why, but it can't see your data).

Aiming Cookie's position is: **a coach must look at the evidence first, and only then speak.** It breaks a training run down into four streams of evidence, measures them with a deterministic pipeline, uses a vision pipeline to "see" the targets, and finally has the LLM coach teach with those facts in hand — every judgment can be traced back to concrete data, and whatever it cannot speak to, it simply does not know.

## How it works

```
You play a run of KovaaK
      │  (fully automatic, no action required)
      ▼
┌───────────────────────────────────────────────┐
│  Multi-source evidence capture                │
│  In-game telemetry · Stats kill table ·       │
│  Performance counters · Raw Input trace ·     │
│  Recording                                    │
└───────────────────────────────────────────────┘
      ▼
┌───────────────────────────────────────────────┐
│  Deterministic analysis + general vision CV   │
│  Kinematic metrics · target detection ·       │
│  hit determination · offset vectors ·         │
│  switching rhythm · tracking error            │
└───────────────────────────────────────────────┘
      ▼
┌───────────────────────────────────────────────┐
│  AI Coach explanation                         │
│  Reads real data → points out problems →      │
│  @ video clips → gives training advice →      │
│  records progress                             │
└───────────────────────────────────────────────┘
```

## Core capabilities

### 🎯 Millisecond-level telemetry — the core differentiator

A score panel only tells you "how well you played"; telemetry can answer "what actually happened in the scene and with your hand":

- **Fully automatic capture**: the KovaaK kill table, score counters, in-game telemetry and window recordings are ingested automatically with each run — available as soon as you finish; source files are fingerprint-verified, so even a single changed byte will be detected
- **Complete ground truth for targets**: when each target appeared, where, how it moved, how big it was, when it was destroyed — all from the game's own data, not estimated from the picture; sizes are taken directly from the scenario definition
- **Windows Raw Input** (opt-in authorization): the real, OS-level mouse signal at a 1 ms sampling rate — not an approximation interpolated in-game
- **Metrics computed directly from ground truth**: hit/miss for every shot, angular error at the moment of the kill, tracking-error curves, target-switch time — derived directly from "target ground truth + native input"; hit determination treats telemetry as authoritative, and angular measurement is precise to the sub-degree level
- **One shared millisecond timeline**: all evidence is mutually aligned, so every second the Coach points to lines up with the footage

### 👁️ General-purpose vision analysis — a fallback and supplement that can see the targets

For runs where telemetry is unavailable (old saves, special scenarios), the vision pipeline can independently reconstruct evidence from the recording:

- **Full scenario coverage**: the four major categories — static clicking (flicking / target clicking), dynamic clicking (moving targets), switching (target switching) and tracking — with no pre-configuration required for any map
- **Zero training, zero model files**: based on a closed three-shape prior (KovaaK targets are only spheres / vertical capsules / humanoids) + a color hypothesis set that automatically discovers the target color; pure traditional CV, deterministic and reproducible
- **Behavioral details**: picture-level evidence such as the shape of crosshair-correction movements and target-switch trajectories, which can be cross-checked against telemetry
- **Honest degradation**: every run carries quality gates (target-color confidence, kill-pairing rate, coverage); for runs it cannot make sense of (e.g., fireworks-particle scenarios) it never fabricates visual conclusions

### 🧠 Evidence-driven AI Coach

After you connect your own LLM Provider (OpenAI-compatible protocol), or use the official Aiming Cookie hosted service (during the closed beta):

- **Explanations grounded in facts**: the Coach reads analysis evidence (metrics, events, distributions) through controlled tools rather than relying on the model's guesswork; terminology follows a community-reviewed glossary (it uses the Chinese community terms 甩枪 / 停稳 / 转火 — "flick" / "settle" / "target switch" — and does not say the English loanwords "flick/settle")
- **@ video review**: when the explanation says "watch your correction in these 3 seconds", click the @ marker to jump straight to that moment in the recording
- **Training loop**: generate a training plan from the diagnosis → track completion → retest and compare progress
- **Direct scenario launch**: one-click search of the official KovaaK scenario library (170,000+ scenarios); once you confirm a recommended scenario, KovaaK is launched directly so you can start practicing
- **Local knowledge base**: built-in structured knowledge on aim theory, interpreting KovaaK data, choosing peripherals (mouse/mousepad) and more; before teaching, the Coach must consult the knowledge base first, and if it can't find something it says so plainly
- **Long-term perspective**: cross-run trends and historical comparison are part of the Coach's job — you don't have to dig through old records

### 🔒 Local-first privacy model

- Single-user desktop app: runs, analyses, conversations and knowledge all stay on this machine, stored as JSON files (`%APPDATA%`) that are human-readable and can be backed up
- There are only two kinds of automatic network access: version update checks, and fetching the KovaaK version-adaptation table — neither involves your training data [TN: the "version-adaptation table" is the memory-offset table; per `telemetry_capture/README.md` its cloud copy is served from `https://offsets.aimingcookie.com`]
- All other network access is up to you: model traffic is sent only to the Provider you configured yourself (or to the official hosted service during the closed beta); diagnostic bundles are only sent when you manually click "Upload"

## Interface at a glance

Three everyday surfaces, no pile-up of dashboards:

- **Coach**: conversation + current training plan + the runs attached to "this discussion" (click one to view that run's recording)
- **History**: each run's timeline, analysis status and recording playback
- **Analysis workbench**: three columns — diagnostic conclusions / video player / data view — drill down from any metric

## Current status

**v1.3.2 released** (the installer and automatic updates are distributed via the official website; the installer is unsigned, so in SmartScreen you need to choose "Run anyway").

- ✅ Four-source capture chain, general-purpose vision analysis, full Coach capabilities, automatic updates — all verified on real machines
- 🚧 Known limitations: analysis that includes video takes 1–2 minutes (with a progress display); hit determination has a ±10 px visual gray zone; the installer is unsigned
- 📋 For detailed status and blockers, see [`docs/PROGRESS.md`](docs/PROGRESS.md)

## Quick Start

**Regular users**: download the installer from the official website [aimingcookie.com](https://aimingcookie.com) → install → configure an LLM Provider on the Settings page → authorize Raw Input and window capture → open KovaaK and start playing.

**Running from source and development**: see [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md) (three-process startup, test commands, Tauri packaging).

## Technical architecture

| Layer | Technology | Key points |
|---|---|---|
| Desktop shell | Tauri (Rust) | Window capture, Raw Input, local tokens, child-process orchestration |
| Backend | Python FastAPI | Analysis task queue, KovaaK ingestion, deterministic analysis pipeline |
| Coach runtime | Bun/Node sidecar | LLM conversation orchestration, controlled tools, JSONL session persistence |
| Vision | OpenCV traditional CV | Three-shape classification + color hypothesis set, no neural networks |
| Frontend | Next.js | Coach / History / Analysis workbench |
| Data | Local JSON files | No database; human-readable and backup-friendly |

Data contracts are governed as "frozen contracts": key schemas are explicitly versioned (`*.v1`), and upgrades must go through version evolution rather than silent rewrites.

## Repository structure

| Path | Responsibility |
|---|---|
| `kovaak_tracker/` | Deterministic analysis and vision domain logic (kinematics, CV, evidence contracts) |
| `telemetry_capture/` | In-game telemetry capture and KovaaK version adaptation |
| `webapp/backend/` | FastAPI, task queue, KovaaK ingestion, Coach orchestration |
| `webapp/coach-runtime/` | Node Coach sidecar (conversation, tools, knowledge base) |
| `webapp/frontend/` | Next.js frontend and the Tauri desktop shell |
| `third_party/pi/` | Pi runtime source baseline taken over by the project |
| `design/` | Official website landing page and historical design drafts |
| `scripts/` | Build, packaging and e2e helper scripts |
| `docs/` | Product, architecture, roadmap, progress and historical materials |
| `tests/`, `webapp/tests/` | Core and Web/Desktop regression tests |

## Documentation guide

- Product goals and scope: [`docs/PRD.md`](docs/PRD.md)
- System boundaries and data contracts: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- Installation, startup, testing: [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md)
- Delivery order: [`docs/ROADMAP.md`](docs/ROADMAP.md) · Current snapshot: [`docs/PROGRESS.md`](docs/PROGRESS.md)
- Main entry point to the documentation system: [`docs/README.md`](docs/README.md)

## License

This project is released as open source under [GPL-3.0-or-later](LICENSE). For third-party attributions, see [NOTICE](NOTICE):

- [RefleK's](https://github.com/ARm8-2/refleks) (GPL-3.0): the field mapping of the KovaaK `.perf` score parser is adapted from its implementation; see [`kovaak_tracker/performance_parser.py`](kovaak_tracker/performance_parser.py)
- [pi (Pi Agent Harness)](https://pi.dev) (MIT): vendored in [`third_party/pi/`](third_party/pi/)

This project is an independent personal project and has no affiliation whatsoever with KovaaK's / FPS Aim Trainer, Steam or Valve.

---

*The capabilities described in this document are as established by the current code, tests and results of running on real machines.*
