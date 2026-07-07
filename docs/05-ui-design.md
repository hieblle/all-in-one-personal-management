# 05 — UI Design

Quality bar: Things 3 discipline, Craft polish, NetNewsWire restraint. Guiding rule for every decision below: **the app has one job at any given moment — tell you what to do next, or get out of the way while you do it.**

Three structural decisions made up front (simplifications, argued for, not defaults):

1. **There is no separate Dashboard. "Today" IS the dashboard.** A dashboard you look at and a list you work from will diverge; the one you work from wins and the dashboard rots. Today answers "what should I focus on now?" by being the place work happens, with a single quiet status line for everything else.
2. **No modal editing.** Tasks expand inline (Things model). The third column is an optional inspector for relationships, never required to complete a core action.
3. **Everything reachable by keyboard in ≤2 keystrokes from anywhere:** global capture (⌥Space), command palette (⌘K), list navigation (↑↓/jk + single-key triage).

---

## 1. App shell

Single main window. `NavigationSplitView` (sidebar / content) + `.inspector` (third column, on demand). Minimum window 900×580. Standard unified toolbar, full-height sidebar style.

```
┌─ toolbar ────────────────────────────────────────────────────────────────────┐
│ [⧉]                Today                    [◷ 00:42 ▸] [＋] [🔍] [ⓘ]        │
├─────────────┬───────────────────────────────────────────────┬───────────────┤
│  SIDEBAR    │  CONTENT                                      │  INSPECTOR    │
│  220pt      │  flexible, min 460pt                          │  300pt        │
│  (min 180)  │                                               │  (hidden by   │
│             │                                               │   default)    │
└─────────────┴───────────────────────────────────────────────┴───────────────┘
```

### Sidebar (⌥⌘S to toggle)

Contents and grouping as specified in [02 §1](02-information-architecture.md): FOCUS (Today, Inbox, Anytime, Later, Logbook), PROJECTS (active, flat, manual order; incubating collapsed under "Someday"), LIBRARY (Notes), TRACK (Deep Work, Time, Reviews).

Rules:

- **Books and Podcasts do not appear until enabled** in Settings → Sidebar (or until the first item is created via ⌘K "Add book…"). The default MVP sidebar is exactly what's above. This alone removes half the perceived bloat.
- Projects listed flat, active only, manual order, max ~10 visible before the "Someday" group. No progress rings, no counts, no colored icons — project name only, small SF Symbol dot for status.
- Section headers are collapsible; state persists.
- Drag a task row onto any sidebar item to file it there (Inbox→Today, task→project).
- The Inbox count is **the only count in the app** (see anti-patterns, §5).

### Toolbar (left → right)

1. Sidebar toggle (system).
2. Title area: view name only. No breadcrumbs, no subtitle clutter.
3. **Timer pill** — appears *only* while a session or time entry is running: `◷ 00:42 · Thesis ▸`. Click = popover (same content as menu bar extra, §2.5). When idle it does not exist.
4. `＋` New task in current context (⌘N). Long-press/menu: New Note (⇧⌘N), New Project.
5. Search field, collapsed to icon (`⌘F` filters current list; `⌘K` searches everywhere).
6. `ⓘ` Inspector toggle (⌥⌘I).

That is the whole toolbar. No view-switcher segmented controls, no sort dropdowns in chrome (sorting is per-list, in a small header menu inside the content area).

### When the third column (inspector) appears

- Never automatically for tasks. Task editing is inline expansion in the list. Inspector (⌥⌘I) shows the selected item's **relationships**: linked project, linked notes, deep-work sessions logged against it, time entries, backlinks. It's the "where does this connect" panel, not the "edit fields" panel.
- **Notes are the exception:** selecting Notes in the sidebar gives sidebar / note list (280pt) / editor — the editor occupies the detail area permanently, and the inspector then overlays metadata + backlinks.
- Inspector remembers open/closed state per section type (tasks vs notes).

---

## 2. Screen-by-screen

### 2.1 Today (= the dashboard)

Single centered column, max content width 680pt, generous margins. Calm means: **one list, one status line, nothing animated, nothing red.**

