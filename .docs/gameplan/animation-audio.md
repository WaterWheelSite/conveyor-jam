# Animation, Audio and Haptics — Conveyor Jam — The Last Delivery

Owner module: `modules/animation-and-audio.md`. Feedback ladder, pitch escalation, quiet-dip rule and reward timings are owned by `references/game-feel-and-reward.md` / `reward-map.md`; measurable accessibility limits by `accessibility-localization.md`; sprite contract fields by `art-assets.md`; prompts by `asset-engine.md`.

Conventions: `ASM` on unvalidated numbers. **Frame-based** animations (character sheets `ANM-CHAR-*`) are generated sprite sheets with rows in `asset-engine.md`; **procedural** animations (all other `ANM-*`) are delivered by engine tween / shader / particle systems using `AST-*` sprites and are listed in the procedural table of `asset-engine.md` (no generated file). Easing names: `eo` ease-out, `eio` ease-in-out, `eoB` ease-out-back, `ei` ease-in, `lin` linear. Priority: P0 critical, P1 high, P2 normal, P3 low.

## 1. Animation principles applied

- Feedback begins within 100 ms of input (`game-feel-and-reward.md` §1). Press-down starts on pointer-down; edits apply at the next tick boundary (≤ 250 ms later) with immediate visual confirmation.
- Animate what communicates state, character, input or payoff: mechanical state changes, package motion, deliveries, world effects, Rollo/Bolt/Pip, camera, ambient layers, colour-combo steps.
- Every state-changing animation has an interrupt rule and a deterministic end state (logic state is already final in `GAME-SIM-01`; animation never drives state).
- Every visual reward hit maps to a colour-combo step in `reward-map.md` §1.
- Ambient loops are cheap (shader UV scroll / low-rate transform / pooled particles) and pause when a popup opens, the game is paused, or the layer is off-screen.

## 2. Animation table

`Layers`: UI / SPR (sprites) / FX (particles/glow) / CAM / BG. `Interrupt`: what happens when interrupted (all end in the deterministic logical state).

### 2.1 App and screen transitions, UI and components (`ANM-UI-*`, 28)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-UI-001` | Splash logo | Boot | Fade + rise 12 px of logo lockup | 600 | eo | No | UI | plays to end | static logo | `MUS-001` | — | P1 |
| `ANM-UI-002` | Screen transition | Screen change | Cross-fade + 2 % scale | 300 | eio | No | UI+BG | snaps to end | instant cut | — | — | P1 |
| `ANM-UI-003` | Popup open | Popup shown | Scale 0.92→1 + fade, shadow grows | 220 | eoB | No | UI | plays to end | fade 100 ms only | `SFX-UI-005` | — | P1 |
| `ANM-UI-004` | Popup close | Popup closed | Scale 1→0.96 + fade | 160 | ei | No | UI | snaps closed | instant hide | `SFX-UI-006` | — | P1 |
| `ANM-UI-005` | Resume from background | App foregrounded | Fade from `#0B0F16` | 200 | eo | No | Full screen | ends in current state | instant | — | — | P2 |
| `ANM-UI-006` | Toast slide | Toast shown/hidden | Slide from top 24 px + fade / reverse | 200 / 160 | eo / ei | No | UI | new toast replaces | static show for 2.4 s | `SFX-UI-001` | — | P2 |
| `ANM-UI-007` | Tooltip fade | Hover/focus tooltip | Fade in | 120 | lin | No | UI | instant hide | static | — | — | P3 |
| `ANM-UI-010` | Button idle loop | Idle interactive button | Breathing top highlight 0→12 % overlay | 2400 | eio | Yes | UI sprite | pauses when popup opens | none (static) | — | — | P3 |
| `ANM-UI-011` | Focus / hover ring | Keyboard focus / mouse hover | Ring fades in and pulses 0.9→1.05 scale | 1200 | eio | Yes | UI | ring follows focus | static ring | — | — | P1 |
| `ANM-UI-012` | Button press-down | Pointer down / Enter on button | Translate down by bevel height (primary 10 px, others 8 px), shadow shrinks, highlight dims | 60 | eo | No | UI | on release → `ANM-UI-013` | instant state swap | `SFX-UI-001` | `HAP-001` | P1 |
| `ANM-UI-013` | Button release spring-back | Pointer up / activation | Translate back up with 6 % overshoot to rest | 160 | eoB | No | UI | cancels press-down | instant | — | — | P1 |
| `ANM-UI-014` | Disabled settle | Button becomes disabled | Desaturate → `#5A6678` | 120 | eo | No | UI | snaps | static | — | — | P3 |
| `ANM-UI-015` | Locked wiggle | Locked node / fixed belt tapped | Rotate ±2.5° twice | 240 | eio | No | UI | stops on repeat tap | no wiggle; lock icon | `SFX-UI-008` | — | P2 |
| `ANM-UI-016` | Planning banner | Plan toggle on/off | Banner slides down + soft pulse outline on editable cells | 200 in / 160 out | eoB | No | UI+FX | snaps | static banner + dashed outlines | `SFX-UI-007` | `HAP-001` | P1 |
| `ANM-UI-017` | Deadline meter warning pulse | Deadline ≤ 25 % and each of last 4 ticks | Meter scale 1→1.06→1, amber pulse | 140 | eoB | No | UI | retargets each tick | static amber meter + number | `SFX-VFX-011` | `HAP-006` (first pulse only) | P1 |
| `ANM-UI-018` | Toggle flip | Toggle tapped | Knob slides, track tints | 140 on / 120 off | eoB | No | UI | reverses mid-way | instant | `SFX-UI-003` / `SFX-UI-004` | `HAP-001` | P1 |
| `ANM-UI-019` | Slider knob drag | Knob dragged | Knob follows pointer, scale 1.08 | follow / 100 settle | lin / eo | No | UI | release settles | instant | `SFX-UI-011` | — | P1 |
| `ANM-UI-020` | Slider fill / segment thumb | Value change | Fill width or thumb slides to value | 120 | eo | No | UI | retargets | instant | — | — | P2 |
| `ANM-UI-021` | Progress bar fill | Deliveries / deadline value changes | Fill to new ratio | 400 (progress) / 250 (deadline) | eo | No | UI | retargets | instant | — | — | P2 |
| `ANM-UI-022` | Tab underline | Tab selected | Underline slides | 160 | eo | No | UI | retargets | instant | `SFX-UI-012` | — | P3 |
| `ANM-UI-023` | List item press | List row press / hover | Lift 2 px + highlight | 80 | eo | No | UI | — | static highlight | `SFX-UI-001` | — | P3 |
| `ANM-UI-024` | List scroll bounce | Overscroll | Bounce 8 px | 200 | eoB | No | UI | — | none | — | — | P3 |
| `ANM-UI-025` | Archive card stamp | New story archived | Card drops 12 px + glow ring + stamp | 400 | eoB | No | UI | — | static reveal | `SFX-UI-010` | `HAP-005` | P2 |
| `ANM-UI-026` | Card reveal | Card appears (pre-room, story card, archive) | Fade + scale 0.94→1 | 320 | eo | No | UI | snaps | instant | `SFX-UI-005` | — | P2 |
| `ANM-UI-027` | Summary line count-in | Room Complete lines | Lines fade/slide in sequence; numbers count up | 300 each | eo | No | UI | skips to final values | instant final values | — | — | P2 |
| `ANM-UI-028` | Text-size layout tween | Text size changed | Rows relayout to new metrics | 220 | eio | No | UI | snaps to final layout | instant | — | — | P2 |
| `ANM-UI-029` | Room node select zoom | Map node selected | Node scale 1.08, label lifts | 240 | eoB | No | Map | — | instant | — | — | P2 |
| `ANM-UI-030` | Loading spinner | Loading | Rotating arc | 1000 | lin | Yes | UI | stops on load | static "Loading…" text | — | — | P3 |

