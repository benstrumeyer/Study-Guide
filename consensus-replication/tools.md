# Consensus & Replication: Tools

> The instruments a staff engineer keeps within reach when the question is "who is the leader, what has committed, and how far behind is everyone else" — and the ones you wish you had wired up *before* the pager went off.

You cannot debug what you cannot see, and replication is the layer where "seeing" is genuinely hard: the truth is smeared across N machines that each hold a slightly different opinion about reality, and the interesting failures live in the *disagreements between those opinions*, not inside any single node. A single-machine profiler shows you one process's soul. Here, no single vantage point tells the truth — the fault is almost always relational ("leader thinks it's leader; a majority disagrees"), so your tools are the ones that let you *stand outside the cluster and compare its members*. This page is that instrument panel. Every rung of [the ladder](./concepts.md) shows up here as something you can measure.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **The consensus service's own status probe** (etcd endpoint status, ZooKeeper `mntr`/`stat` four-letter words) | Who does *this node* think the leader is, what term/epoch is it in, how big is its log, is it healthy? | First move on any "is the cluster split / who's in charge" question |
| **Replication-lag metrics** (Postgres `pg_stat_replication`, Kafka consumer/replica lag, generic replica-behind gauges) | How far behind is each follower, in bytes or entries or seconds? | Stale-read complaints, "my write disappeared," failover safety checks |
| **Leader-change / election counters** (leader-changes-seen counters, ISR shrink/expand rate, term/epoch over time) | Is leadership *stable*, or is the cluster flapping? | Latency spikes, intermittent unavailability, "it works then it doesn't" |
| **A time-series stack** (Prometheus + Grafana or equivalent) fed by the above | How did all of these move *together* over the last hour? | Every incident — the correlation across nodes is the whole game |
| **Structured logs with term/epoch + node id + request id** | What did this specific node believe at this specific instant, and can I line it up against its peers? | Reconstructing the timeline of a split brain or lost write |
| **Distributed tracing** (OpenTelemetry spans across the write path) | Which replica served this read; did this write hit the leader; where did the latency go? | Read-your-writes violations, tail-latency hunts |
| **A linearizability / consistency checker** (Jepsen with Knossos/Elle) | Does this system *actually* provide the guarantee it claims, under partitions? | Pre-adoption vetting, validating a config, reproducing a correctness bug |
| **A fault injector** (network partitions via `tc`/`iptables`, process pause/kill, clock skew) | What does the cluster do when I break the network / freeze a node / move a clock? | Testing failover, reproducing prod-only heisenbugs, building confidence |
| **The clock/NTP view** (chrony/ntp offset per node) | How far apart are these machines' clocks, and is one drifting? | Anything lease- or timeout-related; suspected split brain |

## Core tools, deeply

### The consensus service's own status probe

**What it is.** Every real consensus system ships a way to ask a single node "what do you currently believe?" — etcd's endpoint status and endpoint health subcommands, ZooKeeper's four-letter-word admin commands (`ruok`, `stat`, `mntr`, `srvr`), Kafka's topic-describe against the controller. Each returns that node's local view: its role, its term or epoch, its log/commit position, whether it can see a leader.

**How a staff engineer actually uses it.** The tutorial move is to run it against one endpoint and read the answer. The staff move is to run it against **every member at once and diff the answers**, because the single most valuable fact in a replication incident is *whether the members agree*. Point the probe at all N nodes in a tight loop and lay the results side by side: if four nodes name node-3 as leader in term 12 and one node still names node-1 as leader in term 11, you have found your split brain and your stale node in one glance — you didn't diagnose a node, you diagnosed a *disagreement*. The commit/log index across members is your second column: it tells you who is caught up and who is a time traveler from the recent past (rung 3). This "fan out, then diff" habit is the through-line of every tool on this page.

**One power move.** Watch the term/epoch number *over time*, not just its current value. A term that climbs steadily — 11, 14, 19, 27 over ten minutes — is a cluster that keeps electing and re-electing because something (slow disk, network flakiness, an overloaded leader missing heartbeats) keeps knocking the leader down. The *rate of term increase is a health metric in disguise*, and it points at the cause long before the symptom (intermittent write unavailability) is legible.

