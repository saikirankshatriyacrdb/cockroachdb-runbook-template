# Transactions: Retries

> Reviewed for CockroachDB v26.4 (December 2026).

> **Applicability:** Self-hosted and CockroachDB Cloud.



### About Transaction Retries

A database transaction that is forced to restart will either be retried automatically by CockroachDB on the server side, or may receive a [retry error](https://docs.cockroachlabs.com/docs/stable/transaction-retry-error-reference) `40001` to the client and then the transaction must be retried on the client side by the application logic.

By default, CockroachDB runs transactions at `SERIALIZABLE` isolation. CockroachDB also supports [`READ COMMITTED`](https://docs.cockroachlabs.com/docs/stable/read-committed) isolation, enabled by default in v26.4 via the `sql.txn.read_committed_isolation.enabled` cluster setting and requested per transaction or session. `READ COMMITTED` transactions do not return `RETRY_SERIALIZABLE` errors and do not need client-side retry logic for serialization conflicts, but they can still return `40001` in limited cases (e.g. deadlocks, or when a statement has already streamed results to the client). Cockroach Labs does not recommend switching to `READ COMMITTED` unless there is a specific need.



### Automatic Server Side Retries

An automatic server side retry is relatively inexpensive. The statement is retried within the existing transaction, which has had its timestamp changed.

A server side retry avoids an extra network roundtrip to the client.

CockroachDB [automatically retries](https://docs.cockroachlabs.com/docs/stable/transactions#automatic-retries) individual statements ([implicit transactions](./transaction-implicit-explicit.md)) and transactions sent from the client as a single batch, as long as the results sent to the client stay below the results buffer size (16 KiB by default, configurable with the `sql.defaults.results_buffer.size` cluster setting or the `results_buffer_size` connection parameter).



### Client Side Retries

Client-side retries have higher performance overhead than the automatic server side retries. CockroachDB will make the best effort to retry automatically, however it can only be done if the transaction is sent in a single round trip and only if no result has been returned to the client yet (the opportunity for automatic retry is lost once the results buffer overflows and the client receives any result). If an application uses multi-statement transactions that have long running selects with large scans and/or produce large result sets - it would make client retries very likely, with an associated performance overhead.



### Useful Resources

 [Client-side retry handling](https://docs.cockroachlabs.com/docs/stable/transaction-retry-error-reference#client-side-retry-handling)

 [Minimize transaction retry errors](https://docs.cockroachlabs.com/docs/stable/transaction-retry-error-reference#minimize-transaction-retry-errors)
