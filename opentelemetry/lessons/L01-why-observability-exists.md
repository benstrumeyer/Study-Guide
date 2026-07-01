# Rung 1 — Why Observability Exists

> **The 3 a.m. problem**: Monitoring tells you *that* something is wrong; observability lets you figure out *why* — from data the system was already emitting before you ever knew you'd need it.

**Tier:** Beginner  ·  **Lesson handle:** A one-page memo defining monitoring vs. observability with one example each from a system you know, explaining why OTel sits beneath the product rather than competing, and naming the first service you'd instrument and the first question you'd want it to answer.

---

## Intuition

Picture the dashboard of a car built in the 1980s. There is a fuel gauge, a temperature gauge, a speedometer, an oil pressure light, and a battery warning light. The engineers who designed that dashboard decided in advance which things could go wrong and built a fixed sensor for each one. When the oil pressure drops below a threshold, the red light comes on. When the coolant overheats, the needle swings into the red zone. These gauges are useful. They have saved countless engines. But they are a closed system: they can only answer questions the designers thought to ask.

Now picture bringing that same car to a skilled mechanic. She plugs a diagnostic tool into the OBD port under the dashboard, and suddenly the car is describing itself. Fuel trim on bank two is running rich. The idle air control valve is sticking. Knock sensor events spiked for three seconds at exactly 2,400 RPM when you loaded the AC compressor. None of this was on the dashboard. The mechanic did not add new sensors before she started asking questions. The data was already flowing inside the car's computer — she just needed a way to query it.

That distinction is the entire lesson. The dashboard is monitoring. The diagnostic port is observability.

Now translate this to software. At 3 a.m., your phone goes off. "Checkout is slow." You open your dashboards and see... nothing obviously wrong. CPU is fine. Database connections are within normal range. The health check is green. Error rate looks normal. But the page is slow. You have a dashboard full of gauges, and none of them is pointing at the problem. So you do the thing engineers have been doing for decades: you ssh into the box, tail the logs, add some timing statements, and deploy a hotfix that just adds instrumentation — so that the next time this happens you might actually see it. You have just confirmed that you have monitoring, not observability. The moment you need the data is precisely the moment you cannot go get it.

Observability means that when a user says "it's slow," you can open your tooling and start asking: which endpoint? Which tenant? Which downstream dependency? Did this correlate with a deploy that went out forty minutes ago? You are exploring a space of possible causes, and the system's own data is answering each question. No new deploy. No additional logging. No guessing.

That is what this whole ladder is about building.

---

## What's actually happening

### Monitoring: a fixed list of known failure modes

Monitoring is a practice as old as operations itself. You identify the things that can go wrong — disk fills up, CPU spikes, a process crashes, a heartbeat stops — and you instrument exactly those things. You set a threshold. When the threshold is crossed, you get paged. You fix the thing.

This model works well for the failure modes you know. It is cheap, it is fast, and it scales easily because the number of things you are watching is bounded and predetermined. A well-run monitoring setup is genuinely valuable. It will catch the disk-full incident before the database crashes. It will catch the CPU saturation before the web server starts dropping connections. Do not throw this away.

The limitation is the word "known." Monitoring is a closed-world assumption: you enumerate the things that can go wrong, and you watch those things. When a new category of failure emerges — a slow downstream dependency that does not cross any CPU or memory threshold, a particular subset of users experiencing high latency because of how their account data is sharded, a race condition that only manifests under a specific combination of request patterns — monitoring has no sensor for it. You get a ticket that says "some users are complaining it's slow" and nothing in your dashboards moves.

### Observability: asking new questions from existing data

Observability is a property of a system, not a product you buy. A system is observable if you can understand its internal state by examining its external outputs. The classic formulation comes from control theory, but the engineering version is practical: an observable system lets you ask questions you didn't know you'd need to ask, without shipping new code to answer them.

The decisive test is blunt: when a user says "it's slow," can you find out why — which endpoint, which dependency, which tenant, which deploy — purely from data you already have? If the answer is yes, your system has observability in that dimension. If the answer is "I need to add some logging first and redeploy," that's monitoring with gaps.

Notice that observability does not require you to have asked the question before. A monitoring system answers: "Is the thing I already thought to measure above the threshold I already set?" An observable system answers: "What is going on?" Those are fundamentally different questions, and they require fundamentally different data.

### Telemetry: a system describing itself

