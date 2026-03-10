# iac-github-actions — Claude Code Plugin

## Project Purpose

End-to-end IaC + GitHub Actions automation plugin for Claude Code.

Complete lifecycle:
1. Ask for GitHub PAT → authenticate
2. Clone repo → create random branch
3. Analyze codebase (app type, framework, deps, ports, env vars)
4. Report findings to user in plain English
5. Ask deployment target (Cloud Run, Lambda, Kubernetes, VM, ECS, App Service) and cloud provider
6. Generate modular Terraform for requested environments (dev/staging/prod)
7. Generate GitHub Actions workflow (`.github/workflows/iac-deploy.yml`) that runs Terraform in CI
8. Push branch → create PR → merge to main
9. Monitor GitHub Actions pipeline in real time
10. On failure: fetch logs, diagnose, auto-fix .tf / workflow files, push fix commit, repeat until success

Key difference from `iac-pipeline`: **all cloud operations run inside GitHub Actions, not locally**.
No cloud CLI (aws, gcloud, az) required on the local machine.

## Plugin Structure

```
.
├── .claude-plugin/
│   ├── plugin.json                      # Plugin manifest
│   ├── hooks/
│   │   └── hooks.json                   # Validate .tf on write; validate YAML on workflow write; auth check before push
│   └── skills/
│       ├── iac-gha-pipeline.md          # /iac-gha-pipeline — full lifecycle orchestrator
│       ├── check-tools.md               # /check-tools — local preflight validator
│       ├── gha-monitor.md               # /gha-monitor — real-time Actions run monitor
│       └── gha-logs.md                  # /gha-logs — fetch + diagnose Actions logs
├── CLAUDE.md                            # This file
└── README.md                            # User-facing documentation
```

## Available Skills

| Command | Description |
|---------|-------------|
| `/iac-gha-pipeline <repo> [options]` | Full pipeline: clone, analyze, generate IaC + workflow, push, merge, monitor, auto-fix |
| `/check-tools [flags]` | Verify local tools (git, gh, terraform, python3) + GitHub auth |
| `/gha-monitor <repo> [options]` | Monitor a GitHub Actions run in real time |
| `/gha-logs <repo> [options]` | Fetch and diagnose GitHub Actions logs |

## Hooks

`hooks.json` registers three automatic behaviors:

1. **PostToolUse / Write|Edit (.tf files)** — when any `.tf` file is written, immediately run `terraform validate` on its directory
2. **PostToolUse / Write|Edit (.yml/.yaml in .github/workflows/)** — validate YAML syntax with python3/PyYAML
3. **PreToolUse / Bash (git push)** — verify `gh auth status` before any push command

## Authentication

This plugin uses the GitHub `gh` CLI with a Personal Access Token.

Required PAT scopes:
- `repo` — clone, push, PR creation
- `workflow` — create/update GitHub Actions workflow files
- `read:org` — for private organization repositories

Authentication options:
1. `gh auth login` (interactive — recommended for first-time setup)
2. `export GH_TOKEN=<your-pat>` (environment variable — CI/scripted use)

The PAT is requested at the start of `/iac-gha-pipeline` and set via `GH_TOKEN` for the session.

## Generated GitHub Actions Workflow

The workflow (`.github/workflows/iac-deploy.yml`) is generated per-repo based on:
- Detected cloud provider (aws / gcp / azure)
- Chosen deployment target (cloud-run / lambda / kubernetes / vm / ecs / app-service)
- Requested environments (default: dev, prod)

Workflow features:
- Triggers on push to `main` and `workflow_dispatch`
- One job per environment (non-prod first, prod last)
- Production jobs require GitHub Environment approval
- Uploads plan as artifact
- Posts failure summary as PR comment
- Uses remote Terraform backend (S3 / GCS / Azure Blob)

## Required GitHub Secrets (set in repo settings)

The pipeline generates a list of required secrets after workflow creation.

**AWS:**
  `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `TF_BACKEND_BUCKET`

**GCP:**
  `GCP_SERVICE_ACCOUNT_KEY`, `GCP_PROJECT_ID`, `TF_BACKEND_BUCKET`

**Azure:**
  `ARM_CLIENT_ID`, `ARM_CLIENT_SECRET`, `ARM_SUBSCRIPTION_ID`, `ARM_TENANT_ID`, `TF_BACKEND_CONTAINER`

Add at: `https://github.com/<owner>/<repo>/settings/secrets/actions`

## Auto-Fix Loop

When the pipeline fails, `/iac-gha-pipeline` enters an auto-fix loop:

1. Fetch failed job logs (`gh run view --log-failed`)
2. Analyze error pattern (auth, validation, resource conflict, quota, etc.)
3. Apply targeted fix to local `.tf` files or `.github/workflows/iac-deploy.yml`
4. Push a new fix commit and merge
5. Wait for new run → repeat

The loop stops when:
- Pipeline succeeds, OR
- The same failure repeats 3 times in a row (manual intervention requested)

## Notes for Claude (when executing skills)

- Always ask for GitHub PAT at the start of `/iac-gha-pipeline` — never assume auth
- Set `GH_TOKEN` for the session, do not log or store the token
- Always create a new branch — never commit directly to main
- Branch naming: `<adjective>-<noun>-<4-digit-number>` pattern
- Report code analysis clearly before asking deployment questions
- Never hardcode cloud credentials in generated Terraform or workflow files — always use GitHub Secrets
- For Terraform: use remote backend for state (never local state in CI)
- Non-prod environments deploy automatically; prod requires GitHub Environment approval
- Auto-fix loop max retries: 3 — after that, surface full logs and ask user for input
- Keep generated Terraform DRY — modules called from each environment, never duplicated

## Required Local Dependencies

| Tool | Required | Purpose |
|------|----------|---------|
| `gh` CLI | Yes | All GitHub operations (clone, PR, Actions) |
| `git` | Yes | Branch, commit, push |
| `terraform` | Yes | Local fmt + validate before push |
| `python3` | Yes | JSON/YAML parsing |
| `tflint` | No (optional) | Extra Terraform lint |
| `checkov` | No (optional) | Security scan |

Cloud CLIs (`aws`, `gcloud`, `az`) are NOT needed locally — they run inside GitHub Actions.
