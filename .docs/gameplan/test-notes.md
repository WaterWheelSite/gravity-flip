# Test Notes, QA Plan and Playtest Protocol — Gravity Flip — The World Upside Down

Owner of: test strategy, 118 planned test cases `TC-*`, prototype scope/protocol/result record, playtest protocol, `TEMP-ASSET` placeholder list, defect severity and release exit criteria. Rules/state machines live in `mechanics.md`; room data in `levels.md`; performance/save budgets in `technical-plan.md`; accessibility/localization tests in `accessibility-localization.md` (summarized here as `TC-A11Y-*`/`TC-LOC-*`).

**Status:** Design-stage. **No build exists yet, so every test case below is `Not run — HOLD (no build)` and the prototype outcome is `HOLD — awaiting prototype test results` (`OQ-013`).** No pass/fail claim is made; counts, timings and outcomes are `ASM` until measured. The design-time Python simulator verified the 24 room specifications and intended solutions (see `levels.md` §5–§6), but that is **not** the Unity build or `Tools.BoardHarness`; runtime tests remain unexecuted.

---

## 1. Test strategy

- **Levels:** EditMode tests for the pure integer domain (`Game.Domain`: micro-step engine, zone snapshot, bridges, barriers, docks, switches/gates/Core, solver replay, progress, save model, config); PlayMode integration tests for scenes/flow/UI/input/audio/analytics adapters; headless CI `Tools.BoardHarness` for all 24 rooms (schema, solver ≤500,000, intended-solution replay, solver parity, hints, line lengths, ID coverage); manual device passes for touch, layout matrix L1–L7, screen readers, colour-blind simulation, reduced motion, photosensitivity, sound-off and 30-minute soak.
- **Device matrix:** (a) low-end Android 2 GB RAM class (Android 8–10), (b) mid Android (1080p, Android 12+), (c) high Android/flagship (20:9), (d) iPhone SE-class small screen, (e) modern iPhone (notched), (f) Windows 10 x64 desktop keyboard + mouse, (g) macOS 12+ (Apple Silicon) if shipping macOS. Minimum pass set = 1 low-end Android, 1 notched Android, 1 modern iPhone, 1 Windows desktop. Every manual pass records device, OS, build SHA and screenshot/log evidence.
- **Environments:** Editor (2026.2 dev), Development build on device (cheats on), Release candidate build (cheats stripped), final store build (same commit + store signing).
- **Test data:** 24 room definitions (`levels.md`; 2 machine JSON files delivered), one synthetic v0 save fixture, one corrupted-save fixture, one full-progress fixture, RESTORE and HOLD ending fixtures, long-text pseudo-locale fixture, turbulence oscillation fixture, multi-body conflict fixtures.
- **Evidence:** automated results attached to CI job; manual passes recorded with screenshots/video clips and a pass/fail line referencing the TC ID; defects logged with severity P0–P3, owner, build, reproduction steps and linked TC ID.
- **Entry criteria:** prototype playable end-to-end for 4 rooms (LVL-01-01, 01-04, 01-05, 02-03) with placeholder assets; build loads; harness validates all 24 room specs. **Exit criteria:** see §6.
- **Traceability:** every TC maps to at least one requirement in `registers/traceability.csv`; every `REQ-001..REQ-032` maps to at least one TC.

---

## 2. Prototype plan (P1 + P2) and Gate 4 record

**Purpose:** cheaply test the core loop and the largest design risks before full production. Build only **LVL-01-01 First Tumble**, **LVL-01-04 A Bridge of Pull**, **LVL-01-05 The Kite-Rigger's Lift** and **LVL-02-03 The Glider's Perch** with `TEMP-ASSET-001..020` placeholders, the real integer gravity engine, program strip, direction buttons, dial select/rotate, Run/Speed/Rewind/Undo/Clear, result diagnostics, auto-rewind, step track, one story beat overlay, simple menu/Atlas placeholders and basic SFX placeholders (`SFX-OBJ-*`, `SFX-UI-*`). Target **3–5 days** of one Unity developer with the domain model ported first.

| Item | Plan |
|---|---|
| Prototype P1 — First Tumble + A Bridge of Pull | Tests: is writing a short sequence of gravity directions + pressing Run immediately understandable and satisfying? Does Flip's tumble + per-step ripple read clearly? Does the Tether Orb bridge "aha" land (two objects become a path)? Is the result chip + auto-rewind encouraging? |
| Prototype P2 — The Kite-Rigger's Lift + The Glider's Perch | Tests: does rotating a Dial and watching a whole Gravity Zone turn read without text overload? Is the zone snapshot rule understandable ("a zone decides the fall of anyone who starts a command inside it")? Do Rescue Pods + Dock Pads + the Beacon coordinate clearly in one plan? Does the first world-awake landmark feel rewarding? |
| Prototype tasks | (1) Moderated think-aloud: 5 target players (age 13+, puzzle/adventure-adjacent) play all 4 rooms, max 25 min. (2) Ask them to explain in their own words what a Gravity Zone, an Axis Dial and a Tether bridge do after first encounter. (3) Observe time to first Run, first-run success, total Runs, hints requested, whether they can predict where Flip will stop before pressing Run, and whether they can explain why the bridge formed. (4) Post-session Thank You Test question and 1–5 "want more?" question. |
| Prototype measures | First-try % per room vs targets (LVL-01-01 80 % prototype threshold vs 96 % launch target; 01-04 60 % v 84 %; 01-05 70 % v 82 %; 02-03 70 % v 80 %); median Runs per room (targets ≤1.5, ≤2.0, ≤2.5, ≤2.0); time to first Run ≤40 s on 01-01; ≥4/5 correctly explain zones/dials/tether in their own words; ≥4/5 positive Thank You Test; no one describes the outcome as random or unfair; 0 crashes/P0 blockers. |
| Prototype pass thresholds (`FACT` from `references/quality-gates-and-validation.md` + `profile.md`) | Target: ≥4/5 understand goal & program/Run rule of first two rooms unaided; ≥4/5 want next room; median enjoyment ≥4/5; median fairness ≥4/5; ≥4/5 unprompted explanation of own program causing the movement; ≥4/5 explain zone snapshot after P2 (with hint if needed); 0 crashes/P0; input-to-feedback ≤100 ms on minimum device. Hard thresholds: LVL-01-01 first-try ≥80 %; 01-04 ≥60 %; 01-05 & 02-03 ≥50 %; first Run ≤60 s on 01-01; ≥3/5 succeed unaided; ≥4/5 positive Thank You Test; no "random/unfair" reports. |
| Fail / revise rule | If a threshold fails: record the specific fix (e.g., direction buttons clearer, Run lever bigger, zone snapshot tutorial TUT-007/TUT-011 rewritten, bridge gap hint, result chip wording) in `decision-log.md`, retest with the revised prototype before M2; retest results recorded as `MEASURED`. |
| Placeholders | `TEMP-ASSET-001..020` (see §5); final replacement tracked in `art-assets.md` §5 and asset audit. |
| **Recorded outcome** | **HOLD — awaiting prototype test results (`OQ-013`).** No prototype build, playtest or measurement has been performed in this planning run. The design package is complete and ready to build; Gate 4 remains `HOLD` until real test evidence exists. No `PASS` is claimed. |

