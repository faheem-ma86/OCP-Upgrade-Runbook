# 08 — Post-Upgrade Validation

> Run the full sequence after the upgrade reports complete (or after each EUS hop for the control-plane portion). All rows must be 🟢 before declaring success.

---

## 1. ClusterVersion = Completed

```bash
oc get clusterversion
oc get clusterversion version -o jsonpath='{range .status.history[0]}{.version} {.state}{"\n"}{end}'
oc get clusterversion version -o jsonpath='{range .status.conditions[*]}{.type}={.status} {.message}{"\n"}{end}'
```
| 🟢 `history[0].state=Completed`, version=target, `Progressing=False Available=True Failing=False` | 🔴 anything else |

## 2. All ClusterOperators healthy

```bash
oc get co
oc get co -o json | jq -r '.items[] | select(
  ([.status.conditions[]|select(.type=="Available").status]!=["True"]) or
  ([.status.conditions[]|select(.type=="Degraded").status]!=["False"]) or
  ([.status.conditions[]|select(.type=="Progressing").status]!=["False"])) | .metadata.name'
```
| 🟢 every CO `True/False/False`, all at target version | 🔴 any Degraded/Progressing |

## 3. All nodes Ready on new version

```bash
oc get nodes -o wide
oc get nodes -o custom-columns=NAME:.metadata.name,STATUS:.status.conditions[-1].type,OS:.status.nodeInfo.osImage,KUBELET:.status.nodeInfo.kubeletVersion
```
| 🟢 all `Ready`, uniform OS image + kubelet version | 🔴 any NotReady or version mismatch |

## 4. All MCPs updated, not degraded

```bash
oc get mcp
```
| 🟢 master/worker/infra all `UPDATED=True UPDATING=False DEGRADED=False`, counts match | 🔴 any Degraded or count mismatch |

## 5. etcd health

```bash
ETCD_POD=$(oc -n openshift-etcd get pods -l app=etcd -o jsonpath='{.items[0].metadata.name}')
oc -n openshift-etcd rsh -c etcdctl ${ETCD_POD} etcdctl endpoint health --cluster -w table
oc -n openshift-etcd rsh -c etcdctl ${ETCD_POD} etcdctl endpoint status --cluster -w table
```
| 🟢 3 members healthy, one leader | 🔴 member unhealthy / no leader |

## 6. API server responding

```bash
oc whoami
oc get --raw='/readyz?verbose' | tail -5
oc get --raw='/healthz'
curl -sk https://api.<cluster-domain>:6443/healthz   # via F5 VIP
```
| 🟢 `ok`, `readyz` all checks passed, F5 VIP returns ok | 🔴 timeouts / 500s |

## 7. Console accessible

```bash
oc get co console
oc -n openshift-console get route console -o jsonpath='https://{.spec.host}{"\n"}'
curl -skI https://console-openshift-console.apps.<cluster-domain> | head -1
```
| 🟢 console CO Available, route returns 200/302 via F5 apps VIP | 🔴 unreachable |

## 8. Router / ingress functional

```bash
oc get co ingress
oc -n openshift-ingress get pods -o wide      # replicas across ≥2 infra nodes
oc -n openshift-ingress-operator get ingresscontroller default -o jsonpath='{.status.availableReplicas}{"\n"}'
# Test an app route end-to-end through the F5 apps VIP:
curl -skI https://<some-app-route>.apps.<cluster-domain> | head -1
```
| 🟢 ingress Available, router pods Running on ≥2 infra nodes, routes resolve via F5 | 🔴 router down or route 503 |

## 9. ODF / Ceph health

```bash
TOOLS=$(oc -n openshift-storage get pod -l app=rook-ceph-tools -o jsonpath='{.items[0].metadata.name}')
oc -n openshift-storage rsh ${TOOLS} ceph status
oc -n openshift-storage rsh ${TOOLS} ceph health detail
```
| 🟢 HEALTH_OK, PGs active+clean, OSDs up/in, mons in quorum | 🔴 HEALTH_ERR / degraded PGs |

## 10. All PVCs Bound

```bash
oc get pvc --all-namespaces | grep -v Bound || echo "all PVCs Bound"
oc get pv | grep -vE 'Bound|Available' || echo "no problematic PVs"
```
| 🟢 all PVCs Bound | 🔴 any Pending/Lost |

## 11. CSI drivers functional

```bash
oc -n openshift-storage get pods -l app=csi-rbdplugin
oc -n openshift-storage get pods -l app=csi-cephfsplugin
# Quick provisioning smoke test:
cat <<'EOF' | oc apply -f -
apiVersion: v1
kind: PersistentVolumeClaim
metadata: {name: upgrade-smoke, namespace: default}
spec: {accessModes: [ReadWriteOnce], resources: {requests: {storage: 1Gi}}, storageClassName: ocs-storagecluster-ceph-rbd}
EOF
oc -n default get pvc upgrade-smoke    # should reach Bound
oc -n default delete pvc upgrade-smoke
```
| 🟢 smoke PVC Binds then deletes cleanly | 🔴 stuck Pending |

## 12. NooBaa healthy

```bash
oc -n openshift-storage get noobaa
oc -n openshift-storage get backingstore
```
| 🟢 NooBaa Phase=Ready, backingstores Ready | 🔴 not Ready |

## 13. Application workload spot-check

```bash
oc get pods --all-namespaces | grep -vE 'Running|Completed' | grep -v 'NAMESPACE' || echo "no failing pods"
oc get deploy,sts --all-namespaces -o json | jq -r '.items[]
  | select((.status.readyReplicas // 0) < (.spec.replicas // 1))
  | "\(.metadata.namespace)/\(.metadata.name) ready=\(.status.readyReplicas)/\(.spec.replicas)"'
```
| 🟢 all critical apps full replica count, no crashloops | 🔴 workloads degraded |

## 14. Certificate validity post-upgrade

```bash
oc get co kube-apiserver -o json | jq '.status.conditions[]|select(.type=="Degraded")'
oc -n openshift-ingress get secret <router-cert> -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -enddate
oc get csr | grep Pending || echo "no pending CSRs"
```
| 🟢 no cert warnings, no pending CSRs, certs valid | 🔴 expiring/expired certs, pending CSRs |

---

## POST-UPGRADE SIGN-OFF TABLE

| # | Check | Result (🟢/🟡/🔴) | Notes | Initials |
|---|---|---|---|---|
| 1 | ClusterVersion = Completed at target | | | |
| 2 | All ClusterOperators healthy | | | |
| 3 | All nodes Ready on new version | | | |
| 4 | All MCPs Updated, not Degraded | | | |
| 5 | etcd healthy | | | |
| 6 | API server responding (via F5 VIP) | | | |
| 7 | Console accessible | | | |
| 8 | Router/ingress functional (via F5 VIP) | | | |
| 9 | ODF/Ceph HEALTH_OK | | | |
| 10 | All PVCs Bound | | | |
| 11 | CSI provisioning smoke test passed | | | |
| 12 | NooBaa healthy | | | |
| 13 | Application smoke test passed | | | |
| 14 | Certificates valid, no pending CSRs | | | |
| — | **Post-upgrade etcd backup taken** ✅ | | | |

| Field | Value |
|---|---|
| Upgraded from | |
| Upgraded to | |
| Date / time complete | |
| SRE name | |
| Sign-off | |
