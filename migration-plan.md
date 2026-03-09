# Migration Plan: kube-prometheus-stack + loki-stack to Vector + VictoriaMetrics + VictoriaLogs + Grafana

## 1. Overview
This document outlines the migration strategy from the existing `kube-prometheus-stack` and `loki-stack` to a highly efficient observability stack comprising **Vector**, **VictoriaMetrics**, **VictoriaLogs**, and **Grafana**.

### Goals
- Reduce resource footprint (CPU, RAM, Storage).
- Improve log ingestion and querying performance.
- Maintain existing Prometheus metrics compatibility (PromQL, alerts, Grafana dashboards).

---

## 2. Phase 1: Preparation & Setup

### 2.1 Helm Repositories
Add the necessary Helm repositories:
```bash
helm repo add vector https://helm.vector.dev
helm repo add vm https://victoriametrics.github.io/helm-charts/
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

### 2.2 VictoriaMetrics Stack Setup
Deploy **VictoriaMetrics** as a drop-in replacement for Prometheus. We can use the `victoria-metrics-k8s-stack` Helm chart which conceptually replaces `kube-prometheus-stack`.

**Configuration (`victoria/vm-k8s-stack-values.yaml` - TO BE CREATED):**
- Disable `prometheus` as VictoriaMetrics handles storage.
- Enable `vmagent` for high-performance metrics scraping (drop-in replacement for Prometheus scraping).
- Enable `vmalert` for evaluating existing Prometheus alerting rules.
- Deploy a centralized Grafana instance configured with VictoriaMetrics as the default PromQL datasource.

### 2.3 VictoriaLogs Setup
Deploy **VictoriaLogs** for high-performance, low-resource log storage.

**Configuration (`victoria/victoria-logs-values.yaml` - TO BE CREATED):**
- Define persistent storage (PVC) leveraging existing storage classes.
- Configure retention policies.

### 2.4 Vector Setup
Deploy **Vector** in `DaemonSet` mode to collect node/pod logs, replacing `Promtail`.

**Configuration (`victoria/vector-values.yaml` - TO BE CREATED):**
- Configure Kubernetes logs source.
- Configure transform rules using VRL (Vector Remap Language) to parse JSON, extract labels, and drop unwanted logs.
- Configure multiple sinks:
  - **Sink 1 (VictoriaLogs):** Forward processed logs to `victoria-logs` via HTTP for fast, short-term querying.
  - **Sink 2 (Azure Blob Storage):** Forward logs to an Azure Blob Storage container (using Vector's `azure_blob` sink) for long-term retention and archival.

---

## 3. Phase 2: Execution

*It is recommended to run the new stack in parallel with the old stack for a short period to validate data collection before tearing down the old stack.*

### 3.1 Deploy VictoriaMetrics Stack
```bash
helm upgrade --install vm-stack vm/victoria-metrics-k8s-stack \
  --namespace monitoring \
  -f victoria/vm-k8s-stack-values.yaml
```

### 3.2 Deploy VictoriaLogs
```bash
helm upgrade --install victoria-logs vm/victoria-logs-single \
  --namespace monitoring \
  -f victoria/victoria-logs-values.yaml
```

### 3.3 Deploy Vector Agent
```bash
helm upgrade --install vector vector/vector \
  --namespace monitoring \
  -f victoria/vector-values.yaml
```

### 3.4 Grafana Plugin Setup
Configure the new Grafana instance to read VictoriaLogs:
- Install the **VictoriaLogs Grafana datasource plugin** (as it is not natively included like Loki).
- Map the VictoriaLogs URL to the plugin in Grafana.

---

## 4. Phase 3: Validation and Cutover

### 4.1 Validation Steps
- **Metrics:** Verify `vmagent` target status (ensure all old endpoints are discovered and green).
- **Dashboards:** Query metrics in Grafana using PromQL (existing dashboards should "just work").
- **Logs:** Query logs in Grafana using LogsQL. Ensure Vector is correctly extracting Kubernetes labels (Pod, Namespace, Container).
- **Alerts:** Verify `vmalert` is firing alerts correctly to Alertmanager.

### 4.2 Teardown Old Stack
Once everything is verified and stable:
1. Delete `loki-stack`:
   ```bash
   helm delete loki-stack -n monitoring
   ```
2. Delete `kube-prometheus-stack`:
   ```bash
   helm delete prom-stack -n monitoring
   ```
3. Remove unused persistent volumes associated with Prometheus and Loki.

---

## 5. Next Steps
To proceed with this migration, we need to generate the configuration files:
1. Extract current Prometheus scrape configs and translations to `victoria/vm-k8s-stack-values.yaml`.
2. Extract Promtail parsing rules/relabeling into Vector VRL transforms in `victoria/vector-values.yaml`.
3. Set up the standalone `victoria/victoria-logs-values.yaml`.