```
┌──────────────────────────────────────────────────────────────┐
│  Tuesday, July 7                                     (title2)│
│  ◎ Goal: finish ch.3 outline · ◷ 2h 10m · 1 session · 🍂 d4  │  ← STATUS LINE
│  ──────────────────────────────────────────────────────────  │
│                                                              │
│  ▶ DOING                                                     │  ← NOW STRIP
│  ┌────────────────────────────────────────────────────────┐  │
│  │ ◎ Draft chapter 3 outline      Thesis      00:42 ▸    │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  TODAY                                                    ⌄  │
│  ○ Draft chapter 3 outline            Thesis          ~90m   │
│  ○ Reply to supervisor               Thesis                  │
│  ○ Book dentist                                              │
│  ○ Review course pricing page        dbrains    ⚑Jul 7  ~30m │
│  ○ Read: Deep Work ch. 4             Reading                 │
│                                                              │
│  ▸ Waiting (2)                                               │  ← collapsed
│                                                              │
│  ····································                        │
│  Evening review →                                            │  ← appears after
│                                                              │     17:00 only
└──────────────────────────────────────────────────────────────┘
```

Block spec:

| Block | Position | Rules |
|---|---|---|
| Date header | top | Date only. No greeting, no quote, no weather. |
| Status line | under header, one line, 11pt secondary color | Max 4 fragments, each rendered **only if non-trivial today**, in this order: **today's deep-work goal** (if set at morning plan — the "focus now" anchor, stored on `Day.focusGoal`; click starts a session on it), time tracked (if >0), focus sessions (if >0), active fast day / current book (post-MVP). Text only — no sparklines, no rings, no percentages. Click a fragment → jumps to Deep Work / Time / etc. |
| Now strip | above list | Exists only when a task is status `doing` (i.e. a timer is running on it). One row, subtle accent-tinted background. If nothing is in progress, this block is absent — not an empty placeholder. |
| Today list | body, ≥70% of vertical space | Manually ordered (drag, ⌘↑/⌘↓). Completed tasks slide to a dimmed group at bottom, cleared by tomorrow. |
| Waiting | collapsed disclosure row | Count only; expands inline. |
| Evening review affordance | bottom, hairline-separated | A text link, not a banner. Shows after 17:00, or when >3 Today tasks remain and it's after 20:00. Never a notification by default. |

**Must NOT contain:** charts or graphs of any kind, weekly progress bars, "recent notes" feed, activity timeline, overdue section (overdue items simply appear in the list with an amber date), streaks, badges, upcoming-week preview, project status summaries. If it doesn't help decide *the next hour*, it's not on Today.

### 2.2 Task views (the Andreessen lists)

Shared row anatomy (36pt height, one density, no setting):

```
○  Title of the task            #Project     @tag @tag    ⚑Jul 12   ~30m
└checkbox  └13pt primary        └11pt secondary, dimmed   └deadline └estimate
```

- Deadline: neutral secondary color; **amber text + small dot when today/past**. Never red, never bold, never a banner.
- Tags: text chips, desaturated, dimmed 60%.
- Selected row + `Space` or `⏎`-then-`Tab`: expands inline to show details field, deadline/estimate/tag editors — all also settable by typing the quick syntax (§3.2) directly into the title.

**Inbox — a triage machine, not a list you live in.**

```
┌──────────────────────────────────────────────────────────────┐
│  Inbox                                          3 items      │
│  Triage: 1 Today · 2 Anytime · 3 Later · P project · ⌫ delete│  ← 11pt hint bar,
│  ──────────────────────────────────────────────────────────  │    hideable
│  ▸ ○ Call about insurance                                    │
│    ○ Idea: spaced-repetition module for course               │
│    ○ Check that Ollama article                               │
└──────────────────────────────────────────────────────────────┘
```

Selection auto-advances after each triage keystroke, so clearing 10 items is 10 keystrokes. `P` opens an inline project picker (type-ahead); assigning a project moves the task to Anytime within that project unless it was sent to Today. Inbox's ⌫ is a **true hard delete** — untriaged captures are disposable; everywhere else in the app (daily sweep, Review Later…) ⌫ archives ([03 §1.1](03-data-model.md), [07 Q12](07-open-questions.md)). Empty state: large checkmark symbol (24pt) + "Inbox zero." + nothing else.

