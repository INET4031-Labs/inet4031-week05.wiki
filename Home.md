## Week 5: Observability and Monitoring

**Sprint 3 Kickoff**

### Overview

In this lab, you deploy the kube-prometheus-stack using Helm into your k3d cluster, configure Prometheus to scrape container metrics from cAdvisor and kubelet, and build Grafana dashboards that surface the USE method (Utilization, Saturation, Errors) for your application stack. After completing this lab, you will have a working observability stack producing real metrics from your application, with Prometheus confirmed to scrape the specific metric (`container_cpu_cfs_throttled_periods_total`) that Week 9 depends on for CPU throttling diagnosis.

> **Cross-week dependency (mandatory):** This lab has a specific metric verification step that must pass before Week 9 can work. Do not skip Validation Check 3.

### Learning Objectives

- Deploy kube-prometheus-stack using Helm into a Kubernetes namespace
- Verify Prometheus is scraping cAdvisor and kubelet metrics (not just node_exporter)
- Build Grafana dashboards using the USE method for CPU, memory, and network
- Configure a Grafana alert on error rate
- Interpret metric output to distinguish utilization from saturation

### Prerequisites

- Week 4 complete: k3d cluster running, application deployed, OpenTofu managing Kubernetes resources
- `helm` available in the container (installed in this lab)

### Pulling This Week's Starter Content Into Your Team Repo

This repo (`inet4031-week05`) is instructor-provided starter/reference content for Week 5, not something you clone standalone. Pull only what you need into your team's single repo. The System Admin leads this step.

```bash
git clone https://github.com/INET4031-Labs/inet4031-week05.git temp-week05
rm -rf temp-week05/.git
mkdir -p week-5
mv temp-week05/prometheus-values.yaml temp-week05/smoke-test.js week-5/
cp -r temp-week05/docs/. docs/
cp temp-week05/scripts/check-week5.sh scripts/
rm -rf temp-week05
```

> **Why remove `temp-week05/.git` before copying anything in?** If you skip that step, you'd end up with a second, independent Git repository nested inside your team's repository. Git would track your team repo but ignore everything inside `temp-week05`, so none of the starter files would actually show up when you check `git status`.

`prometheus-values.yaml` and `smoke-test.js` land in `week-5/` and still have `TODO` review comments for you to work through, they are starting points, not finished answers. `docs/` merges into your repo's root-level `docs/`.

### Sprint Review: Sprint 2

**Step 1.** Open the sprint board. Move all Sprint 2 items to Done. For incomplete items, add a one-line note on what remains. Open your team's GitHub project board. Move all completed Sprint 2 items to Done. For any incomplete items, add a one-sentence note explaining what was not finished.

**Step 2.** As a team, fill out the What Went Well, What Could Be Better, and What We'll Do Differently Next Sprint sections of `docs/sprint-2-retrospective.md`. The Scrum Master facilitates and records the Team Contributions table. Copy your answers into the Google Doc under "Sprint 2 Close."

- What did you contribute to Sprint 2?
- What is the most important thing the team shipped?
- What would you do differently if Sprint 2 started again?

**Step 3.** Environment checkpoint.

```bash
k3d cluster list
kubectl get nodes
kubectl get pods
git log --oneline -5
```

Paste output into Google Doc under "Sprint 3 Kickoff -- Environment State."

**Step 4.** Assign Sprint 3 roles and open Sprint 3 issues on the board.

---

### Part 1: Install Helm and Deploy kube-prometheus-stack

> **Background:** kube-prometheus-stack is a Helm chart that bundles Prometheus, Grafana, Alertmanager, and a set of pre-built dashboards into a single deployable package. Helm is a package manager for Kubernetes that templates and packages Kubernetes manifests so they can be installed with a single command.

**Step 1.** Install Helm inside the team container.

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

Verify:

```bash
helm version
```

Expected: output beginning with `version.BuildInfo{Version:"v3.x.x"`.

