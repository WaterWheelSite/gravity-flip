# Release, Legal and Production — Gravity Flip — The World Upside Down

Owner of: policy summary, MVP scope/cut list/backlog, definition of done, roles, milestones, budget assumptions, build-start gate, store assets/copy/video/screenshots, soft launch, 90-day plan, privacy/data inventory, age rating, licence register `LIC-001..014`, IP clearance, support and incident handling. Platform policy rows are owned by `registers/policy-register.md` (URLs checked 2026-12-23); risk register by `registers/risk-register.md`; open questions/decisions by their registers.

Evidence labels follow `SKILL.md`. All durations, costs, thresholds and dates below are `ASM` starting values unless stated; verify current platform policy on submission day. **No legal sign-off, trademark search, age rating, store submission, playtest or build exists yet.**

---

## 1. Policy register summary

`registers/policy-register.md` holds the authoritative 10 rows `POL-001..POL-010`, all reachability-checked **2026-12-23 (HTTP 200)**, owner producer/legal reviewer, next review **2027-03-23 and on submission day**:

| POL ID | Platform | Rule | Source | Conservative value used |
|---|---|---|---|---|
| `POL-001` | Google Play | Developer Program Policies | https://play.google/developer-content-policy/ | No ads, no IAP, no personal data; 13+ target; truthful listing; verify current platform policy |
| `POL-002` | Google Play | Target API level requirement | https://developer.android.com/google/play/requirements/target-sdk | Target API required by Google Play at build time; minSdk 26; verify current |
| `POL-003` | Apple App Store | App Review Guidelines | https://developer.apple.com/app-store/review/guidelines/ | Complete age rating + app privacy details; no tracking; no ads/IAP; verify current |
| `POL-004` | Google Play + App Store | Age rating questionnaire (IARC) | https://www.iarc.cc/ | Answer truthfully: no violence, no gore, no ads, no IAP, no UGC, no data sharing/tracking; verify outcome |
| `POL-005` | Google Play | Data safety section | https://support.google.com/googleplay/android-developer/answer/10787469 | Declare optional analytics only (usage data, not linked to user, not shared, encrypted in transit, deletable); none if declined; verify current |
| `POL-006` | Apple App Store | App privacy details | https://developer.apple.com/app-store/app-privacy-details/ | "Data Not Linked to You": optional usage data, not used for tracking; no ATT prompt; verify current |
| `POL-007` | Google Play | Store listing requirements | https://support.google.com/googleplay/android-developer/answer/9866151 | Icon 512×512, feature graphic 1024×500, ≥2 phone screenshots (plan 6 landscape), short/long description limits; verify current |
| `POL-008` | Apple App Store | Product page assets | https://developer.apple.com/app-store/product-page/ | Required screenshot device sizes from release build, 1024×1024 icon, optional preview; verify current |
| `POL-009` | ESRB | Rating categories/descriptors | https://www.esrb.org/ratings-guide/ | Use IARC questionnaire; family-safe descriptors; verify |
| `POL-010` | PEGI | Age rating categories | https://pegi.info/ | IARC PEGI questionnaire; expect PEGI 7/12 (`ASM`); verify outcome |

Desktop distribution at launch is direct download (no fixed storefront, ASM-002); if a storefront/portal is added later, add `POL` rows before submission. Regional privacy laws (GDPR, CCPA/CPRA, COPPA) are flagged for legal review in §5.2; no `POL` row is recorded until legal review confirms the source.

---

## 2. Production plan and scope

### 2.1 MVP scope (launch build)

| Area | MVP content (exact) |
|---|---|
| Story & rooms | 4 chapters (`CHP-01..04`) × 6 rooms = **24 rooms** (`LVL-01-01..04-06`), **4 characters** (`CH-01..04`: Flip, Tessa, Mossback, The Warden; Vael the Sleeper is lore/epilogue art only), **35 story beats** (`STB-001..035`), 4 mystery hooks (`MYS-01..04`), Final Choice (RESTORE GRAVITY / HOLD THE FLIP) with two epilogues (*The World Right Way Up* `STB-034`, *The Quiet Orbit* `STB-035`) |
| Mechanics | 20 mechanics `MECH-001..020`, 15 object types `OBJ-001..015` (Flip, Gravity Crate, Rescue Pod, Dock Pad, Gravity Switch, Axis Gate, Fragile Barrier, Tether Orb, Attractor Bridge, Gravity Zone, Axis Dial, Goal Beacon, Axis Core, World-Change Landmark, Gravity Program), 14 controls `CTRL-01..14`, 15 tutorial prompts `TUT-001..015`, 3-tier free hints + auto-assist, Undo (256), Rewind, Clear, Reset, no fail state, 8-slot gravity program, 60 micro-step cap |
| Screens | **19 screens**: `SCR-BOOT-01`, `SCR-MENU-01..03`, `SCR-SYS-01..06`, `SCR-PLAY-01..08`, `SCR-TUT-01` |
| Art | 132 `AST` IDs → 228 generated visual outputs + 17 character animation sheets = 245 image outputs; 2 OFL fonts (source-only); 6 captured store screenshots (source-only) |
| Animation | 138 `ANM` IDs (17 generated character sheets + 121 procedural) |
| Audio | 16 music tracks/layers `MUS-001..016`; 78 SFX base IDs / 126 variant files; 7 haptic patterns default off |
| Data | 24 validated `room-schema/1` rooms; 2 sample machine-readable files included (`LVL-01-04.json`, `LVL-04-06.json`); 35 beats; English string table |
| Platforms | Android 8.0+ / iOS 15+ landscape touch-first; Windows 10 x64 / macOS 12+ secondary (ASM-002) |
| Business model | Premium one-off; **no ads, no IAP, no live ops, no tracking, no account** (ASM-003) |
| Languages | English only at launch; strings externalised (ASM-013) |
| Accessibility | Shape/glyph/label command and object language + colour-blind-safe palette + high contrast, reduced motion, sound-off complete, captions/story text always, 150 % text, ≥96×96 px targets, keyboard-only desktop path, screen-reader labels, independent toggles, photosensitivity limits |

