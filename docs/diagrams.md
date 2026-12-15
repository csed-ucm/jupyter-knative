# Diagrams

## Comparison overview

```mermaid
flowchart LR
    subgraph A[Model A: JupyterHub + HPA]
        H[A.1 JupyterHub] --> KS[KubeSpawner]
        KS --> P1[pod/user - stays up]
        P1 -. HPA .-> P2[more pods]
    end
    subgraph B[Model B: Knative Serving]
        KD[Knative Service] --> S0[minScale 0]
        S0 --> S1[0→5 pods on demand]
    end
    A -. "idle cost: high" .-> B
```

## Knative service spec (`jupyterlab-knative/knative-service.yaml`)

```mermaid
graph TD
    S[Service jupyterlab] --> TEMPLATE[template]
    TEMPLATE --> ANN[minScale=0 / maxScale=5]
    TEMPLATE --> CC[containerConcurrency=10]
    TEMPLATE --> IMG[image docker.io/mpisman/jupyterlab:latest]
    TEMPLATE --> ENV[JUPYTER_TOKEN env]
```

## Spawner sequence

See [architecture.md](architecture.md) for the `KnativeSpawner` sequence diagram; sources live in the repo (`jhub-knative/jhub_knative_spawner/spawner.py`).