**Today** — see 2.1.

**Anytime** — the main list: committed work, no date. Grouped by project (project name as 11pt caps section header), loose tasks first under "No project". Everything here is a real intention.

**Later** — the pressure-release valve. Flat list, newest on top. Each item shows a quiet age stamp after 30 days: `added 6w ago` in tertiary color — information, not shame. Header has one button: `Review Later…` which steps through items oldest-first with the same 1/2/3/⌫ triage keys (this is how Later gets maintained without a separate ritual). No dates allowed in Later — setting a deadline moves it to Anytime automatically.

### 2.3 Project page (the "current state at a glance" screen)

Selecting a project shows this in the content column. The test: **10 seconds of looking answers — what's this for, what's next, what's stuck, what changed.**

```
┌──────────────────────────────────────────────────────────────┐
│  Thesis rewrite                        [Active ▾]  ↻ Jul 20  │  ← status, review date
│  Goal: Submit revised draft to supervisor by Aug 15.         │  ← ONE editable line
│  ──────────────────────────────────────────────────────────  │
│  NEXT ACTION                                                 │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ ○ Draft chapter 3 outline                   ~90m  [▶] │  │  ← [▶] starts deep work
│  └────────────────────────────────────────────────────────┘  │     on this task
│                                                              │
│  ⏸ BLOCKED (1)                                               │  ← only if non-empty
│  ○ Get dataset access — waiting on Dr. Meyer since Jun 30    │
│                                                              │
│  TASKS                                                       │
│  ○ Rework intro citations                                    │
│  ○ Chapter 4 restructure                        ⚑Jul 25      │
│  ▸ Later (3)                                                 │
│                                                              │
│  OPEN QUESTIONS                                              │  ← plain checklist,
│  ? Include the 2024 replication study?                       │    "?" prefix; lines in a
│                                                              │    pinned "Open questions"
│                                                              │    project note (auto-created)
│                                                              │
│  NOTES & DECISIONS                              All (12) →   │
│  📝 Supervisor meeting Jul 3 — decided: cut ch. 6            │
│  📝 Outline v2                                               │
│                                                              │
│  ▸ Recent changes (5)                                        │  ← collapsed; auto log:
│                                                              │    "completed X · Jul 6"
└──────────────────────────────────────────────────────────────┘
```

- **Next action** = topmost incomplete task, or one explicitly pinned (right-click → "Make next action"). Visually distinct (card, subtle border), and it has the only prominent button on the page.
- **Blocked** = tasks with status `waiting`; each shows *what/who since when*, edited inline as plain text after an em-dash.
- **Recent changes** is auto-generated (completions, additions, decisions) — never hand-maintained, always collapsed.
- Review date (`↻ Jul 20`): when passed, the project name in the sidebar gets a small hollow dot — the entire nag surface.
- **Cut: milestones.** For a solo user a milestone is a task with a deadline. The project gets one optional target date in the header; ship nothing else. If real demand emerges, revisit.

### 2.4 Notes

Three columns: sidebar / note list / editor.

```
│ NOTE LIST 280pt          │  EDITOR (flexible)                        │
│ ┌──────────────────────┐ │  Supervisor meeting Jul 3      (title =  │
│ │ 🔍 Filter…    [kind▾]│ │                                 line 1)  │
│ ├──────────────────────┤ │  meeting · Jul 3 · ⌗Thesis rewrite       │ ← metadata row
│ │ Supervisor meeting…  │ │  ─────────────────────────────────────   │
│ │ Jul 3 · meeting      │ │  Decided to cut chapter 6 entirely and   │
│ ├──────────────────────┤ │  fold the survey into [[Chapter 4]].     │
│ │ Deep Work ch.4       │ │                                          │
│ │ Jul 2 · literature   │ │  - [ ] send revised TOC   ← checkbox →   │
│ │ …                    │ │        becomes a real Task via ⌘⏎        │
│ └──────────────────────┘ │  ─────────────────────────────────────   │
│                          │  ▸ Linked from (3)          ← backlinks, │
│                          │                    collapsed, bottom     │
```

