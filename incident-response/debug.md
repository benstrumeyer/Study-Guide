# Incident Response: Debugging at Staff Level

> Debugging a live incident is a different sport from debugging at your desk — the clock is running, users are bleeding, and the goal is to stop the harm *before* you understand it. This is how a staff engineer stays fast and sequential when adrenaline wants them scattered.

Ordinary debugging says: understand, then fix. Incident debugging inverts it — stabilize, then understand. Everything below assumes the fire is live and the meter is running. The satisfying detective work is real, but it happens *after* the bleeding stops, from the safety of a healthy system. Confusing the two is the single most expensive mistake in this domain.

---

## How this layer fails

Incidents have characteristic shapes. Learn the taxonomy and half your triage is pattern-matching against fires you've seen before:

- **Change-triggered failures.** A deploy, config push, flag flip, or dependency bump broke something. This is the *most common class by a wide margin* — which is why "what changed?" is the default first question. The tell: the harm's start time lines up with a change marker.
- **Saturation / resource exhaustion.** A pool, queue, disk, connection limit, memory ceiling, or thread pool fills up. These are insidious because they build *gradually* then fail *suddenly* — the graph looks fine, fine, fine, then falls off a cliff when the last unit is consumed. The trigger (a traffic rise, a slow leak) often predates the symptom by a long way.
- **Cascading / dependency failures.** One service's failure propagates: it slows down, its callers pile up retries, the retries amplify the load, and the failure climbs *upstream* toward the user. The scariest-looking service (the one users hit) is frequently the *last* to fall, not the cause.
- **Gray failures / partial degradation.** The system is neither up nor down — it's up for most, broken for some. One region, one shard, one tenant, one code path. Aggregates hide these completely; they're reported by users before they're reported by monitors.
- **Capacity / load failures.** Demand simply exceeded what the system can serve — a traffic spike, a thundering-herd retry storm, a viral event, a batch job colliding with peak. Nothing "broke"; the system met a wall it was never sized for. See [../queueing-theory-capacity-planning/_index.md](../queueing-theory-capacity-planning/_index.md).
- **External-dependency failures.** A third party, a cloud provider's managed service, a payment processor, a DNS resolver, an expired certificate. Your code is innocent and there's often nothing to roll back — mitigation means failing over or degrading gracefully, not fixing.
- **Data-corruption / poison failures.** A bad record, a malformed message, a corrupt cache entry that every consumer chokes on. Uniquely dangerous because *restarting doesn't help* and *rolling back code doesn't help* — the poison is in the data, and it re-breaks the healthy code you just restored.
- **Silent / undetected failures.** No alert fired; users found it first. The failure mode nobody instrumented. These indict your monitoring as much as your system, and they're the ones where a green dashboard actively lies to you.

---

## The triage sequence — the first fifteen minutes

There is an order, and the order has reasons. Run it every time, on autopilot, the way [L02](./lessons/L02-triage-loop-acknowledge-assess-act.md) drills:

**First — acknowledge and size, not diagnose.** Before any investigation, answer the four assess questions: is it real, how bad, how wide, getting-worse-or-better. *Why first:* the size determines the response. A worsening full outage summons an incident commander and a rollback; a flat cosmetic glitch does not. You cannot right-size a response you haven't measured, and diving into a debugger before sizing means nobody's minding the overall picture while you're heads-down.

**Second — "what changed?"** Open the deploy/config/flag history and correlate against the *begin* time of the harm. *Why second, before any deep technical investigation:* because it's the highest-probability answer *and* it points straight at the fastest mitigation. If a change landed at the elbow of your error graph, you may be able to roll back and end the incident before you've formed a single hypothesis about the actual bug. Skipping this to go debug the code is how a twenty-minute incident becomes four hours.

**Third — is it *my* system or something downstream?** Follow the failure toward its source: check the health of what you depend on before you tear apart your own code. *Why third:* half of "our service is broken" incidents are actually "our dependency is broken and we're the messenger." Confirming your dependencies are healthy either exonerates them or hands you the real culprit — and it's cheap to check.

