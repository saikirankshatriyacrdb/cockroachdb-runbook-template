> Reviewed for CockroachDB v26.4 (December 2026).

# Alert: Node LSM Storage Health

### Purpose of this Alert

CockroachDB uses Pebble, an LSM-tree storage engine written in Go (inspired by RocksDB). The health of an LSM tree is commonly measured by the number of sub-levels in L0 (`storage.l0-sublevels`) and by the *read amplification* (`rocksdb.read-amplification`), which is the number of SSTables that may need to be checked per read operation. The current CockroachDB essential alerts use `storage.l0-sublevels` for this alert.

A node reporting a high L0 sub-level count or read amplification is an indication of a problem on that node that is likely to affect the workload.

A `rocksdb.read-amplification` in the single digits is characteristic of a healthy LSM tree.

A `rocksdb.read-amplification` in the double/triple/quadruple digits suggests an inverted LSM.

Possible root causes of LSM inversion and its harmful effects are outlined in  [the common problems experienced by CockroachDB users](../most-common-problems/README.md) section.



------

### Monitoring Metric
```
storage.l0-sublevels
```

Supplementary metrics: `rocksdb.read-amplification` and `admission.io.overload` (IO admission control's store overload score; a value over 1 indicates overload). See [the IO overload alert](./alert-node-storage.md#alert-store-io-overload-admission-control).



### Alert Rule

| Tier     | Definition                                    |
| -------- | --------------------------------------------- |
| WARNING  | `storage.l0-sublevels` exceeds 25 for 1 hour       |
| CRITICAL | `storage.l0-sublevels` exceeds 100 for 15 minutes  |

Prior versions of this runbook alerted on read amplification (WARNING > 50 for 1 hour, CRITICAL > 150 for 15 minutes); those thresholds can still be used as a secondary signal.



### Alert Response

The actual response varies depending on the alert tier, i.e. the severity of potential consequences.

- Check the history of L0 sub-levels and read amplification via DB Console (Storage dashboard)

- Check the periodic `Compaction Stats [default]` messages in the CockroachDB logs for confirmation of the degree of the Read Amplification

- Compaction may be "starved of CPU" if a high Read Amplification coincides with a high CPU utilization.  Address the high CPU utilization by reducing the workload concurrency. Compaction should "catch up" and the Read Amplification should be gradually reduced to normal

In a severe case, a manual intervention may be required. The options are:

  1. [Run the offline manual compaction on the problem node](../emergency-procedures/lsm-compact.md)
  
  1. [Replace the problem node](../emergency-procedures/node-replace.md)
  
  1. [Wipe the problem node](../emergency-procedures/node-wipe.md)
