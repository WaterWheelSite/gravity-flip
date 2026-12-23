# Analytics and Privacy — Gravity Flip — The World Upside Down

Owner of: analytics event schema `ANL-001..030`, consent gating, offline queue, funnels/healthy-engagement KPIs and decision rules, technical health, experiment safeguards. Consent and privacy hard rules are owned by `references/ethics.md` (rule 14) and `modules/analytics-and-privacy.md`; legal disclosure/data inventory live in `release-legal.md`.

**Activation status:** ACTIVE — Standard preset with minimal, consent-gated, privacy-respecting funnel analytics used only to validate difficulty curve, gravity-program readability, zone/tether clarity, hint effectiveness and pacing. **No ads, no IAP, no purchases, no notifications, no retention loops, no account, no social features** exist under ASM-003, so no ad/purchase/notification/streak events exist.

Evidence labels follow `SKILL.md`. All KPIs/targets below are `ASM` starting values verified during beta/soft launch. **No analytics event is queued, stored for sending, or transmitted before the user grants consent; analytics consent defaults OFF.**

---

## 1. Principles and consent

- **Collect only what answers a stated question.** No personal data: no name, email, account ID, contacts, location, ad ID, device fingerprint, free text, photos, microphone or camera. A random per-install identifier (`install_id`, UUID v4 generated on device, not derived from hardware) and per-launch `session_id` are the only identifiers.
- **Default off, consent first.** On first launch, no analytics event is collected. After the first Room Complete, `SCR-SYS-03` may be shown once as an optional card; the game is fully playable whether the player accepts, declines, closes the app, or never opens it. Accept and decline have equal prominence; "Not now"/back declines without penalty.
- **Withdrawal is real.** Settings → Privacy & Consent can switch sharing off at any time; switching off immediately deletes the unsent offline queue and stops all collection. Consent state itself is stored locally (`save.json`) and is respected offline.
- **Offline queue:** events are stored in a local file-backed queue capped at **200 events** (drop oldest at cap), each with a client timestamp, `event_id` dedupe key and `app_version`. Sending is batched (≤20 events per request) with exponential backoff 5 s → 10 → 20 → 40 → 60 s, stops on network failure, and never blocks gameplay. If consent is never granted, the queue stays empty.
- **No vendor names:** analytics sits behind `GAME-ANALYTICS-01` (`IAnalytics`, `IConsentStore`) with an abstract collector endpoint chosen at implementation; the event schema, batching, queue and sanitisation are owned here. Core gameplay never depends on it.
- **Child-directed rule:** audience 13+ (ASM-004; OQ-008). If OQ-008 later selects a younger band, analytics is reduced to the minimum permitted events and legal/COPPA review is recorded as a new DEC before launch.
- **Log hygiene:** no PII, no tokens, no full file paths, no raw exception strings; error events carry a whitelisted `error_code` and non-identifying context only. Release builds strip verbose logs; sanitised diagnostics sit behind `GAME-ANALYTICS-01`.
- **Warning signs → fix the design.** If any KPI warns, the response is a design/content/hint/readability fix — never added pressure, streaks, notifications, ads or grind (`references/ethics.md` rules 6–8, 15).

---

## 2. Event schema `ANL-001..030`

All events are version `1`, `snake_case`, routed through `GAME-ANALYTICS-01`, consent category **Analytics** unless stated, offline-allowed yes (queued while consent granted), dedupe key as listed. Parameters marked `R` required, `O` optional.

