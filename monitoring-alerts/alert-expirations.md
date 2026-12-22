> Reviewed for CockroachDB v26.4 (December 2026).

# Alert: License Expiration

### Purpose of this Alert

Avoid license expiration on self-hosted clusters. Self-hosted CockroachDB requires a license key: **Enterprise** (paid), **Enterprise Free** (no cost, for qualifying businesses; renewed annually) or **Enterprise Trial** (30 days). CockroachDB Cloud clusters get a license automatically and do not need this alert.

When a license expires, or no valid license was ever entered, the cluster is eventually *throttled*: the number of concurrent open SQL transactions is limited to 5. Per the [Licensing FAQs](https://www.cockroachlabs.com/docs/stable/licensing-faqs):

| License            | Throttling after expiration |
| ------------------ | --------------------------- |
| Enterprise         | Never throttles             |
| Enterprise Free    | 30 days after expiration    |
| Enterprise Trial   | 7 days after expiration     |
| No license entered | 7 days after cluster initialization |

Single-node clusters started with `cockroach start-single-node` or `cockroach demo` do not need a license and are not throttled.

------

### Monitoring Metric

```
seconds.until.enterprise.license.expiry
```

Seconds until the license expires. The metric is `0` if there is no license, and negative if the license has already expired. In Prometheus output the name is `seconds_until_enterprise_license_expiry`.

The current license can also be checked with SQL:

```sql
SHOW CLUSTER SETTING enterprise.license;
```

### Alert Rule

| Tier     | Definition                                                   |
| -------- | ------------------------------------------------------------ |
| WARNING  | Greater than 0 and less than 1814400 seconds (3 weeks) until license expiry |
| CRITICAL | Greater than 0 and less than 259200 seconds (3 days) until license expiry |
| CRITICAL | Less than or equal to 0 (no license, or license already expired) on a multi-node cluster |

### Alert Response

Renew the license, then apply the new key:

```sql
SET CLUSTER SETTING enterprise.license = '<new license key>';
```

DB Console, log messages and notices returned to SQL clients also report upcoming license expiration.

---------------------------------

# Alert: Telemetry Not Reported (Enterprise Free / Enterprise Trial)

### Purpose of this Alert

Clusters running an **Enterprise Free** or **Enterprise Trial** license must send telemetry to Cockroach Labs. Such clusters are throttled after 7 days without sending telemetry. The 7-day grace period applies when the license is first added and any time telemetry is interrupted. The cluster setting `diagnostics.reporting.enabled` is ignored for Free and Trial licenses, so telemetry cannot be disabled on those licenses; however, network egress controls (firewalls, proxies) can still block it.

------

### Monitoring Metric

> **TODO (verify):** No metric that reports the last successful telemetry upload was found in the CockroachDB metrics reference. Confirm whether one exists before implementing a metric-based rule. Until then, monitor DB Console and the CockroachDB logs for telemetry / throttling warnings, and verify that cluster nodes have outbound HTTPS access to the Cockroach Labs telemetry endpoint.

### Alert Rule

| Tier     | Definition                                                   |
| -------- | ------------------------------------------------------------ |
| WARNING  | Telemetry or throttling warning present in DB Console or logs |

### Alert Response

Restore outbound network access for telemetry, or upgrade to a paid Enterprise license (telemetry can be disabled on a paid Enterprise license).

---------------------------------

# Alert: Security Certificate Expiration

### Purpose of this Alert

Avoid security certificate expiration.

------

### Monitoring Metric

```
security.certificate.expiration.ca
security.certificate.expiration.client-ca
security.certificate.expiration.client
security.certificate.expiration.ui-ca
security.certificate.expiration.node
security.certificate.expiration.node-client
security.certificate.expiration.ui
```

Expiration timestamp in seconds since Unix epoch for the certificate. `0` means no certificate or error. On the `/metrics` Prometheus endpoint (preview) these are reported as a single metric, `security_certificate_expiration`, with a `certificate_type` label.

Set the alert for each type of certificate in use. Because the metric is a timestamp, the rule compares `(metric value - current time)` to the thresholds and ignores a value of `0`.

### Alert Rule

| Tier     | Definition                                                   |
| -------- | ------------------------------------------------------------ |
| WARNING  | Less than 1814400 seconds (3 weeks) until certificate expiry |
| CRITICAL | Less than 259200 seconds (3 days) until certificate expiry   |

### Alert Response

Rotate the expiring certificates.
