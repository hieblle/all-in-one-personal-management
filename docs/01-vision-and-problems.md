# 01 — Product Vision, Core Problems, Main Workflows

## 1. Product vision

**Positioning statement.** A local-first macOS app that runs one person's working life as a single system: what to do, why it matters, what you learned, and where your attention actually went — connected in one place, maintained by two short daily rituals, owned entirely by you.

**What it IS:** an execution engine with a memory. Tasks, projects, notes, reading, and focus time live in one data graph, so "what should I do right now?" and "is my time going where I said it should?" are answerable in one screen, offline, in under two seconds.

**What it is NOT:**

- **Not Things/OmniFocus.** Those are excellent task closets, but they have no memory of *why* — no notes, no knowledge, no time reality-check. A task manager can't tell you your week contradicted your goals. This can.
- **Not Obsidian.** Obsidian is an infinite garden that rewards tending over doing. Here, notes exist to feed action; a note that never touches a task, project, or review is a leaf, not the tree. No plugin ecosystem, no config rabbit hole.
- **Not Notion.** Notion is a tool for building tools — the maintenance *is* the product, and it's cloud-first and slow. This app ships opinionated structures (Andreessen lists, project state, shutdown review) that you use, not build. Your data never leaves the machine.
- **Not toggl.** toggl counts minutes divorced from meaning. Here, time and deep-work data are attached to the same projects the tasks belong to, so tracking produces verdicts ("3 of 20 focused hours went to your #1 project"), not timesheets.

**The load-bearing ideas** (remove any one and it collapses into a category it already lost to):

1. **One graph, zero re-entry.** Every entity — task, note, session, book — links to the same projects. Relationships emerge from normal use (you start a timer *on* a task; you take a note *inside* a project), never from filing homework.
2. **Reviews are the maintenance mechanism, not a feature.** The system stays trustworthy because a 3-minute shutdown and a 25-minute weekly review are structurally where triage, pruning, and stale-detection happen. No review, no rot removal — so reviews are first-class, pre-populated, and cheap.
3. **Attention accounting.** Deep work and time data are compared against stated priorities automatically. This is the feature no competitor has: the gap between intention and behavior, computed weekly.
4. **Bias toward the next action.** Every surface — Today, project page, review — terminates in "so what do you do next?" A project without a next action is flagged as broken. Planning is capped, not encouraged.

**The single success metric: Loop Closure Rate** — the percentage of working days in the last 30 where the day was both opened (morning plan confirmed) and closed (shutdown review completed). If this holds above ~80%, the human is returning twice a day by choice, which means the system is trusted, current, and alive. Every other number (tasks done, deep-work hours, streaks) is downstream of this one. When it drops, the system is dying, whatever the analytics say.

---

## 2. Core user problems

**P1. "I capture things in six places and trust none of them."**
Ideas land in Apple Notes, Slack-to-self, browser tabs, paper. Because no single inbox is trusted, the brain keeps everything resident, which is the cognitive load the whole system exists to remove. Existing tools fail because capture is app-bound (Things captures tasks but not "note about book"; Obsidian captures text but it goes nowhere). **Answered by:** global quick capture → single inbox; triage at shutdown; capture accepts anything (task, note, idea) and typing decides later.

**P2. "My task list is a graveyard — 400 items and I can't tell what's real."**
Every task manager becomes a guilt museum because adding is easy and pruning has no forcing function. OmniFocus has reviews but they're heavyweight ceremony; Things just lets the pile grow. **Answered by:** the Andreessen three-list structure (Today / Anytime / Later) which makes the small honest list the default view; statuses with `archived` as a respectable outcome; weekly review that *surfaces* stale tasks and forces a keep/kill decision instead of hoping you'll scroll.

**P3. "Two weeks away from a project and I've lost the thread — the state lives only in my head."**
Task managers show remaining tasks, not state. Notes apps hold the context but nothing marks what's current. Reconstructing "where was I, what's blocked, what did I decide?" costs 30–60 minutes per re-entry. **Answered by:** the project page as a *state document* — goal, next action, blocked-on, open questions, decision log, last-changed — updated as a side effect of working (completing tasks, ending sessions), not as documentation duty.

