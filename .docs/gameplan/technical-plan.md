# Technical Plan — Gravity Flip — The World Upside Down

Owner of: Unity baseline, architecture and system boundaries, save/load, determinism, performance budgets, platform adaptation, build/CI/release/rollback, debug/cheat menu and coding standards. General engineering principles live in `references/unity-production-standards.md`; rules/state machine in `mechanics.md`; room data in `levels.md`; UI plan in `screens-and-ui.md`; test cases in `test-notes.md`.

Evidence labels follow `SKILL.md`. All budgets are `ASM` starting values measured on real devices before release. **No build, profiling, soak or device test has been run yet — technical verification is `HOLD`.**

---

## 1. Technical baseline

| Item | Decision | Exact version or rule | Reason | Owner |
|---|---|---|---|---|
| Unity version | LTS policy | **Unity 6000.3 LTS**; record exact patch at project start (org tooling references `6000.3.30f1`); verify current LTS patch before install | Stability, long support | Unity developer |
| Render pipeline | **URP 2D Renderer** + 2D Lights + post-processing (bloom/vignette limited by flash budget) | URP package version matching Unity 6000.3 LTS | 2.5D floating-diorama look, pooled VFX, mobile performance | Unity developer |
| Scripting backend | IL2CPP (Android ARM64 + ARMv7 if store requires, iOS ARM64, Windows x64, macOS universal) | IL2CPP release; Mono only for Editor | Performance/stripping | Unity developer |
| Minimum OS | Android 8.0 (API 26) minimum, target API per `POL-002` at build time; iOS 15+; Windows 10 x64+; macOS 12+ | Verify current store policy (`POL-001..003`) | Compatibility | Unity developer |
| Input | Unity **Input System 1.x** behind `GAME-INPUT-01` intent layer; touch, mouse + keyboard; gamepad optional later (not in scope) | Slot/direction/dial/run/speed/undo intents; no legacy Input Manager gameplay calls | Touch/keyboard parity, testability | Unity developer |
| UI text | **TextMeshPro** (UGUI) with Fredoka + Nunito Sans font assets (`AST-FONT-001/002`), dynamic SDF atlases | 100 % / 150 % text scaling; no baked text | Crisp text, localization | UI developer |
| 2D tools | Sprite Renderer, 2D sorting layers, orthographic camera, integer domain; **no Physics2D for puzzle outcomes** | 80 px cells, PPU 100 | Determinism, 2.5D staging | Unity developer |
| Data format | Room files `room-schema/1` JSON under `Assets/Data/Rooms` / Addressables; tunable config in ScriptableObjects (`GameConfig`, `AudioConfig`, `AccessibilityConfig`); strings in keyed JSON string tables | Validated before build; IDs stable | Designer workflow, validation | Unity developer + designer |
| Testing | **Unity Test Framework** EditMode + PlayMode; headless domain harness (`Tools.BoardHarness`) runnable outside Unity in CI | NUnit; 118 planned test cases (`test-notes.md`) | Automated regression | QA lead |
| Localization | Keyed string table (`Strings/en.json`), generated `Strings` C# accessors | English only (ASM-013); expansion-ready | Simple, testable, pseudo-loc ready | UI developer |
| Version control | **Git** + **Git LFS** for art/audio/fonts (`.png`, `.psd`, `.wav`, `.ogg`, `.ttf`, `.otf`) | Main protected in org; PR review for code/content | Team workflow, binary assets | Producer |
| Vendor naming | Analytics/consent behind abstract interfaces; no ad/IAP/notification SDK exists; platform services referenced by function only | N/A for ads/IAP | Privacy/portability | Unity developer |

---

## 2. Architecture and key systems

### 2.1 Layers and assemblies

