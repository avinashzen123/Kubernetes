# Service & Ingress — Deep Dive

Because Pods are ephemeral and get new IP addresses whenever they restart or scale, Kubernetes uses **Services** (Layer 4 networking) and **Ingress** (Layer 7 HTTP/HTTPS routing) to expose applications reliably.

---

## 1. Service (Stable IP & DNS Load Balancing)

A **Service** groups a dynamic set of Pods (using `spec.selector` labels) behind a **single, unchanging virtual IP (`ClusterIP`) and DNS name**.

```mermaid
flowchart TB
    Client["Client Pod (calls http://web-svc)"]
    Svc["Service: web-svc (ClusterIP: 10.96.12.40)"]
    EP["EndpointSlice / Endpoints (Auto-updated by Controller)"]
    P1["Pod 1 (10.244.1.5, app=web)"]
    P2["Pod 2 (10.244.2.9, app=web)"]
    P3["Pod 3 (10.244.3.7, app=web)"]

    Client -->|"1. DNS resolves to ClusterIP"| Svc
    Svc ---|"2. kube-proxy routes via"| EP
    EP --> P1
    EP --> P2
    EP --> P3
```

### Service Types Compared
| Type | Reachability | How It Works | Common Use |
| :--- | :--- | :--- | :--- |
| **`ClusterIP`** *(default)* | Inside cluster only | Internal virtual IP + DNS (`<svc>.<ns>.svc.cluster.local`) | Backend APIs, databases |
| **`NodePort`** | Outside & inside | Opens a static port (`30000–32767`) on **every Worker Node** | Quick local/bare-metal exposure |
| **`LoadBalancer`** | External internet | Provisions a cloud LoadBalancer (AWS ELB/NLB, GCP LB, Azure LB) | Production external services |
| **`ExternalName`** | Inside cluster | Maps Service name to an external DNS hostname (CNAME) | Pointing to external RDS/SaaS |
| **Headless (`clusterIP: None`)** | Inside cluster | Returns Pod IPs directly from DNS instead of load balancing | StatefulSets (DB clusters) |

### Service Configuration (YAML)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-svc
  labels:
    app: web
spec:
  type: LoadBalancer        # ClusterIP (default), NodePort, or LoadBalancer
  selector:
    app: web                # Matches Pods with label app=web
  ports:
    - name: http
      protocol: TCP
      port: 80              # Port exposed by the Service
      targetPort: 8080      # Port inside the Pod container
      # nodePort: 30080     # Optional static port (30000-32767) for NodePort/LoadBalancer
```

---

## 2. Ingress (Layer 7 HTTP/HTTPS Routing)

An **Ingress** acts as a reverse proxy / API gateway in front of multiple Services—routing HTTP/HTTPS traffic by **hostname** or **URL path**, and handling **TLS/SSL termination**.

> **Important:** An `Ingress` YAML rule does nothing by itself unless an **Ingress Controller** (like NGINX Ingress Controller, Traefik, or a cloud ALB controller) is running in your cluster.

```mermaid
flowchart TB
    User["External User (HTTPS)"]
    IC["Ingress Controller (e.g., NGINX / ALB)"]
    Ing["Ingress Rules (example.com)"]
    SWeb["Service: web-svc (ClusterIP)"]
    SAPI["Service: api-svc (ClusterIP)"]
    PWeb["Web Pods (:8080)"]
    PAPI["API Pods (:3000)"]

    User -->|"https://example.com/..."| IC
    IC --- Ing
    Ing -->|"Path: /"| SWeb
    Ing -->|"Path: /api"| SAPI
    SWeb --> PWeb
    SAPI --> PAPI
```

### Ingress Configuration (YAML)
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - app.example.com
      secretName: app-tls-secret
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-svc
                port:
                  number: 80
          - path: /api
            pathType: Prefix
            backend:
              service:
                name: api-svc
                port:
                  number: 80
```

---

## 3. NetworkPolicy (Pod-to-Pod Firewall)

By default, **all Pods in a cluster can talk to all other Pods**. A **`NetworkPolicy`** acts as an L3/L4 firewall restricting which Pods, Namespaces, or IP CIDRs can send traffic to (**`Ingress`**) or receive traffic from (**`Egress`**) selected Pods.

> **Prerequisite:** Requires a CNI plugin that enforces `NetworkPolicy` (such as **Calico**, **Cilium**, or GKE/EKS network policy add-ons).

```mermaid
flowchart TB
    Backend["Allowed Pod (role=backend)"]
    Other["Other Pod (role=frontend)"]
    NP["NetworkPolicy (allows role=backend on TCP 5432)"]
    DB["Database Pod (app=postgres)"]

    Backend -->|"Allowed (Port 5432)"| NP
    Other -.->|"Blocked"| NP
    NP --> DB
```

### NetworkPolicy Configuration (YAML)
Restricts access to `postgres` Pods (`app=postgres`) on port `5432` **only** from Pods with label `role: backend`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-allow-backend
  namespace: prod
spec:
  podSelector:
    matchLabels:
      app: postgres          # Protects DB Pods with this label
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              role: backend  # Only Pods with role=backend can connect
      ports:
        - protocol: TCP
          port: 5432
```

---

## Operations & Troubleshooting Commands

```sh
# Expose a Deployment quickly (imperative)
kubectl expose deployment web-app --type=LoadBalancer --port=80 --target-port=8080

# Inspect Services, Endpoints, and Ingress
kubectl get services                    # Short: svc
kubectl get endpoints web-svc           # Short: ep (verify Pod IPs are attached!)
kubectl get endpointslices -l kubernetes.io/service-name=web-svc
kubectl get ingress                     # Short: ing
kubectl get networkpolicy               # Short: netpol
kubectl describe svc web-svc
kubectl describe ing app-ingress
kubectl describe netpol postgres-allow-backend

# Access a Service locally
kubectl port-forward svc/web-svc 8080:80
minikube service web-svc                # Local Minikube only

# Test DNS and Service reachability from inside the cluster
kubectl run net-test --image=busybox --rm -it --restart=Never -- nslookup web-svc
kubectl run curl-test --image=curlimages/curl --rm -it --restart=Never --command -- curl -i http://web-svc:80

# Delete
kubectl delete svc web-svc
kubectl delete ing app-ingress
```

### Common Networking Issues
| Symptom | Likely Cause | How to Verify |
| :--- | :--- | :--- |
| Service returns `Connection refused` / no backends | `spec.selector` doesn't match Pod `labels` or Pods aren't Ready | `kubectl get endpoints <svc-name>` (if empty, check selector & readinessProbe) |
| Wrong port behavior | `targetPort` doesn't match the container's listening port | `kubectl describe svc <svc-name>` & `kubectl get pod <pod> -o yaml` |
| Ingress stuck with no `ADDRESS` | No Ingress Controller installed or wrong `ingressClassName` | `kubectl get ingressclass` & check Ingress Controller pods |
