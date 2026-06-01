# Topic 6: Helm & Kustomize Integration 🎯

## Which Tool for Which Job?

| Scenario | Tool | Reason |
|----------|------|--------|
| Single environment app | Plain YAML | Helm adds complexity with no benefit |
| Multiple environments | Helm | One chart, different values per env |
| Community software (postgres, redis) | Community Helm chart | Pre-built, tested, maintained |
| Environment-specific patches | Kustomize | Simple overlays, no templating |
| Quick prototype | Plain YAML | Fastest to get running |

---

## HELM

### How ArgoCD Uses Helm

```
ArgoCD = Helm RENDERER (not deployer!)

git: charts/myapp/ (Helm chart)
         │
         ▼
argocd-repo-server runs:
  helm template myapp ./charts/myapp --set replicaCount=2
         │
         ▼
Plain K8s YAML rendered
         │
         ▼
argocd-application-controller: kubectl apply
```

> `helm list` shows nothing — ArgoCD manages resources directly!

### Helm Chart Structure

```
charts/myapp/
├── Chart.yaml          ← metadata (name, version)
├── values.yaml         ← DEFAULT values
└── templates/
    ├── deployment.yaml ← uses {{ .Values.x }} syntax
    └── service.yaml    ← uses {{ .Values.x }} syntax
```

### Template Syntax

```yaml
spec:
  replicas: {{ .Values.replicaCount }}
  containers:
  - image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
    resources:
      limits:
        cpu: {{ .Values.resources.limits.cpu }}
```

### Values Hierarchy

```
Layer 1: charts/myapp/values.yaml      ← defaults
Layer 2: inline values in Application  ← override
Layer 3: environments/dev/values.yaml  ← best practice!
```

### ArgoCD Application with Helm

```yaml
spec:
  source:
    repoURL: https://github.com/your-org/argocd-apps
    path: charts/myapp
    helm:
      releaseName: myapp-prod   # ← ALWAYS specify! Required!
      valueFiles:
        - ../../environments/prod/values.yaml
```

### ⚠️ Critical Lesson: releaseName is Required!

```
WITHOUT releaseName:
→ ArgoCD uses cached/default values
→ valueFiles are IGNORED!
→ Wrong environment values applied!

ALWAYS specify:
helm:
  releaseName: myapp-prod  ← this!
  valueFiles:
    - path/to/values.yaml
```

### Same Chart, Multiple Environments

```
charts/myapp/ (ONE chart)
       │
  ┌────┼────┐
  ▼    ▼    ▼
 dev  stg  prod
(1pod)(2pod)(3pod)
Different values, same templates!
```

| App | Values File | Replicas | CPU | Memory |
|-----|------------|----------|-----|--------|
| myapp-dev | environments/dev/values.yaml | 1 | 100m | 128Mi |
| myapp-prod | environments/prod/values.yaml | 3 | 500m | 512Mi |

### Community Helm Charts

```yaml
# Use pre-built charts — no writing needed!
source:
  repoURL: https://charts.bitnami.com/bitnami
  chart: postgresql        ← community chart!
  targetRevision: 12.1.0   ← ALWAYS pin version!
  helm:
    releaseName: postgres
    values: |
      auth:
        postgresPassword: <YOUR-SECRET>
```

**Popular registries:**
- Bitnami: `charts.bitnami.com/bitnami`
- Prometheus: `prometheus-community.github.io/helm-charts`
- Cert-Manager: `charts.jetstack.io`

> ⚠️ Community charts do NOT auto-update!
> You must manually bump `targetRevision` and test!

---

## KUSTOMIZE

### How Kustomize Works

```
No templates! Pure YAML patches on top of base.

base/deployment.yaml    ← shared by all envs
         +
overlays/prod/patch.yaml ← prod specific changes
         =
Final rendered manifest  ← what gets deployed
```

### Kustomize Structure

```
manifests/nodeapp/
├── base/                      ← shared base
│   ├── kustomization.yaml     ← lists resources
│   ├── deployment.yaml        ← base deployment
│   └── service.yaml           ← base service
└── overlays/
    ├── dev/                   ← dev patches
    │   ├── kustomization.yaml
    │   └── patch.yaml
    ├── staging/
    │   ├── kustomization.yaml
    │   └── patch.yaml
    └── prod/
        ├── kustomization.yaml
        └── patch.yaml
```

