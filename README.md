# Kubernetes-Based Microservices Voting Application

![Kubernetes Microservices Banner](docs/images/k8s_github_banner.jpg)

[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.20+-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Python](https://img.shields.io/badge/Python-Voting_App-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Node.js](https://img.shields.io/badge/Node.js-Result_App-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![.NET](https://img.shields.io/badge/.NET-Worker_Service-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![Redis](https://img.shields.io/badge/Redis-Queue_Store-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

---

## Overview

This repository contains the declarative Kubernetes manifests and deployment specifications for orchestrating a polyglot microservices voting application based on the Docker Example Voting Application architecture. 

The application components—comprising a Python front-end voting web application, a Redis key-value memory store/queue, a .NET background worker process, a PostgreSQL relational database, and a Node.js web application for real-time result visualization—are deployed onto a Kubernetes cluster using native **Deployments** and **Services**.

This project demonstrates core Kubernetes orchestration skills, including workload management via Deployments, intra-cluster service discovery using CoreDNS, internal and external networking via ClusterIP and LoadBalancer service primitives, environment variable injection, and decoupled microservice communication.

### Project Scope

This project focuses on deploying and orchestrating the pre-built Docker Example Voting Application on Kubernetes. The application containers were already provided as Docker images. My work focused on creating and configuring the Kubernetes Deployments, Services, networking, service discovery, replica management, and deployment troubleshooting.

---

## Architecture

![Kubernetes Main Architecture](docs/images/k8s_main_architecture.jpg)

### Application Architecture & Data Flow

The application follows an asynchronous event-driven data flow across polyglot microservices:

```text
User (Voter)
  │
  ▼
[ Voting Application ] (Python / Port 80 / 2 Replicas)
  │
  │ (In-memory vote queue write)
  ▼
[ Redis ] (Key-Value Store / Service: redis / Port 6379 / 1 Replica)
  ▲
  │ (Polls & consumes pending votes)
  │
[ Worker Application ] (.NET / Background Process / 1 Replica)
  │
  │ (Persists processed vote totals)
  ▼
[ PostgreSQL ] (Database / Service: db / Port 5432 / 1 Replica)
  ▲
  │ (Queries aggregated vote counts)
  │
[ Result Application ] (Node.js / Port 80 / 1 Replica)
  ▲
  │
User (Observer)
```

1. **Voting Application (User-Facing)**: A Python web application serving the front-end interface where users cast votes (e.g., "Cats" vs "Dogs"). Votes are pushed instantly to an in-memory Redis queue.
2. **Redis (Internal Service)**: An in-memory key-value cache and message broker operating on port `6379`, holding incoming votes temporarily before processing.
3. **Worker (.NET Processing Service)**: A non-exposed background worker application that continuously polls Redis for new votes, processes the payload, and inserts/updates the aggregated vote tallies into PostgreSQL.
4. **PostgreSQL (Internal Data Store)**: A relational database running on port `5432` providing persistent storage for vote totals.
5. **Result Application (User-Facing)**: A Node.js web application serving real-time voting results queried directly from the PostgreSQL database.

---

## Kubernetes Architecture

![Kubernetes Deployment Hierarchy](docs/images/k8s_deployment_hierarchy.jpg)

The workloads in this cluster follow the standard Kubernetes object model hierarchy:

$$\text{Deployment} \longrightarrow \text{ReplicaSet} \longrightarrow \text{Pods} \longrightarrow \text{Containers}$$

- **Deployments**: Define the desired state for each workload (e.g., image version, container ports, replica count). The `voting-app-deployment` is configured with `replicas: 2` for replica-based scaling of the stateless Voting App, while background services maintain `replicas: 1`.
- **ReplicaSets**: Automatically managed by Deployments to maintain the specified number of active Pod instances and facilitate declarative rolling updates.
- **Pods**: Co-located containers sharing network namespaces and Pod IP addresses within the cluster overlay network.
- **Services**: Abstract stable network IP addresses and DNS records in front of dynamic, ephemeral Pods, enabling seamless intra-cluster and extra-cluster communication.

---

## Implemented Components Matrix

The table below details the exact workloads and services defined in the repository's Kubernetes manifests:

| Component | Technology | Container Image | Port(s) | Kubernetes Resource | Service Name | Service Type | Replicas | Purpose |
|---|---|---|---|---|---|---|---|---|
| **Voting App** | Python | `dockersamples/examplevotingapp_vote` | `80` | Deployment & Service | `voting-service` | `LoadBalancer` | `2` | User-facing voting interface |
| **Redis** | Redis | `redis` | `6379` | Deployment & Service | `redis` | `ClusterIP` | `1` | In-memory vote queue |
| **Worker** | .NET | `dockersamples/examplevotingapp_worker` | N/A | Deployment | N/A | N/A | `1` | Background vote processing |
| **PostgreSQL** | PostgreSQL | `postgres:9.4` | `5432` | Deployment & Service | `db` | `ClusterIP` *(implicit)* | `1` | Relational storage for vote counts |
| **Result App** | Node.js | `dockersamples/examplevotingapp_result` | `80` | Deployment & Service | `result-service` | `LoadBalancer` | `1` | User-facing live results view |

---

## Kubernetes Service Discovery & Networking

![Kubernetes Service Discovery](docs/images/k8s_service_discovery.jpg)

Kubernetes Pods are ephemeral; whenever a Pod restarts or dies, it receives a new IP address. Direct communication between microservices via Pod IPs is fragile and bad practice. 

This implementation leverages **Kubernetes Cluster Internal DNS Service Discovery** to decouple service endpoints:

### 1. Redis Service Discovery (`redis:6379`)
- **Manifest**: `redis-service.yml`
- **Metadata Name**: `redis`
- **Port Mapping**: Service Port `6379` $\rightarrow$ TargetPort `6379`
- **Mechanism**: The Python `voting-app` and .NET `worker` connect directly to hostname `redis` on port `6379`. CoreDNS resolves `redis` to the ClusterIP assigned to the `redis` Service, which automatically proxies traffic to the active Redis Pod matching selector `name: redis-pod`.

### 2. Database Service Discovery (`db:5432`)
- **Manifest**: `postgres-service.yml`
- **Metadata Name**: `db`
- **Port Mapping**: Service Port `5432` $\rightarrow$ TargetPort `5432`
- **Mechanism**: Both the .NET `worker` and Node.js `result-app` are hardcoded to query database host `db` on port `5432`. The `postgres-service.yml` defines `metadata.name: db`, registering `db` with CoreDNS and routing requests seamlessly to the PostgreSQL Pod matching selector `name: postgres-pod`.

---

## Labels and Selectors

Labels and Selectors are the core mechanism used by Kubernetes Services to dynamically group and route traffic to backend Pods.

```text
[ Service Selector ]  ──(Matches Labels)──>  [ Pod Metadata Labels ]  ──(Routes Traffic)──>  [ Pod Containers ]
```

### Real Manifest Examples:

#### 1. PostgreSQL Matching Pattern
- **Pod Labels** (`postgres-deployment.yml`):
  ```yaml
  labels:
    name: postgres-pod
    app: voting-app
  ```
- **Service Selector** (`postgres-service.yml`):
  ```yaml
  selector:
    name: postgres-pod
    app: voting-app
  ```

#### 2. Voting Application Matching Pattern
- **Pod Labels** (`voting-app-deployment.yml`):
  ```yaml
  labels:
    name: voting-app-pod
    app: voting-app
  ```
- **Service Selector** (`voting-app-service.yml`):
  ```yaml
  selector:
    name: voting-app-pod
    app: voting-app
  ```

> **Key Takeaway**: The Service metadata name (e.g., `db`) defines the DNS hostname used by applications, whereas the `spec.selector` specifies which Pod labels to target. Pod names and Service names do not need to be identical.

---

## Environment Configuration

The PostgreSQL deployment configures database access via container environment variables defined in `postgres-deployment.yml`:

```yaml
env:
  - name: POSTGRES_HOST_AUTH_METHOD
    value: trust
  - name: POSTGRES_USER
    value: "postgres"
  - name: POSTGRES_PASSWORD
    value: "postgres"
```

- `POSTGRES_HOST_AUTH_METHOD=trust`: Configures PostgreSQL to allow incoming client connections without requiring password verification within the local container network boundary.
- `POSTGRES_USER=postgres`: Specifies the superuser database account name created upon initialization.
- `POSTGRES_PASSWORD=postgres`: Sets the default password for the `postgres` user account.

> **Note**: The PostgreSQL configuration uses simplified credentials for local learning/testing purposes and is not intended for production.

---

## Kubernetes Manifests Breakdown

### 1. [`postgres-deployment.yml`](file:///c:/Users/devip/Desktop/AntiGravityMiniProj/k8s-miniproject-voting-app-withDeployment/postgres-deployment.yml)
- **Resource**: `Deployment` (`apiVersion: apps/v1`)
- **Purpose**: Manages the single replica PostgreSQL container running `postgres:9.4`. Exposes `containerPort: 5432` and passes environment variables required for initialization.

### 2. [`postgres-service.yml`](file:///c:/Users/devip/Desktop/AntiGravityMiniProj/k8s-miniproject-voting-app-withDeployment/postgres-service.yml)
- **Resource**: `Service` (`apiVersion: v1`)
- **Purpose**: Exposes an internal `ClusterIP` endpoint under the DNS name `db` listening on port `5432`, binding to Pods labeled `name: postgres-pod`.

### 3. [`redis-deployment.yml`](file:///c:/Users/devip/Desktop/AntiGravityMiniProj/k8s-miniproject-voting-app-withDeployment/redis-deployment.yml)
- **Resource**: `Deployment` (`apiVersion: apps/v1`)
- **Purpose**: Manages a single replica Redis container (`redis`) exposing `containerPort: 6379` for temporary vote queueing.

### 4. [`redis-service.yml`](file:///c:/Users/devip/Desktop/AntiGravityMiniProj/k8s-miniproject-voting-app-withDeployment/redis-service.yml)
- **Resource**: `Service` (`apiVersion: v1`)
- **Purpose**: Creates an internal `ClusterIP` service named `redis` listening on port `6379`, forwarding traffic to Pods labeled `name: redis-pod`.

### 5. [`voting-app-deployment.yml`](file:///c:/Users/devip/Desktop/AntiGravityMiniProj/k8s-miniproject-voting-app-withDeployment/voting-app-deployment.yml)
- **Resource**: `Deployment` (`apiVersion: apps/v1`)
- **Purpose**: Deploys `2` replicas of the Python voting web app (`dockersamples/examplevotingapp_vote`) listening on `containerPort: 80` to run 2 replicas of the stateless Voting App for replica-based scaling.

### 6. [`voting-app-service.yml`](file:///c:/Users/devip/Desktop/AntiGravityMiniProj/k8s-miniproject-voting-app-withDeployment/voting-app-service.yml)
- **Resource**: `Service` (`apiVersion: v1`)
- **Purpose**: Exposes the Python voting front-end externally via a `LoadBalancer` service type on port `80`, distributing incoming user traffic across the 2 voting Pods.

### 7. [`worker-app-deployment.yml`](file:///c:/Users/devip/Desktop/AntiGravityMiniProj/k8s-miniproject-voting-app-withDeployment/worker-app-deployment.yml)
- **Resource**: `Deployment` (`apiVersion: apps/v1`)
- **Purpose**: Runs a single replica .NET worker background process (`dockersamples/examplevotingapp_worker`). Does not expose ports or require a Service since it operates purely as a client consuming from `redis:6379` and writing to `db:5432`.

### 8. [`result-app-deployment.yml`](file:///c:/Users/devip/Desktop/AntiGravityMiniProj/k8s-miniproject-voting-app-withDeployment/result-app-deployment.yml)
- **Resource**: `Deployment` (`apiVersion: apps/v1`)
- **Purpose**: Deploys `1` replica of the Node.js results web app (`dockersamples/examplevotingapp_result`) listening on `containerPort: 80`.

### 9. [`result-app-service.yml`](file:///c:/Users/devip/Desktop/AntiGravityMiniProj/k8s-miniproject-voting-app-withDeployment/result-app-service.yml)
- **Resource**: `Service` (`apiVersion: v1`)
- **Purpose**: Exposes the Node.js results UI externally using a `LoadBalancer` service type on port `80`.

---

## Prerequisites

Ensure the following tools and environment are available:
- Kubernetes cluster
- kubectl
- Minikube (for local execution)

---

## Deployment & Verification

### 1. Apply All Manifests
Deploy the complete microservices stack using `kubectl`:

```bash
kubectl apply -f .
```

### 2. Verify Workload Deployments & Pods
Ensure all 5 deployments are healthy and desired replica counts are ready:

```bash
kubectl get deployments
kubectl get pods -o wide --show-labels
```

*Expected Output*:
```text
NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
postgres-deployment      1/1     1            1           2m
redis-deployment         1/1     1            1           2m
result-app-deployment    1/1     1            1           2m
voting-app-deployment    2/2     2            2           2m
worker-app-deployment    1/1     1            1           2m
```

### 3. Verify Services & Endpoints
Confirm that Services are mapped to valid backend Pod IP endpoints:

```bash
kubectl get services
kubectl get endpoints db redis voting-service result-service
```

*Expected Output*:
```text
NAME             TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)        AGE
db               ClusterIP      10.96.142.18    <none>        5432/TCP       2m
redis            ClusterIP      10.96.220.45    <none>        6379/TCP       2m
result-service   LoadBalancer   10.96.180.99    <pending>     80:31245/TCP   2m
voting-service   LoadBalancer   10.96.210.12    <pending>     80:30123/TCP   2m

NAME             ENDPOINTS                         AGE
db               10.244.0.15:5432                  2m
redis            10.244.0.14:6379                  2m
result-service   10.244.0.18:80                    2m
voting-service   10.244.0.16:80,10.244.0.17:80     2m
```

### 4. Access the Application
Access the exposed LoadBalancer services using Minikube:

```bash
# Access Voting Application UI
minikube service voting-service

# Access Result Application UI
minikube service result-service
```

### 5. Cleanup
To delete all deployed resources from the cluster:

```bash
kubectl delete -f .
```

---

## Practical Troubleshooting Guide

Here is a practical operational guide for diagnosing potential deployment issues within this microservices stack:

### Scenario 1: `ImagePullBackOff` or `ErrImagePull` on Pods
- **Symptom**: Pod status shows `ImagePullBackOff` when running `kubectl get pods`.
- **Diagnostic Command**:
  ```bash
  kubectl describe pod <pod-name>
  ```
- **What to Check**: Inspect the `Events` section at the bottom of the command output for registry authentication or typo errors in `image:`.
- **Resolution**: Verify image tag syntax (e.g., `dockersamples/examplevotingapp_vote` or `postgres:9.4`) and ensure node internet access to Docker Hub.

### Scenario 2: Service Has No Active Endpoints (`<none>`)
- **Symptom**: Application cannot reach `redis` or `db`, and `kubectl get endpoints <service-name>` shows `<none>`.
- **Diagnostic Commands**:
  ```bash
  kubectl describe service redis
  kubectl get pods --show-labels
  ```
- **What to Check**: Compare the Service `Selector` field against the actual `labels` defined under the Pod template (`spec.template.metadata.labels`).
- **Resolution**: Fix mismatches in `selector`. For instance, ensure `postgres-service.yml` has `name: postgres-pod` and `app: voting-app` matching `postgres-deployment.yml`.

### Scenario 3: Worker App Cannot Connect to Redis (`redis:6379`)
- **Symptom**: `worker-app` container logs report connection timeout or failed resolution to host `redis`.
- **Diagnostic Commands**:
  ```bash
  kubectl logs -l name=worker-app-pod
  kubectl get service redis
  ```
- **What to Check**: Verify that `redis-service.yml` `metadata.name` is exactly `redis`. If the service is named `redis-service`, internal DNS resolution for `redis` will fail.
- **Resolution**: Rename the Redis Service metadata to `name: redis`.

### Scenario 4: Worker App Cannot Connect to PostgreSQL (`db:5432`)
- **Symptom**: `worker-app` pod crashes or logs database connection errors to host `db`.
- **Diagnostic Commands**:
  ```bash
  kubectl logs -l name=worker-app-pod
  kubectl describe service db
  ```
- **What to Check**: Ensure `postgres-service.yml` `metadata.name` is set to `db` and port is `5432`. Also verify PostgreSQL environment variables in `postgres-deployment.yml`.
- **Resolution**: Confirm `POSTGRES_HOST_AUTH_METHOD=trust` is present and service name is `db`.

---

## Key DevOps Concepts Demonstrated

- **Multi-Service Workload Orchestration**: Managing heterogeneous application stacks (Python, Node.js, .NET, Redis, Postgres) using declarative YAML manifests.
- **Decoupled Architecture**: Separating web front-ends, message queues, processing workers, and storage back-ends into isolated containerized workloads.
- **Internal Service Discovery**: Utilizing Kubernetes internal CoreDNS for automatic name resolution (`redis`, `db`).
- **Network Traffic Management**: Configuring `ClusterIP` for private intra-cluster communication and `LoadBalancer` for external ingress.
- **Dynamic Pod Targetting**: Leveraging label metadata and service selectors to maintain stable networking over ephemeral Pod instances.
- **Replica-Based Scaling**: Running 2 replicas of the stateless Voting App (`voting-app`) to scale front-end workloads and balance traffic load.

---

## Repository Structure

```text
.
├── README.md                          # Primary project documentation
├── .gitignore                         # Git ignore configuration
├── postgres-deployment.yml            # PostgreSQL Deployment manifest
├── postgres-service.yml               # PostgreSQL Service manifest ('db')
├── redis-deployment.yml               # Redis Deployment manifest
├── redis-service.yml                  # Redis Service manifest ('redis')
├── result-app-deployment.yml          # Result Web App Deployment manifest
├── result-app-service.yml             # Result Web App LoadBalancer Service manifest
├── voting-app-deployment.yml          # Voting Web App Deployment manifest (2 Replicas)
├── voting-app-service.yml             # Voting Web App LoadBalancer Service manifest
├── worker-app-deployment.yml          # .NET Background Worker Deployment manifest
└── docs/
    └── images/                        # High-resolution visual diagrams
        ├── k8s_github_banner.jpg
        ├── k8s_main_architecture.jpg
        ├── k8s_service_discovery.jpg
        └── k8s_deployment_hierarchy.jpg
```

---

## Key Takeaways

From an engineering perspective, this project highlights how Kubernetes simplifies microservice orchestration through declarative state management. By defining application workloads as `Deployments` and networking contracts as `Services`, the cluster automatically handles container instantiation, internal DNS registration, traffic routing, and replica maintenance. 

Configuring internal service names (`redis`, `db`) to match hardcoded microservice dependencies demonstrates a fundamental DevOps pattern: abstracting infrastructure networking away from application code.

---

## Future Improvements [NOT IMPLEMENTED]

> [!NOTE]
> The features below represent logical enterprise production enhancements for future iterations and are **NOT currently implemented** in this project baseline:

- **ConfigMaps & Secrets**: Extract plain-text environment variables (`POSTGRES_USER`, `POSTGRES_PASSWORD`) into encrypted Kubernetes `Secrets` and externalize non-sensitive configurations into `ConfigMaps`.
- **Persistent Storage (PV & PVC)**: Implement `PersistentVolumeClaims` backed by cloud storage (e.g., AWS EBS, EFS, or CSI driver) to prevent PostgreSQL data loss on Pod eviction.
- **StatefulSets**: Refactor the database tier from a `Deployment` to a `StatefulSet` for ordered deployment and stable network identifiers.
- **Health Checks & Probes**: Add `livenessProbe` and `readinessProbe` to container specifications to detect application deadlocks and route traffic only to ready containers.
- **Ingress Controller**: Replace `LoadBalancer` services with an NGINX Ingress Controller to route traffic via a single external IP address with SSL/TLS termination.
- **Horizontal Pod Autoscaler (HPA)**: Configure HPA based on CPU/memory utilization to dynamically scale front-end voting Pods under high traffic load.
- **Helm Package Management**: Templatize manifest files into reusable Helm charts for environment parameterization (Dev, Staging, Prod).
- **CI/CD Automation**: Implement GitHub Actions or Jenkins pipelines for automated image building, vulnerability scanning, and `kubectl` deployment workflows.
- **Observability Stack**: Deploy Prometheus and Grafana for metrics collection and visual monitoring.

---

## Author

**DevOps / Cloud Engineer**  
GitHub: [Degu22](https://github.com/Degu22)  
Repository: [kubernetes-voting-app](https://github.com/Degu22/kubernetes-voting-app.git)
