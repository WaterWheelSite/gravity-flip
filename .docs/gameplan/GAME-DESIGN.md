# GAME-DESIGN — Gravity Flip — The World Upside Down

## 0. Document control

| Item | Value |
|---|---|
| Game title | **Gravity Flip — The World Upside Down** |
| Slug | `gravity-flip` |
| Repository | `https://github.com/WaterWheelSite/gravity-flip` (public, branch `main`, created 2026-12-23 — DEC-002) |
| Output root | `C:\Work\gravity-flip\.docs\gameplan\` |
| Preset | **Standard** (ASM-001; default selection, not user-confirmed — DEC-001) |
| Package version | **1.0.0** — Gate 1 + Gate 2 + Gate 3 (all active modules) + Gate 5 + Gate 6 assessment in one-go mode; Gate 4/6 evidence `HOLD` |
| Date | 2026-12-23 |
| Mode | **One-go** at the user's request ("Auto-accept edits / plan mode / bypass, dont ask any approval from me please proceed until the design and implementing plan is not generated") — Checkpoints 1–3 delivered in one run; no approval questions asked (DEC-001, DEC-021) |
| Source material | User brief "Gravity Flip — The World Upside Down" (FACT-USER, 2026-12-23) |
| Evidence labels | `FACT-USER`, `FACT-PROJECT`, `MEASURED`, `ASM`, `PROPOSAL`, `DEC`, `OQ`, `RSK` (+ psychology strength Research / Limited / Heuristic) |
| Owning files | Section files own their rules; this file is the complete master snapshot rebuilt after every gate/batch. |
| Status line | **Design and implementing plan complete at Standard depth on default assumptions (not user-signed). Prototype result: `HOLD — awaiting prototype test results` (OQ-013). Release readiness: `HOLD — verification pending`. Build-start gate: `HOLD — awaiting user acceptance/go-ahead for M0`.** |

**Build state:** Gate 1 (Understand), Gate 2 (Reuse audit), Gate 3 (Design, Batches A–D), Gate 5 (Production plan/traceability) and the mandatory `asset-engine.md` are complete. Because the user asked to proceed without approval questions, `ASM-001..ASM-018` and `OQ-001..OQ-012` remain **Open defaults** applied for planning; they are not silently marked confirmed. No Unity build, test, playtest, profiling, age rating, trademark search or legal sign-off exists; Gate 4 and Gate 6 remain `HOLD`. The design-time Python rules simulator verified the 24 room specifications and their intended solutions (all intended solutions COMPLETE; shortest solver results match authored intended), but that is not a Unity build or playtest. **No game code or runtime asset has been produced; this repository holds the design and build plan only.**

---

## 1. Executive summary

**Gravity Flip — The World Upside Down** is a story-driven **2.5D side-scrolling gravity-manipulation puzzle adventure** (puzzle primary + adventure/narrative). In **the Drift**, a colossal celestial machine called **The Axis** keeps floating islands, hanging villages, sideways forests and a sky-borne ocean in place by turning the slow pull of **Vael**, a sleeping sky-whale beneath the world, into a shared "Down". When the Axis is reversed, gravity breaks into patches. **Flip**, a tiny gravity-sensitive creature born from a shard of the Axis, wakes with the power to point gravity — one command at a time.

Players write a short **Gravity Program** of up to 8 directions (Down, Up, Left, Right), rotate **Axis Dials** that turn the gravity of entire **Gravity Zones**, and press **Run** to watch Flip, crates, rescue pods and paired **Tether Orbs** fall, slide, align, break barriers, latch switches, open gates and dock pods across a 20×12 floating diorama. Each region has evolved around its own "down": **The Upside-Down Village**, **The Falling Forest**, **The Hanging Ocean** and **The Broken City**. Every solved room permanently wakes its landmark and region.

The twist: gravity was reversed **on purpose**. **The Warden** turned the Axis to keep Vael asleep. At the Axis Heart, Flip makes one final choice — **RESTORE GRAVITY** (*The World Right Way Up*) or **HOLD THE FLIP** (*The Quiet Orbit*) — two hopeful epilogues.

- **Core identity:** *"When the world loses its sense of direction, one little creature must decide which way everything should fall."*
- **One thing that must be fun:** the "one little plan, the whole world tilts" payoff — writing three or four gravity commands, pressing Run, and watching Flip, crates, pods and orbs settle exactly as designed (or discovering precisely why they didn't).
- **Largest design risk:** programs become trivial or opaque trial-and-error as zones, the zone snapshot rule, tether bridges and multi-body locks stack (RSK-001/002/003).
- **Largest technical risk:** a deterministic integer micro-step engine + dial/program solver that stays fast across 24 rooms, matches runtime exactly, powers 3-tier hints, and holds 60 FPS on low-end mobile with layered 2.5D dioramas and world-awake VFX (RSK-005/006).
- **Smallest prototype (M0):** Unity 2.5D greybox of **4 rooms (~9–12 min)** with `TEMP-ASSET-001..020`: **P1 First Tumble + A Bridge of Pull** (LVL-01-01 + LVL-01-04) and **P2 The Kite-Rigger's Lift + The Glider's Perch** (LVL-01-05 + LVL-02-03), played by 5 target players (`test-notes.md` §2).
- **Business model (ASM):** premium one-off; no ads, no IAP, no live ops, no tracking, no account. **Platforms (ASM):** Android 8.0+ / iOS 15+ landscape touch-first + Windows 10 x64 / macOS 12+ desktop secondary. **English only** at launch. **Small team, 14–18 weeks to content-complete** (ASM-014).

---

## 2. Game Profile (owner: `profile.md`)

### 2.1 Identity

| Field | Value |
|---|---|
| Working title | **Gravity Flip — The World Upside Down** |
| Slug | `gravity-flip` |
| One-line concept | A story-driven 2.5D side-scrolling gravity-manipulation puzzle adventure in which Flip, a small creature born from a fragment of the celestial machine The Axis, programs short gravity sequences and turns gravity zones to guide falling bodies and save a world whose regions each evolved around a different "down". |
| Source material | User brief (FACT-USER, 2026-12-23) |
| Repository | No existing Gravity Flip repo among 78 WaterWheelSite repos → created `WaterWheelSite/gravity-flip` (public, DEC-002) |
| Status | Design package complete (Standard) in one-go mode; defaults Open (`ASM-001..018`); build-start gate HOLD pending user go-ahead; prototype/release verification `HOLD` |

### 2.2 Player Needs Profile

- **Primary player types:** **mastery seeker** (the "aha" of a short gravity program that lands every body exactly where it should) and **explorer** (what each region's civilization does with its own gravity, who turned the Axis, and what sleeps beneath).
- **Secondary player types:** **builder/creator** (composing a short program and watching the whole diorama execute it) and **narrative-immersed player** (Flip, Tessa, Mossback, The Warden; the gentle sky-whale Vael and the choice whether to wake it).
- **Top three needs served:** (1) **Competence** — deterministic, fair spatial-sequence puzzles where the player's own command program produces the "whole world tilts" payoff (Research: self-determination; Heuristic: flow/sawtooth); (2) **Curiosity** — who reversed the Axis, why every region has its own gravity, what is held beneath the world (Heuristic: information gap; Limited: narrative transportation); (3) **Ownership / relatedness** — the regions Flip permanently settles and the friends he makes (Heuristic: ownership; Limited: narrative transportation).
- **Needs intentionally not targeted:** social comparison, leaderboards, competitive urgency, FOMO/streaks, gambling-style variable rewards, spending-driven status, grind.
- **Why this player chooses this game:** gravity change is not only a movement trick — each region's people, buildings, plants and sea are shaped by a different "down," every program changes how the whole diorama falls, and solving a room permanently changes how its inhabitants live.
- **Thank You Test sentence:** *"The player will be glad tomorrow that they played because each program gave them a fair 'aha' — a short list of gravity flips that made a whole floating diorama settle exactly as planned — the region visibly changed for the better because of what they worked out, and they could stop at a clean point any time with no pressure to spend or hurry."*

### 2.3 Core experience

| Field | Value |
|---|---|
| Player fantasy | You are Flip — a small gravity-sensitive creature born from a shard of The Axis who can program local gravity direction and tip whole structures, guiding falling crates, rescue pods and tether orbs to bring a world turned upside down into balance. |
| Player promise | *"When the world loses its sense of direction, one little creature must decide which way everything should fall."* |
| Core action | Read a miniature floating diorama; set a short Gravity Program of up to 8 directions (Down, Up, Left, Right); rotate fixed Axis Dials that turn linked Gravity Zones; press Run and watch Flip, crates, rescue pods and tether orbs fall, slide, align, break barriers, latch switches, open gates and dock pods command by command; read the result and adjust. |
| Core rule | Each command applies one gravity direction. At command start every body chooses one effective direction: the direction of the Gravity Zone it occupies, or the commanded direction otherwise; it keeps that direction until the command settles in micro-steps (max 60). Bodies move one cell per micro-step; walls, closed gates, unshattered Fragile Barriers, bridge cells and blocking bodies stop them; a body targeting a Fragile Barrier breaks it; linked aligned Tether Orbs form an Attractor Bridge; switches and the Axis Core latch on occupancy; a Rescue Pod that ends a command on its Dock Pad docks and locks; a run is COMPLETE when a command ends with Flip on the Beacon, all switches latched, all pods docked and the Core active (ASM-008/016; full rules in `mechanics.md`). |
| Core loop | **Read** the diorama → **Plan** the sequence and dial orientations → **Program** up to 8 gravity commands → **Run** → **Watch** command by command and micro-step by micro-step → **Read result** (complete / incomplete + exact unmet conditions) → **Adjust** (auto-rewind free; program and dial orientations kept) → **World settles** on success → next room. |
| Win condition | Room: Flip ends a command on the Goal Beacon, every Gravity Switch is latched, every Rescue Pod is docked, and (in LVL-04-06) the Axis Core is active → world-change vignette → Room Complete. Chapter: all 6 rooms solved + closer beat. Game: Chapter 4's final choice (`RESTORE` or `HOLD`) confirmed and its epilogue resolves. |
| Fail condition | **None by design (ASM-007).** Rooms are untimed; an incomplete run gently shows a diagnostic chip naming what is still unmet and rewinds the bodies to their start positions, keeping the player's program and dial orientations. Undo, Clear, Rewind and Reset Room are always free. No lives, enemies, damage or timers. |
| Session length | 10–20 min = 2–4 rooms plus one story beat (ASM-006); rooms 2–6 min (median 3.5; ASM-005). |
| Natural stopping points | Every Room Complete overlay (`SCR-PLAY-04`) and Chapter/Epilogue Card (`SCR-PLAY-07`). |

### 2.4 Classification (axes separate)

| Axis | Value | Source |
|---|---|---|
| Experience / genre (primary) | puzzle | FACT-USER |
| Secondary genre influences | adventure, narrative | FACT-USER |
| Session model | level session, grouped into chapter sittings | ASM-006 |
| Content structure | 4 chapters × 6 handcrafted rooms = 24 rooms | FACT-USER; ASM-005 |
| Dimension | **2.5D** (soft-3D-look 2D sprites on layered 2D planes; no runtime 3D meshes) | FACT-USER; ASM-015 |
| Camera | side-scrolling side view; single-screen 20×12 board (80 px cells; 1600×960 in 1920×1080) staged in 4-layer parallax; Gravity Atlas scrolls side-to-side; subtle camera push on world-awake | FACT-USER; ASM-008 |
| Art style | weightless, luminous, whimsical, handcrafted, hopeful; warm celestial floating-diorama storybook | FACT-USER; DEC-015 |
| Interaction model | program a gravity sequence: set up to 8 direction commands, rotate Axis Dials, Run, speed controls, Rewind, Undo, Clear, Hint | FACT-USER; ASM-010; DEC-012 |
| Narrative model | character-led linear cinematic story with one final binary choice and two hopeful epilogues | FACT-USER; ASM-011; DEC-007 |
| Complexity | layered (program basics → crates/switches/gates → barriers → tether bridges → zones/dials → pods/docks → multi-body chains → all four directions → two-orb-pair and two-dial compositions) | ASM-008; DEC-009 |
| Platform / input | mobile landscape touch-first (Android/iOS) + desktop secondary (Windows/macOS) mouse + keyboard | ASM-002; OQ-001 |
| Business model | premium one-off; no ads, IAP, live ops or tracking | ASM-003; OQ-002 |
| Production scale / preset | small team, 14–18 weeks; **Standard** preset | ASM-001/014; OQ-003/006 |

### 2.5 Experience Hypothesis

> "For curious puzzle-adventure players aged 13+ who enjoy clever machines and surprising worlds, Gravity Flip delivers the feeling of being Flip, a tiny gravity-sensitive creature whose short gravity programs make whole upside-down dioramas settle exactly as planned, through writing a short sequence of gravity directions, rotating Axis Dials, and running it on a miniature side-view board, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal and how a command makes Flip and objects fall in each of the first two rooms unaided, at least 4 of 5 can explain without prompting that their own command program caused the movement they watched, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

### 2.6 Smallest prototype

- **P1 — First Tumble:** LVL-01-01 (set D-R-D, press Run, Flip falls to the ledge, slides right, drops to the Beacon, village lamp wakes, Room Complete) + LVL-01-04 (slide above the gap, drop so two Tether Orbs align and form an Attractor Bridge that catches Flip on the Beacon).
- **P2 — The Kite-Rigger's Lift + The Glider's Perch:** LVL-01-05 (rotate Dial D1 once so its Gravity Zone turns Up, slide into the zone, then rise to the Beacon) + LVL-02-03 (slide Flip and a Rescue Pod right, drop the pod onto its Dock Pad while Flip reaches the Beacon, Tessa's kite wakes).
- **Flow:** room load, program strip, direction set/delete/clear, dial select/rotate, Run, speed ×1/×2/×4 + hold-400 ms jump, step-by-step playback, result diagnostics, auto-rewind on incomplete, pause, Room Complete + one story beat + world-awake vignette stub, quit/return; greybox `TEMP-ASSET-001..020`; HUD/minimal menu placeholders.
- **Pass thresholds (`ASM`, `test-notes.md` §2):** LVL-01-01 first-try ≥80 %; 01-04 ≥60 %; 01-05 & 02-03 ≥50 %; first Run ≤60 s on 01-01; ≥3/5 succeed unaided; ≥4/5 explain zones/dials/tether correctly; ≥4/5 positive Thank You Test; no one describes the outcome as random or unfair; 0 crashes/P0 blockers; input-to-feedback ≤100 ms on minimum device.

---

## 3. Module Activation Report (owner: `module-activation.md`)

Preset **Standard** · **ACTIVE 18 · NOT APPLICABLE 5 · BLOCKED 0**

| Module | Status | Deliverable / reason |
|---|---|---|
| Game understanding and profile | ACTIVE | `profile.md` |
| Mechanics and interaction | ACTIVE | `mechanics.md` — 20 mechanics, 15 objects, 14 controls, 15 TUT |
| UI and screens | ACTIVE | `screens-and-ui.md` — 19 screens, components, tokens, Unity UI plan |
| Player experience | ACTIVE | Player Needs Profile + rationale per mechanic/object |
| Prototype and validation | ACTIVE | Gate 4 protocol in `test-notes.md` §2/§4 |
| Reuse audit | ACTIVE | `reuse-register.csv` — 22 candidates (18 NEW / 3 REUSE / 1 CONFIGURE) |
| Technical architecture | ACTIVE | `technical-plan.md` — Unity 6000.3 LTS + URP 2D, 19 systems |
| Art and asset pipeline | ACTIVE | `art-assets.md` — 132 AST IDs / 245 image outputs incl. 17 sheets, 2.5D look, budgets |
| QA and playtesting | ACTIVE | `test-notes.md` — 118 TCs, prototype + playtest protocol |
| Accessibility and localization | ACTIVE | `accessibility-localization.md` — 18 measurable rules, English launch |
| Ethics | ACTIVE | `ethics-audit.md` — 36 rows PASS at design, 0 open FIX |
| Game feel and reward | ACTIVE | `reward-map.md` — 5-step colour ladder, 24 DM rows |
| Level and content design | ACTIVE | `levels.md` — 4×6 rooms, 9 full samples, 15 compact, `room-schema/1`, 2 JSON |
| Narrative and world | ACTIVE | `narrative.md` — 4 characters (+ Vael lore), 35 STB, 4 mystery hooks, Final Choice + 2 epilogues |
| Progression and economy | NOT APPLICABLE | No currency/upgrades/shops/resources; linear unlock in `levels.md`; companions join by story milestone |
| Simulation and systems | NOT APPLICABLE | Gravity settling is a deterministic puzzle rule owned by `mechanics.md`; no autonomous agents, schedules or physics simulation |
| AI and procedural systems | NOT APPLICABLE | All 24 rooms handcrafted; deterministic solver is a design-time/CI tool, not game AI |
| Animation and audio | ACTIVE | `animation-audio.md` — 138 ANM, 78 SFX base/126 files, 16 MUS, 7 HAP |
| Monetization and live ops | NOT APPLICABLE | Premium one-off (ASM-003; OQ-002): no ads, IAP, events or live ops |
| Retention | NOT APPLICABLE | Story-driven premium adventure; no daily loop, streaks or notifications |
| Analytics and privacy | ACTIVE | `analytics-privacy.md` — 30 consent-gated events, default off |
| Release and legal | ACTIVE | `release-legal.md` — policy, store, legal, production, licences |
| Asset prompts | ACTIVE | `asset-engine.md` — 387 prompts + 121 procedural + 8 source-only; coverage PASS, 0 missing |

Multiplayer/network/social: not requested; no module exists; not designed.

---

## 4. Narrative and world (owner: `narrative.md`)

**Premise.** **The Drift** is a world of floating islands, hanging villages and sky-touching seas circling **The Axis**, a colossal golden celestial machine. The Axis turns the slow pull of **Vael**, an ancient sky-whale sleeping beneath the world's foundations, into a gentle shared "Down". Generations ago Vael began to stir; **The Warden**, keeper of the Axis, discovered that a waking Vael would break the foundations — so they **reversed the Axis**. Gravity turned every which way: villages hung from island undersides, trees grew sideways, a sea floated into the sky, and the central city tilted around the Axis. Vael sank into a deeper sleep, but the reversed Axis keeps slipping. On the night the story begins a shard breaks free and wakes as **Flip**, a tiny gravity-sensitive creature who can point gravity one command at a time. Flip's road through all four regions leads to the Axis Heart and the Warden's confession: restoring the original gravity would wake Vael; holding the world upside down keeps Vael asleep but strains the Axis forever.

**Cast (`CH-01..CH-04`; Vael is lore/epilogue art only):**

| ID | Name | Pronouns | Role | Want / flaw / change | Visual token | Signature sound |
|---|---|---|---|---|---|---|
| `CH-01` | Flip | he/him (per brief) | Protagonist; a shard of the Axis; the player's body | Wants to understand why the world feels "wrong" and help the people he meets; flaw: rushes toward the bright answer; change: learns a careful choice about how the world falls is a kind of care | Indigo `#2B2F6E` round body, glowing cyan `#4FD8FF` gyroscope ring, cream face plate, amber eyes, golden scarf, axis-shard antenna | `SFX-CHAR-001..005` spring/glass ticks + whistle chirps + gyroscope hum |
| `CH-02` | Tessa | she/her (canon proposal) | Upside-Down Village rope-rigger and kite-maker; first friend and guide | Wants her village safe and lively; flaw: talks fast, doubts small hands can fix big machines; change: trusts Flip and herself | Warm brown skin, dark teal hair with brass rings, mustard hooded vest, rope harness, kite spool, brass goggles | `SFX-CHAR-006..009` warm hum + kite flutter + laugh-chime |
| `CH-03` | Mossback | they/them | Round mossy glider-beast of the Falling Forest; gentle, playful, wise | Wants the sideways trees and upward waterfalls to keep singing; flaw: sleepy, easily distracted by mushrooms; change: leaves the forest to protect the whole Drift | Sage-green `#6FA84A` shell with mushrooms, mint leaf glider ears, huge dark eyes | `SFX-CHAR-010..013` mossy purr + springy boing + leaf flaps |
| `CH-04` | The Warden | they/them | Keeper of the Axis; the one who reversed gravity; friendly antagonist | Wants to keep Vael asleep at any cost; flaw: held the whole world still instead of sharing the choice; change: lets Flip decide and stays to steady the change | Slate-violet `#4A3F86` coat, brass compass plates, silver face, halo of orbit orbs, amber gauntlet | `SFX-CHAR-014..016` low warm organ + compass ticks + gentle chime |

