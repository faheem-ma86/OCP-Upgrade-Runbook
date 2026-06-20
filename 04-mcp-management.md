# 04 — MachineConfigPool (MCP) Management

> Applies to pools: `master`, `worker`, `infra` (custom).
> 🔴 **Never pause the `master` MCP.** Control-plane MachineConfig rollout must always proceed.

---

## 1. What MCPs are & why they matter

A **MachineConfigPool** groups nodes that share a rendered MachineConfig (kernel args, kubelet config, files, systemd units). The **Machine Config Operator (MCO)** rolls changes node-by-node, **cordoning, draining, and rebooting** each node ⚠️. During an OCP upgrade, the new OS/config is delivered as a new rendered MachineConfig per pool; the pool then rolls.

`maxUnavailable` (default `1`) controls how many nodes in a pool roll at once. On this cluster keep it at **1** for `worker` and `infra` so ODF OSD/MON pods never lose two hosts simultaneously.

---

## 2. Why pause worker/infra MCPs for EUS-to-EUS

In EUS-to-EUS you upgrade the control plane through **two** minor versions back-to-back. If the worker/infra pools were not paused, nodes would reboot for the intermediate version **and again** for the target — **two reboot cycles**. Pausing the non-master pools holds them at the original config until both control-plane hops finish, so nodes reboot **once** at the end.

| Pool | Paused during EUS-to-EUS? |
|---|---|
| `master` | ❌ Never |
| `worker` | ✅ Yes |
| `infra` (custom) | ✅ Yes |
| any other custom pool | ✅ Yes |

> ⚠️ A paused pool also **defers security/cert-rotation MachineConfigs**. Do not leave pools paused longer than the upgrade. Pausing for more than ~30 days risks kubelet cert expiry.

---

## 3. Custom `infra` MCP considerations

The `infra` pool hosts ODF (OSD/MON/MGR), monitoring, and ingress. Special care:

- Roll `infra` **before** `worker` when resuming (storage backbone first), so worker reboots happen against a healthy Ceph.
- Confirm `infra` `maxUnavailable: 1` — losing two infra nodes at once can take a Ceph MON out of quorum.
- Verify ODF health between each infra node (`07-odf-storage-considerations.md`).

```bash
# Confirm infra pool membership & maxUnavailable:
oc get mcp infra -o jsonpath='maxUnavailable={.spec.maxUnavailable}{"\n"}nodes={.status.machineCount}{"\n"}'
oc get nodes -l node-role.kubernetes.io/infra=
```

---

## 4. Pause commands

```bash
# ✅ Pause worker + infra (EUS-to-EUS):
oc patch mcp worker --type merge -p '{"spec":{"paused":true}}'
oc patch mcp infra  --type merge -p '{"spec":{"paused":true}}'

# Verify paused:
oc get mcp worker infra -o jsonpath='{range .items[*]}{.metadata.name}: paused={.spec.paused}{"\n"}{end}'
```

🔴 **Do not run** `oc patch mcp master --type merge -p '{"spec":{"paused":true}}'`.

---

## 5. Resume commands

```bash
# Resume infra FIRST (storage backbone), watch it complete, THEN worker:
oc patch mcp infra  --type merge -p '{"spec":{"paused":false}}'
# ... wait for infra UPDATED=True (and ODF HEALTH_OK between nodes) ...
oc patch mcp worker --type merge -p '{"spec":{"paused":false}}'
```

---

## 6. Monitor MCP rollout

```bash
# ⚠️ DISRUPTIVE rollout in progress — nodes will cordon/drain/reboot:
oc get mcp -w

# Detailed status for one pool:
oc get mcp worker -o jsonpath='{range .status.conditions[*]}{.type}={.status}{"  "}{end}{"\n"}'
oc describe mcp worker | sed -n '/Conditions/,/Events/p'
```

| Column | 🟢 Healthy | 🟡 In progress | 🔴 Bad |
|---|---|---|---|
| `UPDATED` | True | False (updating) | — |
| `UPDATING` | False | True | — |
| `DEGRADED` | False | False | **True** |
| `READYMACHINECOUNT` | == MACHINECOUNT | climbing | stuck below count |

---

## 7. MCP Degraded troubleshooting

```bash
# Which pool & why:
oc get mcp
oc describe mcp <pool>          # look at Conditions: NodeDegraded / RenderDegraded

# Which node is degraded and the reason:
oc get nodes -o json | jq -r '.items[] | select(.metadata.annotations["machineconfiguration.openshift.io/state"]=="Degraded")
  | "\(.metadata.name): \(.metadata.annotations["machineconfiguration.openshift.io/reason"])"'

# MCO logs:
oc -n openshift-machine-config-operator logs -l k8s-app=machine-config-daemon --tail=100 --prefix
oc -n openshift-machine-config-operator get pods -o wide
```

Common causes: drain blocked by PDB (see Gate 9 / file `06`), on-disk config drift, failed file write, full disk.

| Signal | State |
|---|---|
| 🟢 | No pool Degraded |
| 🟡 | `Working`/`Updating` with a single node taking long (watch) |
| 🔴 | `NodeDegraded=True` / `RenderDegraded=True` → halt, remediate node, then it auto-resumes |

---

## 8. Check MachineConfig & drift

```bash
# Rendered configs and pool's current vs desired:
oc get mc | grep rendered
oc get mcp worker -o jsonpath='current={.status.configuration.name}{"\n"}'
# Per-node desired vs current config annotations:
oc get nodes -o json | jq -r '.items[] | "\(.metadata.name)
  desired=\(.metadata.annotations["machineconfiguration.openshift.io/desiredConfig"])
  current=\(.metadata.annotations["machineconfiguration.openshift.io/currentConfig"])
  state=\(.metadata.annotations["machineconfiguration.openshift.io/state"])"'
```

Drift = `desiredConfig != currentConfig` on a node not actively updating → MCO blocked.

---

## 9. Force-drain a stuck node

⚠️ **DISRUPTIVE.** Use only when MCO drain is wedged and you've identified the blocker (usually a PDB or stuck pod).

```bash
NODE=worker-03

# 1) Identify what won't evict:
oc adm drain ${NODE} --ignore-daemonsets --delete-emptydir-data --dry-run=client

# 2) Resolve the blocker (preferred): scale the app, fix the PDB. THEN:
oc adm drain ${NODE} --ignore-daemonsets --delete-emptydir-data --timeout=600s

# 3) Last resort — force (🔴 may violate PDB / lose emptyDir data):
oc adm drain ${NODE} --ignore-daemonsets --delete-emptydir-data --force --disable-eviction --timeout=600s
```

> 🔴 `--disable-eviction` bypasses PDBs (uses delete, not eviction). Confirm no quorum-bearing pod (etcd, Ceph MON) is on the node first. **Never** force-drain a control-plane node casually.

After the node returns, the MCO continues automatically. Validate per `06-node-upgrade-monitoring.md`.
