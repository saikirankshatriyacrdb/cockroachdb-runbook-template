# Procedure: Server / VM Replacement

> Reviewed for CockroachDB v26.4 (December 2026).

> **Applicability:** Self-hosted only. On CockroachDB Cloud, Cockroach Labs patches and replaces the underlying VMs.

### Pre-Requisites

- All nodes are live, and there are no under-replicated or unavailable ranges (`ranges.underreplicated` = 0, `ranges.unavailable` = 0).
- The remaining nodes have enough spare CPU and storage (below ~60% after up-replication) to hold the replicas of the node being taken down.
- A change window is scheduled, and the current values of the cluster settings changed below are recorded so they can be restored.
- Drain-related settings are reviewed against your load balancer and connection pool (see [Node Shutdown](https://docs.cockroachlabs.com/docs/stable/node-shutdown): `server.shutdown.initial_wait`, `server.shutdown.connections.timeout`, `server.shutdown.transactions.timeout`, `server.shutdown.lease_transfer_iteration.timeout`).



------

### Procedure

Example scenario: Company C runs their nodes on hypervisor VMs, and the VMs need to be patched for security or other reasons. A Change Request window is scheduled for 6 hours and it usually takes ~3 hours to patch the VMs. Taking a node down for a few hours has caused the Production cluster to become unavailable, and can push the envelope on CockroachDB's resiliency. This runbook outlines the steps to take the node down gracefully and to bring it back successfully.

There are two approaches:

- **A. Keep the node's replicas (documented approach).** If the node will be down longer than 5 minutes, raise `server.time_until_store_dead` to cover the maintenance window, so the cluster does not consider the node dead and does not up-replicate its data. The cluster runs with reduced fault tolerance (under RF3, one more node failure makes some ranges unavailable) until the node is back:

  ```sql
  SET CLUSTER SETTING server.time_until_store_dead = '15m0s';  -- set to cover the window
  -- after the node is back:
  RESET CLUSTER SETTING server.time_until_store_dead;
  ```

- **B. Up-replicate before patching (the approach used by Company C, below).** Let the node be declared dead quickly so the cluster rebuilds full replication *before* the long outage. This restores fault tolerance during the patching window at the cost of many hours of snapshot traffic.

Steps for approach B:

1. Verify the current rebalance/recovery rate (`kv.snapshot_rebalance.max_rate`, default 32 MiB). Increase it (for example to 64 MiB) to speed up up-replication in step 4:

   ```sql
   SET CLUSTER SETTING kv.snapshot_rebalance.max_rate = '64MiB';
   ```

   > The `kv.snapshot_recovery.max_rate` setting used by older versions is not listed in the v26.4 cluster settings reference.

2. Shorten the time until the node is considered dead (default 5m):

   ```sql
   SET CLUSTER SETTING server.time_until_store_dead = '2m';
   ```

   > **TODO (verify):** The docs do not state the minimum allowed value for `server.time_until_store_dead`; confirm `2m` is accepted on your version.

3. (One hour before the CR begins) Drain and shut down the node gracefully. For maximum cluster availability, run `cockroach node drain` before shutting down the node and monitor it, instead of only sending `SIGTERM`. Draining moves SQL clients, distributed SQL queries and range leases away from the node, and prevents ranges from rebalancing onto it:

   ```shell
   cockroach node drain {node ID} --host={address of any live node} --certs-dir=certs --drain-wait=10m
   ```

   Then stop the process with `SIGTERM` (for example `systemctl stop {unit}`), or use `cockroach node drain --shutdown`. Avoid `SIGKILL`: forcefully terminating the process before the node has completed shutdown can result in temporary data unavailability, latency spikes, uncertainty errors, ambiguous commit errors, or query timeouts.

4. After 2m, the node is considered dead, and the cluster starts to up-replicate.

   - Under RF3, the cluster is vulnerable to any additional node failure in this stage
   - Watch under-replicated ranges (`ranges.underreplicated`) increase (to ~5K in Company C's case) and wait until it reduces to 0
   - In Company C's case, at 64MB it took 6-9 hours to fully replicate
   - Bringing the node back before up-replication finished appeared to lead to cluster instability

5. Patch the hypervisor VM (estimated 3 hours).

6. Wait until the cluster has fully replicated, then reset the rebalance rate and `server.time_until_store_dead` to their previous values to avoid overwhelming the incoming node:

   ```sql
   RESET CLUSTER SETTING kv.snapshot_rebalance.max_rate;
   RESET CLUSTER SETTING server.time_until_store_dead;
   ```

7. Set cluster setting `kv.allocator.min_lease_transfer_interval = '30m'` to slow lease transfers onto the returning node.

   > **TODO (verify):** `kv.allocator.min_lease_transfer_interval` is not listed in the v26.4 cluster settings reference. Check with `SHOW CLUSTER SETTING kv.allocator.min_lease_transfer_interval;` before relying on steps 7 and 9; if it does not exist, skip them.

8. Bring the node back online with its original `cockroach start` command.

9. Watch range snapshots on the DB Console **Replication** dashboard come down to zero, then reset `kv.allocator.min_lease_transfer_interval` to its original value (`1s` in Company C's case).

**When to engage support:** ranges become unavailable at any point, up-replication stalls, or the node fails to rejoin after patching.