**Out of MVP (explicit):** voice-over, extra languages, daily puzzle, endless/sandbox mode, achievements, cloud save, leaderboards/social, photo mode, WebGL/web build, gamepad, ads/IAP/live-ops, level editor, console ports, procedural generation, runtime 3D meshes, new mechanics beyond the gravity program, 15 object types and Axis Core. Each is out because it does not serve the validated core or exceeds the small-team Standard scope; any addition requires a DEC and re-review of requirements/tests/budget.

### 2.2 Cut list (in order, if schedule or quality slips)

1. **Haptics** (`HAP-001..007` → toggle hidden) — lowest player value, never sole feedback.
2. **Desktop secondary builds** (ship Android/iOS first) — changes ASM-002 scope, requires DEC.
3. **Ambient richness** (reduce `ANM-AMB-*` motion/particles on all tiers; simplify far/mid layer loops) — keeps readability.
4. **Room count** 24 → 20 (drop 4 Standard rooms, keep all tutorials, companion joins, chapter finales and 9 validated sample rooms) — requires DEC; never drop core teaching/finale rooms or LVL-01-04/04-06 samples.
5. **Character motif variants** (reduce `SFX-CHAR-*` variants) — keeps every base cue.
- **Never cut:** gravity program/Push equivalent Run core, 4 directions, zone snapshot rule, Axis Dials, Crate/Switch/Gate/Barrier, Tether Orb bridge, Rescue Pod/Dock, Axis Core, world-change landmarks, Flip's 17 sheets, Tessa and Mossback companion cards, 4-chapter story arc, Final Choice + two epilogues, accessibility features, consent, save integrity, 9 full samples, ethics compliance.

### 2.3 Post-launch backlog (unscheduled, free updates only)

| Update | Content | New systems | Target window | Go/no-go rule |
|---|---|---|---|---|
| Update 1 — "More Rooms to Flip" | 4 bonus rooms (`LVL-01-07..10`, combinations of existing objects and one zone variant) + 1 extra landmark each | none | ≥ 8 weeks after launch; fixed content, no limited-time window | Go if crash-free ≥ 99.5 %, no open P0/P1, room validation + solver pass |
| Update 2 — "Many Voices" | Localization + accessibility/comfort improvements (languages chosen from requests: e.g., Spanish, French, German, Portuguese, Japanese, Korean) | localization pipeline/RTL plan if needed | after Update 1 feedback review | Go if translations pass in-context QA and no layout regressions |
| Update 3 — "After the Fall" | 1 epilogue vignette room per ending revisiting the Drift (2 narrative rooms using existing objects/zones) | none | ≥ 12 weeks after launch | Go if epilogue completion/satisfaction (Thank You Test) positive and content validates |

No update is paid, timed, streak-gated or randomized; all content ships free to owners; updates never add ads, IAP or pressure.

### 2.4 Definition of done

- **Feature:** requirement(s) linked in traceability; domain tests + UI tests written and passing; accessibility/reduced-motion/sound-off checked; analytics event (if any) wired; no open P0/P1; reviewed by one peer; documented in owning section.
- **Room:** passes `GAME-BOARD-01` schema/geometry validation; solver finds a solution within 500,000 simulated programs; `intendedSolution` replays; shortest solver program equals authored intended; 3 hint tiers match solver; beat mapped; line lengths ≤120 chars ×2; 2 human play checks; measured time within 0.6–1.6× target in playtest; reduced-motion/sound-off pass.
- **Screen:** every state/edge/back/rapid-tap/focus-loss rule implemented; all 7 layout cases ×100/150 % pass; contrast/colour-blind check pass; ANM/SFX/ANL IDs resolve; screen-reader labels verified.
- **Asset:** matches its register row + acceptance check + prompt; 2× review at game size; no `TEMP-ASSET`; licence recorded; atlas within budget; flash check if VFX.
- **Build:** signed artifact; CI green (board-validate, tests, asset audit, size); smoke list passes on device matrix; release notes; rollback/kill switch ready; no cheat symbols; no PII in logs.

### 2.5 Roles and responsibilities (RACI-style; small team)

| Role | Headcount (`ASM`) | Key deliverables | Decision authority |
|---|---|---|---|
| Designer / product owner | 1 | profile, mechanics, levels, narrative, reward/ethics, balancing, hints/tutorial text | Final call on design scope, cut list, content sign-off (with producer) |
| Unity developer | 1 | technical plan implementation, domain/micro-step engine/solver, save, UI systems, build/CI, profiling | Final call on technical implementation; owns release build |
| Artist / UI designer | 1–2 | art direction, `AST-*` assets, 17 animation sheets, UI components/screens, store art | Final call on visual craft within art direction/tokens |
| Audio designer (contract) | 1 | 16 music tracks/layers, 126 SFX files, mix/loudness pass | Final call on sound design within audio direction |
| QA / playtest lead | 1 (can be shared with designer early) | test plan, device runs, playtest moderation, bug tracking, gate evidence | Owns defect severity; signs off test evidence |
| Producer / business owner | 1 (may be founder) | schedule, budget, platform accounts, store listings, soft launch, policy register | Final call on go/no-go, launch, budget |
| Legal / privacy reviewer (contract) | as needed | privacy policy review, trademark/similarity search, contractor IP assignments, age-rating review, terms/support | Final legal/privacy sign-off; can veto launch |

**RACI summary:** design decisions R/A = designer (C = developer, artist, QA; I = producer/legal); technical R/A = developer (C = QA/designer); art R/A = artist (C = designer/developer); audio R = audio designer, A = designer; QA R = QA lead, A = producer; policy/store/legal R = producer, A = legal reviewer. Escalation: producer → legal for compliance, designer for design conflicts.

### 2.6 Milestones (all durations `ASM`)

