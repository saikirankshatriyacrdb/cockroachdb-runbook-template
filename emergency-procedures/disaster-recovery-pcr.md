# Procedure: Disaster Recovery with Physical Cluster Replication (PCR)

> Reviewed for CockroachDB v26.4 (December 2026).

### Overview

Physical Cluster Replication (PCR) continuously replicates all data from a **primary** cluster to a passive **standby** cluster. When the primary is lost, or for a planned switchover, you **fail over** (cut over) to the standby, which then serves the application. Later you can **fail back** to the original primary.

Typical characteristics (from the CockroachDB docs; actual values depend on workload and deployment):

- Replication lag (RPO) is generally in the tens of seconds. Frequent large schema changes or imports can sharply increase it.
- Failover to the latest replicated time (RTO) typically completes within five minutes.

**Availability**

| Deployment | PCR support |
|---|---|
| **Self-hosted** | Supported on v23.2 or later. Requires [cluster virtualization](https://docs.cockroachlabs.com/docs/stable/cluster-virtualization-overview). The primary can be a new or existing cluster; the standby must be a new cluster. |
| **CockroachDB Advanced** | Supported on v24.3 or later, managed through the Cloud API (or `ccloud replication`). **Limited access**: available only to enrolled organizations; contact your Cockroach Labs account team. |
| **CockroachDB Basic / Standard** | Not available. |
| **Cockroach Continuum Cloud** (new organizations) | *Mission Critical* edition only, through the **Data Replication** add-on (Limited Access) on both the source and the destination cluster. Not available on the Continuum *Standard* edition. |

> **TODO (verify):** The Continuum [Physical Cluster Replication](https://docs.cockroachlabs.com/docs/continuum/physical-cluster-replication) page currently shows the same Cloud API procedure as CockroachDB Advanced. Confirm the Mission Critical procedure before using this runbook in a Continuum organization.

<div style="margin-bottom: 50px;"></div>

### When to Use PCR

- Your RPO/RTO targets are lower than what backup and restore can deliver
- Protection against a full cluster failure or a control-plane failure
- Protection against a region failure in two-datacenter deployments, or where low single-region write latency rules out a multi-region cluster
- Recovery from user error (for example a dropped database) by failing over to a point in the recent past (within the retained time, at most about four hours back)
- Blue-green style testing of upgrades or hardware changes on the standby

PCR complements, and does not replace, [backups](../routine-maintenance/backup-restore/README.md). A multi-region cluster with an appropriate survival goal is the primary tool for surviving zone or region failures without failover.

<div style="margin-bottom: 50px;"></div>

### Pre-Requisites

- Two clusters (primary and standby), each with at least three nodes, with similar hardware, node count and overall size
- Standby on the same version as the primary, or one version ahead. For major upgrades, upgrade the standby first, then the primary
- Same zone configurations on both clusters
- Network connectivity from every standby node to every primary node, and access to each other's CA certificate
- Monitoring of replication lag in place (see below) and alerting on it
- A documented, tested procedure to redirect application traffic (load balancer or DNS). **CockroachDB does not redirect traffic on failover**, and nothing prevents applications from still connecting to the old primary
- Self-hosted: a replication user, `GRANT SYSTEM REPLICATIONSOURCE` on the primary and `GRANT SYSTEM REPLICATIONDEST, MANAGEVIRTUALCLUSTER` on the standby
- Cloud: two Advanced clusters created with `"supports_cluster_virtualization": true`, same cloud provider, each single-region (multiple AZs allowed). On AWS and Azure the two clusters must be in different regions; on GCP they may share a region but their CIDR ranges must not overlap. A service account with Cluster Admin (to create/modify streams)

<div style="margin-bottom: 50px;"></div>

## Setup Outline

### Self-Hosted

1. Initialize the primary with cluster virtualization (creates the `system` and `main` virtual clusters):
   ```shell
   cockroach init --certs-dir=certs --host={address of any node on --join list} --virtualized
   ```
2. Initialize the standby as an empty virtualized cluster (creates only the `system` virtual cluster):
   ```shell
   cockroach init --certs-dir=certs --host={address of any node on --join list} --virtualized-empty
   ```
3. On both clusters, connected to the system virtual cluster (`options=-ccluster=system`):
   ```sql
   SET CLUSTER SETTING kv.rangefeed.enabled = true;
   ```
4. Create the replication user and grant privileges (see Pre-Requisites).
5. Build the primary's connection string with `cockroach convert-url --url "postgresql://{user}:{password}@{node}:26257" --format crdb --ca-cert {path}/certs/ca.crt --inline`.
6. On the standby, start the replication stream:
   ```sql
   CREATE VIRTUAL CLUSTER main FROM REPLICATION OF main ON 'postgresql://{connection string to primary}';
   ```
   The setup guide also shows storing the connection string in an external connection (`CREATE EXTERNAL CONNECTION {source} AS 'postgresql://...'`) and referencing it in the `ON` clause.

   > **TODO (verify):** Confirm the exact `ON` clause form for an external connection (`'{source}'` vs `'external://{source}'`) on your version.
   For an existing, non-virtualized primary, replicate its system virtual cluster instead (`... FROM REPLICATION OF system ON ...`) and use `GRANT SYSTEM REPLICATION` on both clusters.
7. Verify: `SHOW VIRTUAL CLUSTERS;` on the standby shows `main` with `data_state` = `replicating` and `service_mode` = `none`.

See [Set Up Physical Cluster Replication](https://docs.cockroachlabs.com/docs/stable/set-up-physical-cluster-replication) for full details, including read-from-standby.

### CockroachDB Advanced (Cloud API)

```bash
# Start the stream. An empty standby is recommended: the standby is backed up and then wiped.
curl --request POST \
  --url https://cockroachlabs.cloud/api/v1/physical-replication-streams \
  --header "Authorization: Bearer ${CRDB_API_KEY}" \
  --header "Content-Type: application/json" \
  --data '{
    "primary_cluster_id": "{primary_cluster_id}",
    "standby_cluster_id": "{standby_cluster_id}"
  }'
```

The stream status stays `STARTING` for about 5 minutes while VPC peering is set up, then becomes `REPLICATING`. From then on, the standby's Console and SQL shell are unavailable until failover. `ccloud replication create --primary-cluster ... --standby-cluster ...` is the CLI equivalent.

<div style="margin-bottom: 50px;"></div>

## Monitoring Replication Lag

**Self-hosted:**
- DB Console of the **standby** cluster → **Physical Cluster Replication** dashboard (**Replication Lag**, **Logical bytes** graphs)
- SQL on the standby:
  ```sql
  SHOW VIRTUAL CLUSTER main WITH REPLICATION STATUS;
  ```
  Key columns: `replication_lag`, `replicated_time` (latest time you can fail over to; refreshed about every 30 seconds), `retained_time` (earliest time you can fail over to), `status` (for example `replicating`, `replication error`).
- Prometheus (recommended for alerting): `physical_replication.cluster.replication_lag` (nanoseconds, emitted on the standby), `physical_replication.replicated_time_seconds`, `physical_replication.logical_bytes`

**Cloud:**
```bash
curl --request GET \
  --url "https://cockroachlabs.cloud/api/v1/physical-replication-streams/{job_id}" \
  --header "Authorization: Bearer ${CRDB_API_KEY}"
```
In the `REPLICATING` state the response includes `replication_lag_seconds`, `replicated_time` and `retained_time`. Enable Prometheus metrics export and track `physical_replication.replicated_time_seconds` and `physical_replication.logical_bytes`.

> Paused replication jobs fail after 24 hours and cannot be recovered. Alert on stream status as well as lag.

<div style="margin-bottom: 50px;"></div>

## Failover (Cutover)

Planned and unplanned failover use the same commands. The difference is the target time:

| Scenario | Target |
|---|---|
| **Unplanned** (primary lost) | `LATEST` — minimizes data loss to the current replication lag |
| **Planned** (switchover, DR test) | A future time, e.g. `SYSTEM TIME '+5m'`; takes effect once replication reaches that time. Stop application writes to the primary first |
| **User error recovery** | A past time within `retained_time`, e.g. `SYSTEM TIME '-1h'` |

Replicated data newer than the returned `failover_time` is reverted.

### Self-Hosted

On the standby's system virtual cluster:

```sql
-- 1. Check status and the failover window
SHOW VIRTUAL CLUSTER main WITH REPLICATION STATUS;

-- 2. Complete replication (choose one)
ALTER VIRTUAL CLUSTER main COMPLETE REPLICATION TO LATEST;
ALTER VIRTUAL CLUSTER main COMPLETE REPLICATION TO SYSTEM TIME '-1h';
ALTER VIRTUAL CLUSTER main COMPLETE REPLICATION TO SYSTEM TIME '+5h';

-- 3. Optionally wait for the ingestion job to complete
SELECT * FROM [SHOW JOBS] WHERE job_type = 'REPLICATION STREAM INGESTION';
SHOW JOB WHEN COMPLETE {job_id};

-- 4. Bring the standby online
ALTER VIRTUAL CLUSTER main START SERVICE SHARED;

-- 5. Make the virtual cluster the default connection target
SET CLUSTER SETTING server.controller.default_target_cluster = 'main';
```

### CockroachDB Advanced (Cloud API)

```bash
# Fail over to the latest consistent time
curl --request PATCH \
  --url "https://cockroachlabs.cloud/api/v1/physical-replication-streams/{job_id}" \
  --header "Authorization: Bearer ${CRDB_API_KEY}" \
  --header "Content-Type: application/json" \
  --data '{"status": "FAILING_OVER"}'

# Or to a specific time (back to retained_time, or up to 1 hour in the future)
curl --request PATCH \
  --url "https://cockroachlabs.cloud/api/v1/physical-replication-streams/{job_id}" \
  --header "Authorization: Bearer ${CRDB_API_KEY}" \
  --header "Content-Type: application/json" \
  --data '{"status": "FAILING_OVER", "failover_at": "2026-12-22T19:39:39Z"}'
```

> **TODO (verify):** The Cloud PCR docs example for `failover_at` shows `"status": "STARTING"` while the surrounding text says `FAILING_OVER`. Confirm the correct body with the [Cloud API reference](https://docs.cockroachlabs.com/docs/cockroachcloud/cloud-api) before an emergency.

Poll the GET endpoint until `status` is `COMPLETED` and `activated_at` is set. `ccloud replication update --status FAILING_OVER [--failover-at ...]` is the CLI equivalent. Users and roles come from the primary, because system tables are replicated.

### After Failover (both)

1. **Redirect application traffic** to the standby (load balancer / DNS), and make sure applications cannot write to the old primary.
2. **Backup schedules** pause automatically on the promoted cluster. Confirm no other schedule writes to the same backup collection, then resume them.
3. **Changefeeds** fail after failover; recreate them. Changefeed schedules pause automatically. Backup schedules created in v23.1 or earlier and changefeed schedules created in v24.1 or earlier must be paused manually.
4. Monitor the promoted cluster separately (the primary's metrics have a gap after failover).

<div style="margin-bottom: 50px;"></div>

## Failback

### Self-Hosted

With A = original primary, B = promoted standby. If failback starts within 24 hours of failover, only net-new changes are replicated ("fast failback"); otherwise A's data is fully replaced.

```sql
-- On A's system virtual cluster: stop the old virtual cluster
ALTER VIRTUAL CLUSTER {cluster_a} STOP SERVICE;

-- On B's system virtual cluster
SET CLUSTER SETTING kv.rangefeed.enabled = 'true';

-- On A: replicate back from B (connection string from cockroach convert-url ... --format crdb --inline)
ALTER VIRTUAL CLUSTER {cluster_a} START REPLICATION OF {cluster_b} ON '{B connection string}';
SHOW VIRTUAL CLUSTER {cluster_a};

-- When caught up (planned window, application writes to B stopped):
ALTER VIRTUAL CLUSTER {cluster_a} COMPLETE REPLICATION TO LATEST;
ALTER VIRTUAL CLUSTER {cluster_a} START SERVICE SHARED;
SET CLUSTER SETTING server.controller.default_target_cluster = '{cluster_a}';
```

Then redirect application traffic back to A and handle schedules and changefeeds as after failover.

### CockroachDB Advanced

There is no separate failback command. Start a new stream with the roles swapped (former standby as `primary_cluster_id`, original primary as `standby_cluster_id`), monitor it, then fail over again.

<div style="margin-bottom: 50px;"></div>

## When to Engage Cockroach Labs Support

- Before the first production setup, to review topology and sizing (and, on Cloud, to enroll in PCR)
- Replication status shows `replication error`, or the stream is paused and cannot be resumed (paused jobs fail after 24 hours)
- Replication lag grows steadily and does not recover
- Failover does not complete, or the promoted cluster does not start service
- Immediately during any unplanned failover of a production cluster: [open a support ticket](../diagnostic-support/README.md#opening-a-support-ticket) and mark it as an emergency

<div style="margin-bottom: 50px;"></div>

## Related Resources

- [Physical Cluster Replication Overview](https://docs.cockroachlabs.com/docs/stable/physical-cluster-replication-overview)
- [Set Up Physical Cluster Replication](https://docs.cockroachlabs.com/docs/stable/set-up-physical-cluster-replication)
- [Fail Over from a Primary Cluster to a Standby Cluster](https://docs.cockroachlabs.com/docs/stable/failover-replication)
- [Physical Cluster Replication Monitoring](https://docs.cockroachlabs.com/docs/stable/physical-cluster-replication-monitoring)
- [Physical Cluster Replication in CockroachDB Cloud](https://docs.cockroachlabs.com/docs/cockroachcloud/physical-cluster-replication)
- [Continuum Cloud Editions and Add-Ons](https://docs.cockroachlabs.com/docs/continuum/editions-and-add-ons)
- [Cloud Backup & Restore Runbook](../cockroach-cloud/cloud-backup-restore.md)
