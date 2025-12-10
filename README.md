# .github

Organization-wide GitHub configurations for G.U.Corporation.

## Contents

### `.github/PULL_REQUEST_TEMPLATE.md`
Default PR template applied to all repositories without their own template.

### `.github/workflows/pr-template-check.yml`
Workflow that validates PR bodies follow the template structure.

### `profile/README.md`
Organization profile displayed on the GitHub organization page.

## Usage

These configurations are automatically applied to all repositories in the `gu-corp` organization:

- **PR Template**: Used as fallback when a repository doesn't have its own template
- **Workflows**: Must be referenced or copied to individual repositories (GitHub limitation)

## Branch Naming Convention

All repositories follow the organization-wide branch naming ruleset:

| Pattern | Purpose |
|---------|---------|
| `main` | Production |
| `test` | Test environment |
| `stage` | Staging |
| `dev` | Development |
| `feature/*` | Feature branches |
| `hotfix/*` | Hotfixes |
| `release/v*` | Release branches |
