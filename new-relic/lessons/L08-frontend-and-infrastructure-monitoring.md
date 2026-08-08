# Frontend (RUM) and Infrastructure Monitoring
> **The full-stack story**: Connect a real user's slow page load all the way down to the saturated host behind it.

**Tier:** Advanced  ·  **Lesson handle:** Instrument the browser side of one app and one host/cluster it runs on, then produce a full-stack narrative: a real-user Core Web Vitals problem traced down through the backend service to the infrastructure resource behind it.

---

## Intuition

Imagine you are a doctor and a patient walks in complaining of chest pain. You could measure only their heart rate and call it done — that is backend-only APM. But a good doctor also listens to the patient describe *what they felt* (the user experience), takes an X-ray of the chest cavity (the host), and looks at what medications they are on (cloud dependencies). The diagnosis only makes sense with all three layers.

New Relic's frontend (Browser/RUM) monitoring, infrastructure agent, and Kubernetes integration are the three instruments that complete this picture. Each layer is an entity in NRDB — a `Browser Application`, a `Host`, a `Kubernetes Node`, a `Container`. Because they are all entities in the same store, New Relic can stitch them together: a slow LCP on a real user session points to a backend trace (from L05) which points to a host with a saturated CPU (from this lesson).

The payoff is not three dashboards — it is one coherent story you can walk through without switching tools or grepping log files in a separate terminal.

---

## What's Actually Happening

### The Browser Agent

The browser agent is a JavaScript snippet (roughly 10–15 KB gzipped, depending on which features you enable) that you inject into every HTML page. Once loaded, it hooks into the browser's Performance Observer API, the Fetch/XHR lifecycle, and the Error event to collect telemetry in the visitor's tab. That telemetry is batched and sent to New Relic's collector endpoints at regular intervals (first harvest roughly 10 seconds after the page load event, then approximately every 30 seconds for ongoing data).

There are three installation paths:

1. **APM auto-injection**: If you already have a New Relic APM agent on the server that renders your HTML (Java, .NET, Ruby, Python, Node, PHP, Go), you can flip a switch in the agent config and the agent injects the browser snippet automatically into every response. The injected snippet is pre-configured with your application's license key and app ID. This is the lowest-friction path and keeps the snippet version current without any deploy.

2. **Copy/paste snippet**: You generate a snippet from the New Relic UI (one per browser app entity), paste it as high in `<head>` as possible (after any meta charset or X-UA-Compatible tags, before everything else), and deploy it yourself. This works for any stack, including static sites and CDN-served SPAs.

3. **NPM package**: `@newrelic/browser-agent` lets you import and initialize the agent programmatically. Useful when you need the agent to be part of your JS bundle or want to tree-shake features. Configuration values (the `init`, `info`, and `loader_config` objects) are copied from the UI the same way as the snippet.

The agent has two tiers of capability controlled by the **agent type** you select during setup: Lite (page load timing only, minimal data), Pro (JS errors, AJAX timings, session traces), and Pro + Session Replay (everything in Pro plus recorded user sessions). You choose the tier in the UI; there is no code change required to switch.

### What the Browser Agent Collects

All collected data lands in NRDB as typed events. The ones you will query most often:

| Event type | What it represents |
|---|---|
| `PageView` | One page load — URL, timing breakdown, geo, user-agent |
| `PageViewTiming` | Core Web Vitals and timing marks as they arrive (streamed as observations come in) |
| `BrowserInteraction` | A user interaction (click, route change in a SPA) with its full timing |
| `AjaxRequest` | A single XHR or Fetch call — URL, status code, response time, call count |
| `JavaScriptError` | An uncaught JS error — message, stack, page, session |
| `PageAction` | A custom event you fire with `newrelic.addPageAction(name, attributes)` |

`PageViewTiming` is where Core Web Vitals live. The three metrics you care about for Google's ranking signals are:

- **LCP (Largest Contentful Paint)**: How long until the largest image or text block in the viewport is rendered. Target: under 2.5 s at the 75th percentile.
- **INP (Interaction to Next Paint)**: Responsiveness — the time from user input (click, tap, keypress) until the next paint. Replaced FID as of March 2024. Target: under 200 ms at the 75th percentile.
- **CLS (Cumulative Layout Shift)**: Visual stability — the sum of unexpected layout shift scores. Target: under 0.1 at the 75th percentile.

New Relic measures these against the 75th percentile of your users, matching Google's methodology. The Browser Summary page shows a "Core Web Vitals" section with pass/needs improvement/poor ratings using those thresholds.

A single `PageViewTiming` observation for one page load looks like this:

```json
{
  "eventType": "PageViewTiming",
  "appName": "storefront-web",
  "pageUrl": "https://shop.example.com/checkout",
  "timingName": "largestContentfulPaint",
  "largestContentfulPaint": 4812,
  "interactionToNextPaint": 340,
  "cumulativeLayoutShift": 0.14,
  "deviceType": "mobile",
  "session": "5e8f...c1a2"
}
```

*Each Core Web Vital arrives as its own timing observation on the same page-load row — no separate table per metric.*

**Session Traces** (Pro tier and above) record a timeline of every network request, JS event, and error over a single page visit — like a flight data recorder for a tab. They are sampled (not every session is recorded) and capped per time window; check current docs for exact sampling limits.

**Session Replay** (Pro + Session Replay tier) captures a DOM mutation stream that can be replayed like a video. It is privacy-aware by default: text content in input fields is masked, images can be excluded, and you can configure which elements to block. It is also sampled — typically a small percentage of sessions by default, with a configurable higher percentage for sessions that contain errors. As of mid-2025, a single "Access browser local storage" toggle in settings controls whether session traces and session replay data are collected at all; disabling it turns both off centrally.

### The Infrastructure Agent

The New Relic infrastructure agent is a lightweight daemon that runs on the host — a VM, a bare-metal server, or a container. It reports to NRDB as `SystemSample`, `ProcessSample`, `StorageSample`, and `NetworkSample` events, plus the entity record that represents the host itself.

Golden signals for a host entity:

- **CPU %** (`cpuPercent` in `SystemSample`)
- **Memory used %** (`memoryUsedPercent`)
- **Disk I/O wait** (via `StorageSample`)
- **Network throughput** (via `NetworkSample`)
- **Process count and top consumers** (via `ProcessSample`)

The agent also picks up **on-host integrations**: if it detects MySQL, Redis, Nginx, Apache, Cassandra, or dozens of other services running locally, it can scrape their metrics automatically using bundled integration plugins. Each integration adds its own event types (e.g., `MysqlSample`).

The infrastructure agent's **APM connection** is the critical stitch point. When both an APM agent and an infrastructure agent run on the same host, New Relic correlates them by hostname. The APM summary page gains an "Infrastructure" panel showing host golden signals. The host entity's UI gains an "Applications" tab listing the APM services running on it. This is the mid-stack join.

### Kubernetes Monitoring

Kubernetes introduces a layer of abstraction above the host: pods, deployments, namespaces, nodes. New Relic's Kubernetes integration — deployed via the `nri-bundle` Helm chart — instruments the cluster at multiple levels:

- **Control plane metrics**: API server, scheduler, controller manager, etcd
- **Node-level metrics**: CPU/memory/disk per node (from kubelet and kube-state-metrics)
- **Pod and container metrics**: Resource requests vs. limits, restarts, status
- **Workload health**: Deployment replica counts, DaemonSet coverage

The `nri-bundle` chart is an umbrella that pulls in `newrelic-infrastructure`, `nri-kube-events`, `newrelic-logging` (Fluent Bit), and optionally `newrelic-pixie` (eBPF-based auto-instrumentation using Pixie). You enable or disable each component via values flags.

