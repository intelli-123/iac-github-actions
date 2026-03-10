# iac-github-actions — Claude Code Plugin

End-to-end IaC + GitHub Actions automation for Claude Code.
One command takes you from a GitHub repository to fully deployed cloud infrastructure — running entirely through GitHub Actions CI/CD, with auto-fix on failure.

## What It Does

```
/iac-gha-pipeline <repo>
     │
     ├─ 1. Auth         Ask for GitHub PAT → set GH_TOKEN
     ├─ 2. Preflight    Verify local tools (git, gh, terraform, python3)
     ├─ 3. Clone        gh repo clone → cd into repo
     ├─ 4. Branch       Create random branch (e.g. swift-harbor-4821)
     ├─ 5. Analyze      Detect app type, framework, databases, ports, env vars
     ├─ 6. Report       Tell user what the code does in plain English
     ├─ 7. Ask          Where to deploy? (Cloud Run / Lambda / K8s / VM / ECS / App Service)
     ├─ 8. Generate     Write modular Terraform (modules + environments)
     ├─ 9. Workflow     Write .github/workflows/iac-deploy.yml
     ├─ 10. Push        Commit + push branch → create PR → merge to main
     ├─ 11. Monitor     Watch GitHub Actions run in real time
     └─ 12. Auto-fix    On failure: fetch logs → diagnose → fix → push → repeat
```

Cloud CLIs (aws, gcloud, az) run **inside GitHub Actions** — not required locally.

---

## Requirements

| Tool | Purpose | Install |
|------|---------|---------|
| Claude Code | Run the plugin | Required |
| `gh` CLI | Clone, PR, Actions monitoring | https://cli.github.com/ |
| `git` | Branch, commit, push | System git |
| `terraform` | Local fmt + validate | https://developer.hashicorp.com/terraform/install |
| `python3` | JSON/YAML parsing | https://python.org/ |
| GitHub PAT | Authenticate all GitHub ops | https://github.com/settings/tokens |

**Optional:**
| `tflint` | Terraform lint | https://github.com/terraform-linters/tflint |
| `checkov` | Security scan | `pip install checkov` |
| PyYAML | YAML validation hook | `pip install PyYAML` |

Run `/check-tools` to verify your environment.

---

## GitHub PAT Setup

The plugin asks for your PAT at the start of each run.

**Required scopes:**
- `repo` — clone, push, create PRs
- `workflow` — write GitHub Actions workflow files
- `read:org` — for private organization repos

Create a PAT: https://github.com/settings/tokens

The token is set as `GH_TOKEN` for the session only — never stored or logged.

---

## Skills

### `/iac-gha-pipeline <repo> [options]`

Full lifecycle — PAT auth through pipeline success.

| Option | Example | Default |
|--------|---------|---------|
| `--provider` | `aws` / `gcp` / `azure` | *(asked interactively)* |
| `--target` | `cloud-run` / `lambda` / `kubernetes` / `vm` / `ecs` / `app-service` | *(asked interactively)* |
| `--env` | `dev,staging,prod` | `dev,prod` |
| `--region` | `us-east-1` | provider default |
| `--suffix` | `-api` | repo name |
| `--vpc` | `10.0.0.0/16` | `10.0.0.0/16` |
| `--subnets` | `2` | `2` |
| `--output` | `./infra` | `./terraform` |
| `--auto-merge` | — | false (ask before merge) |

```bash
# Basic — Claude asks for missing parameters
/iac-gha-pipeline https://github.com/org/my-api

# AWS + ECS, two environments
/iac-gha-pipeline org/my-api --provider aws --target ecs --env dev,prod

# GCP + Cloud Run, three environments, auto-merge
/iac-gha-pipeline org/my-api --provider gcp --target cloud-run --env dev,staging,prod --auto-merge

# Azure + Kubernetes
/iac-gha-pipeline org/my-api --provider azure --target kubernetes --env dev,prod --region eastus
```

---

### `/check-tools [flags]`

Verify local tools and GitHub auth. Optionally check repo secrets.

```bash
/check-tools                   # full check
/check-tools --terraform       # terraform only
/check-tools --auth            # GitHub auth only
/check-tools org/my-repo       # full check + list configured secrets
```

---

### `/gha-monitor <repo> [options]`

Watch a GitHub Actions run in real time. Polls every 30s by default.

