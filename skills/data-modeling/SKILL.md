---
name: data-modeling
description: Design or repair relational and dimensional models, choosing fact grain, business and surrogate keys, relationships, and aggregation rules.
---

# Model the business grain

1. Describe each table as "one row per ..." before choosing keys or joins. Distinguish events, entity state, periodic snapshots, and pre-aggregated measures.
2. Identify business keys, their scope, nullability, and stability. Use surrogate keys when necessary for dimension versions or integration, not as a substitute for enforcing business uniqueness.
3. Separate facts from descriptive dimensions when useful. A fact's dimension references must resolve to at most one intended dimension row. Model many-to-many relationships explicitly with a bridge and a documented allocation rule.
4. Classify measures: additive amounts, semi-additive balances that cannot be summed across time, and non-additive ratios or distinct counts. Recompute ratios from their components at the requested grain.
5. Preserve source traceability and define units, timezone, currency, null semantics, and update/delete behavior. Do not combine different grains in one table without an explicit contract.
6. Choose normalization for transactional integrity and dimensional presentation for analytics as the task requires. Keep existing consumers compatible; do not redesign unrelated layers.
7. Validate key uniqueness, required fields, foreign-key coverage, join cardinality, and reconciled measures. Test a dimension with multiple versions and an entity with multiple facts.

For historical attributes, use the `scd-and-temporal-data` skill instead of joining every fact to today's dimension state.