New Relic also supports a fully **OTel-native Kubernetes path**: deploy the OpenTelemetry Collector as a DaemonSet with the `hostmetrics`, `kubeletstats`, `k8scluster`, and `k8sevents` receivers, and send via OTLP to New Relic's endpoint. Telemetry from OTel-instrumented pods is then automatically correlated with the cluster data because they share Kubernetes attribute metadata (`k8s.cluster.name`, `k8s.namespace.name`, `k8s.pod.name`). Check current docs for the OTel K8s metrics mapping, as attribute names between the two paths differ slightly.

### Cloud Integrations

AWS, Azure, and GCP integrations are polling-based: New Relic calls the cloud provider's metrics APIs (CloudWatch, Azure Monitor, Cloud Monitoring) on your behalf and ingests the results as dimensional metrics. You authorize via IAM role (AWS), service principal (Azure), or service account (GCP). These integrations cover services you cannot put an agent on — S3, RDS, Lambda, ECS Fargate, Azure Functions, Cloud Run — and surface them as entities in the entity explorer alongside your instrumented services.

### Entity Stitching: The Full-Stack View

The reason all of this is more than three separate dashboards is the entity model. A `Browser Application` entity has a **Related Entities** panel that links to the `APM Service` entities that respond to its AJAX calls (detected via distributed tracing headers). Each APM service entity links to the `Host` or `Container` it runs on. The Kubernetes cluster entity tree shows the namespace → deployment → pod → container hierarchy.

Maps (formerly Service Map) renders these relationships as a graph. Select a browser app node; the map fans out to the APM services it calls; expand an APM node and the infrastructure nodes appear below it. Selecting any node shows its golden signals in a side panel. This graph is the UI form of the question "what does this user-facing thing depend on?"

Distributed tracing (L05) adds the temporal layer: a specific slow request in a session trace contains a trace ID, which you can follow into the waterfall view to see exactly which downstream service or database call was slow. The full chain is: **session trace (browser) → distributed trace → span attributes → host entity**.

---

## The Workflow (copy this)

Work through these steps in order. Steps 1–3 are browser setup; steps 4–6 are infrastructure; step 7 is stitching the full-stack narrative.

### Step 1 — Create a Browser Application entity

1. In New Relic, go to **Add Data → Browser monitoring**.
2. Choose your deployment method:
   - **APM agent** (if your backend already has an APM agent): select the agent, enable auto-injection, redeploy.
   - **Copy/paste**: name your app, click through to the generated snippet.
3. If using copy/paste or NPM, choose your agent type. Start with **Pro** unless you specifically need Session Replay.
4. Note your app ID and license key in the generated config — you will need these for the NPM path.

### Step 2 — Inject the agent

**Copy/paste:**
```html
<!-- Paste immediately after <head> tag, before any other scripts -->
<script type="text/javascript">
  ;window.NREUM||(NREUM={});NREUM.init={ /* ... your init config ... */ };
  /* ... rest of generated snippet ... */
</script>
```

**NPM (React example):**
```js
import { BrowserAgent } from '@newrelic/browser-agent/loaders/browser-agent';

const options = {
  init: { /* copy from UI */ },
  info: { /* copy from UI */ },
  loader_config: { /* copy from UI */ }
};

const agent = new BrowserAgent(options);
```

Deploy, then load a page in your browser. After about 30–60 seconds, the Browser Application entity should appear in the entity explorer.

### Step 3 — Validate browser data and Core Web Vitals

1. Navigate to your **Browser Application** entity.
2. Check the **Summary** page: you should see page load time, throughput, JS errors rate, and the Core Web Vitals panel (LCP, INP, CLS with pass/needs-improvement/poor ratings).
3. Go to **Page views** to see per-URL breakdown — which pages are slowest.
4. Go to **JS errors** to see the error fingerprinting view grouped by error message and stack frame.
5. Run a validation NRQL query in the query builder:

```sql
SELECT count(*), average(largestContentfulPaint), 
       percentile(largestContentfulPaint, 75),
       average(cumulativeLayoutShift),
       average(interactionToNextPaint)
FROM PageViewTiming
WHERE appName = 'your-app-name'
FACET pageUrl
SINCE 1 hour ago
```

If rows come back, the agent is working.

