---
name: duckdb-engineering
description: Work with DuckDB SQL and Python connections, persistent databases, transactional schema migrations, bulk imports, and exports without losing existing data or constraints.
---

# Safe DuckDB changes

1. Identify the real database path and installed DuckDB version. Inspect tables, columns, defaults, constraints, and dependent objects before modifying anything. Do not accidentally connect to a new database or `:memory:`.
2. For schema evolution, prefer supported `ALTER TABLE` operations over recreating the database or table. Preserve existing rows, keys, defaults, constraints, and object names. Check version-specific DDL limitations first.
3. Wrap related DDL and DML in an explicit transaction. On failure, roll back and propagate the error; always close the connection. A connection context manager is not a substitute for verifying transaction semantics.
4. If rebuilding is truly necessary, explicitly reconstruct required metadata, copy with named columns and checked casts, and verify row counts and constraints before swapping. Do not assume `CREATE TABLE AS SELECT` copies constraints or defaults.
5. Parameterize data values through the Python API. SQL identifiers require controlled quoting or allowlisting; placeholders are not identifier substitution.
6. Use set-based SQL and bulk CSV/Parquet readers rather than Python row loops. Specify types when inference can corrupt identifiers, decimals, or timestamps. Use tolerant casts only with explicit invalid-row detection.
7. Reopen the database to verify persistence, inspect the final schema, compare unchanged data, and execute the migration twice. The second run must not duplicate rows or destroy state.

References:
- https://duckdb.org/docs/stable/sql/statements/alter_table
- https://duckdb.org/docs/stable/sql/statements/transactions
- https://duckdb.org/docs/stable/clients/python/overview
