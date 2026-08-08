# L01 — Reliability Is a Number, Not a Vibe

> **The up/down binary is a lie your monitoring dashboard tells you**: reliability is a ratio of good interactions to total interactions, and 100% is not just unachievable — it's the wrong goal.

**Tier:** Beginner  ·  **Lesson handle:** A half-page note that reframes one service's reliability as a ratio and argues why 100% is the wrong target for it.

---

## Intuition

Picture a busy urban hospital on a Tuesday afternoon. Is the hospital "up" or "down"?

The question is obviously too blunt to be useful. The emergency department is running at full capacity. Radiology has a two-hour backlog because one machine is being serviced. The pharmacy is dispensing prescriptions without issue. One surgical suite is offline for scheduled maintenance. The cafeteria closed early because of a staff shortage. Two patients in the waiting room have been waiting longer than they should because the triage nurse called in sick.

If you asked someone in the waiting room "is the hospital working?", they might say "sort of — I've been here forty minutes and nobody has called my name." If you asked the charge nurse, she'd say "yes, we're fully operational" — because in her mental model, a hospital is operational as long as the emergency department can accept patients. If you asked the CEO looking at aggregate discharge numbers, she'd say "yes, it was a strong afternoon." Three people, three different readings of the same reality.

Your software service works exactly like this hospital. At any given moment, most requests are succeeding, some are failing, some are slow enough that users abandon them, and a small fraction hit a bad shard or a degraded region and get errors that nobody else sees. The service is not "up" or "down." It is operating at some level of quality, and that quality is different for different users in different situations right now.

The binary — the red/green dot, the status page that says "All Systems Operational" — is a compression of that messy analog reality into something comforting that loses almost all the information. It tells you the homepage loaded from a server in the same datacenter where your monitoring agent lives. It tells you almost nothing about the user in a different region hitting a slow database replica, or the mobile user whose request timed out at the CDN edge, or the batch job that failed silently at 3 a.m. because a downstream API returned a 200 with a malformed body.

The moment you accept that a service is always partially working — that reliability exists on a continuous spectrum rather than a binary switch — everything about how you think about your system changes. You stop asking "is it up?" and start asking "what fraction of people are getting what they came for?" That fraction is a number. Numbers can be tracked, trended, targeted, and improved deliberately. Vibes cannot.

---

## What's actually happening

### The fundamental ratio

Reliability, at its core, is a fraction:

```
reliability = good events / total events
```

This is it. Everything else in this guide is an elaboration of this one idea.

Concretely, computing that ratio from raw logs is just a filtered count over a count:

```sql
SELECT
  COUNT(*) FILTER (WHERE status_code < 500 AND duration_ms <= 300) AS good_events,
  COUNT(*) AS total_events,
  COUNT(*) FILTER (WHERE status_code < 500 AND duration_ms <= 300)::float
    / COUNT(*) AS reliability
FROM request_log
WHERE endpoint = '/api/checkout'
  AND user_agent != 'HealthChecker/1.0';
```

"Events" can be whatever unit of work your service performs: HTTP requests, page loads, checkout attempts, background job runs, database queries, file uploads, WebSocket messages. The unit does not matter as long as it represents one discrete attempt by a user or system to get something done.

"Good" means the event satisfied whatever the user actually needed. A response that returned HTTP 200 but contained an empty body where data was expected is not a good event. A response that returned in 30 seconds when your page needs to be interactive in under 3 is not a good event even if the status code was fine. Goodness is defined by the user's experience, not by your server's internal bookkeeping.

"Total" means every attempt — successes and failures alike. You do not get to exclude the failures from the denominator to make the ratio look better. (There are legitimate exclusions, such as requests that are obviously invalid and that no reasonable SLI should count — more on that in Rung 3 — but those are careful surgical exclusions, not a license to hide bad numbers.)

This ratio produces a number between 0 and 1, usually expressed as a percentage. 99.5% means 5 out of every 1,000 events failed to meet the definition of "good."

### Why "is it up?" misses so much

When a developer checks whether their service is "up," they typically do one of a few things: they curl the homepage, they look at CPU and memory in their monitoring tool, or they check whether the main process is running. These are all answers to a question that is subtly different from "are users getting what they need?"

The homepage ping from your laptop or your monitoring agent is almost certainly hitting a fast path: your local network, a CDN cache, or the primary region of your service where the agent happens to live. It does not touch the slow replica in a secondary region that your Australian users are hitting. It does not exercise the checkout flow, only the marketing page. It does not reflect what happens under load at 6 p.m. on a Friday when traffic is three times the midday average.

