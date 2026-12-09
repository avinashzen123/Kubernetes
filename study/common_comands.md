# Essential `kubectl` Commands (Day-to-Day & Project Guide)

A practical reference of **common**, **important**, and **special** `kubectl` commands used in daily development and real projects.

---

## 1. Context, Cluster & Namespace (Run First!)

Always verify which cluster and namespace you are targeting before applying or deleting anything.

```sh
# List all configured clusters/contexts (* marks active)
kubectl config get-contexts

# Switch to another cluster context
kubectl config use-context <context-name>

# Set a default namespace for your current context (avoids typing -n every time)
kubectl config set-context --current --namespace=<namespace>

# Check cluster API endpoint and health
kubectl cluster-info

# List nodes with IPs, OS, and Kubernetes version
kubectl get nodes -o wide

# List all available Kubernetes resource types and their short names
kubectl api-resources
```

### Local Cluster (Minikube) & Image Push
```sh
# Start a local Minikube cluster using Docker driver
minikube start --driver=docker

# Build and push image to a registry (required so Kubernetes VM/cluster can pull it)
docker image build -t <dockerhub-user>/<image-name> .
docker push <dockerhub-user>/<image-name>

# Open/tunnel a Minikube LoadBalancer or NodePort service from your local machine
minikube service <service-name>
```

---

## 2. Viewing & Inspecting Resources (Common)

```sh
# Common resource lookups
kubectl get pods                    # Pods in current namespace
kubectl get deployments             # Deployments in current namespace
kubectl get services                # Services (shows private CLUSTER-IP and EXTERNAL-IP)
kubectl get pods -A                 # Pods across ALL namespaces
kubectl get pods -o wide            # Includes Node name and Pod IP, output in plain text format
kubectl get pods -w                 # Watch live status changes
kubectl get deploy,rs,svc,ing       # Multiple resource types at once
kubectl get all -n <namespace>      # Common workloads/services in a namespace

# Filter using labels
kubectl get pods --show-labels
kubectl get pods -l app=web
kubectl get pods -l 'env in (dev,staging)'

# Detailed inspection (Events, probes, mount errors, scheduling issues)
kubectl describe pod <pod-name>
kubectl describe node <node-name>

# View full YAML/JSON definition of a live object
kubectl get pod <pod-name> -o yaml
kubectl get deploy <deploy-name> -o yaml
```

---

## 3. Creating, Updating & Deleting (Project Workflows)

```sh
# Imperative creation & exposure (quick testing / learning)
kubectl create deployment <deploy-name> --image=<user>/<image>:<tag>
kubectl expose deployment <deploy-name> --type=LoadBalancer --port=8080 --target-port=8080
# (Omit --target-port if container port equals --port; add it if they differ)
# Note: --type can be:
#   - ClusterIP (default): internal-only stable IP inside the cluster
#   - NodePort: exposes on a static port across every Worker Node's IP
#   - LoadBalancer: provisions an external load balancer (AWS/GCP/Azure or Minikube)
# (You can also use `kubectl create service` to create a Service directly.)

# Declarative apply (preferred in projects)
kubectl apply -f deployment.yaml
kubectl apply -f ./k8s-manifests/        # Apply all YAML files in a folder

# Preview what apply WILL change before actually changing it (Important!)
kubectl diff -f deployment.yaml

# Delete / clean up resources
kubectl delete -f deployment.yaml
kubectl delete service <service-name>
kubectl delete deployment <deploy-name>
kubectl delete pod <pod-name>
kubectl delete pod <pod-name> --grace-period=0 --force   # Force-delete stuck Pod

# Generate YAML templates fast without creating them (--dry-run=client)
kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yaml
kubectl run test-pod --image=nginx --port=80 --dry-run=client -o yaml > pod.yaml
kubectl create service clusterip web --tcp=80:80 --dry-run=client -o yaml > svc.yaml
kubectl create configmap app-cfg --from-literal=ENV=prod --dry-run=client -o yaml > cm.yaml
kubectl create secret generic db-sec --from-literal=PASS=s3cr3t --dry-run=client -o yaml > secret.yaml
```

### `kubectl apply` vs. `kubectl create`

| Feature | `kubectl apply -f file.yaml` | `kubectl create` (`-f file.yaml` or flags) |
| :--- | :--- | :--- |
| **Approach** | **Declarative** (desired state) | **Imperative** (one-time creation) |
| **If resource exists** | **Updates** only the changed fields | **Fails** with `AlreadyExists` error |
| **Idempotent (safe to re-run)** | **Yes** | **No** |
| **Tracks removed YAML fields** | **Yes** (`last-applied-configuration`) | **No** |
| **CLI flags without YAML** | No (needs `-f` / `-k`) | **Yes** (e.g., `kubectl create deployment ...`) |
| **Best used for** | Projects, GitOps, CI/CD updates | Quick tests, generating starter YAML |

```sh
# Make `create` idempotent in scripts by piping into `apply`
kubectl create configmap app-cfg --from-literal=ENV=prod --dry-run=client -o yaml | kubectl apply -f -
```

> **Tip:** Avoid mixing `kubectl create -f` and `kubectl apply -f` on the same resource—objects created with `create -f` lack the `last-applied-configuration` annotation that `apply` uses for future diffs.

---

## 4. Debugging, Logs, Exec & Port-Forwarding (Daily Essentials)

