# Mechanics and Interaction — Conveyor Jam — The Last Delivery

Owner module: `modules/mechanics-and-interaction.md`. The **authoritative conveyor system model** (tick order, cell rule table, state schema, solver contract) is owned by `simulation.md`; this file owns player verbs, controls, objects, win/fail/retry, tutorial, hints and the mechanic list. Feedback timings and colour/pitch escalation are owned by `references/game-feel-and-reward.md`; measurable accessibility rules by `accessibility-localization.md`; per-room content by `levels.md`.

Conventions: every number below is `ASM` unless it is a hard rule from an owning file. Evidence labels per `SKILL.md`.

## 1. Core loop and play layers

**Core loop statement:** *Intention* — "That medicine has to reach the hospital before its backup power runs out." → *Action* — flip a belt, turn a diverter, raise a lift, cycle a turntable or sorter, flip a switch, tap a jam to send Rollo, mark a package Priority ★. → *System response* — the deterministic tick simulation advances: packages move one cell per tick along the network, queues form, mechanisms act, deadlines count down. → *Feedback* — belt arrows spin, packages glide and click into chutes, delivery chimes, story card, deadline meter ticks. → *Consequence* — a package is delivered (story + archive + world effect), a jam clears, a barrier opens, or a deadline runs out → gentle retry. → *Next decision* — the next package, the next route, the next room.

```
Read the network -> Plan routes & order -> Edit belts/mechanisms -> [Tick simulation step]
      ^                                                                  |
      |                                                                  v
  Next room / Retry <- Deliveries complete <- Story card + effects <- Deliveries & queues & deadline meters
```

### Play layers

| Layer | Time scale | Goal | Core action | Feedback / reward | Needs served | Psych rationale and evidence strength |
|---|---|---|---|---|---|---|
| Micro | 0.1–3 s | Tactile control of the network | Tap a belt/diverter/switch, mark ★, pause-plan | Instant flip click ≤100 ms, step-1 ring pulse, pitch G4 | Competence; calm focus | Direct manipulation + immediate feedback clarifies cause and effect (`player-experience-principles.md` §4; Heuristic) |
| Level / room | 2–5 min | Deliver every package correctly (and beat deadlines/reroutes) | Read, plan (incl. planning pause), edit, advance ticks, repair jams | Delivery chimes, package story card (DM-…), world effect, Room Complete payoff | Competence; curiosity; relatedness/care | Flow/sawtooth; insight-and-relief; peak-end closure (`game-feel-and-reward.md` §4; Heuristic) |
| Session | 10–20 min | 2–5 rooms + one package story beat, stop cleanly | Room loop repeated; chapter beat at boundaries | Room Complete summaries, Delivery Archive card, chapter milestone | Curiosity; relatedness | Zeigarnik/closure: each room closes; gentle chapter tease opens the next (Limited) |
| Daily | 1 day | **N/A — no daily loop** (Retention NOT APPLICABLE; premium story adventure) | — | — | — | No habit loop targeted; missing days costs nothing |
| Long-term | Weeks (full story ≈ 2–3 h) | Deliver the last packages and learn why they were never supposed to arrive | Master layered mechanics across 4 chapters; grow Rollo's personality through deliveries | Chapter milestones, Delivery Archive + Rollo entries, ending (DM-015/016) | Relatedness; autonomy; completion | Narrative transportation; self-determination (Limited/Heuristic) |

### Second-by-second loop (first room, 0–25 s)

