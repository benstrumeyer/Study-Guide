# Exposure & Instrumentation

> Assignment is not exposure; client vs server-side decisioning, the flicker problem, and the event-quality defects that manufacture fake results.

**Tier:** Beginner  ·  **Lesson handle:** Trace one real user through your own product's experiment pipeline, on paper, from "hashed into treatment" to "logged as exposed" to "counted in the metric" — and name every point where they could fall out without anyone noticing.

---

## Intuition

Imagine a pharmaceutical trial where the pills are correctly, randomly assigned — half the patients get the real drug, half get the sugar pill, and the assignment was a fair coin flip in every way Rung 2 cares about. But now imagine the actual delivery is sloppy. Some patients are handed the pill bottle but never open it. Some open it, but the pill dissolves before they swallow it because it was left in a hot car. Some swallow it, but a nurse's clipboard records the wrong patient's dose because two clipboards got shuffled at the front desk. At the end of the trial, you compare "everyone assigned the real drug" against "everyone assigned the sugar pill" — but a meaningful chunk of the "real drug" group never actually got a working dose into their bloodstream, and a meaningful chunk of what you're calling "the drug's effect" is being measured on people who, biologically, are indistinguishable from the placebo group. The randomisation was perfect. The trial is still garbage, because randomisation only guarantees a fair *assignment*, not a fair *delivery*.

This is the exact gap this lesson lives in. Rung 2 built a coin flip you can trust: given a stable ID and a seed, the hash always lands the same user in the same bucket, and that bucket is statistically independent of everything about the user. That's real, and it's necessary. But a bucket is just a number sitting in a computation. It becomes an experiment only when the user's actual, lived experience changes to match that number — when the treatment code path actually runs, the new button actually renders, the new algorithm actually ranks their feed — *and* when a system somewhere writes down, reliably, "this specific user, at this specific moment, was exposed to this specific variation." Skip either half of that and you're back to comparing groups that were fairly assigned but never actually differed, or comparing populations that differ for reasons that have nothing to do with your treatment.

**Assignment** is the coin flip: which universe was this user *supposed* to land in. **Exposure** is the fact on the ground: did this user's experience *actually* change as a result. The two are not the same event, and treating them as interchangeable is one of the most common, most invisible ways a technically-correct experiment produces a wrong answer. A user can be assigned treatment and never see it — a slow network, a code path that bails out early, a cache serving last week's page. A user can see something that looks like treatment without ever having been assigned it — a bug that renders the new UI to everyone regardless of bucket. And even when exposure happens correctly and instantaneously, the *event that records it* can be lost, duplicated, misattributed, or delayed, which corrupts the analysis just as thoroughly as a bad hash would, but through an entirely different failure mode that Rung 2's audit never touches.

The rest of this lesson is about the machinery between "the hash says treatment" and "the analysis counts this row correctly" — where it lives, where it breaks, and what a defect at each stage does to the number you eventually read.

---

## What's actually happening

### Why analyzing assignment instead of exposure dilutes a real effect

Start with the mechanism, because the consequence is counterintuitive if you haven't seen it before. Suppose the treatment — a redesigned checkout button — genuinely increases conversion by ten percentage points *among users who actually saw it*. Now suppose that due to a slow-loading script, only 60% of users assigned to treatment actually had the new button render before they either converted or left; the other 40% saw the old button, indistinguishable from a pure control-group user, despite being bucketed as treatment.

If you analyze by *assignment* — "everyone the hash put in the treatment bucket" versus "everyone the hash put in the control bucket" — your treatment group is now a blend: 60% of it experienced a real ten-point lift, and 40% of it experienced nothing at all, behaving exactly like control. Averaged together, the measured effect shrinks to roughly six points, not ten. The true effect didn't get smaller. Your measurement of it got diluted by mixing in people who were never actually treated. This is sometimes called intent-to-treat dilution, and it is not a rounding error — in a real product, exposure rates well below 100% are common, and the gap between "the effect on people who were exposed" and "the effect you'd measure across everyone assigned" can be the difference between a change that clears its bar and one that gets shelved as "no effect," when the honest description is "no effect on the 40% who never saw it, and we don't actually know the effect on the 60% who did because we averaged them together."

