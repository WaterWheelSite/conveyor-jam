# Art and Asset Pipeline — Conveyor Jam — The Last Delivery

Owner module: `modules/art-and-asset-pipeline.md`. Dimension/camera semantics: `references/dimension-and-camera-guide.md` (2.5D side-view: 2D gameplay plane with 3D-looking rendered assets and faux depth). Animation/audio IDs: `animation-audio.md`. Generation prompts for every asset: `asset-engine.md`. UI layout/tokens: `screens-and-ui.md`.

Dimension and representation (ASM-015): **2.5D / hybrid** — stylised 3D-styled Rollo, robots, mechanisms, packages and props authored in a 3D DCC and rendered to sprites; layered 2D side-view industrial stage planes with dynamic light and glow; rooms scroll horizontally across 1–3 screens. Runtime is 2D sprites on one fixed gameplay plane (no runtime 3D meshes). **3D asset fields** (mesh, rig, LOD, collision) are `N/A at runtime — sprites are pre-rendered; source 3D files are kept for re-render, but no mesh/rig/LOD/collision ships`.

## 1. Art direction

- **Visual pillars:** (1) *Warm machines in a cold dark* — steel navy industrial under-city lit by amber lamps, brass fittings and glowing tags. (2) *Everything is someone's parcel* — packages are designed like little characters: painted enamel boxes with bold tag stencils, ribbon tape, slightly squashy corners. (3) *A city that is still running* — moving belts, drifting steam, tiny service lamps; even the forgotten districts look cared-for.
- **Five reference adjectives (repeated in every prompt):** **warm-industrial, tactile, hopeful, bustling, hand-made**.
- **Six reference images (described in words — mood board):**
  1. A toy-scale underground post office at dawn: brass sorting chutes, wheeled parcel carts, warm hanging lamps against blue steel shadows.
  2. A little box-shaped robot with a single round lantern eye and a red-tape wrench pack, wiping its brow with a magnetic hand.
  3. Terracotta and enamel parcels on a moving belt, each stamped with a bold shape tag (circle, triangle, cross, diamond, gear, bolt).
  4. A tiny kitchen robot with a cupcake-shaped hat setting a single candle-plate at a doorstep strung with warm birthday bulbs.
  5. A colossal bronze ring of glowing chute mouths and spinning tag badges hanging over cables braided like a gentle plait.
  6. A pale-gold morning light spilling through opened rooftop hatches over a city of chimneys and small parades.
- **Mood board palette mood:** deep steel navy `#0B0F16`/`#141A24`/`#1D2633` base; warm amber `#FFC857`, brass `#C99B3E`, cream `#FFF3C4`; depot teal `#2E8C7F`, mint `#8FE3C0`, cyan `#5CE1E6` as secondary accents; tag colours (see kit §4).
- **Shape language:** soft-worn mechanical shapes — rounded rectangles with rivets, reeded brass collars, curved pipes, chunky levers; characters are rounded box/teardrop silhouettes with one strong iconic shape each (Rollo = box body on wheel-feet + round eye, Bolt = lemon drone with rotor fins, Pip = round pot-bellied robot with cupcake hat, Dispatcher = ring of chute-mouths, Ansel = tall kind coat silhouette).
- **Material language:** brushed brass, riveted steel (matte, cool), painted enamel (packages — glossy, chipped edges), woven ribbon tape, warm glass lamp lenses, parchment labels.
- **Lighting:** in-world glow comes from amber lamps, tag badges, chute mouths and the Sorting Core ring. Ambient scene light is cool steel-blue from upper-left; every asset follows the **fixed top-left 45° light** rule of the 2.5D look system (§3). Glow uses soft additive sprites, never full-screen flashes.
- **Scale and silhouette:** gameplay grid 96 px cells at 1080p; Rollo ≈ 1.4 cells tall; packages ≈ 0.8 cell; every gameplay element must read as a silhouette at 96 px and be distinguishable by shape alone (belt = segmented track with chevrons, diverter = T-junction box, lift = vertical shaft with rungs, turntable = round platform with arrow, tag sorter = arch machine with badge, express sorter = arch with star, chute = funnel mouth, barrier = shutter door, switch = floor lever, jam = crumpled parcel pile, broken section = cracked rail with sparks, destination chute = mailbox mouth with tag badge).
- **Camera relationship:** orthographic side view of one gameplay plane; rooms 16–40 cells wide with horizontal camera follow; background layers painted from the same side eye-line with deeper atmospheric perspective; foreground layer darker, low-contrast to frame without hiding gameplay.
- **How each chapter looks new (world progression):**

| Chapter | Region | Palette | Motifs | Present-state look |
|---|---|---|---|---|
| CH-01 First Breakdown | Depot 9 & Outer Beltways | steel navy `#0D1420`/`#1D2633` + amber `#FFC857` lamps, teal `#2E8C7F` accents | depot loading dock, hanging lamps, brass pipes, stacked crates, pulley hooks | A working-but-forgotten depot at the edge of the beltways |
| CH-02 Lost Deliveries | Residential Ring & Lost & Found vault | warm dusk `#3A2A2A` + amber bulbs, mint `#8FE3C0` trim | row houses with numbered doors, mail slots, birthday bulbs, vault shelves of parcels | Cosy empty streets, parcels waiting on shelves |
| CH-03 The Wrong Destination | Sorting Halls & dark corridors | alert coral `#FF6B6B` + amber `#FFB454` + cyan `#5CE1E6` indicators on slate `#232E40` | huge sorting drums, scanners, warning beacons, dark corridors of stacked conveyors | Busy, humming, slightly ominous halls with route displays |
| CH-04 Return to Sender | The Sorting Core | deep indigo `#151033` + molten gold `#FFB347` + core cyan-white `#E8FBFF` | concentric chime ring, chute mouths, braided cables, held parcels circling, open roof hatches | Vast quiet core with a gentle glowing ring |

