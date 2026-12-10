# OpenShift alerts → Event-Driven Ansible (AAP)

Sends alerts from the OpenShift **platform Alertmanager** to an **EDA Event Stream** in AAP
(`aap` namespace, https://aap-aap.apps.ab-ocp.gmezamer.rh-igc.com).

```
eda-demo-app (FAIL=true) ──► PrometheusRule (Thanos Ruler) ──► platform Alertmanager
      ──► AlertmanagerConfig (eda-alerts) ──► webhook (Basic auth) ──► EDA Event Stream ──► rulebook activation
      ──► job template "Fix eda-demo-app" ──► sets FAIL=false ──► alert resolves
```

Only alerts from the `eda-alerts` namespace are routed to EDA. The cluster's other alert routing is not changed.

| File | What it does |
|---|---|
| `00-namespace.yaml` | Namespace `eda-alerts` |
| `01-cluster-monitoring-config.yaml` | Turns on user workload monitoring and `enableUserAlertmanagerConfig` |
| `02-eda-event-stream-secret.yaml` | Event Stream URL and Basic auth username/password (**edit before applying**) |
| `03-alertmanagerconfig.yaml` | Webhook receiver and route to EDA |
| `04-demo-app.yaml` | `eda-demo-app`, a Deployment you break/fix with the `FAIL` env var |
| `05-prometheusrule.yaml` | `EDADemoAppUnavailable`: fires while the app has no available pod |
| `06-remediation-rbac.yaml` | ServiceAccount `eda-remediation` + token: may only patch Deployments in `eda-alerts` |
| `../extensions/eda/rulebooks/rulebook.yml` | Rulebook (AAP side): launches the remediation job on *firing* |
| `../playbooks/fix-demo-app.yml` | Remediation playbook: sets `FAIL=false`, waits until the app is available |
| `../collections/requirements.yml` | `kubernetes.core`, installed by the project sync if the EE lacks it |

## 1. AAP side (steps 1-2 first, to get the URL)

1. **Automation Decisions → Infrastructure → Credentials**: create a credential of type
   **Basic Event Stream** with a username and password.
2. **Automation Decisions → Event Streams**: create one with that credential, and copy its URL.
   Leave *Forward events to rulebook activation* on.
3. Apply the OpenShift side (section 2) now, so the `eda-remediation` token exists.
4. **Automation Execution → Infrastructure → Credentials**: create a credential of type
   **OpenShift or Kubernetes API Bearer Token**:
   - *API endpoint*: `https://kubernetes.default.svc` (jobs run as pods on this same cluster)
   - *API authentication bearer token*: `oc -n eda-alerts get secret eda-remediation-token -o jsonpath='{.data.token}' | base64 -d`
   - *Certificate Authority data*: `oc -n eda-alerts get secret eda-remediation-token -o jsonpath='{.data.ca\.crt}' | base64 -d`
5. **Automation Execution → Projects**: create a project from this Git repo.
6. **Automation Execution → Templates**: create a job template named exactly **`Fix eda-demo-app`**
   in organization **Default** (the rulebook looks it up by name):
   - *Inventory*: any (e.g. *Demo Inventory*), the playbook runs on localhost
   - *Playbook*: `playbooks/fix-demo-app.yml`
   - *Credentials*: the bearer token credential from step 4
   - *Extra variables*: check **Prompt on launch**, otherwise the variables EDA sends are ignored
7. **Automation Decisions → Projects**: create an EDA project from this Git repo.
8. **Automation Decisions → Rulebook Activations**: create one with `rulebook.yml`, and:
   - *Event streams*: select the stream from step 2 (it replaces the `ansible.eda.webhook` source)
   - *Credential*: a **Red Hat Ansible Automation Platform** credential (gateway URL and a user/token
     that can execute `Fix eda-demo-app`): `run_job_template` needs it.

## 2. OpenShift side

```bash
# Fill in url / username / password from step 1
vi 02-eda-event-stream-secret.yaml

# cluster-monitoring-config replaces the whole config: check what is there first
oc -n openshift-monitoring get cm cluster-monitoring-config -o yaml

oc apply -k .
```

> `cluster-monitoring-config` is also managed in `gitops/Monitoring-WorkShop/monitoring/configmap.yaml`.
> Add `alertmanagerMain.enableUserAlertmanagerConfig: true` there too, or Argo CD will revert it.

## 3. Verify

```bash
# Alertmanager restarted with user AlertmanagerConfig support, and loaded the receiver
oc -n openshift-monitoring rollout status sts/alertmanager-main
oc -n openshift-monitoring exec alertmanager-main-0 -c alertmanager -- \
  amtool config show --alertmanager.url=http://localhost:9093 | grep -A3 eda-event-stream

# The demo app is running
oc -n eda-alerts get pods -l app=eda-demo-app

# Delivery errors to EDA show here (401 = credentials, x509 = TLS, 404 = URL)
oc -n openshift-monitoring logs alertmanager-main-0 -c alertmanager | grep -i eda
```

## 4. Raise and resolve the alert

```bash
# Break the app: the pod crash-loops, the alert fires after ~1-2 min
oc -n eda-alerts set env deploy/eda-demo-app FAIL=true
oc -n eda-alerts get pods -l app=eda-demo-app -w      # CrashLoopBackOff

# Check that Alertmanager has it
oc -n openshift-monitoring exec alertmanager-main-0 -c alertmanager -- \
  amtool alert query alertname=EDADemoAppUnavailable --alertmanager.url=http://localhost:9093

# EDA fixes it: ~1 min after the alert fires, the "Fix eda-demo-app" job runs and sets FAIL=false
oc -n eda-alerts get deploy eda-demo-app -o jsonpath='{.spec.template.spec.containers[0].env}'; echo

# To test without remediation (disable the activation first), fix it by hand:
oc -n eda-alerts set env deploy/eda-demo-app FAIL=false
```

Timeline: break → ~1-2 min alert fires → EDA launches the job (Automation Execution → Jobs)
→ pod healthy again → ~1-2 min later the alert resolves and EDA logs `RESOLVED`.
Alertmanager re-sends a still-firing alert every 5 min; the rulebook's `throttle` launches
at most one job per deployment every 10 minutes.

The alert is also visible in the console: Observe → Alerting (filter on *User* source).
In AAP, the Event Stream's *Events received* counter increases, and the activation's
**History → instance → output** shows the `FIRING EDADemoAppUnavailable: eda-alerts/eda-demo-app` message.

Test the Event Stream without Alertmanager:

```bash
curl -sk -u 'alertmanager:PASSWORD' -H 'Content-Type: application/json' \
  -d '{"status":"firing","commonLabels":{"alertname":"EDADemoAppUnavailable","namespace":"eda-alerts","deployment":"eda-demo-app"},"commonAnnotations":{"summary":"manual test"}}' \
  'https://aap-aap.apps.ab-ocp.gmezamer.rh-igc.com/eda-event-streams/api/eda/v1/external_event_stream/<uuid>/post/'
```

## 5. Clean up

```bash
oc delete -f 06-remediation-rbac.yaml -f 05-prometheusrule.yaml -f 04-demo-app.yaml -f 03-alertmanagerconfig.yaml \
  -f 02-eda-event-stream-secret.yaml -f 00-namespace.yaml
```
Leave `cluster-monitoring-config` in place, or remove only the `alertmanagerMain` block.

## Next: real alerts

- **Your own apps' alerts**: put more PrometheusRules in `eda-alerts`, or copy `02`/`03` into the app's namespace.
- **Platform alerts** (e.g. `KubePodCrashLooping`, `NodeNotReady`): AlertmanagerConfig can't route these.
  Add a receiver and route to the `alertmanager-main` secret in `openshift-monitoring`
  (Observe → Alerting → Alertmanager in the console) with the same URL and `basic_auth`.
