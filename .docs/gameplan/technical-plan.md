# Unity Technical Plan — Conveyor Jam — The Last Delivery

Owner module: `modules/unity-engineering.md`. General principles live in `references/unity-production-standards.md`; dimension rules in `references/dimension-and-camera-guide.md`; domain rules in `mechanics.md` + `simulation.md`; data format in `levels.md`; test design in `test-notes.md`; reuse decisions in `reuse-register.csv`.

Conventions: `ASM` on all unvalidated numbers. No vendor/SDK names for analytics, crash reporting, IAP, consent or notifications — those sit behind abstract interfaces (and ads/IAP/notifications do not exist in this game).

## 1. Technical baseline

| Item | Decision | Exact version or rule | Reason | Owner |
|---|---|---|---|---|
| Unity version | LTS version policy | **Unity 6000.3 LTS** — record exact patch at project start; org tooling evidence references editor `6000.3.30f1` (FACT-PROJECT: `WaterWheelSite/unity-publishing-pipeline` README). Verify current LTS at project start | Stability, long-term support | Programmer |
| Render pipeline | URP (Universal Render Pipeline) with **2D Renderer + 2D Lights** and post-processing (bloom, vignette) | URP 17.x bundled with Unity 6000.3 LTS | 2.5D lighting, glow, mobile performance | Programmer |
| Scripting backend | IL2CPP for Android/iOS; Mono only in Editor | IL2CPP | Performance, stripping, store requirements | Programmer |
| Minimum OS / store requirements | Android 8.0 (API 26)+, target the API level currently required by Google Play (`POL-002`, verify at build); iOS 15+ (verify current App Store minimum, `POL-003`); Windows 10 64-bit, macOS 12+ | Verify current platform policy (`POL`) | Compatibility | Programmer |
| Input | Unity **Input System** package 1.x behind `GAME-INPUT-01` intent layer | Touch, mouse, keyboard, optional gamepad | Touch/mouse/keyboard parity | Programmer |
| UI text | TextMeshPro (UGUI) with `LocalizedText` component | TMP 3.x bundled | Crisp scalable text, string keys | Programmer |
| 2D tools | Sprites, Sorting Groups, 2D Lights, Sprite Atlas, Animation/TweenDriver; no 3D physics/nav | — | Match 2.5D sprite representation (ASM-015) | Programmer |
| Data format | Room definitions: JSON (`room-schema/1`, `data/rooms/*.json`, validated) loaded into `ScriptableObject`/POCO models; config via ScriptableObjects; save via JSON | — | Designer workflow, validation, determinism | Programmer + designer |
| Testing | Unity Test Framework (EditMode + PlayMode) + solver replay bot + determinism harness | UTF 1.4.x bundled | Automated regression | Programmer |
| Localization | Keyed string table (`Strings_en.json` / ScriptableObject) via `GAME-LOCALIZATION-01`; Unity Localization package evaluated at implementation | English launch (`ASM-013`) | String keys, no baked text | Programmer |
| Version control | Git with Git LFS for binary art/audio sources; `.gitignore` at repo root (Unity-generated folders, `.claude/`, secrets) | LFS for `*.png`, `*.psd`, `*.wav`, `*.ogg`, `*.fbx` in `ArtSource/` | Team workflow | Programmer |
| Build automation | Adopt `WaterWheelSite/unity-publishing-pipeline` via `CONFIGURE` (reuse row `ORG-PIPE-01`) for profile-driven builds; fallback manual Unity CLI batch build | Python 3.11+, Unity build modules | Consistent per-target builds | Producer |

## 2. Architecture and key systems

Layers (aligned to `references/unity-production-standards.md` §2, scaled to project size):

