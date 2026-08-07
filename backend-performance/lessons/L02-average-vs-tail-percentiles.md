# Lesson 2 — Reading an Average vs the Tail (p50, p95, p99)

> **The average is the income of a room with one billionaire in it**: it describes the math but erases the actual people, and in latency that erasure costs real users real pain.

**Tier:** Beginner  ·  **Lesson handle:** A computed p50/p95/p99 summary from recorded latencies, mean shown alongside to expose the gap, plus a one-paragraph note naming which percentile this service should be judged by and whether fan-out would amplify its tail.

---

## Intuition

Imagine a country where ninety-nine people earn thirty thousand dollars a year and one person earns three billion. The average income comes out to roughly thirty million — a number that describes nobody in the room. Every policy decision made using that average would be solving the wrong problem for the wrong person. The median, on the other hand, is thirty thousand, and it tells you something true about what it feels like to live in that economy.

Latency works exactly the same way. Suppose your API handles a hundred requests in a given second. Ninety-nine of them resolve in fifty milliseconds. One of them — maybe it hit a slow database replica, maybe a garbage-collection pause landed on it, maybe it was the first request after a cold cache eviction — takes five full seconds. The average latency across those hundred requests is just under one hundred milliseconds. That sounds fine. "Sub-hundred-millisecond average" is the kind of number that gets pasted into a status page and called healthy. But one real user sat there for five seconds watching a spinner, and the average just erased their experience entirely.

That user is not a statistical rounding error. They are a customer who might not come back. If your service handles a thousand requests per second, the "one in a hundred" case is happening ten times every second, constantly, to real people. The average told you everything was fine the whole time.

This is why engineers who care about performance learn to distrust averages and reach for percentiles instead. A percentile doesn't summarize the distribution into a single comfortable number — it describes the shape of it. It tells you: this is what the fast requests look like, this is where the unlucky minority lives, and this is the worst of the worst. Once you can read a percentile summary, you can see the suffering that was hidden.

---

## What's actually happening

### The mechanics of a percentile

A percentile answers a simple question: what is the value below which a given fraction of your samples fall?

Sort your latency samples from fastest to slowest. The p50 — the fiftieth percentile, also called the median — is the value right in the middle. Half of your requests are faster than it, half are slower. The p95 is the value at the ninety-fifth position: ninety-five percent of your requests are at or below it, and five percent are above it. The p99 is the value at the ninety-ninth position: ninety-nine percent are at or below it, and one percent are above it.

When you say "our p99 is eight hundred milliseconds," you are saying: one request in every hundred takes at least eight hundred milliseconds. Not "sometimes it's slow" and not "the average is eight hundred milliseconds" — you are making a precise, falsifiable statement about the experience of a specific fraction of your users.

That precision is what makes percentiles useful. You can set a target against them. You can compare today's p99 against yesterday's. You can draw a line and say "we are over budget" or "we are within spec." You cannot do any of those things with a vague sense that it felt slow this afternoon.

### Why the mean fails for latency

The mean is not a dishonest statistic in general. For symmetrical distributions — things that follow a normal bell curve — the mean and the median are close, and the mean is a perfectly good summary. But latency distributions are almost never symmetrical. They are right-skewed: there is a hard lower bound (the work takes some minimum time no matter what), a heavy cluster of fast responses, and then a long tail of occasional slow ones stretching far to the right.

In a right-skewed distribution, a small number of large values pulls the mean up and away from where most of the data lives. The longer and heavier the tail, the more the mean misrepresents the typical experience. For latency specifically, the tail is where the outliers live — the slow path triggered by a lock contention, the cache miss that went all the way to disk, the database query that hit a plan change. These are real events that happen at a predictable rate. The mean absorbs them and makes them invisible.

There is a second failure mode: the mean is mathematically sensitive to a changing tail in a nonlinear way. If your p99 doubles, your mean might barely budge, depending on how large the tail values are relative to the body. A graph of average latency over time can look completely flat while your p99 is quietly climbing. You would not know there was a problem until enough users complained to make it obvious.

### Reading a histogram

