# Harness integration validation

## Pull request

- PR: [#2](https://github.com/Aeomanate/Vacancy-Progress/pull/2)
- Branch: `P1-integrate-shared-harness` → `main`
- Harness release: `1.14.0`
- CI run: [51603395498](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51603395498) — successful, draft PR fast gate.

## Exact revision evidence

- PR head: `d2b2e96b6c1fba7db6b3899b9973a0ff7fbb1350`
- Tested merge candidate: `27cbaef2bb70fa73218006e4a66b9db3756d9f4b`
- Harness submodule pin: `435edc8a064b09ab10b68047cf271f98327246ee`
- Reusable workflow revision: `435edc8a064b09ab10b68047cf271f98327246ee`
- Work-context manifest: 123 files; target and Harness revisions match the run's revision record.

## Results

| Check | Result |
|---|---|
| PR commit-subject validation | Pass |
| Harness and target workflow definitions | Pass; 10 workflow definitions |
| Harness baseline fast adapter | Pass; 13 executed, 0 skipped, 0 failed |
| Fast repetition review | Pass |
| Work-context package build and integrity | Pass |
| Exact submodule/workflow revision agreement | Pass |

The separate branch-push run [51603249746](https://github.com/Aeomanate/Vacancy-Progress/actions/runs/51603249746) also passed the same fast baseline and generated an exact-head work-context package.

## Deliberately deferred

- Full target repetition inventory and full validation are skipped while the PR remains draft. The configured `ready_for_review` event runs the full gate.
- There is no application source, build system or test suite yet; no application build/test result is claimed.
- GitHub repository metadata reports automatic head-branch deletion disabled. The merge-deleter caller is installed; enabling the repository setting remains an owner action.
- Branch-protection API inspection was denied by the available GitHub integration. Verify `main` requires PR-based changes and blocks direct pushes in repository settings.