The word telemetry comes from the Greek for "measuring at a distance." In the software context it means all the data a running system emits about its own behavior: when requests come in, how long they take, whether they succeed, what code paths they execute, what external calls they make, what errors they encounter, how much memory they consume. This data is the raw material of both monitoring and observability. The difference is in how richly and flexibly you collect it, and whether you can query it freely after the fact.

Instrumentation is the act of making a system emit telemetry. Some instrumentation is automatic: a web framework may already log every request with its status code and latency. Some is manual: a developer writes code that records the business-level outcome of an operation ("this request was for a premium-tier customer and it involved three external API calls"). Both matter. The automatic layer gives you coverage across known patterns. The manual layer gives you the business-meaningful detail that no framework can know.

The most important thing to understand about instrumentation is timing. The moment you need observability data is an incident. That moment is too late to add instrumentation, wait for a deploy, and get the data. You instrument before you need it, precisely because you do not know in advance what questions you will need to ask. This is the key mindset shift from monitoring to observability: you are not building a set of specific gauges for known problems. You are making your system describable, so that any future question has a chance of being answerable.

### Three shapes of telemetry

Before going further, it helps to name the three forms that telemetry takes, because they each answer a different kind of question. These are called the three pillars or, in OTel's terminology, the three signals.

Metrics are cheap, pre-aggregated numbers tracked over time: request rate, error rate, latency percentiles, queue depth, memory usage. They are good for answering "is something wrong right now, and is it getting better or worse?" They are the foundation of alerting and dashboards. Their weakness is that aggregation destroys detail — a metric that says your p99 latency is 800ms cannot tell you which requests those were or why.

Traces record the journey of a single request across every service and operation it touched. A trace is made of spans, where each span is one named unit of work (handling an HTTP request, querying a database, calling an external API). Traces answer "where in the system did this request spend its time?" They are the observability signal that turns "checkout is slow" into "the slow part is the call to the payment-provider service, specifically the fraud-check step, and it's only slow for requests over $500."

Logs are timestamped records of discrete events: an error was thrown, a decision was made, a retry happened, a payload was received. Logs carry the specific detail that traces and metrics summarize away. They answer "what exactly happened at this moment in this execution path?"

All three signals together, correlated under a shared data model, are what makes the 3 a.m. question answerable. The metric fires the alert. The trace shows you where in the system to look. The logs show you exactly what happened there. That chain — alert to trace to logs — is the full story of why observability requires all three, not just one. Rung 2 goes deep on this.

### OpenTelemetry: the vendor-neutral layer beneath the products

Now we can introduce OpenTelemetry clearly, because the concept is simple once you have the above.

OpenTelemetry (universally abbreviated OTel) is an open standard, a data model, and a collection of SDKs, APIs, and tools for producing telemetry. It is a project under the Cloud Native Computing Foundation. Its defining move is decoupling: OTel separates the act of generating telemetry from the act of storing, querying, and visualizing it.

Before OTel, if you wanted telemetry in a product like Datadog or New Relic, you installed that vendor's proprietary agent in your code. The agent was both the thing that made your code emit telemetry and the thing that sent it to that vendor's backend. The two concerns were welded together. If you decided to switch vendors, you had to rip out all the instrumentation code and replace it. This was genuinely painful, and it gave vendors enormous leverage. Companies tolerated it because there was no alternative.

OTel is the alternative. When you instrument your code against OTel, you are writing against an open standard that any backend can receive. OTel produces telemetry in a standard format (using the OpenTelemetry Protocol, OTLP) that is understood by Datadog, New Relic, Grafana, Honeycomb, Jaeger, Zipkin, and a growing list of others. Those products compete on their query engines, their UIs, their alerting, their pricing, and their support — not on owning your instrumentation code.

This is why OTel is described as the layer beneath those products. It is not a competitor to Sentry or New Relic. It is the thing that generates the data that those products consume. Think of it this way: JPEG is a standard for encoding images. Adobe Photoshop, GIMP, and Preview all open JPEGs. You do not pick JPEG instead of Photoshop — you pick Photoshop (or any other viewer) and they all speak JPEG. OTel is the JPEG of telemetry.

### Why portability matters in practice

The business argument for portability is straightforward: vendor relationships change. Pricing changes. Features that matter to you get deprecated. Acquisitions happen. If your instrumentation is proprietary, switching backends means a significant engineering project, sometimes months of work across many codebases. Teams avoid it even when the current vendor is not serving them well, because the switching cost is too high.

With OTel, the switching cost is a configuration change. Your application code does not change at all. You change where the Collector sends data, and you are pointed at a new backend. This is not a theoretical benefit — it is a concrete negotiating position with every vendor you work with.

