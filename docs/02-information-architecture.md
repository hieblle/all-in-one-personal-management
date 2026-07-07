# 02 — Information Architecture

## 1. Top-level navigation (sidebar)

`NavigationSplitView`: sidebar → content → optional inspector. The sidebar is short, fixed, and never user-configurable in v1.

```
 FOCUS
   ⭐ Today          ← default view; the dashboard. Opens on launch.
   📥 Inbox          ← unprocessed captures (the ONLY badge in the app; collapsed-disclosure
                        counts like "Someday (4)" are exempt — they quantify what's hidden)
   📚 Anytime        ← the main list: committed work, no date
   ⏳ Later          ← someday/maybe; the pressure-release valve
   ✓  Logbook        ← done + archived, read-only
 PROJECTS
   ● Thesis rewrite
   ● Course launch
   ○ Home office     ← ○ = on hold, dimmed
   ▸ Someday (4)     ← incubating projects, collapsed
 LIBRARY
   📝 Notes
 TRACK
   ◎ Deep Work
   ◷ Time
   ↻ Reviews
```

**Deliberately NOT top-level:**

- **Search** — a Cmd+K overlay, not a place. A search "destination" encourages browsing instead of retrieving.
- **Tags** — a filter affordance inside Tasks/Notes, not a navigation tree. Tag hierarchies rot.
- **Books / Podcasts** — post-MVP. When they arrive, one combined **Library → Reading** item, not two modules.
- **Dopamine Fast** — post-MVP if ever; surfaces as a status chip on Today, configured from a Settings-level sheet. It's a ritual, not a workspace.
- **Goals** — not a place at all (see §2).
- **Analytics** — a "Stats" page inside Deep Work / Time. A standalone analytics section invites dashboard-polishing instead of working.
- **Archive** — a filter state (Logbook), never a location you organize.
- **Quick capture** — global-hotkey floating panel, deliberately outside the window entirely. Capture must not require the app to be frontmost, or even open.

Ordering rationale: the top items are the daily loop (see what matters → triage → execute). Everything below supports that loop. Today is first because its job is to answer "what now?" — if the user ever stops launching into it, the design has failed.

## 2. Object model — the user's mental model

Users think in four nouns: **"things I must do" (Task), "things I'm working toward" (Project), "things I know/wrote" (Note), "time I spent" (TimeEntry)**. Everything else is supporting cast or cuttable.

**Primary entities (MVP):**

| Entity | Notes |
|---|---|
| **Task** | Atomic. Lists = statuses: inbox / today / anytime / later / waiting, plus doing (timer-driven), done, archived. Optional: deadline, estimate, project, tags. |
| **Project** | Container + state: goal, status, derived next action, review date. |
| **Note** | One entity, many *kinds* (daily, meeting, idea, literature, decision…). Kind is a lightweight enum, not a subclass — all notes share linking, search, and storage. |
| **TimeEntry** | One entity for all time. A "deep work session" is a TimeEntry with `category = deepWork` plus optional focus metadata (goal, focus rating, distraction count, post-note). |

**Supporting (MVP):** **Day** (the loop ledger — one row per calendar day: plan confirmed, review completed, focus goal; it's what makes Loop Closure Rate and the kill criterion measurable), **Tag** (flat, freeform, shared across entities), **Link** (the generic relationship record, §3), **Review** (structured header + Markdown body, weekly/monthly; daily review state lives on Day — see [03 §4](03-data-model.md)).

**Merged or cut — the ruthless list:**

- **DeepWorkSession → merged into TimeEntry.** Two parallel time systems guarantee double-entry and inconsistent analytics. One table, one timer UI; deep-work fields are nullable columns. The biggest single simplification available.
- **Goal → cut as entity (v1).** A goal is either (a) a Project with a long horizon, or (b) a sentence you re-read during weekly review — i.e., a pinned Note. Goal-as-entity breeds OKR trees nobody maintains. Retrofit in Phase 2 is free (see [03 §4](03-data-model.md)).
- **Resource → cut.** It's a URL + title. Store as links inside Project/Note bodies. Promoting it to an entity creates a bookmark manager inside a task manager.
- **Person → cut for MVP.** Solo user; "people" are mostly meeting-note mentions. A `[[Person Name]]` wiki-link to a Note covers 95% at zero schema cost. Promote later only if CRM-ish needs emerge.
- **Book / Podcast / PodcastEpisode → deferred, and merged when built.** One `Source` entity with a kind field ([03 §1.2](03-data-model.md)) backs the whole Library; the knowledge payload (key ideas, quotes, actions) lives in linked Notes, not in schema.
- **Milestone → cut.** A milestone is a task with a due date; the project gets one optional target date.
- **DopamineFast → deferred.** When built: one small entity (rules, start/end, reflections) that does not participate in the link graph.

Net result: **MVP schema = Task, Project, Note, TimeEntry, Day, Review, Tag (+assignments), Link — nine tables, with v0.1 shipping only Task, Project, TimeEntry, Day** (see [06](06-mvp-and-roadmap.md)). Every cut above is reversible without data migration pain, because Notes-with-kinds and the polymorphic Link table absorb the ambiguity.

## 3. Linking model

Two mechanisms, each doing the job it's good at — and nothing automatic in v1.

**a) Structured links (pickers/FKs) for load-bearing relationships.** `task.project`, `timeEntry.task`, `timeEntry.project` are real foreign keys set via an inline picker (tokenized field, type-to-filter) or as a side effect of action (starting a timer on a task links both). These drive rollups (project pages, time analytics) and must be typed and queryable — never free-text.

