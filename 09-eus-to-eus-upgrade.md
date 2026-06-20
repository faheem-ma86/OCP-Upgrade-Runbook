# 09 — EUS-to-EUS Upgrade

> Example hops: **4.18 → 4.20** (CP traverses 4.19), or 4.14 → 4.16, 4.16 → 4.18.
> 🕐 **MAINTENANCE WINDOW REQUIRED.** This is the most complex upgrade flow. The payoff: worker/infra nodes reboot **once**.

---

## 0. Prerequisites (stricter than standard)

| ✅ Requirement | Why |
|---|---|
| `01-pre-upgrade-checklist.md` ALL 🟢 | No degraded surface before a double hop |
| `03` etcd backup taken | And again before the second hop |
| ODF already aligned to support the **target** EUS | `07` — do ODF first |
| `oc` client at the **target** version | Some EUS tooling/graph requires it |
| All non-master MCPs ready to pause (≤30 days) | Cert/MachineConfig deferral risk |
| Confirmed EUS path in update graph | https://access.redhat.com/labs/ocpupgradegraph/update_path |

```bash
# Confirm the client matches/exceeds target:
oc version --client
```

---

## 1. Switch to the EUS channel

```bash
# Target EUS, e.g. 4.20:
oc adm upgrade channel eus-4.20
oc get clusterversion version -o jsonpath='{.spec.channel}{"\n"}'
oc adm upgrade   # confirm the EUS target is offered
```

---

## 2. Pause ALL non-master MCPs

✅ ⚠️ Pausing holds worker/infra at current config so they reboot once at the end.

```bash
oc patch mcp worker --type merge -p '{"spec":{"paused":true}}'
oc patch mcp infra  --type merge -p '{"spec":{"paused":true}}'
# Any other custom pools too:
oc get mcp -o name | grep -vE 'master' | sed 's#machineconfigpool.machineconfiguration.openshift.io/##'

# Verify:
oc get mcp -o jsonpath='{range .items[*]}{.metadata.name}: paused={.spec.paused}{"\n"}{end}'
```

🔴 **NEVER** pause `master`. Confirm `master: paused=false`.

| Signal | State |
|---|---|
| 🟢 | worker + infra + custom = `paused=true`; master = `paused=false` |
| 🔴 | master paused, or a data-plane pool still `paused=false` |

---

## 3. Upgrade control plane to the INTERMEDIATE version

```bash
# e.g. 4.18 → 4.19 (intermediate):
oc adm upgrade --to=4.19.<z>

# Monitor (CP + COs only; nodes are paused so they won't reboot):
watch -n30 'oc get clusterversion; echo; oc get co | grep -vE "True .*False .*False"'
```

> Because data-plane pools are paused, only masters reboot here. Worker/infra stay put.

---

## 4. Verify control plane at intermediate

```bash
oc get clusterversion version -o jsonpath='{.status.history[0].version} {.status.history[0].state}{"\n"}'
oc get co | grep -vE 'True\s+False\s+False' || echo "all COs healthy"
oc get mcp master    # master UPDATED=True
```
| 🟢 history[0]=4.19.x Completed, all COs healthy, master pool Updated | 🔴 any CO Degraded — **stop, do not proceed to second hop** |

✅ **Take a fresh etcd backup now** (`03`) before the second hop.

---

## 5. Upgrade control plane to TARGET EUS

```bash
# e.g. 4.19 → 4.20 (target EUS):
oc adm upgrade --to=4.20.<z>
watch -n30 'oc get clusterversion; echo; oc get co | grep -vE "True .*False .*False"'
```

### 5a. Verify control plane at target EUS

```bash
oc get clusterversion version -o jsonpath='{.status.history[0].version} {.status.history[0].state}{"\n"}'
oc get co | grep -vE 'True\s+False\s+False' || echo "all COs healthy"
```
| 🟢 history[0]=4.20.x Completed, all COs healthy | 🔴 stop, troubleshoot before resuming MCPs |

✅ **Verify ODF HEALTH_OK** (`07`) before unpausing any node pool.

---

## 6. Resume MCPs — infra FIRST, then worker

⚠️ **DISRUPTIVE.** Nodes now reboot once, straight to the target EUS config.

```bash
# 6a. Resume infra (storage backbone) first:
oc patch mcp infra --type merge -p '{"spec":{"paused":false}}'

# Watch infra roll one node at a time; GATE each node on Ceph HEALTH_OK:
oc get mcp infra -w
# Between infra nodes:
TOOLS=$(oc -n openshift-storage get pod -l app=rook-ceph-tools -o jsonpath='{.items[0].metadata.name}')
oc -n openshift-storage rsh ${TOOLS} ceph status     # must be HEALTH_OK before next node
```

```bash
# 6b. Only after infra is UPDATED=True and Ceph HEALTH_OK, resume worker:
oc patch mcp worker --type merge -p '{"spec":{"paused":false}}'
oc get mcp worker -w
```

| Signal | State |
|---|---|
| 🟢 | infra rolls 1 node at a time, HEALTH_OK between each; then worker rolls |
| 🔴 | Ceph degraded mid-roll → it pauses naturally at maxUnavailable=1; **do not** unpause more |

---

## 7. Monitor full node rollout

```bash
watch -n20 'oc get mcp; echo; oc get nodes -o custom-columns=NAME:.metadata.name,STATUS:.status.conditions[-1].type,OS:.status.nodeInfo.osImage'
```
Per-node troubleshooting: `06-node-upgrade-monitoring.md`. Storage gating: `07`.

---

## 8. Validate complete

Run the full `08-post-upgrade-validation.md` sequence. All MCPs must show `UPDATED=True`, all nodes at the target OS image, Ceph HEALTH_OK, ✅ post-upgrade etcd backup taken.

---

## Timing guidance (EUS double hop)

| Phase | Duration |
|---|---|
| CP hop 1 (→ intermediate) | 60–90 min |
| Verify + etcd backup | 15–20 min |
| CP hop 2 (→ target EUS) | 60–90 min |
| ODF verify | 10–15 min |
| infra roll (gated, per node) | 20–35 min/node |
| worker roll (per node) | 10–20 min/node |
| **Total** | **4–8 h** depending on node count |
