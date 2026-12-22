# Milestones and assignments

Milestones are gated by evidence, not dates. The owner writes all application code; the mentor explains, assigns, and reviews.

## M0 — Project framing

Exit: product scope/non-goals understood; C++26/Qt/toolchain policy reviewed; architecture/data questions recorded; owner approves first target.

## M1 — System design and Qt orientation

### Assignment 1: Architecture proposal

Deliver:
1. Component/dependency diagram and runtime call flow.
2. Initial ER diagram.
3. Domain entities, responsibilities, invariants, and lifecycle.
4. Transaction boundaries and failure behavior.
5. QML-to-C++-to-use-case flow.
6. Platform capability map: Qt API versus native adapter.
7. C++26 portability strategy and initial compiler matrix.
8. Open questions and assumptions.

Review: Can SQLite and QML be replaced without rewriting domain behavior? Can use cases be tested without Qt/SQLite? Who owns each QObject? How does QML reach a use case? What makes writes atomic? How are facts sourced and reconciled? What C++26 subset is common to target toolchains?

### Assignment 2: Qt Quick/C++ prototype

Owner builds one company list/detail window, C++ presentation model exposed through a typed QML module, fake in-memory data, create/select/update, basic design tokens and responsive layout. No SQL and no business rules in QML.

Owner explains QObject ownership, signals/slots/queued delivery, Q_PROPERTY/binding, QAbstractListModel roles/notifications, QML module registration, and QML/C++ responsibilities.

Exit: UI works; model notifications are correct; lifetimes explicit; qmllint clean of project-owned warnings; GUI responsive; presentation can change without domain changes.

## M2 — Portable domain/application

Refine domain model; define invariants and lifecycle transitions; implement use cases against in-memory ports; test core without Qt/SQLite; compile C++26 portable core with GCC, Clang, MSVC; document feature limitations.

Exit: independent domain tests; invalid transitions rejected; declared compiler matrix passes; application depends on contracts.

## M3 — SQLite persistence

Design schema; add forward-only migrations; implement repositories/transaction boundaries; enforce foreign keys and parameterized SQL; test rollback, constraints, migration paths, query plans; benchmark deterministic dataset; implement backup/restore.

Exit: failed writes leave no partial state; supported versions migrate safely; restore passes integrity checks; metrics measured.

## M4 — Application pipeline and meetings

Global application list, filters, sorting, pagination, status history, next actions, question templates/checklists, raw notes, structured facts, company/vacancy history.

Exit: company/vacancy/application distinct; unanswered/follow-up questions visible; provenance inspectable.

## M5 — Vacancy import

Define source contract; implement one permitted public source; parse structured metadata; handle duplicates; timeout/cancellation/partial result/manual fallback; fixture tests.

Exit: import produces reviewable proposals; unsupported sources degrade gracefully; user confirms before persistence.

## M6 — AI-assisted meeting processing

Provider-independent port; deterministic fake; proposal/evidence/uncertainty format; contradictions and unclassified notes; accept/reject/defer review; real provider only after privacy/consent review.

Exit: processor cannot write directly; raw commentary retained; accepted facts trace to evidence; conflicts require review.

## M7 — Cross-platform delivery

Exact platform/toolchain matrix; Windows build/runtime; Android build and device/emulator validation; iOS build and simulator/device validation; justified native adapters; lifecycle/storage/keyboard/touch/accessibility/signing/packaging tests.

Exit: core workflows run on all three platforms; unsupported configurations explicit; release artifacts reproducible.

## M8 — Production quality and Senior review

Compiler/platform CI matrix; static analysis/sanitizers; QML lint/UI smoke; DB benchmarks/failure tests; profiling report; privacy/security and recovery review; architecture presentation/ADR/release checklist.

Exit: quality gates reproducible; no critical/high data-loss/security issue; trade-offs defensible; docs match implementation.

## Current next step

Complete **M1 Assignment 1: Architecture proposal**. Do not write production schema or full UI until relationships, dependency boundaries, compiler portability, and platform strategy have been reviewed.
