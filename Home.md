## Week 5: Observability and Monitoring

**Sprint 3 Kickoff**

### Overview

In this lab, you deploy Prometheus using Helm into your k3d cluster, configure Prometheus to scrape container metrics from cAdvisor, and query Prometheus from the command line to surface the USE method (Utilization, Saturation, Errors) for your application stack. After completing this lab, you will have a working observability stack producing real metrics from your application, with Prometheus confirmed to scrape the specific metric (`container_cpu_cfs_throttled_periods_total`) that Week 9 depends on for CPU throttling diagnosis.

> **Cross-week dependency (mandatory):** This lab has a specific metric verification step that must pass before Week 9 can work. Do not skip Validation Check 3.

### Learning Objectives

- Deploy Prometheus using Helm into a Kubernetes namespace
- Verify Prometheus is scraping cAdvisor container metrics
- Query Prometheus from the command line using the USE method for CPU, memory, and network
- Configure a Prometheus alerting rule on error rate
- Interpret metric output to distinguish utilization from saturation

### Prerequisites

- Week 4 complete: k3d cluster running, application deployed
- `helm` and `k6` installed on your team's VM

### Team Port Assignments

Each team's Prometheus needs its own port on the shared VM, just like your Kubernetes port in Week 3. Your Prometheus port is 9090 plus your team number. Use this port everywhere this lab says `<your Prometheus port>`.

| Team Number | Kubernetes Port (Week 3) | Prometheus Port (Week 5) |
| ----------- | ------------------------ | ------------------------ |
| 1           | 8091                     | 9091                     |
| 2           | 8092                     | 9092                     |
| 3           | 8093                     | 9093                     |
| 4           | 8094                     | 9094                     |
| 5           | 8095                     | 9095                     |
| 6           | 8096                     | 9096                     |
| 7           | 8097                     | 9097                     |

### Pulling This Week's Starter Content Into Your Team Repo

This repo (`inet4031-week05`) is instructor-provided starter/reference content for Week 5, not something you clone standalone. Pull only what you need into your team's single repo. The System Admin leads this step.

```bash
git clone https://github.com/INET4031-Labs/inet4031-week05.git temp-week05
rm -rf temp-week05/.git
mkdir -p week-5
mv temp-week05/prometheus-values.yaml temp-week05/pq.sh week-5/
cp -r temp-week05/docs/. docs/
cp temp-week05/scripts/check-week5.sh scripts/
rm -rf temp-week05
```

> **Why remove `temp-week05/.git` before copying anything in?** If you skip that step, you'd end up with a second, independent Git repository nested inside your team's repository. Git would track your team repo but ignore everything inside `temp-week05`, so none of the starter files would actually show up when you check `git status`.

`prometheus-values.yaml` lands in `week-5/` and still has `TODO` review comments for you to work through, it is a starting point, not a finished answer. `pq.sh` is a small helper script you'll use to query Prometheus. `docs/` merges into your repo's root-level `docs/`.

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

### Part 1: Install Helm and Deploy Prometheus

> **Background:** The `prometheus` Helm chart packages Prometheus, along with a helper that reports the state of Kubernetes objects, into a single deployable package. Helm is a package manager for Kubernetes that templates and packages Kubernetes manifests so they can be installed with a single command. The same repository also publishes a much larger chart, `kube-prometheus-stack`, which adds Grafana and pre-built dashboards. It needs far more memory than a VM shared by several teams can spare, so this lab uses the plain `prometheus` chart and queries it from the command line.

**Step 1.** Confirm Helm is available on your team's VM.

```bash
helm version
```

Expected: output beginning with `version.BuildInfo{Version:"v`. If the command is not found, check with the professor or TA before continuing.

**Step 2.** Add the Prometheus community Helm chart repository, and confirm the chart version this lab uses.

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community/prometheus --version 29.35.0
```

Expected: `Update Complete. Happy Helming!`, then one search result at chart version `29.35.0`. The lab pins that version so every team installs exactly the same thing.

**Step 3.** Create a namespace for the monitoring stack.

```bash
kubectl create namespace monitoring
```

**Step 4.** Look at the file in `week-5/prometheus-values.yaml`. This configuration keeps cAdvisor scraping on, which is what makes Week 9's CPU throttling diagnosis work, and turns off the parts this lab doesn't need so Prometheus fits on a shared VM.

```yaml
alertmanager:
  enabled: false
