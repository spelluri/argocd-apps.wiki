# Topic 1: GitOps Concepts 🎯

## What is GitOps?

GitOps is a way of doing Kubernetes deployments where Git is the 
single source of truth for your cluster state.

## 4 Core Principles

| Principle | Meaning |
|-----------|---------|
| **Declarative** | Describe desired state, not steps |
| **Versioned** | Git is the single source of truth |
| **Pulled** | Agent inside cluster pulls from Git |
| **Continuously Reconciled** | Agent constantly compares desired vs actual |

## Push vs Pull Model

```
PUSH (Traditional CI/CD):
Git → CI System → kubectl apply → Kubernetes
       ↑ holds cluster credentials (RISK!)

PULL (GitOps):
Git → ArgoCD (inside cluster) → Kubernetes
      ↑ credentials never leave cluster ✅
```

## Key Terms

| Term | Meaning |
|------|---------|
| **Desired State** | What Git says should exist |
| **Live State** | What actually exists in cluster |
| **Drift** | Mismatch between desired and live state |
| **Sync** | Making cluster state match Git state |
| **Self-Heal** | Auto-correcting drift without human intervention |

## Real World Example of Drift

```
Git says:    namespace: vanilla-apps
Someone manually changes to: namespace: abc-apps
→ This is DRIFT!
→ ArgoCD detects and reverts it!
```

## Why GitOps is More Secure

```
Push Model:
CI system holds cluster credentials
→ If CI compromised → cluster compromised! ❌

Pull Model:
ArgoCD lives INSIDE the cluster
→ Credentials never leave cluster boundary ✅
→ External systems have ZERO cluster access
```

## Q&A Learnings

**Q: Who initiates the sync — CI or ArgoCD?**
ArgoCD agent does! CI only updates Git.
CI never touches the cluster directly.

**Q: What happens if someone deletes a deployment with selfHeal ON?**
ArgoCD detects drift and immediately recreates it.
Git state ALWAYS wins!

## Links
- [Topic 2 - Installation](Topic-2-Installation)
- [Home](Home)