| Milestone | Duration | Deliverables | Exit criteria | Dependencies |
|---|---|---|---|---|
| **M0 — Prototype** | 2 days build + 3–5 days playtest | Unity 6000.3 LTS + URP 2D project, domain harness skeleton, greybox P1/P2 (`TEMP-ASSET-001..020`: LVL-01-01, 01-04, 01-05, 02-03), Round 1 (5 players) per `test-notes.md` §4 | Prototype pass thresholds met (or fix + retest); Gate 4 outcome recorded in OQ-013 | Design baseline complete (this package); studio Unity project; 5 participants consented |
| **M1 — Design baseline sign-off** | 1 day | Package review; assumptions/OQs resolved or explicitly accepted; build-start gate checklist | User/stakeholders sign off `GAME-DESIGN.md`; P0/P1 design gaps = 0; build-start gate PASS | M0 results (or design baseline approval before M0 if sequential) |
| **M2 — Vertical slice** | 2 weeks | Full domain/micro-step engine/solver, save/progress, input, UI shell + 19 screens skeleton, final-look Chapter 1 (6 rooms + art/audio), source control/CI/board-validate, Program strip + Run + Rewind + Speed + Journal + Settings | Ch1 playable end-to-end on target devices; all Ch1 rooms solver-valid; budget check on low-end; Round 2 early feedback | M1; tools/pipeline configured; artist/audio production started |
| **M3 — Content production** | 6 weeks | All 24 rooms authored/validated, Ch2–4 art/audio, all 138 animations, 126 SFX files, 16 music tracks, all 19 screens final, story beats/hints/tutorials, store art, accessibility passes | All 24 rooms pass validator + solver; content-complete asset register; 118 test cases mostly automated/passing; accessibility tests pass | M2; asset pipeline stable; audio/music delivered in batches |
| **M4 — Beta + Round 2** | 2 weeks | Feature/device complete beta, Round 2 (5–8 + 2 accessibility/low-skill testers), full test pass on device matrix, profiling/soak, ethics/legal re-audit | 0 open P0/P1; budgets met; Round 2 findings resolved or accepted with DEC; Gate 4/6 evidence updated | M3; devices; participants consented |
| **M5 — Soft launch** | 2–4 weeks | Closed testing 20–50 testers (Android) + TestFlight; KPI dashboards; store listings prepared; privacy policy live | Soft-launch gates Proceed (or Tune then Proceed); crash-free ≥99.5 %, save failures ≤0.5 %; support ready | M4; store accounts; privacy policy URL; support email |
| **M6 — Launch** | 1 week prep | Signed release builds, store assets/screenshots from release build, age ratings, staged rollout, press kit, launch checklist | All P0/P1 closed; legal/trademark sign-off; policy re-check on submission day; rollout plan approved | M5 Proceed; legal sign-off |
| **M7 — Post-launch 90 days** | 90 days | Monitoring/hotfixes, tuning, Update 1–3 backlog decisions, review responses, 90-day report | Stability/satisfaction targets hold; updates gated per §3.4 | M6 launch |

**Total to launch:** design baseline complete (this package) → M0–M4 ≈ **14–18 weeks** (ASM-014) + soft launch 2–4 weeks + M6 prep; no launch date is committed.

### 2.7 Budget/cost assumptions (`ASM`; verify with vendors/contractors)

| Item | Assumption | Estimated cost band (USD, ASM) | Notes |
|---|---|---|---|
| Designer / producer time | 1 person × 18 weeks | internal / opportunity cost | Founder time possibly |
| Unity developer | 1 person × 18 weeks | largest cash cost if contracted | Domain, micro-step engine, solver, tools, UI, build/CI |
| Artist / UI (1–2) | 16 weeks art + UI | medium-large cash cost | 245 image outputs + store art; prompts reduce generation cost but review/cleanup needed |
| Audio (contract) | 16 music + 126 SFX + mix pass | medium | Original composition/recording; no library licences |
| Fonts | Fredoka + Nunito Sans | $0 (OFL 1.1) | Verify licence files; attribution in credits |
| Tools & infra | Unity Personal/Pro seat requirement per revenue (verify), Git LFS, CI minutes, cloud build optional | low | Unity licensing thresholds apply |
| QA devices | low/mid/high Android, iPhone, Windows, macOS | low-medium one-off | Use existing devices where possible |
| Store fees | Google Play $25 one-time; Apple Developer $99/year (verify current) | low | `ASM` |
| Soft-launch UA | optional closed testing recruitment (community/organic) | $0–low | No paid UA assumed at launch; no ads |
| Legal/privacy | privacy policy review, trademark search, contractor IP assignments | low-medium | Required before submission |
| Contingency | 15 % of cash costs | — | Scope cut list is the first lever |

No revenue, sales, retention or ROI projections are made or guaranteed (`references/ethics.md` rule 15).

### 2.8 Build-start gate

- Design baseline complete at Standard level (this package): 32 requirements, 118 planned tests, 24 room specs with all intended solutions and shortest solver programs verified by the design-time simulator, ethics audit 36/36 PASS at design, 3-tier hints for 24 rooms, asset-engine coverage expected PASS (verify), traceability complete.
- Assumptions `ASM-001..018` are recorded as **Open / defaults** (not user-confirmed) because the user asked to proceed without approval questions (**DEC-001**, one-go instruction). `OQ-001..012` remain Open as design defaults accepted for planning; `OQ-013` (prototype) is HOLD.
- P0/P1 design gaps: 0 open at design; Gate 4 (prototype test) and Gate 6 (release readiness) are `HOLD`.
- **Current status:** **design and implementing plan generated; no build started; build-start gate is `HOLD — awaiting user acceptance of the design baseline and explicit go-ahead for M0`.** Any scope change goes to `registers/decision-log.md` and re-runs affected requirements/tests.

---

## 3. Store and launch assets

Verify current platform requirements on submission day (`POL-007/008`). All store copy is truthful, makes no retention/revenue/addiction guarantees, and matches gameplay.

