---
name: scd-and-temporal-data
description: Implement slowly changing dimensions, historical prices, effective-dated joins, and as-of reports without overwriting history or multiplying facts.
---

# Preserve the state that applied then

1. Determine whether the requirement needs current state (SCD type 1: overwrite) or historical versions (SCD type 2: expire the old version and insert a new one).
2. Identify the entity's business key, tracked attributes, effective timestamp, and deterministic tie-breaker. Distinguish business effective time from ingestion time; they answer different questions.
3. For type 2, store a version key and validity interval. Prefer half-open intervals `[valid_from, valid_to)` and a documented open-ended representation. Detect attribute changes null-safely.
4. Apply changes atomically. An unchanged or replayed record must not create another version. Define how late arrivals, deletes, corrections, and same-timestamp conflicts affect existing intervals.
5. Join facts using the business key and event time:

```sql
ON f.entity_id = d.entity_id
AND f.event_at >= d.valid_from
AND (f.event_at < d.valid_to OR d.valid_to IS NULL)
```

6. If the source contains only effective-start records, select the latest start not after the fact time. DuckDB `ASOF LEFT JOIN` can express this after duplicate starts are resolved. If explicit end times exist, also enforce expiration; do not bridge invalid gaps.
7. Verify no overlapping intervals, at most one current version per key, and at most one applicable dimension row per fact. Check before-first-version, exact-change-time, gaps, late arrivals, null attributes, and replay. Keep unmatched facts visible unless the contract excludes them.

8. In dbt, SCD2 is usually a snapshot: `strategy='timestamp'` with `updated_at`, or `strategy='check'` with `check_cols`, plus `unique_key`. Snapshots add `dbt_valid_from`/`dbt_valid_to`; check which snapshot syntax (YAML or `{% snapshot %}` block) the installed version uses. If the task wants a model instead, build versions with `lag`/`lead` over the change history. Run `dbt snapshot`, then rerun it with the same data to prove it adds nothing.

References:
- https://docs.getdbt.com/docs/build/snapshots
- https://duckdb.org/docs/stable/guides/sql_features/asof_join
