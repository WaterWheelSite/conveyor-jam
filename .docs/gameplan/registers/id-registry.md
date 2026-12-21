# ID Registry — Conveyor Jam — The Last Delivery

Every entity ID in the package resolves here. Status values: `Planned` / `Specified` / `Tested` / `Blocked`.
ID formats are owned by the module that defines the entity; no placeholder IDs (such as TBD) are used. Build verification of every `Specified` item is `HOLD` until tests run on a build (`test-notes.md` §6); `Tested` is never claimed without evidence.

## 1. ID families (final, Gate 3 complete)

| Family | Format | Owning file | Status | Count |
|---|---|---|---|---|
| Requirements | `REQ-<NNN>` | `registers/requirements.md` | Specified | 27 (`REQ-001`..`REQ-027`; 025 initial + 026–027 added in Gate 3) |
| Assumptions | `ASM-<NNN>` | `registers/assumptions.md` | Specified (all Confirmed by user 2026-12-21, DEC-017) | 16 (`ASM-001`..`ASM-016`) |
| Decisions | `DEC-<NNN>` | `registers/decision-log.md` | Specified | 17 (`DEC-001`..`DEC-017`) |
| Open questions | `OQ-<NNN>` | `registers/open-questions.md` | Specified | 12 (`OQ-001`..`OQ-011` resolved by DEC-017; `OQ-012` open) |
| Risks | `RSK-<NNN>` | `registers/risk-register.md` | Specified | 15 (`RSK-001`..`RSK-015`; 14 open, `RSK-015` closed by DEC-017) |
| Policy rows | `POL-<NNN>` | `registers/policy-register.md` | Specified | 10 (`POL-001`..`POL-010`) |
| Deliverables | `DEL-<NNN>` | `deliverable-manifest.md` | Specified | 27 (`DEL-001`..`DEL-027`) |
| Licences | `LIC-<NNN>` | `release-legal.md` §5.5 | Specified (verification dates pending where noted) | 14 (`LIC-001`..`LIC-014`) |
| Traceability rows | CSV rows | `registers/traceability.csv` | Specified | 166 |
| Controls | `CTRL-<NN>` | `mechanics.md` §2 | Specified | 13 (`CTRL-01`..`CTRL-13`) |
| Mechanics (mechanics list) | `MECH-<NNN>` | `mechanics.md` §9 | Specified | 22 (`MECH-001`..`MECH-022`) |
| Objects (gameplay) | `OBJ-<NNN>` | `mechanics.md` §4 / `simulation.md` §2.1 | Specified | 24 (`OBJ-001`..`OBJ-024`) |
| State transitions | `SYS-<NNN>` (+ `SYS-003r`) | `mechanics.md` §3.4 | Specified | 14 (+1 resume alias) |
| Rooms / levels | `LVL-<CC>-<NN>` | `levels.md` | Specified (9 samples full; machine validation `HOLD`) | 24 (`LVL-01-01`..`LVL-04-06`) |
| Chapters | `CH-0N` (code `CH-01`..`CH-04` inside room IDs and chapter tables; cast IDs `CH-01`..`CH-05` in narrative §2 — same prefix, distinguished by context) | `narrative.md` | Specified | 4 chapters; 5 cast (`CH-01` Rollo, `CH-02` The Dispatcher, `CH-03` Pip, `CH-04` Dr. Ansel, `CH-05` Bolt) |
| Story beats | `STB-<NNN>` | `narrative.md` §3–§5 | Specified | 34 (`STB-001`..`STB-034`) |
| Package stories | `PKG-<NNN>` | `narrative.md` §4; rooms in `levels.md` / `data/rooms/*.json` | Specified | 46 (`PKG-001`..`PKG-046`) |
| Deadlines | `DL-<NN>` | `levels.md` §2/§3 | Specified | 3 (`DL-01` LVL-01-06, `DL-02` LVL-02-05, `DL-03` LVL-04-06) |
| Tutorial prompts | `TUT-001`..`TUT-012` | `mechanics.md` §6 | Specified | 12 |
| Screens | `SCR-<AREA>-<NN>` | `screens-and-ui.md` §1–§2 | Specified | 18 (`SCR-BOOT-01`, `SCR-MENU-01..03`, `SCR-SYS-01..06`, `SCR-PLAY-01..07`, `SCR-TUT-01`) |
| Reward map rows | `DM-<NNN>` | `reward-map.md` | Specified | 20 (`DM-001`..`DM-020`) |
| Ethics audit rows | `ETH-<NNN>` (+ `EQ-01`..`EQ-21`) | `ethics-audit.md` | Specified (design PASS; build verification `HOLD`) | 34 (`ETH-001`..`ETH-034`) |
| Visual asset IDs | `AST-<AREA>-<NNN>` | `art-assets.md` §6, prompts `asset-engine.md` | Specified | 155 IDs / 155 output files (UI 62, MAP 9, CHAR 5, ENV 31, OBJ 26, VFX 18, STORE 4) + source-only fonts 2, screenshots 6 |
| Animations | `ANM-<AREA>-<NNN>` | `animation-audio.md` §2, prompts/impl `asset-engine.md` | Specified | 126 (28 UI + 8 MAP + 23 OBJ + 16 CHAR + 18 VFX + 7 PLAY + 6 TUT + 16 AMB + 4 CAM) |
| SFX | `SFX-<AREA>-<NNN>` (+ `-vN`) | `animation-audio.md` §3.1, prompts `asset-engine.md` | Specified | 61 base IDs / 77 variant outputs |
| Music | `MUS-<NNN>` | `animation-audio.md` §3.2, prompts `asset-engine.md` | Specified | 14 (`MUS-001`..`MUS-014`) |
| Haptics | `HAP-<NNN>` | `animation-audio.md` §3.3 | Specified | 7 (`HAP-001`..`HAP-007`) |
| Analytics events | `ANL-<NNN>` | `analytics-privacy.md` §2 | Specified | 30 (`ANL-001`..`ANL-030`) |
| Systems (technical) | `GAME-*` / `ORG-*` / `ASSETS-01` | `technical-plan.md` §2, `reuse-register.csv` | Specified | 20 (16 `GAME-*` + `ORG-PIPE-01`, `ORG-SKILLS-01`, `ORG-SIBLING-01`, `ASSETS-01`) |
| Error codes | `ERR-<AREA>-<NNN>` | `technical-plan.md` §2/§6, `analytics-privacy.md` §4 | Specified | 7 (`ERR-ROOM-001..003`, `ERR-SAVE-001..002`, `ERR-AUDIO-001`, `ERR-UI-001`) |
| Test cases | `TC-<AREA>-<NNN>` | `test-notes.md` §1 | Specified (not executed) | 114 (`TC-UI-001..014`, `TC-INP-001..005`, `TC-GP-001..022`, `TC-DAT-001..003`, `TC-TUT-001..004`, `TC-SAV-001..006`, `TC-PRG-001..004`, `TC-PLT-001..004`, `TC-ERR-001`, `TC-ANI-001..008`, `TC-AUD-001..011`, `TC-A11Y-001..016`, `TC-ANL-001..006`, `TC-ETH-001..003`, `TC-PRF-001..006`, `TC-BLD-001`) |
| Placeholders (prototype only) | `TEMP-ASSET-<NNN>` | `test-notes.md` §5 | Planned (must be 0 in release) | 20 (`TEMP-ASSET-001`..`020`) |

