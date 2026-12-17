---
name: query-and-file-performance
description: Optimize analytical SQL or Python file scans using measured plans, partition pruning, predicate and projection pushdown, and bounded memory while preserving exact results.
---

# Read less, then measure

1. Record the required output and performance target. Measure the existing entrypoint on representative data before optimizing; preserve a result baseline.
2. Inspect the query plan and actual file layout. Use `EXPLAIN` and, when safe to execute, `EXPLAIN ANALYZE` to find excess scans, row expansion, expensive sorts, or repeated work.
3. Restrict input files to the requested partitions before reading them. Hive-style partition columns can support pruning, but verify that the engine recognizes them. Do not read every file into Python and filter afterward.
4. Push filters and column selection into Parquet readers or SQL. Use direct typed range predicates on partition columns; casts or functions may prevent pruning. Confirm with the plan or scan metrics rather than assuming.
5. Derive scan bounds correctly: a local reporting day may span multiple UTC partitions, and rolling windows need preceding data. Include all required partitions, then apply the exact event-time filter.
6. Aggregate early at a compatible grain and avoid Python row loops, needless materialization, and repeated reads. Do not assume transactional-database indexing advice applies to DuckDB analytical scans.
7. Re-run the same entrypoint and compare complete results, schema, ordering, and precision. Measure the exact requested threshold, including files or bytes scanned if that is the requirement. Account for cache effects with comparable runs.
8. Check missing partitions, empty windows, range boundaries, and increasing history. Do not achieve speed by dropping required rows or hard-coding known dates.

References:
- https://duckdb.org/docs/stable/guides/file_formats/parquet_import
- https://duckdb.org/docs/stable/data/partitioning/hive_partitioning
- https://duckdb.org/docs/stable/guides/performance/overview