| Platform | App icon | Feature/cover image | Screenshots | Video | Short/long description | Keywords/category | Age rating | Submission notes |
|---|---|---|---|---|---|---|---|---|
| Google Play (Android) | 512×512 PNG (`AST-STORE-001` exported) | 1024×500 PNG (`AST-STORE-002` exported) | 6 phone landscape screenshots `AST-STORE-011..016` captured from release build (1920×1080 → store-required sizes); 7" tablet optional later | 18 s preview video 1920×1080 MP4 (`AST-STORE-005` thumbnail) optional | Short ≤80 chars; long ≤4000 chars; What's New template | Puzzle (primary), Adventure; keywords in §3.1 | IARC questionnaire (`POL-004/009/010`); expect Teen/12+ equivalent; verify outcome | Data safety (`POL-005`): optional analytics, no ads, no IAP, no personal data; content rating; target API (`POL-002`); listing assets (`POL-007`) |
| Apple App Store (iOS) | 1024×1024 PNG (`AST-STORE-001`) | App Store uses icon + screenshots; key art `AST-STORE-003` for press | 6 screenshots in currently required iPhone landscape sizes captured from release build (same compositions `AST-STORE-011..016`, exported per required size) + iPad only if iPad support declared at submission (verify current requirements `POL-008`) | App preview optional 18 s (same storyboard) | Short ≤80 chars; long ≤4000 chars | Games > Puzzle, Adventure | IARC/Apple age rating (`POL-004/009/010`); expect 12+/Teen-equivalent; verify | App privacy (`POL-006`): Data Not Linked to You usage optional, no tracking, no ATT; review guidelines (`POL-003`); export compliance (no encryption beyond OS) |
| Windows / macOS (direct) | `AST-STORE-001` icon .ico/.icns from source | `AST-STORE-002/003` press/landing | 6 screenshots `AST-STORE-011..016` | 18 s preview on landing page | Landing copy from §3.1 | — | Use IARC self-rating if selling via store later; direct build ships ESRB/PEGI info from IARC outcome | Direct download page, checksums, support email; notarisation for macOS if distributed outside App Store; no storefront fixed yet (add `POL` rows if chosen) |

**Complete asset list:** `AST-STORE-001` app icon 1024×1024 PNG opaque; `AST-STORE-002` feature graphic 1024×500 PNG; `AST-STORE-003` key art 1920×1080 PNG; `AST-STORE-004` press logo 1600×500 PNG transparent; `AST-STORE-005` preview thumbnail 1280×720 PNG; `AST-STORE-011..016` six screenshots captured from release build (source-only), exported per platform required sizes; preview video `store_video_preview_18s.mp4` 1920×1080 30 fps H.264 (script + storyboard in §3.3); privacy policy HTML page; support email; store copy in `Strings/store/en.json` (English only at launch). Owner: artist/UI + producer; locale variants N/A at launch.

### 3.1 Store copy and metadata (English)

- **Title:** Gravity Flip — The World Upside Down (store listing title shortened to **Gravity Flip** where platform limits require; verify limits `POL-007/008`).
- **Short description (64 chars):** "Flip gravity. Shape the fall. A 2.5D celestial puzzle adventure." (≤80).
- **Long description (≈1,950 chars):**

> In the Drift, a colossal celestial machine called **The Axis** keeps every floating island, hanging village and sky-borne sea in its place. One night it turns the wrong way — and **Flip**, a tiny gravity-sensitive creature with a glowing gyroscope ring, wakes up as a living shard of the machine.
>
> **Write a tiny gravity program. Watch a whole world tilt.**
> Set up to eight gravity commands — Down, Up, Left, Right — rotate ancient Axis Dials and press the brass Run lever. Flip, crates, rescue pods and paired Tether Orbs fall, slide, roll and settle exactly as your program says. Line up two Tether Orbs to pull a glowing bridge out of thin air. Drop a crate onto a switch to open a gate. Break a glass barrier. Ride a gravity zone sideways or straight up. Thread a rescue pod past hazards onto its dock — then bring Flip to the beacon. Every room has a shortest clean solution, unlimited retries, free three-tier hints and no timers or fail states.
>
> **Four civilizations, four different "downs".** Climb through the **Upside-Down Village** hanging from a floating island, the **Falling Forest** where trees grow sideways and waterfalls leap into the clouds, the **Hanging Ocean** floating above a harbour, and the **Broken City** where towers tilt at every angle around the Axis Heart. Every solved room permanently wakes its landmark: lanterns light, kites fly, water climbs, the sea curtain flows, streets level and the city turns again.
>
> **A twist worth falling for.** Gravity wasn't broken by accident. **The Warden** reversed the Axis to keep **Vael**, a gentle skywhale, asleep beneath the world. At the Axis Heart, you choose: **restore gravity and let Vael wake**, or **hold the world upside down in balance**. Two hopeful endings — no wrong answer.
>
> 24 handcrafted rooms · 4 chapters · 4 gravity directions · 15 object types · free 3-tier hints · unlimited Undo and Rewind · no timers · no fail states · 13+ · single-player offline · no ads · no in-app purchases.

- **Feature bullets:** 24 handcrafted side-view dioramas across 4 story chapters; write an 8-command gravity program and run it; rotate Axis Dials to turn the gravity of whole zones; crates, switches, gates, fragile barriers, Tether Orb bridges, Rescue Pods and Docks; a world that permanently changes as regions wake; a gentle Final Choice with two hopeful endings; free 3-tier solver-backed hints, unlimited Undo and Rewind, no timers and no fail states; 2.5D celestial storybook art, original score, reduced-motion, high-contrast, colour-blind-safe and complete sound-off modes; premium one-off — no ads, no in-app purchases, no tracking, no account.
- **Keywords (metadata field):** gravity puzzle, gravity flip, chain reaction, logic puzzle, story puzzle, celestial, floating islands, clockwork, puzzle adventure, cozy puzzle, 2.5D, single player, offline. No competitor names, no "best/#1", no unverified or irrelevant terms, no guaranteed claims.
- **Category:** Games > Puzzle (primary), Adventure (secondary where allowed).
- **What's New template:** "The Drift is still turning — thank you for playing! This update: [plain list of fixes/improvements]. Your settled rooms and Journal are saved as before."
- **Competitor differentiation (marketplace position, no disparagement):** it is not a one-button gravity flipper or a physics sandbox; players write a short deterministic gravity program, rotate dials to change entire structure zones, and watch a multi-body diorama settle exactly — and every solved room permanently changes its landmark and story.
- **Trademark/similarity note:** "Gravity Flip" is a working title; a trademark and store-similarity search is required before submission (`RSK-013`, §5.5). If the search finds a close mark in relevant classes, rename (slug/title) with a DEC and update art/copy.

