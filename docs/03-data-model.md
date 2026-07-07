# 03 — Core Data Model

Storage-agnostic in shape (plain records; maps 1:1 to GRDB record structs — see [ADR-001](adr/001-persistence-grdb-sqlite.md)). 16 entities total; 9 in the MVP; 3 in v0.1. Everything below was pressure-tested against the mandate: *the enemy is an overbuilt system nobody maintains.* Cuts and their reasons are called out inline and in the appendix.

---

## 0. Global conventions

These are model rules, not suggestions — several later guarantees depend on them.

- **Every entity** has `id: UUID`, `createdAt: Date`, `modifiedAt: Date`. Not repeated below.
- **All enums persist as String raw values** (`"inbox"`, not `0`). New cases are additive and never renumber anything.
- **All long-form text fields are Markdown Strings.** No attributed-string/RTF blobs, ever. This single rule is what makes export trivial (§5) and search cheap (plain-text FTS).
- **No stored derived data.** Durations, streaks, backlinks, "next action," analytics — all computed. Nothing to migrate when the computation changes.
- **Archive, don't delete.** Hard delete exists but is rare; delete rules below assume it.
- **Schema changes are additive-only:** new nullable fields, new tables, new enum cases. Fields are never renamed or repurposed.

---

## 1. Entity catalog

### 1.1 MVP entities

#### Task — a single actionable item

```swift
struct Task {
  var title: String
  var details: String?          // Markdown
  var status: TaskStatus        // default .inbox
  var dueDate: Date?            // hard external deadline only
  var estimatedMinutes: Int?
  var waitingFor: String?       // human-readable blocker, meaningful when .waiting
  var completedAt: Date?        // set iff status == .done (kept when archived after done)
  var projectId: UUID?          // typed FK (see §2)
  var sortOrder: Double         // manual ordering within its list (fractional insert)
}
```

**Deliberately cut: a `priority` field.** Prioritization in the Andreessen method *is* the act of moving a task to `today` and dragging it to the top. A stored priority enum is where honesty goes to die — everything becomes "high" within a month. `sortOrder` + triage is the whole mechanism.

**TaskStatus** — the three Andreessen lists are statuses, and the exact semantics matter:

| State | Meaning | Legal transitions out |
|---|---|---|
| `inbox` | Captured, untriaged. Sole target of quick capture. | → today, anytime, later, done (trivial wins), archived (discard) |
| `today` | Committed for *today* (the daily list). End-of-day review disposes leftovers. | → doing, waiting, anytime, later, done |
| `anytime` | The main list: triaged, committed, not scheduled for today. | → today, waiting, later, done, archived |
| `later` | Someday/maybe; the pressure-release valve. No dates allowed — setting a date promotes it out. Ages visibly after 30 days. | → anytime, today, archived |
| `doing` | Actively worked right now. **Timer-driven only:** starting a deep-work session on a task sets it; ending the session returns it to `today`. Never set by hand. | → today (session end), waiting, done |
| `waiting` | Blocked on someone/something external; `waitingFor` says what. | → today, anytime, done |
| `done` | Completed; `completedAt` set. | → archived, today (reopen; clears `completedAt`) |
| `archived` | Out of every list; search/export only. A respectable outcome, not a failure. | → anytime (restore) |

Everything else (e.g. `archived → doing`) is illegal; the app funnels through the states above. v0.1 ships with only `inbox / today / later / done` active — `anytime`, `doing`, `waiting`, `archived` arrive in v1.0, which is a pure enum-case addition (see [06](06-mvp-and-roadmap.md)).

#### Project — a multi-task outcome that must show its current state

```swift
struct Project {
  var name: String
  var outcome: String?          // "done when…" — Markdown, one paragraph
  var statusNote: String?       // one-line current state; refreshed at review ("blocked on X", "shipping this week")
  var status: ProjectStatus
  var targetDate: Date?
  var completedAt: Date?
  var nextReviewAt: Date?       // drives the "stale project" prompt
  var sortOrder: Double
}
```

