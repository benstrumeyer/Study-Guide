# Why Replicate At All

> Copying data is easy; copying data that keeps changing is the entire field.

**Tier:** 1/10 - Why Copies | **Lesson handle:** `why-replicate`

## Intuition

Imagine you keep your only copy of a novel-in-progress on one laptop. Three separate anxieties should be nagging at you:

1. **The laptop might die.** Hard drives fail, coffee gets spilled, machines get stolen. One copy means one point of failure.
2. **The laptop might be far away.** If you're traveling and the manuscript lives on a desktop at home, every edit round-trips across the world. Distance is latency.
3. **The laptop might be busy.** If ten editors all want to read the draft at once, one machine serving all of them becomes the bottleneck.

The fix for all three is the same instinct: **make copies and put them in different places.** That's replication. A *replica* is simply a node (a machine, a process, a database instance) that holds a copy of the same data.

If the manuscript were finished — frozen forever — replication would be a solved, boring problem: run `copy`, verify a checksum, done. Static content distribution (think: mirroring a CD image to a dozen download servers) is exactly this, and nobody writes textbook chapters about it.

The trouble starts the moment the data *keeps changing*. You fix a typo on your laptop. Now the copy at home is wrong. An editor in another city adds a comment to *their* copy at the same moment. Now there are three versions of the truth and no obvious answer to "what does the manuscript actually say?" Every hard problem in this entire ladder — replication lag, write conflicts, quorums, Raft, Paxos, fencing tokens — is downstream of this one fact:

**Replication is not the problem of copying data. It is the problem of keeping N copies in agreement while writes keep arriving and machines keep failing.**

Kleppmann's *Designing Data-Intensive Applications* opens chapter 5 with essentially this observation, and the rest of the ladder is the field's forty-year effort to answer it.

## What's actually happening

### The three motivations, precisely

Systems replicate data for three reasons, and it matters which one is driving a given design, because they pull the architecture in different directions.

| Motivation | What it buys you | What it pressures the design toward |
|---|---|---|
| **Fault tolerance / high availability** | The system keeps working when a node dies, a disk fails, or a whole datacenter goes dark | Copies must be *independent* — different machines, racks, availability zones; and the system needs a story for *which copy takes over* |
| **Latency / geo-locality** | Users read data from a replica near them instead of crossing an ocean | Copies spread across regions — which stretches the time it takes for a change to reach every copy |
| **Read scaling (throughput)** | Many replicas can each serve read queries, multiplying total read capacity | Lots of copies — which multiplies the number of places a write must eventually land |

**Caption-style takeaway: all three motivations want *more copies in more places*, and every additional copy in every additional place makes "keep them identical" harder.**

Notice what's *not* on the list: replication does not, by itself, scale **writes**. Every replica must eventually apply every write (otherwise it stops being a replica of the same data). Ten replicas mean ten machines each doing the full write workload. Scaling writes is the job of *partitioning/sharding* — splitting the data so different nodes hold different subsets — which is a different technique that composes with replication but is out of scope for this ladder.

### Replica

A **replica** is a node that stores a copy of the dataset (or, in partitioned systems, a copy of one partition — but for this ladder, picture the whole dataset). The core design question of the entire field is:

> When a write arrives, how does it get onto every replica, and what do we tell the client in the meantime?

The three broad answers — one designated node accepts all writes (single-leader), several nodes may accept writes (multi-leader), any node may accept writes (leaderless) — are rungs 2 and 4. For now, just hold the question.

### Two very different kinds of failure

To reason about replication you must keep two failure modes distinct, because they demand different defenses and get confused constantly:

- **Node failure:** a machine crashes, its disk dies, its process is killed, someone unplugs it. The node is *gone* (perhaps temporarily). Crucially, in the classic "crash-stop" or "crash-recovery" model, a failed node does nothing — it doesn't send messages, it doesn't lie, it just falls silent.
- **Network failure (partition):** the machines are all healthy, but messages between some of them are lost or delayed. The node is *fine* — you just can't reach it, or it can't reach its peers.

