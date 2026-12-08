# Volumes, PV, PVC & StorageClass — Deep Dive

Container filesystems are ephemeral—if a container restarts, files inside it vanish. Kubernetes solves this with **Volumes** (Pod-level storage) and **PersistentVolume / PersistentVolumeClaim / StorageClass** (cluster-managed durable storage).

---

## Static vs. Dynamic Provisioning Flow

```mermaid
flowchart TB
    Pod["Pod (volumeMounts: /data)"]
    PVC["PersistentVolumeClaim (Requests 10Gi, ReadWriteOnce)"]
    SC["StorageClass (e.g., standard / gp3 CSI driver)"]
    PV["PersistentVolume (Cluster storage resource, 10Gi)"]
    Disk["Backing Storage (AWS EBS / GCP PD / NFS / Local Disk)"]

    Pod -->|"Mounts"| PVC
    PVC -->|"Binds 1-to-1"| PV
    SC -.->|"Dynamic provisioning creates"| PV
    PV -->|"Backed by"| Disk
```

---

## 1. Ephemeral Pod Volumes
- **`emptyDir`:** Created when a Pod is assigned to a Node and deleted when the Pod is removed. Useful as scratch space or for sharing files between containers in the **same Pod**.
- **`hostPath`:** Mounts a directory from the Worker Node's filesystem into the Pod. Useful for node-level agents (`DaemonSet` reading `/var/log`), **avoid for normal apps** because Pods lose data if rescheduled to another node.

---

## 2. Persistent Storage Objects

### Key Access Modes
| Mode | Short | Meaning |
| :--- | :--- | :--- |
| **`ReadWriteOnce`** | `RWO` | Mounted as read-write by a **single Node** (most cloud block disks: EBS, GCE PD) |
| **`ReadOnlyMany`** | `ROX` | Mounted as read-only by **many Nodes** simultaneously |
| **`ReadWriteMany`** | `RWX` | Mounted as read-write by **many Nodes** simultaneously (e.g., NFS, EFS, Azure Files) |

### Key Reclaim Policies (`persistentVolumeReclaimPolicy`)
- **`Retain`:** When the PVC is deleted, the PV and underlying disk data are kept (manual cleanup required).
- **`Delete`:** *(Default for most StorageClasses)* Deleting the PVC also deletes the PV and cloud disk.

---

## Configuration (YAML)

### StorageClass + PersistentVolumeClaim + Pod (Dynamic Provisioning)
```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com        # Cloud/CSI storage driver
reclaimPolicy: Delete
volumeBindingMode: WaitForFirstConsumer
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data-pvc
spec:
  storageClassName: fast-ssd
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: storage-pod
spec:
  containers:
    - name: app
      image: nginx:1.25
      volumeMounts:
        - name: data-vol
          mountPath: /usr/share/nginx/html
  volumes:
    - name: data-vol
      persistentVolumeClaim:
        claimName: app-data-pvc
```

### Static PersistentVolume Example (Manual / Local / NFS)
```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: manual-pv
spec:
  capacity:
    storage: 5Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data
```

---

## Operations & Troubleshooting Commands

```sh
# Inspect storage objects
kubectl get pv
kubectl get pvc                       # Check STATUS: Bound vs Pending
kubectl get storageclass              # Short: sc

# Detailed debugging (e.g., why a PVC is stuck in Pending)
kubectl describe pvc app-data-pvc
kubectl describe pv manual-pv

# Expand a PVC size (if StorageClass sets allowVolumeExpansion: true)
kubectl patch pvc app-data-pvc -p '{"spec":{"resources":{"requests":{"storage":"20Gi"}}}}'

# Clean up (delete Pod first, then PVC — PVC stays Terminating while a Pod mounts it!)
kubectl delete pod storage-pod
kubectl delete pvc app-data-pvc
```

### Common Storage Issues
| Symptom | Typical Cause | How to Fix |
| :--- | :--- | :--- |
| PVC stuck in `Pending` | No matching PV, wrong `storageClassName`, or `WaitForFirstConsumer` waiting for a Pod | `kubectl describe pvc <name>` (check Events) |
| PVC stuck in `Terminating` | A running Pod is still using the PVC (`kubernetes.io/pvc-protection` finalizer) | Delete or scale down the Pod using it |
| `Multi-Attach error` | An `RWO` volume is still attached to an old node while a new Pod starts on another node | Wait for old Pod termination / check node status |
