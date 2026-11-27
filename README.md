# E-commerce Shop on Docker & Kubernetes

A React e-commerce web app, containerized with a multi-stage Docker build and deployed to a 3-node Kubernetes cluster (kind) with an Ingress, a ConfigMap-managed Nginx config, health probes and CPU-based autoscaling.

![App running on Kubernetes]
<img width="1917" height="971" alt="01-app-in-browser" src="https://github.com/user-attachments/assets/bc0ca72d-405b-4c7b-a595-68093e92d40f" />


> The application source is based on [online_shop](https://github.com/iemafzalhassan/online_shop) (MIT license). The Docker, Nginx and Kubernetes setup in this repository is my own work, written from scratch.

---

## Tech stack

| Area | Tools |
| --- | --- |
| Application | React 18, Vite, React-Bootstrap |
| Containerization | Docker (multi-stage build), Nginx 1.27 Alpine |
| Orchestration | Kubernetes v1.34 on kind (1 control-plane + 2 workers) |
| Networking | ClusterIP Service, Ingress via cloud-provider-kind |
| Scaling & health | HorizontalPodAutoscaler, metrics-server, readiness/liveness probes |
| Infrastructure | AWS EC2 (Ubuntu, t3.medium) |
| Registry | Docker Hub: [`shripad212/ecommerce-shop`](https://hub.docker.com/r/shripad212/ecommerce-shop) |

---

## Architecture

```mermaid
flowchart LR
    U[Browser] --> I[Ingress]
    subgraph kind cluster - namespace ecommerce-shop
        I --> S[Service<br/>ClusterIP :80]
        S --> P1[Pod: Nginx]
        S --> P2[Pod: Nginx]
        S --> P3[Pod: Nginx]
        CM[ConfigMap<br/>nginx.conf] -. mounted .-> P1 & P2 & P3
        HPA[HPA<br/>2-5 Pods @ 50% CPU] -. scales .-> D[Deployment]
        D --- P1 & P2 & P3
    end
```

The app is a static single-page application. After `npm run build` it is only HTML, CSS and JS, so the production image serves it with Nginx and contains no Node.js. Every Pod is identical and stateless (the cart lives in the visitor's browser), so Kubernetes can run any number of copies behind one Service.

---

## Project structure

```text
.
├── Dockerfile            # multi-stage build: Node 20 builds, Nginx serves
├── .dockerignore
├── nginx.conf            # SPA routing, asset caching, /health endpoint, gzip
├── k8s/
│   ├── kind-config.yml   # 1 control-plane + 2 worker nodes
│   ├── namespace.yml
│   ├── configmap.yml     # nginx config mounted into the Pods
│   ├── deployment.yml    # 3 replicas, rolling updates, probes, resource limits
│   ├── service.yml       # ClusterIP on port 80
│   ├── ingress.yml       # routes / to the Service
│   └── hpa.yml           # 2-5 replicas at 50% CPU
├── src/                  # React application
└── public/
```

---

## Docker

### Dockerfile highlights

- **Multi-stage build:** stage 1 (`node:20-alpine`) runs `npm ci` and `npm run build`; stage 2 (`nginx:1.27-alpine`) copies only the built `dist/` folder. Node.js, `node_modules` and source code never reach the final image.
- **Layer caching:** `package*.json` is copied before the source, so code changes don't re-run `npm ci`.
- **Reproducible installs:** `npm ci` installs exact versions from `package-lock.json`.
- **Health check:** Docker polls Nginx's `/health` endpoint every 30 seconds.

### Build and run

```bash
docker build -t shripad212/ecommerce-shop:v1 .
docker run -d --name shop -p 8080:80 shripad212/ecommerce-shop:v1
curl http://localhost:8080/health      # ok
```

Open `http://<server-ip>:8080`.

![docker ps showing a healthy container]
<img width="1917" height="915" alt="02-docker-healthy" src="https://github.com/user-attachments/assets/7ab995d1-a898-48c5-94f6-8461bb9ad6b6" />


---

## Kubernetes

### 1. Create the cluster

```bash
kind create cluster --config k8s/kind-config.yml
kubectl get nodes
```

![3 nodes Ready]
<img width="1917" height="910" alt="03-nodes" src="https://github.com/user-attachments/assets/7c3a4dca-f545-4ea4-b88e-8541be60c191" />


### 2. Install the add-ons

```bash
# Ingress and LoadBalancer support for kind (keep it running)
nohup sudo cloud-provider-kind > ~/cloud-provider-kind.log 2>&1 &

# metrics-server, needed by the HPA
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl -n kube-system patch deployment metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

### 3. Deploy

```bash
kind load docker-image shripad212/ecommerce-shop:v1 --name ecommerce-shop

kubectl apply -f k8s/namespace.yml
kubectl apply -f k8s/configmap.yml
kubectl apply -f k8s/deployment.yml
kubectl apply -f k8s/service.yml
kubectl apply -f k8s/ingress.yml
kubectl apply -f k8s/hpa.yml
```

```bash
kubectl get pods -n ecommerce-shop -o wide
kubectl get svc,ingress,hpa -n ecommerce-shop
```

![Pods spread across both worker nodes]
<img width="1917" height="910" alt="04-pods" src="https://github.com/user-attachments/assets/42a40df8-43c1-4349-bd6a-e99db51fca79" />


![Service, Ingress and HPA]
<img width="1917" height="912" alt="05-svc-ingress-hpa" src="https://github.com/user-attachments/assets/7b6c3c80-aeb2-49b4-9728-5921f46184f5" />


### 4. Open the app

```bash
kubectl port-forward -n ecommerce-shop svc/ecommerce-shop 8080:80 --address 0.0.0.0
```

Then open `http://<ec2-public-ip>:8080`. On the server itself, the Ingress also answers directly: `curl http://<ingress-ip>/health`.

---

## What the deployment does

| Feature | How it's configured |
| --- | --- |
| High availability | 3 replicas spread across 2 worker nodes |
| Zero-downtime updates | `RollingUpdate` with `maxSurge: 1`, `maxUnavailable: 0` |
| Health checks | Readiness probe removes unready Pods from the Service; liveness probe restarts stuck containers |
| Resource control | Requests `50m` CPU / `32Mi`; limits `200m` / `128Mi` |
| Config without rebuilds | `nginx.conf` stored in a ConfigMap and mounted into each Pod |
| Autoscaling | HPA keeps 2-5 Pods, targeting 50% average CPU |

### Self-healing test

Deleted a running Pod. The Deployment immediately created a replacement to keep 3 replicas.

```bash
kubectl delete pod <pod-name> -n ecommerce-shop
kubectl get pods -n ecommerce-shop
```

![A new Pod replaces the deleted one]
<img width="1917" height="917" alt="06-self-healing" src="https://github.com/user-attachments/assets/a3318cd7-ec18-4d9e-a618-eb7a18709d4d" />


### Autoscaling test

Generated load from inside the cluster and watched the HPA scale the Deployment up, then back down after the load stopped.

```bash
kubectl get hpa ecommerce-shop -n ecommerce-shop -w
for i in 1 2 3; do
  kubectl run load-$i -n ecommerce-shop --image=busybox:1.36 --restart=Never -- \
    /bin/sh -c "while true; do wget -q -O- http://ecommerce-shop >/dev/null; done"
done
```

![HPA scaling up under load]
<img width="1917" height="851" alt="07-hpa-scaling" src="https://github.com/user-attachments/assets/c520a439-ebcc-4155-b534-51272d745a0e" />


---

## Problems I solved

- **Wrong port mapping in the original setup.** The original Compose file mapped `3000:5173`, but Nginx listens on port 80 inside the container. My setup maps host `8080` to container `80`.
- **Cluster failed to start on a small instance.** The control plane timed out on a t3.micro (about 1 GB RAM) with an 8 GB disk. I resized the instance to t3.medium (4 GB RAM), grew the EBS volume to 29 GB (`growpart` + `resize2fs`) and raised the inotify limits.
- **YAML errors.** Fixed indentation and typo errors (`apiVerion`, `minUnavailable`, misplaced `strategy`/`template`/`volumes` blocks) by validating with `kubectl apply --dry-run=server` before deploying.
- **Choosing an Ingress controller.** ingress-nginx was retired by Kubernetes in March 2026 and no longer gets security fixes, so I used cloud-provider-kind, which kind's documentation now recommends.
- **HTTPS error in the browser.** Chrome upgraded the URL to `https://`, but the server speaks plain HTTP; opening `http://` explicitly fixed `ERR_SSL_PROTOCOL_ERROR`.

---

## Cleanup

```bash
kubectl delete namespace ecommerce-shop
kind delete cluster --name ecommerce-shop
```

---

## Next steps

- Deploy the same manifests to a managed cluster (EKS)
- Package the manifests as a Helm chart
- Add a CI/CD pipeline (GitHub Actions) to build, scan and deploy on every push

---

## Credits

Application source based on [online_shop](https://github.com/iemafzalhassan/online_shop), released under the MIT license. See [LICENSE](LICENSE).
