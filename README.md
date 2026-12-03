# lab14-observability

Practice 14 — Observability: metrics, dashboards, alerts, and logs (Track B: Docker Compose).

## Stack
- **lab14-app**: Flask service exposing RED metrics (`/metrics`) and JSON logs with `request_id`
- **Prometheus**: scrapes `lab14-app`, evaluates recording and alerting rules
- **Alertmanager**: routes alerts to webhook receiver and handles inhibition rules
- **webhook**: Python HTTP receiver simulating Slack/Telegram notifications
- **Loki + Grafana Alloy**: collects container stdout/stderr JSON logs and stores them for LogQL queries
- **Grafana**: provisioned Prometheus & Loki data sources and dashboard-as-code (`dashboards/lab14.json`)

## Quick Start

```bash
echo "GRAFANA_PASSWORD=$(openssl rand -hex 12)" > .env
docker compose up -d --build
docker compose ps
```

- App: `http://localhost:8000`
- Prometheus: `http://localhost:9090`
- Alertmanager: `http://localhost:9093`
- Grafana: `http://localhost:3000` (`admin` + password from `.env`)

## Runbooks
- [HighErrorRate](runbooks/high-error-rate.md)
- [AppDown](runbooks/app-down.md)
- [HighLatencyP95](runbooks/high-latency-p95.md)