The fix sounds simple and is genuinely fiddly in practice: **analyze by exposure, not by assignment.** Count a user in the treatment group's metrics only once you have a recorded fact that they were actually exposed — the treatment code path actually executed for them, not merely that the hash function said it should. This requires a second event, separate from the assignment computation, logged at the moment the variation is actually delivered. Get this distinction blurred in either direction and the number you read at the end is not measuring what you think it's measuring: analyze by assignment when exposure was incomplete, and you understate a real effect; accidentally count someone as "exposed" who technically hit the code path but bailed before they could have been affected by it (an exposure logged on page load, for a change that only matters on checkout, say), and you can just as easily manufacture noise that looks like an effect where none exists.

```mermaid
flowchart LR
  A["100 users<br/>assigned to treatment<br/>by the hash"] --> B{"Did the treatment<br/>experience actually<br/>render for them?"}
  B -->|"yes, 60 users"| C["True exposed group<br/>+10pp conversion lift"]
  B -->|"no, 40 users<br/>(slow load, cache,<br/>early bail, error)"| D["Behaves identically<br/>to control<br/>+0pp lift"]

  C --> E["Analyze by ASSIGNMENT:<br/>average the 60 and the 40<br/>together -> measured lift<br/>looks like +6pp"]
  D --> E
  C --> F["Analyze by EXPOSURE:<br/>only count the 60 who<br/>actually saw it -> measured<br/>lift correctly shows +10pp"]

  style E fill:#3a1f1f,stroke:#a33,color:#fff
  style F fill:#1f3a1f,stroke:#3a3,color:#fff
```

### Where the decision actually gets made: client-side vs server-side

The dilution problem above is a symptom. The cause is where and how the "which variation does this user get" decision actually executes, because that decision point is exactly where a user can fall out of exposure without anyone noticing. There are two broad places this can happen, and the tradeoff between them is the single biggest architectural fork in this rung.

**Client-side decisioning** means the hashing computation from Rung 2 runs in the user's browser or app, using code and configuration (a ruleset describing which experiments exist and how buckets map to variations) that was shipped down to the client. The appeal is real: no network round trip is needed to decide which variation to show, which matters for anything rendered above the fold or before the page is interactive. The cost is that the client first has to load, parse, and run that ruleset before it knows what to render — and during whatever time that takes, the client typically has to render *something*. That something is very often the default, control-like experience, because you have to paint the page with whatever you know first. If the treatment variation then swaps in a moment later once the ruleset finishes evaluating, the user has now seen two different things in quick succession. This is the **flicker problem** — sometimes called a flash of original content — and it's not just a visual annoyance. If a user's very first frame is control and it silently jumps to treatment, that's a delivery defect at the level of the individual page load, and if the metric you care about is anything measured near that moment (does the user notice the new element, do they click within the first second), the flicker itself can be part of what you're accidentally measuring, layered on top of whatever the actual treatment does.

**Server-side decisioning** means the hashing computation happens on a server, before any HTML is sent to the client, so the page the browser receives already reflects the correct variation on first paint — no flicker, because there was never a moment where the wrong thing was rendered first. The cost moves elsewhere: now every page render that needs a variation decision has to either make that decision as part of a request the server was already handling anyway (cheap, if the server was rendering the page regardless) or pay for an additional lookup, and any personalization or targeting logic that depends on server-only data (things a client never sees, like internal account tiers) is naturally easier to fold in on the server than to ship down to a client that shouldn't have that data at all.

Neither approach is universally correct; they trade a flicker risk for a rendering-architecture constraint, and plenty of real products end up using both in different parts of the same app — server-side for anything above the fold on a server-rendered page, client-side for anything that only exists inside a client-rendered app shell where there's no server render to hook into in the first place.

