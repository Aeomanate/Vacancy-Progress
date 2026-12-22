# Architecture

## 1. Architectural intent

Use a dependency-inverted, layered architecture inspired by Clean Architecture and Hexagonal Architecture. Keep it pragmatic: boundaries are mandatory; a large framework of interfaces is not.

The architecture must support:
- replacing QML presentation without rewriting domain rules;
- replacing SQLite persistence without rewriting use cases;
- testing domain behavior without Qt or a database;
- adding vacancy-source adapters without changing existing parsers;
- replacing an AI note processor without changing domain or application logic.

## 2. Logical layers

### Presentation
Technology: Qt Quick/QML and thin C++ presentation models.

Responsibilities:
- navigation, layout, forms, accessibility, and interaction state;
- presenting application data;
- validation feedback suitable for the user;
- invoking application-facing commands/queries;
- adapting layouts for desktop and touch screens.

Rules:
- no SQL, schema knowledge, or transaction management;
- no business policy hidden in QML JavaScript;
- no direct construction of infrastructure implementations;
- QML models are presentation models, not domain entities.

### Application
Responsibilities:
- use cases and workflow orchestration;
- input validation that belongs to an operation;
- coordinating repositories and external ports;
- mapping domain outcomes into application results;
- defining atomic operation boundaries through persistence abstractions;
- handling cancellation and asynchronous operation results.

Candidate use cases:
- ImportVacancyReference;
- ReviewVacancyImport;
- CreateCompany;
- UpdateCompanyProfile;
- CreateVacancy;
- CreateApplication;
- ChangeApplicationStage;
- RecordMeeting;
- ProcessMeetingCommentary;
- ReviewExtractedFactProposals;
- GetApplicationPipeline;
- GetMeetingQuestionChecklist.

Do not create one class per trivial getter/setter by default. Group queries and commands according to cohesion and testability.

### Domain
Responsibilities:
- entities, value objects, invariants, and domain policies;
- application lifecycle rules;
- fact scope and provenance concepts;
- meeting-question state rules;
- rules for preserving historical facts and detecting conflicts.

The domain must not depend on Qt UI, QSqlDatabase, SQL, SQLite, HTTP, or a vendor-specific AI SDK. Plain C++20 is preferred for the core.

### Infrastructure
Responsibilities:
- SQLite schema, migrations, SQL queries, repositories, and transaction implementation;
- HTTP clients and website/API adapters;
- HTML/JSON-LD parsing;
- AI-provider adapters;
- logging, backup, and platform-specific integration.

Infrastructure implements interfaces owned by the application/domain boundary. It must not leak SQL rows or provider SDK objects into domain types.

## 3. Dependency rule

Dependencies point inward:

`Presentation -> Application -> Domain`

`Infrastructure -> Application/Domain contracts`

The composition root is the only place that knows concrete implementations and wires them together. The domain does not call outward into infrastructure.

A practical initial target layout (to be validated by the owner in the first assignment):

```text
src/
  app/                 # composition root, startup
  domain/
    company/
    vacancy/
    application/
    meeting/
    knowledge/
  application/
    ports/
    use_cases/
    queries/
  infrastructure/
    persistence/sqlite/
    vacancy_sources/
    note_processing/
    platform/
  presentation/
    models/
    qml/
tests/
  unit/
  integration/
  ui/
docs/
```

This is a proposal, not a mandate to create every directory immediately. Begin with the smallest structure that makes the boundaries visible.

## 4. UI integration

Use QML for visual composition and C++ for application-facing behavior. Expose narrow presentation models and operation interfaces to QML.

Use Qt's model/view integration for collections where it provides value. For dynamic lists backed by C++, evaluate QAbstractListModel/QAbstractItemModel rather than copying entire datasets into JavaScript arrays.

Keep presentation state distinct from persistent domain state. A selected tab, expanded panel, or current filter should not become a database entity without a product reason.

## 5. Persistence and transactions

Start with SQLite through a persistence adapter, initially using Qt SQL unless the owner makes and documents a better-supported choice.

- Repositories translate between relational records and domain objects.
- Migrations are versioned, repeatable in tests, and never silently discard user data.
- Foreign-key enforcement must be explicitly enabled and verified on every connection.
- Unique constraints and indexes enforce important invariants in addition to application checks.
- Multi-record operations execute inside a transaction controlled by the persistence boundary.
- Failed operations roll back and return an actionable error.
- SQL errors are translated into application-level errors; raw driver errors do not become UI policy.
- Backup/restore must account for SQLite journal mode and all required database files.

Qt's QSqlDatabase connection is thread-affine. The connection must be used in the thread that created it (or moved according to Qt's documented rules). Do not share one QSqlDatabase connection across worker threads.

Do not enable WAL by reflex. Evaluate its same-host requirement, single-writer behavior, checkpointing, backup implications, and target-platform behavior before recording it as a decision.

## 6. Asynchronous work

Network retrieval, parsing of large documents, and AI processing must not block the GUI thread.

The owner must choose and document an approach appropriate to the operation:
- Qt asynchronous APIs and signals;
- worker objects moved to QThread;
- Qt Concurrent for suitable independent work;
- another approach supported by the selected Qt release.

Do not create threads for ordinary short local queries without measurement. Define cancellation, lifetime, error propagation, and shutdown behavior for each asynchronous workflow.

## 7. External adapters

### Vacancy source adapter
A source adapter accepts a reference and returns a normalized extraction result with:
- source identity;
- canonical URL and any source-specific identifier;
- extracted fields;
- field-level provenance;
- retrieval timestamp;
- warnings and errors.

Parsing and network retrieval are separate concerns. Unsupported sources must return a clear unsupported result and allow manual entry.

### Meeting note processor
A provider-independent port accepts user-approved input and returns a set of proposals. A proposal identifies target scope (company, vacancy, person, meeting, question/answer, or special note), proposed value, evidence excerpt, confidence/uncertainty, and conflict information.

The adapter must not receive a repository or write to the database. The application layer presents proposals for user review and applies approved changes through use cases.

## 8. Error model

Distinguish at least:
- validation failure;
- not found;
- duplicate/ambiguous match;
- unsupported source;
- network timeout/offline;
- partial extraction;
- persistence constraint failure;
- transaction failure;
- migration failure;
- external processor failure;
- cancellation.

Errors must be observable in logs without leaking private meeting content unnecessarily. User-facing messages should explain the next useful action.

## 9. Architecture evolution

Do not introduce synchronization, a backend, plugin systems, event sourcing, CQRS frameworks, or microservices in the initial version.

Use ADRs for consequential decisions. Revisit architecture only when a requirement, measured constraint, or concrete implementation issue justifies it.