A histogram of latency puts time on the x-axis (broken into buckets, such as 0–10ms, 10–20ms, and so on) and count on the y-axis (how many requests landed in each bucket). The shape of the histogram tells you things a set of percentile numbers alone cannot.

A healthy latency distribution has a single, relatively tight body — most requests clustered around the median — and a tail that thins out quickly to the right. The body is where your p50 lives; the tail is where your p95 and p99 live. If the tail is thin and falls off sharply, your p99 is probably not far from your p95, which means the slow cases are not dramatically worse than the typical case.

A long, flat tail that extends far to the right is a warning sign. It means there is a class of requests that regularly takes much longer than the median — perhaps they're hitting a slow code path, a secondary database, or a lock. The p99 will be far above the p50, and users in that tail will have a qualitatively different experience from everyone else.

A bimodal or multimodal histogram — one that shows two or more distinct humps — tells you there are two or more fundamentally different code paths being measured together. Maybe authenticated and unauthenticated requests have different work to do. Maybe cached responses and cache-miss responses live in the same bucket. When you see multiple humps, your instinct should be to disaggregate: split the histogram into subgroups and understand each separately. A single p99 across two populations can be deeply misleading about both.

```mermaid
flowchart TD
    H[Look at the histogram shape] --> S1[Single tight body,<br/>tail thins out fast]
    H --> S2[Single body,<br/>long flat tail]
    H --> S3[Two or more<br/>distinct humps]
    S1 --> R1[p99 close to p95<br/>Healthy: slow cases aren't much worse]
    S2 --> R2[p99 far above p50<br/>Warning: investigate the slow code path]
    S3 --> R3[Mixed populations<br/>Disaggregate before trusting any single p99]
```

**A histogram's shape tells you what kind of bad it is — tight, long-tailed, or hiding two different populations — before you chase a fix.**

The key insight from histograms is that percentile numbers are samples from a shape. The shape has structure, and the structure tells you where to look. The numbers alone tell you how bad it is; the histogram tells you what kind of bad it is.

### The gap between mean and p99

One of the most useful quick reads on a latency distribution is simply the ratio between the mean and the p99. If your mean is fifty milliseconds and your p99 is fifty-five milliseconds, your distribution is tight: the slow cases are not dramatically worse than the fast ones. If your mean is fifty milliseconds and your p99 is eight hundred milliseconds, your distribution has a severe tail: the slow cases are sixteen times worse than the mean, and the mean is giving you almost no useful information about those users.

This gap is the number you should develop an instinct for. When you first pull latency numbers from a new service, computing mean/p50/p95/p99 together and immediately eyeballing the gap between the mean and the p99 will tell you more in five seconds than any amount of staring at a single average. A large gap means the tail is real, the tail is severe, and users in that tail are having a bad time that the summary metrics are not advertising.

### Why percentiles cannot be averaged across servers

This is a subtle but important trap. Suppose you have three servers and each one reports a p99 latency. You want a single p99 for the whole fleet. The wrong thing to do is average the three p99 values. The average of three p99s is not the p99 of the combined distribution.

Here is why. The p99 of server A represents the slowest one percent of that server's requests. The p99 of server B represents the slowest one percent of its requests. These slow requests may be at different absolute latencies, different rates, and they combine nonlinearly. The true p99 of the fleet is computed from the merged raw samples, not from the percentile summaries.

In practice this matters because monitoring systems that aggregate percentiles by averaging them give you a number that is plausible-looking but wrong. The correct approach is to either collect raw samples and compute fleet-wide percentiles, or use a data structure that supports mergeable approximate quantile estimation (histogram buckets designed for this purpose are widely supported in modern observability tools). When someone shows you a p99 that was averaged across instances, the right response is to ask how it was aggregated.

### Tail latency and fan-out: the surprising amplifier

Everything above applies to a single service making a single call. Fan-out makes the problem dramatically worse, and understanding fan-out is one of the most important things a beginner can internalize about tail latency.

Fan-out is what happens when one user-facing request triggers multiple downstream calls. A page load that queries a user service, a product catalog, a recommendations engine, and an inventory checker is fanning out to four backends. The page cannot render until all four respond. The user's wait time is not determined by the average of the four backend latencies — it is determined by the maximum. The page is done when the slowest backend finishes.

