# OpenShift alerts → Event-Driven Ansible (AAP)

Reference implementation of a production-style structure for automatic remediation of OpenShift
alerts with EDA, with three scenarios you can trigger on purpose.

## Scenarios

| # | Alert | Trigger | Domain / rulebook | Action (job template) |
|---|---|---|---|---|
| 1 | `EDADemoAppUnavailable` | `oc -n eda-alerts set env deploy/eda-demo-app FAIL=true` | platform / `alertmanager-platform.yml` | `remediate-rollback-deployment`: roll back to the previous revision |
| 2 | `EDADemoAppScaledToZero` | `oc -n eda-alerts scale deploy/eda-demo-app --replicas=0` | platform / `alertmanager-platform.yml` | `remediate-scale-deployment`: scale back to `eda.remediation/replicas` |
| 3 | `EDADemoVolumeFillingUp` | `oc -n eda-alerts exec deploy/eda-demo-storage -- dd if=/dev/zero of=/data/cache/big bs=1M count=700` | storage / `alertmanager-storage.yml` | `remediate-cleanup-volume`: empty `eda.remediation/cleanup-path` on the PVC |

Scenarios 1 and 2 share one rulebook and differ only by the `eda_action` label on the alert:
adding scenario 2 did not change the rulebook. Scenario 3 belongs to another domain (team):
its own Event Stream, activation, allow-list, AAP credential and Kubernetes ServiceAccount.

## Design

```
PrometheusRule ──(labels: eda_domain, eda_action)──► platform Alertmanager
   └─ AlertmanagerConfig: only alerts with eda_domain + eda_action, one message per target
        ├─ eda_domain=platform ─► Event Stream "platform" ─► activation alertmanager-platform.yml
        │                                                   approved: rollback-deployment, scale-deployment
        └─ eda_domain=storage  ─► Event Stream "storage"  ─► activation alertmanager-storage.yml
                                                            approved: cleanup-volume
   each activation:  eda_action approved ─► job template "remediate-<eda_action>"
                                              still broken? → guardrails → act → verify → (failure) escalate
                     not approved        ─► log only
                     resolved            ─► log only (production: close the incident)
```

| Principle | Where |
|---|---|
| Only alerts tagged for automation reach EDA; paging/notifications stay in Alertmanager | `03-alertmanagerconfig.yaml` |
| One message per alert per target (Deployment or PVC) | `groupBy` in `03-alertmanagerconfig.yaml` |
| The alert picks the action (`eda_action` label), not the rulebook | `05-`, `08-prometheusrule*.yaml` |
| One rulebook **per domain**, not per alert; it never lists alert names | `extensions/eda/rulebooks/alertmanager-*.yml` |
| Approval gate per activation | `eda-config/activation-*-vars.yml` |
| Few **generic** actions, reused by many alerts | `playbooks/remediate-*.yml` |
| Guardrails in every action: "still broken?" check, input validation, opt-in label on the target, circuit breaker (max 3 / hour / target), verification, escalation | each playbook + `playbooks/tasks/remediation-guard.yml`, `escalate.yml` |
| The target's owner decides the details: replica count, what may be deleted | annotations `eda.remediation/replicas`, `eda.remediation/cleanup-path` |
| Least privilege per domain: separate ServiceAccounts / AAP credentials | `06-` (platform), `09-` (storage) |

**New automated alert** = add `eda_domain` + `eda_action` labels to its PrometheusRule (nothing
else if the action exists and is approved). **New action** = `playbooks/remediate-<action>.yml`
(own "still broken?" check, then import the guard and escalate tasks) + job template
`remediate-<action>` + add it to the domain's `approved_actions`. **New domain** = Event Stream +
secret + child route/receiver in `03` + rulebook + activation variables + ServiceAccount/credentials.

## Files

