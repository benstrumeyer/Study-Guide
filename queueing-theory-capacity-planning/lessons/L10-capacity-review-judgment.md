# Capacity Judgment in Design Review
> The nine rungs below this one are tools. This lesson is when and how you actually pick one up, mid-meeting, before the room moves on.

**Tier:** 10/10 - Capacity Judgment in Design Review | **Lesson handle:** `capacity-review-judgment`

## Intuition

Every design review has a moment where someone says a number out loud — "we're expecting maybe 200 requests a second at peak" — and the room either lets it float past unexamined, or someone does five seconds of arithmetic and the whole conversation changes direction. That second person isn't smarter than everyone else at the table. They've just internalized rungs 1 through 9 of this guide well enough that the arithmetic is reflexive, not effortful. Little's Law, the utilization hockey stick, tail latency, the sizing recipe, pool math, load-test reading, USL, autoscaling lag — none of it is new information in this lesson. What's new is the skill of reaching for the right piece of it, live, under time pressure, in a room where nobody handed you clean numbers.

This is the difference between knowing queueing theory and having capacity judgment. Judgment is knowing which two-line calculation actually matters for *this* design, doing it out loud in under thirty seconds, and — this is the part people skip — being willing to say "the answer isn't more servers, it's less load" when the arithmetic says so. A staff or principal engineer in review is not there to recite formulas. They're there to convert a vague requirement into a falsifiable capacity model fast enough that the team can still change the design before it ships.

> **Common misconception:** "Capacity planning" means computing how many servers you need. Half the time, the right answer coming out of the arithmetic is a change to the *requirement* — cap the queue, shed load, batch the writes, cache the read, relax the SLA — not a bigger fleet. The machines are the last lever, not the first one.

## What's actually happening

Design review capacity judgment is a compression problem. You're taking a fuzzy paragraph of requirements — "it needs to handle Black Friday traffic," "should feel snappy," "we'll fan out to the recommendation service" — and compressing it into a small number of named quantities you can do arithmetic on. Every rung in this guide gave you one piece of that vocabulary:

- **Rate thinking (L01)** gives you the units discipline so a number like "200 RPS" doesn't get silently confused with "200 concurrent users."
- **Little's Law (L02)** converts between the rate, the concurrency, and the time-in-system — the three numbers that show up in nearly every capacity question.
- **Utilization and the hockey stick (L03)** tells you why "add 20% more traffic" can mean "latency doubles," not "latency rises 20%."
- **Tail latency and coordinated omission (L04)** tells you why the p50 someone quotes you is nearly worthless and what fan-out does to your actual user experience.
- **Back-of-envelope sizing (L05)** is the actual recipe you run in the room.
- **Pool sizing (L06)** is what you reach for when the bottleneck is a fixed concurrency limit, not raw throughput.
- **Load-test interpretation (L07)** is how you sanity-check a claimed capacity number against reality, or call out that nobody has actually tested this.
- **USL (L08)** is what you reach for when someone proposes "just add more nodes" and you suspect the curve won't stay linear.
- **Autoscaling math (L09)** is what you reach for when the plan leans on elasticity and you need to know if the reflex is fast enough.

The skill this lesson teaches is the *dispatch* step: given a design and a claim, which of these nine tools is the right one, and how do you run it without a whiteboard, a calculator, or five minutes of silence. That dispatch step has a shape. It starts with identifying the **dominant resource** — the one thing that will saturate first (CPU, a downstream call, a connection pool, a queue, egress bandwidth). Then it demands **named assumptions** stated out loud, because an unstated assumption is where reviews go wrong later. Then it produces a **failure threshold** — the number at which things degrade, not just a happy-path estimate. Then, and only then, does it become a conversation about **cost** and which lever to pull: more capacity, less load, or a changed requirement.

The reason this is a distinct, teachable skill from "know queueing theory" is that a review has none of the friendly conditions of a homework problem. Numbers are missing. People will give you a p50 when you need a p99. Someone will describe a synchronous call chain as if it were free. Your job is to notice which quantity is missing, ask the one question that supplies it, and keep going — the room does not wait for you to derive M/M/1 from first principles.

