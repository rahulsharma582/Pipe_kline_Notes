# Pipeline Engineering Notes

[![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-Pipelines-0078D7?logo=azuredevops&logoColor=white)](https://azure.microsoft.com/products/devops/)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Workflows-2088FF?logo=githubactions&logoColor=white)](https://github.com/features/actions)

A practical notebook for CI/CD concepts, Terraform delivery patterns, security controls and troubleshooting.

## Knowledge base

| Topic | Guide |
|---|---|
| Azure DevOps | [Pipeline basics](docs/azure-devops/azure-pipelines-basics.md) |
| GitHub Actions | [Workflow basics](docs/github-actions/github-actions-basics.md) |
| Terraform | [Saved plan and apply pattern](docs/terraform/terraform-plan-apply.md) |
| Security | [CI/CD security checklist](docs/security/pipeline-security.md) |
| Troubleshooting | [Common pipeline errors](docs/troubleshooting/common-errors.md) |

## Core engineering principles

- Separate validation, planning, approval and deployment.
- Promote immutable artifacts between environments.
- Use workload identity federation or managed identity instead of long-lived secrets.
- Keep remote state and plan artifacts private.
- Make security scans part of pull-request validation.
- Record evidence and root cause for pipeline failures.

## Suggested learning sequence

1. Understand agents, triggers, stages, jobs and variables.
2. Build a CI-only pipeline that formats and validates Terraform.
3. Add an IaC security scan and secret scanning.
4. Publish a saved Terraform plan.
5. Add a protected approval gate and apply the exact artifact.
6. Add deployment health checks and rollback procedures.

## License

See repository license information.
