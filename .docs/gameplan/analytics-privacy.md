# Analytics and Privacy — Conveyor Jam — The Last Delivery

Owner module: `modules/analytics-and-privacy.md`. Legal disclosure, data inventory and privacy policy outline live in `release-legal.md` §5. Consent UI lives in `screens-and-ui.md` (`SCR-SYS-03`, `SCR-SYS-02`). System wrapper `GAME-ANALYTICS-01` / `GAME-CONSENT-01` are described in `technical-plan.md`.

Activation: **ACTIVE** (Standard preset, minimal consent-gated telemetry to validate difficulty, deadline fairness, tutorial clarity and pacing). Business model premium, no ads, no IAP, no notifications, no retention features → no ad, purchase or notification events exist.

All numbers are `ASM`. No personal data is collected.

## 1. Principles and privacy

- **Consent first:** no analytics event of any kind fires before the player explicitly chooses "Share usage data" on `SCR-SYS-03`. Default state is **off**. Declining keeps the game 100 % playable and changes nothing in gameplay, content, hints, story or endings. Consent can be withdrawn at any time from Settings; withdrawal takes effect immediately and queued unsent events are deleted.
- **No personal data:** no names, emails, account IDs, phone numbers, contacts, location, advertising identifiers (no IDFA/GAID), device serials, photos, microphone/camera, free-text input, clipboard or installed-app lists. The only identifier is a **random per-install ID** (UUID generated on device, resettable by clearing app data/reinstall) used solely for dedupe and session stitching.
- **Data minimisation:** only what answers the stated questions (difficulty, deadline fairness, pacing, tutorial clarity, technical health). Save data, settings, consent and the Delivery Archive stay on-device and are never transmitted.
- **Consent record:** the local consent choice (`on/off`, timestamp) is saved offline and respected offline. The single `consent_changed` event is the only signal sent when the player has accepted; when the player declines, nothing is sent.
- **Offline queue:** consented events are queued when offline (cap **200 events**, oldest dropped first), stored with timestamp and dedupe key, flushed in batches of ≤ 20 on reconnect with exponential backoff (5 s → 10 s → 20 s → 60 s max). Duplicate keys are discarded device-side.
- **Abstract wrapper only:** `GAME-ANALYTICS-01` exposes `Track(eventId, params)`, `SetConsent(bool)`, `Flush()`; no vendor SDK is named in this package and none is hard-wired into gameplay.
- **No PII in logs:** errors are logged as catalog error codes (`ERR-*`) and sanitized context enums; never stack file paths, tokens, save contents or personal data.
- **Child-directed mode:** audience is 13+ (`ASM-004`); no child-directed specific data collection exists because no personal data or advertising ID is collected at all. If OQ-008 changes the audience to under-13, analytics is reduced to on-device-only (no transmission) unless legal review approves otherwise.
- **Warning signs get design fixes:** if telemetry shows frustration or drop-off, the response is to fix the room, deadline margin, prompt, timing or copy — never to add pressure, timers, streak guilt, ads or purchases.

## 2. Event schema

All events `snake_case`, version 1, prefixed logically by `ANL` ID in the registry; `install_id` (random UUID) and `session_id` (random UUID per launch) are attached by the wrapper to every event, never as gameplay parameters. Consent category is `Analytics` for all events except `consent_changed` (`Consent`). Every event is `Offline allowed = Yes`.