**P4. "I read and listen constantly, and nothing changes because of it."**
Highlights accumulate in Readwise/Obsidian as write-only memory. The missing link is structural: no path from "insight" to "task in a project." **Answered by:** the Library (books + podcasts) where notes carry an inline "action" flag, and the weekly review sweeps unconverted actions into tasks or explicit discard. Reading becomes an input pipe to the execution engine, not a parallel hobby.

**P5. "I don't know where my time actually went, and I suspect it contradicts my priorities."**
toggl and Screen Time measure activity, not intent, and live in different apps from the priorities. The comparison — the only interesting output — never happens. **Answered by:** deep work sessions and lightweight time entries linked to projects; weekly review renders time-vs-stated-priority automatically. **Constraint:** time tracking must stay two-taps-lightweight or it becomes its own chore; timers attached to tasks, manual entries optional, no minute-level accounting.

**P6. "I plan the morning and by 2pm I'm reacting; days evaporate without a single block of real work."**
Calendars schedule meetings, not focus; task lists don't protect attention. **Answered by:** the daily deep-work goal set at morning planning + one-click session start on a task + distraction logging + Today's single "focus now" answer.

**P7. "Every system I build, I abandon in six weeks because maintenance costs more than it returns."**
This is the meta-pain and the design constraint on everything above. Notion/Obsidian systems die of upkeep; app-constellation systems die of fragmentation. **Answered by:** hard-capped ritual cost (≤15 min/day, ≤30 min/week), pre-populated reviews, no required fields anywhere, and refusal to ship features that create curation debt.

### Modules from the original brief, judged against these pains