| Time | Player | System |
|---|---|---|
| 0–2 s | Taps Continue → room card | Pre-room card `SCR-PLAY-01`: room title, one-line goal, packages preview |
| 2–6 s | Reads room: belt, package, destination chute, Rollo on the catwalk | Mote-analogue coach **Bolt** (Rollo's helper drone) prompt `TUT-001`: "Tap the belt to point it the right way." |
| 6–9 s | Taps belt | Belt flips E↔W, `ANM-OBJ-001` 180 ms, `SFX-OBJ-001` v1, glow step 1 (`DM-001`) |
| 9–13 s | Package glides cell by cell (1 cell per tick = 250 ms) | Belt arrows animate, package hop-bob, destination chute glows (`DM-004`) |
| 13–15 s | Package enters chute | Delivery pop + chime + package story card `STB-…` (`DM-010`), archive card recorded |
| 15–20 s | Taps Continue; room complete | Room Complete overlay (`DM-011`) → Next room |
| 20–25 s | Next room card loads | Next room card (≤ 0.8 s target) |

### Minute-by-minute loop

Room card (3 s, lists the packages and their destinations) → read network & deadlines (10–30 s) → plan + edit (10–40 s) → run ticks, react to queues/reroutes/glitches (15–90 s) → deliveries with story cards → Room Complete payoff (2.2 s) → next room. Average room ≈ 3 min (ASM-005).

### Session loop

Session start → Delivery Map shows next room → 2–5 rooms → chapter story beat when a chapter completes → Room Complete summary offers `Next room` or `Back to map` (clean stopping point) → save on every room completion, setting/consent change and app pause.

**Natural stopping point:** the Room Complete overlay (`SCR-PLAY-04`) and chapter-end story card (`SCR-PLAY-07`).

---

## 2. Controls

Input is mapped to intents (`GAME-INPUT-01`); touch is primary, mouse + keyboard equivalent, keyboard-only path exists on desktop. Focus navigation: `Tab`/`Shift+Tab` cycles interactive cells in reading order (left→right, top→bottom), `Enter`/`Space` activates, `Esc` backs out.

| Control ID | Action | Touch input | Mouse / keyboard equivalent | Tolerance (drag threshold, snap distance, hit-box px) | Feedback (animation, sound, haptic) | Edge case |
|---|---|---|---|---|---|---|
| `CTRL-01` | Select / focus an interactive cell or package | Tap the cell/package (hit box ≥ 96×96 px, expanded to nearest interactive within 24 px) | Click; Tab cycles, Enter operates | Tap slop 16 px; 24 px magnetic radius for small parts | Focus ring `ANM-UI-011`, `SFX-UI-011` tick; selection highlight on cell | Tapping empty space does nothing; two interactive cells never share a hit box (validator enforces ≥ 1 cell apart via grid) |
| `CTRL-02` | Toggle a Belt (E↔W) | Tap belt cell | Click / Enter on focused belt | 150 ms debounce per cell | `ANM-OBJ-001` 180 ms, `SFX-OBJ-001` v1–v3, `HAP-001` | Rapid double tap before 150 ms counts once; disallowed while STORY_CARD/PAUSED/COMPLETE |
| `CTRL-03` | Toggle a Diverter (STRAIGHT↔TURN) | Tap diverter cell | Click / Enter | 150 ms debounce | `ANM-OBJ-002` 180 ms, `SFX-OBJ-002` v1–v2 | Same as belt |
| `CTRL-04` | Toggle a Lift shaft (U↔D) | Tap any shaft cell | Click / Enter | 150 ms debounce | `ANM-OBJ-004` 220 ms, `SFX-OBJ-004` | Tapping any cell of a shaft toggles the whole shaft once |
| `CTRL-05` | Cycle a Turntable direction (E→S→W→N→E) | Tap turntable cell | Click / Enter | 150 ms debounce | `ANM-OBJ-005` 180 ms rotate 90°, `SFX-OBJ-005` | Four taps return to start; cycle direction fixed clockwise |
| `CTRL-06` | Cycle a Tag Sorting Machine's selected tag (among its allowed tags) | Tap sorter cell (or its tag badge) | Click / Enter | 150 ms debounce | `ANM-OBJ-006` 200 ms badge swap, `SFX-OBJ-006` | One allowed tag → tap is a gentle "already set" pulse, not an error |
| `CTRL-07` | Activate a Switch (toggle all linked targets) | Tap switch | Click / Enter | 150 ms debounce | `ANM-OBJ-007` 200 ms lever pull, `SFX-OBJ-007`, `HAP-002` | Switch is momentary (no state stored; two taps return targets to prior states) |
| `CTRL-08` | Dispatch Rollo to repair a Jam (2 ticks) or Broken Section (4 ticks) | Tap the jammed/broken cell | Click / Enter | Tap slop 16 px | Rollo walk `ANM-CHAR-002`, repair `ANM-CHAR-003`; `SFX-CHAR-001` steps, `SFX-OBJ-008` wrench at work | If Rollo is already walking/repairing → tap is ignored with a soft "busy" chime + Mote/Bolt bubble "Rollo is on another job"; unreachable site (validator rejects rooms with unreachable jams) |
| `CTRL-09` | Mark a package as Priority ★ (moves ★ to that package; tapping ★ again clears) | Tap package (on belt) or its HUD package card | Click / Enter | 150 ms debounce | `ANM-OBJ-009` ★ badge hop + gold ring `DM-003`, `SFX-OBJ-009` | Exactly one ★ at a time; ★ persists until moved/cleared/delivered; Express sorter reads ★ |
| `CTRL-10` | Planning pause toggle ("Plan") | Tap Plan HUD button | P or Space (when nothing focused? keep P) | 300 ms debounce | HUD banner "Planning — time paused" `ANM-UI-016`, `SFX-UI-007` | Toggle back to resume; while planning, edits are allowed and ticks/deadlines frozen; Plan is disabled during overlays |
| `CTRL-11` | Pause overlay | Tap Pause HUD button; Android back | Esc | 300 ms debounce | `SCR-SYS-01` opens `ANM-UI-003` 220 ms, `SFX-UI-005` | Android back in gameplay opens Pause; back on Pause resumes |
| `CTRL-12` | Skip / advance a story card or story beat | Tap Continue / Skip | Space / Enter | 300 ms debounce | Card closes `ANM-UI-004` 160 ms, `SFX-UI-006` | Skip appears after 0.5 s; cards are replayable in the Delivery Archive |
| `CTRL-13` | Pan camera / navigate menus / map / archive | Drag the room horizontally (or tap an edge arrow); navigate menus by tap | Arrow keys / A-D pan camera (when no cell focused); Tab/Enter menus; Esc back | Drag threshold 24 px | Camera pan `ANM-CAM-002`; button states `ANM-UI-010`–`017`, `SFX-UI-001` | Camera also auto-follows activity (Rollo dispatch, new delivery) unless the player has panned manually within the last 4 s; double-tap Next/Continue debounced 300 ms |

Touch reachability: primary HUD actions (Plan, Pause, hint/Bolt, Undo? no undo — see §7) sit in the lower third on phones in landscape; package cards and deadline meters sit top-left/top-right within thumb reach on tablets and are non-interactive except ★ tap on cards. (ASM)

---

## 3. Rules (summary; authoritative system model in `simulation.md`)

### 3.1 Board model

- A room is a grid of columns × **11 rows**; columns `W` between 16 and 40 cells (screen shows 20 columns at 1920 × 1080; rooms wider than 20 scroll horizontally). Cell size 96 × 96 px at reference (ASM-008).
- Columns `x` run left→right `0..W-1`; rows `y` run top→bottom `0..10`.
- **Tick:** fixed discrete tick = **250 ms (4 ticks/s)** (ASM-008). Logic advances by `Step(state, actions)` exactly once per tick; rendering interpolates package positions between ticks. Pausing/planning stops tick advancement and deadline countdown.
- **Cell symbols** (ASCII legend used in `levels.md`): `.` air · `#` solid structure · `=` catwalk/walkway (Rollo walks; packages unaffected) · `B` belt (toggleable E/W) · `<` `>` fixed belt (direction fixed by symbol) · `J` diverter junction · `L` lift shaft cell · `T` turntable (rotating platform) · `S` tag sorting machine · `E` express (priority) sorter · `D` destination chute · `X` barrier/shutter · `K` switch · `@` Rollo's start catwalk cell (grid marker only; Rollo is an entity) · `p` a package's spawn cell marker (packages come from data objects; symbol marks the source chute).
- **Tags (package/destination identity, colour never alone):** ● Food (warm orange `#FF9F43`) · ▲ Parts (sky blue `#4FB3FF`) · ✚ Medical (coral `#FF6B6B`) · ◆ Keepsake/Memory (violet `#B388FF`) · ⚙ Machine/Workshop (mint `#5CE1A6`) · ⚡ Energy (gold `#FFC857`). Each destination chute displays its tag shape + name; each package displays its tag shape + matching colour band; Priority ★ is an extra gold star marker on top of the tag (never a colour-only cue).

### 3.2 Rules the player experiences (full cell-state tables and step order in `simulation.md` §3–§5)

| Rule | Player-facing statement | Owner detail |
|---|---|---|
| Belt direction | A belt pushes any package on it one cell per tick in its arrow direction; tap to flip E↔W. Fixed belts `<`/`>` cannot be flipped. | `simulation.md` §3.1 |
| Diverter | In **STRAIGHT** state packages keep going horizontally through a divider junction; in **TURN** state they drop downward (S) into the cell below. Tap to toggle. | `simulation.md` §3.2 |
| Lift | Lift shafts carry packages one row per tick in the shaft's direction (U/D); tap any shaft cell to reverse the whole shaft. | `simulation.md` §3.3 |
| Turntable (rotating platform) | A 4-state platform: each tap rotates its output direction 90° clockwise (E→S→W→N). Packages on it leave in its current direction. | `simulation.md` §3.4 |
| Tag sorter | A sorting machine sends packages carrying its **selected tag** to its divert output (down or up as authored) and lets all other packages continue straight. Tap cycles through the room's allowed tags. | `simulation.md` §3.5 |
| Express sorter | Sends the single package marked **Priority ★** to its divert output; all other packages continue straight. The player chooses which package is ★. | `simulation.md` §3.6 |
| Destination chute | A chute accepts one tag. A package with the matching tag is **delivered**; a package with a non-matching tag is **misdelivered** (room fails → gentle retry). | `simulation.md` §3.7 |
| Queueing / collisions | Packages never share a cell and never pass through each other; a package waits on its cell if the next cell is occupied or cannot accept packages. Belts pointing into each other create a deadlock until you change something. | `simulation.md` §4 |
| Jam / broken section | A jammed or broken cell accepts no packages until Rollo repairs it (jam 2 ticks, broken 4 ticks, plus Rollo's walk time). Tap the site to dispatch Rollo. | `simulation.md` §5 |
| Switch & barrier | A barrier `X` is closed (blocks packages) or open (packages pass straight through). Tapping a switch toggles its linked targets (barriers, belts, diverters, shafts). | `simulation.md` §3.8 |
| Power group | Cells in a power group that is **off** are dead (accept no packages). Delivering a ⚡ power package (or a room script) turns its power group on. | `simulation.md` §3.9 |
| Special package | Delivering a Special Package triggers its authored effect: `open_barrier`, `power_group`, `glitch_stop`, or story (`lights`/`memory`) + story card + Delivery Archive entry. | `simulation.md` §6 |
| Damaged package | While a damaged package is in transit, the room's authored **glitch schedule** toggles listed cells at listed ticks (visible warning icon on affected cells; HUD "Glitch" chip). Delivering it stops the glitch. | `simulation.md` §6.2 |
| Central AI reroute | In rooms with `ai_events`, the network toggles listed cells at authored ticks (e.g., "Route change!"), deterministic and previewed by a countdown marker on each affected cell. | `simulation.md` §6.3 |
| Deadline / backup power | A time-sensitive package has a visible tick limit (`tick_limit`): it must be delivered by the end of that tick or the room fails ("backup power ran out"). The meter ticks down in ticks→seconds and is always visible. | `simulation.md` §3.10 |
| Priority ★ | The player marks exactly one undelivered package as ★; Express sorters and the HUD package order use it. | `simulation.md` §3.6 |
| Locked memory package | A story package that only resolves at its authored memory terminal (typically the room's final destination), triggering a memory beat and archive entry. | `simulation.md` §6.4 |

### 3.3 Win, fail and resolution

- **Win (room goal predicate):** every package listed in the room data is **delivered to its matching destination** and `failed = false`. When the last delivery resolves, the room enters a 600 ms delivery beat then `COMPLETE` (Room Complete overlay). There is no exit gate; the room completes on the final delivery.
- **Lose condition:** **misdelivery** (a package enters a non-matching destination chute) **or** a **deadline expiry** (a deadline's package has not been delivered by `tick_limit`). Fail overlay shows the reason in plain words; **Retry** (primary) restarts the room at tick 0 (≤ 1 s target, budget 0.5 s). No lives, no currency, no penalty, no ads, no purchase prompt (REQ-008).
- **No other failure states:** there are no health, physics, falling or time-out states outside authored deadlines; a package waiting forever on a dead-end belt is not a fail — it simply never arrives until the route is changed or Retry is used.
- **Partial success / score / stars:** `N/A — completion is binary; no stars, score or currency (DM rewards are feedback/story only)`.
- **Combos / chains:** no score multiplier. Feedback escalation happens only through the colour-combo ladder in `reward-map.md` (steps 1–5) and resets when the chain ends.
- **Simultaneous resolution order:** deliveries and effects resolve in package-ID order after all moves of a tick; deadlines are checked at the end of the tick. Full order in `simulation.md` §4.
- **Limits:** no moves limit, no time limit besides authored deadlines, no lives. Concurrent packages per room ≤ 4 (ASM-009).

### 3.4 State model and transitions

Room states: `LOADING`, `BRIEFING` (pre-room card), `ACTIVE` (ticks running), `PLAN_PAUSED` (ticks frozen, editing allowed), `PAUSED` (pause overlay), `STORY_CARD` (story/story-package card auto-pauses ticks), `FAILED`, `COMPLETE`, `ERROR`.

| SYS ID | From | Event / condition | To | Side effects |
|---|---|---|---|---|
| `SYS-001` | LOADING | Room data validated, scene ready (≤ 0.8 s target) | BRIEFING | Pre-room card `SCR-PLAY-01`; `ANL-007 room_start` fires on Begin |
| `SYS-002` | BRIEFING | Begin tapped | ACTIVE | `ANL-007`; tick 0; tutorial prompts eligible; save "room entered" |
| `SYS-003` | ACTIVE / PLAN_PAUSED | Pause tapped, Esc, Android back, background | PAUSED | `SCR-SYS-01`; ticks frozen; music duck 6 dB; state serialized |
| `SYS-003r` | PAUSED | Resume / foreground | previous state | Ticks resume from exact tick; input enabled after 150 ms guard |
| `SYS-004` | ACTIVE | Plan toggle on (CTRL-10) | PLAN_PAUSED | Ticks and deadline meters frozen; editing allowed; banner `ANM-UI-016`; `ANL-013 plan_paused` |
| `SYS-005` | PLAN_PAUSED | Plan toggle off / Resume plan | ACTIVE | Ticks continue from same tick; banner out |
| `SYS-006` | ACTIVE | A package with a story beat is delivered (or chapter/room beat triggers) | STORY_CARD | Ticks auto-paused; `SCR-PLAY-03` card; archive entry recorded on dismiss (`ANL-014`) |
| `SYS-007` | STORY_CARD | Continue/Skip tapped | ACTIVE | Ticks resume from exact tick; `ANL-025 story_completed` / `ANL-024 story_skipped` |
| `SYS-008` | ACTIVE | Misdelivery resolved or deadline expired at end of tick | FAILED | Ticks stop; fail overlay `SCR-PLAY-05` with reason; `ANL-009 room_fail {reason}` |
| `SYS-009` | FAILED | Retry tapped → resets to tick 0; Back to map → map | ACTIVE (reset) / map | Retry: `SYS-011` reset semantics, `ANL-010 room_retry`; Back: `ANL-012 room_quit` |
| `SYS-010` | ACTIVE | All packages delivered, `failed=false`, final delivery beat done (600 ms) | COMPLETE | Save written atomically; `ANL-008 room_complete`; `SCR-PLAY-04` summary |
| `SYS-011` | ACTIVE / PLAN_PAUSED / PAUSED / FAILED | Restart / Reset tapped or Retry | ACTIVE (tick 0, initial state) | Full state reset to room initial state; no data lost; `ANL-011 restart_used` (or `ANL-010` for Retry) |
| `SYS-012` | LOADING | Room invalid or scene load fails | ERROR | Friendly dialog `SCR-SYS-05` Retry / Back; `ANL-020 error_logged` |
| `SYS-013` | Any except LOADING/ERROR | App backgrounded / focus loss | PAUSED (or stays) | Immediate atomic save; audio duck/mute; ticks freeze; restore on resume (`SYS-003r`) |
| `SYS-014` | COMPLETE | Next Room / Back to map | BRIEFING (next) / map | Unlock applied; chapter card if last room of chapter |

### 3.5 Edge cases

| Edge case | Rule |
|---|---|
| Package waits on dead-end belt forever | Not a fail; HUD package card pulses "waiting"; player can edit route or use Plan/Pause/Retry; hints point to the blocking cell (`simulation.md` §4.4) |
| Two belts point into each other (deadlock) | Packages wait; deterministic; solved by editing a belt/diverter/switch or Retry |
| Package on a cell when a mechanism changes state | Belts force their current direction next tick; diverter uses the package's stored travel direction; lift/turntable use their current state; barrier closed while a package is inside — impassable, barriers normally only open by effects; validator forbids barrier toggling onto occupied cells in authored scripts |
| Two packages want the same cell in one tick | Neither moves (both blocked); resolved next tick after one moves away |
| Delivery of package A opens a barrier / powers a group that package B needs | Effects apply after all moves of tick t; B can enter at tick t+1 (deterministic) |
| Deadline expiry on the same tick as delivery | Delivery resolves first (step 6); if the package is delivered on tick == tick_limit it counts as on time; deadline check runs after deliveries |
| Misdelivery on the same tick as another package's delivery | Both resolve in package-ID order; `failed` set → room FAILED at end of tick; deliveries on that tick still recorded to the archive? No — failed rooms do not record deliveries (`ANL-008` not fired); archive entries are only recorded on room complete |
| Rapid taps on cells | Debounced 150 ms; edits between ticks apply to the boundary before the next tick |
| Tap during STORY_CARD/PAUSED/PLAN? | Edits ignored in STORY_CARD/PAUSED/COMPLETE; allowed in PLAN_PAUSED and ACTIVE |
| Spawn cell occupied at spawn tick | Validator rejects room (solver ensures spawn cells are free) |
| Glitch schedule targets a cell the player also toggles | Both apply in tick order: glitch toggle at its scheduled tick after player edits; deterministic |
| App killed mid-room | Completed rooms and archive persist; unfinished room restarts from its initial state |
| Storage full / save fails | Backup kept; non-blocking dialog; game continues in memory; `ANL-021` |
| Long text / 150 % text | HUD package cards and story cards reflow; goal lines ≤ 40 chars (ASM) |

### 3.6 Restart and quit

- Restart / Retry never loses progress and has no confirmation.
- Pause → `Quit to map` saves completed rooms; unfinished room restarts from its initial state next time. Pause menu shows "Progress is saved at every solved room."
- Android back on Delivery Map prompts exit with a friendly confirm (`SCR-SYS-05`); desktop window close saves and exits.

---

## 4. Objects, mechanisms, packages

Non-physics game: **Physics values `N/A — grid tick rules; no rigidbodies`**. Behaviour is owned by `simulation.md`; object list and Psych Rationale below.

| Object ID | Name | Category | First level | Behaviour and states | Counter-play | Earning / use / limit | Psych rationale | Animation / sound IDs |
|---|---|---|---|---|---|---|---|---|
| `OBJ-001` | Belt (toggleable) | Network element | LVL-01-01 | 2 states E / W; pushes packages 1 cell/tick in state direction; tap toggles | Player toggles; fixed belts `<`/`>` cannot flip | Unlimited toggles | Mastery of a simple rule (Research: self-determination) | `ANM-OBJ-001`, `SFX-OBJ-001` v1–v3 |
| `OBJ-002` | Fixed Belt | Network element | LVL-01-01 | Fixed direction `<` or `>` set in room data; cannot toggle | Plan around it | Fixed | Reading constraints (Heuristic) | `ANM-OBJ-001` (static arrow, no flip), `SFX-OBJ-001` on tap (soft "fixed" ping) |
| `OBJ-003` | Diverter Junction | Network element | LVL-01-04 | 2 states STRAIGHT / TURN (drops down); handles horizontal arrivals | Toggle | Unlimited | Insight via choosing a turn (Heuristic) | `ANM-OBJ-002`, `SFX-OBJ-002` |
| `OBJ-004` | Lift Shaft | Network element | LVL-02-01 | Contiguous `L` cells share a 2-state direction U / D; moves packages 1 row/tick | Toggle any shaft cell | Unlimited | Vertical spatial reasoning (Heuristic) | `ANM-OBJ-004`, `SFX-OBJ-004` |
| `OBJ-005` | Turntable (Rotating Platform) | Mechanism | LVL-03-01 | 4 states E→S→W→N cycling clockwise per tap; outputs packages in state direction | Cycle | Unlimited | Tactile ownership, rotation reasoning (Heuristic) | `ANM-OBJ-005`, `SFX-OBJ-005` |
| `OBJ-006` | Tag Sorting Machine | Mechanism | LVL-03-02 | Selected tag from allowed tags (≤ 3); packages with that tag exit via authored divert direction (S or N), others straight | Cycle selected tag | Unlimited | Layered rule mastery (Heuristic) | `ANM-OBJ-006`, `SFX-OBJ-006` |
| `OBJ-007` | Express (Priority) Sorter | Mechanism | LVL-02-05 | Diverts the package marked ★ to its authored divert output; others straight | Choose ★ package (`CTRL-09`) | Unlimited | Agency: "who goes first" (Heuristic) | `ANM-OBJ-006`, `SFX-OBJ-006` |
| `OBJ-008` | Destination Chute | Target | LVL-01-01 | Accepts one tag; matching → delivered; non-matching → misdelivered (fail). Displays tag shape + name | Route matching package | 1–4 per room | Clear goal; care for recipient (Heuristic) | `ANM-OBJ-010` accept / `ANM-OBJ-011` reject, `SFX-OBJ-010/011` |
| `OBJ-009` | Barrier / Shutter | Obstacle / route gate | LVL-02-03 | Closed: blocks packages like `#`; Open: transit cell passing packages straight through in their travel direction | Open via switch/special delivery/power | Fixed per room | Discovery, "aha" (Heuristic) | `ANM-OBJ-012` open, `ANM-OBJ-013` close, `SFX-OBJ-012/013` |
| `OBJ-010` | Switch | Mechanism | LVL-02-06 | Momentary lever; tapping toggles all linked targets (belts, diverters, shafts, barriers) | Tap switch | 1 action per tap | Causal chaining (Heuristic) | `ANM-OBJ-007`, `SFX-OBJ-007`, `HAP-002` |
| `OBJ-011` | Jam | Obstacle | LVL-01-02 | Blocks its cell; repair: Rollo dispatch + 2 ticks work | Tap site to dispatch Rollo | Fixed per room | Relief when cleared; cause-effect (Heuristic) | `ANM-OBJ-015` clear, `ANM-CHAR-003` repairing; `SFX-OBJ-008` (at work), `SFX-OBJ-009` (done) |
| `OBJ-012` | Broken Section | Obstacle | LVL-01-06 | Blocks its cell; repair: Rollo dispatch + 4 ticks work | Same | Fixed per room | Planning around repair time (Heuristic) | `ANM-OBJ-016` settle, `ANM-CHAR-003`; `SFX-OBJ-008`, `SFX-OBJ-009` |
| `OBJ-013` | Package — Standard | Moving entity | LVL-01-01 | Tag, spawn cell, spawn tick; follows network rules; delivered/misdelivered at destinations | Route it | ≤ 4 concurrent per room | Competence, clarity | `ANM-OBJ-017` glide, `ANM-OBJ-019` delivered pop, `SFX-OBJ-010` |
| `OBJ-014` | Package — Special | Moving entity + effect | LVL-02-03 | Carries authored on-deliver effect (`open_barrier`, `power_group`, `glitch_stop`, story `lights`/`memory`) + story card + archive entry | Deliver to trigger effect | ≤ 1–2 per room | Curiosity, relatedness, world change (Limited) | `ANM-OBJ-019`, `ANM-VFX-012`, `SFX-OBJ-015`, `MUS-011` |
| `OBJ-015` | Priority ★ flag | Package flag | LVL-02-05 | At most one undelivered package marked ★; read by Express sorter and HUD order | Tap package/card to move ★ | Unlimited moves | Agency and prioritisation (Heuristic) | `ANM-OBJ-009`, `SFX-OBJ-018`, `DM-003` |
| `OBJ-016` | Package — Damaged | Moving entity + glitch | LVL-03-03 | While in transit, the room's authored glitch schedule toggles listed cells at listed ticks; delivering it stops the glitch | Deliver it to stop glitches; plan around toggles | 1 per room | Controlled unpredictability made readable (Heuristic) | `ANM-OBJ-017` glide, `ANM-OBJ-021` glitch twitch, `ANM-VFX-009` screen pulse, `SFX-OBJ-014` |
| `OBJ-017` | Package — Locked Memory | Story package | LVL-04-03 | Tag ◆; resolves at its authored memory terminal (final destination) triggering a memory beat and archive entry | Deliver at the terminal | 1 per story room | Wonder, relatedness (Limited) | `ANM-VFX-011` memory wash, `MUS-011`, `SFX-OBJ-015` |
| `OBJ-018` | Source Chute / Spawner | Scenery / data marker | LVL-01-01 | Marks where a package spawns at its `spawn_tick`; validator ensures free cell | — | Fixed | Clarity of origin (Heuristic) | `ANM-OBJ-018` spawn puff, `SFX-OBJ-019` |
| `OBJ-019` | Deadline Meter | HUD system | LVL-01-06 | Visible countdown in ticks→seconds for a time-sensitive package; shape-coded (clock icon + bar + number); pauses with simulation | Prioritise route/★ | Authored per room | Tension & relief, fairness (Heuristic) | `ANM-UI-017` meter pulse at ≤ 25 %, `SFX-VFX-011` warning tick |
| `OBJ-020` | Catwalk | Walkway | LVL-01-01 | `=` cells Rollo walks on; packages unaffected | — | Fixed | Spatial grounding (Heuristic) | static tile |
| `OBJ-021` | Rollo | Player character | LVL-01-01 | Walks catwalks (1 cell/tick) to dispatched repair sites; repairs per kind; never blocks packages | Player dispatches | One job at a time | Identification with the keeper-of-deliveries (Limited) | `ANM-CHAR-001`–`008`; `SFX-CHAR-001`–`004`, `010`, `011` |
| `OBJ-022` | Power Group | Circuit | LVL-03-04 | Cell group on/off; off cells are dead (accept no packages); turned on by ⚡ special delivery or script | Deliver power package | 1–2 groups per room | Insight via enabling a system (Heuristic) | `ANM-OBJ-020` power-on, `SFX-OBJ-016` |
| `OBJ-023` | Central-AI Reroute Event | Authored event | LVL-03-06 | At authored ticks, toggles listed cells; countdown marker on affected cells before firing | Plan around/after event; use switches | Fixed by room data | "The network is alive and hiding something" (Heuristic) | `ANM-OBJ-022` reroute flash (no strobe), `SFX-OBJ-017`, `SFX-OBJ-021` (telegraph) |
| `OBJ-024` | Bolt (helper drone) | Guide / hint UI | LVL-01-01 | Small floating maintenance drone companion; delivers hint/assist UI; never blocks | Tap hint button | Always present | Relatedness, gentle guidance without shame (Limited) | `ANM-CHAR-011`–`015`; `SFX-CHAR-006`–`008` |

**Power-ups / collectibles:** `N/A — none in the game; no currency or inventory`. **Delivery Archive entries** are story collectibles recorded on room completion (package story cards `PKG`, Rollo entries).

---

## 5. Physics and determinism

**Physics: `N/A — not a physics game`.** No Unity rigidbodies; movement is grid/tick based. All determinism rules, the tick loop and the `Step(state, actions)` contract are owned by **`simulation.md` §4–§5**; the 100-run two-device repeatability proof and solver replay are `TC-GP-001`, `TC-PRF-003`, `TC-GP-016`.

---

## 6. Tutorial and onboarding

First launch: `SCR-PLAY-01` room card → contextual coach prompts delivered by Bolt (`SCR-TUT-01`) driven by room ID and state. Rules: teach one idea in a safe room before testing it; prompts are text + pointer overlays; every prompt has sound-off, reduced-motion and 150 % text variants; tutorial can be skipped from any prompt ("Skip tips") and replayed from `SCR-SYS-06 How to Play` / Settings; a returning player with `tutorial_complete = true` sees no tutorial prompts unless replaying.

| Room | One idea taught | Prompt copy (max 2 short lines; keys `tut.<room>.<n>`) | Trigger | Exit condition |
|---|---|---|---|---|
| LVL-01-01 | Tap a belt to point it the right way; match the package tag to the chute | `TUT-001`: "Tap the belt to flip its arrows." / `TUT-002`: "Match the tag shape to the right chute." | Room active, 1.5 s delay | First package delivered |
| LVL-01-02 | Jams stop belts; tap the jam to send Rollo | `TUT-003`: "A jam blocks the belt. Tap it — Rollo will clear it." | Room active, 2 s | Jam repaired and package delivered |
| LVL-01-03 | Packages wait behind each other and never share a cell | `TUT-004`: "Packages queue up. Give them room and timing." | Two packages within 3 cells, or 10 s idle | Both packages delivered |
| LVL-01-04 | Diverters turn packages down when set to TURN | `TUT-005`: "Tap the diverter: TURN drops packages to the belt below." | Room active, 2 s | Goal met |
| LVL-01-05 | Relief — plan ahead, nothing rushes you | `TUT-006`: "Take your time. Press Plan to pause the belts while you think." | Room active | Goal met |
| LVL-01-06 | Deadlines: the meter counts down; broken sections take Rollo longer | `TUT-007`: "That meter is the backup power. Deliver before it empties." / `TUT-008`: "Broken sections take Rollo a little longer. Dispatch him early." | Room active | Goal met |
| LVL-02-01 | Lifts carry packages up or down; tap to reverse the shaft | `TUT-009`: "Tap a lift shaft to send packages up or down." | Room active, 2 s | Goal met |
| LVL-02-02 | Rollo repairs jams along catwalks; he can only do one job at a time | `TUT-010`: "Rollo walks the catwalks. Send him to the nearest job first." | First jam tapped | Goal met |
| LVL-02-03 | Special packages change the world when delivered | `TUT-011`: "Some packages do more than arrive. Deliver it and see." | Room active, 2 s | Special delivery |
| LVL-02-04 | Relief — check the package cards for who is waiting | `TUT-012`: "Every package card tells you who is waiting for it." | Room active | Goal met |

Wrong input receives a gentle nudge (`ANM-TUT-005`, `SFX-TUT-002` soft) and never punishment. No hidden timer in teaching rooms.

---

## 7. Hints, assists and retry

- **Hint button:** Bolt icon in the bottom-right HUD cluster (`SCR-PLAY-02`); always enabled in every room; free, unlimited; no currency or purchase exists (REQ-013, `ETH`).
- **Hint source:** `GAME-SOLVER-01` computes the shortest solution from the **current** room state using the exact simulation `Step` function. Hints can never be wrong.
- **Three tiers per press** (tier persists per room until the player makes an edit; resets on a new room):
  - Tier 1 — *Nudge*: `SCR-PLAY-06` text line naming what to look at (e.g., "The medicine needs the upper lane first."), Bolt glides to the element (`ANM-CHAR-012`).
  - Tier 2 — *Highlight*: the next element/action in the solver's path pulses with a highlight ring (`ANM-TUT-003` 3 s).
  - Tier 3 — *Show step*: the element's target state/timing is ghost-previewed (arrow/ghost state + tick hint, e.g., "Before tick 4"); the player performs the action.
- **Planning pause as assist:** on the first timed room (LVL-01-06) and whenever a deadline is ≤ 25 % with the package undelivered and Plan not used yet, Bolt pulses the Plan button once (`DM-020` style gentle pulse, max once per room).
- **Auto-assist:** after 2 consecutive failures of the same room, the Pause/fail overlay's secondary line quietly offers "Show a route hint next time" (toggle, no nag, no purchase).
- **Undo:** `N/A — in a live tick simulation there is no step-back undo; the equivalents are Planning pause (freeze and edit), free Restart/Retry (tick 0, no penalty) and tap-to-toggle edits between ticks`. This is recorded as an explicit design choice (`DEC-008`).
- **Paid hints / rewarded hints:** `N/A — premium one-off, no purchases or ads (ASM-003)`.

---

## 8. Failure and recovery

- **Fail sources:** misdelivery (wrong destination chute) or deadline expiry (time-sensitive package not delivered by `tick_limit`). Both are authored, visible and deterministic.
- **Fail overlay (`SCR-PLAY-05`):** calm, blame-free: title "Delivery stalled" + one plain line ("The medicine reached the wrong chute." / "The hospital's backup power ran out."); primary button **Retry**; secondary `Back to map`; tertiary quiet link "Show a hint on retry" (toggles tier-1-visible on retry). No interstitial, no purchase prompt, no countdown.
- **Retry / Restart target:** ≤ 1 s from tap to playable (technical-plan budget 0.5 s room reload/re-sim). No confirmation because nothing is lost.
- **Progress honesty:** no near-miss percentages or "so close!" messaging tied to chance/sale; the HUD only shows real states (delivered count, deadline remaining ticks, waiting packages).
- **Kind next step:** after failure the player can Retry immediately, ask Bolt for a nudge, or Plan before resuming.
- **Exit unavailable / soft-lock:** Retry always works; validator guarantees the room is solvable from tick 0.

---

## 9. Mechanic list and rationale

| Mechanic ID | Name | Description and rules | Introduced level | Mastery arc (learn → practise → expert) | Psych rationale (need, principle, evidence strength) | UX risk and mitigation |
|---|---|---|---|---|---|---|
| `MECH-001` | Belt Direction Control | Tap belts to flip E↔W; fixed `<`/`>` cannot flip; packages move 1 cell/tick in belt direction | LVL-01-01 | Flip one belt → flip several → flip mid-run to catch a moving package | Competence: clear rule + visible effect (Research: self-determination; Heuristic: flow) | Mis-taps amid motion → large hit boxes, 150 ms debounce, planning pause (RSK-010) |
| `MECH-002` | Destination Matching | Destination chutes accept one tag; matching delivers, non-matching misdelivers | LVL-01-01 | One package, one chute → several chutes → choose which chute by routing | Competence; care for recipient (Heuristic) | Tag confusion → six distinct shapes + colours + names on chutes/packages/cards (RSK-003) |
| `MECH-003` | Jam Repair (Rollo dispatch) | Jam blocks a cell; tap the jam → Rollo walks catwalks and repairs in 2 ticks | LVL-01-02 | One jam → jam on the critical path → dispatch early while another package moves | Relief, causal satisfaction (Heuristic) | Rollo unreachable → validator enforces walkway reachability; "busy" feedback soft, not scolding |
| `MECH-004` | Multi-Package Routing & Queues | Simultaneous packages; no shared cells; waiting queues; deadlocks resolved by edits | LVL-01-03 | Two packages one route → two routes → interleaved timing | Competence; planning (Heuristic: goal gradient) | Clutter → ≤ 4 packages per room (ASM-009); package cards show where each is/waiting (RSK-003) |
| `MECH-005` | Diverters | 2-state junction: STRAIGHT passes horizontally; TURN drops down | LVL-01-04 | One diverter → diverter splits a line → timed switching | Insight ("aha") (Heuristic) | Ambiguous arrow → bold lever + path preview arrow on focus |
| `MECH-006` | Broken Section Repair | Broken cells block; Rollo repairs in 4 ticks | LVL-01-06 | Dispatch early while routing another package | Planning under constraint (Heuristic) | Forgot repair ticks → countdown rings on repair site; HUD chip "Rollo repairing: 3" |
| `MECH-007` | Time-Sensitive Delivery (Deadline) | Authored `tick_limit` on a package; visible meter; expiry → fail → Retry | LVL-01-06 | One generous deadline → tighter → deadline with reroutes | Tension-and-relief; fairness (Heuristic) | Stress → pauseable timers (REQ-019), planning pause stops them, generous ASM values tuned by solver (RSK-001/002/011) |
| `MECH-008` | Lifts / Elevators | Contiguous shaft cells; direction U/D toggle; 1 row/tick | LVL-02-01 | Vertical one-way → bidirectional reuse → lift timing with queues | Spatial reasoning (Heuristic) | Direction confusion → shaft arrows on every cell; whole-shaft highlight on tap |
| `MECH-009` | Special Packages | Authored on-deliver effects (open route, power, lights, memory) + story card | LVL-02-03 | Story effect → route-opening effect → power effect | Curiosity, relatedness, world change (Limited) | Effect unclear → delivery moment pauses with story card naming what changed + visible world change (RSK-004) |
| `MECH-010` | Delivery-Triggered Route Opening | `open_barrier` effect opens authored barriers permanently | LVL-02-03 | One barrier for second package → chain of unlocks | Insight; sequencing (Heuristic) | Hidden dependency → barrier shows linked package tag icon ("opens with ▲") |
| `MECH-011` | Priority Selection ★ | Player marks one undelivered package as ★ | LVL-02-05 | Try ★ on one → move ★ mid-run → clear ★ | Autonomy, prioritisation (Heuristic) | Forgetting ★ → Express sorter badge shows ★; HUD card ★ tap target 96 px |
| `MECH-012` | Express (Priority) Sorter | Diverts ★ package to its authored output; others straight | LVL-02-05 | One sorter + ★ → ★ changes mid-run → two-output plan | Agency, planning (Heuristic) | Seeing who is ★ → gold star on package in world + card |
| `MECH-013` | Switches & Barriers | Switch toggles linked targets; barriers block when closed, pass straight when open | LVL-02-06 | One switch, one barrier → switch flipping belts+diverters → timed toggling | Causal chaining (Heuristic) | Link opacity → on focus, linked targets outline in amber dashed line |
| `MECH-014` | Turntables (Rotating Platforms) | 4-state platform cycling E→S→W→N clockwise per tap | LVL-03-01 | One turntable → turntable as turn piece → turntable + lifts | Spatial rotation reasoning (Heuristic) | Tap count confusion → direction arrow + ticks showing next states |
| `MECH-015` | Tag Sorting Machines | Selected tag → divert output (S/N); others straight; cycle allowed tags | LVL-03-02 | One tag → cycle two tags mid-run → blend with express sorter | Layered mastery (Heuristic) | Rule opacity → machine badge shows selected tag large + divert arrow |
| `MECH-016` | Damaged Package & Glitch Schedule | While damaged package in transit, authored ticks toggle listed cells; delivery stops it | LVL-03-03 | Read toggles → anticipate them → use them | Controlled unpredictability made fair (Heuristic) | Unfair randomness → deterministic authored schedule, labelled cells with glitch icon + tick countdown; `REQ-025` |
| `MECH-017` | Power Groups | Cells in off power group are dead; ⚡ delivery turns group on | LVL-03-04 | One group → group with lifts → power + deadline | Insight via enabling (Heuristic) | Which cells are dead → greyed-out/dim cells with plug icon; HUD chip "Power: Off" |
| `MECH-018` | Central-AI Reroute Events | At authored ticks network toggles listed cells; countdown marker previews | LVL-03-06 | One event → multiple events → event + switch counter-play | "Living network"/mystery (Heuristic) | Feeling cheated → events previewed by countdown marker and deterministic; events always telegraphed ≥ 3 ticks ahead |
| `MECH-019` | Locked Memory Package | Story package resolving at its memory terminal with memory beat + archive entry | LVL-04-03 | Final delivery sequence with all mechanics | Wonder, relatedness (Limited: narrative transportation) | Clarity → terminal marked ◆ with memory icon; card explains |
| `MECH-020` | Hints & Planning Pause assist | 3-tier solver hints + Plan pause prompt | LVL-01-01 | Nudge → highlight → show step + Plan reminder | Autonomy support without shame (Limited) | Hint crutch → tiers give nudge before answer; `ANL` captures hint use |
| `MECH-021` | Retry / Restart | One-tap Retry from fail overlay; Restart from Pause; tick 0; no penalty | LVL-01-01 | — | Competence; removes fear of irreversible mistakes (Research: autonomy) | State bugs → session state machine tests `TC-GP-010..016` |
| `MECH-022` | Delivery Archive | Delivered package stories, recipients and Rollo personality entries stored/replayable | LVL-01-01 | Auto-collected on room completion; revisit anytime | Relatedness/ownership; closure (Limited: Zeigarnik) | Clutter → quiet gallery, no badges or grinding |

---

## 10. Prototype acceptance criteria

- [x] Core mechanic can be explained simply and played in the prototype — conveyor routing + jam repair + deadline slice (P1 in `profile.md` §Smallest prototype).
- [x] Player goal, rules, feedback and consequence are clear — pre-room card lists packages/destinations; tag shapes; delivery chime; deadline meter; story card.
- [x] Win/retry/pause/exit paths work where applicable — state machine §3.4; fail → gentle Retry; Restart from Pause; no other fail.
- [x] The one thing that must be fun is the thing tested first — prototype room P1 tests the routing groove + one story beat (`profile.md`, `test-notes.md`).
- [x] Every mechanic has a Psych Rationale and edge cases recorded — §9, §3.5.
- [x] No unsupported feature is included only because it is common in the genre — no lives, no score, no currency, no energy meters outside authored deadlines.
- [ ] Prototype gate passes per `references/quality-gates-and-validation.md` — **HOLD — awaiting prototype test results** (OQ-012; Gate 4 outcome in `test-notes.md`).

**Compliance note:** Section 1 play-layer table marks Daily `N/A — no daily loop`; scoring/combos/physics marked N/A with reasons; no conditional module designed outside its active status. All numbers are labelled `ASM` where unvalidated. All referenced `ANM`/`SFX`/`HAP`/`MUS` IDs are defined in `animation-audio.md`; `DM` IDs in `reward-map.md`; rooms in `levels.md`; cell/state rules in `simulation.md`.