**Only then — form a hypothesis and investigate.** Now, with size known, change ruled in or out, and dependencies checked, you can reach for traces and logs with a *specific question*. *Why last:* deep investigation is the slowest step and the easiest to lose an hour inside. You earn the right to do it only after the fast, high-probability checks above have failed to hand you a mitigation.

The whole point of the ordering is **expected-value-per-minute.** The early moves are fast and frequently decisive; the later moves are slow and only sometimes necessary. You spend the incident's most precious minutes on the highest-yield questions first.

---

## Localizing the fault

The core move is always the same: **cut the search space in half, then half again.** The domain-specific art is *which* axis to bisect on.

- **Bisect on time.** When did it start — *exactly*? Pin the begin time from the timeline, then look at *only* what changed in the window right before it. Everything outside that window is noise. This is the most powerful cut available, because it collapses "the whole system" into "the handful of things that changed at 14:02."
- **Bisect on topology.** Is it one region or all regions? One host or the fleet? One shard or every shard? One tenant or everyone? Each answer halves the space and points at a cause: one host → that host's hardware or state; one region → a regional dependency or deploy; one tenant → their data or their config; everyone → a global change or shared dependency.
- **Bisect the request path.** Follow one failing request end-to-end with a trace or correlation ID. Each hop is either healthy (eliminate it and everything before it) or the point where things go wrong (your search is now one service instead of twenty). This is the fastest way to turn a whole-system symptom into a single-hop suspect.
- **Bisect on population.** Who's affected versus who isn't? If paying customers fail but free users don't, the difference *is* the clue — a code path, a feature flag, a data shape that only the affected group hits. The contrast between victims and survivors names the variable.
- **Bisect by mitigation.** Sometimes the fastest way to localize is to *try the undo and watch.* Roll back the suspect change; if the harm stops, you've localized *and* mitigated in one move. This is legitimate — during a live incident, a rollback that confirms your hypothesis is worth more than an elegant proof that doesn't stop the bleeding.

---

## The hard bugs

Every domain has its nightmares — the ones that eat hours and humble smart people. Here's how a staff engineer corners the classics of *this* domain:

**The cascade that hides its origin.** Everything is on fire, alerts are screaming across a dozen services, and the loudest failure is the one nearest the user — which is the *last* domino, not the first. *How you corner it:* order the alerts by **when they first fired** and walk *backward* to the earliest. The failure that started before all the others, furthest downstream, is your cause; everything after it is a symptom. Resist the pull of the scariest stack trace — scary usually means *late*, not *causal*.

**The poison message / corrupt-data bug.** You restart the service; it dies again. You roll back the code; it still dies. Healthy code keeps breaking on the same bad input. *How you corner it:* recognize the signature — *the fix that should work, doesn't, repeatedly.* That pattern means the fault is in the *data*, not the code. Mitigation shifts entirely: quarantine or skip the poison record, drain the bad message off the queue, invalidate the corrupt cache entry — you must remove the poison, because restoring known-good code just feeds it back into the grinder.

**The gradual saturation that fails as a cliff.** For an hour everything looks healthy, then it collapses in ninety seconds. *How you corner it:* stop looking at the moment of collapse and look at the *slope* leading up to it. A resource climbing steadily toward a ceiling — connections, memory, queue depth, disk — was the real story; the cliff is just where it hit the wall. The trigger (the traffic rise or the leak that started the climb) is where the mitigation lives, not the moment of failure.

**The prod-only failure that won't reproduce.** It breaks in production and nowhere else — not in staging, not on your laptop. *How you corner it:* the cause is, by definition, in what production *has that other environments don't* — real traffic volume, real data shapes and skew, real concurrency, real dependency versions, real scale, real time-of-day effects. Stop trying to reproduce it small; enumerate the production-only differences and test hypotheses against them. The bug isn't hiding — you're just looking in an environment that lacks the condition that triggers it.

**The clock and expiry bug.** Nothing changed, no deploy shipped, and it broke anyway — at a suspiciously round time. *How you corner it:* when there's *no* recent change but a sudden failure, widen "what changed?" to include changes that happen *on their own schedule*: a certificate expiring, a token or credential rotating, a leap in load at a daily peak, a cron job firing, a timezone/DST boundary, a counter overflowing, a retention window elapsing. Time itself is a change agent. See [../time-clocks-timezones/_index.md](../time-clocks-timezones/_index.md).