```mermaid
flowchart TD
    A["Vague requirement stated in the room"] --> B{"Is a rate,\na latency, or a\nconcurrency limit\nimplied?"}
    B -->|"rate given, want latency/queue"| C["Little's Law + utilization (L02, L03)"]
    B -->|"latency target given, is it real?"| D["Ask: p50 or p99? measured\nhow? (L04, L07)"]
    B -->|"sizing a fleet or a pool"| E["Back-of-envelope recipe\nor pool formula (L05, L06)"]
    B -->|"'just add more nodes'"| F["USL sanity check:\nwhere's the sigma, the kappa? (L08)"]
    B -->|"leans on autoscaling"| G["Scale-out lag vs\nspike duration (L09)"]
    C --> H{"Does the number\nclear the 70-85%\nutilization ceiling?"}
    D --> H
    E --> H
    F --> H
    G --> H
    H -->|"yes, headroom is thin\nor negative"| I["Say so, name the\nfailure threshold, propose\na lever"]
    H -->|"no, comfortable margin"| J["Say so briefly,\nmove on"]
```
**One diagram, one dispatch: identify the dominant quantity, run the matching rung, then state the threshold out loud.**

## The workflow (copy this)

This is the sequence to run, live, whenever a capacity claim surfaces in a review. It is deliberately small enough to hold in your head.

1. **Restate the claim as a rate, a latency, or a limit.** If someone says "it needs to handle Black Friday," you say back: "so what's the peak RPS we're targeting, and over what window?" You are not being pedantic — you are converting prose into a number you can compute with. If nobody has that number, that is itself the finding: *nobody has sized this yet.*

2. **Name the dominant resource.** Ask: what saturates first if load keeps climbing — CPU on this service, a downstream call, a DB connection pool, a shared cache, network egress? You often know this from the architecture diagram alone. Say it out loud: "the bottleneck here is almost certainly the connection pool to the payments service, not this service's own CPU."

3. **Run the two-line calculation.** Pick the matching rung and do the arithmetic in the room. Round aggressively — you want the *shape* of the answer, not four significant figures. "200 RPS at 15ms average service time is ρ = 200 × 0.015 = 3 — wait, that's over 1, this can't be a single node, we need at least 4-5 nodes just to keep utilization sane." That sentence takes ten seconds and it just found a bug in the plan.

4. **Name the assumption you leaned on.** Every back-of-envelope number rests on an assumption — average vs peak, a service time you estimated, a fan-out factor. State it: "I'm assuming 15ms service time and no retries — if retries add 20% load under the exact conditions we're worried about, this gets worse, not better." This is what makes the number falsifiable instead of a vibe.

5. **State the failure threshold, not just the estimate.** Don't say "it should be fine at 200 RPS." Say "we're comfortable to roughly 350 RPS at this node count before p99 latency likely blows up past the SLA, based on the 70-85% utilization ceiling — Black Friday could plausibly be 3x normal peak, so that's a real question, not a hypothetical."

6. **Ask whether the fix is capacity, load, or requirement.** This is the step people skip because "add more servers" is the easy answer to propose in a meeting. Before defaulting to it, ask out loud: can we shed or queue the excess load instead (rate limit, queue with a cap, degrade gracefully)? Can we reduce demand on the dominant resource (cache, batch, coalesce)? Can the requirement itself change (is "instant" actually required, or is "under 2 seconds, async-confirmed" acceptable)? Only after those are considered do you land on "yes, we need N more nodes, and here's the USL-adjusted number, not the naive linear one."

7. **Write the number down.** A verbal estimate that sounded convincing in the room and was never captured does not survive to the next design review. One sentence in the doc — assumption, formula, number, threshold — is the artifact.

```mermaid
sequenceDiagram
    participant PM as Requirement (vague)
    participant You as Reviewer
    participant Room as Room

    PM->>You: "Should handle Black Friday scale"
    You->>Room: "What's the target peak RPS, and window?"
    Room->>You: "~600 RPS for 2 hours"
    You->>You: dominant resource? service time? pool size?
    You->>Room: "At 600 RPS × 20ms, that's ρ≈12 on one node -\nneed ~15 nodes just to stay under 80% utilization"
    You->>Room: "Assumption: 20ms service time, no downstream retries"
    You->>Room: "Above ~500 RPS per node-equivalent, p99 likely blows past SLA"
    You->>Room: "Before we provision 15 nodes - can we cache the\nhot read path and cut service time in half first?"
```
**The reviewer's job is dispatch and translation, not silent computation — say the numbers and the assumptions out loud as you go.**

## Produce the artifact

The output of this skill, in a real review, is not a spreadsheet — it's a short block of text, spoken or written, that follows a fixed shape. Practice writing this shape until it's automatic:

