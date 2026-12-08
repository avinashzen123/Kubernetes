# Deployment & ReplicaSet — Deep Dive

A **Deployment** is the standard controller for managing **stateless applications**. It creates and owns **ReplicaSets**, which in turn maintain the desired number of identical **Pods**.

---

## Hierarchy & Rolling Update Flow

```mermaid
flowchart TB
    Dep["Deployment (web-app, replicas: 3)"]
    RS2["ReplicaSet v2 (New image: nginx:1.25)"]
    RS1["ReplicaSet v1 (Old image: nginx:1.24)"]
    P2a["Pod v2-1 (Running)"]
    P2b["Pod v2-2 (Running)"]
    P2c["Pod v2-3 (Running)"]
    P1a["Pod v1-1 (Scaled down to 0)"]

    Dep -->|"Creates and scales up"| RS2
    Dep -->|"Scales down (kept for rollback)"| RS1
    RS2 --> P2a
    RS2 --> P2b
    RS2 --> P2c
    RS1 -.-> P1a
```

### How Each Layer Works
- **ReplicaSet:** Ensures `N` Pods matching `selector` are always running. Rarely edited directly.
- **Deployment:** Manages ReplicaSet versions—allowing zero-downtime **rolling updates**, **scaling**, **pausing**, and **instant rollbacks**.

---

## Update Strategies

```mermaid
flowchart TB
    Strat["Deployment Strategy"]
    RU["RollingUpdate (Default: Zero Downtime)"]
    Rec["Recreate (Stops all old Pods before starting new ones)"]

    Strat --> RU
    Strat --> Rec
```

- **`RollingUpdate` *(default)*:** Gradually replaces old Pods with new Pods controlled by:
  - `maxSurge`: Max extra Pods allowed above `replicas` during update (e.g., `25%` or `1`).
  - `maxUnavailable`: Max Pods allowed to be unavailable during update (e.g., `25%` or `0`).
- **`Recreate`:** Terminates *all* existing Pods before creating new ones (causes brief downtime; useful when two versions cannot run simultaneously).

---

## Configuration (YAML)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
  labels:
    app: web
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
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
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "250m"
              memory: "256Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 5
            periodSeconds: 5
```

### Key Configuration Fields
| Field | Purpose |
| :--- | :--- |
| `spec.replicas` | Target number of Pod copies |
| `spec.selector` | Must match `spec.template.metadata.labels` (`matchLabels` or `matchExpressions`) |
| `spec.strategy.type` | `RollingUpdate` or `Recreate` |
| `spec.revisionHistoryLimit` | Number of old ReplicaSets kept for `kubectl rollout undo` (default: `10`) |
| `spec.minReadySeconds` | Seconds a new Pod must stay Ready before continuing the rollout |

---

## Operations & Commands

### Create & Inspect
```sh
# Imperative create
kubectl create deployment web-app --image=nginx:1.25 --replicas=3

# Generate YAML template
kubectl create deployment web-app --image=nginx:1.25 --replicas=3 --dry-run=client -o yaml > deploy.yaml

# Declarative apply & inspect
kubectl apply -f deploy.yaml
kubectl get deployments
kubectl get replicasets
kubectl describe deployment web-app
```

### Scaling
```sh
# Scale up or down manually
kubectl scale deployment/web-app --replicas=5

# Autoscale based on CPU utilization (creates an HPA object)
kubectl autoscale deployment/web-app --min=2 --max=10 --cpu-percent=75
```

### Updating, Rollout Status & Rollbacks
```sh
# Update container image (triggers a new ReplicaSet & rolling update)
kubectl set image deployment/web-app nginx=nginx:1.26

# Watch rollout progress (blocks until complete or fails)
kubectl rollout status deployment/web-app

# Inspect rollout history
kubectl rollout history deployment/web-app
kubectl rollout history deployment/web-app --revision=2

# Rollback to previous revision or specific revision
kubectl rollout undo deployment/web-app
kubectl rollout undo deployment/web-app --to-revision=1

# Zero-downtime restart (e.g., to pick up updated ConfigMap/Secret)
kubectl rollout restart deployment/web-app

# Pause / resume rollouts when making multiple edits
kubectl rollout pause deployment/web-app
kubectl rollout resume deployment/web-app
```

### Delete
```sh
kubectl delete -f deploy.yaml
kubectl delete deployment web-app
```
