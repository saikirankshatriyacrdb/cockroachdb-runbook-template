# Transactions: Implicit vs. Explicit



### Definitions of Implicit and Explicit Transactions

An *implicit transaction* is a single SQL statement transaction that doesn't use `BEGIN` / `COMMIT` block and is committed automatically.

An *explicit transaction* is using a `BEGIN` / `COMMIT` block and may contain one or multiple SQL statements.


Implicit transactions, and explicit transactions sent to the server as a single batch, are eligible for [automatic server side retries](./transaction-retires.md#automatic-server-side-retries).
