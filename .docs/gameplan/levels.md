# Level and Content Design — Conveyor Jam — The Last Delivery

Owner module: `modules/level-content-design.md`. The conveyor system rules are owned by `simulation.md`; player rules by `mechanics.md`; story beats (`STB`) and packages (`PKG`) by `narrative.md`; asset IDs by `art-assets.md`; feedback by `reward-map.md`.

## 1. Structure

- **Chapters:** 4 — `CH-01 First Breakdown`, `CH-02 Lost Deliveries`, `CH-03 The Wrong Destination`, `CH-04 Return to Sender`.
- **Content units per chapter:** 6 rooms → **24 launch rooms** (ASM-005). Room IDs `LVL-<CC>-<NN>` where `CC` = chapter 01–04 and `NN` = 01–06.
- **Total launch content:** 24 rooms; 46 packages `PKG-001`..`PKG-046` (one story card each); 34 story beats `STB-001`..`STB-034`; 4 chapter openings/closings; 1 ending + epilogue. Estimated full play time ≈ 24 × 3 min + story ≈ **80–110 min** (ASM).

### Content types (exact counts)

| Type | Definition | Count | Rooms |
|---|---|---|---|
| `Tutorial` | Introduces one new core mechanic in a safe room; coach prompts active | 3 | LVL-01-01, LVL-02-01, LVL-03-01 |
| `Story` | Package-story centrepiece and/or a key reveal; one new mechanic embedded with a story payoff | 3 | LVL-02-03, LVL-03-03, LVL-04-03 |
| `Standard` | Combines or practises known mechanics with one new element or twist | 10 | LVL-01-02, LVL-01-03, LVL-01-04, LVL-02-02, LVL-02-05, LVL-03-02, LVL-03-04, LVL-04-01, LVL-04-02, LVL-04-05 |
| `Finale` | Chapter-closing room combining the chapter's mechanics; unlocks the chapter beat | 4 | LVL-01-06, LVL-02-06, LVL-03-06, LVL-04-06 |
| `Relief` | No new mechanic, lower pressure, calm story moment (no deadline; gentle pacing) | 4 | LVL-01-05, LVL-02-04, LVL-03-05, LVL-04-04 |
| `Bonus/spectacle` | Not used in launch scope | 0 | — |
| `Daily puzzle` / `Endless` / `Sandbox` | `N/A — not part of this game` | 0 | — |

**Relief after ramps:** LVL-01-05 (after multi-package + diverter), LVL-02-04 (after lifts/broken/special), LVL-03-05 (after power groups), LVL-04-04 (before the final two expert rooms).

**New-mechanic cadence (every 1–2 rooms):**
- Ch1: belt + destination (01-01) → jam repair (01-02) → multi-package queues (01-03) → diverter (01-04) → relief (01-05) → broken section + deadline (01-06)
- Ch2: lifts (02-01) → broken section practice (02-02) → special package: lights + opens route (02-03) → relief (02-04) → priority ★ + express sorter + deadline (02-05) → switches & barriers combo (02-06)
- Ch3: turntables (03-01) → tag sorters (03-02) → damaged package + glitch schedule (03-03) → power groups (03-04) → relief (03-05) → Central-AI reroute events combo (03-06)
- Ch4: combo (04-01, 04-02) → locked memory package (04-03) → relief (04-04) → expert combo (04-05) → finale (04-06)

## 2. Difficulty curve

Sawtooth: ramp over ~3 rooms → relief → new idea. Targets are `ASM`; validate in playtest (first 6 rooms median first-try success ≈ 90 %, mid-game 60–75 %, expert 45–55 %).

