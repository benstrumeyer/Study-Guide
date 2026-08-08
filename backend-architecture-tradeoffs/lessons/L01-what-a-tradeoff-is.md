# There Is No Best, Only Fit

> **The core mental move**: every architecture choice buys something and costs something — your job is to name both columns explicitly, then match them to your actual situation.

**Tier:** Beginner  ·  **Lesson handle:** Take one familiar backend choice (e.g. "should we add a cache?") and write a half-page note listing what it BUYS and what it COSTS, with the specific conditions under which each side wins — no recommendation yet, just the two columns.

---

## Intuition

Imagine you are fitting out a van for a road trip. Someone asks: "Should we bring a roof rack?"

A bad answer: "Yes, roof racks are great."  
A slightly better answer: "It depends."  
A useful answer: "A roof rack buys you cargo space and frees up the interior. It costs you fuel efficiency, wind noise, and the risk of forgetting you loaded it before pulling into a parking garage. It is the right call if you are hauling bikes or a kayak and you are driving open highways. It is the wrong call if you are driving mostly city streets, you have no gear that won't fit inside, or your trip budget is tight."

That last answer is what a staff engineer sounds like. Not because they are smarter, but because they have trained themselves to automatically ask: *what does this option buy, what does it cost, and what circumstances tip the scales?*

This is the only mental move this lesson teaches. Everything else in this guide is an elaboration of it.

The reason "it depends" has become a punchline in engineering interviews is that people stop there. "It depends" is actually *correct* — it is just incomplete. The job is to finish the sentence: it depends on **load**, **team size**, **budget**, **operational maturity**, **tolerance for downtime**, **how fast things are changing**, and half a dozen other variables. When you name those variables, "it depends" transforms from a dodge into a framework.

---

## What's Actually Happening

### Every choice is a trade, not a selection

When you pick an architecture option, you are not selecting the "right" one from a menu. You are entering a trade. You are giving up some things in exchange for other things. The question is never "is this good?" — it is always "does what I'm getting outweigh what I'm giving up, given my specific situation?"

This framing matters because it kills the temptation to search for a universally correct answer. There is no such thing. Redis is not better than Postgres. Microservices are not better than a monolith. Event-driven is not better than request-response. Each of these options is better *at some things* than *others*, and better for *some teams in some circumstances* than *others*.

### Requirements vs. constraints

Before you can evaluate a trade, you need to understand what you are optimizing for. This splits cleanly into two categories:

**Functional requirements** are what the system must *do*. They describe behavior. "A user can submit an order." "The system processes payments." "Search results are returned within 2 seconds." These are testable. Either the system does the thing or it does not.

**Non-functional requirements** (also called quality attributes, or the "-ilities") are how well the system must do it. They describe qualities. "The system must handle 10,000 concurrent users." "The API must be available 99.9% of the time." "We must be able to deploy new features without downtime." "A data breach must not expose personally identifiable information."

The -ilities include:
- **Scalability** — can it handle more load?
- **Availability** — is it up when users need it?
- **Reliability** — does it produce correct results consistently?
- **Maintainability** — can a new engineer understand and change it?
- **Operability** — can on-call engineers debug and recover it at 2am?
- **Security** — does it resist abuse?
- **Performance** — how fast and resource-efficient is it?
- **Testability** — can you verify correctness cheaply?
- **Cost** — what does it spend to run?

Most bad architecture decisions are bad *requirements* in disguise. The engineer added a Kafka message queue not because the system needed async event delivery, but because they personally find Kafka interesting. The team split into microservices not because they had independent scaling needs, but because they heard it is what mature companies do. When you trace these decisions back, you often find no explicit non-functional requirement that justified the added complexity. The -ility was assumed, not stated.

**Constraints** are the non-negotiables that narrow the solution space before you even start comparing options. Budget, team size, existing infrastructure, regulatory requirements, hard deadlines. A constraint is different from a requirement: a requirement says "we want high availability"; a constraint says "we have one engineer available to run this system, no on-call rotation, and a $500/month infrastructure budget." The constraint eliminates whole categories of options before you even compare them.

### The difference between a preference and a decision

A **preference** is something you like. "I prefer Go to Java." "I prefer serverless to running VMs." Preferences are fine to have. They are not fine to use as decision drivers, because they are not tied to the situation.

A **decision** is a choice made against stated criteria. "We chose Go over Java because our team has three engineers who already know it, our latency target is sub-10ms and Go's garbage collector pause profile fits that better than the JVM's, and we need the binary to be deployable as a single file on the target host." Every word of that justification is checkable against the stated criteria.

