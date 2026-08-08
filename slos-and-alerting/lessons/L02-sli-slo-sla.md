# L02 — SLI, SLO, SLA: Three Words That Are Not Synonyms

> **The vocabulary problem**: Every reliability conversation collapses into noise when these three terms are used interchangeably — fix the definitions and the rest of the discipline snaps into place.

**Tier:** Beginner  ·  **Lesson handle:** All three written for the same dimension of one service — the SLI measurement, the internal SLO target + window, the looser external SLA + consequence.

---

## Intuition

Picture an apartment in the middle of winter.

On the wall there is a thermometer. It shows 68 °F right now. That reading is a fact — it is whatever the air in that room actually is at this moment. You did not choose it. You cannot negotiate it. It simply reports the physical state of the world. That thermometer reading is your **SLI**: a Service Level Indicator. It is a measurement, not a decision.

Across the room sits a thermostat. You have it set to 70 °F. That setting is a decision you made. You could have set it to 65 or 72. You weighed your comfort against your electricity bill and landed on 70. If the thermometer reads 68, you know the system is underperforming against your target — but you have not hit a crisis yet; the heat will kick on. That thermostat setting is your **SLO**: a Service Level Objective. It is a chosen internal target for the indicator, over some window of time.

Now open the lease you signed before moving in. Buried in section 7 it says: "Landlord guarantees the unit will remain above 65 °F during heating season. If the temperature drops below 65 °F for more than four consecutive hours, tenant is entitled to a pro-rated rent reduction for each affected day." That clause is your **SLA**: a Service Level Agreement. It is a contract between two parties, with named consequences if it is violated.

Notice three things about how these three objects relate to each other.

First, they are measuring the same thing — air temperature in the apartment — but they are entirely different kinds of object. The thermometer reading is a fact. The thermostat setting is a personal decision. The lease clause is a legal commitment.

Second, the SLA threshold (65 °F) sits below the SLO target (70 °F). That gap is not an accident. If you set your thermostat to exactly 65 — the minimum the lease requires — then any momentary dip in heating performance would simultaneously miss your personal comfort goal and breach a legal contract. You would have no warning, no buffer, no time to call maintenance before owing your tenant a rent credit. The five-degree gap between 70 and 65 is headroom. It is the space in which things can go wrong without consequences becoming financial or legal.

Third, notice what happens if the landlord never set a thermostat at all and just hoped the furnace would keep the apartment above 65. When the tenant calls to complain the place is 62 °F, the landlord has no early-warning system — they only find out about the problem at the moment the contract has already been breached. That is the trap of an SLA with no SLO behind it.

Hold this apartment picture in your head. Everything in this lesson is just that picture translated into software.

---

## What's actually happening

### The SLI: a fact about your system

A Service Level Indicator is a ratio (or a measurement) that captures how well your service is behaving right now, or over some recent window. The most important word in that sentence is "measured." An SLI is not what you want, not what you promised — it is what the system is actually doing, as reported by your monitoring infrastructure.

The most common SLI shape is a ratio of good events to valid events:

```
SLI = (count of good events) / (count of valid events)
```

For availability, a "good event" might be an HTTP request that received a response with a status code below 500. A "valid event" is any HTTP request at all (perhaps excluding health checks and synthetic probes). If you received 9,800 good responses out of 10,000 valid requests in the last hour, your availability SLI for that hour is 98%.

For latency, the SLI might be expressed as a percentile: "the 99th-percentile response time of valid requests." If your p99 latency is 320 ms right now, that is your SLI. It is a measurement, not a target.

A few properties that make an SLI a good SLI:

**It reflects the user's experience.** If users would notice a degradation, the SLI should move. If users would not notice, the SLI probably should not be the primary measurement. A CPU utilization metric by itself is not a great SLI — a user does not directly experience CPU. But if high CPU causes slow responses that users experience, latency or error rate are better SLI choices.

**It is measurable and reproducible.** Two engineers, given the same raw event data and the same SLI definition, should compute the same number. This means the definition needs to be explicit: what counts as a valid event? What counts as a good event? What vantage point is the measurement taken from? (Your load balancer logs? Your client-side instrumentation? A synthetic probe from a third-party region?)

**It is a single number (or a small set of numbers).** The point of an SLI is to compress the health of a service dimension into something humans can reason about. A dashboard with 200 metrics is not an SLI — it is a pile of signals. An SLI is the distillation.

