# Procedure: Node Replace

> Reviewed for CockroachDB v26.4 (December 2026).

> **Applicability:** Self-hosted. On CockroachDB Advanced, Cockroach Labs replaces failed nodes; use [Cloud Add Node(s)](../cockroach-cloud/cloud-add-nodes.md) / [Cloud Remove Node(s)](../cockroach-cloud/cloud-remove-nodes.md) for capacity changes, and [open a support ticket](../diagnostic-support/README.md#opening-a-support-ticket) for a misbehaving node. Basic and Standard clusters have no node management.

### Pre-Requisites

- Check cluster health: all other nodes are live (`cockroach node status --decommission --certs-dir=certs --host={address of any live node}`, or the DB Console **Cluster Overview** page).
- Make sure the cluster is not in a degraded state: no under-replicated or unavailable ranges (`ranges.underreplicated` = 0, `ranges.unavailable` = 0; DB Console **Replication** dashboard).
- Check that the remaining nodes have enough spare capacity (CPU, storage below ~60% after the change) to take over the problem node's replicas. Decommissioning will hang if there is nowhere to move replicas (for example, a 3-node cluster with 3-way replication needs a 4th node first).



------

### Procedure

On any node:

1. [Add a new node](../routine-maintenance/node-add.md).

2. Optionally drain, then decommission the problem node ([Remove (Decommission) Node](../routine-maintenance/node-remove.md)):

   ```shell
   cockroach node drain {node ID} --host={address of any live node} --certs-dir=certs
   cockroach node decommission {node ID} --host={address of any live node} --certs-dir=certs
   ```

   If the problem node is already dead, run `cockroach node decommission {node ID}` against any live node; it moves the dead node's replicas elsewhere.

3. Confirm membership is `decommissioned` with 0 replicas:

   ```shell
   cockroach node status --decommission --host={address of any live node} --certs-dir=certs
   ```

4. Only then stop the problem node's process with `SIGTERM` and remove the VM. Do not stop the process, delete storage, or remove the VM while the node is still `decommissioning`.


Adding a node first provides an opportunity for maintaining SLAs by keeping a sufficient number of vCPUs in the cluster available for workload processing. Note that replicas from the decommissioned node are spread across all nodes in the cluster, not only onto the new node. A fully decommissioned node ID cannot be recommissioned.

**When to engage support:** decommissioning stalls (replica count on the node stops decreasing), ranges become unavailable, or more than one node is failing at the same time.



------

### Resources

- [Node Shutdown (drain and decommission)](https://docs.cockroachlabs.com/docs/stable/node-shutdown)
- [cockroach node](https://docs.cockroachlabs.com/docs/stable/cockroach-node)
