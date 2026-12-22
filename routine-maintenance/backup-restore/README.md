
# Backup & Restore Procedures

> Reviewed for CockroachDB v26.4 (December 2026).

## Overview

This collection of procedures covers CockroachDB **backup** and **restore** operations.
You will find end-to-end implementations of typical use-cases, technical considerations, caveats, and examples of SQL to launch backups and restores of CockroachDB clusters.
These procedures will continue to grow as we evolve the database, integrate with other technologies, and explore trending customer use-cases that need attention.

## How often should you run a backup?

This depends on the nature of your workloads, and the **acceptable risk** tolerance for a **_quantifiable volume_** of data-loss since your last backup.
This quantifiable volume of data is the **maximum** amount of data, measured by time of the last backup that is lost when the database was restored from the last backup-point.
The elapsed time since your last backup is your **RPO** (_recovery-point-objective_) and is defined by a backup schedule where you set a time-interval.
This time-interval should have a cadence such that if a disaster occurs, the volume of data that is lost will have minimal or manageable impact to your business operations.

### Running backup outside of the schedule

Workloads can include large batched blocks of inserts or update queries which may be transient by nature, or alternatively they can be relatively small but critical changes to your data that's tied directly to your business success.
These out-of-band database updates are good candidates for manually triggered backup operations to protect these significant data events.

### Understand your risk tolerance to help define a backup schedule

Regular backups are necessary to mitigate risk of data-loss even with a fault-tolerant and resilient database such as CockroachDB.

Backup procedures are part of a due-diligence process where action-plans are in place to restore data to known points in time specified by your RPO goals.

### Factors to consider when defining your schedule

There is no calculator to define a schedule since many variables need to be explored, ranging from business-continuity requirements to technical considerations that may affect the backup process.
The below list will help identify focus-areas and testing strategies to consider as your schedule is developed.

 - **_Volume/recency of transactions_** that need restoration due to commitments through service level agreements or priority of transactions.
 - **_Size of data_** that is backed up.
 The more data on your platform, the longer the backup process takes and the increase in latency may be a burden to active users that are connected to the database.
 **Note that a prior backup can be running when a new backup is triggered:** Your cadence must be long enough to allow the existing backup to complete.
 - **_Hardware or service limitations_** may limit the ingress of your backup files, whether it's by physical size, network bandwidth consumed, or quota-driven cloud requests.
 - **_Peak vs quiet hours of operation:_** Automated backups are best scheduled during non-peak hours of business operations, typically outside of typical business hours to help reduce overall latency for client connections and preserve expected query performance.
 - **_What to backup_** because CockroachDB lets you backup the entire cluster, an individual database in the cluster, or an individual table in a database. 

## Full and incremental cluster-wide backups

