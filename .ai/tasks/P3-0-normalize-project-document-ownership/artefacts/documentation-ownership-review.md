# Documentation ownership review

## Scope and evidence

- Base: PR #2 head; this work is a separate stacked change.
- Initial inventory: 22 target files, 19 Markdown files.
- Source: the exact PR #2 ready-gate artifact target-repetition-report.md.
- Repetition report: 30 maximal phrase clusters and 8 repeated-sentence rows reviewed; identical file contents: none.
- Review method: map each cluster to canonical owner, distinguish actual duplicated authority from intentional summaries/learning material, then change owners before dependents.

## Cluster dispositions

| Cluster / files | Decision | Reason and action |
|---|---|---|
| Runtime flow and read/write flow (QtMentoring.md, ARCHITECTURE.md) | Consolidate | Architecture document owns runtime flow and layer contracts; mentor playbook links to it. |
| Presentation/application/domain/infrastructure responsibilities (QtMentoring.md, ARCHITECTURE.md) | Consolidate | Detailed layer responsibilities remain only in architecture document. |
| Composition root, service locator and dependency direction (QtMentoring.md, ARCHITECTURE.md) | Consolidate | Architecture document owns the dependency rule and composition root. Mentor playbook now asks the owner to justify boundaries rather than restating them. |
| SQL schema, transactions and connection/thread rules (QtMentoring.md, ARCHITECTURE.md) | Consolidate | Architecture owns implementation contract; quality document owns SQLite verification; mentor playbook owns learning agenda and alternatives. |
| Platform/native adapter rules (QtMentoring.md, ARCHITECTURE.md) | Consolidate | Architecture owns implementation boundary; mentor playbook retains decision alternatives and evidence expected before adding an adapter. |
| QML registration/model integration (QtMentoring.md, ARCHITECTURE.md) | Keep intentionally | Architecture defines the design contract; mentor playbook presents the Qt knowledge the owner must explain. The playbook now identifies itself as a learning checklist. |
| C++26 mode, compiler support, feature probes and no-downgrade rule (README.md, QtMentoring.md, ADR-0001, technical references) | Consolidate detailed policy; keep summaries | QtMentoring owns the operational policy; ADR-0001 links to it. README retains a concise project overview; references retain primary-source links. |
| Qt 6.12 LTS baseline (README.md, QtMentoring.md, ADR-0001) | Keep intentionally | README is a short project summary, ADR records the proposed decision/rationale, mentor playbook owns upgrade guidance. |
| Owner authorship (INDEX.md, AGENTS.md, README.md, QtMentoring.md, MILESTONES.md) | Consolidate selectively | Keep the boundary in mandatory entry points and the full rule in QtMentoring; README keeps a one-line overview; remove the redundant milestone statement. |
| Question lifecycle states (PRODUCT_REQUIREMENTS.md, DOMAIN_MODEL.md) | Keep intentionally | Product requirements define observable behavior; domain model defines conceptual state representation. |
| Unit of Work / transaction port (QtMentoring.md, LEARNING_PATH.md) | Keep intentionally | One is a pattern decision table; the other defines a learning exercise and proof. |
| ADR status metadata (ADR-0001, ADR-0002) | Keep intentionally | Standard structured decision metadata, not duplicated policy. |
| Long vacancy descriptions and meeting notes (QtMentoring.md, review artefact) | Keep intentionally | UI readability and benchmark dataset contexts are distinct. |
| Repeated CI evidence inside integration validation artefact | Keep intentionally | Separate runs and historical repair evidence must remain traceable; this is an audit record, not a current policy source. |
| Remaining short technical/API phrase clusters | Keep | Terms, API names, and concise constraints are not meaningful duplicated explanations. |

## File-level ownership changes

