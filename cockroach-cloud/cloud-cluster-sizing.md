# CockroachDB Cloud — Cluster Sizing & Instance Type Selection

> Reviewed for CockroachDB v26.4 (December 2026).

> **Plan applicability:** Existing CockroachDB Cloud organizations choose between the **Basic**, **Standard** and **Advanced** plans (plus **BYOC**, CockroachDB Cloud deployed in your own cloud account). The legacy "Serverless" and "Dedicated" names are obsolete: Basic and Standard replace Serverless, and Advanced replaces Dedicated. New organizations use **Cockroach Continuum Cloud**, which offers two editions: *Standard* (shared infrastructure, 99.99% SLA) and *Mission Critical* (dedicated infrastructure, 99.999% SLA for multi-region). The Continuum "Standard" edition is not the "CockroachDB Standard" plan. A Continuum cluster's edition is permanent; to switch, create a new cluster and migrate. See [Editions and Add-Ons](https://docs.cockroachlabs.com/docs/continuum/editions-and-add-ons).


## Overview

This runbook guides operators through selecting the appropriate CockroachDB Cloud tier and sizing compute, storage, and replication configuration for a new or re-architected cluster. Unlike self-hosted deployments, hardware selection in CockroachDB Cloud is abstracted into cloud-managed instance families and storage classes managed by Cockroach Labs. The decisions made here directly affect performance, cost, and resilience.

<div style="margin-bottom: 50px;"></div>


## Concepts & Definitions

| Term | Definition |
|---|---|
| **Basic** | Consumption-based, auto-scaling, shared compute plan. No node management. Billed by Request Units (RUs) and storage. A Basic cluster can be changed to Standard in place (Console **Action** → **Change plan type**). |
| **Standard** | Provisioned compute on shared infrastructure, managed by Cockroach Labs. You set the cluster-wide vCPU capacity (min 2 vCPU, max 200 vCPU; 4–8 vCPU suggested for production); storage is allocated and billed on demand. No node management. |
| **Advanced** | Dedicated nodes with full control over regions, node count, and compute/storage per node (min 3 nodes × 4 vCPU = 12 vCPU). Supports private networking, CMEK, PCI DSS and HIPAA readiness, and per-region capacity. Replaces the former "Dedicated" tier. |
| **vCPU** | Virtual CPU. Sized cluster-wide in Standard and per node in Advanced. |
| **Request Unit (RU)** | Billing unit in Basic clusters representing compute and I/O consumed per operation. When changing from Basic to Standard, the Console suggests a capacity using 500 RU/s ≈ 1 vCPU. |
| **Storage** | Advanced: persistent disk allocated per node (cannot be decreased). Standard/Basic: billed on demand by logical data size. |
| **Replication Factor** | Number of replicas maintained per range. (Default is 3) |
| **Cloud Console** | The CockroachDB Cloud web UI at cockroachlabs.cloud |

<div style="margin-bottom: 50px;"></div>

## Tier Selection Guide

### Choose Basic when:
- Development, staging, or low-traffic internal workloads
- Traffic is highly variable or unpredictable (auto-scaling is advantageous)
- No requirement for private networking or VPC peering
- Cost must track usage rather than reserved capacity

### Choose Standard when:
- Production workloads requiring predictable, provisioned compute capacity (99.99% SLA)
- Teams migrating from on-prem who want managed infrastructure without full topology control
- Requirement for provisioned compute without the overhead of node-level management

### Choose Advanced when:
- Enterprise production workloads with strict tenant isolation requirements
- Multi-region deployments requiring fine-grained replication topology control
- Requirements for private networking (AWS PrivateLink, GCP Private Service Connect, Azure Private Link)
- Compliance mandates single-tenant infrastructure (PCI DSS, HIPAA) or CMEK
- Physical Cluster Replication (PCR) for disaster recovery is required (see [Disaster Recovery with PCR](../emergency-procedures/disaster-recovery-pcr.md))
- Different compute per region (asymmetric per-region capacity) is required
- Migrating from CockroachDB self-hosted; topology parity is needed

<div style="margin-bottom: 50px;"></div>


## Sizing Guidance — Standard & Advanced

> **Standard:** size total cluster vCPU (not per node), keep roughly a 40% buffer over peak usage, and watch the 70%/90% utilization alerts. The per-node tables below apply to **Advanced**.

<div style="margin-bottom: 20px;"></div>

### Compute per Node

| Workload Profile | Recommended vCPU/Node | Memory Ratio |
|---|---|---|
| OLTP, low-to-medium concurrency | 4–8 vCPU | 4 GB/vCPU minimum |
| OLTP, high concurrency | 8–16 vCPU | 4–8 GB/vCPU |
| Mixed OLTP + analytics | 16–32 vCPU | 8 GB/vCPU |
| Read-heavy, large working set | 8–16 vCPU + extra storage | 4–8 GB/vCPU |

<div style="margin-bottom: 20px;"></div>


>**Concurrency rule of thumb:** CockroachDB performs best when active connection concurrency does not exceed **4× total vCPU count** across the cluster.

<div style="margin-bottom: 50px;"></div>

### Storage per Node

