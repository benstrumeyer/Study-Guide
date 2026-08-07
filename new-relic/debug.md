# New Relic: Debugging at Staff Level

> The staff-level playbook for debugging *with* New Relic — the characteristic ways an observability-instrumented system fails, the first-fifteen-minutes triage order and why that order, how to bisect a distributed fault, the classic nightmare bugs, the false trails that reliably fool people, and when to stop root-causing and stabilize.

Debugging with an observability platform is a different skill from debugging with a debugger. You are not stepping through code; you are reasoning backward from telemetry to cause, across services, under time pressure, with incomplete and sometimes *misleading* data. This page is about doing that well: knowing how the telemetry itself lies, in what order to look, how to cut a distributed search space in half, and — the hardest staff judgment — when to stop investigating and just make the bleeding stop.

A meta-point that governs everything below: **in this domain, some of your hardest bugs are bugs in the observability, not in the system.** A missing span, a dropped trace, an attribute you never captured, a clock skew across hosts — these masquerade as application faults and send whole teams down the wrong tunnel. Staff-level debugging here means holding two hypotheses at once: "the system is broken" and "my view of the system is broken."

---

## How this layer fails

The characteristic failure modes of an observability-instrumented system are not the same as the failure modes of the application itself — they are the ways the *telemetry* distorts, drops, or misrepresents what happened.

- **The dropped-trace blind spot.** Default head-based sampling decides whether to keep a trace at the request's *start*, before anyone knows it will be slow or error. So the exact traces you most want to inspect are disproportionately the ones that were never kept. The system fails, and your best diagnostic instrument has no record of it.

- **The broken-trace stitch.** A service forgets to propagate `traceparent`, or a message broker sits between two services and severs the context, and the trace splits into two disconnected fragments. The waterfall looks *complete* — it just quietly ends at the boundary — so you conclude the downstream work was fast when in truth it was never linked.

- **The missing-attribute wall.** You need to know whether the failure is tenant-specific, region-specific, or flag-specific — and the attribute that would answer it was never captured. The query is trivial; the data does not exist. You cannot retroactively add a dimension to events already written.

- **The wrong-event-type void.** You query `FROM Transaction` for data an OTLP pipeline wrote to `Span`, or `FROM Metric` for something stored as an event, and get an empty result that *looks* like "no problem here" rather than "you asked the wrong table."

- **Aggregate anesthesia.** A p95 or an average smooths a bimodal reality into a comfortable middle. One tenant on fire, ninety-nine healthy, and the mean looks merely warm. The dashboard is green while a customer is down.

- **Cardinality-and-cost self-inflicted wounds.** A high-cardinality attribute promoted to a metric dimension explodes the number of time series, slows queries, and can trip account cardinality limits — so the instrument degrades exactly when load is highest.

- **Clock-skew distortion.** Spans and logs are timestamped by the hosts that emit them. When those clocks disagree, the waterfall shows a child starting before its parent, or negative durations, or a log that appears to precede the event it describes.

- **Ingest lag masquerading as recovery.** Telemetry arrives with latency. During a fast-moving incident, "the graph went quiet" can mean "it recovered" or "ingest is delayed" or "the service died and stopped emitting" — three very different worlds that look identical for a few minutes.

---

## The triage sequence

The first fifteen minutes are about *narrowing*, not solving. The order below is chosen so that each step either localizes the problem or hands you a specific artifact (a marker, a facet, a `trace.id`) to carry into the next.

1. **Confirm the symptom is real and read its shape (first ~2 min).** Open the affected entity's APM summary. Which golden signal moved — latency, throughput, or errors — and *when* did it start? The shape is a branch point: latency-only points downstream; throughput-collapse points *upstream* of this service; errors-only points at a change (deploy/config/dependency). Getting this wrong sends you the wrong direction for the whole incident, so spend the two minutes.

2. **Check for a deployment marker at the inflection point (next ~1 min).** Before anything clever, ask "did something change here?" If a marker sits at the exact moment the line stepped, you have very likely found the cause in sixty seconds — go to the diff, not the trace. Most incidents are changes, and this is the cheapest possible test for "was it a change."

3. **Establish blast radius by faceting (next ~3 min).** Take the moved signal and `FACET` it — by `host`, `endpoint`, `tenant`, `region`. One host? Suspect that box or pod. One endpoint? Suspect that code path or its dependency. One tenant/region? Suspect data shape or a regional dependency. Everything uniformly? Suspect a shared dependency or platform-wide change. This single step usually cuts the search space by an order of magnitude and tells you whether you are chasing a *local* or a *global* fault.

4. **Follow the narrowed signal into a trace (next ~5 min).** Now, not before, open distributed tracing for the affected slice. Find the widest-latest span (where time lives) or the erroring span (where failure lives), and read the *gaps* as carefully as the bars. Pivot from the guilty span to the entity that owns it.

