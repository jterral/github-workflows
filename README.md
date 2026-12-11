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