There is also a practical argument at the team level. When you hire engineers from different backgrounds, everyone already knows OTel. The instrumentation code looks the same whether the signals are going to Honeycomb or Datadog or a self-hosted Prometheus and Jaeger stack. You are investing in a skill and a codebase that is portable across jobs and employers, not just across vendor backends.

### The spectrum from proprietary to OTel-native

In practice, teams exist on a spectrum. On one end is the fully proprietary setup: a vendor agent installed alongside your application, doing its own auto-instrumentation, sending data in its own proprietary format to its own backend. This is the path of least initial resistance. On the other end is the fully OTel-native setup: OTel SDKs in every service, an OTel Collector handling the pipeline, OTLP to the backend of your choice.

Most real organizations are somewhere in the middle: they have some legacy services with proprietary agents, some new services instrumented with OTel SDKs, and they are incrementally migrating. OTel is designed to work alongside existing systems. The Collector can receive data in many formats (not just OTLP) and export to many destinations simultaneously. You do not have to do a big-bang migration. You can instrument new services in OTel and let the old proprietary agents run on legacy services until it makes sense to replace them.

---

## The workflow (copy this)

This is the exercise that anchors Rung 1. Do it for one service you actually work on or know well.

1. **Name the service.** Pick one. A web API, a background worker, a database proxy — anything that processes requests or does work on behalf of users.

2. **List the known failure modes.** Write down five to ten things that can go wrong with this service that you already monitor or could monitor with a threshold. Examples: disk fills up, memory exceeds limit, health check fails, error rate exceeds 1%, response time exceeds 500ms. These are your monitoring coverage.

3. **List the open-ended questions.** Now write down five to ten questions you might need to answer about this service during an incident that your current monitoring cannot answer. Examples: which specific API endpoint is the slowest right now? Which downstream service is causing most of the latency? Are any particular tenants or users experiencing disproportionate errors? Did this correlate with the deploy that went out an hour ago? These are your observability gap.

4. **Assess the gap.** For each question in step 3, ask: if a user complained right now, could you answer this from data you already have? Mark each one yes or no. The "no" answers are the gap.

5. **Name the first service you'd instrument.** Based on this exercise, pick the single service where the observability gap is most costly — highest traffic, most user-facing, most complex dependencies. This is your starting point.

6. **Write down the first question you'd want it to answer.** One specific, answerable question: "Which endpoint is responsible for our p95 latency?" or "When a payment fails, which step in the flow is the one that actually errors?" This question becomes your success criterion for early instrumentation.

---

## Produce the artifact

Write a one-page memo. It does not have to be long. It just has to be concrete and honest.

```markdown
# Observability Memo — [Service Name]

## What monitoring we have today
[2-3 sentences describing what you currently watch: dashboards, alerts, health checks. Be specific — name the tools if you can.]

## Monitoring vs. observability: the distinction
Monitoring watches a fixed list of known failure modes and alerts on thresholds.
Example from this service: [describe one specific threshold-based alert or dashboard panel you have or could have].

Observability is the ability to ask new, unanticipated questions from data the system already emits.
Example from this service: [describe one question you cannot currently answer without adding logging or deploying new code].

## The observability gap
Questions I cannot answer today from existing data:
1. [Question]
2. [Question]
3. [Question]

## Where OpenTelemetry fits
OTel is not a backend product like Datadog or Grafana. It is the open standard for *producing*
telemetry, decoupled from where that telemetry goes. Instrumenting against OTel means I could
route this service's telemetry to any OTel-compatible backend without touching the instrumentation
code again.

The backend I'd start with: [name one]
Why OTel rather than that vendor's proprietary agent: [one sentence — portability, team familiarity,
future flexibility, etc.]

## First instrumentation target
Service: [name]
First question I want it to answer: [specific, answerable question]
Why this question: [one sentence on why it matters for this service]
```

Fill this in for the service you chose in the workflow steps. Do not leave the brackets as placeholders — write real answers, even if they are rough. The value is in the concreteness.

---

## Pitfalls

**Pitfall 1: "We have dashboards" means we have observability.**
The tell: every dashboard panel was created before an incident. All panels are threshold-based. You cannot filter or pivot — you can only look at what was pre-built.
Fix: ask whether your dashboards let you ask a new question right now, or only confirm what you already expected. Dashboards are a UI on top of data. The question is whether the underlying data supports freeform investigation.

