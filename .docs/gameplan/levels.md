# Levels and Content — Gravity Flip — The World Upside Down

Owner of: chapter/room structure, difficulty curve, `room-schema/1`, the 9 full sample rooms, the 15 compact room specifications, content pipeline and level QA rules. Rules referenced here are owned by `mechanics.md`; story text by `narrative.md`; asset IDs by `art-assets.md` and `animation-audio.md`.

Evidence labels follow `SKILL.md`. All first-try percentages, times and state counts are `ASM` starting values validated in playtests. **Every intended solution below is verified against the same Python rules model used to design the rooms; fresh machine validation in Unity (`Tools.BoardHarness` + `Game.Domain`) is `HOLD` until a build exists.** The simulation is deterministic: given dial orientations and a command sequence, a room is COMPLETE or INCOMPLETE with a diagnostic; the solver searches command sequences shortest-first (ties broken by fewer dial rotations, then command order D, U, L, R) with a cap of 500,000 simulated programs.

---

## 1. Structure

- **Chapters:** 4 (`CHP-01..CHP-04`), exactly the four civilizations in the brief: **The Upside-Down Village**, **The Falling Forest**, **The Hanging Ocean**, **The Broken City**.
- **Rooms per chapter:** 6. **Total launch rooms:** **24** (`LVL-01-01`..`LVL-04-06`).
- **Content unit:** one **Room** — a single-screen **20×12** floating diorama (80 px cells; 1600×960 board centred in 1920×1080) with Flip's start, a Goal Beacon, an 8-slot Gravity Program, zero or more Axis Dials/Gravity Zones/Crates/Tether Orbs/Rescue Pods/Docks/Switches/Gates/Fragile Barriers, an optional Axis Core, a World-Change Landmark and one story beat. No timers, no score, no fail state; target 2–6 minutes (median 3.5).
- **Difficulty tiers:** Tutorial, Easy, Medium, Hard, Expert.
- **Content types:** Tutorial (4: 01-01, 02-01, 03-01, 04-01) · Standard (10) · Story (4: 01-04, 02-03, 03-04, 04-03) · Relief (3: 02-05, 03-05, 04-04) · Finale (4: 01-06, 02-06, 03-06, 04-06) · **Bonus / daily / endless / sandbox:** N/A — no live-ops, daily puzzle or procedural mode exists under ASM-003.
- **Relief rooms:** LVL-02-05, LVL-03-05, LVL-04-04 after each ramp; they reuse known elements with generous layouts, no new dial/orb combination and fewer dependencies.
- **New-element cadence:** 01-01 Program strip/commands/Run/Beacon; 01-02 Crate + Switch + Gate; 01-03 Fragile Barrier; 01-04 Tether Orbs + Attractor Bridge; 01-05 Gravity Zone + Axis Dial; 01-06 combination; 02-01 sideways + zone snapshot rule; 02-02 up/down lift + barrier; 02-03 Rescue Pod + Dock; 02-04 dial lift + gate; 02-06 two-body chain; 03-01 fixed zone + bridge; 03-02 pod rides zone; 03-03 dial lift + two pods; 03-04 dial lift + bridge + pod; 03-06 two pods + bridge; 04-01 all four directions; 04-02 two fixed zones + high dock; 04-03 two orb pairs; 04-05 fixed lift zone + pods; 04-06 everything + Axis Core + Final Choice.
- **9 full sample rooms (Standard requires 5–10):** LVL-01-01, LVL-01-04, LVL-01-06, LVL-02-03, LVL-02-06, LVL-03-04, LVL-03-06, LVL-04-03, LVL-04-06. The 15 remaining rooms are specified compactly with complete objects, goals, verified intended solutions and solver parity.

| Room ID | Title | Ch | Tier | Type | New element | First-try target | Avg time | Beat | Music | TUT |
|---|---|---|---|---|---|---|---|---|---|---|
| `LVL-01-01` ★ | First Tumble | CHP-01 | Tutorial | Tutorial | Program strip, 4 gravity commands, Run, Flip fall, Goal Beacon | 96 % | 45 s | `STB-003` | `MUS-003` | TUT-001, TUT-002, TUT-003 |
| `LVL-01-02` | The Loose Crate | CHP-01 | Easy | Standard | Gravity Crate, Gravity Switch, Axis Gate | 92 % | 55 s | `STB-004` | `MUS-003` | TUT-004 |
| `LVL-01-03` | The Cracked Fence | CHP-01 | Easy | Standard | Fragile Barrier | 88 % | 65 s | `STB-005` | `MUS-003` | TUT-005 |
| `LVL-01-04` ★ | A Bridge of Pull | CHP-01 | Easy | Story | Tether Orbs, Attractor Bridge | 84 % | 95 s | `STB-006` | `MUS-003` | TUT-006 |
| `LVL-01-05` | The Kite-Rigger's Lift | CHP-01 | Easy | Standard | Gravity Zone, Axis Dial, zone lift | 82 % | 85 s | `STB-007` | `MUS-003` | TUT-007, TUT-008 |
| `LVL-01-06` ★ | The Village Hangs On | CHP-01 | Easy | Finale | Combine zone lift + crate switch + gate | 76 % | 125 s | `STB-008` | `MUS-003` | TUT-009 |
| `LVL-02-01` | Sideways Roots | CHP-02 | Easy | Tutorial | L/R commands, fixed sideways/Up Zone, zone snapshot rule | 90 % | 65 s | `STB-011` | `MUS-005` | TUT-010, TUT-011 |
| `LVL-02-02` | Skyward Waterfall | CHP-02 | Easy | Standard | Up/Down lift, high switch, barrier + gate | 84 % | 80 s | `STB-012` | `MUS-005` | TUT-012 |
| `LVL-02-03` ★ | The Glider's Perch | CHP-02 | Medium | Story | Rescue Pod, Dock Pad | 80 % | 110 s | `STB-013` | `MUS-005` | TUT-013 |
| `LVL-02-04` | Turning Trunks | CHP-02 | Medium | Standard | Dial-rotated lift + crate switch gate | 78 % | 100 s | `STB-014` | `MUS-005` | TUT-014 |
| `LVL-02-05` | A Quiet Corner | CHP-02 | Easy | Relief | Relief: pod drop + barrier (no dial/orb) | 88 % | 70 s | `STB-015` | `MUS-005` | — |
| `LVL-02-06` ★ | The Living Chain | CHP-02 | Medium | Finale | Two-body chain: crate switch, barrier, pod dock + Flip | 68 % | 150 s | `STB-016` | `MUS-005` | TUT-015 |
| `LVL-03-01` | The Floating Tide | CHP-03 | Medium | Tutorial | Fixed sideways zone + Tether bridge | 88 % | 80 s | `STB-019` | `MUS-007` | — |
| `LVL-03-02` | Buoy Rescue | CHP-03 | Easy | Standard | Pod rides Gravity Zone to high dock | 78 % | 105 s | `STB-020` | `MUS-007` | — |
| `LVL-03-03` | The Undertow Dial | CHP-03 | Medium | Standard | Dial lift zone for Flip, two pods, gate + barrier | 74 % | 115 s | `STB-021` | `MUS-007` | — |
| `LVL-03-04` ★ | The Warden's Net | CHP-03 | Hard | Story | Dial lift + Tether bridge + pod drop | 66 % | 150 s | `STB-022` | `MUS-007` | — |
| `LVL-03-05` | Still Water | CHP-03 | Easy | Relief | Relief: two pods, barrier, floor/shelf slides | 86 % | 80 s | `STB-023` | `MUS-007` | — |
| `LVL-03-06` ★ | The Hanging Ocean | CHP-03 | Hard | Finale | Dial lift + Tether bridge + two pods | 60 % | 190 s | `STB-024` | `MUS-007` | — |
| `LVL-04-01` | Four Corners | CHP-04 | Medium | Tutorial | All four directions with dial lift and sideways slide | 84 % | 90 s | `STB-027` | `MUS-009` | — |
| `LVL-04-02` | The Tilted Street | CHP-04 | Hard | Standard | Two fixed zones (R and U), crate switch gate, two pods | 70 % | 135 s | `STB-028` | `MUS-009` | — |
| `LVL-04-03` ★ | The Weight of Stars | CHP-04 | Hard | Story | Two Tether orb pairs (bridge catches Flip and pod), dial lift | 66 % | 150 s | `STB-029` | `MUS-009` | — |
| `LVL-04-04` | A Quiet Square | CHP-04 | Easy | Relief | Relief: Tether bridge catch + lateral slide | 86 % | 80 s | `STB-030` | `MUS-009` | — |
| `LVL-04-05` | The Axis Stair | CHP-04 | Hard | Standard | Crate switch gate + barrier + two pods + fixed lift zone | 62 % | 175 s | `STB-031` | `MUS-009` | — |
| `LVL-04-06` ★ | The Axis Heart | CHP-04 | Expert | Finale | All pieces + two dials (one stays West), 3 pods, caged bridge, Axis Core, Final Choice | 54 % | 240 s | `STB-032` | `MUS-009` | — |