| Event ID | Event name | Ver | When fired | Parameters (name: type, R/O) | Consent category | Offline allowed? | Dedupe key | Purpose / decision |
|---|---|---|---|---|---|---|---|---|
| `ANL-001` | `app_open` | 1 | App process starts (cold/warm) after consent | `app_version: string R`, `platform: enum android/ios/windows/macos R`, `cold: bool R`, `low_memory: bool O` | Analytics | Yes | `{session_id}:app_open` | Technical health, platform mix |
| `ANL-002` | `first_open` | 1 | Very first launch after install, after consent | `install_id: uuid R`, `app_version: string R` | Analytics | Yes | `{install_id}:first_open` (once) | Funnel start |
| `ANL-003` | `session_start` | 1 | Menu becomes interactive (new session >30 s gap) | `session_id: uuid R`, `session_index: int R` | Analytics | Yes | `{session_id}:session_start` | Session length/frequency (informational) |
| `ANL-004` | `session_end` | 1 | Session ends (background/quit) or 10 min idle in menu | `session_id: uuid R`, `duration_s: int R`, `reason: enum level_complete/session_goal/user_quit/app_backgrounded/error R`, `rooms_completed: int R` | Analytics | Yes | `{session_id}:session_end` | Session length distribution, clean-stop behaviour |
| `ANL-005` | `room_start` | 1 | Room Intro Card shown | `room_id: enum LVL-01-01..LVL-04-06 R`, `chapter: enum CHP-01..04 R`, `first_time: bool R`, `from: enum atlas/continue/next R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:room_start` | Funnel start; drop-off by room |
| `ANL-006` | `room_complete` | 1 | COMPLETE run recorded (before Room Complete overlay; for LVL-04-06 before Final Choice) | `room_id R`, `time_in_room_s: int R`, `runs: int R`, `rewinds: int R`, `clears: int R`, `undos: int R`, `dial_rotations: int R`, `hints: int R`, `clean_program: bool R`, `commands_used: int R`, `steps_settled: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:room_complete` | Difficulty and hint tuning; clean-program rate |
| `ANL-007` | `room_quit` | 1 | Quit to Atlas from Pause in an unsolved room | `room_id R`, `time_in_room_s: int R`, `runs: int R`, `hints: int R`, `clears: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:room_quit` | Abandon analysis by room |
| `ANL-008` | `chapter_start` | 1 | Chapter opener card shown for first room of a chapter | `chapter: enum CHP-01..04 R`, `first_time: bool R` | Analytics | Yes | `{install_id}:{chapter}:chapter_start` | Chapter funnel |
| `ANL-009` | `chapter_complete` | 1 | Chapter closer card shown | `chapter R`, `session_time_s: int R`, `rooms_completed: int R` | Analytics | Yes | `{install_id}:{chapter}:chapter_complete` | Milestone pacing |
| `ANL-010` | `tutorial_step` | 1 | Tutorial prompt shown/completed/skipped | `tut_id: enum TUT-001..TUT-015 R`, `room_id R`, `action: enum shown/completed/skipped R` | Analytics | Yes | `{session_id}:{tut_id}:{action}` (first per session) | Tutorial clarity |
| `ANL-011` | `tutorial_complete` | 1 | All tutorial prompts for first 10 rooms seen/completed/skipped | `rooms_seen: int R`, `skipped_count: int R` | Analytics | Yes | `{install_id}:tutorial_complete` | Onboarding KPI |
| `ANL-012` | `command_set` | 1 | A direction is set or deleted in a program slot (aggregated per room at complete/quit) | `room_id R`, `direction: enum down/up/left/right R`, `count: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:commands:{direction}` | Program building clarity; direction usage |
| `ANL-013` | `dial_rotated` | 1 | An Axis Dial is rotated (aggregated per room) | `room_id R`, `dial_id: string R`, `rotations: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:dials:{dial_id}` | Dial discovery/comprehension |
| `ANL-014` | `run_started` | 1 | Run pressed and playback starts | `room_id R`, `run_index: int R`, `commands_placed: int R`, `dials_rotated: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:run:{run_index}` | Iteration count, readiness |
| `ANL-015` | `reaction_result` | 1 | Run reaches its result (COMPLETE or INCOMPLETE) | `room_id R`, `outcome: enum complete/incomplete R`, `turbulence: bool R`, `commands_used: int R`, `commands_placed: int R`, `steps_settled: int R`, `missing_switches: int R`, `undocked_pods: int R`, `flip_at_beacon: bool R`, `core_active: bool R`, `run_index: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:result:{run_index}` | Core diagnostic: which unmet condition dominates each room |
| `ANL-016` | `companion_met` | 1 | Companion Card confirmed (Tessa or Mossback) | `companion: enum tessa/mossback R`, `room_id R` | Analytics | Yes | `{install_id}:companion:{companion}` | Story beat engagement; pacing |
| `ANL-017` | `landmark_awakened` | 1 | Room complete records an awakened landmark | `room_id R`, `landmark_id: enum WR-01..WR-24 R`, `chapter R` | Analytics | Yes | `{install_id}:landmark:{landmark_id}` | Ownership payoff pacing |
| `ANL-018` | `hint_used` | 1 | Hint popup opened/advanced or Show-me used | `room_id R`, `tier: int 1-3 R`, `auto: bool R`, `time_in_room_s: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:hint:{tier}:{auto}:{seq}` | Hint effectiveness; room clarity warnings |
| `ANL-019` | `undo_used` | 1 | Edit Undo accepted (count aggregated per room) | `room_id R`, `time_in_room_s: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:undo_count` | Experimentation/frustration signal |
| `ANL-020` | `rewind_used` | 1 | Manual Rewind pressed (auto-rewinds are counted via reaction_result, not this event) | `room_id R`, `time_in_room_s: int R`, `rewinds_in_room: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:rewind:{n}` | Iteration pacing signal |
| `ANL-021` | `clear_used` | 1 | Clear Program confirmed | `room_id R`, `time_in_room_s: int R`, `clears_in_room: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:clear:{n}` | Program confusion signal |
| `ANL-022` | `story_completed` | 1 | A story beat is watched to the end | `beat_id: enum STB-001..STB-035 R`, `context: enum room/chapter_card/choice_epilogue R` | Analytics | Yes | `{install_id}:{beat_id}:story_completed` | Story engagement |
| `ANL-023` | `story_skipped` | 1 | A story beat is skipped after 0.5 s | `beat_id R`, `context R`, `visible_ms: int R` | Analytics | Yes | `{install_id}:{beat_id}:story_skipped` (first per install) | Skip rate ≤35 % warning; pacing |
| `ANL-024` | `journal_viewed` | 1 | Chain Journal opened | `tab: enum story/friends/landmarks/legend R`, `from: enum menu/pause/room_complete R` | Analytics | Yes | `{session_id}:journal:{tab}:{n}` | Journal usefulness |
| `ANL-025` | `auto_hint_shown` | 1 | Auto-assist pulse or 3-run nudge fires | `room_id R`, `trigger: enum idle_120s/three_runs R`, `time_in_room_s: int R` | Analytics | Yes | `{session_id}:{room_id}:{attempt}:auto_hint:{trigger}` | Stuck-room detection |
| `ANL-026` | `final_choice_made` | 1 | Player confirms RESTORE or HOLD | `choice: enum RESTORE/HOLD R`, `time_on_choice_s: int R` | Analytics | Yes | `{install_id}:final_choice_made:{seq}` | Ending mix (informational; never used to bias choice/copy) |
| `ANL-027` | `epilogue_complete` | 1 | Epilogue card continued | `choice: enum RESTORE/HOLD R`, `watched_ms: int R`, `skipped: bool R` | Analytics | Yes | `{install_id}:epilogue_complete:{choice}` | Ending completion, pacing |
| `ANL-028` | `setting_changed` | 1 | Setting toggled/slider committed (debounced 300 ms) | `setting: enum music/sfx/haptics/reduced_motion/high_contrast/text_size/colour_palette/reset_progress R`, `value_category: string R` (no free text) | Analytics | Yes | `{session_id}:setting:{setting}:{value_category}:{n}` | Accessibility adoption, tuning |
| `ANL-029` | `consent_changed` | 1 | Consent granted, declined or withdrawn (queued only when granted; if declined/withdrawn no event is transmitted; withdrawal deletes queue) | `state: enum granted/withdrawn R`, `surface: enum first_ask/settings R` | Consent | Yes | `{install_id}:consent:{state}:{n}` | Consent flow health (consenting users only) |
| `ANL-030` | `error_logged` | 1 | Sanitised error/exception/important failure caught (including save failure `error_code=save_failed`) | `error_code: enum save_failed/save_corrupt/room_data/asset_load/audio_init/analytics_queue_full/other R`, `context_screen: enum boot/menu/atlas/gameplay/pause/overlay R`, `app_version R`, `platform R` | Technical | Yes | `{session_id}:{error_code}:{context_screen}:{n}` (max 20/session) | Technical health; P0/P1 triggers |