- Plain Markdown, rendered live (Craft-style hybrid: syntax hides when the caret leaves the line). Title is line 1.
- Note *kind* (daily/meeting/idea/literature/…) is a property that applies a template on creation — **not** separate UIs, separate lists, or separate editors.
- `[[` anywhere opens entity autocomplete (notes, tasks, projects; books later). Links render as accent-colored text; ⌘-click follows.
- A `- [ ]` line can be promoted to a real Task (⌘⏎ with caret on line) — it stays visible in the note, linked both ways (Link role `.actionFrom`). This is the note→action bridge and it must be one keystroke.
- Backlinks: single collapsed disclosure at document bottom + full list in inspector. No graph view in MVP (a graph is a screensaver, not a tool — revisit only if search/backlinks prove insufficient).

### 2.5 Deep Work

**In-window (sidebar → Deep Work), idle state:**

```
┌──────────────────────────────────────────────┐
│                 ◎ Deep Work                  │
│   ┌────────────────────────────────────┐     │
│   │ Goal: e.g. Finish ch.3 outline     │     │  ← one text field; typing
│   └────────────────────────────────────┘     │    # links project, task
│        Linked: Draft ch.3 outline · Thesis   │    autocompleted from Today
│                                              │
│              [ Start session ]               │  ← ⏎ starts
│                                              │
│  This week: 6h 20m · 5 sessions · avg 76m    │  ← one line. That is the
└──────────────────────────────────────────────┘     entire in-app analytics
                                                     surface until "Stats →"
```

**Running:** the pane shows elapsed time in large monospaced digits (48pt, `.monospacedDigit`), the goal beneath, and two buttons: `Distraction +1` (logs a timestamped tick, count shown as small dots) and `End`. Nothing else. The user is expected to *leave this screen* — the menu bar carries the state.

**Menu bar extra** (always present when a session runs; optionally always-visible app icon):

```
menu bar:   ◎ 00:42        ← monospaced, updates per minute (battery)
click ↓
┌───────────────────────────────┐
│ Draft ch.3 outline · Thesis   │
│ 00:42:17                      │
│ [ Distraction +1 ] · · ·      │  ← dots = distractions so far
│ [ End session ]               │
└───────────────────────────────┘
```

(No pause button — stopping and starting a new session *is* the pause; see [03 §1](03-data-model.md).)

**End-of-session sheet** (appears in-window, 3 inputs, ⏎ to save):

```
│ Session ended · 52m · 3 distractions          │
│ Focus quality:   ○ ○ ● ○ ○   (1–5, ←→ keys)  │
│ Energy after:    ○ ● ○ ○ ○                   │
│ Note: ________________________________ (opt) │
│              [ Save ]  [ Discard ]           │
```

After a session ends, the pane and the menu-bar popover both offer **Resume** — a new entry pre-filled with the same task, project, and goal, zero re-typing. That is the "pause" affordance the model deliberately lacks ([03 §1.1](03-data-model.md)); analytics merge adjacent same-task entries (<10 min gap) into one session for averages, so interruptions don't skew the stats.

**Full-screen focus mode: NO.** Cut it. macOS already owns this (system Focus modes, Stage Manager, hiding the dock); an in-app takeover screen is theater that competes with the actual work app (the editor, the IDE, the PDF). The compromise shipped instead: an optional tiny **floating pill** (140×36pt, non-activating panel, draggable, `◎ 00:42 · · ·`), toggled from the menu bar popover, for people who want the timer visible without the menu bar. Even this is post-MVP.

Stats page ("Stats →" from the Deep Work pane): hours/day bar chart for the last 4 weeks, time by project (horizontal bars), avg session length, current streak as plain text ("focused 4 days in a row"). One screen, Swift Charts, no drill-downs.

### 2.6 Time summary

```
┌──────────────────────────────────────────────────────────────┐
│  ◂  Week of Jul 6 – 12  ▸                        This week ▾ │
│                                                              │
│  Mon ████████▓▓▓░░ 5h 10m       ██ deep work  ▓ meetings     │
│  Tue ██████▓░░ 3h 40m           ░ admin  ▒ learning          │
│  Wed ▍ 0h 20m                                                │
│  …                              Total 14h 30m                │
│  ──────────────────────────────────────────────────────────  │
│  TUESDAY JUL 7                                               │
│  09:12–10:04  ◎ Deep work    Thesis · ch.3 outline    52m    │
│  10:30–11:00  ▓ Meeting      dbrains · pricing call   30m    │
│  ＋ Add entry…   (inline row: "10:00-10:45 admin email")     │
└──────────────────────────────────────────────────────────────┘
```