| Event ID | Event name | Version | When fired | Parameters (name: type, required/optional) | Consent category | Offline allowed? | Dedupe key | Purpose / decision |
|---|---|---|---|---|---|---|---|---|
| `ANL-001` | `app_open` | 1 | Cold start reaches Main Menu, only if consent is already granted | `app_version`:string req; `platform`:enum `ios\|android\|windows\|macos` req | Analytics | Yes | `app_open:{install_id}:{launch_ts}` | Sessions, version/platform mix |
| `ANL-002` | `first_open` | 1 | First Main Menu after install, only if consent granted | `app_version`:string req; `platform`:enum req | Analytics | Yes | `first_open:{install_id}` | Onboarding funnel start |
| `ANL-003` | `session_start` | 1 | Main Menu shown (consented sessions) | `session_id`:uuid req | Analytics | Yes | `session_start:{session_id}` | Session count, length |
| `ANL-004` | `session_end` | 1 | App backgrounded, quit, or consent withdrawn (only if session_start was sent) | `session_id`:uuid req; `duration_s`:int req; `reason`:enum `room_complete\|session_goal\|user_quit\|app_backgrounded\|error` req | Analytics | Yes | `session_end:{session_id}` | Session length distribution, quit reasons |
| `ANL-005` | `tutorial_step` | 1 | A tutorial prompt is completed by the taught action | `room_id`:string req; `step_id`:string req (`TUT-001`..`TUT-012`) | Analytics | Yes | `tutorial_step:{install_id}:{room_id}:{step_id}` | Tutorial clarity funnel |
| `ANL-006` | `tutorial_complete` | 1 | First room tutorial steps finished (`TUT-001`/`TUT-002`) | `room_id`:string req | Analytics | Yes | `tutorial_complete:{install_id}` | First-session onboarding success |
| `ANL-007` | `room_start` | 1 | Begin tapped on pre-room card | `room_id`:string req; `chapter`:string req; `type`:enum req; `entry`:enum `map\|next\|replay` req | Analytics | Yes | `room_start:{session_id}:{room_id}:{attempt_seq}` | Room funnel start; replay rate |
| `ANL-008` | `room_complete` | 1 | Final delivery resolved (`SYS-010`) | `room_id`:string req; `time_in_room_ticks`:int req; `hints_used`:int req; `plan_paused_ticks`:int req; `restarts_used`:int req; `retries_used`:int req; `star_changes`:int req; `clean_run`:bool req | Analytics | Yes | `room_complete:{session_id}:{room_id}:{attempt_seq}` | Difficulty curve, hint/retry rates, pacing |
| `ANL-009` | `room_fail` | 1 | Fail overlay shown (`SYS-008`) | `room_id`:string req; `reason`:enum `misdelivery\|deadline` req; `at_tick`:int req; `failed_package`:string opt; `failed_deadline`:string opt | Analytics | Yes | `room_fail:{session_id}:{room_id}:{attempt_seq}:{fail_seq}` | Frustration and deadline-fairness signals |
| `ANL-010` | `room_retry` | 1 | Retry tapped on fail overlay | `room_id`:string req; `reason`:enum req; `attempt_seq`:int req; `hint_on_retry`:bool req | Analytics | Yes | `room_retry:{session_id}:{room_id}:{attempt_seq}` | Retry behaviour; hint-on-retry usage |
| `ANL-011` | `restart_used` | 1 | Restart Room tapped in Pause | `room_id`:string req; `at_tick`:int req | Analytics | Yes | `restart_used:{session_id}:{room_id}:{restart_seq}` | Planning-reset signals |
| `ANL-012` | `room_quit` | 1 | Quit to Map from Pause or Back to Map from fail overlay | `room_id`:string req; `time_in_room_ticks`:int req; `hints_used`:int req; `from`:enum `pause\|fail` req | Analytics | Yes | `room_quit:{session_id}:{room_id}:{quit_seq}` | Abandon signals |
| `ANL-013` | `plan_paused` | 1 | Plan (planning pause) toggled on | `room_id`:string req; `at_tick`:int req | Analytics | Yes | `plan_paused:{session_id}:{room_id}:{plan_seq}` | Whether players use the pause/planning aid (accessibility) |
| `ANL-014` | `memory_discovered` | 1 | A package story card (`PKG`) is shown for the first time on this profile | `pkg_id`:string req; `room_id`:string req | Analytics | Yes | `memory_discovered:{install_id}:{pkg_id}` | Story reach; archive completion |
| `ANL-015` | `hint_used` | 1 | Bolt hint popup opened or tier advanced | `room_id`:string req; `tier`:int 1–3 req | Analytics | Yes | `hint_used:{session_id}:{room_id}:{tier_seq}` | Hint reliance per room; tier usefulness |
| `ANL-016` | `star_set` | 1 | Priority ★ moved to a package or cleared | `room_id`:string req; `pkg_id`:string opt; `cleared`:bool req; `at_tick`:int req | Analytics | Yes | `star_set:{session_id}:{room_id}:{star_seq}` | Use of priority mechanic |
| `ANL-017` | `package_delivered` | 1 | A package resolves as delivered (before misdelivery/mismatch) | `pkg_id`:string req; `room_id`:string req; `at_tick`:int req; `kind`:enum `standard\|special\|damaged\|locked_memory` req | Analytics | Yes | `package_delivered:{session_id}:{room_id}:{pkg_id}` | Per-package delivery timing; difficulty of individual parcels |
| `ANL-018` | `setting_changed` | 1 | Any setting changed in `SCR-SYS-02`/`SCR-SYS-06`/`SCR-PLAY-05` | `setting`:enum `sfx_volume\|music_volume\|haptics\|reduced_motion\|high_contrast\|colour_mode\|text_size\|tutorial_prompts\|hint_on_retry` req; `value_bucket`:string req (e.g. `on`, `off`, `100`, `150`, `low\|mid\|high`) | Analytics | Yes | `setting_changed:{install_id}:{setting}:{value_bucket}:{day}` | Accessibility uptake, defaults |
| `ANL-019` | `consent_changed` | 1 | Player chooses Share or Don't share, or toggles in Settings | `consent`:enum `on\|off` req; `surface`:enum `first_launch\|settings\|consent_chip` req | Consent | Yes | `consent_changed:{install_id}:{consent_seq}` | Consent audit trail (local; only "on" choices are transmitted) |
| `ANL-020` | `error_logged` | 1 | Recoverable/runtime error caught by handler | `error_code`:string req (`ERR-*` catalog); `context`:enum `boot\|room_load\|save\|audio\|ui` req | Analytics | Yes | `error_logged:{install_id}:{error_code}:{minute_bucket}` | Technical health (sanitized, rate-limited 1/min/code) |
| `ANL-021` | `save_failed` | 1 | Save write fails | `reason`:enum `storage_full\|io_error\|write_failed` req | Analytics | Yes | `save_failed:{install_id}:{reason}:{hour_bucket}` | Save reliability |
| `ANL-022` | `deadline_satisfied` | 1 | A `deadline` package is delivered before its limit | `room_id`:string req; `deadline_id`:string req; `remaining_ticks`:int req; `limit_ticks`:int req | Analytics | Yes | `deadline_satisfied:{session_id}:{room_id}:{deadline_id}` | Deadline fairness: margin distribution |
| `ANL-023` | `planning_pause_reminder_shown` | 1 | The gentle Plan-button pulse fires at a critical deadline moment (max once per room) | `room_id`:string req; `at_tick`:int req | Analytics | Yes | `planning_pause_reminder_shown:{session_id}:{room_id}` | Whether the accessibility reminder is seen/needed |
| `ANL-024` | `story_skipped` | 1 | Skip tapped during a story card/beat | `beat_id`:string req; `at_line`:int 1–2 req | Analytics | Yes | `story_skipped:{session_id}:{beat_id}:{sequence}` | Story pacing (high skip → shorten/move cards) |
| `ANL-025` | `story_completed` | 1 | Story card/beat shown to the end naturally or advanced after last line | `beat_id`:string req; `duration_ms`:int req | Analytics | Yes | `story_completed:{session_id}:{beat_id}:{sequence}` | Story completion vs skip |
| `ANL-026` | `map_opened` | 1 | Delivery Map opened | `from`:enum `menu\|room_complete\|back` req; `delivered_count`:int req | Analytics | Yes | `map_opened:{session_id}:{map_seq}` | Navigation flow |
| `ANL-027` | `archive_viewed` | 1 | Delivery Archive opened | `discovered_count`:int req; `total_count`:int req (=46 packages) | Analytics | Yes | `archive_viewed:{session_id}:{archive_open_seq}` | Story engagement |
| `ANL-028` | `chapter_complete` | 1 | Chapter closing beat finished/skipped | `chapter`:string req; `time_in_chapter_ticks`:int req; `hints_total`:int req; `retries_total`:int req | Analytics | Yes | `chapter_complete:{install_id}:{chapter}` | Chapter completion rate and pacing |
| `ANL-029` | `ending_complete` | 1 | Ending card dismissed to menu | `time_to_finish_s`:int req; `packages_delivered`:int req (=46) | Analytics | Yes | `ending_complete:{install_id}` | Full-game completion |
| `ANL-030` | `chapter_start` | 1 | First room of a chapter begins | `chapter`:string req | Analytics | Yes | `chapter_start:{install_id}:{chapter}` | Chapter funnel |

