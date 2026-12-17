---
name: kubernetes-operations
description: Change Kubernetes workloads with kubectl and manifest files, including moving resources between namespaces, preserving persistent volume data, handling Secrets and ConfigMaps, and keeping `kubectl apply` manifests in sync with the live cluster.
---

# Change the cluster without losing state

1. Inventory before you change anything. `kubectl get all,configmap,secret,pvc,serviceaccount,role,rolebinding,networkpolicy,ingress,cronjob -n <ns> -o wide` misses some kinds, so also run `kubectl api-resources --namespaced=true -o name` and list each kind. List cluster-scoped objects that point into the namespace: PersistentVolumes (`spec.claimRef`), ClusterRoleBindings (subjects), webhooks. Compare the live objects with the manifest files; the live cluster may contain objects or values the files lack.
2. Save the live state first: `kubectl get <kind> <name> -n <ns> -o yaml > backup/...`. Do not put these backups where a deploy command reads them.
3. Namespaces cannot be renamed and objects cannot be moved. To move, recreate each object in the target namespace, verify, then delete the old one. Strip server-set fields before recreating: `metadata.uid`, `resourceVersion`, `creationTimestamp`, `managedFields`, `ownerReferences`, `status`, and the `kubectl.kubernetes.io/last-applied-configuration` annotation. Update every in-namespace reference: `namespace:` fields, RoleBinding subjects, DNS names such as `svc.<ns>.svc.cluster.local`, and env values.
4. Persistent data outlives pods only if you protect it. Before deleting a PVC or namespace, check the bound PV's `persistentVolumeReclaimPolicy`; if it is `Delete`, patch it to `Retain` first. To rebind a retained PV to a new claim, clear or rewrite `spec.claimRef` (namespace and name, remove uid) so the PV becomes Available, then create the PVC with the same `storageClassName`, access modes, size, and `volumeName`. Confirm the PVC is `Bound` to the same PV and the data directory is unchanged. Never delete a PV or its backing path to get a clean run.
5. Workload state stored on the volume (checkpoints, processed-file markers, offsets, databases) must move with the volume. Starting a fresh volume makes a job reprocess or lose input. Stop writers (scale to 0) before you swap volumes so two pods never write the same data.
6. Secrets: copy the live Secret by reading it from the cluster (`kubectl get secret -o yaml`, strip metadata) or create it with `kubectl create secret ... -n <new>`. Never write secret values, base64 or plain, into committed manifests or the deploy directory. Reference the Secret by name from the manifests instead.
7. Keep the deploy files authoritative. After the move, the documented command (for example `kubectl apply -f <dir>`) must succeed and produce the same state. Set `metadata.namespace` explicitly or include the Namespace object; make sure no file still creates the old namespace. Run `kubectl apply --dry-run=server -f <dir>` and `kubectl diff -f <dir>` and expect no unexpected changes.
8. Delete the old namespace only after the new one is verified. Deleting a namespace deletes everything in it; wait until it is gone (`kubectl get ns <old>` returns NotFound). If it hangs in Terminating, inspect remaining objects and finalizers instead of force-removing them.
9. Verify end-to-end: pods Running and Ready with the expected image, env, and mounts (`kubectl describe pod`); PVCs Bound to the original PVs; Secret and ConfigMap keys present; Services have endpoints; `kubectl get events -n <ns> --sort-by=.lastTimestamp` shows no errors. Then re-run the deploy command once more and confirm nothing changes.

References:
- https://kubernetes.io/docs/concepts/storage/persistent-volumes/#reclaiming
- https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/
- https://kubernetes.io/docs/concepts/configuration/secret/
- https://kubernetes.io/docs/reference/kubectl/generated/kubectl_apply/
