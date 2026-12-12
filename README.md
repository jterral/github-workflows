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
    uses: jterral/github-workflows/.github/workflows/pr-lint.yml@v1
    with:
      require_scope: true # set to false to make the scope optional
```

## release

Creates a versioned GitHub release and, with semver, moves the global major tag (`v1`) to the latest release by default. Two versioning schemes are available: `semver` (default, GitVersion) and `calver` ([calendar versioning](https://github.com/jterral/calendar-versioning-action), e.g. `25.32.0`).

```yaml
name: release
on:
  push:
    branches: [main]
jobs:
  release:
    permissions:
      contents: write
    uses: jterral/github-workflows/.github/workflows/release.yml@v1
    with:
      versioning: semver # or calver
      update_major_tag: true # semver only: overwrite the global tag (e.g. v1); set to false to disable
    # secrets:
    #   release_token: ${{ secrets.GH_RELEASE_TOKEN }} # optional PAT, defaults to GITHUB_TOKEN
```

With `update_major_tag` enabled, consumers can pin `@v1` to receive every non-breaking update. Because the `v1` tag is force-moved, Dependabot will not propose minor or patch bumps for it; it only sees new major versions.

## publish-image

Builds a Docker image and pushes it to a registry, tagged with the given version and `latest`.

```yaml
jobs:
  publish-image:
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
mise install                    # install gitversion, jq, pre-commit
mise task run precommit:install # install git hooks (pre-commit + commit-msg)
mise task run version:semver    # compute the SemVer version with GitVersion
```

Commits follow [Conventional Commits](https://www.conventionalcommits.org/)
(scope required); the version is derived from them by GitVersion
(`feat` → minor, `fix`/`perf` → patch, `!`/`BREAKING CHANGE` → major).
