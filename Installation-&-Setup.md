# Topic 2: Installation & Setup 🛠️

## My Cluster Setup

```
Hardware: 3x Raspberry Pi (ARM64)
OS:       Debian 13 (trixie)
K8s:      k3s v1.34.5+k3s1
Runtime:  containerd v2.1.5

Nodes:
├── control-plane  (8GB RAM)  ← runs ArgoCD
├── worker-1       (4GB RAM)
└── worker-2       (4GB RAM)
```

## Why k3d Over k3s for Learning?

| Factor | k3d | k3s (bare metal) |
|--------|-----|-----------------|
| DNS | Works out of box ✅ | Can be tricky ⚠️ |
| Networking | Docker handles it ✅ | OS handles it ⚠️ |
| Reset cluster | 2 minutes ✅ | Complex ⚠️ |
| Production-like | Moderate | Very close ✅ |

> Started with k3d but switched to k3s.
> k3s DNS resolved itself after cluster restarts.

## ArgoCD Installation

```bash
# Create namespace
kubectl create namespace argocd

# Fix ApplicationSet CRD (important for ARM64!)
kubectl apply \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/crds/applicationset-crd.yaml \
  --server-side \
  --force-conflicts

# Install ArgoCD
kubectl apply -n argocd \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Watch pods come up
kubectl get pods -n argocd -w
```

## ArgoCD Components

| Pod | Purpose | Critical? |
|-----|---------|-----------|
| argocd-server | Web UI + API + CLI | Yes |
| argocd-application-controller | Reconciliation loop | Yes |
| argocd-repo-server | Git clone + rendering | Yes |
| argocd-redis | Caching layer | Yes |
| argocd-dex-server | SSO/OIDC auth | No |
| argocd-notifications-controller | Alerts | No |
| argocd-applicationset-controller | ApplicationSets | No |

## Access Setup

```bash
# Get initial admin password
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 -d && echo

# Expose via NodePort
kubectl patch svc argocd-server -n argocd \
  -p '{"spec": {"type": "NodePort"}}'

# Check assigned ports
kubectl get svc argocd-server -n argocd
```

## Windows Access via SSH Tunnel

```powershell
# Keep this PowerShell window open!
ssh -L 9999:localhost:<NODEPORT> <YOUR-USERNAME>@<YOUR-HOSTNAME> -N

# Open browser
http://localhost:9999
```

## Tailscale Access

```bash
# Expose locally then via Tailscale serve
kubectl port-forward svc/argocd-server \
  -n argocd 9191:80 --address=127.0.0.1 &

sudo tailscale serve --bg http://localhost:9191
sudo tailscale serve status
```

## Kubeconfig Fix After Reboot

```bash
# k3s resets permissions on reboot
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(whoami):$(whoami) ~/.kube/config
chmod 600 ~/.kube/config

# Make permanent
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc
```

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| DNS broken | iptables -F wiped k3s rules | Reboot all nodes |
| kubectl permission denied | kubeconfig permissions | sudo chmod 644 /etc/rancher/k3s/k3s.yaml |
| ArgoCD CLI dial proxy error | Stale config file | rm ~/.config/argocd/config |
| Port-forward keeps dying | Background process killed | Use systemd service |
| ARM64 image error | Wrong architecture image | Build on Pi, not Windows |

## Links
- [Topic 1 - GitOps Concepts](Topic-1-GitOps-Concepts)
- [Topic 3 - First App](Topic-3-First-App)
- [Home](Home)