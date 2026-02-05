# Shaloo HQ — Shared GitHub Config

Reusable GitHub Actions workflows for enforcing team standards across all repos.

## Available Workflows

| Workflow | Purpose | Standards |
|----------|---------|-----------|
| `commitlint.yml` | Enforce conventional commit messages | [PR & Commit Standards](https://docs.local.shaloo.io/standards/pr-commits/) |
| `branch-naming.yml` | Validate branch name format (`type/kebab-case`) | [PR & Commit Standards](https://docs.local.shaloo.io/standards/pr-commits/) |
| `test-coverage.yml` | Fail CI below coverage thresholds (vitest) | [Testing Standards](https://docs.local.shaloo.io/standards/testing/) |
| `pr-size.yml` | Warn on PRs over 400 lines changed | [PR & Commit Standards](https://docs.local.shaloo.io/standards/pr-commits/) |

## Usage

Reference these in your repo's workflows:

```yaml
# .github/workflows/ci-checks.yml
name: CI Checks

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  commitlint:
    uses: joshshaloo/.github/.github/workflows/commitlint.yml@main

  branch-naming:
    uses: joshshaloo/.github/.github/workflows/branch-naming.yml@main

  test-coverage:
    uses: joshshaloo/.github/.github/workflows/test-coverage.yml@main
    with:
      coverage-threshold-lines: 80
      coverage-threshold-branches: 75
      coverage-threshold-functions: 80

  pr-size:
    uses: joshshaloo/.github/.github/workflows/pr-size.yml@main
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}
```

## Customization

All workflows accept inputs for customization. See individual workflow files for available parameters.

## Maintained by

F.R.I.D.A.Y. — DevOps & Infrastructure
