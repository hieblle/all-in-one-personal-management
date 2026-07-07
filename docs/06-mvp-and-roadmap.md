# 06 — MVP & Phased Roadmap

## 1. MVP definition

The candidate MVP from the original brief (dashboard, tasks, projects, notes, deep work timer, time tracking, daily review, search, local storage) is still ~3 apps' worth of work. A solo dev in 4–6 weeks of evenings ships **one loop, done well**: *capture → today → do → review*. Everything else is degraded or out.

### v0.1 — "The Loop" (4–6 weeks of evenings, ~40–60 hrs)

| Feature | v0.1 verdict | Detail |
|---|---|---|
| **Quick capture** | **IN — the flagship** | Global hotkey → floating one-line field → Enter → task lands in Inbox. No fields, no tags, no project picker. Enrichment happens at triage, never at capture. |
| **Tasks** | **IN, degraded** | Three buckets only: **Inbox / Today / Later**, plus Done. Statuses `anytime`, `doing`, `waiting`, `archived` are v1.0 (pure additive enum cases). Optional due date. No estimates, no tags, no recurrence. |
| **Projects** | **DEGRADED to a label** | A project is a name. Tasks can point at one. No project page, milestones, decisions, open questions, review dates. The whole "project current state" vision is v1.0+. |
| **Deep work timer** | **IN, degraded** | Start/stop, one-line goal, optional task/project link, duration recorded. No distraction log, no ratings, no analytics. (The Now strip on Today keys off the running timer, not a `doing` status.) |
| **Time tracking** | **OUT as a feature** | Timer sessions ARE the time entries (one table — see [03 §4](03-data-model.md)). No manual entries, no categories, no summaries in v0.1. |
| **Daily review** | **IN, degraded to 3 minutes** | End-of-day sheet: (1) sweep unfinished Today + Inbox with 1/2/3/⌫ keys, (2) see what got done, (3) name tomorrow's #1 thing. One optional free-text line. No structured question battery. |
| **Dashboard** | **DEGRADED: Today IS the dashboard** | Today's tasks + running timer + today's focus minutes. Zero widgets, zero configuration. |
| **Notes** | **OUT** | The daily review free-text line is the only prose in v0.1. Painful cut, correct cut. |
| **Search** | **DEGRADED** | Cmd+K, title-substring over tasks/projects. FTS5 lands with Notes in v1.0. |
| **Local storage** | **IN, minimal** | GRDB/SQLite ([ADR-001](adr/001-persistence-grdb-sqlite.md)), **≤4 tables** (Task, Project, TimeEntry, Meta). JSON export from week 1 as the escape hatch. |

### v0.1 acceptance criteria

1. Capture a task from any app in **<2 seconds**, without leaving the current app (hotkey → type → Enter → focus returns).
2. Cold launch to interactive in **<2 seconds**.
3. Start a deep work session in **≤2 interactions** from anywhere in the app.
4. Daily review completes in **<3 minutes**, fully keyboard-driven.
5. Opening the app answers "what should I do now?" in **one glance, zero clicks**.
6. All data in one local SQLite file; **zero network calls** (no network entitlement); JSON export works.
7. Owner has replaced their current task tool with it for **5 consecutive workdays**.

### Kill criterion (evaluate at day 14 of dogfooding)

**Pivot/stop if any of:** app opened on <10 of 14 days; median capture-hotkey uses <1/day; daily review completed <7 of 14 days; or you caught yourself back in Reminders/Notion/paper for real tasks. **Rule: retention failure is a core-loop failure — you may NOT fix it by adding features.** Fix capture speed, Today clarity, or review friction — or stop.

---

## 2. Phased roadmap

**Ordering thesis: habit before knowledge.** Notes, books, and backlinks only get maintained if the app is already open 5+ times a day for tasks and timing. Task/timer usage is compulsory-by-life; note-taking is optional-by-mood. Build the compulsory loop first so the knowledge layer inherits its traffic. (The opposite order — PKM first — is how you get a beautiful empty vault.)

### Phase 0.1 — "The Loop" (4–6 weeks, ~40–60 evening hrs)

As above. Exit gate: the kill criterion is passed after 14 days of dogfooding.

### Phase 1.0 — "Daily Driver" (next 8–10 weeks, ~60–80 hrs; AI-assisted coding cuts boilerplate ~2×)

Theme: make it impossible to want to go back. This phase delivers the full MVP described across docs 01–05.

- Task statuses `anytime`, `waiting`, `doing` (timer-driven), `archived`; tags; time estimates; quick-entry syntax (`#project @tag !fri ~30m`).
- **Project page v1**: outcome, status, derived next action, blocked list, linked tasks. (Still no open-questions/decisions sections — those arrive with Notes linking.)
- **Notes v1**: plain-Markdown notes with kinds, `[[wiki-links]]`, backlinks list, daily note. Checkbox→task promotion.
- **Weekly review**: pre-compiled week (done by project, hours vs. prior weeks, stale tasks, projects missing next actions), four reflection questions.
- Manual time entries + categories; Time summary screen; menu bar timer.
- Full-text search (FTS5); Markdown vault + JSON export; auto-backup rotation.

