# Simulation and Systems — Conveyor Jam — The Last Delivery

Owner module: `modules/simulation-and-systems.md`. This file is the **authoritative conveyor system model**: world grid, cell rule tables, tick loop order, collision/queue rules, Rollo dispatch model, special/damaged/AI event schedules, state & action schemas, determinism and the solver/validator contract. Player verbs, controls, objects, tutorial, hints and mechanics list live in `mechanics.md`; room data format and sample rooms in `levels.md`; Unity implementation in `technical-plan.md`.

All numbers are `ASM` starting values unless stated as hard rules. Evidence labels per `SKILL.md`.

## 1. Purpose and scope

The conveyor network is a **living system**: packages move continuously, routes change, mechanisms act, deadlines count down. To keep it fair, hintable and testable, the whole network is a **deterministic discrete-tick state machine**:

- One pure function `Step(state) -> state'` advances one tick (250 ms, 4 ticks/s) using integer cell coordinates and integer state enums only.
- Player edits are pure `ApplyAction(state, action) -> state` functions that cost **zero ticks** (the player can act anytime; Planning pause simply freezes ticks so multiple edits can be made calmly).
- A room is fully described by data (`room-schema/1`): cells, elements, packages, deadlines, effects, events, and an authored intended-solution summary.
- `GAME-SOLVER-01` runs a 0-1 BFS over `(tick, state)` using the *same* `Step`/`ApplyAction` code; `GAME-ROOM-01` validates data. Hints, deadline feasibility and solvability all come from this one model — never from a parallel rule set.

## 2. World model

| Item | Rule |
|---|---|
| Grid | `W` columns × **11 rows**; `16 ≤ W ≤ 40` (screen shows 20 columns at 1920×1080; wider rooms scroll horizontally). Cell = 96×96 px at reference (ASM-008). Coordinates `x` 0..W-1 (left→right), `y` 0..10 (top→bottom). Integer cells only. |
| Directions | `E` (x+1), `W` (x−1), `S` (y+1), `N` (y−1). Each moving package stores its last travel direction `pkg.dir ∈ {E,W,S,N,none}`. |
| Tick | **250 ms** (ASM-008). `tick` counter starts at 0 (initial state) and becomes 1 after the first `Step`. Rendering interpolates package positions along their last move; logic never reads render time. |
| Tags | `●` Food · `▲` Parts · `✚` Medical · `◆` Keepsake/Memory · `⚙` Machine/Workshop · `⚡` Energy. Each package has exactly one tag; each destination chute accepts exactly one tag. Priority ★ is a separate flag (`OBJ-015`), not a tag. |
| Packages | ≤ **4** packages per room (total spawned; ASM-009). Each: `id` (`PKG-###`), `tag`, `spawn_cell`, `spawn_tick`, `kind` (`standard` / `special` / `damaged` / `locked_memory`), optional `story_beat` (`STB-###`), optional `special` effect, optional `deadline_id`. |
| Cells | One cell type per grid cell; cells may carry flags: `shaft_id` (lifts), `power_group` (dead cells when off), `jam`/`broken` state (obstacle). |
| Concurrency | One package per cell at all times; packages never share, push, swap or overtake. |

### 2.1 Cell inventory (symbols used in `levels.md`)