```mermaid
flowchart TD
  Start["Page requested"] --> Q{"Where does the<br/>hash + ruleset<br/>evaluation run?"}

  Q -->|"Client-side"| C1["Ruleset must load<br/>in the browser first"]
  C1 --> C2{"Ruleset loaded<br/>before first paint?"}
  C2 -->|"no"| C3["Page paints default/control<br/>experience first"]
  C3 --> C4["Ruleset finishes,<br/>variation swaps in"]
  C4 --> C5["FLICKER:<br/>user saw two states"]
  C2 -->|"yes, e.g. bootstrapped<br/>payload embedded in<br/>the initial page"| C6["Page paints correct<br/>variation on first frame"]

  Q -->|"Server-side"| S1["Server evaluates hash<br/>before sending HTML"]
  S1 --> S2["Page paints correct<br/>variation on first frame,<br/>no flicker possible"]
  S2 --> S3["Cost moved to server:<br/>every render pays for<br/>the decision, or reuses<br/>a request already in flight"]

  style C5 fill:#3a1f1f,stroke:#a33,color:#fff
  style C6 fill:#1f3a1f,stroke:#3a3,color:#fff
  style S2 fill:#1f3a1f,stroke:#3a3,color:#fff
```

### Mitigating flicker: bootstrapped payloads

The client-side flicker problem has a well-known partial fix worth naming specifically, because it shows up in most real client-side setups: a **bootstrapped flag payload**. Instead of the client fetching its ruleset over the network after the page has already started rendering, the server embeds the already-evaluated ruleset (or, more narrowly, the already-decided variation) directly into the initial page response — inline in the HTML, or in an early-loading script tag the client reads before doing its own first render. The client's JavaScript still technically runs the hash-and-bucket logic, but it does so using data that arrived with the page rather than data it had to go fetch, which collapses the window during which the client doesn't yet know what to render down to something close to zero.

This is a genuine mitigation, not a complete cure. It requires the server to have known, at the moment it built the response, enough about the user (their stable ID, at minimum) to evaluate or fetch their bucket — which is itself a small server-side computation stitched onto an otherwise client-driven architecture. And it only helps for the very first render; if the client later re-evaluates for any reason (a route change in a single-page app, a stale cached payload getting refreshed), the same flicker risk resurfaces at that later moment unless the bootstrapped data is kept fresh across the app's lifetime, not just used once on load.

It's also worth naming, without overclaiming specifics, that the concrete client-side path a given analytics or personalization vendor recommends changes over time as vendors deprecate older client libraries in favor of newer ones — Adobe, for instance, currently directs customers toward the Adobe Experience Platform Web SDK (shipped as `alloy.js`) as its client path, rather than the older `at.js` library that used to be the standard recommendation. The specific library name matters far less than the underlying lesson: whichever client-side library you're using, check whether it supports a bootstrapped or server-hinted payload mode, because that's the lever that controls how bad your flicker problem is, and vendors update their guidance on this more often than teams update their integration code.

### Where exposure gets lost, duplicated, or misattributed after it happens

Even when the variation renders correctly and instantly — no flicker, correct code path — the *event that records the exposure* has to survive its own trip through a pipeline before it reaches analysis, and each step of that trip is a place where the truth can get corrupted.

**Ad-blockers and privacy tooling** are a large, structural source of lost events, and they are not evenly distributed across your population. A meaningful share of users run browser extensions or network-level tools that block requests to known analytics and tracking endpoints. If your exposure or metric events are sent to a domain or via a script pattern those tools recognize, some fraction of real, genuinely-exposed users simply never get logged at all — not because they weren't exposed, but because the *record* of their exposure was silently dropped somewhere between their browser and your event pipeline. This matters enormously for the composition of your data, because ad-blocker usage correlates with things like technical sophistication, browser choice, and region — meaning the users who drop out of your dataset this way are not a random sample of your users, and their absence can quietly bias whichever metric depends on the events they would have sent.

