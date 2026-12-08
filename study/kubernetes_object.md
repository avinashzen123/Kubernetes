# Kubernetes Objects

## What is a Kubernetes Object?

A **Kubernetes Object** is a persistent entity in the Kubernetes system. Kubernetes uses these objects to represent the state of your cluster—what containerized apps are running, which nodes they run on, what resources they can use, and how they expose or store data.

Every Kubernetes object is driven by two core fields:
- **`spec` (Desired State):** What *you* tell Kubernetes you want (e.g., "run 3 replicas of `nginx`").
- **`status` (Current State):** What Kubernetes *observes* is actually happening right now (e.g., "2 replicas are running, 1 is starting").

Kubernetes controllers continuously watch objects via `kube-apiserver` and work to make `status` match `spec`.

### Object Lifecycle (Desired vs. Current State)

```mermaid
flowchart TB
    User["User / kubectl (YAML Manifest)"]
    API["kube-apiserver"]
    ETCD["etcd (Stores Object spec and status)"]
    Ctrl["Controller (Reconciliation Loop)"]
    Node["Worker Node (kubelet runs Pod)"]

    User -->|"1. Apply desired state (spec)"| API
    API -->|"2. Save object"| ETCD
    Ctrl -->|"3. Watch spec vs status"| API
    Ctrl -->|"4. Create or fix resources"| API
    API -->|"5. Instruct node"| Node
    Node -.->|"6. Report actual status"| API
```

---

## Anatomy of a Kubernetes Object (YAML)

Almost every Kubernetes object manifest has four top-level fields:

```yaml
apiVersion: apps/v1          # API group and version for this object
kind: Deployment             # Type of Kubernetes object
metadata:                    # Data that uniquely identifies the object
  name: web-app
  namespace: default
  labels:
    app: web
spec:                        # Desired state for the object
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.25
          ports:
            - containerPort: 80
```

| Field | Purpose |
| :--- | :--- |
| `apiVersion` | Which Kubernetes API version creates this object (`v1`, `apps/v1`, `networking.k8s.io/v1`, etc.). |
| `kind` | What type of object you want (`Pod`, `Deployment`, `Service`, etc.). |
| `metadata` | Name, `namespace`, `uid`, `labels`, and `annotations`. |
| `spec` | The desired configuration you want Kubernetes to maintain. |
| `status` | *(Added by Kubernetes)* Live state reported by the cluster. |

---

## Core Workload Objects

### 1. Pod
A **Pod** is the smallest deployable unit in Kubernetes. Instead of running containers directly, Kubernetes wraps one or more tightly coupled containers inside a Pod.

- Contains and runs one or multiple containers.
- Container inside a pod can communicate via localhost
- Pods are designed to be ephemeral, meaning they are not persistent and can be easily recreated.
- **Shared Network:** All containers in a Pod share the same IP address and port space (`localhost`).
- **Shared Storage:** Containers in the same Pod can share mounted `Volumes`.
- **Ephemeral:** Pods are disposable. If a Pod dies or a node fails, Kubernetes does not repair that Pod—a controller creates a brand-new Pod (with a new IP).
- **Lifecycle Phases:** `Pending` -> `Running` -> `Succeeded` / `Failed` (or `Unknown`).

```mermaid
flowchart TB
    subgraph Pod["Pod (Shared IP: 10.244.1.15)"]
        direction TB
        Vol["Shared Volume (e.g., emptyDir / PVC)"]
        C1["Main App Container (Port 8080)"]
        C2["Sidecar Container (e.g., Log Agent)"]

        C1 --- Vol
        C2 --- Vol
    end
```

---

### 2. ReplicaSet
A **ReplicaSet** ensures that a specified number of identical Pod replicas are running at any given time.

- Matches Pods using `selector` labels.
- If a Pod crashes, it starts a new one; if too many exist, it deletes extras.
- In practice, you rarely create ReplicaSets directly—you use a **Deployment**, which manages ReplicaSets for you.

---

### 3. Deployment
A **Deployment** manages ReplicaSets and provides declarative **rolling updates**, **scaling**, and **rollbacks** for stateless applications.

- Updating the container image creates a new ReplicaSet and gradually shifts Pods from the old ReplicaSet to the new one with zero downtime.

```mermaid
flowchart TB
    Dep["Deployment (web-app, replicas: 3)"]
    RSNew["ReplicaSet v2 (Active: 3 Pods)"]
    RSOld["ReplicaSet v1 (Scaled down: 0 Pods)"]
    P1["Pod v2-a"]
    P2["Pod v2-b"]
    P3["Pod v2-c"]

    Dep -->|"Manages"| RSNew
    Dep -->|"Keeps history for rollback"| RSOld
    RSNew --> P1
    RSNew --> P2
    RSNew --> P3
```

---

### 4. StatefulSet
A **StatefulSet** manages **stateful applications** (such as PostgreSQL, MongoDB, Kafka, or Redis) where Pod identity and storage must persist across restarts.