```mermaid
sequenceDiagram
    participant User
    participant Page as Page Service
    participant Auth
    participant Catalog
    participant Pricing

    User->>Page: Request page
    Page->>Auth: fan-out call
    Page->>Catalog: fan-out call
    Page->>Pricing: fan-out call
    Auth-->>Page: 10ms (fast)
    Pricing-->>Page: 15ms (fast)
    Catalog-->>Page: 500ms (its p99 case)
    Page-->>User: Response after 500ms — gated by the slowest child
```

**The user's wait is the max of the fan-out, not the average — one slow dependency's tail becomes everyone's tail.**

This changes the math in a striking way. Suppose each backend has a p99 of two hundred milliseconds — meaning one in a hundred requests to that backend takes at least two hundred milliseconds. If you fan out to four independent backends, the probability that at least one of them is in its slow one-percent is not one percent. It is closer to four percent, because you are taking four independent chances at hitting the tail. Fan out to ten backends and you are taking ten chances: a ten-percent chance that at least one backend is slow on any given page load. With fifty backends, it approaches certainty.

To put it more precisely: if each backend has a probability p of being fast (its requests finishing under the tail threshold), and you have n independent backends that must all complete, the probability that the whole request is fast is p raised to the n-th power. As n grows, this probability falls toward zero even for large values of p. The tail of the combined request is not determined by each dependency's tail probability — it is governed by the product, and products of numbers less than one get small fast.

The practical consequence: for a system with meaningful fan-out, you should be paying attention to the p99 (or even p99.9) of each dependency, not its median. An upstream service whose p50 is ten milliseconds and whose p99 is five hundred milliseconds looks like a fine fast service in the average. But if a client fans out to it ten times per page, that five-hundred-millisecond tail will affect a meaningful fraction of pages. The dependency's median is nearly irrelevant; its tail is what governs you.

This also explains why optimizing the median is often the wrong target. If you manage to halve the p50 of a backend service, the users who are already in the fast ninety-ninth percentile experience a modest improvement. The one percent of users sitting in the tail — the ones who are actually having a bad time — may feel nothing at all if the optimization did not touch the slow code path. And if that service is used with fan-out, the page-level p99 may not move at all. You moved the number that looked good without moving the number that mattered.

The tail is where the anger lives. The tail is where the SLO violations are. The tail is what your on-call engineer wakes up to. Training your eye to look past the median and directly at the p95 and p99 is one of the most valuable habits a performance-conscious engineer can build.

---

## The workflow (copy this)

Follow these steps every time you need to understand the latency of a system or a code path.

**Step 1: Collect raw latency samples, not pre-computed averages.**

You need the individual measurements. Timestamps, request IDs, durations in milliseconds — all of them, as a list. Pre-averaged numbers or pre-bucketed summaries are better than nothing, but they lose information you may need later. If your instrumentation is only giving you averages, that is a problem to fix before the performance work can be done properly. Aim for a sample of at least a few hundred requests; a few thousand is better if you want a reliable p99.

**Step 2: Compute the full summary: count, mean, p50, p95, p99, and max.**

Sort your samples. Find the values at the fiftieth, ninety-fifth, and ninety-ninth positions. Compute the arithmetic mean. Note the maximum. Write all six numbers down together. This is your baseline.

**Step 3: Look at the gap between the mean and the p99.**

Is the mean close to the p50? Is the p99 far from the p95? A tight distribution (mean ≈ p50, p99 not far from p95) means the slow cases are not dramatically worse than the typical case. A wide distribution (mean pulled above p50, p99 far above p95) means the tail is real and severe.

**Step 4: Name the percentile this service should be judged by.**

Not every service needs to optimize to p99. A background batch job might be appropriately judged by its median. A user-facing API that is directly in the critical path of a page render should probably be judged by p99. A service called with fan-out from many places might need to be judged by p99.9. Write down which percentile is the right one for this service and why. This is a decision that should be made explicitly, not left vague.

**Step 5: Reason about fan-out amplification.**

