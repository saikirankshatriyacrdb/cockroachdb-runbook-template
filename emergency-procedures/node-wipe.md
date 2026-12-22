

# Procedure: Node Wipe

> Reviewed for CockroachDB v26.4 (December 2026).

> **Applicability:** Self-hosted only. Not applicable to CockroachDB Cloud.

Use this procedure to re-initialize a node's store on the same host (for example, after store corruption), so that the host rejoins the cluster with an empty store.

### Pre-Requisites

- Check cluster health: all other nodes are live.
- Make sure the cluster is not in a degraded state: no under-replicated or unavailable ranges (`ranges.underreplicated` = 0, `ranges.unavailable` = 0).
- Check that the range replication allows for it, i.e. the cluster can survive the full loss of this node's data, and the remaining nodes have spare capacity to hold its replicas while it is rebuilt.



------

### Procedure

On any live node, then on the problem node:

1. Decommission the problem node so that its replicas are moved to other nodes first (see [Node Replace](node-replace.md) for the commands). If the node is already dead, run `cockroach node decommission {node ID}` against any live node. Wait until membership is `decommissioned`.
2. [Stop the node](../routine-maintenance/node-stop.md).
3. Delete the node's store directory.
4. [Start the node](../routine-maintenance/node-start.md) with its original `cockroach start` command. With an empty store, it joins the cluster as a new node (a decommissioned node ID cannot be reused).
5. Observe the node being "rehydrated" (replicas rebalanced onto it) on the DB Console **Replication** dashboard.

> Wiping a store *without* decommissioning first leaves the old node ID dead in the cluster and makes the cluster under-replicated until the dead node's replicas are up-replicated elsewhere. If that has already happened, decommission the old node ID against any live node.
>
> **TODO (verify):** The v26.4 docs do not explicitly describe restarting a node with a deleted store. Confirm the new-node-ID behavior in a test environment.

**When to engage support:** if the store was wiped because of suspected corruption, open a support ticket with a [debug zip](../diagnostic-support/README.md#collecting-a-debug-zip) before deleting the data, if possible.