The most common types of SLI are availability (good / total), latency (percentile of response time), correctness (fraction of responses that give the right answer), freshness (how recently data was updated), throughput (rate of successful operations), and durability (fraction of stored data still retrievable). Each type answers a different question a user might ask: "Did it respond? Was it fast? Was it right? Was it current? Could it handle my load? Is my data still there?"

At this rung, you do not need to worry about the craft of writing a precise SLI (that is rung 3). For now, what matters is that the SLI is the measurement layer — a fact, not a decision.

### The SLO: a target you chose

A Service Level Objective is an internal decision about where you want your SLI to land over a defined window of time.

The crucial word is "internal." An SLO is not a promise to a customer. It is a commitment to yourselves — the engineering team, the product team, the business — about the standard you are holding yourselves to. Nobody sues you for missing an SLO. There is no credit to issue. There is no contract clause. The SLO is the thermostat setting on the inside of the apartment.

An SLO has three components: a target, a measurement window, and the SLI it applies to.

- **Target**: the threshold the SLI must meet. "99.5% of requests must receive a good response." "p99 latency must be below 400 ms."
- **Window**: the period over which the measurement is taken. "Over any rolling 30-day period." "In a given calendar month."
- **SLI**: the specific measurement being bounded. You need both the numerator and denominator specified precisely — vagueness here leads to disagreements later.

A complete SLO might read: "Over any rolling 28-day window, at least 99.5% of valid HTTP requests to the checkout API must receive a response with a non-5xx status code within 2 seconds."

Notice that an SLO is always slightly aspirational but must be grounded in reality. If your service actually delivers 97% availability today and you write an SLO of 99.9%, you have not improved your reliability — you have just guaranteed that you will be in constant violation of your own internal target. The right SLO starts by measuring your SLI over several months of history to understand your realistic baseline, and then setting a target that is slightly better than your natural performance, anchored to what the business and users actually need.

Because the SLO is internal, it is also adjustable. If you discover the target is set too tight (you are burning engineering attention on incidents that users do not care about) or too loose (users are noticing degradations that the SLO does not catch), you can revise it. SLOs should be living decisions, not permanent tablets.

One more thing: the window matters more than most people initially appreciate. A monthly calendar window means that all your SLO budget resets on the first of the month. A rolling 30-day window means the budget is always measured against the last 30 days, which is smoother and harder to game. The choice has real behavioral consequences — more on that at rung 4.

### The SLA: a contract with consequences

A Service Level Agreement is a commitment made to an external party — typically a paying customer or class of customers — that carries named consequences if violated.

The consequences are what make an SLA fundamentally different from an SLO. Breaking an SLO might trigger an internal discussion, a postmortem, or a decision to pause feature work. Breaking an SLA might trigger a service credit to a customer's account, a refund, a financial penalty, a breach-of-contract claim, or the right to terminate a subscription. The stakes are categorically different.

SLAs are almost always negotiated or published by business and legal teams, not purely by engineers. Engineers provide input — "here is what we can reliably deliver given our current architecture" — but the final document involves commercial terms, legal language, and commitments that go beyond a technical target. This is why engineers who have never read an SLA sometimes think they are just "a stricter SLO." They are not. They are a different kind of object entirely.

Most SLAs are set on a small number of highly visible dimensions: availability (the one customers most often ask about), sometimes latency for performance-sensitive products, sometimes support response time. They are typically expressed in "nines" — 99%, 99.5%, 99.9%, 99.95% — and the difference between, say, 99.9% and 99.99% is not just a marketing number. At a monthly scale, 99.9% allows roughly 43 minutes of downtime; 99.99% allows roughly 4 minutes. These differences translate directly into engineering investment.

**Not every service has an SLA.** Internal services — the authentication microservice that your own payment team calls, the data pipeline that your own analytics team reads from — typically operate under SLIs and SLOs but have no external contract attached. This is entirely correct. SLAs make sense when a paying customer is relying on a commitment and has the leverage to enforce it. Internal teams usually work out reliability expectations informally or through internal SLOs, not legal agreements.

### The ordering: measure, aim, promise

The natural sequence is:

1. **Measure the SLI.** Before you can set any target, you need to know what your system is actually doing. Run monitoring for several weeks. Look at the distribution. Understand your baseline.