- **Restoration visible:** every solved room lights its route thread and chute lamps on the Delivery Map; completed chapters relight the district; delivered special packages change the room (birthday bulbs, open barrier, power corridor, lit core ring); the ending floods the map and skyline with dawn gold (`AST-ENV-538`).
- **Content to avoid / age appropriateness (13+, family-safe):** no gore, no weapons, no scary monsters or horror faces, no erotic content, no real-world religious symbols, no existing IP characters or logos, no gambling/slot/casino imagery, no text baked into art (except the logo lockup), no photorealism, no harsh strobing.
- **Accessibility of the art:** tags are never colour-only (six distinct shape glyphs + names, §4); priority ★ is a distinct star outline; glitch/power/reroute/deadline states use distinct icons + numerals plus colour; present vs special vs glitch states differ by still-frame icons too, not only motion.

## 2. 2.5D production rules for in-world art (in addition to the UI 2.5D look in `screens-and-ui.md` §4)

- **Gameplay plane:** all cells, packages, Rollo and Bolt are sprites on sorting layers around order 0; background layers at -30/-20/-10, foreground at +20. Cells on the grid tile at 96 px; cell sprites use centre pivot; characters/packages use bottom-centre pivot.
- **Depth ordering / occlusion:** far < mid < near < gameplay < foreground < world VFX < UI. Foreground never covers the bottom HUD row or the central 70 % of the gameplay plane at > 35 % opacity.
- **Lighting consistency:** 3D pre-render key light from the same top-left 45°; baked amber rim on brass; real-time glow overlays (lamp cores, chute mouths, tag badges, power wave) are additive 2D sprites so they sit consistently on top of baked art.
- **Shadows:** baked contact shadows 12–24 px soft ellipses (`#05080F` 35 %) ground every object; dynamic blob shadow under Rollo/Bolt (1 sprite, pooled); no real-time shadow maps.
- **Silhouette readability:** 3–4 px `#0B0F16` outline on all gameplay sprites; value separation: gameplay sprites 15–20 % lighter than mid-layer backgrounds; backgrounds kept low-contrast (≤ 35 % saturation).
- **Rotation / viewpoints:** only the side view; belts ship in both directions (E/W) to keep lighting consistent; lift arrows are overlays; turntable arrows rotate (neutral symmetric sprite, tintable); sorter divert arrow overlay rotates for N/S; no other viewpoint is shown for gameplay objects.
- **Mixed 2D/3D:** none at runtime — everything is a sprite; parallax factors far 0.15 / mid 0.4 / near 0.8 / foreground 1.2 (ASM).

## 3. 2.5D look system (applied)

The game uses 2D art that must read as soft 3D, so every rule in `modules/art-and-asset-pipeline.md` §3 is specified in `screens-and-ui.md` §4 (faux lighting top-left 45°, bevels 6–10 px, 3-layer depth, soft drop shadows, gradients/gloss, 4 px `#0B0F16` ink outline, perspective cues, material textures, ≥ 3 background layers + 1 foreground per world, pressed/raised button travel, E0–E3 UI depth stack, consistency guard, accessibility guard). All generated visual prompts repeat those values (see `asset-engine.md` prompt header tokens).

## 4. Tag identity kit (repeated in every badge/package/gate prompt)

| Tag | Default hex | Colour-blind-safe hex | Shape glyph | Texture/pattern on package band | Pitch cue |
|---|---|---|---|---|---|
| ● Food | `#FF9F43` | `#E69F00` | solid circle | dotted band | A4 |
| ▲ Parts | `#4FB3FF` | `#56B4E9` | triangle | chevron band `>>>` | C5 |
| ✚ Medical | `#FF6B6B` | `#D55E00` | plus cross | cross-hatch `+++` | E5 |
| ◆ Keepsake | `#B388FF` | `#CC79A7` | diamond | lozenge band `◆◆◆` | G5 |
| ⚙ Machine | `#5CE1A6` | `#009E73` | gear/star-burst | cog-teeth zigzag | C6 |
| ⚡ Energy | `#FFC857` | `#F0E442` | lightning bolt | zigzag `⚡` stripe | E6 |
| ★ Priority | `#FFE066` | `#FFF1A8` | five-point star outline | sparkle dots | D6 |

Every package displays its tag glyph stamped on the parcel face and on a small label flag; every destination chute displays the glyph large on its mouth plate and name text via TMP key.

## 5. Asset contract (fields recorded for every asset)

Every production asset records: **Asset ID** (`AST-<AREA>-<NNN>`), **Name**, **Purpose** (screen/room/mechanic), **Dimension** (2.5D for all visual assets; N/A for audio/fonts), **Representation/format** (sprite / rendered sprite / UI / VFX / texture / illustration), **Size/resolution**, **Pivot/origin**, **Import settings** (PPU, filter, compression, atlas, mip maps, 9-slice), **Variants/states**, **Licence/source**, **Acceptance check**, **Generation prompt** (see `asset-engine.md`). 2D fields: transparency, slicing/atlas, 9-slice border, sorting/depth, sheet layout. 3D runtime fields: N/A (see header).

