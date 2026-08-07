# The Coexistence Problem: Why You Can't Change Two Things at Once
> A live system can never change atomically — old and new code always overlap during a deploy, and downtime is just the naive escape from that overlap.

**Tier:** 1/10 - The Coexistence Problem | **Lesson handle:** `the-coexistence-problem`

## Intuition

Picture a highway crew repainting lane lines. You cannot simply erase the old lines and paint new ones in the same instant — for some stretch of time, both sets of markings exist on the same road while cars from both "before" and "after" drive over it. The crew's actual job isn't "change the lines," it's "manage the period where both sets of lines are visible and make sure no car gets confused." Downtime is the equivalent of closing the highway to repaint it in private, then reopening it — simple, safe, and something drivers can only tolerate so often.

Software deploys have the exact same shape. You never flip a system from "old version" to "new version" at a single point in time. You flip *some* of it — one process, one pod, one connection — while the rest is still running the old version. For the duration of that flip, both versions are live simultaneously, talking to the same database, serving the same users, sometimes even talking to *each other*. That overlap window is not an edge case to be minimized away. It is the actual terrain zero-downtime engineering operates in. Every technique in this guide — expand/contract, dual-write, feature flags, rolling deploys — is a strategy for surviving that overlap safely. None of them make the overlap disappear, because it can't.

## What's actually happening

Start with the physical reality of a deploy. Say you run four instances of an API server behind a load balancer, and you're rolling out version 2 to replace version 1. Best case, a deploy tool takes instances down one at a time, replaces them, and brings them back up. At the midpoint of that rollout, two instances run v1 and two run v2. A request landing on any of the four gets routed to whichever version happens to be up on that instance. There is no global switch. There is a *ragged edge* — a period, usually seconds to minutes, sometimes longer, where the fleet is a mix.

Now widen the lens. It's not just your application instances that are mixed-version. Consider everything touching a single logical "change":

- **The database** is one shared resource that both v1 and v2 instances read and write during the rollout. If v2 expects a new column that v1's writes don't populate, v1's rows are incomplete data as far as v2 is concerned.
- **In-flight requests** started against v1 may still be executing (a long-running transaction, a multi-step checkout flow, a websocket connection) when v2 goes live elsewhere. The client's *session* can straddle the deploy boundary even if no individual request does.
- **Caches and queues** hold data or messages produced by one version that get consumed by the other. A message enqueued by v1 in the old shape gets dequeued by a v2 worker expecting the new shape.
- **Clients you don't control** — mobile apps, third-party integrations, other teams' services calling your API — are running whatever version they installed, which could be days or months old. They don't deploy on your schedule at all. From their point of view, *every* moment is a coexistence window, indefinitely.

This is the core fact this whole guide is built on: **atomic cutover across a distributed system is not a hard engineering problem to solve — it's a physical impossibility to route around.** You cannot make every server, every open connection, every queued message, and every remote client change state at the same instant, because "the same instant" doesn't meaningfully exist across independent machines communicating over a network with nonzero latency. Even a single machine can't do it cleanly — a process serving a request when you `SIGTERM` it either finishes that request against old assumptions or gets killed mid-flight.

Downtime is the naive way people historically dealt with this: stop *everyone*, change the code and data, start *everyone* back up on the new version simultaneously. It "solves" the coexistence problem by making the overlap window include zero live traffic. That's a legitimate technique — it's simple, and for genuinely rare, genuinely low-stakes changes it's sometimes the right call (rung 10 in this guide covers when a maintenance window is the honest answer). But it purchases atomicity by paying with availability, and most systems today — anything with users in multiple timezones, anything with an SLA, anything where "we're down for ten minutes" is a headline — can't spend that currency.

The alternative isn't "avoid the overlap." It's "make the overlap survivable." That reframe is the single most important mental model in this entire guide:

> **Common misconception:** "Zero-downtime deployment" means finding a clever trick that lets you swap the code instantaneously. It doesn't — there is no such trick. Zero-downtime deployment means *designing every change so that the old and new versions can correctly coexist for a while*, so that the (unavoidable) overlap period never produces a wrong result, a dropped request, or a corrupted record.

Once you accept that overlap is mandatory, the engineering question changes shape entirely. It's no longer "how do I change the database schema" — it's "what does the database look like to a v1 process and a v2 process at the same moment, and are both of their assumptions still true?" It's no longer "how do I deploy the new API" — it's "what happens when a v1 client calls the v2 API, and a v2 client calls the v1 API, during the rollout?" Every later rung in this ladder — additive migrations, batched backfills, dual-write/dual-read, flagged cutovers, tolerant API readers — is a specific answer to variations of that one question.

