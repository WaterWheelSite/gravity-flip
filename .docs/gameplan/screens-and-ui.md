# Screens and UI — Gravity Flip — The World Upside Down

Owner of: screen map and flow, 19 screen specifications `SCR-*`, N/A screen list, system UI rules, design tokens, typography, layout/resolution rules, 2.5D look application, component library, UI/MAP asset inventory, Unity scene/prefab plan. Visual-depth rules are owned by `modules/art-and-asset-pipeline.md` and instantiated here; reward colours are owned by `reward-map.md`; motion/audio IDs are defined in `animation-audio.md`.

Evidence labels follow `SKILL.md`. Reference resolution 1920×1080 landscape; all pixel sizes are at that reference.

---

## 1. Screen map

| Screen ID | Name | Area | Purpose | First reachable | Back / Esc behaviour |
|---|---|---|---|---|---|
| `SCR-BOOT-01` | Splash / Loading | Boot | Title mark, short orbit-loading animation, asset warm-up | App launch | No back during boot; resumes to Menu |
| `SCR-MENU-01` | Main Menu | Menu | Play/Continue, Gravity Atlas, Chain Journal, Settings; first-launch prologue `STB-001` | After boot | Android back → exit confirm; desktop Esc → exit confirm |
| `SCR-MENU-02` | Gravity Atlas | Menu | Four regions, 24 room nodes, awake landmarks, next-room preview, mystery markers | Play/Continue / Menu | Back → Menu |
| `SCR-MENU-03` | Chain Journal | Menu | Story beats, friends (Flip, Tessa, Mossback, Warden), awakened landmarks, command/object legend; replay beats | Menu / Pause / Room Complete | Back → caller |
| `SCR-SYS-01` | Pause | System | Resume, Rewind (if a run exists), Clear Program, Reset Room, Hint (in BUILD), Journal, Settings, Quit to Atlas | Pause button/Back in gameplay | Back → resume exact state/step |
| `SCR-SYS-02` | Settings | System | Sound, music, haptics, reduced motion, high contrast, high-distinction colours, text size, language (English), How to Play, Credits, Privacy & Consent, reset progress | Menu/Atlas/Pause | Back → caller; changes saved immediately (debounced 300 ms) |
| `SCR-SYS-03` | Privacy & Consent | System | Analytics consent (default off), plain-language explanation, withdraw, privacy policy link | Settings / optional card after first Room Complete | Back → Settings; reject equal to accept; no gameplay change |
| `SCR-SYS-04` | Credits & Licences | System | Credits, font/audio licences, version/build, support contact | Settings / Menu footer | Back → caller |
| `SCR-SYS-05` | Dialog (error / storage / confirm / exit) | System | Save failure, corrupted-save recovery, exit/quit confirm, reset room, reset progress confirm | Any system event | Back = safe secondary; primary = Retry/Continue |
| `SCR-SYS-06` | How to Play | System | Control reference (touch + keyboard), command/object legend, zone snapshot rule, hint explanation, tutorial replay picker | Settings / Pause / tutorial skip | Back → caller |
| `SCR-PLAY-01` | Room Intro Card | Play | Room number/title, one-line goal, new object icons, program length hint | Entering any room | Continue/Skip → beat or Gameplay |
| `SCR-PLAY-02` | Puzzle Room + HUD | Play | 20×12 diorama, program strip, dials/zones, bodies, Run/Rotate/Rewind/Speed controls, Result chip, Step track, HUD | Room loaded | Back/Pause → Pause; popups close first |
| `SCR-PLAY-03` | Story Beat Overlay | Play | Skippable 2-line beat with speaker chip and medallion, auto-advance 4.5 s or tap after 0.5 s | Authored room triggers / chapter/room flow | Tap Skip/anywhere after 0.5 s; playback paused |
| `SCR-PLAY-04` | Room Complete | Play | Closure: room title, Clean Program tag (optional), "World Awake · Journal updated", Continue, Replay Beat | COMPLETE run + world-awake vignette | Continue → next room/chapter card; Back = Continue |
| `SCR-PLAY-05` | Hint Popup | Play | Three-tier hint card: idea / dial+command plan / exact next action with Show-me highlight | Hint button or auto-assist | Back/Close → exact prior state |
| `SCR-PLAY-06` | Final Choice | Play | RESTORE GRAVITY / HOLD THE FLIP cards with equal prominence, descriptions, defer ("Not yet"), explicit Confirm | LVL-04-06 COMPLETE run + world-awake vignette | Back/Not yet → defer (returns to Axis Heart doorway); no timer |
| `SCR-PLAY-07` | Chapter / Epilogue Card | Play | Chapter opener/closer card or epilogue text card with emblem/vista, Continue | Chapter start/end; after final choice | Continue/Skip (after 0.5 s); epilogue Continue visible at 1.8 s |
| `SCR-PLAY-08` | Companion Card | Play | Modal announcing Tessa or Mossback joining: medallion, portrait, one-line personality, Continue | Tessa after LVL-01-06 COMPLETE; Mossback after LVL-02-06 COMPLETE | Continue after 0.5 s; Back = Continue |
| `SCR-TUT-01` | Tutorial Coach | Play overlay | Coach bubble, highlight ring, hand/arrow, Skip chip, wrong-input nudge; `TUT-001..015` | First entry to each tutorial trigger | Skip chip; wrong input nudges, no penalty; never blocks Run/Pause |

### 1.1 N/A screens and states (recorded, never silently omitted)

| Screen / state | Status | Reason |
|---|---|---|
| Shop, Purchase/Restore, IAP, Parent Gate, Start-screen purchase | N/A | Premium one-off (ASM-003); no purchases exist. |
| Ad offer popups, rewarded ads, interstitials, banners, ad-consent management | N/A | No ads exist (ASM-003); analytics consent only. |
| Daily Reward, Daily Puzzle, Streak calendar, Event hub | N/A | No retention/live-ops loop; story-driven premium adventure. |
| Notification Settings | N/A | No notifications exist. |
| Rate prompt | N/A | Not included; store rating flows stay native platform behaviour. |
| Lose / Retry screen, revive offer | N/A | No fail state (ASM-007); incomplete runs auto-rewind keeping program and dial orientations; Undo/Rewind always free. |
| Language picker | N/A | English-only launch (ASM-013); Settings shows "Language: English (launch)". |
| Leaderboards, friends, chat, UGC, cloud save, achievements, photo mode | N/A | Single-player offline story; not requested and no module exists. |
| Web browser-specific states | N/A | Web is not a target platform (ASM-002; OQ-001). Desktop focus loss is handled (pause + audio duck). |
| Tutorial picker as separate screen | N/A | Tutorial replay is a section inside `SCR-SYS-06` How to Play. |

### 1.2 Flow diagram

```text
SCR-BOOT-01 ──► SCR-MENU-01 ◄────────────────────┐
                  │  │  │                         │
      Play/Cont.  │  │  └─► SCR-MENU-03 Journal ─► back
                  │  └────► SCR-SYS-02 Settings ─► SCR-SYS-03 Consent / SCR-SYS-04 Credits / SCR-SYS-06 How to Play
                  ▼
             SCR-MENU-02 Gravity Atlas ──(node)──► SCR-PLAY-01 Room Intro
                                                     │
                                                     ▼
                       SCR-MENU-03 ◄──(Pause)── SCR-PLAY-02 Puzzle Room + HUD ◄──► SCR-PLAY-05 Hint
                                                     │  │  │  ▲
                                    SCR-TUT-01 ◄─────┘  │  └──► SCR-PLAY-03 Story Beat ─► back
                                                         ├─────► SCR-PLAY-08 Companion Card ─► back
                                                         ▼ (COMPLETE + world-awake vignette)
                                                  SCR-PLAY-04 Room Complete ──► SCR-PLAY-07 Chapter Card ──► SCR-MENU-02
                                                                                                   │
LVL-04-06 COMPLETE run ──► SCR-PLAY-06 Final Choice ──(Confirm)──► SCR-PLAY-07 Epilogue ──► SCR-MENU-02 (post-game)
```

**Back rules:** Android `Back` / desktop `Esc` closes the top popup/overlay first, then (in BUILD) opens Pause; during a run, Back opens Pause and freezes command/micro-step playback; it never discards the program or dial orientations. Exit from `SCR-MENU-01` opens exit confirm. During Final Choice, Back = "Not yet" defer (no state lost). Navigation/popup buttons debounce ≥300 ms; room-complete save is idempotent by `LVL` ID. Focus loss/app background auto-pauses playback and ducks audio; no timers punish while paused.

---

## 2. Screen specifications

Each screen uses the same field table; "—" means not applicable. All `ANM`/`SFX`/`MUS`/`AST` IDs resolve in `animation-audio.md` and `art-assets.md`.

### `SCR-BOOT-01` — Splash / Loading

| Field | Content |
|---|---|
| Purpose | Show title mark, load core assets, route to Main Menu |
| Requirement IDs | `REQ-025`, `REQ-028`, `REQ-032` |
| Preconditions | App launch / cold start / return from error retry |
| Layout | Full-screen bg-deep `#0C1024`; centred logo `AST-UI-021` (560×280) at 42 % height; below, thin orbit-ring loading spinner `ANM-UI-027`; version caption bottom-right inside safe area; no buttons |
| Elements | `AST-UI-021` title mark, procedural orbit spinner (`AST-UI-020` icons), caption text, progress dots |
| States | Loading; slow-load caption after 4 s ("Still tilting the world…"); error → `SCR-SYS-05` |
| Actions | None; auto-advance when load ≥95 % and ≥1.2 s elapsed |
| Animations in/out | `ANM-UI-030` fade; `ANM-UI-027` orbit spinner |
| Sounds | `MUS-001` fades in 600 ms; `SFX-UI-005` optional soft open |
| Back behaviour | None during boot (system back ignored); tap after 3 s shows "Loading…" |
| Edge cases | Cold start >3.5 s shows progress caption; asset error → `SCR-SYS-05` Retry/Quit; background pauses animations |
| Accessibility | Logo alt text "Gravity Flip — The World Upside Down"; loading announced; reduced motion static logo + "Loading"; high contrast logo on `#0C1024` |
| Analytics | `ANL-001 app_open`; `ANL-002 first_open` first run only (consent-gated; nothing before consent) |

### `SCR-MENU-01` — Main Menu

| Field | Content |
|---|---|
| Purpose | Start/continue the story; reach Atlas, Journal, Settings |
| Requirement IDs | `REQ-018`, `REQ-021`, `REQ-026`, `REQ-029` |
| Preconditions | Boot complete |
| Layout | 1920×1080; background = live-ambient Broken City vista (Ch4 far layer dimmed; static in reduced motion). Title block left-of-centre (x 140, y 200): logo `AST-UI-021` + tagline "When the world loses its sense of direction, one little creature decides which way everything falls." Lower-left column (x 140, y 560–960, width 560): **Continue / Play** `AST-UI-001` 560×112, then `Gravity Atlas` `AST-UI-002` 560×96, `Chain Journal` `AST-UI-002` 560×96, `Settings` `AST-UI-002` 560×96 with 24 px gaps. Top-right: sound toggle chip `AST-UI-003` + version caption. Continue caption: "Chapter N: title · Room X/6". New game plays prologue `STB-001` once before CHP-01 card |
| Elements | Primary button, 3 secondary buttons, icon button, chapter caption, version caption, `AST-UI-019-flip` decorative medallion |
| States | New game ("Begin the Flip"); Continue ("Continue"); all-complete ("Revisit the Axis Heart", "Gravity Atlas"); disabled while loading |
| Actions | Primary → `SCR-PLAY-07` CHP-01 opener (new) or `SCR-MENU-02` (continue); Atlas → `SCR-MENU-02`; Journal → `SCR-MENU-03` (`ANL-024 journal_viewed`); Settings → `SCR-SYS-02` |
| Animations in/out | `ANM-UI-030` fade 300 ms; buttons `ANM-UI-001..004`; title shimmer only in full motion |
| Sounds | `MUS-001`; `SFX-UI-001`; `SFX-UI-005` |
| Back behaviour | Back/Esc → `SCR-SYS-05` exit confirm ("Leave the Drift?" / "Stay" primary, "Quit" secondary) |
| Edge cases | 300 ms debounce; no Continue without save; corrupted save → recovery dialog before menu; 4:3 letterbox; 150 % text wraps tagline and grows buttons |
| Accessibility | Targets ≥112 px; focus order primary → Atlas → Journal → Settings → sound; screen-reader labels; keyboard `Tab`/`Enter`; no colour-only state |
| Analytics | `ANL-003 session_start` on entering menu; `ANL-024 journal_viewed` when Journal opens |