**Parameter rules:** no free-text user content, no file paths, no device names, no IP-derived location, no advertising IDs, no per-keystroke data. `direction`, `outcome`, `trigger`, `error_code` are enum-only. Room attempts are counted per `room_start`; aggregate counts fire at room complete/quit or session end so event volume stays tiny (typical session ≤45 events). Dial IDs are authored strings such as `D1`.

---

## 3. Funnels and healthy-engagement KPIs

| KPI | Formula | Segment / window | Target range (`ASM`) | Decision use |
|---|---|---|---|---|
| Onboarding — first room start | `first_open` → `room_start(LVL-01-01)` | Install cohort, first session | ≥ 95 % | Below → inspect boot/menu/room intro friction (not add prompts) |
| Onboarding — first room complete | `first_open` → `room_complete(LVL-01-01)` | Install cohort, first session | ≥ 90 % (prototype mirror: ≥ 4/5) | Below → check program-strip/Run/direction clarity, tutorial |
| Tutorial completion | `first_open` → `tutorial_complete` | Install cohort, first 2 sessions | ≥ 85 % (of those reaching room 4) | Below → simplify prompts, shorten text |
| Room funnel completion | `room_start(room) → room_complete(room)` | Per room, all attempts | Within ±15 points of first-try target in `levels.md` §1, overall ≥ 80 % with unlimited retries | Below → design/hint fix for that room; never paywall/help-sale |
| Runs per room | median `runs` on `room_complete` | Per room | 1.0–2.5 (tutorial ≤1.5; Hard/Expert ≤4.0) | Above → readability, zone/tether explanation, hint text; below 1.0 impossible |
| Unmet-condition mix | share of `reaction_result` flags before first complete | Per room | `flip_at_beacon` false dominant in tutorials; `undocked_pods` < 45 % in pod rooms; `missing_switches` < 30 % in switch rooms; `turbulence` < 5 % overall | Above → make the failing condition clearer (result chip wording, dock glow, linked-switch thread, bridge hint) |
| Room time vs target | median `time_in_room_s` / `expectedTimeSec` | Per room | 0.6×–1.6× target | > 1.6× → clarity/instruction fix; < 0.6× → room too easy/obvious |
| Hints per room | mean `hint_used` per room attempt | Per room | ≤ 1.0 average; ≤ 2.0 on Hard/Expert | Above → Tier-1 clarity fix; verify hints match solver |
| Rewinds / clears per room | mean `rewind_used` + `clear_used` per attempt | Per room | rewinds ≤ 2.0; clears ≤ 0.6 | Above → preview/clarity, program editing friction; not a failure |
| Undo usage | mean `undo_used` per room attempt | Per room | ≤ 3.0 | Above → control/targeting clarity |
| Dial rooms struggle | `dial_rotated`, `runs`, `turbulence` in rooms with dials (01-05, 01-06, 02-04, 03-03, 03-04, 03-06, 04-01, 04-03, 04-06) | Dial rooms | median runs ≤ 3.5; turbulence ≤ 5 %; rotations per dial ≥ 0.8 | Above → make dial→zone link more obvious (arrow wave, linked highlight, TUT-008 clarity, hint wording) |
| Bridge rooms struggle | `runs`, hints in 01-04, 03-01, 03-04, 03-06, 04-03, 04-04, 04-06 | Tether rooms | median runs ≤ 3.5; hint ≤ 1.2/room | Above → clearer bridge formation feedback, clearer "clear gap" wording |
| Companion Card reach | `companion_met` / installs reaching 01-06 and 02-06 | Cohort | ≥ 80 % of those reaching the room | Below → check save/story trigger bug |
| Story skip rate | `story_skipped / (story_completed + story_skipped)` | Per chapter / overall | ≤ 35 % | Above → shorten beats, improve pacing/placement |
| Auto-assist frequency | `auto_hint_shown` per room attempt | Per room | ≤ 20 % overall; ≤ 35 % on Hard/Expert | Above → design fix/hint tier tuning |
| Session length | median `duration_s` | Sessions | 10–20 min | < 8 min → review pacing and next-room preview; > 25 min → informational only |
| Rooms per session | `rooms_completed` in `session_end` | Sessions | 2–4 | Informational; no streak or daily-pressure mechanic |
| Abandon rate | `room_quit` + sessions ending mid-room / `room_start` | Per room | ≤ 8 % overall | Above → check runs/hints/rewinds/error events |
| Crash-free sessions | sessions without fatal error / all sessions (platform vitals + `error_logged`) | Weekly | ≥ 99.5 % | Below → P0 stop-ship |
| Save failure rate | `error_logged(error_code=save_failed or save_corrupt)` per session | Weekly | ≤ 0.5 % | Above → storage/save fix first |
| Accessibility adoption | `setting_changed` for reduced_motion/high_contrast/text_size/colour_palette | Weekly | Informational | Prioritize accessibility QA; never restrict features |
| Epilogue completion | `epilogue_complete / final_choice_made` | Ending cohort | ≥ 70 %; `watched_ms` ≥ 2500 counts as watched | Below → epilogue pacing/length fix |
| Day 1 / Day 7 return | returning `install_id` / cohort | D1, D7, D30 | **Informational only** — no retention target, no loop built to chase it | Confirm healthy completion pace; never add pressure |
| Thank You Test | Optional one-question yes/no during playtest/soft launch | Playtest/soft launch | ≥ 80 % yes among those finishing ≥2 rooms | Below → design review; never framed as pressure |

