# 07 — ODF / Storage Considerations

> ODF internal mode, `openshift-storage` namespace, OSD/MON/MGR on the custom `infra` MCP.
> Storage health gates every node rollout. **Never let two storage-bearing nodes reboot at once.**

---

## 1. ODF ↔ OCP version rule (N or N-1)

ODF must support the target OCP version. As a rule, ODF runs at the **same minor as OCP (N)** or **one behind (N-1)**.

| OCP target | Supported ODF | Action |
|---|---|---|
| 4.19 | 4.18 / 4.19 | Bring ODF to ≥4.18 first |
| 4.20 | 4.19 / 4.20 | Bring ODF to ≥4.19 first |
| 4.21 | 4.20 / 4.21 | Bring ODF to ≥4.20 first |

Confirm against live interop: https://access.redhat.com/articles/4731161

---

## 2. Supported order: ODF first

✅ **Upgrade ODF BEFORE OCP** when the current ODF would otherwise be unsupported on the OCP target.

Reasoning: OCP N+1 may drop APIs the older ODF/Rook relies on. Getting ODF onto a version that supports the OCP target first avoids a window where storage runs on an unsupported control plane.

> ODF z-stream within the same minor can be done any time. The N/N-1 *minor* alignment is the gating one.

```bash
# Current ODF (OCP Data Foundation) version:
oc -n openshift-storage get csv | grep -i 'odf\|ocs\|data-foundation'
oc -n openshift-storage get storagecluster -o jsonpath='{.items[0].status.version}{"\n"}'
```

---

## 3. ODF upgrade (channel & subscription)

```bash
# Find the operator subscription:
oc -n openshift-storage get subscription

# Inspect current channel + approval:
oc -n openshift-storage get subscription odf-operator -o jsonpath='channel={.spec.channel} approval={.spec.installPlanApproval}{"\n"}'

# Move channel (example to stable-4.20):
oc -n openshift-storage patch subscription odf-operator --type merge -p '{"spec":{"channel":"stable-4.20"}}'

# If Manual approval, approve the InstallPlan:
oc -n openshift-storage get installplan
oc -n openshift-storage patch installplan <ip-name> --type merge -p '{"spec":{"approved":true}}'

# Watch CSVs converge to Succeeded:
watch -n20 'oc -n openshift-storage get csv'
```

> ODF upgrade rolls OSD/MON/MGR pods one at a time (Rook orchestrates). Wait for `HEALTH_OK` before proceeding to the OCP upgrade.

---

## 4. Impact during the control-plane upgrade

- Masters reboot one at a time; ODF data pods live on **infra**, not masters → minimal direct OSD impact.
- The Ceph CSI provisioner/attacher pods may briefly reschedule. Existing mounts keep working.

| Signal | State |
|---|---|
| 🟢 | `ceph status` HEALTH_OK throughout, PGs `active+clean` |
| 🟡 | Brief `HEALTH_WARN` (mon leader election as a master reboots) — clears in minutes |
| 🔴 | PGs `degraded`/`down`, OSDs flapping → pause rollout, investigate |

---

## 5. Impact during worker / infra node drain & reboot

This is the high-risk window — OSDs/MONs run on infra nodes.

- ⚠️ When an infra node reboots, its **OSDs go down**; Ceph re-replicates / serves from surviving replicas.
- 🔴 If **two** OSD nodes (or two MONs) go down together, you risk losing PG availability or MON quorum. Hence `maxUnavailable: 1` on `infra` and **gating each node on HEALTH_OK**.

```bash
TOOLS=$(oc -n openshift-storage get pod -l app=rook-ceph-tools -o jsonpath='{.items[0].metadata.name}')
# Before allowing the NEXT infra node to roll:
oc -n openshift-storage rsh ${TOOLS} ceph status
oc -n openshift-storage rsh ${TOOLS} ceph osd tree
```

### OSD disruption

```bash
oc -n openshift-storage rsh ${TOOLS} ceph osd stat       # x up, x in
oc -n openshift-storage get pods -l app=rook-ceph-osd -o wide
```
| 🟢 all OSDs up/in | 🟡 one OSD down during its node reboot, recovering | 🔴 ≥2 OSDs down or PGs stuck |

### MON disruption

```bash
oc -n openshift-storage rsh ${TOOLS} ceph mon stat
oc -n openshift-storage rsh ${TOOLS} ceph quorum_status -f json-pretty | jq '.quorum_names'
```
| 🟢 3 mons, quorum intact | 🟡 1 mon down (its node rebooting), 2 in quorum | 🔴 quorum lost (≥2 mons down) — **STOP** |

### CSI driver disruption

```bash
oc -n openshift-storage get pods -l app=csi-rbdplugin
oc -n openshift-storage get pods -l app=csi-cephfsplugin
oc -n openshift-storage get pods | grep -i provisioner
```
CSI plugin DaemonSet pods reschedule with the node; provisioner Deployments have multiple replicas. Transient is fine; persistent CrashLoop is 🔴.

---

## 6. Gate: verify ODF health before resuming each node

✅ **Mandatory between infra nodes** during rollout:

```bash
TOOLS=$(oc -n openshift-storage get pod -l app=rook-ceph-tools -o jsonpath='{.items[0].metadata.name}')
oc -n openshift-storage rsh ${TOOLS} ceph status
oc -n openshift-storage rsh ${TOOLS} ceph health detail
```

Proceed to the next node **only** when: `HEALTH_OK`, all PGs `active+clean`, all OSDs `up/in`, 3 mons in quorum.

---

## 7. NooBaa / MCG

```bash
oc -n openshift-storage get noobaa
oc -n openshift-storage get backingstore
oc -n openshift-storage get bucketclass
oc -n openshift-storage get obc --all-namespaces
```
| 🟢 NooBaa `Phase=Ready`, backingstores Ready | 🟡 Ready degraded transient during reboot | 🔴 NooBaa not Ready, OBCs failing |

---

## 8. Post-OCP-upgrade ODF validation

```bash
TOOLS=$(oc -n openshift-storage get pod -l app=rook-ceph-tools -o jsonpath='{.items[0].metadata.name}')
oc -n openshift-storage rsh ${TOOLS} ceph status              # HEALTH_OK
oc -n openshift-storage rsh ${TOOLS} ceph osd tree            # all up/in
oc -n openshift-storage get storagecluster                   # Ready
oc -n openshift-storage get cephcluster                       # HEALTH_OK
oc -n openshift-storage get pods | grep -vE 'Running|Completed'   # none unhealthy
oc get pvc --all-namespaces | grep -v Bound || echo "all PVCs Bound"
```

| Signal | State |
|---|---|
| 🟢 | HEALTH_OK, OSDs up/in, StorageCluster Ready, all PVCs Bound, NooBaa Ready |
| 🔴 | Any PG not active+clean, OSD down, PVC not Bound, NooBaa not Ready |