Does this service get called by a client that fans out to multiple things? Does this service itself fan out to multiple backends? If so, name the fan-out degree and reason qualitatively about what each dependency's tail does to the parent. A rough mental model: if there are N independent dependencies each with a one-percent tail probability, the parent request has roughly an N-percent chance of hitting at least one slow dependency. For high fan-out, shift your attention from p99 to p99.9 or beyond.

```mermaid
flowchart TD
    A[Step 1: Collect raw latency samples] --> B[Step 2: Compute count, mean, p50, p95, p99, max]
    B --> C{Step 3: Mean-to-p99 gap?}
    C -->|Tight: mean≈p50, p99≈p95| D[Slow cases aren't much worse than typical]
    C -->|Wide: p99 far above p95| E[Tail is real and severe]
    D --> F[Step 4: Name the percentile<br/>this service is judged by]
    E --> F
    F --> G{Step 5: Does it fan out<br/>to N dependencies?}
    G -->|Yes| H[Reason about compound tail:<br/>~N% chance of hitting a slow dependency]
    G -->|No| I[Judge the service on its own percentile alone]
```

**The workflow is a funnel: raw samples become a summary, the mean-p99 gap tells you if the tail is real, and fan-out tells you how far that tail reaches.**

---

## Produce the artifact

This is the output you should be able to produce after any latency investigation:

```
=== Latency Distribution Report ===

Service / endpoint:  [name the service and endpoint or code path measured]
Environment:         [production / staging / load test]
Sample window:       [time range, e.g., "2025-06-14 14:00–15:00 UTC"]
Sample count:        [N requests]

--- Raw Summary ---
Mean:    [X ms]
p50:     [X ms]   (median; typical user experience)
p95:     [X ms]   (95 in 100 users are at or below this)
p99:     [X ms]   (99 in 100 users are at or below this)
Max:     [X ms]   (worst single request in the sample)

Mean-to-p99 gap:  [X ms  /  Xx multiple]
p95-to-p99 gap:   [X ms  /  Xx multiple]

--- Which Percentile This Service Is Judged By ---

[One paragraph, e.g.:

"This service is a synchronous user-facing API called on every page load. A slow
response directly delays the user. We therefore hold it to its p99, not its mean
or median. Our current SLO target is p99 under 300ms. The current p99 of 640ms
means we are over budget by 2.1x and the tail is the priority, not the body of the
distribution.

Fan-out note: this endpoint calls three downstream services (auth, catalog, pricing).
With three independent calls, a one-percent tail on any individual service translates
to roughly a three-percent chance of a slow page. The slowest of the three (catalog,
p99 ≈ 500ms) is the governing dependency and should be addressed first."]
```

Fill this template out for the system you are investigating. The act of writing the "which percentile and why" paragraph forces you to think explicitly about the contract the service has with its users and where the tail actually comes from. It converts a set of numbers into a judgment.

---

## Pitfalls

**Pitfall 1: Reporting only the average in dashboards and status pages.**
The tell: your monitoring graphs show a single "average latency" line that looks smooth and healthy, and performance complaints from users feel mysterious. The fix: always display at least p50, p95, and p99 together. The average can stay for context but should never be the primary metric. If your dashboarding system only supports averages, that is a tooling gap to address.

**Pitfall 2: Averaging percentiles across instances.**
The tell: you have a fleet of N servers and your monitoring reports "p99 latency" as the mean of each server's reported p99. The number looks reasonable but does not match what users experience. The fix: aggregate raw histograms or use a mergeable approximate quantile structure. Most modern observability systems (Prometheus with histogram metrics, Datadog, Honeycomb, and others) handle this correctly if you use the right metric type. If you are hand-rolling aggregation, never average p-values — merge the underlying data.

**Pitfall 3: Ignoring fan-out when reasoning about tail impact.**
The tell: you benchmark a dependency in isolation, see that its p99 is fine, and are surprised when the parent service has a severe p99. The fix: whenever a service fans out to N dependencies, reason explicitly about compound tail probability. The tail of the parent is not governed by the median of the children — it is governed by the tail of the slowest child, multiplied by the number of children. A dependency with a two-percent slow tail that is called ten times per request will make roughly eighteen percent of parent requests slow.

