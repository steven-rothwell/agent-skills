---
name: review-database
description: Use when reviewing changes to persisted data, queries, transaction boundaries, schema migrations, backfills, or compatibility across application versions and data stores.
---

# Review database changes

Start with the invariant the application relies on, such as one payment per order or a balance equal to the sum of posted entries. Identify every affected reader and writer, including jobs and older deployments. Trace the actual constraints, defaults, and transaction boundaries that enforce it.

## Test the invariant

- **Concurrent writes** — interleave two requests operating on the same record. Check which predicates or constraints still hold at write time, how conflicts are detected, and how the caller handles zero affected records or duplicate keys.
- **Shared limits** — interleave writes to different records that share an invariant. With one quota slot left, let both requests read availability before either inserts. Identify what prevents both commits under the configured isolation level and how the losing request recovers.
- **Partial completion** — trace failure between writes, after commit but before acknowledgement, and during retries. Include external messages, cache updates, and other stores outside the transaction. Verify replay and recovery against the business invariant.
- **Read semantics** — compare filtering, join cardinality, missing and null values, deterministic ordering, and pagination on representative data. Check scope boundaries and whether stale reads affect a later decision.
- **Growth and retention** — estimate reads, writes, round trips, and retained data as records accumulate. Tie concerns to a known workload, unbounded operation, or measurable change.

## Walk the rollout

For schema or data changes, compare old and new readers and writers against existing, partially migrated, and new records. Check how a backfill handles concurrent updates, interruption, restart, and duplicate or invalid legacy values. Establish what rollback would read or lose after new writes. Flag destructive cleanup that precedes the last dependent reader.

Use available schema, fixtures, and migration tests. Keep production data untouched. Leave engine-specific plan and locking claims to evidence from the configured engine.

Return each finding with the changed location, a minimal data example or operation sequence, the resulting violation, and a fix or verification step. State which deployment or consistency assumptions are unknown.