Horizontal stacked bars per day (category-colored, muted palette), entries listed below grouped by day, inline manual add with natural-language parsing. Deep-work sessions appear here automatically as entries (they're the same table). No pie charts, no billable/rates, no idle detection.

### 2.7 Daily Review — two phases, one sheet, under 3 minutes

Not a multi-step wizard (wizards feel like paperwork by day 4) and not a single giant form (forms get skimmed). Two phases because they're genuinely different modes: *triage* is per-item and keyboard-mechanical; *reflection* is one breath of writing.

Launched from Today's "Evening review →" or ⌘K. Sheet, 640×540.

**Phase 1 — Sweep** (same muscle memory as Inbox triage):

```
│  Evening sweep                              4 left · Jul 7  │
│  ─────────────────────────────────────────────────────────  │
│  ○ Review course pricing page                 dbrains       │
│                                                             │
│     [1] Tomorrow   [2] Anytime   [3] Later   [⌫] Drop       │
│     [⌘⏎] Actually done            (Drop = archive, not      │
│                                    delete — see 03 §1.1)    │
│  ─────────────────────────────────────────────────────────  │
│  then: Inbox leftovers (2)  →  same keys                    │
```

One item at a time, auto-advance. Unfinished Today tasks first, then Inbox stragglers. Four keystrokes for four items.

**Phase 2 — Reflect.** Three fields, not eight. (The long structured question set — energy givers/drainers, what to stop, stale projects — belongs to the *weekly* review, which reuses this same sheet with more sections. Daily must be nearly free or it dies by week two.)

```
│  Done today: 5 tasks · 52m deep work · 2h 10m tracked  ← auto, read-only
│  What pulled my focus?      ________________________  (optional)
│  Tomorrow's #1 thing:       ________________________  → becomes top
│                                       [ Finish ⏎ ]      task of Today
```

Finish state: "Review done." + tomorrow's list preview for 2 seconds, sheet closes. The answers land on the day's `Day` row (`focusPulled`, `tomorrowsFocus`) and `reviewCompletedAt` is stamped — closing the loop for Loop Closure Rate ([03 §1.1](03-data-model.md)). The auto-summary is derived at render time, never stored.

### 2.8 Quick Capture panel

Global hotkey **⌥Space** (configurable; conflicts with Alfred's default and with typing non-breaking space — detected and warned on first run, see [04 §3](04-architecture.md)). Non-activating floating `NSPanel`, 560pt wide, centered horizontally, 22% from screen top. System material background (this is one of the few places glass is right — it floats *over* other apps). Does not steal focus from the frontmost app's window ordering; Esc returns you exactly where you were.

```
┌──────────────────────────────────────────────────────────────┐
│  ○ Review pricing page #dbrains @marketing !fri ~30m         │
│  ─────────────────────────────────────────────────────────   │
│  ⌗ dbrains course launch   @marketing   ⚑ Fri Jul 10   ~30m  │ ← live-parsed
│                                                              │   token chips
│  ⏎ Inbox    ⌘⏎ Today    ⇧⏎ save + next    ⌥⏎ add note   esc │ ← 11pt hint row
└──────────────────────────────────────────────────────────────┘
```

- One field. Tokens parse live as you type; a parsed chip row confirms interpretation; ⌫ into a chip re-edits it as text. Ambiguous `#proj` prefix shows inline autocomplete (↑↓ ⏎).
- **⏎ = Inbox** (default: capture now, triage later — this is the Andreessen bias), **⌘⏎ = straight to Today**, **⇧⏎ = save and keep panel open** (rapid brain-dump), **⌥⏎ = expand a second field for a note body** (also how you capture a Note instead of a Task: type `>` as the first character).
- Esc closes; unsaved text is preserved for the next invocation (never lose a capture).
- The panel never shows lists, counts, or anything from inside the app. Capture is write-only.

---

## 3. Interaction design

### 3.1 Keyboard-first patterns

- **⌘K palette** — scope, in ranked sections: (1) *Actions in context* ("Start deep work on this task", "Move to Later", "Link to project…"), (2) *Go to* (any project, list, note), (3) *Create* (a synthesized "Create task: <query>" row when nothing matches — ⏎ on it files to Inbox, ⌘⏎ straight to Today, mirroring the capture panel's semantics exactly), (4) *Search results* (full-text across all entities, grouped by type, ⏎ opens). The palette is also the linking tool: select a task, ⌘K, "link", pick target. Every menu-bar command is in it.
- **List navigation:** ↑/↓ and j/k equivalently. `Space` expand/collapse row. `⏎` edit title. `⌘⏎` complete. `1/2/3` move to Today/Anytime/Later. `⌘⌫` delete. `⌘]` open linked project. `⌘D` starts deep work on the selected task from *any* list — on an `inbox`/`later` task it promotes through `today` first, two legal hops in one gesture ([03 §1.1](03-data-model.md)).
- **Drag to link:** every row (task, note, session) is a drag source carrying its entity ID. Drop targets: sidebar items (files/assigns), any open detail page's link area (creates relationship), the inspector's Links section, and a note editor (inserts a `[[link]]` at the caret). One drag mechanic everywhere; no special link dialogs.

### 3.2 Quick-entry syntax

Works identically in Quick Capture, the ⌘N field, and inline title editing:

| Token | Meaning | Examples |
|---|---|---|
| `#` | project (type-ahead) | `#thesis` |
| `@` | tag | `@errand @calls` |
| `!` | deadline (due date) | `!fri !jul20 !tomorrow` |
| `!today` | straight onto today's list (status, not date) | `!today` |
| `~` | time estimate | `~30m ~2h` |
| `>` (first char) | capture as Note instead of Task | `> idea about spaced repetition` |

**Deliberate cut: no "scheduled-for" date distinct from the deadline.** Scheduling tasks onto future days is over-planning bait and duplicates what morning planning does better; the model has no scheduled-date field ([03](03-data-model.md)). The "do this Friday" case is covered by **snooze** (`showAfter`, v1.0): set from the expanded task editor or the sweep, it hides the task from every list until the date, then surfaces it as a morning-plan *candidate* — it hides, it never places; the task still gets picked into Today by hand. A task with a deadline surfaces in the morning-plan candidates as the date approaches. `!today` is the one status shortcut. Natural-language dates via a small parser; the parsed result is always echoed as a chip so there's no silent misfiling.

### 3.3 Inline linking

`[[` in any Markdown field (notes, task details, review answers, project outcome) opens the entity autocompleter: fuzzy match across all entity types, type-scoped by prefix (`[[t:` tasks, `[[p:` projects) for power users, plain fuzzy for everyone else. Every link created this way is bidirectional and appears in the target's inspector Links section and backlinks list. **Relationships emerge from writing and dragging — there is no "manage relationships" screen.**

Inspector Links section anatomy (same for every entity type):

```
│ LINKS                        │
│ ⌗ Thesis rewrite    project  │
│ 📝 Outline v2          note  │
│ ◎ 3 sessions · 2h 40m       │
│ ＋ Link…            (⌘K)     │
```

---

## 4. Visual language

**Typography.** System fonts only. SF Pro text styles: view titles `title2` (22pt semibold), section headers 11pt semibold uppercase tertiary-color with 0.5 tracking, list rows 13pt regular, secondary metadata 11pt, note editor 15pt with 1.4 line height (offer New York serif as the single editor preference). Timer digits: system font with `.monospacedDigit`, medium weight. Nothing custom.

**Density.** One density. Task rows 36pt, note-list rows 52pt (two lines), 16pt content insets, 680pt max reading width on Today and in the editor. No density setting, no font-size slider (respect system accessibility settings instead).

**Color.** Respect the user's system accent color; use it *only* for selection, links, and the one primary button per screen. Semantic system colors everywhere (`labelColor`, `secondaryLabel`, `separatorColor`, `controlBackgroundColor`) — zero hardcoded hex in app chrome, which makes dark mode free and correct. Six muted **time-category** colors (desaturated, ~60% saturation of system palette) for the Time summary bars; tags render as plain dimmed text chips, never colored (consistent with [02 §5](02-information-architecture.md)'s tag-taxonomy ban). **Red appears exclusively on destructive actions.** Overdue/past-due = amber text + 4pt dot. Status is conveyed by text and small symbols, never by row background fills.

**Liquid Glass / macOS 26 stance: adopt, don't imitate, don't fight.** Use standard SwiftUI components (toolbar, sidebar, `.inspector`, menus, popovers) and inherit the system's glass chrome for free — that's what makes it look 2026-native. Glass belongs on *chrome that floats over content*: toolbar, sidebar, menu bar popover, Quick Capture panel, the floating timer pill. Content areas (lists, editor, project pages) stay fully opaque on standard background colors — text legibility and calm beat translucency. Never apply custom glass/blur materials to content, never tint windows, never rebuild system controls to add branding. The app's identity comes from spacing, restraint, and the icon — not chrome decoration.

**Dark mode.** Automatic via semantic colors. Verify only the six category colors and the amber overdue tone against both appearances; everything else is the system's job.

**Empty states.** One 24pt SF Symbol (tertiary color) + one sentence + at most one action, all centered. "Inbox zero." / "No sessions yet — start one when you're ready to focus. [Start]". No illustrations, no mascots, no multi-step onboarding tours (the app teaches itself: hint bars like Inbox's triage keys, dismissible forever with an ✕).

**Progressive disclosure.** Fields don't exist until used: a task shows checkbox+title until expanded; deadline/estimate/tags appear as buttons only in the expanded state and as chips only once set (Things' exact pattern). Inspector closed by default. Recent changes / Backlinks collapsed by default. Books, Podcasts, Dopamine Fast absent from the sidebar until enabled. The first-run app looks almost empty — that is correct.

---

## 5. Anti-patterns — explicitly banned

1. **Badge counts everywhere.** One *badge* exists: Inbox, in the sidebar. No dock badge by default (opt-in, Inbox only). No badges on Today, projects, tags. Collapsed-disclosure counts — "Waiting (2)", "Someday (4)", "Later (3)" — are exempt: they quantify what's hidden, not what's demanding action. Badges are anxiety dressed as information.
2. **Red overdue shaming.** No red dates, no "OVERDUE (7)" headers, no piling overdue items atop Today. An overdue task is a scheduling mistake to fix in review, not a moral failure. Amber dot, and the daily sweep is the built-in fix.
3. **Gamification noise.** No points, levels, confetti, flames, achievement toasts. The permitted dopamine budget: Things-grade checkbox completion animation (~200ms) and plain-text streaks on the Deep Work stats page ("4 days in a row"). Streaks are reported, never threatened ("don't break it!" framing banned).
4. **Notification nagging.** Zero notifications by default. Opt-in: deadline-day reminder, evening-review reminder, timer-target reached. Nothing else, ever. A tool you must silence is a tool you delete.
5. **Dashboard-as-cockpit.** No chart on Today, no "productivity score", no weekly graphs outside the two stats pages. Analytics you see daily become a game you play instead of working.
6. **Modal edit dialogs.** Everything edits in place. Sheets are reserved for rituals with a beginning and end (review, end-of-session).
7. **Settings sprawl.** MVP settings fit one window, no tabs: hotkey, sidebar section toggles, notification opt-ins, login item, data folder/export. Every proposed preference must first try to be a single good default.
8. **Hover-only affordances.** Every hover action has a keyboard and right-click equivalent (trackpad users, accessibility, discoverability).
9. **Organizing as procrastination surfaces.** No tag browser page, no graph view, no manual "recent changes" journaling, no milestone Gantt-anything. Structure is a byproduct of capture, linking, and review — never a destination.

**Concrete cuts made in this section** (for the record, so they don't creep back): separate Dashboard screen; project milestones (→ project target date); full-screen focus mode (→ menu bar extra + optional floating pill, pill post-MVP); daily review beyond 3 fields (long question set → weekly review); scheduled-for dates (→ morning planning); graph view; tags as sidebar destinations; density/appearance preferences; per-view custom toolbars.
