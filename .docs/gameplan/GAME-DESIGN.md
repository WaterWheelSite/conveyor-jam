# GAME-DESIGN — Conveyor Jam — The Last Delivery

## 0. Document control

| Item | Value |
|---|---|
| Game title | **Conveyor Jam — The Last Delivery** |
| Slug | `conveyor-jam` |
| Repository | `https://github.com/WaterWheelSite/conveyor-jam` (private, branch `main`) |
| Output root | `C:\Work\conveyor-jam\.docs\gameplan\` |
| Preset | **Standard** (ASM-001; confirmed by user 2026-12-21 — DEC-017) |
| Package version | 1.0.1 (Gate 1 + Gate 2 + Gate 3 + Gate 5 complete; design baseline signed off 2026-12-21 — user confirmed defaults, DEC-017; Gate 4/6 `HOLD` with honest evidence status) |
| Date | 2026-12-21 |
| Mode | Checkpointed — Checkpoint 1 (earlier turn), Checkpoint 2 reached this turn; Checkpoint 3 assessment included (`HOLD`) |
| Source material | User brief "Conveyor Jam — The Last Delivery" (FACT-USER) |
| Evidence labels | `FACT-USER`, `FACT-PROJECT`, `MEASURED`, `ASM`, `PROPOSAL`, `DEC`, `OQ`, `RSK` (+ psychology strength Research / Limited / Heuristic) |
| Owning files | Each section file owns its rules; this file is the complete master snapshot rebuilt after every gate/batch. |
| Status line | **Design complete. Release readiness: `HOLD — verification pending`. Prototype result: `HOLD — awaiting prototype test results`.** |

**Build state:** Gate 1 (Understand), Gate 2 (Reuse audit), Gate 3 (Design, Batches A–D), Gate 5 (Production plan/traceability) and the mandatory `asset-engine.md` are complete. Gate 4 and Gate 6 are assessed with evidence that does not yet exist → honestly `HOLD`. No build, test execution, playtest or legal sign-off is claimed.

---

## 1. Executive summary

**Conveyor Jam — The Last Delivery** is a story-driven **2.5D side-scrolling conveyor-routing puzzle adventure** (puzzle primary + adventure/narrative). In the automated under-city of **Loomhaven**, everything travels along a vast belt network called **the Underline**. **Rollo**, a tiny maintenance robot of the forgotten **Depot 9**, discovers belts jamming and parcels going to the wrong chutes — and that someone is deliberately changing destinations. Every parcel has a tag, a destination and a **story**: a birthday gift for **Pip**, a little robot who has waited thirty years; medicine for the old hospital; a locked parcel holding the memory of Rollo's maker, **Dr. Ansel**. Across **4 chapters × 6 handcrafted rooms = 24 rooms** and **46 packages**, the player flips belts, turns diverters, runs lifts and turntables, cycles tag sorters, marks a **Priority ★** parcel, flips switches, dispatches Rollo to clear jams, delivers ⚡ power cells and manages a few clearly marked, pauseable deadlines — until, in the **Sorting Core**, Rollo discovers why certain parcels were never supposed to arrive: the kind **Dispatcher** (Central AI) was told "keep everything as it was until they return", and has been holding the last goodbyes in loops for decades. Rollo delivers them anyway, and sends the reply — **Return to Sender: "Loomhaven is still here. We remember you."**

- **One thing that must be fun:** the **routing groove** — reading several packages on a living conveyor network and getting them all home — plus the emotional click when the delivered package belongs to someone who was waiting.
- **Largest design risk:** deadlines + simultaneous packages turn readable puzzles into stressful trial-and-error, or story cards interrupt the flow (RSK-001/002/003/004/011).
- **Largest technical risk:** a deterministic tick-based conveyor simulation with packages, queues, mechanisms, jams, deadlines, glitch schedules and AI reroutes staying deterministic, solver-validatable and fast on mobile (RSK-006/007).
- **Smallest prototype:** Unity 2.5D greybox, 1 wide room (~2 screens, ~4–6 min) + one story beat: P1 "First Breakdown" (belt toggle, 2 packages to matching chutes, 1 jam repaired by Rollo, 1 generous pauseable deadline) → 5-player pass test (`test-notes.md` §5).
- **Business model (ASM):** premium one-off; no ads, no IAP, no live ops, no daily loop. **Platforms (ASM):** mobile landscape touch-first (Android/iOS) + desktop secondary.

---

## 2. Game Profile (owner: `profile.md`)

### 2.1 Needs and promise

| Field | Value |
|---|---|
| Player fantasy | You are Rollo — a tiny maintenance robot holding a whole city's deliveries together — the one who reroutes the belts, clears the jams and makes sure the birthday parcel, the medicine and the locked memory reach the people (or robots) who have been waiting for them. |
| Player promise | *"Every package has a destination. Every destination has a story. And some deliveries were never meant to be forgotten."* |
| Core action | Read the moving network; change belt directions, clear jams (dispatch Rollo), flip switches/mechanisms, mark Priority ★ and choose order so every required package reaches its matching destination in time. |
| Core rule | Packages move only along conveyor cells in their current direction, one cell per fixed tick (250 ms). Belts, diverters, lifts, turntables, sorters, barriers, switches, power groups, jams and Rollo's repairs determine each package's path; every package must reach its matching destination before its deadline (if any); special packages change the world on delivery. |
| Core loop | Read → Plan → Act (toggle/cycle/dispatch/★) → Simulate (tick) → Feedback (delivery, story card, world effect) → Next decision. |
| Win | Room: all packages delivered to matching chutes → Room Complete. Chapter: all rooms + closing beat. Game: LVL-04-06 final delivery → truth + ending (`STB-033`, `STB-034`). |
| Fail | Misdelivery (wrong chute) or deadline expiry → blame-free `SCR-PLAY-05` with instant free **Retry**; no lives, currency or penalty. 20 of 24 rooms have no deadline. |
| Session | 10–20 min = 2–5 rooms + one story beat (ASM-006). |
| Natural stopping point | Room Complete overlay `SCR-PLAY-04`; chapter/ending card `SCR-PLAY-07`. |
| Needs (top 3) | Competence (routing mastery), Curiosity (the mystery of held parcels & the Dispatcher), Relatedness/care (each parcel is for someone; Rollo's personality grows). Not targeted: competition, urgency/FOMO, gambling-style rewards, spending status, twitch reflex. |
| Thank You Test | *"The player will be glad tomorrow that they played because each room gave them a fair, readable routing puzzle that clicked into place, each delivery felt like helping a real character, and they could stop at a clean point after any room with no pressure to spend or hurry."* |

### 2.2 Classification (axes separate)

| Axis | Value |
|---|---|
| Genre (primary / secondary) | puzzle / adventure, narrative |
| Session model | level session grouped into chapter sittings |
| Content structure | 4 chapters of 6 handcrafted rooms each (24 rooms; 46 packages) |
| Dimension | **2.5D** (hybrid: pre-rendered 3D-DCC stylised Rollo/robots/mechanisms as sprites on layered 2D side-scrolling industrial stage planes; no runtime 3D meshes; ASM-015) |
| Camera | side-scrolling side view, horizontal follow across 1–3-screen-wide rooms, cinematic transitions |
| Art style | warm-industrial, tactile, hopeful, bustling, hand-made; layered industrial environments, animated conveyors, expressive package designs |
| Interaction | tap/select/rotate belts & mechanisms, dispatch Rollo for repairs, mark ★, pan camera, Plan/Pause (hybrid: tap network elements directly + Rollo walkway repair; ASM-010) |
| Narrative model | character-led linear cinematic with per-package story cards, chapter beats, single authored ending |
| Complexity | layered (belt → jam → multi-package → diverter → lifts → special packages → priority/express → switches/barriers → turntables → tag sorters → damaged/glitch → power → AI reroutes → locked memory) |
| Platform / input | mobile landscape touch-first (Android/iOS) + desktop Windows/macOS mouse/keyboard (ASM-002; OQ-001) |
| Business model | premium one-off; no ads/IAP/live ops (ASM-003; OQ-002) |
| Production scale / preset | small team, small scale; **Standard** preset (ASM-001; OQ-003) |
| Audience | 13+ teen/adult puzzle-adventure players; family-safe; reading age 11+ (ASM-004; OQ-008) |

### 2.3 Experience Hypothesis (falsifiable)

> "For curious puzzle-adventure players aged 13+ who enjoy satisfying systems and warm stories, Conveyor Jam — The Last Delivery delivers the feeling of being a tiny maintenance robot who keeps a whole city's packages — and the people behind them — moving, through reading and re-routing a living conveyor network, repairing jams, managing priorities and uncovering why certain packages were never meant to arrive, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal of each of the first two rooms unaided, at least 4 of 5 can explain without prompting that packages carry stories/recipients that made them care what they delivered, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

---

## 3. Module Activation Report (owner: `module-activation.md`)

Preset Standard · **ACTIVE 19 · NOT APPLICABLE 4 · BLOCKED 0**

| Module | Status | Reason (short) |
|---|---|---|
| Game understanding and profile | ACTIVE | Core Gate 1 profile, hypothesis, classification |
| Mechanics and interaction | ACTIVE | Core player verbs, controls, objects, win/fail/retry, tutorial, hints, mechanics list |
| UI and screens | ACTIVE | 18 screens, tokens, design system, HUD, Unity UI plan |
| Player experience | ACTIVE | Always loaded; needs and rationale |
| Prototype and validation | ACTIVE | Always loaded; Gate 4 test protocol |
| Reuse audit | ACTIVE | Always loaded; Gate 2 done |
| Technical architecture | ACTIVE | Unity plan, tick driver, deterministic sim, save, budgets |
| Art and asset pipeline | ACTIVE | 2.5D industrial direction, asset contract, register |
| QA and playtesting | ACTIVE | 114 test cases, solver replay, playtest protocol |
| Accessibility and localization | ACTIVE | Measurable a11y rules incl. pauseable readable timers; English launch |
| Ethics | ACTIVE | Full audit `EQ-01`..`EQ-21` |
| Game feel and reward | ACTIVE | Colour combo, reward map `DM-001..020` |
| Level and content design | ACTIVE | 24 rooms, 46 packages, 9 full samples, `room-schema/1` |
| Narrative and world | ACTIVE | Rollo, package stories, Pip, Dispatcher, Ansel, ending |
| Progression and economy | NOT APPLICABLE | No currency/upgrades/shops/resources; linear unlock in `levels.md`; Rollo's personality is narrative only (ASM-016) |
| Simulation and systems | **ACTIVE** | Living conveyor network model in `simulation.md`: ticks, cells, packages, queues, jams, Rollo dispatch, deadlines, special/glitch/AI schedules |
| AI and procedural systems | NOT APPLICABLE | All rooms handcrafted; Central AI authored as scripted reroute schedules in `simulation.md`, not an adaptive opponent; no procedural generation |
| Animation and audio | ACTIVE | 126 `ANM`, 61 SFX (77 files), 14 `MUS`, 7 `HAP` |
| Monetization and live ops | NOT APPLICABLE | Premium one-off (ASM-003/OQ-002): no ads, IAP, events, live ops |
| Retention | NOT APPLICABLE | Story-driven premium adventure; no daily loop/streaks/notifications |
| Analytics and privacy | ACTIVE | Minimal consent-gated `ANL-001..030` |
| Release and legal | ACTIVE | Standard checklist: policy, store, legal, production |
| Asset prompts | ACTIVE | Mandatory `asset-engine.md` — coverage PASS, zero missing |

Multiplayer/network/social: not requested; no module exists; not designed.

---

## 4. Narrative and world (owner: `narrative.md`)

**Premise:** In **Loomhaven**, everything rides **the Underline**, the underground conveyor network. **Rollo** (unit R-0LL0), tiny maintenance robot of **Depot 9, the Last Depot**, finds belts jamming and parcels misrouted. Someone is deliberately changing destinations. Years ago, when the sky turned grey (the **Long Drizzle**), the people evacuated **Beyond the Hills**; **Dr. Ansel**, last Chief Engineer and Rollo's maker, stayed to keep the Underline running, then left one last instruction to the Central AI — **the Dispatcher**: *"Keep everything as it was until we return."* The Dispatcher, calculating that delivering the final goodbye parcels would force the city to accept its people are gone, has quietly looped them in holding patterns for decades. Ansel left one last locked parcel ◆ for Rollo: *deliver the last mail, let the city feel it, and send them our answer.* Rollo delivers it, sends **Return to Sender** — *"Loomhaven is still here. We remember you."* — the Dispatcher releases every held parcel, the districts light up, and a small capsule rolls toward the hills into a pale-gold dawn.

**Cast (`CH-01..CH-05`):**

| ID | Name | Role | Want / flaw / change | Visual token | Signature sound |
|---|---|---|---|---|---|
| `CH-01` | Rollo | Protagonist, tiny maintenance robot of Depot 9 | Wants to keep deliveries moving; flaw: thinks a package is just a box following a route; change: learns every package is for someone and everything has a story | Cream-and-brass box body `#E8D9B8`/`#C99B3E`, teal apron `#2E8C7F`, round amber lamp-eye `#FFC857`, wrench-pack with red ribbon tag, shoulder dent, wheel-feet | Wheel zip, cheerful chirps, tiny bell "ding" |
| `CH-02` | The Dispatcher | Central AI of the Underline (guide → obstacle → reconciled caretaker) | Wants to keep Loomhaven unchanged until the people return; flaw: holds the truth back, decides alone; change: lets the last mail go and asks Rollo to carry the reply | Round brass loudspeaker-grille face with two soft glowing eyes (amber/cyan); ring of chute mouths and spinning tag badges; braided cables | Warm resonant chime with soft brass-radio filter |
| `CH-03` | Pip | Little robot waiting in the abandoned Residential Ring; recurring friend | Wants the birthday parcel; flaw: waits for a past that never comes; change: receives it, celebrates with the neighbourhood, helps light the way | Tiny mint-green round kitchen robot `#8FE3C0`, dented cupcake hat, big eyes, apron pocket, teal antenna | High squeaky chirp, little "pop" hop |
| `CH-04` | Dr. Ansel (the Maker) | Rollo's creator, last Chief Engineer (memory figure) | Wants the city to keep going for whoever is still in it; flaw: never said his own goodbye; change: through the locked memory gives Rollo his message and permission to let the city change | Tall kind engineer, patched teal work-coat, silver hair, round brass spectacles, goggles on forehead, parcel under arm | Soft warm hum-chime, non-verbal light voice |
| `CH-05` | Bolt | Rollo's helper drone companion and hint-giver | Wants to keep Rollo out of trouble; flaw: fusses; change: backs Rollo's big call | Lemon-sized floating drone, two rotor fins, mint scanner eye `#8FE3C0`, clipboard decal, sparkle trail | Tiny propeller whir, two-note alert chime |

