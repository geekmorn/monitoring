# Monitoring Stack

Complete, ready-to-use monitoring solution for servers and Docker containers.

## Included

| Component | Description |
|-----------|-------------|
| [Prometheus](https://prometheus.io/) | Metrics collection and storage |
| [Grafana](https://grafana.com/) | Visualization with pre-configured datasource |
| [Node Exporter](https://prometheus.io/docs/guides/node-exporter/) | Host metrics (CPU, RAM, disk, network) |
| [cAdvisor](https://github.com/google/cadvisor) | Docker container metrics |

## Dashboards

| Dashboard | Metrics |
|-----------|---------|
| Node Exporter | CPU, RAM, disk usage, network I/O, system load |
| Docker / cAdvisor | Container resources, CPU/RAM per container |

---

## Platform Support

| Component | Linux x86_64 | Linux ARM | macOS | Windows |
|-----------|:------------:|:---------:|:-----:|:-------:|
| Prometheus | ✅ | ✅ | ✅ | ✅ |
| Grafana | ✅ | ✅ | ✅ | ✅ |
| Node Exporter | ✅ | ✅ | ❌ | ❌ |
| cAdvisor | ✅ | ⚠️ | ❌ | ❌ |

**Notes:**
- **Node Exporter** relies on Linux `/proc` and `/sys` filesystems
- **cAdvisor** mounts Linux-specific paths (`/sys`, `/var/lib/docker`)
- On macOS/Windows, Docker runs in a VM, making host metrics inaccessible
- ARM support for cAdvisor may vary; use specific version if issues occur

---

## Requirements

- [Docker](https://docs.docker.com/engine/install/) 20.10+
- [Docker Compose](https://docs.docker.com/compose/install/) 2.0+

---

## Installation

### 1. Clone and Configure

```bash
git clone <repository-url> monitoring
cd monitoring
cp .env.example .env
```

### 2. Start Services

```bash
docker compose up -d
```

### 3. Verify

```bash
docker compose ps
```

All containers should show `Up` status.

### 4. Access Grafana

Open `http://<server-ip>:82` and login with credentials from `.env`.

---

## Configuration

### Prometheus

File: `prometheus.yml`

| Parameter | Value | Description |
|-----------|-------|-------------|
| `scrape_interval` | 15s | Metrics collection interval |
| `retention.time` | 30d | Data retention period |
| `retention.size` | 10GB | Maximum storage size |

### Grafana (.env)

| Parameter | Description |
|-----------|-------------|
| `ADMIN_USER` | Administrator username |
| `ADMIN_PASSWORD` | Administrator password |

Default port: **82**

### Updating Dashboards / Datasources

After modifying files in `grafana/provisioning/`:

```bash
docker compose restart grafana
```

Grafana reloads provisioning files on startup. Changes will be applied after restart.

---

## Services

| Service | URL |
|---------|-----|
| Grafana | `http://<ip>:82` |
| Prometheus | `http://<ip>:9090` |
| cAdvisor | `http://<ip>:8080` |
| Node Exporter | `http://<ip>:9100/metrics` |
