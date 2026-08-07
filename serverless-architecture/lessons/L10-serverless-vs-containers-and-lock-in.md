# Serverless vs. Containers and Vendor Lock-In
> The last lesson isn't a technology lesson — it's a judgment call: pick the runtime that fits your traffic shape and team, then know what it costs you to change your mind later.

**Tier:** 10/10 - The Decision | **Lesson handle:** `serverless-vs-containers-and-lock-in`

## Intuition

You've spent nine lessons learning how FaaS works: functions, triggers, cold starts, statelessness, concurrency, data stores, orchestration, and cost. All of that was "how." This lesson is "whether."

Think of it like choosing between renting a car per-trip and leasing one for a year. Renting (serverless) is perfect if you drive three times a month and never know when — you pay only for the trips you take, and you never think about maintenance. Leasing (containers) is better if you commute daily — a known, steady load where paying for idle capacity is actually cheaper than paying per-trip rental rates, and you want the same car every time so you can tune exactly how it drives.

Neither is "better." They're sized for different traffic shapes. The mistake most teams make is picking one platform for its cool factor and discovering the mismatch six months in — when the bill is wrong, the latency is wrong, or the team's velocity has cratered because everyone is fighting the deploy model.

And underneath the technical decision sits a second, quieter decision: how much of yourself are you handing to one vendor's proprietary shapes — their event formats, their state machine syntax, their IAM model — and what does it cost to take it back.

## What's actually happening

### The decision is a fit problem, not a superiority contest

Every rung before this one taught you a property of FaaS: event-driven invocation, cold starts, forced statelessness, capped duration/memory, per-request concurrency scaling, an HTTP-shaped data store, orchestrated workflows, pay-per-invoke billing. Containers (running on something like ECS, Fargate, Kubernetes, or a plain VM fleet) don't have most of these properties — and that's the whole point of comparing them. You're matching a workload's shape against a runtime's shape.

Five axes actually move the needle:

**1. Traffic shape.** Serverless shines when traffic is spiky, bursty, or has long idle periods — a webhook handler that fires occasionally, a nightly batch job, an API with unpredictable viral spikes. You pay nothing while idle and scale automatically when a spike hits. Containers shine when traffic is steady and predictable — a chat backend serving constant load 24/7. At steady, high volume, you're paying for compute you already know you need every second, and a fixed-capacity container fleet is typically the cheaper way to buy that compute (see Lesson 8 for why per-invoke pricing inverts at high sustained volume).

**2. Latency sensitivity.** If p99 latency has a hard SLA in the tens of milliseconds and cold starts are unacceptable even occasionally, a warm container (or a serverless function held always-warm via provisioned concurrency, which starts to look and cost like a container anyway) is the safer bet. Lesson 3 and Lesson 9 covered why cold starts are a tunable dial, not a switch you can fully turn off in classic on-demand FaaS.

**3. Duration.** FaaS platforms cap how long a single invocation can run (AWS Lambda docs describe a hard per-invocation timeout ceiling — check current limits rather than assuming a number). Long-running jobs — video transcoding, large ETL, anything measured in tens of minutes or hours — either need to be chopped into a Step-Functions-shaped orchestration (Lesson 7) or just don't fit FaaS at all and belong on a container or a dedicated worker.

**4. State and connections.** Lesson 4 established that FaaS handlers are stateless by force, and Lesson 6 showed how connection-oriented backends (a relational database with a fixed connection pool) get exhausted by serverless fan-out. If your system needs a long-lived in-memory cache, sticky connections, or a stateful protocol (WebSockets held open for hours, an in-memory session store), a container that lives for the life of the process is a much more natural fit than fighting statelessness at every turn.

**5. Team capacity.** This is the axis engineers most often skip, and it's often the deciding one. Serverless removes an entire category of operational work — no OS patching, no capacity planning, no autoscaling group tuning — but it introduces its own operational tax: distributed tracing across many short-lived functions, local-dev environments that can't fully mirror the cloud (Lesson 9), and a steeper debugging curve when something goes wrong in production. A small team without dedicated infrastructure engineers often does better on serverless precisely because it deletes ops work. A team that already runs Kubernetes well, has an SRE function, and needs fine-grained control over the runtime may find containers a smaller net addition to their existing skillset than adopting an entirely new event-driven programming model.

