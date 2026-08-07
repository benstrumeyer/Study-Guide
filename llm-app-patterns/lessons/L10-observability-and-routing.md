# The LLM Control Plane: Observability & Routing
> Trace every call end-to-end, then route each request by capability, cost, latency, and live availability - tiering, fallback, and budget as one policy.

**Tier:** 10/10 - Master | **Lesson handle:** `llm-control-plane`

## Intuition

By the time you have shipped streaming, tool loops, an agent loop, retries, guardrails, and cost budgets, you do not have "an LLM call" anymore. You have a dozen call sites scattered across your codebase, each one wrapping a model request in its own timeout, its own retry logic, its own idea of which model to use. That works fine until it doesn't - until a provider has a bad night, until finance asks "what did we spend on the summarization feature last month," until a customer reports "it was slow yesterday" and you have no way to confirm or deny it, until you want to launch a new cheaper model for 5% of traffic without touching six files.

The fix is the same fix distributed systems always reach for once they outgrow ad-hoc wiring: pull the cross-cutting concerns out of the call sites and into a shared layer that every call passes through. In networking this layer is called a control plane - the part of the system that decides *how* traffic moves, as distinct from the data plane that actually moves it. For LLM calls the same split applies. The data plane is "send tokens, get tokens back." The control plane is everything that decides which model handles this request, watches how it performed, and remembers that performance the next time a routing decision has to be made.

This lesson is not new mechanics. Every technique here - traces, retries, fallback, tiering, budgets - was built in earlier lessons. What's new is the shape: one policy object that a request flows through, one place where "trace this call" and "pick a model for this call" are the same decision, made together, because they depend on each other. You cannot route well without data from tracing, and tracing without routing is just a log nobody acts on.

## What's actually happening

Take everything you already have as separate pieces and notice they share a request lifecycle:

- **Tracing** (new here) wraps every call with a span: request in, response out, with model, tokens, latency, cost, and outcome (success / retry / fallback / error) attached. Spans nest - a single user-facing request might fan out into an agent loop with five tool calls, each its own child span, all sharing one trace ID.
- **Fallback and retry** (Lesson 7) are decisions made *using* trace data. A router that has seen the primary model time out three times in the last minute should skip straight to fallback, not retry blind.
- **Cost and latency budgets** (Lesson 9) are policy inputs. The router is handed a budget for this request and picks a model that can plausibly satisfy it, not just "the best model."
- **Model tiering** (Lesson 9) becomes a live decision instead of a static "use gpt-x for everything." The router picks a tier per request based on task complexity, budget, and what's actually healthy right now.

The thing that makes this "Master" tier rather than a repackaging of Lessons 7 and 9 is **closing the loop**: routing decisions feed back into the trace, and trace aggregates feed forward into routing decisions. A model that's degrading gets deprioritized automatically, not by a human noticing a dashboard three hours later. That feedback loop is the actual system you're building - not a router, and not a tracer, but the thing that connects them.

Concretely, a control plane needs four things:

1. **A router**: given a request's requirements (capability needed, cost ceiling, latency ceiling) and a live health table (per-model success rate, p50/p95 latency, current availability), pick a model.
2. **A trace**: every call, whatever the router picked, gets logged with enough structure to reconstruct what happened and why.
3. **A health table**: an aggregate, continuously updated from trace data, of how each model/provider is actually performing *right now* - not average-of-all-time, but recent-window.
4. **A policy**: the rules that turn (requirements, health table) into a routing decision - which is itself just config, versioned and changeable without a redeploy of call sites.

> **Common misconception:** "Observability" means "add logging" and "routing" means "pick the cheapest model." Treated separately, that's what you'd build - and you'd end up with logs nobody queries and a router that can't explain its own decisions. The point of pairing them in one lesson is that the router's decisions are only as good as the trace data feeding them, and the trace is only worth collecting if something acts on it. A log with no consumer is a cost center. A router with no feedback loop is a static config file wearing a fancy name.

### Anatomy of a traced, routed call

```mermaid
sequenceDiagram
    participant App as Application code
    participant CP as Control plane
    participant Health as Health table
    participant M1 as Model A (primary)
    participant M2 as Model B (fallback)
    participant Trace as Trace store

    App->>CP: request(task, budget, requirements)
    CP->>Health: query current health(Model A, Model B)
    Health-->>CP: A: degraded (p95 high), B: healthy
    CP->>CP: apply routing policy -> pick Model B
    CP->>M2: call(prompt, params)
    M2-->>CP: response + usage
    CP->>Trace: write span(model=B, tokens, cost, latency, outcome=success, reason="A degraded")
    CP-->>App: response
    Trace-->>Health: update rolling stats for Model B
```
**One caption: the router consults health before picking a model, and the resulting trace updates that same health table - the loop closes on every call, not on a nightly batch job.**

