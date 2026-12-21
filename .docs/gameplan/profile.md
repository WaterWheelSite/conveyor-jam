# Game Profile — Conveyor Jam — The Last Delivery

Schema: `schemas/game-profile.schema.json`
Profile version: 1.0 (Gate 1) · Date: 2026-12-21

## Identity
- Working title: **Conveyor Jam — The Last Delivery**
- One-line concept: A story-driven 2.5D side-scrolling conveyor-routing puzzle adventure in which Rollo, a tiny maintenance robot in a forgotten automated delivery city, re-routes belts, repairs jams, orders priorities and delivers packages that carry people's stories — while uncovering who is deliberately sending certain packages astray.
- Source material / reference: User brief "Conveyor Jam — The Last Delivery" (FACT-USER, 2026-12-21). No other source material supplied.
- Repository: `WaterWheelSite/conveyor-jam` (private, created 2026-12-21; DEC-003). No pre-existing repo for this game existed in the organisation: 72 org repos checked; the only similarly named repo, `conveyor-chaos`, is a different game (platformer/timing factory-car title), so a new repo was created (FACT-PROJECT).
- Profile version: 1.0
- Status: design signed off (Gate 1 profile complete; Gate 3 design complete 2026-12-21; user confirmed defaults — DEC-017; prototype build pending — OQ-012)

## Experience

### Player Needs Profile (owner: `references/player-experience-principles.md`)
- Primary player types: **mastery seeker** (reading a moving network and finding the satisfying routing order) and **explorer** (who sent this package, who is waiting for it, what happened in this city, who is controlling the system).
- Secondary player types: **narrative-immersed / caring player** (relatedness with recipients and with Rollo, who grows a personality through the deliveries) and **builder/optimiser** (efficient multi-package routing and priority calls).
- Top three needs served:
  1. **Competence** — routing several packages through a living conveyor network and getting every one home on time (Research: self-determination; Heuristic: flow).
  2. **Curiosity** — the mystery of the packages that were never supposed to arrive and who is changing destinations (Heuristic).
  3. **Relatedness / care** — each delivery is for a character who matters; Rollo's personality grows from the people he serves (Limited/Heuristic: narrative transportation).
- Needs intentionally not targeted: competitive leaderboards/social comparison, FOMO or streak pressure, gambling-style variable rewards, spending-driven status, twitch reflex mastery.
- Why this player chooses this game: the conveyor-routing puzzle is the mechanic, but every package is a small story with a destination that matters — "sorting satisfaction" plus emotional payoff. It is a living system you tame, not a grid you fill.
- Thank You Test sentence: *"The player will be glad tomorrow that they played because each room gave them a fair, readable routing puzzle that clicked into place, each delivery felt like helping a real character, and they could stop at a clean point after any room with no pressure to spend or hurry."* (`ETH`, re-checked in `ethics-audit.md`)

### Core experience
- Player fantasy: You are Rollo — a tiny maintenance robot holding a whole city's deliveries together — the one who reroutes the belts, clears the jams and makes sure the birthday parcel, the medicine and the locked memory reach the people (or robots) who have been waiting for them.
- Player promise: *"Every package has a destination. Every destination has a story. And some deliveries were never meant to be forgotten."* A living conveyor network you control, where every correct delivery reveals a piece of the city and of Rollo himself.
- Core action: Read the moving network (packages, belt directions, jams, switches, deadlines), then change directions, clear jams, flip switches/mechanisms and set priorities so every required package reaches its correct destination in time.
- Core rule: Packages move only along conveyor belts in their current direction, one cell per simulation tick. Belt directions, switches, elevators, rotating platforms, sorting machines and jams determine each package's path; every required package must reach its matching destination before its deadline (if it has one). Delivering a Special Package triggers its authored environmental interaction and story beat. (ASM-007/008; full rule set owned by `mechanics.md` / `simulation.md`)
- Core loop: **Read** the room (packages, recipients/destinations, belt paths, jams, deadlines) → **Plan** the route/order → **Act** (rotate belt segments, dispatch Rollo to repair a jam/broken section, flip switches, raise elevators, rotate platforms, set sorting machines, set package priority) → **Simulate** (packages move, sorting happens, deadline meters tick) → **Consequence** (package delivered with story beat + world change, or a deadline missed / package lost → gentle retry) → **Next decision** (next package, next room).
- Win condition: Room — all required packages delivered to their correct destinations (within their deadlines where present) and, where applicable, required jams repaired / systems restored. Chapter — all rooms solved plus chapter-closing story beat. Game — Chapter 4's central delivery system room solved and the truth about the misdirected packages revealed in the ending.
- Fail condition: A room fails only when a required delivery deadline expires before its package arrives, or a priority package is misrouted into an irrecoverable sink (e.g. wrong chute) where the room defines that as failure. Failure opens a gentle Retry overlay; Retry restarts in ≤ 1 s with no lives, no currency and no penalty. (ASM-007; confirm timer strictness in OQ-010.)
- Session length (target): 10–20 minutes = 2–5 rooms plus one story package beat (ASM-006).
- Intended emotional / cognitive experience: focused "routing groove" (calm concentration, satisfying clicks and flows) → small panic-and-relief when a deadline is tight → warmth when a package reaches someone who has been waiting → growing curiosity and unease about the packages that were never supposed to arrive → resolve and compassion in Chapter 4.
- Natural stopping point: the end of every solved room (delivery complete overlay, package story card saved to the Delivery Archive, next room preview) and the end of every chapter (story beat).

