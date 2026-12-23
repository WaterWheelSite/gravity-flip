# Accessibility and Localization — Gravity Flip — The World Upside Down

Owner of: accessibility features and measurable rules `ACC-01..ACC-18`, photosensitivity limits, screen-reader/animation/cognitive rules, colour-contrast requirements, localization scope and text rules, localization test plan (`TC-A11Y-*`, `TC-LOC-*`). Screen layouts live in `screens-and-ui.md`; animations/audio rows in `animation-audio.md`; ethics rules in `ethics-audit.md`.

Evidence labels follow `SKILL.md`. Accessibility targets are **design specifications**; device/screen-reader verification is `HOLD` until a build exists (`OQ-013`). Benchmark references cited by clause were checked against their regional/policy store listings as recorded in `registers/policy-register.md` (`POL-009/010` store listings; WCAG 2.2 AA is a design reference, not a legal certification).

---

## 1. Accessibility principles

1. **No fail state, no timer pressure.** Gravity Flip has no health, fail screen, countdown or time limit. Non-complete runs auto-rewind after the 1.6 s result chip and keep the player's program and dial orientations. Players can plan as long as they need. The word "steps" refers to simulation micro-steps shown on the step track, never to a real-time deadline.
2. **Everything readable without colour, sound, or motion alone.** Bodies/objects use shape + glyph + label; direction uses arrow shapes and names; audio cues always have a visual/text substitute; reduced motion swaps every animation for a static equivalent.
3. **Thumb-friendly, large targets.** All interactive elements ≥96×96 px at the 1920×1080 reference (48 dp at 2× density); primary actions (Run, Rotate, Rewind) in the lower-right thumb arc; program strip and direction buttons in the lower half; no gesture is required (tap, drag and keyboard alternatives for everything).
4. **Configurable comfort, independent toggles.** Reduced Motion, High Contrast, High-distinction colours, Text Size 100 %/150 %, Music, SFX, Haptics (default off), sound-off play. Changes save immediately and persist.
5. **Honest, gentle feedback.** Invalid actions get soft tones and tooltips; incomplete runs give truthful diagnostics and a calm rewind; turbulence is a soft wobble, never a buzzer; no flashing pressure, no hidden timers.
6. **Accessible by design, verified on device.** Automated checks (contrast, text overflow, focus order, flash count) plus manual screen-reader/touch/keyboard passes on device before release.

---

## 2. Feature register `ACC-01..ACC-18`

