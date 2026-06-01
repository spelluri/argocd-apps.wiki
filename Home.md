# ArgoCD Learning Journey 🚀

Complete hands-on learning of ArgoCD and GitOps
on a 3-node Raspberry Pi Kubernetes cluster.

## 🏠 My Setup

| Component | Details |
|-----------|---------|
| Hardware | 3x Raspberry Pi (ARM64) |
| OS | Debian 13 (trixie) |
| Kubernetes | k3s v1.34.5 |
| ArgoCD | v3.4.2 |
| GitOps Repo | [argocd-apps](https://github.com/spelluri/argocd-apps) |
| App Repo | [gitops-nodeapp](https://github.com/spelluri/gitops-nodeapp) |

## 📚 Topics

| Topic | Status | Summary |
|-------|--------|---------|
| [Topic 1 - GitOps Concepts](Topic-1-GitOps-Concepts) | ✅ Done | Pull model, drift, desired state |
| [Topic 2 - Installation](Topic-2-Installation) | ✅ Done | k3s, ArgoCD, access setup |
| [Topic 3 - First App](Topic-3-First-App) | ✅ Done | Application CRD, sync, health |
| [Topic 4 - App of Apps](Topic-4-App-of-Apps) | ✅ Done | Parent/child apps, two-repo pattern |
| [Topic 5 - Sync Policies](Topic-5-Sync-Policies) | ✅ Done | Manual/auto/selfHeal experiments |
| [Topic 6 - Helm & Kustomize](Topic-6-Helm-Kustomize) | ✅ Done | Charts, values, overlays, Node.js app |
| Topic 7 - RBAC | ⏳ Next | Projects, roles, multi-tenancy |
| Topic 8 - ApplicationSets | ⏳ Pending | Generators, templates |
| Topic 9 - Secrets | ⏳ Pending | Sealed secrets, Vault |
| Topic 10 - CI/CD + Hooks | ⏳ Pending | GitHub Actions, sync hooks |
| Topic 11 - Monitoring | ⏳ Pending | Notifications, Prometheus |
| Topic 12 - HA & DR | ⏳ Pending | High availability |

## 🔑 Access Setup

```bash
# SSH tunnel from Windows (keep PowerShell open)
ssh -L 9999:localhost:31593 <YOUR-USERNAME>@<YOUR-HOSTNAME> -N

# Browser
http://localhost:9999
```

## 🗂️ Quick Commands

```bash
# Check cluster health
kubectl get nodes
kubectl get pods -n argocd

# Check all apps
argocd app list

# Force sync
argocd app sync root-app --force

# Check diff
argocd app diff argocd/guestbook

# Check sync policy
kubectl get application <name> -n argocd \
  -o jsonpath='{.spec.syncPolicy}' | python3 -m json.tool
```

## 📝 Published Articles

- [ArgoCD Architecture Deep Dive](https://medium.com) 
- [Sync Policies Experiments](https://medium.com)

## 🔗 Related Repos

- [argocd-apps](https://github.com/spelluri/argocd-apps) — GitOps config
- [gitops-nodeapp](https://github.com/spelluri/gitops-nodeapp) — Node.js app