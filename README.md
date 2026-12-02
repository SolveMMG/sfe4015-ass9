# SFE4015 Week 9 — GitOps with ArgoCD

Kubernetes manifests in `k8s/` are the single source of truth for the `web`
application running in a local minikube cluster. ArgoCD watches this repository
and reconciles the cluster to match whatever is committed here.

## Contents

| Path | Purpose |
| --- | --- |
| `k8s/deployment.yaml` | `web` Deployment (nginx) |
| `k8s/service.yaml` | ClusterIP Service fronting the Deployment |
| `argocd/application.yaml` | The ArgoCD Application definition used for this exercise |
| `docs/push-vs-pull-gitops.md` | Written comparison of push-based and pull-based GitOps |

## How changes reach the cluster

Commit to `main` → ArgoCD detects the new revision → ArgoCD applies it.
No `kubectl apply` is run against the cluster by hand.
