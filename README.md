# Alloy-as-Gateway Demo

A demo project that mimics a common customer scenario: **multiple data sources** (Node Exporter, Telegraf, Blackbox) collected via different methods, sent to **multiple Alloy instances**, with a central **Alloy gateway** that sanitizes and forwards metrics to storage.

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│  DATA SOURCES                                                                │
├─────────────────────────────────────────────────────────────────────────────┤
│  Node Exporter (9100)     cAdvisor (8080)           Telegraf-scrape (9273)  │
│  Blackbox (HTTP probes)   Telegraf-push (HTTP)      prometheus_client        │
└─────────────────────────────────────────────────────────────────────────────┘
         │                           │                          │
         ▼                           ▼                          ▼
┌─────────────────────┐    ┌─────────────────────┐    ┌─────────────────────┐
│  Alloy Collector 1  │    │  Alloy Collector 2   │    │  Alloy Gateway       │
│  • node_exporter    │    │  • telegraf (scrape) │    │  • receive_http      │
│  • cadvisor         │    │                     │    │                      │
│  • blackbox         │    │                     │    │  • relabel/sanitize   │
│  remote_write ─────┼────┼─────────────────────┼────┼─► • remote_write     │
└─────────────────────┘    └─────────────────────┘    └─────────────────────┘
                                                               │
                                                               ▼
                                                    ┌─────────────────────┐
                                                    │  Grafana Cloud     │
                                                    │  (Prometheus)      │
                                                    └─────────────────────┘
```

## Prerequisites

- Docker and Docker Compose
- A [Grafana Cloud](https://grafana.com/products/cloud/) account (free tier works)

## Setup

### 1. Configure Grafana Cloud credentials

Create a `.env` file from the template and add your Grafana Cloud credentials:

```bash
cp .env.example .env
```

Edit `.env` and fill in your values:

| Variable | Description | Where to find it |
|----------|-------------|------------------|
| `GRAFANA_CLOUD_PROMETHEUS_URL` | Remote write endpoint URL | Grafana Cloud Portal → Your stack → Details → Metrics → Remote write endpoint |
| `GRAFANA_CLOUD_PROMETHEUS_USERNAME` | Instance ID (numeric) | Same page, under "User" or "Username" |
| `GRAFANA_CLOUD_PROMETHEUS_PASSWORD` | API token | Create at Grafana Cloud Portal → My Account → API Keys (needs **MetricsPublisher** role) |

**Example `.env`:**

```
GRAFANA_CLOUD_PROMETHEUS_URL=https://prometheus-prod-XX-prod-us-central-0.grafana.net/api/prom/push
GRAFANA_CLOUD_PROMETHEUS_USERNAME=123456
GRAFANA_CLOUD_PROMETHEUS_PASSWORD=glc_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
```

> **Important:** Never commit `.env` to version control. It is listed in `.gitignore`.
>
> If you run `docker compose up` without a valid `.env`, the alloy-gateway container will fail to connect to Grafana Cloud.

### 2. Start the demo

```bash
docker compose up -d
```

### 3. View metrics

- **Grafana Cloud:** Open your Grafana Cloud stack → Explore → select Prometheus datasource
- **Alloy UIs:** http://localhost:12345 (collector-1), http://localhost:12346 (collector-2), http://localhost:12347 (gateway)

### 4. Verify the data flow

The demo adds labels so you can trace metrics from collectors through the gateway:

| Label | Meaning |
|-------|---------|
| `collector="collector-1"` | Metric was scraped by Alloy Collector 1 (node_exporter, cadvisor, blackbox) |
| `collector="collector-2"` | Metric was scraped by Alloy Collector 2 (telegraf-scrape) |
| `collector="telegraf-push"` | Metric was pushed directly to the gateway by Telegraf (bypasses collectors) |
| `pipeline_stage="gateway_sanitized"` | Metric was processed by the Alloy Gateway (relabeled, sanitized) |
| `gateway="alloy"` | Metric passed through the gateway before reaching Grafana Cloud |

**In Grafana Cloud Explore**, run these PromQL queries to see the pipeline in action:

```
# All metrics that passed through the gateway (everything in this demo)
{gateway="alloy"}

# Metrics collected by Collector 1 (node, cadvisor, blackbox)
{collector="collector-1"}

# Metrics collected by Collector 2 (telegraf-scrape)
{collector="collector-2"}

# Metrics pushed directly to gateway by Telegraf (no collector)
{collector="telegraf-push"}

# Count unique metrics by collector
count by (collector) ({pipeline_stage="gateway_sanitized"})
```

**In the Alloy UIs** (http://localhost:12345, 12346, 12347), use the Graph tab to see the component pipeline and confirm data is flowing between scrape → remote_write (collectors) and receive_http → relabel → remote_write (gateway).

## What's Included

| Component | Purpose |
|-----------|---------|
| **node-exporter** | System metrics (CPU, memory, disk) – scraped by Alloy |
| **cadvisor** | Container metrics (CPU, memory, network per container) – scraped by Alloy |
| **telegraf-scrape** | Exposes `/metrics` via prometheus_client – scraped by Alloy |
| **telegraf-push** | Pushes metrics via Prometheus remote write – direct to gateway |
| **alloy-collector-1** | Scrapes node-exporter, cadvisor, blackbox probes → gateway |
| **alloy-collector-2** | Scrapes telegraf-scrape → gateway |
| **alloy-gateway** | Receives from collectors + Telegraf, relabels, → Grafana Cloud |

## Collection Methods Demonstrated

1. **Scrape (pull)**: Node Exporter, cAdvisor, Telegraf prometheus_client, Blackbox – Alloy scrapes `/metrics`
2. **Remote write (push)**: Collectors and Telegraf-push send to gateway's `prometheus.receive_http`
3. **Blackbox probes**: HTTP health checks via Alloy's embedded blackbox exporter

## Port Reference

| Service | Port | Purpose |
|---------|------|---------|
| node-exporter | 29100 (host) | Metrics (container uses 9100) |
| cadvisor | 8080 | Container metrics |
| telegraf-scrape | 9273 | /metrics for scrape |
| alloy-collector-1 | 12345 | Alloy UI |
| alloy-collector-2 | 12346 | Alloy UI |
| alloy-gateway | 12347, 9999 | Alloy UI, remote write receiver |

## Further reading

Grafana documentation on using multiple Alloy instances with a gateway:

- **[prometheus.receive_http](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.receive_http/)** – Describes using Alloy as a proxy for Prometheus metrics. The "Proxy metrics" example shows one Alloy instance sending to another Alloy's `receive_http` endpoint (the gateway pattern used in this demo).
- **[prometheus.remote_write](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.remote_write/)** – Reference for the component collectors use to send metrics to the gateway.
- **[Alloy clustering](https://grafana.com/docs/alloy/latest/get-started/clustering)** – For running multiple Alloy instances with automatic workload distribution.

## Extending the Demo

- **JMX Exporter**: Add a Java app (e.g. Kafka) with JMX exporter, scrape via Alloy
- **More collectors**: Add `alloy-collector-3` with different scrape jobs
- **Relabel rules**: Edit `configs/alloy-gateway.alloy` to add filtering, label drops, or enrichment