### 3.1 Decision rules

| KPI | Warning threshold (`ASM`) | Likely cause | Design action | Owner | Review cadence |
|---|---|---|---|---|---|
| Onboarding first room start | < 95 % | Boot/load error, hidden Continue, confusing first screen | Fix boot/error dialog/button prominence; check `error_logged` | Unity developer + designer | Weekly in soft launch |
| First room complete | < 90 % | Program strip/Run/direction buttons unclear, TUT-001..003 too subtle | Strengthen highlight/text, verify arrow placement and 150 % layout; never add purchase/help prompts | Designer | Weekly |
| Room completion below target − 15 pts | e.g., LVL-03-04 < 51 %, LVL-03-06 < 45 %, LVL-04-06 < 39 % | Rule unreadable, too many bodies/dials, hint mismatch, zone snapshot unclear | Add/clarify TUT/legend wording, verify solver hint, simplify one dependency or add a relief beat; re-test with 3+ players | Designer + QA | Per room, weekly |
| High `undocked_pods` share in a pod room | > 45 % of attempts | Dock rule (must rest at command end) unclear, dock not visible enough | Enlarge dock glow, result chip always names the undocked pod, rewrite Tier-1/2 hint, repeat dock wording in TUT-013 | Designer | Weekly |
| High `missing_switches` share of attempts | > 30 % in switch rooms | Linked gate/switch relationship unclear | Animate switch→gate thread on latch, add linked line on selection, clarify TUT-004/TUT-012 | Designer | Weekly |
| High `turbulence` share | > 5 % overall | Confusing zone snapshot loops or excessive command mixing | Rewrite Tier-1 hints; review room for conflicting zone directions; simplify a zone boundary if needed | Designer | Weekly |
| Hints per room > 2.0 | Any room | Unclear goal or dials/zones | Rewrite Tier 1/2, add legend chip, improve zone arrow contrast; never hide hints or sell them | Designer | Weekly |
| Runs per room > 4.0 (Hard/Expert) or > 2.5 (Tutorial/Easy) | Per room | Trial-and-error, unreadable program effect | Improve result chip diagnostics, step track visibility, Tier 1/2 hints, simplify; never add pressure | Designer | Weekly |
| Dial rotations near zero in a dial room | < 0.8 per dial rotation average | Dial not noticed or thought decorative | Highlight dial on room intro, pulse linked zone, strengthen TUT-008/014, hint Tier1 names the dial | Designer | Weekly |
| Story skip > 35 % | Chapter or overall | Beat too long/frequent, placement interrupts flow | Shorten to 1–2 lines, move trigger, reduce frequency, strengthen medallions; keep skip | Narrative designer | Weekly |
| Abandon > 8 % on a room | Per room | Frustration, perceived unfairness, bug/soft-lock | Check runs/rewinds/hints/error events; reproduce with solver; fix design/bug; test with players | QA lead + designer | Weekly; immediate for P0 |
| Crash-free < 99.5 % or save failures > 0.5 % | Any platform | Technical defect | Stop-ship; hotfix P0; kill-switch content pack if room data related | Unity developer / producer | Daily during launch window |
| Session length < 8 min median | Overall | Pacing, closure weak, overlays too frequent | Improve Room Complete clarity and next-room preview; no pressure tactics | Designer | Monthly |
| Epilogue watched < 70 % or < 2.5 s | Finale cohort | Overlay too long, Continue unclear, save issue | Shorten epilogue card, ensure Continue visible, verify save, test on device | Designer + narrative | After beta |

