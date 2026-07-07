# 04 — Swift/macOS Architecture

*Module prefixes follow the working name **Keel**; rename freely. Persistence is decided: **GRDB.swift over SQLite** — see [ADR-001](adr/001-persistence-grdb-sqlite.md). The architecture below keeps GRDB behind a thin store seam anyway; that seam is the ADR's escape hatch, not speculative abstraction.*

---

## 1. Overall architecture

### 1.1 Pattern decision: plain SwiftUI + `@Observable` models. Not TCA, not classic MVVM.

For a solo builder-owner in 2026 the decision criteria are: (a) how fast can I add a feature six months from now, (b) how little ceremony per screen, (c) does it survive Swift 6 strict concurrency without fighting the framework.

**Chosen: vanilla SwiftUI with `@Observable` feature models, plain structs for domain data, initializer/Environment injection.** Views bind directly to observable models; models call store protocols; domain rules live in pure functions.

**TCA — rejected.** TCA's payoffs (exhaustive testability, time-travel, deep composition, team-scale consistency) are bought with reducer boilerplate, a large third-party dependency with a history of migration churn, and a learning tax on every feature. A solo app with ~10 feature areas and no team does not need enforced unidirectionality; it needs low ceremony. If you abandon this project for three months, vanilla SwiftUI is what you'll still remember.

**Classic MVVM (a ViewModel class per view) — rejected.** SwiftUI *is* the view-model layer; duplicating every view's state into a parallel class doubles the code for zero benefit. Instead: **one observable model per feature area** (not per view): `TasksModel`, `TimerService`, `ReviewFlowModel`. Small leaf views take plain values and closures.

**Explicit anti-goals:** no DI container/framework (init injection + `@Environment` is enough), no UseCase/Interactor classes, no Coordinator pattern (SwiftUI navigation state lives in the feature models), no protocol for anything that has exactly one implementation and no test need.

### 1.2 Layers and dependency direction

```
┌──────────────────────────────────────────────┐
│ Keel.app (Xcode app target)                  │
│  Features (SwiftUI views + @Observable       │
│  models) · Platform glue (hotkey, panel,     │
│  menu bar, notifications)                    │
└───────────────┬──────────────────────────────┘
                │ depends on ▼   (never upward)
┌──────────────────────────────────────────────┐
│ KeelKit (one local SPM package, 6 targets)   │
│  KeelStoreLive ─▶ KeelStore ─▶ KeelDomain    │
│  KeelSearch ────▶ KeelDomain                 │
│  KeelExport ────▶ KeelDomain, KeelStore      │
│  KeelAnalytics ─▶ KeelDomain                 │
└──────────────────────────────────────────────┘
```

- **`KeelDomain`** — pure value types and business rules. Imports Foundation only. All entities are `Sendable` `Codable` structs with `UUID` ids ([03](03-data-model.md)). All *rules* are pure functions or small enums with methods: end-of-day rollover of the daily list, staleness detection ("no activity in 14 days"), streak computation, review question templates, triage transitions. This is where the Andreessen method actually lives — as code, testable without a database or a UI.
  - Naming note: the task entity is **`Todo`** in code, not `Task` — `Task` collides with `_Concurrency.Task` and will hurt daily under Swift 6. (Docs say "Task" for the user-facing concept.)
- **`KeelStore`** — the persistence *seam*: store protocols, query types, the change stream, plus `InMemoryStore` (used by previews and tests). No persistence tech imported here.
- **`KeelStoreLive`** — the only target that imports GRDB: `DatabasePool` setup, record types, the append-only `DatabaseMigrator` chain, FTS5 table definitions, and the `deleteWithReferences()` transactional cascade for polymorphic links.
- **`KeelSearch`**, **`KeelExport`**, **`KeelAnalytics`** — see §5, §6, §4.

### 1.3 SPM local package vs single target — decision for a solo dev

**One local package (`KeelKit`) with six library targets; all SwiftUI stays in the app target.** Rationale:

- The package boundary makes the dependency rule *compile-time enforced* (a view physically cannot import GRDB), and `swift test` on the package runs in seconds without booting an app.
- Putting **views** in packages is where solo devs drown: `public` inits everywhere, resource-bundle fiddling, cross-module previews. Not worth it. Views live in the app target under folder discipline; move them only if incremental builds ever hurt (they won't at this size).
- Do **not** create ten micro-packages per feature. Six targets is the ceiling until proven otherwise.

### 1.4 The store seam

A handful of protocols grouped by domain area — *not* one repository per entity (16 protocols is ceremony), *not* one god-protocol (untestable blob). **Seams follow the same additive discipline as the schema ([03 §0](03-data-model.md)): a protocol ships in the release that ships its tables**, so v0.1 defines exactly three plus the change stream:

```swift
// KeelStore — v0.1
public protocol TodoStore: Sendable {
    func todos(_ query: TodoQuery) async throws -> [Todo]   // TodoQuery: status, project, tag, date window, staleness
    func save(_ todo: Todo) async throws
    func delete(_ id: Todo.ID) async throws
}
public protocol ProjectStore: Sendable  { /* projects (a label in v0.1: 3 methods) */ }
public protocol TrackingStore: Sendable { /* TimeEntry (timers = entries) + the Day ledger */ }

public enum StoreChange: Sendable { case todos, projects, tracking, notes, graph, reviews, library }
public protocol ChangeObserving: Sendable {
    var changes: AsyncStream<StoreChange> { get }
}

// v1.0 adds:
public protocol NoteStore: Sendable   { /* notes */ }
public protocol GraphStore: Sendable  { /* Link rows (ALL endpoints) + Tag/TagAssignment + backlinks(for:) */ }
public protocol ReviewStore: Sendable { /* weekly/monthly reviews */ }
// Phase 2 adds LibraryStore (Source) — and others only when their tables ship.

public typealias AppStore = TodoStore & ProjectStore & TrackingStore
    & NoteStore & GraphStore & ReviewStore & ChangeObserving   // grows per release
```

The cross-entity connective tissue (polymorphic `Link` + tags) lives in `GraphStore` regardless of endpoint types — no per-entity link methods.

Feature models fetch on appear and **re-fetch on relevant `StoreChange` events** (debounced). Under GRDB the live implementation backs `changes` with `DatabaseRegionObservation`/`ValueObservation`, so invalidation is precise; at personal scale (thousands of rows, one user, one process) a re-fetch is single-digit milliseconds. Relationships are stored as ids (`projectID: Project.ID?`) in domain structs; the live store maps them to real foreign keys internally. If a screen later genuinely needs row-level live queries, GRDBQuery's `@Query` can be adopted for that screen without disturbing the seam — but start with the simple fetch/refetch pattern everywhere.

---

## 2. Project structure

```
Keel.xcworkspace
├── Keel/                          # app target (macOS 15+, Swift 6 mode)
│   ├── App/
│   │   ├── KeelApp.swift          # @main: Window, Settings, MenuBarExtra scenes
│   │   ├── AppDelegate.swift      # NSApplicationDelegateAdaptor: panel + hotkey wiring
│   │   └── AppEnvironment.swift   # builds live store, search, services; injects via .environment
│   ├── Features/
│   │   ├── Today/                 # TodayView, TodayModel (the dashboard)
│   │   ├── Tasks/                 # TasksModel, InboxView, AnytimeView, LaterView, TodoRow
│   │   ├── Projects/              # ProjectsModel, ProjectPageView
│   │   ├── Notes/                 # NotesModel, NoteEditorView, BacklinksView
│   │   ├── Focus/                 # TimerService, DeepWorkView, TimeEntryList
│   │   ├── Reviews/               # ReviewFlowModel, DailyReviewView, WeeklyReviewView
│   │   ├── Capture/               # CaptureModel, CapturePanelView (shared by panel + palette)
│   │   ├── CommandPalette/        # PaletteModel, PaletteView, Command.swift
│   │   ├── Library/               # post-MVP: books, podcasts
│   │   ├── Fast/                  # post-MVP: dopamine fast
│   │   └── Settings/
│   ├── Platform/
│   │   ├── HotkeyManager.swift    # RegisterEventHotKey wrapper (or KeyboardShortcuts pkg)
│   │   ├── CapturePanel.swift     # NSPanel subclass + controller
│   │   ├── NotificationScheduler.swift
│   │   └── LoginItem.swift        # SMAppService
│   └── Support/DesignSystem/      # Color/Font/Spacing tokens — one file each, no theming engine
└── KeelKit/                       # local SPM package
    ├── Package.swift
    ├── Sources/
    │   ├── KeelDomain/            # Todo.swift, Project.swift, Day.swift, Note.swift, … Rules/Rollover.swift, Rules/Streaks.swift, Rules/Staleness.swift
    │   ├── KeelStore/             # protocols, TodoQuery.swift, StoreChange.swift, InMemoryStore.swift
    │   ├── KeelStoreLive/         # GRDB: Database.swift, Migrations.swift, records, FTS5 setup
    │   ├── KeelSearch/            # SearchIndex.swift (protocol), FTSIndex.swift, SearchDocument.swift, Indexer.swift (actor)
    │   ├── KeelExport/            # ExportEnvelope.swift, MarkdownVaultExporter.swift, JSONArchiveExporter.swift, CSVTableExporter.swift, JSONArchiveImporter.swift
    │   └── KeelAnalytics/         # Aggregates.swift (pure: hoursPerDay, byProject, avgSession — merging
    │                              #   adjacent same-task entries <10 min apart into one session — streaks)
    └── Tests/                     # mirrors Sources; plus StoreContractTests
```

---

## 3. macOS platform capabilities

**Minimum target: macOS 15.** Honest justification: almost nothing here *requires* 15 — `@Observable` and `.inspector` need 14+, `MenuBarExtra` 13+, and Swift 6.2's default-isolation mode is a build setting with no OS floor. macOS 15 is chosen to shed the 14-era SwiftUI bug tail and match the owner's current hardware; the only genuinely 15+ APIs used are modern window-placement ones. Supporting 13/14 buys nothing for an audience of one. Adopt macOS 26-only API strictly behind `if #available` and only when trivial.

- **Global hotkey quick capture.** Use Carbon `RegisterEventHotKey` (sandbox-safe, no Accessibility permission — unlike `NSEvent.addGlobalMonitorForEvents`, which can't consume events and needs Accessibility). Wrap in `HotkeyManager`; or take the one blessed third-party UI dependency, Sindre Sorhus's `KeyboardShortcuts`, which also provides a recorder UI for the Settings pane. Default binding ⌥Space, configurable — with two documented conflicts: ⌥Space normally types a non-breaking space (registering it removes NBSP typing system-wide; a non-event for most, real for typographic writing), and it is Alfred's famous default (first registrant wins silently) — detect and warn on first run. The capture surface is a **non-activating `NSPanel` subclass** — `styleMask: [.nonactivatingPanel]`, `level: .floating`, `collectionBehavior: [.canJoinAllSpaces, .fullScreenAuxiliary]`, **plus two overrides the parameter list alone won't give you: `canBecomeKey → true` (a borderless panel otherwise refuses key status and the field never accepts typing) and `hidesOnDeactivate = false` (the default `true` hides the panel in exactly its primary use case: being shown while the app is inactive)** — hosting `CapturePanelView` via `NSHostingView`. Appears over any app, works in full-screen Spaces, Return saves to Inbox, Esc dismisses. Managed by `AppDelegate`, not the scene system (SwiftUI still can't do non-activating panels properly). **Login item:** a Settings toggle calling `SMAppService.mainApp.register()` so capture works from cold boot. No separate helper/agent app — the main app is lightweight enough to just run.
- **Menu bar extra.** SwiftUI `MenuBarExtra` with `.menuBarExtraStyle(.window)`: current timer state (elapsed time in the label), distraction-tick button, stop/switch, "Quick capture" and "Open Keel" actions. `TimerService` is a single `@MainActor @Observable` object shared by main window, menu bar, and notifications — one source of truth for the running session. Write the session-start row to the store *immediately* on start so a crash never loses a session.
- **Windows/scenes.** One `Window("Keel", id: "main")` — deliberately not `WindowGroup`; a personal dashboard has exactly one main window, and this kills a whole class of state-duplication questions. Plus `Settings` scene and the `MenuBarExtra`. Optional later: a small auxiliary `Window` for a detached focus timer.
- **Keyboard-first.** Cmd+1…9 switches sidebar destinations (`.keyboardShortcut` on sidebar items); `@FocusState` drives list navigation; ⌘N = new item in current context; ⌥Space = global capture; Cmd+K = palette; every menu command defined in `Commands` so shortcuts are discoverable in the menu bar.
- **Cmd+K palette.** `PaletteModel` merges two sources: a static `[Command]` registry (navigate, start timer, new note, begin review — `struct Command { let title: String; let keywords: [String]; let perform: @MainActor () -> Void }`) and live entity hits from `KeelSearch`. Rendered as an overlay in the main window (not a separate panel — simpler, and the palette is meaningless without the window).
- **Notifications.** `UNUserNotificationCenter` local notifications only, **all opt-in, none by default**: timer target reached, evening-review reminder, deadline-day reminder. `NotificationScheduler` is a thin `@MainActor` class; no protocol, no abstraction.
- **Sandbox & privacy posture.** App Sandbox **on**. Entitlements: user-selected file read/write (export/import) and *nothing else* — in particular, ship v1 **without** `com.apple.security.network.client`. The app is then provably incapable of network access; that is the strongest privacy statement available and costs zero code. (The Ollama integration will require adding the network-client entitlement later, even for localhost — accepted, documented in §7.) Distribution: **Developer ID + notarization**, direct download — not the App Store (it's for you; App Store review adds friction for zero benefit, and sandbox-on keeps the option open). Data lives in the sandbox container's `Application Support/Keel/` — one folder containing `keel.sqlite`, the search index, and `Backups/`. Settings gets a "Reveal data folder in Finder" button; Time Machine covers durability, plus auto-backup (§6).

---

## 4. Concurrency & data flow

**Swift 6 language mode, strict concurrency, everywhere.** App target compiles with **default actor isolation = `@MainActor`** (Swift 6.2 mode setting) — the 2026-correct choice for app targets: UI code stops fighting sendability, and you opt *out* deliberately for the rare background piece. Package targets stay `nonisolated` by default; `KeelDomain` is pure `Sendable` values so it crosses any boundary freely.

Data flow, one pattern for the whole app:

1. View event → method on the feature's `@Observable` model (MainActor).
2. Model `await`s the store protocol (the GRDB implementation runs reads/writes on `DatabasePool`'s own executor via `try await pool.read/write`).
3. Store emits `StoreChange` on its `AsyncStream` (backed by `DatabaseRegionObservation`).
4. Interested feature models (and the search `Indexer`) re-fetch; SwiftUI re-renders.

Background work is limited to exactly three things, each on its own actor or task: **search indexing** (`actor Indexer` in `KeelSearch`, consumes debounced change events), **analytics aggregation** (pure functions in `KeelAnalytics` run in a `Task.detached` only when computing large ranges; day/week views compute inline — don't pre-optimize), and **export** (file writing off-main). No other queues, no Combine, no custom executors.

---

## 5. Search

Search is **derived data, always rebuildable** — immune to migration mistakes, cheap to change.

- **What:** every searchable entity is flattened to a `SearchDocument { kind, id, title, body, tagNames, projectName, date }`. Indexed: todos (title + details), notes (title + body), projects (name + outcome + status note), source takeaways, review bodies. Not indexed: time entries, raw durations (nobody searches "47 minutes").
- **How:** `protocol SearchIndex { func update(_ docs: [SearchDocument]); func remove(ids:); func search(_ query: String) -> [SearchHit]; func rebuildAll(from: AppStore) }`. Implementation: **FTS5 external-content tables in the main GRDB database** (tokenizer `unicode61`, prefix indexes on, BM25 ranking, `snippet()` for excerpts), kept in sync transactionally with writes. The protocol still exists so the index can be rebuilt from scratch or reimplemented without touching callers.
- **When:** `Indexer` actor subscribes to `StoreChange`, debounces 300 ms, re-indexes changed entities incrementally. Full rebuild on schema-version bump or via a Settings button. A full rebuild of a personal corpus is sub-second; lean on that instead of clever incremental correctness.
- **Later, cheap:** mirroring items into Core Spotlight (`CSSearchableItem`) so system-wide search finds notes. Not MVP; in-app Cmd+K is the primary surface.

---

## 6. Export / import

`KeelExport` is a first-class module because **the JSON export is also the backup format and the escape hatch between persistence technologies** — it de-risks the storage decision itself.

- **`ExportEnvelope`**: a versioned, `Codable`, full-fidelity snapshot — `{ schemaVersion: Int, exportedAt: Date, todos: [Todo], projects: [Project], … }` — built by reading through the store protocols (persistence-agnostic by construction). All cross-references are UUIDs, so the envelope round-trips relationships. Field-level mapping rules live in [03 §5](03-data-model.md).
- **Exporters** (each a small struct, no shared protocol needed until a third consumer exists):
  - `JSONArchiveExporter` / `JSONArchiveImporter` — lossless round-trip. The exporter ships in v0.1 week 1; the importer lands in v1.0 (import is what upgrades a backup into a restore — until then the SQLite file itself is the restore path).
  - `MarkdownVaultExporter` — a folder tree of `.md` files with YAML front matter (id, type, links, dates), deliberately Obsidian-compatible. This answers "what if I abandon this app" — the honest local-first promise.
  - `CSVTableExporter` — tabular entities only (time entries, todos) for spreadsheet analysis.
- **Auto-backup:** on app quit and daily, write a `JSONArchive` to `…/Application Support/Keel/Backups/`, rotate the last 14. ~30 lines of code, enormous trust payoff. (The SQLite file itself is also Time Machine-friendly; backups are belt-and-braces.)
- **External imports (Trello, Things, Goodreads, …):** later, each as a converter *into* `ExportEnvelope` — the envelope is the single interchange hub, so import pipelines never touch the store directly. Honestly: most one-time migrations should be throwaway scripts, not product features.

---

## 7. Future-proofing — only where a seam is nearly free

- **Local AI (Ollama / on-device models):** exactly one protocol in the app target, nothing more: `protocol AssistantProvider: Sendable { func complete(_ prompt: String) async throws -> String }`. No prompt-template engine, no streaming API, no model picker, no RAG plumbing — all of that is speculation until the first real feature (AI-assisted weekly review summary) exists. The `ExportEnvelope`/Markdown work incidentally provides perfect LLM context serialization for free. When embeddings become real, `sqlite-vec` joins the existing database — with the caveat that Apple's system SQLite disables runtime extension loading, so it must be compiled into the app and registered via `sqlite3_auto_extension()` before the first connection (or GRDB built against a custom SQLite): a day of build plumbing, not a drop-in ([ADR-001](adr/001-persistence-grdb-sqlite.md)).
- **EventKit calendar:** **no abstraction now.** The cheap insurance is data hygiene, not protocols: sessions and time entries already store absolute `Date` start/end plus stable UUIDs, which is everything a future two-way sync needs. Add a `CalendarBridge` when the feature is actually built.
- **Explicitly not abstracted yet:** sync/multi-device (no CRDTs, no tombstones, no "sync-ready" schema — UUID ids are sufficient insurance), iOS port (the package split gives domain portability for free; do not add `#if os` today), theming engine, plugin system, notification abstraction, analytics/telemetry (there is none, ever, by design).

---

## 8. Testing — proportionate to one person

Framework: **Swift Testing** (`@Test`, `#expect`) — it's 2026; no new XCTest.

1. **Domain rule tests** (highest value per line): rollover, staleness, streaks, triage transitions, review scheduling. Pure functions, instant, exhaustive. This is where "the system stays maintainable" is actually encoded.
2. **Store contract suite**: one parameterized test suite in `KeelStore` tests, run against `InMemoryStore` *and* the GRDB `KeelStoreLive` — both must pass the same suite. This is also the acceptance test for any future storage swap.
3. **Migration tests**: every `DatabaseMigrator` step runs in CI against a fixture copy of a real (anonymized) database file. Append-only migrations make this a loop, not a project.
4. **Exporter golden-file tests**: fixed `ExportEnvelope` in, checked-in Markdown/JSON/CSV out, string-compare. Plus a JSON round-trip property: export → import → export must be identical.
5. **Feature-flow tests**: `@MainActor` tests driving feature models against `InMemoryStore` — capture → triage → today → done; start timer → stop → entry exists. These replace 90% of what UI tests would cover, at 1% of the cost.
6. **Deliberately skipped:** XCUITest beyond a single launch smoke test (brittle, slow, and the solo dev *is* the daily UI test); snapshot tests (add later only if a design regression actually bites); mocking frameworks (the `InMemoryStore` is the only test double needed).

CI: one GitHub Actions macOS job — `swift test` on `KeelKit` (fast, the real coverage) + `xcodebuild build` on the app (catches integration breakage). Nothing more.

---

## Summary of rejected complexity (the point of this section)

TCA · per-view ViewModels · per-entity repositories · DI containers · Coordinators · micro-packages · views-in-packages · sync-ready schemas · EventKit/AI abstraction layers before their features exist · Combine · custom queues · XCUITest suites · network entitlement in v1. The architecture is four small ideas: **pure domain package, protocol-seamed store with a change stream, one observable model per feature, derived rebuildable search/export** — few enough that the one person who owns this system can hold all of it in their head.