★ = full sample in §5. Every room maps to exactly one room beat (`STB-003..008`, `011..016`, `019..024`, `027..032`); chapter openers/closers live in `narrative.md`. Music melody layers `MUS-004/006/008/010` fade in after the first completed room in the chapter.

---

## 2. Difficulty curve

| Room range | Tier | New element | Target first-try | Avg. time | Limits | Psych target | Notes |
|---|---|---|---|---|---|---|---|
| LVL-01-01..01-02 | Tutorial → Easy | Program strip, Run, crate/switch/gate | 96 % → 92 % | 45–55 s | 8-command program; no timers | Competence; "one little push" | 3 → 2 commands; safe open boards |
| LVL-01-03..01-04 | Easy | Barrier; Tether bridge | 88 % → 84 % | 65–95 s | None | Insight; objects as tools | One new idea per room; generous layouts |
| LVL-01-05..01-06 | Easy | Zone + dial; combination | 82 % → 76 % | 85–125 s | None | Ownership; "the room tilts" | One dial rotation; zone lift + gate |
| LVL-02-01..02-04 | Easy → Medium | Sideways zone; lift; pod/dock; dial lift | 90 % → 78 % | 65–110 s | None | Playfulness, curiosity | 2–4 commands; first dial lift |
| LVL-02-05 | Easy (Relief) | — (pod drop + barrier refresh) | 88 % | 70 s | None | Warmth, calm | Short, no dial |
| LVL-02-06 | Medium (Finale) | Two-body chain, pod + crate + switch | 68 % | 150 s | None | Mastery, friendship | Three commands, gate timing |
| LVL-03-01..03-03 | Medium | Fixed zone + bridge; pod lift; dial lift + 2 pods | 88 % → 74 % | 80–115 s | None | Precision, trust | One new combination per room |
| LVL-03-04 | Hard (Story) | Dial lift + bridge + pod | 66 % | 150 s | None | Mystery, resolve | 3 commands + 1 dial turn |
| LVL-03-05 | Easy (Relief) | — (two pods, barrier refresh) | 86 % | 80 s | None | Breather | 2 commands |
| LVL-03-06 | Hard (Finale) | Dial lift + bridge + 2 pods | 60 % | 190 s | None | Mastery across Ch1–3 | 3 commands + 1 dial turn |
| LVL-04-01..04-02 | Medium → Hard | All four directions; two fixed zones + high dock | 84 % → 70 % | 90–135 s | None | Timing precision, trust | 4 commands + dial; 3 commands |
| LVL-04-03 | Hard (Story) | Two orb pairs + dial lift | 66 % | 150 s | None | Mastery, anticipation | Moving bridge catches pod; 3 commands + dial |
| LVL-04-04 | Easy (Relief) | — (orb bridge refresh) | 86 % | 80 s | None | Warmth before finale | 2 commands |
| LVL-04-05 | Hard | Gate + barrier + 2 pods + fixed lift zone | 62 % | 175 s | None | Composure | 4 commands; no dial |
| LVL-04-06 | Expert (Finale) | All pieces, two dials, 3 pods, Axis Core, Final Choice | 54 % | 240 s | None | Awe, agency, closure | 4 commands + 2 dial turns (one dial stays West) |

**Sawtooth rationale:** every chapter ramps over 3–5 rooms, drops to a relief room (02-05, 03-05, 04-04), then combines elements in a finale. First-try targets are `ASM`; modelled range 54–96 %. No room requires paid help, speed or luck. **Room emotional arc:** Setup (first 10 s: clear goal and one interesting object) → Plan (reading zones, dials and bodies) → Insight (the program clicks) → Payoff (the whole diorama tilts and every body lands) → Afterglow (Room Complete + beat + Journal saved) → Teaser (next-room title/preview).

---

## 3. Content unit specification — `room-schema/1`

Machine-readable rooms are JSON objects with the fields below. Two examples are delivered: `data/rooms/LVL-01-04.json` (Story sample) and `data/rooms/LVL-04-06.json` (Expert finale).