**Pitfall 2: Instrumenting after the incident.**
The tell: every new logging or metrics addition in your codebase was added in the commit right after an incident post-mortem.
Fix: instrument before incidents by thinking about what questions you'd want to ask, not what questions you're currently asking. The hardest part of this mindset shift is that the value is invisible until the moment you need it.

**Pitfall 3: Treating OTel as a competitor to the backend product.**
The tell: you evaluate "OTel vs. Datadog" as if they are alternatives. You pick Datadog and consider the OTel question closed.
Fix: understand the layer model. OTel is how your code generates and exports telemetry. Datadog (or any other backend) is where that telemetry lands. You can use both simultaneously. The choice is whether your code speaks OTel to the Collector (portable) or speaks a proprietary protocol to a vendor agent (locked in).

**Pitfall 4: Thinking observability means more logs.**
The tell: "we need better observability" is interpreted as "add more log.info() calls." The logs are unstructured strings. No trace context. No consistent field names.
Fix: logs are one of three signals, and unstructured logs are the hardest to query. Observability is about structured, correlated, queryable data across all three signals — not volume of text output. More logs that you cannot filter, aggregate, or join to a trace are noise, not observability.

**Pitfall 5: Instrumenting everything blindly.**
The tell: a team decides to "add OTel to everything this sprint" with no prioritization. They instrument fifteen services, capture enormous data volumes, incur large costs, and still cannot answer the questions that matter most because they never defined what those questions were.
Fix: start from the questions (step 3 and 6 of the workflow). Instrument the highest-value service first. Define success as "I can now answer question X." Expand from there.

**Pitfall 6: Assuming observability is a one-time project.**
The tell: "we set up observability last year." The setup was a vendor agent installation. No one has added manual instrumentation since. Business logic has changed significantly. New services were added without instrumentation.
Fix: observability is an ongoing practice, not a one-time setup. Telemetry rots as code changes. New services need instrumentation. New questions emerge that require new attributes. Build instrumentation review into your engineering process.

---

## Terms used

- **Observability** — the property of being able to ask new, unanticipated questions about a system purely from the data it already emits, without shipping new code to investigate.

- **Monitoring** — watching a fixed, predefined set of known failure modes (disk, CPU, heartbeat) and alerting when one crosses a threshold; narrower than observability.

- **Telemetry** — the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.

- **Instrumentation** — the act of adding code or agents that make a system emit telemetry.

- **OpenTelemetry (OTel)** — the open, vendor-neutral standard, data model, and toolkit for producing telemetry, decoupling generation from the backend destination.

- **Signal** — OTel's term for a category of telemetry (logs, metrics, traces) treated as first-class under a shared data model.

- **Three pillars** — the three shapes of telemetry: metrics (is something wrong?), traces (where?), and logs (what exactly?).

- **Metric** — a cheap, pre-aggregated number tracked over time (count, rate, latency percentile, queue depth); what you alert on and dashboard.

- **Trace** — the record of a single request's journey across every service and operation it touched, represented as a tree of spans.

- **Log** — a timestamped record of a discrete event (error, decision, payload), carrying the specific detail metrics and traces summarize away.

- **Span** — the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.

- **OTLP** — the OpenTelemetry Protocol, the native wire protocol for transmitting OTel telemetry between SDKs, Collectors, and backends.

- **Vendor-neutrality** — OTel's property of letting you instrument once against the standard and route telemetry to any backend, enabling migration without re-instrumenting.

---

## Going deeper

**Read:** The original Charity Majors / Cindy Sridharan writing on observability-driven development is worth reading in full. The central argument — that you should be able to debug production by querying it, not by reproducing locally — is the philosophical foundation of everything OTel builds on.

**Practice:** Fill in the artifact memo above for a real service. The exercise of writing down the gap between what you can answer today and what you want to be able to answer is more valuable than it sounds. It converts an abstract concept ("we need better observability") into a concrete engineering target.

**Practice:** Look at your current monitoring setup and ask: if I received a ticket right now saying "users say it's slow," what is the first thing I open? Can I filter by endpoint, tenant, or deploy from that screen? Can I see which downstream service is involved? Characterize what you can and cannot answer. That characterization is the gap you are going to close over the next nine rungs.

**Bridge to Rung 2:** Now that you understand why observability exists and what telemetry is, the next question is: what shape should that telemetry take? The three pillars — metrics, traces, and logs — each answer a different kind of question, and they are most powerful when they share a common data model so you can move between them during an investigation. Rung 2 builds out exactly that: what each signal is good at, where each one falls short alone, and how the three work together under OTel's unified model to turn an alert into a root cause.
