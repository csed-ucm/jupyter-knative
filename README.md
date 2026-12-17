# Serverless Jupyter Notebooks (jupyter-knative)

**Course research** (EECS 268, Spring 2025) — *not peer-reviewed.*

Compares two JupyterLab deployment models on Kubernetes: **JupyterHub + KubeSpawner** (per-user pods, HPA, no scale-to-zero) vs **Knative Serving** (scale-to-zero) for interactive notebooks, measured on a 3-node MicroK8s cluster.

## Status

- Research complete (2025-05); full write-up in [`report.md`](report.md) / `report.pdf`, slide deck in `presentation.md` / `presentation.pdf`, methodology in `test_plan.md`.
- The custom Knative spawner is a **prototype**; the JupyterHub performance leg was **not fully measured** (storage/spawner issues — see the report).
- **No CI yet.**

## Links

- **Docs site:** https://csed-ucm.github.io/jupyter-knative/ (once published)
- **Docs (repo):** [`docs/index.md`](docs/index.md)
- **ADRs:** [`docs/adr/index.md`](docs/adr/index.md)
- **Report:** [`report.md`](report.md) · **Presentation:** [`presentation.md`](presentation.md)

## Results at a glance

| Feature | Knative Serverless | Kubernetes HPA |
|---|---|---|
| Cold-start latency | ~3.2 s | higher (not fully measured) |
| Warm-start latency | ~150 ms | ~200 ms |
| Scale to zero | Yes | No (manual) |
| Resource efficiency | High | Lower |
| Setup complexity | Moderate | Easier |

## Repo layout

| Path | What |
|---|---|
| `jhub-knative/` | Custom JupyterHub spawner package (`jhub_knative_spawner/spawner.py`), `setup.py`, `Dockerfile`, k8s manifests |
| `jupyterlab-knative/` | Lean JupyterLab container + `knative-service.yaml` + Traefik `ingress_route.yaml` |
| `jupyter-hub/` | JupyterHub Helm values (`jh-values.yaml`) + Traefik ingress/TLS |
| `knative-hello-world/` | Knative Serving smoke-test app |
| `report.md` / `presentation.md` / `test_plan.md` | Course deliverables |