**Bots and automated traffic** are the mirror problem: instead of losing real users, you gain fake ones. Search engine crawlers, uptime monitors, scraping tools, and outright abusive traffic can all trigger the same code paths a real user would, generating assignment and exposure events for entities that were never going to convert, click, or do anything a human would do, because they aren't a human. Left unfiltered, bot traffic doesn't necessarily bias the split ratio (it may hash into buckets evenly, same as anyone else), but it dilutes every metric that has a real-user baseline behavior, because a bot's "conversion rate" is either zero or some artificial number that has nothing to do with your product.

**Deduplication** is the fix for the opposite failure: instead of an event never arriving, an event arrives more than once. Retries after a flaky network request, a client re-firing an event on a page refresh, a queue redelivering a message it thinks failed — all of these can result in the same logical event (this user, this exposure, this moment) being recorded multiple times. If your pipeline counts raw event rows instead of deduplicated logical events, a user who happened to trigger three retried exposure events looks, in the data, like three separate exposed users, or like one user with three times the weight they should have. Deduplication requires each event to carry something that identifies it as the *same* logical occurrence — an idempotency key, or the combination of unit ID plus experiment plus a timestamp bucketed finely enough to catch true duplicates but not so finely that it fails to catch a retry that landed a few hundred milliseconds later.

**Ordering** matters because events about the same user can arrive at your pipeline out of the order they actually happened in, especially across distributed collectors and queues. If an exposure event and a conversion event for the same user race each other and the pipeline processes the conversion first, naive logic that assumes "exposure always precedes anything we count toward the metric" can misattribute or drop the conversion, especially in real-time or streaming analysis rather than batch analysis run well after the fact.

**Identity stitching** is the process of recognizing that two different-looking event streams actually belong to the same underlying user — the same anonymous-then-logged-in seam Rung 2 covered for assignment shows up again here, but now on the event-logging side rather than the bucketing side. If exposure events logged while a user was anonymous use one ID and conversion events logged after they log in use a different ID, and nothing stitches those two IDs back together before analysis, you get a user whose exposure and outcome appear to belong to two separate, incomplete records instead of one complete one — which either drops that user from the analysis entirely or, worse, silently misattributes their behavior to the wrong bucket if the stitching logic gets it wrong rather than skipping it.

**Clock skew** is the quiet one. Events are frequently timestamped by the client that generated them, and client clocks are not guaranteed to be correct — a phone with a wrong system clock, a server in a different data center with a few seconds of drift, a queue that stamps arrival time instead of trusting the client's claimed time. When your pipeline needs to answer "did the exposure happen before the conversion," a few seconds or minutes of clock skew can flip that ordering for events that were actually correctly sequenced in reality, which is a particularly nasty failure because it doesn't look like an error — it just looks like a slightly wrong but plausible-looking timestamp.

```mermaid
flowchart TD
  E["Exposure actually<br/>happens on the client"] --> P1{"Does the event<br/>reach the pipeline?"}
  P1 -->|"blocked by<br/>ad-blocker/privacy tool"| L1["LOST — real user,<br/>no record"]
  P1 -->|"bot/crawler triggered<br/>the same code path"| L2["FAKE — no user,<br/>a record anyway"]
  P1 -->|"yes, arrives"| P2{"Is this event<br/>a duplicate?"}
  P2 -->|"retry/refresh<br/>re-fired it"| L3["DOUBLE-COUNTED<br/>unless deduplicated"]
  P2 -->|"no"| P3{"Does the ID match<br/>the user's other<br/>events (pre/post login)?"}
  P3 -->|"no stitching"| L4["ORPHANED — exposure<br/>and outcome look like<br/>two different users"]
  P3 -->|"yes, stitched"| P4{"Is the timestamp<br/>trustworthy relative<br/>to other events?"}
  P4 -->|"clock skew"| L5["MISORDERED — exposure<br/>can appear to happen<br/>after the outcome"]
  P4 -->|"clean"| GOOD["Correctly joined,<br/>ordered, single record —<br/>safe to analyze"]

  style L1 fill:#3a1f1f,stroke:#a33,color:#fff
  style L2 fill:#3a1f1f,stroke:#a33,color:#fff
  style L3 fill:#3a1f1f,stroke:#a33,color:#fff
  style L4 fill:#3a1f1f,stroke:#a33,color:#fff
  style L5 fill:#3a1f1f,stroke:#a33,color:#fff
  style GOOD fill:#1f3a1f,stroke:#3a3,color:#fff
```

