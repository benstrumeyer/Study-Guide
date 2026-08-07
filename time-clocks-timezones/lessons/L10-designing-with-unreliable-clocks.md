# Designing with Unreliable Clocks
> Every clock lies politely; the architect's job is to decide, per feature, which lie the system survives, which it detects, and which it waits out.

**Tier:** 10/10 - Architect Judgment: Designing with Unreliable Clocks | **Lesson handle:** `designing-with-unreliable-clocks`

## Intuition

You have climbed nine rungs. You know that a timestamp is a number wearing a costume (Rung 1), that civil time is a rulebook edited by politicians (Rung 3), that wall clocks jump and monotonic clocks don't travel (Rung 6), that leap seconds get smeared (Rung 7), that causality can be tracked without physical time at all (Rung 8), and that Google's answer was to make the clock confess its own uncertainty and wait it out (Rung 9).

This rung is where you stop collecting facts and start making calls.

The synthesis, which is essentially Kleppmann's argument in *Designing Data-Intensive Applications* chapter 8, is this: **unreliable clocks are not a special problem — they are one member of a family of lies that distributed systems tell you.** The family has three members:

1. **The network lies about delay.** A message may arrive late, arbitrarily late, or never — and you cannot distinguish "slow" from "dead."
2. **The process lies about being alive.** A node can pause — garbage collection, VM migration, a laptop lid closing, a page fault storm, a stop-the-world snapshot — for seconds or minutes, and *the paused process does not know it was paused*. It wakes up and keeps executing as if no time passed.
3. **The clock lies about the time.** Skew between nodes, NTP steps backward, drift when unsynchronized, VM clock weirdness — all of Rungs 6 and 7.

These three lies are interchangeable in their effects. A process that pauses for 30 seconds mid-operation is indistinguishable, from the outside, from a process whose messages were delayed 30 seconds, and both can be counterfeited by a clock that is 30 seconds wrong. That is why this lesson is not "the clock lesson" — it is the lesson about designing systems where **no node can trust its own sense of "now," "recently," or "still."**

The architect's move is not to eliminate the lies (you can't) but to do two things:

- **Choose, per feature, an ordering/coordination mechanism whose failure mode you can name and accept.** "This feature uses last-write-wins; when two users edit concurrently, one edit silently vanishes; we accept that for presence status but never for money."
- **Move safety from time to tokens whenever correctness matters.** The canonical instrument is the fencing token, which we build below.

The handle for this whole rung: *design as if every clock is lying politely — decide in advance which lie your system survives and which one it detects.*

## What's actually happening

### The lease problem: how a correct-looking design corrupts data

The cleanest way to see the whole family of lies collide is the **lease** — a lock with an expiry time, used everywhere: "only one node may be the leader," "only one worker may process this job," "only one client may write this file."

A lease seems to solve the network lie: if the lock holder dies, we can't wait forever for it to release the lock, so the lock expires after, say, 30 seconds, and someone else can take over. Sensible. Here is the failure, straight out of DDIA ch. 8:

1. Client A acquires a lease on resource R, valid 30 seconds.
2. Client A begins its work, then hits a long stop-the-world GC pause (or VM migration, or swap thrash). The pause lasts longer than the lease.
3. The lease expires. The lock service, correctly, considers A dead.
4. Client B acquires the lease and starts writing to R.
5. Client A's GC pause ends. **A has no idea time passed.** Its last observation was "I hold a valid lease." It resumes and writes to R.
6. Two writers. Corruption.

Notice what went wrong: nothing. Every component behaved as designed. The lock service was right to expire the lease. Client A was not buggy — it was paused, which is a thing operating systems and runtimes are allowed to do to you at any moment. Even if A checks the clock right before writing ("is my lease still valid?"), it can be paused *between the check and the write*, or its clock can be skewed relative to the lock service's. **You cannot fix this by checking time more often, because checking time is itself an operation that takes time.**

### Fencing tokens: moving safety from time to sequence

