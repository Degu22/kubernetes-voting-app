# Professional LinkedIn Project Post

Copy and paste this post for your LinkedIn project update:

---

🚀 **Just published my latest hands-on Kubernetes project: Polyglot Microservices Orchestration & Service Discovery on Kubernetes!**

I recently implemented declarative Kubernetes specifications to orchestrate the multi-tier Docker Example Voting Application onto a Kubernetes cluster.

### 🏗️ **Key Engineering Highlights:**
- **Microservices Deployment**: Configured native Kubernetes `Deployments` to manage stateless web front-ends (Python Voting App scaled to 2 replicas & Node.js Result App), temporary in-memory key-value queues (Redis), background task processing (.NET Worker), and relational data storage (PostgreSQL 9.4).
- **CoreDNS Service Discovery**: Leveraged Kubernetes internal DNS resolution to establish seamless, decoupled intra-cluster communication—allowing the front-end and worker components to query `redis:6379` and `db:5432` without hardcoding ephemeral Pod IP addresses.
- **Traffic Routing & Isolation**: Implemented `ClusterIP` services for private internal backend isolation and `LoadBalancer` services to expose user-facing web entry points.
- **Label Selectors & Targetting**: Engineered precise metadata label-selector bindings ensuring reliable traffic routing across dynamic Pod lifecycle events.
- **Operational Verification & Troubleshooting**: Validated cluster state using `kubectl` inspection commands (`get pods --show-labels`, `describe svc`, `get endpoints`) and mapped out real-world diagnostic patterns for container failure modes (e.g., `ImagePullBackOff`, selector mismatches, DNS resolution failures).

Check out the full repository, architecture diagrams, and documentation on GitHub:
👉 https://github.com/Degu22/kubernetes-voting-app

#Kubernetes #DevOps #CloudNative #Docker #Microservices #ServiceDiscovery #Python #NodeJS #DotNet #PostgreSQL #Redis #K8s #Engineering