| Field | Rule |
|---|---|
| `schema` | Must equal `"room-schema/1"`. |
| `id` | `LVL-<WW>-<NN>`; unique; matches file name `data/rooms/<id>.json`. |
| `chapter` | `CHP-01..CHP-04`; matches `id` chapter digits. |
| `order` | Integer 1..24, unique, chapter order. |
| `title` | String ≤ 40 chars; roster title. |
| `tier` | Enum `Tutorial`, `Easy`, `Medium`, `Hard`, `Expert`. |
| `type` | Enum `Tutorial`, `Standard`, `Story`, `Relief`, `Finale`. |
| `targetIntensity` | Integer 1..5 (reward ladder peak). |
| `grid` | `{"w":20,"h":12,"origin":"bottom-left","cellPx":80}` fixed. |
| `flipStart` | `[x,y]` Flip's start cell; unique, in bounds, not a wall/object cell. |
| `walls` | Array of `[x,y]` cells that are always solid and block bodies; may be empty. May not overlap fixed objects, bodies, docks, switches, gates, barriers, dials or beacon. |
| `zones` | Array `{"id":"Z<n>","rect":[x0,y0,x1,y1],"dir":"U/ D/ L/ R"}` (fixed) or `{"id":"Z<n>","rect":[…],"dial":"D<n>"}`. Rect inclusive, in bounds. Each cell belongs to at most one zone. |
| `dials` | Array `{"id":"D<n>","cell":[x,y],"initial":"N/E/S/W","rotatable":bool,"zoneIds":["Z<n>"]}`. A dial sets the gravity direction of every zone listing it: N→Up, E→Right, S→Down, W→Left. Rotatable dials turn 90° clockwise per Rotate action. Dial cells are solid obstacles for bodies. |
| `crates` | Array `{"id":"C<n>","cell":[x,y]}` movable 1×1 bodies affected by gravity. |
| `orbs` | Array `{"id":"O<n>","cell":[x,y],"link":"TG-<n>"}` movable 1×1 bodies; exactly two orbs per link. |
| `pods` | Array `{"id":"P<n>","cell":[x,y],"dock":[x,y]}` movable Rescue Pods and their target Dock cells. |
| `switches` | Array `{"id":"S<n>","cell":[x,y]}`; non-blocking marker cells; latch on when any body enters/occupies them. |
| `gates` | Array `{"id":"GT<n>","cell":[x,y],"switches":["S…"]}`; solid while any linked switch is off, open (non-solid) when all linked switches are latched. Gate cells are solid obstacles to all bodies when closed. |
| `barriers` | Array `{"id":"B<n>","cell":[x,y]}`; solid until any body attempts to move into the cell, then permanently broken for the run. |
| `beacon` | `[x,y]` Goal Beacon cell (non-blocking marker). |
| `core` | Optional `{"id":"K<n>","cell":[x,y]}` Axis Core receiver (non-blocking marker); latches active when any body occupies its cell. Required only in `LVL-04-06`. |
| `hints` | `{"tier1":str,"tier2":str,"tier3":str}`; three authored hint tiers matching the solver (≤220 chars each). |
| `intendedSolution` | `{"dialsRotatedClockwise":{"D<n>":0-3},"commands":["D|U|L|R", …]}`; the authored shortest solution verified by the solver. |
| `expectedSolutionCommands` / `expectedSolutionTurns` | Integer counts: commands ≤ 8, turns ≤ 3 per rotatable dial. |
| `storyBeat` | One existing `STB-<number>` mapped to this room. |
| `tutorial` | Array of `TUT-001..TUT-015` prompts triggered in this room; may be empty. |
| `music` | `MUS-003/005/007/009` base track for the chapter. |
| `expectedTimeSec` / `firstTryTargetPct` | `ASM` playtest starting targets from §1. |
| `accessibilityVariant` | `"standard"` at launch (reduced-motion behaviour is global, owned by `animation-audio.md` §1.4). |
| `finalChoice` | `true` only in `LVL-04-06`; opens `SCR-PLAY-06` after COMPLETE. |

**Rules keywords used below:** a **body** is Flip, a Crate, a Pod or a Tether Orb. At the start of each command every body chooses its gravity direction once: the direction of the Gravity Zone it currently occupies, or the commanded direction if outside all zones; it keeps that direction until the command settles (the **zone snapshot rule**). Bodies move one cell per micro-step until no body moves or 60 micro-steps pass. Two bodies never enter the same cell; a body may move into a cell vacated in the same micro-step; cell conflicts keep the lower body in order (FLIP, crates, orbs, pods by ID). Walls, closed gates, out-of-bounds edges and unshattered barriers block; a body targeting a Fragile Barrier breaks it and stays put that micro-step. An **Attractor Bridge** covers every cell strictly between two linked Tether Orbs when they share a row or column with a gap of at least one cell and no wall, closed gate, unbroken barrier, docked pod or other body between them; bridge cells are solid for every body while they exist. Switches and the Axis Core latch when any body occupies their cell; a Pod whose cell equals its Dock at the end of a command docks, locks in place and becomes solid. After each command, COMPLETE requires Flip on the Beacon, all Switches on, all Pods docked and (when present) the Core active. A run is COMPLETE the moment any command ends with all conditions true; remaining commands are ignored. If the program ends unmet, the run is INCOMPLETE with a diagnostic naming the unmet conditions (or `turbulence` if a command hits the 60-step cap).

---

## 4. Full samples — index

| Section | Room | Title | Tier / Type | Beat | Intended actions |
|---|---|---|---|---|---|
| §5.1 | `LVL-01-01` | First Tumble | Tutorial / Tutorial | `STB-003` | D, R, D |
| §5.2 | `LVL-01-04` | A Bridge of Pull | Easy / Story | `STB-006` | R, D |
| §5.3 | `LVL-01-06` | The Village Hangs On | Easy / Finale | `STB-008` | rotate D1 ×1; D, R, D |
| §5.4 | `LVL-02-03` | The Glider's Perch | Medium / Story | `STB-013` | R, D |
| §5.5 | `LVL-02-06` | The Living Chain | Medium / Finale | `STB-016` | U, D, R |
| §5.6 | `LVL-03-04` | The Warden's Net | Hard / Story | `STB-022` | rotate D1 ×1; D, R, D |
| §5.7 | `LVL-03-06` | The Hanging Ocean | Hard / Finale | `STB-024` | rotate D1 ×1; D, R, D |
| §5.8 | `LVL-04-03` | The Weight of Stars | Hard / Story | `STB-029` | rotate D1 ×1; D, R, D |
| §5.9 | `LVL-04-06` | The Axis Heart | Expert / Finale | `STB-032` | D1 stays W; rotate D2 ×2; U, D, R, D |

**ASCII map legend (20 columns × 12 rows, top row is y=11):** `.` empty · `#` wall · digits `1..9` = Gravity Zone label (see Zones) · `d` rotatable Axis Dial · `x` fixed Dial · `Z`? none · `G` Axis Gate · `B` Fragile Barrier · `S` Gravity Switch · `C` Crate · `P` Rescue Pod · `D` Dock Pad · `O` Tether Orb · `A` Goal Beacon · `K` Axis Core · `F` Flip start. Where objects stand on zone cells the object letter is drawn; the Zones line gives the full rectangle.

---

## 5. Full sample rooms


### §5.1 `LVL-01-01` — First Tumble (CHP-01 · Tutorial/Tutorial · 45 s · 96 %)

**Meta:** targetIntensity 2 · story beat `STB-003` · music `MUS-003` · tutorial TUT-001, TUT-002, TUT-003 · accessibilityVariant `standard` · finalChoice no.

**Board:** 20×12 cells, 80 px each (1600×960 board centred in 1920×1080). **Start:** Flip at (3, 9).

**Objects:** none beyond the board walls.

**Walls:** y=6: x=11; y=5: x=0..9; y=0: x=6..15.

**Goal:** Flip ends on Beacon (10, 1); no time limit and no fail state.

**Map:**

```text
....................
....................
...F................
....................
....................
...........#........
##########..........
....................
....................
....................
..........A.........
......##########....
```

**Intended solution:** no dial changes; commands **D, R, D**; press Run. **Plan (§6 simulation):** complete at the final command; solver searched 33 programs to find this shortest program and it matches the authored solution (MATCH).

**Hints:** T1 "Flip falls the way you command; get him onto the ledge, across it, then down to the beacon." · T2 "Drop first onto the wide ledge, slide right until the small wall stops you, then drop again." · T3 "D, R, D; no dial changes; press Run.".

**Psych rationale:** Competence — the first program makes Flip fall exactly as predicted; immediate cause-and-effect (Heuristic: feedback loop; Research: self-determination).


### §5.2 `LVL-01-04` — A Bridge of Pull (CHP-01 · Easy/Story · 95 s · 84 %)

**Meta:** targetIntensity 3 · story beat `STB-006` · music `MUS-003` · tutorial TUT-006 · accessibilityVariant `standard` · finalChoice no.

**Board:** 20×12 cells, 80 px each (1600×960 board centred in 1920×1080). **Start:** Flip at (3, 9).

**Objects:** Tether Orbs: O1 at (8, 8) (TG-1), O2 at (12, 8) (TG-1).

