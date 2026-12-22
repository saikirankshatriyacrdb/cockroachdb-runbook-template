# Procedure: Manual LSM compaction

> Reviewed for CockroachDB v26.4 (December 2026).

> **Applicability:** Self-hosted only. On CockroachDB Cloud, Cockroach Labs manages node storage; if Cloud metrics show storage overload, [open a support ticket](../diagnostic-support/README.md#opening-a-support-ticket).

### Pre-Requisites

- The node is confirmed to have an unhealthy LSM: read amplification consistently above ~50 for an hour, or `admission.io.overload` above 1.0, or frequent `sstables (read amplification = ...)` warnings in the `STORAGE` log channel. See [Node Storage Health (LSM)](../monitoring-alerts/alert-lsm-health.md).
- The cluster can tolerate this node being offline: no under-replicated or unavailable ranges (`ranges.underreplicated` = 0, `ranges.unavailable` = 0), and all other nodes are live.
- Workload-side remediation has been considered first. The documented first steps are to throttle workload concurrency so compaction can catch up (active statements should not exceed ~4× vCPUs by a large margin), and, if there is sufficient IOPS and CPU headroom, to test a higher compaction concurrency with the `COCKROACH_COMPACTION_CONCURRENCY` environment variable (default 3).
- If the node is severely impacted, the documented alternative is to [replace the node](node-replace.md) (start a new node, then decommission the problem node) instead of compacting it offline.
- Engage Cockroach Labs support before running an offline compaction on a production node.



------

### Procedure

On the problem node:

1. [Stop the node](../routine-maintenance/node-stop.md). If the node may be offline longer than 5 minutes, first raise `server.time_until_store_dead` to cover the window (see [Server / VM Replacement](server-vm-replacement.md)), and reset it afterwards.

2. Run a manual offline compaction for a problem node suffering from read amplification by issuing the following command:

   `cockroach debug compact`

   > **TODO (verify):** `cockroach debug compact` is not documented in the v26.4 CLI reference (the documented `cockroach debug` subcommands are ballast, encryption-active-key, encryption-decrypt, job-trace, list-files, merge-logs, pebble db analyze-data, tsdump, upload and zip). Confirm the command and its arguments (for example, the store directory) with `cockroach debug --help` on your binary version, and with Cockroach Labs support, before using it.

3. [Start the node](../routine-maintenance/node-start.md).

4. Confirm that read amplification and `admission.io.overload` return to healthy levels (read amplification in the single digits).



------

### Resources

- [Common Issues to Monitor: LSM health](https://docs.cockroachlabs.com/docs/stable/common-issues-to-monitor)
- [Node Shutdown](https://docs.cockroachlabs.com/docs/stable/node-shutdown)
