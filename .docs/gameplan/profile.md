# Game Profile — Gravity Flip — The World Upside Down

Schema: `schemas/game-profile.schema.json`
Profile version: 1.0 (Gate 1) · Date: 2026-12-23 · Final design baseline 2026-12-23

## Identity
- Working title: **Gravity Flip — The World Upside Down**
- Slug: `gravity-flip`
- One-line concept: A story-driven **2.5D side-scrolling gravity-manipulation puzzle adventure** in which **Flip**, a small creature born from a fragment of the celestial machine **The Axis**, programs short sequences of gravity directions (up, down, left, right), turns gravity zones, drops crates and rescue pods, and links tether orbs to cross a world whose regions have each evolved around a different "down" — while uncovering that gravity was reversed on purpose to keep an ancient celestial creature asleep beneath the world.
- Source material / reference: User brief "Gravity Flip — The World Upside Down" (FACT-USER, 2026-12-23). No other source material supplied.
- Repository: `https://github.com/WaterWheelSite/gravity-flip` (public, branch `main`, created 2026-12-23; HTTP 201; DEC-002). No existing Gravity Flip repo was present among the 78 WaterWheelSite repositories listed before creation (FACT-PROJECT).
- Profile version: 1.0
- Status: full Standard design package complete in one-go mode (Gates 1, 2, 3, 5 PASS at design; Gate 4 `HOLD`, Gate 6 `HOLD`; DEC-020/021).

## Experience