One of the most uncomfortable skills to develop as a senior engineer is the habit of asking yourself: "Is this a preference or a decision?" It is uncomfortable because preferences masquerading as decisions are everywhere — in yourself as much as in others.

### Load, team, money, deadline, risk tolerance

These five factors are the most common drivers that tip the scales:

**Load** — what volume of traffic, data, or computation the system must handle. A system that needs to serve 100 requests per day has radically different architecture options available than one serving 1,000,000. Load is also not just about the peak — it is about the *pattern*. Bursty load is different from steady load. Write-heavy is different from read-heavy. A reporting system that does batch jobs at night is different from a real-time messaging system.

**Team** — who will build and operate this. A team of two generalists cannot operate a Kubernetes cluster. A team of ten with a dedicated platform engineer can. "Best practice" advice on the internet is almost always written for teams larger and more specialized than the team reading it.

**Money** — both to build (engineering time) and to run (infrastructure cost). A technically superior solution that costs three times as much to operate is not superior for a startup with eighteen months of runway.

**Deadline** — how much time you have to ship. Every additional component added to a system costs time to build, integrate, test, and operate. Deadlines force cuts. The skill is knowing which cuts are safe (can be hardened later) and which are not (create one-way doors you will regret). This guide will return to that distinction in Rung 6.

**Risk tolerance** — what failure modes the system, team, and business can absorb. A hobbyist side project has very different risk tolerance than a healthcare system processing medical records. A startup in year one can tolerate data loss that would bankrupt an established enterprise. Risk tolerance shapes which -ilities matter most.

---

## The Workflow (copy this)

When you encounter any architecture choice — at design time, in a code review, in a meeting — run this five-step procedure before reaching for a recommendation:

**Step 1: Name the choice clearly.**
State the fork as a concrete binary or short list: "We are deciding whether to add a Redis cache in front of the user profile read path" or "We are deciding between a monolith, a modular monolith, and microservices for the initial launch."

Do not let the choice stay fuzzy. Fuzzy choices produce fuzzy reasoning. If someone asks "should we improve the architecture?" that is not a choice yet — it is a category. Push until you have a specific fork.

**Step 2: Fill the BUYS column.**
What does each option give you? Be concrete. "Lower read latency on user profiles" is concrete. "Better performance" is not. "Horizontal scaling without redeploying the database" is concrete. "Scalability" is not. If you find yourself writing a single-word -ility, expand it: better scalability *how*, *at what layer*, *under what kind of load*?

**Step 3: Fill the COSTS column.**
What does each option take from you? Again, be concrete. Not "complexity" but "a new operational dependency we need to provision, monitor, and handle failover for." Not "slower development" but "two extra days per feature to write and maintain the consumer side of the event contract."

**Step 4: Name the conditions.**
This is the step most people skip. Under what specific circumstances does each option win? The conditions are what convert "it depends" from a shrug into a guide. "The cache wins when the read/write ratio on user profiles is above 10:1 and profile data can tolerate up to 60 seconds of staleness." "The monolith wins when the team is fewer than six engineers and each engineer deploys to more than one domain."

**Step 5: Check against your actual situation.**
Now — and only now — look at the conditions you wrote and compare them to what is actually true about your system, team, and business. The option whose winning conditions most closely match your reality is the better fit. Not the best. The better fit.

---

## Produce the Artifact

The artifact for this rung is a **tradeoff note**: a short, structured document you write for a single concrete choice. It has no recommendation section — only the two columns and the conditions. The recommendation comes later, in Rung 4. Right now, the goal is to demonstrate you can map both sides of a trade without collapsing prematurely into a verdict.

Here is a worked example. The choice is: **Should we add a Redis cache in front of our user profile read endpoint?**

---

### Tradeoff note: Redis cache on user profile reads

**The fork:** Add Redis as a read-through cache in front of the `GET /users/:id/profile` endpoint, versus continue reading directly from Postgres on every request.

```javascript
async function getUserProfile(userId) {
  const cached = await redis.get(`user:${userId}:profile`);
  if (cached) return JSON.parse(cached);

  const profile = await db.query('SELECT * FROM profiles WHERE user_id = $1', [userId]);
  await redis.set(`user:${userId}:profile`, JSON.stringify(profile), 'EX', 60);
  return profile;
}
```
*Cache-aside: check the cache first, fall back to the database on a miss, repopulate before returning.*

---

**BUYS (what the cache gives us)**