Notice what did *not* happen: the app never touched Model A or Model B by name. It asked for a capability under a budget. That indirection is the entire point - it's what lets you add a new model, retire an old one, or shift traffic during an incident without touching application code.

### The routing decision itself

Routing is a decision rule, and decision rules are best read as a flowchart, not prose.

```mermaid
flowchart TD
    A[Request arrives: task type, budget, latency ceiling] --> B{Required capability<br/>e.g. vision, long context, tool use}
    B -->|Only some models qualify| C[Filter model pool to capability-eligible models]
    B -->|Any model qualifies| C
    C --> D{Check health table<br/>for eligible models}
    D -->|Preferred model healthy<br/>within latency/cost budget| E[Route to preferred model]
    D -->|Preferred model degraded<br/>or over budget| F{Fallback model<br/>available and healthy?}
    F -->|Yes| G[Route to fallback, log reason]
    F -->|No, all degraded| H[Route to cheapest still-alive option<br/>or fail fast per Lesson 7 policy]
    E --> I[Execute call, write trace span]
    G --> I
    H --> I
    I --> J[Update health table from outcome]
```
**One caption: capability filters the pool first, health and budget pick within it, and every outcome writes back into the same table the next request will read.**

The order matters: filter by capability *before* you optimize for cost, or you'll route a request needing a 200k-token context window to a cheap model that silently truncates it. Capability is a hard constraint; cost and latency are soft ones you optimize within it.

### What a trace actually needs to carry

A trace span for an LLM call is not "log the prompt and response." At minimum it needs enough to answer three questions later: what did this cost, was it healthy, and why did we pick this path.