2. **Aim at the SLO.** With measured data in hand, choose a target that is slightly above your natural performance and anchored to what users actually need. Write the window. Communicate it internally. Start tracking error budget.

3. **Promise the SLA below the SLO.** Once you have operated against the SLO for a while and have confidence in your ability to hit it, you can make a looser external promise. The SLA target must be below the SLO target, leaving a meaningful buffer.

This ordering matters. Teams that skip step one and jump straight to promising an SLA are writing checks the infrastructure has not proven it can cash. Teams that set an SLO before measuring their baseline often set it wrong and spend months either in perpetual violation or blissfully unaware that their service is quietly degrading.

```mermaid
sequenceDiagram
    participant Team as Engineering Team
    participant SLI as SLI Measurement
    participant SLO as SLO Target
    participant SLA as SLA Contract

    Team->>SLI: instrument and measure for 4-8 weeks
    SLI-->>Team: baseline settles at 99.92%
    Team->>SLO: set target 99.9% over rolling 28 days
    Team->>SLA: promise 99.0%, well below the SLO
    Note over SLO,SLA: gap is headroom<br/>a bad week burns the SLO<br/>long before it breaches the SLA
```

*Measure first, aim second, promise last — each step is grounded in the one before it.*

### Why SLA must be looser than SLO: the headroom argument

This point deserves its own explanation because it surprises people when they first encounter it.

Suppose your availability SLO is 99.9% over a rolling 30-day window. That means you are allowed roughly 43 minutes of bad responses per month before you breach the SLO. Now suppose you set your SLA at exactly 99.9% as well.

The problem: the moment you have a bad week — a botched deployment, a database failover that took longer than expected, a dependency outage that was entirely outside your control — you will burn through your error budget, miss your SLO, and simultaneously breach your SLA contract. You have no warning layer. The first signal you get that something has gone wrong financially and legally is the moment you are already in breach.

If instead your SLA is set at 99.5%, you have built in 40 basis points of headroom. You can miss your SLO — badly — on a rough month and still honor your external commitment. That headroom also gives your legal and customer success teams time to act: proactively communicating with affected customers, offering goodwill credits before the formal breach trigger, managing the relationship rather than reacting to a contract violation.

The gap between the SLO and the SLA is not laziness or dishonesty with customers. It is engineering prudence. It acknowledges that real systems have bad weeks, that dependencies fail, that you cannot predict every outage. The headroom is the system absorbing realistic variance while the contract remains intact.

How much headroom? There is no universal rule. A common starting point is to look at the worst month of SLI data you have measured, and set the SLA below that historical worst-case, with some additional margin. If your worst recorded month was 99.3% availability, setting an SLA of 99.0% gives you comfortable room. If you have never seen availability drop below 99.8%, a 99.5% SLA might be appropriate.

### The trap: an SLA with no SLO behind it

This is the single most common mistake teams make when they first encounter SLAs.

Marketing or sales commits to an availability SLA in a customer contract — "we guarantee 99.9% uptime" — without any internal SLO, monitoring, or error budget machinery behind it. The engineering team has no idea the SLA exists, or knows it exists but has no systematic way to track whether they are on track to meet it.

The result: the first time a customer asks for a credit under the SLA, the engineering team scrambles to reconstruct uptime from logs, realizes they cannot agree on what "uptime" means in the context of the contract, and either disputes the customer's calculation or quietly issues a credit to make the problem go away. The SLA has become a liability with no corresponding internal discipline.

The correct posture is: the SLO is the mechanism that makes the SLA achievable. The SLO's error budget is the early warning system. When the error budget starts running low, the team is alerted before the SLA is at risk. The SLO is the thermostat; the SLA is the lease clause. You need both, in that order.

---

## The workflow (copy this)

This workflow walks you through producing the three-line artifact — one SLI, one SLO, one SLA — for a single dimension of a single service. Work through it top to bottom.

**Step 1: Name the service and the dimension.**

Pick one service (a specific API, a pipeline, an application) and one dimension of reliability that matters to a user of that service. Resist the urge to do all dimensions at once. Focus.

Examples of dimensions: availability of the checkout API, latency of the search endpoint, freshness of the product catalog sync, durability of uploaded files.

Write it down: "Service: ____. Dimension: ____."

**Step 2: Write the SLI.**

