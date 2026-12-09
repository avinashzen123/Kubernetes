# Namespace, ServiceAccount & RBAC — Deep Dive

These objects organize a cluster into logical boundaries, enforce resource limits, and control **who can do what** against the Kubernetes API.

---

## 1. Namespace (Logical Isolation)

A **Namespace** partitions a single Kubernetes cluster into virtual sub-clusters—like separate rooms or "houses" inside one shared building.

### A. Namespace Isolation & Resource Limits

```mermaid
flowchart TB
    subgraph Cluster["Kubernetes Cluster (Shared Physical / Virtual Nodes)"]
        direction TB

        subgraph BuiltIn["Built-in Namespaces"]
            direction LR
            KS["kube-system (Control Plane, CoreDNS, CNI)"]
            DEF["default (Used when -n is omitted)"]
            KP["kube-public (Cluster-wide public info)"]
            KNL["kube-node-lease (Node heartbeats)"]
        end

        subgraph Custom["Custom Team / Env Namespaces"]
            direction LR
            DEV["dev (ResourceQuota: e.g., 4 CPU, 8Gi RAM)"]
            PROD["prod (ResourceQuota: e.g., 16 CPU, 32Gi RAM)"]
        end

        Nodes["Shared Worker Nodes (Node 1, Node 2, Node 3, ...)"]

        KS --- Nodes
        DEF --- Nodes
        KP --- Nodes
        KNL --- Nodes
        DEV --- Nodes
        PROD --- Nodes
    end
```

