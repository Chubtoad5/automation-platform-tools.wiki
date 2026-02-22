## Optional: Monitoring Stack (Grafana, Loki, Prometheus)

> **Recommendation:** Only deploy the monitoring stack if you plan to use an external log or metrics collector — such as Fluent Bit or a Prometheus remote-write agent — to ship data to this host. If no external agents are configured, this stack adds unnecessary overhead.

The monitoring stack runs as a second Docker Compose project that attaches to the existing `seaweed_net` network. Loki stores logs in the SeaweedFS S3 bucket. Grafana is proxied through Caddy with TLS.

### Define Additional Variables

```bash
CLUSTER_NAME="edge-lab"
LOKI_BUCKET="loki-logs"
GRAFANA_FQDN="grafana.${HOST_FQDN}"
```

### 1. Create Directories

```bash
sudo mkdir -p /opt/monitoring/loki/data
sudo mkdir -p /opt/monitoring/prometheus/data
sudo mkdir -p /opt/monitoring/grafana/data
sudo mkdir -p /opt/monitoring/grafana/provisioning/datasources
sudo chmod 777 /opt/monitoring/loki/data \
               /opt/monitoring/prometheus/data \
               /opt/monitoring/grafana/data
```

### 2. Create the Loki S3 Bucket

```bash
echo "s3.bucket.create -name ${LOKI_BUCKET} -owner=${S3_USER}" \
  | docker exec -i seaweed-mini /usr/bin/weed shell
```

### 3. Write Loki Configuration

```bash
sudo tee /opt/monitoring/loki/loki-config.yaml > /dev/null <<EOF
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
    endpoint: http://seaweed-mini:8333
    bucketnames: ${LOKI_BUCKET}
    access_key_id: ${S3_ACCESS_KEY}
    secret_access_key: ${S3_SECRET_KEY}
    s3forcepathstyle: true
    insecure: true

compactor:
  working_directory: /loki/compactor
  compaction_interval: 10m
  retention_enabled: true
  retention_delete_delay: 2h
  delete_request_store: s3

limits_config:
  retention_period: 30d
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
EOF
```

### 4. Write Prometheus Configuration

```bash
sudo tee /opt/monitoring/prometheus/prometheus.yml > /dev/null <<EOF
global:
  scrape_interval: 15s
  evaluation_interval: 15s
  external_labels:
    cluster: ${CLUSTER_NAME}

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
EOF
```

### 5. Write Grafana Datasources

```bash
sudo tee /opt/monitoring/grafana/provisioning/datasources/datasources.yaml > /dev/null <<EOF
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
EOF
```

### 6. Add Grafana to the Caddyfile

Append a Grafana virtual host to `/opt/caddy/Caddyfile` and add port `3000` to the Caddy container.

```bash
sudo tee -a /opt/caddy/Caddyfile > /dev/null <<EOF

${GRAFANA_FQDN}:3000, https://${HOST_IP}:3000 {
    tls internal
    reverse_proxy grafana:3000
}
EOF
```

Add port `3000` to the caddy service in the compose file:

```bash
sudo sed -i '/- "8333:8333"/a\      - "3000:3000"' /opt/seaweedfs/seaweedfs-compose.yaml
```

Reload Caddy:

```bash
sudo docker compose -f /opt/seaweedfs/seaweedfs-compose.yaml up -d --force-recreate caddy
```

### 7. Write the Monitoring Compose File

```bash
sudo tee /opt/monitoring/docker-compose.yml > /dev/null <<EOF
networks:
  seaweed_net:
    external: true
    name: seaweed_net

services:
  loki:
    image: grafana/loki:3.4.2
    container_name: loki
    restart: unless-stopped
    ports:
      - "3100:3100"
    volumes:
      - /opt/monitoring/loki/loki-config.yaml:/etc/loki/local-config.yaml:ro
      - /opt/monitoring/loki/data:/loki
    command: -config.file=/etc/loki/local-config.yaml
    networks:
      - seaweed_net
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
      - /opt/monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - /opt/monitoring/prometheus/data:/prometheus
    command:
      - "--config.file=/etc/prometheus/prometheus.yml"
      - "--storage.tsdb.path=/prometheus"
      - "--storage.tsdb.retention.time=90d"
      - "--web.enable-remote-write-receiver"
      - "--web.enable-lifecycle"
    networks:
      - seaweed_net
    healthcheck:
      test: ["CMD-SHELL", "wget --quiet --tries=1 --output-document=- http://localhost:9090/-/healthy || exit 1"]
      interval: 15s
      timeout: 5s
      retries: 5

  grafana:
    image: grafana/grafana-oss:11.5.2
    container_name: grafana
    restart: unless-stopped
    environment:
      - GF_SECURITY_ADMIN_USER=${SWFS_USER}
      - GF_SECURITY_ADMIN_PASSWORD=${SWFS_PASSWORD}
      - GF_USERS_ALLOW_SIGN_UP=false
    volumes:
      - /opt/monitoring/grafana/data:/var/lib/grafana
      - /opt/monitoring/grafana/provisioning/datasources/datasources.yaml:/etc/grafana/provisioning/datasources/datasources.yaml:ro
    networks:
      - seaweed_net
    depends_on:
      loki:
        condition: service_healthy
      prometheus:
        condition: service_healthy
EOF
```

### 8. Start the Monitoring Stack

```bash
sudo docker compose -f /opt/monitoring/docker-compose.yml up -d
```

Check that Loki becomes healthy before sending logs:

```bash
until docker exec loki wget -qO- http://localhost:3100/ready 2>/dev/null | grep -q "ready"; do
  echo "Waiting for Loki..."; sleep 10
done
echo "Monitoring stack is ready."
```

Save the monitoring credentials for use by external agents:

```bash
sudo tee /opt/seaweedfs/monitoring-credentials.env > /dev/null <<EOF
MONITORING_HOST=${HOST_IP}
MONITORING_S3_ACCESS_KEY=${S3_ACCESS_KEY}
MONITORING_S3_SECRET_KEY=${S3_SECRET_KEY}
MONITORING_S3_ENDPOINT=http://${HOST_IP}:8333
MONITORING_LOKI_BUCKET=${LOKI_BUCKET}
MONITORING_LOKI_PORT=3100
MONITORING_PROMETHEUS_PORT=9090
CLUSTER_NAME=${CLUSTER_NAME}
EOF
sudo chmod 600 /opt/seaweedfs/monitoring-credentials.env
```

**Monitoring endpoints:**

| Service | URL | Auth |
|:--------|:----|:-----|
| Grafana | `https://${HOST_IP}:3000` | `${SWFS_USER}` / `${SWFS_PASSWORD}` |
| Loki | `http://${HOST_IP}:3100` | None |
| Prometheus | `http://${HOST_IP}:9090` | None |

---
---