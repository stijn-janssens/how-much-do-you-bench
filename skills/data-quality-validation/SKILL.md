---
name: data-quality-validation
description: Validate data transformations, migrations, and reports using key constraints, reconciliation, boundary cases, and tests that actually detect bad data.
---

# Prove the contract, not just successful execution

1. Translate the requested behavior into observable invariants: exact schema and types, grain, uniqueness, required fields, relationships, accepted values, totals, and preserved state.
2. Profile relevant input data before changing code. Compare row counts with distinct-key counts and inspect duplicates, nulls, and unmatched joins.
3. Use the repository's actual runner and focused tests first. A zero exit status is insufficient if tests were not discovered or the command only compiled the model.
4. Construct a few discriminating cases: empty input, null versus zero, duplicate key, same-timestamp update, exact temporal boundary, late arrival, and rerun where relevant. Expected results must come from the contract, not from copying the implementation.
5. Compare output rows at their grain and reconcile measures to the source. For floating-point results use a justified tolerance; for keys and exact money require exact agreement.
6. For migrations, verify unchanged records and metadata after reopening storage. For incremental jobs, compare with isolated full recomputation. For performance work, verify equivalent results alongside the measured improvement.
7. When adding a data test, demonstrate that deliberately invalid fixture data fails it in an isolated environment, then restore valid data and confirm success. Never corrupt the real dataset for this check.
8. Report what ran, what it proved, and any validation blocked by missing infrastructure. Do not claim a benchmark pass from static inspection.