---

## 3. Test cases (118 planned)

Legend for **Pri**: P0 = blocks release/core loop; P1 = must pass before launch; P2 = polish/regression. **Status** for every row: `Not run — HOLD (no build)` unless a future test record replaces it. Type codes: U = EditMode unit, H = headless harness (`Tools.BoardHarness`), P = PlayMode, M = manual/device, D = device/perf, S = static/CI audit.

### 3.1 Gameplay, gravity rules and determinism (24)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-GP-001` | P0 | U+P | Determinism: run 20 representative rooms/programs (incl. LVL-01-06, LVL-03-04, LVL-04-06) 100× in Editor and on low-end Android + desktop; record outcome, commandsUsed, step counts, final cells and state hash | All 100 runs per case identical ordered timeline, outcome and hash on both platforms | REQ-001..004, REQ-017 |
| `TC-GP-002` | P0 | U | Micro-step rules: each body type moves one cell per micro-step in its effective direction; walls/closed gates/out-of-bounds/bridges/blocking bodies stop it; bodies may move into cells vacated in the same step; simultaneous moves; no two bodies share a cell | Every fixture matches `mechanics.md` §3.4; no overlap or out-of-bounds ever occurs | REQ-001, REQ-002 |
| `TC-GP-003` | P0 | U | Zone snapshot fixtures: body starting inside a zone with direction L and command U moves L for the whole command even after leaving the zone; body starting outside a zone that moves into it keeps the command direction for that command; next command re-evaluates | All fixtures match §3.3 exactly; direction never changes mid-command | REQ-001, REQ-008 |
| `TC-GP-004` | P0 | U | Object rule table: Crate/Pod/Orb fall/slide; Switch latches on occupancy; Gate open iff all linked switches latched; Barrier breaks on target; Dock latches Pod at command end; Tether bridge geometry; Dial→zone mapping N→U, E→R, S→D, W→L; Core latches; Beacon goal | Every object fixture matches `mechanics.md` §3.4/§4; no object re-fires or unlatches during a run | REQ-002, REQ-003, REQ-013 |
| `TC-GP-005` | P0 | U | Multi-body ordering, trains and conflicts: train of pods moving together into vacated cells; two bodies targeting the same cell (mixed zone directions) keep lower body order (FLIP, crates, orbs, pods); swaps allowed; body behind blocked body stops | All ordering fixtures produce the deterministic documented result | REQ-001, REQ-002 |
| `TC-GP-006` | P0 | U | Purity/ordering: run the same program with bodies inserted in different dictionary/list orders and on different machines; `Game.Domain` uses no physics/Random/DateTime/float; hash stability | Identical events and hash; domain tests prove no forbidden API usage | REQ-001, REQ-017 |
| `TC-GP-007` | P1 | U | 60 micro-step cap: construct an oscillating zone-mix fixture and a deliberately long chain; run a multi-command program | Command stops at 60 micro-steps, sets `turbulence`; no hang/exception; next command still runs; if goals met at that command end the run is COMPLETE | REQ-001, REQ-007, REQ-017 |
| `TC-GP-008` | P0 | U | Completion rules: all four goal conditions (Flip on Beacon, all Switches latched, all Pods docked, Core active when present); early COMPLETE stops program and ignores trailing commands; incomplete diagnostics list exact unmet conditions | COMPLETE only when every condition true at a command end; details fields (`flipAtBeacon`, `missingSwitches`, `undockedPods`, `coreActive`, `turbulence`) accurate | REQ-005 |
| `TC-GP-009` | P1 | U | Latching edges: Pod passes through its dock mid-command without docking; Pod resting on dock at command end docks and becomes solid; Core latches on any body occupancy and stays active; Gate stays open once linked switches latched; Switch stays latched after body leaves | Every latch fixture matches design | REQ-003, REQ-005 |
| `TC-GP-010` | P1 | U | Barrier edges: two bodies target same unbroken barrier in one micro-step → breaks once, both stay that step; barrier broken for rest of run; Rewind restores it; body continues next step | All barrier fixtures match design; no body destroyed | REQ-003 |
| `TC-GP-011` | P1 | U | Dial rotation rules: rotatable dials 4 rotations return to initial; fixed dials reject rotation; linked zones update direction; two dials on separate zones independent; rotation only in BUILD; Undo reverts | Rotation rules match §2/§4; fixed dials produce reason code | REQ-003, REQ-007 |
| `TC-GP-012` | P0 | U | Program editing rules: select slot, set direction, overwrite, delete, clear; empty slots ignored; gaps allowed; 8-slot max; delete empty / set when full rules; invalid edits return reason codes and leave program unchanged | Every edit fixture matches `mechanics.md` §3.2/§2; no out-of-range command stored | REQ-006, REQ-016 |
| `TC-GP-013` | P0 | U | Attractor Bridge geometry fixtures: aligned horizontal and vertical orbs with gap ≥1 form bridge on in-between cells; adjacent orbs (gap 0) no bridge; wall/closed gate/unbroken barrier/docked pod/other body between blocks bridge; bridge solid for every body including owning orbs; alignment broken removes bridge | Every fixture matches §3.4 step 2; bridges recompute each micro-step | REQ-003 |
| `TC-GP-014` | P0 | U+P | Speed/skip invariance: same program across ×1/×2/×4 and hold-jump; compare final state, commandsUsed, steps, hash | Identical outcome/state/hash at all display speeds; only playback timing differs | REQ-001, REQ-004, REQ-017 |
| `TC-GP-015` | P0 | P | Pause/resume during a run via Pause button, Esc, app background, focus loss at several command/micro-step positions | Playback freezes at exact `(command, micro-step)`; no logic advances; resume continues from same step; final result unchanged | REQ-017, REQ-025 |
| `TC-GP-016` | P0 | P | Incomplete run: watch result chip; auto-rewind; manual Rewind during chip; immediate Run after | Chip shows honestly for 1.6 s; auto-rewind 400 ms restores bodies, barriers, switches, pods, Core, bridges; program and dial orientations unchanged; manual Rewind skips wait; immediate Run re-runs same result | REQ-015, REQ-016 |
| `TC-GP-017` | P0 | P | Edit recoveries: Undo after slot set/delete/dial rotate/clear (≥256 history); Clear Program; Rewind after a finished run; Reset Room via Pause; verify no fail/lose screen anywhere | Undo restores previous edits (disabled in RUN/RESULT); Clear removes commands only; Rewind restores bodies only; Reset restores empty program + authored dials + start bodies in ≤1 s; no fail screen exists | REQ-006, REQ-016 |
| `TC-GP-018` | P1 | P | Run interaction: empty program Run; rapid Run taps; Speed cycle & hold 400 ms; new room speed reset; Run lever swaps to Speed chip in run | Empty Run shows toast + INCOMPLETE without crash; 300 ms Run debounce; ×1=normal, ×2/×4 faster; hold-400 ms jumps to final settled state; speed resets to ×1 next room | REQ-004 |
| `TC-GP-019` | P1 | P | Pause arm logic for Clear Program and Reset Room; verify reset restores authored state and does not alter completed rooms | First tap arms "Tap again" for 2 s and auto-cancels; second tap acts; completed-room progress untouched | REQ-006, REQ-016 |
| `TC-GP-020` | P1 | P | Payoff timeline: complete a non-final room; measure final settle → world-awake start → vignette skip/end → Room Complete timeline | World-awake begins ≤250 ms after final settle; vignette ≤1.8 s and skippable after 0.8 s; Room Complete timeline ≤1.8 s to buttons; Clean Program only with 0 hints, 0 clears, exactly 1 Run; no scores/stars/timers | REQ-015 |
| `TC-GP-021` | P0 | U+P | Landmark persistence: complete each room; watch vignette; close card; return to Atlas; relaunch; replay beat; verify landmarks `WR-01..WR-24` distinct and awake | Landmark transforms once, persists awake in save/Atlas/Journal; no duplicate reward on revisit; completed room not replayable from Atlas except LVL-04-06 ending revisit; no lost progress | REQ-011, REQ-020 |
| `TC-GP-022` | P1 | H | Solver `--validate-all` over all 24 rooms: solution within 500,000 simulated programs; intended solution replays COMPLETE; shortest solver program matches authored intended; hint generator returns valid next action from start and after partial edits | Every room solvable and matching intended; hints match solver; 0 failures; report includes program counts | REQ-010, REQ-018 |
| `TC-GP-023` | P1 | P | Auto-assist: idle in BUILD 120 s; perform input; 3 consecutive incomplete Runs; wait 5 min; trigger during overlays/Pause | Idle pulse once at 120 s, stops on input, repeats max once/5 min; 3-run nudge shows Tier-1 line once; no pulse during run/overlays/Pause; never blocks input | REQ-018 |
| `TC-GP-024` | P0 | U+P | Final room LVL-04-06: intended solution (D1 stays W, D2 ×2, U,D,R,D) → 3 pods docked, Switch S1 latched, Core active, Flip on Beacon → world-awake → Final Choice; defer ("Not yet"); confirm RESTORE; separate fixture HOLD; reload and verify flags | COMPLETE only at final command; Final Choice appears; defer keeps `final_choice=NONE`; RESTORE saves RESTORE + `STB-034`; HOLD saves HOLD + `STB-035`; both epilogues persist in `epilogues_seen`; replay can change choice with confirm | REQ-005, REQ-029 |