**Step 2.** Add the Prometheus community Helm chart repository.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Expected: `Update Complete. Happy Helming!`

**Step 3.** Create a namespace for the monitoring stack.

```bash
kubectl create namespace monitoring
```

**Step 4.** Look at the file in `week-5/prometheus-values.yaml`. This configuration enables cAdvisor and kubelet scraping explicitly. This is what makes Week 9's CPU throttling diagnosis work.

```yaml
prometheus:
  prometheusSpec:
    serviceMonitorSelectorNilUsesHelmValues: false

kubelet:
  enabled: true
  serviceMonitor:
    https: true

grafana:
  adminPassword: "changethis"
  service:
    type: NodePort
    nodePort: 30080

alertmanager:
  enabled: true
```

**Step 5.** Deploy the kube-prometheus-stack.

```bash
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f week-5/prometheus-values.yaml
```

This takes two to three minutes.

**Step 6.** Watch the pods come up.

```bash
kubectl get pods -n monitoring --watch
```

Wait until all pods show `Running` or `Completed`. Press `Ctrl+C` when stable.

**Take a screenshot of all monitoring pods in the `Running` state. Add it to your team's Google Doc.**

**Discussion (add to Google Doc):** kube-prometheus-stack was deployed with Helm. What is the difference between `helm install` and `kubectl apply -f`? Why would a team choose Helm for this use case? This lab required Prometheus to scrape cAdvisor and kubelet, not just node_exporter. What does node_exporter provide that kubelet/cAdvisor does not, and vice versa?

---

### Part 2: Verify cAdvisor/kubelet Metrics Are Available

> **This step is mandatory.** Week 9's CPU throttling diagnosis queries `rate(container_cpu_cfs_throttled_periods_total[5m])`. If Prometheus is not scraping kubelet metrics, this query returns no data and Week 9 fails. Complete this verification before moving on.

**Step 7.** Port-forward Prometheus to your local port. Before you do this, open a new terminal window and ensure that it is SSH'd into your lab environment. Then run the command below:

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-prometheus 9090:9090 &
```

**Step 8.** Query Prometheus for the throttling metric. Switch from the secondary terminal window to your main one and run the following command below:

```bash
curl -s 'http://localhost:9090/api/v1/query?query=container_cpu_cfs_throttled_periods_total' \
  | python3 -c "import json,sys; d=json.load(sys.stdin); r=d['data']['result']; print(f'PASS -- {len(r)} series found') if r else print('FAIL -- no data returned')"
```

Expected: `PASS -- N series found` where N is greater than zero.

If you see `FAIL`: Prometheus is not scraping kubelet. The most common cause is that the kubelet ServiceMonitor was not created. Verify:

```bash
kubectl get servicemonitor -n monitoring
```

You should see a row for `kube-prometheus-stack-kubelet`. If it is missing, run:

```bash
helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  -f week-5/prometheus-values.yaml
```

Wait two minutes and re-run Step 8.

**Screenshot required:** Add a screenshot showing the Prometheus query returning data for `container_cpu_cfs_throttled_periods_total` to your Google Doc. Label it "Week 5 -- Week 9 Dependency Verified."

**Step 9.** Go to your port-forwarding terminal then press CTRL + C to stop the process. Stop the port-forward with the command below:

```bash
kill %1
```

---

### Part 3: Grafana Dashboards and the USE Method

> **Background:** The USE method (Utilization, Saturation, Errors) is a structured approach to performance diagnosis. For every resource: check utilization (how busy is it?), saturation (is work queuing?), and errors (are there failures?). This prevents teams from chasing symptoms before diagnosing root cause.

**Step 10.** Port-forward Grafana.

```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80 &
```

**Step 11.** Open Grafana in a browser at `http://localhost:3000`. Log in with username `admin` and the password from your values file.

**Step 12.** Navigate to Dashboards. Find and open the "Kubernetes / Compute Resources / Pod" dashboard. Explore the pre-built panels.

