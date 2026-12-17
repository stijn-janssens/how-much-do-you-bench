---
name: dbt-incremental-models
description: Build or fix dbt incremental models, duplicate handling, late-arriving updates, downstream aggregates, and executable data tests.
---

# Incremental must agree with full recomputation

1. Inspect the dbt and adapter versions, project configuration, model SQL, sources, and existing tests. Use `ref` and `source` rather than hard-coded relations.
2. dbt commands are slow (each start-up takes several seconds). Read the files first, write the whole change, then run `dbt build --select <model>+` with `-q` or piped through `tail -30`. Never run `dbt deps`, `dbt docs`, or a full project build unless needed, and don't loop on many small runs.
3. Define the target grain and true `unique_key`. Declaring `unique_key` does not validate uniqueness or deduplicate the incoming batch.
4. Deduplicate source changes deterministically before applying them. Select a strategy supported by the installed adapter that replaces or merges existing keys; append is wrong when existing records can change.
5. Make SQL valid for both `is_incremental()` branches, including first run and empty target. A strict `updated_at > max(updated_at)` filter misses equal-timestamp arrivals and older corrections. Use an evidence-based overlap or change feed and idempotent key-based writes.
6. When facts change, recompute every affected aggregate group, including the old group if a record moves between dates or dimensions. Do not add another aggregate row for a group that already exists.
7. Define delete and schema-change behavior explicitly. A full refresh may repair existing corruption, but it is not a replacement for fixing incremental logic.
8. Add executable tests for key uniqueness, non-null required fields, relationships, and business invariants in the syntax supported by the installed dbt version. Descriptions alone are not tests.
9. Run a targeted `dbt build --select <model-and-affected-consumers>` using the project's profile. Compare first build, unchanged rerun, new row, update, and late arrival against a full recomputation in an isolated target. Do not destructively refresh production to make the comparison.

References:
- https://docs.getdbt.com/docs/build/incremental-models
- https://docs.getdbt.com/docs/build/data-tests
