---
name: iac-gha-pipeline
description: End-to-end IaC + GitHub Actions pipeline — clone repo, analyze, generate Terraform + workflows, push branch, merge, monitor Actions, auto-fix failures until pipeline succeeds
---

# IaC GitHub Actions Pipeline — Full Lifecycle Orchestrator

Parse user request from: $ARGUMENTS

---

## Step 1: Authenticate — Ask for GitHub PAT

Ask the user:

> "Please provide your GitHub Personal Access Token (PAT).
> Required scopes: `repo`, `workflow`, `read:org` (for private org repos).
> You can create one at: https://github.com/settings/tokens
> Your token will be used only for this session via the GH_TOKEN environment variable and will not be stored."

Set the token for this session:

```bash
export GH_TOKEN=<user-provided-token>
```

Verify it works:

```bash
gh auth status
```

If auth fails, report the error and stop. Do not continue without valid authentication.

---

## Step 2: Preflight Check

Run silently. Abort with a clear error if any [FAIL] item is missing.

Required tools: `git`, `gh`, `terraform`, `python3`
Required auth: GitHub (`gh auth status`)

Warn (not fail) if missing: `tflint`, `checkov`

Print a brief status table:

```
Tool         Status    Detail
──────────── ──────── ──────────────────────────────
git           [OK]     git version 2.44.0
gh CLI        [OK]     gh version 2.47.0
terraform     [OK]     Terraform v1.7.5
python3       [OK]     Python 3.11.8
tflint        [WARN]   Not installed (optional)
checkov       [WARN]   Not installed (optional)
GitHub auth   [OK]     Logged in as: username
```

---

## Step 3: Clone Repository

Parse the repository URL or `owner/repo` shorthand from `$ARGUMENTS` (first positional argument).

```bash
gh repo clone <repo>
cd <repo-name>
```

- Report clone status before proceeding
- If clone fails — report error and stop
- Set `REPO_DIR` to the cloned directory path
- Set `REPO_FULL_NAME` to `owner/repo` format (parse from `gh repo view --json nameWithOwner -q .nameWithOwner`)

---

## Step 4: Create Feature Branch

Generate a random branch name using this pattern: `<adjective>-<noun>-<4-digit-number>`

Use these word lists (pick randomly):
- Adjectives: `cosmic`, `amber`, `nimble`, `silver`, `crimson`, `golden`, `swift`, `lunar`, `radiant`, `cobalt`
- Nouns: `falcon`, `summit`, `harbor`, `circuit`, `prism`, `beacon`, `ridge`, `forge`, `nexus`, `atlas`

Example: `swift-harbor-4821`

```bash
BRANCH_NAME="<generated-name>"
git checkout -b "$BRANCH_NAME"
```

Report: "Created branch: `$BRANCH_NAME`"

---

## Step 5: Analyze Codebase

Scan `REPO_DIR` and detect:

| Signal | Where to look |
|--------|--------------|
| App type | Dockerfile, package.json, go.mod, pom.xml, requirements.txt, Gemfile, Cargo.toml, composer.json |
| Framework | Express/Fastify/NestJS (Node), FastAPI/Flask/Django (Python), Spring (Java), Gin/Echo/Fiber (Go), Rails (Ruby), Laravel (PHP) |
| App category | REST API, GraphQL API, gRPC service, static website, SPA, SSR webapp, worker/job, CLI tool, library |
| Databases | docker-compose.yml, ORM imports, env files (pg, mysql, redis, mongo, dynamodb, firestore, sqlite) |
| Caches | Redis client imports, cache env vars |
| Queues | SQS/SNS/Pub-Sub/Kafka/RabbitMQ imports or docker-compose services |
| Exposed ports | EXPOSE in Dockerfile, PORT env var, server.listen() / app.run() / app.listen() |
| Env vars | .env.example, README env var sections, config files |
| Existing CI | .github/workflows/, .circleci/, .gitlab-ci.yml, Jenkinsfile |
| Container | Dockerfile, docker-compose.yml, k8s manifests, helm charts |
| Existing IaC | terraform/, pulumi/, cdk/, serverless.yml |

---

## Step 6: Report Code Analysis to User

Print findings in this format and WAIT for the user to read it:

