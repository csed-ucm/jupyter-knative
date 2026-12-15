# Infrastructure

Everything runs on a local **3-node MicroK8s** cluster (snap) — no cloud, no CI/CD.

## Cluster

| Component | Value |
|---|---|
| Nodes | 3 × MicroK8s (2 CPU / 128 GB each) |
| Addons | `dns`, `storage` (Ceph), `ingress`, `traefik`, `knative` |
| Namespaces | `jupyterhub` (Hub), `serverless` (Knative services) |
| Ingress | Traefik (routes to Knative + Hub), TLS manifests in `jupyter-hub/tls.yaml`, `jupyterlab-knative/ingress_route.yaml` |

## Components

- **Knative Serving** — scale-to-zero serverless for the `jupyterlab` service.
- **JupyterHub (Helm)** — `jupyterhub/jupyterhub` chart, DummyAuthenticator, ephemeral storage (`storage.type: none`).
- **Custom spawner image** — `jhub-knative/Dockerfile` packages `jhub_knative_spawner/`; needs RBAC (see `jhub-knative/k8s/sa.yaml`, `crb.yaml`, `cr.yaml`) to create/delete Knative Services.

## Known infra issues (from the report)

- Ceph-backed PVCs bound but **did not mount** in Hub pods → switched to ephemeral storage for the baseline test.
- Custom-spawner integration hit missing dependencies, RBAC conflicts, and Helm release ownership errors.
- No secrets management beyond static tokens — **lab-only** security posture.

## CI

None. No GitHub Actions; no automated image builds or tests. See roadmap.
