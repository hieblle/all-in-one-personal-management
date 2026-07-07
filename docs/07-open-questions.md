# 07 — Open Questions to Answer Before Implementation

Each question comes with a recommended default, so an unanswered question never blocks a build. Decide deliberately or accept the default — but write the answer down here either way.

**1. Will this ever sync (iCloud)?**
Matters now, not later, because sync shapes schemas and conflict policy. *Default: local-only through 2.0. The model already uses UUIDs everywhere (the only cheap insurance worth buying); JSON auto-backup is the real safety net. If multi-device becomes the primary need, see the escape hatch in [ADR-001](adr/001-persistence-grdb-sqlite.md).*

**2. Is the storage decision final?**
GRDB/SQLite won the three-way evaluation ([ADR-001](adr/001-persistence-grdb-sqlite.md)) on FTS5, migration safety, polymorphic links, and local-AI readiness. *Default: yes — decided. Revisit only under the ADR's stated escape-hatch condition (sync becomes primary AND Apple ships SwiftData with native FTS and a proven migration record). Forbid relitigating this per [06 §3](06-mvp-and-roadmap.md) risk 8.*

**3. Plain files vs database philosophy?**
Grep-able Markdown longevity vs relational queries. *Default: SQLite as the single source of truth + automated JSON backup + on-demand Markdown mirror export ([03 §5](03-data-model.md), [04 §6](04-architecture.md)) — both worlds, one writer. Do not attempt two-way file sync; that's an Obsidian plugin ecosystem's worth of edge cases.*

**4. How much Markdown machinery?**
WYSIWYG editors and wiki-link parsers are month-eaters. *Default: notes are plain-text Markdown, hybrid-rendered (syntax hides when the caret leaves the line); no block editor, no WYSIWYG ever; `[[links]]` parsing lands in 1.0 with Notes, not v0.1.*

**5. Single window vs multiple?**
*Default: one main window + floating quick-capture panel + menu bar extra ([04 §3](04-architecture.md)). SwiftUI gives extra windows nearly free later; a detached timer window is the only candidate.*

**6. iOS companion ever?**
Affects capture story and forces the sync answer. *Default: someday-maybe; the only architectural concession is keeping the domain layer in its own package (already done). Interim phone capture: an Apple Shortcut appending to a designated inbox file that the Mac app ingests on launch.*

**7. Distribution: App Store vs notarized direct?**
*Default: Developer ID + notarization, direct download, App Sandbox ON anyway ([04 §3](04-architecture.md)) — the sandbox costs little here (the hotkey API is sandbox-safe) and buys the provable no-network privacy claim plus a future App Store option. Revisit only if the app ever becomes a product for others.*

**8. Which incumbent tool does v0.1 replace first?**
Defines success concretely — v0.1 targets exactly one incumbent and nothing else. *Default: whatever currently holds your tasks (Reminders / Things / Notion / paper). Name it before writing code; acceptance criterion 7 in [06](06-mvp-and-roadmap.md) is measured against it.*

**9. What is the daily deep-work goal's home?**
The morning plan names one deep-work goal per day. Is it a field on the day, the first Today task, or free text? *Default: free text on `Day.focusGoal` ([03 §1.1](03-data-model.md)), shown first in Today's status line and pre-filled into the Deep Work screen's goal field. No new entity.*

**10. Recurring tasks in v1?**
Recurrence rules and completion semantics are deceptively expensive. *Default: out until 1.x; the daily review re-surfaces routines manually, which doubles as a test of whether you need them at all. The additive design is reserved in [03 §4](03-data-model.md).*

**11. Keyboard-first or mouse-first?**
Determines interaction design everywhere (palette, list navigation, triage keys). *Default: keyboard-first, given a technical solo user — this is already baked into [05](05-ui-design.md). Every keyboard flow must still have a pointer equivalent.*

**12. Delete vs archive semantics?**
*Default: soft-archive everything; the review sweeps' ⌫ archives, and hard delete exists only in Inbox triage (untriaged captures are disposable) and the Logbook. Storage is free, regret isn't. Auto-backup a dated JSON archive daily, rotate 14 ([04 §6](04-architecture.md)).*

**13. What does "done" look like for the whole project?**
Not a feature question, but the most important one: is this a 6-month tool-build with an end state, or an open-ended platform? *Default: declare 1.0 "done" when the Loop Closure Rate holds ≥80% for a month and the weekly review runs on rails. After that, the trigger table in [06 §2](06-mvp-and-roadmap.md) governs — the app is finished until usage says otherwise. An app that is allowed to be finished is an app that survives.*