- `Game.Domain` — pure C# rules: `ConveyorSim` (`Step`, `ApplyAction`), cell rule tables, `RoomState`, `GoalEvaluator`, `HintStep` types. No UnityEngine types.
- `Game.Application` — `RoomSession` state machine (tick driver, plan pause, pause, fail/retry, restart, story-card pause), `ProgressService`, `HintService`, `TutorialService`, `ConsentService`.
- `Game.Infrastructure` — `SaveService`, `AnalyticsRecorder` (abstract adapter), `LocalizationTable`, `PlatformLifecycle`.
- `Game.Presentation` — MonoBehaviours: room view builders, `CellViewPool`, `PackageViewPool`, `RollerView`, `VfxDirector`, `CameraRig` (horizontal follow), `AudioManager`, UI screens/popups, `TweenDriver`.
- `Game.Content` — ScriptableObjects: `RoomCatalog`, `ChapterConfig`, `GameConfig`, `StringsTable`; room JSON files under `StreamingAssets/data/rooms/` (or Addressable TextAssets) validated at build.
- `Game.Tests` — EditMode (sim rules, solver, save, analytics recorder) and PlayMode (flows, UI smoke, input).

**Tick driver:** `RoomSession` runs a fixed accumulator against `Time.unscaledDeltaTime` (or a fixed-step coroutine) so `Step(state)` is invoked at most once per **250 ms** wall-clock while ACTIVE; pause/plan/story-card states stop accumulation; leftover accumulator is preserved across pause/resume; a frame hiccup executes multiple `Step`s in order (logic never depends on frame time). Rendering interpolates `tickAlpha = accumulator / 250 ms` between the previous and current logical state (`ANM-VFX-006`).

**Scene loading:** `Boot` (bootstrap services, load save/config/strings) → `Menu` → `DeliveryMap` → `Gameplay` (single scene; rooms assembled from data into pooled cell/package/character prefabs; chapter art/audio groups via Addressables load on demand, unloaded on return to map; ≤ 0.8 s room load target). Overlays are prefabs instantiated additively. Object pooling for cells (pool per room size), packages (≤ 4 active), beam-like VFX (none), particles, toasts, list items.

**Key system table**