**Chapters/regions:** CHP-01 **The Upside-Down Village** (`LVL-01-01..06`; lanterns, crate-switch gate, barriers, tether bridge, kite-lift dial, closer tool-mark reveal of `MYS-01`) · CHP-02 **The Falling Forest** (`LVL-02-01..06`; sideways gravity, pods, dial lift, Mossback joins, Warden's first warning `MYS-02`) · CHP-03 **The Hanging Ocean** (`LVL-03-01..06`; fixed zones, dial lift, multiple pods, Warden's net and confession; `MYS-01` answered, `MYS-04` raised) · CHP-04 **The Broken City** (`LVL-04-01..06`; all four directions, two-orb-pair catch, Axis Core, **RESTORE / HOLD** Final Choice + epilogues; `MYS-02/03/04` answered). **35 beats** `STB-001..035` (≤2 lines, ≤120 chars each, every beat mapped, skippable after 0.5 s except the no-timer Final Choice prompt `STB-033`), **4 mystery hooks** `MYS-01..04`, **Chain Journal** replay. `narrative.final_choice ∈ NONE|RESTORE|HOLD`; state also tracks `beats_seen[]`, `companions.{tessa,mossback,warden}`, `tutorial_seen[]`, `mysteries_answered[]`, `epilogues_seen[]`.