**Global import defaults (ASM):** sRGB; PPU 100 (1 cell = 96 px); filter Bilinear; mobile ASTC 6×6, desktop BC7; UI sprites no mipmaps; backgrounds mipmaps on; atlases: `UI` ≤ 2048² pad 4 px, `Icons` 1024², `Map` 4096², per-chapter `ENV` atlas ≤ 4096². Sprite meshes tight; 9-slice borders as listed. **Naming:** `ui_<group>_<name>_<state>.png`, `map_<name>.png`, `env_c<C>_<layer>.png`, `env_vig_<slug>.png`, `obj_<name>_<state>.png`, `vfx_<name>.png`, `char_<name>_<anim>.png` (animation sheets `ANM-CHAR-*`), `store_<name>.png`. **Source/licence:** every asset is a generated original owned by the project unless stated; fonts are SIL OFL 1.1 (source-only, `AST-FONT-001/002`); licences recorded in `release-legal.md` licence register. **Placeholder policy:** prototype grey-box sprites are `TEMP-ASSET-*` IDs in-engine and never ship; every `TEMP-ASSET` is mapped to its final `AST-*` ID in `test-notes.md` §5.

## 6. Asset register

Legend: Rep — `UI` (interface sprite), `SPR` (rendered game sprite), `BG` (background layer illustration), `VFX` (effect sprite/sheet), `IL` (illustration/vignette), `STORE`. All visual assets are **2.5D**; source = generated original (prompt in `asset-engine.md`) unless noted. Import follows §5 defaults; world sprites pivot bottom-centre unless noted (grid cells: centre).

**Total: 155 asset IDs / 155 output files** — UI 62, MAP 9, CHAR 5, ENV 31, OBJ 26, VFX 18, STORE 4 (+6 captured screenshots source-only) + FONT 2 source-only.

### 6.1 UI assets (`AST-UI-*`, 62 assets — details in `screens-and-ui.md` §9)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot / 9-slice | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-UI-001` | App icon | Launcher/store icon | UI PNG (opaque) | 1024×1024 | centre | 1 | Reads at 48 px: Rollo + parcel + belt arrow + tag glyph; no text |
| `AST-UI-002` | Logo lockup | Splash/menu title | UI PNG alpha | 1920×1080 canvas (art 1400×420) | centre | 1 | Sora title lockup legible at 480 px wide; 4 px outline |
| `AST-UI-010`–`013` | Primary button | 9-slice button | UI PNG alpha | 512×256 | border 48 | default / pressed / disabled / focused | Bevel 10 px, amber gradient, 45° light, `#0B0F16` outline, `#7FD8FF` focus ring |
| `AST-UI-014`–`017` | Secondary button | 9-slice button | UI PNG alpha | 512×256 | border 48 | default / pressed / disabled / focused | Bevel 8 px steel gradient, border `#3B4A61` |
| `AST-UI-018`–`021` | Icon button (round) | Round button | UI PNG alpha | 256×256 | centre | default / pressed / disabled / focused | Bevel 8 px brass-rimmed circle |
| `AST-UI-022` | Toggle — on | Toggle track | UI PNG alpha | 256×160 | centre | on | Amber track, knob right, bevel 4 |
| `AST-UI-023` | Toggle — off | Toggle track | UI PNG alpha | 256×160 | centre | off | Steel track, knob left |
| `AST-UI-024` | Slider track | Slider 9-slice | UI PNG alpha | 512×64 | border 24 | 1 | Recessed groove |
| `AST-UI-025` | Slider fill | Slider 9-slice | UI PNG alpha | 512×64 | border 24 | 1 | Amber gradient fill |
| `AST-UI-026` | Slider knob | Sprite | UI PNG alpha | 128×128 | centre | 1 | Brass knob, bevel 6 |
| `AST-UI-030` | Panel E1 | 9-slice panel | UI PNG alpha | 512×512 | border 56 | 1 | Bevel 6, border `#283445`, soft shadow 0/6/12 35 % |
| `AST-UI-031` | Popup E2 | 9-slice popup | UI PNG alpha | 512×512 | border 64 | 1 | Bevel 8, border `#3B4A61`, shadow 0/12/24 45 % |
| `AST-UI-032` | Toast E3 | 9-slice tooltip | UI PNG alpha | 512×256 | border 48 | 1 | Bevel 8, border `#5A6B8E`, shadow 0/16/32 50 % |
| `AST-UI-033` | Story card frame | Card sprite | UI PNG alpha | 640×800 | centre | unlocked | Gold rim `#FFC857`, E1, empty vignette window |
| `AST-UI-034` | Locked story silhouette | Card sprite | UI PNG alpha | 640×800 | centre | locked | Steel silhouette, parcel-star outline, no text |
| `AST-UI-035` | Divider glow line | 9-slice | UI PNG alpha | 512×32 | border 16 | 1 | Thin amber glow line |
| `AST-UI-040`..`059` | Icons: pause, plan, restart, hint(Bolt), back, settings, archive, home, close, sound on, sound off, reduced motion, text size, contrast, haptics, lock, check, next arrow, skip, priority star | HUD/settings icons | UI PNG alpha | 128×128 each | centre | 1 each | Single weight 8 px rounded strokes, ivory `#F3EFE4` with 3 px `#0B0F16` outline, recognisable at 64 px |
| `AST-UI-060` | Tag badge — Food ● | Badge | UI PNG alpha | 128×128 | centre | 1 | Circle glyph on `#FF9F43` disc, ivory rim |
| `AST-UI-061` | Tag badge — Parts ▲ | Badge | UI PNG alpha | 128×128 | centre | 1 | Triangle glyph on `#4FB3FF` disc |
| `AST-UI-062` | Tag badge — Medical ✚ | Badge | UI PNG alpha | 128×128 | centre | 1 | Cross glyph on `#FF6B6B` disc |
| `AST-UI-063` | Tag badge — Keepsake ◆ | Badge | UI PNG alpha | 128×128 | centre | 1 | Diamond glyph on `#B388FF` disc |
| `AST-UI-064` | Tag badge — Machine ⚙ | Badge | UI PNG alpha | 128×128 | centre | 1 | Gear glyph on `#5CE1A6` disc |
| `AST-UI-065` | Tag badge — Energy ⚡ | Badge | UI PNG alpha | 128×128 | centre | 1 | Bolt glyph on `#FFC857` disc |
| `AST-UI-066` | Glitch badge | Badge | UI PNG alpha | 128×128 | centre | 1 | Violet-cyan zigzag motif |
| `AST-UI-067` | Power-off badge | Badge | UI PNG alpha | 128×128 | centre | 1 | Plug-off icon, slate |
| `AST-UI-068` | Deadline clock icon | Icon | UI PNG alpha | 128×128 | centre | 1 | Round kind clock with amber rim |
| `AST-UI-069` | Route-change badge | Badge | UI PNG alpha | 128×128 | centre | 1 | Twin swapped arrows |
| `AST-UI-070` | Progress bar frame | 9-slice | UI PNG alpha | 512×64 | border 24 | 1 | Recessed frame |
| `AST-UI-071` | Progress bar fill | 9-slice | UI PNG alpha | 512×64 | border 24 | 1 | Amber→gold gradient with glow |
| `AST-UI-080` | Tutorial hand | Pointer sprite | UI PNG alpha | 256×256 | tip top-centre | 1 | Soft brass robot hand, glowing fingertip |
| `AST-UI-081` | Tutorial arrow | Pointer sprite | UI PNG alpha | 256×256 | tail centre | 1 | Amber bounce arrow |
| `AST-UI-082` | Tutorial highlight ring | Ring sprite | UI PNG alpha | 384×384 | centre | 1 | Tintable ring, hollow centre |
| `AST-UI-083` | Tutorial rotate gesture | Gesture sprite | UI PNG alpha | 384×384 | centre | 1 | Circular two-arrow rotate motif |
| `AST-UI-084` | Tutorial pan gesture | Gesture sprite | UI PNG alpha | 384×384 | centre | 1 | Sideways drag arrows with fingertip |

