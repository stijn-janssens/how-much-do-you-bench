---
name: terraform-refactoring
description: Rename, re-key, move, or split Terraform resources and modules (count to for_each, new addresses) without destroying or recreating real infrastructure.
---

1. Run `terraform init` (offline if providers are vendored) and `terraform state list`. Read the current addresses and the `plan` before editing.
2. Change the config, then tell Terraform where every existing object went. Prefer `moved { from = ... to = ... }` blocks in the config (Terraform ≥1.1), one per instance, e.g. `aws_x.a[0]` → `aws_x.a["web"]`. Use `terraform state mv` only if the task forbids config changes or the version is older.
3. For count → for_each, pick keys that are stable and unique (names, not list positions). Map every old index to its new key explicitly; never rely on order.
4. `terraform plan` must show `0 to add, 0 to change, 0 to destroy` (moves only) unless the task asks for a real change. Any destroy/create means a missing or wrong move. Use `-refresh=false` or `-lock=false` only if the environment requires it.
5. Don't edit `terraform.tfstate` by hand, delete state, or run `apply` with replacements to make the plan clean. Keep `moved` blocks in the config unless told to remove them. If the run needs it, apply and confirm a second plan is empty.