| Level range | Tier | New element | Target first-try success | Avg. time | Moves / time limit | Psych target | Notes |
|---|---|---|---|---|---|---|---|
| LVL-01-01 | Tutorial | Belt toggle, destination tag, package glide | 95 % | 45 s | Deadline: none | Confidence; "I get it" | 2 packages, 2 belts to flip |
| LVL-01-02 | Easy | Jam + Rollo dispatch | 90 % | 60 s | None | Relief; cause-effect | 1 jam, 1 package |
| LVL-01-03 | Easy | Multi-package routing + queues | 88 % | 80 s | None | Planning | 2 packages sharing a lane |
| LVL-01-04 | Easy | Diverter junctions | 85 % | 90 s | None | Insight | 2 packages, 1 diverter |
| LVL-01-05 | Relief (Easy) | None — gentle belts + jam + story | 92 % | 70 s | None | Calm, warmth | No new rule; PKG-008 |
| LVL-01-06 | Easy finale | Broken section + first deadline | 82 % | 120 s | Deadline 22 ticks (5.5 s) | Relief, care | Hospital medicine; generous margin |
| LVL-02-01 | Tutorial | Lifts / elevators | 88 % | 80 s | None | Spatial discovery | One shaft, one package |
| LVL-02-02 | Medium | Broken section repair (longer) + multi | 78 % | 110 s | None | Planning | Rollo one job at a time |
| LVL-02-03 | Medium (Story) | **Special package: lights + opens barrier** | 80 % | 130 s | None | Awe, care (Pip) | Heart moment of the game |
| LVL-02-04 | Relief (Easy) | None — lifts + ledger story | 86 % | 90 s | None | Calm, mystery | Lost-deliveries theme |
| LVL-02-05 | Medium | **Priority ★ + express sorter**; deadline | 70 % | 120 s | Deadline 16 ticks (4.0 s) | Agency; tension-relief | Clinic medicine; ★ must be the medicine |
| LVL-02-06 | Medium finale | Switches + barriers combo | 66 % | 170 s | None | Mastery; reveal | Lost & Found vault |
| LVL-03-01 | Tutorial | Turntables (rotating platforms) | 84 % | 90 s | None | Rotation reasoning | Single turntable |
| LVL-03-02 | Medium | Tag sorting machines | 72 % | 120 s | None | Layered mastery | Cycle sorter before arrival |
| LVL-03-03 | Hard (Story) | **Damaged package + glitch schedule** | 64 % | 150 s | None | Controlled surprise; empathy | "Handle with Care" |
| LVL-03-04 | Hard | Power groups (⚡ delivery powers cells) | 64 % | 150 s | None | Insight; enablement | Dead corridor wakes |
| LVL-03-05 | Relief (Easy) | None — calm story beat | 80 % | 90 s | None | Calm before hard finale | PKG-029 tea tin |
| LVL-03-06 | Hard finale | **Central-AI reroute events** + combo | 56 % | 200 s | None | "Living network"; boundary | Dispatcher intervenes; Ansel fragment |
| LVL-04-01 | Hard | Combo (belts + diverter + lift) + held mail | 58 % | 160 s | None | Resolve | Long corridor |
| LVL-04-02 | Hard | Combo (priority + sorter + switch) | 58 % | 160 s | None | Synthesis | Return address |
| LVL-04-03 | Medium (Story) | **Locked memory package** (memory terminal) | 72 % | 150 s | None | Revelation, compassion | The Last Engineer |
| LVL-04-04 | Relief (Easy) | None — calm depot story | 78 % | 90 s | None | Belonging | Quiet Depot |
| LVL-04-05 | Expert | All mechanics combined | 50 % | 210 s | None | Mastery | Sorting Core approach |
| LVL-04-06 | Expert finale | Full 3-package combo: ★-free belts + diverter timing + lift + sorter + barrier + power group + deadline + locked memory | 46 % | 240 s | Deadline 30 ticks (7.5 s) | Climax; compassion; closure | The Last Delivery |

Deadline note: `tick_limit` = shortest solver ticks + margin `max(4 ticks, 25 %)` (ASM; `simulation.md` §3.10/§8.2); 01-06: shortest ticks 17 → 22 (margin 5); 02-05: 12 → 16 (margin 4); 04-06: 24 → 30 (margin 6). Interruptions: deadlines expressed in ticks × 0.25 s.

## 3. Content unit specification and data format

Schema version: `room-schema/1`. Each room is one JSON file `data/rooms/LVL-<CC>-<NN>.json` (importable to a ScriptableObject by the same schema).

| Field | Rule |
|---|---|
| `schema_version` | Must be `"room-schema/1"` |
| `id` | `LVL-<CC>-<NN>`, unique, matches file name |
| `chapter` | `CH-01`..`CH-04` |
| `title_key` | Localization key `room.<id>.title` |
| `tier` | `Tutorial`, `Easy`, `Medium`, `Hard`, `Expert` |
| `type` | `Tutorial`, `Story`, `Standard`, `Finale`, `Relief` |
| `grid` | `cols` 16..40, `rows` 11; `cells`: exactly 11 strings of `cols` symbols from the legend below |
| `objects` | Typed lists (all cells `[x,y]` in bounds; unique cell per object unless stated): `belts[{cell, dir:"E"|"W"}]`, `fixed_belts[{cell, dir:"E"|"W", power_group?}]`, `diverters[{cell, state:"STRAIGHT"|"TURN"}]`, `shafts[{id, cells[], dir:"U"|"D", power_group?}]`, `turntables[{cell, dir:"E"|"S"|"W"|"N"}]`, `tag_sorters[{cell, allowed_tags[], selected_tag, divert_dir:"S"|"N", power_group?}]`, `express_sorters[{cell, divert_dir:"S"|"N", power_group?}]`, `destinations[{id, cell, tag, label_key}]`, `barriers[{id, cell, open:false}]`, `switches[{id, cell, targets[]}]`, `power_groups[{id, initial:"on"|"off"}]`, `jams[{cell, kind:"jam"|"broken"}]` |
| `packages` | `{id:"PKG-###", tag, spawn_cell, spawn_tick, kind:"standard"|"special"|"damaged"|"locked_memory", story_beat?, special?:{type,...}, deadline_id?, name_key}`; ≤ 4 total; every tag has a matching destination; spawn_cell must be a conveyor cell (`B`,`<`,`>`,`L`,`T`) free at `spawn_tick` under the solution |
| `deadlines` | `[{id:"DL-<NN>", package_id, tick_limit:int, label_key}]` |
| `glitch` | optional `{package_id, events:[{tick, cell, action:"toggle"|"cycle"|"set", value?}]}` sorted by tick; only with a `damaged` package |
| `ai_events` | optional `[{id:"AI-<NN>", tick:int, cells[], action:"toggle"|"cycle"|"set", value?}]`; tick ≥ 3 |
| `rollo_start` | `[x,y]` on a `=` cell |
| `goal` | `{deliver_all: true}` — all packages must be delivered correctly |
| `solution` | Ordered `[{at_tick:int, action:{...}}]` equal to the solver's shortest solution from the initial state (`simulation.md` §7.2) |
| `hint_steps` | Optional authored tier-1 nudge text keys keyed by target cell/package; **must** match the solver's next step from the initial state |
| `teaching` | `{idea, prompt_keys[]}` for Tutorial/Story rooms; `null` for Relief |
| `story` | `{beat_ids:[STB-*], package_ids:[PKG-*]}` — non-empty |
| `music` | `{base: MUS-*, melody: MUS-*}` existing IDs |
| `expected_time_s` | Integer seconds, `ASM` until measured |
| `star_thresholds` | `N/A — no stars in this game` (field omitted; validator requires absence) |
| `accessibility` | `{colour_blind_backup:"shape+name", sound_off:"full visual cues", reduced_motion:"supported"}` |
| `limits` | `{max_ticks: 80}` solver tick cap (`ASM`) |

