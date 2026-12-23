# github-workflows
Reusable GitHub Actions workflows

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
jobs:
  pr-lint:
    uses: jterral/github-workflows/.github/workflows/pr-lint.yml@main
    with:
      require_scope: true # set to false to make the scope optional
```

## pre-commit

Runs the repository's [pre-commit](https://pre-commit.com) hooks (`.pre-commit-config.yaml`) on all files.

```yaml
name: pre-commit
on:
  pull_request:
permissions:
  contents: read
jobs:
  pre-commit:
    uses: jterral/github-workflows/.github/workflows/pre-commit.yml@main
    with:
      python_version: "3.14" # default
      extra_args: --all-files # default, passed to `pre-commit run`
```

## release

Creates a versioned GitHub release and, with semver, optionally moves the major tag (`v1`). Two versioning schemes are available: `semver` (default, GitVersion) and `calver` ([calendar versioning](https://github.com/jterral/calendar-versioning-action), e.g. `25.32.0`).

```yaml
name: release
on:
  push:
    branches: [main]
jobs:
  release:
    permissions:
      contents: write
    uses: jterral/github-workflows/.github/workflows/release.yml@main
    with:
      versioning: semver # or calver
      move_major_tag: false # semver only: true to overwrite the global tag (e.g. v1)
    # secrets:
    #   release_token: ${{ secrets.GH_RELEASE_TOKEN }} # optional PAT, defaults to GITHUB_TOKEN
```

## publish-image

Builds a Docker image and pushes it to a registry, tagged with the given version and `latest`.

```yaml
jobs:
  publish-image:
    uses: jterral/github-workflows/.github/workflows/publish-image.yml@main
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
mise install                    # install gitversion, jq, pre-commit
mise task run precommit:install # install git hooks (pre-commit + commit-msg)
mise task run version:semver    # compute the SemVer version with GitVersion
```

Commits follow [Conventional Commits](https://www.conventionalcommits.org/)
(scope required); the version is derived from them by GitVersion
(`feat` → minor, `fix`/`perf` → patch, `!`/`BREAKING CHANGE` → major).
