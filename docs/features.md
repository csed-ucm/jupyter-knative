# Features

| Capability | Status | Where |
|---|---|---|
| Lean JupyterLab container (slim, fast cold start) | ✅ works | `jupyterlab-knative/Dockerfile`, `startup.sh` |
| Knative Service scale 0→5, containerConcurrency 10 | ✅ verified | `jupyterlab-knative/knative-service.yaml` |
| Scale to zero + cold start on demand | ✅ verified (~3.19 s) | cluster / `report.md` |
| Traefik routing + TLS for Knative JupyterLab | ✅ | `jupyterlab-knative/ingress_route.yaml` |
| JupyterHub deploy via Helm (DummyAuth, ephemeral storage) | ✅ works | `jupyter-hub/jh-values.yaml` |
| Custom `KnativeSpawner` (JupyterHub → Knative per user) | ⚠️ prototype | `jhub-knative/jhub_knative_spawner/spawner.py` |
| User-pod lifecycle via spawner (`start`/`stop`/`poll`) | ⚠️ prototype | same |
| JupyterHub performance measurements | ❌ pending (storage + spawner issues) | `test_plan.md` |
| Multi-user scaling tests | ❌ not done | — |
| Session affinity / external session store | ❌ future work | roadmap |
| CI | ❌ none | — |

See [use cases](use-cases.md) and [user stories](user-stories.md).
