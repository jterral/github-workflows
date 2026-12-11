# github-workflows
Reusable GitHub Actions workflows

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