Note on `CH-`: cast IDs are `CH-01` Rollo, `CH-02` The Dispatcher, `CH-03` Pip, `CH-04` Dr. Ansel, `CH-05` Bolt (narrative §2). Chapter codes `CH-01`..`CH-04` appear only inside room IDs and chapter tables (e.g., `LVL-02-03` belongs to chapter 02). Anywhere both could appear, chapters are written "Chapter 1..4".

## 2. Concrete ID allocations by family

### 2.1 Requirements / assumptions / decisions / questions / risks / policy / licences / deliverables
- `REQ-001`..`REQ-027` — `registers/requirements.md` (all Confirmed at design).
- `ASM-001`..`ASM-016`, `DEC-001`..`DEC-016`, `OQ-001`..`OQ-012`, `RSK-001`..`RSK-015`, `POL-001`..`POL-010`, `LIC-001`..`LIC-014`, `DEL-001`..`DEL-027` — owning files.

### 2.2 Screens (`SCR-*`, 18)
`SCR-BOOT-01` Splash & Loading · `SCR-MENU-01` Main Menu · `SCR-MENU-02` Delivery Map · `SCR-MENU-03` Delivery Archive · `SCR-SYS-01` Pause · `SCR-SYS-02` Settings · `SCR-SYS-03` Privacy & Consent · `SCR-SYS-04` Credits & Licences · `SCR-SYS-05` Dialog · `SCR-SYS-06` How to Play · `SCR-PLAY-01` Pre-Room Card · `SCR-PLAY-02` Gameplay Room + HUD · `SCR-PLAY-03` Story Card Overlay · `SCR-PLAY-04` Room Complete · `SCR-PLAY-05` Delivery Stalled (Fail/Retry) · `SCR-PLAY-06` Hint Popup · `SCR-PLAY-07` Chapter / Ending Card · `SCR-TUT-01` Tutorial Coach Overlay.