```bash
/gha-monitor org/my-repo
/gha-monitor org/my-repo --run 1234567890
/gha-monitor org/my-repo --branch main --interval 15
```

---

### `/gha-logs <repo> [options]`

Fetch and analyze GitHub Actions logs. Diagnoses failures automatically.

```bash
/gha-logs org/my-repo
/gha-logs org/my-repo --run 1234567890 --failed
/gha-logs org/my-repo --run 1234567890 --diagnose
/gha-logs org/my-repo --run 1234567890 --job deploy-prod
```

---

## Generated Files

### Terraform Structure

```
terraform/
├── modules/
│   ├── vpc/          (main.tf, variables.tf, outputs.tf)
│   ├── compute/      (ECS / Cloud Run / GKE / EC2 — based on --target)
│   ├── database/     (if database detected)
│   ├── cache/        (if cache detected)
│   └── iam/
├── environments/
│   ├── dev/          (main.tf, terraform.tfvars, backend.tf)
│   └── prod/         (main.tf, terraform.tfvars, backend.tf)
├── variables.tf
└── outputs.tf
```

### GitHub Actions Workflow

`.github/workflows/iac-deploy.yml` — generated per-repo.

Workflow features:
- Triggers on push to `main` + `workflow_dispatch`
- One job per environment (non-prod first, prod last)
- Production requires GitHub Environment approval
- Remote Terraform backend (S3 / GCS / Azure Blob)
- Uploads plan as artifact
- Posts failure summary to PR as a comment

---

## Required GitHub Secrets

Add these in your repo: **Settings → Secrets and variables → Actions**

### AWS

| Secret | Value |
|--------|-------|
| `AWS_ACCESS_KEY_ID` | IAM user access key |
| `AWS_SECRET_ACCESS_KEY` | IAM user secret key |
| `TF_BACKEND_BUCKET` | S3 bucket name for Terraform state |

### GCP

| Secret | Value |
|--------|-------|
| `GCP_SERVICE_ACCOUNT_KEY` | JSON key for Terraform service account |
| `GCP_PROJECT_ID` | GCP project ID |
| `TF_BACKEND_BUCKET` | GCS bucket name for Terraform state |

### Azure

| Secret | Value |
|--------|-------|
| `ARM_CLIENT_ID` | Service principal client ID |
| `ARM_CLIENT_SECRET` | Service principal secret |
| `ARM_SUBSCRIPTION_ID` | Azure subscription ID |
| `ARM_TENANT_ID` | Azure tenant ID |
| `TF_BACKEND_CONTAINER` | Azure Blob container for Terraform state |

---

## Auto-Fix Loop

When the pipeline fails, the plugin automatically:

1. Fetches failed job logs (`gh run view --log-failed`)
2. Diagnoses the error (auth, validation, resource conflict, quota, naming, etc.)
3. Applies a targeted fix to `.tf` files or the workflow YAML
4. Pushes a fix commit and merges to main
5. Monitors the new run

The loop repeats up to 3 times. If the same failure persists, the plugin surfaces the full logs and asks for manual input.

---

## Hooks (automatic)

| Trigger | Action |
|---------|--------|
| Any `.tf` file written | `terraform validate` on that directory |
| Any `.github/workflows/*.yml` written | YAML syntax check via python3 |
| Before any `git push` | Verify `gh auth status` |

---

## Deployment Target Reference

| Target | Cloud | What gets created |
|--------|-------|-------------------|
| `cloud-run` | GCP | Cloud Run service + Artifact Registry + Service Account |
| `lambda` | AWS | Lambda function + API Gateway + IAM role |
| `cloud-functions` | GCP | Cloud Function + Pub/Sub trigger + IAM |
| `kubernetes` | GCP/AWS/Azure | GKE/ECS/AKS cluster + node pool + namespaces + RBAC |
| `vm` | Any | EC2/GCE/VM + security group/firewall + SSH key |
| `ecs` | AWS | ECS cluster + Fargate service + ALB + target group |
| `app-service` | Azure | App Service plan + App Service |

Detected app dependencies are mapped automatically:
- PostgreSQL → RDS / Cloud SQL / Azure Database
- Redis → ElastiCache / Memorystore / Azure Cache
- Queue → SQS / Pub/Sub / Service Bus
