# Queueing Theory and Capacity Planning: Tools

> The staff engineer's instrument panel for capacity work — the six instruments that turn "it feels slow" into a number with named assumptions, and how to reach for the right one before the meeting moves on.

Capacity planning has almost no CLI. Its instruments are a calculator, a histogram, a traffic generator, a curve, a dashboard, and a model — and the staff move is knowing which one answers the question in front of you. A junior reaches for the load test every time. A staff engineer often answers with arithmetic on a whiteboard and never runs anything, because the [envelope](./lessons/L05-back-of-envelope-sizing.md) already settled it.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| The envelope + Little's Law | "How much do we need, and does the concurrency math close?" | First, always — before any benchmark. Cheapest, fastest, hardest to argue with. |
| Latency histograms | "What do the tails actually look like, honestly?" | Whenever anyone quotes an average, or when p99 matters and you don't trust the number. |
| Load generator (open vs closed loop) | "Where does *this* build's curve bend?" | To find the [knee](./lessons/L07-load-test-interpretation.md) per node, or to confirm an envelope estimate empirically. |
| USL curve fit | "Will adding machines actually help, or make it worse?" | When scaling out stops paying off, or before you commit to a shared-state design. |
| Saturation dashboard (USE + RED) | "Which resource is the dominant one, right now?" | In an incident, and continuously in production. The one instrument you cannot add mid-incident. |
| Autoscaling model | "Can we survive the minutes before capacity arrives?" | Before a launch, sale, or any known step spike. |

---

## Core tools, deeply

### 1. The envelope and Little's Law calculator

**What it is.** Not software — the arithmetic itself, done out loud. QPS × per-request cost × headroom ÷ per-node capacity for sizing; `L = λW` for concurrency; `ρ = λ/μ` for utilization. Four numbers and a napkin.

**How a staff engineer actually uses it.** Not to get *the* answer — to get a *defensible* answer fast enough to shape the conversation. The tutorial teaches you to plug in numbers. The staff habit is to plug in numbers *twice by different paths* and check they agree, and to name every assumption as you go ("assume 2 KB payload, assume 3:1 peak-to-average, assume 70% ceiling"). When the two derivations disagree, you've found either a wrong assumption or a wrong mental model — and you found it in thirty seconds instead of after a two-day benchmark. You also run it backward: given the fleet we have and the latency we measured, Little's Law tells you the concurrency the system is *actually* carrying, which you then sanity-check against pool sizes and thread counts.

**Power move.** Invert it in review. When someone proposes a pool of 500 or a fleet of 40, back out what arrival rate and residence time that number *implies* via `L = λW`, then ask whether that traffic is real. Nine times out of ten the number was chosen to make an error go away, not because the math asked for it — and the inversion exposes that instantly.

**Blind spot.** Little's Law is a steady-state average. It says nothing about tails, nothing about transients, nothing about the burst that arrives before your average catches up. It will happily tell you a system is fine at 70% average utilization while p99 is on fire from variance. The envelope tells you *how much*; it never tells you *how bad the worst moment gets*. For that you need the histogram.

### 2. Latency histograms

**What it is.** The full distribution of response times, recorded as buckets — the honest record that a mean or an averaged percentile throws away. In production this is your metrics system's native histogram type; in a load test it's a value recorder built to preserve the tail.

**How a staff engineer actually uses it.** You stop trusting any single number and start reading shape. A bimodal histogram (two humps) means two code paths or a cache hit/miss split hiding inside one "average" — and the average sits in the empty valley between them, describing a latency no real request ever experienced. You also refuse to average percentiles across hosts or time windows: the p99 of ten p99s is not the fleet p99, it's a fiction. When you need the real cross-host tail you merge the raw histograms and re-read the percentile off the merged distribution.

**Power move.** Do the [fan-out](./lessons/L04-tail-latency-percentiles.md) multiplication before you build anything. If a request touches N backends and each has p99 = X, the request's *median* is roughly X once N gets into the dozens — that's the core result from "The Tail at Scale." Reading that off the component histograms tells you the tail you're going to ship *before* you ship it, and points you at hedged requests or a lower fan-out as the fix.

**Blind spot.** A histogram only records the requests that *finished and got measured*. Coordinated omission — where a stall causes the load generator (or the instrumentation) to send fewer requests during exactly the slow window — quietly deletes your worst samples, so the histogram looks clean while users suffer. The histogram cannot see the requests it never recorded. You have to measure around that, not trust the picture.