---

## False trails

Symptoms in this domain that reliably send people at the *wrong* cause:

- **The scariest stack trace.** The loudest, ugliest error is usually a *downstream symptom* — a timeout caused by something upstream that logged something mild or nothing at all. Chasing the scary trace debugs the victim, not the attacker.
- **"Nothing changed."** People say this and mean "*I* didn't deploy." But config pushes, flag flips, dependency auto-upgrades, a platform team's change, and time-triggered events (expiries, cron, peak load) are all changes. "Nothing changed" is a hypothesis to *disprove*, never a fact to accept.
- **The green dashboard.** A healthy aggregate over a million users cannot see the one region, shard, or tenant that's fully down. When a human reports pain the graph denies, the graph is averaging away the victim — believe the human and drop to per-request tools.
- **The recent-restart red herring.** Someone restarted a service and it "got better," so the restart gets the credit. Often the incident was *already* recovering (the bad deploy finished rolling out, the traffic spike passed) and the restart was a coincidence. Correlation with a manual action is not proof it was the cure — and if you believe it was, you'll "fix" future incidents by restarting things that didn't need it.
- **The correlated-but-innocent deploy.** A deploy landed near the incident and becomes the prime suspect — but *near* isn't *at*. Check whether the harm's begin time actually aligns with the deploy, or merely happened the same afternoon. Rolling back an innocent deploy costs you time and doesn't stop the bleeding.
- **The symptom that migrated.** You mitigate the thing that's screaming and a *new* thing starts screaming — and you conclude your fix caused it. Often you just *revealed* the next bottleneck that was always there behind the first. Load-shedding one chokepoint exposes the next one downstream; that's progress, not a new bug.

---

## When to stop debugging

The hardest judgment in the domain, and the one that most separates staff from senior: **knowing when to stop trying to understand and just stabilize.**

The rule from [L04](./lessons/L04-mitigate-first-diagnose-later.md) is *mitigate first* — but under pressure the pull to keep diagnosing is enormous, because you're *so close* to understanding it. Staff engineers set a tripwire and honor it: **if users are actively harmed and you have a known-good state to return to, stop root-causing and get there.** A rollback you didn't strictly need costs minutes; the clever in-place fix you're chasing might cost an hour and make things worse. When in doubt, restore known-good and diagnose from safety — the bug will still be there to study once nobody's bleeding.

Concretely, stop debugging and mitigate when: the harm is severe and *worsening*; you have a cheap, reversible undo available (rollback, flag, failover); your diagnosis has run past a time budget you set at the start (say, "if I don't understand this in ten minutes, I roll back"); or you notice you're on your third speculative fix with no confirmed hypothesis — that's thrashing, and thrashing means it's time to retreat to known-good.

**Preserving evidence while you stabilize** is the staff refinement that keeps mitigation from destroying the postmortem. Before you roll back, restart, or clear the poison — *capture the crime scene.* Snapshot the current dashboards, save the relevant logs and traces, note the exact timestamps, grab a copy of the corrupt data or the bad config before you delete it, screenshot the error. Mitigation frequently erases the very evidence you'll need in [L07](./lessons/L07-reconstructing-the-timeline.md)'s timeline and [L08](./lessons/L08-the-blameless-postmortem.md)'s postmortem — the restarted process forgets its state, the cleared queue loses the poison message, the rolled-back deploy hides what it did. Ten seconds of "let me grab these logs before I restart" buys you an hour of understanding later. Then stabilize without guilt: you've stopped the harm *and* kept the ability to learn from it, which is the whole job.

---

## See also

- [tools.md](./tools.md) — the instrument panel these techniques operate
- [concepts.md](./concepts.md) — the ten-rung ladder from page to postmortem
- [../debugging/_index.md](../debugging/_index.md) — systematic debugging discipline for the calmer desk-side cousin of this work
- [../resilience-failure-handling/_index.md](../resilience-failure-handling/_index.md) — designing systems that fail in the shapes named above, gracefully
- [../sre-reliability-engineering/_index.md](../sre-reliability-engineering/_index.md) — the reliability practice this debugging lives inside
