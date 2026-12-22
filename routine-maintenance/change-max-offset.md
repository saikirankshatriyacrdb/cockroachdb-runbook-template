# Procedure:  Change --max-offset

> Reviewed for CockroachDB v26.4 (December 2026).

### About this Procedure

 **< UNDER CONSTRUCTION >**



`--max-offset` is a node-level `cockroach start` [flag](https://www.cockroachlabs.com/docs/stable/cockroach-start) (default `500ms`), so each node must be restarted to pick up a new value. In current versions the change *can* be rolled: nodes may temporarily run with different `--max-offset` values, but only for the purpose of updating the setting across the cluster in a rolling fashion. [Stop](./node-stop.md) and [restart](./node-start.md) one node at a time with the new `--max-offset` value until all nodes run with the same value.

Raising `--max-offset` increases the time to recovery of failures and the frequency of uncertainty-based read restarts. See also [clock management](../system-overview/clock-management.md).