None of these axes is decisive alone. A workload can be spiky (favors serverless) but latency-critical (favors containers) — that's a real tension, and the resolution is usually provisioned concurrency, a hybrid architecture, or accepting a latency compromise, not a clean answer.

> **Common misconception:** "Serverless is always cheaper because you don't pay for idle." True only when idle time is a real fraction of total time. At sustained high request volume, the pay-per-invoke premium (Lesson 8) can exceed what the same average capacity would cost as a always-on container fleet. Cost is a function of your specific traffic curve, not a property of the runtime.

### Vendor lock-in: what you're actually buying into

"Lock-in" isn't one thing — it's several separate exposures, and they cost different amounts to unwind:

- **API/runtime lock-in.** Your function handler signature, the event object shape (an API Gateway event looks nothing like an SQS event, which looks nothing like an EventBridge event), and the deployment packaging are all vendor-specific. Porting handler code between AWS Lambda, Azure Functions, and Google Cloud Functions means rewriting the adapter layer at minimum.
- **Orchestration lock-in.** A Step-Functions-shaped state machine (Lesson 7) is typically defined in a vendor-proprietary state language. That workflow definition doesn't move to another cloud without a rewrite — this tends to be the deepest lock-in of the whole stack, because orchestration logic accumulates business rules over time.
- **Data store lock-in.** A DynamoDB-shaped store (Lesson 6) has its own query model, indexing rules, and item-size limits that don't map cleanly onto another vendor's key-value store, let alone onto a relational database. Migrating data stores is usually the single most expensive lock-in to unwind, because it's not just an API surface — it's your access patterns and your data model.
- **IAM and glue lock-in.** Permissions, event source mappings, and the wiring between services (which queue triggers which function, which role that function assumes) are configuration, not code, but they're just as vendor-specific and just as easy to under-budget when estimating a migration.

The honest way to handle lock-in isn't to avoid it entirely — some amount of it is often the price of the productivity serverless buys you. It's to price it deliberately: name which of the four exposures above you're accepting, estimate what unwinding each would cost in engineer-months, and decide if that's a bet you're comfortable making given how likely you are to actually need to switch clouds. A startup validating product-market fit can usually afford deep lock-in — speed now is worth more than optionality later. A platform team building infrastructure meant to outlive several strategic pivots should weight lock-in more heavily, and might deliberately trade some serverless convenience for a containerized, more portable design.

Frameworks like the Serverless Framework or the AWS SAM CLI reduce *deployment* friction but do not remove lock-in — the underlying event shapes and proprietary services are still there under the abstraction. Don't mistake a thinner deploy script for portability.

### Hybrid is normal, not a compromise

Most production systems at any scale end up mixing runtimes deliberately: FaaS for the spiky, event-driven edges (webhook receivers, image-upload processors, scheduled cleanup jobs) and containers for the steady-state core (the main API serving constant traffic, a stateful service holding long-lived connections). This isn't indecision — it's applying the fit axes above per-workload instead of per-system. The Lambda vs. Fargate vs. EC2 choice is frequently made function-by-function within the same AWS account, not once for the whole architecture.

```mermaid
flowchart TD
    A[New workload] --> B{Traffic shape?}
    B -->|Spiky / idle-heavy / event-driven| C{Duration under<br/>platform's cap?}
    B -->|Steady, high, predictable| D[Lean toward containers]
    C -->|Yes| E{Needs long-lived state<br/>or sticky connections?}
    C -->|No, long-running| D
    E -->|No| F[Lean toward serverless FaaS]
    E -->|Yes| D
    F --> G{Latency-critical<br/>and cold starts unacceptable?}
    G -->|Yes| H[Serverless + provisioned<br/>concurrency, or reconsider]
    G -->|No| I[Serverless on-demand]
    D --> J{Team has ops/SRE capacity<br/>to run containers well?}
    J -->|No| K[Reconsider serverless<br/>or managed container platform]
    J -->|Yes| L[Containers]
```
**Route each workload through traffic shape, duration, state, latency, and team capacity — don't force one runtime onto the whole system.**

### Pricing the lock-in decision, concretely

A useful discipline before committing to a serverless-native architecture (deep use of a proprietary orchestration language, a proprietary event bus, a proprietary data store) is to write down, in one paragraph per exposure, what a departure would look like: which pieces are portable as-is, which need a thin adapter, and which need a full rewrite. This isn't a full migration plan — it's a gut check that turns "we might be locked in" into "here's specifically what switching costs, and here's why we're fine paying it for now."

