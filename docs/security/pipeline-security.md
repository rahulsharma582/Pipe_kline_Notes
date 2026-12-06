# CI/CD Security Checklist

## Source and dependencies

- [ ] Enable branch protection and require review.
- [ ] Scan for committed secrets.
- [ ] Pin third-party Actions and container base images.
- [ ] Run dependency vulnerability scans.
- [ ] Generate and retain an SBOM for release artifacts.

## Terraform and cloud

- [ ] Run `terraform fmt` and `terraform validate`.
- [ ] Run Checkov, tfsec or an approved IaC scanner.
- [ ] Use remote state with restricted access and versioning.
- [ ] Prefer workload identity federation or managed identity.
- [ ] Avoid public IPs on backend/database workloads.
- [ ] Restrict NSG rules to approved source ranges and ports.
- [ ] Require approval before shared-environment apply.

## Container delivery

- [ ] Use a small trusted base image.
- [ ] Run as a non-root user.
- [ ] Exclude secrets and development files with `.dockerignore`.
- [ ] Scan the final runtime image.
- [ ] Publish immutable tags (commit SHA or release version).
- [ ] Deploy by digest where practical.

## Evidence

Keep the pipeline run URL, plan artifact identifier, scan results, approval record and deployed image digest for each release.
