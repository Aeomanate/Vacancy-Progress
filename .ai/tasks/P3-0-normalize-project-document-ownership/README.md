# Normalize project documentation ownership

## Original request

> Continue

> Continue reviews and fixes. Make all ready

> Continue merging. Why didn't you use dev already?

The later request authorizes merging the approved PRs into `dev`, followed by a separate reviewed promotion PR from `dev` to `main`. The canonical branch-model decision and implementation are recorded in the P1 Harness integration task.

This continuation requests a final review of both open PRs, correction of actionable in-scope findings, and refreshed exact-head evidence before handoff. At that time it did not authorize merging; the later explicit merge authorization and staged branch-model direction are recorded below.

This continues the documentation-ownership cleanup identified during the PR #2 review. PR #2 remains a separate prerequisite; this work is stacked on its branch and does not expand its scope.

## Review finding

The full Harness integration review surfaced repeated authoritative prose across the project documentation. The largest meaningful clusters duplicate architecture flow and layer responsibilities between `QtMentoring.md` and `docs/architecture/ARCHITECTURE.md`. Other repeated phrases cover question states, C++26/Qt baseline summaries, owner-authorship rules, and standard ADR metadata.

This is a non-blocking documentation-maintenance task discovered during PR #2 review; it is not part of the Harness integration implementation.

## Severity

- [x] Substantial
- [ ] Additive
- [ ] Fixes

The work changes the canonical ownership and placement of existing project guidance, not merely its wording.

## Priority

P3 — The current instructions are usable and the integration PR passes. Normalize the documents before the architecture material grows further.

## Context and constraints

- Keep `QtMentoring.md` as the mentor playbook and project-wide engineering guidance.
- Keep `docs/architecture/ARCHITECTURE.md` as the canonical architecture explanation.
- Keep product behavior in `docs/product/PRODUCT_REQUIREMENTS.md`, conceptual entities in `docs/architecture/DOMAIN_MODEL.md`, and accepted decisions in `docs/decisions/`.
- Preserve unique mentoring, learning, quality-gate and rationale content.
- Do not change accepted product or architecture decisions as part of deduplication.
- Prefer links to canonical owners over paraphrased copies.
- Retain short summaries at entry points only when they materially help navigation or enforcement.

## Acceptance criteria

- [x] Every meaningful repeated cluster has an explicit keep, consolidate, or remove disposition.
- [x] Architecture flow and layer-responsibility details have one canonical owner.
- [x] Owner-authorship and technology-baseline rules have clear canonical owners; entry points link rather than re-explain them where possible.
- [x] Product requirements, domain model, ADRs and learning material retain their distinct purposes.
- [x] No accepted requirement or rationale is lost during consolidation.
- [x] Markdown links and repository-wide repetition checks pass after the changes.

## Ordered subtasks

- [x] Capture continuation request | Record the user's continuation and the agreed focused documentation scope.
- [x] Review PRs | Perform the requested final review of every open PR and correct actionable in-scope findings.
- [x] Repair backlog task metadata | Preserve the review-discovered request in the required original-request section.
- [x] Capture repetition review backlog | Record the top-cluster inventory findings as a separate documentation cleanup task.
- [x] Map top repetition clusters | Identify source files, canonical owners and whether each repetition is meaningful.
- [x] Preserve intentional summaries | Retain short entry-point and cross-domain statements with a clear purpose.
- [x] Consolidate architecture guidance | Make the architecture document canonical and remove redundant detailed copies from the mentor playbook.
- [x] Normalize shared policy references | Link authorship and technology-baseline rules to their canonical owners.
- [x] Validate documentation | Re-run link and repetition checks and inspect the revised reading flow.
- [ ] Archive completed task after PR merge | Move the finished record into the task archive once its PR is merged.
- [x] Create separate stacked PR | Keep documentation cleanup independent from the Harness integration PR.
- [x] Review PR #2 at its current head | Recheck changed-file ownership, task mapping, workflow lifecycle, and exact-head evidence.
- [x] Review PR #3 at its current head | Recheck every changed file, task status, canonical links, and latest validation.
- [x] Correct stale PR #3 handoff status | Remove the obsolete draft prerequisite and align task status with the actual ready PR.
- [x] Record final review dispositions | Preserve findings, risks, and evidence in the review artefact.
- [x] Revalidate the corrected ready PR | Inspect the complete new diff and confirm the full gate passes.
- [ ] Update merge handoff after staged-flow decision | Reconcile PR #3's dependency, target branch and merge authorization.

## Repetition review evidence

Detailed cluster-by-cluster dispositions and file ownership are recorded in [the documentation ownership review](artefacts/documentation-ownership-review.md).

Source: PR #2 full-validation artifact `target-repetition-report.md` (full repository; 18 Markdown files, 21 total files).

- Architecture-flow and layer-boundary clusters: QtMentoring vs architecture document; consolidate.
- Question-state terminology: product requirement vs domain model; retain because one defines behavior and the other models it.
- Owner-authorship wording: retain the mandatory boundary at agent entry points; reduce unnecessary repetitions in README/learning summaries where safe.
- C++26/Qt baseline references: retain concise summaries in README/ADR/mentor playbook when they serve different audiences; avoid duplicating detailed compatibility policy.
- ADR status metadata and short technical terms: retain; repetition is structural or too small to justify edits.
- Other top-30 clusters: inspect individually before editing; repetition output is evidence, not an automatic deletion list.

## Dependencies and PR allocation

- Depends on PR #2: [P1 - Integrate shared Harness](https://github.com/Aeomanate/Vacancy-Progress/pull/2), now merged into `dev`.
- [PR #3](https://github.com/Aeomanate/Vacancy-Progress/pull/3) contains this separate documentation implementation and now targets `dev`.
- PR #2 merged into `dev` with merge commit `edb2ead7893e396bf63f7e9ad8d36c785ae99c4c`. Its feature branch was automatically deleted; GitHub retargeted PR #3 to `dev`. Run the full gate on PR #3's current head/base, then merge it into `dev`. Stable `main` promotion is a separate PR from `dev` to `main`.


The review-preparation full gate [51615255458](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51615255458) passed on the exact review-preparation head: 23 authored commits accepted (including one uniquely repaired late task reference), 10 workflow definitions, 13 Harness checks with 0 skipped/failed, and a target inventory of 23 files / 20 Markdown files with no identical content. The target-only Markdown link check scanned 20 files and 41 local targets with 0 missing or undefined links. This gate predates the final review-report commit below; the PR Handoff links the newest exact-head gate.

## Review handoff

PR #3 remains ready for review and is stacked on PR #2. Use the newest successful synchronize run linked in the PR Handoff for current-head validation. Merge PR #2 first; then retarget PR #3 to `main` and rerun the full gate before merge.
