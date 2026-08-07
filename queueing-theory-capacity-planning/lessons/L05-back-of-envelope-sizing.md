# Back-of-Envelope Capacity Sizing
> Two lines of arithmetic with named assumptions beats a spreadsheet nobody in the room can check.

**Tier:** 5/10 - Back-of-Envelope Sizing | **Lesson handle:** `back-of-envelope-sizing`

## Intuition

Someone in the design review asks: "How many nodes do we need?" You have thirty seconds before the conversation moves on. You don't have a load test. You don't have a simulator. What you have is a rate, a cost, and a calculator you can run in your head.

Back-of-envelope sizing is the skill of turning a vague requirement ("we'll have about a million daily active users") into a defensible node count, expressed as a chain of multiplications and divisions where every number has a name and a unit. It is not precise. It is not supposed to be precise. It is supposed to be *right within a factor of 2-3x*, stated fast enough to still be useful, and — this is the part people skip — wrapped in a visible list of assumptions so that when someone in the room says "actually payload is 40KB not 4KB," you can fix one number and re-run the chain instead of starting over.

This lesson assumes you already have Rung 1 (rates and units), Rung 2 (Little's Law), and Rung 3 (utilization and the hockey stick) under you. Sizing is where those three combine into something you actually say out loud in a meeting.

## What's actually happening

Every back-of-envelope capacity estimate is the same skeleton, regardless of whether you're sizing web servers, a database, a queue consumer fleet, or network bandwidth:

```
demand rate  →  per-unit cost  →  raw resource need  →  headroom  →  divide by per-node capacity  →  node count
```

Concretely:

**1. Get a demand rate in QPS (or requests/sec, events/sec, bytes/sec).**
Requirements almost never arrive in QPS. They arrive as "2 million daily active users" or "10,000 orders on Black Friday." Your first job is conversion — this is pure Rung 1 unit work. Daily actives are not requests per second; you need actions-per-user-per-day and a peak-to-average ratio to get there.

**2. Get a per-request (or per-unit) resource cost.**
CPU-milliseconds per request, bytes per payload, disk IOPS per write. This is the number people are least likely to know precisely and most likely to guess wrong by 5-10x. State it as an assumption, not a fact.

**3. Multiply to get raw resource demand.**
`rate × cost = total resource/sec needed`. This is just dimensional analysis: QPS × ms/request = total CPU-ms/sec needed, which divided by 1000 gives you CPU-seconds/sec, i.e., how many fully-busy CPU cores you'd need *if you ran every core at 100% utilization*.

**4. Apply headroom.**
Nobody runs at 100% utilization — Rung 3 told you why (the hockey stick). Divide your target ceiling (commonly 60-70% for latency-sensitive services) instead of 100%, or equivalently multiply your raw demand by a headroom factor (1/0.65 ≈ 1.54x, often rounded to "just double it").

**5. Divide by per-node capacity to get node count.**
If one node/core handles X requests/sec (or X CPU-ms/sec) at your target utilization, `total demand ÷ per-node capacity = node count`. Round up.

**6. Cross-check with a second, independent derivation.**
This is the step that separates a credible estimate from a guess. If your first pass went "requests → CPU," do a second pass through a different resource — bandwidth, memory, or disk — and see if the two node counts roughly agree. If your CPU math says 8 nodes but your bandwidth math says 40 nodes, bandwidth is your bottleneck and CPU was never the story. Sizing is really *dominant-resource identification* wearing an arithmetic costume.

> **Common misconception:** "Back-of-envelope" means the number doesn't matter, so it's fine to skip stating assumptions and just blurt a node count. The opposite is true — the number is allowed to be wrong precisely *because* you state assumptions in the open, which lets the room correct one input instead of distrusting the whole estimate.

### The peak-to-average trap

Daily-active or monthly-active numbers hide the shape of demand. A service with 1M DAU making 10 requests/day averages to about 116 QPS if traffic were flat across 24 hours — but traffic is never flat. A consumer web app might see 3-5x its average at peak hour; a B2B app might see 8-10x concentrated in business hours; a flash-sale or live-event system might see 50-100x for a few minutes. You must size for **peak**, not average, because the system that falls over during the average hour was never the risk.

```mermaid
flowchart TD
    A["Requirement in human terms\n(DAU, orders/day, GB/month)"] --> B["Convert to average rate\n(divide by time window)"]
    B --> C["Apply peak-to-average ratio\n(named assumption)"]
    C --> D["Peak QPS"]
    D --> E["× per-request cost\n(named assumption)"]
    E --> F["Raw resource demand/sec"]
    F --> G["÷ target utilization ceiling\n(headroom, from Rung 3)"]
    G --> H["÷ per-node capacity"]
    H --> I["Node count"]
    I --> J{"Cross-check via\nsecond resource?"}
    J -->|agrees within ~2-3x| K["State estimate + assumptions"]
    J -->|disagrees| L["Dominant resource is the other one —\nre-derive from there"]
```
**One chain of named-assumption multiplications turns a vague requirement into a checkable node count.**

## The workflow (copy this)

Use this exact sequence live, out loud, in a meeting, on a whiteboard or in a doc:

1. **Restate the requirement as a rate.** "1M DAU, say 20 requests/user/day" → 20M requests/day → 20,000,000 / 86,400 ≈ 231 QPS average. Say the arithmetic, don't hide it.
2. **Name a peak-to-average ratio and apply it.** "Call it 5x peak for a consumer app" → 231 × 5 ≈ 1,155 QPS peak. Flag this as your shakiest assumption — it's the one worth double-checking with real analytics if the meeting allows.
3. **Name a per-request cost.** "Say 15ms of CPU time per request, from a similar endpoint we've measured." If you have zero data, say so and pick a round, defensible number — 10-50ms is a reasonable range for a typical API request doing one or two backend calls.
4. **Multiply rate × cost to get raw CPU-seconds/sec.** 1,155 QPS × 0.015s = ~17.3 CPU-seconds needed per second, i.e., ~17-18 fully busy cores.
5. **Apply your utilization ceiling.** Target 65% utilization (per Rung 3, staying off the hockey stick's knee): 17.3 / 0.65 ≈ 26.6 cores needed.
6. **Divide by per-core (or per-node) capacity.** If each node has 4 cores available to this service: 26.6 / 4 ≈ 6.7 → **round up to 7 nodes**.
7. **State it as a range, not a point.** "Roughly 6-10 nodes, dominated by the 15ms-per-request assumption — if that's actually 30ms we're closer to 14."
8. **Cross-check with a second resource if there's time.** Bandwidth: if each response averages 8KB, 1,155 QPS × 8KB ≈ 9.2MB/s ≈ 74Mbps — trivial compared to a 10Gbps NIC, so bandwidth isn't the bottleneck here. Good, CPU stands as the dominant resource.
9. **Say the two-sentence version out loud first, then offer the arithmetic if asked.** "We're looking at roughly 7 nodes at peak, driven mostly by CPU cost per request — happy to walk the numbers." Lead with the answer; the derivation is backup, not the headline.

## Produce the artifact

Take a real (or realistic hypothetical) system you know and produce a one-page sizing note with this exact shape. Use your own numbers — a service you've worked on, or a plausible one from a job you're interviewing for.

```
SERVICE: <name>
REQUIREMENT (as given): <the human-language ask>

STEP 1 — Rate
  <requirement> → <average QPS>          (show the division)

STEP 2 — Peak
  average QPS × <peak-to-average ratio, NAMED as assumption> = <peak QPS>

STEP 3 — Per-unit cost
  <cost per request, NAMED as assumption, with source if any (measured / estimated / analogous system)>

STEP 4 — Raw demand
  peak QPS × cost = <raw resource/sec>

STEP 5 — Headroom
  raw demand ÷ <target utilization, e.g. 0.65> = <resource needed with headroom>

STEP 6 — Node count
  resource needed ÷ <per-node capacity> = <node count, rounded up>

STEP 7 — Cross-check (second resource: bandwidth / memory / disk / DB QPS)
  <independent derivation>
  Agrees within ~2-3x? Y/N — if N, state which resource actually dominates.

HEADLINE (one sentence, lead with the number):
  "~<N> nodes at peak, dominated by <resource>, biggest assumption is <X>."
```

Fill this in completely — no placeholder numbers — for at least one system. The habit you're building is *always naming the assumption next to the number*, not memorizing a formula.

## Pitfalls

- **Sizing for average instead of peak.** The average-hour system never falls over; the peak-minute system does. Always ask "peak of what window?" before multiplying.
- **Hiding assumptions inside a single "confident" number.** If you say "we need 12 nodes" with no visible chain, one wrong guess (e.g., per-request cost is actually 3x higher) makes the *whole* number look wrong instead of one input. Naming assumptions lets the room fix one line.
- **Forgetting headroom entirely.** Sizing to 100% utilization and calling it done ignores everything from Rung 3 — you'll hit the latency knee under any real traffic variance, let alone true peak.
- **Only checking one resource.** CPU sizing that ignores bandwidth, memory, disk IOPS, or a downstream database's QPS ceiling gives you a confident wrong answer if a different resource is actually the bottleneck. Always ask "what's the second-most-likely bottleneck?"
- **Confusing per-node capacity with per-core capacity.** Know whether your "per-node capacity" number already accounts for cores-per-node, hyperthreading, or container CPU limits — a mismatch here silently throws off the final divide by 4-8x.
- **Precision theater.** Reporting "6.73 nodes" instead of "roughly 6-10 nodes, call it 8 for safety" signals false confidence in a number that was never meant to be exact. Round, and say the range.
- **Skipping the sanity-check against a known reference number.** If your estimate says a single node handles 50,000 QPS of a moderately complex JSON API, that should trigger a "wait, really?" — cross-check against reference numbers you've memorized (see Going Deeper) before presenting it.

## Terms used

- **QPS (queries/requests per second):** the rate unit almost all sizing math is expressed in; see Rung 1.
- **Peak-to-average ratio:** the multiplier between the busiest sustained period and the 24-hour (or other window) average; varies wildly by traffic pattern (consumer app, B2B, flash sale).
- **Per-request cost:** the resource consumed by handling one unit of work — CPU-ms, bytes, disk IOPS, DB queries. The most commonly mis-estimated input.
- **Headroom / target utilization:** the ceiling you size to instead of 100%, chosen to stay off the latency hockey stick (Rung 3), typically 60-80% depending on tolerance for latency variance.
- **Dominant resource:** whichever resource (CPU, memory, bandwidth, disk, downstream QPS limit) actually constrains capacity first; sizing's real goal is identifying this, not just producing a node count.
- **Cross-check / independent derivation:** re-deriving the estimate through a second resource path to catch a wrong dominant-resource assumption.

## Going deeper

A short list of reference orders-of-magnitude worth having memorized loosely (not exact, but within the right power of ten), so a proposed number can be sanity-checked instantly against reality:

| Quantity | Rough order of magnitude |
|---|---|
| Simple in-memory operation (cache hit, hash lookup) | microseconds |
| Round trip within same datacenter | ~0.5-1 ms |
| Round trip cross-region / cross-continent | tens to ~150+ ms |
| Disk seek (spinning) vs SSD random read | ~5-10 ms vs ~0.1-0.2 ms |
| Simple JSON API request, single backend call | ~5-50 ms of service-side work |
| Single modern server, well-tuned stateless HTTP service | low thousands to tens of thousands of QPS, wildly dependent on payload/logic |
| 1 Gbps link | ~125 MB/s theoretical, less in practice |

Treat this table as a way to catch absurd answers ("40 nodes for 200 QPS of a cache-hit lookup" should set off alarms), not as gospel — real numbers vary by an order of magnitude across hardware, language runtime, and workload shape. When in doubt, say "roughly" and move on; the goal is catching a 100x error, not being precise to 20%.

The next rung (Pool Sizing) reuses this same "rate × cost, headroom, divide" skeleton but applies it specifically to concurrency limits — thread pools and connection pools — via Little's Law rather than raw throughput capacity.

## Check yourself

1. Why does sizing for the daily average QPS instead of peak QPS produce a system that looks fine on paper but falls over in production?
2. A requirement says "500K monthly active users, each doing about 8 actions/day." Walk through converting this to an average QPS, then to a peak QPS assuming a 4x peak-to-average ratio.
3. Why is naming your assumptions (per-request cost, peak ratio, target utilization) more valuable than just stating a confident final node count?
4. What does it mean when your CPU-based sizing and your bandwidth-based sizing disagree by 10x, and what should you do about it?
5. Why does headroom (target utilization below 100%) belong in every sizing calculation, and which earlier rung explains why?

<details>
<summary>Answers</summary>

1. Average QPS smooths out the peak window where traffic is actually highest; if the system is sized to handle only the average, it will exceed target utilization (and hit the latency hockey stick from Rung 3) during every peak period, which is exactly when reliability matters most.
2. 500,000 users × 8 actions/day = 4,000,000 actions/day. Average QPS = 4,000,000 / 86,400 ≈ 46.3 QPS. Peak QPS at 4x = ~185 QPS.
3. A confident single number gives no way to locate the error when a real number (traffic, cost, ratio) turns out different from what you assumed — the whole estimate looks discredited. Named assumptions let anyone in the room correct exactly one input and instantly get a corrected output, which is what makes the estimate collaboratively useful rather than a guess to be believed or distrusted wholesale.
4. It means CPU is not the dominant resource — bandwidth (or whichever resource gives the larger number) is the actual bottleneck, and the node count should be re-derived from that resource instead. Large disagreement between independent derivations is the signal that you were sizing the wrong thing.
5. Headroom keeps utilization below the ceiling where latency starts to hockey-stick (Rung 3's M/M/1 intuition: wait time grows toward infinity as utilization approaches 100%). Sizing to 100% utilization guarantees you'll be riding the knee of that curve under any real-world variance in arrival rate, producing latency spikes even though "on paper" capacity matches demand.

</details>

## TL;DR

Back-of-envelope sizing is one repeatable chain: convert the requirement to a peak rate, multiply by a named per-unit cost, divide by a target utilization ceiling for headroom, divide by per-node capacity, round up — then cross-check the whole thing through a second, independent resource. The node count is disposable; the visible, named assumptions are what make the estimate trustworthy and correctable in real time, which is the entire point of doing this out loud in a design review instead of in a spreadsheet nobody else can see.
