# Integrate shared Harness

## Original request

> Integrate harness here

## Additional user request — staged integration flow

> Continue merging. Why didn't you use dev already?

The user directs this repository to use the staged `main <- dev <- feature/*` model rather than the trunk-based default previously recorded. Future feature branches target `dev`; `main` receives reviewed promotion PRs from `dev`. This supersedes the earlier trunk-based choice. Use merge commits for feature-to-dev, dev-to-main promotion, and main-to-dev synchronization so branch ancestry remains explicit. Do not change application authorship boundaries or introduce product CI.

## Severity

- [x] Substantial
- [ ] Additive
- [ ] Fixes

## Priority

P1 — Harness is the shared operating contract for future repository work; integration must precede application development.

## Context and constraints

- Use the user-approved staged integration model: `main <- dev <- feature/*`; feature PRs target `dev`, and a separate promotion PR moves reviewed `dev` to `main`. The previous trunk-based choice is superseded by the user's explicit direction recorded below.
- Keep the repository owner's application-code authorship rule intact. Harness integration may add only repository governance, documentation, submodule and CI integration files explicitly authorized by the user.
- Pin a stable Harness release; keep the submodule gitlink and reusable workflow ref on the same exact release commit.
- Preserve `QtMentoring.md` and existing product/architecture documentation as consumer-owned authority.
- Do not enable post-merge validation or trigger CI on pushes to `main`.
- Do not change administrative branch protection or automatic deletion settings without verified capability and separate authorization.
- Use the target repository as the source of truth; no application implementation is in scope.

## Acceptance criteria

- [x] Harness is registered as a canonical Git submodule pinned to a stable release.
- [x] Root `INDEX.md` defines the target instruction order and cleanly composes Harness and project-owned instructions.
- [x] Root `AGENTS.md` is a concise entry point and preserves the owner-authorship rule.
- [x] Shared policy/procedures are referenced from Harness, not duplicated in target docs.
- [x] Target-specific task, workflow and CI overlay conventions are established.
- [x] One CI caller uses the same pinned Harness revision, validates working branches and PR lifecycle, and avoids duplicate/post-merge validation.
- [x] A separate merge-deleter caller protects both `main` and `dev`.
- [x] CI and integration validation evidence is recorded; no unrun check is reported as passing.
- [x] PR description preserves the original task and accurately reports repository settings.
- [x] PR review findings are corrected and the final ready gate passes.
- [x] Staged branch model is established | `dev` is created from the current `main`, feature PRs target `dev`, and promotion to `main` is a separate reviewed PR.

## Ordered subtasks

- [x] Capture original request | Record the exact request and integration constraints before implementation.
- [x] Pin stable Harness release | Add the canonical submodule at the stable release commit.
- [x] Compose target instructions | Add INDEX.md and reduce AGENTS.md to a delegating entry point.
- [x] Establish task conventions | Add task/workflow structure without duplicating Harness policy.
- [x] Add target CI caller | Configure PR lifecycle and short-lived branch fast checks.
- [x] Add merge cleanup caller | Delegate closed-PR branch cleanup and protect main.
- [x] Protect dev from cleanup | Include `dev` in the merge-deleter protected branches.
- [x] Validate integration package | Run shared checks and verify the generated work context.
- [x] Prepare review handoff | Open focused PR with exact scope and evidence.
- [x] Correct severity classification | Classify the instruction-authority boundary change as substantial.
- [x] Review integration PR | Inspect every changed file and resolve actionable in-scope findings.
- [x] Complete ready gate | Record current evidence, run full validation and prepare review handoff.
- [x] Establish staged integration branch | Create `dev` from `main`, route feature PRs to `dev`, and document promotion/synchronization.

## Final staged integration result

- PR #2 merged feature work into `dev`: [merge commit edb2ead](https://github.com/Aeomanate/Vacancy-Progress/commit/edb2ead7893e396bf63f7e9ad8d36c785ae99c4c); full gate [51617208771](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51617208771) passed.
- PR #3 merged documentation ownership cleanup into `dev`: [merge commit e4533cd](https://github.com/Aeomanate/Vacancy-Progress/commit/e4533cdee006c57a7cc0ed12b91dc187e75d078d); full gate [51617813234](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51617813234) passed.
- PR #4 archived the completed P3 task in `dev`: [merge commit a80f2c3](https://github.com/Aeomanate/Vacancy-Progress/commit/a80f2c3a4105b59f314b7f83c34ca4553fab92ca); full gate [51618297542](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51618297542) passed.
- PR #5 promoted `dev` to `main`: [merge commit 617393f](https://github.com/Aeomanate/Vacancy-Progress/commit/617393f3a7bb71884e4d97a933cc430b251a6a30); full gate [51618572921](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51618572921) passed.
- PR #6 synchronized `main` back into `dev`: [merge commit fb11950](https://github.com/Aeomanate/Vacancy-Progress/commit/fb11950e2c4f5117c9aa65bcbd78b5e9babafa81); full gate [51618877190](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51618877190) passed.
- `main` and `dev` are now synchronized at the same file content; subsequent feature PRs must target `dev`.
- The active `MainProtect` ruleset covers both branches, requires PRs and merge commits, and blocks deletion/non-fast-forward updates. It does not require status checks or approving reviews. Automatic head-branch deletion is enabled.
- No application source, build scripts, tests, QML, SQL or product implementation was added. No application build/test result is claimed.

## Historical commit mappings

| Commit SHA | Original task | Subtask label | Reason |
|---|---|---|---|

## Pull-request allocation

- [PR #2](https://github.com/Aeomanate/Vacancy-Progress/pull/2)

## Out-of-scope follow-up

- [Normalize project documentation ownership](../archive/normalize-project-document-ownership/README.md) — completed in PR #3 and archived after merge.
