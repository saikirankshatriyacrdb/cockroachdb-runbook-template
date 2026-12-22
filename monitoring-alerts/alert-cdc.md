> Reviewed for CockroachDB v26.4 (December 2026).

> 
>
> ✅  During rolling maintenance, the changefeed jobs restart following node restarts.
>
> Operators can **mute alerts described below during routine maintenance procedures** to avoid unnecessary distractions.
>
> 



------

# Alert: Changefeed Failure

### Purpose of this Alert

Changefeeds can suffer permanent failures (that the jobs system will not try to restart). Any increase in this counter should prompt an operator's investigative action.

------

### Monitoring Metric

```
changefeed.failures
```

### Alert Rule

| Tier     | Definition                                    |
| -------- | --------------------------------------------- |
| CRITICAL | If the number of failures is greater than `0` |


### Alert Response

1. If the alert goes off during cluster maintenance, mute it. Otherwise start investigation with the query:

```sql
SELECT job_id, status, now() - readable_high_water_timestamptz AS changefeed_latency, created, left(description, 60) AS description, high_water_timestamp FROM [SHOW CHANGEFEED JOBS] WHERE status IN ('running', 'paused', 'pause-requested') ORDER BY created DESC;
```

2. If the cluster is not undergoing maintenance, check the health of sink endpoints. In case of Kafka, check for sink connection errors such as `ERROR: connecting to kafka: path.to.cluster:port: kafka: client has run out of available brokers to talk to (Is your cluster reachable?)`





------

# Alert: Frequent Changefeed Restarts

### Purpose of this Alert

Changefeeds automatically restart in case of transient errors. However, "too many" restarts (outside of a routine maintenance procedure) may be due to a systemic condition and should be investigated.  

------

### Monitoring Metric

```
changefeed.error_retries
```

### Alert Rule

| Tier    | Definition                                                   |
| ------- | ------------------------------------------------------------ |
| WARNING | If number of restarts is greater than `50` for more than `15 minutes` |


### Alert Response

Same as when responding to Changefeed Failures.





------

# Alert: Changefeed Falling Behind

### Purpose of this Alert

Changefeed has fallen behind. Determined by the end to end lag between a committed change and that change applied at the destination. This can be due to cluster capacity or changefeed sink availability.

-----


### Monitoring Metric

```
changefeed.commit_latency
```

`changefeed.max_behind_nanos` (the most any changefeed's persisted checkpoint is behind the present) is a useful complementary metric for the same condition.


### Alert Rule

| Tier     | Definition                                                   |
| -------- | ------------------------------------------------------------ |
| WARNING  | Max end to end lag for any changefeed is greater than `10 minutes` |
| CRITICAL | Max end to end lag for any changefeed is greater than `15 minutes` |


### Alert Response

1. Open changefeeds metrics dashboard for the cluster (e.g. https://url/#/metrics/changefeeds/cluster) and check max latency.

Alternatively, individual changefeed latency can be verified by using the SQL client:

```sql
SELECT job_id, status, now() - readable_high_water_timestamptz AS changefeed_latency, created, left(description, 60) AS description, high_water_timestamp FROM [SHOW CHANGEFEED JOBS] WHERE status IN ('running', 'paused', 'pause-requested') ORDER BY created DESC;
```

2. Copy the job number for the changefeed job with highest latency and pause it

```sql
PAUSE JOB 681491311976841286;
```

3. Check the status of the pause request by running the same query from step 1. If the job status is `pause-requested`, check again in a few minutes.

4. After the job is `paused`, resume the job.

```sql
RESUME JOB 681491311976841286;
```

5. The changefeed latency may not progress after above steps due to lack of cluster resources, availability of changefeed sink, etc.  Escalate to L2 Support.





-----------------

# Alert: Changefeed has been Paused for a Long Time

### Purpose of this Alert

A hedge against an operational error. Changefeed jobs should not be paused for a long time because the protected timestamp prevents garbage collection. This is a safety catch to guard against an inadvertently "forgotten" pause.

------

### Monitoring Metric

```
jobs.changefeed.currently_paused
```


### Alert Rule

| Tier     | Definition                                                   |
| -------- | ------------------------------------------------------------ |
| WARNING  | The number of paused changefeeds is greater than `0` for more than `15 minutes` |
| CRITICAL | The number of paused changefeeds is greater than `0` for more than `60 minutes` |


### Alert Response

1. Open a SQL client and check the status of each changefeed.

```sql
SELECT job_id, status, now() - readable_high_water_timestamptz AS changefeed_latency, created, left(description, 60) AS description, high_water_timestamp FROM [SHOW CHANGEFEED JOBS] WHERE status IN ('running', 'paused', 'pause-requested') ORDER BY created DESC;
```
2. If all the changefeeds are in `running` state, one or more feeds may have run into an error and recovered. Check the UI (e.g. `https://<cluster_url>/#/metrics/changefeeds/cluster`) for number of changefeed restarts.
3. Resume paused changefeed(s) with the job id (e.g. `RESUME JOB 681491311976841286;`).



