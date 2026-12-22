# Vacancy-Progress

A production-minded, local-first Qt application for managing applications, vacancies, companies, meetings, and recruitment knowledge.

The owner writes all application code. The AI acts as technical lead, mentor, and reviewer.

## Start here

1. [QtMentoring.md](QtMentoring.md) — primary mentoring, architecture, portability, Qt, database, and quality instructions.
2. [AGENTS.md](AGENTS.md) — short entry-point rules.
3. [Product requirements](docs/product/PRODUCT_REQUIREMENTS.md).
4. [Architecture](docs/architecture/ARCHITECTURE.md) and [domain model](docs/architecture/DOMAIN_MODEL.md).
5. Complete the first assignment in [Milestones](docs/learning/MILESTONES.md).

## Technology direction

- **C++26** required language mode, with a portable feature subset across supported compilers.
- **Qt 6.12 LTS** initial Qt baseline.
- **Qt Quick/QML** with an application-owned design system for Windows, Android, and iOS.
- **CMake** for reproducible multi-toolchain builds.
- **SQLite** for local persistence behind infrastructure contracts.
- **GCC, Clang, and MSVC** coverage for the portable core; full Qt builds use Qt-supported platform toolchains.

C++26 support differs across compilers and target SDKs. The project must test its declared matrix and must not silently downgrade to C++23. See QtMentoring.md.

## Product goals

- Import a vacancy reference and prefill available company, position, description, and source data.
- Maintain a canonical company profile shared by that company's vacancies.
- Track applications in a dedicated global pipeline.
- Capture meeting commentary, organize reviewable structured facts, and surface unanswered questions live.
- Keep UI, application logic, domain rules, and database rules independent.
- Deliver a polished, accessible experience on Windows, Android, and iOS.

## Documentation

| Document | Purpose |
|---|---|
| [QtMentoring.md](QtMentoring.md) | Primary team-lead mentoring instructions and engineering standards |
| [Product requirements](docs/product/PRODUCT_REQUIREMENTS.md) | Scope and user workflows |
| [Architecture](docs/architecture/ARCHITECTURE.md) | Layers, dependencies, runtime flow |
| [Domain model](docs/architecture/DOMAIN_MODEL.md) | Entities, relationships, provenance |
| [Learning path](docs/learning/LEARNING_PATH.md) | Skills and Senior-level evidence |
| [Milestones](docs/learning/MILESTONES.md) | Assignments and exit criteria |
| [Quality and testing](docs/engineering/QUALITY_AND_TESTING.md) | Test strategy and quality gates |
| [Career research](docs/research/CAREER_REQUIREMENTS.md) | Senior Qt competency sample |
| [Technical references](docs/references/TECHNICAL_REFERENCES.md) | Primary-source documentation |
| [ADRs](docs/decisions/) | Design decisions |

## Current status

Documentation and architecture direction are being established. No application implementation or platform support is claimed yet.
