---
name: sql-correctness
description: Write or debug SQL joins, aggregates, deduplication, and reports where NULLs, row grain, ties, or numeric precision affect correctness.
---

# Correct SQL before clever SQL

1. State the required output grain and inspect source keys, types, nulls, and duplicate counts.
2. Check join cardinality before aggregating. A one-to-many join can multiply amounts. Pre-aggregate or deduplicate at the intended key; do not hide a wrong join with `DISTINCT`.
3. Handle SQL's three-valued logic deliberately:
   - Use `IS NULL`, not `= NULL`.
   - `COUNT(*)` counts rows; `COUNT(column)` excludes nulls.
   - Aggregates usually ignore nulls; `SUM` over no values is null.
   - `NOT IN` can reject every candidate if its subquery contains null. Prefer correlated `NOT EXISTS` for an anti-join.
   - A right-side filter in `WHERE` can turn a left join into an inner join. Put match restrictions in `ON` when unmatched left rows must survive.
4. Use `COALESCE` only where the business contract equates missing with a specific value. Protect division with `NULLIF(denominator, 0)` and define the required zero-denominator result.
5. Deduplicate with an explicit business key and deterministic ordering, such as update timestamp plus a stable tie-breaker. Do not choose arbitrary winners.
6. Use decimal arithmetic for money, explicit casts where needed, and round at the documented stage. Choose explicit window frames for running totals.
7. Revenue metrics (gross, net, recognised): use the local definition. Typically net subtracts refunds, returns, discounts, and cancellations, each aggregated at its own grain before joining to orders. Decide explicitly on tax, shipping, test/internal orders, currency (convert with the rate valid on the transaction date), and the date a refund counts on (order date versus refund date).
8. Validate empty input, null keys, duplicate matches, ties, and exact date boundaries. Compare both output rows and totals; equal totals alone can hide incorrect attribution.

Dialect reference: https://duckdb.org/docs/stable/sql/