| ID | Feature | Measurable rule | Where | Default | Verification |
|---|---|---|---|---|---|
| `ACC-01` | **No fail state / unlimited retries** | Every room can be rerun without cost; incomplete run: result chip 1.6 s + auto-rewind 400 ms, program and dial orientations kept; Undo (≥256), Rewind, Clear, Reset always free | `mechanics.md` §3; `GAME-CORE-01` | Always on | `TC-GP-016`, `TC-UI-011` |
| `ACC-02` | **No real-time pressure** | No countdown or time limit exists in any of 24 rooms; step track shows simulation steps, not seconds against a clock; pause freezes command/micro-step playback | `mechanics.md` §3; `GAME-CORE-01` | Always on | `TC-GP-001`, `TC-UI-013` |
| `ACC-03` | **Touch target size** | Every interactive target ≥96×96 px at 1080p; Run lever 176×176; Rotate 128×128; direction buttons 112×112; program slots 96×96 with 12 px gaps; Atlas node pins 96×96; min 16 px gaps (24 px toolbar); no target clipped at 1440–2520 widths | `screens-and-ui.md` §7 | Always on | `TC-UI-004` on device matrix |
| `ACC-04` | **Keyboard and mouse parity** | Every action reachable by keyboard: slots `1–8`, directions `↓/S` Down, `↑/W` Up, `←/A` Left, `→/D` Right, `Backspace/Delete` delete slot, `C` clear, `R` rotate selected dial, `Space/Enter` Run, `F` speed / hold 400 ms or `Shift+F` jump, `X` rewind, `Z`/`Ctrl+Z` undo, `H` hint, `Esc` pause, `Tab` focus, dialog `Enter`/`Esc`; visible focus ring 3 px `#9FE8FF` ≥3:1 against adjacent colours | `mechanics.md` §2; `GAME-INPUT-01`; `ANM-UI-018` | Available | `TC-INP-001..005` |
| `ACC-05` | **Screen reader metadata** | Every screen, body, dial, zone, switch, gate, pad, beacon, core, control and result exposes name, role, state and description. Examples: "Slot 2, filled, Right. Use a direction button to change it"; "Dial D1, rotatable, facing West, controls Zone 1 which now points Left"; "Flip at row 5 column 4, direction Down for this command"; "Row 9, column 8, Gravity Switch S1, latched on"; "Pod P1, not docked — at row 3 column 11"; "Result: Incomplete. Still to do: dock Pod P1". Live regions announce result chips, step-level highlights, toasts, story lines, hints and tutorial prompts. | `GAME-UI-01`, `GAME-VFX-01`, `GAME-TUT-01`, `GAME-HINT-01` | Always on | Manual VoiceOver (iOS), TalkBack (Android), Narrator (Windows), VoiceOver (macOS) pass per screen; `TC-A11Y-001/002` |
| `ACC-06` | **Colour-independent signals** | Every body/object/direction has unique shape + glyph + text label; command tiles show arrow + direction name; zones show chevron + arrow name in legend; tray/strip labels "DOWN", "UP", "LEFT", "RIGHT"; results show icon + text; selected/active states use ring + outline + scale, not colour alone | `screens-and-ui.md` §5 | Always on | `TC-A11Y-003`; greyscale + protanopia/deuteranopia/tritanopia simulation |
| `ACC-07` | **Contrast** | Text ≥4.5:1 (primary, secondary and disabled text tokens computed 5.9–17.0:1 on their surfaces); essential gameplay shapes and UI controls ≥3:1 against adjacent board/environment (outline 4 px `#0C1024`, zone chevrons high contrast); focus ring ≥3:1 (13.9:1 on bg-deep) | `screens-and-ui.md` §5 | Always on | Automated contrast audit + sampled on-device luminance check; `TC-A11Y-004` |
| `ACC-08` | **Colour-blind palettes** | "High-distinction colours" swaps body/object/direction fills to the colour-blind-safe column (`#F0E442`, `#56B4E9`, `#CC79A7`, `#E69F00`, `#D55E00`, `#8A94AD`) while keeping shapes/glyphs/labels; protanopia, deuteranopia and tritanopia simulations confirm all bodies/objects/directions distinguishable by shape alone | `screens-and-ui.md` §5; `UiTheme` | Standard palette default | `TC-A11Y-003`; simulated screenshots reviewed |
| `ACC-09` | **Reduced Motion** | Setting removes: camera pushes/pans, parallax and ambient layer loops, character sheet playback (static key pose), Flip/crate/pod tumble (bodies snap cell-to-cell with a static direction arrow), bridge braid, barrier shards, dial spin, ring expansions, world-awake sweep, confetti, Final Choice blooms, epilogue reveal, Room Complete timeline, tutorial hand tap/arrow draw/ring rotation, button idle sheen/travel/overshoot/wiggle/focus pulse, popup scale/slide, rewind ribbon/bounce. Replaced with static key poses, instant state swaps, static rings/check badges/labels and 100–400 ms fades. Full list in `animation-audio.md` §1.4 | Settings → Accessibility | Off | `TC-A11Y-005`; manual review of every `ANM-*` row falls back per table |
| `ACC-10` | **Photosensitivity** | ≤3 flashes/s (flash = luminance change ≥10 % full scale in either direction); no full-screen white flash; step-4 white core ≤25 % screen and ≤2 appearances in 1 s; no strobing loops; all reward blooms local | `animation-audio.md` §1.5; `GAME-VFX-01` flash guard | Always on (full-motion); reduced motion removes blooms | Frame-by-frame count on every `ANM-VFX-*`, `ANM-OBJ-017/018/031`, `ANM-PLAY-*`, `ANM-MAP-008`, `ANM-CHAR-005/008/012/016`; `TC-A11Y-006` |
| `ACC-11` | **Text size 100 % / 150 %** | 150 % scales all text (Caption 22→33, Body 28→42, Button 30→45, Title 64→96, command slot labels 24→34, step numerals 20→28); layouts reflow with no clipped text, no overlap of program strip/toolbar/board/popups, scrollable where needed; tested on 7 layout cases (`L1–L7`) | Settings → Accessibility; `screens-and-ui.md` §6/§7 | 100 % | `TC-A11Y-007`; layout screenshots at both sizes |
| `ACC-12` | **High Contrast mode** | Flat fills, 6 px outlines, no grain/gloss/entity shadows, no background grading behind the board, higher text contrast, parallax tinting off; text ratios stay ≥4.5:1 and shapes ≥3:1; depth no longer carries meaning | Settings → Accessibility | Off | `TC-A11Y-008`; contrast audit in HC mode |
| `ACC-13` | **Sound-off complete** | Entire game completable with Music and SFX off: program slots show arrows + direction names; Flip shows its direction badge; zones show chevrons; bridge beams/switch crystal/gate bars/docked pads are visible; result chip names unmet conditions ("Pod P1 not docked", "Switch S1 off", "Flip not at Beacon"); step track shows progress; all 35 story beats as on-screen text; tutorial prompts as text + highlight + hand/arrow; Room Complete via card + stamp | `animation-audio.md` §3; every `SFX-*` row has a sound-off substitute | Sound defaults on; toggles independent | `TC-A11Y-004`; full sound-off playthrough of all 24 rooms |
| `ACC-14` | **Haptics optional, default off** | Settings toggle default OFF; independent of sound; never sole feedback; 7 haptic patterns (`HAP-001..007`) each have visual + audio fallback | Settings → Audio; `animation-audio.md` §3.1 | Off | `TC-A11Y-009`; toggle hides all vibration |
| `ACC-15` | **Captions & text alternatives** | All dialogue/story is on-screen text (speaker name + medallion + 2 lines); no voice-only content exists; tutorial coach text; hint text; alt/accessibility descriptions for every gameplay icon/illustration (logo, emblems, medallions, landmarks, epilogue vistas); key illustrations have summary descriptions | `screens-and-ui.md`; `narrative.md` | Always on | Screen-reader pass `TC-A11Y-001`; text coverage check |
| `ACC-16` | **Cognitive load & gentle pacing** | One new object/rule per room (checkpoint rooms combine earlier ideas); tutorial prompts ≤80 chars; result chips name the exact unmet condition in plain language; hints free and 3-tier; auto-assist after 120 s idle in BUILD (once/5 min) + gentle nudge after 3 incomplete runs; no clutter (HUD shows only relevant tools); pause anytime; choices untimed | `levels.md` §1/§2; `mechanics.md` §7/§8; `GAME-HINT-01`, `GAME-TUT-01` | Always on | Usability playtest `TC-PL-001..004`; cognitive walkthrough |
| `ACC-17` | **Motor accessibility** | Tap-only path for all actions (drag optional); no quick multi-touch or precise gestures required; debug/CI gesture-free playthrough; button debounce and generous hit areas; hold-to-jump optional (press `F`/hold Speed chip 400 ms; tap also cycles); no timing-critical inputs | `mechanics.md` §2; `GAME-INPUT-01` | Always on | `TC-INP-002`; keyboard-only and tap-only run |
| `ACC-18` | **No motion-only or audio-only confirmation** | Every confirmation (slot set, dial rotate, run start, switch latch, gate open, pod dock, bridge form, result, save/stamp, companion, final choice) produces at least one static-visible change (outline, icon, label, card, stamp, chip) in addition to animation/sound | `reward-map.md`; `GAME-VFX-01` | Always on | `TC-ANI-007`, `TC-A11Y-004` |

