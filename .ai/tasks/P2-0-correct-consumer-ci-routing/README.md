# Correct consumer CI routing and task ownership link

## Original request

"Continue and make dev pr. Verifiy, fix, make ready"

## Severity

Fixes

## Priority

P2 — corrects redundant validation on the protected integration branch and repairs a stale canonical instruction reference.

## Context and constraints

- Work from `dev`; the repository uses `main <- dev <- feature/*`.
- The Harness integration contract says push validation belongs on short-lived feature branches, not protected long-lived branches after their PR merge gate.
- The current consumer CI caller ignores only `main`, so pushes to `dev` trigger redundant post-merge validation.
- The root `AGENTS.md` governance exception points to the pre-archive P1 task path. The canonical task now lives under `.ai/tasks/archive/integrate-shared-harness/`.
- Preserve the pull-request lifecycle triggers and the pinned Harness workflow SHA.
- Do not change application source, tests, build scripts, QML, SQL or product behavior.
- GitHub administration items (deleting the stale merged branch and requiring the successful Harness check in the branch ruleset) are not repository-file changes and are not part of this PR.

## Acceptance criteria

- Push-triggered consumer CI runs only on short-lived task branches matching the repository's `P<priority>-...` branch convention.
- Pull-request validation continues on opened, synchronize, reopened and ready-for-review events.
- Root `AGENTS.md` links to the archived Harness integration task.
- Harness workflow pin, permissions, concurrency and closed-PR cleanup behavior remain unchanged.
- The exact PR candidate passes full Harness validation and the changed files have no actionable review findings.

## Subtasks

- [x] Capture user request | Record this request, scope, constraints and ordered plan before implementation.
- [x] Restrict push validation | Run push checks only on short-lived task branches; exclude `main` and `dev`.
- [x] Repair archived task link | Point the governance exception to the canonical archived P1 task.
- [ ] Verify and review | Validate workflow definitions, exact PR candidate, task mapping, links and complete diff; resolve findings before marking ready.
- [x] Record PR allocation | Link the active dev PR from its owning task record.
- [x] Repair task record format | Use the canonical Harness task checklist syntax and preserve exact commit labels.

## Historical commit mappings

| Commit SHA | Original task | Subtask label | Reason |
|---|---|---|---|

## Pull-request allocation

- #8 — https://github.com/Aeomanate/Vacancy-Progress/pull/8