**Walls:** y=9: x=11; y=8: x=7, x=9, x=11, x=13; y=6: x=3; y=2: x=8, x=12; y=1: x=8, x=12; y=0: x=0..19.

**Goal:** Flip ends on Beacon (10, 4); no time limit and no fail state.

**Map:**

```text
....................
....................
...F.......#........
.......#O#.#O#......
....................
...#................
....................
..........A.........
....................
........#...#.......
........#...#.......
####################
```

**Intended solution:** no dial changes; commands **R, D**; press Run. **Plan (§6 simulation):** complete at the final command; solver searched 17 programs to find this shortest program and it matches the authored solution (MATCH).

**Hints:** T1 "Two Tether Orbs make a bridge only when they share a row with a clear gap between them." · T2 "Slide Flip right until the wall above the gap; let the orbs settle onto their pedestals; then drop Flip onto the bridge." · T3 "R, D; Run.".

**Psych rationale:** Insight/curiosity — two Tether Orbs turn into a bridge only when aligned; the player discovers a relationship rather than a button (Heuristic: discovery).


### §5.3 `LVL-01-06` — The Village Hangs On (CHP-01 · Easy/Finale · 125 s · 76 %)

**Meta:** targetIntensity 3 · story beat `STB-008` · music `MUS-003` · tutorial TUT-009 · accessibilityVariant `standard` · finalChoice no.

**Board:** 20×12 cells, 80 px each (1600×960 board centred in 1920×1080). **Start:** Flip at (3, 8).

**Objects:** Dials: D1 at (2, 3) initial W, rotatable, controls Z1 · Zones: Z1 rect (16, 1, 17, 10) turned by D1 · Crates: C1 at (8, 8) · Switches: S1 at (8, 1) · Gates: GT1 at (14, 2) (opens when S1 on).

**Walls:** y=11: x=16..17; y=2: x=17; y=1: x=0..7, x=9..15; y=0: x=0..19.

**Goal:** Flip ends on Beacon (16, 10); all Switches latched (S1); no time limit and no fail state.

**Map:**

```text
................##..
................A1..
................11..
...F....C.......11..
................11..
................11..
................11..
................11..
..d.............11..
..............G.11..
########S#######11..
####################
```

**Intended solution:** rotate D1 clockwise ×1; commands **D, R, D**; press Run. **Plan (§6 simulation):** complete at the final command; solver searched 157 programs to find this shortest program and it matches the authored solution (MATCH).

**Hints:** T1 "Three things must happen: wake the switch, open the gate, ride the zone." · T2 "Drop the crate through the gap onto the switch; slide Flip through the opened gate into the zone's column; then rise." · T3 "Rotate Dial 1 once (W→N); program D, R, D; Run.".

**Psych rationale:** Ownership — three earlier ideas chain in one plan; the village lantern bridge wakes because of the arrangement (Heuristic: ownership).


### §5.4 `LVL-02-03` — The Glider's Perch (CHP-02 · Medium/Story · 110 s · 80 %)

**Meta:** targetIntensity 3 · story beat `STB-013` · music `MUS-005` · tutorial TUT-013 · accessibilityVariant `standard` · finalChoice no.

**Board:** 20×12 cells, 80 px each (1600×960 board centred in 1920×1080). **Start:** Flip at (3, 1).

**Objects:** Pods/Docks: P1 at (6, 8) → dock (14, 3).

**Walls:** y=8: x=15; y=7: x=6; y=2: x=14; y=0: x=0..19.

**Goal:** Flip ends on Beacon (19, 1); all Pods docked (P1→(14, 3)); no time limit and no fail state.

**Map:**

```text
....................
....................
....................
......P........#....
......#.............
....................
....................
....................
..............D.....
..............#.....
...F...............A
####################
```

**Intended solution:** no dial changes; commands **R, D**; press Run. **Plan (§6 simulation):** complete at the final command; solver searched 17 programs to find this shortest program and it matches the authored solution (MATCH).

**Hints:** T1 "A Rescue Pod has to rest in its Dock Pad at the end of a command." · T2 "Slide Flip and the pod right; then drop the pod straight down its column onto the dock." · T3 "R, D; Run.".

**Psych rationale:** Relatedness — Mossback's glider perch is restored when the pod docks; the puzzle delivers a small act of rescue before the character appears (Limited/Heuristic: narrative transportation).


### §5.5 `LVL-02-06` — The Living Chain (CHP-02 · Medium/Finale · 150 s · 68 %)

**Meta:** targetIntensity 3 · story beat `STB-016` · music `MUS-005` · tutorial TUT-015 · accessibilityVariant `standard` · finalChoice no.

**Board:** 20×12 cells, 80 px each (1600×960 board centred in 1920×1080). **Start:** Flip at (3, 1).

**Objects:** Crates: C1 at (5, 8) · Pods/Docks: P1 at (7, 1) → dock (12, 1) · Switches: S1 at (5, 10) · Gates: GT1 at (10, 1) (opens when S1 on) · Barriers: B1 at (9, 1).

**Walls:** y=7: x=5; y=1: x=13; y=0: x=0..19.

**Goal:** Flip ends on Beacon (11, 1); all Switches latched (S1); all Pods docked (P1→(12, 1)); no time limit and no fail state.

**Map:**

```text
....................
.....S..............
....................
.....C..............
.....#..............
....................
....................
....................
....................
....................
...F...P.BGAD#......
####################
```

**Intended solution:** no dial changes; commands **U, D, R**; press Run. **Plan (§6 simulation):** complete at the final command; solver searched 40 programs to find this shortest program and it matches the authored solution (MATCH).

**Hints:** T1 "Three bodies share one slide: Flip, the pod, and the floor." · T2 "Lift everything to light the switch, drop back to the floor, then slide right; the pod docks just ahead of Flip." · T3 "U, D, R; Run.".

**Psych rationale:** Competence/mastery — three commands coordinate Flip, a crate switch, a gate and a pod; the chapter's falling forest wakes with Mossback (Heuristic: flow).


### §5.6 `LVL-03-04` — The Warden's Net (CHP-03 · Hard/Story · 150 s · 66 %)

**Meta:** targetIntensity 4 · story beat `STB-022` · music `MUS-007` · tutorial — · accessibilityVariant `standard` · finalChoice no.

**Board:** 20×12 cells, 80 px each (1600×960 board centred in 1920×1080). **Start:** Flip at (3, 1).

**Objects:** Dials: D1 at (2, 4) initial W, rotatable, controls Z1 · Zones: Z1 rect (3, 1, 4, 8) turned by D1 · Tether Orbs: O1 at (8, 8) (TG-1), O2 at (12, 8) (TG-1) · Pods/Docks: P1 at (17, 8) → dock (17, 1).

**Walls:** y=10: x=3..4; y=9: x=11; y=8: x=7, x=9, x=11, x=13, x=18; y=3: x=7, x=13; y=2: x=8, x=12; y=1: x=8, x=12; y=0: x=0..19.

**Goal:** Flip ends on Beacon (10, 4); all Pods docked (P1→(17, 1)); no time limit and no fail state.

**Map:**

```text
....................
...##...............
...........#........
...11..#O#.#O#...P#.
...11...............
...11...............
...11...............
..d11.....A.........
...11..#.....#......
...11...#...#.......
...F1...#...#....D..
####################
```