### 2.1 In-game accessibility settings (Settings → Accessibility / Audio)

| Setting | Options | Default | Effect | Persisted |
|---|---|---|---|---|
| Music | On/Off + 10-step volume | On, 7 | Music on/off and level | In `save.json` |
| SFX | On/Off + 10-step volume | On, 8 | SFX on/off and level | In `save.json` |
| Haptics | On/Off | **Off** | Enables `HAP-001..007` | In `save.json` |
| Reduced Motion | On/Off | Off | Replaces motion per `ACC-09` | In `save.json` |
| High Contrast | On/Off | Off | Flat fills, 6 px outlines, no gloss/grain/parallax | In `save.json` |
| High-distinction colours | On/Off | Off | Colour-blind-safe palette with shapes/glyphs/labels | In `save.json` |
| Text Size | 100 % / 150 % | 100 % | Scales all text; reflow | In `save.json` |
| Language | English (launch) | English | Shown as fixed at launch | `save.json` |

No accessibility feature is locked behind progression, currency or consent. All toggles are reachable from the Main Menu before play.

---

## 3. Photosensitivity and motion safety details

- **Flash definition & limit:** ≤3 flashes per second in any 1-second window, where a flash is a luminance change ≥10 % of full scale in either direction; no full-screen pure white frame at any time. The brightest reward core (Payoff, `DM-019`) is a local bloom capped at ≤25 % screen area, at most two appearances within 1 s, and the Milestone/Chapter/Final blooms are soft, not strobed.
- **Sequences requiring frame-by-frame count before beta:** `ANM-VFX-001..005` (combo ladder), `ANM-VFX-007` (world-awake sweep), `ANM-VFX-008` (gravity shift ripple), `ANM-VFX-009/010/011/012` (room burst, chapter ring, RESTORE/HOLD blooms), `ANM-OBJ-011` (barrier crumble), `ANM-OBJ-017/018/031` (beacon, Core, Axis Heart), `ANM-PLAY-004/005/007` (choice confirm, epilogue reveal, Room Complete timeline), `ANM-MAP-008` (region awake wipe), `ANM-CHAR-005/008/012/016` (cheer/kite/happy/soften). Pass criterion: every 1-second window ≤3 flashes and no frame >25 % screen white above baseline; reduced motion removes blooms/sweeps entirely.
- **No persistent motion:** ambient loops are slow (≥1.4 s cycles; orbit rings ≤10°/loop, ≤2°/s far; motes ≤6 px/s) and pause in Pause, Story, Companion Card, Room Complete, popups, background and reduced motion. No camera shake exists. No motion is required to read state.
- **Camera rules:** gentle 1.0→1.02 selection push only in full motion; chapter/world-awake/final camera moves are ≤5 % scale and disabled in reduced motion; no first-person or rotational camera.

