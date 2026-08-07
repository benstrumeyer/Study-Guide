# Distributed Systems: Tools

> The staff engineer's instrument panel for a domain where the failure you're chasing is, by definition, invisible from any single machine — every tool here exists to reconstruct one causal story out of many partial, unsynchronized, lying viewpoints.

The hard truth from [the concepts ladder](./concepts.md) is that a remote call has three outcomes, not two, and the third — *you never find out* — is exactly the one no local debugger can see. That shapes the whole toolbox. In a single process you attach a debugger, set a breakpoint, and watch state. Across a network there is no single state and no single clock; there is a swarm of nodes each holding a fragment of the truth, none of which can distinguish a dead peer from a slow one. Every instrument below is a way to stitch those fragments back into one timeline you can reason about. Pick tools for what question they answer, not for what's fashionable.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Distributed tracing** (OpenTelemetry, spans + trace IDs) | "This one request touched twelve services — where did the time go, and where did it die?" | Latency you can't localize; a request that succeeds sometimes and hangs other times; anything crossing 3+ hops |
| **Structured logs + correlation IDs** | "What actually happened to *this specific request*, in order, across every node it touched?" | Reconstructing a single failed transaction; proving whether the far side ran the effect after a client saw a timeout |
| **Metrics + percentile dashboards** (RED/USE, p50/p99/p999) | "Is this systemic, and how bad at the tail?" | First 60 seconds of any incident; capacity questions; spotting the herd before it stampedes |
| **Fault / chaos injection** (toxiproxy, latency/partition injectors) | "What does my system actually do when the network drops, delays, or partitions — not what I hope it does?" | Before shipping; validating timeouts, retries, and failover *are wired correctly*; reproducing a partition-only bug |
| **Consistency / linearizability checkers** (Jepsen-style history analysis) | "Under partition and reordering, does my datastore actually honor the consistency model it advertises?" | Choosing or trusting a replicated store; validating a home-grown quorum or dedup scheme |
| **Packet + connection inspection** (tcpdump, Wireshark, ss/netstat) | "Is the message even leaving the box, and is the socket healthy?" | 'It's the network' claims; silent hangs; suspected retransmits, RSTs, or half-open connections |
| **Clock-offset / NTP monitoring** | "How far apart are my nodes' wall clocks *right now*?" | Any ordering or last-write-wins logic; before you trust a timestamp to decide who won |
| **Load / traffic generators** | "At what concurrency does the tail blow up and the retries turn into a herd?" | Capacity planning; reproducing thundering-herd and retry-storm dynamics safely |

## Core tools, deeply

### Distributed tracing

**What it is.** A trace is the whole life of one request rendered as a tree of spans — one span per unit of work per service — all carrying a shared trace ID that is propagated across every hop. OpenTelemetry is the vendor-neutral way to emit them. It is the closest thing this domain has to a stack trace, except it spans machines instead of stack frames.

**How a staff engineer actually uses it.** Not "look at the pretty waterfall." The tutorial shows you a clean trace; the real work is with the *pathological* ones. You pull the traces at p99, not the median, because the median request is healthy and boring — the tail is where the bug lives. You look for the gap: the span that shows a big chunk of wall-clock time with no child span underneath it, which means the time was spent *waiting* — on a lock, a slow dependency, a retry backoff, a connection-pool queue. You compare a hung trace against a healthy one for the same endpoint and find the divergence point. And you use traces to answer the Rung-1 question directly: when a client saw a timeout, did the downstream span exist and complete? If it did, the effect happened — the response just got lost coming back, and now you know you have a duplicate-effect risk, not a lost-work problem.

**One power move.** Propagate a business identity into the trace as an attribute — the idempotency key, the order ID, the tenant. Then when support says "customer X was charged twice," you query traces by that key and instantly see both requests, both downstream charge spans, and whether your dedup fired between them. You've turned an unfalsifiable "maybe it double-charged" into a timeline you can point at.

