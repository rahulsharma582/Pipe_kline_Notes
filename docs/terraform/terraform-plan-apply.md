# Terraform Plan and Apply Pattern

## Why save the plan?

A saved plan ensures the reviewed changes are the changes that get applied. Running `terraform plan` again during the apply stage can produce a different result.

## Recommended sequence

```text
Format → Init → Validate → Security Scan → Plan
                                         ↓
                                   Save Artifact
                                         ↓
                                   Human Approval
                                         ↓
                                Apply Saved Plan
```

## Example commands

```bash
terraform fmt -check -recursive
terraform init -input=false
terraform validate
terraform plan -input=false -out=tfplan
terraform show -no-color tfplan
terraform apply -input=false -auto-approve tfplan
```

## Remote state

For Azure Storage, use an Azure AD authenticated backend where possible:

```bash
terraform init \
  -backend-config="resource_group_name=<state-rg>" \
  -backend-config="storage_account_name=<state-account>" \
  -backend-config="container_name=<container>" \
  -backend-config="key=<environment>.tfstate" \
  -backend-config="use_azuread_auth=true"
```

Grant the pipeline identity Storage Blob Data Contributor on the state container. Keep state and plan artifacts private; both may contain sensitive values.
