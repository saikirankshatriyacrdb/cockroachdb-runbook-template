# CockroachDB Cloud — Add Node(s)

> Reviewed for CockroachDB v26.4 (December 2026).

> **Plan applicability**
>
> | Plan | How capacity is added |
> |---|---|
> | **CockroachDB Advanced** (incl. BYOC) | Add nodes per region, increase compute per node, or add a region. This runbook applies in full. |
> | **CockroachDB Standard** | No node management. Increase the cluster-wide **provisioned vCPU** capacity (min 2 vCPU, max 200 vCPU; 4–8 vCPU suggested for production). Storage is allocated on demand. |
> | **CockroachDB Basic** | No node or capacity management; usage-based (Request Units). To get provisioned capacity, [change the plan to Standard](https://docs.cockroachlabs.com/docs/cockroachcloud/change-plan-between-basic-and-standard). |
>
> Existing CockroachDB Cloud organizations use the Basic / Standard / Advanced plans. New organizations use **Cockroach Continuum Cloud**, which offers the *Standard* and *Mission Critical* editions (the Continuum "Standard" edition is not the same thing as the "CockroachDB Standard" plan). Steps below are written for the Basic / Standard / Advanced plans.
>
> **TODO (verify):** Confirm the equivalent scaling steps for Continuum editions on [docs.cockroachlabs.com/docs/continuum/](https://docs.cockroachlabs.com/docs/continuum/cluster-management) before using this runbook in a Continuum organization.


### Overview

This runbook covers the procedure for adding nodes to an existing CockroachDB Cloud cluster. In CockroachDB Cloud, node management is performed through the Cloud Console, Cloud API, or the Terraform provider — there is no manual binary deployment, systemd configuration, or OS-level work required.

<div style="margin-bottom: 50px;"></div>

### Concepts & Definitions

| Term | Definition |
|---|---|
| **Node** | A single CockroachDB instance within a cluster. In Advanced, nodes are added per region. |
| **Replica Rebalancing** | Automatic process by which CockroachDB redistributes range replicas across newly added nodes. This generates inter-node network traffic and takes time proportional to data volume. |
| **Leaseholder** | The replica responsible for serving reads and coordinating writes for a given range. Rebalances after node addition. |
| **Cloud Console** | The CockroachDB Cloud web UI at cockroachlabs.cloud |
| **Cloud API** | REST API (`https://cockroachlabs.cloud/api/v1/...`) for programmatic cluster management. Requires a service account API key. |
| **ccloud CLI** | Command-line client for CockroachDB Cloud. It can create, list and inspect clusters, but it has no command to change node count after creation; use the Console, Cloud API, or Terraform. |

<div style="margin-bottom: 50px;"></div>

### When to Add Nodes

- CPU utilization per node consistently exceeds **70–80%** over a sustained period (Cloud Console → **Monitoring** → **Metrics**; on Advanced, metric `sys.cpu.combined.percent-normalized`)
- p99 SQL response time is increasing and correlated with CPU saturation
- Storage per node is approaching 60% and expanding per-node storage is not sufficient or not preferred (do not add nodes when disks are nearly full; rebalancing can make disk pressure worse, so increase **Storage per node** first)
- Node size is already at 16 vCPU (the docs suggest growing compute per node up to 16 vCPU before adding nodes)
- Anticipated workload growth (pre-provisioning before a traffic event)
- Adding a new cloud region to an Advanced multi-region cluster

### Prerequisites

- Cluster health confirmed — all nodes live, no active incidents
- Operator has Cluster Admin role in the CockroachDB Cloud organization
- No active backup or restore jobs running on the cluster
- Reason for scaling documented (capacity review, incident response, planned growth)
- Target node count determined and approved
- Change management ticket created and approved (if required by org policy)
- Application team notified — no downtime expected, but latency may briefly fluctuate during replica rebalancing

<div style="margin-bottom: 50px;"></div>

## Pre-Procedure Health Check

Run the following SQL against the cluster before initiating changes:

```sql
-- Confirm all nodes are live (requires the VIEWCLUSTERMETADATA privilege)
SELECT node_id, address, region, is_live, membership, draining, range_count, lease_count
FROM information_schema.crdb_nodes
ORDER BY node_id;

-- Check for any active schema changes, backups, or restores
SELECT job_id, job_type, status, description
FROM [SHOW JOBS]
WHERE job_type IN ('SCHEMA CHANGE', 'BACKUP', 'RESTORE', 'IMPORT')
  AND status = 'running';
```

Check under-replicated ranges (should be 0) with the `ranges.underreplicated` metric (Cloud Console **Metrics** → **Custom** chart, or your exported metrics).

> In v26.4, most `crdb_internal` tables (for example `kv_node_status`, `ranges`) are not supported for production use and are blocked unless `allow_unsafe_internals` is enabled. Prefer `information_schema.crdb_nodes`, `SHOW JOBS`, and metrics. See [crdb_internal](https://docs.cockroachlabs.com/docs/stable/crdb-internal).

Do not proceed if any nodes are down, underreplicated ranges exist, or a restore is in progress.

<div style="margin-bottom: 50px;"></div>

## Procedure

### Option A: Cloud Console (Recommended for manual operations)

1. Navigate to [cockroachlabs.cloud](https://cockroachlabs.cloud) and select your cluster from the **Clusters** page.
2. Open the three-dots **Actions** menu and choose **Edit cluster** (on Advanced you can also click **Settings** on the **Overview** page, then **Edit** next to **Regions**).
3. **For Advanced clusters:**
   - On the **Regions** page, choose the new node count for each region from the **Nodes** dropdown.
   - To add a new region: click **Add a region**, select the region, and set its node count.
   - To grow node size instead, click **Next: Capacity** and change **Compute per node** (and **Storage per node** if needed).
4. **For Standard clusters:**
   - Click **Next: Capacity** and increase the provisioned vCPU capacity. Capacity can be increased at any time.
5. Review the updated cost estimate in the sidebar.
6. Click **Next: Capacity** (if not already there), then **Update cluster**.
7. Monitor progress on the cluster **Overview** page until all new nodes are live.

<div style="margin-bottom: 50px;"></div>

### Option B: Cloud API

```bash
# View current cluster configuration
curl -X GET \
  "https://cockroachlabs.cloud/api/v1/clusters/${CLUSTER_ID}" \
  -H "Authorization: Bearer ${CRDB_API_KEY}"

# Scale node count in a region (Advanced). Keys are cloud provider region codes; values are node counts.
curl -X PATCH \
  "https://cockroachlabs.cloud/api/v1/clusters/${CLUSTER_ID}" \
  -H "Authorization: Bearer ${CRDB_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "dedicated": {
      "region_nodes": { "us-east-1": 5 }
    }
  }'

# Increase provisioned vCPU capacity (Standard; the API object is still named "serverless")
curl -X PATCH \
  "https://cockroachlabs.cloud/api/v1/clusters/${CLUSTER_ID}" \
  -H "Authorization: Bearer ${CRDB_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{
    "serverless": {
      "usage_limits": { "provisioned_virtual_cpus": "8" }
    }
  }'

# Poll operation status
curl -X GET \
  "https://cockroachlabs.cloud/api/v1/clusters/${CLUSTER_ID}" \
  -H "Authorization: Bearer ${CRDB_API_KEY}" \
  | jq '.state'

# List nodes and their status (Advanced)
curl -X GET \
  "https://cockroachlabs.cloud/api/v1/clusters/${CLUSTER_ID}/nodes" \
  -H "Authorization: Bearer ${CRDB_API_KEY}"
```

The API key belongs to a service account with the Cluster Admin or Cluster Operator role.

### Option C: Terraform

If the cluster is managed with the [`cockroachdb/cockroach` Terraform provider](https://registry.terraform.io/providers/cockroachdb/cockroach/latest), change `node_count` in the `regions` block (Advanced) of the `cockroach_cluster` resource, then run `terraform plan` and `terraform apply`. Do not mix Console/API changes with Terraform-managed clusters, or Terraform will try to revert them on the next apply.

> **TODO (verify):** The Advanced Terraform guide documents `regions = [{ name, node_count }]` at creation time; it does not explicitly document scaling by editing `node_count`. Confirm with a `terraform plan` before applying.

<div style="margin-bottom: 50px;"></div>


## Post-Procedure Verification

Allow **15–30 minutes** after the Cloud Console shows nodes as `LIVE` for replica rebalancing to complete. For large clusters (>1 TB), allow more time.


**Cloud Console checks:**
- All new nodes show as live on the cluster **Overview** page
- No under-replicated ranges (`ranges.underreplicated` = 0)
- Replica and lease counts are balancing across nodes (`range_count`, `lease_count` in `information_schema.crdb_nodes`)
- CPU utilization on existing nodes is trending down as rebalancing completes
- SQL p99 latency has returned to baseline
- No new alerts have fired

<div style="margin-bottom: 50px;"></div>

## Rollback

CockroachDB Cloud does not provide instant rollback of node additions. To reverse:

1. Follow the [Remove Node(s) Runbook](../cockroach-cloud/cloud-remove-nodes.md) runbook to scale back down.
2. Nodes that received replicas will trigger a rebalancing cycle during removal — allow time for completion.
3. Do not reduce below the original node count while any ranges are underreplicated.
4. Minimum 3 nodes per region must be maintained for production. A multi-node cluster cannot be scaled down to a single node.
5. On Standard, vCPU capacity can be decreased only **three times within a 7-day period**.

<div style="margin-bottom: 50px;"></div>

## Troubleshooting

| Symptom | Likely Cause | Action |
|---|---|---|
| New node not live after >30 min | Cloud provider resource availability | Open support ticket with Cockroach Labs |
| Replica count on new node stays at 0 | Rebalancing not yet started | Wait 10–15 min; check `range_count` in `information_schema.crdb_nodes` |
| Latency spike during rebalancing | Increased inter-node traffic | Expected; monitor and wait for stabilization |
| Underreplicated ranges not clearing | Node failure during rebalancing | Check node status; contact support if nodes are not recovering |

<div style="margin-bottom: 50px;"></div>

## Related Resources

- [Manage Your Advanced Cluster](https://docs.cockroachlabs.com/docs/cockroachcloud/advanced-cluster-management)
- [Manage a CockroachDB Standard Cluster](https://docs.cockroachlabs.com/docs/cockroachcloud/cluster-management)
- [Plan a CockroachDB Standard Cluster](https://docs.cockroachlabs.com/docs/cockroachcloud/plan-your-cluster)
- [Use the CockroachDB Cloud API](https://docs.cockroachlabs.com/docs/cockroachcloud/cloud-api)
- [ccloud CLI Command Reference](https://docs.cockroachlabs.com/docs/cockroachcloud/ccloud-reference)
- [Terraform Provider — CockroachDB Cloud](https://registry.terraform.io/providers/cockroachdb/cockroach/latest)
- [Remove Nodes Runbook](./cloud-remove-nodes.md)
