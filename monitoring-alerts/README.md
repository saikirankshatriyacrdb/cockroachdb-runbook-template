> Reviewed for CockroachDB v26.4 (December 2026).

# **Monitoring and Alerting**

This monitoring section is monitoring tool/platform agnostic. The structure of textual definition for each alert is:

 - A description of a relevant metric to monitor
 - The rule(s) to trigger alert(s) on that metric
 - Operator's action if/when the alert is triggered

For the purposes of the monitoring section contained in this repo, implementing the rules in the specific monitoring tool/platform is an operator's responsibility. Alert thresholds are aligned with the CockroachDB [essential alerts for self-hosted deployments](https://www.cockroachlabs.com/docs/stable/essential-alerts-self-hosted).

### Alerts

| Page | Alerts |
| ---- | ------ |
| [alert-node-cpu.md](./alert-node-cpu.md) | Hot CPU; Hot Node (Hotspot); CPU Saturation (Runnable Goroutines) |
| [alert-node-memory.md](./alert-node-memory.md) | Node Memory Utilization |
| [alert-node-storage.md](./alert-node-storage.md) | Node Storage Capacity; Node Storage Performance; Write Stalls; WAL Fsync Latency; Store IO Overload (Admission Control) |
| [alert-lsm-health.md](./alert-lsm-health.md) | Node LSM Storage Health |
| [alert-node-health.md](./alert-node-health.md) | Heartbeat Latency; Live Node Count Change; Store Liveness Heartbeat Failures |
| [alert-intent-buildup.md](./alert-intent-buildup.md) | Intent Buildup |
| [alert-cdc.md](./alert-cdc.md) | Changefeed Failure; Frequent Changefeed Restarts; Changefeed Falling Behind; Changefeed Paused for a Long Time |
| [alert-expirations.md](./alert-expirations.md) | License Expiration; Telemetry Not Reported (Enterprise Free / Trial); Security Certificate Expiration |
| [alert-version-mismatch.md](./alert-version-mismatch.md) | Version Mismatch; Major Upgrade Un-finalized |

### Dashboards, Integrations and Preparedness

| Page | Description |
| ---- | ----------- |
| [monitoring-dashboard-custom.md](./monitoring-dashboard-custom.md) | Essential CockroachDB metrics for custom dashboards (Grafana, Datadog, etc.) |
| [observability-integrations.md](./observability-integrations.md) | Getting CockroachDB metrics and logs into external tools: Prometheus, OpenTelemetry Collector, Datadog, log sinks, CockroachDB Cloud export, Dynatrace pattern |
| [monitoring-sys-tables.md](./monitoring-sys-tables.md) | System catalogs (`information_schema`, `crdb_internal`, `pg_catalog`, `pg_extension`) |
| [sar.md](./sar.md) | Troubleshooting preparedness: System Activity Report (SAR) configuration |
