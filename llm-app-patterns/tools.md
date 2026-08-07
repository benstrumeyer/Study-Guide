# LLM Application Patterns: Tools

> The staff engineer's instrument panel for the layer between your users and a model API — what to look at, what each instrument answers, and what to wire up before the incident.

The "tools" of this domain are not a CLI. They are the instruments you attach to a paid, slow, nondeterministic network call so it stops being a black box. A model call in production is unlike an ordinary function (see [concepts](./concepts.md), Rung 1): you cannot step through it in a debugger, you cannot reproduce it exactly, and it costs money every time you invoke it. So the instruments here all exist to answer one family of questions — *what actually went into that call, what came out, what did it cost, and where in the pipeline did it go wrong* — without re-running production to find out.

A junior reaches for these tools during an incident. A staff engineer has already installed them, because the one thing you cannot do to a nondeterministic call is reconstruct it after the fact from memory.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **The end-to-end trace** | "What exactly happened in this one request — every message, model, token, tool call, and timing?" | First, on almost any single-request failure. It is the black box recorder. |
| **Token & cost accounting** | "Where is the money and the latency going, per feature / per user / per model?" | Cost spikes, budget planning (Rung 9), latency regressions. |
| **The schema validator** | "Is this output the shape my code contracted for — and if not, how is it failing?" | Structured extraction (Rung 3), tool-call args (Rung 5), any output that drives code. |
| **The replay / eval harness** | "Does this input still produce the right output, deterministically, off of production traffic?" | Regression hunts, prompt changes, model swaps, separating a real bug from sampling noise. |
| **The LLM gateway / proxy** | "Can I see, cap, route, and fail over every call from one control point?" | Fleet operation (Rung 10), provider failover (Rung 7), enforcing per-request budgets. |
| **The provider usage record** | "How many input/output tokens did *this* call actually bill, and did caching hit?" | Ground-truth costing; reconciling your estimate against the invoice. |
| **Structured request/response logs** | "Given a user complaint hours later, can I retrieve the exact call they hit?" | After-the-fact investigation when there is no live repro. |

---

## Core tools, deeply

### 1. The end-to-end trace — the black box recorder

**What it is.** A single record that follows one user request across every stage: context assembly and retrieval, the fully-rendered message array (system, user, assistant) with the model and *model version*, the parameters (temperature, max tokens), the usage record (input/output tokens, cache hits), latency broken into spans, every tool call and its result, every guardrail outcome, and the final response. OpenTelemetry-based GenAI tracing and LLM-specific observability platforms (Langfuse, Helicone, LangSmith, Phoenix) exist to capture exactly this shape.

**How a staff engineer actually uses it.** Not as a dashboard to admire — as the *first artifact pulled* on any single-request bug, before forming a single hypothesis. The tutorial usage is "look at latency." The real usage is reading the rendered prompt to answer the question that resolves most LLM bugs: *was the input already wrong before the model ever saw it?* Half of what looks like a dumb model is a retrieval stage that returned nothing (Rung 4) or a context assembler that truncated the wrong thing. The trace is where you see the input the model actually got, which is almost never the input you think you sent.

**Power move.** Propagate one trace ID from the client request through retrieval, the model call, the tool loop, and the side effect — and log the exact **model version string** on every call. When "it worked last week" arrives, you diff the model version between a good trace and a bad one in seconds. Silent provider-side model updates are one of the hardest bugs in this domain (see [debug](./debug.md)); the version field on the trace is what turns a week-long mystery into a one-line answer.

**Blind spot.** A trace tells you *what happened*, never *what would have happened*. It cannot tell you whether a different prompt, model, or temperature would have succeeded — because you cannot re-run that exact call and expect the same output. For counterfactuals you need the replay harness, not the trace.

### 2. Token & cost accounting — the meter that never sleeps

**What it is.** Per-call token counts (in and out, with cached vs. fresh input broken out) rolled up into cost and latency dimensions: per feature, per user, per model, per tenant. It is the numeric backbone of Rung 9's budgets and Rung 10's routing policy.

