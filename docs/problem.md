# Problem

## Who has the problem

Educators and researchers who run **interactive JupyterLab** for classes (e.g., EECS 268, Spring 2025) or teams. Notebooks are session-bound and interactive — unlike batch jobs, they cannot simply queue.

## Why existing approaches fall short

- **Dedicated per-user pods (JupyterHub + KubeSpawner)** give good isolation, but pods stay alive while users are idle; HPA **cannot scale to zero**, so idle CPU/memory is wasted. Manual cleanup needed.
- **Batch/processing alternatives** (Elyra pipelines, Jupyter Enterprise Gateway) address pipeline or remote-kernel needs, but still launch a container per workload and do **not** combine low idle cost with fast interactive startup at scale (see `report.md` Background).
- Users expect notebooks to **start quickly** when they open the browser — a cold-start cost is acceptable *only* if the warmed-up experience is fast and idle cost is ~zero.

## Question this project tries to answer

Can **Knative Serving** (scale-to-zero, request-driven) deliver interactive JupyterLab with *lower idle cost and comparable/faster startup* than the traditional JupyterHub + HPA model — and at what complexity cost (session state, routing)?
