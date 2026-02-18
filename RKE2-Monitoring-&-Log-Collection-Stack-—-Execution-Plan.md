## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                     RKE2 Cluster                        │
│                                                         │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐   │
│  │  Fluent Bit │  │  Prometheus  │  │ kube-state-   │   │
│  │  (DaemonSet │  │  (StatefulSet│  │ metrics       │   │
│  │             │  │  + Longhorn) │  │               │   │
│  └──────┬──────┘  └──────┬───────┘  └───────────────┘   │
│         │                │                              │
│         │                │  ┌───────────────┐           │
│         │                │  │ node-exporter │           │
│         │                │  │ (DaemonSet)   │           │
│         │                │  └───────────────┘           │
│         │                │                              │
│  (MetalLB│LB or NodePort)│                              │
└─────────┼────────────────┼──────────────────────────────┘
          │                │
          ▼                ▼
┌─────────────────────────────────────────────────────────┐
│               External Docker Host                      │
│                                                         │
│  ┌──────────┐   ┌──────────┐   ┌────────────────────┐   │
│  │  Grafana │◄──│   Loki   │   │  Prometheus        │   │
│  │  :3000   │   │  :3100   │   │  (remote-write     │   │
│  │          │   │          │   │   receiver) :9090  │   │
│  └──────────┘   └────┬─────┘   └────────────────────┘   │
│                      │                                  │
└──────────────────────┼──────────────────────────────────┘
                       │
                       ▼
              ┌──────────────────┐
              │  SeaweedFS S3    │
              │  (Log Storage)   │
              └──────────────────┘
```

**Component placement rationale:**

| Component | Location | Why |
|---|---|---|
| Fluent Bit | RKE2 (DaemonSet) | Must run on every node to collect container/system logs |
| Prometheus | RKE2 (Helm) | Needs in-cluster access to scrape service endpoints, pods, kubelets |
| kube-state-metrics | RKE2 (Helm) | Needs Kubernetes API access for cluster state metrics |
| node-exporter | RKE2 (DaemonSet) | Must run on every node for host-level metrics |
| Loki | External Docker host | Stateless write path; stores chunks in SeaweedFS S3 — no need for cluster resources |
| Grafana | External Docker host | Dashboard/query layer — keeps cluster lean, survives cluster issues |
| Prometheus (receiver) | External Docker host | Receives remote-write from in-cluster Prometheus for long-term storage and query independence from cluster |

---

## Prerequisites

- Working RKE2 cluster with `kubectl` access
- Helm v3 installed on your workstation
- MetalLB configured and issuing IPs (you already have this)
- Longhorn available as a StorageClass (you already have this)
- External Docker host with Docker + Docker Compose v2
- SeaweedFS S3 endpoint URL, access key, and secret key
- Network connectivity: external host ↔ RKE2 node IPs, Fluent Bit → Loki (port 3100)

---

## Phase 1 — External Host: Loki + Grafana + Prometheus (Docker Compose)

### 1.1 Prepare the external host

Works on Ubuntu, RHEL, and SLES — adjust the package manager as needed.

```bash
# --- Install Docker (if not already present) ---

# Ubuntu
sudo apt-get update && sudo apt-get install -y docker.io docker-compose-v2
sudo systemctl enable --now docker

# RHEL / Rocky / Alma
sudo dnf install -y docker-ce docker-compose-plugin
sudo systemctl enable --now docker

# SLES
sudo zypper install -y docker docker-compose
sudo systemctl enable --now docker

# Add your user to the docker group (all distros)
sudo usermod -aG docker $USER
newgrp docker
```

### 1.2 Create the directory structure

```bash
export MONITORING_HOME=/opt/monitoring
sudo mkdir -p ${MONITORING_HOME}/{loki,grafana,prometheus}
sudo chown -R $(id -u):$(id -g) ${MONITORING_HOME}
cd ${MONITORING_HOME}
```

### 1.3 Loki configuration

Create `${MONITORING_HOME}/loki/loki-config.yaml`:

```yaml
auth_enabled: false

server:
  http_listen_port: 3100
  grpc_listen_port: 9096
  log_level: info

common:
  path_prefix: /loki
  replication_factor: 1
  ring:
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: "2024-01-01"
      store: tsdb
      object_store: s3
      schema: v13
      index:
        prefix: loki_index_
        period: 24h

storage_config:
  tsdb_shipper:
    active_index_directory: /loki/index
    cache_location: /loki/index_cache
  aws:
    endpoint: http://<SEAWEEDFS_HOST>:8333  # ← adjust
    bucketnames: loki-logs                   # ← adjust
    access_key_id: <ACCESS_KEY>              # ← adjust
    secret_access_key: <SECRET_KEY>          # ← adjust
    s3forcepathstyle: true
    insecure: true                           # set false if using TLS

compactor:
  working_directory: /loki/compactor
  compaction_interval: 10m
  retention_enabled: true
  retention_delete_delay: 2h
  delete_request_store: s3

limits_config:
  retention_period: 30d          # ← adjust retention as needed
  ingestion_rate_mb: 16
  ingestion_burst_size_mb: 32
  max_query_parallelism: 32
  max_query_series: 5000

query_range:
  results_cache:
    cache:
      embedded_cache:
        enabled: true
        max_size_mb: 100
```

> **Important:** Create the `loki-logs` bucket in SeaweedFS before starting Loki.
> ```bash
> # Using aws cli or s3cmd pointed at your SeaweedFS endpoint:
> aws --endpoint-url http://<SEAWEEDFS_HOST>:8333 s3 mb s3://loki-logs
> ```

### 1.4 Prometheus (receiver) configuration

Create `${MONITORING_HOME}/prometheus/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    cluster: rke2-prod    # ← label to identify the source cluster

# Enable the remote-write receiver so in-cluster Prometheus can push metrics here
# This is enabled via the --web.enable-remote-write-receiver flag in docker-compose

# Optionally scrape the external host itself
scrape_configs:
  - job_name: "prometheus-self"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "loki"
    static_configs:
      - targets: ["loki:3100"]

  - job_name: "grafana"
    static_configs:
      - targets: ["grafana:3000"]
```

### 1.5 Grafana provisioning (auto-add data sources)

Create `${MONITORING_HOME}/grafana/datasources.yaml`:

```yaml
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
    editable: true

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
    editable: true
    jsonData:
      maxLines: 1000
```

### 1.6 Docker Compose file

Create `${MONITORING_HOME}/docker-compose.yml`:

```yaml
services:
  loki:
    image: grafana/loki:3.4.2
    container_name: loki
    restart: unless-stopped
    ports:
      - "3100:3100"
    volumes:
      - ./loki/loki-config.yaml:/etc/loki/local-config.yaml:ro
      - loki_data:/loki
    command: -config.file=/etc/loki/local-config.yaml
    healthcheck:
      test: ["CMD-SHELL", "wget --quiet --tries=1 --output-document=- http://localhost:3100/ready || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 5

  prometheus:
    image: prom/prometheus:v3.2.1
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
      - "--storage.tsdb.retention.time=90d"
      - "--web.enable-remote-write-receiver"
      - "--web.enable-lifecycle"
    healthcheck:
      test: ["CMD-SHELL", "wget --quiet --tries=1 --output-document=- http://localhost:9090/-/healthy || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 5

  grafana:
    image: grafana/grafana-oss:11.5.2
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_USER=admin
      - GF_SECURITY_ADMIN_PASSWORD=changeme   # ← CHANGE THIS
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - grafana_data:/var/lib/grafana
      - ./grafana/datasources.yaml:/etc/grafana/provisioning/datasources/datasources.yaml:ro
    depends_on:
      loki:
        condition: service_healthy
      prometheus:
        condition: service_healthy

volumes:
  loki_data:
  prometheus_data:
  grafana_data:
```

### 1.7 Start the external stack

```bash
cd ${MONITORING_HOME}
docker compose up -d

# Verify everything is healthy
docker compose ps
docker compose logs -f --tail=50   # watch for errors, Ctrl+C when satisfied

# Quick smoke tests
curl -s http://localhost:3100/ready    # Loki → "ready"
curl -s http://localhost:9090/-/healthy # Prometheus → "Prometheus Server is Healthy."
curl -s http://localhost:3000/api/health # Grafana → {"commit":"...","database":"ok",...}
```

### 1.8 Firewall rules

Ensure the external host allows inbound traffic from the RKE2 nodes:

```bash
# Ports needed:
#  3100/tcp — Loki (Fluent Bit → Loki)
#  9090/tcp — Prometheus remote-write receiver
#  3000/tcp — Grafana UI

# --- firewalld (RHEL/SLES) ---
sudo firewall-cmd --permanent --add-port={3100,9090,3000}/tcp
sudo firewall-cmd --reload

# --- ufw (Ubuntu) ---
sudo ufw allow 3100/tcp
sudo ufw allow 9090/tcp
sudo ufw allow 3000/tcp
```

---

## Phase 2 — RKE2 Cluster: Prometheus + Node Exporter + kube-state-metrics

We use the **kube-prometheus-stack** Helm chart from the `prometheus-community` repo. This bundles Prometheus, node-exporter, kube-state-metrics, and alertmanager. We disable the bundled Grafana since yours is external.

### 2.1 Add Helm repos

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
```

### 2.2 Create the monitoring namespace

```bash
kubectl create namespace monitoring
```

### 2.3 Prometheus stack values

Create `prometheus-values.yaml`:

```yaml
# Disable the bundled Grafana — we run it externally
grafana:
  enabled: false

# Prometheus server configuration
prometheus:
  prometheusSpec:
    # Use Longhorn for persistent storage
    storageSpec:
      volumeClaimTemplate:
        spec:
          storageClassName: longhorn
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 50Gi

    # Retain locally for 48h; long-term lives on the external host
    retention: 48h
    retentionSize: "45GB"

    # Remote-write to external Prometheus for long-term storage
    remoteWrite:
      - url: "http://<EXTERNAL_HOST_IP>:9090/api/v1/write"
        queueConfig:
          maxSamplesPerSend: 5000
          batchSendDeadline: 10s
          maxShards: 10

    # Scrape all ServiceMonitors across all namespaces
    serviceMonitorSelectorNilUsesHelmValues: false
    podMonitorSelectorNilUsesHelmValues: false

    # Resource limits (adjust to your cluster size)
    resources:
      requests:
        cpu: 500m
        memory: 1Gi
      limits:
        cpu: "2"
        memory: 4Gi

  # Expose Prometheus via a service (optional — useful for debugging)
  service:
    type: ClusterIP

# Node exporter runs on every node including masters
nodeExporter:
  enabled: true

# kube-state-metrics for Kubernetes object metrics
kubeStateMetrics:
  enabled: true

# Alertmanager — enable if you want alerting
alertmanager:
  enabled: true
  alertmanagerSpec:
    storage:
      volumeClaimTemplate:
        spec:
          storageClassName: longhorn
          accessModes: ["ReadWriteOnce"]
          resources:
            requests:
              storage: 5Gi

# Scrape RKE2 control plane components
kubeControllerManager:
  enabled: true
  endpoints:
    # RKE2 binds these on localhost by default — adjust if needed
    # You may need to check /etc/rancher/rke2/config.yaml
  service:
    enabled: true

kubeScheduler:
  enabled: true

kubeProxy:
  enabled: true

kubeEtcd:
  enabled: true
  service:
    enabled: true
```

> **RKE2-specific note:** RKE2 exposes kube-proxy metrics on `0.0.0.0:10249` by default. For etcd, scheduler, and controller-manager, you may need to adjust the bind addresses in `/etc/rancher/rke2/config.yaml` on your server nodes:
>
> ```yaml
> # /etc/rancher/rke2/config.yaml (on server nodes, then restart rke2-server)
> kube-controller-manager-arg:
>   - "bind-address=0.0.0.0"
> kube-scheduler-arg:
>   - "bind-address=0.0.0.0"
> etcd-expose-metrics: true
> ```

### 2.4 Install the Prometheus stack

```bash
helm upgrade --install kube-prometheus-stack \
  prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --values prometheus-values.yaml \
  --version 69.8.0 \
  --wait --timeout 10m
```

### 2.5 Verify Prometheus is running

```bash
kubectl -n monitoring get pods -l "app.kubernetes.io/name=prometheus"
kubectl -n monitoring get pods -l "app.kubernetes.io/name=node-exporter"
kubectl -n monitoring get pods -l "app.kubernetes.io/name=kube-state-metrics"

# Port-forward to verify the UI (optional)
kubectl -n monitoring port-forward svc/kube-prometheus-stack-prometheus 9090:9090 &
curl -s http://localhost:9090/api/v1/status/config | head -20
kill %1
```

---

## Phase 3 — RKE2 Cluster: Fluent Bit → Loki

### 3.1 Fluent Bit Helm values

Create `fluentbit-values.yaml`:

```yaml
kind: DaemonSet

image:
  repository: cr.fluentbit.io/fluent/fluent-bit
  tag: "3.2.8"

# Tolerations so Fluent Bit runs on control-plane / etcd nodes too
tolerations:
  - operator: Exists

serviceMonitor:
  enabled: true
  namespace: monitoring
  interval: 30s

config:
  service: |
    [SERVICE]
        Flush         5
        Log_Level     info
        Daemon        off
        Parsers_File  /fluent-bit/etc/parsers.conf
        HTTP_Server   On
        HTTP_Listen   0.0.0.0
        HTTP_Port     2020
        Health_Check  On

  inputs: |
    [INPUT]
        Name              tail
        Tag               kube.*
        Path              /var/log/containers/*.log
        Parser            cri
        DB                /var/log/fluentbit-kube.db
        Mem_Buf_Limit     50MB
        Skip_Long_Lines   On
        Refresh_Interval  5

    [INPUT]
        Name              systemd
        Tag               host.*
        Systemd_Filter    _SYSTEMD_UNIT=rke2-server.service
        Systemd_Filter    _SYSTEMD_UNIT=rke2-agent.service
        Systemd_Filter    _SYSTEMD_UNIT=kubelet.service
        Read_From_Tail    On
        DB                /var/log/fluentbit-systemd.db

  filters: |
    [FILTER]
        Name                kubernetes
        Match               kube.*
        Kube_URL            https://kubernetes.default.svc:443
        Kube_CA_File        /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
        Kube_Token_File     /var/run/secrets/kubernetes.io/serviceaccount/token
        Kube_Tag_Prefix     kube.var.log.containers.
        Merge_Log           On
        Merge_Log_Key       log_processed
        Keep_Log            Off
        K8S-Logging.Parser  On
        K8S-Logging.Exclude On
        Labels              On
        Annotations         Off
        Buffer_Size         256k

    [FILTER]
        Name    modify
        Match   kube.*
        Add     cluster rke2-prod

    [FILTER]
        Name    modify
        Match   host.*
        Add     cluster rke2-prod

  outputs: |
    [OUTPUT]
        Name                 loki
        Match                kube.*
        Host                 <EXTERNAL_HOST_IP>
        Port                 3100
        Labels               job=fluent-bit, cluster=rke2-prod
        Label_Keys           $kubernetes['namespace_name'],$kubernetes['pod_name'],$kubernetes['container_name']
        Remove_Keys          kubernetes,stream
        Auto_Kubernetes_Labels Off
        Line_Format          json
        Retry_Limit          5

    [OUTPUT]
        Name                 loki
        Match                host.*
        Host                 <EXTERNAL_HOST_IP>
        Port                 3100
        Labels               job=fluent-bit-systemd, cluster=rke2-prod
        Line_Format          json
        Retry_Limit          5

  ## CRI parser for containerd (RKE2 default runtime)
  customParsers: |
    [PARSER]
        Name        cri
        Format      regex
        Regex       ^(?<time>[^ ]+) (?<stream>stdout|stderr) (?<logtag>[^ ]*) (?<message>.*)$
        Time_Key    time
        Time_Format %Y-%m-%dT%H:%M:%S.%L%z

# Mount host log directories
volumeMounts:
  - name: varlog
    mountPath: /var/log
    readOnly: true
  - name: etcmachineid
    mountPath: /etc/machine-id
    readOnly: true

volumes:
  - name: varlog
    hostPath:
      path: /var/log
  - name: etcmachineid
    hostPath:
      path: /etc/machine-id

resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    cpu: 500m
    memory: 256Mi
```

### 3.2 Install Fluent Bit

```bash
helm upgrade --install fluent-bit \
  grafana/fluent-bit \
  --namespace monitoring \
  --values fluentbit-values.yaml \
  --wait --timeout 5m
```

> **Alternative:** You can also use the official Fluent Bit chart from `fluent/fluent-bit` (repo: `https://fluent.github.io/helm-charts`). The Grafana chart is a thin wrapper and both work well.

### 3.3 Verify Fluent Bit

```bash
# All pods should be Running (one per node)
kubectl -n monitoring get pods -l app.kubernetes.io/name=fluent-bit -o wide

# Check logs for errors
kubectl -n monitoring logs -l app.kubernetes.io/name=fluent-bit --tail=30

# Verify Loki is receiving data (run from external host)
curl -s "http://localhost:3100/loki/api/v1/labels" | python3 -m json.tool
# You should see labels like "namespace_name", "pod_name", "cluster", etc.
```

---

## Phase 4 — ServiceMonitors for Your Application Stack

Create ServiceMonitors so Prometheus scrapes metrics from your existing workloads.

### 4.1 HAProxy

If using the HAProxy Kubernetes Ingress Controller or a Helm-deployed HAProxy, it likely already exposes a `/metrics` endpoint. Create a ServiceMonitor:

```yaml
# haproxy-servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: haproxy
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  namespaceSelector:
    matchNames:
      - haproxy-controller    # ← adjust to your HAProxy namespace
  selector:
    matchLabels:
      app: haproxy             # ← adjust to match your HAProxy service labels
  endpoints:
    - port: metrics            # ← adjust to your metrics port name
      interval: 30s
```

### 4.2 MetalLB

MetalLB exposes Prometheus metrics by default on the speaker and controller pods.

```yaml
# metallb-servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: metallb
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  namespaceSelector:
    matchNames:
      - metallb-system
  selector:
    matchLabels:
      app.kubernetes.io/name: metallb
  endpoints:
    - port: monitoring
      interval: 30s
```

### 4.3 Longhorn

Longhorn exposes a metrics endpoint on the longhorn-manager service.

```yaml
# longhorn-servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: longhorn
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  namespaceSelector:
    matchNames:
      - longhorn-system
  selector:
    matchLabels:
      app: longhorn-manager
  endpoints:
    - port: manager
      interval: 30s
```

> **Tip:** Longhorn also has a built-in Grafana dashboard. Import dashboard ID **16888** in Grafana.

### 4.4 Velero

```yaml
# velero-servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: velero
  namespace: monitoring
  labels:
    release: kube-prometheus-stack
spec:
  namespaceSelector:
    matchNames:
      - velero
  selector:
    matchLabels:
      app.kubernetes.io/name: velero
  endpoints:
    - port: monitoring
      interval: 60s
```

### 4.5 Apply them all

```bash
kubectl apply -f haproxy-servicemonitor.yaml
kubectl apply -f metallb-servicemonitor.yaml
kubectl apply -f longhorn-servicemonitor.yaml
kubectl apply -f velero-servicemonitor.yaml
```

---

## Phase 5 — Grafana Dashboards

Log into Grafana at `http://<EXTERNAL_HOST_IP>:3000` (admin / changeme).

### 5.1 Recommended dashboard imports (by ID from grafana.com)

| Dashboard | Grafana ID | Purpose |
|---|---|---|
| Kubernetes Cluster Monitoring | **3119** | Overall cluster health |
| Node Exporter Full | **1860** | Detailed per-node metrics |
| Kubernetes / Pods | **15760** | Pod-level CPU/memory/network |
| Longhorn | **16888** | Longhorn volume health |
| Fluent Bit | **7752** | Fluent Bit pipeline metrics |
| Loki & Promtail / Logs | **13639** | Log exploration dashboard |
| CoreDNS | **15762** | DNS resolution metrics |
| etcd | **3070** | etcd cluster health |

Import via: **Grafana → Dashboards → New → Import → Enter ID → Load → Select "Prometheus" data source → Import**

### 5.2 Create a custom Loki "Explore" workflow

In Grafana, go to **Explore** → select **Loki** data source → use LogQL:

```logql
# All logs from a specific namespace
{namespace_name="default"} |= ""

# Error logs cluster-wide
{cluster="rke2-prod"} |~ "(?i)error|panic|fatal"

# Specific pod logs
{pod_name=~"my-app.*"} | json | line_format "{{.message}}"

# RKE2 system logs
{job="fluent-bit-systemd"} |= "rke2"
```

---

## Phase 6 — Validation Checklist

Run through this after everything is deployed:

```bash
# ── External Host ──
docker compose -f /opt/monitoring/docker-compose.yml ps          # all healthy
curl -s http://localhost:3100/ready                               # ready
curl -s http://localhost:9090/-/healthy                           # healthy
curl -s http://localhost:3000/api/health                          # ok

# ── RKE2 Cluster ──
kubectl -n monitoring get pods                                    # all Running
kubectl -n monitoring get servicemonitors                         # list all SMs

# ── Data flowing? ──
# Loki has labels
curl -s "http://<EXTERNAL_HOST>:3100/loki/api/v1/labels"

# Prometheus on external host has remote-write metrics
curl -s "http://<EXTERNAL_HOST>:9090/api/v1/label/__name__/values" | grep -c .
# Should return hundreds of metric names

# Grafana dashboards load without "No Data"
```

---

## Appendix A — Troubleshooting

**Fluent Bit can't reach Loki:**
- Check firewall on external host (port 3100)
- Check network policies in the cluster (`kubectl get networkpolicies -A`)
- Test from a Fluent Bit pod: `kubectl -n monitoring exec -it ds/fluent-bit -- curl -s http://<EXTERNAL_HOST>:3100/ready`

**Prometheus remote-write failing:**
- Check Prometheus logs: `kubectl -n monitoring logs sts/prometheus-kube-prometheus-stack-prometheus --tail=50`
- Look for `remote_write` errors
- Verify the `--web.enable-remote-write-receiver` flag is set on external Prometheus

**Loki S3 errors:**
- Verify the bucket exists: `aws --endpoint-url http://<SEAWEEDFS_HOST>:8333 s3 ls s3://loki-logs/`
- Check Loki logs: `docker logs loki --tail=50`
- Ensure `s3forcepathstyle: true` is set (required for SeaweedFS)

**RKE2 control-plane scraping:**
- etcd, scheduler, controller-manager may bind to `127.0.0.1` — update `/etc/rancher/rke2/config.yaml` and restart

---

## Appendix B — Security Hardening (Recommended)

For production use, consider:

1. **TLS everywhere** — Put Loki and Prometheus behind a reverse proxy (nginx/caddy) with TLS on the external host
2. **Basic auth** — Enable basic auth on Loki's push endpoint to prevent unauthorized log ingestion
3. **Network policies** — Restrict which pods can egress to the external host
4. **Grafana auth** — Integrate with LDAP/OIDC instead of local admin accounts
5. **Prometheus remote-write auth** — Use bearer token or basic auth on the receiver

---

## Appendix C — Quick Reference: All Placeholders to Replace

| Placeholder | Description | Example |
|---|---|---|
| `<EXTERNAL_HOST_IP>` | IP of your Docker monitoring host | `10.0.1.50` |
| `<SEAWEEDFS_HOST>` | IP/hostname of your SeaweedFS server | `10.0.1.60` |
| `<ACCESS_KEY>` | SeaweedFS S3 access key | `admin` |
| `<SECRET_KEY>` | SeaweedFS S3 secret key | `supersecret` |
| `changeme` | Grafana admin password | (your secure password) |
| `rke2-prod` | Cluster label (used in queries) | Any identifier you prefer |
| Namespace/label selectors in ServiceMonitors | Must match your actual deployments | `kubectl get svc -A --show-labels` |
