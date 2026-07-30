# Grafana & Prometheus

This repository contains documentation to install and run Prometheus and Grafana for monitoring.

## Overview

- Prometheus: monitoring and alerting toolkit that scrapes metrics from instrumented targets.
- Grafana: visualization and dashboarding tool that can use Prometheus as a data source.

This README covers simple installation options for:
- Local binary installation (Linux)
- Docker
- Kubernetes (Helm)

## Prerequisites

- A Linux machine (examples use Ubuntu/Debian), or Docker installed, or a Kubernetes cluster.
- For Kubernetes examples, Helm 3 installed and configured with cluster access.
- Sudo or root privileges for system installs.

---

## Prometheus

### 1) Quickstart with Docker

Run Prometheus in a Docker container:

```bash
docker run -d --name prometheus \
  -p 9090:9090 \
  -v $(pwd)/prometheus.yml:/etc/prometheus/prometheus.yml \
  prom/prometheus:latest
```

Create a simple `prometheus.yml` in the current directory:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']
```

Access Prometheus UI: http://localhost:9090

### 2) Linux (download binary)

1. Download the latest Prometheus release from https://prometheus.io/download/ or use wget:

```bash
# example: replace with latest version tag
wget https://github.com/prometheus/prometheus/releases/download/v2.45.0/prometheus-2.45.0.linux-amd64.tar.gz

# extract
tar xzf prometheus-*.tar.gz
cd prometheus-*/
```

2. Edit `prometheus.yml` (sample above) and start Prometheus:

```bash
./prometheus --config.file=prometheus.yml
```

Prometheus will listen on port 9090 by default.

### 3) Kubernetes (Helm)

Add the Prometheus community Helm repo and install kube-prometheus-stack (includes Prometheus, Alertmanager, node-exporter):

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install my-prom-stack prometheus-community/kube-prometheus-stack --namespace monitoring --create-namespace
```

Check pods:

```bash
kubectl get pods -n monitoring
```

Prometheus (and Alertmanager) services are created in the `monitoring` namespace. Use port-forward to access the Prometheus UI locally:

```bash
kubectl port-forward -n monitoring svc/my-prom-stack-kube-prometheus-prometheus 9090:9090
# then open http://localhost:9090
```

---

## Grafana

### 1) Quickstart with Docker

Run Grafana in Docker:

```bash
docker run -d --name grafana -p 3000:3000 grafana/grafana:latest
```

Default login: admin / admin (you will be prompted to change the password on first login).
Open Grafana UI: http://localhost:3000

Add Prometheus as a data source:
- In Grafana go to Configuration -> Data Sources -> Add data source -> Prometheus
- URL: http://host.docker.internal:9090 (if using Docker Desktop) or http://localhost:9090
- Save & test

### 2) Linux (APT on Debian/Ubuntu)

1. Install prerequisites and add Grafana APT repo:

```bash
sudo apt-get install -y apt-transport-https software-properties-common wget
wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
# Add repo (change stable to beta/nightly if needed)
echo "deb https://packages.grafana.com/oss/deb stable main" | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt-get update
sudo apt-get install grafana
```

2. Start Grafana:

```bash
sudo systemctl enable --now grafana-server
```

Open http://localhost:3000 and login with admin/admin.

### 3) Kubernetes (Helm)

Install Grafana via Helm (bitnami or grafana chart). Example using grafana chart:

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm install my-grafana grafana/grafana --namespace monitoring --create-namespace
```

Get admin password:

```bash
kubectl get secret --namespace monitoring my-grafana -o jsonpath="{.data.admin-password}" | base64 --decode; echo
```

Port-forward to access Grafana:

```bash
kubectl port-forward -n monitoring svc/my-grafana 3000:80
# open http://localhost:3000
```

Add Prometheus as a data source in Grafana (URL: Prometheus service in the same namespace, e.g., http://my-prom-stack-kube-prometheus-prometheus.monitoring.svc.cluster.local:9090).

---

## Example: Run both with Docker Compose

Create a `docker-compose.yml` (simple example):

```yaml
version: '3'
services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - 9090:9090

  grafana:
    image: grafana/grafana
    ports:
      - 3000:3000
    depends_on:
      - prometheus
```

Start:

```bash
docker-compose up -d
```

Open Grafana and configure Prometheus data source at http://prometheus:9090 (from Grafana container view) or http://localhost:9090 from host.

---

## Verification

- Prometheus: visit http://localhost:9090/targets to see scraped targets.
- Grafana: visit http://localhost:3000 and import a Prometheus dashboard (e.g., community dashboards) to visualize metrics.

## Helpful links

- Prometheus docs: https://prometheus.io/docs/
- Grafana docs: https://grafana.com/docs/
- kube-prometheus-stack (helm): https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack

---

If you want, I can also add sample `prometheus.yml`, `docker-compose.yml`, and a basic Grafana provisioning folder to this repository—tell me which option you prefer.