```mermaid
sequenceDiagram
    participant Client
    participant LB as Load Balancer
    participant V1 as Instance (v1)
    participant V2 as Instance (v2)
    participant DB as Shared Database

    Note over V1,V2: Rolling deploy begins — both versions live
    Client->>LB: request A
    LB->>V1: routed to v1
    V1->>DB: read/write (old shape)
    Client->>LB: request B
    LB->>V2: routed to v2
    V2->>DB: read/write (new shape)
    Note over DB: DB must satisfy both v1 and v2 assumptions at once
    V1-->>Client: response A
    V2-->>Client: response B
```
**Both versions hit the same database during the rollout — the data shape has to be valid for whichever version reads it next, not just the one that wrote it.**

Three things make the coexistence window longer and riskier than people expect, and each maps to a specific later rung:

1. **Deploys aren't instantaneous even for your own fleet.** Rolling deploys, health checks, and connection draining all deliberately stretch the transition out over time — because doing it slowly and checkably is safer than doing it all at once (rung 4).
2. **Data outlives code.** A row written under the old schema doesn't spontaneously update itself when you ship new code. Migrating existing data is a separate, often much longer-running process layered on top of the code deploy (rungs 5-7).
3. **Some clients never "finish" upgrading on your timeline.** A mobile app on an old version, a partner's integration, a browser tab left open overnight — these extend the coexistence window from minutes to indefinitely (rung 9). You cannot assume the old version ever goes away.

## The workflow (copy this)

This rung is diagnostic, not implementational — there's no migration to write yet. The "workflow" here is the habit of *seeing* the coexistence window before you touch anything, so you know what you're actually planning for in the rungs that follow.

1. **Name every surface that will run mixed versions during this change.** Not just "the app servers" — enumerate: app instances, background workers, the database, caches, message queues, and any external client (mobile, partner API, other internal service).
2. **For each surface, estimate how long it stays mixed.** App instances: minutes, bounded by your deploy tool. Database rows: until the backfill finishes — could be hours. Mobile clients: weeks to indefinite, bounded by app-store adoption curves you don't control.
3. **For each surface, ask: "what does the old version assume that the new version violates, and vice versa?"** This is the question every later rung answers with a technique. Write the assumption down in plain language before reaching for a solution — e.g., "v1 assumes column `email` is never null; v2's write path leaves it null until backfilled."
4. **Rank surfaces by how long they stay mixed.** The longest-lived overlap (usually: uncontrolled external clients, or unbackfilled data) is your actual constraint. Design for that one, not for the optimistic case where everyone upgrades instantly.
5. **Decide, explicitly, whether zero-downtime is actually required for this change.** If the longest-lived overlap surface makes safe coexistence disproportionately expensive relative to the change's value, a maintenance window may be the honest, cheaper answer. Don't default to it, but don't rule it out reflexively either — that's rung 10's call to make with full information.

## Produce the artifact

Before starting the next rung, produce a short **Coexistence Map** for a real (or realistic) change you're planning — the column-rename example this whole guide builds toward is a fine choice even at this early stage.

Write a table with one row per surface:

| Surface | Stays mixed for | Old-version assumption | New-version assumption | Conflict? |
|---|---|---|---|---|
| App instances (rolling deploy) | ~5 min | reads column `user_name` | reads column `full_name` | yes — column doesn't exist yet |
| Background workers | ~5 min | same as above | same as above | yes |
| Database rows | until backfill completes | `user_name` populated | `full_name` populated | yes — most rows have neither yet |
| Mobile app (native client) | weeks (adoption curve) | calls API expecting `user_name` field | — | API must keep serving `user_name` long after `full_name` exists |
| Internal reporting service (other team) | until they redeploy, on their schedule | reads `user_name` from an event | — | event schema must keep old field for an unknown period |

You don't need solutions in this table yet — just honest identification of every place old and new will overlap, and how long. This table is what the next nine rungs individually resolve, one surface and one technique at a time. Keep it; you'll extend it as you learn expand/contract, compatible changes, and deploy mechanics.

## Pitfalls

- **Assuming "the deploy" is the only coexistence window.** Engineers often design carefully around the few minutes of a rolling deploy and then completely forget that the *data* written by the old version sticks around until someone migrates it — sometimes for days.
- **Forgetting clients you don't control.** It's easy to reason about your own fleet ("all my servers will be on v2 within 5 minutes") and forget that a mobile app version can live in the wild for months. If your change breaks old clients, "deploy is done" doesn't mean "coexistence is over."
- **Treating downtime as the "safe default" out of habit rather than a deliberate choice.** Reaching for a maintenance window because it's familiar, not because you evaluated the actual cost of the alternative, skips the reasoning this whole guide is trying to build.
- **Reasoning about "old vs. new" as two clean states instead of a spectrum.** During a real rollout, you don't have "old" and "new" — you can have multiple app versions live simultaneously if a deploy is interrupted or a canary is left running, plus data written across several different schema versions if backfills lag behind releases. Design for *N* coexisting versions being plausible, not just 2.
- **Only thinking about your writes, not your reads.** People fixate on "will the new code write the right thing" and forget "will the old code, still running elsewhere, correctly read what the new code just wrote" — and vice versa. Both directions have to hold.