prometheus-pushgateway:
  enabled: false
prometheus-node-exporter:
  enabled: false

server:
  retention: 2d
  persistentVolume:
    enabled: false
  resources:
    requests:
      cpu: 50m
      memory: 128Mi
    limits:
      memory: 512Mi

scrapeConfigs:
  kubernetes-api-servers:
    enabled: false
  kubernetes-nodes:
    enabled: false
```

**Step 5.** Deploy Prometheus.

```bash
helm install prometheus prometheus-community/prometheus \
  --version 29.35.0 \
  --namespace monitoring \
  -f week-5/prometheus-values.yaml
```

This takes one to two minutes.

**Step 6.** Watch the pods come up.

```bash
kubectl get pods -n monitoring --watch
```

Wait until all pods show `Running`. The Prometheus server pod shows `2/2` (the server plus a small helper that reloads its configuration), and `kube-state-metrics` shows `1/1`. Press `Ctrl+C` when stable.

**Take a screenshot of all monitoring pods in the `Running` state. Add it to your team's Google Doc.**

**Discussion (add to Google Doc):** Prometheus was deployed with Helm. What is the difference between `helm install` and `kubectl apply -f`? Why would a team choose Helm for this use case? This lab turned off node-exporter and kept cAdvisor. What does node-exporter provide that cAdvisor does not, and vice versa? Why is it reasonable to leave node-exporter off when several teams' clusters share one VM?

---

### Part 2: Verify cAdvisor/kubelet Metrics Are Available

> **This step is mandatory.** Week 9's CPU throttling diagnosis queries `rate(container_cpu_cfs_throttled_periods_total[5m])`. If Prometheus is not scraping cAdvisor metrics, this query returns no data and Week 9 fails. Complete this verification before moving on.

**Step 6a.** Give the Flask container a CPU limit. cAdvisor only reports `container_cpu_cfs_throttled_periods_total` for containers that have a CPU limit, because a container can only be throttled when it has a limit to hit. Open `manifests/flask-deployment.yaml` and add a `resources` block to the Flask container, right below the `ports` block. The `r` in `resources:` lines up directly under the `p` in `ports:`:

```yaml
          ports:
            - containerPort: 5000
              protocol: TCP
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
```

Check the indentation with a dry run first. It should print `deployment.apps/flask configured (dry run)`. Then apply it and wait for the new pod:

```bash
kubectl apply -f manifests/flask-deployment.yaml --dry-run=client
kubectl apply -f manifests/flask-deployment.yaml
kubectl rollout status deployment/flask
```

**Step 7.** Port-forward Prometheus to your team's Prometheus port. Before you do this, open a new terminal window and ensure that it is SSH'd into your lab environment. Then run the command below, replacing `<your Prometheus port>` with the number itself, without the `< >` (for example, `9093:80` for Team 3):

```bash
kubectl port-forward -n monitoring service/prometheus-server <your Prometheus port>:80 &
```

**Step 8.** Query Prometheus for the throttling metric. Switch from the secondary terminal window to your main one, point `pq.sh` at your team's Prometheus port, and run the following commands below from your repo root. Replace `<your Prometheus port>` with the number itself, without the `< >` (for example, `export PROM_URL=http://localhost:9093` for Team 3):

```bash
cd ~/inet4031-team-[number]
export PROM_URL=http://localhost:<your Prometheus port>
chmod +x week-5/pq.sh
curl -s "$PROM_URL/api/v1/query?query=container_cpu_cfs_throttled_periods_total" \
  | python3 -c "import json,sys; d=json.load(sys.stdin); r=d['data']['result']; print(f'PASS -- {len(r)} series found') if r else print('FAIL -- no data returned')"
```

Expected: `PASS -- N series found` where N is greater than zero.

If you see `FAIL`: Prometheus is not scraping cAdvisor yet. Prometheus scrapes once a minute, so first wait a minute and re-run Step 8. If it still fails, check which jobs Prometheus is scraping:

```bash
./week-5/pq.sh 'up'
```

You should see a `job=kubernetes-nodes-cadvisor` line for each of your cluster's nodes. If it is missing, run:

