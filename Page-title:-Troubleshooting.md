# Troubleshooting Guide 🔧

Real issues encountered during this learning journey
and how they were resolved.

---

## ArgoCD Issues

### CLI "error dial proxy" Error
```
{"level":"fatal","msg":"error dial proxy: 
dial tcp 127.0.0.1:9191: connect: connection refused"}
```

**Cause:** Port-forward not running or stale ArgoCD config

**Fix:**
```bash
# Remove stale config
rm ~/.config/argocd/config

# Restart port-forward
kubectl port-forward svc/argocd-server \
  -n argocd 9191:80 \
  --address=127.0.0.1 &

# Login fresh
argocd login 127.0.0.1:9191 \
  --username admin \
  --insecure \
  --plaintext
```

---

### ArgoCD UI Login Loop (Keeps Redirecting)
**Cause:** HTTPS/HTTP mismatch causing cookie issues

**Fix:** Use SSH tunnel from Windows instead of direct access
```powershell
# Windows PowerShell
ssh -L 9999:localhost:<NODEPORT> <USER>@<HOSTNAME> -N

# Browser: http://localhost:9999 (not https!)
```

---

### App Shows OutOfSync After Sync
**Cause:** Cluster has different spec than Git

**Fix:**
```bash
# See exactly what's different
argocd app diff argocd/<app-name>

# Common cause: missing selfHeal field
# Add to apps/<app>.yaml in Git:
syncPolicy:
  automated:
    prune: true
    selfHeal: true   ← make sure this is here!
```

---

### ApplicationSet CRD Error on Install
```
The CustomResourceDefinition "applicationsets.argoproj.io" 
is invalid: metadata.annotations: Too long
```

**Cause:** CRD annotation too large for standard apply

**Fix:**
```bash
kubectl apply \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/crds/applicationset-crd.yaml \
  --server-side \
  --force-conflicts
```

---

### argocd app set Sync Policy Gets Reverted
**Cause:** In App of Apps, root-app enforces Git as truth

**Fix:** Change sync policy in Git, not CLI!
```yaml
# Edit apps/<app-name>.yaml in GitHub
syncPolicy:
  automated:
    prune: true
    selfHeal: true
```
```bash
# Then force sync root-app
argocd app sync root-app --force
```

---

### Helm valueFiles Not Applied
**Cause:** Missing `releaseName` in Application YAML

**Symptom:** Wrong replica count deployed

**Fix:**
```yaml
spec:
  source:
    helm:
      releaseName: myapp-prod  ← ADD THIS! Required!
      valueFiles:
        - ../../environments/prod/values.yaml
```

---

## Kubernetes Issues

### kubectl Permission Denied on k3s

```
error: error loading config file "/etc/rancher/k3s/k3s.yaml": 
open /etc/rancher/k3s/k3s.yaml: permission denied
```

**Cause:** k3s resets file permissions on reboot

**Fix:**
```bash
# Quick fix
sudo chmod 644 /etc/rancher/k3s/k3s.yaml

# Permanent fix
mkdir -p ~/.kube
sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config
sudo chown $(whoami):$(whoami) ~/.kube/config
chmod 600 ~/.kube/config
echo 'export KUBECONFIG=~/.kube/config' >> ~/.bashrc
source ~/.bashrc
```

---

### CoreDNS Not Resolving Internal Services

```
nslookup: can't resolve 'kubernetes.default.svc.cluster.local'
```

**Cause 1:** iptables rules wiped (from running iptables -F)

**Fix:** Reboot all nodes — never run iptables -F on k3s!
```bash
# On control plane
sudo reboot

# On workers
ssh <user>@<worker-1> "sudo reboot"
ssh <user>@<worker-2> "sudo reboot"
```

**Cause 2:** CoreDNS `loop` plugin causing crash loop

**Fix:**
```bash
# Remove loop plugin from CoreDNS config
kubectl get configmap coredns -n kube-system -o yaml | \
  sed '/loop/d' | kubectl apply -f -

kubectl delete pod -n kube-system -l k8s-app=kube-dns
```

---

### ClusterIP Not Reachable

```
ping 10.43.0.10 → 100% packet loss
```

**Cause:** Flannel CNI not running or iptables rules broken

