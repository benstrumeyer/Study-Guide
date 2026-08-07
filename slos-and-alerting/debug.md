# SLOs, Error Budgets & Alerting: Debugging at Staff Level

> When the reliability apparatus itself misbehaves — the SLI lies, the pager screams at nothing, the budget drains for no reason — you are debugging the *measurement*, not just the service. This is the playbook for cornering those bugs without burning the very budget you're trying to protect.

Most debugging guides assume the thing you're chasing is a broken feature. In this domain the thing you're chasing is often the *instrument*: an SLI that reads red while users are fine, an alert that pages for a metric that itself broke, a burn-rate rule that's mathematically correct and operationally useless. The whole job leans on the vocabulary from [concepts.md](./concepts.md) — SLI, SLO, error budget, burn rate, symptom vs. cause — so if those aren't reflexes yet, start there. Everything below assumes you can already name which link of the chain you're standing on.

The staff-level distinction: a junior debugs the outage; a staff engineer also asks *"did my measurement tell the truth about that outage, and if not, that's a second bug."* Both matter. This page covers both, because in this domain they're tangled together — you are frequently using a possibly-broken instrument to diagnose a possibly-broken service, and untangling which is which is the actual skill.

---

## How this layer fails

The failures here are not generic crashes. They are characteristic pathologies of a *measurement-and-notification* system laid over a live service. Learn to recognize them by shape:

- **The lying SLI.** The number is green and users are hurting, or the number is red and users are fine. The instrument disagrees with reality. Almost always this is a *valid-set* or *vantage-point* bug (Rung 3, [L03](./lessons/L03-writing-a-good-sli.md)): you're counting health-check pings as real traffic, measuring at the load balancer and missing the client, or including cancelled requests that inflate the denominator. The SLI is computing *something* precisely — just not the thing users feel.
- **Alert fatigue collapse.** The pager fires so often for things that didn't matter that responders are trained to swipe it away half-asleep — and the one page that mattered gets the same dismissive swipe (Rung 7, [L07](./lessons/L07-symptoms-not-causes.md)). This is a slow-motion failure of the *whole* alerting system, and it looks like "our on-call is careless" when it's really "our alert set is noise."
- **The metric-broke-not-the-service page.** A scrape gap, a dropped exporter, or a relabeling change makes the metric read zero traffic. Depending on how your query is written, zero traffic reads as either *perfect health* (division by a tiny denominator) or *total outage* (no good events). You get paged for an outage that never happened, or worse, you *don't* get paged for one that did.
- **Burn-rate misfire.** The multi-window, multi-burn-rate scheme (Rung 8, [L08](./lessons/L08-burn-rate-alerting.md)) is subtle math, and it fails in subtle ways: a fast-burn rule with too short a window fires on every harmless blip; a slow-burn rule with too generous a threshold sleeps through a real leak; the short confirmation window is missing, so you cry wolf. The rule is often *arithmetically* right and *operationally* wrong.
- **Window and clock artifacts.** A rolling 28-day window means one bad afternoon lingers in the math for a month (Rung 4, [L04](./lessons/L04-target-and-window.md)); a calendar window resets on the 1st and suddenly your budget looks full for no reason anyone did. Timezone mismatches between the query window and the billing window make a breach appear or vanish depending on where midnight is. The budget "moved" and nobody deployed anything — the *clock* moved.
- **The orphaned alert.** A beautiful burn-rate page fires, wakes the right person, and points at no runbook, or a runbook that describes a system that no longer exists (Rung 9, [L09](./lessons/L09-oncall-runbooks-dashboards.md)). The detection worked; the *response* was never wired. This is a failure you only discover at 3 a.m., which is the worst possible time to discover it.
- **The incoherent program.** Each piece is locally fine and globally broken (Rung 10, [L10](./lessons/L10-reliability-program.md)): a precise SLI nobody set a target for, a budget with no policy so blowing it changes nothing, gorgeous alerts pointing at a numb on-call. Nothing is "wrong" and yet the whole thing doesn't govern behavior. This is the hardest failure to see because every component passes its own test.

---

## The triage sequence — the first fifteen minutes

When a page fires or a number moves, the order you look in is not arbitrary. Each step is chosen to answer the *cheapest disqualifying question first* — the one most likely to tell you "you're chasing a ghost, go back to bed" before you sink an hour into diagnosis.

