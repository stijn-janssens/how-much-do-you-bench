---
name: sql-grain
description: Use for SQL reports, DuckDB transformations, joins, NULLs, revenue and temporal history.
---
Define the output grain and natural key. Compare counts, distinct keys and measures before and after each join. Preaggregate one-to-many sides or use EXISTS. Never hide fan-out with DISTINCT on measures.
Keep unmatched rows when required. Put optional-side filters in ON. Prefer NOT EXISTS over nullable NOT IN. Check unknown values, empty groups and zero denominators. Use full year-month keys and a calendar spine only when required.
For effective dates match entity and latest valid_from <= event time, using ASOF or nonoverlapping [start, next_start) intervals. Keep ties deterministic. Prove each input line contributes exactly once and check missing prices explicitly. Use fixed-point arithmetic and round at the specified grain.
Verify totals independently against base facts and test a change boundary. Preserve query markers, aliases, output order and the actual runner. For DuckDB use ordinary SQL strings, never Python r prefixes within SQL.