**Step 12a.** Instrument Flask with Prometheus metrics.

Add to `week-2/app/requirements.txt`:
```
prometheus-flask-exporter==0.23.1
```

In `week-2/app/app.py`, add the import and instantiate it right after creating the Flask app:
```python
from prometheus_flask_exporter import PrometheusMetrics
app = Flask(__name__)
metrics = PrometheusMetrics(app)
```

Rebuild the image and roll it out to your k3d cluster:
```bash
docker compose -f week-2/docker-compose.yml build flask
k3d image import week-2-flask:latest -c myapp
kubectl rollout restart deployment/flask
kubectl rollout status deployment/flask
```

> **Why flask_http_request_duration_seconds_count, not flask_http_request_total?** `prometheus-flask-exporter` exports request timing as a Histogram named `flask_http_request_duration_seconds`, labeled by `method`, `path`, and `status`. Its `_count` suffix is the running count of requests for each label combination: functionally a request counter, just under this name rather than a separate `_total` metric.

**Step 12b.** Expose the metrics endpoint to Prometheus.

In `infrastructure/flask.tf`, add a `labels` block and a `name` on the Service's port so Prometheus can select it:
```hcl
resource "kubernetes_service" "flask" {
  metadata {
    name      = "flask"
    namespace = "default"
    labels = {
      app = "flask"
    }
  }

  spec {
    selector = {
      app = "flask"
    }

    port {
      name        = "http"
      port        = 80
      target_port = 5000
    }
  }
}
```
Then run:
```
cd infrastructure
tofu plan
tofu apply
cd ..
```

Create `week-5/flask-servicemonitor.yaml`:
```yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: flask
  namespace: default
  labels:
    app: flask
spec:
  selector:
    matchLabels:
      app: flask
  endpoints:
    - port: http
      path: /metrics
      interval: 15s
```

Then run:
```bash
kubectl apply -f week-5/flask-servicemonitor.yaml
```

**Step 13.** Build a custom USE dashboard for the Flask service. Navigate to Dashboards > New > Add visualization.

Add three panels (Put in the metrics in the `code` window instead of the `Builder` window):

**Panel 1 -- CPU Utilization:**
```
rate(container_cpu_usage_seconds_total{container="flask"}[5m])
```
Title: `Flask CPU Utilization`

**Panel 2 -- CPU Saturation (throttling):**
```
rate(container_cpu_cfs_throttled_periods_total{container="flask"}[5m])
```
Title: `Flask CPU Throttle Rate`

**Panel 3 -- HTTP Error Rate:**
```
sum(rate(flask_http_request_duration_seconds_count{status=~"5.."}[5m])) / sum(rate(flask_http_request_duration_seconds_count[5m]))
```
Title: `HTTP 5xx Error Rate`
> **Panel showing "No data" or `NaN`?** This is expected, not a bug. A freshly-created counter series needs at least two scrapes before `rate()` can compute a slope, and this specific query only produces a value once at least one 5xx response has actually occurred. Until then, there's no series for `status=~"5.."` to divide by, so the panel legitimately shows nothing. You'll see real values once Part 4's load test is running.


Save the dashboard as "Flask USE Dashboard."

**Take a screenshot of the Flask USE Dashboard in Grafana with at least one panel showing data. Add it to your team's Google Doc.**

**Step 14.** Configure a Grafana alert on the HTTP error rate panel. Open the "Flask USE Dashboard," find the HTTP 5xx Error Rate panel, click its `⋮` menu (top right of the panel), and choose New alert rule. This jumps straight into alert creation with the query already filled in with the panel's PromQL.

Name the rule `HTTP 5xx Error Rate High`.

In the query section, find your query that's already prefilled and ensure that it's on `Type:Instant`. If it's on `Range`, change it to `Instant`.

Hover over the `Alert Condition` and change it so the condition reads as `WHEN QUERY IS ABOVE 0.01` (1%). Click `Preview alert rule condition` to confirm it evaluates without error.

