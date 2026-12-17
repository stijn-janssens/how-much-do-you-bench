---
name: dbt-contracts
description: Use for dbt data tests, schema contracts, incremental models, late updates and batch replay.
---
Read dbt_project.yml, model SQL, YAML descriptions at every level, sources and installed dbt version. Preserve model outputs when asked for tests only.

For each documented rule choose a test that actually fails on a bad row. Use native generic tests in the installed syntax. Uniqueness, relationships and accepted_values can allow NULL, so add not_null where required. Include all allowed values, even unseen ones. Test strict vs inclusive boundaries. Do not invent business constraints.

A missing group has no row to test. Add a singular SQL test in the configured tests directory returning violating rows from ref(). For continuous daily history, use distinct dates, lag(day) over (order by day) in a CTE, then filter date_diff('day', prev_day, day) > 1 in DuckDB. Partition by entity only if required. Respect explicit horizon and calendar rules.

For incremental work, identify the business key, event version and arrival clock separately. Rank each key deterministically before merging. Revisit late arrivals and equal cutoffs without regressing newer state. Reconcile both missing and extra keys, multiplicity and values with a full-history reference.

Run the specified build or replay. Check test discovery. In an isolated copy with safe paths, exercise a violating case and a valid boundary. Leave clean inputs and a green valid build.
