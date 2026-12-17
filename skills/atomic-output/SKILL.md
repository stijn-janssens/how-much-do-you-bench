---
name: atomic-output
description: Use for crash-safe exports, reruns, file publication, Bash rotation and retention.
---
Derive scope from arguments, including date rollovers. Use a half-open interval for timestamps. Keep header, encoding, quoting, order, precision, filenames and empty-output behavior. Rebuild the correct scope from its source on every run, even if an old file exists.

A consumer can observe the target mid-write. For Python use tempfile.NamedTemporaryFile(mode="w", newline="", dir=target.parent, suffix=".tmp", delete=False). Write a complete result, flush and close within the context. Only after successful close use os.replace(temp_path, target). Clean up your own temp file in finally, propagate errors. Never append, unlink or open the final path for writing before success. Avoid cross-filesystem moves. Exercise a failed write on a disposable copy. The old output must remain byte-identical or absent. Run twice, compare contents, regenerate all requested periods.

For shell jobs, inspect directory depth, file types, names, links, timestamps and archive collisions. Restrict find to exact roots, quote paths and use NUL-safe traversal. Distinguish elapsed time from rounded days. Publish verified compression before removing its source. Preserve existing archives and unrelated files. Test repeat runs including no matches.