**Warning-sign rule (explicit):** any warning is answered with a **design fix** (clarity, pacing, hint text, room data, accessibility) — never added pressure, streaks, notifications, ads, purchase prompts, grind or hidden hints.

---

## 4. Technical health

Tracked via `ANL-001/004/030` plus platform vitals (abstract, consent-gated where required): crash-free sessions, ANR/hang rate, cold start time, room load time, FPS bucket (60 target/30 floor), memory warnings, save failures, room-data/asset-load errors, analytics queue drops. Sanitised logging only: whitelisted `error_code`, `context_screen`, build version; no stack traces with file paths, no user text, no device identifiers. Release builds strip verbose logs (`TC-BLD-001`). Soft-launch alerts (daily): crash-free <99.5 %, save failure >0.5 %, room_data errors >0.1 %, boot failure >1 %, consent-before-consent violation = 0 tolerance (P0 privacy bug).

---

## 5. Experimentation and safeguards

- **Local feature flags / kill switches (`GAME-FLAGS-01`):** `analytics.enabled` (requires consent), `hints.autoAssist` (on/off), `content.roomPack` (`stable` default), `tutorial.enabled`, `accessibility.highContrast`, `audio.haptics` (per user), `qualityTierOverride`. Core gameplay runs identically if analytics or any optional service is unavailable.
- **A/B tests allowed only on presentation/clarity**, e.g., Tier-1 hint wording, zone arrow emphasis, step-track emphasis, beat timing; never on manipulative pressure, hidden costs, pay-to-win, difficulty spikes to sell help, or final-choice framing. Each experiment pre-declares hypothesis, primary metric, guardrail metrics (crash-free, session length, skip rate, Thank-You response), sample (soft-launch cohort until ≥100 users per arm or 2 weeks, `ASM`), rollback rule (revert if a guardrail degrades >5 % or any P0/P1 bug appears).
- **Every experiment result** is recorded in `registers/decision-log.md` with a `DEC` ID; losing variants are removed; no result claimed without data.
- **No manipulation:** no dark patterns, no fake urgency, no variable-ratio rewards, no personalized pricing (none exists), no child-directed tracking; final-choice data reported only in aggregate and never used to change copy to steer players.

