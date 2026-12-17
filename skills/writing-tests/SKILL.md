---
name: writing-tests
description: Write unit or rule tests (pytest, dbt tests, SQL checks) for business rules such as ledger, accounting, pricing, or validation logic so the tests catch real bugs.
---

1. Find the existing test runner, layout, fixtures, and naming conventions (`pytest.ini`, `pyproject.toml`, `conftest.py`, existing `test_*.py`). Put new tests where the runner discovers them. Confirm that the runner collects them (`pytest --collect-only -q`).
2. List each rule from the spec as one or more tests, with expected values computed by hand from the spec, never by calling the code under test. Name tests after the rule.
3. Cover the cases that break naive code: boundary values (exactly at a limit, zero, negative), rounding and Decimal precision, empty input, duplicates, wrong sign or side (debit/credit), unbalanced entries, missing accounts, dates at period edges, and the invalid input each rule must reject (`pytest.raises` with the specific error).
4. For ledger/accounting rules: every transaction's debits equal credits; balances equal the sum of postings; amounts are exact decimals; reversals and corrections net to zero; nothing posts to a closed period.
5. Tests must fail on a buggy implementation. Check this by temporarily breaking one rule (in a scratch copy, or revert right after) and confirming at least one test fails, then restore it. Do not change the implementation to fit wrong tests, or the tests to fit a bug, unless the task asks for a fix.
6. Keep tests deterministic and fast: no network, no wall clock (inject dates), no dependency on test order. Run the full suite at the end.
