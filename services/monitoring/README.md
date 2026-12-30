# Prometheus + Grafana

Prometheus collects metrics; Grafana turns them into graphs and dashboards. This lab initially collects only Prometheus's own metrics. Your applications need instrumentation or an exporter before their metrics appear.

**Versions**: Prometheus 3.17.0 | Grafana 13.4.1

## Start

Set a local admin password in your shell before using any `make` command for this stack:

```bash
export GRAFANA_ADMIN_PASSWORD="$(openssl rand -hex 24)"
make up SERVICE=monitoring
```

To display the password for the initial login, run `printf '%s\n' "$GRAFANA_ADMIN_PASSWORD"` privately. Save it securely if you want to log in later. If you open a new shell, export the same variable again before using Compose or `make` for this stack. The password initializes Grafana only on its first start; changing the variable does not reset an existing account.

## Access and first exercise

- **Grafana**: http://localhost:3050 — user `admin`, password from your shell.
- **Prometheus**: http://localhost:3051

Open Grafana → **Explore**, select the preconfigured Prometheus data source, and run `up{job="prometheus"}`. A value of `1` means the scrape is working. Create a dashboard panel for `rate(prometheus_http_requests_total[5m])` and exercise the Prometheus web UI to see traffic.

To monitor an app, expose a Prometheus-compatible `/metrics` endpoint and add a scrape target to `prometheus.yaml`. The target must be reachable from the Prometheus container: separate service stacks have separate networks, and `localhost` inside Prometheus is not your host. Restart the stack after editing its configuration. Neither existing apps nor hardware sensors are monitored automatically.

## Data and safety

Both UIs bind to localhost. `make down SERVICE=monitoring` retains data; `make clean SERVICE=monitoring` permanently deletes the Grafana and Prometheus volumes.
