---
name: polars-vectorization
description: Replace Python loops, map_elements, apply, or row iteration in polars (or pandas) code with native vectorised expressions that give identical output.
---

1. Before you change anything, save the current output on the real or a representative input as a reference, and time it.
2. Express logic as polars expressions: `pl.when().then().otherwise()`, `.str.*`, `.dt.*`, `.list.*`, `group_by().agg()`, `.over()` for per-group values, `join`/`join_asof` instead of dict lookups, `.shift()`/`.cum_sum()` instead of carried-over loop state. Use `pl.scan_*` with `.collect()` for large files.
3. Keep semantics exact: null handling (Python `None` vs NaN), integer vs float division, rounding mode (`round` half-to-even vs Python), dtypes (Int64 vs Int32, Decimal), string trimming and case, row order (`maintain_order=True` in group_by, explicit `sort`), and the column order and names of the output.
4. No `map_elements`, `apply`, `iter_rows`, `to_dicts` loops, or Python UDFs left in hot paths. Grep for them when you're done.
5. Compare with the reference using `df.equals(ref)` or `polars.testing.assert_frame_equal` (and `check_dtypes=True`), plus edge cases: empty frame, all-null group, ties. Then time again and confirm the speedup. Check the API against the installed polars version (`pl.__version__`); names changed across versions (e.g. `groupby` → `group_by`, `apply` → `map_elements`).