**Events that do NOT exist (explicit N/A):** `ad_offer_*`, `ad_started/completed/failed`, `interstitial_shown`, `purchase_*`, `daily_reward_claimed`, `streak_status`, `notification_opened`, `rate_us_shown`, `booster_used` — no ads, IAP, boosters, daily loop, notifications or rate prompts exist under ASM-003. They must not be implemented.

**Install/session parameters attached by the wrapper (not listed per row):** `install_id` (random UUID, resettable), `session_id` (random UUID per launch), `app_version` (string), `schema_version` (int). No other automatic parameters; no device model string, no OS user name, no location; optional coarse `locale_language` (e.g., `en`) only if needed for string QA.

## 3. Funnels and healthy-engagement KPIs

All targets are `ASM` starting values; validate after soft launch if one happens; they are informational for a premium game, not growth targets.

| KPI | Formula | Segment / window | Target / healthy range (ASM) | Warning threshold (ASM) | Likely cause | Design action | Owner | Cadence |
|---|---|---|---|---|---|---|---|---|
| Onboarding completion | `tutorial_complete` / `first_open` | First session | ≥ 90 % | < 80 % | Prompt unclear, too long, bug | Rewrite prompt copy `TUT-001/002`, shorten delay | Designer | Weekly during test |
| First-room completion | `room_complete(LVL-01-01)` / `room_start(LVL-01-01)` | First session | ≥ 92 % | < 85 % | Belt affordance unclear | Enlarge highlight, strengthen `ANM-OBJ-001`, tap hint | Designer | Weekly |
| Room funnel win rate | `room_complete` / `room_start` per room | Per room, all sessions | Within ±15 pts of `levels.md` §2 target | > 20 pts below target or > 15 pts above (too easy) | Level too hard/easy | Tune layout, add/remove mechanism, adjust teaching | Designer | Weekly during playtest |
| Room time | median `time_in_room_ticks` × 0.25 s per room | Per room | 0.7×–1.4× `expected_time_s` | > 1.5× expected | Confusing step, hidden rule | Add nudge in hint tier 1, simplify first step, revisit teaching | Designer | Weekly |
| Fail rate per room | `room_fail` / `room_start` | Per room | ≤ 25 % (≤ 10 % on non-timed rooms) | > 25 % on a non-timed room or > 45 % overall | Unfair rule, unclear destination, deadline too tight | Check reason mix: `misdelivery` → clarity; `deadline` → widen margin; revisit teaching | Designer | Weekly |
| Misdelivery fail share | `room_fail{reason:misdelivery}` / `room_fail` | Per room | Informational | > 60 % of fails in late rooms | Tag/chute matching unclear | Strengthen tag badges on chute/package, re-teach matching | Designer | Weekly |
| Deadline margin | median `remaining_ticks` / `limit_ticks` in `deadline_satisfied` | Timed rooms | ≥ 25 % remaining on first-try solves | < 10 % typical or > 60 % typical (no tension) | Deadline too tight/loose | Recompute from solver; tune `tick_limit` (keep ≥ margin rule) | Designer | Weekly |
| Retries per room | `room_retry` / `room_start` | Per room | ≤ 1.0 average | > 2.5 | Frustration or confusing first minutes | Review room, offer plan reminder earlier, simplify | Designer | Weekly |
| Plan pause usage | share of rooms with ≥ 1 `plan_paused` | Timed rooms | 15–70 % (informational) | < 5 % on timed rooms | Players unaware of Plan | Strengthen first-time Plan prompt in LVL-01-06 | Designer | Weekly |
| Hints per room | `hint_used` / `room_complete` | Per room | ≤ 1.0 average | > 2.0 | Rule not learned or room unfair | Re-teach rule before room, add teaching room, check solution clarity | Designer | Weekly |
| Star changes per room | `star_set` / `room_start` (rooms with express sorter) | Priority rooms | ≥ 0.8 average | < 0.3 | Priority mechanic unnoticed | Emphasise ★ button and express sorter badge | Designer | Weekly |
| Abandon rate per room | `room_quit` / `room_start` | Per room | ≤ 8 % | > 15 % | Frustration or pacing break | Review room length/fail rate; offer gentle auto-assist; check story placement | Designer | Weekly |
| Story card skip rate | `story_skipped` / (`story_completed` + `story_skipped`) | Per beat/package | ≤ 35 % | > 60 % | Card too long or poorly placed | Shorten lines, move card after Room Complete | Narrative designer | Weekly |
| Chapter completion | `chapter_complete(ch)` / `chapter_start(ch)` | Per chapter | Ch1 ≥ 85 %, Ch2 ≥ 75 %, Ch3 ≥ 65 %, Ch4 ≥ 60 % | 15 pts below target | Difficulty wall or fatigue | Inspect room funnel for the failing room; add relief | Designer | Weekly during test |
| Full-game completion | `ending_complete` / `first_open` | All time | ≥ 50 % (cohort, informational) | < 30 % | Late-game difficulty or pacing | Tune Ch4 rooms, shorten expert rooms | Designer | Monthly |
| Session length | median `duration_s` from `session_end` | Sessions | 10–20 min | < 6 min or > 45 min | Pacing | Check room length & stopping cues | Designer | Weekly |
| Rooms per session | `room_complete` / `session_start` | Sessions | 2–4 | < 1.5 | Room too long / frustrating | Shorten rooms, check abandonment | Designer | Weekly |
| Hint-on-retry usage | `room_retry{hint_on_retry:true}` / `room_retry` | Sessions | informational | — | — | Keep as optional toggle | Designer | Monthly |
| Accessibility uptake | share of `setting_changed` with `reduced_motion=on`, `text_size=150`, etc. | All time | informational | — | — | Ensure modes respected; no design change required | Designer | Monthly |
| Crash-free sessions | sessions without fatal `error_logged` / sessions | Rolling 7 days | ≥ 99.5 % | < 99 % | Defect | Hotfix P0 | Programmer | Per build/release |
| Save failure rate | `save_failed` / sessions | Rolling 7 days | ≤ 0.5 % | > 2 % | Storage / IO bug | Fix write path, inspect device storage cases | Programmer | Per build |
| D1 / D7 return (informational only) | returning installs / installs | Cohort | Not a KPI target (premium story game; no retention features) | — | — | Never add streaks/notifications/ads to raise it | — | Post-launch review only |
| Thank You Test | playtest yes/no + optional store sentiment | Playtest rounds | ≥ 4/5 yes in prototype round | < 3/5 yes | Experience mismatch | Revise prototype before content production | Designer | Per playtest round |