### 2.2 Delivery Map (`ANM-MAP-*`, 8)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-MAP-001` | Node unlock burst | Node newly solved | Ring burst + glow on `AST-MAP-002` | 600 | eo | No | Map | — | static lit node | `SFX-MAP-001` | `HAP-002` | P1 |
| `ANM-MAP-002` | Path thread draw | Thread connecting rooms | `AST-MAP-009` threads draw along path with spark | 600 | eo | No | Map | — | instant lit threads | `SFX-MAP-002` | — | P1 |
| `ANM-MAP-003` | Rollo marker move | Current node changes | `AST-MAP-008` hops arc to node | 300 | eoB | No | Map | retargets to newest node | instant | `SFX-UI-001` | — | P2 |
| `ANM-MAP-004` | Chapter banner reveal | Chapter unlocked | `AST-MAP-007` slides down + fade | 500 | eo | No | Map | — | static banner | `SFX-MAP-003` | — | P2 |
| `ANM-MAP-005` | Completion flourish | Chapter completed | Threads converge, district wash, emblem | 1000 | eo | No | Map | — | static emblem + relit district | `SFX-VFX-003` | `HAP-005` | P2 |
| `ANM-MAP-006` | Ambient floating markers | Map idle | Markers bob ±3 px | 4000 | eio | Yes | Map | pauses on popup | none | — | — | P3 |
| `ANM-MAP-007` | Ambient drifting fog | Map idle | Fog layers drift horizontally | 12000 | lin | Yes | Map | pauses on popup | none | — | — | P3 |
| `ANM-MAP-008` | Archive marker pulse | Archive marker idle | Glow pulse on `AST-MAP-006` | 2000 | eio | Yes | Map | pauses on popup | static marker | — | — | P3 |

### 2.3 Gameplay objects and cells (`ANM-OBJ-*`, 23)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-OBJ-001` | Belt flip | `toggle` on belt | Swap E/W sprite + small squash + amber ring pulse | 180 | eoB | No | SPR | snaps to final dir | instant swap | `SFX-OBJ-001` v1–v3 | `HAP-001` | P0 |
| `ANM-OBJ-002` | Diverter flip | `toggle` on diverter | Swap STRAIGHT/TURN sprite + lever flick | 180 | eoB | No | SPR | snaps | instant swap | `SFX-OBJ-002` v1–v2 | `HAP-001` | P0 |
| `ANM-OBJ-003` | Fixed-belt lock ping | Tap on fixed belt | Bolt badge pulse + tiny lock wobble | 140 | eo | No | SPR | — | static badge | `SFX-OBJ-003` | — | P2 |
| `ANM-OBJ-004` | Lift direction flip | `toggle` on lift shaft | Swap U/D arrows on all shaft cells + soft rumble | 220 | eoB | No | SPR | snaps | instant swap | `SFX-OBJ-004` v1–v2 | `HAP-001` | P0 |
| `ANM-OBJ-005` | Lift chevron scroll | Lift powered | Arrow chevrons scroll upward/downward continuously | 600 | lin | Yes | SPR shader | pauses on pause/plan | static arrows (no scroll) | — | — | P3 |
| `ANM-OBJ-006` | Turntable rotate | `cycle` on turntable | Arrow rotates 90° cw around base | 180 | eoB | No | SPR | snaps to end | instant swap | `SFX-OBJ-005` | `HAP-001` | P0 |
| `ANM-OBJ-007` | Tag sorter badge swap | `cycle` on tag sorter | Top badge swaps to next tag with small bounce; divert arrow static | 200 | eoB | No | SPR | snaps | instant swap | `SFX-OBJ-006` v1–v2 | `HAP-001` | P1 |
| `ANM-OBJ-008` | Express sorter star flash | ★ moves / sorter diverts ★ package | Star badge on express sorter pulses bright once | 200 | eo | No | SPR | — | static star badge | `SFX-OBJ-018` (shared) | — | P2 |
| `ANM-OBJ-009` | Priority star hop | `set_star` action | Gold ★ arcs from old package/card to new one | 180 | eoB | No | SPR+UI | retargets to newest | instant ★ swap | `SFX-OBJ-018` | `HAP-001` | P1 |
| `ANM-OBJ-010` | Chute accept glow | Package delivered to matching chute | Chute mouth fills warm, lamp lights, tag badge stamps | 300 | eoB | No | SPR+FX | — | instant lit sprite | `SFX-OBJ-010` v1–v2 | `HAP-002` | P1 |
| `ANM-OBJ-011` | Chute reject shake | Package misdelivered | Chute mouth flashes coral ring, small shake | 300 | eo | No | SPR+FX | → fail overlay | static reject badge | `SFX-OBJ-011` | `HAP-006` | P1 |
| `ANM-OBJ-012` | Barrier open | Barrier opens (switch/effect) | Shutter rolls up | 260 | eoB | No | SPR | snaps open | instant open sprite | `SFX-OBJ-012` | `HAP-003` | P1 |
| `ANM-OBJ-013` | Barrier close | Barrier closes | Shutter rolls down | 220 | ei | No | SPR | snaps closed | instant closed sprite | `SFX-OBJ-013` | `HAP-003` | P2 |
| `ANM-OBJ-014` | Switch lever pull | Switch tapped | Lever swings down and springs back to rest | 200 | eoB | No | SPR | — | instant state pulse | `SFX-OBJ-007` v1–v2 | `HAP-003` | P1 |
| `ANM-OBJ-015` | Jam clear debris | Rollo finishes repair of a jam | Debris puff (`AST-VFX-006`) + site sprite swaps to clean belt | 320 | eo | No | SPR+FX | — | instant clean state | `SFX-OBJ-009` | `HAP-002` | P1 |
| `ANM-OBJ-016` | Broken repair settle | Rollo finishes repair of a broken section | Sparks wink out, plate settles, site swaps to clean belt | 400 | eo | No | SPR+FX | — | instant clean state | `SFX-OBJ-009` | `HAP-002` | P1 |
| `ANM-OBJ-017` | Package glide hop | Package moves one cell in a tick | Interpolated glide across cell with tiny hop-bob and label sway | 250 (tick) | lin + eob | No | SPR | snaps to cell on pause | teleport per tick (no glide) | — | — | P0 |
| `ANM-OBJ-018` | Package spawn puff | Package spawns at tick | Small paper puff + scale 0.6→1 pop-in | 220 | eoB | No | SPR+FX | — | instant appear | `SFX-OBJ-019` | — | P2 |
| `ANM-OBJ-019` | Package delivered pop | Arrival at matching chute | Parcel shrinks into mouth with ring burst `AST-VFX-001` | 300 | eoB | No | SPR+FX | — | instant disappear | `SFX-OBJ-010` | `HAP-002` | P1 |
| `ANM-OBJ-020` | Power restore wave | Power group turns on via ⚡ delivery | Each cell in group swaps dead→powered with a wave ring (`AST-VFX-011`) staggered 40 ms per cell | 600 total | eo | No | SPR+FX | — | instant powered sprites | `SFX-OBJ-016` | `HAP-004` | P1 |
| `ANM-OBJ-021` | Glitch twitch | Glitch schedule toggles a cell | Cell flips state with a quick zigzag overlay (`AST-VFX-009`) + 140 ms pulse | 140 | eo | No | SPR+FX | — | static badge + state change | `SFX-OBJ-014` | `HAP-001` | P1 |
| `ANM-OBJ-022` | Reroute flash | Central-AI event fires on a cell | Cell swaps state with one local amber flash (140 ms, rate-limited per event) | 140 | eo | No | SPR+FX | — | static icon + state change | `SFX-OBJ-017` | `HAP-002` | P1 |
| `ANM-OBJ-023` | Waiting package pulse | Package waiting on a cell (blocked next cell) | Tiny bounce + tag flag wiggle loop; card "Waiting" chip pulses | 1200 | eio | Yes | SPR+UI | stops on move | static "Waiting" chip | — | — | P2 |