| Symbol | Cell | Owned by | Accepts packages? | Outgoing direction rule | Player action | Notes |
|---|---|---|---|---|---|---|
| `.` | Air | — | No | — | — | Packages cannot enter; belt pointing into air simply waits |
| `#` | Solid structure | — | No | — | — | Walls/pillars |
| `=` | Catwalk | `OBJ-020` | No | — | — | Rollo walks on `=` cells only |
| `B` | Belt (toggleable) | `OBJ-001` | Yes | Cell state: `E` or `W` | `toggle` (flips E↔W) | Default belt |
| `<` `>` | Fixed belt | `OBJ-002` | Yes | `<`→`W`, `>`→`E` | none (tap plays soft fixed ping) | Cannot be flipped |
| `J` | Diverter junction | `OBJ-003` | Yes (horizontal arrival) | `STRAIGHT`: `pkg.dir` (E→E, W→W); `TURN`: `S` | `toggle` (STRAIGHT↔TURN) | Vertical arrival (`N/S`) passes straight; validator forbids vertical feeds |
| `L` | Lift shaft cell | `OBJ-004` | Yes | Shaft state: `U`→`N`, `D`→`S` | `toggle` any shaft cell (whole shaft) | Contiguous `L` cells share one `shaft_id` and direction |
| `T` | Turntable (rotating platform) | `OBJ-005` | Yes | Cell state: `E`/`S`/`W`/`N` | `cycle` (E→S→W→N→E clockwise) | 4-state |
| `S` | Tag sorting machine | `OBJ-006` | Yes (horizontal arrival) | If `pkg.tag == selected_tag` → `divert_dir` (authored `S` or `N`); else `pkg.dir` | `cycle` selected tag through `allowed_tags` (1–3) | Static tag badge + divert arrow; vertical arrival passes straight (validator forbids vertical feeds) |
| `E` | Express (priority) sorter | `OBJ-007` | Yes (horizontal arrival) | If `pkg.id == star_package` → `divert_dir` (authored `S` or `N`); else `pkg.dir` | none (player moves ★ via `set_star`) | Shows ★ badge |
| `D` | Destination chute | `OBJ-008` | Yes (resolves) | No outgoing — package resolves on arrival | none | Accepts its authored `tag`; displays tag shape + name; match = delivered, mismatch = misdelivered |
| `X` | Barrier / shutter | `OBJ-009` | Open: yes (transit). Closed: no | Open: `pkg.dir` (passes straight through); Closed: — | none directly (toggled by switches/effects) | Closed blocks like `#`; closed toggling onto an occupied cell is a no-op (§3.8) |
| `K` | Switch | `OBJ-010` | No (mounted on catwalk/wall) | — | `toggle` switch → applies linked targets | Momentary; no stored state |
| `p` | Source/spawn marker | `OBJ-018` | — | — | — | Not a simulation cell: marks a package spawn location; the underlying grid cell is the real conveyor cell |
| `@` | Rollo start marker | `OBJ-021` | — | — | — | Not a simulation cell: marks Rollo's initial catwalk cell (must be `=`) |

**Jams and broken sections** are authored states on conveyor cells (`jams: [{cell, kind: "jam"|"broken"}]`) rather than separate symbols; a jammed/broken cell accepts no packages until repaired by Rollo (§5).

## 3. Cell rule tables

### 3.1 Belt and fixed belt
- Outgoing = belt state (`B`: E/W; `<`: W; `>`: E), regardless of incoming direction. A package entering a belt that points back the way it came is pushed back next tick (deterministic ping-pong is allowed; it is a puzzle deadlock, not a bug).
- Moving a package from belt cell `c` to next cell `T = c + delta(outgoing)`; `T` must be accepting and free (§4).

### 3.2 Diverter junction `J`
| Package arrival `pkg.dir` | State STRAIGHT | State TURN |
|---|---|---|
| E | E | S |
| W | W | S |
| N or S (not produced by legal rooms) | same dir | same dir |

- `TURN` always sends the package down (S) into the cell below. Rooms place a belt/lift/destination below the diverter; if the cell below is non-accepting the package waits on the diverter until the state changes (the diverter still accepts and holds it).

### 3.3 Lift shaft `L`
- A shaft is a maximal contiguous vertical run of `L` cells with the same `shaft_id` (usually a column). One shared direction state `U` or `D`; toggling any shaft cell flips it once.
- Outgoing: `U`→N, `D`→S. A package rides one row per tick; at the shaft end it enters the adjacent cell beyond the shaft if that cell accepts packages (e.g., a belt or destination on the landing row), otherwise it waits at the shaft end.
- Packages can enter the shaft from a belt beside any shaft cell (belt outgoing points into the shaft cell).

### 3.4 Turntable `T` (rotating platform)
- State `dir ∈ {E, S, W, N}`; `cycle` action advances clockwise `E→S→W→N→E` (one step per tap).
- Outgoing = state dir. Packages entering from any side leave along the current state dir.

### 3.5 Tag sorting machine `S`
- Data: `allowed_tags` (array of 1–3 tags), `initial_tag` ∈ allowed, `divert_dir ∈ {S, N}`.
- Selected state `selected_tag`; `cycle` advances to the next entry in `allowed_tags` (wraps; 1 tag → no change).
- Arriving horizontally (`pkg.dir ∈ {E,W}`): if `pkg.tag == selected_tag` → outgoing `divert_dir`; else outgoing `pkg.dir` (straight). Vertical arrival passes straight (`pkg.dir`).
- Status: a package arriving from above/below on a sorter cell is unaffected (validator restricts sorters to horizontal lanes).