**First: is the pain real? Confirm user impact before anything else.** Open the SLO/budget dashboard, not the logs. Read the SLI and the burn rate directly. The single most valuable question in this entire domain is *"are actual users actually hurting right now?"* — because if the answer is no, you may be debugging a broken instrument, not a broken service, and the whole tempo changes. You look here first because it's the fastest way to disqualify a false alarm, and false alarms are the *most common* thing you'll be woken for.

**Second: is the instrument trustworthy?** Before you believe the red number, sanity-check the *denominator and the freshness*. Is traffic volume normal, or did it drop to near-zero (a scrape gap masquerading as an outage)? Is the metric fresh, or are you looking at a stale series that stopped updating ten minutes ago? You do this second because a broken instrument will send you diagnosing a phantom, and five seconds of "is this number even alive?" saves an hour of chasing it. Trust the users over the graph, but verify the graph before you trust *it* over the users.

**Third: read the burn rate to set your tempo.** Once you believe the pain is real, the burn rate tells you *how much trouble you're in* and therefore *how fast you must move* (Rung 8, [L08](./lessons/L08-burn-rate-alerting.md)). A fast-burn — tens of times normal — means the budget is draining in real time and you mitigate *now*, root-cause later. A slow-burn means you have hours; you can diagnose calmly. You read this third, after confirming reality, because tempo is the decision that governs every subsequent choice — it decides whether you're in "stop the bleeding" mode or "understand the wound" mode.

**Fourth, and only now: drop to the cause layer.** Diagnostic dashboards, then tracing, then logs. Never a cause first. The reason for this order is the entire thesis of Rung 7: causes are for diagnosis, symptoms are for deciding to care. Reaching for CPU graphs or logs before confirming user impact is how you spend fifteen minutes learning that a disk was 90% full while it was hurting exactly nobody.

The discipline of this sequence is that steps one and two are about *the instrument*, and only steps three and four are about *the service*. Half of your 3 a.m. pages die at step one or two — and knowing that is what lets a staff engineer stay calm while a junior spirals into a codebase that was never the problem.

---

## Localizing the fault — cutting the search space in half

Diagnosis in this domain is bisection, and the domain gives you specific, powerful cuts. Each one halves the space along a different axis:

**Cut One — instrument vs. reality.** The first and most important bisection: is the bug in the *service* or in the *measurement of the service*? Compare two independent vantage points. If real-user monitoring (what the browser felt) disagrees with the load-balancer SLI, the fault is in your instrumentation, not the service (Rung 3). If a synthetic probe on the critical path succeeds while the SLI reads failure, again — suspect the instrument. This one cut routinely eliminates half of all "incidents," because half of them are the apparatus lying.

**Cut Two — by SLI dimension.** A service usually has two or three SLIs — availability, latency, correctness, freshness. *Which one moved?* If availability is fine but latency's p99 blew out, you've already excluded whole classes of cause and pointed at slow dependencies, not errors. If correctness moved but availability didn't, you're serving fast wrong answers — a completely different hunt. The dimension that broke is a signpost pointing at a family of causes.

**Cut Three — by time, against the deploy log.** *When exactly did the number start moving?* Line the inflection point up against your deploy/config-change timeline. A budget that started burning at 14:03 and a deploy that landed at 14:02 is not a coincidence you need a trace to confirm. Most reliability regressions are *someone changed something*; bisecting on time against the change log is the single highest-yield cut, and it's nearly free.

**Cut Four — by slice.** Split the SLI by dimension: region, shard, customer tier, endpoint, client version. Is *all* traffic hurting, or just one region behind one slow database shard, or just one endpoint, or just the users on last week's mobile build? A symptom that localizes to one slice has just handed you the fault domain. The staff move is to have these split-able labels *already on the metric* before the incident — you can't slice by a dimension you didn't instrument.

**Cut Five — request path vs. never-a-request.** Tracing shows you the path of requests that *made it into the system*. If the traces for the failing window look clean, suspect the things that never became a request: DNS failures, TLS handshake deaths, connections dropped at the edge, the CDN. The absence of a trace for the failure is itself a strong cut — it says "look below the instrumentation, at the front door."

---

## The hard bugs