---

## 5. Core mechanics (owner: `mechanics.md`)

### 5.1 Model
- **Board:** 20×12 cells, 80 px at 1920×1080 (1600×960 board centred in 1920×1080); origin bottom-left; outside board solid. **Body order:** FLIP, then crates by ID, then orbs by ID, then pods by ID. **No Unity physics, no Random, no floats**; pure integer domain shared with solver and CI harness.
- **Gravity Program:** up to **8 slots**; each empty or `D` (0,−1), `U` (0,+1), `L` (−1,0), `R` (+1,0); empty slots skipped, gaps allowed; Run snapshots program + dial orientations; max **60 micro-steps per command**; early COMPLETE stops trailing commands.
- **Zone snapshot rule:** at command start each body chooses its direction once — its Gravity Zone's direction if its cell is inside a zone, otherwise the command direction — and keeps it for that whole command even if it leaves/enters a zone.
- **Micro-step:** compute static solids (walls, closed Axis Gates, docked pods, dials as solid); compute Attractor Bridges between aligned linked Tether Orbs (same row/col, gap ≥1, clear line of stones/barriers/bodies) as cells solid for all bodies; each body targets its cell + direction; targets out-of-board/solid/bridge are blocked; a body targeting an unbroken Fragile Barrier breaks it (stays this step); candidate movers resolve repeated (a mover whose target is occupied by a non-mover or by a higher claim is removed; cell conflicts keep lower body order); remaining movers move simultaneously; barriers break; switches and Axis Core latch on occupancy; stop when no movement and no break, or at 60 micro-steps (`turbulence`).
- **End of command:** a Pod on its own Dock Pad docks and becomes a locked solid; COMPLETE iff Flip on Beacon + all switches latched + all pods docked + Core active (when present); otherwise next command; if none, INCOMPLETE with diagnostics (`flipAtBeacon`, `missingSwitches[]`, `undockedPods[]`, `coreActive`, `turbulence`).
- **Controls `CTRL-01..14`:** select slot (`1–8`), set D/U/L/R (direction buttons / arrows / WASD), delete slot (`Backspace/Delete`), clear program (`C`), select + rotate dial (`R`), Run (`Space/Enter`), speed ×1/×2/×4 + hold-400 ms jump (`F`/`Shift+F`), Rewind (`X`), Undo (`Z`/`Ctrl+Z`, history ≥256), Hint (`H`), Pause (`Esc`/Back), Skip story, Atlas/Journal nav, Settings. Touch targets ≥96×96 px (Run 176, Rotate 128, direction 112, slots 96 with 12 px gaps); debounce 80–300 ms per control.
- **No fail state, no timers, no score/stars/currency.** Non-complete: diagnostic chip 1.6 s → auto-rewind 400 ms keeping program and dial orientations; Rewind/Clear/Undo/Reset free. **State machine `SYS-001..014`:** LOADING, ROOM_INTRO, BUILD, PUSHING, RESULT, WORLD_CHANGE, ROOM_COMPLETE, STORY, PAUSED, ROOM_RESET, FINAL_CHOICE, EPILOGUE, ERROR, ATLAS/RETURN.

### 5.2 Objects `OBJ-001..015`
`OBJ-001` Flip (player body) · `OBJ-002` Gravity Crate (movable body) · `OBJ-003` Rescue Pod (movable body; docks+locks on Dock at command end) · `OBJ-004` Dock Pad · `OBJ-005` Gravity Switch (latches on occupancy) · `OBJ-006` Axis Gate (solid until all linked switches latched) · `OBJ-007` Fragile Barrier (breaks when targeted) · `OBJ-008` Tether Orb (movable body; paired by link) · `OBJ-009` Attractor Bridge (derived solid cells between aligned linked orbs) · `OBJ-010` Gravity Zone (rect region, fixed or dial-linked direction) · `OBJ-011` Axis Dial (fixed rotatable obstacle; N→U, E→R, S→D, W→L for linked zones) · `OBJ-012` Goal Beacon (Flip goal) · `OBJ-013` Axis Core (final receiver, LVL-04-06) · `OBJ-014` World-Change Landmark (`WR-01..WR-24`, inert; transforms on COMPLETE) · `OBJ-015` Gravity Program (8-slot command sequence authored by the player). Full rules, limits and edge cases in `mechanics.md` §3–§4.