### 3.6 Express (priority) sorter `E`
- Data: `divert_dir ∈ {S, N}`. State read from `star_package` (package id or none).
- Arriving horizontally: if `pkg.id == star_package` → outgoing `divert_dir`; else straight. Vertical arrival passes straight.
- `star_package` is set by the player (`set_star` action); exactly one or none; cleared on delivery of that package.

### 3.7 Destination chute `D`
- Data: `tag`. On arrival (movement step entering `D`): if `pkg.tag == D.tag` → **delivered** (package removed from the board; delivery recorded with `tick`); else **misdelivered** (`failed = true`, reason `misdelivery`, `failed_package = pkg.id`).
- A destination cell never holds a package between ticks (resolution happens in the arrival sub-step, §4).

### 3.8 Switch and barrier
- **Switch `K`**: data `targets` = list of cells. Tapping a switch applies, in list order, each target's toggle:
  - Belt `B` → flips E↔W.
  - Diverter `J` → flips STRAIGHT↔TURN.
  - Lift shaft `L` → flips the shaft's direction (once per listed cell; validator forbids listing the same shaft twice).
  - Barrier `X` → toggles open↔closed. If a package currently occupies that barrier cell, the toggle is a **no-op for that barrier** (a soft fizzle feedback; deterministic).
  - Turntable `T` → cycles +90°.
- **Barrier `X`**: closed = non-accepting (blocks); open = accepts and passes packages straight in their travel direction. Opened/closed by switches and delivery effects (`open_barrier`). Opening sets `open = true`; closing sets `open = false` (no-op if occupied, as above).

### 3.9 Power groups
- Data: `power_groups: [{id, initial: "on"|"off"}]`; conveyor cells may carry `power_group: id`.
- If a cell's group is **off**, the cell is **dead**: it accepts no packages (like a closed barrier) and holds nothing. Turning a group on restores normal behaviour from the next tick. Groups only change `off→on` through authored delivery effects or room scripts (validator forbids `on→off` while any package occupies a cell of that group).
- Dead cells are rendered dim with a plug/off badge and a non-colour icon (HUD chip "Power: Off — ▲" style names the affected group).

### 3.10 Deadlines (time-sensitive systems)
- Data: `deadlines: [{id, package_id, tick_limit, label_key}]`. `tick_limit` = number of ticks after room start by whose **end** the package must be delivered.
- Timeline: after tick `t` completes, remaining ticks `= max(0, tick_limit − t)`. A package delivered on tick `tick_limit` is **on time** (delivery resolution precedes the deadline check, §4). At the end of tick `t`, if the package is still undelivered and `t ≥ tick_limit` → `failed = true`, reason `deadline`, `failed_deadline = id`.
- A deadline is satisfied (stops counting) as soon as its package is delivered; other packages do not satisfy it.
- Deadline values are chosen by the solver: `tick_limit ≥ shortest_solution_ticks + margin` (margin starting at 25 % or 4 ticks, whichever is larger, ASM); tuned in playtest (RSK-011).

## 4. Tick loop (exact order)

`Step(state)` is called once per tick. Player edits (`ApplyAction`) happen between ticks, never inside `Step`.

