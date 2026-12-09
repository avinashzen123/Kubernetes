# Problems with Deploying container manually
- Container might crash or go down and need to be replaced
- We might need more container instances upon traffic spike
- Distribute network traffic among containers 

# Kubernetes Basics

## Introduction

**What is Kubernetes?**

- It is an open-source **container orchestrator** that automates the deployment, scaling, and management of containerized applications.

Think of it as a system that manages your containers across multiple machines (nodes) and makes them behave like a single, unified platform.

**Why do we need it?**

As applications grow, managing containers manually becomes difficult:

- **Scaling:** How do you handle 100x more users suddenly?
- **Self-healing:** What happens if a server crashes?
- **Updates:** How do you update your app without downtime?
- **Networking:** How do containers find each other?

Kubernetes handles all of this automatically.

**Key capabilities:**

- ✅ **Automated rollouts and rollbacks:** Deploy new versions of your app gradually and roll back if something breaks.
- ✅ **Self-healing:** Automatically restarts failed containers, replaces dead nodes, and reschedules containers.
- ✅ **Horizontal scaling:** Scale your application up or down with a simple command or automatically based on CPU usage.
- ✅ **Service discovery and load balancing:** Automatically assigns IP addresses to containers and distributes traffic among them.
- ✅ **Storage orchestration:** Mounts storage systems (local, cloud, network) to containers.
- ✅ **Secret and configuration management:** Manages sensitive data and application configuration separately from container images.


**Kubernetes** (`k8s`, pronounced *k-eight* or *kube*) is an open-source **container orchestrator** for automating deployment, scaling, and management of containerized applications.

- **Container orchestrator:** Makes many servers act like a single system, automates changes, and continuously monitors the state of applications (for example, keeping an app running in a healthy state).
- **Other container orchestrators:** Docker Swarm, Amazon ECS, Amazon EKS (managed Kubernetes).
- **CLI / API:** Kubernetes provides an HTTP API and CLI (`kubectl` / *kube control*) to manage containers across servers.

![Kubernetes Architecture Diagram](img/basic_diagram.png)

### Core Kubernetes Concepts & Architecture (Mermaid Diagram)

```mermaid
flowchart TB
    User["kubectl / API Client"]
    Cloud["Cloud Provider API"]

    subgraph Cluster["Kubernetes Cluster"]
        direction TB

        subgraph ControlPlane["Control Plane"]
            direction TB
            API["kube-apiserver"]
            ETCD["etcd (Raft Store)"]
            Sched["kube-scheduler"]
            CM["kube-controller-manager"]
            CCM["cloud-controller-manager (optional)"]

            API --- ETCD
            Sched --> API
            CM --> API
            CCM --> API
        end

        subgraph Workers["Worker Nodes"]
            direction LR

            subgraph W1["Worker Node 1"]
                direction TB
                W1K["kubelet"]
                W1PX["kube-proxy"]
                W1R["Container Runtime"]
                W1Pod1["Pod 1 (Containers)"]
                W1Pod2["Pod 2 (Containers)"]

                W1K --> W1R
                W1R --> W1Pod1
                W1R --> W1Pod2
            end

            subgraph W2["Worker Node 2"]
                direction TB
                W2K["kubelet"]
                W2PX["kube-proxy"]
                W2R["Container Runtime"]
                W2Pod1["Pod 1 (Containers)"]
                W2Pod2["Pod 2 (Containers)"]

                W2K --> W2R
                W2R --> W2Pod1
                W2R --> W2Pod2
            end
        end

        API --> W1K
        API --> W2K
        API --> W1PX
        API --> W2PX
    end

    User --> API
    CCM -.->|"Instructions"| Cloud
```

- **Control Plane:** Runs `kube-apiserver`, `etcd`, `kube-scheduler`, and controllers to manage the entire cluster (can span multiple nodes for high availability).
- **Worker Nodes:** Machines / VMs where `kubelet`, `kube-proxy`, and the container runtime run multiple **Pods**.
- **Pods:** Multiple Pods can be created and removed across Worker Nodes to scale your app.

---

## Architecture & System Components

### Client
- **`kubectl`:** CLI tool (*kube control*) used to communicate with the cluster, configure Kubernetes, deploy and manage applications.

### Control Plane (Master)
A set of control components/containers that manage the overall cluster (Group of node Grouped together). The master watches over nodes in the cluster and is responsible for actual orchestration of container on worker node.

