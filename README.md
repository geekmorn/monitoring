# Monitoring Stack

<p>
  <a href="https://docs.docker.com/compose/"><img alt="Docker Compose 2.0+" src="https://shieldcn.dev/badge/Docker_Compose-2.0%2B-2496ED.svg?logo=docker&variant=secondary" /></a>
  <a href="https://prometheus.io/"><img alt="Prometheus" src="https://shieldcn.dev/badge/Prometheus-metrics-E6522C.svg?logo=prometheus&variant=secondary" /></a>
  <a href="https://grafana.com/"><img alt="Grafana" src="https://shieldcn.dev/badge/Grafana-dashboards-F46800.svg?logo=grafana&variant=secondary" /></a>
  <img alt="Platform: Linux" src="https://shieldcn.dev/badge/platform-Linux-FCC624.svg?logo=linux&variant=secondary" />
</p>

Ready-to-use Docker Compose stack for monitoring a Linux host and its Docker containers: Prometheus, Grafana, Node Exporter and cAdvisor with pre-provisioned dashboards.

## Requirements

- Linux host (x86_64; ARM may work, cAdvisor support varies)
- [Docker Engine](https://docs.docker.com/engine/install/) 20.10+ with [Compose](https://docs.docker.com/compose/install/) 2.0+
- Free ports: `3050`, `8080`, `9090`, `9100`

> [!NOTE]
> Docker Desktop (macOS/Windows) is not supported: the stack relies on `network_mode: host` and Linux `/proc`, `/sys` and `/var/lib/docker`.

## Quick start

```bash
git clone git@github.com:geekmorn/monitoring.git
cd monitoring
cp .env.example .env   # set ADMIN_USER and ADMIN_PASSWORD
docker compose up -d
```

Open `http://<server-ip>:3050` and sign in with the credentials from `.env`.

## Services

| Service | Purpose | Endpoint |
|---------|---------|----------|
| [Grafana](https://grafana.com/) | Dashboards | `http://<ip>:3050` |
| [Prometheus](https://prometheus.io/) | Metrics storage | `http://<ip>:9090` |
| [cAdvisor](https://github.com/google/cadvisor) | Container metrics | `http://<ip>:8080` |
| [Node Exporter](https://github.com/prometheus/node_exporter) | Host metrics | `http://<ip>:9100/metrics` |

## Dashboards

Provisioned automatically from [`grafana/provisioning/dashboards/json`](grafana/provisioning/dashboards/json):

- **Node Exporter** — CPU, memory, disk, network I/O, system load
- **Docker / cAdvisor** — CPU and memory per container

## Configuration

| Setting | Default | Where |
|---------|---------|-------|
| Grafana admin credentials | — | `.env` |
| Grafana port | `3050` | `docker-compose.yml` (`GF_SERVER_HTTP_PORT`) |
| Scrape interval | `15s` | `prometheus.yml` |
| Retention | `30d` / `10GB` | `docker-compose.yml` (Prometheus flags) |

After changing anything in `grafana/provisioning/`, apply it with:

```bash
docker compose restart grafana
```