### 3. The load generator (open-loop vs closed-loop)

**What it is.** A traffic source that drives your system to find its throughput-latency curve. The single most important property is the loop model. A **closed-loop** generator waits for each response before sending the next request; an **open-loop** generator issues requests on a fixed schedule regardless of how the system is doing.

**How a staff engineer actually uses it.** You choose the loop model on purpose, because it decides whether the test tells the truth under stress. A closed-loop generator throttles *itself* when the system slows down — every stalled virtual user stops generating load — so it structurally cannot reproduce a real backlog and it under-reports latency exactly when you most need the truth. That's coordinated omission built into the tool. For any test whose point is behavior near saturation, you drive it open-loop at a fixed arrival rate so the load keeps coming while the system is hurting, which is what real traffic does. Tools differ here: some are closed-loop by default (virtual-user models) and some offer a fixed-arrival-rate mode; you verify which one you're in rather than assuming.

**Power move.** Run the same build under both loop models and compare the curves. The gap between them *is* your coordinated-omission exposure — if closed-loop says p99 = 40 ms and open-loop at the same throughput says p99 = 900 ms, you've just measured how badly your monitoring is lying to you in production, because production is open-loop.

**Blind spot.** A load test measures the system you gave it — cold caches, synthetic payloads, one region, no noisy neighbor. It cannot tell you about the traffic *mix* you didn't script, the cache state you didn't warm, or the downstream dependency you stubbed. The number is only as honest as the setup, and the most common failure is a beautiful curve from an unrealistic test.

### 4. The USL curve fit

**What it is.** The Universal Scalability Law fitted to measured throughput-at-N-nodes data, yielding two numbers: σ (the serialized/contention fraction, Amdahl) and κ (the coherency/crosstalk cost). Fitting is a regression against a handful of measured points at increasing node counts.

**How a staff engineer actually uses it.** Mostly *qualitatively, before there's data*. You look at a design and ask: where's the serialized section (a shared lock, a single coordinator, a hot row) — that's σ, and it flattens the curve. Where do the nodes have to talk to each other pairwise (cache coherency, gossip, distributed locks, cross-shard joins) — that's κ, and it bends the curve back *down* into retrograde scaling. When you do have measurements, three or four points at different node counts are enough to fit σ and κ and *extrapolate the peak* — the node count past which adding machines makes throughput worse, not better.

**Power move.** Predict the retrograde point and design to stay left of it. If the fit says throughput peaks at 24 nodes and declines after, you don't discover that in production at 30 — you shard, batch the coordination, or remove the crosstalk *now*, and you put the predicted peak in the design doc as a falsifiable claim.

**Blind spot.** The USL describes the shape of scaling; it does not tell you *which line of code* is σ or κ. It says "you have coordination cost," not "it's the connection-pool lock." And a fit from three noisy points can be confidently wrong — the curve is only as good as the spread and cleanliness of the measurements behind it.

### 5. The saturation dashboard (USE and RED)

**What it is.** Your standing production view of where the system is against its limits. Two complementary lenses: **USE** (per resource: Utilization, Saturation, Errors) finds the constrained resource; **RED** (per service: Rate, Errors, Duration) shows user-facing behavior. Plus the one signal capacity work lives on that generic dashboards omit: **queue depth**.

**How a staff engineer actually uses it.** You read USE to find the *dominant resource* — the single thing that saturates first — because capacity is always set by one bottleneck, not by an average across all of them. A box at 60% CPU is not healthy if its connection pool is at 100% saturation and requests are queueing for it; USE surfaces that, a CPU graph hides it. You watch queue depth as a *leading* indicator: queues grow before latency does, so a rising queue is the early warning that utilization is climbing the [hockey stick](./lessons/L03-utilization-hockey-stick.md) toward the cliff.

**Power move.** Instrument saturation and queue depth per pool, not just per host. "The host is fine" is the most expensive sentence in an incident; per-pool saturation tells you *which* bounded resource is the wall, which turns a 40-minute hunt into a 40-second read.

**Blind spot.** A dashboard shows you *that* a resource is saturated, never *why* the load arrived. It's a symptom instrument. It won't distinguish a real traffic surge from a retry storm amplifying a small blip — both light up the same graphs — and it can't see a resource you forgot to instrument, which is usually the one that broke.

### 6. The autoscaling model