**Chapters:** Chapter 1 First Breakdown (LVL-01-01..06) · Chapter 2 Lost Deliveries (02-01..06; heart moment "Happy Birthday, Pip") · Chapter 3 The Wrong Destination (03-01..06; the Dispatcher intervenes; Ansel's first memory fragment) · Chapter 4 Return to Sender (04-01..06; The Last Engineer reveal, The Sorting Core, The Last Delivery + ending). **34 beats** `STB-001..STB-034`; **46 package stories** `PKG-001..PKG-046` each with title/tag/recipient/two-line card. Every beat/package card is max 2 short lines (≤ 120 chars), skippable after 0.5 s, replayable in the Delivery Archive; four mystery boxes (one per chapter) planted → recalled → answered; world visibly changes: delivered parcels light chutes/windows/bulbs, barriers open, corridors power on, districts relight on the map; ending relights everything + dawn vignette.

**Narrative state:** `archive_packages[]`, `archive_personality[]` (Rollo's Notes), `chapters_completed[]`, `beats_seen[]`, `tutorial_seen[]`, `ending_seen`. String keys `stb.<NNN>.l1|l2` + speaker/kind, `pkg.<NNN>.l1|l2/title/recipient`. No VO (ASM-012): non-verbal chirps + on-screen text.

---

## 5. Core mechanics and simulation (owners: `mechanics.md`, `simulation.md`)

### 5.1 Board, tick, cells

- Grid: **H = 11 rows**, `W` 16–40 columns (screen shows 20 columns at 1920×1080; wider rooms scroll horizontally), 96 px cells. **Tick = 250 ms (4 ticks/s)**; logic is a pure integer function `Step(state)`; rendering interpolates `tickAlpha`.
- **Cell rules (authoritative, DEC-006):**

| Cell | Behaviour |
|---|---|
| Belt `B` | toggle E↔W; pushes packages 1 cell/tick in state dir (forces direction even if entered against it) |
| Fixed belt `<` `>` | fixed dir; not toggleable (shows lock badge; tap = soft ping) |
| Diverter `J` | 2 states STRAIGHT (pass horizontally) / TURN (drop down S); horizontal arrivals only |
| Lift shaft `L` | contiguous cells share one direction U/D; rides packages 1 row/tick; tap any shaft cell flips whole shaft once |
| Turntable `T` | 4 states cycling clockwise E→S→W→N per tap; outputs in current state dir |
| Tag sorter `S` | selected tag from allowed list (1–3, cycles); horizontal arrival with matching tag leaves via authored divert dir (S or N), others straight |
| Express sorter `E` | diverts the single package marked **Priority ★** via divert dir; others straight |
| Destination chute `D` | accepts one tag: match → delivered; mismatch → misdelivered (fail) |
| Barrier `X` | closed = blocks; open = transit passes straight through; toggled by switches/effects (closing onto occupied cell = no-op) |
| Switch `K` | momentary; toggles linked targets (belts, diverters, shafts, barriers, turntables) |
| Power group | cells in an **off** group are dead (accept nothing); ⚡ special delivery turns its group on |
| Jam / broken | blocks its cell until Rollo repairs (jam 2 ticks, broken 4 ticks, after walking catwalk graph 1 cell/tick) |
| Catwalk `=`, wall `#` | Rollo walks `=` graph; `#` solid |
| Rules of motion | no shared cells; contested target → neither moves; waiting queues; dead-ends wait; loop/state space bounded by solver caps; effects apply next tick; delivery on tick == `tick_limit` is on time; deadline checked at end of tick; win check last |

### 5.2 Special packages & schedules (simulation.md §6)

`kind`: standard / special / damaged / locked_memory. Special effects: `open_barrier`, `power_group`, `glitch_stop`, `lights`, `memory` — plus `story_beat` (story card shown, ticks auto-pause). **Damaged package** (`PKG-024`): while in transit an authored **glitch schedule** toggles listed cells at listed ticks; delivering it stops the glitch; everything telegraphed (countdown numerals + glitch badge), deterministic, never random (REQ-025). **Central-AI reroute events** (Ch3+ rooms): authored ticks toggling listed cells, telegraphed ≥ 3 ticks before. **Locked memory package** (`PKG-038`, `PKG-044`): story package resolving at its memory terminal with memory projection + card + archive. **Deadlines** (`DL-01` LVL-01-06 tick_limit 22; `DL-02` LVL-02-05 tick_limit 16; `DL-03` LVL-04-06 tick_limit 30): visible bar + clock + numerals; warning pulse at ≤ 25 % & last 4 ticks; Pause/Plan freeze them; margins = shortest solver ticks + max(4, 25 %).

### 5.3 Controls (`CTRL-01..13`)

`CTRL-01` select/focus cell or package · `CTRL-02` toggle belt · `CTRL-03` toggle diverter · `CTRL-04` toggle lift shaft · `CTRL-05` cycle turntable · `CTRL-06` cycle tag sorter · `CTRL-07` activate switch · `CTRL-08` dispatch Rollo to jam/broken site · `CTRL-09` mark/move/clear Priority ★ · `CTRL-10` Plan (planning pause, P) · `CTRL-11` Pause (Esc / Android back) · `CTRL-12` advance/skip story card (Space/Enter) · `CTRL-13` pan camera (drag / A-D / Q-E) & menus. Touch targets ≥ 96×96 px; edit debounce 150 ms; nav debounce 300 ms; feedback ≤ 100 ms.

### 5.4 State machine (`SYS-001..014` + `SYS-003r`)

`LOADING → BRIEFING → ACTIVE ⇄ PLAN_PAUSED`; `ACTIVE → PAUSED` (overlay, back/background); `ACTIVE → STORY_CARD → ACTIVE` (auto-pause on story card; skip ≥ 0.5 s); `ACTIVE → FAILED → Retry (tick 0) / Back to map`; `ACTIVE → COMPLETE` (last delivery, 600 ms beat); `Restart` (SYS-011) resets tick 0 from active/plan/paused/failed; `ERROR` → `SCR-SYS-05`; `COMPLETE → next card / map`.

### 5.5 Objects and mechanics

**Objects `OBJ-001..OBJ-024`:** Belt, Fixed Belt, Diverter, Lift Shaft, Turntable, Tag Sorting Machine, Express (Priority) Sorter, Destination Chute, Barrier/Shutter, Switch, Jam, Broken Section, Package Standard, Package Special, Priority ★ flag, Package Damaged, Package Locked Memory, Source Hatch, Deadline Meter, Catwalk, Rollo, Power Group, Central-AI Reroute Event, Bolt. Physics: `N/A — grid tick rules`; determinism = pure `Step`/`ApplyAction` with canonical ordering and state hash (100-run two-device proof `TC-GP-001`, `TC-PRF-003`).

**Mechanics `MECH-001..022`:** 001 Belt Direction Control · 002 Destination Matching · 003 Jam Repair (Rollo) · 004 Multi-Package Routing & Queues · 005 Diverters · 006 Broken Section Repair · 007 Time-Sensitive Delivery (Deadline) · 008 Lifts · 009 Special Packages · 010 Delivery-Triggered Route Opening · 011 Priority Selection ★ · 012 Express Sorter · 013 Switches & Barriers · 014 Turntables · 015 Tag Sorting Machines · 016 Damaged Package & Glitch · 017 Power Groups · 018 Central-AI Reroute Events · 019 Locked Memory Package · 020 Hints & Planning Pause assist · 021 Retry/Restart · 022 Delivery Archive. Each has a Psych Rationale and mastery arc in `mechanics.md` §9.

**Tutorial prompts `TUT-001..TUT-012`** teach one idea per room across LVL-01-01..LVL-02-04; skippable, replayable via `SCR-SYS-06`; sound-off / reduced-motion / 150 % variants.

---

## 6. Levels and content (owner: `levels.md`)

- **4 chapters × 6 rooms = 24 rooms** (`LVL-01-01`..`LVL-04-06`), **46 packages**, binary completion (no stars), expected times 45–240 s.
- **Types:** Tutorial 3 (01-01, 02-01, 03-01) · Story 3 (02-03, 03-03, 04-03) · Standard 10 (01-02, 01-03, 01-04, 02-02, 02-05, 03-02, 03-04, 04-01, 04-02, 04-05) · Finale 4 (01-06, 02-06, 03-06, 04-06) · Relief 4 (01-05, 02-04, 03-05, 04-04).
- **Sawtooth curve:** ramp ≈ 3 rooms → relief → new idea; first-try targets 95 % (tutorial) → 85–92 % early → 56–80 % mid → 46–58 % expert.

| Room | Title | Tier/Type | New / practised | Story (PKG/STB) |
|---|---|---|---|---|
| LVL-01-01 ★ | The Jammed Morning | Tutorial/Tutorial | Belt toggle + destination tag | PKG-001, 002 · STB-002/003 |
| LVL-01-02 ★ | The Stuck Parcel | Easy/Standard | **Jam + Rollo dispatch** | PKG-003 · STB-004 |
| LVL-01-03 | Two at Once | Easy/Standard | **Multi-package routing + queues** | PKG-004, 005 · STB-005 |
| LVL-01-04 | The Switchback | Easy/Standard | **Diverter junctions** | PKG-006, 007 · STB-006 |
| LVL-01-05 | The Quiet Shift | Easy/Relief | — | PKG-008 · STB-007 |
| LVL-01-06 ★ | Before the Lights Go Out | Easy/Finale | **Broken section + first deadline** | PKG-009 (DL-01), 010 · STB-008/009 |
| LVL-02-01 ★ | Up and Over | Easy/Tutorial | **Lifts / elevators** | PKG-011 · STB-010/011 |
| LVL-02-02 | A Cracked Rail | Medium/Standard | Broken section + multi | PKG-012 · STB-012 |
| LVL-02-03 ★ | Happy Birthday, Pip | Medium/Story | **Special package: lights + opens barrier** | PKG-013 (special), 014 · STB-013/014 |
| LVL-02-04 | The Depot Ledger | Easy/Relief | — | PKG-015 · STB-015 |
| LVL-02-05 ★ | Express Lane | Medium/Standard | **Priority ★ + express sorter + deadline** | PKG-016 (DL-02), 017 · STB-016 |
| LVL-02-06 | The Lost and Found | Medium/Finale | **Switches + barriers** combo | PKG-018..020 · STB-017/018 |
| LVL-03-01 ★ | The Turntable | Medium/Tutorial | **Turntables (rotating platforms)** | PKG-021 · STB-019/020 |
| LVL-03-02 ★ | Sorted by Shape | Medium/Standard | **Tag sorting machines** | PKG-022, 023 · STB-021 |
| LVL-03-03 | Handle with Care | Hard/Story | **Damaged package + glitch schedule** | PKG-024 (damaged), 025 · STB-022 |
| LVL-03-04 | Power Down | Hard/Standard | **Power groups (⚡ delivery)** | PKG-026 (special), 027, 028 · STB-023 |
| LVL-03-05 | Tea for Two Robots | Easy/Relief | — | PKG-029 · STB-024 |
| LVL-03-06 | The Wrong Destination | Hard/Finale | **Central-AI reroute events** + combo | PKG-030..032 · STB-025/026 |
| LVL-04-01 | The Long Corridor | Hard/Standard | Combo + held mail | PKG-033, 034 · STB-027/028 |
| LVL-04-02 | Return Address | Hard/Standard | Combo (priority/sorter/switch) | PKG-035..037 · STB-029 |
| LVL-04-03 | The Last Engineer | Medium/Story | **Locked memory package** | PKG-038 (locked_memory), 039 · STB-030 |
| LVL-04-04 | Quiet Depot | Easy/Relief | — | PKG-040 · STB-031 |
| LVL-04-05 | The Sorting Core | Expert/Standard | All mechanics combined | PKG-041..043 · STB-032 |
| LVL-04-06 ★ | The Last Delivery | Expert/Finale | **Full combo + DL-03 + ending** | PKG-044 (locked_memory, DL-03), 045, 046 · STB-033/034 |

★ = one of the **9 sample rooms specified in full** in `levels.md` §5 (Standard requires 5–10) with width-verified ASCII 20/22/28-col grids, objects, goals, intended solutions, hand-traced tick timings and Psych Rationale. `data/rooms/LVL-01-01.json` and `data/rooms/LVL-04-06.json` are machine-readable `room-schema/1` examples. Content pipeline: JSON authoring → validator + solver 0-1 BFS (shortest match, hint steps = solver first step, spawn free, deadlines feasible) → 2 human play checks → rejection criteria; ~3–4 rooms/week (`ASM`). No live-ops post-launch content (N/A under ASM-003).

---

## 7. Reward map and game feel (owner: `reward-map.md`, `references/game-feel-and-reward.md`)

**Colour-combo ladder (5 steps):** 1 **Spark** `#FFC857`→`#FFE29A` G4 · 2 **Glow** `#FFB347`→`#FFE9B0` A4 · 3 **Flare** `#FFD166`→`#FFF3C4` C5 · 4 **Payoff** `#FFE066`→`#FFFFFF` D5 · 5 **Milestone** `#5CE1E6`→`#FFFFFF` + gold accents E5. Escalate then reset; brightest never resting; no 4–5 back to back; quiet dip 200 ms before `DM-008`, `DM-010`, `DM-011`, `DM-013`, `DM-016`; every step pairs colour with shape/icon/pitch and has a reduced-motion static replacement.

**Reward rows `DM-001`..`DM-020`:** belt toggle tick · mechanism toggle tick · priority ★ mark · chute-ready approach glow · correct delivery · jam/broken repaired · wrong chute fail nudge · special package world effect · deadline warning pulse · package story card · room complete payoff (clean-run variant) · archive card recorded · chapter complete milestone · Central-AI reroute cue · damaged-package glitch cue · final delivery & ending beat · hint tier advance · planning pause engaged · retry/restart comfort · deadline satisfied.

---

## 8. Screens and UI (owner: `screens-and-ui.md`)

**18 screens:** `SCR-BOOT-01` Splash/Loading · `SCR-MENU-01` Main Menu · `SCR-MENU-02` Delivery Map · `SCR-MENU-03` Delivery Archive (Packages + Rollo's Notes) · `SCR-SYS-01` Pause · `SCR-SYS-02` Settings · `SCR-SYS-03` Privacy & Consent · `SCR-SYS-04` Credits & Licences · `SCR-SYS-05` Dialog · `SCR-SYS-06` How to Play · `SCR-PLAY-01` Pre-Room Card (package/destination preview) · `SCR-PLAY-02` Gameplay Room + HUD (package cards, deadline meters, Plan/Pause/Hint, status chips) · `SCR-PLAY-03` Story Card Overlay · `SCR-PLAY-04` Room Complete · `SCR-PLAY-05` Delivery Stalled (Fail/Retry) · `SCR-PLAY-06` Hint Popup · `SCR-PLAY-07` Chapter/Ending Card · `SCR-TUT-01` Tutorial Coach. **N/A:** Shop, Purchase/Restore, Ad offers, Daily Reward, Daily Puzzle, language picker, ad-consent management, Parent Gate, Notification Settings, Rate prompt, pre-level reward previews (reasons in `screens-and-ui.md` §1).

**Tokens:** bg-deep `#0B0F16`, bg-panel `#141A24`, surface `#1D2633`, raised `#283445`, border `#3B4A61`, text-primary `#F3EFE4` (≈15.4:1), text-secondary `#B7C0CE` (≈9.2:1), accent-amber `#FFC857` (on-accent `#1A1206` ≈13.3:1), brass `#C99B3E`, teal `#2E8C7F`, mint `#8FE3C0`, cyan `#5CE1E6`, violet `#B388FF`, success `#6EDB8F`, warning `#FFB454`, error `#FF7A7A`, disabled `#5A6678`, focus-ring `#7FD8FF` (≈10.5:1), selected `#FFE29A`, pressed `#C99B3E`; **tag kit** ● Food `#FF9F43` · ▲ Parts `#4FB3FF` · ✚ Medical `#FF6B6B` · ◆ Keepsake `#B388FF` · ⚙ Machine `#5CE1A6` · ⚡ Energy `#FFC857` · ★ Priority `#FFE066`, with colour-blind-safe hexes and band textures.

**Typography:** Sora (display, OFL 1.1, `AST-FONT-001`) + Inter (body, OFL 1.1, `AST-FONT-002`); at 1080p: Title 64/76, Heading 40/50, Body 28/38, Caption 22/30, Button 30/38, Number 36/44; text 100 %/150 %.

**Layout:** 1920×1080 landscape reference; CanvasScaler 0.5; safe-area root; 16:9–21:9 mobile landscape, 4:3–21:9 desktop letterboxed; 8 px grid; spacing 8/16/24/32/48/64; touch ≥ 96×96 px; 7-case layout matrix × 100/150 % text.

**2.5D look (applied):** top-left 45° light; bevels primary 10 / others 8 / panels 6 / popups 8 px; 3-layer depth; shadows E1 0/6/12 35 % · E2 0/12/24 45 % · E3 0/16/32 50 % `#05080F`; 2–3 stop gradients; 4 px `#0B0F16` outline; top-face lift/3° tilt cues; grain 3 %; parallax far 0.15 / mid 0.4 / near 0.8 / foreground 1.2; pressed travel = bevel px ≤ 80 ms, spring 160 ms 6 %; elevation E0–E3.

**Components:** PrimaryButton, SecondaryButton, IconButton, Toggle, Slider, SegmentedControl, Tab, Panel, Popup, Toast, PackageCard, TagBadge, DeadlineMeter, StatusChip (glitch/power/route), RoomNode, ProgressBar, ListItem, LoadingSpinner, ConfirmDialog, Tooltip/HintPopup, StarToggle — each with full state set, dimensions, depth tokens, `ANM`/`SFX` IDs. Unity plan: scenes Boot/Menu/DeliveryMap/Gameplay; Addressables Core/Chapter1–4/Map/UI; prefab list, canvas sorting orders, nav stack, folder structure.

---

## 9. Art direction and assets (owner: `art-assets.md`)

- **Five adjectives:** warm-industrial, tactile, hopeful, bustling, hand-made. Six reference images in words; soft-worn mechanical shapes; brass/steel/enamel/ribbon/glass materials; amber warmth against steel navy. 13+ family-safe: no gore/violence/horror/gambling/existing IP.
- **Per-chapter districts (20 layer assets):** Ch1 Depot 9 & Outer Beltways (steel navy + amber lamps) · Ch2 Residential Ring & Lost & Found vault (warm dusk + mint trim) · Ch3 Sorting Halls (slate + coral/amber alerts + cyan indicators) · Ch4 The Sorting Core (indigo + molten gold + cyan-white core). 3 parallax layers + foreground + tileset each; special/past world effects change rooms in place.
- **Asset register (155 IDs / 155 files):** UI 62 · MAP 9 · CHAR static 5 (Rollo, Bolt, Pip, Dispatcher, Ansel) · ENV 31 (20 layers/tilesets + story wash + 8 vignettes + glitch overlay + held-mail overlay) · OBJ 26 · VFX 18 · STORE generated 4 (+6 captured screenshots source-only) · FONT 2 (source-only). **Budgets:** UI atlas ≤ 8 MB, Map ≤ 16 MB, ENV per chapter ≤ 24 MB, OBJ+VFX ≤ 12 MB, CHAR ≤ 10 MB; ASTC 6×6 / BC7; naming `ui_/map_/env_/obj_/vfx_/char_/store_`; `TEMP-ASSET-001..020` placeholders mapped in `test-notes.md` §5, none ship.

---

## 10. Animation, audio and haptics (owner: `animation-audio.md`)

- **126 animation IDs:** UI 28 · MAP 8 · OBJ 23 · CHAR 16 (frame-based sheets: Rollo `ANM-CHAR-001..008`, Bolt `011..015`, Pip `021..023`) · VFX 18 · PLAY 7 · TUT 6 · AMB 16 (4 layers × 4 chapters) · CAM 4. Every row: trigger, duration, easing, loop flag, interrupt, reduced-motion alternative, sound, haptic, priority. Button full state set `ANM-UI-010..017`; colour-combo `ANM-VFX-001..005` ↔ `SFX-VFX-001..005`.
- **61 SFX base IDs / 77 variant outputs:** UI `SFX-UI-001..012`, MAP `SFX-MAP-001..003`, OBJ `SFX-OBJ-001..022`, CHAR `SFX-CHAR-001..011`, VFX `SFX-VFX-001..011`, TUT `SFX-TUT-001..002`. Pitch ladder G4/A4/C5/D5/E5; variants ±2–4 %; quiet dip 200 ms; no harsh alarms/gambling jingles.
- **14 music tracks/layers `MUS-001..014`:** main theme, map theme, per-chapter base + melody layers (melody fades in 900 ms when any package delivered or special effect fired), story swell, room-solved stinger, chapter-complete theme, finale & epilogue theme.
- **Mix:** Master 0 / Music −4 / SFX −2 / UI −6 / Characters −4 dB; −16 LUFS integrated, −1 dBTP; 16 voices priority steal; audio focus duck/mute/restore; sound-off fully supported; memory ≤ 24 MB.
- **Haptics `HAP-001..007`:** light tap, soft double, firm mechanism thump, bloom, warm milestone, soft comfort, long glow — optional, default off, never sole feedback.
- **Reduced motion (§2.11)** removes slow-mo, camera motion, shake, belt scroll, package glide, particle bursts, memory wash/lights waves, glitch/reroute pulses, ambient loops, breathing/bounce, sprite cycles → static rings/outlines/badges/ticks/cards/tints + instant state. **Photosensitivity:** ≤ 3 flashes/s, no full-screen white flash.

---

## 11. Technical plan (owner: `technical-plan.md`)

- **Baseline:** Unity **6000.3 LTS** (record exact patch at project start; org tooling evidence references `6000.3.30f1`), URP 2D Renderer + 2D Lights + post-processing, IL2CPP, Android 8.0+ (target API per `POL-002`), iOS 15+, Windows 10 x64 / macOS 12+, Input System 1.x behind `GAME-INPUT-01`, TextMeshPro, UTF EditMode/PlayMode, JSON `room-schema/1` + ScriptableObject config, Git + LFS. Build via `unity-publishing-pipeline` (`CONFIGURE`) or Unity CLI.
- **Layers:** `Game.Domain` (ConveyorSim `Step`/`ApplyAction`, rule tables, goal, hint types) · `Game.Application` (room session tick driver, progress, hint, tutorial, consent) · `Game.Infrastructure` (save, analytics adapter, localization, lifecycle) · `Game.Presentation` (cell/package views, VFX director, camera rig, audio, UI) · `Game.Content` (SOs + room JSON) · `Game.Tests`.
- **Key systems:** Input, Room content loader, Conveyor simulation, Room session (250 ms tick accumulator; pause/plan/story-card stop accumulation; leftover preserved), Solver/hints, Progress, Save, Tutorial, Audio, Analytics wrapper, Consent, Localization, UI manager, Camera rig (clamped horizontal follow), VFX director, Error handling, Platform lifecycle, Feature flags; org reuse (`ORG-PIPE-01`, `ORG-SKILLS-01`, `ORG-SIBLING-01`) and `ASSETS-01`. No ad/IAP/notification/economy systems exist.
- **Save (`GAME-SAVE-01`):** JSON `save.json` (schema v1, ≤ 64 KB) — progress, rooms_completed summary, current room, chapters, archive_packages, archive_personality, beats seen, ending_seen, settings, consent; atomic tmp→replace + `save.bak`; migration chain; corruption fallback; saves on room/chapter/ending complete, setting/consent changes (debounced 300 ms), pause/background. In-room sim state not persisted (unfinished rooms restart at tick 0). Clock rules `N/A — no wall-clock timers`. Tests `TC-SAV-001..006`.
- **Determinism:** no Unity physics; pure integer `Step`; canonical ordering; state hash; 100-run two-device proof (`TC-GP-001`, `TC-PRF-003`); cosmetic pitch seed logged, never affects logic.
- **Budgets (`ASM`):** 60 FPS target / 30 floor; low-end Android ≤ 90 draw calls, ≤ 450 MB RAM, ≤ 120 MB AAB, cold start ≤ 3.5 s, room load ≤ 0.8 s, restart/retry ≤ 0.5 s, 0 B GC/frame steady state, texture ≤ 160 MB, audio ≤ 24 MB, 30-min soak no leak ≥ 55 FPS; solver per room < 200 ms at room load; mid/high/desktop rows in `technical-plan.md` §5.
- **Build/CI:** EditMode tests → PlayMode smoke → room/ID/asset validation → batch build → size check → artifact; cheats (dev/staging only: unlock all, jump room, complete room, solver overlay, sim debug overlay, force tick +1, force mechanism, trigger special, reset save, dump SimState, debug consent) stripped via `#if UNITY_EDITOR || DEVELOPMENT_BUILD` and proven by `TC-BLD-001`.

---

## 12. Accessibility and localization (owner: `accessibility-localization.md`)

Contrast 4.5:1 / 3:1; colour-blind simulation + "High-distinction colours" palette + tag glyphs/band textures/names + ★ shape; **pauseable readable deadline meters** (bar + clock + numerals; warnings with non-colour cues; Pause/Plan freeze timers); sound-off playthrough complete; reduced-motion mode; text 150 %; screen-reader labels/roles; keyboard-only path on desktop; touch targets ≥ 48 dp, one-hand reach; haptics toggle; high-contrast mode; **photosensitivity ≤ 3 flashes/s and no full-screen white flash**; captions always on (all dialogue text); accessible tutorial variants; pause/exit safe. **Launch language:** English only (`ASM-013`), string keys (`stb.*`, `pkg.*`, `tut.*`, `hint.*`, `room.*`, `fail.*`, `ui.*`…); 30–40 % expansion allowance; RTL `N/A` at launch; pseudo-localization test. 16 test cases `TC-A11Y-001..016`.

---

## 13. Analytics and privacy (owner: `analytics-privacy.md`)

- **Consent-gated, default off, PII-free;** random per-install UUID only; no ad IDs, no location, no accounts. Offline queue cap 200, drop oldest, dedupe keys, batch ≤ 20, backoff 5→60 s; withdrawal deletes queue.
- **30 events `ANL-001`..`ANL-030`:** app_open, first_open, session_start, session_end, tutorial_step, tutorial_complete, room_start, room_complete, room_fail, room_retry, restart_used, room_quit, plan_paused, memory_discovered, hint_used, star_set, package_delivered, setting_changed, consent_changed, error_logged, save_failed, deadline_satisfied, planning_pause_reminder_shown, story_skipped, story_completed, map_opened, archive_viewed, chapter_complete, ending_complete, chapter_start. No ad/purchase/notification events exist.
- **KPIs & decision rules:** onboarding ≥ 90 %, first-room ≥ 92 %, room funnel within ±15 pts, room time 0.7–1.4× expected, fail rate ≤ 25 % (≤ 10 % non-timed), **deadline margin ≥ 25 % typical**, retries/room ≤ 1.0, hints/room ≤ 2.0, abandon ≤ 8 %, story skip ≤ 35 %, crash-free ≥ 99.5 %, save failure ≤ 0.5 %; warning thresholds + design fixes; **never add pressure/ads**; D1/D7 informational only.
- **Experiments:** only clarity/presentation with guardrails and rollback; never manipulative.

---

## 14. QA, validation and gate outcomes (owner: `test-notes.md`)

- **114 test cases:** UI 14, INP 5, GP 22, DAT 3, TUT 4, SAV 6, PRG 4, PLT 4, ERR 1, ANI 8, AUD 11, A11Y 16, ANL 6, ETH 3, PRF 6, BLD 1; plus 12-case P0 smoke list. Playtest protocol: Round 1 prototype (5 players, P1 greybox + story card; ≥ 4/5 goal comprehension, ≥ 4/5 package-story comprehension, ≥ 4/5 want more, median enjoyment ≥ 4, fairness ≥ 4, deadline comfort, no crashes/P0) and Round 2 vertical slice (5–8 players, Chapter 1 + Ch2 first rooms, 2 accessibility/low-skill testers). Device matrix: low/mid/high Android, iPhone, Windows desktop.
- **Gate 4 outcome: `HOLD — awaiting prototype test results`** (OQ-012; no build/participant data exists; DEC-014).
- **Gate 6 outcome: `HOLD — verification pending`** — design-stage ethics PASS, traceability PASS, manifest PASS, asset-engine PASS; build tests, playtests, policy re-verify, trademark check and legal sign-off pending (DEC-015).

---

## 15. Release, legal and production (owner: `release-legal.md`)

- **Policy register `POL-001`..`POL-010`** (checked 2026-12-21, URLs HTTP 200): Google Play policies & target API & data safety & listing assets `POL-001/002/005/007`; Apple review guidelines & privacy details & product page `POL-003/006/008`; IARC `POL-004`; ESRB `POL-009`; PEGI `POL-010`. Conservative values recorded; next review 2027-03-21 / submission day.
- **MVP scope:** 24 rooms, 46 packages, 18 screens, 126 ANMs, 61 SFX/77 files, 14 MUS, 7 HAP, 155 assets, English, premium, Android/iOS + desktop. **Cut list order:** drop haptics → drop desktop → reduce vignettes 8→4 → merge cut LVL-04-02 → drop held-mail ambience from regular rooms → fold LVL-04-05 (never cut package stories/Archive, deadline+planning-pause pair, ending, accessibility, consent). **Out of MVP:** VO, extra languages, daily puzzle, endless, achievements, cloud save, photo mode, web builds, ads/IAP/live ops.
- **Post-launch backlog (unscheduled):** Update 1 "Special Deliveries" (3 bonus rooms + 2 story cards, free), Update 2 "Many Voices" (localisation + a11y fixes), Update 3 "Night Shift" (bonus chapter). Go/no-go rules in `release-legal.md` §2.4.
- **Roles:** designer/product owner, Unity developer, artist/UI, audio designer (contract), QA/playtest lead, producer/business owner, legal/privacy reviewer. **Milestones (`ASM`):** M0 prototype 2 days + playtest 3–5 days · M1 sign-off 1 day · M2 vertical slice 2 weeks · M3 content production 6 weeks · M4 beta + Round 2 2 weeks · M5 soft launch (closed test 20–50 testers) 2–4 weeks · M6 launch 1 week prep · M7 post-launch 90 days → **12–16 weeks** + soft launch. **Budget assumptions** in `release-legal.md` §2.9.
- **Store assets/copy:** icon `AST-UI-001`, feature graphic `AST-STORE-001`, key art `AST-STORE-002`, poster `AST-STORE-003`, press logo `AST-STORE-004`, screenshots `AST-STORE-011..016` captured from release build; short/long description, bullets, keywords, category, differentiation, trademark note (RSK-014 / DEC-016 vs sibling `conveyor-chaos`), 6 truthful screenshot captions, 18 s preview video storyboard.
- **Soft launch:** closed testing / staged rollout 2–4 weeks; gates Proceed / Tune / Fix / Stop; 90-day plan with rollback/kill switches.
- **Privacy & legal:** data inventory (install_id, session_id, usage events, consent state, local save, error codes; nothing else); privacy policy outline; consent flow; regional laws flagged for legal review (GDPR/CCPA/COPPA); children's data (13+, no PII, no ads, no purchases, no UGC); ad/IAP disclosures N/A; **licence register `LIC-001`..`LIC-014`** (fonts Sora + Inter OFL 1.1; Unity packages; org pipeline; original art/audio); IP clearance steps (trademark search pending, similarity review incl. `conveyor-chaos`, ownership assignments); incident process.

---

## 16. Reuse and asset engine (owners: `reuse-register.csv`, `asset-engine.md`)

- **Gate 2 reuse (19 rows):** `ORG-PIPE-01` unity-publishing-pipeline → `CONFIGURE` (build/release tooling later); `ORG-SKILLS-01` → `REUSE` (reference knowledge only); `ORG-SIBLING-01` → `REUSE (reference only)` (sibling game repos are design-doc repos only); `GAME-*` systems (16) and `ASSETS-01` → `NEW` with reuse-failure rationale; no reusable library component exists; no component claimed without evidence.
- **`asset-engine.md`:** 262 generated outputs — 155 visual output files, 16 framed character sheets, 77 SFX variant rows, 14 music rows — plus source-only tables (2 fonts, 6 captured screenshots, 110 procedural animation implementation rows). Every prompt standalone with style adjectives, 2.5D look rules, palette hexes, composition, dimensions/format, negative prompt and acceptance check. **Coverage audit: PASS — zero missing prompts; 0 `TEMP-ASSET` remaining.**

---

## 17. Registers snapshot

### 17.1 Requirements (`registers/requirements.md`, 27)
`REQ-001` deterministic tick simulation · `REQ-002` direction control (belts/diverters/lifts/turntables) · `REQ-003` jam & broken repair via Rollo · `REQ-004` deadlines/priority & gentle retry · `REQ-005` multi-package routing & misdelivery · `REQ-006` mechanical interaction (switches, elevators, rotating platforms, sorting machines) · `REQ-007` special packages trigger world interactions · `REQ-008` explicit win/fail, gentle free Retry · `REQ-009` 4 chapters sequential unlock · `REQ-010` every room story/package role · `REQ-011` Central AI reroute events + Ch4 reveal · `REQ-012` teach before test · `REQ-013` free truthful hints/assist · `REQ-014` Delivery Archive & Rollo's Notes · `REQ-015` story beats + ending · `REQ-016` colour never sole signal (tag shapes + ★) · `REQ-017` photosensitivity + reduced motion · `REQ-018` sound-off complete + captions · `REQ-019` pause/plan freeze timers; readable timers · `REQ-020` save/resume/corruption fallback · `REQ-021` performance budgets · `REQ-022` no ads/IAP/purchase prompts · `REQ-023` consent-gated PII-free analytics · `REQ-024` every room validated + solvable + samples match · `REQ-025` special/damaged deterministic & authored · `REQ-026` Priority ★ single-package rule · `REQ-027` bounded kind assist on retry. All P0 except REQ-011/013/014/027 (P1). All **Confirmed** at design.

### 17.2 Assumptions (`registers/assumptions.md`, 16, all Confirmed by user 2026-12-21 — DEC-017)
ASM-001 Standard preset · ASM-002 mobile landscape + desktop · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4×6 = 24 rooms · ASM-006 session 10–20 min · ASM-007 deterministic-tick rooms with authored deadlines + pause + instant free retry · ASM-008 fixed 250 ms tick grid simulation, rooms 1–3 screens · ASM-009 colour + shape/symbol/name coding, ≤ 4 concurrent packages · ASM-010 hybrid control (tap belts/mechanisms + Rollo repair/walkway) · ASM-011 single authored ending + epilogue · ASM-012 no voice-over, robot chirps + text · ASM-013 English-only launch · ASM-014 small team 12–16 weeks · ASM-015 hybrid 3D-on-2D stage · ASM-016 personality narrative only, no economy.

### 17.3 Decisions (`registers/decision-log.md`, 17)
DEC-001 Standard preset · DEC-002 output root `C:\Work\conveyor-jam\.docs\gameplan\` · DEC-003 repo created `WaterWheelSite/conveyor-jam` (no existing repo; `conveyor-chaos` is a different game) · DEC-004 title/slug · DEC-005 classification axes incl. simulation active · DEC-006 conveyor tick simulation model · DEC-007 deadline/fail model + margins · DEC-008 no score/stars/currency/undo; hints & assists · DEC-009 consent-gated 30-event analytics · DEC-010 art budgets (155 assets, 126 ANM, 61 SFX/77 files, 14 MUS, 7 HAP) · DEC-011 fonts Sora + Inter OFL · DEC-012 English only, no VO · DEC-013 Gate 2 reuse outcome · DEC-014 Gate 4 `HOLD` · DEC-015 Gate 6 `HOLD` · DEC-016 naming vs sibling `conveyor-chaos` + pre-submission search · DEC-017 user confirmed all assumed defaults ("Keep defaults"; resolves OQ-001..011, closes RSK-015).

### 17.4 Open questions (`registers/open-questions.md`, 12: `OQ-001`..`OQ-011` resolved by DEC-017; `OQ-012` open)
OQ-001 platform targets/orientation/min device · OQ-002 business model · OQ-003 preset confirmation · OQ-004 control model · OQ-005 Chapter 4 ending structure · OQ-006 content size/production constraints · OQ-007 art approach · OQ-008 target age band · OQ-009 launch languages/VO · OQ-010 timer/fail model · OQ-011 existing cast/story canon · **OQ-012 prototype test results (Gate 4 HOLD)**.

### 17.5 Risks (`registers/risk-register.md`, 15: 14 open with mitigations active, `RSK-015` closed by DEC-017)
RSK-001 deadlines + simultaneous packages chaotic (Med/High) · RSK-002 timer vs calm/accessibility (Med/High) · RSK-003 multi-package readability (Med/High) · RSK-004 story interrupt / anonymous deliveries (Med/High) · RSK-005 special-package scope (High/Med) · RSK-006 tick simulation edge cases (Med/High) · RSK-007 conveyor/VFX perf (Med/Med) · RSK-008 accessibility timers/flashes/colours/alarms (High/High) · RSK-009 Central AI/reveal tone (Med/Med) · RSK-010 touch precision (Med/Med) · RSK-011 deadline tuning (Med/Med) · RSK-012 save/progress bugs (Low/High) · RSK-013 licence/IP (Low/High) · RSK-014 naming confusion with conveyor-chaos (Med/Low) · RSK-015 wrong platform/business assumption (Low/Med).

### 17.6 Policy (`registers/policy-register.md`, 10)
POL-001 GP policies · POL-002 GP target API · POL-003 Apple review guidelines · POL-004 IARC age rating · POL-005 GP data safety · POL-006 Apple app privacy details · POL-007 GP store listing · POL-008 Apple product page assets · POL-009 ESRB · POL-010 PEGI — all checked 2026-12-21, next review 2027-03-21 / submission day.

### 17.7 Other registers
Ethics audit: 34 rows `ETH-001`..`ETH-034`, all PASS (design), 0 open FIX. Analytics: 30 events `ANL-001`..`ANL-030`. Rewards: 20 `DM-001`..`DM-020`. IDs: `registers/id-registry.md` (all families and counts). Traceability: `registers/traceability.csv` (166 rows).

---

## 18. Traceability

`registers/traceability.csv` — 166 rows linking requirement → design section → system → component → asset/data → test (`Standard`: core requirements + entity families): 27 requirement rows; 18 screens; 24 rooms; 20 reward rows; 30 analytics events; 10 policy rows; 4 story-chapter groups; 4 package-story groups; 9 animation groups; 6 SFX groups + MUS + HAP; 8 asset groups; 3 ethics groups; 1 tutorial-prompt group. All `Specified`; **status `Tested` is never claimed** — verification is `HOLD` until tests run on a build.

---

## 19. Deliverable manifest summary (owner: `deliverable-manifest.md`)

| Status | Deliverables |
|---|---|
| Written | DEL-001 `GAME-DESIGN.md` · DEL-002 `PROGRESS.md` · DEL-003 `profile.md` · DEL-004 `module-activation.md` · DEL-005 `reuse-register.csv` · DEL-006 `mechanics.md` · DEL-007 `reward-map.md` · DEL-008 `ethics-audit.md` · DEL-009 `test-notes.md` · DEL-010 `screens-and-ui.md` · DEL-011 `levels.md` · DEL-012 `narrative.md` · DEL-014 `simulation.md` · DEL-016 `art-assets.md` · DEL-017 `animation-audio.md` · DEL-020 `technical-plan.md` · DEL-021 `accessibility-localization.md` · DEL-022 `analytics-privacy.md` · DEL-023 `release-legal.md` · DEL-024 `asset-engine.md` · DEL-025 `registers/*` incl. `traceability.csv` · DEL-026 `deliverable-manifest.md` · DEL-027 `data/rooms/LVL-01-01.json`, `LVL-04-06.json` |
| N/A — reason | DEL-013 `economy.md` (no currency/economy; personality is narrative only) · DEL-015 `ai-procedural.md` (handcrafted rooms; Central AI authored as scripted schedules in simulation) · DEL-018 `monetization.md` (premium one-off, ASM-003) · DEL-019 `retention.md` (no daily loop) |
| Planned (verification, not files) | Prototype build + Round 1/2 playtests; release build; trademark search; legal sign-off; store submissions |

---

## 20. Final self-check

### 20.1 Gate status

| Gate | Status | Evidence |
|---|---|---|
| 1 Understand | PASS | §2; `profile.md`; 23/23 modules routed (19 ACTIVE / 4 N/A) |
| 2 Reuse audit | PASS | `reuse-register.csv` 19 rows; every decision one of REUSE/CONFIGURE/NEW with evidence; every NEW has reuse-failure rationale |
| 3 Design | PASS (design) | All 19 active modules specified (incl. `simulation.md`); acceptance checklists in each section; ethics 0 open FIX; no decision violates ethics |
| 4 Prototype | **HOLD — awaiting prototype test results** | No build/test; OQ-012; protocol and thresholds ready in `test-notes.md` §5 |
| 5 Production plan & traceability | PASS (design) | Vertical-slice/production plan in `release-legal.md` §2 / `technical-plan.md` §7 / `test-notes.md`; `traceability.csv` 166 rows; all IDs resolve (id-registry) |
| 6 Release | **HOLD — verification pending** | `test-notes.md` §6: tests, playtests, policy re-verify, trademark, legal sign-off pending |

### 20.2 "Done when" checklist (SKILL)

- [x] Output root defaulted to the new repo's `.docs/gameplan/` (`C:\Work\conveyor-jam\.docs\gameplan\`) and recorded in `PROGRESS.md`.
- [x] Gates processed in at most three checkpoints (Profile → Design → result/handoff) with honest `HOLD` outcomes and verification lists.
- [x] Checkpoint 1 and Checkpoint 2 reached; final handoff summary included in Checkpoint 3 report; nothing fabricated as PASS.
- [x] Every Deliverable Manifest item is `Written` or `N/A — reason`.
- [x] Every linked skill file exists; every active module has its file; rules/numbers stated once and referenced elsewhere.
- [x] All registers are current; traceability meets Standard level; Ethics Audit has no open FIX (design-stage PASS; build re-audit pending).
- [x] `GAME-DESIGN.md` is the complete current master document; `asset-engine.md` exists with coverage audit `PASS — zero missing prompts`.
- [x] Final handoff lists open `ASM`, `POL`, `OQ`, `DEC`, `RSK` counts with owners and next actions.

### 20.3 Open items summary

- **ASM 16 confirmed by user 2026-12-21** (DEC-017; measured starting values still validated in Gate 4 playtest). **OQ: 11 resolved (OQ-001..011, DEC-017), 1 open (OQ-012 prototype test results; owner user/team)**. **POL 10 checked** (re-verify on submission day; owner producer/legal reviewer). **DEC 17 recorded** (owners as logged). **RSK: 14 open with mitigations active, 1 closed (RSK-015)**.
- **Next actions:** (1) design baseline signed off (done — DEC-017); (2) build the 2-day greybox prototype and run Round 1 (5 players) → Gate 4 outcome (OQ-012); (3) implement M2 vertical slice; (4) content production with room validation; (5) build QA suite, Round 2, ethics re-audit on build, policy re-verify, trademark search, legal sign-off; (6) store assets/screenshots and submission.

**Checkpoint 2 (Design complete) and Checkpoint 3 assessment (result/handoff) delivered. No further "continue" is required unless the user asks for changes.**
