# 05 — Upgrade Execution

> 🕐 **MAINTENANCE WINDOW RECOMMENDED.** Prereqs `01` ✅ all green, `03` etcd backup ✅ taken.
> For EUS-to-EUS, use `09-eus-to-eus-upgrade.md` instead of this file's standard flow.

---

## Method A — CLI (`oc adm upgrade`)

### A1. Confirm available targets

```bash
oc adm upgrade
oc adm upgrade --include-not-recommended    # see conditional updates + reasons
```

### A2. Initiate the upgrade to a specific version

✅ Always pin an explicit version (never bare `oc adm upgrade` to "latest").

```bash
# Recommended target in current channel:
oc adm upgrade --to=4.21.7

# If the target is "supported but not recommended" and you've accepted the risk:
oc adm upgrade --to=4.21.7 --allow-not-recommended

# For a specific image digest (disconnected/mirror scenarios):
# oc adm upgrade --to-image=<registry>/<repo>@sha256:<digest> --allow-explicit-upgrade
```

### A3. Monitor progress

```bash
# Top-line status (run repeatedly):
oc adm upgrade
watch -n30 'oc get clusterversion'

# Detailed conditions:
oc get clusterversion version -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.message}{"\n"}{end}'

# Operators rolling (CP upgrade = COs update one by one):
watch -n30 'oc get co'
```

### A4. ClusterVersion status meanings

| `Progressing` | `Available` | Meaning |
|---|---|---|
| True | True | 🟢 Upgrade actively rolling, cluster still serving |
| True | False | 🔴 Upgrade rolling but API/control-plane impaired — investigate |
| False | True | 🟢 Hop complete (check `version` == target) |
| — | `Failing=True` | 🔴 Upgrade stuck — see message, check the named CO |

### A5. Node rollout sequence

Order is automatic and deterministic:

1. **Control plane (master MCP)** rolls first — one master at a time, etcd quorum preserved.
2. **Worker/infra MCPs** roll after COs settle — one node per pool per `maxUnavailable`.

Monitor per `06-node-upgrade-monitoring.md`.

---

## Method B — Console (Web UI)

1. **Administration → Cluster Settings → Update**.
2. Confirm the **Channel** (top of page). Change with **Edit** if needed (mirrors `oc adm upgrade channel`).
3. Click **Select a version**, choose the target, **Update**.
4. Watch the **Update status** ring and the per-operator progress list.

| Console status | Meaning | Action |
|---|---|---|
| `Up to date` | 🟢 No upgrade / done | — |
| `Available updates` | Targets offered | Select + Update |
| `Updating` | 🟢 In progress | Wait; watch operators |
| `Paused` (MCP) | Worker/infra pool paused | Expected for EUS; resume per `09` |
| `Error` / operator `Degraded` | 🔴 | Intervene — see below |

### When to intervene vs wait

| Situation | Wait or intervene |
|---|---|
| A CO Progressing, message updating, < 30 min | 🟢 Wait |
| A CO Degraded > 15 min, message static | 🔴 Intervene (`oc describe co <name>`, check pods) |
| A node `SchedulingDisabled` rolling | 🟢 Wait (MCO draining) |
| A node stuck draining > 20 min | 🔴 Intervene — `06` (PDB/eviction) |
| etcd CO Degraded | 🔴 Stop, do not touch members, escalate (`10`) |

---

## platform:none / UPI / F5 specifics

- **No cloud provider:** there is **no autoscaler and no auto node provisioning.** A node that fails to rejoin must be fixed/replaced manually (vSphere VM + ignition). The upgrade will wait on it.
- **Manual drain awareness:** the MCO performs drains, but there is no cloud LB draining nodes for you. Ingress/API availability during reboots depends entirely on the **F5**.
- **F5 health-check behavior (L4 passthrough):**
  - API pool: F5 TCP monitor on `6443` against each master. As a master reboots, its monitor goes down → F5 stops sending to it → traffic to the other 2 masters. Confirm the monitor interval is tight enough (e.g., 5s) that the F5 pulls a rebooting master quickly.
  - Apps pool: F5 TCP monitor on `443`/`80` against router/ingress nodes. Ingress pods live on infra; when an infra node reboots, the F5 must mark it down. Ensure router replicas span ≥2 infra nodes so apps stay up during a single-node reboot.
  - ✅ Before starting: verify both F5 pools are fully healthy (all members up) so you start with full redundancy.

```bash
# Confirm router redundancy across infra nodes BEFORE upgrade:
oc -n openshift-ingress get pods -o wide -l ingresscontroller.operator.openshift.io/deployment-ingresscontroller=default
```

---

## Timing guidance (per minor hop)

| Phase | Duration (typical) | Notes |
|---|---|---|
| Control plane (COs + 3 masters) | 60–90 min | One master reboot at a time |
| ODF re-validation post-CP | 10–15 min | Gate before worker roll |
| infra MCP roll (per node) | 15–30 min/node | Includes Ceph rebalance settle |
| worker MCP roll (per node) | 10–20 min/node | Depends on drain time |
| **Total (small cluster)** | **3–5 h** | Scales with node count |

> Budget extra for ODF rebalance between infra nodes and for any drain that stalls on a PDB.
