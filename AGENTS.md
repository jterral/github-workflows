# AGENTS.md

Reusable GitHub Actions workflows shared across `jterral` repositories. See `README.md` for usage.

## Layout

| File | Role |
| --- | --- |
| `.github/workflows/pr-lint.yml` | Shared: validates the PR title |
| `.github/workflows/pre-commit.yml` | Shared: runs the pre-commit hooks with prek |
| `.github/workflows/release.yml` | Shared: creates a GitHub release (semver or calver) |
| `.github/workflows/publish-image.yml` | Shared: builds and pushes a Docker image |
| `.github/workflows/ci*.yml` | Local triggers for this repository, also serving as usage examples |

## Workflow conventions

- Shared workflows use `workflow_call`, have a plain name and declare minimal `permissions`.
- Local callers are named `ci.yml` or `ci-<workflow>.yml` and call shared workflows with `./.github/workflows/...`.
- Set `concurrency` in the caller, not in the shared workflow. `ci-pr-lint.yml` has none on purpose: a cancelled run blocks the merge.
- `ci.yml` runs on `pull_request` only, with `concurrency` group `ci-${{ github.ref }}` and `cancel-in-progress: true`.
- Avoid identical caller and called job names, since GitHub displays them as `<caller> / <called>`.
- Job summaries, when useful, are an aligned code block (no Markdown table). `pre-commit` has none.
- `release.yml` must never move the major tag by default (`move_major_tag: false`).
- Document every shared workflow and its inputs in `README.md`. Usage examples call the current major tag (`@v1`), never a branch.

## Tooling

- Tools are managed with mise (`mise.toml`), tasks are imported from [mise-tasks](https://github.com/jterral/mise-tasks) (`v5`).
- Hooks are defined in `.pre-commit-config.yaml` and run with prek: `mise run pre-commit:run-all`.
- Claude skills come from APM (`apm.yml`).

## Contributing

- Write all repository content in English.
- Commits and PR titles follow Conventional Commits with a mandatory scope.
- Allowed types: `feat`, `fix`, `chore`, `docs`, `refactor`. Keep `pr-lint.yml`, `.pre-commit-config.yaml` and `README.md` in sync.
- Versions are computed by GitVersion (`GitVersion.yml`); merging to `main` publishes a release.