### Overlay kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: nodeapp-prod      ← set namespace
namePrefix: prod-            ← prefix ALL resources!
commonLabels:
  environment: prod          ← add label to ALL resources

resources:
  - ../../base               ← include base manifests

patches:
  - path: patch.yaml         ← apply patches on top
```

### Patch File

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nodeapp              ← must match base name!
spec:
  replicas: 3                ← override replicas
  template:
    spec:
      containers:
      - name: nodeapp
        env:
        - name: APP_ENV
          value: production  ← override env var
        resources:
          limits:
            cpu: 500m        ← override resources
```

### ArgoCD Application with Kustomize

```yaml
spec:
  source:
    repoURL: https://github.com/your-org/argocd-apps
    targetRevision: HEAD
    path: manifests/nodeapp/overlays/prod  ← point to overlay!
    # No 'helm:' block needed
    # ArgoCD auto-detects kustomization.yaml
```

### namePrefix Results

```
Base name:       nodeapp
Dev overlay:     dev-nodeapp     ← namePrefix: dev-
Staging overlay: staging-nodeapp ← namePrefix: staging-
Prod overlay:    prod-nodeapp    ← namePrefix: prod-

Applied to ALL resources:
Deployment, Service, ConfigMap etc.
```

---

## Real Project: gitops-nodeapp

### Architecture

```
GitHub (gitops-nodeapp) ← Node.js source code
         │
         ▼
Docker Hub (ARM64 image)
         │
         ▼
GitHub (argocd-apps)    ← Kustomize manifests
         │
         ▼
ArgoCD                  ← GitOps engine
         │
    ┌────┼────┐
    ▼    ▼    ▼
   dev  stg  prod
  (1pod)(2pod)(3pod)
```

### Environment Results

| Environment | Pods | APP_ENV | CPU | Memory |
|------------|------|---------|-----|--------|
| nodeapp-dev | 1 | development | 100m | 128Mi |
| nodeapp-staging | 2 | staging | 250m | 256Mi |
| nodeapp-prod | 3 | production | 500m | 512Mi |

### Verified Responses

```json
// dev
{"message": "Hello from development!", "environment": "development"}

// staging  
{"message": "Hello from staging!", "environment": "staging"}

// prod
{"message": "Hello from production!", "environment": "production"}
```

### Docker Build on ARM64

```bash
# Always build on Raspberry Pi for ARM64 images!
docker build -t <DOCKERHUB-USER>/gitops-nodeapp:v1.0.0 .
docker push <DOCKERHUB-USER>/gitops-nodeapp:v1.0.0

# Building on Windows = AMD64 image = won't run on Pi!
```

---

## Helm vs Kustomize Comparison

| Feature | Helm | Kustomize |
|---------|------|-----------|
| Syntax | `{{ .Values.x }}` templates | Pure YAML patches |
| Learning curve | Higher | Lower |
| Community packages | Yes (Artifact Hub) | No registry |
| Complex logic | Yes (if/else/loops) | Limited |
| Name prefixing | Manual in template | Built-in `namePrefix` |
| Best for | Reusable packages, multi-env | Simple env patches |

## Deployment Tools Comparison

| Tool | Audit Trail | Drift Detection | Auto-Recovery | Best For |
|------|------------|-----------------|---------------|----------|
| kubectl | None | None | None | Debugging only |
| Helm CLI | None | None | None | Local dev |
| Terraform | Git (.tf) | terraform plan | None | Cloud infra |
| ArgoCD | Git history | Continuous | selfHeal | K8s workloads |

## Key Lessons Learned

- `releaseName` is required when using `valueFiles` in Helm
- ArgoCD uses Helm as renderer — `helm list` shows nothing
- Community charts don't auto-update — pin versions always
- Kustomize `namePrefix` applies to ALL resources automatically
- Build Docker images on ARM64 hardware for ARM64 clusters
- `commonLabels` in Kustomize adds labels to all resources
- Same chart + different values = multiple environments ✅

## Links
- [Topic 5 - Sync Policies](Topic-5-Sync-Policies)
- [Commands Reference](Commands-Reference)
- [Home](Home)