> **Claim:** [restated as rate/latency/limit]
> **Dominant resource:** [what saturates first]
> **Calculation:** [the two-line arithmetic, rung named]
> **Assumption:** [what you estimated, and how sensitive the answer is to it]
> **Threshold:** [the number where things degrade, not the happy path]
> **Lever:** [capacity change, load change, or requirement change — pick one and say why]

Worked example, start to finish:

> **Claim:** The order-confirmation service needs to "handle the holiday spike."
> **Dominant resource:** Not this service's CPU — it calls the inventory-lock service synchronously per request, and that call takes ~40ms under normal load.
> **Calculation (Little's Law + utilization, L02/L03):** Normal peak is 150 RPS. Holiday spike is estimated at 4x = 600 RPS. At 40ms per call, one inventory-lock node handles roughly 1/0.040 = 25 RPS at 100% utilization, so keeping it under the 80% ceiling caps a single node at ~20 RPS. 600 RPS needs on the order of 30 nodes just on the inventory-lock side — nobody has provisioned that.
> **Assumption:** 40ms service time is the *measured average*, not the p99 — if inventory-lock's own p99 is 150ms under load (plausible, it's not been load tested per L07), the real node count needed is higher, and unmeasured.
> **Threshold:** Above roughly 500 RPS aggregate today's provisioned inventory-lock fleet is already past the hockey-stick knee; holiday spike is 600 RPS.
> **Lever:** Before adding ~30 nodes, ask whether inventory locks can be batched (reduce calls per order) or the lock check moved off the synchronous critical path (async reservation with a short-lived optimistic hold) — that changes the dominant-resource math entirely and may be cheaper than the fleet.

That six-line block, produced live, is what "capacity judgment" cashes out to. Everything from rungs 1-9 exists to make each of those six lines fast and defensible.

## Pitfalls

- **Reaching for a fleet-size answer before naming the dominant resource.** If you don't know what saturates first, "add more nodes" might not even touch the actual bottleneck (see the inventory-lock example — more order-confirmation nodes wouldn't have helped at all).
- **Using an average service time or p50 when the question is about tail behavior.** Fan-out and coordinated omission (L04) mean the number that actually determines user-visible pain is almost never the mean.
- **Presenting an estimate without its assumption.** A number with no stated assumption looks authoritative and is unfalsifiable — nobody can push back on it, which means nobody can catch it if it's wrong. State the assumption so the room can attack it; that's the point of saying it out loud.
- **Silently assuming linear scaling.** "We'll just add more nodes" is the default proposal in every review; it's correct only when contention and crosstalk (USL, L08) are genuinely negligible for this system. State the assumption of near-linearity explicitly rather than letting it pass unchallenged.
- **Treating autoscaling as capacity that already exists.** If the plan says "autoscaling will handle it," ask how long scale-out takes and how long the spike lasts (L09). A five-minute autoscale reaction to a two-minute traffic spike is not capacity, it's a promise that arrives after the fire.
- **Jumping straight to "more machines" without considering load-side or requirement-side levers.** This is the single most common failure of capacity judgment in review — not a math error, but a framing error. The most senior move available is often "why does this need to be synchronous / instant / unbounded at all," not a bigger number.
- **Doing the arithmetic silently in your head and only announcing the conclusion.** The value in review is as much in *showing* the two lines of math as in the answer — it teaches the room, and it lets someone correct a wrong assumption before it hardens into an architecture decision.
- **Confusing "we have headroom today" with "we'll have headroom at the deadline."** Capacity judgment is about the threshold at the *stated future load*, not current load. Black Friday is not next Tuesday.

## Terms used

- **Dominant resource** — the single component (CPU, downstream call, pool, cache, bandwidth) that saturates first as load increases; the one worth computing about.
- **Named assumption** — an explicitly stated estimate (a service time, a fan-out factor, a peak-to-average ratio) that the calculation depends on, stated so it can be checked or challenged.
- **Failure threshold** — the load level at which the system's behavior degrades past an acceptable bound, distinct from a "typical" or happy-path estimate.
- **Lever** — one of three response categories to an insufficient-capacity finding: add capacity, reduce load, or change the requirement.
- **Load shedding** — deliberately rejecting or degrading excess requests past a threshold rather than letting them queue unboundedly or crash the system.
- **Backpressure** — a mechanism that signals upstream producers to slow down when a downstream consumer can't keep up, rather than absorbing unlimited work.
- **Queue cap** — a hard limit on how many requests are allowed to wait, converting unbounded latency growth into a bounded reject rate.