- **Stable Network Names:** Pods get predictable names (`db-0`, `db-1`, `db-2`).
- **Ordered Operations:** Created, scaled, and updated sequentially.
- **Persistent Storage:** Each Pod keeps its own dedicated `PersistentVolumeClaim` even if rescheduled to another node.

---

### 5. DaemonSet
A **DaemonSet** ensures that a copy of a Pod runs on **every** (or matching) Worker Node in the cluster.

- Automatically adds a Pod when a new node joins the cluster and removes it when a node leaves.
- **Common uses:** Log collectors (Fluentd), node monitoring agents (Prometheus Node Exporter), and cluster networking plugins (CNI).

---

### 6. Job and CronJob
- **Job:** Creates one or more Pods and ensures a specified number of them successfully run to completion (e.g., database migrations, batch data processing).
- **CronJob:** Creates `Job` objects on a recurring schedule using cron syntax (e.g., nightly backups).

---

## Networking Objects

### 7. Service
Because Pods are ephemeral and get new IPs whenever replaced, a **Service** provides a **stable virtual IP, port, and DNS name** in front of a set of Pods matched by labels.

| Service Type | Scope and Behavior |
| :--- | :--- |
| **`ClusterIP`** *(default)* | Internal virtual IP reachable only inside the cluster. |
| **`NodePort`** | Exposes the Service on a static port (`30000–32767`) on every Worker Node's IP. |
| **`LoadBalancer`** | Provisions an external cloud load balancer (AWS/GCP/Azure) pointing to the Service. |
| **`ExternalName`** | Maps the Service name to an external DNS name via a CNAME record. |

```mermaid
flowchart TB
    Client["Client Pod or Caller"]
    Svc["Service (web-svc, ClusterIP: 10.96.10.20)"]
    P1["Pod 1 (10.244.1.5, label app=web)"]
    P2["Pod 2 (10.244.2.8, label app=web)"]
    P3["Pod 3 (10.244.3.4, label app=web)"]

    Client -->|"Calls web-svc:80"| Svc
    Svc -->|"Load balances via Endpoints"| P1
    Svc -->|"Load balances via Endpoints"| P2
    Svc -->|"Load balances via Endpoints"| P3
```

---

### 8. Ingress
An **Ingress** manages external **HTTP/HTTPS** access to Services in a cluster (Layer 7 routing).

- Routes traffic by **hostname** (`api.example.com`) or **URL path** (`/api`, `/web`).
- Handles **TLS/SSL termination** in one place.
- Requires an **Ingress Controller** (such as NGINX Ingress Controller, Traefik, or cloud load balancer controller) running in the cluster to fulfill the rules.

```mermaid
flowchart TB
    Internet["External User (HTTPS)"]
    IC["Ingress Controller + Ingress Rules"]
    S1["Service: web-svc (/app)"]
    S2["Service: api-svc (/api)"]
    WP["Web Pods"]
    AP["API Pods"]

    Internet --> IC
    IC -->|"Path /app"| S1
    IC -->|"Path /api"| S2
    S1 --> WP
    S2 --> AP
```

---

## Configuration & Storage Objects

### 9. ConfigMap
A **ConfigMap** stores **non-sensitive** configuration data as key-value pairs or config files, decoupling configuration from container images.

- Consumed by Pods as **environment variables**, **command-line arguments**, or **mounted config files**.

---

### 10. Secret
A **Secret** is similar to a ConfigMap, but specifically for **sensitive data** (passwords, API tokens, SSH keys, TLS certificates).

- Values are base64-encoded in YAML (and should be encrypted at rest in `etcd` and protected with RBAC).
- Consumed as environment variables or mounted in-memory (`tmpfs`) files inside Pods.

---

### 11. PersistentVolume (PV), PersistentVolumeClaim (PVC), and StorageClass
Container filesystems are temporary—when a container restarts, files inside it are lost. Kubernetes separates storage provisioning from Pod usage:

- **`PersistentVolume (PV)`:** A piece of cluster storage (cloud disk, NFS, local disk) provisioned by an admin or dynamically via a `StorageClass`.
- **`PersistentVolumeClaim (PVC)`:** A request for storage by a user/Pod (e.g., "give me 10Gi with `ReadWriteOnce`").
- **`StorageClass`:** Defines storage tiers (e.g., `standard`, `ssd-fast`) for automatic dynamic PV creation.

```mermaid
flowchart TB
    Pod["Pod (mounts /data)"]
    PVC["PersistentVolumeClaim (Requests 10Gi)"]
    SC["StorageClass (Dynamic Provisioner)"]
    PV["PersistentVolume (10Gi Disk)"]
    Disk["Actual Cloud / Network Storage"]

    Pod -->|"Uses"| PVC
    PVC -->|"Binds to"| PV
    SC -.->|"Dynamically creates"| PV
    PV -->|"Backed by"| Disk
```

---

## Organization & Access Objects