The project page (goal / next action / blocked / what changed) is **derived**: goal = `outcome`, next action = the top `today`/`anytime` task with this `projectId` (or one explicitly pinned), blocked = its `waiting` tasks, decisions/open questions = linked Notes of kind `.decision`/`.idea`, what changed = most recent linked notes and completed tasks. **Deliberately cut: a `Milestone` entity and a stored `nextActionTaskId`** — a milestone is a task with a due date; a stored next-action pointer goes stale the moment you complete it.

**ProjectStatus:**

| State | Meaning | Transitions out |
|---|---|---|
| `active` | Being pushed; in sidebar; should always have a next action. | → incubating, onHold, done |
| `incubating` | Someday/maybe; collapsed in sidebar, surfaced in weekly review. | → active, archived |
| `onHold` | Blocked/paused; `statusNote` must say why. | → active, archived |
| `done` | Outcome reached; `completedAt` set. | → archived, active (reopen) |
| `archived` | Search/export only. | → incubating (restore) |

#### Note — any piece of written knowledge (one entity for all note types)

```swift
struct Note {
  var title: String?            // nil ⇒ UI derives from first line of body
  var body: String              // Markdown
  var kind: NoteKind
  var date: Date?               // calendar anchor for .daily / .meeting
  var pinned: Bool              // default false
}
```

**NoteKind:** `general, daily, meeting, idea, reflection, learning, decision, literature`. `literature` covers book/podcast/article notes — *which* book is a Link (role `.source`), not a kind. One daily note per date (app-enforced uniqueness on `kind + date`).

**Note has zero typed foreign keys.** It is the archetypal "links to anything" entity; all its relationships go through `Link` (§2). This is the bright-line rule that keeps Phase 2 free.

#### TimeEntry — one contiguous block of tracked time (deep work included — see §4/P1)

```swift
struct TimeEntry {
  var startedAt: Date
  var endedAt: Date?            // nil = timer currently running
  var category: TimeCategory    // deepWork, admin, learning, meetings, personal, recovery
  var note: String?
  var taskId: UUID?             // typed FKs — hit on every analytics query
  var projectId: UUID?
  // Deep-work block: meaningful only when category == .deepWork (app-enforced)
  var focusGoal: String?        // free text per session — NOT a Goal entity (see §4/P3)
  var focusQuality: Int?        // 1–5
  var energyAfter: Int?         // 1–5
  var distractionCount: Int?
  var distractionNotes: String? // one per line, Markdown
}
```

Invariants (app-enforced, storage-agnostic): `endedAt > startedAt`; at most one row with `endedAt == nil`; duration is always derived. No pause support — stopping and starting a new entry *is* the pause, and it keeps the model honest.

#### Review + ReviewAnswer — structured cadence, freeform content (see §4/P2)

```swift
struct Review {
  var type: ReviewType          // daily, weekly, monthly, project, goal
  var periodStart: Date
  var periodEnd: Date
  var status: ReviewStatus      // draft → completed (completedAt set; answers frozen by convention)
  var completedAt: Date?
  var summary: String?          // optional freeform close-out, Markdown
}
struct ReviewAnswer {
  var reviewId: UUID            // typed FK, cascade
  var promptKey: String         // stable template-question id, e.g. "weekly.energy_drainers"
  var question: String          // SNAPSHOT of the question text as asked
  var answer: String            // Markdown
  var sortOrder: Int
}
```

