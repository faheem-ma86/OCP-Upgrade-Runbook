# 01 — Pre-Upgrade Checklist (Health Gates)

> ✅ **MANDATORY.** Run this at **T-48h** (planning) and again at **T-0** (immediately before starting).
> **REFUSE the upgrade if ANY gate below is 🔴 RED.**

Set context once:

```bash
export KUBECONFIG=/path/to/kubeconfig
oc whoami
oc version
oc get clusterversion
```

---

## Gate 1 — ClusterVersion Operator available, no upgrade in progress

```bash
oc get clusterversion version -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.message}{"\n"}{end}'
```

| Signal | State |
|---|---|
| 🟢 | `Available=True`, `Progressing=False`, `Failing=False` |
| 🟡 | `Progressing=True` with a recoverable message (wait it out) |
| 🔴 | `Available=False` or `Failing=True`, or an upgrade already in progress |

---

## Gate 2 — All ClusterOperators healthy

```bash
oc get clusteroperators
# Find any CO not in the healthy state (Available=True, Progressing=False, Degraded=False):
oc get clusteroperators -o json | jq -r '
  .items[] | select(
    ([.status.conditions[] | select(.type=="Available").status] != ["True"]) or
    ([.status.conditions[] | select(.type=="Degraded").status]  != ["False"]) or
    ([.status.conditions[] | select(.type=="Progressing").status] != ["False"])
  ) | .metadata.name'
```

| Signal | State |
|---|---|
| 🟢 | Every CO: `AVAILABLE=True PROGRESSING=False DEGRADED=False` |
| 🟡 | A CO transiently Progressing (e.g., post-config change settling) |
| 🔴 | **Any CO Degraded OR Progressing** → **REFUSE** |

---

## Gate 3 — etcd healthy (3 members, quorum OK)

```bash
# Operator-level health:
oc get co etcd
oc -n openshift-etcd get pods -l app=etcd

# Member-level health via etcdctl in an etcd pod:
ETCD_POD=$(oc -n openshift-etcd get pods -l app=etcd -o jsonpath='{.items[0].metadata.name}')
oc -n openshift-etcd rsh -c etcdctl "$ETCD_POD" etcdctl endpoint health --cluster -w table
oc -n openshift-etcd rsh -c etcdctl "$ETCD_POD" etcdctl endpoint status  --cluster -w table
```

| Signal | State |
|---|---|
| 🟢 | 3 members, all `health=true`, one leader, RAFT terms consistent |
| 🟡 | One member with high DB size / fragmentation (defrag may be advisable, not blocking) |
| 🔴 | <3 healthy members, no leader, or quorum at risk → **REFUSE** |

---

## Gate 4 — ODF / Ceph health (HEALTH_OK, no degraded PGs)

```bash
TOOLS=$(oc -n openshift-storage get pod -l app=rook-ceph-tools -o jsonpath='{.items[0].metadata.name}')
oc -n openshift-storage rsh "$TOOLS" ceph status
oc -n openshift-storage rsh "$TOOLS" ceph health detail
oc -n openshift-storage rsh "$TOOLS" ceph osd tree
oc -n openshift-storage get cephcluster
oc -n openshift-storage get storagecluster
```

| Signal | State |
|---|---|
| 🟢 | `HEALTH_OK`, all PGs `active+clean`, all OSDs `up/in`, mons in quorum |
| 🟡 | `HEALTH_WARN` for benign reasons only (e.g., a single non-data alert) — must understand it first |
| 🔴 | `HEALTH_ERR`, any PG `degraded`/`down`/`incomplete`, any OSD `down`/`out`, NooBaa not Ready → **REFUSE** |

> ODF must be reviewed in detail before upgrade: see `07-odf-storage-considerations.md`.

---

## Gate 5 — All nodes Ready

```bash
oc get nodes -o wide
oc get nodes | grep -v ' Ready ' || echo "All nodes Ready"
# Pressure conditions:
oc get nodes -o json | jq -r '.items[] | .metadata.name as $n | .status.conditions[]
  | select(.type=="MemoryPressure" or .type=="DiskPressure" or .type=="PIDPressure")
  | select(.status=="True") | "\($n) \(.type)"'
```

| Signal | State |
|---|---|
| 🟢 | All nodes `Ready`; no Disk/Memory/PID pressure |
| 🟡 | A node `Ready,SchedulingDisabled` intentionally (note it) |
| 🔴 | Any node `NotReady`, or under Disk/Memory pressure → **REFUSE** |

---

## Gate 6 — All MachineConfigPools healthy

```bash
oc get mcp
oc get mcp -o json | jq -r '.items[] | "\(.metadata.name) updated=\(.status.conditions[]|select(.type=="Updated").status) degraded=\(.status.conditions[]|select(.type=="Degraded").status) machinecount=\(.status.machineCount) ready=\(.status.readyMachineCount)"'
```

| Signal | State |
|---|---|
| 🟢 | `master`, `worker`, `infra` all `UPDATED=True UPDATING=False DEGRADED=False`, `readyMachineCount == machineCount` |
| 🟡 | A pool mid-update from a prior config change (let it finish) |
| 🔴 | **Any MCP `DEGRADED=True`** or machine counts mismatched → **REFUSE** |