CPU and memory tell you whether the infrastructure is under strain. They do not tell you whether requests are succeeding. A service can be CPU-pegged and still returning correct responses. A service can have normal CPU and be returning garbled data because of a bug in a recent deploy.

Process-is-running tells you the minimum: that the process hasn't crashed. It says nothing about whether the process is accepting connections, correctly parsing requests, or producing sensible outputs.

None of these is worthless. They are all useful diagnostic signals. But none of them is a measure of reliability as the user experiences it. Reliability measurement needs a vantage point that is close to the user and a definition of "good" that matches the user's expectation. Both of those requirements are absent from the typical "is it up?" check.

### An analog reality under a binary label

Here is a thing that is almost always true of a running service: it is simultaneously working perfectly for most users, working slowly for some, and failing outright for a few. Not because the service is badly engineered — this is the normal operating condition of any system at scale.

Why? Because:

- Different users hit different infrastructure. A user whose request lands on a healthy replica gets a fast response. A user whose request is routed to a replica that is a few seconds behind on replication might get stale data or a timeout. Same service, different experience.

- Different users have different network conditions. A user on a wired connection in the same city as your datacenter gets a very different latency budget than a user on a lossy mobile connection in a distant region.

- Different users exercise different code paths. The fast path that 90% of requests take is well-tested and well-optimized. The slow path that handles edge cases — account recovery, very old records, large exports — is touched rarely enough that inefficiencies go unnoticed until someone actually hits them.

- Failures are rarely total. A bad deploy rarely takes down 100% of traffic. More commonly it degrades 5% — the requests that hit the newly deployed pods. A degraded database takes down the queries that hit a specific shard. A CDN issue affects one PoP. The overall service continues to serve most users while a slice of users suffer.

The binary label — "up" — averages over all of this and calls it a 1. The ratio captures it honestly.

### Number-of-nines: what those percentages mean in practice

When engineers talk about reliability targets, they use "the number of nines" as shorthand. 99.9% availability is "three nines." 99.99% is "four nines." 99.999% is "five nines."

The practical meaning of each target is visible in the arithmetic of how much time or how many requests at that level are failures. You can work this out yourself: if you have 99.9% reliability over a 30-day month and you serve one million requests in that month, 99.9% means one thousand of those requests failed. That is not a negligible number.

A rough intuition: moving from three nines to four nines means reducing your failure rate by a factor of ten. That is a meaningful engineering lift. Moving from four nines to five nines means doing it again. And again for six nines.

What actually matters is not where on the nines scale you sit but whether the target matches what users need and what the business requires. A service that sends weekly newsletters does not need five nines — users would not notice a few minutes of downtime during the weekly send. A service that processes financial transactions during market hours has a very different calculus. The target is set by the use case, not by ambition.

### Why 100% is the wrong target

The idea that your service should be available 100% of the time is intuitive — of course you want everything to always work — but it is wrong in several important ways.

**Cost grows faster than benefit.** Adding each additional nine of reliability requires progressively more engineering effort, redundancy, and operational overhead. Going from 99% to 99.9% is hard. Going from 99.9% to 99.99% is harder. Going from 99.99% to 99.999% is harder still, and at that point you are engineering against failure modes that are genuinely rare and exotic. The cost curve is steep. The benefit curve — how much users actually notice — flattens out well before you reach the top of the cost curve.

**Users cannot perceive the last nines.** Human perception has limits. A user does not notice whether a service failed 0.001% of the time versus 0.0001% of the time over the course of a month. The perceived difference rounds to zero. You are spending real engineering resources to buy a reliability improvement that lives entirely below the threshold of human perception.

**Their environment adds more noise than you can subtract.** Your users' devices crash. Their wifi drops. Their ISP has brief outages. Their browsers have bugs. Their mobile apps have stale caches. The end-to-end reliability of the experience the user has is bounded not just by your service but by the entire chain of infrastructure between your servers and their attention. If a user's home router introduces 0.1% packet loss, you cannot get their actual experienced reliability above 99.9% no matter how many nines you engineer into your backend. Chasing the last fractional nine in your backend while the user's environment contributes far more failure than that is a category error.

**100% requires eliminating all planned maintenance.** A 100% target means you can never take a database down for maintenance, never do a rolling restart, never upgrade a dependency. Real systems need maintenance windows. A target that forbids them is not a target — it is a policy that will be violated the moment it collides with operational reality, at which point you either hide the violation or burn the budget in a way that was preventable.

