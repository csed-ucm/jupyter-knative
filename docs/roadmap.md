# Roadmap

> From `README.md` next steps + report future work.

- [x] 1. Prototype serverless notebooks with Knative
- [x] 2. Integrate with JupyterHub (login + per-user pod)
- [x] 3. Measure cold/warm start latency and resource use (Knative leg)
- [ ] 4. Complete JupyterHub performance measurements (fix Ceph mount / spawner integration)
- [ ] 5. Session affinity (Traefik sticky sessions) or shared session store (Redis/DB)
- [ ] 6. Custom kernel manager: HTTP-based, per-cell dispatch to pooled lightweight containers
- [ ] 7. Notebook state persistence (Redis / DB / PVC) for multi-pod support
- [ ] 8. Cost model (CPU-seconds, pod-hours → cloud pricing) and cost comparison
- [ ] 9. Secure execution; prepare for production
- [ ] 10. CI (image build + lint) — currently none
