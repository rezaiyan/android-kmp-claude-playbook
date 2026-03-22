# Android & KMP Claude Code Playbook

A comprehensive Claude Code toolkit — skills, sub-agents, and commands — for Android and Kotlin Multiplatform (KMP) projects.

## Structure

```
.claude/
├── skills/       # Topic-specific reference skills (loaded on demand)
├── agents/       # Sub-agent definitions for specialized tasks
└── commands/     # Custom slash commands
```

---

## Universal Rules (Always Apply)

- Kotlin idioms over Java patterns. Never use `!!` without a comment explaining why nullability is guaranteed.
- Coroutines over callbacks. `Flow` over `LiveData` unless interfacing with legacy code.
- Single source of truth: state flows down, events flow up (event sink pattern).
- No business logic in `@Composable` functions — push to use cases / domain layer.
- No `try-catch` for control flow — use `Flow.catch {}` or `Try<T>`.
- Resource strings, colors, and dimensions always via resource system — never hardcoded.
- All new code follows Clean Architecture layer boundaries (domain never imports data/presentation).
- `ImmutableList<T>` over `List<T>` for Compose composable parameters.
- `fakes` over `mocks` in tests — write `FakeXxxRepository`, not `mockk<IXxxRepository>()`.

---

## Skills Index

Skills are loaded automatically when context matches, or explicitly via `/skill <name>`.

| Skill | Topic | When to use |
|---|---|---|
| `clean-code` | Kotlin naming, null safety, scope functions, sealed interfaces | Any Kotlin code review |
| `clean-architecture` | Layer diagram, domain models, use cases, mappers | Architecture decisions |
| `jetpack-compose` | Stateless composables, state hoisting, slot API, side effects | Writing Compose UI |
| `compose-stability` | @Stable/@Immutable, ImmutableList, strong skipping, compiler metrics | Performance/recomposition |
| `kmp-patterns` | Source sets, expect/actual, SQLDelight, Ktor, kotlinx.datetime, SKIE | KMP-specific code |
| `coroutines-flow` | Structured concurrency, Flow operators, StateFlow, SharedFlow | Async/reactive code |
| `dependency-injection` | Koin 4.x modules, viewModel {}, scopes, Hilt patterns | DI setup or changes |
| `solid-android` | SOLID + YAGNI/DRY/KISS — SRP, OCP, LSP, ISP, DIP, avoiding premature abstraction, genuine duplication | Code design reviews |
| `tdd-android` | Red-Green-Refactor, Turbine, FakeRepository, MockEngine | Writing tests |
| `database-migration` | Room AutoMigration, manual Migration, SQLDelight .sqm, MigrationTestHelper | Schema changes |
| `ci-cd-android` | GitHub Actions, Gradle caching, signing, Play Store, Kover | CI/CD pipeline work |
| `modularization` | Feature module graph, convention plugins, boundary rules, KMP multi-module setup | Adding modules or extracting features |
| `wear-os` | Tiles, complications, Horologist, Health Services, ambient mode | Wear OS features |
| `tv-os` | Compose for TV, D-pad focus, TvLazyRow/Column, 10-foot UX | Android TV features |
| `xr-development` | Jetpack XR, Subspace, SpatialPanel, Orbiter, GltfModel, gaze | Android XR features |
| `widget-development` | Glance API, GlanceAppWidget, state, lazy lists, click actions | Home/lock screen widgets |

---

## Agents Index

Sub-agents for specialized, autonomous tasks.

| Agent | Purpose | Trigger |
|---|---|---|
| `compose-reviewer` | Reviews Compose files for recomposition, stability, Modifier order, accessibility | After writing/modifying Compose UI |
| `tdd-enforcer` | Writes failing tests first, then implementation; enforces coverage | Before/during feature implementation |
| `migration-expert` | Designs and implements Room/SQLDelight migrations with tests | Any database schema change |
| `wear-os-specialist` | Implements Wear OS screens, tiles, complications, Health Services | Wear OS feature work |
| `tv-developer` | Implements Android TV screens with D-pad focus and 10-foot UX | Android TV feature work |
| `ci-cd-optimizer` | Builds/improves GitHub Actions pipelines — cache, signing, Play Store | CI/CD setup or optimization |
| `xr-specialist` | Implements Android XR features — Subspace, SpatialPanel, Orbiter, 3D | Android XR feature work |
| `module-graph-auditor` | Detects illegal cross-module deps, missing convention plugins, layer violations | Adding modules or reviewing the dependency graph |

---

## Commands Index

| Command | Purpose |
|---|---|
| `/migrate` | Plan and implement a database migration (Room or SQLDelight) |

---

## Quick Reference

### Layer Dependencies (STRICT)

```
presentation → domain ← data
              ↑
            core
```

- `domain`: pure Kotlin, no framework imports
- `data`: implements domain interfaces, uses Ktor/SQLDelight/Room
- `presentation`: uses domain use cases, never touches data directly

### Module Graph Rules (STRICT)

```
:app → :feature:* → :domain, :core:*, :resources
                  ↛ another :feature:*   (NEVER)
:core:design-system → Compose only      (no :domain, no :core:network)
:core:testing → commonTest only         (never production classpath)
```

- `:feature:X` must expose a `NavGraphBuilder` extension and a Koin module — wired in `:app`
- Convention plugins required in every module — no duplicated Gradle boilerplate

### Key Contracts

| Pattern | Return Type | Notes |
|---|---|---|
| suspend repository method | `Try<T>` | Never throws |
| stream repository method | `Flow<T>` | Uses `.catch {}` |
| UseCase | `Try<T>` or `Flow<T>` | Stateless |
| ViewModel state | `mutableStateOf(State())` | Single data class |
| ViewModel effects | `SharedFlow<Effect>` | One-shot events |

### Anti-Patterns (Never Use)

- `!!` — use safe calls, Elvis, or `requireNotNull`
- `try-catch` for control flow — use `Try<T>` or `Flow.catch {}`
- Sealed Event/Intent classes — use event sink (public ViewModel methods)
- `collectAsStateWithLifecycle()` — use `viewModel.state()` Compose-native
- `LaunchedEffect` for navigation/effects — use `OnEvents`
- `runBlocking` in tests — use `runTest`
- Mocks in tests — write fakes instead