**Intended solution:** rotate D1 clockwise ×1; commands **D, R, D**; press Run. **Plan (§6 simulation):** complete at the final command; solver searched 157 programs to find this shortest program and it matches the authored solution (MATCH).

**Hints:** T1 "The orbs' bridge is a floor for Flip; the dial zone lifts him to the starting ledge." · T2 "Lift up in the zone while everything falls; slide above the gap; drop onto the bridge." · T3 "Rotate Dial 1 once (W→N); D, R, D; Run.".

**Psych rationale:** Autonomy/mystery — rotating a dial changes a whole zone; the bridge and pod set up the Warden's reveal (Limited: narrative transportation; Heuristic: insight).


### §5.7 `LVL-03-06` — The Hanging Ocean (CHP-03 · Hard/Finale · 190 s · 60 %)

**Meta:** targetIntensity 4 · story beat `STB-024` · music `MUS-007` · tutorial — · accessibilityVariant `standard` · finalChoice no.

**Board:** 20×12 cells, 80 px each (1600×960 board centred in 1920×1080). **Start:** Flip at (3, 1).

**Objects:** Dials: D1 at (2, 4) initial W, rotatable, controls Z1 · Zones: Z1 rect (3, 1, 4, 8) turned by D1 · Tether Orbs: O1 at (8, 8) (TG-1), O2 at (12, 8) (TG-1) · Pods/Docks: P1 at (17, 8) → dock (17, 1), P2 at (16, 4) → dock (18, 4).

**Walls:** y=10: x=3..4; y=9: x=11; y=8: x=7, x=9, x=11, x=13, x=18; y=4: x=19; y=3: x=7, x=13, x=16; y=2: x=8, x=12; y=1: x=8, x=12; y=0: x=0..19.

**Goal:** Flip ends on Beacon (10, 4); all Pods docked (P1→(17, 1), P2→(18, 4)); no time limit and no fail state.

**Map:**

```text
....................
...##...............
...........#........
...11..#O#.#O#...P#.
...11...............
...11...............
...11...............
..d11.....A.....P.D#
...11..#.....#..#...
...11...#...#.......
...F1...#...#....D..
####################
```

**Intended solution:** rotate D1 clockwise ×1; commands **D, R, D**; press Run. **Plan (§6 simulation):** complete at the final command; solver searched 157 programs to find this shortest program and it matches the authored solution (MATCH).

**Hints:** T1 "Two pods, one drop, one slide; then drop Flip onto the orb bridge." · T2 "Rotate the dial to lift Flip; on the first drop the falling pod docks, the shelf pod waits; slide right to dock it and line up Flip; then drop." · T3 "Rotate Dial 1 once (W→N); D, R, D; Run.".

**Psych rationale:** Mastery — two pods, an orb bridge and a dial lift in one plan; the floating ocean curtain starts flowing (Heuristic: flow; Limited: ownership).


### §5.8 `LVL-04-03` — The Weight of Stars (CHP-04 · Hard/Story · 150 s · 66 %)

**Meta:** targetIntensity 4 · story beat `STB-029` · music `MUS-009` · tutorial — · accessibilityVariant `standard` · finalChoice no.

**Board:** 20×12 cells, 80 px each (1600×960 board centred in 1920×1080). **Start:** Flip at (3, 1).

**Objects:** Dials: D1 at (2, 4) initial W, rotatable, controls Z1 · Zones: Z1 rect (3, 1, 4, 8) turned by D1 · Tether Orbs: O1 at (8, 8) (TG-1), O2 at (12, 8) (TG-1), O3 at (14, 9) (TG-2), O4 at (17, 9) (TG-2) · Pods/Docks: P1 at (16, 8) → dock (16, 1), P2 at (15, 11) → dock (15, 7).

**Walls:** y=10: x=3..4; y=9: x=11; y=8: x=7, x=9, x=11, x=13; y=6: x=13, x=18; y=5: x=14, x=17; y=4: x=14, x=17; y=3: x=7, x=13..14, x=17; y=2: x=8, x=12, x=14, x=17; y=1: x=8, x=12, x=14, x=17; y=0: x=0..19.

**Goal:** Flip ends on Beacon (10, 4); all Pods docked (P1→(16, 1), P2→(15, 7)); no time limit and no fail state.

**Map:**

```text
...............P....
...##...............
...........#..O..O..
...11..#O#.#O#..P...
...11..........D....
...11........#....#.
...11.........#..#..
..d11.....A...#..#..
...11..#.....##..#..
...11...#...#.#..#..
...F1...#...#.#.D#..
####################
```

**Intended solution:** rotate D1 clockwise ×1; commands **D, R, D**; press Run. **Plan (§6 simulation):** complete at the final command; solver searched 157 programs to find this shortest program and it matches the authored solution (MATCH).

**Hints:** T1 "Two orb pairs make two bridges: one catches Flip, the other catches a pod." · T2 "Rotate the dial to lift Flip; drop so the orbs and pod fall into place; slide above the lower bridge; drop onto it." · T3 "Rotate Dial 1 once (W→N); D, R, D; Run.".

**Psych rationale:** Climax insight — two orb pairs form two bridges (one catching a pod mid-air, one catching Flip); the 'weight of stars' idea pays off the Tether mechanic (Heuristic: peak-end).


### §5.9 `LVL-04-06` — The Axis Heart (CHP-04 · Expert/Finale · 240 s · 54 %)

**Meta:** targetIntensity 5 · story beat `STB-032` · music `MUS-009` · tutorial — · accessibilityVariant `standard` · finalChoice yes.

**Board:** 20×12 cells, 80 px each (1600×960 board centred in 1920×1080). **Start:** Flip at (2, 5).

**Objects:** Dials: D1 at (1, 4) initial W, rotatable, controls Z1; D2 at (13, 4) initial S, rotatable, controls Z2 · Zones: Z1 rect (2, 5, 3, 8) turned by D1; Z2 rect (14, 1, 15, 9) turned by D2 · Crates: C1 at (5, 8) · Tether Orbs: O1 at (16, 6) (TG-1), O2 at (18, 6) (TG-1) · Pods/Docks: P1 at (7, 1) → dock (15, 1), P2 at (8, 1) → dock (16, 1), P3 at (17, 9) → dock (17, 7) · Switches: S1 at (5, 11) · Gates: GT1 at (11, 1) (opens when S1 on) · Barriers: B1 at (9, 1).

**Axis Core:** K1 at (14, 4).

**Walls:** y=10: x=2..3; y=7: x=5, x=16, x=18; y=6: x=15, x=19; y=5: x=16, x=18; y=4: x=16, x=18; y=3: x=16, x=18; y=2: x=16, x=18; y=1: x=17; y=0: x=0..19.

**Goal:** Flip ends on Beacon (14, 11); all Switches latched (S1); all Pods docked (P1→(15, 1), P2→(16, 1), P3→(17, 7)); Axis Core K1 at (14, 4) active; no time limit and no fail state.

**Map:**

```text
.....S........A.....
..##................
..............22.P..
..11.C........22....
..11.#........22#D#.
..11..........22O.O#
..F1..........22#.#.
.d...........dK2#.#.
..............22#.#.
..............22#.#.
.......PPB.G..2DD#..
####################
```

**Intended solution:** rotate D2 clockwise ×2; commands **U, D, R, D**; press Run. **Plan (§6 simulation):** complete at the final command; solver searched 2,189 programs to find this shortest program and it matches the authored solution (MATCH).

