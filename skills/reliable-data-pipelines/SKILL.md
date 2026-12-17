---
name: reliable-data-pipelines
description: Make ETL jobs, backfills, and file exports idempotent, transactional, deterministic, and safe to rerun or recover after partial failure.
---

# Design for the second run and the failed run

1. Identify the logical batch key, source scope, destination state, and success condition. Use explicit date/period arguments rather than today's date when processing historical batches.
2. Choose idempotent writes: upsert by stable key, replace the complete requested partition, or regenerate the complete requested artifact. Appending blindly and skipping any existing file are not correctness guarantees.
3. Use database transactions for related mutations. Publish files through a temporary file in the destination filesystem followed by atomic replacement. Keep the prior valid artifact intact until the replacement is ready.
4. Do not claim a transaction covers both database and filesystem state. Choose an explicit recovery protocol; for multiple artifacts, use staging plus a manifest or other supported publication mechanism if consumers need a consistent set.
5. Advance checkpoints only after required writes and validation succeed. An event-time maximum is not necessarily a safe ingestion cursor. Define overlap, deduplication, late arrivals, and deletion handling.
6. Preserve unrelated rows, partitions, files, and metadata. Validate cleanup targets and quote paths; never delete broadly to obtain a clean run.
7. Make ordering, filenames, schema, decimal formatting, timezone, and date bounds deterministic. Emit actionable failures, not success-shaped partial outputs.
8. Execute the actual job twice for the same batch; compare data and artifacts. Also exercise an existing stale artifact, a source correction, an empty batch, and failure before publication. Verify the recovery run produces the same final state as a clean run.
