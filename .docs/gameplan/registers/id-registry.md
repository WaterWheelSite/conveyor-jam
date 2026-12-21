# ID Registry — Conveyor Jam — The Last Delivery

Every entity ID in the package resolves here. Status values: `Planned` / `Specified` / `Tested` / `Blocked`.
ID formats are owned by the module that defines the entity; never use placeholder IDs such as TBD.

## Gate 1 ID families (allocated)

| Family | Format | Owning file | Status | Count |
|---|---|---|---|---|
| Requirements | `REQ-<NNN>` | `registers/requirements.md` | Specified (Gate 1 skeleton; confirmed in Gate 3) | 25 (`REQ-001`..`REQ-025`) |
| Assumptions | `ASM-<NNN>` | `registers/assumptions.md` | Specified | 16 (`ASM-001`..`ASM-016`) |
| Decisions | `DEC-<NNN>` | `registers/decision-log.md` | Specified | 5 (`DEC-001`..`DEC-005`) |
| Open questions | `OQ-<NNN>` | `registers/open-questions.md` | Specified | 12 (`OQ-001`..`OQ-012`) |
| Risks | `RSK-<NNN>` | `registers/risk-register.md` | Specified | 15 (`RSK-001`..`RSK-015`) |
| Policy rows | `POL-<NNN>` | `registers/policy-register.md` | Planned (Gate 3 Batch D) | 0 |
| Deliverables | `DEL-<NNN>` | `deliverable-manifest.md` | Specified | 27 (`DEL-001`..`DEL-027`) |

## Module-owned ID families (allocated when the owning module is designed in Gate 3)

| Entity | Owner module | Format owner | Status |
|---|---|---|---|
| Reward-map rows (`DM-`) | `reward-map.md` | `templates/reward-map-template.md` / `schemas/reward-map.schema.json` | Planned (Batch A) |
| Ethics audit rows (`ETH-`) | `ethics-audit.md` | `references/ethics.md` + `EQ-01`..`EQ-21` | Planned (Batch A) |
| Rooms/levels (`LVL-`) | `levels.md` | `modules/level-content-design.md` | Planned (Batch A) |
| Narrative beats (`STB-`), package stories (`PKG-`), characters (`CH-`) | `narrative.md` | `modules/narrative-and-world.md` | Planned (Batch A) |
| Simulation entities (belts, switches, jams, deadlines, packages) | `simulation.md` | `modules/simulation-and-systems.md` | Planned (Batch A) |
| Screens (`SCR-`) | `screens-and-ui.md` | `modules/ui-and-screens.md` | Planned (Batch B) |
| Assets (`AST-`) | `art-assets.md` | `modules/art-and-asset-pipeline.md` | Planned (Batch B) |
| Animations / sounds / music (`ANM`, `SFX`, `MUS`, `HAP`) | `animation-audio.md` | `modules/animation-and-audio.md` | Planned (Batch B) |
| Analytics events (`ANL`/`EVT`) | `analytics-privacy.md` | `modules/analytics-and-privacy.md` | Planned (Batch C) |
| Test cases (`TC-`) | `test-notes.md` | `templates/test-case-template.md` / `schemas/test-case.schema.json` | Planned (Gate 3 Batch D) |
| Traceability rows | `registers/traceability.csv` | `templates/traceability-template.csv` | Planned (Gate 5) |

## Concrete IDs allocated at Gate 1

