# OCP Upgrade Runbook — platform:none / UPI / ODF / F5

> **Audience:** Senior SRE / Platform Engineer
> **Scope:** Red Hat OpenShift Container Platform 4.20 / 4.21, bare-metal UPI, `platform: none`
> **Last reviewed:** keep in sync with cluster `oc version` output

---

## 1. Purpose

This runbook is the authoritative, self-contained procedure for upgrading this OpenShift cluster. It covers standard minor-version hops and EUS-to-EUS fast paths, with explicit gating, etcd backup, MachineConfigPool (MCP) management, ODF/Ceph storage coordination, and post-upgrade validation.

Every file is designed to be executed top-to-bottom by an on-call SRE during a maintenance window without needing to context-switch to external documentation (Red Hat doc links are provided where a procedure is intentionally out of scope, e.g. full etcd restore).

---

## 2. Upgrade Philosophy

1. **Gate hard, upgrade once.** If any pre-flight check is RED, the upgrade does not start. See `01-pre-upgrade-checklist.md`.
2. **Backup before every hop.** etcd snapshot is mandatory before *each* control-plane upgrade, not just the first. See `03-etcd-backup.md`.
3. **Control plane first, data plane deliberately.** The control plane rolls automatically; worker/infra nodes roll under our control via MCP pausing for EUS paths.
4. **Storage is a first-class citizen.** ODF/Ceph must be HEALTH_OK before, between, and after node rollouts. We never let two storage-critical nodes reboot simultaneously. See `07-odf-storage-considerations.md`.
5. **One-way street.** OCP upgrades cannot be rolled back. The only recovery is etcd restore (lossy). See `10-rollback-considerations.md`.

---

## 3. Red Hat Support Statement

- Upgrades **must not skip minor versions** (e.g., 4.18 → 4.19 → 4.20, never 4.18 → 4.20 directly — except via the EUS-to-EUS *control-plane-only* fast path, which still traverses the intermediate version internally).
- Only versions present in a **valid update channel** (`stable-4.X`, `eus-4.X`, `fast-4.X`) are supported targets. `candidate-4.X` is **not** for production.
- ODF must be at a version **supported on the target OCP version** (N or N-1 rule). See `07-odf-storage-considerations.md`.
- Running upgrades while a ClusterOperator is Degraded or an MCP is Degraded is **unsupported** and will likely wedge.
- Always confirm the path with the Red Hat **OpenShift Update Graph**: https://access.redhat.com/labs/ocpupgradegraph/update_path

---

## 4. Cluster Profile Summary

| Attribute | Value |
|---|---|
| Platform | `platform: none` (bare-metal, no cloud provider) |
| Install method | UPI (User Provisioned Infrastructure), Agent-Based Installer |
| Hypervisor | VMware vSphere / ESXi (manual VM provisioning) |
| OCP version | 4.20 / 4.21 (target-dependent) |
| Load balancer | F5 BIG-IP, **L4 TCP passthrough** — `api:6443`, `*.apps:80/443` |
| Control plane | 3 nodes (`master` MCP) |
| Infra nodes | dedicated, custom `infra` MCP, tainted |
| Worker nodes | `worker` MCP |
| Storage | ODF internal mode, `openshift-storage` namespace (Ceph RBD/CephFS + NooBaa) |
| MachineConfigPools | `master`, `worker`, `infra` (custom) |
| Networking | OVN-Kubernetes, static IPs, no cloud LB integration |

> **F5 note:** Because the F5 is L4 passthrough, it does **not** terminate TLS and relies on TCP health monitors against 6443 / 443. During node reboots, the F5 must mark drained nodes down and re-pool them on return. Confirm monitor behavior in `05-upgrade-execution.md` before starting.

---

## 5. File Index & Execution Order

Execute in this order. Files 04–09 are the live upgrade loop.

| # | File | Phase | When |
|---|---|---|---|
| 0 | `README.md` | Orientation | Read first |
| 1 | `01-pre-upgrade-checklist.md` | ✅ Gate | T-48h and T-0 |
| 2 | `02-upgrade-paths-matrix.md` | Planning | T-48h |
| 3 | `03-etcd-backup.md` | ✅ Mandatory | T-0, before each hop |
| 4 | `04-mcp-management.md` | Control | T-0 (EUS paths) |
| 5 | `05-upgrade-execution.md` | Execute | T-0 |
| 6 | `06-node-upgrade-monitoring.md` | Monitor | During |
| 7 | `07-odf-storage-considerations.md` | Storage | Before + during + after |
| 8 | `08-post-upgrade-validation.md` | Validate | After |
| 9 | `09-eus-to-eus-upgrade.md` | Execute (EUS) | T-0 (EUS only) |
| 10 | `10-rollback-considerations.md` | Contingency | If things go wrong |
| 11 | `UPGRADE-CHECKLIST.md` | Printable | Carry it |

### Cross-links

- Standard upgrade: `01` → `02` → `03` → `05` → `06` → `07` → `08`
- EUS-to-EUS upgrade: `01` → `02` → `03` → `04` → `09` → `06` → `07` → `08`
- If something breaks: `10` → escalate.

---

## 6. Color Coding Reference

Used in all signal tables throughout this runbook.

| Color | Meaning | Action |
|---|---|---|
| 🟢 **GREEN** | Healthy / expected | Proceed |
| 🟡 **YELLOW** | Warning / transient | Investigate; wait; do not proceed to next gated step until resolved |
| 🔴 **RED** | Critical / blocking | **STOP.** Do not upgrade / halt rollout. Remediate or escalate. |

### Risk markers

| Marker | Meaning |
|---|---|
| ✅ | **MANDATORY** step — do not skip |
| ⚠️ | **DISRUPTIVE** — node drain, reboot, or workload interruption |
| 🔴 | **DESTRUCTIVE** — data-loss risk, etcd/force operations |
| 🕐 | **MAINTENANCE WINDOW RECOMMENDED** |
