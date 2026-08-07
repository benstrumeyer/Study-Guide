# TrueTime and Commit-Wait
> Spanner's clock tells you an interval, not an instant — and buys global ordering by waiting out its own uncertainty.

**Tier:** 9/10 - Bounded Uncertainty: TrueTime and Commit-Wait | **Lesson handle:** `truetime-and-commit-wait`

## Intuition

Every lesson so far has been about clocks lying. Rung 6 showed you that a wall clock is a quartz crystal drifting between NTP corrections. Rung 7 showed you that even the reference scale gets patched. Rung 8 showed Lamport's escape hatch: stop using physical time entirely and order events by causality instead.

But logical clocks have a hole. Lamport and vector clocks only see causality that flows *through the system* — a message sent, a write observed. They are blind to causality that flows through the outside world. Suppose you commit a bank transfer in a datacenter in Virginia, then phone a friend in Singapore, and she immediately queries her local replica. No message traveled between the two transactions *inside* the database, so logical clocks consider them concurrent. But you, a human with a phone, know the transfer happened first. If her read doesn't reflect it, the system contradicted reality. The property that forbids this — "if transaction T1 completes before T2 starts, in real time, anywhere on Earth, then T2 must see T1" — is called **external consistency** (it's strict serializability, the strongest practical isolation-plus-recency guarantee).

You cannot get external consistency from logical clocks, because the "message" went through a phone call the database never saw. You need real, physical time. But rungs 6 and 7 established that physical clocks lie.

Google's Spanner team made a move that sounds almost too simple: **stop pretending the clock knows the time, and make it confess how wrong it might be.** Instead of `now() → 1720900000.000`, Spanner's clock API — **TrueTime** — returns an *interval*: "the true time is somewhere between `earliest` and `latest`, guaranteed." A single number is a lie of false precision; an interval that provably contains the truth is honest. And once your clock is honest, there's a mechanical trick — **commit-wait** — that converts bounded uncertainty into real-time ordering: before you tell anyone a transaction committed, *wait until your own uncertainty interval has fully passed*. After that wait, every clock on Earth (every honest one in the fleet, anyway) agrees your commit timestamp is in the past. Timestamps become trustworthy again — not because the clocks got perfect, but because the system waits out the doubt.

That's the whole lesson in one sentence: **TrueTime is the only honest clock — it admits how wrong it might be, and Spanner simply waits out the doubt.**

## What's actually happening

### The TrueTime API

