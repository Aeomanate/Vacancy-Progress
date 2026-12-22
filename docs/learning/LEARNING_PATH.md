# Learning path: C++26 / Qt Senior engineering

## Objective

Build a production-minded cross-platform Qt application while demonstrating modern C++26, Qt 6/QML, architecture, database engineering, asynchronous programming, testing, performance, portability, and technical ownership. A personal project alone does not prove Seniority; it must provide evidence of judgment, design ownership, review discipline, and delivery.

## Track A — C++26 and compiler portability

Study value/reference semantics, RAII, ownership, move semantics, const-correctness, templates, concepts, ranges, error handling, exception safety, concurrency, standard-library evolution, feature-test macros, ABI, and compiler conformance.

Exercise: build a portable domain library in C++26 mode under GCC, Clang, and MSVC. Keep implementation within the intersection of the declared supported feature set. Explain compiler differences.

## Track B — Qt 6 and QML

Study QObject ownership/lifetime, signals/slots, queued connections, event loop, Q_PROPERTY/NOTIFY, QML registration/modules, property binding, model/view, QAbstractListModel, Qt Creator kits, AUTOMOC, deployment, and debugging.

Exercise: company list/detail prototype with C++ presentation model and fake in-memory data. No database. Use typed QML registration and correct model notifications.

## Track C — UI engineering

Study Qt Quick Controls, styling, reusable QML components, semantic tokens, responsive/adaptive layouts, accessibility, focus/keyboard, touch targets, localization, and UI tests.

Exercise: implement a small design system and prove it adapts from desktop to phone without duplicating business logic.

## Track D — Architecture

Study dependency inversion, Hexagonal/Clean Architecture, use cases, ports/adapters, composition roots, DTO boundaries, state machines, transaction contracts, and ADRs. Learn when patterns are unnecessary.

Exercise: replace in-memory ports with SQLite without changing domain rules/tests.

## Track E — SQLite

Study keys, normalization, constraints, joins, indexes, query plans, transactions, rollback, isolation, migrations, foreign-key enforcement, journal modes, connection/thread affinity, backup/restore, and fault injection.

Exercise: persist company/vacancy/application workflows; prove migration safety, atomicity, referential integrity, and measured query performance.

## Track F — Network and vacancy extraction

Study HTTP semantics, redirects, timeouts, cancellation, Qt Network, JSON-LD, HTML parsing, source adapters, provenance, duplicate resolution, rate limits, and legal boundaries.

Exercise: one permitted public source plus manual fallback, with deterministic fixture tests.

## Track G — Meetings and AI knowledge

Study structured extraction, schema validation, evidence/provenance, uncertainty, contradiction detection, human review, privacy, consent, and provider-independent interfaces.

Exercise: deterministic fake processor and proposal review first. Real providers are later adapters and never write directly to repositories.

## Track H — Cross-platform engineering

Study Qt platform matrices, CMake toolchains, Android SDK/NDK/JDK/Gradle, Xcode/signing/provisioning, app lifecycle, permissions, storage, system integrations, accessibility, and device validation.

Exercise: Windows, Android, and iOS builds/runs with exact toolchain matrix and platform-specific evidence.

## Track I — Senior quality and ownership

Study testing strategy, static analysis, sanitizers, profiling, performance budgets, CI matrices, reproducible releases, diagnostics/privacy, backup/recovery, security review, code review, risk analysis, and technical communication.

Exercise: release candidate, profiling report, failure-mode analysis, ADR set, and architecture presentation.

## Pattern curriculum

| Pattern | Project reason | Proof |
|---|---|---|
| Repository | Persistence boundary | In-memory and SQLite adapters share contract |
| Adapter | Website/provider/OS integration | Add adapter without changing use cases |
| Strategy | Genuinely different source parsers | New parser does not change existing ones |
| State machine | Constrained application lifecycle | Invalid transitions rejected |
| Unit of Work/transaction port | Atomic multi-record writes | Failure injection proves rollback |
| MVVM/presentation model | QML observable state | UI changes without domain changes |
| Dependency injection | Composition/testing | Tests swap infrastructure |
| Query/read model | Complex pipeline screen | Read optimization does not corrupt writes |

Do not add patterns for their names.

## Study method

Read primary docs, build an isolated experiment, explain the concept in your own words, apply it to one requirement, add tests, record ADR for consequential decisions, and request review. Match references to actual Qt/compiler versions.

## Competency evidence

Demonstrate portable C++26 core across compilers; clear Qt/QML/C++ ownership and flow; testable application/domain boundaries; safe schema/migrations/transactions/recovery; cancellable async operations; responsive accessible UI; real Windows/Android/iOS delivery; measured performance improvements; defensible decisions and reviews.