## Terms used

- **Coexistence window** — the span of time during which old and new versions of code, schema, or data are simultaneously live and must both function correctly.
- **Rolling deploy** — a deploy strategy that replaces fleet instances gradually rather than all at once, which is *why* mixed-version windows exist even for changes you fully control (detailed in rung 4).
- **Mixed-version fleet** — the state of a system where some instances run the old code and some run the new code at the same time.
- **Atomic cutover** — an instantaneous, all-at-once switch from old to new; the thing this rung argues is not achievable across a distributed system.
- **Maintenance window / downtime deploy** — deliberately taking a system offline to make a change without needing to handle coexistence at all.

## Going deeper

- Look at your own team's deploy tooling (Kubernetes rolling update, ECS deployment, whatever you use) and find the actual knobs that control how long a rollout takes and how many old/new instances coexist at once (e.g., `maxSurge`/`maxUnavailable` in Kubernetes). Seeing the literal configuration that creates the coexistence window makes the abstract idea concrete.
- Next rung (Parallel Change) turns this diagnostic mindset into the concrete expand-migrate-contract technique — the default shape almost every other rung specializes.
- If you want the client-side extreme of this problem before you get there, skim ahead conceptually to rung 9 (API & Event Evolution): mobile clients are the sharpest illustration of "the old version never fully goes away."

## Check yourself

1. Why is atomic cutover across a distributed system not achievable, even in principle?
2. Name three different "surfaces" (besides app servers) that can independently stay in a mixed old/new state, and give a realistic estimate of how long each one's coexistence window lasts.
3. What's wrong with reasoning about a rollout as "old version" and "new version" as if they were the only two possible states in the system at any moment?
4. Why isn't a maintenance window a *mistake* — when might it actually be the correct, honest engineering decision?
5. In your own words, restate the reframe this rung argues for: instead of asking "how do I change X," what question should you ask instead?

<details><summary>Answers</summary>

1. "The same instant" doesn't exist across independent machines connected by a network with nonzero latency — there's no shared clock tick at which every server, connection, and queued message can be told to switch simultaneously. Any attempt to synchronize a swap still has a window where some parts have flipped and others haven't.
2. Examples: the database (mixed until backfill completes, can be hours), message queues (mixed until all in-flight messages produced under the old shape are drained), external/mobile clients (mixed for weeks or indefinitely, since you don't control their upgrade schedule), caches (mixed until entries expire or are invalidated).
3. A real rollout can have more than two versions coexisting — an interrupted deploy, a lingering canary, or data written across several historical schema versions all mean you may be dealing with N-way coexistence, not a clean two-state transition. Designing only for "old vs. new" misses states that actually occur in production.
4. Downtime is legitimate when the change is rare, low-stakes, and the cost of building safe coexistence (extra migration phases, dual-write plumbing, compatibility code) clearly outweighs the cost of a short, well-communicated outage. It becomes a mistake only when it's chosen reflexively, without weighing it against the alternative.
5. Instead of "how do I change X," ask "what does the old version assume, what does the new version assume, and are both assumptions still true during the period both are running?" Every zero-downtime technique in this guide is a way of making that overlap period safe rather than trying to eliminate it.

</details>

## TL;DR

- A live, distributed system can never flip from old to new atomically — the "same instant" doesn't exist across independent machines on a network.
- The coexistence window (old and new code/schema/clients running simultaneously) isn't an edge case — it's the normal condition every deploy passes through.
- Different surfaces stay mixed for wildly different durations: app instances (minutes), database rows (until backfilled), external/mobile clients (weeks to indefinite).
- Downtime "solves" the problem by removing live traffic from the overlap window — a valid but expensive technique, not a way of avoiding the underlying physics.
- The core reframe: stop asking "how do I change X," start asking "what do the old and new versions each assume, and does that assumption still hold while both are running?"
- Every later rung in this guide (expand/contract, compatible changes, deploy mechanics, backfills, dual-write, flagged cutover, API evolution) is a specific technique for making one kind of overlap survivable — none of them eliminate the overlap itself.
- Before designing a change, map every surface that goes mixed-version, how long it stays mixed, and what old vs. new each assumes — that map is your actual design constraint.
