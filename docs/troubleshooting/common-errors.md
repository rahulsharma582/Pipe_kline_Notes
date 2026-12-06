# Common Pipeline Troubleshooting

## Agent is offline

- Check that the agent service/process is running.
- Verify outbound connectivity to Azure DevOps.
- Confirm the agent pool name in YAML matches the configured pool.
- Review agent diagnostic logs before re-registering it.

## Terraform backend returns 403

- Confirm the storage account and blob container exist.
- Verify the authenticated identity has Storage Blob Data Contributor.
- If using Azure AD backend auth, include `use_azuread_auth=true`.
- Check that the pipeline is using the intended tenant and subscription.

## Terraform says module source does not exist

- Check relative module paths from the calling module directory.
- Remember Linux paths are case-sensitive (`Module` and `module` are different).
- Verify the folder and `main.tf` are committed.

## Terraform asks for missing variables

- Supply a local untracked `.tfvars` file or protected pipeline variables.
- Do not commit populated environment variable files.
- Use `TF_VAR_name` only for simple values; use a generated JSON tfvars file for structured inputs.

## Plan and apply do not match

- Publish the plan file as a pipeline artifact.
- Download and apply that exact artifact.
- Do not generate a fresh plan after approval.
