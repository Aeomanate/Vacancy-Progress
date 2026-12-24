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


## Final cross-PR review pass — 2026-12-24

### Scope and exact revisions

- PR #2: `main` → `P1-integrate-shared-harness`; reviewed current head with full gate [51607688801](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51607688801).
- PR #3: `P1-integrate-shared-harness` → `P3-normalize-documentation-ownership); reviewed head before this report update with full gate [51615255458](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51615255458).
- Both PRs were open, ready for review and mergeable. Neither had submitted reviews, inline review threads, or discussion comments.

### PR #2 review disposition

The complete 12-file change inventory and per-file architecture assessment are recorded in [the Harness integration review](../../P1-0-integrate-shared-harness/artefacts/integration-validation.md). Rechecked all changed files, task/commit traceability, CI caller triggers, submodule/workflow pin equality, merge-deleter permissions and PR description.

- Previous findings PRBODY-001, INDEX-001 and OWN-001 remain resolved.
- No new actionable implementation finding.
- Full gate [51607688801](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51607688801): 19 authored commits accepted; 10 workflow definitions; 13 Harness checks, 0 skipped/failed; target repetition inventory 22 files / 19 Markdown files, no identical files.
- The latest PR body now reflects verified repository settings: automatic head-branch deletion is enabled and the active MainProtect ruleset requires PRs for the default branch.

### PR #3 file-level review

| File | Placement and responsibility | Review disposition |
|---|---|---|
| `.ai/tasks/P3-0-normalize-project-document-ownership/README.md` | Correct — owns request, scope, subtasks, dependencies and task handoff | Fixed stale draft prerequisite and superseded gate reference; task history preserved |
| `.ai/tasks/P3-0-normalize-project-document-ownership/artefacts/documentation-ownership-review.md` | Correct — owns cluster dispositions, file ownership and review evidence | Added this exact-head cross-PR review record |
| `QtMentoring.md` | Correct — mentor guidance, learning agenda, alternatives and quality budgets | Architecture duplication removed; links point to canonical contracts |
| `docs/architecture/ARCHITECTURE.md` | Correct — canonical runtime, layer, dependency, persistence, async and adapter contract | No new finding |
| `README.md` | Correct — product overview and navigation | Defers mandatory reading order to INDEX |
| `docs/decisions/ADR-0001-platform-and-stack.md` | Correct — proposed decision and rationale | Remains Proposed; detailed operational C++26 policy links to its owner |
| `docs/learning/MILESTONES.md` | Correct — assignment deliverables and evidence-based exits | Duplicate authorship sentence removed without losing milestone requirements |

### Findings and correction status

| ID | Severity / confidence | Finding | Correction and validation |
|---|---|---|---|
| VP3-001 | Minor / confirmed | Task handoff claimed PR #3 must remain draft until Harness CI reaches `main`, despite the PR being ready and full validation succeeding on the stacked base. The same section pointed to an older run and commit count. | Corrected the dependency/handoff text; current exact-head validation is linked from the PR Handoff. |
| VP3-002 | Minor / confirmed | The first review-capture commit used the task prefix `Review PRs` before that exact subtask existed, so run [51615041774](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51615041774) rejected its commit mapping. | Added the unique `Review PRs` task item append-only. No commit was amended or rewritten. Run [51615255458](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51615255458) accepted all 23 authored commits; the late reference was accepted with a warning. |
| VP2-001 | Minor / confirmed | PR #2's handoff still said automatic branch deletion was disabled and main protection was unverified. | Updated PR #2's handoff from live repository metadata and the active MainProtect ruleset. No repository setting was changed. |

No actionable in-scope defect remains in either PR. The first failed review-capture run is retained as evidence; its only failing check was the missing task label, and the append-only repair is accepted by the subsequent full run.

### Verified repository settings and residual state

- `delete_branch_on_merge=true`: automatic deletion of merged PR head branches is enabled.
- Active `MainProtect` ruleset targets `~DEFAULT_BRANCH` and `refs/heads/dev`; it requires PRs, blocks branch deletion and non-fast-forward updates, allows merge commits only, and has no bypass actors. It does not require an approving review.
- No `dev` branch currently exists; its ruleset target is dormant and does not change the current `main` plus short-lived PR branch model.
- `docs/project-charter-and-learning-path` is stale: comparison with `main` reports 0 commits ahead, 1 behind and no changed files. The available GitHub connection exposes no branch-delete action, so it was not deleted.
- PR #3 remains stacked on PR #2. Merge #2 first, retarget #3 to `main`, then run the full gate again before merging #3.
- No application source, build scripts, tests, QML, SQL or CI implementation was introduced by PR #3. No target build/test commands are configured; no application build/test result is claimed.

### Exact review-preparation validation

- PR #2 full gate [51607688801](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51607688801): 19 authored commits; 10 workflow definitions; 13 Harness checks, 0 skipped/failed; target inventory 22 files / 19 Markdown, no identical files.
- PR #3 full gate [51615255458](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51615255458): 23 authored commits; 10 workflow definitions; 13 Harness checks, 0 skipped/failed; workflow self-tests 10 merge-deleter + 19 release-table + 4 development-sync scenarios passed; target inventory 23 files / 20 Markdown, no identical files; Harness inventory 103 files / 59 Markdown, no identical files.
- Target-only Markdown validation on the exact PR #3 work context: 20 Markdown files, 41 local targets, 39 external targets skipped, 0 missing, 0 undefined.
- Harness Markdown validation: 59 Markdown files, 109 local targets, 138 external targets skipped, 0 missing, 0 undefined.


## Staged integration update — 2026-12-24

The user directed the repository to use `main <- dev <- feature/*`; this supersedes the earlier trunk-based choice. The decision and exact task capture live in the P1 Harness integration task.

- Created `dev` from `main` at the then-current main head; the branches were identical at creation.
- Retargeted PR #2 to `dev`; full gate [51617208771](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51617208771) passed on its exact merge candidate. It accepted 21 authored commit subjects, validated 10 workflow definitions, ran 13 Harness checks with 0 skipped/failed, and passed the 10 merge-deleter, 19 release-table and 4 development-sync self-tests.
- Merged PR #2 into `dev` with merge commit `edb2ead7893e396bf63f7e9ad8d36c785ae99c4c`. Automatic branch deletion removed its feature branch; PR #3 was automatically retargeted to `dev`.
- PR #3's base comparison against `dev` shows seven changed files, all within the original documentation-ownership task; its P3 task README and review artefact are the only task/evidence files changed.
- Updated the PR #3 task handoff to reflect the completed dependency and new merge order. This task-record correction is committed separately and requires a new exact-head full gate before PR #3 merges.
- The active ruleset covers both `main` and `dev`, requires PRs and merge commits, and blocks deletion/non-fast-forward updates. It does not require status checks or approving reviews; manual review and successful full CI remain the migration gate.
- Next: merge PR #3 into `dev` after its exact-head full gate passes, then open a separate `dev` → `main` promotion PR with the complete change inventory.