### 3.2 Screenshot plan (6 real-gameplay captures, no misleading mock-ups)

| Order | Source | Scene / crop | Caption (`store.screenshot.N`) | Feature proved |
|---|---|---|---|---|
| 1 | `AST-STORE-011` | LVL-01-01 First Tumble: program strip shows D-R-D; Flip tumbling onto the beacon as the lantern lights | "Write a tiny gravity program. Press Run. Watch it fall." | Core Program strip + Run + tumble + beacon |
| 2 | `AST-STORE-012` | LVL-01-04 A Bridge of Pull: two Tether Orbs aligned on pedestals, glowing Attractor Bridge holding Flip above the beacon | "Line up the orbs. Pull a bridge out of thin air." | Tether Orb + Attractor Bridge |
| 3 | `AST-STORE-013` | LVL-01-05 The Kite-Rigger's Lift: rotated Dial D1, zone arrow chevrons pointing Up, Flip rising in the zone | "Turn one dial. Tilt a whole structure." | Axis Dial + Gravity Zone + zone snapshot rule |
| 4 | `AST-STORE-014` | LVL-02-06 The Living Chain: sideways forest, upward waterfall flowing, a Rescue Pod docked and Flip on the beacon | "Bring the pods home. Wake a sideways forest." | Pods/Docks + Falling Forest + world change |
| 5 | `AST-STORE-015` | LVL-03-06 The Hanging Ocean: floating ocean overhead, both pods docked, Flip caught on the orb bridge | "An ocean that floats. A bridge that forms. A world that changes." | Hanging Ocean + multi-object planning |
| 6 | `AST-STORE-016` | LVL-04-06 The Axis Heart: Axis Core glowing, three pods docked, Final Choice cards waiting beyond the Axis ring | "Reach the Axis Heart. Decide which way the world falls." | Finale, Axis Core + Final Choice hook, no ending spoiler |

Captured at 1920×1080 from the release build (device/simulator), no added UI not present in gameplay, no fake rewards/ratings; crops only scale to store-required sizes.

### 3.3 Preview video storyboard — 18 s (1920×1080, 30 fps, H.264; no VO, music + captions)

| Time | Visual | On-screen text | Audio / music | Purpose |
|---|---|---|---|---|
| 0:00–0:03 | Flip wakes on a rope bridge beneath a floating island; lanterns hang below, a colossal golden axis ring turns dimly in the distance | "When the world loses its direction…" | `MUS-001` gentle music-box motif | Hook in first 3 s |
| 0:03–0:07 | Program strip fills with D-R-D; Run lever pulled; Flip tumbles cell by cell through a tiny diorama to the beacon and lanterns light | "…write a tiny gravity program." | `SFX-OBJ-007/009/008`, `SFX-OBJ-022`, `MUS-004` melody enters | Core program + Run + readability |
| 0:07–0:11 | LVL-01-04: two Tether Orbs fall and align, a braided bridge forms, Flip lands on it; LVL-01-05: dial turns, zone arrows rotate Up, Flip rises | "Turn a dial. Form a bridge. Lift a whole zone." | `SFX-OBJ-017`, `SFX-OBJ-011`, `SFX-VFX-002/003` | Zone/tether depth and world tilting |
| 0:11–0:14 | Falling Forest sideways trees and upward waterfall; pods drop onto docks; Tessa's kite loops; Mossback hops into view | "Every room wakes something." | `MUS-006`, `SFX-CHAR-007/011`, `SFX-VFX-006` | Regions, pods, companions |
| 0:14–0:16 | Quick tour: Hanging Ocean curtain flows, Broken City streets level around the Axis ring, then Axis Core glowing with three docks done | "Four civilizations. Four different downs." | `MUS-008/010`, `SFX-VFX-004` | Progression and scale |
| 0:16–0:18 | Axis Heart turning with golden-cyan ribbons; the two Final Choice cards appear equal; title logo + "Out now" | "Gravity Flip — The World Upside Down" / "No ads · No in-app purchases" | `MUS-015` resolve | Identity, premium reassurance, call to action |

### 3.4 Soft launch and launch/update checklist

- **Soft launch:** 2–4 weeks closed testing (Google Play closed track 20–50 testers) + TestFlight (up to 50 external testers) in English-speaking markets (e.g., Canada, Australia, New Zealand, Ireland/Philippines — `ASM`, choose with store availability), no paid UA. Sample threshold: ≥ 20 testers completing ≥ 3 rooms or 2 weeks, whichever is longer (`ASM`). Metrics: tutorial completion, per-room completion/time/runs/hints/rewinds, unmet-condition mix, dial/bridge room runs, companion reach, story skip, crash-free, save failures, session length, optional Thank-You question, review sentiment, D1/D7 informational. **Decision gates (`ASM`):** **Proceed** = crash-free ≥99.5 %, save failures ≤0.5 %, first-room completion ≥90 %, no room below target −15 pts without a fix, fairness/Thank-You feedback positive, 0 open P0/P1; **Tune** = 1–2 KPI misses with clear design fixes (extend soft launch up to 2 weeks); **Fix** = P0/P1, crash-free <99 %, save failure >1 % or privacy/consent violation (halt, fix, re-test); **Stop** = concept/ethics failure (e.g., sustained <70 % first-room completion after fixes or harmful feedback) → return to design with evidence. Every gate decision recorded as a DEC.
- **Launch checklist:** all store assets in required formats/sizes; privacy policy URL live; support email active; IARC ratings complete; data safety/app privacy submitted; store copy accurate and compliant with rule 15; screenshots/video captured from release build; soft-launch metrics and gates documented; staged rollout configured (Android 10 %→50 %→100 % with halt criteria; iOS phased release); rollback/kill switches verified; press kit folder ready; review-response templates prepared; update process documented.
- **Update checklist:** new content validated (rooms/harness), tests pass, versionCode/build incremented, What's New truthful, save compatibility verified, store review notes updated, staged rollout, post-update metric review (crash-free, save, room funnel), rollback plan (`content.roomPack=stable` + previous binary).
- **90-day post-launch plan (rollback/kill switches on every change):**
  - **Weeks 1–2 — Monitor & hotfix:** daily crash-free/save/consent-before-consent checks; respond to reviews within 3 business days (`ASM`); hotfix P0/P1 only; no design changes under pressure.
  - **Weeks 3–4 — Tune from evidence:** review per-room funnel/time/hint data; fix 1–2 weakest rooms (data-only where possible; solver re-validation + regression tests); monitor guardrails; rollback if a change degrades crash-free/completion.
  - **Weeks 5–8 — Update 1 "More Rooms to Flip"** (if go): add 4 bonus rooms validated by harness + tests, staged rollout 10→100 %, post-change metric review, rollback via data bundle if needed.
  - **Weeks 9–12 — Update 2/3 preparation + 90-day review:** localization/a11y improvements and/or epilogue vignette if gates met; Thank-You/satisfaction review; 90-day report (stability, completion, satisfaction, support themes, decision on remaining backlog); no pressure mechanics added regardless of metrics; review response cadence continues; seasonal events N/A (none planned; if ever added, long windows, no fake urgency/guilt/paid-only progress).

