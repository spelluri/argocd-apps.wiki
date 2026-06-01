# Topic 5: Sync Policies & Automation 🔄

## The 3 Sync Policies

```yaml
# Policy 1: Manual (default)
syncPolicy: {}

# Policy 2: Automated
syncPolicy:
  automated: {}

# Policy 3: Full GitOps enforcement
syncPolicy:
  automated:
    prune: true
    selfHeal: true
```

## Policy Behavior

| Feature | Manual | Auto (no heal) | Auto + selfHeal |
|---------|--------|---------------|-----------------|
| Syncs on Git change | Only when YOU sync | Yes ✅ | Yes ✅ |
| Recovers deleted resource | Only when YOU sync | Depends | ~4 seconds ✅ |
| Reverts manual kubectl | Never | Never | Always ✅ |
| Best for | Production approval gates | Dev/staging | Full GitOps |

## Sync Options Explained

| Option | YAML | Effect |
|--------|------|--------|
| prune | `prune: true` | Delete resources removed from Git |
| selfHeal | `selfHeal: true` | Revert manual cluster changes |
| CreateNamespace | `CreateNamespace=true` | Auto-create namespace |
| ApplyOutOfSyncOnly | `ApplyOutOfSyncOnly=true` | Only sync changed resources |

## ⚠️ Important CLI Note

```bash
# CLI shows this — MISLEADING!
Sync Policy: Automated (Prune)
# selfHeal not shown but may be active!

# Always verify with:
kubectl get application <name> -n argocd \
  -o jsonpath='{.spec.syncPolicy}' | python3 -m json.tool
```

## Hands-On Experiments

### Experiment 1: Manual Sync + Delete
```
Setup:   syncPolicy: {}
Action:  kubectl delete deployment myapp
Result:  App stays DOWN until YOU manually sync!
         argocd app sync myapp → recovers ✅
```

### Experiment 2: Auto (No selfHeal) + Delete
```
Setup:   automated: {} (no selfHeal)
Action:  kubectl delete deployment myapp
Result:  Stays down UNTIL Git changes!
         Any commit to same repo → triggers sync → recovers
```

### Experiment 3: Repository-Level Polling Discovery 🔍
```
IMPORTANT DISCOVERY:
ArgoCD polls at REPO level, not file level!

When ANY file in repo changes:
→ ArgoCD re-evaluates ALL apps in that repo
→ OutOfSync apps get auto-synced!

Example:
- guestbook deployment deleted (OutOfSync)
- nginx file changed in SAME repo
→ guestbook ALSO recovered! (same repo trigger)

Implication:
- Monorepo: any commit fixes all drifted apps
- For isolation: use separate repos per team
```

### Experiment 4: Auto + selfHeal + Delete
```
Setup:   automated: prune: true, selfHeal: true
Action:  kubectl delete deployment myapp
Result:  3 pods back Running in 4 SECONDS! ✅
         Nobody can keep the app down!
```

### Experiment 5: Sync Policy via Git vs CLI
```
Problem: argocd app set --sync-policy none
         → root-app reverts it within 3 minutes!

Solution: Always change sync policy in Git!
          Edit apps/myapp.yaml → commit → sync root-app
```

## Complete Truth Table

| Scenario | Manual | Auto (no heal) | Auto + selfHeal |
|----------|--------|---------------|-----------------|
| Delete + no Git change | Down ❌ | Down ❌ | Recovers ~4s ✅ |
| Delete + same repo commit | Down ❌ | Recovers ✅ | Recovers ~4s ✅ |
| Delete + different repo | Down ❌ | Down ❌ | Recovers ~4s ✅ |
| Manual kubectl patch | Stays ❌ | Stays ❌ | Reverted ✅ |
| Git change | Waits ⏳ | Auto-syncs ✅ | Auto-syncs ✅ |

## Useful Commands

```bash
# Force immediate sync
argocd app sync argocd/myapp --force

# See diff between Git and cluster
argocd app diff argocd/myapp

# See full sync history
argocd app history argocd/myapp

# Refresh without syncing
argocd app get argocd/myapp --refresh

# Verify actual sync policy
kubectl get application myapp -n argocd \
  -o jsonpath='{.spec.syncPolicy}' | python3 -m json.tool
```

## GitOps Deletion Rules

```
✅ CORRECT: Remove file from Git → prune deletes from cluster
❌ WRONG:   kubectl delete → selfHeal recreates immediately!

Deleting entire app:
argocd app delete myapp --cascade
→ Deletes app AND all K8s resources ✅

argocd app delete myapp (no --cascade)
→ Deletes app but K8s resources stay (orphaned!)
```

## Key Lessons Learned

- selfHeal recovered deleted deployment in just 4 seconds
- Same repo = shared polling (any commit re-evaluates all apps)
- CLI display `Automated (Prune)` hides selfHeal — verify with kubectl
- In App of Apps, ALWAYS change sync policy in Git not CLI
- Delete resources by removing from Git, not kubectl delete
- `argocd app diff` is best debugging tool for OutOfSync

## Links
- [Topic 4 - App of Apps](Topic-4-App-of-Apps)
- [Topic 6 - Helm & Kustomize](Topic-6-Helm-Kustomize)
- [Home](Home)