| What | Specifics |
|------|-----------|
| Lower read latency | Profile reads from Postgres average 8–12ms under current load. Cache hits would be sub-millisecond. |
| Reduced Postgres load | Under peak load, profile reads account for ~40% of total query volume. Offloading these extends the runway before we need to scale the database. |
| Horizontal read capacity | Cache nodes are cheap and stateless to add. Database connections are expensive and limited. |
| Isolation | If the profile service gets a traffic spike, it absorbs against the cache rather than the database, protecting unrelated write paths. |

---

**COSTS (what the cache takes from us)**

| What | Specifics |
|------|-----------|
| New operational dependency | We now provision, monitor, handle failover for, and wake up at 2am for Redis. This is real labor, not a one-time cost. |
| Cache invalidation surface area | Every place that writes to a user profile must now also invalidate or update the cache entry. We currently have 4 write paths. Missing one creates stale data bugs that are hard to reproduce. |
| Eventual consistency | Cache TTL means profile reads may be up to N seconds stale. Acceptable for display name and avatar. Not acceptable for subscription status or account flags that gate feature access. |
| Complexity in correctness testing | Tests that previously needed only Postgres now need a Redis fixture or mock. Integration test setup becomes more involved. |
| Time to ship | Estimate 2–3 days to instrument correctly: connection pooling, serialization, TTL configuration, invalidation hooks, monitoring dashboards. |

---

**Conditions under which the cache wins**

- Read/write ratio on user profiles is above roughly 8:1 (currently ~15:1, so this holds).
- Profile data can tolerate up to N seconds of staleness for *display* fields — and we can enumerate which fields are display fields vs. gating fields, and cache only the former.
- The team has someone who has operated Redis before, or is willing to invest time in the learning curve.
- The Postgres connection pool is approaching saturation (currently at ~60% peak utilization — not yet critical, but directionally heading there).

**Conditions under which staying on direct Postgres wins**

- The team is already stretched thin and cannot absorb a new operational dependency.
- The profile data cannot be split into "safe to cache" and "never cache" buckets — if subscription status and display name live in the same object and both need to be served, partial caching creates more bugs than it saves latency.
- Read latency is not currently a user-facing problem (if the 8–12ms is well inside the overall page load budget and users are not complaining).
- The Postgres connection pool has plenty of headroom and traffic is not growing rapidly.

---

**No recommendation yet.** This note is an input to a decision conversation, not the decision itself. The conditions section is what makes it useful: someone reading this can check the conditions against reality and see which column applies to their situation.

---

This is the full artifact for Rung 1. Notice what it does not contain: no conclusion, no "therefore we should," no statement that one option is better. Those come later. Right now, the only goal is to prove you can map both sides of a trade without your conclusion leaking into the description.

If you find yourself unable to fill the COSTS column for your preferred option, that is a red flag — not that the option is wrong, but that you have not thought hard enough. Every architecture option has real costs. If you cannot name them, you do not understand the option well enough to recommend it.

---

## Pitfalls

### Pitfall 1: Stopping at "it depends"

The fix: treat "it depends" as the *start* of your answer, not the end. After you say "it depends," immediately ask yourself: "on what, specifically?" Write the list. If you cannot write at least three specific factors, you have not thought it through yet.

### Pitfall 2: Listing only the BUYS for your preferred option

When people have already decided what they want to do, they unconsciously fill the BUYS column for that option generously and the COSTS column meagerly. The reverse happens for the option they do not like.

The fix: write the COSTS column first for your preferred option. It is harder, but it forces honesty. Then get a second opinion: show your tradeoff note to someone who does not share your preference and ask them what you missed in the COSTS column.

### Pitfall 3: Generic entries in either column

"Complexity" is not a cost. "Performance" is not a benefit. These are category labels, not entries. Generic entries sound credible but carry no information — you cannot evaluate them against your situation.

The fix: for every entry, ask "how?" and "how much?" until you arrive at a concrete mechanism. "Complexity" becomes "a new failure mode where cache and database diverge, which manifests as intermittent incorrect data that is hard to reproduce in testing." That is a real entry.

### Pitfall 4: Treating constraints as requirements

A constraint is a fixed boundary; a requirement is something you optimize toward. Confusing them leads to designing for goals you cannot actually move.

The fix: before you start filling the tradeoff note, write down your constraints separately. "We have two engineers, a $300/month infrastructure budget, and a six-week deadline." These constrain the solution space *before* comparison. An option that requires a dedicated platform engineer to operate is eliminated by constraint, not compared against.