---

## 4. Screen reader and input details

- **Focus order:** logical top→bottom, left→right per screen; modal popups trap focus and restore it on close to the invoking element; focus ring visible (`ANM-UI-018`, static in reduced motion); focus starts on safe default on Final Choice ("Not yet") to prevent accidental ending choice.
- **Live announcements (polite unless noted):** command start ("Command 1: Down. Flip chooses Down"); command settle ("Command 1 settled: Flip moved to row 5 column 4; Crate C1 moved to row 1 column 8"); result chip ("Incomplete. Still to do: dock Pod P1"); toasts ("Saved to Journal"); tutorial prompt; hint action line; companion card title; save failure (assertive). Announcements batch per command settle (≤1 per 330 ms) so fast playback never floods speech; in reduced motion they accompany static cell-step highlights.
- **Labels for puzzle objects:** each body exposes kind, row/column, and current command direction; each dial exposes orientation ("facing West, which sends Zone 1 Left") and rotatable state; each zone exposes its rectangle and direction; each pod exposes docked/undocked and its dock row/column; each switch exposes on/off; each gate exposes open/closed; Flip exposes its chosen command direction (after zone snapshot) once a command starts.
- **Keyboard:** full focus navigation (`Tab`/`Shift+Tab`, arrows, `Enter`/`Space`), `1–8` select slot, arrow/WASD set direction on the selected/focused slot, `Backspace/Delete` delete, `C` clear, `R` rotate dial (after `Tab` to a Dial or click), `Space/Enter` Run (when focus not in a text field or not on a button), `F` speed / hold 400 ms or `Shift+F` jump, `X` rewind, `Z`/`Ctrl+Z` undo, `H` hint, `Esc` pause/close. `Ctrl+Z` also accepted. No conflicts with OS defaults on tested platforms.
- **Touch:** tap slot → tap direction button; tap a Dial on the board to select it, then tap Rotate tool; tap Run lever; hold Speed chip 400 ms to jump; tap Rewind; all controls ≥96 px; no drag is required anywhere (list items scroll by swipe).
- **Error prevention:** Clear Program in Pause arms a 2-second "Tap again" confirm; Reset Room arms 2 s or shows dialog; Reset progress destructive dialog; Final Choice confirm step; no action discards a solved room.

