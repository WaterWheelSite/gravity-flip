# Mechanics and Interaction — Gravity Flip — The World Upside Down

Owner of: core loop, controls `CTRL-01..14`, gravity-program rules, board/micro-step rules, state machine `SYS-001..014`, objects `OBJ-001..015`, determinism, tutorial prompts `TUT-001..015`, hints, undo/rewind, mechanics `MECH-001..020`, prototype acceptance criteria. Other files reference these rules; they do not restate them. UI layout lives in `screens-and-ui.md`; level data and verified solutions in `levels.md`; reward timings in `reward-map.md`; animation/audio IDs in `animation-audio.md`.

Evidence labels follow `SKILL.md`. All numeric values are `ASM` starting values validated in prototype/playtests unless a hard design rule is stated.

---

## 1. Core loop and play layers

**Core loop:** **Read** the diorama (walls, gravity zones, dials, bodies, pads, beacon) → **Plan** a short gravity program and dial orientations → **Program** up to 8 directions and rotate dials → **Run** → **Watch** each command settle in micro-steps → **Read result** (complete or exact unmet conditions) → **Adjust** (auto-rewind keeps program and dial orientations) → **World settles** on COMPLETE → next room.

| Layer | Time scale | Goal | Core action | Feedback / reward | Needs served | Psych rationale and evidence strength |
|---|---|---|---|---|---|---|
| Micro | 0.1–3 s | Pleasant tactile feel while editing | Tap slot, place arrow, rotate dial, press Run | Slot tick, arrow drop, dial snap, gravity ripple, Flip tumble, Step 1–3 feedback | Competence, autonomy | Immediate cause-and-effect feedback loop (Heuristic; Research: self-determination) |
| Level / round | 1–6 min | Make the diorama settle exactly | Plan & run a gravity program | Result chip, bodies landing, pod docks, beacon, world-awake vignette, Room Complete | Competence, insight, ownership | Deterministic planning → "aha" → visible renewal (Heuristic: flow; peak-end) |
| Session | 10–20 min | 2–4 rooms + one story beat, stop cleanly | Chain rooms through a chapter | Song melody layer, Journal save, room complete closure | Relatedness, curiosity, ownership | Chaptered closure with no timers or pressure (Heuristic: Zeigarnik closure) |
| Daily | — | **N/A — no daily loop, streaks or return mechanics exist (ASM-003)** | — | — | — | — |
| Long-term | Weeks | Finish the story and choose an ending | Play 4 chapters, complete the Final Choice | Chapter cards, companion cards, epilogues, Atlas awake states | Closure, ownership | Narrative transportation + ownership over a restored world (Limited/Heuristic) |

- **Second-by-second loop:** 0–1 s read selected slot / dial → 1–2 s choose direction or rotate → 2–3 s see arrow/dial feedback and outgoing zone arrows → 3–5 s press Run and watch command 1 settle → 5–10 s watch remaining commands or pause/adjust.
- **Minute-by-minute loop:** Study room (10–25 s) → set 2–5 commands and 0–2 dial turns (15–35 s) → Run and read diagnostics (10–20 s) → adjust (20–60 s) → solve and watch world settle (15–25 s).
- **Session loop:** Room 1 → Room 2 → optional story beat → Room 3 → Room Complete/Chapter card → stop. Natural stopping point: every Room Complete (`SCR-PLAY-04`) and every chapter/epilogue card (`SCR-PLAY-07`); the save is written before those screens appear.
- **No fail, no timers, no score, no stars, no currency.** Rooms are untimed; nothing is purchasable.

---

## 2. Controls `CTRL-01..14`

Input maps to intents, never directly to device events. Touch targets: program slots 96×96 px (with 12 px gaps), direction buttons 112×112 px, Rotate 128×128, Run lever 176×176, Speed chip 128×128, Rewind 112×112, HUD icons 112×112, dials 96×96 world hit area (min 80 px visual). Keyboard focus is always visible (`AST-UI-031`). On phones the program strip sits in the lower half and Run/Rotate/Rewind in the lower-right thumb arc.