**Fix:**
```bash
# Check flannel
kubectl get pods -n kube-system | grep flannel

# Full network reset
sudo systemctl stop k3s
sudo ip link delete flannel.1 2>/dev/null || true
sudo ip link delete cni0 2>/dev/null || true
sudo iptables -F
sudo iptables -t nat -F
sudo systemctl start k3s
sleep 90
kubectl get nodes
```

> ⚠️ Never run `iptables -F` on a running k3s cluster!
> It breaks ALL cluster networking!

---

### Pods in CrashLoopBackOff (ARM64)

```
exec /usr/local/bin/docker-php-entrypoint: exec format error
```

**Cause:** Docker image built for AMD64, not ARM64

**Fix:** Use ARM64 compatible images
```yaml
# Use Alpine-based images (support ARM64)
image: nginx:alpine       ✅
image: node:18-alpine     ✅
image: python:3.11-alpine ✅

# NOT compatible with Pi ARM64
image: gcr.io/heptio-images/ks-guestbook-demo:0.2  ❌
```

---

### svclb Pods Stuck in Pending

```
0/3 nodes are available: 
1 node(s) didn't have free ports for the requested pod ports
```

**Cause:** Ports 80/443 already used by Traefik

**Fix:** Use different ports or use existing Traefik ingress
```bash
# Check what's using port 80
sudo ss -tlnp | grep ":80"

# Use Traefik ingress instead of LoadBalancer
# Create Ingress resource pointing to your service
```

---

## Docker Issues

### Docker Build Fails — node_modules Not Found

```
ERROR: failed to compute cache key: 
"/app/node_modules": not found
```

**Cause:** Multi-stage build copies node_modules but 
npm install creates nothing (no dependencies)

**Fix:** Use single-stage Dockerfile if no dependencies
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY src/ ./src/
COPY package.json .
EXPOSE 3000
CMD ["node", "src/app.js"]
```

---

### Docker Login Fails (Docker Desktop Not Running)

```
failed to connect to docker API at 
npipe:////./pipe/dockerDesktopLinuxEngine
```

**Cause:** Running docker commands on Windows without Docker Desktop

**Fix:** Run Docker commands on Raspberry Pi instead!
```bash
# SSH into Pi
ssh <user>@<hostname>

# Docker is already installed on Pi
docker login -u <username>
docker build -t <user>/<image>:v1.0.0 .
```

---

### YAML Invalid Image Name Error

```
Failed to apply default image tag "nginx:alpine ← ARM64 compatible!": 
couldn't parse image name
```

**Cause:** YAML comment using `←` instead of `#`

**Fix:**
```yaml
# WRONG
image: nginx:alpine        ← ARM64 compatible!

# CORRECT
image: nginx:alpine        # ARM64 compatible ✅
```

---

## Networking & Access Issues

### NodePort Not Accessible from Windows

**Cause:** Tailscale ACL or firewall blocking ports

**Fix:** Use SSH tunnel instead
```powershell
# Windows PowerShell
ssh -L 9999:localhost:<NODEPORT> <USER>@<HOSTNAME> -N
# Browser: http://localhost:9999
```

---

### Port-Forward Keeps Dying

**Cause:** Background process killed when terminal closes

**Fix:** Create systemd service
```bash
sudo tee /etc/systemd/system/argocd-portforward.service << 'EOF'
[Unit]
Description=ArgoCD Port Forward
After=network.target

[Service]
User=<YOUR-USERNAME>
ExecStart=/usr/local/bin/kubectl port-forward svc/argocd-server \
  -n argocd 9191:80 \
  --address=127.0.0.1
Restart=always
RestartSec=10
Environment=KUBECONFIG=/home/<YOUR-USERNAME>/.kube/config

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable argocd-portforward
sudo systemctl start argocd-portforward
```

---

### Tailscale Serve Not Accessible

**Cause:** Port-forward on wrong address

**Fix:**
```bash
# Must be on localhost for Tailscale serve
kubectl port-forward svc/argocd-server \
  -n argocd 9191:80 \
  --address=127.0.0.1 &   ← 127.0.0.1 not 0.0.0.0!

sudo tailscale serve --bg http://localhost:9191
```

---

## Git & GitHub Issues

### GitHub README Folder Structure Looks Messy

**Cause:** Code blocks not properly formatted

**Fix:** Use triple backticks with proper formatting

folder/
├── subfolder/
│   └── file.yaml
└── README.md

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