**Opportunity cost is real.** Every engineering hour spent chasing the sixth nine is an engineering hour not spent building features users want, fixing bugs users notice, or reducing latency users feel. Reliability above the user-perceptible threshold is a hidden tax on product development. The right mental model is not "maximize reliability" but "set reliability to the level users need and then spend everything else on product."

### Reliability as a tunable number

Once you accept that reliability is a ratio and that 100% is the wrong target, the natural next question is: what is the right target?

The honest answer is: it depends, and it should be set deliberately rather than assumed. Setting a target requires knowing roughly what the baseline is — what fraction of events are succeeding right now — and knowing what users actually need. Sometimes those two things are close. Sometimes the baseline is worse than users need and work is required to close the gap. Sometimes the baseline is better than users need, which is a signal that engineering resources are being over-invested in reliability at the expense of other things.

The target should be set to what users need and not one expensive nine more. This is a design decision with real tradeoffs, and making it consciously is the first step toward having a reliability practice rather than a reliability vibe.

---

## The workflow (copy this)

Use this sequence whenever you want to reframe a service's reliability as a ratio rather than a binary.

**Step 1: Pick one user journey.**
Do not try to characterize the entire service at once. Pick a single end-to-end journey a real user takes — "a logged-in user submits a form and sees a confirmation" or "a batch job processes one record and writes it to the output table."

**Step 2: Define what "good" means for that journey.**
Write it down in plain English first. "The user sees the confirmation page within a reasonable time with no error message." Then tighten it: what is "reasonable time"? What counts as an error? What if the confirmation page loads but the underlying record was not actually saved? Define good in terms of what the user needed to happen, not what your server logged.

**Step 3: Express it as a ratio.**
Fill in the template:

```
good events:  [events that met your "good" definition]
total events: [all attempts at this journey, including failures]
reliability:  good / total
```

**Step 4: Sanity-check the target against perceptibility.**
If you are considering a target, ask: would a user notice the difference between that target and one that is ten times worse? If not, the target may be more ambitious than it needs to be.

**Step 5: Sanity-check the target against cost.**
Roughly: each additional nine of reliability costs significantly more than the previous one to achieve and maintain. Is the gap between your current baseline and your proposed target worth closing? Is the gap between your proposed target and 100% worth closing?

**Step 6: Write the reframe.**
Produce the artifact: a half-page note that states the journey, states the ratio, and makes the case in plain language for why 100% is not the right target for this specific service. (Template below.)

---

## Produce the artifact

The artifact for this lesson is a half-page note. It is short by design — the discipline of keeping it short forces you to be precise about what matters.

```
SERVICE RELIABILITY REFRAME
============================

Service / journey:
  [Name the service and the specific user journey you are measuring.
   One sentence.]

What "good" means for this journey:
  [Plain-English definition. What does the user need to happen?
   Include any implicit constraints on speed or correctness.]

Expressed as a ratio:
  Good events:   [description, e.g., "HTTP 200 responses with non-empty body
                  returned within 2 seconds"]
  Total events:  [description, e.g., "all requests to the /checkout endpoint
                  from authenticated users"]
  Rough current baseline: [a rough percentage if you have it, or "unknown —
                            need to instrument"]

Why 100% is the wrong target for this service:
  [Two or three sentences. Draw on at least one of: cost growth,
   user perceptibility, client-side noise, maintenance reality,
   opportunity cost. Be specific to this service — not generic.]

A more honest target and why:
  [Propose a target — e.g., 99.9% — and say in one sentence why
   that level matches what users actually need here.]
```

A well-filled version of this template is the output you are going for. It should take about fifteen minutes to fill in for a service you know. The value is not the document itself but the thinking it forces: you will probably discover either that you don't have a baseline, that your definition of "good" is fuzzier than you thought, or that the 100% assumption was completely implicit and nobody had ever examined it.

---

## Pitfalls

**Pitfall 1: Homepage-ping monitoring**
The tell: your monitoring checks that a single endpoint responds with HTTP 200, and you treat that as confirmation the service is healthy.
Fix: confirm that your monitoring exercises at least the critical user journeys, hits the same infrastructure users hit, and checks response quality (not just status code). The homepage ping can stay as one signal among many — it just cannot be the only signal.

**Pitfall 2: Confusing "no errors in my testing" with "reliable"**
The tell: a developer says "I tested it, it works" and treats that as evidence of reliability. Test environments almost always have faster networks, less contention, smaller data volumes, and less traffic than production.
Fix: measure reliability from production traffic. Testing verifies correctness under controlled conditions. It does not characterize reliability under real load.