**Decision rules (mandatory):** when any warning threshold is crossed, the owner applies a **design fix** in the next build and logs a `DEC` when the fix changes a rule or number. Never respond with pressure mechanics, timers, streak guilt, ads, purchases or grind. If a `room_quit` spike coincides with a story card, move the card to Room Complete.

## 4. Technical health

- Tracked via `ANL-020 error_logged`, `ANL-021 save_failed`, session start/end and the wrapper's fatal-hook that records a sanitized `ERR-*` code on next launch.
- Error code catalog example: `ERR-ROOM-001` room data failed validation; `ERR-ROOM-002` room scene load timeout; `ERR-ROOM-003` solver/validator mismatch reported at runtime; `ERR-SAVE-001` atomic replace failed; `ERR-SAVE-002` backup restore used; `ERR-AUDIO-001` clip missing; `ERR-UI-001` navigation target missing. Catalog lives in `technical-plan.md`.
- Log sanitization: logs contain event name, error code, room/screen ID and timestamps only; no file paths, no save blobs, no device/user identifiers.
- No automatic crash-reporting SDK ships without the same consent gate; if a platform crash reporter is used it is mentioned in the privacy policy and governed by `POL` rows (`release-legal.md`).

## 5. Experimentation and safeguards

- **Feature flags / kill switches (`GAME-FLAGS`, local config + optional remote config not required):** `tutorial_enabled`, `hint_tier3_enabled`, `plan_reminder_enabled`, `character_anim_quality` (low/high for low-end), `analytics_enabled` (default off until consent). Every flag has a safe default when config is unavailable; the game is fully playable with all remote config missing.
- **A/B tests:** limited to presentation and clarity: tutorial prompt wording, hint tier-1 text, pacing of story cards (auto-advance delay), deadline warning cue. **Never tested:** manipulative pressure, pay-to-win (no payments), hidden costs, reward reduction, darkened patterns, consent wording that nudges acceptance, story framing that shames.
- Each experiment states sample size (≥ 200 completed rooms per arm for room-level metrics, ASM), primary metric, guardrail metrics (room quit rate, fail rate, story skip rate, Thank You Test in playtests) and rollback rule (revert flag if guardrail worsens > 10 %). Results go in `registers/decision-log.md`.

## 6. Acceptance checklist

- [x] Event schema covers required tracking (sessions, tutorial, room start/complete/fail/retry/quit, hints, settings, consent, errors) with version, parameters, consent category, offline rule, dedupe key and purpose; non-existent categories explicitly N/A.
- [x] No event fires before required consent; reject equals accept; withdrawal works and deletes queued events.
- [x] Events are `snake_case`, versioned and routed through an abstract wrapper.
- [x] Funnels and KPIs have formulas, targets marked `ASM` and decision rules with warning thresholds.
- [x] Technical health events and log sanitization are specified.
- [x] Experiments have guardrails and rollback; no manipulative tests.
- [x] Warning-sign rule is explicit: fix the design, not pressure/ads.
- [ ] Implementation verified on a build (pre-consent zero events, recorder adapter) — **HOLD — awaiting build (TC-ANL-001..006)**.

**Compliance note:** analytics is optional and off by default (REQ-023; `ETH-026`, `ETH-031`). No PII, no advertising IDs, no ads, no purchases. `ANL-001`..`ANL-030` are registered in `registers/id-registry.md` and traced in `registers/traceability.csv`. Legal disclosure, data inventory and the privacy policy outline are in `release-legal.md` §5.
