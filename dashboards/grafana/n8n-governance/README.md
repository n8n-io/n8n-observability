# n8n Governance & Quota Dashboard

Who is using the instance and what is unattended. Lifetime execution statistics against an editable quota, observed volume by mode, the top workflows by executions and by failures, stale active workflows and zombie workflows.

It reads only n8n's own metrics. It runs no SQL against n8n's tables.

## Screenshots

Captured on a lab cluster with generated webhook traffic from 11 workflows, with the time range set to cover the traffic. The hourly bars need a range of an hour or more.

![n8n Governance & Quota](n8n-governance-screenshot.png)

Hover the ⓘ icon on any card to see what it measures and what to check next:

![Card hint](n8n-governance-hint-screenshot.png)

## Prerequisites

Enable metrics in n8n on every main, worker and webhook-processor:

```
N8N_METRICS=true
N8N_METRICS_INCLUDE_WORKFLOW_STATISTICS=true
N8N_METRICS_INCLUDE_WORKFLOW_INFO=true
N8N_METRICS_INCLUDE_MESSAGE_EVENT_BUS_METRICS=true
N8N_METRICS_INCLUDE_WORKFLOW_ID_LABEL=true
N8N_METRICS_INCLUDE_WORKFLOW_NAME_LABEL=true
```

See the [n8n Prometheus docs](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/enable-prometheus-metrics) and the [`N8N_METRICS_INCLUDE_*` reference](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/endpoints).
Verify at `http://your-n8n-host.com/metrics`.

Three of the flags used here are not on that reference page yet: `N8N_METRICS_INCLUDE_WORKFLOW_STATISTICS`, `N8N_METRICS_INCLUDE_WORKFLOW_INFO`, `N8N_METRICS_INCLUDE_WORKFLOW_NAME_LABEL`. A docs update that adds them is open ([n8n-docs#5865](https://github.com/n8n-io/n8n-docs/pull/5865)), and `N8N_METRICS_INCLUDE_WORKFLOW_INFO` is already described in [Visualize metrics with Grafana](https://docs.n8n.io/deploy/host-n8n/keep-n8n-running/visualize-metrics-with-grafana). They exist in n8n 2.49, the version these dashboards were tested on.

`N8N_METRICS_WORKFLOW_STATISTICS_INTERVAL` sets how often the lifetime statistics refresh. The default is 300 seconds.

## Import into Grafana

1. **Dashboards → Import**
2. **Upload dashboard JSON file** → [`n8n-governance.json`](n8n-governance.json)
3. **Import**, then pick your Prometheus datasource in the **Datasource** picker at the top of the dashboard

## How to read it

Row 1 uses the licence-reporting query, but it is not current-period usage or an invoice figure: the lifetime statistics gauges (`n8n_production_root_executions` against **Execution quota**). They come from n8n's `workflow_statistics` table through the same query as licence reporting, survive pod restarts and follow n8n's root-execution rule: production, root executions only (no sub-workflows, no manual runs, no error-workflow runs). Every pod reports the same value, so the queries use `max()`, never `sum()`. They are lifetime counts, so on an instance older than one contract period they overstate usage.

Row 2 is observed volume from the execution-duration histogram, split by mode and labelled as an estimate. The tables below show the top workflows, the stale active workflows and the zombie workflows.

## Panels

| Panel | Shows |
|-------|-------|
| Production root executions (lifetime) | n8n_production_root_executions: the number n8n's own licence reporting uses. |
| Lifetime root executions vs quota | Production root executions as a share of $quota (editable textbox). |
| Completed executions (lifetime) | Three statistics totals side by side. |
| Workflows: total / active | `n8n_workflows` (all, including inactive) next to `n8n_active_workflow_count`. |
| Hourly finished executions by mode (observed) | From the execution-duration histogram: every finished execution, split by n8n mode, one bar per hour. |
| Finished executions in range (observed) | Same histogram over the dashboard range, split success / failed. |
| Top 10 workflows by executions (range) | n8n_workflow_started_total by workflow over the range, with success ratio. |
| Top 10 workflows by failures (range) | n8n_workflow_failed_total by workflow over the range, with failure ratio. |
| Stale active workflows (no success in $stale_window) | Active workflows (n8n_active_workflow_info, leader main) with no observed n8n_workflow_success_total event in $stale_window, and how often they failed in that window. |
| Zombie workflows (running, not edited in $zombie_window) | Active workflows that executed in $stale_window but had no observed n8n.audit.workflow.updated event in $zombie_window (event-bus counter n8n_audit_workflow_updated_total). |
| Instance totals | Lifetime counts from n8n's licence metrics. |

## Variables

- **Datasource**: the Prometheus datasource.
- **Environment** and **Cluster**: optional. Leave both on **All** if your series do not carry these labels.
- **n8n scrape job**: the Prometheus `job` of your n8n targets.
- **Execution quota**: a textbox. The lifetime gauge is shown as a share of it. Set it to your contract figure.
- **Stale window** (default `7d`): a workflow with no observed success in this window counts as stale.
- **Zombie window** (default `30d`): an active workflow that ran but was not edited in this window counts as a zombie.

## Metrics

| Source | Metrics |
|--------|---------|
| n8n | `n8n_active_workflow_count`, `n8n_active_workflow_info`, `n8n_audit_workflow_updated_total`, `n8n_credentials`, `n8n_enabled_users`, `n8n_manual_executions`, `n8n_nodejs_heap_size_used_bytes`, `n8n_production_executions`, `n8n_production_root_executions`, `n8n_users`, `n8n_workflow_execution_duration_seconds_count`, `n8n_workflow_failed_total`, `n8n_workflow_started_total`, `n8n_workflow_success_total`, `n8n_workflows` |

Queries use the default `n8n_` prefix. Adjust them if you set `N8N_METRICS_PREFIX`.

## Easy things to get wrong

1. **The lifetime gauges are the only numbers that use the licence-reporting query.** That does not make them current-period usage or an invoice figure. The runtime counters (histogram, event bus) count what Prometheus observed. They are operational estimates, not billing figures. A figure for a contract period needs a stored baseline outside Grafana.
2. **n8n's event-bus counters are created on the first event and never start at zero**, so `increase()` alone misses every event before Prometheus first saw the series. Every in-range panel therefore uses `increase()` for series that existed at the start of the range, plus the current value of series born inside it.
3. **The stale and zombie windows must not exceed Prometheus retention.** The defaults need at least 30 days of retention. With 15 days of retention, for example, a 30-day zombie window over-reports. On an instance younger than the window, every running workflow shows as a zombie.
4. **Success and failure ratios are capped at 100%.** A run that starts before the window and ends inside it can otherwise push a ratio above 100%.
5. **The stale and zombie tables join on environment, cluster and workflow ID**, so a multi-select cannot match one instance's events onto another instance's workflow.

## Local development

The [`local-dev/`](../../../local-dev/) stack only scrapes n8n, and every panel in this dashboard uses n8n metrics.
