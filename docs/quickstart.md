# Quick Start

> Lab setup on a MicroK8s cluster. Full details in [`report.md`](../report.md).

## 1. Cluster prerequisites

MicroK8s, 3 nodes (2 CPU / 128 GB each), with addons:

```bash
sudo snap install microk8s --classic
microk8s enable dns storage ingress
microk8s enable traefik
microk8s enable knative   # Knative Serving
```

## 2. Serverless JupyterLab (Knative)

```bash
kubectl apply -f jupyterlab-knative/knative-service.yaml
kubectl apply -f jupyterlab-knative/ingress_route.yaml
```

Verify:

```bash
kubectl get ksvc jupyterlab
curl -sS https://<host>/lab?token=test-token | head -5
```

## 3. JupyterHub (KubeSpawner baseline)

```bash
helm repo add jupyterhub https://jupyterhub.github.io/helm-chart/
helm install jupyterhub jupyterhub/jupyterhub -n jupyterhub \
  --create-namespace -f jupyter-hub/jh-values.yaml
kubectl apply -f jupyter-hub/jhub-ingress.yaml
```

Log in with the dummy authenticator (`testpassword` — **lab only**).

## 4. Custom Knative spawner (prototype)

```bash
cd jhub-knative
docker build -t local/jhub-knative-spawner .
# run image with JupyterHub config pointing at KnativeSpawner (see spawner.py)
```

> Prototype: requires RBAC for creating Knative Services (see `jhub-knative/k8s/`). Not production-tested.

## 5. Measure

See [`test_plan.md`](../test_plan.md): cold-start (scale to zero → first byte), warm-start, and concurrency tests.