### Step 4 — Install the infrastructure agent on a host

**Linux (one-liner installer):**
```bash
curl -Ls https://download.newrelic.com/install/newrelic-cli/scripts/install.sh \
  | bash && sudo NEW_RELIC_API_KEY='YOUR_API_KEY' \
             NEW_RELIC_ACCOUNT_ID='YOUR_ACCOUNT_ID' \
             /usr/local/bin/newrelic install -n infrastructure-agent-installer
```

**Windows:** download the MSI from the New Relic UI guided install or use the newrelic-cli.

**Docker/container (sidecar pattern):** mount the host's proc/sys filesystems into the agent container:
```yaml
# docker run excerpt
-v /:/host:ro
-v /var/run/docker.sock:/var/run/docker.sock
--privileged
```

After installation, the host entity appears under **Infrastructure → Hosts** within a few minutes.

### Step 5 — Validate host data and the APM link

1. Go to **Infrastructure → Hosts**. Find your host by name.
2. Confirm golden signals are populating: CPU %, Memory %, Disk I/O, Network.
3. Click the **Applications** tab on the host entity. If the APM agent is on the same host, your service(s) should appear here.
4. Go to your **APM Service** entity and scroll to the **Infrastructure** panel on the summary page — host CPU and memory charts appear inline.

Spot-check with NRQL:
```sql
SELECT average(cpuPercent), average(memoryUsedPercent), 
       average(diskReadUtilization)
FROM SystemSample
WHERE hostname = 'your-hostname'
TIMESERIES 5 minutes
SINCE 1 hour ago
```

### Step 6 (Kubernetes clusters only) — Install the Kubernetes integration

Add the New Relic Helm repo and install nri-bundle:
```bash
helm repo add newrelic https://helm-releases.newrelic.com
helm repo update

helm upgrade --install newrelic-bundle newrelic/nri-bundle \
  --namespace newrelic --create-namespace \
  --set global.licenseKey=YOUR_LICENSE_KEY \
  --set global.cluster=your-cluster-name \
  --set newrelic-infrastructure.privileged=true \
  --set global.lowDataMode=true \
  --set kube-state-metrics.enabled=true \
  --set newrelic-logging.enabled=true
```

`lowDataMode=true` reduces cardinality and data volume by dropping some high-frequency samples — a good default. Turn it off only if you need fine-grained process-level data.

Validate:
```sql
SELECT latest(cpuUsedCores), latest(memoryWorkingSetBytes)
FROM K8sContainerSample
WHERE clusterName = 'your-cluster-name'
FACET namespaceName, podName, containerName
SINCE 10 minutes ago
LIMIT 20
```

Navigate to **Infrastructure → Kubernetes** for the cluster explorer UI: namespace → workload → pod → container drill-down with live health indicators.

### Step 7 — Build the full-stack narrative

This is the payoff step. Pick a real LCP problem or find one by sorting the Page Views page by "Slowest average load time" or "Greatest page load time 75th percentile."

**Trace path:**

1. **Browser Summary → Core Web Vitals**: identify which page URL has the worst LCP (above 2.5 s at p75).
2. **Page Views → [URL]**: filter to that page, click into a specific slow session from the session list.
3. **Session Trace**: find the timeline event where LCP fires and look at what network requests were in-flight at that moment. Note any slow AJAX calls (red bars in the trace).
4. If a slow AJAX call is visible, click it — it shows the backend URL. Open that URL's APM service entity.
5. **APM → Distributed Tracing**: filter traces for that endpoint around the same timestamp. Find a trace that matches the duration you saw in the session trace. Open the waterfall.
6. The waterfall shows which span is the bottleneck (database query? downstream service call? serialization?).
7. Click the **host** entity linked from the APM service. Check whether CPU or memory was elevated at the time of the request. If the host was at high CPU during that window, you have found the infrastructure root cause.
8. Compose the narrative in a note or incident ticket:

> "At 14:22 UTC, a real user on the /checkout page experienced LCP of 4.8 s (p75 threshold: 2.5 s). The session trace shows a 3.1 s AJAX call to /api/cart/summary. Distributed trace `abc123` for that endpoint at 14:22 shows an N+1 SQL query consuming 2.9 s of the span. The host `web-prod-03` was at 94% CPU during this window, likely amplifying query latency. Fix candidates: optimize the SQL query; add an index; or scale out the service to reduce CPU contention."

---

## Produce the Artifact

Below is a skeleton dashboard definition (expressed as a set of NRQL queries with widget descriptions) for a "Full Stack Health" page. Create this as a new dashboard in New Relic by pasting each query into the query builder and adding it to a new dashboard, or use the NerdGraph dashboard API.

**Row 1 — Frontend (top of the funnel)**

```sql
-- Widget 1: Core Web Vitals summary (billboard)
SELECT percentile(largestContentfulPaint, 75) AS 'LCP p75 (s)',
       percentile(interactionToNextPaint, 75) AS 'INP p75 (ms)',
       percentile(cumulativeLayoutShift, 75) AS 'CLS p75'
FROM PageViewTiming
WHERE appName = '{{browser_app}}'
SINCE 1 hour ago

-- Widget 2: Page load time by URL (bar chart)
SELECT average(duration) AS 'Avg load time (s)'
FROM PageView
WHERE appName = '{{browser_app}}'
FACET pageUrl
SINCE 1 hour ago
LIMIT 10

-- Widget 3: JS error rate over time (line chart)
SELECT rate(count(*), 1 minute) AS 'JS errors/min'
FROM JavaScriptError
WHERE appName = '{{browser_app}}'
TIMESERIES 5 minutes
SINCE 1 hour ago
```

**Row 2 — Backend (the service layer)**

```sql
-- Widget 4: APM response time (line chart)
SELECT average(duration) AS 'Response time (s)'
FROM Transaction
WHERE appName = '{{apm_service}}'
TIMESERIES 5 minutes
SINCE 1 hour ago

-- Widget 5: Error rate (line chart)
SELECT percentage(count(*), WHERE error IS true) AS 'Error %'
FROM Transaction
WHERE appName = '{{apm_service}}'
TIMESERIES 5 minutes
SINCE 1 hour ago

-- Widget 6: Throughput (line chart)
SELECT rate(count(*), 1 minute) AS 'rpm'
FROM Transaction
WHERE appName = '{{apm_service}}'
TIMESERIES 5 minutes
SINCE 1 hour ago
```

**Row 3 — Infrastructure (the bottom of the stack)**

```sql
-- Widget 7: Host CPU % (line chart)
SELECT average(cpuPercent) AS 'CPU %'
FROM SystemSample
WHERE hostname IN ({{host_list}})
FACET hostname
TIMESERIES 5 minutes
SINCE 1 hour ago

-- Widget 8: Memory used % (line chart)
SELECT average(memoryUsedPercent) AS 'Memory %'
FROM SystemSample
WHERE hostname IN ({{host_list}})
FACET hostname
TIMESERIES 5 minutes
SINCE 1 hour ago

-- Widget 9: Kubernetes pod restarts (table)
SELECT sum(restartCount) AS 'Restarts'
FROM K8sContainerSample
WHERE clusterName = '{{k8s_cluster}}'
FACET namespaceName, podName
SINCE 1 hour ago
ORDER BY sum(restartCount) DESC
LIMIT 20
```

Add template variables (`{{browser_app}}`, `{{apm_service}}`, `{{host_list}}`, `{{k8s_cluster}}`) using the dashboard's variable editor so the same dashboard works across environments.

---

## Pitfalls

**Pitfall 1 — Injecting the snippet at the bottom of `<body>`**

The browser agent must load as early as possible to capture the full page lifecycle, including early resource fetches that determine LCP. Placing it at the end of `<body>` means early network calls and the LCP candidate are already resolved before the agent is active — your Core Web Vitals data will be incomplete or show artificially good LCP.

*Fix:* Place the snippet as the first thing in `<head>`, after only the mandatory meta charset and X-UA-Compatible tags.