| Control ID | Action | Touch input | Mouse / keyboard equivalent | Tolerance / debounce | Feedback (animation, sound, haptic) | Edge case |
|---|---|---|---|---|---|---|
| `CTRL-01` | Select a program slot for editing | Tap a slot in the program strip | Click slot; `1`–`8` select slot | 80 ms debounce; slot hit 96×96 px | Selection ring `ANM-UI-018`, `ANM-OBJ-019` highlight, `SFX-OBJ-001`, `HAP-001` | Selecting an empty slot only moves focus; selecting a filled slot lets `CTRL-02` overwrite; selecting slot 8 and pressing a direction advances focus to Run lever |
| `CTRL-02` | Set / change the selected slot's gravity direction | Tap one of four direction buttons (Down, Up, Left, Right) | Click direction button; keyboard `↓/S` Down, `↑/W` Up, `←/A` Left, `→/D` Right | 80 ms debounce; repeat after 350 ms every 160 ms only when advancing through slots | Arrow tile drops `ANM-OBJ-020`, `SFX-OBJ-002`, `HAP-001`; Slot 1 feedback Step 1 Tick | Setting a direction overwrites the slot; focus auto-advances to next slot (wraps to Run after slot 8); touch buttons never block a running animation |
| `CTRL-03` | Delete the command in the selected slot | Tap the small clear notch on the selected slot | `Backspace` / `Delete` | 250 ms debounce | Tile lifts out `ANM-OBJ-019`, `SFX-OBJ-029` | Deleting an empty slot shows a soft tooltip "Slot is already empty" (no error sound); deleting after Run is allowed only in BUILD |
| `CTRL-04` | Clear the whole program (keep dial orientations) | Tap Clear tool in program strip header (112×112) | `C` | 250 ms debounce | Slots empty in a wave `ANM-UI-019`, `SFX-OBJ-004` | Clear affects commands only; dial orientations stay; Undo restores previous program; empty program shows a soft toast "Program is empty" |
| `CTRL-05` | Select / rotate a fixed Axis Dial 90° clockwise | Tap a Dial on the board to select it, then tap Rotate tool; or tap Rotate tool while a Dial is selected | Click Dial / `Tab` cycles dials & slots; `R` rotates selected Dial | 80 ms debounce; repeat after 350 ms every 160 ms | Dial pointer turns `ANM-OBJ-014`, `ANM-CHAR-004`, linked zone arrows wave `ANM-OBJ-015`, `SFX-OBJ-003/011`, `HAP-001` | Only rotatable dials rotate; locked/fixed dials reject with reason tooltip "This dial is fixed" and soft nudge; rotating in BUILD only; four rotations return to start; Undo reverts each rotation |
| `CTRL-06` | **Run** the gravity program | Tap the big Run lever (lower-right, 176×176; becomes Speed chip during run) | `Space` or `Enter` when focus is not on a text control | Single tap; 300 ms debounce; blocked while PUSHING/overlays | Lever pulls `ANM-OBJ-021`, gravity ripple `ANM-VFX-008`, `SFX-OBJ-007`, `HAP-003`; Step 0 starts | Pressing Run with an empty program is allowed and returns INCOMPLETE with gentle toast "Add a command first"; no cost, no confirm, unlimited runs |
| `CTRL-07` | Playback speed / jump to result during a run | Tap Speed chip to cycle ×1 → ×2 → ×4; hold Speed chip 400 ms to jump to final settled state | `F` cycles speed; hold `F` 400 ms or `Shift+F` jumps | 150 ms debounce; hold threshold 400 ms | Pip frame update `ANM-OBJ-022`, `SFX-UI-013`; jump plays 200 ms settle | Speed applies to future micro-step display and command pauses; jumping is visual-only and always lands on the exact precomputed final state; speed resets to ×1 on next room |
| `CTRL-08` | **Rewind** the run and restore bodies to start positions (keep program and dial orientations) | Tap Rewind tool (visible in BUILD after a run and in RESULT/PAUSED during a run) | `X` | 200 ms debounce | Bodies spring back in a wave `ANM-VFX-013`, `SFX-OBJ-026`, optional `HAP-002` | Auto-rewind happens after every incomplete run; manual Rewind during PUSHING queues a reset after the current command; Rewind never changes the program or dial orientations |
| `CTRL-09` | **Undo** the last edit (slot change, dial rotation, clear, delete) | Tap Undo HUD icon top-left (112×112) | `Z` or `Ctrl+Z` | 80 ms debounce; repeat after 350 ms every 160 ms; 300 ms between repeated undos | Reverse tween 160 ms, `SFX-OBJ-030`, optional `HAP-001` | History ≥256 edit snapshots (slot set/delete, dial rotate, clear); disabled at room start and during a run; does not undo a completed room; Undo never rewinds a run (use Rewind) |
| `CTRL-10` | **Hint** | Tap Hint bulb HUD top-right (112×112) | `H` | Opens `SCR-PLAY-05`; 250 ms debounce | Bulb pulse `ANM-UI-017`, `SFX-TUT-001` | Free, unlimited, 3 tiers from solver; Tier 3 highlights the exact next edit/action for 2.5 s; unavailable during a run/overlays |
| `CTRL-11` | **Pause** | Tap Pause HUD top-right (112×112) | `Esc`; Android `Back` in gameplay | 200 ms debounce | Pause panel `ANM-UI-011`, `SFX-UI-014`, music ducks −6 dB | Auto-pauses a run (command and micro-step frozen) and overlays; Back closes popup first, else opens Pause; focus loss/background auto-pauses |
| `CTRL-12` | Skip / advance a story beat | Tap Skip chip or plate after 0.5 s | `Space`, `Enter` or `Esc` | Single tap; 300 ms debounce | Overlay out `ANM-PLAY-002`, `SFX-UI-012` | Final Choice has no timer/skip; beats replayable in Journal; beats never block Pause |
| `CTRL-13` | Gravity Atlas / Chain Journal navigation | Tap nodes, tabs, back | Arrow keys / `Tab` + `Enter`; `Esc` back | 300 ms navigation debounce; focus ring `AST-UI-031` | `SFX-UI-001`, `SFX-UI-007` | Locked node → soft wiggle + tooltip "Settle the previous room first"; Journal lists only discovered beats/landmarks |
| `CTRL-14` | Settings / accessibility | Tap gear on menu/atlas/pause | `Esc` from menu, Settings button; keyboard focus | 300 ms debounce | `SFX-UI-005`; settings saved debounced 300 ms | Settings pause gameplay; reset progress uses confirm dialog; all toggles independent |

**Global input rules:** navigation/confirm debounce ≥300 ms; slot/direction/dial 80 ms; invalid inputs get the same soft tone (never a buzzer); no gesture-only action exists (tap only works for every control); keyboard-only path covers every screen and every gameplay action.

---

## 3. Rules

### 3.1 Board and coordinates

- **Board:** 20 columns × 12 rows (`x = 0..19` left→right, `y = 0..11` bottom→top); 80 px cells; 1600×960 board centred in a 1920×1080 frame (160 px side margins, 60 px top/bottom). Outside the board is solid (bodies cannot leave).
- **Cells:** each cell is empty, a wall, a rotatable/fixed Axis Dial (solid obstacle), a closed Axis Gate (solid), an unbroken Fragile Barrier (solid until broken), a docked Rescue Pod (solid), an open/broken object (non-solid), or a non-blocking marker (Switch, Dock Pad, Goal Beacon, Axis Core, Gravity Zone overlay).
- **Bodies:** movable 1×1 entities: **Flip**, **Gravity Crates**, **Rescue Pods**, **Tether Orbs**. Two bodies never share a cell. Static objects (Dials, Gates, walls, docked pods) block bodies.

### 3.2 Gravity Program and running a sequence

- **Program:** up to **8 command slots**; each slot is empty or one of `D` (Down, (0,−1)), `U` (Up, (0,+1)), `L` (Left, (−1,0)), `R` (Right, (+1,0)). Empty slots are ignored; the effective program is the non-empty slots in order, left to right. There is no requirement that slots be contiguous; a gap is skipped. A program may be empty.
- **Dial orientations in BUILD:** each rotatable Axis Dial starts at its authored `initial` orientation (`N`, `E`, `S`, `W`) and rotates 90° clockwise per Rotate action: `N→E→S→W→N`. Dials cannot be rotated during a run.
- **Run:** pressing Run snapshots the current program and dial orientations, precomputes the full timeline in the pure domain engine, and plays it. Run starts in `SYS-004 PUSHING`.
- **Commands and micro-steps:** each non-empty command applies its gravity direction. A command **settles** when a micro-step produces no movement and breaks no barrier, or when the **60 micro-step cap** is reached. Then the command ends and the next command begins. Playback displays commands in order; `CTRL-07` changes only the display rate.
- **Completing early:** after each command has settled and end-of-command effects apply (pod docking, switch/core latch check), the engine evaluates COMPLETE. If COMPLETE, the run stops and any remaining commands are ignored.

### 3.3 The zone snapshot rule (exact)

At the **start of each gravity command**, every body (Flip, each Crate, each Pod, each Tether Orb) chooses one effective gravity direction for that entire command:
1. If the body's cell lies inside a Gravity Zone, its direction is that zone's current direction (fixed `U/D/L/R` or the orientation of its linked Dial mapped `N→U`, `E→R`, `S→D`, `W→L`).
2. Otherwise its direction is the command's direction `D/U/L/R`.

That direction does not change during the command, even if the body leaves a zone, enters a new zone, or a dial's linked zone would imply another direction. On the next command, directions are chosen again from the bodies' new cells. A body that starts a command outside all zones ignores zones for that whole command.

