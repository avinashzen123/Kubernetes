# ConfigMap & Secret — Deep Dive

To keep container images portable across environments (`dev`, `staging`, `prod`), Kubernetes separates **configuration** (`ConfigMap`) and **sensitive credentials** (`Secret`) from your application code.

---

## How Pods Consume ConfigMaps & Secrets

```mermaid
flowchart TB
    CM["ConfigMap (app-config: ENV, log.properties)"]
    SEC["Secret (db-secret: DB_PASS, tls.key)"]

    subgraph Pod["Application Pod"]
        direction TB
        Env["Environment Variables (env / envFrom)"]
        Vol["Mounted Files (volumeMounts: /etc/config)"]
        App["App Container"]

        Env --> App
        Vol --> App
    end

    CM -->|"Injects key-values"| Env
    CM -->|"Mounts config files"| Vol
    SEC -->|"Injects credentials"| Env
    SEC -->|"Mounts certs/keys (tmpfs)"| Vol
```

---

## 1. ConfigMap (Non-Sensitive Data)

Stores plain-text key-value pairs or entire configuration files (e.g., `nginx.conf`, feature flags, API URLs).

- Size limit: **1 MiB** per ConfigMap.
- Do **not** store passwords, API keys, or private certificates here.

### ConfigMap Configuration (YAML)
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: "production"
  LOG_LEVEL: "info"
  settings.json: |
    {
      "featureX": true,
      "timeoutMs": 3000
    }
```

---

## 2. Secret (Sensitive Data)

Stores sensitive information such as database passwords, API tokens, SSH keys, TLS certificates, and private Docker registry credentials.

- Values under `data` must be **base64-encoded** (or use `stringData` in YAML to write plain text that Kubernetes base64-encodes automatically).
- **Important:** Base64 is encoding, *not* encryption! Enable **Encryption at Rest** in `etcd`, restrict access with **RBAC**, and avoid committing raw Secrets to Git (use SealedSecrets / External Secrets Operator / cloud secret managers in production).

### Common Secret Types
| `type` | Purpose |
| :--- | :--- |
| `Opaque` *(default)* | Arbitrary user-defined key-value pairs (passwords, API keys) |
| `kubernetes.io/tls` | TLS certificate (`tls.crt`) and private key (`tls.key`) for Ingress |
| `kubernetes.io/dockerconfigjson` | Private container registry credentials (`imagePullSecrets`) |

### Secret Configuration (YAML)
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:                 # Automatically base64-encoded by Kubernetes when applied
  DB_USER: "admin"
  DB_PASS: "SuperSecret123" # Example only — never commit real secrets to Git (see patterns below)
```

---

## Consuming ConfigMaps & Secrets in a Pod / Deployment

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configured-app
spec:
  containers:
    - name: app
      image: nginx:1.25
      # 1. Inject all keys as environment variables
      envFrom:
        - configMapRef:
            name: app-config
      # 2. Inject a single key as a specific env var
      env:
        - name: DATABASE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: DB_PASS
      # 3. Mount keys as files inside the container
      volumeMounts:
        - name: config-vol
          mountPath: /etc/app/config
          readOnly: true
  volumes:
    - name: config-vol
      configMap:
        name: app-config
```

> **Note on Reloading:** Mounted ConfigMap/Secret **volumes** update inside running Pods after a short sync delay (unless `subPath` is used), whereas **environment variables** do *not* update automatically—run `kubectl rollout restart deployment/<name>` after changing them.

---

## Operations & Commands

### Create & Inspect
```sh
# Create ConfigMap from literals or files
kubectl create configmap app-config --from-literal=APP_ENV=prod --from-literal=LOG_LEVEL=info
kubectl create configmap nginx-cfg --from-file=nginx.conf

# Create Secrets
kubectl create secret generic db-secret --from-literal=DB_USER=admin --from-literal=DB_PASS=s3cr3t
kubectl create secret tls app-tls --cert=tls.crt --key=tls.key
kubectl create secret docker-registry regcred --docker-server=<url> --docker-username=<user> --docker-password=<pass>

# View & describe (Secret values are hidden by default in describe)
kubectl get configmaps                  # Short: cm
kubectl get secrets
kubectl describe cm app-config
kubectl describe secret db-secret
```

### Decode a Secret Value
```sh
# Bash / Zsh
kubectl get secret db-secret -o jsonpath='{.data.DB_PASS}' | base64 -d
```
```powershell
# PowerShell
[System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String((kubectl get secret db-secret -o jsonpath='{.data.DB_PASS}')))
```

### Update & Delete
```sh
# Update imperatively by piping dry-run into apply
kubectl create configmap app-config --from-literal=APP_ENV=staging --dry-run=client -o yaml | kubectl apply -f -

# Restart Deployment so Pods pick up new env vars
kubectl rollout restart deployment/web-app

# Delete
kubectl delete cm app-config
kubectl delete secret db-secret
```

---

## Keeping Secrets Out of Source Code (Prompt & Production Patterns)

`kubectl apply` does not have a built-in interactive prompt. Keep `secretKeyRef` (`name: db-secret`, `key: DB_PASS`) in your Pod/Deployment YAML (it only references the key name, not the password), and provide the real value using one of these approaches:

### 1. Prompt in the Shell & Apply Imperatively (No Secret YAML in Git)
- **PowerShell (Windows):**
  ```powershell
  $sec = Read-Host "Enter DB_PASS" -AsSecureString
  $pass = [System.Net.NetworkCredential]::new('', $sec).Password
  kubectl create secret generic db-secret --from-literal=DB_USER=admin --from-literal=DB_PASS=$pass --dry-run=client -o yaml | kubectl apply -f -
  ```
- **Bash / Zsh (Linux/macOS):**
  ```sh
  read -s -p "Enter DB_PASS: " DB_PASS; echo
  kubectl create secret generic db-secret --from-literal=DB_USER=admin --from-literal=DB_PASS="$DB_PASS" --dry-run=client -o yaml | kubectl apply -f -
  ```

### 2. Template YAML (`${DB_PASS}`) + Substitute on Apply
Commit `secret.template.yaml` with a placeholder, then prompt and pipe directly to `kubectl apply -f -` without writing the real password to disk:

```yaml
# secret.template.yaml (safe to commit)
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  DB_USER: "admin"
  DB_PASS: "${DB_PASS}"
```

- **PowerShell:**
  ```powershell
  $sec = Read-Host "Enter DB_PASS" -AsSecureString
  $pass = [System.Net.NetworkCredential]::new('', $sec).Password
  (Get-Content secret.template.yaml -Raw).Replace('${DB_PASS}', $pass) | kubectl apply -f -
  ```
- **Bash (`envsubst`):**
  ```sh
  read -s -p "Enter DB_PASS: " DB_PASS; echo
  DB_PASS="$DB_PASS" envsubst < secret.template.yaml | kubectl apply -f -
  ```

### 3. Production & CI/CD Approaches
- **Gitignored `.env` + Kustomize `secretGenerator`:** Put `DB_PASS=...` in an untracked `.env` file and run `kubectl apply -k .`.
- **External Secrets Operator (ESO):** Store secrets in AWS Secrets Manager, GCP Secret Manager, Azure Key Vault, or HashiCorp Vault and sync them automatically into Kubernetes `Secret` objects.
- **Bitnami Sealed Secrets / Mozilla SOPS:** Encrypt the Secret manifest so only your cluster or KMS key can decrypt it, making the encrypted file safe to commit to Git.