### 2.3 Rooms (`LVL-*`, 24)
`LVL-01-01` The Jammed Morning · `LVL-01-02` The Stuck Parcel · `LVL-01-03` Two at Once · `LVL-01-04` The Switchback · `LVL-01-05` The Quiet Shift · `LVL-01-06` Before the Lights Go Out · `LVL-02-01` Up and Over · `LVL-02-02` A Cracked Rail · `LVL-02-03` Happy Birthday, Pip · `LVL-02-04` The Depot Ledger · `LVL-02-05` Express Lane · `LVL-02-06` The Lost and Found · `LVL-03-01` The Turntable · `LVL-03-02` Sorted by Shape · `LVL-03-03` Handle with Care · `LVL-03-04` Power Down · `LVL-03-05` Tea for Two Robots · `LVL-03-06` The Wrong Destination · `LVL-04-01` The Long Corridor · `LVL-04-02` Return Address · `LVL-04-03` The Last Engineer · `LVL-04-04` Quiet Depot · `LVL-04-05` The Sorting Core · `LVL-04-06` The Last Delivery.

### 2.4 Cast, story beats, packages, deadlines, tutorial prompts
- Cast: `CH-01` Rollo · `CH-02` The Dispatcher · `CH-03` Pip · `CH-04` Dr. Ansel · `CH-05` Bolt.
- Story beats `STB-001`..`STB-034` (narrative §3–§5); packages `PKG-001`..`PKG-046` (narrative §4; room mapping levels §4); deadlines `DL-01`..`DL-03` (levels §2); tutorial prompts `TUT-001`..`TUT-012` (mechanics §6).

### 2.5 Reward map (`DM-*`, 20)
`DM-001` belt toggle tick · `DM-002` mechanism toggle tick · `DM-003` priority ★ mark · `DM-004` chute-ready approach glow · `DM-005` correct delivery · `DM-006` jam/broken repaired · `DM-007` wrong chute fail nudge · `DM-008` special package world effect · `DM-009` deadline warning pulse · `DM-010` package story card · `DM-011` room complete payoff · `DM-012` archive card recorded · `DM-013` chapter complete milestone · `DM-014` Central-AI reroute cue · `DM-015` damaged-package glitch cue · `DM-016` final delivery & ending beat · `DM-017` hint tier advance · `DM-018` planning pause engaged · `DM-019` retry/restart comfort · `DM-020` deadline satisfied.

### 2.6 Ethics audit (`ETH-*`, 34)
`ETH-001`..`ETH-034` listed in `ethics-audit.md` §1–§2; every `EQ-01`..`EQ-21` covered; all PASS (design).

### 2.7 Analytics (`ANL-*`, 30)
`ANL-001` app_open · `ANL-002` first_open · `ANL-003` session_start · `ANL-004` session_end · `ANL-005` tutorial_step · `ANL-006` tutorial_complete · `ANL-007` room_start · `ANL-008` room_complete · `ANL-009` room_fail · `ANL-010` room_retry · `ANL-011` restart_used · `ANL-012` room_quit · `ANL-013` plan_paused · `ANL-014` memory_discovered · `ANL-015` hint_used · `ANL-016` star_set · `ANL-017` package_delivered · `ANL-018` setting_changed · `ANL-019` consent_changed · `ANL-020` error_logged · `ANL-021` save_failed · `ANL-022` deadline_satisfied · `ANL-023` planning_pause_reminder_shown · `ANL-024` story_skipped · `ANL-025` story_completed · `ANL-026` map_opened · `ANL-027` archive_viewed · `ANL-028` chapter_complete · `ANL-029` ending_complete · `ANL-030` chapter_start.