**b) Wiki-links for everything else.** Inside any note body, `[[` triggers an autocomplete popover across Tasks / Projects / Notes (later Books). Selecting inserts a rendered chip; under the hood it writes a row to a single generic **Link** table: `(sourceKind, sourceId, targetKind, targetId, role, createdAt)`. Renaming a target doesn't break links (links are by ID; display text re-resolves).

**Backlinks.** Every detail view ends with a collapsed **"Linked from" (n)** section: grouped by type, each row showing the source title + the sentence containing the link. Structured links surface in the same place (a project's page shows its tasks, notes, and time — that's just FK queries rendered consistently). No separate backlinks pane, no unlinked-mention scanning in v1 — unlinked mentions produce noise that trains users to ignore the section.

**Graph-readiness without a graph.** The Link table + FKs *are* the graph. A future graph view is purely a rendering feature — zero data-model changes. This is the whole trick: invest in the edge table now, defer the visualization indefinitely.

**Friction rule:** creating a link is always ≤ 2 keystrokes from typing (`[[` + pick) or one drag. If linking ever requires opening a second window, it won't happen.

## 4. Search

**Quick open, Cmd+K, floating overlay.** Not a sidebar destination.

**v1 corpus:** Task titles + details, Project names + goals, Note titles + bodies, tag names, review bodies. Backed by SQLite FTS5 in the main database (see [ADR-001](adr/001-persistence-grdb-sqlite.md)) — full-text on note bodies is non-negotiable; title-only search kills PKM trust. (v0.1 ships title-substring search only; FTS lands with Notes in v1.0.)

**Ranking heuristics (in order):**
1. Exact / prefix title match beats any body match.
2. Alive beats dead: open tasks and active projects outrank done/archived (archived still findable, just demoted).
3. Recency decay on `modifiedAt` — what you touched this week floats.
4. Kind prior: Projects and Tasks slightly outrank Notes for short queries (short queries are usually navigation, not research).

**Interaction:**
- Empty query → recent items (last 8 touched), so Cmd+K doubles as a "recents" switcher.
- Type → live results, grouped by type, arrow keys + Return to open.
- **Cmd+Return → create a task from the query text** (inbox status). Search-miss becomes capture; zero dead ends.
- One filter mechanism only: leading token `t `, `p `, `n ` scopes to a type. No query operators, no saved searches, no boolean syntax in v1.

## 5. IA anti-goals

Structures that demo well and rot in production:

1. **Folder hierarchies for notes.** Filing is a decision tax paid on every capture. Flat + kinds + links + search. No folders, ever.
2. **Mandatory metadata.** A task is creatable with a title alone. Every required field beyond that pushes capture back into someone's head.
3. **Goal cascades / OKR trees.** Goal → sub-goal → project → task alignment charts are maintenance theater for a team of one.
4. **Tag taxonomies.** Nested tags, tag colors, tag management screens. Flat freeform tags rendered as plain dimmed text; prune during weekly review or not at all. (The muted colors in [05 §4](05-ui-design.md) belong to time *categories*, not tags.)
5. **Per-module inboxes.** One Inbox. If notes, tasks, and reading each have their own triage queue, triage stops happening.
6. **Automatic "smart" linking in v1.** Auto-detected relationships users didn't make are relationships they won't trust or maintain.
7. **Status proliferation.** The status set is closed. `doing` exists but is timer-driven — you never set it by hand; starting a deep-work session on a task sets it, ending the session clears it. A hand-managed "doing" column is a kanban board growing inside the app.
8. **Configurable dashboards.** Today is opinionated and fixed. The moment it's customizable, it becomes a widget garden instead of an answer to "what now?"
9. **A visible graph before there's a graph worth seeing.** Edge table first, pretty picture years later — if ever.
10. **Symmetric feature depth.** Tasks and Notes deserve 10× the polish of dopamine fasting. Resist making every sidebar item equally "complete."