**Blind spot.** It reports *belief*, not *truth*. A node cheerfully tells you "I am the leader, term 11" while the rest of the world has moved to term 12 without it — that's the exact stale-leader belief rung 9 warns about, and the probe cannot detect it from inside the node, because the node's whole problem is that it doesn't know. Only the *cross-node diff* exposes the lie. Never trust one node's self-report as ground truth about the cluster.

### Replication-lag metrics

**What it is.** A per-follower measure of how far behind the leader it is. Postgres exposes this precisely in the `pg_stat_replication` view (sent vs write vs flush vs replay positions per standby, and the `write_lag`/`flush_lag`/`replay_lag` time intervals), Kafka exposes replica lag and consumer lag against the high-water mark, and most systems expose a "replica N entries/bytes/seconds behind" gauge.

**How a staff engineer actually uses it.** You learn the *shape* of healthy lag for your system in calm weather so the abnormal shape is obvious under stress. Lag is never zero on async replicas and that's fine; what matters is the second derivative. Steady small lag is health. Lag that grows monotonically means a follower is receiving slower than the leader is producing — it will never catch up on its own, and if you fail over to it you *lose every un-replayed write* (the rung 2 failover trap). Lag measured in *seconds* is what your users feel (the stale read); lag measured in *bytes/entries* is what your durability depends on (how much you'd lose on failover). A staff engineer watches both and knows they answer different questions.

**One power move.** Distinguish the transport stages. Postgres hands you sent → written → flushed → replayed as separate positions per standby; the *gap between flushed and replayed* is a smoking gun that the standby received the data fine but is stuck applying it — usually a long-running read query on the standby blocking WAL replay, or replay itself being CPU/IO-bound. That single distinction turns "the replica is behind" (useless) into "the replica has the data but can't apply it because query X holds a conflicting lock" (actionable).

**Blind spot.** Lag tells you *distance*, never *direction of causation*. A replica pinned at high lag could be a slow replica, a saturated network link, a leader flooding writes faster than physics allows, or a replica busy serving reads. And lag is silent about split brain entirely — two leaders can each show perfectly healthy zero-lag to *their own* followers while diverging from each other. Lag is a within-one-leader's-world metric.

### Leader-change and election counters

**What it is.** A monotonic counter of how many times leadership has changed (etcd surfaces a leader-changes-seen counter; Kafka surfaces ISR shrink/expand rates and leader-election counts; ZooKeeper epoch increments serve the same role), ideally graphed over time.

**How a staff engineer actually uses it.** This is your flapping detector, and flapping is the most under-diagnosed replication pathology in production. Systems don't only fail by stopping — they fail by *thrashing*: electing a leader, losing it to a missed heartbeat, electing another, and paying the full unavailability cost of an election (during which no writes commit) on every cycle. A flat leader-change line is a boring, healthy cluster. A staircase is a cluster whose real problem is upstream — disk fsync latency spiking past the heartbeat timeout, a network with periodic loss, or a leader so overloaded it can't heartbeat on time. The counter doesn't name the cause but it *reframes the incident* from "occasional write failures" to "chronic election storm," which is a completely different (and correct) investigation.

**One power move.** Overlay leader-changes against fsync/commit-latency (etcd exposes WAL fsync duration; Postgres and Kafka expose disk-commit timing). Election storms driven by slow disk are astonishingly common — the heartbeat is a disk write, the disk stalls past the election timeout, followers assume the leader died, and you get a spurious election that a faster disk would have entirely prevented. The overlay makes that mechanism visible in one chart and saves you from "fixing" the network when the villain was the disk.

**Blind spot.** The counter tells you *that* leadership churned, never *why* — and a low count can still hide a very bad single event (one 90-second election during a partition dwarfs the impact of ten clean 200ms ones). Pair it with duration, not just frequency.

### The time-series stack (Prometheus + Grafana or equivalent)

**What it is.** The substrate that ingests every metric above from every node and lets you overlay them on one timeline. Not glamorous; utterly load-bearing.

**How a staff engineer actually uses it.** The single skill that separates a fast replication debugger from a slow one is *reading N nodes on one shared time axis*. The bug is a relationship between machines, so the tool has to render the relationship: leader term on top, per-follower lag beneath, election counter beneath that, disk-fsync latency at the bottom, all sharing an x-axis. When the disk latency spike, the election, and the lag cliff line up at the same instant, the causal story writes itself. Any single node's dashboard would have shown you a symptom; only the overlay shows you the *sequence*.

