# CockroachDB Offerings and Release Model

> Reviewed for CockroachDB v26.4 (December 2026). Offerings and support dates change; always confirm against the linked documentation before publishing a runbook.

A runbook must state **which deployment model it covers**, because many procedures (node add/remove, clock sync, LSM compaction, OS-level monitoring) only apply where the operator manages the nodes. Fill in the table at the end of this page for your environment.

---

## Deployment Models

### CockroachDB Self-Hosted
You run CockroachDB on your own infrastructure (bare metal, VMs, Kubernetes) in any cloud or data center. All procedures in this template apply.

**Licensing** (all releases since v24.3.0 are under the *CockroachDB Software License*; "CockroachDB Core" no longer exists):

| License | Who | Telemetry | Notes |
|---|---|---|---|
| Enterprise | Paid, via Cockroach Labs Sales | Not required | Production, Pre-production or Development types |
| Enterprise Free | Businesses under $10M annual revenue | Required | Renewed annually |
| Enterprise Trial | Anyone, 30 days | Required | One per cluster |

A multi-node cluster without a valid license is throttled to 5 concurrent open SQL transactions 7 days after initialization. Free/Trial clusters are throttled if telemetry stops for 7 days. Single-node clusters (`cockroach start-single-node`, `cockroach demo`) are exempt. Keys are obtained in the CockroachDB Cloud Console under **Organization » Enterprise Licenses**. See [Licensing FAQs](https://docs.cockroachlabs.com/docs/stable/licensing-faqs) and [License Management](routine-maintenance/license-management.md).

### CockroachDB Cloud (fully managed)
Cockroach Labs operates the cluster. Node-level procedures in this template do **not** apply; use the [cockroach-cloud](cockroach-cloud) runbooks and the plan-specific notes.

Two commercial models currently coexist:

**Cockroach Continuum Cloud** (launched September 2026; new Cloud organizations use it). Clusters are created in an *edition*:

| Edition | Infrastructure | Cloud providers | SLA | Notable |
|---|---|---|---|---|
| Standard | Shared | AWS, GCP (subset of regions) | 99.99% | Point-in-time restore, row-level security, column-level encryption, changefeeds, `EXPORT`; Data Sync add-on |
| Mission Critical | Dedicated | AWS, GCP, Azure | 99.999% (multi-region) | CMEK, Physical Cluster Replication, BYOC, Cluster Virtualization and Advanced Compliance add-ons |

The edition is permanent for a cluster; changing it means creating a new cluster and migrating the workload. See [Editions and Add-ons](https://docs.cockroachlabs.com/docs/continuum/editions-and-add-ons) and the [Continuum FAQ](https://docs.cockroachlabs.com/docs/continuum/faq).

**CockroachDB Cloud plans** (organizations created before Continuum keep these; existing clusters are not migrated automatically):

| Plan | Model | Cloud providers | Notes |
|---|---|---|---|
| Basic | Usage-based (Request Units) | AWS, GCP | For small apps and evaluations; can be upgraded to Standard |
| Standard | Provisioned vCPU shared across the cluster (2–200 vCPU), on-demand storage | AWS, GCP | Throttled above provisioned capacity; alerts at 70% / 90% |
| Advanced | Dedicated nodes (min. 3 × 4 vCPU) | AWS, GCP, Azure | PCI DSS and HIPAA; asymmetric regional capacity |

The former names *Serverless* and *Dedicated* are obsolete. See [Plan your cluster](https://docs.cockroachlabs.com/docs/cockroachcloud/plan-your-cluster).

**Bring Your Own Cloud (BYOC)**: a Cockroach Labs–operated cluster (Advanced, or Mission Critical in Continuum) that runs in your own AWS, GCP or Azure account. Cockroach Labs runs the control plane, provisioning, patch upgrades and default backups. You own the cloud account, IAM grants, quotas, major-upgrade timing and backup RPO/RTO tuning. See [BYOC overview](https://docs.cockroachlabs.com/docs/cockroachcloud/byoc-overview).

---

## Release Model (Self-Hosted and Cloud)

| Release | Type | GA | Maintenance support ends | Assistance support ends |
|---|---|---|---|---|
| v26.4 | Regular | 2026-10-26 | 2027-10-26 | 2028-04-26 |
| v26.3 | Innovation | 2026-08-19 | 2027-02-19 | n/a |
| v26.2 (LTS from v26.2.7) | Regular, LTS | 2026-04-27 | 2027-09-23 | 2028-09-23 |
| v25.4 (LTS from v25.4.10) | Regular, LTS | 2025-11-03 | 2027-05-03 | 2028-05-03 |
| v25.2 (LTS from v25.2.10) | Regular, LTS | 2025-05-09 | 2026-12-17 | 2027-12-17 |
| v24.3 (LTS from v24.3.12) | Regular, LTS | 2024-11-18 | 2026-05-05 | 2027-05-05 |

- **Regular** releases (`.2`, `.4`) get 12 months of maintenance support, and later become **LTS** with extended support.
- **Innovation** releases (`.1`, `.3`) are optional, get 180 days of maintenance support, and can only be upgraded to the next Regular release.
- From a Regular release you can upgrade to the next release or skip the following Innovation release.
- **Annual upgrade path**: starting with v26.4, each `.4` release can be upgraded directly from the previous year's `.4` release (for example v26.4 → v27.4). Finalization can take roughly twice as long as a single-step upgrade.
- v27.1 (Innovation) is expected in Q1 2027.

Source: [Release Support Policy](https://docs.cockroachlabs.com/docs/releases/release-support-policy) and [Releases](https://docs.cockroachlabs.com/docs/releases/). Keep this table current; an unsupported version should be treated as a runbook finding.

---

## Your Environment (fill in)

| Item | Value |
|---|---|
| Deployment model | _Self-hosted / Cloud plan / Continuum edition / BYOC_ |
| Cloud provider(s) and regions | |
| CockroachDB version and release type | |
| License type and expiry date (self-hosted) | |
| Next planned major upgrade | |
| Support contract tier / contact | |