| # | Step | Details |
|---|---|---|
| 0 | Precondition | `state.failed == false` and `state.complete == false`; otherwise `Step` is a no-op. |
| 1 | Advance clock | `tick := tick + 1` |
| 2 | Spawns | For every not-yet-spawned package with `spawn_tick == tick` (package-ID order): if the spawn cell is free and exists → place package there with `dir = none`. If the spawn cell is occupied, the package stays pending and retries next tick (deterministic; validator proves authored solutions never need the retry). |
| 3 | Scheduled network events (tick order: a then b) | (a) **Glitch schedule**: if a `damaged` package is in transit (spawned and not delivered), apply all glitch events with `event.tick == tick` (toggle/cycle/set listed cells). (b) **Central-AI events**: apply all `ai_events` with `event.tick == tick`. Each event's targets are processed in listed order. Events run before movement. |
| 4 | Movement intent | For each active package (not delivered, on board) in package-ID order: compute `outDir = OutDir(cell, cellState, pkg)` from the §3 rule tables (`none` only for destination cells — destinations never persist). `T = cell + delta(outDir)`; if `T` is out of bounds → no move. `T` is **accepting** iff its current cell state accepts packages (belt/fixed/diverter/lift/turntable/sorter/express/destination/open barrier/powered-on) and is not jammed/broken/dead/closed/air/wall/catwalk. A package intends to move to `T` only if `T` is accepting **and** `T` is not occupied by any package at the start of this step. |
| 5 | Movement commit (simultaneous) | Count intentions per target cell. If two or more packages target the same cell → **none** of them moves (all wait). Every package whose target is unique moves: `pkg.cell := T`, `pkg.dir := outDir`. Non-movers keep cell and `dir`. No chain-pushing. |
| 6 | Arrival resolution (package-ID order) | For every package that moved onto a Destination cell `D`: match → **delivered** (`delivered_tick = tick`; remove from board; clear ★ if it was the star package; `delivered_count++`; record delivery for archive/analytics) and then apply effects in this order: (i) package `special` effects `open_barrier` / `power_group`; (ii) damage stop (if the package is `damaged`, the glitch schedule ends); (iii) destination/room `on_deliver` triggers listing this package or destination. Mismatch → `failed = true`, `fail_reason = "misdelivery"`, `failed_package = pkg.id`. Effects apply immediately to state for subsequent packages in this same resolution order; cells changed by effects are usable from the **next** tick's movement (step 4), not retroactively. Story flags: any delivered package with `story_beat` adds to `pending_story[]`. |
| 7 | Rollo | If walking: advance one catwalk step; if Rollo reaches a catwalk cell orthogonally adjacent to the repair target → start repairing (`repair_remaining := repair_ticks`). Else if repairing: `repair_remaining -= 1`; at 0 → clear the jam/broken state of the target cell (usable from next tick), Rollo idle. See §5. |
| 8 | Deadline check (deadline-ID order) | For each deadline whose package is not delivered: if `tick ≥ tick_limit` → `failed = true`, `fail_reason = "deadline"`, `failed_deadline = id` (first expiring deadline wins). |
| 9 | Win check | If `failed == false` and every package in the room has `delivered == true` → `complete = true`, `complete_tick = tick`. Session then plays the 600 ms delivery beat and opens Room Complete. |
| 10 | Return | New state. |

### 4.1 Movement acceptance matrix (target cell `T`)

| Target cell state | Can a package move in? | Then on arrival |
|---|---|---|
| Belt `B`/`<`/`>` (powered) | Yes | stays; leaves next tick per belt dir |
| Diverter `J` (powered) | Yes | stays; leaves next tick per `J` rule + `pkg.dir` |
| Lift `L` (powered) | Yes | rides next tick per shaft dir |
| Turntable `T` (powered) | Yes | leaves next tick per state dir |
| Tag sorter `S` / Express sorter `E` (powered) | Yes | leaves next tick per sorter rule |
| Destination `D` | Yes | **resolves immediately** (delivered / misdelivered) |
| Barrier `X` open | Yes | passes straight next tick |
| Barrier `X` closed | No | package waits |
| Cell with jam / broken state | No | package waits |
| Cell in a power group that is off | No | package waits |
| Air `.`, wall `#`, catwalk `=`, out of bounds | No | package waits |

### 4.2 Queueing, collisions and deadlocks
- Packages wait on their cell when the next cell is blocked or occupied; the waiting package is still "on" its conveyor cell and leaves as soon as the path frees.
- Two packages targeting one cell in the same tick: neither moves that tick (both retry next tick; deterministic resolution by ID order each tick).
- Deadlocks (belts facing each other, full loops with no exit, package parked on a destination-less loop) are valid states, never failures: the HUD marks waiting packages (e.g., "▲ Parts — waiting"); the player edits the network, uses Planning pause, or Restarts. The solver never needs to rely on deadlock states because rooms are proven solvable.