---

## 5. Localization scope and language

- **Launch language:** **English (en)** only (ASM-013, OQ-009). All player-facing text is authored in English and externalised; no additional language is machine-translated or claimed at launch.
- **No VO:** there is no voice-over, lip-sync or audio-localisation dependency; character expression is carried by text, medallions/portraits, music/motifs and animation.
- **Text volumes (English source, roughly):** story beats 35 × ~100 chars ≈ 3.5k chars; tutorial prompts 15 ≈ 0.9k; hints 24 rooms × 3 tiers ≈ 7k; UI labels/tooltips/buttons/menus/settings/dialogs ≈ 4.5k; object/rule names & descriptions ≈ 1.5k; room titles/objectives ≈ 1.0k; journal/landmark/mystery/companion entries ≈ 4.0k; store copy separate; total in-game ≈ **22–23k characters (~3.7k words)** — small and cheap to localise later.
- **Expansion allowance:** all layouts designed for **+30–40 %** text length and **150 %** text scale simultaneously; buttons grow vertically, labels wrap to 2 lines, panels scroll; no fixed-width single-line constraint on story/hint/tutorial/body text.
- **String key architecture:** `Strings/en.json` (or CSV) with namespaced keys: `ui.*`, `menu.*`, `settings.*`, `dialog.*`, `hud.*`, `dir.down/up/left/right`, `object.*`, `room.<LVL>.title`, `room.<LVL>.objective`, `tut.TUT-001.text`, `hint.<LVL>.t1/t2/t3`, `stb.STB-001.line1/line2`, `char.<id>.name`, `companion.<tessa|mossback>.title/line`, `choice.restore.title/desc`, `choice.hold.title/desc`, `epilogue.restore/hold.title/lines`, `journal.*`, `landmark.WR-01..24.*`, `mystery.MYS-01..04.*`, `a11y.*` (accessibility labels). Keys are stable and never shown. Generated C# constants prevent typos.
- **Fonts and scripts:** Fredoka and Nunito Sans both cover Latin Extended (verify exact glyph sets at build, `LIC-001/002`); fallback Noto Sans if a future language needs uncovered glyphs; dynamic SDF atlas regenerates per language; line-breaking rules (CJK/RTL) are **out of scope until a RTL/CJK language is selected** (future DEC).
- **Pluralization:** simple integer plural rules at launch (`1 pod / 3 pods`, `1 step / 6 steps`) via keys; ICU/plural-rule library deferred until a second language is added. Number formatting is plain integers (slot 1–8, step counts); no currency, dates or times shown.
- **RTL:** N/A at launch; if added later, mirror layouts, the Rotate button icon direction, focus ring and program-strip/toolbar placement need a dedicated RTL pass (`DEC` required); command arrows still show direction names and point as labelled.
- **Images with text:** only brand marks (`AST-UI-021` logo art, `AST-STORE-002/004` feature graphic/wordmark) contain baked logo lettering; these are brand assets not translated in-game; all gameplay/UI text is rendered live. Store screenshots/copy localised separately if the store listing supports it.
- **Cultural review:** no holidays, religion, flags, real brands, gambling or regional idioms; story text avoids slang; all names are invented (Flip, Tessa, Mossback, The Warden, Vael, the Drift, Upside-Down Village, Falling Forest, Hanging Ocean, Broken City, Gravity Atlas, Chain Journal).

