# CockroachDB Cloud — Backup & Restore

> Reviewed for CockroachDB v26.4 (December 2026).

> **Plan applicability:** Managed backups run on the Basic, Standard and Advanced plans, with different settings and restore options per plan (see the table below). Self-managed backups are supported on all CockroachDB Cloud plans. New organizations use **Cockroach Continuum Cloud** (*Standard* and *Mission Critical* editions; the Continuum "Standard" edition is not the "CockroachDB Standard" plan).
>
> **TODO (verify):** Confirm managed backup settings for the Continuum *Mission Critical* edition; the Continuum [Managed Backups](https://docs.cockroachlabs.com/docs/continuum/managed-backups) page currently documents only Standard.


## Overview

This runbook covers backup and restore operations for CockroachDB Cloud clusters. CockroachDB Cloud provides two complementary backup mechanisms:

1. **Managed Backups** — Automated backups taken and stored by Cockroach Labs on behalf of the customer. Enabled by default on all plans.
2. **Self-Managed Backups** — Customer-initiated backups stored in the customer's own cloud storage (S3, GCS, Azure Blob) or in `userfile` storage. Supported on all plans.

Both mechanisms use CockroachDB's native backup engine, which produces consistent, distributed backups without cluster downtime.


## Concepts & Definitions

| Term | Definition |
|---|---|
| **Full Backup** | A complete snapshot of all data at a given timestamp. Baseline for incremental backups. |
| **Incremental Backup** | A backup of only the data that changed since the last full or incremental backup. Reduces storage and backup time. |
| **Backup Collection** | A full backup plus all its dependent incremental backups stored in a single storage path. |
| **Managed Backup** | Automated backup managed by Cockroach Labs, stored in Cockroach Labs-owned cloud storage. |
| **Self-Managed Backup** | Customer-initiated backup stored in customer-owned cloud storage. |
| **PITR (Point-in-Time Recovery)** | Ability to restore a cluster to any timestamp within the backup's revision history window. |
| **Protected Timestamp** | A mechanism that prevents garbage collection of MVCC data that a backup or schedule depends on. |
| **Revision History** | The window of time within which PITR is possible, determined by `revision_history` backup option. |
| **GC TTL** | Garbage collection time-to-live; data deleted before GC TTL has expired can be included in PITR. |

<div style="margin-bottom: 50px;"></div>

## Managed Backups

### Configuration

| Plan | Frequency | Retention | Configurable? | Self-service restore level |
|---|---|---|---|---|
| **Basic** | Every 24 hours | 30 days | No | Cluster only (same cluster or another Basic cluster in the org) |
| **Standard** | 5, 10, 15, 30 min, **1 hour (default)**, 4 h, 24 h | 2, 7, **30 (default)**, 90, 365 days | Yes | Cluster only (same cluster or another Standard cluster in the org) |
| **Advanced** | 5, 10, 15, 30 min, **1 hour (default)**, 4 h, 24 h | 2, 7, **30 (default)**, 90, 365 days | Yes | Cluster, database, or table (same cluster or another Advanced cluster in the org) |

On Standard and Advanced, configure managed backups in **Cloud Console → Data → Backup and Restore** (the **Backup Recovery** page) → **Settings** (the **Backup Settings** module), or with:

- Cloud API: `GET` / `PATCH https://cockroachlabs.cloud/api/v1/clusters/{cluster_id}/backups-config` with `enabled`, `frequency_minutes` (`5`, `10`, `15`, `30`, `60`, `240`, `1440`) and `retention_days`
- ccloud: `ccloud cluster backup config get <cluster>` / `ccloud cluster backup config update <cluster> --enabled true --frequency <minutes> --retention <days>`
- Terraform: the `backup_config` block (`enabled`, `frequency_minutes`, `retention_days`) on the `cockroach_cluster` resource

Notes:
- **Retention can be set only once.** Further changes require a support ticket. A new retention applies only to new backups. In Terraform, setting `retention_days` uses up the one change.
- Changing frequency or retention triggers an immediate full backup, which may increase CPU usage.
- The full vs. incremental mix is chosen automatically and is **not** configurable. Each incremental depends on the last full backup; when a full backup expires, its incrementals are deleted too.
- Managed backups do not offer an arbitrary point-in-time restore option. For point-in-time recovery, use self-managed backups `WITH revision_history` (below).

<div style="margin-bottom: 20px;"></div>

>Cockroach Labs retains managed backups for the configured retention period. After cluster deletion, backups are retained for the configured retention time. If the agreement is terminated, backups are retained for a maximum of 30 days (or less, if the configured retention is shorter).

<div style="margin-bottom: 50px;"></div>

### Restoring from a Managed Backup

Requires the Cluster Admin or Cluster Operator role (or Organization Admin) on both the source and destination clusters.

**Via Cloud Console:**
1. Navigate to your cluster → **Data** → **Backup and Restore** (the **Backup Recovery** page, with **Backups**, **Incomplete Backups** and **Restore Jobs** tabs)
2. Find the backup and click **Restore**
3. Advanced only: choose whether to restore the cluster, a database, or a table
4. Under **Restore to cluster**, choose the target: the same cluster or another cluster of the same plan in the same organization. For a cluster-level restore, the target **must be completely wiped of data**; on Basic and Standard the cluster is unavailable during the restore and all current data is deleted.
5. Click **Continue**, review, then click **Restore**
6. Monitor progress on the **Restore Jobs** tab

**Via Cloud API / ccloud:**
```bash
# Cluster-level restore of the most recent backup within the last 7 days (pass backup_id to choose one)
curl -X POST \
  "https://cockroachlabs.cloud/api/v1/clusters/${DESTINATION_CLUSTER_ID}/restores" \
  -H "Authorization: Bearer ${CRDB_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"source_cluster_id": "'"${SOURCE_CLUSTER_ID}"'", "type": "CLUSTER"}'

# ccloud equivalent (--type CLUSTER|DATABASE|TABLE; DATABASE/TABLE on Advanced only)
ccloud cluster restore create <cluster> --backup-id <id> --source-cluster-id <id> --type CLUSTER
```

Other request fields: `backup_id` (specific backup), `objects` (required for `DATABASE` / `TABLE` restores on Advanced), and `restore_opts`.

> In-place restores are destructive. Always prefer restoring to a separate cluster for validation before decommissioning the original. A backup of a multi-region database cannot be restored into a single-region database.

**To restore a deleted cluster:**
Contact Cockroach Labs Support. Managed backups from deleted clusters are available for the configured retention window.

<div style="margin-bottom: 50px;"></div>


## Self-Managed Backups

### Supported Storage Backends

| Provider | URI Format |
|---|---|
| AWS S3 | `s3://bucket-name/path?region=us-east-1` |
| Google Cloud Storage | `gs://bucket-name/path` |
| Azure Blob Storage | `azure-blob://container-name/path?AZURE_ACCOUNT_NAME=...` |

>Enable object lock / immutable storage on your backup bucket to protect against accidental deletion or ransomware.

<div style="margin-bottom: 50px;"></div>

### Authentication

In CockroachDB Cloud the cluster nodes are run by Cockroach Labs, so you cannot attach your own instance profile to them. Options:

**Specified credentials** (documented for Cloud; credentials are passed as URI parameters):
```sql
-- AWS S3
BACKUP INTO 's3://my-bucket/crdb-backups?AWS_ACCESS_KEY_ID={key id}&AWS_SECRET_ACCESS_KEY={secret}';

-- GCS
BACKUP INTO 'gs://my-bucket/crdb-backups?AUTH=specified&CREDENTIALS={base64-encoded key}';
```

**External connection** (recommended so credentials are not repeated in every statement):
```sql
CREATE EXTERNAL CONNECTION backup_s3 AS 's3://my-bucket/crdb-backups?AWS_ACCESS_KEY_ID={key id}&AWS_SECRET_ACCESS_KEY={secret}';
BACKUP INTO 'external://backup_s3';
```

**Role assumption / implicit auth:** see [Cloud Storage Authentication](https://docs.cockroachlabs.com/docs/stable/cloud-storage-authentication). Using `AUTH=implicit` requires the `EXTERNALIOIMPLICITACCESS` privilege or the `admin` role.

> **TODO (verify):** Confirm the supported implicit / assume-role setup for CockroachDB Cloud clusters in the Cloud Storage Authentication guide. The examples below keep `AUTH=implicit` from the original template; substitute your chosen auth method.

### Full Cluster Backup

```sql
-- Full cluster backup (recommended baseline)
BACKUP INTO 's3://my-bucket/crdb-backups?AUTH=implicit&region=us-east-1'
  AS OF SYSTEM TIME '-10s'
  WITH revision_history;
```

### Incremental Backup (into existing collection)

```sql
BACKUP INTO LATEST IN 's3://my-bucket/crdb-backups?AUTH=implicit&region=us-east-1'
  AS OF SYSTEM TIME '-10s'
  WITH revision_history;
```

### Database-Level Backup

```sql
BACKUP DATABASE my_database
  INTO 's3://my-bucket/crdb-backups/my_database?AUTH=implicit&region=us-east-1'
  AS OF SYSTEM TIME '-10s'
  WITH revision_history;
```

### Table-Level Backup

```sql
BACKUP TABLE my_database.my_table
  INTO 's3://my-bucket/crdb-backups/my_table?AUTH=implicit&region=us-east-1'
  AS OF SYSTEM TIME '-10s';
```

### Scheduled Backups (Recommended for Self-Managed)

```sql
-- Full backup weekly, incrementals daily
CREATE SCHEDULE daily_backups
  FOR BACKUP INTO 's3://my-bucket/crdb-backups?AUTH=implicit&region=us-east-1'
    WITH revision_history
  RECURRING '@daily'
  FULL BACKUP '@weekly'
  WITH SCHEDULE OPTIONS first_run = 'now';

-- Verify the schedule
SHOW SCHEDULES;
```

<div style="margin-bottom: 50px;"></div>


## Restore Procedures

### Validate a Backup Before Restoring

```sql
-- List available backups in a collection
SHOW BACKUPS IN 's3://my-bucket/crdb-backups?AUTH=implicit&region=us-east-1';

-- Inspect a specific backup
SHOW BACKUP LATEST IN 's3://my-bucket/crdb-backups?AUTH=implicit&region=us-east-1';

-- Validate backup integrity (schema-only restore that reads and checksums all data, then discards it).
-- verify_backup_table_data must be combined with schema_only.
RESTORE FROM LATEST IN 's3://my-bucket/crdb-backups?AUTH=implicit&region=us-east-1'
  WITH schema_only, verify_backup_table_data;
```
<div style="margin-bottom: 50px;"></div>

### Full Cluster Restore

>Full cluster restores overwrite all data on the target cluster. Only restore to a new, empty cluster unless performing emergency disaster recovery.

```sql
-- Restore to a specific point in time (PITR)
RESTORE FROM LATEST IN 's3://my-bucket/crdb-backups?AUTH=implicit&region=us-east-1'
  AS OF SYSTEM TIME '2026-06-01 12:00:00';
```
<div style="margin-bottom: 50px;"></div>

### Database Restore

```sql
-- Restore a database (to the same cluster or a new cluster)
RESTORE DATABASE my_database
  FROM LATEST IN 's3://my-bucket/crdb-backups/my_database?AUTH=implicit&region=us-east-1';

-- Restore with a name change (avoids conflict with existing database)
RESTORE DATABASE my_database
  FROM LATEST IN 's3://my-bucket/crdb-backups/my_database?AUTH=implicit&region=us-east-1'
  WITH new_db_name = 'my_database_restored';
```
<div style="margin-bottom: 50px;"></div>

### Table Restore

```sql
-- Restore individual tables
RESTORE TABLE my_database.my_table
  FROM LATEST IN 's3://my-bucket/crdb-backups/my_table?AUTH=implicit&region=us-east-1'
  WITH into_db = 'my_database';
```
<div style="margin-bottom: 50px;"></div>

## Monitoring Backup Jobs

```sql
-- Check status of running and recent backup/restore jobs
SELECT job_id, job_type, status, created, finished,
       fraction_completed,
       description
FROM [SHOW JOBS]
WHERE job_type IN ('BACKUP', 'RESTORE')
ORDER BY created DESC
LIMIT 20;

-- Check scheduled backup health (state shows last-known errors)
SELECT id, label, schedule_status, next_run, state, recurrence
FROM [SHOW SCHEDULES FOR BACKUP];
```

**Cloud Console:** the **Jobs** page shows backup and restore job status; managed backups and managed restores are on **Data** → **Backup and Restore**. Backup metrics are on the **Metrics** page (all plans) and can be exported to Prometheus or Datadog (Standard and Advanced).

<div style="margin-bottom: 50px;"></div>

## Backup Schedule & Retention Design

| RPO Target | Recommended Configuration |
|---|---|
| 24 hours | Daily full backups, 30-day retention |
| 4 hours | Daily full + 4-hour incrementals, 30-day retention |
| 1 hour | Managed backups at 1-hour frequency (default on Standard/Advanced), or self-managed hourly incrementals `WITH revision_history` |
| 15 minutes | Managed backups at 5–15 minute frequency (Standard/Advanced), or self-managed `revision_history` backups with GC TTL covering the interval |
| Seconds (DR) | [Physical Cluster Replication](../emergency-procedures/disaster-recovery-pcr.md) (Advanced) |

>Enable `revision_history` on all scheduled backups to support PITR within the backup window.

<div style="margin-bottom: 50px;"></div>

## Post-Restore Verification

```sql
-- Verify cluster/database came up cleanly
SELECT node_id, is_live FROM information_schema.crdb_nodes;

-- Spot check row counts on critical tables
SELECT count(*) FROM my_database.orders AS OF SYSTEM TIME follower_read_timestamp();
SELECT count(*) FROM my_database.users AS OF SYSTEM TIME follower_read_timestamp();

-- Check for any pending schema change jobs post-restore
SELECT job_id, job_type, status FROM [SHOW JOBS]
WHERE status NOT IN ('succeeded', 'canceled')
ORDER BY created DESC;

-- Verify sequences are correct (especially if partial restore)
SELECT sequence_name, last_value
FROM information_schema.sequences
WHERE sequence_schema = 'public';
```

**Application verification:**
- Application connectivity to restored cluster confirmed
- Application smoke tests pass against restored data
- Sequence values are not behind current maximum IDs
- Foreign key constraints pass (`VALIDATE CONSTRAINT` if needed)

<div style="margin-bottom: 50px;"></div>

## Troubleshooting

| Symptom | Likely Cause | Action |
|---|---|---|
| Backup job failing with `protected timestamp` error | GC TTL too short for backup window | Increase `gc.ttlseconds` on affected tables or increase backup frequency |
| Restore fails with version mismatch | Backup taken on newer version | A backup can be restored only into the same or the next major version; upgrade (and finalize) the target cluster first |
| Restore job paused/stuck | Transient cloud storage error | Resume with `RESUME JOB <job_id>`; check cloud storage permissions |
| Missing tables after restore | Table-level backup taken without dependent types/sequences | Use database-level backup for completeness |
| Schedule stopped running | Schedule paused due to consecutive failures | Check the `state` column in `SHOW SCHEDULES`; fix root cause then `RESUME SCHEDULE <id>` |



## Related Resources

- [Backup and Restore in CockroachDB Cloud Overview](https://docs.cockroachlabs.com/docs/cockroachcloud/backup-and-restore-overview)
- [Managed Backups — Basic](https://docs.cockroachlabs.com/docs/cockroachcloud/managed-backups-basic)
- [Managed Backups — Standard](https://docs.cockroachlabs.com/docs/cockroachcloud/managed-backups)
- [Managed Backups — Advanced](https://docs.cockroachlabs.com/docs/cockroachcloud/managed-backups-advanced)
- [Take and Restore Self-Managed Backups on CockroachDB Cloud](https://docs.cockroachlabs.com/docs/cockroachcloud/take-and-restore-self-managed-backups)
- [BACKUP Statement Reference](https://docs.cockroachlabs.com/docs/stable/backup)
- [RESTORE Statement Reference](https://docs.cockroachlabs.com/docs/stable/restore)
- [Scheduled Backups](https://docs.cockroachlabs.com/docs/stable/manage-a-backup-schedule)
- [Point-in-Time Recovery](https://docs.cockroachlabs.com/docs/stable/restore#point-in-time-restore)