**One power move.** Build the overlay dashboard *before* the incident (see "Setup that pays rent") and, when paged, always widen the time window first — zoom *out* to yesterday before you zoom in. Replication problems have a "before" that is the actual cause (the config change, the traffic ramp, the disk that started degrading) and a "now" that is only the symptom. The instinct to zoom into the current spike hides the ramp that caused it.

**Blind spot.** Metrics are sampled and aggregated; a 15-second scrape interval cannot see a 3-second GC pause that expired a lease, and a p99 gauge hides the one request that violated linearizability. Metrics find *chronic* and *statistical* problems. For the *single decisive event* you need logs and traces, not gauges.

### The linearizability / consistency checker (Jepsen)

**What it is.** A harness — Jepsen is the canonical one, with Knossos and Elle as its consistency-checking cores — that hammers a distributed system with concurrent operations *while injecting partitions*, records a history of what was requested and what was returned, and then searches that history for an ordering that would satisfy the claimed guarantee. If no such ordering exists, the system violated its promise, and you get a concrete counterexample.

**How a staff engineer actually uses it.** You reach for it in two moments: *vetting* a system (or a specific configuration of one) before you bet production data on its consistency claims, and *reproducing* a suspected correctness bug in a controlled harness where you can iterate. The staff insight is that consistency bugs are almost never reproducible by staring at code or by normal load testing — they require the adversarial concurrency-plus-partition that Jepsen manufactures on purpose. A vendor's "we're linearizable" is a claim; a green Jepsen run against *your* config and version is closer to evidence.

**One power move.** Test the *configuration you actually run*, not the vendor's demo. Most real-world consistency losses aren't the algorithm being wrong — they're an operator choosing an availability-favoring knob (an async commit mode, unclean leader election enabled, a quorum that doesn't actually satisfy W + R > N) that trades away the guarantee. Point the checker at your exact settings and it will tell you what your settings *actually* promise, which is frequently weaker than what you assumed.

**Blind spot.** It is an existence/counterexample tool, not a proof: a clean run means "no violation found under the schedules I explored," never "guaranteed correct." Absence of a red result is weak evidence, especially for rare timing windows. And it's a pre-production/lab instrument — you don't run Jepsen against live prod.

### The fault injector

