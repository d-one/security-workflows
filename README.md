# security-workflows

The central security scan for the `d-one` organization. The plan is in the internal document
"GitHub org security plan: `d-one`".

## What it scans

| Job | Tool | Finds |
| --- | --- | --- |
| baseline files | shell | A missing `.github/dependabot.yml` or gitleaks pre-commit hook |
| secrets | gitleaks 8.30.1 | Secrets in the commits of the PR or the push |
| code | Semgrep CE 1.189.0 (`p/default`, `p/python`) | Insecure code patterns that the PR adds |
| dependencies and config | Trivy 0.77.0 `fs` | HIGH and CRITICAL vulnerabilities with a fix, and misconfigurations in Terraform, Dockerfiles and Kubernetes manifests |
| container images | Trivy 0.77.0 `image` | Vulnerable OS packages in each image built from a tracked `Dockerfile`, and language packages that the fs job does not report |
| workflows | zizmor 1.33.1 (offline) | Unsafe GitHub Actions workflows |
| notebook outputs | Python | Jupyter notebooks that contain cell outputs |
| signed commits | GitHub API | New commits without a verified signature or without an `@d-one.ai` email (bots are exempt) |

## How to use it

Add this file to a repo as `.github/workflows/security-scan.yml`:

```yaml
name: security-scan
on:
  pull_request:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  security-scan:
    uses: d-one/security-workflows/.github/workflows/security-scan.yml@<FULL_SHA> # v0.1.0
```

Later, an org ruleset runs this workflow as a required workflow in all repos. The repo
file is then not necessary.

## Counts

The Trivy jobs count each package and CVE once. A package in `poetry.lock` and in an
exported `requirements.txt` is one finding. The image job does not repeat a language package
that the fs job reports.

## Modes

- Always blocking: secrets (gitleaks), Semgrep `ERROR` findings that the PR adds, a missing
  `dependabot.yml`, and notebooks with outputs.
- Report-only by default: Trivy fs, Trivy image and zizmor. They scan the whole repo, so they
  also report old findings. The signed-commit check is also report-only, until each developer
  has a signing key. Set `with: { blocking: true }` to make them fail too.

A failing job blocks a merge only if a ruleset requires the check.

## Accepted findings

| Tool | File |
| --- | --- |
| gitleaks | `.gitleaksignore` (one fingerprint per line) |
| Semgrep | `.semgrepignore`, or a `# nosemgrep: <rule-id>` comment |
| Trivy | `.trivyignore` |

Give a reason and an expiry date for each entry.

## When gitleaks finds a secret

A secret in a pushed commit is exposed. Rotate the secret. Removal of the commit is not
sufficient, because clones, forks and caches keep it.

## Safety rules

- Each action is pinned to a full commit SHA. Each image is pinned to a digest.
- Each downloaded binary is verified with its SHA-256 checksum.
- The jobs have read-only permissions and get no secrets.
- Do not use Trivy 0.69.4 or the `aquasecurity/trivy-action` tags from March 2026
  (CVE-2026-33634).
