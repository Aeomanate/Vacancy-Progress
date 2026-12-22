# Milestones and assignments

Milestones are gated by demonstrated outcomes, not calendar dates. The owner implements the assignments; the agent coaches and reviews unless implementation is explicitly requested.

## M0 — Project framing

Status: documentation baseline established.

Exit criteria:
- product goals and non-goals are understood;
- proposed architecture and technology choices are reviewed by the owner;
- open domain questions are recorded;
- the owner agrees on the first implementation target.

## M1 — System design and Qt orientation

### Assignment 1: Architecture proposal

Deliver:
1. A component/dependency diagram.
2. An initial ER diagram.
3. Domain entity list with responsibilities and invariants.
4. A description of how use cases reach persistence without knowing SQLite.
5. A description of how QML reaches application behavior without containing business rules.
6. A short list of unresolved design questions and explicit assumptions.

Constraints:
- C++20, Qt 6, Qt Quick/QML, CMake, SQLite are the proposed baseline.
- No implementation code is required.
- Keep the domain independent of Qt UI and SQL.
- Do not add synchronization or a backend to the initial design.

Review questions:
- Can SQLite be replaced without rewriting domain behavior?
- Can the presentation be replaced without rewriting domain behavior?
- Can a use case be tested without a database?
- What owns each QObject and for how long?
- What is the transaction boundary for creating an application and related records?
- How do facts preserve source and time?
- How do you represent conflicting company information?
- How does one vacancy relate to multiple applications?

### Assignment 2: Qt Quick/C++ experiment

Build a small disposable or in-repository prototype:
- one window with a company list and selected-company details;
- C++ presentation model exposed to QML;
- fake in-memory data only;
- create/select/update behavior;
- no SQL and no domain logic in QML.

Explain:
- QObject ownership;
- signals/slots and property notification;
- QAbstractListModel roles and model updates;
- what belongs in QML versus C++.

Exit criteria:
- the UI works;
- model changes update the view correctly;
- object lifetimes are explicit;
- presentation can be tested/replaced without changing domain rules.

## M2 — Domain and application layer

Assignments:
- refine Company, Vacancy, Application, Meeting, Question, FactObservation, and proposal concepts;
- define value objects and invariants;
- implement use cases against in-memory ports;
- define application status transitions;
- test behavior without Qt UI and without SQLite.

Exit criteria:
- domain tests run independently;
- invalid transitions and invalid relationships are rejected;
- application use cases depend on abstractions, not concrete infrastructure.

## M3 — SQLite persistence

Assignments:
- design and review the first relational schema;
- add versioned migrations;
- implement repositories;
- enable and test foreign-key enforcement;
- implement atomic use cases;
- test rollback, uniqueness, referential integrity, and migration paths;
- evaluate journal mode and backup behavior.

Exit criteria:
- all core workflows persist;
- tests create fresh databases and migrate them;
- failed multi-step writes leave no partial records;
- backup and restore are demonstrated.

## M4 — Application pipeline and meeting workflow

Assignments:
- global application list with filters and sorting;
- status history and next-action tracking;
- question templates and meeting-specific checklist;
- raw notes plus manually created structured facts;
- company and vacancy history views.

Exit criteria:
- company/vacancy/application separation is visible in both model and UI;
- meeting mode surfaces unanswered and follow-up questions;
- history and provenance can be inspected.

## M5 — Vacancy import

Assignments:
- define source adapter contract;
- implement one public source adapter;
- parse structured metadata and source-specific fields;
- add duplicate/ambiguous match handling;
- implement timeout, cancellation, partial result, and manual fallback;
- add deterministic adapter tests.

Exit criteria:
- importing a supported vacancy proposes reviewable data;
- unsupported or unavailable sources do not break the workflow;
- user confirmation is required before persistence.

## M6 — AI-assisted meeting processing

Assignments:
- define provider-independent note-processing port;
- implement a deterministic fake processor first;
- design a structured proposal format;
- handle uncertainty, contradictions, and unclassified notes;
- add user review/accept/reject/defer flow;
- integrate a real provider only after consent and privacy behavior are explicit.

Exit criteria:
- AI cannot write directly to repositories;
- original commentary is retained;
- every accepted fact can be traced to evidence;
- conflicting facts require review.

## M7 — Cross-platform delivery

Assignments:
- maintain a platform support/build matrix;
- build Windows first;
- establish Android build and device/emulator validation;
- establish iOS build and device/simulator validation;
- test keyboard, lifecycle, file paths, permissions, layout and accessibility;
- package and document releases.

Exit criteria:
- core workflows run on all three target platforms;
- platform-specific failures are documented and fixed;
- deployment artifacts can be reproduced.

## M8 — Production quality and Senior review

Assignments:
- CI build/test matrix;
- static analysis and sanitizer runs where supported;
- profiling report with at least one measured improvement;
- logging and diagnostics review;
- backup/restore and failure-mode review;
- architecture presentation and ADR review;
- final code review and release checklist.

Exit criteria:
- quality checks are reproducible;
- no critical data-loss or security issue is known;
- design trade-offs can be explained and defended;
- documentation matches the implementation.

## Current next step

Complete **M1 Assignment 1: Architecture proposal**. Do not start the production schema or full UI until the design review has resolved the major relationship and dependency questions.