**Its blind spot.** A trace only shows work that was *instrumented and emitted*. The message that never left the sender, the retry that happened below your instrumentation, the span that was dropped because the process crashed before flushing — none of those appear. Tracing is superb at "where did the time go among the things I saw" and blind to "the thing that silently never happened." It also usually samples, so the one-in-ten-thousand failure may simply not be in your data.

### Structured logs with correlation IDs

**What it is.** Log lines emitted as key-value records (not prose), every one tagged with the same request/correlation ID so you can filter the firehose down to a single request's story across every service it touched.

**How a staff engineer actually uses it.** Tracing tells you *where* time went; logs tell you *what the code decided and why*. The staff move is treating the correlation ID as the spine of every incident: grab it once (from the trace, the error, the customer report), then replay the exact ordered sequence of decisions across nodes. This is the tool that resolves the domain's signature ambiguity — dead or just slow. A slow node still logs; it's just late. A dead node's log simply stops mid-story. The shape of the silence tells you which failure you have. You also read logs to confirm idempotency behavior: did the second request find the stored key and short-circuit, or did it execute the effect again? That line is the difference between a working dedup and a lawsuit.

**One power move.** Log the *decision*, not just the event — "retry 3/5, backoff 800ms, reason=timeout" beats "retrying." When a herd forms, that one field lets you prove the retries were your own clients re-synchronizing, and lets you count how much of the load on a struggling dependency was self-inflicted.

**Its blind spot.** Logs are per-node and their timestamps come from per-node wall clocks that drift (Rung 6). Merging two nodes' logs by timestamp can *invert causality* — show a response before its request — when the clocks are skewed. Logs tell you what each node believed happened; they do not give you a trustworthy global order. For that you need causal ordering (trace parent/child, or logical clocks), not the timestamp column.

### Metrics and percentile dashboards

**What it is.** Aggregated time series — request rate, error rate, duration distribution (RED); utilization, saturation, errors (USE) — with latency shown as percentiles, never averages.

**How a staff engineer actually uses it.** This is the first screen you open in an incident, because it answers the only question that matters in the first minute: is this one unlucky request or is the system on fire? The discipline is refusing to look at the mean latency, which is a lie that hides the tail — a p50 of 40ms with a p999 of 30 seconds is a system where a slice of users are hanging, and the average buries them. You watch p99/p999 and saturation together: rising saturation (queue depth, pool exhaustion, connection count) *ahead of* rising latency is the fingerprint of a system about to fall over, and it's your window to shed load before the herd arrives.

**One power move.** Put a "retry ratio" and a "timeout ratio" on the dashboard next to raw traffic. A climbing retry ratio is the early warning that your own clients are amplifying a small dependency wobble into an outage — the self-inflicted stampede from Rung 3 — and it shows up on this graph before the dependency actually dies.

**Its blind spot.** Metrics are aggregates: they tell you *that* the p999 is bad and never *which request* or *why*. They have no causality and no per-request identity. A dashboard can tell you the house is on fire and point at the room; it cannot tell you who lit the match. That handoff — from "systemic and this severe" to "this exact request, this exact cause" — is where you jump to traces and logs.

### Fault and chaos injection

**What it is.** Tools that deliberately introduce the network's real behaviors on demand — added latency, dropped packets, severed links (partitions), slow-drip bandwidth, reordered or duplicated delivery. Toxiproxy sits between a service and its dependency and corrupts the connection to order; broader chaos frameworks do it in production.

**How a staff engineer actually uses it.** The staff insight is that *untested failure handling is not failure handling* — a timeout you never triggered, a circuit breaker that never opened, a failover you never forced is code you are merely hoping works. So you inject the exact conditions the concepts guide warns about and watch whether your defenses fire: cut the link to a follower and confirm the leader keeps serving; blackhole a dependency and confirm the circuit breaker opens and you fail fast instead of hanging; add 5 seconds of latency and confirm your timeout actually fires at the value you configured rather than some inherited default ten times larger. You inject *duplicate delivery* to prove your idempotency key really dedups. Most valuably, you inject a *partition* to answer the CAP question empirically (Rung 8): during the split, does the minority side correctly refuse writes, or does it happily serve and set you up for split-brain?

