> **[Translation]** Unofficial English translation of [`docs/PRD.md`](https://github.com/Clickist/Aiming-cookie/blob/main/docs/PRD.md) (Clickist/Aiming-cookie, branch `main`, fetched 2026-12-14; all 458 source lines). Structure, tables, code blocks, identifiers and link targets are kept as in the source; relative links resolve against `docs/`. Passages that were already in English in the source are reproduced verbatim. `[TN: …]` marks translator notes that are not part of the original.

# Aiming Cookie — Product Requirements Document (PRD)

## 2026-08-10 initial-launch product contract (currently in effect)

This section is the last product redefinition before the initial launch, and it overrides any older preview, fallback and migration descriptions in this document that conflict with it:

- Aiming Cookie is a Provider-backed Agent product. First-time onboarding does not allow skipping the Provider; only after a Provider has been connected and successfully tested, and Windows automatic capture has been authorized and enabled, can the user enter the Coach, History and Settings main workspace.
- The initial launch can import and display KovaaK Stats/Performance files that existed before installation; they do not contain Aiming Cookie's Raw Input or managed MP4, are displayed as historical Runs, do not satisfy any analysis tier, and do not create analyses (decided 2026-10-24, see §14).
- For new training, the Coach automatically selects the highest-quality available analysis path: `telemetry_multimodal` (paired external telemetry ExternalTelemetryRun + Stats + Performance + canonical window; video and Raw Input not required) → `input_native` (Stats + Performance + Raw Input + canonical window). The user does not select the mode manually. Local CV video analysis and the `video_fallback` tier have been retired (2026-10-24, see §14).
- A fallback is a formally usable, limited analysis, not a fabricated complete result. Each result must show the missing sources and limitations, and prompt the user to fix capture to obtain a higher-quality analysis; when neither tier is available, the Coach explains that this run cannot be analyzed and what to do next.
- Each usable Run within a multi-run practice session can be analyzed independently; cross-run comparisons use only verified metrics that both sides have in common, and differences in evidence tier are not written up as fatigue or changes in aim.
- A later Provider failure does not force the user back into onboarding; the Coach conversation shows the error and guides the user to fix it in Settings or add a new Provider. Provider fallback is not part of the initial-launch contract for now.

> **Document positioning** · Created 2026-07-08
> This is Aiming Cookie's **directional anchor** + **record of the original vision**. All downstream documents (spec / plan / subsystem designs) derive from it. If multiple rounds of spec/plan iteration conflict with this document, **this document prevails**; if this document is out of date, update this document rather than patching things downstream.
>
> **Maintenance principle**: product-level decisions are written back into this document; subsystem implementation details stay in the respective spec/plan.

### 2026-08-10 Coach-first IA/UI sync

This section only syncs the confirmed Coach-first information architecture; it adds no analysis capabilities and does not change data contracts: the Coach is the default main workspace, `/` is the Coach home page, and `/s?sessionId=<id>` is a specific session; the left-hand Session rail is the only main navigation, and the only user-visible top-level consumption surfaces are Coach, History and Settings. Tasks and the standalone Analysis pages are no longer product pages; old URLs only serve as bounded compatibility redirects. Analysis remains a local, owner-scoped internal data object: History can show a safe summary on demand or hand the selected record to the Coach; metrics, timelines and video evidence appear as deterministic cards only when the Coach's explanation needs them. Without video, the conversation keeps a readable, centered maximum width; only when video evidence is opened does the layout switch to three columns: Session rail + central video + Coach on the right.

The desktop product only supports normal-window and maximized/full-screen use; the Tauri minimum content width is `1180px`, and no separate navigation or Coach layout is maintained for narrower windows. The main consumption content of History and Settings has a maximum width of `1040px` and is centered in the available area, to avoid horizontal sprawl in full screen.

The earlier text below about the "right-side Coach sidebar / top navigation / single main session" is kept only as a record of how the decisions evolved; for the current IA, routing or layout, this sync section and [`frontend-uiux-design.md`](frontend-uiux-design.md) prevail.

---

## 1. The product in one sentence

Physics- and kinematics-based **KovaaK's aim diagnosis + AI coach**. A desktop application: capture real training input → complete action-level data and fair metrics → traceable candidate diagnoses → AI Coach holistic explanation and training → long-term progress tracking.

**Product relationship (clarified 2026-07-10; input-native update 2026-07-13; business model revised 2026-09-06)**: this is a single open-source, free product centered on the **Aiming Coach**, not split into free / paid editions, and product capabilities are not charged to users through capability walls; on top of this, an **optional official hosted model service (subscription plans)** may be offered as a model supply channel, and whether or not one buys it does not affect any product capability. In the long run, **the Aiming Coach is the persistent relationship and product-operation layer** — it lowers the user's cost of learning the interface and workflows; the KovaaK Run, input-native kinematics, video enhancement, deterministic reports and persisted aim-performance records are all the coach's objective observations, the basis for its professional judgment and its long-term case history, not a second product alongside the coach.

## 2. Why build it (original vision)

**The founder's pain point**: Diandian [TN: 点点 "Diandian" is the project founder's nickname] is a KovaaK's player (DPI 1600 / 51 cm per 360° / FOV 103) who struggled with the lack of **objective, quantifiable, personalized** diagnosis in aim training. Both layers of the existing options are subjective: the community has only subjective, feel-based exchanges ("my hand feels good today", "felt like I over-flicked"), with no data-driven feedback; **personal coaches also teach from experience and feel, which cannot be quantified** — both layers lack objective data. Academic sports science has mature metrics (SPARC, Fitts throughput, submovement), but nobody has productized them for players. Aiming Cookie diagnoses from kinematic data, which is more objective and more scientific than subjective experience.

