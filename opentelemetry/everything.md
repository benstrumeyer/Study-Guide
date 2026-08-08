Opentelemetry. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/high-level-lesson.md)
5. [Why Observability Exists](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/lessons/L01-why-observability-exists.md)
6. [The Three Pillars](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/lessons/L02-the-three-pillars.md)
7. [Spans Traces And Attributes](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/lessons/L03-spans-traces-and-attributes.md)
8. [Context Propagation](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/lessons/L04-context-propagation.md)
9. [Instrumentation Auto Vs Manual](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/lessons/L05-instrumentation-auto-vs-manual.md)
10. [Structured Logging And Correlation Ids](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/lessons/L06-structured-logging-and-correlation-ids.md)
11. [The Collector And Exporters](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/lessons/L07-the-collector-and-exporters.md)
12. [Sampling And Cardinality](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/lessons/L08-sampling-and-cardinality.md)
13. [From Telemetry To Answers](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/lessons/L09-from-telemetry-to-answers.md)
14. [Observability Architecture And Governance](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/lessons/L10-observability-architecture-and-governance.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/opentelemetry/dictionary.md)


Part 1. Index.

OpenTelemetry & the Observability Discipline.
The vendor neutral layer beneath every observability tool: instrument once against an open standard, route the answers anywhere, the discipline, not the destination.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: why observability exists
L02: the three pillars
L03: spans, traces & attributes
L04: context propagation
L05: instrumentation: auto vs manual
L06: structured logging & correlation ids
L07: the collector & exporters
L08: sampling & cardinality
L09: from telemetry to answers
L10: observability architecture & governance


Part 2. Rubric.

OpenTelemetry & the Observability Discipline, Self Assessment Rubric (1, 10).

How to use this rubric.

Read each level and ask honestly: "Can I do this on demand, without looking it up, and explain why it's done that way, not just that it works?" If yes, you're at that level; if you can only half do it or only recognize it when you see it, you're below it. OpenTelemetry is a discipline before it is a toolkit, so the early rungs are about how you think (signals, correlation, what a question costs) and the later rungs are about what you can build and govern (pipelines, sampling strategy, cardinality budgets, a fleet wide telemetry contract). Most engineers who "use OTel" daily sit between 3 and 5, they can read a trace and add a span, but have never owned a Collector, set a sampling policy, or defended a cardinality decision. Levels 8, 10 are deliberate study of the spec, the data model, and cost architecture, not day to day use. Rate yourself at the highest level whose description you fully own; the rung below it should feel obvious.

OpenTelemetry's spec, component maturity (stable/beta/experimental per signal and language), and individual backend pricing all change. Verify signal/language stability and any vendor cost figures against current docs at opentelemetry.io/docs before committing to an architecture.


Part 3. Concepts.

OpenTelemetry & the Observability Discipline, CONCEPTS Ladder.

OpenTelemetry (OTel) is the vendor neutral standard, data model, and toolkit for producing telemetry, the layer that sits beneath observability products like Sentry, New Relic, Datadog, and Grafana, decoupling the act of generating signals from the choice of where to send them. Its premise is simple and radical: instrument your code once, against a stable open standard, and route that telemetry anywhere, swap or fan out to backends without ever re instrumenting. But OTel is a discipline before it is a library. The hard parts aren't the API calls; they're knowing which questions you'll need to answer under pressure, which signal answers which question, what a high cardinality label costs you, and how to keep a fleet's telemetry consistent enough to correlate. This ladder climbs from "what is observability even for" all the way to architecting and governing a correlated, affordable, vendor portable observability practice across many services. Each rung leans on the ones below it: you cannot reason about sampling until you understand traces, and you cannot govern cardinality until you understand the data model.

Rung 1, Beginner Why Observability Exists.

Cluster: monitoring vs. observability; telemetry as self description; OTel as the vendor neutral layer beneath the products

Traditional monitoring watches a fixed list of things you already know can break, disk usage, CPU, a heartbeat endpoint, and pages you when one crosses a line. It is the dashboard of known failure modes. Observability is the broader property of being able to ask new, unanticipated questions about your system purely from the data it already emits, without shipping new code to investigate. The classic test: when a user says "it's slow," can you find out why, which endpoint, which dependency, which tenant, which deploy, from data you already have? If you have to add logging and wait for it to happen again, you are monitoring, not observing. Telemetry is the umbrella term for the data a system emits about its own behavior, and instrumentation is the act of making it emit that data. You do this before incidents, because the moment you need the data is the moment it's too late to add it.

OpenTelemetry is the open, vendor neutral standard and toolkit for producing that telemetry. Its defining move is decoupling: the code that generates a span or a metric is separated from the decision of where that data goes. This is the layer beneath the commercial products, Sentry, New Relic, Datadog, Honeycomb, Grafana all accept OTel data, so the same instrumentation can feed any of them. That portability is the whole point: you invest in instrumenting your system once, against a standard that outlives any single vendor relationship, instead of welding your code to one company's proprietary agent. OTel covers three signals, logs, metrics, traces, under one shared data model, which is the foundation that later lets them be correlated rather than living in three disconnected silos.

Handle: A one page plain English memo: define monitoring vs. observability in your own words with one example each from a system you know, explain why OTel sits beneath the observability product rather than competing with it, and name the first service you'd instrument and the first question you'd want it to answer.

Rung 2, Beginner The Three Pillars.

Cluster: metrics, traces, logs, what each is, what question each answers, why they're complementary

The "three pillars" are the three shapes telemetry takes, and the discipline starts with knowing which one answers which question. Metrics are cheap, pre aggregated numbers tracked over time, request count, error rate, latency percentiles, queue depth, memory used. They are small to store and fast to query, so they're what you alert on and what fills your dashboards; they answer is something wrong, and roughly how much? Traces follow a single request through every service and operation it touches, recording the path and the time spent at each hop; they answer where is it wrong?, which service, which dependency, which database call owns the latency. Logs are timestamped records of discrete events, an error with a stack trace, a decision point, a received payload; they answer what exactly happened? with the specific detail metrics and traces summarize away.

The crucial idea is that they are complementary, not redundant, and the power comes from using them together. A metric tells you the checkout error rate jumped at 14:03. A trace of one failing checkout shows the failure is in the call to the payments service. The correlated logs from that span show the exact exception and the malformed input that caused it. Each pillar alone has a fatal weakness: metrics can't explain why, logs don't scale to "search everything" and lose the cross service path, and traces sampled for volume may not have the one you need. OTel's contribution is treating all three as first class signals sharing a data model and context, so a single incident can be walked across all three instead of toggling between three unrelated tools. Knowing which pillar to reach for first is a sign of an observability practitioner rather than a log grepper.

Handle: A one page "three pillars" decision card for a real service: for three concrete failure scenarios you can imagine, write which pillar you'd consult first, second, and third, and one sentence on what each would tell you.

Rung 3, Novice Spans, Traces & Attributes.

Cluster: the span (name, timing, status, kind, attributes); the trace as a tree; semantic conventions as the shared vocabulary

A span is the atomic unit of a trace: one named, timed unit of work, an HTTP request handled, a database query run, a function executed. Every span carries a name, a start and end time (so a duration), a status (ok / error / unset), a kind (server, client, producer, consumer, or internal, which tells the backend whether this span received work, called out for work, or sat between), and a bag of attributes: key value pairs describing the work (http.route, db.statement, http.response.status code). A trace is a tree of spans that share one trace id and link to each other via parent span id: the root span is the overall request, its children are the operations it triggered, and so on down. Rendered as a waterfall, this tree makes latency visible, the widest bar that starts late is where the time went, and the attributes on that bar tell you what it was doing.

The discipline layer here is semantic conventions: OTel publishes a standardized dictionary of attribute names and span naming rules so that http.request.method means the same thing whether the span came from a Go service, a Python service, or a third party library, and so dashboards, queries, and backends can work across all of them without per team translation. Inventing myHttpMethod where a convention already exists is a smell that will fragment your data and break the cross language correlation that is OTel's reason for existing. Conventions also evolve and have stability levels, so part of the craft is following the current stable conventions rather than copying an old blog post. Mastering the span/trace model and the convention vocabulary is the prerequisite for everything above this rung, propagation, sampling, and correlation all operate on these primitives.

A span carries identity, a role, a status, and the attributes that make it queryable.

Handle: Annotate one real trace waterfall (or a faithful sketch of one): label each span's kind, identify the span that owns the latency, and for each span note whether its key attributes follow OTel semantic conventions or use ad hoc names that should be fixed.

Rung 4, Novice Context Propagation.

Cluster: context as the in process carrier; propagation across hops; W3C Trace Context (traceparent/tracestate); baggage; what breaks a trace

A trace only stays whole if every service in the chain agrees it's the same trace. Context is the in process carrier that holds "the currently active span and its trace/span IDs" so that any new span opened in the same execution becomes a child of the right parent automatically. The hard problem is crossing a boundary: when service A calls service B over the network, B is a different process with empty context, so A must serialize its context into the outgoing request and B must read it back. That serialize on the way out, read on the way in dance is propagation, and its standard wire format is W3C Trace Context, the traceparent header (carrying trace ID, parent span ID, and sampling flags) and the companion tracestate header. When propagation works, B continues A's trace; when it doesn't, B starts a brand new trace and the two halves never join.

The header a downstream service reads to continue A's trace instead of starting its own.

This is where most "broken traces" actually break, and recognizing the failure modes is the skill. A message queue, a scheduled batch job, or a fire and forget call may not carry headers unless you explicitly propagate context through the payload or message metadata. A library that rebuilds requests can strip the headers. An async or thread pool boundary inside a single process can lose the in process context if the instrumentation doesn't bridge it, so even one service's trace fragments. Baggage is a related but distinct mechanism: it propagates arbitrary application key value pairs (say, a tenant ID or experiment flag) alongside the trace context, so downstream services can read values set upstream, powerful, but every baggage item travels on every hop and may reach untrusted systems, so it carries real cost and security caveats. Understanding propagation is what turns a pile of disconnected per service spans into one coherent story of a request.

Handle: A propagation map for one real request path: draw every hop (sync calls, queues, async boundaries), mark where traceparent is or isn't propagated, and name the single most likely place your traces would fragment plus how you'd fix it.

Rung 5, Intermediate Instrumentation: Auto vs Manual.

Cluster: zero code/auto instrumentation vs. manual spans; breadth vs. business meaning; the API/SDK split

Getting telemetry out of running code spans a spectrum. At one end is automatic (zero code) instrumentation: an agent or set of instrumentation libraries that hooks known frameworks and clients, your web server, HTTP client, database driver, message library, and emits spans for them with little or no code change. This gives you broad coverage fast: install it, and suddenly every inbound request and outbound call is traced. Its limit is that it only "knows" the libraries it patches; it cannot see the meaning of your code. It will trace that you called the database, but not that you were validating cart or applying discount, because those are your domain, not a known library. At the other end is manual instrumentation: you open spans yourself, give them business meaningful names, set domain attributes (order.id, discount.applied), and record exceptions, turning a trace from "a sequence of HTTP and SQL calls" into "the story of what the system was trying to do."

The mature practice is to use both deliberately: let auto instrumentation cover the plumbing for free, and add manual spans at the decision points that make a trace explain your system rather than just its dependencies. Underpinning all of this is the API/SDK split, one of OTel's most important design choices. Application and library code depend only on the OTel API, a lightweight surface for creating spans and metrics. The SDK is the actual configured implementation (with samplers, processors, and exporters) that you wire in once at process startup. The payoff: a library author can instrument their library against the API without forcing any backend or even any telemetry at all on the library's consumers, if no SDK is configured, the API calls are cheap no ops. This is what makes instrumentation safe to embed deep in shared code, and it's why "instrument once, decide where it goes later" is actually achievable.

Handle: An instrumentation plan for one service: list what auto instrumentation covers out of the box, name three manual spans you'd add at business meaningful boundaries with the attributes each would carry, and note where the API/SDK split lets you instrument shared code without imposing a backend.

Rung 6, Intermediate Structured Logging & Correlation IDs.

Cluster: structured vs. free text logs; trace, log correlation via trace id/span id; correlation IDs as fields; the OTel logs bridge

Logs are the oldest pillar and the most often done badly. A free text log line  is readable by a human and useless to a machine: you can grep it, but you can't reliably facet, aggregate, or join it. A structured log is a record of key value fields (typically JSON), which a backend can index, filter, and group like any other dataset. The single most important rule: put the variable data in fields, never interpolated into the message string, so it stays queryable.

Variable data lives in named fields, not the message string, what makes a log queryable instead of merely greppable. Structured logging is the price of admission for logs that are findable when you actually need them, at 3 a.m., under load, among millions of lines.

The move that makes logs first class in OTel is trace, log correlation: stamping the active trace id and span id onto every log record emitted during a span's execution. Once that linkage exists, you can pivot directly from a slow or failing span in a trace waterfall to the exact log lines that span produced, and back from a suspicious log to the full trace it belongs to, without guessing timestamps or searching by hand. This is the difference between three disconnected tools and one correlated investigation. More broadly, correlation IDs (request IDs, tenant IDs, session IDs) belong in structured fields for the same reason: they let you stitch together everything about one request, one customer, or one session across services. OTel's logs approach is built to bridge existing logging frameworks, you keep using your language's logger, but its output flows through the OTel pipeline and automatically picks up trace context, so adopting it doesn't mean rewriting every log statement. An unstructured, uncorrelated log is, in practice, a log you will never find when it matters.

Handle: Convert five real free text log statements from one service into structured records, define the standard field set every log should carry (including trace id, span id, and a request/correlation ID), and write a short before/after showing one debugging pivot from a span to its correlated logs.

Rung 7, Advanced The Collector & Exporters.

Cluster: the Collector pipeline (receivers/processors/exporters); OTLP; agent vs. gateway topology; exporters as the vendor swap point

The OpenTelemetry Collector is the piece that turns OTel from "an SDK in my app" into "a telemetry pipeline I own." It is a standalone, vendor neutral process built from three stage types: receivers accept telemetry coming in (natively over OTLP, OTel's own protocol, plus many third party formats); processors sit in the middle and transform the stream, batching for efficiency, filtering noise, redacting PII, enriching with resource attributes, dropping or sampling; exporters send the processed telemetry out to one or more destinations. Wire receivers becomes processors becomes exporters into a pipeline and you have a single place that all your apps ship to, and a single place that decides where it goes. The strategic win is decoupling at the infrastructure level: your applications speak plain OTLP to the Collector and know nothing about your backend; the Collector alone decides whether that data goes to Datadog, to Grafana, to both at once, or somewhere new next quarter.

Swapping backends means editing the exporters block, application code never changes.

That makes exporters the vendor swap point, the seam where vendor neutrality stops being a slogan and becomes operational. Want to migrate backends? Change an exporter in the Collector config, not a line of application code. Want to dual write during a migration or fan out traces to one tool and logs to another? Add exporters. There are two main deployment topologies, usually combined: the agent pattern runs a Collector close to each application, as a sidecar or a per host daemon, to offload the app quickly and add local context; the gateway pattern runs a central Collector tier that receives from all the agents and does the heavier, stateful work (cross service tail sampling, organization wide redaction, routing). Knowing where to place each responsibility, batch and basic scrubbing at the agent, expensive stateful sampling and central policy at the gateway, is the core of pipeline design and the thing that separates someone who uses OTel from someone who operates it.

Handle: A Collector design sketch for one system: draw the receivers becomes processors becomes exporters pipeline, decide agent vs. gateway (or both) and justify it, mark exactly where batching, PII redaction, and the export fan out live, and name the one config change that would migrate you to a new backend.

Rung 8, Advanced Sampling & Cardinality.

Cluster: head vs. tail sampling and their tradeoffs; cardinality as series explosion; spotting and defusing a cardinality bomb

Full fidelity telemetry at scale is unaffordable, so the two great cost levers are sampling (keep fewer traces) and cardinality control (keep fewer distinct metric series), and getting them wrong either bankrupts you or blinds you. Head sampling decides whether to keep a trace at its very start, before anything has happened: it's cheap, stateless, and easy (e.g., "keep 10% of traces"), and it's built into the SDK and propagated via the sampling flag in traceparent so the whole trace agrees. Its fatal weakness is that it decides blind, it will happily throw away the one trace that errored or took ten seconds, because at trace start it couldn't know. Tail sampling waits until the whole trace is complete, then decides based on what actually happened: keep every trace that errored or exceeded a latency threshold, and sample down only the boring successful ones. This keeps exactly the traces you'll want during an incident, but it requires a stateful Collector (the gateway tier) to buffer all spans of a trace until it ends, which costs memory and demands that all of a trace's spans reach the same Collector. The mature answer is usually tail sampling at the gateway, tuned to always keep errors and slow outliers.

Cardinality is the other half, and the one that ambushes teams. A metric's cardinality is the number of unique combinations of its attribute (label) values, and each unique combination is a separate stored time series. A counter with a region label (a handful of values) is fine. The same counter with a user id label is a catastrophe: a million users means a million time series, which explodes storage cost, slows every query, and can take down the metrics backend, a "cardinality bomb." The tells are labels that are unbounded or per request: user IDs, request UUIDs, full URLs with embedded IDs, raw error messages. The discipline is to recognize these before they ship and apply the fix: bound the label set (use http.route like, never the raw path), and push genuinely high cardinality data down to traces and logs, where a unique value per request is cheap and expected, instead of onto metric labels, where it's ruinous.

Templating the route keeps the label bounded; the raw path with an embedded ID does not.

Sampling and cardinality together are where observability meets the budget, and reasoning about them fluently is what the advanced rungs are really about.

Handle: A sampling and cardinality decision doc for one service: choose head vs. tail sampling (or both) with the rule that keeps errors and slow traces, then audit your metric labels and flag every high cardinality bomb with the concrete fix (bound it, or move it to traces/logs).

Rung 9, Expert From Telemetry to Answers.

Cluster: instrumenting toward questions; SLI/SLO/error budget/burn rate; RED and USE; cross signal investigation

Telemetry is not the goal; answers under pressure are. The expert inversion is to start from the questions you'll need to answer during an incident or a capacity review and instrument backward from them, rather than emitting everything and hoping. The formal version of "what question" is the Service Level Indicator (SLI), a precise signal, usually a ratio of good events to valid events (successful requests ÷ total requests, or requests under 300 ms ÷ total). An SLO sets the target (99.9% over 30 days), which implies an error budget (the 0.1% you're allowed to fail), and burn rate measures how fast you're spending that budget. This reframes alerting: you don't page on raw metric jitter, you page when the budget is burning fast enough to matter, fast burn for "you'll exhaust it in hours, wake someone," slow burn for "a quiet sustained bleed, open a ticket." Two durable framings tell you what to measure: RED (Rate, Errors, Duration) for request driven services, and USE (Utilization, Saturation, Errors) for resources like queues, CPU, and connection pools.

The budget turns "how reliable are we" into a number you can spend deliberately.

The payoff is the cross signal investigation, the thing the whole ladder has been building toward, run fluently. An SLO/metric alert fires: something is wrong and it matters to the budget. You pivot to traces of the affected requests: the latency lives in the call to the recommendations service. You jump via trace id to the correlated logs from that span: a downstream timeout, here's the exact exception and the input. Three signals, one continuous thread, minutes not hours, and only because the lower rungs were done right: the trace stayed whole (propagation), the span had meaningful attributes (instrumentation), the logs carried trace id (correlation), and the relevant traces weren't sampled away (tail sampling kept the errors). At this rung you can also look at a piece of instrumentation and judge whether it earns its keep, whether anyone will ever ask the question it answers, and prune the decorative telemetry that just costs money. You instrument deliberately, for the next incident, in the language of questions.

Handle: Define one real SLI (as a good÷valid ratio) and SLO for a service, specify a fast burn and slow burn alert with justified windows, classify the service's key signals under RED or USE, and write a worked cross signal investigation walkthrough: alert becomes trace becomes correlated log becomes root cause.

Rung 10, Master Observability Architecture & Governance.

Cluster: fleet wide resource and semantic convention contract; Collector topology; sampling and cardinality policy; the cost model; vendor neutrality as strategy; the decision record

At the top of the ladder you stop instrumenting a service and start architecting and governing telemetry for an entire fleet, where the dominant problem is consistency, telemetry only correlates across teams if everyone agrees on the vocabulary. That means a fleet wide resource model (every signal tagged with a coherent service.name, environment, version, and ownership so you always know what emitted it) and a shared semantic convention contract that every team's instrumentation must honor, so a http.route from team A joins cleanly with a trace from team B. It means a deliberate Collector topology, agents close to apps for offload and local context, a gateway tier for stateful tail sampling and central policy, with an explicit decision about where each transform, redaction, and sampling rule lives. And it means sampling and cardinality policy set as governance, not left to each team: a tail sampling rule that always keeps errors and slow traces, and cardinality budgets per signal enforced by pipeline processors rather than discovered via a surprise bill.

Governing all of this requires holding the cost model in your head, telemetry cost scales roughly with volume no cardinality no retention, and each signal has a different ratio (metrics cheap per point but cardinality sensitive, traces and logs voluminous but where high cardinality detail belongs), and treating OTel's vendor neutrality as a strategic asset rather than a checkbox: instrument once against the standard, route anywhere via Collector exporters, and migrate or multi home backends without re instrumenting a single service. The deliverable of mastery is a decision record that ties every architectural choice back to two questions: which questions does this keep answerable? and what does it cost to keep them so? A master can take an organization from "three disconnected tools, exploding bills, and dashboards nobody trusts" to a correlated, governed, portable, affordable observability practice, and defend every tradeoff in those terms. This rung depends on all nine below it: you cannot govern cardinality without understanding the data model, design a Collector topology without understanding propagation and sampling, or justify a contract without understanding what makes telemetry into answers.

Handle: An observability architecture decision record for a multi service system: the resource/semantic convention contract, the Collector topology with per stage responsibilities, the sampling and cardinality budget policy, a volume no cardinality no retention cost estimate (with "verify against current backend pricing" callouts), and a paragraph on how vendor neutrality lets you migrate backends without re instrumenting, each choice justified by the questions it keeps answerable.


Part 4. High Level Lesson.

OpenTelemetry & the Observability Discipline, High Level Lesson.

OpenTelemetry (OTel) is the open, vendor neutral standard, data model, and toolkit for producing telemetry, the layer beneath observability products like Sentry, New Relic, Datadog, and Grafana. Its whole premise: instrument your code once against a stable open standard, and route that telemetry anywhere, without ever re instrumenting when you switch backends. But OTel is a discipline before it's a library. The hard parts aren't the API calls, they're knowing which question needs which signal, what a careless label costs you at scale, and how to keep a whole fleet's telemetry consistent enough to correlate.

By the end of this lesson you will be able to: explain why observability is a different property than monitoring; read a distributed trace and know exactly where the latency lives; understand why traces break across service boundaries and how to fix it; instrument code deliberately instead of blindly; make logs queryable and joinable to traces; design and operate a Collector pipeline; reason fluently about sampling and cardinality cost tradeoffs; turn telemetry into SLOs and a real incident investigation; and architect and govern an observability practice for an entire fleet of services.

The ten levels build strictly on each other: you can't reason about sampling until you understand traces; you can't govern cardinality without understanding the data model; you can't design a Collector topology without understanding propagation.

How to use this lesson: Read it top to bottom once, then use it as an oral study companion, ask to be quizzed level by level, or ask "why" on anything that feels hand wavy. The Glossary at the end is your quick lookup during Q&A.

The 10 Level Map.

Level 1, Why Observability Exists.

Capability: Explain monitoring vs. observability, and why OTel is the vendor neutral layer beneath observability products, not a competitor to them.

Concepts in this cluster: monitoring vs. observability; telemetry as self description; OTel as the vendor neutral layer beneath the products.

Teaching.

Picture an old car's dashboard: a fuel gauge, a temperature gauge, an oil light. Engineers decided in advance what could go wrong and built one fixed sensor per failure mode. That's monitoring, watching a predetermined, closed list of known failure modes (disk full, CPU high, heartbeat missing) and alerting when a threshold crosses. It's cheap, bounded, and genuinely valuable for the failures you already know about. But it has a hard ceiling: the word "known." When a new category of failure shows up, a slow downstream dependency, a subset of users hitting a sharding bug, monitoring has no sensor for it. You get a vague complaint and nothing on your dashboard moves.

Observability is different: it's the property of being able to ask new, unanticipated questions about your system purely from data it already emits, without shipping new code to investigate. The decisive test: when a user says "it's slow," can you find out why, which endpoint, which dependency, which tenant, which deploy, from data you already have? If the honest answer is "I need to add logging and wait for it to happen again," you have monitoring with gaps, not observability. The moment you need the data is exactly the moment it's too late to add it, which is why you instrument before incidents, based on what questions you imagine needing to answer, not what you're currently measuring.

Telemetry is the umbrella term for all the data a running system emits about its own behavior, logs, metrics, traces. Instrumentation is the act of making a system emit that data, whether automatically (a framework logging every request) or manually (a developer recording a business level outcome). Both matter: automatic gives you coverage of known patterns; manual gives you meaning the framework can't know.

OpenTelemetry is the open, CNCF hosted standard, data model, and toolkit that produces this telemetry. Its defining move is decoupling generation from destination. Before OTel, using a product like Datadog or New Relic meant installing that vendor's proprietary agent, the thing that made your code emit data and the thing that shipped it to their backend, welded together. Switching vendors meant ripping out and redoing all your instrumentation. OTel breaks that weld: you instrument against an open standard (transmitted via OTLP, the OpenTelemetry Protocol) that virtually every backend can ingest. OTel is not a competitor to Datadog or Sentry, it's the layer beneath them, the way JPEG is a standard that Photoshop, GIMP, and Preview all read; you don't choose JPEG instead of a viewer, you choose a viewer and it speaks JPEG. This is why the practical argument for OTel is portability: vendor relationships change, pricing changes, features get deprecated, and with OTel, switching backends becomes a configuration change on a Collector (Level 7), not a months long re instrumentation project. Real organizations sit on a spectrum from fully proprietary to fully OTel native, and OTel is explicitly designed to let you migrate incrementally rather than in one big bang cutover.

Prove it (Handle): Write a one page memo, monitoring vs. observability in your own words with one example each from a system you know, why OTel sits beneath the observability product rather than competing with it, and the first service you'd instrument plus the first question you'd want it to answer.

Level 2, The Three Pillars.

Capability: Describe metrics, traces, and logs, the question each answers, and why they're complementary rather than redundant.

Concepts in this cluster: metrics, traces, logs, what each is, what question each answers, why they're complementary.

Teaching.

The "three pillars" are the three shapes telemetry takes, and knowing which one to reach for first is the mark of a real practitioner versus a log grepper.

Metrics are cheap, pre aggregated numbers tracked over time, the math is done before you ask for it. A counter increments in memory; a histogram bucket records a latency; every few seconds the summarized values ship out. This pre aggregation is what makes them cheap to store and fast to query, which is exactly why metrics are what you dashboard and alert on. Common shapes: counters (only go up, requests, errors; you usually look at rate of change), gauges (go up or down, queue depth, memory), and histograms (distributions, letting you compute percentiles like p50/p95/p99). Metrics answer is something wrong, and roughly how much? Their fatal weakness: aggregation destroys detail. A metric saying "error rate jumped to 3.4% at 14:03" can't tell you which requests, which downstream call, or what the error message was.

Traces follow one specific request's journey through every service and operation it touches, structured as a tree of spans (Level 3 goes deep on this). They answer where is the problem in the request path?, not just "checkout is slow" but "the call to owns 1,180ms of the 1,240ms total, and the DB query inside it is the real cost." Traces give you the specific path of a specific instance, and they're the signal for cross service causality, a metric sees a symptom per service, a trace sees the causal chain across services. The catch: traces are almost always sampled in production (Level 8), storing every span at scale is too expensive, so you might not have the exact trace you want, only a representative one.

Logs are timestamped records of discrete events, an error, a decision, a payload, carrying the specific detail traces and metrics summarize away. They answer what exactly happened at this moment? A log can carry the actual SQL statement, the raw database error, the exact malformed input, detail that would be a catastrophe as a metric label and only partially expressible as a span attribute. The critical distinction here is structured vs. free text: a free text line  is greppable but not queryable, aggregatable, or joinable; a structured log emits key value fields  that a backend can index and filter like a database. Logs alone fail at scale because of volume and lack of path, without a trace to hand you a specific trace id to filter on, finding the relevant lines among millions is an archaeology project.

Why complementary, not redundant: a metric fires an alert (error rate jumped at 14:03), a trace narrows it to one span (the payments call, gRPC UNAVAILABLE), and correlated logs reveal the specific cause (Stripe returned a 503 rate limit). Each pillar contributes something the others structurally cannot: metrics can't say which request; traces can't hold full error text or resource health detail; logs alone lose the cross service causal path. Before OTel, these lived as three unrelated tools (Prometheus, Jaeger, an ELK stack) each with its own service naming and no shared identity. OTel's contribution is making all three first class signals under one shared data model, every signal carries a Resource (service.name, environment, version) and shares a context model, so a log emitted during an active span automatically inherits that span's trace id. This is what turns three disconnected investigations into one continuous pivot: alert becomes trace becomes log.

Prove it (Handle): A one page three pillars decision card: for three concrete failure scenarios on a real service, name which pillar you'd consult first/second/third and one sentence on what each would tell you.

Level 3, Spans, Traces & Attributes.

Capability: Read the trace data model in detail, spans, their fields, kinds, attributes, and know semantic conventions as the shared cross language vocabulary.

Concepts in this cluster: the span (name, timing, status, kind, attributes); the trace as a tree; semantic conventions as the shared vocabulary.

Teaching.

