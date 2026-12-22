# Procedure:  License Management

> Reviewed for CockroachDB v26.4 (December 2026).

### About this Procedure

Since v24.3, CockroachDB self-hosted is distributed under the CockroachDB Software License. Every self-hosted cluster with more than one node needs a license key: Enterprise, Enterprise Free, or Enterprise Trial. All features, including incremental, encrypted, locality-aware and scheduled backups and changefeeds to sinks, are available on any licensed cluster. There is no longer a separate "core" vs. "enterprise" feature set.

This procedure covers how to check, obtain, apply, monitor and renew a license key on a self-hosted cluster. CockroachDB Cloud deployments get a license automatically and do not need this procedure. On Basic and Standard plans, `enterprise.license` is read-only. See [offerings](../offerings.md) for current deployment options.

The [Licensing FAQs](https://www.cockroachlabs.com/docs/stable/licensing-faqs) are *the* reference for this procedure.

> ✅  Prior to initiating any routine maintenance procedure, including this one, run the pre-requisite [cluster health check](./maintenance-pre-check.md) !



### License Types

| License | Term | Telemetry required | Notes |
| --- | --- | --- | --- |
| Enterprise | Annual or as negotiated | No | Paid. Includes all features. Typed as Production, Pre-production or Development. Obtained via Cockroach Labs Sales. |
| Enterprise Free | Annual renewal | Yes | Same features as Enterprise, for businesses with under $10M annual revenue (including parent companies and affiliates). Government entities do not qualify. |
| Enterprise Trial | 30 days | Yes | Self-service. Can be applied to a given cluster only once. At most one Trial license can be created per day. |

Single-node clusters (`cockroach start-single-node`, `cockroach demo`) do not need a license key and are not throttled.



### Throttling Behavior

When a cluster is throttled, the number of concurrent open SQL transactions is limited to 5.

| Condition | Throttled after |
| --- | --- |
| No license key | 7 days after cluster initialization |
| Former Core cluster upgraded to a version that requires a license | 30 days grace period |
| Enterprise Free / Trial without telemetry | 7 days grace period, both when the license is first added and after any telemetry interruption |
| Enterprise license expired | Never throttled |
| Enterprise Free license expired | 30 days after expiration |
| Enterprise Trial license expired | 7 days after expiration |

Clusters running v23.1.28, v23.2.14, v24.1.6, v24.2.4 or earlier patch releases are not throttled. On those versions, Enterprise features stop working when the license expires.

CockroachDB writes log messages and returns notices to SQL clients when the cluster is at risk of being throttled.

> ✅  Enterprise Free and Enterprise Trial clusters must keep `diagnostics.reporting.enabled = true` (the default). Without telemetry, these clusters are throttled after the grace period, and they can not [finalize a major upgrade](./release-upgrade.md#finalizing-a-major-release-upgrade).



### Procedure Steps

##### 1. Check the current license

As a SQL user with sufficient privileges (e.g. `root`):

```sql
SHOW CLUSTER SETTING enterprise.license;
```

The output is the encoded license key (e.g. `crl-0-ChB1x...`). An empty value means no license is set.

The setting is also logged in `cockroach.log` on the node where it was set, e.g. `grep license cockroach.log`.

The DB Console shows license expiration messages.

> **TODO (verify):** the docs do not specify where in DB Console the license type and expiry are displayed. Confirm the exact DB Console location on v26.4.

##### 2. Obtain a license

- **Enterprise (paid):** contact Cockroach Labs Sales. The issued license appears in the CockroachDB Cloud Console under **Organization » Enterprise Licenses**. Only Org Admins can access this page.
- **Enterprise Free or Enterprise Trial:**
  1. Log in to the [CockroachDB Cloud Console](https://cockroachlabs.cloud/) as an Organization Admin.
  2. Go to **Organization » Enterprise Licenses** and click **Create License**.
  3. Fill out the form. To request an Enterprise Free license, toggle **Find out if my company qualifies for an Enterprise Free license**. If the company doesn't qualify, an Enterprise Trial license is issued instead.
  4. Click **Continue**, accept the terms, and click **Generate License Key**.

Enterprise licenses generated before May 31, 2025 do not appear on the Enterprise Licenses page.

##### 3. Apply the license

As the `root` user:

```sql
SET CLUSTER SETTING enterprise.license = 'xxxxxxxxxxxx';
```

Re-run step 1 to confirm that the new key is in effect.

Treat the license key as a secret in runbooks, scripts and change tickets.

Notes:

- A full cluster restore also restores the license key stored in the backup. If the restored cluster should use a different license, set it again after the restore completes. See [Cluster restore from AWS S3](./backup-restore/cluster-restore-from-s3.md).
- An Enterprise Trial license can not be applied to the same cluster more than once.

##### 4. Monitor license expiry and telemetry

- **Prometheus metric** `seconds_until_enterprise_license_expiry`: the number of seconds until the license expires. It is `0` if no license is set and negative if the license has expired. See the [License Expiration alert](../monitoring-alerts/alert-expirations.md) for suggested thresholds.
- **DB Console:** shows license expiration messages.
- **Cloud Console:** shows notifications for Enterprise Free and Trial licenses, and Org Admins receive emails.
- **Telemetry (Free/Trial):** confirm `SHOW CLUSTER SETTING diagnostics.reporting.enabled;` returns `true`, and that nodes can reach Cockroach Labs to send telemetry.
- **Logs and SQL clients:** watch for throttling warnings in `cockroach.log` and notices returned to SQL clients.

##### 5. Renew an expiring or expired license

- **Enterprise:** contact Cockroach Labs Sales, then apply the new key as in step 3.
- **Enterprise Free:** repeat step 2 to generate a new key, then apply it as in step 3.

Plan renewals well ahead of expiry, because Free and Trial licenses lead to [throttling](#throttling-behavior) after expiration.
