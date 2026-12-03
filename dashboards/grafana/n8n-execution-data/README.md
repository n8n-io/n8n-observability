# n8n Execution Data & S3 Offload Dashboard

Where n8n stores execution data and how well the storage path performs: the active storage mode, writes per second by mode and result, bytes written, write and read latency, unreadable bundles and payload size.

## Screenshots

Captured on a lab cluster with generated webhook traffic from 11 workflows, with execution data stored in the database.

![n8n Execution Data & S3 Offload](n8n-execution-data-screenshot.png)

Hover the ⓘ icon on any card to see what it measures and what to check next:

![Card hint](n8n-execution-data-hint-screenshot.png)

## Prerequisites

Enable metrics in n8n on every main, worker and webhook-processor:

```
N8N_METRICS=true
N8N_METRICS_INCLUDE_EXECUTION_DATA_METRICS=true
```

See the [n8n Prometheus docs](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/enable-prometheus-metrics) and the [`N8N_METRICS_INCLUDE_*` reference](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/endpoints).
Verify at `http://your-n8n-host.com/metrics`.

One of the flags used here is not on that reference page yet: `N8N_METRICS_INCLUDE_EXECUTION_DATA_METRICS`. A docs update that adds it is open ([n8n-docs#5865](https://github.com/n8n-io/n8n-docs/pull/5865)). It exists in n8n 2.49, the version these dashboards were tested on.

`N8N_EXECUTION_DATA_STORAGE_MODE` accepts `database`, `filesystem`, `s3` or `azure`. The `s3` and `azure` modes need a license that includes them, otherwise n8n refuses to start. The storage-mode card shows the active mode as a short tag: `db`, `fs`, `s3` or `az`.

It reads only n8n's own metrics.

## Import into Grafana

1. **Dashboards → Import**
2. **Upload dashboard JSON file** → [`n8n-execution-data.json`](n8n-execution-data.json)
3. **Import**, then pick your Prometheus datasource in the **Datasource** picker at the top of the dashboard

## How to read it

Check the **Execution data storage mode** card first. Two values at once mean environments or components disagree. If it shows `s3`, any write rate with `mode="db"` is a silent fallback to the database.

**Read latency p95** is the number the UI waits on when you open an execution, so slow reads mean a slow execution view. **Unreadable bundles** counts data that could not be read back, so it must be 0.

## Panels

| Panel | Shows |
|-------|-------|
| Execution data storage mode | Active execution data storage mode, shown as a short tag: db, fs, s3 or az. Two values = environments/components disagree. |
| Writes per second by mode & result | Execution-data writes by storage mode and result. Any result="failure" = storage errors in the execution path. If the "Execution data storage mode" card shows s3, any mode="db" rate means a silent fallback to the database. |
| Write bytes per second by mode | Bytes of execution data written per second, by storage mode (database, filesystem, S3 or Azure). Shows where payload volume goes and how big it is. |
| Write latency p95 | Time to write an execution's data, p95. |
| Read latency p95 (the UI-facing path) | Time to read an execution's data back, p95. This is what the UI waits on when opening an execution. Slow here = slow execution view. |
| Unreadable bundles (1h) | Execution data bundles that could not be read back in the last hour: silent data loss. Must be 0. |
| Payload size p95 | A creeping p95 forecasts S3 cost and memory pressure: usually one workflow's payload grew. |

## Variables

- **Datasource**: the Prometheus datasource. Set it first: the other variables resolve from it.
- **Environment** and **Cluster**: optional. They filter on `environment` and `cluster` labels, for setups that scrape several deployments into one Prometheus. Add those labels to scraped series with target labels or scrape relabelling. Leave both on **All** if your series do not carry them: **All** also matches series without those labels.
- **n8n scrape job**: the Prometheus `job` of your n8n targets.

## Metrics

| Source | Metrics |
|--------|---------|
| n8n | `n8n_execution_data_read_duration_seconds_bucket`, `n8n_execution_data_storage_mode`, `n8n_execution_data_unreadable_bundles_total`, `n8n_execution_data_write_bytes_total`, `n8n_execution_data_write_duration_seconds_bucket`, `n8n_execution_data_write_size_bytes_bucket`, `n8n_execution_data_writes_total`, `n8n_nodejs_heap_size_used_bytes` |

Queries use the default `n8n_` prefix. Adjust them if you set `N8N_METRICS_PREFIX`.

## Easy things to get wrong

- **A creeping payload size p95 forecasts S3 cost and memory pressure.** Usually one workflow's payload grew.
- **Any `result="failure"` write is a storage error in the execution path.**

## Local development

The [`local-dev/`](../../../local-dev/) stack only scrapes n8n, and every panel in this dashboard uses n8n metrics.
