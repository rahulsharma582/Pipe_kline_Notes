# Pipeline Engineering Notes

[![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-Pipelines-0078D7?logo=azuredevops&logoColor=white)](https://azure.microsoft.com/products/devops/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Workflows-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)

A learning notebook for CI/CD pipeline concepts, reusable patterns, troubleshooting notes and deployment checklists.

## Planned knowledge areas

| Area | Topics |
|---|---|
| Pipeline fundamentals | Triggers, stages, jobs, tasks, agents and variables |
| Azure DevOps | YAML pipelines, service connections, environments and approvals |
| GitHub Actions | Workflows, runners, secrets, environments and artifacts |
| Terraform CI/CD | fmt, init, validate, plan artifacts and controlled apply |
| Security | Secret scanning, SAST, dependency scanning and IaC scanning |
| Release engineering | Versioning, artifact promotion, rollback and release gates |
| Troubleshooting | Agent connectivity, permissions, YAML errors and failed tasks |

## Suggested note structure

```text
docs/
├── azure-devops/
├── github-actions/
├── terraform-pipelines/
├── security/
└── troubleshooting/
```

## Working principles

- Prefer reusable templates over copied pipeline logic.
- Keep secrets in secure variable groups or federated identity.
- Separate validation, plan, approval and deployment stages.
- Promote immutable artifacts between environments.
- Record the root cause and verified fix for every troubleshooting note.

## Current status

This repository currently contains a landing page only. The topic list above is a proposed structure, not a claim that the notes have already been written.

## License

See repository license information.