Depending on the backup frequency(eg: hourly, daily), CockroachDB (by default) assumes an incremental backup, and creates a second relative, less-frequent schedule to perform a full backup. This is specifically documented with pre-defined rules tied to the [FULL BACKUP crontab](https://www.cockroachlabs.com/docs/stable/create-schedule-for-backup#parameters) parameters.
While you can force a full-backup at each scheduled trigger, for most cases this is not necessary because it generates undue workload on the cluster and consumes large volumes of storage.
- A full cluster backup reads the entire cluster. From a byte-size perspective it can reach GB or even TB sizes.
- Both full and incremental backups create independent packages and folder structures
- Incremental backups rely on the previous full (or incremental) backup data to perform a backup from the previous point in time. Cockroach Labs supports up to 48 incremental backups between full backups, and the maximum supported incremental frequency is every five minutes. For example, hourly incrementals with a daily full backup stay within that limit. See [Recommendations for incremental backup frequency](https://www.cockroachlabs.com/docs/stable/take-full-and-incremental-backups#recommendations-for-incremental-backup-frequency)

## Scheduled backups

[CREATE SCHEDULE FOR BACKUP](https://www.cockroachlabs.com/docs/stable/create-schedule-for-backup) is the recommended way to run recurring backups (instead of external cron jobs). Crontab strings are interpreted in UTC. Example of an hourly incremental / daily full cluster backup schedule:

```sql
CREATE SCHEDULE IF NOT EXISTS cluster_backups
  FOR BACKUP INTO 's3://your-bucket-name/your-cluster-backup-name?AUTH=implicit'
  RECURRING '@hourly'
  FULL BACKUP '@daily'
  WITH SCHEDULE OPTIONS first_run = 'now';
```

- If `FULL BACKUP` is omitted, CockroachDB picks the full backup cadence from the `RECURRING` interval: `@daily` for intervals up to 1 hour, `@weekly` for intervals over 1 hour and up to 1 day, otherwise every run is a full backup (`ALWAYS`).
- When both full and incremental backups apply, two schedules are created. The incremental schedule starts paused until the first full backup completes.
- Scheduled backups run with the `detached` option implicitly. `revision_history` defaults to `true`.
- Add `ignore_existing_backups` to the schedule options if the destination already contains backups.
- Manage schedules with `SHOW SCHEDULES`, `PAUSE SCHEDULES`, `RESUME SCHEDULES`, `DROP SCHEDULES` and [ALTER BACKUP SCHEDULE](https://www.cockroachlabs.com/docs/stable/alter-backup-schedule), or the DB Console **Schedules** page.

## Listing backups

```sql
-- list the backups (subdirectories) in a collection
SHOW BACKUPS IN 's3://your-bucket-name/your-cluster-backup-name?AUTH=implicit';

-- show the contents of the most recent backup
SHOW BACKUP FROM LATEST IN 's3://your-bucket-name/your-cluster-backup-name?AUTH=implicit';
```

## Backup validation

[Backup validation](https://www.cockroachlabs.com/docs/stable/backup-validation) offers three increasingly thorough checks, without restoring the data:

```sql
-- 1. confirm all files of a backup are present in storage
SHOW BACKUP FROM LATEST IN '<collection URI>' WITH check_files;

-- 2. restore the schema only (no rows)
RESTORE DATABASE movr FROM LATEST IN '<collection URI>' WITH schema_only, new_db_name = 'test_movr';

-- 3. restore the schema and read/verify every row's checksum (rows are discarded)
RESTORE DATABASE movr FROM LATEST IN '<collection URI>' WITH schema_only, verify_backup_table_data, new_db_name = 'test_movr';
```

`verify_backup_table_data` must be combined with `schema_only`. Validating a full-cluster backup with `schema_only` must run on an empty cluster, as with a real full cluster restore. Drop the restored test database afterwards.

## Locality-aware backups

In multi-region clusters, [locality-aware backups](https://www.cockroachlabs.com/docs/stable/take-and-restore-locality-aware-backups) let nodes write to a bucket in their own locality. One URI must be the `default`, locality values must be URL-encoded, and every node must have access to every location:

```sql
BACKUP INTO ('s3://us-east-bucket?COCKROACH_LOCALITY=default', 's3://us-west-bucket?COCKROACH_LOCALITY=region%3Dus-west');
```

- `SHOW BACKUPS IN` takes only the default collection URI; `SHOW BACKUP FROM LATEST IN (...)` takes all locality URIs.
- Restore with `RESTORE FROM LATEST IN ('s3://us-east-bucket', 's3://us-west-bucket');` (default location first), including every locality ever used by the backup chain.

## Backup & Restore operations using AWS S3

This set of guides define integration points between CockroachDB and AWS S3 for the data storage medium, including SQL syntax that specifically enables data flow between CockroachDB and AWS S3 storage buckets.
A successful solution will require experience with AWS technologies to take advantage of enhanced security capabilities or other long-term storage requirements that you may have.
Here you will find the most typical use-cases for S3 integration since it is not possible to outline every combination or scenario.

* **One-time** AWS configurations that are required to perform backups/restores using the integrated S3 storage capabilities of CockroachDB
  * [AWS IAM: Access key creation for CockroachDB integration](AWS-IAM-access-key.md)
  * [AWS S3: Create storage bucket for backup data](AWS-create-s3-bucket.md)

* Cluster level backups & restores using AWS S3
  * [Full cluster backup to AWS S3](full-cluster-backup-to-s3.md)
  * [Incremental cluster backup to AWS S3](incremental-cluster-backup-to-s3.md)
  * [Cluster restore from AWS S3](cluster-restore-from-s3.md)

## References & documentation

Cockroach Labs offers documentation into backup and restore operations that cover operational configurations, technical considerations, and usage examples.
Below is a focused subset of shortcuts that are used across these runbooks.

* [BACKUP: Home page with syntax, examples, technical considerations, and use-cases](https://www.cockroachlabs.com/docs/stable/backup.html)
* [RESTORE: Home page with syntax, examples, technical considerations, and use-cases](https://www.cockroachlabs.com/docs/stable/restore.html)
* [Take Full and Incremental Backups](https://www.cockroachlabs.com/docs/stable/take-full-and-incremental-backups.html)
* [SHOW BACKUP](https://www.cockroachlabs.com/docs/stable/show-backup.html)
* [ALTER BACKUP](https://www.cockroachlabs.com/docs/stable/alter-backup.html)
* [Backup Validation](https://www.cockroachlabs.com/docs/stable/backup-validation)
* [Cloud Storage Authentication](https://www.cockroachlabs.com/docs/stable/cloud-storage-authentication)
* [Locality-aware Backups](https://www.cockroachlabs.com/docs/stable/take-and-restore-locality-aware-backups)
* [CREATE SCHEDULE FOR BACKUP](https://www.cockroachlabs.com/docs/stable/create-schedule-for-backup.html)
* [ALTER BACKUP SCHEDULE](https://www.cockroachlabs.com/docs/stable/alter-backup-schedule.html)
* [CREATE EXTERNAL CONNECTION](https://www.cockroachlabs.com/docs/stable/create-external-connection.html)
* [SHOW CREATE EXTERNAL CONNECTION](https://www.cockroachlabs.com/docs/stable/show-create-external-connection.html)
* [DROP EXTERNAL CONNECTION](https://www.cockroachlabs.com/docs/stable/drop-external-connection.html)
* [Restoring Backups Across Database Versions](https://www.cockroachlabs.com/docs/stable/restoring-backups-across-versions.html)