These are the classic nightmares of this domain — the ones that eat afternoons and humble senior engineers. Learn their shape so you recognize them faster than they can hide.

**The heisenbug in the denominator.** Your SLI intermittently reads healthy during a real outage, and you can't reproduce it. The cause: your *valid* set is contaminated in a traffic-dependent way. When a load balancer marks a backend unhealthy, it may stop routing real traffic to it while health-check pings continue — so the denominator fills with pings that all "succeed," diluting the real failures into invisibility. The SLI looks *better* precisely when things are *worse*. A staff engineer corners this by auditing the valid set ruthlessly (Rung 3): strip health checks, synthetic traffic, and cancelled requests out of the denominator, then watch whether the SLI and the user complaints finally agree. If they do, the bug was the instrument all along.

**The scrape-gap phantom outage.** Every few days you get a total-outage page that clears itself in ninety seconds. There was never an outage. The cause: a metrics scrape missed a cycle — the exporter restarted, the network hiccuped, the collector was briefly overloaded — and for that gap the query saw zero events, which your alert expression read as "0% success." A staff engineer corners this by making the query *absence-aware*: distinguish "no data" from "all-bad data," require a minimum sample count before an SLI is even evaluated, and alert on stale metrics separately from bad ones. The fix is to teach the alert the difference between *the service is broken* and *I can't see the service*.

**The slow leak the threshold never catches.** The budget is quietly draining and no page ever fires, because at any given minute the error rate looks almost fine — a fixed 2% threshold never trips, yet over a week you're bankrupt. This is exactly the failure the slow-burn arm of multi-window alerting exists to catch (Rung 8, [L08](./lessons/L08-burn-rate-alerting.md)), and if you only built the fast-burn arm you're blind to it. A staff engineer corners it by watching *budget consumed over a long window*, not instantaneous rate — the leak is invisible in the derivative and obvious in the integral.

**The clock-artifact false breach.** The SLO shows a breach that maps to nothing anyone did — no deploy, no traffic spike. The cause is temporal: a rolling window is still carrying the weight of a bad day three weeks ago, or a calendar window mismatched the billing timezone so "the month" starts at a different midnight than finance thinks, or a daylight-saving shift moved the window boundary. A staff engineer corners this by reconstructing the window arithmetic explicitly — *what exact time range is this number computed over, in what timezone, and what falls inside it?* — and by remembering that in a long rolling window, a single bad day lingers for the whole window length by design (Rung 4). The budget "moved" because the clock moved, not the service.

**The cardinality time-bomb.** Your dashboards go slow, then your recording rules fall behind, then your alerts evaluate on stale data and fire late — during the exact incident when you needed them fast. The cause: a label with unbounded values (a user ID, a full URL with query params, a request ID) exploded the metric's series count, and the whole metrics pipeline is drowning. This is a prod-only bug that never shows in a quiet staging environment. A staff engineer corners it by treating alert-evaluation latency as a first-class signal — if your *monitoring* is slow, that's a reliability bug in the monitoring — and by auditing label cardinality *before* it detonates, because the incident is not the time to discover your metrics store is on its knees.

**The orphaned page at 3 a.m.** The alert fires, wakes the right person, and points at a runbook that describes a service reorganized six months ago. The responder does archaeology instead of mitigation while the budget burns. A staff engineer prevents this rather than corners it: treat "alert without a current runbook" as a half-finished alert that doesn't ship, and edit runbooks in the calm *after* each incident so they get smarter every time (Rung 9, [L09](./lessons/L09-oncall-runbooks-dashboards.md)). When it does happen live, the move is to escalate immediately to someone with the system in their head rather than trusting the stale doc — a wrong-but-confident runbook is more dangerous than none.

---

## False trails

Some symptoms in this domain reliably point the whole room at the wrong cause. Knowing them in advance is worth an hour each time.

