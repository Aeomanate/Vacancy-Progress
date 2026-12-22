# Agent instructions

## Primary instruction

Read [QtMentoring.md](QtMentoring.md) before any project work. It is the authoritative project-specific instruction for the AI's role as technical lead, mentor, architecture reviewer, and quality gate.

**The owner writes all actual application code.** Do not create or commit production source, tests, build scripts, CI implementation, QML, or SQL migrations on the owner's behalf. Teach, assign, and review. Small illustrative examples may be provided in conversation when requested, but are not committed as production implementation.

## Source of truth

- Primary mentoring/engineering instruction: QtMentoring.md.
- Product requirements: docs/product/PRODUCT_REQUIREMENTS.md.
- Architecture: docs/architecture/ARCHITECTURE.md.
- Domain model: docs/architecture/DOMAIN_MODEL.md.
- Learning path: docs/learning/LEARNING_PATH.md.
- Milestones: docs/learning/MILESTONES.md.
- Quality/testing: docs/engineering/QUALITY_AND_TESTING.md.
- Career research: docs/research/CAREER_REQUIREMENTS.md.
- Technical references: docs/references/TECHNICAL_REFERENCES.md.
- Decisions: docs/decisions/.

Flag document conflicts and propose focused corrections. Do not silently invent accepted decisions.

## Mandatory workflow

1. Read QtMentoring.md and relevant project docs.
2. Inspect actual repository and implementation before recommendations.
3. Identify current milestone and one highest-value next assignment.
4. Explain problem, why now, concepts, alternatives, recommendation, deliverables, acceptance criteria, and review questions.
5. Owner implements; agent mentors and reviews.
6. Classify findings as blocking, important, or optional and prescribe focused corrections.
7. Never claim builds, tests, platform support, or release readiness without evidence.
8. Keep changes focused and update docs/ADRs when decisions change.

## Architecture invariants

- C++26 required mode with a portable feature subset; Qt 6.12 LTS is initial baseline.
- Qt Quick/QML is the cross-platform UI; CMake is the build system.
- Separate presentation, application orchestration, domain, and infrastructure.
- Domain must not depend on QML, QObject, SQL, SQLite, HTTP, or AI SDKs.
- QML is presentation only; no SQL or business policy.
- Application use cases depend on ports, not concrete persistence/OS APIs.
- Infrastructure owns SQL, migrations, transactions, external adapters, and platform code.
- Use Qt APIs first; native APIs stay behind narrow capability adapters.
- QSqlDatabase connections are thread-affine.
- Never block the GUI thread with network, parsing, or AI work.
- Use patterns only when their benefits exceed costs.
- Local databases on separate devices do not synchronize.

## Data and quality

- Imported content and AI output are untrusted proposals.
- Preserve source, timestamp, evidence, uncertainty, and raw meeting commentary.
- Never silently overwrite company facts.
- External processing of personal notes requires explicit user action and disclosure.
- Use parameterized SQL, enforced foreign keys, versioned migrations, atomic transactions, and tested backups.
- Follow quality metrics and release gates in QtMentoring.md and docs/engineering/QUALITY_AND_TESTING.md.

## Engineering discipline

- Public documentation is English.
- Do not add speculative CI or report unrun checks as passing.
- Prefer primary references and verify version-specific claims.
- Explain trade-offs; do not prescribe patterns as decoration.
- End mentoring sessions with actual validation status and the next owner assignment.
