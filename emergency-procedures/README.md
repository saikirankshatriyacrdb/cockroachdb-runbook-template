# Emergency Procedures / Operation Continuity

> Reviewed for CockroachDB v26.4 (December 2026).

This section contains procedures for restoring service or protecting data when a node, server, or whole cluster is degraded or lost. Before starting any procedure:

1. Confirm the symptoms and scope (which nodes, which ranges, since when). Note all times in UTC.
2. Confirm cluster health: live nodes, and under-replicated / unavailable ranges (`ranges.underreplicated`, `ranges.unavailable`).
3. If possible, collect a [debug zip](../diagnostic-support/README.md#collecting-a-debug-zip) *before* making changes, so the original state is preserved for analysis.

### Procedures

| Procedure | Use when | Deployment |
|---|---|---|
| [Node Replace](node-replace.md) | A node is failing or degraded and should be replaced by a new node | Self-hosted |
| [Node Wipe](node-wipe.md) | A node's store must be re-initialized on the same host | Self-hosted |
| [Node LSM Compaction](lsm-compact.md) | A node's storage engine has an unhealthy LSM (high read amplification) | Self-hosted |
| [Server / VM Replacement](server-vm-replacement.md) | The underlying server or VM must be taken down for hours (patching, replacement) | Self-hosted |
| [Disaster Recovery with Physical Cluster Replication](disaster-recovery-pcr.md) | The primary cluster is lost or must be switched over to a standby cluster; failback afterwards | Self-hosted, CockroachDB Advanced, Continuum Mission Critical |

Related procedures elsewhere in this template:

- [Backup / Restore](../routine-maintenance/backup-restore/README.md) and [Cloud Backup & Restore](../cockroach-cloud/cloud-backup-restore.md)
- [Remove (Decommission) Node(s)](../routine-maintenance/node-remove.md)
- [Troubleshooting Gray Network Failures](../diagnostic-support/troubleshooting-gray-network-incidents.md)

### CockroachDB Cloud

On CockroachDB Cloud (Basic, Standard, Advanced, and Continuum Cloud), Cockroach Labs operates the nodes, storage and VMs. The node-level procedures above do not apply. For a Cloud cluster emergency, [open a support ticket](../diagnostic-support/README.md#opening-a-support-ticket), and use [PCR](disaster-recovery-pcr.md) or [managed backups](../cockroach-cloud/cloud-backup-restore.md) for cluster-level recovery.

### When to Engage Cockroach Labs Support

Engage support early, rather than after several recovery attempts, when any of the following is true:

- Ranges are unavailable (`ranges.unavailable` > 0), or data appears lost or inconsistent
- More than one node is failing at the same time, or a node repeatedly crashes on restart
- Decommissioning or up-replication stalls
- You are considering an offline or undocumented operation (for example, manual compaction or deleting a store)
- A production failover to a standby cluster is in progress

See [Diagnostic and Support](../diagnostic-support/README.md) for how to collect diagnostics and open a ticket.