```bash
helm upgrade prometheus prometheus-community/prometheus \
  --version 29.35.0 \
  --namespace monitoring \
  -f week-5/prometheus-values.yaml
```

Wait two minutes and re-run Step 8.

**Screenshot required:** Add a screenshot showing the Prometheus query returning data for `container_cpu_cfs_throttled_periods_total` to your Google Doc. Label it "Week 5 -- Week 9 Dependency Verified."

**Step 9.** Leave this port-forward running. You'll use it for the rest of the lab, and you'll stop it in Step 18.

---

### Part 3: Querying Prometheus and the USE Method

> **Background:** The USE method (Utilization, Saturation, Errors) is a structured approach to performance diagnosis. For every resource: check utilization (how busy is it?), saturation (is work queuing?), and errors (are there failures?). This prevents teams from chasing symptoms before diagnosing root cause.

**Step 10.** Ask Prometheus which targets it is scraping.

```bash
./week-5/pq.sh 'up'
```

`up` is a metric Prometheus creates for every target it scrapes: `1` means the last scrape worked, `0` means it could not reach the target.

**Step 11.** Read the output. You should see a `prometheus` job, a `kubernetes-nodes-cadvisor` job, and `kubernetes-service-endpoints` lines for things like `kube-state-metrics`. If you see `(no results)`, wait a minute and run it again.

**Step 12.** Explore what cAdvisor reports. This shows how much memory each pod in your app is using, in megabytes:

```bash
./week-5/pq.sh 'sum by (pod) (container_memory_working_set_bytes{namespace="default", container!=""}) / 1024 / 1024'
```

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
k3d image import week-2-flask:latest -c <your-cluster-name>
kubectl rollout restart deployment/flask
kubectl rollout status deployment/flask
```

> **Why flask_http_request_duration_seconds_count, not flask_http_request_total?** `prometheus-flask-exporter` exports request timing as a Histogram named `flask_http_request_duration_seconds`, labeled by `method`, `path`, and `status`. Its `_count` suffix is the running count of requests for each label combination: functionally a request counter, just under this name rather than a separate `_total` metric.

**Step 12b.** Expose the metrics endpoint to Prometheus.

Open `manifests/flask-service.yaml` and add three scrape annotations to the `annotations:` block under `metadata:`, below the two `kompose` lines:
```yaml
metadata:
  annotations:
    kompose.cmd: kompose convert -f ../week-2/docker-compose.yml
    kompose.version: 1.38.0 (a8f5d1cbd)
    prometheus.io/scrape: "true"
    prometheus.io/port: "5000"
    prometheus.io/path: /metrics
```
Then run:
```bash
kubectl apply -f manifests/flask-service.yaml
```

> **How does Prometheus find Flask?** The chart's `kubernetes-service-endpoints` job scrapes every Service that has the `prometheus.io/scrape: "true"` annotation, using the port and path in the other two annotations. No extra Kubernetes objects are needed.

Wait a minute, then confirm Prometheus is scraping Flask:
```bash
./week-5/pq.sh 'up{job="kubernetes-service-endpoints"}'
```

You should see a line containing `service=flask` ending in `-> 1`.

**Step 13.** Run the three USE queries for the Flask service.

**Query 1 -- CPU Utilization:**
```bash
./week-5/pq.sh 'rate(container_cpu_usage_seconds_total{container="flask"}[5m])'
```

**Query 2 -- CPU Saturation (throttling):**
```bash
./week-5/pq.sh 'rate(container_cpu_cfs_throttled_periods_total{container="flask"}[5m])'
```
> A result ending in `-> 0` is normal. It means Flask hasn't hit its CPU limit, so it isn't being throttled. `(no results)` is different: that means the metric is missing, so go back to Step 6a.

**Query 3 -- HTTP Error Rate:**
```bash
./week-5/pq.sh 'sum(rate(flask_http_request_duration_seconds_count{status=~"5.."}[5m])) / sum(rate(flask_http_request_duration_seconds_count[5m]))'
```
> **Query showing `(no results)` or `NaN`?** This is expected, not a bug. A freshly-created counter series needs at least two scrapes before `rate()` can compute a slope, and this specific query only produces a value once at least one 5xx response has actually occurred. Until then, there's no series for `status=~"5.."` to divide by, so the query legitimately returns nothing. You'll see real values once Part 4's load test is running.

**Take a screenshot of the output of the three Flask USE queries, with at least one query showing data. Add it to your team's Google Doc.**

**Step 14.** Configure a Prometheus alerting rule on the HTTP error rate. Open `week-5/prometheus-values.yaml` and add the following to the bottom of the file:

```yaml
serverFiles:
  alerting_rules.yml:
    groups:
      - name: flask-error-rate
        interval: 1m
        rules:
          - alert: HTTP5xxErrorRateHigh
            expr: sum(rate(flask_http_request_duration_seconds_count{status=~"5.."}[5m])) / sum(rate(flask_http_request_duration_seconds_count[5m])) > 0.01
            for: 1m
            labels:
              severity: warning
            annotations:
              summary: "Flask is returning more than 1% 5xx responses"
