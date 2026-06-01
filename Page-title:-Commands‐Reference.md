# Commands Reference 📋

Quick reference for all commands used in this learning journey.

---

## kubectl — Cluster Management

### Nodes & Cluster
```bash
# Check all nodes
kubectl get nodes
kubectl get nodes -o wide

# Check cluster info
kubectl cluster-info

# Check node resources
kubectl describe nodes | grep -A 6 "Allocatable:"

# Check resource usage
kubectl top nodes
kubectl top pods --all-namespaces
```

### Pods
```bash
# List pods in namespace
kubectl get pods -n <namespace>
kubectl get pods -n <namespace> -w    # watch mode

# Get pod details
kubectl describe pod <pod-name> -n <namespace>

# Get pod logs
kubectl logs <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --tail=20

# Execute command in pod
kubectl exec -it <pod-name> -n <namespace> -- sh

# Test app from inside pod
kubectl exec -n <namespace> \
  $(kubectl get pod -n <namespace> -o jsonpath='{.items[0].metadata.name}') \
  -- wget -qO- http://localhost:<port>
```

### Deployments
```bash
# List deployments
kubectl get deployment -n <namespace>

# Check replicas
kubectl get deployment <name> -n <namespace> \
  -o jsonpath='{.spec.replicas}' && echo ""

# Check deployment details
kubectl describe deployment <name> -n <namespace>

# Restart deployment
kubectl rollout restart deployment <name> -n <namespace>

# Check rollout status
kubectl rollout status deployment <name> -n <namespace>
```

### Services & Networking
```bash
# List services
kubectl get svc -n <namespace>
kubectl get svc --all-namespaces

# Check endpoints
kubectl get endpoints <service-name> -n <namespace>

# Port forward (temporary access)
kubectl port-forward svc/<service-name> \
  -n <namespace> <local-port>:<service-port> \
  --address=127.0.0.1 &
```

### Namespaces
```bash
# List all namespaces
kubectl get namespaces

# Get all resources in namespace
kubectl get all -n <namespace>

# Delete namespace (and all resources!)
kubectl delete namespace <namespace>
```

### ConfigMaps & Secrets
```bash
# List configmaps
kubectl get configmap -n <namespace>

# View configmap
kubectl get configmap <name> -n <namespace> -o yaml

# Get secret value
kubectl get secret <name> -n <namespace> \
  -o jsonpath="{.data.<key>}" | base64 -d && echo
```

### ArgoCD Applications (kubectl)
```bash
# List all applications
kubectl get applications -n argocd

# Get application details
kubectl get application <name> -n argocd -o yaml

# Check sync policy (reliable method!)
kubectl get application <name> -n argocd \
  -o jsonpath='{.spec.syncPolicy}' | python3 -m json.tool

# Check application source
kubectl get application <name> -n argocd \
  -o jsonpath='{.spec.source}'
```

---

## ArgoCD CLI

### Login
```bash
# Login to ArgoCD
argocd login <host>:<port> \
  --username admin \
  --password <password> \
  --insecure \
  --plaintext

# Check current context
argocd context
```

### App Management
```bash
# List all apps
argocd app list

# Create app
argocd app create <name> \
  --repo <repo-url> \
  --path <path> \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace <namespace>

# Get app details
argocd app get argocd/<name>

# Sync app
argocd app sync argocd/<name>
argocd app sync argocd/<name> --force
argocd app sync argocd/<name> --force --replace

# Diff app (Git vs cluster)
argocd app diff argocd/<name>

# History of syncs
argocd app history argocd/<name>

# Refresh (check Git without syncing)
argocd app get argocd/<name> --refresh

# Delete app
argocd app delete argocd/<name>           # app only
argocd app delete argocd/<name> --cascade # app + resources

# Set sync policy
argocd app set argocd/<name> --sync-policy automated
argocd app set argocd/<name> --auto-prune
argocd app set argocd/<name> --self-heal
```

### Cluster Management
```bash
# List clusters
argocd cluster list

# Add cluster
argocd cluster add <context-name>
```

### Project Management
```bash
# List projects
argocd proj list

# Create project
argocd proj create <name>
```