**How a staff engineer actually uses it.** To catch the loops that spend money. A model call inside a loop is a spend inside a loop, and the accounting is how you notice an agent (Rung 6) that quietly went from three steps to thirty, or a retrieval prompt that grew from 2K to 20K tokens after someone "improved" the context. Staff engineers watch the *derivative* — cost per request over time — not the absolute bill, because the absolute bill only screams after the damage.

**Power move.** Attribute cost to a *feature* and a *user*, not just a global total. Global cost tells you that you have a problem; per-feature-per-user cost tells you it is the summarization endpoint, hit by one power user in a tight loop, and you can flag it off in minutes instead of grepping logs all afternoon.

**Blind spot.** Token accounting sees spend, never *value*. It cannot tell you a call was wasted — a perfectly cheap call that returned a wrong answer looks identical to a cheap call that returned a right one. Cost dashboards make you efficient at producing whatever you are producing, correct or not; only evals tell you if it was worth producing.

### 3. The schema validator — the contract enforcer

**What it is.** The deterministic check that sits between the model's output and your code: a JSON Schema, a typed model (Pydantic, Zod, a struct), or a function signature that the output must satisfy before anything downstream touches it. This is the mechanical heart of Rung 3's *validate, then trust*.

**How a staff engineer actually uses it.** As an *instrument*, not just a gate. The tutorial usage is "parse and throw on failure." The staff usage is to **log every validation outcome** — pass, which field failed, the raw output that failed — so the validator becomes a sensor for output quality over time. When a nondeterministic 1-in-200 malformed output shows up, the aggregated validation-failure log is what reveals the pattern: it is always the `date` field, or always on inputs over a certain length, or always when the input contains a certain character. Without that log the failure is a ghost; with it, it is a bug report.

**Power move.** Wire the validator into a *bounded repair loop* and count the repairs. Re-asking the model with the validation error attached fixes most malformed outputs — but the repair *rate* is a leading indicator. A repair rate creeping from 1% to 8% means your prompt, your inputs, or the model drifted, and you know before users do.

**Blind spot.** A validator checks *shape*, never *truth*. Output can be perfectly schema-conformant and completely wrong — the right fields filled with hallucinated values. The validator will pass a confidently fabricated answer as readily as a correct one. Semantic correctness needs grounding (Rung 4) and evals, not a schema.

### 4. The replay / eval harness — the counterfactual machine

**What it is.** An offline rig that takes real inputs — ideally seeded from production traces — and runs them through your current pipeline, so you can compare outputs across prompt versions, model versions, and parameters. It is the only tool here that lets you ask "what if" against nondeterminism.

**How a staff engineer actually uses it.** To separate the two failures that look identical in production: *a real regression* versus *ordinary sampling variance*. Before believing "the new prompt is better," you replay a suite of saved inputs and compare, rather than trusting a demo that happened to go well. And when a bug is intermittent, you replay the exact failing input at temperature 0 (or a fixed seed where the provider offers one) — if it reproduces deterministically, it is your code or prompt; if it does not, you are chasing sampling noise and the fix is a guardrail, not a prompt tweak.

**Power move.** Build the eval set *out of your incident traces*. Every production failure you fix becomes a permanent regression case. Over time your harness stops being a generic benchmark and becomes a memory of every way your specific feature has broken — the single highest-leverage asset for shipping prompt and model changes without fear.

**Blind spot.** A harness only knows the inputs you fed it. It cannot cover the long tail of real traffic, and a change that passes every eval can still break on an input class you never captured. It reduces regression risk; it does not eliminate the surprise of production distribution.

### 5. The LLM gateway / proxy — the single control point

**What it is.** A layer every model call routes through, so that logging, token accounting, timeouts, retries, fallback, caching, and multi-model routing live in *one* place instead of scattered across call sites. It is the physical embodiment of Rung 10's control plane.

**How a staff engineer actually uses it.** As the place where fleet-level policy becomes real. Tiering (Rung 9), fallback (Rung 7), and per-request budgets (Rung 9) all collapse into routing rules at the gateway, which means you can add a model, shift traffic, or ride out a provider outage by changing a policy rather than shipping code to a dozen services. The staff instinct is that a control point you can change *without a deploy* is worth building before you think you need it, because outages do not wait for your release train.