5. **Land on logs-in-context for the "why" (remaining time).** Carry the `trace.id` from the guilty span into `FROM Log ... WHERE trace.id = '...'`. This is where a distributed abstraction becomes a concrete "connection pool exhausted" or "downstream returned 503." You arrive here already knowing *where* to read, so logs are a scalpel, not a firehose.

The logic of the order: cheapest and most-orienting first (shape, then "did it change"), then narrow the population (facet), *then* pay the cost of descending into individual requests (trace), and only finally read the verbose detail (logs). Reverse this order — start in logs — and you burn your fifteen minutes drowning.

---

## Localizing the fault

Distributed debugging is a search problem: the fault is somewhere in a graph of services, hosts, time, and request attributes, and your job is to halve that space repeatedly. New Relic gives you several axes to bisect along.

- **Bisect by service, along the trace.** The trace waterfall *is* a bisection tree. Is the latency in this span's own work, or in the gap waiting on its child? Walk down the tree toward the child that owns the time; each hop halves the number of services still in play until you reach a leaf that is genuinely slow rather than merely waiting.

- **Bisect by dimension, with FACET.** When you do not yet know *which* population is affected, faceting is binary search over attributes. Facet by host to separate "one bad box" from "all boxes." Facet by endpoint to separate "one code path" from "the whole service." Facet by tenant/region to separate "bad data/regional dependency" from "universal." Each facet either isolates the culprit or eliminates a whole axis.

- **Bisect by time, against change events.** Pin the exact inflection timestamp from a `TIMESERIES` query, then line it up against deployment markers, config changes, feature-flag flips, and infrastructure events. "It started at 14:07" plus "the flag flipped at 14:06" is often the entire investigation. Time is frequently the fastest axis because changes are discrete and timestamped.

- **Bisect the stack vertically.** Symptom in the browser but backend clean? The fault is above your service — RUM, network, third-party script. Backend metrics clean but the host is thrashing? The fault is below — infrastructure. Walk RUM → APM → infrastructure and stop at the layer where the numbers first go abnormal; the layers above are victims, the layer below is (probably) the cause.

- **Bisect "is it the system or is it my telemetry."** When results are contradictory or impossible (a child before its parent, a service that "went fast" right at a broker boundary, a green dashboard over a real outage), spend one deliberate cycle asking whether the *instrument* is the fault: broken trace stitch, clock skew, dropped sample, wrong event type, ingest lag. Ruling the telemetry in or out early prevents the classic multi-hour chase of an application bug that does not exist.

---

## The hard bugs

These are the recurring nightmares. Each fools people the same way; here is how a staff engineer corners each.

**1. The intermittent tail (a heisenbug in the p99).** Everything is fine except a thin, unpredictable slice of slow requests, and every trace you open happens to be fast — because head-based sampling kept the boring ones. *Cornering it:* stop hunting individual traces and query the population — `FROM Span/Transaction SELECT ... WHERE duration > <threshold> FACET name, host, tenant` — to characterize the *tail* statistically, finding the shared attribute of the slow requests even when you cannot catch one live. If the interesting traces are being sampled away, this is the case for tail-based Infinite Tracing: keep the slow-and-erroring, drop the routine.

**2. The prod-only ghost.** Reproduces in production, never in staging. Almost always an environmental difference telemetry can name: data shape (a tenant with a million-row table), scale (connection-pool exhaustion only at real concurrency), a config/secret that differs, or a dependency that behaves differently under load. *Cornering it:* facet the production symptom by every environmental attribute you have (tenant, region, host, version) until the differentiator falls out, then reproduce *that specific condition* rather than generic load.

**3. The severed trace.** A request genuinely crosses five services but the trace shows three, because context propagation broke at a boundary (often an async hop or a broker). You conclude the missing two are fast; they are actually invisible. *Cornering it:* treat a trace that "ends" suspiciously early as a propagation bug until proven otherwise — verify `traceparent` is forwarded across each boundary, and query the downstream service's `Span` data directly by time to see the work the trace failed to link. Fix the propagation before you trust any latency conclusion.

**4. The clock-skew phantom.** A child span appears to start before its parent, or a span shows negative or absurd duration, or logs sequence impossibly. People chase a causality bug that does not exist. *Cornering it:* recognize the signature (impossible ordering, negative durations) as *host clock disagreement*, not application logic. Reason about durations *within a single host* where the clock is consistent, and treat cross-host ordering near the skew margin as unreliable. Then go fix NTP.

