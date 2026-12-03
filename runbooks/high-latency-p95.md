# Runbook: HighLatencyP95

## What It Means
The 95th percentile request duration (`job:http_request_duration_seconds:p95_1m`) for `lab14-app` has exceeded **0.5 seconds** for at least `1m` (`severity: ticket`).

## Impact
Requests are still succeeding (`200 OK`), but user-facing response times are degraded and downstream clients may begin timing out.

## What to Check (in order)
1. **Check p95 latency in Grafana / Prometheus:**
   - Open **lab14 — RED** (`http://localhost:3000/d/lab14-red`), panels **Duration — p50 / p95** and **p95 by route**.
   - Run in Prometheus:
     ```promql
     histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="lab14-app"}[1m])))
     ```
2. **Verify using LogQL in Loki (two signals, one truth):**
   - Compare log-derived p95:
     ```logql
     quantile_over_time(0.95, {service="lab14-app"} | json | path="/api/orders" | unwrap duration_ms [1m]) by (path)
     ```
   - Find specific slow requests (> 500 ms):
     ```logql
     {service="lab14-app"} | json | duration_ms > 500 | line_format "{{.duration_ms}}ms {{.path}} {{.request_id}}"
     ```
3. **Inspect container CPU/memory and app logs:**
   ```bash
   docker stats --no-stream lab14-lab14-app-1
   docker compose logs --tail 20 lab14-app
   ```

## How to Fix
- If artificial latency (`SLOW_MS` / `/chaos`) was enabled, reset it:
  ```bash
  curl -s -X POST "http://localhost:8000/chaos?slow_ms=0"
  ```
- Otherwise check downstream database queries, thread pool saturation, or scale/restart `lab14-app`.

## Escalation
- **Primary:** Service Owner / Backend Team via ticket queue (`#backend-triage`) during business hours; escalate to `#backend-oncall` if latency continues rising toward client timeouts.
