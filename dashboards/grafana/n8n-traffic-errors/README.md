# n8n Traffic & Errors Dashboard

Traffic, errors and latency on one screen: ingest rate by role and status, executions per second, failure ratio, duration quantiles, the webhook latency tail, failures per workflow, the multi-main leader count and the time since last backend activity.

## Screenshots

Captured on a lab cluster with generated webhook traffic from 11 workflows. **Ingest rate by role & status** counts requests that reach n8n's instrumented API, webhook and form routes, and only on the processes that report this metric. In this lab the webhooks are served by a separate webhook processor that does not report it, so the card shows requests to the main process (the editor and the API) and not the webhook calls.

![n8n Traffic & Errors](n8n-traffic-errors-screenshot.png)

The same dashboard during a ten-minute failure incident. **Failed executions per second by workflow** shows which workflows drive the failure ratio:

![Failure incident](n8n-traffic-errors-incident-screenshot.png)

Hover the ⓘ icon on any card to see what it measures and what to check next:

![Card hint](n8n-traffic-errors-hint-screenshot.png)

## Prerequisites

Enable metrics in n8n on every main, worker and webhook-processor:

```
N8N_METRICS=true
N8N_METRICS_INCLUDE_MESSAGE_EVENT_BUS_METRICS=true
N8N_METRICS_INCLUDE_WEBHOOK_METRICS=true
N8N_METRICS_INCLUDE_WORKFLOW_NAME_LABEL=true
```

See the [n8n Prometheus docs](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/enable-prometheus-metrics) and the [`N8N_METRICS_INCLUDE_*` reference](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/endpoints).
Verify at `http://your-n8n-host.com/metrics`.

Two of the flags used here are not on that reference page yet: `N8N_METRICS_INCLUDE_WEBHOOK_METRICS`, `N8N_METRICS_INCLUDE_WORKFLOW_NAME_LABEL`. A docs update that adds them is open ([n8n-docs#5865](https://github.com/n8n-io/n8n-docs/pull/5865)), and `N8N_METRICS_INCLUDE_WEBHOOK_METRICS` is already described in [Visualize metrics with Grafana](https://docs.n8n.io/deploy/host-n8n/keep-n8n-running/visualize-metrics-with-grafana). Both exist in n8n 2.49, the version these dashboards were tested on.

**Ingest rate by role & status** and **Seconds since last backend activity** need API endpoint metrics:

```
N8N_METRICS_INCLUDE_API_ENDPOINTS=true
N8N_METRICS_INCLUDE_API_STATUS_CODE_LABEL=true
```

Without them those cards have no data; the legend says so when only the status-code label is missing.

It reads only n8n's own metrics.

## Import into Grafana

1. **Dashboards → Import**
2. **Upload dashboard JSON file** → [`n8n-traffic-errors.json`](n8n-traffic-errors.json)
3. **Import**, then pick your Prometheus datasource in the **Datasource** picker at the top of the dashboard

## How to read it

Read it top to bottom: is traffic arriving (**Ingest rate**, **Executions finished per second**), is it failing (**Execution failure ratio**, **Failed executions per second by workflow**), is it slow (**Execution duration quantiles**, **Webhook requests slower than 10s**) and is the cluster healthy (**Multi-main leader count**, **Seconds since last backend activity**).

## Panels

| Panel | Shows |
|-------|-------|
| Ingest rate by role & status | HTTP requests/s by component and status code. Needs N8N_METRICS_INCLUDE_API_ENDPOINTS=true (no data without it) and N8N_METRICS_INCLUDE_API_STATUS_CODE_LABEL=true (legend says so when only the status code is missing). |
| Executions finished per second by mode | Executions finishing per second, by mode. A drop to 0 means executions stopped finishing; check the queue and worker panels to tell stalled workers from stopped ingestion. |
| Execution failure ratio | Share of finished executions with status=failed. Find the culprit in Failed executions per second by workflow. |
| Execution duration quantiles | Execution duration p50, p95 and p99. |
| Webhook requests slower than 10s (histogram ceiling) | Counts requests past the hardcoded 10s top bucket. Any non-zero value means webhooks are slower than the histogram can measure. n8n's own webhook p95 cannot see these. |
| Webhook p95 (trustworthy only below ~1.5s) | Webhook request duration p95. The histogram caps at 10s, so only trust it well below that (~1.5s). For slower requests use the over-10s panel. |
| Failed executions per second by workflow | Failed executions per second, by workflow name. Use it to find which workflow drives the failure ratio. |
| Multi-main leader count (must be exactly 1) | Leader count per cluster; each value must be exactly 1. |
| Seconds since last backend activity | Per cluster. Needs N8N_METRICS_INCLUDE_API_ENDPOINTS=true. |

## Variables

- **Datasource**: the Prometheus datasource. Set it first: the other variables resolve from it.
- **Environment** and **Cluster**: optional. They filter on `environment` and `cluster` labels, for setups that scrape several deployments into one Prometheus. Add those labels to scraped series with target labels or scrape relabelling. Leave both on **All** if your series do not carry them: **All** also matches series without those labels.
- **n8n scrape job**: the Prometheus `job` of your n8n targets.

## Metrics

| Source | Metrics |
|--------|---------|
| n8n | `n8n_http_request_duration_seconds_count`, `n8n_instance_role_leader`, `n8n_last_activity`, `n8n_nodejs_heap_size_used_bytes`, `n8n_webhook_request_duration_seconds_bucket`, `n8n_webhook_request_duration_seconds_count`, `n8n_workflow_execution_duration_seconds_bucket`, `n8n_workflow_execution_duration_seconds_count`, `n8n_workflow_failed_total` |

Queries use the default `n8n_` prefix. Adjust them if you set `N8N_METRICS_PREFIX`.

## Easy things to get wrong

- **Webhook p95 is trustworthy only below about 1.5 s.** The histogram's top bucket is 10 s, so use **Webhook requests slower than 10s** for anything slower. That card matches `le=~"10(\.0)?"` because some exporters write the bucket as `10.0`.
- **The leader count must be exactly 1 per cluster.** Two leaders or none means the multi-main leader election is unhealthy.

The `by role` splits use a `component` label (`main`, `worker`, `webhook-processor`) on the n8n scrape targets. Add it by relabelling from the pod label `app.kubernetes.io/component`.

## Local development

The [`local-dev/`](../../../local-dev/) stack only scrapes n8n, and every panel in this dashboard uses n8n metrics, but the API-endpoint cards stay empty until the API endpoint flags are on.