The SLI is a ratio (or a percentile) of good events over valid events. You need to specify:

- What counts as a valid event? (All non-health-check requests? All write operations? All scheduled sync runs?)
- What makes an event "good"? (Non-5xx response within 2 seconds? Sync completed within the last 15 minutes? All bytes stored and retrievable?)
- What is the measurement vantage point? (Load balancer logs? Server-side metrics? Client instrumentation?)
- If using percentile: which percentile?

Write it as a sentence: "SLI: the fraction of [valid events] that were [good], measured at [vantage point]."

At this stage you do not need to know the number — you are writing the formula, not reporting today's value. (You will measure the actual value after you instrument this properly, which is rung 3's work.)

**Step 3: Measure your baseline.**

Before choosing an SLO target, look at your SLI over recent history — ideally the last 90 days, minimum 30. What has your actual measurement been? What is the best month? The worst month? The typical month?

If you do not have this data yet, note that gap. You cannot responsibly set a target without measurement. (In an emergency, make your best estimate and flag it as provisional.)

**Step 4: Write the SLO.**

Armed with your baseline, choose:

- A target: slightly above your natural performance, anchored to what users actually need. Write it as a threshold: "at least X%," "below Y ms."
- A window: rolling 28 days or 30 days is common for most web services. Calendar month is simpler to explain but resets abruptly.

Write it: "SLO: [SLI] must be [target] over a [rolling 28-day / calendar monthly] window."

**Step 5: Set the SLA (if applicable).**

Ask: does an external customer have a contract that should include a reliability commitment for this service? If not, stop here — internal services often have no SLA and that is correct.

If yes:
- Look at your historical SLI and find a threshold meaningfully below your SLO target.
- Define the consequence: service credits, refund percentage, termination rights — this is typically worked out with legal and commercial teams, not by engineers alone.
- Write it: "SLA: [SLI] will be at least [lower threshold] in each [calendar month / rolling period]. If not met: [consequence]."

The SLA threshold must be below the SLO target. If they are equal or the SLA is tighter, revise one of them.

**Step 6: Sanity-check the three together.**

Read all three aloud in sequence:
- "We measure reliability as [SLI]."
- "We aim for [SLO target] internally — if we miss this, we know before it becomes a customer problem."
- "We promise customers [SLA target] — we only breach this after we have already missed our own SLO."

Does the SLA give you meaningful headroom relative to the SLO? If not, adjust. Does the SLO feel achievable given your baseline? If not, adjust the target or invest in reliability work before committing.

---

## Produce the artifact

Here is the three-line artifact template. Fill in the brackets for your service.

```
Service:   [Name of service, e.g. "Checkout API"]
Dimension: [Reliability property, e.g. "Availability"]

SLI:  The fraction of valid HTTP requests to [service/endpoint] that receive
      a non-5xx response within [latency threshold], measured at [vantage point,
      e.g. "the load balancer"], excluding [excluded events, e.g. "health checks
      and requests during declared maintenance windows"].

SLO:  At least [target, e.g. "99.5%"] of valid requests must meet the SLI
      definition over any rolling 28-day window.
      (Baseline: [measured value] avg; worst recorded month: [measured value].)

SLA:  [Service name] will achieve at least [lower target, e.g. "99.0%"] availability
      in each calendar month. If this threshold is not met, customers are entitled
      to [consequence, e.g. "a service credit equal to 10% of monthly fees for
      each 0.1% below the threshold, up to 30% of monthly fees"].
      (Headroom vs SLO: [SLO target] − [SLA target] = [difference] percentage points.)
```

A filled-in example for a fictional checkout service:

```
Service:   Checkout API
Dimension: Availability

SLI:  The fraction of valid HTTP requests to the /checkout endpoint that receive
      a non-5xx HTTP response within 3 seconds, measured at the application load
      balancer, excluding requests made during declared maintenance windows and
      synthetic health-check probes.

SLO:  At least 99.5% of valid requests must meet the SLI definition over any
      rolling 28-day window.
      (Baseline: 99.7% avg; worst recorded month: 99.3%.)

SLA:  The Checkout API will achieve at least 99.0% availability in each calendar
      month. If this threshold is not met, customers are entitled to a service
      credit equal to 10% of monthly fees for each full 0.1% below the threshold,
      up to a maximum of 30% of that month's fees.
      (Headroom vs SLO: 99.5% − 99.0% = 0.5 percentage points.)
```