A span is the atomic unit of a trace: one named, timed operation, handling an HTTP request, running a query, calling a downstream service. Every span carries: a name (should be a low cardinality category like, not the instance, instance names in span names break aggregation and bloat backends); start/end time (giving duration, the basis of the waterfall); status (ok, error, or unset, the default; setting error explicitly with a recorded exception is what makes a trace's failure findable); span kind; attributes; events (timestamped points within the span, most often an exception record); and links (references to causally related spans outside the direct parent child tree, used for fan in, async queues, batch jobs).

Span kind carries real semantic weight, it's a fixed enum with five values that changes how backends interpret and render the span: server (received work from a remote caller, an HTTP handler), client (initiated an outbound call, a DB query, an API call), producer (published to a queue), consumer (processed from a queue, often the root of a new sub trace linked via a span link rather than parent child), and internal (in process work, no network boundary). Backends use kind to draw service maps and compute wire time between a client span and its corresponding server span, mislabeling kind produces phantom services or hides real network hops in a dependency graph.

Attributes are key value pairs describing the work, http.route, db.statement, http.response.status code. Without attributes, a waterfall bar tells you a GET handler took 340ms; with them, it tells you the route, the status code, the table queried, and the row count, turning a trace from something you can only view into something you can query across thousands of instances.

A trace is a tree of spans sharing one 128 bit trace id, linked parent to child via parent span id. The root span (no parent) represents the whole request; each child represents a triggered operation, down through however many services the request touches. Rendered as a trace waterfall, horizontal bars, left edge = start time, width = duration, nesting = parent child, a few rules cover most reading: the wide bar that starts late owns the latency; nesting shows causality (a child can't run longer than its parent in the sync case); gaps between siblings reveal uninstrumented work; overlapping siblings show concurrency (total time bounded by the slower one, not the sum); and a series of short flat spans that each wait on the last often signals connection pool exhaustion or a lock.

Semantic conventions are OTel's answer to a real problem: left alone, four different teams will name "the HTTP status code" four different ways (http.status code, http status, statusCode, response.status), and cross service queries silently die. OTel publishes a standardized dictionary of attribute names and span naming rules covering HTTP, databases, messaging, RPC, and more, so http.request.method means the same thing whether it came from Go, Python, or Java. Conventions carry stability levels, some are locked in stable, some experimental and subject to rename, so part of the craft is checking the current spec rather than copying an old tutorial. The single most common instrumentation mistake is inventing your own attribute name (myHttpMethod) where a convention already exists, it doesn't just look sloppy, it silently cuts your service off from every dashboard, alert, and auto generated service map that expects the standard name.

Prove it (Handle): Annotate one real trace waterfall (or a faithful sketch): label each span's kind, identify the span that owns the latency, and for each span's key attributes note whether they follow OTel semantic conventions or are ad hoc names that should be fixed.

Level 4, Context Propagation.

Capability: Explain how one request stays one trace across process boundaries, and diagnose where traces actually fragment.

Concepts in this cluster: context as the in process carrier; propagation across hops; W3C Trace Context (traceparent/tracestate); baggage; what breaks a trace.

Teaching.

Inside one process, OTel maintains a context: an in process, thread/async local carrier holding the currently active span's trace and span IDs. When you start a new span, the SDK reads the context to find the parent automatically, you never manually thread parent IDs through function calls. It behaves like a stack: pushed on span start, popped on span end.

This works perfectly within one process. The moment you cross a boundary, an HTTP call to another service, a queue publish, spawning async work, the new execution context starts empty. If nothing intervenes, the new context has no knowledge of the trace already in flight, and its tracer mints a brand new trace id. The tree breaks into disconnected fragments. This is context propagation's whole reason for existing: serialize the active context onto the outgoing call ("inject"), and read it back on the receiving side ("extract") so the downstream service continues the same trace.

The standard wire format is W3C Trace Context: the traceparent header, encoding version, trace id, the sender's parent span id, and trace flags (whose only defined bit is the sampling flag, whether this trace was selected for recording, so every service downstream honors the same keep/drop decision rather than each service sampling independently and producing structurally incoherent partial traces). A companion header, tracestate, carries vendor specific metadata alongside it; intermediaries must preserve tracestate even if they don't understand its contents, dropping it while passing traceparent is a common, quietly damaging mistake.

When propagation works, the downstream service's first span becomes a child of the sender's span, and the waterfall shows one continuous tree. When it fails, there's no error, no warning, the downstream tracer just silently starts a new root trace, and the only symptom is traces that look weirdly shallow and services that look disconnected in the dependency map. Understanding where this actually breaks is more valuable than the happy path:
Message queues / async messaging. A queue publish is not an HTTP call auto instrumentation understands by default, there's no standard mechanism carrying traceparent through message metadata unless you put it there explicitly. The producer must inject context into the message headers; the consumer must extract it before processing. Skip either side and the consumer starts a fresh, disconnected trace. Batch jobs add a genuine design decision: one trace per batch, or one per message?, either is fine as long as it's deliberate, not accidental.
Fire and forget calls. If you return to the caller before the downstream work finishes, that downstream span often completes after the parent has already closed, which some backends render as orphaned. The honest fix is a span link rather than forcing a synchronous parent child relationship.
Libraries that rebuild requests. Middleware or proxies that construct a new outgoing request from an incoming one, rather than forwarding it, may copy only headers they recognize, silently dropping traceparent/tracestate if the library predates trace context awareness.
Async/thread pool boundaries inside one process. This is the surprising one: spawning a raw goroutine, thread pool task, or promise chain without explicitly copying context gives that async unit a blank context, any spans created inside it become new root traces, even though logically they're part of the same request, and no network boundary was ever crossed. The fix is always the same: capture context before spawning, restore it inside the async unit, using the SDK's provided propagation utilities.

Baggage is a distinct, related mechanism: it propagates arbitrary application key value pairs (tenant ID, feature flag) alongside trace context across every hop, automatically readable by any downstream service without threading it through function signatures. The caveats are real: every baggage item rides every hop (size and overhead), it reaches untrusted third party systems in your call graph (never put anything sensitive in it), and it is not automatically telemetry, a baggage value only becomes queryable if you explicitly read it from context and record it as a span attribute.

Prove it (Handle): A propagation map for one real request path: draw every hop (sync calls, queues, async boundaries), mark traceparent present/absent per hop, name the single most likely fragmentation point, and write the concrete fix.

Level 5, Instrumentation: Auto vs Manual.

Capability: Choose deliberately between automatic and manual instrumentation, and understand the API/SDK split that makes both safe in shared code.

Concepts in this cluster: zero code/auto instrumentation vs. manual spans; breadth vs. business meaning; the API/SDK split.

Teaching.

Automatic (zero code) instrumentation is an agent or set of instrumentation libraries that hooks known frameworks, web servers, HTTP clients, DB drivers, message libraries, and emits spans for them with little or no code change. In Java, a bytecode rewriting agent attached at JVM startup can cover everything without touching source. In Python, Ruby, Node, you install and register a package at startup. Go, lacking runtime bytecode injection, instruments via compile time wrapping, same effect. The payoff is immediate breadth: a brand new service can go from zero telemetry to fully traced HTTP, DB, and outbound calls in the time it takes to add a dependency.

The ceiling is just as real: the agent only knows what it was programmed to know. It sees that you called the database; it has no idea you were validating cart or that a coupon validation loop silently ran eight times due to a cache miss. Auto only traces can look technically complete, a clean 400ms span with a DB call and an HTTP call underneath, while explaining nothing about why it was slow, because the 200ms lost to business logic is invisible to a library level hook.

Manual instrumentation is where you open spans yourself around business meaningful boundaries: cart.validate, discount.apply, payment.authorize. The name is where business meaning lives, it should read like a line item on a receipt, not a function name in a call stack (OrderService.process couples the trace to your class structure and breaks on every refactor). Attributes are where domain context lives, order.id, discount.code, payment.outcome, the vocabulary that lets a 2 a.m. on call engineer read the story of the request rather than just its I/O. Recording exceptions (recordException) and setting span status to error on failure are equally essential and often forgotten, without them, a trace can show a "successful" span for a request that actually 500'd, directly contradicting what the logs say.

This is a spectrum, not a binary. A thin proxy service might get 90% of its value from auto instrumentation alone. A pricing engine with complex rule cascades gets almost all its value from manual spans, because the meaning lives entirely in business logic auto instrumentation can't see. Most services land in the middle: let auto cover the plumbing, add three to five manual spans at the boundaries where, without them, you genuinely couldn't tell what the system was trying to do.

The API/SDK split is the load bearing architectural decision underneath all of this. The OTel API is a thin, stable surface for creating spans and metrics, it has no opinion about backends, samplers, or exporters, and on its own is essentially a no op. The OTel SDK is the actual configured implementation, the tracer provider, samplers, processors, exporters, wired in once at process startup by the application owner. The payoff: a library author can instrument their code against the API alone, with zero risk of forcing a backend, an exporter, or even any telemetry at all onto whoever imports the library. If the consuming application has configured an SDK, the library's spans flow through it and inherit that app's config; if no SDK is configured, the calls are cheap no ops and nothing breaks. This is what makes "instrument once, decide destination later" real rather than aspirational, and it means shared/internal modules should use only the API surface, never configuring a provider or exporter themselves.

Prove it (Handle): An instrumentation plan for one service: a table of what auto instrumentation covers out of the box, three manual spans at business meaningful boundaries with their attributes, and a note on where the API/SDK split protects shared code consumers.

Level 6, Structured Logging & Correlation IDs.

Capability: Make logs first class and joinable, structured, and correlated to traces via trace id/span id.

Concepts in this cluster: structured vs. free text logs; trace, log correlation via trace id/span id; correlation IDs as fields; the OTel logs bridge.

Teaching.

A free text log  is greppable by a human but structurally useless to a machine, you cannot facet, aggregate, or join on it. The critical failure mode is interpolation: writing glues the variable data into the string, so it exists but isn't accessible as data. Structured logging is one rule applied consistently: emit records as key value fields, with the message as a static category label  and every variable, user ID, amount, reason, in a named field alongside it. Now a backend can filter, group, and aggregate on those fields exactly like a database. Most modern logging libraries (structlog, Logback+JSON, pino, zap/slog) support this natively, adopting it is usually a change in how you call your existing logger, not a rewrite.

The decisive move that makes logs first class under OTel is trace, log correlation: stamping the active trace id and span id onto every log record emitted during a span's execution. Without this, a slow span and your service's log stream are two separate haystacks, you're reduced to filtering logs by a rough timestamp window and hoping, which under concurrent load returns a jumble of interleaved, unrelated requests. With it, you can execute an exact query, "give me all logs where trace id = X and span id = Y", and get back precisely the lines that span produced, nothing more. The reverse pivot works too: from a suspicious log line, follow its trace id straight to the full trace tree. This is the literal mechanism behind "three disconnected tools become one investigation." You don't have to wire this by hand, the logs bridge routes your existing logging framework's output through the OTel pipeline, automatically reading the active span context at emit time and injecting trace id/span id, so you keep writing log statements the same way and the fields simply appear.

Correlation IDs generalize the idea beyond OTel's native trace fields: tenant id, session id, request id, job run id, any identifier that lets you stitch together everything about one customer, session, or job run across services. These must be structured fields, consistently named across every service, or a cross service join silently fails (Team A's user id vs. Team B's userId return results from one service only). Baggage (Level 4) can propagate identifiers like tenant id automatically across hops so a downstream service can add them to its own logs without the caller threading them explicitly, convenient, with the same cost/security caveats as before.

A minimal standard field set every log record should carry: timestamp (UTC, millisecond precision), level, event (a static category string, never interpolated), service.name (matching the OTel Resource attribute, critical for cross signal pivoting), trace id, span id, request id, and relevant domain/tenant IDs. service.name deserves particular weight: when it's consistent across logs, traces, and metrics, a backend can pivot across all three signals for free; when it drifts ( vs order service), that pivot silently breaks. An unstructured, uncorrelated log is, in blunt practical terms, a log you will never find when it matters, the detail exists in storage and is functionally invisible under incident pressure because you can't query for it precisely.

Prove it (Handle): Convert five real free text log statements into structured records, define the standard field set every log should carry (including trace id, span id, and a request/correlation ID), and write a before/after showing one debugging pivot from a span to its correlated logs.

Level 7, The Collector & Exporters.

Capability: Own the telemetry pipeline, the receivers/processors/exporters model, OTLP, and the agent/gateway topology decision.

Concepts in this cluster: the Collector pipeline (receivers/processors/exporters); OTLP; agent vs. gateway topology; exporters as the vendor swap point.

Teaching.

The OpenTelemetry Collector turns OTel from "an SDK in my app" into "a telemetry pipeline I own." It's a standalone process, not a library linked into your app, so it has its own memory, its own retry queue, and absorbs backend outages without your application even noticing. It's built from three stage types wired into named pipelines (one per signal) via a single YAML config: receivers accept telemetry in, natively via OTLP (the OpenTelemetry Protocol, over gRPC or HTTP), but also Prometheus, Jaeger, Zipkin, Fluent Bit, and more, which is what lets you introduce a Collector into an existing mixed format stack and normalize everything into OTel's model before it reaches processing. Processors sit in the middle and transform the stream in a specific, meaningful order: memory limiter first (sheds load rather than OOM crashing), then filtering (drop health check noise before anything downstream wastes work on it), then attribute/resource enrichment and transformation (including PII redaction, hashing or deleting sensitive attribute values), then batch last (accumulating already processed, already redacted records before flushing, batching before filtering means batching data you're about to discard). Exporters send the processed stream out to one or many backends.

Exporters are the vendor swap point, the single seam where vendor neutrality stops being a slogan and becomes operational. Everything upstream (app code, SDK config, receivers, processors) is entirely backend agnostic; only the exporter block knows about your specific backend. Migrating means changing one section of one config file, zero application code changes. This also enables fan out: multiple exporters in one pipeline sending the same data to several destinations simultaneously, which is the mechanism behind zero downtime migrations (dual write to old and new backend, validate, then drop the old exporter) and heterogeneous routing (traces to one tool, metrics to another, logs to a third).

Two deployment topologies, usually combined: the agent pattern runs a Collector close to each application (sidecar or per host daemon), fast local offload over a near free localhost hop, cheap stateless work (basic filtering, batching, injecting local metadata like pod name or region), and access to local context the app itself may not have. Its limitation is that it's isolated: it only sees the spans from its local application, so it structurally cannot make decisions that require seeing an entire trace. The gateway pattern runs a central Collector tier (a small cluster behind a load balancer) receiving from all agents, doing the heavy stateful work: tail sampling (Level 8) requires seeing the whole trace, so all spans of one trace id must land on the same gateway instance via trace ID aware routing; centralized, auditable PII redaction as a single choke point; complex cross service routing; and volume consolidation before expensive export. The combined topology, every app to its local agent, every agent to a gateway cluster, the gateway to backends, is the mature default. The single most common design mistake is trying to run tail sampling at the agent tier: an agent sees only one service's spans, so if a request's error lives on a span at a different service, the agent has no way to know and will make the wrong keep/drop call.

Prove it (Handle): A Collector design sketch for one system: draw the receivers becomes processors becomes exporters pipeline, decide agent vs. gateway (or both) and justify it, mark exactly where batching, PII redaction, and export fan out live, and name the one config change that would migrate you to a new backend.

Level 8, Sampling & Cardinality.

Capability: Reason fluently about the two great cost levers, which traces to keep, and which metric labels to bound, without going blind or bankrupt.

Concepts in this cluster: head vs. tail sampling and their tradeoffs; cardinality as series explosion; spotting and defusing a cardinality bomb.

Teaching.

Full fidelity telemetry at real scale is unaffordable, so you have two cost levers: sampling (keep fewer traces) and cardinality control (keep fewer distinct metric series). Get either wrong and you either bankrupt yourself or go blind exactly when you need to see.

Head sampling decides whether to keep a trace at its very start, before anything has happened, encoded as a single bit in the traceparent sampling flag that every downstream service respects, so the whole trace agrees on keep or drop rather than fragmenting inconsistently. It's cheap, stateless, and requires no infrastructure beyond the SDK. Its fatal flaw is that it decides blind: a trace destined for a 500 error or a ten second timeout is, at creation time, statistically indistinguishable from one that will succeed in 50ms. At a 10% sampling rate, roughly 90% of your error traces are gone before anyone knew they'd be errors.

Tail sampling flips the order: buffer every span of a trace until it completes (or times out), then decide based on what actually happened, keep everything that errored, keep everything that exceeded a latency threshold, sample down only the boring successes. The signal preservation is dramatically better: the traces you keep are exactly the ones you'll want during an incident. The cost is real infrastructure complexity, it requires a stateful gateway Collector where every span of a given trace is routed to the same instance (via trace ID consistent hashing/routing), and enough memory to buffer in flight traces. Head and tail sampling are not mutually exclusive: a common production pattern head samples genuinely low value traffic (health checks) at the SDK, then routes everything else to a tail sampling gateway for the real decision.

Cardinality is a structurally different cost trap. A metric isn't one number, it's identified by its name plus every attribute value combination, and each unique combination is a separately stored, separately indexed time series. A counter with a region label (a handful of values) is fine. The same counter with user id added is a catastrophe: a million users means a million series, overnight, exploding storage, slowing every query, and sometimes saturating the backend outright, a cardinality bomb. The tell is simple: if the set of possible values for a label is unbounded or grows with traffic, it's high cardinality. Common offenders: user/session/request identifiers, raw URLs with embedded IDs ( instead of the templated ), raw error message text, and anything with sub second timestamp granularity.

None of that data is meaningless, you genuinely want to know which user had a slow request. The point is that metrics is structurally the wrong place to ask that question. A span attribute or a structured log field with a unique value per request costs almost nothing (one field on one record, found via index/filter scan, not a stored series). The fix is one of two things: bound the label (route template instead of raw path, error class instead of raw message), or move it to traces/logs, where high cardinality is cheap and expected. Practically: metrics carry stable, low cardinality, alertable signals; traces and logs carry the unbounded, per request detail you use for investigation, this is not a limitation, it's the architecture working as designed.

Prove it (Handle): A sampling and cardinality decision doc for one service: choose head vs. tail sampling (or both) with a rule that always keeps errors and slow traces, then audit your metric labels and flag every high cardinality bomb with a concrete fix (bound it, or move it to traces/logs).

Level 9, From Telemetry to Answers.

Capability: Close the loop from signal to decision, instrument backward from the questions you'll need to answer, and run a real cross signal investigation fluently.

Concepts in this cluster: instrumenting toward questions; SLI/SLO/error budget/burn rate; RED and USE; cross signal investigation.

Teaching.

The expert inversion: instead of instrumenting whatever is easy (auto instrumentation defaults, whatever the last engineer wired up) and hoping dashboards fall out, you start from the specific questions you'll need to answer under pressure, is the service failing users right now, and how badly? which operation is slow? what exact error, on what input?, and instrument backward from them. Every span, metric, and log field should map to at least one such question; anything that doesn't is decoration you're paying for.

The formal version of "is it working?" is a Service Level Indicator: a precise ratio. Valid defines the denominator (which requests count as attempts, excluding health checks and synthetic probes). Good defines the numerator (success by the user's definition, critically including a latency threshold, not just non error status; a 200 after 30 seconds is not a good event, and an SLI that ignores this can be green while users stare at a spinner). Common shapes: availability SLIs, latency SLIs (often at multiple percentiles), quality SLIs (correct/complete response, not just non error), and freshness SLIs (data staleness).

An SLO is a target for that SLI over a rolling window, e.g., 99.9% over 30 days, and it encodes a real business decision about acceptable failure. Too tight an SLO for your actual infrastructure produces a budget that's always exhausted, which produces a team permanently in incident mode, which makes the number meaningless. The SLO implies an error budget: the complement of the target over the window (99.9%/30 days ≈ 43 minutes of allowed failure), a spendable resource, not just a compliance number: a full budget means you can ship riskier changes; a nearly empty one means slow down. Burn rate is the ratio of your current error rate to the rate that would exactly exhaust the budget by window's end, burn rate 1 means "spending exactly on pace," burn rate 10 means "gone in a tenth of the window." This is the bridge from raw metric jitter (meaningless) to an alertable signal (meaningful): you don't page on "CPU over 80%," you page on budget consumption, because that ties the alert directly to user visible harm rather than an arbitrary internal threshold.

Fast burn / slow burn is the standard two tier alert structure: fast burn evaluates over a short window (minutes) at a high burn rate multiplier (e.g., 14x, exhausts the budget in about an hour) and pages someone immediately, it catches acute outages. Slow burn evaluates over a longer window (hours) at a lower multiplier (e.g., 3x, exhausts the budget in days) and files a ticket rather than waking anyone, it catches a quiet sustained bleed that never crosses a single sharp threshold. Neither alert names a cause; both say the same thing, "the user experience is degrading at a rate that consumes budget", which reframes the investigation as starting fresh from the user's perspective, not from a pre guessed symptom.

Two complementary frameworks tell you what to measure before you can define an SLI: RED (Rate, Errors, Duration) for request driven services, throughput, error fraction, latency distribution, deliberately narrow, because internal resource metrics (CPU, memory) don't matter if the service is meeting its latency SLO regardless of how busy it looks. USE (Utilization, Saturation, Errors) for resources the service depends on, connection pools, queues, CPU, where saturation (work piling up) is often the leading indicator that appears before errors do. Apply RED to what serves users; apply USE to what those services consume.

The payoff is the cross signal investigation: an SLO/burn rate alert fires (something's wrong, and it matters); you pivot to metrics broken down by an attribute like http.route to scope which endpoint; you pivot to traces filtered to that route and to find the wide bar that owns the latency and its status code attribute; you copy that span's trace id and pivot to correlated logs to get the exact exception and triggering input; you check the failing dependency's own RED/USE metrics to find the root cause (e.g., a connection pool at 97% utilization, saturated, since before the alert even fired). This entire chain only works because every lower rung was done correctly: propagation (L4) kept the trace whole across every hop; instrumentation (L5) put meaningful, convention following attributes on the right spans; structured logging (L6) stamped trace id onto every record; tail sampling (L8) kept the error trace instead of discarding it blind. The final discipline at this level is pruning: for every signal you emit, you should be able to name a specific on call scenario where you'd need it, if you can't, it's cost without payoff.

Prove it (Handle): Define one real SLI (good÷valid ratio) and SLO for a service, specify fast burn and slow burn alerts with justified windows, classify the service's key signals under RED or USE, and write a worked cross signal investigation: alert becomes trace becomes correlated log becomes root cause.

Level 10, Observability Architecture & Governance.

Capability: Architect and govern telemetry for an entire fleet, where the dominant problem is consistency, not any single service's instrumentation.

Concepts in this cluster: fleet wide resource and semantic convention contract; Collector topology; sampling and cardinality policy; the cost model; vendor neutrality as strategy; the decision record.

Teaching.

At fleet scale the problem stops being "is this one service well instrumented" and becomes "does everyone's telemetry speak the same language", because correlation across teams only works if everyone agrees on vocabulary. Ten thousand houses built by different crews with no agreed street names is a city where the dispatcher can't find the fire; ten services with different attribute names for the same concept is telemetry that can't be joined during a cross service incident.

The fleet wide resource model is the coordinate system: every signal from every service must be tagged with service.name (the canonical, human meaningful name, not a hostname or container ID; the primary join key across signals), deployment.environment, service.version (what lets you correlate a latency spike to a specific release), and ownership metadata. This is governance, not engineering, a Collector processor can enrich missing fields from Kubernetes metadata, but the authoritative service.name must be set correctly at the SDK level, or enrichment can't save you from an orphaned "unknown" stream nobody can route to a team.

The semantic convention contract extends OTel's built in conventions (Level 3) into a fleet wide enforced agreement: which conventions are required, which org specific attributes exist and under what exact names and cardinality rules, which patterns are forbidden (raw user IDs, request UUIDs, full parameterized SQL as attributes), and, critically, how it's enforced (a CI linter that fails builds, a Collector processor that drops/hashes violations, or both). A contract that lives only as a wiki page is a wishlist; a contract enforced in the pipeline is what actually keeps http.route joinable between Team A and Team B six months after everyone forgot the page existed.

Collector topology at fleet scale is the canonical two tier pattern made explicit and governed: the agent tier (one per host/pod) receives locally, adds local context, batches, and does zero stateful work, no tail sampling, because it structurally cannot see a whole trace. The gateway tier (a load balanced cluster, never a single instance) does everything stateful: tail sampling with trace ID aware routing so all of one trace's spans land on the same replica, centralized PII redaction as a single auditable choke point, fan out to multiple backends, and cross team routing. Every rule that lives in the Collector config is a rule enforced consistently without depending on every team to implement it correctly themselves, that's the actual governance dividend.

Sampling and cardinality become policy, not per team choice. The tail sampling rule set is authoritative and lives in the gateway config, versioned and reviewed like application code: always keep errored traces, always keep traces past a latency threshold tied to your SLOs, probabilistically sample the rest at a rate driven by your cost model, keep a small always on baseline for comparison. Cardinality budgets are a governed ceiling, a fleet wide total series count, divided into a per service allotment, enforced by gateway processors that reject or hash offending labels, with new metrics reviewed before they ship rather than discovered on a bill.

The cost model is volume no cardinality no retention: volume (events/sec, scaling with traffic and sampling rate), cardinality (unique series for metrics; average attribute richness for traces/logs), and retention (each day kept multiplies storage cost). The model's use isn't a precise dollar prediction, pricing shifts, always verify current figures against the vendor, it's for reasoning about tradeoffs: halving your "boring success" sample rate cuts trace volume nearly in half; quartering metric cardinality cuts metrics cost roughly proportionally; shortening log retention cuts storage cost linearly, at the price of a narrower forensic window. Every one of these is really the same question in disguise: which questions do we need to keep answerable, and what does it cost to keep them so?

Vendor neutrality as strategic asset means enforcing, architecturally, that no service ever writes directly to a vendor specific endpoint or imports a vendor's proprietary SDK, every SDK speaks OTLP to the local agent, the vendor lives exclusively in the gateway's exporter config. Organizations that did this treat a backend migration as a weekend of configuration (add the new exporter, dual write, validate parity, remove the old one) with zero code touched. Organizations that didn't treat the same migration as a multi quarter project across every repository.

The deliverable of mastery is a decision record, not an abstract design doc, but a set of specific, justified choices, each answered against two questions: which questions does this choice keep answerable, and what does it cost to keep them so? If you can't answer a sampling policy or a cardinality budget in those terms, it's a cargo culted number, not a decision. The record is a living document, reviewed on a cadence (at minimum annually, or whenever traffic doubles, a new signal appears, or an incident reveals a coverage gap it should have caught), and this rung depends on everything below it: you can't govern cardinality without the data model (L3), can't design a topology without propagation (L4) and sampling (L8), can't justify a contract without knowing what makes telemetry into answers (L9). A master can take an organization from "three disconnected tools, an exploding bill, and dashboards nobody trusts" to a correlated, governed, portable, affordable observability practice, and defend every tradeoff in exactly those terms.

Prove it (Handle): An observability architecture decision record for a multi service system: the resource/semantic convention contract, the Collector topology with per stage responsibilities, the sampling and cardinality budget policy, a volume no cardinality no retention cost estimate (with "verify against current backend pricing" callouts), and a paragraph on how vendor neutrality lets you migrate backends without re instrumenting, each choice justified by the questions it keeps answerable.

Glossary.
Agent (deployment pattern), A Collector running close to an app (sidecar/per host daemon) for fast local offload and enrichment before data travels further.
API/SDK split, OTel's separation of the programming surface (API, depended on by code/libraries) from the runtime implementation (SDK, configured once at app startup); lets libraries be instrumented without imposing a backend on consumers.
Automatic (zero code) instrumentation, Agent/libraries that patch known frameworks and clients to emit spans with little or no code change; broad but blind to business logic.
Baggage, Propagation mechanism for arbitrary application key value pairs (tenant ID, feature flag) alongside trace context; readable by every hop, so never sensitive, and not automatically telemetry unless explicitly recorded as an attribute.
Burn rate, Speed of error budget consumption; 1x = exactly on pace, 10x = budget gone 10x faster than planned.
Cardinality, Number of distinct time series a metric generates from unique attribute value combinations; the primary cost/scale driver for metrics.
Cardinality bomb, An unbounded or per request metric label (user ID, UUID, raw URL) that explodes series count; fix by bounding the label or moving the value to traces/logs.
Cardinality budget, A governed ceiling on unique time series per metric/team, enforced by pipeline processors rather than discovered on a bill.
Collector (see OpenTelemetry Collector)
Context, In process carrier of the active span's trace/span IDs so new spans auto attach to the right parent.
Context propagation, Serializing context across a network/async boundary so a downstream service continues the same trace instead of starting a new one; the most common cause of broken traces is a missed propagation point.
Correlation ID, A stable identifier (request/session/tenant ID) stamped as a structured field across signals to stitch together everything about one request or customer.
Cost model (volume no cardinality no retention), The three levers determining observability cost.
Cross signal investigation, The practiced workflow: metric/SLO alert becomes trace showing where becomes correlated logs showing why.
Decision record, A written justification of an observability architecture choice in terms of which questions stay answerable and what they cost.
Error budget, Total allowed failure implied by an SLO, the complement of the target over the window.
Exporter, Final Collector/SDK stage sending telemetry to one or more backends; the seam where vendors are swapped or fanned out.
Fast burn / slow burn alert, Two tier SLO alerting: fast burn pages on rapid budget consumption (acute), slow burn tickets on sustained quiet degradation.
Free text log, A human readable log line with variable data embedded in the string; greppable but not reliably queryable or joinable.
Gateway (deployment pattern), A central Collector tier doing stateful/expensive work (tail sampling, org wide policy, routing) that requires seeing the whole trace or fleet.
Head sampling, Keep/drop decided at trace start, before the outcome is known; cheap and stateless, but blind to errors and slow outliers.
Instrumentation, The act of adding code/agents that make a system emit telemetry.
Log, A timestamped record of a discrete event, carrying the specific detail metrics and traces summarize away.
Logs bridge, OTel's mechanism for routing an existing logging framework's output through the OTel pipeline, auto injecting trace context without rewriting log statements.
Manual instrumentation, Developer written spans, attributes, and exception recording around business logic the auto layer can't see.
Metric, A cheap, pre aggregated number tracked over time; answers "is something wrong, and roughly how wrong?"
Monitoring, Watching a predefined set of known failure modes and alerting on thresholds; cannot help with a failure mode you didn't anticipate.
Observability, The property of asking new, unanticipated questions about a system purely from data it already emits, without shipping new code.
OpenTelemetry (OTel), The CNCF open, vendor neutral standard, data model, API, SDK, wire protocol, and Collector for producing and shipping telemetry.
OTel API, The thin, stable programming surface for creating spans/metrics; a no op until an SDK is registered.
OTel SDK, The concrete, configured implementation of the API (samplers, processors, exporters), registered once at startup.
OTLP (OpenTelemetry Protocol), The canonical wire protocol for OTel telemetry between SDKs, Collectors, and backends.
parent span id, Field identifying which span called this one, forming the trace tree; the root span has none.
Processor, Middle Collector/SDK stage that transforms the stream in flight: batching, filtering, enriching, redacting, sampling.
Receiver, Ingestion stage of a Collector, listening for telemetry over OTLP and other protocols.
RED method, Rate, Errors, Duration, the three measurements for request driven services.
Resource, Attributes describing the entity producing telemetry (service.name, version, environment, host), attached to every signal.
Sampling, Recording only a representative subset of traces to control volume and cost.
Sampling flag, The bit in traceparent signaling whether a trace was selected for recording; all services in the chain respect it.
Semantic conventions, OTel's standardized dictionary of attribute names and span naming rules for portability across languages and vendors.
Semantic convention contract, A fleet wide enforced agreement that every team's instrumentation follows the same attribute names.
Service.name, The resource attribute identifying the emitting service; the primary key for cross signal correlation.
Signal, OTel's term for a telemetry category: logs, metrics, or traces.
SLI (Service Level Indicator), A precise signal, typically good events ÷ valid events, reflecting user experience.
SLO (Service Level Objective), The agreed target value for an SLI over a rolling window.
Span, The atomic unit of a trace: one named, timed operation with start/end time, status, kind, and attributes.
Span attributes, Key value pairs on a span describing the work performed.
Span kind, A span's role: SERVER, CLIENT, PRODUCER/CONSUMER, or INTERNAL.
Span status, A span's outcome: UNSET (default), OK, or ERROR.
Structured logging, Emitting logs as key value/JSON fields with variable data in named fields, not interpolated into the message.
Tail sampling, Buffering a full trace, then deciding keep/drop based on actual outcome (errors, slow outliers kept); requires a stateful gateway.
Telemetry, All data a running system emits about its own behavior: logs, metrics, traces.
Three pillars, Logs, metrics, traces, the three shapes of observability data.
Time series, A single named stream of metric values identified by one unique attribute value combination.
Trace, The complete record of one request's journey, as a tree of spans sharing one trace id.
trace id, The identifier shared by every span in a trace; the join key for the tree and for correlated logs.
Trace waterfall, The visualization of a trace as nested time bars; the wide, late starting bar owns the latency.
Trace, log correlation, Stamping trace id/span id onto every log record to enable pivoting between a span and its exact logs.
traceparent, The primary W3C Trace Context header: version, trace id, parent span id, sampling flags.
tracestate, Companion W3C header carrying vendor specific state alongside traceparent; must be preserved even if unrecognized.
USE method, Utilization, Saturation, Errors, the three measurements for resource health (queues, CPU, pools).
Vendor neutrality, OTel's property of letting you instrument once and route to (or switch) any compliant backend without touching instrumentation.
W3C Trace Context, The IETF standardized header spec (traceparent/tracestate) for propagating trace context across a network hop.

OpenTelemetry's spec, component maturity, and vendor pricing all change, verify current stability levels and cost figures against opentelemetry.io/docs before committing to an architecture.


Part 5. Why Observability Exists.

Rung 1, Why Observability Exists.
The 3 a.m. problem: Monitoring tells you that something is wrong; observability lets you figure out why, from data the system was already emitting before you ever knew you'd need it.

Tier: Beginner Lesson handle: A one page memo defining monitoring vs. observability with one example each from a system you know, explaining why OTel sits beneath the product rather than competing, and naming the first service you'd instrument and the first question you'd want it to answer.

Intuition.

Picture the dashboard of a car built in the 1980s. There is a fuel gauge, a temperature gauge, a speedometer, an oil pressure light, and a battery warning light. The engineers who designed that dashboard decided in advance which things could go wrong and built a fixed sensor for each one. When the oil pressure drops below a threshold, the red light comes on. When the coolant overheats, the needle swings into the red zone. These gauges are useful. They have saved countless engines. But they are a closed system: they can only answer questions the designers thought to ask.

Now picture bringing that same car to a skilled mechanic. She plugs a diagnostic tool into the OBD port under the dashboard, and suddenly the car is describing itself. Fuel trim on bank two is running rich. The idle air control valve is sticking. Knock sensor events spiked for three seconds at exactly 2,400 RPM when you loaded the AC compressor. None of this was on the dashboard. The mechanic did not add new sensors before she started asking questions. The data was already flowing inside the car's computer, she just needed a way to query it.

That distinction is the entire lesson. The dashboard is monitoring. The diagnostic port is observability.

Now translate this to software. At 3 a.m., your phone goes off. "Checkout is slow." You open your dashboards and see. nothing obviously wrong. CPU is fine. Database connections are within normal range. The health check is green. Error rate looks normal. But the page is slow. You have a dashboard full of gauges, and none of them is pointing at the problem. So you do the thing engineers have been doing for decades: you ssh into the box, tail the logs, add some timing statements, and deploy a hotfix that just adds instrumentation, so that the next time this happens you might actually see it. You have just confirmed that you have monitoring, not observability. The moment you need the data is precisely the moment you cannot go get it.

Observability means that when a user says "it's slow," you can open your tooling and start asking: which endpoint? Which tenant? Which downstream dependency? Did this correlate with a deploy that went out forty minutes ago? You are exploring a space of possible causes, and the system's own data is answering each question. No new deploy. No additional logging. No guessing.

That is what this whole ladder is about building.

What's actually happening.

Monitoring: a fixed list of known failure modes.

Monitoring is a practice as old as operations itself. You identify the things that can go wrong, disk fills up, CPU spikes, a process crashes, a heartbeat stops, and you instrument exactly those things. You set a threshold. When the threshold is crossed, you get paged. You fix the thing.

This model works well for the failure modes you know. It is cheap, it is fast, and it scales easily because the number of things you are watching is bounded and predetermined. A well run monitoring setup is genuinely valuable. It will catch the disk full incident before the database crashes. It will catch the CPU saturation before the web server starts dropping connections. Do not throw this away.

The limitation is the word "known." Monitoring is a closed world assumption: you enumerate the things that can go wrong, and you watch those things. When a new category of failure emerges, a slow downstream dependency that does not cross any CPU or memory threshold, a particular subset of users experiencing high latency because of how their account data is sharded, a race condition that only manifests under a specific combination of request patterns, monitoring has no sensor for it. You get a ticket that says "some users are complaining it's slow" and nothing in your dashboards moves.

Observability: asking new questions from existing data.

Observability is a property of a system, not a product you buy. A system is observable if you can understand its internal state by examining its external outputs. The classic formulation comes from control theory, but the engineering version is practical: an observable system lets you ask questions you didn't know you'd need to ask, without shipping new code to answer them.

The decisive test is blunt: when a user says "it's slow," can you find out why, which endpoint, which dependency, which tenant, which deploy, purely from data you already have? If the answer is yes, your system has observability in that dimension. If the answer is "I need to add some logging first and redeploy," that's monitoring with gaps.

Notice that observability does not require you to have asked the question before. A monitoring system answers: "Is the thing I already thought to measure above the threshold I already set?" An observable system answers: "What is going on?" Those are fundamentally different questions, and they require fundamentally different data.

Telemetry: a system describing itself.

The word telemetry comes from the Greek for "measuring at a distance." In the software context it means all the data a running system emits about its own behavior: when requests come in, how long they take, whether they succeed, what code paths they execute, what external calls they make, what errors they encounter, how much memory they consume. This data is the raw material of both monitoring and observability. The difference is in how richly and flexibly you collect it, and whether you can query it freely after the fact.

Instrumentation is the act of making a system emit telemetry. Some instrumentation is automatic: a web framework may already log every request with its status code and latency. Some is manual: a developer writes code that records the business level outcome of an operation ("this request was for a premium tier customer and it involved three external API calls"). Both matter. The automatic layer gives you coverage across known patterns. The manual layer gives you the business meaningful detail that no framework can know.

The most important thing to understand about instrumentation is timing. The moment you need observability data is an incident. That moment is too late to add instrumentation, wait for a deploy, and get the data. You instrument before you need it, precisely because you do not know in advance what questions you will need to ask. This is the key mindset shift from monitoring to observability: you are not building a set of specific gauges for known problems. You are making your system describable, so that any future question has a chance of being answerable.

Three shapes of telemetry.

Before going further, it helps to name the three forms that telemetry takes, because they each answer a different kind of question. These are called the three pillars or, in OTel's terminology, the three signals.

Metrics are cheap, pre aggregated numbers tracked over time: request rate, error rate, latency percentiles, queue depth, memory usage. They are good for answering "is something wrong right now, and is it getting better or worse?" They are the foundation of alerting and dashboards. Their weakness is that aggregation destroys detail, a metric that says your p99 latency is 800ms cannot tell you which requests those were or why.

Traces record the journey of a single request across every service and operation it touched. A trace is made of spans, where each span is one named unit of work (handling an HTTP request, querying a database, calling an external API). Traces answer "where in the system did this request spend its time?" They are the observability signal that turns "checkout is slow" into "the slow part is the call to the payment provider service, specifically the fraud check step, and it's only slow for requests over $500."

Logs are timestamped records of discrete events: an error was thrown, a decision was made, a retry happened, a payload was received. Logs carry the specific detail that traces and metrics summarize away. They answer "what exactly happened at this moment in this execution path?"

All three signals together, correlated under a shared data model, are what makes the 3 a.m. question answerable. The metric fires the alert. The trace shows you where in the system to look. The logs show you exactly what happened there. That chain, alert to trace to logs, is the full story of why observability requires all three, not just one. Rung 2 goes deep on this.

OpenTelemetry: the vendor neutral layer beneath the products.

Now we can introduce OpenTelemetry clearly, because the concept is simple once you have the above.

OpenTelemetry (universally abbreviated OTel) is an open standard, a data model, and a collection of SDKs, APIs, and tools for producing telemetry. It is a project under the Cloud Native Computing Foundation. Its defining move is decoupling: OTel separates the act of generating telemetry from the act of storing, querying, and visualizing it.

Before OTel, if you wanted telemetry in a product like Datadog or New Relic, you installed that vendor's proprietary agent in your code. The agent was both the thing that made your code emit telemetry and the thing that sent it to that vendor's backend. The two concerns were welded together. If you decided to switch vendors, you had to rip out all the instrumentation code and replace it. This was genuinely painful, and it gave vendors enormous leverage. Companies tolerated it because there was no alternative.

OTel is the alternative. When you instrument your code against OTel, you are writing against an open standard that any backend can receive. OTel produces telemetry in a standard format (using the OpenTelemetry Protocol, OTLP) that is understood by Datadog, New Relic, Grafana, Honeycomb, Jaeger, Zipkin, and a growing list of others. Those products compete on their query engines, their UIs, their alerting, their pricing, and their support, not on owning your instrumentation code.

This is why OTel is described as the layer beneath those products. It is not a competitor to Sentry or New Relic. It is the thing that generates the data that those products consume. Think of it this way: JPEG is a standard for encoding images. Adobe Photoshop, GIMP, and Preview all open JPEGs. You do not pick JPEG instead of Photoshop, you pick Photoshop (or any other viewer) and they all speak JPEG. OTel is the JPEG of telemetry.

Why portability matters in practice.

The business argument for portability is straightforward: vendor relationships change. Pricing changes. Features that matter to you get deprecated. Acquisitions happen. If your instrumentation is proprietary, switching backends means a significant engineering project, sometimes months of work across many codebases. Teams avoid it even when the current vendor is not serving them well, because the switching cost is too high.

With OTel, the switching cost is a configuration change. Your application code does not change at all. You change where the Collector sends data, and you are pointed at a new backend. This is not a theoretical benefit, it is a concrete negotiating position with every vendor you work with.

There is also a practical argument at the team level. When you hire engineers from different backgrounds, everyone already knows OTel. The instrumentation code looks the same whether the signals are going to Honeycomb or Datadog or a self hosted Prometheus and Jaeger stack. You are investing in a skill and a codebase that is portable across jobs and employers, not just across vendor backends.

The spectrum from proprietary to OTel native.

In practice, teams exist on a spectrum. On one end is the fully proprietary setup: a vendor agent installed alongside your application, doing its own auto instrumentation, sending data in its own proprietary format to its own backend. This is the path of least initial resistance. On the other end is the fully OTel native setup: OTel SDKs in every service, an OTel Collector handling the pipeline, OTLP to the backend of your choice.

Most real organizations are somewhere in the middle: they have some legacy services with proprietary agents, some new services instrumented with OTel SDKs, and they are incrementally migrating. OTel is designed to work alongside existing systems. The Collector can receive data in many formats (not just OTLP) and export to many destinations simultaneously. You do not have to do a big bang migration. You can instrument new services in OTel and let the old proprietary agents run on legacy services until it makes sense to replace them.

The workflow (copy this).

This is the exercise that anchors Rung 1. Do it for one service you actually work on or know well.
Name the service. Pick one. A web API, a background worker, a database proxy, anything that processes requests or does work on behalf of users.
List the known failure modes. Write down five to ten things that can go wrong with this service that you already monitor or could monitor with a threshold. Examples: disk fills up, memory exceeds limit, health check fails, error rate exceeds 1%, response time exceeds 500ms. These are your monitoring coverage.
List the open ended questions. Now write down five to ten questions you might need to answer about this service during an incident that your current monitoring cannot answer. Examples: which specific API endpoint is the slowest right now? Which downstream service is causing most of the latency? Are any particular tenants or users experiencing disproportionate errors? Did this correlate with the deploy that went out an hour ago? These are your observability gap.
Assess the gap. For each question in step 3, ask: if a user complained right now, could you answer this from data you already have? Mark each one yes or no. The "no" answers are the gap.
Name the first service you'd instrument. Based on this exercise, pick the single service where the observability gap is most costly, highest traffic, most user facing, most complex dependencies. This is your starting point.
Write down the first question you'd want it to answer. One specific, answerable question: "Which endpoint is responsible for our p95 latency?" or "When a payment fails, which step in the flow is the one that actually errors?" This question becomes your success criterion for early instrumentation.

Produce the artifact.

Write a one page memo. It does not have to be long. It just has to be concrete and honest.

Fill this in for the service you chose in the workflow steps. Do not leave the brackets as placeholders, write real answers, even if they are rough. The value is in the concreteness.

Pitfalls.

Pitfall 1: "We have dashboards" means we have observability.
The tell: every dashboard panel was created before an incident. All panels are threshold based. You cannot filter or pivot, you can only look at what was pre built.
Fix: ask whether your dashboards let you ask a new question right now, or only confirm what you already expected. Dashboards are a UI on top of data. The question is whether the underlying data supports freeform investigation.

Pitfall 2: Instrumenting after the incident.
The tell: every new logging or metrics addition in your codebase was added in the commit right after an incident post mortem.
Fix: instrument before incidents by thinking about what questions you'd want to ask, not what questions you're currently asking. The hardest part of this mindset shift is that the value is invisible until the moment you need it.

Pitfall 3: Treating OTel as a competitor to the backend product.
The tell: you evaluate "OTel vs. Datadog" as if they are alternatives. You pick Datadog and consider the OTel question closed.
Fix: understand the layer model. OTel is how your code generates and exports telemetry. Datadog (or any other backend) is where that telemetry lands. You can use both simultaneously. The choice is whether your code speaks OTel to the Collector (portable) or speaks a proprietary protocol to a vendor agent (locked in).

Pitfall 4: Thinking observability means more logs.
The tell: "we need better observability" is interpreted as "add more log.info calls." The logs are unstructured strings. No trace context. No consistent field names.
Fix: logs are one of three signals, and unstructured logs are the hardest to query. Observability is about structured, correlated, queryable data across all three signals, not volume of text output. More logs that you cannot filter, aggregate, or join to a trace are noise, not observability.

Pitfall 5: Instrumenting everything blindly.
The tell: a team decides to "add OTel to everything this sprint" with no prioritization. They instrument fifteen services, capture enormous data volumes, incur large costs, and still cannot answer the questions that matter most because they never defined what those questions were.
Fix: start from the questions (step 3 and 6 of the workflow). Instrument the highest value service first. Define success as "I can now answer question X." Expand from there.

Pitfall 6: Assuming observability is a one time project.
The tell: "we set up observability last year." The setup was a vendor agent installation. No one has added manual instrumentation since. Business logic has changed significantly. New services were added without instrumentation.
Fix: observability is an ongoing practice, not a one time setup. Telemetry rots as code changes. New services need instrumentation. New questions emerge that require new attributes. Build instrumentation review into your engineering process.

Terms used.
Observability, the property of being able to ask new, unanticipated questions about a system purely from the data it already emits, without shipping new code to investigate.
Monitoring, watching a fixed, predefined set of known failure modes (disk, CPU, heartbeat) and alerting when one crosses a threshold; narrower than observability.
Telemetry, the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.
Instrumentation, the act of adding code or agents that make a system emit telemetry.
OpenTelemetry (OTel), the open, vendor neutral standard, data model, and toolkit for producing telemetry, decoupling generation from the backend destination.
Signal, OTel's term for a category of telemetry (logs, metrics, traces) treated as first class under a shared data model.
Three pillars, the three shapes of telemetry: metrics (is something wrong?), traces (where?), and logs (what exactly?).
Metric, a cheap, pre aggregated number tracked over time (count, rate, latency percentile, queue depth); what you alert on and dashboard.
Trace, the record of a single request's journey across every service and operation it touched, represented as a tree of spans.
Log, a timestamped record of a discrete event (error, decision, payload), carrying the specific detail metrics and traces summarize away.
Span, the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.
OTLP, the OpenTelemetry Protocol, the native wire protocol for transmitting OTel telemetry between SDKs, Collectors, and backends.
Vendor neutrality, OTel's property of letting you instrument once against the standard and route telemetry to any backend, enabling migration without re instrumenting.

Going deeper.

Read: The original Charity Majors / Cindy Sridharan writing on observability driven development is worth reading in full. The central argument, that you should be able to debug production by querying it, not by reproducing locally, is the philosophical foundation of everything OTel builds on.

Practice: Fill in the artifact memo above for a real service. The exercise of writing down the gap between what you can answer today and what you want to be able to answer is more valuable than it sounds. It converts an abstract concept ("we need better observability") into a concrete engineering target.

Practice: Look at your current monitoring setup and ask: if I received a ticket right now saying "users say it's slow," what is the first thing I open? Can I filter by endpoint, tenant, or deploy from that screen? Can I see which downstream service is involved? Characterize what you can and cannot answer. That characterization is the gap you are going to close over the next nine rungs.

Bridge to Rung 2: Now that you understand why observability exists and what telemetry is, the next question is: what shape should that telemetry take? The three pillars, metrics, traces, and logs, each answer a different kind of question, and they are most powerful when they share a common data model so you can move between them during an investigation. Rung 2 builds out exactly that: what each signal is good at, where each one falls short alone, and how the three work together under OTel's unified model to turn an alert into a root cause.


Part 6. The Three Pillars.

The Three Pillars.
Three questions, three shapes of data: metrics ask is something wrong, traces ask where, logs ask what exactly, and you need all three to diagnose a real incident without guessing.

Tier: Beginner Lesson handle: A one page three pillars decision card for a real service: for three concrete failure scenarios, write which pillar you'd consult first/second/third and one sentence on what each would tell you.

Intuition.

Picture a hospital's emergency department at two in the morning.

Above the nursing station hangs a wall of monitors, one per bed. Each screen shows the same five numbers cycling in real time: heart rate, blood pressure, oxygen saturation, respiratory rate, temperature. The nurses are not reading those screens the way you read a book. They are watching for the alarm. The moment a number strays outside its range, a color changes and a sound fires. That alarm is the beginning of a question, not the answer to one. It says: something is wrong with bed fourteen. It does not say what or why.

That wall of monitors is metrics. Pre aggregated numbers, cheap to compute and store, sampled on a clock, designed entirely for the question: is something wrong, and roughly how bad is it? You can glance across a hundred beds in two seconds. You can set thresholds. You can trend them over days. But if bed fourteen's oxygen saturation drops to 84%, the monitor does not tell you whether the patient pulled out the sensor, whether a pulmonary embolism is forming, or whether someone gave a contraindicated drug forty minutes ago. The number is a signal flare, not a diagnosis.

So the attending physician does something different. She pulls up the patient journey log, not a single number but a timeline of every department the patient moved through since admission. Triage at 22:10. Imaging at 22:45. The radiologist's reading came back at 23:12. Transport to ward at 23:40. A medication was administered at 01:15. The oxygen started dropping at 01:50. Now the physician can see the path. She can see that the drop happened thirty five minutes after the medication, and that the medication came from pharmacy after a handoff between two nurses. The path shows her where in the sequence something went wrong. It does not yet tell her what the error was.

That patient journey log is traces. A record of one unit of work, one patient encounter, moving through every service and operation it touched, with a timestamp at each hop. Not an aggregate. Not a number. A specific path for a specific instance.

Finally, the physician opens the physical chart on the bedside table. There she finds the nurse's notes: "Patient reported dizziness at 01:20. Administered 10mg X as ordered. Patient allergic to X, allergy flagged in EHR but not surfaced at administration screen. O2 began declining at 01:47." The chart has the exact detail: the allergy, the failure mode in the software interface, the precise sequence of cause and effect. No aggregation. No sampling. The raw event as it happened, in full prose, with specifics.

That chart is logs. Timestamped discrete event records, carrying the specific detail that metrics and traces summarize away.

You need all three. The monitor told you something is wrong. The journey log told you where in the sequence to look. The chart told you exactly what happened and why. Strip out any one of them and you are guessing at the other two.

This is the architecture of observability. OpenTelemetry exists precisely to make sure these three shapes of data are produced together, share a common language, and can be walked across in a single investigation, rather than living in three unrelated tools that have never heard of each other.

What's Actually Happening.

Metrics: the cheap continuous signal.

A metric is a number that was computed before you asked for it. That is the key insight. When your application serves a request, it does not write a log line and wait for you to count them later. Instead, an in memory counter increments. A histogram bucket records the latency. Every few seconds, or when scraped, those pre aggregated values are shipped to a time series database. By the time you open a dashboard, the math is already done.

This pre aggregation is what makes metrics cheap. A service handling ten thousand requests per second does not need to store ten thousand data points per second. It stores a handful of numbers: total requests, total errors, and a distribution of latencies, perhaps a few hundred bytes per scrape interval. Query that metric over the last hour and the database returns a vector of numbers across time, each one already summarized, each one queryable in milliseconds.

The cost model is favorable, and that is why metrics are what you alert on and dashboard. When an SLO fires at 2 a.m., it is because a metric crossed a threshold. When an on call engineer opens their laptop, the first screen they see is a metric dashboard. Metrics answer: is something wrong? and how wrong, at what scale?

Common metric shapes in production systems:
Counters, a number that only goes up. Requests served, errors thrown, bytes written. You usually look at the rate of change (requests per second, errors per minute).
Gauges, a number that can go up or down. Queue depth, memory in use, open connections. The current value is what matters.
Histograms and summaries, distributions of values, typically latency. These let you compute percentiles: the p50 (median), p95, p99. A p99 latency of 800ms means one in a hundred requests takes at least 800 milliseconds.

Metrics are cheap to store and fast to query, but they are lossy by design. The aggregation that makes them cheap is the same thing that strips away the individual detail. A metric that says "error rate jumped from 0.1% to 3.4% at 14:03" is extremely useful as a starting point. It is entirely useless for telling you which requests failed, which downstream service caused it, or what the error message was.

Traces: the path of one request.

A trace is the record of one specific request's journey through your system. It is structured as a tree of spans, where each span is one named, timed unit of work. The outermost span covers the entire lifecycle of the request. Child spans cover each sub operation: a database query, an outbound HTTP call, a message queue publish, a cache lookup.

Every span in a trace shares the same trace id, a random identifier generated when the first span opens. This shared ID is what stitches spans together into a tree. Each span also carries a parent span id pointing to the span that called it, so the tree structure can be reconstructed.

What does a trace tell you that a metric cannot?

It tells you the specific path of a specific instance. When the metric says error rate jumped at 14:03, a trace of one of those failing requests shows you that the failure happened in the span, which was called by, which was called by the user's browser. The trace shows you the latency at every hop. You can see that took 1,240ms total, but took 1,195ms of that, the database query inside it was responsible for 1,180ms of the span's duration.

This is the question traces answer: where is the problem in the request path?

Traces are also the signal you use for cross service understanding. Metrics are typically per service. A metric tells you that had elevated error rates. A trace shows you that was the caller, that it was retrying three times before giving up, and that the retry storm itself was worsening the problem. Metrics see the symptom per service. Traces see the causal chain across services.

One important nuance: traces are almost always sampled in production. Storing every span for every request at high volume is prohibitively expensive. You keep a fraction, sometimes one in a hundred, sometimes all errors plus a sample of successes. This is a deliberate tradeoff that will come back in rung 8, on sampling and cardinality. The consequence to know now: if you sample, you might not have a trace for the exact request you care about. You will have a representative one, close enough to diagnose most problems, but occasionally the specific needle in the haystack.

Logs: the exact record.

A log is a timestamped record of a discrete event. It is the oldest form of telemetry and the one most developers reach for first, because it is the most legible. You add a console.log or logger.info call when something happens, and a line appears somewhere that you can read.

What makes logs powerful is specificity. A span tells you that a database query took 480ms and failed. A log tells you why, the actual SQL statement, the database error message, the row it was trying to update, the constraint that was violated. A metric tells you that authentication failures jumped. A log tells you that user u 9821 submitted a JWT with an expired exp field, and that the expiry was, three seconds before the server's clock said, a clock skew issue between the client and the issuer.

That level of detail is irreplaceable. You cannot put it in a metric (far too high cardinality). You can partially capture it in a trace (span attributes carry some of it), but the full error message, the raw payload, the human written decision note, those belong in logs.

Structured vs. free text logs are a distinction that matters enormously in practice. A free text log line like:

is readable but hard to aggregate. To find all card declined errors across a million log lines, you write a regex and hope the format is consistent. A structured log emits the same event as key value pairs:

Now you can query. You can count by decline reason. You can join to the trace by trace id. Structured logs are the difference between a searchable database of events and a text file you grep.

The fatal weakness of logs alone is volume and lack of path. A high traffic service might emit hundreds of millions of log lines per day. Without a trace to tell you which request to look at, finding the relevant lines is like trying to find a specific conversation in a stadium by reading every word spoken by every person. Logs answer what exactly happened, but only after something else has told you where to look.

Why they are complementary, not redundant.

Here is the worked example that makes the three pillar model concrete.

Your checkout service is having an incident. The alerting fires at 14:03. An on call engineer gets paged.

Step 1, Metrics. The engineer opens the dashboard. The error rate for jumped from 0.3% to 4.1% at 14:03. Request volume is normal. Latency p99 jumped from 180ms to 1,340ms. The engineer now knows: something is wrong, it affects about 4% of checkout requests, it started at 14:03, and it is slow. Scope is clear. Severity is clear. They have no idea why.

Step 2, Traces. The engineer pivots to the trace explorer, filters for errors after 14:03, and opens one. The waterfall shows: opened at time 0, called which returned in 12ms fine, then called. The span opened and then. took 1,182ms and ended with status error. The span has an attribute: (UNAVAILABLE). The engineer now knows: the failure is in the payments call. Payments is timing out or returning UNAVAILABLE. They do not yet know why payments is failing.

Step 3, Logs. The engineer pivots to the log viewer, filters on and. The logs appear: a connection pool log showing all 20 connections exhausted, followed by a timeout error, followed by a note that the payment processor's API endpoint began returning HTTP 503 at 14:02:57. One log line says.

The story is now complete. Stripe started rate limiting at 14:02:57. The payments service exhausted its connection pool waiting on Stripe. Checkout requests that hit the payments call got a gRPC UNAVAILABLE response. The metrics saw the symptom. The trace located the cause to the payments call. The logs explained Stripe's rate limit.

Each signal contributed something the others could not. The metric could not say which downstream call failed. The trace could not say why Stripe was returning 503. The logs would have taken hours to find without the trace to narrow the trace id. Together, they resolved the incident in minutes.

Each pillar narrows the search before the next one is consulted, metrics scope it, traces locate it, logs explain it.

Each pillar's fatal weakness in isolation.

Metrics alone leave you diagnosing by instinct. You see that something is wrong and roughly where the symptom appears, but you have no causal path and no specific detail. You end up adding more metrics hoping to triangulate the root cause, a slow game when something is on fire. Metrics cannot say why.

Logs alone are a vast undifferentiated sea. Without a trace to give you a trace id to filter on, you are searching across millions of lines from dozens of services for events that are related but have no common identifier. You might find the symptom quickly in one service's logs, but tracing the causality across service boundaries requires reading and mentally stitching together separate log streams. Logs also do not naturally show you the path, which service called which other service in what order. They lose the cross service causal chain.

Traces alone give you paths but often not the why. Span attributes capture some structured data, but they are not the place for full error messages, raw request payloads, or lengthy decision notes. Traces are also sampled, so the specific request you care most about might not be there. And traces say almost nothing about the resource health of the system, whether a machine is running low on memory, whether a connection pool is near capacity, whether a queue is backing up. Those are metric concerns.

OTel's contribution: one data model, three first class signals.

Before OpenTelemetry, a common production stack looked like this: Prometheus for metrics, Jaeger or Zipkin for traces, and Elasticsearch plus some custom log shipper for logs. Each tool had its own SDK, its own wire format, its own concept of a service name, its own idea of what a timestamp looks like. Correlating across them required building glue, custom log formatters that injected trace IDs, custom label conventions that matched between metrics and tracing dashboards, manual documentation of which service name in Prometheus corresponded to which service name in Jaeger.

OpenTelemetry changes this by making all three signals first class under a single data model. Every signal, whether a metric, a trace, or a log, carries a Resource, which is the set of attributes describing the entity that produced it: service.name, service.version, deployment.environment, and so on. The same service.name attribute appears on every metric, every span, and every log record from a given service. This shared identity is what makes cross signal pivots possible.

OTel also defines a shared concept of context: the in process carrier of the active trace. When a log record is emitted inside an active span, the OTel logging bridge can automatically stamp trace id and span id onto the log. This is not something you wire up manually. It happens because all three signals share the same context model. The trace that's active when the error is logged is the same trace that appears in the span, which is the same trace that your metric exemplars can point to. One incident, three signals, one thread of identity.

This is the practical gift OTel gives you: a single investigation instead of three parallel ones.

The skill: knowing which pillar to reach for first.

A developer who has spent most of their career writing backend code will, by reflex, grep the logs. It is the natural thing to do, logs are close to the code, readable in a terminal, immediately specific. The problem is that at scale, "grep the logs" is a strategy that works until it doesn't. When you have fifty microservices each emitting millions of lines a day, log grepping without a trace ID is an archaeological dig.

A practitioner thinks in pillars. When an alert fires, the first question is: what kind of question do I need to answer right now? Is the scope unclear, do I need to know whether this is affecting a lot of requests or a few, whether it's fast or slow? Go to metrics. Is the scope known but the location unclear, I know checkout is broken, but I don't know which service in the chain is responsible? Go to traces. Is the location known and I need the specific detail of what went wrong, the exact error message, the exact input that caused the failure? Go to logs.

That instinct, reaching for the right instrument for the question you're holding, is what separates someone who resolves incidents quickly from someone who drowns in noise.

The Workflow (copy this).

Use this workflow to build the lesson artifact for any service you work on.

1. Name your service.
Write down the name of one service you know well, something you have worked on or operate. It does not need to be complex. A checkout API, an authentication service, a data pipeline worker, a background job runner.

2. Enumerate three concrete failure scenarios.
These should be realistic failures that could actually happen. Not generic ("it could be slow") but specific ("the database connection pool fills up and queries queue behind it", "a third party payment API starts returning 429s", "a malformed JWT reaches the auth middleware"). Write them down as one sentence descriptions.

3. For each scenario, assign pillar order.
Decide: which pillar would you consult first, second, and third? Not which one has the answer, which one would you look at first to orient yourself, second to locate the problem, and third to understand the specific cause? Write the order: M becomes T becomes L, T becomes L becomes M, L becomes M becomes T, etc.

4. Write one sentence per pillar per scenario.
For each pillar in each scenario, complete: "This would tell me." Be specific. Not "it would show me the error" but "it would show me whether the failure rate is isolated to requests hitting the US EAST pods or global."

5. Check your work against the diagnostic questions.
Metrics: answers "is something wrong and at what scale?"
Traces: answers "where in the request path did it go wrong?"
Logs: answers "what exactly happened at that moment?"

If your sentences for each pillar don't map cleanly to one of these questions, revise.

6. Note any gap where a pillar would fail you.
For each scenario, note whether one of the three pillars would be insufficient on its own, and why. This surfaces where your observability coverage is thin.

Produce the Artifact.

Your deliverable is a one page decision card. Use this template:

A worked example for a checkout service:

Pitfalls.

Pitfall 1: Defaulting to logs for everything.
The tell: your first move in every incident is to open the log viewer and start grepping, regardless of whether you have a trace ID or any idea which service to look in. You spend twenty minutes searching before you find the relevant events.
Fix: Train the reflex. When an alert fires, open the metrics dashboard first, thirty seconds there will scope the problem (which service, what rate, since when) and give you a starting point for the trace query. Logs are the third destination, not the first.

Pitfall 2: Putting high cardinality identifiers into metrics.
The tell: someone adds a metric label for user id, order id, request id, or a raw URL path. The time series count explodes to hundreds of thousands of series, queries slow to a crawl, and the metrics backend bills triple what it used to.
Fix: High cardinality identifiers belong in traces (as span attributes) and logs (as structured fields). Metrics labels should have bounded cardinality, a handful of known values like status code class (, ) rather than every raw status code, let alone every user ID. This is explored deeply at rung 8, but the intuition belongs here: the wrong thing in the wrong pillar is expensive.

Pitfall 3: Treating the three pillars as interchangeable.
The tell: someone argues that you don't need traces because "you can reconstruct the request path from the logs if you add a request ID to every log line." Technically true; practically a multi hour archaeology project for every incident.
Fix: Each pillar is optimized for a different shape of question. Traces give you the causal tree structure across service boundaries efficiently, in a queryable, visualized form that logs cannot replicate without enormous investment. The redundancy is not waste, it is appropriate specialization.

Pitfall 4: Alerting on traces.
The tell: someone configures an alert that fires when a trace shows a span with status error. The alerting system samples traces at 1% and the alert misses 99% of errors. Or the alert fires on every sampled error span, generating thousands of low value notifications.
Fix: Alert on metrics. Metrics are pre aggregated, complete (not sampled), and designed for threshold evaluation. Use a metric counter of error events (not sampled trace spans) as the alerting signal. Traces are for investigation after the alert fires.

Pitfall 5: Dashboards of metrics with no path to "why."
The tell: your team has an elaborate dashboard with dozens of metric panels. When something turns red, everyone stares at it hoping another panel will explain it. Nobody knows how to get from a metric anomaly to a trace to a correlated log.
Fix: Build the cross signal investigation workflow before you need it. Know how to: take a metric anomaly (service + time range), open the trace explorer filtered to that service and time range, find a representative failed or slow trace, pivot to correlated logs via trace id. Practice this on a non incident day so it is muscle memory when it matters.

Pitfall 6: Ignoring logs because "we have traces."
The tell: a team invests in distributed tracing and then stops improving their logging, on the theory that spans and attributes capture everything they need. Then a subtle bug surfaces that only shows up in the full error message or in a decision log emitted inside a conditional branch.
Fix: Traces and logs are complementary, not competitive. Invest in structured logging alongside tracing. The goal is span attributes for the key queryable fields (status codes, IDs, error kinds) and correlated structured logs for the full event detail (messages, payloads, stack traces). Both, together.

Terms Used.
Telemetry, the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.
Signal, OTel's term for a category of telemetry (logs, metrics, traces) treated as first class under a shared data model.
Three pillars, the three shapes of telemetry: metrics (is something wrong?), traces (where?), and logs (what exactly?).
Metric, a cheap, pre aggregated number tracked over time (count, rate, latency percentile, queue depth); what you alert on and dashboard.
Trace, the record of a single request's journey across every service and operation it touched, represented as a tree of spans.
Log, a timestamped record of a discrete event (error, decision, payload), carrying the specific detail metrics and traces summarize away.
Span, the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.
trace id, the identifier shared by every span in one trace, the key that links them into a tree and joins correlated logs.
parent span id, the field on a span pointing to the span that called it, establishing the parent child trace tree.
Span attributes, key value pairs on a span describing the work (e.g., http.route, db.statement, http.response.status code).
Span status, a span's outcome marker: ok, error, or unset.
Structured logging, emitting logs as key value/JSON records with variable data in fields rather than interpolated into a message string, so they are queryable.
Free text log, a human readable prose log line that is greppable but not reliably facetable, aggregatable, or joinable.
Trace, log correlation, stamping trace id and span id onto every log record so you can pivot from a span to its exact logs and back.
Observability, the property of being able to ask new, unanticipated questions about a system purely from the data it already emits, without shipping new code to investigate.
OpenTelemetry (OTel), the open, vendor neutral standard, data model, and toolkit for producing telemetry, decoupling generation from the backend destination.
Resource, the set of attributes describing the entity that produced telemetry (service.name, environment, version, host), tagged onto every signal.
service.name, the standard resource attribute naming the service that emitted a signal; foundational to fleet wide correlation.
Context, the in process carrier of the currently active span and its trace/span IDs, so new spans attach to the right parent.
Sampling, keeping only a subset of traces to control telemetry volume and cost.
Cardinality, the number of unique combinations of a metric's attribute values; each combination is a separate stored time series.
Cardinality bomb, a metric label that is unbounded or per request (user ID, UUID, raw URL) and explodes the series count, cost, and query time.
Cross signal investigation, the workflow of moving from a metric/SLO alert to a trace to correlated logs to reach root cause.
Logs bridge, OTel's approach of routing an existing logging framework's output through the OTel pipeline so app logs flow with the other signals and carry trace context.

Going Deeper.

Read:
The official OpenTelemetry documentation has a conceptual section on signals that gives the authoritative description of metrics, traces, and logs as OTel defines them, worth reading as a complement to this lesson to see the data model terms used precisely.

Practice:
Take the decision card you just produced and walk through one of your scenarios in a real (or staging) environment. Pick a failure mode you can simulate, even something as simple as making a downstream HTTP dependency return 500s, and actually open your metrics dashboard, trace explorer, and log viewer in sequence. The pillar order that felt obvious on paper often surprises you when you're looking at real data.

Reflect:
Look at your current observability setup and ask: do the three signals share a service.name? Can I take a trace id from a trace and filter my log viewer with it and get results? If the answer to either question is no, you have a correlation gap, and that gap is what makes incident investigation slow.

Bridge to Rung 3:
In this lesson, traces appeared as a concept, a tree of spans following a request. In the next lesson, you go inside the tree. What exactly is a span? What is its structure, its kind, its status, its attributes, its relationship to semantic conventions? Rung 3 is about the data model of traces in detail: the vocabulary that makes a span emitted by a Java service readable and comparable to a span emitted by a Go service, without any shared code between them. That portability is not accidental, it is the product of semantic conventions, and understanding them is what separates someone who can read a trace from someone who can design one.


Part 7. Spans Traces And Attributes.

Rung 3, Spans, Traces & Attributes.
The data model up close: a span is one named, timed unit of work; a trace is the tree of all spans that make up a single request; and semantic conventions are the shared vocabulary that makes that tree meaningful across every language and vendor.

Tier: Novice Lesson handle: Annotate one real trace waterfall (or a faithful sketch): label each span's kind, identify the span that owns the latency, and note for each span whether its key attributes follow OTel semantic conventions or use ad hoc names that should be fixed.

Intuition.

Think about the last time you ordered something online and tracked it obsessively, refreshing the page to watch it move from warehouse to sorting facility to local hub to your door. Every scan event in that tracking system is, conceptually, a span.

Each scan event captures a few specific things. It has a name: "Departed Memphis Distribution Center." It has a timestamp when the event began and a timestamp when it ended, or in the case of a single scan, those two timestamps are essentially the same. It carries attributes: the location code, the carrier agent ID, the package weight, the destination zip. It has a status: did this leg go smoothly, or was there an exception ("delivery attempted, no one home")? And it has a role: is this the origin scan, a transit scan, or a delivery scan? That role shapes how the tracking system interprets the event.

Now imagine all those scan events assembled into a single view. You can see the full journey at a glance. More importantly, you can see which leg took two days. The bar from Memphis to Chicago is enormous compared to the bar from Chicago to your local facility. That leg owns the delay. You did not need to read through every line of a log file to find this, the shape of the data made the answer visible.

That is exactly what a distributed trace does for a software request. Each operation in your system, handling an HTTP request, executing a database query, calling a downstream service, running a background job, gets recorded as a span. Those spans assemble into a tree. The tree renders as a waterfall. And the waterfall makes the latency owner immediately visible.

The only difference from package tracking is that a software trace can involve dozens of services, hundreds of spans, and sub millisecond timings. The structure is the same. A span is a scan event. A trace is the complete journey. Attributes are the metadata on the scan. And semantic conventions are the agreed upon names for those attributes so that every carrier's scanner, every language, every library, every service, uses the same field names for the same things.

What's actually happening.

The span: one named, timed unit of work.

A span is the atomic building block of a trace. It represents a single, bounded operation, something that started, did some work, and finished. The operation might be handling an inbound HTTP request, running a SQL query, sending a message to a queue, calling a remote API, or executing a function you care about.

Every span carries a small, fixed set of fields:

Name. A short, human readable label for the operation. For an HTTP server handler, this is typically the route pattern, not the actual URL. Using the route pattern keeps the name low cardinality, more on why that matters in later rungs. For a database query, the name might be or the full normalized statement. The name is what shows up as the label on the waterfall bar.

Start time and end time (duration). These are precise timestamps, typically in nanoseconds. The span's duration is simply end minus start. This is what makes the waterfall visualization possible, the horizontal position of a bar represents when the span started, and its width represents how long it ran.

Status. One of three values: ok, error, or unset. Unset is the default and means "nothing was explicitly set", most backends treat unset the same as ok. Error means something went wrong during this span, and the span should carry an event describing the exception. Ok is an explicit positive assertion. Setting status deliberately matters because backends use it to color code spans, drive error rate metrics, and determine whether a trace is a candidate for tail sampling.

Span kind. The role this span plays in the distributed system. This is a fixed enumeration with five values, and it significantly changes how backends interpret the span.

Attributes. Key value pairs describing the work. This is where the detail lives.

Events. Timestamped points within the span's lifetime, most commonly an exception record, but they can represent any discrete moment worth capturing (a cache hit, a retry attempt).

Links. References to other spans outside the direct parent child relationship, used for fan in patterns, async queues, and batch jobs where one span is causally related to several others without being their direct parent.

Span kind: the role matters.

Span kind is a small field that carries significant semantic weight. When a backend sees a span, kind tells it what role that span plays in the distributed system, which determines how it should be rendered, how latency should be attributed, and how it connects to other spans.

Server. This span received work from a remote caller. An HTTP handler, a gRPC endpoint, a message consumer, these are all server kind spans. The server span starts when the framework receives the request and ends when the response is sent. It represents the work your service did on behalf of someone else.

Client. This span initiated work by calling out to something remote. An outbound HTTP call, a database query, a cache lookup over the network, these are client kind spans. The client span wraps the full round trip: from when your code issued the call to when it received the response. Client spans are usually the children of server spans, and they're frequently where you discover latency problems, the database call inside your handler took 800ms.

Producer. This span published a message to a queue or event stream. It represents the act of sending, not the act of processing. The producer span starts when your code calls the publish method and ends when the broker acknowledges receipt.

Consumer. This span processed a message from a queue or event stream. It represents the act of receiving and handling. Consumer spans are often the starting point of a new sub trace rooted in an async boundary, they link back to the producer span via a span link rather than a parent child relationship.

Internal. An in process operation that isn't crossing a network boundary. A utility function, a business logic computation, a cache lookup in memory. Internal spans add detail to what's happening inside a service without implying any remote communication.

Why does kind matter in practice? Because backends use it to reason about service topology. When you see a client span followed by a server span with the same operation name, the backend knows those two services are connected. It can draw a service map. It can compute the "wire time", the gap between when the client sent and when the server received. Kind is how a generic data model expresses distributed system semantics.

Attributes: the detail that makes bars meaningful.

A waterfall bar with just a name and a duration is useful. A waterfall bar with attributes is powerful.

Attributes are key value pairs attached to a span. The keys are strings. The values can be strings, booleans, integers, or floating point numbers, or arrays of any of those. They describe the work the span was doing: which route, which database, which query, which status code, which user action triggered it.

Some attributes are set when the span starts, because you know them upfront, the HTTP method, the route, the target host. Others are set as the work proceeds or finishes, the response status code, the number of rows returned, the cache outcome. OTel's API lets you set attributes at any point before the span ends.

Consider what happens with and without attributes. Without: "This GET handler took 340ms." With: "This handler took 340ms, returned HTTP 200, queried the users table, received 1 row." The second version lets you filter across thousands of traces to find all slow calls, or all calls that returned HTTP 500, or all calls that hit a specific database instance. Attributes are what make traces queryable, not just viewable.

The same span, before and after attributes turn it from a bar with a duration into a filterable record.

The trace: a tree of spans sharing one ID.

A trace is not a single thing, it is a relationship. Specifically, it is the set of all spans that share the same trace id.

The trace id is a 128 bit random identifier generated when the first span of a request is created. Every subsequent span created during that request's lifetime, whether in the same process or a downstream service, carries the same trace id. That shared ID is what binds all those individual spans into a single logical trace.

The parent child relationship between spans is expressed via parent span id. Every span except the root carries the span id of the span that created it. The root span has no parent span id. This forms a tree: the root span represents the overall request, and each child span represents an operation triggered by the parent. A database call is a child of the handler that issued it. A call to a downstream service is a child of the handler that made it. The downstream service's server span is a child of that client span.

The full structure, then, is:

Notice that the client span for the payment service call (span id: 004) and the server span on the payment service (span id: 005) share the same trace, linked by parent child. That linkage only exists because the trace id and parent span id were propagated across the network call, that propagation is the subject of rung 4.

Reading the waterfall: finding the latency owner.

The waterfall is the canonical way to visualize a trace. Time runs left to right. Each span is a horizontal bar. Its left edge is when it started; its width is its duration. Spans are nested vertically to show the parent child tree.

Reading a waterfall is a practiced skill, but a few rules cover most situations.

The wide bar that starts late owns the latency. If the root span took 1,200ms and you see a child span that is 900ms wide and starts 100ms into the request, that child span owns most of the latency. Everything else is noise by comparison. You do not need to reason through the entire waterfall, find the widest bar.

Nesting shows causality. A child span cannot start before its parent or end after its parent (in the synchronous case). If a child span runs for 800ms inside a parent that runs for 850ms, the parent was essentially just that child call plus 50ms of overhead. That context helps you understand whether the parent itself is doing expensive work or is just passing through.

Gaps between siblings show serial overhead. If one child span ends at T=100ms and the next begins at T=150ms, there is 50ms of unaccounted work in the parent between those two operations. That gap might be fine (business logic, data transformation) or it might be a missing span, work that wasn't instrumented.

Overlapping siblings show concurrency. If two child spans start at approximately the same time and run in parallel, the parent issued both calls concurrently. The total latency is bounded by the slower sibling, not their sum. This is a good sign architecturally, but it means the slower of the two concurrent calls controls the parent's duration.

Short, flat spans after a long one suggest a thundering herd or lock. A series of spans that each wait for the previous one to finish, where each individual span is fast but their total is slow, often indicates a connection pool exhaustion or a lock on a shared resource.

Semantic conventions: the shared vocabulary.

Here is the fundamental tension in distributed tracing. You want your traces to be meaningful across every language, every library, every service, and every backend. But each of those is built independently by different people who, left to their own devices, will name things differently.

One developer calls the attribute http.status code. Another calls it http status. A third calls it statusCode. A fourth calls it response.status. All four are recording the same thing, the HTTP response status code, but with four different names. Now try to write a query that finds all 500 errors across your fleet. You can't. You have to know which name each service uses. Cross service correlation breaks.

Semantic conventions are OTel's answer to this problem. They are a standardized dictionary of attribute names and span naming rules, published by the OTel project, covering the most common categories of operations: HTTP, databases, messaging, RPC, cloud providers, networking, system level resources, and more.

When semantic conventions exist for an operation, you use them. The HTTP server span gets http.request.method, url.path, http.response.status code, and server.address. The database client span gets db.system, db.name, db.statement. The messaging producer gets messaging.system, messaging.destination.name, messaging.operation. The names are specified. The semantics are documented. Any backend that understands OTel semantic conventions can interpret your spans correctly, regardless of what language they came from.

Conventions have stability levels. Some attributes are marked stable, meaning OTel commits to not changing them in breaking ways. Others are experimental or in the process of stabilization. The stability level matters when you depend on an attribute in a dashboard or alert, an experimental attribute can be renamed before it stabilizes. The OTel specification documentation lists stability levels for every attribute and every convention group.

Semantic conventions also cover span naming rules. The convention specifies how to construct the span name for each operation type. For HTTP servers, the convention says to use the route pattern, not the URL. This keeps span names low cardinality, they serve as meaningful category labels rather than unique identifiers. For database spans, the convention might specify a normalized form of the query.

The smell: inventing names where conventions exist.

The most common mistake in manual instrumentation is inventing attribute names when a semantic convention already exists for the operation.

Suppose you're adding a span around an HTTP call and you write and. Those names are reasonable. They are also wrong, in the sense that they fragment your telemetry from every other service that correctly uses http.request.method and http.response.status code.

The downstream consequence is concrete: any backend feature, dashboard, query, or alert that uses the standard attribute names will not pick up your spans. Any auto generated service map or dependency graph that looks for standard HTTP attributes will have a gap where your service should be. You have instrumented your service but cut it off from the ecosystem.

This is not a theoretical concern. It is the most common reason teams complain that their traces are "not useful", the data is there, the names are just different from what everything else expects. OTel's entire value proposition is that you instrument once and the data works everywhere. That value only materializes if the instrumentation follows the conventions.

The fix is always the same: look up the semantic convention for your operation category before writing attributes. The OTel specification maintains these. Auto instrumentation libraries handle this for you, they were written against the conventions. The problem arises in manual spans, where a developer writes attributes from memory.

The workflow (copy this).

Use this workflow whenever you need to evaluate or annotate a trace, whether you're reviewing someone else's instrumentation or auditing your own.

Step 1: Identify the root span.
Find the span with no parent span id. This is the entry point of the request, the first operation recorded. In a synchronous web service, this is typically the server span for the inbound HTTP request. Label it as the root.

Step 2: Label every span's kind.
Go through each span in the waterfall. Assign its kind: server, client, producer, consumer, or internal. If a span's kind isn't visible in the UI, look at the attributes, client spans typically have attributes like server.address or db.system; server spans typically have http.route or similar. If you can't determine kind from the data, that itself is a finding: the span's kind is missing or mislabeled.

Step 3: Find the latency owner.
Scan the waterfall for the widest bar. Note its name, kind, and duration. Then ask: is this bar wide because it's doing a lot of real work, or because something downstream is slow? Trace its children. The latency owner is the span with no child that is even wider, the buck stops there.

Step 4: Check the span name for each span.
For every span, ask: is this name a category (route pattern, normalized query) or an instance (actual URL with path parameters, raw user input)? Instance names in span names are almost always a mistake, they make the span name high cardinality, which breaks aggregation and bloats your backend. Note any spans where the name looks like an instance.

Step 5: Audit attribute names against semantic conventions.
For each span, look at its attributes. For every attribute that relates to a well known operation (HTTP, database, messaging, RPC), check whether the name matches the current stable OTel semantic convention for that attribute. Mark each attribute as "follows convention," "ad hoc name, should be fixed," or "no convention exists for this (acceptable custom attribute)."

Step 6: Note any gaps.
Look for suspiciously long gaps between sibling spans, or for parent spans with long durations that are not explained by their children. These gaps suggest uninstrumented work, operations that should have spans but don't.

Step 7: Produce the annotated waterfall artifact.
Using the template in the next section, write out your findings span by span.

Produce the artifact.

Copy this template and fill it in for the trace you are annotating. If you don't have a real trace handy, sketch a representative one based on a request flow you know well, the point is to practice the annotation, not to have a perfect trace.

Worked example (sketch):

Imagine a checkout request that calls a payment service. A simplified annotation might look like:

Pitfalls.

Pitfall 1: Ad hoc attribute names where a convention exists

The tell: you open a span in your backend and see attributes like httpMethod, responseCode, dbQuery, serviceName, camel cased, snake cased, or otherwise formatted differently from the rest of your traces. Queries that filter on http.request.method return no results for this service.

Fix: before writing any attribute for a known operation category (HTTP, DB, messaging, RPC), look up the current OTel semantic convention for that category. Use the exact name specified. If the convention hasn't stabilized yet, use it anyway and note the stability level, it's still better than an invention. The OTel specification is the authoritative source; don't rely on a blog post or a tutorial that may reference an old draft.

Pitfall 2: Span names that are instances, not categories

The tell: span names in your waterfall look like or or. Every span has a slightly different name. Your backend shows thousands of unique span names instead of a handful of recognizable operations. Aggregation is impossible.

Fix: span names should be the operation category, not the operation instance. For HTTP, use the route pattern. For database queries, use a normalized or abbreviated form. For message processing, use the topic or queue name. Put the instance specific data in attributes, where it belongs, url.full, db.statement, messaging.message.id. The name is for humans scanning a list; attributes are for queries and filters.

Pitfall 3: Mislabeling span kind

The tell: your service map looks wrong. Client calls are showing up as server spans, creating phantom services. Or internal spans are labeled as client spans, making the system appear to make network calls it doesn't actually make. Latency attribution in the backend is confused.

Fix: be precise about kind. If the span crosses a network boundary by initiating a call, it's a client span. If it receives a call from a remote, it's a server span. If it publishes to a queue, it's a producer. If it consumes, it's a consumer. If it stays in process, it's internal. When in doubt, ask: is this span making a network connection, or receiving one, or neither?

Pitfall 4: One giant span instead of meaningful children

The tell: your trace has a root span of 2 seconds and nothing else. Or a service has a single span that wraps everything it does, a single handle request span with no children. The waterfall is flat. You can see the request is slow but you cannot see why.

Fix: spans are cheap. Add children for each meaningful sub operation: the database call, the downstream service call, the cache lookup, the computation step that sometimes takes too long. You don't need to instrument every function, just the ones that could own significant time or that you'd want to filter on in an investigation. A flat trace with one giant span is only marginally better than no trace at all.

Pitfall 5: Copying attribute names from a stale source

The tell: your attributes mostly look right but a few are subtly wrong, they match what a tutorial or blog post written two years ago specified, but the semantic conventions have since been updated. For example, some attributes in the HTTP conventions were renamed as the specification stabilized. Your spans use old names that current backends don't recognize for their built in HTTP features.

Fix: the OTel semantic conventions are versioned and evolve. When starting a new instrumentation effort, always read the current specification rather than copying from a third party tutorial. Check the stability level of attributes you depend on. When the conventions change, update your instrumentation, usually the changes are additive or rename an experimental attribute on the path to stabilization.

Pitfall 6: Putting high cardinality data in span names or the wrong attributes

The tell: your span count in the backend is enormous relative to your request volume. Each span seems to have a unique name or a unique combination of attributes. Your backend is slow to query, your costs are higher than expected for your traffic, and some queries time out.

Fix: this is a light preview of a concept covered in depth in rung 8, but the basic rule is: never put unbounded values (user IDs, UUIDs, session tokens, raw input) in span names. Be thoughtful about which attributes you set on every span, attributes that are highly unique per request increase the cardinality of the trace data and can impose costs. For now, avoid setting anything in a span attribute that you would not also want to appear in a database index.

Terms used.
Span, the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.
Span kind, the role of a span: server (received work from a remote), client (called out to a remote), producer (published to a queue/stream), consumer (processed from a queue/stream), or internal (in process, no network boundary).
Span attributes, key value pairs on a span describing the work (e.g., http.route, db.statement, http.response.status code). The detail that makes a waterfall bar meaningful and queryable.
Span status, a span's outcome marker: ok, error, or unset. Error should be set explicitly when the operation failed; backends use it for error rate calculations and sampling decisions.
Trace, the record of a single request's journey across every service and operation it touched, represented as a tree of spans sharing one trace id.
trace id, the 128 bit identifier shared by every span in one trace. The key that binds disparate spans, across services and processes, into a single logical request.
parent span id, the field on a span that points to the span that created it. This establishes the parent child tree that makes the waterfall visualization possible.
Trace waterfall, the UI rendering of a trace as nested horizontal time bars. The wide bar that starts late owns the latency; nesting shows causality; overlapping siblings show concurrency.
Semantic conventions, OTel's standardized dictionary of attribute names and span naming rules, ensuring that http.request.method means the same thing across Go, Python, Java, and every library that implements it. Enables cross language dashboards, queries, and backends.
Instrumentation, the act of adding code or agents that make a system emit telemetry, including creating spans, setting attributes, and recording events.
Telemetry, the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.
OpenTelemetry (OTel), the open, vendor neutral standard, data model, and toolkit for producing telemetry, decoupling generation from the backend destination.
Trace, log correlation, stamping trace id and span id onto every log record so you can pivot from a span to its exact logs and back. Enabled by the shared trace id across the request.
Context, the in process carrier of the currently active span and its trace/span IDs, so new spans attach to the right parent. How spans know their parent without explicit argument threading.

Going deeper.

Read:
The OTel specification section on the trace data model covers every field on a span with precise semantics, worth reading once carefully so you understand what each field is and isn't for.
The semantic conventions section of the OTel specification is the authoritative reference for attribute names. Bookmark it. Check it before writing any attribute name for a known operation category.
Your backend's documentation for how it renders span kind and semantic convention attributes, understanding how the backend uses this data makes the discipline feel less abstract.

Practice:
Take a production trace from your system (or any trace you can access). Do the full annotation workflow from this lesson. Label every span's kind. Find the latency owner. Audit every attribute. Note every ad hoc name. Count how many of your spans fully follow conventions and how many don't.
If you don't have a production trace, write a 5 span sketch of a request you understand, a web request that hits a cache, then a database, then calls a downstream service. Fill in the attribute names you think you'd use, then audit them against the semantic conventions. This exercise often surfaces surprising gaps.
Deliberately add a span with a mislabeled kind to a test service and observe how your backend's service map changes. Understanding the effect of kind on backend interpretation makes you much less likely to mislabel it in production.

Bridge to rung 4:
The tree structure described in this lesson only exists when spans across services share the same trace id and correct parent span id values. But spans in different services run in different processes, sometimes on different machines, in different data centers. How does a downstream service know what trace id to use? How does it know the span id of the upstream client span, so it can set its own parent span id correctly? The answer is context propagation: the mechanism that serializes the active trace context into a network call so the downstream service can pick it up and continue the same trace. Without propagation, every service starts a fresh, disconnected trace. Rung 4 covers exactly this, and the reason most broken traces are a missing or misconfigured propagation point.


Part 8. Context Propagation.

Rung 4, Context Propagation.
The baton problem: every hop your request takes is a new process with empty memory, context propagation is the handoff protocol that keeps one request one trace instead of a pile of disconnected fragments.

Tier: Novice Lesson handle: A propagation map for one real request path, every hop drawn, every propagation point marked present or absent, the single most likely fragmentation point named, and a concrete fix written down.

Intuition.

Picture a relay race. Four runners, each responsible for one leg of the course. The race exists as a continuous event only because the baton passes from hand to hand at each exchange zone. The timers, the judges, the results board, all of them treat the four legs as one race because the baton is the proof of continuity. Now imagine the third runner drops the baton and picks up a completely different one from a bag on the ground. From that point forward, the race officials see two separate races: one that ended at leg two, and a brand new one that started at leg three. The split is invisible to anyone watching only the track. The split is catastrophic to anyone trying to reconstruct what happened.

Context propagation is the relay baton of distributed tracing.

When your frontend calls an API gateway, which calls a backend service, which calls a database and a payment processor, that whole chain is one logical request. The story of that request only makes sense as a single trace, a single tree of spans with a shared trace ID that runs from the first byte received to the last byte returned. But each service is an independent process. Each one starts up with absolutely no knowledge of the request already in flight elsewhere. Without an explicit handoff mechanism, every service would observe that request as a private event, and every service's tracer would assign it a fresh, unrelated trace ID. You would end up with five separate two second traces instead of one coherent ten second picture.

The baton in this race is called a context. The exchange zone is called a propagation point. The mechanism for passing the baton through the exchange zone, serializing it onto the wire, reading it back on the other side, is called context propagation. Drop the baton at any exchange zone and the downstream legs of the race become a new, disconnected story.

Most broken traces are not broken because instrumentation is missing. They are broken because one propagation point was missed.

What's Actually Happening.

Context: the in process carrier.

Inside a single running process, OpenTelemetry maintains an object called the Context. Think of it as a small, thread local (or async local) envelope that the SDK carries alongside whatever code is executing right now. The envelope holds, at minimum, the currently active span, which itself carries the trace ID and span ID that identify where in the trace tree you are.

When you call, the SDK does not just create a span in isolation. It looks into the current context, finds the parent span ID sitting there, and assigns that as the parent span id of the new span. This is how the tree gets built automatically. You do not have to manually thread parent IDs through every function call. The context carries that information invisibly alongside the code.

When the span ends, the SDK restores the context to what it was before, typically the parent span becomes active again. Context is a stack. Every new span you start pushes onto it; every span you end pops off of it.

This works beautifully inside one process. The moment you cross a process boundary, making an HTTP call, publishing to a message queue, triggering an async worker, you have a problem. The new process has a completely empty context. It does not know about the trace already in flight. Its tracer will generate a brand new trace ID for whatever spans it creates. The tree breaks.

The boundary problem in full.

Consider Service A receiving an inbound HTTP request. A's SDK creates a root span, puts it in the context, and starts executing. Part of that execution involves calling Service B over HTTP. B is a separate process. When B's server receives that HTTP request, B's SDK looks at B's local context, which is empty, because this is a fresh worker thread or coroutine that has never seen any trace. B's SDK creates a new root span with a new, random trace ID. Everything B does from that point forward belongs to a separate trace that has no connection to A's trace.

When the call graph is later visualized, you see A's trace, complete from A's perspective, and separately, B's trace, complete from B's perspective. The critical fact that B was called by A, that B's latency is a contributing factor to A's total latency, that B's error caused A's error, all of that is gone. You have fragments where you need a whole.

Propagation: the serialize out / read in dance.

The fix is straightforward to describe: before Service A sends the HTTP request to Service B, it must serialize the currently active context onto the request. When Service B receives that request, it must read the serialized context and resume it, creating any new spans as children of the span described in the incoming context.

This two step, serialize out on the sender side, read in on the receiver side, is context propagation.

The exact format used for serialization is called a propagator. Different systems have used different propagator formats over the years. The one you should assume everywhere today is the W3C Trace Context standard, which defines two HTTP headers: traceparent and tracestate.

W3C Trace Context: traceparent and tracestate.

The traceparent header encodes four fields separated by hyphens:
A version byte (currently always ).
The trace ID, a 128 bit identifier, hex encoded, 32 characters. This is the glue that joins all spans of one request into one trace.
The parent span ID, the 64 bit ID of the span that is currently active in the sender. This becomes the parent span id of the first span the receiver creates.
The trace flags, one byte of bit flags. The only bit currently specified is bit zero, the sampling flag.

A real traceparent looks like this (not a specific version, just the structure):

The tracestate header is the companion. It carries vendor specific or additional metadata alongside traceparent. Its value is a comma separated list of pairs. If you are using a backend that needs to attach routing hints or additional context, it puts them here. Critically, a proxy or intermediary must preserve tracestate even if it does not understand its contents. Dropping tracestate while passing traceparent is a common mistake and can cause vendor specific features to silently break.

When it works and when it fails.

When propagation works correctly, Service B receives the traceparent header, extracts the trace ID and parent span ID, and creates its first span as a child of that parent span ID. From the trace backend's perspective, Service A's span and Service B's first span are linked into one tree. The waterfall view shows A's bar, and underneath it, B's bar starting where A made the call. Causality is visible.

When propagation fails, B creates a new root span with a fresh trace ID. The trace backend sees two unrelated traces. There is no way to join them after the fact, the information that would link them was never written anywhere.

Inject on the way out, extract on the way in, this is the entire propagation contract.

The failure is silent. No error is thrown. No warning appears. The tracer happily creates spans, the backend happily stores them, and the only indication something is wrong is that your traces look weirdly shallow and your services look weirdly disconnected in the dependency graph.

The sampling flag and why it propagates.

The sampling flag in traceparent is a single bit. When set to, it signals that the trace originator decided to keep this trace. When, it signals keep or drop is not decided or the trace was dropped.

Why does this matter downstream? Because if every service made its own independent sampling decision, you would get partial traces. Service A might keep one percent of traces. Service B might keep a different one percent. The intersection, traces that both A and B kept, would be tiny and statistically misleading. Worse, you would often have A's spans with no corresponding B spans, meaning the trace is structurally broken even when stored.

The sampling flag lets the decision propagate. Once the originating service (or head sampler) decides to keep a trace, it sets the flag, and every downstream service that reads traceparent should honor that decision. The whole trace either gets kept or gets dropped, not random subsets of it. This is the foundation for understanding rung 8's discussion of head sampling versus tail sampling, the flag is the mechanism, and the sampling strategy determines when and how the flag gets set.

Failure modes: where propagation actually breaks.

Understanding where propagation breaks is more valuable than understanding the happy path. Most real world trace fragmentation comes from a small set of predictable failure modes.

Message queues and async messaging.

HTTP clients instrumented by auto instrumentation typically inject traceparent into outgoing headers automatically. But a message queue is not an HTTP call. Publishing a message to Kafka, RabbitMQ, SQS, or any similar system is a different operation: you create a message, you call a publish API, the message sits in a queue, and later, possibly minutes or hours later, possibly on a different machine, a consumer picks it up and processes it.

The queue does not understand traceparent. There is no standard mechanism that automatically carries trace context through message metadata unless you explicitly put it there. Most queue client libraries, even when instrumented, create a producer span when the message is published and a consumer span when the message is consumed, but the two spans belong to different traces unless you explicitly propagate the trace context through the message's metadata or header fields.

The producer must read the current context, serialize it, and write it into the message payload or message headers (most queue systems support per message header maps). The consumer must read those headers, deserialize the context, and set it as the active context before processing begins. If either side skips that step, the consumer starts a fresh root trace and the link to the producer, and to the upstream request that triggered the publish, is gone.

Batch jobs are even trickier. A batch job that processes a hundred messages in a loop could reasonably be treated as one trace (one trace per batch) or as a hundred traces (one per message). There is no universally correct answer. The important thing is that it is an explicit decision, not an accident.

Fire and forget calls.

A common optimization pattern: instead of waiting for a downstream service to respond, you fire off a call and immediately return to the caller. The downstream work happens asynchronously, possibly long after the original request has finished. From the tracing perspective, the original trace is over before the downstream work completes. Even if you propagate traceparent into the fire and forget call, the downstream spans will complete after the parent span is closed, which causes some backends to display them as orphaned or out of tree.

The honest representation is a link rather than a parent child relationship. OTel supports span links, a mechanism for pointing from one span to another across trace boundaries, when the relationship is causal but not strictly parent child. For fire and forget patterns, a link from the async span back to the originating span conveys the causal relationship without implying synchronous nesting.

Libraries and frameworks that rebuild requests.

Certain middleware layers, caching proxies, or HTTP client wrappers will read an incoming request and create a new outgoing request rather than forwarding the original. When they do this naively, they copy headers they know about and drop headers they do not recognize. If the library predates W3C Trace Context, or if it was written by someone who did not know about trace propagation, traceparent and tracestate may simply be omitted from the rebuilt request.

This is hard to detect from the outside. The trace looks fine up until the point where the unaware library is in the call path, then fragments. The fix is to identify those libraries and either configure them to pass arbitrary headers through, or add explicit propagation by injecting context into the request that the library is about to send.

Async and thread pool boundaries inside one process.

This failure mode surprises people because it happens entirely within one service, not across a network boundary. It is worth dwelling on.

When you create a thread pool, a Go goroutine, a JavaScript promise chain, or any other async unit of work, the new execution context starts blank unless you explicitly copy the current context into it. The OTel SDK typically provides utilities for doing this, wrapping a function to capture and restore context, or passing a context object explicitly. But if you create a raw goroutine, a raw CompletableFuture, or a raw worker thread without propagating context, the new execution context has no active span. Any spans created inside it will be root spans, new traces, even though they are logically part of the same request.

The result is that even a single service can fragment its own traces. A request comes in, the service starts a span, and then hands off work to a thread pool. The thread pool worker starts a new root trace. The span the service started and the spans the worker created are visible in two separate traces. Latency analysis becomes impossible because no tool can see the causal chain.

This is not a propagation across network problem. It is a propagation across execution context problem. The solution is always the same: capture the current context before spawning async work, and restore it inside the async work before creating any spans.

Baggage: propagating application data alongside context.

W3C Baggage is a second propagation mechanism, distinct from Trace Context. Where traceparent carries the trace identifiers, Baggage carries arbitrary application level key value pairs that you want available at every downstream service without having to pass them explicitly through every function signature.

Common use cases: a tenant ID that needs to be accessible deep in a call graph for logging and attribution; a feature flag or experiment ID that needs to be readable by downstream services; a session or user identifier that should flow through for compliance logging.

Baggage is propagated automatically once set. Any span, log, or piece of code in any downstream service can read the baggage values by inspecting the current context. Across network hops, the OTel SDK serializes baggage into a baggage header and deserializes it on the other side.

This sounds convenient, but it comes with significant caveats that are worth understanding before you start storing things in it.

First, every baggage item rides every hop. If your baggage contains a large value, a serialized object, a long string, that value is serialized into every outgoing HTTP header, every queue message header, every cross service call. Multiply that by every request in your system and the overhead becomes real.

Second, baggage reaches untrusted systems. If your call graph passes through a third party service, an external API, or a service owned by a different organization, baggage headers go along for the ride. If baggage contains anything sensitive, user data, internal identifiers, security tokens, you have just leaked that data to a third party. Unlike span attributes, which stay inside your telemetry backend, baggage is on the wire.

Third, baggage is distinct from span attributes. Setting a value in baggage does not make it an attribute on any span. If you want it to show up in trace queries, you still need to explicitly read it from context and record it as a span attribute. Baggage is a carrier mechanism, not a telemetry mechanism.

The practical rule: put in baggage only what is small, non sensitive, and genuinely needed by multiple downstream services. Put everything else in span attributes on the specific span that generates it.

The Workflow (Copy This).

This workflow produces the propagation map that is this lesson's handle. It is most useful as a deliberate exercise for a real system you work on, something you can run in a design review or incident retrospective to find the fragmentation point before it causes a production outage.

Step 1: List every service and component in your request path.

Start with the outermost entry point, the browser, the mobile client, the external API caller. Follow the request forward through every hop it takes: API gateway, auth service, backend services, databases, caches, external APIs, async workers. Include components you do not own: third party payment processors, CDN edges, feature flag services. Do not skip anything because it feels minor. Minor hops are where propagation gaps hide.

Step 2: For each hop, classify the transport.

Label each arrow between components:
Synchronous HTTP or gRPC (the happy path, auto instrumentation usually handles this)
Synchronous TCP or raw socket (probably not auto instrumented)
Message queue / pub sub (requires explicit metadata propagation)
Event bus (same as queue, requires explicit propagation)
Async worker / thread pool / goroutine / promise chain within one service
Batch job or scheduled task
Fire and forget call
Third party / external service (baggage security boundary)

Step 3: For each hop, mark whether traceparent is propagated.

For each arrow you drew, answer honestly: does traceparent actually travel across this boundary? Check the code, not the assumption. Common traps: "our HTTP framework auto instruments so of course it propagates", verify this is true for your specific client library version. "We use a queue SDK that's OTel instrumented", verify the producer is injecting headers and the consumer is extracting them.

Mark each hop: propagated (green), not propagated (red), or unknown (yellow).

Step 4: Identify the most likely fragmentation point.

Look at your map. Any red or yellow hop is a potential fragmentation point. If you have multiple, rank by traffic volume, the highest traffic gap will fragment the most traces. If you have a queue between your API tier and your worker tier and it is red, every single asynchronous trace in your system is currently fragmented. That is usually the answer.

Step 5: Write the fix.

For each fragmentation point you identify, write down the specific change needed:
For a queue: which field in the message metadata will carry the serialized context? What specific API calls in the producer inject it? What specific API calls in the consumer extract it?
For an async boundary in code: which context copy/propagation utility does your SDK provide? Where in the spawn call does it need to be invoked?
For a library that strips headers: is there a configuration option to allow unknown headers through? Is there an explicit injection point after the library reconstructs the request?

The fix should be specific enough that a different engineer could implement it without asking you questions.

Produce the Artifact.

Here is the propagation map template. Fill it out for a real request path in your system, pick the most important user facing request if you are unsure where to start.

When you fill this out for a real system, the propagation map is also a conversation artifact. Walk through it with the team that owns each service. The red hops will generate immediate, actionable work. The yellow hops will generate useful conversations about whether auto instrumentation has actually been confirmed to work end to end. The baggage audit will often reveal items that crept in over time and are now silently riding every request with nobody remembering why.

Pitfalls.

Pitfall 1: Assuming HTTP auto propagates everywhere

The tell: your traces look complete across your HTTP services but fragment completely when you add any queue based or async component. You assume propagation is working everywhere because it works for the easy case.

Fix: explicitly audit every non HTTP transport. HTTP auto instrumentation handling traceparent injection does not imply that your queue library, your batch job framework, your WebSocket handler, or your server sent event stream is doing the same. Each one requires its own explicit check. The propagation map exercise exists to make this audit methodical rather than assumed.

Pitfall 2: Losing context across async execution boundaries within one service

The tell: a service has spans for the inbound request handling, then a gap, then spans from a worker that look like a fresh root trace with no parent. Everything is in the same service but split across two traces. Latency numbers for the async work are disconnected from the end to end trace.

Fix: before spawning any async work, whether a goroutine, a thread pool task, a Promise, a task queue item, capture the current context explicitly and restore it at the start of the async unit. Every OTel SDK provides utilities for this. The exact API differs by language. The invariant is the same: async execution contexts are blank by default; you must carry the baton across the hand off explicitly.

Pitfall 3: Dropping tracestate while passing traceparent

The tell: traceparent propagates correctly so traces join up in the trace UI, but vendor specific features, custom sampling behavior, specific routing hints, certain Collector features, stop working. The problem is invisible in the basic trace view.

Fix: whenever you manually propagate context (writing header values yourself rather than using the SDK's inject/extract APIs), always propagate both traceparent and tracestate together, even if you do not understand or use tracestate values. If your code reads traceparent and writes it to a new request, add the same handling for tracestate. Better still, use the SDK's TextMapPropagator inject/extract APIs rather than writing headers by hand, they handle both headers automatically.

Pitfall 4: Putting sensitive data in baggage

The tell: a team starts using baggage to pass a user's session token, internal authentication state, or PII through the call graph because it is convenient. For a while nothing goes wrong. Then the call graph starts including calls to a third party service, and baggage headers go with them.

Fix: treat baggage as a shared, semi public carrier. Before adding any item to baggage, ask: "If this value appeared in a third party's access logs, would that be a problem?" If yes, it does not belong in baggage. Use span attributes for telemetry data (it stays in your backend). Use explicit function parameters or request metadata for values that need to flow through business logic. Reserve baggage for genuinely benign, small, cross cutting identifiers like tenant IDs or experiment names, and even then, explicitly list the boundary at which baggage stops being propagated.

Pitfall 5: Confusing baggage with span attributes

The tell: a developer adds a value to baggage believing it will appear on downstream spans in the trace UI. They look for it in trace queries and cannot find it anywhere. The baggage was propagated correctly but nothing recorded it as telemetry.

Fix: baggage and span attributes are different mechanisms with different purposes. Baggage is a carrier, it moves values around in process and across hops. Span attributes are telemetry, they get recorded in the trace store and become queryable. If you want a baggage value to appear in trace data, you must explicitly read it from context and record it as a span attribute on the specific span where it is relevant. This is a deliberate act. It is not automatic.

Pitfall 6: Manual header copying that reconstructs only part of the context

The tell: a developer writes code to manually propagate trace context, they read traceparent from an incoming request and write it to an outgoing one. This works for the single hop case. It stops working when the system adds a second layer of propagation, or when a new OTel feature relies on additional propagators beyond traceparent/tracestate.

Fix: use the OTel SDK's inject and extract methods, the TextMapPropagator API, rather than reading and writing header names by hand. These methods are configured with the full set of propagators the SDK is registered to use. They handle traceparent, tracestate, the baggage header, and any additional propagators in one call. Manual header copying is fragile and will drift out of sync as the SDK evolves. If you find yourself writing by hand, that is a smell, there is almost certainly an SDK method that handles this correctly.

Terms Used.
Context, the in process carrier of the currently active span and its trace/span IDs, so any new span auto attaches to the right parent. A stack that is pushed when a span starts and popped when it ends.
Context propagation, serializing context across a network or async boundary so a downstream service continues the same trace instead of starting a new one. The two step: inject on the sender side, extract on the receiver side.
W3C Trace Context, the standard wire format for propagation, using the traceparent and tracestate HTTP headers. The default propagator in OTel.
traceparent, the W3C Trace Context header carrying the trace ID, parent span ID, and sampling flag across a hop. The four fields: version, trace id, parent span id, trace flags.
tracestate, the companion W3C header carrying vendor specific or additional trace state alongside traceparent. Must be preserved by intermediaries even if its contents are not understood.
Baggage, a mechanism to propagate arbitrary application key value pairs (e.g., tenant ID) alongside trace context across hops, with cost and security caveats. Distinct from span attributes; does not automatically become telemetry.
Sampling flag, the bit in traceparent that propagates the keep/drop decision so all spans of a trace agree on whether to be recorded. Prevents partial traces from inconsistent per service sampling.
Span, the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.
trace id, the identifier shared by every span in one trace, the key that links them into a tree.
parent span id, the field on a span pointing to the span that called it, establishing the parent child trace tree.
Span attributes, key value pairs on a span describing the work. Recorded as telemetry in the trace store. Distinct from baggage.
Trace, the record of a single request's journey across every service and operation it touched, represented as a tree of spans.
Instrumentation, the act of adding code or agents that make a system emit telemetry.
OpenTelemetry (OTel), the open, vendor neutral standard, data model, and toolkit for producing telemetry, decoupling generation from the backend destination.

Going Deeper.

Read:
The W3C Trace Context specification is short and worth reading once in full, it clarifies exactly what each field in traceparent means and what the requirements are for intermediaries. The W3C Baggage specification is equally brief and defines the precise security model. Both are published at w3.org. The OTel specification's context propagation section describes the TextMapPropagator API and explains the inject/extract contract.

Practice:
Take one real request in a system you work on, ideally one that spans at least two services, and run the propagation map exercise from the workflow section above. Do not trust assumptions; look at the actual headers. If you can inspect traffic with a proxy or a tracing debugger, verify that traceparent appears on outgoing requests and that the trace IDs match what the upstream service sent. If you have a message queue in the path, verify that the trace context actually appears in the message metadata, not just the HTTP call that triggered the publish.

Try deliberately breaking propagation and watch the trace fragment. Start a span, spawn a goroutine or async callback without capturing context, create a span inside it, and observe in your trace backend that the inner span appears as a root span disconnected from the outer one. Then fix it with the SDK's context propagation utility and verify the trace joins up. Seeing the before and after in a real trace UI cements the concept better than any description.

Bridge to Rung 5:
Now that you understand how one request stays one trace across every hop, context in process, propagation across boundaries, W3C headers on the wire, the next question is: who creates the spans in the first place? So far this lesson has assumed spans exist to be propagated. Rung 5 asks how you decide to create them and what they should contain. The key tension is between automatic instrumentation, which gives you broad coverage over known libraries for free, and manual instrumentation, which gives you business meaningful spans around the logic that only you understand. The API/SDK split, the design that lets you instrument library code without forcing a backend on anyone who imports your library, is also Rung 5's territory. Once your traces are whole end to end (Rung 4), Rung 5 is about making them rich.


Part 9. Instrumentation Auto Vs Manual.

L05, Instrumentation: Auto vs Manual.
The spectrum from zero code breadth to hand crafted meaning: auto instrumentation covers every standard library entry point for free; manual instrumentation turns a trace from a list of HTTP and SQL calls into the story of what the system actually tried to do, and the API/SDK split is the design choice that makes both safe to use in shared code.

Tier: Intermediate Lesson handle: An instrumentation plan for one service: a table of what auto instrumentation covers out of the box, three manually added spans at business meaningful boundaries with their attribute lists, and a note on where the API/SDK split protects shared code consumers.

Intuition.

Imagine you move into a new house and hire a home security company. On the first day, their crew wires every exterior door, every ground floor window, and the garage with sensors. You did not have to think about it. The crew knows what standard entry points look like, they have done this a thousand times, and they cover all of them in a morning. That is your auto instrumentation layer: broad, cheap, opinionated about what matters, and complete for everything the vendor already knows about.

But you also own something the crew knows nothing about: a small fireproof safe bolted to the floor of the study closet. The crew will never wire a sensor to it because they have no idea it exists, let alone that it is the thing you actually care about most. If someone breaks in through a window the crew already covered, climbs upstairs, finds the closet, and opens the safe, every motion sensor on every door will be completely silent. The crew covered the plumbing. They did not cover the meaning.

So you buy a camera, mount it yourself over the safe, and label the feed "safe room." Now you have both: the perimeter sensors give you broad, automatic coverage of all the ordinary entry paths, and the camera gives you the precise, business meaningful view of the one place only you knew to watch.

That is the whole lesson. Auto instrumentation is the crew wiring the standard entry points, web servers, HTTP clients, database drivers, message queues, all the library level plumbing. Manual instrumentation is the camera you place over the safe: a span you open yourself around validateCart, applyDiscount, authorizePayment, named by your domain, carrying the attributes that mean something to your business. Neither replaces the other. A mature instrumented service has both, placed deliberately.

What's actually happening.

Auto instrumentation: agents and instrumentation libraries.

When a framework or language ecosystem adopts OpenTelemetry, someone, either the library author or the OTel project's contrib maintainers, writes instrumentation that hooks into the framework's extension points. For a web server this might be middleware. For an HTTP client it might be an interceptor or a monkey patch. For a database driver it might be a wrapper around the execute call. For a message consumer it might be a decorator around the handler. These hooks emit spans automatically: one span per inbound request, one span per outbound HTTP call, one span per database query, and so on.

In some languages (Java is the canonical example) this goes even further: a Java agent attached at JVM startup can rewrite bytecode for supported libraries without any code change at all. In Python, Ruby, and Node there are packages you install and register at startup that patch the libraries. In Go the story is slightly different because the language does not support runtime bytecode injection, so instrumentation there is more often compile time library wrapping, but the effect is the same, you wire it once at startup and it quietly covers everything the library author anticipated.

The result is immediate breadth. A brand new service with zero existing telemetry can go from nothing to fully traced HTTP flows, database queries, and outbound calls in the time it takes to add one dependency and a few lines of startup configuration. For brownfield teams inheriting large codebases, this breadth is the single biggest lever they have.

The hard ceiling of auto instrumentation.

The breadth is real, but the ceiling is just as real. The agent knows what it was programmed to know. It understands HTTP, SQL, gRPC, and Kafka at the protocol level. It does not understand validateCart. It does not know that your service applies three kinds of discount in sequence and that the third one occasionally silently fails. It does not know that the payment provider attribute on the span is important for your SLO slicing. It cannot tell the difference between a successful authorization and a declined one at the business level, it only sees whether the HTTP call to the payment processor returned a 200.

This creates a characteristic symptom: auto only traces that look technically complete but explain nothing. You can see a 400ms span named. Under it you can see a 12ms database read and a 180ms outbound HTTP call to a payment processor. What you cannot see is that 200ms of that 400ms was spent in a coupon validation loop that ran eight times because of a subtle cache miss. That loop shows up as nothing, it is pure application logic, invisible to the agent.

The traces are not wrong. They are just shallow. They answer the question "what IO did this request touch?" but not "what did the system try to do and where did it go sideways?"

Manual instrumentation: making traces meaningful.

Manual instrumentation is the act of opening spans yourself around the parts of your code that have business meaning. This does not mean instrumenting every function. It means identifying the decision points, the retry loops, the validation gates, the major state transitions, the moments where, if something goes wrong, you will wish you had a named span with context to look at.

A manually created span has the same structure as any other span: a name, a start time, an end time, a status, and a set of attributes. The name is where business meaning lives, cart.validate, discount.apply, payment.authorize are immediately understandable in a trace waterfall, whereas the SQL query text buried in a db.query span tells you what the database did but not why.

Attributes are where domain context lives. The auto instrumentation layer will put http.response.status code and db.statement on its spans. Your manual spans carry order.id, discount.code, discount.amount cents, payment.provider, payment.outcome, the vocabulary of your domain. When an on call engineer opens this trace at 2 AM, those attributes let them read the story: the order ID to cross reference in other systems, the discount code that triggered the unusual path, the payment provider that started returning errors.

Recording exceptions on manual spans is equally important. When you catch an exception inside a span, recording it (the OTel API has a recordException method) attaches the exception type, message, and stack trace to the span as a structured event. Setting the span's status to error means the trace waterfall will highlight this span as the failure point. Without those two calls, an exception might be silently swallowed from the trace's perspective, the span completes with no indication anything went wrong, even if your logs are full of stack traces.

A manual span pairs business meaningful attributes with explicit exception recording, the two calls auto instrumentation cannot make for you.

The spectrum, not the binary.

It helps to resist the framing of "auto vs manual" as a choice you make once. It is a spectrum you navigate per service and per code path.

At one end: a thin API gateway that mostly proxies requests. Auto instrumentation might give you ninety percent of the value with no manual work at all, it is plumbing all the way down.

At the other end: a pricing engine with complex rule evaluation, multi step discount cascades, and external provider fallbacks. Auto instrumentation will show you the skeleton (the DB calls, the HTTP calls), but the meaning lives entirely in the business logic. Here, manual spans around each pricing stage carry most of the observability value.

Most services live in the middle. A typical pattern is: let auto instrumentation cover all the library level IO, then add manual spans at three to five major business boundaries where the trace would otherwise be unreadable, the boundaries where, if a span were missing, you could not tell from the trace alone what the system tried to do.

The API/SDK split: the load bearing design choice.

This is the part of OTel's architecture that most engineers overlook until they try to instrument a shared library and realize why it matters.

The OTel API is a thin, lightweight, stable interface for creating spans, recording metrics, and reading/writing context. It has no opinions about where telemetry goes. It has no configuration for exporters or samplers. It is, on its own, essentially a set of no ops, unless something configures an SDK behind it.

The OTel SDK is the full implementation: the tracer provider with its sampler, the span processors (batch, simple), and the exporters (OTLP, console, whatever). The SDK is configured once, at process startup, by the application owner.

The separation is deliberate and has one primary payoff: a library author can instrument their code against the API, open spans, set attributes, record exceptions, without forcing any particular backend, or any telemetry at all, on the people who use the library.

Consider what happens without this split. If a database driver or an HTTP client baked an SDK into its dependency tree and configured its own exporter, every application that imported it would suddenly have an exporter running, sending data somewhere, possibly conflicting with the application's own telemetry setup. That is intolerable. Library authors have historically avoided adding observability precisely because the cost to consumers was too high.

With the API/SDK split, a library author depends on the OTel API only. When the library runs inside an application that has configured an OTel SDK, its spans flow through that SDK, route to whatever exporter the application chose, and contribute to the application's traces. When the library runs inside an application that has not configured any SDK, or in a test, the API's calls are cheap no ops. Nothing is exported. Nothing breaks. The library author pays no cost to consumers.

This is what makes "instrument once, decide destination later" real and safe. A shared internal library can be fully instrumented and its spans appear naturally in whatever service uses it, inheriting that service's sampling and exporter config. The library does not need to know or care.

The practical implication for a service author: when you write instrumentation code in a shared module, use only the OTel API surface. Never configure an SDK, never reference an exporter, never set a sampler. Those decisions belong exclusively in the application's startup path, not in shared code.

The workflow (copy this).

Goal: produce an instrumentation plan that gives your service both breadth (auto) and meaning (manual) without over engineering either.
Inventory your stack. List the frameworks, HTTP clients, database drivers, and messaging libraries your service uses. For each, check whether an OTel instrumentation library or agent covers it. The OTel project and most major vendors maintain registries of supported instrumentation. If it is on the list, you get spans for it automatically once the agent or library is wired up at startup. Mark it "auto covered."
Stand up the auto layer first. Add the instrumentation package(s) for your language, wire the agent or registration call at startup, point the exporter at a local Collector or console, and run a single real request. Look at what comes out. You will typically see: one root server span for the inbound request, child spans for each outbound HTTP call, child spans for each database query. This is your baseline.
Read the trace as if you are on call at 2 AM. Pretend you have never seen this codebase and something is slow. Can you tell from the trace alone what the service was trying to accomplish? Where would you be lost? Each place where you shrug and say "I have no idea what this service was doing here" is a candidate for a manual span.
Identify three to five business boundary spans. Name them by what the system is doing, not what the code is doing. cart.validate not CartValidator.validate. payment.authorize not HttpClient.post. discount.apply not. These are your manual instrumentation targets.
For each manual span, list the attributes it should carry. Think about what an on call engineer would want to look up: IDs (order ID, user ID, tenant ID), outcomes (did this succeed or fail at the business level, not just the HTTP level), values (amount, count, type). Limit yourself, five to ten well chosen attributes per span are vastly more useful than thirty noisy ones.
Identify exception recording points. For each manual span that wraps a step that can fail meaningfully, make sure you record the exception and set the span status to error when it fails. This is often forgotten and it is one of the highest value habits to build.
Check for shared code. If any of your manual spans live in modules that are shared across multiple services, confirm that you are using only the OTel API (no SDK, no exporter configuration) in those modules. Document this constraint in the module's readme or as a comment near the instrumentation code.
Document the plan. Produce the artifact below. It is the single document that tells a new team member (or future you) why the traces look the way they do and what each manual span is for.

Produce the artifact.

An instrumentation plan for one service. Fill this template in for your own service.

Pitfalls.

Pitfall 1: Relying on auto instrumentation alone and wondering why traces don't explain anything

The tell: your traces show a wall of db.query and http.client spans but no span is named after anything in the product spec. When an incident happens, you can see that the request was slow, but not which business step was responsible. Engineers end up going back to logs to reconstruct what happened, defeating the purpose of having traces.

Fix: treat auto instrumentation as the foundation, not the finished product. Do the "on call read" step, load a trace and ask whether you could diagnose a real incident from it with no other context. If the answer is no, you have found your manual instrumentation targets.

Pitfall 2: Over instrumenting manually and drowning in noise

The tell: there are spans for every private method, every helper function, every loop iteration. The trace waterfall is hundreds of rows deep. It takes longer to find the relevant span than it would to read the source code. Worse, every refactor breaks the span structure, so the instrumentation becomes a maintenance burden rather than an asset.

Fix: manual spans belong at business boundaries, not implementation boundaries. A function that could be renamed or moved without the product's behavior changing probably does not need its own span. Aim for a trace that reads like a product specification, not like a call stack. Five meaningful spans beat fifty noisy ones.

Pitfall 3: A shared library hard wiring an SDK or exporter onto its consumers

The tell: a library in your internal registry configures a tracer provider, sets a sampler, or registers an exporter in its initialization code. Services that import it suddenly have telemetry going somewhere unexpected, or the library's SDK configuration conflicts with the application's own SDK setup, producing duplicate spans or broken traces. In some cases the library's exporter silently fails and swallows errors.

Fix: any code that lives in a shared module must depend only on the OTel API. SDK configuration (sampler, processor, exporter) belongs exclusively in the application's startup path. Put a comment and a lint rule if your organization's conventions allow it: "this module uses the OTel API only; never configure a provider here."

Pitfall 4: Forgetting to record exceptions and set span status on error

The tell: your logs are full of stack traces for a given error, but when you look at the trace, the span in question shows status unset and no events. The waterfall shows no red spans. A junior engineer looking at the trace concludes everything succeeded, even though the service returned a 500. The trace and the logs tell contradictory stories.

Fix: any time you catch an exception inside a span, or detect a business level failure that should mark the span as failed, make two calls: record the exception (attaches the exception type, message, and stack to the span as a structured event) and set the span status to error with a description. These two calls together make traces and alerts trustworthy. Without them, error detection via traces is unreliable.

Pitfall 5: Double instrumentation, auto and manual both covering the same call

The tell: your trace shows two spans for the same database call, one from the auto instrumentation layer (named db.query with the SQL text) and one from a manual span you added (also wrapping the same call, perhaps trying to give it a better name). You end up with nested duplicates, inflated latency accounting, and confusion about which span to look at.

Fix: understand what the auto layer covers before adding manual spans. If the auto instrumentation already produces a span for a given call, add context to it via attributes rather than wrapping it in a second span. Manual spans should cover business logic that sits between library calls, not the library calls themselves. When in doubt, look at the auto only trace first, identify the gaps, and instrument those gaps, not the already covered points.

Pitfall 6: Naming spans after implementation details instead of business actions

The tell: the trace waterfall shows spans named OrderService.process, DiscountRepository.findAll, HttpClient.executeRequest. These names mean something to an engineer who wrote this code last week, but they are opaque to anyone else, and they are coupled to the class structure, so every refactor breaks them. More importantly, they answer "what code ran?" not "what was the system trying to accomplish?"

Fix: name spans after business actions and domain concepts: order.process, discount.evaluate, payment.authorize. These names survive refactors, communicate intent to anyone reading the trace, and form a vocabulary that can be shared across services. Think of the span name as the line item on a receipt, not the function name in the call stack.

Terms used.
Instrumentation, the act of adding code or agents that make a system emit telemetry.
Automatic (zero code) instrumentation, an agent or instrumentation libraries that patch known frameworks and clients to emit spans with little or no code change; broad but library bound.
Manual instrumentation, developer written spans, attributes, and exception recording around business logic the auto layer cannot see.
OTel API, the lightweight programming surface application and library code depends on to create spans and metrics, independent of any backend.
OTel SDK, the configured implementation of the API (samplers, processors, exporters) wired in once at process startup.
API/SDK split, OTel's design separating the API (depended on by code) from the SDK (the runtime implementation), so libraries can be instrumented without forcing a backend on consumers.
Span, the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.
Span attributes, key value pairs on a span describing the work (e.g., http.route, db.statement, order.id).
Span status, a span's outcome marker: ok, error, or unset.
Span kind, the role of a span: server (received work), client (called out), producer/consumer (async messaging), or internal (in process).
Trace, the record of a single request's journey across every service and operation it touched, represented as a tree of spans.
Trace waterfall, the UI rendering of a trace as nested time bars; the wide bar that starts late owns the latency.
Semantic conventions, OTel's standardized dictionary of attribute names and span naming rules so telemetry is consistent across languages, libraries, and vendors.
Telemetry, the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.
Signal, OTel's term for a category of telemetry (logs, metrics, traces) treated as first class under a shared data model.
Resource, the set of attributes describing the entity that produced telemetry (service.name, environment, version, host), tagged onto every signal.
OpenTelemetry (OTel), the open, vendor neutral standard, data model, and toolkit for producing telemetry, decoupling generation from the backend destination.
Observability, the property of being able to ask new, unanticipated questions about a system purely from the data it already emits, without shipping new code to investigate.

Going deeper.

Read:
The OTel specification's section on the API vs SDK contract is the primary source for understanding the no op guarantee. The specification is maintained at opentelemetry.io and is the ground truth for any language implementation.
Your language's OTel contrib repository lists every auto instrumentation library available for that ecosystem. Reading the list is itself a useful exercise, it tells you exactly where your coverage ends.

Practice:
Take an existing service, enable auto instrumentation only, generate ten different requests, and export the traces to a console or local Jaeger instance. Write down every place in the trace where you could not tell what the system was trying to do. That list is your manual instrumentation backlog.
Instrument a shared internal module against the API only, then run it inside two different services that each configure different exporters. Confirm the module's spans appear in both backends without any change to the module.
Deliberately cause a business level failure (a declined payment, an invalid coupon code) and verify that the trace shows a red span, a recorded exception event, and a span status of error, not just an HTTP 4xx from a downstream call.

Bridge to Rung 6:
Your spans now carry business meaning, they have names and attributes that tell the story of what the system tried to do. But spans alone are not enough. Complex failures leave breadcrumbs across both traces and logs: the trace shows which step failed; the logs carry the specific error message, the payload that triggered it, the exact line of code. Rung 6 is about making logs first class and joinable: structuring them as key value records instead of free text, stamping every log line with the active trace id and span id, and building the pivot from a slow or errored span straight to the log lines that explain it. The instrumentation work you did here, adding order.id and payment.provider to spans, also tells you exactly which fields belong in your structured logs. The two investments reinforce each other.


Part 10. Structured Logging And Correlation Ids.

Structured Logging & Correlation IDs.
The pivot move: Stamping trace id and span id onto every log record turns three disconnected tools into one correlated investigation, and it only works if the logs were structured in the first place.

Tier: Intermediate Lesson handle: Convert five free text log statements into structured records, define the standard field set every log should carry (including trace id, span id, and a correlation ID), and write a before/after showing one debugging pivot from a slow span to its correlated logs.

Intuition.

Imagine you work in a library, but this library was built in two different eras.

The old wing was built before the catalog existed. Books arrived and someone shelved them by feel, spine out, in rough chronological order of acquisition. There is no index. If you know the exact title and roughly when it came in, you can find it. If you want everything about a topic, or everything by a certain author, or everything tagged "database internals," you walk the shelves, pull books at random, squint at the spine, and hope. For a small collection it's fine. For ten million volumes, it's a room of loose papers you can only skim.

The new wing was built catalog first. Every book that arrives gets a card filed under: title, author, subject, acquisition date, call number, edition, language, shelf location. You can ask: "Find me all books about database internals in English published after 2018 that are currently on loan." The catalog executes the query. You walk to the shelf knowing exactly what you'll find.

Free text logs are the old wing. You write and that sentence lives in a stream of millions of similar sentences. You can grep for it if you know what string to look for. You cannot aggregate across it, cannot group by user, cannot count failures by order value range, cannot join it against anything. At 3 a.m. while a production incident is live and a million lines are scrolling, you are walking the shelves blind.

Structured logs are the new wing. The same event becomes fields. Now a backend can index those fields. A query engine can group by outcome, bucket by amount usd, filter to a single user id. You arrive at the answer in seconds instead of minutes. And more importantly, when OTel stamps trace id and span id onto every record, you can cross reference: from a slow span in the trace waterfall, click straight to the exact log lines that span produced. Not "logs from that service around that time", the exact lines, with no guesswork. That is the catalog lookup.

The rule is simple enough to tattoo on the inside of your wrist: variable data goes in fields, never interpolated into the message string. The message is a static template, the label on the shelf. The fields are the metadata that make the book findable.

What's actually happening.

Free text logs: why they fail at scale.

A free text log line is a string. It is, at best, greppable. Given a known pattern, an exact error message, a UUID you already have, you can find it with grep or a full text search index. But the moment you want to aggregate, you're stuck. How many requests failed for user 4421 this hour? What is the p95 time for order placement? Which tenant produced the most errors today? None of those questions are answerable from free text without either parsing the string at query time (fragile, slow, expensive) or giving up.

The other failure mode is interpolation. When you write:

order id and user id are now glued into the message string. They are not fields. If you change the message wording slightly across services, or across versions of the same service, your grep breaks. Your dashboards break. The data is in the string, but it is not accessible as data.

At low volume, free text logs are fine. They are human readable, quick to write, and cheap to search. This is why so many codebases are full of them, they work until they don't, and the moment they stop working is always during an incident when the cost of them is maximized.

Structured logging: the one rule.

Structured logging is not a framework or a protocol. It is one rule applied consistently: emit log records as key value pairs, with variable data in fields. The message field (often event or message) should be a static or near static string that categorizes the event. The variable parts, IDs, amounts, durations, statuses, hostnames, belong in named fields alongside it.

In JSON form, the structured version of the order failure looks like this:

Now a backend can index user id, order id, failure reason. You can group by failure reason, filter to a user id, aggregate amount usd. The event is a clean string that names the category of thing that happened. The variable context is in the fields where it can be used as data.

Most modern logging libraries support structured output natively. Python's structlog, Java's Logback with a JSON encoder, Node's pino, Go's zap or slog, all of them let you pass extra key value context alongside the message. The migration is usually not a rewrite. It is changing how you call your existing logger.

Trace, log correlation: the decisive move.

Structured logs are a significant upgrade over free text. But they are still a third disconnected tool alongside your metrics and your traces. You might have a span showing that took 4.2 seconds on a particular request. You have logs from. But which logs belong to that specific request? Without correlation, you are back to timestamp guessing: "the span ran from 03:12:40 to 03:12:44, let me look at logs from that service in that time range." That is imprecise. Under load, a service processes hundreds of requests concurrently. The logs are interleaved. Timestamp filtering gives you all of them, not just yours.

The OTel move is simple and decisive: at the moment you emit any log record, look at the active span context and stamp the trace id and span id onto the record as fields.

Now you have a direct join key. When you are looking at the slow span in the trace waterfall and you want to know what happened, your backend can execute: "give me all logs where and." You get back exactly the lines that span produced. Not the lines from that service in that time window. Exactly that span's lines.

The reverse pivot works too. When you see a suspicious log, an error, an anomaly, you can follow trace id to the full trace for that request and see the entire call tree: how long each operation took, what services were involved, where the latency concentrated. This is what Rung 2 described as the difference between three disconnected tools and one correlated investigation. Metrics say something is wrong. A trace says where. A correlated log says what exactly, right next to the span that called it.

Where the trace context comes from.

You do not need to read the trace context yourself or pass it around manually. OTel's context system (Rung 4 and Rung 5) maintains the active span for every thread or async task. When you call your logging library, you (or OTel's logging bridge) read trace id and span id from the active span at that moment and inject them into the record. This is automatic once the bridge is wired up. You write your log statement the same way you always have; the fields appear.

If you are instrumenting from scratch, you can also inject them manually, read, extract the span context, and pass trace id and span id as fields to your logger. This is useful in languages or frameworks where the bridge is not yet mature.

Correlation IDs more broadly.

trace id and span id are the OTel native correlation fields. But they are not the only IDs that matter. A production investigation often needs to answer:
"Show me everything that happened for this one HTTP request", that is what trace id is for.
"Show me everything for tenant XYZ over the last hour", that requires a tenant id field.
"Show me everything in this user session", that requires a session id field.
"Show me everything triggered by this background job run", that requires a job run id or correlation id field.

The pattern is the same: these identifiers must be structured fields on every log record where they are relevant, not interpolated into the message. And they must be consistent, the same field name across every service, so a query engine can join across service boundaries.

OTel's Baggage mechanism (introduced at Rung 4) can propagate application level identifiers like tenant id automatically across service hops, so a downstream service can read them from context and add them to its logs without the caller threading them explicitly. This is convenient but has cost and security tradeoffs worth understanding before adopting it widely.

The mental model: a fully correlated log record is like a library card entry that says not just which shelf the book is on, but which library it came from, who requested it, what collection it belongs to, and the exact call sequence that led to the request. Every field is a dimension you can filter or group by later.

The OTel logs bridge.

One concern teams raise when adopting structured logging is: "Do we have to rewrite every log statement?" The answer, with OTel's approach, is no. The logs bridge is a connector that routes your existing logging framework's output through the OTel pipeline. You keep Python's standard logging, or Java's SLF4J/Logback, or Node's winston, whatever you have. The bridge intercepts the records those frameworks produce and does two things: converts them to OTel's log data model, and injects the active trace context (trace id, span id) onto each record before shipping them downstream.

This means adoption is incremental. In phase one, you wire the bridge and your existing logs, however unstructured, start flowing through the OTel Collector alongside your traces and metrics, and they automatically carry trace id and span id. In phase two, you migrate log statements from free text to structured key value as you touch that code for other reasons. The two improvements are decoupled.

The caveat: if your logs are still free text, you get trace correlation (the IDs are there as fields) but not field level queryability (because your domain data is still buried in the message string). Both improvements are worth doing; the bridge just lets you sequence them without a big bang rewrite.

What a standard log record looks like.

When you define the field set for your service's logs, you are making a commitment that shapes how findable your logs will be during incidents. A minimal standard field set includes:

service.name deserves particular emphasis. It is the same attribute that lives on the OTel Resource (introduced in Rung 5). When it is consistent across your logs, traces, and metrics, a backend can pivot across all three signals for a given service without any manual configuration. When it is inconsistent, in one signal, order service in another, that pivot breaks silently.

An unstructured, uncorrelated log in practice.

An unstructured log with no trace context is not just inconvenient. In practice, at scale, it is a log you will never find when it matters. The evidence it carries, the exact error detail, the specific ID, the millisecond timing, will exist in your log storage and be completely invisible to you under incident pressure, because you cannot query for it precisely. It will sit in the haystack while you guess needles.

This is not a theoretical concern. It is the most common failure mode in observability: teams instrument traces well, set up dashboards, and then discover at 3 a.m. that their logs are uncorrelated free text blobs and the trace waterfall stops at the service boundary because no one stamped the IDs. The trace says "something was slow here." The logs say nothing useful because there is no join key.

The workflow (copy this).

This workflow takes you from a codebase with free text, uncorrelated logs to one with structured, correlated records and a verified pivot.

Step 1: Audit five representative log statements.
Pick five log statements from different call sites: one at a service entry point, one from a database call, one from an external API call, one from a business logic branch, one from an error handler. Write them down exactly as they are now.

Step 2: Identify what is interpolated into the message string.
For each statement, circle every variable, every ID, status, amount, duration, hostname, flag, that is currently baked into the string. These are the fields you need to extract.

Step 3: Rewrite each statement as a structured call.
Keep the message as a static category label. Move every variable into a named field alongside it. If your logging library supports keyword arguments, use them. If it supports a context dictionary, pass one. The variable data must be a separate field, not part of the string.

Step 4: Define and document your standard field set.
Write a short spec (even a code comment or a team wiki page) that names the fields every log record in your service must carry: timestamp, level, event, service.name, trace id, span id, request id, and whichever domain IDs your service handles. This becomes the contract other teams can rely on.

Step 5: Wire the OTel logging bridge.
Follow your language's OTel logging documentation to connect your logging framework to the OTel SDK. Once wired, trace id and span id will be injected automatically from the active span context onto every record. Emit a test log inside a manually started span and confirm the fields appear in the output.

Step 6: Verify the pivot.
Using your backend's log query interface, take a specific trace id from a recent trace and run the query: "all logs where." Confirm you get back the exact log lines from that request and no others. Then go to the trace waterfall for the same trace id and confirm the backend surfaces the correlated logs alongside the span. This is the artifact: a working pivot from span to log and back.

Step 7: Establish PII awareness before you ship.
Before you make the new structured logs the default, walk through each field set and mark any field that could carry personal data: email addresses, full names, raw query strings containing user input. Note these for Collector level redaction (covered in Rung 7) rather than removing the fields entirely. Removing context in the name of safety tends to make incidents harder to diagnose; the right answer is redaction at the pipeline level, not at the source.

Produce the artifact.

Part 1: Before/after structured log conversion (five statements).

Part 2: Standard field set spec.

Part 3: Pivot walkthrough (before/after).

Pitfalls.

Pitfall 1: Interpolating variable data into the message string
The tell: your log lines read like sentences, and every line looks slightly different because the numbers change. Your backend's log aggregation shows each sentence as a unique event.
Fix: Make the message a static category name  and move every variable into a named field. The message should be boring and consistent. The fields carry the information.

Pitfall 2: Logging without active trace context, then wondering why correlation does not work
The tell: your logs have trace id and span id fields but they are always empty, or the pivot from a span returns zero logs. This often happens in background threads, async callbacks, or scheduled jobs where the span context was not propagated.
Fix: Confirm the OTel logging bridge is wired correctly and that the code path that emits the log runs within an active span. For background jobs, start a root span explicitly so there is context to inject. Test by adding a log statement inside a known manual span and verifying the fields are populated.

Pitfall 3: PII embedded in structured fields
The tell: a security or privacy review surfaces that structured logs contain email addresses, phone numbers, raw user supplied strings, or payment details as explicit fields, now indexed and retained for 90 days.
Fix: Do not log PII in plaintext. Flag the fields at instrumentation time (comment them or give them a naming convention like pii) and configure Collector level attribute redaction (covered in Rung 7) to mask or drop them before they reach the backend. The answer is not to remove the fields entirely, that degrades debuggability. The answer is pipeline level redaction.

Pitfall 4: Inconsistent field names across services
The tell: logs user id; logs userId; logs uid. A query for returns results from one service only.
Fix: Define a shared field naming spec at the team or organization level and enforce it. OTel's semantic conventions cover infrastructure signals well but leave domain fields to you, that is a gap you need to close explicitly. This is a preview of the governance work at Rung 10. The time to agree on user id vs. userId is before you have forty services, not after.

Pitfall 5: Over logging at high volume
The tell: you added structured logging for every internal decision, every cache lookup, every retry, and now each request emits hundreds of log lines. Your log storage bill doubled. Query performance is sluggish. On call engineers are drowning in noise.
Fix: Log at appropriate levels and be deliberate about which events warrant a record. Debug level logs should be off in production by default, enabled only during active investigation. For high frequency code paths (tight loops, per packet processing, cache lookups that succeed), consider whether the event is worth a record at all, or whether a metric would serve better. This tension between log volume and cost is explored more deeply at Rung 8.

Pitfall 6: Using trace id alone and ignoring span id
The tell: your correlated log query returns the right records per trace, but when a trace has twenty spans across five services you cannot tell which span produced which log lines, and logs from a slow downstream span are mixed with logs from the calling span.
Fix: Always stamp both trace id and span id. trace id identifies the request; span id pins the record to the specific operation within that request. When you click into a span in the waterfall, the backend should filter to, not just trace id. If your backend supports it, confirm it is doing the narrower query.

Terms used.
Structured logging, emitting log records as key value or JSON fields with variable data in named fields rather than interpolated into a message string, so backends can index, filter, group, and join on the data.
Free text log, a human readable prose log line where variable data is embedded in the string; greppable but not reliably facetable, aggregatable, or joinable.
Trace, log correlation, the practice of stamping trace id and span id onto every log record so you can pivot from a span in the trace waterfall to its exact log lines, and back from a log to its full trace.
Correlation ID, an identifier (request ID, tenant ID, session ID, job run ID) carried as a structured field to stitch together all events belonging to one request, customer, or logical unit across services.
trace id, the identifier shared by every span in one trace; when stamped on a log record, it is the join key that links the log to the trace tree.
span id, the identifier of a specific span within a trace; stamping it on a log record pins that record to the exact operation that produced it.
Logs bridge, OTel's mechanism for routing an existing logging framework's output through the OTel pipeline, automatically injecting trace context onto each record without requiring a rewrite of log statements.
Signal, OTel's term for a category of telemetry (logs, metrics, traces); the three signals share a data model that makes cross signal correlation like trace, log pivots possible.
Three pillars, metrics (is something wrong?), traces (where?), logs (what exactly?), the three shapes of telemetry; this lesson is about making the third pillar queryable and connected to the first two.
Span, the atomic unit of a trace: one named, timed unit of work; its trace id and span id are the fields a log inherits when correlation is wired.
Context, the in process carrier of the active span and its IDs; the logging bridge reads this at emit time to inject trace id and span id without the developer threading them manually.
Baggage, OTel's mechanism for propagating application level key value pairs (like tenant id) across service hops alongside trace context; can be read by downstream services to add domain correlation fields to their logs.
service.name, the OTel resource attribute naming the service; when it matches across logs, traces, and metrics, backends can pivot across all three signals for a service without manual mapping.
Resource, the set of attributes (service.name, environment, version) describing the entity that produced telemetry; the logging bridge typically stamps these onto log records alongside trace context.
OpenTelemetry Collector, the vendor neutral pipeline process that receives, processes, and exports telemetry; Rung 7 covers how it handles all three signals including logs, and how processors can redact PII fields before they reach a backend.
OTLP, the OpenTelemetry Protocol; the wire format over which the logging bridge sends log records to the Collector or directly to a backend.

Going deeper.

Read:
OTel's official specification for the log data model defines the canonical field names (TraceId, SpanId, SeverityText, Body, Attributes) and their semantics, worth reading once to understand what the bridge is actually producing.
Your logging framework's OTel integration page (structlog, Logback, pino, zap, slog all have first party or well maintained third party bridges), the wiring is usually ten lines of configuration.
OTel semantic conventions for log bodies and attributes, the spec defines which fields should be at the top level vs. nested under attributes, a distinction that matters for backend indexing.

Practice:
Take a service you own and run the five statement audit from the workflow. How many of the statements are currently free text? How many carry no trace context? Convert one call site completely through to a verified pivot.
Deliberately emit a log from outside a span (e.g., at startup, from a background thread) and observe that trace id is empty. Then wrap the same code in a root span and watch the field populate. Understanding the gap is as important as knowing the wiring.
Query your log backend for all records where trace id is present versus absent. The ratio tells you how much of your codebase has working correlation. Set a goal for that ratio.

Bridge to Rung 7:
You now have all three signals instrumented and correlated. Metrics, traces, and logs each exist as first class records sharing a common vocabulary. The next question is: where do they go, and who controls the routing? Right now, each signal might be shipping directly from the SDK to a backend, or three different backends. At Rung 7, you meet the Collector: the vendor neutral pipeline that sits between your applications and every destination. It is where you gain the power to fan out to multiple backends simultaneously, transform and redact records in transit (including stripping the PII fields you flagged in this lesson), apply sampling policy, and switch backends without touching a single line of application code. The correlation you built here is the value that pipeline exists to preserve and deliver.


Part 11. The Collector And Exporters.

L07, The Collector & Exporters.
The pipeline you own: the OpenTelemetry Collector turns a collection of instrumented apps into a governed, vendor neutral telemetry pipeline, apps speak OTLP to one place, and that place alone decides where data goes, how it is shaped, and what it costs.

Tier: Advanced Lesson handle: A Collector design sketch for one system: draw the receivers becomes processors becomes exporters pipeline, decide agent vs. gateway (or both) with justification, mark exactly where batching, PII redaction, and the export fan out live, and name the one config change that would migrate you to a new backend.

Intuition.

Picture a large office building, twenty floors, two hundred tenants, a constant river of mail flowing in and out every day. Each tenant generates their own correspondence: invoices, parcels, confidential documents, promotional mailers. Left to their own devices, each tenant would have to negotiate their own carrier contracts, figure out how to stamp packages, worry about whether their mail is addressed correctly, and keep a stock of every courier's proprietary envelopes. That is the world without a Collector: every application linked to a vendor SDK, every team responsible for their own credentials, their own retry logic, their own batching strategy, and their own migration pain the day the contract changes.

Now introduce a professional mailroom in the lobby. The mailroom has inbound docks, the loading bays where mail arrives in whatever format the sender used, no matter the carrier. It has a sorting and processing floor, where staff bundle small letters into efficient batches, open confidential envelopes only long enough to black out sensitive fields before resealing, check addresses, and affix the right postage. And it has outbound courier desks, one for FedEx, one for UPS, one for the internal courier that goes only to the sister building down the street. The tenants upstairs never interact with any carrier directly. They drop their mail in the lobby chute and go back to work. The mailroom decides which courier takes which parcel, and on the day the building switches from FedEx to a new carrier, the tenants notice nothing. The chute address does not change. The lobby phone number does not change. Only the outbound desk arrangement changes.

The OpenTelemetry Collector is that mailroom. Your applications are the tenants. OTLP, the OpenTelemetry Protocol, is the standard lobby chute format that every tenant uses. Receivers are the inbound docks. Processors are the sorting floor. Exporters are the outbound courier desks. The moment you put a Collector in your architecture, you have separated the question "how do I instrument my code?" from the question "where does telemetry end up?" That separation is what makes vendor neutrality real rather than theoretical.

What's actually happening.

The Collector as a standalone process.

The Collector is not a library you link into your application. It is a separate, independently deployed process, its own binary, its own config file, its own resource footprint. It runs alongside your application stack, not inside it.

This distinction matters more than it might seem. A library you link into your app shares fate with your app: if your app is CPU saturated, so is the telemetry export path. If your app crashes mid trace, partially buffered spans are lost with it. A separate process has its own memory, its own retry queue, its own goroutines for flushing to the network. If the downstream backend goes down, the Collector absorbs the back pressure, retries with exponential backoff, and your application continues running unaware of the disruption. Your app's OTLP calls hit the local Collector and return quickly. The Collector handles the chaos downstream.

The Collector is distributed as two flavors: the Core distribution (the minimal set of components maintained by the OTel project itself) and the Contrib distribution (the much larger set that includes community maintained receivers, processors, and exporters for dozens of vendor formats and third party systems). For most real deployments you reach for Contrib, because that is where the receiver for your existing metrics format lives and where the exporters for your chosen backends are.

Configuration is a single YAML file that declares three top level sections, receivers, processors, exporters, and then a service section that wires them into named pipelines. A pipeline is just a list: "for the traces signal, receive from these receivers, pass through these processors in order, then hand to these exporters." Traces, metrics, and logs each get their own pipeline, but they share the same pool of declared components. You can run multiple pipelines, fan out to multiple exporters, and chain different processor sets for different signals.

The three top level sections declared once, then wired into a named pipeline in service.

Receivers: the inbound docks.

A receiver defines how telemetry enters the Collector. The most important is the OTLP receiver, which listens for OTel's own native protocol over gRPC or HTTP/protobuf. Every modern OTel SDK can speak OTLP, so if you control the application stack and are starting fresh, configuring every service to send OTLP to the local Collector is the clean path.

The wider value of the receiver catalog is migration. Real systems are not greenfield. They have Prometheus scrapers exporting metrics in the Prometheus text format, Jaeger clients sending spans to a Jaeger collector endpoint, Zipkin clients, Fluent Bit agents writing logs in the Fluent format, StatsD counters. The Collector has receivers for all of these. This means you can introduce the Collector into an existing mixed format stack, have it ingest everything it already knows how to speak, and then normalize all of it into OTel's internal data model before it reaches the processing stage. The receiving format is entirely decoupled from the exporting format. You can receive Prometheus metrics and export them to Datadog. You can receive Jaeger spans and export them as OTLP to Grafana Tempo. The Collector becomes the translation layer that lets you modernize incrementally.

One subtlety: the OTLP receiver over gRPC binds to a port and waits for pushes. The Prometheus receiver, by contrast, scrapes, it polls configured targets. Both are "receivers" in the Collector model, but they have different operational characteristics. Knowing which of your receivers are push based and which are pull based matters for firewall rules and latency expectations.

Processors: the sorting floor.

Processors sit between receivers and exporters. They see every piece of telemetry that passes through and can transform it, filter it, augment it, or buffer it. They run in the order declared in the pipeline. The order is not arbitrary, it matters which processor sees the data first.

Batch processor. The single most universal processor. Without it, every span is exported as it arrives: one network call per span, thousands of network calls per second under any real load. The batch processor holds spans in memory until either a configurable time window closes or a configurable batch size is reached, then flushes the whole batch in a single export call. This turns thousands of round trips into tens of round trips. The downstream backend's ingestion layer thanks you. The network bill thanks you. The latency profile of your application thanks you, because it is not waiting for export acknowledgment on every span. Put the batch processor in almost every pipeline, close to the exporter.

Filter processor. Drops telemetry you do not want to pay for or look at. Health check spans, the constant stream of "is the server alive?" pings your load balancer fires at every instance every few seconds, generate enormous span volume that nobody ever opens in anger. Filter them out. Internal background job spans that are always successful and always within latency targets can be dropped or sampled down. The filter processor can match on span name, resource attributes, metric name, log body pattern, and more. Removing noise here makes every subsequent processor cheaper and every downstream query faster.

Attributes processor. A Swiss Army knife for rewriting attribute values and keys. You can add attributes that are not in the original span, for example, stamping a deployment.region attribute on everything that passes through a Collector running in us east 1, so that if your application code forgot to set it, the pipeline picks up the slack. You can delete attributes. You can hash or mask attribute values, a critical mechanism for PII redaction. If a span attribute carries a full customer email address because an engineer added it for debugging, the attributes processor can replace it with a SHA 256 hash or simply delete it before the data ever leaves your controlled network and reaches a vendor's ingestion layer. The attributes processor is not a security boundary on its own, defense in depth still applies, but it is the appropriate place for systematic attribute level redaction.

Resource processor. Similar to the attributes processor but targets the Resource, the set of attributes describing the entity that produced the telemetry, such as service.name, environment, version, host.name. If your applications are not setting environment correctly, the resource processor can inject it at the Collector level for everything running in production.

Memory limiter processor. The Collector can be overwhelmed during traffic spikes. The memory limiter monitors the Collector's own heap and begins dropping telemetry if it exceeds a configured threshold, preferring to drop rather than OOM crash and lose the pipeline entirely. Put this processor first in every pipeline, before all others, so it can shed load before any other processor has done expensive work on data that will be dropped anyway.

Transform processor. A more powerful, expression language driven transformation layer for reshaping telemetry that the attributes processor cannot handle. Useful for more complex remapping tasks during a migration when two services use different attribute conventions for the same concept.

The ordering principle for processors: memory limiter first, then filtering and sampling (so downstream processors touch only data you are keeping), then transformation and enrichment, then batching last (so the batch accumulates already processed, already redacted data). Batching before filtering means you batch data you are about to throw away. Redacting after batching means your batch buffers contain PII while waiting to flush.

Exporters: the outbound courier desks.

An exporter takes the processed telemetry stream and sends it to a specific destination. The OTLP exporter is the universal option: it speaks OTel's native protocol to any backend that has an OTLP ingestion endpoint, which now includes every major observability platform. Vendor specific exporters exist for backends that do not yet accept OTLP natively, or that have supplemental APIs you want to use for richer integration.

The critical design insight is that exporters are the seam. Everything upstream of an exporter, your application code, your SDK configuration, your Collector receivers, your processors, is entirely backend agnostic. The only thing that knows about your specific backend is the exporter block in the Collector config. When you migrate from one backend to another, you change one section of one YAML file. Your application code changes nothing. Your instrumentation changes nothing. Your processor pipeline changes nothing. You swap the exporter, update the credentials, and the pipeline continues flowing to the new destination.

This also enables fan out: configuring multiple exporters in a pipeline so that telemetry goes to more than one destination simultaneously. The Collector handles the fan out transparently, sending the same data to each exporter independently. Fan out is the foundation of migration strategies: you export to both old and new backend simultaneously during a transition period, validate that the new backend receives and queries correctly, then remove the old exporter. No downtime, no data gap, no re instrumentation.

Fan out also supports heterogeneous routing: sending traces to one backend, logs to another, metrics to a third, because each signal's pipeline can have different exporters. Your traces might go to a purpose built distributed tracing tool. Your metrics might go to a time series database or a hosted metrics platform. Your logs might go to a log aggregation service. The Collector makes this multi destination architecture operationally trivial, the application just sends OTLP and has no opinion on where each signal lands.

One detail: the debug exporter (formerly called the logging exporter) writes telemetry to the Collector's own stdout in a human readable format. Its value is purely diagnostic, when you are building a new pipeline and want to see what data looks like as it flows through, or when something is disappearing somewhere in the processor chain and you need to verify what the exporter is actually receiving. Never leave the debug exporter wired into a production pipeline as the only exporter, but never underestimate its value during development.

The pipeline as a first class architecture concern.

Putting it together: the pipeline is the unit you design, not the individual components. A pipeline declaration says: "for traces, receive from the OTLP receiver; pass through memory limiter, then filter, then attributes, then batch; then export to the OTLP exporter pointed at Grafana Tempo." That is one pipeline. You can run three, one for traces, one for metrics, one for logs, each with slightly different processor chains appropriate to the signal type.

The moment this pipeline exists, your application's only architectural commitment is: send OTLP to the Collector address. That address can be a Unix socket on localhost (fastest possible), a localhost port, or a remote address, but from the application's point of view it is a fire and forget call to a local endpoint. The application does not know whether the Collector is fanning out to three backends, doing tail sampling, redacting PII, or enriching with resource attributes. It does not need to know.

Deployment topologies: agent vs. gateway.

The Collector is flexible enough to run in two very different roles, and most production deployments run it in both.

Agent pattern. A Collector instance runs close to each application, either as a sidecar container in the same Pod (Kubernetes), as a DaemonSet instance on every node, or as a process on the same host as the application. The agent is the first stop for all telemetry from the applications it neighbors. Its job is focused and lightweight: receive OTLP from the local app, do cheap stateless transforms (basic filtering, resource enrichment, batching), and forward upstream. Because the agent is co located, the hop from app to Collector is nearly free, local TCP or a Unix socket, measured in microseconds. This means the application's SDK can use a short export timeout and retry budget without affecting request latency. The agent also has access to local context: the host's name, the pod metadata in a Kubernetes downward API, the instance's cloud provider region from IMDS. The resource processor can inject all of this without any application code change.

The agent's limitation is that it is stateless and isolated. It sees only the spans from its local application. It cannot perform operations that require seeing all the spans of a trace in one place, notably, tail sampling. An agent cannot decide "keep this trace because it was slow" unless all spans of that trace passed through it, which is not guaranteed when a request crosses services running on different hosts.

Gateway pattern. A central Collector tier, typically a small cluster of Collector instances behind a load balancer, that receives from all agents and does work that requires a wider view or organizational scope. The gateway is where you implement tail sampling, because you can configure it so that all spans belonging to one trace id are routed to the same Collector instance (via a load balancing exporter on the agents that shards by trace ID). The gateway is also where you enforce org wide policy: a single place to apply PII redaction rules so that even if an agent misses something, the gateway catches it. The gateway is where you implement complex routing, sending traces above a certain service to one backend, everything else to another. It is also where you aggregate before expensive export: a large fleet's worth of Prometheus metrics can be consolidated and downsampled at the gateway before export to a hosted platform, reducing ingestion cost.

The gateway's operational cost is real. It is a stateful, centralized component. If it goes down, telemetry backs up in the agents' queues (or is dropped). It must be scaled and monitored. Its memory footprint can be substantial if it is buffering full traces for tail sampling. You do not introduce a gateway because it is architecturally elegant; you introduce it because there is a specific problem, tail sampling, centralized policy, volume consolidation, that the agent only pattern cannot solve.

The combined topology. In a typical production system the two patterns compose: every service ships OTLP to its local agent; the agent does cheap stateless work and forwards via OTLP to a gateway cluster; the gateway does the expensive stateful work and fans out to backends. This is the recommended topology for any system where tail sampling or org wide policy enforcement matters. The agent keeps the application fast and decoupled. The gateway keeps the backends clean and controlled.

Stateless work stays cheap at the agent; stateful work, tail sampling, redaction, is centralized at the gateway where the full trace is visible.

Placing each responsibility.

This is the practical question every pipeline designer faces: what goes in the agent, what goes in the gateway?

Agent: memory limiter (always), batch processor (always, basic settings), resource enrichment from local metadata, basic noise filtering (health check endpoints, known benign spans), metric downsampling if your hosts generate high cardinality locally. Keep agents lean. They run on every host; their CPU and memory cost multiplies across the fleet.

Gateway: tail sampling (stateful, needs full trace visibility), strict PII redaction policy (centralized, auditable), complex attribute transformation, cross service routing logic, final batching before export to expensive backends, fan out to multiple backends. The gateway runs fewer instances but can afford more memory and CPU per instance.

One common mistake is trying to do tail sampling at the agent. An agent sees one service's spans. A request that crosses five services generates spans on five different agents. If the request was slow, the span that holds the root latency might live on agent A while the span with the error lives on agent C. Agent A does not know about agent C's span when it makes its sampling decision. The tail sampling processor at the agent tier will make the wrong decision and drop traces it should keep. Tail sampling belongs at the gateway tier where, with consistent trace ID based sharding, every span of a trace arrives at the same Collector instance. This is the setup that rung 8 will examine in depth.

The workflow (copy this).

Use this workflow to produce the lesson's artifact: a Collector design sketch for a real or hypothetical system.

Step 1: Inventory your telemetry sources.
List every service and agent that produces telemetry. For each, note: what language/framework, which OTel SDK or existing instrumentation format (Prometheus, Jaeger, Zipkin, Fluent Bit, etc.), and whether it already speaks OTLP. This determines your receiver set.

Step 2: Identify your downstream backends.
List where telemetry needs to land: which tracing tool, which metrics platform, which log aggregation service. Note whether each accepts OTLP natively or requires a vendor specific exporter. This determines your exporter set.

Step 3: Identify pipeline requirements.
Ask: Do you need tail sampling? (If yes, you need a gateway.) Do you have PII in attributes that must be scrubbed before leaving your network? (Redaction point in the pipeline.) Do you have high volume noise spans that inflate cost? (Filter processor.) Do you need to fan out one signal to multiple backends? (Multiple exporters or a gateway routing layer.) Do you have format heterogeneity in your sources? (Receivers beyond OTLP.)

Step 4: Decide topology.
Based on step 3: agent only (simplest, no tail sampling), agent + gateway, or gateway only (rare, appropriate for very small fleets). Justify the decision against the requirements in step 3. If you have tail sampling needs, you must have a gateway.

Step 5: Design the agent pipeline.
Declare: which receivers (OTLP at minimum; add format specific receivers for legacy sources), which processors in order (memory limiter becomes filter becomes resource enrichment becomes batch), which exporter (OTLP to gateway, or OTLP to backend directly if gateway only). Note the batching configuration: what timeout, what max size.

Step 6: Design the gateway pipeline (if present).
Declare: receiver (OTLP from agents), processors in order (memory limiter becomes tail sampling or filter becomes attribute transform / PII redaction becomes batch), exporters (one per backend, or multiple for fan out). Note where PII redaction lives and what it redacts.

Step 7: Identify the backend migration change.
Name exactly what changes in the gateway (or agent, if gateway less) config to migrate to a new backend: which exporter block is replaced or added, what credential reference changes, whether any processor needs adjustment for the new backend's data model expectations.

Step 8: Draw the sketch.
Produce a box and arrow diagram (or indented text diagram) showing: App becomes Agent (receiver becomes processor chain becomes exporter) becomes Gateway (receiver becomes processor chain becomes exporters) becomes Backends. Annotate each arrow with the protocol in use (OTLP/gRPC, OTLP/HTTP, vendor protocol). Annotate each processor box with its responsibility.

Produce the artifact.

Below is a Collector design sketch template. Fill in the bracketed fields for your system. The diagram uses plain ASCII so it can live in a README or a design doc without tooling.

This is the artifact. The sketch does not need to be pixel perfect. It needs to be specific enough that a new engineer can look at it and answer: where does my span go when it leaves my app? Where does PII get scrubbed? What changes if we switch tracing backends? If those three questions have clear answers from the diagram, the sketch is doing its job.

Pitfalls.

Pitfall 1: Apps exporting directly to a vendor backend.
The tell: your application config contains a vendor hostname, a vendor API key, and a reference to a vendor specific exporter library. The Collector exists in your infra but services bypass it.
Fix: standardize on OTLP to the local Collector as the only export target for application SDKs. Move vendor credentials into the Collector config. Remove vendor SDK dependencies from application code. The application's only telemetry dependency becomes the OTel SDK and the OTLP exporter pointed at localhost. Enforce this in your SDK configuration templates and in code review checklists.

Pitfall 2: No batching, or batching with defaults that don't fit your volume.
The tell: your Collector's exporter is making one network call per span; backend ingestion metrics show extremely high request rates with very small payloads; application latency is elevated because the SDK is waiting for export acknowledgment on every span.
Fix: ensure the batch processor is present in every pipeline, positioned just before the exporter. Tune send batch size and timeout to match your volume and latency tolerance. Higher volume becomes larger batches. Latency sensitive pipelines becomes shorter timeouts. Monitor the Collector's own metrics (it exports self observability data) to see batch size distributions and export latency.

Pitfall 3: PII redaction placed after data has already left your network, or not present at all.
The tell: attribute values containing email addresses, customer names, or other sensitive strings appear in your vendor's trace explorer or log UI. Or: redaction is implemented in application code inconsistently, with some services doing it and others not.
Fix: treat the gateway Collector as the authoritative PII redaction point. Use the attributes processor to hash or delete sensitive fields by name or pattern. This is a single choke point you can audit: one config file, one place to update when the data model changes. Do not rely solely on application level redaction, it will drift as engineers add debugging attributes.

Pitfall 4: A single gateway Collector as an unscaled bottleneck and single point of failure.
The tell: the gateway handles all telemetry for a large fleet from a single instance or single replica deployment; when it restarts, telemetry gaps appear in every backend; when a traffic spike hits, the gateway falls over and takes all observability with it.
Fix: run the gateway as a small cluster (even three instances provides meaningful resilience). Put a load balancer in front of it. For tail sampling specifically, use a load balancing exporter on the agents that shards by trace ID, this ensures all spans of one trace reach the same gateway instance without requiring a single instance to handle everything. Size the gateway's memory for the tail sampling buffer plus headroom.

Pitfall 5: Attempting tail sampling at the agent tier.
The tell: the tail sampling processor is configured on the agents, not the gateway. Sampled traces are missing spans from some services. The tail sampler keeps traces it should drop (because it never saw the error span from a different service) and drops traces it should keep.
Fix: move tail sampling to the gateway where the full trace can be assembled. At the agent tier, use only head sampling or a simple filter processor. Tail sampling is inherently a stateful, cross service operation, it requires seeing every span of a trace before deciding, which is only possible at a central tier with trace ID consistent routing. This is the topic rung 8 explores in depth.

Pitfall 6: Backend credentials in application config instead of the Collector.
The tell: API keys and backend endpoints for the observability vendor appear in environment variables on every application pod or in the application's SDK configuration. Rotating a credential requires updating dozens of services.
Fix: the application's only credential is the address of its local Collector, typically localhost or an in cluster service address with no authentication. The Collector holds the backend credentials in its own config or, better, reads them from a secrets manager at startup. Rotating a backend API key becomes a Collector config change and a Collector restart, not a deployment across every service in the fleet.

Terms used.
OpenTelemetry Collector, a standalone, vendor neutral pipeline process that receives, processes, and exports telemetry, decoupling apps from backends.
OTLP, the OpenTelemetry Protocol, the native wire protocol for transmitting OTel telemetry between SDKs, Collectors, and backends.
Receiver, the Collector stage that accepts incoming telemetry, natively over OTLP plus other formats.
Processor, the Collector stage that transforms the stream: batching, filtering, redacting, enriching, sampling.
Exporter, the Collector (or SDK) stage that sends telemetry to one or more backends; the seam where backends are swapped or fanned out.
Agent (deployment pattern), a Collector running close to an application (sidecar or per host daemon) for fast offload and local context.
Gateway (deployment pattern), a central Collector tier that receives from agents and does heavy stateful work like tail sampling and org wide policy.
Resource, the set of attributes describing the entity that produced telemetry (service.name, environment, version, host), tagged onto every signal.
Sampling, keeping only a subset of traces to control telemetry volume and cost.
Head sampling, deciding to keep or drop a trace at its start, before the outcome is known; cheap and stateless but blind to errors and outliers.
Tail sampling, buffering a full trace and deciding after completion (keep errors and slow traces, sample boring successes); requires a stateful gateway.
Vendor neutrality, OTel's property of letting you instrument once against the standard and route telemetry to any backend, enabling migration without re instrumenting.
Cardinality, the number of unique combinations of a metric's attribute values; each combination is a separate stored time series.
Span, the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.
trace id, the identifier shared by every span in one trace, the key that links them into a tree and joins correlated logs.
Telemetry, the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.
Signal, OTel's term for a category of telemetry (logs, metrics, traces) treated as first class under a shared data model.
Semantic conventions, OTel's standardized dictionary of attribute names and span naming rules so telemetry is consistent across languages, libraries, and vendors.
Context propagation, serializing context across a network or async boundary so a downstream service continues the same trace instead of starting a new one.

Going deeper.

Read:
The OpenTelemetry Collector documentation (opentelemetry.io/docs/collector) covers the full processor and receiver catalog, configuration reference, and scaling guidance. The contrib repository README lists every available component with its maturity level. The load balancing exporter documentation explains trace ID consistent routing in depth.

Practice:
Run a Collector locally using Docker. Wire a simple instrumented application to it via OTLP. Configure the debug exporter so you can see spans arriving. Then add a batch processor and a filter processor. Then add a second exporter and observe fan out. This hands on loop, receive, transform, fan out, builds the config fluency that no amount of reading substitutes for. The full pipeline from app becomes local Collector becomes two different export targets can be running on a laptop in under an hour.

Bridge to rung 8, Sampling & Cardinality:
The Collector pipeline you have designed is the physical infrastructure through which sampling and cardinality control are implemented. Head sampling lives in the SDK (or in a basic processor at the agent). Tail sampling lives in the gateway processor, and rung 8 examines exactly why tail sampling is the harder and more powerful of the two, what it costs in memory and routing complexity, and when it is worth paying for. Cardinality control is also a Collector concern: the filter processor and the transform processor are the tools you reach for when a metric's attribute set is exploding the series count. Rung 8 gives you the analytical framework, burn rate, series budget, the cost model of volume no cardinality no retention, that tells you which signals to sample and which attributes to drop before they hit your bill.


Part 12. Sampling And Cardinality.

Sampling & Cardinality.
The two great cost levers: head sampling decides cheap and blind at trace start; tail sampling buffers everything and keeps what matters; cardinality is the metric label bomb that can take down your backend before anyone notices.

Tier: Advanced Lesson handle: A sampling and cardinality decision doc for one service, strategy chosen with the keep errors and slow rule, plus a metric label audit table with every high cardinality label flagged and assigned a concrete fix.

Intuition.

Imagine a chain of convenience stores spread across a city, each with a security camera system. The cameras record continuously, but storage is expensive, and the footage from most hours of most days is perfectly boring, nothing happens. So the security team faces a choice.

The first approach is simple: record every tenth minute, regardless. From 9:00 to 9:01, save it. From 9:01 to 9:10, discard it. From 9:10 to 9:11, save it. The rule is cheap, requires no hardware beyond the cameras themselves, and produces a manageable archive. The problem, of course, is that you chose the one in ten minutes to keep before anything happened. If a break in occurs at 9:04, you discarded that footage. You made the decision at the wrong time, before the event, without any knowledge of what was about to unfold. This is head sampling.

The second approach is more sophisticated. Every camera keeps a rolling buffer of the last five minutes of footage in memory, always recording, never immediately saving to long term storage. But the camera is also connected to a motion sensor. When the sensor fires, the system looks at what just happened in the buffer and decides: that motion event was significant, save the footage. If nothing interesting happened, the buffer silently discards itself after five minutes. You still don't save everything, but you save the footage you actually care about. The trade off is that you now need memory for those rolling buffers, you need the motion sensor logic, and every camera has to be networked so the whole system can coordinate. This is tail sampling.

The cardinality problem is a different kind of cost trap, less about volume and more about structure. Think of a library catalog. Each book has a card, and cards are organized by author, genre, and subject. That system works fine. But imagine someone decided to add a card for every single sentence in every single book, indexed by the exact text of that sentence. Suddenly you don't have thousands of cards, you have millions. The catalog collapses under its own weight, and finding anything takes forever. This is what happens when you add a per request label to a metric: you've turned one metric into millions of time series, and your metrics backend is now that collapsing card catalog.

What's actually happening.

Why sampling exists at all.

A busy microservices application can process tens of thousands of requests per second. Each request might touch a dozen services, each producing several spans. A trace for a single request might have thirty spans. At ten thousand requests per second, that's three hundred thousand spans per second, every second, continuously. Even at a modest cost per span for storage, network, and indexing, the numbers accumulate quickly. For a large organization, keeping every single span is not just expensive, it may be physically impractical given storage and ingestion limits.

Sampling is the practice of keeping only a representative subset of traces to control this volume. Done well, sampling lets you maintain observability, the ability to investigate any question, without keeping every data point. Done poorly, sampling silently destroys the exact traces you need most.

The core tension in any sampling strategy is this: you want to keep fewer traces to save money, but you want to keep the right traces to actually understand your system. A strategy that keeps ten percent of traces randomly is very good at the first goal and very bad at the second.

Head sampling: deciding blind.

Head sampling makes its decision at the start of a trace, when the root span is created, before any downstream service has done any work, before any errors have occurred, before the response time is known. The sampler runs a simple rule (often just "generate a random number and keep the trace if it falls below the sampling rate") and records its verdict in the sampling flag bit inside the traceparent header.

That flag travels with the trace. Every downstream service that receives the traceparent reads the flag and respects it. If the root decided to drop this trace, every child service also drops its spans. The decision is consistent and cheap, no buffering, no coordination, just a bit flipped at the start. This is the main virtue of head sampling: it is stateless, fast, and trivially distributed. The SDK handles it with a single configuration value, and no Collector infrastructure is needed.

The fatal weakness is equally clear: the sampler decides blind. A trace that will result in a five hundred error, a three second timeout, or a deadlock is, at trace creation time, indistinguishable from a trace that will succeed in fifty milliseconds. The sampler has no way to know. At a ten percent sampling rate, roughly ninety percent of your error traces are discarded, the ones that are most valuable for debugging.

Head sampling is not useless. For high volume, low value traffic, health checks, trivial read endpoints, chatty background processes, keeping a small fraction is entirely reasonable. The problem is treating it as your only strategy across all traffic.

Tail sampling: deciding after the fact.

Tail sampling flips the order of operations. Instead of deciding at trace start, you buffer all the spans of a trace until the trace completes, or until a timeout fires, and then apply a policy to the completed picture. Did any span in this trace have a status of error? Keep it. Did any span exceed a latency threshold? Keep it. Was this otherwise a perfectly boring success? Sample it down to whatever rate is appropriate.

The result is dramatically better signal preservation. Every error trace survives. Every slow outlier survives. The traces that get dropped are the ones where everything worked fine, which are typically the least useful for debugging. Your sampling rate might still be ten percent overall, but the ten percent you keep is far more informative than a random ten percent would be.

The cost is infrastructure complexity. Tail sampling requires that all spans for a given trace reach the same decision point, typically a Collector gateway, because the policy logic needs to see the whole trace before deciding. If spans for trace abc123 arrive at two different Collector replicas, neither one can evaluate the full trace. This means the Collector gateway tier needs either sticky routing (all spans for a trace always go to the same replica) or a distributed buffering mechanism. It also means the gateway needs memory to hold all the in flight spans while traces are completing, which can be substantial under high load.

The right deployment pattern is a two tier Collector topology. An agent Collector runs close to each service instance, lightweight, handling local batching and forwarding. The gateway Collector tier receives all traffic, routes by trace ID to ensure co location, buffers for tail sampling, and exports to the backend. This is not a beginner configuration, but it is the mature default for production systems where debugging errors actually matters.

The relationship between the two: they can coexist.

Head sampling and tail sampling are not mutually exclusive. A common production configuration runs head sampling first at the SDK to discard a high fraction of genuinely low value traffic, health checks, for example, and then routes what survives to a tail sampling gateway that makes final decisions based on trace outcomes. This two stage approach controls volume at the source while preserving the ability to keep everything interesting that makes it through.

The key is being intentional about which traffic gets head sampled and at what rate. Head sampling is dangerous when applied uniformly across all traffic because it does not distinguish boring from important. If you must use only head sampling (because you lack the infrastructure for a stateful gateway), the practical mitigation is to keep your sampling rate high enough that you have decent statistical coverage of errors, though you are always accepting a blind spot.

The decision procedure behind "head sample the boring traffic, tail sample everything you'd need to debug."

Cardinality: the ambush that arrives on your billing page.

Cardinality is one of the most frequently misunderstood concepts in observability, and the misunderstanding is expensive.

A metric is not a single number. A metric is identified by its name plus all of its attribute key value pairs together. Every unique combination of attribute values is a separate time series, a separate stream of data points that gets stored, indexed, and queried independently. This is by design: it is what allows you to ask "what is the error rate specifically for GET /users requests in the EU region?" and get a precise answer.

The cardinality of a metric is the count of those unique combinations. A counter named http.requests.total with one attribute http.method having values GET, POST, PUT, DELETE, and PATCH has a cardinality of five. Five series. Perfectly manageable.

Now add http.route with values like. That is roughly twenty combinations. Still fine.

Now someone, well intentioned, curious about per user performance, adds user id. Your application has a million users. You now have twenty million series for that one counter. Not twenty. Twenty million. Every unique user id combined with every route and method creates its own time series, stored forever, queried across by your dashboards, and charged by your metrics vendor.

Most metrics backends have limits on cardinality. Some enforce hard limits and drop series above the threshold. Others allow it but charge proportionally. In either case, a cardinality bomb like this one can saturate ingestion pipelines, slow every query against that metric to a crawl, and produce a billing shock that arrives at the end of the month after the label was shipped.

What makes a label high cardinality.

The tell is simple: if the set of possible values for the label is unbounded or grows with traffic, it is high cardinality. Some common offenders:

User identifiers, user IDs, session IDs, customer UUIDs. These grow without bound as your user base grows.

Request identifiers, trace IDs, request UUIDs, correlation IDs embedded in labels. There is a new one for every single request.

Raw URLs with embedded identifiers, instead of the route template. Every unique combination of user and order creates a new series.

Raw error messages, if you put the full exception message text into a metric label, every unique message text is a new series, and error messages often contain variable data (object IDs, timestamps, connection strings).

Anything with sub second granularity, timestamps, latencies expressed as exact values.

None of these values are meaningless. You often genuinely want to know which user had slowness, which exact request UUID failed, which raw URL had errors. The problem is that metrics is the wrong place to ask that question.

The fix: push high cardinality to traces and logs.

The reason high cardinality data is expensive on metrics is structural: every unique combination of attribute values becomes a separately stored, separately indexed time series. That's the price you pay for the ability to filter and aggregate metrics efficiently at query time.

Traces and logs do not work this way. A span attribute with a unique user ID per request does not create a million separate stored data structures. It creates one attribute on one span record. Finding all spans for a user involves a text index or a filter scan, not a series explosion. Logs are the same: a structured field on a log record is just a field. It is cheap.

So the pattern is: use metrics for what they're good at, stable, low cardinality signals you want to alert on and dashboard in aggregate. Use traces and logs for the high cardinality detail that lets you investigate a specific incident. These two layers complement each other.

When you find a cardinality bomb in a metric label, the fix is one of two things:
Bound the label, replace the high cardinality value with a categorized one. Instead of the raw URL, use the route template. Instead of the raw error message, use the error class name. You lose some specificity but contain the series explosion.
Move it to traces, remove the label from the metric entirely, and ensure the value exists as a span attribute on the corresponding trace. When you want to investigate a specific user or request, you query traces with that attribute. The metric tells you something is wrong; the trace tells you who it happened to.

Both approaches are often used together. The metric carries bounded, alertable signals. The trace carries the full context for investigation. This is not a limitation, it is the architecture working as intended.

The spectrums worth understanding.

Head versus tail sampling is not a binary choice of bad versus good. The right answer depends on your infrastructure maturity, your traffic profile, and your debugging needs. A small service with low traffic and a simple deployment might be fine with head sampling at a high rate. A large service with complex distributed infrastructure and a need to investigate every error needs tail sampling at the gateway.

Similarly, cardinality is not a binary of safe versus bomb. A label with fifty possible values is different from a label with fifty million. The question is always: what is the realistic upper bound on the number of unique values, and does it stay bounded as the system scales? Labels with ten values are fine. Labels with ten thousand need scrutiny. Labels with unbounded values need to be moved or eliminated.

The workflow (copy this).

Goal: Produce a sampling and cardinality decision doc for one service that can be code reviewed, stored in the repo, and revisited when the architecture changes.

Step 1: Classify your traffic types.
List the distinct categories of requests your service handles. For each one, characterize it: high volume or low, business critical or background, likely to error or stable, latency sensitive or tolerant. This classification drives the sampling strategy per traffic type.

Step 2: Choose a sampling strategy per traffic type.
For each traffic category, decide:
Should this traffic be head sampled at the SDK? If yes, at what rate? (Only if it is genuinely low value and you are comfortable losing all its errors.)
Should this traffic flow to a tail sampling gateway? If yes, write the policy rule: "always keep traces where any span has status = error; always keep traces where total duration exceeds X; sample down to Y% for everything else."
Are both stages appropriate? (Head sample health checks at 0%; route all other traffic to tail sampling.)

Document the rules explicitly. Vague rules ("keep the interesting ones") do not translate into Collector configuration.

Step 3: Verify the sampling flag propagation.
If you are using head sampling, confirm that the sampling flag in traceparent is read and respected by all downstream services. A trace where the root decided to drop but a child service independently decided to keep produces orphaned spans, spans with no corresponding trace, which are noise in your backend. If you are using tail sampling at the gateway, confirm that all spans for a given trace are routed to the same Collector replica (trace ID based routing or consistent hashing).

Step 4: Enumerate every metric your service emits.
Pull the list of metrics from your SDK configuration, auto instrumentation output, and any custom instruments in the codebase. For each metric, list its name and every attribute it carries. This is your raw audit input.

Step 5: For each metric attribute, assess cardinality.
For each attribute on each metric, answer: what is the realistic upper bound on the number of unique values? Is this bound stable as traffic scales? Is this bound stable as the user base grows? Label the assessment: low (fewer than a few hundred), medium (a few hundred to a few thousand), high (tens of thousands or more), or unbounded (no practical limit).

Step 6: Flag every high or unbounded attribute as a cardinality bomb.
For each flagged attribute, assign one of the two fixes: (a) bound it, specify what the bounded version looks like, or (b) move it to traces, confirm that the same value exists as a span attribute somewhere in the trace for this request.

Step 7: Write the decision doc.
Combine the outputs of steps 1, 6 into a single document: the sampling strategy section (traffic categories + rules) and the metric label audit table (metric name, attribute name, cardinality assessment, fix assigned). This is your artifact.

Produce the artifact.

The following template is the full sampling and cardinality decision doc. Fill in each section for your service.

Pitfalls.

Pitfall 1: Head sampling that discards all your error traces

The tell: your error rate in metrics shows incidents, but when you go to investigate in traces, you find almost no error traces. The sampling rate is low (say, five percent) and most errors fell in the ninety five percent that was discarded before anything happened.

Fix: Head sampling should only be applied to traffic where you are genuinely comfortable losing all the errors, health checks, trivial pings, truly boring read paths with no debugging value. For any endpoint where you will ever want to investigate a failure, route to tail sampling. If you have no tail sampling gateway, raise your head sampling rate to something where error coverage is acceptable for debugging, accepting that this partially defeats the cost savings.

Pitfall 2: Tail sampling deployed at the agent instead of the gateway

The tell: you configured a tail sampling processor in your per host agent Collector. Traces appear fragmented, some spans are present, others are missing, and the trace waterfall has gaps. Your tail sampling policies are not working correctly.

Fix: Tail sampling requires seeing the complete trace before making a decision. An agent Collector only sees the spans produced by the one service it is co located with. It cannot see spans from upstream or downstream services, so it cannot evaluate the full trace. Tail sampling belongs in a gateway Collector that receives spans from all agents. Move the tail sampling processor there, configure trace ID based routing to ensure all spans for a trace reach the same gateway replica, and simplify your agent to batching and forwarding only.

Pitfall 3: Unbounded metric labels shipped to production

The tell: your metrics backend starts reporting high series counts. Queries against the affected metric become slow. The bill at the end of the month is significantly higher than expected. By the time this is discovered, the label has been in production for weeks.

Fix: Audit metric labels before shipping, not after. The question "what is the upper bound on unique values for this attribute?" should be asked at code review time for any new metric instrument. Establish a cardinality budget and enforce it via Collector processors or backend side limits. The best time to catch a cardinality bomb is in a pull request, not on a billing page.

Pitfall 4: Failing to template raw URL paths

The tell: a metric with http.route or a similar URL attribute is showing thousands of distinct values in the backend. Each unique resource ID embedded in the path, is being treated as a distinct route.

Fix: The http.route attribute must use the route template, not the resolved path. is the right value; is the wrong value. Most well configured auto instrumentation handles this correctly, but custom middleware or hand crafted metrics often get it wrong. Check your actual exported values against expected templates. If your framework does not produce route templates, extract the pattern from your router's configuration and record it explicitly as a metric attribute.

Pitfall 5: Sampling logs and metrics as if they were traces

The tell: someone proposes "sampling the logs too, we'll keep one in ten log lines, same as traces." Or a cost cutting measure drops twenty percent of metric data points at the Collector.

Fix: Logs and metrics do not work like traces. A trace is a coherent unit, a whole trace is meaningful, a partial trace is confusing. Dropping spans from a trace produces an incomplete picture that is harder to read than no trace at all. But logs and metrics are not coherent units in the same way. Dropping metric data points breaks rate calculations and percentile estimates. Dropping log lines breaks the ability to reconstruct what happened. The cost levers for logs are structured queries and retention policies; the cost lever for metrics is cardinality control. Sampling by line or data point is not a safe substitute for either.

Pitfall 6: Assuming "we'll just keep everything" is a safe default

The tell: a team argues that sampling is an optimization to worry about later, and for now they will simply ingest all traces at full fidelity. This seems reasonable at early scale. At production load, the telemetry bill arrives.

Fix: Build sampling into the architecture before production load hits, not after. It is significantly harder to retrofit a tail sampling gateway into a production topology under pressure than to include it in the initial design. The cost of full fidelity telemetry scales roughly linearly with traffic; the bill at production load can be orders of magnitude higher than at development or staging load. Plan for it. The sampling and cardinality decision doc is not a premature optimization, it is a necessary design artifact.

Terms used.
Sampling, keeping only a subset of traces to control telemetry volume and cost; every sampling strategy must balance cost reduction against the risk of discarding the traces you need most.
Head sampling, deciding to keep or drop a trace at its start, before the outcome is known; cheap and stateless, built into the SDK and propagated via the sampling flag, but fundamentally blind to errors and outliers.
Tail sampling, buffering a full trace and deciding to keep or drop it only after completion, based on what actually happened; preserves errors and slow outliers, but requires a stateful gateway Collector with trace ID based routing.
Sampling flag, the bit in the traceparent header that records the sampling decision made at trace start; downstream services read this bit and respect it so the whole trace agrees on keep or drop.
Cardinality, the count of unique attribute value combinations for a metric; each unique combination is a separate stored time series, so cardinality directly drives storage cost, query performance, and ingestion limits.
Cardinality bomb, a metric label whose set of possible values is unbounded or grows with traffic (user IDs, request UUIDs, raw URLs with embedded identifiers), causing series explosion when shipped to a metrics backend.
Time series, a single stream of a metric's values over time, uniquely identified by the metric name plus one specific combination of all its attribute values; the unit that metrics backends store, index, and charge for.
Span attributes, key value pairs on a span describing the work; the right home for high cardinality data like user IDs, request identifiers, and full URL paths because each attribute lives on one span record rather than creating a separate stored series.
Agent (deployment pattern), a Collector running close to an application (sidecar or per host daemon) for local batching and forwarding; not appropriate for tail sampling because it cannot see the full trace.
Gateway (deployment pattern), a central Collector tier that receives from agents and does stateful work including tail sampling; requires trace ID based routing to ensure all spans for a trace reach the same replica.
OTLP, the OpenTelemetry Protocol, the native wire format for transmitting telemetry between SDKs, Collector agents, and gateway tiers.
Processor, the Collector stage that transforms the stream; tail sampling policies live in a processor at the gateway tier.
Trace waterfall, the UI rendering of a trace as nested time bars; gaps and orphaned spans in the waterfall are a common symptom of broken sampling configuration.
Semantic conventions, OTel's standardized attribute name dictionary; using http.route with the correct template format (not raw paths) is a semantic convention rule that also prevents cardinality explosions.

Going deeper.

Read:
The OpenTelemetry documentation on the tail sampling processor in the Collector describes the available policy types, status code, latency, and probabilistic policies, and how to combine them. Reading the configuration schema is the concrete next step after understanding the concepts here. The W3C Trace Context specification explains the exact bit encoding of the sampling flag in traceparent if you want to understand how propagation works at the wire level.

Practice:
Take one real service, or a representative service from your organization, and work through the full artifact template above. The metric label audit is particularly valuable to do for real, because cardinality bombs are often already present in production metrics and nobody knows they are there. Pull the actual exported metric names and attribute keys, estimate cardinality for each, and flag anything suspicious.

Run the Collector locally with a tail sampling processor configured to keep status error traces and drop everything else, and confirm with a test request that an error trace survives while a success trace is dropped. This hands on verification makes the buffering mechanics concrete in a way that description alone cannot.

Bridge to rung 9:
With sampling controlled, errors and slow traces preserved, cardinality bombs defused, you have the right data arriving at your backend. The next question is how to turn that data into answers under pressure. Rung 9 is about instrumenting backward from the questions you will ask during an incident: what does the SLI/SLO/error budget model look like for this service, what does a burn rate alert tell you about urgency, and how do you move fluently from an alert firing to a trace showing the slow span to the correlated logs explaining why it was slow. The data discipline of rung 8 is the foundation; the investigation fluency of rung 9 is what makes that data actionable.


Part 13. From Telemetry To Answers.

L09, From Telemetry to Answers.
The whole ladder pays off here: turning raw signal into decisions under pressure, SLIs, SLOs, burn rate alerting, RED and USE, and the cross signal investigation that moves from alert to root cause in minutes.

Tier: Expert Lesson handle: An SLI/SLO spec with fast burn and slow burn alert definitions, a RED/USE signal classification, and a written cross signal investigation walkthrough for a real service.

Intuition.

A homicide detective doesn't walk into a city and start collecting facts. She doesn't knock on every door, photograph every car, transcribe every security camera in a ten block radius, and then hope that the answer falls out of the pile. That's not how it works. She starts from the question she'll eventually have to answer under oath, who killed this person, when, with what, and why, and she works backward. Every piece of evidence she gathers exists to answer one of those questions or to close off a line of inquiry. Evidence that doesn't answer anything gets noted and set aside. Evidence that contradicts her working theory gets examined most carefully of all. She is instrument forward and question backward: the instrument (the investigation) serves the question, not the other way around.

Most telemetry practice runs in the opposite direction. Teams instrument what's easy to instrument, the libraries that auto instrument, the things the platform emits by default, whatever the previous engineer wired up, and then they build dashboards from what's available, and they alert on thresholds that seemed reasonable at the time. The result is a city full of facts and no answer. When the pager goes off at 2 a.m., the engineer opens fifteen dashboards and tries to triangulate meaning from a field of noise. The CPU graph spiked. The latency histogram shifted. Something is happening, but what, and does it matter to the user?

Expert level observability is the detective's inversion. You start from the questions you will need to answer under pressure: "Is this service failing users right now, and how badly? Which operation is slow? What happened to this specific request?" Every span you add, every metric you define, every log field you stamp, it earns its place by answering one of those questions. Telemetry that can't be connected to a question is decoration. And decoration, at scale, is a tax.

This lesson is about closing the loop. Everything from rungs 1 through 8 was setup. Propagation kept the trace whole. Instrumentation put meaningful attributes on spans. Structured logging stamped trace IDs onto every log record. Tail sampling kept the errors you'd need. This rung is where you use all of it: define what "the service working" means with precise mathematics, alert only when it matters, and walk from an alert to a trace to a correlated log entry, the full investigation, in minutes, not hours.

What's actually happening.

The expert inversion: instrument backward from questions.

The instinct at every rung below this one is additive. You learn about spans, you add spans. You learn about structured logging, you add fields. This is fine in early stages. But at expert level, the discipline reverses. The question becomes: what will I need to know under pressure, and is the telemetry I'm emitting sufficient to answer it?

In practice this means sitting down before you instrument and writing out the questions in plain English:
Is the service serving users successfully right now?
If not, is it affecting all users or a subset?
Which operation in the request path is responsible for the elevated latency?
What was the exact error the downstream call returned, and what input triggered it?
Was this an isolated failure or a pattern that started N minutes ago?

Every signal you add should map to at least one of these. If it doesn't, you have a strong case to not add it, or to prune it once you find it sitting in a dashboard nobody opens.

This isn't minimalism for its own sake. Telemetry has real cost: ingestion, storage, query time, and, most insidiously, the cognitive overhead of filtering signal from noise when you're already stressed at 2 a.m. Every unnecessary metric is a series that might be cardinality exploded by a future label, every unnecessary span is latency and payload on your hot path, every unnecessary log field is noise in the grep. The discipline of asking "what question does this answer?" is also the discipline of keeping your cost and complexity manageable.

SLIs: a precise signal of user experience.

A Service Level Indicator is the formalization of "is the service working?" into something you can measure unambiguously. The canonical form is a ratio:

"Good" and "valid" are the two definitions you must write down. "Valid" is the denominator: which events count as attempts. "Good" is the numerator: which of those attempts succeeded by the user's definition.

For a request serving service this is often:
Valid events: all HTTP requests to the service that are not health check probes, not requests from internal load balancer monitors, and not intentionally synthetic traffic.
Good events: valid requests that returned a non 5xx status code within the agreed latency threshold.

Notice the latency threshold in the "good" definition. A request that eventually returns 200 after 45 seconds has not served the user well. If your SLI doesn't include latency in the numerator definition, you can have a 100% success rate SLI while your users are staring at a spinner. The numerator definition is where you encode actual user experience, not just "the server didn't crash."

Different services have different natural SLI shapes:
Availability SLI: good = request returned non error; valid = all requests. Simplest to implement; misses slow but nominally successful requests.
Latency SLI: good = request completed within threshold T; valid = all requests. Encodes the performance dimension. You often define multiple latency SLIs at different percentile thresholds.
Quality SLI: good = request returned a complete, correct response; valid = all requests. Harder to measure but relevant when partial responses exist (e.g., a search that returns results but with one index shard offline).
Freshness SLI: good = data was updated within N seconds of its source; valid = all reads. Relevant for pipelines and caches where stale data is the failure mode.

The numerator and denominator both come from metrics. Usually you're counting events by attribute values, a counter keyed on http.response.status code gives you the error slice, a histogram keyed on duration gives you the latency under threshold slice. This is why semantic conventions matter: if every service names status codes differently, your SLI calculation breaks the moment you try to standardize it across a fleet.

SLOs: turning the SLI into a target.

An SLO is a target value for an SLI over a rolling window:

The window matters as much as the number. A 30 day rolling window means every minute of every day is live in your budget calculation. Yesterday's incident still costs you today. This is intentional: it creates sustained pressure to prevent recurring problems, not just to resolve acute ones.

The 99.9% choice encodes a business decision. It says: we expect to fail one request in a thousand, and we've agreed with our users (or our product team, or ourselves) that this is acceptable. The number isn't arbitrary, it comes from asking: what failure rate starts to affect user perception? What failure rate leads to customer churn, contractual penalties, or legal exposure? What failure rate is our architecture realistically capable of delivering?

Choosing an SLO that's too tight is as harmful as one that's too loose. An SLO of 99.99% for a service running on a single availability zone is a lie, the infrastructure cannot deliver it, which means the error budget will always be depleted, which means the team will always be in incident mode, which means the budget becomes meaningless noise. SLOs that nobody believes stop being used.

Error budgets: the allowed amount of failure.

The SLO implies an error budget: the complement of the target over the window.

For a 99.9% SLO over 30 days:

This is a cumulative budget, not a per incident budget. You can spend it in one 43 minute outage, or spread it as a 0.1% error rate across the whole month. The budget is a resource. Teams use it consciously: if the budget is full, you can deploy risky changes because you have room to absorb failures. If the budget is nearly empty, you slow down, freeze changes, or activate incident protocols. This is the SLO's second purpose beyond alerting, it's a negotiation lever between reliability and feature velocity.

Burn rate: how fast you're spending the budget.

Burn rate is the ratio of current error rate to the error rate that would exactly exhaust your budget by the end of the window. A burn rate of 1 means you're depleting the budget at exactly the pace that spends it evenly. A burn rate of 10 means you're spending it ten times faster, you'd exhaust a 30 day budget in 3 days.

If your SLO is 99.9% (0.1% allowed errors) and you're currently seeing 1% errors:

Burn rate is the bridge between the SLI measurement and the alerting threshold. You don't alert on raw error rate because raw error rate jitter is normal and meaningless. You alert on burn rate because burn rate tells you something about budget consumption, about whether the user experience is degrading at a rate that matters.

Fast burn and slow burn alerting.

The two tier alert structure maps to two distinct failure patterns:

Fast burn is an acute problem. Something went very wrong and you're burning your monthly budget in hours. A fast burn alert should wake someone up. The typical threshold is a burn rate that would exhaust the budget in roughly one hour, which for a 30 day budget means a burn rate around 14x (because 30 days / 1 hour ≈ 720, and you want a safety factor). You evaluate this over a short window, typically 5 minutes or 1 hour, to catch real failures quickly.

Slow burn is a sustained bleed. The service is degraded below its SLO, but slowly enough that it won't exhaust the budget for days or weeks. Nobody needs to be paged out of bed, but someone needs to notice, open a ticket, and fix it before it compounds. The typical threshold is a burn rate that would exhaust the budget in roughly 3 days, evaluated over a longer window (6 hours or more) to avoid reacting to transient noise.

The reason for two thresholds at two windows is a specificity tradeoff. A short window catches problems fast but is noisy, transient spikes in error rate will trigger it even if the budget impact is negligible. A long window is accurate about sustained problems but slow to catch acute ones. You need both. The fast burn alert catches the outage; the slow burn alert catches the quiet degradation that never crests a single threshold but steadily drains your ability to absorb real incidents.

Crucially, neither alert pages on a cause. Neither says "CPU over 80%" or "queue depth above 1000." Both say the same thing: "the user experience is degrading at a rate that consumes your budget." That framing changes how the on call engineer interprets the alert. It's not "go look at CPU", it's "users are having a bad experience, go find out why." The investigation starts fresh, from the user's perspective, not from a predetermined symptom. This is what separates symptom based alerting from cause based alerting, and it's the most important mindset shift in reliability engineering.

RED and USE: what to measure in the first place.

Before you can define SLIs, you need to know what to measure. Two complementary frameworks cover almost every service:

RED (Rate, Errors, Duration) is for request driven services, anything that receives requests and returns responses. HTTP services, gRPC services, GraphQL APIs, database query handlers. The three measurements are:
Rate: how many requests per second is this service handling? Rate is the throughput signal. Drops in rate can indicate upstream problems (nobody is calling you because the caller is down) or that requests are queuing and not completing.
Errors: what fraction of requests is returning an error? This becomes the error numerator in your availability SLI.
Duration: how long do requests take? This becomes your latency SLI. Duration is almost always measured as a histogram to preserve percentile information, you want to know the 50th, 95th, and 99th percentile latencies, not just the mean.

RED is deliberately narrow. You don't need to measure CPU, memory, or disk for a request driven service, those are internal implementation details. If the service is handling requests successfully within its latency SLO, it doesn't matter if CPU is at 95% (it's coping) or 5% (it's idle). The user experience is what matters, and RED captures it directly.

USE (Utilization, Saturation, Errors) is for resources: queues, thread pools, database connection pools, CPU, memory, disk, network interfaces. Resources are not request driven, they don't receive requests, they are consumed by requests. The three measurements are:
Utilization: what fraction of the resource's capacity is being consumed right now? A connection pool at 30% utilization is healthy. A connection pool at 95% utilization is a risk.
Saturation: is work piling up because the resource is full? A queue with non zero depth when the consumer is active signals saturation. A thread pool where requests are waiting for an available thread is saturated. Saturation is the leading indicator of impending failure, it often appears before errors do.
Errors: are there errors in consuming or allocating the resource? Failed connection attempts, disk write errors, OOM kill signals.

The distinction between RED and USE matters for instrumentation decisions. You apply RED to the services that serve your users (the request driven components). You apply USE to the infrastructure those services depend on (the connections, queues, and compute they consume). Together they give you a complete picture: RED tells you whether the user experience is acceptable, USE tells you which resource constraint is the reason it isn't.

Most services need both: RED on their own request handling, and USE on the resources they depend on (their own outbound connection pools, their message queue depths, their thread pool). Knowing that your service's latency SLI is degrading (RED: Duration) and simultaneously that your downstream connection pool is at 98% utilization (USE: Utilization) is already most of a root cause.

The cross signal investigation: the payoff.

This is what the whole ladder built toward. An alert fires. You are on call. Here is the investigation, step by step, and here is why each step works because of the earlier rungs.

Each arrow is a pivot enabled by a lower rung done correctly: propagation kept the trace whole, instrumentation gave the span meaningful attributes, correlation stamped the logs.

Step 1, The alert fires. Your fast burn alert triggers. It says: "availability SLI is burning at 15x normal rate, evaluated over the last 5 minutes." You know immediately what this means: roughly 15% of requests are failing, and if this continues, your entire monthly error budget will be gone in about two days. This is a real user impact, worth investigation now.

Step 2, Pivot to the metrics dashboard. Your SLO dashboard shows the error budget burn rate and the raw availability SLI trending down. You look at the error rate broken down by endpoint, you have this because your instrumentation follows semantic conventions and uses http.route as a metric attribute. One endpoint is generating the bulk of the errors. The other endpoints are clean.

This scoping is only possible because your metrics have the right attributes. If every endpoint's errors were rolled into a single counter, you'd know something was broken but not where to look. The attribute is doing the work.

Step 3, Pivot to traces. You open your trace backend and filter for traces on the route with in the last 5 minutes. You find dozens. You open one. The trace waterfall shows the request hitting your API gateway (10ms), routing to the recommendations service (8ms), which calls the user profile service (7ms) and then the recommendations engine service, where the span width blows out to 4,800ms before returning an error.

The span on the recommendations engine call has and an attribute rpc.grpc.status code showing a timeout code. The wide bar in the waterfall and the status code together tell you: the recommendations engine is timing out. This is the slow span.

This step worked because propagation (rung 4) kept the trace whole across three services. If the recommendations service had started a new trace instead of continuing the parent trace from the API gateway, you'd see three disconnected traces and no tree. The timeout would be invisible as a single event.

Step 4, Pivot to logs. The recommendations engine span has a trace id. You copy it. You go to your log backend and filter for. You see the logs from the recommendations engine for exactly this request. There's an error log. There's a stack trace. There's the exact exception type.

You now know: the recommendations engine is timing out waiting for the product catalog service. The query is scoped to a specific user segment. This is specific enough to act on.

This step worked because structured logging (rung 6) stamped trace id onto every log record. If logs were free text without correlation IDs, you'd be grep ing through hundreds of log lines from the recommendations engine trying to find the one that belongs to your specific request.

Step 5, Form a hypothesis. The product catalog service is slow or down for queries in the electronics category for new user segments. You check the product catalog service's own RED metrics, and you see that its latency has been elevated for about 15 minutes, coinciding with when the burn rate started climbing. You also check USE metrics on the product catalog service's database connection pool, it's at 97% utilization, with a non zero queue depth. The saturation indicator was there before the latency spike fully materialized.

Root cause: the product catalog database connection pool is exhausted, likely due to a slow query introduced in a recent deploy. The saturation signal was the leading indicator. The slow recommendations engine calls were the downstream effect. The SLO burn was the user visible symptom.

Total time from alert to root cause hypothesis: under 10 minutes, touching three signals in sequence, each pivot enabled by a lower rung being implemented correctly.

Why it only works if the lower rungs were done right.

The cross signal investigation is not magic. Each step has a dependency:
Traces stayed whole because context propagation (rung 4) was correctly implemented at every service boundary. One broken propagation point would have severed the trace tree at the recommendations engine, hiding the downstream timeout.
The trace waterfall showed the slow span because instrumentation (rung 5) created meaningful spans with the right kinds, client spans on outbound calls, server spans on inbound, with semantic convention attributes like rpc.grpc.status code that told you what kind of failure it was.
The log pivot worked because structured logging and correlation (rung 6) stamped trace id on every log record and kept the exception detail in a structured field, not buried in a free text message.
The error traces were present in the backend because tail sampling (rung 8) was configured to keep error traces, not sample them away. If you were head sampling at 1% without a tail sampling rule for errors, there's a 99% chance that specific failing trace was dropped.

The whole chain is a sequence. Each rung's discipline is a load bearing pillar for the investigation capability at this rung.

Judging telemetry's worth.

The final discipline of this rung is pruning. Once you've run a few cross signal investigations, you start to know which signals you actually reach for and which you ignore. Metrics whose dashboards nobody opens in six months. Spans on internal bookkeeping code that never appear in a trace waterfall investigation. Log fields from an old debug session that never made it into a query.

These are costs without questions. The discipline is to name them and remove them, or at minimum to document why they exist. A useful forcing question: can I name a specific on call investigation scenario where I would need this signal? If the answer is no, the signal has no justified place in your instrumentation budget.

This is not a one time audit. It's an ongoing practice: new features add new signals, old features get deprecated, and telemetry should evolve with the service. The goal is a corpus of signals where every piece has a question it answers, and the answers are the ones you need when it matters most.

The workflow (copy this).
Write down the questions first. Before touching instrumentation, write out the five questions you will need to answer when this service is having a bad day. Be specific. "Is something wrong" is not a question; "which endpoint has elevated error rate, and is it affecting all users or a segment?" is.
Define valid events. Specify precisely which events count as attempts at service delivery. Exclude health checks, internal synthetic probes, and deliberately retried requests if they would double count. Write this definition in prose, then implement it as a metric filter or label.
Define good events. Specify what "success" means from the user's perspective. For availability, this is non error responses. For latency, this is responses under a threshold. Include both dimensions if your service has meaningful latency requirements, not just availability.
Set the SLO and derive the error budget. Choose a target percentage and a window. Calculate the total error budget the target allows. Write this down where the team can see it. Confirm with product and engineering leadership that the number reflects actual user requirements, not a guess.
Specify fast burn alert. Choose a burn rate multiplier (e.g., 14x) that would exhaust the budget in roughly one hour. Choose a short evaluation window (5, 60 minutes). Write the alert condition. Write the runbook step: "this alert means users are experiencing failures now; begin investigation immediately."
Specify slow burn alert. Choose a burn rate multiplier that would exhaust the budget in roughly three days. Choose a longer evaluation window (several hours) to filter noise. Write the alert condition. Write the ticket trigger: "this alert means sustained degradation; investigate within one business day."
Classify key signals under RED and USE. For your own service's request handling: define Rate, Error, and Duration metrics. For each resource your service depends on (connection pools, queues, caches): define Utilization, Saturation, and Error metrics. Annotate each with the question it answers.
Run a dry run investigation. Take a real or synthetic trace from the past week where something interesting happened. Practice the pivot sequence: alert becomes metric scoping becomes trace becomes correlated log. Time yourself. Identify the missing links, a missing attribute, a missing correlation stamp, a trace that was sampled away.
Prune what has no question. After the dry run, list every metric, span type, and log field your service emits. For each, write the question it answers. Anything without a question is a candidate for removal in the next sprint.

Produce the artifact.

The artifact for this lesson is a written SLI/SLO spec, burn rate alert definitions, RED/USE signal classification, and a cross signal investigation walkthrough. Here is a filled example template:

Pitfalls.

Pitfall 1: Alerting on causes instead of symptoms.
The tell: your alerts say "CPU over 80%," "memory over 90%," "queue depth above 500." You get paged on CPU spikes that have zero effect on user experience. You miss real incidents because the resource metric happened to stay below threshold.
Fix: move alert thresholds to SLO burn rate. Cause metrics (CPU, queue depth) are for investigation dashboards, not alert conditions. The question "is the user experience failing, and how fast?" is always the right alert.

Pitfall 2: SLIs that don't reflect user experience.
The tell: your SLI measures "request returned non error" but your service's actual user promise includes latency. A 200 response after 30 seconds registers as a success in your SLI. Your SLO looks green while users are frustrated.
Fix: include latency in the good event definition. A good event is a non error response within an agreed latency threshold. Define the threshold from actual user experience data, not an arbitrary number.

Pitfall 3: No defined "valid events," so the denominator is wrong.
The tell: your SLI includes health check probes, synthetic monitors, and load balancer pings in the denominator. These are always successful, which inflates your SLI and makes the error budget look larger than it is. When a real incident happens, the error rate is diluted by thousands of successful health checks.
Fix: filter the denominator explicitly. Valid events are user initiated requests for the service's purpose. Document the filter criteria and implement them as metric label selectors or recording rules.

Pitfall 4: Paging on every blip, alert fatigue.
The tell: your fast burn alert fires several times a week on transient spikes that resolve on their own within minutes. Engineers start ignoring the alert, silencing it, or preemptively resolving it without investigation.
Fix: use two evaluation windows for the fast burn alert (a short window to detect and a longer window to confirm) so a single transient spike doesn't alone trigger the page. If fatigue persists, check whether your SLO target is too tight for your infrastructure's realistic baseline.

Pitfall 5: Collecting telemetry nobody queries.
The tell: your service emits 200 metric series but your SLO dashboard uses 12 of them. You have spans on every internal helper function. Your logs have 40 fields but you only filter on 4.
Fix: run the quarterly audit. For each signal, name the question it answers. Signals without questions are candidates for removal. The cognitive cost and literal dollar cost of unused telemetry is real.

Pitfall 6: Vanity dashboards disconnected from the investigation path.
The tell: you have a beautiful dashboard with 30 panels organized by infrastructure domain (database, cache, queue, network). When an alert fires, nobody uses the dashboard because it's organized around infrastructure, not around the investigation workflow.
Fix: organize investigation dashboards around the signal pivot sequence: SLO burn rate at the top, RED breakdown by endpoint in the middle, USE metrics for key dependencies at the bottom. The dashboard should be the visual form of the investigation workflow, not a catalog of available metrics.

Terms used.
SLI (Service Level Indicator): a precise signal of service health, usually the ratio of good events to valid events, the mathematical definition of "is it working?"
SLO (Service Level Objective): the target value for an SLI over a window (e.g., 99.5% over 30 days); the threshold below which the service is failing its users by agreement.
Error budget: the allowed amount of failure implied by an SLO, the complement of the target over the window, expressed as time or event count; a resource that can be spent consciously.
Burn rate: the ratio of current error rate to the error rate that would exactly exhaust the budget over the window; greater than 1 means you're ahead of budget consumption pace.
Fast burn / slow burn alert: two alerting tiers, fast burn pages on rapid budget consumption (an acute incident), slow burn tickets on sustained quiet degradation; both alert on symptoms, not causes.
RED method: Rate, Errors, Duration, the three measurements for request driven services that directly capture user experience.
USE method: Utilization, Saturation, Errors, the three measurements for resources (pools, queues, CPU) that capture infrastructure health.
Cross signal investigation: the workflow of pivoting from a metric/SLO alert to traces of affected requests to correlated logs at the failing span, reaching root cause in minutes.
Trace waterfall: the UI rendering of a trace as nested time bars; the wide bar identifies where latency lives.
Cardinality: the number of unique combinations of a metric's attribute values; high cardinality attributes on metrics explode series count and cost, but belong on spans and logs.
Semantic conventions: OTel's standardized attribute names (e.g., http.route, rpc.grpc.status code) that make telemetry consistent across services and queryable at fleet scale.
trace id: the identifier shared by all spans in one trace; the key that enables the pivot from a span to its correlated logs.
Tail sampling: buffering a complete trace and keeping it based on outcome (error, slow) rather than sampling at the head; ensures error traces are available for investigation.
Structured logging: emitting logs as key value records so fields like trace id, downstream service, and elapsed ms are queryable rather than buried in free text.
Span attributes: key value pairs on a span (e.g., http.route, rpc.grpc.status code) that make the span's content readable and filterable without opening the logs.
Context propagation: serializing the active trace across service boundaries via W3C traceparent/tracestate headers so a distributed request remains one connected trace.
Telemetry: the umbrella term for the data a system emits about its own behavior, logs, metrics, and traces, treated here as evidence to be gathered in service of specific questions.
Observability: the property of being able to ask new questions about a system from the data it already emits; at expert level, the discipline of instrumenting to answer those questions before they're asked under pressure.

Going deeper.

Read:
The Google SRE Book chapters on SLOs, error budgets, and eliminating toil are the foundational text for the alerting philosophy in this lesson. The chapters are available free at sre.google/sre book. They go deeper on error budget policy, toil measurement, and the organizational dynamics of SLO based reliability.
Brendan Gregg's USE method documentation (brendangregg.com) covers the resource framing in depth, with worked examples across every major resource type (CPU, memory, network, disk, queues). His systems performance work is the practical grounding for the USE half of this lesson.
The Google SRE Workbook chapters on alerting on SLOs and on SLO implementation are the best practical treatment of multi window burn rate alert design.

Practice:
Take a service you currently own. Write its SLI/SLO spec from scratch using the artifact template. If you discover you can't define "valid events" precisely, that's a gap in your instrumentation to fix.
Run the investigation drill. Find a real trace from the past week where latency was elevated. Practice the pivot sequence cold, metric scope, trace open, log pivot via trace id. Document any missing links you hit.
Run the telemetry audit. List every metric your service emits. For each, write one sentence: "This metric answers the question." Any blank is a removal candidate.

Bridge to rung 10: Everything in this lesson applies to one service. You can define its SLI, set its SLO, write its burn rate alerts, classify its signals, and run its investigations fluently. The challenge at rung 10 is doing this consistently and affordably across a fleet of dozens or hundreds of services, without each team reinventing the SLI definition, without cardinality exploding the metric store, without the Collector topology buckling under the signal volume. Rung 10 is the architecture and governance layer: the shared semantic convention contract so every team's http.route attribute means the same thing; the Collector topology that enforces cardinality budgets before they hit the backend; the sampling policy that keeps error traces without keeping everything; the cost model that tells you what it costs to answer the questions you've chosen to answer. The discipline you built in this lesson is the foundation. The fleet is the multiplier.


Part 14. Observability Architecture And Governance.

Observability Architecture & Governance.
The dominant problem at fleet scale is not any one service, it's that without a shared vocabulary and a governed pipeline, every team's telemetry is an island.

Tier: Master Lesson handle: An observability architecture decision record for a multi service system: the resource/semantic convention contract, the Collector topology with per stage responsibilities, the sampling and cardinality budget policy, a volume no cardinality no retention cost estimate (with "verify against current pricing" callouts), and a paragraph on how vendor neutrality lets you migrate backends without re instrumenting, each choice justified by the questions it keeps answerable.

Intuition.

Think about the difference between building one house and planning a city.

When you build one house, you make every decision yourself. You pick where the front door goes, what you call each room, how the electrical panel is labeled. Nothing needs to agree with anything outside your lot line. If you change your mind and call the study "the office" or rewire the kitchen, it affects nobody but you.

Now imagine ten thousand houses, each built by a different crew, over ten years, in a city where nobody ever agreed on street names. One crew calls it "Main Street." Another calls it "Central Avenue." A third draws their map in a completely different coordinate system. Emergency services try to navigate. A dispatcher gets a call: "the building on Main Street is on fire." Which one? There are fourteen streets someone called Main.

That is exactly what a large engineering organization's observability practice looks like when it grows without governance. Every service team instruments their code. They emit spans. They emit metrics. They write logs. But Team A names their route attribute http route. Team B names it http.route. Team C names it request.path. The monitoring platform sees all of it, but when an incident spans three services, the on call engineer cannot join Team A's traces to Team B's because the key doesn't match. The dashboards exist; they just don't talk to each other.

The city planning analogy goes further. A city planner doesn't build every house. They establish the grid, the street coordinate system, the zoning rules, the utility conduit specifications, and then individual builders work within those constraints. The constraints look like friction from inside one house. From above, they're what makes the city navigable.

At rung 10, your job is to be the city planner. You are not writing instrumentation for a single service. You are establishing:
The coordinate system (the resource model and semantic convention contract) so every signal knows what emitted it and every attribute means the same thing across teams.
The road network (the Collector topology) so telemetry flows efficiently from every corner of the fleet to the right processing stages and the right backends.
The zoning laws (the cardinality budget and sampling policy) so no one team can accidentally build a skyscraper in a residential zone and bring down the neighborhood's infrastructure budget.
The utility cost model so everyone understands what it costs to keep a street lit, and governance can be a conversation about tradeoffs rather than a surprise bill.
The building code (vendor neutrality as a strategy) so that when you decide to move from one utility provider to another, you don't need to rebuild every house in the city, just reroute the pipes.

This is the master rung because none of it works without everything below it. You cannot govern cardinality without understanding the data model (rung 3). You cannot design a topology without understanding propagation (rung 4) and sampling (rung 8). You cannot justify a semantic convention contract without knowing what makes telemetry into answers (rung 9). This lesson synthesizes the full ladder into a single governing practice.

What's actually happening.

The fleet wide resource model: tagging every signal so you always know what emitted it.

Every piece of telemetry in OTel carries a resource, a set of key value attributes that describe the entity that produced it. The resource is not per signal metadata; it is attached to the entire SDK instance and stamped on everything that instance emits.

The minimum viable resource contract for a fleet has four fields:
service.name, the canonical name of the service. Not the hostname. Not the container ID. The human meaningful service name that teams refer to in incident tickets and architecture diagrams. This is foundational because it is the primary join key across signals from a single service.
deployment.environment (or an equivalent convention your org chooses), which environment this is: production, staging, canary. Without this, a metric spike in staging pollutes the alert that pages your on call.
service.version, the deployed version. This is what lets you correlate a latency increase to a specific release in the error rate chart, and it is the field that makes deployment tracking meaningful.
Ownership metadata, team, cost center, tier, or however your organization routes accountability. The exact attribute name is yours to choose; what matters is that it exists and is consistently populated.

The resource model is governance, not engineering. A processor in your gateway Collector can enrich missing resource attributes from Kubernetes metadata (pod name, namespace, labels) via the k8sattributes processor. But the authoritative fields, especially service.name, must be set correctly at the SDK level, because enrichment can add context but it cannot fix a service that was deployed under an incorrect name. An orphaned telemetry stream with or in production is the urban equivalent of an address that doesn't appear on the map.

The contract should be written down, versioned, and linked from every team's instrumentation checklist. It is not a configuration file; it is a social agreement with tooling enforcement.

The semantic convention contract: a shared vocabulary across teams.

Semantic conventions are OTel's built in standardized dictionary of attribute names. They specify things like: a span that represents an inbound HTTP request should have an attribute http.request.method for the verb, http.route for the matched route pattern (not the raw URL), and http.response.status code for the outcome.

At the level of one service, semantic conventions are just a style guide. At fleet scale, they are the street naming system.

When Team A's service calls Team B's service, there are two spans involved: a client span on Team A's side and a server span on Team B's side. If both teams follow the same semantic conventions, an analyst can write a single query, "show me all traces where http.route is and http.response.status code is 500", and it will return spans from both services with consistent, joinable data. If Team A uses route and Team B uses http route and Team C uses endpoint, that query returns nothing useful.

The semantic convention contract for your fleet is a document that specifies:
Which OTel semantic conventions you require (HTTP, database, messaging, RPC, whatever applies to your stack).
Any organization specific attributes you add on top (tenant ID, feature flag key, business transaction name) and their exact attribute names, types, and cardinality rules.
What is forbidden: attribute patterns that create cardinality bombs (raw user IDs, request UUIDs, full SQL query strings with parameter values).
How it is enforced: a linter in CI that fails builds for attribute name violations, a processor in the Collector that drops or hashes forbidden high cardinality fields, or both.

The contract is not optional guidance. Guidance that is optional is a wishlist. The contract is what the Collector enforces, what the CI linter checks, and what the on call runbook assumes. That is the difference between a city with building codes and a city where each building's electrical system is a complete surprise to the fire department.

Collector topology as architecture: agents, gateways, and per stage responsibilities.

The Collector is a standalone pipeline process: receivers ingest telemetry, processors transform it, exporters send it to backends. The architecture question at fleet scale is not whether to use the Collector, you should, for every signal, but where to place instances, how many tiers to run, and what each tier is responsible for.

The canonical pattern is two tier.

Agent tier, one Collector per host or one sidecar per pod, running close to the application. The agent's responsibilities are:
Receive telemetry from the local SDK over OTLP (low latency, local network, no cross datacenter hop).
Add local context the SDK doesn't have: Kubernetes pod metadata, host attributes, cloud provider region.
Batch and compress before forwarding to the gateway tier.
Buffer briefly against gateway unavailability, not minutes, but enough to survive a transient blip.
Perform no stateful operations. The agent does not tail sample. It does not join spans across requests. It is a fast, lightweight relay.

The agent is your offload layer. By receiving on the local network and forwarding over a single persistent connection to the gateway, you eliminate direct connections from every SDK instance to every backend. A fleet of a thousand services talking directly to a backend is a thousand simultaneous connections opening and closing; a fleet of a thousand agents each talking to a small gateway cluster is manageable.

Gateway tier, a small cluster of Collectors behind a load balancer, receiving from all agents. The gateway's responsibilities are:
Tail sampling: buffer traces by trace ID, evaluate the complete trace against policy (keep errors, keep slow traces, probabilistically sample the boring ones), then forward keepers.
Central policy enforcement: redact PII, drop forbidden attributes, enforce cardinality budgets via the filter processor.
Fan out: export to multiple backends simultaneously (e.g., your primary traces backend plus a cold storage bucket).
Routing by signal or by tenant: send metrics to one backend, traces to another; route team A's signals to team A's namespace.
Semantic enrichment that requires cross signal or fleet wide context.

The gateway is stateful because tail sampling is stateful, it needs to see all spans of a trace before deciding. This statefulness has a critical implication: tail sampling requires that all spans of the same trace land on the same gateway instance. You achieve this via trace ID aware load balancing (the loadbalancingexporter in OTel's contrib repo routes by trace ID). Without it, a trace's spans scatter across gateway instances, none of which ever sees the complete trace, and tail sampling produces garbage.

A single gateway instance is a single point of failure. The gateway tier must be a cluster. It must have health checks, autoscaling, and sufficient replica count to survive an instance failure during peak traffic without dropping traces. The size of the gateway cluster is driven by the volume and the memory required for tail sampling buffers, estimating this is part of the cost model work.

A third tier is sometimes warranted for organization scale federation: a global aggregation layer that receives from multiple regional gateways and provides a unified view across regions or business units. This is uncommon and should be deferred until the two tier model is genuinely insufficient.

The topology decision document should specify, for each tier:
What it receives and from whom.
What processors run and why.
What it exports and to where.
What happens when it is unavailable (backpressure behavior, buffer limits, drop policy).

Every rule that lives in a Collector config is a rule that is enforced consistently without needing every team to implement it themselves. That is the governance dividend.

Sampling and cardinality as policy, not per team choice.

At rung 8, you learned the mechanics of head and tail sampling, and cardinality as a concept. At rung 10, you govern them.

Sampling policy means: there is one authoritative set of rules for which traces the fleet keeps, and it lives in the gateway's tail sampling processor configuration, not in individual service SDKs. Letting teams configure their own sampling rates is the equivalent of letting each building in the city manage its own connection to the water main, the aggregate pressure is unpredictable, and no one can reason about total volume.

The baseline tail sampling policy should always include:
Keep all traces with at least one error span (status: error). These are the traces you will investigate; dropping them is dropping evidence.
Keep all traces exceeding a latency threshold, the specific threshold depends on your SLOs, but anything in the range of your p99 target or above is a candidate. These are the slow traces that SLO burn rate alerts are pointing at.
Probabilistically sample the remaining "boring" successes at a rate calibrated to your volume budget. The rate is not a guess; it comes from your cost model and your retention target.
Keep a small always on sample of every service's normal traffic for baseline comparison.

The tail sampling configuration in the gateway is versioned, reviewed, and deployed the same way application configuration is deployed. Changes to sampling policy are not ad hoc; they go through review because they affect evidence retention.

Cardinality budgets are enforced in the pipeline, not negotiated per team per quarter. Every metric your fleet emits should map to a signal with a documented, bounded set of label values. The gateway's filter and transform processors reject or hash attribute values that exceed defined cardinality thresholds.

Practically: before a team ships a new metric, they submit its definition, name, unit, type, and the complete set of label dimensions, for review against the cardinality budget. If a proposed label is unbounded in production (e.g., user id, request id, raw sql query), it is rejected from metrics. The same information belongs in a span attribute, where high cardinality is the point, you're navigating to a single trace, not storing a time series per user.

The budget itself is a number: the maximum number of active time series the fleet will maintain, derived from your cost model and your backend's capabilities. Dividing by the number of services gives a per service budget. Enforcing it per service prevents one team's cardinality explosion from degrading every other team's query performance.

The cost model: volume no cardinality no retention.

Every observability dollar spent is approximately the product of three variables:

Volume, how much data you produce. For traces and logs, this is bytes per second or events per second. For metrics, it is data points per scrape interval. Volume scales with traffic, with instrumentation density, and with sampling rates.

Cardinality, for metrics, the number of unique time series. For traces and logs, the average richness of attributes per event (more attributes = more bytes = more indexing cost). Cardinality is where the most surprising cost surprises originate, because a single label with ten thousand unique values creates ten thousand time series overnight.

Retention, how long you keep data. A trace from last week is expensive because it consumes storage for a week. A trace from ninety days ago costs ninety times as long. Retention is often set by compliance requirements (you must keep logs for N days) or by operational convenience (you want sixty days of traces to do a month over month comparison), but each day of retention for each byte of data is priced.

The practical use of the model is not to produce a precise dollar figure, backends price differently, compression ratios vary, and costs shift with vendor negotiations. The use is to reason about tradeoffs:
Cutting tail sampling's "boring success" rate from 10% to 1% reduces trace volume by nearly 90% (at the cost of less statistical visibility into normal latency distributions).
Reducing metric label cardinality from 50,000 series to 5,000 series reduces metrics cost by roughly 90% (at the cost of less per entity breakdowns).
Reducing log retention from ninety days to thirty days reduces log storage cost by roughly two thirds (at the cost of a narrower window for forensic investigation).

Each of these is a question about which questions you need to keep answerable, and at what cost. That framing, which questions, at what cost, is the master level mental model.
Verify against current pricing: Any specific numbers in your decision record should be accompanied by a callout to verify against your actual vendor pricing at the time of decision. Pricing models for observability backends change frequently. The ratios (volume, cardinality, retention) are stable as drivers; the dollar amounts are not.

The cost model also informs gateway sizing. Tail sampling memory is a function of trace volume times the buffer window (typically one to five minutes). If your fleet produces a high volume of concurrent traces and your tail sampling window is several minutes, the memory requirement per gateway instance is substantial. That is a capacity planning input, not an afterthought.

Vendor neutrality as strategic asset.

OTel's vendor neutrality is often described as a feature ("works with any backend"). At fleet scale, it is a strategic posture.

The key architectural constraint is: no service writes directly to a vendor specific backend. Every SDK sends OTLP to the local agent Collector. The Collector sends to the gateway. The gateway sends to the backend via exporters. The vendor lives exclusively in the exporter configuration.

When you instrument directly to a vendor's SDK or ship directly to a vendor's endpoint, you create a dependency between your application code and that vendor. Migrating away means touching every service, potentially hundreds of repositories, to swap out the SDK, update the configuration, retrain engineers on a new API surface, and re instrument anything the new vendor's auto instrumentation handles differently.

When you instrument to OTel and route through the Collector, migration is a configuration change in the gateway's exporter block. You add the new exporter alongside the old one, validate that the new backend is receiving the expected data, run both in parallel for a burn in period, then remove the old exporter. Not a single service is touched. Not a single instrumentation point changes.

This is not theoretical. Many organizations have migrated between observability backends under cost pressure, feature gaps, or acquisitions. The ones that had OTel at the instrumentation layer treated it as a weekend of configuration work. The ones that had vendor specific instrumentation treated it as a multi quarter migration project.

The decision to enforce OTLP only at the service boundary, no direct vendor SDK calls from application code, is one of the highest leverage architectural decisions a platform team makes. It belongs in the decision record, explained in these terms: the cost of the constraint (teams cannot use vendor specific SDK features directly) versus the benefit (backend migration is a pipeline change, not an engineering project).

Multi homing, sending the same signal to two backends simultaneously, is a natural consequence of this architecture. You can shadow traffic to a new vendor while maintaining the current one, do a cost or capability comparison in production conditions, and cut over with confidence. The Collector's fan out exporter pattern makes this trivial in configuration.

Tying it all together: the decision record as artifact.

The observability architecture decision record is not a design document in the abstract sense. It is a set of specific choices, each answered with two questions:
Which questions does this choice keep answerable?
What does it cost (in money, in operational complexity, in engineering time) to keep them so?

Every element of the architecture should be justifiable in these terms. If you cannot answer why a sampling policy exists in terms of which incidents it leaves you able to investigate, it is cargo culted from someone else's blog post. If you cannot state the cardinality budget in terms of what it allows versus what it forecloses, it is an arbitrary number.

The record is also a living document. Fleet scale means the architecture needs a review cadence, at minimum annually, or whenever: traffic doubles, a new signal type is introduced, a major new service tier is added, the vendor pricing model changes materially, or an incident reveals a gap in coverage. The rubric at rung 1 is the instrument for that review.

The workflow (copy this).

Step 1, Write the resource/semantic convention contract.

Draft a document with four sections: (a) required resource attributes and their exact names and meanings; (b) required semantic conventions by domain (HTTP, database, messaging, whatever applies to your fleet); (c) organization specific custom attributes with cardinality rules; (d) forbidden patterns with the rationale for each. Get sign off from one representative per team before finalizing. Specify enforcement mechanism (CI linter, Collector processor, or both).

Step 2, Draw the Collector topology with per stage responsibilities.

Produce a diagram (even a text based one) showing: application SDK becomes agent Collector becomes gateway Collector becomes backend(s). For each stage, write a bulleted list of: what it receives, what processors run (and what each does), what it exports, and failure behavior. Explicitly call out where tail sampling lives, which processor enforces cardinality budgets, and where fan out exporters are configured.

Step 3, Write the sampling policy.

Specify the tail sampling rules in order of priority: keep errors (define error, status code error? exception recorded? both?), keep slow traces (define threshold relative to your SLOs), keep a baseline sample of normal traffic (specify rate), keep any synthetic or canary traffic (yes or no and why). Specify who owns this configuration and how changes to it are reviewed and deployed. Specify what happens to spans from services not yet routing through the gateway (head sampled at SDK, or rejected?).

Step 4, Set cardinality budgets per signal.

For metrics: specify the total series budget for the fleet and a per service budget. Specify the enforcement mechanism. For traces: specify the maximum number of attribute keys per span and flag any known high cardinality attributes that belong in traces but not metrics. For logs: specify which fields must be structured (key value) versus allowed to be free text.

Step 5, Build the cost estimate.

Estimate current volume per signal type (events/sec for traces and logs; series count for metrics). Estimate retention requirements per signal. Multiply by current backend pricing. Flag every number with "verify against current pricing, this estimate is based on date." Calculate the impact of the sampling policy on trace volume. Calculate the impact of the cardinality budget on metrics cost. Document the estimates in the decision record with a review date.

Step 6, Write the vendor migration paragraph.

In plain language, describe: what a backend migration looks like operationally (Collector exporter configuration change, parallel run, cutover), what the organization would need to do (update exporter config, validate data parity, notify teams of endpoint changes if any), what would not need to change (no service level instrumentation, no SDK changes, no attribute renaming), and how long you estimate it would take. This paragraph makes the value of vendor neutrality concrete to stakeholders who think of it as an abstract principle.

Step 7, Review for gaps.

Walk the ladder. Can you always know what service emitted a signal (resource model)? Can you join signals across services (semantic conventions)? Can you navigate from a metric alert to a trace to a correlated log (propagation and correlation IDs from rungs 4 and 6)? Can you investigate errors and slow traces even at low overall sampling rates (tail sampling policy)? Can you predict cost before a new service ships (cardinality budget process)? Can you change backends without touching service code (vendor neutrality enforcement)? For each "no," record it as a known gap with a remediation plan and owner.

Produce the artifact.

The full observability architecture decision record. Copy, fill in the bracketed fields, remove the instructional comments.

Service SDK OTLP Agent Collector (per host/sidecar)
(OTLP, batched)
v
Gateway Collector Cluster (N replicas)
v v
Primary backend Secondary backend / cold storage

Pitfalls.

Pitfall 1: No service.name discipline, orphan telemetry

The tell: your backend shows a service named, localhost, unknown, or the container image tag instead of a human meaningful service name. Traces from that service cannot be correlated to anything else, and incident routing is impossible because nobody knows which team owns it.

Fix: add service.name validation to your CI pipeline. The linter should fail any deployment that does not explicitly set service.name to a value on an approved list. The approved list is maintained by the platform team and is the canonical service registry. Enrichment in the Collector can patch some fields from Kubernetes metadata, but the canonical name must come from the deployment configuration, not from hostname inference.

Pitfall 2: Letting each team pick attribute names, unjoinable data

The tell: you write a query joining Team A's traces to Team B's metrics using a shared attribute, and the join returns nothing. You inspect the spans manually and discover Team A uses http.route, Team B uses endpoint, and Team C uses request path. Three services, three names for the same concept.

Fix: the semantic convention contract must be enforced, not recommended. The CI linter checks attribute names against the approved dictionary. The gateway's transform processor normalizes known aliases during a transition period, then drops the aliasing rule on a deadline. New services that want to use a non standard attribute name go through a review process where the platform team either adds it to the contract or explains why the existing convention covers the use case.

Pitfall 3: Cardinality budgets unenforced, the surprise bill

The tell: metrics cost doubles in a sprint. Investigation reveals that a new service shipped with a label dimension whose value is a per request UUID, creating millions of new time series that your backend is now storing and indexing.

Fix: cardinality budgets must be enforced in the pipeline, not just documented. The gateway's filter processor should track active series per service and alert (or hard drop) when a service approaches its budget. New metric definitions should go through a lightweight review before launch, the review is not bureaucratic overhead; it is the moment where someone looks at the label dimensions and asks "is this cardinality bounded?" If the answer is no, the label moves to a trace attribute.

Pitfall 4: A single gateway instance, single point of failure

The tell: your gateway goes down for three minutes during a deploys. Every service loses telemetry for that window. Your on call dashboard goes blank during an incident. The incident postmortem notes that trace evidence for the causal period is missing.

Fix: the gateway tier is a cluster of at minimum two instances, preferably three or more, behind a load balancer with health checks. Replica count is sized for peak traffic plus one instance failure. Tail sampling requires trace ID aware routing, so the load balancer uses consistent hashing by trace ID, not round robin. The agents should be configured to retry and buffer briefly on gateway unavailability, so a rolling restart of the gateway does not drop telemetry.

Pitfall 5: Vendor lock in via app level exporters

The tell: you decide to evaluate a new backend. Your engineers report that migrating requires updating the SDK in every service, because services are currently importing the vendor's proprietary SDK and exporting directly to the vendor's endpoint. The migration is estimated to take a full quarter.

Fix: the architectural constraint, no vendor specific SDK in application code, OTLP only to the local agent, must be established before the fleet grows, not after. If you are already in a locked in state, the remediation path is to introduce the Collector as a sidecar that accepts the vendor's native protocol (most have a Collector receiver) and then migrate services to OTLP on their own schedule, while the sidecar translates in the interim. The constraint goes into the platform team's onboarding checklist and is enforced by requiring Collector based exporting as the approved pattern in architecture review.

Pitfall 6: Cost numbers stated as fact rather than estimates

The tell: the decision record says "this architecture will cost $X per month." Six months later, the vendor changes its pricing model, ingestion volume grows faster than expected, and the actual cost is materially different. The document has lost credibility and is no longer consulted.

Fix: all cost figures in the decision record must be marked with a verification callout: "estimated at date based on vendor pricing page or contract; verify against current pricing before using for budget planning." The model (volume no cardinality no retention) is stable and should be stated plainly. The dollar figures are snapshots that expire. Make this explicit so the document retains authority as a reasoning framework even after the numbers drift.

Pitfall 7: Governance docs that nobody follows because they aren't enforced in the pipeline

The tell: the semantic convention contract exists as a Confluence page. Six months after it was written, you query for http.route across the fleet and half the services use a different attribute name. The document was read once during onboarding and never consulted again.

Fix: governance that lives only in documentation is aspirational, not operative. Every rule in the contract must have a corresponding enforcement mechanism: a CI lint check, a Collector processor rule, a required review gate. The document describes the policy and the rationale; the pipeline enforces it automatically so that compliance is the path of least resistance, not a matter of individual discipline. When a new team asks why they can't use the attribute name they prefer, the answer is in the document, and the pipeline already said no before they got to ask.

Terms used.
Observability, the property of being able to ask new, unanticipated questions about a system purely from the data it already emits, without shipping new code to investigate.
Telemetry, the umbrella term for data a system emits about its own behavior: logs, metrics, and traces.
Signal, OTel's term for a category of telemetry (logs, metrics, traces) treated as first class under a shared data model.
Resource, the set of attributes describing the entity that produced telemetry (service.name, environment, version, host), tagged onto every signal.
service.name, the standard resource attribute naming the service that emitted a signal; foundational to fleet wide correlation.
Semantic conventions, OTel's standardized dictionary of attribute names and span naming rules so telemetry is consistent across languages, libraries, and vendors.
Semantic convention contract, a fleet wide agreement that every team's instrumentation uses the same attribute names so telemetry correlates across services.
OpenTelemetry Collector, a standalone, vendor neutral pipeline process that receives, processes, and exports telemetry, decoupling apps from backends.
Receiver, the Collector stage that accepts incoming telemetry, natively over OTLP plus other formats.
Processor, the Collector stage that transforms the stream: batching, filtering, redacting, enriching, sampling.
Exporter, the Collector (or SDK) stage that sends telemetry to one or more backends; the seam where backends are swapped or fanned out.
OTLP, the OpenTelemetry Protocol, the native wire protocol for transmitting OTel telemetry between SDKs, Collectors, and backends.
Agent (deployment pattern), a Collector running close to an application (sidecar or per host daemon) for fast offload and local context.
Gateway (deployment pattern), a central Collector tier that receives from agents and does heavy stateful work like tail sampling and org wide policy.
Tail sampling, buffering a full trace and deciding after completion (keep errors and slow traces, sample boring successes); requires a stateful gateway.
Head sampling, deciding to keep or drop a trace at its start, before the outcome is known; cheap and stateless but blind to errors and outliers.
Sampling flag, the bit in traceparent that propagates the keep/drop decision so all spans of a trace agree.
Cardinality, the number of unique combinations of a metric's attribute values; each combination is a separate stored time series.
Cardinality bomb, a metric label that is unbounded or per request (user ID, UUID, raw URL) and explodes the series count, cost, and query time.
Cardinality budget, a governed limit on cardinality per signal, enforced by pipeline processors rather than discovered via a bill.
Cost model (volume no cardinality no retention), the rough drivers of telemetry cost, used to govern and budget an observability practice.
Vendor neutrality, OTel's property of letting you instrument once against the standard and route telemetry to any backend, enabling migration without re instrumenting.
Decision record, a written justification of observability architecture choices in terms of which questions stay answerable and what they cost.
SLO (Service Level Objective), the target value for an SLI over a window (e.g., 99.9% over 30 days).
Burn rate, how fast the error budget is being consumed; the basis for fast burn and slow burn alerting.
Span, the atomic unit of a trace: one named, timed unit of work with a status, a kind, and attributes.
Span attributes, key value pairs on a span describing the work (e.g., http.route, db.statement, http.response.status code).
trace id, the identifier shared by every span in one trace, the key that links them into a tree and joins correlated logs.
Trace, log correlation, stamping trace id and span id onto every log record so you can pivot from a span to its exact logs and back.
Structured logging, emitting logs as key value/JSON records with variable data in fields rather than interpolated into a message string, so they are queryable.
Context propagation, serializing context across a network or async boundary so a downstream service continues the same trace instead of starting a new one.
Cross signal investigation, the workflow of moving from a metric/SLO alert to a trace to correlated logs to reach root cause.

Going deeper.

Read:
The OTel specification's resource semantic conventions, the authoritative list of standard resource attributes. Reading the spec directly, rather than a blog post, is how you know which attributes are stable versus experimental.
The OpenTelemetry Collector contrib repository's processor and exporter documentation, specifically the tail sampling, filter, transform, k8sattributes, and loadbalancingexporter components. Each has configuration reference docs that make the topology design concrete.
Your chosen backend's documentation on cardinality limits, series pricing, and retention pricing. These change; bookmark the pricing pages, not articles that quote them.

Practice:
Write the resource/semantic convention contract for a real or hypothetical fleet of five services. Before you write a single attribute name, ask: what incident question does this field answer, and what would happen if two teams used different names for it?
Sketch a two tier Collector topology on paper, labeling each arrow with what it carries and each box with what decisions it makes. Then identify: where does tail sampling live, and why can't it live at the agent tier?
Take a metric from a system you operate. Enumerate all its label dimensions. For each dimension, classify it as bounded, effectively bounded, or unbounded. Propose what to do with the unbounded ones.
Estimate the cost impact of halving your trace sampling rate. Then estimate the cost impact of quartering your metric cardinality. Which lever has more effect in your system? The answer shapes your governance priorities.

Bridge to rung 10 (capstone synthesis):

This is the capstone. There is no rung 11.

The bridge from here goes back to the rubric. Mastery at this level is not a permanent state, it is a practice that needs to be re evaluated as the fleet changes. A year from now, your traffic has doubled, two new service tiers have been added, the vendor you selected has changed its pricing model, and three teams have joined who weren't part of the original contract discussion. Run the rubric again. Not as a test, but as a diagnostic: which rungs does the current architecture still honor, and which have drifted?

The arc from rung 1 to rung 10 is the arc from "why does observability exist" to "how do you govern it at scale." Completing that arc doesn't mean the work is done. It means you now have the vocabulary to keep doing the work as the system, and the organization, evolves around you.

The final question every master level practitioner carries: does the telemetry we have today let us answer the questions we haven't thought to ask yet? That is the definition of observability from rung 1, still true at rung 10, now applied to the entire organization's telemetry estate.


Part 15. Debug.

OpenTelemetry & the Observability Discipline: Debugging at Staff Level.
A playbook for when the observability layer itself misbehaves, traces that fragment, spans that vanish, metrics that lie or bankrupt you, and for driving a cross signal investigation to a root cause in minutes instead of hours.

There are two kinds of debugging in this domain, and a staff engineer holds both. One is using telemetry to debug production, the alert becomes trace becomes log thread. The other, harder and more specific to OTel, is debugging the telemetry itself: the trace that won't join, the label that melted the metrics backend, the spans that arrive with impossible timestamps. This page is mostly about the second, because the first is only as good as the second is trustworthy. If your instruments lie, every investigation built on them inherits the lie.

Assumes the concepts ladder vocabulary throughout.

How this layer fails.

The characteristic failure modes of an observability system are not the failure modes of application code. Learn to recognize these shapes on sight:
Fragmented traces. A single logical request shows up as two or more disconnected traces because traceparent didn't survive a hop. The tell: a service you know is in the path has traces that all start with a fresh root and no parent. This is the single most common OTel failure, and it lives at boundaries, queues, async handoffs, fire and forget calls, header stripping proxies.
Silent span gaps. A waterfall with a suspicious blank stretch that looks like latency but is actually an uninstrumented hop, real work happened, no span recorded it, and the time got attributed to the wrong parent. Absence reads as slowness.
Sampling holes. The trace you need to open doesn't exist, head sampling discarded it at the start (blind to the fact it would later error), or a tail rule didn't match it. The incident happened; the evidence was thrown away.
Cardinality explosion. A metric with an unbounded label (user id, request UUID, raw URL, error string) spawns a series per unique value. Symptoms: metrics queries crawl, the backend OOMs or rejects writes, the bill spikes. It's often a slow bleed that shipped weeks before anyone noticed.
Clock skew artifacts. Spans with negative duration, or a child span that appears to start before its parent, because two hosts disagree on the time. The waterfall geometry becomes physically impossible and latency attribution goes haywire.
Context leak / wrong parent. In a thread pool or async runtime, a span attaches to the wrong request's context, tenant A's log carries tenant B's trace id, or spans from unrelated requests braid into one trace. Rare, prod only, and deeply confusing.
Attribute / convention drift. Team A emits http.route, team B invented httpPath; the cross service query that should join them returns half the data. Correlation quietly fails without any error.
Collector as the drop point. The pipeline is refusing or shedding load, a memory limiter shedding under pressure, an exporter queue full because the backend is slow, so telemetry is delayed or dropped and it looks like the app stopped emitting.
Resource collapse. service.name fell back to a default, so every instance reports as the same unknown service and all attribution dissolves into one indistinguishable blob.
Double instrumentation. Auto and manual instrumentation both wrap the same call, so every operation is counted twice and every trace has duplicated spans, inflating latency sums and error counts.

The triage sequence, the first fifteen minutes.

Order matters because each step either localizes the fault or rules out a whole layer, cheapest and broadest first.
Confirm it's real and scope it, metrics first. Is an SLI actually burning budget, or is this jitter inside tolerance? Read the latency distribution, not the average, and note blast radius: one endpoint, one tenant, one host, or everything? You do this first because it costs seconds and decides whether this is an incident at all, and because chasing a single anecdotal trace before you know the scope is how you burn twenty minutes on an outlier.
Ask "is this the system or the telemetry?" Before you trust any instrument, sanity check that the instrument works. If traces are missing or dashboards went flat, suspect the pipeline (Collector, exporters, resource) before the app. A staff engineer who skips this ends up debugging a "prod outage" that was really a dropped exporter. Glance at the Collector's receive/export/drop metrics.
Localize the where, traces second. With scope known and instruments trusted, open an affected trace (via an exemplar off the bad metric bucket, so you get a real example, not a guess). Find the span that owns the time or the error by self time, read its kind and attributes.
Get the exact what, logs third, by trace id. Pivot from the suspect span straight to its correlated logs. Facet on a structured field (tenant, version, reason) to turn an anecdote into a pattern.

The why of the order: metrics are cheap and global, traces are mid cost and local, logs are precise and narrow. You spend the expensive, narrow instruments only once the cheap, broad ones have pointed them at the right spot. Inverting the order, grepping logs first, is the classic time sink.

Localizing the fault, cutting the search space in half.

Every good localization move in this domain is a bisection: find a midpoint that cleanly splits "the fault is before here" from "the fault is after here."
Bisect the pipeline at the Collector. This is the highest leverage cut for any "my telemetry is missing" problem. Add the debug exporter so received telemetry prints to the Collector's stdout. If your span prints, the app and propagation are healthy and the fault is downstream (exporter or backend). If it doesn't, the fault is upstream (the SDK never emitted, or a processor dropped it). One change halves the entire producer becomes pipeline becomes backend chain.
Bisect a fragmented trace hop by hop. Walk the request path and check where traceparent is present on the wire and where it's absent. The hop where it goes from present to missing is the break. Sync hops are usually innocent; put your money on the first queue, async boundary, or proxy.
Bisect slow vs. fast by comparison. Open a slow trace and a fast trace of the same operation together. The span that's fat in one and thin/absent in the other is the delta. This converts "which of forty spans is the problem" into a single visual diff.
Bisect a cardinality bomb by top series analysis. Don't guess which label exploded. Sort metric series by cardinality; the offending label is the one contributing orders of magnitude more unique series than its siblings. The fix reveals itself once the label is named.
Bisect in time against the deploy log. Nearly every observability failure, a new fragmenting boundary, a new high cardinality label, a doubled span count, starts at a change. Line the symptom's onset up against deploys and config changes. The correlation is usually the answer.

The hard bugs.

The intermittent fragmented trace. Traces join fine most of the time, then split, but only through one code path, or only under load. The heisenbug flavor: it's the async/queue hop that isn't always taken. Corner it by stopping the hunt for a bad trace and instead proving propagation on the suspect path deterministically, force the code down that branch in a controlled request and watch whether traceparent crosses. Once you can reproduce the split on demand, the missing context injection is right there at the boundary.

The weeks old cardinality bleed. No alert fired the day it shipped; the metrics backend just got slower and the bill crept. By the time anyone looks, the offending label is buried among hundreds. Corner it with top series by cardinality analysis to name the label, then bisect the deploy history to the change that introduced it. The fix is always the same shape: bound the label (route templates, never raw paths) or move the per request value down to traces/logs where it's cheap, see L08.

The clock skew phantom. A downstream span looks slow, or shows negative duration, or starts "before" its parent, and no amount of application debugging explains it, because the code is fine and the clocks are lying. Corner it by checking the physical geometry first: a child starting before its parent is impossible and immediately indicts time sync, not latency. Confirm via the host/resource attributes of the spans involved and the hosts' clock discipline. The bug is in NTP, not your service.

The context leak in a shared runtime. In a thread pool or async executor, a span attaches to a context that leaked from a different request, so tenant A's logs surface tenant B's trace id, or unrelated requests braid into one impossible trace. Brutally prod only and load dependent. Corner it by looking for the impossible join: one trace that contains spans whose attributes belong to two different requests is the fingerprint. The root cause is almost always an async boundary where the instrumentation didn't correctly scope or restore context.

The sampled away incident. The worst one, because there's nothing to open, the smoking gun trace was discarded before you knew you'd want it. You can't corner a bug whose evidence doesn't exist; you can only prevent it. The fix is retroactive proofing: tail sampling that always keeps errors and slow outliers, configured before the next incident (see the setup section of tools.md). When it's already happened, your only move is to raise sampling temporarily and wait for a recurrence, an admission that the evidence for this one is gone.

False trails.

These symptoms reliably point people at the wrong cause. Learn them so you don't chase them:
A wide parent span is not a slow parent. Its width is mostly waiting on its children. Chase self time, not total time, or you'll "optimize" a span that does nothing but await.
A gap in the waterfall is not necessarily latency. It's just as likely an uninstrumented hop, real work with no span. The blank is missing instrumentation, not a slow operation. Adding a span there often reveals the time was somewhere else entirely.
A downstream service that "starts late" may be clock skew, not slowness. Before you page the owning team, rule out time sync, the span's start offset can be a lie told by two disagreeing clocks.
A missing trace is not an outage. It was probably sampled away. Don't declare "the service stopped serving" from the absence of traces; confirm with metrics, which aren't sampled the same way.
An error rate "spike" can be a metrics artifact. A new label splitting series, a relabeling change, or double instrumentation can make counts jump without any real change in behavior. Confirm the spike against traces/logs before you treat it as real.
Duplicated spans inflate everything. If latency sums or call counts look impossibly high, suspect auto + manual instrumentation both wrapping the same call before you suspect a real regression.

When to stop debugging.

The staff judgment is knowing when root causing is the wrong activity, when the responsible move is to stabilize first and diagnose later.
Mitigate first when the observability pipeline is the thing on fire. If a cardinality bomb is taking down the metrics backend, do not spend the outage identifying precisely which label and why. Drop or aggregate the offending high cardinality data at the Collector, or roll back the deploy that introduced it, to stop the bleeding, then root cause the specific label calmly once the backend is breathing. The pipeline melting is an incident; the why is a follow up.
Roll back on a change shaped failure. If traces started fragmenting, spans started doubling, or cardinality exploded right after a deploy, the fastest path to health is reverting the change, not understanding it live. Observability regressions correlate with deploys so strongly that "roll back and investigate the diff offline" is usually correct.
Preserve evidence while you stabilize, this is what separates a staff mitigation from a panicked one. Before you drop that label at the Collector, capture a sample of the offending series names. Before you roll back, note the trace ids of a few affected requests, snapshot the current Collector config, and grab a handful of raw spans via the debug exporter. You want the outage to end and the investigation to survive. Mitigation that erases the evidence just guarantees a second incident.
Stop when the answer won't change the action. If you've localized enough to mitigate and the remaining root cause detail won't change what you do next, ship the fix and move the deep dive to a blameless write up. Perfect understanding is a luxury; a stable system with preserved evidence is the job.

See also.
Tools, the instrument panel, the instruments this playbook drives
Concepts ladder, the model every failure mode here is a deviation from
L04: context propagation L07: the Collector & exporters L08: sampling & cardinality
Sibling guides./incident response/ index.md./sre reliability engineering/ index.md./distributed systems/ index.md


Part 16. Tools.

OpenTelemetry & the Observability Discipline: Tools.
The staff engineer's instrument panel, the handful of instruments you read a live system through, what each one actually answers, and what to wire up long before the pager goes off.

The tools of this domain are not one product. They are a small set of instruments, a trace waterfall, a metrics query, a log search, the Collector you operate, the SDK that produces it all, plus the seams between them. A junior reaches for whichever tool they know best. A staff engineer reaches for the instrument that answers this question fastest, then pivots to the next along a thread the signals already share. This page is about knowing which dial to read, how to read it like someone who has been burned before, and what you must instrument before you need it.

Everything below assumes the vocabulary from the concepts ladder: spans, traces, attributes, context propagation, the three pillars, the Collector pipeline, sampling, and cardinality.

The toolbox at a glance.

Core tools, deeply.

Metrics & dashboards (RED / USE / SLO burn).

What it is. Cheap, pre aggregated numbers over time, rate, error ratio, latency percentiles, saturation. This is the instrument you alert on because it's small to store and fast to query.

How a staff engineer actually uses it. Not by staring at a wall of graphs. You read metrics in the shape of the framings from Rung 9: RED (Rate, Errors, Duration) for request driven services, USE (Utilization, Saturation, Errors) for resources like pools and queues. And you don't page on raw jitter, you page on SLO burn rate, because a metric wobbling inside its error budget is noise and a metric burning the budget in hours is an incident. The staff move is to open a dashboard already organized around "which SLI is bleeding," so the first graph you see is the one that decides whether you're awake for a reason.

One power move. Read latency as a distribution, not an average. A flat p50 with a p99 climbing means a subset of requests, one tenant, one shard, one cold cache, is being punished while the mean lies to you. The percentile split tells you it's a tail problem before you've opened a single trace.

Its blind spot. Metrics can tell you that and how much, never why. They are aggregates, the individual request that failed is averaged into oblivion. The moment you ask "why," you have already outgrown this instrument and must pivot to traces.

The trace waterfall.

What it is. The tree of spans for one request, rendered as horizontal bars on a timeline: the root at top, its children indented beneath, each bar's width the time that span took.

How a staff engineer actually uses it. The tutorial reads it top to bottom. You read it for self time, not total time. A parent bar is wide because it contains its children, that width is mostly waiting on them, not doing work. You hunt for the bar that is wide and whose width isn't explained by children beneath it: that's where real time is spent. Then you read that span's kind (server vs. client tells you "we were slow" vs. "something we called was slow") and its attributes to learn what it was doing. You're triaging the waterfall, not reading it.

One power move. Open the slow trace and a fast trace of the same endpoint side by side. The bar that's present and fat in one and thin or absent in the other is your culprit, and you found it by difference instead of by reading absolute numbers you have no baseline for.

Its blind spot. A trace shows you the request that reached the tracing backend. It cannot show you the hop nobody instrumented (that's a silent gap, not a fast span), and it cannot show you the trace that sampling threw away. Absence in a waterfall is ambiguous, it means "fast," "uninstrumented," or "sampled out," and the instrument won't tell you which.

Structured log search.

What it is. Query over key value log records, the pillar that carries the exact exception, the malformed input, the decision point that metrics and traces summarize away.

How a staff engineer actually uses it. Never as the first stop and never by free text grepping. You arrive at logs having already narrowed to a suspect span, and you pivot by trace id, jumping from the failing span straight to the exact log lines it emitted, no timestamp guessing. Logs are the microscope you point at a spot the wider instruments already found. Reaching for full text log search first, with no trace to anchor you, is the log grepper's move the whole discipline is trying to retire.

One power move. Facet on a structured field you'd normally read as prose, group the failing logs by tenant id, or, and a "random" incident resolves into "every failure is tenant X on the new build." The field was queryable precisely because someone put it in a field instead of the message string.

Its blind spot. Logs don't scale to "search everything across all services," and a log with no trace id is an island, you can read it but you can't walk back to the request it belonged to. Uncorrelated logs are, in practice, logs you won't find at 3 a.m.

The OpenTelemetry Collector (as an instrument, not just a pipe).

What it is. The standalone process, receivers becomes processors becomes exporters, that all your apps ship to. It is also, and this is underused, a diagnostic instrument for your telemetry itself.

How a staff engineer actually uses it. When signals go missing, you stop debugging the app and interrogate the pipeline. The Collector's own internal metrics tell you what it received, dropped, and exported, a receiver counting zero means the app isn't sending; an exporter with a growing queue or refused batches means the backend is the bottleneck. The debug exporter can be wired in to print received telemetry straight to the Collector's stdout so you can see whether a span even arrived and what attributes it carried. The zpages extension exposes live in process diagnostics you can open in a browser. You treat the Collector as a place you can stand between the app and the backend and watch the data flow.

One power move. During a "where did my telemetry go" mystery, add the debug exporter alongside your real one for a few minutes. If the span prints to Collector stdout, the app and propagation are fine and the problem is downstream (the exporter or the backend). If it doesn't print, the problem is upstream (the app never sent it, or a processor dropped it). One change bisects the entire pipeline into "before the Collector" vs. "after."

Its blind spot. The Collector sees only what reaches it. It cannot tell you about a span the SDK never created, context that was lost inside the application before export, or a trace that head sampling discarded at the source. Upstream of the Collector faults are invisible here.

The SDK & instrumentation config.

What it is. The configured implementation wired in at process startup, samplers, span processors, exporters, and the resource (the identity attributes like service.name, environment, version stamped on everything you emit).

How a staff engineer actually uses it. As the source of truth for fidelity. When traces fragment, you check whether the async/thread pool boundary is bridged. When the wrong traces survive, you check the sampler. When everything collapses into one useless bucket, you check the resource, a service.name that fell back to a default like unknown service means every instance is masquerading as the same thing. You treat instrumentation config as a dial for "how much truth, tagged how," not a set and forget install.

One power move. Get service.name, environment, and version onto the resource correctly and fleet wide before anything else. It's unglamorous, but it's the join key for every correlation above it, without a trustworthy resource, no dashboard, trace, or log can be reliably attributed to what actually emitted it, and every later investigation inherits the ambiguity.

Its blind spot. The SDK config governs your code's telemetry. It says nothing about whether a downstream service honors the context you propagated, whether the Collector drops your data, or whether the backend can afford what you're sending. It's the faucet, not the plumbing or the reservoir.

Exemplars, service maps, and aggregate span analytics (the connective instruments).

Exemplars are the bridge that pins a specific example trace to a metric bucket, so a latency spike becomes a clickable real request instead of a prompt to go hunting. The staff move is to lean on this seam so the metric becomes trace pivot is one hop, not a manual search by timestamp.

Service maps / dependency graphs answer "what calls what" and, more usefully, "what changed", a new edge in the graph after a deploy is often the whole story. Reach for this when the system is unfamiliar or when the failure is "someone started hammering a dependency."

Aggregate span analytics, grouping or comparing an attribute across thousands of traces, answers the question a single waterfall can't: is this the norm or an outlier? One slow trace is an anecdote; the same operation slow across the p99 of a thousand traces is a finding.

Choosing under pressure.
"Checkout is slow / erroring" (an SLO alert fired). Metrics first to confirm scope and trend and whether the budget is actually burning becomes exemplar or trace explorer to find where the time/error lives becomes logs by trace id for the exact cause. This is the canonical alert becomes trace becomes log thread; run it in that order every time.
"My dashboards / traces went blank" (telemetry itself is missing). Do not debug the app first. Go to the Collector, its internal receive/drop/export metrics and the debug exporter tell you in one move whether data is arriving and where it's dying. Only after you've located the break (app, Collector, or backend) do you open the app's SDK config.
"The metrics backend is slow / the bill exploded." This is almost always cardinality, not load. Go straight to top series by cardinality analysis, find the label with unbounded values (a user id, a raw URL, an error string), and treat it as an incident of its own, see L08.
"A whole service disappeared from the map / everything is unknown service." This is a resource problem, not an outage. Check service.name and the resource attributes in the SDK config before you page anyone about a down service.

Setup that pays rent.

The staff truth: the incident is not the time to add instrumentation. The data you wish you had must already be flowing when the pager fires. Configure these before you need them:
A correct, fleet wide resource. Every signal stamped with a trustworthy service.name, environment, and version. This is the join key for all correlation; get it wrong and nothing else is reliably attributable. Standardized OTEL SERVICE NAME and OTEL RESOURCE ATTRIBUTES environment variables let you set this at deploy time without touching code.
Trace, log correlation on by default. Wire the logging bridge so every log record automatically carries the active trace id and span id. This single setting is what makes the span becomes log pivot instant instead of impossible; adding it mid incident is too late for the incident you're in.
Propagation verified across every boundary, especially the async ones. Sync HTTP hops usually "just work"; queues, scheduled jobs, and thread pool handoffs are where traces silently fragment. Prove traceparent survives each hop in a calm moment (see L04), not while a trace is mysteriously splitting in prod.
Tail sampling that always keeps errors and slow outliers. Head sampling decides blind and will throw away the exact trace you need. Configure the gateway Collector to keep every errored or slow trace before the incident, or you'll go to open the smoking gun trace and find it was sampled away.
Cardinality budgets enforced in the pipeline. Don't discover a cardinality bomb via a surprise bill. Bound your metric labels to known finite sets and push per request detail down to traces and logs, as policy, ahead of time.
The Collector's own health instrumented. Scrape the Collector's internal metrics and keep the debug exporter and zpages one config edit away, so when telemetry goes missing you can watch the pipeline immediately instead of building visibility during the outage.
Baselines captured. A dashboard is only useful against a "normal." Know your services' typical RED/USE shape now, so a deviation is obvious later, you can't spot an anomaly you have no baseline for.

See also.
Debugging at staff level, the playbook for when these instruments show something wrong
Concepts ladder, the vocabulary every instrument here reads in
L07: the Collector & exporters L08: sampling & cardinality L09: from telemetry to answers
Sibling guides./sre reliability engineering/ index.md./slos and alerting/ index.md./incident response/ index.md


Part 17. Dictionary.

OpenTelemetry & the Observability Discipline, Dictionary.

Every term used across the ten lessons, defined in plain English and sorted roughly alphabetically.
Agent (deployment pattern): A Collector instance running close to an application, as a sidecar container or a per host daemon, so the app can offload telemetry quickly over localhost rather than crossing a network. Keeps the app's blast radius small and adds local enrichment before data travels further.
API/SDK split: OTel's deliberate separation of the programming surface (the API) from the runtime implementation (the SDK). Library authors depend only on the lightweight API, so their code emits spans without dragging a backend choice into the consumer's process; the application owner wires in the SDK once at startup.
Automatic (zero code) instrumentation: An agent or set of instrumentation libraries that patch known frameworks, HTTP clients, and database drivers to emit spans with little or no developer effort. Gives broad coverage across well known libraries immediately but cannot see the business logic living between those library calls.
Baggage: A propagation mechanism that carries arbitrary application key value pairs, such as tenant ID, feature flag state, or user tier, alongside trace context across network hops. Baggage is readable by every service in a request's path, so it should never carry sensitive data and its size should be kept small to avoid header bloat.
Burn rate: The speed at which a service is consuming its error budget; a burn rate of 1 no means budget depletes at exactly the pace implied by the SLO, while a rate of 10 no means the full monthly budget vanishes in roughly three days. Fast burn and slow burn alerts fire at different thresholds to catch both acute outages and quiet sustained degradation.
Cardinality: The number of distinct time series a metric generates, determined by the unique combinations of its attribute values. Low cardinality (a handful of HTTP methods or status code classes) is fine; unbounded cardinality (one series per user ID or UUID) overwhelms storage and query engines.
Cardinality bomb: A metric label whose value is unbounded or per request, raw URLs, user IDs, request UUIDs, that detonates the series count into the millions and explodes storage cost and query time. The correct fix is to move that high cardinality detail into a span attribute or structured log field, where it belongs.
Cardinality budget: A governed ceiling on the number of unique time series allowed per metric or per team, enforced by Collector processors (dropping or truncating offending labels) rather than discovered as a surprise line item on a vendor bill.
Collector (see OpenTelemetry Collector)
Context: The in process object that holds the currently active span's trace ID and span ID, making it available to child spans without being passed as an explicit argument. When new spans are created, the SDK reads context to set the correct parent automatically.
Context propagation: The act of serializing the active context, trace ID, span ID, and sampling flag, into wire headers (or message metadata) when crossing a process boundary, so the downstream service can continue the same trace rather than start a fresh, disconnected one. Missing a propagation point is the single most common cause of broken traces.
Correlation ID: A stable identifier, request ID, session ID, tenant ID, stamped as a structured field on every log, span attribute, and metric exemplar that touches a given request or customer. Lets an engineer pull everything related to one event across all signals without grep and pray.
Cost model (volume no cardinality no retention): The three levers that determine what an observability practice costs: how many events are emitted (volume), how many unique series are tracked (cardinality), and how long data is kept (retention). Governing all three, not just volume, is what keeps bills predictable.
Cross signal investigation: The practiced workflow of moving from a metric or SLO alert, to a trace showing which operation is slow or failing, to the correlated log records that carry the exact error message, payload, or decision that explains why. Each signal hands off to the next rather than being investigated in isolation.
Decision record: A short written document capturing an observability architecture choice, why a particular sampling strategy, Collector topology, or cardinality limit was chosen, framed in terms of which questions remain answerable and what they cost. Prevents teams from re litigating settled tradeoffs or unknowingly undoing them.
Error budget: The total allowed failure implied by an SLO, the complement of the target reliability over the measurement window. A 99.9% monthly SLO grants roughly 43 minutes of downtime; spending that budget faster than planned is the signal to stop shipping and focus on reliability.
Exporter: The final stage in an SDK pipeline or Collector, responsible for sending serialized telemetry to one or more backends (Jaeger, Prometheus, a vendor's SaaS endpoint). Swapping or fan outing backends without touching application code is done by reconfiguring exporters.
Fast burn / slow burn alert: A two tier alerting pattern for SLO error budgets. Fast burn pages on call immediately when consumption is rapid enough to exhaust the budget in hours; slow burn files a ticket when a quiet sustained leak will exhaust it over days. Together they cover both acute outages and creeping degradation.
Free text log: A log line written as a human readable prose string with variable data interpolated directly into the message. Greppable but not reliably queryable, aggregatable, or joinable by field, the pattern that structured logging replaces.
Gateway (deployment pattern): A central, high capacity Collector tier that receives telemetry from agents across the fleet and performs stateful or expensive operations: tail sampling (which requires seeing the full trace), org wide policy enforcement, and routing to multiple backends. Agents offload quickly; gateways decide and route.
Head sampling: A sampling decision made at the very start of a trace, before any spans have been completed and the outcome is unknown. Cheap and stateless, but blind: it discards errors and slow traces at the same rate as boring successes unless configured to keep 100% of everything (defeating the purpose).
Instrumentation: The act of adding code (spans, metric increments, log statements) or attaching agents that cause a system to emit telemetry. Good instrumentation is deliberate, placed where business meaningful questions will be asked, not just sprayed everywhere.
Log: A timestamped record of a discrete event, an error, a decision, an incoming payload, carrying the specific contextual detail that metrics summarize away and traces merely point at. The signal you read to understand exactly what happened on a given line of execution.
Logs bridge: OTel's mechanism for routing output from an existing logging framework (Logback, Winston, slog) through the OTel pipeline so those log records are enriched with the active trace context and flow alongside the other signals. Avoids rewriting logging calls while gaining trace, log correlation.
Manual instrumentation: Developer written spans, attribute additions, and exception recordings around business logic that the automatic layer cannot introspect. Necessary for anything application specific: pricing decisions, queue depth checks, tenant level operations.
Metric: A cheap, pre aggregated number tracked over time, a count, a rate, a latency percentile, a gauge, that answers "is something wrong and roughly how wrong?" Metrics are the right signal to dashboard and alert on because they are low cost to store and query even at high sample rates.
Monitoring: The practice of watching a predefined set of known failure modes, disk full, CPU over threshold, heartbeat missing, and firing an alert when one crosses its limit. Monitoring catches anticipated failures; it cannot help you investigate a failure mode you had not yet imagined.
Observability: The property of a system that lets an engineer ask new, previously unanticipated questions about its internal state purely from the data it already emits, without deploying new code to investigate. Higher observability means shorter time to understanding for novel failures.
OpenTelemetry (OTel): The CNCF project that defines an open, vendor neutral data model, API, SDK, wire protocol, and Collector for producing and shipping telemetry. By separating how telemetry is generated from where it goes, OTel lets teams instrument once and switch or fan out backends freely.
OTel API: The thin, stable programming surface that application and library code depends on to create spans, record metrics, and emit log records. The API has no opinion about backends; it is a no op until an SDK implementation is registered.
OTel SDK: The concrete, configured implementation of the OTel API, wiring together samplers, span processors, exporters, and resource detection, registered once at process startup. The SDK is where backend choices, sampling rates, and batching behavior are decided.
OTLP (OpenTelemetry Protocol): The canonical wire protocol for transmitting OTel telemetry between SDKs, Collectors, and backends, available over gRPC and HTTP/JSON. Speaking OTLP to a Collector is the recommended pattern because it keeps all routing logic out of the application.
parent span id: The field on a span that identifies which span called it, establishing the parent child relationship that makes a trace a tree. A root span has no parent span id; every other span inherits the context of the span that created it.
Processor: The middle stage in a Collector or SDK pipeline that transforms the telemetry stream in flight, batching records for efficiency, filtering out noisy or sensitive data, enriching spans with resource attributes, or making tail sampling decisions. Processors are where operational policy lives without touching application code.
Receiver: The ingestion stage of an OTel Collector that listens for incoming telemetry over one or more protocols, natively OTLP, but also Jaeger, Zipkin, Prometheus scrape, and others. Multiple receivers can run simultaneously so the Collector accepts telemetry from heterogeneous sources.
RED method: A framework for measuring the health of request driven services using three signals: Rate (how many requests per second), Errors (what fraction fail), and Duration (how long they take). RED gives a concise SLI surface for any service that handles discrete requests.
Resource: The bundle of attributes describing the entity that produced the telemetry, service name, version, deployment environment, host, container ID, attached once to all signals from that process. Resources are what make fleet wide queries possible: "show me all errors from service X in production."
Sampling: The practice of recording and storing only a representative subset of traces to control volume and cost. The art is in choosing which traces to keep: random sampling is simple; intelligent sampling retains errors, outliers, and slow traces at higher rates.
Sampling flag: The single bit inside the traceparent header (the flags field) that signals whether this trace has been selected for recording. All services in the call chain respect this flag so the keep or drop decision made at the head is applied consistently across every span of the trace.
Semantic conventions: OTel's standardized vocabulary of attribute names, span naming patterns, and metric names for common operations, HTTP requests, database calls, messaging systems, RPC. Adhering to conventions makes telemetry portable: the same dashboards, alerts, and queries work across any conforming service or language.
Semantic convention contract: A fleet wide agreement, usually enforced via linting or Collector processors, that every team's instrumentation follows the same attribute names and naming rules. Without it, one team's http.url and another's request.url cannot be queried together.
Service.name: The standard OTel resource attribute that identifies the service emitting telemetry. It is the primary key for filtering and correlating signals across a distributed system; missing or duplicated service names are among the most common instrumentation mistakes.
Signal: OTel's term for a category of telemetry data. The three defined signals are logs, metrics, and traces, each with its own data model and pipeline, but all sharing the resource and context layers so they can be correlated.
SLI (Service Level Indicator): A carefully chosen metric that directly reflects the user experience, typically expressed as the ratio of good events to total valid events (e.g., successful HTTP responses over all non health check requests). SLIs are the inputs to SLOs and should measure what users actually feel.
SLO (Service Level Objective): The agreed target value for an SLI over a rolling time window, for example, 99.9% of requests complete successfully over any 30 day period. SLOs replace raw uptime percentages with a quantified, budgetable reliability commitment.
Span: The atomic unit of a trace: one named, timed operation with a start time, end time, status, kind, and a set of key value attributes. Spans nest into a tree via parent child relationships to form a complete trace.
Span attributes: Key value pairs attached to a span that describe the work it performed, the HTTP route, the database query, the response status code, the user tier. Attributes are what make a trace searchable and filterable; sparse attributes mean traces can only tell you a span was slow, not why.
Span kind: An enum on a span indicating its role in the interaction: SERVER (received an inbound call), CLIENT (made an outbound call), PRODUCER / CONSUMER (sent or received a message asynchronously), or INTERNAL (in process work with no external boundary). Kind affects how UIs render traces and how sampling decisions can be targeted.
Span status: The outcome marker on a span: UNSET (default, not explicitly marked), OK (explicitly succeeded), or ERROR (something went wrong). Setting ERROR with an attached exception event is the correct way to make a failure findable via trace search.
Structured logging: Emitting log records as machine parseable key value pairs or JSON objects, with variable data in named fields rather than interpolated into a prose message string. Structured logs are filterable, aggregatable, and joinable in a way that free text logs are not.
Tail sampling: A sampling strategy that buffers all spans for a trace until the trace is complete, then decides whether to keep or drop it based on the actual outcome, retaining errors and slow traces, sampling healthy fast ones. Requires a stateful Collector (typically a gateway) that sees the whole trace before deciding.
Telemetry: The collective term for all data a running system emits about its own behavior: logs describing discrete events, metrics tracking aggregated numbers over time, and traces recording the path of individual requests. OTel provides a unified model for generating, transporting, and correlating all three.
Three pillars: The widely used framing that logs, metrics, and traces are the three distinct shapes of observability data, each answering a different class of question. Under OTel they share a resource model and context layer so they can be correlated rather than siloed.
Time series: A single named stream of metric values sampled at regular intervals, identified by one unique combination of metric name and attribute values. Every distinct combination of labels creates a separate time series; this is why cardinality is the primary cost driver for metrics storage.
Trace: The complete record of a single request's journey through a distributed system, represented as a tree of spans all sharing the same trace id. A trace answers "where did the time go and which service or operation was responsible?"
trace id: The globally unique identifier shared by every span that belongs to the same request trace. It is generated at the root span, propagated via traceparent across every hop, and is the join key that assembles all spans into a tree, and that correlates logs back to the trace that produced them.
Trace waterfall: The canonical UI visualization of a trace as nested horizontal time bars, where horizontal position is wall clock time and nesting represents parent child span relationships. A bar that starts late and is wide reveals where the latency actually lives, as opposed to where the caller is waiting.
Trace, log correlation: The practice of stamping the active trace id and span id onto every log record emitted during that span's execution. Enables the pivoting workflow: find a slow or erroring span in a trace, click through to the exact log lines that fired during it, without scanning all logs for the time range.
traceparent: The primary W3C Trace Context HTTP header, carrying four fields: the spec version, the trace id, the parent span id of the sending span, and the sampling flags. Any HTTP library or messaging system that reads and writes this header can participate in distributed tracing.
tracestate: A companion W3C Trace Context header that travels alongside traceparent and carries vendor specific or additional tracing state as a list of key value pairs. Vendors use it for things like sampling metadata or routing hints without polluting the standard traceparent fields.
USE method: A framework for measuring resource health using three signals: Utilization (how busy the resource is as a fraction of capacity), Saturation (how much demand is queued waiting), and Errors (how often the resource fails). USE complements RED: RED for services, USE for the infrastructure they run on.
Vendor neutrality: The property OTel provides of letting teams instrument their code once against the open standard API, then route that telemetry to any compliant backend, or switch backends, without modifying application instrumentation. The Collector's exporter stage is where backend choice is expressed.
W3C Trace Context: The IETF standardized HTTP header specification that defines how trace context is serialized onto a network request, using the traceparent and tracestate headers. Adoption by every major HTTP framework and cloud platform means traces can cross organizational and vendor boundaries without breaking.