| System | Responsibilities | Interface / events | Failure and offline behaviour | Test hooks |
|---|---|---|---|---|
| Input (`GAME-INPUT-01`) | Map touch/mouse/keyboard/controller to intents; focus navigation; camera drag | `IInputIntents`: SelectCell, Toggle, Cycle, DispatchRepair, SetStar, PanCamera, PlanToggle, Pause, Skip, Back; events | Input ignored when overlay/plan restriction applies; device disconnect → keyboard/mouse still works | `FakeInputSource` in PlayMode tests; TC-INP-001..004 |
| Room content loader (`GAME-ROOM-01`) | Load JSON → validate schema → build `RoomDefinition` → hand to view | `LoadRoom(roomId)`, `ValidateRoom(def) → ValidationReport` | Invalid room → `SYS-012` error dialog + log `ERR-ROOM-001`; previous room remains completable | Validator unit tests with corrupt fixtures; TC-DAT-001..003 |
| Conveyor simulation (`GAME-SIM-01`) | Pure deterministic tick step + action application; cell rule tables; packages, queues, jams, Rollo, deadlines, effects, glitch/AI schedules | `Step(SimState) → SimState`; `ApplyAction(SimState, Action) → SimState`; `StateHash`; `OnTick` | Pure function never throws on valid rooms; invalid action = no-op; solver/validator reject illegal data before runtime | EditMode rule tests for every cell; 100-run determinism; TC-GP-001..010 |
| Room session (`GAME-SESSION-01`) | State machine (`SYS-001..014`), tick accumulator, plan pause, pause, story-card pause, fail/retry, restart, replay log | `StartRoom(def)`, `SetPlanPaused(bool)`, `Pause()`, `Resume()`, `Retry()`, `Restart()`, events `RoomCompleted`, `RoomFailed`, `StoryCardPending` | No physics; invalid actions ignored; app background auto-pauses + saves | PlayMode flow tests; TC-GP-011..015 |
| Solver/hints (`GAME-SOLVER-01`) | 0-1 BFS over (tick, state); shortest solution; deadline feasibility; 3-tier hints | `Solve(def) → Solution`, `NextStep(def, state) → HintStep` | If no path → hint offers Restart; solver runs in editor/CI and at room load for hint cache (< 200 ms target, ASM) | Solver replay of all 24 rooms; TC-GP-016..019 |
| Progress (`GAME-PROGRESS-01`) | Room completion, sequential unlocks, chapters, package story archive, Rollo personality entries, ending flag | `CompleteRoom`, `RecordDelivery`, `IsUnlocked`, `GetArchive`, `GetPersonalityEntries` | Write-through to save; works offline only | TC-PRG-001..004 |
| Save (`GAME-SAVE-01`) | Versioned atomic JSON save + backup + migration + corruption fallback | `Save(SaveData)`, `Load() → SaveData`, `TryRestoreBackup()` | Storage full/IO error → keep previous save + backup, warn via `SCR-SYS-05`, `ANL-021`; continue in memory | TC-SAV-001..006; fault-injection adapter |
| Tutorial service (`GAME-TUTORIAL-01`) | Prompt state per room, skip all, replay, persistent flags; plan-reminder rule | `ShowFor(roomId, state)`, `SkipAll()`, `ReplayTips()`, `OfferPlanningPause()` | Missing string key → key name shown, logged | TC-TUT-001..004 |
| Audio manager (`GAME-AUDIO-01`) | Music base/melody layers, ducking, SFX voice pool, quiet dip, haptics | `PlayMusic(id)`, `PlaySfx(id)`, `Duck(db, ms)`, `Haptic(id)`, mixer get/set | Missing clip → silent + `ERR-AUDIO-001`; focus loss ducks/mutes and restores | Recorder adapter counts calls; TC-AUD-001..010 |
| Analytics wrapper (`GAME-ANALYTICS-01`) | Event schema, consent gate, queue cap 200, dedupe, PII-free | `Track(eventId, params)`, `SetConsent(bool)`, `Flush()` | No consent → no-op; offline → queue capped; provider failure → retry backoff, never blocks game | `RecordingAnalyticsAdapter`; TC-ANL-001..006 |
| Consent (`GAME-CONSENT-01`) | Store/read consent, first-launch flow, withdrawal deletes queue | `GetConsent()`, `SetConsent(bool)`, `OnConsentChanged` | Default off; choice saved offline; rejecting changes nothing in play | TC-ANL-001..004 |
| Localization (`GAME-LOCALIZATION-01`) | Key lookup, text-size scaling, font fallback | `Get(key)`, `SetLanguage(code)`, `SetTextScale(1.0/1.5)` | Missing key → fallback English + visible key in dev builds | Pseudo-localization test; TC-A11Y-007..009 |
| UI manager (`GAME-UI-01`) | Screen stack, popups, back, focus, 300 ms debounce, safe-area root, toasts, HUD binding | `Push(screen)`, `Pop()`, `ShowPopup(id)`, `Back()` | Missing target → ignore + log `ERR-UI-001`; rapid taps debounced | PlayMode UI smoke; TC-UI-001..014 |
| Camera rig (`GAME-CAM-01`) | Clamped horizontal framing of 20-column viewport across 16–40 col rooms, activity follow, parallax factors, cinematic transitions, reduced-motion cuts | `PlayIntro(room)`, `Follow(targetCell)`, `PanBy(dx)`, `ClampToRoom()`, `PlayStoryShot(id)` | Reduced motion → instant cuts/jumps | TC-ANI-004 |
| VFX director (`GAME-VFX-01`) | Cell/package views sync from sim state; belt/package interpolation; colour-combo steps; world-effect waves; flash limiter | `SyncFromState(prev, cur, alpha)`, `PlayCombo(step)`, `PlayDelivery(pkgId)`, `PlayGlitch(cell)`, `SetReducedMotion(bool)` | Reduced motion → static substitutes; flash limiter caps local pulses | Flash analysis TC-A11Y-005; TC-ANI-001..008 |
| Error handling | Catalog `ERR-*`, sanitized logs, user-friendly dialog | `ErrorBus.Report(code, context)` | Never exposes raw errors/PII; retry loop max 2 | TC-ERR-001 |
| Platform lifecycle (`PlatformLifecycle`) | App pause/resume/focus, Android back, low-memory warning, quit | `OnPause`, `OnResume`, `OnBack`, `OnLowMemory` | Pause + save on background; low memory → trim pools, unload unused chapter assets | TC-PLT-001..004 |
| Feature flags / kill switches | Local config flags: `tutorial_enabled`, `hint_tier3_enabled`, `plan_reminder_enabled`, `character_anim_quality`, `analytics_enabled` | `Flags.Get<T>(id)` | Safe defaults when config missing | Unit tests |