Notice in this example: the SLO target (99.5%) sits above the historical worst month (99.3%), meaning the team is committing to doing slightly better than their worst self without pretending to be perfect. The SLA target (99.0%) is comfortably below the worst recorded month, meaning even a historically bad period would not breach the contract. The headroom (0.5 percentage points) is not enormous, but it is enough that routine bad weeks do not immediately become contractual crises.

For latency, the same structure applies, with the SLI expressed as a percentile and the target as a time threshold:

```
Service:   Search API
Dimension: Latency

SLI:  The 99th-percentile response time of valid search requests to /search,
      measured at the load balancer, excluding requests during declared
      maintenance windows.

SLO:  p99 latency must be below 500 ms over any rolling 28-day window.
      (Baseline: p99 ~320 ms avg; worst recorded month: p99 ~480 ms.)

SLA:  p99 latency for search requests will remain below 800 ms in each calendar
      month. If not met, affected customers are entitled to a service credit
      of 5% of monthly fees for each affected day.
      (Headroom vs SLO: SLA threshold is 60% above SLO target.)
```

---

## Pitfalls

**Pitfall 1: Using the three terms interchangeably.**
The tell: your team uses "SLA" to mean "our reliability target," then later uses "SLO" to mean "what we promised customers," then uses "SLI" in a sentence that sounds more like a target than a measurement. Every conversation requires renegotiating what the words mean.
Fix: establish a shared glossary at the start of any reliability work. When someone says "we need to improve our SLA," ask them which of the three they mean. Redirect to the precise term. This feels pedantic for about two weeks; after that, the conversations get materially faster.

**Pitfall 2: Setting the SLA equal to the SLO.**
The tell: the reliability commitment you promise customers is exactly the same number as the internal target you are aiming for. There is no buffer, no warning layer.
Fix: the SLA must be meaningfully below the SLO. If you feel that customers "deserve" the higher number, reconsider — customers deserve reliable service, not a tighter contract that you will breach more often. A service that consistently delivers 99.7% against a 99.5% SLO is more valuable than one that struggles at 99.3% against a 99.5% SLA. The gap is not dishonesty; it is engineering honesty about variance.

**Pitfall 3: Promising an SLA with no SLO behind it.**
The tell: your sales or legal team has included a reliability clause in customer contracts, but the engineering team has no monitoring target, no error budget, and no process that would alert them if the service were heading toward a breach.
Fix: before any SLA goes into a customer contract, the engineering team needs an SLO and the tooling to track it. The SLA is the output of a reliability program, not the start of one. If you are already in this situation, build the SLO machinery immediately — you are flying blind over an obligation.

**Pitfall 4: Treating the SLA as the goal.**
The tell: engineers say things like "we just need to stay above 99.9%" where 99.9% is the SLA threshold. No one is aiming for or tracking the SLO, which sits above it. The internal target is invisible.
Fix: the SLA is the floor you must not fall through, not the ceiling you are trying to reach. The SLO is the actual engineering goal. If the team is only looking at the SLA threshold, they will trend toward just barely meeting it, which means they are chronically close to contractual breach. Aim at the SLO; use the SLA as a backstop.

**Pitfall 5: Copying a competitor's nines without measuring your own baseline.**
The tell: "Competitor X offers 99.99% availability, so we should too." The team sets an SLO (or worse, an SLA) at 99.99% without any data on what their actual service delivers.
Fix: your SLO and SLA must be grounded in measured reality, not competitive positioning. If your service actually delivers 99.6% availability, you cannot bolt on a 99.99% commitment without massive infrastructure investment. Start by measuring your SLI for a meaningful period, then set targets that your system can actually hit, then invest to close any gap between what you can deliver and what the market expects.

**Pitfall 6: Having an SLI with no explicit exclusions.**
The tell: your availability SLI formula is "fraction of requests that got a good response," but no one has specified whether health checks, synthetic probes, requests during planned maintenance, and requests to deprecated endpoints are included. Two engineers compute different numbers from the same raw data.
Fix: every SLI definition must include explicit exclusions. This is foundational for the SLI to be useful as the basis for an SLO or SLA. (Writing a precise SLI is the subject of rung 3 — but even at rung 2, note the gap and plan to close it.)

