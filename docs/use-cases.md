# Use Cases

## UC1: Cold start a notebook (Knative)

1. Service at `minScale: 0` — no pods.
2. User requests `/lab?token=...` via Traefik.
3. Knative creates a pod from the lean image; requests queue in the activator.
4. Pod ready; page serves. **Result measured: ~3.19 s (single user).**

## UC2: Warm re-request (same pod)

1. Pod already Running.
2. User refreshes/re-opens the notebook.
3. Request served directly. **Result measured: ~0.13 s.**

## UC3: Scale to zero when idle

1. No requests for the idle period.
2. Knative scales the `jupyterlab` service to zero pods; CPU/memory released.
3. Next request re-triggers UC1.

## UC4: JupyterHub login + spawn a user server (baseline)

1. Admin installs Hub (Helm) with DummyAuthenticator and ephemeral storage.
2. User logs in with `testpassword`; KubeSpawner creates a `jupyter/base-notebook` pod.
3. User's notebook serves. Metrics for this leg: **pending** (storage/spawner integration problem — see report).

## UC5 (future): Multiple pods — session continuity

1. Service scales to N>1 pods.
2. User keeps an active notebook session.
3. A request lands on a different pod (no affinity) → session lost. → Needs sticky sessions (Traefik) or an external session store (Redis/DB), or a per-user single-pod service (the spawner's `max_scale: 1`-style model).

## UC6 (future): HTTP-based kernel manager

Dispatch individual notebook cells to pooled lightweight kernel containers, keeping interpreter state externally (see `report.md` Future Work and roadmap).