## Classification (keep axes separate)

| Axis | Value | Source |
|---|---|---|
| Experience / genre (primary) | puzzle | FACT-USER ("Puzzle Adventure") |
| Secondary genre influences | adventure, narrative | FACT-USER ("Story-Driven", "Adventure") |
| Session model | level session, grouped into chapter sittings | ASM-006 |
| Content structure | 4 chapters containing handcrafted rooms (levels) | FACT-USER (4 chapters); ASM-005 |
| Dimension | 2.5D | FACT-USER |
| Camera | side-scrolling side view; horizontal follow/scroll across multi-screen rooms, perspective/parallax staging with cinematic transitions | FACT-USER ("side-scrolling"); ASM-008 |
| Art style | stylised 3D-styled robot character in layered industrial environments; animated conveyors, expressive package designs | FACT-USER |
| Asset representation | hybrid: 3D-styled pre-rendered robot/mechanism/prop sprites on layered 2D side-view stage planes with animated belts and glow/VFX | ASM-015 |
| Interaction model | tap/select/rotate belt segments and mechanisms; repair jams; set package priority; Rollo interacts with walkways/jam sites | FACT-USER; ASM-010 (OQ-004) |
| Narrative model | character-led linear cinematic (chapter beats + per-package story cards), environmental storytelling through packages | FACT-USER; ASM-011 |
| Complexity | layered (direction control → jam repair → multi-package routing → priority/deadlines → switches/elevators/rotating platforms/sorting machines → special packages & Central-AI reroutes) | FACT-USER |
| Platform | mobile first (iOS + Android, landscape, touch); secondary desktop (Windows/macOS) mouse + keyboard | ASM-002 (OQ-001) |
| Input | touch; mouse + keyboard | ASM-002 |
| Business model | premium one-off purchase; no ads, no IAP, no live ops | ASM-003 (OQ-002) |
| Production scale | small (small team, ~24 rooms) | ASM-005, ASM-014 |
| Preset (Prototype / Standard / Full) | **Standard** | ASM-001; confirmed by user 2026-12-21 (DEC-017) |

## Audience and constraints
- Intended audience / age band: 13+ teen and adult puzzle-adventure players; content family-safe, reading age 11+ (ASM-004; OQ-008). Not designed for young children in this package.
- Age / safety considerations: industrial setting with machinery, sirens/beacons and gentle deadline tension; no gore, no violence, no horror, no chat or user-generated content. Photosensitivity from alarm beacons/glitch effects is a P0 safety consideration (REQ-017). No purchases in-game under ASM-003.
- Accessibility needs: timers and deadlines must be pauseable and readable (larger/shape-coded meters); colour-blind-safe coding for packages/destinations/priorities (colour never the only signal — shape/icon/pattern/letter); photosensitivity-safe flash limits; reduced-motion mode for conveyor/belt motion, camera scroll and glitch effects; full sound-off play (visual jam/deadline/alert cues, subtitles); text-size 150%; ≥ 48 dp touch targets; high contrast; screen-reader labels on menus and HUD. Exact measurable rules owned by `accessibility-localization.md`.
- Team / skills: small team — 1 game designer, 1 Unity programmer, 1–2 artists (2.5D/3D stylised), contract composer/SFX (ASM-014; OQ-006).
- Time / budget constraints: 12–16 weeks to content-complete for Standard scope (ASM-014; OQ-006).
- Technical constraints: Unity (URP 2D Renderer/2.5D lighting); **deterministic discrete-tick conveyor simulation** on a grid within one side-view gameplay plane (frame-rate independent, replayable, solver-validated); rooms up to 3 screens wide with horizontal camera scroll; mobile memory/GPU budgets; save/resume; all content data-driven and solvability-checked (ASM-008; full budgets owned by `technical-plan.md`).
- Reuse opportunities: FACT-PROJECT — the `WaterWheelSite` organisation hosts `game-dev-unity-skills` (shared Unity game-dev knowledge, research and skill copies) and `unity-publishing-pipeline` (build-once publish-everywhere build/release orchestrator for Unity casual games); sibling game repos (`conveyor-chaos`, `laser-escape`, etc.) are design-package document repos, not reusable code or art libraries. None inspected in detail yet; both org tooling repos are Gate 2 reuse candidates. No local project assets exist beyond this package.