### 5.3 Mechanics `MECH-001..020`
001 Gravity Program · 002 Gravity Flip & Run · 003 Gravity Zones & Zone Snapshot Rule · 004 Axis Dials · 005 Object Falling & Gravity Crate · 006 Fragile Barriers · 007 Gravity Switches & Axis Gates · 008 Rescue Pods & Dock Pads · 009 Tether Orbs & Attractor Bridge · 010 Multi-body Order & Conflicts · 011 Playback Speed, Step Track & Skip · 012 Undo, Rewind, Clear & Reset · 013 Hints & Auto-Assist · 014 Tutorial Coach · 015 World-Change Landmarks · 016 Story Beats, Companions & Final Choice · 017 Gravity Atlas · 018 Chain Journal · 019 Flip as Gravity Vessel · 020 Multi-Stage Program Composition. Every mechanic has introduced room, mastery arc, psych rationale with evidence strength and UX risk/mitigation in `mechanics.md` §9.

### 5.4 Tutorial, hints, recovery
- **Tutorial `TUT-001..015`:** 001 place a command · 002 Run · 003 fall & settle · 004 crate/switch/gate · 005 fragile barrier · 006 tether orbs & bridge · 007 gravity zone · 008 axis dial · 009 switch→gate→lift · 010 sideways gravity · 011 zone overrides command · 012 latching switches · 013 pods & docks · 014 dial lift + gate · 015 multi-body ride. Coach cards exact ≤80 chars, skippable, replayable from How to Play, non-modal, gentle wrong-input nudge; first 10 rooms each have ≥1 prompt; later rooms combine earlier ideas without new prompts.
- **Hints `MECH-013`:** free 3-tier **solver-backed** hints in every room — Tier 1 idea/nudge, Tier 2 dial + command plan, Tier 3 exact next action + Show-me highlight (2.5 s); auto-assist pulse after 120 s idle in BUILD (max once per 5 min) and a nudge after 3 consecutive incomplete runs; never blocks input and never sells anything.
- **Recovery:** no fail screen; exact diagnostic chips ("Still to do: dock Pod P1"; "Still to do: Switch S1 off"; "Still to do: Flip not at Beacon"; "Too much turbulence — try fewer moves"); auto-rewind keeps program + dial orientations; Undo/Rewind/Clear/Reset free.

---

## 6. Levels and content (owner: `levels.md`)

- **4 chapters × 6 rooms = 24 rooms** (`LVL-01-01..LVL-04-06`), each a 20×12 board; binary completion with one verified shortest program. **Types:** Tutorial 4 (01-01, 02-01, 03-01, 04-01) · Standard 10 · Story 4 (01-04, 02-03, 03-04, 04-03) · Relief 3 (02-05, 03-05, 04-04) · Finale 4 (01-06, 02-06, 03-06, 04-06). **9 full samples** ★: 01-01, 01-04, 01-06, 02-03, 02-06, 03-04, 03-06, 04-03, 04-06; **15 compact specs** with complete objects, goals, verified intended solutions and solver parity.
- **First-try targets (`ASM`):** 96 % → 76 % in Ch1, 90 % → 68 % in Ch2, 88 % → 60 % in Ch3, 84 % → 54 % in Ch4; relief rooms 88/86/86 %; expected times 45–240 s.
- **Roster:** 01-01 First Tumble★ (Tutorial; program/Run/Beacon) · 01-02 The Loose Crate (crate, switch, gate) · 01-03 The Cracked Fence (fragile barrier) · 01-04 A Bridge of Pull★ (Tether Orbs, Attractor Bridge) · 01-05 The Kite-Rigger's Lift (zone + dial lift) · 01-06 The Village Hangs On★ (combine zone lift + crate switch + gate) · 02-01 Sideways Roots (L/R, fixed zone, snapshot) · 02-02 Skyward Waterfall (up/down lift, high switch, barrier, gate) · 02-03 The Glider's Perch★ (Rescue Pod + Dock) · 02-04 Turning Trunks (dial lift + gate) · 02-05 A Quiet Corner (Relief) · 02-06 The Living Chain★ (crate switch + barrier + pod dock, Mossback) · 03-01 The Floating Tide (fixed sideways zone + tether bridge) · 03-02 Buoy Rescue (pod rides zone to high dock) · 03-03 The Undertow Dial (dial lift + 2 pods + gate + barrier) · 03-04 The Warden's Net★ (dial lift + tether bridge + pod) · 03-05 Still Water (Relief) · 03-06 The Hanging Ocean★ (dial lift + tether bridge + 2 pods) · 04-01 Four Corners (all four directions, dial lift) · 04-02 The Tilted Street (two fixed zones + high dock + gate) · 04-03 The Weight of Stars★ (two orb pairs, dial lift, 2 pods) · 04-04 A Quiet Square (Relief) · 04-05 The Axis Stair (gate + barrier + 2 pods + fixed lift) · 04-06 The Axis Heart★ (Expert/Finale; two dials — D1 stays West, D2 ×2 — 3 pods, caged bridge, Axis Core, Final Choice).
- **`room-schema/1`:** fields `schema,id,chapter,order,title,tier,type,targetIntensity,grid,flipStart,walls,zones,dials,crates,orbs,pods,switches,gates,barriers,beacon,core,hints{tier1..3},intendedSolution{dialsRotatedClockwise,commands},expectedSolutionCommands,expectedSolutionTurns,storyBeat,music,tutorial,expectedTimeSec,firstTryTargetPct,accessibilityVariant,finalChoice`; validation rules in `levels.md` §3. Machine examples: `data/rooms/LVL-01-04.json` and `LVL-04-06.json` (JSON-valid; solver parity verified in design-time Python simulator; Unity harness validation `HOLD`).
- **Pipeline:** template → JSON → validator/solver/replay/parity/hint-match CI (500,000-program cap, 8-command cap, 60-step cap) → two human play checks → rejection criteria → ~3–4 rooms/week. All 24 intended solutions were verified in the design-time simulator and equal the shortest solver result; **Unity/harness validation is `HOLD`** (no Unity build). No paid hints, no fail states, no stars/score exist; 3 free post-launch updates (`More Rooms to Flip`, `Many Voices`, `After the Fall`).

---

## 7. Reward map and game feel (owner: `reward-map.md`)

- **Colour-combo ladder (5 steps):** 1 **Tick** `#4FD8FF→#C9F4FF` G4 · 2 **Spark** `#6FA8FF→#C9DFFF` A4 · 3 **Chain** `#FFC857→#FFE9B0` C5 · 4 **Payoff** `#FFE066→#FFFFFF` (≤25 % of screen, ≤2 flashes/s) D5 · 5 **Milestone** `#A98BFF→#E6DBFF` + `#4FD8FF` E5. Escalate, then reset; calm base palette; colour is never the sole signal; 200 ms quiet dip before `DM-019/023/024`; ≤3 flashes/s, no full-screen white; every step has a reduced-motion static alternative.
- **24 reward rows `DM-001..024`:** select slot · place command arrow · rotate dial · delete/clear comfort · invalid nudge · Run lever press · gravity shift & Flip tumble · crate land · pod land · barrier crack/crumble · switch latch · gate opens · pod docked · tether bridge forms/fades · zone turn · undo/rewind comfort · incomplete result chip · beacon active & Flip cheer · world-awake vignette + Room Complete · Companion Card (Tessa/Mossback) · Journal stamp · hint pulse/Show-me · chapter milestone · Final Choice + epilogue. No reward tied to payment or chance.

---

## 8. Screens and UI (owner: `screens-and-ui.md`)

