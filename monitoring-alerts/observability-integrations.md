> Reviewed for CockroachDB v26.4 (December 2026).

# Observability Integrations: Getting CockroachDB Metrics and Logs into External Tools

### About this Runbook

The alerts in this section are monitoring tool agnostic. This page explains how to get CockroachDB metrics and logs into the external tool that will evaluate them: Prometheus/Grafana, an OpenTelemetry Collector, Datadog, a log pipeline, or a CockroachDB Cloud export integration.

Deployment options:

- [Self-hosted: metrics](#self-hosted-metrics)
- [Self-hosted: logs](#self-hosted-logs)
- [CockroachDB Cloud: metrics and log export](#cockroachdb-cloud-metrics-and-log-export)
- [Dynatrace (pattern to validate)](#dynatrace-pattern-to-validate)

For plan and edition details, see [CockroachDB offerings](../offerings.md).

------

## Self-hosted: Metrics

### Prometheus-format Endpoints

Every CockroachDB node exports its time-series metrics in Prometheus format on its HTTP port (default `8080`). There are two endpoints:

| Endpoint | Notes |
| -------- | ----- |
| `http(s)://<host>:<http-port>/_status/vars` | The established Prometheus endpoint. Not deprecated. Each SQL statement type has its own metric name, e.g. `sql_insert_count`, `sql_select_count`. |
| `http(s)://<host>:<http-port>/metrics` | Enhanced endpoint with additional static labels (**preview, subject to change**). Some metric families are a single metric with labels, e.g. `sql_count{query_type="insert"}` and `security_certificate_expiration{certificate_type="ca"}`. |

Notes:

- Metric names in Prometheus output use underscores in place of the dots and dashes used in the [metrics reference](https://www.cockroachlabs.com/docs/stable/metrics) (e.g. `sys.cpu.combined.percent-normalized` is `sys_cpu_combined_percent_normalized`). Alert rules and dashboards written for one endpoint will not necessarily work with the other; pick one endpoint and use it consistently.
- Scrape **every node**. Each node only reports its own metrics.
- The cluster setting `server.child_metrics.enabled` (default `false`) enables additional Prometheus time series with extra labels (child metrics). Enabling it increases the number of time series.
- CockroachDB also keeps its own internal time-series store for DB Console. A `tsdump` from it may be requested by Cockroach Labs support during investigations, regardless of the external tool used.

Reference: [Prometheus endpoint](https://www.cockroachlabs.com/docs/stable/prometheus-endpoint).

### Prometheus and Grafana

Follow [Monitor CockroachDB with Prometheus](https://www.cockroachlabs.com/docs/stable/monitor-cockroachdb-with-prometheus). In summary:

1. Download the starter config: `curl -o prometheus.yml https://docs.cockroachlabs.com/files/cockroach/monitoring/prometheus.yaml`.
2. Set `metrics_path: '/_status/vars'`, a `scrape_interval` (the example uses `10s`), and list `<hostname>:<http-port>` for every node under `targets`.
3. For a secure cluster, use `scheme: 'https'`.
4. Load the example recording and alerting rules (`aggregation.rules.yml`, `alerts.rules.yml`) and configure Alertmanager.
5. Import the starter Grafana dashboards (`runtime.json`, `storage.json`, `sql.json`, `replication.json`), or generate one with `cockroach gen dashboard --tool=grafana`.

Implement the rules from the alert pages in this section (e.g. [alert-node-cpu.md](./alert-node-cpu.md)) as Prometheus alerting rules, using the metric list in [monitoring-dashboard-custom.md](./monitoring-dashboard-custom.md).

### OpenTelemetry Collector

The CockroachDB documentation does not provide a dedicated OpenTelemetry Collector guide for metrics. Because CockroachDB exposes Prometheus-format endpoints, the common pattern is:

- Configure the Collector's `prometheus` receiver with a scrape job equivalent to the Prometheus config above (`metrics_path: /_status/vars`, one target per node, `scheme: https` for secure clusters).
- Export from the Collector to your backend with the corresponding exporter (e.g. OTLP).

> **TODO (verify):** This is a generic OpenTelemetry Collector pattern, not a CockroachDB-documented procedure. Validate receiver/exporter configuration against the OpenTelemetry Collector documentation for the Collector version you deploy.

For logs, CockroachDB can send directly to an OpenTelemetry Collector with an OTLP log sink (see [below](#self-hosted-logs)).

### Datadog

Datadog collects self-hosted CockroachDB metrics with the Datadog Agent's CockroachDB check, which reads the node's Prometheus endpoint. Configure the check following the [Datadog CockroachDB integration](https://docs.datadoghq.com/integrations/cockroachdb/?tab=host) documentation (the Agent configuration itself is Datadog-side). Datadog metric names carry the `cockroachdb.` prefix. See [monitoring-dashboard-custom.md](./monitoring-dashboard-custom.md) for historical name mappings.

### Other Tools

Any Prometheus-compatible tool can consume the endpoints above. The CockroachDB [third-party monitoring integrations](https://www.cockroachlabs.com/docs/stable/third-party-monitoring-tools) page lists, among others, Amazon CloudWatch, Datadog, Kibana (via the Metricbeat CockroachDB module), DBmarlin (uses `crdb_internal` instead of the Prometheus endpoint) and Prometheus.

------

## Self-hosted: Logs

CockroachDB logging is configured with a YAML document passed at node start with `--log='<yaml>'` (or `--log="$(cat logs.yaml)"`) or `--log-config-file=<file>`. Logging configuration is read only at startup, so a node restart is required to apply a change. Validate a configuration first with `cockroach debug check-log-config`.

Log events are grouped into *channels* (e.g. `OPS`, `HEALTH`, `STORAGE`, `SESSIONS`, `SQL_SCHEMA`, `USER_ADMIN`, `PRIVILEGES`, `SENSITIVE_ACCESS`, `SQL_EXEC`, `SQL_PERF`, `CHANGEFEED`) that are routed to *sinks* under the top-level `sinks:` key:

| Sink | YAML key | Use |
| ---- | -------- | --- |
| Log files | `file-groups` | Default. Files can be tailed by an agent (Fluent Bit, Vector, Datadog Agent, etc.). |
| Fluentd-compatible | `fluent-servers` | Sends to a Fluentd/Fluent Bit compatible collector (`address`, `net`). |
| HTTP | `http-servers` | Sends to an HTTP endpoint (`address`, `method`, `headers`, `compression`, `timeout`, ...). |
| OpenTelemetry | `otlp-servers` | Sends to an OTLP collector (`address`, `mode: grpc` or `http`, `headers`, `compression`). Default format is `json`. |
| Standard error | `stderr` | Console output. |

Network sinks buffer by default (5s max staleness, 1MiB flush trigger, 50MiB max buffer).

Example (adapted from [Configure logs](https://www.cockroachlabs.com/docs/stable/configure-logs)) that keeps the default file sinks and additionally sends `HEALTH` and `OPS` to a Fluent collector and to an OTLP collector:

```yaml
sinks:
  fluent-servers:
    ops-health:
      channels: [OPS, HEALTH]
      address: 127.0.0.1:5170
  otlp-servers:
    ops-health-otel:
      channels: [OPS, HEALTH]
      address: 127.0.0.1:4317
      mode: grpc
      compression: gzip
```

Notes:

- A `file-groups` block in a custom configuration replaces the entire default `file-groups` block; it is not merged.
- Use `redact: true` on sinks that leave your security boundary, to redact sensitive information.
- CockroachDB documentation notes that in a future major release certain events will be directed by default to new logging channels. The impact can be tested in a non-production environment by setting the cluster setting `log.channel_compatibility_mode.enabled` to `false`.

------

## CockroachDB Cloud: Metrics and Log Export

CockroachDB Cloud clusters are monitored through the Cloud Console (and DB Console on Advanced). Export to external tools is configured with the Cloud API (`https://cockroachlabs.cloud/api/v1/clusters/{cluster_id}/metricexport/...` and `.../logexport`) using a service account with an appropriate role (e.g. Metrics Viewer, Cluster Operator or Cluster Admin); Datadog metrics export can also be configured in the Cloud Console. Availability differs by plan, edition and cloud provider, and some targets are in preview; always check the current docs before committing to a design.

### Metrics Export

| Target | Standard | Advanced |
| ------ | -------- | -------- |
| Datadog | All clouds (preview) | All clouds |
| Prometheus-compatible scrape endpoint (one per region) | All clouds | AWS, GCP (GA); Azure (preview) |
| Amazon CloudWatch | AWS-hosted clusters only (preview) | AWS-hosted clusters only (preview) |
| Azure Monitor | Not documented | Azure-hosted clusters only (limited access) |

- CloudWatch does not support histograms; histogram metrics are dropped.
- For Standard, Prometheus scrape endpoints only return metrics while an active workload is running.

References: [Standard](https://www.cockroachlabs.com/docs/cockroachcloud/export-metrics), [Advanced](https://www.cockroachlabs.com/docs/cockroachcloud/export-metrics-advanced).

### Log Export

| Target | Standard | Advanced |
| ------ | -------- | -------- |
| Amazon CloudWatch | AWS-hosted clusters | AWS-hosted clusters |
| GCP Cloud Logging | GCP-hosted clusters | GCP-hosted clusters |
| Azure Monitor (Log Analytics) | Not documented | Azure-hosted clusters |
| OTLP/HTTP (any compatible destination, e.g. Datadog, Grafana Cloud) | Not available | All clouds |

- Each cluster can export to its own cloud provider's log service only (OTLP/HTTP on Advanced is not restricted).
- Logs are not back-filled, and delivery is not guaranteed to be 100% (Advanced supports an optional disk-backed queue for one log group for at-least-once delivery).
- Some channels (e.g. `DEV`, `KV_DISTRIBUTION`, `SQL_INTERNAL_PERF`, `TELEMETRY`) cannot be exported.

References: [Standard](https://www.cockroachlabs.com/docs/cockroachcloud/export-logs), [Advanced](https://www.cockroachlabs.com/docs/cockroachcloud/export-logs-advanced).

### Other Plans and Editions

> **TODO (verify):** Metrics/log export for **CockroachDB Basic** and **BYOC** deployments was not found in the documentation at the time of review; confirm availability before relying on it.

> **TODO (verify):** For **Cockroach Continuum** (Standard and Mission Critical editions), see the [Continuum metrics export](https://www.cockroachlabs.com/docs/continuum/export-metrics) documentation. Availability of metrics and log export targets may differ by edition; confirm per edition before relying on it.

------

## Dynatrace (Pattern to Validate)

> **Pattern to validate:** The CockroachDB documentation does not describe a Dynatrace integration. The options below are common patterns based on the CockroachDB interfaces documented above; validate them against the current Dynatrace and tool documentation before production use.

- **Metrics (self-hosted):** Have Dynatrace (or an ActiveGate/OneAgent Prometheus extension) scrape each node's `/_status/vars` endpoint, or scrape with an OpenTelemetry Collector (`prometheus` receiver) and export over OTLP to Dynatrace.
- **Metrics (Cloud):** Scrape the Cloud Prometheus-compatible export endpoint(s) with the Collector or Dynatrace, as above.
- **Logs (self-hosted):** Send logs with an `otlp-servers` sink to an OpenTelemetry Collector that exports to Dynatrace; or tail the log files (or receive an `http-servers` / `fluent-servers` sink) with Vector and forward with Vector's `http` sink to the Dynatrace Log Ingest API v2.
- **Logs (Advanced):** Use the OTLP/HTTP log export target with an OTLP-compatible destination.