**Hints:** T1 "Three pods must dock, a switch must latch, the Core must wake, and Flip must reach the beacon. One dial should stay exactly as you found it." · T2 "Leave Dial 1 facing West so its zone slides Flip to the west wall on the first Up command; rotate Dial 2 twice to aim its lift Up. Lift, drop, slide right, then ride the lift through the Core." · T3 "Keep Dial 1 at W; rotate Dial 2 twice (S→W→N); U, D, R, D; Run.".

**Psych rationale:** Agency/closure — three pods, two dials (one deliberately untouched), an Axis Core and the beacon; the final plan opens the Final Choice (Limited/Heuristic: narrative transportation; Research: autonomy).


---

## 6. Compact room specifications (15)

Each compact room lists its full object set, goal, intended solution and verification. ASCII maps for the two JSON rooms are in §5; the simulator that verified §5 also verified every room below.

| Room | Meta | Objects | Walls | Goal | Intended solution | Verification |
|---|---|---|---|---|---|---|
| `LVL-01-02` The Loose Crate | CHP-01 · Easy/Standard · 55 s · 92 % · `STB-004` · `MUS-003` · TUT TUT-004 | Crates: C1 at (8, 8) · Switches: S1 at (8, 1) · Gates: GT1 at (6, 4) (opens when S1 on); Flip (3, 8); Beacon (12, 4) | y=4: x=13; y=3: x=0..7, x=9..19; y=0: x=0..19 | Flip ends on Beacon (12, 4); all Switches latched (S1); no time limit and no fail state | no dial changes; D, R | Plan COMPLETE at last command; solver shortest 8 programs; MATCH |
| `LVL-01-03` The Cracked Fence | CHP-01 · Easy/Standard · 65 s · 88 % · `STB-005` · `MUS-003` · TUT TUT-005 | Barriers: B1 at (4, 3), B2 at (7, 1); Flip (4, 8); Beacon (10, 1) | y=1: x=11; y=0: x=0..19 | Flip ends on Beacon (10, 1); no time limit and no fail state | no dial changes; D, R | Plan COMPLETE at last command; solver shortest 8 programs; MATCH |
| `LVL-01-05` The Kite-Rigger's Lift | CHP-01 · Easy/Standard · 85 s · 82 % · `STB-007` · `MUS-003` · TUT TUT-007, TUT-008 | Dials: D1 at (2, 2) initial W, rotatable, controls Z1 · Zones: Z1 rect (9, 1, 10, 10) turned by D1; Flip (4, 1); Beacon (9, 10) | y=11: x=9..10; y=1: x=10; y=0: x=0..19 | Flip ends on Beacon (9, 10); no time limit and no fail state | rotate D1 clockwise ×1; R, D | Plan COMPLETE at last command; solver shortest 45 programs; MATCH |
| `LVL-02-01` Sideways Roots | CHP-02 · Easy/Tutorial · 65 s · 90 % · `STB-011` · `MUS-005` · TUT TUT-010, TUT-011 | Zones: Z1 rect (8, 1, 9, 9) dir U; Flip (2, 4); Beacon (16, 10) | y=11: x=8..9; y=10: x=17; y=4: x=9; y=3: x=2; y=0: x=0..19 | Flip ends on Beacon (16, 10); no time limit and no fail state | no dial changes; R, D, R | Plan COMPLETE at last command; solver shortest 72 programs; MATCH |
| `LVL-02-02` Skyward Waterfall | CHP-02 · Easy/Standard · 80 s · 84 % · `STB-012` · `MUS-005` · TUT TUT-012 | Crates: C1 at (8, 6) · Switches: S1 at (8, 10) · Gates: GT1 at (11, 1) (opens when S1 on) · Barriers: B1 at (7, 1); Flip (4, 1); Beacon (15, 1) | y=5: x=8; y=1: x=16; y=0: x=0..19 | Flip ends on Beacon (15, 1); all Switches latched (S1); no time limit and no fail state | no dial changes; U, D, R | Plan COMPLETE at last command; solver shortest 40 programs; MATCH |
| `LVL-02-04` Turning Trunks | CHP-02 · Medium/Standard · 100 s · 78 % · `STB-014` · `MUS-005` · TUT TUT-014 | Dials: D1 at (2, 3) initial W, rotatable, controls Z1 · Zones: Z1 rect (16, 1, 17, 10) turned by D1 · Crates: C1 at (6, 8) · Switches: S1 at (6, 10) · Gates: GT1 at (12, 1) (opens when S1 on); Flip (3, 1); Beacon (16, 10) | y=11: x=16..17; y=7: x=6; y=1: x=17; y=0: x=0..19 | Flip ends on Beacon (16, 10); all Switches latched (S1); no time limit and no fail state | rotate D1 clockwise ×1; U, D, R, D | Plan COMPLETE at last command; solver shortest 669 programs; MATCH |
| `LVL-02-05` A Quiet Corner | CHP-02 · Easy/Relief · 70 s · 88 % · `STB-015` · `MUS-005` · TUT — | Pods/Docks: P1 at (3, 8) → dock (3, 1) · Barriers: B1 at (5, 2); Flip (3, 9); Beacon (7, 2) | y=2: x=8; y=0: x=0..19 | Flip ends on Beacon (7, 2); all Pods docked (P1→(3, 1)); no time limit and no fail state | no dial changes; D, R | Plan COMPLETE at last command; solver shortest 8 programs; MATCH |
| `LVL-03-01` The Floating Tide | CHP-03 · Medium/Tutorial · 80 s · 88 % · `STB-019` · `MUS-007` · TUT — | Zones: Z1 rect (1, 6, 6, 9) dir R · Tether Orbs: O1 at (8, 8) (TG-1), O2 at (12, 8) (TG-1); Flip (3, 9); Beacon (10, 4) | y=9: x=11; y=8: x=7, x=9, x=11, x=13; y=2: x=8, x=12; y=1: x=8, x=12; y=0: x=0..19 | Flip ends on Beacon (10, 4); no time limit and no fail state | no dial changes; L, D | Plan COMPLETE at last command; solver shortest 13 programs; MATCH |
| `LVL-03-02` Buoy Rescue | CHP-03 · Easy/Standard · 105 s · 78 % · `STB-020` · `MUS-007` · TUT — | Zones: Z1 rect (9, 4, 10, 9) dir U · Pods/Docks: P1 at (4, 8) → dock (10, 11) · Barriers: B1 at (12, 1); Flip (2, 1); Beacon (15, 1) | y=8: x=11; y=7: x=4; y=1: x=16; y=0: x=0..19 | Flip ends on Beacon (15, 1); all Pods docked (P1→(10, 11)); no time limit and no fail state | no dial changes; R, D | Plan COMPLETE at last command; solver shortest 17 programs; MATCH |
| `LVL-03-03` The Undertow Dial | CHP-03 · Medium/Standard · 115 s · 74 % · `STB-021` · `MUS-007` · TUT — | Dials: D1 at (2, 4) initial W, rotatable, controls Z1 · Zones: Z1 rect (14, 1, 15, 9) turned by D1 · Crates: C1 at (5, 8) · Pods/Docks: P1 at (8, 1) → dock (15, 1), P2 at (9, 1) → dock (16, 1) · Switches: S1 at (5, 11) · Gates: GT1 at (12, 1) (opens when S1 on) · Barriers: B1 at (11, 1); Flip (2, 1); Beacon (14, 10) | y=11: x=14..15; y=7: x=5; y=1: x=17; y=0: x=0..19 | Flip ends on Beacon (14, 10); all Switches latched (S1); all Pods docked (P1→(15, 1), P2→(16, 1)); no time limit and no fail state | rotate D1 clockwise ×1; U, D, R, D | Plan COMPLETE at last command; solver shortest 669 programs; MATCH |
| `LVL-03-05` Still Water | CHP-03 · Easy/Relief · 80 s · 86 % · `STB-023` · `MUS-007` · TUT — | Pods/Docks: P1 at (8, 6) → dock (16, 6), P2 at (5, 8) → dock (5, 1) · Barriers: B1 at (12, 6); Flip (2, 4); Beacon (19, 4) | y=6: x=17; y=5: x=8; y=3: x=2; y=0: x=0..19 | Flip ends on Beacon (19, 4); all Pods docked (P1→(16, 6), P2→(5, 1)); no time limit and no fail state | no dial changes; D, R | Plan COMPLETE at last command; solver shortest 8 programs; MATCH |
| `LVL-04-01` Four Corners | CHP-04 · Medium/Tutorial · 90 s · 84 % · `STB-027` · `MUS-009` · TUT — | Dials: D1 at (2, 4) initial W, rotatable, controls Z1 · Zones: Z1 rect (3, 1, 4, 8) turned by D1; Flip (3, 1); Beacon (9, 1) | y=10: x=3..4; y=9: x=16; y=1: x=8; y=0: x=0..19 | Flip ends on Beacon (9, 1); no time limit and no fail state | rotate D1 clockwise ×1; D, R, D, L | Plan COMPLETE at last command; solver shortest 643 programs; MATCH |
| `LVL-04-02` The Tilted Street | CHP-04 · Hard/Standard · 135 s · 70 % · `STB-028` · `MUS-009` · TUT — | Zones: Z1 rect (6, 6, 9, 8) dir R; Z2 rect (16, 1, 17, 9) dir U · Crates: C1 at (4, 8) · Pods/Docks: P1 at (6, 7) → dock (11, 3), P2 at (17, 1) → dock (17, 11) · Switches: S1 at (4, 11) · Gates: GT1 at (9, 1) (opens when S1 on); Flip (3, 1); Beacon (14, 1) | y=7: x=4, x=12; y=2: x=11; y=1: x=15; y=0: x=0..19 | Flip ends on Beacon (14, 1); all Switches latched (S1); all Pods docked (P1→(11, 3), P2→(17, 11)); no time limit and no fail state | no dial changes; U, D, R | Plan COMPLETE at last command; solver shortest 40 programs; MATCH |
| `LVL-04-04` A Quiet Square | CHP-04 · Easy/Relief · 80 s · 86 % · `STB-030` · `MUS-009` · TUT — | Tether Orbs: O1 at (8, 8) (TG-1), O2 at (12, 8) (TG-1); Flip (3, 9); Beacon (10, 4) | y=9: x=11; y=8: x=7, x=9, x=11, x=13; y=2: x=8, x=12; y=1: x=8, x=12; y=0: x=0..19 | Flip ends on Beacon (10, 4); no time limit and no fail state | no dial changes; R, D | Plan COMPLETE at last command; solver shortest 17 programs; MATCH |
| `LVL-04-05` The Axis Stair | CHP-04 · Hard/Standard · 175 s · 62 % · `STB-031` · `MUS-009` · TUT — | Zones: Z2 rect (14, 1, 15, 9) dir U · Crates: C1 at (5, 8) · Pods/Docks: P1 at (7, 1) → dock (15, 1), P2 at (8, 1) → dock (16, 1) · Switches: S1 at (5, 11) · Gates: GT1 at (11, 1) (opens when S1 on) · Barriers: B1 at (9, 1); Flip (2, 1); Beacon (14, 11) | y=10: x=2..3; y=7: x=5; y=1: x=17; y=0: x=0..19 | Flip ends on Beacon (14, 11); all Switches latched (S1); all Pods docked (P1→(15, 1), P2→(16, 1)); no time limit and no fail state | no dial changes; U, D, R, D | Plan COMPLETE at last command; solver shortest 161 programs; MATCH |