### 2.4 Characters (`ANM-CHAR-*`, 16 — frame-based sheets rendered from the 3D DCC; prompts in `asset-engine.md`)

Rollo sheet frames 512 × 512, Bolt 256 × 256, Pip 512 × 512; sheets one row × N columns, left→right, pivot bottom-centre (Rollo/Pip) or centre (Bolt).

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-CHAR-001` | Rollo idle | Idle on catwalk | Wheel-feet settle, antenna bob, lamp-eye blink — 4 frames @ 600 ms | 2400 | eio | Yes | SPR | any action overrides | static frame f01 | — | — | P2 |
| `ANM-CHAR-002` | Rollo walk | Walking to a dispatched repair | 6-frame wheel-scuttle cycle @ 120 ms | 720 | lin | Yes | SPR | stops on arrival | slide without cycle | `SFX-CHAR-001` | — | P0 |
| `ANM-CHAR-003` | Rollo operate / repair | Repairing jam or broken section | Wrench-pack reach and twirl, sparks hop — 4 frames | 400 | eo | Yes (while repairing) | SPR | snaps to idle on finish | static working frame | `SFX-CHAR-004` | — | P1 |
| `ANM-CHAR-004` | Rollo cheer | Room complete | Hop + lamp-eye happy squint + wrench wave — 6 frames | 900 | eoB | No | SPR | cut at summary card | static cheer frame | `SFX-CHAR-002` | `HAP-004` | P1 |
| `ANM-CHAR-005` | Rollo surprised | Misdelivery / glitch trigger | Startle, lid blinks wide, antenna springs — 3 frames | 400 | eo | No | SPR | → idle | static frame | `SFX-CHAR-003` | — | P2 |
| `ANM-CHAR-006` | Rollo wonder | Story card opens | Tilts up toward card, lamp brightens, little hop — 4 frames | 800 | eo | No | SPR | holds last frame until card closes | static frame | `SFX-CHAR-010` | — | P2 |
| `ANM-CHAR-007` | Rollo concerned | Fail overlay / tense deadline | Antenna droops, lamp dims gently — 3 frames | 600 | eio | No | SPR | → idle | static frame | `SFX-CHAR-011` | — | P2 |
| `ANM-CHAR-008` | Rollo thumbs-up | Repair done / room complete | Wrench arm gives a proud thumbs-up — 3 frames | 500 | eoB | No | SPR | → idle | static frame | `SFX-CHAR-002` (variant use) | — | P3 |
| `ANM-CHAR-011` | Bolt idle | Always | Rotor fins hum, bobs and sways — 6 frames | 2000 | eio | Yes | SPR | — | static frame f01 | `SFX-CHAR-005` | — | P2 |
| `ANM-CHAR-012` | Bolt hint-point | Hint requested / target named | Darts toward element with twirl — 4 frames | 500 | eoB | No | SPR | retargets | instant position + ring | `SFX-CHAR-006` | — | P1 |
| `ANM-CHAR-013` | Bolt excited | Delivery / story card | Quick spin with sparkle — 4 frames | 700 | eoB | No | SPR | → idle | static frame | `SFX-CHAR-007` | — | P2 |
| `ANM-CHAR-014` | Bolt worried | Glitch / reroute / fail | Nervous wiggle, clipboard flutter — 3 frames | 600 | eio | No | SPR | → idle | static frame | — | — | P3 |
| `ANM-CHAR-015` | Bolt happy zoom | Good news / chapter complete | Lifts and zooms a circle — 4 frames | 800 | eo | No | SPR | → idle | static bright frame | `SFX-CHAR-007` | — | P3 |
| `ANM-CHAR-021` | Pip idle bounce | Story card / Room Complete with Pip | Bounces on the spot, antenna sway — 4 frames | 1600 | eio | Yes | SPR | → idle | static frame | — | — | P3 |
| `ANM-CHAR-022` | Pip celebrate | Pip story card / ending | Hugs parcel, hops, little sparkle — 6 frames | 1200 | eoB | No | SPR | → idle | static frame | `SFX-CHAR-008` | — | P2 |
| `ANM-CHAR-023` | Pip surprised | Pip reaction | Gasp hop, hat tips — 3 frames | 400 | eo | No | SPR | → idle | static frame | `SFX-CHAR-008` | — | P3 |

### 2.5 Feedback juice, colour combo and VFX (`ANM-VFX-*`, 18)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-VFX-001` | Combo step 1 — Spark | DM-001/002/003/017/018/019 ticks | `AST-VFX-003` ring pulse `#FFC857` + 4 sparks `AST-VFX-002` | 120 | eo | No | FX | — | static ring outline 150 ms | `SFX-VFX-001` (G4) | `HAP-001` | P1 |
| `ANM-VFX-002` | Combo step 2 — Glow | DM-004/005/006/020 small successes | Glow ring `#FFB347` + 8 sparks, 1.12 pulse | 260 | eoB | No | FX | — | static filled badge 200 ms | `SFX-VFX-002` (A4) | `HAP-002` | P1 |
| `ANM-VFX-003` | Combo step 3 — Flare | DM-008/010 strong chain | Triple ring `#FFD166` + 16 sparks; world element 1.20 pulse | 420 | eoB | No | FX | — | static triple outline | `SFX-VFX-003` (C5) | `HAP-002` | P1 |
| `ANM-VFX-004` | Combo step 4 — Payoff | DM-011 room complete | Local bloom `#FFE066`→`#FFFFFF` on Rollo, threads, 24 sparks; pairs with `ANM-VFX-015` | 1200 | eo | No | FX+CAM | cut at summary card | static summary card + emblem | `SFX-VFX-004` (D5) → `SFX-VFX-007` | `HAP-004` | P0 |
| `ANM-VFX-005` | Combo step 5 — Milestone | DM-012/013/016 | Parcel petals `AST-VFX-016` + threads, 32 particles, emblem 1.0→1.15 | 3000 | eio | No | FX+UI | skippable after 800 ms | static ceremony card | `SFX-VFX-005` (E5) | `HAP-005` | P1 |
| `ANM-VFX-006` | Package tick interpolation | Render tick | Interpolate package position between cells across the 250 ms tick | 250 | lin | No | SPR | snaps to cell | instant position | — | — | P0 |
| `ANM-VFX-007` | Delivery burst | Correct delivery | Play `AST-VFX-001` ring burst at chute | 300 | eo | No | FX | — | static stamp | `SFX-OBJ-010` | `HAP-002` | P1 |
| `ANM-VFX-008` | Jam clear debris | Jam repaired | Play `AST-VFX-006` debris puff | 320 | eo | No | FX | — | static clean tile | `SFX-OBJ-009` | `HAP-002` | P1 |
| `ANM-VFX-009` | Glitch screen pulse | Glitch event fires | `AST-ENV-541` edge zigzag overlay alpha 0→0.5→0 single pulse + `AST-VFX-010` ring on cell | 140 | eo | No | FX | — | static badge + state change | `SFX-OBJ-014` | `HAP-001` | P1 |
| `ANM-VFX-010` | Reroute arrow flash | AI event fires | `AST-VFX-014` swap-arrows flash above affected cells (local, ≤ 140 ms) | 140 | eo | No | FX | — | static badge + countdown | `SFX-OBJ-017` | `HAP-002` | P1 |
| `ANM-VFX-011` | Memory wash | Locked memory package delivered | `AST-VFX-013` + `AST-ENV-501` single luminance ramp, no strobe | 600 | eo | No | Full screen | — | static golden tint card + label | `SFX-VFX-006` | `HAP-007` | P1 |
| `ANM-VFX-012` | Lights-on wave | Lights special / birthday | `AST-VFX-012` sparkle pops staggered across the room | 700 | eo | No | FX | — | instant lit state | `SFX-OBJ-015` | `HAP-004` | P1 |
| `ANM-VFX-013` | Ambient dust motes | Always (menu, rooms) | `AST-VFX-015` slow drift, pooled ≤ 24 | loop | lin | Yes | FX | pauses on pause/popup | none | — | — | P3 |
| `ANM-VFX-014` | Held-mail streak loop | Ch4 rooms (held parcels circling) | Slow parcelled light streaks looping along the core ring (`AST-ENV-542` partial) | 6000 | lin | Yes | BG+FX | pauses on pause/popup | static streaks | — | — | P3 |
| `ANM-VFX-015` | Slow-motion payoff | DM-011 | Time scale 0.5× during payoff peak | 400 | eo | No | Global | restores 1.0 at end | none (no slow-motion) | — | — | P1 |
| `ANM-VFX-016` | Camera nudge | DM-008/014/015 events | ±2 px nudge | ≤ 400 | eio | No | CAM | — | none | — | — | P1 |
| `ANM-VFX-017` | Cell selection highlight | Focus / tap a cell | `AST-VFX-018` frame alpha in + gentle pulse | 160 in / 900 loop | eo / eio | Yes | FX | follows selection | static frame | — | — | P1 |
| `ANM-VFX-018` | Power wave play | Power group turns on | `AST-VFX-011` rings staggered across cells | 600 | eo | No | FX | — | instant powered sprites | `SFX-OBJ-016` | `HAP-004` | P1 |

