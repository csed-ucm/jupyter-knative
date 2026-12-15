---
title: jupyter-knative
short_description: Course research (EECS 268, Spring 2025, not peer-reviewed) comparing JupyterHub + KubeSpawner (per-user pods, HPA) vs Knative Serving (scale-to-zero) for interactive JupyterLab on Kubernetes.
status: research-inactive
stack: JupyterHub, KubeSpawner, Knative Serving, MicroK8s, Traefik, Python
links:
  site: https://csed-ucm.github.io/jupyter-knative/
  repo: https://github.com/csed-ucm/jupyter-knative
tags: [jupyter, knative, kubernetes, serverless, course-research, ucmerced]
---

# Serverless Jupyter Notebooks

**Course paper — unpublished, not peer-reviewed** (EECS 268, UC Merced, Spring 2025, Michael Pisman).

This project is a comparative study of two ways to run JupyterLab on Kubernetes:

- **JupyterHub + KubeSpawner** — one pod per user, scaled by HPA; pods stay running when idle (HPA cannot scale to zero).
- **Knative Serving** — serverless deployment: pods scale to zero when idle and restart on demand (~3× faster cold starts in this study).

The goal: find which model is more efficient, faster, and easier to scale for interactive notebook workloads.

## Key findings

- Knative cold start **~3.19 s**; warm start **~0.13 s** (single user, lean container).
- Knative scales to zero and uses less idle CPU/memory.
- Session state lives in the Jupyter process: **>1 Knative pod breaks sessions** — sticky sessions or an external store are required (future work).
- JupyterHub leg: login + pod management worked; **performance metrics pending** due to Ceph storage and custom-spawner integration problems.

## Status

| Item | State |
|---|---|
| Research | Complete (2025-05) |
| Peer review | **None — course paper** |
| Custom spawner | Prototype, not production-tested |
| CI | None |
| Wiki | Enabled, empty (not maintained) |
| ADRs | None yet (Discussions disabled on this repo) |

## Structure

- [Problem](problem.md) · [Architecture](architecture.md) · [Infrastructure](infrastructure.md)
- [Features](features.md) · [User stories](user-stories.md) · [Use cases](use-cases.md)
- [Diagrams](diagrams.md) · [Roadmap](roadmap.md) · [ADRs](adr/index.md)
- [Quick start](quickstart.md)