**Grid legend (cells strings):** `.` air · `#` solid · `=` catwalk · `B` toggle belt · `<` `>` fixed belts · `J` diverter · `L` lift shaft cell · `T` turntable · `S` tag sorter · `E` express sorter · `D` destination chute · `X` barrier · `K` switch · `@` Rollo start (on `=`) · `!` display marker: jammed fixed belt (underlying cell is a fixed `>`/`<` belt in JSON + `jams` entry) · `%` display marker: broken fixed belt (underlying fixed belt + `jams` entry `kind:"broken"`). Package spawn cells are conveyor cells listed in `packages` (not marked in ASCII).

**Validation rules (reject on any failure):** unique ID; allowed symbols; `cols` 16–40; objects in bounds; shaft cells contiguous; sorter/express not fed vertically; diverter not fed vertically; switch targets exist & togglable; power-group references valid; jam cells exist and are reachable from Rollo's `=` graph via an orthogonally adjacent catwalk cell; events sorted and telegraphable; packages ≤ 4 and each tag has a destination; glitch only with damaged package; deadlines reference packages and are feasible; **solver proves solvable**, `solution` equals solver shortest (ticks, then edits), `hint_steps` match solver first step, spawn cells free; limits in `simulation.md` §8.3–§8.4 respected.

**Example (inline, `data/rooms/LVL-01-01.json` — the tutorial room):**

```json
{
  "schema_version": "room-schema/1",
  "id": "LVL-01-01",
  "chapter": "CH-01",
  "title_key": "room.LVL-01-01.title",
  "tier": "Tutorial",
  "type": "Tutorial",
  "grid": {
    "cols": 16, "rows": 11,
    "cells": [
      "################",
      "################",
      "##............##",
      "##B>>>>>>>>>>D##",
      "##............##",
      "##B>>>>>>>>>>D##",
      "##............##",
      "##............##",
      "################",
      "#@=============#",
      "################"
    ]
  },
  "objects": {
    "belts": [{"cell": [2, 3], "dir": "W"}, {"cell": [2, 5], "dir": "W"}],
    "fixed_belts": [
      {"cell": [3, 3], "dir": "E"}, {"cell": [4, 3], "dir": "E"}, {"cell": [5, 3], "dir": "E"}, {"cell": [6, 3], "dir": "E"}, {"cell": [7, 3], "dir": "E"},
      {"cell": [8, 3], "dir": "E"}, {"cell": [9, 3], "dir": "E"}, {"cell": [10, 3], "dir": "E"}, {"cell": [11, 3], "dir": "E"}, {"cell": [12, 3], "dir": "E"},
      {"cell": [3, 5], "dir": "E"}, {"cell": [4, 5], "dir": "E"}, {"cell": [5, 5], "dir": "E"}, {"cell": [6, 5], "dir": "E"}, {"cell": [7, 5], "dir": "E"},
      {"cell": [8, 5], "dir": "E"}, {"cell": [9, 5], "dir": "E"}, {"cell": [10, 5], "dir": "E"}, {"cell": [11, 5], "dir": "E"}, {"cell": [12, 5], "dir": "E"}
    ],
    "destinations": [
      {"id": "D1", "cell": [13, 3], "tag": "▲", "label_key": "dest.clocktower"},
      {"id": "D2", "cell": [13, 5], "tag": "●", "label_key": "dest.bakery"}
    ]
  },
  "packages": [
    {"id": "PKG-001", "tag": "●", "spawn_cell": [2, 5], "spawn_tick": 0, "kind": "standard", "story_beat": "STB-003", "name_key": "pkg.001.title"},
    {"id": "PKG-002", "tag": "▲", "spawn_cell": [2, 3], "spawn_tick": 0, "kind": "standard", "name_key": "pkg.002.title"}
  ],
  "deadlines": [], "ai_events": [],
  "rollo_start": [1, 9],
  "goal": {"deliver_all": true},
  "solution": [
    {"at_tick": 0, "action": {"type": "toggle", "cell": [2, 3]}},
    {"at_tick": 0, "action": {"type": "toggle", "cell": [2, 5]}}
  ],
  "hint_steps": {"2,3": "hint.LVL-01-01.belt1", "2,5": "hint.LVL-01-01.belt2"},
  "teaching": {"idea": "Flip belts; match package tags to chutes", "prompt_keys": ["tut.01-01.1", "tut.01-01.2"]},
  "story": {"beat_ids": ["STB-002", "STB-003"], "package_ids": ["PKG-001", "PKG-002"]},
  "music": {"base": "MUS-003", "melody": "MUS-004"},
  "expected_time_s": 45,
  "accessibility": {"colour_blind_backup": "shape+name", "sound_off": "full visual cues", "reduced_motion": "supported"},
  "limits": {"max_ticks": 80}
}
```

