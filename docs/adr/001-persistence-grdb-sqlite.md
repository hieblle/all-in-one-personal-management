# ADR-001 — Persistence: GRDB.swift over SQLite

**Status:** Accepted (concept phase, 2026-07)
**Deciders:** Owner, after a structured three-way evaluation (SwiftData vs Core Data vs GRDB/SQLite), each option argued by an advocate including a mandatory strongest-argument-against-itself section, then judged.

## Context

Solo technical builder-owner; macOS 15+; SwiftUI app; local-first and privacy-first; ~10–16 entities with rich polymorphic cross-links; **full-text search across notes/tasks/books is a core feature**; Markdown/JSON export required; future local-AI (embeddings/RAG over notes) desirable; possible future iCloud sync; app built substantially with AI-assisted coding in 2026; the data is an irreplaceable personal corpus expected to live for decades.

## Decision

**GRDB.swift over SQLite**, isolated in the `KeelStoreLive` package target behind the store protocols defined in [04 §1.4](../04-architecture.md). FTS5 external-content tables in the same database file. Append-only `DatabaseMigrator` migrations, tested in CI against fixture databases.

## Why GRDB won

The app's stated soul — full-text search over years of personal data — is the one criterion where the other two candidates conceded defeat in their own honesty sections: both the SwiftData and Core Data advocates independently named GRDB+FTS5 as the alternative that "should keep you up at night." Decisive factors:

1. **FTS quality.** FTS5 gives tokenization, prefix matching, BM25 ranking, and `snippet()` natively, transactionally with writes, in the same file. The alternatives require a sidecar index (FTS5-beside-SwiftData, or Core Spotlight) kept in sync via history APIs — *more* moving parts than just using GRDB, and the sidecar's sync logic is exactly the kind of subtle, failure-prone glue a solo dev shouldn't own for a core feature.
2. **Long-term data safety.** Append-only, named, testable migrations plus a plain SQLite file that opens with any tool in 2036 is the strongest durability story available. SwiftData's migration machinery has a real (and admitted) history of data-loss bugs on an annual fix cadence — unacceptable risk for an irreplaceable personal corpus.
3. **Link-model fit.** The polymorphic `Link(sourceKind, sourceId, targetKind, targetId, role)` table ([03 §2](../03-data-model.md)) is boring, indexable SQL, queryable in every direction. SwiftData's model inheritance (shipped 2025) is young; Core Data's abstract entities work but drag in single-table-inheritance baggage.
4. **Local AI.** `sqlite-vec` plus FTS5 hybrid search in one SQL query is a genuinely better substrate for RAG over personal notes than `[Float]` blobs and brute force. (Eyes open: Apple's system SQLite disables runtime extension loading, so sqlite-vec must be compiled into the app and registered via `sqlite3_auto_extension()` before the first connection — or GRDB built against a custom SQLite. A day of build plumbing when the feature is actually built, not a drop-in.)
5. **SwiftUI fit and velocity are near-parity, not SwiftData landslides.** GRDBQuery's `@Query` over `ValueObservation` matches the ergonomics with more precise invalidation — and it works with FTS queries, which SwiftData's `@Query` cannot express at all. GRDB 7 was rebuilt for Swift 6 strict concurrency.

## What was compelling from the losers

- **SwiftData:** schema-as-Swift-code is genuinely AI-refactorable, and `ModelConfiguration(cloudKitDatabase:)` is unbeatable sync for effort-to-result. This is why SwiftData is the named runner-up.
- **Core Data:** the training-data-depth argument for AI-assisted coding is sharp, and `NSCoreDataCoreSpotlightDelegate` giving system-wide Spotlight search nearly for free is genuinely attractive. Neither outweighs building the core feature on a workaround.

## Mitigations for GRDB's honest weaknesses

- **Bus factor (essentially one maintainer for ~11 years).** GRDB is a thin, readable layer over SQLite's C API; pin versions, vendor the source if ever needed. The data format (plain SQLite) is maintainer-independent — worst case is swapping a wrapper, not migrating data.
- **Betting against the platform owner.** Persistence is isolated behind the store seam emitting `Sendable` value types (good practice anyway); views never see GRDB. If Apple ships a decisively better SwiftData, the swap surface is one package target plus a contract-test suite that already exists.
- **Sync.** Start local-first as planned; adopt CloudKit-backed SQLite sync (e.g. the SQLiteData/SharingGRDB lineage) or hand-rolled last-writer-wins when the need materializes. UUIDs everywhere keep this tractable.
- **Spotlight envy.** A `CSSearchableIndex` feed from the same tables is a small optional add-on later.

## Escape hatch (the condition for revisiting)

Switch to SwiftData only if **iCloud sync across many devices becomes the app's primary feature while search demands stay modest**, or if Apple ships SwiftData with native FTS/vector search *and* a proven migration track record. The store seam keeps views and domain types persistence-agnostic, and the data is plain SQLite — an afternoon's ETL, not a rewrite. Outside that condition, relitigating storage is banned by [06 §3](../06-mvp-and-roadmap.md), risk 8.