---

## 4. Age rating and content descriptors

- **Target audience:** 13+ teen/adult puzzle-adventure players (ASM-004; OQ-008); family-safe content suitable for ages 7+ visually, but marketed to 13+ because of reading level, spatial puzzle abstraction and a gentle existential premise (a world intentionally turned upside down to keep an ancient creature asleep).
- **Content descriptors (expected; final via IARC questionnaire `POL-004/009/010`):** no violence, no blood/gore, no sexual content, no profanity, no drugs/alcohol/tobacco, no gambling/simulated gambling, no scary/horror imagery, no user-generated content, no chat/social, no ads, no in-app purchases, no data tracking/sharing. Mild thematic elements: a world with no right way up, a friendly Warden's difficult choice, and a gentle Final Choice between two hopeful futures. Fragile Barriers crumble into soft rounded shards; turbulence is a gentle wobble; Vael is a peaceful sky-whale, never a monster.
- **Expected ratings (`ASM`):** ESRB E10+ or Teen; PEGI 7 or 12; IARC generic 7+/12+ — **verify outcome**. If OQ-008 selects a younger band, re-check marketing, analytics minimization and guardian messaging with legal review (COPPA/GDPR-K).
- **Age-gate / parent gate:** N/A — no purchases, ads, external purchase links, social features, UGC or data sharing; privacy-policy link opens system browser from Settings/Privacy only. No account or age input required.

---

## 5. Legal, privacy and compliance

### 5.1 Ethics / policy summary

Ethics Audit `ethics-audit.md`: **36/36 rows PASS at design, 0 open FIX**; Thank You Test answered yes by design and to be confirmed in playtests. No open P0/P1 design defects. Compliance sign-off owner: producer (process) + legal/privacy reviewer (legal); not yet signed (HOLD). Privacy/consent rules are owned by `analytics-privacy.md` and `references/ethics.md` rule 14.

### 5.2 Privacy policy and data inventory

| Data item | Purpose | Required? | Legal basis (`ASM`; legal to confirm) | Collected from | Shared with | Retention | Deletion method | Consent category | Child rule |
|---|---|---|---|---|---|---|---|---|---|
| `install_id` (random UUID v4) | Distinguish installs for anonymous funnels/dedupe; not derived from hardware | Optional (analytics) | Consent | Device (generated locally) | None (no third-party SDK; abstract first-party collector) | 13 months (`ASM`) | Withdraw clears queue; delete request via support email using install_id | Analytics | Not collected for under-13; not used for tracking/ads |
| `session_id` (random UUID per launch) | Group events into sessions, compute session length/end reason | Optional (analytics) | Consent | Device | None | 13 months | Same as above | Analytics | Same |
| Usage events `ANL-001..030` (room progress, runs/rewinds/clears/hints counts, command/dial counts, settings categories, consent state, enum error codes) | Improve clarity, difficulty curve, zone/tether comprehension, hints, stability; validate fun | Optional (analytics) | Consent | Device gameplay | None | 13 months raw; aggregates retained | Queue purged on withdrawal; delete request | Analytics / Technical | No free text, no PII, no precise/coarse location, no ad ID |
| Local save `save.json` (progress, journal, companions, settings, consent, final choice) | Keep the player's progress and settings on device | Yes (game function) | Contract / legitimate interest for local-only function (no transfer) | Device | None (not transmitted) | Until uninstall or reset progress | "Reset progress" in Settings; uninstall deletes | None (local only) | Same |
| Consent state (`analytics` boolean, timestamps) | Respect choice, never collect before consent | Yes | Legal obligation / consent management | Device | None | Until changed/uninstall | Stored locally; withdrawal updates | Consent | Same |
| Sanitised error diagnostics (`error_code`, screen context, app version, platform) | Fix crashes/save/data bugs | Optional (analytics) | Consent | Device | None | 13 months | Queue purge / delete request | Technical | No stack traces/PII |
| Support email (when a player emails) | Respond to support/privacy requests | Only if player initiates | Consent/legitimate interest (support) | Player email client | Support inbox only | 12 months after resolution (`ASM`) | Delete on request | N/A (off-platform) | Guardian consent for minors |

**Explicitly NOT collected:** name, email (unless the player emails support), account, phone number, contacts, precise or coarse location, advertising ID, IMEI/device serial, photos, microphone, camera, biometrics, free-text/UGC, browsing history, purchase history (no purchases exist). No advertising or tracking SDKs; no data sold or shared with third parties; no cross-app tracking; no ATT prompt required.

**Privacy policy outline (live URL required before soft launch):** (1) Who we are and contact; (2) What we collect (table above) and what we never collect; (3) Why (game function vs optional analytics) and legal bases; (4) Consent — default off, how to accept/decline/withdraw in Settings, equal ease, no gameplay penalty; (5) Storage and retention; (6) Sharing — none with third parties/advertisers; service providers listed if any at implementation; (7) Children — not directed to under 13; no knowing collection; (8) Your rights (access, deletion, portability, objection, complaint to supervisory authority), how to exercise via support email; (9) International transfers (self-hosted/region chosen at implementation; safeguards noted); (10) Security (encryption in transit, access controls, no PII in logs); (11) Changes to policy and effective date; (12) Third parties/links (none in game besides OS browser opening the policy); (13) Do Not Track / Global Privacy Control signals respected as no tracking exists.

