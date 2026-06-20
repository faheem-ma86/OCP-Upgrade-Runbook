# 03 — etcd Backup

> ✅ **MANDATORY before EVERY control-plane upgrade (every hop, including each EUS intermediate step).**
> etcd is the single source of truth for cluster state. It is the **only** recovery path from a failed upgrade. See `10-rollback-considerations.md`.

---

## 1. Why this is mandatory

OCP upgrades are one-way. If the control plane wedges mid-upgrade, the only way back to a known-good state is restoring etcd from a snapshot **taken at the same OCP version you would restore to**. A snapshot taken at 4.19 cannot safely restore a cluster that is now partly 4.20. Therefore: **fresh snapshot immediately before each hop.**

---

## 2. Backup procedure

The supported tool is `cluster-backup.sh`, run on a control-plane node via `oc debug node`.

```bash
# Pick a control-plane node:
oc get nodes -l node-role.kubernetes.io/master=

# ✅ Run the backup (writes to /home/core/assets/backup on the node host FS):
NODE=master-01    # replace with a real master node name
oc debug node/${NODE} -- chroot /host /usr/local/bin/cluster-backup.sh /home/core/assets/backup
```

Expected output includes lines like:

```
found latest kube-apiserver-pod: ...
Snapshot saved at /home/core/assets/backup/snapshot_<timestamp>.db
snapshot db and kube resources are successfully saved to /home/core/assets/backup
```

Two files are produced:

| File | Contents |
|---|---|
| `snapshot_<timestamp>.db` | The etcd snapshot |
| `static_kuberesources_<timestamp>.tar.gz` | Static pod manifests / certs needed to restore |

---

## 3. Verify the backup

```bash
NODE=master-01
oc debug node/${NODE} -- chroot /host ls -lh /home/core/assets/backup
```

| Signal | State |
|---|---|
| 🟢 | Both `snapshot_*.db` (typically hundreds of MB–GBs) and `static_kuberesources_*.tar.gz` present, non-zero size, fresh timestamp |
| 🟡 | Snapshot present but suspiciously small (<50 MB) — re-run and investigate |
| 🔴 | Script errored or no files written → **do not upgrade** until resolved |

Optional integrity check (snapshot is a bolt DB; etcdutl can verify):

```bash
oc debug node/${NODE} -- chroot /host bash -c \
  'etcdutl snapshot status /home/core/assets/backup/snapshot_*.db -w table' 2>/dev/null || \
  echo "etcdutl not present in this path; presence + size check above is sufficient"
```

---

## 4. Where it lives & copying off-cluster

On the node: `/home/core/assets/backup/` (host path; under `/host` inside the debug pod).

✅ **Always copy the backup OFF the cluster.** If the node is lost, an on-node backup is useless.

```bash
# Method A — oc debug + tar to stdout into a local file:
NODE=master-01
oc debug node/${NODE} -- chroot /host tar czf - -C /home/core/assets backup \
  > etcd-backup-$(date +%Y%m%d-%H%M%S).tgz

# Method B — scp directly from the node (UPI: you have core SSH key & node IP):
scp core@<master-01-ip>:/home/core/assets/backup/snapshot_*.db        ./
scp core@<master-01-ip>:/home/core/assets/backup/static_kuberesources_*.tar.gz ./
```

Store the copy on a host **outside** this cluster (bastion, backup server, object store).

---

## 5. Retention recommendation

| Item | Recommendation |
|---|---|
| Pre-upgrade snapshots | Keep **at least the last 3 upgrade cycles** off-cluster |
| Routine snapshots | Daily, retain 7–14 days |
| Naming | `etcd-backup-<cluster>-<fromver>-<date>.tgz` |
| Storage | Off-cluster, ideally immutable / WORM bucket |

---

## 6. etcd health check commands

Run before *and* after the backup to confirm the snapshot came from a healthy quorum.

```bash
ETCD_POD=$(oc -n openshift-etcd get pods -l app=etcd -o jsonpath='{.items[0].metadata.name}')

# Health of all members:
oc -n openshift-etcd rsh -c etcdctl ${ETCD_POD} etcdctl endpoint health --cluster -w table

# Status (leader, DB size, RAFT index):
oc -n openshift-etcd rsh -c etcdctl ${ETCD_POD} etcdctl endpoint status --cluster -w table

# Member list:
oc -n openshift-etcd rsh -c etcdctl ${ETCD_POD} etcdctl member list -w table
```

| Signal | State |
|---|---|
| 🟢 | 3 members `health=true`, single leader, DB sizes comparable |
| 🟡 | DB size diverging / high fragmentation — consider defrag (off-window) |
| 🔴 | Member unhealthy or no leader → **fix before upgrading; the backup is suspect** |

---

## 7. RESTORE — reference only

🔴 **DESTRUCTIVE — full cluster-state rollback.** Restoring etcd reverts the entire cluster to the snapshot moment. Anything created after the snapshot (workloads, secrets, PV bindings) is lost, and member certs must be regenerated. **Do not attempt ad hoc.**

- Restore is a documented, multi-step, all-control-plane-nodes procedure run from a single recovery node.
- Workload/storage data written *after* the snapshot will be **newer than etcd's view** → orphaned PVs, dangling references. See `10-rollback-considerations.md`.

**Authoritative procedure (follow exactly, do not improvise):**
- Restoring to a previous cluster state: https://docs.openshift.com/container-platform/latest/backup_and_restore/control_plane_backup_and_restore/disaster_recovery/scenario-2-restoring-cluster-state.html

> If you are considering a restore mid-upgrade, **open a Red Hat support case first** (see `10`).
