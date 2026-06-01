---

## Prevention Rules

```
❌ NEVER run on k3s cluster:
  iptables -F
  iptables -t nat -F
  ip link delete flannel.1

✅ ALWAYS:
  Verify ARM64 image compatibility before deploying
  Use # for YAML comments (not ← or //)
  Specify releaseName when using Helm valueFiles
  Change sync policy in Git not CLI (App of Apps)
  Build Docker images on ARM64 hardware for ARM64 clusters
  Pin Helm chart versions (never use 'latest')
  Use SSH tunnel for stable ArgoCD access from Windows
```

## Links
- [Home](Home)
- [Commands Reference](Commands-Reference)
- [Topic 2 - Installation](Topic-2-Installation)