Every one of these is a plumbing defect, not a statistics defect. None of them will be caught by a p-value or a confidence interval, because the machinery downstream of the event pipeline has no way of knowing an event was dropped, duplicated, orphaned, or misordered — it just sees whatever rows made it through, and computes an honest answer to a question that was quietly corrupted before the computation ever started. This is exactly why Rung 7's sample ratio mismatch check exists: it is often the first and only place these defects become visible, because a broken pipeline frequently drops or duplicates events unevenly across variations, and that shows up as a split that doesn't match what assignment intended, even though assignment itself was never the problem.

---

## The workflow (copy this)

Run through these steps when setting up exposure logging for a new experiment, or auditing an existing one.

**1. Write down, explicitly, what event counts as "exposed" for this experiment.**
Not "assigned" — exposed. Name the exact code path, render, or user-visible change that has to occur before a user counts. If the treatment only matters at checkout, exposure should be logged at checkout, not on page load, even though assignment was computed on page load.

**2. Confirm the exposure event is logged separately from the assignment computation, at the actual point of delivery.**
Assignment (the hash result) and exposure (a fact that was logged) are two different things, and they need two different log lines, generated at two different moments. If your pipeline only has one event that fires the instant the hash runs, you have assignment logging, not exposure logging, and you will inherit the dilution problem described above.

**3. Identify whether decisioning is client-side, server-side, or mixed, and check for flicker.**
If client-side, confirm whether a bootstrapped or server-hinted payload is in use to minimize the flicker window, and manually watch a real page load (not just read the code) to see if a visible flip happens. If mixed — server-side for some surfaces, client-side for others — confirm the exposure event fires consistently across both, using the same definition of "exposed."

**4. Check what fraction of assigned users are actually generating exposure events.**
A large gap between assigned-count and exposed-count is itself informative — it tells you how much dilution risk exists if anyone downstream accidentally analyzes by assignment instead of exposure, and it can also be an early signal of a broken code path, a slow-loading dependency, or a targeting rule that's silently excluding more traffic than intended.

**5. Audit the event pipeline for the five corruption modes: loss, duplication, ordering, identity stitching, clock skew.**
For each: is there a known rate of ad-blocker or bot-driven loss for this surface? Is deduplication logic in place, and what key does it dedupe on? Does the pipeline tolerate out-of-order arrival for events that need to be causally ordered? Is there a working anonymous-to-authenticated identity stitch, and does it apply to event logs the same way Rung 2's sticky bucketing applies to assignment? Are timestamps trusted from the client, or corrected/validated on arrival?

**6. Decide, and document, which population every downstream metric is computed against.**
State explicitly: "this metric is computed over exposed users, defined as ___" for every metric that will be reported. This becomes the reference a reviewer checks against when a result looks surprising — a shrunken effect is often just assignment-based analysis wearing exposure-based clothes.

---

## Produce the artifact

Fill this out for any experiment before trusting its metrics, or when auditing one that's already running.

```
=== EXPOSURE & INSTRUMENTATION AUDIT ===

Experiment name: _______________________________________

--- EXPOSURE DEFINITION ---
What counts as "exposed"?        [exact code path / render / user action]
Where is it logged?               [file, service, or event name]
Logged separately from assignment? [yes/no — if no, this is a defect]

--- DECISIONING ARCHITECTURE ---
Client-side / server-side / mixed: ____________________
If client-side: bootstrapped payload in use?  [yes/no]
Flicker observed on manual page-load check?   [yes/no]

--- ASSIGNED vs EXPOSED ---
Assigned count (this period):      ____________
Exposed count (this period):       ____________
Exposure rate:                     ____________ %
Is the gap explained (targeting, slow load, bail-before-render)?
  ____________________________________________________

--- PIPELINE INTEGRITY CHECK ---
Known loss sources (ad-blockers, bots): ________________
Deduplication key in use:               ________________
Out-of-order tolerance / handling:      ________________
Identity stitching for anon->auth:      [yes/no, mechanism]
Timestamp source (client / server / corrected on arrival): ____

--- ANALYSIS POPULATION ---
Every reported metric computed against:  [assigned / exposed]
  (should be EXPOSED for every metric unless there is a stated,
   deliberate reason otherwise)
```