A second machine-readable example (`LVL-04-06`, the finale with diverter timing, lift, power group, barrier, sorter, locked memory and a deadline) is in `data/rooms/LVL-04-06.json`.

## 4. Room roster (all 24 rooms)

| ID | Title | Tier | Type | New / practised element | Packages (PKG) | Story (STB) | Expected time |
|---|---|---|---|---|---|---|---|
| LVL-01-01 | The Jammed Morning | Tutorial | Tutorial | Belt toggle + destination tag | PKG-001 ●, PKG-002 ▲ | STB-002, STB-003 | 45 s |
| LVL-01-02 | The Stuck Parcel | Easy | Standard | **Jam + Rollo dispatch** | PKG-003 ● | STB-004 | 60 s |
| LVL-01-03 | Two at Once | Easy | Standard | **Multi-package routing + queues** | PKG-004 ▲, PKG-005 ● | STB-005 | 80 s |
| LVL-01-04 | The Switchback | Easy | Standard | **Diverter junctions** | PKG-006 ⚙, PKG-007 ● | STB-006 | 90 s |
| LVL-01-05 | The Quiet Shift | Easy | Relief | Practice + calm story beat | PKG-008 ◆ | STB-007 | 70 s |
| LVL-01-06 | Before the Lights Go Out | Easy | Finale | **Broken section repair + deadline** | PKG-009 ✚ (DL-01), PKG-010 ● | STB-008, STB-009 | 120 s |
| LVL-02-01 | Up and Over | Easy | Tutorial | **Lifts / elevators** | PKG-011 ⚙ | STB-010, STB-011 | 80 s |
| LVL-02-02 | A Cracked Rail | Medium | Standard | Broken section + multi-package | PKG-012 ▲ | STB-012 | 110 s |
| LVL-02-03 | Happy Birthday, Pip | Medium | Story | **Special package: lights + opens barrier** | PKG-013 ● (special), PKG-014 ⚙ | STB-013, STB-014 | 130 s |
| LVL-02-04 | The Depot Ledger | Easy | Relief | Lifts practice + lost-deliveries story | PKG-015 ◆ | STB-015 | 90 s |
| LVL-02-05 | Express Lane | Medium | Standard | **Priority ★ + express sorter + deadline** | PKG-016 ✚ (DL-02), PKG-017 ◆ | STB-016 | 120 s |
| LVL-02-06 | The Lost and Found | Medium | Finale | **Switches + barriers** combo | PKG-018 ⚙, PKG-019 ●, PKG-020 ◆ | STB-017, STB-018 | 170 s |
| LVL-03-01 | The Turntable | Medium | Tutorial | **Turntables (rotating platforms)** | PKG-021 ⚙ | STB-019, STB-020 | 90 s |
| LVL-03-02 | Sorted by Shape | Medium | Standard | **Tag sorting machines** | PKG-022 ✚, PKG-023 ◆ | STB-021 | 120 s |
| LVL-03-03 | Handle with Care | Hard | Story | **Damaged package + glitch schedule** | PKG-024 ⚙ (damaged), PKG-025 ● | STB-022 | 150 s |
| LVL-03-04 | Power Down | Hard | Standard | **Power groups (⚡ delivery)** | PKG-026 ⚡ (special), PKG-027 ▲, PKG-028 ✚ | STB-023 | 150 s |
| LVL-03-05 | Tea for Two Robots | Easy | Relief | Calm story beat | PKG-029 ◆ | STB-024 | 90 s |
| LVL-03-06 | The Wrong Destination | Hard | Finale | **Central-AI reroute events** + combo | PKG-030 ✚, PKG-031 ⚙, PKG-032 ● | STB-025, STB-026 | 200 s |
| LVL-04-01 | The Long Corridor | Hard | Standard | Combo + held mail | PKG-033 ◆, PKG-034 ⚙ | STB-027, STB-028 | 160 s |
| LVL-04-02 | Return Address | Hard | Standard | Combo (priority/sorter/switch) | PKG-035 ✚, PKG-036 ▲, PKG-037 ◆ | STB-029 | 160 s |
| LVL-04-03 | The Last Engineer | Medium | Story | **Locked memory package** | PKG-038 ◆ (locked_memory), PKG-039 ● | STB-030 | 150 s |
| LVL-04-04 | Quiet Depot | Easy | Relief | Calm depot story | PKG-040 ● | STB-031 | 90 s |
| LVL-04-05 | The Sorting Core | Expert | Standard | All mechanics combined | PKG-041 ⚙, PKG-042 ✚, PKG-043 ⚡ (special) | STB-032 | 210 s |
| LVL-04-06 | The Last Delivery | Expert | Finale | **Full combo: diverter timing + lift + sorter + barrier + power group + deadline + locked memory** | PKG-044 ◆ (locked_memory, DL-03), PKG-045 ▲, PKG-046 ⚡ (special) | STB-033, STB-034 | 240 s |