| File | What it does |
|---|---|
| `00-namespace.yaml` | Namespace `eda-alerts` |
| `01-cluster-monitoring-config.yaml` | User workload monitoring + `enableUserAlertmanagerConfig` |
| `02-eda-event-stream-secret.yaml` | Platform Event Stream URL and Basic auth (**real values: never commit**) |
| `02-eda-event-stream-storage-secret.yaml` | Storage Event Stream URL and Basic auth (**real values: never commit**) |
| `03-alertmanagerconfig.yaml` | Routes: `platform` and `storage` receivers; everything else to `null` |
| `04-demo-app.yaml` | `eda-demo-app` (scenarios 1-2): opt-in label, `eda.remediation/replicas: "1"` |
| `05-prometheusrule.yaml` | `EDADemoAppUnavailable`, `EDADemoAppScaledToZero` (platform) |
| `06-remediation-rbac.yaml` | Platform ServiceAccount + token: Deployments (get/patch), ReplicaSets (read) |
| `07-demo-storage.yaml` | `eda-demo-storage` + 1Gi PVC `eda-demo-data` (scenario 3): opt-in label, `cleanup-path: cache` |
| `08-prometheusrule-storage.yaml` | `EDADemoVolumeFillingUp`: PVC > 50% (storage) |
| `09-remediation-rbac-storage.yaml` | Storage ServiceAccount + token: pods (read, exec), PVCs (get/patch) |
| `../extensions/eda/rulebooks/alertmanager-platform.yml`, `alertmanager-storage.yml` | Domain rulebooks |
| `../eda-config/activation-platform-vars.yml`, `activation-storage-vars.yml` | `approved_actions`, `remediation_organization` per activation |
| `../playbooks/remediate-rollback-deployment.yml`, `remediate-scale-deployment.yml`, `remediate-cleanup-volume.yml` | Actions |
| `../playbooks/tasks/remediation-guard.yml`, `escalate.yml` | Shared guardrails and escalation |

Superseded (delete once AAP no longer uses them): `extensions/eda/rulebooks/rulebook.yml`,
`playbooks/fix-demo-app.yml`.

## 1. OpenShift side

```bash
# 02 and 02-...-storage must hold the real Event Stream URLs and credentials (see AAP step 1)
oc -n openshift-monitoring get cm cluster-monitoring-config -o yaml   # 01 replaces the whole config
oc apply -k eda-alerts/
```
`cluster-monitoring-config` is also in `gitops/Monitoring-WorkShop/monitoring/configmap.yaml`:
add `alertmanagerMain.enableUserAlertmanagerConfig: true` there too, or Argo CD reverts it.

## 2. AAP side

Do it once per domain (platform, storage) unless marked shared.

1. **Event Streams** (Automation Decisions): one *Basic Event Stream* credential + Event Stream
   per domain; URLs and credentials go in `02-eda-event-stream-secret.yaml` (platform) and
   `02-eda-event-stream-storage-secret.yaml` (storage).
2. **Kubernetes credentials** (Automation Execution), type *OpenShift or Kubernetes API Bearer Token*,
   endpoint `https://kubernetes.default.svc`, token and CA (`{.data.ca\.crt}`) from:
   - platform: `oc -n eda-alerts get secret eda-remediation-token -o jsonpath='{.data.token}' | base64 -d`
   - storage: `oc -n eda-alerts get secret eda-remediation-storage-token -o jsonpath='{.data.token}' | base64 -d`
3. **Project** (Automation Execution) from this repo. *(shared)*
4. **Job templates** in organization `eda-test` (= `remediation_organization`), any inventory,
   **Prompt on launch** for Extra variables:

   | Job template | Playbook | Credential |
   |---|---|---|
   | `remediate-rollback-deployment` | `playbooks/remediate-rollback-deployment.yml` | platform |
   | `remediate-scale-deployment` | `playbooks/remediate-scale-deployment.yml` | platform |
   | `remediate-cleanup-volume` | `playbooks/remediate-cleanup-volume.yml` | storage |

