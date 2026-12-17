---
name: python-pipelines
description: Use for Python parsing, vendor formats, time zones, partitions, performance and batch transformations.
---
Read the function contract and local documentation, including cross-references. Build one mapping per format with explicit units, nulls and inclusion rules. Distinguish missing from zero. Do not double-count cached or nested components. Use robust parsers for headers, quoted fields, delimiters, separators and totals. Exercise unseen inputs.
For event time, inspect source offsets and target zone per entity. Convert aware instants using zoneinfo before grouping. Test both sides of daylight changes and date rollover. Account for each input exactly once.
For performance, prune directories and columns before opening files. Push filters into scans, preserve exact semantics, and handle missing partitions and empty inputs. Never persist stale results. Compare the original and new command on the same inputs using elapsed time and whole-output checks. Avoid dumping rows.