**Pitfall 4: Trusting a p99 computed from too few samples.**
The tell: you ran a quick test, got a hundred requests, and the p99 looks fine. A p99 from one hundred samples is just the single slowest request in that sample. One data point is not a reliable estimate of the tail. If the slow code path only triggers under specific conditions (particular input size, particular time of day, particular memory pressure), it may not appear in a small sample at all, and you have a false sense of safety. The fix: for reliable tail estimates, aim for at least a thousand samples for p99, and ten thousand for p99.9. If the slow path is rate-limited or condition-dependent, explicitly reproduce the condition rather than running a generic load.

**Pitfall 5: Confusing "the p99 slowest request" with "one in a hundred requests."**
The tell: someone says "our p99 is eight hundred milliseconds, but we only saw three requests that slow in a sample of three hundred, so it's not really a problem." Three out of three hundred is exactly one percent — that is not a reassurance, that is a confirmation. At a thousand requests per second, one percent means ten slow requests every second, six hundred per minute. The fix: always translate percentile fractions into absolute counts at your actual traffic volume. "One in a hundred" sounds rare in isolation; multiplied by real traffic it often describes a constant stream of real-user pain.

**Pitfall 6: Optimizing the median when the SLO is written against p99.**
The tell: your team ships an optimization that reduces the mean and p50 noticeably, declares the performance problem solved, and the on-call situation does not improve. The fix: before starting any optimization work, name the metric the optimization needs to move. If the SLO is p99 under three hundred milliseconds and the p99 is at six hundred milliseconds, your success criterion is "move p99 below three hundred milliseconds." Improvements to p50 that do not touch the slow code path do not count, no matter how good they look on a median graph.

---

## Terms used

- **Average (mean):** The sum of all latency samples divided by the count of samples. Misleading for latency distributions because a small number of large outliers pull it far above the value that describes the typical user's experience.

- **Percentile:** A value below which a given fraction of samples fall. The honest way to summarize a latency distribution, because it describes the experience of specific fractions of your users rather than collapsing the distribution into a single number.

- **p50 (median):** The latency at the fiftieth percentile — half of requests are faster, half are slower. Describes the typical user experience.

- **p95:** The latency at the ninety-fifth percentile — ninety-five percent of requests are at or below this value. Begins to describe the unlucky tail.

- **p99:** The latency at the ninety-ninth percentile — ninety-nine percent of requests are at or below this value. "p99 is eight hundred milliseconds" means one request in every hundred takes at least eight hundred milliseconds.

- **Latency distribution:** The full spread of how long requests take, not a single number. Has a shape — a body where most requests cluster and a tail where the slow ones live — that a single number cannot capture.

- **Histogram:** A chart that counts how many requests landed in each latency bucket. Reveals the shape of the distribution, including whether it has a single hump (one code path) or multiple humps (multiple distinct code paths), and how heavy the tail is.

- **Tail latency:** The slow end of the distribution — the p95, p99, and beyond. Where user frustration lives and where SLO violations originate. Often caused by a distinct, less-frequent code path that does not affect the median at all.

- **Fan-out:** When one user-facing request triggers multiple downstream calls. The parent request cannot complete until the slowest child returns, so the parent's latency is governed by each dependency's tail, not its median, and the tails compound with the number of dependencies.

---

## Going deeper

**Read:** Once you can describe where the latency is bad — which percentile, how severe, which dependencies are likely contributors — the natural next question is what kind of slowness it is. There are two fundamentally different flavors, and the fix for each is the opposite of the other.

**Practice:** Take any service you have access to and pull at least a thousand raw latency samples. Compute the six-number summary in a spreadsheet or at the command line. Write the one-paragraph "which percentile and why" note. Then look at the p99-to-mean gap and ask: if this service is called with fan-out from somewhere, what does that gap do to the parent?

**Bridge to Rung 3:** You now know how to read the shape of a latency distribution honestly. You know which requests are suffering and roughly how often. But you do not yet know why those requests are slow. Rung 3 — CPU-bound vs I/O-bound — gives you the diagnostic framework to answer that question. It turns out that two slow requests can look identical in a percentile report but require completely opposite fixes: one needs less work done, and the other needs the work to be overlapped with waiting. The tool for telling them apart is the ratio of wall-clock time to CPU time, and that is exactly what the next lesson covers.