### 6.2 Delivery Map assets (`AST-MAP-*`, 9 assets)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot / 9-slice | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-MAP-001` | Delivery Map background | SCR-MENU-02 map | IL PNG | 3840×2160 | centre | 4 region overlay states applied in-engine | Side-view cutaway of Loomhaven: Depot 9 & outer beltways → Residential Ring → Sorting Halls → Sorting Core; low contrast, room for 24 nodes |
| `AST-MAP-002` | Node solved | Room node | SPR PNG alpha | 256×256 | centre, squash 0.24 | solved | Lit lamp node, amber glow |
| `AST-MAP-003` | Node current | Room node | SPR PNG alpha | 256×256 | centre, squash 0.24 | current | Brighter amber ring, "next" notch |
| `AST-MAP-004` | Node locked | Room node | SPR PNG alpha | 256×256 | centre, squash 0.24 | locked | Dusk unlit node, lock notch |
| `AST-MAP-005` | Node finale | Room node | SPR PNG alpha | 256×256 | centre | finale | Parcel-star emblem node |
| `AST-MAP-006` | Archive marker | Archive marker | SPR PNG alpha | 128×128 | bottom-centre | 1 | Golden parcel-star |
| `AST-MAP-007` | Chapter banner plate | Chapter header | UI PNG alpha | 768×192 | border 48 | 1 per chapter tint | Empty plate (text via TMP key), bevel 6 |
| `AST-MAP-008` | Rollo map marker | Player marker | SPR PNG alpha | 192×256 | bottom-centre | 1 | Rollo with wrench-pack silhouette, amber eye |
| `AST-MAP-009` | Route-thread connector | Path segment | UI PNG alpha | 256×64 | border 32 | dim / lit (tint) | Glowing rail-thread, 9-slice tileable |

### 6.3 Character static art (`AST-CHAR-*`, 5 portraits; animation sheets are `ANM-CHAR-*` in `animation-audio.md`)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-CHAR-001` | Rollo portrait | Dialogue/story card bust | SPR PNG alpha | 512×512 | centre | 1 | Matches Rollo identity token: box body, teal apron, round amber lamp-eye, wrench-pack, red ribbon tag, shoulder dent |
| `AST-CHAR-002` | Bolt portrait | Hint popup icon | SPR PNG alpha | 256×256 | centre | 1 | Lemon drone, two rotor fins, mint scanner eye, clipboard decal |
| `AST-CHAR-003` | Pip portrait | Story card bust | SPR PNG alpha | 512×512 | centre | 1 | Round mint kitchen robot `#8FE3C0`, cupcake hat, apron pocket, teal antenna |
| `AST-CHAR-004` | Dispatcher portrait | Story card bust | SPR PNG alpha | 512×512 | centre | 1 | Round brass loudspeaker grille with two soft amber-cyan glowing eyes, ring of chute mouths behind |
| `AST-CHAR-005` | Dr. Ansel portrait | Memory card bust | SPR PNG alpha | 512×512 | centre | 1 | Tall kind engineer, patched teal work-coat `#2E8C7F`, silver hair, round brass spectacles, goggles on forehead, parcel under arm |