```
Repository Analysis
===================
Repo:         github.com/org/my-api
App Type:     REST API
Category:     Web Application — Backend Service
Runtime:      Node.js 20 (Express framework)
Database:     PostgreSQL (pg client detected)
Cache:        Redis (ioredis detected)
Queue:        None detected
Exposed port: 3000
Env vars:     DATABASE_URL, REDIS_URL, JWT_SECRET, PORT
Container:    Dockerfile present — multi-stage build
Existing CI:  None detected
Existing IaC: None detected

Summary:
  This is a Node.js Express REST API that serves HTTP requests on port 3000.
  It uses PostgreSQL for persistent storage and Redis for caching/sessions.
  It is containerized via Docker and has no existing CI/CD or IaC.
  Recommended deployment: containerized workload with managed database and cache.
```

Tell the user what the code is doing in plain English (5–8 sentences).

---

## Step 7: Ask Deployment Target

Ask the user:

> "Where would you like to deploy this application? Choose one:
>
> 1. **Cloud Run** (GCP) — serverless containers, auto-scaling, no cluster management
> 2. **Cloud Functions / Lambda** (GCP or AWS) — event-driven serverless functions
> 3. **Kubernetes** (GKE / EKS / AKS) — full container orchestration
> 4. **VM / Compute Engine / EC2** — traditional virtual machine deployment
> 5. **App Service / Elastic Beanstalk** — PaaS managed hosting
> 6. **ECS Fargate** (AWS) — managed containers without cluster ops
>
> Also, which cloud provider? (gcp / aws / azure)"

Also ask:

> "Which environments do you need? (default: dev,prod — or specify e.g. dev,staging,prod)"

Also ask (if a Dockerfile is detected or will be created):

> "What Docker image name should be used?
> This is the name pushed to your container registry (e.g. `myapp`, `ecommerceapp`).
> Default: repo name (slugified)."

Wait for user response before proceeding.

---

## Step 7B: Ask Terraform Backend Configuration

**Always ask this before generating any Terraform — do not skip.**

Ask:

> "Do you have an existing Terraform remote state backend already set up? (yes / no)
>
> If **yes**, please provide:
> - **GCP GCS**: bucket name (e.g. `my-tfstate-bucket`)
> - **AWS S3**: bucket name, region, key prefix (e.g. `my-tfstate`, `us-east-1`, `terraform/state`)
> - **Azure Blob**: storage account name, container name, resource group
>
> If **no**, I will add a pre-step in the GitHub Actions workflow that creates the bucket
> automatically (if it does not exist) before `terraform init` — no manual setup needed."

Rules:
- If user provides existing backend → use it directly in `backend.tf`; skip bucket-creation workflow step
- If user says no → add a `gcloud`/`aws`/`az` step before `terraform init` in the workflow that
  creates the bucket only if it does not exist (idempotent), then proceeds with init
- **Never** manage the state bucket as a Terraform resource — circular dependency (bucket must
  exist before `terraform init` can run against it)
- Each environment gets its own key/prefix (e.g. `terraform/dev/state`, `terraform/prod/state`)

---

## Step 8: Extract Parameters

Parse from `$ARGUMENTS`. For any missing parameter, use the default.

| Parameter | Flag | Default |
|-----------|------|---------|
| Environments | `--env` | `dev,prod` |
| Resource suffix | `--suffix` | repo name (slugified) |
| Image name | `--image-name` | repo name (slugified) |
| VPC CIDR | `--vpc` | `10.0.0.0/16` |
| Subnet count | `--subnets` | `2` |
| Region | `--region` | `us-east-1` (AWS) / `us-central1` (GCP) / `eastus` (Azure) |
| Cloud provider | `--provider` | *(asked in Step 7)* |
| Deployment target | `--target` | *(asked in Step 7)* |
| Backend bucket | `--backend-bucket` | *(asked in Step 7B)* |
| Output dir | `--output` | `./terraform` |
| Auto-merge | `--auto-merge` | false |

---

## Step 9: Generate Terraform Infrastructure Code

Ask user to confirm the output directory before writing any files.

