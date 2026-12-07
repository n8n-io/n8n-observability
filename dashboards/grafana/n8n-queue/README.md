# n8n Queue & Workers Dashboard

Queue mode at a glance: Bull queue depth by state, failed jobs, completions per second, worker replicas and restarts, and Redis command throughput.

## Screenshots

Captured on a lab cluster with generated webhook traffic from 11 workflows.

![n8n Queue & Workers](n8n-queue-screenshot.png)

Hover the ⓘ icon on any card to see what it measures and what to check next:

![Card hint](n8n-queue-hint-screenshot.png)

## Prerequisites

Enable metrics in n8n on every main, worker and webhook-processor:

```
N8N_METRICS=true
```

See the [n8n Prometheus docs](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/enable-prometheus-metrics) and the [`N8N_METRICS_INCLUDE_*` reference](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/endpoints).
Verify at `http://your-n8n-host.com/metrics`.

Queue depth is read from Redis, not from n8n, so it also works on multi-main setups where n8n does not report its own queue metrics.

Besides n8n, this dashboard reads:

- **kube-state-metrics**: pod, deployment and restart state
- **redis_exporter**: Bull queue keys and Redis stats. The per-key cards need `redis_key_size`, which the exporter only emits when it is started with `--check-single-keys` with the queue state keys (for example `--check-single-keys=bull:jobs:wait,bull:jobs:active,bull:jobs:delayed,bull:jobs:failed,bull:jobs:completed,bull:jobs:paused`). Do not use a `bull:jobs:*` pattern with `--check-keys`: it also matches the key of every single job and can overload Redis on a large queue. Without it the queue cards show 0, which looks the same as an empty queue. The queries use n8n's default queue prefix and name, so the keys are `bull:jobs:*`. If you set `QUEUE_BULL_PREFIX`, replace `bull` in the Redis queries. If you set `QUEUE_BULL_REDIS_DB=N`, prefix each key with `dbN=` (for example `dbN=bull:jobs:wait`), because keys without it are read from database 0.

## Import into Grafana

1. **Dashboards → Import**
2. **Upload dashboard JSON file** → [`n8n-queue.json`](n8n-queue.json)
3. **Import**, then pick your Prometheus datasource in the **Datasource** picker at the top of the dashboard

## How to read it

**Bull queue depth** growing steadily for two minutes means ingestion outruns completion. **Bull queue depth by key** shows which state the backlog is in (wait, active, delayed, failed). Compare **Completions per second** with the ingest rate on the [Traffic & Errors](../n8n-traffic-errors/) dashboard.

**Bull failed jobs** that is non-zero and climbing signals execution failures; inspect the failure reason before attributing them to lock stealing. A worker restart during an incident window changes the diagnosis, so check **Worker restarts**.

## Panels

| Panel | Shows |
|-------|-------|
| Bull queue depth (wait+active+delayed) | Monotonic growth for 2 minutes = ingestion outrunning completion. Intervene. |
| Bull queue depth by key | Redis key length (list length or set size) for each Bull queue key (wait, active, delayed, failed, ...). Shows which state the backlog is in. |
| Bull failed jobs | Non-zero and climbing means jobs are failing. Check the failure reason before attributing them to lock stealing. |
| Completions per second | Executions completed per second. Compare with the ingest rate on Traffic & Errors. |
| Worker replicas | Available replicas of the deployments whose name contains `n8n` followed by `-worker`. Compare with the autoscaler's desired count on Saturation. |
| Worker restarts (10m) | Any restart during an incident window changes the diagnosis. |
| Redis commands per second | Baseline for engine CPU: CPU up while this is flat = connection churn or big payloads, not workload. |

## Variables

- **Datasource**: the Prometheus datasource. Set it first: the other variables resolve from it.
- **Environment** and **Cluster**: optional. They filter on `environment` and `cluster` labels, for setups that scrape several deployments into one Prometheus. Add those labels to scraped series with target labels or scrape relabelling. Leave both on **All** if your series do not carry them: **All** also matches series without those labels.
- **n8n scrape job**: the Prometheus `job` of your n8n targets.
- **Namespace**: the Kubernetes namespace. It is found in `kube_pod_info` from pod names that contain `n8n` and have `-main-`, `-worker-` or `-webhook-processor-` after it. This covers the official Helm chart whatever the release name is (`n8n-main-…`, `prod-n8n-main-…`, `n8n-prod-main-…`). Differently named pods leave it empty.

## Metrics

| Source | Metrics |
|--------|---------|
| n8n | `n8n_nodejs_heap_size_used_bytes`, `n8n_workflow_execution_duration_seconds_count` |
| kube-state-metrics | `kube_deployment_status_replicas_available`, `kube_pod_container_status_restarts_total`, `kube_pod_info` |
| redis_exporter | `redis_commands_processed_total`, `redis_key_size`, `redis_up` |

Queries use the default `n8n_` prefix. Adjust them if you set `N8N_METRICS_PREFIX`.

## Easy things to get wrong

- **Bull queue depth shows 0 when the queue is idle**, as long as Redis is up. Bull deletes an empty list, and the card falls back to a zero for each healthy Redis.
- **Worker replicas** need kube-state-metrics. Compare it with the autoscaler's desired count on the [Saturation](../n8n-saturation/) dashboard.

## Local development

The [`local-dev/`](../../../local-dev/) stack only scrapes n8n. Panels that read Kubernetes or Redis metrics stay empty there; they need the exporters listed above.