- **19 screens:** `SCR-BOOT-01` Splash/Loading · `SCR-MENU-01` Main Menu · `SCR-MENU-02` Gravity Atlas · `SCR-MENU-03` Chain Journal · `SCR-SYS-01` Pause · `SCR-SYS-02` Settings · `SCR-SYS-03` Privacy & Consent · `SCR-SYS-04` Credits & Licences · `SCR-SYS-05` Dialog · `SCR-SYS-06` How to Play · `SCR-PLAY-01` Room Intro Card · `SCR-PLAY-02` Puzzle Room + HUD · `SCR-PLAY-03` Story Beat Overlay · `SCR-PLAY-04` Room Complete · `SCR-PLAY-05` Hint Popup · `SCR-PLAY-06` Final Choice · `SCR-PLAY-07` Chapter/Epilogue Card · `SCR-PLAY-08` Companion Card · `SCR-TUT-01` Tutorial Coach. **N/A screens:** shop, purchase/restore, ads, daily/streak/events, notifications, rate prompt, lose/retry, language picker, leaderboards, achievements, cloud save, photo mode, parent gate (no purchases/ads/external links beyond OS browser from Privacy).
- **Tokens:** bg-deep `#0C1024`, bg-panel `#151C3A`, surface `#1F2A52`, raised `#2B3A6E`, border `#5C71A8` (3.5–3.9:1), text-primary `#F4F2FF` (9.8–17.0:1), text-secondary `#C4CAE8` (8.6–11.6:1), disabled-text `#8E98BC` (5.9–6.6:1), accent-cyan `#4FD8FF` (11.3:1 on bg-deep), accent-gold `#FFC857` (12.2:1), accent-violet `#A98BFF` (7.0:1), accent-coral `#FF8A73` (8.2:1), accent-mint `#6EF0B0` (13.2:1), success `#6EF0B0`, warning `#FFB454`, error `#FF7A7A`, focus-ring `#9FE8FF` (13.9:1), selected `#FFE59A`, pressed `#D99F2E`.
- **Body/object/direction visual contract (shape + glyph + label + colour):** Flip indigo + cyan ring + scarf + direction badge · Crate oak + chevron stencil · Pod coral + porthole · Dock gold ring + prongs · Switch crystal + orbit ring · Gate orbit bars · Barrier amber lattice · Tether Orb violet + brass band · Bridge braided cyan-violet beam · Zone chevrons N/E/S/W `#A98BFF` tint · Dial brass pointer N/E/S/W `#FFC857` · Beacon crystal orb + halo · Core golden axis ring + coral heart · Command tiles D/U/L/R cyan rim.
- **Typography:** Fredoka (display & UI numerals, OFL 1.1; `AST-FONT-001`) + Nunito Sans (body/UI, OFL 1.1; `AST-FONT-002`); Title 64/76, Heading 40/50, Chapter 56/68, Body 28/38, Caption 22/30, Button 30/38, slot label 24/32; 100 %/150 %.
- **Layout & 2.5D look:** 1920×1080 landscape reference; board 1600×960 centred (160 px side margins); CanvasScaler 0.5; safe-area root; 4:3–21:9 desktop, 16:9–21:9 mobile, 7-case × 100/150 % matrix (L1–L7); 8 px grid; touch ≥96 px (Run 176, Rotate 128). Look: top-left 45° light, bevels 10/8/6/8 px, 3–4 layers, E1 `0 6 12` 35 % · E2 `0 12 24` 45 % · E3 `0 16 32` 50 % `#060916`, 2–3 stop gradients, 4 px `#0C1024` outline, 3° tilt/8 % top-face, 3 % grain, parallax far 0.15/mid 0.40/near 0.80/foreground 1.20, pressed travel = bevel px ≤80 ms, spring-back 160 ms 6 % overshoot. Components with full state sets; UI/MAP inventory 42 IDs (33 UI + 9 MAP) detailed in `art-assets.md`.

---

## 9. Art direction and assets (owner: `art-assets.md`)

- **Five adjectives:** weightless, luminous, whimsical, handcrafted, hopeful. **Pillars:** a world with no right way up; gravity as a visible ribbon; civilizations built around their own gravity; weightless but tactile; worlds that visibly settle. **Materials:** soft indigo stone, warm oak and rope, brass compass plates, glowing cyan crystal, translucent amber glass barriers, iridescent floating water, moss and mushrooms for the Falling Forest, enamel and glass floats for the Hanging Ocean, coral-lit slate for the Broken City. **Six reference images in words** and full art direction in `art-assets.md` §1; 13+ family-safe, no gore/horror/gambling/IP look-alikes; no baked text except brand marks/logos.
- **Four chapter worlds:** Ch1 Upside-Down Village (`#1A1433/#2B1F52/#45307A`, accent `#FFC857`) · Ch2 Falling Forest (`#0E2A2E/#154843/#1F6B5A`, accent `#6EF0B0`) · Ch3 Hanging Ocean (`#0B1E3A/#12345E/#1B5485`, accent `#4FD8FF`) · Ch4 Broken City (`#1B1230/#332050/#52357A`, accent `#FF8A73`); each has far/mid/near/foreground layers + architecture kit + restoration kit (24 ENV outputs).
- **Asset register `AST-*`:** **132 IDs** = UI 33 (93 outputs) · MAP 9 (19) · CHAR portraits 4 · ENV 24 · OBJ 36 (64) · VFX 16 · TUT 3 · STORE 5 generated + 6 captured screenshots source-only · FONT 2 source-only. Generated image outputs: **228 AST outputs + 17 character sheets = 245**.
- **Budgets (ASM):** boot ≤40 MB, chapter ≤60 MB, runtime textures ≤150 MB desktop/high / ≤96 MB low-end, UI+MAP ≤22 MB, ENV ≤24 MB/chapter, OBJ+VFX ≤14 MB, CHAR ≤16 MB, download target ≤220 MB Android / ≤260 MB iOS. **Placeholders:** `TEMP-ASSET-001..020` prototype only, mapped to final IDs, none ship.

---

## 10. Animation, audio and haptics (owner: `animation-audio.md`)

- **138 animations** `ANM-*`: UI 30 · MAP 8 · OBJ 35 (idle/action for Flip, crate, pod, dock, switch, gate, barrier, orb, bridge, zone, dial, beacon, core, program slot, arrow, Run lever, speed chip, 9 landmarks, latch, settle, gravity-shift) · CHAR 17 generated sheets (Flip 6, Tessa 3, Mossback 4, The Warden 4) · VFX 15 · PLAY 7 · TUT 6 · AMB 16 (4 layers × 4 chapters) · CAM 4. **17 generated sprite sheets + 121 procedural rows.** Full button state set `ANM-UI-001..008/018`; colour-combo animations `ANM-VFX-001..005`; gravity-shift ripple `ANM-VFX-008`; Room Complete timeline `ANM-PLAY-007` 1800 ms; reduced-motion alternatives for every row; photosensitivity limits in `animation-audio.md` §1.5.
- **Audio:** 78 SFX base IDs / **126 variant files** (UI 15/21, MAP 3/4, OBJ 30/57, CHAR 16/24, VFX 12/18, TUT 2/2); **16 music tracks/layers** `MUS-001..016` (main theme, Gravity Atlas, 4 chapters × base+melody, World Awake, Room Complete, Chapter Complete, Final Choice, epilogues *The World Right Way Up* / *The Quiet Orbit*); **7 haptics** `HAP-001..007` default off. Mixer Master 0 / Music −4 / SFX −2 / UI −6 / Characters −4 dB; −16 LUFS integrated, peaks < −1 dBTP; 24 voices with priority stealing; 2–4 variants with ±2–4 % pitch; 200 ms quiet dip; sound-off complete; captions/story text always; audio focus/background rules.

---

## 11. Technical plan (owner: `technical-plan.md`)

