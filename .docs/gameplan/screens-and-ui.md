# UI, Screens and Design System — Conveyor Jam — The Last Delivery

Owner module: `modules/ui-and-screens.md`. Measurable accessibility rules are owned by `accessibility-localization.md`; animation/sound IDs by `animation-audio.md`; reward colours by `references/game-feel-and-reward.md`; full asset contracts by `art-assets.md`.

Conventions: `ASM` on all unvalidated numbers. Reference resolution **1920 × 1080 landscape**. Touch-first (mobile landscape), mouse + keyboard parity on desktop.

## 1. Screen map and flow

| Screen ID | Name | Type | Purpose |
|---|---|---|---|
| `SCR-BOOT-01` | Splash & Loading | Screen | Studio/title splash, load save/config, route to menu |
| `SCR-MENU-01` | Main Menu | Screen | Continue/Start, Delivery Map, Delivery Archive, Settings, Credits |
| `SCR-MENU-02` | Delivery Map | Screen | Chapter & room select; districts relit as rooms are solved |
| `SCR-MENU-03` | Delivery Archive | Screen | Revisit delivered package stories, recipients and Rollo's personality lines |
| `SCR-SYS-01` | Pause | Popup | Resume, Restart Room, Settings, Quit to Map |
| `SCR-SYS-02` | Settings | Screen/popup | Audio, accessibility, controls info, privacy entry |
| `SCR-SYS-03` | Privacy & Consent | Popup | Analytics opt-in choice (equal accept/decline) |
| `SCR-SYS-04` | Credits & Licences | Screen | Credits, fonts/audio licences, version |
| `SCR-SYS-05` | Dialog (Error / Storage / Confirm / Exit) | Popup | Generic modal for error, save warning, confirmations |
| `SCR-SYS-06` | How to Play | Screen | Control/mechanic reference + replay tips index |
| `SCR-PLAY-01` | Pre-Room Card | Overlay | Room title, package/destination preview, one-line goal, Begin |
| `SCR-PLAY-02` | Gameplay Room + HUD | Screen | The conveyor room, package cards, deadline meters, ★ selector, Plan/Pause/Hint |
| `SCR-PLAY-03` | Story Card Overlay | Overlay | Package story cards / narration beats (max 2 lines, skippable; auto-pauses ticks) |
| `SCR-PLAY-04` | Room Complete | Overlay | Closure summary: deliveries, hints used, archive cards, Next/Replay/Map |
| `SCR-PLAY-05` | Delivery Stalled (Fail / Retry) | Overlay | Plain-language fail reason, Retry primary, Back to map, optional hint-on-retry toggle |
| `SCR-PLAY-06` | Hint Popup | Popup | Bolt 3-tier hint / planning-pause reminder |
| `SCR-PLAY-07` | Chapter / Ending Card | Screen | Chapter ceremony and the final ending + epilogue card |
| `SCR-TUT-01` | Tutorial Coach Overlay | Overlay | Contextual prompts `TUT-001`..`TUT-012` inside `SCR-PLAY-02` |

### Conditional screens that are `N/A` in this game

| Template screen | Status | Reason |
|---|---|---|
| Shop | `N/A — no purchases or currency (ASM-003; economy NOT APPLICABLE)` | — |
| Purchase / Restore | `N/A — no IAP (ASM-003)` | — |
| Ad offer popups / Ad interstitials | `N/A — no ads; Monetization NOT APPLICABLE (ASM-003, OQ-002)` | — |
| Daily Reward | `N/A — no daily loop (Retention NOT APPLICABLE)` | — |
| Daily Puzzle | `N/A — no daily content` | — |
| Language picker | `N/A — single launch language English (ASM-013); string keys externalised; a language row appears in Settings only when a second language ships` | — |
| Consent Management (ad consent) | `N/A — no ads; single analytics consent lives in SCR-SYS-03` | — |
| Parent Gate | `N/A — no purchases, no external links beyond the public privacy policy/credits URLs (opened in system browser), no UGC or chat; audience 13+ (ASM-004)` | — |
| Notification Settings | `N/A — no notifications exist (Retention NOT APPLICABLE)` | — |
| Rate prompt | `N/A — no in-app rating prompt in MVP; optional post-launch, subject to the rate-prompt rule in modules/ui-and-screens.md §3` | — |
| Pre-Level "reward preview" | `N/A — no reward previews; the pre-room card lists only the packages/destinations and the goal line` | — |
| Offline / Error popup | Covered by `SCR-SYS-05` (game is fully offline; storage/load errors only) | — |

### Flow (every navigation path)

```mermaid
flowchart TD
  BOOT[SCR-BOOT-01 Splash] --> MENU[SCR-MENU-01 Main Menu]
  MENU -->|first launch, once| CONSENT[SCR-SYS-03 Privacy & Consent]
  MENU -->|Start/Continue| MAP[SCR-MENU-02 Delivery Map]
  MENU --> MAP
  MENU --> ARCH[SCR-MENU-03 Delivery Archive]
  MENU --> SET[SCR-SYS-02 Settings]
  MENU --> CRED[SCR-SYS-04 Credits]
  SET --> CONSENT
  SET --> HOW[SCR-SYS-06 How to Play]
  MAP -->|unlocked room| CARD[SCR-PLAY-01 Pre-Room Card]
  MAP --> MENU
  ARCH -->|Play story card| CARDVIEW[SCR-PLAY-03 Story Card Overlay]
  CARDVIEW --> ARCH
  CARD --> PLAY[SCR-PLAY-02 Gameplay Room]
  CARD --> MAP
  PLAY <--> TUT[SCR-TUT-01 Coach]
  PLAY <--> PAUSE[SCR-SYS-01 Pause]
  PAUSE --> SET
  PAUSE -->|Restart| PLAY
  PAUSE -->|Quit to Map| MAP
  PLAY -->|delivery with story beat| STORY[SCR-PLAY-03 Story Card Overlay]
  STORY --> PLAY
  PLAY --> HINT[SCR-PLAY-06 Hint Popup]
  PLAY -->|misdelivery or deadline expiry| FAIL[SCR-PLAY-05 Delivery Stalled]
  FAIL -->|Retry| PLAY
  FAIL -->|Back to map| MAP
  PLAY -->|all packages delivered| DONE[SCR-PLAY-04 Room Complete]
  DONE -->|Next room| CARD
  DONE -->|Replay| PLAY
  DONE -->|Back to map| MAP
  DONE -->|Last room of chapter| CHAP[SCR-PLAY-07 Chapter Card]
  CHAP --> CARD
  PLAY -->|LVL-04-06 final delivery| END[SCR-PLAY-07 Ending Card]
  END --> MENU
  END --> CRED
  ANY[any screen] -->|error/save/confirm| DIALOG[SCR-SYS-05 Dialog]
```

- **Android back button:** gameplay → Pause (`SCR-SYS-01`); popup → closes top popup first, then parent; `SCR-SYS-02` back → previous screen; `SCR-MENU-01` back → Exit confirm; `SCR-PLAY-05` back → Back to map; `SCR-MENU-02` back → Menu.
- **Web/desktop focus loss:** saves progress atomically, pauses gameplay (`SYS-013`), ducks audio; resize re-runs CanvasScaler + safe-area root; fullscreen exit handled as resize.
- **Home/quit confirmation:** only on Main Menu exit (`SCR-SYS-05` confirm); unfinished rooms restart from their initial state; completed rooms are saved.
- **Purchase / consent / parent-gate paths:** Consent reachable from first-launch Main Menu and Settings; no purchase or parent-gate path exists.
- **Deep link from notification:** `N/A — no notifications`.

## 2. Screen specifications

Every screen shares the design tokens (§5), typography (§6), layout (§7), 2.5D look (§4) and component states (§8). `ANM`/`SFX`/`MUS` IDs are defined in `animation-audio.md`; asset IDs in §9 and `art-assets.md`; analytics events in `analytics-privacy.md`.

### `SCR-BOOT-01` Splash & Loading
| Field | Content |
|---|---|
| Purpose | Title lockup while save, settings and strings load; route to Main Menu |
| Requirement IDs | REQ-020, REQ-021 |
| Preconditions | App launch |
| Layout | Full-screen `--bg-deep #0B0F16`; centre logo lockup `AST-UI-002`; bottom-centre loading spinner `AST-UI-030`; bottom-right version text 22 px `--text-secondary` |
| Elements | Logo image, spinner, version text (no buttons) |
| States | Loading; Ready (auto-route after ≥ 600 ms logo display; total ≤ 3.5 s cold start target); Error → `SCR-SYS-05` |
| Actions | Auto → `SCR-MENU-01`; `ANL-001 app_open` (consented only) |
| Animations in / out | `ANM-UI-001` fade-in 600 ms / `ANM-UI-002` cross-fade 300 ms; spinner `ANM-UI-030` loop |
| Sounds | `MUS-001` fades in 800 ms |
| Back behaviour | Ignored during load; OS back exits with save safe |
| Edge cases | Load > 3.5 s keeps spinner + title; corrupted save → backup or fresh-profile dialog `SCR-SYS-05`; storage unavailable → continue in memory, warn once |
| Accessibility | Screen-reader announces "Conveyor Jam — The Last Delivery, loading"; reduced motion: static logo, no fade, spinner replaced by "Loading…" text |
| Analytics | `ANL-001 app_open` (consented sessions only) |

