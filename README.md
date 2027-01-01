# github-workflows
Reusable GitHub Actions workflows

Call them with the current major tag (`@v1`), never with a branch. Grant the calling job the permissions shown in each example, and pass secrets one by one.

Shared workflows set no `concurrency`: each caller sets its own, as in the examples below. `ci.yml` runs on `pull_request` only, and `pr-lint.yml` sets no `concurrency`.

## pr-lint

Validates that the PR title follows Conventional Commits (scope required by default).

Allowed types: `feat`, `fix`, `chore`, `docs`, `refactor`. This list mirrors the types configured for the `conventional-pre-commit` hook in `.pre-commit-config.yaml`; keep both in sync.

```yaml
name: pr-lint
on:
  pull_request:
    types: [opened, edited, reopened, synchronize, ready_for_review]
permissions:
  pull-requests: read
# No concurrency group here: a cancelled run can block the merge.
jobs:
  pr-lint:
    uses: jterral/github-workflows/.github/workflows/pr-lint.yml@v1
    with:
      require_scope: true # set to false to make the scope optional
```

## pre-commit

Runs the repository's hooks (`.pre-commit-config.yaml`) on all files with [prek](https://github.com/j178/prek), a faster drop-in replacement for pre-commit.

```yaml
name: ci
on:
  pull_request:
permissions:
  contents: read
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true
jobs:
  pre-commit:
    uses: jterral/github-workflows/.github/workflows/pre-commit.yml@v1
    with:
      extra_args: --all-files # default, passed to `prek run`
```

## release

Creates a versioned GitHub release and, with semver, optionally moves the major tag (`v1`). Two versioning schemes are available: `semver` (default, GitVersion) and `calver` ([calendar versioning](https://github.com/jterral/calendar-versioning-action), e.g. `25.32.0`).

```yaml
name: release
on:
  push:
    branches: [main]
concurrency:
  group: release
  cancel-in-progress: false # never cancel a release in progress
jobs:
  release:
    permissions:
      contents: write
    uses: jterral/github-workflows/.github/workflows/release.yml@v1
    with:
      versioning: semver # or calver
      move_major_tag: false # semver only: true to overwrite the global tag (e.g. v1)
    # secrets:
    #   release_token: ${{ secrets.GH_RELEASE_TOKEN }} # optional PAT, defaults to GITHUB_TOKEN
```

The published version is available to later jobs as `needs.release.outputs.version`.

## publish-image

Builds a Docker image and pushes it to a registry, tagged with the given version and `latest`.

```yaml
jobs:
  publish-image:
    permissions:
      contents: read
    uses: jterral/github-workflows/.github/workflows/publish-image.yml@v1
    with:
      version: 1.2.3
      image_name: my-org/my-app
      registry: registry.example.com
      # dockerfile: ./Dockerfile      # default
      # context: .                    # default
    secrets:
      REGISTRY_USERNAME: ${{ secrets.REGISTRY_USERNAME }}
      REGISTRY_PASSWORD: ${{ secrets.REGISTRY_PASSWORD }}
```

## Development

Tooling is managed with [mise](https://mise.jdx.dev/) (see `mise.toml`).

```bash
mise install                    # install gitversion and prek
mise task run pre-commit:install # install git hooks (pre-commit + commit-msg)
mise task run version:semver    # compute the SemVer version with GitVersion
```

Commits follow [Conventional Commits](https://www.conventionalcommits.org/)
(scope required); the version is derived from them by GitVersion
(`feat` → minor, `fix`/`perf` → patch, `!`/`BREAKING CHANGE` → major).
