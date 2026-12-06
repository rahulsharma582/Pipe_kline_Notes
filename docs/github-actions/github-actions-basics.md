# GitHub Actions Workflow Basics

## Workflow structure

A workflow is a YAML file stored under `.github/workflows/`. The file defines events, permissions, jobs, runners and steps.

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run checks
        run: echo "Add lint, test and validation commands"
```

## Important concepts

- **Events:** push, pull_request, workflow_dispatch, schedule and workflow_call.
- **Runner:** GitHub-hosted or self-hosted execution machine.
- **Secrets:** use `secrets.NAME`; never print secret values.
- **Artifacts:** store build output, test reports, SBOMs or reviewed plan files.
- **Environments:** protect deployments with approvals and branch restrictions.
- **Permissions:** set the minimum `GITHUB_TOKEN` permissions per workflow/job.

## Azure authentication

Prefer OpenID Connect federation over long-lived client secrets. Configure a federated credential in Microsoft Entra ID, then use `azure/login` with `id-token: write` and a least-privilege identity.