### 3.2 Content and room data (6)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-DAT-001` | P0 | H | Validate all 24 `room-schema/1` specs: required fields, IDs unique, 20×12 bounds, unique cells (no wall/object/body/dial/dock overlaps beyond allowed marker cells), zone rects in bounds, dial→zone links exist, pods/docks valid, goal present, hints all three tiers | All 24 valid; 0 errors; each room has id/chapter/order/title/tier/type/goal/hints/intendedSolution | REQ-001, REQ-010 |
| `TC-DAT-002` | P0 | H | Compare room data with `levels.md` intended solutions (9 full samples + 15 compact specs + 2 JSON files); replay every intended solution; compare shortest solver result | All 24 intended solutions replay COMPLETE at the last command; shortest solver program and dial turns equal authored intended for all 24; meta (time/target/beat/music/tutorial) matches roster | REQ-009, REQ-010 |
| `TC-DAT-003` | P1 | H | Check story/tutorial text: `STB-001..035` present, each cell has two quoted lines ≤120 characters, speakers valid; `TUT-001..015` prompts ≤80 characters; beats mapped one per room | 35 beats complete and within limits; 15 prompts within limit; every room's storyBeat resolves to a valid beat | REQ-020, REQ-022 |
| `TC-DAT-004` | P1 | H | Data references: `WR-01..WR-24` unique landmark per room; `MYS-01..04`; `MUS-003/005/007/009` chapter tracks; `CH-01..04`; object types in enums; tutorial IDs valid; all IDs resolve in `registers/id-registry.md` | 0 dangling references; 24 unique landmarks; chapters/musics correct per room | REQ-020, REQ-032 |
| `TC-DAT-005` | P1 | H | Malformed room fixtures: missing field, wrong type, OOB cell, unknown object type, duplicate occupied cell, bad zone rect, dial pointing to missing zone, duplicate slot? (no slots) → validator rejects with specific error code and location; UI would show `SYS-013` dialog | Each fixture rejected with a precise error; game would not crash; error dialog path verified in PlayMode stub | REQ-010, REQ-025 |
| `TC-DAT-006` | P1 | H | Content pipeline/counts: 4 chapters × 6 rooms = 24; 9 full + 15 compact; types count (Tutorial 4, Standard 10, Story 4, Relief 3, Finale 4); 2 JSON examples parse; post-launch proposals marked as proposals | Counts match `levels.md` §1/§6; no missing room; JSON files valid `room-schema/1`; backlog clearly marked | REQ-009, REQ-011 |