| Exposure | Typical cost to unwind | When it's worth accepting |
|---|---|---|
| Handler/runtime API shape | Low–moderate (adapter layer) | Almost always, for small teams |
| Orchestration state-machine definitions | High (rewrite workflow logic) | When workflows are simple or few |
| Proprietary data store access patterns | Very high (data model + migration) | When early-stage and speed matters most |
| IAM/event wiring/glue config | Moderate (re-wire per environment) | Almost always |

**Lock-in isn't uniform — the orchestration layer and the data store are usually the expensive parts to walk back, not the function code itself.**

## The workflow (copy this)

1. **Characterize the traffic curve first, not the code.** Plot (or estimate) requests over a representative week: is it flat, spiky, bursty-with-idle-troughs, or growing steadily? This single chart drives most of the decision.
2. **Check duration and state requirements against FaaS limits.** Does any single unit of work exceed the platform's per-invocation duration cap? Does the workload need an in-memory cache or sticky connection across requests? Either "yes" pushes toward containers or a hybrid split.
3. **Estimate cost under both models at your real traffic curve.** Use Lesson 8's framework: pay-per-invoke-and-duration for serverless vs. fixed-capacity pricing for containers, applied to your actual (not average) traffic curve, including troughs.
4. **Score team capacity honestly.** Do you have people who enjoy and are good at running container orchestration platforms? If not, that's a real cost of choosing containers, not a footnote.
5. **List the lock-in exposures you'd be accepting** (handler shape, orchestration definitions, data store, IAM/glue) and write one sentence each on what unwinding costs.
6. **Decide per-workload, not per-system** — most real architectures are hybrid; don't force a single verdict onto everything.
7. **Revisit the decision when traffic shape changes materially** — a spiky new product that becomes a steady high-volume core service is a signal to re-run this workflow, not a one-time choice.

## Produce the artifact

Write a one-page **Serverless vs. Containers Decision Record** for a real or hypothetical workload of your choosing (e.g., "user-uploaded image thumbnail generator" or "primary customer-facing API"). Include:

1. A short traffic-shape description (spiky / steady / growing) with your reasoning.
2. A table scoring the workload on the five fit axes (traffic shape, latency, duration, state, team capacity) with a one-line justification each.
3. A verdict: serverless, containers, or hybrid (and if hybrid, which parts go where).
4. A lock-in exposure list (using the four-exposure breakdown above) naming what you'd accept and why.

This is the artifact a senior engineer is expected to produce before greenlighting a new service's runtime — not a diagram of how Lambda works, a judgment call with the reasoning shown.

## Pitfalls

- **Choosing serverless because it's trendy, not because the traffic shape fits.** A steady high-volume workload forced onto pay-per-invoke pricing can end up materially more expensive than fixed-capacity containers — verify with real numbers (Lesson 8), don't assume.
- **Choosing containers out of latency fear without measuring.** Provisioned concurrency (Lesson 9) solves the cold-start-latency problem for many workloads without abandoning serverless entirely — check whether that lever gets you there before defaulting to containers.
- **Treating "serverless" and "no lock-in" as compatible goals.** They're in tension. Deep use of a proprietary orchestration language and data store buys productivity at the cost of portability — that's a trade, not a bug to eliminate.
- **Pricing lock-in never, or pricing it as a full migration plan.** Both extremes are wrong-sized. The right amount of diligence is a paragraph per exposure, done once before committing, not skipped and not a multi-week spike.
- **Deciding once for the whole system instead of per-workload.** A single "we are a serverless shop" or "we are a containers shop" mandate ignores that different workloads within the same system have different traffic shapes.
- **Ignoring team capacity as a real cost.** A technically superior container architecture that your team can't operate well is a worse choice than a technically simpler serverless one they can run confidently.
- **Forgetting to revisit the decision as traffic shape evolves.** The right call at launch (spiky, low volume → serverless) can become the wrong call a year later (steady, high volume) — this is a decision to review, not a one-time fork.

## Terms used