### Player Needs Profile (owner: `references/player-experience-principles.md`)
- Primary player types: **mastery seeker** (the "aha" of a small gravity program that lands every body exactly where it should) and **explorer** (what each region's civilization does with its own gravity, who turned the Axis, and what sleeps beneath).
- Secondary player types: **builder/creator** (composing a short program and watching the whole diorama execute it) and **narrative-immersed player** (Flip, Tessa, Mossback and The Warden; the gentle sky-whale Vael and the choice whether to wake it).
- Top three needs served:
  1. **Competence** — deterministic, fair spatial-sequence puzzles where the player's own command program produces the "the whole world tilts" payoff (Research: self-determination; Heuristic: flow / sawtooth difficulty).
  2. **Curiosity** — who reversed the Axis, why every region has its own gravity, and what is held beneath the world (Heuristic: information gap; Limited: narrative transportation).
  3. **Ownership / relatedness** — the regions Flip permanently settles (lanterns lit, kites flying, waterfalls flowing upward, ocean curtains flowing, streets levelled) and the friends he makes (Tessa, Mossback, the Warden's trust) (Heuristic: ownership; Limited: narrative transportation).
- Needs intentionally not targeted: social comparison, leaderboards, competitive urgency, FOMO/streaks, gambling-style variable rewards, spending-driven status, grind.
- Why this player chooses this game: gravity change is not only a movement trick — each region's people, buildings, plants and sea are shaped by a different "down," and every program you write changes how the whole diorama falls; solving a room permanently changes how its inhabitants live.
- Thank You Test sentence: *"The player will be glad tomorrow that they played because each program gave them a fair 'aha' — a short list of gravity flips that made a whole floating diorama settle exactly as planned — the region visibly changed for the better because of what they worked out, and they could stop at a clean point any time with no pressure to spend or hurry."*

### Core experience
- Player fantasy: You are **Flip**, a small gravity-sensitive creature born from a shard of The Axis who can program local gravity direction and tip whole structures, guiding falling crates, rescue pods and tether orbs to bring a world turned upside down into balance.
- Player promise: *"When the world loses its sense of direction, one little creature must decide which way everything should fall."*
- Core action: Read a miniature floating diorama; set a short **Gravity Program** of up to 8 directions (Down, Up, Left, Right); rotate fixed **Axis Dials** that turn linked **Gravity Zones**; press **Run** and watch Flip, crates, rescue pods and tether orbs fall, slide, align, break barriers, latch switches, open gates and dock pods command by command; read the result and adjust the program.
- Core rule: Each command applies one gravity direction. At the start of a command every body chooses its gravity once: the direction of the Gravity Zone it is inside, or the commanded direction otherwise; it keeps that direction until it settles in micro-steps (max 60). Bodies move one cell per micro-step; walls, closed gates, unshattered Fragile Barriers and Attractor Bridge cells block; a body targeting a Fragile Barrier breaks it; linked Tether Orbs aligned in a row or column with a clear gap create an Attractor Bridge; switches and the Axis Core latch on occupancy; a Rescue Pod that ends a command on its Dock Pad docks and locks; the run is COMPLETE the moment a command ends with Flip on the Beacon, all switches on, all pods docked and the Core active (ASM-008/016; full rules in `mechanics.md`).
- Core loop: **Read** the diorama (walls, zones, dials, bodies, pads, beacon) → **Plan** the sequence and dial orientations → **Program** up to 8 gravity commands → **Run** → **Watch** command by command and micro-step by micro-step → **Read result** (complete / incomplete + exact unmet conditions) → **Adjust** (auto-rewind free; program and dial orientations kept) → **World settles** on success → next room.
- Win condition: Room — Flip ends a command on the Goal Beacon, every Gravity Switch is latched, every Rescue Pod is docked on its Dock Pad, and (in LVL-04-06) the Axis Core is active; the world-change vignette plays and Room Complete appears. Chapter — all 6 rooms solved + chapter closer. Game — Chapter 4's final choice (`RESTORE` or `HOLD`) confirmed and its epilogue resolves.
- Fail condition: **None by design (ASM-007).** Rooms are untimed; an incomplete run gently shows a diagnostic chip naming what is still unmet and rewinds the bodies to their start positions, keeping the player's program and dial orientations. Undo, Clear, Rewind and Reset Room are always free. No lives, enemies, damage or timers.
- Session length (target): 10–20 minutes = 2–4 rooms plus one story beat (ASM-006); rooms 2–6 minutes (median 3.5; ASM-005).
- Intended emotional / cognitive experience: calm study → focused planning → the "aha" of a program clicking → glee when the whole diorama tilts and every body lands → awe when the room's landmark visibly wakes; rising mystery across chapters toward the final choice.
- Natural stopping point: Every solved room (Room Complete + world-change vignette saved) and every chapter ending (`SCR-PLAY-07`).

## Classification (keep axes separate)

| Axis | Value | Source |
|---|---|---|
| Experience / genre (primary) | puzzle | FACT-USER ("Puzzle Adventure") |
| Secondary genre influences | adventure, narrative | FACT-USER ("Story-Driven") |
| Session model | level session, grouped into chapter sittings | ASM-006 |
| Content structure | 4 chapters × 6 handcrafted rooms = 24 rooms | FACT-USER (4 regions); ASM-005 |
| Dimension | 2.5D | FACT-USER |
| Camera | side-scrolling side view; single-screen 20×12 board (80 px cells; 1600×960 in 1920×1080) staged in 4-layer parallax; Gravity Atlas scrolls side-to-side; subtle camera push-in on world-awake | FACT-USER; ASM-008 |
| Art style | warm, luminous, weightless miniature floating-diorama storybook; handcrafted clockwork-celestial | FACT-USER |
| Asset representation | hybrid: 3D-looking characters and objects drawn as 2D sprites on layered 2D side-view planes; no runtime 3D meshes | ASM-015 |
| Interaction model | program a gravity sequence: set up to 8 direction commands, rotate Axis Dials, Run, adjust speed/skip, Rewind, Undo, Clear, Hint | FACT-USER; ASM-010 |
| Narrative model | character-led linear cinematic story with environmental/world-change storytelling; one final binary choice and two hopeful epilogues | FACT-USER; ASM-011 |
| Complexity | layered (program basics → crates/switches/gates → barriers → tether bridges → zones/dials → pods/docks → multi-body chains → all four directions → two-orb-pair and two-dial compositions) | FACT-USER; ASM-008 |
| Platform / input | mobile landscape touch-first (Android/iOS) + secondary desktop (Windows/macOS) mouse + keyboard | ASM-002 (OQ-001) |
| Input | touch; mouse + keyboard; gamepad optional later | ASM-002 |
| Business model | premium one-off purchase; no ads, no IAP, no live ops, no tracking | ASM-003 (OQ-002) |
| Production scale | small team, 24 rooms, 14–18 weeks to content-complete | ASM-005/014 |
| Preset (Prototype / Standard / Full) | **Standard** | ASM-001 (OQ-003) |

## Audience and constraints
- Intended audience / age band: 13+ teen and adult puzzle-adventure players; family-safe; reading age 11+ (ASM-004; OQ-008).
- Age / safety considerations: the "world turned upside down by a deliberate reversal" premise is a gentle mechanical-celestial mystery, never horror; the Sleeper (Vael) is a gentle sky-whale, not a monster; no gore, violence, enemies, horror, gambling, chat or UGC. Glowing pulses, gravity ripples, world-awake VFX and final blooms are a P0 photosensitivity consideration (REQ-023). No purchases exist in-game under ASM-003.
- Accessibility needs: colour-blind-safe gravity/object glyphs (type shown by shape + glyph + label, never colour alone), photosensitivity flash limits, reduced-motion mode (instant body cell moves with static direction arrows, no camera moves/tumble/particles/parallax), full sound-off play, captions/story text always on, 150 % text, ≥96×96 px (48 dp) touch targets, high-contrast mode, keyboard-only desktop path (program, dial, run, rewind without mouse), screen-reader labels/roles, independent toggles. Measured rules owned by `accessibility-localization.md`.
- Team / skills: small team — 1 game designer, 1 Unity programmer, 1–2 artists (2.5D/3D-look sprites), contract composer/SFX (ASM-014).
- Time / budget constraints: 14–18 weeks to content-complete at Standard scope (ASM-014; OQ-006).
- Technical constraints: Unity URP 2D renderer; deterministic integer micro-step simulation + solver; no Unity physics; mobile memory/GPU budgets; save/resume; 24 data-driven rooms validated by a headless solver (ASM-008).
- Reuse opportunities (FACT-PROJECT, 78 org repos listed 2026-12-23): WaterWheelSite hosts `game-dev-unity-skills` (docs + portal examples; 50 `.cs`), `unity-publishing-pipeline` (build/publish orchestrator; 33 `.py`, 19 `.asset`), design-only sibling packages (`domino-jam`, `number-shift`, `laser-escape`, `conveyor-jam`, `gearbox-kingdom`, `ice-slide-challenge`, `pipe-dream-dash`, `rail-rascals`; each 30–32 files, 0 runtime assets) and `glowcatch` (single-file `.cs` microgame). Gate 2 inspected these trees; no runtime component is reusable (see `reuse-register.csv`).

## Experience Hypothesis
> "For curious puzzle-adventure players aged 13+ who enjoy clever machines and surprising worlds, Gravity Flip delivers the feeling of being Flip, a tiny gravity-sensitive creature whose short gravity programs make whole upside-down dioramas settle exactly as planned, through writing a short sequence of gravity directions, rotating Axis Dials, and running it on a miniature side-view board, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal and how a command makes Flip and objects fall in each of the first two rooms unaided, at least 4 of 5 can explain without prompting that their own command program caused the movement they watched, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

## Risks and unknowns
- **The one thing that must be fun:** the "one little plan, the whole world tilts" payoff — writing three or four gravity commands, pressing Run, and watching Flip, crates, pods and orbs fall, break, latch, dock and settle exactly as designed (or discovering precisely why they didn't). If Run is just a slow cutscene after an obvious program, the game fails.
- **Largest design risk:** programs become either trivial (one obvious direction) or opaque trial-and-error as zones, snapshot timing, tether bridges and multi-body locks stack; the zone snapshot rule and bridge formation must read clearly (RSK-001, RSK-002, RSK-003).
- **Largest technical risk:** a deterministic micro-step simulation + dial/program solver that stays fast across 24 rooms, matches runtime exactly, powers 3-tier hints, while holding 60 FPS on low-end mobile with layered 2.5D dioramas and world-awake VFX (RSK-005, RSK-006).
- **Assumptions:** `ASM-001..ASM-018` (`registers/assumptions.md`). **Open questions:** `OQ-001..OQ-013` (`registers/open-questions.md`).

Key assumptions summary:
- ASM-001 Standard preset · ASM-002 mobile landscape + desktop · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4 chapters × 6 rooms = 24 · ASM-006 session 10–20 min · ASM-007 untimed, no-fail; incomplete runs auto-rewind keeping program and dial orientations · ASM-008 deterministic 20×12 board, 8-slot program, micro-steps ≤60 per command, zone snapshot rule · ASM-009 gravity ribbon/object glyphs, colour never sole signal · ASM-010 program strip + dial rotate + Run + speed controls · ASM-011 binary final choice RESTORE / HOLD with two hopeful epilogues · ASM-012 no voice-over · ASM-013 English-only launch · ASM-014 small team, 14–18 weeks · ASM-015 soft-3D-look 2D sprites on layered 2D stage · ASM-016 fixed object rules (switch latch, gate, barrier, dock lock, tether bridge, dial→zone mapping, Core, conflict order) · ASM-017 free 3-tier hints + 120 s auto-assist + 3-incomplete-run nudge · ASM-018 haptics default off, full sound-off/reduced-motion/high-contrast support.

## Smallest prototype
- **Slice:** Unity 2.5D greybox of **4 rooms (~9–12 minutes)** with `TEMP-ASSET` placeholders:
  - **P1 — First Tumble (LVL-01-01 layout):** add three gravity commands (Down, Right, Down), press Run, watch Flip fall to the ledge, slide right, drop onto the Beacon and wake the village lamp; teaches program → Run → cascade → consequence.
  - **P1 — A Bridge of Pull (LVL-01-04 layout):** slide above the gap then drop so two Tether Orbs align and form an Attractor Bridge that catches Flip on the Beacon; tests the "objects become paths" insight.
  - **P2 — The Kite-Rigger's Lift (LVL-01-05 layout):** rotate an Axis Dial once to turn a Gravity Zone Up, slide into the zone, then rise; tests the zone snapshot rule and world-tilting transformation.
  - **P2 — The Glider's Perch (LVL-02-03 layout):** slide a Rescue Pod and Flip right, drop the pod onto its Dock Pad while Flip reaches the Beacon; tests multi-body destination planning and a first world-change + Tessa's kite.
  - Full minimal flow: room load, program strip, direction set/clear, dial rotate, Run, speed ×1/×2/×4 + hold, step micro-step playback, result chip, auto-rewind on incomplete, pause, room complete + one story beat + world-awake vignette stub, quit/return.
- **Success criteria (ASM thresholds, Gate 4):**
  - ≥ 4 of 5 target players understand the goal and how a command moves Flip and objects in P1 unaided.
  - ≥ 4 of 5 want to play the next room.
  - Median enjoyment ≥ 4/5; median perceived fairness ≥ 4/5.
  - ≥ 4 of 5 can explain unprompted that the program they wrote caused the Tether Orb bridge in P1.
  - ≥ 4 of 5 can explain the zone snapshot rule (a zone decides gravity for whoever starts a command inside it) after P2, with the hint card if needed.
  - Zero crashes, zero P0 blockers; input-to-feedback ≤ 100 ms on the minimum device class.
- **Test method:** moderated think-aloud playtest with 5 target players (13+ puzzle/adventure players); observation notes, 5-point enjoyment/fairness scales and short free-recall questions; participant consent, guardian consent for minors, no personal data stored (`test-notes.md` §4).