Add folder and labels by clicking `+ New Folder`, name it `Flask Alerts`.

Set evaluation behavior by clicking `+ New Evaluation Group` and name it `flask-error-rate`, and set its evaluation interval to 1m.

Scroll down until you reach `Configure notifications`. Set the contact point to `empty`.

Leave everything as default values and scroll down. You should find a button called `Save rule and exit`. Click it.

**Discussion (add to Google Doc):** What would a production team do when an alert fires at 3am on a metric they have never analyzed before? What would they look at first? Your alert fires after one minute above threshold - what are the risks of setting the alert threshold too low? Too high?

---

### Part 4: Generate Load and Observe

**Step 15.** Install k6 inside the team container.

```bash
curl https://github.com/grafana/k6/releases/download/v0.47.0/k6-v0.47.0-linux-amd64.tar.gz -Lo /tmp/k6.tar.gz
tar -xzf /tmp/k6.tar.gz -C /tmp
mv /tmp/k6-v0.47.0-linux-amd64/k6 /usr/local/bin/k6
rm /tmp/k6.tar.gz
```

**Step 16.** Create `week-5/smoke-test.js`.

```javascript
import http from 'k6/http';
import { sleep } from 'k6';

export const options = {
  vus: 5,
  duration: '1m',
};

export default function () {
  http.get('http://localhost:8081/incidents');
  sleep(1);
}
```
> Target port 8081, not 8080. This load test needs to hit the Kubernetes-deployed app so the traffic shows up in the metrics you're building dashboards for.

**Step 17.** Run the smoke test while watching Grafana.

```bash
k6 run week-5/smoke-test.js
```

Watch your Grafana Flask USE Dashboard while k6 runs. You should see activity in the CPU utilization panel.

**Discussion (add to Google Doc):** The USE method asks you to examine Utilization, Saturation, and Errors for each resource. Walk through all three for your Flask container using what you saw in Grafana during the smoke test. Be specific about which metric represents each category.

**Step 18.** Go into your port-forwarding terminal window and stop the port-forward by pressing CTRL + C. Then run the command below:

```bash
kill %1
```

---

### Storage Check

```bash
df -h
docker system df
kubectl top pods -n monitoring
```

Record all three outputs in your Google Doc under "Week 5 Storage Check."

---

### Validation Checks

**QAs:** While you're running through the validation checks, ensure that you are checking them off in the `qa-report-3.md` file in the docs/ directory of your repository and taking screenshots when necessary to put in your team's Google Docs.

#### Validation Check: All Monitoring Pods Running

```bash
kubectl get pods -n monitoring
```

Expected: all pods in `Running` or `Completed` state.

#### Validation Check: kubelet ServiceMonitor Exists

```bash
kubectl get servicemonitor -n monitoring | grep kubelet
```

Expected: at least one row containing `kubelet`.

#### Validation Check: Check Script Passes

```bash
chmod +x ./scripts/check-week5.sh
./scripts/check-week5.sh
```

**Take a screenshot of `./scripts/check-week5.sh` passing. Add it to your team's Google Doc.**

Push any remaining files into your team's repository in preparation for next week's lab.

---

### Deliverables

- `week-5/prometheus-values.yaml` committed (with kubelet scraping enabled)
- `week-5/smoke-test.js` committed
- Grafana "Flask USE Dashboard" screenshot in Google Doc
- Screenshot of `container_cpu_cfs_throttled_periods_total` returning data from Prometheus (labeled "Week 9 Dependency Verified")
- `./scripts/check-week5.sh` runs clean

---

### Sprint Backlog: Preparing for Week 6

Before leaving, the Scrum Master ensures the following tickets are open:

- Write GitHub Actions CI pipeline for Docker build and push
- Write scheduled workflow (cron syntax)
- Configure branch protection with CI as required check
- Trigger a deliberate CI failure and observe merge block
- Update Google Doc with Week 6 reflections and storage check

---

