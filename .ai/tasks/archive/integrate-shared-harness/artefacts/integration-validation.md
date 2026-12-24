# Harness integration review and validation

## Scope

- PR: [#2](https://github.com/Aeomanate/Vacancy-Progress/pull/2)
- PR #2 branch: `P1-integrate-shared-harness` → `dev`; later promoted through PR #5 and synchronized by PR #6
- Implementation reviewed at: `21fd023005024e029e82e4493e281f3b0aa10983`
- Base: `fdbc0f70e439cf366528df8edf4d39c824f8a0bb`
- Harness release: `1.14.0`
- Implementation files: 11; a separate backlog-only follow-up record was added afterward.

The complete Harness reading set, target instruction order, all target-owned project documents, active task record, PR body, complete PR diff, CI evidence and relevant reusable integration guidance were inspected.

## File-level review

| File | Responsibility and placement | Review |
|---|---|---|
| `.ai/README.md` | Target AI-operations ownership map | Correct placement; links to Harness rather than copying shared policy |
| `.ai/tasks/archive/integrate-shared-harness/README.md` | Original request, scope, acceptance, subtask and PR traceability | Correct task owner; all authored commits resolve to exact task/subtask labels |
| `.ai/tasks/archive/integrate-shared-harness/artefacts/integration-validation.md` | Review and verification evidence | Correct task artefact owner |
| `.ai/tasks/archive/normalize-project-document-ownership/README.md` | Out-of-scope documentation cleanup backlog | Correct as a task-only follow-up; no implementation bundled |
| `.ai/tasks/README.md` | Target task navigation and conventions | Correct; delegates shared lifecycle to the pinned Harness workflow |
| `.github/workflows/ci.yml` | Thin reusable CI caller | Correct; exact Harness workflow pin matches the submodule; no post-merge trigger |
| `.github/workflows/merge-deleter.yml` | Closed-PR branch cleanup caller | Correctly separate from CI; protects `main` |
| `.gitmodules` | Canonical submodule URL/path | Correct |
| `.harness` | Direct submodule gitlink | Correct; pinned to stable Harness 1.14.0 |
| `AGENTS.md` | Target entry point and sole governance exception | Correct; delegates project policy to `QtMentoring.md` |
| `INDEX.md` | Target mandatory reading order | Correct after correction; delegates exact shared reading order to Harness |
| `QtMentoring.md` | Project mentoring, architecture and owner-authorship contract | Correct; links to the canonical exception in `AGENTS.md` |

## Findings and disposition

| ID | Severity | Finding | Disposition |
|---|---|---|---|
| PRBODY-001 | Major | Original-task severity table did not match the Harness checker contract: header and severity labels were not canonical | Fixed; corrected header and bold severity rows; local checker passes |
| INDEX-001 | Minor | Target index paraphrased only part of the shared reading sequence, creating a competing/incomplete summary | Fixed; it now delegates the exact sequence to `.harness/INDEX.md` |
| OWN-001 | Minor | Governance exception was repeated in both `AGENTS.md` and `QtMentoring.md` | Fixed; `AGENTS.md` is canonical and `QtMentoring.md` links to it |

No actionable in-scope finding remains. No application implementation was added.

## Full repetition review

The full target inventory scanned 21 files (18 Markdown) and found no identical file contents. The top 30 phrase clusters and all five repeated-sentence entries were inspected.

| Cluster group | Disposition |
|---|---|
| Architecture flow, read/write flow, application-layer boundaries, composition root, infrastructure boundaries and service-locator guidance (`QtMentoring.md` vs `docs/architecture/ARCHITECTURE.md`) | Meaningful duplication; recorded for a separate documentation-ownership task. Do not expand this integration PR. |
| Question lifecycle states (`PRODUCT_REQUIREMENTS.md` vs `DOMAIN_MODEL.md`) | Keep; one specifies user-visible behavior, the other the conceptual model. |
| Owner-authorship statements across entry points and milestones | Keep the non-negotiable boundary in entry points; reduce unnecessary explanatory copies in the separate cleanup task. |
| C++26/Qt baseline and feature-support summaries across README, ADR, mentor playbook and references | Keep concise audience-specific summaries; the cleanup task will establish canonical detailed owners and links. |
| ADR status metadata | Keep; repeated structured metadata is intentional. |
| Unit-of-work/transaction-port term in mentor guidance and learning exercise | Keep; concept guidance and learning exercise have distinct purposes. |
| Short technical terms, API names and isolated 4–6-word overlaps | Keep; not actionable duplication. |
| Repeated phrase within the mentor playbook about long vacancy descriptions and meeting notes | Review in the documentation cleanup task; no behavior or requirement change in this PR. |

The out-of-scope follow-up is recorded in `.ai/tasks/P3-0-normalize-project-document-ownership/README.md`. No duplicate content was deleted as an automatic response to the profiler.

## Draft validation before the ready transition

- Run: [51606199848](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51606199848) — successful draft fast gate.
- Evidence artifact: `harness-evidence-a401700562441048b32e53f3ff764cf5140173ad` (artifact ID `17775384410`).
- Target PR head: `21fd023005024e029e82e4493e281f3b0aa10983`; tested merge candidate: `a401700562441048b32e53f3ff764cf5140173ad`.
- Harness workflow SHA and submodule pin: `435edc8a064b09ab10b68047cf271f98327246ee` (exact match).
- Work-context manifest: 124 files; target, Harness workflow and pinned gitlink revisions agree.
- Commit validation: 10 authored commits checked, 10 accepted; no unresolved task mappings.
- Workflow validation: 10 definitions passed; workflow self-tests passed (10 merge-deleter, 19 release-table and 4 development-sync scenarios).
- Harness fast adapter: 13 executed, 0 skipped, 0 failed.
- Full target repetition inventory was skipped while draft.

## Full ready-gate validation

- Run: [51606655251](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51606655251) — successful after the ready-for-review transition.
- Evidence artifact: `harness-evidence-97d28e9a9206035f1cd1abe64fb8f88022c8f5ae` (artifact ID `17775762937`).
- Target PR head: `c8f90e39af6a443d087f716a57976ebb374c0a03`; tested merge candidate: `97d28e9a9206035f1cd1abe64fb8f88022c8f5ae`.
- Harness workflow SHA and submodule pin: `435edc8a064b09ab10b68047cf271f98327246ee` (exact match).
- Commit validation: 12 authored commits checked, 12 accepted; no unresolved task mappings.
- Workflow validation: 10 definitions passed; 10 + 19 + 4 workflow self-tests passed.
- Harness full adapter: 13 executed, 0 skipped, 0 failed.
- Full target repetition inventory: 21 files, 18 Markdown files; no identical files; top 30 clusters and five repeated sentences reviewed.
- Work-context build and target isolation checks passed.
- Target build/test checks: none configured; the repository has no application source, build system or test suite yet.

## Additional local validation

- PR body: `check_pr_body.sh` passed with the corrected severity table.
- Markdown links on the exact tested work-context target: 77 files, 145 local targets, 170 external targets skipped, 0 missing, 0 undefined references.
- The backlog-only task record contains no new local links; the next full PR run validates its inclusion.

## Owner-side settings and remaining handoff

- Repository metadata confirms automatic head-branch deletion is enabled.
- The active `MainProtect` ruleset covers `main` and `dev`, requires PRs, blocks deletion and non-fast-forward updates, allows merge commits only, and has no bypass actors.
- The ruleset does not require status checks or approving reviews. Successful full CI and the user's explicit merge authorization were used as the manual gate.
- PR #2 is merged into `dev`; PR #5 promoted the reviewed baseline to `main`; PR #6 synchronized `main` back into `dev`.

## Final full-gate revalidation after backlog task repair

- Run: [51607426744](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51607426744) — successful on the updated ready PR.
- Evidence artifact: `harness-evidence-0886bea2f27b373cafab2eb3b69be515f3e31b4a` (artifact ID `17775563997`).
- PR head: `2ae6ccb17cf799ed5305c8568118ef913547ed0d`; tested target merge candidate: `0886bea2f27b373cafab2eb3b69be515f3e31b4a`.
- Commit validation: 17 authored commits accepted. The original backlog-capture commit was repaired through an exact append-only task/subtask entry; the checker accepted it with a warning and no history rewrite.
- Harness workflow validation: 10 definitions passed; workflow self-tests passed (10 merge-deleter, 19 release-table and 4 development-sync scenarios).
- Harness full adapter: 13 executed, 0 skipped, 0 failed.
- Full target repetition inventory: 22 files, 19 Markdown files; no identical files. The top 30 clusters and five repeated-sentence entries were reviewed and dispositions recorded above.
- Full Harness repetition inventory: 103 files, 59 Markdown files; no identical files.
- Work-context generation, evidence preservation, evidence-workspace cleanup and target isolation passed.
- Exact-head Markdown link check: 78 files, 146 local targets, 170 external targets skipped, 0 missing, 0 undefined references.
- Exact PR body check passed. No application build/test result is claimed because no application build or test suite exists.


## Final staged integration and promotion evidence — 2026-12-24

The consumer selected `main <- dev <- feature/*`, replacing the original trunk-based choice. PR #2 targeted `dev` and merged successfully; PR #3 was automatically retargeted to `dev` after PR #2's feature branch was deleted and also merged successfully. PR #4 archived the P3 documentation task. PR #5 promoted the reviewed `dev` state to `main`; PR #6 synchronized the promotion merge back into `dev`. Exact successful full gates: [51617208771](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51617208771), [51617813234](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51617813234), [51618297542](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51618297542), [51618572921](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51618572921), [51618877190](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51618877190). Both long-lived branches are protected by `MainProtect`; automatic head-branch deletion is enabled. The ruleset does not require status checks or approving reviews, so those remain manual owner policy gaps. The stale branch `docs/project-charter-and-learning-path` is still a separate cleanup item; the available GitHub connector does not expose branch deletion.