### 6.4 Environment assets (`AST-ENV-*`, 31 assets)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-ENV-101` | Ch1 far layer | Outer Beltways / Depot 9 backdrop | BG PNG opaque | 3840×2160 | centre, parallax 0.15 | 1 | Distant steel arches, chimneys and amber lamps in mist; low contrast ≤ 35 % sat |
| `AST-ENV-102` | Ch1 mid layer | Depot 9 & beltways | BG PNG alpha | 3840×2160 | centre, parallax 0.4 | 1 | Depot loading dock, brass pipes, hanging lamps, pulley hooks, crates |
| `AST-ENV-103` | Ch1 near layer | Pipes, gantries & crates | BG PNG alpha | 3840×2160 | centre, parallax 0.8 | 1 | Closer steel gantries and pipe runs; bottom 30 % clear for gameplay |
| `AST-ENV-104` | Ch1 foreground | Hanging chains, drifting steam | BG PNG alpha | 3840×2160 | centre, parallax 1.2 | 1 | Dark low-contrast framing ≤ 35 % opacity in centre |
| `AST-ENV-105` | Ch1 tileset | Catwalk/wall tiles | SPR sheet PNG | 768×768 (8×8 of 96) | top-left, PPU 100 | ~20 tiles: catwalk, girder wall/floor, trims | Tiles align to 96 px grid; seams invisible; 45° top-left bevel |
| `AST-ENV-201` | Ch2 far layer | Residential Ring & vault | BG PNG opaque | 3840×2160 | parallax 0.15 | 1 | Row-house roof silhouettes and dusk sky, warm windows, mint trim |
| `AST-ENV-202` | Ch2 mid layer | Row houses & Lost & Found vault | BG PNG alpha | 3840×2160 | parallax 0.4 | 1 | Numbered doors, mail slots, hanging birthday bulbs, vault shelves full of parcels |
| `AST-ENV-203` | Ch2 near layer | Doorsteps & railings | BG PNG alpha | 3840×2160 | parallax 0.8 | 1 | Doorsteps, lamp posts, parcel crates; bottom 30 % clear |
| `AST-ENV-204` | Ch2 foreground | Drifting paper tags & bulbs glow | BG PNG alpha | 3840×2160 | parallax 1.2 | 1 | Soft framing, ≤ 35 % opacity centre |
| `AST-ENV-205` | Ch2 tileset | Residential tiles | SPR sheet PNG | 768×768 | top-left | ~20 tiles | Warm stone and brass trims, 96 px grid |
| `AST-ENV-301` | Ch3 far layer | Sorting Halls depth | BG PNG opaque | 3840×2160 | parallax 0.15 | 1 | Vast hall silhouettes, alert amber/coral haze and cyan indicators |
| `AST-ENV-302` | Ch3 mid layer | Giant sorting drums & scanners | BG PNG alpha | 3840×2160 | parallax 0.4 | 1 | Rotating sorting drums, label scanners, warning beacons, conveyors everywhere |
| `AST-ENV-303` | Ch3 near layer | Dark corridor gantries & screens | BG PNG alpha | 3840×2160 | parallax 0.8 | 1 | Route-display boards with abstract arrows (no readable text), pipes; bottom 30 % clear |
| `AST-ENV-304` | Ch3 foreground | Drifting sparks & tag scraps | BG PNG alpha | 3840×2160 | parallax 1.2 | 1 | Dark framing ≤ 35 % opacity centre |
| `AST-ENV-305` | Ch3 tileset | Sorting hall tiles | SPR sheet PNG | 768×768 | top-left | ~20 tiles | Slate `#232E40` steel grating with amber/coral trims, 96 px grid |
| `AST-ENV-401` | Ch4 far layer | The Sorting Core void | BG PNG opaque | 3840×2160 | parallax 0.15 | 1 | Deep indigo `#151033` cavern with star-like embers, molten-gold horizon |
| `AST-ENV-402` | Ch4 mid layer | The great chime ring | BG PNG alpha | 3840×2160 | parallax 0.4 | dormant / awake tint | Colossal bronze ring of chute mouths and tag badges, braided cables, held parcels circling softly |
| `AST-ENV-403` | Ch4 near layer | Core pillars & chute stacks | BG PNG alpha | 3840×2160 | parallax 0.8 | 1 | Towering chute stacks with glowing lips, gold vein trims; bottom 30 % clear |
| `AST-ENV-404` | Ch4 foreground | Rising embers & parcel-tag motes | BG PNG alpha | 3840×2160 | parallax 1.2 | 1 | Dark framing ≤ 35 % opacity centre |
| `AST-ENV-405` | Ch4 tileset | Core tiles | SPR sheet PNG | 768×768 | top-left | ~20 tiles | Indigo stone with gold veins and cyan inlay, 96 px grid |
| `AST-ENV-501` | Story wash overlay | Full-screen warm wash for story cards | VFX PNG alpha | 1920×1080 | centre | 1 | Warm amber-gold `#FFD166`/`#FFE29A` edge vignette + dust motes; centre ≤ 10 % tint |
| `AST-ENV-531` | Vignette — The Jammed Morning | Story vignette (LVL-01-01 / archive) | IL PNG | 1280×720 opaque | centre | 1 | Depot 9 interior: Rollo by a belt with parcels, warm lamp light |
| `AST-ENV-532` | Vignette — Hot Soup | Story vignette (LVL-01-02 / archive) | IL PNG | 1280×720 | centre | 1 | Night-shift depot table with a steaming soup jar and a tiny lamp |
| `AST-ENV-533` | Vignette — Pip's Birthday | Story vignette (LVL-02-03 / archive) | IL PNG | 1280×720 | centre | 1 | Pip hugging a birthday parcel at a doorstep strung with warm bulbs |
| `AST-ENV-534` | Vignette — The Depot Ledger | Story vignette (LVL-02-04 / archive) | IL PNG | 1280×720 | centre | 1 | Vault wall of looping parcels and a ten-year-old letter with a loop stamp |
| `AST-ENV-535` | Vignette — The Last Engineer | Story vignette (LVL-04-03 / archive) | IL PNG | 1280×720 | centre | 1 | Dr. Ansel in his workshop tapping a small parcel, warm gold memory glow |
| `AST-ENV-536` | Vignette — The Quiet Depot | Story vignette (LVL-04-04 / archive) | IL PNG | 1280×720 | centre | 1 | Rollo, Bolt and Pip sharing a slightly squashed cake at Depot 9 |
| `AST-ENV-537` | Vignette — The Dispatcher | Story vignette (LVL-03-06 / LVL-04-05 / archive) | IL PNG | 1280×720 | centre | 1 | The great chime ring with two soft glowing eyes, warm and gentle |
| `AST-ENV-538` | Vignette — The First New Mail | Ending vignette (LVL-04-06 / archive) | IL PNG | 1280×720 | centre | 1 | Pale-gold dawn through roof hatches over Loomhaven, a small capsule rolling toward the hills, tiny parade below |
| `AST-ENV-541` | Glitch overlay texture | Screen-space glitch zigzag | VFX PNG alpha | 1920×1080 | centre | 1 | Violet-cyan soft zigzag bands and small tag-echoes at edges; centre ≤ 12 %; no strobe |
| `AST-ENV-542` | Held-mail release overlay | Ending celebration streaks | VFX PNG alpha | 1920×1080 | centre | 1 | Hundreds of tiny parcel streaks flying outward from centre along arcs; warm gold/cyan; static readable |

