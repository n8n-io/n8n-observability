# n8n Workflows Dashboard

Which workflows succeed, which are slow, and how much work the instance does per day: success rate per workflow, the ten slowest workflows by p95, an executions-per-day projection, active workflows and the cache hit ratio.

## Screenshots

Captured on a lab cluster with generated webhook traffic from 11 workflows.

![n8n Workflows](n8n-workflows-screenshot.png)

During a ten-minute incident, two workflows (invoice intake and claims intake) fail often. Their success rate drops while the others stay close to 100%:

![Failure incident](n8n-workflows-incident-screenshot.png)

Hover the ⓘ icon on any card to see what it measures and what to check next:

![Card hint](n8n-workflows-hint-screenshot.png)

## Prerequisites

Enable metrics in n8n on every main, worker and webhook-processor:

```
N8N_METRICS=true
N8N_METRICS_INCLUDE_MESSAGE_EVENT_BUS_METRICS=true
N8N_METRICS_INCLUDE_CACHE_METRICS=true
N8N_METRICS_INCLUDE_WORKFLOW_INFO=true
N8N_METRICS_INCLUDE_WORKFLOW_ID_LABEL=true
N8N_METRICS_INCLUDE_WORKFLOW_NAME_LABEL=true
```

See the [n8n Prometheus docs](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/enable-prometheus-metrics) and the [`N8N_METRICS_INCLUDE_*` reference](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/endpoints).
Verify at `http://your-n8n-host.com/metrics`.

Two of the flags used here are not on that reference page yet: `N8N_METRICS_INCLUDE_WORKFLOW_INFO`, `N8N_METRICS_INCLUDE_WORKFLOW_NAME_LABEL`. A docs update that adds them is open ([n8n-docs#5865](https://github.com/n8n-io/n8n-docs/pull/5865)), and `N8N_METRICS_INCLUDE_WORKFLOW_INFO` is already described in [Visualize metrics with Grafana](https://docs.n8n.io/deploy/host-n8n/keep-n8n-running/visualize-metrics-with-grafana). Both exist in n8n 2.49, the version these dashboards were tested on.

The per-workflow cards need the workflow labels (`N8N_METRICS_INCLUDE_WORKFLOW_ID_LABEL` and `N8N_METRICS_INCLUDE_WORKFLOW_NAME_LABEL`) and `N8N_METRICS_INCLUDE_WORKFLOW_INFO`, so a name can be shown next to each ID. The cache card needs `N8N_METRICS_INCLUDE_CACHE_METRICS`.

It reads only n8n's own metrics.

## Import into Grafana

1. **Dashboards → Import**
2. **Upload dashboard JSON file** → [`n8n-workflows.json`](n8n-workflows.json)
3. **Import**, then pick your Prometheus datasource in the **Datasource** picker at the top of the dashboard

## How to read it

Start with **Slowest workflows p95** when you ask which workflow to optimise first. **Success rate by workflow** draws only workflows that started in the last 5 minutes, and keeps same-named workflows apart by ID.

**Executions/day projection** is the 5-minute completion rate, averaged over the dashboard range, times 86,400. It is an estimate for sizing, not a count.

## Panels

| Panel | Shows |
|-------|-------|
| Success rate by workflow | Per workflow ID (same-named workflows stay separate). Only workflows that started in the 5m window are drawn; a workflow with no success in the 5m window plots at 0%. |
| Slowest workflows p95 | Top 10 workflows by p95 execution time. Start here when asking which workflow to optimise first. |
| Executions/day projection | 5-minute completion rate, averaged over the dashboard range, × 86400. |
| Active production workflows | Active production workflows (registered triggers and webhooks). Correlate a sudden drop with deploys and workflow changes to find the cause. |
| Cache hit ratio | Share of n8n cache lookups that hit. Compare with the [Database & Pooling](../n8n-database/) dashboard. |

## Variables

- **Datasource**: the Prometheus datasource. Set it first: the other variables resolve from it.
- **Environment** and **Cluster**: optional. They filter on `environment` and `cluster` labels, for setups that scrape several deployments into one Prometheus. Add those labels to scraped series with target labels or scrape relabelling. Leave both on **All** if your series do not carry them: **All** also matches series without those labels.
- **n8n scrape job**: the Prometheus `job` of your n8n targets.

## Metrics

| Source | Metrics |
|--------|---------|
| n8n | `n8n_active_workflow_count`, `n8n_cache_hits_total`, `n8n_cache_misses_total`, `n8n_nodejs_heap_size_used_bytes`, `n8n_workflow_execution_duration_seconds_bucket`, `n8n_workflow_execution_duration_seconds_count`, `n8n_workflow_info`, `n8n_workflow_started_total`, `n8n_workflow_success_total` |

Queries use the default `n8n_` prefix. Adjust them if you set `N8N_METRICS_PREFIX`.

## Easy things to get wrong

- **Legends show the workflow name next to the environment and cluster**, so the same workflow on two deployments appears as two series.
- **The success rate compares finished and started executions in the same 5m window.** A long-running execution that starts in one window and finishes in the next can move it a little in either direction, and the panel caps it at 100%.
- **A sudden drop in Active production workflows** cannot tell a trigger failure from a deactivation. Correlate it with deploys and workflow changes.

## Local development

The [`local-dev/`](../../../local-dev/) stack only scrapes n8n, and every panel in this dashboard uses n8n metrics.
