# Topic 4: App of Apps Pattern 🎯

## What is App of Apps?

ONE parent Application manages MULTIPLE child Applications.
Store ArgoCD Application manifests in Git — ArgoCD creates them automatically.

```
YOU create ONE root-app (manually, just once)
         │
         ▼
root-app reads apps/ folder in Git
         │
         ▼
Finds guestbook.yaml, nginx.yaml, nodeapp.yaml...
         │
         ▼
ArgoCD auto-creates all child apps!
         │
         ▼
Each child app deploys its own workloads
```

## Why Use App of Apps?

| Without App of Apps | With App of Apps |
|--------------------|-----------------|
| Create each app manually in UI | Create ONE parent app |
| 10 apps = 10 manual operations | 10 apps = 10 YAML files in Git |
| No audit trail of app creation | Full Git history |
| Hard to replicate environments | Copy folder = new environment |
| Manual syncing required | ArgoCD auto-detects changes |

## The Key Insight

```
ArgoCD Application = Kubernetes CRD

Just like Deployment manages Pods,
Application manages ArgoCD apps!

Store Application YAMLs in Git
→ ArgoCD applies them
→ Child apps auto-created! ✅
```

## Two-Repo Pattern

```
REPO 1: Application Source Code
  └── your app code, Dockerfiles, tests

REPO 2: GitOps Config (argocd-apps)
  └── K8s manifests, ArgoCD apps, Helm charts
```

**Why two repos?**
- Separation of concerns
- Different permissions per team
- Infrastructure changes tracked separately
- CI doesn't rebuild on config changes

## Repository Structure

```
argocd-apps/
├── apps/                    ← ArgoCD Application definitions
│   ├── root-app.yaml        ← parent (manages everything)
│   ├── guestbook.yaml       ← child app
│   └── nodeapp-prod.yaml    ← child app
├── charts/                  ← Custom Helm charts
│   └── myapp/
├── environments/            ← Helm values per environment
│   ├── dev/values.yaml
│   └── prod/values.yaml
└── manifests/               ← Plain K8s manifests
    └── guestbook/
```

## Child App YAML Structure

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: guestbook
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io  ← ensures clean deletion!
spec:
  project: default
  source:
    repoURL: https://github.com/your-org/argocd-apps
    targetRevision: HEAD
    path: manifests/guestbook
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

## Create Root App via CLI

```bash
argocd app create root-app \
  --repo https://github.com/your-org/argocd-apps \
  --path apps \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace argocd \
  --sync-policy automated \
  --auto-prune \
  --self-heal

# Sync immediately
argocd app sync root-app
```

## Adding New App in Future

```
Step 1: Create manifests/newapp/deployment.yaml
Step 2: Create manifests/newapp/service.yaml
Step 3: Create apps/newapp.yaml

→ Git push
→ ArgoCD auto-detects
→ New app created and deployed!
No UI clicks needed! ✅
```

## The Finalizer Explained

```yaml
finalizers:
  - resources-finalizer.argocd.argoproj.io
```

| With Finalizer | Without Finalizer |
|---------------|------------------|
| App deleted → K8s resources deleted ✅ | App deleted → Resources ORPHANED ⚠️ |
| Clean deletion | Resources keep running unmanaged |

## Key Lessons Learned

- Always include finalizer in child app YAML
- Sync policy for child apps must be in Git (not CLI)
- root-app reverts any CLI changes to child apps
- ARM64 images must be verified for Raspberry Pi
- YAML comments use `#` not `←` (invalid characters!)

## Links
- [Topic 3 - First App](Topic-3-First-App)
- [Topic 5 - Sync Policies](Topic-5-Sync-Policies)
- [Home](Home)