### 3.3 UI, screens and navigation (14)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-UI-001` | P0 | P | Boot → Main Menu → Gravity Atlas → LVL-01-01 Room Intro → Gameplay → Pause → Resume → Journal → Credits → How to Play → back chain | Every transition uses `SCR-*` IDs; no dead end or missing back; loading states shown within thresholds | REQ-007, REQ-025 |
| `TC-UI-002` | P0 | P | Back button (Android/Esc) from every screen/popup during BUILD, RUN, RESULT, Pause, Journal, Settings, Final Choice, dialogs, overlays | Closes top popup first; opens Pause in gameplay; during a run freezes command/micro-step without discarding program/dials; Final Choice "Not yet"; exit confirm only from Main Menu | REQ-025 |
| `TC-UI-003` | P1 | P+M | Tap every clickable element rapidly 10× (Continue, Next Room, Run, hint Next, tabs, toggles, final confirm, direction buttons) | Debounce ≥300 ms nav/confirm (toggles 150, hint Next 250, slot/direction/dial 80); one action per intent; room-complete save idempotent; no duplicate screens or rewards | REQ-025, REQ-026 |
| `TC-UI-004` | P1 | M+D | Measure interactive target bounds across L1–L7 layouts | All interactive targets ≥96×96 px at 1080p reference; slots 96×96 with 12 px gaps; direction 112; Rotate 128; Run 176; 16 px gaps; none clipped; thumb-zone primary actions reachable | REQ-024, REQ-031 |
| `TC-UI-005` | P0 | P | Lifecycle: background/focus loss during BUILD, RUN (several commands), story auto-advance, Room Complete card, overlays; return | Auto-pause; command/micro-step frozen; audio ducked/muted; save flushed; resume restores exact step; no progress lost | REQ-025, REQ-017 |
| `TC-UI-006` | P1 | P | Result chip diagnostics for each outcome/variant: incomplete, goal_unmet (names switch/pod/beacon), turbulence, complete | Chip text names real unmet conditions ("Still to do: dock Pod P1"; "Still to do: Switch S1 off"; "Still to do: Flip not at Beacon"; "Too much turbulence — try fewer moves"); up to two conditions then "+n more"; readable ≤2 lines; auto-dismiss 1.6 s | REQ-005, REQ-024 |
| `TC-UI-007` | P1 | P | Step track, zone arrows, direction badge, bridge beam visibility: select each slot and dial; run a long program; pause and rewind | Step track shows micro-step notches and advances during run at all speeds; zone chevrons show linked directions; Flip badge shows chosen direction at command start; bridge beams visible; reset to initial after Rewind | REQ-014 |
| `TC-UI-008` | P1 | P | Gravity Atlas across fixtures: new save, mid Ch1–Ch4, all complete, post-game | Correct node states locked/ready/current/complete/awake; landmarks asleep/awake; mystery markers hidden/revealed/answered; only next room enterable; completed nodes show Awake card + Replay Beat; LVL-04-06 revisit available post-game | REQ-011, REQ-021 |
| `TC-UI-009` | P1 | P | Chain Journal: 4 tabs, empty journal on fresh save, discovered beats, friends (Tessa, Mossback, Warden), landmarks, legend, Replay Beat from each entry point | Empty state message; only discovered entries shown; Replay never changes save/progress; back returns to exact scroll/tab; legend shows all commands/objects/zone snapshot rule | REQ-020, REQ-021 |
| `TC-UI-010` | P1 | P | Pause arm logic: tap Clear Program once, wait 2 s; tap Reset Room once, wait 2 s; then confirm each; Quit to Atlas | First tap arms "Tap again", auto-cancels 2 s; second tap acts; Quit to Atlas asks confirm; program/dial orientation retained on Resume | REQ-025 |
| `TC-UI-011` | P0 | P | Complete every room type; verify Room Complete card, Clean Program logic, next-room flow, chapter 6th room chapter card, LVL-04-06 path | Room Complete shows truthful summary only; Clean Program only for 0 hints, 0 clears, exactly 1 Run; next room intro loads; chapter 6th → chapter card; LVL-04-06 goes to Final Choice, not Room Complete | REQ-015, REQ-022 |
| `TC-UI-012` | P1 | P | Tutorial coach overlay: all 15 prompts trigger once, skip, wrong input, replay from How to Play, returning player | Prompts show exact text; skip marks seen; wrong input nudges without blocking; replay card-only; seen prompts never auto-show again | REQ-012, REQ-019 |
| `TC-UI-013` | P1 | P | Pause during Final Choice/Story/Companion; idle 10 min in menu, Atlas and a room | No fail/timer penalty; music/ambient behave per rules; Final Choice stays open; nothing auto-selects or degrades | REQ-024, REQ-029 |
| `TC-UI-014` | P1 | P | Story beats: auto-advance in full motion, tap after 0.5 s, skip after 0.5 s, chapter chains, long lines, reduced motion | Auto-advance 4.5 s only in full motion; skip disabled first 0.5 s; skip fires `story_skipped`; 2 lines readable; 150 % grows plate; reduced motion never auto-advances | REQ-020, REQ-022 |

### 3.4 Input and controls (5)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-INP-001` | P0 | P | Touch play: tap slot → tap direction button; overwrite filled slot; delete via clear notch; tap dial → Rotate; tap Run; tap Speed/Rewind/Undo/Clear | Intents map exactly per `CTRL-01..14`; 80 ms slot/direction/dial debounce; auto-advance focus to next slot; no gesture-only action required; both touch and keyboard work | REQ-007, REQ-008 |
| `TC-INP-002` | P0 | P | Keyboard-only play from boot to epilogue using `1–8`, arrow keys/WASD, `Backspace/Delete`, `R`, `Space/Enter`, `F`, `Shift+F`, `X`, `Z`/`Ctrl+Z`, `H`, `Esc`, `Tab` | Every action reachable; focus ring visible; no keyboard trap; shortcuts work in every state they are valid | REQ-007, REQ-024 |
| `TC-INP-003` | P1 | P | Invalid inputs: rotate fixed dial, delete empty slot, tap direction when no slot focus and all 8 slots filled, drop on empty area, Run with empty program | Rejected softly with tooltip/reason code or toast; program/dials unchanged; no crash or corruption | REQ-006, REQ-007 |
| `TC-INP-004` | P1 | P | Rotate repeat: single `R`, rapid `R` taps, hold-like repeat, 4 rotations return, fixed dial click | 80 ms debounce; repeat after 350 ms every 160 ms when held; each step rotates exactly 90° clockwise; 4 steps return; fixed dial rejects | REQ-007 |
| `TC-INP-005` | P1 | P+M | Input during RUN, RESULT, overlays and Pause; OS back gesture; pointer leaving window | Edits rejected during RUN/RESULT; only Speed/hold jump/Pause/Rewind active; Back follows rules; stuck drag/hold cancelled on pointer exit/focus loss | REQ-007, REQ-025 |

### 3.5 Tutorial, hints and onboarding (4)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-TUT-001` | P0 | P | Fresh save: play LVL-01-01 with only tutorial prompts; track TUT-001..003 triggers | Prompts appear in order at specified triggers; each teaches one action; completion advances; no prompt blocks Run/Pause | REQ-012, REQ-019 |
| `TC-TUT-002` | P1 | P | Skip each tutorial prompt; confirm `tutorial_seen[]` saved; relaunch and re-enter room | Skipped prompt does not show again; room remains playable; How to Play lists and can replay it | REQ-012, REQ-019 |
| `TC-TUT-003` | P1 | P | Fresh-save walk through all 15 tutorial triggers across rooms (dev jump tool) | All 15 `TUT-001..015` reachable with exact ≤80-char text; wrong input on each nudges and keeps prompt; no duplicated prompts on resume | REQ-012, REQ-019 |
| `TC-TUT-004` | P1 | P | Hint popup: open Tier 1, advance to 2, 3, Show-me; close; edit program/dial; reopen; no-solution fallback fixture | Tier text matches solver from current program/dials; Show-me pulses exact target 2.5 s; Next hint debounced 250 ms; closing resumes BUILD; fallback shows authored Tier 1/2 only and logs error | REQ-018 |