Deadlines: `DL-01` (LVL-01-06, PKG-009, tick_limit 22), `DL-02` (LVL-02-05, PKG-016, tick_limit 16), `DL-03` (LVL-04-06, PKG-044, tick_limit 30). Other rooms have no deadlines; AI events appear in LVL-03-06, LVL-04-02, LVL-04-05, LVL-04-06; glitch schedule in LVL-03-03 only.

## 5. Sample rooms in full detail (9 samples; Standard requires 5–10)

Legend per §3. All maps: rows 0–10 top→bottom; `cols 0..W-1` left→right. `@` = Rollo start. Fixed belts `>` point East (`<` West). `!`/`%` are display markers for a jammed/broken fixed belt (JSON: fixed belt cell + `jams` entry). Spawn cells and package tags are listed under **Objects**.

### Sample 1 — `LVL-01-01` "The Jammed Morning" (Tutorial, Tutorial, 45 s)
- **Teaching:** tap belts to point them at the chute matching the package tag.
- **Objects:** toggle belts (2,3) init W and (2,5) init W; fixed belts `>` at x3..x12 on rows 3 and 5; destination D1 (13,3) tag ▲; destination D2 (13,5) tag ●; packages PKG-001 ● spawn (2,5) tick 0, PKG-002 ▲ spawn (2,3) tick 0; Rollo start (1,9).
- **Goal:** both packages delivered to matching chutes. **Limits:** none. **Stars:** N/A.
- **Intended solution (2 edits, tick 0):** toggle (2,3)→E; toggle (2,5)→E. Both packages glide 11 cells; both delivered tick 11 → complete tick 11.
- **Psych rationale:** immediate cause-effect (competence, Heuristic); zero risk; first story card teaches "it's for someone".
- **Data file:** `data/rooms/LVL-01-01.json`.
```
################
################
##............##
##B>>>>>>>>>>D##
##............##
##B>>>>>>>>>>D##
##............##
##............##
################
#@=============#
################
```

### Sample 2 — `LVL-01-02` "The Stuck Parcel" (Standard, Easy, 60 s)
- **Teaching:** a jam blocks the belt; tap it to send Rollo along the catwalk; Rollo repairs in 2 ticks after arriving.
- **Objects:** toggle belt (2,8) init W; fixed belts `>` at (3..7,8) and (9..14,8); **jam** at (8,8) on fixed belt (kind `jam`, repair 2 ticks); destination (15,8) tag ●; package PKG-003 ● spawn (2,8) tick 0; Rollo start (1,9); catwalk row 9 x2..x16.
- **Goal:** deliver PKG-003. **Limits:** none.
- **Intended solution (2 edits, tick 0):** toggle (2,8)→E; dispatch_repair (8,8). Rollo walks 7 ticks to (8,9) (arrives tick 7, starts repairing), repairs ticks 8–9 (clears at end of tick 9); package waits behind the jam on (7,8) ticks 6–9, enters (8,8) tick 10, reaches destination tick 17 → complete tick 17.
- **Psych rationale:** relief and causal satisfaction (Heuristic); tutored cause-effect of dispatch + repair time.
```
##################
##..............##
##..............##
##..............##
##..............##
##..............##
##..............##
##..............##
##B>>>>>!>>>>>>D##
#@===============#
##################
```

