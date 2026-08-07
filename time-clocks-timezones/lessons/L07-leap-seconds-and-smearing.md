# Leap Seconds and Smearing

> Earth's rotation and atomic clocks disagree; leap seconds are the patch that reconciles them, and that patch has crashed real kernels — smearing is the industry's workaround.

**Tier:** 7/10 - Leap Seconds and Real-World Skew Failures | **Lesson handle:** `leap-seconds-and-smearing`

## Intuition

You already know from Rung 6 that a machine's wall clock drifts and that NTP nudges (or yanks) it back into line. That rung treated UTC as the fixed target everyone is chasing. This rung breaks the last comfortable assumption: **the target itself gets patched.**

Here's the problem in one breath. We define the second two different ways, and they disagree:

1. **The physics second.** Since the 1960s, one second is defined by counting oscillations of a cesium atom. Atomic clocks tick these seconds with astonishing regularity, and TAI (International Atomic Time) is simply the running total — a pure count, no opinions, never adjusted.
2. **The astronomy day.** Humans want "day" to mean one rotation of the Earth, with noon roughly when the sun is highest. But Earth's rotation is not a precision instrument. Tidal friction, molten-core sloshing, glacial melt redistributing mass — the planet speeds up and slows down by milliseconds per day, unpredictably.

If you count exactly 86,400 atomic seconds per day forever, atomic "midnight" slowly walks away from astronomical midnight. Left alone for centuries, your clock would say noon while the sun rises.

UTC is the compromise: it ticks in atomic seconds (so every second is a real, physics-grade second) but occasionally inserts an extra second — a **leap second** — to stay within 0.9 seconds of Earth-rotation time. When one is inserted, the last minute of June 30 or December 31 has 61 seconds, and clocks read the surreal timestamp **23:59:60**.

The handle for this rung: *leap seconds are reality issuing a patch to UTC — smearing is choosing to be slightly wrong smoothly instead of very wrong suddenly.*

Why should a backend engineer care about one extra second every few years? Because an enormous amount of software was written by people who assumed **every minute has 60 seconds** and **time never repeats**. A leap second violates both, simultaneously, on every machine on the planet, at the same instant. It is a scheduled, globally synchronized edge case — and it has taken down real systems at real companies more than once.

## What's actually happening

### Three timescales, one diagram in your head

Keep these three straight; conflating them is where confusion starts.

| Timescale | What it is | Leap seconds? | Who uses it |
|---|---|---|---|
| **TAI** | Pure atomic count since 1958. Never adjusted. | Never | Physics, some satellite systems, foundations of everything else |
| **UTC** | Atomic seconds + inserted leap seconds to track Earth's rotation | Yes — this is where they live | Civil time worldwide; what NTP distributes; what your servers target |
| **UT1** | Actual Earth-rotation angle expressed as a time | N/A — it *is* the wobbly reference | Astronomers, the body that decides when to insert a leap second |

TAI and UTC started close together and have diverged as leap seconds accumulated: since the leap second at the end of 2016, **UTC lags TAI by 37 seconds** (a 10-second initial offset when the system started in 1972, plus 27 inserted leap seconds since). The gap only changes when a leap second fires.

Two more facts that surprise people:

- **Leap seconds are not predictable.** Earth's rotation can't be forecast precisely years out, so the International Earth Rotation and Reference Systems Service (IERS) announces each leap second only about six months in advance, in a bulletin. There is no formula; there is a mailing list. Your OS and NTP infrastructure learn about it via tzdb/NTP metadata updates — one more reason (recalling Rung 3) that time data is *data* that must be kept current.
- **They can theoretically be negative.** Every leap second so far has been an insertion (Earth running slow relative to atomic time). But Earth's rotation has *sped up* in recent years, and a **negative leap second** — a minute with only 59 seconds, skipping 23:59:59 — is genuinely possible. No negative leap second has ever been issued, which means essentially no production software path for it has ever been exercised. Sit with that.
- **The whole mechanism is scheduled for retirement.** In 2022 the General Conference on Weights and Measures resolved to stop inserting leap seconds by 2035, letting UTC and UT1 drift apart (with some larger correction mechanism to be decided later). So this problem has an expiry date — but systems you run today were built in the era that had them, and the last one (December 2016) is well within the lifetime of code currently in production.

