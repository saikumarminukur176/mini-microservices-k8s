# Microservices on Kubernetes (Minikube + Flask + Docker)

Two independent Python Flask microservices containerized with Docker and deployed to **Kubernetes (Minikube)** communicating over **internal Kubernetes CoreDNS** via `ClusterIP` Services—zero hardcoded IPs.

---

## Architecture Overview

```mermaid
flowchart LR
    USER["Browser (localhost:8080)"] -->|"kubectl port-forward"| OSVC["Service: order-service (ClusterIP :80 -> :5002)"]
    OSVC --> ORDER["Deployment: order-service (:5002)"]
    ORDER -->|"HTTP GET http://product-service:5001/products/1 (K8s DNS)"| PSVC["Service: product-service (ClusterIP :5001)"]
    PSVC --> PROD["Deployment: product-service (:5001)"]
```

---

## Repository Structure

```text
mini-microservices-k8s/
├── product-service/
│   ├── app.py                # Returns product JSON on /products/1 (port 5001)
│   ├── requirements.txt      # Flask==3.1.1
│   └── Dockerfile            # python:3.11-slim container image
├── order-service/
│   ├── app.py                # Calls product-service via K8s DNS on /orders/101 (port 5002)
│   ├── requirements.txt      # Flask==3.1.1, requests==2.32.3
│   └── Dockerfile            # python:3.11-slim container image
├── k8s/
│   ├── product.yaml          # Deployment + internal ClusterIP Service (mini-app namespace)
│   └── order.yaml            # Deployment + ClusterIP Service (mini-app namespace)
├── .gitignore
└── README.md
```

---

## How It Works (Step by Step)

### 1. Build Both Container Images
```bash
docker build -t product-service:v1 ./product-service
docker build -t order-service:v1 ./order-service
```

### 2. Start Minikube, Load Local Images & Create Namespace
Because `imagePullPolicy: Never` is set in the Kubernetes manifests, images are loaded directly into the Minikube node—no Docker Hub or cloud registry required:
```bash
minikube start --driver=docker
minikube image load product-service:v1
minikube image load order-service:v1
kubectl create namespace mini-app
```

### 3. Deploy Both Microservices
```bash
kubectl apply -f k8s/product.yaml
kubectl apply -f k8s/order.yaml
kubectl get pods,svc -n mini-app
```

### 4. Test Service-to-Service Communication
```bash
kubectl port-forward service/order-service 8080:80 -n mini-app
```
Open **http://localhost:8080/orders/101** in your browser:
```json
{
  "order_id": 101,
  "product": "Laptop",
  "quantity": 2,
  "status": "Order Created",
  "total": 110000
}
```
> Inside the `mini-app` namespace, `order-service` calls `http://product-service:5001/products/1` and Kubernetes CoreDNS resolves `product-service` automatically to its `ClusterIP`.

### 5. Scale & Clean Up
```bash
# Scale Order Service horizontally
kubectl scale deployment order --replicas=2 -n mini-app
kubectl get pods -n mini-app

# Scale back down
kubectl scale deployment order --replicas=1 -n mini-app

# Clean up resources
kubectl delete namespace mini-app
minikube stop
```

---

## Troubleshooting Lessons Learned

| Issue | Cause | Fix |
| :--- | :--- | :--- |
| `"/requirements.txt": not found` | Filename typo (`requirments.txt`). | Renamed to `requirements.txt` in both services. |
| `Invalid requirement: 'FROM python:3.11-slim'` | Dockerfile text was pasted into `product-service/requirements.txt`. | Replaced with `Flask==3.1.1`. |
| `services "order-service" not found` | `k8s/order.yaml` had not been created/applied yet. | Created `k8s/order.yaml` and ran `kubectl apply -f k8s/order.yaml`. |
| `Cannot connect to Docker daemon` | Docker Desktop was stopped. | Started Docker Desktop before running `docker build` / `minikube start`. |

---

## Production Upgrades
- Add **readiness/liveness probes** and **CPU/memory requests & limits** to both Deployments.
- Replace `kubectl port-forward` with an **Ingress controller + TLS**.
- Add **NetworkPolicy** so only `order-service` can reach `product-service:5001`.
- Add **CI/CD (GitHub Actions)**, **container scanning (Trivy)**, and **observability (Prometheus + Grafana / OpenTelemetry tracing)**.