- **FaaS (Function-as-a-Service):** The serverless execution model covered in Lessons 1–9 — code that runs on demand per event, no server management (Lesson 1).
- **Cold start:** The latency penalty paid when a new execution environment must be initialized before handling a request (Lesson 3).
- **Provisioned concurrency:** Pre-warmed, always-ready execution environments kept on standby to eliminate cold starts for latency-sensitive workloads, at a cost closer to always-on compute (Lessons 5, 9).
- **Pay-per-invoke:** The serverless billing model — charged per request and per unit of memory-scaled compute time, nothing while idle (Lesson 8).
- **Fixed-capacity pricing:** The container/VM billing model — you pay for provisioned compute capacity whether or not it's actively handling requests.
- **Step-Functions-shaped orchestration:** A managed state machine that holds workflow progress, retries, and waits across multiple function calls (Lesson 7).
- **Vendor lock-in:** Dependency on a specific cloud provider's proprietary APIs, formats, or services such that switching providers requires nontrivial rework.
- **Hybrid architecture:** A system that deliberately runs some workloads on FaaS and others on containers, chosen per-workload rather than uniformly.

## Going deeper

- AWS Lambda documentation covers execution duration limits, provisioned concurrency, and general FaaS operational guidance qualitatively — treat any specific numeric limit as subject to change and verify against current docs rather than this lesson before designing against it.
- Compare AWS's own guidance on choosing between Lambda, Fargate, and EC2-based compute — cloud providers publish decision guidance precisely because this tradeoff is common enough to warrant it.
- Look at published case studies (or write your own retrospective) of teams that migrated an architecture from serverless to containers or vice versa — the reasons they cite are almost always traffic-shape or team-capacity reasons, not technology preference.

## Check yourself

1. Why can the same workload be cheaper on serverless at low traffic and cheaper on containers at high sustained traffic? What's the underlying cause?
2. Name the four separate types of vendor lock-in exposure covered in this lesson, and rank them roughly by typical cost-to-unwind.
3. A workload has spiky traffic but a hard 20ms p99 latency requirement with cold starts unacceptable. What are two ways to reconcile this tension, and what does each cost you?
4. Why is "we are a serverless shop" (or "a containers shop") as a company-wide mandate usually a worse decision-making frame than deciding per-workload?
5. What does "pricing the lock-in" mean in practice, and why is a full migration plan the wrong level of diligence for that exercise?

<details>
<summary>Answers</summary>

1. Pay-per-invoke bills for exactly the compute used per request with nothing paid while idle, which is cheap when idle time is a large fraction of total time (low/spiky traffic). Fixed-capacity billing charges for provisioned capacity regardless of utilization, which becomes the cheaper way to buy a known, constantly-used amount of compute once utilization is consistently high — the per-invoke premium no longer buys you anything since you're never idle.
2. Handler/runtime API shape (lowest cost — adapter layer), IAM/event wiring/glue config (moderate — re-wiring), orchestration state-machine definitions (high — workflow rewrite), and data store access patterns (highest — data model plus migration).
3. (a) Use provisioned concurrency to keep environments warm, trading some of the pay-per-invoke cost savings for consistent latency; (b) move the workload to containers, trading the FaaS operational-simplicity benefits and true pay-per-idle savings for full control over a warm process, at the cost of needing to size and manage that capacity yourself.
4. Because traffic shape, latency needs, duration, state requirements, and even team familiarity vary per-workload within the same system — a uniform mandate forces some workloads onto a mismatched runtime rather than letting each workload be routed against the fit axes on its own merits.
5. It means writing down, per lock-in exposure (handler shape, orchestration, data store, IAM/glue), what a future migration away from the vendor would concretely cost — not executing that migration. A full migration plan is the wrong level of diligence because you're not committing to migrate; you're making an informed bet about how much optionality you're giving up, which only needs a paragraph of reasoning per exposure, not a project plan.

</details>

## TL;DR

Serverless vs. containers isn't a technology superiority contest — it's a fit judgment across five axes: traffic shape (spiky favors serverless, steady favors containers), latency sensitivity (cold starts vs. warm processes), duration (FaaS has hard caps), state (forced statelessness vs. long-lived processes), and team capacity (who can operate what well). Most real systems end up hybrid, routing each workload through this decision independently rather than picking one runtime for everything. Underneath the technical call sits vendor lock-in, which isn't one exposure but four — handler/API shape, orchestration definitions, data store access patterns, and IAM/glue wiring — each with a different cost to unwind, cheapest for handler code and most expensive for the data store and orchestration layer. Price that lock-in deliberately before committing: name what you're accepting and why it's an acceptable bet given how likely you are to need the exit.