Keep this next to the experiment's assignment design block from Rung 2. Together they are the two ground-truth documents Rung 7's sample ratio mismatch check will be compared against when something looks wrong.

---

## Pitfalls

**Pitfall 1: Analyzing by assignment because it's the easier query**

The assignment event is often the first, simplest event in the pipeline — it's generated the moment the hash runs, and it's tempting to just query "everyone whose assignment event says treatment" because it's a smaller, cleaner dataset than the exposure logs. This silently reintroduces the dilution problem: any user who was assigned but never actually exposed gets counted as if the treatment had a chance to affect them, when it never did.

The tell: the query behind a reported metric filters on an assignment table or event, and nobody can point to a separate exposure event being joined in.

Fix: build every metric query against the exposure event, not the assignment event, and treat the assignment table as an input to computing the intended split (for Rung 7's SRM check) rather than as the population definition for outcome metrics.

**Pitfall 2: Trusting a client-side rollout with no bootstrapped payload and no flicker check**

A team ships client-side decisioning, assumes the ruleset loads "fast enough," and never actually watches a real page load with a slow network throttle. In reality a meaningful fraction of users see the default experience first and the treatment swap in a moment later, and for any metric measured near the top of the page or early in the session, that flicker is now part of what's being measured, tangled in with the real treatment effect.

The tell: nobody has manually watched the page load with network throttling turned on, and there is no bootstrapped or server-hinted payload feeding the client's first render.

Fix: either move decisioning server-side for anything above the fold, or implement a bootstrapped payload so the client's first paint already reflects the correct variation, and manually verify it with a throttled connection before trusting metrics measured near page load.

**Pitfall 3: Ignoring bot and ad-blocker driven data loss because "the numbers look fine"**

A team assumes their pipeline captures every real exposure because the dashboard shows a plausible-looking number of daily events, without checking what fraction of expected traffic is actually reaching the pipeline. Ad-blocker loss and bot inflation can partially cancel each other out in the raw event count while still badly distorting the actual population being measured — losing real users on one side while gaining fake ones on the other.

The tell: nobody has compared event-pipeline counts against an independent traffic source (like server access logs or a CDN's request count) to sanity-check what fraction of real traffic is actually represented in the analytics data.

Fix: periodically reconcile event-pipeline volume against an independent count of real requests, and maintain basic bot filtering (known crawler user-agents, suspiciously inhuman request patterns) before events reach the metrics used for analysis.

**Pitfall 4: No deduplication key, discovered only after a metric looks impossibly good**

A retried network request or a client re-firing an event on refresh causes some users' exposure and conversion events to be logged multiple times. Without a deduplication key, this doesn't just double-count a metric evenly across control and treatment — if the retry behavior itself differs between variations (a slower treatment page might retry more), the double-counting is *uneven*, and it manufactures a fake difference between groups that has nothing to do with the actual treatment.

The tell: a metric shows an effect implausibly larger than anything else the team has seen, and nobody can point to a deduplication key or logic in the event pipeline.

Fix: give every event a stable identity (an idempotency key, or unit ID + experiment + event type + a coarse time bucket) and dedupe on it before any metric is computed, not after.

**Pitfall 5: Losing the anonymous-to-authenticated identity seam on the event side, even after fixing it on the assignment side**

A team correctly implements sticky bucketing for assignment (Rung 2) but never applies the equivalent identity stitching to the event pipeline. A user's pre-login exposure event and post-login conversion event carry two different IDs that are never joined together, so the analysis either drops that user's conversion entirely (undercounting a real effect) or, if a looser join accidentally matches the wrong records, misattributes it.

The tell: assignment is sticky and consistent, but a spot-check of a real anonymous-to-logged-in user's event trail shows their exposure and conversion events under two different, unlinked IDs.

Fix: apply the same identity resolution used for sticky bucketing to the event-logging pipeline, so a user's full event history — exposure through conversion — is joinable under one identity regardless of when they authenticated.

---

## Terms used

- **Assignment** — the result of the hash-based bucketing computation from Rung 2: which variation a unit is *supposed* to receive.

- **Exposure** — the recorded fact that a unit's actual experience changed to match its assigned variation; a separate event from assignment, logged at the point of real delivery.

- **Intent-to-treat dilution** — the shrinkage of a measured effect that occurs when a metric is computed against everyone assigned rather than everyone actually exposed, because the assigned-but-unexposed users behave like control and drag the average toward zero.

- **Client-side decisioning** — computing the assignment/exposure decision in the user's browser or app, using a ruleset shipped to the client; avoids a server round trip but risks a delay before the client knows what to render.

- **Server-side decisioning** — computing the decision on a server before sending the response, so the correct variation renders on first paint with no flicker, at the cost of the server needing to make or fetch that decision on every relevant request.

- **Flicker (flash of original content)** — a client-side rendering defect where the default/control experience paints first and the treatment variation swaps in a moment later, because the ruleset hadn't finished loading before the first render.

- **Bootstrapped flag payload** — an already-evaluated ruleset or variation decision embedded directly into the initial page response, so the client's first render can reflect the correct variation without waiting on a separate network fetch.

- **Deduplication** — removing multiple logged occurrences of what is actually one logical event (a single real exposure or conversion), using a stable key that identifies true duplicates.

- **Identity stitching** — joining event records generated under different identifiers (e.g., an anonymous ID and a post-login user ID) so they are recognized as belonging to the same underlying user for analysis.

- **Clock skew** — inaccuracy or drift in event timestamps (often client-generated) that can make correctly-ordered events appear out of order to the analysis pipeline, especially when determining whether exposure preceded an outcome.

---

## Going deeper

**Read:**

- Whatever documentation your analytics or experimentation platform provides specifically on exposure logging versus assignment logging — many platforms conflate these in their quick-start guides and only distinguish them in more advanced documentation, so look specifically for guidance on "exposure events" or "qualifying events" as a concept separate from bucketing.
- Your client-side SDK's documentation on bootstrapping or server-hinted rendering, if you use client-side decisioning anywhere in your stack — this is the single highest-leverage fix for flicker, and it's frequently under-documented relative to how important it is.
- Any internal or vendor documentation on bot filtering and known ad-blocker impact for your specific analytics setup, since these loss rates vary enormously by product, audience, and region and are not something you can reason about from first principles alone.

**Practice:**

Pick a real feature in a product you use or build, and answer on paper: what is the exact moment exposure would need to be logged for an experiment on this feature, and is that moment the same as, or different from, the moment assignment would be computed? Then open your browser's network throttling tools on a real client-rendered page you have access to, set it to a slow connection, and watch a full page load — do you see any visible flip between a default state and a final state? If you don't have a real client-side experiment to inspect, sketch the five corruption modes (loss, duplication, ordering, identity stitching, clock skew) against your own product's actual event pipeline and mark which ones you genuinely know are handled versus which ones you're merely assuming are fine.

**Bridge to Rung 4:**

Exposure answers "did the right population actually get measured." It says nothing about what you're measuring *them on*. A perfectly exposed, perfectly instrumented population is still meaningless if the metric attached to it doesn't reflect what you actually care about — a proxy that moves for the wrong reasons, a metric with no guardrail watching for collateral damage, or no pre-agreed definition of "better" at all. Rung 4 picks up exactly there: now that you can trust *who* is in the data, it asks what you're allowed to conclude from *what* they did.