**What it is.** A model — a spreadsheet or a short simulation — of your scaling policy against a load profile: the [scaling signal](./lessons/L09-autoscaling-math.md), the target, scale-out lag, and the shape of the incoming spike.

**How a staff engineer actually uses it.** You model the *lag*, not the steady state. The question is never "can we reach 40 nodes" — of course you can, eventually. It's "what does latency do in the four minutes between the signal firing and the fortieth node serving traffic, while the spike keeps climbing." You simulate a step spike (not a gentle ramp) hitting the policy, account for warm-up on the new instances, and check whether the surviving nodes hold the line during the gap or tip over the hockey stick and take everything with them. That tells you the real levers: a min-instance floor high enough to absorb the step, an asymmetric policy (scale out fast, in slow), and load shedding as the backstop when the math says capacity simply can't arrive in time.

**Power move.** Provision for *peak-during-lag*, not peak. Compute the load that will have accumulated by the time new capacity is live, and size the floor to survive *that* — it's a bigger number than peak QPS, and it's the number that keeps a flash sale from becoming an outage.

**Blind spot.** The model assumes scaling actually works when triggered — that the image boots, the quota exists, the downstream dependency has its own headroom. It cannot see a *fixed*-capacity dependency (a single primary database, a rate-limited third party) that your new instances will now stampede. Autoscaling the stateless tier into a fixed backend just moves the failure downstream and often amplifies it with retries.

---

## Choosing under pressure

**"We're designing a system that doesn't exist yet."** Envelope first — always. Little's Law for concurrency, `ρ = λ/μ` for the utilization ceiling, fan-out multiplication for the tail you'll ship. You can size and sanity-check an entire design on a whiteboard before a single machine is provisioned, and the named assumptions become the things you later verify. Reach for a load test only to *check* the envelope, never to *replace* it.

**"It's slow in production right now."** Saturation dashboard first — USE to find the dominant resource, queue depth to confirm it's a queueing problem and not a code regression. Then the histogram to see whether it's the whole distribution shifting or just the tail. Do *not* start with a load test in an incident; you don't have time to build an honest one, and the production dashboard is already the truth if you instrumented it.

**"Scaling out stopped helping."** USL, qualitatively then with a fit. Find σ (serialization) and κ (crosstalk) in the design; three measured points at different node counts confirm the shape. Adding machines is the *wrong* tool here — if you're near or past the retrograde point, more nodes make it worse, and only removing coordination helps.

**"There's a launch/sale next week."** Autoscaling model plus an open-loop load test to the knee. Model the step spike against the scale-out lag, size the min-instance floor for peak-during-lag, and confirm the per-node knee empirically so the model's per-node number is real and not a guess.

---

## Setup that pays rent

The incident is not the time to add logging. Everything below is configured *before* you need it, because every one of these instruments is worthless if it isn't already recording when the bad minute arrives.

- **Native histograms in production, not averages.** Record latency as a histogram per service, and preserve enough bucket resolution in the tail (p99, p99.9) that you can read the real percentile later. Averages recorded now can never be un-averaged into a distribution — the information is gone. Store the raw histograms so cross-host percentiles can be *merged*, not averaged.

- **Per-pool saturation and queue depth.** Instrument every bounded pool — threads, connections, in-flight-request limits — with its own utilization, saturation, and queue depth. This is the single most valuable capacity signal and the one generic host dashboards omit. Without it, "which resource is the wall" is a 40-minute hunt at exactly the moment you have no minutes.

- **A load-generation setup you trust, kept warm.** Have an open-loop-capable generator, a realistic payload mix, and a cache-warming step already scripted, so producing an honest curve is an afternoon, not a week. The version to build is the one that can drive fixed arrival rate through saturation, because that's the one that doesn't lie.

- **Reference numbers memorized.** Latency of a memory reference, an SSD read, a same-DC round trip, a cross-region round trip; your own per-request CPU cost and typical payload. These are the constants the envelope runs on. Knowing them cold is what lets you produce five lines of arithmetic before the meeting moves on — which, per Rung 10, is the whole principal move.

- **The scaling policy written down as numbers.** Signal, target, cooldowns, min-instance floor, scale-out lag measured (not assumed). You cannot model surviving the lag if you've never measured how long your instances actually take to boot and warm.

---

See also: [Debugging at Staff Level](./debug.md) for what to do when these instruments disagree, and the [Concepts route-up](./concepts.md) for the ten rungs the tools sit on.