### 2.6 Win / story / ending sequences (`ANM-PLAY-*`, 7)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-PLAY-001` | Room complete sequence | `SYS-010` | Timeline: 0 ms Rollo cheer + slow-mo 0.5× 400 ms + bloom → 600 ms threads → 1000 ms summary card in → 1400 ms title → 1600 ms summary lines → 1800 ms buttons appear → 2200 ms complete | 2200 | eo / eoB | No | SPR+FX+UI | buttons tappable from 1600 ms | static summary card at 0 ms | `SFX-VFX-007` + `MUS-012` (quiet dip 200 ms before) | `HAP-004` | P0 |
| `ANM-PLAY-002` | Story card sequence | `SYS-006` | Card slides in 300 ms → vignette fade 200 ms → line 1 → line 2 → fade out 160 ms; skippable ≥ 500 ms | 3000–6000 | eio | No | UI+FX | Skip → close | static card + vignette | `MUS-011` swell; `SFX-CHAR-008/009` | `HAP-007` | P1 |
| `ANM-PLAY-003` | Chapter complete ceremony | Chapter closing beat done | Banner, threads converge, district relight, emblem — skippable after 800 ms | 3500 | eio | No | UI+BG+FX | Skip → final card | static ceremony card | `MUS-013` + `SFX-MAP-003` | `HAP-005` | P1 |
| `ANM-PLAY-004` | Final delivery ending sequence | LVL-04-06 final delivery resolved (`STB-033`, `STB-034`) | Core ring awakens, held parcels streak out (`AST-ENV-542`), districts light across the map, dawn through hatches, capsule rolls to hills, ending card — skippable after 1.5 s | 8000–12000 | eio | No | UI+BG+FX+CAM | Skip → ending card | static ending card | `SFX-OBJ-022` + `MUS-014` | `HAP-005` | P0 |
| `ANM-PLAY-005` | Archive card unlock | New story card recorded | Card thumb drops into archive stack with glow | 400 | eoB | No | UI | — | static card | `SFX-UI-010` | `HAP-005` | P2 |
| `ANM-PLAY-006` | Fail overlay sequence | `SYS-008` | Popup scales in, icon bounces softly, rolling stops visibly on screen | 300 | eoB | No | UI+SPR | snaps | static popup | `SFX-OBJ-011` or `SFX-VFX-008` | `HAP-006` | P1 |
| `ANM-PLAY-007` | Ending reveal | Ending card shown | Fade + vista reveal + two text lines | 800 | eio | No | UI+BG | — | static epilogue card | `MUS-014` | `HAP-005` | P1 |

### 2.7 Tutorial (`ANM-TUT-*`, 6)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-TUT-001` | Hand tap | Prompt shows a tap | Hand taps target twice, soft ring | 1200 | eio | Yes | UI world | hides on action | static hand | `SFX-TUT-001` | — | P2 |
| `ANM-TUT-002` | Drag / rotate path trace | Prompt shows slide or pan | Arrow traces along target or camera pan path | 800 | eio | Yes | UI world | hides on action | static arrow | `SFX-TUT-001` | — | P2 |
| `ANM-TUT-003` | Highlight ring pulse | Tier-2 hint / prompt focus | Ring scales 1→1.06 pulse around element | 3000 | eio | Yes | FX | — | static ring 3 s | `SFX-CHAR-006` | — | P1 |
| `ANM-TUT-004` | Arrow bounce | Prompt points at target | Arrow bobs 8 px toward target | 1000 | eio | Yes | UI world | hides on action | static arrow | — | — | P3 |
| `ANM-TUT-005` | Wrong-input nudge | Invalid tap during tutorial | Pointer shakes gently then settles | 300 | eio | No | UI world | — | none | `SFX-TUT-002` | — | P3 |
| `ANM-TUT-006` | Skip / replay chip fade | Prompt dismissed | Chip fades 160 ms | 160 | eo | No | UI | — | instant | — | — | P3 |

### 2.8 Ambient background / foreground loops (`ANM-AMB-*`, 16 — procedural: shader/UV/transform, no generated frames)