- **Baseline:** Unity **6000.3 LTS** (exact patch at project start; org references `6000.3.30f1`), URP 2D Renderer + 2D Lights, IL2CPP, Android 8.0+ (API 26 min; target per `POL-002`), iOS 15+, Windows 10 x64, macOS 12+, Input System 1.x, TextMeshPro, UTF EditMode/PlayMode, Addressables, JSON `room-schema/1` + ScriptableObject config, Git + LFS. Build via CI; optional `ORG-PIPE-01` `pubpipe` packaging later.
- **Layers:** `Game.Domain` (pure C#, no UnityEngine; `GravityEngine.SimulateProgram`, `ResultEvaluator`, `ProgramRules`, `DialRules`, solver, hint gen, save model) · `Game.Application` · `Game.Infrastructure` · `Game.Presentation` · `Game.Content` · `Game.Tests` · `Tools.BoardHarness`. **19 systems:** `GAME-CORE-01`, `GAME-BOARD-01`, `GAME-REACTION-01`, `GAME-SOLVER-01`, `GAME-INPUT-01`, `GAME-SAVE-01`, `GAME-PROGRESS-01`, `GAME-UI-01`, `GAME-AUDIO-01`, `GAME-ANALYTICS-01`, `GAME-CONSENT-01`, `GAME-TUT-01`, `GAME-HINT-01`, `GAME-CAM-01`, `GAME-VFX-01`, `GAME-FLAGS-01`, `ASSETS-01`, `ORG-PIPE-01` (later), `ORG-SKILLS-01` (reference). No ad/IAP/cloud/notification/economy systems exist.
- **Save (`GAME-SAVE-01`):** `save.json` schema v1 ≤64 KB; atomic tmp→backup→replace; `save.bak`; migration chain; corruption fallback; saves on room/chapter/companion/beat/setting/consent/choice/pause; unsolved in-room program/dials/bodies not persisted (reopens authored initial); no timers/streaks so clock manipulation has no effect.
- **Determinism:** pure integer micro-step engine; no Unity physics; 100-run two-device state-hash proof; solver shares domain; playback speed/skip visual-only; pause freezes `(command, micro-step)`; no RNG (presentation-only seeded variation never feeds simulation); 8-command and 60-micro-step caps; body order and conflict rule.
- **Budgets (`ASM`):** low-end Android 60 FPS target/≥30 floor, ≤90 draw calls, ≤450 MB RAM, ≤120 MB AAB, cold start ≤3.5 s, room load ≤0.8 s, Reset ≤1 s (goal 0.5 s), 0 B/frame GC, textures ≤96 MB, audio ≤24 MB, 30-min soak ≥55 FPS avg; mid/high/desktop rows in `technical-plan.md` §5. WebGL N/A (not a target).
- **Build/CI:** board-validate → EditMode → PlayMode → asset audit → builds → size/perf gate → artifact; cheats compile-gated + CI scan (`TC-BLD-001`); rollback via `content.roomPack=stable` and previous binary.

---

## 12. Accessibility and localization (owner: `accessibility-localization.md`)

- **18 measurable rules `ACC-01..ACC-18`:** no fail state/unlimited retries; no real-time pressure (step track counts simulation micro-steps); targets ≥96×96 px; full keyboard/mouse parity; screen-reader metadata + live announcements; colour-independent signals; contrast ≥4.5:1 text (computed 5.9–17.0:1) and ≥3:1 shapes; colour-blind-safe palette; reduced motion complete; photosensitivity ≤3 flashes/s, ≤25 % white core, no full-screen white; text 100 %/150 % across 7 layout cases; High Contrast; sound-off complete; haptics default off; captions/text alternatives always; cognitive load & gentle pacing; motor accessibility (tap-only path); no motion/audio-only confirmation.
- **Localization:** English only at launch (ASM-013; OQ-009); ~22–23k in-game characters; every string externalised in keyed tables (`ui.*`, `menu.*`, `settings.*`, `dialog.*`, `hud.*`, `dir.*`, `object.*`, `room.*`, `tut.*`, `hint.*`, `stb.*`, `char.*`, `choice.*`, `epilogue.*`, `journal.*`, `landmark.*`, `mystery.*`, `a11y.*`); Fredoka + Nunito Sans OFL; 30–40 % expansion; RTL/CJK out of scope until a future DEC; plain integers; pseudo-localization test; no text baked in art.
- **Tests `TC-A11Y-001..015`, `TC-LOC-001..007` specified; 0 executed (`HOLD`).**

---

## 13. Analytics and privacy (owner: `analytics-privacy.md`)

- **Consent-gated, default OFF, PII-free.** No event queued/sent before consent; optional first ask only after first Room Complete; equal accept/reject; withdrawal deletes queue; offline queue cap 200, batch ≤20, backoff 5→60 s; random `install_id` + `session_id` only; 13-month raw retention (ASM); no vendor names.
- **30 events `ANL-001..030`:** app_open, first_open, session_start, session_end, room_start, room_complete, room_quit, chapter_start, chapter_complete, tutorial_step, tutorial_complete, command_set, dial_rotated, run_started, reaction_result, companion_met, landmark_awakened, hint_used, undo_used, rewind_used, clear_used, story_completed, story_skipped, journal_viewed, auto_hint_shown, final_choice_made, epilogue_complete, setting_changed, consent_changed, error_logged (includes `save_failed`/`save_corrupt`). No ad/purchase/daily/notification events.
- **KPIs & decision rules (`ASM`):** first-room start ≥95 %, first-room complete ≥90 %, tutorial completion ≥85 %, room completion within ±15 pts of target, room time 0.6–1.6× target, runs 1.0–2.5 typical (Hard/Expert ≤4.0), undocked-pod share <45 % in pod rooms, missing-switch share <30 %, turbulence <5 %, hints ≤1.0/room, rewinds ≤2.0, clears ≤0.6, undo ≤3.0, auto-hint ≤20 %, story skip ≤35 %, crash-free ≥99.5 %, save failure ≤0.5 %, epilogue completion ≥70 %. D1/D7 informational only. **Warning signs → fix the design; never add pressure/ads/grind.**

---

## 14. QA, validation and gate outcomes (owner: `test-notes.md`)

- **118 test cases specified, 0 executed:** GP 24, DAT 6, UI 14, INP 5, TUT 4, SAV 6, PRG 4, AUD 12, ANI 8, A11Y 15, LOC 7, ANL 6, BLD 3, PL 4; **45 P0 cases**. **Prototype protocol:** Round 1 (5 players, 4-room greybox: LVL-01-01, 01-04, 01-05, 02-03, thresholds `test-notes.md` §2); later comprehension, per-room targets, Final Choice bias test; device matrix low/mid/high Android, iPhone, Windows, macOS; layout matrix L1–L7.
- **Design-time verification:** a pure Python rules simulator verified all 24 intended solutions replay COMPLETE, and the shortest solver result equals the authored intended solution for all 24; the 2 JSON room files parse and match their specs. **This is not a Unity build, `Tools.BoardHarness` run or playtest.**
- **Gate 4 outcome: `HOLD — awaiting prototype test results`** (OQ-013; no Unity build/playtest; DEC-020).
- **Gate 6 outcome: `HOLD — verification pending`** — design-stage checks PASS (manifest, 18 active modules, ethics 36/36 at design, traceability 172, asset-engine 387 prompts 0 missing, ID audit); verification items pending: prototype, 118 tests on devices, Unity domain harness/solver run, performance/soak, accessibility/screen-reader/flash passes, save/migration, analytics/consent, ethics build re-audit, policy re-check/ratings/privacy URL/store assets, trademark/legal/licences, release build audit.

---

## 15. Release, legal and production (owner: `release-legal.md`)

- **Policy `POL-001..010`** checked **2026-12-23** (all 10 URLs HTTP 200): Google Play policies/target API/data safety/listing assets; Apple review guidelines/privacy/product page; IARC; ESRB; PEGI — conservative values; next review 2027-03-23 / submission day.
- **MVP scope:** 24 rooms, 4 chapters, 19 screens, 4 characters, 35 beats, 138 ANMs, 78 SFX base/126 files, 16 MUS, 7 HAP, 132 AST IDs (245 image outputs incl. 17 sheets), English, premium one-off, Android/iOS + Win/macOS. **Cut list order:** haptics → desktop builds → ambient richness → reduce rooms 24→20 → fewer character audio variants; never cut core program/gravity/zone snapshot/dials, Tether bridges, pods/docks, Core, landmarks, Tessa/Mossback cards, story/final choice, accessibility, consent, save integrity, 9 samples. **Out of MVP:** VO, extra languages, daily/endless/sandbox, achievements, cloud save, leaderboards, photo mode, web, ads/IAP/live ops, gamepad, consoles.
- **Roles:** designer/product owner, Unity developer, artist/UI (1–2), contract audio designer, QA/playtest lead, producer/business owner, contract legal/privacy reviewer. **Milestones (`ASM`):** M0 prototype 2 days + playtest 3–5 days · M1 design baseline sign-off 1 day · M2 vertical slice 2 weeks · M3 content production 6 weeks · M4 beta + Round 2 2 weeks · M5 soft launch 2–4 weeks · M6 launch prep 1 week · M7 90 days → **14–18 weeks** + soft launch. Budget assumptions in `release-legal.md` §2.7. **Build-start gate = `HOLD — awaiting user acceptance of the design baseline and explicit go-ahead for M0`** (no sign-off claimed; DEC-001/DEC-021).
- **Store assets/copy:** `AST-STORE-001` app icon, `AST-STORE-002` feature graphic, `AST-STORE-003` key art, `AST-STORE-004` press logo, `AST-STORE-005` preview thumbnail; screenshots `AST-STORE-011..016` captured from release build; 18 s preview video storyboard; short description "Flip gravity. Shape the fall. A 2.5D celestial puzzle adventure."; long description, keywords, What's New, differentiation, trademark note.
- **Soft launch:** 2–4 weeks closed testing 20–50 testers (English markets) with Proceed/Tune/Fix/Stop gates; 90-day plan weeks 1–2 monitor/hotfix, 3–4 tune, 5–8 Update 1 "More Rooms to Flip", 9–12 Update 2/3 prep + review; rollback/kill switches (`content.roomPack=stable`, staged rollout halt, previous binary).
- **Privacy & legal:** no ads/IAP/tracking/account; data inventory: random install_id, session_id, anonymous usage events, local save, consent state, sanitised error codes — **no PII**; privacy policy outline; consent flow; regional laws flagged (GDPR, CCPA/CPRA, COPPA, LGPD/PIPL/APPI if distributed) for legal review; age rating 13+ target with IARC questionnaire (expect ESRB E10+/Teen, PEGI 7/12 — verify); **licence register `LIC-001..014`** (Fredoka + Nunito Sans OFL; Unity packages; original audio/art/code; Git LFS, Krita/Blender/GIMP, Python tools — verifications pending where noted); **IP clearance:** trademark/similarity search pending (`RSK-013`; "Gravity Flip" is a common phrase, search carefully), original assets only, contractor IP assignments required; support email + 3-business-day response target + incident process.

---

## 16. Reuse and asset engine (owners: `reuse-register.csv`, `asset-engine.md`)

- **Gate 2 reuse audit (22 rows): 18 NEW · 3 REUSE · 1 CONFIGURE.** `ORG-PIPE-01` `unity-publishing-pipeline` → `CONFIGURE` later for packaging/store profiles; `ORG-SKILLS-01` `game-dev-unity-skills` → `REUSE` as reference docs; `ORG-DESIGN-01` sibling WaterWheel design packages → `REUSE` conventions only (git trees inspected via GitHub API 2026-12-23: domino-jam, number-shift, laser-escape, conveyor-jam, gearbox-kingdom, ice-slide-challenge, pipe-dream-dash, rail-rascals each 30–32 files, 0 runtime assets); `ORG-GLOWCATCH-01` `glowcatch` single-file `.cs` microgame → fails capability match; `FONT-SRC-01` OFL fonts → `REUSE`; all 17 game systems + `ASSETS-01` → `NEW` with reuse-failure rationales. No component claimed without evidence.
- **`asset-engine.md`:** **387 generated outputs** — 228 AST visual outputs, 17 character animation sheets, 126 SFX variant files, 16 music tracks/layers — each with its own standalone prompt, negative prompt and acceptance check; plus **121 procedural animation implementation rows** (no generated file) and **8 source-only rows** (2 OFL fonts, 6 captured screenshots). Every visual prompt repeats style adjectives, 2.5D look tokens (top-left 45°, 4 px `#0C1024` outline, layered gradients, soft shadows, not a 3D render), palette hexes, exact size/grid, composition and negatives; every audio prompt states type, moment, instruments, length, pitch/key, loop points, loudness/mix, sound-off substitute and avoid list. **Coverage audit: PASS — zero missing prompts; prompt check failures 0; no `TEMP-ASSET` rows.**

---

## 17. Registers snapshot

### 17.1 Requirements (`registers/requirements.md`, 32)
`REQ-001` deterministic pure-integer gravity engine (20×12, 8 slots, micro-steps ≤60, body order) · `REQ-002` body movement rules (Flip/Crate/Pod/Orb, blocking, trains, swaps, conflicts, no destruction) · `REQ-003` object rules (Switch, Gate, Barrier, Dock lock, Tether bridge, Dial→zone, Core, Beacon) · `REQ-004` Gravity Program & Run (8 slots, speeds, hold-jump, early COMPLETE) · `REQ-005` completion evaluation & exact diagnostics · `REQ-006` program editing (select/set/overwrite/delete/clear) · `REQ-007` Axis Dial rotation & linked zones · `REQ-008` Gravity Zones & zone snapshot rule · `REQ-009` difficulty curve, 9 full + 15 compact, verified targets · `REQ-010` 24 rooms `room-schema/1` validated/solvable, 2 JSON examples · `REQ-011` sequential unlock + permanent landmarks/Atlas/Journal persistence · `REQ-012` teach before test + Companion Cards + sheets · `REQ-013` audio/music/haptics/sound-off/lifecycle · `REQ-014` readable feedback: step track, direction badge, 5-step colour+pitch ladder · `REQ-015` payoff/closure timing ≤250 ms/1.8 s, Clean Program truthful · `REQ-016` untimed no-fail, auto-rewind keeps program+dials, free Undo/Rewind/Clear/Reset ≤1 s · `REQ-017` deterministic efficient runtime (caps, order, pause freeze, budgets, soak) · `REQ-018` free 3-tier solver hints + auto-assist · `REQ-019` tutorial coach TUT-001..015 exact text/skip/replay · `REQ-020` 35 story beats ≤2 lines/120 chars, MYS hooks, companion/chapter cards · `REQ-021` Chain Journal + Gravity Atlas states + persistence · `REQ-022` honest gentle copy, no scores/stars/timers · `REQ-023` colour/motion never sole signal, high contrast/colour-blind, reduced motion, flash limits · `REQ-024` accessible input/navigation/screen reader/150 %/sound-off/targets · `REQ-025` back/pause/lifecycle/debounce/safe dialogs · `REQ-026` atomic save + backup + migration + corruption recovery · `REQ-027` premium no-ads/IAP + consent-gated PII-free 30-event analytics · `REQ-028` platform/device budgets, offline, no cheats/placeholders in release · `REQ-029` equal untimed deferrable Final Choice + two hopeful epilogues · `REQ-030` English-only externalised strings, +30–40 %, OFL fonts · `REQ-031` independent persisted accessibility settings + safe confirm defaults · `REQ-032` complete consistent assets/registers/tests/asset-engine. Priorities: P0 except `REQ-013` (P1), `REQ-018` (P1), `REQ-021` (P1), `REQ-030` (P1). **All 32 design-complete on default assumptions; 0 user-confirmed; 0 Verified** (build verification `HOLD`).

### 17.2 Assumptions (`registers/assumptions.md`, 18 — all Open defaults, not user-confirmed)
ASM-001 Standard preset · ASM-002 mobile landscape + desktop · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4×6 = 24 rooms · ASM-006 session 10–20 min · ASM-007 untimed no-fail, auto-rewind keeps program+dials · ASM-008 deterministic 20×12 board, 8-slot program, zone snapshot, micro-steps ≤60, body order, caps · ASM-009 shape+glyph+label body/object/direction language · ASM-010 program strip + dials + Run + speed · ASM-011 binary final choice RESTORE/HOLD + two hopeful epilogues · ASM-012 no VO, text-first · ASM-013 English-only launch · ASM-014 small team, 14–18 weeks · ASM-015 soft-3D-look sprites on layered 2D stage · ASM-016 fixed object rules (Switch latch, Gate, Barrier, Dock lock, Tether bridge, Dial→zone, Core, Beacon, zone snapshot, 60-step cap) · ASM-017 3-tier solver hints + 120 s auto-assist + 3-run nudge · ASM-018 haptics default off, sound-off/reduced-motion/high-contrast/high-distinction/150 % text. **All 18 Open defaults applied for design (DEC-001, DEC-021); numbers validated in prototype/playtest.**

### 17.3 Decisions (`registers/decision-log.md`, 21 `DEC-001..021`)
DEC-001 one-go mode + Standard default, defaults stay Open, build-start HOLD · DEC-002 repo search (78 org repos) + created `WaterWheelSite/gravity-flip`, output root `C:\Work\gravity-flip\.docs\gameplan\`, laser-escape package untouched · DEC-003 title/slug · DEC-004 classification axes · DEC-005 core identity north star · DEC-006 4×6 rooms, 9 samples + 15 compact · DEC-007 cast Flip/Tessa/Mossback/Warden, Vael lore, 35 STB, MYS-01..04, Final Choice RESTORE/HOLD + epilogues · DEC-008 reuse audit outcome (18 NEW/3 REUSE/1 CONFIGURE) · DEC-009 deterministic 20×12/8-slot/zone snapshot/micro-step/60-cap model · DEC-010 object rules, completion, diagnostics, auto-rewind, no fail · DEC-011 solver (dial configs by rotations, command order D,U,L,R, cap 500,000, shared domain, intended=shortest parity) + 3-tier hints · DEC-012 controls CTRL-01..14, program strip, direction buttons, dial rotate, Run, speed, keyboard · DEC-013 24-room roster, 9 samples, `room-schema/1`, 2 JSON examples, design-time simulator verified · DEC-014 3-tier hints + auto-assist + TUT-001..015 · DEC-015 art direction, soft-2.5D, Fredoka+Nunito Sans, 132 AST/245 image outputs, 387 prompts · DEC-016 138 ANM/78 SFX base/126 files/16 MUS/7 HAP, mixer/loudness · DEC-017 30 consent-gated ANL events · DEC-018 Unity 6000.3 LTS + URP 2D, pure domain/solver, save v1, budgets · DEC-019 release/legal scope, POL (2026-12-23)/LIC, store copy/soft launch/90-day · DEC-020 gate outcomes: G1/G2/G3/G5 PASS (design), G4 HOLD, G6 HOLD · **DEC-021 user one-go instruction recorded: no approvals asked, defaults applied but not user-confirmed, build-start gate HOLD pending go-ahead.**

### 17.4 Open questions (`registers/open-questions.md`, 13 — all Open; OQ-013 HOLD)
OQ-001 platform targets/orientation/min device · OQ-002 business model · OQ-003 preset confirmation · OQ-004 control/program model · OQ-005 final choice structure · OQ-006 content size/team/time · OQ-007 art approach · OQ-008 target age band · OQ-009 launch languages/VO · OQ-010 no-fail/timers · OQ-011 supporting cast/ending canon · OQ-012 gravity/object rules — **OQ-001..012 Open with default applied for design (not user-confirmed)**. **OQ-013** prototype test results (Gate 4 `HOLD`) — **Open**.

### 17.5 Risks (`registers/risk-register.md`, all 14 Open; mitigations active)
RSK-001 programs trivial or opaque (Med/High) · RSK-002 zone snapshot/tether/dial/pod overload (Med/High) · RSK-003 2.5D diorama/direction readability (Med/High) · RSK-004 scope exceeds small team (High/Med) · RSK-005 engine/solver edge cases (Med/High) · RSK-006 layered diorama/world-awake VFX perf (Med/Med) · RSK-007 photosensitivity (Med/High) · RSK-008 colour-blind/low-vision direction/body confusion (High/High) · RSK-009 landmark/sheet/kit art cost (Med/High) · RSK-010 text-only companions/story thin (Med/Med) · RSK-011 wrong platform/business/audience assumptions (Med/Med) · RSK-012 solvability/hint drift regressions (Med/Med) · RSK-013 title/IP/licence risk, "Gravity Flip" common phrase (Med/High) · RSK-014 dial/bridge/finale difficulty spikes + Final Choice confusion (Med/Med).

### 17.6 Policy (`registers/policy-register.md`, 10)
POL-001 GP policies · POL-002 GP target API · POL-003 Apple review guidelines · POL-004 IARC · POL-005 GP data safety · POL-006 Apple app privacy details · POL-007 GP store listing · POL-008 Apple product page assets · POL-009 ESRB · POL-010 PEGI — all checked **2026-12-23** (HTTP 200); next review 2027-03-23 / submission day.

### 17.7 Other registers
Ethics audit: 36 rows `ETH-001..036`, all PASS at design, 0 open FIX. Analytics: 30 events `ANL-001..030`. Rewards: 24 `DM-001..024`. IDs: `registers/id-registry.md` (all families and counts; 132 AST, 138 ANM, 78 SFX base/126 files, 16 MUS, 7 HAP, 118 TC, 172 trace rows). Traceability: `registers/traceability.csv` (172 rows).

---

## 18. Traceability

`registers/traceability.csv` — **172 rows** linking requirement → design section → system → component → asset/data → test: 32 requirement rows; 19 screens; 24 rooms; 24 reward rows; 30 analytics events; 10 policy rows; 4 chapter groups; 9 animation groups; 6 SFX groups + MUS + HAP; 8 asset groups; 3 ethics groups; 1 tutorial group. **All `Specified` in the design baseline on default assumptions; no row is `Tested`** — verification is `HOLD` until tests run on a Unity build. Every linked ID resolves in `registers/id-registry.md`.

---

## 19. Deliverable manifest summary (owner: `deliverable-manifest.md`)

| Status | Deliverables |
|---|---|
| Written | DEL-001 `GAME-DESIGN.md` · DEL-002 `PROGRESS.md` · DEL-003 `profile.md` · DEL-004 `module-activation.md` · DEL-005 `reuse-register.csv` · DEL-006 `mechanics.md` · DEL-007 `reward-map.md` · DEL-008 `ethics-audit.md` · DEL-009 `test-notes.md` · DEL-010 `screens-and-ui.md` · DEL-011 `levels.md` · DEL-012 `narrative.md` · DEL-016 `art-assets.md` · DEL-017 `animation-audio.md` · DEL-020 `technical-plan.md` · DEL-021 `accessibility-localization.md` · DEL-022 `analytics-privacy.md` · DEL-023 `release-legal.md` · DEL-024 `asset-engine.md` · DEL-025 `registers/*` incl. `traceability.csv` · DEL-026 `deliverable-manifest.md` · DEL-027 `data/rooms/LVL-01-04.json`, `data/rooms/LVL-04-06.json` · DEL-028 root `README.md`, `.gitignore` |
| N/A — reason | DEL-013 `economy.md` (no currency/economy) · DEL-014 `simulation.md` (gravity settling is a deterministic rule in `mechanics.md`) · DEL-015 `ai-procedural.md` (all 24 rooms handcrafted) · DEL-018 `monetization.md` (premium one-off, ASM-003) · DEL-019 `retention.md` (no daily loop) |
| Planned (verification, not design files) | Unity prototype build + 5-player playtest; vertical slice + Round 2; 118 tests on device matrix; profiling/soak; accessibility passes; policy/age rating/privacy URL; trademark/similarity/legal sign-off; release build + store assets/screenshots; staged rollout + 90-day plan |

---

## 20. Final self-check

### 20.1 Gate status

| Gate | Status | Evidence |
|---|---|---|
| 1 Understand | **PASS** (defaults open) | `profile.md`; `module-activation.md` (23/23 modules routed); one-go mode so Checkpoint 1 delivered without stop; assumptions `ASM-001..018` remain Open defaults (DEC-001, DEC-021) |
| 2 Reuse audit | **PASS** | `reuse-register.csv` 22 rows (18 NEW / 3 REUSE / 1 CONFIGURE); GitHub tree inspection of 11 org repos 2026-12-23; no component claimed without evidence |
| 3 Design | **PASS (design)** | All 18 active modules specified; 32 REQ design-complete, 20 MECH, 15 OBJ, 14 CTRL, 15 TUT, 35 STB, 4 MYS, 24 DM, 36 ETH, 19 SCR, 24 LVL, 30 ANL, 132 AST, 138 ANM, 78 SFX base/126 files, 16 MUS, 7 HAP; ethics 0 open FIX; no decision violates ethics; DEC-020 |
| 4 Prototype | **HOLD — awaiting prototype test results** | No Unity build, no Round 1 playtest; OQ-013 open; protocol + thresholds ready in `test-notes.md` §2/§4; design-time simulator verification is not a playtest; DEC-020 |
| 5 Production plan & traceability | **PASS (design)** | `traceability.csv` 172 rows; `asset-engine.md` 387 prompts + 121 procedural + 8 source-only, coverage PASS, 0 missing; manifests/registers current; all IDs resolve |
| 6 Release | **HOLD — verification pending** | Design-stage checks PASS (manifest all Written/N/A; ethics 36/36 design PASS; traceability; asset-engine); verification items pending: prototype, tests, Unity harness, performance, a11y, save, analytics, ethics build re-audit, policy/ratings/privacy/store assets, trademark/legal/licences, release build audit |

### 20.2 "Done when" checklist (SKILL)

- [x] Output root defaulted to the new game repo `.docs/gameplan/` (`C:\Work\gravity-flip\.docs\gameplan\`) and recorded in `PROGRESS.md`; existing `laser-escape` package untouched (DEC-002).
- [x] One-go mode honoured: Checkpoints 1–3 completed in one run without approval questions; no checkpoint pause; every gate outcome honest (`HOLD` where evidence is absent).
- [x] Every Deliverable Manifest item is `Written` or `N/A — reason`.
- [x] Every active module has its file; rules/numbers stated once and cross-referenced.
- [x] All registers current; traceability 172 rows; Ethics Audit 36/36 PASS at design with 0 open FIX (build re-audit pending).
- [x] `GAME-DESIGN.md` is the complete current master document; `asset-engine.md` exists with coverage audit `PASS — zero missing prompts` (387/387, 0 failures).
- [x] Final handoff lists open `POL`, `OQ`, `DEC`, `RSK`, `LIC` counts with owners and next actions, plus `ASM` status (Open defaults applied; not user-confirmed).
- [x] No Unity build, test, playtest, profiling, age rating, trademark search or legal sign-off is claimed; assumptions were not silently marked confirmed.

### 20.3 Open items summary and next actions

- **ASM 18 Open defaults applied (not user-confirmed; DEC-021)**; numerical values still validated in prototype/playtest. **OQ: 13 Open (OQ-001..012 defaults applied; OQ-013 prototype HOLD).** **DEC 21 recorded (DEC-001..021).** **RSK: 14 Open with mitigations active.** **POL 10 checked 2026-12-23**, re-verify on submission day (owner producer/legal). **LIC 14 rows**, verifications/assignments pending (owner producer/legal). **REQ 32 design-complete (not user-confirmed), 0 Verified. TC 118 specified, 0 executed in Unity.**
- **Next actions:** (1) **User (owner):** review `GAME-DESIGN.md` and confirm or change the 12 open assumptions/OQs (`OQ-001..012`), then give explicit go-ahead for M0 (build-start gate moves from HOLD to PASS when accepted); (2) **Producer/legal (owner):** trademark/similarity search (`RSK-013`, careful with the common phrase "Gravity Flip"), licence proofs/assignments, privacy policy/regional legal review and policy re-check; (3) **Build team (owner, after go-ahead):** M0 — create Unity 6000.3 LTS + URP 2D project, CI skeleton, `Tools.BoardHarness`, greybox 4-room prototype with `TEMP-ASSET-001..020`, run Round 1 5-player playtest → Gate 4 outcome (`OQ-013`); then M2 vertical slice (Chapter 1), M3 content production with room validation in CI, M4 beta + Round 2 + full 118-test/device/accessibility/performance/save/analytics passes + ethics/legal re-audit, M5 soft launch gates → M6 launch → M7 90-day plan.

**One-go design and implementing plan generated on 2026-12-23. Checkpoint 2 (Design complete) and Checkpoint 3 assessment (Prototype `HOLD` / Release `HOLD`) delivered; build-start gate `HOLD — awaiting user acceptance and go-ahead for M0`. No build was started and no approval was requested.**
