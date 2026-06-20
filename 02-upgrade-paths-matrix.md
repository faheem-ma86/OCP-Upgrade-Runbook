# 02 — Upgrade Paths & Version Matrix

> **Golden rule:** Never skip a minor version on the data plane. Control-plane-only EUS fast paths still traverse the intermediate version internally.

---

## 1. Minor-version rule

OpenShift supports **sequential minor upgrades only**:

```
4.18 → 4.19 → 4.20 → 4.21   ✅ supported
4.18 → 4.20                 ❌ unsupported (skips 4.19)
```

Z-stream (patch) upgrades within a minor are always fine: `4.20.10 → 4.20.18`.

---

## 2. EUS vs non-EUS

| Type | Versions | Channel prefix | Support window |
|---|---|---|---|
| **EUS (Extended Update Support)** | 4.12, 4.14, 4.16, 4.18, 4.20 | `eus-4.X` | Extended (longer support) |
| **Standard (odd / non-EUS)** | 4.13, 4.15, 4.17, 4.19, 4.21 | `stable-4.X` / `fast-4.X` | Standard (shorter) |

> EUS releases are the even-numbered minors. They enable the **EUS-to-EUS fast path**, where the worker/infra data plane reboots **once** instead of twice.

---

## 3. EUS-to-EUS fast path

EUS-to-EUS lets you jump from one EUS release to the next while **pausing worker/infra MCPs**, so nodes reboot a single time at the end.

| From EUS | To EUS | Intermediate (CP traverses) | Worker reboots |
|---|---|---|---|
| 4.12 | 4.14 | 4.13 | 1 (vs 2) |
| 4.14 | 4.16 | 4.15 | 1 |
| 4.16 | 4.18 | 4.17 | 1 |
| 4.18 | 4.20 | 4.19 | 1 |

**Mechanism:** pause non-master MCPs → upgrade control plane to intermediate → upgrade control plane to target EUS → resume MCPs → nodes roll once to the final version. Full procedure in `09-eus-to-eus-upgrade.md`.

> ⚠️ The **master** MCP is *never* paused. Only `worker` + `infra` (+ any custom pools).

---

## 4. Channels

| Channel | Purpose | Production? |
|---|---|---|
| `stable-4.X` | Fully validated, conservative rollout | ✅ Yes (default choice) |
| `fast-4.X` | Released but earlier in rollout | ✅ Yes (acceptable) |
| `eus-4.X` | Required for EUS-to-EUS fast path | ✅ Yes (EUS only) |
| `candidate-4.X` | Pre-release / testing | ❌ **No** |

---

## 5. Commands

### Check current version & channel

```bash
oc get clusterversion version -o jsonpath='Version: {.status.desired.version}{"\n"}Channel: {.spec.channel}{"\n"}'
oc adm upgrade
```

### List available updates in the current channel

```bash
oc adm upgrade
# Include conditional/risky updates:
oc adm upgrade --include-not-recommended
```

### Switch channel

```bash
# Standard, e.g. moving to stable-4.21:
oc adm upgrade channel stable-4.21

# EUS path, e.g. preparing 4.18 → 4.20:
oc adm upgrade channel eus-4.20

# Verify:
oc get clusterversion version -o jsonpath='{.spec.channel}{"\n"}'
```

### Inspect the update graph / recommended targets

```bash
oc adm upgrade
# Look at "Recommended updates" and any "Supported but not recommended" with reasons.
```

> Cross-check every target against the Red Hat Update Path tool:
> https://access.redhat.com/labs/ocpupgradegraph/update_path

---

## 6. Full upgrade matrix (this cluster: 4.20 / 4.21)

| From | To | Channel to set | Type | EUS eligible | Worker reboots | Notes |
|---|---|---|---|---|---|---|
| 4.18.x | 4.19.x | `stable-4.19` | minor | — | 1 | Standard hop |
| 4.19.x | 4.20.x | `stable-4.20` | minor | — | 1 | Standard hop |
| 4.18.x | 4.20.x | `eus-4.20` | EUS fast path | ✅ | 1 | CP traverses 4.19; pause MCPs — see `09` |
| 4.20.x | 4.21.x | `stable-4.21` | minor | — | 1 | 4.21 is odd/non-EUS |
| 4.20.y | 4.20.z | `stable-4.20` | z-stream | — | 1 | Patch only, lowest risk |
| 4.21.y | 4.21.z | `stable-4.21` | z-stream | — | 1 | Patch only |

> 4.20 is EUS; 4.21 is **not** EUS. There is no EUS-to-EUS path *out of* 4.21 — the next EUS is 4.22. Plan accordingly.

---

## 7. ODF version alignment (mandatory)

ODF must be supported on the target OCP version (**N or N-1** rule). **Upgrade ODF to a version that supports the target OCP, generally BEFORE the OCP upgrade.**

| OCP target | Minimum compatible ODF | Recommended action |
|---|---|---|
| 4.19 | ODF 4.18 / 4.19 | Align ODF to 4.18+ before OCP |
| 4.20 | ODF 4.19 / 4.20 | Align ODF to 4.19+ before OCP |
| 4.21 | ODF 4.20 / 4.21 | Align ODF to 4.20+ before OCP |

> Always confirm against the live interop matrix: https://access.redhat.com/articles/4731161
> Full ODF coordination procedure: `07-odf-storage-considerations.md`.