---

## 6. Localization test plan

| Test | What is checked | Method | Pass criterion |
|---|---|---|---|
| `TC-LOC-001` Key coverage | Every visible string comes from `Strings/en.json`; no hardcoded strings in prefabs/scenes/scripts | Static scan of scripts/prefabs + PlayMode string-key audit | 0 hardcoded player-facing strings; all keys resolve |
| `TC-LOC-002` Pseudo-localization | Pseudo-locale expands strings +35–40 % with accents/brackets | Build with debug pseudo-locale; walk all screens/rooms | No clipping/overlap/truncation; scrolls/auto-height work; story/hint/tutorial readable |
| `TC-LOC-003` Dual-size reflow | 100 % and 150 % text on L1–L7 layout cases | Screenshot/compare + manual walk | No clipped or overlapping text; all actions reachable |
| `TC-LOC-004` Glyph coverage | All English glyphs and numerals 0–9 render in Fredoka and Nunito Sans; fallback works | Font audit + screenshot | No tofu/missing glyphs; fallback defined |
| `TC-LOC-005` Story line fit | Every `STB` line fits 2 lines at 36 px/100 % and wraps within plate at 150 % | Automated width measurement + manual | Fits 2 lines at default; grows cleanly at 150 % |
| `TC-LOC-006` ID integrity | `TUT`, `STB`, `WR`, `MYS` IDs referenced by code/data/strings all exist | CI validation script | 0 unresolved IDs |
| `TC-LOC-007` Screenshot text | Store screenshots use release build + current copy; no outdated UI text | Manual store-asset review | Matches shipping build |

---

## 7. Accessibility test cases