- **Name & Scope Isolation:** Two different Namespaces (`default` and `dev`) can both have objects with the **exact same name** (e.g., `web-pod` and `db-service`) without colliding.
- **Shared Hardware, Capped Budgets:** Namespaces are *logical* boundaries, not separate VMs—Pods from `default`, `dev`, and `prod` run across the **same Worker Nodes**. Use **`ResourceQuota`** (total CPU/RAM/storage/Pod count for a Namespace) and **`LimitRange`** (per-Pod/per-container defaults and bounds) so `dev` cannot starve `prod`.
- **Network Caveat:** Namespaces do **not** block cross-namespace network traffic by default. Use a [`NetworkPolicy`](service_ingress.md#3-networkpolicy-pod-to-pod-firewall) if you want network isolation between `dev` and `prod`.
- **Cluster-Scoped Objects (not inside any Namespace):** `Node`, `PersistentVolume`, `Namespace`, `StorageClass`, `ClusterRole`, `ClusterRoleBinding`.

---

### B. Service DNS Across Namespaces

```mermaid
flowchart TB
    subgraph NSOrders["Namespace: orders"]
        direction TB
        OrdersPod["orders-pod"]
        OrdersDB["db-service"]

        OrdersPod -->|"connect db-service (same namespace)"| OrdersDB
    end

    subgraph NSSecurity["Namespace: security"]
        direction TB
        AuthSvc["auth-svc"]
        AuthPod["auth-pod"]
    end

    OrdersPod -->|"connect auth-svc.security.svc.cluster.local"| AuthSvc
```

- **Same Namespace:** Calling `db-service` resolves automatically to the Service inside `orders`.
- **Different Namespace (Shared Platform / Team Services):** Calling `auth-svc.security.svc.cluster.local` (or `auth-svc.security`) routes across to `auth-svc` in the `security` Namespace (common for shared auth, monitoring, or messaging services).
- **Environment Isolation:** Keep separate environments like `prod` and `dev` blocked from talking to each other by adding a [`NetworkPolicy`](service_ingress.md#3-networkpolicy-pod-to-pod-firewall) (or separate clusters).

#### Kubernetes Service DNS Anatomy (`<service>.<namespace>.svc.cluster.local`)

Example: `auth-svc.security.svc.cluster.local`

| DNS Segment | Meaning |
| :--- | :--- |
| **`auth-svc`** | Name of the Kubernetes `Service` object |
| **`security`** | `Namespace` where that Service lives |
| **`svc`** | Resource type (`svc` = Service; Pods use `pod` when enabled) |
| **`cluster.local`** | Default internal cluster domain (configured in CoreDNS / kubelet) |

---

## 2. ServiceAccount & RBAC (Identity & Permissions)

**RBAC (Role-Based Access Control)** connects an identity (**Subject**) to allowed API actions (**Rules**) via a **Binding**.

```mermaid
flowchart TB
    subgraph NS["Namespace: dev (Namespace-Scoped)"]
        SA["ServiceAccount: ci-deployer"]
        RB["RoleBinding: bind-pod-reader"]
        Role["Role: pod-reader (get, list Pods in dev)"]

        SA --- RB
        RB -->|"Grants"| Role
    end

    subgraph Cluster["Cluster-Wide"]
        User["User / Group / ServiceAccount"]
        CRB["ClusterRoleBinding"]
        CR["ClusterRole: node-viewer (get, list Nodes cluster-wide)"]

        User --- CRB
        CRB -->|"Grants"| CR
    end
```

### Role vs. ClusterRole
| Object | Scope | Typical Use |
| :--- | :--- | :--- |
| **`Role` + `RoleBinding`** | Single Namespace | Allow a team or Pod to manage Pods/Deployments only inside `dev` |
| **`ClusterRole` + `ClusterRoleBinding`** | Entire Cluster | Allow viewing Nodes, PersistentVolumes, or all namespaces |
| **`ClusterRole` + `RoleBinding`** | Reusable across Namespaces | Define one `ClusterRole` (e.g., `edit`), bind it inside specific Namespaces |

---

## Configuration (YAML)

### Namespace + ResourceQuota + LimitRange
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: dev
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: dev-quota
  namespace: dev
spec:
  hard:
    pods: "20"
    requests.cpu: "4"
    requests.memory: "8Gi"
    limits.cpu: "8"
    limits.memory: "16Gi"
```

### ServiceAccount + Role + RoleBinding
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: app-reader-sa
  namespace: dev
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: dev
rules:
  - apiGroups: [""]             # "" = core API group (pods, services, configmaps)
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods-binding
  namespace: dev
subjects:
  - kind: ServiceAccount
    name: app-reader-sa
    namespace: dev
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

### How a Pod Uses a ServiceAccount

Attach the ServiceAccount in a Pod or Deployment's `spec` using `serviceAccountName`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: monitor-pod
  namespace: dev
spec:
  serviceAccountName: app-reader-sa   # Uses the SA + RoleBinding above
  containers:
    - name: app
      image: curlimages/curl
      command: ["sleep", "3600"]
```

When the Pod runs, Kubernetes automatically mounts a short-lived token and CA cert inside the container:
- `/var/run/secrets/kubernetes.io/serviceaccount/token`
- `/var/run/secrets/kubernetes.io/serviceaccount/ca.crt`
- `/var/run/secrets/kubernetes.io/serviceaccount/namespace`

#### Common Real-World Uses
1. **In-Cluster API Access:** SDKs (`client-go`, Python `kubernetes`) or `curl` inside the Pod read the mounted token to call `https://kubernetes.default.svc` (e.g., Prometheus, CI runners, Operators).
2. **Cloud IAM Without Static Keys:** Annotate the ServiceAccount to assume a cloud IAM role:
   - **AWS EKS (IRSA):** `eks.amazonaws.com/role-arn: arn:aws:iam::<account>:role/<role-name>`
   - **Google GKE (Workload Identity):** `iam.gke.io/gcp-service-account: <gcp-sa>@<project>.iam.gserviceaccount.com`
3. **Private Registry Pulls (`imagePullSecrets`):** Attach `imagePullSecrets` to a ServiceAccount so Pods using it automatically pull private images.

> **Security Tip:** If a normal application Pod does **not** need Kubernetes API access, set `automountServiceAccountToken: false` on the Pod or ServiceAccount.

---

## 3. Restricting Database Access (`RBAC` vs. `NetworkPolicy` vs. Cloud IAM)

`ServiceAccount + Role` (RBAC) only controls calls to **`kube-apiserver`**—it does **not** block TCP traffic between Pods (e.g., `backend -> postgres:5432`). Depending on what you want to protect:

| Goal | Mechanism |
| :--- | :--- |
| Restrict who can read `db-secret` or `exec` into DB Pods | **`ServiceAccount` + `Role` + `RoleBinding`** |
| Restrict which in-cluster Pods can connect to DB port `5432` | **[`NetworkPolicy`](service_ingress.md#3-networkpolicy-pod-to-pod-firewall)** (Pod firewall) or **Service Mesh** (`ServiceAccount` mTLS) |
| Authenticate Pods to a Cloud DB (RDS / Cloud SQL) without passwords | **`ServiceAccount` + Cloud IAM** (IRSA on EKS / Workload Identity on GKE) |

### Passwordless Cloud DB Auth (EKS IRSA & GKE Workload Identity)

```mermaid
flowchart TB
    Pod["App Pod (serviceAccountName: backend-sa)"]
    JWT["Mounted OIDC ServiceAccount JWT"]
    STS["AWS STS / GCP Security Token Service"]
    IAM["Cloud IAM Role / Google Service Account"]
    DB["Managed Cloud DB (AWS RDS / Google Cloud SQL)"]

    Pod -->|"1. Uses"| JWT
    JWT -->|"2. Exchanged for short-lived creds"| STS
    STS -->|"3. Assumes"| IAM
    Pod -->|"4. Connects with short-lived IAM token"| DB
    IAM -.->|"5. Verifies identity"| DB
```

#### AWS EKS (IRSA) + Amazon RDS
1. **Enable OIDC on EKS:** `eksctl utils associate-iam-oidc-provider --cluster <cluster-name> --approve`
2. **Create an IAM Role** trusting `system:serviceaccount:prod:backend-sa` with `rds-db:connect` on `arn:aws:rds-db:<region>:<account-id>:dbuser:<db-resource-id>/app_user`.
3. **Grant IAM auth inside RDS** (e.g., PostgreSQL: `CREATE USER app_user; GRANT rds_iam TO app_user;`).
4. **Annotate the `ServiceAccount` and attach it to your Deployment:**
   ```yaml
   apiVersion: v1
   kind: ServiceAccount
   metadata:
     name: backend-sa
     namespace: prod
     annotations:
       eks.amazonaws.com/role-arn: arn:aws:iam::<ACCOUNT_ID>:role/eks-rds-role
   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: backend
     namespace: prod
   spec:
     selector:
       matchLabels:
         app: backend
     template:
       metadata:
         labels:
           app: backend
       spec:
         serviceAccountName: backend-sa
         containers:
           - name: api
             image: my-api:1.0   # Uses AWS SDK generateAuthToken() as DB password
   ```

#### Google GKE (Workload Identity) + Cloud SQL
1. **Enable Workload Identity** on the GKE cluster and node pools.
2. **Create a Google Service Account (GSA)** with `roles/cloudsql.client` and `roles/cloudsql.instanceUser`, and bind the Kubernetes `ServiceAccount`:
   ```sh
   gcloud iam service-accounts add-iam-policy-binding db-client@<PROJECT_ID>.iam.gserviceaccount.com \
     --role roles/iam.workloadIdentityUser \
     --member "serviceAccount:<PROJECT_ID>.svc.id.goog[prod/backend-sa]"
   ```
3. **Add the GSA user to Cloud SQL** (`CLOUD_IAM_SERVICE_ACCOUNT` type).
4. **Annotate the `ServiceAccount` and run `cloud-sql-proxy` sidecar:**
   ```yaml
   apiVersion: v1
   kind: ServiceAccount
   metadata:
     name: backend-sa
     namespace: prod
     annotations:
       iam.gke.io/gcp-service-account: db-client@<PROJECT_ID>.iam.gserviceaccount.com
   ---
   apiVersion: apps/v1
   kind: Deployment
   metadata:
     name: backend
     namespace: prod
   spec:
     selector:
       matchLabels:
         app: backend
     template:
       metadata:
         labels:
           app: backend
       spec:
         serviceAccountName: backend-sa
         containers:
           - name: api
             image: my-api:1.0        # Connects to localhost:5432
           - name: cloud-sql-proxy
             image: gcr.io/cloud-sql-connectors/cloud-sql-proxy:2.11.0
             args:
               - "--auto-iam-authn"
               - "<PROJECT_ID>:<REGION>:<INSTANCE_NAME>"
   ```

---

## Operations & Commands

### Namespace Commands
```sh
# Create & list namespaces
kubectl create namespace dev
kubectl get namespaces                  # Short: ns

# Set default namespace for your current kubeconfig context
kubectl config set-context --current --namespace=dev

# Run a command in a specific namespace
kubectl get pods -n kube-system

# Check quotas & limits in a namespace
kubectl describe resourcequota -n dev

# Delete a namespace (WARNING: deletes ALL objects inside it!)
kubectl delete namespace dev
```

### ServiceAccount & RBAC Commands
```sh
# Imperative creation
kubectl create serviceaccount app-reader-sa -n dev
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n dev
kubectl create rolebinding read-pods-binding --role=pod-reader --serviceaccount=dev:app-reader-sa -n dev

# Inspect RBAC objects
kubectl get sa,role,rolebinding -n dev
kubectl get clusterrole,clusterrolebinding
kubectl describe role pod-reader -n dev

# Generate a short-lived token for a ServiceAccount (e.g., for CI/CD pipelines)
kubectl create token app-reader-sa -n dev

# Test permissions (Essential for debugging Forbidden errors!)
kubectl auth can-i create deployments -n dev
kubectl auth can-i get pods -n dev --as=system:serviceaccount:dev:app-reader-sa
kubectl auth can-i --list -n dev
```
