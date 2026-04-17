# Change Stream DB — Prometheus & Grafana Sidecar

A sidecar Docker Compose stack that scrapes Prometheus metrics from [change_stream_db](https://github.com/Fujio-Turner/change_stream_db) and displays them in a pre-built Grafana dashboard.

## Quick Start

1. Make sure `change_stream_db` is running and exposing metrics on port `9090/_metrics`.

2. Start the sidecar stack:

   ```bash
   docker compose up -d
   ```

3. Open Grafana at **http://localhost:3000** (login: `admin` / `admin`).

4. The **Change Stream DB** dashboard is auto-provisioned as the home dashboard.

## Configuration

### Prometheus Target

Edit `prometheus/prometheus.yml` to change the scrape target. The default uses `host.docker.internal:9090` which works when `change_stream_db` runs on the Docker host. If it runs in the same Docker network, replace the target with the container name:

```yaml
static_configs:
  - targets: ["change_stream_db_container:9090"]
```

### Ports

| Service    | Host Port | Container Port |
|------------|-----------|----------------|
| Prometheus | 9091      | 9090           |
| Grafana    | 3000      | 3000           |

Prometheus uses port **9091** on the host to avoid conflicting with `change_stream_db`'s port 9090.

## Dashboard Sections

- **Overview** — Uptime, poll cycles, errors, checkpoint seq, output endpoint status, active tasks
- **Changes Feed** — Received/processed/filtered rates, batch sizes, deletes & removes
- **Document Fetching** — Fetch rates, errors, and latency percentiles
- **Output / Downstream** — Request rates, success/errors, response time percentiles, breakdown by HTTP method
- **Bytes & Throughput** — Bytes received vs output rate
- **Mapper** — Matched/skipped/errors, SQL ops generated
- **Batches & Checkpoints** — Batch rates, checkpoint save/load rates, batch processing time
- **Retries, Dead Letters & Streaming** — Retry rates, dead letter queue, stream reconnects/messages
- **Health Probes** — Probe rates, failures, probe latency
- **Changes Request Latency** — _changes HTTP request time percentiles
