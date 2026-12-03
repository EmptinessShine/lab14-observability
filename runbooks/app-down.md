# Runbook: AppDown

## What It Means
Prometheus cannot scrape `lab14-app` (`up{job="lab14-app"} == 0`) or the target series is completely absent (`absent(up{job="lab14-app"})`) for at least `30s`. Alertmanager inhibits `HighErrorRate` and `HighLatencyP95` while `AppDown` is firing.

## Impact
Total service outage: `/api/orders`, `/healthz`, and `/metrics` are unreachable; all client requests fail.

## What to Check (in order)
1. **Check Prometheus Target Health:**
   - Open `http://localhost:9090/targets` and inspect the `lab14-app` endpoint error message (e.g., `connection refused`, `context deadline exceeded`).
   - Query `up{job="lab14-app"}` in Prometheus.
2. **Check container status in Docker Compose:**
   ```bash
   docker compose ps
   ```
3. **Inspect container logs & exit code:**
   ```bash
   docker compose logs --tail 50 lab14-app
   docker inspect lab14-lab14-app-1 --format '{{.State.Status}} exit={{.State.ExitCode}}'
   ```
4. **Check Loki for last logs before crash (if container exited):**
   ```logql
   {service="lab14-app"}
   ```

## How to Fix
- Start or recreate the stopped/crashed container:
  ```bash
  docker compose start lab14-app
  # or recreate if configuration changed:
  docker compose up -d lab14-app
  ```
- Verify recovery:
  ```bash
  curl -s http://localhost:8000/healthz
  ```

## Escalation
- **Immediate:** On-call SRE / Platform Engineer (`#sre-oncall`, PagerDuty `severity=page`) if the container fails to stay up or enters a crash loop.