### 4.3 Worked example (LVL-01-01, two ticks)
Initial: belt `B(4,6)` state W; package `PKG-001` (●) at spawn `(4,6)` spawn_tick 0; destination `D(2,6)` tag ●; Rollo idle on catwalk. Tick 1: package on belt gets outDir W → `(3,6)` (belt? if `(3,6)` is a belt E it waits… for the sample room `(3,6)` is belt pointing W: package moves to `(3,6)`). Tick 2: package moves from `(3,6)` to destination `(2,6)` → tag ● matches → delivered on tick 2. Room complete at tick 2.

## 5. Rollo dispatch and repair model

- Rollo is an entity: `{cell, state: idle|walking|repairing, target_cell, path[], path_index, repair_remaining}`. Initial cell = the room's `rollo_start` catwalk cell (`=`). Rollo never blocks packages and packages never block Rollo.
- **Catwalk graph:** nodes = `=` cells; edges = orthogonal adjacency between `=` cells. Shortest path from Rollo's cell to a repair site = BFS over `=` cells; a repair site is **reachable** if at least one `=` cell orthogonally adjacent to the jam/broken cell is reachable from Rollo's current cell. Deterministic tie-break: BFS explores neighbours in fixed order `W, E, N, S`; first found goal wins.
- **Dispatch action** `{type:"dispatch_repair", cell}`: valid only if the cell currently has an uncleared jam/broken state **and** Rollo is `idle` **and** a reachable adjacent catwalk cell exists. Then Rollo becomes `walking` with that path. If Rollo is busy → action is a no-op with soft "busy" feedback; if the site is unreachable → room data is invalid (validator rejects).
- **Walk & repair timing:** walking advances 1 catwalk cell per tick (Rollo starts at path index 0; on reaching the adjacent catwalk cell the same tick's step 7 transitions to repairing). Repair ticks (counted down from the tick after arrival): **jam = 2 ticks**, **broken = 4 ticks** (ASM; per-kind `repair_ticks` overridable in data within 1–6). On completion the cell's obstacle is removed (cell functional from the next tick).
- Rollo animation plays along the path (`ANM-CHAR-002`), repairs with wrench gesture (`ANM-CHAR-003`); **a repair-progress ring** appears on the site with remaining ticks (non-colour cue).

## 6. Special packages and authored event schedules

### 6.1 Special package effects (`package.special`)
| `type` | Fields | Effect on delivery |
|---|---|---|
| `open_barrier` | `cells: [..]` | Each listed barrier becomes open (permanent). |
| `power_group` | `group: id` | That power group becomes `on` (permanent). |
| `glitch_stop` | — | Ends the glitch schedule (automatic for `kind:"damaged"`). |
| `lights` | `vfx: id` | World/cosmetic change (e.g., birthday lights, hospital lamp) + story card + archive entry; no simulation state change. |
| `memory` | `vfx: id` | Memory projection beat + story card + archive entry; no simulation state change (used by `locked_memory` packages). |

Any package may carry `story_beat: STB-###` — a card shown when delivered (auto-pause `STORY_CARD`, §3.4 of mechanics). Story data never alters the rules.

### 6.2 Damaged package and glitch schedule
- Data: `glitch: {package_id, events: [{tick, cell, action}]}` where `action ∈ toggle|cycle|set` on a togglable cell (belt, diverter, shaft, barrier, turntable, sorter), authored and finite. `events` must be sorted by tick.
- Rule: while `package_id` is in transit (spawned, not yet delivered) the events fire at their ticks in step 3a. When the damaged package is delivered (its destination is its authored repair depot tag; usually ◆ or ⚙), the remaining events **stop**.
- **Fairness guarantees (REQ-025):** the schedule is deterministic, authored, finite, and always **telegraphed**: each affected cell shows a glitch icon + countdown (`event.tick − tick`), and the HUD "Glitch" chip lists the next event. No random number is ever used. Validator requires every glitch event tick to be reachable-or-later (no event before the package spawns) and the room to remain solvable.

### 6.3 Central-AI reroute events
- Data: `ai_events: [{id, tick, cells: [..], action: "toggle"|"cycle"|"set", value?}]` applied in step 3b at `tick`.
- **Telegraph rule:** every AI event must be telegraphed at least **3 ticks** in advance: the affected cells show a countdown marker from `tick_event − 3` onward, and the HUD timer strip shows "Route change in N". Events are applied deterministically; no adaptation to player actions exists in the simulation (the "Central AI" is a scripted system, not an adaptive opponent; `ai-procedural` module is NOT APPLICABLE).
- Rooms in Chapter 3+ may include several events; events may help or hinder and can be turned to the player's advantage with switches (e.g., a switch toggling the same cell just after an event).

### 6.4 Locked memory package
- `kind: "locked_memory"`, tag `◆` (Keepsake/Memory). Behaves as a normal package on the network; its destination chute is the authored **memory terminal** (rendered as a core socket). On delivery it triggers its `memory` effect, `story_beat` card and archive entry; delivering it is part of the room's required deliveries.
- No special rule exceptions: `locked_memory` is a story-flavoured special package; validator treats it like `special` with `memory` effect.

## 7. State and action schemas

### 7.1 `SimState` (pure data, serializable, hashable)
```
SimState {
  tick: int
  cells: Grid[W][H] of CellState
  shafts: { shaft_id: {dir: "U"|"D"} }
  turntables: { cell: dir }           // E|S|W|N
  diverters: { cell: "STRAIGHT"|"TURN" }
  belts: { cell: "E"|"W" }
  barriers: { cell: open: bool }
  sorters: { cell: {selected_tag, divert_dir, allowed_tags} }
  express: { cell: {divert_dir} }
  power_groups: { id: on: bool }
  obstacles: { cell: {kind: "jam"|"broken", remaining: int|null} }  // remaining only while Rollo repairing
  packages: [ {id, tag, kind, cell|null, dir, spawned:bool, delivered:bool, spawn_tick, spawn_cell, story_beat?, special?, deadline_id?} ]
  star_package: id|null
  rollo: {cell, state, target_cell|null, path[], path_index, repair_remaining}
  delivered_count: int
  failed: bool, fail_reason: null|"misdelivery"|"deadline", failed_package, failed_deadline
  complete: bool, complete_tick: int|null
  pending_story: [beat_id]
  rng: none (no randomness exists)
}
```
All values are integers, booleans, fixed enums or IDs. State hash = canonical JSON with sorted keys/lists (packages by id, cells row-major).

### 7.2 `Action` (player edit; `ApplyAction(state, action)`)
```
{type:"toggle", cell:[x,y]}
{type:"cycle",  cell:[x,y]}
{type:"dispatch_repair", cell:[x,y]}
{type:"set_star", package_id: string|null}
```
Invalid actions are silent no-ops (never errors). Replay log = ordered list `{tick, action}`; `Replay(def, log)` reproduces the exact state hash sequence.

### 7.3 RoomDefinition additions (full schema in `levels.md` §3)
`packages[]`, `belts/diverters/shafts/turntables/sorters/express/destinations/barriers/switches/power_groups` initial states, `jams[]`, `deadlines[]`, `glitch`, `ai_events[]`, `rollo_start`, `solution`, `hint_steps`, `limits`.

## 8. Determinism, solver and validator contract

### 8.1 Determinism (REQ-001)
- Integer-only logic; no floating point, no `Time.deltaTime`, no `UnityEngine.Random`, no dictionary-iteration-order dependence (all collections iterated in documented order: packages by id, deadlines by id, events by tick then list order, grid row-major).
- `Step` and `ApplyAction` are pure: output depends only on inputs. Same room + same action log → identical state hash at every tick, on every device.
- Proof required: 100 replays of 20 representative room scenarios produce identical hash sequences on low-end Android + desktop (`TC-GP-001`, `TC-PRF-003`).

### 8.2 Solver contract (`GAME-SOLVER-01`)
- Graph: nodes = `(SimState)`; **zero-cost edges** = `ApplyAction` for each legal edit (toggle/cycle/dispatch/set_star); **cost-1 edges** = `Step`.
- Search: 0-1 BFS / Dijkstra with lexicographic cost `(ticks, edits)` from the initial state to any `complete` state; prune on `failed`.
- Bounds (ASM): ticks ≤ `tick_cap` (default 80, or max deadline if any); edits ≤ 64; visited-state cap 2,000,000 (rooms authored small enough to stay far below).
- Outputs: `shortest_ticks`, `shortest_edits`, ordered `solution` (`{at_tick, action}`), and for any reachable state `NextStep(state)` for 3-tier hints (tier 1: text key/template of the next action target; tier 2: cell to highlight; tier 3: target state + tick ≤ N).
- **Deadlines:** solver verifies each deadline feasible: the deadline's package is delivered at tick ≤ `tick_limit` in the shortest solution; recommendation `tick_limit ≥ shortest_ticks + max(4, 25 % of shortest_ticks)`.
- **Hints cannot be wrong:** hints call the same solver from the live state.

### 8.3 Validator contract (`GAME-ROOM-01`) — rejects a room when any rule fails
1. Schema version `room-schema/1`; all required fields present; `id` matches `LVL-<CC>-<NN>`; unique IDs.
2. Grid: `16 ≤ W ≤ 40`, `H = 11`, every row exactly `W` symbols from the allowed legend; markers `@`/`p` reference valid cells; at least 1 `=` cell with `@`; Rollo start on `=`.
3. Cells: every `L` belongs to a shaft (contiguous cells share `shaft_id`); sorters/express sit on horizontal lanes (no vertical feeds); diverters not fed vertically; destination cells unique per tag needed; no package spawns on a non-conveyor cell; `spawn_tick` ≥ 0; ≤ 4 packages; every package tag has a matching destination; each deadline references an existing package.
4. Links: switch targets exist and are togglable; power-group cells reference declared groups; jam/broken cells exist and are conveyor cells; every jam/broken cell has a catwalk cell orthogonally adjacent reachable from `rollo_start` through `=` cells; barriers referenced by effects/switches exist.
5. Events: `glitch` events sorted by tick, tick ≥ damaged package spawn tick, targets togglable or cyclable; `ai_events` ticks ≥ 1, targets valid, telegraphable (tick ≥ 4 or room start marker allows; minimum tick 3 for first event).
6. Deadlines: `tick_limit ≥ 1`; solver proves delivery within limit.
7. Solver: room solvable (`complete` reachable) within caps; authored `solution` present and equals the solver's shortest tick solution from the initial state; `hint_steps` match the solver's first step from the initial state; spawn cells free at spawn ticks under the solution.
8. Limits: packages ≤ 4; jams + broken ≤ 3; ≤ 3 `special`/`damaged`/`locked_memory` packages; ≤ 4 switches; ≤ 3 AI events per room (ASM; keeps solver tractable and rooms readable).

### 8.4 Readability/system budgets (ASM)
- ≤ 4 packages on the board; ≤ 4 destinations; ≤ 3 jams/broken; ≤ 4 switches; ≤ 3 AI events; ≤ 10 togglable belts; ≤ 4 diverters; ≤ 3 lifts shafts; ≤ 2 turntables; ≤ 2 sorters; ≤ 2 express sorters; ≤ 2 power groups.

## 9. Acceptance checklist

- [x] System model defined with inputs, outputs, state, constraints and update rules for every systemic element (belts, fixed belts, diverters, lifts, turntables, tag sorters, express sorters, destinations, barriers, switches, power groups, jams/broken, packages, Rollo, deadlines, glitch schedule, AI events).
- [x] Tick loop order is exact and total (steps 0–10), including movement, collisions/queues, arrival resolution, effects order, Rollo, deadline check, win check.
- [x] State and action schemas are specified as pure integer data; replay log defined.
- [x] Determinism rules + 100-run two-device proof defined (§8.1; `TC-GP-001`, `TC-PRF-003`).
- [x] Solver and validator contract complete; hints come from the same solver; deadlines proven feasible (§8.2–§8.3).
- [x] Fairness guarantees for the "unpredictable" elements: glitch schedule and Central-AI events are deterministic, authored, telegraphed and finite (REQ-025, REQ-011).
- [x] Telegraph rule for AI events (≥ 3 ticks preview) and glitch events (countdown marker) recorded.
- [x] Limits and budgets for readability and solver tractability recorded (§8.4; ASM-009).
- [ ] Runtime implementation, determinism test and solver replay executed on a build — **HOLD — awaiting build (`TC-GP-001`, `TC-GP-016`, `TC-DAT-001..003`)**.

**Compliance note:** this is the single authoritative home of the conveyor system rules; `mechanics.md` gives the player-facing summary and references the section numbers here. All numbers marked `ASM` are starting values to validate in the prototype and solver runs. No random number generator exists in the simulation; the "damaged package unpredictable behaviour" is deterministic authored behaviour (`REQ-025`), never hidden chance (`references/ethics.md` rule 9).