| Anim ID | Target layer | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-AMB-101` | Ch1 far (`AST-ENV-101`) | Room active | Chimney steam drift + lamp twinkle | 12000 | lin | Yes | BG | pauses on Pause/popup | none | — | — | P3 |
| `ANM-AMB-102` | Ch1 mid (`AST-ENV-102`) | Room active | Hanging lamps sway ±2°, pipe shimmer | 8000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-103` | Ch1 near (`AST-ENV-103`) | Room active | Chain & hook sway | 6000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-104` | Ch1 foreground (`AST-ENV-104`) | Room active | Steam wisps drift upward | 10000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-201` | Ch2 far (`AST-ENV-201`) | Room active | Dusk cloud drift | 12000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-202` | Ch2 mid (`AST-ENV-202`) | Room active | Birthday bulbs gentle twinkle | 9000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-203` | Ch2 near (`AST-ENV-203`) | Room active | Parcel-shelf shimmer | 7000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-204` | Ch2 foreground (`AST-ENV-204`) | Room active | Paper tags drift | 11000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-301` | Ch3 far (`AST-ENV-301`) | Room active | Alert beacon soft glow pulse (no flash) | 14000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-302` | Ch3 mid (`AST-ENV-302`) | Room active | Sorting drums rotate slowly | 10000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-303` | Ch3 near (`AST-ENV-303`) | Room active | Route-board arrows pulse | 8000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-304` | Ch3 foreground (`AST-ENV-304`) | Room active | Tag scraps drift | 12000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-401` | Ch4 far (`AST-ENV-401`) | Room active | Ember/star drift | 16000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-402` | Ch4 mid (`AST-ENV-402`) | Room active | Chime ring slow rotation | 14000 | lin | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-403` | Ch4 near (`AST-ENV-403`) | Room active | Chute-lip glow pulse | 10000 | eio | Yes | BG | pauses | none | — | — | P3 |
| `ANM-AMB-404` | Ch4 foreground (`AST-ENV-404`) | Room active | Rising embers | 12000 | lin | Yes | BG | pauses | none | — | — | P3 |

### 2.9 Camera (`ANM-CAM-*`, 4)

| Anim ID | Target | Trigger | Description | Duration (ms) | Easing | Loop? | Layers | Interrupt behaviour | Reduced-motion alternative | Sound ID | Haptic | Priority |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ANM-CAM-001` | Room enter | Room loads → ACTIVE | Ease-in from 1.06× to 1.0× at the start of the room | 600 | eoB | No | CAM | snaps to final frame | instant cut to final frame | — | — | P1 |
| `ANM-CAM-002` | Horizontal follow pan | Activity/new delivery off-screen or player pan | Smooth clamped pan to keep activity in frame (24 px ease per tick) | 400 per pan | eio | No | CAM | retargets to newest focus | instant jump to focus | — | — | P1 |
| `ANM-CAM-003` | Story shot push-in | Story card opens | 2 % push-in on vignette | 1200 | eio | No | CAM | cuts on skip | static frame | — | — | P3 |
| `ANM-CAM-004` | Event focus nudge | Delivery / reroute / glitch event off-centre | Brief 1.02× nudge toward event cell | 500 | eoB | No | CAM | retargets | none | — | — | P2 |

**Total animation IDs: 126** — UI 28, MAP 8, OBJ 23, CHAR 16 (frame-based sheets), VFX 18, PLAY 7, TUT 6, AMB 16, CAM 4.

### 2.10 2.5D animation rules applied

- **Faux lighting & bevels:** press travel equals bevel height (primary 10 px, others 8 px; `ANM-UI-012`); depth scale/parallax factors far 0.15, mid 0.4, near 0.8, foreground 1.2; drop-shadow offset scales with elevation; squash-and-stretch 1.00→1.06–1.15 on mechanism flips/package pops sells soft 3D body.
- **Sprite-sheet vs procedural:** character sheets (`ANM-CHAR-*`) are pre-rendered frame sheets (the only frame-based outputs); everything else is procedural tween/shader/UV/particle using `AST-*` sprites.
- **Performance rules:** max active particle systems 12; max particles per burst 32 (step 5), 24 (step 4), 16 (step 3), 8 (step 2), 4 (step 1); pooled rings/sparks/debris (pool 48); belt & conveyor motion via UV scroll shader (not per-cell animators); ambient loops share one material per layer; layers off-screen or paused stop their drivers; target ≤ 0.5 ms total animation update per frame on low-end Android (ASM).

### 2.11 Reduced-motion mode (exact list; toggle in `SCR-SYS-02`)

| Removed / simplified | Replacement |
|---|---|
| Slow-motion payoff (`ANM-VFX-015`) | None — normal time |
| Camera enter/pan/push-in/nudge (`ANM-CAM-001..004`, `ANM-VFX-016`) | Instant cuts/jumps |
| Screen shake / wiggle (`ANM-OBJ-011` shake, `ANM-UI-015`) | None (colour + icon only) |
| Belt chevron scroll, package glide & hop (`ANM-OBJ-005`, `ANM-OBJ-017`, `ANM-VFX-006`) | Static belt tiles; packages sit per tick state without glide |
| Memory wash/lights/power/particle bursts (`ANM-VFX-001..005`, `007`, `008`, `011`, `012`, `018`, `ANM-UI-025`) | Static ring/outline/badge/tick/card/tint + instant world state |
| Glitch/reroute pulses & screen overlay (`ANM-VFX-009`, `ANM-VFX-010`, `ANM-OBJ-021`, `ANM-OBJ-022`) | Static countdown badge + instant state change |
| Ambient layer drift & foreground loops (`ANM-AMB-*`), dust (`ANM-VFX-013`), held-mail streaks (`ANM-VFX-014`), map ambience (`ANM-MAP-006..008`) | Static layers |
| Button idle breathing, focus pulse, spring overshoot (`ANM-UI-010/011/013`) | Instant colour + static ring |
| Character idle/walk/operate cycles (`ANM-CHAR-001/002/003/011`) | Single static frame; Rollo slides to site without cycle |
| Deadline pulse (`ANM-UI-017`), waiting pulse (`ANM-OBJ-023`) | Static amber meter/number; static "Waiting" chip |
| Keep | Colour, outline, text labels, numerals, sound (unless sound off too) |

### 2.12 Photosensitivity

Follow the limits owned by `accessibility-localization.md`: **no more than 3 flashes per second; no full-screen white flash.** No animation flashes the full screen: step-4 white `#FFFFFF` is a local glow on Rollo ≤ 600 ms; step-5 cyan-white local bloom; glitch screen overlay is a single edge alpha ramp ≤ 0.5 over 140 ms; reroute/glitch cell pulses are local, ≤ 140 ms, rate-limited per event and ≥ 1 tick apart; beacons are slow soft glows (≥ 1.4 s period), never strobes. Verified by frame-by-frame review (`TC-A11Y-005`).

### 2.13 Naming convention and animation acceptance

`ANM-<AREA>-<NNN>`; areas UI, MAP, OBJ, CHAR, VFX, PLAY, TUT, AMB, CAM. File names: `char_<name>_<anim>.png` (sheets), procedural IDs appear only in code/tables.

- [x] Every animation ID has a trigger, duration, easing, loop flag, interrupt behaviour, reduced-motion alternative, sound ID or `—`, haptic or `—`, priority.
- [x] Every category that exists has real `ANM` IDs: screens/transitions, menu/UI, buttons full state set (`ANM-UI-010`–`017`), map, gameplay objects/cells (idle + action), characters (idle/act/exit), feedback juice, win/fail/story/ending sequences, tutorial, reward moments, ambient layers (far/mid/near/foreground × 4 chapters), colour-combo steps (1–5), camera.
- [x] Buttons have the full state animation set with exact ms and bevel travel (§2.1, §2.10).
- [x] Every background/foreground layer has an ambient loop ID (`ANM-AMB-101`..`404`).
- [x] Every colour-combo step has an animation and pitch pairing (`ANM-VFX-001`..`005` ↔ `SFX-VFX-001`..`005`).
- [x] Reduced-motion mode list is complete (§2.11) and every row has its alternative.
- [x] Fail sequence exists (`ANM-PLAY-006`) and is gentle (no ad, no purchase prompt); Retry is primary.
- [x] Photosensitivity limits referenced; no full-screen flash animation.