- **API Server (`kube-apiserver`):** The front door to the cluster. All communication (from `kubectl`, UIs, SDKs, and internal components) goes through this HTTPS REST API. It is the **only** component that talks directly to `etcd`.
- **`etcd`:** Distributed key-value store using the **Raft** consensus protocol. Acts as the cluster's source of truth for configuration and state data.
- **Scheduler (`kube-scheduler`):** Watches for unscheduled Pods and decides which Worker Node each Pod should run on based on available resources and constraints.
- **Controller Manager (`kube-controller-manager`):** Runs the built-in controllers that watch cluster state via the API server and work to keep the actual state matching the desired state.
- **Cloud Controller Manager *(optional)*:** Connects the cluster to a cloud provider's API (load balancers, cloud storage, node info).

### Master vs Worker node
- Master
   * kube-apiserver
   * etcd
   * controller
   * scheduler
- Worker node 
   * kubectl
   * Container runtime.

### Worker Nodes
A **Node** is a single server (VM or physical machine) in the Kubernetes cluster that runs application workloads. Each node runs:

- **`kubelet`:** Kubernetes agent running on each node. Talks to the API server, instructs the container runtime to start/stop containers, and reports node/Pod health.
- **`kube-proxy`:** Network proxy running on each node. Manages network rules so traffic can reach Pods and Services.
- **Container Runtime:** Software that pulls images and runs containers on the node (e.g., `containerd`, `CRI-O`; older clusters used `Docker`).

#### Detailed Worker Node Diagram

```mermaid
flowchart TB
    Master["Master Node / Control Plane"]

    subgraph WN["Worker Node (Machine / Virtual Instance)"]
        direction TB
        Kubelet["kubelet (Control Plane and Node Agent)"]
        Runtime["Container Runtime (containerd / CRI-O / Docker)"]
        Proxy["kube-proxy (Node and Pod Networking)"]

        subgraph Pods["Pods (Created and Managed by Kubernetes)"]
            direction LR

            subgraph Pod1["Pod 1 (IP, Run Config)"]
                direction TB
                P1Vol["Volumes"]
                P1C1["Container 1"]
                P1C2["Container 2"]
            end

            subgraph Pod2["Pod 2 (IP, Run Config)"]
                direction TB
                P2Vol["Volumes"]
                P2C1["Container"]
            end
        end

        Kubelet -->|"Starts / stops via"| Runtime
        Runtime --> P1C1
        Runtime --> P1C2
        Runtime --> P2C1
        Proxy -.->|"Routes traffic"| P1C1
        Proxy -.->|"Routes traffic"| P2C1
    end

    Master <-->|"Control and status"| Kubelet
    Master -->|"Network rules"| Proxy
```

- **Worker Node:** Managed by the Control Plane; represents one physical machine or virtual instance.
- **Pods:** Created and managed by Kubernetes; each Pod provides shared **Volumes**, an **IP address**, and **run config** for one or more application containers.

---

## How Controllers Work

A **Controller** is a continuous control loop (reconciliation loop) that watches the cluster and works to keep the **actual state** equal to your **desired state** (similar to a thermostat maintaining a target temperature).

### The Reconciliation Loop
Every controller repeats three steps through the `kube-apiserver`:
1. **Observe:** Watch the current state of resources in the cluster.
2. **Diff:** Compare actual state against desired state (`spec` in your YAML).
3. **Act:** Create, update, or delete resources via the API server until they match.

### Common Built-in Controllers
- **ReplicaSet / Deployment Controller:** Keeps the requested number of Pod replicas running (if one crashes, it creates a replacement).
- **Node Controller:** Monitors Node health; marks unresponsive nodes unavailable and helps reschedule Pods elsewhere.
- **Job Controller:** Runs batch Pods until they finish successfully.
- **Endpoints / EndpointSlice Controller:** Updates Service network endpoints as Pods are created or deleted.

> **Controller vs. Controller Manager:** Each resource type has its own controller logic, while **`kube-controller-manager`** bundles and runs the built-in controllers together in a single Control Plane process. Teams can also write custom controllers (often called **Operators**) for specialized workloads.

---

## Core Objects (Workloads & Resources)

