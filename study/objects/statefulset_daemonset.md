# StatefulSet & DaemonSet — Deep Dive

Both **StatefulSet** and **DaemonSet** manage Pods on your behalf, but solve completely different problems than a standard `Deployment`.

---

## 1. StatefulSet (Stateful Workloads)

Use a **StatefulSet** for applications where each Pod needs a **stable identity**, **ordered startup/shutdown**, and **dedicated persistent storage** (e.g., PostgreSQL, MongoDB, Kafka, Redis clusters).

```mermaid
flowchart TB
    HS["Headless Service (clusterIP: None, db-svc)"]
    STS["StatefulSet (db, replicas: 3)"]

    P0["Pod db-0 (DNS: db-0.db-svc)"]
    P1["Pod db-1 (DNS: db-1.db-svc)"]
    P2["Pod db-2 (DNS: db-2.db-svc)"]

    PVC0["PVC data-db-0"]
    PVC1["PVC data-db-1"]
    PVC2["PVC data-db-2"]

    STS -->|"1st"| P0
    STS -->|"2nd"| P1
    STS -->|"3rd"| P2
    HS -.-> P0
    HS -.-> P1
    HS -.-> P2
    P0 --> PVC0
    P1 --> PVC1
    P2 --> PVC2
```

### Deployment vs. StatefulSet
| Feature | Deployment | StatefulSet |
| :--- | :--- | :--- |
| **Pod Names** | Random hash (`web-7d9f-xk2p`) | Predictable ordinal (`db-0`, `db-1`, `db-2`) |
| **Storage** | All Pods share or use ephemeral storage | Each Pod gets its own dedicated PVC (`volumeClaimTemplates`) |
| **Network Identity** | Behind a single Service IP | Individual stable DNS (`db-0.db-svc.default.svc.cluster.local`) |
| **Scaling / Updates** | Parallel (any order) | Ordered (`0 -> 1 -> 2` up, `2 -> 1 -> 0` down) |

### StatefulSet Configuration (YAML)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: db-svc
spec:
  clusterIP: None              # Headless Service required for StatefulSet DNS
  selector:
    app: postgres
  ports:
    - port: 5432
      name: postgres
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: "db-svc"
  replicas: 3
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
        - name: postgres
          image: postgres:16
          ports:
            - containerPort: 5432
          env:
            - name: POSTGRES_PASSWORD
              value: "example"
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
```

---

## 2. DaemonSet (One Pod Per Node)

Use a **DaemonSet** when you want **exactly one Pod copy running on every Worker Node** (or on a subset of nodes matching `nodeSelector` / `nodeAffinity`).

```mermaid
flowchart TB
    DS["DaemonSet (log-agent)"]
    N1["Worker Node 1 -> Pod log-agent-a1"]
    N2["Worker Node 2 -> Pod log-agent-b2"]
    N3["Worker Node 3 -> Pod log-agent-c3"]

    DS -->|"Schedules 1 Pod"| N1
    DS -->|"Schedules 1 Pod"| N2
    DS -->|"Schedules 1 Pod"| N3
```

### Common Use Cases
- **Log collection:** Fluentd, Fluent Bit, Filebeat
- **Node monitoring:** Prometheus Node Exporter, Datadog Agent
- **Cluster networking / storage:** CNI plugins (Calico, Cilium), CSI node drivers

### DaemonSet Configuration (YAML)
```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-log-agent
  namespace: kube-system
spec:
  selector:
    matchLabels:
      app: node-log-agent
  template:
    metadata:
      labels:
        app: node-log-agent
    spec:
      tolerations:
        - operator: Exists     # Allows running on tainted/control-plane nodes too
      containers:
        - name: fluent-bit
          image: fluent/fluent-bit:3.0
          volumeMounts:
            - name: varlog
              mountPath: /var/log
              readOnly: true
      volumes:
        - name: varlog
          hostPath:
            path: /var/log
```

---

## Operations & Commands

```sh
# StatefulSet operations
kubectl apply -f statefulset.yaml
kubectl get statefulsets            # Short: sts
kubectl get pvc                     # Notice PVCs remain even if StatefulSet scales down!
kubectl scale sts/db --replicas=5
kubectl rollout status sts/db

# Connect directly to a specific StatefulSet Pod
kubectl exec -it db-0 -- /bin/bash

# Delete StatefulSet (Note: PVCs are NOT auto-deleted to protect data!)
kubectl delete sts db
kubectl delete pvc data-db-0 data-db-1 data-db-2

# DaemonSet operations
kubectl apply -f daemonset.yaml
kubectl get daemonsets -A           # Short: ds
kubectl describe ds node-log-agent -n kube-system
kubectl rollout status ds/node-log-agent -n kube-system
kubectl delete ds node-log-agent -n kube-system
```