**One power move.** Reproduce a prod-only "impossible" bug by injecting the *specific* insult you suspect — reorder two messages, or duplicate one — in a test harness until the bug appears on demand. A partition/timing bug you can trigger at will is a bug you can fix and then *prove* fixed; one you can only wait for is one you're guessing at.

**Its blind spot.** Injection tests the failures you *thought* to inject. The real outage is often a combination you didn't script — a GC pause on the leader *during* a partial partition *while* a deploy is draining connections. Chaos raises your confidence about known failure modes; it says nothing about the interaction you didn't imagine. Treat a green chaos suite as "these specific defenses work," never as "the system is partition-proof."

### Consistency / linearizability checkers

**What it is.** Tools that hammer a datastore with concurrent operations under injected partitions and reordering, record the real history of calls and returns, and then check whether that history is *explainable* by the consistency model the store claims — linearizable, causal, and so on. Jepsen is the canonical body of work here.

**How a staff engineer actually uses it.** You reach for this exactly when a vendor (or your own past self) says "strongly consistent" and you need to know whether that survives a partition or is only true on a calm network. The value is that it turns Rung 7's spectrum from a marketing word into a falsifiable claim: it will surface the stale read, the lost concurrent write, the moment two clients both believe they hold the lock. You use it before you *trust* a store with data whose corruption would be unrecoverable, and to validate any home-grown quorum, dedup, or leader-election logic you were tempted to write yourself.

**One power move.** Point it at your *own* idempotency or quorum implementation, not just off-the-shelf databases. The exactly-once-effect scheme from Rung 4 has one fatal race — the check-and-act that isn't truly atomic — and a history checker under injected concurrency is how you find out whether two simultaneous retries can both slip through before you find out in production.

**Its blind spot.** It validates the *model*, not your *usage* of it. A store can be flawlessly linearizable and your application still corrupt data because you put an eventually-consistent cache in front of it (the exact incoherence Rung 10 warns against). The checker also can't prove correctness — only find violations. A clean run means "no anomaly in this many operations," not "impossible to violate."

### Packet and connection inspection

**What it is.** Low-level visibility into the wire itself: tcpdump/Wireshark to see the actual packets, and socket-state tools (ss, netstat) to see connection states, retransmits, and queues.

**How a staff engineer actually uses it.** This is the court of last resort, reached when the higher-level tools disagree with reality — the client swears it sent the request, the server swears it never arrived, and someone has to settle it at the layer that can't lie. You drop here to distinguish "the message never left the box" from "it left and the response was lost" — which is precisely the Rung-1 third outcome made concrete. You look at connection state to catch half-open connections (one side thinks it's alive, the other hung up), retransmit storms (the network *is* dropping packets), and exhausted ephemeral ports or backlog queues masquerading as an application slowdown.

**One power move.** When a service intermittently "hangs," check for connections stuck in a half-open or lingering close state before you touch application code. A pile of sockets the app believes are live but the peer has abandoned explains a thread pool draining to zero far more often than any application bug — and it's invisible from the application's own logs.

**Its blind spot.** Packet capture sees bytes, not meaning, and modern traffic is encrypted, so you often see *that* a conversation happened and its timing, not its contents. It's also drinking from a firehose — superb for a single suspected connection, useless as a survey tool. And it tells you nothing about what the application *did* with a message that did arrive.

### Clock-offset monitoring

**What it is.** Continuous measurement of how far each node's wall clock has drifted from a reference, and how large the NTP corrections are when they land.

**How a staff engineer actually uses it.** Rung 6 says never trust the wall clock to order events across machines — but plenty of real systems do it anyway, via last-write-wins. If you have inherited such a system, the offset graph is your risk gauge: it tells you the *maximum silent data loss window*. If two nodes can drift 500ms apart, then any two conflicting writes closer than 500ms can resolve in the wrong order with no error anywhere. You watch this before trusting any timestamp comparison, and you especially watch for NTP corrections large enough to make a clock jump *backward*, which can make a genuinely-later write lose.

