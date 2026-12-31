---
name: review-mongodb
description: Use when reviewing MongoDB document models, validators, driver operations, change streams, aggregation pipelines, indexes, migrations, consistency, or sharding behavior.
---

# Review MongoDB changes

Trace the driver's serialized BSON, collection configuration, and deployed topology where known. Compare a representative existing document with one written by the new code. Follow both through filters, updates, projections, and deserialization.

## Check document and write semantics

- Compare mapped field names, BSON types, missing fields, explicit nulls, defaults, and identifiers. Check whether a replacement write drops fields maintained by other writers or versions.
- For array predicates, determine whether conditions must match the same element. Trace which elements positional updates and array filters modify. Check whether repeated appends can grow a document without a bound.
- For concurrent changes, examine the write filter and update operators together. A single atomic write can still overwrite a value computed from a stale read. Verify expected versions, matched counts, upsert uniqueness, and retry behavior.
- For invariants spanning documents, trace partial completion, session propagation, and transaction retries. Check read preference, read concern, and write concern against the caller's actual consistency needs.

## Verify collection guarantees

- Test the validator against a new document and an update to a legacy document that already violates it. Check `validationLevel` and `validationAction` to determine which writes are checked, logged, or rejected.
- Trace missing and null keys through sparse or partial index membership and the actual unique key. For sharded collections, verify the shard key prefix and whether uniqueness of the full tuple enforces the business rule across shards.
- If correctness depends on expiry, check what readers can see between the TTL deadline and background deletion. Compare that delay with the retention requirement.

## Trace recovery

- For bulk writes, use ordering, transaction scope, and driver results to separate successful, failed, unattempted, and uncertain operations. Check which effects a retry could repeat.
- For change streams, trace a crash between processing an event and persisting its resume token. Check for skipped events, how replays are deduplicated, and how the consumer recovers when the oplog no longer covers the token.

## Trace query shape

- Follow document counts and field availability through `$match`, `$unwind`, `$lookup`, grouping, sorting, and limits. Check whether empty arrays disappear or joined rows multiply totals.
- At realistic cardinalities, check stage memory, disk spill settings, and individual result document size. Treat `$merge` and `$out` as writes and trace their target collections and retry behavior.
- Compare filters and sort order with compound index prefixes, multikey fields, partial filters, and collation. For sharded collections, check routing using the actual shard key.
- Use available explain output to compare keys and documents examined with results returned. Estimate fan-out using realistic cardinality. Avoid recommending indexes from field names alone.

Return findings with the changed location, minimal document or operation sequence, expected versus actual result, and a fix or regression check. Identify unknown topology or index assumptions. Keep live collections unchanged.
