# GAME-DESIGN — Conveyor Jam — The Last Delivery

## 0. Document control

| Item | Value |
|---|---|
| Game title | **Conveyor Jam — The Last Delivery** |
| Slug | `conveyor-jam` |
| Repository | `https://github.com/WaterWheelSite/conveyor-jam` (private, branch `main`) |
| Output root | `C:\Work\conveyor-jam\.docs\gameplan\` |
| Preset | **Standard** (ASM-001; default rule, unconfirmed — OQ-003) |
| Package version | 0.1.0 (Gate 1 — Profile) |
| Date | 2026-12-21 |
| Mode | Checkpointed — stopped at Checkpoint 1 awaiting user `"continue"` |
| Source material | User brief "Conveyor Jam — The Last Delivery" (FACT-USER) |
| Evidence labels | `FACT-USER`, `FACT-PROJECT`, `MEASURED`, `ASM`, `PROPOSAL`, `DEC`, `OQ`, `RSK` (+ psychology strength Research / Limited / Heuristic) |
| Owning files | This file is rebuilt from the section files after every gate/batch; section files own their rules, this file is the single master snapshot. |

**Build state:** Gate 1 (Understand) complete. Gates 2–6 not started. Only Gate 1 deliverables exist; planned deliverables are listed in `deliverable-manifest.md` and `PROGRESS.md` and are not created as empty files.

---

## 1. Game Profile (owner: `profile.md`)

### 1.1 Identity
- **Working title:** Conveyor Jam — The Last Delivery
- **One-line concept:** A story-driven 2.5D side-scrolling conveyor-routing puzzle adventure in which Rollo, a tiny maintenance robot in a forgotten automated delivery city, re-routes belts, repairs jams, orders priorities and delivers packages that carry people's stories — while uncovering who is deliberately sending certain packages astray.
- **Source material:** User brief (FACT-USER, 2026-12-21).
- **Repository:** No existing Conveyor Jam repo in `WaterWheelSite` (72 repos checked, FACT-PROJECT) — the only similar name, `conveyor-chaos`, is a different game — so `WaterWheelSite/conveyor-jam` was created private (DEC-003).
- **Status:** profile (Gate 1)

### 1.2 Player Needs Profile
- **Primary player types:** mastery seeker (reading a moving network and finding the satisfying routing order) and explorer (who sent this package, who is waiting for it, what happened in this city, who is controlling the system).
- **Secondary player types:** narrative-immersed/caring player (relatedness with recipients and with Rollo, who grows a personality through the deliveries) and builder/optimiser (efficient multi-package routing and priority calls).
- **Top three needs served:**
  1. **Competence** — routing several packages through a living conveyor network and getting every one home on time (Research: self-determination; Heuristic: flow).
  2. **Curiosity** — the mystery of the packages that were never supposed to arrive and who is changing destinations (Heuristic).
  3. **Relatedness / care** — each delivery is for a character who matters; Rollo's personality grows from the people he serves (Limited/Heuristic: narrative transportation).
- **Needs intentionally not targeted:** competitive leaderboards/social comparison, FOMO or streak pressure, gambling-style variable rewards, spending-driven status, twitch reflex mastery.
- **Why this player chooses this game:** a living conveyor system to tame ("sorting satisfaction") plus the emotional payoff that every package is a small story with a destination that matters.
- **Thank You Test sentence:** *"The player will be glad tomorrow that they played because each room gave them a fair, readable routing puzzle that clicked into place, each delivery felt like helping a real character, and they could stop at a clean point after any room with no pressure to spend or hurry."*

### 1.3 Experience
| Field | Value |
|---|---|
| Player fantasy | You are Rollo — a tiny maintenance robot holding a whole city's deliveries together — the one who reroutes the belts, clears the jams and makes sure the birthday parcel, the medicine and the locked memory reach the people (or robots) who have been waiting for them. |
| Player promise | *"Every package has a destination. Every destination has a story. And some deliveries were never meant to be forgotten."* A living conveyor network you control, where every correct delivery reveals a piece of the city and of Rollo himself. |
| Core action | Read the moving network (packages, belt directions, jams, switches, deadlines), then change directions, clear jams, flip switches/mechanisms and set priorities so every required package reaches its correct destination in time. |
| Core rule | Packages move only along conveyor belts in their current direction, one cell per simulation tick. Belt directions, switches, elevators, rotating platforms, sorting machines and jams determine each package's path; every required package must reach its matching destination before its deadline (if it has one). Delivering a Special Package triggers its authored environmental interaction and story beat. (ASM-007/008; full rules owned by `mechanics.md` / `simulation.md` from Gate 3.) |
| Core loop | **Read** (packages, destinations, belt paths, jams, deadlines) → **Plan** route/order → **Act** (rotate belt segments, dispatch Rollo to repair a jam/broken section, flip switches, raise elevators, rotate platforms, set sorting machines, set package priority) → **Simulate** (packages move, sorting happens, deadline meters tick) → **Consequence** (delivered package with story beat + world change, or missed deadline / lost package → gentle retry) → **Next decision**. |
| Win condition | Room: all required packages delivered to correct destinations (within deadlines where present) and required repairs/systems restored → room complete. Chapter: all rooms solved + chapter-closing story beat. Game: Chapter 4 central delivery system room solved and the truth about the misdirected packages revealed in the ending. |
| Fail condition | Room fails only when a required delivery deadline expires before its package arrives, or a priority package is misrouted into an irrecoverable sink where the room defines that as failure. Failure opens a gentle Retry overlay; Retry restarts in ≤ 1 s with no lives, no currency, no penalty. (ASM-007; confirm timer strictness in OQ-010.) |
| Session length (target) | 10–20 min = 2–5 rooms + one story package beat (ASM-006) |
| Intended emotional / cognitive experience | Focused "routing groove" (calm concentration, satisfying flows) → small panic-and-relief near tight deadlines → warmth when a package reaches someone who has been waiting → growing curiosity and unease about the packages never supposed to arrive → compassion in Chapter 4. |
| Natural stopping point | End of every solved room (delivery complete overlay, package story card saved to the Delivery Archive, next-room preview) and end of every chapter (story beat). |

### 1.4 Classification (axes separate)

| Axis | Value | Source |
|---|---|---|
| Experience / genre (primary) | puzzle | FACT-USER |
| Secondary genre influences | adventure, narrative | FACT-USER |
| Session model | level session, grouped into chapter sittings | ASM-006 |
| Content structure | 4 chapters containing handcrafted rooms (levels) | FACT-USER; ASM-005 |
| Dimension | 2.5D | FACT-USER |
| Camera | side-scrolling side view; horizontal follow/scroll across multi-screen rooms, perspective/parallax staging with cinematic transitions | FACT-USER; ASM-008 |
| Art style | stylised 3D-styled robot character in layered industrial environments; animated conveyors, expressive package designs | FACT-USER |
| Asset representation | hybrid: 3D-styled pre-rendered robot/mechanism/prop sprites on layered 2D side-view stage planes with animated belts and glow/VFX | ASM-015 |
| Interaction model | tap/select/rotate belt segments and mechanisms; repair jams; set package priority; Rollo interacts with walkways/jam sites | FACT-USER; ASM-010 (OQ-004) |
| Narrative model | character-led linear cinematic (chapter beats + per-package story cards), environmental storytelling through packages | FACT-USER; ASM-011 |
| Complexity | layered (direction control → jam repair → multi-package routing → priority/deadlines → switches/elevators/rotating platforms/sorting machines → special packages & Central-AI reroutes) | FACT-USER |
| Platform | mobile first (iOS/Android, landscape, touch); secondary desktop (Windows/macOS) mouse + keyboard | ASM-002 (OQ-001) |
| Input | touch; mouse + keyboard | ASM-002 |
| Business model | premium one-off purchase; no ads, no IAP, no live ops | ASM-003 (OQ-002) |
| Production scale | small (small team, ~24 rooms) | ASM-005, ASM-014 |
| Preset | **Standard** | ASM-001 (OQ-003) |

### 1.5 Audience and constraints
- **Audience / age band:** 13+ teen and adult puzzle-adventure players; family-safe content; reading age 11+ (ASM-004; OQ-008).
- **Age / safety:** industrial setting with machinery, sirens/beacons and gentle deadline tension; no gore, violence, horror, chat or UGC. Photosensitivity from alarm beacons/glitch effects is a P0 safety consideration (REQ-017).
- **Accessibility needs:** pauseable readable deadline meters; colour-blind-safe package/destination/priority coding (colour never sole signal); photosensitivity flash limits; reduced-motion mode for belt motion/camera scroll/glitch; full sound-off play; subtitles; 150 % text; ≥ 48 dp touch targets; high contrast; screen-reader labels. Measurable rules owned by `accessibility-localization.md`.
- **Team / skills:** small team — 1 designer, 1 Unity programmer, 1–2 artists, contract composer/SFX (ASM-014; OQ-006).
- **Time / budget:** 12–16 weeks to content-complete at Standard scope (ASM-014; OQ-006).
- **Technical constraints:** Unity (URP 2D Renderer/2.5D lighting); deterministic discrete-tick conveyor simulation on a grid within one side-view gameplay plane; rooms up to 3 screens wide with horizontal camera scroll; mobile memory/GPU budgets; save/resume; data-driven, solvability-checked rooms (ASM-008, ASM-002).
- **Reuse opportunities:** FACT-PROJECT — org repos `WaterWheelSite/game-dev-unity-skills` and `WaterWheelSite/unity-publishing-pipeline` are Gate 2 reuse candidates (not yet inspected in detail). Sibling game repos are design-package document repos, not code/art libraries. No local project assets exist yet.

### 1.6 Experience Hypothesis
> "For curious puzzle-adventure players aged 13+ who enjoy satisfying systems and warm stories, Conveyor Jam — The Last Delivery delivers the feeling of being a tiny maintenance robot who keeps a whole city's packages — and the people behind them — moving, through reading and re-routing a living conveyor network, repairing jams, managing priorities and uncovering why certain packages were never meant to arrive, and succeeds if, in a prototype playtest with 5 target players, at least 4 of 5 understand the goal of each of the first two rooms unaided, at least 4 of 5 can explain without prompting that packages carry stories/recipients that made them care what they delivered, at least 4 of 5 want to play the next room, median enjoyment is at least 4/5 and median perceived fairness is at least 4/5, with zero crashes or P0 blockers."

### 1.7 Risks and unknowns
- **The one thing that must be fun:** the routing groove — reading several packages moving on a living conveyor network and finding the right belt/switch/order so everything lands correctly, plus the emotional click when the delivered package belongs to someone who was waiting.
- **Largest design risk:** deadlines and simultaneous packages turn a readable puzzle into chaotic or stressful trial-and-error, or the story-package beats interrupt the flow and feel bolted on (RSK-001, RSK-002, RSK-004, RSK-011).
- **Largest technical risk:** a deterministic tick-based conveyor simulation with multiple packages, junctions, sorting machines, elevators, rotating platforms, jams, deadline timers and the "damaged package" unpredictable state — remaining deterministic, solver-validatable and performant on mobile (RSK-006, RSK-007).
- **Assumptions:** ASM-001..ASM-016. **Open questions:** OQ-001..OQ-012.

### 1.8 Smallest prototype
- **Slice:** Unity 2.5D greybox, 1 wide room (≈ 2 screens, ~4–6 min) + one story moment, placeholder art (`TEMP-ASSET`):
  - **P1 "First Breakdown":** one belt-junction whose direction the player toggles; two packages (food parcel, medicine box) to matching destination bins; one physical jam on a belt that Rollo must repair (tap-dispatch/hold); one time-sensitive system (medicine before its visible backup-power meter empties). Tests direction control, jam repair, multi-package routing, one priority/deadline decision, pause/planning, gentle retry.
  - **Story beat in P1:** delivering the parcel to its waiting recipient (a small waiting robot) triggers a reaction, a 2-line package story card, a warm lighting change and a Delivery Archive record — tests the package-story comprehension criterion.
  - Full minimal flow: room load, pre-room card, gameplay + pause/planning, fail → gentle Retry overlay, win → room complete with package story card, back to map, settings (pause-timer/reduced-motion/sound-off).
- **Success criteria (ASM thresholds, Gate 4):** ≥ 4/5 understand room goal unaided; ≥ 4/5 want to play the next room; median enjoyment ≥ 4/5; median fairness ≥ 4/5; **≥ 4/5 explain unprompted that packages are for someone / carry a story they cared about**; zero crashes/P0; input-to-feedback ≤ 100 ms on minimum device class.
- **Test method:** moderated think-aloud playtest with 5 target players (13+), observation notes + 5-point scales + free-recall questions about packages and priorities; consent, no personal data stored.

---

## 2. Module Activation Report (owner: `module-activation.md`)

Preset: **Standard** · ACTIVE: **19** · NOT APPLICABLE: **4** · BLOCKED: **0**

| Module | Status | Reason |
|---|---|---|
| Game understanding and profile | ACTIVE | Core; Gate 1 profile, hypothesis, classification |
| Mechanics and interaction | ACTIVE | Core; direction control, jam repair, priority/deadlines, multi-package routing, mechanisms, special packages, controls, win/fail/retry, tutorial, hints |
| UI and screens | ACTIVE | Title, chapter/delivery map, HUD with deadline meters & priority selector, pause/planning, retry, settings, Delivery Archive, hints, room-complete summary |
| Player experience | ACTIVE | Always loaded; needs and Psych Rationale |
| Prototype and validation | ACTIVE | Always loaded; Gate 4 5-player pass test |
| Reuse audit | ACTIVE | Always loaded; org repos `game-dev-unity-skills`, `unity-publishing-pipeline` are Gate 2 candidates |
| Technical architecture | ACTIVE | Unity 2.5D, deterministic tick simulation, data-driven rooms, save, budgets |
| Art and asset pipeline | ACTIVE | 2.5D industrial style, 3D-styled robot, layered environments, animated belt art, expressive packages |
| QA and playtesting | ACTIVE | Solver/replay, determinism, deadline fairness, edge cases, a11y passes, playtest records |
| Accessibility and localization | ACTIVE | Pauseable readable timers, colour-blind package/priority codes, photosensitivity, reduced motion, sound-off, subtitles, 150% text |
| Ethics | ACTIVE | Always loaded; Standard full `EQ-01`..`EQ-21` audit + Thank You Test |
| Game feel and reward | ACTIVE | Always loaded; feedback ladder, colour combo, reward map, emotional arc |
| Level and content design | ACTIVE | 4 chapters of handcrafted rooms, curve, mechanic matrix, 5–10 sample rooms (Standard) |
| Narrative and world | ACTIVE | Rollo, package stories, missing people, Central AI, Chapter 4 reveal, ending |
| Progression and economy | NOT APPLICABLE | No currency, upgrades, shops or resource decisions; linear chapter/room unlock owned by `levels.md`; Rollo's personality is narrative only (ASM-016) |
| Simulation and systems | ACTIVE | Conveyor network system model: discrete ticks, belt movement, multi-package transit, junctions/sorting machines, jams, elevators, rotating platforms, switches, deadlines, authored Central-AI reroute schedules (`simulation.md`) |
| AI and procedural systems | NOT APPLICABLE | All 24 rooms handcrafted; the Central AI is authored as scripted systemic schedules inside `simulation.md`, not an adaptive opponent; no procedural generation |
| Animation and audio | ACTIVE | Rollo/robot animations, belt loops, package motion, mechanism motion, VFX, camera, ambience/adaptive music, SFX, haptics |
| Monetization and live ops | NOT APPLICABLE | Assumed premium one-off (ASM-003, OQ-002); no ads, IAP, events or live ops. Activate if OQ-002 changes |
| Retention | NOT APPLICABLE | Story-driven premium adventure; no daily loop, streaks or notifications requested. Activate if user asks |
| Analytics and privacy | ACTIVE | Standard: minimal consent-gated funnel to validate difficulty, deadline fairness and pacing; no PII |
| Release and legal | ACTIVE | Standard checklist: store copy, age rating, privacy, licences, production plan |
| Asset prompts | ACTIVE | Mandatory `asset-engine.md`, every asset, in batches, zero missing prompts |

Multiplayer / networking / social: not requested; no module exists in this skill; none designed.

---

## 3. Requirements snapshot (owner: `registers/requirements.md`)

Gate 1 skeleton: 25 requirements (`REQ-001`..`REQ-025`), all P0 except `REQ-011`, `REQ-013`, `REQ-014` (P1), all status **Draft**; confirmed/expanded in Gate 3.

| REQ | Statement (short) | Priority |
|---|---|---|
| REQ-001 | Deterministic tick conveyor simulation (same state + inputs → same result, frame-rate independent) | P0 |
| REQ-002 | Direction control: change belt directions to route packages | P0 |
| REQ-003 | Jam repair: physical obstructions and broken sections block/disrupt; player repairs | P0 |
| REQ-004 | Package priority and visible deadlines/power meters; time-sensitive packages must arrive in time | P0 |
| REQ-005 | Multi-package simultaneous routing to each package's correct destination | P0 |
| REQ-006 | Mechanical interaction: switches, elevators, rotating platforms, sorting machines | P0 |
| REQ-007 | Special Packages trigger unique authored environmental interactions on delivery | P0 |
| REQ-008 | Explicit win/fail; gentle instant free Retry; no lives/currency/penalty | P0 |
| REQ-009 | 4 chapters in order (First Breakdown → Lost Deliveries → The Wrong Destination → Return to Sender); sequential unlock | P0 |
| REQ-010 | Every room contributes to story/package/character/world/mystery/Rollo/progression | P0 |
| REQ-011 | Central AI: Chapter 3 active reroute schedules, hidden truth; Chapter 4 reveal | P1 |
| REQ-012 | Teach each new mechanic before testing/combining it | P0 |
| REQ-013 | Free truthful hint/assist system in every room | P1 |
| REQ-014 | Delivery Archive stores/replays package stories and Rollo's personality entries | P1 |
| REQ-015 | Story beats cover 4 chapters incl. Chapter 4 central system + reveal + ending | P0 |
| REQ-016 | Colour never sole signal; shape/symbol/name backups; colour-blind mode | P0 |
| REQ-017 | Photosensitivity flash limits + reduced-motion alternatives | P0 |
| REQ-018 | Sound-off play complete; on-screen text; visual audio equivalents | P0 |
| REQ-019 | Pause/planning pauses simulation and deadlines; readable timers | P0 |
| REQ-020 | Save/resume persistence; corrupt-save fallback | P0 |
| REQ-021 | Performance budgets met on minimum device incl. multi-package rooms | P0 |
| REQ-022 | No ads/IAP/purchase prompts/paid randomness (ASM-003) | P0 |
| REQ-023 | Consent-gated, PII-free analytics | P0 |
| REQ-024 | Every room validated and solvable; hints match solver; samples match doc | P0 |
| REQ-025 | Special/damaged package behaviour deterministic, authored, readable | P0 |

---

## 4. Assumptions snapshot (owner: `registers/assumptions.md`)

16 open assumptions: ASM-001 Standard preset · ASM-002 mobile landscape first + desktop secondary · ASM-003 premium one-off · ASM-004 audience 13+ · ASM-005 4×6 = 24 rooms (2–5 min each) · ASM-006 session 10–20 min · ASM-007 deterministic-tick rooms with authored deadlines, pause/planning and gentle instant free retry · ASM-008 fixed discrete tick (250 ms) grid simulation, rooms 1–3 screens wide with horizontal scroll · ASM-009 colour + shape/symbol/name coding, ≤ 4 concurrent packages · ASM-010 hybrid control (tap belts/mechanisms + Rollo repair/walkway interaction) · ASM-011 single authored ending + epilogue · ASM-012 no voice-over, robot chirps + text · ASM-013 English-only launch · ASM-014 small team 12–16 weeks · ASM-015 hybrid 3D-styled pre-rendered sprites on layered 2.5D industrial stage · ASM-016 Rollo's personality = narrative/Delivery Archive, no currency/upgrades.

---

## 5. Decision log snapshot (owner: `registers/decision-log.md`)

| DEC | Date | Decision | Owner |
|---|---|---|---|
| DEC-001 | 2026-12-21 | Use Standard preset (default rule; user did not name one) | Claude (user to confirm OQ-003) |
| DEC-002 | 2026-12-21 | Output root `C:\Work\conveyor-jam\.docs\gameplan\` (new game folder; session cwd already holds laser-escape) | Claude |
| DEC-003 | 2026-12-21 | No existing Conveyor Jam repo (72 checked; `conveyor-chaos` is a different game) → created `WaterWheelSite/conveyor-jam` (private); local repo at `C:\Work\conveyor-jam` | User (authorised) |
| DEC-004 | 2026-12-21 | Title "Conveyor Jam — The Last Delivery", slug `conveyor-jam` | User (authorised) |
| DEC-005 | 2026-12-21 | Separate classification axes recorded (incl. simulation as active module) | Claude |

---

## 6. Open questions snapshot (owner: `registers/open-questions.md`)

| OQ | Question | Owner | Needed by |
|---|---|---|---|
| OQ-003 | Confirm preset: Standard (assumed) / Prototype / Full | User | Checkpoint 1 |
| OQ-001 | Platform targets, orientation, minimum device class | User | Before Checkpoint 2 |
| OQ-002 | Business model: premium (assumed) / ad-supported / IAP | User | Before Checkpoint 2 |
| OQ-004 | Control model: hybrid (assumed) / pointer-only network control / direct-Rollo-only | User | Gate 3 Batch A |
| OQ-005 | Chapter 4 ending: single authored ending (assumed) / final choice | User | Gate 3 Batch A |
| OQ-006 | Content size (24 rooms?) and production constraints | User | Checkpoint 2 |
| OQ-007 | Art approach: hybrid 3D-on-2D (assumed) / full 3D orthographic / 2D sprites | User | Gate 3 Batch B |
| OQ-008 | Target age band 13+ (assumed) or younger | User | Gate 3 Batch D |
| OQ-009 | Launch languages and voice-over (English text-only, robot chirps assumed) | User | Gate 3 Batch B/D |
| OQ-010 | Timer/fail model: authored deadlines + pause + instant free retry (assumed) / untimed no-fail / strict timed | User | Gate 3 Batch A |
| OQ-011 | Existing cast/story canon (Rollo, creator, Central AI, packages) or create fresh | User | Gate 3 Batch A |
| OQ-012 | Gate 4 prototype result (HOLD — awaiting prototype test results) | User / team | Gate 4 |

---

## 7. Risk register snapshot (owner: `registers/risk-register.md`)

15 open risks with mitigations active: RSK-001 deadlines/simultaneous packages chaotic (Med/High) · RSK-002 timer vs calm/accessibility (Med/High) · RSK-003 multi-package readability in 2.5D (Med/High) · RSK-004 story beats interrupt flow / anonymous deliveries (Med/High) · RSK-005 special-package scope (High/Med) · RSK-006 deterministic tick simulation edge cases (Med/High) · RSK-007 conveyor/VFX performance (Med/Med) · RSK-008 accessibility: timers/flashes/colours/audio alarms (High/High) · RSK-009 Central AI / reveal tone (Med/Med) · RSK-010 touch precision amid motion (Med/Med) · RSK-011 deadline tuning (Med/Med) · RSK-012 save/progress bugs (Low/High) · RSK-013 licence/IP (Low/High) · RSK-014 naming confusion with conveyor-chaos (Med/Low) · RSK-015 wrong platform/business assumption (Low/Med).

---

## 8. Policy register snapshot (owner: `registers/policy-register.md`)

0 rows checked. Rows (store rules, age rating, privacy/consent, asset requirements, portal constraints) are added by `release-legal.md` in Gate 3 Batch D with real source URLs and date checked.

---

## 9. Deliverable manifest summary (owner: `deliverable-manifest.md`)

| Status | Deliverables |
|---|---|
| Written (Gate 1) | DEL-001 `GAME-DESIGN.md`, DEL-002 `PROGRESS.md`, DEL-003 `profile.md`, DEL-004 `module-activation.md`, DEL-025 `registers/*` (except `traceability.csv`), DEL-026 `deliverable-manifest.md` |
| Planned | DEL-005 `reuse-register.csv` (Gate 2); DEL-006..DEL-012, DEL-014, DEL-016, DEL-017, DEL-020..DEL-024, DEL-027 (Gate 3); `traceability.csv` (Gate 5) |
| N/A — reason | DEL-013 `economy.md` (no currency/economy; personality is narrative only); DEL-015 `ai-procedural.md` (handcrafted rooms; Central AI authored as scripted schedules in simulation); DEL-018 `monetization.md` (premium one-off, ASM-003); DEL-019 `retention.md` (no daily loop) |

---

## 10. Traceability

Not present yet — `registers/traceability.csv` is created in Gate 5 (Standard preset: core requirements) after all active modules are designed.

---

## 11. Gate record and self-check (Gate 1)

| Gate 1 pass criterion (`references/quality-gates-and-validation.md`) | Status | Evidence |
|---|---|---|
| Game Profile complete enough to make decisions | PASS | Section 1 / `profile.md` |
| Experience Hypothesis falsifiable | PASS | Section 1.6 — target player, promise, mechanic, observable outcomes with thresholds |
| One thing that must be fun, largest design risk, largest technical risk, smallest prototype stated | PASS | Sections 1.7–1.8 |
| Primary action, core rule, core loop clear; win/fail and stopping structure known | PASS | Section 1.3 |
| Classification axes separate | PASS | Section 1.4, DEC-005 |
| Preset chosen or defaulted as ASM; routing status + reason for every module; unknowns visible | PASS | ASM-001, OQ-003, Section 2 (23/23 modules), Sections 4 & 6 |
| Output root recorded in `PROGRESS.md`; no save-location question asked (new game folder chosen because cwd holds another game's package) | PASS | DEC-002, `PROGRESS.md` |
| No fabricated evidence; no claimed repo that does not exist | PASS | Repo check via GitHub API (72 repos) before creation (FACT-PROJECT) |
| Registers initialised; IDs consistent across files | PASS | Sections 3–7; `registers/id-registry.md` |

**Checkpoint 1 — awaiting user `"continue"` to start Gate 2 (reuse audit) and continue into Gate 3 (including the new `simulation.md` systemic model).**