## Going deeper

The nine lessons below this one are the "going deeper" for this lesson — there is no new formula here, only the discipline of applying them under time pressure. If you want to build the reflex faster:

- Pick a real design doc or architecture diagram from your own work and run the six-line artifact shape against every "should scale fine" or "handle the spike" sentence in it. Most such sentences have never had arithmetic applied to them.
- Watch (or reconstruct from memory) recordings of real design reviews and note every place someone floated a number unchallenged — then do the calculation yourself afterward and see whether it would have changed the room's decision.
- Practice the "restate as rate/latency/limit" step in isolation. It's a conversational skill as much as a mathematical one — the hard part is often just the question, not the arithmetic that follows.

## Check yourself

1. A teammate says "the recommendation service should handle whatever we throw at it, it autoscales." What two questions do you ask before accepting that as sufficient capacity planning?
2. Someone proposes doubling a fleet's node count in response to a load projection. Name two reasons the resulting capacity might not double, and which earlier rung each reason comes from.
3. Walk through the six-line artifact shape (claim, dominant resource, calculation, assumption, threshold, lever) for a hypothetical: a checkout API currently handles 100 RPS at 60% utilization on 4 nodes, and marketing wants to run a flash sale projected at 5x normal traffic.
4. Why is "add more servers" sometimes the wrong answer even when the arithmetic says current capacity is insufficient?
5. What's the difference between stating an estimate and stating a *falsifiable* estimate, and why does that difference matter in a design review specifically?

<details>
<summary>Answers</summary>

1. First: "what's the scale-out lag, and how long can a spike last before that lag matters?" (L09 — autoscaling is a slow reflex, not instant capacity). Second: "what's the actual dominant resource downstream — does the thing it calls also autoscale, or is it about to hammer a fixed-size database or pool?" Autoscaling one hop doesn't help if the next hop is fixed capacity.
2. (a) Contention and crosstalk — per USL (L08), doubling nodes rarely doubles throughput once there's a serialized fraction or coordination cost between nodes; the gain is sublinear or, past a point, negative. (b) The dominant resource might not be the thing you doubled — if a shared downstream service or connection pool is the real bottleneck (L06), adding nodes to this tier does nothing for it.
3. Claim: flash sale projected at 500 RPS (5x). Dominant resource: whichever component's utilization was already at 60% at 100 RPS — at 5x load, naive utilization would be 300%, clearly impossible, meaning either latency has already hockey-sticked well before 500 RPS or the system falls over. Calculation: current capacity ≈ 100 RPS / 0.6 ≈ 167 RPS ceiling at the 100% mark, and realistically the 70-85% ceiling caps comfortable throughput around 117-142 RPS — nowhere near 500. Assumption: linear scaling of per-request cost holds, no other bottleneck emerges first. Threshold: system is in trouble well before 2x normal load, let alone 5x. Lever: this needs either several times the current node count (check USL for whether that's even achievable) or, more likely, load-side measures — queueing with a cap, a virtual waiting room, pre-sale cart reservations — because a 5x fleet increase for a few hours of flash sale may not be the sane answer.
4. Because the arithmetic only tells you capacity is insufficient *at the stated load* — it says nothing about whether that load should be absorbed as-is. If the load itself is compressible (batchable, cacheable, deferrable, shed-able) or the requirement is negotiable (does it need to be synchronous/instant?), changing the load or the requirement can be cheaper, faster to ship, and more reliable than provisioning a fleet sized for a rare peak.
5. A stated estimate ("it'll be fine") carries no information the room can check. A falsifiable estimate ("at 40ms service time and no retries, we're good to ~500 RPS per node") names the inputs, so anyone in the room who knows the service time is actually 90ms, or that retries add 30% load, can immediately correct it before the decision hardens. In review specifically, that correctability is the entire value — a wrong number that can be challenged in the room is far cheaper than a wrong number that ships.

</details>

## TL;DR

Capacity judgment in design review is not new math — it's the reflex of converting a vague requirement into a small, falsifiable calculation (dominant resource, two-line arithmetic, named assumption, failure threshold) fast enough to say it out loud before the meeting moves on, and then choosing the right lever: more capacity, less load, or a changed requirement — in that order of scrutiny, not that order of preference. The nine rungs below this one are the toolbox; this lesson is the hand that reaches into it under time pressure.