### 3.6 Save, persistence and progress (6)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-SAV-001` | P0 | P+U | Kill app mid-write (simulated at each write stage: tmp write, backup replace, rename); relaunch | Save is either previous complete save or new complete save; never partial/corrupt; backup intact | REQ-026 |
| `TC-SAV-002` | P0 | U+P | Storage-full / permission-denied on save | Previous save retained; friendly `SCR-SYS-05` "Progress is saved, but the file could not be written." Retry/Continue; session continues in memory | REQ-026 |
| `TC-SAV-003` | P0 | U+P | Corrupt `save.json` with valid `save.bak`; launch | Backup loads; gentle notice shown; completed rooms/journal/settings restored; `save_corrupt` logged (consent required) | REQ-026 |
| `TC-SAV-004` | P0 | U+P | Corrupt both main and backup; launch | Fresh save starts without crash; notice shown; no silent data loss without message | REQ-026 |
| `TC-SAV-005` | P1 | U | Migration fixture `schema_version:0` (synthetic) → v1; unknown newer version; missing optional fields | v0 migrates all fields to v1 defaults; unknown newer loads backup or fresh with notice; missing optional fields get safe defaults | REQ-026 |
| `TC-SAV-006` | P1 | U+P | Rapid saves, max-size state, save during Pause/background/quit, device clock change; relaunch mid-room | Debounced ≤300 ms; atomic; ≤64 KB; settings/consent/progress persisted; clock changes no effect; unsolved in-room program/dials/bodies are NOT saved and room starts initial | REQ-026, REQ-021 |

### 3.7 Progress, companions and endings (4)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-PRG-001` | P0 | U+P | Fresh save: only LVL-01-01 enterable; complete rooms in order through all 24 | Only completed room + next unlock; chapters unlock after sixth room; no skips; all 24 reachable in sequence | REQ-010, REQ-011 |
| `TC-PRG-002` | P0 | P | Tessa and Mossback Companion Cards: reach LVL-01-06 and LVL-02-06; check card copy, flags, Journal Friends, Warden Friends after STB-032, save | Tessa card after LVL-01-06; Mossback after LVL-02-06; flags `narrative.companions.tessa/mossback` true; Warden appears in Friends after STB-032; `ANL-016` fires once each | REQ-012, REQ-020 |
| `TC-PRG-003` | P1 | P | Journal discovery rules: play rooms skipping optional beats via fixtures; check hidden vs revealed entries; mysteries MYS-01..04 states | Only discovered beats show; mysteries update at STB-009/017/022/025/029/030/031/032/033 as designed; no spoilers before discovery | REQ-020, REQ-021 |
| `TC-PRG-004` | P0 | P | Endings: choose RESTORE; relaunch and check Atlas/post-game; separately fixture HOLD; check epilogue cards, STB-034/035, music MUS-015/016, flags, analytics | Chosen epilogue plays, `narrative.final_choice` persists, `epilogues_seen` updated, post-game Atlas accessible, other ending not auto-played, replaying LVL-04-06 gives choice again with confirm | REQ-029, REQ-020 |

### 3.8 Audio, music and haptics (12)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-AUD-001` | P1 | P | Boot → Menu → Atlas → each chapter room: confirm correct `MUS-*` track/layer and crossfades | Menu MUS-001, Atlas MUS-002, chapters MUS-003/005/007/009; melody layers MUS-004/006/008/010 fade in +900 ms after first room-complete progress; fades match `animation-audio.md` §2.2 | REQ-013 |
| `TC-AUD-002` | P0 | P+M | Trigger every SFX event; compare against sound register and visual substitute | Every `SFX-*` fires on its event with ≤100 ms latency; no missing/placeholder audio; priority/mix groups as specified; sound-off substitute visible | REQ-013, REQ-023 |
| `TC-AUD-003` | P1 | P | Verify SFX variant rotation (±2–4 % pitch) on repeated tap/drop/dial/step/whoosh events and max 3 same-ID per 120 ms | Variants rotate without immediate repetition; same-ID cap respected; no clipping | REQ-013 |
| `TC-AUD-004` | P1 | D | Voice count: cascade/run peak + world-awake + Room Complete with music + character motifs | ≤24 simultaneous voices; voice stealing follows P1>P2>P3; P1 stinger never cut in first 300 ms; no dropouts | REQ-013 |
| `TC-AUD-005` | P1 | D | Integrated loudness and true peak measurement of music tracks and mix via loudness meter | Target −16 LUFS integrated ±1 LU, true peak <−1 dBTP (`ASM` target verified in build); no clipping | REQ-013 |
| `TC-AUD-006` | P1 | P | Ducking: quiet dip 200 ms before world-awake/Room Complete/chapter/final; music duck −6 dB under stingers; pause duck | Ducking attack ≤80 ms / release ≤300 ms; resumes to original level; no stuck ducked state after rapid transitions | REQ-013 |
| `TC-AUD-007` | P0 | P+M | Sound-off playthrough of first 4 prototype rooms and all 24 rooms in full build | Game fully completable; every state/result/story readable via visuals/text; no audio-only confirmation | REQ-013, REQ-023 |
| `TC-AUD-008` | P1 | P | Audio focus/lifecycle: phone call/notification/background/focus loss; audio unlock on first gesture; route change | Audio pauses/ducks, position resumes; no audio after background; route change continues cleanly | REQ-013, REQ-025 |
| `TC-AUD-009` | P1 | P | Music toggle off, SFX toggle off independently; volume sliders 0–10; relaunch | Music/SFX independent; slider changes applied; settings persisted; no sound when off | REQ-013, REQ-021 |
| `TC-AUD-010` | P1 | P+M | Haptics default off; enable; trigger HAP-001..007; disable | Off by default and persisted; vibration pattern only when on; turning off stops all vibration; visuals/sound remain | REQ-013, REQ-023 |
| `TC-AUD-011` | P1 | P | Final Choice/Epilogue music: MUS-014 plays unbiased at choice; confirm → MUS-015 (RESTORE) / MUS-016 (HOLD) with 400 ms crossfade; return Atlas MUS-002 | Correct track per choice; equal mix/level for both; no music error after returning | REQ-029, REQ-013 |
| `TC-AUD-012` | P2 | S | Audio asset audit: every `SFX-*` variant file + `MUS-*` file present, normalised, formats/lengths match register; no unused extra claims | 126 SFX files + 16 music tracks present and mapped; no missing IDs | REQ-013, REQ-032 |

