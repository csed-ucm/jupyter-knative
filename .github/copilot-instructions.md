# jupyter-knative — Copilot Instructions

> Course research (EECS 268, Spring 2025), **not peer-reviewed**. Docs page set per `kb/templates/project-docs/README.md`.

## Sources of truth (read before proposing changes)

*   **Docs site:** [`docs/index.md`](docs/index.md) and the page set under `docs/` (Zensical-rendered).
*   **Report:** [`report.md`](report.md) (authoritative results), [`test_plan.md`](test_plan.md) (methodology).
*   **ADRs:** [`docs/adr/index.md`](docs/adr/index.md) — MADR format; **read before proposing architecture changes**; decisions are proposed/accepted in GitHub Discussions (category *ADRs*), then materialized.

## Rules

*   **Research honesty:** this is an unpublished course paper. Never state results as peer-reviewed, production-ready, or general-purpose. The JupyterHub leg was **not fully measured** (storage/spawner issues) — keep that caveat in write-ups. Do not claim the spawner works in production: it is a prototype.
*   **Spawner code:** `jhub-knative/jhub_knative_spawner/spawner.py` is prototype research code. If touched, keep it minimal and preserve the API contract (`start`/`stop`/`poll`); note any change in the report if it affects claims.
*   **No CI yet:** don't assume CI exists. Any CI addition should be proposed (and documented) rather than silently added.
*   **Anti-reinvention rule:** adopt best-of-breed tools (Knative, KubeSpawner, Traefik, Ceph, …) as dependencies — never rebuild an engine. We only wrote the thin contract layer (spawner + manifests).
*   Do **not** duplicate project info into the README — it stays thin; point to docs/ and the report.
*   New ADR: create a Discussion (MADR template, status `proposed`); after acceptance, run `scripts/adr-sync.py pull`. **Discussions are currently disabled on this repo** — record proposed topics in `docs/adr/index.md` instead.
*   Edit ADR files **only** via the sync script or a Discussion — `docs/adr/` is generated content.
*   Diagrams: Mermaid; keep sources in `docs/`.
