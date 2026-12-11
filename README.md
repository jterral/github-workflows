# github-workflows
Reusable GitHub Actions workflows

## release

Crée une release GitHub versionnée (GitVersion, semver) et, en option, déplace le tag majeur (`v1`).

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
      update_major_tag: false # true pour écraser le tag global (ex. v1)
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
