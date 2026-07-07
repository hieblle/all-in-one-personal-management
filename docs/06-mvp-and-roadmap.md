# 06 — MVP & Phased Roadmap

## 1. MVP definition

The candidate MVP from the original brief (dashboard, tasks, projects, notes, deep work timer, time tracking, daily review, search, local storage) is still ~3 apps' worth of work. A solo dev ships **one loop, done well**: *capture → today → do → review*. Everything else is degraded or out.

### v0.1 — "The Loop" (6–8 weeks of evenings, ~60–80 hrs)

Honest estimate: the hotkey/NSPanel/focus-return work is fiddly AppKit debugging (Spaces, key-status, multi-display), not AI-compressible boilerplate — budget 10–20 hrs for capture alone and **spike it in week 1**: it is both the flagship and the highest platform risk, so de-risk it before anything else. Further de-risking already applied below: JSON *import* deferred to v1.0 (export + copying the SQLite file is a real backup), ⌘K is quick-open only (no command palette — v0.1 has four lists, there is nothing to command), hotkey hardcoded to ⌥Space (recorder UI later), and no notarization for dogfood builds.

| Feature | v0.1 verdict | Detail |
|---|---|---|
| **Quick capture** | **IN — the flagship** | Global hotkey → floating one-line field → Enter → task lands in Inbox. No fields, no tags, no project picker. Enrichment happens at triage, never at capture. |
| **Tasks** | **IN, degraded** | Three buckets only: **Inbox / Today / Later**, plus Done. Statuses `anytime`, `doing`, `waiting`, `archived` are v1.0 (pure additive enum cases). **v0.1 triage keys: 1 Today/Tomorrow · 2 Later · ⌫ drop.** Optional due date — dated tasks may sit in Later until `anytime` ships (the no-dates-in-Later rule activates in v1.0). No estimates, no tags, no snooze, no recurrence. |
| **Morning plan** | **IN, degraded** | Opening Today and hand-picking tasks IS the plan; one "Start day" button stamps `Day.planConfirmedAt` and optionally names the day's focus goal. Candidate list = yesterday's leftovers + tasks due ≤48h. Soft-cap warning and weekly-review-flag candidates arrive in v1.0. |
| **Projects** | **DEGRADED to a label** | A project is a name. Tasks can point at one. No project page, milestones, decisions, open questions, review dates. The whole "project current state" vision is v1.0+. |
| **Deep work timer** | **IN, degraded** | Start/stop, one-line goal, optional task/project link, duration recorded. No distraction log, no ratings, no analytics. (The Now strip on Today keys off the running timer, not a `doing` status.) |
| **Time tracking** | **OUT as a feature** | Timer sessions ARE the time entries (one table — see [03 §4](03-data-model.md)). No manual entries, no categories, no summaries in v0.1. |
| **Daily review** | **IN, degraded to 3 minutes** | End-of-day sheet: (1) sweep unfinished Today + Inbox with the v0.1 keys, (2) see what got done, (3) name tomorrow's #1 thing. Answers and completion state persist on the day's **`Day` row** — the loop ledger that makes the kill criterion and Loop Closure Rate measurable. No structured question battery. |
| **Dashboard** | **DEGRADED: Today IS the dashboard** | Today's tasks + running timer + today's focus minutes. Zero widgets, zero configuration. |
| **Notes** | **OUT** | The daily review free-text line is the only prose in v0.1. Painful cut, correct cut. |
| **Search** | **DEGRADED** | Cmd+K quick-open: title-substring over tasks/projects, recents on empty query. No command actions, no FTS — both land in v1.0. |
| **Local storage** | **IN, minimal** | GRDB/SQLite ([ADR-001](adr/001-persistence-grdb-sqlite.md)), **4 tables: Task, Project, TimeEntry, Day.** JSON *export* from week 1 as the escape hatch (import lands v1.0). |

### v0.1 acceptance criteria