---

## 6. Acceptance checklist (Analytics and Privacy module)

- [x] 30 events `ANL-001..030` defined with version, when fired, parameters, consent category, offline rule, dedupe key and purpose.
- [x] No event fires before required consent; decline is as easy as accept and blocks nothing; withdrawal deletes the queue; consent state persisted.
- [x] Events are `snake_case`, versioned, routed through abstract `GAME-ANALYTICS-01`; no vendor named.
- [x] Funnels/KPIs have formulas, `ASM` targets and decision rules; N/A funnels listed with reasons.
- [x] Technical health events and log sanitisation specified.
- [x] Experiments limited to clarity/presentation with guardrails, sample and rollback; manipulative tests forbidden.
- [x] Explicit warning-sign rule: fix the design, never add pressure/ads.
- [x] `session_end` includes `level_complete`, `session_goal`, `user_quit`, `app_backgrounded`, `error` reasons.
- [x] Compliance with ethics rule 14 verified at design; runtime verification `HOLD` until build tests (`TC-ANL-001..006`).

**Compliance note:** This file owns analytics events, consent gating and KPI rules. Legal data inventory/privacy policy outline live in `release-legal.md`; consent UI lives in `screens-and-ui.md` `SCR-SYS-03`; technical adapter/interfaces live in `technical-plan.md`. No analytics claim or KPI is measured yet — all are `ASM`/design-stage.