**Pitfall 3: Treating 100% as the implicit goal**
The tell: nobody on the team has ever explicitly chosen a reliability target, but everyone acts as if the goal is to have zero errors and any error is a failure that needs to be fixed immediately.
Fix: make the target explicit. Choose a number. Write it down. Once you have a number, you can distinguish between failures that burn through your allowance and failures that are within acceptable bounds — and you can have a rational conversation about tradeoffs.

**Pitfall 4: Measuring availability the infrastructure cares about, not the user**
The tell: your reliability metric is "percent of time all servers were responding to health checks" rather than "percent of user requests that succeeded."
Fix: move the measurement vantage point as close to the user as possible. Measure what the user would observe, not what the infrastructure observes about itself.

**Pitfall 5: Ignoring the long tail**
The tell: your reliability numbers look good because the average or median is fine, but a meaningful slice of users — those hitting edge cases, slow shards, or distant regions — are having a much worse experience.
Fix: look at your reliability distribution across different segments: region, user cohort, endpoint, time of day. Reliability that averages to 99.9% while some users get 95% is not the same as 99.9% for everyone. Percentile-based measurement (covered in later rungs) is the right tool here.

**Pitfall 6: Conflating the service's reliability with the user's experienced reliability**
The tell: your backend shows 99.99% and you treat that as the reliability the user experienced.
Fix: remember that the user's experience is the end-to-end chain: your service plus the network between you and the CDN, the CDN itself, the last-mile connection, the browser, and the device. Your backend number is an input to the user's experience, not equivalent to it. This is one reason why chasing the last nines in your backend has diminishing returns.

---

## Terms used

- **Reliability**: The fraction of interactions with a system that produce the outcome the user needed. Usually expressed as a percentage of good events over total events.

- **Uptime**: A cruder measure of reliability that asks whether a service was reachable at all during a given period, typically measured by a heartbeat check rather than by real user interactions.

- **Number of nines**: Shorthand for how many nines appear in a reliability percentage. 99.9% is "three nines," 99.99% is "four nines," and so on. Each additional nine represents a ten-fold reduction in the failure rate.

- **Good events**: Events — requests, job runs, page loads — that fully satisfied the user's need. The numerator of the reliability ratio.

- **Valid events**: The set of events that should be counted when computing reliability. May exclude events that are trivially invalid (malformed requests, requests from load tests) by design.

- **Availability SLI**: A reliability measurement that asks whether a service responded at all, as opposed to whether it responded correctly or quickly enough.

- **Measurement vantage point**: The location and method from which reliability is measured. A vantage point close to the user (real-user monitoring, edge probes) captures more of the user's actual experience than a vantage point inside the datacenter.

- **Real-user monitoring (RUM)**: A measurement approach that captures telemetry from actual user sessions — in the browser or mobile app — rather than from synthetic probes. Closest possible vantage point to the user.

- **Long tail**: The portion of the distribution of experiences — usually slow or failed requests — that affects a minority of users but is invisible in aggregate averages. Percentile-based measurement surfaces the long tail; mean-based measurement hides it.

- **Reliability as a product feature**: The framing that reliability, like performance or functionality, is a product characteristic with a cost and a value, to be invested in deliberately rather than maximized by default.

- **Opportunity cost**: The features, improvements, or fixes that could have been built with the engineering effort spent instead on chasing reliability above what users need.

---

## Going deeper

**Read:**
- The Google Site Reliability Engineering book (available free online) opens with the cultural case for treating reliability as an engineering discipline with explicit targets. The first few chapters establish the vocabulary this guide builds on.
- Any postmortem from a major public incident at a large company (many are published openly) is worth reading as a concrete example of partial failure — the service was not "down" in total, but a meaningful fraction of users had a degraded experience.

**Practice:**
- Pick one service you work on or use regularly. Fill in the artifact template from this lesson. Focus especially on defining "good" — you will likely find the definition is less precise than you assumed.
- Look at how your current monitoring measures reliability. Identify one place where the measurement is a health check or a status code and ask whether it actually reflects user experience.

**Bridge to Rung 2:**
The ratio you just defined needs three precise vocabulary words to become a useful engineering tool. Right now you have: a description of the measurement (the thing you're counting), a target you want to hit, and an implicit agreement with your users about what you're committing to. In Rung 2 — *SLI, SLO, SLA — Three Words That Are Not Synonyms* — you will learn that these three things have distinct names, distinct owners, and distinct consequences when violated, and why keeping them separate prevents a whole class of confusion that bedevils teams that conflate them.
