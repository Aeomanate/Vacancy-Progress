# Vacancy Progress — repository index

This file owns the target repository's mandatory reading order. Harness owns shared operating policy and reusable procedures; this index composes them with the project's domain instructions.

## Mandatory reading order

1. [Harness repository index](.harness/INDEX.md) — load the complete shared instruction set in its listed order: Harness overview/instructions, every shared standard, every shared workflow, then the active task. Do not skip shared files based on perceived relevance.
2. [Agent entry point](AGENTS.md) — target-specific authority and authorship boundary.
3. [Qt mentoring playbook](QtMentoring.md) — project mission, technology choices, architecture, quality gates and mentor/owner responsibilities.
4. [Product requirements](docs/product/PRODUCT_REQUIREMENTS.md).
5. [Architecture](docs/architecture/ARCHITECTURE.md) and [domain model](docs/architecture/DOMAIN_MODEL.md).
6. [Engineering quality and testing](docs/engineering/QUALITY_AND_TESTING.md).
7. [Learning path](docs/learning/LEARNING_PATH.md) and [milestones](docs/learning/MILESTONES.md).
8. [Technical references](docs/references/TECHNICAL_REFERENCES.md), [career requirements](docs/research/CAREER_REQUIREMENTS.md), and relevant [architecture decisions](docs/decisions/).
9. The active task record in `.ai/tasks/` and only the artefacts needed to establish its state.

The Harness reading order is mandatory and complete. Project instructions add domain constraints; they do not replace or weaken shared Harness standards/workflows. Resolve conflicts using the authority rules in `.harness/tools/harness/integration/README.md`.

## Ownership map

| Location | Canonical responsibility |
|---|---|
| `.harness/` | Pinned shared standards, workflows, utilities and reusable CI |
| `AGENTS.md` | Short target entry point and non-negotiable authorship boundary |
| `QtMentoring.md` | Project-specific mentoring and engineering policy |
| `docs/product/`, `docs/architecture/`, `docs/decisions/` | Product facts, architecture and accepted decisions |
| `docs/engineering/` | Project quality and testing requirements |
| `docs/learning/`, `docs/research/`, `docs/references/` | Learning roadmap and supporting research |
| `.ai/tasks/` | User-requested work scope, progress, dependencies and evidence |
| `.github/workflows/` | Thin callers for Harness reusable CI and branch cleanup |

## Work boundaries

- The owner writes all production application code. The assistant leads, teaches, specifies and reviews.
- The only CI implementation authorized by the Harness integration task is the reusable Harness caller and its separate closed-PR cleanup caller. This does not authorize product build/test scripts or application implementation.
- Do not add a target-specific CI overlay until the repository has actual project checks to run. Harness baseline validation remains active without one.
- Keep project-specific recurring procedures in `.ai/workflows/` only when they exist; shared procedures remain in the Harness submodule.
- Keep one canonical owner for each rule or fact. Link rather than copy shared policy.
