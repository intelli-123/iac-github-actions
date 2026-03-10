---
name: gha-monitor
description: Monitor a GitHub Actions pipeline run in real time — poll status, stream job updates, report success or failure with auto-fix prompt
---

# GitHub Actions Monitor

Parse repository and run options from: $ARGUMENTS

---

## Step 1: Parse Arguments

| Parameter | Flag | Default |
|-----------|------|---------|
| Repository | first positional arg | auto-detect from current git remote |
| Run ID | `--run <id>` | latest run on default branch |
| Branch | `--branch <name>` | `main` |
| Workflow | `--workflow <name>` | all workflows |
| Interval | `--interval <secs>` | `30` |

If no repo is provided, detect it:

```bash
git remote get-url origin | sed 's/.*github.com[:/]//' | sed 's/\.git$//'
```

---

## Step 2: Resolve Run ID

If `--run` is NOT provided, fetch the latest run:

```bash
gh run list \
  --repo "$REPO" \
  --branch "$BRANCH" \
  --limit 1 \
  --json databaseId,displayTitle,status,conclusion,createdAt,workflowName \
  --jq '.[0]'
```

Show the user which run will be monitored:

```
Monitoring run:
  ID:        1234567890
  Workflow:  IaC Deploy
  Branch:    main
  Title:     feat(iac): add Terraform infrastructure
  Started:   2026-03-07 14:22:01 UTC
```

---

## Step 3: Live Poll Loop

Poll every `--interval` seconds until the run reaches a terminal state.

For each poll iteration:

```bash
gh run view "$RUN_ID" \
  --repo "$REPO" \
  --json status,conclusion,jobs \
  --jq '{
    status: .status,
    conclusion: .conclusion,
    jobs: [.jobs[] | {name:.name, status:.status, conclusion:.conclusion, steps: [.steps[] | {name:.name, conclusion:.conclusion}]}]
  }'
```

Print a live status line per iteration:

```
[14:22:35] IaC Deploy #1234567890 — in_progress
  deploy-dev    in_progress  (step: terraform apply)
  deploy-prod   queued
```

Update in place if terminal supports it, otherwise print new line each time.

Terminal states: `completed`, `cancelled`, `timed_out`

---

## Step 4: Final Status Report

When the run completes, print a full summary:

### Success

```
GitHub Actions — SUCCESS
=========================
Run ID:     1234567890
Workflow:   IaC Deploy
Branch:     main
Duration:   5m 22s

Jobs:
  deploy-dev    [success]  2m 14s
    checkout                  [success]
    setup-terraform           [success]
    terraform init            [success]
    terraform fmt --check     [success]
    terraform validate        [success]
    terraform plan            [success]
    terraform apply           [success]

  deploy-prod   [success]  3m 08s
    (same steps — all success)

View: https://github.com/<owner>/<repo>/actions/runs/1234567890
```

### Failure

```
GitHub Actions — FAILED
========================
Run ID:     1234567890
Workflow:   IaC Deploy
Branch:     main
Duration:   1m 48s

Failed job:   deploy-dev
Failed step:  terraform apply

Error excerpt:
  Error: Error creating DB Subnet Group: InvalidVpcId.NotFound:
  The vpc ID 'vpc-00000000' does not exist.

View full logs:  /gha-logs --run 1234567890
Auto-fix:        /iac-gha-pipeline <repo> --fix-run 1234567890
```

---

## Step 5: Offer Actions

After reporting the result, offer:

**On success:**
```
Pipeline succeeded. What next?
  1. View deployed resources  (use cloud console or /gha-logs --run <id>)
  2. Monitor next run         (/gha-monitor <repo>)
```

**On failure:**
```
Pipeline failed. Options:
  1. Auto-fix and retry       (re-run /iac-gha-pipeline <repo> --fix-run <run-id>)
  2. View full logs           (/gha-logs --run <run-id>)
  3. Re-run failed jobs only  (gh run rerun <run-id> --failed)
```

---

## Example Invocations

```
/gha-monitor org/my-repo
/gha-monitor org/my-repo --run 1234567890
/gha-monitor org/my-repo --branch main --interval 15
/gha-monitor org/my-repo --workflow "IaC Deploy"
```
