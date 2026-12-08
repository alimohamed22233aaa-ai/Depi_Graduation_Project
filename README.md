# Automated E-Commerce Deployment Platform

**Zero-downtime delivery on AWS, fully automated.**
Digital Egypt Pioneers Initiative (DEPI) · DevOps Engineer Track · Graduation Project

A 13-image, five-language microservices shop delivered through **CI/CD, GitOps and Infrastructure as Code on AWS EKS**.
The focus of this project is the **delivery platform**, not the shop itself: we took Google's [Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo) (Apache 2.0), added two services of our own (`searchservice`, `ordersservice`) and built everything around it: images, pipeline, infrastructure, GitOps and observability.

![Project roadmap](docs/roadmap.jpeg)

---

## Table of Contents

- [Why this project](#why-this-project)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Repository layout](#repository-layout)
- [Microservices](#microservices)
- [Getting started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [1. Provision the infrastructure](#1-provision-the-infrastructure)
  - [2. Configure AWS CLI and kubeconfig](#2-configure-aws-cli-and-kubeconfig)
  - [3. Create the orders database secret](#3-create-the-orders-database-secret)
  - [4. Access Argo CD and Grafana](#4-access-argo-cd-and-grafana)
  - [5. Open the shop](#5-open-the-shop)
- [CI/CD pipeline](#cicd-pipeline)
- [Security gates](#security-gates)
- [Kubernetes and Helm](#kubernetes-and-helm)
- [Monitoring](#monitoring)
- [Teardown](#teardown)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Team](#team)
- [License and credits](#license-and-credits)

---

## Why this project

| Problem | Our answer |
| --- | --- |
| Downtime costs revenue | Rolling updates with `maxUnavailable: 0`, HPA, health probes |
| Manual releases are slow and risky | One commit triggers test, scan, build, push, tag bump and Argo CD sync |
| 12 services x 5 languages = many moving parts | One Helm chart generates every Deployment, Service and HPA |
| Secrets and vulnerable images slip through manual checks | Gitleaks and Trivy sit inside the pipeline and can block it |

## Architecture

```mermaid
flowchart LR
    U[Users] --> ALB[AWS ALB<br/>Ingress class: alb]
    ALB -->|/| FE[frontend]
    ALB -->|/search| SS[searchservice]
    ALB -->|/api/orders| OS[ordersservice]
    FE -->|gRPC| BE[catalog, cart, currency,<br/>recommendation, shipping,<br/>checkout, payment, email, ad]
    BE --> REDIS[(ElastiCache Redis<br/>cart)]
    BE -->|REST POST| OS
    OS --> RDS[(RDS PostgreSQL)]
```

**Request path:** traffic enters through the ALB. `/` goes to `frontend`, `/search` to `searchservice`, `/api/orders` to `ordersservice`. The frontend fans out over gRPC to the backend services. Cart state lives in ElastiCache Redis; finished orders are written to RDS PostgreSQL through `ordersservice` (best effort, 2 s timeout, so checkout never fails because of it).

**Delivery path:**

```mermaid
flowchart LR
    A[Commit to main] --> B[CI gates<br/>tests, Sonar, Gitleaks]
    B --> C[Build x13 + Trivy<br/>push to ECR, tag = short SHA]
    C --> D[Tag-bump PR<br/>values-dev.yaml, auto-merge]
    D --> E[Argo CD sync]
    E --> F[EKS]
```

**AWS infrastructure** (region `us-east-1`): multi-AZ VPC (3 public + 3 private subnets, 3 NAT gateways), EKS with a managed node group in private subnets, ElastiCache Redis (TLS), RDS PostgreSQL, 13 private ECR repositories, and an S3 bucket for Terraform remote state.

## Tech stack

| Area | Tools |
| --- | --- |
| CI/CD | GitHub Actions, Amazon ECR |
| Containers | Docker (distroless / alpine, multi-stage) |
| Orchestration | Kubernetes (EKS), Helm, HPA |
| IaC and config | Terraform, Ansible |
| GitOps | Argo CD (app-of-apps) |
| Data | PostgreSQL (RDS), Redis (ElastiCache) |
| Observability | Prometheus, Grafana, Loki, Alloy, metrics-server |
| Security | Gitleaks, SonarCloud, Trivy |
| Languages | Go, C#, Node.js, Python, Java |

## Repository layout

```text
.
├── .github/workflows/
│   ├── ci.yml            # test, scan, build, push, tag bump
│   └── infra.yml         # manual: terraform plan/apply/destroy + Ansible hand-off
├── terraform/
│   ├── dev/              # root stack (main.tf, backend.tf, github-oidc.tf)
│   └── modules/          # networking, eks, data-layer, ecr
├── ansible/              # playbook.yml, roles: kubeconfig, argocd
├── argo-cd/              # root-app + child applications (shop, prometheus, loki, alloy)
├── helm/depi-shop/       # Helm chart (values.yaml, values-dev.yaml)
├── src/                  # 13 services, one Dockerfile each
├── protos/               # gRPC definitions
├── docker-compose.yml    # local run, only frontend :8080 exposed
└── docs/
```

> Adjust folder names above if your repository differs slightly.

## Microservices

| Service | Language | Port | Protocol | Responsibility |
| --- | --- | --- | --- | --- |
| frontend | Go | 8080 | HTTP | Web UI, calls all backends |
| productcatalogservice | Go | 3550 | gRPC | Product list |
| cartservice | C# (.NET) | 7070 | gRPC | Cart in Redis |
| checkoutservice | Go | 5050 | gRPC | Orchestrates the order |
| paymentservice | Node.js | 50051 | gRPC | Mock payment |
| shippingservice | Go | 50051 | gRPC | Quote and tracking id |
| emailservice | Python | 8080 | gRPC | Mock confirmation |
| currencyservice | Node.js | 7000 | gRPC | Currency conversion |
| recommendationservice | Python | 8080 | gRPC | Recommended products |
| adservice | Java | 9555 | gRPC | Contextual ads |
| **searchservice** (ours) | Python / Flask | 8080 | REST | Product search |
| **ordersservice** (ours) | Python / Flask | 8080 | REST | Orders stored in PostgreSQL |
| loadgenerator | Python / Locust | 8089 | HTTP | Traffic (disabled in Helm) |

---

## Getting started

### Prerequisites

- An AWS account and an IAM user with an access key (the same identity that provisions the cluster is the easiest one to use locally, see [Troubleshooting](#troubleshooting))
- [AWS CLI v2](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html), [`kubectl`](https://kubernetes.io/docs/tasks/tools/), `python3`
- Repository access to run GitHub Actions workflows
- Repository secrets configured (AWS keys for `infra.yml`, plus the tokens `ci.yml` needs for SonarCloud and the tag-bump PR; check the workflow files for the exact names)

### 1. Provision the infrastructure

Terraform and Ansible run from one manual workflow, not from your laptop.

1. Go to **GitHub → Actions → `infra.yml` → Run workflow**.
2. Choose `action = apply`.
3. The workflow runs: `terraform init` → `validate` → `plan` → `apply -auto-approve` → **Ansible**.
4. Ansible (on the runner) bootstraps the cluster: it writes a kubeconfig, installs Argo CD, waits for `argocd-server` (up to 300 s) and applies the `root-app`. From this point Argo CD deploys the shop and the monitoring stack from Git.

Terraform creates: VPC, EKS (+ metrics-server add-on, IRSA), RDS PostgreSQL, ElastiCache Redis, 13 ECR repositories and the `github-actions-ecr-role` OIDC role.

Wait until the workflow is green before continuing.

### 2. Configure AWS CLI and kubeconfig

Ansible's kubeconfig lives on the CI runner, so you need your own locally.

```bash
# 1) Enter your access keys
aws configure
#   AWS Access Key ID:     <your key>
#   AWS Secret Access Key: <your secret>
#   Default region name:   us-east-1
#   Default output format: json

# 2) Find the cluster name
aws eks list-clusters --region us-east-1

# 3) Point kubectl at the EKS cluster
aws eks update-kubeconfig --region us-east-1 --name <cluster-name>

# 4) Verify
kubectl get nodes
kubectl get ns        # expect: argocd, monitoring, alloy, online-boutique ...
```

### 3. Create the orders database secret

`ordersservice` reads its database URL from a Secret named `orders-db-secret` in the `online-boutique` namespace (referenced in the Helm values as `ordersDb.existingSecret`).

Terraform lets AWS manage the RDS master password in Secrets Manager, so get it from there:

```bash
# RDS endpoint (printed by Terraform)
cd terraform/dev
terraform init
terraform output -raw postgres_endpoint

# Master password
SECRET_ARN=$(aws rds describe-db-instances --region us-east-1 \
  --query 'DBInstances[?DBName==`onlineboutique`].MasterUserSecret.SecretArn' --output text)
aws secretsmanager get-secret-value --region us-east-1 \
  --secret-id "$SECRET_ARN" --query SecretString --output text
```

Then create the secret (user `boutique_admin`, database `onlineboutique`):

```bash
kubectl create secret generic orders-db-secret -n online-boutique \
  --from-literal=DATABASE_URL='postgresql://boutique_admin:<PASSWORD>@<RDS_ENDPOINT>:5432/onlineboutique'
```

> The `online-boutique` namespace is created automatically by Argo CD (`CreateNamespace`), so wait until the app has synced before running this. If the password has special characters, URL-encode them. If your chart expects a different key than `DATABASE_URL`, change it in the command.

### 4. Access Argo CD and Grafana

Both UIs are `ClusterIP` services, so use `kubectl port-forward`. Run each in its own terminal (or add `&`).

**Argo CD** (namespace `argocd`)

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
# open https://localhost:8080  (accept the self-signed certificate)

# user: admin
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

You should see `root-app`, `online-boutique-dev`, `prometheus`, `loki` and `alloy` as **Synced / Healthy**.

**Grafana** (namespace `monitoring`, bundled with kube-prometheus-stack)

```bash
# find the exact service name (it depends on the Helm release name)
kubectl get svc -n monitoring | grep grafana

kubectl port-forward -n monitoring svc/<grafana-service-name> 3000:80
# open http://localhost:3000

# user: admin
# password
kubectl get secret -n monitoring -l app.kubernetes.io/name=grafana \
  -o jsonpath="{.items[0].data.admin-password}" | base64 -d; echo
```

In Grafana, Prometheus is the metrics data source; add Loki (`http://loki.monitoring:3100` or the service shown by `kubectl get svc -n monitoring`) to browse logs from Alloy.

### 5. Open the shop

```bash
kubectl get ingress -n online-boutique
# open the ADDRESS (ALB DNS name) in a browser; it can take a few minutes to become ready
```

---

## CI/CD pipeline

`ci.yml` runs on push and pull request to `main` (`paths-ignore: helm/**` so the tag-bump commit does not retrigger it). Build and push run on **push only**.

1. **Tests x5 stacks**, in parallel: Python (`pytest --cov`), Go (`go test -coverprofile`), Node.js (`npm run test:coverage`), Java (Gradle + JaCoCo), .NET (`dotnet test`). 12 of 13 services have unit tests.
2. **SonarCloud**: one aggregated scan from the coverage artifacts (cartservice is scanned separately).
3. **Gitleaks**: full git history. A failure stops the image build.
4. **Build x13**: Docker build, **Trivy** config scan and image scan, then push to ECR with the **short commit SHA** as tag.
5. **Tag bump**: a PR that changes `image.tag` in `helm/depi-shop/values-dev.yaml` is opened and auto-merged.
6. **Argo CD** notices the merge and syncs EKS.

CI authenticates to AWS with **GitHub OIDC** (no long-lived keys): the job exchanges an OIDC token for temporary credentials on `github-actions-ecr-role`, which can only push to `online-boutique/*` repositories.

`infra.yml` is separate and manual (`workflow_dispatch`: plan, apply, destroy).

## Security gates

| Control | Behaviour |
| --- | --- |
| Gitleaks (full history) | **Gates** the image build |
| Trivy image scan (OS, CRITICAL, unfixed ignored) | **Blocks** the push |
| Trivy Dockerfile config scan (HIGH, CRITICAL) | Informational |
| SonarCloud | Reports only; quality gate not enforced yet |
| ECR | Immutable tags, scan on push, AES256, lifecycle policy |
| `.trivyignore` | 2 CVEs explicitly accepted |

## Kubernetes and Helm

One chart, `helm/depi-shop` (v0.1.0), loops over the `services` list in `values.yaml`. Add or change a service by editing values, not templates. `values-dev.yaml` holds the environment settings (ECR image, Redis address, DB secret).

Every Deployment gets:

- Rolling update with `maxSurge: 1`, `maxUnavailable: 0`
- Readiness and liveness probes (gRPC, HTTP or TCP per service)
- Resource requests (default 50m CPU / 64Mi) with per-service overrides
- Security context: no privilege escalation, all capabilities dropped
- **HPA** at 70% CPU: `frontend` 2 to 5 pods, others 1 to 3 (dev override: frontend 1 to 3). Disable globally with `autoscaling.enabled=false`.

## Monitoring

- **Metrics:** kube-prometheus-stack (Prometheus + Grafana), metrics-server for HPA. `searchservice` and `ordersservice` expose `/metrics` via `prometheus-flask-exporter`.
- **Logs:** Alloy discovers pods and ships logs to Loki (single binary).
- All three are deployed as Argo CD applications from `argo-cd/`.

## Teardown

To avoid AWS costs after a demo: **Actions → `infra.yml` → Run workflow → `action = destroy`**.
RDS is configured with `deletion_protection = false` and `skip_final_snapshot = true` so teardown is clean (dev settings only).

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| `kubectl` says `You must be logged in to the server (Unauthorized)` | Your IAM identity is not mapped to the cluster. Use the same IAM user whose keys `infra.yml` used, or add an EKS access entry for your user. |
| `ordersservice` in `CreateContainerConfigError` | `orders-db-secret` is missing or in the wrong namespace. Create it in `online-boutique` (step 3). |
| `ordersservice` cannot connect | Check the endpoint, the URL-encoded password, and try `?sslmode=require`. |
| Argo CD UI does not open | Use `https://`, and make sure the port-forward terminal is still running. |
| Ingress has no ADDRESS | The AWS Load Balancer Controller is installed outside Terraform; check it is running in `kube-system`. |
| Argo CD shows `OutOfSync` after a manual `kubectl` change | Expected: `selfHeal` reverts it. Change Git instead. |

## Known limitations

Honest list of what is still open:

- SonarCloud quality gate is not enforced.
- `infra.yml` still uses stored AWS access keys (`ci.yml` already uses OIDC).
- Rollback is a `git revert` of the tag-bump commit; there is no automated failed-release detection.
- Loki stores data on `emptyDir`, so logs are lost on restart.
- No custom Grafana dashboards or alert rules yet.
- Nginx ingress and auto-rollback appear on the roadmap diagram but are not implemented (we use the AWS ALB).
- Dev sizing: single-node Redis and single-instance RDS.

## Team

| Member | Role |
| --- | --- |
| Ahmed Mahmoud | Ansible |
| Ali Mohamed | CI/CD pipeline |
| Mohamed Hassan | Kubernetes |
| Nouran Salm | Terraform |
| Marwan Esam | Docker |
| Abdelrahman Owais | Monitoring |

## License and credits

Built on [Google Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo), licensed under Apache 2.0. `searchservice`, `ordersservice` and all DevOps code (Terraform, Ansible, Helm, Argo CD, CI/CD) are ours.

Repository: <https://github.com/alimohamed22233aaa-ai/Depi_Graduation_Project>