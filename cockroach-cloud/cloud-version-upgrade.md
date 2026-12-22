# CockroachDB Cloud — CockroachDB Version Upgrade

> Reviewed for CockroachDB v26.4 (December 2026).

> **Plan applicability**
>
> | Plan | Patch upgrades | Major upgrades | Innovation releases | Rollback |
> |---|---|---|---|---|
> | **Basic** | Automatic | Automatic (Regular releases only), finalized immediately | Not available | Not supported |
> | **Standard** | Automatic | Automatic by default (to the `.1` patch of the new version, finalized immediately). Can be switched to **Manual upgrades**; clusters not upgraded before end of support are upgraded automatically | Not available | Only for manual upgrades, within ~72 hours |
> | **Advanced** (incl. BYOC) | Automatic, within an optional weekly 6-hour maintenance window; can be deferred 30, 60 or 90 days | Customer-initiated | Optional (can be skipped) | Within ~72 hours, before finalization |
>
> Existing CockroachDB Cloud organizations use the Basic / Standard / Advanced plans. New organizations use **Cockroach Continuum Cloud** (*Standard* and *Mission Critical* editions; the Continuum "Standard" edition is not the "CockroachDB Standard" plan).
>
> **TODO (verify):** Confirm the upgrade policy for Continuum editions on [docs.cockroachlabs.com/docs/continuum/](https://docs.cockroachlabs.com/docs/continuum/).

<div style="margin-bottom: 50px;"></div>


## Overview

This runbook covers CockroachDB version upgrades in CockroachDB Cloud. Unlike self-hosted deployments — where operators manage binary downloads, rolling restarts, and finalization — **CockroachDB Cloud handles all node-level upgrade mechanics**. The operator's responsibilities are:

1. Reviewing release notes for breaking changes and application impact
2. Scheduling patch upgrades (Advanced maintenance window / deferral) and initiating major upgrades (Advanced, or Standard with manual upgrades) via Cloud Console or Cloud API
3. Monitoring the upgrade and verifying application health
4. Optionally finalizing the upgrade early, or rolling it back, within the ~72-hour window (major versions only; otherwise finalization is automatic)

Upgrades of multi-node clusters are performed as rolling upgrades — nodes are upgraded one at a time, maintaining cluster availability throughout. Single-node clusters are briefly unavailable.

<div style="margin-bottom: 50px;"></div>


## Concepts & Definitions

| Term | Definition |
|---|---|
| **Major Release** | A release with a new YY.R version number (e.g., 26.2 → 26.4). Introduces new features and may include backward-incompatible changes. Requires finalization. |
| **Patch Release** | A release with a new P number (e.g., 26.4.1 → 26.4.2). Bug fixes only. No finalization required. Auto-applied in Cloud. |
| **Innovation Release** | The `.1` and `.3` releases each year (e.g., v26.3). Optional; available only on Advanced; supported for 6 months; can only be upgraded to the next Regular release. |
| **Regular Release** | The `.2` and `.4` releases each year (e.g., v26.2, v26.4). Required within their support period. Some become LTS releases. |
| **Finalization** | The step that permanently upgrades the on-disk data format to the new major version. Prevents downgrade after this point. |
| **Auto-Upgrade** | Cockroach Labs automatically applies patch releases on all plans (and major releases on Basic, and on Standard unless manual upgrades are enabled). |
| **Maintenance Window** | Advanced only: a weekly 6-hour window (UTC) for patch upgrades, with optional **Delay patch upgrades** of 30, 60 or 90 days. Critical security/stability maintenance may occur outside it. |
| **Mixed-Version State** | The temporary state during a rolling upgrade when some nodes run the new version and others run the old version. |
| **Cluster Version** | The logical version at which the cluster is operating, distinct from individual node binary versions. |

<div style="margin-bottom: 50px;"></div>


## Release Cadence

```
Regular Releases:     YY.2, YY.4     — 2× per year, required (e.g. v26.2 LTS, v26.4)
Innovation Releases:  YY.1, YY.3     — 2× per year, optional, Advanced only (e.g. v26.3, v27.1)
Patch Releases:       YY.R.1, ...    — Bug fixes, auto-applied in Cloud
```

As of December 2026: latest Regular release is **v26.4** (GA 2026-10-26); v26.3 is an Innovation release; LTS releases are v26.2, v25.4, v25.2 and v24.3; v27.1 (Innovation) is upcoming. Check the [release notes](https://docs.cockroachlabs.com/docs/releases/) for current versions.

**Upgrade path rules (Advanced):**
- Regular → next Regular: allowed
- Regular → next Innovation: allowed
- Innovation → next Regular: allowed
- Innovation → next Innovation: **NOT allowed**
- Starting with v26.4: a `.4` release → next year's `.4` release directly (finalization takes roughly twice as long)
- Downgrade after finalization: **NOT possible**

Basic and Standard clusters only receive Regular releases. To hide Innovation releases from an Advanced organization entirely, contact Support.

<div style="margin-bottom: 50px;"></div>


## Pre-Upgrade Checklist

### Review Release Notes

- Read the [CockroachDB Release Notes](https://www.cockroachlabs.com/docs/releases/) for the target version
- Identify any **backward-incompatible changes** affecting your SQL, drivers, or ORMs
- Review **deprecated features** that may be removed in the target version
- Check **new reserved keywords** — verify none conflict with existing table/column names
- Review any **cluster setting changes** — defaults that may change behavior
- Validate **driver/ORM compatibility** with the target version (especially pgwire protocol changes)

### Application & Schema Readiness

- SQL-level tests run against the target version in a non-production environment
- Application smoke tests designed and ready to execute post-upgrade
- Any required schema changes (for deprecated syntax or removed features) applied and tested
- Connection pooling and retry logic reviewed — rolling upgrades cause brief per-node disruptions

### Cluster Health

- All nodes **Live** in Cloud Console
- Zero underreplicated ranges
- No active restore jobs
- No active schema change jobs:
  ```sql
  SELECT job_id, job_type, status, description FROM [SHOW JOBS]
  WHERE job_type = 'SCHEMA CHANGE' AND status = 'running';
  ```
- Managed backup completed successfully within the last 24 hours

<div style="margin-bottom: 20px;"></div>

> Do not proceed if any nodes are down, underreplicated ranges exist, or a restore is in progress.

<div style="margin-bottom: 50px;"></div>

## Upgrade Procedure

### Patch Release Upgrades

Patch releases are **automatically applied** by Cockroach Labs on all Cloud plans. No operator action is required. Without a maintenance window, Advanced clusters are patched as soon as patches are available.

To **schedule and defer patch upgrades** (Advanced only; Cluster Admin or Cluster Operator role):
1. On the cluster **Overview** page, click **Settings** to open the **Cluster settings** panel.
2. Click **Edit** next to **Maintenance window**.
3. Pick a **Day** and a **Start of window** (UTC). The window lasts 6 hours.
4. Optionally set **Delay patch upgrades** to **On** and pick 30, 60 or 90 days. Recommended for production, so that dev/test clusters receive patches first.

The same settings are available with the Cloud API (`/api/v1/clusters/{cluster_id}/maintenance-window`, `/api/v1/clusters/{cluster_id}/version-deferral`) and the `ccloud cluster maintenance` and `ccloud cluster version-deferral` commands.

> **TODO (verify):** The original template described a manual "apply a patch release on demand" flow. This is not described in the current Cloud docs; verify before relying on it.

### Major Release Upgrades

On **Advanced** (and **Standard** with **Manual upgrades** turned on), major releases are operator-initiated. On Standard, manual upgrades are enabled on the **Overview** page → **Settings** → **Edit** next to **Manual upgrades** → **on** → **Apply**. On Basic (and Standard by default) major upgrades are automatic; skip to [Post-Upgrade Verification](#post-upgrade-verification).

#### Step 1: Initiate the Upgrade

**Via Cloud Console:**
1. On the **Clusters** page, find the cluster (the **Version** column shows its current version).
2. Open the three-dots **Actions** menu and select **Upgrade major version**. The latest Regular release is selected by default when more than one target is available.
3. Review the release notes for the target version and any version you skip.
4. Select the version if needed and click **Start upgrade**. The **Version** column shows **Upgrading**.
5. Cockroach Labs begins a rolling upgrade — one node at a time, in each region.

**Via Cloud API:**
```bash
# Check that an upgrade is available (upgrade_status = UPGRADE_AVAILABLE)
curl -X GET \
  "https://cockroachlabs.cloud/api/v1/clusters/${CLUSTER_ID}" \
  -H "Authorization: Bearer ${CRDB_API_KEY}" | jq '.upgrade_status, .cockroach_version'

# List versions that are valid upgrade targets
curl -X GET \
  "https://cockroachlabs.cloud/api/v1/cluster-versions" \
  -H "Authorization: Bearer ${CRDB_API_KEY}"

# Initiate upgrade: PATCH the desired major version into cockroach_version
curl -X PATCH \
  "https://cockroachlabs.cloud/api/v1/clusters/${CLUSTER_ID}" \
  -H "Authorization: Bearer ${CRDB_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"cockroach_version": "v26.4"}'
```

Version operations cannot be combined with other updates in the same request. `ccloud cluster versions` lists versions and allowed upgrades, but `ccloud` has no command to start an upgrade.

#### Step 2: Monitor the Rolling Upgrade

The rolling upgrade typically takes **10–30 minutes** for small clusters. Allow more time for larger clusters or multi-region deployments.


**Cloud Console:** 

Monitor the **Version** column and cluster **Overview** page while each node is restarted on the new version. The API `upgrade_status` shows `MAJOR_UPGRADE_RUNNING`, then `PENDING_FINALIZATION`.

**Application monitoring during upgrade:**
- Brief per-node connection disruption is expected as each node restarts
- Connection pools with retry logic will handle this transparently
- Monitor application error rates and latency for anomalies

#### Step 3: Validate Post-Upgrade (Before Finalization)

After all nodes are on the new version, the cluster shows **pending finalization**. It is finalized automatically after approximately **72 hours**. During this window, rollback is still possible.

```sql
-- Confirm all nodes are on the new version
SELECT node_id, build_tag
FROM information_schema.crdb_nodes
ORDER BY node_id;

-- Confirm cluster version has advanced (but not yet finalized)
SHOW CLUSTER SETTING version;

-- Check for any job failures during upgrade
SELECT job_id, job_type, status, error
FROM [SHOW JOBS]
WHERE finished > now() - interval '2 hours'
  AND status = 'failed';
```

**Application validation:**
- Run application smoke tests
- Verify all critical queries execute correctly
- Verify changefeed jobs resumed and are running (if applicable)
- Verify scheduled backup ran successfully on new version

#### Step 4: Finalize the Upgrade

> **Finalization is irreversible.** After finalizing, the cluster cannot be rolled back to the previous major version. Ensure all validation steps above have passed before proceeding. If you take no action, finalization happens automatically after ~72 hours.

**Via Cloud Console (to finalize early):**
1. Open the cluster's **Cluster Details** page
2. Click **Finalize**
3. CockroachDB runs internal migration jobs (named `{major-version}-{migration-id}`) that you can watch on the **Jobs** page
4. Finalization duration depends on cluster size; a `.4` → next `.4` upgrade takes roughly twice as long

**Via Cloud API:**
```bash
curl -X PATCH \
  "https://cockroachlabs.cloud/api/v1/clusters/${CLUSTER_ID}" \
  -H "Authorization: Bearer ${CRDB_API_KEY}" \
  -H "Content-Type: application/json" \
  -d '{"upgrade_status": "FINALIZED"}'
```



<div style="margin-bottom: 50px;"></div>


## Post-Upgrade Verification


**Cloud Console checks:**
- All nodes show `LIVE` status
- Version shown in Cluster Overview matches target version
- No alerts fired during or after upgrade
- Managed backup completed on new version
- Application smoke tests all passing

<div style="margin-bottom: 50px;"></div>


## Roll Back (Before Finalization Only)

If issues are found after the rolling upgrade but **before finalization** (Advanced, or Standard with manual upgrades):

1. Open the cluster's **Cluster Details** page and click **Roll back** (or PATCH `{"upgrade_status": "ROLLBACK_RUNNING"}`, or PATCH the previous version into `cockroach_version`, via the Cloud API)
2. Nodes revert one at a time to the latest patch of the previous major version
3. Document the issue and contact Cockroach Labs Support before re-attempting the upgrade

> Rollback is not available after finalization, for automatic upgrades on Basic/Standard, or on Basic at all. If a critical issue is found post-finalization, [open a support ticket](https://support.cockroachlabs.com/hc/requests/new).

<div style="margin-bottom: 50px;"></div>


## Upgrade Timing Guidance

| Upgrade Type | Suggested Timing |
|---|---|
| Patch release | Auto-applied; on Advanced, set a maintenance window in a low-traffic period and defer production patches so dev/test is patched first |
| Major release (Advanced / manual Standard) | During a low-traffic window; schedule 1–2 hours. Regular releases must be applied before end of support (reminder sent ≥30 days before) |
| Major release finalization | Automatic after ~72 hours; finalize earlier only after validation is complete |

<div style="margin-bottom: 50px;"></div>

## Troubleshooting

| Symptom | Likely Cause | Action |
|---|---|---|
| Upgrade stuck >60 min | Node failing to restart; cloud provider issue | Check Cloud Console status; [contact Cockroach Labs Support](https://support.cockroachlabs.com/hc/requests/new) |
| Application errors during rolling upgrade | Missing connection retry logic | Add exponential backoff and retry to connection pool configuration |
| Changefeed paused post-upgrade | Coordinator node restarted | Check `SHOW CHANGEFEED JOBS`; resume with `RESUME JOB <job_id>` |
| Schema change jobs failed during upgrade | Incompatibility with new version | Review error in `SHOW JOBS`; contact support |
| Finalization jobs stuck | Large data volume or internal migration issue | Monitor; contact Cockroach Labs Support if stuck >1 hour |
| Queries returning errors after upgrade | Breaking change in SQL behavior | Review release notes for behavioral changes; update application queries |

<div style="margin-bottom: 50px;"></div>


## Related Resources

- [CockroachDB Release Notes](https://docs.cockroachlabs.com/docs/releases/)
- [Release Support Policy](https://docs.cockroachlabs.com/docs/releases/release-support-policy)
- [CockroachDB Cloud Support and Upgrade Policy](https://docs.cockroachlabs.com/docs/cockroachcloud/upgrade-policy)
- [Upgrade a Cluster in CockroachDB Cloud](https://docs.cockroachlabs.com/docs/cockroachcloud/upgrade-cockroach-version)
- [Set a Maintenance Window (Advanced)](https://docs.cockroachlabs.com/docs/cockroachcloud/advanced-cluster-management#set-a-maintenance-window)
- [Manage Cluster Upgrades (Standard)](https://docs.cockroachlabs.com/docs/cockroachcloud/cluster-management#manage-cluster-upgrades)
- [Use the CockroachDB Cloud API](https://docs.cockroachlabs.com/docs/cockroachcloud/cloud-api)
- [Changefeed Management Runbook](../routine-maintenance/changefeed-management.md)