### 2.8 Systems / components (`GAME-*`, `ORG-*`, `ASSETS-01`)
`GAME-SIM-01` conveyor tick simulation · `GAME-ROOM-01` room loader/validator · `GAME-SOLVER-01` solver/hints · `GAME-SESSION-01` room session state machine · `GAME-INPUT-01` input intents · `GAME-SAVE-01` save service · `GAME-PROGRESS-01` progress/archive service · `GAME-UI-01` UI screen stack · `GAME-CAM-01` side-scrolling camera rig · `GAME-AUDIO-01` audio manager · `GAME-VFX-01` conveyor/VFX director · `GAME-ANALYTICS-01` analytics wrapper · `GAME-CONSENT-01` consent service · `GAME-TUTORIAL-01` tutorial + hint service · `GAME-LOCALIZATION-01` string table · `GAME-TESTS-01` test harness · `ORG-PIPE-01` unity-publishing-pipeline · `ORG-SKILLS-01` game-dev-unity-skills · `ORG-SIBLING-01` sibling game repos (reference only) · `ASSETS-01` asset library.

### 2.9 Error codes (`ERR-*`, 7)
`ERR-ROOM-001` room data failed validation · `ERR-ROOM-002` room scene load timeout · `ERR-ROOM-003` solver/validator mismatch reported at runtime · `ERR-SAVE-001` atomic replace failed · `ERR-SAVE-002` backup restore used · `ERR-AUDIO-001` clip missing · `ERR-UI-001` navigation target missing.

### 2.10 Assets, animations, sounds (large families)
Every individual ID resolves in its owning file and appears with its prompt/implementation row in `asset-engine.md` (coverage audit PASS, zero missing):
- **Assets (`AST-*`, 155 IDs / 155 files):** UI `AST-UI-001, 002, 010–013, 014–017, 018–021, 022, 023, 024–026, 030–035, 040–059, 060–065, 066–069, 070, 071, 080–084` (62); MAP `AST-MAP-001..009` (9); CHAR `AST-CHAR-001..005` (5); ENV `AST-ENV-101–105, 201–205, 301–305, 401–405, 501, 531–538, 541, 542` (31); OBJ `AST-OBJ-001..026` (26); VFX `AST-VFX-001..018` (18); STORE generated `AST-STORE-001..004` (4) + captured sources `AST-STORE-011..016`; FONT `AST-FONT-001/002` (source-only). Owning register: `art-assets.md` §6.
- **Animations (`ANM-*`, 126):** UI `ANM-UI-001–007, 010–030` (28); MAP `ANM-MAP-001..008` (8); OBJ `ANM-OBJ-001..023` (23); CHAR `ANM-CHAR-001–008, 011–015, 021–023` (16, frame-based); VFX `ANM-VFX-001..018` (18); PLAY `ANM-PLAY-001..007` (7); TUT `ANM-TUT-001..006` (6); AMB `ANM-AMB-101–104, 201–204, 301–304, 401–404` (16); CAM `ANM-CAM-001..004` (4). Owning tables: `animation-audio.md` §2.
- **SFX (61 base IDs / 77 outputs):** UI `SFX-UI-001–012` (variants: 001 v1–v3, 011 v1–v2 → 15 outputs); MAP `SFX-MAP-001..003`; OBJ `SFX-OBJ-001–022` (variants: 001 v1–v3, 002/004/006/007/008/010 v1–v2 → 30 outputs); CHAR `SFX-CHAR-001–011` (variants: 001 v1–v4, 005 v1–v2, 008 v1–v2 → 16 outputs); VFX `SFX-VFX-001–011`; TUT `SFX-TUT-001–002`. Owning table: `animation-audio.md` §3.1.
- **Music (`MUS-*`, 14):** `MUS-001..014` (`animation-audio.md` §3.2).
- **Haptics (`HAP-*`, 7):** `HAP-001..007` (`animation-audio.md` §3.3).
- **Test cases (`TC-*`, 114):** enumerated with explicit IDs in `test-notes.md` §1 (all Specified, none executed yet).