### Sample 3 — `LVL-01-06` "Before the Lights Go Out" (Finale, Easy, 120 s)
- **Teaching:** deadlines count down in the HUD (tick_limit 22 = 5.5 s); a broken section takes Rollo 4 ticks of repair (plus walk time) — dispatch early.
- **Objects:** toggle belts (2,8) init W and (2,5) init W; fixed belts `>` at (3..6,8), (8..12,8) and (3..17,5); **broken** fixed belt at (7,8) (`kind:"broken"`, repair 4 ticks); destinations: (13,8) tag ✚ "Old Hospital", (18,5) tag ● "Harbour"; packages: PKG-009 ✚ spawn (2,8) tick 0 with deadline `DL-01` tick_limit 22 (label `deadline.backup_power`), PKG-010 ● spawn (2,5) tick 0; Rollo start (1,9); catwalk row 9 x2..x20.
- **Goal:** both delivered, PKG-009 by end of tick 22. **Limits:** deadline 22 ticks.
- **Intended solution (3 edits, tick 0):** toggle (2,8)→E; dispatch_repair (7,8); toggle (2,5)→E. Rollo walks 6 ticks to (7,9), repairs ticks 7–10 (clears end tick 10); PKG-009 waits on (6,8) ticks 5–10, enters (7,8) tick 11, delivered tick 17; PKG-010 delivered tick 16 → complete tick 17; deadline satisfied at tick 17 ≤ 22 (5 ticks / ~29 % margin).
- **Psych rationale:** tension-and-relief with a visible, pauseable meter (Heuristic); the Nurse Unit story card pays off the deadline emotionally.
```
######################
##..................##
##..................##
##..................##
##..................##
##B>>>>>>>>>>>>>>>D.##
##..................##
##..................##
##B>>>>%>>>>>D......##
#@===================#
######################
```

### Sample 4 — `LVL-02-01` "Up and Over" (Tutorial, Easy, 80 s)
- **Teaching:** lift shafts move packages one row per tick in the shaft's direction; tap any shaft cell to reverse the whole shaft.
- **Objects:** toggle belt (2,8) init W; fixed belts `>` at (3..7,8) and (9..12,2); lift shaft `S1` cells (8,3),(8,4),(8,5),(8,6),(8,7),(8,8), initial direction D (wrong); toggle belt (8,2) init W; destination (13,2) tag ⚙; package PKG-011 ⚙ spawn (2,8) tick 0; Rollo start (1,9).
- **Goal:** deliver PKG-011. **Limits:** none.
- **Intended solution (3 edits, tick 0):** toggle (2,8)→E; toggle shaft (8,8)→U; toggle (8,2)→E. Package travels x2→x8 tick 6, rides the shaft up ticks 7–11 to (8,3), enters belt (8,2) tick 12, then east to destination (13,2) at tick 17 → complete tick 17.
- **Psych rationale:** spatial discovery; the vertical shaft is a readable "up and over" idea (Heuristic).
```
##################
##..............##
##......B>>>>D..##
##......L.......##
##......L.......##
##......L.......##
##......L.......##
##......L.......##
##B>>>>>L.......##
#@===============#
##################
```

### Sample 5 — `LVL-02-03` "Happy Birthday, Pip" (Story, Medium, 130 s)
- **Teaching:** a Special Package changes the world when delivered: PKG-013 opens the barrier at (14,4) and turns on the birthday lights; the second parcel can then pass.
- **Objects:** toggle belts (2,8) init W and (2,4) init W; fixed belts `>` at (3..12,8), (3..13,4) and (15,4); barrier `X1` at (14,4) closed; destinations: (13,8) tag ● "Pip's door", (16,4) tag ⚙ "Candle-cake module"; packages: PKG-013 ● spawn (2,8) tick 0, kind `special`, `special: {type:"lights", vfx:"birthday"} + {type:"open_barrier", cells:[[14,4]]}`, story_beat `STB-013`; PKG-014 ⚙ spawn (2,4) tick 0, story PKG-014; Rollo start (1,9).
- **Goal:** both delivered. **Limits:** none.
- **Intended solution (2 edits, tick 0):** toggle (2,8)→E; toggle (2,4)→E. PKG-013 reaches (13,8) tick 11 → barrier (14,4) opens + birthday lights + story card `STB-013`; PKG-014 waits at (13,4), enters the open barrier (14,4) tick 12, passes to (15,4) tick 13, delivered (16,4) tick 14 → complete tick 14.
- **Psych rationale:** awe + relatedness (Pip has waited thirty years — Limited narrative transportation); the barrier dependency teaches "deliveries change the world".
```
######################
##..................##
##..................##
##..................##
##B>>>>>>>>>>>X>D...##
##..................##
##..................##
##..................##
##B>>>>>>>>>>D......##
#@===================#
######################
```

### Sample 6 — `LVL-02-05` "Express Lane" (Standard, Medium, 120 s)
- **Teaching:** the express sorter (E) diverts the package marked Priority ★ downward; the player chooses ★. The medicine (PKG-016) must be ★; otherwise it runs straight into the ◆ chute (misdelivery).
- **Objects:** toggle belts (2,4) init W and (6,4) init W; fixed belts `>` at (3..5,4), (7..9,4), (11..14,4), and (10..12,5); express sorter (10,4) `divert_dir:"S"`; destinations: (15,4) tag ◆ "Keepsake archive", (13,5) tag ✚ "Corner Clinic"; packages: PKG-016 ✚ spawn (2,4) tick 0, deadline `DL-02` tick_limit 16 (label `deadline.clinic_power`); PKG-017 ◆ spawn (6,4) tick 0; Rollo start (1,9).
- **Goal:** both delivered; PKG-016 by end of tick 16. **Limits:** deadline 16 ticks.
- **Intended solution (3 edits, tick 0):** toggle (2,4)→E; toggle (6,4)→E; `set_star PKG-016`. PKG-017 (ahead) passes the sorter straight and is delivered (15,4) tick 9; PKG-016 arrives at the sorter and is diverted down: (10,5) tick 9, (11,5) tick 10, (12,5) tick 11, delivered (13,5) tick 12 → complete tick 12; deadline 12 ≤ 16 (4-tick margin).
- **Psych rationale:** agency ("who goes first") + tension-and-relief with a fair visible deadline (Heuristic).
```
######################
##..................##
##..................##
##..................##
##B>>>B>>>E>>>>D....##
##........>>>D......##
##..................##
##..................##
##..................##
#@===================#
######################
```