**Pitfall 2 — Installing both APM auto-injection and a manual snippet on the same page**

If you enable APM auto-injection and also paste the copy/paste snippet into your template, the browser agent loads twice. This causes duplicate telemetry: doubled page views, doubled JS errors, inflated counts in every NRQL query.

*Fix:* Choose one injection method. If you use APM auto-injection, remove any manual snippet. If you use copy/paste or NPM, disable auto-injection in the APM agent config.

**Pitfall 3 — Session Replay masking misconfiguration**

Session replay captures the DOM. If you disable masking for text inputs, you risk recording PII (passwords, credit card numbers, search terms containing names). The default masking is conservative — all text input content is masked — but teams often disable masking to "see more" and inadvertently expose user data.

*Fix:* Leave the default masking enabled. Use the `block_selector` config option to explicitly exclude sensitive elements by CSS selector. Test with a privacy-conscious eye before enabling replay on production.

**Pitfall 4 — Hostname mismatch breaking the APM/Infrastructure link**

The infrastructure agent identifies a host by its hostname. The APM agent reports the same hostname. If these disagree (e.g., the APM agent is configured with a custom `app_name` and a different hostname override, or the host reports a FQDN while the APM agent reports a short name), the two entities do not link.

*Fix:* Confirm that `hostname -f` on the host and the `host` attribute on APM `Transaction` events match. You can check with:
```sql
SELECT uniques(host) FROM Transaction WHERE appName = 'your-service' SINCE 1 hour ago
SELECT uniques(hostname) FROM SystemSample SINCE 1 hour ago
```
They should overlap.

**Pitfall 5 — Kubernetes `lowDataMode` hiding the data you need**

`lowDataMode=true` reduces data volume but drops some sample types and raises the collection interval. If you later need fine-grained process-level data (e.g., which container process is consuming CPU) or sub-minute resolution for an incident, the data is not there.

*Fix:* Use `lowDataMode=true` as a starting point but document what it drops. For production clusters running latency-sensitive services, consider turning it off and instead using NRQL aggregation and data retention settings (at the account level) to control cost rather than agent-side sampling.

**Pitfall 6 — Confusing Session Traces with Session Replay**

These are different features. Session traces are a structured timeline of network requests, JS events, and errors — text-based, relatively lightweight, sampled. Session replay is a DOM recording that plays back like a video — heavier, more privacy-sensitive, separately sampled. Both are Pro-tier-or-above features, but they have separate sampling controls and different use cases.

*Fix:* Use session traces first for diagnosing timing and network issues (they are always on for Pro and are lighter). Add session replay only when you need to see *what the user saw visually* — interaction bugs, confusing UI flows, rage clicks.

**Pitfall 7 — Cloud integrations with polling gaps**

Cloud integrations poll the provider's metrics API (CloudWatch, Azure Monitor, etc.) on a schedule — typically every 5 minutes, though some metrics are only available at coarser granularity. If you build an alert on a cloud metric expecting 1-minute resolution, the alert may not fire promptly because the data simply is not there yet.

*Fix:* Check the polling interval documented for each cloud integration before building time-sensitive alerts on cloud metrics. For latency-critical detection, instrument the application layer (APM, infrastructure agent) rather than relying solely on cloud provider metrics.

---

## Terms Used

**RUM (Real User Monitoring)**: Collecting telemetry from actual user browsers as they interact with your app — as opposed to synthetic monitoring (scripted bots). New Relic Browser is New Relic's RUM product.

**Core Web Vitals**: A set of three user-experience metrics defined by Google: Largest Contentful Paint (loading), Interaction to Next Paint (responsiveness), and Cumulative Layout Shift (visual stability). Google uses them as ranking signals. New Relic measures them at the 75th percentile of real users.

**LCP (Largest Contentful Paint)**: Time from page navigation start until the largest image or text block in the viewport is rendered. Target: under 2.5 s at p75.

