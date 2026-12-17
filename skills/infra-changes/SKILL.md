---
name: infra-changes
description: Use for Terraform networking, Kubernetes state moves, container builds and secret handling.
---
Inspect local manifests, actual state and supported CLI flags. Preserve existing interfaces and scope. Check the end-to-end behavior and repeatability.

Terraform: trace client to listener, target group, attachment, application port and health path. Check subnets, VPC, routes, source-group ingress and egress. Preserve private resources. Prefer references over literal IDs. Format and validate locally. Do not apply unless requested.

Kubernetes: inventory namespaced resources including secrets, service accounts, bindings, config and storage. Stop writers before copying mutable data. Protect PV data and reclaim policy before deletion. Recreate desired resources without generated metadata. Verify claims, contents, selectors, references and readiness at destination before removing any authorized source. Update deployable manifests, never embed credentials.

Images: inspect builder support. Use build secrets or prepare derived artifacts outside the image in an isolated directory. Allowlist build inputs. Never bake secrets into layers, context, args, ENV or history. Deleting a copied secret in a later layer leaves it recoverable. Test a clean rebuild with changed inputs and compare runtime outputs. Do not print secret values.