---

## 7. Hints for all 24 rooms

Hints are free in every room and solver-backed (`mechanics.md` §7): Tier 1 describes the idea, Tier 2 the piece/slot/direction plan, Tier 3 the exact next actions including dial rotations. The runtime hint generator recomputes Tiers 2–3 from the current dial orientations and program using the solver; the authored strings below are the baseline for the starting state and for offline validation.

| Room | Tier 1 (idea) | Tier 2 (plan) | Tier 3 (exact next action) |
|---|---|---|---|
| `LVL-01-01` | Flip falls the way you command; get him onto the ledge, across it, then down to the beacon. | Drop first onto the wide ledge, slide right until the small wall stops you, then drop again. | D, R, D; no dial changes; press Run. |
| `LVL-01-02` | A crate can wake a switch, and a switch can open a gate. | Drop both first so the crate lands in the gap on the switch; then slide Flip right along his ledge. | D, R; Run. |
| `LVL-01-03` | Fragile Barriers break when something falls into them. | Fall straight down through the first barrier, then slide right through the second one. | D, R; Run. |
| `LVL-01-04` | Two Tether Orbs make a bridge only when they share a row with a clear gap between them. | Slide Flip right until the wall above the gap; let the orbs settle onto their pedestals; then drop Flip onto the bridge. | R, D; Run. |
| `LVL-01-05` | A Gravity Zone decides the fall of anyone standing in it when a command begins; a dial turns its whole zone. | Rotate Dial 1 one step clockwise so its zone points Up; slide into the zone's bottom, then use any command to rise. | Rotate Dial 1 once (W→N); program R, D; Run. |
| `LVL-01-06` | Three things must happen: wake the switch, open the gate, ride the zone. | Drop the crate through the gap onto the switch; slide Flip through the opened gate into the zone's column; then rise. | Rotate Dial 1 once (W→N); program D, R, D; Run. |
| `LVL-02-01` | The sideways zone over the gap lifts whoever begins a command inside it. | Slide right along your ledge to the wall inside the zone; use any command so the zone lifts you; then slide right at the top. | R, D, R; the zone overrides D to lift; Run. |
| `LVL-02-02` | Up can be as useful as down: lift the crate to its high switch. | Lift everything, then drop back to the floor and slide right; the switch stays on once lit. | U, D, R; Run. |
| `LVL-02-03` | A Rescue Pod has to rest in its Dock Pad at the end of a command. | Slide Flip and the pod right; then drop the pod straight down its column onto the dock. | R, D; Run. |
| `LVL-02-04` | The dial from LVL-01-05 can turn a lift zone; this time the crate opens the gate too. | Rotate the dial once to lift the zone; use a lift-and-drop cycle to latch the switch, then slide through the gate into the zone. | Rotate Dial 1 once (W→N); U, D, R, D; Run. |
| `LVL-02-05` | The pod sits right below Flip; a barrier stands between him and the beacon. | Drop both so the pod docks and Flip rests on it; then slide right through the barrier. | D, R; Run. |
| `LVL-02-06` | Three bodies share one slide: Flip, the pod, and the floor. | Lift everything to light the switch, drop back to the floor, then slide right; the pod docks just ahead of Flip. | U, D, R; Run. |
| `LVL-03-01` | A zone pushes whoever starts a command inside it; the orbs need a clear gap to make a bridge. | Use a first command that leaves the caged orbs alone while the zone slides you above the gap; then fall together onto the bridge. | L, D; Run. |
| `LVL-03-02` | A pod can ride a zone too; docks can be high above the floor. | Slide the pod into the Up zone's column, then drop: the zone lifts the pod to the high dock. | R, D; Run. |
| `LVL-03-03` | Rotate a dial to turn the zone into a lift for Flip; the crate must light the gate first. | Lift, drop, slide all three along the floor, then use the zone to rise to the beacon. | Rotate Dial 1 once (W→N); U, D, R, D; Run. |
| `LVL-03-04` | The orbs' bridge is a floor for Flip; the dial zone lifts him to the starting ledge. | Lift up in the zone while everything falls; slide above the gap; drop onto the bridge. | Rotate Dial 1 once (W→N); D, R, D; Run. |
| `LVL-03-05` | One pod falls to the floor; the other slides along its shelf. | Drop first so the left pod docks; then slide right: the shelf pod crosses the barrier to its dock while Flip reaches the beacon. | D, R; Run. |
| `LVL-03-06` | Two pods, one drop, one slide; then drop Flip onto the orb bridge. | Rotate the dial to lift Flip; on the first drop the falling pod docks, the shelf pod waits; slide right to dock it and line up Flip; then drop. | Rotate Dial 1 once (W→N); D, R, D; Run. |
| `LVL-04-01` | A dial zone can lift Flip before you use every direction. | Rotate the dial for an Up lift; slide right at the top, drop to the floor, then slide left to the beacon. | Rotate Dial 1 once (W→N); D (zone lifts), R, D, L; Run. |
| `LVL-04-02` | One zone slides a pod sideways; another lifts a pod to a high dock; the crate opens the gate. | Lift everything first to light the switch and dock the high pod; drop so the sideways pod falls onto its pedestal dock; then slide Flip through the gate. | U, D, R; Run. |
| `LVL-04-03` | Two orb pairs make two bridges: one catches Flip, the other catches a pod. | Rotate the dial to lift Flip; drop so the orbs and pod fall into place; slide above the lower bridge; drop onto it. | Rotate Dial 1 once (W→N); D, R, D; Run. |
| `LVL-04-04` | The orbs need a clear drop column between their cages before their bridge can carry Flip. | Slide Flip above the gap; then fall: the orbs land on their pedestals and their bridge catches Flip. | R, D; Run. |
| `LVL-04-05` | Light the switch with an upward command, return to the floor, slide right through the gate, then ride the fixed lift zone. | U lifts the crate to the switch and Flip up; D brings all back; R slides Flip behind the docked pods into the zone; then any command lifts Flip to the beacon. | U, D, R, D; Run. |
| `LVL-04-06` | Three pods must dock, a switch must latch, the Core must wake, and Flip must reach the beacon. One dial should stay exactly as you found it. | Leave Dial 1 facing West so its zone slides Flip to the west wall on the first Up command; rotate Dial 2 twice to aim its lift Up. Lift, drop, slide right, then ride the lift through the Core. | Keep Dial 1 at W; rotate Dial 2 twice (S→W→N); U, D, R, D; Run. |

