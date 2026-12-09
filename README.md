# n8n observability

Public collection of dashboards and tools to stay in the loop about how your n8n instances are doing.

Currently covers Prometheus + Grafana, with more observability tools planned (e.g. OpenTelemetry).

## Dashboards

| Dashboard | Description | Screenshot |
|-----------|-------------|------------|
| [n8n Webhook Executions](dashboards/grafana/n8n-webhook-executions/) | Execution counts, success/failure rates, and latency for webhook workflows | ![n8n Webhook Executions](dashboards/grafana/n8n-webhook-executions/n8n-webhook-executions-screenshot.png) |
| [n8n Form Executions](dashboards/grafana/n8n-form-executions/) | Execution counts and success/failure rates for form workflows | ![n8n Form Executions](dashboards/grafana/n8n-form-executions/n8n-form-executions-screenshot.png) |
| [n8n Durable Scheduler](dashboards/grafana/n8n-scheduler/) | Queue depth, scheduling lag, dispatch throughput, retries, dead-letters, and owner reconciliation, with a per-main breakdown | ![n8n Durable Scheduler](dashboards/grafana/n8n-scheduler/n8n-scheduler-screenshot.png) |
| [n8n Poll Triggers](dashboards/grafana/n8n-poll-triggers/) | Poll tick throughput, duration, error kinds, overlap and duplicate-risk signals, and cursor commit health, with a per-node-type breakdown | ![n8n Poll Triggers](dashboards/grafana/n8n-poll-triggers/n8n-poll-triggers-screenshot.png) |
| [n8n System Tasks](dashboards/grafana/n8n-system-tasks/) | Late, unscheduled and failing tasks at a glance, with one row per task for n8n's own background tasks | ![n8n System Tasks](dashboards/grafana/n8n-system-tasks/n8n-system-tasks-screenshot.png) |
| [n8n Database & Pooling](dashboards/grafana/n8n-database/) | Postgres transactions, connections, pool saturation, PgBouncer waits, cache hit ratio, deadlocks and dead tuples | ![n8n Database & Pooling](dashboards/grafana/n8n-database/n8n-database-screenshot.png) |
| [n8n Execution Data & S3 Offload](dashboards/grafana/n8n-execution-data/) | Execution data storage mode, write and read latency, payload size, write failures and unreadable bundles | ![n8n Execution Data & S3 Offload](dashboards/grafana/n8n-execution-data/n8n-execution-data-screenshot.png) |
| [n8n Queue & Workers](dashboards/grafana/n8n-queue/) | Bull queue depth by state, failed jobs, completions, worker replicas and restarts, and Redis throughput | ![n8n Queue & Workers](dashboards/grafana/n8n-queue/n8n-queue-screenshot.png) |
| [n8n Pod & Node Saturation](dashboards/grafana/n8n-saturation/) | Event-loop lag, heap, CPU and throttling, memory, OOM kills, restarts, autoscaler replicas and node CPU | ![n8n Pod & Node Saturation](dashboards/grafana/n8n-saturation/n8n-saturation-screenshot.png) |
| [n8n Baseline](dashboards/grafana/n8n-baseline/) | The first cards to check: throughput, failure ratio, p95 duration, queue backlog, DB pool, event-loop lag, heap and restarts | ![n8n Baseline](dashboards/grafana/n8n-baseline/n8n-baseline-screenshot.png) |
| [n8n Workflows](dashboards/grafana/n8n-workflows/) | Success rate and p95 duration per workflow, executions-per-day projection, active workflows and cache hit ratio | ![n8n Workflows](dashboards/grafana/n8n-workflows/n8n-workflows-screenshot.png) |
| [n8n Traffic & Errors](dashboards/grafana/n8n-traffic-errors/) | Ingest rate, executions, failure ratio, duration quantiles, webhook latency tail, failures per workflow and the multi-main leader count | ![n8n Traffic & Errors](dashboards/grafana/n8n-traffic-errors/n8n-traffic-errors-screenshot.png) |
| [n8n Governance & Quota](dashboards/grafana/n8n-governance/) | Lifetime executions against a quota, observed volume by mode, top workflows, and stale and zombie workflows | ![n8n Governance & Quota](dashboards/grafana/n8n-governance/n8n-governance-screenshot.png) |
| [n8n Audit Events](dashboards/grafana/n8n-audit-events/) | Who did what, from n8n's audit log stream in Loki: logins, workflow and credential changes, MCP calls and a raw event tail | ![n8n Audit Events](dashboards/grafana/n8n-audit-events/n8n-audit-events-screenshot.png) |

Each dashboard folder contains the Grafana JSON file and a README with import instructions and the required n8n environment variables.

## Local development

The [`local-dev/`](local-dev/) directory contains a Docker Compose stack that spins up Prometheus and Grafana locally, with the dashboards above auto-loaded and live-reloaded. The Audit Events dashboard reads Loki, which this stack does not include, so it loads but stays empty.

### Prerequisites

Enable metrics in n8n:

```
N8N_METRICS=true
```

See our [Prometheus docs page](https://docs.n8n.io/hosting/configuration/configuration-examples/prometheus/) for more info. Verify by visiting `http://your-n8n-host.com/metrics`.

### Start the stack

```bash
cd local-dev
docker compose up -d
```

| Service    | URL                   | Credentials   |
|------------|-----------------------|---------------|
| Grafana    | http://localhost:3000 | admin / admin |
| Prometheus | http://localhost:9090 | —             |

Open `http://localhost:9090/targets` to verify the `n8n` target shows **UP**.

### Slack alerts (optional)

A bundled alert fires a Slack notification when a workflow produces more than 5 failed webhook executions in 30 seconds.

```bash
export GRAFANA_SLACK_TOKEN=xoxb-...   # Slack bot token with chat:write scope
export GRAFANA_SLACK_CHANNEL=C0123ABC  # channel ID to post to
docker compose up -d
```

If either variable is unset, Slack provisioning is skipped and Grafana boots without it.

### Stop

```bash
docker compose down
```

Data is persisted in named Docker volumes (`n8n_prometheus_data`, `n8n_grafana_data`). To wipe it:

```bash
docker compose down -v
```

## License

This project is licensed under the [MIT License](LICENSE.md).