### 12. Namespace
A **Namespace** divides one physical cluster into multiple virtual sub-clusters for isolation, team boundaries, and resource quotas.

- Built-in namespaces: `default`, `kube-system` (control plane/cluster components), `kube-public`, `kube-node-lease`.
- Custom namespaces: e.g., `dev`, `staging`, `prod`.
- **Note:** Most objects (`Pod`, `Deployment`, `Service`, `ConfigMap`) are namespaced; cluster-wide objects (`Node`, `PersistentVolume`, `Namespace`, `ClusterRole`) are not.

---

### 13. Labels, Selectors, and Annotations
- **Labels (`key: value`):** Identifying tags attached to objects (e.g., `app: web`, `env: prod`). **Selectors** filter objects by labels—this is how Services find Pods and Deployments track ReplicaSets.
- **Annotations:** Non-identifying metadata for tools and humans (e.g., build SHA, Ingress configuration flags, owner notes). You cannot select objects by annotations.

---

### 14. ServiceAccount and RBAC Objects
- **`ServiceAccount`:** Identity assigned to Pods so workloads inside the cluster can authenticate to the Kubernetes API (or cloud IAM).
- **`Role` / `ClusterRole`:** Defines *what actions* are allowed (e.g., `get`, `list`, `create` on `pods`) within a Namespace or across the whole cluster.
- **`RoleBinding` / `ClusterRoleBinding`:** Connects a `Role` or `ClusterRole` to a user, group, or `ServiceAccount`.

---

## Big Picture: How Kubernetes Objects Work Together

```mermaid
flowchart TB
    Client["External Traffic"]
    Ing["Ingress (HTTP/HTTPS Routing)"]

    subgraph NS["Namespace: prod"]
        direction TB
        Svc["Service (ClusterIP / LoadBalancer)"]
        Dep["Deployment"]
        RS["ReplicaSet"]
        Pod["Pod (with Labels: app=web)"]
        CM["ConfigMap (App Config)"]
        Sec["Secret (DB Password)"]
        PVC["PersistentVolumeClaim"]

        Svc -->|"Selects app=web"| Pod
        Dep --> RS
        RS --> Pod
        Pod -->|"Reads env/files"| CM
        Pod -->|"Reads credentials"| Sec
        Pod -->|"Mounts volume"| PVC
    end

    PV["PersistentVolume (Cluster-wide)"]
    Storage["Cloud / Physical Disk"]

    Client --> Ing
    Ing --> Svc
    PVC -->|"Binds"| PV
    PV --> Storage
```

---

## Quick Reference Summary

| Category | Object | Primary Role |
| :--- | :--- | :--- |
| **Workloads** | `Pod` | Runs one or more containers with shared IP and storage |
| | `ReplicaSet` | Maintains a fixed number of Pod copies |
| | `Deployment` | Rolling updates, scaling, and rollbacks for stateless Pods |
| | `StatefulSet` | Ordered Pods with stable names and persistent disks |
| | `DaemonSet` | Runs one Pod per node (logging, monitoring, networking) |
| | `Job` / `CronJob` | One-off or scheduled batch tasks |
| **Networking** | `Service` | Stable IP and DNS load balancing across Pods |
| | `Ingress` | HTTP/HTTPS host/path routing and TLS termination |
| **Config & Storage** | `ConfigMap` | Non-sensitive app configuration |
| | `Secret` | Passwords, tokens, and TLS keys |
| | `PV` / `PVC` / `StorageClass` | Persistent storage independent of Pod lifetime |
| **Organization & Access** | `Namespace` | Virtual isolation inside a cluster |
| | `ServiceAccount` & `RBAC` | Workload identity and API permission control |

---

## Detailed Object Guides (Diagrams, YAML Configs & Operations)

- [Pod](objects/pod.md) — Anatomy, lifecycle phases, init/sidecar containers, probes, YAML, and debugging commands
- [Deployment & ReplicaSet](objects/deployment_replicaset.md) — Rolling updates, `Recreate`, scaling, rollouts, and rollbacks
- [StatefulSet & DaemonSet](objects/statefulset_daemonset.md) — Stable identities, headless services, `volumeClaimTemplates`, and per-node agents
- [Job & CronJob](objects/job_cronjob.md) — Batch runs, parallelism, retries, cron schedules, and manual triggers
- [Service & Ingress](objects/service_ingress.md) — `ClusterIP`, `NodePort`, `LoadBalancer`, Headless Services, and Layer-7 Ingress routing
- [ConfigMap & Secret](objects/configmap_secret.md) — Environment injection, volume mounts, Secret types, and decoding
- [Volumes, PV, PVC & StorageClass](objects/volumes_storage.md) — Ephemeral vs. persistent storage, access modes, reclaim policies, and dynamic provisioning
- [Namespace, ServiceAccount & RBAC](objects/namespace_rbac.md) — Isolation, quotas, Roles/ClusterRoles, bindings, and `kubectl auth can-i`