## 3. Audio direction and sound specification

**Mood:** *"a toy factory's warm heartbeat"* — marimba/kalimba melody, felt piano, pizzicato strings, soft brass ripples, wooden ticks and clicks, warm pad, gentle mechanical rhythms (brushed percussion, ratchet shakers). No harsh alarms, buzzer, EDM, or slot-machine jingles. Instruments: kalimba/marimba, felt piano, pizzicato/cello, brass tuba swells, soft synth pad, wooden blocks/brass clicks, toy bells. Character voices are non-verbal: Rollo = chirps + wheel zip; Bolt = propeller whir + two-note chimes; Pip = squeaky high chirps; Dispatcher = warm resonant chime through a soft brass-radio filter. Intended feeling: menu = welcoming workshop; gameplay = focused ticking flow; payoff = warm full chord and release; recovery = soft, never punishing; afterglow = hush + chime.

Pitch scheme (owned by `references/game-feel-and-reward.md` §3): repeated action ticks G4; small success A4; strong chain C5; payoff D5; milestone E5 (C-major pentatonic, up to two octaves, resets when chain ends). Variants: 3–5 variants with ±2–4 % random pitch for repeated sounds. Quiet dip: 200 ms music/SFX duck immediately before `SFX-VFX-006`, `SFX-VFX-007`, `MUS-011`, `MUS-012`, `MUS-013`, `MUS-014`.

### 3.1 Sound effects (61 base IDs; 77 variant outputs)