---

## 8. Content pipeline, QA and post-launch

### 8.1 Pipeline (per room)

1. Design on paper with the gravity-program model: choose the new idea, the object set, 2–5 intended commands, at most 1–2 rotatable dials and 1–3 pods/crates/orbs.
2. Encode as `room-schema/1`; run the validator, the intended-solution replay and the shortest-program solver (cap 500,000 simulated programs).
3. Check rejections: no wall overlaps, no two bodies sharing a cell, zones in bounds, dial zone links valid, hints match solver, ≤8 commands, solver matches intended solution.
4. Build a greybox in Unity `Tools.BoardHarness` and confirm the plan matches `Game.Domain`; add to CI `board-validate`.
5. Two human play checks (designer + fresh player) and timing within 0.6–1.6× target; log first-try %, pushes (runs), rewinds, hints and comprehension.
6. Lock content, generate the three authored hints, map the story beat and landmark, then mark the room ready.

**Rejection criteria:** any room with no solution within 500,000 simulated programs; intended solution not COMPLETE; shortest solver result different from the authored solution without a recorded DEC; hint text not matching solver; wall/object overlap; zone rect out of bounds; dial link to a missing zone; >8 commands; a restart target above 1 s; or a room where the only way to learn a rule is trial and error with no hint.

**Authoring velocity target:** 3–4 rooms per week including map, hints and two play checks (`ASM`).

### 8.2 Quality bar for launch

- All 24 rooms pass the validator; all 24 intended solutions replay COMPLETE; shortest solver solution equals the authored intended solution for every room; 9 samples verified in the shipped `Game.Domain`.
- Every room has a story beat, a World-Change Landmark, three hint tiers and a first-try target; every first 10 rooms has tutorial coverage; relief rooms after each ramp.
- Zero unsolvable rooms, zero soft-locks, zero rooms requiring paid help or luck; reduced-motion and sound-off passes recorded for every room.

### 8.3 Post-launch backlog (unscheduled, free content updates only; owned by `release-legal.md`)

| Update (backlog) | Planned content | New mechanic/object | Window | Target metric / go-no-go |
|---|---|---|---|---|
| Update 1 "More Rooms to Flip" | 4 bonus rooms (`LVL-01-07..10`, new combinations of existing pieces and one zone variant; 1 extra landmark each) | none — new layouts only | ≥ 8 weeks after launch, fixed content drop | Go if crash-free ≥ 99.5 %, no open P0/P1, room validation + solver pass; free to owners |
| Update 2 "Many Voices" | Localization + accessibility/comfort fixes; no paid content | none | after Update 1 feedback review | Go if translation in-context QA passes with no layout regressions |
| Update 3 "After the Fall" | 1 epilogue vignette room per ending revisiting the Drift (2 narrative rooms using existing pieces/zones) | none (narrative) | ≥ 12 weeks after launch | Go if epilogue completion and Thank-You feedback are positive |

No content is gated by payment, chance, streak or timer; any update is free to owners; updates never add ads, purchases or pressure.

---

## 9. Acceptance checklist (Level and Content module)

- [x] 4 chapters × 6 rooms = 24 rooms with titles, tiers, types, beats, music, tutorials, first-try targets and average times.
- [x] Difficulty curve with relief rooms, new-element cadence and sawtooth rationale; every value labelled `ASM`.
- [x] `room-schema/1` fully specified (fields, types, bounds, validation) and 2 machine-readable JSON examples written (`LVL-01-04.json`, `LVL-04-06.json`).
- [x] 9 full samples (within the Standard 5–10 rule) with ASCII maps, complete objects, goals, verified intended solutions, solver parity, hints and psych rationale.
- [x] 15 compact specs with complete object sets, goals, walls, verified solutions and solver parity.
- [x] Three-tier hints authored for all 24 rooms and aligned with solver output.
- [x] Every room's intended solution verified in the design-time rules simulator, and every shortest solver result matches the authored solution.
- [x] Content pipeline, rejection criteria, QA bar and 3 free post-launch proposals recorded.
- [x] Machine validation inside Unity/harness is honestly `HOLD`; no Unity build exists.

**Compliance note:** This file owns chapter/room structure, schema, samples, solutions, hints and content pipeline. Rules and keywords live in `mechanics.md`; story beats/speakers in `narrative.md`; rewards in `reward-map.md`; prompts/IDs in `art-assets.md`, `animation-audio.md` and `asset-engine.md`.