**INP (Interaction to Next Paint)**: Time from user input (click, tap, key press) to the next visual update from the browser. Replaced FID as the Core Web Vital for responsiveness in 2024. Target: under 200 ms at p75.

**CLS (Cumulative Layout Shift)**: A score measuring how much page content unexpectedly moves while loading (e.g., a late-loading ad pushing a button the user was about to click). Target: under 0.1 at p75.

**Session Trace**: A structured, text-based timeline of all network requests, JS events, interactions, and errors in a single browser tab session. Sampled. Available in the Pro agent tier.

**Session Replay**: A DOM mutation recording that can be played back visually. Captures what the user saw and did. Privacy-masked by default. Available in the Pro + Session Replay tier.

**PageViewTiming**: The NRDB event type that carries Core Web Vitals and other timing marks emitted by the browser's Performance Observer API.

**JavaScriptError**: The NRDB event type created when an uncaught JS error occurs in a user's browser.

**Infrastructure Agent**: A lightweight host daemon that reports CPU, memory, disk, network, and process metrics from a physical or virtual host as NRDB events (`SystemSample`, `ProcessSample`, `StorageSample`, `NetworkSample`).

**SystemSample**: The primary event type from the infrastructure agent. Contains host-level CPU, memory, and network metrics.

**nri-bundle**: The umbrella Helm chart that installs New Relic's Kubernetes integration components: the infrastructure daemonset, kube-state-metrics, log forwarding (Fluent Bit), and optionally Pixie.

**Pixie**: An open-source, eBPF-based Kubernetes observability tool that New Relic integrates with via the nri-bundle. It automatically captures pod-level telemetry without requiring per-service instrumentation.

**On-host Integration**: A plugin bundled with the infrastructure agent that scrapes metrics from co-located services (MySQL, Redis, Nginx, etc.) and reports them as typed NRDB events.

**Cloud Integration**: A polling-based integration where New Relic calls a cloud provider's metrics API (CloudWatch, Azure Monitor, GCP Cloud Monitoring) on your behalf, ingesting the results as dimensional metrics for services you cannot agent-instrument (S3, RDS, Lambda, etc.).

**APM/Infrastructure Link**: The automatic correlation New Relic makes between an APM service entity and the host entity it runs on, based on matching hostnames reported by both agents.

**lowDataMode**: A Helm values flag for the Kubernetes integration that reduces sample frequency and drops some metric types to lower data ingest volume and cost.

**Browser Application entity**: The New Relic entity record for a browser-monitored web app. Like an APM service entity, it has golden signals, is discoverable in the entity explorer, and appears in service maps.

---

## Going Deeper

With full-stack instrumentation in place, the next frontier is knowing when it matters. Raw charts do not answer "are we meeting our commitments?" — that requires defining what good looks like (an SLI), what percentage of the time you need to be good (an SLO), and how much budget you have left before you have burned your error budget.

**What to study next:**

- **New Relic Browser docs — Core Web Vitals guide**: The official step-by-step for diagnosing LCP, INP, and CLS regressions. Contains the Level 2 maturity scorecard rules that translate each metric into specific NRQL alert conditions.
- **Infrastructure on-host integrations catalog**: Each integration (MySQL, Redis, Kafka, etc.) has a setup guide and a set of curated dashboards in the Instant Observability catalog. These are faster than writing from scratch.
- **Kubernetes cluster explorer**: The cluster navigator UI (Infrastructure → Kubernetes) has a filter-by-namespace, color-coded health view, and direct links from pods to logs and traces — worth spending 30 minutes exploring interactively.
- **New Relic Maps (Advanced Maps)**: The graph UI that renders entity relationships. Practice reading the fan-out from a browser app through its APM dependencies to their infrastructure nodes.

**Bridge to L09 (Alerts, Service Levels, and Error Budgets):** Now that you can see the user experience (Core Web Vitals), the backend behavior (APM), and the infrastructure state (host/cluster) in one connected view, the next question is: what threshold makes an alert worth waking someone up for, and how do you express "the product is working well enough" in a way that survives a 3 a.m. page? That is what SLOs and error budgets answer.
