# Architecture

Two deployment models are compared side by side. In both, the user gets an isolated notebook server pod; the difference is **what happens when the user is idle**.

## Knative Serving (serverless)

```mermaid
flowchart LR
    U[User browser] -->|request| TG[Traefik ingress]
    TG --> REV[Knative Service jupyterlab]
    REV -->|scale 0→N| POD1[Pod: jupyterlab container]
    REV --> PODN[Pod ...]
    POD1 --> K8S[MicroK8s 3-node cluster]
    REV -. scale-to-zero .-> POD1
```

- Knative Service `jupyterlab` (see `jupyterlab-knative/knative-service.yaml`): `minScale: 0`, `maxScale: 5`, `containerConcurrency: 10`.
- On request, Knative creates pods; when idle, the service scales to zero.
- The lean container (`jupyterlab-knative/Dockerfile`) is `python:3.11-slim` + JupyterLab only, with a startup script (`startup.sh`) that sets token, binds `0.0.0.0`, and relaxes the iopub rate limit.

## JupyterHub + KubeSpawner (baseline)

```mermaid
flowchart LR
    U[User browser] --> HUB[JupyterHub proxy]
    HUB --> KS[KubeSpawner]
    KS -->|one pod / user| POD[User pod: jupyter/base-notebook]
    POD -->|idle| HPA1[HPA scales]
```

- Deployed via Helm (`jupyter-hub/jh-values.yaml`): `DummyAuthenticator`, ephemeral storage (`storage.type: none`) to avoid PVC delays, Traefik ingress.
- KubeSpawner creates one pod per user; HPA can scale the replica count but **not to zero**, so idle pods cost resources until manually removed.

## Custom Knative spawner (`jhub-knative/`, prototype)

`JHUKnativeSpawner` extends `jupyterhub.spawner.Spawner` (tornado `gen.coroutine`). It speaks directly to the Knative Serving API:

```mermaid
sequenceDiagram
    participant H as JupyterHub
    participant S as KnativeSpawner
    participant K as Knative API
    H->>S: start(user)
    S->>K: POST /apis/serving.knative.dev/v1/namespaces/&lt;ns&gt;/services
    S->>K: poll GET service until status.url present
    K-->>S: url
    S-->>H: url
    H->>S: stop(user)
    S->>K: DELETE service
```

Key traits (from `jhub_knative_spawner/spawner.py`):

- Service per user named `<user>-svc` in namespace `serverless`.
- Injects `JUPYTERHUB_API_TOKEN` env into the Knative Service.
- `min_scale` / `max_scale` / `concurrency` traitlets map to Knative autoscaling annotations.
- Uses `requests` against the cluster API (no KubeSpawner dependency); RBAC manifests in `jhub-knative/k8s/`.

> Prototype caveat: `stop()` deletes the user's Service (no persistent session), `poll()` treats non-200 as "stopped", and the code was never end-to-end tested (see the report's challenges).

## Session state

Jupyter's session state is **in-memory** in the notebook process:

- Single Knative pod: works.
- **Multiple pods break sessions** (requests may land on a different pod) — the observed motivation for sticky sessions / external state (future work).
