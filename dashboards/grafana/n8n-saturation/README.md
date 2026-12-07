# n8n Pod & Node Saturation Dashboard

Whether pods and nodes are running out of headroom: event-loop lag, heap, pod CPU, CPU throttling, memory, OOM kills, restarts, replicas against the autoscaler's desired count, node CPU and pod age.

## Screenshots

Captured on a lab cluster with generated webhook traffic from 11 workflows.

![n8n Pod & Node Saturation](n8n-saturation-screenshot.png)

Hover the ⓘ icon on any card to see what it measures and what to check next:

![Card hint](n8n-saturation-hint-screenshot.png)

## Prerequisites

Enable metrics in n8n on every main, worker and webhook-processor:

```
N8N_METRICS=true
```

See the [n8n Prometheus docs](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/enable-prometheus-metrics) and the [`N8N_METRICS_INCLUDE_*` reference](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/endpoints).
Verify at `http://your-n8n-host.com/metrics`.


Nothing beyond `N8N_METRICS=true` is needed for the n8n cards.

Besides n8n, this dashboard reads:

- **kube-state-metrics**: pod, deployment and restart state
- **cAdvisor** (kubelet): container CPU and memory
- **node-exporter**: node CPU (or kubelet `node_cpu_usage_seconds_total`)

## Import into Grafana

1. **Dashboards → Import**
2. **Upload dashboard JSON file** → [`n8n-saturation.json`](n8n-saturation.json)
3. **Import**, then pick your Prometheus datasource in the **Datasource** picker at the top of the dashboard

## How to read it

Event-loop lag moves before latency does, so start there. Then separate "the pod hit its limit" from "the node is full": **Pod CPU**, **CPU throttling ratio** and **Pod memory working set** show the pod, **Node CPU** shows the node. They call for opposite fixes.

**Replicas: available vs autoscaler desired** with desired above available for minutes means scaling is blocked (capacity, quotas or pending pods), or the new pods are not ready yet (a rollout or failing readiness checks). **OOMKilled containers** should show nothing.

## Panels

| Panel | Shows |
|-------|-------|
| Event-loop lag p99 by role | Moves before latency does. Climbing on the webhook tier = ingestion-side saturation. |
| Event-loop lag max by role | Catches single long blocking operations the p99 averages away. |
| Heap used by role | V8 heap bytes used per component, not the headroom left. n8n sets no heap ceiling and Node sizes the default from available memory, so compare it with the pod's memory limit or your own `NODE_OPTIONS=--max-old-space-size=4096` (the value is in MiB; 4096 is an example). |
| Pod CPU | CPU cores used per pod. Compare with the pod's CPU limit and request. |
| CPU throttling ratio | Share of CPU periods in which the pod was throttled (periods-based, because the throttled-seconds counter does not exist on every cluster). Near 0 is healthy; sustained throttling means the CPU limit is too low for the load. |
| Pod memory working set | Container memory working set per pod. Compare with the memory limit. |
| OOMKilled containers | Containers whose last termination reason was OOMKilled. Should show nothing. |
| Pod restarts (15m) | Container restarts per pod in the last 15 minutes. Cross-check OOMKilled containers and Event-loop lag. |
| Replicas: available vs autoscaler desired | Desired > available for minutes = scaling is blocked (capacity, quotas, pending pods), or the new pods are not ready yet (a rollout or failing readiness checks). Each autoscaler is labelled with the Deployment it scales, through `kube_horizontalpodautoscaler_info`. |
| Node CPU (non-idle) | Separates "pod hit its limit" from "node is full": opposite fixes. |
| Pod age | Very young pods behave differently under load. |

## Variables

- **Datasource**: the Prometheus datasource. Set it first: the other variables resolve from it.
- **Environment** and **Cluster**: optional. They filter on `environment` and `cluster` labels, for setups that scrape several deployments into one Prometheus. Add those labels to scraped series with target labels or scrape relabelling. Leave both on **All** if your series do not carry them: **All** also matches series without those labels.
- **n8n scrape job**: the Prometheus `job` of your n8n targets.
- **Namespace**: the Kubernetes namespace. It is found in `kube_pod_info` from pod names that contain `n8n` and have `-main-`, `-worker-` or `-webhook-processor-` after it. This covers the official Helm chart whatever the release name is (`n8n-main-…`, `prod-n8n-main-…`, `n8n-prod-main-…`). Differently named pods leave it empty. The pod, restart and replica cards then cover every workload in that namespace, including the Postgres and Redis pods and any other app in it, so pick the namespace n8n runs in.

## Metrics

| Source | Metrics |
|--------|---------|
| n8n | `n8n_nodejs_eventloop_lag_max_seconds`, `n8n_nodejs_eventloop_lag_p99_seconds`, `n8n_nodejs_heap_size_used_bytes` |
| kube-state-metrics | `kube_deployment_status_replicas_available`, `kube_horizontalpodautoscaler_info`, `kube_horizontalpodautoscaler_status_desired_replicas`, `kube_pod_container_status_last_terminated_reason`, `kube_pod_container_status_restarts_total`, `kube_pod_info`, `kube_pod_start_time` |
| cAdvisor (kubelet) | `container_cpu_cfs_periods_total`, `container_cpu_cfs_throttled_periods_total`, `container_cpu_usage_seconds_total`, `container_memory_working_set_bytes` |
| node-exporter / kubelet | `node_cpu_seconds_total`, `node_cpu_usage_seconds_total` |

Queries use the default `n8n_` prefix. Adjust them if you set `N8N_METRICS_PREFIX`.

## Easy things to get wrong

- **Pod CPU and Pod memory working set filter `container!=""`.** cAdvisor exports a pod-level aggregate with an empty `container` label next to the per-container series, so an unfiltered query reads about 2x high. The throttling ratio next to it is deliberately unfiltered, because the factor cancels.
- **CPU throttling ratio is periods-based** (`container_cpu_cfs_throttled_periods_total` over `container_cpu_cfs_periods_total`, only periods that are non-zero). The throttled-seconds counter does not exist on every cluster, for example EKS.
- **Node CPU falls back to node-exporter** when `node_cpu_usage_seconds_total` (kubelet) is missing for the whole cluster. The fallback is per cluster, not per node: if the kubelet metric exists for only some nodes, the other nodes are not filled in.
- **Heap uses `max` per environment and component**, not `sum` across replicas, and shows used V8 heap bytes, not the headroom left.

The `by role` splits use a `component` label (`main`, `worker`, `webhook-processor`) on the n8n scrape targets. Add it by relabelling from the pod label `app.kubernetes.io/component`.

## Local development

The [`local-dev/`](../../../local-dev/) stack only scrapes n8n. Only the event-loop and heap cards work there; the pod, node and replica cards need the exporters listed above.
