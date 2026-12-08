# Job & CronJob — Deep Dive

Unlike Deployments (which keep Pods running forever), **Jobs** and **CronJobs** run finite batch tasks to completion.

---

## Architecture & Flow

```mermaid
flowchart TB
    CJ["CronJob (nightly-backup, 0 2 * * *)"]
    Job["Job (Creates Pod(s) until completions reached)"]
    Pod["Pod (restartPolicy: OnFailure or Never)"]
    Done["Completed (Exit Code 0)"]
    Retry["Retry / Backoff (on non-zero exit up to backoffLimit)"]

    CJ -->|"Spawns on schedule"| Job
    Job -->|"Creates"| Pod
    Pod -->|"Exit 0"| Done
    Pod -->|"Non-zero exit"| Retry
    Retry -.-> Job
```

---

## 1. Job
A **Job** creates one or more Pods and tracks successful completions. Once the target number of completions finishes with exit code `0`, the Job stops.

### Key Job Fields
| Field | Purpose |
| :--- | :--- |
| `spec.completions` | Total number of successful Pod runs required (default: `1`) |
| `spec.parallelism` | How many Pods can run concurrently (default: `1`) |
| `spec.backoffLimit` | Max retries before marking the Job `Failed` (default: `6`) |
| `spec.activeDeadlineSeconds` | Max total duration in seconds before terminating the Job |
| `spec.ttlSecondsAfterFinished` | Auto-cleans up finished Job + Pods after `N` seconds |
| `spec.template.spec.restartPolicy` | Must be `OnFailure` or `Never` (cannot be `Always`) |

### Job Configuration (YAML)
```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: db-migration
spec:
  completions: 1
  backoffLimit: 3
  ttlSecondsAfterFinished: 300
  template:
    spec:
      restartPolicy: OnFailure
      containers:
        - name: migrate
          image: busybox:1.36
          command: ["sh", "-c", "echo 'Running migration...'; sleep 5; echo 'Done'"]
```

---

## 2. CronJob
A **CronJob** creates `Job` objects on a recurring cron schedule.

### Cron Schedule Format
```text
┌───────────── minute (0 - 59)
│ ┌───────────── hour (0 - 23)
│ │ ┌───────────── day of month (1 - 31)
│ │ │ ┌───────────── month (1 - 12)
│ │ │ │ ┌───────────── day of week (0 - 6, Sun=0)
│ │ │ │ │
* * * * *
```

### Key CronJob Fields
| Field | Purpose |
| :--- | :--- |
| `spec.schedule` | Standard 5-field cron string (e.g., `"0 2 * * *"` for 2:00 AM daily) |
| `spec.concurrencyPolicy` | `Allow` (default), `Forbid` (skip if previous still running), or `Replace` |
| `spec.successfulJobsHistoryLimit` | How many completed Jobs to keep (default: `3`) |
| `spec.failedJobsHistoryLimit` | How many failed Jobs to keep (default: `1`) |
| `spec.suspend` | Set `true` to pause future scheduled runs without deleting the CronJob |

### CronJob Configuration (YAML)
```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-cleanup
spec:
  schedule: "0 2 * * *"
  concurrencyPolicy: Forbid
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: cleanup
              image: busybox:1.36
              command: ["sh", "-c", "echo 'Cleaning temp files...'"]
```

---

## Operations & Commands

```sh
# Create imperatively
kubectl create job quick-task --image=busybox -- echo "Hello K8s"
kubectl create cronjob hello-cron --image=busybox --schedule="*/5 * * * *" -- echo "Hi"

# Inspect Jobs & CronJobs
kubectl get jobs
kubectl get cronjobs                    # Short: cj
kubectl describe job db-migration

# Trigger a CronJob manually right now (creates a Job immediately!)
kubectl create job --from=cronjob/nightly-cleanup manual-run-1

# Pause / resume a CronJob
kubectl patch cronjob nightly-cleanup -p '{"spec":{"suspend":true}}'
kubectl patch cronjob nightly-cleanup -p '{"spec":{"suspend":false}}'

# Check logs of the Pod created by a Job
kubectl logs job/db-migration

# Clean up
kubectl delete job db-migration
kubectl delete cronjob nightly-cleanup
```