**5. The cardinality/cost cliff.** Queries slow down, metrics look truncated, ingest spikes — because someone promoted a high-cardinality attribute (user ID, request UUID) to a metric dimension and multiplied the time-series count past the account's budget. It looks like a platform problem; it is a self-inflicted data-model problem. *Cornering it:* identify the offending dimension (which attribute suddenly has millions of unique values), then prune it with drop/attribute rules before ingest and move that identifier to events/logs where high cardinality is cheap. See [concepts L10](./lessons/L10-sampling-cardinality-cost-and-architecture.md).

---

## False trails

Certain symptoms in this domain reliably point people at the wrong cause. Recognizing the pattern saves hours.

- **"The graph went flat, so it recovered."** A flat line can equally mean the service *died and stopped emitting*, or that *ingest is lagging*. Absence of data is not health. Confirm recovery with a positive signal (successful requests appearing), not with the absence of a bad one.

- **"No error logs, so there's no error."** Logs only contain what code chose to write. A silent failure, an unhandled path, or a crash before the log statement produces no error line. Absence of an error log is not evidence of correctness — corroborate with error *rate* and traces.

- **"Average latency is fine, so latency is fine."** The mean is anesthesia over a bimodal reality. Always check a high percentile and *facet*; a healthy average routinely hides one endpoint or tenant in agony.

- **"The trace shows the downstream call was fast."** Only if the trace was actually stitched across that boundary. A severed trace shows fast because it shows *nothing*. Verify propagation before trusting a "fast" downstream.

- **"The APM entity is red, so the bug is in that service."** Golden signals are symptoms, not locations. A service can be red purely because a *dependency* is slow or a *caller* is hammering it. Red means "pain observed here," never "cause lives here" — the trace decides ownership.

- **"Throughput dropped, so the service is broken."** A throughput collapse usually means requests are not *arriving* — the fault is upstream (load balancer, DNS, a caller that stopped), and every minute spent inside the quiet service is wasted. Read a throughput drop as "look upstream."

- **"It started right when we deployed, so the deploy is the bug."** Usually true, occasionally a trap: the deploy can *coincide* with an independent event (a dependency's own change, a traffic surge, a scheduled job), or merely *expose* a latent bug that a config or data change actually triggered. The marker is a very strong prior, not a proof — confirm the mechanism.

---

## When to stop debugging

Root cause is a means, not the goal. The goal is a healthy system and unharmed users, and there is a moment in most serious incidents where continuing to investigate *costs* more reliability than it buys. Staff-level judgment is knowing that moment.

**Mitigate first when the bleeding is ongoing and reversible.** If users are being harmed *right now* and you have a plausible reversible lever — roll back the suspect deploy, flip the feature flag off, shed load, fail over, scale out — pull it before you fully understand the cause. A rollback that restores service in three minutes beats a root cause found in ninety while customers suffer for all ninety. The deploy marker lining up with the inflection is more than enough justification to roll back *now* and understand *later*; you do not need certainty to reverse a change, you only need a strong prior and reversibility.

**But preserve the evidence while you stabilize** — this is the staff move that juniors miss. Mitigation destroys the crime scene: roll back and the guilty version stops emitting, restart and the leaked memory is gone, fail over and the bad host goes quiet. Before you pull the lever, spend thirty seconds capturing what you will need to root-cause afterward: note the exact incident time window, save (or screenshot) the key NRQL queries and the guilty trace, record the bad version/config, and copy a representative `trace.id` and its logs. Because everything lives in NRDB with your retention window, well-captured telemetry lets you do the full post-incident investigation *later, calmly*, without having kept the outage running to study it. Mitigate the user impact; keep the data.

**Escalate rather than persist when you are past your depth or your time budget.** If fifteen minutes of the triage sequence has not localized the fault and impact is significant, the correct move is not a sixteenth minute of the same — it is widening the incident: pull in the service owner, the on-call for the suspect dependency, or a second set of eyes, while continuing to mitigate user impact in parallel. Ego-debugging a live outage solo is a failure mode, not heroism.

**Stop root-causing entirely, for now, when the marginal telemetry has run out.** If you have exhausted what the captured data can tell you — the attribute you need was never recorded, the interesting traces were sampled away, the window predates retention — then further staring will not conjure data that does not exist. Stabilize, ship the *instrumentation* you now know you were missing (the custom attribute, the propagation fix, the tail-based sampling), and be ready to catch it fully the next time. Sometimes the honest deliverable of an incident is not the root cause but the observability change that guarantees you *will* find it on the recurrence.

---

## See also

- [Tools](./tools.md) — the instrument panel these plays are run on
- [Concepts ladder](./concepts.md) — the underlying model of NRDB, MELT, tracing, and sampling
- [Debugging](../debugging/_index.md) — general systematic-debugging discipline, of which this is the observability-specific application
- [Incident response](../incident-response/_index.md) — the broader incident-command and comms frame around mitigate-first
- [SRE and reliability engineering](../sre-reliability-engineering/_index.md) — error budgets, on-call, and blameless post-incident review