1. Capture a task from any app in **<2 seconds**, without leaving the current app (hotkey → type → Enter → focus returns).
2. Cold launch to interactive in **<2 seconds**.
3. Start a deep work session in **≤2 interactions** from anywhere in the app.
4. Daily review completes in **<3 minutes**, fully keyboard-driven.
5. Opening the app answers "what should I do now?" in **one glance, zero clicks**.
6. All data in one local SQLite file; **zero network calls** (no network entitlement); JSON export works.
7. Owner has replaced their current task tool with it for **5 consecutive workdays**.

### Kill criterion (evaluate at day 14 of dogfooding)

**Pivot/stop if any of:** app opened on <10 of 14 days (`Day.openedAt`); median capture-hotkey uses <1/day (`Task.origin == .capture`); daily review completed <7 of 14 days (`Day.reviewCompletedAt`); or you caught yourself back in Reminders/Notion/paper for real tasks. Every one of these is countable from the `Day` table and `Task.origin` — measured rules, not vibes. **Rule: retention failure is a core-loop failure — you may NOT fix it by adding features.** Fix capture speed, Today clarity, or review friction — or stop.

---

## 2. Phased roadmap

**Ordering thesis: habit before knowledge.** Notes, books, and backlinks only get maintained if the app is already open 5+ times a day for tasks and timing. Task/timer usage is compulsory-by-life; note-taking is optional-by-mood. Build the compulsory loop first so the knowledge layer inherits its traffic. (The opposite order — PKM first — is how you get a beautiful empty vault.)

### Phase 0.1 — "The Loop" (6–8 weeks, ~60–80 evening hrs)

As above. Exit gate: the kill criterion is passed after 14 days of dogfooding.

### Phase 1.0 — "Daily Driver" (next 8–10 weeks, ~60–80 hrs; AI-assisted coding cuts boilerplate ~2×)

Theme: make it impossible to want to go back. This phase completes the core loop as described across docs 01–05.