### 3.9 Animation, VFX and feedback (8)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-ANI-001` | P1 | P | Button state sweep across all button types and states | Idle/pressed/disabled/focused/hover/selected animations match `ANM-UI-001..008/018`; press begins ≤80 ms; travel equals bevel px; spring 6 % overshoot in full motion | REQ-023 |
| `TC-ANI-002` | P1 | P | Fallback: disable animation assets/scripts and replay LVL-01-01 + LVL-01-04 | Game remains comprehensible via static states, result chip, step track and text | REQ-023 |
| `TC-ANI-003` | P1 | P | Object animation coverage during runs: Flip tumble, Crate/Pod tumble & land, Dock, Switch, Gate, Barrier crumble, Tether bridge form/fade, Dial rotate, Zone arrow wave, Beacon, Core, Landmarks | Each triggers its `ANM-OBJ-*` row; Flip tumbles cell by cell; bridge braids; dial rotates with zone wave; landmarks transform on complete | REQ-002, REQ-003, REQ-023 |
| `TC-ANI-004` | P1 | P | Character sheet playback: Flip idle/scurry/point/dial/cheer/worried; Tessa, Mossback, Warden sheets | All 17 sheets play correct frames/grid/frame-ms from register; Flip dial/push sheets sync with dial/lever; no atlas artifacts | REQ-012, REQ-023 |
| `TC-ANI-005` | P1 | P | Check all ambient layer loops per chapter + pause during popups/Pause/Story/Companion/Room Complete/background | Each `ANM-AMB-001..016` runs only in its chapter; pauses in overlays/background; no ambient in Final Choice backdrop except static bloom | REQ-023 |
| `TC-ANI-006` | P1 | P | Colour-combo ladder: trigger steps 1–5 and verify animation + pitch pairing + quiet dip + payoff timing | Step 1 Tick (140 ms, G4) → Step 2 Spark (220 ms, A4) → Step 3 Chain (360 ms, C5) → Step 4 Payoff (`ANM-VFX-004` + `SFX-VFX-004`, D5 chord ≤1.1 s) → Step 5 Milestone (`ANM-VFX-005` + `SFX-VFX-005`, E5 chord ≤2.4 s); 200 ms quiet dip before DM-019/023/024; no step skipped/stacked | REQ-014, REQ-015 |
| `TC-ANI-007` | P1 | P | Pooling/perf: 20-room run stress incl. LVL-04-06 + world-awake; GC and pool stats | Particle pools ≤64 normal / ≤120 payoff; gravity-step ripples ≤16; confetti ≤18; 0 B GC steady-state; no pool exhaustion visible | REQ-017, REQ-023 |
| `TC-ANI-008` | P1 | P+M | Reduced Motion: toggle on; compare every `ANM` row against alt | No camera pushes, parallax/ambient, character loops, tumble, ring expansion, bridge braid, barrier shards, dial spin, blooms, confetti, sweeps, bounce/wiggle, tutorial hand/arrow motion; static key poses/rings/labels; logic results unchanged | REQ-023 |

### 3.10 Accessibility and localization (22)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-A11Y-001` | P0 | M | Screen-reader pass on all 19 screens + bodies/objects/dials/zones/results with VoiceOver/TalkBack/Narrator | Every control has name/role/state; reading order logical; no unlabelled image buttons; objects announce kind/position/direction/dock/latch state | REQ-024 |
| `TC-A11Y-002` | P1 | M | Live announcements for command starts/settles, result chips, toasts, story, hints, tutorial, save error | Accurate, batched ≤1 per command settle, non-overlapping, polite except save failure assertive | REQ-024 |
| `TC-A11Y-003` | P1 | M | Colour-blind & greyscale simulation of all bodies/objects/directions/dial/zone/command/result states in standard and high-distinction palettes | All types distinguishable by shape/glyph/label; no meaning lost | REQ-024 |
| `TC-A11Y-004` | P1 | S+M | Contrast audit of all text tokens/surfaces and essential shapes + focus ring | Text ≥4.5:1 (computed 5.9–17.0:1); essentials ≥3:1; focus ring ≥3:1 | REQ-024 |
| `TC-A11Y-005` | P0 | P+M | Reduced Motion detailed coverage across all `ANM` rows (see `TC-ANI-008`) | Full reduced-motion list honoured; no residual motion loops; static alternatives clear | REQ-024 |
| `TC-A11Y-006` | P0 | M+D | Photosensitivity frame analysis of every VFX/overlay/character beat sheet | ≤3 flashes/s; no full-screen white; ≤25 % white core ≤2×/s; no strobe loops | REQ-024 |
| `TC-A11Y-007` | P0 | P+M | Text 150 % on all 19 screens × L1–L7 | No clipped/overlapped text; scroll/auto-height; targets ≥96 px remain; actions reachable | REQ-024 |
| `TC-A11Y-008` | P1 | P+M | High Contrast toggle all screens + board | Flat fills, 6 px outlines, no gloss/grain/parallax; ratios hold; readable | REQ-031, REQ-024 |
| `TC-A11Y-009` | P1 | M | Haptics default off; on/off patterns (see `TC-AUD-010`) | Default off; independent; visual/audio fallback always present | REQ-031, REQ-024 |
| `TC-A11Y-010` | P0 | P+M | Sound-off playthrough all 24 rooms | Complete via visuals/text only | REQ-023, REQ-024 |
| `TC-A11Y-011` | P1 | M+D | Touch target measurement across L1–L7 | ≥96×96 px; gaps ≥12–16 px; none clipped | REQ-031, REQ-024 |
| `TC-A11Y-012` | P0 | P | Keyboard-only full playthrough | Every action possible; focus ring visible; no trap | REQ-007, REQ-024 |
| `TC-A11Y-013` | P1 | P | Accidental action safety: Clear/Reset arm, Final Choice confirm, Reset progress dialog | Arm/confirm steps prevent loss; no solved room lost | REQ-031, REQ-029 |
| `TC-A11Y-014` | P1 | P | Pseudo-locale +35–40 % and 150 % text walkthrough | No truncation; wrapping works; scroll | REQ-024, REQ-030 |
| `TC-A11Y-015` | P1 | P | Pause/app-background/focus-loss during a run; verify freeze/resume | Playback freezes; no timers/loss; audio ducks; exact resume | REQ-025, REQ-024 |
| `TC-LOC-001` | P1 | S | Hardcoded string audit in scripts/prefabs/scenes | 0 hardcoded player-facing strings; all keys resolve | REQ-030 |
| `TC-LOC-002` | P1 | P | Pseudo-localization walkthrough with +35–40 % strings | No clipping/overlap; scrolls/auto-height; readable | REQ-030 |
| `TC-LOC-003` | P1 | P | Dual-size reflow 100 %/150 % across L1–L7 | No clipped/overlapping text; all actions reachable | REQ-024, REQ-030 |
| `TC-LOC-004` | P2 | S | Glyph coverage audit for Fredoka/Nunito Sans + fallback | All English glyphs/numerals 0–9 present; fallback defined | REQ-030 |
| `TC-LOC-005` | P1 | P | Story line fit check at 36 px/100 % and 150 % | Fits 2 lines at default; wraps cleanly at 150 % | REQ-020, REQ-030 |
| `TC-LOC-006` | P1 | S | ID integrity across code/data/strings | 0 unresolved `TUT`/`STB`/`WR`/`MYS` IDs | REQ-032 |
| `TC-LOC-007` | P2 | M | Store screenshot/copy review vs release build | Screenshots show shipping UI/copy; no outdated text | REQ-032 |