### What 23:59:60 does to Unix time

Here's the mechanical heart of the problem. Recall from Rung 2 that Unix time is a count of seconds since the epoch — but with a catch you can now fully appreciate: **Unix time pretends every day has exactly 86,400 seconds.** There is no Unix-time representation of 23:59:60. The encoding literally cannot express the leap second.

So when a leap second is inserted, something has to give. The traditional Linux/NTP behavior: at the end of the leap second, **the kernel steps the clock back one second**. The wall clock replays a second — the same Unix timestamp value occurs twice.

Every consequence you learned to fear in Rung 6 about backwards-jumping wall clocks now fires *globally and simultaneously*:

- Two distinct events get the identical timestamp, or worse, a later event gets an *earlier* timestamp.
- Any code computing `now() - before` can see a zero or **negative elapsed time**.
- Any code that assumed "time only moves forward" — timers, schedulers, TTL logic, rate limiters, unique-ID generators that embed timestamps — is suddenly running an input it was never tested against.

### The outages: shapes, not trivia

The point of studying these incidents isn't the trivia — it's recognizing the *shapes* of failure so you can spot the same shape in your own systems.

**Shape 1: the kernel livelock (June 30, 2012).** The most famous leap-second event. A bug in the Linux kernel's handling of the leap second interacted with the high-resolution timer subsystem: after the leap fired, timers could expire immediately and repeatedly, and threads waiting on futexes woke in tight spin loops. The visible symptom was machines across the industry suddenly pinned at high CPU — especially anything built on heavy thread-and-timer runtimes like the JVM and MySQL. Reddit went down; Mozilla's Hadoop clusters seized; and Qantas passengers stood in line for hours because the Amadeus airline booking/check-in system was knocked over. Note the lesson: the failing code wasn't "date-handling code." It was *timer* code, deep in the kernel, hit by an input (a repeated second) it had never seen in production.

**Shape 2: the negative interval (January 1, 2017).** Cloudflare's DNS infrastructure had a bug triggered by the December 2016 leap second: code computed the difference between two wall-clock readings and fed it into logic that assumed the result was non-negative. When the clock stepped back, the difference went negative, and that impossible value propagated into a failure that degraded DNS resolution for a subset of their customers. The lesson is exactly Rung 6's rule with teeth: **elapsed time must come from the monotonic clock, never from subtracting two wall-clock readings** — because the wall clock steps, and one night per few years it steps *everywhere at once*.

**Shape 3: the ordering violation (chronic, not episodic).** This one has no single famous date because it's continuous. Any system that orders events across machines by comparing wall-clock timestamps — last-write-wins conflict resolution, log merging, "which request came first" logic — is already living with NTP-level skew between nodes (Rung 6). A leap second turns that chronic low-grade untrustworthiness acute: for a moment, even a *single, perfectly synchronized* machine emits non-monotonic timestamps. If your correctness story is "timestamps across nodes are comparable," a leap second is merely the most dramatic of many things that break it. (Rung 8 gives you the real fix: order by causality, not by clocks.)

```mermaid
timeline
    title Leap-second era, engineer's-eye view
    1972 : UTC leap-second system begins (UTC already 10s behind TAI)
    2012 : June 30 leap second — Linux kernel livelock; Reddit, Mozilla down; Qantas check-in outage
    2011-2012 : Google publicly describes leap smearing after earlier internal incidents
    2015 : June 30 leap second — handled better industry-wide, scattered incidents
    2016 : December 31 — most recent leap second to date; UTC now 37s behind TAI
    2017 : January 1 — Cloudflare DNS bug from negative time delta
    2022 : CGPM resolves to abandon leap seconds by 2035
```