| Sound ID | Target / character | Action or state | Description | Variants | Length (ms) | Pitch range | Priority | Mix group | Sound-off visual substitute |
|---|---|---|---|---|---|---|---|---|---|
| `SFX-UI-001` | UI buttons | Button activate | Soft warm wooden tick + tiny bell ping | v1–v3 (±4 % pitch) | 90 | G4 | P1 | UI | Press-down/spring animation + focus ring |
| `SFX-UI-002` | UI | Back / cancel | Soft descending two-note tick | 1 | 110 | G4→E4 | P1 | UI | Back screen transition |
| `SFX-UI-003` | UI toggle | Toggle → on | Rising blip + click | 1 | 100 | A4 | P1 | UI | Knob right, amber track |
| `SFX-UI-004` | UI toggle | Toggle → off | Falling blip + click | 1 | 100 | E4 | P1 | UI | Knob left, steel track |
| `SFX-UI-005` | Popups | Popup / screen open | Soft paper-and-chime rise | 1 | 180 | C5 | P1 | UI | Popup open animation |
| `SFX-UI-006` | Popups | Popup close | Soft falling chime | 1 | 150 | G4 | P1 | UI | Popup close animation |
| `SFX-UI-007` | Panels / banners | Room card reveal & planning banner | Warm two-note welcome chime with airy lift | 1 | 400 | C5→E5 | P2 | UI | Card/banner animation + text |
| `SFX-UI-008` | Locked targets | Locked node / fixed belt tapped | Soft muted clunk | 1 | 120 | — | P2 | UI | Locked wiggle + lock badge |
| `SFX-UI-009` | Dialogs | Error dialog / soft error | Gentle low two-note "hmm" (never a buzzer) | 1 | 250 | A3→F3 | P2 | UI | Shake + text |
| `SFX-UI-010` | Delivery Archive | New story card archived | Paper stamp + shimmer | 1 | 350 | E5 | P2 | UI | Card stamp animation + label |
| `SFX-UI-011` | Sliders | Slider value step | Tiny wooden tick | v1–v2 (±3 %) | 40 | — | P3 | UI | Fill moves |
| `SFX-UI-012` | Tabs | Tab change | Soft page-flip tick | 1 | 90 | — | P3 | UI | Underline slide |
| `SFX-MAP-001` | Delivery Map | Node newly solved | Lamp-light rising chime | 1 | 600 | A4→D5 | P1 | SFX | Lit node + ring burst `ANM-MAP-001` |
| `SFX-MAP-002` | Delivery Map | Thread connects | Shimmering thread run | 1 | 600 | C5 | P2 | SFX | Thread drawn |
| `SFX-MAP-003` | Delivery Map | Chapter banner reveal | Warm brass horn + chime | 1 | 900 | C4–E5 | P2 | SFX | Banner animation + text |
| `SFX-OBJ-001` | Belt | Toggled | Brass click + soft conveyor whoosh | v1–v3 (±2 %) | 160 | G4 | P0 | SFX | Belt arrows flip + ring pulse |
| `SFX-OBJ-002` | Diverter | Toggled | Chunky lever click + whisk | v1–v2 (±2 %) | 170 | G4 | P0 | SFX | Diverter swaps state + ring |
| `SFX-OBJ-003` | Fixed belt | Tapped | Small muted brass ping ("locked") | 1 | 110 | — | P2 | SFX | Lock badge pulse |
| `SFX-OBJ-004` | Lift shaft | Direction toggled | Rising/falling soft motor hum with click | v1–v2 (±2 %) | 240 | G4 | P0 | SFX | Lift arrows flip on all cells |
| `SFX-OBJ-005` | Turntable | Cycled | Brass ratchet rotation + tiny bell | 1 | 200 | A4 | P0 | SFX | Arrow rotates 90° |
| `SFX-OBJ-006` | Tag sorter | Selected tag cycled | Mechanical notch + glass "tink" | v1–v2 (±2 %) | 180 | A4 | P1 | SFX | Badge swaps to next tag glyph |
| `SFX-OBJ-007` | Switch | Pulled | Firm brass lever clunk + spring | v1–v2 (±2 %) | 190 | G4 | P1 | SFX | Lever animates + linked targets outline |
| `SFX-OBJ-008` | Rollo repairing | At work on jam/broken | Soft wrench clicks and paper rustle loop-ish | v1–v2 (±2 %) | 300 | G4 | P1 | SFX | Repair progress ring + wrench animation |
| `SFX-OBJ-009` | Rollo repair done | Jam/broken cleared | Cheerful rising two-note bell | 1 | 320 | A4→C5 | P1 | SFX | Site swaps to clean belt + debris puff |
| `SFX-OBJ-010` | Destination chute | Correct delivery | Warm chime | v1–v2 | 320 | A4 (→C5 in chain) | P1 | SFX | Chute lights + stamp + card tick |
| `SFX-OBJ-011` | Destination chute | Misdelivery | Soft dull reject "bomp" + tiny falling tone | 1 | 260 | A4→F4 | P0 | SFX | Chute coral ring + fail overlay |
| `SFX-OBJ-012` | Barrier | Opens | Roller-door up + soft chime | 1 | 320 | G4→C5 | P1 | SFX | Shutter rolls up |
| `SFX-OBJ-013` | Barrier | Closes | Roller-door down | 1 | 280 | C5→G4 | P2 | SFX | Shutter rolls down |
| `SFX-OBJ-014` | Glitch event | Fires | Wobbly toy-whistle glitch chirp (deterministic motif) | 1 | 300 | D4→E4→D4 | P1 | SFX | Glitch badge countdown + zigzag overlay |
| `SFX-OBJ-015` | Special delivery | Lights / mode effect fires | Sparkling rising chime cascade | 1 | 520 | C5–E5 | P1 | SFX | Lights wave + label "Lights on" |
| `SFX-OBJ-016` | Power group | Powers on | Warm electrical hum sweep rising with soft clunk | 1 | 600 | G3→D4 | P1 | SFX | Dead cells swap to powered in wave |
| `SFX-OBJ-017` | Reroute event | Fires | Quick two-tone "route change" brass chirp | 1 | 220 | C5→E5 | P1 | SFX | Cells swap + arrows flash + badge |
| `SFX-OBJ-018` | Priority ★ | Marked/moved | Bright little star sparkle-hop | 1 | 160 | D5→G5 | P1 | SFX | ★ hops to package/card |
| `SFX-OBJ-019` | Source hatch | Package spawns | Soft pop + paper puff | 1 | 180 | A4 | P2 | SFX | Package pops in |
| `SFX-OBJ-020` | Chute approach | Package one cell from matching chute | Soft two-note "almost" ping | 1 | 150 | A4 | P2 | SFX | Chute ring glows amber |
| `SFX-OBJ-021` | Reroute telegraph | 3 ticks before AI event | Gentle countdown chime (one per tick) | 1 | 150 | C5 | P2 | SFX | Countdown numerals 3-2-1 on cells |
| `SFX-OBJ-022` | Sorting Core | Core chime ring settles / ending | Deep warm multi-bell ring cascade | 1 | 1200 | C4–E5 | P1 | SFX | Core ring glow + ending card |
| `SFX-CHAR-001` | Rollo | Walking catwalk | Tiny wheel scuttle steps | v1–v4 (±4 %) | 110 | — | P2 | Characters | Walk bob animation |
| `SFX-CHAR-002` | Rollo | Room complete cheer | Bright short wordless chirp-chime (non-verbal) | 1 | 500 | C5–E5 | P1 | Characters | Cheer animation |
| `SFX-CHAR-003` | Rollo | Surprised | Quick soft wordless "oh?" chirp | 1 | 300 | A4→C5 | P2 | Characters | Surprised animation |
| `SFX-CHAR-004` | Rollo | Operating/repairing | Gentle mechanical hum with tiny chirps | 1 | 300 | G4 | P2 | Characters | Operate gesture |
| `SFX-CHAR-005` | Bolt | Idle whir / auto-assist | Soft propeller whir + glass chime | v1–v2 (±2 %) | 300 | E5 | P3 | Characters | Bolt float + pulse animation |
| `SFX-CHAR-006` | Bolt | Hint chime / target named | Bright rising two-note glass chime | 1 | 350 | A4→E5 | P1 | Characters | Dart + highlight ring + text |
| `SFX-CHAR-007` | Bolt | Excited | Quick triple chime upward | 1 | 450 | C5–E5 | P1 | Characters | Spin + card unlock |
| `SFX-CHAR-008` | Pip | Squeaky chirp | High happy squeaky two-note chirp (non-verbal) | v1–v2 (±2 %) | 260 | E5→G5 | P2 | Characters | On-screen text + Pip portrait |
| `SFX-CHAR-009` | Dispatcher | Announcement / beat voice loop | Warm resonant non-verbal hum through soft brass-radio filter (no words) | 1 (loop) | 1500 loop | C4–G4 | P2 | Characters | On-screen text + Dispatcher portrait (captions) |
| `SFX-CHAR-010` | Rollo | Wonder | Soft rising wordless "oooh" chime | 1 | 450 | C5→E5 | P3 | Characters | Wonder animation |
| `SFX-CHAR-011` | Rollo | Soft concerned | Soft low descending hum | 1 | 500 | A4→F4 | P3 | Characters | Concerned animation |
| `SFX-VFX-001` | Combo step 1 | Manipulation tick | Soft pentatonic mallet spark | 1 | 90 | G4 392 Hz | P1 | SFX | Step-1 ring pulse |
| `SFX-VFX-002` | Combo step 2 | Small success | Brighter kalimba pluck | 1 | 140 | A4 440 Hz | P1 | SFX | Step-2 glow ring |
| `SFX-VFX-003` | Combo step 3 | Strong chain | Warm bell pluck | 1 | 200 | C5 523.25 Hz | P1 | SFX | Step-3 triple ring |
| `SFX-VFX-004` | Combo step 4 | Room solved (pitch note) | Rich bell + bloom | 1 | 700 | D5 587.33 Hz | P0 | SFX | Step-4 bloom + threads |
| `SFX-VFX-005` | Combo step 5 | Milestone (pitch note) | Layered chime with octave shimmer | 1 | 1200 | E5 659.25 Hz | P1 | SFX | Step-5 parcel petals |
| `SFX-VFX-006` | Story wash | Story card / memory projection | Airy rising shimmer swell | 1 | 900 | — | P1 | SFX | Wash + card |
| `SFX-VFX-007` | DM-011 payoff | Room solved chord | Full warm major chord with soft bell | 1 | 1400 | C major (C4-E4-G4-C5) | P0 | SFX | Summary card + emblem + threads |
| `SFX-VFX-008` | Gentle comfort tone | Deadline fail / Retry comfort | Gentle descending two-note (soft, never harsh) | 1 | 350 | A4→F4 | P1 | SFX | Overlay popup + reset |
| `SFX-VFX-009` | Conveyors | Belts present | Soft low rhythmic hum loop | 1 (loop) | 2000 loop | — | P3 | SFX | Belt tiles always visible |
| `SFX-VFX-010` | Sorting Core | Ch4 active / ending | Deep warm slow pulse loop (heartbeat-like, gentle) | 1 (loop) | 1600 loop | — | P1 | SFX | Core glow pulse |
| `SFX-VFX-011` | Deadline meter | Warning pulse (≤ 25 % & last 4 ticks) | Soft clock tick | 1 | 90 | C5 (descending to C4 on last tick) | P1 | SFX | Static amber meter + numerals |
| `SFX-TUT-001` | Tutorial | Prompt appears | Soft two-note question chime | 1 | 250 | C5→A4 | P2 | UI | Bubble + pointer |
| `SFX-TUT-002` | Tutorial | Wrong-input nudge | Very soft wooden "tok" | 1 | 120 | — | P3 | UI | Nudge animation |

### 3.2 Music system

