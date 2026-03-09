# VictoriaMetrics & VictoriaLogs Monitoring Stack Deployment

This directory contains the configuration and deployment guides for migrating from Loki/Prometheus to a high-performance VictoriaMetrics stack on Azure Kubernetes Service (AKS).

## Architecture Overview

The stack consists of three main components:
1. **Vector (Agent)**: Runs as a DaemonSet to collect logs from all pods. It performs dual-streaming:
   - **VictoriaLogs**: For indexed search and short-term visualization in Grafana.
   - **Azure Blob Storage**: For long-term archival and compliance.
2. **VictoriaLogs (Single Server)**: High-performance log database.
3. **VictoriaMetrics Stack**: Replaces the Prometheus stack, including:
   - **VMSingle**: For metric storage.
   - **Alertmanager**: For alert routing to Google Chat/Calert.
   - **Grafana**: For visualization.

---

## 🚀 Deployment Guide

### 1. Prerequisites
Ensure the Azure Storage Secret exists in the `monitoring-ns` namespace for the Vector sink:
```bash
kubectl create secret generic azure-storage-secret \
  --namespace monitoring-ns \
  --from-literal=connection_string='AccountName=...;AccountKey=...;EndpointSuffix=core.windows.net'
```

### 2. Add Helm Repositories
```bash
helm repo add vm https://victoriametrics.github.io/helm-charts/
helm repo add vector https://helm.vector.dev
helm repo update
```

### 3. Deploy VictoriaLogs
```bash
helm install victoria-logs vm/victoria-logs-single \
  --namespace monitoring-ns \
  --create-namespace \
  -f victoria-logs.yaml
```

### 4. Deploy VictoriaMetrics Stack
```bash
helm install my-vm-stack vm/victoria-metrics-k8s-stack \
  --namespace monitoring-ns \
  -f victoria-metrics.yaml
```

### 5. Deploy Vector Agent
```bash
helm install vector vector/vector \
  --namespace monitoring-ns \
  -f vector-values.yaml
```

---

## 🛠 Critical Configuration Fixes

During deployment, several critical adjustments were made to ensure stability:

### 1. Vector OOM & Batching Stability
Vector was initially hitting memory limits because the Azure Blob batching (100MB) was too large for the default 256Mi RAM.
- **Fix**: Increased RAM limits to **1Gi** and decreased `max_bytes` for the Azure sink to **50MB**.

### 2. VictoriaLogs Ingestion Formatting
VictoriaLogs expects Newline-Delimited JSON (ndjson), while Vector defaults to JSON arrays over HTTP.
- **Fix**: Configured Vector `encoding.codec: json` with `framing.method: newline_delimited` and `batch.max_events: 1` to ensure correct object streaming.

### 3. Grafana Plugin Access
The VictoriaLogs datasource plugin is currently unsigned.
- **Fix**: Added whitelist in `grafana.ini`:
  ```yaml
  grafana.ini:
    plugins:
      allow_loading_unsigned_plugins: victoriametrics-logs-datasource,victoriametrics-metrics-datasource
  ```

---

## 🔍 Usage & Querying

### Accessing Grafana
- **URL**: [Obtain via LoadBalancer or Ingress]
- **Default User**: `admin`
- **Default Password**: `K8leQUgUPjk4T7qpi9OG`

### LogsQL Basics (short-term logs)
To view logs in the **Explore** tab, select the `VictoriaLogs` datasource:
- **Filter by Namespace**: `kubernetes.pod_namespace: "prod-landbitt-ns"`
- **Filter by Pod**: `kubernetes.pod_name: "wallet-service-xyz"`
- **Search Text**: `kubernetes.pod_namespace: "default" AND "error"`

**Note**: In Grafana Dashboard panels, ensure the Query Type is set to **`Instant`** to view raw logs. If using **`Range`**, you must append `| stats count() by (_time)`.

---

## ⚙️ Maintenance & Troubleshooting

### View Vector Logs
```bash
kubectl logs -l app.kubernetes.io/name=vector -n monitoring-ns --tail=100
```

### Restart Services
```bash
kubectl rollout restart daemonset/vector -n monitoring-ns
kubectl rollout restart deployment/my-vm-stack-grafana -n monitoring-ns
```