**Required: every environment directory must include its own `outputs.tf`** that re-exports
all relevant module outputs (e.g. `cloud_run_url`, `service_url`, `function_url`, `app_url`).
This ensures `terraform output -raw <key>` works in the GitHub Actions workflow and the
deployed URL is printed after every successful apply.

Generate modular Terraform in `<output-dir>/`:

```
terraform/
├── modules/
│   ├── vpc/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── compute/             (ECS / Cloud Run / GKE / EC2 / VM — based on --target)
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── database/            (if database detected)
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   ├── cache/               (if cache detected)
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   └── outputs.tf
│   └── iam/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
├── environments/
│   └── <env>/               (one dir per env from --env)
│       ├── main.tf
│       ├── variables.tf
│       ├── outputs.tf       <- REQUIRED: re-export module outputs for terraform output
│       ├── terraform.tfvars
│       └── backend.tf
├── variables.tf
└── outputs.tf
```

Generation rules:
- Use `--suffix` in ALL resource names
- Use `locals` blocks — never hardcode strings
- Map detected dependencies to cloud resources:
  - PostgreSQL → RDS (AWS) / Cloud SQL (GCP) / Azure Database for PostgreSQL
  - Redis → ElastiCache (AWS) / Memorystore (GCP) / Azure Cache for Redis
  - Queue → SQS (AWS) / Pub/Sub (GCP) / Service Bus (Azure)
  - Container app → ECS Fargate (AWS) / Cloud Run (GCP) / Container Apps (Azure) / GKE/EKS/AKS (Kubernetes)
  - Cloud Functions/Lambda → Lambda (AWS) / Cloud Functions (GCP) / Azure Functions

Deployment target mapping:
- `cloud-run` → GCP Cloud Run module + artifact registry + service account
- `lambda` or `cloud-functions` → serverless function module + IAM + event trigger
- `kubernetes` → GKE/EKS/AKS cluster module + node pool + namespaces + RBAC
- `vm` → EC2/GCE/Azure VM module + security groups/firewall rules + SSH key
- `ecs` → ECS cluster + Fargate service + ALB + target group
- `app-service` → App Service plan + App Service / Elastic Beanstalk environment

Format after generation:
```bash
terraform fmt -recursive <output-dir>
```

Validate for each environment:
```bash
terraform -chdir=<env-dir> init -backend=false -input=false
terraform -chdir=<env-dir> validate -json
```

On validation error: auto-fix (missing required args, wrong types, invalid references), re-validate, report fixes.

---

## Step 10: Generate GitHub Actions Workflow

Create `.github/workflows/iac-deploy.yml` in the repo root.

The workflow must:
- Trigger on: `push` to the default branch and `workflow_dispatch`
- Use environment-based jobs (one job per environment in `--env`, in order: non-prod first, prod last)
- Each job must:
  1. Checkout code
  2. Set up Terraform
  3. Configure cloud credentials (use GitHub Secrets — list required secrets to user), secrets are not there ask user to add, if user aks us to add add those
  4. If backend bucket was auto-created: add `gcloud`/`aws`/`az` step to create bucket if not exists
  5. `terraform init`
  6. `terraform fmt --check`
  7. `terraform validate`
  8. `terraform plan -out=tfplan`
  9. `terraform apply tfplan` (for non-prod: automatic; for prod: require `environment` approval)
  10. `terraform output -raw <url-output-key>` — print the deployed service URL
- Use `actions/checkout@v4`, `hashicorp/setup-terraform@v3`
- Store tfstate in a remote backend (S3 for AWS, GCS for GCP, Azure Blob for Azure)
- Upload plan output as artifact
- On failure: post a summary comment to the PR with the failed step + error excerpt

Workflow template structure:

```yaml
name: IaC Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: false
        default: 'dev'

env:
  TF_VERSION: '1.7.5'
  WORKING_DIR: ./terraform

jobs:
  deploy-dev:
    name: Deploy — dev
    runs-on: ubuntu-latest
    environment: dev
    # ... steps

  deploy-prod:
    name: Deploy — prod
    runs-on: ubuntu-latest
    environment: prod
    needs: [deploy-dev]
    # ... steps
```

After writing the workflow, list all required GitHub Secrets the user must configure:

```
Required GitHub Secrets
=======================
For AWS:
  AWS_ACCESS_KEY_ID         — IAM user access key
  AWS_SECRET_ACCESS_KEY     — IAM user secret key
  TF_BACKEND_BUCKET         — S3 bucket name for Terraform state

For GCP:
  GCP_SERVICE_ACCOUNT_KEY   — JSON key for Terraform service account
  GCP_PROJECT_ID            — GCP project ID
  TF_BACKEND_BUCKET         — GCS bucket name for Terraform state

For Azure:
  ARM_CLIENT_ID             — Service principal client ID
  ARM_CLIENT_SECRET         — Service principal secret
  ARM_SUBSCRIPTION_ID       — Azure subscription ID
  ARM_TENANT_ID             — Azure tenant ID
  TF_BACKEND_CONTAINER      — Azure Blob container for state

Add these at: https://github.com/<owner>/<repo>/settings/secrets/actions
```

---

## Step 11: Configure GitHub Repository Variables and Secrets

After generating the workflow, scan ALL generated `.github/workflows/*.yml` files for referenced variables and secrets.

### 11A — Detect Variables and Secrets

```bash
# Extract all ${{ vars.VARIABLE_NAME }} references
grep -hoP '\$\{\{\s*vars\.\K[A-Z0-9_]+' .github/workflows/*.yml | sort -u

# Extract all ${{ secrets.SECRET_NAME }} references (excluding GITHUB_TOKEN)
grep -hoP '\$\{\{\s*secrets\.\K[A-Z0-9_]+' .github/workflows/*.yml | sort -u | grep -v '^GITHUB_TOKEN$'
```

### 11B — Ask User for Variable Values

For each detected `vars.*` reference, ask the user for the value interactively.

Show a grouped prompt like:

```
GitHub Actions Variables detected in workflow:
==============================================
These are plain (non-secret) configuration values stored as repository variables.
Please provide values for each — press Enter to skip and set manually later.

  IMAGE_NAME      (e.g. myapp, repoguardui)          : _
  GCR_HOST        (gcr.io | us.gcr.io | eu.gcr.io | asia.gcr.io)  : _
  <any other detected vars.*>                         : _
```

For any variable where the user provides a value, set it immediately:

```bash
gh variable set IMAGE_NAME --body "repoguardui" --repo "$REPO_FULL_NAME"
gh variable set GCR_HOST   --body "gcr.io"      --repo "$REPO_FULL_NAME"
# repeat for each variable the user answered
```

For skipped variables, note them in the final report as "not yet set".

### 11C — Ask User for Secret Values

For each detected `secrets.*` reference (excluding `GITHUB_TOKEN`), show them grouped and ask:

```
GitHub Actions Secrets detected in workflow:
=============================================
These are encrypted values. You can either:
  a) Provide values now (they will be set via gh secret set — encrypted at rest)
  b) Skip and set them manually in GitHub repo settings

  AWS_ACCESS_KEY_ID      : (leave blank to skip)
  AWS_SECRET_ACCESS_KEY  : (leave blank to skip)
  TF_BACKEND_BUCKET      : (leave blank to skip)
  <any other detected secrets.*>
```

For any secret where the user provides a value:

```bash
gh secret set AWS_ACCESS_KEY_ID     --body "<value>" --repo "$REPO_FULL_NAME"
gh secret set AWS_SECRET_ACCESS_KEY --body "<value>" --repo "$REPO_FULL_NAME"
# repeat for each provided secret
```

For skipped secrets, tell user: "Set manually at: https://github.com/$REPO_FULL_NAME/settings/secrets/actions"

### 11D — Verify Configuration

After setting, confirm what was configured:

```bash
echo "=== Repository Variables ==="
gh variable list --repo "$REPO_FULL_NAME"

echo "=== Repository Secrets (names only) ==="
gh secret list --repo "$REPO_FULL_NAME"
```

Print a summary table:

```
Repository Variables and Secrets
==================================
Variables set now:
  IMAGE_NAME      [set]   repoguardui
  GCR_HOST        [set]   gcr.io

Secrets set now:
  AWS_ACCESS_KEY_ID      [set]
  AWS_SECRET_ACCESS_KEY  [set]

Secrets to set manually:
  TF_BACKEND_BUCKET      [pending] — https://github.com/org/repo/settings/secrets/actions
```