| Test | Scope | Method | Pass criterion |
|---|---|---|---|
| `TC-A11Y-001` Screen-reader pass | All 19 screens + bodies/objects/dials/zones + result chips + Final Choice | Manual VoiceOver (iOS), TalkBack (Android), Narrator (Windows), VoiceOver (macOS) | Every control/state announced with name/role/state; reading order logical; no unlabelled image-only buttons |
| `TC-A11Y-002` Live announcements | Command starts/settles, result chip, toasts, story, hints, tutorial, save errors | Manual with screen reader during LVL-01-06 and LVL-04-06 | Announcements accurate, batched, interruptible |
| `TC-A11Y-003` Colour independence | Bodies/objects/dial/zone directions/command tiles/selected/active/result states | Greyscale + protanopia/deuteranopia/tritanopia simulation; standard + high-distinction palettes | All types distinguishable by shape/glyph/label; no meaning lost |
| `TC-A11Y-004` Contrast audit | All text tokens and essential shapes on surfaces/board | Automated ratio script from theme tokens + on-device sampled checks | Text ≥4.5:1; essentials ≥3:1; focus ring ≥3:1 |
| `TC-A11Y-005` Reduced Motion | Every `ANM-*` row left-column behaviour vs reduced-motion alternative | Toggle on; walk all rooms, overlays, Atlas, tutorial, epilogue | No parallax/camera/tumble/ripple/confetti/scale/travel loops; static substitutes clear; logic identical |
| `TC-A11Y-006` Photosensitivity | Flash count per second across all VFX/overlays/character beat sheets | Frame-by-frame luminance analysis + manual review | ≤3 flashes/s; no full-screen white; ≤25 % white core; reduced motion removes blooms |
| `TC-A11Y-007` Text 150 % | All 19 screens at 150 % on L1–L7 | Automated overflow check + manual walk | No clipped/overlapped text; scroll available; controls ≥96 px remain |
| `TC-A11Y-008` High Contrast | All screens + board | Toggle on; screenshots + contrast audit | Flat fills, 6 px outlines, no gloss/grain/parallax; ratios hold; readable |
| `TC-A11Y-009` Haptics toggle | All 7 `HAP` events | Toggle off (default) then on; observe device | Off by default; off = no vibration; on = pattern per table; never sole feedback |
| `TC-A11Y-010` Sound-off playthrough | All 24 rooms | Music/SFX off; complete game | Every state/result/story readable via visuals/text; no audio-only requirement |
| `TC-A11Y-011` Touch targets | All interactive elements | Measure bounds at 1080p and scaled canvases L1–L7 | ≥96×96 px; gaps ≥12–16 px; none clipped |
| `TC-A11Y-012` Keyboard-only playthrough | Full game | Keyboard only from boot to epilogue | Every action possible; focus ring always visible; no keyboard traps |
| `TC-A11Y-013` Safety of actions | Clear/Reset Room/Final Choice/Reset progress | Attempt accidental taps/holds | Arming/confirm steps prevent unintended loss; no solved room lost |
| `TC-A11Y-014` Pseudo-loc and text integrity | See `TC-LOC-002/003` | Pseudo-locale + 150 % | No truncation; wrapping works |
| `TC-A11Y-015` Motion/pause lifecycle | App background, focus loss, pause during a run | Manual + automation | Playback freezes at exact step; no timers/loss; audio ducks; resume exact |

---

## 8. Acceptance checklist (Accessibility and Localization module)

- [x] 18 measurable accessibility features `ACC-01..ACC-18`, each with rule, location, default and verification.
- [x] No-fail/unlimited-retry/no-real-time-pressure rules explicit; step counts are logic micro-steps.
- [x] Touch targets ≥96×96 px, thumb zone, 7 layout cases, 100 %/150 % text reflow.
- [x] Full keyboard/mouse parity (`CTRL-01..14`); focus rings; focus order; modal focus trap; safe default on Final Choice.
- [x] Screen-reader metadata and live announcements specified; manual device tests listed.
- [x] Colour independence (shape/glyph/label), contrast ratios computed (5.9–17.0:1 text), colour-blind palettes, High Contrast mode.
- [x] Reduced Motion complete list and photosensitivity limits (≤3 flashes/s, ≤25 % white core, no full-screen white).
- [x] Sound-off complete path; all `SFX` rows have visual substitutes; haptics optional default off.
- [x] Captions always on; no VO exists; all story/tutorial/hint text on-screen.
- [x] Localization scope: English-only launch (OQ-009), no VO, ~22–23k in-game chars, +30–40 % expansion, keyed strings, fonts/fallback, plural/number rules, RTL/CJK N/A until a future DEC, cultural review.
- [x] Localization test plan `TC-LOC-001..007` and accessibility tests `TC-A11Y-001..015` specified; device verification `HOLD` until build.

**Compliance note:** This file owns accessibility and localization rules/tests. Layout values live in `screens-and-ui.md`; animation/reduced-motion details in `animation-audio.md`; ethics in `ethics-audit.md`; store policy references in `registers/policy-register.md` (`POL-009/010`). Verification status: design complete; on-device and screen-reader verification `HOLD — awaiting build`.
