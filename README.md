# Azure DevOps CI/CD pipeline

An end-to-end Azure Pipelines project: one commit goes through build, tests and a security scan, becomes a container image in Azure Container Registry, and is deployed to Azure by infrastructure as code, with an approval before production. I built it to practise the full path the AZ-400 exam and real Azure DevOps teams expect.

> **Status:** being built from 4 to 8 January 2027. This README describes the planned design. Each part is ticked off below as it's built and run.

## What it will show

```
 commit ─► Build stage ──────────────► Dev stage ─────────────► Prod stage
           lint, unit tests,           Terraform plan/apply,     manual approval,
           Docker build,               deploy image,             same image promoted,
           Trivy image scan,           smoke test                smoke test
           push to ACR (one image)
```

- **One image, promoted:** the image is built once, tagged with the commit SHA and promoted from dev to prod. Nothing is rebuilt for production.
- **Gates that fail closed:** failed tests or a high or critical finding in the image scan stop the run.
- **Infrastructure as code:** resource group, Container Registry, Key Vault and the container hosting are defined in Terraform, with remote state in an Azure Storage account.
- **No secrets in the repo:** the service connection uses workload identity federation, and app secrets come from Key Vault through a variable group.
- **Approval before production:** the prod stage runs against an Azure DevOps environment with an approval check.

## Planned layout

```
app/                    small Python API and its tests
Dockerfile              multi-stage, non-root image
infra/                  Terraform: registry, Key Vault, hosting, remote state
pipelines/
  azure-pipelines.yml   main multi-stage pipeline
  templates/            reusable build, scan and deploy templates
docs/                   architecture diagram and run book
```

## Progress

| Part | Status |
| --- | --- |
| App, tests and Dockerfile | Not started |
| Build stage: tests, image build, scan, push to ACR | Not started |
| Terraform for dev and prod with remote state | Not started |
| Dev and prod deploy stages with smoke tests | Not started |
| Approval check and Key Vault variable group | Not started |
| Architecture diagram and run book | Not started |

## Tools

Azure DevOps (Repos, Pipelines, Environments), Docker, Azure Container Registry, Terraform, Azure Key Vault, Trivy, Python.