### `SCR-MENU-01` Main Menu
| Field | Content |
|---|---|
| Purpose | Continue the route, open map, Delivery Archive, Settings, Credits |
| Requirement IDs | REQ-009, REQ-014, REQ-023 |
| Preconditions | Boot complete |
| Layout | Background key art (`AST-STORE-002` as menu backdrop: Rollo on Depot 9's ledge, belts and city lights) with `ANM-VFX-014` dust drift; title lockup top-centre `AST-UI-002`; primary action large lower-third centre (Continue / Start Journey); secondary row of 3 buttons below it: Delivery Map, Delivery Archive, Settings; bottom-left Credits text button; bottom-right version + consent status chip ("Usage data: On / Off") |
| Elements | PrimaryButton (`AST-UI-010`–`013`), 3 SecondaryButtons (`AST-UI-014`–`017`), Credits text button, consent chip, background art |
| States | First launch (no save: primary = "Start Journey"); returning (primary = "Continue · <room title>"); completed (primary = "Revisit the Sorting Core", Archive enabled); consent chip On/Off |
| Actions | Continue/Start → `SCR-MENU-02`; Delivery Map → `SCR-MENU-02`; Delivery Archive → `SCR-MENU-03`; Settings → `SCR-SYS-02`; Credits → `SCR-SYS-04`; consent chip → `SCR-SYS-03`; `ANL-003 session_start` (consented) |
| Animations in / out | `ANM-UI-002` in 300 ms; buttons `ANM-UI-010/011/012/013`; out to Map `ANM-UI-002` |
| Sounds | `MUS-001` loop; `SFX-UI-001` button, `SFX-UI-002` back |
| Back behaviour | Opens `SCR-SYS-05` Exit confirm ("Leave the game? / Stay / Exit") |
| Edge cases | Rapid double-tap → 300 ms navigation debounce; first-launch consent dialog auto-shows once after menu appears; 150 % text wraps secondary row to two lines above the primary button |
| Accessibility | Focus order: Primary → Map → Archive → Settings → Credits → consent chip; 96×96 px targets; screen-reader labels follow visible text; reduced motion: no background drift, no button breathing |
| Analytics | `ANL-003 session_start`; `ANL-002 first_open` (consented) |

### `SCR-MENU-02` Delivery Map
| Field | Content |
|---|---|
| Purpose | Choose an unlocked room; see the relit districts and delivery progress |
| Requirement IDs | REQ-009, REQ-014, REQ-015 |
| Preconditions | Save loaded or returned from room |
| Layout | Full-screen map `AST-MAP-001` (four district regions across four chapters: Depot 9/Outer Beltways → Residential Ring/Lost & Found → Sorting Halls → Sorting Core); chapter banner plates `AST-MAP-007` along top; 24 room nodes `AST-MAP-002/003/004/005` on district routes joined by route-thread segments `AST-MAP-009`; Rollo marker `AST-MAP-008` on the current node; archive markers `AST-MAP-006` near rooms with delivered story cards; bottom-right progress `AST-UI-070/071` ("Deliveries N/24") + Back + Archive icon buttons |
| Elements | Map art, 24 nodes (icon-button component), Rollo marker, archive markers, progress bar, Back + Archive icon buttons |
| States | Node locked (desaturated + lock `AST-UI-055`), current (pulse ring), solved (lit), finale (parcel-star emblem), district relit after chapter complete; empty progress on new save |
| Actions | Tap unlocked node → `SCR-PLAY-01`; locked node → `ANM-UI-015` wiggle + `SFX-UI-008` + toast "Deliver the previous room's parcels to wake this route."; Archive → `SCR-MENU-03`; Back → `SCR-MENU-01`; `ANL-026 map_opened` |
| Animations in / out | `ANM-UI-002` in; `ANM-MAP-001` node unlock burst, `ANM-MAP-002` thread draw, `ANM-MAP-003` Rollo marker move, `ANM-MAP-004` chapter banner reveal, `ANM-MAP-005` completion flourish; ambient `ANM-MAP-006/007/008` |
| Sounds | `MUS-002`; `SFX-MAP-001` node unlock, `SFX-MAP-002` path draw, `SFX-MAP-003` chapter banner; `SFX-UI-001/002` |
| Back behaviour | → `SCR-MENU-01` |
| Edge cases | 21:9 extra width expands margins; 16:9 all 4 regions visible; 150 % text: nodes show icons + short chapter labels, full titles on selection; rapid taps debounced |
| Accessibility | Focus order: chapter banners (4) → unlocked nodes in room order → Archive → Back; screen-reader reads "Room 1-1, The Jammed Morning, solved" / "locked"; reduced motion: no ambient drift, thread draws instantly, flourish becomes static emblem |
| Analytics | `ANL-026 map_opened` |

### `SCR-MENU-03` Delivery Archive
| Field | Content |
|---|---|
| Purpose | Revisit delivered package stories, recipients and Rollo's personality entries; locked silhouettes without pressure |
| Requirement IDs | REQ-014, REQ-015 |
| Preconditions | Main Menu reached; entries unlock on room completion |
| Layout | Left column (32 %): scroll list of ListItems — vignette thumb (`AST-ENV-531`..`538` crops) or, if undiscovered, `AST-UI-034` silhouette "Not delivered yet"; title + chapter tag + recipient. Right column (68 %): story card frame `AST-UI-033` with tag badge (`AST-UI-060`–`065`), package title, recipient, 2-line story card text, vignette image, and a Play button; a second tab "Rollo's Notes" lists Rollo's personality lines (`archive.personality[]`) |
| Elements | Tabs (Packages / Rollo's Notes), ScrollView, ListItems, story card, Play SecondaryButton, Back IconButton |
| States | Empty ("No deliveries logged yet."), list with locked/unlocked items, selected item, playing (opens `SCR-PLAY-03` replay) |
| Actions | Select item → detail; Play → `SCR-PLAY-03` replay (DM-012 quiet); Back → previous screen; `ANL-027 archive_viewed` |
| Animations in / out | `ANM-UI-002` in; list press `ANM-UI-023`; scroll bounce `ANM-UI-024`; card reveal `ANM-UI-026`; out `ANM-UI-002` |
| Sounds | `MUS-002` soft variant; `SFX-UI-001/002`, `SFX-UI-012` tab |
| Back behaviour | → previous screen |
| Edge cases | 150 % text scrolls detail card; empty archive shows only text + Back; ending card appears only after the ending has been seen |
| Accessibility | List items announced "Delivered: <title>, Chapter 2, for <recipient>" / "Not delivered yet"; Play auto-focuses when detail selected; keyboard list navigation ↑/↓ |
| Analytics | `ANL-027 archive_viewed`; replay fires `ANL-025 story_completed` |

### `SCR-SYS-01` Pause
| Field | Content |
|---|---|
| Purpose | Safe pause: resume, restart room, settings, quit to map; ticks and deadlines frozen |
| Requirement IDs | REQ-019, REQ-008, REQ-020 |
| Preconditions | Room in ACTIVE or PLAN_PAUSED |
| Layout | Dimmed room (60 % scrim `#0B0F16`); centre popup panel `AST-UI-031` (E2) 820 × 760 px; title "Paused" 40 px; four stacked buttons (Primary Resume; Secondary Restart Room, Settings, Quit to Map); caption "Time is paused. Progress is saved at every solved room." |
| Elements | Popup panel, 4 buttons, caption |
| States | Open; closing |
| Actions | Resume → previous state (`SYS-003r`); Restart Room → `SYS-011`; Settings → `SCR-SYS-02`; Quit to Map → save entry state + `ANL-012 room_quit` → `SCR-MENU-02` |
| Animations in / out | `ANM-UI-003` open 220 ms / `ANM-UI-004` close 160 ms |
| Sounds | `SFX-UI-005` open, `SFX-UI-006` close; music ducks 6 dB |
| Back behaviour | Resume (closes popup) |
| Edge cases | App background auto-opens Pause on return; double tap Quit debounced 300 ms; simulation resumes from exact tick |
| Accessibility | Focus trapped in popup, default focus Resume; Esc = Resume; screen-reader announces dialog title |
| Analytics | `ANL-012 room_quit` when quitting mid-room; `ANL-013 plan_paused` only for Plan |

### `SCR-SYS-02` Settings
| Field | Content |
|---|---|
| Purpose | Audio, music, haptics, accessibility modes, text size, How to Play, Privacy & Consent, restore defaults |
| Requirement IDs | REQ-013, REQ-016, REQ-017, REQ-018, REQ-019, REQ-023 |
| Preconditions | Reached from Main Menu or Pause |
| Layout | Popup panel `AST-UI-031` (E2) 1200 × 860 px; top tabs: **Audio · Accessibility · Info** (`Tab` component); content rows with label left, control right; bottom-right Close |
| Elements | Tabs; Sliders: Sound effects, Music (0–100 %, default 80 %); Toggles: Haptics (default Off), Reduced motion (Off), High contrast (Off), High-distinction colours (Off), Captions (On, locked on — no VO); SegmentedControl: Text size 100 % / 150 %; SecondaryButtons: How to Play, Privacy & Consent, Restore defaults; Close IconButton |
| States | Each control default/changed/focused; Restore defaults asks `SCR-SYS-05` confirm; captions toggle shown disabled with note "Captions are always on" |
| Actions | Any change applies immediately, saves (debounced 300 ms) and fires `ANL-018 setting_changed {setting, value_bucket}`; How to Play → `SCR-SYS-06`; Privacy & Consent → `SCR-SYS-03`; Close → previous screen |
| Animations in / out | `ANM-UI-003/004`; toggle `ANM-UI-018`; slider `ANM-UI-019/020`; tab underline `ANM-UI-022`; text-size `ANM-UI-028` 220 ms |
| Sounds | `SFX-UI-003/004` toggles, `SFX-UI-011` slider ticks, `SFX-UI-012` tab |
| Back behaviour | Closes Settings → previous screen |
| Edge cases | Text 150 % → rows grow and scroll; sliders clamp; settings persist even if app killed right after change |
| Accessibility | Every control labelled and keyboard reachable (Tab, ↑/↓ rows, ←/→ sliders, Space toggles); screen-reader states "On/Off, 80 %" |
| Analytics | `ANL-018 setting_changed` |

### `SCR-SYS-03` Privacy & Consent
| Field | Content |
|---|---|
| Purpose | Obtain an explicit, equal choice about anonymous usage analytics |
| Requirement IDs | REQ-023 |
| Preconditions | First launch (once) or opened from Settings / consent chip |
| Layout | Popup panel `AST-UI-031` (E2) 900 × 640 px; title "Your data, your choice"; body text; two equal-size buttons side by side: **Share usage data** and **Don't share** (same component, same size); small text link "Read our privacy policy" (opens system browser) |
| Elements | Panel, title, body, 2 equal buttons, privacy link |
| States | No choice yet; currently On; currently Off; link opening |
| Actions | Share → consent = true, save, toast "Thank you — sharing anonymous usage data.", `ANL-019 consent_changed {consent: on}`; Don't share → consent = false, save, toast "No usage data will be shared.", no analytics event; Back/dismiss = same as Don't share |
| Animations in / out | `ANM-UI-003/004` |
| Sounds | `SFX-UI-001`, `SFX-UI-003/004` |
| Back behaviour | Dismiss = stays Off, returns to previous screen |
| Edge cases | No network for privacy link → friendly toast "Couldn't open the browser."; rapid taps debounced 300 ms; choice works offline |
| Accessibility | Equal visual prominence and identical hit areas; screen-reader reads body then buttons in order; 150 % text scrolls body |
| Analytics | `ANL-019 consent_changed` only after a choice (including Declined as a consent record; no other event fires while Off) |

### `SCR-SYS-04` Credits & Licences
| Field | Content |
|---|---|
| Purpose | Credits, font and audio licences, engine/tool licences, version |
| Requirement IDs | — (legal disclosure; see release-legal.md) |
| Preconditions | Reached from Main Menu or Ending |
| Layout | Panel E1 `AST-UI-030` 1200 × 860 px; scrollable sections (Game design & code, Art, Music & sound, Fonts — Sora & Inter under SIL OFL 1.1, Tools, Special thanks); bottom-right Close |
| Elements | ScrollView of text, Close IconButton |
| States | Default; scroll |
| Actions | Close → previous screen; licence links open system browser (only external links in the game) |
| Animations in / out | `ANM-UI-003/004`, scroll bounce `ANM-UI-024` |
| Sounds | `SFX-UI-005/006` |
| Back behaviour | Close → previous |
| Edge cases | Long text scrolls; offline link → toast |
| Accessibility | Screen-reader reads headings and paragraphs; keyboard scroll |
| Analytics | none |

### `SCR-SYS-05` Dialog (Error / Storage / Confirm / Exit)
| Field | Content |
|---|---|
| Purpose | One accessible modal for: room load error, save failure warning, Restore defaults confirm, New Journey confirm, Exit confirm |
| Requirement IDs | REQ-020 |
| Preconditions | Triggered by any screen |
| Layout | Panel `AST-UI-031` (E2) 760 × 480 px; title; one-paragraph body; 1–2 buttons (primary safe action, secondary cancel) |
| Elements | Panel, title, body, buttons |
| States | Variants: Error ("Something interrupted the belt." Retry / Back to map); Storage ("Couldn't save right now — your progress is safe in memory. We'll try again." OK); Confirm ("Reset all progress and begin a new journey?" Cancel / Confirm); Exit ("Leave the game?" Stay / Exit) |
| Actions | Variant-specific; errors never expose raw codes; storage warning never blocks play |
| Animations in / out | `ANM-UI-003/004`; error soft shake on title `ANM-UI-017` |
| Sounds | `SFX-UI-009` soft error; `SFX-UI-001/002` |
| Back behaviour | = Cancel / safe dismiss |
| Edge cases | Retry loops max 2 then Back to map; storage failure keeps in-memory progress; dialog stacks only 1 deep |
| Accessibility | Focus on safe action; screen-reader role=dialog; 150 % text wraps |
| Analytics | `ANL-020 error_logged`, `ANL-021 save_failed` (sanitized, no PII) |

### `SCR-SYS-06` How to Play
| Field | Content |
|---|---|
| Purpose | Control reference and mechanic refresher (belts, jams, diverters, lifts, turntables, tag sorters, express sorter & ★, switches & barriers, power, deadlines, damaged packages, reroutes) |
| Requirement IDs | REQ-012, REQ-013 |
| Preconditions | Reached from Settings or Pause |
| Layout | Panel E1 `AST-UI-030` 1200 × 860 px; horizontal scroll of mechanic cards (icon + 2-line rule + small diagram); bottom-left button "Show tips again in Chapter 1" (re-enables tutorial prompts; does not reset progress); Back |
| Elements | ScrollView cards, toggle button for tips, Back |
| States | Default; tips re-enabled confirmation toast |
| Actions | Scroll cards; re-enable tips → writes `tutorial_complete=false` (prompts only; progress untouched); Back |
| Animations in / out | `ANM-UI-003/004`, `ANM-UI-024` |
| Sounds | `SFX-UI-001/002` |
| Back behaviour | → previous |
| Edge cases | Card diagrams use tag-shape icons + text keys, not baked text images |
| Accessibility | Screen-reader reads each card; keyboard ←/→ between cards |
| Analytics | `ANL-018 setting_changed {setting: tutorial_prompts, value_bucket: on}` |

### `SCR-PLAY-01` Pre-Room Card (overlay)
| Field | Content |
|---|---|
| Purpose | Orient the player: chapter, room title, packages & destinations preview, one-line goal, Begin |
| Requirement IDs | REQ-009, REQ-012 |
| Preconditions | Entering a room from map or Next |
| Layout | Room visible and dimmed (50 % scrim); centre card `AST-UI-030` (E1) 1000 × 640 px: chapter tag 22 px `--accent-amber`; room title 40 px (`room.<id>.title`); package preview row: one mini package card per `PKG` (tag badge `AST-UI-060`–`065` + name) with destination name and deadline chip if any; goal line 28 px (`room.<id>.goal`, ≤ 40 chars, e.g., "Deliver both parcels." / "Keep the medicine on time."); Begin PrimaryButton; Back SecondaryButton |
| Elements | Card, chapter tag, title, package mini-cards, goal line, Begin, Back |
| States | Default; loading state if room data still streaming (Begin disabled + spinner ≤ 0.8 s) |
| Actions | Begin → `SYS-002` ACTIVE, `ANL-007 room_start {room_id}`; Back → `SCR-MENU-02` |
| Animations in / out | `ANM-UI-003` in 220 ms / `ANM-UI-004` out 160 ms; card reveal `ANM-UI-026` |
| Sounds | `SFX-UI-007` room card reveal; chapter music `MUS-003/005/007/009` fades in 800 ms |
| Back behaviour | = Back → Delivery Map |
| Edge cases | Rapid Begin double-tap → 300 ms debounce; package preview wraps to two rows at 150 % text |
| Accessibility | Focus on Begin; screen-reader reads title, package tags/names and goal line |
| Analytics | `ANL-007 room_start` on Begin |

### `SCR-PLAY-02` Gameplay Room + HUD
| Field | Content |
|---|---|
| Purpose | The conveyor room: edit belts/mechanisms, dispatch Rollo, mark ★, read deadline meters, keep the network flowing |
| Requirement IDs | REQ-002..REQ-008, REQ-016..REQ-021, REQ-025 |
| Preconditions | `SYS-002` |
| Layout | World fills 1920 × 1080; camera shows 20 columns of the room (1–3 screens wide) and follows activity/scrolls horizontally; **top-left**: room title 28 px + package cards stack (one card per package: tag badge, name, status "In transit / Delivered / Waiting", ★ button when undelivered; tap card selects/highlights package in room); **top-right**: Pause icon button `AST-UI-018`–`021`; **below top-right**: deadline meters `AST-UI-068`/`AST-UI-070`–`071` (one per deadline: clock icon + bar + remaining ticks as seconds, e.g., "5.5 s"); **bottom-right** cluster (96 px buttons, 16 px gaps): Plan (pause-time) `AST-UI-041`, Restart not in HUD (Pause menu), Hint/Bolt `AST-UI-043`; **bottom-left**: chapter tag 22 px `--text-secondary` + Bolt assistant sprite; HUD status chips (glitch / power / route-change) appear below the package cards |
| Elements | World cells `AST-OBJ-001`..`026` (belts, diverters, lifts, turntables, sorters, express sorter, destinations with tag badges, barriers, switches, jam/broken, catwalk, walls, source hatches, parcel sprite with tag badge, ★ marker); Rollo & Bolt sprites (`ANM-CHAR-*`); HUD package cards, deadline meters, Plan/Pause/Hint icon buttons, status chips; camera drag/auto-follow |
| States | ACTIVE (ticks running); PLAN_PAUSED (banner "Planning — time paused", editable cells glow softly dashed); PAUSED; STORY_CARD; FAILED; COMPLETE; tutorial prompt layer `SCR-TUT-01` |
| Actions | `CTRL-01`..`CTRL-13` (mechanics.md §2): tap belt/diverter/lift/turntable/sorter/switch, tap jam to dispatch Rollo, tap package/card to move ★, Plan toggle, Pause, Hint, pan camera; analytics `ANL-007`, `ANL-008 room_complete`, `ANL-009 room_fail {reason}`, `ANL-010 room_retry`, `ANL-011 restart_used`, `ANL-012 room_quit`, `ANL-013 plan_paused`, `ANL-014 memory_discovered` (package story), `ANL-015 hint_used`, `ANL-016 star_set`, `ANL-024 story_skipped`, `ANL-025 story_completed` |
| Animations in / out | `ANM-CAM-001` enter; `ANM-CAM-002` follow; `ANM-AMB-1xx/2xx/3xx/4xx` ambient layers; `ANM-OBJ-001..023` cell/package motion; `ANM-VFX-001..018` combos/effects; out to Room Complete `ANM-PLAY-001`, to Story Card `ANM-PLAY-002`, to Fail `ANM-PLAY-006` |
| Sounds | Chapter base `MUS-003/005/007/009`; melody layer `MUS-004/006/008/010` enters when any package has been delivered in the room OR a special effect has fired (crossfade 900 ms) and leaves when neither; `SFX-VFX-009` conveyor hum loop (quiet, −18 dB); object SFX per IDs; ambience per layer; haptics `HAP-001..007` if enabled |
| Back behaviour | Android back = Pause (`CTRL-11`); never exits or loses progress |
| Edge cases | Hit boxes ≥ 96 px; adjacent interactive cells resolved by nearest to fingertip; rapid taps debounced 150 ms; app background → Pause + save; low FPS still resolves ticks at fixed 250 ms; 150 % text: package cards grow and scroll, deadline meters keep numerals; 21:9 shows 24 columns, 16:9 shows 20 with camera scroll; notch insets respected by HUD anchors |
| Accessibility | Every interactive cell is keyboard-focusable (Tab cycles: interactive cells left→right → package cards → HUD Plan/Hint/Pause) with `ANM-UI-011` focus ring; screen-reader label per cell ("Belt, pointing east, activate to flip west"; "Jam on belt, activate to dispatch Rollo"); colour-blind and high-contrast modes per `accessibility-localization.md`; reduced motion: no belt scroll, packages teleport per tick state (no glide), no camera motion, no flashes; sound-off: all cues visual; Plan/Pause can freeze ticks at any time |
| Analytics | `ANL-007`, `ANL-008`, `ANL-009`, `ANL-010`, `ANL-011`, `ANL-012`, `ANL-013`, `ANL-014`, `ANL-015`, `ANL-016`, `ANL-024`, `ANL-025`, `ANL-020` |

### `SCR-PLAY-03` Story Card Overlay
| Field | Content |
|---|---|
| Purpose | Deliver a package story card or narration beat (max 2 short lines); auto-pauses ticks; skippable |
| Requirement IDs | REQ-015, REQ-018 |
| Preconditions | Trigger from room delivery, chapter beat or Archive replay |
| Layout | Story card frame `AST-UI-033` (E2 style) centred 1400 × 760 px: left vignette image (`AST-ENV-531`..`538`) with warm edge wash `AST-ENV-501`; right text column: tag badge + package title 40 px, recipient line 24 px `--text-secondary`, story lines 28 px (2 lines); bottom-right Continue button + Skip chip (appears after 0.5 s); narration beats use a simpler top-centre text band |
| Elements | Vignette/card, title, recipient, text lines, tag badge, Continue, Skip |
| States | Line 1 shown → Line 2 shown → closed; replay mode (from Archive: Back closes) |
| Actions | `CTRL-12`: tap/Space advances line; auto-advance line 1 after 4.5 s (ASM), line 2 waits for input; Skip ends; `ANL-025 story_completed`; `ANL-024 story_skipped {beat_id, at_line}`; first-time delivery → `ANL-014 memory_discovered {pkg_id}` + Archive unlock on room complete |
| Animations in / out | `ANM-PLAY-002` (story card in 300 ms, skippable); `ANM-UI-004` close 160 ms |
| Sounds | `MUS-011` swell on story cards; `SFX-CHAR-008` Pip voice chirp, `SFX-CHAR-009` Dispatcher voice loop where the speaker is Pip/Dispatcher; `SFX-UI-006` close |
| Back behaviour | = Skip |
| Edge cases | Input locked except advance/skip; ticks are frozen during the card and resume from the exact tick after; replay from Archive does not re-fire discovery events; 150 % text wraps to two lines per line |
| Accessibility | Text is real text (screen-reader reads both lines); captions inherent; reduced motion: static vignette, no wash animation, instant line swap |
| Analytics | `ANL-024`, `ANL-025`, `ANL-014` |

### `SCR-PLAY-04` Room Complete
| Field | Content |
| --- | --- |
| Purpose | Closure: celebrate, summarise honestly, offer Next / Replay / Back to map |
| Requirement IDs | REQ-008, REQ-014 |
| Preconditions | `SYS-010` after the final delivery beat |
| Layout | Centre popup `AST-UI-031` (E2) 900 × 680 px over softly blurred room; parcel-star emblem stamp top; title "Deliveries Complete" 40 px; room title 28 px; truthful lines: "Packages delivered: N / N", "Hints used: N", "Time: X.X s" (ticks × 0.25 s), and for a new story "Story saved: <PKG title>" with card unlock `AST-UI-033`; buttons: **Next Room** (primary; or "Continue" when last in chapter), Replay (secondary), Back to Map (secondary) |
| Elements | Popup, emblem, title, room title, summary lines, story card thumbnail, 3 buttons |
| States | With new story card / without; last room of chapter (primary becomes Continue → chapter card) |
| Actions | Next → `SYS-014` next room card (or chapter card if last); Replay → restart same room (`ANL-007`); Back to Map → map; `ANL-008 room_complete {room_id, hints_used, time_in_room_ticks, retries_used, clean_run}` fired at `SYS-010` |
| Animations in / out | `ANM-PLAY-001` 2200 ms timeline (payoff peak 600 ms → card in 400 ms → summary lines 300 ms each → buttons 200 ms); `ANM-PLAY-005` archive card unlock 400 ms; out `ANM-UI-004` |
| Sounds | `SFX-VFX-007` chord + `MUS-012` stinger (quiet dip 200 ms before); `SFX-CHAR-007` Bolt excited, `SFX-UI-010` card stamp |
| Back behaviour | = Back to Map |
| Edge cases | Rapid tap on Next before buttons visible (1600 ms) → ignored; double tap debounced; reduced motion shows the card immediately at 0 ms with no slow-motion |
| Accessibility | Focus on Next; summary lines read by screen-reader; reduced motion per `DM-011` |
| Analytics | `ANL-008 room_complete` |

### `SCR-PLAY-05` Delivery Stalled (Fail / Retry)
| Field | Content |
|---|---|
| Purpose | Plain-language failure notice with **Retry** as the primary action; never harsh, never an ad/purchase moment |
| Requirement IDs | REQ-008, REQ-019 |
| Preconditions | `SYS-008` (misdelivery or deadline expiry) |
| Layout | Centre popup `AST-UI-031` (E2) 880 × 620 px over dimmed room; calm title "Delivery stalled" 40 px; one plain line reason (`fail.<reason>`: "The parcel reached the wrong chute." / "The hospital's backup power ran out." / "The clinic's power ran out." / "The core's cooling ran out."); small icon (wrong-chute glyph `AST-UI-061`-style tag with ✕, or clock icon `AST-UI-068`); buttons: **Retry** (Primary), Back to Map (Secondary); quiet tertiary toggle "Show a hint on retry" (off by default) |
| Elements | Popup, title, reason line, icon, Retry, Back to Map, hint-on-retry toggle |
| States | Misdelivery variant; deadline variant; toggle on/off |
| Actions | Retry → `SYS-009`/`SYS-011` reset to tick 0 → `ANL-010 room_retry {room_id, reason}`; Back to Map → map (`ANL-012`); toggle → `ANL-018 setting_changed {setting: hint_on_retry, value_bucket}` |
| Animations in / out | `ANM-PLAY-006` 300 ms in; `ANM-UI-004` out 160 ms |
| Sounds | `SFX-OBJ-011` reject (misdelivery) or `SFX-VFX-008` gentle two-note (deadline); `SFX-UI-005` open |
| Back behaviour | = Back to Map |
| Edge cases | Rapid double-tap Retry debounced 300 ms; room restarts from tick 0 with fresh state; no countdown on the overlay; hint-on-retry shows Bolt's tier-1 nudge after reset |
| Accessibility | Focus on Retry; screen-reader reads title + reason + buttons; reduced motion: static popup; 150 % text wraps body |
| Analytics | `ANL-009 room_fail {room_id, reason}`, `ANL-010 room_retry` |

### `SCR-PLAY-06` Hint Popup
| Field | Content |
|---|---|
| Purpose | Show Bolt's 3-tier hint/assist for the current state |
| Requirement IDs | REQ-013 |
| Preconditions | Bolt button tapped (or planning-pause reminder pulse) |
| Layout | Small popup (E3 `AST-UI-032`) 720 px wide anchored above the bottom-right cluster: Bolt portrait `AST-CHAR-002` left (96 px), text line 28 px right, buttons: [Next hint] SecondaryButton, [Close] IconButton |
| Elements | Panel, Bolt portrait, hint text, Next hint, Close |
| States | Tier 1 (nudge text), Tier 2 (nudge + "Highlighting the next piece" and the element pulses via `ANM-TUT-003`), Tier 3 (shows target state + tick hint ghost preview: "Flip this belt before tick 8"); planning-pause reminder variant ("Press Plan to pause the belts while you think.") |
| Actions | Open → `ANL-015 hint_used {room_id, tier: 1}`; Next hint → tier+1, `ANL-015 {tier}`; Close |
| Animations in / out | `ANM-UI-003/004`; Bolt `ANM-CHAR-012` dart; highlight `ANM-TUT-003` |
| Sounds | `SFX-CHAR-006`; `SFX-UI-005/006` |
| Back behaviour | Closes popup (hint tiers persist per room until the player makes an edit) |
| Edge cases | Hint requested when all packages already delivered → popup shows "All parcels delivered — nice work!"; hint text comes from solver + localization keys only |
| Accessibility | Text is real text; highlight also described in words ("the belt near the left chute"); screen-reader announces tier text |
| Analytics | `ANL-015 hint_used` |

### `SCR-PLAY-07` Chapter / Ending Card
| Field | Content |
|---|---|
| Purpose | Chapter-complete ceremony; final ending + epilogue after LVL-04-06 |
| Requirement IDs | REQ-009, REQ-015 |
| Preconditions | Last room of a chapter completed (`STB` closing seen) or final delivery resolved |
| Layout | Chapter variant: full-screen card with chapter banner `AST-MAP-007`, district vignette, parcel-star emblem, chapter title, closing line, Continue primary button. Ending variant: vignette `AST-ENV-538`/`AST-ENV-536` (dawn over Loomhaven's rooftop hatches + capsule rolling toward the hills), two `STB-034` lines, emblem with parcel-star motif, buttons **Return to Menu** (primary) and **Credits** (secondary) |
| Elements | Banner/vignette, emblem, title, lines, buttons |
| States | Chapter card (4 variants) / Ending card (1 variant, rewatchable from Archive) |
| Actions | Continue → `SYS-014` first room card of next chapter; Return to Menu → `SCR-MENU-01`; Credits → `SCR-SYS-04`; `ANL-028 chapter_complete {chapter}`, `ANL-029 ending_complete` |
| Animations in / out | Chapter: `ANM-PLAY-003` 3500 ms ceremony (skippable after 800 ms); Ending: `ANM-PLAY-007` 800 ms fade; out `ANM-UI-002` |
| Sounds | Chapter: `MUS-013` + `SFX-MAP-003`; Ending: `MUS-014` + `SFX-OBJ-022` core chime ring |
| Back behaviour | = Continue (chapter) / Return to Menu (ending) |
| Edge cases | Skipping ceremony jumps to final static card with buttons; ending card replayable from Archive only |
| Accessibility | Text real; reduced motion: static card with emblem, no tween/particles |
| Analytics | `ANL-028 chapter_complete`, `ANL-029 ending_complete` |

### `SCR-TUT-01` Tutorial Coach Overlay
| Field | Content |
|---|---|
| Purpose | Contextual prompts inside the room teaching one idea at a time (`TUT-001`..`TUT-012`) |
| Requirement IDs | REQ-012 |
| Preconditions | Room in ACTIVE; `tutorial_complete=false` or prompts re-enabled; room has pending prompt |
| Layout | Text bubble (E3 `AST-UI-032`) 640 px near the top-centre, below the HUD; hand/arrow/ring anchored to the target cell (`AST-UI-080`–`084`); "Skip tips" text chip bottom-left of bubble; never covers the deadline meter or package cards |
| Elements | Bubble text, pointer hand/arrow/ring/rotate-gesture, Skip tips chip |
| States | Prompt shown; pointer animating; wrong-input nudge; dismissed; skipped all |
| Actions | Player performs the taught action → prompt completes (`ANL-005 tutorial_step {step_id}`); Skip tips → suppresses prompts (`tutorial_complete=true`; re-enable in `SCR-SYS-06`); `ANL-006 tutorial_complete` after `TUT-002` (first room) |
| Animations in / out | `ANM-TUT-001` hand tap loop, `ANM-TUT-002` drag/rotate trace, `ANM-TUT-003` highlight ring, `ANM-TUT-004` arrow bounce, `ANM-TUT-005` wrong-input nudge, `ANM-TUT-006` chip fade |
| Sounds | `SFX-TUT-001` prompt appear, `SFX-TUT-002` wrong-input soft nudge |
| Back behaviour | Overlay non-modal; back opens Pause; prompts resume on return |
| Edge cases | 150 % text bubbles grow upward; sound-off prompts rely on text + arrows; reduced motion: no bounce/trace loops, static hand/ring; **ticks keep running during prompts in timed rooms only after the tutorial room is untimed — tutorial rooms are untimed by design** |
| Accessibility | Bubble text is real text with screen-reader announcement; prompts never auto-dismiss by timer |
| Analytics | `ANL-005 tutorial_step`, `ANL-006 tutorial_complete` |

## 3. System UI rules applied

- **Main menu:** 3–4 primary actions (Continue, Map, Archive, Settings) + Credits; Continue is the largest button in the lower half; shows the next room title; Settings/sound/consent reachable in one place; first-launch overlay is only the consent dialog. One-hand reach: primary actions lower third.
- **Back/navigation:** Back closes top popup first, then parent; in gameplay Back always opens Pause. Debounce: 300 ms navigation; 150 ms gameplay edits.
- **Lifecycle:** Pause on focus loss/backgrounding, save immediately, duck audio 6 dB, restore cleanly; web tab focus loss N/A (no web target) but desktop focus loss treated identically; audio focus (calls/notifications) ducks and restores.
- **Popup/system rules:** Rate prompt — N/A in MVP (if added post-launch: only after room 5+ completion, never after fail, max once per 90 days, dismissible equal prominence). Consent — single analytics toggle per `analytics-privacy.md`; reopen from Settings. Parent gate — N/A. Ad offers — N/A. Offline/error — `SCR-SYS-05` friendly plain language, Retry + continue where possible, never raw codes. Rapid taps — debounced and idempotent. Toast — never blocks input, auto-dismiss 2.4 s (ASM), announced to screen reader, reduced-motion respected.

## 4. Visual identity and 2.5D look

- **Art-direction summary (owned in full by `art-assets.md` §1):** five adjectives **warm-industrial, tactile, hopeful, bustling, hand-made**; mood-board of six reference images in words (`art-assets.md` §1); soft-worn mechanical shapes, brass/steam/lamps against steel navy; amber warmth is the main accent.
- **2.5D look system (mandatory for all UI panels, buttons, cards, popups, icons and HUD, and for rendered sprites in-world):** 2D game art that reads as soft 3D — never a 3D render.

| Rule | Concrete value (reference 1920 × 1080, `ASM`) |
|---|---|
| Faux lighting | One fixed light direction: **top-left at 45°**. Every element: lit top-left edge highlight, shaded bottom-right edge. |
| Bevels / extrusion | Primary button 10 px; secondary button 8 px; icon button 8 px; segmented control 6 px; panel E1 6 px; popup E2 8 px; toast/tooltip E3 8 px. Top highlight overlay `#FFFFFF` 22 %; bottom lip `#05080F`; side shadow `#0B0F16` 55 %. |
| Layered depth | 3 layers per sprite/UI element: back shadow, body, highlight/rim (+ optional inner detail layer); icons 2 layers (body + highlight). |
| Soft drop shadows | E1 offset (0, 6) blur 12 opacity 35 % colour `#05080F`; E2 (0, 12) blur 24 opacity 45 %; E3 (0, 16) blur 32 opacity 50 %. Shadows fall bottom-right (away from top-left light). |
| Gradients / gloss | 2–3 stop vertical gradients: surface `#283445` → `#1D2633`; panel `#1D2633` → `#141A24`; top specular band 30 % height at 12 % white; inner glow on interactive elements `#FFE29A` 18 %. Flat fills only for tiny icons/particles. |
| Ink / outline | 4 px outer outline `#0B0F16` rounded joins; 1 px inner contour `#05080F` at 40 % on UI bodies. In-world sprites: 3–4 px outline `#0B0F16`. |
| Perspective cues | Pressable elements carry a subtle top-face lift (top edge 8 % lighter band) and 3° tilt accent on the press; room nodes use squash-perspective rounded squares (24 % height ratio). |
| Texture / material | Subtle 3 % grain noise on panels/backgrounds; brass = amber specular highlight; steel = cool matte with rivets; glass/lamp = warm inner glow; painted enamel (packages) = glossy edge highlight. |
| Parallax / atmosphere | Every chapter background has far/mid/near layers + a separate foreground layer; parallax factors (ASM): far 0.15, mid 0.4, near 0.8, foreground 1.2. Rooms scroll horizontally across 1–3 screens. |
| Pressed / raised | Buttons look raised by their bevel height; on press they translate down by exactly that height (primary 10 px, others 8 px) in ≤ 80 ms with shadow shrink + highlight dim; release springs back 160 ms with 6 % overshoot. |
| UI depth stack | E0 world (no shadow) · E1 panels (6 px bevel, shadow 0/6/12 35 %, border `#283445`) · E2 popups (8 px bevel, 0/12/24 45 %, border `#3B4A61`) · E3 toasts/tooltips (8 px bevel, 0/16/32 50 %, border `#5A6B8E`). |
| Consistency guard | Every visual prompt in `asset-engine.md` repeats these rules (light 45° top-left, bevel px, outline 4 px `#0B0F16`, gradients, soft shadow, steel navy + amber palette). |
| Accessibility guard | High-contrast mode and reduced-motion mode flatten shadows/tilt/bevel motion while keeping shape and contrast; depth never encodes meaning alone. |

## 5. Colour tokens

| Token | Hex | Use | Contrast check |
|---|---|---|---|
| `--bg-deep` | `#0B0F16` | App background, scrims | base |
| `--bg-panel` | `#141A24` | Panel/backing surface (text background) | base for text pairs |
| `--surface` | `#1D2633` | Cards, list rows | — |
| `--surface-raised` | `#283445` | Raised card / pressed-in areas | — |
| `--border` | `#3B4A61` | E1/E2 borders, dividers | non-text ≥ 3:1 on `#141A24` (verify `TC-A11Y-001`) |
| `--text-primary` | `#F3EFE4` | Body, titles | ≈ 15.4:1 on `#141A24` ✓ ≥ 4.5:1 |
| `--text-secondary` | `#B7C0CE` | Captions, tags | ≈ 9.2:1 on `#141A24` ✓ |
| `--accent-amber` | `#FFC857` | Primary accent, primary buttons fill | `#1A1206` text on it: ≈ 13.3:1 ✓ |
| `--accent-brass` | `#C99B3E` | Pressed/primary deep | with `#1A1206` text ≥ 8:1 ✓ |
| `--accent-teal` | `#2E8C7F` | Secondary accent (Depot 9 teal), links | ≥ 3:1 as UI accent; text uses `--accent-mint` ✓ |
| `--accent-mint` | `#8FE3C0` | Bolt/Pip accents, hover links | ≥ 9:1 on `#141A24` ✓ |
| `--accent-cyan` | `#5CE1E6` | Milestone accent (step 5), info | ≥ 9:1 on `#141A24` ✓ |
| `--accent-violet` | `#B388FF` | Keepsake/glitch accents | ≥ 6:1 on `#141A24` ✓ |
| `--success` | `#6EDB8F` | Checklist tick, deadline safe | ≥ 8:1 on `#141A24` ✓ |
| `--warning` | `#FFB454` | Soft warnings, deadline warning | ≥ 8:1 ✓ |
| `--error` | `#FF7A7A` | Errors / reject badge only | ≥ 5.5:1 ✓ |
| `--disabled` | `#5A6678` | Disabled fills/text (exempt from text contrast; paired with lock icon) | 3.1:1 on `#141A24` (non-text) |
| `--focus-ring` | `#7FD8FF` | 3 px keyboard/controller focus ring + 1 px `#0B0F16` outer | ≈ 10.5:1 on `#141A24` ✓ |
| `--selected` | `#FFE29A` | Selected item fill / underline | ≥ 12:1 ✓ |
| `--pressed` | `#C99B3E` | Pressed primary fill | with `#1A1206` text ≥ 8:1 ✓ |
| `--on-accent` | `#1A1206` | Text on amber fills | 13.3:1 ✓ |

**Tag / priority colours (colour carries meaning → always paired with shape glyph + name):**

| Tag | Default hex | Colour-blind-safe ("High-distinction") hex | Shape glyph | Pattern cue | Pitch cue |
|---|---|---|---|---|---|
| ● Food | `#FF9F43` | `#E69F00` | solid circle | dots band | A4 |
| ▲ Parts | `#4FB3FF` | `#56B4E9` | triangle | chevrons | C5 |
| ✚ Medical | `#FF6B6B` | `#D55E00` | plus cross | cross-hatch | E5 |
| ◆ Keepsake | `#B388FF` | `#CC79A7` | diamond | lozenges | G5 |
| ⚙ Machine | `#5CE1A6` | `#009E73` | gear/star-burst | cog teeth | C6 |
| ⚡ Energy | `#FFC857` | `#F0E442` | lightning bolt | zigzag | E6 |
| ★ Priority | `#FFE066` | `#FFF1A8` | five-point star (outline) | star sparkle | D6 |

All tag shapes are verified ≥ 3:1 against the gameplay backdrop mid-tone (`#283445`) and against `--bg-deep`; colour-blind simulation is part of `TC-A11Y-002`. Reward-hit colours are owned by `references/game-feel-and-reward.md` / `reward-map.md` §1 and are not reused as idle UI.

## 6. Typography

| Role | Family | Licence | Fallback | Size / line height at 1080p | Weight |
|---|---|---|---|---|---|
| Display (titles, chapter names, emblems) | **Sora** | SIL Open Font License 1.1 (licence register `LIC-001`) | system-ui, Segoe UI, sans-serif | Title 64/76 · Heading 40/50 | SemiBold 600 |
| Body (UI, dialogue, hints, settings) | **Inter** | SIL Open Font License 1.1 (licence register `LIC-002`) | Segoe UI, Roboto, sans-serif | Body 28/38 · Caption 22/30 · Button 30/38 | Regular 400 / SemiBold 600 |
| Number | Inter Tabular | as above | — | 36/44 | SemiBold 600 |

- Minimum body text 28 px at 1080p; Settings text size **100 % / 150 %** (body 42/57 px) without clipping or losing actions.
- Text over world uses 2 px `#0B0F16` shadow, offset (0, 1); no outline glow on body text.
- Numbers/plurals via string keys (`deliveries.restored` = "{n} of 24 deliveries"); deadline seconds formatted `X.X s`; no currency; no dates except version/licence year.
- Text expansion allowance 30–40 % for future languages; English at launch (ASM-013); RTL readiness: anchored/flow layouts, no baked text → RTL N/A at launch, planned via mirrored anchors if Arabic/Hebrew are ever added.
- No text baked into images; every string is a key (`stb.*`, `pkg.*`, `tut.*`, `hint.*`, `room.*`, `fail.*`, `ui.*`, `settings.*`, `menu.*`).

## 7. Layout and resolution

- Reference resolution **1920 × 1080 landscape**; CanvasScaler Scale With Screen Size, match 0.5; Canvas render mode Screen Space – Camera for HUD/overlays, Screen Space – Overlay for menus.
- Safe-area root applies `Screen.safeArea` insets to all HUD anchors (notch/punch-hole/cutout, rounded corners, gesture bars).
- Aspect-ratio range: mobile landscape **16:9 (1.78) to 21:9 (2.33)**; desktop windows 4:3 (1.33) to 21:9; outside 16:9–21:9 the world letterboxes/pillarboxes with `--bg-deep`, UI stays in safe frame.
- Grid 8 px; spacing tokens 8 / 16 / 24 / 32 / 48 / 64; corner radius: buttons 20 px, panels 24 px, popups 28 px, package cards 20 px, icon buttons full round (96 px).
- Touch targets: every interactive bound ≥ 96 × 96 px (≈ 48 dp) with ≥ 8 px gap; primary actions in the lower third on phones; sliders have 96 px tall hit area; the small ★ on a package card has a 96 × 96 px hit area.
- **Layout test matrix (7 cases):** 1920×1080 (16:9) · 2340×1080 (19.5:9 notch) · 2400×1080 (20:9 punch-hole) · 2520×1080 (21:9) · 2560×1600 desktop 16:10 · 2048×1536 desktop 4:3 (pillarboxed) · 1280×720 minimum render scale; run at 100 % and 150 % text (`TC-UI-009`).

## 8. Components

All components follow the 2.5D look tokens (§4): light 45° top-left, bevel, outline 4 px `#0B0F16`, gradient body, soft shadow by elevation, press travel = bevel height. States list: default / pressed / disabled / focused and any of selected / loading / error / locked where relevant.

| Component | Size (px) | Depth / bevel | States | Animation IDs | Sound IDs |
|---|---|---|---|---|---|
| PrimaryButton | 520 × 128 (min 320 × 112) | E1, bevel 10, amber fill `#FFC857` → `#FFB347` gradient | default, pressed (travel +10 px `#C99B3E`), disabled (`#5A6678`), focused (ring `#7FD8FF`), loading (spinner inside) | `ANM-UI-010` idle, `ANM-UI-011` focus pulse, `ANM-UI-012` press, `ANM-UI-013` release, `ANM-UI-014` disabled, `ANM-UI-015` locked | `SFX-UI-001` v1–v3 |
| SecondaryButton | 420 × 112 (min 300 × 104) | E1, bevel 8, surface `#283445` → `#1D2633`, border `#3B4A61` | default, pressed (travel +8 px, `#131A26`), disabled, focused | same set | `SFX-UI-001` |
| IconButton (round) | 96 × 96 | E1, bevel 8, circle | default, pressed (+8 px), disabled, focused, selected (amber ring) | same set | `SFX-UI-001` |
| Toggle | 112 × 60 track, 52 knob | E1, bevel 4 | on (`#FFC857` track), off (`#283445`), disabled, focused | `ANM-UI-018` flip 140/120 ms | `SFX-UI-003` / `SFX-UI-004` |
| Slider | track 420 × 24, knob 72 | E1 | default, dragging, focused, disabled | `ANM-UI-019` drag, `ANM-UI-020` fill 120 ms | `SFX-UI-011` v1–v2 |
| SegmentedControl (text size) | 360 × 72 | E1, bevel 6 | left selected / right selected, focused, disabled | `ANM-UI-020` thumb slide 120 ms | `SFX-UI-001` |
| Tab | 220 × 72 | E0/E1 underline | default, selected (amber underline `#FFE29A`), focused | `ANM-UI-022` underline 160 ms | `SFX-UI-012` |
| Panel (E1) | 9-slice 48 px border | E1 bevel 6, shadow 0/6/12 35 % | default, scroll | — | — |
| Popup (E2) | 9-slice 64 px border | E2 bevel 8, shadow 0/12/24 45 % | opening, open, closing | `ANM-UI-003` / `ANM-UI-004` | `SFX-UI-005` / `SFX-UI-006` |
| Toast (E3) | max 720 × 96 | E3 bevel 8, shadow 0/16/32 50 % | info, success, warning | `ANM-UI-006` slide 200/160 ms | `SFX-UI-001` |
| PackageCard | 420 × 136 | E1, bevel 6, radius 20 | in transit, delivered (tick), waiting (pulse), selected (highlight), ★ set (gold star badge) | `ANM-UI-026` reveal, `ANM-OBJ-023` waiting pulse, `ANM-OBJ-009` ★ hop | `SFX-OBJ-018` ★ |
| TagBadge | 64 × 64 | E1 chip, shape glyph + colour | Food/Parts/Medical/Keepsake/Machine/Energy; wide variant with name | static | — |
| DeadlineMeter | 360 × 56 | E1 frame + fill + clock icon + numeric seconds | normal (amber), warning ≤ 25 % (amber `#FFB454` pulse), safe (green tick), expired (grey) | `ANM-UI-017` pulse, `ANM-UI-021` fill | `SFX-VFX-011` warning tick |
| StatusChip (Glitch / Power / Route change) | 300 × 56 | E3 chip | info, warning | `ANM-UI-006` | `SFX-OBJ-014` / `016` / `020` |
| RoomNode | 128 × 128 (+ label) | rounded-square, bevel 8 | locked, current, solved, finale, focused | `ANM-UI-029`, `ANM-MAP-001`, `ANM-MAP-005` | `SFX-MAP-001`, `SFX-UI-008` |
| ProgressBar (deliveries) | 420 × 32 | E1 | value 0–24 | `ANM-UI-021` fill 400 ms | — |
| ListItem | 480 × 112 | E1 list row | default, selected, focused, locked | `ANM-UI-023` press, `ANM-UI-024` scroll bounce | `SFX-UI-001` |
| LoadingSpinner | 96 × 96 | flat allowed (tiny) | spinning | `ANM-UI-030` | — |
| ConfirmDialog | = Popup E2 | E2 | default | `ANM-UI-003/004` | `SFX-UI-005/006` |
| Tooltip / HintPopup | E3 panel ≤ 720 wide | E3 bevel 8 | visible | `ANM-UI-007` fade 120 ms | `SFX-UI-005` |
| StarToggle (★ on card) | 96 × 96 hit | tiny gold star sprite inside card | off, on | `ANM-OBJ-009` | `SFX-OBJ-018` |

Every interactive component has the full state animation set, a focus ring where keyboard/web is used, and press feedback starting ≤ 100 ms (`game-feel-and-reward.md` §1). Colour-combo reward colours are wired to: RoomNode unlock, PackageCard delivered state, DeadlineMeter safe state, goal chips (`reward-map.md` §1, steps 1–5).

## 9. UI and map asset inventory

Full contract fields for every asset (including ENV/OBJ/CHAR/VFX) live in `art-assets.md`; generation prompts in `asset-engine.md`. Format: PNG with alpha unless noted; colour profile sRGB. Atlas: UI atlas ≤ 2048 × 2048, padding 4 px, no mipmaps, tight rect packing; icons share one 1024² icon atlas; map assets one 4096² atlas (ASM). Import: PPU 100, filter Bilinear, compression ASTC 6×6 (mobile) / BC7 (desktop), 9-slice borders noted. Source: generated originals (project-owned) per `asset-engine.md`.

| Asset ID | Name | Type | Size (px) | States / frames | Format | 9-slice / pivot | Notes |
|---|---|---|---|---|---|---|---|
| `AST-UI-001` | App icon | Icon | 1024 × 1024 | 1 | PNG (no alpha) | centre | Store/launcher icon: Rollo + parcel + belts |
| `AST-UI-002` | Logo lockup (title) | UI art | 1920 × 1080 canvas, art 1400 × 420 | 1 | PNG alpha | centre | Title "Conveyor Jam — The Last Delivery" logo art; localizable `ui.title` key for screen readers/store |
| `AST-UI-010`–`013` | Primary button | 9-slice sprite | 512 × 256 | default / pressed / disabled / focused | PNG alpha | border 48 px | Bevel 10 px, amber gradient |
| `AST-UI-014`–`017` | Secondary button | 9-slice sprite | 512 × 256 | default / pressed / disabled / focused | PNG alpha | border 48 px | Bevel 8 px, steel gradient |
| `AST-UI-018`–`021` | Icon button (round) | Sprite | 256 × 256 | default / pressed / disabled / focused | PNG alpha | centre | Bevel 8 px |
| `AST-UI-022` | Toggle on | Sprite | 256 × 160 | on | PNG alpha | centre | Knob right, amber track |
| `AST-UI-023` | Toggle off | Sprite | 256 × 160 | off | PNG alpha | centre | Knob left, steel track |
| `AST-UI-024` | Slider track | 9-slice | 512 × 64 | — | PNG alpha | border 24 px | — |
| `AST-UI-025` | Slider fill | 9-slice | 512 × 64 | — | PNG alpha | border 24 px | Amber fill |
| `AST-UI-026` | Slider knob | Sprite | 128 × 128 | — | PNG alpha | centre | Brass knob |
| `AST-UI-030` | Panel E1 (9-slice) | 9-slice sprite | 512 × 512 | — | PNG alpha | border 56 px | Bevel 6 |
| `AST-UI-031` | Popup E2 (9-slice) | 9-slice sprite | 512 × 512 | — | PNG alpha | border 64 px | Bevel 8 |
| `AST-UI-032` | Toast / tooltip E3 (9-slice) | 9-slice sprite | 512 × 256 | — | PNG alpha | border 48 px | Bevel 8 |
| `AST-UI-033` | Story card frame | Card sprite | 640 × 800 | unlocked | PNG alpha | centre | Gold rim, E1, empty vignette window |
| `AST-UI-034` | Locked story silhouette | Card sprite | 640 × 800 | locked | PNG alpha | centre | Steel silhouette, parcel-star outline, no text |
| `AST-UI-035` | Divider glow line | 9-slice | 512 × 32 | — | PNG alpha | border 16 px | Amber glow line |
| `AST-UI-040`..`059` | Icons: pause, plan (hourglass), restart, hint (Bolt glyph), back, settings, archive, home, close, sound on, sound off, reduced motion, text size, contrast, haptics, lock, check, next arrow, skip, priority star | Icon | 128 × 128 each | 1 each | PNG alpha | centre | Single weight 8 px rounded strokes, ivory `#F3EFE4` with 3 px `#0B0F16` outline, recognisable at 64 px |
| `AST-UI-060` | Tag badge — ● Food | Badge | 128 × 128 | 1 | PNG alpha | centre | Circle glyph, `#FF9F43`, name in wide variant |
| `AST-UI-061` | Tag badge — ▲ Parts | Badge | 128 × 128 | 1 | PNG alpha | centre | Triangle glyph, `#4FB3FF` |
| `AST-UI-062` | Tag badge — ✚ Medical | Badge | 128 × 128 | 1 | PNG alpha | centre | Cross glyph, `#FF6B6B` |
| `AST-UI-063` | Tag badge — ◆ Keepsake | Badge | 128 × 128 | 1 | PNG alpha | centre | Diamond glyph, `#B388FF` |
| `AST-UI-064` | Tag badge — ⚙ Machine | Badge | 128 × 128 | 1 | PNG alpha | centre | Gear glyph, `#5CE1A6` |
| `AST-UI-065` | Tag badge — ⚡ Energy | Badge | 128 × 128 | 1 | PNG alpha | centre | Bolt glyph, `#FFC857` |
| `AST-UI-066` | Glitch badge | Badge | 128 × 128 | 1 | PNG alpha | centre | Violet-cyan zigzag ⚡̸ motif for damaged parcels/glitch cells |
| `AST-UI-067` | Power-off badge | Badge | 128 × 128 | 1 | PNG alpha | centre | Plug/off icon for dead power cells |
| `AST-UI-068` | Deadline clock icon | Icon | 128 × 128 | 1 | PNG alpha | centre | Kind round clock with tiny heart tick, amber |
| `AST-UI-069` | Route-change badge | Badge | 128 × 128 | 1 | PNG alpha | centre | Twin arrow-swap badge for AI reroutes |
| `AST-UI-070` | Progress bar frame | 9-slice | 512 × 64 | — | PNG alpha | border 24 px | — |
| `AST-UI-071` | Progress bar fill | 9-slice | 512 × 64 | — | PNG alpha | border 24 px | Amber→gold gradient |
| `AST-UI-080` | Tutorial hand | Sprite | 256 × 256 | 1 | PNG alpha | top-centre tip | Soft brass-fingered robot hand |
| `AST-UI-081` | Tutorial arrow | Sprite | 256 × 256 | 1 | PNG alpha | tail centre | Amber bounce arrow |
| `AST-UI-082` | Tutorial highlight ring | Sprite | 384 × 384 | 1 | PNG alpha | centre | Tintable ring |
| `AST-UI-083` | Tutorial rotate gesture | Sprite | 384 × 384 | 1 | PNG alpha | centre | Circular arrow gesture icon |
| `AST-UI-084` | Tutorial pan gesture | Sprite | 384 × 384 | 1 | PNG alpha | centre | Sideways drag arrows |
| `AST-MAP-001` | Delivery Map background | Illustration | 3840 × 2160 | 4 region states (dormant/relit overlays) | PNG | centre | Cutaway of Loomhaven: Depot 9 & outer beltways, Residential Ring, Sorting Halls, Sorting Core |
| `AST-MAP-002` | Map node solved | Node sprite | 256 × 256 | solved | PNG alpha | centre (squash) | Lit lamp node |
| `AST-MAP-003` | Map node current | Node sprite | 256 × 256 | current | PNG alpha | centre | Pulsing amber ring node |
| `AST-MAP-004` | Map node locked | Node sprite | 256 × 256 | locked | PNG alpha | centre | Dusk slate node, unlit |
| `AST-MAP-005` | Map node finale | Node sprite | 256 × 256 | finale | PNG alpha | centre | Parcel-star emblem node |
| `AST-MAP-006` | Archive marker | Marker | 128 × 128 | — | PNG alpha | bottom-centre | Small golden parcel-star |
| `AST-MAP-007` | Chapter banner plate | 9-slice | 768 × 192 | plate | PNG alpha | border 48 px | Empty plate (text via TMP key) |
| `AST-MAP-008` | Rollo map marker | Marker | 192 × 256 | 1 | PNG alpha | bottom-centre | Rollo with wrench-pack silhouette |
| `AST-MAP-009` | Route-thread connector | 9-slice/tile | 256 × 64 | dim / lit (tint) | PNG alpha | border 32 px | Glowing rail-thread segment |

**Naming convention:** `ui_<group>_<name>_<state>.png` (e.g., `ui_btn_primary_pressed.png`), `map_<name>.png`, `env_c<C>_<layer>.png`, `env_vig_<slug>.png`, `obj_<name>_<state>.png`, `vfx_<name>.png`, `char_<name>_<anim>.png` (animation sheets `ANM-CHAR-*`), `store_<name>.png`. **Placeholder policy:** prototype placeholders carry `TEMP-ASSET` IDs in-engine (grey boxes with tag glyphs) and must be replaced before beta; none ship in release. **Asset budget:** UI atlas ≤ 8 MB, map ≤ 16 MB, per-chapter ENV atlas ≤ 24 MB (ASM; total texture memory budget in `technical-plan.md`).

## 10. Unity scene and prefab plan

- **Scenes:** `Boot` (splash + services bootstrap) → `Menu` (Main Menu, Delivery Archive, Settings, Credits, How to Play, Consent as UI states/overlays) → `DeliveryMap` → `Gameplay` (single scene per chapter kit + data-driven room assembly from `data/rooms/*.json`; no scene per room) → overlays (`PreRoomCard`, `StoryCard`, `RoomComplete`, `FailOverlay`, `HintPopup`, `Pause`, `Dialog`) loaded additively/instantiated from prefabs. `Gameplay` unloads/reloads per room (≤ 0.8 s target).
- **Load strategy:** `Boot` loads addressables Core (fonts, UI atlas, config, save) → `Menu` loads Menu art + map atlas lazily; each chapter kit (ENV + OBJ + audio) is an addressable group loaded on room enter and unloaded on map return (ref-counted); `Resources/` holds only bootstrap config.
- **Prefabs (with owner):** `Prefab_UI_ButtonPrimary`, `Prefab_UI_ButtonSecondary`, `Prefab_UI_IconButton`, `Prefab_UI_Toggle`, `Prefab_UI_Slider`, `Prefab_UI_Tab`, `Prefab_UI_Segmented`, `Prefab_UI_Panel`, `Prefab_UI_Popup`, `Prefab_UI_Toast`, `Prefab_UI_StoryCard`, `Prefab_UI_PackageCard`, `Prefab_UI_DeadlineMeter`, `Prefab_UI_StatusChip`, `Prefab_UI_ListItem`, `Prefab_MAP_RoomNode`, `Prefab_MAP_ChapterBanner`, `Prefab_Game_BeltCell`, `Prefab_Game_DiverterCell`, `Prefab_Game_LiftShaft`, `Prefab_Game_TurntableCell`, `Prefab_Game_TagSorterCell`, `Prefab_Game_ExpressSorterCell`, `Prefab_Game_DestinationChute`, `Prefab_Game_BarrierCell`, `Prefab_Game_SwitchCell`, `Prefab_Game_JamSite`, `Prefab_Game_CatwalkTile`, `Prefab_Game_Package`, `Prefab_Game_Rollo`, `Prefab_Game_Bolt`, `Prefab_FX_BurstRing`, `Prefab_FX_Particles`, `Prefab_FX_GlitchOverlay`, `Prefab_Story_Vignette`, `Prefab_Dialog`. Owner: Unity developer (prefab structure), designer (serialized fields), artist (sprites).
- **Canvas structure:** UI Canvas per scene — Screen Space – Camera (orthographic UI camera) for gameplay HUD/world-anchored prompts, Screen Space – Overlay for pure menus; `CanvasScaler` Scale With Screen Size 1920 × 1080, match 0.5; `SafeAreaRoot` RectTransform under each canvas; sorting orders: world 0 · world VFX 100 · HUD canvas 200 · overlays/popups 300 · toasts/tooltips 400 · dialogs 500. World-space: only in-room prompts (tutorial pointers) on world canvas.
- **UI navigation stack:** `GAME-UI-01` maintains a stack; `Push` pauses/inputs-blocks the screen below; `Pop` restores focus to the invoking element; only one modal popup at a time except Dialog (topmost, blocks all); toasts never block input; Back maps to Pop or Pause as in §1. Input blocker is a full-screen invisible raycast target on the topmost overlay.
- **Sorting/animation hierarchy:** background layers (`SortingGroup` far -30 / mid -20 / near -10, parallax factors 0.15/0.4/0.8) → gameplay plane 0 (grid cells, packages at 5, Rollo at 6, Bolt at 7, ★ marker at 8) → foreground 20 (parallax 1.2) → world VFX 100 → UI as above. Each layer has its own Animator/Tween driver per `animation-audio.md`; layers off-screen or paused stop their ambient drivers (pooled).
- **Button prefab components:** `RectTransform`, `Image` (9-slice), `Button`/`Selectable` (Input System UI module), `CanvasGroup`, `TweenDriver` (press travel, idle breathing, focus ring), `LocalizedText` (TMP), `GameSfxEmitter` (sound + haptic), `Focusable` (focus ring sprite child, navigation links). Press transform animation parameters are owned by §4/§8 and `animation-audio.md`.
- **Folder structure:** `Assets/Scripts/{Domain,Application,Infrastructure,Presentation,Content}` · `Assets/Prefabs/{UI,Map,Game,FX,Story}` · `Assets/Scenes/{Boot,Menu,DeliveryMap,Gameplay}` · `Assets/Art/{UI,Map,Env,Obj,Char,Vfx}` · `Assets/Audio/{Music,Sfx,UI}` · `Assets/Data/{Rooms,Chapters,Strings,Config}` (room JSON under `StreamingAssets/data/rooms` or Addressable TextAssets; ScriptableObjects for config) · `Assets/Tests/{EditMode,PlayMode}` · `Assets/ThirdParty` (with licence records) · `Assets/Resources` (bootstrap config only). Addressable groups: Core (always), Chapter1..4 (load/unload per chapter), Map, UI; chapter groups unloaded when returning to Map/Menu; Core never unloaded.

## 11. Acceptance checklist

- [x] Every screen and popup has an ID, layout, elements, states and edge cases (18 screens + N/A list).
- [x] Every interactive element has an asset ID or a defined typography token (§8–§9, §6).
- [x] Every component has every required state and a focus state where keyboard/web is used (§8).
- [x] 2.5D look is applied consistently (§4) with no flat unshaded final rectangles.
- [x] Every background/foreground/character/button state has real `ANM` IDs per animation module (§2 tables; `animation-audio.md`).
- [x] Dopamine colour combo is wired to combo/reward UI elements (§8; `reward-map.md` §1).
- [ ] All layouts pass the resolution test matrix without overlap or clipping — **specified; verification `HOLD — awaiting build` (TC-UI-009)**.
- [ ] Text remains readable at 150 % without losing actions — **specified; verification `HOLD — awaiting build` (TC-A11Y-008)**.
- [x] No colour-only information and no unsafe flashing (§5 tag shapes/patterns; flash rules in `accessibility-localization.md`).
- [x] All sounds, animations and analytics events use real IDs (`animation-audio.md`, `analytics-privacy.md`).
- [x] First-launch overlays comply with `references/ethics.md` (consent dialog only; equal buttons; no purchases/ads exist).
- [ ] Back, debounce, focus loss and pause rules verified — **specified; verification `HOLD — awaiting build` (TC-UI-003..006)**.

**Compliance note:** Conditional screens not present in this game are marked `N/A — reason` (§1). The 2.5D look system is applied because the chosen direction is a hybrid 2.5D stylised look (ASM-015). No ad, purchase, currency, daily or notification UI exists.