## Experience Hypothesis
"For curious puzzle-adventure players aged 13+ who enjoy satisfying systems and warm stories, Conveyor Jam — The Last Delivery delivers the feeling of being a tiny maintenance robot who keeps a whole city's packages — and the people behind them — moving, through reading and re-routing a living conveyor network, repairing jams, managing priorities and uncovering why certain packages were never meant to arrive, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal of each of the first two rooms unaided, at least 4 of 5 can explain without prompting that packages carry stories/recipients that made them care what they delivered, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

## Risks and unknowns
- The one thing that must be fun: **the routing groove** — reading several packages moving on a living conveyor network and finding the right belt/switches/order so everything lands on its correct destination, *plus* the emotional click when the delivered package turns out to belong to someone who was waiting. If routing feels like chaotic whack-a-mole or the deliveries feel anonymous, the game fails.
- Largest design risk: deadlines and simultaneous packages turn a readable puzzle into chaotic or stressful trial-and-error; or the story-package beats interrupt the flow and feel bolted on. (RSK-001, RSK-002, RSK-004, RSK-011)
- Largest technical risk: a deterministic tick-based conveyor simulation with multiple packages, junctions, sorting machines, elevators, rotating platforms, jams, deadline timers and the "damaged package" unpredictable state — remaining deterministic, solver-validatable and performant on mobile. (RSK-006, RSK-007)
- Assumptions (`ASM`): ASM-001..ASM-016 (see `registers/assumptions.md`).
- Open questions (`OQ`): OQ-001..OQ-012 (see `registers/open-questions.md`).

Key assumptions summary:
- ASM-001 Standard preset · ASM-002 mobile landscape + desktop · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4 chapters × 6 rooms = 24 rooms · ASM-006 session 10–20 min · ASM-007 deterministic-tick rooms with authored deadlines and gentle free retry · ASM-008 fixed discrete-tick grid simulation, rooms up to 3 screens wide · ASM-009 colour + shape/symbol/name coding for packages and priorities; ≤ 4 concurrent packages · ASM-010 hybrid control (tap belts/mechanisms + Rollo repair/walkway interaction) · ASM-011 single authored ending + epilogue · ASM-012 no voice-over, robot chirps + text · ASM-013 English-only launch · ASM-014 small team, 12–16 weeks · ASM-015 hybrid 3D-styled pre-rendered sprites on layered 2.5D industrial stage · ASM-016 Rollo's personality develops through the Delivery Archive and story entries (narrative, not currency/upgrades).

## Smallest prototype
- Smallest prototype that tests the fun and the two risks: a Unity 2.5D greybox vertical slice of **1 wide room (≈ 2 screens, ~4–6 minutes) plus one story moment**, using placeholder art (`TEMP-ASSET`) and one representative package-story payoff:
  - **Room P1 ("First Breakdown"):** a small conveyor network with one belt-junction whose direction the player toggles, two packages (a food parcel and a medicine box) that must reach two matching destination bins, one physical jam on a belt section that Rollo must repair (tap to dispatch / hold to repair), and one time-sensitive system: the medicine package must arrive before its visible backup-power meter empties. Tests direction control, jam repair, multi-package routing, one priority/deadline decision, pause/planning, retry.
  - **Story beat in P1:** when the birthday parcel / medicine box is delivered, the recipient (a small waiting robot) reacts, a short 2-line story card appears, the room lighting warms and the Delivery Archive records the package story. Tests the twist comprehension criterion.
  - Includes the full minimal flow: room load, brief pre-room card, gameplay with pause/planning, fail → gentle Retry overlay, win → room-complete summary with package story card, back to map, settings with pause-timer/reduced-motion/sound-off options.
- Success criteria (see `references/quality-gates-and-validation.md` Gate 4; all thresholds `ASM`):
  - ≥ 4 of 5 target players understand the goal of the room unaided (observation, not prompting).
  - ≥ 4 of 5 want to play the next room.
  - Median enjoyment ≥ 4/5; median perceived fairness ≥ 4/5.
  - ≥ 4 of 5 can explain, unprompted, that the packages are for someone / carry a story they cared about (package-story comprehension — added criterion for this game).
  - Zero crashes, zero P0 blockers; input-to-feedback ≤ 100 ms observed/measured on the minimum target device class.
- Test method: moderated think-aloud playtest with 5 target players (13+, puzzle/adventure players), observation notes + 5-point enjoyment/fairness scale + short free-recall questions about the packages and roll of priorities; participant consent, guardian consent for minors, no personal data stored (`test-notes.md`).
