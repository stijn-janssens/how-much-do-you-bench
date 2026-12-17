---
name: dbt-incremental-models
description: Build or fix dbt incremental models, duplicate handling, late-arriving updates, downstream aggregates, and executable data tests.
---

# Incremental must agree with full recomputation

1. Inspect the dbt and adapter versions, project configuration, model SQL, sources, and existing tests. Use `ref` and `source` rather than hard-coded relations.
2. Define the target grain and true `unique_key`. Declaring `unique_key` does not validate uniqueness or deduplicate the incoming batch.
3. Deduplicate source changes deterministically before applying them. Select a strategy supported by the installed adapter that replaces or merges existing keys; append is wrong when existing records can change.
4. Make SQL valid for both `is_incremental()` branches, including first run and empty target. A strict `updated_at > max(updated_at)` filter misses equal-timestamp arrivals and older corrections. Use an evidence-based overlap or change feed and idempotent key-based writes.
5. When facts change, recompute every affected aggregate group, including the old group if a record moves between dates or dimensions. Do not add another aggregate row for a group that already exists.
6. Define delete and schema-change behavior explicitly. A full refresh may repair existing corruption, but it is not a replacement for fixing incremental logic.
7. Add executable tests for key uniqueness, non-null required fields, relationships, and business invariants in the syntax supported by the installed dbt version. Descriptions alone are not tests.
8. Run a targeted `dbt build --select <model-and-affected-consumers>` using the project's profile. Compare first build, unchanged rerun, new row, update, and late arrival against a full recomputation in an isolated target. Do not destructively refresh production to make the comparison.

References:
- https://docs.getdbt.com/docs/build/incremental-models
- https://docs.getdbt.com/docs/build/data-tests