| File | Canonical responsibility after review |
|---|---|
| docs/architecture/ARCHITECTURE.md | Runtime flow, layer responsibilities, dependencies, composition root, QML integration, persistence, async work, platform/external adapters |
| QtMentoring.md | Mentor role, owner-authorship contract, learning agenda, alternatives, UI/quality budgets, review protocol |
| docs/decisions/ADR-0001-platform-and-stack.md | Proposed stack decision, rationale, consequences and revisit conditions; detailed compiler policy is linked |
| docs/learning/MILESTONES.md | Assignment deliverables and evidence-based exits, not a duplicate authorship policy |
| README.md | Product overview and links to canonical instructions; mandatory reading order remains in INDEX.md |
| docs/product/PRODUCT_REQUIREMENTS.md | User-visible product behavior |
| docs/architecture/DOMAIN_MODEL.md | Conceptual entities, relationships and states |
| docs/engineering/QUALITY_AND_TESTING.md | Evidence-producing test strategy and SQLite checks |

## Preservation checks

- No product requirement, domain state, architecture boundary, technology choice, or ADR status was changed.
- ADR-0001 remains Proposed; no decision was silently accepted.
- README keeps its concise technology overview.
- Entry points retain the non-negotiable owner-authorship boundary.
- Question states and learning/pattern examples remain in their distinct behavioral and educational contexts.
- No application code, tests, build scripts, QML, SQL or CI implementation was changed.

## Implementation revision

- PR base: P1-integrate-shared-harness at 4573f36d8747779748a1df19e38dc89d3e18200c.
- Draft implementation head before this evidence update: 34799a3d2575d0f2e2985c0fe69c433f6fd833d1.
- Changed files: QtMentoring.md, docs/architecture/ARCHITECTURE.md, README.md, docs/decisions/ADR-0001-platform-and-stack.md, docs/learning/MILESTONES.md, and this task's README/artefact.
- No product requirement, accepted decision, application source, test, build script, QML, SQL, or CI file was changed.

## Exact-head draft validation

- PR head: dbed24af4fcaac42934ea5db702b39a5aff09139.
- Tested target merge candidate: 6b9d4bb9a283dc78d148da6afce447eef7b82ade.
- Run: [51610906079](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51610906079) — successful draft fast gate.
- Harness workflow and submodule pin match at 435edc8a064b09ab10b68047cf271f98327246ee.
- Commit validation: 17 authored commits accepted, no unresolved task mappings.
- Workflow validation: 10 definitions passed; Harness baseline adapter: 13 executed, 0 skipped, 0 failed.
- Full target repetition inventory was skipped by draft policy; changed-file repetition review passed.
- Work-context package generation, evidence preservation, target isolation and optional target checks passed. No target build/test commands are configured.

## Local documentation validation on the exact work-context package

- Markdown link check: 79 Markdown files, 150 local targets, 175 external targets skipped, 0 missing, 0 undefined.
- Target-only repetition inventory: 23 files, 20 Markdown files; no identical file contents. The top 30 clusters were reviewed; remaining matches are intentional summaries, distinct learning/behavior contexts, or historical audit evidence.
- The local repetition scan excluded the Harness submodule and scanned the extracted exact work-context filesystem because the ZIP does not contain a Git checkout.
- PR body checker: passed (Problem/Impact sections, section order, severity table and list nesting).
- Full target repetition inventory and all non-draft PR checks passed on the ready-for-review transition; see final evidence below.

## Full ready-gate validation

- Run: [51611425136](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51611425136) — successful full gate.
- PR head: 042b6c4c6860d95525639ac96f479ca5e7ee470b.
- Tested target merge candidate: 698ae680b115f55d61c441c02818c03f1a2ab59d.
- Commit validation: 19 authored commits accepted; no unresolved task mappings.
- Workflow validation: 10 definitions passed; workflow self-tests passed (10 merge-deleter, 19 development-release-table, 4 development-sync scenarios).
- Harness full adapter: 13 executed, 0 skipped, 0 failed.
- Full target repetition inventory: 23 files, 20 Markdown files; no identical file contents. The top 30 clusters and all five repeated-sentence entries were reviewed; remaining overlaps are intentional summaries, distinct behavior/learning contexts, or historical audit evidence.
- Exact work-context Markdown link check: 79 Markdown files, 150 local targets, 175 external targets skipped, 0 missing, 0 undefined references.
- Work-context generation, evidence preservation, workspace cleanup, target isolation and optional target checks passed.
- Target build/test commands remain unconfigured; no application build or test result is claimed.