**Power move.** Terminate provider failover at the gateway so no application code knows which model answered. When a provider returns 429s or goes dark, the gateway fails over to a secondary and the feature degrades gracefully — the incident becomes a graph blip instead of an outage, and none of your feature teams get paged.

**Blind spot.** A gateway centralizes control and therefore centralizes risk: it is itself a system that can fail, add latency, or rot into "a clever `if` statement" (Rung 10's exact warning). It must be observed, tested, and owned like any other production dependency — the routing layer needs its own traces, or you have simply moved the black box one hop upstream.

---

## Choosing under pressure

Which instrument you reach for *first* is most of the battle; the wrong first move sends you debugging the wrong stage for an hour.

- **"Latency spiked."** Trace first, and read the *spans*. The question is whether the model got slower or your response got longer — total latency scales with output tokens (Rung 2), so a "slow provider" is frequently just longer answers. Only after the span timing rules out output growth and retrieval slowness do you suspect the provider.

- **"Cost spiked."** Token accounting first, sliced per feature and per user. You are looking for one of three culprits: prompt bloat (context grew), a loop that stopped terminating (Rung 5/6), or a cache-hit-rate collapse (Rung 9). All three are visible in the accounting; none are visible in the model's output.

- **"The output is malformed / downstream is throwing."** Validator logs first, then replay. Read *which* field fails and on *which* inputs, then reproduce it deterministically at temperature 0. This tells you immediately whether you have a real repro (fix the prompt or schema) or sampling variance (add a repair loop and a guardrail).

- **"The provider is degraded / erroring."** Trace the failure rate to confirm blast radius, then the gateway to fail over. This is the one situation where you stabilize *before* you root-cause — see [debug](./debug.md) on mitigate-first — because root-causing someone else's outage while your users bleed is malpractice.

---

## Setup that pays rent

The staff move is the boring one: the incident is not the time to add logging. Every instrument above is worth far more installed-before than installed-during, because a nondeterministic call cannot be reconstructed after it happens. Wire these up while the feature is calm:

- **Log the full call, both sides, on every request** — the rendered message array, the model *and its version*, the parameters, the full response, and the usage record — redacted for PII but complete in structure. When a user complains three hours later, this is the only way to retrieve the exact call they hit. There is no live repro for a call that already happened.

- **Propagate one trace ID end to end**, with spans for retrieval, the model call, each tool execution, and each guardrail. A trace that stops at the model boundary blinds you to the two stages where most application-layer bugs actually live: context assembly before, and the side effect after.

- **Stand up per-feature and per-user cost/latency counters with anomaly alerts** *before* you have a budget to defend. A cost spike you learn about from the counter is an afternoon; one you learn about from the invoice is a month.

- **Seed a replay harness from real traces from day one.** Every incident then deposits a permanent regression case, and prompt/model changes stop being acts of faith. A harness you start after your first outage is missing exactly the inputs that hurt you most.

- **Expose the prompt-cache hit rate as a first-class metric.** Caching is Rung 9's single biggest cost lever for conversational and RAG features, and a silent cache-miss regression is a silent cost regression. If you cannot see the hit rate, you cannot notice it collapse.

- **Pin the model version and log it on every call.** An unpinned model is a dependency that updates itself without telling you. Pinning plus logging is what makes "it worked last week" a diffable fact instead of a haunting.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook for when these instruments show you something is wrong.
- [Concepts ladder](./concepts.md) — the 10 rungs these tools instrument, in order.
- [Dictionary](./dictionary.md) — precise definitions for the terms used here.
- Sibling guides: [LLM & Agent Engineering Fundamentals](../llm-agent-engineering/_index.md) (how the model itself behaves), [RAG](../rag/_index.md) (the retrieval machinery behind Rung 4), and [AI Safety & Guardrails](../ai-safety-and-guardrails/_index.md) (the adversarial depth behind Rung 8).