### Sync Windows
```bash
# Add deny window
argocd proj windows add default \
  --kind deny \
  --schedule "* * * * *" \
  --duration 1h \
  --apps "*"

# List windows
argocd proj windows list default

# Delete window
argocd proj windows delete default <id>
```

---

## Helm

```bash
# Install Helm
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Add repo
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Search charts
helm search repo bitnami | head -20
helm search hub postgresql

# Show chart info
helm show chart bitnami/postgresql
helm show values bitnami/postgresql | head -30

# List releases (note: ArgoCD-managed won't show here!)
helm list -n <namespace>

# Render templates locally (debug)
helm template myapp ./charts/myapp \
  -f environments/dev/values.yaml
```

---

## Docker

```bash
# Build image (on ARM64 Pi for ARM64!)
docker build -t <user>/<image>:<tag> .

# Tag image
docker tag <user>/<image>:<tag> <user>/<image>:latest

# Push image
docker push <user>/<image>:<tag>
docker push <user>/<image>:latest

# Test image
docker run --rm -d \
  --name test \
  -p <local-port>:<container-port> \
  -e ENV_VAR=value \
  <user>/<image>:<tag>

# Stop container
docker stop test

# List containers
docker ps
docker ps -a

# View logs
docker logs <container-name>
```

---

## Kustomize

```bash
# Build/render kustomize (dry run)
kubectl kustomize manifests/nodeapp/overlays/dev

# Apply kustomize directly
kubectl apply -k manifests/nodeapp/overlays/dev

# Note: ArgoCD handles this automatically
# when kustomization.yaml is detected
```

---

## k3d

```bash
# Create cluster
k3d cluster create gitops-lab \
  --servers 1 \
  --agents 2 \
  --port "7080:80@loadbalancer"

# List clusters
k3d cluster list

# Start/stop cluster
k3d cluster start gitops-lab
k3d cluster stop gitops-lab

# Delete cluster
k3d cluster delete gitops-lab

# Get kubeconfig
k3d kubeconfig get gitops-lab > ~/.kube/config
```

---

## Networking & Access

```bash
# Check listening ports
sudo ss -tlnp

# Check specific port
sudo ss -tlnp | grep <port>

# Test connectivity (from Pi)
curl -v http://localhost:<port> --max-time 5

# DNS test
kubectl run dns-test --image=busybox:1.28 --rm -it \
  --restart=Never -- \
  nslookup kubernetes.default.svc.cluster.local

# Tailscale
tailscale ip -4
tailscale status
sudo tailscale serve --bg http://localhost:<port>
sudo tailscale serve status
sudo tailscale serve --https=443 off
```

---

## systemd Services

```bash
# Create port-forward service
sudo systemctl daemon-reload
sudo systemctl enable <service-name>
sudo systemctl start <service-name>
sudo systemctl status <service-name> --no-pager
sudo systemctl restart <service-name>
sudo systemctl stop <service-name>

# View service logs
sudo journalctl -u <service-name> -n 20 --no-pager
```

---

## Git & GitHub

```bash
# Clone repo
git clone https://github.com/<user>/<repo>.git

# Check status
git status

# Add and commit
git add .
git commit -m "your message"
git push

# View raw file from GitHub
curl -s https://raw.githubusercontent.com/<user>/<repo>/main/<path>
```

---

## Troubleshooting Commands

```bash
# Check ArgoCD server logs
kubectl logs -n argocd deployment/argocd-server --tail=30

# Check repo server logs
kubectl logs -n argocd deployment/argocd-repo-server --tail=20

# Check application controller logs
kubectl logs -n argocd statefulset/argocd-application-controller --tail=20

# Restart all ArgoCD components
kubectl rollout restart deployment -n argocd

# Check CoreDNS
kubectl logs -n kube-system deployment/coredns --tail=20

# Restart CoreDNS
kubectl rollout restart deployment coredns -n kube-system

# Check iptables rules for service
sudo iptables -t nat -L | grep <service-name>

# Fix kubeconfig permissions
sudo chmod 644 /etc/rancher/k3s/k3s.yaml
```

## Links
- [Home](Home)
- [Topic 5 - Sync Policies](Topic-5-Sync-Policies)
- [Topic 6 - Helm & Kustomize](Topic-6-Helm-Kustomize)
- [Troubleshooting](Troubleshooting)