# Keel — a personal operating system for macOS

*Working name: **Keel** — the part of the boat that keeps you steady and on course. Rename freely; module prefixes follow the app name.*

A calm, local-first macOS app that runs one person's working life as a single system: what to do, why it matters, what you learned, and where your attention actually went — connected in one place, maintained by two short daily rituals, owned entirely by you.

**Status: concept phase.** This repository currently contains the full product concept, architecture, and roadmap. Implementation has not started. Read the documents below in order before writing code.

## The one-paragraph pitch

An execution engine with a memory. Tasks, projects, notes, reading, and focus time live in one data graph, so "what should I do right now?" and "is my time going where I said it should?" are answerable in one screen, offline, in under two seconds. It is not another todo app: it is the connective tissue between deciding, doing, learning, and reflecting — built native for macOS in Swift, with all data in a plain SQLite file on your machine.

## Click dummy

Open [prototype/klickdummy.html](prototype/klickdummy.html) in a browser to click through one example day (German): plan, capture, focus, shut down, compare the week. It is a throwaway prototype for judging the idea, not app code.

## Documents

| Doc | Contents |
|---|---|
| [01 — Vision, Problems, Workflows](docs/01-vision-and-problems.md) | Product vision, the seven core user problems, the daily/weekly workflows that keep the system alive |
| [02 — Information Architecture](docs/02-information-architecture.md) | Navigation structure, the user-facing object model, the linking model, search, IA anti-goals |
| [03 — Data Model](docs/03-data-model.md) | Full entity catalog, status enums and transitions, relationships, hardest modeling problems, export mapping |
| [04 — Architecture](docs/04-architecture.md) | Swift/macOS architecture: layers, packages, platform integration, concurrency, search, export, testing |
| [05 — UI Design](docs/05-ui-design.md) | Screen-by-screen layouts, interaction design, quick-entry syntax, visual language, banned anti-patterns |
| [06 — MVP & Roadmap](docs/06-mvp-and-roadmap.md) | v0.1 "The Loop", phased roadmap with unlock triggers, kill criterion, risks of overbuilding |
| [07 — Open Questions](docs/07-open-questions.md) | Questions to answer before implementation, each with a recommended default |
| [ADR-001 — Persistence: GRDB/SQLite](docs/adr/001-persistence-grdb-sqlite.md) | The SwiftData vs Core Data vs GRDB decision, full reasoning, escape hatch |

## Design principles (the short version)

1. **Capture is frictionless and sacred.** Global hotkey → type → Enter, under two seconds, zero required fields. If capture ever fails, the system dies.
2. **Today is the dashboard.** No separate cockpit screen; the list you work from is the screen that answers "what now?"
3. **Reviews are the maintenance mechanism.** A 3-minute shutdown and a 25-minute weekly review are where triage, pruning, and stale-detection happen — pre-populated by the app, never assembled by hand.
4. **One graph, zero re-entry.** Relationships emerge from normal use (starting a timer on a task, writing `[[links]]` in a note) — never from filing homework.
5. **Attention accounting.** Time and focus data are compared against stated priorities automatically. The weekly gap between intention and behavior is the app's signature feature.
6. **Earn every feature.** Total ritual budget ≤ 15 min/day + 30 min/week. Deferred modules have explicit usage triggers that unlock building them. Retention failure is a core-loop failure and may never be fixed by adding features.

## Tech summary

- **Platform:** macOS 15+, Swift 6 (strict concurrency), SwiftUI, single main window + menu bar extra + global capture panel
- **Persistence:** GRDB.swift over SQLite, FTS5 full-text search, append-only migrations ([why](docs/adr/001-persistence-grdb-sqlite.md))
- **Architecture:** one local SPM package (`KeelKit`) with six targets — pure domain, store seam, live GRDB store, search, export, analytics; views in the app target
- **Privacy:** App Sandbox on, **no network entitlement** — the v1 app is provably incapable of network access; no accounts, no telemetry, ever
- **Data ownership:** JSON export is the lossless backup format from week 1; Markdown vault export is the escape hatch to Obsidian-compatible plain files