**Explicit N/A systems:** Ad system, IAP system, Notification system, Economy — `N/A — no ads, IAP, notifications or currency exist (ASM-003; module activation)`. No interfaces for them are built.

## 3. Save system

- **What is saved (`SaveData` v1):** `schema_version` (int), `profile_created_at`, `tutorial_complete` (bool), `tutorial_seen[]` (prompt IDs), `rooms_completed[]` with `{room_id, hints_used, plan_paused_ticks, retries_used, restarts_used, time_in_room_ticks, clean_run}` (for Room Complete and truthful summaries only), `current_room_id`, `chapters_completed[]`, `archive_packages[]` (ordered `PKG-*` delivered story cards; discovered on room complete), `archive_personality[]` (Rollo's lines), `beats_seen[]`, `ending_seen` (bool), `settings {sfx_volume, music_volume, haptics, reduced_motion, high_contrast, colour_mode, text_size, hint_on_retry}`, `consent {analytics: bool, decided: bool}`, `stats` (optional light counters). In-room simulation state is **not** persisted: unfinished rooms restart from tick 0; solved rooms are saved on `SYS-010`.
- **When saved:** immediately after `room_complete`, `chapter_complete`, `ending_complete`, any setting or consent change (debounced 300 ms), and on app pause/background (`SYS-013`). Rapid saves are debounced.
- **Atomic write:** write `save.tmp` → flush → `File.Replace(save.tmp, save.json, save.bak)`; keep one `save.bak`; max save size **64 KB** (ASM).
- **Corruption recovery:** on load, if `save.json` fails parse/checksum → try `save.bak`; if that fails → show `SCR-SYS-05` ("We couldn't read your saved journey. Start fresh?" Start fresh / Try backup again) and log `ERR-SAVE-002`. Never delete a readable backup until a new save succeeds.
- **Versioning & migration:** `schema_version` integer; migration chain `Migrate_v1_to_v2(SaveData)` etc. runs sequentially on load; unknown newer version → refuse to overwrite (warn). Example: adding `hint_on_retry` in v2 — `v1` lacks the field; migration sets default `false` and bumps version; regression test loads a v1 fixture.
- **Clock manipulation:** `N/A — no timers tied to wall clock, streaks, daily rewards or offline earnings exist`. Deadline ticks are simulation-internal, pause with the game and cannot be manipulated by device clock.
- **Offline / no-cloud:** everything is local (`Application.persistentDataPath/save.json`); no cloud save; reinstall clears progress (store listing states "Progress is saved on this device"). No account exists.
- **Save tests (`TC-SAV-001..006`):** kill mid-write (temp file ignored); storage full; corrupted main file → backup; corrupt both → safe reset dialog; rapid saves; v1→v2 migration fixture; app background during save; reinstall = fresh profile.

## 4. Determinism and repeatability

- **Physics determinism plan: `N/A — deterministic rules only; no Unity physics (Rigidbody/Collider physics) is used for gameplay outcomes`.** Movement is tick-grid logic defined in `simulation.md` §4–§5.
- **Tick purity:** `Step`/`ApplyAction` use integers/enums/IDs only; no `Time.*`, no `UnityEngine.Random`, no float comparisons; collections iterated in documented order (packages by ID, deadlines by ID, events by tick/list order, grid row-major). State hash = canonical JSON.
- **Repeatability proof:** 100 replays of 20 representative room scenarios (5 sample rooms × 4 action-log variants) produce identical state-hash sequences on at least two device classes (low-end Android + desktop) — `TC-GP-001`, `TC-PRF-003`.
- **Seeded randomness:** gameplay uses none. Cosmetic pitch variation (±2–4 %) uses a per-session seeded `IRandomService` logged for QA replay; cosmetic seed never affects logical state.
- **Stuck / soft-lock:** simulation cannot fail by being stuck; packages wait deterministically; Retry/Restart always available; solver proves goal reachable from initial state.
- **Low FPS / resume:** accumulator may run multiple `Step`s in one frame; rendering snaps to final state; on resume the room is rebuilt from initial state (unfinished).

## 5. Performance budgets

All values `ASM` starting budgets; profile on real devices and tune. **Target 60 FPS, never below 30 FPS** everywhere.

| Metric | Low-end Android (2 GB RAM class, 720p–1080p) | Mid Android | High Android | Desktop (Windows/macOS) | Notes |
|---|---|---|---|---|---|
| Target FPS | 60 target, floor 30 | 60 | 60 | 60 | Validate on real devices |
| Draw calls (room) | ≤ 90 | ≤ 120 | ≤ 150 | ≤ 150 | Sprite atlases + SRP batcher; cell pooling; belt motion via UV shader |
| Working memory | ≤ 450 MB | ≤ 700 MB | ≤ 900 MB | ≤ 1.2 GB | Measure with Memory Profiler |
| Install / build size | ≤ 120 MB AAB | ≤ 120 MB | ≤ 120 MB | ≤ 250 MB | Verify store limits via `POL` |
| Cold start → Main Menu | ≤ 3.5 s | ≤ 2.5 s | ≤ 2.0 s | ≤ 2.0 s | From tap to interactive menu |
| Room load (map → ACTIVE) | ≤ 0.8 s | ≤ 0.6 s | ≤ 0.5 s | ≤ 0.5 s | Addressables preload chapter; cell pool warm |
| Restart / Retry to playable | ≤ 0.5 s (meets ≤ 1 s rule) | ≤ 0.4 s | ≤ 0.3 s | ≤ 0.3 s | `REQ-008` |
| GC allocation per frame in gameplay | 0 B steady-state (≤ 1 KB transient budget) | 0 B | 0 B | 0 B | No per-frame allocations in tick/HUD hot paths; pooled views/particles |
| Texture memory (in room) | ≤ 160 MB | ≤ 220 MB | ≤ 260 MB | ≤ 320 MB | Per-chapter atlas |
| Audio memory (decoded + compressed) | ≤ 24 MB | ≤ 28 MB | ≤ 32 MB | ≤ 32 MB | Streaming music, mono SFX |
| 30-minute soak | No leaks, stable FPS ≥ 55, no memory growth > 10 % | same | same | same | Required before release |

- **Battery / heat check:** 20-minute continuous play on low-end Android with charge delta and thermal throttling observation recorded (ASM; warn if device throttles below 30 FPS).
- **Memory-warning handling:** `OnLowMemory` → clear pools, unload non-current chapter groups, drop Addressables handles; never crash or lose state.
- **WebGL context loss:** `N/A — no web target at launch (ASM-002)`.
- **Measured in worst-case rooms:** `LVL-04-06` (3 packages, 28 columns, 6 mechanism types, glitch-free but effects-heavy ending), `LVL-04-05` (all mechanics + AI events), `LVL-03-06` (AI events).
- **Solver/hint budget:** `Solve` for any room < 200 ms at room load on mid device (cache result); EditMode full-suite replay of 24 rooms < 10 s (ASM).

## 6. Platform adaptation

| Platform | Build format and size rule | Session expectation | Features trimmed | Input | Ad flow differences | Save/lifecycle notes |
|---|---|---|---|---|---|---|
| Android | AAB (App Bundle) via Google Play; verify current size limits (`POL-002`) | 10–20 min landscape sessions | Low-end tier: `character_anim_quality=low`, fewer dust particles, lower bloom resolution, belt UV scroll at half update rate | Touch primary; gamepad optional | `N/A — no ads` | `persistentDataPath`; back button → Pause/back; onPause saves; Android auto-backup (verify data safety, `POL-005`); target API level per `POL-002` |
| iOS | IPA via App Store / TestFlight; verify current limits (`POL-003`) | same | same tiering | Touch primary; gamepad optional | `N/A — no ads` | back gesture maps to Pause/back; background save; safe-area notch in landscape; App privacy details per `POL-006` |
| Windows / macOS desktop | Standalone (x64, universal macOS); verify notarisation requirements at build (`POL-003`) | Keyboard + mouse sessions | None | Mouse + keyboard (A/D pan, Tab/Enter cells, P/Space plan, P pause); gamepad optional; keyboard-only path supported | `N/A — no ads` | Window resize re-runs CanvasScaler; Alt-Tab focus loss → Pause + duck; quit confirm on Main Menu |

**Policy register:** `registers/policy-register.md` `POL-001`..`POL-010` (checked 2026-12-21, owners and next review dates recorded). Every platform rule in this plan points there with "verify current platform policy" where a limit may change.

**Lifecycle notes:** all platforms — `OnApplicationPause(true)`/focus loss → `SYS-013` pause + atomic save + audio duck/mute; `OnApplicationFocus(true)` → `ANM-UI-005` resume fade, re-enable input after 150 ms; low-memory kill → safe because state is saved on pause and completed rooms are atomic. Orientation locked landscape (mobile). Touch/mouse hybrid handled by Input System automatically.

## 7. Build and release

- **Versioning:** semantic version `MAJOR.MINOR.PATCH` + build number (`0.1.0+build.N`); displayed on Splash/Menu/Credits. Package version of this design document: `1.0.0`.
- **Build profiles:** `dev` (debug, cheats, verbose logs), `staging` (release rules, test analytics adapter), `release` (stripped, production).
- **Signing:** Android upload keystore stored in secure vault (not in repo); iOS certificates/provisioning via App Store Connect; CI secrets never committed.
- **Artifact naming:** `conveyor-jam_<version>_<platform>_<build>.aab|ipa|zip`; artifacts stored in release storage with checksum.
- **Reproducible build steps (CI):**
  1. Checkout + LFS pull; pin Unity `6000.3.x` patch and package lock file.
  2. Compile all assemblies (no errors/warnings-as-errors on domain).
  3. EditMode tests: cell rules, determinism 100×, solver replay of all 24 rooms, room data validation, save migration, analytics recorder.
  4. PlayMode smoke: Boot→Menu→Map→Room→Complete→Pause→Resume; fail→Retry; planning pause; consent gating; input intents.
  5. Content validation: every room JSON passes schema + solver; every `STB`/`PKG`/`MUS`/`ANM`/`SFX`/`SCR`/`AST`/`ANL` ID referenced exists in registry; asset reference validation.
  6. Asset validation: import settings, atlas sizes, missing sprites/clips; no `TEMP-ASSET` in staging/release.
  7. Unity batch build per target (or `unity-publishing-pipeline` `build` with project profile).
  8. Size check against budgets; archive artifact + test report.
- **Release checklist (Standard):** all P0/P1 TC pass; zero open P0/P1 defects; ethics audit verified on build; accessibility passes; policy rows re-verified (`POL-001`..`010`); store assets/copy ready (`release-legal.md`); privacy policy URL live; playtest Round 2 pass; cheats stripped proof; licence register complete.
- **Rollback:** app-store release rollback plan (halt staged rollout via Play Console / phased release pause on App Store); desktop: previous installer kept; content is client-bundled so a bad build is replaced by hotfix version, not remote config; feature flags default safe.
- **Debug / cheat menu (QA only):** access: tap the version text 7 times in Settings (dev/staging builds only). Cheats: `unlock all rooms`, `jump to room LVL-XX-XX`, `complete current room`, `show solver solution overlay`, `show sim state debug overlay`, `force tick step (+1 tick)`, `force mechanism state`, `trigger special effect`, `reset save`, `dump SimState JSON`, `set analytics consent (debug)`. **Strip proof:** all cheat code wrapped in `#if UNITY_EDITOR || DEVELOPMENT_BUILD`; release IL2CPP build automated test scans `global-metadata.dat`/strings for cheat symbols and asserts absence (`TC-BLD-001`); cheat entry gesture disabled in release.

## 8. Coding standards and hygiene

- Naming: `PascalCase` types/methods, `_camelCase` private fields, `Async` suffix for async; assemblies per layer; namespaces `ConveyorJam.Domain` etc.
- No magic numbers in code: rule constants (tick 250 ms, grid height 11, package cap 4, repair ticks 2/4) in `SimRules`/config constants; tuning values data-driven (`GameConfig`).
- Code review: every PR reviewed by one other dev (or self-review checklist while solo); sim rules reviewed by designer.
- Logging levels: `Log.Info` for lifecycle only in staging; no per-frame logs; no PII ever (`GAME-ANALYTICS-01`/error catalog sanitized).
- Error handling: domain returns result types (no exceptions for flow); boundary layers catch and map to `ERR-*`.
- Git: trunk `main`, short-lived feature branches, conventional commit prefixes; large files via LFS; architecture decisions recorded in `registers/decision-log.md`.
- Third-party packages (Unity Registry, Unity Companion licences; recorded in licence register): Input System, Universal RP, TextMeshPro/UGUI, Addressables, Test Framework, Unity Localization (evaluate), optional Cinemachine (evaluate for `GAME-CAM-01`). No ad/IAP/analytics SDKs bundled in the base build.

## 9. Technical acceptance criteria

- [x] Unity version, render pipeline, packages and reproducible build steps are recorded (§1, §7).
- [x] Every system has responsibility, interface, failure/offline behaviour and test hook (§2).
- [x] Ad/IAP/analytics/consent/notifications behind interfaces that work offline; core gameplay never depends on them — analytics/consent behind interfaces; ads/IAP/notifications do not exist (N/A with reason).
- [x] Save is atomic with backup, version number and migration; clock manipulation handled (`N/A — no wall-clock timers` stated).
- [x] Physics determinism approach is honest and testable (`N/A — deterministic rules only`; 100-run repeatability test defined) (§4).
- [x] Performance budgets include 60 FPS target / 30 FPS floor, memory, load time, build size and a 30-minute soak test (§5).
- [x] Platform adaptation table covers every target platform; policy entries exist in `registers/policy-register.md` (§6).
- [x] Debug/cheat menu is listed and proved stripped from release (§7, `TC-BLD-001`).
- [x] Multiplayer is not requested and no networking is designed (`N/A — not requested`).
- [ ] Budgets, determinism and build steps verified on real devices/builds — **HOLD — awaiting build (TC-PRF-001..006, TC-BLD-001, TC-GP-001, TC-GP-016)**.

**Compliance note:** no vendor ad/analytics/IAP tool is named. Public policy URLs recorded only after a reachability check on 2026-12-21 (HTTP 200). All reference IDs (`GAME-*`, `ERR-*`, `TC-*`) resolve in `registers/id-registry.md` / `test-notes.md`.
