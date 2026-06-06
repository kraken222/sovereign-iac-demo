# Sovereign IaC PR Scan — GitHub Action

Map every Terraform misconfiguration **back to the exact `.tf` line** in the PR
and suggest the fix, so reviewers stop doing log archaeology. Findings show up
as inline annotations on the diff and as a single sticky PR comment, and the
check fails when anything reaches your chosen severity.

It talks to your own Sovereign Observer backend (`/api/iac/scan-pr`) — the same
CIS rule packs the production scanner uses, so coverage is identical.

## What it does

1. Produces a Terraform **plan JSON** (supplied, or `terraform plan` run here
   with `-backend=false` so no remote-state credentials are needed).
2. Collects every `.tf` source and the PR's changed files.
3. POSTs all three to `POST {api-url}/api/iac/scan-pr` (auth: `SOVEREIGN_PR_TOKEN`).
4. Renders the response:
   - inline annotations anchored to `file:line` (resolved from the raw HCL),
   - a sticky PR comment with a findings table + ready-to-paste Terraform fixes,
   - a job-summary entry,
   - a non-zero exit when the merge gate trips.

No `pip install` runs on the runner — the entrypoint is stdlib-only Python 3.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `api-url` | ✅ | — | Base URL of your Sovereign backend, e.g. `https://api.sovereign.example`. |
| `token` | ✅ | — | The backend's `SOVEREIGN_PR_TOKEN`. Pass from a secret. |
| `working-directory` | | `.` | Terraform dir to scan, relative to repo root. |
| `fail-on` | | `CRITICAL` | Min blocking severity: `CRITICAL`/`HIGH`/`MEDIUM`/`LOW`/`INFO`. |
| `run-terraform` | | `true` | If no plan is supplied, generate one here. |
| `plan-json` | | — | Path to an existing `terraform show -json` file (skips running terraform). |
| `plan-file` | | — | Path to a binary `tfplan` (converted via `terraform show -json`). |
| `github-token` | | `${{ github.token }}` | Token used to post the PR comment. |

## Outputs

| Output | Description |
|---|---|
| `should-block` | `true` when findings reached the `fail-on` threshold. |
| `blocker-count` | Number of findings at/above `fail-on`. |

## Quick start

```yaml
# .github/workflows/iac-scan.yml
name: IaC Security Scan
on:
  pull_request:
    paths: ["**.tf"]

permissions:
  contents: read        # checkout
  pull-requests: write  # post the sticky comment
  checks: write         # inline annotations

jobs:
  sovereign:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0          # needed for changed-file detection

      - uses: hashicorp/setup-terraform@v3
        with:
          terraform_wrapper: false

      - uses: ./integrations/github-action   # or your-org/sovereign-iac-action@v1
        with:
          api-url: ${{ secrets.SOVEREIGN_API_URL }}
          token:   ${{ secrets.SOVEREIGN_PR_TOKEN }}
          working-directory: infra
          fail-on: HIGH
```

### Bring your own plan

If you already produce a plan artifact (recommended when `terraform plan` needs
provider credentials), skip the bundled run:

```yaml
      - run: |
          terraform -chdir=infra init -input=false
          terraform -chdir=infra plan  -input=false -out=tfplan
          terraform -chdir=infra show  -json tfplan > plan.json
      - uses: ./integrations/github-action
        with:
          api-url: ${{ secrets.SOVEREIGN_API_URL }}
          token:   ${{ secrets.SOVEREIGN_PR_TOKEN }}
          working-directory: infra
          plan-json: infra/plan.json
          run-terraform: "false"
```

## GitLab CI

See [`../gitlab-ci.example.yml`](../gitlab-ci.example.yml) for the equivalent
job — it reuses the same `scan.py` and the same endpoint.

## Notes & security

- The token is never printed. The action does **not** apply Terraform.
- Inline annotations only appear on lines that are part of the PR diff (GitHub
  limitation); every finding still appears in the PR comment regardless.
- When you don't pass `tf_sources` (e.g. plan-only call), findings come back
  without `file:line` and the action posts the summary comment only — it stays
  backward compatible with the original plan-JSON-only endpoint.
