# UPGRADE-CHECKLIST (Printable)

> Cluster: ______________________  |  Path: ______ → ______  |  Window: ______________
> Standard hop: skip the EUS-only rows. EUS-to-EUS: do every row + see `09`.

---

## PRE-UPGRADE (T-48h)  — gates in `01`, backup in `03`

- [ ] ✅ etcd backup taken **and verified** (`03`) + copied off-cluster
- [ ] All ClusterOperators healthy (`True/False/False`)
- [ ] etcd: 3 members, quorum OK
- [ ] All nodes `Ready`, no Disk/Memory pressure
- [ ] ODF **HEALTH_OK**, all PGs active+clean, OSDs up/in, 3 mons quorum
- [ ] No MCP Degraded; `master/worker/infra` all Updated
- [ ] No pending CSRs
- [ ] No certs expiring < 6 months
- [ ] No drain-blocking PDBs (`disruptionsAllowed >= 1`)
- [ ] Internal registry available
- [ ] No firing critical alerts
- [ ] Upgrade path confirmed in channel (`oc adm upgrade`)
- [ ] ODF version supports target OCP (N/N-1) — ODF upgraded first if needed (`07`)
- [ ] 🕐 Maintenance window scheduled & sized
- [ ] Stakeholders notified
- [ ] Rollback/contingency reviewed (`10`)
- [ ] F5 pools healthy (API 6443 + apps 80/443, all members up)

**Pre-upgrade sign-off:** SRE ____________  Date ________  From ______ → To ______

---

## DURING UPGRADE  — execution in `05`, EUS in `09`

### EUS-to-EUS only (`09`)
- [ ] Channel set to `eus-4.X`
- [ ] ⚠️ Paused `worker` + `infra` (+ custom) MCPs — 🔴 `master` NOT paused
- [ ] CP upgraded to intermediate version, verified Completed
- [ ] ✅ Fresh etcd backup before second hop
- [ ] CP upgraded to target EUS, verified Completed

### All upgrades
- [ ] ⚠️ Control plane upgrade started (`oc adm upgrade --to=…`)
- [ ] Control plane upgrade complete (all COs `True/False/False`)
- [ ] ODF HEALTH_OK verified post-control-plane (`07`)
- [ ] (EUS) ⚠️ Resumed `infra` MCP first; Ceph HEALTH_OK between nodes
- [ ] (EUS) ⚠️ Resumed `worker` MCP after infra complete
- [ ] Worker/infra nodes rolling (one per pool, `maxUnavailable=1`)
- [ ] ODF HEALTH_OK gated between each infra node
- [ ] All nodes updated to new OS image / kubelet

---

## POST-UPGRADE  — full validation in `08`

- [ ] ClusterVersion = **Completed** at target version
- [ ] All ClusterOperators = `True/False/False`
- [ ] All nodes `Ready` on new version (uniform OS/kubelet)
- [ ] All MCPs `Updated=True`, none Degraded
- [ ] etcd healthy (3 members, quorum)
- [ ] API server responding via F5 VIP (`/readyz`)
- [ ] Console accessible via F5 apps VIP
- [ ] Router/ingress functional (routes resolve, router on ≥2 infra)
- [ ] ODF **HEALTH_OK**
- [ ] All PVCs **Bound**; CSI provisioning smoke test passed
- [ ] NooBaa Ready
- [ ] Application smoke test passed
- [ ] Certificates valid, no pending CSRs
- [ ] ✅ **Post-upgrade etcd backup taken**
- [ ] Sign-off obtained

---

## SIGN-OFF

| Field | Value |
|---|---|
| Upgraded FROM version | |
| Upgraded TO version | |
| SRE name | |
| Date / time started | |
| Date / time completed | |
| Issues encountered (ref) | |
| Post-upgrade etcd backup location | |
| Final sign-off signature | |

---

All 12 files are complete. A few notes on what I tailored to your specific environment:

- **F5 L4 passthrough** is woven through `05` (TCP monitor behavior on 6443/443 during node reboots) and `08` (validation via the API and apps VIPs).
- **Custom `infra` MCP** is treated as the storage backbone everywhere — resume order is always infra-before-worker, with Ceph `HEALTH_OK` gating between each infra node (`04`, `07`, `09`).
- **`platform: none` / UPI** realities (no autoscaler, no auto node provisioning, manual CSR approval, vSphere out-of-band recovery) are called out in `05`, `06`, and `10`.
- **ODF N/N-1 ordering** (ODF upgraded first) is specified in `02` and `07`.
- The **master MCP never paused** warning is repeated at every relevant decision point.

One thing worth flagging for your planning: **4.20 is EUS but 4.21 is not** — there's no EUS-to-EUS path out of 4.21 (next EUS is 4.22), so if long maintenance windows are scarce, you may want to weigh sitting on 4.20 EUS versus moving to 4.21. I noted this in `02-upgrade-paths-matrix.md`.

Want me to write these out as actual files to a directory on disk, or adjust any version-specific assumptions (e.g., exact ODF channel names or your real node hostnames)?