### 6.5 Gameplay object sprites (`AST-OBJ-*`, 26 assets; 96×96 cell sprites unless noted)

| Asset ID | Name | Purpose (OBJ type) | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-OBJ-001` | Belt — East | Conveyor belt facing E (OBJ-001/002) | SPR PNG alpha | 96×96 | centre | E | Segmented steel track with amber chevron pointing E, rivets, 45° top-left light, 4 px outline |
| `AST-OBJ-002` | Belt — West | Conveyor belt facing W | SPR PNG alpha | 96×96 | centre | W | Same track, chevrons pointing W, pre-lit for W |
| `AST-OBJ-003` | Diverter — STRAIGHT | Diverter junction (OBJ-003) | SPR PNG alpha | 96×96 | centre | STRAIGHT | Brass T-box with straight-through amber channel; shape distinct from belt |
| `AST-OBJ-004` | Diverter — TURN | Diverter junction turned down | SPR PNG alpha | 96×96 | centre | TURN | Same box with channel branching S, coral-accent lever |
| `AST-OBJ-005` | Belt lock badge | Fixed-belt lock indicator | SPR PNG alpha | 48×48 | top-right corner | 1 | Small brass bolt-lock badge pinned to a fixed belt |
| `AST-OBJ-006` | Lift cell — powered | Lift shaft cell (OBJ-004) | SPR PNG alpha | 96×96 | centre | powered | Vertical rung track with amber lift rails and side guides |
| `AST-OBJ-007` | Lift cell — power-off | Dead lift cell (power group off) | SPR PNG alpha | 96×96 | centre | off | Same cell dim, slate, with subtle plug-off icon stamp |
| `AST-OBJ-008` | Lift arrow — Up | Lift direction overlay | SPR PNG alpha | 96×96 | centre | U | Bright amber double-chevron pointing up |
| `AST-OBJ-009` | Lift arrow — Down | Lift direction overlay | SPR PNG alpha | 96×96 | centre | D | Bright amber double-chevron pointing down |
| `AST-OBJ-010` | Turntable base | Rotating platform (OBJ-005) | SPR PNG alpha | 96×96 | centre | 1 | Round brass circular platform ring with four notches on a steel socket |
| `AST-OBJ-011` | Turntable arrow overlay | Turntable direction indicator | SPR PNG alpha | 96×96 | centre | tintable, rotated in engine | Bold single amber arrow with cream tip and glow; symmetric enough to rotate cleanly |
| `AST-OBJ-012` | Tag sorter body | Tag sorting machine (OBJ-006) | SPR PNG alpha | 96×96 | centre | 1 | Arch machine with brass frame, glass scanner window, empty badge socket on top and a divert chute nub |
| `AST-OBJ-013` | Sorter divert arrow overlay | Divert direction indicator | SPR PNG alpha | 96×96 | centre | rotated for S/N | Short amber arrow pointing down by default; rotatable to N |
| `AST-OBJ-014` | Express sorter body | Priority sorter (OBJ-007) | SPR PNG alpha | 96×96 | centre | 1 | Arch machine like tag sorter but with a gold star emblem in the frame and a star socket on top |
| `AST-OBJ-015` | Destination chute — empty | Destination chute (OBJ-008) | SPR PNG alpha | 96×96 | centre | idle | Mailbox-mouth funnel in steel and brass with an empty tag plate above the mouth and a small lamp |
| `AST-OBJ-016` | Destination chute — lit | Destination chute accepting/celebrating | SPR PNG alpha | 96×96 | centre | lit | Same chute with warm amber mouth glow and lamp lit, top-left highlight stronger |
| `AST-OBJ-017` | Barrier — closed | Shutter barrier (OBJ-009) | SPR PNG alpha | 96×96 | centre | closed | Rolled steel shutter door with coral-and-brass hazard trim, fully closed |
| `AST-OBJ-018` | Barrier — open | Shutter barrier open | SPR PNG alpha | 96×96 | centre | open | Same shutter rolled up revealing a clear pass-through channel with soft amber light |
| `AST-OBJ-019` | Switch lever | Wall/floor switch (OBJ-010) | SPR PNG alpha | 96×96 | centre | 1 | Brass floor-box with a chunky ivory lever angled up, amber indicator dot |
| `AST-OBJ-020` | Jam pile | Jam obstruction (OBJ-011) | SPR PNG alpha | 96×96 | centre | 1 | Crumpled parcels, tangled ribbon tape and twisted paper jammed in a belt groove, comic not scary |
| `AST-OBJ-021` | Broken section | Broken belt section (OBJ-012) | SPR PNG alpha | 96×96 | centre | 1 | Cracked belt rail with a bent plate, tiny spark glints and hazard stripes |
| `AST-OBJ-022` | Catwalk tile | Rollo walkway (OBJ-020) | SPR PNG alpha | 96×96 | centre | 1 | Riveted steel grating walkway tile with amber edge lip, tileable horizontally |
| `AST-OBJ-023` | Girder wall/floor tile | Solid structure tile | SPR PNG alpha | 96×96 | centre | 1 | Dark riveted steel girder block with bevel and subtle panels, tileable |
| `AST-OBJ-024` | Source hatch | Package spawn hatch (OBJ-018) | SPR PNG alpha | 96×96 | centre | 1 | Small round brass hatch with amber ring and ribbon-tape trim, "origin" look |
| `AST-OBJ-025` | Parcel (generic) | Package sprite (OBJ-013..017) | SPR PNG alpha | 96×96 | bottom-centre | tintable ribbon band | Painted enamel box with squashy corners, ribbon tape and a blank tag flag (tag glyph + colour band applied in-engine), 4 px outline, soft drop shadow |
| `AST-OBJ-026` | Priority ★ marker | Priority star prop (OBJ-015) | SPR PNG alpha | 64×64 | bottom-centre | 1 | Bright gold five-point star with outline and soft glow, bounces above ★ package |

### 6.6 VFX assets (`AST-VFX-*`, 18 assets)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-VFX-001` | Delivery burst ring sheet | Chute accept burst | VFX sheet PNG | 1024×128 (8 × 128) | centre | 8 frames | Amber ring expands and dissolves into sparkles, single core peak |
| `AST-VFX-002` | Spark burst | Tintable particle | VFX PNG alpha | 256×256 | centre | tintable | Soft 4-point spark, bright centre |
| `AST-VFX-003` | Glow ring | Tintable ring (steps 1–5) | VFX PNG alpha | 256×256 | centre | tintable | Soft hollow radial ring |
| `AST-VFX-004` | Light-thread trail | Payoff ribbons | VFX PNG alpha | 256×64 | left-centre | tintable | Flowing thin thread with beads |
| `AST-VFX-005` | Steam puff sheet | Ambient/jam steam | VFX sheet PNG | 768×128 (6 × 128) | centre | 6 frames | Soft grey-ivory puffs rising and fading |
| `AST-VFX-006` | Debris puff sheet | Jam clear burst | VFX sheet PNG | 768×128 (6 × 128) | centre | 6 frames | Paper scraps, ribbon curls and dust puffing up then falling |
| `AST-VFX-007` | Confetti-tag sheet | Milestone celebration | VFX sheet PNG | 1024×128 (8 × 128) | centre | 8 frames | Tiny paper tags and petals in tag colours + gold |
| `AST-VFX-008` | Star glow sprite | ★ marker glow | VFX PNG alpha | 128×128 | centre | tintable | Soft star-shaped glow |
| `AST-VFX-009` | Glitch zigzag tile | Glitch cell overlay | VFX PNG alpha tile | 256×128 | centre | 1 | Violet-cyan zigzag line band, soft, tileable |
| `AST-VFX-010` | Glitch pulse ring | Glitch event pulse | VFX PNG alpha | 256×256 | centre | tintable | Thin double ring with small square notches |
| `AST-VFX-011` | Power-on wave ring sheet | Power restore wave | VFX sheet PNG | 1024×128 (8 × 128) | centre | 8 frames | Warm white-amber ring expanding with tiny sparks |
| `AST-VFX-012` | Lights-on sparkle sheet | Lights/birthday bulbs sparkle | VFX sheet PNG | 1024×128 (8 × 128) | centre | 8 frames | Multiple small warm star sparkles popping softly |
| `AST-VFX-013` | Memory wash overlay | Locked-memory projection | VFX PNG alpha | 1920×1080 | centre | 1 | Golden-amber edge wash with soft light-thread curls, centre mostly transparent |
| `AST-VFX-014` | Route-change arrow flash | AI event cue | VFX PNG alpha | 256×128 | centre | tintable | Twin swapped curved arrows with soft glow |
| `AST-VFX-015` | Ambient dust motes sheet | Ambient particles | VFX sheet PNG | 512×64 (8 × 64) | centre | 8 frames | Soft ivory-gold motes |
| `AST-VFX-016` | Parcel petal | Milestone petals (step 5) | VFX PNG alpha | 256×256 | centre | tintable | Small rounded paper-tag petal with notch |
| `AST-VFX-017` | Soft radial glow | Hero glow / lamp bloom | VFX PNG alpha | 256×256 | centre | tintable | Smooth radial glow, hollow-ish centre |
| `AST-VFX-018` | Cell selection highlight | Focus/selected cell frame | VFX PNG alpha | 128×128 | centre | tintable | Rounded-square outline frame with corner ticks |

