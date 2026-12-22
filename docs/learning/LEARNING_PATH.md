# Learning path: C++ / Qt Senior engineering

## 1. Objective

Build a real cross-platform application while demonstrating the engineering skills expected of a Senior C++/Qt developer: sound modern C++, Qt 6/QML fluency, architecture, persistence, asynchronous programming, testing, performance work, platform delivery, and technical decision-making.

This is a learning plan, not a promise that completing the app alone qualifies someone for a Senior role. Seniority also requires demonstrated ownership, judgment, communication, code review, and delivery experience.

## 2. Priority order

### Track A — Qt and QML fundamentals
Study:
- QObject, parent-child ownership, object lifetime, QObject trees;
- signals/slots, queued connections, event loop;
- Q_PROPERTY, NOTIFY, QML registration/context and type exposure;
- QML bindings, components, states, layouts, controls;
- Qt Quick model/view and C++ models;
- QML/C++ boundary design and debugging tools.

Project exercise: build a company list and detail screen using fake in-memory data. QML renders and edits; C++ presentation models expose state; no database yet.

### Track B — Modern C++ and design
Study:
- value/reference semantics, const-correctness, move semantics;
- RAII, smart pointers, ownership and lifetime;
- error handling and exception safety;
- templates and standard library facilities used by the project;
- SOLID and dependency inversion;
- interface design, composition, cohesion, testability;
- concurrency fundamentals and data-race avoidance.

Project exercise: implement domain types and use cases in plain C++ where practical. Test them without a QML engine or database.

### Track C — Relational data and SQLite
Study:
- relational modeling, keys, normalization, constraints;
- joins, indexes, query plans and pagination;
- transactions, rollback, isolation and failure behavior;
- SQLite foreign-key enforcement and journal modes;
- versioned schema migrations;
- Qt SQL connection lifecycle and thread affinity;
- backup/restore and data integrity checks.

Project exercise: persist companies and vacancies, then applications. Test constraints, migration from an older schema, and rollback after a multi-step failure.

### Track D — Application architecture
Study:
- Clean Architecture / Hexagonal Architecture as dependency rules;
- use cases, ports/adapters and repository boundaries;
- command/query separation as a lightweight organization technique;
- state machines for application stages;
- transaction boundary design;
- dependency injection/composition root;
- architecture decision records.

Project exercise: swap an in-memory repository for SQLite without changing domain tests or business rules.

### Track E — Network and data extraction
Study:
- HTTP semantics, redirects, status codes, timeouts and cancellation;
- Qt Network asynchronous APIs;
- HTML parsing and JSON-LD metadata;
- source-specific adapter design;
- validation, provenance and duplicate detection;
- rate limits, terms of use, robots policies and privacy.

Project exercise: support one public vacancy source plus manual fallback. Add a fake HTTP adapter for deterministic tests.

### Track F — Meeting knowledge and AI integration
Study:
- schema-constrained output and validation;
- extraction versus inference;
- confidence, provenance and evidence;
- conflict detection and human-in-the-loop review;
- privacy and consent;
- provider-independent ports and adapter tests.

Project exercise: begin with a deterministic fake note processor and manual proposal review. Add a real provider only after the workflow and safety rules are tested.

### Track G — Cross-platform delivery
Study:
- Qt platform support matrix;
- Qt Creator kits and CMake toolchains;
- Android SDK/NDK/JDK/Gradle integration;
- Xcode, signing, provisioning, and iOS packaging;
- application lifecycle, permissions, file locations and keyboard behavior;
- responsive layouts, touch targets, accessibility;
- platform-specific testing and release packaging.

Project exercise: build and run the same core workflows on Windows, Android, and iOS. A build-only check is not device validation.

### Track H — Senior-level quality and ownership
Study:
- unit, integration, contract, UI and end-to-end tests;
- test doubles and deterministic asynchronous tests;
- static analysis, sanitizers and compiler diagnostics;
- profiling CPU, memory, startup, database queries and UI responsiveness;
- logging and privacy-safe diagnostics;
- CI matrices, release automation and versioning;
- code review, ADRs, risk analysis and technical communication.

Project exercise: produce a release candidate, profiling report, failure-mode review, and an architecture presentation.

## 3. Pattern curriculum

Use a pattern only when a requirement motivates it.

| Concept | Project use | Learning proof |
|---|---|---|
| Repository | Company/vacancy/application persistence | Swap SQLite and in-memory implementations |
| Adapter | Vacancy sites and AI providers | Add a new source without changing use cases |
| Strategy | Source-specific parsing | Select parser by source capability |
| Dependency injection | Composition root | Replace infrastructure in tests |
| State machine | Application lifecycle | Reject invalid transitions |
| Unit of Work / transaction boundary | Atomic multi-record persistence | Demonstrate rollback |
| Observer / signals | Presentation refresh | Explain direct vs queued delivery and lifetime |
| MVVM | QML presentation | Keep view state separate from domain |
| Command/query separation | Application use cases | Keep writes and read models clear without framework overhead |

Also learn when not to use these patterns. A single SQLite implementation does not automatically justify a generic persistence framework; one UI does not require a plugin architecture.

## 4. Suggested study method

For each topic:
1. Read the official reference listed in `docs/references/TECHNICAL_REFERENCES.md`.
2. Build a small isolated experiment.
3. Explain the concept in your own words.
4. Apply it to one project requirement.
5. Add tests that prove the behavior.
6. Record a short ADR if the choice has long-term consequences.
7. Ask for review and revise the design before moving on.

Prefer primary Qt, SQLite, CMake, and C++ references over tutorial snippets. Check that documentation matches the Qt version selected by the project.

## 5. Competency evidence

By the end, the repository should contain evidence that you can:
- explain Qt object ownership and thread affinity;
- design and expose C++ models to QML;
- isolate domain logic from UI and infrastructure;
- design relational schemas and safe migrations;
- define and test transaction boundaries;
- implement cancellable asynchronous work;
- build and validate all target platforms;
- profile and fix a measured bottleneck;
- review a design and communicate trade-offs;
- maintain a reliable release and recovery process.
