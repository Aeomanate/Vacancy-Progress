# Retire integrated project-charter branch

## Original request

"Ok. Continue obvious work. Add PR to the harness about redundant branches removal: you just make the merge and the branch auto-removes."


## Severity

Fixes

## Priority

P4 — Repository housekeeping; the documentation work is already integrated into `dev`.

## Context and constraints

- The source branch `docs/project-charter-and-learning-path` points to historical commit `22fc3d49b3416a8e3d3229fc3310f6c9c9cd91b9`.
- A current comparison against `dev` reports 0 commits ahead and 57 behind; the source head is already an ancestor of `dev`.
- The source branch has no open PR references, is not protected, and the repository has delete-after-merge enabled.
- Do not merge any cleanup content into `main` or `dev`; use a disposable sink branch and close its final PR unmerged.
- No application source, tests, build files, QML or product behavior may change.
- This short-lived task record exists only to map the pre-Harness historical source commit for the disposable cleanup PR. The durable request and cleanup evidence are owned by Harness task `Merge redundant branches through disposable cleanup PRs` in PR #111; this temporary mapping record will be discarded with the sink.

## Acceptance criteria

- The historical source commit has an exact SHA mapping to this cleanup task.
- A PR from the source branch to a disposable sink is validated and merged.
- GitHub automatically removes the source branch after that merge.
- The sink is removed by the existing close-event merge-deleter without merging its contents into a retained branch.
- `main` and `dev` heads remain unchanged.

## Subtasks

- [ ] Capture user request | Record the request, scope and cleanup plan.
- [ ] Map historical source commit | Add exact SHA ownership for the legacy documentation commit.
- [ ] Merge source into disposable sink | Merge the source PR and verify automatic branch removal.
- [ ] Remove cleanup sink | Close the sink PR unmerged and verify merge-deleter removal.
- [ ] Record cleanup evidence | Update the owning Harness task and verify retained refs.

## Historical commit mappings

| Commit SHA | Original task | Subtask label | Reason |
|---|---|---|---|
| 22fc3d49b3416a8e3d3229fc3310f6c9c9cd91b9 | Retire integrated project-charter branch | Merge source into disposable sink | Historical documentation commit is already reachable from `dev`; retire its redundant branch without changing retained branch trees. |

## Pull-request allocation

- Source cleanup PR: pending.
- Sink cleanup PR: pending.
- Durable procedure and operation record: [Harness PR #111](https://github.com/Aeomanate/Harness-for-free-ChatGPT/pull/111).
