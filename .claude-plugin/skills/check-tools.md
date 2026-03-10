---
name: check-tools
description: Verify all required local tools are installed and GitHub is authenticated before running iac-gha-pipeline
---

# Check Tools — Preflight Validator

Parse flags from: $ARGUMENTS

Note: This check only validates tools needed to generate IaC, validate Terraform locally, and interact with GitHub.

## Argument Flags

| Flag | Scope |
|------|-------|
| *(no args)* | Full preflight — all local tool checks |
| `--validate` | Same as no args, explicit |
| `--git` | git + gh CLI + GitHub auth only |
| `--terraform` | terraform + tflint (optional) only |
| `--python` | python3 + PyYAML only |
| `--auth` | GitHub auth only |

Multiple flags can be combined: `/check-tools --git --terraform`

---

## Step 1: Parse Flags

Read `$ARGUMENTS`. If empty or `--validate`, enable all groups.

---

## Step 2: Run Checks

### Group: git (enabled by --git, --validate, or no args)

| Check | Command | Required |
|-------|---------|----------|
| git | `git --version` | Yes — clone and branch operations |
| gh CLI | `gh --version` | Yes — clone, PR creation, Actions monitoring |

### Group: terraform (enabled by --terraform, --validate, or no args)

| Check | Command | Required |
|-------|---------|----------|
| terraform | `terraform version` | Yes — local fmt + validate before pushing |
| tflint | `tflint --version` | No (WARN if missing — optional lint) |

### Group: python (enabled by --python, --validate, or no args)

| Check | Command | Required |
|-------|---------|----------|
| python3 | `python3 --version` | Yes — JSON parsing for gh CLI output |
| PyYAML | `python3 -c "import yaml; print('ok')"` | No (WARN — used by hook to validate .yml files) |

### Group: GitHub auth (enabled by --git, --auth, --validate, or no args)

| Check | Command | Required |
|-------|---------|----------|
| GitHub auth | `gh auth status` | Yes — all GitHub operations |
| GH_TOKEN env | `[[ -n "${GH_TOKEN}" ]] && echo "set" \|\| echo "not set"` | No (WARN — alternative auth method) |

If a repo is provided in `$ARGUMENTS`, list both configured variables and secrets:

```bash
# Repository variables (plain values — visible in output)
gh variable list --repo <repo>

# Repository secrets (names only — values are encrypted)
gh secret list --repo <repo>
```

Flag which of these are present vs missing:

**Common variables (`vars.*` in workflows):**
  `IMAGE_NAME`, `GCR_HOST`, `APP_NAME`, `DOCKER_REGISTRY` — and any others found in `.github/workflows/*.yml`

**AWS secrets:**
  `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `TF_BACKEND_BUCKET`

**GCP secrets:**
  `GCP_SERVICE_ACCOUNT_KEY`, `GCP_PROJECT_ID`, `TF_BACKEND_BUCKET`

**Azure secrets:**
  `ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`, `ARM_SUBSCRIPTION_ID`, `ARM_TENANT_ID`, `TF_BACKEND_CONTAINER`

Print a combined table:

```
Variables (vars.*)            Status
──────────────────────────── ────────
IMAGE_NAME                    [set]     repoguardui
GCR_HOST                      [set]     gcr.io
APP_NAME                      [missing] — gh variable set APP_NAME --body "myapp" --repo <repo>

Secrets (secrets.*)           Status
──────────────────────────── ────────
AWS_ACCESS_KEY_ID             [set]
AWS_SECRET_ACCESS_KEY         [set]
TF_BACKEND_BUCKET             [missing] — set at: https://github.com/<repo>/settings/secrets/actions
```

To set a missing variable:  `gh variable set VAR_NAME --body "value" --repo <repo>`
To set a missing secret:    `gh secret set SECRET_NAME --repo <repo>` (prompts for value securely)

---

## Step 3: Print Summary Table

```
Tool / Service          Status    Detail
──────────────────── ──────── ──────────────────────────────────────
git                   [OK]     git version 2.44.0
gh CLI                [OK]     gh version 2.47.0
terraform             [OK]     Terraform v1.7.5
tflint                [WARN]   Not installed — optional (tflint.io)
python3               [OK]     Python 3.11.8
PyYAML                [WARN]   Not installed — pip install PyYAML
──────────────────── ──────── ──────────────────────────────────────
GitHub auth           [OK]     Logged in as: username (github.com)
GH_TOKEN              [WARN]   Not set (optional if gh auth is active)
──────────────────── ──────── ──────────────────────────────────────
Note: Cloud CLIs run inside GitHub Actions — no local install needed.
```

Status rules:
- `[OK]` — command exited 0
- `[WARN]` — optional tool missing (non-blocking)
- `[FAIL]` — required tool missing (git, gh, terraform, python3, GitHub auth)

---

## Step 4: Print Verdict

- If no [FAIL]: `All required tools are ready. Run /iac-gha-pipeline <repo> to start.`
- If any [FAIL]: `Fix the [FAIL] items above, then re-run /check-tools.`
- Always show: `Summary: X OK  Y WARN  Z FAIL`

---

## Example Invocations

```
/check-tools                          # full preflight
/check-tools --git                    # git + gh + GitHub auth only
/check-tools --terraform              # terraform check only
/check-tools --auth                   # GitHub auth only
/check-tools org/my-repo              # full check + secrets check for specific repo
```
