# n8n Database & Pooling Dashboard

Database health for n8n on Postgres or SQLite: n8n pool utilisation and queueing, pool acquire latency, and on Postgres transactions per second, connections by state, cache hit ratio, deadlocks, dead tuples, the busiest tables and optional PgBouncer queues.

The dashboard has three sections. **n8n connection pool** reads n8n's own metrics and works with both databases. **Postgres** and **PgBouncer** need exporters and show no data on SQLite.

## Screenshots

On Postgres, captured on a lab cluster (queue mode, CloudNativePG) with about an hour of generated webhook traffic. The three PgBouncer cards show "PgBouncer not deployed" where no PgBouncer exporter exists.

![n8n Database & Pooling on Postgres](n8n-database-screenshot.png)

On SQLite, captured on a lab n8n with `DB_TYPE=sqlite` under the same kind of traffic. Only the pool cards have data; the pool acquire latency card is Postgres only, and the Postgres and PgBouncer cards need their exporters.

![n8n Database & Pooling on SQLite](n8n-database-sqlite-screenshot.png)

Hover the ⓘ icon on any card to see what it measures and what to check next:

![Card hint](n8n-database-hint-screenshot.png)

## Prerequisites

Enable metrics in n8n on every main, worker and webhook-processor:

```
N8N_METRICS=true
N8N_METRICS_INCLUDE_DB_POOL_METRICS=true
```