**Consent flow summary:** default off; first ask only after first Room Complete; optional card with equal "Save choice"/"Not now"; reopen from Settings → Privacy & Consent; withdrawal clears queue; rejecting blocks nothing; consent state persists locally. Details in `screens-and-ui.md` `SCR-SYS-03` and `analytics-privacy.md`.

**Regional requirements flagged for legal review (not legal advice):** GDPR (EU/UK — consent, rights, DPA/transfer mechanism, controller identity); ePrivacy (local storage/analytics consent); CCPA/CPRA (California — sale/share = none, opt-out not required if no sale/share, disclosure); COPPA (US under-13 — not directed; no actual knowledge; if audience changes to include under-13, parental consent and data minimization required); other US state privacy laws; LGPD (Brazil) / PIPL (China) / APPI (Japan) if distributed there; Google Play Data Safety (`POL-005`), Apple App Privacy (`POL-006`), IARC (`POL-004`). Legal reviewer records findings before soft launch.

### 5.3 Ad and IAP disclosures

**Gravity Flip contains no ads, no in-app purchases, no loot boxes, no randomized paid items, no subscriptions, no tracking and no account.** Price is a one-time store purchase (price tier set by producer; store controls price/refunds). There are no purchase prompts, no shop, no restore flow, no refunds path inside the game; store refund/support flows handle purchases. Age-rating questionnaires must state none. If OQ-002/ASM-003 changes the business model, this section, the ethics audit, module activation and policy register must be redone before design/build continues.

### 5.4 Licence register `LIC-001..LIC-014`

| ID | Asset / Package | Author / Source | Type | Licence | Commercial use? | Attribution? | Modification? | Proof / link | Verification date |
|---|---|---|---|---|---|---|---|---|---|
| `LIC-001` | Fredoka font (`AST-FONT-001`) | Milena Brandão & Hafontia | Font | SIL Open Font License 1.1 | Yes | Yes (OFL notice in credits; reserved font names respected) | Allowed under OFL (renamed if modified per OFL) | https://openfontlicense.org / font release files — verify at download | Pending download (HOLD) |
| `LIC-002` | Nunito Sans font (`AST-FONT-002`) | Vernon Adams, Cyreal, Jacques Le Bailly | Font | SIL Open Font License 1.1 | Yes | Yes (OFL notice in credits) | Allowed under OFL | https://openfontlicense.org / font release files — verify at download | Pending download (HOLD) |
| `LIC-003` | Unity 6000.3 LTS Editor & runtime | Unity Technologies | Engine/tool | Unity Terms of Service + Unity Companion License for runtime redistribution (verify current terms/plan) | Yes under Unity licence/seat plan | Per Unity terms | Not applicable | https://unity.com/legal — verify at project start | Pending (HOLD) |
| `LIC-004` | URP 2D Renderer package | Unity Technologies | Code package | Unity Companion License | Yes within Unity project | No separate | As allowed | Package `com.unity.render-pipelines.universal` LICENSE | Pending at package install |
| `LIC-005` | Input System 1.x | Unity Technologies | Code package | Unity Companion License | Yes within Unity project | No separate | As allowed | Package `com.unity.inputsystem` LICENSE | Pending |
| `LIC-006` | TextMeshPro | Unity Technologies | Code package | Unity Companion License | Yes within Unity project | No separate | As allowed | Package LICENSE | Pending |
| `LIC-007` | Addressables 2.x (if used) | Unity Technologies | Code package | Unity Companion License | Yes within Unity project | No separate | As allowed | Package LICENSE | Pending |
| `LIC-008` | Unity Test Framework | Unity Technologies | Code package (test only) | Unity Companion License | Yes (test code not shipped in player) | No separate | As allowed | Package LICENSE | Pending |
| `LIC-009` | Original music & sound effects (`MUS-001..016`, 78 SFX base/126 files) | Commissioned/produced for WaterWheel (`ASM`) | Audio | Work-for-hire/original ownership assignment required | Yes | Credits (composer/audio designer) | Project-owned | Contractor agreement + stems/session files retained | Pending assignment (HOLD) |
| `LIC-010` | Original art, animation sheets, store art (132 AST IDs / 245 image outputs incl. 17 sheets) | Commissioned/created for WaterWheel (`ASM`) | Art/animation | Original ownership assignment required; AI-assisted outputs reviewed for IP similarity | Yes | Credits (artists) | Project-owned | Source files + agreements; no third-party stock | Pending assignment (HOLD) |
| `LIC-011` | Original game design, code, narrative, room data, docs | Project team / design drafts produced under user direction | Documents/code | Project-owned | Yes | No | Project-owned | Repo history and agreements | Design-stage (written) |
| `LIC-012` | Git LFS | GitHub | Tool | MIT | Yes | License notice in tools if redistributed | Allowed | https://github.com/git-lfs/git-lfs — verify | Pending build setup |
| `LIC-013` | Krita / Blender / GIMP (optional art tools) | KDE / Blender Foundation / GIMP team | Tool (not linked/shipped) | GPL-3.0 / GPL (or GPL-compatible) | Outputs are original; tools not linked into game | No | Allowed | Tool about/licence pages — verify | Pending production start |
| `LIC-014` | Python 3 (tools/CI only) | Python Software Foundation | Tool (not shipped) | PSF License 2.0 | Yes (tools) | Notice if redistributed | Allowed | https://docs.python.org/3/license.html — verify | Pending tools setup |

- **Attribution/credits:** Credits & Licences screen (`SCR-SYS-04`) lists fonts with OFL notices, music/SFX/art credits, third-party Unity package names and licence types, version/build. OFL full text included in the app's licence folder/credits expandable.
- **AI-generated content disclosure:** art/audio may be produced with generation prompts and human review; any platform or store requirement to disclose AI-assisted content must be followed truthfully; prompts and source assets retained. No third-party IP characters/styles are generated; outputs undergo similarity review before approval.
- **Keep proofs with the project:** licence files, contractor agreements, font OFL texts, package LICENSE files, and purchase/commission receipts stored in the project's legal folder (not in code repo if confidential).

