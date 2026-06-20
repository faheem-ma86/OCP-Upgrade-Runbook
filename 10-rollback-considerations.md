# 10 — Rollback Considerations

> 🔴 **OpenShift minor/z-stream upgrades are ONE-WAY.** There is no `oc adm downgrade`. Read this before you start so the team knows the contingency *before* it's needed.

---

## 1. Upgrades cannot be rolled back

Once an upgrade begins and operators migrate to new API versions/CRDs, you **cannot** revert the cluster to the prior version via any supported command. Plan forward-fix, not rollback.

| What | Reversible? |
|---|---|
| Minor upgrade (4.19→4.20) | ❌ No |
| Z-stream (4.20.7→4.20.9) | ❌ No |
| Channel change | ✅ Yes (cosmetic until you trigger an upgrade) |
| MCP pause/resume | ✅ Yes |

---

## 2. What CAN be recovered: etcd restore

The only "rollback" is restoring etcd from the **pre-upgrade snapshot** (`03`), which reverts *cluster state* to the snapshot moment.

🔴 **DESTRUCTIVE, last-resort, full-cluster operation.** Procedure: Red Hat docs, *Restoring to a previous cluster state*:
https://docs.openshift.com/container-platform/latest/backup_and_restore/control_plane_backup_and_restore/disaster_recovery/scenario-2-restoring-cluster-state.html

---

## 3. etcd restore limitations

- **State, not data.** etcd holds Kubernetes objects, not PV contents. Restoring etcd does **not** roll back Ceph/ODF data. Result: **workload data on PVs is newer than etcd's view** → PVs etcd no longer references (orphans), PVCs that reference PVs no longer present, app DBs ahead of their object definitions.
- **Snapshot must match the version you restore to.** A 4.19 snapshot restores a 4.19 control plane. You cannot restore a 4.19 snapshot onto a half-4.20 cluster and expect coherence — you restore the whole control plane to 4.19 state.
- **Certs regenerate**, kubelets re-bond, and there's an availability gap during recovery.
- **Anything created after the snapshot is gone** (namespaces, secrets, RBAC, new PV bindings).

---

## 4. When etcd restore is appropriate vs not

| Scenario | Restore? |
|---|---|
| Control plane wedged early, no workloads changed since snapshot | ✅ Reasonable (with RH support) |
| etcd quorum lost / corrupted | ✅ This is what restore is for |
| Upgrade "completed" but an app misbehaves | ❌ No — forward-fix the app, don't nuke the cluster |
| Worker nodes already rolled, lots of new PV data written | ❌ Restore would orphan that data — escalate instead |
| Single CO Degraded | ❌ No — `oc describe co`, fix the operator |

> **Rule of thumb:** the more time/data has passed since the snapshot, the worse restore becomes. Restore is for *control-plane catastrophe*, not application bugs.

---

## 5. Risk matrix per upgrade phase

| Phase | Blast radius | Recovery if it fails |
|---|---|---|
| Pre-flight (`01`) | None | Abort, no changes made |
| etcd backup (`03`) | None | N/A |
| Channel/`--to` set | Low | Cancel before COs move: `oc adm upgrade --clear` |
| Control plane rolling | Medium (API blips) | Wait/forward-fix; etcd restore if wedged |
| Worker/infra rolling | High (workload + storage) | Forward-fix node-by-node; restore is costly here |
| Post-complete | — | Forward-fix only; restore inappropriate |

> Cancel an upgrade **before operators begin migrating**:
> ```bash
> oc adm upgrade --clear     # only effective very early, before CO migration
> ```

---

## 6. Mitigation strategies

- 🕐 **Maintenance window** sized to the full estimate + buffer (`05`/`09` timing).
- **Phased rollout:** control plane first, validate (`08`), then resume data-plane pools deliberately (especially EUS).
- **Canary node:** with pools paused, you can `oc adm upgrade` the CP, then manually allow a *single* worker to take the new config first (uncordon/observe) before resuming the rest. Validate workloads on it before the pool rolls.
- **ODF gating:** never proceed past a node while Ceph is not HEALTH_OK (`07`).
- **Fresh etcd backup before every hop** so the restore point is as close as possible.

---

## 7. Escalation — Red Hat support case

1. Gather diagnostics:
   ```bash
   oc adm must-gather
   # Targeted etcd/MCO gather if directed:
   oc adm must-gather -- /usr/bin/gather_etcd
   ```
2. Capture state: `oc get clusterversion -o yaml`, `oc get co`, `oc get mcp`, `oc get nodes`.
3. Open a case at https://access.redhat.com/support/cases/ — set **Severity 1** for a down/ wedged production cluster.
4. Have ready: cluster ID (`oc get clusterversion -o jsonpath='{.spec.clusterID}'`), from/to versions, the failing operator/node, and whether an etcd backup exists.

```bash
oc get clusterversion -o jsonpath='clusterID={.spec.clusterID}{"\n"}'
```

---

## 8. Break-glass access (reference only)

🔴 For total API/auth loss. **Do not use casually.**

- The install-time `kubeconfig` (system:admin, cert-based) bypasses OAuth/IdP — keep it secured off-cluster for break-glass.
- Direct etcd access is via the `etcdctl` container in `openshift-etcd` pods (see `03`); raw etcd edits are unsupported except under Red Hat guidance.
- For node-level recovery, the RHCOS `core` SSH key + vSphere console are your out-of-band path on `platform: none`.

> Break-glass actions should be logged and followed by a fresh etcd backup once stable.