### `SCR-MENU-02` — Gravity Atlas

| Field | Content |
|---|---|
| Purpose | Navigate 4 regions and 24 rooms; see awake landmarks, next-room preview and mystery markers |
| Requirement IDs | `REQ-018`, `REQ-021`, `REQ-030` |
| Preconditions | At least one save state (new save opens Atlas after CHP-01 opener) |
| Layout | Atlas background `AST-MAP-001`; four regions arranged left→right along a rising ribbon of floating islands and orbit rings: Upside-Down Village lower-left, Falling Forest mid-left, Hanging Ocean mid-right, Broken City upper-right (locked regions show blueprint silhouette + padlock). Each region has landmark `AST-MAP-002..005` and 6 room node pins `AST-MAP-006` joined by `AST-MAP-007` path dashes. Top bar: back arrow (left), title "The Gravity Atlas", Journal + Settings icons (right). Bottom card (480 px tall): selected/next room title, new-object icons, "Awake" ticks, "Enter Room" primary; "Next: …" preview |
| Elements | 24 node pins, 4 landmarks, Flip token `AST-MAP-008`, mystery markers `AST-MAP-009`, top-bar icons, bottom card, buttons |
| States | Node: locked, ready (next), current, complete, awake; landmark: asleep vs awake; markers hidden/revealed/answered; empty (new save: only LVL-01-01 ready); post-game: Revisit the Axis Heart node active |
| Actions | Tap node → select/update bottom card; Enter Room → `SCR-PLAY-01` (`ANL-005 room_start` at load, `ANL-008 chapter_start` on chapter's first room); Back → Menu; Journal/Settings icons → overlays |
| Animations in/out | `ANM-MAP-001..008`; `ANM-UI-030` fade |
| Sounds | `MUS-002`; `SFX-MAP-001/002/003`; `SFX-UI-008` locked tap |
| Back behaviour | Back → Menu; locked node → soft wiggle + tooltip "Settle the previous room first" |
| Edge cases | 300 ms debounce; completed rooms are not replayed from the Atlas (Awake card shows "Replay Beat" only); small widths pan with drag; 150 % text bottom card scrolls; offline fine |
| Accessibility | Node targets ≥96×96 px with 16 px gaps; arrows + Enter navigate; screen reader "Room 3 of 6, The Kite-Rigger's Lift, ready/awake/locked"; state uses icon + label + pattern; reduced motion: no token hop/ambient/region wipe |
| Analytics | `ANL-005 room_start`, `ANL-008 chapter_start`; selecting a node fires nothing |

### `SCR-MENU-03` — Chain Journal

| Field | Content |
|---|---|
| Purpose | Replay discovered beats, review friends, awakened landmarks and the command/object legend |
| Requirement IDs | `REQ-020`, `REQ-021`, `REQ-032` |
| Preconditions | Reachable from Menu, Pause and Room Complete |
| Layout | Full-screen panel `AST-UI-010`; header + back; 4 tabs `AST-UI-009`: **Story**, **Friends**, **Landmarks**, **Legend**. Story: chapter sections with beat rows (speaker medallion, first-line preview, `AST-UI-026` stamp, Replay). Friends: cards for Flip, Tessa, Mossback, The Warden with portrait `AST-CHAR-001..004` and want/role summary; friends locked until met. Landmarks: 24 `WR-01..WR-24` rows grouped by chapter with awake status + one-line description. Legend: command/object cards using `AST-OBJ-001..017` sprites and help text |
| Elements | Tabs, list rows, medallions, portraits, stamps, object sprites, Replay buttons, back icon |
| States | Empty ("Your story will gather here."); locked beats/friends hidden; discovered; replayed (no change); 4 chapters complete; mysteries hidden until answered |
| Actions | Tab switch (`SFX-UI-007`); Replay → `SCR-PLAY-03` overlay; Back → caller |
| Animations in/out | `ANM-UI-010` tab, `ANM-UI-015` list bounce, `ANM-UI-030`; `ANM-PLAY-001/002` replay |
| Sounds | `MUS-001` low; `SFX-UI-001/007/002` |
| Back behaviour | Back → caller at exact scroll position |
| Edge cases | Long text wraps with 30–40 % expansion; 150 % text scrolls; replay never changes save; rapid tab taps 200 ms debounce |
| Accessibility | Rows ≥96 px; screen reader "Story beat 6, discovered, Replay"; captions always; reduced motion no stagger/bounce |
| Analytics | `ANL-024 journal_viewed` with `tab` param |

### `SCR-SYS-01` — Pause

| Field | Content |
|---|---|
| Purpose | Safe interruption: resume, rewind/clear/reset, hint, journal, settings, quit to Atlas |
| Requirement IDs | `REQ-016`, `REQ-025`, `REQ-031` |
| Preconditions | `SYS-003..006` active, or app backgrounded/focus lost |
| Layout | Dim scrim 60 % `#05070E`; centred panel `AST-UI-011` 720×900: title "Paused", room title, objective line; buttons (vertical 560×96): **Resume** (primary), **Hint** (BUILD only), **Clear Program** (BUILD only, first tap arms "Tap again to clear" for 2 s), **Reset Room** (first tap arms "Tap again to reset" for 2 s), **Journal**, **Settings**, **Quit to Atlas** (caption "Completed rooms are kept. This room starts fresh.") |
| Elements | Panel, title, buttons, close icon |
| States | Default; backgrounded (auto-opened); during PUSHING/RESULT: Hint/Clear/Reset hidden, **Rewind** (stop run, keep program) shown; quitting disabled while save writes (≤150 ms) |
| Actions | Resume → exact prior state/step (`SFX-UI-015`); Rewind → stops run, restores bodies, keeps program/dials (`ANL-020 rewind_used`); Clear → clears commands (`ANL-021 clear_used`); Reset → resets room to authored start (local, no analytics event); Hint → `SCR-PLAY-05` (`ANL-018 hint_used`); Journal → Journal; Settings; Quit → Atlas (`ANL-007 room_quit`) |
| Animations in/out | `ANM-UI-011` 180 ms; `ANM-UI-012` 140 ms; buttons `ANM-UI-003/004` |
| Sounds | `SFX-UI-014` enter, `SFX-UI-015` exit; music ducked −6 dB (attack 80 ms, release 200 ms) |
| Back behaviour | Back/Esc → Resume exact state; background back does nothing destructive |
| Edge cases | Focus loss auto-opens Pause and freezes playback; 250 ms pause debounce; armed Reset/Clear auto-cancels after 2 s; no program/dials lost on Resume |
| Accessibility | Focus lands on Resume; focus trap; Escape/Enter work; screen reader "Paused, room X, BUILD state"; reduced motion 120 ms fade; 150 % text scrolls |
| Analytics | `ANL-018 hint_used`, `ANL-020 rewind_used`, `ANL-021 clear_used`, `ANL-007 room_quit` |

### `SCR-SYS-02` — Settings

| Field | Content |
|---|---|
| Purpose | Audio, comfort, accessibility, controls reference, privacy/consent and credits |
| Requirement IDs | `REQ-023`, `REQ-024`, `REQ-027`, `REQ-031`, `REQ-032` |
| Preconditions | From Menu, Atlas or Pause |
| Layout | Panel 1280×920; left tabs/sections: **Audio**, **Accessibility**, **Controls**, **Privacy**, **About**; right content scrolls. Audio: Music/SFX/Haptics toggles + Music/SFX volume sliders (10 steps). Accessibility: Reduced Motion, High Contrast, Text Size 100 %/150 %, High-distinction colours, Haptics toggle, Captions always on. Controls: link to How to Play. Privacy: Privacy & Consent link, data summary. About: Credits & Licences, version, support. Menu context bottom: "Reset progress" secondary → `SCR-SYS-05` confirm |
| Elements | Tabs, toggles, sliders, labels, secondary buttons, back icon |
| States | Default; toggled; disabled while saving; reset-progress destructive confirm; 150 % text scrolls |
| Actions | Toggle/change → immediate apply + save debounce 300 ms (`ANL-028 setting_changed`); Privacy → `SCR-SYS-03`; How to Play → `SCR-SYS-06`; Credits → `SCR-SYS-04`; Reset progress → dialog → save reset → Boot |
| Animations in/out | `ANM-UI-009` toggle, `ANM-UI-010` tab, `ANM-UI-011/012` |
| Sounds | `SFX-UI-003/004` toggles, `SFX-UI-013` slider; `MUS-001` ducked |
| Back behaviour | Back → caller; changes saved |
| Edge cases | Slider drag debounced; keyboard `Space` toggles; 150 ms debounce on toggles; haptics off disables `HAP-*` instantly |
| Accessibility | Every control labelled with role/state; 96 px rows; focus order top→bottom; live text-size preview; screen-reader pass; independent toggles |
| Analytics | `ANL-028 setting_changed` with sanitised setting name/value category only |

### `SCR-SYS-03` — Privacy & Consent

| Field | Content |
|---|---|
| Purpose | Honest, granular analytics consent (default off); withdrawal; plain-language data summary |
| Requirement IDs | `REQ-027`, `REQ-032` |
| Preconditions | Settings, or optional card after first Room Complete (never before play) |
| Layout | Panel 960×820: title "Your privacy"; 3 bullets (what is collected: anonymous usage events + random install ID; never collected: name, email, location, contacts, ad ID; why: see where rooms are unclear); one toggle **Share anonymous usage data** (default off); **Save choice** (primary) and **Not now** (secondary, equal size/weight); links "Privacy policy" (system browser only from here) and "Withdraw / delete queued data" when on |
| Elements | Panel, bullets, consent toggle, primary/secondary buttons, links |
| States | First ask (off), granted, declined, withdrawn; offline allowed |
| Actions | Save choice → consent store (if granted `ANL-029 consent_changed` queued; if declined, stored locally, no event sent); Not now → off and return; Withdraw → queue cleared + local state updated |
| Animations in/out | `ANM-UI-011/012`, `ANM-UI-026` confirm check |
| Sounds | `SFX-UI-011`; no reward jingle for accepting |
| Back behaviour | Back = Not now/close (no change, fully playable) |
| Edge cases | Offline saved locally; no queue while off; Save double-tap 300 ms debounce |
| Accessibility | Toggle has ON/OFF text + shape; focus order bullets → toggle → Save → Not now; reject equal prominence; screen-reader text states default off |
| Analytics | Consent state local; `ANL-029 consent_changed` queued only after consent granted |

### `SCR-SYS-04` — Credits & Licences

| Field | Content |
|---|---|
| Purpose | Credit contributors, licences (fonts/audio/code), version/build, support contact |
| Requirement IDs | `REQ-032`, `LIC-*` (release-legal) |
| Preconditions | Settings / Menu footer |
| Layout | Panel 1100×900 scrollable: sections Game design & code, Art & animation, Music & sound, Fonts (Fredoka OFL 1.1; Nunito Sans OFL 1.1), Tools & packages, Support contact placeholder (filled before release), Version `vX.Y.Z (build N)` |
| Elements | Scrolling text list, back icon, expandable licence rows |
| States | Default; scroll; support mailto copy button only |
| Actions | Back → caller; copy support email (`SFX-UI-001`) |
| Animations in/out | `ANM-UI-011/012`, `ANM-UI-015` |
| Sounds | `SFX-UI-002` |
| Back behaviour | Back → caller |
| Edge cases | Long credits scroll; 150 % text wraps; offline credits available |
| Accessibility | Scroll list with screen-reader labels; focus returns to Credits row |
| Analytics | None |

### `SCR-SYS-05` — Dialog (error / storage / confirm / exit)

| Field | Content |
|---|---|
| Purpose | Plain-language modal for exit confirm, reset confirm, save failure, corrupted-save recovery, room-data error |
| Requirement IDs | `REQ-025`, `REQ-026`, `REQ-031` |
| Preconditions | Any trigger |
| Layout | Centred panel `AST-UI-011` 760×auto (max 560): icon (info/warning/storage), title, 1–3 lines body, 2 buttons side by side (primary left, secondary right) or 1 button |
| Elements | Panel, icon, title, body, buttons |
| States | Exit confirm ("Leave the Drift? Your place is saved."); Reset Room confirm ("Reset this room? Program and dials return to the start." Keep editing / Reset); Reset progress confirm ("Reset all progress?" Keep my progress / Reset); Save failed ("Progress is saved, but the file could not be written." Retry / Continue); Corrupted save ("We couldn't read your latest save. Your backup is safe." Restore backup / Back to Atlas); Room data error ("This room couldn't be opened." Retry / Back to Atlas) |
| Actions | Buttons route per state; safe dismiss; `ANL-030 error_logged` with sanitised `error_code` (including `save_failed`) |
| Animations in/out | `ANM-UI-011/012`; error icon static |
| Sounds | `SFX-UI-005/006`, `SFX-UI-009` soft error |
| Back behaviour | Back = safe secondary (Cancel/Stay/Continue) |
| Edge cases | 300 ms debounce; modal blocks gameplay; background keeps dialog; no raw error codes; never shows purchase/ad |
| Accessibility | Focus trapped with safe action focused; screen reader reads title/body/buttons; 48 dp; high contrast; 150 % text wraps with auto height |
| Analytics | `ANL-030 error_logged` with `error_code` (`save_failed`, `save_corrupt`, `room_data`, `dialog_exit`), sanitised, no PII |

### `SCR-SYS-06` — How to Play

| Field | Content |
|---|---|
| Purpose | Teach controls, command/object legend, zone snapshot rule, hints; replay tutorial prompts |
| Requirement IDs | `REQ-019`, `REQ-024`, `REQ-031` |
| Preconditions | Settings/Pause or tutorial skip |
| Layout | Panel 1280×920 with 3 tabs: **Controls** (diagram of program strip, direction buttons, Rotate, Run, Rewind, Speed + keyboard table), **Pieces & Rules** (`AST-UI-032` legend card + object sprites `AST-OBJ-001..017` with zone snapshot and bridge diagrams), **Tutorials** (list of `TUT-001..015` with room title + Replay card) |
| Elements | Tabs, schematics, legend card, object sprites, list rows, Replay buttons |
| States | Default; replaying tutorial (card-only coach overlay over dimmed panel) |
| Actions | Tab switch; Replay card; Back → caller |
| Animations in/out | `ANM-UI-010`, `ANM-UI-011/012` |
| Sounds | `SFX-UI-007`, `SFX-TUT-001` |
| Back behaviour | Back → caller |
| Edge cases | 150 % text scroll; diagrams use shape + label + text; no timers |
| Accessibility | Text alternatives for every diagram; keyboard-navigable tabs; screen-reader rule sentences; reduced motion no pulses |
| Analytics | None (`ANL-010 tutorial_step` only for first-time in-room prompts) |

### `SCR-PLAY-01` — Room Intro Card

| Field | Content |
|---|---|
| Purpose | Orient the player: room number/title, one-line goal, new object icons, program length hint |
| Requirement IDs | `REQ-010`, `REQ-012`, `REQ-018` |
| Preconditions | Room load from Atlas/Continue/next |
| Layout | Full-screen scrim over dimmed board; centred card `AST-UI-014` 820×420: "Chapter N · Room K of 6", room title, one-line goal ("Land every pod, light every switch and finish on the beacon"), 1–4 object icons (`AST-OBJ-001..017`), tiny input hint ("Set up to 8 gravity commands, rotate dials, then press Run"), Continue button + Skip after 0.8 s (auto-advance 2.4 s or tap; off in reduced motion) |
| Elements | Card, title, goal, object icons, Continue |
| States | Default; loading ("Unrolling the map…" ≤0.8 s); final room goal line "Dock three pods, light Switch S1, wake the Axis Core and reach the Beacon" |
| Actions | Continue/tap → `SCR-PLAY-03` on_enter beat (if any) else BUILD; `ANL-005 room_start` at first entry; `ANL-008 chapter_start` on chapter's first room |
| Animations in/out | `ANM-PLAY-006`; `ANM-UI-030` room fade |
| Sounds | `SFX-UI-005/006`; chapter music `MUS-003/005/007/009` starts |
| Back behaviour | Back = Continue |
| Edge cases | Double tap 300 ms debounce; 150 % text auto height + scroll; reduced motion no auto-advance |
| Accessibility | Screen reader reads room title, goal, object names; Continue focused; all info on-screen |
| Analytics | `ANL-005 room_start`, `ANL-008 chapter_start` |

### `SCR-PLAY-02` — Puzzle Room + HUD

| Field | Content |
|---|---|
| Purpose | Core play: arrange a gravity program and dials, press Run, watch bodies settle, read diagnostics, adjust, complete |
| Requirement IDs | `REQ-001..REQ-018`, `REQ-022..REQ-024`, `REQ-028`, `REQ-031` |
| Preconditions | Room Intro complete, no blocking overlay |
| Layout | Board: 20×12 cells at 80 px = 1600×960 centred (x 160–1760, y 60–1020), layered parallax environment behind/around, board lane calm. **HUD top band:** Undo top-left (112×112 `AST-UI-003` + `AST-UI-020-undo`); Hint bulb `AST-UI-017` (112×112) and Pause (112×112) top-right with 24 px gaps. **Gravity Step Track** `AST-UI-024` (1024×128) floats top-centre above the board, visible in every room during BUILD/RUN: shows up to 16 micro-step notches, current step marker, command-boundary ticks; hides while a result chip is showing. **Right toolbar** (lower-right thumb arc): Rotate dial button `AST-UI-004` (128×128, visible when a Dial is selected or focused), Rewind `AST-UI-007` (112×112, visible after a run and during a run), Run lever `AST-UI-005` (176×176, replaces with Speed chip `AST-UI-006` 128×128 during a run). **Program strip** `AST-UI-023` bottom-centre/left (auto-width 720–1120 px, 152 px tall, above safe bottom): 8 slots (`AST-OBJ-014` empty/filled) each 96×96 with 12 px gaps, filled slots show arrow tile `AST-OBJ-015-D/U/L/R`; header row: four direction buttons (112×112, can sit left of strip or as a small keypad next to it in thumb reach) + Clear icon (112×112). **Result chip** `AST-UI-025` 560×96 at board top-centre (replaces step track while showing): variants `incomplete`, `goal_unmet`, `turbulence`, `complete`; text examples "Still to do: dock Pod P1", "Still to do: Switch S1 off", "Still to do: Flip not at Beacon", "Too much turbulence — try fewer moves", "Complete! World awake — <title>". **World overlays:** Dials (`AST-OBJ-011-N/E/S/W`), Gravity Zone arrows (`AST-OBJ-010-N/E/S/W`), selection ring `AST-UI-016`, Flip direction badge on Flip, tether bridge beams `AST-OBJ-009`, docked pads `AST-OBJ-004-docked` |
| Elements | Board tiles/objects, bodies, dials, zones, 8 program slots, 4 direction buttons, Clear, Rotate, Run lever, Speed chip, Rewind, Undo, Hint, Pause, step track, result chip, tooltips, tutorial overlay `SCR-TUT-01` |
| States | `SYS-003` BUILD (editable; Run lever; Rotate visible on Dial selection); `SYS-004` PUSHING (Speed chip ×1/×2/×4 + hold; edits disabled; bodies tumble; ripples; step track advances; command boundaries hold 120 ms); `SYS-005` RESULT (chip + rewind; auto-rewind 1.6 s+400 ms on incomplete); `SYS-006` WORLD_CHANGE (vignette); goal complete → `SCR-PLAY-04` (or Final Choice) |
| Actions | `CTRL-01..14` per `mechanics.md` §2; slot select/set/delete/clear/undo/dial rotate emit edit feedback; Run → `ANL-014 run_started`; result → `ANL-015 reaction_result`; Rewind → `ANL-020`; Clear → `ANL-021`; Hint → `ANL-018`; Undo → `ANL-019`; exits → `SCR-PLAY-04`/`SCR-PLAY-06` |
| Animations in/out | All `ANM-OBJ-*`, `ANM-CHAR-*`, `ANM-VFX-*`, `ANM-CAM-*`, `ANM-AMB-*`, `ANM-UI-017/018/019/024/025/028`; room fade `ANM-UI-030` |
| Sounds | Chapter music base + melody `MUS-003..010`; all `SFX-OBJ-*`, `SFX-CHAR-*`, `SFX-VFX-*`, `SFX-UI-*` per event |
| Back behaviour | Back/Esc closes top popup first; else opens Pause (`SCR-SYS-01`); during a run playback freezes; never discards program or dial orientations |
| Edge cases | Rapid taps debounced 80 ms; 1 buffered command during 120 ms arrow drop/snap; multi-touch slot + direction allowed; 4:3/21:9 safe area keeps toolbar/strip inside; focus loss auto-pauses; 150 % text enlarges slots/labels/result chip, legend hides first; direction buttons disable once 8 slots are full (unless overwriting) |
| Accessibility | All controls ≥96 px (Run 176 px); keyboard-only play (`mechanics.md` §2); screen-reader announces selected slot, direction tile, dial orientation and linked zones, Flip direction badge, result chip; reduced motion: static cell-step bodies with direction arrows, no tumble/ripple/camera, instant state frames; high contrast thickens outlines + colour-blind-safe palette; sound-off complete; photosensitivity limits per `accessibility-localization.md` |
| Analytics | `ANL-005`, `ANL-006`, `ANL-007`, `ANL-010`, `ANL-012 command_set`, `ANL-013 dial_rotated`, `ANL-014 run_started`, `ANL-015 reaction_result`, `ANL-018 hint_used`, `ANL-019 undo_used`, `ANL-020 rewind_used`, `ANL-021 clear_used`, `ANL-025 auto_hint_shown` |

### `SCR-PLAY-03` — Story Beat Overlay

| Field | Content |
|---|---|
| Purpose | Deliver 2-line story beats, skippable and replayable |
| Requirement IDs | `REQ-020`, `REQ-021`, `REQ-024` |
| Preconditions | Authored beat trigger (on_enter / on_complete / on_exit), Journal replay, chapter card flow |
| Layout | Bottom lower-third plate `AST-UI-030` 1500×220 (8 % bottom margin, inside safe area): speaker medallion 96 px `AST-UI-019-*` (or chapter emblem for Narrator) + speaker name chip + two lines of 36 px Fredoka/Nunito text (left-aligned, max 2 lines); top-right Skip chip (after 0.5 s) + progress numeral; dim world 35 % (playback paused); tap anywhere after 0.5 s advances |
| Elements | Plate, medallion, speaker label, line 1, line 2, Skip chip |
| States | Entering (0–500 ms, skip disabled), readable, exit; replay mode (no save change) |
| Actions | Tap/Skip/Space/Enter → next/close (`SFX-UI-012`); first display marks `narrative.beats_seen[]`; fires `ANL-022 story_completed` when finished or `ANL-023 story_skipped` if skipped |
| Animations in/out | `ANM-PLAY-001` in 200 ms, `ANM-PLAY-002` out 160 ms |
| Sounds | `SFX-UI-012` advance; soft speaker motif (`SFX-CHAR-*` 60 % mix), no VO |
| Back behaviour | Back = Skip/Advance after 0.5 s; before 0.5 s ignored |
| Edge cases | Long line wraps; at 150 % plate grows to 300 px; rapid taps 300 ms debounce; chapter openers/closers chain without dropping; background pauses auto-advance (off in reduced motion) |
| Accessibility | Captions always on; speaker name + medallion labelled; Skip ≥96×96; auto-advance 4.5 s in full motion only; reduced motion never auto-advances |
| Analytics | `ANL-022 story_completed`, `ANL-023 story_skipped` |

### `SCR-PLAY-04` — Room Complete

| Field | Content |
|---|---|
| Purpose | Warm, clear closure; save progress; offer next step |
| Requirement IDs | `REQ-016`, `REQ-018`, `REQ-021` |
| Preconditions | COMPLETE run + world-awake vignette (non-final rooms) |
| Layout | Scrim over settled awakened room; centred card `AST-UI-014` 880×560: check-compass rune, "World Awake" Heading, room title, truthful summary lines: "Story beat saved to Journal" (if new), "Landmark awake: <name>" (awake-n/24), optional **Clean Program** tag (0 hints, 0 Clears, exactly 1 Run); **Next Room** primary (or **Chapter Card** on room 6), **Replay Beat** secondary, **Atlas** text button. No stars, scores, coins, timers or percentages |
| Elements | Card, rune, title, summary, buttons, `ANM-UI-022` stamp |
| States | Default; Clean Program variant; chapter-final variant; LVL-04-06 does not use this card (Final Choice instead) |
| Actions | Next Room → `SCR-PLAY-01` next room (`ANL-006 room_complete` fired at run completion before overlay); Replay Beat → `SCR-PLAY-03`; Atlas → Gravity Atlas |
| Animations in/out | `ANM-PLAY-007` 1800 ms timeline; `ANM-VFX-009`; `ANM-UI-022`; reduced motion static card 400 ms fade |
| Sounds | quiet dip 200 ms → `SFX-VFX-007` room chord + `SFX-UI-010` stamp; `MUS-012` stinger |
| Back behaviour | Back = Next Room/Chapter Card |
| Edge cases | Double tap Next 300 ms debounce; save failure → `SCR-SYS-05` Retry/Continue; rooms not replayed from this card at launch |
| Accessibility | Focus on Next Room at 1.4 s (immediate in reduced motion); summary read by screen reader; Clean Program has text + badge shape; 150 % card grows/scrolls |
| Analytics | `ANL-006 room_complete` (with local hints/clears/runs as aggregate params) |

### `SCR-PLAY-05` — Hint Popup

| Field | Content |
|---|---|
| Purpose | Free 3-tier solver hint with dial/program highlight |
| Requirement IDs | `REQ-017`, `REQ-019`, `REQ-031` |
| Preconditions | Hint pressed or auto-assist/3-run nudge (BUILD only) |
| Layout | Right-side card `AST-UI-011` 640×auto (max 720) docked above the program strip/toolbar, 24 px margin: title "Hint" + tier pips (3 symbols), tier text (body 28 px), highlighted action line ("Rotate Dial D1 once clockwise; set Slot 1 to Right"), buttons **Show me** (Tier 3 only: closes popup, pulses target dial/slot/direction button for 2.5 s), **Next hint** (if tier <3), **Close**. Does not dim the board; editing locked while open |
| Elements | Card, pips, text, action chip, buttons |
| States | Tier 1 / 2 / 3; auto-assist variant (bulb pulse + one-line Tier 1 toast; tapping bulb opens popup); tier 3 already shown: Show me only; no-solution fallback (authored Tier 1/2 only, logs error) |
| Actions | Next hint → advances tier (`ANL-018 hint_used` with tier); Show me → highlight; Close/Back → resume BUILD; solver re-evaluates from current program + dial orientations on open |
| Animations in/out | `ANM-UI-011/012`; `ANM-UI-017` bulb; highlight ring `ANM-UI-018` |
| Sounds | `SFX-TUT-001` appear, `SFX-TUT-002` tier 3 |
| Back behaviour | Back = Close |
| Edge cases | Auto-assist deferred if another popup open; rapid Next 250 ms debounce; hint text recomputed after edits/Undo; never blocks input once closed |
| Accessibility | Focus trapped; 150 % text scrolls; pips text "Hint 1 of 3"; Show me uses ring + arrow, not only glow; screen reader reads full hint and target |
| Analytics | `ANL-018 hint_used` with `tier` (1–3), `auto`; auto pulse `ANL-025 auto_hint_shown` |

### `SCR-PLAY-06` — Final Choice

| Field | Content |
|---|---|
| Purpose | Present RESTORE GRAVITY and HOLD THE FLIP with equal prominence; accept an explicit, unhurried choice |
| Requirement IDs | `REQ-029`, `REQ-020`, `REQ-031` |
| Preconditions | LVL-04-06 COMPLETE run and world-awake vignette; Axis Heart turning |
| Layout | Full-screen cosmic Axis chamber backdrop (Axis Heart turning behind); prompt plate `STB-033` lines top-centre; two equal cards `AST-UI-028-restore` and `AST-UI-028-hold` side by side (each 640×460, identical size/typography/button style, 48 px gap): card title (**Restore Gravity** / **Hold the Flip**), description (`choice.restore.desc` / `choice.hold.desc`), equal **Choose** primary button inside each card; below both: "Not yet — stay a little longer" secondary. Selecting a card shows outline, then inline confirm "Confirm: Restore Gravity?" [Confirm] [Back]. No timer, no close X |
| Elements | Prompt plate, two cards, descriptions, equal primary buttons, defer button, inline confirm |
| States | Default (neither selected); card selected; confirm pending; confirming (300 ms transition); resumed after Not yet shows same state |
| Actions | Card Choose → select; Confirm → `ANL-026 final_choice_made` with `choice` (`RESTORE`/`HOLD`), saves `narrative.final_choice`; Not yet/Back → overlay closes, returns to Axis Heart doorway with no state change |
| Animations in/out | `ANM-PLAY-003` cards in (stagger 120 ms, equal), `ANM-PLAY-004` confirm transition, `ANM-UI-029` equal highlight idle (disabled in reduced motion), `ANM-VFX-011/012` on confirm only |
| Sounds | quiet dip 200 ms into `MUS-014`; `SFX-VFX-009` confirm; no default option jingle |
| Back behaviour | Back = Not yet (defer), never selects |
| Edge cases | Spam taps 300 ms debounce; background pauses music; save failure on confirm → `SCR-SYS-05` Retry/Continue, choice stays pending; buttons never differ in size/contrast |
| Accessibility | Focus starts on "Not yet" then cards in reading order so no accidental choice; cards are labelled groups; descriptions read fully; 150 % text cards grow/scroll equally; reduced motion static cards + 200 ms fade; colour not used to prefer either |
| Analytics | `ANL-026 final_choice_made`; `ANL-027 epilogue_complete` from `SCR-PLAY-07` Continue |

### `SCR-PLAY-07` — Chapter / Epilogue Card

| Field | Content |
|---|---|
| Purpose | Chapter opener/closer milestone cards and epilogue text cards |
| Requirement IDs | `REQ-018`, `REQ-020`, `REQ-029` |
| Preconditions | Chapter start (before first room intro), chapter finish (after sixth Room Complete + closer beat), or after Final Choice confirm |
| Layout | Full-screen illustrated backdrop per chapter/epilogue (`AST-MAP-002..005` landmark + chapter `AST-ENV-*`; epilogues use `AST-VFX-015/016` still). Centred: chapter emblem `AST-UI-018` (160 px) or epilogue emblem `AST-UI-019-flip`, kicker ("Chapter 2" / "Epilogue"), title (Heading 56 px: chapter title or "The World Right Way Up" / "The Quiet Orbit"), 1–2 epilogue summary lines, Continue primary (openers auto-advance 2.8 s or Continue; epilogue Continue visible from 1.8 s) |
| Elements | Backdrop, emblem, kicker, title, body, Continue |
| States | Chapter opener; chapter closer; epilogue RESTORE; epilogue HOLD; post-game hint; all-complete |
| Actions | Continue/Skip (after 0.5 s on openers) → next flow; epilogue Continue → Gravity Atlas (`ANL-027 epilogue_complete`, `final_choice` already saved); fires `ANL-008 chapter_start` on openers and `ANL-009 chapter_complete` on closers |
| Animations in/out | `ANM-UI-024` emblem reveal, `ANM-PLAY-005` epilogue reveal, `ANM-VFX-010/011/012`, `ANM-UI-030` fade |
| Sounds | `MUS-013` chapter theme; `MUS-015` RESTORE epilogue; `MUS-016` HOLD epilogue; `SFX-VFX-010` epilogue bloom |
| Back behaviour | Opener/closer: Back = Continue; epilogue: Back ignored (Continue only) |
| Edge cases | Auto-advance off in reduced motion; double tap 300 ms; 150 % text wraps/scrolls; closer beat plays as normal `SCR-PLAY-03` overlay before card, so nothing is skipped unseen |
| Accessibility | Kicker/title/body read by screen reader; Continue ≥96 px; backdrop illustration alt summary; reduced motion static emblem/vista, 300 ms fade |
| Analytics | `ANL-008 chapter_start`, `ANL-009 chapter_complete`, `ANL-027 epilogue_complete` |

### `SCR-PLAY-08` — Companion Card

| Field | Content |
|---|---|
| Purpose | Celebrate and introduce Tessa (after LVL-01-06) or Mossback (after LVL-02-06) joining Flip |
| Requirement IDs | `REQ-012`, `REQ-020`, `REQ-021`, `REQ-031` |
| Preconditions | World-awake beat after LVL-01-06 COMPLETE (Tessa) or LVL-02-06 COMPLETE (Mossback) |
| Layout | Centred card `AST-UI-014` 860×620: ribbon banner `AST-UI-027` + companion medallion `AST-UI-019-tessa/mossback` (128 px) + portrait `AST-CHAR-002/003` (160 px), title ("Tessa Joins the Drift" / "Mossback Joins the Climb"), 2-line character line ("Tessa knows every rope, kite and shortcut in the Upside-Down Village — and she is not letting you cross the Drift alone." / "Mossback can feel a bridge settle from a mile away — and they insist on coming along."), tiny companion sound badge, Continue primary (enabled after 0.5 s); ribbon stamp `ANM-UI-020` plays once |
| Elements | Card, ribbon, medallion, portrait, title, character text, Continue |
| States | Tessa / Mossback variants; replayed from Journal (no stamp burst, Continue immediate) |
| Actions | Continue/Space/Enter → close, set `narrative.companions.*`, resume BUILD; journal entry added (`ANL-016 companion_met` on first meet) |
| Animations in/out | `ANM-UI-011` 220 ms, `ANM-UI-020` stamp 300 ms, `ANM-UI-021` medallion glow (static in reduced motion), `ANM-UI-012` close |
| Sounds | quiet dip 200 ms → `SFX-CHAR-008` Tessa motif or `SFX-CHAR-012` Mossback motif + `SFX-VFX-005`; `SFX-CHAR-007` kite gust layer for Tessa or `SFX-CHAR-011` hop layer for Mossback |
| Back behaviour | Back = Continue (after 0.5 s) |
| Edge cases | Incoming beats queue behind card; save at Continue; rapid taps 300 ms; 150 % text card grows to 760 px and scrolls |
| Accessibility | Focus on Continue after 0.5 s; all text on-screen; medallion labelled; reduced motion no stamp bounce/glow; screen reader reads title + character line |
| Analytics | `ANL-016 companion_met` fired once per companion |

### `SCR-TUT-01` — Tutorial Coach

| Field | Content |
|---|---|
| Purpose | Teach one idea in context with highlight, hand/arrow, skip and gentle wrong-input nudge |
| Requirement IDs | `REQ-012`, `REQ-019`, `REQ-031` |
| Preconditions | First entry into an authored tutorial trigger when `narrative.tutorial_seen[]` lacks the `TUT` ID (or replayed from How to Play) |
| Layout | Non-modal overlay: highlight ring `AST-TUT-003` around target slot/direction button/dial/zone/object/control (96 px+), hand `AST-TUT-001` or arrow `AST-TUT-002` pointing, coach bubble `AST-UI-029` on the opposite side of the target (never covering the Run lever or program strip keypad), exact prompt text from `mechanics.md` §6 (≤80 chars), Skip chip top-right; prompts wait for the taught action |
| Elements | Bubble, highlight ring, hand/arrow, prompt text, key-label chip on desktop, Skip chip |
| States | Showing; completed (ring fades, `SFX-TUT-002`); skipped (same, added to `tutorial_seen`); wrong input (nudge `ANM-TUT-004`, prompt stays); replay (card only) |
| Actions | Complete taught action → advance/close; Skip → mark seen, close; wrong input → nudge; no other input blocked |
| Animations in/out | `ANM-TUT-001..006` |
| Sounds | `SFX-TUT-001` appear, `SFX-TUT-002` complete; prompts also textual |
| Back behaviour | Back = Pause (prompt stays pending and reappears on resume) |
| Edge cases | Target not yet visible → ring hides, arrow points off-screen direction; multiple prompts queue one at a time; skipping never blocks progress; returning player skips by default |
| Accessibility | 150 % text bubble grows/wraps; keyboard key labels replace hand on desktop; sound-off static ring + arrow; reduced motion static ring + arrow; screen reader announces prompt; Skip ≥96 px |
| Analytics | `ANL-010 tutorial_step` with `tut_id`, `action` (shown/completed/skipped); `ANL-011 tutorial_complete` when first 10 rooms' prompts are seen |

---

## 3. System UI rules

- **Main menu:** 4 primary actions maximum (Play/Continue, Gravity Atlas, Chain Journal, Settings); Play/Continue is the largest (560×112); chapter/progress caption visible; settings/sound reachable in one place; primary actions in the lower half; no first-launch ad/purchase/rate prompt. First-launch sequence: `STB-001` prologue → `STB-002` CHP-01 card → `SCR-PLAY-01` LVL-01-01. Consent card offered only after first Room Complete and fully declinable.
- **Back/navigation:** Android Back / desktop Esc closes the top popup first, then returns to the parent screen; in BUILD it opens Pause; during a run it opens Pause and freezes the current command/micro-step without discarding the program; Exit confirm from Main Menu; Back during Final Choice = "Not yet".
- **Rapid taps:** navigation/popup/Continue/Next/Confirm/choice buttons debounce ≥300 ms (settings toggles 150 ms; hint Next 250 ms; direction/slot/dial 80 ms with repeat after 350/160 ms); room-complete save idempotent by room ID; no purchase/claim buttons exist.
- **Lifecycle:** focus loss/background auto-pauses (`SYS-009`), freezes command and micro-step playback, program and dial state, ducks/mutes audio (−6 dB attack 80 ms; release 200 ms), saves completed progress; resume restores exact step; no timers punish while paused.
- **Popup/system rules:**

| Popup / system | Rule |
|---|---|
| Rate prompt | N/A — not implemented; no store rating prompt. |
| Consent / privacy | Analytics-only, default off, granular, reject = accept, reopen from Settings; no content blocked. |
| Parent gate | N/A — no purchases, external purchase links, ads or social features; privacy-policy link opens only from `SCR-SYS-03` via system browser. |
| Ad offers | N/A — no ads. |
| Offline / error | Friendly plain-language dialog with Retry/Continue where possible; never raw error codes; `ANL-030 error_logged` sanitised. |
| Rapid taps / double click | ≥300 ms debounce on navigation/confirmation; idempotent room-complete save; buttons disabled while save writes (≤150 ms). |
| Toast / tooltip | Never blocks input; auto-dismiss 2.4 s (4 s for 150 % text); accessible announcement; static in reduced motion. |
| Companion Card / Story | Pause playback and input; no auto-advance for Companion Card; Story auto-advance 4.5 s only in full motion; never blocks Pause. |
| Reset Room / Clear | Pause Clear arms for 2 s ("Tap again"); Reset Room arms for 2 s or uses dialog; both never discard completed-room progress. |

---

## 4. Visual identity and 2.5D look

- **Five adjectives:** weightless, luminous, whimsical, handcrafted, hopeful.
- **Six reference images in words (mood board):** (1) a dusk-lavender sky crowded with floating island undersides, warm lantern-lit houses hanging from ropes, kites trailing between them; (2) Flip, a tiny indigo round creature with a glowing cyan gyroscope ring and a gold scarf, pressing a crystal beacon while a golden ribbon of gravity curls behind; (3) a deep emerald forest where trees grow horizontally from cliff walls and a bright waterfall streams upward into a cloud; (4) an immense luminous sea floating above a little harbour, its water curtain hanging down among glass buoys and coral lamps; (5) an indigo twilight city of towers tilted at right angles around a colossal golden axis ring with coral-lit windows; (6) two epilogue vistas — the world right way up with Vael the gentle sky-whale rising among golden ribbons, or the quiet orbit with each region resting contentedly in its own direction under a level four-way ring of light.
- **Shape language:** rounded floating-island slabs with glowing undersides and hanging roots; tilted towers with round porthole windows; chunky brass compass rings and orbit bands; rounded capsules (pods), glass spheres (buoys/orbs), chunky rounded-square command tiles with embossed arrows; Flip's gyroscope ring + trailing scarf; Tessa's kite diamonds and rope loops; Mossback's round shell + leaf-shaped glider ears; The Warden's inverted-teardrop coat + halo of small orbs.
- **Materials:** soft indigo stone, warm oak and rope, brass compass plates, glowing cyan crystal, translucent amber glass barriers, iridescent floating water, moss and mushrooms for the Falling Forest, enamel and glass floats for the Hanging Ocean, coral-lit slate for the Broken City.
- **Line weights:** 4 px `#0C1024` outer outline on characters, bodies, mechanisms, panels and buttons; 2 px inner contour for depth; arrow glyphs and zone chevrons 6 px at 80 px cell scale.
- **Lighting:** fixed key light from **top-left at 45°**; cool ambient fill bottom-right; every object has a lit top-left edge highlight and shaded bottom-right edge; local glow for gravity ripples, zone arrows, bridges, dials, beacons, Core and Axis rings only and never washing out glyphs; soft contact shadow grounding under every body and object on the board.
- **Characters:** strong silhouettes readable at 40–224 px tall; Flip is a round ringed creature with scarf, Tessa a rope-rigger with goggles and kite spool, Mossback a round mossy glider-beast with leaf ears, The Warden a tall haloed keeper with a compass gauntlet.
- **World progression:** each chapter has distinct palette/architecture and visibly accumulates awake landmarks on the Gravity Atlas; regions are summarized in §4 table below.

- **2.5D look system (mandatory application; `modules/art-and-asset-pipeline.md` §3):**

| Rule | Gravity Flip specification |
|---|---|
| Faux lighting | Key from top-left 45°; lit highlight `#F0FDFF` on top/left edges; shadow edge `#0C1024` on bottom/right; consistent across sprites, backgrounds, UI and VFX. |
| Bevels and extrusion | Primary/Run buttons 10 px; secondary/icon/tool/dial buttons 8 px; panels 6 px; popups/cards 8 px; command/arrow tiles and dials 8 px. Top highlight 2 px `#F0FDFF` at 60 %; side/bottom lip 2–3 px `#0C1024` at 55 %; button bottom lip uses accent-dark. |
| Layered depth | Every sprite uses 3 layers minimum (back shadow, body gradient, inner highlight/detail) plus optional rim light; characters 4 layers (contact shadow, body, inner detail, rim). |
| Soft drop shadows | E0 none; E1 `0 6px 12px rgba(6,9,22,0.35)`; E2 `0 12px 24px rgba(6,9,22,0.45)`; E3 `0 16px 32px rgba(6,9,22,0.50)`; cast down-right matching the light. No flat harsh shadow as only depth cue. |
| Gradients and gloss | 2–3 stop gradients: body top-left lighter, bottom-right darker; soft specular oval at 25–35 % opacity on glossy brass/glass; flat fill only tiny icons/particles. |
| Ink and outline | 4 px `#0C1024` outer outline with rounded joins; 2 px darker inner contour on characters and large panels. |
| Perspective cues | 3° tilt on pressable buttons/cards; top face 8 % taller on tiles and command plaques; squash perspective on Atlas node pins; no vanishing-point camera in UI. |
| Texture and material | 3 % grain overlay on backgrounds; faint brushed-metal lines on brass; oak grain on wood; slate gradients on painted stone; glow local and never text-obscuring. |
| Parallax and atmosphere | Far 0.15, mid 0.40, near 0.80, foreground 1.20 (`ANM-AMB-001..016`); background layers desaturate 20 % behind the board; interactive bodies/objects always on the gameplay layer with top-edge highlight and contact shadow. |
| Pressed / raised feel | Buttons look raised by bevel height, travel down exactly that many px on press in ≤80 ms (shadow shrinks, highlight dims), spring back 160 ms with 6 % overshoot (`ANM-UI-003/004`). |
| UI depth stack | E0 flat labels/icons; E1 HUD chips, toasts, step track, result chip; E2 panels, popups, dialogs, program strip; E3 modal overlays (Final Choice, Companion Card, Room Complete, Pause) with shadow E3; toasts E1 above HUD but below modals. |
| Consistency guard | Every visual prompt in `asset-engine.md` repeats the 5 adjectives, 45° top-left light, bevel px, 4 px `#0C1024` outline, 2–3 stop gradient, soft shadow and palette tokens; review rejects off-style assets. |
| Accessibility guard | Depth never carries meaning alone; flat/high-contrast fallback removes bevel gloss and grain, thickens outlines, uses colour-blind-safe palette + shapes; reduced motion removes tilt/travel/bounce/parallax; contrast ratios in §5 hold with and without depth layers. |

---

## 5. Colour tokens

Base palette (calm; reward-hit colours are owned by `reward-map.md` §1 and are never resting UI colours):

| Token | Hex | Usage | Contrast check (computed WCAG 2.2 relative luminance) |
|---|---|---|---|
| `bg-deep` | `#0C1024` | App background, letterbox, scrim base | — |
| `bg-panel` | `#151C3A` | Panel/screen background | text-primary 15.1:1; text-secondary 10.3:1 |
| `surface` | `#1F2A52` | Cards, tiles, program slots | text-primary 12.6:1; text-secondary 8.6:1 |
| `raised` | `#2B3A6E` | Raised buttons/cards top gradient | text-primary 9.8:1 |
| `border` | `#5C71A8` | Panel/dialog border (non-text boundary ≥3:1) | on bg-deep 3.9:1; on bg-panel 3.5:1 |
| `text-primary` | `#F4F2FF` | Titles, body, numerals | on bg-deep 17.0:1; on bg-panel 15.1:1 |
| `text-secondary` | `#C4CAE8` | Captions, labels | on bg-deep 11.6:1; on bg-panel 10.3:1 |
| `disabled-text` | `#8E98BC` | Disabled text (never <4.5:1) | on bg-deep 6.6:1; on bg-panel 5.9:1 |
| `disabled-fill` | `#151C3A` | Disabled button fill with border `#3D4C6A` | label 5.9:1 |
| `accent-cyan` | `#4FD8FF` | Gravity energy, Flip ring, primary accent | on bg-deep 11.3:1; on-accent `#062231` 9.8:1 |
| `accent-gold` | `#FFC857` | Axis machinery, Run knob, dials, highlights | on bg-deep 12.2:1; on-accent `#1A1206` 12.0:1 |
| `accent-violet` | `#A98BFF` | Tether orbs, zones, milestones | on bg-deep 7.0:1 |
| `accent-coral` | `#FF8A73` | Rescue pods, warnings-free warmth, Broken City windows | on bg-deep 8.2:1; on-accent `#1F0C06` 8.2:1 |
| `accent-mint` | `#6EF0B0` | Falling Forest life, success, check runes | on bg-deep 13.2:1 |
| `success` | `#6EF0B0` | Positive confirmations, check runes | on bg-deep 13.2:1 |
| `warning` | `#FFB454` | Warnings, hint bulb caution | on bg-deep 10.7:1 |
| `error` | `#FF7A7A` | Error text/icons (always paired with icon + text) | on bg-deep 7.5:1 |
| `focus-ring` | `#9FE8FF` | Keyboard/touch focus ring (3 px) | on bg-deep 13.9:1 |
| `selected` | `#FFE59A` | Selected outline/tint | on bg-deep 15.2:1 |
| `pressed` | `#D99F2E` | Pressed lip for primary buttons | with on-gold text `#1A1206` 7.9:1 |

**Command / object / direction visual contract (colour is never the only signal):**

| Type | Standard colour | Colour-blind-safe variant | Shape / glyph / label backup | Pattern backup | Name label |
|---|---|---|---|---|---|
| Flip | Indigo `#2B2F6E` + cyan ring `#4FD8FF` | `#F0E442` + `#56B4E9` ring | Round body + glowing ring + scarf + direction arrow badge | Ring arrow direction | "FLIP" |
| Gravity Crate | Oak `#C9935B` | `#9A6B3A` | Crate + brass corners + downward-chevron stencil | Corner brackets | "CRATE" |
| Rescue Pod | Coral `#FF8A73` | `#E69F00` | Rounded capsule + porthole + parachute cap | Porthole ring | "POD" |
| Dock Pad | Gold `#FFC857` | `#F0E442` | Landing ring + four guide prongs | Inward arrows | "DOCK" |
| Gravity Switch | Cyan `#4FD8FF` on / indigo off | `#56B4E9` | Wall pad + crystal core + orbit ring | Crystal star | "SWITCH" |
| Axis Gate | Gold + indigo `#5C71A8` | `#E69F00` + `#8A94AD` | Crossed orbit bars closed / slid aside open | Orbit bars | "GATE" |
| Fragile Barrier | Amber `#FFC857` | `#E69F00` | Glass lattice panel in brass frame / rounded shards | Lattice diamonds | "FRAGILE" |
| Tether Orb | Violet `#A98BFF` | `#CC79A7` | Orb + brass orbit band + link mark | Band + link ring | "TETHER ORB" |
| Attractor Bridge | Cyan→violet `#4FD8FF`→`#A98BFF` | `#56B4E9`→`#CC79A7` | Braided beam + end nodes | Braided threads | "BRIDGE" |
| Gravity Zone | Violet tint `#A98BFF` | `#CC79A7` | Large chevron pointing N/E/S/W + corner compass ticks | Arrow direction | "ZONE ↑/→/↓/←" |
| Axis Dial | Brass `#FFC857` | `#E69F00` | Compass dial + pointer + 4 sockets | Pointer orientation | "DIAL N/E/S/W" |
| Goal Beacon | Cyan + gold | `#56B4E9` + `#E69F00` | Brass tripod + crystal orb + halo | Halo ring | "BEACON" |
| Axis Core | Gold + coral `#FFE066`/`#FF8A73` | `#F0E442` + `#E69F00` | Golden axis ring + heart crystal + orbit beads | Ring + heart | "AXIS CORE" |
| Command tiles D/U/L/R | Cyan rim + indigo `#4FD8FF`/`#1F2A52` | `#56B4E9`/`#0C1024` | Tile + big embossed arrow pointing Down/Up/Left/Right | Arrow silhouette | "DOWN/UP/LEFT/RIGHT" |

**Reward-hit colours** (`reward-map.md` §1) escalate Tick `#4FD8FF→#C9F4FF` → Spark `#6FA8FF→#C9DFFF` → Chain `#FFC857→#FFE9B0` → Payoff `#FFE066→#FFFFFF` (≤25 % of screen) → Milestone `#A98BFF→#E6DBFF` + `#4FD8FF`. They never replace base tokens for resting UI.

**Colour-blind / high contrast:** Settings → "High-distinction colours" switches gameplay body/object/direction fills to the colour-blind-safe column above while keeping all shapes/glyphs/labels; High Contrast mode raises text/background contrast, thickens outlines to 6 px, removes background grading behind the board and disables parallax tinting. All checks pass protanopia, deuteranopia and tritanopia simulation (`accessibility-localization.md`).

---

## 6. Typography

| Role | Family | Licence | Fallback | Weight | Size/line at 1080p | Notes |
|---|---|---|---|---|---|---|
| Display / titles / numerals | **Fredoka** (variable rounded display; `AST-FONT-001`) | SIL OFL 1.1 (verify + record `LIC-001`) | Nunito / Noto Sans | 500–700 | Title 64/76; Heading 40/50; Chapter Title 56/68; Label/Numeral 44/50 | Tabular lining numerals for slot numbers, step labels and summary counts; rounded terminals fit the weightless celestial tone. |
| Body / UI labels | **Nunito Sans** (`AST-FONT-002`) | SIL OFL 1.1 (verify + record `LIC-002`) | Segoe UI / Noto Sans | 400–700 | Body 28/38; Caption 22/30; Button 30/38; Small label 24/32 | High x-height; all sizes ≥22 px at 1080p. |

- **Minimum body text:** 22 px at 1080p (Caption); story lines 36/46; hint text 28/38. **Text size setting:** 100 % / 150 % scales all text (Caption 22→33, Body 28→42, Button 30→45, Title 64→96; command slot labels 24→34 and wrap to 2 lines; step numerals 20→28). Layouts tested at both; buttons grow vertically, never lose labels.
- **Outlines/shadows on text:** only 2 px `#0C1024` drop shadow at 0/2 px for text over world backgrounds; never outline body copy; numerals/labels on tiles sit on the tile surface (contrast verified), not directly over scenery.
- **Number formatting:** slot indices 1–8 and step counts show plain integers; command labels show words/arrows; no currency/date/time formatting exists. Plural rules: minimal (`1 pod / 3 pods`, `1 step / 6 steps`) via string keys.
- **Localization:** English-only launch (ASM-013); all text in externalised keys (`room.*`, `stb.*`, `choice.*`, `epilogue.*`, `tut.*`, `hint.*`, `ui.*`, `char.*`, `object.*`, `dir.*`); 30–40 % expansion allowance; RTL N/A at launch; pseudo-localization test in `TC-A11Y-014`. **No text baked into images** (logo art `AST-UI-021`/`AST-STORE-*` are exempt brand marks; store copy localised separately).

---

## 7. Layout and resolution

- **Reference:** 1920×1080 landscape; CanvasScaler Scale With Screen Size, Match 0.5; safe-area root inset by notch/rounded corners/system bars; board (1600×960) centred in a 1920×1080 frame (160 px side margins) with HUD overlays floating inside safe areas; on 4:3/21:9 the board letterboxes/scales to fit width or height without stretching.
- **Supported ratios:** mobile landscape 16:9 → 21:9; desktop 4:3 → 21:9; outside range letterboxed with bg-deep bars (never distort). Smallest active canvas 1440×1080 (4:3) and widest 2520×1080 (21:9).
- **Grid:** 8 px base; spacing tokens 8 / 16 / 24 / 32 / 48 / 64 px; corner radii 12 px small, 20 px panels, 28 px cards/popups, 999 px pill (chips); borders 2 px panels/popups, 3 px focus ring.
- **Touch targets:** ≥96×96 px (48 dp at 2× density) for every interactive element; Run lever 176×176 px, Rotate dial button 128×128 px, direction buttons 112×112 px, program slots 96×96 px with 12 px gaps, HUD icons 112×112 px, Atlas node pins 96×96 px; min 16 px between adjacent targets (24 px for toolbar). Primary actions (Run, Rotate, Rewind) in lower-right thumb arc; program strip and direction buttons in the lower half.
- **Layout test matrix (7 cases × 100 % / 150 % text):**

| Case | Canvas / aspect | Device class | Special checks |
|---|---|---|---|
| L1 | 1920×1080 (16:9) | Reference desktop / high Android | Baseline for all screens and board |
| L2 | 2400×1080 (20:9) | Long flagship Android | Safe-area sides; board scales to fit height; strip/toolbar inside thumb arc |
| L3 | 2520×1080 (21:9) | Widest mobile | Extra side space for environment; board never stretched |
| L4 | 1440×1080 (4:3) | Tablet / iPad landscape | Board letterboxed horizontally; program strip may wrap to 2 rows of 4 slots; all actions visible |
| L5 | 1280×720 (16:9) clamped | Low-end logical size | CanvasScaler keeps 1080 layout at 720p; smallest caption tested on device |
| L6 | 2340×1080 (19.5:9) notched left | Notched Android | Safe-area insets; toolbar/strip ≥32 px from cutout |
| L7 | 1620×1080 (3:2) | Windows tablet / small desktop window | Letterbox edges; keyboard focus visible |

Checks per case: no clipped text, no overlap of program strip/Run/Rewind/board/popup, all actions reachable, scroll works when content exceeds height, focus order intact.

---

## 8. Components

Every interactive component has all applicable states (default, pressed, disabled, focused, hover for desktop pointer, selected, loading, error), exact dimensions, depth token, animation IDs and sound IDs. Press feedback starts within 80 ms (`ANM-UI-003`). 2.5D depth tokens: E0 none; E1 `0 6px 12px` 35 %; E2 `0 12px 24px` 45 %; E3 `0 16px 32px` 50 % (`#060916`).

| Component | Size (px) | Radius / bevel / depth | States | ANM IDs | SFX IDs |
|---|---|---|---|---|---|
| PrimaryButton | 560×112 standard (auto width, min 280×96) | 20 px radius; bevel 10; cyan gradient `#4FD8FF`→`#1F8FB8`; lip `#145E7C`; text `#062231`; E1 | default, pressed, disabled, focused, hover, selected | `ANM-UI-001` idle sheen, `ANM-UI-002` hover/focus, `ANM-UI-003` press travel 10 px ≤80 ms, `ANM-UI-004` release 160 ms 6 % overshoot, `ANM-UI-005` disabled, `ANM-UI-007` success, `ANM-UI-018` focus ring | `SFX-UI-001` (v1–v3), `SFX-UI-008` disabled/locked |
| SecondaryButton | 560×96 standard (min 240×88) | 18 px radius; bevel 8; surface→raised gradient; border `#5C71A8`; text `text-primary`; E1 | default, pressed, disabled, focused, hover, selected | `ANM-UI-001/002/003/004/005/018` | `SFX-UI-001`, `SFX-UI-008` |
| IconButton | 112×112 (min 96×96) | 24 px radius; bevel 8; surface gradient; E1 | default, pressed, disabled, focused, hover, toggled-on | `ANM-UI-001/002/003/004/005/018` | `SFX-UI-001`, `SFX-UI-008` |
| RotateDialButton | 128×128 | 28 px rounded-square; bevel 8; violet rim `#A98BFF`; E1 | default, pressed, disabled, focused, active-on-selection | `ANM-UI-003/004/005/018` | `SFX-UI-001`, `SFX-OBJ-003` |
| RunLeverButton | 176×176 | 36 px rounded-square brass-indigo base; lever arm with gold knob; bevel 10; E2 | idle, pressed, disabled, focused; swaps to SpeedChip while running | `ANM-UI-001/002/003/004/005/007/018` | `SFX-UI-001`, `SFX-OBJ-007` |
| SpeedChip | 128×128 hit / 256×160 sprite | 24 px radius; bevel 6; brass border; shows ×1/×2/×4; E1 | x1, x2, x4, focused; hold-to-jump ring | `ANM-UI-003/004/016/018`, `ANM-OBJ-022` | `SFX-UI-013` |
| RewindToolButton | 112×112 | 24 px radius; bevel 8; coral rim; E1 | default, pressed, disabled, focused | `ANM-UI-003/004/005/018` | `SFX-UI-001`, `SFX-OBJ-026` |
| ProgramStripPanel | 720–1120×152 auto, 9-slice | 20 px radius; bevel 8; indigo rail + brass sockets; E2 | empty, partially filled, full, selected slot, disabled (running) | `ANM-UI-019` strip settle, `ANM-OBJ-019` slot fill | `SFX-OBJ-001/002/029` |
| ProgramSlot | 96×96 | 12 px radius; recessed socket; E0/E1 | empty, filled, selected, focused, locked (running) | `ANM-OBJ-019/020`, `ANM-UI-018` | `SFX-OBJ-001/002/029` |
| DirectionButton | 112×112 | 24 px radius; bevel 8; cyan rim; arrow glyph; E1 | default, pressed, disabled (8 slots full and no slot selected), focused, hover | `ANM-UI-003/004/005/018`, `ANM-OBJ-020` | `SFX-UI-001`, `SFX-OBJ-002` |
| CommandArrowTile | 80×80 visual (160 px source) | 12 px radius; bevel 8; embossed arrow; E1 | D, U, L, R; dropping, placed, selected | `ANM-OBJ-020` | `SFX-OBJ-002` |
| AxisDialTile | 80×80 board visual (192 px source) | 12 px radius; bevel 8; compass dial; E1 | N, E, S, W; rotatable, fixed, selected, rotating | `ANM-OBJ-014/015` | `SFX-OBJ-003/011` |
| ZoneOverlay | 80×80 tiles | 0 px; translucent tint + chevron; E0 | N, E, S, W; pulsing | `ANM-OBJ-015` | `SFX-OBJ-011` |
| BodyTile (Crate/Pod/Orb/Flip) | 80×80 board visual (160 px source) | 12 px radius; bevel 8; E1 | idle, moving, landed, docked (pod), selected | `ANM-OBJ-001..007/012/032/035`, `ANM-CHAR-001..006` | `SFX-OBJ-008/009/019/020` |
| GravityStepTrack | 1024×128 | 20 px radius; bevel 6; E1; 16 notch cells + gravity-arrow marker | idle, running, complete; current step highlighted | `ANM-UI-028` fill, `ANM-UI-016` | `SFX-OBJ-023` |
| ResultChip | 560×96 auto, 9-slice | 20 px radius; bevel 8; E2 | incomplete, goal_unmet, turbulence, complete | `ANM-UI-025` slide in/out | `SFX-UI-009`, `SFX-OBJ-025` turbulence |
| Toggle | 112×64 track + 48×48 knob in 96 px row | pill; bevel 4; track `surface`, on cyan; knob `text-primary`; E1 | off, on, focused, disabled, hover | `ANM-UI-009` | `SFX-UI-003/004` |
| Slider | track 420×16, knob 56×56, row 96 | pill track; filled cyan; knob bevel 6; E1 | default, focused, dragging, disabled | `ANM-UI-016` | `SFX-UI-013` |
| Tab | min 200×88 | 16 px radius top; selected cyan underline + raised fill; E1 | default, selected, focused, disabled, hover | `ANM-UI-010` | `SFX-UI-007` |
| Panel / Popup / Card | 9-slice 128–256 px source, border 32–56 | 20–28 px radius; bevel 6–8; E2/E3 | default, entering, exiting, loading | `ANM-UI-011/012` | `SFX-UI-005/006` |
| Toast / Tooltip | Toast 560×72; Tooltip ≤420×auto | 16/12 px radius; bevel 6/4; E1 | default, entering, exiting, queued | `ANM-UI-013/014` | `SFX-UI-005` |
| AtlasNode | 96×96 pin + label | 20 px octagon pin, bevel 8, E1; 5 states locked/ready/current/complete/awake | locked, ready, current, complete, awake, focused | `ANM-MAP-001/005`, `ANM-UI-023` locked wiggle, `ANM-UI-018` | `SFX-MAP-001/002`, `SFX-UI-008` |
| CompanionCard | 860×620 | 28 px radius; bevel 8; E3 | Tessa, Mossback, replayed, disabled-until-0.5 s | `ANM-UI-020` stamp, `ANM-UI-021` medallion glow, `ANM-UI-011/012` | `SFX-CHAR-008/012`, `SFX-VFX-005` |
| HintCard | 640×auto | 24 px radius; bevel 8; E2 | tier 1, tier 2, tier 3, no-solution fallback | `ANM-UI-011/012`, `ANM-UI-017` bulb | `SFX-TUT-001/002` |
| ConfirmDialog | 760×auto | 28 px radius; bevel 8; E3 | confirm, destructive confirm, error, save-failed | `ANM-UI-011/012` | `SFX-UI-005/006/009` |
| ConsentToggle | 1120×128 row + Toggle | 16 px radius; E1 | off (default), on, focused, disabled | `ANM-UI-009`, `ANM-UI-026` confirm | `SFX-UI-011` |
| LoadingSpinner | 160×160 orbit ring | E0 | loading, reduced-motion static | `ANM-UI-027` | none |
| FinalChoiceCard | 640×460 each | 28 px radius; bevel 8; E3 | default, selected, confirm-pending, focused | `ANM-UI-029`, `ANM-PLAY-003/004`, `ANM-VFX-011/012` | `SFX-UI-001`, `SFX-VFX-009` |

**Button full state animation set:** `ANM-UI-001` idle ambient sheen → `ANM-UI-002` hover/focus highlight 120 ms → `ANM-UI-003` press-down: visual child travels down by bevel px (10 primary/Run, 8 others) in ≤80 ms while shadow E1→E0 and highlight dims 30 % → `ANM-UI-004` release/spring-back 160 ms ease-out 6 % overshoot → `ANM-UI-005` disabled settle 100 ms → `ANM-UI-006` locked tap wiggle 220 ms → `ANM-UI-007` success flash 320 ms → `ANM-UI-008` error shake 180 ms → `ANM-UI-018` focus ring pulse 1.5 s. Reduced-motion: no idle/travel/overshoot/wiggle/pulse; instant colour+outline+offset change and static focus ring.

---

## 9. Icon and asset inventory (UI/MAP scope)

The complete art register `AST-*` is owned by `art-assets.md`; this table lists every UI and MAP asset referenced by screens. Format: PNG with alpha, sRGB, sprite atlas page, import as Sprite (2D and UI) unless noted; 9-slice borders in px on the source.

| Asset ID | Name | Type | Size (px) | States / frames (outputs) | Format / atlas | Source / licence | Notes / screens |
|---|---|---|---|---|---|---|---|
| `AST-UI-001` | Primary button | UI 9-slice | 512×256 | default, pressed, disabled, focused, hover (5) | PNG, `UI_Core` | Original | Menu, Room Complete, Final Choice, Companion Card, dialogs; border 48/32 |
| `AST-UI-002` | Secondary button | UI 9-slice | 512×256 | default, pressed, disabled, focused (4) | PNG, `UI_Core` | Original | Menu, Pause, Settings, Room Complete |
| `AST-UI-003` | Icon button | UI 9-slice | 256×256 | default, pressed, disabled, focused (4) | PNG, `UI_Core` | Original | HUD Undo/Hint/Pause, top bars |
| `AST-UI-004` | Rotate dial button | UI sprite | 256×256 | default, pressed, disabled, focused (4) | PNG, `UI_Play` | Original | `SCR-PLAY-02` |
| `AST-UI-005` | Run lever button | UI sprite | 352×352 | idle, pressed, disabled, focused (4) | PNG, `UI_Play` | Original | `SCR-PLAY-02` |
| `AST-UI-006` | Speed chip | UI 9-slice | 256×160 | x1, x2, x4, focused (4) | PNG, `UI_Play` | Original | `SCR-PLAY-02` |
| `AST-UI-007` | Rewind button | UI sprite | 224×224 | default, pressed, disabled, focused (4) | PNG, `UI_Play` | Original | `SCR-PLAY-02` |
| `AST-UI-008` | Toggle switch | UI sprite | 224×128 | off, on, focused, disabled (4) | PNG, `UI_Core` | Original | Settings, Consent |
| `AST-UI-009` | Tab button | UI 9-slice | 400×176 | default, selected, focused, disabled (4) | PNG, `UI_Core` | Original | Journal, Settings, How to Play |
| `AST-UI-010` | Panel 9-slice | UI 9-slice | 256×256 | default (1) | PNG, `UI_Core` | Original | Pause/Settings/Journal; border 48 |
| `AST-UI-011` | Popup 9-slice | UI 9-slice | 256×256 | default (1) | PNG, `UI_Core` | Original | Hint popup, Pause, dialogs |
| `AST-UI-012` | Toast 9-slice | UI 9-slice | 256×128 | default (1) | PNG, `UI_Core` | Original | Tooltips, auto-assist toast |
| `AST-UI-013` | Tooltip 9-slice | UI 9-slice | 192×128 | default (1) | PNG, `UI_Core` | Original | Tooltips |
| `AST-UI-014` | Card 9-slice | UI 9-slice | 256×256 | default (1) | PNG, `UI_Core` | Original | Room Intro, Room Complete, Companion Card |
| `AST-UI-015` | Progress / command fill | UI 9-slice | 512×64 | track, fill (2) | PNG, `UI_Core` | Original | Slider/progress |
| `AST-UI-016` | Selection ring | World/UI sprite | 192×192 | idle, locked (2) | PNG, `GP_Overlays` | Original | Reach/selection highlight |
| `AST-UI-017` | Hint bulb icon | UI icon | 224×224 | off, on (2) | PNG, `UI_Play` | Original | HUD hint, auto-assist pulse |
| `AST-UI-018` | Chapter emblems | UI emblem | 384×384 | ch1, ch2, ch3, ch4 (4) | PNG, `UI_Map` | Original | `SCR-PLAY-07` |
| `AST-UI-019` | Character medallions | UI emblem | 256×256 | flip, tessa, mossback, warden (4) | PNG, `UI_Map` | Original | Story beats, Journal, Companion Cards |
| `AST-UI-020` | HUD/system icons | UI icon | 128×128 | undo, rotate, run, clear, hint, pause, speed, settings, journal, map, lock, check, back, close, sound, music, haptics (17) | PNG, `UI_Icons` | Original | All screens |
| `AST-UI-021` | Splash logo art | UI illustration | 1120×560 | default (1) | PNG, `UI_Boot` | Original | Boot, Menu |
| `AST-UI-022` | Main menu backdrop frame | UI illustration | 1920×1080 | default (1) | PNG, `UI_Boot` | Original | Menu vignette |
| `AST-UI-023` | Program strip panel 9-slice | UI 9-slice | 256×256 | default (1) | PNG, `UI_Play` | Original | `SCR-PLAY-02` program strip |
| `AST-UI-024` | Gravity step track HUD | UI strip | 1024×128 | idle, running, complete (3) | PNG, `UI_Play` | Original | `SCR-PLAY-02` |
| `AST-UI-025` | Result chip 9-slice | UI 9-slice | 512×192 | incomplete, goal_unmet, turbulence, complete (4) | PNG, `UI_Play` | Original | `SCR-PLAY-02` |
| `AST-UI-026` | Journal stamp | UI sprite | 192×192 | discovered, unseen (2) | PNG, `UI_Map` | Original | Journal, Room Complete |
| `AST-UI-027` | Companion ribbon banner | UI sprite | 768×192 | default (1) | PNG, `UI_Play` | Original | Companion Card |
| `AST-UI-028` | Final choice frames | UI panel | 1280×920 | restore, hold (2) | PNG, `UI_Play` | Original | `SCR-PLAY-06` |
| `AST-UI-029` | Tutorial coach bubble | UI 9-slice | 256×192 | default (1) | PNG, `UI_Play` | Original | `SCR-TUT-01` |
| `AST-UI-030` | Story lower-third plate | UI 9-slice | 512×192 | default (1) | PNG, `UI_Play` | Original | `SCR-PLAY-03` |
| `AST-UI-031` | Focus ring | UI sprite | 192×192 | default (1) | PNG, `UI_Icons` | Original | All focusable elements |
| `AST-UI-032` | Value legend card | UI illustration | 1120×720 | default (1) | PNG, `UI_Help` | Original | `SCR-SYS-06` |
| `AST-UI-033` | Disabled overlay pattern | UI pattern | 128×128 | default (1) | PNG, `UI_Icons` | Original | Disabled controls (tile) |
| `AST-MAP-001` | Gravity Atlas background | Map bg | 1920×1080 | default (1) | PNG, `MAP` | Original | `SCR-MENU-02` |
| `AST-MAP-002` | Ch1 region landmark | Map prop | 640×480 | asleep, awake (2) | PNG, `MAP` | Original | Upside-Down Village |
| `AST-MAP-003` | Ch2 region landmark | Map prop | 640×480 | asleep, awake (2) | PNG, `MAP` | Original | Falling Forest |
| `AST-MAP-004` | Ch3 region landmark | Map prop | 640×480 | asleep, awake (2) | PNG, `MAP` | Original | Hanging Ocean |
| `AST-MAP-005` | Ch4 region landmark | Map prop | 640×480 | asleep, awake (2) | PNG, `MAP` | Original | Broken City |
| `AST-MAP-006` | Room node pin | Map UI sprite | 192×192 | locked, ready, current, complete, awake (5) | PNG, `MAP` | Original | 24 nodes |
| `AST-MAP-007` | Path dash | Map tile | 96×48 | default (1) | PNG, `MAP` | Original | Connector link |
| `AST-MAP-008` | Flip map token | Map sprite | 128×128 | default (1) | PNG, `MAP` | Original | Current-room marker |
| `AST-MAP-009` | Mystery marker | Map sprite | 192×192 | hidden, revealed, answered (3) | PNG, `MAP` | Original | `MYS-01..04` markers |

**Naming convention:** `ui_<group>_<name>_<state>.png`, `map_<name>_<state>.png`, `char_<name>_<pose>.png`, `env_ch<N>_<layer>.png`, `obj_<name>_<state>.png`, `vfx_<name>.png`, `tut_<name>.png`, `store_<name>.png`.

**Atlas plan:** `UI_Core` 2048×2048 pad 8, no mipmaps; `UI_Play` 2048×2048; `UI_Map` 2048×2048; `UI_Icons` 1024×1024; `UI_Boot/Help` 2048×2048; `MAP` 2048×2048; per-chapter `ENV_CH1..4` 4096×4096 or 2×2048 pages; `OBJ` 2048×2048; `VFX` 1024×1024; `CHAR_Portraits` 2048×2048; per-character sheet atlases 2048×2048. Full sprites no mipmaps; world layers no mipmaps (no camera zoom in gameplay); padding 8 px (4 px for 128 px icons). Compression ASTC 6×6 (mobile) / BC7 (desktop) for UI/ENV/OBJ/VFX; ASTC 4×4 for character sheets. Sprites PPU 100; filter Bilinear; sRGB; source layered PSD/Krita/vector in `ArtSource/` (not shipped).

**Budgets (ASM):** UI atlases ≤12 MB; MAP ≤10 MB; each chapter ENV ≤24 MB; OBJ+VFX ≤14 MB; CHAR (4 portraits + 17 sheets) ≤16 MB; runtime texture memory ≤150 MB desktop/high / ≤96 MB low-end mobile (on-demand chapter atlases); boot bundle ≤40 MB; chapter bundle ≤60 MB.

**Import standard:** UI sprites import as Sprite (2D and UI), Full Rect for 9-slice/rings/tiles, Tight for organic icons where advised, 9-slice borders per table, PPU 100, pivot centre for icons/buttons and puzzle bodies/dials (cell-centre for clean movement/rotation), bottom-centre for characters/mechanisms anchored to cells, sRGB, read/write off, no mipmaps, compression per atlas. **Placeholder policy:** prototype uses `TEMP-ASSET-001..020` coloured rounded rectangles + default font labels from `test-notes.md` §5; every placeholder maps to a final ID and none may exist in a release build (`TC-BLD-001` asset audit).

---

## 10. Unity scene and prefab plan

- **Scenes:** `Boot` (splash, service bootstrap, `GAME-CORE-01`), `MainMenu` (menu + backdrop ambient), `Atlas` (Gravity Atlas + Journal prefab canvases), `Gameplay` (one additive room stage built from `room-schema/1` + HUD + overlay canvases), `Empty` persistent services scene (save, audio, analytics, consent, input, flags). Load strategy: Boot → MainMenu → Atlas (async ≤0.5 s) → Gameplay (async, `SCR-PLAY-01` covers load, target ≤0.8 s; unload previous room on exit). Addressables groups: `Core`, `UI`, `Map`, `Chapter1..4`, `Characters`, `Audio_SFX`, `Audio_Music`; unload chapter groups on leaving chapter.
- **Prefabs (owner: Unity developer; `Assets/Prefabs/UI`, `Assets/Prefabs/Gameplay`):** `MainMenuCanvas`, `GravityAtlasCanvas`, `JournalCanvas`, `PauseCanvas`, `SettingsCanvas`, `ConsentCanvas`, `CreditsCanvas`, `DialogCanvas`, `HowToPlayCanvas`, `RoomIntroCard`, `GameplayHUDCanvas`, `ProgramStripPanel`, `ProgramSlotView`, `DirectionButton`, `AxisDialView`, `ZoneOverlayView`, `BoardView`, `BodyView` (Flip/Crate/Pod/Orb), `DockPadView`, `SwitchView`, `GateView`, `BarrierView`, `BridgeView`, `BeaconView`, `AxisCoreView`, `RotateDialButton`, `RunLeverButton`, `SpeedChip`, `RewindToolButton`, `GravityStepTrackHUD`, `ResultChip`, `StoryOverlay`, `RoomCompleteCanvas`, `HintPopup`, `FinalChoiceCanvas`, `ChapterCardCanvas`, `CompanionCardCanvas`, `TutorialCoachCanvas`, `AtlasNodeButton`, `PrimaryButton`, `SecondaryButton`, `IconButton`, `ToggleRow`, `TabBar`, `ToastStack`.
- **Canvas structure:** Screen Space – Overlay canvases (sort order): World HUD 10, Tutorial 20, Docked Hint/Toast/Result 30, Story Overlay 40, Companion/Room Intro/Room Complete 50, Pause 60, Dialog 70, Chapter/Epilogue & Final Choice 80, Boot Fade 100. Each canvas has SafeAreaRoot → content; CanvasScaler Scale With Screen Size (1920×1080, match 0.5). Orthographic camera renders the world directly, overlays draw above; world HUD anchors to camera viewport with cell-to-screen conversion. Popup stack LIFO; top modal blocks raycasts behind it; toasts non-blocking; back handled by `GAME-UI-01`.
- **Layer and animation hierarchy:** background layers in world (sorting order far 0, mid 10, near 20, board 30–70, foreground 80, VFX 90, world markers 100); parallax factors far 0.15 / mid 0.40 / near 0.80 / foreground 1.20 applied by `GAME-CAM-01`; each layer has an `Animator`/tween driven by `ANM-AMB-*`; particles pooled under `VFXPool`; pause pauses animators/particles/camera and playback step; board bodies/objects carry `BodyView`/`AxisDialView` with cell-centre pivot and `sortingOrder = 30 + row×2`.
- **Button/panel prefab components:** `Image` 9-slice + `Button`/`EventTrigger` intent adapter + `UISelectable` focus; `DepthStyle` authoring component (bevel, shadow E-level, outline); press transform handled by `ANM-UI-003/004` on a child `Visual`; idle loop optional and disabled in reduced motion; focus ring child toggled by `ANM-UI-018`; tool buttons sit inside `ThumbZoneRoot` bottom-right.
- **Folder structure:** `Assets/Scripts/{Domain,Application,Infrastructure,Presentation}/…`, `Assets/Prefabs/{UI,Gameplay,World}`, `Assets/Scenes/`, `Assets/Art/{UI,Map,Characters,Environment,Objects,VFX,Tutorial,Store,ArtSource}/`, `Assets/Audio/{Music,SFX,Haptics}/`, `Assets/Data/{Rooms,Config,Strings,Fonts}/`, `Assets/Resources/` (bootstrap config/font fallback only), `Assets/Addressables/{Core,Chapter1..4,UI,Map,Characters}`, `Assets/Tests/{EditMode,PlayMode}`, `Assets/ThirdParty/` (Input System, TextMeshPro, Test Framework only).
- **Readability/occlusion:** background layers desaturate/dim 20 % behind the board; board bodies/objects sort by row then x; foreground opacity ≤35 % and never over HUD or the board centre; gravity ripples/VFX draw above tiles but below HUD; result chip/step track never overlap the Run lever or program strip.

---

## 11. UI acceptance criteria

- [x] Every screen and popup has an ID (`SCR-*`), layout, elements, states, actions, back behaviour, edge cases, accessibility and analytics.
- [x] N/A screens listed with reasons (shop, ads, daily, lose, rate, notifications, language picker, leaderboards).
- [x] Every interactive element maps to an `AST-UI-*`/`AST-OBJ-*` asset or typography token; every button/state has `ANM-UI-*`/`SFX-UI-*` IDs.
- [x] Every component lists all required states including focus, pressed, disabled; 2.5D look applied consistently with no flat unshaded final rectangles.
- [x] Every background/foreground layer has ambient `ANM-AMB-*` IDs and parallax factors (owned in `animation-audio.md`).
- [x] Reward colour-combo ladder wired to HUD/VFX rows (see `reward-map.md` §1; `ANM-VFX-001..005`).
- [x] Layout test matrix with 7 cases and 100 %/150 % text checks; 48 dp targets measured; safe areas defined.
- [x] Colour is never the only signal; body/object/direction shapes, glyphs and names; flash/motion limits referenced to `accessibility-localization.md`.
- [x] All sounds, animations and analytics events use real IDs from `animation-audio.md`/`analytics-privacy.md`.
- [x] First-launch overlays comply with ethics: no ad/purchase prompts, consent optional after first room, equal reject.
- [x] Back, debounce, focus-loss, pause, rapid-tap and popup rules specified; build tests listed in `test-notes.md` (`TC-UI-*`, `TC-INP-*`).

**Compliance note:** This file owns screens, tokens, components and UI/MAP inventory. Rules are referenced from `mechanics.md`; visual-depth rules from `modules/art-and-asset-pipeline.md`; reward colours from `reward-map.md`; animation/audio IDs from `animation-audio.md`; full `AST-*` register from `art-assets.md` and generation prompts from `asset-engine.md`. Build verification (layout, focus, flash, performance) is `HOLD` until tests run.
