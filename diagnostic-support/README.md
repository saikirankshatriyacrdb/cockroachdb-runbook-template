# Diagnostic and Support

> Reviewed for CockroachDB v26.4 (December 2026).

### Troubleshooting Runbooks

| Runbook | Use when |
|---|---|
| [Troubleshooting SQL Workload Contention](troubleshooting-sql-contention.md) | Latency or `40001` retry errors caused by locking, serializable isolation, or uncertainty conflicts |
| [Troubleshooting Gray Network Failures](troubleshooting-gray-network-incidents.md) | Intermittent liveness failures, under-replicated ranges, or latency spikes that may be caused by the cloud network |

> Troubleshooting Hardware Resource Contention is not yet included in this template; see the [Node CPU](../monitoring-alerts/alert-node-cpu.md), [Node Memory](../monitoring-alerts/alert-node-memory.md) and [Node Storage Health (LSM)](../monitoring-alerts/alert-lsm-health.md) alerts.

### Key DB Console Pages for Diagnostics

| Page | What it shows |
|---|---|
| **Insights** (Workload Insights: Transaction Executions / Statement Executions; Schema Insights) | Executions flagged as Slow Execution, High Contention, High Retry Count, Failed Execution, or Suboptimal Plan; index recommendations |
| **SQL Activity** → **Statements** / **Transactions** / **Sessions** | Statement and transaction fingerprints with execution count, latency, contention time, retries, CPU time |
| **Jobs** / **Schedules** | Backups, restores, schema changes, changefeeds, replication jobs |
| **Metrics dashboards** (Overview, Hardware, Runtime, Networking, SQL, Storage, Replication, Distributed, Overload, Physical Cluster Replication, ...) | Time-series metrics |
| **Hot Ranges** / **Key Visualizer** / **Network** | Hotspots and inter-node latency |
| **Advanced Debug** | Reports, including **Generate Debug zip** |

SQL alternatives that are supported for production use in v26.4 include `information_schema.crdb_nodes`, `information_schema.crdb_statement_execution_insights`, `information_schema.crdb_transaction_execution_insights`, `SHOW JOBS`, and `crdb_internal.transaction_contention_events`. Most other `crdb_internal` tables are not supported for production use and are blocked unless `allow_unsafe_internals` is enabled (see [crdb_internal](https://docs.cockroachlabs.com/docs/stable/crdb-internal)).

On **CockroachDB Cloud**, the Cloud Console **Monitoring** section has the **Metrics** page (Overview, SQL, Changefeeds, Row-Level TTL, Request Units on Basic, and Custom tabs) and the **Insights** page.

<div style="margin-bottom: 50px;"></div>

## Collecting a Debug Zip

A debug zip collects logs, cluster settings, node and range information, and profiles from every active node. Cockroach Labs support will usually ask for one. It is an expensive operation that impacts cluster performance, so run it when asked by support or during an emergency, and narrow it to the relevant time range and nodes.

**Requirements:** a `cockroach` binary matching the cluster version, on a machine that can reach the cluster; a user with privileged RPC access (`root`, or `debug_user` if enabled).

```shell
cockroach debug zip ./debug.zip \
  --host={address of any live node} \
  --certs-dir=certs \
  --redact \
  --files-from='2026-12-21 06:00' \
  --files-until='2026-12-21 12:00'
```

Useful flags:

| Flag | Purpose (default) |
|---|---|
| `--redact` | Redacts sensitive data: log messages, non-reportable cluster settings, and (with `debug.zip.redact_addresses.enabled`) hostnames/IPs in `.json` files. Range keys are never redacted. Replaces the deprecated `--redact-logs` |
| `--files-from` / `--files-until` | Time window for logs, goroutine dumps and heap profiles (default: 48 hours before now, until 24 hours after now). Pad narrow windows for clock drift |
| `--nodes` / `--exclude-nodes` | Limit collection to specific node IDs, e.g. `--nodes=1,10,13-15` |
| `--include-goroutine-stacks` | Goroutine stacks (default `true`); a stop-the-world operation, set `false` if latency is critical |
| `--cpu-profile-duration` | CPU profile sample duration (default `5s`; `0` disables) |
| `--include-range-info` | Per-node range data (default `true`); set `false` only if support asks |

Even with `--redact`, review the output before sharing; it may contain PII.

**DB Console alternative:** **Advanced Debug** → **Reports** → **Generate Debug zip** builds the `cockroach debug zip` command from guided options (time range, nodes, redaction on by default). It only generates the command; you still run it yourself. Requires the `admin` role or the `VIEWDEBUG` privilege.

**Time-series data:** support may also ask for a [`cockroach debug tsdump`](https://docs.cockroachlabs.com/docs/stable/cockroach-debug-tsdump).

<div style="margin-bottom: 50px;"></div>

## Opening a Support Ticket

1. Open a ticket in the [Cockroach Labs Support Portal](https://support.cockroachlabs.com/hc/requests/new).
2. Include:
   - Deployment type (self-hosted or CockroachDB Cloud plan/edition), CockroachDB version, cluster ID or name
   - Impact and urgency (production down, degraded, question)
   - Symptoms with UTC timestamps, and what has changed recently (deploys, upgrades, settings, infrastructure)
   - Steps already taken
3. Upload diagnostics. From the machine that holds the debug zip:
   ```shell
   cockroach debug upload ./debug.zip --crl-support-ticket-id={ticket ID}
   ```
   This needs an API key issued by Cockroach Labs (`--crl-support-api-key` or `COCKROACH_CRL_SUPPORT_API_KEY`; request one through the Support Portal) and outbound access to `crdb-diagnostics-endpoint.cockroachlabs.com` and `storage.googleapis.com:443` (or a forward proxy via `--proxy`). Otherwise, attach files as instructed by support.

### CockroachDB Cloud

For Basic, Standard, Advanced and Continuum Cloud clusters, open a ticket in the same [Support Portal](https://support.cockroachlabs.com/hc/requests/new) and include the organization and cluster name/ID. Cockroach Labs operates the cluster infrastructure, so you generally do not need to run `cockroach debug zip` yourself.

> **TODO (verify):** The Cloud docs do not describe whether customers can or should generate a debug zip for Cloud clusters, or a Cloud Console path for opening tickets. Confirm with Cockroach Labs support. Useful self-service diagnostics on Cloud are the **Insights** and **Metrics** pages, SQL Activity, and log/metrics export (Standard and Advanced).

<div style="margin-bottom: 50px;"></div>

## Related Resources

- [Troubleshooting Overview](https://docs.cockroachlabs.com/docs/stable/troubleshooting-overview)
- [cockroach debug zip](https://docs.cockroachlabs.com/docs/stable/cockroach-debug-zip)
- [cockroach debug upload](https://docs.cockroachlabs.com/docs/stable/cockroach-debug-upload)
- [Generate Debug Zip (DB Console)](https://docs.cockroachlabs.com/docs/stable/ui-generate-debug-zip)
- [Support Resources](https://docs.cockroachlabs.com/docs/stable/support-resources)
- [Emergency Procedures](../emergency-procedures/README.md)