### Pitfall 5: Confusing preferences with conditions

"I find Kafka easier to reason about than polling" is a preference. "Kafka is the right choice when you have multiple downstream consumers that need independent replay and you need to decouple producer throughput from consumer throughput" is a condition. Preferences belong to you; conditions belong to the situation.

The fix: when writing the conditions section, remove the word "I" entirely. If a condition cannot be stated without reference to your personal experience or taste, rewrite it as an objective property of the situation, or discard it.

### Pitfall 6: Anchoring on the option you heard about most recently

The last conference talk you attended, the last blog post you read, the last company whose architecture you studied — these all bias your pattern-matching. If you find yourself reaching for the same solution across radically different problems, that is anchoring.

The fix: before comparing options, write down the situation first (constraints, requirements, conditions). Then generate options. Do not evaluate an option you have not yet stated. This forces you to derive the options from the situation rather than searching for situations that justify your preferred option.

---

## Terms Used

- **Architecture tradeoff** — a choice between options where each option buys some qualities and costs others; there is no option that dominates on all dimensions.

- **Functional requirement** — a description of what the system must *do*: a behavior, a feature, a capability. Testable as pass/fail.

- **Non-functional requirement** (quality attribute, -ility) — a description of how well the system must perform its function: latency, throughput, availability, security, maintainability, etc. These are the things being traded in most architecture decisions.

- **Constraint** — a hard boundary that eliminates options before comparison begins. Budget, team size, regulatory requirements, existing infrastructure, fixed deadlines.

- **Load** — the volume and pattern of work the system must handle: requests per second, data volume, concurrency, burst vs. steady, read-heavy vs. write-heavy.

- **Preference** — a liking for an option that is personal to the engineer, not grounded in the situation. Valid as a tiebreaker; not valid as a primary driver.

- **Decision** — a choice made against explicitly stated criteria, traceable back to specific conditions in the situation.

- **BUYS column** — the explicit list of what an option gives you: the qualities it improves, the problems it solves, the risks it reduces.

- **COSTS column** — the explicit list of what an option takes from you: the complexity it adds, the risks it introduces, the time and money it requires, the -ilities it trades away.

- **Conditions** — the specific circumstances under which one side of a trade outweighs the other. The answer to "it depends — on what?"

- **Tradeoff note** — the artifact for this rung: a structured short document that names a specific choice, fills both columns, and states the conditions under which each side wins. No recommendation.

- **Scalability** — the ability to handle increasing load without proportional degradation in quality.

- **Availability** — the fraction of time a system is operational and accessible to users.

- **Reliability** — the consistency with which a system produces correct results.

- **Maintainability** — the ease with which a system can be understood, changed, and extended by engineers.

- **Operability** — the ease with which a system can be monitored, debugged, and recovered during incidents.

- **Cache invalidation** — the process of removing or updating cached data when the underlying source data changes, so stale data is not served. One of the famously hard problems in distributed systems.

---

## Going Deeper

**What to read next:**

- Pat Helland, "Life Beyond Distributed Transactions" (2007) — a short, readable paper by a Microsoft engineer who shipped transaction systems for decades. It demonstrates tradeoff thinking at expert depth on one of the hardest problems in distributed systems. You do not need to understand all of it now; read it to see what the mature version of "it depends" looks like in writing.

- "Designing Data-Intensive Applications" by Martin Kleppmann, Chapter 1 — the first chapter is the best single overview of what non-functional requirements look like in practice for backend systems. It defines reliability, scalability, and maintainability with more precision than most definitions you will find elsewhere.

- The C4 model (c4model.com) — a lightweight notation for sketching the thing you are making tradeoffs about. You cannot evaluate the costs of a coupling decision if you cannot draw the coupling. This is not required for Rung 1, but it is worth a one-hour skim.

**Practice:**

Take three architecture decisions you have made in the last six months — or three that you see in your current codebase. For each one, write a tradeoff note using the artifact skeleton above. Do not go back and reconstruct the reasoning that justified the original choice; instead, try to write the note fresh, as if you were deciding today. Notice which COSTS columns are hard to fill. The hard ones are where your understanding has gaps.

**Bridge to Rung 2:**

Now that you can analyze a single choice in isolation, the next question is: what *kinds* of choices recur in backend systems? Before you can apply the tradeoff discipline systematically, you need a map of the terrain — the recurring forks that appear in almost every system at some point. That is what Rung 2 gives you: the vocabulary and the lay of the land, so you can recognize these decisions when they appear in your own work, before they have already been made by inertia.