### 3.4 Micro-step algorithm (deterministic; exact order)

For each micro-step `m = 0..59` of a command:

1. **Static solids S:** all wall cells + all closed Axis Gate cells (a gate is open iff every switch in its `switches` list is latched) + cells of docked Rescue Pods. Dials are always solid; they are static obstacles listed with walls in room data.
2. **Attractor Bridges B (computed from current positions):** for each Tether Orb link pair (`Oa`, `Ob`), if they share the same row or the same column, the distance between them is ≥ 2 cells (at least one cell strictly between), and **every cell strictly between them** is (a) not in S, (b) not an unbroken Fragile Barrier, and (c) not occupied by any body, then all cells strictly between them are **bridge cells** for this micro-step. Bridge cells are solid: any body whose target cell is a bridge cell is blocked this micro-step (the owning orbs are also blocked by their own bridge cells, which keeps an aligned pair from sliding through its own bridge).
3. **Targets and breakers:** for each body `b` (in deterministic body order: FLIP first, then Crates by ID, then Orbs by ID, then Pods by ID), let `t = cell(b) + dir(b)` using the direction chosen in §3.3:
   - If `t` is outside the board, in S, or in B → `b` cannot move this micro-step.
   - Else if `t` is an unbroken Fragile Barrier → `b` attempts to break it (`breakers` set; `b` stays in place this micro-step).
   - Else → `t` is a **candidate target** for `b`.
4. **Resolve movers W:** start with W = all bodies with a candidate target. Repeat until stable:
   - For any body in W whose target is occupied by another body not in W → remove it from W.
   - For any target cell claimed by two or more bodies in W → keep the lowest body in body order and remove the others from W.
   (Each pass only removes bodies, so it terminates in ≤ number of bodies passes.)
