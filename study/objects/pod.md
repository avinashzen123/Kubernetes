# Pod — Deep Dive

A **Pod** is the smallest deployable unit in Kubernetes. Rather than running individual containers directly on a node, Kubernetes wraps one or more tightly coupled containers inside a Pod that share **networking**, **storage**, and a **lifecycle**.

---

## Architecture & Anatomy

```mermaid
flowchart TB
    subgraph Pod["Pod (Shared IP: 10.244.1.12, localhost)"]
        direction TB
        Init["Init Container (runs first to completion)"]
        Main["Main App Container (Port 8080)"]
        Side["Sidecar Container (Log / Metrics Agent)"]
        Vol["Shared Volume (emptyDir / PVC)"]

        Init -->|"1. Prepares config/data"| Vol
        Main ---|"2. Reads/writes"| Vol
        Side ---|"3. Ships logs from"| Vol
        Main <-->|"Talks via localhost"| Side
    end
```

### Key Characteristics
- **Shared Network Namespace:** Containers inside a Pod share one IP address and port space (`localhost`). Two containers in the same Pod cannot bind to the same port.
- **Shared Storage:** Volumes defined at the Pod level (`spec.volumes`) can be mounted into any container inside that Pod (`volumeMounts`).
- **Ephemeral by Design:** Pods are never "repaired" in place. If a Pod crashes or its Node dies, a controller replaces it with a brand-new Pod (and a new IP).

---

## Pod Lifecycle & Phases

```mermaid
flowchart TB
    Pending["Pending (Accepted, pulling images / waiting for Node)"]
    Running["Running (Scheduled on Node, at least 1 container running)"]
    Succeeded["Succeeded (All containers exited with code 0)"]
    Failed["Failed (At least 1 container exited non-zero)"]
    Unknown["Unknown (Node unreachable / state lost)"]

    Pending --> Running
    Running --> Succeeded
    Running --> Failed
    Running --> Unknown
```

### Container States & Restart Policies
- **Container States:** `Waiting` (pulling image / `CrashLoopBackOff`), `Running`, `Terminated`.
- **`restartPolicy`:**
  - `Always` *(default)* — always restarts containers when they stop.
  - `OnFailure` — restarts only on non-zero exit code (common for `Job` Pods).
  - `Never` — never restarts (one-off debug/test Pods).

---

## Configuration (YAML)

Below is a production-style Pod YAML showing **resources**, **probes**, **init containers**, **sidecar**, and **shared volumes**:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-sidecar
  namespace: default
  labels:
    app: web
    env: dev
spec:
  restartPolicy: Always
  volumes:
    - name: shared-logs
      emptyDir: {}
  initContainers:
    - name: init-wait-db
      image: busybox:1.36
      command: ["sh", "-c", "echo 'Preparing app...'; sleep 2"]
  containers:
    - name: app
      image: nginx:1.25
      imagePullPolicy: IfNotPresent
      ports:
        - containerPort: 80
      resources:
        requests:
          cpu: "100m"
          memory: "128Mi"
        limits:
          cpu: "250m"
          memory: "256Mi"
      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 10
        periodSeconds: 10
      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 5
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/nginx
    - name: log-sidecar
      image: busybox:1.36
      command: ["sh", "-c", "tail -f /logs/access.log"]
      volumeMounts:
        - name: shared-logs
          mountPath: /logs
```

### Key Configuration Fields
| Field | Purpose |
| :--- | :--- |
| `spec.containers[]` | List of containers to run inside the Pod |
| `spec.initContainers[]` | Containers that must finish (`exit 0`) sequentially before main containers start |
| `spec.volumes[]` | Storage definitions available to the Pod |
| `resources.requests` | Minimum CPU/RAM required for the Scheduler to place the Pod |
| `resources.limits` | Maximum CPU/RAM ceiling (`OOMKilled` if memory limit is exceeded) |
| `livenessProbe` | Restarts the container if it becomes deadlocked/unhealthy |
| `readinessProbe` | Removes Pod from Service Endpoints until it is ready to serve traffic |
| `startupProbe` | Gives slow-starting apps extra startup time before liveness checks begin |

---

## Operations & Commands

### Create & Inspect
```sh
# Imperative quick Pod
kubectl run nginx --image=nginx:1.25 --port=80

# Temporary interactive Pod (auto-deletes when you exit)
kubectl run debug-pod --image=busybox --rm -it --restart=Never -- /bin/sh

# Generate Pod YAML without creating it
kubectl run nginx --image=nginx --dry-run=client -o yaml > pod.yaml

# Apply / view Pods
kubectl apply -f pod.yaml
kubectl get pods -o wide --show-labels
kubectl describe pod web-with-sidecar
```

### Logs, Exec & Debugging
```sh
# View logs (specify -c for multi-container Pods)
kubectl logs web-with-sidecar -c app
kubectl logs -f web-with-sidecar -c log-sidecar
kubectl logs -p web-with-sidecar -c app          # Previous crashed instance

# Execute commands inside a container
kubectl exec -it web-with-sidecar -c app -- /bin/sh

# Port-forward directly to a Pod for local testing
kubectl port-forward pod/web-with-sidecar 8080:80

# Copy files to/from a container
kubectl cp web-with-sidecar:/var/log/nginx/access.log ./access.log -c app

# Attach an ephemeral debug container to a Pod without a shell
kubectl debug -it web-with-sidecar --image=busybox --target=app
```

### Delete
```sh
kubectl delete pod web-with-sidecar
kubectl delete pod web-with-sidecar --grace-period=0 --force
```

---

## Common Troubleshooting States
| Pod Status | Typical Cause | How to Check |
| :--- | :--- | :--- |
| `Pending` | Insufficient cluster CPU/RAM, node taints, or unbound PVC | `kubectl describe pod <name>` (check **Events**) |
| `ImagePullBackOff` / `ErrImagePull` | Wrong image name/tag or missing private registry Secret | `kubectl describe pod <name>` |
| `CrashLoopBackOff` | App crashes immediately on startup or failing `livenessProbe` | `kubectl logs <name> -p` |
| `OOMKilled` | Container exceeded `resources.limits.memory` | `kubectl describe pod <name>` (Last State: OOMKilled) |