### 6.7 Store and launch art (`AST-STORE-*`, 4 prompt-backed assets + captured screenshots)

| Asset ID | Name | Purpose | Rep/format | Size px | Pivot | States/variants | Acceptance check |
|---|---|---|---|---|---|---|---|
| `AST-STORE-001` | Feature graphic (Google Play) | Store listing banner | STORE PNG/JPG | 1024×500 | centre | 1 | Rollo + parcels on belts + tag glyphs + title lockup, recognisable at 320 px wide, no fake UI |
| `AST-STORE-002` | Key art / cover | Store cover + main menu backdrop | STORE PNG | 1920×1080 | centre | 1 | Rollo on Depot 9's ledge with a parcel, beltways stretching to warm city lights, calm left area |
| `AST-STORE-003` | Preview video poster | Store video thumbnail | STORE PNG | 1280×720 | centre | 1 | Same family as key art; real game scene feel, no fake gameplay |
| `AST-STORE-004` | Press kit logo | Transparent logo for press | STORE PNG alpha | 1024×512 | centre | 1 | Clean lockup, no background |
| `AST-STORE-011`..`016` | Store screenshots ×6 | Store listing screenshots | Captured from release build (real gameplay) | Platform-required (capture 1920×1080 landscape or device-native; verify current policy `POL-007/008`) | N/A | 6 compositions | **Non-generated** — captured in-game; no prompt (listed in source-only table of `asset-engine.md`); captions truthful per `release-legal.md` §3.2 |

