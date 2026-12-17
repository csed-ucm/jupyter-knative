# Architecture Decisions

This project currently has **no materialized ADRs**.

Decisions are proposed/accepted in GitHub Discussions (category *ADRs*) and materialized to `docs/adr/` via `scripts/adr-sync.py` — see the MADR template in `kb/templates/adr-template.md`.

> **Note:** Discussions are **disabled** on `csed-ucm/jupyter-knative` (`has_discussions: false`), so the Discussion-driven flow cannot be used yet. The decision topics below are recorded here as proposed history candidates; convert them to real proposed ADRs when Discussions are enabled.

## Candidate decision topics (from the research)

| # | Topic | Status |
|---|---|---|
| — | Scale-to-zero vs always-on pods for interactive notebooks | proposed (no discussion) |
| — | Kernel execution model: HTTP-based kernel manager over per-cell pods | proposed (no discussion) |
| — | Session/state persistence: Redis vs DB vs PVC for multi-pod sessions | proposed (no discussion) |
| — | containerConcurrency / autoscaling bounds for notebook services | proposed (no discussion) |