Here's the vicious part: **from the outside, these two are indistinguishable.** If replica B stops answering replica A, A cannot tell whether B crashed, B is alive but the link is down, B is merely slow (garbage-collection pause, overloaded CPU), or A's own network is the broken one. There is no reliable "are you actually dead?" test in an asynchronous network — all you have are timeouts, and a timeout only tells you "I didn't hear back in time," not why.

```mermaid
flowchart TD
    A["Replica A stops hearing from Replica B"] --> Q{"What actually happened?"}
    Q --> C1["B crashed<br/>(node failure)"]
    Q --> C2["Network dropped the link<br/>(partition — B is fine)"]
    Q --> C3["B is alive but slow<br/>(GC pause, overload)"]
    Q --> C4["A's own network is broken<br/>(A is the isolated one)"]
    C1 --> X["A observes the exact same thing in all four cases:<br/>silence past a timeout"]
    C2 --> X
    C3 --> X
    C4 --> X
    X --> D["Any recovery action A takes must be safe<br/>even if it guessed the cause wrong"]
```

**The takeaway: silence is ambiguous — every failure-handling decision in a distributed system is a bet made without knowing which of four situations you're actually in.**

Why does the distinction matter if you can't observe it? Because the *consequences of guessing wrong* differ wildly. If B truly crashed and A takes over B's duties, great. If B was merely partitioned away and A takes over, you may now have **two nodes both believing they're in charge** — accepting writes independently, diverging silently. That catastrophe has a name, *split brain*, and rungs 6 and 9 are largely about preventing it. For now, plant the flag: **the ambiguity of silence is the root cause of most of the machinery you'll learn later.**

### Why change is the hard part: divergence

Walk through the smallest possible example. Three replicas (A, B, C) each hold `balance = 100`. A client sends a write: `balance = 150`. The write reaches A immediately, B a moment later, and — because the network is having a bad day — C not for several seconds.

```mermaid
sequenceDiagram
    participant Client1 as Writer
    participant A as Replica A
    participant B as Replica B
    participant C as Replica C
    participant Client2 as Reader

    Note over A,C: All replicas: balance = 100
    Client1->>A: write balance = 150
    A->>B: propagate write
    Note over B: balance = 150
    A--xC: propagate write (delayed by network)
    Note over C: still balance = 100
    Client2->>C: read balance
    C-->>Client2: 100  (stale!)
    Client2->>B: read balance (retry / refresh)
    B-->>Client2: 150
    Note over Client2: Same question, two answers,<br/>seconds apart
    A->>C: write finally arrives
    Note over C: balance = 150 (converged)
```

**The takeaway: between the moment a write lands on the first replica and the moment it lands on the last, the copies disagree — and any reader who touches the wrong replica sees the past.**

That window of disagreement is unavoidable in any physical system: propagating a change takes nonzero time, and networks delay or drop messages. So the real questions of the field are not "can we avoid divergence?" (no) but:

1. **How long does the window last, and who is allowed to notice it?** (Rung 3: replication lag and read guarantees.)
2. **What if two writes happen during the window, on different replicas?** (Rung 4: conflicts.)
3. **How many replicas must confirm before we tell the client "done"?** (Rungs 2 and 5: sync/async, quorums.)
4. **Who decides the authoritative order of writes, and what happens when that decider fails?** (Rungs 6-8: consensus.)

Every one of those is a question about *change*, not about *copying*. Hence the handle for this rung: copying data is easy; copying data that keeps changing is the entire field.

### The first look at consistency vs availability

Now combine the two ideas — ambiguous failure and divergence — and you hit the field's most famous tension.

Suppose a network partition splits your replicas: A and B on one side, C on the other. Clients on C's side keep sending reads and writes to C. C faces a forced choice:

- **Refuse to serve.** "I can't reach a majority of my peers; I might be stale or my writes might conflict; come back later." This preserves **consistency** (no one ever observes divergent data) at the price of **availability** (some clients get errors even though C is a perfectly healthy machine).
- **Serve anyway.** Answer reads from possibly-stale local data; accept writes that the other side doesn't know about. This preserves **availability** at the price of **consistency** — readers may see old data, and when the partition heals, C's writes and A/B's writes must somehow be reconciled.