| Field | Why it's there |
|---|---|
| `trace_id` / `parent_span_id` | Reconstruct a whole request (including nested tool/agent calls) as one tree, not scattered log lines |
| model + provider actually used | Not just "which model we intended" - the one that actually answered, after any fallback |
| routing reason | "primary", "fallback: primary degraded", "fallback: primary timeout" - this is what makes the trace explain the router, not just record an outcome |
| input/output token counts + cost | Feeds cost budget tracking (Lesson 9) and per-feature cost attribution |
| latency (time-to-first-token and total) | Feeds both SLAs (Lesson 2's TTFT concern) and the health table |
| outcome | success / retried / fell back / failed / guardrail-rejected (Lesson 8) |
| request metadata (feature name, user tier, task type) | Lets you answer "what did the summarization feature cost us" without grepping prompts |

Note what's deliberately *not* required by default: full prompt/response text. Storing full content raises privacy, storage-cost, and compliance questions that are a separate decision from "do we trace." Many production systems trace metadata by default and store full content only behind a sampling flag or an explicit debug mode. That's a call you make per-project, not something this lesson prescribes - but you should make it consciously, not by accident because your tracing library happened to log everything.

## The workflow (copy this)

1. **Define the request contract.** Every call site stops naming a model directly. It calls the control plane with: task/capability requirement, cost ceiling, latency ceiling, and a feature/task tag for attribution. This is the indirection everything else depends on.
2. **Instrument a span around every call**, including nested ones inside tool loops and agent loops. Give every top-level request a `trace_id` and propagate it through nested calls as `parent_span_id`. Reuse your existing structured logging or APM setup if you have one - a control plane is a pattern applied to your tracing infra, not a new infra choice.
3. **Build the health table as a rolling aggregate**, not a lifetime average. Track a short window (e.g., last N minutes or last N calls) per model/provider: success rate, p50/p95 latency, and error types. A model that's had 3 timeouts in the last 2 minutes should look different from one with a lifetime 99.9% success rate that includes six months of history.
4. **Write the routing policy as data, not code.** A table of (capability -> eligible models, ordered by preference) plus health thresholds that knock a model out of rotation. Versioned and changeable without redeploying call sites - that's the whole reason to centralize this.
5. **Route: filter by capability, then by health/budget, then execute.** Reuse Lesson 7's retry/fallback/timeout machinery *inside* this step - the control plane is the thing deciding which model fallback lands on, not a replacement for the fallback logic itself.
6. **Write the trace span with the routing reason included**, and update the health table from the outcome before the request returns (or asynchronously, but promptly - a health table that lags by an hour can't help the next request in a fast-moving incident).
7. **Expose aggregates**, not just raw spans: cost per feature per day, latency percentiles per model, fallback rate per model. This is what makes the trace actionable rather than a pile of JSON nobody reads.
8. **Alert on the health table, not on individual failures.** One timeout is noise Lesson 7 already absorbs. A sustained health degradation crossing your policy's threshold is a signal worth paging a human about.

## Produce the artifact

Design (don't necessarily fully implement) a control plane for a system with three call sites: a chat feature, a background summarization job, and an agent loop with tool calls. Produce:

1. **The request contract** - the exact fields a call site passes in (capability, budget, latency ceiling, feature tag). Write it as a type/interface, not prose.
2. **A routing policy table** for at least 3 models across at least 2 capability tiers (e.g., "fast/cheap" and "complex/expensive"), including the health thresholds that knock a model out of rotation (e.g., "success rate below X% over the last N calls" or "p95 latency above Y ms").
3. **The trace span schema** - the fields from the table above, adapted to your system, as a concrete JSON shape.
4. **One worked trace**: pick a realistic incident (e.g., the "complex" tier model starts timing out under load) and write out, span by span, what the trace looks like for one request caught mid-incident - showing the routing reason field actually explaining the fallback.
5. **One aggregate view** you'd want on a dashboard - name the metric, the dimension it's sliced by (model, feature, time window), and what decision it should trigger (e.g., "fallback rate for Model A > 10% over 15 min -> page on-call, policy auto-deprioritizes Model A").

Keep it to what's asked - a request contract, a policy table, a trace schema, one worked example, one dashboard view. Resist the urge to design a full observability platform; the artifact should fit on two pages.

## Pitfalls

- **Building the tracer and the router as unrelated projects.** If the health table isn't fed by the trace, or the trace doesn't record the routing reason, you have two separate tools wearing a "control plane" label, not a control plane. The feedback loop is the feature.
- **Lifetime averages instead of rolling windows.** A model with six months of 99.9% uptime that just started failing every third call still looks "healthy" on a lifetime average. Health tables need a short, recent window to be useful for routing.
- **Routing on cost alone, ignoring capability.** Cheapest model wins is a policy bug if that model can't actually do the task (context window, tool-calling support, output format). Capability filtering has to happen first and be a hard gate.
- **No routing reason in the trace.** A trace that shows "used Model B" without "because Model A was degraded" turns every post-incident review into archaeology. Log the *why*, not just the *what*.
- **Full prompt/response logging by default.** Storing every prompt and completion by default silently creates a privacy and compliance liability alongside a storage-cost one. Decide what content-level logging you actually need, deliberately, and gate it - don't inherit it from a library's default.
- **Treating the control plane as a single point of failure.** If the router itself can't be reached, calls should degrade to a sane default (a fixed model, no fancy routing) rather than fail the whole request. The thing meant to improve availability shouldn't become the new availability bottleneck.
- **Alerting on every individual failure instead of aggregate health.** You already built retry/fallback (Lesson 7) to absorb individual flakiness. Paging a human for every single timeout defeats the point of having absorbed it - alert on sustained degradation crossing a policy threshold instead.
- **Policy buried in code instead of expressed as data.** If "route summarization tasks to the cheap tier" is an if-statement three files deep, nobody will find it during an incident, and changing it means a deploy. Keep the policy in a config table you can inspect and change independently of call-site code.

## Terms used

- **Control plane / data plane** - the split, borrowed from networking, between the layer that decides how requests are handled (control plane: routing, policy, health) and the layer that actually executes them (data plane: the model call itself).
- **Trace / span** - a trace is the full record of one logical request, possibly spanning many calls; a span is one unit of work within it (one model call, one tool execution), each with a start, end, and outcome.
- **Trace ID / parent span ID** - identifiers that let you reconstruct the tree of nested calls (e.g., an agent loop's tool calls) as belonging to one originating request.
- **Health table** - a continuously updated, rolling-window aggregate of per-model/provider success rate, latency percentiles, and error rates, used to make live routing decisions.
- **Model tiering** - grouping models into cost/capability bands (e.g., "fast/cheap" vs "complex/expensive") so routing can pick a tier appropriate to the task rather than always using the most capable model (Lesson 9).
- **Routing policy** - the rule set (ideally externalized as data/config) that maps a request's requirements plus current health data to a model choice.
- **p50 / p95 latency** - the median and 95th-percentile latency; p95 in particular exposes tail slowness that an average hides.
- **Capability gate** - a hard filter applied before cost/latency optimization, ensuring only models that can actually perform the task (context length, modality, tool support) are eligible.
- **Fallback rate** - the fraction of requests that did not get their preferred/primary model and were routed to a fallback, tracked per model as a health signal.

## Going deeper

- Distributed tracing concepts (spans, trace context propagation) predate LLM apps by a couple decades - the OpenTelemetry project's documentation on traces and spans is a solid general reference if you want the pattern outside the LLM context.
- Service mesh control planes (the same control-plane/data-plane split applied to network traffic between microservices) are a useful mental model to borrow from, even though the failure modes and policy inputs differ for LLM calls.
- Revisit Lesson 7 (Fallbacks, Retries & Timeouts) and Lesson 9 (Cost & Latency Budgets) - this lesson assumes both and composes them; if either felt shaky, that's the gap to close before building a control plane.
- Cross-link: [L07 Fallbacks, Retries & Timeouts](./L07-fallbacks-retries-timeouts.md) and [L09 Cost & Latency Budgets](./L09-cost-and-latency-budgets.md) for the mechanics this lesson orchestrates; [AI Safety & Guardrails](../../ai-safety-and-guardrails/_index.md) for the validation gate that should sit alongside routing, not instead of it.

## Check yourself

1. Why does capability filtering have to happen *before* cost/latency optimization in the routing flowchart, rather than after?
2. What's the difference between a health table built from a lifetime average versus a rolling window, and why does it matter for routing decisions made during an active incident?
3. A trace span shows `model: gpt-mini, outcome: success`. What critical piece of information is missing that would tell you whether this was intended or a fallback - and why does that field matter for someone debugging a cost spike later?
4. Why is "log full prompts and responses by default" called out as a pitfall rather than just a storage-cost tradeoff?
5. Give one concrete reason a control plane needs its own failure-degradation path (what happens if the router itself is unreachable), separate from the retry/fallback logic used for individual model calls.

<details><summary>Answers</summary>

1. Capability is a hard constraint (a model that can't handle the required context length, modality, or tool format will silently fail or truncate), while cost and latency are soft preferences you optimize within the set of models that can actually do the job. Optimizing cost first could route a request to a cheap model that's simply incapable of the task.
2. A lifetime average smooths a recent burst of failures into invisibility if it's diluted across months of good history; a model failing every third call right now still reads as "99% healthy" on a lifetime number. A rolling window (last N minutes/calls) reflects current reality, which is what a routing decision made mid-incident actually needs.
3. The routing reason (why this model was chosen - primary vs. fallback, and what triggered the fallback if any) is missing. Without it, someone investigating a cost spike or a quality complaint can't tell whether "gpt-mini" was the intended cheap-tier choice or an unplanned fallback from a degraded primary model - which are very different problems to fix.
4. Because full-content logging silently creates a privacy/compliance liability (user data, potentially sensitive content, retained indefinitely) in addition to the more obvious storage-cost problem - and because most tracing libraries default to logging everything, it's easy to inherit this liability without ever deciding to take it on.
5. If the control plane (router/policy lookup) itself is down, calls should degrade to a fixed, sane default model rather than failing every request outright - the layer built to improve resilience shouldn't itself become a new single point of failure that's *worse* than not having a router at all.

</details>

## TL;DR

- The control plane is the layer that decides *which model handles a request*; the data plane is the actual call. Separating them is what lets you change routing without touching call sites.
- Tracing and routing are one feedback loop, not two features: the trace's outcomes update a rolling health table, and the router reads that same table to make the next decision.
- Route in two stages: filter by capability first (hard gate), then optimize for cost/latency/health within the eligible set (soft preference).
- Health tables need a short rolling window, not a lifetime average, to be useful for live routing during an incident.
- Every trace span should carry the routing reason ("primary" vs. "fallback: X degraded"), not just the outcome - that's what makes a trace explain a decision instead of just recording one.
- Keep routing policy as inspectable, versioned data/config, not buried in call-site code.
- Alert on sustained health degradation crossing a threshold, not on individual failures already absorbed by retry/fallback (Lesson 7).
- Don't log full prompt/response content by default - decide that deliberately, separate from the decision to trace at all.
- The control plane needs its own degrade-gracefully path for when it itself is unreachable.
- This lesson composes Lessons 7 (fallback/retry) and 9 (cost/latency budgets) into one live policy - it doesn't replace either.
