> Reviewed for CockroachDB v26.4 (December 2026).

> ✅  During rolling maintenance (upgrades, node rehydration, etc.) and/or planned cluster resizing, the nodes' state and count will be changing and the alerts below will fire.
>
> Operators can mute alerts described below during routine maintenance procedures to avoid unnecessary distractions.

> ✅  **Node liveness vs. Store Liveness (Leader leases)**
>
> Starting with v25.2, CockroachDB uses [Leader leases](https://www.cockroachlabs.com/docs/stable/architecture/replication-layer) by default. Epoch-based leases, which depended on node liveness heartbeats to a single liveness range, are disabled by default. With Leader leases, a range's Raft leader is also its leaseholder, and leadership is held based on *Store Liveness* support from a quorum of stores, removing the liveness range as a single point of failure. Leader leases are controlled by the cluster setting `kv.raft.leader_fortification.fraction_enabled` (default `1`, enabled for all eligible ranges).
>
> Node liveness heartbeats still exist and are still used to determine cluster membership (e.g. by `cockroach node decommission`), whether a node is dead (so its leases are transferred away), and replica placement. Therefore the node liveness alerts below remain relevant, but on v25.2+ also monitor Store Liveness, and use `leases.leader` (the number of leaseholders using Leader leases) to confirm which lease type is in use.



# Alert: Heartbeat Latency

### Purpose of this Alert

Monitor the cluster health for early signs of instability. A slow node liveness heartbeat is usually caused by an overloaded node (CPU), a slow disk (heartbeats are persisted), or network latency between nodes.

------

### Monitoring Metric

```
liveness.heartbeatlatency
```

If this metric exceeds 1 sec, it's a sign of instability.

### Alert Rule

| Tier     | Definition                                   |
| -------- | -------------------------------------------- |
| WARNING  | `liveness.heartbeatlatency` exceeds 0.5 sec  |
| CRITICAL | `liveness.heartbeatlatency` exceeds 3 sec    |

### Alert Response

- If the alert goes off during cluster maintenance, mute it.
- Identify the affected node(s) and check CPU utilization ([Hot CPU alert](./alert-node-cpu.md)), disk performance ([storage alerts](./alert-node-storage.md)) and network health (DB Console Networking dashboard; `rpc.connection.unhealthy`, `rpc.connection.avg_round_trip_latency`, `sys.host.net.send.tcp.retrans_segs`).
- Check `liveness.heartbeatfailures` for heartbeat misses.



--------------------

# Alert: Live Node Count Change

### Purpose of this Alert

The live node count reported by a node is inconsistent with the rest of the cluster, i.e. the node liveness checks reported by a node disagree with other nodes. This may indicate a node failure or a (partial) network partition.

------

### Monitoring Metric

```
liveness.livenodes
```

Number of live nodes in the cluster (0 if the reporting node is not itself live).

### Alert Rule

| Tier     | Definition                                                   |
| -------- | ------------------------------------------------------------ |
| WARNING  | max cluster (liveness.livenodes) - min (liveness.livenodes) > 0 for 2 minutes |
| CRITICAL | max cluster (liveness.livenodes) - min (liveness.livenodes) > 0 for 5 minutes |

### Alert Response

The actual response varies depending on the alert tier, i.e. the severity of potential consequences.

- If the alert goes off during cluster maintenance, mute it.
- Check node status in DB Console (Overview page: live, suspect, draining, dead nodes) or with `cockroach node status`.
- Check the logs of the nodes that report a different live node count for liveness and RPC connection errors.
- Check for network partitions between nodes (DB Console Network page). See [troubleshooting gray network incidents](../diagnostic-support/troubleshooting-gray-network-incidents.md).



--------------------

# Alert: Store Liveness Heartbeat Failures

### Purpose of this Alert

With Leader leases (v25.2+), Store Liveness heartbeats between stores determine whether Raft leaders keep their leases. Persistent heartbeat send failures may lead to leadership and lease loss for the affected ranges.

------

### Monitoring Metric

```
storeliveness.heartbeat.failures (rate)
storeliveness.heartbeat.persist_duration (p99)
```

### Alert Rule

| Tier     | Definition                                                   |
| -------- | ------------------------------------------------------------ |
| WARNING  | Rate of `storeliveness.heartbeat.failures` is greater than 0 for 5 minutes, while the Live Node Count Change alert is not firing |
| WARNING  | p99 `storeliveness.heartbeat.persist_duration` exceeds 500 ms for 5 minutes |

### Alert Response

- If the alert goes off during cluster maintenance, mute it.
- Heartbeat send failures point to network connectivity issues between nodes; follow the network checks in the Heartbeat Latency alert response.
- High heartbeat persist duration points to a slow disk; follow the [storage alerts](./alert-node-storage.md) responses.
