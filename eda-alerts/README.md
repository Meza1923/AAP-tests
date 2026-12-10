# OpenShift alerts → Event-Driven Ansible (AAP)

Sends alerts from the OpenShift **platform Alertmanager** to an **EDA Event Stream** in AAP
(`aap` namespace, https://aap-aap.apps.ab-ocp.gmezamer.rh-igc.com).

```
eda-demo-app (FAIL=true) ──► PrometheusRule (Thanos Ruler) ──► platform Alertmanager
      ──► AlertmanagerConfig (eda-alerts) ──► webhook (Basic auth) ──► EDA Event Stream ──► rulebook activation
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
| `eda-side/rulebook.yml` | Reference rulebook for the AAP side (not applied to OpenShift) |

## 1. AAP side (do this first, to get the URL)

1. **Automation Decisions → Infrastructure → Credentials**: create a credential of type
   **Basic Event Stream** with a username and password.
2. **Automation Decisions → Event Streams**: create one with that credential, and copy its URL.
   Leave *Forward events to rulebook activation* on.
3. Push `eda-side/rulebook.yml` to a Git repo under `extensions/eda/rulebooks/`, create an EDA project for it,
   then a **Rulebook Activation** that uses this rulebook. In *Event streams*, select the stream
   to replace the `ansible.eda.webhook` source.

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

# Fix the app: the alert resolves, and EDA receives status "resolved"
oc -n eda-alerts set env deploy/eda-demo-app FAIL=false
```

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
oc delete -f 05-prometheusrule.yaml -f 04-demo-app.yaml -f 03-alertmanagerconfig.yaml \
  -f 02-eda-event-stream-secret.yaml -f 00-namespace.yaml
```
Leave `cluster-monitoring-config` in place, or remove only the `alertmanagerMain` block.

## Next: real alerts

- **Remediation**: point the firing rule in `eda-side/rulebook.yml` at a job template that sets `FAIL=false`,
  and EDA fixes the app by itself.
- **Your own apps' alerts**: put more PrometheusRules in `eda-alerts`, or copy `02`/`03` into the app's namespace.
- **Platform alerts** (e.g. `KubePodCrashLooping`, `NodeNotReady`): AlertmanagerConfig can't route these.
  Add a receiver and route to the `alertmanager-main` secret in `openshift-monitoring`
  (Observe → Alerting → Alertmanager in the console) with the same URL and `basic_auth`.