**The pattern across two decades: each leap second finds the code that assumed minutes have 60 seconds and time never runs backwards.**

### Smearing: amortizing the patch

After being burned internally, Google published the approach that became the industry default: **leap smearing**. Instead of inserting a discontinuous 61st second, you spread the extra second across a long window by making every second during that window imperceptibly longer.

In the now-standard form (used by Google's and Amazon's public time services): over the 24 hours centered on the leap second — from noon UTC before it to noon UTC after — every smeared second is stretched by about **1/86,400th**, roughly 11.6 microseconds. The clock never reads 23:59:60, never steps, never repeats a value. From the point of view of every application on a smeared machine, absolutely nothing happens. Time stays smooth and strictly increasing; the day is simply, secretly, one second longer.

The cost — and this is the part to internalize, because it's a genuinely elegant engineering tradeoff, not a free lunch:

- **During the smear window, your clocks are deliberately wrong relative to true UTC** — off by up to half a second at the midpoint. Smearing doesn't eliminate the error; it *chooses* a bounded, smooth, predictable error over an unbounded-blast-radius discontinuity. Slightly wrong smoothly, instead of very wrong suddenly.
- **A smeared clock and a non-smeared clock disagree** — by up to a full second near the end of the window. If half your fleet syncs to a smearing time source and the other half to a standard NTP pool that steps, you have manufactured up to one second of skew *between your own machines*, at a known time, on top of ordinary NTP error. Worse, different providers have historically used different smear shapes and windows, so "we both smear" does not automatically mean "we agree."
- Systems that genuinely need true UTC during the window — legal timestamping, some telemetry, anything comparing against a non-smeared external feed — must know they're being lied to.