```mermaid
flowchart TD
    P["Network partition:<br/>replica C cut off from A and B"] --> Q{"Client asks C<br/>for a read or write"}
    Q -->|"C refuses until it can<br/>coordinate with peers"| CP["Choose CONSISTENCY<br/>Clients see errors or waits<br/>but never divergent data"]
    Q -->|"C serves from local state,<br/>reconcile later"| AP["Choose AVAILABILITY<br/>Every healthy node answers<br/>but answers may be stale or conflict"]
    CP --> N["No free lunch: the partition forces the choice.<br/>You pick which failure the user experiences."]
    AP --> N
```

**The takeaway: during a partition you cannot have both — a cut-off replica either goes silent (consistent but unavailable) or keeps talking (available but possibly wrong), and system design is deciding in advance which.**

This is the intuition behind the CAP theorem, which you'll see cited (and mis-cited) everywhere. Treat it gently for now — the formal statement is narrower than folklore suggests, and Kleppmann himself argues the theorem is too blunt an instrument for real design work. What survives scrutiny, and what you should internalize at rung 1, is just this: **when replicas can't talk to each other, "always answer" and "always agree" become mutually exclusive, and every replicated system has made a choice — explicitly or by accident — about which one bends.** Rungs 3, 5, and 9 will sharpen this into precise, named guarantees.

> **Common misconception:** "We run three replicas, so we can handle failures *and* our reads scale *and* users everywhere get low latency — replication solved all three." Not automatically, and sometimes not at all. The three motivations *conflict* in the details. Fault tolerance wants a failover story and enough confirmed copies before acknowledging a write (which *adds* latency). Geo-locality wants replicas far apart (which *stretches* the divergence window). Read scaling wants many replicas serving reads (which *multiplies* opportunities to read stale data). A design that names which motivation is primary will make coherent tradeoffs; a design that assumes replication is a free three-for-one will discover the conflicts in production. And none of the three helps write throughput — that's partitioning's job.

### One more framing to carry up the ladder

It's worth naming the shape of the solution space before you climb, so the later rungs land in an organized mind. Every replicated system answers three questions:

1. **Who may accept writes?** One node (single-leader), a few (multi-leader), or any (leaderless). This is the biggest fork in the road — rungs 2 and 4.
2. **When do we acknowledge a write?** After one copy is durable? After all? After some majority? This trades durability against latency — rungs 2 and 5.
3. **What do readers get to assume?** Nothing (eventual consistency), or named guarantees like read-your-writes — rung 3.

And beneath all three sits the enforcement problem: whatever the rules are, they must keep holding *while nodes crash and networks partition and nobody can tell which is which*. That's what consensus (rungs 6-8) and fencing (rung 9) are for.

## The workflow (copy this)

When you encounter any replicated system — a database you're evaluating, a design doc you're reviewing, an interview whiteboard — run this five-question audit. It's the rung-1 lens, and it stays useful all the way up the ladder.

1. **Why is this data replicated?** Name the primary motivation: fault tolerance, latency/geo-locality, or read scaling. If the answer is "all three equally," be suspicious — push until one is primary, because it dictates the tradeoffs. → *Verify: you can state, in one sentence, which failure or slowness the replication exists to prevent.*
2. **How many replicas, and where?** Same rack? Same datacenter? Cross-region? Placement determines both what failures you survive (two replicas in one rack die together) and how big the divergence window is (cross-region propagation is slower than cross-rack). → *Verify: for each replica, you can say what failure it protects against that the others don't.*
3. **Does the data change, and how fast?** Write rate and write pattern determine how hard the hard part is. Effectively-immutable data (published articles, container images) makes replication nearly trivial; hot mutable data (account balances, inventory counts) buys the whole ladder. → *Verify: you can characterize the write rate qualitatively and name the most-contended piece of data.*
4. **During the divergence window, who can notice?** Trace one write and one concurrent read from a different replica, like the sequence diagram above. Is a stale read harmless (a like-count off by one) or harmful (a double-spent balance)? → *Verify: you've written down one concrete stale-read scenario and labeled it acceptable or unacceptable.*
5. **When silence happens, what's the bet?** Pick a replica, imagine it goes silent, and ask: does the system treat it as dead (and risk split brain if it wasn't) or wait (and risk unavailability if it was)? You won't be able to fully evaluate the answer until later rungs — but you can already *find* where the choice is made. → *Verify: you can point at the timeout, the failover trigger, or the "we just page a human" gap.*

