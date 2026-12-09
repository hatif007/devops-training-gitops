# Helm & Argo CD | GitOps Training Project

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white) ![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white) ![GHCR](https://img.shields.io/badge/GHCR-container_registry-24292e?logo=github)

## Overview

A standalone hands-on GitOps training repository demonstrating declarative Kubernetes deployment using Helm and Argo CD. It consumes a Jenkins-versioned container image from GitHub Container Registry (GHCR). The image build pipeline itself is not contained in this repository.

This is separate from my multi-environment [DevOps capstone](https://github.com/hatif007/devops-final-exam-gitops), which uses GitHub Actions and Docker Hub.

```mermaid
flowchart TD
    A[Jenkins-versioned image in GHCR] -->|Image pull| E[Kubernetes Deployment]
    B[Git main: Helm chart and values] --> C[Argo CD Application]
    C -->|Automated reconciliation| E
    E --> F[Three replicas]
    F --> G[ClusterIP Service port 80]
    F --> H[Readiness and liveness checks]
```

## Repository structure

```text
Chart.yaml
values.yaml
application.yaml
.helmignore
templates/
  deployment.yaml
  service.yaml
README.md
```

## Current desired state

The `main` branch configuration observed on December 9, 2026:

| Component | Configuration |
|---|---|
| Image | `ghcr.io/hatif007/devops-training:jenkins-25` |
| Replicas | 3 |
| Container port | 5000 |
| Image pull policy | IfNotPresent |
| Service type | ClusterIP |
| Service port | 80 |
| Service target port | Named container port `http` |
| Readiness probe | HTTP GET `/health` on `http` |
| Liveness probe | HTTP GET `/health` on `http` |
| Argo CD Application | `training-gitops` |
| Namespace | `devops-training-gitops` |

Both probes are rendered by the Deployment template from `values.yaml`. Their successful runtime response has not been verified here. The chart has Deployment and Service templates; other optional values do not by themselves establish that corresponding resources are implemented.

## Argo CD configuration

The [Application manifest](application.yaml) tracks `main` at the root of this repository and enables automated sync, self-healing, pruning and namespace creation. Git acts as the source of desired state, while Argo CD reconciles the configured resources with Kubernetes.

## Branches and version comparison

| Branch | Image tag at review | Notes |
|---|---|---|
| `main` | jenkins-25 | Default branch |
| `feature/initial-helm-chart` | jenkins-25 | Same file contents as main at review |
| `feature/gitops-rollback` | jenkins-25 | Same file contents as main at review |
| `feature/test` | jenkins-17 | Different values.yaml |

The snapshot demonstrates two configured image versions. The branch contents alone do not prove the chronological order or success of a rollback. See the [branch comparison](https://github.com/hatif007/devops-training-gitops/compare/main...feature/test) and [commit history](https://github.com/hatif007/devops-training-gitops/commits/main/) for additional context.

## Render and validate

Prerequisites: Git and Helm.

```bash
git clone https://github.com/hatif007/devops-training-gitops.git
cd devops-training-gitops
helm lint .
helm template training-gitops . --namespace devops-training-gitops
```

## Deploy in a training cluster

Prerequisites: Kubernetes, kubectl, Argo CD installed in namespace `argocd`, repository access and registry access. Confirm the intended context before applying; automated sync can create or update resources.

```bash
kubectl config current-context
kubectl apply -f application.yaml
kubectl get applications -n argocd
kubectl get deployments,pods,services -n devops-training-gitops
```

For an HTTP check, identify the actual Service name with `kubectl get svc` and use port forwarding:

```bash
kubectl port-forward -n devops-training-gitops svc/<service-name> 9095:80
```

From another terminal:

```bash
curl -f http://localhost:9095/health
curl -f http://localhost:9095/
```

These commands are example validation steps; substitute the actual service name and verify the responses in your environment.

## Git-based rollback exercise

The repository contains `jenkins-17` on `feature/test` and `jenkins-25` on `main`. A Git-based rollback procedure would restore a known-good tag in `values.yaml` through a reviewed commit or revert, then let Argo CD reconcile and verify the resulting rollout and health checks.

```mermaid
flowchart LR
    A[Identify known-good image] --> B[Restore tag in Git]
    B --> C[Argo CD sync]
    C --> D[Verify running image and health]
```

No successful live rollback or specific historical revert is claimed from the branch snapshot alone.

## Skills demonstrated

Helm templating, Kubernetes Deployments and Services, container version configuration, health probes, Argo CD Applications, GitOps reconciliation and troubleshooting-oriented validation.

## Next improvements

- Record linked PRs, exact rollback commits and runtime validation evidence.
- Pin the image by digest and define explicit resource requests and limits in the rendered Deployment.
- Add automated Helm and manifest validation for pull requests.
- Document the separate image build pipeline when its source is available.

## Author

**Yoav Barel** — Junior DevOps Engineer candidate | John Bryce DevOps training

[GitHub profile](https://github.com/hatif007)