The fix is to stop asking "do I still hold the lease?" (a question about time, which lies) and start making the *storage* reject stale writers (a question about sequence, which doesn't).

A **fencing token** is a number the lock service hands out with every lease grant, and it strictly increases with each grant. Every write to the protected resource must carry its token, and the resource rejects any write whose token is lower than one it has already seen.

```mermaid
sequenceDiagram
    participant A as Client A
    participant L as Lock service
    participant B as Client B
    participant S as Storage

    A->>L: acquire lease on R
    L-->>A: granted, token = 33
    Note over A: stop-the-world pause<br/>(lease expires during it)
    B->>L: acquire lease on R
    L-->>B: granted, token = 34
    B->>S: write(R, token=34)
    S-->>B: OK (34 recorded as highest seen)
    Note over A: pause ends — A believes<br/>it still holds the lease
    A->>S: write(R, token=33)
    S-->>A: REJECTED (33 < 34)
```
**The takeaway: the storage layer, not the clock, is the last line of defense — a monotonically increasing token turns "am I still the holder?" from an unanswerable time question into a checkable sequence question.**

Three design consequences worth internalizing:

- **The resource must participate.** Fencing only works if the storage/downstream system checks tokens. A "distributed lock" whose protected resource blindly accepts all writes is theater; under pauses and skew it protects nothing. If you cannot make the resource check tokens, you do not have mutual exclusion — you have mutual politeness.
- **The token source must be a single monotonic sequence.** A ZooKeeper `zxid`/version number, an etcd revision, a database sequence — something that one authority increments. Wall-clock timestamps are *not* valid fencing tokens, because two nodes' clocks can each think they're ahead.
- **This same shape recurs everywhere.** Epoch/term numbers in Raft and Paxos are fencing tokens for leadership ("reject messages from a deposed leader"). Generation numbers on replicas, monotonic version columns for optimistic concurrency — same instrument, different label.

### Timeouts: the only failure detector you have, and it's a guess

Because "slow" and "dead" are indistinguishable, every practical failure detector is a timeout, and every timeout is a bet:

- **Too short:** you declare live nodes dead, trigger failovers/retries that add load exactly when the system is struggling, and can end up with two nodes believing they're leader (until fencing saves you — you did add fencing, right?).
- **Too long:** users wait, work stalls behind a genuinely dead node.

Judgment rules that hold up in practice:

- **Measure elapsed time on the monotonic clock, always** (Rung 6). A timeout computed from wall-clock subtraction can fire instantly or never when NTP steps the clock.
- **Timeouts detect *suspicion*, not death.** Design every timeout-triggered action to be safe when the "dead" node turns out to be alive: idempotent retries, fencing on takeover, leases rather than assumed exclusivity.
- **Prefer adaptive to hardcoded** where the stakes are high: track the response-time distribution and set the timeout from its tail plus jitter, rather than a magic constant chosen in a meeting. (Accrual-style failure detectors formalize this; the qualitative point is that a fixed constant is wrong in both directions as conditions change.)
- **Budget end-to-end.** If the user-facing request has a 2-second budget, the internal calls' timeouts and retries must compose to less than that, or you time out the user while still dutifully retrying downstream.

### Choosing an ordering mechanism per feature

Here is the rung-10 skill in one sentence: for every feature that involves multiple writers, replicas, or nodes, you explicitly pick an ordering/coordination mechanism and *write down the failure mode you accepted*. The menu, assembled from Rungs 6-9:

| Mechanism | What it gives you | What it costs | The failure mode you accept | Reach for it when |
|---|---|---|---|---|
| Wall-clock last-write-wins (LWW) | Trivial to implement; no coordination | Nothing upfront | Concurrent writes are **silently discarded**; clock skew can make an *older* write win and even resurrect deleted data | Data is truly disposable or single-writer (presence flags, heartbeat caches) |
| Lamport timestamps | A total order consistent with causality | A counter piggybacked on messages | Order between concurrent events is arbitrary; **cannot detect** that events were concurrent | You need "some consistent order everyone agrees on" and don't care which (tie-breaking, unique-ish ordering) |
| Vector clocks | Detects concurrency; preserves causal history | O(nodes) metadata per item; you must **handle** the conflicts it surfaces | Siblings/conflicts pushed to the app or user to merge | Multi-master writes where losing an update is unacceptable (Dynamo-style carts, CRDT ancestry) |
| Single sequencer / single-leader log | A genuine total order; fencing tokens for free (log position, epoch) | The sequencer is a throughput ceiling and an availability dependency | Unavailability when the leader/sequencer is down or partitioned away | Money, inventory, anything where "one true order" is the requirement, at one-datacenter scale |
| Bounded-uncertainty clocks (TrueTime-style) + commit-wait | Global external consistency without a single sequencer | Special hardware + engineering; latency spent waiting out uncertainty | Cost and complexity; degraded clocks widen intervals and slow commits | You are a cloud provider, or renting one that offers it (Spanner-style databases) |
| Fencing tokens + leases | Mutual exclusion that survives pauses and skew | Downstream resources must check tokens | A deposed holder's work is wasted (rejected), not merged | Any "only one node may X" claim — leadership, job locks, file writers |

**The one system-design table to keep: every row is honest about what breaks — your design review should be able to point at the row and the accepted failure mode for each feature.**

Two amplifications on the LWW row, because it is where real systems quietly rot: with skewed clocks, a node whose clock runs fast doesn't just win races — it can **overwrite the future**. Writes from the fast node beat later legitimate writes from slow-clocked nodes. And LWW deletion tombstones with a skewed timestamp can un-delete data. Kleppmann's verdict is blunt: ordering concurrent writes by time-of-day clock is fundamentally the wrong tool, because those clocks cannot tell you what happened before what — only Rung 8's causal machinery can.

### The time-bug audit: where to look in an existing system

When you inherit a system, time bugs cluster in predictable places. This is a checklist you can run in an afternoon of grepping and an afternoon of asking questions:

1. **Cross-node timestamp comparisons.** Any code that subtracts a timestamp made on machine A from one made on machine B — request "durations" computed as `server_recv - client_send`, log-ordering assumptions, "event X came after event Y because its timestamp is bigger." Each is a latent bug bounded by your worst-case skew, which you probably don't monitor (see operations, below).
2. **TTL, retention, and expiry logic.** Cache TTLs and session expiries computed on wall clocks jump when NTP steps. Retention jobs ("delete everything older than 30 days") running with a badly skewed clock can delete far too much or nothing. Ask: what happens to this job if the clock is off by an hour? By a year (dead CMOS battery, unsynced boot)?
3. **Scheduled and recurring events.** Everything from Rung 5: DST-gap jobs that never fire or fire twice, "daily at 9am" stored as frozen UTC instants, cron on a box that just stepped its clock backward re-running the last hour.
4. **Certificate and token expiry.** TLS certs, JWTs (`exp`, `nbf`, `iat`), OAuth tokens — all validated against local wall clocks. A skewed client rejects valid certs ("not yet valid") or accepts expired ones. This is one of the most common real-world symptoms of clock failure: mysterious auth errors on a subset of machines.
5. **Idempotency and dedup windows.** "Ignore duplicate requests seen in the last N minutes" — if the window is tracked with wall time across nodes, skew shrinks or widens it. A payment deduper whose window silently collapses to zero double-charges.
6. **Timeout computation.** Grep for elapsed-time math done on wall-clock reads instead of the monotonic clock. In many languages this is a one-token difference (`System.currentTimeMillis()` vs `System.nanoTime()`; `time.time()` vs `time.monotonic()`; `Date.now()` vs `performance.now()`).
7. **Every "only one node may X" claim.** For each lock/lease/leader in the system, ask the fencing question: *what physically stops a paused-and-resumed former holder from acting?* If the answer is "it checks the time first," you have found the bug from the sequence diagram above.
8. **LWW conflict resolution.** Find every place concurrent writes are resolved by comparing timestamps, and ask whether silently dropping one write is acceptable there. Often nobody ever decided; it was the default.

```mermaid
flowchart TD
    A[Feature touches time or ordering] --> B{Comparing timestamps<br/>made on different machines?}
    B -- yes --> C[Assume skew.<br/>Reorder by causality - Rung 8 -<br/>or single sequencer, or accept and document]
    B -- no --> D{Measuring elapsed time<br/>on one machine?}
    D -- yes --> E[Monotonic clock. Full stop.]
    D -- no --> F{Claiming 'only one node may X'?}
    F -- yes --> G[Lease + fencing token.<br/>Resource must check the token.]
    F -- no --> H{Resolving concurrent writes?}
    H -- yes --> I{Is silently losing<br/>a write acceptable?}
    I -- yes --> J[LWW is fine. Write down<br/>that you accepted it.]
    I -- no --> K[Vector clocks / CRDTs / single leader.<br/>Surface or merge conflicts.]
    H -- no --> L{Scheduling future<br/>civil-time events?}
    L -- yes --> M[Zone + wall time + rule,<br/>expanded at read time - Rungs 4-5]
    L -- no --> N[Store instants as UTC.<br/>Default rules apply.]
```
**The takeaway: almost every time decision reduces to five questions — cross-machine comparison, elapsed time, exclusivity, concurrent writes, future civil events — and each has one defensible default.**

### Operations: the part the textbooks skip

A design that assumes "NTP keeps us within a few hundred milliseconds" has made clock synchronization a **load-bearing dependency**, and load-bearing dependencies get monitored. Kleppmann's framing is exact: robust software needs to *tolerate* incorrect clocks, but somebody also has to *notice* them, because a wrong clock mostly doesn't crash anything — it quietly corrupts.

Your operational posture, concretely:

- **Monitor clock offset on every node** like you monitor disk space: export each node's estimated offset from its NTP/chrony source, alert when it exceeds the bound your designs assumed, and have a defined action (typically: eject the node from the pool, then investigate). If no design document states an assumed bound, that is itself the finding.
- **Decide your leap-second policy once, globally.** Options from Rung 7: take the raw leap second (and trust your kernels and JVMs — history says don't), smear it, or follow your cloud provider's smear. The one unforgivable configuration is a *mixed* fleet where some nodes smear and some don't: during the smear window they legitimately disagree by up to a second, and every cross-node assumption above gets stress-tested at once, at midnight UTC, on a date you didn't pick.
- **Treat tzdb updates as routine patching** (Rung 3): the database changes multiple times a year, sometimes on weeks of notice when a government moves a DST date. Know which layer owns the tzdb on each platform you run (OS package, language runtime, bundled library), and have a cadence for updating it. A stale tzdb is a correctness bug with a countdown timer.
- **Write the "clock is wrong" runbook before you need it.** It should answer: how do we detect a skewed node (monitoring above)? What do we do first (fence it out, don't "fix" the clock under live traffic — remember that *stepping* a clock backward under load is itself an outage mechanism)? Which data do we audit afterward (everything from the time-bug checklist that node touched: TTLs, LWW writes, issued tokens)? Who decides whether to slew or step?
- **Test with hostile clocks.** Chaos tooling can skew a node's clock, pause processes (SIGSTOP is a free GC-pause simulator), and delay packets. A system that has never run with a deliberately wrong clock has an untested failure mode in production only.

### The synthesis

Rungs 1-5 were about time as *civil label* — costumes, rulebooks, calendars. Rungs 6-7 were about time as *physical reading* — drift, skew, leaps. Rungs 8-9 were about time as *causal order* — happens-before, intervals, waiting out doubt. The three kinds of time from the very first rung.

The architect's discipline is refusing to let one kind impersonate another. A wall-clock timestamp impersonating a causal order gives you LWW data loss. A civil label impersonating an instant gives you the DST double-fire. An expired-lease check impersonating mutual exclusion gives you the two-writer corruption. Every mechanism in this lesson — fencing tokens, monotonic timeouts, vector clocks, commit-wait, zone-aware schedules — is a way of using the *right* kind of time for the question being asked, plus an explicit, written-down acceptance of what still breaks.

## The workflow (copy this)

Use this in design reviews and when auditing an inherited system. It is the five-question flowchart above, expanded into steps.

**Step 1 — Inventory the time surface.** List every feature that: compares timestamps across machines, measures elapsed time, claims single-writer exclusivity, resolves concurrent writes, expires anything (TTLs, tokens, certs, sessions), or schedules future civil-time events. Grep for wall-clock reads used in subtraction; grep for lock acquisitions; list every cron/scheduler entry.

**Step 2 — For each item, name the mechanism and the accepted failure.** Use the table. The output is one line per feature: *"Job locks: lease via etcd + fencing token checked by the blob store; accepted failure: a paused worker's completed work is discarded and retried."* If you cannot write the second clause, the design is not done.

**Step 3 — Fence every exclusivity claim.** For each "only one node may X," identify the token source (etcd revision, ZK zxid, DB sequence, Raft term) and — critically — the enforcement point downstream that rejects stale tokens. No enforcement point, no exclusivity.

**Step 4 — Fix elapsed-time measurement.** Convert every duration/timeout computation to the monotonic clock. This is the highest fix-per-keystroke ratio in the whole audit.

**Step 5 — Interrogate every timeout.** For each: what happens when it fires against a node that is slow, not dead? Is the triggered action idempotent or fenced? Does the timeout ladder compose within the end-to-end budget?

**Step 6 — Set the operational floor.** Clock-offset monitoring with an alert threshold matching the bound assumed in Step 2; a single fleet-wide leap-second policy; a tzdb update owner and cadence; the wrong-clock runbook.

**Step 7 — Break it on purpose.** Skew one staging node's clock by minutes; SIGSTOP a lock holder past its lease and resume it; run a DST transition in a test calendar. Each of these should produce either correct behavior or a *detected* failure — never silence.

## Produce the artifact

Produce a **Clock Reliance Audit** for a system you actually know (something you've built or operate — a job queue, a booking app, a sync engine). One page, three sections:

1. **Time-surface inventory** (Step 1): the table of features touching time, each tagged with which of the five questions it falls under.
2. **Mechanism + accepted failure** (Step 2): one line per feature in the exact format above — mechanism, then "accepted failure:" clause. Include at least one exclusivity claim with its fencing token source and enforcement point, or an explicit finding that one is missing.
3. **Operational floor** (Step 6): current state vs required state for offset monitoring, leap-second policy, tzdb ownership, and the runbook — with the single most dangerous gap highlighted.

You are done when a reader could point at any feature and you could answer, without hesitation, "here is the lie that breaks it, and here is why we're okay with that or how we detect it."

## Pitfalls

- **Checking the time before acting, and calling it safety.** The check-then-act gap is exactly where pauses land. If correctness depends on "the lease was valid when I checked," you have the two-writer bug. Only a downstream token check closes the gap.
- **Using timestamps as fencing tokens.** "Newest timestamp wins" across nodes just re-imports clock skew into your mutual exclusion. Tokens must come from one monotonic authority.
- **A lock service without a participating resource.** Distributed locks whose protected resources don't verify anything protect against politeness failures, not pauses.
- **LWW by default, decided by nobody.** The most common finding in real audits: concurrent-write resolution fell out of a database default, and no one ever wrote down that silent write loss was accepted.
- **Wall-clock elapsed time.** Timeouts firing at negative durations, metrics with impossible latencies, TTLs that jump — all one grep away from fixed.
- **Assuming "NTP is on" equals "clocks are right."** Unmonitored NTP fails silently: blocked UDP, a misconfigured server, VM guests fighting their hypervisor. If skew would corrupt data, offset is a paged metric, not a hope.
- **Mixed leap-second handling across a fleet.** Half smeared, half stepped means guaranteed disagreement during the event — pick one policy everywhere, including managed services you depend on.
- **Confusing "we survived the failure" with "we detected the failure."** A skewed clock that quietly drops writes for a week is worse than a crash. For every accepted failure mode, ask: would we *know*?

> **Common misconception:** "We can make the lease problem go away by making leases short and re-checking validity right before every write." No. The pause can land *between* the check and the write, and the check compares two clocks that can disagree. Shorter leases only shrink the window and increase churn; they cannot close the gap, because any time-based check is itself an operation that takes an unbounded amount of time to act on. The gap is closed only by making the resource reject stale writers — fencing — which converts a time question into a sequence question. This is the single most important idea on this rung: **when correctness matters, safety must not depend on any node's opinion of what time it is.**

## Terms used

- **Process pause** — any interval where a running process makes no progress without knowing it (GC stop-the-world, VM migration, swapping, SIGSTOP); indistinguishable from network delay from the outside.
- **Lease** — a lock with an expiry time, so a dead holder's lock eventually frees itself; safe only when paired with fencing.
- **Fencing token** — a strictly increasing number issued with each lease/leadership grant; downstream resources reject writes bearing older tokens.
- **Failure detector** — the component deciding a node is dead; in practice always a timeout, hence always a guess that can be wrong in both directions.
- **Last-write-wins (LWW)** — resolving concurrent writes by keeping the one with the highest timestamp; silently discards the others and inherits clock skew.
- **Epoch / term number** — the fencing token of consensus protocols; messages from older epochs are rejected.
- **External consistency** — transaction order matches real-time order as observed by clients (Rung 9's prize, bought with commit-wait).
- **Clock offset monitoring** — exporting each node's estimated deviation from its time source and alerting past a bound your designs assumed.
- **Runbook** — the pre-written operational procedure for a failure class; here, "a node's clock is wrong."

## Going deeper

- **Kleppmann, *DDIA*, ch. 8 "The Trouble with Distributed Systems"** — the canonical source for this rung: pauses, unreliable clocks, leases, fencing tokens, and the "truth is defined by the majority" framing. Read it twice; it rewards it. (Ch. 9 continues into consensus, where epoch numbers generalize fencing.)
- **Lamport 1978** (Rung 8's canon) — reread the introduction *after* this lesson; the opening argument that "happened before" cannot be defined by physical clocks is the philosophical root of everything here.
- **Kleppmann's "How to do distributed locking"** essay — the widely cited critique of the Redlock algorithm; the fencing-token argument applied to a real, popular lock design. Read alongside the response from Redlock's author for the full debate.
- **The Spanner paper** (Rung 9's canon) — the other end of the spectrum: what it costs to make physical time trustworthy enough to order transactions.
- **Chrony and ntpd documentation** on slewing vs stepping, and your cloud provider's published time-service and leap-smear documentation — the operational half of this lesson, from the operators themselves.
- **Jepsen analyses** (jepsen.io) — real distributed databases tested under partitions, pauses, and clock skew; the failure reports are this lesson's checklist running against production-grade systems.

## Check yourself

1. Walk through the lease failure scenario from memory: what sequence of perfectly-correct behaviors leads to two writers, and why can't the client fix it by checking its lease before every write?
2. What two properties must a fencing token have, and which component of the system must enforce it for the scheme to work at all?
3. Your inventory service resolves concurrent stock updates with last-write-wins on wall-clock timestamps. Name two distinct ways clock skew can corrupt the data, and which mechanism from the table you'd propose instead.
4. Why are network delay, process pauses, and clock error described as "one family of lies"? Give the property that makes them interchangeable from an observer's point of view.
5. Name four items from the operational floor — the things an ops team must have in place once a design assumes bounded clock skew.

<details><summary>Answers</summary>

1. A acquires a 30s lease; A pauses (GC/VM migration) longer than the lease; the lock service correctly expires it; B acquires the lease and writes; A resumes unaware any time passed and also writes — two writers. Checking before writing doesn't help because the pause can occur between the check and the write, and the check compares clocks that can disagree; no time-based check can close a gap that is itself subject to unbounded delay.
2. It must be strictly increasing across grants and issued by a single authority (lock service sequence, etcd revision, ZK zxid). The *protected resource* (storage/downstream system) must enforce it by rejecting writes with tokens lower than the highest it has seen — enforcement at the resource, not at the client, is the whole point.
3. (a) A node with a fast clock wins against *later* legitimate writes from slow-clocked nodes — newer data silently lost; (b) deletions can be undone or wrong writes can "win the past" — e.g., a tombstone stamped by a slow clock loses to an older surviving write, resurrecting data. Since losing stock updates is unacceptable, use causality-aware resolution (vector clocks with app-level merge) or route stock mutations through a single leader/sequencer for a true total order.
4. From outside a node, all three produce the same observable: expected messages/actions don't arrive when they should, then may arrive later as if nothing happened. A 30s GC pause, a 30s network delay, and a 30s clock error are indistinguishable to an observer, so any design must handle them as one phenomenon — unbounded, undetectable lateness.
5. Clock-offset monitoring with alerts at the bound the designs assumed (plus a defined eject-the-node action); one fleet-wide leap-second policy (smear or step, never mixed); an owner and cadence for tzdb updates; a written "clock is wrong" runbook (detect, fence out, slew-vs-step decision, post-incident data audit). Bonus: chaos testing with deliberately skewed clocks and SIGSTOP'd lease holders.

</details>

## TL;DR

- Network delay, process pauses, and clock error are one family: unbounded, undetectable lateness. Design for the family, not just the clock.
- A paused process doesn't know it was paused — so "I checked my lease just now" proves nothing. Check-then-act has an unclosable gap.
- Fencing tokens close it: a strictly increasing grant number, enforced *by the protected resource*, turns a time question into a sequence question.
- Timestamps are never valid fencing tokens; epochs/terms in consensus protocols are fencing tokens by another name.
- Every timeout is a guess wrong in both directions; measure it on the monotonic clock and make whatever it triggers safe against "slow, not dead."
- Choose an ordering mechanism per feature — LWW, Lamport, vector clocks, single sequencer, bounded-uncertainty — and write down the accepted failure mode. Undocumented LWW is the most common silent-data-loss default.
- Audit checklist: cross-node comparisons, TTL/retention, schedules, cert/token expiry, idempotency windows, timeout math, every exclusivity claim, every LWW site.
- Operations floor: monitor clock offset like disk space, one leap-second policy fleet-wide, scheduled tzdb updates, a wrong-clock runbook, chaos tests with hostile clocks.
- A survived-but-undetected failure is worse than a crash: for every accepted lie, ask "would we know?"
- The rung in one line: when correctness matters, safety must not depend on any node's opinion of what time it is.
