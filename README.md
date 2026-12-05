# Secure CI/CD Pipeline — Security Gates as Code

> A DevSecOps pipeline where **every pull request has to earn its merge**: secrets scanning, SAST with custom-authored Semgrep rules, IaC policy checks with time-boxed exceptions, and container scanning — plus a bot that posts the per-gate verdict directly on the PR.

---

## Pipeline Architecture

```text
        ┌──────────────┐
        │   Developer  │
        │    commit    │
        └──────┬───────┘
               ▼
        ┌──────────────┐
        │  Pre-commit  │   gitleaks --redact · trufflehog · tf validate
        └──────┬───────┘
               ▼
┌──────────────────────────────────────────────────────────────┐
│         Pull Request → GitHub Actions (parallel gates)       │
│                                                              │
│   Gitleaks        Semgrep         Checkov                    │
│   secrets         custom SAST     IaC policy                 │
│   JSON report     SARIF output    + tf validate              │
│                                                              │
│        Trivy container scan (CRITICAL/HIGH fail build)       │
└──────┬───────────────────────────────────────────────────────┘
       ▼
┌──────────────┐
│ scan-results │   jq aggregates Gitleaks + Semgrep SARIF
│  parser.sh   │   → per-gate ✅/❌ comment posted to the PR
└──────┬───────┘
       ▼
  Merge or Block
```

## Security Gates

| Gate | Tool | Trigger | Fails When | Report |
|---|---|---|---|---|
| 🔐 Secrets | **Gitleaks** (`gitleaks-action@v2`) | every push + PR | any detected secret (`exit-code 1`) | `gitleaks-report.json` |
| 🧠 SAST | **Semgrep** with `policies/semgrep-rules/` | every push + PR | rule severity `ERROR` | `semgrep-results.sarif` |
| 🏗️ IaC | **Checkov** + `terraform validate` | changes to `*.tf` / `*.tfvars` | configured policy checks fail | `checkov-report.json` |
| 📦 Container | **Trivy** (`trivy-action`) | changes to `app/**` / `Dockerfile` | `CRITICAL` or `HIGH` CVEs in image | `trivy-report.json` |

## Custom Semgrep Rules

Most engineers *consume* security rules — this pipeline ships **hand-authored** ones:

| Rule ID | Detects | Languages | Severity |
|---|---|---|---|
| `hardcoded-password` | `password = "..."` literals in source | Python, JavaScript | ERROR |
| `python-eval` | any `eval($X)` call — code injection vector | Python | ERROR |
| `sensitive-logging` | `console.log(...)` that may leak sensitive data | JavaScript | WARNING |

Rules live in `policies/semgrep-rules/` as version-controlled policy: they are reviewed in PRs like any other code, and `semgrep-action` runs them with SARIF output so findings flow into standard tooling.

## Policy as Code — With Governed Exceptions

IaC policy is enforced by Checkov using `policies/checkov-config/checkov.yaml` (S3 versioning, no public bucket reads), and deviations are handled the way real security teams do — **documented, time-boxed waivers**, not silent skips:

```yaml
# policies/exceptions/exceptions.yaml
exceptions:
  - id: CKV_AWS_23
    resource: aws_s3_bucket.example
    reason: "Temporary public access required for testing"
    expires: "2026-12-31"      # the waiver has an expiry date
```

Every exception carries a **reason** and an **expiry** — the audit trail is in the repo, so "why is this still public?" has a dated answer.

## Pre-Commit: Defense in Depth Before the Push

`scripts/pre-commit-hook.sh` runs four local checks so most issues never reach the remote at all:

1. **Gitleaks** (`detect --redact`) — full secret scan of the working tree
2. **TruffleHog** (`filesystem --directory terraform`) — second scanner over IaC paths
3. **Terraform validate** — catches broken HCL before CI does
4. **Custom pattern checks** — grep signatures for AWS access keys (`AKIA…`), `password =`, and `secret/token =` assignments

Tools are skipped gracefully when not installed locally, so contributors aren't blocked by their environment — the CI gates remain the source of truth.

## PR Feedback Automation

`scripts/scan-results-parser.sh` turns raw scanner output into a human-readable verdict:

- Aggregates Gitleaks JSON (leak count) and Semgrep SARIF (`error`-level findings) with `jq`
- Builds a ✅/❌/⚠️ summary per gate
- Posts it as a comment on the pull request via the GitHub API
- Runs with `if: always()` — so even a failing pipeline still leaves its report on the PR

Scan artifacts (`gitleaks-report.json`, `semgrep-results.sarif`) are uploaded on every run for review.

## Repository Structure

```text
secure-cicd-pipeline/
├── .github/workflows/
│   ├── security-scan.yml        # Gitleaks + Semgrep + PR comment bot
│   ├── terraform-check.yml      # tf validate + Checkov policy checks
│   └── container-scan.yml       # Docker build + Trivy (path-filtered)
├── policies/
│   ├── semgrep-rules/           # hand-authored SAST rules
│   ├── checkov-config/          # IaC policy: which checks to enforce
│   └── exceptions/              # time-boxed, documented waivers
├── scripts/
│   ├── pre-commit-hook.sh       # 4-layer local gate
│   └── scan-results-parser.sh   # scanner output → PR comment
├── terraform/                   # IaC scanned by the Checkov gate
├── .pre-commit-config.yaml      # gitleaks pre-commit hook
└── secrets-example.txt          # test fixture for secret-detection demos
```

## Proof: Pipeline in Action

![Security gates passing on a pull request](./docs/workflows-passed.png)


## Running It Locally

```bash
# pre-commit layer
pip install pre-commit && pre-commit install
pre-commit run --all-files          # or run scripts/pre-commit-hook.sh directly

# individual gates
gitleaks detect --source . --redact
semgrep scan --config policies/semgrep-rules/ --severity ERROR
checkov -d terraform/ --config-file policies/checkov-config/checkov.yaml
```

## Skills Demonstrated

- **DevSecOps engineering** — security embedded at commit, PR, and container layers
- **Detection rule authoring** — custom Semgrep rules, not just tool defaults
- **Policy as code** — enforceable IaC policy with a governed, expiring exception process
- **CI/CD automation** — path-filtered workflows, SARIF/JSON reporting, artifact uploads
- **Developer experience** — fail-loud gates that still communicate: the PR comment bot reports *what* failed, not just *that* it failed