### Logs & Events
```sh
# Stream and inspect logs
kubectl logs <pod-name>
kubectl logs -f <pod-name>                  # Follow live logs
kubectl logs --tail=100 <pod-name>          # Last 100 lines
kubectl logs -p <pod-name>                  # Logs from PREVIOUS crashed container
kubectl logs <pod-name> -c <container-name> # Specific container in multi-container Pod
kubectl logs -l app=web --all-containers=true  # Logs from all Pods matching label

# Sort cluster events chronologically to find errors fast
kubectl get events --sort-by='.lastTimestamp'
kubectl get events -A --sort-by='.lastTimestamp'
```

### Shell Access, File Copy & Port Forwarding
```sh
# Open an interactive shell inside a running container
kubectl exec -it <pod-name> -- /bin/sh
kubectl exec -it <pod-name> -c <container> -- /bin/bash

# Run a single command without opening a shell
kubectl exec <pod-name> -- env

# Forward a local port to a Pod or Service (great for local DB/API testing)
kubectl port-forward svc/<service-name> 8080:80
kubectl port-forward pod/<pod-name> 5432:5432

# Copy files between local machine and a Pod
kubectl cp <pod-name>:/var/log/app.log ./app.log
kubectl cp ./config.json <pod-name>:/app/config.json
```

### Temporary & Ephemeral Debug Containers (Special)
```sh
# Spin up a temporary Pod to test DNS, networking, or curl inside the cluster, then auto-delete
kubectl run net-debug --image=busybox --rm -it --restart=Never -- /bin/sh
kubectl run curl-test --image=curlimages/curl --rm -it --restart=Never --command -- curl http://<svc-name>:<port>

# Attach an ephemeral debug container to a distroless/minimal Pod that has no shell
kubectl debug -it <pod-name> --image=busybox --target=<container-name>
```

---

## 5. Deployments, Scaling & Rollouts (Project Lifecycle)

```sh
# Scale replicas up or down (a replica is an instance of a Pod/container)
kubectl scale deployment/<name> --replicas=3

# Update container image (build & push a new tag first so Kubernetes pulls the new image;
# a wrong image name or tag causes ImagePullBackOff/ErrImagePull, which you can undo below)
kubectl set image deployment/<name> <container>=<image>:<new-tag>

# Monitor rollout progress
kubectl rollout status deployment/<name>

# View rollout revision history (summary and detailed per-revision view)
kubectl rollout history deployment/<name>
kubectl rollout history deployment/<name> --revision=2

# Rollback to previous version (or a specific revision)
kubectl rollout undo deployment/<name>
kubectl rollout undo deployment/<name> --to-revision=2

# Trigger a zero-downtime restart (e.g., to reload updated ConfigMaps/Secrets)
kubectl rollout restart deployment/<name>

# Autoscale a Deployment based on CPU
kubectl autoscale deployment/<name> --min=2 --max=10 --cpu-percent=75
```

---

## 6. Resource Usage & Node Maintenance (Important / Ops)

```sh
# Live CPU and Memory usage (requires metrics-server in the cluster)
kubectl top nodes
kubectl top pods -A --sort-by=memory
kubectl top pods --containers

# Mark a node unschedulable (no new Pods placed on it)
kubectl cordon <node-name>

# Safely evict Pods from a node before maintenance/upgrades
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data

# Allow Pods to be scheduled on the node again
kubectl uncordon <node-name>

# Add/remove a taint on a node
kubectl taint nodes <node-name> dedicated=gpu:NoSchedule
kubectl taint nodes <node-name> dedicated=gpu:NoSchedule-
```

---

## 7. Special & Power Commands (Scripts, Filtering, RBAC & API)

```sh
# Check your RBAC permissions before troubleshooting "Forbidden" errors
kubectl auth can-i create deployments -n prod
kubectl auth can-i --list -n prod

# Find all Pods that are NOT Running (great for large clusters!)
kubectl get pods -A --field-selector=status.phase!=Running

# Custom columns and JSONPath output
kubectl get pods -o custom-columns=NAME:.metadata.name,STATUS:.status.phase,IP:.status.podIP,NODE:.spec.nodeName
kubectl get pods -o jsonpath='{.items[*].metadata.name}'

# Wait for a Pod or Deployment in CI/CD scripts
kubectl wait --for=condition=ready pod/<pod-name> --timeout=60s
kubectl wait --for=condition=available deployment/<name> --timeout=120s

# Built-in documentation for YAML fields (no need to leave terminal)
kubectl explain pod.spec.containers.livenessProbe
kubectl explain deployment.spec --recursive

# Local API proxy and raw API health checks
kubectl proxy --port=8001
kubectl get --raw /healthz
kubectl get --raw /api/v1/nodes
```

### Decode a Kubernetes Secret Value
- **Linux / macOS (Bash/Zsh):**
  ```sh
  kubectl get secret <secret-name> -o jsonpath='{.data.<key>}' | base64 -d
  ```
- **Windows (PowerShell):**
  ```powershell
  [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String((kubectl get secret <secret-name> -o jsonpath='{.data.<key>}')))
  ```

---

## 8. Productivity Shortcuts & Common Short Names

### Shell Alias
- **Bash / Zsh:** `alias k=kubectl`
- **PowerShell:** `Set-Alias -Name k -Value kubectl`

### Most Used Resource Short Names
| Full Name | Short Name |
| :--- | :--- |
| `pods` | `po` |
| `deployments` | `deploy` |
| `replicasets` | `rs` |
| `daemonsets` | `ds` |
| `statefulsets` | `sts` |
| `services` | `svc` |
| `ingress` | `ing` |
| `configmaps` | `cm` |
| `secrets` | *(no short name)* |
| `namespaces` | `ns` |
| `nodes` | `no` |
| `persistentvolumes` | `pv` |
| `persistentvolumeclaims` | `pvc` |
| `serviceaccounts` | `sa` |
| `events` | `ev` |