### 3.11 Analytics, privacy and consent (6)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-ANL-001` | P0 | P | Fresh install, consent not yet decided; play through first room and beyond without opening Consent; inspect queue/network | 0 analytics events queued, stored for sending, or transmitted before consent; gameplay unaffected | REQ-027 |
| `TC-ANL-002` | P0 | P | Decline consent on first card and in Settings; inspect queue; accept later; toggle off (withdraw) | Decline stores state locally, queues nothing, blocks nothing; accept enables schema events; withdraw purges queue immediately and stops collection | REQ-027 |
| `TC-ANL-003` | P0 | P | Consent granted: trigger each of `ANL-001..030` paths | Every event fires at specified moment with required params only; enums validated; no PII/free text; dedupe keys correct | REQ-027 |
| `TC-ANL-004` | P1 | P | Offline queue: exceed 200 events; lose network for 10 min; batch ≤20; backoff 5→60 s; kill app | Oldest events dropped at cap; batches ≤20; retry backoff correct; queue survives restart (file-backed); gameplay never blocked | REQ-027 |
| `TC-ANL-005` | P1 | P | Consent card placement: does not appear before first Room Complete; appears at most once; reopens from Settings; equal accept/decline | No pre-play request; reject equally prominent; no nagging; reopening works | REQ-027 |
| `TC-ANL-006` | P1 | S+P | Log sanitisation and experiment rules: inspect release logs, error payloads, flags | No paths/tokens/PII/raw exceptions; only whitelisted `error_code`; experiments limited to clarity items with guardrails recorded in DEC | REQ-027, REQ-032 |

### 3.12 Build, device performance and release audit (3)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-BLD-001` | P0 | S+M+D | Release build audit: cheats stripped (scan strings/assemblies + attempt long-press Pause), no `TEMP-ASSET` shipped, no hardcoded test hooks, LFS/version/build number correct, icon/launch screens right | Cheats and debug menu absent; zero TEMP assets; version/build correct; asset audit passes | REQ-032, REQ-017 |
| `TC-BLD-002` | P0 | D | Performance on device matrix: boot, room load, Reset Room, FPS in LVL-03-06/LVL-04-06 runs + world-awake, memory, build size, 30-minute soak | Meets `technical-plan.md` §5 budgets: 60 FPS target/≥30 floor; load ≤0.8 s low-end; reset ≤1.0 s; memory/download within budget; no leaks; memory stable after warm-up | REQ-017, REQ-028 |
| `TC-BLD-003` | P0 | D+M | Platform pass on Android/iOS/Windows/macOS: lifecycle, audio focus, safe areas, orientation lock, offline airplane mode, interrupt/background kill, install/update from previous build | No crashes; save survives update via migration; offline fully playable; orientation/audio/lifecycle behave per `technical-plan.md` §6; store-policy checks listed in `POL-*` | REQ-026, REQ-028, REQ-032 |

### 3.13 Playtest cases (4)

| TC ID | Pri | Type | Scenario and steps | Expected result | Req |
|---|---|---|---|---|---|
| `TC-PL-001` | P1 | M | Prototype think-aloud (5 target players, 4 prototype rooms): observe; record Runs, time, hint use, verbal explanations | Thresholds in §2 met (first-try %, first Run ≤60 s, ≥4/5 understand zone/dial/tether, Thank You Test ≥4/5) | REQ-010, REQ-012 |
| `TC-PL-002` | P1 | M | First-try & time targets on all 24 rooms with 3–5 players per difficulty band (post-prototype/soft launch) | Per-room first-try within ±15 pts of `levels.md` §1 targets or design fix logged; median time within 0.6–1.6× expected | REQ-010, REQ-018 |
| `TC-PL-003` | P1 | M | Comprehension: after playing rooms 01-05, 01-04, 02-04, 03-01, ask players to explain Zone snapshot, Tether bridge, Axis Dial, Gate/switch latch | ≥4/5 describe each correctly; any miss → clarity/hint/tutorial revision and retest | REQ-012, REQ-014, REQ-019 |
| `TC-PL-004` | P1 | M | Final Choice bias test: 10 players reach choice; no recommendation; measure choice, hesitation time, whether they feel both options fair | ≥80 % agree both options feel valid and non-judged; no player feels tricked; if bias reported → rewrite descriptions/prompt and retest | REQ-029, REQ-031 |

---

## 4. Playtest protocol (prototype and post-prototype)

1. **Recruitment:** 5 target players per round from the audience in `profile.md` (13+, puzzle/adventure players, mixed puzzle experience), mixed device familiarity; no team members or close relations. Consent: brief plain-language explanation of what is observed (input, time, comments, optional survey), no video/audio recording without separate explicit consent; no personal data stored; results reported anonymously and aggregated.
2. **Setting:** think-aloud, moderator reads neutral script ("Please play as you normally would and tell me what you notice out loud"); no leading praise or hints; 25-minute cap; moderator notes timestamps and events in an observation sheet keyed to TC IDs.
3. **Measures:** per-room time, Runs, hints (ANL events if built, otherwise manual stopwatch/notes), verbal comprehension quotes, nonverbal confusion (e.g., trying to drag Flip directly), Thank You Test yes/no, 1–5 "want to play more".
4. **Analysis:** qualitative coding of confusion points by room/feature; compare observed first-try/Runs/time against `levels.md`/`profile.md` targets; update `decision-log.md` with a `DEC` per change; re-test failed thresholds before the next milestone.
5. **Record:** written report with date, n (player count), profile mix, build SHA, per-room results, threshold verdicts (PASS/REVISE), changes made, and limitations. Stored under `.docs/playtests/` (not created yet; no result exists). **Prototype record currently: HOLD — awaiting prototype test results (`OQ-013`).**