- Provision storage at **no more than 60% utilization** — CockroachDB requires ~40% free space for compaction, rebalancing, and snapshots.
- **Advanced:** storage per node **cannot be decreased** after provisioning (cloud provider limitation), and AWS disks can only be scaled once every six hours; plan conservatively.
- **Standard / Basic:** storage is allocated on demand; no per-node sizing.

> **TODO (verify):** The original template referred to automatic storage scaling. Verify whether automatic storage scaling is offered for Advanced before relying on it.

<div style="margin-bottom: 50px;"></div>


### Node Count & Replication

| Topology | Minimum Nodes | Replication Factor |
|---|---|---|
| Single-region production | 3 (Advanced: min 4 vCPU per node; 4–8 vCPU recommended) | 3 |
| Single-region, high availability | 5 | 5 |
| Multi-region (per region) | 3 | 3 (or 5) |
| Multi-region, survive region failure | 3 regions × 3 nodes | 5 |

<div style="margin-bottom: 20px;"></div>

>For Advanced multi-region clusters, ensure an odd number of regions or use a primary region with explicit zone configuration to maintain quorum during region failures. Two-region Advanced clusters are not allowed.

<div style="margin-bottom: 50px;"></div>


## Prerequisites

- Workload characterization completed (QPS, peak concurrency, read/write ratio, data volume)
- Latency SLOs documented (p50, p99 targets)
- Network topology requirements confirmed (public endpoint vs. private networking)
- Cloud provider and region(s) selected
- Compliance and data residency requirements reviewed
- CockroachDB Cloud organization account provisioned with appropriate billing configured

<div style="margin-bottom: 50px;"></div>


## Sizing Decision Checklist

- Tier selected: Basic / Standard / Advanced
- Cloud provider selected: AWS / GCP / Azure
- Region(s) selected and confirmed available in chosen tier
- Number of nodes per region determined (Advanced)
- vCPU count per node determined
- RAM per node confirmed via instance family selection
- Storage per node provisioned with ≥40% headroom at expected peak
- Storage headroom plan documented (Advanced storage cannot be decreased)
- Estimated monthly cost reviewed against budget and approved

<div style="margin-bottom: 50px;"></div>

## Post-Provisioning Verification

- All nodes show as live on the cluster **Overview** page (Advanced)
- SQL connectivity verified from application subnet or private endpoint
- TLS certificate validated for client connections
- Latency baseline captured: Cloud Console → **Monitoring** → **Metrics** (**SQL** tab)
- Storage utilization confirmed below 60% (Advanced)
- Alerting configured: Cloud Console **Alerts** page, and/or metrics export to Datadog, Amazon CloudWatch or Prometheus (Standard and Advanced)
- Managed backup is enabled and frequency/retention confirmed: Cloud Console → **Data** → **Backup and Restore** → **Settings**

<div style="margin-bottom: 50px;"></div>


## Common Mistakes to Avoid

| Mistake | Impact | Prevention |
|---|---|---|
| Provisioning storage at >60% utilization | Compaction failures, performance degradation | Always plan for 40% headroom |
| Choosing fewer than 3 nodes in a region | Loss of quorum on node failure | Minimum 3 nodes per region for production |
| Using Basic for latency-sensitive production | Shared compute causes unpredictable latency | Use Standard or Advanced for SLO-bound workloads |
| Under-sizing Advanced storage | Manual intervention during growth surges; storage cannot be reduced later | Plan for 40% headroom; monitor `capacity.available` |
| Under-provisioning Standard vCPU | Throttling and higher latency above provisioned capacity | Keep a ~40% buffer; act on 70%/90% alerts |
| Ignoring connection pool sizing | Concurrency exceeds 4× vCPU; instability | Size pools relative to total cluster vCPU |

<div style="margin-bottom: 50px;"></div>


## Related Resources

- [CockroachDB Cloud Pricing](https://www.cockroachlabs.com/pricing/)
- [Plan a CockroachDB Standard Cluster](https://docs.cockroachlabs.com/docs/cockroachcloud/plan-your-cluster)
- [Plan a CockroachDB Advanced Cluster](https://docs.cockroachlabs.com/docs/cockroachcloud/plan-your-cluster-advanced)
- [Plan a CockroachDB Basic Cluster](https://docs.cockroachlabs.com/docs/cockroachcloud/plan-your-cluster-basic)
- [Change a Cluster's Plan Between Basic and Standard](https://docs.cockroachlabs.com/docs/cockroachcloud/change-plan-between-basic-and-standard)
- [CockroachDB BYOC Overview](https://docs.cockroachlabs.com/docs/cockroachcloud/byoc-overview)
- [Continuum Cloud Editions and Add-Ons](https://docs.cockroachlabs.com/docs/continuum/editions-and-add-ons)
- [Production Checklist — Self-hosted Reference](https://docs.cockroachlabs.com/docs/stable/recommended-production-settings)
- [Use the CockroachDB Cloud API](https://docs.cockroachlabs.com/docs/cockroachcloud/cloud-api)
- [Terraform Provider for CockroachDB Cloud](https://registry.terraform.io/providers/cockroachdb/cockroach/latest)