**What it is.** The means to *cause* the conditions replication protocols exist to survive: partition the network (`tc netem` to add loss/delay, `iptables`/firewall rules to sever links, including the crucial *asymmetric* partition where A reaches B but B can't reach A), freeze a process (SIGSTOP to simulate a GC or hypervisor pause), kill a node hard, or skew a clock.

**How a staff engineer actually uses it.** Failover code is the least-tested code in most systems because it only runs during disasters — so a staff engineer *manufactures the disaster* on a schedule, in a controlled environment, and watches whether the failover is clean. The high-value scenarios are the nasty ones the naive tests skip: the *asymmetric* partition (which breaks naive leader-election that assumes reachability is symmetric), the *process pause* right at lease expiry (the rung 9 fencing test — does the downstream resource actually reject the stale token?), and the partition that *heals* while an old leader is still serving (does it step down on seeing the higher term?).

**One power move.** Deliberately create the two-leaders-at-once condition and then verify the *downstream resource*, not the consensus service, rejects the stale writer. Teams test that etcd/ZooKeeper picks one leader (it does; that part is solid) and forget to test that the storage bucket or database actually validates fencing tokens. The bug rung 9 warns about lives in that gap, and only injecting a real split brain while watching the protected resource proves your fence is load-bearing rather than decorative.

**Blind spot.** You can only inject faults you *imagined*. Injection builds confidence against your catalog of known failure modes; it is structurally blind to the novel one. It's a confidence-builder and a regression net, not a discovery tool for unknown-unknowns.

### The clock / NTP view

**What it is.** Per-node clock offset and drift, from chrony or ntp, exported as a metric.

**How a staff engineer actually uses it.** The instant a lease, timeout, or split-brain symptom appears, you check whether the machines even agree on what time it is — because a huge fraction of "impossible" replication bugs are one node's clock quietly drifting, making its lease-expiry math wrong or its timeout fire early/late. You don't use wall-clock agreement to *build* correctness (rung 9's entire lesson is that you can't), but a large offset is a fast, cheap *explanation* for otherwise baffling behavior.

**One power move.** Alert on clock offset crossing a fraction of your smallest safety-critical interval (lease duration, election timeout) *before* it causes an incident — a node drifting toward half its lease duration is a fencing incident that hasn't happened yet.

**Blind spot.** Good clocks do not make a system correct — this is the deepest trap on the page. A perfectly synchronized cluster still split-brains under a GC pause, because the pause freezes the *process*, not the clock, and it resumes convinced no time passed. Clocks explain a class of bugs; they never license you to trust time for correctness. That's what fencing tokens are for.

## Choosing under pressure

**"Users say a write they just made disappeared / a read is stale."** Consensus-status probe first, fanned across all nodes — confirm there's one agreed leader and find which node is behind. Then lag metrics to quantify how far, and tracing to learn *which replica served the bad read*. Ninety percent of these are a read routed to a lagging async replica (rung 3), not data loss — the probe-then-lag sequence tells you which in under two minutes.

**"The cluster is intermittently unavailable / latency spikes come and go."** Leader-change counter first — check for an election storm. If leadership is flapping, overlay disk-fsync latency and heartbeat timing; the villain is usually slow disk or a flaky link starving heartbeats, not the consensus algorithm. If leadership is *stable*, it's a different problem (saturation, GC) and you pivot to node-level profiling.

**"I think we have two leaders / data is diverging."** Fan the status probe across *every* node and diff term/epoch and role — split brain is visible the instant two nodes claim leadership in different terms. Then check the clock view (drift is a common trigger) and pull structured logs stamped with term + node id to reconstruct *when* the second leader emerged and what it touched. Do not try to merge divergent data before you've fenced the stale writer.

**"We're about to adopt system X / change a consistency-critical config."** Reach for the linearizability checker against your exact version and config, plus fault injection for the failover paths. This is the one situation where the right move is a *lab* tool, not a production probe — you're buying evidence before you bet data on a claim.

## Setup that pays rent

The staff move is refusing to add instrumentation *during* the incident — mid-outage is the worst possible time to discover you have no per-node lag metric and no way to diff who thinks it's leader. Wire these up while it's boring:

- **Export the consensus internals to your metrics stack, per node.** Term/epoch, leader identity, commit/log index, and leader-change count from *every* member — not just an aggregate. The whole diagnostic method is cross-node diffing, and you can't diff what you only collected in aggregate.
- **Per-follower lag, in both bytes/entries and seconds.** The two units answer the two different questions (durability-at-failover vs staleness-users-feel). Collect both or you'll be guessing about one during an incident.
- **Disk fsync/commit latency on consensus nodes.** This is the hidden cause behind most election storms, and it's invisible unless you're already recording it. Graph it on the same board as leader-changes so the correlation is one glance away.
- **Structured logs stamped with node id, term/epoch, and a request id that survives across nodes.** The ability to line up what five machines believed at the same instant is what makes a split-brain timeline reconstructable instead of a séance. Without the shared request id and the term stamp, the logs are five separate stories you cannot join.
- **Clock offset per node, alerted well below your smallest safety interval.** Cheap to collect, and it turns a class of "impossible" bugs into a five-second check.
- **The overlay dashboard, pre-built.** Leader term, per-follower lag, election count, disk fsync, request rate — one board, shared x-axis, saved and linked from your runbook. Building it calmly today is worth an hour; building it at 3am costs you the incident.
- **A failover you've actually rehearsed.** Injected, in staging, on a schedule — including the asymmetric partition and the process-pause-at-lease-expiry cases. Failover code you've never triggered is a hypothesis, not a safety net.

## See also

- [Concepts](./concepts.md) — the ten-rung ladder these tools instrument, from replication lag (rung 3) to fencing tokens (rung 9).
- [Debugging at Staff Level](./debug.md) — the playbook that puts these instruments to work when the cluster misbehaves.
- [Fencing lesson](./lessons/L09-leases-fencing-split-brain.md) — why the fault injector must validate the *downstream* resource, not the lock service.
- [Real systems mapping](./lessons/L10-real-systems-mapping.md) — where etcd's, ZooKeeper's, Postgres's, and Kafka's own probes and metrics come from.
- [Distributed systems](../distributed-systems/_index.md) — the broader failure-model context these tools operate inside.
- [Observability with OpenTelemetry](../opentelemetry/_index.md) — the tracing and metrics substrate the overlay dashboard is built on.
- [Time, clocks, and timezones](../time-clocks-timezones/_index.md) — why the clock view helps and why it can never be trusted for correctness.