**Core beliefs**:
1. **Fair metrics** — kinematic quantities that are comparable across distance/speed (decel_frac / SPARC / linearity / throughput) expose problems more honestly than "hit rate"
2. **The deceleration phase is the core of diagnosis** — the "braking" phase of a flick best reflects control quality (cross-validated by the community's Zeonlo / Bardpill + neuroscience, Becker 2020)
3. **The AI coach makes personalized, holistic diagnoses** — measurements and the complete action-level processed data are the skeleton, and the rule layer provides candidate observations; the coach must combine supporting evidence, counterexamples, history and the knowledge system to judge "exactly where your problem is, why, and how to practice", rather than restating the rules' conclusions
4. **Open source and free, trust first** — no paywall on product capabilities; only when evidence and user context support that a peripheral may be a limiting factor may the Coach offer optional recommendations. Official purchase links may contain affiliate codes and generate commission, but commissions must not influence diagnosis, recommendation triggering or product ranking, and commercial relationships must be clearly disclosed

**Evolution of tension sensing** (an honest record of the theory): the early idea was to infer "hand tension" (PTC, Pure Tension Coeff) from recordings, but on review this was confirmed **not to hold** — PTC is actually a miss-frame acceleration-error density and does not directly measure muscle tension. The current product uses deceleration-phase quality (SPARC, etc.) as its core diagnosis, and hand tension is left for future validation with a hand camera. The related historical designs have been archived and are no longer product contracts.

## 3. For whom

**Core users**: serious KovaaK's players, mainly in mainland China, who want objective diagnosis from real training input. The initial launch covers static/dynamic clicking, continuous tracking and target switching; for movement aiming, when player-movement telemetry is lacking, only outcome-only observations are provided and no movement-mechanics diagnosis is generated. Once the user explicitly enables it, Windows Desktop uniformly captures Raw Input within the KovaaK process gate and maintains a bounded, hardware-encoded replay buffer of the KovaaK window; after Stats / Performance arrive, these are cut into independent Runs after the fact, so on the main path the user does not need to record the screen manually, match CSVs or split consecutive runs.

**Expansion (later phases)**:
- International users (Phase 3+)
- Long term: power users willing to install a hand camera

**Not for**: users who only want generic chat advice unrelated to their own training and are unwilling to provide any analyzable training evidence. The goal of the automatic-capture main path is precisely to eliminate the burden of manual screen recording, CSV pairing and slicing.

## 4. Core value proposition

| # | Value | Implementation |
|---|---|---|
| 1 | Fair metrics | decel_frac / SPARC / linearity / throughput / reverse_ratio / path_efficiency, etc. (academic anchors: Balasubramanian 2012 / Fitts / Novak 2002) |
| 2 | Three-layer candidate diagnosis | Observation → candidate mechanism/alternative explanations → prescription (rule engine `advice.py` / `advice_tracking.py`); unmeasured causation is not promoted to fact |
| 3 | AI coach conversation | A persistent Coach that can invoke app capabilities; it can query the complete action-level processed data of a whole run, look for patterns and counterexamples and form the final teaching explanation, rather than being a paraphrasing layer over the deterministic report |
| 4 | Long-term progress tracking | Trends + ④ progressive training plan (now carried by coach-runtime's teaching/plan product commands) |
| 5 | Configurable LLM Coach | The current product has no paywall; users select and connect an available LLM provider in Settings (bring your own key, or optionally activate the official hosted plan); the Coach and deterministic diagnosis belong to the same product loop |
| 6 | A persistent coach lowers the learning cost | When a provider is available, the coach agent can step in at any time and invoke the product capabilities the current user owns; users need to remember less about "which menu to click" and rely more on conversation to complete revisits, analysis and planning |
| 7 | Input-native rather than video-dependent | Raw Input + KovaaK Performance / Stats generate input kinematics directly; MP4 is used only for intuitive, human-viewable replay and problem localization, not as input to any analysis path (tightened as of 2026-10-24 with the CV retirement, see §14) |

## 5. Product form and phases

### 5.1 Form
- **An open-source, free desktop hybrid application**: the current technical baseline is a Tauri 2 shell + local analysis runtime (Raw Input / KovaaK data parsing / external-telemetry ground-truth projection) + Coach Agent runtime (based on the in-project Pi source, taken over by the project and modified for productization) + an LLM provider that the user selects and connects themselves. The specific open-source license and release obligations are confirmed separately during release preparation and do not change the direction of offering product capabilities for free.
- **Developed with Web technology, delivered as a desktop app**: currently the Web frontend can be used for rapid development and validation, but the final interface is designed as a local desktop app rather than a website; the marketing landing page is separate from the app, and the app logo serves only as a static brand mark, not for navigation.
- **Coach-first workspace + left-hand session rail**: the Coach is the default main workspace; `/` enters the Coach home page, and `/s/:sessionId` opens a specific session. The left-hand Session rail handles navigation for sessions, History and Settings; the top bar only carries app status and no longer provides a right-side Coach toggle.
- **Local-first + optional account**: the player portrait, the Coach relationship and History all belong to the current OS user's local profile. Without registering or logging in, all local capabilities and the bring-your-own-key path work as usual; the account serves only registration, login and quota management for the official hosted model service (subscription plans). Whether a third-party Provider requires authentication is decided by the Provider itself; if needed, the authentication takes place only between the user and the model service they chose.

### 5.2 Phases
| Phase | Form | Business model |
|---|---|---|
| **Internal technical preview** | Controlled environment, flicking-only; validates in-process-gate Raw + KovaaK window replay buffer, after-the-fact Run splitting from Stats / Performance, the three analysis modes and the core loop; not a complete v1 | No paywall; users configure an available LLM provider themselves; no commercial recommendations introduced |
| **v1 open-source early release** | Open-source desktop app; supports automatic capture generating Runs pending analysis, the complete Coach loop for static/dynamic clicking, continuous tracking and target switching, a separate manual fallback, Windows Raw Input beta and Provider Settings; movement aiming stays outcome-only without movement telemetry | All product capabilities free; the official hosted model plan is an optional subscription, not a gate on product capabilities |
| **B Coach loop deepening** | On top of the initial-launch loop, iterate on the quality and coverage of profiles, training plans, retests and product commands | Remains open source and free; commercial recommendations are not a precondition for the Coach loop |
| **C Recommendations and ecosystem maturity** | Internationalization and a verified peripheral catalog are gradually wired up | Official purchase links may earn commission through affiliate codes; this must be clearly disclosed, and commissions do not affect diagnosis, recommendation triggering or ranking |

> "Free" means that Aiming Cookie does not charge users for product capabilities; the official hosted model plan (subscription) sells a model supply service, not product capabilities. A third-party LLM provider chosen by the user may charge according to its own rules; that fee belongs to the independent relationship between the user and the provider and is not Aiming Cookie revenue.

### 5.3 Product capability priority relationships (not the same as the current implementation queue)

Product capabilities evolve according to the following dependency relationships; the specific implementation order, current Gates and future milestones are maintained only in `docs/ROADMAP.md`.

1. **Complete Coach diagnosis loop**: automatically capture Raw + the KovaaK window replay buffer and cut them into independent Runs after the fact → the user confirms one Run → dedicated analysis for static/dynamic clicking, continuous tracking or target switching → complete action-level processed data, metrics and candidate diagnoses → the Coach gives a holistic explanation based on supporting evidence and counterexamples → local history, plans and retests; movement aiming without movement telemetry stays outcome-only; unselected Runs are kept as pending analysis; the standalone manual `MP4 + Stats` fallback has been retired together with CV (2026-10-24, see §14);
2. **Loop reliability and a common design language**: state/failure/recovery, notifications, logging, History support, plus unified tokens and base components;
3. **Target-side evidence and quality Gates**: Raw Input handles input kinematics; target-side numeric evidence such as target/crosshair relative error is generated by the ground-truth projection of paired external telemetry and is constrained by quality Gates. Local CV visual preprocessing has been retired (2026-10-24, see §14), and MP4 no longer produces any numeric evidence; if in the future any vision model is reinstated to read clips, it must have its own separate versioned, explicitly authorized, budget-capped contract;
4. **Operations and ecosystem capabilities**: open-source release, Provider / authentication integration, explicit export / import, a verified peripheral catalog, disclosure of commercial relationships and governance of affiliate links;
5. **Multi-game expansion** (decided 2026-10-12, see §14): after KovaaK's, integrate **Aim Lab**, positioned as a **full kinematics tier** (target trajectories + player camera trajectory + event stream), with ground truth sourced from Aim Lab's local read-only files (score SQLite + per-run replay), not relying on memory reading or unofficial cloud APIs; the data contract follows the existing R08 trigger-based migration (versioned `run_ref` + `source_kind`, an independent source adapter, not stuffed into the KovaaK parser). Aim Lab integration does not block the v1 initial launch; a hand camera and local capture beyond the existing input contract remain long-term.

The desktop app is not a standalone feature scheduled for the distant future, but the current product delivery form; the order of release engineering such as the installer, signing, notarization and updates is determined by the Roadmap.

### 5.4 Release form

Before the complete v1, a **flicking-only technical preview in a controlled environment** may be provided to validate the core value chain of in-KovaaK-process-gate Raw + window replay buffer → after-the-fact Run splitting from Stats / Performance → user-confirmed analysis → deterministic Report → optional Coach → minimal History revisit; when automatic sources are insufficient or it runs on a non-Windows platform, it degrades honestly according to the tier rules in §5.7 (the manual MP4 + Stats fallback has been retired together with CV).

The technical preview must sit behind environmental access controls such as a VPN, SSO or a trusted proxy; this preview protection is not a product account system. The technical preview does not mean that the Desktop installer, peripheral recommendations or tracking are complete. The minimal History includes at least a list, status/summary, analysis review and terminal-analysis deletion; trends, comparison, filtering and import/export belong to the later, complete capabilities.

The user-visible Coach relationship and messages must not belong solely to a deletable analysis session; deleting an analysis only marks references as deleted/unavailable and must not delete Coach messages or the long-term profile. For the specific current status, next milestone and Go/No-Go Gates, see `docs/ROADMAP.md` and `docs/PROGRESS.md`.

### 5.5 Open source, free, and commercialization boundaries

| Principle | Explanation |
|---|---|
| **One open-source product** | Aiming Cookie has only one product identity and one set of capabilities; it is not split into free / paid editions, and no closed-source premium edition carries the core Coach capabilities |
| **Product capabilities are not charged for** | Analysis, deterministic diagnosis, Coach, History, the long-term profile, training plans and product commands have no capability wall and do not change with the payment status of the official plan; the official hosted model plan only affects the model supply channel. Without a configured provider there is no Coach conversation, AI explanation, long-term profile maintenance, training plan or Coach product commands, but local metrics, deterministic diagnosis, rule-based hints and History remain available |
| **Optional account** | An account is not a prerequisite for using the product: without registering or logging in, local capabilities and the bring-your-own-key (BYOK) path are fully usable. The account is opened voluntarily by the user and is used only for registration, login and quota management of the official hosted model service (subscription plans); the local profile remains the ownership boundary for Desktop data and the Coach relationship |
| **Provider cost and connection method are independent** | Users select and connect an LLM provider themselves; the Provider itself may have no concept of accounts or login, and the connection method may be no authentication, a local endpoint, API key, OAuth or device-code. When authentication is needed, it belongs only to the relationship between the user and the Provider. Any fees that a third-party provider may incur are defined directly by that provider; the official hosted model plan is an optional supply channel operated by Aiming Cookie itself, sitting alongside third-party providers, freely chosen by the user |
| **The Pi catalog is the product catalog** | The pinned Pi built-in provider/model catalog serves directly as Aiming Cookie's product catalog, with no separate provider/model allow-list; every built-in supported by Pi should be exposed and usable. Custom OpenAI-compatible profiles are provided by the user with provider name, base URL, API key and model ID |
| **Affiliate commission is a source of revenue** | When the Coach has reasonable grounds to believe that a peripheral may help the user solve a problem, it may offer optional product recommendations; official purchase links may contain Aiming Cookie's affiliate code and generate commission |
| **Commercial firewall** | Commissions, brand partnerships, inventory or conversion rates must not enter diagnosis, recommendation triggering or product ranking; recommendations must explain their basis, uncertainty, free alternatives and the commercial relationship |
| **Buying is not a product condition** | Users not buying, ignoring recommendations or using non-affiliate channels must not degrade the Coach, analysis or other product capabilities; when the evidence is insufficient, the Coach should explicitly not recommend a purchase |

**Relationship between the coach and analysis (target model)**:

```text
User ⇄ Persistent Aiming Coach (provider available; experienced like a continuous coaching relationship)
              ↑ reads / cites
    Analysis records, performance profile, deterministic diagnoses  (context tools and case history)
```

- Coach conversations **can** dig deep into a single aim-practice analysis, and **can** also be unbound from any single analysis (e.g., summarizing a week's progress, follow-up training advice).
- The Coach is the product's **Agent operation layer**: analysis, History, trends, reports, training goals and subsequent app operations are tool capabilities it can invoke; it is not a read-only chat page beside the Report. The current frontend carries this relationship in the Coach main workspace, and the left-hand Session rail is the only main navigation; safe Analysis metrics, timelines and evidence can appear as Coach message cards, and only during a video explanation does a side-by-side video + conversation area form to the right of the rail.
- **Operation authorization and acting on the user's behalf**: when the user, in the current Coach message, gives an explicit, unambiguous natural-language instruction for a registered product operation, that instruction is the direct authorization for that one operation; consequential operations, including deletion, no longer require a second confirmation. Consequential operations that the Coach suggests on its own, infers from context, or whose parameters are still ambiguous must still first explain their impact and wait for confirmation or clarification. API keys, OAuth/device-code, system and privacy permissions, file selection, real-world training and subjective facts are still completed personally or stated explicitly by the user; the Coach is responsible for preparation, navigation, waiting and verification, and must not fill them in, answer on the user's behalf, or infer them.
- All actions taken on the user's behalf are still executed only through registered product commands shared with the UI, retaining owner scope, stable references, capability checks, idempotency, audit and privacy boundaries; adopting Pi does not mean opening up shell, filesystem, arbitrary network, DOM or system-control permissions. [TN: this conflicts with ARCHITECTURE.md §5.1/§5.2, which record that the general-purpose `bash` tool and the networking tools `web_search` / `fetch_page` were registered for the Coach on 2026-10-10, with `bash` able to read any host file and `fetch_page` able to send HTTP to any address.]
- The experience goal approximates "one long coaching relationship"; in engineering terms it relies on a **persisted performance / characteristics profile**, and on **continuity after the agent's context window fills up** (summarization, window rollover, rebuilding from the profile) — the continuity strategy is researched separately, and its implementation is not locked down in this PRD.
- **Migration compatibility**: the session-bound chat/route in the current code may be kept during the migration as a compatibility layer for old data and old entry points, but no new dependencies may be added on it, and it must not be the final releasable state of the internal preview. Before the internal preview's Go, the user-visible Coach relationship and messages must no longer belong solely to a deletable analysis session; the end state is a coaching relationship that can reference 0–N analyses, with interaction driven by agent runs, tool events and product confirmations.

**Deletion semantics (target)**:

| Operation | Behavior |
|---|---|
| Deleting a **queued / in-analysis** record | **Not allowed** (must wait until it completes or fails) |
| Deleting a **completed / failed** analysis | Deletes that Analysis's own results and managed artifacts; does not delete the KovaaK Run, the Run-owned Raw Input trace or the user's original Stats / Performance files; Coach conversations and long-term memory are kept, and references are shown as deleted / unavailable |

### 5.6 First launch and default routing

| Condition | Default landing |
|---|---|
| First launch, onboarding not yet completed | **Activate Coach / Provider onboarding**: first explain the Coach's value, third-party Provider costs and the data boundaries; connecting a Provider is the mandatory main path |
| Onboarding completed, no analysis history and no discovered Runs | **Enter the Coach main workspace**, showing the automatic capture enabled/standby status; no Provider-less analysis entry is offered |
| Onboarding completed and the "Opening Analysis" not yet created | **Automatically create and open the Coach "Opening Analysis" session** (one-time, on first launch; there is no skip button — starting a new conversation/switching to another session counts as skipping, after which it is never created automatically again) |
| There are Runs pending analysis, other Runs or analysis history | **History**, with pending training shown first at the top, and other training records and analysis records distinguished below |
| Provider not configured or needs recovery | Capture and existing Run/History records can be kept, but no Provider-less Analysis, deterministic report or Coach answer is created; the Coach only shows a recoverable "Connect / Reconnect Provider" entry |
| Records exist and the Provider is available | Revisits go to History or a specific Coach session; session and draft state are preserved, and the Coach does not use a standalone right-side toggle as its entry point |

### 5.7 Input and analysis modes

The product does not let users choose between analysis modes. For new Runs, the server automatically selects the highest-quality path according to evidence availability (2026-08-10 decision, superseding the fixed multi-source decision of 2026-08-09); historical records can still display old modes:

| Mode | Required inputs | Main outputs | Role of video |
|---|---|---|---|
| **telemetry_multimodal** (when it is the highest available) | KovaaK Run (Stats + Performance) + paired external telemetry (ExternalTelemetryRun) + canonical window; Raw Input and MP4 not required | Target-side evidence from the telemetry ground-truth projection (target position/trajectory/spawn-death events) + full Coach; for the import and data contract see `docs/EXTERNAL_TELEMETRY_IMPORT.md` | No video needed |
| **input_native** | KovaaK Run (Stats + Performance) + Windows Raw Input + canonical window | Basic native analysis + Coach; without paired telemetry, target-side conclusions are marked unavailable | No video needed; must not claim target-side evidence |

The `multimodal` and `video_fallback` tiers are no longer produced (2026-10-24 CV retirement, see §14); old mode values in historical records remain readable permanently.

Rules:

- New Runs are selected with automatic degradation in the order `telemetry_multimodal > input_native`, and the user does not select the mode manually; when neither tier is available, the Coach explains that this run cannot be analyzed and what to do next;
- A fallback is a formally usable, limited analysis, not a fabricated complete result; each result must show the missing sources and limitations, and prompt the user to fix capture to obtain a higher-quality analysis;
- Raw Input records only relative `dx/dy`, timestamps and mouse buttons; it does not capture the keyboard or absolute desktop coordinates;
- Aiming Cookie does not modify the mouse hardware polling rate; whatever polling rate the device reports at, the canonical motion time granularity of Raw Input is fixed at 1 ms, at most 1000 Hz. The `dx/dy` within the same millisecond are each accumulated into at most one motion record, and no zero-fill records are generated; mouse-button press/release edges are not subject to this cap and keep their order. This normalization preserves the per-millisecond X/Y net displacement but deliberately does not preserve sub-millisecond path shape; the product must not describe it as a hardware polling-rate measurement or as sub-millisecond motion evidence;
- Raw Input is off by default; when it is first turned on, the user must be told explicitly the local capture scope, its purpose and how to turn it off;
- With paired external telemetry, the Run enters telemetry_multimodal; with no telemetry but with Raw Input, it enters input_native; neither tier may fabricate target-relative error or the visual reaction moment — a lower-tier path may only declare conclusions that its sources actually support;
- Performance / Stats are responsible for scenario identity, challenge timing, kill/hit events and the available target configuration; Raw Input is responsible for input kinematics; video is used only for intuitive replay and problem localization, not as analysis input;
- Automatic capture cannot rely on a real-time Challenge hook that does not exist; the app continuously captures Raw within the KovaaK process gate and keeps the encoded bitstream of the KovaaK window only (hardware encoding preferred; when both levels of hardware encoding are unavailable or unsuited to the capture adapter, it degrades in a controlled manner to software MFT encoding, with the encoder path recorded in the diagnostic bundle) in a bounded replay buffer of the most recent 300 seconds, then uses stable Stats / Performance to cut consecutive runs into independent Runs after the fact; the 300 seconds are counted in wall-clock time, but v1 only generates a permanent Run-owned MP4 for normal/timescale-only Challenges with `Pause Count = 0`; when `Pause Count > 0` is detected, diagnosable partial/unavailable evidence is kept, no permanent MP4 is generated, and Raw/Performance are not marked canonical aligned; when this range is exceeded or any source's coverage is incomplete, it degrades explicitly and does not fabricate complete Raw / MP4;
- When a single session produces only one analyzable Run, it is selected by default and awaits the user's confirmation; when several are produced, the user must choose one to start analysis, and the rest are kept in History's pending training — they do not enter Tasks, are not merged and are not automatically deleted;
- When multiple sources cannot be reliably aligned, the Run's incomplete/failed record is kept with an explanation of why something is missing, and inference is not written as measurement;
- New KovaaK scenarios automatically enter the corresponding major-category analysis pipeline through multi-level recognition (2026-08-15 decision): an exact reviewed hash takes the precise fast lane; scenario structure verifiable on this machine (the same-named `.sce` and the frozen Challenge configuration) confirms static/dynamic; next, the challenge shape derived from frozen Stats/Raw facts (challenge_shape, a candidate-level statistical criterion) gives a category candidate, and then scenario-name keywords give a category candidate (strafe/track → continuous tracking, switch → target switching, pasu/reload → dynamic clicking; no match defaults to static clicking baseline analysis); when everything fails, it is processed with static clicking baseline kinematic analysis and the family is marked unresolved. No level of recognition blocks category analysis because something is "unreviewed"; but scenario names and statistical shapes are always only candidate hints (they do not constitute scenario identity), and the exact scenario profile remains the only license for scenario-specific prescriptions and exact benchmarks within a category; target-side numeric evidence such as target-relative error can only come from the telemetry ground-truth projection (there is no visual measurement after the CV retirement), and when exact calibration is missing, the corresponding limitations must be explicitly retained and exact conclusions from similar scenarios must not be borrowed;
- Non-Windows platforms must clearly show that Raw Input is unavailable; without paired telemetry, no analysis is created and the corresponding limitation is shown.

### Current Coach Run analysis gate

New Run-based Analysis created from the Coach flow is tiered automatically by
the server: `telemetry_multimodal` requires paired external telemetry
(ExternalTelemetryRun), Stats, Performance (`.perf`), and a resolved canonical
time window; Raw Input and managed KovaaK-window video are not required;
`input_native` requires Stats, Performance, Raw Input, and a resolved
canonical time window. The server selects
`telemetry_multimodal > input_native`; the CV-dependent `multimodal` and
`video_fallback` tiers are retired (2026-10-24) and historical mode values
remain readable.
The source gate returns bounded missing-source codes and never exposes
paths or raw payloads.

Capture-pending and analysis-ready are separate states. A Run with no usable
tier remains retained as a pending/incomplete capture record with explicit
missing reasons; it is not enqueued. Existing historical Analysis rows and
their recorded modes remain readable, but the tier is chosen by the server,
not by the user.

## 6. Core experience flows

### 6.1 First journey (onboarding) — all users

```
Download & install → Launch (no Aiming Cookie registration or login needed)
  ↓
Activate Coach / Provider onboarding
  ├ Explain: Aiming Cookie is open source and free; third-party Providers may charge
  ├ Explain: once connected you get explanations, targeted training, long-term follow-up and retests
  ├ Explain: L1-L3 normalized facts, evidence and diagnostic context may be sent to the selected Provider; Raw traces, MP4, raw CSV / protobuf and private parser payloads are not sent
  ├ Main path: choose a Provider/model from the Pi catalog and, according to its capabilities, connect directly, enter an API key, complete OAuth/device-code authorization, or create a custom OpenAI-compatible profile
  └ While the Provider is not completed, stay in onboarding; no Provider-less analysis
  ↓
Enable Desktop automatic capture and explain its scope
  ├ KovaaK process appears → automatically capture Raw + a bounded replay buffer of the KovaaK window only
  ├ Stats / Performance arrive → cut into independent Runs after the fact
  └ Any required source unavailable → keep an incomplete Run, wait for the source to recover or fail explicitly
  ↓ User switches from KovaaK back to the app
Select this session's Run
  ├ Only one → selected by default, awaiting confirmation
  └ Two or more → the user selects one; the others are kept as pending analysis
  ↓ Click "Start analysis" to enter the highest available analysis tier chosen automatically by the server (telemetry_multimodal / input_native)
processing (local runtime; can run in the background / the user can switch away)
  ├ Teaching moment: metric explainers + software tutorial
  └ Fallback when switched away: empty-state preview card
  ↓ On completion
Global toast + top-bar badge (no forced redirect)
  ↓
Coach-backed diagnosis (generated once a Provider is available; Run/failure records are still kept)
  ├ Input kinematics + action-level data overview + candidate mechanisms/alternative explanations + metrics + rule-based prescription cues + charts
  ├ Clearly show the evidence sources: Raw Input / Performance / Stats / external telemetry
  └ Without telemetry ground truth, do not show or claim target-relative-error-type conclusions
  ↓
Provider available → automatically expand the Coach after the first analysis completes
  └ Examine the whole run's actions and counterexamples → observation → plain-language explanation → evidence → training method → expected change → retest
Provider unavailable → keep local metrics, deterministic diagnosis, rule-based hints and History; show "Connect a Provider to activate the Coach"
  ↓
history (pending training + training records + analysis records)
```

### 6.1.1 Opening Analysis (Intro Session) — one-time, on first launch

When the user enters the Coach for the first time after completing onboarding, an "Opening Analysis" session is automatically created and opened (a one-time first-launch flag; there is no skip button — starting a new conversation/switching to another session counts as skipping). The session is driven by a one-time intro skill:

- Via chat, the Coach collects four answers: which games you play, how long you have practiced KovaaK, your self-assessed strengths and weaknesses, and your goal; it also invites you to provide your Steam profile link (optional, skippable)
- The user's basic information (games/experience/self_assessment/goal/steam_profile_url) is stored in `config/user-profile.json` after allow-list validation, and can then be read by all Coach sessions [TN: compare ARCHITECTURE.md §4.3.1, which states that Steam identities must never enter LLM Provider requests or Coach context, and that chat-submitted profiles must be replaced by an opaque ref before reaching the LLM.]
- The analysis uses only **score-layer** data: local KovaaK Stats/Performance, Community Benchmark (S2) scores and rank tiers, progress curves, training time, plus the user's self-assessment; **action-layer assertions are prohibited** (Raw Input/telemetry-level behavioral conclusions may only come from the Run analysis pipeline)
- Output structure: a one-sentence type judgment → evidence-backed observations (including a comparison of the self-assessment with the data) → exactly one point for improvement → a category-level "next step"; **specific prescriptions are only provided after Run analysis (the action-layer pipeline)**, and the Opening Analysis gives no prescription cards
- No local KovaaK records and no scores found via Steam → no benchmark-run flow; only usage guidance, plus a one-click entry to the "Community Benchmark playlist (S2)"
- The copy is generated by the selected Provider's model, not hard-coded; any numbers quoted must come from the real data that was fed in; the terminology is standardized as "社区基准训练单" ("Community Benchmark playlist")

### 6.2 Return journey (with analysis history) — all users

```
Launch (no product login needed) → has Runs or analysis history → History (entered from the left-hand Session rail)
  ├ Pending training at the top: select a Run and start analysis
  ├ Training record list: other Runs, source completeness, Raw / MP4 status, analysis status
  ├ Analysis record list + (planned) trends
  ├ Analysis records: view a summary on this page, or select one and hand it to the Coach
  └ When a provider is available: enter a Coach session from the left-hand Session rail, or jump to the current session via a contextual action
  ↓ Branches
View history / create a new draft from the rail / continue the conversation in the Coach main workspace
```

With no Runs and no analysis history, a revisit enters the **Coach main workspace**, where the Coach explains the capture standby status and the next step (consistent with §5.6).

### 6.3 Key states
- **Capture status**: standby, capturing, processing, complete and failed are each expressed separately; an optional tray/floating status does not steal focus and can be turned off in Settings
- **Completion notification**: global toast + top-bar badge (visible on any page, no forced redirect); Run finalization, partial Raw/recording failures and analysis completion are each expressed separately
- **Empty state**: when there are no Runs, explain how to enable automatic capture and launch KovaaK; when there is no Raw or telemetry, explain whether the conditions for analysis are currently met
- **Failure states**: process detection, window recording, Raw Input, Stats/Performance, window slicing, input alignment, telemetry pipeline / Provider LLM / network disconnection are each spelled out clearly + retry or fallback
- **Deletion**: in-progress items cannot be deleted; completed/failed analyses can be deleted, and the coach's memory is not deleted by default (§5.5)

## 7. Feature boundaries

### v1 (open-source early release)
- Dedicated analysis for static/dynamic clicking, continuous tracking and target switching (complete action-level processed data + fair metrics + candidate diagnoses + Coach holistic explanation and prescriptions); for movement aiming lacking player-movement telemetry, only outcome-only is provided
- Automatic KovaaK Run discovery and local training records (Stats / Performance)
- Windows Desktop automatically captures Raw Input and a bounded, hardware-encoded replay buffer of the KovaaK window only; after Stats / Performance arrive, these are cut after the fact into independent Runs pending analysis
- Windows Raw Input opt-in and input-native flicking baseline diagnosis; non-Windows clearly states that Raw Input is unavailable and the resulting analysis limitations
- Two analysis modes, telemetry ground truth / input-native; reports show the evidence sources and the extent of what is missing
- Coach conversation, long-term profile, training plans and retests (agent loop + KB); once a Provider is available, bounded normalized L1-L3 facts/evidence can be used as ordinary Coach context, without added per-Run consent
- First-time Provider onboarding: explanation of value / cost / data boundaries, connect, test, skip and recovery
- Enter, edit, test, select and remove LLM providers/models in Settings; fully expose the pinned Pi built-in catalog, and support custom OpenAI-compatible profiles consisting of provider name, base URL, API key and model ID
- Local history (trends + list + delete / export / import)
- Storage shows the total usage and the usage by category for Run recordings, Raw traces, Analysis artifacts and incomplete capture data; it is managed manually by the user, with no silent automatic cleanup of Run-owned evidence (Run recordings and Raw are deleted only by a manual user action; Analysis artifacts are cleaned up in cascade when a Run is deleted, and there is an adjustable, disable-able automatic cleanup at a total-size cap — default 10 GB, cleaning only Analysis artifacts; decided 2026-10-11)
- Using the product does not require registration or login; the official hosted account service is optional (acknowledged as a fait accompli on 2026-10-11, see §9.1)
- Open-source release, all product capabilities free
- Completion notifications + failure states
- Logging (each layer: local analysis runtime / agent / provider requests)

### Phase B (Coach loop deepening)
- Quality improvements to the long-term performance / characteristics profile and cross-context continuity
- Rich presentation of Coach explanations (Generative UI, decided 2026-10-28): when explaining, the Coach can generate restricted rich UI segments (layout cards, metric cards, charts, follow-up-question buttons), mixed with the text explanation and presented by streaming; it is positioned as an **explanatory view of the explanation** — not a new measurement source, not a carrier of training-plan facts, and not a confirmation credential; numbers must share the same source as the text explanation (analysis data the Coach has read), charts keep their units and definitions, and recomputing metrics with the DSL is prohibited. The model outputs a controlled DSL (no HTML/JS), with a version-locked component allow-list; for the system contract see ARCHITECTURE §5.3 [TN: ARCHITECTURE.md §5.3 records that on 2026-11-02 the component allow-list was inverted into a deny-list that bans only `MarkDownRenderer`.]
- Deepening the training plan, evidence localization and retest experience
- Export / import and migration recovery for the local long-term profile
- Third-party knowledge packs: local import, wholesale replacement and profile switching (the official knowledge base is the default resident profile; bad packs fail closed and fall back to the official profile); an accompanying knowledge pack SDK (format specification / template / validator) for third-party aim authors, located in `sdk/knowledge-pack/`; an online knowledge store is deferred

### Phase C (Recommendations and ecosystem maturity)
- Compliant overseas deployment and optimization of the access experience from mainland China
- A verified peripheral catalog, recommendation explanations and transparent affiliate links; commissions do not affect diagnosis, recommendation triggering or product ranking

### Long term (not merged into the current scope; extension points reserved)
- Hand camera (grip posture / force application / micro-tremor / fatigue)
- Cross-platform screen recording and general mouse capture; currently only process-gated (KovaaK's + Aim Lab) Raw Input and training-window recording on Windows Desktop are committed
- Integration of games other than Aim Lab

## 8. Key UI/UX decisions

> Product-level decisions; implementation details are in the respective spec / plan.

| # | Decision | Phase |
|---|---|---|
| 1 | First launch enters Provider onboarding first; connecting a Provider is the main path. After onboarding: no Run/Analysis → Coach main workspace; pending records → History; the standalone new-analysis page is no longer entered | v1 |
| 2 | The Desktop main path automatically captures Raw + the KovaaK window replay buffer and cuts independent Runs after the fact once Stats / Performance arrive; the manual MP4 + Stats fallback UI has been retired together with CV (2026-10-24, see §14) | v1 |
| 3 | processing can run in the background; teaching moment = metric explainers + software tutorial; the empty state shows a preview card | v1 |
| 4 | Analysis is kept as an internal local object; users consume results via the History safe summary or the Coach's explanation. When a Provider is available, the Coach can emit deterministic metric, timeline and evidence cards in its messages; when none is configured, a recoverable activation entry is provided | v1 |
| 5 | coach_dialogue and the other product capabilities permanently have no capability wall and do not change with the payment status of the official hosted plan; Settings manages the provider, model and authentication status chosen by the user, and the official hosted plan sits alongside bring-your-own-key as an optional supply channel | All phases |
| 6 | History and the long-term Coach materials take the local profile as canonical; delete / export / import and explicit migration are supported, and account-based cloud sync is not planned | All phases |
| 7 | The account is an optional capability, not a prerequisite for use: by default the app is local and login-free, with all local capabilities and the bring-your-own-key path fully usable; the account serves only the official hosted model service (registration, login, subscription and quota management) and does not carry a product cloud identity; a Provider may need no authentication or may use the authentication methods it supports itself, none of which create a product identity | All phases |
| 8 | Failure states: local analysis runtime / Provider LLM / network disconnection are spelled out separately; Provider faults do not block the local loop | v1 |
| 9 | Logging is cross-cutting: the local analysis runtime / agent / Provider request layers are separated, and secrets do not enter regular logs | v1 |
| 10 | Automatic KovaaK Run discovery, Windows Raw Input opt-in and automatic screen recording of the KovaaK window only are in v1; with no real-time Challenge hook, use process-gated continuous hardware encoding and a 300-second bounded replay buffer, and slice windows after the fact by Stats / Performance; normal/timescale-only runs generate a permanent MP4, paused runs fail closed | v1 |
| 11 | Analysis completion: global toast + top-bar badge, no forced redirect | v1 |
| 12 | When a provider is available: completed analyses can be referenced by the Coach; the Coach can also start conversations not bound to a single analysis, and operate the capabilities available to the current user through the same product commands as the UI | v1 |
| 13 | Separate memory of the source folders for uploading video/CSV: **not a code bug** (Chromium sharing directory memory within the same origin = native browser behavior; the two current independent inputs already remember separately). Forcing isolation would require the File System Access API (a new feature). **The later packaged desktop app does not use a browser, so this issue does not recur in the target form** | Won't fix (web intermediate state; disappears in the desktop form) |
| 14 | Deleting an analysis record does not cascade-delete the Coach's memory; the Run's source files still belong to the user. Automatic MP4 / Raw traces can be removed separately by the user under the Storage contract; full deletion of Run metadata, source-file invalidation and the reference relationships continue to be frozen by the lifecycle spec/plan | v1 target |
| 15 | The persistent Coach is the Agent operation layer; its product capabilities are aligned with the current user, and analyses and the performance profile are context tools. Registered product operations that the user's current message explicitly and unambiguously requests may be executed directly, including consequential operations such as deletion; consequential operations the Coach infers/proposes on its own still require confirmation; secrets/authorization/file selection/real-world and subjective facts are still handled by the user | v1 |
| 16 | MP4 serves intuitive replay and problem localization; it is not input to any analysis path, and the video compatibility fallback was removed with the CV retirement (2026-10-24) | v1 |
| 17 | The Coach may recommend peripherals only when evidence and user context support it; every commercial recommendation must disclose the affiliate relationship and show its basis, uncertainty and free alternatives; commissions must not affect diagnosis, triggering or ranking | C |
| 18 | A single run is selected by default and awaits confirmation; with multiple runs, one must be chosen to start analysis; the remaining Runs are kept as "Pending training" at the top of History — not entering Tasks, not merged, not automatically deleted | v1 |
| 19 | Automatic Raw and automatic MP4 are Run-owned evidence. Settings first shows categorized storage usage, and the user manages each category manually; no automatic TTL, automatic deletion of the oldest Runs, or one-click wipe is enabled | v1 |
| 20 | The only user-visible top-level consumption surfaces are Coach, History and Settings; Tasks and the standalone Analysis pages are retired, and old URLs redirect to History. Desktop minimum content width `1180px`; History/Settings content maximum width `1040px`, centered | v1 |

## 9. Architectural division of labor (desktop hybrid)

| Layer | Location | Notes |
|---|---|---|
| Capture Coordinator + KovaaK Run parsing + input-native kinematics + metric computation from the telemetry ground-truth projection | **Local sidecar / Tauri native layer** | Uniformly captures Raw and the KovaaK window replay buffer within the process gate, and cuts Runs after the fact from Stats / Performance; the factual sources for analysis are the telemetry projection and Raw Input, and video is used only for replay |
| Coach Agent runtime (agent loop / tool registry / workspace / event stream) | **Local sidecar** | Based on the in-project Pi source and allowed productizing modifications; not constrained by ongoing compatibility with, or following, Pi upstream upgrades; Aiming Cookie connects business data through stable domain tools, permission boundaries and persistent Coach state |
| LLM inference requests | **User-selected Provider, local model or official hosted service** | Desktop directly uses the Provider credential configured by the user (bring your own key), or the user credential delivered locally under the official hosted plan; model requests go to the user's chosen Provider or the official hosted service |
| Landing / release / optional peripheral catalog | **Online surfaces without user identity** | Do not store user profiles, Coach, History or credentials; no product accounts or authentication services are established |
| Official hosted model service (optional subscription) | **Self-built online service** | The only official online surface carrying user identity: account, subscription and quota data serve only model supply and are separated from the Desktop local data boundary |

> FastAPI, the worker and the Coach sidecar serve local product capabilities; the local runtime must not be turned into a carrier for product accounts, session/JWT or a user database for the sake of reusing existing Web assets. The official hosted model service is a separate, external online surface (see 9.1), and its account and subscription data do not enter the Desktop local data boundary. The marketing landing page, release distribution and the future peripheral catalog are separated from the Desktop local data boundary.

### 9.1 Online surfaces and identity boundaries

Aiming Cookie's release and teaching online surfaces do not rely on user identity; the official hosted model service (optional subscription) is the only official online surface that carries user identity:

| Component | Deployment | Notes |
|---|---|---|
| landing page | Static hosting / CDN | Explains the Coach's value, Provider costs and data boundaries, provides demos with subtitles/text steps and a download entry; does not collect credentials |
| Desktop installer distribution | Versioned object storage or release hosting | Supports verification, rollback and availability verification in the target regions |
| Optional peripheral catalog | Static versioned data or an identity-less service | Provides only product facts, compatibility information, commercial disclosures and affiliate links; does not store user training records |
| Official hosted model service (optional subscription) | Self-built servers | Hosts registration/login for optional accounts, subscription plans and model quota management; serves only model supply and subscriptions; does not store user training records, Coach materials or local credentials |
| Diagnostic bundle upload | Static Worker + object storage (14-day lifecycle) | Receives diagnostic/bug-report bundles that users submit proactively; has a lightweight upload-token gate; on failure the client degrades to local export |
| Domain names | Compliant registration and DNS resolution | Evading ICP filing [TN: 备案, mainland China's mandatory website registration] is not treated as a product goal |

If Provider OAuth/device-code is supported, it must be completed through a reviewed Desktop/local callback or the Provider's official flow; this must not be used as a reason to establish Aiming Cookie user accounts, a central credential broker or an authentication server. The specific hosting, regional availability and compliance obligations are re-reviewed before release.

## 10. Success criteria

**Technical preview success**:
- Automatic capture can cut consecutive KovaaK Challenges into independent Runs after the fact; a single run is confirmed by default, with multiple runs one is chosen, and the remaining pending Runs can be found again in History;
- For new Runs, the server automatically selects the highest available path by `telemetry_multimodal > input_native`; when there are no usable sources at all, only a failed/awaiting-completion record is kept;
- An abnormal exit does not leave an unrecoverable permanent in-progress state; failures are identifiable, recoverable or retryable;
- Without an LLM, deterministic measurement, candidate observations and rule-based prescriptions remain fully usable;
- Analyses and their related managed files are deleted according to the rules, without cascade-deleting Coach messages or the long-term profile;
- Storage shows categorized usage; Run-owned automatic recordings and Raw traces are managed only explicitly by the user, with no silent automatic cleanup;
- Controlled access, real-footage E2E, key Browser/Desktop interactions, the build and health checks pass.

Current, objective Go/No-Go Gates are maintained only in `docs/ROADMAP.md`.

**Product success**:
- v1 phase: all four initial-launch target aim families (static clicking, dynamic clicking, continuous tracking, target switching) pass their respective analysis, quality and knowledge Gates; Provider onboarding and the automatic tiered-capture thresholds are clear, with high retention and feedback quality
- Users recognize the diagnosis as accurate ("that's exactly me") + the Coach can proactively discover patterns, counterexamples and priority problems from the complete action data ("it understands far more than I do from looking at the metrics and the rule report myself")
- Phase B: the Coach can give targeted training methods based on evidence, users are willing to carry them out and complete retests, and the long-term profile can support subsequent adjustments
- Phase C: users find peripheral recommendations relevant, transparent and ignorable; affiliate revenue comes from helpful recommendations and not at the expense of diagnostic trust or training effectiveness

**Technical success**:
- Stable analysis (acceptable failure rate; the specific threshold is to be calibrated with real data)
- Performance (acceptable local analysis time; the threshold is calibrated with real data)
- Trustworthy metrics (meaningful for users to compare across sessions)
- Runs in the telemetry_multimodal tier must have all of paired external telemetry, Performance, Stats and the canonical window (Raw Input and MP4 not required); the input_native tier must have all of Raw Input, Performance, Stats and the canonical window; target-relative claims are only generated after the telemetry ground-truth projection passes the quality Gate; the Coach can clearly distinguish the four kinds of evidence (Raw Input, external telemetry, Performance, Stats), with MP4 presented only as replay
- Without Raw Input, on non-Windows, or when the user refuses authorization: if only paired telemetry is available the Run can enter telemetry_multimodal; otherwise no analysis is created and the corresponding limitation is shown, without fabricating conclusions from the missing sources
- Raw Input's capture scope, authorization status, how to turn it off and its local retention boundaries are clearly visible to the user
- Automatic screen recording captures only the KovaaK window, and the timelines of Raw/MP4/Stats/Performance are traceable; consecutive runs are not wrongly merged

## 11. Non-goals (explicitly excluded)

- A standalone Dashboard page (merged into the history trend card)
- Academy (not in the navigation until there is real training content)
- Mandatory accounts and account-based cloud identity (the account is only an option for the official hosted model service; using the product does not require registration or login, and History / Coach materials are not cloud-synced through accounts)
- Multi-game support: integration of games other than KovaaK's is long-term; **the only exception is Aim Lab** (included by decision on 2026-10-12, full kinematics tier, see §5.3 and §14)
- Hand camera in v1 (long-term)
- Raw Input is currently not extended to the keyboard, absolute desktop coordinates or arbitrary background applications; the process gate is extended from KovaaK's to Aim Lab (decided 2026-10-12, see §5.3), and other non-training processes are still not captured
- Raw Input itself does not directly substitute for target/crosshair evidence; target-side conclusions can only come from the paired external telemetry ground-truth projection, and without a reliable source, conclusions such as target-relative error or the visual reaction moment are not output
- Desktop release-engineering details (Python bundling, installer, signing, notarization, automatic updates; a separate plan)
- Capability paywalls, and the practice of tying product capabilities to subscription conditions (except for the official hosted model plan as an optional model supply service)
- General Benchmark platforms, leaderboard browsing, social comparison, background automatic scraping and arbitrary Benchmark providers are not in v1. v1 only allows, after the user's explicit consent, manually reading — via a Steam Profile URL or 17-digit ID — the high scores, item tiers and completion for one set of KovaaK training items reviewed together with the product; the user can save one connected account of their own locally for later manual refreshes. Other Profiles submitted temporarily in chat are queried only for that turn, and neither the identity nor the scores are persisted; neither type of identity enters the Coach Provider. The user interface only calls them "KovaaK scores" or "training item scores", without highlighting external authors, course codes or difficulty systems. The Coach may use de-identified scores to decide which item to examine first, but cannot directly diagnose reading, movement mechanics, physical state or peripheral problems from scores or course labels

## 12. Constraints and dependencies

- **Technical boundaries**: Raw Input / KovaaK data parsing / external telemetry ground-truth projection + the in-project Pi-based Coach runtime + Next.js/React frontend + FastAPI service + Tauri 2 desktop shell; specific versions are as given in the dependency files and lockfiles (local CV retired, 2026-10-24, see §14)
- **Division of input factual sources**: Raw Input measures the user's input kinematics and the real mouse buttons; Performance provides the Challenge time window and automatic pairing anchors; Stats provides the scenario, shooting, kill/hit events and available configuration; external telemetry (RPM target/camera + OS Raw Input sidecars, paired on the import side into an ExternalTelemetryRun) provides direct ground truth for target position/trajectory and spawn-death events and is the authoritative source for target-side facts (import and data contract in `docs/EXTERNAL_TELEMETRY_IMPORT.md`); MP4 only provides intuitive replay for humans and problem localization, not analysis input; no single source may silently masquerade as another source
- **Privacy and platform**: in the first version Raw Input is Windows-only, off by default, user opt-in, captured only while a KovaaK process is detected, and stored only locally. Once the user enables the Coach and selects a Provider, versioned, field-allow-listed L1-L3 facts/evidence can be used as ordinary Coach context; Raw traces, MP4, raw CSV / protobuf, private parser payloads and unknown fields are not sent. Non-Windows must have a usable fallback
- **Compliance**: the Landing page, release distribution and optional peripheral catalog comply with the applicable requirements of the actual hosting region; "evading ICP filing" is not a product goal or a form of messaging, and the specific launch plan is re-reviewed before release
- **Cost**: all analysis runs locally to reduce server costs; LLM usage costs belong to the independent relationship between the user and the Provider they chose; the costs of the official static site, distribution and peripheral catalog are re-reviewed before launch according to the actual plan
- **Mainland China access**: optimize the experience with legal, compliant static hosting, release distribution and CDN solutions; actual availability must be verified before release

## 13. Related documents

| Document | Role |
|---|---|
| This PRD | **Directional anchor** (product level) |
| `docs/ARCHITECTURE.md` | Current/target architecture, domain boundaries, stable contracts and evolution order |
| `docs/ROADMAP.md` | Current priorities, the next implementation slice and Go/No-Go Gates |
| `docs/PROGRESS.md` | Recently completed work, current blockers, verification and handoff snapshot |
| `docs/design-system.md` | Frontend visual tokens, component boundaries and design-asset governance |
| `docs/frontend-uiux-design.md` | The confirmed desktop app skeleton, Coach message cards/video workspace and Coach-first IA design |
| `docs/archive/README.md` | Index of retired, frozen and completed materials, for historical tracing only |

## 14. Decision log (key choices + why)

- **Rich presentation of Coach explanations uses OpenUI rather than ZCode-style sandboxed HTML** (2026-10-28, decided by Diandian): the technical route for the Coach to generate rich UI is [OpenUI](https://github.com/thesysdev/openui) (MIT) — the model outputs a controlled OpenUI Lang DSL, and the frontend renders it into its own allow-listed React components, rather than ZCode's "model writes arbitrary HTML + heavy sandbox isolation". Why: restricted components narrow the execution surface (only host-registered components are rendered; strings still need escaping and actions still need validation; the existing red line "arbitrary HTML rendering = XSS surface" is maintained, zero iframes, CSP unchanged), the React ecosystem is ready-made (@openuidev/react-lang + react-ui, MIT), and inline presentation in the chat stream suits the explanation scenario; a ZCode-style sandbox is pure cost for a single-user desktop product. The model side (GLM) already knows OpenUI Lang, so no compliance verification is done (decided by Diandian: only client-side compatibility). Rendering quality has a lower priority than honest presentation: parse failures/invalid components/exceeding the budget must degrade explicitly and give a cause, and old snapshots must not masquerade as the current turn's result.

- **The Windows release build launches with administrator privileges by default** (2026-10-27, decided by Diandian): at startup the program requests administrator privileges through standard Windows UAC, and the shell and its capture, analysis and Coach child processes run under the same privileges, to avoid missing input traces or telemetry reads when the game is elevated but AC [TN: Aiming Cookie] runs normally; UAC is not bypassed. If authorization is refused, the app does not start; non-administrator Windows accounts need administrator credentials; if it is run under another administrator account, the local profile belongs to that account. Capture still requires a separate opt-in; UAC consent does not replace capture authorization. The installation scope continues to be per-current-user; over-install and uninstall request privileges on demand when closing an elevated process.

- **Desktop hybrid rather than pure web**: saves analysis server costs + solves concurrency; the LLM supports user-provided Providers, local models and the official hosted service (live since 2026-09, see §9.1); the account system launched and operates together with the official hosted service (acknowledged as a fait accompli by decision on 2026-10-11), with no account-based cloud sync; asset evolution is not wasted
- **Open source and free + transparent affiliate commissions** (2026-07-13): analysis, Coach, History, training plans and product commands have no paywall; users bear any possible costs of the third-party provider they choose. Products may be recommended only when evidence and context support that a peripheral may be a limiting factor; official affiliate links may generate commission, but commissions must not affect diagnosis, recommendation triggering or ranking
- **History and the Coach profile are local-first in the long term**: the local profile is the canonical owner; export / import handle explicit migration
- **Transparent affiliate links implemented early** (2026-09-11): the "transparent affiliate links" originally planned for Phase C were implemented ahead of schedule — a self-built affiliate-links Worker deployed at `affiliate.example.invalid` (Taobao Affiliate/Pinduoduo link conversion; the affiliate keys are stored only in Worker Secrets), accessed on demand via the Coach's `purchase_links.lookup` when evidence supports that a peripheral may be a limiting factor; the principle that commissions do not affect diagnosis, recommendation triggering or ranking is unchanged. This entry records the capability being brought forward relative to the phase plan and does not change the body text of the phase plan
- **No confirmation gate on writing training facts** (2026-09-13): the Coach can write training facts directly via native commands (training_plan.item.add / execution.record / retest.record), with no independent hard confirmation/grant gate; write discipline is constrained by the teaching skill's phase contract and prompts. The trusted instruction grant mechanism claimed in earlier documentation was never implemented; this entry confirms that the status quo is kept and the mechanism will not be retrofitted.
- **The scenario.open consent gate stays at the prompt layer** (2026-09-13): "the user's consent must be obtained before opening a KovaaK scenario" is constrained by the tool description and the teaching prompts, with no code-level enforced interception (no over-engineering); a single layer of defense is a known and accepted trade-off.
- **Opening Analysis is one-time and bounded at the score layer** (2026-09-13): after onboarding, the first launch automatically creates an "Opening Analysis" session (no skip button; switching away counts as skipping); the analysis uses only score-layer data (Stats/Perf, Community Benchmark S2 rank tiers, duration, progress curves) and the user's self-assessment, and action-layer assertions are prohibited; specific prescriptions are reserved for the Run analysis pipeline, and the opening gives only a category-level "next step"; the user's basic information is carried in an allow-listed JSON (`config/user-profile.json`). Rationale for the data boundary: at the time of the opening there is no Raw Input/telemetry evidence yet, and a lower-tier path may only declare the conclusions it actually supports.
- **Third-party knowledge packs and the Knowledge Base SDK** (2026-09-20): the coach knowledge base supports third-party knowledge packs: wholesale replacement + profile switching; the official knowledge base is the default resident profile, and whichever one is activated is the one used, with no layering/merging; bad packs fail closed and fall back to the official profile. Knowledge pack content has two layers: data → symptom mapping (which metric patterns indicate which problems, and how to practice) and wiki-like knowledge (explanation body text). Prescription capability is open: third-party packs may use `scenario_prescription`, but may only reference scenarios already reviewed in the official scenario registry and cannot invent their own scenario profiles. v1 does only local import (authors distribute zips/repositories themselves); an online knowledge store is deferred (candidate: a Cloudflare static distribution approach, not finalized); the accompanying SDK (pack format specification + template + validator) lives in the main repository at `sdk/knowledge-pack/`, aimed at third-party aim authors. Why: to let community aim-knowledge authors replace "what to teach and how to practice" without shaking the deterministic foundation of measurement and diagnosis.
- **External telemetry channel and the telemetry_multimodal tier written back into the upstream documents** (2026-09-30, retroactive entry): the source of target-side evidence was established as external-telemetry-first — on 2026-08-31 the import contract landed (cleaned rounds paired into ExternalTelemetryRun), on 2026-09-01 the `telemetry_multimodal` tier entered the source gate (highest priority in the source gate: paired telemetry + Stats + Performance + canonical window; video and Raw Input not required), and on 2026-09-06 the capture tools were wired into the product (RPM target/camera + OS Raw Input, three companion channels running as resident processes). The tier order was corrected to `telemetry_multimodal > multimodal > input_native > video_fallback`; target/crosshair relative error preferably comes from the telemetry ground-truth projection, with MP4/CV preprocessing demoted to a fallback and a source of behavioral detail. Basis: the fait accompli of the 09-06 capture wiring and the real-machine, full-chain acceptance on two real runs (both analyzed in the telemetry_multimodal tier); this entry is a retroactive decision record writing this capability back into the PRD; for the import and data contract see `docs/EXTERNAL_TELEMETRY_IMPORT.md`. Why: target positions (including the spawn/trajectory/lifetime of targets that were not hit) are the foundational facts for fair metrics and target-side diagnosis; RPM is read-only, with zero injection and zero writes, and the risk is acceptable at the local single-user scale.
- **Local CV video analysis retired; tiers converge to two, telemetry / input-native** (2026-10-24, decided by Diandian): the `multimodal` and `video_fallback` tiers are no longer produced, and local CV visual preprocessing (the video pan/tracking CV subprocess and the generic static clicking visual fallback) as well as the manual `MP4 + Stats` upload fallback are retired together; the automatic degradation order converges to `telemetry_multimodal > input_native`, and when neither tier is available no analysis is created, with the Coach explaining the missing sources and the remediation steps. The only product role MP4 retains is intuitive replay for humans and problem localization; it is no longer input to any analysis path; the only license for target-side numeric evidence is the paired external telemetry ground-truth projection. The `multimodal` / `video_fallback` tier values in historical records remain readable permanently. Basis: since 2026-09-30 target-side ground truth has been handled by the telemetry projection, CV was merely a fallback for runs without telemetry, and live video analysis had in fact already become unusable; continuing to bundle CV would only make the installer about 53 MB larger and enlarge the maintenance surface. The pending item was decided the same day as a follow-up: runs where both telemetry and Raw Input are unavailable (including Stats-only / Stats+MP4) **get no outcome-only fallback tier; they are stopped directly by the source gate and no analysis is created**, with the Coach explaining the missing sources and the remediation steps — when all the evidence is broken the analysis has no value, and an empty completed record is no better than an honest block. On checking the tier code: there is no stats-only analysis tier (video_fallback likewise requires a managed MP4), so pure Stats files imported from before installation are in fact not analyzable today; the stats-only path this document previously claimed was the documentation running ahead of the code, and this entry confirms that such files are display-only records.
- **Provider-first onboarding is a hard gate** (2026-08-09): first launch first explains the Coach's value, Provider costs and the data boundaries; only after a Provider is connected does the user enter Coach-backed analysis. When the Provider is unavailable, capture can continue, but no Provider-less Analysis or report is generated; later revisits restore the connection from the existing entry point
- **Pi catalog and local credentials** (2026-07-13): the pinned Pi built-in provider/model catalog is the product catalog, and no Aiming Cookie allow-list is maintained; custom OpenAI-compatible profiles are supported. As a local-first trade-off, API keys may be saved in plaintext in the local config/provider.json; a secure store is not a prerequisite Gate, but secrets never enter AnalysisResult, Coach context/messages, regular logs, diagnostics or exports
- **Phasing v1 → B → C**: v1 establishes the complete open-source, free Coach loop; B deepens the long-term profile, training plan and retest experience; C wires up the verified peripheral catalog and transparent affiliate links while preserving the trust boundary
- **Initial-launch aim-family scope and evidence boundaries**: v1 covers static/dynamic clicking, continuous tracking and target switching; Raw Input only addresses input-kinematics facts, and target/crosshair/error conclusions must go through the external telemetry ground-truth projection and quality Gates (local visual preprocessing retired since 2026-10-24). Movement aiming without player-movement telemetry stays outcome-only.
- **Evolve by dependency rather than cutting features**: keep the roadmap for the full Coach, desktop hybrid, explicit export/import, long-term trends and the recommendation ecosystem; first validate the reliability of capture, the dedicated analyzers and the Coach loop, then expand the operational capabilities
- **A unified design system before comprehensive beautification**: executable tokens are centralized in the frontend; pages must not each hard-code visual values. Existing design drafts and Stitch outputs are kept as references and do not compete with the runtime code as the source of truth
- **The technical preview does not masquerade as a full v1**: the controlled preview only validates the core flicking loop; the long-term, complete product scope is unchanged, and the release date is determined by the Roadmap Gates and real-world validation
- **Responsibility boundaries**: the Domain Core stays deterministic; the Local Analysis Runtime handles jobs, files and local History; the Coach Agent Runtime handles the local long-term relationship, tool orchestration and interaction events; the user-selected Provider handles LLM inference; the online surfaces only handle the Landing page, release distribution and an identity-less peripheral catalog
- **A single open-source, free, account-less product**: there are no separate free/paid products, capability walls, registration, login or product authentication servers. First launch enters Provider onboarding first; buying peripherals or not does not affect any product capability [TN: superseded in practice by the 2026-10-11 decisions above and by §9.1, which acknowledge an operating account/login/subscription service for the official hosted tier.]
- **Coach and analysis**: in the target model the coach can span sessions and need not be bound to a single analysis; analyses/the performance profile are context and case history. A transitional implementation may hang off the analysis session, but the end state is not locked into "conversation subordinate to analysis"
- **Deleting an analysis does not erase the coach's memory**: in-progress items cannot be deleted; deleting a terminal Analysis only cleans up that Analysis's own results and managed artifacts, not the KovaaK Run, Run-owned Raw/MP4, user source files or Coach history
- **The persistent Coach is the Agent operation layer**: when a provider is available, the agent can step in at any time and invoke stable app tools, reducing the user's burden of remembering multi-page workflows; the in-project Pi source is the Coach runtime baseline, which the project can modify directly without committing to follow upstream upgrades; existing usable workspace, permission or sandbox capabilities are preferentially kept and are not rewritten without evidence
- **Persistent performance profile + context continuity**: supports the long coaching-relationship experience; session continuity after the window fills up is researched separately, and its implementation is not locked down in this entry
- **Automatic evidence-tier Coach analysis** (2026-08-10, superseding the fixed multi-source decision of 2026-08-09): for new Runs the server automatically selects the highest available path by `multimodal > input_native > video_fallback`; all three tiers must be layered by source and show limitations, without over-interpreting a single source as a complete visual measurement.
- **Generalized scenario dispatch: any map goes through a category pipeline** (2026-08-15): removed the allow-list threshold of "only 4 exactly reviewed hashes can be fully analyzed; everything else is outcome-only". Any scenario enters the corresponding category analysis pipeline through multi-level recognition (exact-hash fast lane → `.sce` structure → challenge-shape candidate (challenge_shape) → name-keyword candidate → static clicking fallback with the family marked unresolved); the recognition source (exact_reviewed / structure_verified / challenge_shape / name_heuristic / family_default) is shown in layers along with the result. Exact visual calibration remains the only license for visual conclusions within a category: names and statistical shapes are only candidates and do not constitute identity; without exact calibration, baseline kinematic analysis is used with the limitations explicitly retained; only when there is genuinely no analyzable data (e.g., movement aiming without movement telemetry) does it stay outcome-only. When an analysis completes and a Provider is available, the Coach automatically gives one explanation of that analysis (once per Analysis; the user may ignore it).
- **The final arbiter of type knowledge is the user + Coach** (2026-08-15): multi-factor classification stays flexible, with the Coach judging by combining the map name, metric patterns and the conversational context; when the Coach finds a type label suspicious (the pattern contradicts the label, a user correction, an ambiguous abbreviation such as 1w4ts = one wall four targets small rather than switching), it confirms once with the user, and the confirmed result is written into persistent memory (`config/scenario-overrides.json`) via `scenario_memory.set` keyed by scenario hash; it is valid permanently and enters a high position in the recognition chain (second only to exact reviewed recognition, overriding the `.sce`/shape/name layers). This layer only grants the user-confirmed category baseline and does not constitute scenario identity or a license for visual conclusions. When a user correction changes the type of a particular run, the Coach proposes — and with consent carries out — re-analyzing that run with the correct type: the same Run can keep multiple analyses, and an analysis that is already done yields to the new analysis only when the classification memory changes its category dispatch (when the same family is confirmed or exact review takes precedence, the old analysis is still reused, without creating duplicates).
- **Aim Lab included and positioned as a full kinematics tier** (decided 2026-10-12): multi-game changed from "long-term non-goal" to "Aim Lab included first", positioned as a **full kinematics tier** — full integration of target trajectories + the player camera (crosshair) trajectory + the event stream, rather than outcome-only/visual degradation. Basis: local reverse engineering on 2026-10-12 (report `.zcode/aimlab-re-1012/aimlab-re-report-20261012.md`) confirmed that Aim Lab writes each run's scores and its complete kinematic timeline to local read-only files (score SQLite `Klutch.bytes`; per-run `Replay/<playId>.avro` containing the crosshair trajectory at ~60 Hz, target pose time series and the full event stream; 9/9 files decoded byte-exactly and reconciled item by item against the DB). The ground-truth chain is **read-only file parsing**, relying neither on ReadProcessMemory nor on unofficial cloud APIs — simpler than KovaaK's existing RPM line and free of version drift. The data contract follows the existing R08 trigger-based migration: a new contract version introduces a source-agnostic `run_ref` + `source_kind` (the old v2/KovaaK readers remain readable permanently); an independent Aim Lab source adapter (must not be stuffed into the KovaaK parser); the full set of Gates for the new family is delivered together with the integration. The trajectory layer is a volatile source (cleaned up by an in-game LRU), while the score layer is retained long-term; the capture strategy and degradation observability will be frozen together with the implementation spec. Aim Lab integration does not block the v1 initial launch.
- **Raw Input canonical motion cap fixed at 1000 Hz** (2026-08-04): the mouse hardware polling rate is not changed; the native layer continues to receive Windows Raw Input, but aggregates motion deltas per 1 ms before they enter the canonical trace. Same-millisecond `dx/dy` are each summed, and button edges are kept separately in order, so the rate cap loses neither the per-millisecond X/Y net displacement nor click edges; sub-millisecond path shape is explicitly not a product analysis fact. The new semantics must be versioned, old traces keep read-only compatibility, and mixing the two sampling semantics within one unlabeled version is not allowed.
- **Unified main path for automatic capture** (2026-07-18; ruling on paused runs 2026-07-19): the app does not rely on a real-time Challenge hook; instead it uniformly captures Raw Input within the KovaaK process gate and, using hardware encoding, maintains a bounded replay buffer of the most recent 300 seconds of the KovaaK window only; after Stats / Performance arrive, it cuts independent Runs after the fact according to the Challenge time window. v1 generates a permanent MP4 only for normal/timescale-only Challenges with `Pause Count = 0`; paused runs with `Pause Count > 0` fail closed, their evidence can only be kept as partial/unavailable, and canonical Raw/Performance alignment cannot be declared. Beyond 300 seconds, on long interruptions or with incomplete source coverage, it degrades explicitly. The minimum condition for an Analysis is `Stats AND (MP4 OR (Raw + Performance))`; a single run is confirmed, with multiple runs one is chosen, and the rest are kept pending analysis; manual `MP4 + Stats` is a separate fallback.
- **Run-owned evidence is managed manually by the user** (2026-07-17): automatic Raw and automatically cut MP4s are saved with the Run and are not deleted along with an Analysis. Settings shows categorized usage, and the user can remove large evidence separately; there is no silent automatic cleanup and no automatic deletion of the oldest Runs, and Run metadata, Analyses or user source files are not deleted along with it.