One completed review per `(type, periodStart)` (app-enforced). Templates live in code, versioned by `promptKey`; snapshotting `question` means editing a template never corrupts history. Project/goal reviews name their subject via a Link with role `.subject` — no nullable polymorphic FK on the header. Items the review references (stale tasks, this week's sessions) are Links with role `.reviewed`, but the *prose in the answer is the source of truth* — links are navigation sugar (see §4/P2).

#### Tag + TagAssignment — flat labels on anything

```swift
struct Tag        { var name: String }   // unique, normalized lowercase
struct TagAssignment {
  var tagId: UUID
  var targetKind: EntityKind
  var targetId: UUID
}                                        // unique on (tagId, targetKind, targetId)
```

#### Link — the universal cross-entity reference (full defense in §2)

```swift
struct Link {
  var sourceKind: EntityKind
  var sourceId: UUID
  var targetKind: EntityKind
  var targetId: UUID
  var role: LinkRole            // default .related
  var note: String?             // optional "why" annotation
}
enum EntityKind: String { case task, project, note, timeEntry, review, book, podcast, podcastEpisode, goal, dopamineFast, person, resource }
enum LinkRole:  String { case related, subject, source, actionFrom, waitingOn, reviewed, reference }
```

Unique on `(sourceKind, sourceId, targetKind, targetId, role)`; self-links forbidden. Directional in storage, symmetric in UI: "backlinks" = querying the target side. No stored backlink data.

### 1.2 Phase 2 entities (bolt on with zero migration — see §3)

```swift
struct Book {
  var title: String; var author: String?
  var status: BookStatus        // backlog → reading → finished | abandoned; finished → reading (reread)
  var startedAt: Date?; var finishedAt: Date?
  var rating: Int?              // 1–5
  var takeaways: String?        // Markdown; quotes/key ideas are linked Notes(.literature), action items are linked Tasks
}
struct Podcast { var title: String; var url: String?; var notes: String? }
struct PodcastEpisode {
  var podcastId: UUID           // typed FK, cascade
  var title: String; var url: String?
  var status: EpisodeStatus     // backlog → listened → processed (notes captured, actions extracted)
  var listenedAt: Date?
  var takeaways: String?
}
struct DopamineFast {
  var title: String
  var rules: String             // Markdown: allowed / restricted activities
  var startAt: Date; var plannedEndAt: Date; var actualEndAt: Date?
  var status: FastStatus        // planned → active → completed | broken (rule violated early; actualEndAt set)
  var beforeReflection: String?; var afterReflection: String?
  var cravingLog: String?       // append-only Markdown lines, app-timestamped ("- 2026-07-07 14:32 …")
}                               // streaks = computed over completed fasts. Deliberately NOT a CravingEntry child table —
                                // a timestamped text log answers "pattern review" without another table to maintain.
struct Goal {
  var title: String; var why: String?
  var status: GoalStatus        // active, paused, achieved, dropped
  var targetDate: Date?
}                               // relationships to projects/books/notes: Link only
struct Person   { var name: String; var notes: String? }        // Link only (meeting → person, task —waitingOn→ person)
struct Resource { var title: String; var url: String?; var note: String? }  // Link only
```

---

## 2. Relationship map and the linking decision

**Decision: BOTH mechanisms, with a bright-line rule.**

- **Typed FK** when the relationship is *structural ownership or a hot analytics path*: it appears in list predicates on every screen, needs a real delete rule, and its cardinality is fixed. There are exactly five: `Task.projectId`, `TimeEntry.taskId`, `TimeEntry.projectId`, `PodcastEpisode.podcastId`, `ReviewAnswer.reviewId`.
- **Polymorphic `Link`** for everything else — the associative long tail (note→book, review→project, task→person, note→note…).

Why not Link-only? "Tasks in this project, grouped by status" and "hours per project this week" are the two hottest queries in the app; forcing them through a polymorphic join table costs an indirection on every dashboard render and makes cascade/nullify rules unenforceable where they matter most. Why not typed-FKs-only? Note alone would need ~10 nullable FKs today and a **schema migration for every Phase 2 entity** — exactly the bolt-on failure mode we're designing out. Two mechanisms with a crisp rule is simpler than either extreme pretending to cover both jobs.

**Full relationship table:**

| Relationship | Cardinality | Mechanism | On delete |
|---|---|---|---|
| Project → Task | 1:N | `Task.projectId` | **Nullify** (tasks outlive projects; UI offers archive first) |
| Task → TimeEntry | 1:N | `TimeEntry.taskId` | **Nullify** — time history is never destroyed |
| Project → TimeEntry | 1:N | `TimeEntry.projectId` | **Nullify** — same |
| Podcast → PodcastEpisode | 1:N | `PodcastEpisode.podcastId` | **Cascade** |
| Review → ReviewAnswer | 1:N | `ReviewAnswer.reviewId` | **Cascade** |
| Tag ↔ anything | M:N | `TagAssignment` | Tag deleted ⇒ cascade assignments; target deleted ⇒ app-level cascade |
| anything ↔ anything | M:N | `Link` | **App-level cascade, both endpoints** |

Honest caveat: polymorphic rows can't get DB-level referential integrity. So: deleting any entity removes its `Link` and `TagAssignment` rows *in the same transaction* (one shared `deleteWithReferences()` code path), plus a debug-build orphan sweep as belt-and-braces. This is the tax for the bolt-on guarantee, and it's cheap because hard deletes are rare (archive is the norm).

---

## 3. MVP vs later, and the bolt-on guarantees

**v0.1 (3 tables + meta):** Task, Project, TimeEntry — the capture → today → do → review loop needs nothing else ([06 §1](06-mvp-and-roadmap.md)).
**MVP / v1.0 (9 tables):** + Note, Review, ReviewAnswer (daily + weekly in UI — the model already supports all five types), Tag, TagAssignment, Link.
**Phase 2 (7 tables):** Book, Podcast, PodcastEpisode, DopamineFast, Goal, Person, Resource — each gated by a usage trigger, not a roadmap date.
**Never (cut):** Milestone, DeepWorkSession, CravingEntry, per-type note entities, stored backlinks, RecurrenceRule (reserved design, §4/P3).

**Three design decisions that guarantee Phase 2 bolts on without touching existing fields:**

1. **`Link` and `TagAssignment` are polymorphic with String-backed `EntityKind` from day one.** Shipping Book means: new table + new enum case. Zero ALTERs on existing tables, zero row rewrites, and day-one notes can immediately link to books.
2. **One `Note` (with `kind`) and one `TimeEntry` (with `category` + nullable focus block).** Book notes, podcast notes, goal reflections are *data* (`kind` + a Link), not new tables. New time categories are a raw-value string away. The tempting alternative — `BookNote`, `MeetingNote`, `DeepWorkSession` as siblings — is precisely the schema that forces migrations later.
3. **Additive-only discipline:** String enums, UUIDs (no autoincrement coupling, stable across export/import), no repurposed fields, derived values never stored. Every Phase 2 feature lands as new-nullable-field or new-table. If a feature can't be expressed that way, the feature gets redesigned, not the base schema.

---

## 4. The three hardest problems — resolved

**P1. DeepWorkSession vs TimeEntry: ONE entity (`TimeEntry`).**
Two entities means: two timers, double-counted or gap-riddled daily totals, and every analytics query UNIONing two tables forever. Deep work is a *property of a block of time*, not a different kind of time — so it's `category == .deepWork` plus five nullable fields. Rejected alternative: a 1:1 `DeepWorkDetail` satellite table — schema purity bought with a join on every dashboard render and a two-row write per session. Five nullable columns on a personal database is not a cost. Manual time entries and timer entries are also the same thing (a timer is just a row whose `endedAt` arrives later).

**P2. Reviews referencing heterogeneous items + structured-vs-note: STRUCTURED HEADER, FREEFORM ANSWERS, SNAPSHOT-FIRST REFERENCES.**
A review-as-templated-note can't answer "did I review this week?" or drive streaks, pre-population, and guided flows; a fully-structured review (typed fields per question) fossilizes the first draft of the questions into the schema. The hybrid: `Review` header (queryable cadence/status) + ordered `ReviewAnswer` rows keyed by `promptKey` with the question text snapshotted — templates evolve freely in code, history stays intact. The heterogeneous-reference problem (a weekly review touching tasks, projects, sessions, time entries) is exactly what `Link` (role `.reviewed` / `.subject`) exists for — no `reviewedTaskIds` arrays, no per-type join tables. Critical subtlety: linked items keep living — tasks get archived, retitled, deleted. So the **prose in the answer is the historical record; Links are navigation**, and a dangling-then-cleaned link never corrupts a review.

**P3. Recurring tasks — NOT in v1; and Goal — NOT an entity in v1.**
*Recurrence:* the method is anti-over-planning; "empty inbox + pick today's list" plus the daily review already resurfaces routine work, and recurrence engines are the single biggest complexity sink in task apps. Reserved design for later, fully additive: a `RecurrenceRule` table (frequency, interval, weekday mask, `nextFireAt`) pointing at a hidden template Task; on day-change the app **spawns a fresh Task into `inbox`/`today`** — it never auto-reopens a completed task, so completion history stays honest. One new table + one nullable `Task.recurrenceRuleId`.
*Goal:* in v1 a "goal" is either a Project (if it has actions) or a pinned Note (if it's a direction) — shipping a Goal entity before the review habit exists is the canonical overbuild: a table of aspirations nobody links anything to. The per-session `focusGoal` is deliberately a String, not an FK. When Goal ships in Phase 2, `EntityKind.goal` + `ReviewType.goal` already exist in the model, so it retrofits with zero migration.

---

## 5. Export mapping (Markdown + JSON + CSV)

**JSON is the canonical, lossless, round-trippable layer.** One folder: `manifest.json` (`schemaVersion`, `exportedAt`, `appVersion`) + one array file per entity (`tasks.json`, `notes.json`, … `links.json`, `tags.json`, `tagAssignments.json`). Encoding rules fall straight out of §0: UUIDs as strings, dates as ISO-8601 UTC, enums as raw strings, nil omitted. Because `Link`/`TagAssignment` rows carry `(kind, id)` pairs, **the entire relationship graph exports as two plain files** — no per-entity relationship serialization logic. Import = upsert-by-id; importers ignore unknown keys, exporters never rename fields (additive-only, §0), so old exports always re-import.

**Markdown is the human/Obsidian layer — deliberately lossy, regenerated.**

- `Notes/<yyyy-mm-dd or slug>-<shortid>.md` — YAML front matter (`id`, `kind`, `created`, `tags`), body **verbatim** (it's already Markdown — the §0 rule means zero conversion loss). Cross-entity Links render as relative markdown links where the target has a file, plain text otherwise.
- `Projects/<name>.md` — generated state page: status line, outcome, task checklist (`- [ ] Title <!-- id:UUID -->`), linked notes/decisions.
- `Reviews/<type>/<periodStart>.md` — `## question` / answer sections, in `sortOrder`.
- `Books/<title>.md`, `Fasts/<start>.md` — front matter + takeaways/reflections verbatim.
- Tasks additionally flattened to `tasks.md` grouped by status.

**CSV** for the tabular/analytic records only: `time_entries.csv` (one row per entry, focus columns included) — what you'd actually open in a spreadsheet.

**Round-trip contract, stated plainly:** JSON re-imports everything; Markdown re-import is supported for note *bodies* only (matched via front-matter `id`); everything else in the Markdown tree is regenerate-only. Trying to make generated project pages bidirectionally editable is a parser swamp with no payoff for a solo local-first app.

---

## Appendix — deliberately cut, and why

| Cut | Instead |
|---|---|
| `Task.priority` | Triage into `today` + manual `sortOrder` *is* prioritization |
| `Milestone` entity | A task with a due date |
| `DeepWorkSession` entity | `TimeEntry(category: .deepWork)` |
| Per-type note entities | `Note.kind` + Link |
| `CravingEntry` table | Timestamped Markdown log lines on the fast |
| Stored backlinks / `nextActionTaskId` | Derived queries |
| Recurrence engine (v1) | Daily review; reserved additive design |
| `Goal` entity (v1) | A project or a pinned note; retrofit is free |
| Rich-text blobs | Markdown Strings everywhere |
