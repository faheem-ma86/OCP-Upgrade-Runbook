# 06 — Node Upgrade Monitoring

> Covers how nodes roll, how to spot a stuck node, and how to safely unstick one.

---

## 1. How nodes roll

- The MCO rolls **one pool at a time** in practice, and within a pool, `maxUnavailable` (=1 here) nodes at a time.
- Per node: **cordon → drain (evict pods) → reboot into new RHCOS/MachineConfig → uncordon → mark Done.** ⚠️ DISRUPTIVE per node.
- The pool's `UPDATEDMACHINECOUNT` climbs by one as each node finishes.

```bash
watch -n20 'oc get mcp; echo; oc get nodes -o wide'
```

---

## 2. Watch progress

```bash
# Pool-level:
oc get mcp -w

# Node OS version + readiness:
watch -n20 'oc get nodes -o custom-columns=NAME:.metadata.name,STATUS:.status.conditions[-1].type,VERSION:.status.nodeInfo.osImage,KUBELET:.status.nodeInfo.kubeletVersion'

# MCO daemon activity on a specific node:
oc -n openshift-machine-config-operator logs -l k8s-app=machine-config-daemon --tail=50 --prefix | grep -i <node>
```

| Signal | State |
|---|---|
| 🟢 | Each node goes `Ready,SchedulingDisabled` → reboot → `Ready`, OS image advances, count climbs |
| 🟡 | A node in `SchedulingDisabled` for 10–20 min (draining a heavy node) |
| 🔴 | A node `NotReady` after reboot, or count stalled > 30 min on one node |

---

## 3. Identify a stuck node

```bash
# Node whose desired != current config and not progressing:
oc get nodes -o json | jq -r '.items[] | select(
  .metadata.annotations["machineconfiguration.openshift.io/desiredConfig"] !=
  .metadata.annotations["machineconfiguration.openshift.io/currentConfig"]) |
  "\(.metadata.name) state=\(.metadata.annotations["machineconfiguration.openshift.io/state"])"'

# The MCD log on that node tells you what it's blocked on:
NODE=worker-03
MCD=$(oc -n openshift-machine-config-operator get pod -l k8s-app=machine-config-daemon \
  --field-selector spec.nodeName=${NODE} -o jsonpath='{.items[0].metadata.name}')
oc -n openshift-machine-config-operator logs ${MCD} --tail=100
```

Look for: `failed to drain node`, `error when evicting pod ... cannot evict as it would violate the pod's disruption budget`, `node ... still cordoned`.

---

## 4. Drain failure troubleshooting

```bash
NODE=worker-03
# What's still on the node and why it won't move:
oc get pods --all-namespaces -o wide --field-selector spec.nodeName=${NODE}
oc adm drain ${NODE} --ignore-daemonsets --delete-emptydir-data --dry-run=client
```

### 4a. PodDisruptionBudget conflicts

```bash
oc get pdb --all-namespaces -o json | jq -r '.items[]
  | select(.status.disruptionsAllowed==0)
  | "\(.metadata.namespace)/\(.metadata.name) allowed=0"'
```

**Fix (preferred):** scale the workload up so the PDB allows a disruption, or temporarily relax `minAvailable`.

```bash
oc -n <ns> scale deploy/<app> --replicas=<n+1>   # give the PDB headroom
```

| Signal | State |
|---|---|
| 🟢 | All PDBs `disruptionsAllowed >= 1` |
| 🔴 | PDB at 0 blocking the only node the pod can move from → drain hangs |

### 4b. Pod eviction failures

Causes: long `terminationGracePeriodSeconds`, finalizers, stuck `Terminating`, local-storage pods.

```bash
oc get pods --all-namespaces --field-selector spec.nodeName=${NODE} | grep -E 'Terminating|Pending'
oc -n <ns> describe pod <pod> | sed -n '/Events/,$p'
# Stuck Terminating beyond grace (review before forcing):
oc -n <ns> delete pod <pod> --grace-period=0 --force    # 🔴 last resort
```

---

## 5. Force-drain a stuck node

⚠️ **DISRUPTIVE** / 🔴 **may violate PDB.** Only after identifying and accepting the blocker.

```bash
NODE=worker-03
oc adm drain ${NODE} --ignore-daemonsets --delete-emptydir-data --force --disable-eviction --timeout=600s
```

> 🔴 Confirm no etcd or Ceph MON/OSD-critical pod is the thing being force-killed. For ODF nodes, verify Ceph can tolerate the loss first (`07`). Never force-drain a master without escalation (`10`).

If the node is wedged at the OS layer, reboot it from vSphere/console:

```bash
oc debug node/${NODE} -- chroot /host systemctl status   # confirm reachable
# else: hard reboot the VM via vSphere, then re-approve CSRs if it rejoins:
oc get csr | grep Pending
```

---

## 6. Post-node validation (per node)

```bash
NODE=worker-03
oc get node ${NODE} -o wide
# Confirm config applied (Done) and OS advanced:
oc get node ${NODE} -o jsonpath='state={.metadata.annotations.machineconfiguration\.openshift\.io/state} current={.metadata.annotations.machineconfiguration\.openshift\.io/currentConfig}{"\n"}'
oc get node ${NODE} -o jsonpath='os={.status.nodeInfo.osImage} kubelet={.status.nodeInfo.kubeletVersion}{"\n"}'
# Workloads rescheduled & healthy:
oc get pods --all-namespaces -o wide --field-selector spec.nodeName=${NODE} | grep -vE 'Running|Completed' || echo "all good on ${NODE}"
```

| Signal | State |
|---|---|
| 🟢 | `state=Done`, `current==desired`, OS/kubelet at new version, node `Ready`, no crashlooping pods |
| 🔴 | `state=Degraded`, node `NotReady`, or pods failing → halt rollout, remediate before next node |

---

## 7. Check MachineConfig version per node

```bash
oc get nodes -o custom-columns=\
NAME:.metadata.name,\
STATE:.metadata.annotations.machineconfiguration\.openshift\.io/state,\
CURRENT:.metadata.annotations.machineconfiguration\.openshift\.io/currentConfig,\
DESIRED:.metadata.annotations.machineconfiguration\.openshift\.io/desiredConfig
```

All nodes in a pool should converge to the same `rendered-<pool>-<hash>` once the pool is `UPDATED=True`.