## Produce the artifact

Write a one-page **Replication Rationale** for a system you actually know — a database at work, a side project, even a hypothetical you invent (e.g., a URL shortener, a multiplayer game's leaderboard). Structure it exactly as the workflow above:

- **System & data:** one paragraph — what the data is, roughly how it's read and written.
- **Primary motivation:** which of the three, and one sentence defending why it's primary over the other two.
- **Replica map:** a small diagram (three boxes is fine) showing replica count and placement, annotated with which failure each placement survives.
- **Divergence scenario:** your own version of the sequence diagram — one write, one concurrent read from a lagging replica, and a verdict: is the stale read acceptable here? Why or why not?
- **Silence scenario:** one paragraph — replica X goes quiet; list the four possible causes from this lesson and state what you'd *want* the system to do, acknowledging you don't yet know the safe mechanism (that's rungs 6 and 9).
- **Open questions:** three questions this exercise raised that you can't answer yet. Keep the page; you'll answer them as you climb, and the diff between this page and your rung-10 understanding is the measure of the ladder.

Done well, this page is also exactly the framing section of a real design doc — the part most engineers skip and most incidents trace back to.

## Pitfalls

- **Treating replication as backup.** Replication propagates *everything* — including the `DELETE FROM users` you ran by accident, which arrives at every replica within the divergence window. Replicas protect against machine failure; backups protect against bad writes. You need both, and they are not interchangeable.
- **Assuming replication scales writes.** Every replica applies every write. Adding replicas adds read capacity and fault tolerance; write scaling requires partitioning. Designs that add replicas to fix write bottlenecks make the problem *worse* (more copies to keep in sync).
- **Forgetting that copies must be independent to tolerate faults.** Three replicas on the same physical host, the same rack, or behind the same switch share fate. The fault-tolerance motivation is only served to the degree the replicas' failure causes are uncorrelated.
- **Believing you can distinguish a dead node from a slow one.** Any design step that begins "when we detect the node has crashed…" is hiding the ambiguity-of-silence problem. You detect *silence*, never *death*. Systems that forget this promote a second writer while the first is still alive.
- **Ignoring the divergence window because it's usually milliseconds.** "Usually" is doing enormous work in that sentence. Under load, during recovery, or across regions, lag can stretch to seconds or minutes (rung 3 is about exactly this). If your correctness argument requires the window to be small, you don't have a correctness argument — you have a weather forecast.
- **Invoking "CAP theorem" to end a design discussion.** At this rung, use the tension qualitatively: partitions force a choice between answering and agreeing. Wielding the formal theorem correctly requires precision about what "consistent" and "available" mean in its statement — precision this ladder builds up rather than assumes.

## Terms used

- **Replication** — keeping copies of the same data on multiple nodes, and propagating changes so the copies agree.
- **Replica** — a node holding one such copy.
- **Node** — one machine/process participating in the system.
- **Fault tolerance / high availability** — the system continues operating despite node or network failures.
- **Latency** — time between a request and its response; here, dominated by physical distance and propagation delay.
- **Read scaling** — increasing total read throughput by letting multiple replicas serve reads.
- **Partitioning (sharding)** — splitting a dataset so different nodes hold different subsets; the write-scaling counterpart to replication (out of scope for this ladder).
- **Node failure** — a node stops working (crash, disk death); in the crash model it falls silent rather than misbehaving.
- **Network failure / partition** — nodes are healthy but messages between some of them are lost or delayed.
- **Timeout** — the only failure detector available in practice: "I didn't hear back within T." Detects silence, not its cause.
- **Divergence window** — the interval during which some replicas have applied a write and others haven't.
- **Stale read** — a read served by a replica that hasn't yet applied a relevant write.
- **Eventual consistency** — the weak promise that, absent new writes, replicas converge *eventually* (unbounded); sharpened at rung 3.
- **Split brain** — two nodes simultaneously acting as the authoritative writer; previewed here, dissected at rung 9.
- **Consistency vs availability tension** — during a partition, a cut-off replica must either stop serving (consistent, unavailable) or serve possibly-stale/conflicting data (available, inconsistent).

## Going deeper

- Kleppmann, *Designing Data-Intensive Applications*, ch. 5 opening pages — the three motivations and the "the difficulty is change" framing this lesson follows; read just the intro and "Leaders and Followers" preamble, saving the rest for rung 2.
- Kleppmann, DDIA ch. 8 ("The Trouble with Distributed Systems") — the definitive treatment of why silence is ambiguous: unreliable networks, process pauses, and clocks. Technically ahead of this rung, but the first half reads fine now and will make rungs 6-9 feel inevitable.
- Kleppmann's critique of CAP (search: "A Critique of the CAP Theorem," Kleppmann) — for when someone cites CAP at you in a meeting and you want the precise version.
- The rest of this ladder: rung 2 answers "who accepts writes" for the most common case; rung 3 measures the divergence window; rung 5 counts copies; rungs 6-9 make failure handling safe.

## Check yourself

1. Name the three motivations for replication, and for each, give one design pressure it creates that conflicts with one of the others.
2. Why can't replica A ever be certain that silent replica B has crashed? List at least three distinct situations that look identical to A.
3. A team adds three read replicas to fix a database that's bottlenecked on writes. What happens, and why?
4. Walk through the divergence window: describe, step by step, how a client can read `balance = 100` seconds *after* another client successfully wrote `balance = 150`.
5. During a network partition, a cut-off replica receives a read request. What are its two options, and what does each sacrifice?

<details><summary>Answers</summary>

1. **Fault tolerance** — wants independent placement and confirmed copies before acking writes, which adds write latency (conflicts with the latency motivation). **Latency/geo-locality** — wants replicas spread far apart, which stretches the divergence window (conflicts with keeping copies in agreement / fault-tolerant failover across regions). **Read scaling** — wants many replicas serving reads, which multiplies chances of stale reads and the number of places every write must land (conflicts with consistency and with fast, confirmed writes).
2. Because in an asynchronous network the only observable is silence past a timeout, and silence is consistent with: (a) B crashed; (b) the network link dropped while B runs fine; (c) B is alive but stalled/slow (GC pause, overload); (d) A's own connectivity is broken and A is the isolated one. No message A fails to receive can tell these apart.
3. Nothing improves — likely things get worse. Replication doesn't scale writes: every replica must apply every write, so the write bottleneck remains and there are now more copies to keep in sync. Write scaling needs partitioning, not more replicas.
4. Writer sends `balance = 150`; it lands on replica A (and is acknowledged); propagation to replica C is delayed by the network. Seconds later a reader's request is routed to C, which hasn't applied the write yet and still holds `balance = 100`. C answers from its local (stale) state. Once propagation completes, C converges to 150 — but the reader already saw the past.
5. **Refuse to serve** until it can coordinate with its peers — preserves consistency (no divergent answers) but sacrifices availability (a healthy machine returns errors). **Serve from local state** — preserves availability but sacrifices consistency (reads may be stale; accepted writes may conflict with the other side and need reconciliation after the partition heals).

</details>

## TL;DR

- Replication = keeping copies of the same data on multiple nodes; a replica is one such copy.
- Three motivations: fault tolerance, latency/geo-locality, read scaling — name which one is primary, because they conflict in the details.
- Replication does **not** scale writes (every replica applies every write) and is **not** a backup (it faithfully copies your mistakes).
- Static data makes replication trivial; the entire field exists because data changes while copies are being kept.
- The divergence window — between the first and last replica applying a write — is physically unavoidable; design decides how long it is and who may notice.
- Node failure and network failure are different problems but produce the identical observation: silence past a timeout. You detect silence, never death.
- Guessing "dead" about a node that was merely partitioned is how you get two writers at once (split brain — rung 9's subject).
- During a partition, a cut-off replica must choose: stop answering (consistent, unavailable) or answer anyway (available, possibly stale/conflicting). Every system has made this choice, explicitly or by accident.
- The ladder ahead: who accepts writes (rungs 2, 4), how stale reads get tamed (3), how many copies count (5), how the decider is chosen safely (6-8), how stale deciders are fenced off (9), and how real systems assemble it all (10).
