# Azure DevOps YAML Pipeline Basics

## Core building blocks

- **Trigger:** decides which branch updates or pull requests start a run.
- **Pool/agent:** selects the machine that executes jobs.
- **Stage:** a logical phase such as Validate, Plan, Approval or Deploy.
- **Job:** a group of steps executed on an agent.
- **Task/script:** the actual command or reusable task.
- **Variable group:** centrally managed values; secret variables are masked.
- **Environment:** deployment target with approvals and checks.

## Minimal validation pipeline

```yaml
trigger:
  branches:
    include: [main]

pool:
  vmImage: ubuntu-latest

steps:
  - checkout: self
  - script: terraform fmt -check -recursive
    displayName: Check Terraform formatting
  - script: terraform init -backend=false -input=false
    displayName: Initialize without remote state
  - script: terraform validate
    displayName: Validate configuration
```

## Service connections

Use an Azure Resource Manager service connection with workload identity federation where possible. Assign only the permissions needed by the pipeline identity. For remote Terraform state using Entra ID, grant Storage Blob Data Contributor on the state container.

## Production release pattern

1. Validate and scan pull requests.
2. Generate a saved Terraform plan on the protected branch.
3. Publish the plan as a restricted pipeline artifact.
4. Require an Environment approval.
5. Apply the exact saved plan.
6. Publish deployment outputs and retain run evidence.

Do not run an unreviewed `terraform apply` directly from a pull request.
