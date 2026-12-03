# Runbook: HighErrorRate

## What It Means
More than **2%** of HTTP requests to `lab14-app` are returning `5xx` status codes over the last 1 minute (with request rate > 0.5 req/s), evaluated by `job:http_errors:ratio_rate1m > 0.02 and job:http_requests:rate1m > 0.5` for `1m`.

## Impact
Users calling `/api/orders` receive `503 Service Unavailable` (`database timeout`) instead of completing orders.

## What to Check (in order)
1. **Verify the error ratio in Prometheus / Grafana:**
   - Open Grafana dashboard **lab14 — RED** (`http://localhost:3000/d/lab14-red`), panel **Errors — 5xx ratio**.
   - Or run in Prometheus (`http://localhost:9090/query`):
     ```promql
     sum(rate(http_requests_total{job="lab14-app", status=~"5.."}[1m]))
     / sum(rate(http_requests_total{job="lab14-app"}[1m]))
     ```
2. **Inspect error logs in Loki (Grafana Explore):**
   - Count errors by status:
     ```logql
     sum by (status) (count_over_time({service="lab14-app"} | json [5m]))
     ```
   - View 5xx log lines and grab a failing `request_id`:
     ```logql
     {service="lab14-app"} | json | status >= 500
     ```
   - Trace the full request story by `request_id`:
     ```logql
     {service="lab14-app"} |= "<request_id>"
     ```
3. **Check container health and recent config/chaos state:**
   ```bash
   docker compose ps
   docker compose logs --tail 30 lab14-app
   ```

## How to Fix
- If fault injection (`ERROR_RATE` / `/chaos`) was enabled during testing, reset it:
  ```bash
  curl -s -X POST "http://localhost:8000/chaos?error_rate=0"
  ```
- If caused by a bad release or database connectivity issue, roll back the recent deployment or restart the dependent service (`docker compose restart lab14-app`).

## Escalation
- **Primary:** On-call Backend Engineer (`#backend-oncall`) if `5xx` ratio remains > 2% for more than 5 minutes after rollback.
- **Secondary:** Database / Platform team if logs show persistent `database timeout` errors.
