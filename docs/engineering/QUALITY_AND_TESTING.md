# Quality, testing, and delivery

Detailed quality gates and provisional numeric budgets live in [QtMentoring.md](../../QtMentoring.md). This document defines the evidence-producing test strategy.

## 1. Testing pyramid

### Domain
Portable C++26 tests; no database, network, QML engine, or real AI. Cover invariants, value objects, lifecycle transitions, provenance, and question states.

### Application
Use cases with in-memory port fakes. Cover validation, error mapping, duplicate resolution, proposal review, and atomic-operation contracts.

### Infrastructure
Temporary SQLite databases; migration from every supported version; foreign-key enforcement; uniqueness/check constraints; rollback after injected failure; repository mapping/query plans; backup/restore. HTTP tests use controlled fixtures, not live websites.

### UI
QML component tests, critical interactions, model notifications, keyboard/pointer/touch/accessibility, pipeline and meeting checklist smoke tests.

### Platform
Windows build/runtime; Android build plus emulator/device; iOS build plus simulator/device; storage, lifecycle, permissions, keyboard, signing, packaging.

## 2. Reliability rules

- Report success only after commit.
- Never swallow persistence, migration, or network errors.
- Multi-record writes roll back on failure.
- Never hold a DB transaction during network/AI work.
- Treat cancellation as a normal result.
- Ensure background work cannot outlive referenced objects.
- Deliver UI updates on the correct Qt thread.
- Keep migrations deterministic and tested.

## 3. SQLite checks

Enable/verify foreign keys on every connection. Index based on real query patterns. Use parameterized SQL. Test driver error behavior. Evaluate WAL versus rollback journal with backup/mobile implications. Test backup/restore and integrity. Test locked/busy, missing/corrupted DB, interrupted writes, and disk-full behavior where feasible.

## 4. Security and privacy

Never commit credentials. Use platform secure storage for secrets if needed. Require explicit action before sending meeting notes/personal data to remote processing. Minimize sensitive logs/crash reports. Validate imported URLs/content; never execute downloaded content. Document backup protection/export. Do not claim encryption at rest without key management, recovery, and tests.

## 5. Performance

Measure startup/DB open, list/filter/search, query plans, long-text memory, QML responsiveness, import/note latency, and mobile battery. Use the deterministic dataset/reference-device protocol in QtMentoring.md. Do not move every DB operation to a worker thread by default.

## 6. Build and CI

Use CMake presets/reproducible commands; required C++26 mode with no silent downgrade; GCC/Clang/MSVC core matrix; Qt builds only on Qt-supported toolchains; warnings as errors where practical; clang-tidy and qmllint; CTest; deterministic tests. Add platform jobs only when runners/toolchains exist. No placeholder green pipeline before a buildable slice exists.

## 7. Definition of done

Behavior matches accepted requirements; tests cover success/failure/boundaries; architecture boundaries hold; errors/cancellation handled; user data not silently lost; docs/ADRs updated; validation accurately reported.