- **Pod:** Smallest deployable unit in Kubernetes; wraps one or more containers with shared networking and storage.
- **ReplicaSet / Deployment:** Manages Pod replicas, scaling, and rolling updates/rollbacks.
- **Service:** Provides a stable IP address and DNS name in front of a dynamic group of Pods.
- **Namespace:** Virtual sub-cluster used to isolate resources (e.g., `dev`, `staging`, `prod`).
- **ConfigMap & Secret:** Store non-sensitive configuration and sensitive credentials separately from container images.

---

## Installing Kubernetes Locally

To run Kubernetes on your local machine, you need **`kubectl`** and a **local cluster tool**.

### 1. Install `kubectl`
- **Windows (`winget`):**
  ```powershell
  winget install Kubernetes.kubectl
  ```
- **macOS (`brew`):**
  ```sh
  brew install kubectl
  ```
- **Verify:**
  ```sh
  kubectl version --client
  ```

### 2. Install & Start a Local Cluster (Pick One)

- **Option A: Docker Desktop *(Easiest on Windows/macOS)***
  1. Install Docker Desktop.
  2. Open **Settings -> Kubernetes** -> check **Enable Kubernetes** -> click **Apply & Restart**.

- **Option B: Minikube *(Single or multi-node cluster via Docker/VM)***
  1. Install:
     ```powershell
     winget install Kubernetes.minikube
     ```
     *(macOS: `brew install minikube`)*
  2. Start cluster (using Docker as the driver):
     ```sh
     minikube start --driver=docker
     ```
  3. Stop or delete when done:
     ```sh
     minikube stop
     minikube delete
     ```

- **Option C: kind *(Kubernetes in Docker — lightweight and fast)***
  1. Install:
     ```powershell
     winget install Kubernetes.kind
     ```
     *(macOS: `brew install kind`)*
  2. Create a cluster:
     ```sh
     kind create cluster --name local-k8s
     ```
  3. Delete when done:
     ```sh
     kind delete cluster --name local-k8s
     ```

### 3. Verify Local Connection
```sh
kubectl cluster-info
kubectl get nodes
```

---

## Connecting to the API & Cloud Clusters

Every client (`kubectl`, `kubectl proxy`, dashboards, or SDKs like `client-go` / Python `kubernetes`) connects to `kube-apiserver` using the endpoint, certificates, and credentials stored in your kubeconfig file (`~/.kube/config`, or `%USERPROFILE%\.kube\config` on Windows).

### Connecting to Google GKE (Google Kubernetes Engine)

1. **Install Google Cloud CLI (`gcloud`):**
   - Windows: `winget install Google.CloudSDK`
   - macOS: `brew install --cask google-cloud-sdk`
2. **Sign in and select your project:**
   ```sh
   gcloud auth login
   gcloud config set project <PROJECT_ID>
   ```
3. **Install the GKE auth plugin *(required for GKE 1.26+)*:**
   ```sh
   gcloud components install gke-gcloud-auth-plugin
   ```
4. **Download cluster credentials into kubeconfig:**
   ```sh
   gcloud container clusters get-credentials <CLUSTER_NAME> --location <ZONE_OR_REGION>
   ```
   *(Add `--internal-ip` if the cluster has a private endpoint reachable via VPN/VPC.)*
5. **Verify:**
   ```sh
   kubectl get nodes
   ```

### Connecting to AWS EKS (Amazon Elastic Kubernetes Service)

1. **Install AWS CLI v2:**
   - Windows: `winget install Amazon.AWSCLI`
   - macOS: `brew install awscli`
2. **Configure AWS credentials:**
   ```sh
   aws configure
   # Or, if using AWS IAM Identity Center (SSO):
   aws sso login --profile <PROFILE_NAME>
   ```
   Verify your active AWS identity:
   ```sh
   aws sts get-caller-identity
   ```
3. **Update kubeconfig with EKS cluster details:**
   ```sh
   aws eks update-kubeconfig --region <AWS_REGION> --name <CLUSTER_NAME>
   ```
   *(Optional: add `--profile <PROFILE_NAME>` or `--role-arn <ROLE_ARN>` if needed.)*
4. **Verify:**
   ```sh
   kubectl get nodes
   ```
   *(Note: Your IAM user/role must have permissions mapped inside EKS via EKS Access Entries or the `aws-auth` ConfigMap, otherwise you will get an unauthorized error.)*

### Switching Between Clusters (Local, GKE, EKS)
```sh
kubectl config get-contexts
kubectl config use-context <CONTEXT_NAME>
```
