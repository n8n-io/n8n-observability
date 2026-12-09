# n8n Baseline Dashboard

The few cards to look at first: throughput, failure ratio, p95 duration, the over-10-second webhook tail, queue backlog, database pool, event-loop lag, heap and pod restarts.

It is the entry point of the monitoring pack. When a card looks wrong, the card's hint points at the dashboard that explains it.

## Screenshots

Captured on a lab cluster with generated webhook traffic from 11 workflows and a short failure incident.

![n8n Baseline](n8n-baseline-screenshot.png)

Hover the ⓘ icon on any card to see what it measures and what to check next:

![Card hint](n8n-baseline-hint-screenshot.png)

## Prerequisites

Enable metrics in n8n on every main, worker and webhook-processor:

```
N8N_METRICS=true
N8N_METRICS_INCLUDE_WEBHOOK_METRICS=true
N8N_METRICS_INCLUDE_DB_POOL_METRICS=true
N8N_METRICS_INCLUDE_QUEUE_METRICS=true
```

See the [n8n Prometheus docs](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/enable-prometheus-metrics) and the [`N8N_METRICS_INCLUDE_*` reference](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/endpoints).
Verify at `http://your-n8n-host.com/metrics`.

Two of the flags used here are not on that reference page yet: `N8N_METRICS_INCLUDE_DB_POOL_METRICS`, `N8N_METRICS_INCLUDE_WEBHOOK_METRICS`. A docs update that adds them is open ([n8n-docs#5865](https://github.com/n8n-io/n8n-docs/pull/5865)), and `N8N_METRICS_INCLUDE_WEBHOOK_METRICS` is already described in [Visualize metrics with Grafana](https://docs.n8n.io/deploy/host-n8n/keep-n8n-running/visualize-metrics-with-grafana). Both exist in n8n 2.49, the version these dashboards were tested on.

Two cards need more than n8n: **Queue backlog** reads Redis, and **Pod restarts** reads kube-state-metrics. For Queue backlog, start redis_exporter with `--check-single-keys=bull:jobs:wait,bull:jobs:active`, because it only emits `redis_key_size` then. Do not use a `bull:jobs:*` pattern with `--check-keys`: it also matches the key of every single job.

Besides n8n, this dashboard reads:

- **kube-state-metrics**: pod and restart state
- **redis_exporter**: Bull queue keys and Redis stats

## Import into Grafana

1. **Dashboards → Import**
2. **Upload dashboard JSON file** → [`n8n-baseline.json`](n8n-baseline.json)
3. **Import**, then pick your Prometheus datasource in the **Datasource** picker at the top of the dashboard

## How to read it

Look at the first row. Throughput should follow your traffic and the failure ratio should stay near 0. Webhook requests slower than 10 s should stay near 0: n8n's webhook histogram stops at a 10 s bucket, so its own p95 cannot show anything worse.

Then check the saturation cards (DB pool, event-loop lag, heap). They move before latency does.

## Panels

| Panel | Shows |
|-------|-------|
| Executions finished per second by mode | Workflow executions finishing per second, split by mode (webhook, trigger, manual, ...). Read it as throughput: a drop to 0 means executions stopped finishing; check the queue and worker side to tell stalled workers from stopped ingestion. |
| Execution failure ratio | Share of finished executions with status=failed. Find the culprit in Failed executions per second by workflow. |
| Execution duration p95 | Time from execution start to finish, 95th percentile. |
| Webhook requests slower than 10s (histogram ceiling) | The webhook histogram tops out at a hardcoded 10s bucket; its own p95 cannot report worse. This counts requests past the ceiling. Should stay near 0. |
| Active workflows | Workflows currently active (triggers and webhooks registered). |
| Queue backlog | Jobs waiting for and being run by workers. Waiting that keeps growing means ingestion is outrunning workers; see Queue & Workers. |
| DB pool utilisation | Active DB connections / pool max, per component (main, worker, webhook-processor). Sustained near 100% means callers will start queueing; check pool pending. |
| DB pool requests pending | Callers already queued for a connection. Should be 0. |
| Event-loop lag p99 | Node.js event-loop lag p99 per component. Sustained high lag means the process is CPU-bound or blocked and webhooks and UI will feel slow. |
| Heap used | Used V8 heap bytes, not the headroom left. n8n sets no heap ceiling and Node sizes the default from available memory, so compare it with the pod's memory limit or your own `NODE_OPTIONS=--max-old-space-size=4096` (the value is in MiB; 4096 is an example). |
| Pod restarts (1h) | Container restarts per n8n pod in the last hour. Cross-check OOMKilled containers and Event-loop lag. |

## Variables

- **Datasource**: the Prometheus datasource. Set it first: the other variables resolve from it.
- **Environment** and **Cluster**: optional. They filter on `environment` and `cluster` labels, for setups that scrape several deployments into one Prometheus. Add those labels to scraped series with target labels or scrape relabelling. Leave both on **All** if your series do not carry them: **All** also matches series without those labels.
- **n8n scrape job**: the Prometheus `job` of your n8n targets.
- **Namespace**: the Kubernetes namespace. It is found in `kube_pod_info` from pod names that contain `n8n` and have `-main-`, `-worker-` or `-webhook-processor-` after it. This covers the official Helm chart whatever the release name is (`n8n-main-…`, `prod-n8n-main-…`, `n8n-prod-main-…`). Differently named pods leave it empty.

## Metrics

| Source | Metrics |
|--------|---------|
| n8n | `n8n_active_workflow_count`, `n8n_db_pool_connections_active`, `n8n_db_pool_connections_max`, `n8n_db_pool_requests_pending`, `n8n_nodejs_eventloop_lag_p99_seconds`, `n8n_nodejs_heap_size_used_bytes`, `n8n_scaling_mode_queue_jobs_active`, `n8n_scaling_mode_queue_jobs_waiting`, `n8n_webhook_request_duration_seconds_bucket`, `n8n_webhook_request_duration_seconds_count`, `n8n_workflow_execution_duration_seconds_bucket`, `n8n_workflow_execution_duration_seconds_count` |
| kube-state-metrics | `kube_pod_container_status_restarts_total`, `kube_pod_info` |
| redis_exporter | `redis_key_size` |

Queries use the default `n8n_` prefix. Adjust them if you set `N8N_METRICS_PREFIX`.

## Easy things to get wrong

- **Queue backlog can be empty when the queue is idle.** It reads `redis_key_size` for `bull:jobs:wait` and `bull:jobs:active` first and falls back to `n8n_scaling_mode_queue_jobs_*`, which n8n does not report in multi-main mode. Bull deletes a Redis list when it is empty, so on an idle multi-main queue neither source has data and the card shows "No queue data (queue empty, or no redis_exporter)". The **Bull queue depth** card on the [Queue & Workers](../n8n-queue/) dashboard shows 0 in that case, as long as Redis is up.
- **Heap shows used V8 heap bytes**, not the headroom left. n8n sets no heap ceiling and Node sizes the default from available memory, so compare it with the pod's memory limit or your own `NODE_OPTIONS=--max-old-space-size=4096` (the value is in MiB; 4096 is an example).
- **Rates use a `[5m]` window** because exporters such as redis_exporter and kube-state-metrics are often scraped only every 60 s.

The `by role` splits use a `component` label (`main`, `worker`, `webhook-processor`) on the n8n scrape targets. Add it by relabelling from the pod label `app.kubernetes.io/component`.

## Local development

The [`local-dev/`](../../../local-dev/) stack only scrapes n8n. Panels that read Kubernetes, Postgres or Redis stay empty there; n8n metrics, including the Node.js heap and event-loop panels, still work when metrics are enabled.
