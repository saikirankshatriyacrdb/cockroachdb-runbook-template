# Procedure:  Release Upgrade and Downgrade

> Reviewed for CockroachDB v26.4 (December 2026).

### About this Procedure

This section supplements the documented [CockroachDB version upgrade](https://www.cockroachlabs.com/docs/stable/upgrade-cockroach-version) procedure with clarifications for topics that operators have raised with Cockroach Labs field engineers.

While the general outline of an upgrade procedure remains largely the same between releases, operators are strongly encouraged to check the documented guidance for *each* target release for possible release-specific actions, deprecated features, and backward-incompatible functionality changes.



### About CockroachDB Release Numbers

A CockroachDB version consists of three numbers and an optional suffix - [Y.R.P-S](https://www.cockroachlabs.com/docs/releases/index.html#release-naming). For example, `26.4.0`, `26.4.0-rc.1`

The leading two numbers taken together Y.R denote a CockroachDB major release. The major release version describes a stable, documented feature set.

The third number P denotes a patch (or maintenance) release. Patch releases include sets of fixes for software defects. Patch release numbers increment monotonously and indicate the stability level progression within a major version. Starting with some patch release number, Regular releases are promoted to a Long Term Support (LTS) series, indicating the highest level of expected release stability and performance (see [LTS](#long-term-support-lts-regular-release-designation) below).

A hyphen separated suffix `S` may be used for internal versioning purposes (not necessarily visible to users) and in previews. Production releases do not use a suffix in the version number. 



### CockroachDB Versions

There are two "version" contexts that operators should be versed in:

- **The version of CockroachDB software a node is running.** This is the version built into every CockroachDB node executable (binary). Under the normal operating conditions, the versions of the executable on all cluster nodes match exactly. However, during a limited period of time a cluster can be operated with different versions of CockroachDB node executables across the cluster nodes. This is an important aspect of the software design that enables upgrades without service interruptions, whereby individual nodes are upgraded one at a time in a rolling fashion. 
- **The version of on-disk format.** This is the format version of CockroachDB data and metadata stored in [Pebble](https://www.cockroachlabs.com/docs/stable/architecture/storage-layer.html#pebble) [SST](https://www.cockroachlabs.com/docs/stable/architecture/storage-layer.html#ssts) files. Under the normal operating conditions, the major versions of the node's executables matches the major version of the on-disk format. However, during a limited period of time, e.g. during a major release upgrade before the upgrade is finalized, a cluster can be operated with mismatching versions of CockroachDB node executables and the cluster's on-disk format version. This is another important aspect of the software design that enables upgrades without service interruptions.



##### CockroachDB Node Software Version

Operators can use either of the 3 methods to view the node's software version. Note that different cluster nodes may be running different version executables.

1) Via SQL interface:

```sql
-- the software version *of the node that the SQL client is connected to*

defaultdb> SELECT node_id, sql_address, build_tag FROM crdb_internal.gossip_nodes WHERE node_id = crdb_internal.node_id();
  node_id |   sql_address   | build_tag
----------+-----------------+------------
        2 | lexington:27002 | v22.1.12
(1 row)


-- the software versions of all nodes of the cluster

defaultdb> SELECT node_id, sql_address, build_tag FROM crdb_internal.gossip_nodes ORDER BY 1;                          
  node_id |   sql_address   | build_tag
----------+-----------------+------------
        1 | lexington:26257 | v21.2.17
        2 | lexington:27002 | v22.1.12
        3 | lexington:27003 | v21.2.17
(3 rows)
```



2. Via OS level (shell) command:

```shell
% cockroach version --build-tag
v22.1.12
```



3. Via CockroachDB Console

   ![](./res/overview.png)

   The software version is in the upper right area (next to the cluster id) of the "Overview" tab.



##### On-disk Data Format Version

The version of the current *cluster-wide* on-disk format is reported via the cluster setting `version`:

```sql
defaultdb> show cluster setting version;
  version
-----------
  21.1
```

> ✅ The cluster setting `version` is maintained by the database software. Users should not attempt to modify this setting with `set cluster setting`.



##### Versioning Design Highlights

- All CockroachDB software upgrades are "rollable", by design. This applies to major and patch release upgrades. This is possible because the software is designed to allow operations for a limited time with mis-matched versions of the executable (binary) and/or on-disk data format versions.

- Every CockroachDB node software executable is able to read and write the on-disk format version that matches its major version as well as the format of the major version(s) it can be [upgraded from](#supported-upgrade-paths). For example, v26.4 node software can operate a cluster whose cluster version is still 26.2 or 26.3 until the upgrade is finalized. 

- Different major versions of on-disk data format are *incompatible*. The on-disk format can be upgraded but can *not* be downgraded. This has a principled effect on available release [downgrade](#release-downgrade) options.

- During a major release finalization, a cluster may run a series of jobs to process *internal* on-disk format upgrades. This processing is automatic and requires no user intervention. During this time the `show cluster setting version` will be reporting a progression of applied internal on-disk format changes, with versions including hyphen separated suffixes.

- Cockroach Labs is enforcing the development practice of maintaining the on-disk format and inter-node communication protocols unchanged within the series of patch releases of a major version. The current practice stipulates, however, that it is permissible to break backwards-compatibility under extraordinary circumstances such as discovered security vulnerability with an extreme impact. Historically, there had been no case of backward incompatible patch releases. 



### Major Release Types

Prior to June 2024, only one type of CockroachDB major release was generally available at the cadence of two (2) releases per calendar year.

Starting with v24.2 (August 2024), the release cadence shifted from a 6 months cycle to a 3 months cycle and a new release type, called "Innovation" release, was introduced in addition to the previous release type that is now called "Regular". Regular and Innovation releases are interleaved: releases ending in `.2` and `.4` (e.g. v26.2, v26.4) are Regular, releases ending in `.1` and `.3` (e.g. v26.1, v26.3) are Innovation. See the [Release Support Policy](https://www.cockroachlabs.com/docs/releases/release-support-policy) for the authoritative and current rules.

As of December 2026, the latest Regular release is v26.4 (GA October 2026), and v26.3 is the latest Innovation release. Releases v26.2, v25.4, v25.2 and v24.3 are in LTS. Check the [releases page](https://www.cockroachlabs.com/docs/releases/) for the current list of supported releases.

Innovation releases are *optional*. They can be "skipped" over when upgrading from a Regular release.

Starting with v26.4, Regular releases ending in `.2` are also optional: each `.4` Regular release accepts a direct upgrade from the previous year's `.4` Regular release (for example, v26.4 → v27.4). This makes **one major upgrade per year** a supported minimum cadence.



##### Supported Upgrade Paths

Per the [Release Support Policy](https://www.cockroachlabs.com/docs/releases/release-support-policy) and the [upgrade documentation](https://www.cockroachlabs.com/docs/stable/upgrade-cockroach-version):

- A cluster can always be upgraded to the next major version.
- **From a Regular release**, you can upgrade to the next major version (an Innovation release), or skip that Innovation release and upgrade to the following Regular release.
- **From an Innovation release**, you can upgrade ***only to the next Regular*** release. Upgrading directly between two Innovation releases is not supported.
- **Annual `.4` → `.4` path.** Starting with v26.4, the `.4` Regular release of each year accepts a direct upgrade from the `.4` Regular release of the previous year (e.g. v26.4 → v27.4, v27.4 → v28.4). This is also an LTS-to-LTS path. Note:
  - It is not a general guarantee that any major version can be skipped. For example, v27.1 can not be upgraded directly to v27.4.
  - Reaching v26.4 itself still requires running v26.2 or v26.3 first.
  - Migrations for every skipped version run during finalization, so finalization may take roughly twice as long as a single-version upgrade.
  - Review the release notes for the target version *and* for every skipped version.

If the desired target version is not directly reachable from the current version, upgrade to an intermediate version first.



##### Long Term Support (LTS) Regular Release Designation

LTS designator indicates "the highest level of expected release stability and performance". Innovation releases do not have LTS releases. [[doc quotes](https://www.cockroachlabs.com/docs/releases/release-support-policy#regular-releases)].

A Regular release series starts with GA Support and is promoted to LTS "after the series demonstrates a continuously high level of stability and performance". Major versions prior to v23.1 do not have LTS releases.



##### Support Periods

| Release type | Maintenance Support ends | Assistance Support ends |
| --- | --- | --- |
| Regular (GA, non-LTS) | 365 days after the first production (`.0`) release | 180 days after Maintenance Support ends |
| Regular LTS | 365 days after the first LTS release | 365 days after Maintenance Support ends |
| Innovation | 180 days after the first production release | No Assistance Support period |

CockroachDB Cloud deployments follow a separate Cloud support and upgrade policy. See [offerings](../offerings.md) for the current deployment options.



##### FAQ

Q1: *Prior to the introduction of Innovation major releases, we were required to upgrade to a new major release 2 times per year.  With the new quarterly cadence of major releases, will we be required to upgrade more frequently than 2 times per year?*

A1: No. Customers who elect to stay on Regular releases can skip Innovation releases entirely. Starting with v26.4, customers can also adopt the annual `.4` → `.4` path and upgrade only once per year (e.g. v26.4 → v27.4).

Q2: *[Maintenance support period](https://www.cockroachlabs.com/docs/releases/release-support-policy#support-phases) for Regular Long Term Support (LTS) releases is 1 year. Does it mean we are required to upgrade to a new major release only 1 time per year if we use LTS?*

A2: Starting with v26.4, yes, this is possible via the annual `.4` → `.4` path. For example, a cluster on v26.4 LTS can upgrade directly to v27.4 (and optionally wait for v27.4 to reach LTS). The `.2` Regular releases remain an optional stop between two `.4` releases.

Q3: *If we decide to upgrade to an Innovation release, will we have to do more major version upgrades per year?*

A3: Yes. Innovation release customers must plan to upgrade to the next Regular release and can only upgrade from the previous Regular release. Upgrading to an Innovation release adds a major version upgrade compared to staying on Regular releases.

Q4: *Can I install Innovation release in production?*

A4: Yes. Note, however, that Innovation releases do not have an [Assistance Support period](https://www.cockroachlabs.com/docs/releases/release-support-policy#support-phases) and Maintenance support period is only 180 days. Innovation release customers are expected to upgrade to the next Regular major release when it's available.




### Release Upgrade

For procedural guidance, follow the [doc](https://www.cockroachlabs.com/docs/stable/upgrade-cockroach-version) as *the* reference.

Before a major upgrade, ensure the cluster has a valid license key (see [License Management](./license-management.md)), that the previous major upgrade was [finalized](#finalizing-a-major-release-upgrade), and that the target version is reachable via a [supported upgrade path](#supported-upgrade-paths).



##### Considerations for Production Deployment's Release Version

> Considerations is this section are only for routine, planned software upgrades. Updates due to required new functionality or critical fixes are obviously driven by other considerations not discussed herein.

A database software version update requires planning, QA efforts, and IT operations time to apply the update. A common practice within IT organizations is to *minimize the number of software updates* while always running a [supported release](https://www.cockroachlabs.com/docs/releases/release-support-policy.html#current-supported-releases).

A new major version of CockroachDB is released about *every 3 months*, alternating Regular and Innovation releases. Only the [supported upgrade paths](#supported-upgrade-paths) can be used: Innovation releases can be skipped, and starting with v26.4 the annual `.4` → `.4` path allows skipping the `.2` Regular release as well. Any other "leaping over" a major version is not possible.

To maintain supportability of the CockroachDB software, an operator at the minimum has to stay on a [supported release](https://www.cockroachlabs.com/docs/releases/release-support-policy), which, starting with v26.4, is achievable with one major upgrade per year.

Within a major release, the patch release numbers increment monotonously and indicate the stability level progression. In most cases, the most recent patch version within a series is the best choice for a production deployment.

*For risk averse operators*, the following may be practical:

- Only consider upgrading to Regular major releases that have been promoted to LTS status.
- Adopt the minimal cadence of major version updates - starting with v26.4, one upgrade per year via the annual `.4` → `.4` path (e.g. v26.4 LTS → v27.4 LTS).
- Stay one major release behind. When a new `.4` Regular major version is released, it's generally the time to upgrade to the latest LTS patch release of the previous `.4` (or plan the move to the new `.4` once it reaches LTS).
- There should be no need to make repeated patch upgrades as long as no defect affecting operations is discovered.
- Determine the earliest patch release candidate that is sufficiently hardened for a production deployment. For recent Regular releases, risk-averse operators can wait until a Regular release is promoted to LTS status, then select a patch release from the LTS series. For releases prior to v23.1 (which have no LTS releases), choosing a patch release isn't an "exact science" but a good faith, educated guess. The Release Notes published in the doc for each patch release include the list of bug fixes that an operator can track. A shrinking list  of bug fixes for a couple of consecutive patch releases  and a perceived "blast radius" of fixed bugs may serve as a gauge of release's stability. Historically, after 5-7 patch releases, the major release is sufficiently hardened for a production deployment and the operator can plan the QA cycle in staging. Lock a production deployment candidate by downloading the latest patch release shortly prior to starting the release validation in QA.
- In summary, this rule of thumb may work well: "use the latest LTS (hardened) patch release of the previous Regular major version".



### Release Downgrade

If a new release upgrade causes operational problems, an operator can undo (downgrade, called "roll back" in the current docs) a patch release upgrade or an *unfinalized* major release upgrade. Rollbacks do not require finalization.



##### Patch Release Downgrade

Patch releases are backward-compatible improvements within major versions of CockroachDB. On-disk data format does not change between patch releases.

Operators can update (downgrade or upgrade) the patch release version by "rolling the cluster" and replacing the node executable (binary) with any prior or future patch release within the same major release. There is no finalization during patch release updates.



##### Major Release Downgrade

*Before* a major release upgrade *is finalized*, the on-disk data format doesn't change, i.e. it matches the previous major version. This means that a major version downgrade (before the cluster was finalized) is the same procedure as a [*patch* release downgrade](#patch-release-downgrade). The operator would "roll the cluster" and revert all node executables to the previous major version.

However, if a major cluster upgrade *has been finalized*, the on-disk data format is upgraded and the cluster can *NOT* be downgraded to any previous major release version. The only available path to revert to the prior major version is restoring a cluster backup to a cluster running the previous version.

> ✅ Auto-finalization is enabled by default. Unless it is disabled *before* the upgrade, a major upgrade finalizes automatically once all nodes run the new binary, and it can then no longer be rolled back.

A risk averse operator would plan precautionary steps and maximize the opportunity for a version downgrade in case a major release upgrade exposed an unexpected issue:

- Always [disable auto-finalization](https://www.cockroachlabs.com/docs/stable/upgrade-cockroach-version#disable-auto-finalization). The recommended method (v23.2+) is the cluster setting `cluster.auto_upgrade.enabled`, which only needs to be set once and applies to all future major upgrades:

  ```sql
  SET CLUSTER SETTING cluster.auto_upgrade.enabled = false;
  ```

  The legacy method, still supported, is to set `cluster.preserve_downgrade_option` to the *current* (pre-upgrade) major version before each upgrade, e.g. `SET CLUSTER SETTING cluster.preserve_downgrade_option = '26.2';`, and reset it to finalize. Either setting prevents automatic finalization.

- After the executables (binaries) on all nodes of the cluster have been upgraded, operate the cluster for a small number of days to gain confidence in the new release. [Manually finalize](https://www.cockroachlabs.com/docs/stable/upgrade-cockroach-version#finalize-a-major-version-upgrade-manually) the upgrade when the upgrade is perceived successful.
- Take a full cluster backup immediately prior to manually finalizing the upgrade. This will provide a restore savepoint should a disruptive issue be discovered after the cluster is finalized.



### Finalizing a Major Release Upgrade

A major upgrade should not be left un-finalized for an extended period of time, beyond a small number of days necessary to gain confidence in the new release.

To check whether or not a major release has been finalized, run the following query:

```sql
SELECT count(*) = 0 AS last_upgrade_is_finalized
FROM crdb_internal.kv_node_status WHERE server_version != (SELECT version FROM [show cluster setting version]);
```

If the query returns `true` - the last major upgrade has been finalized. If `false` - the upgrade is in an un-finalized state which may require an operator's action.

> **TODO (verify):** confirm the `crdb_internal.kv_node_status.server_version` column and the query above on v26.4. The documented check is to run `SHOW CLUSTER SETTING version;` and confirm it matches the major version of the binaries on all nodes (DB Console **Node List** shows each node's version).

To finalize manually (when auto-finalization is disabled), set the cluster version to the new major version, for example:

```sql
SET CLUSTER SETTING version = '26.4';
```

If `cluster.preserve_downgrade_option` was used instead, finalize by resetting it:

```sql
RESET CLUSTER SETTING cluster.preserve_downgrade_option;
```

Notes on finalization in current versions:

- Finalization runs internal migration jobs, visible on the DB Console Jobs page. It can take as long as the longest-running schema change. After an annual `.4` → `.4` upgrade it may take roughly twice as long.
- If there are `DEAD` and non-decommissioned nodes in the cluster, the upgrade can not be finalized. Finish [decommissioning](./node-remove.md) such nodes first.
- Clusters with an Enterprise Free or Enterprise Trial license must have `diagnostics.reporting.enabled = true` (telemetry) to finalize a major upgrade. See [License Management](./license-management.md).
- A full cluster restore can not be run on a cluster in a mixed-version (un-finalized) state.



### FAQ

**Q:**  We upgraded our cluster from `21.2.15` to `22.1.9`. The DB Console now shows version `22.1.9`, however the `show cluster setting version` displays `21.2-20`. Please explain the difference.

**A:**  This is a [difference between the versions](#cockroachdb-versions) of an executable (binary) and on-disk data format. Until a major release upgrade is finalized, these [versions may not match](#versioning-design-highlights). They will match after the upgrade is [finalized](https://www.cockroachlabs.com/docs/stable/upgrade-cockroach-version#finalize-a-major-version-upgrade-manually).



**Q:**  How do we interpret the result of `show cluster setting version` returning `21.1-1112`?

```
defaultdb> show cluster setting version;
   version
-------------
  21.1-1112
(1 row)
```

A repeated call returns `21.1-1126`, i.e. the version is changing over time. We upgraded to `21.2.15` and expect the cluster setting `version` to show `21.2`. Seeing `21.1-XXXX` is confusing. 

**A:**  You are observing a major version upgrade finalization going through *internal* on-disk format upgrades. This is an online background operation and requires no operator intervention. You can observe the progress details on the Jobs page in DB Console or with `show jobs`.

Major releases may include new features that require a change in the *metadata* format. When upgrade is finalized, the cluster setting `version` shows the matching major release number. In your case it will be `21.2`. At that point all features in the new release (`21.2`) are available to database users.