- Task statuses `anytime`, `waiting`, `doing` (timer-driven), `archived`; tags; time estimates; snooze (`showAfter`); quick-entry syntax (`#project @tag !fri ~30m`).
- **Project page v1**: outcome, status, derived next action, blocked list, linked tasks. (Open-questions/decisions sections arrive with Notes linking.)
- **Notes v1**: plain-Markdown notes with kinds, `[[wiki-links]]`, backlinks list, daily note. Checkbox→task promotion.
- **Weekly review**: pre-compiled week (done by project, hours vs. prior weeks, stale tasks, projects missing next actions, **time-by-project vs. stated focus — the attention-accounting verdict**), four reflection questions.
- **End-of-session ratings + distraction log** (they're the core deep-work loop, not analytics).
- Morning plan v1: full candidate list (weekly-review flags, snoozed arrivals), soft cap >5 warning.
- Manual time entries + categories; Time summary screen; menu bar timer.
- **Friction log**: a ⌘K command ("Log friction: …") appending a timestamped line to a pinned note — the counter behind the trigger table below.
- ⌘K command palette (actions + create); full-text search (FTS5); Markdown vault + JSON export **and import**; auto-backup rotation.

*Why this order:* projects and weekly review only make sense once weeks of task data exist; notes land only now that daily presence is proven.

### Phase 1.x — "Knowledge & Polish" (rolling, gated by the triggers below)

- Note↔anything linking maturity, inspector Links panel, backlink contexts.
- **Library, degraded**: `Source` entity ([03 §1.2](03-data-model.md)) for books — reading list + status + linked literature notes. Key ideas/quotes/action items = Markdown inside notes + `.actionFrom` links, not schema.
- Analytics v1: focus hours/day/week, per-project totals, streak line. Numbers and bars, no dashboards. Monthly totals surface in the monthly review.
- Recurring tasks (additive `RecurrenceRule` design from [03 §4](03-data-model.md)); monthly review; floating timer pill.

### Phase 2.0 — "Personal OS" (only if 1.x is genuinely lived-in)

- Goal entity; podcast sources in the Library (only if the plain-note form failed — see trigger below); dopamine fast module (same condition); calendar (read-only EventKit); imports; local AI (Ollama) review summaries; maybe iOS capture companion.

### Explicit "not before its trigger" list

Triggers are counted against the friction log and the `Day` table wherever possible; the few that can't be counted are explicitly judgment calls, decided at a monthly review — not in the moment.

| Deferred feature | Trigger condition to build it |
|---|---|
| Library (Source entity, books) | 30 consecutive days of task-module use (`Day` table) AND ≥20 notes written in-app |
| Podcasts in Library | **Recommend: never.** A note with kind `literature` + a source link covers it. Revisit only after 10+ podcast notes where the plain-note form demonstrably failed (friction log) |
| Dopamine fast module | Complete 2 fasts tracked as plain notes first; build only if the note version failed you (friction log) |
| Graph view | 200+ notes with 100+ manual links exist. (Honestly: likely never. A backlinks list gives 90% of the value.) |
| AI-assisted reviews | 8 consecutive weekly reviews completed manually — AI summarizes a habit, it can't create one |
| Calendar integration | ≥5 friction-log entries about scheduling pain |
| Imports (Trello etc.) | Write as one-off throwaway scripts at migration time, never as product features |
| Goal entity | 3 monthly reviews completed without it and found wanting (judgment call, made at a monthly review) |
| Person / Resource entities | The same concrete need logged 5 times in the friction log |
| iOS companion / sync | Repeated phone-capture friction-log entries; interim: an Apple Shortcut appending to an inbox file the Mac app ingests |

---

## 3. Risks of overbuilding — how THIS project dies

1. **Schema perfectionism.** Modeling all 14 entities and their relationship lattice before writing UI. *Rule: v0.1 ships 4 tables; a column may only be added in the same week a shipped screen displays it. GRDB migrations are cheap and append-only — earn every field.* (The full model in [03](03-data-model.md) is a map, not a build order.)
2. **Dashboard kitchen-sink.** The "answers what should I focus on now" screen becomes a widget zoo answering nothing. *Rule: Today = list + timer + one status line, forever ([05 §2.1](05-ui-design.md)). A fragment is added only after three same-week "where is X?" friction-log entries.*
3. **Analytics before data.** Building focus-quality charts in week 2 over 6 sessions of data. *Rule: no chart until 30 days of real data exist; every analytics feature starts life as a single number.*
4. **Tool-tinkering as procrastination.** Building the productivity system becomes the substitute for being productive. *Rule: dev time is tracked in the app itself under its own project; if dev hours exceed deep-work-on-actual-goals hours for 2 consecutive weeks, feature freeze until they don't. (Self-enforced by the same person doing the overbuilding — named here so the weekly review can call it out.)*
5. **Review flows nobody completes.** Ten structured questions nightly is a design for guilt. *Rule: any review must complete in <3 minutes (daily) / <30 (weekly); if a review is skipped 3 days running, delete a question — the review adapts to you, never the reverse.*
6. **Capture friction creep.** Each new entity (tags, projects, estimates) wants a field on the capture panel. *Rule: quick capture is one text field, forever. Structure is added at triage. Syntax tokens are allowed because they're optional and inline.*
7. **Architecture astronautics.** "Clean modular architecture" becomes protocol soup for a single-user local app. *Rule: the ceiling is what's in [04](04-architecture.md) — one local package, store protocols added only in the release that ships their tables, one observable model per feature. Nothing gets a protocol until it has a second implementation or a test that needs one.*
8. **Storage second-guessing.** Rewriting the persistence layer mid-flight because a blog post said so. *Rule: the decision is made ([ADR-001](adr/001-persistence-grdb-sqlite.md)); JSON export from week 1 is the permanent escape hatch; no storage rewrites before 2.0, and only then if the ADR's escape-hatch condition is actually met.*

**The one-line summary:** ship a hotkey, three lists, a timer, and a 3-minute review in eight weeks; earn every feature after that with usage data from your own life.
