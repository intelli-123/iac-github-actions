---
name: gha-logs
description: Fetch and analyze GitHub Actions run logs — show full logs, filter by job/step, diagnose failures, and suggest fixes
---

# GitHub Actions Logs

Parse repository and run options from: $ARGUMENTS

---

## Step 1: Parse Arguments

| Parameter | Flag | Default |
|-----------|------|---------|
| Repository | first positional arg | auto-detect from current git remote |
| Run ID | `--run <id>` | latest run on main branch |
| Job name | `--job <name>` | all jobs |
| Failed only | `--failed` | false |
| Diagnose | `--diagnose` | false — analyze errors and suggest fixes |
| Tail lines | `--tail <n>` | show full log |

---

## Step 2: Resolve Run

If `--run` is NOT provided, fetch the latest run:

```bash
gh run list --repo "$REPO" --limit 5 --json databaseId,displayTitle,status,conclusion,createdAt,workflowName
```

Show recent runs table and ask user to select one if ambiguous:

```
Recent Runs:
#   Run ID       Workflow      Branch  Status     Title
─── ──────────── ───────────── ─────── ────────── ────────────────────────────
1   1234567890   IaC Deploy    main    failure    feat(iac): add Terraform
2   1234567880   IaC Deploy    main    success    fix(iac): update naming
3   1234567870   IaC Deploy    main    success    feat: initial commit
```

---

## Step 3: Fetch Logs

### All logs (default):

```bash
gh run view "$RUN_ID" --repo "$REPO" --log
```

### Failed job logs only (--failed):

```bash
gh run view "$RUN_ID" --repo "$REPO" --log-failed
```

### Specific job (--job <name>):

```bash
JOB_ID=$(gh api repos/"$REPO"/actions/runs/"$RUN_ID"/jobs \
  --jq ".jobs[] | select(.name | test(\"$JOB_NAME\"; \"i\")) | .id" | head -1)
gh api repos/"$REPO"/actions/jobs/"$JOB_ID"/logs
```

---

## Step 4: Display Logs

Format output with clear section headers:

```
=== Job: deploy-dev ===

--- Step: Set up job ---
  [OK] Current runner version: '2.311.0'
  [OK] Operating System: Ubuntu 22.04.3 LTS

--- Step: Checkout ---
  [OK] Syncing repository: org/my-repo
  [OK] HEAD is now at abc1234 feat(iac): add Terraform

--- Step: Setup Terraform ---
  [OK] Terraform v1.7.5 installed

--- Step: terraform init ---
  [OK] Terraform initialized in the working directory.

--- Step: terraform plan ---
  [FAIL] Error: Error creating VPC: UnauthorizedOperation
         You are not authorized to perform this operation.

  Exit code: 1
```

If `--tail <n>` is provided, show only the last N lines per step.

---

## Step 5: Diagnose Failures (--diagnose or when --failed is set and run status is failure)

Parse the logs and identify error patterns:

| Error Pattern | Diagnosis | Suggested Fix |
|---------------|-----------|---------------|
| `UnauthorizedOperation` / `AccessDenied` | IAM permissions missing for Terraform service account | Add the missing permission to the IAM policy in the workflow secrets / SA |
| `InvalidClientTokenId` / `AuthFailure` | AWS credentials invalid or expired | Check `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` secrets |
| `Error: No valid credential sources found` | Cloud auth secret not configured in GitHub | Add the required secret to repo settings |
| `repoguardui` / image not found | `IMAGE_NAME` or `GCR_HOST` variable wrong or missing | Check `gh variable list --repo <repo>` and correct the value |
| `manifest unknown` / image pull error | Wrong registry host in `GCR_HOST` variable | Set correct value: `gh variable set GCR_HOST --body "gcr.io" --repo <repo>` |
| `vars.*` evaluates to empty string | Repository variable not set | Run `gh variable set VAR_NAME --body "value" --repo <repo>` |
| `terraform validate` error | Syntax/type error in .tf files | Fix the specific line reported in the error |
| `Error: Backend initialization required` | Remote backend not configured or bucket missing | Create the state bucket or fix `backend.tf` |
| `Error: Failed to query available provider packages` | Network/registry issue in Actions runner | Retry; or pin provider version explicitly |
| `fmt` check failed | .tf files not formatted | Run `terraform fmt -recursive` locally and push |
| `exit status 1` on `terraform apply` | Apply error — see preceding lines for detail | Analyze resource-specific error above |
| `Resource already exists` | Resource name collision across environments | Add environment suffix to resource names |
| `Quota exceeded` | Cloud resource quota limit hit | Request quota increase or reduce resource count |
| `yaml: line X` | YAML syntax error in workflow file | Fix the indicated line in the workflow YAML |

Print a structured diagnosis:

```
Failure Diagnosis
=================
Run ID:       1234567890
Failed job:   deploy-dev
Failed step:  terraform apply
Exit code:    1

Error:
  Error: Error creating DB Subnet Group: InvalidVpcId.NotFound:
  The vpc ID 'vpc-00000000' does not exist.

Root cause:
  The database subnet group is being created before the VPC resource is fully
  provisioned, or the VPC ID output is not correctly passed to the database module.

Suggested fix:
  1. Ensure the database module has `depends_on = [module.vpc]` or uses `module.vpc.vpc_id`
     as an input variable rather than a hardcoded ID.
  2. Check that `module.vpc.vpc_id` is exported in `modules/vpc/outputs.tf`.

To apply the fix:
  Re-run /iac-gha-pipeline <repo> --fix-run 1234567890
  This will analyze the error, patch the relevant .tf files, and push a fix commit.
```

---

## Step 6: Summary Table

After displaying logs, print a compact job/step summary:

```
Run Summary: #1234567890 — failure
========================================
Job              Status     Duration
──────────────── ────────── ─────────
deploy-dev       failure    1m 48s
  checkout         success
  setup-terraform  success
  terraform init   success
  terraform plan   success
  terraform apply  failure   ← error here
deploy-prod      skipped    (not reached)
```

---

## Example Invocations

```
/gha-logs org/my-repo
/gha-logs org/my-repo --run 1234567890
/gha-logs org/my-repo --run 1234567890 --failed
/gha-logs org/my-repo --run 1234567890 --diagnose
/gha-logs org/my-repo --run 1234567890 --job deploy-prod
/gha-logs org/my-repo --run 1234567890 --failed --tail 50
```