| ID | Description | Owning file | Status |
|---|---|---|---|
| REQ-001 | Deterministic tick simulation | `registers/requirements.md` | Specified |
| REQ-002 | Direction control (rotate/change conveyor directions) | `registers/requirements.md` | Specified |
| REQ-003 | Jam repair / broken conveyor repair | `registers/requirements.md` | Specified |
| REQ-004 | Package priority and time-sensitive deadlines | `registers/requirements.md` | Specified |
| REQ-005 | Multi-package simultaneous routing to correct destinations | `registers/requirements.md` | Specified |
| REQ-006 | Mechanical interaction (switches, elevators, rotating platforms, sorting machines) | `registers/requirements.md` | Specified |
| REQ-007 | Special Packages trigger unique environmental interactions | `registers/requirements.md` | Specified |
| REQ-008 | Explicit win/fail rules; gentle instant free retry; no lives/penalty | `registers/requirements.md` | Specified |
| REQ-009 | 4 chapters in order; sequential room/chapter unlock | `registers/requirements.md` | Specified |
| REQ-010 | Every room contributes to story/package/character/world/mystery/progression | `registers/requirements.md` | Specified |
| REQ-011 | Central AI: Ch3 reroute schedules + hidden truth; Ch4 reveal | `registers/requirements.md` | Specified |
| REQ-012 | Teach each new mechanic before testing/combining it | `registers/requirements.md` | Specified |
| REQ-013 | Free truthful hint/assist system | `registers/requirements.md` | Specified |
| REQ-014 | Delivery Archive stores/replays package stories and Rollo entries | `registers/requirements.md` | Specified |
| REQ-015 | Story beats cover 4 chapters incl. Ch4 central system + reveal + ending | `registers/requirements.md` | Specified |
| REQ-016 | Colour never sole signal; shape/symbol/name backups; colour-blind mode | `registers/requirements.md` | Specified |
| REQ-017 | Photosensitivity limits + reduced-motion alternatives | `registers/requirements.md` | Specified |
| REQ-018 | Sound-off play complete; on-screen text; visual audio equivalents | `registers/requirements.md` | Specified |
| REQ-019 | Pause/planning pauses simulation and deadlines; readable timers | `registers/requirements.md` | Specified |
| REQ-020 | Save/resume persistence; corrupt-save fallback | `registers/requirements.md` | Specified |
| REQ-021 | Performance budgets met on minimum device incl. multi-package rooms | `registers/requirements.md` | Specified |
| REQ-022 | No ads/IAP/purchase prompts/paid randomness under ASM-003 | `registers/requirements.md` | Specified |
| REQ-023 | Consent-gated, PII-free analytics | `registers/requirements.md` | Specified |
| REQ-024 | Every room validated + solvable; hints match solver; samples match doc | `registers/requirements.md` | Specified |
| REQ-025 | Special/damaged package behaviour deterministic, authored, readable | `registers/requirements.md` | Specified |
| ASM-001 | Preset = Standard | `registers/assumptions.md` | Specified |
| ASM-002 | Mobile landscape first + desktop secondary | `registers/assumptions.md` | Specified |
| ASM-003 | Premium one-off business model | `registers/assumptions.md` | Specified |
| ASM-004 | Audience 13+, family-safe, reading age 11+ | `registers/assumptions.md` | Specified |
| ASM-005 | 4 chapters × 6 rooms = 24 rooms, 2–5 min each | `registers/assumptions.md` | Specified |
| ASM-006 | Session length 10–20 min | `registers/assumptions.md` | Specified |
| ASM-007 | Deterministic-tick rooms with authored deadlines + pause + instant free retry | `registers/assumptions.md` | Specified |
| ASM-008 | Fixed discrete tick (250 ms) grid simulation; rooms 1–3 screens wide, horizontal scroll | `registers/assumptions.md` | Specified |
| ASM-009 | Colour + shape/symbol/name coding; ≤ 4 concurrent packages | `registers/assumptions.md` | Specified |
| ASM-010 | Hybrid control (tap belts/mechanisms + Rollo repair/walkway interaction) | `registers/assumptions.md` | Specified |
| ASM-011 | Single authored ending + epilogue, no branching | `registers/assumptions.md` | Specified |
| ASM-012 | No voice-over; robot chirps + text | `registers/assumptions.md` | Specified |
| ASM-013 | English-only launch, externalised strings | `registers/assumptions.md` | Specified |
| ASM-014 | Small team, 12–16 weeks to content-complete | `registers/assumptions.md` | Specified |
| ASM-015 | Hybrid 3D-styled pre-rendered sprites on layered 2.5D industrial stage | `registers/assumptions.md` | Specified |
| ASM-016 | Rollo's personality = narrative/Delivery Archive, no currency/upgrades | `registers/assumptions.md` | Specified |
| DEC-001 | Use Standard preset (default rule) | `registers/decision-log.md` | Specified |
| DEC-002 | Output root `C:\Work\conveyor-jam\.docs\gameplan\` (new game folder; session cwd holds laser-escape) | `registers/decision-log.md` | Specified |
| DEC-003 | Create `WaterWheelSite/conveyor-jam` (private) and local repo `C:\Work\conveyor-jam` | `registers/decision-log.md` | Specified |
| DEC-004 | Title and slug `conveyor-jam` | `registers/decision-log.md` | Specified |
| DEC-005 | Separate classification axes recorded | `registers/decision-log.md` | Specified |
| OQ-001 | Platform targets, orientation, minimum device | `registers/open-questions.md` | Specified |
| OQ-002 | Business model | `registers/open-questions.md` | Specified |
| OQ-003 | Preset confirmation | `registers/open-questions.md` | Specified |
| OQ-004 | Control model | `registers/open-questions.md` | Specified |
| OQ-005 | Chapter 4 ending structure | `registers/open-questions.md` | Specified |
| OQ-006 | Content size and production constraints | `registers/open-questions.md` | Specified |
| OQ-007 | Art production approach | `registers/open-questions.md` | Specified |
| OQ-008 | Target age band | `registers/open-questions.md` | Specified |
| OQ-009 | Launch languages and voice-over | `registers/open-questions.md` | Specified |
| OQ-010 | Timer / fail model | `registers/open-questions.md` | Specified |
| OQ-011 | Existing cast/story canon or fresh creation | `registers/open-questions.md` | Specified |
| OQ-012 | Gate 4 prototype result pending | `registers/open-questions.md` | Specified |
| RSK-001 | Deadlines + simultaneous packages → chaotic/stressful | `registers/risk-register.md` | Specified |
| RSK-002 | Timer mechanic conflicts with calm tone & accessibility | `registers/risk-register.md` | Specified |
| RSK-003 | Multi-package readability in 2.5D side view | `registers/risk-register.md` | Specified |
| RSK-004 | Story beats interrupt flow, or deliveries feel anonymous | `registers/risk-register.md` | Specified |
| RSK-005 | Scope: special packages + unique interactions exceed capacity | `registers/risk-register.md` | Specified |
| RSK-006 | Deterministic tick simulation edge cases | `registers/risk-register.md` | Specified |
| RSK-007 | Conveyor/package/VFX performance on low-end mobile | `registers/risk-register.md` | Specified |
| RSK-008 | Accessibility: timers, flashes, colour-coded packages, audio alarms | `registers/risk-register.md` | Specified |
| RSK-009 | Central AI / reveal tone or clarity fails | `registers/risk-register.md` | Specified |
| RSK-010 | Touch control precision amid motion | `registers/risk-register.md` | Specified |
| RSK-011 | Deadline tuning wrong (too tight/loose) | `registers/risk-register.md` | Specified |
| RSK-012 | Save/progress bugs | `registers/risk-register.md` | Specified |
| RSK-013 | Licence/IP problems | `registers/risk-register.md` | Specified |
| RSK-014 | Naming confusion with conveyor-chaos / other titles | `registers/risk-register.md` | Specified |
| RSK-015 | Assumed platform/business model wrong | `registers/risk-register.md` | Specified |
| DEL-001 | `GAME-DESIGN.md` | `deliverable-manifest.md` | Specified |
| DEL-002 | `PROGRESS.md` | `deliverable-manifest.md` | Specified |
| DEL-003 | `profile.md` | `deliverable-manifest.md` | Specified |
| DEL-004 | `module-activation.md` | `deliverable-manifest.md` | Specified |
| DEL-005 | `reuse-register.csv` | `deliverable-manifest.md` | Specified |
| DEL-006 | `mechanics.md` | `deliverable-manifest.md` | Specified |
| DEL-007 | `reward-map.md` | `deliverable-manifest.md` | Specified |
| DEL-008 | `ethics-audit.md` | `deliverable-manifest.md` | Specified |
| DEL-009 | `test-notes.md` | `deliverable-manifest.md` | Specified |
| DEL-010 | `screens-and-ui.md` | `deliverable-manifest.md` | Specified |
| DEL-011 | `levels.md` | `deliverable-manifest.md` | Specified |
| DEL-012 | `narrative.md` | `deliverable-manifest.md` | Specified |
| DEL-013 | `economy.md` (N/A) | `deliverable-manifest.md` | Specified |
| DEL-014 | `simulation.md` | `deliverable-manifest.md` | Specified |
| DEL-015 | `ai-procedural.md` (N/A) | `deliverable-manifest.md` | Specified |
| DEL-016 | `art-assets.md` | `deliverable-manifest.md` | Specified |
| DEL-017 | `animation-audio.md` | `deliverable-manifest.md` | Specified |
| DEL-018 | `monetization.md` (N/A) | `deliverable-manifest.md` | Specified |
| DEL-019 | `retention.md` (N/A) | `deliverable-manifest.md` | Specified |
| DEL-020 | `technical-plan.md` | `deliverable-manifest.md` | Specified |
| DEL-021 | `accessibility-localization.md` | `deliverable-manifest.md` | Specified |
| DEL-022 | `analytics-privacy.md` | `deliverable-manifest.md` | Specified |
| DEL-023 | `release-legal.md` | `deliverable-manifest.md` | Specified |
| DEL-024 | `asset-engine.md` | `deliverable-manifest.md` | Specified |
| DEL-025 | `registers/*` | `deliverable-manifest.md` | Specified |
| DEL-026 | `deliverable-manifest.md` | `deliverable-manifest.md` | Specified |
| DEL-027 | `data/rooms/*.json` | `deliverable-manifest.md` | Specified |
