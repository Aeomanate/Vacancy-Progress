# Quality, testing, and delivery

## 1. Testing strategy

Test at the narrowest useful boundary first. A test suite must prove behavior, not merely execute code.

### Domain unit tests
- plain C++ where practical;
- no database, network, QML engine, or real AI provider;
- entity invariants and value-object validation;
- application status transitions;
- fact conflict and provenance rules;
- question checklist state transitions.

### Application tests
- use cases with in-memory repository/port fakes;
- validation and error mapping;
- duplicate resolution;
- proposal review and approval;
- transaction request semantics at the application boundary.

### Infrastructure integration tests
- temporary SQLite database per test or test fixture;
- migrations from every supported schema version;
- foreign-key enforcement;
- uniqueness and indexes;
- rollback after injected failure;
- repository mapping and query behavior;
- backup/restore;
- HTTP adapter tests against controlled fixtures, not live websites.

### UI tests
- QML component tests where useful;
- interaction tests for critical workflows;
- accessibility and keyboard/touch behavior;
- application pipeline and meeting checklist smoke tests.

### Platform tests
- Windows build and runtime;
- Android build plus emulator/device validation;
- iOS build plus simulator/device validation;
- file storage, app lifecycle, keyboard, permissions, and packaging.

## 2. Reliability requirements

- Never report success before a database commit succeeds.
- Never swallow persistence, migration, or network errors.
- Use explicit transaction rollback on failure.
- Avoid holding a transaction open during network or AI operations.
- Do not assume a network response is complete, valid, current, or trustworthy.
- Treat cancellation as a normal operation outcome.
- Ensure background work cannot outlive the objects it references.
- Ensure UI updates occur through safe Qt thread-affinity mechanisms.
- Keep schema migrations deterministic and tested against representative existing data.

## 3. SQLite-specific checks

- Enable foreign-key enforcement for every connection and verify it.
- Index child foreign-key columns and query/filter columns based on actual access patterns.
- Use parameterized queries.
- Validate transaction support and error behavior through the selected driver.
- Evaluate WAL versus rollback journal based on device, backup, concurrency, and recovery needs.
- Document how backup/restore handles active connections and journal/WAL files.
- Test disk-full, locked/busy, corrupted/missing database, and interrupted-write behavior where feasible.

## 4. Security and privacy

- Do not store credentials or API keys in source control.
- Use platform-appropriate secure storage for secrets if external services are added.
- Require explicit user action before sending meeting notes or personal data to a remote processor.
- Minimize sensitive content in logs and crash reports.
- Validate imported URLs and content; do not execute downloaded content.
- Use parameterized SQL and validate all imported data.
- Document backup protection and export behavior.
- Do not claim encryption at rest until key management, migration, recovery, and tests exist.

## 5. Performance

Measure before optimizing. Candidate measurements:
- cold startup time;
- application list load time at realistic record counts;
- search/filter latency;
- database query plans;
- memory use for long vacancy descriptions and meeting histories;
- QML frame responsiveness;
- import and note-processing latency;
- battery impact on mobile.

Do not move all database work to worker threads by default. Understand QSqlDatabase thread affinity and choose a clear connection ownership model.

## 6. Build and CI expectations

When implementation begins:
- use CMake presets or a documented reproducible configure command;
- keep compiler warnings enabled and address project-owned warnings;
- run formatting/static analysis consistently;
- register tests with CTest;
- add platform build jobs only when runners/toolchains are available;
- report unsupported platform jobs explicitly rather than silently skipping them;
- cache dependencies only when it improves reliability and does not hide stale builds.

No CI currently exists in this repository. The first CI workflow should be added with the first meaningful buildable application slice, not as a pretend green pipeline before the project builds.

## 7. Definition of done

A feature is done only when:
- behavior matches an accepted requirement;
- relevant tests cover success, failure, and boundary cases;
- architecture boundaries remain intact;
- errors and cancellation are handled;
- user data is not silently lost or overwritten;
- documentation and ADRs are updated when behavior or decisions change;
- actual validation results are recorded accurately.
