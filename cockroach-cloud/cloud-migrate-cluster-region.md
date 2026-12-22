# CockroachDB Cloud — Migrate Cluster Region

> Reviewed for CockroachDB v26.4 (December 2026).

<div style="margin-bottom: 50px;"></div>

## Overview

This runbook covers the procedure for migrating a CockroachDB Cloud Advanced cluster from one cloud region to another, or adding and removing regions in a multi-region cluster. Because CockroachDB is distributed and replicates data across nodes, region changes require careful orchestration: a new region must be provisioned, data replicated, application connectivity shifted, and the old region decommissioned all without data loss and with minimal downtime.

> Region migrations in CockroachDB Cloud Advanced are partially self-service (adding/removing regions via Console or API) but may require coordination with Cockroach Labs Support for large-scale data volumes or complex topologies.
>
> **Plan applicability**
>
> - **Advanced** (incl. BYOC): regions can be added and removed self-service (Console, Cloud API, Terraform). This runbook applies in full.
> - **Standard:** regions can be **added** via **Edit cluster** → **Regions** → **Add Region**. The Cloud API states that regions cannot currently be removed from these clusters. To move a Standard cluster to a different region, use Strategy 2 (new cluster + migrate) or contact Cockroach Labs Support.
> - **Basic:** Strategy 2 only, or contact Cockroach Labs Support.
> - **Continuum Cloud** (new organizations; *Standard* and *Mission Critical* editions — the Continuum "Standard" edition is not the "CockroachDB Standard" plan). **TODO (verify):** confirm region add/remove support per edition on [docs.cockroachlabs.com/docs/continuum/](https://docs.cockroachlabs.com/docs/continuum/cluster-management).

---

## Concepts & Definitions

| Term | Definition |
|---|---|
| **Home Region** | The region where a cluster's primary replicas (leaseholders) are pinned, if using regional-by-row or regional-by-table locality. |
| **Leaseholder** | The replica that serves reads and coordinates writes for a given range. |
| **Regional Table** | A table whose data is pinned to a specific region using `REGIONAL BY TABLE IN <region>`. |
| **Regional by Row** | A table pattern where each row's home region is tracked in a `crdb_region` column. Enables low-latency reads from any region. |
| **Global Table** | A table replicated to all regions with stale reads allowed globally. |
| **Zone Configuration** | CockroachDB's mechanism for controlling replica placement, lease preferences, and voting replica distribution. |
| **Survival Goal** | Cluster-level setting defining whether the cluster survives zone or region failure. |

<div style="margin-bottom: 50px;"></div>


## Migration Strategies

### Strategy 1: Add New Region → Migrate Data → Remove Old Region (Recommended)

Zero-downtime approach. Uses CockroachDB's native replication to move data before cutting over.

**Steps:**
1. Add the new target region to the cluster
2. Update zone configurations or table localities to move leaseholders to the new region
3. Update application connection strings to route to the new region
4. Verify replication and latency
5. Remove the old region

### Strategy 2: Provision New Cluster → Migrate Data → Cutover

Used when a full fresh start is preferred or the original cluster cannot be modified. Involves data migration via BACKUP/RESTORE (managed or self-managed), logical data replication, or [Physical Cluster Replication](../emergency-procedures/disaster-recovery-pcr.md) (Advanced; same cloud provider, single-region clusters).

<div style="margin-bottom: 50px;"></div>


## Prerequisites

- Target region is available in CockroachDB Cloud for the cluster's cloud provider (verify in Cloud Console)
- Operator has **Cluster Admin** role in the CockroachDB Cloud organization
- Database size and network bandwidth assessed to estimate replication time
- Application connection string update plan documented and reviewed
- Private networking (PrivateLink / VPC peering) configured in the new region if required
- Change management ticket created and approved
- Maintenance window scheduled for the application connection cutover step
- Cockroach Labs Support engaged for clusters >5 TB or with complex multi-region table locality configurations

<div style="margin-bottom: 50px;"></div>


## Pre-Migration Health Check

```sql
-- Confirm all nodes are live
SELECT node_id, address, region, is_live
FROM information_schema.crdb_nodes
ORDER BY node_id;

-- Confirm no under-replicated ranges: check the ranges.underreplicated metric (should be 0)

-- Review current region/zone configuration
SHOW ZONE CONFIGURATION FOR DATABASE your_database;

-- Review table localities (multi-region clusters)
SHOW TABLES FROM your_database;
-- Look at the 'locality' column

-- Check database regions and survival goal
SHOW REGIONS FROM DATABASE your_database;
SHOW DATABASES;
-- Look for 'survival_goal' column
```

<div style="margin-bottom: 50px;"></div>


## Procedure — Strategy 1: Add → Migrate → Remove

### Phase 1: Add the New Region

**Via Cloud Console:**
1. Open the cluster's three-dots **Actions** menu → **Edit cluster**
2. On the **Regions** page, click **Add a region**
3. Select the target region and its node count (minimum 3 for production); compute per node matches the existing regions unless per-region capacity is configured
4. Review the cost estimate, click **Next: Capacity**, then **Update cluster** (each region change takes roughly 30 minutes)
5. Wait for all new nodes to be live before proceeding

On GCP, each region uses a `/19` CIDR block from the range set at cluster creation.

**Via Cloud API:**
```bash
curl -X PATCH \
  "https://cockroachlabs.cloud/api/v1/clusters/${CLUSTER_ID}" \
  -H "Authorization: Bearer ${CRDB_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "dedicated": {
      "region_nodes": { "us-east-1": 3, "eu-west-1": 3 }
    }
  }'
```

> The SQL-level region must also be added to multi-region databases before data can be placed there: `ALTER DATABASE your_database ADD REGION "eu-west-1";`

### Phase 2: Update Table Localities to Target Region

For **Regional by Table** tables — update the home region:
```sql
ALTER TABLE your_table SET LOCALITY REGIONAL BY TABLE IN "eu-west-1";
```

For **Regional by Row** tables — update the default home region:
```sql
ALTER DATABASE your_database SET PRIMARY REGION "eu-west-1";
```

For **zone configurations** (if not using multi-region SQL):
```sql
ALTER DATABASE your_database CONFIGURE ZONE USING
  constraints = '{"+region=eu-west-1": 2, "+region=us-east-1": 1}',
  lease_preferences = '[[+region=eu-west-1]]';
```

Allow **15–30 minutes** for leaseholders to migrate to the new region.

### Phase 3: Verify Leaseholder Migration

```sql
-- Check lease counts per node and region
SELECT node_id, region, lease_count, range_count
FROM information_schema.crdb_nodes
ORDER BY region, node_id;
```

Leaseholders should now predominantly reside on nodes in the new target region.

### Phase 4: Update Application Connectivity

1. Update connection strings to point to the new region's endpoint (available in Cloud Console → Connect)
2. If using private networking: ensure VPC peering or PrivateLink is configured for the new region and the old peering is not yet removed
3. Validate connectivity from the application tier:
   ```bash
   cockroach sql --url "postgresql://user:pass@new-region-host:26257/db?sslmode=verify-full"
   ```
4. Run application smoke tests against the new region endpoint
5. Shift production traffic to the new endpoint

### Phase 5: Monitor New Region Under Load

- Monitor for **15–30 minutes** after traffic cutover:
  - SQL p99 latency: Cloud Console → Metrics → SQL Response Time
  - CPU utilization per node
  - Error rates in application logs

### Phase 6: Remove the Old Region

**Via Cloud Console:**
1. If the old region is a database region, drop it first: `ALTER DATABASE your_database DROP REGION "us-east-1";` A region cannot be removed while zone configurations pin replicas to it.
2. Three-dots **Actions** menu → **Edit cluster**
3. On the **Regions** page, click the **X** next to the old region
4. Click **Next: Capacity**, then **Update cluster**
5. Monitor on the **Overview** page — nodes are decommissioned one at a time, and disappear when complete

> Two-region clusters are not allowed: removing one region from a three-region cluster removes two regions and leaves a single-region cluster.

**Via Cloud API:**
```bash
curl -X PATCH \
  "https://cockroachlabs.cloud/api/v1/clusters/${CLUSTER_ID}" \
  -H "Authorization: Bearer ${CRDB_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "dedicated": {
      "region_nodes": { "eu-west-1": 3 }
    }
  }'
```

> **TODO (verify):** The API docs state that `region_nodes` sets node counts per region; confirm that omitting a region from `region_nodes` removes it (rather than leaving it unchanged) before relying on this call.

<div style="margin-bottom: 50px;"></div>


## Post-Migration Verification

**Cloud Console checks:**
- Old region nodes no longer appear
- All new-region nodes are `LIVE`
- SQL latency is at or below pre-migration baseline
- Application smoke tests passing
- Managed backup has completed successfully on the new topology
- Old private networking (VPC peering / PrivateLink) decommissioned if no longer needed

<div style="margin-bottom: 50px;"></div>


## Rollback Plan

If issues arise during Phase 4 (application cutover) or Phase 5:

1. **Do not remove the old region** — keep it live until the new region is fully validated
2. Revert application connection strings to the old region endpoint
3. Use zone configurations to move leaseholders back to the old region:
<div style="margin-bottom: 10px;"></div>

   ```sql
   ALTER DATABASE your_database CONFIGURE ZONE USING
     lease_preferences = '[[+region=us-east-1]]';
   ```
4. Investigate root cause before retrying Phase 4

<div style="margin-bottom: 50px;"></div>


## Troubleshooting

| Symptom | Likely Cause | Action |
|---|---|---|
| Leaseholders not migrating to new region | Zone config not applied; nodes not yet up | Wait 15 min; verify zone config with `SHOW ZONE CONFIGURATION` |
| Latency higher in new region | Geographic distance from clients | Verify application is connecting to correct regional endpoint |
| Old region nodes not decommissioning | Replicas stuck; zone configs pinning replicas; storage constraints | Check zone configurations and the Replication metrics; may need to increase storage in new region |
| Underreplicated ranges after region removal | Too many nodes removed too quickly | Stop removal; contact Cockroach Labs Support |

<div style="margin-bottom: 50px;"></div>


## Related Resources

- [Multi-Region Overview](https://docs.cockroachlabs.com/docs/stable/multiregion-overview)
- [Table Localities](https://docs.cockroachlabs.com/docs/stable/table-localities)
- [Zone Configurations](https://docs.cockroachlabs.com/docs/stable/configure-replication-zones)
- [Manage Your Advanced Cluster](https://docs.cockroachlabs.com/docs/cockroachcloud/advanced-cluster-management)
- [Manage a CockroachDB Standard Cluster](https://docs.cockroachlabs.com/docs/cockroachcloud/cluster-management)
- [Use the CockroachDB Cloud API](https://docs.cockroachlabs.com/docs/cockroachcloud/cloud-api)