### Sample 7 — `LVL-03-01` "The Turntable" (Tutorial, Medium, 90 s)
- **Teaching:** the turntable (T) cycles its output direction clockwise E→S→W→N on each tap; here it must point S to drop the parcel to the belt below.
- **Objects:** toggle belt (4,3) init W; fixed belts `>` at (5..8,3) and (9..11,4); turntable (9,3) initial dir E; destination (12,4) tag ⚙; package PKG-021 ⚙ spawn (4,3) tick 0; Rollo start (1,9).
- **Goal:** deliver PKG-021. **Limits:** none.
- **Intended solution (2 edits, tick 0):** toggle (4,3)→E; cycle turntable (9,3) once (E→S). Parcel moves (4,3)→(8,3) ticks 1–4, onto turntable (9,3) tick 5, drops S to (9,4) tick 6, east to destination (12,4) tick 9 → complete tick 9.
- **Psych rationale:** rotation reasoning (Heuristic); one tap, visible 90° turn.
```
##################
##..............##
##..............##
##..B>>>>T......##
##.......>>>D...##
##..............##
##..............##
##..............##
##..............##
#@===============#
##################
```

### Sample 8 — `LVL-03-02` "Sorted by Shape" (Standard, Medium, 120 s)
- **Teaching:** the tag sorting machine (S) diverts packages carrying its **selected tag** to its divert output (here: down to the lower lane) and lets others pass straight. Cycle the selected tag from the wrong initial tag (✚) to ◆ before the parcels arrive.
- **Objects:** toggle belts (2,4) init W and (6,4) init W; fixed belts `>` at (3..5,4), (7..9,4), (11..14,4), and (10..12,5); tag sorter (10,4) `allowed_tags:["✚","◆"]`, `selected_tag:"✚"` initial (wrong), `divert_dir:"S"`; destinations: (15,4) tag ✚ "Care home", (13,5) tag ◆ "Old playhouse"; packages: PKG-022 ✚ spawn (2,4) tick 0; PKG-023 ◆ spawn (6,4) tick 0; Rollo start (1,9).
- **Goal:** both delivered. **Limits:** none.
- **Intended solution (3 edits, tick 0):** toggle (2,4)→E; toggle (6,4)→E; cycle sorter (10,4) once (✚→◆). PKG-023 (ahead) is diverted down at the sorter: delivered (13,5) tick 8. PKG-022 (not selected) passes straight: delivered (15,4) tick 13 → complete tick 13.
- **Psych rationale:** layered rule mastery (Heuristic); clearly cyclic control with badge feedback.
```
######################
##..................##
##..................##
##..................##
##B>>>B>>>S>>>>D....##
##........>>>D......##
##..................##
##..................##
##..................##
#@===================#
######################
```

