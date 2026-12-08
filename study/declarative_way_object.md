# Imperative vs Declarative Kubernetes Usage

## Comparison Diagram

```mermaid
flowchart TB
    subgraph Imp["Imperative"]
        direction TB
        I1["kubectl create deployment ..."]
        I2["Individual commands trigger Kubernetes actions"]
        I3["Comparable to using docker run only"]

        I1 --> I2 --> I3
    end

    subgraph Dec["Declarative"]
        direction TB
        D1["kubectl apply -f config.yaml"]
        D2["Config file defines and applies desired state"]
        D3["Comparable to using Docker Compose files"]

        D1 --> D2 --> D3
    end
```

---

## Side-by-Side Breakdown

| Aspect | Imperative | Declarative *(Recommended for Projects)* |
| :--- | :--- | :--- |
| **Command** | `kubectl create deployment ...` | `kubectl apply -f config.yaml` |
| **How it works** | Individual commands are executed to trigger certain Kubernetes actions | A config file is defined and applied to change the desired state |
| **Docker analogy** | Comparable to using `docker run` only | Comparable to using Docker Compose with compose files |
| **Version control** | Hard to track history of flags/commands | YAML manifests live in Git alongside your code |
| **Cleanup** | `kubectl delete deployment <name>` | `kubectl delete -f config.yaml` |

---

## Quick Declarative Example (`config.yaml`)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: first-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: first-app
  template:
    metadata:
      labels:
        app: first-app
    spec:
      containers:
        - name: kub-first-app
          image: avinashzen123/kub-first-app
          ports:
            - containerPort: 8080
```

Apply or update anytime with:
```sh
kubectl apply -f config.yaml
```

---

## Explanation of Config YAML Keys

### 1. Top-Level Keys (Required in All Manifests)
| Key | Meaning | Common Values / Examples |
| :--- | :--- | :--- |
| **`apiVersion`** | Kubernetes API group + version for the object | `v1` (Pod, Service, ConfigMap), `apps/v1` (Deployment, StatefulSet), `networking.k8s.io/v1` (Ingress) |
| **`kind`** | Type of Kubernetes object to create | `Deployment`, `Service`, `Pod`, `ConfigMap`, `Secret`, `Ingress` |
| **`metadata`** | Identifying info for the object | `name` (required), `namespace`, `labels`, `annotations` |
| **`spec`** | Desired state configuration (structure depends on `kind`) | Replicas, containers, ports, selectors, volumes |

---

### 2. Deployment `spec` Keys
- **`spec.replicas`:** How many identical Pod instances Kubernetes should keep running (default is `1`).
- **`spec.selector.matchLabels`:** Simple exact `key: value` matching that tells the Deployment which Pods belong to it. **Must match** the labels inside `spec.template.metadata.labels`.
- **`spec.selector.matchExpressions`:** Set-based selector rules (`key`, `operator`, `values`) for more flexible matching (combined with `matchLabels` using **AND**).
  - Supported `operator` values:
    - **`In`:** Label `key` exists and matches at least one item in `values`
    - **`NotIn`:** Label `key` is absent or not in `values`
    - **`Exists`:** Label `key` is present (omit `values`)
    - **`DoesNotExist`:** Label `key` is absent (omit `values`)
  ```yaml
  selector:
    matchLabels:
      app: first-app
    matchExpressions:
      - key: env
        operator: In
        values: ["dev", "staging"]
      - key: deprecated
        operator: DoesNotExist
  ```
  *(Note: `Service.spec.selector` only supports simple `key: value` matching, not `matchExpressions`.)*
- **`spec.template`:** The Pod blueprint used whenever the Deployment creates new Pods.
  - **`template.metadata.labels`:** Labels attached to every Pod created from this template.
  - **`template.spec`:** Pod-level configuration (`containers`, `initContainers`, `volumes`, `restartPolicy`, `serviceAccountName`).

---

### 3. Container Keys (`template.spec.containers[]`)
| Key | Purpose |
| :--- | :--- |
| **`name`** | Name of the container inside the Pod (used by `kubectl logs -c` / `kubectl exec -c`). |
| **`image`** | Docker/OCI image and tag (e.g., `nginx:1.25` or `avinashzen123/kub-first-app:1`). |
| **`imagePullPolicy`** | When to pull the image: `IfNotPresent`, `Always` (default for `:latest`), or `Never`. |
| **`ports[].containerPort`** | Port the app listens on inside the container (informational + referenced by Services). |
| **`env` / `envFrom`** | Inject environment variables directly or from a `ConfigMap` / `Secret`. |
| **`resources`** | `requests` (minimum CPU/memory guaranteed for scheduling) and `limits` (maximum allowed). |
| **`livenessProbe` / `readinessProbe`** | Health checks: `livenessProbe` restarts stuck containers; `readinessProbe` controls when a Pod receives Service traffic. |
| **`volumeMounts`** | Connects a Pod-level `volumes` entry to a directory path inside the container (`mountPath`). |

---

### 4. Common Service YAML Keys
When exposing a Deployment declaratively, you pair it with a `Service` manifest (either in a separate file or in the same file separated by `---`):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: first-app-svc
spec:
  type: LoadBalancer        # ClusterIP (default), NodePort, or LoadBalancer
  selector:
    app: first-app          # Routes traffic to Pods with this label
  ports:
    - protocol: TCP
      port: 80              # Port the Service exposes
      targetPort: 8080      # Port the container listens on
```

- **`spec.type`:** How the Service is exposed (`ClusterIP`, `NodePort`, or `LoadBalancer`).
- **`spec.selector`:** Matches Pod `labels` so the Service knows which Pods to forward traffic to.
- **`spec.ports[].port`:** External/cluster port on the Service itself.
- **`spec.ports[].targetPort`:** Port inside the target Pod/container (defaults to `port` if omitted).
- **`spec.ports[].nodePort`:** *(Optional)* Specific port (`30000–32767`) opened on every Worker Node for `NodePort` / `LoadBalancer` Services.

> **Tip:** You can combine multiple objects (like a `Deployment` and a `Service`) in one `config.yaml` file by separating them with `---` on its own line.