TrueTime, described in the Spanner paper (Corbett et al., *Spanner: Google's Globally-Distributed Database*, OSDI 2012), exposes three operations:

- `TT.now()` → an interval `[earliest, latest]`. The guarantee: the true absolute time at the moment of the call lies inside this interval.
- `TT.after(t)` → true if `t` is definitely in the past (i.e., `t < TT.now().earliest`).
- `TT.before(t)` → true if `t` is definitely in the future (i.e., `t > TT.now().latest`).

The half-width of the interval is the uncertainty, called **ε** (epsilon). If ε were zero you'd have a perfect clock; if ε were unbounded you'd have rung 6's ordinary wall clock, which offers a number and no promise at all. TrueTime lives in between: a small, *known*, *bounded* ε.

Notice what changed philosophically. An ordinary clock API answers "what time is it?" with false confidence. TrueTime answers a different, weaker, but *provable* question: "what times can you rule out?" `TT.after(t)` is the workhorse — it's the primitive that lets a machine say "I am certain that moment has passed," which is exactly what commit-wait needs.

### How the interval stays small

A guarantee is only as good as its enforcement. Google keeps ε small with dedicated time infrastructure, described qualitatively in the paper:

- **Time masters** in each datacenter, of two flavors: masters disciplined by **GPS receivers** (GPS delivers time traceable to atomic standards, but shares failure modes like antenna faults and radio interference), and masters with local **atomic clocks** (rubidium-grade oscillators — the paper notes they aren't exotically expensive, comparable in cost to a GPS master). The two flavors have *uncorrelated* failure modes, which is the point: GPS problems don't break atomic clocks and vice versa.
- **A daemon on every machine** that polls a variety of masters (local and remote, both flavors), rejects liars using an agreement algorithm, and synchronizes its local clock to the non-liars.
- **Between polls, ε grows.** The daemon can't know how far its local quartz has drifted since the last sync, so it assumes a conservative worst-case drift rate and widens the interval accordingly. This produces a sawtooth: ε is smallest right after a sync, grows linearly until the next one, then snaps back down. In the 2012 paper, ε typically ranged from about 1 to 7 milliseconds over a poll cycle, averaging around 4 ms.

Two things to internalize. First, ε is a *promise backed by engineering*: the bound holds only if the drift assumption holds and the masters behave; a machine whose clock is caught misbehaving gets evicted from the fleet. Second, the whole edifice rests on **owning the hardware** — GPS antennas on the roof, atomic clocks in the racks, an agreement protocol, and fleet-wide enforcement. Remember that for the tradeoff section.

### Commit-wait: converting ε into ordering

Here's the mechanism, qualitatively (which is all this rung asks for — you're learning the *shape* of the idea, not implementing Paxos).

When a Spanner transaction is ready to commit, its coordinator:

1. Picks a **commit timestamp** `s` — a single number, at least `TT.now().latest` at the time of choosing (so `s` is not in the past for anyone).
2. **Waits** until `TT.after(s)` is true — that is, until its own uncertainty interval has moved entirely past `s`. This is commit-wait. The wait is roughly the size of ε at that moment (on average, on the order of the ~4 ms figures above — commit-wait can also overlap with Paxos replication work, so it's often partially hidden).
3. Only then makes the commit visible: applies it, releases locks, replies to the client.

Why does this buy external consistency? Walk the two-transaction race:

- T1 commits with timestamp `s1`. Because of commit-wait, by the time *any client anywhere* learns T1 committed, `s1` is unambiguously in the past — every TrueTime interval in the fleet now lies entirely after `s1`.
- Some client sees T1's result, then (phone call, HTTP request, carrier pigeon — the database doesn't care) triggers T2 on any machine in the system.
- T2's coordinator picks `s2 ≥ TT.now().latest`. Since true time has already passed `s1` (T1 waited to guarantee exactly that), and `TT.now()` provably contains true time, `s2 > s1`. Always.

So **real-time order implies timestamp order**, fleet-wide, with no message needed between T1 and T2 inside the system. That closes the hole logical clocks couldn't: the causality that traveled through the phone call is captured, because both transactions consulted physical time and physical time was *honest about its error*.

```mermaid
sequenceDiagram
    participant C1 as Client A
    participant N1 as Node 1 (T1 coordinator)
    participant N2 as Node 2 (T2 coordinator)
    participant C2 as Client B
    C1->>N1: commit T1
    N1->>N1: pick s1 >= TT.now().latest
    Note over N1: commit-wait: block until TT.after(s1)<br/>(~epsilon, T1 invisible during wait)
    N1-->>C1: T1 committed (s1 now provably in the past, everywhere)
    C1-->>C2: out-of-band: "it's done!" (phone call — DB never sees this)
    C2->>N2: start T2
    N2->>N2: pick s2 >= TT.now().latest
    Note over N2: true time already > s1,<br/>and TT.now() contains true time, so s2 > s1
    N2-->>C2: T2 committed with s2 > s1 — external consistency holds
```

**The wait before revealing T1 is what guarantees any later transaction — even one triggered by a phone call the database never saw — gets a larger timestamp.**

One elegant consequence: because commit timestamps now genuinely reflect real-time order, Spanner gets **consistent snapshot reads** almost for free. A reader can say "show me the database as of timestamp t," and any replica that knows it's caught up past `t` can answer locally, with no locks and no coordination — the timestamps *mean something*, so a snapshot at `t` is globally consistent by construction.

### The tradeoff triangle

TrueTime + commit-wait is not free lunch; it's a deliberate purchase. Three quantities trade against each other:

| Corner | What it costs | What happens if you skimp |
|---|---|---|
| **Hardware & ops cost** | GPS receivers, atomic clocks, time-master fleets, drift enforcement, clock-health monitoring | ε balloons — commodity NTP gives you uncertainty measured in tens of milliseconds to seconds, not single-digit ms |
| **Wait latency** | Every read-write commit pays ~ε of added latency before acknowledging | Skip the wait and timestamps can invert versus real time — externally-visible ordering anomalies |
| **Ordering strength** | External consistency (strict serializability) across the globe | Weaken the goal and you don't need any of this — serializability-without-recency, causal consistency, or per-key ordering are all cheaper |

Pick any two, roughly: cheap hardware + no waiting ⇒ weak ordering. Strong ordering + cheap hardware ⇒ long waits (ε is huge, so commit-wait is huge — with NTP-grade ε you'd be waiting hundreds of milliseconds per commit, which is why nobody runs commit-wait on commodity NTP). Strong ordering + short waits ⇒ Google's hardware bill. Spanner chose the third corner because Google could amortize the time infrastructure across the fleet and because ~4 ms of commit latency was acceptable for their workloads.

> **Common misconception:** "TrueTime made Spanner's clocks perfectly accurate, and that's why it works." No — TrueTime's clocks are still ordinary drifting clocks between syncs. The innovation is *honesty about the error bound*, plus a protocol (commit-wait) that converts a bounded error into a correctness guarantee by trading it for latency. A perfectly-accurate clock would make ε = 0 and the wait vanish, but the correctness argument never requires perfection — only that the interval truthfully contains the real time. Corollary misconception: "commit-wait is Spanner waiting for replicas to acknowledge." It isn't — replication is Paxos, a separate mechanism. Commit-wait is waiting for *time itself* to pass.

### Where this sits relative to the other clocks you know

You now have three ordering tools on your belt, and they answer different questions:

- **Lamport / vector clocks (rung 8):** capture causality *through the system's own messages*. Free, no special hardware, but blind to out-of-band causality and (for vectors) O(nodes) metadata. Give you a partial order.
- **TrueTime + commit-wait:** capture *real-time* order, including out-of-band causality. Give you a total order consistent with wall-clock reality. Cost: hardware + per-commit latency.
- **Hybrid Logical Clocks (HLC)** — in passing, so you recognize the name: a timestamp that combines a physical clock reading with a logical counter (Kulkarni et al., 2014). HLC tracks causality like a Lamport clock while staying close to wall time, in a fixed-size timestamp, on commodity hardware. What it does *not* do is bound uncertainty — so it can't do commit-wait's trick and can't promise external consistency by itself. CockroachDB is the well-known user: it runs HLC plus a configured *maximum tolerated clock offset*, and handles reads that land inside a node's uncertainty window by restarting/adjusting the transaction rather than waiting out ε on every commit — a different point on the same triangle (commodity hardware, no per-commit wait, occasional retries and a weaker global-recency guarantee than Spanner's).

### Why you probably can't have TrueTime — and what to do instead

Unless your employer racks its own atomic clocks, you don't get to write `TT.now()`. But the landscape has shifted since 2012, and the honest engineering move is a decision, not envy:

1. **Rent it.** Spanner itself is a GCP product — if you truly need external consistency at global scale, paying Google is the realistic way to get their time infrastructure. Cloud providers have also been pushing tight time sync down-market: AWS's Time Sync Service offers high-accuracy clocks on EC2, and their open-source **ClockBound** library exposes exactly the TrueTime-shaped idea — a clock reading with an error bound — to your own code. The interval-clock *concept* is no longer Google-only, though the guarantees you get depend on the provider's infrastructure, not your code.
2. **Weaken the requirement.** Most systems asking for "global ordering" actually need something smaller: ordering *per key* (a single Kafka partition or a single Postgres row gives you that), ordering *per user session* (read-your-writes via session tokens), or causal consistency (vector clocks / HLC). Interrogate the requirement before buying the strongest guarantee on the menu.
3. **Use a single sequencer.** If your write volume fits through one node (or one Raft/Paxos group), a single log *is* a total order — no clocks involved at all. This is the boring, correct answer for a huge fraction of systems. TrueTime exists because Google needed total order *without* funneling the planet's writes through one box.
4. **If you must compare cross-node timestamps without bounds, design for the lie** — that's rung 10's whole subject: fencing tokens, leases with safety margins, last-write-wins only where losing writes is acceptable.

```mermaid
flowchart TD
    A[Need to order events across nodes?] -->|No, single node/partition suffices| B[Single sequencer / one log<br/>Total order, zero clock tricks]
    A -->|Yes| C{Does causality flow only<br/>through system messages?}
    C -->|Yes| D[Logical clocks: Lamport / vector / HLC<br/>Commodity hardware, partial order]
    C -->|No — out-of-band real-time order matters| E{Can you buy<br/>bounded-uncertainty time?}
    E -->|Yes: Spanner, or interval clocks<br/>a la AWS ClockBound| F[Interval clock + commit-wait<br/>External consistency, pay epsilon per commit]
    E -->|No| G[Weaken the guarantee deliberately:<br/>per-key order, session guarantees,<br/>causal consistency — and document the gap]
```

**Decision rule: exhaust the cheap orderings (one log, logical clocks) before paying for bounded-uncertainty time — and if you can't pay, weaken the promise on purpose rather than by accident.**

## The workflow (copy this)

When someone (an interviewer, a design review, your own architecture doc) raises "we need globally consistent ordering," run this sequence:

1. **Name the anomaly you're preventing.** Write one concrete sentence: "User commits X in region A, tells someone, they read stale data in region B — is that a bug for us?" If nobody can articulate the anomaly, you don't need external consistency. → verify: the sentence names two actors, two regions, and an out-of-band channel.
2. **Try to funnel instead.** Can the writes that must be mutually ordered go through one partition/log/Raft group? Estimate the write throughput of that hot path. → verify: a number (writes/sec) compared against what a single ordered log handles.
3. **Try logical time.** If all relevant causality travels through your own messages, Lamport/vector/HLC covers it. → verify: list the out-of-band channels (support tickets, phone calls, cross-service webhooks that bypass the store); if the list is empty, logical time wins.
4. **Only then price bounded uncertainty.** Options: managed Spanner; a cloud interval-clock facility (e.g., ClockBound-style APIs) if you're building the protocol yourself (you almost certainly shouldn't); or CockroachDB-style HLC + max-offset with retries as the middle path. → verify: you can state ε (or max offset) for your environment and the per-commit latency you'd pay.
5. **Write down the residual lie.** Whatever you chose, one failure mode remains (ε assumption violated, sequencer failover window, clock stepped by an operator). Name it and the blast radius in the design doc. → verify: the doc has a "when the clock lies anyway" paragraph.

## Produce the artifact

Build a **commit-wait simulator** — a small Node script that makes ε and commit-wait tangible. No frameworks, one file, ~80 lines.

Spec:

1. Model an **interval clock**: `ttNow()` returns `{ earliest: trueTime - eps, latest: trueTime + eps }`, where `trueTime` is `performance.now()` plus a hidden per-node offset (each simulated node gets a random offset within ±ε, so nodes disagree but the interval always contains true time).
2. Model two nodes, each with its own offset. Implement `commit(node)`: pick `s = ttNow(node).latest`, then busy-wait (or `await sleep`) until `ttNow(node).earliest > s`, then return `s`.
3. Run the race from this lesson: node 1 commits T1; *after* T1 returns, node 2 commits T2. Assert `s2 > s1`. Run it 1,000 times.
4. Now add a `--cheat` flag that skips the wait (commit returns `s` immediately). Re-run 1,000 trials and count timestamp inversions (`s2 <= s1`). With ε larger than the gap between the two commits, you should see inversions appear — the anomaly commit-wait exists to kill.
5. Print a two-line report: `with commit-wait: 0 inversions / 1000`, `without: N inversions / 1000`, plus the average wait paid per commit.

Done when: the honest run shows zero inversions across all trials, the cheating run shows a nonzero count, and you can explain in one sentence *why* each result follows from the mechanism (not from luck). Bonus: sweep ε from 1 ms to 50 ms and watch the cheat-mode inversion rate and the honest-mode average wait both climb — that's the tradeoff triangle rendered as numbers you generated yourself.

## Pitfalls

- **Treating commit-wait as replication wait.** They're independent. Paxos gets the data durable on a quorum; commit-wait gets the *timestamp* trustworthy. Spanner overlaps them where possible, but conceptually one is about copies, the other about time.
- **Assuming ε is a measurement.** ε is a *derived bound* from the last sync plus an assumed worst-case drift rate. If a clock drifts faster than the assumption (bad oscillator, thermal weirdness), the interval can silently exclude true time and every guarantee built on it is void. Google mitigates by monitoring and evicting bad clocks — if you build interval clocks without that policing, you have TrueTime's API with none of its promise.
- **Reaching for external consistency because it sounds like the "safe default."** It's the most expensive ordering guarantee there is. Most features tolerate causal or per-key ordering; buying strict serializability for a like-counter is paying atomic-clock prices for shrug-grade data.
- **Believing HLC = TrueTime on the cheap.** HLC gives you causality-respecting timestamps near wall time; it does not give you a bound, so it cannot wait out uncertainty. Systems built on HLC handle clock error differently (uncertainty windows, transaction restarts, configured max offsets) and offer correspondingly different guarantees. Know which one you're holding.
- **Forgetting that the interval is only as good as the fleet.** TrueTime is a *system* (masters, agreement, eviction, drift budgets), not a function. Copying the API shape into your codebase copies none of the enforcement.
- **Letting ε into user-facing latency math unexamined.** Commit-wait adds ~ε to every read-write transaction's visible commit time. At Spanner's single-digit-millisecond ε that's usually fine; behind an NTP-grade ε it would be catastrophic. If someone proposes commit-wait, the first question is "what's your ε and who enforces it?"

## Terms used

- **External consistency** — if T1 completes (in real time) before T2 starts, T2's timestamp exceeds T1's and T2 observes T1. Equivalent in practice to strict serializability.
- **TrueTime** — Spanner's clock API returning a bounded interval `[earliest, latest]` guaranteed to contain true time; operations `TT.now()`, `TT.after(t)`, `TT.before(t)`.
- **ε (epsilon)** — the interval's half-width; the clock's confessed maximum error at this instant. Sawtooths between syncs.
- **Commit-wait** — holding a transaction invisible until `TT.after(commit timestamp)` holds, so the timestamp is provably in the past everywhere before anyone can react to the commit.
- **Time master** — dedicated per-datacenter time server, GPS-disciplined or atomic-clock-backed; the two flavors fail differently on purpose.
- **Snapshot read** — a read at a chosen timestamp `t`, answerable lock-free by any replica caught up past `t`; meaningful because Spanner's timestamps respect real-time order.
- **HLC (Hybrid Logical Clock)** — fixed-size timestamp fusing physical time with a logical counter; causality-tracking near wall time, no uncertainty bound.
- **Single sequencer** — one node/log/consensus group through which all writes pass, yielding total order with no clock reasoning.
- **Strict serializability** — serializability plus real-time recency: the equivalent serial order must agree with actual wall-clock completion order.

## Going deeper

- Corbett et al., *Spanner: Google's Globally-Distributed Database* (OSDI 2012) — the primary source; sections on TrueTime and concurrency control are readable independently of the Paxos plumbing.
- Kleppmann, *DDIA*, ch. 8 — frames TrueTime inside the broader "clocks you can't trust" argument this whole guide follows; ch. 9 picks up linearizability and ordering guarantees.
- Kulkarni et al., *Logical Physical Clocks* (the HLC paper, 2014) — short and clear; read it to see exactly which TrueTime property HLC keeps and which it drops.
- CockroachDB's public documentation and blog posts on clock offsets and transaction restarts — the best worked example of "Spanner's goals, commodity clocks."
- AWS's ClockBound project and Time Sync Service documentation — interval clocks escaping Google's walls.
- Lamport 1978 (rung 8's canon) — reread §1 after this lesson; the line about physical clocks needing bounded synchronization to match real-time order is TrueTime foreshadowed by 34 years.

## Check yourself

1. What does `TT.now()` return, and what exactly is the guarantee attached to it?
2. Walk the argument: why does commit-wait ensure that a transaction triggered by a phone call — invisible to the database — still gets a larger timestamp than the transaction that prompted the call?
3. Name the three corners of the tradeoff triangle and describe what happens if you run commit-wait on commodity NTP.
4. Your team wants "globally consistent ordering" for an audit log. What two cheaper designs should you exhaust before considering bounded-uncertainty clocks, and what question decides between them?
5. What does HLC give you that a plain Lamport clock doesn't, and what does it still lack versus TrueTime?

<details><summary>Answers</summary>

1. An interval `[earliest, latest]` with the guarantee that the true absolute time at the moment of the call lies within it. Not a best guess — a bound, enforced by time-master infrastructure and a worst-case drift assumption.
2. T1's coordinator picks `s1 ≥ TT.now().latest` and waits until `TT.after(s1)` before revealing the commit. So by the time any client can learn of T1 (and make the phone call), true time has passed `s1` everywhere. T2's coordinator, whenever and wherever it runs, picks `s2 ≥ its TT.now().latest`, and since its interval provably contains true time — which is already past `s1` — `s2 > s1`. Real-time order implies timestamp order without any in-system message.
3. Hardware/ops cost, per-commit wait latency, ordering strength. On commodity NTP, ε is tens of milliseconds to seconds, so either commit-wait becomes intolerably long (you keep the guarantee, pay huge latency) or you skip waiting and lose the ordering guarantee.
4. (a) A single sequencer — funnel all audit writes through one log or consensus group, which is a total order with no clock reasoning; (b) logical/hybrid clocks if causality only flows through system messages. The deciding questions: does the mutually-ordered write volume fit through one log, and does any ordering-relevant causality travel out-of-band (outside the system's own messages)? Only out-of-band real-time causality at un-funnelable scale justifies bounded-uncertainty time.
5. HLC stays close to physical wall time while preserving Lamport's causality property, in a fixed-size timestamp (Lamport counters drift arbitrarily far from wall time and carry no physical meaning). It still lacks a bounded uncertainty guarantee, so it cannot support commit-wait or promise external consistency on its own — systems using it handle clock error with max-offset configs and transaction restarts instead.

</details>

## TL;DR

- Logical clocks (rung 8) miss causality that travels outside the system — a phone call between two transactions. Preventing that anomaly requires physical time: **external consistency**.
- Physical clocks lie, so **TrueTime** stops pretending: `TT.now()` returns an interval `[earliest, latest]` guaranteed to contain true time; its half-width ε is the confessed error.
- ε stays small (single-digit milliseconds in the 2012 paper) only because of Google's infrastructure: GPS and atomic-clock time masters with uncorrelated failures, polling daemons, worst-case drift budgets, eviction of bad clocks.
- **Commit-wait**: pick commit timestamp `s ≥ TT.now().latest`, hold the commit invisible until `TT.after(s)`, then reveal. Anything that starts after seeing the commit provably gets a larger timestamp — real-time order implies timestamp order, fleet-wide.
- Bonus: trustworthy timestamps make lock-free consistent **snapshot reads** at any past timestamp work on any caught-up replica.
- The tradeoff triangle: hardware cost vs wait latency vs ordering strength. Commodity NTP makes ε — and thus the wait — enormous; that's why nobody runs commit-wait without serious time infrastructure.
- **HLC** is the commodity cousin: causality + near-wall-time in one fixed-size timestamp, but no error bound, so no commit-wait — CockroachDB pairs it with max-offset configs and transaction restarts instead.
- Without Google's hardware: rent it (Spanner, cloud interval clocks like AWS ClockBound), funnel writes through a single sequencer, use logical clocks when causality is in-system, or deliberately weaken the guarantee — never accidentally.
- The reframe worth keeping: an honest clock doesn't tell you the time; it tells you what times are impossible. Correctness gets rebuilt on the impossibilities.