- **High CPU / high memory / a hot disk.** The most seductive false trail in the discipline. A cause-based signal screams for attention during an incident, and it is *irresistible* to blame it. But if the SLI is fine, high CPU is hurting no one (Rung 7, [L07](./lessons/L07-symptoms-not-causes.md)). It becomes a clue only *after* a symptom confirms user pain. Chasing the resource graph first is how a whole team spends thirty minutes on a red herring while the actual latency regression sits unexamined.
- **The deploy that "obviously" caused it.** The most recent deploy is the reflexive suspect, and often it's right — but not always. Sometimes the change that started the burn was a *config* change, a feature-flag flip, a downstream dependency's deploy, or a data-driven tipping point (a table finally got big enough to make a query slow) that correlates with your deploy only by chance. Confirm the causal link with the timeline and a slice, don't assume it from recency.
- **"The users are wrong, the graph is green."** When users complain and every graph is green, the overwhelming temptation is to trust the instrument you built and dismiss the users. This is backwards. A green graph is not proof of health; it's proof of *where you happen to be looking*. The discrepancy almost always means your vantage point is wrong (Rung 3) — you're measuring at the load balancer and missing the CDN, the network, or the client. Trust the users; suspect your instruments.
- **The alert name.** An alert called "DatabaseDown" fires and everyone stampedes toward the database. But the alert name is just a string someone typed; it reflects what the author *guessed*, not what's true. Read the actual condition and the actual SLI, not the label. Alerts routed by name instead of by consequence lie about their own meaning.
- **The averaged latency that looks fine.** Someone pulls up mean latency, sees a comfortable 80 ms, and declares latency innocent — while the p99 is a brutal 4 seconds and that's exactly where the frustrated users live (Rung 3). The mean is the one number guaranteed to hide the tail. Any latency claim made from an average is a false trail by construction.

---

## When to stop debugging

The hardest staff judgment in this domain is knowing when to *stop understanding and start stabilizing*. Root cause is seductive; it is also frequently the wrong first thing to chase, because every minute you spend understanding a fast-burn incident is budget you're spending — the very resource the whole discipline exists to protect.

**The rule of thumb: mitigate on burn rate, root-cause on budget remaining.** If the burn rate is high — you're spending tens of times too fast, the budget will be gone in minutes — you *stop debugging and stabilize immediately*. Roll back the suspect deploy, fail over to the healthy region, flip the flag off, shed load. You do the thing most likely to make users stop hurting, even if you don't yet fully understand *why* it's hurting them. A rollback that fixes the symptom without explaining it is a *win* in a fast-burn, because you've stopped the budget bleed and bought yourself the calm to understand it later. The staff engineer who insists on root cause during a fast-burn is spending users' budget to satisfy their own curiosity.

If the burn is slow and the budget is healthy, the calculus flips: you have time, so *understand before you act*, because a blind mitigation might mask the signal you need or introduce a new problem. Slow-burn is where careful diagnosis pays; fast-burn is where it costs.

**Preserving evidence while you stabilize.** The danger of mitigate-first is that the rollback destroys the crime scene — the bad version is gone, the leaking process is restarted, and now you can never learn what happened, guaranteeing a repeat. A staff engineer stabilizes *and* preserves in the same motion: before you kill the bad instance, capture its state (a heap snapshot, the current traces, the log window around the inflection); when you roll back, *record the exact version and time* so the timeline survives; keep one affected instance quarantined-but-alive if you safely can, so there's still a patient to examine after the bleeding stops. The mitigation makes users safe; the evidence capture makes the *next* incident preventable.

**The final handoff to the blameless postmortem.** Stopping debugging live doesn't mean abandoning the root cause — it means *deferring* it to the calm, where it belongs. The lessons feed back into the SLIs, the alerts, the runbooks, and the dashboards, so the system gets measurably smarter after every failure instead of just accumulating scar tissue (Rung 9, [L09](./lessons/L09-oncall-runbooks-dashboards.md)). The mark of a mature reliability practice is not that incidents never happen — it's that the same incident never happens twice, because every mitigate-first decision was paired with an evidence trail that made the eventual root-cause possible.

---

## See also

- [tools.md](./tools.md) — the instruments this playbook wields in anger.
- [concepts.md](./concepts.md) — the ten-rung ladder every move here leans on.
- [../incident-response/_index.md](../incident-response/_index.md) — the wider discipline of running an incident once the page fires.
- [../debugging/_index.md](../debugging/_index.md) — general systematic debugging technique, of which this is the reliability-flavored specialization.
- [../sre-reliability-engineering/_index.md](../sre-reliability-engineering/_index.md) — the broader engineering practice this domain lives inside.
