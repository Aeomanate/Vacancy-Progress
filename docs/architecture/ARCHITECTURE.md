# Architecture

## 1. Intent

Use pragmatic dependency inversion inspired by Hexagonal/Clean Architecture. Boundaries are mandatory; a large framework of interfaces is not.

Support replacing QML presentation and SQLite persistence, testing the portable C++26 core without Qt/database, adding vacancy sources without changing use cases, and adding OS capabilities without leaking native APIs.

This document is the canonical architecture contract for runtime flow, layer responsibilities, dependencies, persistence, asynchronous work, and platform/external adapters. [QtMentoring.md](../../QtMentoring.md) owns mentoring guidance, learning expectations, and project quality budgets; it links here instead of maintaining a parallel architecture description.

## 2. Runtime flow

~~~text
User interaction
  -> QML View / Qt Quick Controls
  -> C++ Presentation Model (QObject / QAbstractItemModel)
  -> Application Facade / Use Case
       -> Domain model and policies
       -> Application-owned ports
            -> Infrastructure adapters
                 -> SQLite / HTTP / OS APIs
~~~

Read flows may use query-specific read models. Write flows pass through application operations that validate requests and invoke domain behavior.

## 3. Layers

### Presentation
Qt Quick/QML and thin C++ presentation models. Owns navigation, layout, accessibility, transient interaction state, and application-facing calls.

Rules: no SQL/schema/transactions/business policy in QML; no direct infrastructure construction; QML models are not domain entities; prefer typed QML module registration and explicit properties/signals over implicit context injection.

### Application
Owns use cases, DTOs, ports, and workflow orchestration. Coordinates domain behavior and infrastructure abstractions. Defines atomic operation requirements through persistence contracts. Does not know SQL schema, Qt SQL driver details, QML names, or provider SDKs.

Do not create one class per trivial getter/setter. Group by cohesion and testability.

### Domain
Portable ISO C++26 entities, value objects, invariants, and policies. No dependency on QObject, QML, QSqlDatabase, SQL, SQLite, HTTP, or AI SDKs.

### Infrastructure
Owns SQLite schema/migrations/SQL/repositories/transactions, HTTP and parsing, AI adapters, logging, backup, and platform capability adapters. It implements application-owned contracts and does not leak driver/native/provider types.

## 4. Dependency rule and composition root

Presentation -> Application -> Domain. Infrastructure -> Application/Domain contracts.

One explicit composition root constructs concrete adapters and connects services to presentation models. Avoid service locators and global mutable singletons.

Suggested initial layout, to be challenged before implementation:

~~~text
src/
  app/
  domain/
  application/
  infrastructure/
    persistence/sqlite/
    vacancy_sources/
    note_processing/
    platform/
  presentation/
    models/
    qml/
tests/
  domain/
  application/
  infrastructure/
  ui/
~~~

## 5. Qt/QML integration

Use QML for visual composition and C++ for application-facing behavior. Expose narrow presentation models and operation APIs.

- Use Qt model/view for meaningful dynamic collections.
- Evaluate QAbstractListModel/QAbstractItemModel instead of copying datasets into JavaScript arrays.
- Learn model notification contracts, roles, stable identity, and proxy models.
- Prefer qt_add_qml_module, QML_ELEMENT, and typed properties/signals.
- Keep presentation state distinct from persistent domain state.
- Keep design tokens/components in the presentation layer.
- QML is not a general-purpose application scripting layer.

## 6. Persistence and transactions

Start with SQLite behind a persistence adapter; Qt SQL is the first candidate.

- Repositories map relational records to domain/application representations.
- Migrations are versioned, deterministic, and never silently discard data.
- Foreign-key enforcement is enabled and verified on every connection.
- Constraints enforce invariants in addition to application checks.
- Multi-record writes execute in infrastructure-controlled transactions.
- Failed operations roll back and return actionable errors.
- SQL errors are translated; driver errors do not become UI policy.
- Backup/restore accounts for journal mode and required files.

QSqlDatabase connections are thread-affine. Never share a connection across threads. Do not enable WAL by reflex; measure concurrency, checkpoint, backup, and mobile file behavior first.

## 7. Asynchronous work

Network retrieval, large parsing, and AI processing must not block the GUI thread. Choose Qt async APIs, worker objects moved to QThread, or Qt Concurrent according to the workload. Do not create threads for short local operations without measurement. Define cancellation, ownership, error propagation, and shutdown. Keep database connections thread-confined.

## 8. OS capability adapters

Use Qt APIs first. For a required native capability, define a narrow application-facing port and implement it in a platform adapter. Examples: secure storage, share sheet, system file picker, notifications, deep links, background execution, and platform file locations.

Keep native SDK types and Q_OS_* conditionals inside platform modules. Avoid a monolithic PlatformManager. Provide explicit unsupported/failure results and usable fallbacks.

## 9. External adapters

Vacancy source adapters normalize source identity, canonical URL, source-specific ID, fields, provenance, retrieval time, warnings, and errors. Parsing and retrieval are separate; unsupported sources allow manual entry.

Meeting note processors return proposals with target scope, value, evidence, confidence/uncertainty, and conflicts. They do not receive repositories or write to the database.

## 10. Error model

Distinguish validation, not found, duplicate/ambiguous match, unsupported source, offline/timeout, partial extraction, persistence constraint, transaction, migration, external processor, and cancellation. Logs must be useful without leaking private notes.

## 11. Evolution

Do not introduce synchronization, backend services, event sourcing, CQRS frameworks, microservices, or generic plugin systems without a concrete requirement and ADR.