```

This fires when more than 1% of requests return a 5xx error for at least one minute. Apply it:

```bash
helm upgrade prometheus prometheus-community/prometheus \
  --version 29.35.0 \
  --namespace monitoring \
  -f week-5/prometheus-values.yaml
```

Wait a minute, then confirm Prometheus loaded the rule:

```bash
curl -s "$PROM_URL/api/v1/rules" \
  | python3 -c "import json,sys; [print(r['name'], '->', r['state']) for g in json.load(sys.stdin)['data']['groups'] for r in g['rules']]"
```

Expected: `HTTP5xxErrorRateHigh -> inactive`. `inactive` means the rule is loaded and the error rate is below 1%. It would change to `pending`, then `firing`, if the error rate stayed above 1% for a minute. Alertmanager is turned off in this lab, so a firing alert shows up in Prometheus but doesn't send a notification.

**Discussion (add to Google Doc):** What would a production team do when an alert fires at 3am on a metric they have never analyzed before? What would they look at first? Your alert fires after one minute above threshold - what are the risks of setting the alert threshold too low? Too high?

---

### Part 4: Generate Load and Observe

**Step 15.** Confirm k6 is available on your team's VM.

```bash
k6 version
```

If the command is not found, check with the professor or TA before continuing.

**Step 16.** Create `week-5/smoke-test.js`. Replace `<your Kubernetes port>` with your team's Kubernetes port from the Team Port Assignments table.

```javascript
import http from 'k6/http';
import { sleep } from 'k6';

export const options = {
  vus: 5,
  duration: '1m',
};

export default function () {
  http.get('http://localhost:<your Kubernetes port>/incidents');
  sleep(1);
}
```
> Target your Kubernetes port, not your Docker Compose port. This load test needs to hit the Kubernetes-deployed app so the traffic shows up in the metrics you're querying.

**Step 17.** Run the smoke test while querying Prometheus. Run k6 in your port-forwarding terminal window:

```bash
k6 run week-5/smoke-test.js
```

While k6 runs, switch to your main terminal and re-run Query 1 and Query 2 from Step 13 every 15 to 20 seconds. You should see the CPU utilization value rise compared to before the test.

**Discussion (add to Google Doc):** The USE method asks you to examine Utilization, Saturation, and Errors for each resource. Walk through all three for your Flask container using what you saw in your query output during the smoke test. Be specific about which metric represents each category.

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

Expected: all pods in `Running` state.

#### Validation Check: cAdvisor Scrape Job and Alert Rule Configured

```bash
kubectl get configmap prometheus-server -n monitoring -o yaml | grep -E "kubernetes-nodes-cadvisor|HTTP5xxErrorRateHigh"
```

Expected: at least one row containing `kubernetes-nodes-cadvisor` and one containing `HTTP5xxErrorRateHigh`.

#### Validation Check: Check Script Passes

```bash
chmod +x ./scripts/check-week5.sh
./scripts/check-week5.sh
```

**Take a screenshot of `./scripts/check-week5.sh` passing. Add it to your team's Google Doc.**

Push any remaining files into your team's repository in preparation for next week's lab.

---

### Deliverables

- `week-5/prometheus-values.yaml` committed (with cAdvisor scraping enabled and the `HTTP5xxErrorRateHigh` alert rule)
- `week-5/smoke-test.js` committed
- Screenshot of the three Flask USE queries' output in Google Doc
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