See the [n8n Prometheus docs](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/configuration-examples/enable-prometheus-metrics) and the [`N8N_METRICS_INCLUDE_*` reference](https://docs.n8n.io/deploy/host-n8n/configure-n8n/basic-configuration/use-environment-variables/endpoints).
Verify at `http://your-n8n-host.com/metrics`.

One of the flags used here is not on that reference page yet: `N8N_METRICS_INCLUDE_DB_POOL_METRICS`. A docs update that adds it is open ([n8n-docs#5865](https://github.com/n8n-io/n8n-docs/pull/5865)). It exists in n8n 2.49, the version these dashboards were tested on.

Besides n8n, this dashboard reads:

- **postgres-exporter** (Postgres only): `pg_stat_*` series
- **PgBouncer metrics** (optional): from either exporter below

## Import into Grafana

1. **Dashboards → Import**
2. **Upload dashboard JSON file** → [`n8n-database.json`](n8n-database.json)
3. **Import**, then pick your Prometheus datasource in the **Datasource** picker at the top of the dashboard

## How to read it

On SQLite the first three cards are all there is to read; the Postgres and PgBouncer sections stay empty.

Start with **n8n pool utilisation** and **n8n pool requests pending**. Utilisation near 100% means callers are about to queue, and pending requests must stay at 0. Then, on Postgres, check **Pool acquire latency p95 (Postgres only)** to see whether callers already wait.

Next look at the database itself: **Cache hit ratio** should stay above 0.99, **Deadlocks per second** must be 0, and **Dead tuples on hot tables** shows whether autovacuum keeps up.

## Panels

| Panel | Shows |
|-------|-------|
| DB transactions per second | Measured ~23-25 DB ops per execution. At ~850 executions/s that is ~20,000 TPS. |
| DB connections by state | Postgres connections for the selected database, by state. |
| n8n pool utilisation | Active DB connections / pool max, per component (main, worker, webhook-processor), highest across its pods, because each pod has its own pool. Sustained near 100% means callers will start queueing; check pool pending. On SQLite the pool is the read pool plus one write connection. |
| n8n pool requests pending (must be 0) | Callers queued waiting for a pool connection, per component. Shows the highest value across the pods of a component, because each pod has its own pool. Should be 0. |
| Pool acquire latency p95 (Postgres only) | Time n8n waits to get a DB connection from its pool, p95. Compare with pool utilisation. n8n does not time pool acquires on SQLite, so this card has no data there. |
| PgBouncer clients waiting (must be 0) | Optional: this panel requires PgBouncer metrics and is expected to show no data where PgBouncer is not deployed. |
| PgBouncer max client wait | Optional: this panel requires PgBouncer metrics and is expected to show no data where PgBouncer is not deployed. A sustained wait approaching the configured `query_wait_timeout` can cause client timeouts. |
| PgBouncer server active connections | Optional: this panel requires PgBouncer metrics and is expected to show no data where PgBouncer is not deployed. |
| Cache hit ratio (want > 0.99) | Share of Postgres block reads served from cache. Want above 0.99. |
| Deadlocks per second (must be 0) | Postgres deadlocks per second. Must be 0; any non-zero rate points at conflicting concurrent writes. |
| Dead tuples on hot tables | Autovacuum falling behind = progressive latency degradation with no config change. |
| Top tables by insert rate | Top 10 tables by rows inserted per second. |

## Variables

- **Datasource**: the Prometheus datasource. Set it first: the other variables resolve from it.
- **Environment** and **Cluster**: optional. They filter on `environment` and `cluster` labels, for setups that scrape several deployments into one Prometheus. Add those labels to scraped series with target labels or scrape relabelling. Leave both on **All** if your series do not carry them: **All** also matches series without those labels.
- **n8n scrape job**: the Prometheus `job` of your n8n targets.
- **Postgres database**: the database that the Postgres cards filter on. `template0`, `template1` and `rdsadmin` are hidden. If n8n uses the default `postgres` database, it is listed too, along with any other database.
- **PgBouncer job (regex)**: the PgBouncer scrape job. The default `.*` matches every job, which is fine because the PgBouncer metric names are specific. Narrow it if several PgBouncer deployments report into one Prometheus.

## Metrics

| Source | Metrics |
|--------|---------|
| n8n | `n8n_db_pool_acquire_seconds_bucket`, `n8n_db_pool_connections_active`, `n8n_db_pool_connections_max`, `n8n_db_pool_requests_pending`, `n8n_nodejs_heap_size_used_bytes` |
| postgres-exporter | `pg_stat_activity_count`, `pg_stat_database_blks_hit`, `pg_stat_database_blks_read`, `pg_stat_database_deadlocks`, `pg_stat_database_xact_commit`, `pg_stat_database_xact_rollback`, `pg_stat_user_tables_n_dead_tup`, `pg_stat_user_tables_n_tup_ins` |
| CloudNativePG exporter (PgBouncer) | `cnpg_pgbouncer_pools_cl_waiting`, `cnpg_pgbouncer_pools_maxwait`, `cnpg_pgbouncer_pools_sv_active` |
| prometheus-pgbouncer-exporter | `pgbouncer_pools_client_maxwait_seconds`, `pgbouncer_pools_client_waiting_connections`, `pgbouncer_pools_server_active_connections` |

Queries use the default `n8n_` prefix. Adjust them if you set `N8N_METRICS_PREFIX`.

## Easy things to get wrong

- **The three PgBouncer cards are optional.** They show no data where PgBouncer is not deployed. Each query tries CloudNativePG's metric names first and falls back to `prometheus-pgbouncer-exporter`'s, so one file covers both:

  | CloudNativePG | prometheus-pgbouncer-exporter |
  |---|---|
  | `cnpg_pgbouncer_pools_cl_waiting` | `pgbouncer_pools_client_waiting_connections` |
  | `cnpg_pgbouncer_pools_maxwait` | `pgbouncer_pools_client_maxwait_seconds` |
  | `cnpg_pgbouncer_pools_sv_active` | `pgbouncer_pools_server_active_connections` |

- **SQLite has no exporter.** n8n reports the pool cards itself (`DB_TYPE=sqlite` with `N8N_METRICS_INCLUDE_DB_POOL_METRICS=true`); everything else in the Postgres and PgBouncer sections needs Postgres. Pool acquire latency is Postgres only.
- **Postgres cards are filtered to the selected database.** Connections, dead tuples and the top tables follow **Postgres database**; with several databases in one Postgres, pick the n8n one.
- **Rates use a `[5m]` window** because postgres-exporter is often scraped only every 60 s.

The `by role` splits use a `component` label (`main`, `worker`, `webhook-processor`) on the n8n scrape targets. Add it by relabelling from the pod label `app.kubernetes.io/component`.

## Local development

The [`local-dev/`](../../../local-dev/) stack only scrapes n8n. The pool cards work there once `N8N_METRICS_INCLUDE_DB_POOL_METRICS` is on; the Postgres and PgBouncer cards stay empty, because they need the exporters listed above.
