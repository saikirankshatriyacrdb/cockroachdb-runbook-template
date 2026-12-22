> Reviewed for CockroachDB v26.4 (December 2026).

> 
>
> ✅  **Clarification about `write stall` and `disk stall` conditions**
>
> There are 2 distinctly different conditions referring to "stalls" in I/O operations. Occasional `write stall` log messages alone do not require immediate attention, but current CockroachDB guidance recommends alerting on sustained write stalls and on high WAL fsync latency (see the [Write Stalls](#alert-write-stalls) and [WAL Fsync Latency](#alert-wal-fsync-latency) alerts below).
>
> ----
>
> `write stall` is an internal Pebble concept caused by too many memtables' flushes, which usually indicates an excessive write rate by a client. `write stall` messages in logs do not require operator's immediate attention. CockroachDB node can log write stall messages when the disk is churning through a large amount of data ingestion (flushing memtables).
>
> Examples when high write rates can cause `write stall` log messages:
>
> \- A sharp increase (spike) in insert throughput from user workload or some job
>
> \- A large scope delete, such as a TTL job running on a very large set of data or on a large table, triggering a large influx of memtable flushes
>
> A slow disk is less often the culprit. However, if potential causes above pointing to behavior within the database causing the `write stall`s are ruled out, the customer may want to investigate the health and IO capacity of their disks.
>
> ----
>
> `disk stall` is a condition that occurs when a disk IO system call time takes more than a configurable time deadline. The deadline for CockroachDB data IO is configurable via a cluster setting `storage.max_sync_duration` (default `20s`) for the max allowable time an IO operation can be waiting in the storage layer; with `storage.max_sync_duration.fatal.enabled` (default `true`) the node process terminates when the deadline is exceeded. `COCKROACH_LOG_MAX_SYNC_DURATION` environment variable (there is no equivalent cluster setting) sets the max allowable time an IO operation can be waiting in the message logging framework (default 20 seconds). Increasing these values generally prolongs unavailability rather than fixing the underlying problem. The counters `storage.disk-slow` (operations over 10s) and `storage.disk-stalled` (operations over 20s) record such events.
>
> Disk stalls are covered in the broader [data availability](../system-overview/data-availability.md#disk-stalls) article.
>
> 



---

# Alert: Node Storage Capacity

### Purpose of this Alert

CockroachDB node will not be able to operate if there is no free disk space on CockroachDB store volume.

------

### Monitoring Metric

```
capacity.available / capacity
```



### Alert Rule

| Tier     | Definition                                         |
| -------- | -------------------------------------------------- |
| WARNING  | Node free disk space is less than 30% for 24 hours |
| CRITICAL | Node free disk space is less than 10% for 1 hour   |




### Alert Response

Increase the size of CockroachDB node storage capacity. CockroachDB storage volumes should not be utilized more than 60% (40% free space). In a "disk full" situation, an operator may be able to get a node "unstuck" by removing the `EMERGENCY_BALLAST` file in the store's `auxiliary` directory (see [automatic ballast files](https://www.cockroachlabs.com/docs/stable/cluster-setup-troubleshooting#automatic-ballast-files)). The ballast file is re-created automatically once enough disk space is available.



-----

# Alert: Node Storage Performance

### Purpose of this Alert

Under-configured or under-provisioned disk storage is a common root cause of inconsistent CockroachDB cluster performance and could also lead to cluster instability. Review the "Insufficient Disk IO performance" Section of [the common problems experienced by CockroachDB users](../most-common-problems/README.md).

------

### Monitoring Metric

```
sys.host.disk.iopsinprogress (storage device average queue length)
```



### Alert Rule

| Tier     | Definition                                                   |
| -------- | ------------------------------------------------------------ |
| WARNING  | Storage device average queue length is greater than 10 for 10 seconds |
| CRITICAL | Storage device average queue length is greater than 20 for 10 seconds |



### Alert Response

See Resolution in the "Insufficient Disk IO performance" Section of [the common problems experienced by CockroachDB users](../most-common-problems/README.md).



-----

# Alert: Write Stalls

### Purpose of this Alert

Pebble intentionally stalls incoming writes when memtable flushes cannot keep up. Sustained write stalls directly add latency to the user workload and can be an early sign of a disk stall or under-provisioned storage.

------

### Monitoring Metric

```
storage.write-stall-nanos (rate)
```

`storage.write-stalls` (the count of write stall events) can be graphed alongside it.

### Alert Rule

| Tier     | Definition                                                   |
| -------- | ------------------------------------------------------------ |
| WARNING  | Rate of `storage.write-stall-nanos` is greater than 0 for 5 consecutive 10-second intervals |
| CRITICAL | Rate of `storage.write-stall-nanos` is greater than 100 ms per second in at least 20 of the last 40 10-second intervals |

### Alert Response

Check for a spike in write throughput (user workload, bulk jobs, large TTL deletes). If the workload is not the cause, check the health and provisioned IO capacity of the node's disk. See the "Insufficient Disk IO performance" section of [the common problems experienced by CockroachDB users](../most-common-problems/README.md).



-----

# Alert: WAL Fsync Latency

### Purpose of this Alert

High write-ahead log (WAL) fsync latency is an early indicator of a slow or stalling disk.

------

### Monitoring Metric

```
storage.wal.fsync.latency (p99)
```

If [WAL failover](https://www.cockroachlabs.com/docs/stable/wal-failover) is configured, use `storage.wal.failover.write_and_sync.latency` instead.

### Alert Rule

| Tier     | Definition                                       |
| -------- | ------------------------------------------------ |
| WARNING  | p99 WAL fsync latency is greater than 100 ms     |

### Alert Response

Check the disk's health and IO metrics (`sys.host.disk.iopsinprogress`, read/write IOPS and throughput) on the affected node. A persistently slow disk should be investigated with the infrastructure provider; if a disk stall is suspected, drain and decommission the node and replace its storage. See [data availability](../system-overview/data-availability.md#disk-stalls).



-----

# Alert: Store IO Overload (Admission Control)

### Purpose of this Alert

IO admission control throttles writes to a store when its LSM is overloaded (too many L0 files or sub-levels). Sustained overload means the store cannot absorb the write workload and user latency is affected.

------

### Monitoring Metric

```
admission.io.overload
```

### Alert Rule

| Tier     | Definition                                         |
| -------- | -------------------------------------------------- |
| WARNING  | `admission.io.overload` exceeds 1.0 for 10 minutes |
| CRITICAL | `admission.io.overload` exceeds 2.5 for 10 minutes |

### Alert Response

Follow the response in the [Node LSM Storage Health](./alert-lsm-health.md) alert. Also review `admission.wait_durations.kv-stores` to quantify the delay added to the workload.