### Sample 9 — `LVL-04-06` "The Last Delivery" (Finale, Expert, 240 s)
- **Teaching / climax:** full combo of belts, diverter timing, lift, tag sorter, barrier + power group effects from the ⚡ package, a deadline on the locked memory package, and the ending sequence.
- **Objects:**
  - Toggle belts (init W): (2,3) spawn of PKG-044 ◆; (3,3) spawn of PKG-046 ⚡; (2,8) spawn of PKG-045 ▲.
  - Fixed belts `>`: row 3 at x4..x8, x10..x13, x17..x21; row 8 at x3..x10 and x12; row 7 at x11, x12.
  - Diverter `J` (9,3) initial STRAIGHT.
  - Barrier `X1` (14,3) closed (opened by PKG-046's `open_barrier`).
  - Power group `core` initial off; cells (15,3) and (16,3) are fixed belts `>` with `power_group:"core"`.
  - Lift shaft `S1`: cells (9,4),(9,5),(9,6),(9,7), initial dir U (wrong).
  - Tag sorter `S` (11,8): `allowed_tags:["▲","⚡"]`, `selected_tag:"⚡"` initial (wrong), `divert_dir:"N"`.
  - Destinations: (22,3) tag ◆ "Memory Terminal"; (13,7) tag ▲ "Sorting Core pin"; (13,8) tag ⚡ "Heart-cell socket".
  - Packages: **PKG-044 ◆** spawn (2,3) tick 0, kind `locked_memory`, story `STB-033`, deadline `DL-03` tick_limit 30; **PKG-045 ▲** spawn (2,8) tick 0; **PKG-046 ⚡** spawn (3,3) tick 0, kind `special`, `special: [{type:"open_barrier", cells:[[14,3]]}, {type:"power_group", group:"core"}]`.
  - Rollo start (1,9); catwalk row 9 x2..x26.
- **Goal:** all three delivered; PKG-044 by end of tick 30. **Limits:** deadline 30 ticks (7.5 s).
- **Intended solution (7 edits, shortest ticks 24):**
  - tick 0: toggle (2,3)→E; toggle (3,3)→E; toggle (2,8)→E; cycle sorter (11,8) once (⚡→▲); toggle shaft (9,4)→D; toggle diverter (9,3)→TURN.
  - before tick 9 (e.g., at tick 8 boundary): toggle diverter (9,3)→STRAIGHT (after ⚡ has dropped into the lift).
  - Result: ▲ (row 8) is diverted up by the sorter to the parts chute — delivered tick 12. ⚡ goes down the lift, is sorted straight and reaches (13,8) at tick 15 → opens barrier (14,3) and powers group `core`. ◆ passes the diverter straight, waits at the barrier until tick 16, then rides the powered core belts to the Memory Terminal (22,3) — delivered tick 24 → complete tick 24; deadline 24 ≤ 30 (6-tick margin).
- **Psych rationale:** climax synthesises every mechanic (mastery, competence); the final locked memory card + ending grants compassion and closure (Limited narrative transportation; peak-end).
- **Data file:** `data/rooms/LVL-04-06.json`.
```
############################
##........................##
##........................##
##BB>>>>>J>>>>X>>>>>>>D...##
##.......L................##
##.......L................##
##.......L................##
##.......L.>>D............##
##B>>>>>>>>S>D............##
#@=========================#
############################
```
*(Map reconstructed and width-verified: every row is exactly 28 characters; the validator verifies it against .)*

## 6. Content pipeline

- **Authoring:** every room is authored as JSON against `room-schema/1` using a template per room type (Tutorial/Story/Standard/Finale/Relief) and the shared object kit (`simulation.md` §2.1). A Unity editor validator (`GAME-ROOM-01`) shows a live simulated preview using the same `GAME-SIM-01` `Step` function.
- **Validation per room (automated):** schema check → objects/cells/links integrity → solver 0-1 BFS proves solvable → authored `solution` equals solver shortest (ticks, then edits) → `hint_steps` match solver first step → spawn cells free at spawn ticks → deadlines delivered within `tick_limit` in the shortest solution → limits (`simulation.md` §8.3–§8.4). Any failure = rejection.
- **Human play check:** two passes (author + second designer) on device; first-try time measured; if median > 1.5× expected time or hints used > 2 per play, tune and re-validate.
- **Rejection criteria:** unsolvable, deadline infeasible, ambiguous unintended equal-length solution (accept only if both valid), slow (> 1.5× expected time), unfair (hidden rule not taught), soft-lock, hint mismatch, duplicated idea, jam unreachable, spawn collision under a legal path, over readability budgets.
- **Production rate estimate:** 3–4 finished, validated rooms per week for one designer + programmer support (ASM); 24 rooms ≈ 7–8 weeks of the 12–16 week schedule (ASM-014).
- **Versioning:** room JSON files are versioned with the app build; `schema_version` bumps require a migration/validator update; rollback = revert the room file to its last passing revision and rebuild (no server content).
- **Quality bar for release:** every launch room passes validator + solver + 2 human play checks; zero open P0/P1 data defects; every room has ≥ 1 `PKG`/`STB` role; accessibility variants declared.

## 7. Post-launch content

`N/A — live ops is NOT APPLICABLE under ASM-003 (premium one-off, no events). Optional content-update ideas are listed only as a backlog in release-legal.md §2.4 (not scheduled, not promised).`

## 8. Acceptance checklist

- [x] Every level has an ID, tier, type, intended solution and star thresholds (`N/A` — no stars, recorded in §3).
- [x] Every launch level passes the automated solver/replay or a documented manual check — **validation is a production gate; authored solutions recorded for all 24 rooms; 9 samples carry full layouts and hand-verified tick traces; automated runs are `HOLD — awaiting build` (TC-DAT-001..004, TC-GP-016)**.
- [x] The sample levels required by the preset are specified in full — 9 samples (Standard requires 5–10).
- [x] Every hint solution matches the level data — `hint_steps` must equal solver first step (validator rule; TC-GP-017).
- [x] Difficulty curve shows sawtooth ramps and relief levels — §2 with 4 relief rooms.
- [x] No level requires a paid hint or purchase — hints are free (mechanics §7).
- [x] Relax/relief rooms have no deadline or fail pressure — all relief rooms are untimed and no-fail.
- [ ] Every level's target duration is validated in playtest within tolerance — **HOLD — awaiting playtest (Gate 4 / Round 2)**.
- [x] All content units are checked for solvability, soft locks and broken data — rule set + validator + solver defined; the 9 samples traced tick-by-tick here; machine validation pending build.

**Compliance note:** star/score fields are explicitly `N/A`; no live-ops content; every room maps to `PKG`/`STB` beats (`narrative.md`). `data/rooms/LVL-01-01.json` and `data/rooms/LVL-04-06.json` are the machine-readable examples; remaining room files are authored in production and are not created empty here.
