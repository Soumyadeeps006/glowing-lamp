# Monitoring Setup with Prometheus & Grafana

## Overview
This repository contains a **Docker‑Compose** based monitoring stack that provides:
- **Prometheus** – metric collection and storage
- **Grafana** – beautiful dashboards for visualising those metrics
- **Node Exporter** – system‑level metrics (CPU, memory, disk, network)

The stack is ready to run on any Linux host (or Windows with Docker Desktop) and works out‑of‑the‑box.

## Prerequisites
- Docker Engine & Docker Compose (or Docker Desktop on Windows) installed and running.
- Sufficient permissions to create Docker networks/volumes.

## Directory Layout
```
monitoring-setup/
├─ docker-compose.yml          # Docker‑Compose definition
├─ prometheus/
│   └─ prometheus.yml         # Prometheus server config
├─ grafana/
│   └─ provisioning/
│       └─ datasources/datasource.yml   # Grafana datasource config
├─ LICENSE                    # MIT license
├─ .gitignore                 # Files/dirs to ignore in VCS
└─ README.md                  # ▶ you are reading this
```

## Quick Start
```bash
# 1. Ensure Docker is running
docker version

# 2. Start the stack (from this directory)
docker compose -f docker-compose.yml up -d
```
The services will be reachable at:
- **Prometheus**: http://localhost:9090
- **Grafana**:    http://localhost:3000  (login: `admin` / `admin`)
- **Node Exporter**: http://localhost:9100/metrics

### Verify Prometheus Targets
```bash
curl -s http://localhost:9090/api/v1/targets | head -n 20
```
You should see the `node_exporter` target marked **up**.

## Grafana Dashboard
The stack ships with a minimal dashboard that displays:
- CPU usage
- Memory utilization
- Disk I/O
- Network traffic

After logging into Grafana, the dashboard is automatically imported via the provisioning files.

## Customisation
- **Prometheus**: edit `prometheus/prometheus.yml` to add more scrape targets or recording rules.
- **Grafana**: add your own dashboards under `grafana/provisioning/dashboards/` and reference them in `datasource.yml`.
- **Node Exporter**: expose additional host metrics by passing flags in `docker-compose.yml`.

## Stopping & Cleaning Up
```bash
# Stop containers
docker compose -f docker-compose.yml down

# Remove persistent volumes (data will be lost)
docker volume rm monitoring-setup_prometheus_data monitoring-setup_grafana_data
```

## License
This project is licensed under the **MIT License** – see the `LICENSE` file.

## Author
Created by DeepS.

## Contact
For questions or issues, please open an issue on GitHub.

## Project URL
[https://roadmap.sh/projects/monitoring](https://roadmap.sh/projects/monitoring)