| Music ID | Track / layer | When it plays | Mood | Tempo (BPM) | Key | Length | Loop points | Fade in / out (ms) |
|---|---|---|---|---|---|---|---|---|
| `MUS-001` | Main theme | Splash + Main Menu | Welcoming workshop, curious warmth | 76 | C major (pentatonic-leaning) | 96 s | 0 → 96 s seamless | in 800 / out 1200 |
| `MUS-002` | Delivery Map theme | Delivery Map + Archive | Wandering wonder, gentle motion | 80 | A minor → C major lift | 80 s | 0 → 80 s | in 800 / out 800 |
| `MUS-003` | Chapter 1 base layer | All Ch1 rooms | Hushed ticking flow, sparse | 78 | C major | 72 s | 0 → 72 s | in 800 / out 600 |
| `MUS-004` | Chapter 1 melody layer | Ch1 when any package delivered or special effect fired | Hopeful kalimba/felt-piano melody | 78 | C major | 72 s | 0 → 72 s (synced to MUS-003) | in 900 / out 900 |
| `MUS-005` | Chapter 2 base layer | All Ch2 rooms | Warm neighbourhood dusk | 76 | F major | 72 s | 0 → 72 s | in 800 / out 600 |
| `MUS-006` | Chapter 2 melody layer | Ch2 layer trigger (same rule) | Toy-bell and pizzicato melody | 76 | F major | 72 s | 0 → 72 s | in 900 / out 900 |
| `MUS-007` | Chapter 3 base layer | All Ch3 rooms | Busy, humming, slightly tense | 80 | D minor / Dorian | 72 s | 0 → 72 s | in 800 / out 600 |
| `MUS-008` | Chapter 3 melody layer | Ch3 layer trigger | Woodwind-like synth + marimba arpeggio | 80 | D Dorian | 72 s | 0 → 72 s | in 900 / out 900 |
| `MUS-009` | Chapter 4 base layer | All Ch4 rooms | Solemn, resolute, rising | 70 | C minor → C major | 72 s | 0 → 72 s | in 800 / out 600 |
| `MUS-010` | Chapter 4 melody layer | Ch4 layer trigger | Cello + soft choir-like pad melody | 70 | C minor → C major | 72 s | 0 → 72 s | in 900 / out 900 |
| `MUS-011` | Story card swell | Story card / memory projection | Awe, airy bloom, warmth | 66 | C major | 6 s | one-shot | in 200 (after quiet dip) / out 600 |
| `MUS-012` | Room solved stinger | Room Complete | Warm release | 78 | C major | 2.4 s | one-shot | in 80 / out 300 |
| `MUS-013` | Chapter complete theme | Chapter ceremony | Pride, gratitude, district relit | 80 | C major → G major | 12 s | one-shot | in 120 / out 800 |
| `MUS-014` | Finale & epilogue theme | Final delivery ending + ending card | Tender gravity → hope → dawn | 68 | C major | 48 s loop + 10 s ending | 0 → 48 s loop, then written ending | in 1200 / out 1500 |

**Adaptive rule (Ch1–Ch4 rooms):** base layer always playing; melody layer fades in (900 ms) when at least one package has been delivered in the room OR a special effect has fired, and fades out when neither is true. **Transitions:** Menu → Map crossfade 800 ms; Map → room card fades in chapter base (800 ms); room → card crossfade 600 ms; Pause/Planning ducks music −6 dB (80 ms attack) and restores on resume (350 ms release); app background mutes with restore. **Silence rules:** 200 ms quiet dip (music ducked −12 dB + SFX bus held) immediately before `MUS-011`, `MUS-012`/`SFX-VFX-007`, `MUS-013`, `MUS-014`. **Pause:** music continues at −6 dB; focus loss mutes until focus returns, then restores.

### 3.3 Mixing, technical and sound-off

| Item | Value (ASM) |
|---|---|
| Mixer groups | Master 0 dB · Music −4 dB · SFX −2 dB · UI −6 dB · Characters −4 dB |
| Loudness target | −16 LUFS integrated, true peak < −1 dBTP; verify per platform at build (verify current platform policy where applicable) |
| Ducking | Music −6 dB under `MUS-011`/`012`/`013`/`014`, Pause/Planning and story cards; attack 80 ms, release 350 ms; quiet dip −12 dB for 200 ms before payoff stingers |
| Voice limit / priority | 16 simultaneous voices; priorities P0 > P1 > P2 > P3; lowest-priority oldest voice stolen; max 4 instances of the same SFX ID |
| Pitch variation | Repeated actions: variants listed with ±2–4 % random pitch (seeded per session, logged for QA replay) |
| Formats / import | Music: Ogg Vorbis q0.6 stereo 44.1 kHz, streaming, loop metadata; SFX: WAV master → ADPCM/PCM 44.1 kHz mono 16-bit in build; character loops mono; UI mono; normalise all SFX to −3 dBFS peak before mixer |
| Memory budget | Compressed audio ≤ 24 MB total; only current chapter base + melody + shared SFX/UI banks/voice cache loaded (ASM) |
| Audio focus | Calls/notifications/other apps: duck to −12 dB or mute; restore on focus (350 ms fade) |
| Sound-off path | Game fully completable with sound off: all dialogue/story cards are on-screen text; tags have shape + name; waiting packages show "Waiting"; jam repairable via tap; deadline warning shows numerals + amber pulse; glitch/reroute events show countdown numerals + icons; deliveries show chute glow + card tick; fail reasons are text. No information is carried by sound alone |

**Haptics map (optional; toggle in Settings, default Off; never the only feedback):**

| Haptic ID | Event | Pattern | Strength | Platform support | Off switch |
|---|---|---|---|---|---|
| `HAP-001` | Edit tick (belt/mechanism/★/Plan, button press) | 8 ms tap | Light | iOS Taptic / Android vibration API | Settings → Haptics |
| `HAP-002` | Small success (delivery, jam clear, stars) | 10 ms + 10 ms double | Light | same | Settings |
| `HAP-003` | Firm mechanism click (switch, barrier, power) | 20 ms low thump | Medium | same | Settings |
| `HAP-004` | Room solved payoff / power restore wave | 12 ms + 30 ms + 12 ms bloom | Medium | same | Settings |
| `HAP-005` | Milestone (archive card, chapter, ending) | 3 × 20 ms warm wave | Medium | same | Settings |
| `HAP-006` | Soft comfort (reject, deadline warning, reset) | 15 ms soft single | Light | same | Settings |
| `HAP-007` | Story card / memory reveal | 40 ms slow swell | Medium | same | Settings |

**Audio asset list:** 61 base SFX (77 variant files) `SFX-UI-001..012`, `SFX-MAP-001..003`, `SFX-OBJ-001..022`, `SFX-CHAR-001..011`, `SFX-VFX-001..011`, `SFX-TUT-001..002`; 14 music tracks/layers `MUS-001..014`; 7 haptics `HAP-001..007`. Licences: all original (project-owned, composed/generated for this game), recorded in the licence register (`release-legal.md` §5.5). Prompts for every variant/track in `asset-engine.md`.

### 3.4 Audio acceptance criteria

- [x] Every animation and sound ID has a trigger, duration/timing, priority and sound-off or reduced-motion substitute where relevant.
- [x] Every category that exists has real IDs (screens, buttons, objects, characters, win/fail, tutorial, ambient layers).
- [x] Buttons have the full state animation set with exact ms timings and depth travel.
- [x] Every background/foreground layer has an ambient loop ID (16 `ANM-AMB-*`).
- [x] Every colour-combo step has its animation and pitch pairing (steps 1–5 ↔ `ANM-VFX-001..005` ↔ `SFX-VFX-001..005`).
- [x] Music layers, triggers, transitions, mixer groups, ducking, voice limit and mute are set.
- [x] Loudness target and per-platform verification are stated (−16 LUFS / −1 dBTP, verify at build).
- [x] Reduced-motion alternatives, photosensitivity limits and sound-off path are complete.
- [x] Haptics have a map, toggle and non-haptic fallback.
- [x] Licences are recorded for every sound, track and font (original / OFL fonts).

**Compliance note:** No voice-over; Rollo, Bolt, Pip and the Dispatcher speak through non-verbal chirps/beeps/chimes while all dialogue is on-screen text (ASM-012). No harsh alarms or gambling-style sounds are specified. The SFX/MUS/HAP/ANM IDs are registered in `registers/id-registry.md` and traced in `registers/traceability.csv`; `asset-engine.md` lists every SFX variant and MUS track row plus the 16 frame-based character sheets; procedural animations are listed there as implementation rows with no generated output.