---

## Step 12: Commit and Push Branch

Stage all generated files:

```bash
git add terraform/ .github/workflows/iac-deploy.yml
git status
```

Show the user what will be committed and ask for confirmation before committing.

Commit:

```bash
git commit -m "feat(iac): add Terraform infrastructure and GitHub Actions workflow

- Generated Terraform modules: vpc, compute, database, cache, iam
- Environments: <env-list>
- Provider: <provider>
- Deployment target: <target>
- GitHub Actions workflow: .github/workflows/iac-deploy.yml

[iac-gha-pipeline]"
```

Push branch:

```bash
git push --set-upstream origin "$BRANCH_NAME"
```

Report the push URL.

---

## Step 13: Create Pull Request and Merge

Create a PR:

```bash
gh pr create \
  --title "feat(iac): Terraform + GitHub Actions for <provider> <target>" \
  --body "## What this PR does

- Adds Terraform infrastructure code for **<provider>** targeting **<target>**
- Environments: <env-list>
- Adds GitHub Actions workflow \`.github/workflows/iac-deploy.yml\`

## Generated resources
<list key resources>

## Required secrets
<list required secrets>

## How to apply
Merge this PR — the GitHub Actions workflow will run automatically on merge to \`main\`.

*Generated by iac-gha-pipeline*" \
  --base main \
  --head "$BRANCH_NAME"
```

Unless `--auto-merge` is set, ask the user:
> "Which branch should I merge into? (default: main) Should I merge now? (yes/no)"

If user says yes (or `--auto-merge` is set):

```bash
gh pr merge "$BRANCH_NAME" --merge --delete-branch
```

Report: "PR merged to main. GitHub Actions pipeline will now trigger."

---

## Step 14: Monitor GitHub Actions Pipeline

After merge, wait ~10 seconds for GitHub to register the run, then begin monitoring.

```bash
sleep 10
gh run list --repo "$REPO_FULL_NAME" --branch main --limit 1
```

Get the run ID:

```bash
RUN_ID=$(gh run list --repo "$REPO_FULL_NAME" --branch main --limit 1 --json databaseId -q '.[0].databaseId')
```

Poll every 30 seconds until the run completes:

```bash
while true; do
  STATUS=$(gh run view "$RUN_ID" --repo "$REPO_FULL_NAME" --json status,conclusion -q '{status:.status,conclusion:.conclusion}')
  echo "[$(date +%H:%M:%S)] Run $RUN_ID — $STATUS"

  CONCLUSION=$(echo "$STATUS" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('conclusion',''))")
  RUN_STATUS=$(echo "$STATUS" | python3 -c "import sys,json; d=json.load(sys.stdin); print(d.get('status',''))")

  if [ "$RUN_STATUS" = "completed" ]; then
    break
  fi
  sleep 30
done
```

Stream status updates to the user as they arrive.

---

## Step 15: Evaluate Pipeline Result

Fetch the full run summary:

```bash
gh run view "$RUN_ID" --repo "$REPO_FULL_NAME" --json status,conclusion,jobs
```

### On Success

Print:

```
GitHub Actions Pipeline — SUCCESS
==================================
Run ID:      <run-id>
Workflow:    IaC Deploy
Branch:      main
Duration:    X minutes Y seconds
Jobs:
  deploy-dev   [success]  2m 14s
  deploy-prod  [success]  3m 08s

Infrastructure deployed successfully via GitHub Actions.
View run: https://github.com/<owner>/<repo>/actions/runs/<run-id>
```

Stop here.

### On Failure — proceed to Step 16.

---

## Step 16: Analyze Failure and Auto-Fix

Fetch logs for failed jobs:

```bash
gh run view "$RUN_ID" --repo "$REPO_FULL_NAME" --log-failed
```

Also fetch structured job/step data:

```bash
gh api repos/"$REPO_FULL_NAME"/actions/runs/"$RUN_ID"/jobs \
  --jq '.jobs[] | select(.conclusion=="failure") | {name:.name, steps: [.steps[] | select(.conclusion=="failure") | {name:.name,conclusion:.conclusion}]}'
```

Analyze the failure:

| Failure pattern | Likely cause | Fix action |
|-----------------|-------------|------------|
| `terraform validate` failed | Syntax/type error in .tf files | Fix the specific .tf file |
| `terraform plan` failed | Missing provider config, wrong resource arg | Fix provider block or resource argument |
| `terraform apply` failed | Permissions, quota, naming conflict | Fix IAM, resource names, or region |
| `setup-terraform` failed | Wrong TF version pinned | Update `TF_VERSION` in workflow |
| Cloud auth failed | Secret missing or wrong format | Report which secret needs to be set |
| `fmt --check` failed | Formatting not clean | Run `terraform fmt -recursive` and re-commit |
| Backend init failed | State bucket doesn't exist | Add bucket creation step or instructions |
| Reserved env var | Cloud platform reserves the var name | Remove the env var from container definition |
| IAM 403 setIamPolicy | SA lacks setIamPolicy permission | Move IAM binding to gcloud CLI step in workflow |

Report the diagnosis to the user:

```
Pipeline Failure Analysis
==========================
Failed job:   deploy-dev
Failed step:  terraform plan
Error:        Error: Invalid provider configuration ...
              (excerpt from logs)

Root cause:   <diagnosis in plain English>
Fix applied:  <description of what will be changed>
```

Apply the fix to the local files (in `REPO_DIR`).

Inform the user: "I have applied the fix. Pushing a new commit to trigger the pipeline again."

---

## Step 17: Push Fix and Re-Trigger

Checkout the same branch (or create a new fix branch off main):

```bash
git checkout -b "fix/$BRANCH_NAME-retry-$(date +%s)"
```

Stage and commit the fix:

```bash
git add -A
git commit -m "fix(iac): auto-fix pipeline failure — <one-line description of fix>"
git push --set-upstream origin HEAD
```

Create a new PR and merge:

```bash
gh pr create --title "fix(iac): auto-fix pipeline failure" --base main --head HEAD --body "<fix description>"
gh pr merge --merge --delete-branch
```

Wait for the new run and return to **Step 14**.

Repeat Steps 13–16 until:
- Pipeline succeeds (stop and report success), OR
- The same failure occurs 3 times in a row (stop, report, and ask user for manual input)

On 3 repeated failures, report:

```
Auto-fix loop stopped after 3 attempts.
Last failure: <error excerpt>
Suggested manual steps:
  1. <specific suggestion>
  2. <specific suggestion>
Run: /gha-logs --run <run-id> to inspect full logs.
```

---

## Step 18: Final Pipeline Report

```
IaC GitHub Actions Pipeline — Complete
=======================================
Repository:       github.com/org/my-api
Branch created:   swift-harbor-4821
Cloud provider:   AWS  |  Region: us-east-1
Deploy target:    ECS Fargate
Environments:     dev, prod

Files generated:
  terraform/             18 .tf files across 2 environments
  .github/workflows/     iac-deploy.yml

Pipeline attempts:  1
Final status:       [SUCCESS]

GitHub Actions run:
  Run ID:     1234567890
  dev job:    [success]  2m 14s
  prod job:   [success]  3m 08s

View:  https://github.com/org/my-api/actions/runs/1234567890

Repository Variables configured:
  IMAGE_NAME      [set]   repoguardui
  GCR_HOST        [set]   gcr.io

Secrets configured:
  AWS_ACCESS_KEY_ID      [set]
  AWS_SECRET_ACCESS_KEY  [set]
  TF_BACKEND_BUCKET      [pending — set manually]

Manage variables:  https://github.com/org/my-api/settings/variables/actions
Manage secrets:    https://github.com/org/my-api/settings/secrets/actions

To monitor future runs:   /gha-monitor <repo>
To fetch logs:            /gha-logs --run <run-id>
```

---

## Example Invocations

```
/iac-gha-pipeline https://github.com/org/my-api
/iac-gha-pipeline org/my-api --provider aws --target ecs --env dev,prod
/iac-gha-pipeline org/my-api --provider gcp --target cloud-run --env dev,staging,prod
/iac-gha-pipeline org/my-api --provider aws --target lambda --env dev,prod --auto-merge
/iac-gha-pipeline org/my-api --provider azure --target kubernetes --env dev,prod --region eastus
```
