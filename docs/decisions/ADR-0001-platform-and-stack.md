# ADR-0001: Initial platform and technology direction

- Status: Proposed; owner review required
- Date: 2026-12-22

## Context

The application must target Windows, Android, and iOS. The owner wants to learn modern C++ and Qt deeply while keeping presentation, business logic, and persistence independent.

## Proposed decision

- C++20 for application/domain implementation.
- Qt 6 for cross-platform application infrastructure.
- Qt Quick/QML for the primary presentation layer.
- CMake as the build system.
- SQLite as the initial local database.
- Qt SQL as the initial SQLite access option.
- CTest plus Qt Test and a C++ unit-test framework selected during implementation.

Use the latest suitable supported Qt 6 minor available to the actual development toolchains. Record the exact patch release and platform toolchain versions in the build documentation. Do not assume that a module or platform combination is available merely because it appears in generic Qt documentation.

## Rationale

Qt Quick is designed for QML-based, touch-friendly interfaces and has C++ integration points. Qt documents Qt Quick as suitable for mobile and desktop UI development. Qt uses CMake as its primary build system.

SQLite supports an embedded local database and transactions. Qt SQL provides a driver-based abstraction, while its connection thread affinity must be respected.

## Consequences

Positive:
- one principal UI technology across desktop and mobile;
- explicit C++/QML boundary;
- practical local persistence;
- broad opportunity to learn Qt's application lifecycle and deployment tooling.

Costs and risks:
- QML and Qt object ownership require dedicated study;
- Android and iOS require platform-specific toolchains and validation;
- SQLite is not a synchronization service;
- Qt SQL has connection lifecycle and thread-affinity constraints;
- mobile packaging/signing cannot be inferred from desktop success.

## Alternatives considered

- Qt Widgets: mature desktop UI, but not selected as the primary UI because mobile/touch support is a first-class goal.
- A web UI: not selected because the learning goal is specifically Qt/C++.
- PostgreSQL/server-first: deferred because the initial product is local-first and single-user.
- Direct SQL in application services: rejected because it couples use cases to persistence.

## Revisit when

- the selected Qt release cannot support a required target/toolchain;
- measured persistence requirements exceed SQLite's practical fit;
- synchronization becomes an approved product requirement;
- Qt SQL creates a concrete limitation that justifies another persistence adapter.