| Layer / assembly | Responsibility | Depends on |
|---|---|---|
| `Game.Domain` (asmdef, `noEngineReferences: true`) | Pure C# integer model: `BoardDefinition`, `BodyState`, `ProgramState` (slots + dial orientations), `GravityEngine.SimulateProgram`, `RunResult`, `ResultDiagnostics`, `Solver`, `HintGenerator`, `SaveModel` (POCO). Shared by runtime, solver and tests. | .NET standard only |
| `Game.Application` | Use cases: room session lifecycle (BUILD/RUN/RESULT/WORLD_CHANGE), edit history/undo, program/dial editing, progress/journal/unlock, companion flags, hint tiers, tutorial step, consent state, analytics decisions; orchestrates Domain + interfaces. | Domain |
| `Game.Infrastructure` | Save file IO (atomic + backup + migration), analytics queue/collector adapter, consent store, string table loader, clock service, error logging. | Domain, Application |
| `Game.Presentation` | MonoBehaviours, scene flow, input adapter, board view binder, body/object/dial/zone views, tween/animation runner, VFX pool, camera rig, audio manager, haptics, UI (uGUI/TMP), tutorial coach. | Application, Infrastructure |
| `Game.Content` | ScriptableObjects for config, addressable labels, room JSON assets, audio/art references, ID constants generated from registry. | Domain (data types) |
| `Game.Tests` (EditMode + PlayMode) | Rule/micro-step tests, solver/replay validation, save/migration, UI flow, input/intent, analytics adapter, perf smoke. | All |
| `Tools.BoardHarness` (CI console, C# net8.0) | Loads all 24 room JSONs, validates schema + solves + replays + checks hints/line lengths, prints report; no Unity dependency. | Domain |

**Dependency rule:** `Game.Domain` never references `UnityEngine`; presentation/animation/physics can never change puzzle outcomes. `Game.Presentation` subscribes to domain/application events; it never mutates `ProgramState` or `RunResult` directly.

### 2.2 Scene and load strategy

- **Scenes:** `Empty` (persistent services: save, input, audio, analytics, consent, flags, UI manager), `Boot` (splash + warm-up), `MainMenu`, `Atlas` (Gravity Atlas + Chain Journal canvases), `Gameplay` (additive: `BoardStage` built from JSON, HUD canvas, overlay canvases). On `Gameplay` exit, the board stage is destroyed and the chapter's addressable group is released when leaving the chapter.
- **Loading thresholds:** boot → menu when core config/fonts/UI atlas + save loaded (≥1.2 s splash). Atlas → room when `room-schema/1` validated + chapter sprites/audio handles resolved; `SCR-PLAY-01` covers load (target ≤0.8 s). Chapter change preloads the next chapter's ENV/MUS group asynchronously while the Chapter Card is shown.
- **Addressables groups:** `Core`, `UI`, `Map`, `Chapter1`, `Chapter2`, `Chapter3`, `Chapter4`, `Characters` (portraits + per-chapter character sheets), `Audio_SFX`, `Audio_Music`. Unload chapter group on leaving chapter; never unload `Core`/`UI` until app quit.
- **Seeded randomness:** none in domain logic. Presentation-only random variation (particle jitter, SFX variant pick) uses a non-gameplay `System.Random` seeded per session; it never feeds `SimulateProgram`.
- **Event subscriptions:** all presenters bind in `OnEnable` and unbind in `OnDisable`; pooled objects reset on release; no static event leaks; 0 B GC per frame steady-state target.

### 2.3 Key system table

| System | Responsibilities | Interface / events | Failure and offline behaviour | Test hooks |
|---|---|---|---|---|
| `GAME-CORE-01` | App bootstrap, scene loading, state machine `SYS-001..014`, pause/resume, playback step freezing, lifecycle (background/foreground), global error boundary | `IGameFlow`, `EnterRoom`, `Run`, `CompleteRun`, `OpenChoice`, `ResumeFromPause`; events `StateChanged` | Failed boot/room load → `SCR-SYS-05` Retry/Back; offline fully playable | EditMode state-transition tests; PlayMode flow smoke |
| `GAME-BOARD-01` | Parse + validate `room-schema/1`; build `BoardDefinition`; walls, zones, dials, crates, orbs/pairs, pods/docks, switches, gates, barriers, beacon, core; authoring errors | `IBoardLoader.Load(id) -> BoardDefinition`; `BoardValidator.Validate(def)` | Invalid room → `SYS-013` error dialog with Retry/Atlas, logged as `room_data`; never crashes | Validator tests on 24 rooms (`TC-DAT-001`) |
| `GAME-REACTION-01` | Pure integer `GravityEngine.SimulateProgram(def, dialOri, commands)` -> timeline + `RunResult` (outcome, used commands, per-command settled states, micro-step count, diagnostics, state hash); zone snapshot rule; bridges; barriers; switch/core latch; pod docking; conflicts; 60 m micro-step cap | `SimulateProgram`, `Evaluate`, `ProgramRules.SetSlot/DeleteSlot/Clear`, `DialRules.Rotate` | Pure functions never throw on valid data; rejected edits return reason codes | Rule tests; 100-run repeatability (`TC-GP-001`); cap fixtures (`TC-GP-007`) |
| `GAME-SOLVER-01` | Deterministic search over dial orientations and command sequences length 1..8 (shortest commands first; ties by fewer dial turns then command order D,U,L,R); validation cap 500,000 simulated programs; 3-tier hint generator from current state; replay validator; CI report | `Solve(def, cap=500000) -> Solution?`; `NextHint(def, program, tier)`; CLI `--validate-all` | No solution within cap → build fails with room ID; never runs in player builds except dev menu | All 24 rooms solve; intended solutions replay; hints match first action (`TC-DAT-001/002`, `TC-GP-022`) |
| `GAME-INPUT-01` | Device input → intents (`SelectSlot`, `SetDirection`, `DeleteSlot`, `ClearProgram`, `SelectDial`, `RotateDial`, `Run`, `CycleSpeed`, `JumpResult`, `Rewind`, `Undo`, `Hint`, `Pause`, `SkipStory`, `Navigate`, `Settings`); drag threshold, hold timing, debounce, keyboard focus | `IInputSource` → `InputIntent` events | Edits disabled during RUN/RESULT/overlays; focus loss cancels holds/drags; touch cancel on pointer exit | PlayMode input tests; keyboard-only flow; touch target map |
| `GAME-SAVE-01` | Versioned atomic save `save.json` (schema v1), backup `save.bak`, migration chain, corruption recovery, debounced writes, size cap ≤64 KB | `ISaveStore.Load()/Save(model)`; `SaveResult`; `Migrate(json)` | Write failure → keep old save, show `SCR-SYS-05` save_failed, continue session in memory; corrupt main → load `.bak`; both corrupt → fresh save with notice | Kill mid-write simulation, storage-full mock, corrupted JSON, migration v0→v1, rapid saves (`TC-SAV-001..006`) |
| `GAME-PROGRESS-01` | Room/chapter unlock, completed rooms, awakened landmarks, Journal entries, companion flags (Tessa, Mossback, Warden), tutorial flags, mysteries, final choice, epilogues; in-room program/dials/bodies are NOT saved | `ProgressService` (`CompleteRoom`, `AwakenLandmark`, `MeetCompanion`, `DiscoverBeat`, `RecordChoice`, `CanEnter`) | Pure logic; persists through save service; idempotent completed-room claims | EditMode progress tests; PlayMode flow tests (`TC-PRG-001..004`) |
| `GAME-UI-01` | Screen stack (19 screens), popup stack, back handling, focus rings, program strip/HUD binding, Rotate/Run/Rewind/Speed/Result/Step track, dial/zone overlays, Journal, Companion Cards, Final Choice, dialogs, toasts, text scaling, screen-reader metadata | `IUiRouter.Show(screen, args)`, `Back()`, `IBoardHudView` bindings; events `Intent` | Missing asset → placeholder or hidden element with error log; never blocks Pause/Back; rapid taps guarded 300 ms | PlayMode navigation/back/focus/layout tests (`TC-UI-001..014`, `TC-INP-001..005`) |
| `GAME-AUDIO-01` | Music base/melody layers, stingers, ducking, SFX pool (24 voices, priorities), variant/pitch rotation, quiet dip, haptics toggle, audio focus/lifecycle | `IAudioService.PlaySfx/PlayMusic/SetLayer/Duck/PauseAll`; `IHaptics` | Missing audio asset → silently skip + log once, gameplay unaffected; focus loss pauses/mutes and restores | Trigger log test, variant rotation, sound-off playthrough, mix/loudness checks (`TC-AUD-001..012`, `TC-ANI-008`) |
| `GAME-ANALYTICS-01` | Event schema `ANL-001..030`, consent gate, offline queue cap 200, dedupe, batch ≤20, backoff 5→60 s, PII sanitisation, withdrawal purge | `IAnalytics.Track(eventId, params)`, `SetConsent(bool)`, `Withdraw()` | Never blocks or fails gameplay; queue drops oldest at cap; no event before consent | Recorder-adapter tests (`TC-ANL-001..006`) |
| `GAME-CONSENT-01` | Consent state (default off), first-ask eligibility (after first Room Complete only), settings change, withdrawal → queue clear, persistence | `IConsentStore` (`State`, `Grant`, `Decline`, `Withdraw`) | Offline-safe; declining blocks nothing; state persisted | EditMode + PlayMode consent tests |
| `GAME-TUT-01` | Prompt state machine `TUT-001..015`, triggers, highlight/hand/arrow, wrong-input nudge, skip/replay, `tutorial_seen[]`, accessibility variants | `ITutorialCoach.Show(tutId)`, `NotifyIntent(intent)`, `Skip()` | Missing prompt content → skip gracefully; replay from How to Play | Tutorial tests (`TC-TUT-001..004`) |
| `GAME-HINT-01` | 3-tier hint generation from solver (idea / dial+command plan / exact next action), highlight targeting, 120 s auto-assist pulse (max once/5 min), 3-run nudge | `IHintService.GetHint(tier)`, `TickAssist(dt, focused)` | If solver yields no solution (should be impossible in valid rooms) shows authored Tier-1/2 text only; never blocks; no purchase path | Hint matches solver, auto-assist timing (`TC-GP-022/023`) |
| `GAME-CAM-01` | Subtle selection push, chapter/world-awake/choice camera moves, reduced-motion fixed framing, foreground/parallax factors | `ICameraRig.SetTarget`, `PlayTransition(kind)` | Camera cannot affect logic; loss of focus pauses tweens | PlayMode camera tests |
| `GAME-VFX-01` | Pooled gravity ripples, tumble/dust, bridge braid, barrier shards, dock shimmer, colour-combo ladder visuals, quiet dip, reduced-motion static substitutions, flash-budget guard | `IFeedback.Play(eventId, context)` backed by `DM-*`/`ANM-*` IDs | Pool exhaustion drops newest low-priority particle (never P1 clarity); reduced motion bypasses motion; flash guard clamps sequences | Pooling, flash review, reduced-motion tests (`TC-ANI-001..008`, `TC-A11Y-006`) |
| `GAME-FLAGS-01` | Local feature flags / kill switches: `hints.autoAssist`, `tutorial.enabled`, `content.roomPack=stable`, `analytics.enabled` (still consent-gated), `qualityTierOverride` | `IFlags` config | Safe defaults when missing/corrupt; local only | EditMode config tests |
| `ASSETS-01` | Runtime art, 17 animation sheets, 126 SFX files, 16 music tracks, 2 fonts, store art; addressable loading/unloading; placeholder gate | Addressables keys + generated ID constants | Missing asset → placeholder in dev, error in release validation; asset audit blocks build if `TEMP-ASSET` present | Asset audit test (`TC-BLD-001`) |
| `ORG-PIPE-01` | Adopted later as build/publishing tooling: profile config, plan+audit dry run, artifact packaging; not a runtime dependency | CLI (`pubpipe`) via CI job | If unavailable, Unity CLI batch build fallback remains | Pipeline dry-run at build start |
| `ORG-SKILLS-01` | Reference standards only (architecture, requirements, verification, release) | Docs | None | None |

**No systems exist for:** ads, IAP, cloud save, accounts, leaderboards, multiplayer/networking, notifications, daily rewards, economy. They are N/A under ASM-003 and the premium offline scope.

---

## 3. Save system

- **File:** `save.json` in `Application.persistentDataPath` (UTF-8 JSON, schema version `1`), max **64 KB**; backup `save.bak` (previous good save); temp `save.tmp` for atomic replace.
- **Saved data (schema v1):**

```json
{
  "schema_version": 1,
  "install_id": "uuid-v4",
  "created_at_utc": "2026-12-23T00:00:00Z",
  "progress": {
    "rooms_completed": {"LVL-01-01": true},
    "chapters_completed": [],
    "current_room": "LVL-01-02",
    "landmarks_awake": ["WR-01"]
  },
  "narrative": {
    "beats_seen": ["STB-001", "STB-002", "STB-003"],
    "companions": {"tessa": false, "mossback": false, "warden": false},
    "tutorial_seen": ["TUT-001", "TUT-002", "TUT-003"],
    "mysteries_answered": [],
    "final_choice": "NONE",
    "epilogues_seen": []
  },
  "settings": {
    "music": true, "sfx": true, "haptics": false,
    "reduced_motion": false, "high_contrast": false,
    "text_scale": 1.0, "colour_palette": "standard",
    "music_volume": 7, "sfx_volume": 8
  },
  "consent": {"analytics": false, "decided": false, "decided_at_utc": null},
  "flags": {"tutorial_auto_skip": true}
}
```

- **Not saved:** unsolved in-room program, dial orientations and body positions. A relaunch reopens the room at its authored initial state (empty program, authored dial orientations, bodies at start positions); completed rooms, awakened landmarks, journal, companions, settings, tutorial flags and final choice persist. Stated to players as "Your settled rooms are saved. Rooms still being planned start fresh."
- **When saved:** room complete (before Room Complete overlay / before Final Choice in LVL-04-06), chapter complete, companion met, landmark awakened, beat seen (debounced 300 ms), final choice confirmed (immediate), settings/consent changes (debounced 300 ms), pause/background (debounced flush), tutorial flag change (debounced 300 ms).
- **Atomic write:** write `save.tmp` → flush/close → if `save.json` exists replace `save.bak` with previous `save.json` → move `save.tmp` to `save.json` (replace). On load: try `save.json`; on parse/schema failure try `save.bak`; if backup succeeds, continue and surface a gentle notice ("We restored your backup — your settled rooms are safe.") logged as `save_corrupt`; if both fail, start fresh with notice (never crash, never lose earlier data silently).
- **Size guard:** serialise, then check ≤64 KB. State is bounded (typically <8 KB); over-cap is refused with a logged error and previous file kept.
- **Migration chain:** `Migrate(json)` applies `v0→v1`… sequentially based on `schema_version`; unknown newer version → load backup or fresh with notice. Launch ships v1 only with a synthetic v0 fixture test.
- **Clock manipulation:** no timers, streaks, daily rewards, offline earnings or time-based unlocks exist, so device clock changes have **no gameplay effect**. `created_at_utc` is informational only. Command/micro-step timing is integer logic steps, never wall-clock.
- **Offline / reinstall:** fully offline; reinstall starts a fresh save (no cloud save at launch); nothing to restore.
- **Tests (`TC-SAV-001..006`):** kill mid-write, storage full, corrupted main (backup recovery), both corrupt (fresh + notice), migration fixture v0→v1, rapid saves/size cap.

---

## 4. Determinism and repeatability

- **No physics-dependent outcomes.** `SimulateProgram`, edit rules and dial rules are pure integer functions; no floats, no UnityEngine APIs, no Random, no DateTime, no culture-dependent parsing in Domain. Visual tumble/spring/ripple is presentation-only.
- **Single source of truth:** `Game.Domain` compiles into both the player and `Tools.BoardHarness`; the solver uses the same engine. CI rejects any room whose solver solution does not replay to `COMPLETE` through `SimulateProgram`, and any room whose intended solution differs from the shortest solver result without a recorded DEC.
- **Timeline precompute:** on Run, `SimulateProgram` computes the entire command/micro-step timeline (≤8 commands, ≤60 micro-steps per command), outcome, diagnostics and state hash before playback begins. Playback speed (×1/×2/×4) and hold-jump change only how many micro-steps are shown per second; the final state cannot differ. Pause stores the exact `(commandIndex, microStepIndex)`.
- **Repeatability test `TC-GP-001`:** 20 representative rooms/programs (including LVL-01-06, LVL-03-04, LVL-04-06) × 100 runs on two device classes (low-end Android + desktop) must yield identical `RunResult` hashes and ordered timelines.
- **Deterministic ordering:** body order `FLIP`, crates by ID, orbs by ID, pods by ID; candidate-target conflict keeps the lower body in that order; bridge cells recomputed each micro-step; zone directions snapshotted at command start (§3.3 in `mechanics.md`). No tie depends on hash-set iteration order; arrays are indexed by authored order.
- **Solver search:** dial configurations ordered by total clockwise rotations ascending then dial order; for each command length 1..8, sequences in order D, U, L, R (no two consecutive identical commands, which are provably no-ops after settling); cap **500,000 simulated programs per room**. Launch rooms solve in ≤ ~2,200 programs. If no solution within cap → build fails with room ID.
- **Low FPS / resume:** playback advances by elapsed time, clamps catch-up to at most 4 micro-steps per frame; logic already precomputed; resume restores exact step; outcome unchanged.
- **RNG:** none in domain; presentation-only variant picks seeded per session; never feed simulation.

---

## 5. Performance budgets

Target **60 FPS, never below 30 FPS**. Budgets below are `ASM` starting values measured on real devices. WebGL is **N/A — not a target platform (ASM-002; OQ-001)**; if a web target is later requested, add a WebGL budget row and `POL` entries before design.

| Metric | Low-end Android (2 GB RAM class) | Mid Android | High Android / iPhone | Desktop (Win10/macOS 12) | Notes |
|---|---|---|---|---|---|
| Target FPS | 60 target / ≥30 floor | 60 | 60 | 60 (uncapped option) | Measured during LVL-03-06 / LVL-04-06 run + world-awake |
| Draw calls | ≤ 90 | ≤ 120 | ≤ 150 | ≤ 180 | SRP batcher, atlases, pooled particles |
| Working memory | ≤ 450 MB | ≤ 650 MB | ≤ 800 MB | ≤ 1.2 GB | Texture ≤96 MB low-end; audio ≤24 MB |
| Initial download / build size | ≤ 120 MB AAB | ≤ 140 MB | ≤ 160 MB | ≤ 260 MB | Verify store limits via `POL-001/003` |
| Cold start time | ≤ 3.5 s | ≤ 2.8 s | ≤ 2.2 s | ≤ 2.0 s | Boot → menu interactive |
| Room load time | ≤ 0.8 s | ≤ 0.6 s | ≤ 0.5 s | ≤ 0.4 s | Covered by `SCR-PLAY-01` |
| Reset Room | ≤ 1.0 s (goal ≤ 0.5 s) | ≤ 0.5 s | ≤ 0.4 s | ≤ 0.3 s | Confirm → BUILD playable |
| GC allocation per frame (gameplay) | 0 B steady-state | 0 B | 0 B | 0 B | Pooled VFX/events; no LINQ in hot path |
| Texture / audio memory | ≤96 MB / ≤24 MB | ≤120 MB / ≤24 MB | ≤150 MB / ≤24 MB | ≤220 MB / ≤32 MB | Chapter atlases unloaded on chapter exit |
| Input-to-feedback latency | ≤100 ms | ≤100 ms | ≤100 ms | ≤100 ms | Slot/direction/dial press feedback; measured on low-end |
| 30-minute soak | No leaks; ≥55 FPS avg; memory stable ±5 % after warm-up; safe thermal | Required | Required | Required | Run in LVL-04-06 with repeated Run/Rewind/world-awake cycles |

**Battery/heat check:** low-end Android 20-min play at 60 FPS target; surface temperature ≤38 °C at 25 °C ambient (`ASM`); if exceeded, lower ambient particle caps / disable far-layer animation on low-end tier via quality tier. **Memory warnings:** on low-memory warning, drop unused chapter atlases and VFX pools; log `low_memory` on `app_open`; never crash on allocation failure. **Warm-up:** pre-warm gravity-ripple, confetti and world-awake pools during `SCR-PLAY-01` to avoid hitches.

---

## 6. Platform adaptation

| Platform | Build format & size rule | Session expectation | Features trimmed | Input | Ad flow differences | Save/lifecycle notes |
|---|---|---|---|---|---|---|
| Android 8.0+ (mobile landscape touch-first) | AAB (ARM64 + ARMv7 as required), target API per `POL-002`, size per budgets; verify current platform policy (`POL-001/002/005/007`) | 10–20 min landscape sessions; safe-area/notch aware | Low-end quality tier (fewer ambient particles, simplified parallax, static fallback on low memory); no ads/IAP | Touch slots/direction/Run; tap dial to select then Rotate; drag not required | N/A — no ads | Auto-save on background; process death → room restarts initial, completed rooms kept; Back = Pause/close popup; immersive landscape lock |
| iOS 15+ (mobile landscape touch-first) | IPA (ARM64), size per budgets; verify current platform policy (`POL-003/004/006/008`) | Same | Same low-end tier on older devices; no ATT prompt (no tracking) | Touch | N/A | Auto-save on resign active; audio obeys hardware mute switch; haptics optional default off |
| Windows 10 x64 (desktop secondary) | Standalone x64 direct download or later store; size per budgets; add `POL` rows if store chosen | Longer sessions up to 45 min possible | Full quality default; resizable window 4:3–21:9 with letterbox | Mouse + keyboard (`CTRL-01..14`), focus rings | N/A | Save on focus loss; playback auto-pauses on focus loss; best-effort save flush on close |
| macOS 12+ (desktop secondary) | Universal (Apple Silicon + Intel) standalone; notarised if distributed outside store | Same | Same | Mouse + keyboard | N/A | Same as Windows; Cmd+Q flushes save best effort |

**Notes:** orientation locked to landscape on mobile; Android back mapped to close popup → Pause; no web/private-browsing/context-loss concerns; no deep links/notifications/network dependency; fully playable in airplane mode. If OQ-001 changes targets, update this table, budgets, `DEC` and `POL` rows.

---

## 7. Build, CI, release and rollback

- **Versioning:** `MAJOR.MINOR.PATCH` + build number (`versionName 1.0.0`, `versionCode` monotonic); build metadata includes git SHA; annotated tags `v1.0.0` mark releases.
- **Signing:** Android keystore + passwords in org secret store; iOS certificates/profiles in org CI secret store; desktop signing/notarisation as needed. No secrets/API keys in client.
- **Reproducible build steps:**
  1. `git lfs pull` on tagged commit; verify `ProjectSettings/ProjectVersion.txt` matches pinned Unity 6000.3 LTS patch.
  2. Restore packages from `Packages/packages-lock.json`.
  3. Run `Tools.BoardHarness --validate-all` (schema, solver ≤500 000 programs, intendedSolution replay, solver parity, hints, line lengths) → fail build on any error.
  4. Run Unity EditMode tests (gravity rules/micro-steps, solver replay, save, content).
  5. Run Unity PlayMode smoke tests (boot→menu→LVL-01-01 set D-R-D→Run→complete→Atlas, pause, hint, final choice stub).
  6. Asset audit: every referenced ID exists; no `TEMP-ASSET`; atlases within budget; audio files present.
  7. Build player per platform (IL2CPP, release, stripped, Addressables built).
  8. Size/perf gate: artifact size within budget; startup/room-load report attached.
  9. Upload artifact + checksums; release notes; CI report.
  10. Optional `ORG-PIPE-01` `pubpipe` packaging step once Android/iOS/desktop profiles are configured (Gate 2 CONFIGURE).
- **CI pipeline:** `board-validate` (fast, every push), `unity-editmode`, `unity-playmode` (PR/nightly), `build-android`, `build-ios`, `build-desktop` (main/tags), `asset-audit`. Cache Unity Library by lockfile hash.
- **Release checklist:** all P0/P1 tests pass on device matrix; crash-free soak; save migration verified; accessibility passes; ethics re-audit PASS; policy register re-checked on submission day; store assets/screenshots from release build; legal/trademark sign-off; privacy policy live; support contact set.
- **Staged rollout:** Android closed testing 20–50 testers → staged 10 % → 50 % → 100 % if gates hold (Proceed/Tune/Fix/Stop per `release-legal.md`); iOS TestFlight then phased release; desktop direct update channel.
- **Rollback / kill switches:** `content.roomPack=stable` selects last-known-good room data bundle; bad content reverted in next data update; App rollback = store version halt + hotfix; save schema v1 forward-compatible via migration framework; backup kept; switches `flags.hints.autoAssist`, `flags.tutorial.enabled`, `flags.analytics.enabled` (consent-gated), `qualityTierOverride`.

---

## 8. Debug and cheat menu (QA / development only)

**Gate:** `#if UNITY_EDITOR || DEVELOPMENT_BUILD` and compile-time `ENABLE_CHEATS`; stripped entirely from release builds. Access: long-press Pause for 2 s in dev builds only. **Proof of strip:** `TC-BLD-001` + CI `asset-audit` scans release IL2CPP assemblies/strings for `CheatMenu`, `UnlockAllRooms`, `JumpToRoom`, `CompleteRoom`, `SolverOverlay`, `ForceOutcome`, `AutoSolveRoom`, `SetProgram`, `ForceDialOrientation`, `ResetSave`, `DumpRun`; release build fails if any symbol/string exists; smoke step attempts the long-press gesture in release and asserts no menu.

| Cheat | Function | Gate |
|---|---|---|
| `UnlockAllRooms` | Mark all 24 rooms available (dev profile only) | Editor / DEVELOPMENT_BUILD |
| `JumpToRoom(LVL-*)` | Load any room directly | Editor / DEVELOPMENT_BUILD |
| `SetProgram(D,R,D)` | Fill the program strip with a command sequence | Editor / DEVELOPMENT_BUILD |
| `ForceDialOrientation(D1=N)` | Set any dial orientation | Editor / DEVELOPMENT_BUILD |
| `CompleteRoom` | Apply solver solution and finish room | Editor / DEVELOPMENT_BUILD |
| `SolverOverlay` | Show solver dial orientations, commands, micro-step timeline, state hash, bridge cells | Editor / DEVELOPMENT_BUILD |
| `DumpRun` | Write canonical `RunResult` hash + ordered command/micro-step timeline to log | Editor / DEVELOPMENT_BUILD |
| `ForceOutcome(complete/incomplete/turbulence)` | Force next Run result for UI tests | Editor / DEVELOPMENT_BUILD |
| `AutoSolveRoom` | Apply solver program with playback | Editor / DEVELOPMENT_BUILD |
| `ForceCompanion(tessa/mossback)` | Toggle companion flags/journal entries | Editor / DEVELOPMENT_BUILD |
| `ResetSave` / `DumpSave` | Delete or print save (PII-free) | Editor / DEVELOPMENT_BUILD |
| `FpsGraph` / `PerfOverlay` | FPS, draw calls, memory HUD | Editor / DEVELOPMENT_BUILD |
| `DebugConsent` / `SimulateOffline` | Toggle consent and offline queue simulation | Editor / DEVELOPMENT_BUILD |
| `TEMP-ASSET` overlay | Highlight placeholder sprites in dev | Editor / DEVELOPMENT_BUILD (asset audit blocks release) |

No cheat is exposed in any release build; dev builds use a separate `dev_save.json` path.

---

## 9. Coding standards and hygiene

- **Naming/folders:** assemblies as §2.1; `Assets/Scripts/Domain/{Model,Rules,Reaction,Solver}`, `Application/{Room,Program,Progress,Hint,Tutorial,Consent}`, `Infrastructure/{Save,Analytics,Strings,Logging,Clock}`, `Presentation/{Flow,Input,Board,UI,Audio,VFX,Camera,Tutorial}`, `Assets/Content/{Rooms,Config,Audio,Art,Strings}`, `Assets/Art/...` per `screens-and-ui.md` §10. One class per file; file name = type name; namespaces follow `GravityFlip.Domain.*`, `GravityFlip.Application.*`, `GravityFlip.Infrastructure.*`, `GravityFlip.Presentation.*`.
- **No magic numbers:** grid size, max commands 8, micro-step cap 60, body order, solver cap 500,000, UI colours/fonts/sizes and budgets live in `GameConfig`/`UiTheme` ScriptableObjects or generated constants; protocol constants in domain (`MaxCommands=8`, `MicroStepCap=60`, `SolverCap=500000`).
- **Error handling:** domain returns explicit result codes (never exceptions for player input); infrastructure catches IO/parse errors and maps to `error_code`; no empty catch; no raw exceptions shown to players; logs sanitised (no PII/paths).
- **Logging levels:** `Dev` (editor/dev builds), `Info` (lifecycle in dev), `Warn` (recoverable), `Error` (sanitised). Release builds keep only Error in a local ring buffer (≤50 entries) for support diagnostics; nothing uploaded without consent.
- **Review rules:** every PR reviewed by one other developer/designer; domain PRs require a test; content PRs require `board-validate` pass and designer sign-off; no direct pushes to `main`; no per-frame allocations in hot paths; event subscriptions cleaned in `OnDisable`.
- **Git:** small imperative commits; Git LFS for binaries; tags for releases; no secrets/binaries >50 MB in normal git; main protected; release branches from tags.
- **Third-party packages (initial list; versions pinned at M1 and recorded in `LIC-001..014`):** Unity Input System 1.x, TextMeshPro, Unity Test Framework, Addressables 2.x, URP 2D (Unity Companion License or built-in packages). Fonts: Fredoka, Nunito Sans (SIL OFL 1.1). Tools: Git LFS (MIT), Krita/Blender/GIMP optional (GPL — original art output unaffected; verify tool licence rows). No third-party code copied from sibling repos.

---

## 10. Acceptance checklist (Unity Engineering module)

- [x] Unity version policy (6000.3 LTS, exact patch at start), URP 2D, packages and reproducible build steps recorded.
- [x] Scenes, assembly boundaries and 19 key systems with responsibility, interface/events, failure/offline behaviour and test hooks.
- [x] Ads, purchases, analytics, consent and notifications behind interfaces; no ads/IAP/notification systems exist; core gameplay never depends on optional services.
- [x] Save is atomic with backup, schema version, migration chain, size cap, clock-manipulation rule and recovery procedure.
- [x] Physics determinism approach explicit (no physics outcomes; pure integer micro-step gravity engine shared with solver; 100-run two-device proof test specified).
- [x] Performance budgets for low/mid/high Android + desktop with 60 FPS target / 30 floor, memory, load time, build size, GC 0 B/frame and 30-minute soak; restart target references `mechanics.md`.
- [x] Platform adaptation table covers Android, iOS, Windows, macOS; policy entries referenced (`POL-001..010`); WebGL N/A with reason.
- [x] Debug/cheat menu listed and proven stripped by compile gate + CI scan/`TC-BLD-001`.
- [x] Multiplayer/network: not requested; no networking designed.
- [x] Coding standards, folder structure, logging, review and LFS rules recorded; third-party licences listed for `LIC-*`.
- [x] Build/CI/release/rollback/kill-switch plan recorded.
- [x] Honest status: no build, test, profile, soak or device measurement exists yet — Gate 6 verification `HOLD`.

**Compliance note:** This file owns technical architecture, save, determinism implementation, budgets, platform adaptation, CI and cheats. Rules/state machines live in `mechanics.md`; UI structure in `screens-and-ui.md`; content schema in `levels.md`; analytics schema in `analytics-privacy.md`; policy URLs in `registers/policy-register.md`; tests in `test-notes.md`.