---

## Terms used

- **Service Level Indicator (SLI):** A quantitative measurement of some aspect of your service's behavior — typically a ratio of good events to valid events, or a percentile of a measured quantity. It is a fact about what the system is actually doing, not a target.

- **Service Level Objective (SLO):** An internal target for an SLI over a defined measurement window. It is a decision made by the engineering team (often with product and business input) about the standard the service should meet. Missing an SLO triggers internal processes; it has no direct contractual consequence.

- **Service Level Agreement (SLA):** An external contract between a service provider and a customer specifying a reliability commitment and the consequences if that commitment is not met. Consequences typically include service credits, refunds, or other remedies. SLAs are usually set at a lower threshold than the corresponding SLO.

- **Availability SLI:** An SLI that measures the fraction of valid requests that received a successful (good) response, typically within some latency threshold.

- **Latency SLI:** An SLI that measures how quickly the service responded, typically expressed as a percentile (p99, p99.9) of response times for valid requests.

- **Good events:** Requests or operations that met all success criteria — the numerator of an SLI ratio.

- **Valid events:** Requests or operations that should be counted when measuring the SLI — the denominator. Explicitly excludes events that are not meaningful measures of user experience (health checks, synthetic probes, requests during maintenance windows).

- **SLO target:** The threshold an SLI must meet to satisfy the SLO — for example, "at least 99.5%" for an availability SLI.

- **Measured baseline:** The historical record of what an SLI has actually measured over a meaningful period (typically 30–90 days). A responsible SLO target is anchored to the measured baseline.

- **Measurement window:** The period over which an SLO is evaluated — for example, "any rolling 28-day period" or "each calendar month."

- **Rolling window:** A measurement window that is always evaluated against the last N days from today, sliding forward continuously. Smoother than a calendar window; harder to game.

- **Calendar window:** A measurement window that resets at the beginning of each calendar month (or quarter). Simpler to explain; resets abruptly, which can create perverse incentives at month boundaries.

- **Reliability as a product feature:** The framing that reliability — like latency, throughput, or correctness — is a dimension of product quality that users experience and that deserves the same deliberate attention as features.

- **Number of nines:** A shorthand for availability targets: 99% = "two nines," 99.9% = "three nines," 99.99% = "four nines." The jump from three to four nines reduces allowed downtime per month from roughly 43 minutes to roughly 4 minutes.

- **Error budget:** The amount of unreliability the SLO allows over a measurement window — the complement of the SLO target. If availability must be 99.5%, then 0.5% of events may be bad. (Introduced at rung 5.)

- **Measurement vantage point:** The location in your system from which the SLI measurement is taken — load balancer, server process, client SDK, third-party synthetic probe. Different vantage points can yield different numbers for the same underlying service behavior.

---

## Going deeper

**Read:**
There is no shortage of material on SLIs, SLOs, and SLAs, but be selective. The most grounded treatment comes from teams that have operated at scale and written honestly about failure. The Google SRE book (freely available online) gives the canonical treatment; chapters on service level objectives are worth reading slowly. The follow-up Workbook is more practical and has concrete worked examples for writing SLIs. Reading either without also reading your own service's monitoring data is only half useful — the value comes from applying the concepts to your own system while they are fresh.

**Practice:**
Take a service you currently operate. Even if you have no formal SLO or SLA, you have some implicit sense of when it is "working" and when it is "broken." Try to write that sense down as an SLI: what exactly are you measuring, and what makes an event good versus bad? Then write a three-line artifact using the template in this lesson. Do not worry about whether the numbers are right yet — the goal at this stage is to practice making implicit assumptions explicit.

**Bridge to Rung 3:**
You now have a working mental model of what an SLI, SLO, and SLA are and how they relate. The next weakness you have is probably this: the SLI definition you wrote is likely ambiguous in ways you have not noticed yet. What counts as a valid event — exactly? When a request times out at the client before the server responds, is that a bad event or an excluded event? What if a downstream dependency was the one that failed? What does "good" mean for a write operation that partially succeeded?

Rung 3 is about writing an SLI precisely enough that two engineers, given the same raw event data, compute the same number independently. It covers percentile vs mean, health-check exclusions, measurement vantage point, and how to handle edge cases. Until your SLI definition passes that two-engineer test, your SLO and SLA are built on sand.