### 6.8 Fonts (source-only; no prompt)

| Asset ID | Name | Licence | Source | Where used |
|---|---|---|---|---|
| `AST-FONT-001` | Sora (SemiBold, Regular) | SIL Open Font License 1.1 (`LIC-001`) | Google Fonts | Display/headings/titles/chapter names/emblem numbers |
| `AST-FONT-002` | Inter (Regular, SemiBold) | SIL Open Font License 1.1 (`LIC-002`) | Google Fonts | Body, UI, numbers (tabular) |

## 7. Asset production workflow

1. **Search existing project/library assets first** — Gate 2 audit found no reusable art/audio library (reuse register row `ASSETS-01`, `ORG-SIBLING-01`); all assets are new.
2. **Licence/source check** — generated originals; fonts OFL; record every sourced item in the licence register (`release-legal.md`).
3. **Generate a coherent family** from shared style constraints — every prompt embeds the five adjectives, palette hexes and 2.5D look values (§0 tokens in `asset-engine.md`).
4. **Validate silhouette, scale, perspective, palette, lighting, naming** against the acceptance check of each row.
5. **Import and inspect in the real target camera/scene** (orthographic room framing at 1080p and 21:9, including a 2-screen-wide room) — never approve from generator output alone.
6. **Animations** follow `animation-audio.md` sheet layouts and loop flags; character sheets are rendered from the 3D DCC along the fixed side view.
7. **Review against acceptance check**; log rejected work and fixes in the QA notes.
8. **Replace every `TEMP-ASSET` placeholder** before beta; none ship in release.

## 8. Budgets, compression and import standard

- **Texture budgets (ASM):** UI atlas ≤ 8 MB, Map atlas ≤ 16 MB, per-chapter ENV layers ≤ 24 MB compressed, OBJ+VFX shared atlas ≤ 12 MB, CHAR sheets ≤ 10 MB; total texture memory budget owned by `technical-plan.md` (≤ 160 MB on low-end Android).
- **Compression:** mobile ASTC 6×6 (UI/VFX), ASTC 8×8 acceptable for large backgrounds; desktop BC7; no alpha-less PNG over 2048 px shipped raw.
- **Resolution targets:** backgrounds authored at 4K and downscaled for 1080p; sprites authored at 2× (192 px cells for 96 px grid) for crisp 150 % and high-DPI devices.
- **Source files:** layered sources (PSD/Krita or DCC scenes + sprite sheets) kept in `ArtSource/` outside `Assets/`; export presets recorded with the asset.
- **Web build budget:** `N/A — no web/portal target at launch (ASM-002); verify portal build-size policy via POL if a web target is later added`.
- **Placeholder policy:** prototype uses `TEMP-ASSET-001..020` grey-box sprites (see `test-notes.md`); mapping: `TEMP-ASSET-001→AST-OBJ-001/002`, `002→AST-ENV-101..105`, `003→AST-CHAR-001 (Rollo greybox)`, `004→AST-OBJ-015/016`, `005→AST-OBJ-025 (parcel)`, `006→AST-OBJ-020/021`, etc. Final mapping table in `test-notes.md` §5.

## 9. Acceptance checklist

- [x] Art direction (pillars, 5 adjectives, 6 reference images in words, shape/lighting rules, per-chapter look) is defined (§1).
- [x] Every asset has the full contract fields and an acceptance check (§5–§6; prompts in `asset-engine.md`).
- [x] 3D fields (mesh/rig/LOD/collision) explicitly `N/A at runtime` with reason (2.5D pre-rendered sprites); 2D fields (pivots, slicing/atlas, import) present (§5 header, §6).
- [x] 2.5D look chosen → every rule in §3 is specified and applied to all visual assets; ≥ 3 background layers + 1 foreground layer exist per chapter (far/mid/near/foreground = 16 ambient layer assets).
- [x] Naming, atlas, compression and import standards are specified (§5, §8).
- [x] Every asset is reused/configured before generating new — Gate 2 reuse register records no reusable asset library; all new.
- [x] Every `TEMP-ASSET` has a replacement plan and none ship in release (§8; mapping in `test-notes.md`).
- [x] Visual reward colours reference `references/game-feel-and-reward.md` (tag kit §4; reward colours in `reward-map.md` §1; `AST-VFX-002/003/004/007/016` prompts repeat them in `asset-engine.md`).

**Compliance note:** All prompts in `asset-engine.md` repeat the 2.5D look rules and avoid existing IP, gambling imagery, text baked into art, and misleading store visuals. Asset IDs are registered in `registers/id-registry.md` and traced in `registers/traceability.csv`. 3D runtime fields are N/A by documented design (hybrid 2.5D sprites), not omitted.
