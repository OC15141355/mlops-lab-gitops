# MLOps Lab: Train → Store → Serve (GitOps with Argo CD)

A small, repo-ready **MLOps-shaped** pipeline you can run on any Kubernetes cluster:

- **Train:** a scheduled `CronJob` trains a tiny model and publishes artifacts
- **Store:** artifacts are written to a PVC (works best with node-local `local-path`)
- **Serve:** an inference `Deployment` mounts the same PVC and serves HTTP
- **Expose:** `Service` + `Ingress` routes traffic by hostname

This is intentionally lightweight on “ML” so you can focus on the **platform mechanics**:
labels/selectors, scheduling + storage topology, PVC binding behavior and GitOps workflows with Argo CD.

---

## What you get

### Endpoints
- `GET /healthz` — readiness + artifact presence
- `GET /predict?x=<float>` — inference response + model version + metrics
- `GET /model` — live model + version
- `GET /metrics` — live training metrics + version

### Artifact layout on the PVC
- Latest pointers:
  - `/models/model.json`
  - `/models/metrics.json`
  - `/models/version.txt`
- Versioned runs:
  - `/models/versions/<run-id>/model.json`
  - `/models/versions/<run-id>/metrics.json`

Artifacts are written **atomically** (`*.tmp` → rename) to avoid partial reads during serving.

---

## Repo layout

This repo is intentionally minimal:
.
├── manifests/ 
│ ├── kustomization.yaml
│ ├── pvc.yaml
│ ├── trainer-configmap.yaml
│ ├── trainer-cronjob.yaml
│ ├── inference-configmap.yaml
│ ├── inference-deployment.yaml
│ ├── service.yaml
│ └── ingress.yaml
├── argocd/ 
│ ├── appproject.yaml
│ └── application.yaml
└── README.md