**One power move.** Alert on clock offset *before* it causes a data bug, and treat a widening offset as a correctness incident, not a cosmetic one. The alternative is discovering the skew retroactively by reconstructing which of two writes should have won — an investigation you can rarely complete because the losing write is simply gone.

**Its blind spot.** It quantifies the danger; it doesn't remove it. Even perfectly synchronized clocks can't establish causality — two events with identical timestamps might be concurrent or causally related, and the wall clock can't tell you which. For real ordering you need logical or vector clocks (Rung 6), which this tool neither provides nor replaces.

## Choosing under pressure

Which instrument first depends on the shape of the symptom:

- **"A request is slow or hanging, sometimes."** Metrics first, for 30 seconds — systemic or isolated? Then the p99 traces to localize *which hop* eats the time or dies. Only if the trace shows the time vanishing into the network itself do you drop to connection inspection. Do not start at the packet layer; you'll drown.
- **"A user was affected but the graphs look fine."** This is a single-request problem, so aggregates are useless — go straight to the correlation ID and the logs+trace for that one request. The dashboard being clean is the *clue*: it's a tail event, not a systemic one.
- **"Data looks wrong / duplicated / lost."** Suspect ordering and delivery, not latency. Pull the two conflicting operations' traces by business key to see if they were concurrent, check clock offset if last-write-wins is in play, and read the logs to see whether idempotency dedup fired. If it's a datastore you don't fully trust, reproduce under a consistency checker with injected partition.
- **"Failover / partition behaved badly."** Don't debug it live from guesswork — reproduce it. Injection is the tool: recreate the partition in a harness and watch whether the minority refused writes and whether the breaker opened. A partition bug you can trigger on demand is fixable; one you wait for is a prayer.

## Setup that pays rent

The staff move is that **the incident is not the time to add logging** — every instrument above is worthless if it isn't already running when the failure hits, because distributed failures are transient and un-rewindable. You cannot go back and capture the trace of the request that already failed. So you pay the setup cost up front, when it's cheap:

- **Propagate a trace/correlation ID from the very edge, through every hop, into every log line.** This is the single highest-leverage investment in the whole domain. Retrofitting it mid-incident is impossible; having it means every future incident starts with a spine instead of a guess. Carry the business key (idempotency key, order ID, tenant) alongside it.
- **Instrument tracing before you need it, and sample in a way that keeps the tails.** A trace pipeline that only exists in staging is a trace pipeline you don't have. Bias sampling to keep errors and slow requests, since the healthy median is exactly the data you'll never need.
- **Put percentile latency, saturation, and the retry/timeout ratios on a dashboard now.** Tail latency and self-inflicted-load signals are your earliest warnings; they're only warnings if someone can see them before the pager fires.
- **Wire timeouts, backoff-with-jitter, retry budgets, and circuit breakers on every dependency from day one, and prove them with injection *before* the outage** (Rung 3, Rung 10). Untested resilience is decoration. A single chaos run that forces each breaker to open is worth more than a design doc claiming it will.
- **Monitor clock offset continuously if any logic orders events by wall-clock time.** Know your silent-data-loss window before it costs you a write, not after.
- **Keep a fault-injection harness that can reproduce partitions, added latency, and duplicate delivery on demand.** The bugs unique to this domain are partition-only and timing-only; a standing ability to manufacture those conditions is the difference between fixing them and hoping.

The through-line: in a distributed system you are always debugging the past from incomplete records. The tools don't make the network reliable — nothing does. They make the network's hostility *observable*, so that when the third outcome happens, you can reconstruct what really occurred instead of arguing about it.

## See also
- [Debugging at staff level](./debug.md) — how to actually run an investigation once these instruments are live
- [Concepts ladder](./concepts.md) — the ten rungs these tools serve
- [Dictionary](./dictionary.md) — precise definitions of every term used here
- [SRE & reliability engineering](../sre-reliability-engineering/_index.md) — the operational discipline these instruments plug into
- [Incident response](../incident-response/_index.md) — running the human side of the outage
