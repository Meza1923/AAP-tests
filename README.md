# AAP-tests: OpenShift alerts → Event-Driven Ansible remediation

OpenShift alerts are sent to Event-Driven Ansible (EDA) in AAP, which launches a job that fixes
the problem. Setup steps are in [eda-alerts/README.md](eda-alerts/README.md).

## How it works

- An alert opts in to automation with two labels: `eda_domain` picks the Event Stream and the
  rulebook activation; `eda_action` picks the fix.
- Each domain has one rulebook activation. It launches job template `remediate-<eda_action>`
  only if the action is in its `approved_actions` (`eda-config/activation-<domain>-vars.yml`).
- Each remediation playbook checks that the problem still exists, then runs the guardrails:
  the target must have the opt-in label `eda.remediation/enabled=true`, and the circuit
  breaker allows at most 3 runs per target per hour. It then fixes the problem and verifies
  the fix. If any step fails, it escalates.

## Layout

| Path | Content |
|---|---|
| `eda-alerts/` | OpenShift manifests: Alertmanager routing, PrometheusRules, demo apps, RBAC |
| `extensions/eda/rulebooks/` | Rulebooks, one per domain |
| `eda-config/` | Variables of each rulebook activation (`approved_actions`) |
| `playbooks/` | Remediation playbooks, and the shared guardrail and escalation tasks in `tasks/` |

---

## Rulebook: platform domain

| Item | Value |
|---|---|
| Rulebook activation | Alertmanager - platform domain |
| Rulebook | `extensions/eda/rulebooks/alertmanager-platform.yml` |
| Activation variables | `eda-config/activation-platform-vars.yml` (`approved_actions`: `rollback-deployment`, `scale-deployment`) |
| Automation it triggers | Job templates `remediate-rollback-deployment` and `remediate-scale-deployment` |
| Event stream | platform (cluster secret `eda-event-stream`) |
| PrometheusRule | `eda-demo-app` (`eda-alerts/05-prometheusrule.yaml`): `EDADemoAppUnavailable`, `EDADemoAppScaledToZero` |
| Description | Fixes problems with Deployments. One rulebook handles both alerts and runs a different playbook for each, picked by the alert's `eda_action` label. Adding the second alert did not change the rulebook. |

### Flow: bad rollout → rollback

| Item | Value |
|---|---|
| Alert | `EDADemoAppUnavailable`: fewer available replicas than desired, for 1 minute |
| `eda_action` | `rollback-deployment` |
| Job template | `remediate-rollback-deployment` |
| Playbook | `playbooks/remediate-rollback-deployment.yml` |
| Trigger | `oc -n eda-alerts set env deploy/eda-demo-app FAIL=true` |
| Result | Deployment rolled back to the previous revision (`FAIL=false`) |

1. The new revision of `eda-demo-app` crashes on start and the pod crash-loops.
2. After 1 minute `EDADemoAppUnavailable` fires, and Alertmanager sends it to the platform Event Stream.
3. The platform activation finds `rollback-deployment` in `approved_actions` and launches `remediate-rollback-deployment`.
4. The job rolls back to the previous revision and checks that the Deployment is available.
5. The alert resolves, and the activation logs `RESOLVED`.

### Flow: scaled to 0 → scale back up

| Item | Value |
|---|---|
| Alert | `EDADemoAppScaledToZero`: 0 desired replicas, for 1 minute |
| `eda_action` | `scale-deployment` |
| Job template | `remediate-scale-deployment` |
| Playbook | `playbooks/remediate-scale-deployment.yml` |
| Trigger | `oc -n eda-alerts scale deploy/eda-demo-app --replicas=0` |
| Result | Deployment scaled back to its `eda.remediation/replicas` annotation (1) |

1. `eda-demo-app` is scaled to 0, although it must always run.
2. After 1 minute `EDADemoAppScaledToZero` fires, and Alertmanager sends it to the platform Event Stream.
3. The platform activation finds `scale-deployment` in `approved_actions` and launches `remediate-scale-deployment`.
4. The job scales the Deployment back to 1 replica and checks that it is available.
5. The alert resolves, and the activation logs `RESOLVED`.

## Rulebook: storage domain

| Item | Value |
|---|---|
| Rulebook activation | Alertmanager - storage domain |
| Rulebook | `extensions/eda/rulebooks/alertmanager-storage.yml` |
| Activation variables | `eda-config/activation-storage-vars.yml` (`approved_actions`: `cleanup-volume`) |
| Automation it triggers | Job template `remediate-cleanup-volume` |
| Event stream | storage (cluster secret `eda-event-stream-storage`) |
| PrometheusRule | `eda-demo-storage` (`eda-alerts/08-prometheusrule-storage.yaml`): `EDADemoVolumeFillingUp` |
| Description | Fixes volumes that fill up with disposable data. A separate domain, with its own Event Stream, activation, approved actions and ServiceAccount: it cannot run the platform's actions, and the platform cannot run its actions. |

### Flow: volume filling up → cleanup

| Item | Value |
|---|---|
| Alert | `EDADemoVolumeFillingUp`: PVC `eda-demo-data` more than 50% full, for 1 minute |
| `eda_action` | `cleanup-volume` |
| Job template | `remediate-cleanup-volume` |
| Playbook | `playbooks/remediate-cleanup-volume.yml` |
| Trigger | `oc -n eda-alerts exec deploy/eda-demo-storage -- dd if=/dev/zero of=/data/cache/big bs=1M count=700` |
| Result | Only the directory in the PVC's `eda.remediation/cleanup-path` annotation (`/data/cache`) is emptied |

1. A 700 MB file is written to `/data/cache`, and the 1Gi PVC is about 70% full.
2. After 1 minute `EDADemoVolumeFillingUp` fires, and Alertmanager sends it to the storage Event Stream.
3. The storage activation finds `cleanup-volume` in `approved_actions` and launches `remediate-cleanup-volume`.
4. The job finds the pod that mounts the PVC, empties `/data/cache`, and checks that usage is below 50%.
5. The alert resolves, and the activation logs `RESOLVED`.

---

Do not commit real values in `eda-alerts/02-*-secret.yaml`.
