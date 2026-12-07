<div align="center">

<img src="docs/assets/logo.svg" alt="n8n-runner deploy logo" width="120">

# n8n-runner — Production Kubernetes Deploy

**Container to Helm to Kubernetes, behind a DevSecOps gate, proven at $0.**

Production-ready deployment for a self-hosted **n8n + ffmpeg** runner: Helm chart, full DevSecOps CI<br />
pipeline, and cloud-ready Terraform IaC — proven end-to-end at **$0** (local `kind`, no cloud spend).

[![ci](https://img.shields.io/github/actions/workflow/status/VMG-Emjan/devops-n8n-k8s-deploy/ci.yml?branch=main&style=flat-square&label=ci)](https://github.com/VMG-Emjan/devops-n8n-k8s-deploy/actions/workflows/ci.yml)
[![Helm chart](https://img.shields.io/badge/Helm-n8n--runner-0f1689?style=flat-square&logo=helm&logoColor=white)](charts/n8n-runner)
[![Terraform](https://img.shields.io/badge/Terraform-EKS%20%2B%20ECR%2C%20plan--only-7b42bc?style=flat-square&logo=terraform&logoColor=white)](infra/terraform)
[![Cost](https://img.shields.io/badge/proof%20cost-%240-2ea44f?style=flat-square)](docs/evidence/README.md)

<a href="#get-started"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="docs/production-deployment.md"><img alt="Production guide" src="https://img.shields.io/badge/Production%20guide-24292f?style=for-the-badge" height="40"></a> <a href="docs/evidence/README.md"><img alt="Evidence" src="https://img.shields.io/badge/Evidence-24292f?style=for-the-badge" height="40"></a>

<br />

<img src="docs/assets/hero.svg" alt="The n8n + ffmpeg image is built and pushed to GHCR, passes a CI gate of Semgrep, gitleaks, tfsec, Trivy, Syft and Conftest/OPA, and is installed with Helm on kind in CI, with an EKS plan in Terraform." width="1000" />

<sub>One image, one chart, one gate in front of the cluster.</sub>

<img src="docs/assets/readme/screen-ci.jpg" alt="GitHub Actions run 29726853896 of ci.yml: all eight jobs green, build and helm-policy feeding local-k8s, total 7m 20s." width="1000" />

<sub>Real GitHub Actions run of this repo: 8 of 8 jobs green (build, helm-policy, local-k8s, sast, secret-scan, iac-scan, gpu-smoke, terraform).</sub>

</div>

## Why this exists

Demonstrates **cloud deploy / production plumbing**: container → Helm → Kubernetes, with a DevSecOps
gate and IaC. Not demoware — every claim has a reproducible artifact (see [`docs/evidence/`](docs/evidence/README.md)).

## Stack

| Layer | Tool |
|-------|------|
| Workload | self-hosted n8n + ffmpeg/ffprobe ([`n8n-ffmpeg/Dockerfile`](n8n-ffmpeg/Dockerfile)) |
| Packaging | Helm ([`charts/n8n-runner`](charts/n8n-runner)) — image tag parametric |
| Registry | GHCR |
| CI/CD | GitHub Actions ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) |
| DevSecOps | Semgrep · gitleaks · tfsec · Trivy · Syft SBOM · Conftest/OPA policy gate |
| IaC | Terraform EKS + ECR ([`infra/terraform`](infra/terraform)) — plan-only |
| Runtime proof | local `kind` ([`scripts/local-deploy.sh`](scripts/local-deploy.sh)) |

There is also a [`charts/vllm-serving`](charts/vllm-serving) chart and a [GPU serving add-on](gpu-serving/README.md).

## Get started

### Quick start ($0)

```bash
scripts/local-deploy.sh   # build → kind → deploy → health → rollback → destroy
```

You need Docker, `kind`, `kubectl` and `helm` on the machine. Nothing is created in a cloud account.

## Showcases

### A DevSecOps gate on every push

<img src="docs/assets/readme/gate.svg" alt="The ci.yml jobs: build, sast, secret-scan, iac-scan, helm-policy, terraform, gpu-smoke and local-k8s; run 29726853896 was 8 of 8 green." width="800" />

<img src="docs/assets/readme/screen-ci.jpg" alt="The same GitHub Actions run page showing every job green." width="800" />

<sub>Real run page on GitHub. The job logs of this run have expired, so the job list is the proof that remains.</sub>

### Deploy, health-check and roll back on kind

<img src="docs/assets/readme/kind.svg" alt="scripts/local-deploy.sh builds the image, creates a kind cluster, installs the chart, waits for /healthz, rolls back and deletes the cluster." width="800" />

The same cycle runs in the `local-k8s` CI job (green in the run above). Recorded results — pod `1/1 Running`,
`helm rollback` to revision 2, `/healthz` HTTP 200 — are listed in the [evidence table](docs/evidence/README.md).

### Cloud-ready, plan-only Terraform

<img src="docs/assets/readme/terraform.svg" alt="infra/terraform defines EKS and ECR, infra/oidc-bootstrap sets up GitHub OIDC; the recorded plan was 55 to add, 0 to change, 0 to destroy." width="800" />

## How it works

Architecture, pipeline stages and secrets handling: [production deployment guide](docs/production-deployment.md).
Kubernetes hardening rules the chart must pass: [`policy/kubernetes.rego`](policy/kubernetes.rego).

## Quality

- CI workflow [`ci.yml`](.github/workflows/ci.yml) with eight jobs; the latest run on `main` is green.
- Claim-by-claim evidence: [`docs/evidence/README.md`](docs/evidence/README.md).

## Going live

Opt-in and billable. See [docs/production-deployment.md](docs/production-deployment.md#going-live).
`terraform apply` → capture live evidence → `terraform destroy`. Est. ~$120/mo if left running.

## Known limitations

- Terraform is plan-only here; nothing was applied to a real cloud account.
- `helm` and `terraform` were not run locally for this README; the proof is the CI run.
- The evidence page links to the repo's earlier name (`n8n-runner-deploy`); GitHub redirects it.

## Documentation

| Page | What is in it |
|---|---|
| [Production deployment](docs/production-deployment.md) | Architecture, CI/CD, secrets, going live |
| [Evidence](docs/evidence/README.md) | Every claim with its artifact |
| [GPU serving](gpu-serving/README.md) | MIG / time-slicing manifests, NIM smoke test |
| [OIDC bootstrap](infra/oidc-bootstrap/README.md) | GitHub OIDC role for Terraform |
