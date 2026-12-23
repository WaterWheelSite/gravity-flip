# Gravity Flip — The World Upside Down

Complete game design and build plan for **Gravity Flip — The World Upside Down**, a 2.5D story-driven gravity-manipulation puzzle adventure about **Flip**, a tiny creature born from a shard of the celestial machine **The Axis**, who writes short gravity programs that tilt whole floating dioramas and uncover why gravity was reversed on purpose.

> *"When the world loses its sense of direction, one little creature must decide which way everything should fall."*

This repository holds the design and production package produced with the WaterWheel gameplay design workflow (`/gameplay`, Standard preset) — **design and build plan documents only; no game code, runtime assets or Unity build artifacts**.

- **Status:** Design package complete at Standard depth in **one-go mode** (2026-12-23): **Gate 1 PASS, Gate 2 PASS, Gate 3 PASS (design), Gate 5 PASS (design)**. Defaults `ASM-001..018` and `OQ-001..012` remain **Open** because no approval questions were asked (`DEC-001`, `DEC-021`). **Build-start gate: `HOLD — awaiting user acceptance and go-ahead for M0`.** **Gate 4 prototype result: `HOLD — awaiting prototype test results`** (`OQ-013`). **Gate 6 release readiness: `HOLD — verification pending`**. No Unity build, test, playtest, profiling, age rating, trademark search or legal sign-off is claimed. The design-time Python rules simulator verified all 24 room solutions and solver parity, which is not a Unity build or playtest.
- **Master document:** [`.docs/gameplan/GAME-DESIGN.md`](.docs/gameplan/GAME-DESIGN.md)
- **Progress, next actions and open items:** [`.docs/gameplan/PROGRESS.md`](.docs/gameplan/PROGRESS.md)
- **Package root:** `.docs/gameplan/`

## What the package contains

- **Profile and routing:** `profile.md` (game profile, separate classification axes, falsifiable Experience Hypothesis, 4-room prototype), `module-activation.md` (18 ACTIVE / 5 NOT APPLICABLE / 0 BLOCKED), `reuse-register.csv` (22 candidates: 18 NEW / 3 REUSE / 1 CONFIGURE).
- **Core play and content:** `mechanics.md` (deterministic 20×12 gravity engine, 8-slot program, zone snapshot rule, micro-steps ≤60, body order, 20 mechanics, 15 objects, 14 controls, 15 tutorial prompts, 3-tier hints, auto-rewind, no fail state), `levels.md` (4 chapters × 6 rooms = 24 rooms, 9 full samples, 15 compact specs, `room-schema/1`, hints for all 24, machine examples in `data/rooms/`), `narrative.md` (Flip, Tessa, Mossback, The Warden; Vael the Sleeping Deep; 35 story beats; 4 mystery hooks; Final Choice **Restore Gravity** / **Hold the Flip** with two hopeful epilogues), `reward-map.md` (5-step colour ladder, 24 reward rows), `ethics-audit.md` (36 rows, all PASS at design, 0 open FIX).
- **Presentation:** `screens-and-ui.md` (19 screens, tokens, 2.5D look, components, UI/MAP inventory, Unity prefab plan), `art-assets.md` (art direction, 4 region worlds, body/object/direction/character contracts, 132 `AST` IDs → 245 image outputs including 17 character sheets), `animation-audio.md` (138 animations = 17 generated character sheets + 121 procedural; 78 SFX base / 126 variant files; 16 music tracks/layers; 7 haptics).
- **Operations, technical and release:** `analytics-privacy.md` (30 consent-gated, default-off, PII-free events), `technical-plan.md` (Unity 6000.3 LTS + URP 2D, pure C# domain shared with headless solver, 19 systems, save v1, budgets, CI, cheats strip), `accessibility-localization.md` (18 measurable rules, English launch), `test-notes.md` (118 test cases, prototype + playtest protocol, honest Gate 4/6 `HOLD` outcomes), `release-legal.md` (policy `POL-001..010`, licences `LIC-001..014`, MVP/cut list, roles, milestones M0–M7, budget assumptions, store copy, 18 s video storyboard, 6 screenshot plan, soft launch, 90-day plan, privacy inventory, IP clearance), `asset-engine.md` (mandatory final prompt pack: 387 generated prompts + 121 procedural rows + 8 source-only rows; coverage PASS — zero missing prompts).
- **Registers:** `requirements.md` (32 design-complete on defaults, 0 Verified), `id-registry.md`, `assumptions.md` (18 Open defaults), `decision-log.md` (21, incl. DEC-021 one-go instruction), `open-questions.md` (OQ-001..012 Open defaults; OQ-013 Open HOLD), `risk-register.md` (14 Open with mitigations), `policy-register.md` (10 checked 2026-12-23), `traceability.csv` (172 rows, all `Specified`).

## Next step

1. **User:** review `GAME-DESIGN.md` and confirm or change the 12 open defaults (`OQ-001..012`); confirming moves `ASM-001..018` to Confirmed and the build-start gate to PASS for M0.
2. **Build team (after go-ahead):** start **M0** — create the Unity 6000.3 LTS + URP 2D project, CI skeleton and `Tools.BoardHarness`, build the 2-day greybox 4-room prototype (`TEMP-ASSET-001..020`: LVL-01-01, 01-04, 01-05, 02-03), then run the **Round 1 5-player playtest** (`.docs/gameplan/test-notes.md` §4) to convert Gate 4 from `HOLD` (`OQ-013`).
3. **Producer/legal:** trademark/similarity search (careful with the common phrase "Gravity Flip"), licence proofs and contractor IP assignments, privacy policy, age ratings and regional legal review; re-check policy URLs on submission day.
4. **Designer:** support M0/M2 with room validation, hint/tutorial tuning and playtest analysis; route any scope change through the Decision Log.