> See `04-mcp-management.md` for Degraded MCP troubleshooting.

---

## Gate 7 — No pending CSRs

```bash
oc get csr -o json | jq -r '.items[] | select(.status == {} or (.status.conditions|not)) | .metadata.name'
# Approve legitimate pending CSRs if any (UPI nodes commonly need manual approval):
oc get csr -o name | xargs -r oc adm certificate approve   # review first!
```

| Signal | State |
|---|---|
| 🟢 | No Pending CSRs |
| 🟡 | A few legitimate kubelet-serving CSRs pending (approve after review) |
| 🔴 | Many unexplained Pending CSRs (node identity / network issue) → investigate, **REFUSE** until clear |

---

## Gate 8 — Certificates not expiring within 6 months

```bash
# Control-plane / cluster cert bundles tracked by operators:
oc get co kube-apiserver -o json | jq '.status.conditions'
# Check key secrets' notAfter across the cluster:
for ns in openshift-config openshift-config-managed openshift-kube-apiserver openshift-ingress; do
  oc -n "$ns" get secret -o json | jq -r --arg ns "$ns" '
    .items[] | select(.data["tls.crt"]) | "\($ns)/\(.metadata.name)"' 
done
# Decode a specific cert's expiry:
oc -n openshift-ingress get secret <router-cert> -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -enddate
```

| Signal | State |
|---|---|
| 🟢 | All critical certs valid > 6 months; kube-apiserver CO not warning on certs |
| 🟡 | Cert expires in 3–6 months (plan rotation; non-blocking) |
| 🔴 | Any cert (API, ingress, custom CA) expires < 6 months — rotate **before** upgrade |

> Internal OCP cert rotation is automatic, but **custom ingress / API certs and custom CAs are your responsibility.**

---

## Gate 9 — No PodDisruptionBudgets that block drain

```bash
oc get pdb --all-namespaces
# Flag PDBs where disruptions are not allowed:
oc get pdb --all-namespaces -o json | jq -r '.items[]
  | select(.status.disruptionsAllowed == 0)
  | "\(.metadata.namespace)/\(.metadata.name) allowed=\(.status.disruptionsAllowed) desired=\(.spec.minAvailable // .spec.maxUnavailable)"'
```

| Signal | State |
|---|---|
| 🟢 | Every PDB has `disruptionsAllowed >= 1` |
| 🟡 | A PDB at 0 for a scalable app (scale up before drain) |
| 🔴 | A single-replica workload with `minAvailable: 1` (drain will hang) → fix before upgrade |

> This is the #1 cause of stuck node drains on `platform: none`. See `06-node-upgrade-monitoring.md`.

---

## Gate 10 — Internal registry available

```bash
oc get co image-registry
oc -n openshift-image-registry get pods
oc -n openshift-image-registry get configs.imageregistry.operator.openshift.io cluster -o jsonpath='{.spec.managementState}{"\n"}'
```

| Signal | State |
|---|---|
| 🟢 | `image-registry` CO Available, pods Running, `managementState: Managed` |
| 🟡 | `Removed` intentionally (note — builds/imagestreams unavailable) |
| 🔴 | Registry pods CrashLooping or backing PVC unbound → **REFUSE** |

---

## Gate 11 — Spare environment checks

```bash
# Free disk on nodes (etcd & containers need headroom):
oc adm top nodes
# Outstanding alerts:
oc -n openshift-monitoring exec -it $(oc -n openshift-monitoring get pod -l app.kubernetes.io/name=alertmanager -o jsonpath='{.items[0].metadata.name}') -- amtool alert query 2>/dev/null || \
  echo "Check alerts via Console → Observe → Alerting"
```

| Signal | State |
|---|---|
| 🟢 | No firing critical alerts; node disk < 75% |
| 🔴 | Firing `etcd*`, `KubeAPIError`, `Ceph*`, or disk-pressure critical alerts → **REFUSE** |

---

## PRE-UPGRADE SIGN-OFF TABLE

| # | Gate | Command run? | Result (🟢/🟡/🔴) | Notes | Initials |
|---|---|---|---|---|---|
| 1 | ClusterVersion available, no upgrade in progress | ☐ | | | |
| 2 | All ClusterOperators healthy | ☐ | | | |
| 3 | etcd 3 members, quorum OK | ☐ | | | |
| 4 | ODF/Ceph HEALTH_OK | ☐ | | | |
| 5 | All nodes Ready, no pressure | ☐ | | | |
| 6 | All MCPs Updated, not Degraded | ☐ | | | |
| 7 | No pending CSRs | ☐ | | | |
| 8 | No certs expiring < 6 months | ☐ | | | |
| 9 | No drain-blocking PDBs | ☐ | | | |
| 10 | Internal registry available | ☐ | | | |
| 11 | No firing critical alerts, disk headroom | ☐ | | | |

**Upgrade authorized only if all rows are 🟢 (or documented 🟡 with justification).**

| Field | Value |
|---|---|
| Upgrade from version | |
| Upgrade to version | |
| Maintenance window | |
| SRE name | |
| Date / time | |
| Authorizing signature | |
