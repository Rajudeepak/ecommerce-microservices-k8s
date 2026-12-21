# E-Commerce Microservices on Kubernetes (Minikube)

A multi-tier e-commerce platform deployed on **Kubernetes (Minikube)** using pre-built Docker images (`rslim087/*`). This repository contains only the Kubernetes manifests (`k8s/`) demonstrating container orchestration, inter-service communication via Kubernetes DNS, persistent storage with PVCs, and configuration with ConfigMaps and Secrets.

## Architecture

```text
[ Browser ]
     │  http://localhost:4000 (kubectl port-forward)
     ▼
ecommerce-ui (port 4000)
 ├── :3003 ──► profile-management    ── :3306  ──► mysql-profile-management
 ├── :3001 ──► product-catalog       ── :27017 ──► mongodb-product-catalog
 ├── :3002 ──► product-inventory     ── :5432  ──► postgres-product-inventory
 ├── :9090 ──► order-management      ── :27017 ──► mongodb-order-management
 ├── :8080 ──► shipping-and-handling ── :27017 ──► mongodb-shipping
 └── :8000 ──► contact-support-team  ── :27017 ──► mongodb-contact-support-team

order-management also calls:
 • product-inventory (:3002)
 • product-catalog (:3001)
 • shipping-and-handling (:8080)
 ```

## Services & Databases

| Component | Service Name | Port | Database |
|---|---|---|---|
| Frontend UI | `ecommerce-ui` | `4000` | — |
| Profile Management | `profile-management` | `3003` | `mysql-profile-management` (`3306`) |
| Product Catalog | `product-catalog` | `3001` | `mongodb-product-catalog` (`27017`) |
| Product Inventory | `product-inventory` | `3002` | `postgres-product-inventory` (`5432`) |
| Order Management | `order-management` | `9090` | `mongodb-order-management` (`27017`) |
| Shipping & Handling | `shipping-and-handling` | `8080` | `mongodb-shipping` (`27017`) |
| Contact Support | `contact-support-team` | `8000` | `mongodb-contact-support-team` (`27017`) |

## Project Structure

```text
ecommerce-microservices-k8s/
├── .gitignore
├── README.md
└── k8s/
    ├── namespace.yaml
    ├── applications/
    │   ├── contact-support-team/
    │   │   ├── configmap.yaml
    │   │   ├── deployment.yaml
    │   │   └── service.yaml
    │   ├── ecommerce-ui/
    │   │   ├── configmap.yaml
    │   │   ├── deployment.yaml
    │   │   └── service.yaml
    │   ├── order-management/
    │   │   ├── configmap.yaml
    │   │   ├── deployment.yaml
    │   │   └── service.yaml
    │   ├── product-catalog/
    │   │   ├── configmap.yaml
    │   │   ├── deployment.yaml
    │   │   └── service.yaml
    │   ├── product-inventory/
    │   │   ├── configmap.yaml
    │   │   ├── deployment.yaml
    │   │   └── service.yaml
    │   ├── profile-management/
    │   │   ├── configmap.yaml
    │   │   ├── deployment.yaml
    │   │   ├── secret.yaml          # Excluded via .gitignore
    │   │   └── service.yaml
    │   └── shipping-and-handling/
    │       ├── configmap.yaml
    │       ├── deployment.yaml
    │       └── service.yaml
    └── databases/
        ├── mongodb-catalog/
        │   ├── deployment.yaml
        │   ├── pvc.yaml
        │   └── service.yaml
        ├── mongodb-contact/
        │   ├── deployment.yaml
        │   ├── pvc.yaml
        │   └── service.yaml
        ├── mongodb-order/
        │   ├── deployment.yaml
        │   ├── pvc.yaml
        │   └── service.yaml
        ├── mongodb-shipping/
        │   ├── deployment.yaml
        │   ├── pvc.yaml
        │   └── service.yaml
        ├── mysql-profile/
        │   ├── configmap.yaml
        │   ├── deployment.yaml
        │   ├── pvc.yaml
        │   ├── secret.yaml          # Excluded via .gitignore
        │   └── service.yaml
        └── postgres-inventory/
            ├── configmap.yaml
            ├── deployment.yaml
            ├── pvc.yaml
            ├── secret.yaml          # Excluded via .gitignore
            └── service.yaml
```

## Prerequisites

- Minikube
- kubectl
- Docker Desktop (or another Minikube driver)

## Deployment Steps

### 1. Start Minikube

    minikube start

### 2. Create the Namespace

    kubectl apply -f k8s/namespace.yaml

*(Optional)* Set your active context to `ecommerce-platform`:

    kubectl config set-context --current --namespace=ecommerce-platform

### 3. Configure Secrets

If `secret.yaml` files are excluded via `.gitignore`, create them before applying:
- `k8s/databases/mysql-profile/secret.yaml`
- `k8s/databases/postgres-inventory/secret.yaml`
- `k8s/applications/profile-management/secret.yaml`

### 4. Deploy the Databases

    kubectl apply -R -f k8s/databases/

Wait until all 6 database pods show `1/1 Running`:

    kubectl get pods -n ecommerce-platform -w

### 5. Deploy the Applications

    kubectl apply -R -f k8s/applications/

Verify all pods and services are up:

    kubectl get pods,svc -n ecommerce-platform

### 6. Access the Application

Port-forward the frontend service to your local machine:

    kubectl port-forward svc/ecommerce-ui 4000:4000 -n ecommerce-platform

Open http://localhost:4000 in your browser.

## Key Learnings & Troubleshooting Notes

- **Service & Container Ports:** The frontend automatically appends backend ports (e.g., `:3003`, `:3002`, `:8000`) to `REACT_APP_*` host variables. Keep `ConfigMap` values as `http://<service-name>` (without port numbers) and set each backend `Service` `port` equal to its `targetPort`.
- **ConfigMap Reloads:** Running pods do not automatically pick up `ConfigMap` changes. After editing a `ConfigMap`, restart the deployment:
      kubectl rollout restart deployment ecommerce-ui -n ecommerce-platform
- **MongoDB Readiness Probe & PVC Locks:**
  - Set `readinessProbe.timeoutSeconds` to `5` (instead of the `1s` default) so `mongosh` has time to respond in Minikube.
  - Use `strategy: type: Recreate` on single-replica database deployments using `ReadWriteOnce` PVCs to prevent `DBPathInUse` lock errors during updates.
- **Port-Forward Lifecycle:** Restarting the `ecommerce-ui` pod terminates active `kubectl port-forward` sessions—re-run the command after any rollout restart.

## Useful Commands

    # Check pod logs
    kubectl logs <pod-name> -n ecommerce-platform
    kubectl logs <pod-name> --previous -n ecommerce-platform

    # Inspect pod events (e.g., readinessProbe failures)
    kubectl describe pod <pod-name> -n ecommerce-platform

    # Verify injected environment variables
    kubectl exec -it deploy/ecommerce-ui -n ecommerce-platform -- env | grep REACT_APP

    # Inspect MongoDB products collection
    kubectl exec -it deploy/mongodb-catalog -n ecommerce-platform -- mongosh product_catalog --eval "db.getCollectionNames()"

    # Force-reset a stuck database pod lock
    kubectl scale deployment <deployment-name> --replicas=0 -n ecommerce-platform
    kubectl scale deployment <deployment-name> --replicas=1 -n ecommerce-platform

## Credits

This Kubernetes deployment uses the public Docker images from `rslim087` on Docker Hub (https://hub.docker.com/u/rslim087).