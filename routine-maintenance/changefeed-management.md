# Procedure:  Changefeed Management

> Reviewed for CockroachDB v26.4 (December 2026).

### About this Procedure
Change data capture (CDC) provides efficient, distributed, row-level changefeeds into a configurable sink for downstream processing such as reporting, caching, or full-text indexing.

This document's purpose is to outline changefeed management tasks during routine changes to the cluster and database. Changefeed sinks and options are well documented on [cockroachlabs.com](https://www.cockroachlabs.com/docs/stable/change-data-capture-overview) and will not be covered in detail here. As of v26.4, supported sinks are Kafka, Amazon MSK, Confluent Cloud, Azure Event Hubs, Google Cloud Pub/Sub, cloud storage (Amazon S3, Google Cloud Storage, Azure Blob Storage), webhook, and Apache Pulsar (Preview); see [CREATE CHANGEFEED](https://www.cockroachlabs.com/docs/stable/create-changefeed) for sinks and options. Changefeeds to sinks are available on any licensed cluster; no separate Enterprise feature distinction applies (see [License Management](./license-management.md)).



### Changefeed During Cluster Maintenance 
Changefeeds work as jobs in CockroachDB. Each job in CockroachDB is assigned to a single node in the cluster called the coordinator node. When the coordinator node is impacted by an upgrade or resizing activities, another node will take over the task. Keeping changefeeds running during cluster maintenance will incur additional overhead and risk so it is advisable to pause and resume all changefeeds using the following:

```sql
PAUSE JOBS (SELECT job_id FROM [SHOW CHANGEFEED JOBS] WHERE status = 'running');
```

```sql 
RESUME JOBS (SELECT job_id FROM [SHOW CHANGEFEED JOBS] WHERE status = 'paused');
```

Considerations when pausing changefeeds:

- A paused changefeed keeps its [protected timestamp](https://www.cockroachlabs.com/docs/stable/protect-changefeed-data) records, which prevents garbage collection of the watched data. Long pauses increase disk usage and can affect performance. Resume changefeeds promptly after maintenance.
- The cluster setting `changefeed.protect_timestamp.max_age` (default `96h`, i.e. 4 days) sets the maximum time a changefeed that makes no forward progress will hold protected timestamp records; when reached, the changefeed fails with a permanent error. The per-changefeed option `gc_protect_expires_after` provides the same safeguard for an individual changefeed. Ensure the maintenance window (pause duration) is well below these values.
- The `protect_data_from_gc_on_pause` option is deprecated as of v23.2.
- To change a changefeed's options or targets, pause it first, then use `ALTER CHANGEFEED`.
- After a full cluster restore, changefeed jobs do not resume on the new cluster and must be recreated. Use `SHOW CHANGEFEED JOB <job_id>` to obtain the `high_water_timestamp` and pass it as the `cursor` option to start a new changefeed where the old one ended.

If changefeeds must be running at all times even during cluster maintenance, use prometheus alerts to ensure that changefeeds do not fall behind or stop altogether.

- [Changefeed is falling behind](../monitoring-alerts/alert-cdc.md#alert-changefeed-falling-behind)
- [Changefeed failure](../monitoring-alerts/alert-cdc.md#alert-changefeed-failure)
- [Changefeed restarted frequently](../monitoring-alerts/alert-cdc.md#alert-frequent-changefeed-restarts)
- [Changefeed has been paused for a long time](../monitoring-alerts/alert-cdc.md#alert-changefeed-has-been-paused-for-a-long-time)