### 4.1 Thank You Test wording

> "Would you like to play more of this game when it's ready?"

Yes / No. Pass = ≥80 % yes among those finishing ≥2 rooms (`TC-PL-001` ≥4/5), and the experience leaves players feeling warmth, curiosity and satisfaction (not drained or pressured). If failing, the response is a design/clarity/pacing fix, never added pressure.

---

## 5. Placeholder asset list `TEMP-ASSET-001..020`

Placeholders are in-engine only for the prototype; every one maps to final asset IDs in `art-assets.md` §5 and must be gone before beta. None may ship (`TC-BLD-001`).

| TEMP ID | Prototype placeholder | Replaced by (final) | Owner |
|---|---|---|---|
| `TEMP-ASSET-001` | Flip capsule sprite + ring | `ANM-CHAR-001..006`, `AST-OBJ-001` | Art lead |
| `TEMP-ASSET-002` | Tessa capsule sprite | `ANM-CHAR-007..009`, `AST-CHAR-002` | Art lead |
| `TEMP-ASSET-003` | Mossback block sprite | `ANM-CHAR-010..013`, `AST-CHAR-003` | Art lead |
| `TEMP-ASSET-004` | Keeper marker | `ANM-CHAR-014..017`, `AST-CHAR-004` | Art lead |
| `TEMP-ASSET-005` | Crate rectangle | `AST-OBJ-002` | Art lead |
| `TEMP-ASSET-006` | Pod circle + dock ring | `AST-OBJ-003`, `AST-OBJ-004` | Art lead |
| `TEMP-ASSET-007` | Switch diamond | `AST-OBJ-005` | Art lead |
| `TEMP-ASSET-008` | Gate bars | `AST-OBJ-006` | Art lead |
| `TEMP-ASSET-009` | Barrier square | `AST-OBJ-007` | Art lead |
| `TEMP-ASSET-010` | Tether orb + bridge beam | `AST-OBJ-008`, `AST-OBJ-009` | Art lead |
| `TEMP-ASSET-011` | Zone tint + arrow | `AST-OBJ-010` | Art lead |
| `TEMP-ASSET-012` | Dial circle + pointer | `AST-OBJ-011` | Art lead |
| `TEMP-ASSET-013` | Beacon + Axis Core boxes | `AST-OBJ-012`, `AST-OBJ-013` | Art lead |
| `TEMP-ASSET-014` | Program strip + slots | `AST-UI-023`, `AST-OBJ-014`, `AST-OBJ-015` | UI artist |
| `TEMP-ASSET-015` | Run lever button | `AST-UI-005`, `AST-OBJ-016` | UI artist |
| `TEMP-ASSET-016` | Rotate / Rewind / Speed controls | `AST-UI-004`, `AST-UI-007`, `AST-UI-006`, `AST-OBJ-017` | UI artist |
| `TEMP-ASSET-017` | Result chip | `AST-UI-025` variants | UI artist |
| `TEMP-ASSET-018` | Gravity step track HUD | `AST-UI-024` | UI artist |
| `TEMP-ASSET-019` | Story plate + companion card | `AST-UI-030`, `AST-UI-014` | UI artist |
| `TEMP-ASSET-020` | Chapter emblem / Atlas nodes | `AST-UI-018`, `AST-MAP-006` | Art lead |

---

## 6. Defect severity and release exit criteria

| Severity | Definition | Examples | Response |
|---|---|---|---|
| P0 | Blocks release: crash/data loss/soft-lock, core loop broken, privacy violation, save corruption | Gravity engine deadlock, save wipe, analytics before consent, room unsolvable, cheat ships | Stop-ship; fix + retest immediately; open P0 blocks release |
| P1 | Major: wrong result/zone snapshot/bridge/dock logic, broken navigation/back, missing required text/asset, unreadable at 150 %, flash over limit, hint mismatch | Wrong micro-step order, auto-rewind loses program, back exits room, screen-reader gap on key control, photosensitivity violation | Must fix before launch; regression test required |
| P2 | Moderate: layout imperfection, unclear microcopy, minor animation glitch, performance below target but ≥30 FPS floor, minor SFX mismatch | Chip overlaps strip at 21:9, button hover missing, ambient not paused in popup | Fix before launch if capacity; tracked |
| P3 | Minor/cosmetic: tiny polish, non-blocking inconsistency, optional enhancement | Slight 2 px shadow overlap, minor idle bob timing | Backlog/polish; may ship |

**Release exit criteria (all must be true with evidence):** 0 open P0/P1 defects; all P0 test cases executed and passing on device matrix; all P1 pass or have accepted, dated P2 waiver recorded in `decision-log.md`; all 24 rooms validated + solved + intended solution replays in Unity `Game.Domain`; `TC-BLD-001..003` pass (asset audit zero `TEMP-ASSET`, cheats stripped, perf budgets met, soak clean, save migration verified, offline/airplane-mode pass); accessibility tests pass on minimum device set; ethics re-audit all PASS/PASS-WITH-NOTE with no open FIX; policy register re-checked on submission day; release/legal checklist complete; privacy policy live and support contact filled. **Current status: not met — no build exists; Gate 6 `HOLD — verification pending`.**

---

## 7. Acceptance checklist (QA and Playtesting module)

- [x] Test strategy, levels, environments, device matrix, entry/exit criteria and evidence rules defined.
- [x] 118 planned test cases across gameplay/rules/determinism, content, UI, input, tutorial/hints, save, progress/companions/endings, audio, animation/VFX, accessibility/localization, analytics/privacy, build/device/release, playtests — each with priority, type, scenario steps, expected result and requirement link.
- [x] Prototype scope (4 rooms, placeholders, 3–5 days), protocol, tasks, measures and pass thresholds recorded; honest outcome `HOLD — awaiting prototype test results` (`OQ-013`), no fabricated PASS.
- [x] Playtest protocol, Thank You Test wording, recruitment/consent, analysis and report plan recorded; no PII collected beyond play need; no results claimed.
- [x] `TEMP-ASSET-001..020` placeholder list mapped to final assets; none may ship.
- [x] Defect severity P0–P3 and release exit criteria defined.
- [x] Traceability to `REQ-032`/`REQ-*` and `registers/traceability.csv` complete (see traceability file).
- [x] Status honesty: every TC `Not run — HOLD (no build)`; Gate 4 and Gate 6 remain HOLD.

**Compliance note:** This file owns tests, prototype/playtest plans and placeholder list. Rules/state machines live in `mechanics.md`; room intents in `levels.md`; budgets in `technical-plan.md`; accessibility/localization details in `accessibility-localization.md`. No result in this file is measured or claimed as PASS until a build and tests exist.