5. **EDA project** (Automation Decisions) from this repo. *(shared)*
6. **Rulebook activations**, Decision environment *Default Decision Environment*:

   | Activation | Rulebook | Event stream | Variables |
   |---|---|---|---|
   | Alertmanager - platform domain | `alertmanager-platform.yml` | platform | `eda-config/activation-platform-vars.yml` |
   | Alertmanager - storage domain | `alertmanager-storage.yml` | storage | `eda-config/activation-storage-vars.yml` |

   Credential on each: *Red Hat Ansible Automation Platform*, URL `http://aap.aap.svc/api/controller/`
   (or the route + `/api/controller/` with *Verify SSL* off). In production, one AAP user per
   domain, allowed to execute only that domain's `remediate-*` job templates.
7. Disable/delete the old activation (`rulebook.yml`) and job template (`change-deployment-env`).

## 3. Test

Each scenario: trigger → alert fires after ~1-2 min → activation logs `REMEDIATE ...` and launches
the job (Automation Execution → Jobs) → fixed → alert resolves ~1-2 min later → `RESOLVED ...`.

```bash
# Scenario 1 - bad rollout -> rollback
oc -n eda-alerts set env deploy/eda-demo-app FAIL=true
oc -n eda-alerts set env deploy/eda-demo-app --list            # after the job: FAIL=false

# Scenario 2 - scaled to 0 -> scale back up
oc -n eda-alerts scale deploy/eda-demo-app --replicas=0
oc -n eda-alerts get deploy eda-demo-app                        # after the job: 1/1

# Scenario 3 - volume filling up -> cleanup
oc -n eda-alerts exec deploy/eda-demo-storage -- dd if=/dev/zero of=/data/cache/big bs=1M count=700
oc -n eda-alerts exec deploy/eda-demo-storage -- df -h /data    # after the job: almost empty
```
The PVC usage metric is refreshed by the kubelet about every minute, so scenario 3 can take a
little longer to fire and to resolve.

Try the guardrails:

| Test | Expected |
|---|---|
| Repeat a scenario 4 times within an hour | 4th job fails: *Circuit breaker open* (escalation) |
| Remove the opt-in label (`oc -n eda-alerts label deploy/eda-demo-app eda.remediation/enabled-`, or on `pvc/eda-demo-data`) | Job fails: not opted in (escalation) |
| Scenario 3, but write the file to `/data/big` (outside `cache`) | Cleanup runs, verification fails: *space is used by something else* (escalation) |
| Remove an action from an activation's `approved_actions` | Activation logs `NOT APPROVED`, no job |
| Fix it by hand before the job runs | Job ends with "nothing changed" |

Reset a circuit breaker: `oc -n eda-alerts annotate deploy/eda-demo-app eda.remediation/attempts-`
(or `pvc/eda-demo-data`).

Delivery problems on the Alertmanager side:
```bash
oc -n openshift-monitoring logs alertmanager-main-0 -c alertmanager | grep -i eda   # 401 / x509 / 404
```

## 4. Clean up

```bash
oc delete -k eda-alerts/   # also deletes cluster-monitoring-config (01): re-create it if other settings were in it
```
or delete the files one by one, all but `01-cluster-monitoring-config.yaml`.

## Going to production (not in this lab)

- **Escalation**: replace the debug in `playbooks/tasks/escalate.yml` with an incident
  (e.g. `servicenow.itsm.incident`), and close it from the *Resolved* rule.
- **Workflows**: wrap risky actions in a workflow job template with an approval node.
- **Storms**: add `inhibitRules` in the AlertmanagerConfig (e.g. node down suppresses pod alerts on that node).
- **Delivery**: events sent while an activation is down are lost; Alertmanager re-sends firing
  alerts every `repeatInterval`. If every event must be processed, put Kafka in between.
- **Rollout of new actions**: start them notify-only, then approve them.
- **CI**: `ansible-lint` + `ansible-rulebook` tests with sample Alertmanager payloads
  (`ansible.eda.generic` source), as used to validate these rulebooks.
- **Monitor EDA itself**: activation not running, remediation job failures, launch rate.
