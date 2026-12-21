# Deliverable Manifest — Conveyor Jam — The Last Delivery

Preset: **Standard** (ASM-001) · Date: 2026-12-21 · Output root: `C:\Work\conveyor-jam\.docs\gameplan\`

Status values: `Planned` / `Written` / `N/A` / `Blocked`.
Dependencies: "Gate 1" = profile/classification inputs; all deliverables also depend on `registers/requirements.md`.

| ID | File | Purpose | Module | Status | Preset required | Owner | Dependencies | Acceptance criteria |
|---|---|---|---|---|---|---|---|---|
| DEL-001 | `GAME-DESIGN.md` | Rebuilt master document (all finished work) | SKILL | Written (Gate 1 build) | All | Claude | All written sections | Complete at each step; rebuilt after every gate/batch |
| DEL-002 | `PROGRESS.md` | Gate/batch checklist, next action, open counts | SKILL | Written | All | Claude | Registers | Current after every step |
| DEL-003 | `profile.md` | Game Profile, classification axes, Experience Hypothesis, risks, smallest prototype | SKILL | Written | All | Claude | User brief, repo check | Gate 1 passes |
| DEL-004 | `module-activation.md` | Module Activation Report | SKILL | Written | All | Claude | `profile.md`, classification-and-module-routing | Every module has status + reason |
| DEL-005 | `reuse-register.csv` | Reuse audit (`REUSE`/`CONFIGURE`/`COMPOSE`/`EXTEND`/`NEW`/`REBUILD`) | Reuse reference | Planned (Gate 2) | All | Claude | Repo inspection (org repos + local project) | Gate 2 passes; no component claimed without evidence |
| DEL-006 | `mechanics.md` | Core mechanic rules, controls, states, win/fail/retry, hints/assists, tutorial, special packages | Mechanics | Planned (Gate 3 Batch A) | All | Claude | `profile.md`, `references/dimension-and-camera-guide.md` | Mechanics criteria pass; Psych Rationale per mechanic |
| DEL-007 | `reward-map.md` | Reward map rows (`DM-<NNN>`) | Game feel and reward | Planned (Gate 3 Batch A) | All | Claude | `mechanics.md`, `templates/reward-map-template.md` | Every row complete with timing, level, reduced-motion version |
| DEL-008 | `ethics-audit.md` | Ethics audit (`ETH-<NNN>`) over `EQ-01`..`EQ-21` + Thank You Test | Ethics | Planned (Gate 3 Batch A, re-checked at Batch D) | All | Claude | All design sections | Standard: full audit; every row PASS or FIX with owner, date, re-audit |
| DEL-009 | `test-notes.md` | Test cases (`TC-<NNN>`), prototype scope/protocol, playtest record | QA | Planned (Gate 3 Batch D; protocol updated at Gate 4) | All | Claude | `registers/requirements.md`, `references/quality-gates-and-validation.md` | Coverage per Standard preset; honest Gate 4 outcome (`HOLD` until tested) |
| DEL-010 | `screens-and-ui.md` | Screen flow, screen list (`SCR-<NNN>`), design tokens, HUD, archive, settings, pause/retry, accessibility UI | UI | Planned (Gate 3 Batch B) | Standard/Full | Claude | `mechanics.md` | UI criteria pass |
| DEL-011 | `levels.md` | Chapter/room structure, 5–10 sample rooms, difficulty curve, mechanic matrix, solvability rules (`LVL-<NNN>`) | Level design | Planned (Gate 3 Batch A) | If level content active (ACTIVE) | Claude | `mechanics.md`, ASM-005, Standard sample count 5–10 | Sample count per preset; Level design criteria pass |
| DEL-012 | `narrative.md` | Story, world, cast, chapter beats, package stories, Central AI reveal, ending (`STB-*`, `PKG-*`) | Narrative | Planned (Gate 3 Batch A) | If active (ACTIVE) | Claude | User brief, ASM-011/012 | Narrative criteria pass |
| DEL-013 | `economy.md` | Currencies, balance, unlocks | Progression/economy | N/A — no currency, upgrades, shops or resource decisions in brief; linear chapter/room unlock owned by `levels.md`; Rollo's personality is narrative only (ASM-016) | If active (NOT APPLICABLE) | — | — | — |
| DEL-014 | `simulation.md` | Conveyor network system model: ticks, belt movement, packages, junctions/sorting machines, jams, elevators, rotating platforms, switches, deadlines/power meters, Central-AI reroute schedules | Simulation | Planned (Gate 3 Batch A) | If active (ACTIVE) | Claude | `mechanics.md` | Simulation criteria pass |
| DEL-015 | `ai-procedural.md` | AI/generation spec | AI/procedural | N/A — all 24 rooms handcrafted; the Central AI is authored as scripted systemic schedules in `simulation.md`, not an adaptive opponent; no procedural generation | If active (NOT APPLICABLE) | — | — | — |
| DEL-016 | `art-assets.md` | Art direction, 2.5D look, present/damaged/world-change rules, asset register | Art and asset pipeline | Planned (Gate 3 Batch B) | Standard/Full | Claude | `profile.md`, ASM-015 | Art criteria pass |
| DEL-017 | `animation-audio.md` | Animation, belt/robot/mechanism motion, music, SFX, haptics spec (`ANIM`/`SFX`/`MUS`) | Animation/Audio | Planned (Gate 3 Batch B) | If active (ACTIVE) | Claude | `mechanics.md`, `art-assets.md` | Animation/audio criteria pass |
| DEL-018 | `monetization.md` | Ads, IAP, live ops | Monetization | N/A — assumed premium one-off (ASM-003, OQ-002); no ads, IAP, events or live ops | If active (NOT APPLICABLE) | — | — | — |
| DEL-019 | `retention.md` | Retention layers and guardrails | Retention | N/A — story-driven premium adventure; no daily loop, streaks or notifications requested | If active (NOT APPLICABLE) | — | — | — |
| DEL-020 | `technical-plan.md` | Unity architecture, deterministic tick simulation, data schema, save, budgets, builds | Unity engineering | Planned (Gate 3 Batch D) | Standard/Full | Claude | `mechanics.md`, `simulation.md`, `references/unity-production-standards.md` | Technical criteria pass |
| DEL-021 | `accessibility-localization.md` | Measurable accessibility and localization rules | Accessibility | Planned (Gate 3 Batch D) | Standard/Full | Claude | `references/ethics.md` rule 13 | A11y criteria pass |
| DEL-022 | `analytics-privacy.md` | Event list (`EVT`/`ANL`), KPIs, consent, privacy | Analytics | Planned (Gate 3 Batch C) | Standard/Full if active (ACTIVE) | Claude | REQ-023, ethics rule 14 | Analytics criteria pass |
| DEL-023 | `release-legal.md` | Store copy, age rating, privacy, licences, production plan, risk summary | Release/Legal | Planned (Gate 3 Batch D) | Standard/Full | Claude | ASM-002/004/014, all modules | Release criteria pass |
| DEL-024 | `asset-engine.md` | Asset generation prompts, every asset, in batches | Asset prompts | Planned (final step after all sections/IDs stable) | All (mandatory) | Claude | All asset IDs from DEL-010/011/012/016/017 | Coverage audit PASS; zero missing prompts |
| DEL-025 | `registers/*` (`requirements.md`, `id-registry.md`, `assumptions.md`, `decision-log.md`, `open-questions.md`, `risk-register.md`, `policy-register.md`, `traceability.csv`) | Requirements, IDs, assumptions, decisions, OQs, risks, policy, traceability | SKILL | Written (Gate 1: all except `traceability.csv`); `traceability.csv` Planned (Gate 5) | Per preset (Standard: core requirements) | Claude | All sections | Current after every step; IDs resolve everywhere |
| DEL-026 | `deliverable-manifest.md` | This manifest | SKILL | Written | All | Claude | — | Every deliverable has status or `N/A — reason` |
| DEL-027 | `data/rooms/*.json` | Machine-readable sample room data (`room-schema/1`) | Level design (data) | Planned (Gate 3) | Standard (sample data) | Claude | `levels.md` §3 | Valid per schema; solver-validated at build |

Rules:
- Omitted deliverables are marked `N/A — reason`, never blank.
- No empty placeholder files are created for future steps; planned items are listed here and in `PROGRESS.md` only.
- Additional files referenced by an active module will be added to this manifest when that module is designed.