The operational rule that falls out of this: **pick one leap-second policy for your entire fleet and make it uniform.** All smeared (one provider's smear), or all stepped. The catastrophic middle ground is a mixed fleet.

```mermaid
sequenceDiagram
    participant A as Server A (smeared NTP)
    participant B as Server B (steps at leap)
    Note over A,B: 23:59:59 UTC, Dec 31 — leap second imminent
    A->>B: write X, stamped 23:59:59.700 (smeared clock reads slightly behind true UTC)
    Note over B: true UTC enters 23:59:60 — B's kernel replays the second
    B->>A: write Y, stamped 23:59:59.300 (B's clock stepped back)
    Note over A,B: Y happened AFTER X, but carries an EARLIER timestamp
    Note over A,B: last-write-wins now silently discards the newer write X? No — it keeps X and drops Y? Depends on tiebreaks. Either way: order is fiction.
```

**A mixed smeared/stepped fleet manufactures timestamp-order inversions between its own machines — real arrival order and timestamp order disagree.**

> **Common misconception:** "Smearing solved leap seconds, so I can ignore them." Smearing solves the *discontinuity* on machines that smear. It does not solve: mixed fleets (your servers smear, your third-party API's servers don't — their timestamps and yours disagree by up to a second during the window); comparisons against true UTC; or the deeper disease, which is code that trusts cross-machine wall-clock ordering at all. Smearing treats the symptom brilliantly and leaves the disease untouched — leap seconds are just the loudest of many ways clocks lie, and NTP skew, VM pauses, and drift are quietly delivering smaller doses of the same poison every day.

### The defensive posture

The through-line from Rung 6 to here to Rung 8: **cross-machine timestamp order is untrustworthy by default.** Rung 6 gave you drift and NTP steps as reasons. This rung adds a scheduled global event that makes even a single healthy machine's clock repeat itself. The conclusion an architect draws isn't "handle leap seconds specially" — it's "never build correctness on wall-clock comparisons in the first place." Leap seconds are simply the most vivid witness for the prosecution.

Concretely, code that survives leap seconds without knowing they exist:

- measures **elapsed time only with the monotonic clock** (a smeared or stepped wall clock never touches your timeouts, TTLs, or rate limiters);
- treats wall-clock timestamps as **labels for humans**, not as an ordering mechanism between machines;
- gets order, where order matters, from **a single sequencer, a log, or logical clocks** (Rung 8) — mechanisms that don't care what any clock says.

## The workflow (copy this)

When you're responsible for a fleet (or auditing one), here's the leap-second review, start to finish:

**1. Inventory your time sources.** For every environment — cloud VMs, containers, bare metal, managed databases — answer: *what NTP source does this sync to, and what is that source's leap-second policy?* Major cloud providers' built-in time services smear; a random public NTP pool typically steps. If you can't answer this per host, that's your first finding.

**2. Enforce one policy fleet-wide.** All machines on the same smear, or all stepping. Document the choice. If you use a managed cloud time service, the smeared default is almost always right — take it and move on. The unacceptable answer is "whatever each AMI/base image happened to configure."

**3. Grep for the two fatal patterns.** In your codebase, hunt for:
   - *Wall-clock subtraction for elapsed time* — any `now() - then` where both readings are wall-clock time and the result feeds a timeout, retry, rate limit, or duration metric. Each is a latent Cloudflare-shape bug. Fix: monotonic clock.
   - *Cross-machine timestamp ordering* — last-write-wins on wall timestamps, merging logs by timestamp and assuming causal order, "reject if timestamp earlier than previous." Each is a latent ordering-violation bug. Fix: sequencer or logical clocks (Rung 8), or an explicit decision that occasional misordering is acceptable — written down.

**4. Check the second-repeats assumption in derived values.** Timestamp-based unique IDs, timestamp-named files or partitions, once-per-second cron assumptions: what happens if the same second occurs twice, or a minute has 61 seconds? Usually the answer is "nothing bad" — but verify it once, on purpose.

**5. Know your dependencies' posture.** Your database, message broker, and third-party APIs each have their own clocks and policies. If you compare your timestamps with theirs (webhook signature windows, token expiry, event ordering), a one-second disagreement during a smear window must be tolerable. If your comparison windows are minutes, you're fine; if they're sub-second, you have a design problem regardless of leap seconds.

**6. Write the one-paragraph runbook.** No leap second is currently scheduled, and the mechanism sunsets by 2035 — but if IERS announces one (or, novel and scarier, a *negative* one), you want a paragraph that says: our policy is X, our time sources handle it by Y, the code paths we've verified are Z, and here's the dashboard we'll watch during the window (CPU on timer-heavy services, error rates on anything doing time math).

```mermaid
flowchart TD
    A[Time-sensitive code path] --> B{Measuring elapsed time?}
    B -- yes --> C[Use the monotonic clock.\nLeap seconds become invisible.]
    B -- no --> D{Ordering events across machines?}
    D -- yes --> E{Does correctness depend on the order?}
    E -- yes --> F[Do NOT use wall timestamps.\nSequencer / log / logical clocks - Rung 8]
    E -- no --> G[Wall timestamps OK as labels.\nAccept occasional inversion - write it down.]
    D -- no --> H{Comparing against an external party's clock?}
    H -- yes --> I[Tolerance must exceed 1s+skew.\nCheck their smear policy vs yours.]
    H -- no --> J[Single-machine human-facing time.\nAny uniform fleet policy is fine.]
```

**Every time-sensitive code path lands in one of five buckets — and only the wall-clock-ordering bucket is actually dangerous.**

## Produce the artifact

Write a **leap-second posture memo** for a system you know well (your current employer's stack, or a past one). One page, four sections:

1. **Time sources:** what every host class syncs to, and whether that source smears or steps. If you genuinely don't know, write "UNKNOWN" — an honest unknown here is the finding.
2. **Fatal-pattern audit:** name at least one place in the codebase that subtracts wall-clock readings for elapsed time, and at least one place that compares timestamps across machines (or state confidently that none exist and how you checked). For each hit, classify: Cloudflare-shape, livelock-shape, or ordering-shape.
3. **Policy:** one sentence — "all hosts smear via <source>" or "all hosts step" — plus what enforces uniformity (base image, config management, cloud default).
4. **The negative-leap-second question:** one paragraph on what would happen to your system in a 59-second minute — the case nothing has ever tested.

If you can't answer section 1 for your real infrastructure, that discovery is worth more than the rest of the exercise.

## Pitfalls

- **Testing for 23:59:60 but not for the repeat.** On standard Linux, applications never *see* 23:59:60 — they see a Unix timestamp occur twice. Handling the weird string is the cosmetic case; handling repeated/backwards time is the real one.
- **Assuming your whole stack shares one clock policy.** Your app servers smear; the managed database steps; the third-party webhook sender does something else. Any sub-second cross-system time comparison is a bug waiting for a window.
- **Using the wall clock for elapsed time because "it's basically the same."** It is exactly the same, until the one night it isn't. The monotonic clock costs nothing extra. This is the single highest-value fix in this entire rung.
- **Treating leap seconds as the disease.** They're the flare-up. The disease is trusting physical-clock agreement across machines; NTP skew delivers the same poison in smaller doses daily. If your design only works between leap seconds, it doesn't work.
- **Forgetting the announcement pipeline.** Leap seconds arrive as *data* — IERS bulletins flowing through NTP and OS updates. A machine with stale time metadata handles the event wrong even if all your code is correct. Patching cadence is part of correctness.
- **Believing 2035 makes this obsolete.** The retirement plan removes *future* insertions. It doesn't fix code that mishandles repeated timestamps — the same code breaks on NTP steps — and a negative leap second remains possible before then.

## Terms used

- **TAI (International Atomic Time):** pure atomic-second count, never adjusted; the smooth reference beneath everything.
- **UT1:** Earth's actual rotation angle expressed as a time; wobbles unpredictably.
- **UTC:** atomic seconds plus leap seconds, keeping civil time within 0.9s of UT1. Currently 37 seconds behind TAI.
- **Leap second:** an extra second (23:59:60) inserted into UTC, announced ~6 months ahead by the IERS; a negative one (skipping 23:59:59) is possible but has never occurred.
- **IERS:** the international body that measures Earth rotation and announces leap seconds.
- **Clock step:** a discontinuous jump in the wall clock — the traditional way Unix systems absorb a leap second (replaying one second).
- **Leap smearing:** spreading the extra second across a window (standardly 24 hours) by lengthening every second slightly, trading a discontinuity for a bounded, smooth deviation from true UTC.
- **Monotonic clock:** (from Rung 6) the only-forward clock; immune to leap seconds, steps, and smears — the correct tool for all elapsed-time measurement.
- **Livelock:** threads busy but making no progress — the shape of the 2012 kernel failure, where timers fired in tight loops.

## Going deeper

- **Kleppmann, DDIA ch. 8**, "Unreliable Clocks" — places leap seconds among the full family of clock hazards and cites the 2012 incidents; the canonical treatment of why timestamp ordering across nodes is unsafe.
- **Google's public writeups on leap smear** (the original "Time, technology and leaping seconds" post and the time.google.com smear documentation) — the primary source for the 24-hour linear smear and its rationale.
- **Cloudflare's postmortem of the January 1, 2017 incident** — a beautifully honest walkthrough of the negative-time-delta bug shape; short and worth reading in full.
- **The IERS bulletins** — see what a leap-second announcement actually looks like; it's humbling that global infrastructure pivots on a terse text file.
- **The 2022 CGPM resolution on the future of UTC** — the decision to stop leap seconds by 2035 and the reasoning.
- Next rung (L08) is the payoff: Lamport's insight that you can get the ordering you actually need without trusting any physical clock at all.

## Check yourself

1. Why does UTC need leap seconds at all — what two definitions of time is it reconciling, and why can't the insertion dates be computed years in advance?
2. Unix time cannot represent 23:59:60. What does a traditional Linux system do instead when a leap second fires, and name two classes of bug that behavior triggers.
3. Describe the failure shape of the 2012 incidents and of the 2017 Cloudflare incident. Which one is prevented by "use the monotonic clock for elapsed time," and which one needs a different defense?
4. Your app servers use a smearing time service; a partner's API steps. During the smear window, roughly how far apart can your clocks be, and what kind of code breaks because of it?
5. Why is a *negative* leap second scarier to operators than a positive one, even though it's mechanically simpler (skip a second rather than repeat one)?

<details><summary>Answers</summary>

1. It reconciles the atomic second (cesium-defined, perfectly regular, counted by TAI) with the astronomical day (Earth's actual rotation, tracked as UT1). Earth's rotation varies unpredictably — tides, core dynamics, mass redistribution — so the IERS can only announce each leap second about six months ahead, based on measurement, not formula.
2. The kernel steps the wall clock back one second at the end of the leap second, so one Unix timestamp value occurs twice. Bug classes: (a) negative or zero elapsed-time from subtracting wall-clock readings (timeouts, rate limiters, metrics); (b) ordering violations — a later event stamped earlier than an earlier one — breaking last-write-wins, log merging, timestamp-based IDs; (c) timer/scheduler misbehavior against a repeated second, as in the 2012 kernel livelock.
3. 2012: kernel livelock — the leap interacted with the timer subsystem so timers fired in tight loops, pinning CPUs (JVM- and MySQL-heavy systems hit hardest: Reddit, Mozilla, Qantas via Amadeus). 2017 Cloudflare: a wall-clock subtraction went negative after the step and the impossible value broke DNS logic. The monotonic-clock rule prevents the Cloudflare shape. The livelock shape lived in the kernel itself — defense is patching, uniform fleet policy (smearing avoids the step entirely), and load-testing awareness; application code can't fix it.
4. Up to about one second near the end of the window (the smeared clock deviates by up to ~0.5s from true UTC, and the stepping clock jumps a full second at the boundary), on top of ordinary NTP skew. Code that breaks: anything comparing your timestamps to theirs with sub-second tolerance — signature validity windows, token expiry edges, event-ordering logic that interleaves both parties' timestamps.
5. Because it has never happened: every leap second ever inserted was positive, so the negative-leap code paths in kernels, NTP daemons, and applications have never once run in production, anywhere. It's a globally synchronized execution of completely untested code — and Earth's recent rotational speed-up makes it a live possibility rather than a hypothetical.

</details>

## TL;DR

- The second is defined by atoms (TAI); the day is defined by Earth's wobbly rotation (UT1); UTC bridges them by inserting leap seconds — announced only ~6 months ahead, currently totaling a 37-second gap behind TAI.
- Unix time can't represent 23:59:60, so traditional systems step the clock back — one timestamp occurs twice, and "time only moves forward" breaks globally, simultaneously.
- The outages come in shapes: kernel timer livelock (2012 — Reddit, Mozilla, Qantas), negative elapsed-time (2017 Cloudflare), and chronic cross-machine ordering violations.
- Smearing stretches the extra second over ~24 hours: no discontinuity, but clocks are deliberately up to ~0.5s off true UTC during the window — slightly wrong smoothly instead of very wrong suddenly.
- A mixed smeared/stepped fleet manufactures up to a second of *self-inflicted* skew — pick one policy for everything and enforce it.
- Elapsed time comes from the monotonic clock, always; that one rule makes leap seconds invisible to your timeouts, TTLs, and metrics.
- Cross-machine wall-clock ordering is untrustworthy by default; leap seconds are just the loudest proof. Order-critical logic needs a sequencer or logical clocks (Rung 8).
- A negative leap second (59-second minute) has never occurred — meaning its code paths are untested everywhere on Earth.
- Leap seconds are slated for retirement by 2035, but the code that mishandles repeated timestamps breaks on ordinary NTP steps too — the defensive posture outlives the mechanism.