- **Dopamine fast — DEFERRED, probably forever as a module.** The real pains it gestures at are already covered: distraction is tracked in deep-work sessions; behavior patterns surface in weekly reviews; discipline commitments are a rules-note plus a weekly reflection. Run two fasts as plain notes first; build the module only if the note version demonstrably fails (see roadmap triggers in [06](06-mvp-and-roadmap.md)).
- **Person and Resource entities — DEFERRED.** Solo user, no delegation, no CRM pain stated. `waiting` status plus free-text covers 95%. Adding them now is schema vanity.
- **Podcasts — MERGED with Books.** Identical shape: source → notes → key ideas → actions. One **Library** module with a source-type field, not two modules. Two modules is how you get two half-maintained lists.
- **Goals — NOT an entity in v1.** A goal is either a Project (if it has actions) or a pinned Note you re-read at weekly review (if it's a direction). Attention accounting compares time against active projects and the weekly focus line, which is enough until monthly reviews prove otherwise. Goal-as-entity breeds OKR trees nobody maintains.

---

## 3. Main workflows

Total system overhead budget: **≤15 min/day + ≤30 min/week.** Everything below fits inside it.

### 3.1 Morning planning — 5 minutes

1. **App:** on first open, presents a *candidate* Today list: yesterday's unfinished Today items, tasks with deadlines ≤48h, anything flagged in the last weekly review, plus current inbox count.
2. **Human:** promotes 3–5 tasks to Today (soft cap: the app warns past 5 — Andreessen's daily list works because it's short). Demotes the rest back to Anytime/Later with one keystroke each.
3. **Human:** names the day's single deep-work goal (one line, one project).
4. **App:** stamps the day as opened and planned (`Day.planConfirmedAt` — the first half of Loop Closure Rate) and locks Today onto this plan. Done. No time-blocking, no scheduling — that's calendar territory and over-planning bait.

### 3.2 Frictionless capture — under 5 seconds, from anywhere

1. **Human:** global hotkey from any app. Floating field appears over everything.
2. **Human:** types the thought. Optional inline syntax (`#project`, `!today`) but **zero required fields**. Enter.
3. **App:** timestamps it, drops it in Inbox, dismisses instantly, confirms with a subtle flash. No categorization prompt, no dialog, no sync spinner (local-first pays off exactly here).
4. **App:** guarantees triage will happen by putting the inbox in the shutdown review — capture can be thoughtless *because* triage is scheduled.

### 3.3 Execute with deep work — the 60–90 minute loop

1. **Human:** taps Today's "focus now" answer (deep-work goal → its next task) and starts a session — one click, task and project auto-linked, task flips to `doing`.
2. **App:** starts timer, minimal menu-bar indicator, everything else gets out of the way.
3. **Human:** on distraction, one hotkey logs a tick (optionally one word). Cost: ~2 seconds, no shame UI.
4. **Human:** ends session. **App:** asks exactly three things — focus rating (1–5), energy (1–5), optional one-line note. Fifteen seconds, skippable.
5. **App:** silently accrues the time entry, project totals, streaks, and analytics. The human never files anything.

### 3.4 End-of-day shutdown review — 3 minutes

1. **App:** presents the day: completed tasks (visible wins first), deep-work sessions and time by category, unfinished Today items, inbox contents.
2. **Human:** disposes every unfinished Today item — tomorrow / back to Anytime / Later / drop (archive). No item may silently carry over; silent carryover is how graveyards start.
3. **Human:** triages inbox to zero — each item becomes a task, a note, or trash in one keystroke. (Two minutes if capture volume is sane.)
4. **App:** asks two fixed questions — what pulled my focus? tomorrow's #1 thing? — one line each. (The longer question battery belongs to the weekly review; a daily review that takes ten minutes dies by week two.)
5. **App:** marks the day *closed* — the state that feeds Loop Closure Rate — and pre-seeds tomorrow's morning plan.

### 3.5 Weekly review — 25–30 minutes, Friday afternoon or Sunday evening

1. **App:** compiles the week automatically — zero human gathering: completed by project, deep-work hours vs. prior weeks, **time-by-project vs. active projects and the stated weekly focus** (the attention-accounting verdict), stale tasks (untouched >14 days), projects missing a next action, unconverted action items from Library notes, days the loop didn't close.
2. **Human:** rules on every flagged item — keep/kill stale tasks, write the missing next actions, convert or discard reading actions. The app makes ignoring an item impossible; it makes deciding on one take two seconds.
3. **Human:** answers four structured questions — energy givers/drainers, what to stop, focus for next week, does the time match the priorities?
4. **App:** carries "focus for next week" into every morning plan until the next review.

### 3.6 Reading/listening → knowledge → action

1. **Human:** while reading/listening, captures notes against the book/episode (quick capture with `#booktitle` works from anywhere). Flags any note line as **action** with one keystroke — no separate step, no separate app.
2. **App:** holds flagged actions in a pending state attached to the source.
3. **Weekly review** sweeps them: each becomes a task in a project, or is deliberately discarded. Nothing composts silently.
4. **App:** on finishing a source, offers a 5-minute closeout — 3 key ideas, takeaways, remaining actions — then shows the source's downstream trail (tasks it spawned, projects it fed). That visible trail is the payoff that keeps the pipe used.

### The ONE workflow that must be flawless: capture (3.2)

Everything else in the system degrades gracefully — a skipped review is recoverable, a mis-set plan costs a day. A failed capture is unrecoverable and, worse, *undetectable*: the thought is gone and the user doesn't know it. The first time the hotkey lags, drops input, or demands a decision mid-thought, the user reverts to Apple Notes — and once capture routes around the app, the inbox empties, triage has nothing to triage, reviews go stale, and the graph starves. Capture is the sole point where the system competes head-on with zero-friction alternatives (paper, Notes) dozens of times a day, and it must win every single time.

**Engineering bar:** hotkey to typeable field in <100ms, works with the main window closed, survives crashes without losing a keystroke, never shows a dialog. The shutdown review (3.4) is the heartbeat that keeps the system honest — but capture is the oxygen. Build it first, and hold it to a stricter standard than anything else in the product.
