# Vacancy-Progress

A learning-first, local-first Qt application for tracking job applications and the companies behind them.

The product is also a structured learning project: the owner implements the work, while the AI acts as a technical mentor, reviewer, and guide toward Senior-level C++/Qt engineering skills.

## Product goals

- Import a vacancy from a reference URL and prefill company, position, description, and source references when the source makes that information available.
- Maintain one reusable company profile connected to all vacancies and applications for that company.
- Keep a dedicated overall application pipeline, separate from the company and vacancy catalogues.
- Capture meeting commentary, organize it into structured company/vacancy information, preserve special notes and uncertainty, and show unanswered questions during a meeting.
- Run on Windows, Android, and iOS with a UI that is independent of domain and persistence logic.
- Keep application orchestration, domain rules, persistence rules, and database transactions in separate layers.

## Start here

1. Read [AGENTS.md](AGENTS.md) for the project-specific coaching and engineering rules.
2. Read [Product requirements](docs/product/PRODUCT_REQUIREMENTS.md).
3. Read [Architecture](docs/architecture/ARCHITECTURE.md) and [Domain model](docs/architecture/DOMAIN_MODEL.md).
4. Start with [Milestone 1](docs/learning/MILESTONES.md); do not begin implementation before completing the first design assignment.
5. Use [Learning path](docs/learning/LEARNING_PATH.md) as the study sequence.

## Proposed technical direction

- C++20 and Qt 6.
- Qt Quick/QML for the cross-platform interface.
- CMake for builds.
- SQLite for local persistence, accessed through a persistence adapter.
- Automated tests at domain, application, infrastructure, and UI boundaries.

These are initial project decisions/proposals, not proof that every target platform has already been built or tested. Exact Qt, compiler, CMake, Android SDK/NDK, and Xcode versions must be recorded when implementation starts.

## Documentation map

| Document | Purpose |
|---|---|
| [Product requirements](docs/product/PRODUCT_REQUIREMENTS.md) | Scope, user workflows, functional and non-functional requirements |
| [Architecture](docs/architecture/ARCHITECTURE.md) | Layers, dependency rules, runtime flows |
| [Domain model](docs/architecture/DOMAIN_MODEL.md) | Entities, relationships, lifecycle, provenance |
| [Learning path](docs/learning/LEARNING_PATH.md) | Skills and Senior-level competency mapping |
| [Milestones](docs/learning/MILESTONES.md) | Assignments, deliverables, exit criteria |
| [Quality and testing](docs/engineering/QUALITY_AND_TESTING.md) | Testing, reliability, security, release expectations |
| [Career requirements](docs/research/CAREER_REQUIREMENTS.md) | Dated sample of Senior Qt role requirements |
| [Technical references](docs/references/TECHNICAL_REFERENCES.md) | Primary-source documentation |
| [ADR index](docs/decisions/) | Accepted technical decisions and rationale |

## Current status

The repository currently establishes the product and learning specification. Implementation has not started. The first task is the system-design assignment in [Milestone 1](docs/learning/MILESTONES.md).
