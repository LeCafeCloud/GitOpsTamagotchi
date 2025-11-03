# GitOps Tamagotchi

A virtual tamagotchi that feeds on Git activity (commits, PRs, deployments).  
The more your project follows GitOps best practices, the higher its health score.

---

## Goal

Build a **stateless web application** (microservice) that demonstrates GitOps principles.  
The Tamagotchi observes one or several GitHub repositories and adjusts its score based on measurable GitOps signals.

> These are only example ideas and guidelines.  
> Your team is free to design, implement, and interpret the concept however you want.

---

## Technical Requirements

- **Architecture**: stateless web microservice  
- **GitOps approach**: *pull-based* like Argo CD or Flux (the runtime **pulls** the desired state from Git and **reconciles** it, never pushes changes directly)  
- **Stack**: your choice  
  - Backend: `FastAPI / Go / Rust / ...`  
  - Frontend: `React / Svelte / HTMX / ...`  
  - Infra: `Kubernetes / Docker Compose`, Cloud: `AWS / GCP / Azure`  
- **CI/CD**: GitHub Actions (or equivalent) + declarative deployment via manifests/IaC stored in Git

---

## Expected Features

- GitHub integration (OAuth or Webhooks)  
- Event collection: commits, PRs, CI checks, tags/releases  
- GitOps integration (Argo CD / Flux): read app status (`Synced`, `OutOfSync`, `Healthy`, `Degraded`)  
- Compute a **health score** and display it on a live web dashboard or animation  
- Optional: notifications (Slack/Discord), metrics export (Prometheus)

---

## Guidelines (for project contributors)

1. **Conventional commits**: `feat:`, `fix:`, `docs:`, `refactor:`, `chore:`, `test:`, `ci:`, `build:`, `revert:`  
2. **Small, frequent PRs**: target < 300 lines; avoid large monolithic PRs  
3. **Mandatory reviews**: at least one reviewer, no auto-merge without approval  
4. **Quality**: linting + formatting + unit/integration tests in CI, defined coverage threshold  
5. **Versioning**: SemVer via annotated tags, automatic changelog generation  
6. **Security**: dependency/container scans, secret detection (gitleaks/trufflehog)  
7. **Traceability**: link PRs to issues, clear PR templates  
8. **GitOps by default**: all infra and app changes must go through Git and a declarative pipeline, no manual production changes

---

## GitOps concepts used by the Tamagotchi for scoring

> The Tamagotchi does not enforce these rules. It **observes** them and adjusts its score accordingly.  
> Teams are encouraged to invent their own rules, weights, or reactions.

### Positive events
- **Conventional commit** (`feat|fix|docs|refactor|test|ci|build`): **+1** per commit  
- **PR < 300 lines** merged in < 48h with review: **+5**  
- **CI green** on `main`: **+3**  
- **SemVer tag** (`vX.Y.Z`) published: **+4**  
- **GitOps sync OK** (`Synced` + `Healthy`): **+4**  
- **Test coverage increase** compared to last release: **+2**  
- **Clean security scans** (no secrets or critical vulnerabilities): **+2**

### Neutral or controlled events
- PR between 300–800 lines with review and tests: **+2**  
- Hotfix PR with test added: **+2**

### Negative events
- **PR > 800 lines**: **−5**  
- **PR merged without review**: **−8**  
- **Direct commit to `main`** (bypassing protection): **−10**  
- **CI red** on `main`: **−6**  
- **Drift detected** (`OutOfSync` > 30min): **−8**  
- **Secret detected in Git**: **−15**  
- **Rollback without revert or tag**: **−5**  
- **PR cycle time > 7 days**: **−4**

### Decay (entropy)
- **Inactivity**: −1 per day without a commit on `main`  
- **No release**: −3 per week without a SemVer tag

### Health states
- 80–100: excellent  
- 60–79: good  
- 40–59: fragile  
- 20–39: sick  
- 0–19: critical

---

## Data Sources

- GitHub webhooks: `push`, `pull_request`, `check_run`, `release`  
- CI APIs: job/test/coverage results  
- Argo CD or Flux API: `Synced`, `OutOfSync`, `Healthy`, `Degraded`, reconciliation timestamps  
- Scanners: linting, SCA, secrets, vulnerabilities

---

## Deliverables

- Public GitHub repository containing  
  - Source code (frontend + backend)  
  - CI/CD pipelines and GitOps manifests  
  - IaC (Terraform/Pulumi/Helm/Kubernetes) for the target environment  
  - Local setup and deployment documentation  
- Publicly accessible web application (URL)

---

> **Note**  
> These ideas are provided as inspiration.  
> Feel free to innovate, extend, simplify, or completely reinvent the concept.
