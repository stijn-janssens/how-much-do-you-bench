---
name: python-data-engineering
description: Implement Python ingestion, normalization, timestamp handling, and tabular transformations with explicit schemas, bounded memory, and observable errors.
---

# Python transformations with explicit contracts

1. Read the existing entrypoint and dependency versions. Preserve CLI arguments, callable signatures, paths, and output formats.
2. Parse with format-aware libraries: `csv` for CSV, `json` for JSON, and the project's existing tabular tools. Do not split CSV by commas or treat a formatted text table as CSV without checking its grammar.
3. Normalize each source into one documented schema. Keep identifiers as strings when leading zeros matter, distinguish absent fields from zero, and convert units only using documented rules.
4. Parse timestamp offsets explicitly. Convert instants to the reporting timezone before grouping by local day or hour. Do not treat naive local timestamps as UTC by assumption; handle ambiguous and nonexistent DST times according to the source contract. A local day is `[local midnight, next local midnight)`, which is 23 or 25 hours on DST change days. Bucket each instant by converting it with `zoneinfo` (or SQL `AT TIME ZONE`), never by adding a fixed offset. Include days with no events if the report lists every day in a range.
5. Use `Decimal` or database decimals for exact monetary calculations. Preserve precision until the required rounding stage.
6. Push large filters and aggregations into the database or use existing vectorized operations. Stream or chunk large inputs when appropriate; do not load everything merely to select a small subset.
7. Use context managers for files and explicitly manage database transactions. Fail with actionable context on malformed records; quarantine only if the contract defines it. Never broadly catch exceptions and emit plausible empty output.
8. Check representative input formats, empty input, malformed values, missing fields, DST/date boundaries, and deterministic output. Run the actual entrypoint as well as focused checks.

References:
- https://docs.python.org/3/library/csv.html
- https://docs.python.org/3/library/zoneinfo.html
- https://docs.python.org/3/library/decimal.html