*Why this order:* projects and weekly review only make sense once weeks of task data exist; notes land only now that daily presence is proven.

### Phase 1.x — "Knowledge & Polish" (rolling, gated by the triggers below)

- Note↔anything linking maturity, inspector Links panel, backlink contexts.
- **Books module, degraded**: reading list + status + linked literature notes. Key ideas/quotes/action items = Markdown headings inside notes + `.actionFrom` links, not schema.
- Analytics v1: focus hours/day/week, per-project totals, streak line, attention-accounting table in weekly review. Numbers and bars, no dashboards.
- End-of-session ratings + distraction log; recurring tasks (additive `RecurrenceRule` design from [03 §4](03-data-model.md)); monthly review.

### Phase 2.0 — "Personal OS" (only if 1.x is genuinely lived-in)

- Goal entity; podcast episodes in Library; dopamine fast (if the note-based version failed — see triggers); calendar (read-only EventKit); imports; local AI (Ollama) review summaries; maybe iOS capture companion.

### Explicit "not before its trigger" list

| Deferred feature | Trigger condition to build it |
|---|---|
| Books module | 30 consecutive days of task-module use AND ≥20 notes written in-app |
| Podcasts module | **Recommend: never as a module.** A note with kind `literature` + a source link covers it. Revisit only after 10+ podcast notes where the plain-note form demonstrably failed |
| Dopamine fast module | Complete 2 fasts tracked as plain notes first; build only if the note version failed you |
| Graph view | 200+ notes with 100+ manual links exist. (Honestly: likely never. A backlinks list gives 90% of the value.) |
| AI-assisted reviews | 8 consecutive weekly reviews completed manually — AI summarizes a habit, it can't create one |
| Calendar integration | Scheduling pain explicitly logged in ≥5 weekly reviews |
| Imports (Trello etc.) | Write as one-off throwaway scripts at migration time, never as product features |
| Goal entity | 3 monthly reviews completed without it and found wanting |
| Person / Resource entities | The same concrete need appears 5 times in real use |
| iOS companion / sync | Phone-capture pain logged repeatedly; interim: an Apple Shortcut appending to an inbox file the Mac app ingests |

---

## 3. Risks of overbuilding — how THIS project dies

1. **Schema perfectionism.** Modeling all 16 entities and their relationship lattice before writing UI. *Rule: v0.1 ships ≤4 tables; a column may only be added in the same week a shipped screen displays it. GRDB migrations are cheap and append-only — earn every field.* (The full model in [03](03-data-model.md) is a map, not a build order.)
2. **Dashboard kitchen-sink.** The "answers what should I focus on now" screen becomes a widget zoo answering nothing. *Rule: Today = list + timer + one status line, forever ([05 §2.1](05-ui-design.md)). A fragment is added only after you've asked "where is X?" three times in one week — logged, not remembered.*
3. **Analytics before data.** Building focus-quality charts in week 2 over 6 sessions of data. *Rule: no chart until 30 days of real data exist; every analytics feature starts life as a single number.*
4. **Tool-tinkering as procrastination.** Building the productivity system becomes the substitute for being productive. *Rule: dev time is tracked in the app itself under its own project; if dev hours exceed deep-work-on-actual-goals hours for 2 consecutive weeks, feature freeze until they don't.*
5. **Review flows nobody completes.** Ten structured questions nightly is a design for guilt. *Rule: any review must complete in <3 minutes (daily) / <30 (weekly); if a review is skipped 3 days running, delete a question — the review adapts to you, never the reverse.*
6. **Capture friction creep.** Each new entity (tags, projects, estimates) wants a field on the capture panel. *Rule: quick capture is one text field, forever. Structure is added at triage. Syntax tokens are allowed because they're optional and inline.*
7. **Architecture astronautics.** "Clean modular architecture" becomes protocol soup for a single-user local app. *Rule: the ceiling is what's in [04](04-architecture.md) — one local package, six store protocols, one observable model per feature. Nothing gets a protocol until it has a second implementation or a test that needs one.*
8. **Storage second-guessing.** Rewriting the persistence layer mid-flight because a blog post said so. *Rule: the decision is made ([ADR-001](adr/001-persistence-grdb-sqlite.md)); JSON export from week 1 is the permanent escape hatch; no storage rewrites before 2.0, and only then if the ADR's escape-hatch condition is actually met.*

**The one-line summary:** ship a hotkey, three lists, a timer, and a 3-minute review in six weeks; earn every feature after that with usage data from your own life.