### 5.5 IP clearance

- **Trademark / name search (pending — `RSK-013`):** search "Gravity Flip", "Gravity Flip — The World Upside Down" and close variants in relevant game classes/regions (USPTO, EUIPO, UKIPO, WIPO, store listings) before store submission. "Gravity Flip" is a common phrase, so the search must be careful and specific (icon + wordmark + region/class). If a close mark or confusingly similar game is found, rename the title (and slug/logo/store copy/key art) with a DEC; the slug `gravity-flip` is only a working identifier.
- **Similarity review (pending before M4):** compare mechanics, characters, art style, UI, titles, story beats and audio against existing gravity-flipping puzzle games. Our identity rests on authored gravity programs, zone snapshot dials, tether orb bridges, rescue pods and permanent world-change regions; check there is no close published character like Flip, Tessa, Mossback or The Warden, or a same-title game. Record findings and changes in the DEC log.
- **Originality:** all art, music, SFX, code and story are original to this project (Gate 2 confirmed no reusable assets in org game repos); fonts are OFL; no copied assets/music/sound-alikes; no existing IP references in prompts (negative prompts forbid watermarks/logos/IP).
- **Ownership assignments:** every contractor/contributor signs IP assignment/work-for-hire (art, audio, code, design) before their work merges; team members confirm org ownership; records filed with legal.
- **Third-party notices:** Unity package licences embedded in build's licence file; Git LFS/tool licences not shipped unless required.

### 5.6 Terms, support and incident handling

- **Terms/EULA:** lightweight EULA/terms may be required by store/legal review; outline: licence to use the game for personal entertainment, no reverse-engineering beyond law, no warranty beyond mandatory law, governing law per legal reviewer, store terms prevail. No online service, accounts, UGC or purchases → minimal surface. Not yet drafted; legal reviewer confirms before submission.
- **Support:** support email (fill before soft launch, shown in Credits & Licences and store) with FAQ outline: where is my save (local only; reinstall resets), how to reset progress, how to withdraw analytics consent, how to request data deletion (install_id), accessibility feedback, refunds handled by store, how to report a bug (version/build via Credits). Response target 3 business days (`ASM`).
- **Security note:** no secrets/keys in client; no PII in logs; no unnecessary permissions (no camera/mic/location/contacts/notifications/ad ID); network used only for optional analytics when consented and for privacy policy link opened in OS browser; HTTPS; local save integrity/backup.
- **Incident process (privacy/purchase/ad-policy/security/defect):** (1) detect/report (store reviews, support, telemetry alert, security report) → (2) producer/legal assess severity and classify (P0 privacy/save/legal vs P1) → (3) contain: disable affected feature via local flag/kill switch or halt staged rollout; for privacy incidents withdraw collection server-side if applicable and delete affected queued data → (4) notify owner/legal within 24 h; assess regulatory notification duties with legal (e.g., GDPR 72 h if personal data breach; unlikely with PII-free data but still assessed) → (5) fix root cause + tests → (6) document post-incident report (what, when, impact, fix, prevention) in decision log/support file → (7) customer communication if needed, truthful, no spin. Even though no ads/IAP/PII exist, the process covers consent-before-collection bugs, save-corruption, room data errors and legal claims.

### 5.7 Documentation handoff and sign-off

| Role | Name | Decision | Date | Exceptions with owner |
|---|---|---|---|---|
| Designer / product owner (user) | User | Design and implementing plan requested in one-go mode ("proceed until the design and implementing plan is generated"); no separate design sign-off yet | 2026-12-23 | `ASM-001..018` Open defaults; `OQ-001..012` Open defaults; build-start gate HOLD pending user go-ahead (DEC-001) |
| Unity developer | — (unassigned) | Pending | — | No build/measurement yet (HOLD) |
| Art lead | — (unassigned) | Pending | — | Assets not produced yet |
| Audio designer | — (unassigned) | Pending | — | Tracks/SFX not produced yet |
| QA / playtest lead | — (unassigned) | Pending | — | 0/118 tests executed (HOLD) |
| Producer / business owner | — (unassigned) | Pending | — | Budgets/schedule ASM; store accounts not created |
| Legal / privacy reviewer | — (unassigned) | Pending | — | Privacy policy, trademark search, assignments, terms not reviewed yet |

**No sign-off is claimed.** Gate 6 evidence checklist is in `GAME-DESIGN.md` and `PROGRESS.md`.

---

## 6. Acceptance checklist (Release, Legal and Production module)

- [x] Every platform policy item has a `POL` entry with source, date checked (2026-12-23, URLs reachable), owner and next review date (`POL-001..010`).
- [x] Store assets, copy, preview video storyboard and 6-shot screenshot plan specified per platform; truthful, no guaranteed claims.
- [x] Soft launch plan has 2–4 week window, English-market closed testing, metrics and Proceed/Tune/Fix/Stop gates (`ASM`).
- [x] MVP scope, cut list order, never-cut list, definition of done, roles/RACI, milestones M0–M7, budget assumptions and ≥10-row risk register (14 in `registers/risk-register.md`) exist.
- [x] Age rating expectations, descriptors, privacy policy outline, data inventory (no PII), consent flow, children's rules and no-ads/no-IAP disclosures specified.
- [x] Every third-party asset/package is in the licence register `LIC-001..014` (pending verifications marked).
- [x] Trademark and similarity check steps specified — **not complete (pending, RSK-013)**; honestly marked HOLD.
- [x] 90-day post-launch plan has rollback/kill switches, review cadence and free-update backlog.
- [x] Legal/privacy sign-off owner and date recorded as pending (no false sign-off).
- [x] No store copy violates rule 15 (no guaranteed retention, revenue or addiction).

**Compliance note:** This file owns release, legal, production, store and licence content. Policy rows live in `registers/policy-register.md`; risks in `registers/risk-register.md`; analytics/consent in `analytics-privacy.md`; tests/Gate 6 verification in `test-notes.md`; asset prompts in `asset-engine.md`. No legal, financial, rating or launch claim is verified yet.
