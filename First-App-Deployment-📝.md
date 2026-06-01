# Topic 3: Your First App Deployment 🚀

## What is an ArgoCD Application?

An ArgoCD Application is a Kubernetes Custom Resource (CRD).
It defines WHERE to get manifests (Git) and WHERE to deploy them (cluster).

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/your-org/your-repo
    targetRevision: HEAD
    path: manifests/guestbook
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## App Status States

| Status | Meaning |
|--------|---------|
| **OutOfSync** | Git has changes not yet in cluster |
| **Synced** | Cluster matches Git state exactly |
| **Healthy** | All pods running correctly |
| **Progressing** | Deployment in progress |
| **Degraded** | Something is wrong |
| **Missing** | Resources not found in cluster |

## How ArgoCD Deploys an App

```
1. argocd-server receives CREATE request
2. Creates Application CR in etcd via API Server
3. argocd-application-controller detects new app
4. argocd-repo-server clones Git repo
5. Renders manifests (YAML/Helm/Kustomize)
6. app-controller applies to cluster via API Server
7. Kubernetes Scheduler picks nodes
8. kubelet pulls image and starts pods
9. argocd-server shows Healthy + Synced in UI
```

## ArgoCD ↔ Kubernetes Interaction

```
ArgoCD talks to ONE thing: Kubernetes API Server
It NEVER talks directly to:
❌ etcd
❌ Scheduler
❌ kubelet
❌ kube-proxy

Everything goes through API Server!
```

## Useful CLI Commands

```bash
# Create an app
argocd app create guestbook \
  --repo https://github.com/your-org/argocd-apps \
  --path manifests/guestbook \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default

# List all apps
argocd app list

# Sync an app
argocd app sync argocd/guestbook

# Check app details
argocd app get argocd/guestbook

# See diff between Git and cluster
argocd app diff argocd/guestbook

# See sync history
argocd app history argocd/guestbook

# Delete app and all resources
argocd app delete argocd/guestbook --cascade
```

## GitOps CRUD Operations

| Operation | GitOps Way | Why NOT kubectl |
|-----------|-----------|-----------------|
| Create resource | Add YAML to Git | selfHeal reverts kubectl |
| Update resource | Edit YAML in Git | selfHeal reverts kubectl |
| Delete resource | Remove YAML from Git | selfHeal recreates it! |
| Read resource | kubectl get/describe | Read-only is always OK |

## Key Lesson: Delete Resources via Git!

```
WRONG:
kubectl delete deployment myapp
→ selfHeal recreates it immediately!

CORRECT:
Remove manifests/myapp/deployment.yaml from Git
→ ArgoCD prune deletes from cluster
→ Clean deletion with Git audit trail ✅
```

## ARM64 Considerations

```
Running on Raspberry Pi (ARM64)?
Always verify image supports ARM64:

docker manifest inspect nginx:alpine | grep -i arch

Common ARM64 compatible images:
✅ nginx:alpine
✅ node:18-alpine
✅ python:3.11-alpine
✅ redis:alpine

NOT ARM64 compatible (example):
❌ gcr.io/heptio-images/ks-guestbook-demo:0.2
```

## Links
- [Topic 2 - Installation](Topic-2-Installation)
- [Topic 4 - App of Apps](Topic-4-App-of-Apps)
- [Home](Home)