5. **Move:** every body still in W moves simultaneously to its target cell (swaps are permitted when two bodies target each other's cells; every cell in W has a unique target).
6. **Break:** every unbroken Fragile Barrier targeted by any body in `breakers` breaks (becomes non-solid and non-breaking for the rest of the run). Barriers never regenerate during a run; Rewind restores them.
7. **Latch:** for every body's new cell: if it is a Gravity Switch cell, that switch becomes latched (`on` for the rest of the run); if it is the Axis Core cell, the Core becomes active. Switches/Core are also checked after each command even if no body moved in the final micro-step (a body occupying the cell latches it).
8. **Stop test:** if no body moved in step 5 and no barrier broke in step 6, the command is **settled**; leave the loop. Otherwise continue with micro-step `m+1`. If `m` reaches 60 without settling, the command stops at the cap and the run is marked `turbulence` (if it does not otherwise complete).

**End of command (after settled or cap):**
- **Pod docking:** each Rescue Pod whose cell equals its own Dock Pad cell and which is not already docked becomes **docked**: it stays on the pad, becomes a locked solid in S, no longer moves for the rest of the run, and `docked` is latched. A Pod passes over its dock without docking if it does not end the command there.
- **Evaluation:** the run is COMPLETE iff (a) Flip's cell equals the Goal Beacon cell, (b) every Gravity Switch in the room is latched, (c) every Rescue Pod in the room is docked, and (d) if the room has an Axis Core, it is active. If COMPLETE, stop the program immediately and report COMPLETE with `commandsUsed = this command index` and the final tick/step count.
- Otherwise continue to the next non-empty command. If no commands remain, report INCOMPLETE with diagnostic details: `flipAtBeacon` (bool), `missingSwitches[]`, `undockedPods[]`, `coreActive` (bool; true when no core), and `turbulence` (bool).

### 3.5 Result rules and diagnostics

- **Result outcomes:** only `COMPLETE` and `INCOMPLETE`. `INCOMPLETE` carries the exact unmet conditions (§3.4) and a `turbulence` flag if the 60-step cap was reached. The UI result chip shows one honest line: e.g. `"Complete! World awake — Room title"`, `"Still to do: dock Pod P1"`, `"Still to do: Switch S1 off"`, `"Still to do: Flip not at Beacon"`, or `"Too much turbulence — try fewer moves"` when cap reached. Multiple unmet conditions list up to two, then "+n more".
- **No partial win:** there is no star, score, percentage or near-miss text unless it is literally true; the diagnostic names only real unmet conditions computed by the engine.
- **No lose condition, no fail screen, no timers, no lives, no damage, no enemies, no hazards that hurt Flip.** A Fragile Barrier breaking is a tool, never a punishment; turbulence is a gentle diagnostic, not a failure state.

### 3.6 State machine `SYS-001..014`

| State | Purpose | Entry | Allowed players actions | Exit |
|---|---|---|---|---|
| `SYS-001` | LOADING | App/room load | none | → `SYS-002` when room validated & art handles ready |
| `SYS-002` | ROOM_INTRO | Board loaded | Continue/Skip | 0.8 s or confirm → `SYS-008` if on_enter beat else `SYS-003` |
| `SYS-003` | BUILD | Program/dials editable; bodies at start positions | Slot select/set/delete/clear, dial rotate, Undo, Hint, Pause, Run, Reset Room | Run → `SYS-004`; Pause → `SYS-009`; Reset Room → `SYS-010` |
| `SYS-004` | PUSHING | Precomputed command timeline plays; no edits | Speed cycle, hold-jump, Pause, Rewind (stops run) | Last command settles → `SYS-005`; early COMPLETE found during final settle → `SYS-005` |
| `SYS-005` | RESULT | Outcome shown; result chip; bodies at final state | Rewind (if not auto), Continue, Pause | COMPLETE → `SYS-006`; INCOMPLETE → chip 1.6 s + auto-rewind 400 ms → `SYS-003` |
| `SYS-006` | WORLD_CHANGE | COMPLETE; landmark transforms (1.8 s vignette, skippable after 0.8 s) | Skip visual; Pause | Done → non-final `SYS-007`; LVL-04-06 → `SYS-011` FINAL_CHOICE |
| `SYS-007` | ROOM_COMPLETE | Vignette done; save record; summary | Continue, Replay Beat, Map | Record + beat → `SYS-008` if needed → `SYS-014` NEXT/MAP |
| `SYS-008` | STORY | Beat queued | Skip after 0.5 s, Continue | Return to caller |
| `SYS-009` | PAUSED | Pause/Back/background/focus loss | Resume, Rewind (if running/result), Clear Program, Reset Room, Hint (BUILD), Settings, Quit to Atlas | Resume → previous state; Reset → `SYS-010` |
| `SYS-010` | ROOM_RESET | Reset confirmation | — | Initial snapshot (program empty, dials authored orientations, bodies at start) → `SYS-003` in ≤1 s total |
| `SYS-011` | FINAL_CHOICE | LVL-04-06 COMPLETE + world-awake done | RESTORE, HOLD, Not yet (defer) | Confirm → `SYS-012` |
| `SYS-012` | EPILOGUE | Choice confirmed | Continue | Epilogue card → `SYS-014` |
| `SYS-013` | ERROR | Board data/asset load error | Retry, Back to Atlas | Retry → `SYS-001`; Atlas → `SYS-014` |
| `SYS-014` | ATLAS/RETURN | Room/chapter done or quit | Atlas/Journal/Menu | Next room → `SYS-001` |

### 3.7 Edge cases and recovery

- **Empty program + Run:** allowed; zero commands; INCOMPLETE with toast "Add a command first"; no result chip penalty timer change (chip 1.6 s then auto-rewind; nothing moved, so rewind is a no-op).
- **Command with no movement:** settles in one micro-step with zero moves; counts as a used command; allowed.
- **Multiple unmet conditions:** diagnostic lists up to two then "+n more"; never blocks user from editing.
- **Rapid input:** 80 ms debounce for slot/direction/dial; 150 ms speed; 250 ms delete/clear/hint; 300 ms Run/confirm/navigation; one buffered edit during a 120 ms arrow drop or dial snap; no double runs.
- **Pause / background / focus loss:** freezes command and micro-step playback instantly (tick index stored); Resume restores exact step; no timers exist to punish; save flushes.
- **Pause during a run:** Rewind in Pause stops the run and restores bodies to start positions, keeping program and dial orientations; Resume continues from the frozen step.
- **Rewind during a run:** manual Rewind in BUILD after a finished run restores bodies and clears result; during PUSHING, Rewind stops the run immediately (after a 120 ms ribbon) and restores start positions.
- **Reset Room:** confirmation in Pause; restores empty program, authored dial orientations and start positions in ≤1 s (goal ≤0.5 s); completed room progress is never undone.
- **Undo during BUILD:** only edit actions; Undo after a run has finished can undo the last edit made before the run (which does not change the bodies until the next Run); Undo cannot rewind the run itself.
- **Low FPS:** command logic is precomputed; playback advances by elapsed time and clamps catch-up at 4 micro-steps per frame to avoid a spiral; outcome unchanged.
- **Device clock changes:** no timers, streaks or daily content; no gameplay effect.
- **App kill/relaunch:** unsolved in-room program/dials/bodies are not saved; the room reopens at its authored start (empty program, initial dials, bodies at start). Completed rooms, landmarks, Journal, companions, settings, consent and final choice persist (`technical-plan.md` §3).
- **Room data/asset failure:** `SYS-013` friendly error with Retry/Back to Atlas; logged as `room_data`/`asset_load`.

---

## 4. Objects `OBJ-001..015`

Physics values column: **N/A — not a physics engine; pure grid/micro-step state rules in §3.3–§3.4** for every object.

| Object ID | Name | Category | First room | Behaviour and states | Physics values | Counter-play | Earning / use / limit | Psych rationale | Animation / sound IDs |
|---|---|---|---|---|---|---|---|---|---|
| `OBJ-001` | Flip | Player avatar / body | LVL-01-01 | Movable 1×1 body; falls/slides with the effective direction (zone snapshot rule); blocked by solids/bridges; breaks barriers on target; occupies switches/core/beacon; never destroyed | N/A — grid rules | Player plans direction and stops; Flip can ride on crates/pods and bridges | Always present; no health, no limit | Competence & agency — the small creature who tips whole worlds (Research: self-determination; Heuristic: feedback loop) | `ANM-OBJ-001/002/003/035`, `ANM-CHAR-001..006`, `SFX-OBJ-008/009/010/027/028`, `SFX-CHAR-001..005` |
| `OBJ-002` | Gravity Crate | Movable body | LVL-01-02 | Movable 1×1 body; falls/slides; can occupy switches, block bodies; rides zones; counts for bridge line-of-sight blocking | N/A — grid rules | Use as switch weight or step; trapped cages can stop it sliding sideways | 0–2 per room in crates list; stays for run; Rewind resets | Autonomy — a heavy tool you move without touching (Heuristic: insight) | `ANM-OBJ-004/005/033`, `SFX-OBJ-019` |
| `OBJ-003` | Rescue Pod | Movable body / objective | LVL-02-03 | Movable 1×1 body; falls/slides like a crate; if it occupies its Dock at end of a command it docks and locks in place (solid, no longer moves); otherwise keeps moving on later commands | N/A — grid rules | Plan its route to its Dock; use zone lifts, slides; docked pods become useful walls | 1–3 per room; must all be docked for COMPLETE | Relatedness/care — small inhabitants to bring safely home (Limited: narrative transportation; Heuristic: ownership) | `ANM-OBJ-006/007/032`, `SFX-OBJ-020/016` |
| `OBJ-004` | Dock Pad | Target marker | LVL-02-03 | Non-blocking cell marker; when its matching Pod occupies it at command end, Pod docks (locks, solid) and pad shows docked state | N/A — grid rules | A pod passing through mid-command does not dock; must rest there when the command settles | 1 per Pod; latches for run; Rewind resets | Completion — visible destination (Heuristic: goal gradient) | `ANM-OBJ-008`, `SFX-OBJ-016` |
| `OBJ-005` | Gravity Switch | Latching receiver | LVL-01-02 | Non-blocking marker; latches ON when any body (Flip, crate, pod, orb) occupies its cell at a micro-step or command end; stays on for the rest of the run; never turns off until Rewind/Reset | N/A — grid rules | Land any body on it; latching means you may move on afterwards | 1–2 per room; latches for run | Competence — a clear cause with a lasting effect (Heuristic: feedback loop) | `ANM-OBJ-009/034`, `SFX-OBJ-015` |
| `OBJ-006` | Axis Gate | Solid barrier / state | LVL-01-02 | Occupies one cell; solid while any linked switch is off; non-solid (open) once all linked switches are latched; recomputed every micro-step from switch state; once all linked switches latch, stays open for the run | N/A — grid rules | Open it with the linked switch(es), then pass Flip/pods through its cell | 1–2 per room; linked switches in gates list | Competence — unlocking the path by understanding the room (Heuristic: insight) | `ANM-OBJ-010`, `SFX-OBJ-014` |
| `OBJ-007` | Fragile Barrier | Breakable solid | LVL-01-03 | Solid cell; when any body's target cell is an unbroken barrier, the barrier breaks instead of the body moving that micro-step; body continues next micro-step; broken for rest of run; Rewind restores | N/A — grid rules | Break it deliberately with a body; can also be a stopper until broken | 0–2 per room\*; breaks once per run | Autonomy — a rule you exploit without punishment (Heuristic: error tolerance) | `ANM-OBJ-011`, `SFX-OBJ-012/013` |
| `OBJ-008` | Tether Orb | Movable body | LVL-01-04 | Movable 1×1 body; falls/slides; pairs share a `link`; two linked orbs aligned in same row/col with a clear gap create an Attractor Bridge | N/A — grid rules | Align them by gravity; cages/walls can hold them; a body between them blocks the bridge | Exactly 2 per link, 1–2 links per room in orbs list | Curiosity — two simple pieces make something new together (Heuristic: insight) | `ANM-OBJ-012`, `SFX-OBJ-017` |
| `OBJ-009` | Attractor Bridge | Derived temporary solid | LVL-01-04 | Cells strictly between two aligned linked orbs when the gap is clear of S, unbroken barriers and bodies; solid for all bodies; vanishes the micro-step the condition fails; not an authored object (derived from `orbs` links) | N/A — grid rules | Catch Flip/pods on it, or block a path with it; keep the gap clear | Derived per micro-step; no authored count | Insight/awe — distance becomes a path (Heuristic: discovery) | `ANM-OBJ-013`, `SFX-OBJ-017/018` |
| `OBJ-010` | Gravity Zone | Rule field | LVL-01-05 | Rectangular region; direction fixed (`U/D/L/R`) or driven by a linked Dial; a body that starts a command inside uses the zone direction for that whole command (zone snapshot rule §3.3) | N/A — grid rules | Enter zones on purpose to get lifted/slid; leave before a command to use the command direction | 1–3 per room in zones list; no limit | Curiosity/competence — local laws of a place (Heuristic: world rule) | `ANM-OBJ-015`, `SFX-OBJ-009/010/011` |
| `OBJ-011` | Axis Dial | Fixed rotatable object | LVL-01-05 | Solid cell obstacle; has initial orientation N/E/S/W; rotatable dials rotate 90° clockwise per Rotate action in BUILD (free, Undoable); sets direction of every zone listing it (`N→U,E→R,S→D,W→L`); non-rotatable dials are fixed | N/A — grid rules | Rotate before Run to aim a zone; leaving a dial untouched is sometimes the answer (LVL-04-06 D1) | 1–2 per room in dials list; reset restores initial | Competence — turning a whole structure with one gesture (Heuristic: mastery) | `ANM-OBJ-014/015`, `ANM-CHAR-004`, `SFX-OBJ-003/011` |
| `OBJ-012` | Goal Beacon | Goal marker | LVL-01-01 | Non-blocking cell marker; Flip must occupy it when a command ends with all other goals met; lights when active on completion | N/A — grid rules | Bring Flip to rest on it at/ before the final command | Exactly 1 per room (rooms with core still require beacon) | Completion — a visible home to reach (Heuristic: goal gradient) | `ANM-OBJ-016/017`, `SFX-OBJ-022` |
| `OBJ-013` | Axis Core | Final receiver | LVL-04-06 | Non-blocking marker; latches active when any body occupies its cell; required as part of COMPLETE in LVL-04-06 | N/A — grid rules | Pass Flip through it during the final lift; latch persists | 1 in LVL-04-06 only (`core` field) | Closure — the heart of the world responds (Limited: narrative transportation) | `ANM-OBJ-018`, `SFX-OBJ-021` |
| `OBJ-014` | World-Change Landmark | Story/world object | LVL-01-01 | Inert non-cell landmark (`WR-01..WR-24`, one per room); transforms on COMPLETE (lantern bridge, kite lift, waterfall, sideways tree, buoy chain, ocean curtain, tilted street, star bridge, Axis Heart variants); persists on Gravity Atlas and in Journal | N/A — grid rules | N/A — narrative reward | 1 per room (`landmarkId` in room data/levels); persists permanently | Ownership/closure — a world that stays changed (Heuristic: ownership; peak-end) | `ANM-OBJ-023..031`, `ANM-VFX-007/009`, `SFX-VFX-006/007` |
| `OBJ-015` | Gravity Program | Player-authored command sequence | LVL-01-01 | Up to 8 ordered slots; each empty or D/U/L/R; edited in BUILD; snapshot at Run; ignored slots after early COMPLETE; not saved across relaunch | N/A — grid rules | Compose, reorder by delete/re-add, clear, undo; Reason about order | 8 slots max; unlimited edits/runs; free | Autonomy/competence — being the author of the fall (Research: autonomy; Heuristic: insight) | `ANM-OBJ-019/020/021/022`, `ANM-UI-019`, `SFX-OBJ-001/002/004/005/007/029/030` |

\* Barrier count per room is 0–2 in launch rooms; the engine rule itself allows any count within the 20×12 board and 60-step cap.

---

## 5. Physics and determinism

**N/A — not a Unity physics game.** No Rigidbody, Collider, Physics2D, force, mass or torque touches puzzle outcomes. Deterministic integer grid/state rules (§3.3–§3.4) replace physics.

- **Determinism plan:** `SimulateProgram(room, dialOri, commands)` is a pure function in `Game.Domain` (no UnityEngine, no RNG, no `DateTime`, no float). It returns the complete settled timeline and outcome, which playback replays. The same function is used by the editor harness, CI and the solver.
- **Body order:** `FLIP` first, then Crates by numeric ID, then Orbs by numeric ID, then Pods by numeric ID. Conflicts keep the lower body in this order.
- **Settled-state detection:** a command settles when a micro-step moves no body and breaks no barrier. **60 micro-step cap** per command is a safety bound; launch rooms settle in ≤ ~14 micro-steps. A cap hit is reported as `turbulence` when the run does not otherwise complete.
- **Stuck / out-of-bounds:** outside the board is solid; no body can leave or be destroyed. There is no unsolvable dead state because Rewind/Run are unlimited; a room always accepts a new program or reset.
- **Low FPS / high speed / resume:** logic is precomputed; playback uses elapsed unscaled time, clamps catch-up to at most 4 micro-steps per frame; pause stores exact command index and micro-step index; resume continues identically. Speed ×1/×2/×4 and hold-jump change display timing only.
- **Max active bodies:** launch rooms have at most 8 bodies (Flip + 3 pods + 2 orbs + 1 crate + 1 spare); the engine allows up to 32 with pooling; no destroy rules (bodies persist except docked pods becoming static solids).
- **Proof tests:** `TC-GP-001` (20 arrangements × 100 runs on two device classes produce identical outcome, commandsUsed, final cells and hash), `TC-GP-006` (conflict/order fixtures), `TC-GP-007` (60-step cap fixture), `TC-GP-014` (speed/skip invariance).

---

## 6. Tutorial and onboarding `TUT-001..015`

Tutorial prompts are **learn-by-doing coach cards** (`SCR-TUT-01`, `ANM-TUT-001..006`, `SFX-TUT-001/002`): a highlight ring on the relevant control/object, a hand or arrow, one short sentence, a Skip chip; non-modal; never blocks Run/Pause. Text is exact and ≤80 characters. Every prompt can be skipped, marks `tutorial_seen[]` on completion or skip, and can be replayed from How to Play. Wrong input gets a gentle nudge (`ANM-TUT-004`) and the prompt stays. First 10 rooms each carry at least one prompt; returning players with `tutorial_seen` never see a prompt automatically again.

| TUT ID | Room | Idea | Exact prompt text (≤80 chars) | Highlight / hand target | Practice moment | Exit criterion |
|---|---|---|---|---|---|---|
| `TUT-001` | LVL-01-01 | Place a command | "Tap a direction to place it in the next program slot." | Direction buttons → slot 1 | Add the first command | First command placed in the program |
| `TUT-002` | LVL-01-01 | Run the program | "Tap Run to start your gravity program." | Run lever | Press Run and watch | First Run pressed |
| `TUT-003` | LVL-01-01 | Fall and settle | "Flip falls the way the command points until something stops him." | Flip + step track | Watch the first command settle | First command completes |
| `TUT-004` | LVL-01-02 | Crate, Switch, Gate | "Crates fall too. Land one on a Switch to open its Gate." | Crate → Switch → Gate | Drop the crate onto the switch | First Switch latched |
| `TUT-005` | LVL-01-03 | Fragile Barrier | "Fragile Barriers break when a body falls into them." | Barrier | Fall through the upper barrier | First Barrier broken |
| `TUT-006` | LVL-01-04 | Tether Orbs & Bridge | "Aligned Tether Orbs form a bridge across the gap between them." | Tether Orbs + gap | Let the orbs align and form the bridge | First Attractor Bridge forms |
| `TUT-007` | LVL-01-05 | Gravity Zone | "A Gravity Zone decides the fall of anyone inside it when a command starts." | Zone rectangle + arrow | Enter the zone, then use a command | First body moved by a zone direction |
| `TUT-008` | LVL-01-05 | Axis Dial | "Tap a Dial, then Rotate, to turn its whole zone's gravity." | Dial + Rotate button | Rotate Dial 1 once | First Dial rotated |
| `TUT-009` | LVL-01-06 | Latch → Gate → Lift | "Light the Switch, pass the Gate, then ride the Zone up." | Switch/Gate/Zone | Complete the room | Room COMPLETE |
| `TUT-010` | LVL-02-01 | Sideways gravity | "Gravity can point left or right too: L slides left, R slides right." | Direction buttons L/R | Place a sideways command | First L or R command placed in this room |
| `TUT-011` | LVL-02-01 | Zone overrides command | "Inside a Zone, every command moves you the Zone's way." | Zone | Let the zone lift Flip | First zone lift |
| `TUT-012` | LVL-02-02 | Latching switches | "Switches stay on once lit, even after the crate falls back." | Switch + crate | Light the switch, drop back | Gate opens |
| `TUT-013` | LVL-02-03 | Pods and Docks | "A Rescue Pod must rest on its Dock Pad when the command ends." | Pod + Dock Pad | Drop the pod onto the dock | First pod docked |
| `TUT-014` | LVL-02-04 | Dial lift + gate | "Rotate the Dial to aim the lift; the crate opens the Gate." | Dial + zone + gate | Rotate the dial once | First Dial rotated |
| `TUT-015` | LVL-02-06 | Multi-body ride | "Pods can ride gravity with Flip; slide them home together." | Pod + Flip | Slide pod and Flip together | Room COMPLETE |

**Characters and tutorial:** Tessa demonstrates `TUT-010..012` visually in the Falling Forest with a kite gesture; Flip demonstrates the rest. The tutorial never uses voice-over and every prompt is captioned on screen.

---

## 7. Hints, undo and assist

- **Hint button:** Hint bulb HUD top-right (`CTRL-10`); opens `SCR-PLAY-05` docked right, non-blocking behind modal; three tiers computed/matched from the validated solver in the current state (current dial orientations + current program):
  - **Tier 1 — idea:** names the relevant rule/insight (never the exact answer).
  - **Tier 2 — plan:** names the dial(s) to turn and the order/role of bodies (no full list).
  - **Tier 3 — exact next action:** the precise next edit (rotate Dial X ×k or set slot n to direction) with a **Show-me** highlight for 2.5 s; if the player already has a partial program, the solver searches first for a solution extending the current state; if none exists it says so honestly and offers Reset program.
- **Hint accuracy:** Tier 3 is generated from the solver (`GAME-SOLVER-01`) and must replay to COMPLETE; `TC-GP-022` / `TC-TUT-004` verify parity. If no solution is found within the 500,000-program cap (should not happen in launch rooms), the system shows the authored Tier 1/2 text only and logs an error.
- **Hints are free, unlimited, never sold, never gated by ads or payment.** No hint is ever required.
- **Auto-assist:** after **120 s** in BUILD with no goal progress and no input that changes state, the Hint bulb pulses once (`ANM-UI-017`); repeats at most once per **5 minutes** per room; any tap/pause stops it. After **3 consecutive incomplete Runs**, a quiet one-line Tier-1 nudge appears above the program strip (dismissible; once per room per 5 min). Auto-assist never blocks input, never shows a purchase prompt and never shames.
- **Undo (`CTRL-09`):** history of ≥256 edit snapshots (slot set/delete, dial rotate, clear); repeat with hold; free; no effect on score (there is none). Disabled during PUSHING/RESULT; Undo cannot rewind a run.
- **Rewind (`CTRL-08`):** free, unlimited; restores bodies to start positions and resets run state (broken barriers, latched switches, docked pods, Core, bridges) while keeping the program and dial orientations; also auto-happens 400 ms after the 1.6 s result chip of any incomplete run.
- **Clear (`CTRL-04`)** clears commands only; **Reset Room** (Pause, confirmed) restores empty program, authored dial orientations and start positions in ≤1 s.
- **Hint content rules:** authored Tiers 1–2 exist for all 24 rooms in `levels.md` §7; Tier 3 comes from solver; hint text names directions and IDs (e.g. "Dial D1", "Slot 3") consistently with on-screen labels.

---

## 8. Failure and recovery

- **No fail state exists (ASM-007).** There is no lose screen, no retry penalty, no health, no timer, no interstitial.
- **Incomplete run flow:** at the end of the program with goals unmet, the result chip shows for **1.6 s** (honest diagnostics per §3.5) and the board **auto-rewinds in 400 ms**, keeping the program and dial orientations so the player edits and runs again. A manual Rewind during the chip starts the rewind immediately; pressing Run again after Rewind is always allowed.
- **Turbulence comfort:** hitting the 60 micro-step cap shows a soft violet chip and a calm wobble sound; the message suggests fewer direction changes; nothing is destroyed or lost.
- **Restart target:** Reset Room (confirmed) returns to BUILD in **≤1 s** (goal ≤0.5 s); room reload from Atlas ≤0.8 s (`technical-plan.md` §5).
- **Near-miss text:** only truthful diagnostics from the engine ("Still to do: dock Pod P1"); no percentages, no "one move short" guesses, no chance-based framing.
- **Quit / Back:** Back closes any popup first, then opens Pause; Quit to Atlas keeps completed rooms and loses only the unsolved in-room program/dials, with the label "Completed rooms are saved. This room starts fresh." No confirmation needed inside BUILD beyond Pause confirmation; **Reset Room** and **Clear** require a 2 s armed confirm or dialog as specified in `screens-and-ui.md`.
- **Recovery after error:** `SYS-013` error dialog with Retry / Back to Atlas; never crashes; logs sanitised `room_data`/`asset_load` error code.

---

## 9. Mechanics `MECH-001..020`

| Mechanic ID | Name | Description and rules | Introduced room | Mastery arc | Psych rationale (need, principle, evidence strength) | UX risk and mitigation |
|---|---|---|---|---|---|---|
| `MECH-001` | Gravity Program | Compose an ordered sequence of up to 8 directions (D/U/L/R) in slots; empty slots ignored; edit, delete, clear, undo; 8-slot limit; snapshot at Run | LVL-01-01 | Add one command → sequence three commands → sequence four with early completion → compose 4-step multi-body programs with dial setups | Autonomy/competence — authoring the fall (Research: autonomy; Heuristic: insight) | Program looks like code → one-tap direction buttons, arrow tiles, auto-advance, 8 large slots, live direction badges on Flip |
| `MECH-002` | Gravity Flip & Run | Press Run; each command applies one gravity direction; bodies fall/slide in micro-steps until settled; Flip tumbles cell by cell; early COMPLETE stops the program | LVL-01-01 | Watch 1 command → predict 2 commands → predict 4 commands → design for early completion at final command | Competence — deterministic cause and effect (Heuristic: feedback loop; Research: self-determination) | Running too slow or too opaque → ×1/×2/×4 speed, hold-jump, step track, per-step ripple and 120 ms cell dash |
| `MECH-003` | Gravity Zones & Zone Snapshot Rule | Body starting a command inside a zone uses the zone direction for that whole command; zones are rectangular and show arrow chevrons; direction fixed or dial-linked | LVL-01-05 | Enter zone once → use zone to lift → use zone to slide pod/gate crate → combine two zones | Curiosity/competence — local law of a place (Heuristic: world rule) | "Zone trap" confusion when leaving zone → snapshot rule explicitly taught (TUT-007, TUT-011) and zone arrow pulses at command start; preview shows Flip's chosen direction badge |
| `MECH-004` | Axis Dials (Environmental Transformation) | Fixed rotatable compass dials; rotate 90° clockwise in BUILD; set direction of linked zones; one dial may control one or more zones/structures | LVL-01-05 | Rotate one dial for a lift → rotate to aim a gate/lift → leave a dial untouched as the solution (LVL-04-06) | Ownership/competence — turning a whole structure's gravity with one gesture (Heuristic: mastery) | Players rotate every dial blindly → hints and linked zone arrows wave when rotated; "leave Dial 1 West" twist taught by hint T1/T2 |
| `MECH-005` | Object Falling & Gravity Crate | Crates are movable bodies that fall/slide, occupy switches, block bodies, ride zones and break barriers; settle with dust | LVL-01-02 | Drop onto a switch → carry through a gate → use as a step → use crate as part of a multi-body timing plan | Autonomy — moving heavy things without touching them (Heuristic: insight) | Crate blocks Flip unexpectedly → 120 ms cell tumble with shadows, clear body silhouettes, Rewind free |
| `MECH-006` | Fragile Barriers | Solid amber lattice cells; break when a body targets them (that micro-step body stays, next continues); broken for run; Rewind restores | LVL-01-03 | Break one in a straight fall → break one sideways → use a barrier as a temporary stopper or route opener | Autonomy — rules as tools, never punishment (Heuristic: error tolerance) | Barrier mistaken for failure → gentle crack/crumble, family-friendly shards, no red, no penalty |
| `MECH-007` | Gravity Switches & Axis Gates | Switches latch ON when any body occupies the cell; gates are solid until every linked switch is latched, then open for the run | LVL-01-02 | Latch a switch with a crate → pass Flip through gate → open gate in same command as movement → gate + lift combo | Competence — visible cause/effect and unlocking (Heuristic: insight) | Gate seems open then blocks → clear orbit bars, glowing link line from switch to gate, latch stays lit |
| `MECH-008` | Rescue Pods & Dock Pads | Pods are movable bodies; a pod that ends a command on its own Dock Pad docks and locks (solid); otherwise keeps moving on later commands | LVL-02-03 | Dock one pod by falling → dock a pod with slide → dock two pods → dock three pods with zones/bridges/Core | Relatedness/ownership — bringing inhabitants safely home (Limited: narrative transportation) | Pod passes through dock mid-command → dock glows only when settled; Dock Pad shows cradle prongs; result chip names undocked pods |
| `MECH-009` | Tether Orbs & Attractor Bridge | Two linked orbs aligned in a row/col with a clear gap of ≥1 cell form a solid bridge on the cells strictly between them; bridges recompute every micro-step; all bodies blocked by bridge cells | LVL-01-04 | Fall orbs to pedestals to catch Flip → hold pod bridge → two pairs (one catches Flip, one catches pod) → caged pair (04-06) | Curiosity/insight — distance becomes a path (Heuristic: discovery) | Players miss the clear-gap condition → braided beam anim plus result hint; orbs shown linked with a shared brass band; gap cells show node dots |
| `MECH-010` | Multi-body Order & Conflicts | Fixed order FLIP, crates, orbs, pods; cell conflicts keep lower body; bodies may move into cells vacated in same micro-step; swaps allowed | LVL-02-06 | Pod follows Flip on a floor → crate + pod + Flip one slide → two pods train → three pods + crate + orbs | Competence — clear fair rules (Heuristic: fairness) | Chaos feeling → bodies move one cell per visible micro-step, never overlap; step track and per-body ripple |
| `MECH-011` | Playback Speed, Step Track & Skip | ×1/×2/×4 speeds; hold 400 ms jumps to final state; step track shows 16 notches with gravity arrow; reduced motion steps statically | LVL-01-01 | Run at ×1 → speed up → skip when sure → slow down to debug a bridge catch | Autonomy/competence — control the pace of diagnosis (Heuristic: flow) | Impatience → speed never changes outcome; skip returns exact final state; result chip names unmet conditions |
| `MECH-012` | Undo, Rewind, Clear & Reset | Undo ≥256 edits; Rewind restores bodies to start keeping program+dials; Clear empties program; Reset Room restores everything to authored start in ≤1 s | LVL-01-01 | Undo one edit → Rewind after incomplete → Clear and rewrite → Reset via Pause | Autonomy — low-stakes experimentation (Research: autonomy; Heuristic: error tolerance) | Players fear losing work → Rewind labelled "Rewind (keeps program)", Clear "Clear commands", Undo covers Clear; auto-rewind keeps program |
| `MECH-013` | Hints & Auto-Assist | 3-tier solver-backed hints; 120 s idle pulse (once/5 min); 3-incomplete-run nudge; free and unlimited | LVL-01-01 | Open hint early → use Tier 2 plan → follow Tier 3 Show-me | Competence — scaffolding without shame (Heuristic: scaffolding; ethics rules 4–5) | Hint dependency → Tier 1 never gives placement; auto pulse never before 120 s; hints never sell anything |
| `MECH-014` | Tutorial Coach | 15 exact prompts, learn-by-doing, highlight ring + hand/arrow, skip chip, wrong-input nudge, replay from How to Play | LVL-01-01 | Complete prompts in first 10 rooms; replay any prompt later | Competence — safe learning (Heuristic: scaffolding) | Prompt overload → one prompt at a time, ≤80 chars, non-modal, skippable, remembered |
| `MECH-015` | World-Change Landmarks | Every COMPLETE permanently settles the room's landmark and Atlas region (asleep→awake); saved and replayable in Journal | LVL-01-01 | Lamp wakes → bridge lights → waterfall flows → ocean flows → city levels → Axis Heart turns | Ownership/closure — permanent consequences (Heuristic: ownership; peak-end) | Transformation skipped/unnoticed → 1.8 s skippable vignette + persistent Atlas change + Journal entry |
| `MECH-016` | Story Beats, Companions & Final Choice | 35 beats; Tessa and Mossback companion cards; The Warden reveal; Final Choice RESTORE/HOLD with two hopeful epilogues | LVL-01-01 / 02-03 / 02-06 / 04-06 | Meet Tessa → free/meet Mossback → hear the Warden → choose | Relatedness, curiosity, closure (Limited/Heuristic: narrative transportation; Heuristic: peak-end) | Story skipped → one-line objective stays on HUD; Journal replays beats and companion cards; Final Choice untimed |
| `MECH-017` | Gravity Atlas (region map) | Four regions, 24 room nodes (locked/ready/current/complete/awake), asleep/awake landmarks, mystery markers, next-room preview | SCR-MENU-02 | Enter rooms in order; watch regions wake | Ownership/progress clarity (Heuristic: goal gradient) | Map confusing → clear node states, bottom card preview, region colours; only next room enterable |
| `MECH-018` | Chain Journal | Archive of discovered beats, friends Tessa/Mossback/Warden, 24 landmarks, and a command/object legend; replay beats | SCR-MENU-03 | Review beats, re-read rules, see awake landmarks | Closure/relatedness (Heuristic: Zeigarnik closure) | Journal too text-heavy → tabs Story/Friends/Landmarks/Legend with medallions and one-line summaries |
| `MECH-019` | Flip as Gravity Vessel | Flip is the player body: tumbles with gravity, snaps direction per zone snapshot, rides pods/crates/bridges, carries the physical beacon goal | LVL-01-01 | Fall to beacon → slide across floors → ride a zone lift → cross bridges → glide a full program to the Core and Beacon | Competence/agency — the tiny creature in a big machine (Limited/Heuristic: narrative transportation) | Flip misread as separate from player input → Flip's ring arrow always shows its chosen direction at command start |
| `MECH-020` | Multi-Stage Program Composition | Chaining commands so that one plan opens a gate, lifts/slides bodies, forms bridges, docks pods, wakes the Core and ends on the Beacon; early completion ignores trailing commands | LVL-01-06 | 3-command plan → 4-command plan + dial → multi-body 4-command with bridge catch and Core | Mastery/closure — composing a small program that makes a whole diorama settle (Heuristic: flow; Research: competence) | Overwhelm in late rooms → one new combination per room, relief rooms, 3-tier hints, step track diagnostics |

---

## 10. Prototype acceptance criteria

- [ ] Core mechanic (write a short gravity program, press Run, watch bodies settle) can be explained simply and played in the prototype (P1: LVL-01-01, LVL-01-04).
- [ ] Player goal (Beacon, switches, pods, Core), rules (zone snapshot, bridge, barriers, docks), feedback (result chip, step track, ripple) and consequence (world settles) are clear.
- [ ] Run / incomplete / rewind / pause / exit paths work; no fail screen exists by design.
- [ ] The one thing that must be fun — a short program making a whole diorama settle — is the thing tested first.
- [ ] Every mechanic has a Psych Rationale and edge cases recorded above.
- [ ] No unsupported genre feature is included only because it is common in the genre (no combat, timers, score, inventory, multiplayer).
- [ ] Prototype gate passes per `references/quality-gates-and-validation.md` (5 target players; outcomes recorded honestly; **currently `HOLD — awaiting prototype test results`, `OQ-013`**).

---

## 11. Acceptance checklist (Mechanics and Interaction module)

- [x] Core loop statement and micro / level / session / long-term layers; daily layer N/A with reason; second-by-second, minute-by-minute and session loops.
- [x] Controls `CTRL-01..14` fully specified with touch, keyboard/mouse, tolerance/debounce, feedback, and edge cases; touch targets and keyboard path recorded.
- [x] Rules: exact win condition, no fail condition (ASM-007), result rule, 60-step cap, tie-break/body order, state machine `SYS-001..014`, edge cases, restart/quit.
- [x] Objects `OBJ-001..015` with behaviour/states, physics N/A reason, counter-play, limits, psych rationale and anim/sound IDs.
- [x] Determinism plan (no Unity physics; pure integer micro-step rules; proof tests).
- [x] Tutorial prompts `TUT-001..015` exact ≤80-char text, highlight target, practice, exit, skip/replay, accessibility variants; first 10 rooms coverage.
- [x] Hints: free 3-tier solver-backed, auto-assist 120 s / 5 min cap, 3-run nudge; Undo ≥256; Rewind/Clear/Reset rules.
- [x] Failure and recovery: no fail state; incomplete diagnostics honest; auto-rewind 1.6 s + 400 ms; restart ≤1 s; no near-miss fabrication.
- [x] Mechanics `MECH-001..020` with description, introduced room, mastery arc, psych rationale with evidence strength and UX risk/mitigation.
- [x] Prototype acceptance criteria listed; all prototype outcomes honestly `HOLD` (not claimed PASS).

**Compliance note:** This file owns the rules, controls, objects, state machine, tutorial text, hints and mechanics. Level data and verified solutions live in `levels.md`; reward timings in `reward-map.md`; screen layouts in `screens-and-ui.md`; prompts/IDs in `art-assets.md` and `animation-audio.md`. No build, test or playtest exists yet; prototype checklist items remain unchecked and Gate 4 is `HOLD`.
