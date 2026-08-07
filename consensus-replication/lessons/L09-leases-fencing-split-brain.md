# L09 — Leases, Fencing Tokens, and Split Brain
> A node can sincerely believe it is the leader long after it has been deposed; the only cure is a monotonic number checked by the resource being protected, not by the node itself.

**Tier:** 9/10 - Leases and Fences | **Lesson handle:** `leases-fencing-split-brain`

## Intuition

You've climbed eight rungs. You know how a single leader orders writes (rung 2), how quorums overlap (rung 5), and how Raft and Paxos elect exactly one leader per term (rungs 6-8). So here's an uncomfortable question: after all that machinery guarantees *at most one leader per term*, what stops an **old** leader — one from a previous term, who hasn't yet noticed it was deposed — from continuing to serve writes?

Inside Raft itself, the answer is stale-term rejection: every RPC carries a term number, and followers refuse messages stamped with an old reign. But most real systems don't keep everything inside the consensus protocol. A common pattern is: use a consensus service (etcd, ZooKeeper) to elect a leader or grant a lock, and then let that leader talk to *some other resource* — a storage bucket, a file server, a database, a payment API — that knows nothing about terms. The consensus service is airtight; the gap is between the lock holder and the thing it's locking.

The intuition to burn in: **"I currently hold the lease" is a belief about time, and processes are terrible at knowing what time it is.** A node can be paused — by a garbage collector, a hypervisor, a page fault storm, a laptop lid — for longer than its lease duration, and when it wakes up it resumes mid-instruction, fully convinced it's still in charge. No amount of the node checking its own clock fixes this, because the check itself can be followed by an arbitrary pause before the protected action lands.

The fix is beautifully dumb: give every lease grant a number that only ever goes up, make the lease holder stamp that number on every request, and make the *downstream resource* reject any request stamped with a number smaller than one it has already seen. That number is a **fencing token**. It converts "trust the node's sense of time" into "trust arithmetic at the resource." You've actually seen this idea twice already wearing different clothes: Raft's terms and Paxos's proposal numbers are fencing tokens internal to the protocol. This rung takes the idea out of the protocol and applies it to everything the protocol protects.

## What's actually happening

### Split brain, precisely

**Split brain** is the condition in which two or more nodes simultaneously act in a role that the system's correctness requires to be exclusive — two nodes both accepting writes as primary, two processes both holding what each believes is an exclusive lock — and their effects reach shared state.

Three parts of that definition earn their place:

1. **Simultaneously act** — not simultaneously *believe*. A deposed leader that believes it's leader but whose writes never land anywhere is harmless. Split brain is only dangerous at the moment stale authority touches shared state. This is why fencing works: it doesn't prevent stale belief (nothing can), it prevents stale belief from having effects.
2. **A role required to be exclusive.** Multi-leader replication (rung 4) has many writers *by design*, with conflict resolution as the declared cost. Split brain is *undeclared* multi-writer: the system was designed around exclusivity, so there is no conflict-resolution story, and concurrent writes silently corrupt.
3. **Effects reach shared state.** The damage mode is usually divergence: two "primaries" each accept different writes, each builds a history the other doesn't have, and there is no principled way to merge them afterward. You saw the failover version of this in rung 2 (a recovered old leader with unshipped async writes); this rung generalizes it.

### Leases: locks that expire

A **lease** is a lock with a time limit. A client asks a lock service "may I be the exclusive writer for resource X?", and the service grants: "yes, for the next T seconds; renew before then or you lose it."

Why the expiry? Because a plain lock plus a crashed holder equals a system stuck forever. If the holder dies without releasing, someone must eventually be able to take over. The expiry is the takeover mechanism: liveness is bought by making the grant temporary.

In practice the lock service is itself a consensus-replicated system (rungs 6-7 are exactly why etcd and ZooKeeper can play this role): the lease grant is a write to a replicated state machine, so all replicas of the lock service agree on who holds the lease and until when. That part is solid. Hold onto that: **the lock service's own bookkeeping is not where the bug lives.**

### Where the bug lives: the holder's sense of time

The lease contract implicitly requires the holder to stop acting when its lease expires. The holder enforces this with... its own clock and timers. And a process's relationship with time is far weaker than everyday programming lets you assume. Kleppmann (DDIA ch. 8) catalogs the ways a process can lose an arbitrary amount of time without noticing:

- **Stop-the-world garbage collection.** GC pauses are usually short, but worst-case pauses in managed runtimes can run to many seconds under memory pressure. The process is frozen mid-instruction and resumes with no idea time passed.
- **Virtualization stalls.** A VM can be suspended, live-migrated to another host, or starved of CPU by a noisy neighbor. From inside, execution just... skips.
- **OS-level pauses**: swapping/thrashing, a laptop lid closing, SIGSTOP from an operator or a debugger, a slow synchronous disk write.
- **Network delay** on the far side: even if the process never pauses, its *request* can sit in a queue or retransmit loop long enough that it arrives after the world has moved on. The request itself is a time traveler.

Now run the canonical disaster, Kleppmann's stale-lease-holder scenario. Client 1 holds a lease on a file and wants to write to a storage service:

1. Client 1 acquires the lease, checks "is my lease still valid?" — yes, comfortably.
2. Client 1 enters a stop-the-world GC pause that lasts *longer than the lease duration*.
3. The lock service, hearing no renewal, expires the lease — correctly, exactly as designed.
4. Client 2 acquires the lease, also correctly, and writes to the file.
5. Client 1's GC ends. It resumes at the instruction after its validity check — the write. The write lands. The file is corrupted by a client that did everything the protocol asked of it.

```mermaid
sequenceDiagram
    participant C1 as Client 1
    participant LS as Lock service
    participant C2 as Client 2
    participant S as Storage
    C1->>LS: acquire lease
    LS-->>C1: granted (expires in T)
    Note over C1: check: lease valid? yes
    Note over C1: STOP-THE-WORLD GC PAUSE (> T)
    LS->>LS: lease expires (no renewal)
    C2->>LS: acquire lease
    LS-->>C2: granted
    C2->>S: write B
    S-->>C2: OK
    Note over C1: GC ends - resumes as if no time passed
    C1->>S: write A (believes lease still held)
    S-->>C1: OK -- corruption
```
**Every participant behaved correctly in isolation; corruption happens because storage has no way to tell a live leaseholder from a ghost.**

The crucial, slightly vertiginous observation: **no check the client performs on itself can close this gap.** Suppose the client re-checks its lease immediately before writing. The pause can strike *between the check and the write*. Suppose it confirms with the lock service over the network right before writing. The confirmation can be true when sent and stale when the write lands, because the write itself can be delayed in the network. Any protocol of the form "client verifies, then client acts" has a window between verify and act, and an adversarial scheduler (which is what GC pauses and network delays amount to) can always stretch that window past the lease expiry. The verification must move to a place that has no window: the same system that applies the write, at the moment it applies it.

### Fencing tokens: monotonic numbers, checked at the resource

A **fencing token** is a number the lock service issues alongside every lease grant, with one property: it strictly increases across grants. Grant 33 to client 1, then grant 34 to client 2; if client 1 reacquires later it gets 35, never 33 again. (A counter in the lock service's replicated state machine gives you this for free; ZooKeeper's zxid and etcd's revision are exactly such counters.)

The protocol changes in two places:

- **The holder stamps.** Every request the leaseholder sends to the protected resource carries its token.
- **The resource checks.** The storage system remembers the highest token it has ever processed, and rejects any request bearing a smaller one. That's the entire check — a comparison and a stored integer.

Replay the disaster with fencing. Client 1 holds token 33. It pauses; client 2 acquires with token 34 and writes; storage records 34. Client 1 wakes and sends its write stamped 33. Storage compares: 33 < 34, **rejected**. Client 1 learns, via the rejection, that its reign ended — which is exactly how a deposed Raft leader learns about a new term: not by consulting a clock, but by being refused by something that has seen a higher number.

```mermaid
sequenceDiagram
    participant C1 as Client 1 (token 33)
    participant C2 as Client 2 (token 34)
    participant S as Storage (remembers max token)
    C2->>S: write B [token 34]
    S->>S: 34 >= max seen (33)? yes -- accept, max := 34
    S-->>C2: OK
    Note over C1: wakes from pause, still believes lease held
    C1->>S: write A [token 33]
    S->>S: 33 >= max seen (34)? NO
    S-->>C1: REJECTED (stale token)
    Note over C1: only now learns its lease is gone
```
**Safety no longer depends on any node's sense of time — only on a comparison performed by the resource at the moment of the write.**

Why does this work when self-checking couldn't? Because the check and the effect are now **atomic at the same place**. There is no window between "verify token" and "apply write" that a pause can widen — the resource does both as one step. The stale holder's belief is still wrong, and stays wrong for as long as it likes; it just can't act on it.

Notice what fencing does *not* require: it doesn't require the resource to know about leases, expiry times, or the lock service's clock. It requires the resource to store one integer per protected object and do one comparison. That minimalism is why the pattern generalizes so widely — and its cost is the pattern's one real constraint, which we'll hit in Pitfalls: **the resource must cooperate.** A downstream system with no ability to check a token (a plain POSIX file write, a third-party API that accepts any authenticated request) cannot be fenced, and no client-side cleverness substitutes.

### The same idea inside the protocols: epochs and generations

Here's the unifying view that makes rungs 6-9 click together. Fencing tokens are not a bolt-on trick; they are the externalized form of a device every leader-based replication protocol already carries internally:

| Protocol / system | The monotonic number | Who checks it |
|---|---|---|
| Raft | term | every server, on every RPC — old-term messages rejected |
| Paxos | proposal number | acceptors — promise to ignore lower-numbered proposals |
| ZooKeeper (ZAB) | epoch (high bits of the zxid) | followers reject proposals from an old epoch's leader |
| Kafka | leader epoch for a partition | replicas reject requests from a stale partition leader |
| Viewstamped Replication | view number | replicas ignore messages from old views |
| Lock service + fencing | fencing token | the downstream resource itself |

**One idea, six costumes: number the reigns, and have the receiver refuse anything stamped with an old reign.**

In every row the pattern is identical: authority is numbered; the number only increases; and the *recipient* of a command, not its sender, enforces recency. Raft's stale-term rejection from rung 6 is fencing where the fenced resource is the follower's log. Paxos's phase-1 promise from rung 8 is fencing where the resource is the acceptor's vote. The lesson of this rung is that when your architecture pushes effects outside the protocol's walls — to a blob store, a database, a queue — the numbering must travel with them, and the last hop must check.

### Other split-brain defenses, briefly

Fencing is the most portable defense, but you'll meet others in the wild, mostly from the high-availability clustering tradition:

- **STONITH — "Shoot The Other Node In The Head."** When a cluster manager promotes a new primary, it first forcibly powers off or resets the old one via an out-of-band channel (a smart power distribution unit, a server's baseboard management controller). Instead of making the old leader's writes rejectable, you make the old leader *stop existing*. Crude and effective, with two caveats: it needs hardware or hypervisor support for out-of-band control, and the shot must reliably land before the new primary starts — a STONITH mechanism that can itself hang just relocates the race.
- **Quorum-gated activity**: refuse to act as primary unless you can currently reach a majority. This is Raft's own posture — a leader partitioned from a majority can't commit anything, so its authority over the replicated state is inert even while its belief persists. But it protects only the replicated state itself, not external side effects: code on a partitioned leader can still fire off an email or an external API call.
- **Witness / tiebreaker nodes**: a lightweight third participant whose only job is to break symmetry between two data nodes so that exactly one side of a partition can claim a majority — quorum thinking specialized for two-node setups.

The honest hierarchy: quorum machinery protects decisions *inside* the consensus boundary; STONITH tries to eliminate the stale actor; fencing makes the stale actor's actions harmless *at each resource*. Defense in depth uses more than one.

## The workflow (copy this)

When you design (or review) any system with an exclusive role — a lock, a leader, a singleton worker, an "only one cron runner" — walk this checklist:

1. **Name the exclusive role and the blast radius.** What exactly must be exclusive, and what shared state does the role-holder touch? List every downstream system its writes reach (DB, object store, queues, third-party APIs, files). Split-brain risk lives per downstream resource, not per lock.
2. **Identify the authority source.** Who grants the role? If it's a consensus-backed service (etcd, ZooKeeper, a Raft group), good. If it's "a heartbeat timeout and vibes" with no quorum, you have the rung-2 failover risks *plus* everything in this lesson.
3. **Assume the holder pauses at the worst moment.** Mentally insert an arbitrary-length freeze between every "check" and every "act" in the holder's code. If correctness survives, you're fenced. If any check-then-act pair breaks, that pair is your vulnerability.
4. **Route a monotonic token with the grant.** Use the lock service's native counter (etcd revision, ZooKeeper zxid) rather than inventing one — it's already consensus-replicated and monotonic.
5. **Push the comparison into each downstream resource.** For each system from step 1, decide how it rejects stale tokens: a conditional write / compare-and-set keyed on the token, a version column checked in the same transaction as the write, an epoch field the server validates. The check must be atomic with the effect, inside the resource.
6. **For unfenceable resources, change the plan.** If a downstream can't check anything (fire-and-forget API, plain file share), either front it with a proxy that can, make the operations idempotent so duplicates and stragglers are harmless, or accept and document the residual split-brain window. Do not paper over it with client-side re-checks.
7. **Treat rejection as the deposition signal.** The holder's code path for "token rejected" should be: stop all work for this role immediately, drop the lease, rejoin as a candidate. Never retry a fenced write.

```mermaid
flowchart TD
    A[Exclusive role exists] --> B{Authority granted by a\nconsensus-backed service?}
    B -- no --> C[Fix that first:\ntimeout-only leadership is\nrung-2 failover risk, squared]
    B -- yes --> D{Can this downstream resource\ncheck a token atomically\nwith the write?}
    D -- yes --> E[Fence it: stamp every request;\nresource rejects tokens below\nthe max it has seen]
    D -- no --> F{Can the operations be made\nidempotent, or fronted by\na proxy that checks?}
    F -- yes --> G[Do that - fencing by other means]
    F -- no --> H[Residual split-brain window:\ndocument it, consider STONITH,\nshorten leases to shrink exposure]
    E --> I[On rejection:\nholder abdicates immediately]
    G --> I
```
**Per downstream resource, the only two safe outcomes are "the resource checks a token" or "stale writes are harmless by construction" — everything else is a documented gap.**

## Produce the artifact

Build a **fencing audit** for one real system you know — a work system, a side project, or (if neither fits) the classic "singleton cron job that must not double-run" setup. One page, four sections:

1. **Role and grant.** State the exclusive role, who grants it, and whether the grantor is consensus-backed. One paragraph.
2. **Blast-radius table.** Every downstream resource the role-holder writes to, one row each, with columns: *resource*, *can it check a token?* (yes / with work / no), *current defense*, *worst-case corruption if a stale holder writes*.
3. **The pause storyboard.** Write out your system's version of the Kleppmann scenario as a numbered timeline (like steps 1-5 above): where exactly would a GC pause or VM stall have to land for a stale holder to corrupt something? If you can't construct one, either your system is fenced or you haven't looked hard enough — say which.
4. **The fix paragraph.** For the single worst row of your table, specify the concrete fencing mechanism: what the token is, where it comes from, and the exact conditional operation the resource performs (e.g., "UPDATE ... WHERE fence_token <= :mine executed in the same transaction as the payload write").

Done well, this artifact is interview gold: it demonstrates you can carry the theory from rungs 6-8 across the boundary into messy production reality, which is precisely what rung 10 will formalize.

## Pitfalls

- **Believing the lock service's correctness is the whole story.** etcd and ZooKeeper can be flawlessly consistent and your system still corrupts data, because the gap is between the *holder* and the *resource*, outside the lock service entirely. Auditing the lock service's guarantees while ignoring the last hop is the most common form of this mistake.
- **Client-side re-checking as a "fix."** Checking the lease right before the write shrinks the window; it cannot close it. Any verify-then-act sequence on the client has a gap a pause can widen indefinitely. If a design's safety argument contains the phrase "the client checks first," it isn't a safety argument.

> **Common misconception:** "We set the lease timeout generously — 30 seconds — so a GC pause can't outlast it." Lease duration is a liveness knob, not a safety mechanism. There is no pause duration that is impossible: multi-minute stalls happen (swap storms, VM migration, an operator's stray SIGSTOP, a debugger left attached). Longer leases just trade slower failover for the same unbounded risk. Safety must not depend on any assumed bound on pause length — that is the entire reason fencing exists.

- **Tokens that aren't actually monotonic.** Deriving the token from a wall-clock timestamp reintroduces clock trust (clocks can step backwards, and two grants can share a millisecond). The token must come from the lock service's replicated, strictly-increasing counter.
- **Checking the token outside the effect's atomic scope.** A resource that validates the token, *then* applies the write in a separate step, has recreated the client's check-then-act gap one hop downstream. The comparison and the mutation must be one atomic operation (same CAS, same transaction).
- **Fencing reads but not all writes — or fencing only some paths.** Every path by which the role-holder mutates shared state must carry and check the token. One unfenced background job or admin script is a hole in the fence, and fences with holes are decoration.
- **Assuming rejection reaches the stale holder promptly.** Fencing guarantees the stale write doesn't land; it doesn't guarantee the stale holder finds out quickly (its rejection response can be delayed too). Design the holder to abdicate on *any* staleness signal, and design everything else to not care whether the ghost knows it's dead.
- **STONITH as a checkbox.** If the "shoot" path shares fate with the failure you're defending against (e.g., the fencing agent runs on the same flaky network), the gun can jam exactly when needed. Verify the out-of-band channel is genuinely out-of-band.

## Terms used

- **Split brain** — two or more nodes simultaneously acting in a role that correctness requires to be exclusive, with effects reaching shared state.
- **Lease** — a lock with an expiry time; the holder must renew it to retain the role, so a crashed holder is eventually superseded.
- **Lock service** — a (typically consensus-replicated) service that grants locks/leases; e.g., etcd or ZooKeeper used for leader election.
- **Stop-the-world pause** — any interval where a process makes no progress and doesn't know it (GC, VM suspension, swapping, SIGSTOP).
- **Fencing token** — a strictly increasing number issued with each lease grant, stamped on the holder's requests, and validated by the downstream resource, which rejects tokens lower than the maximum already seen.
- **Check-then-act gap** — the window between a client verifying a condition and acting on it, during which the condition can silently become false; the structural reason client-side checks can't provide safety.
- **Epoch / generation / term / view number** — protocol-internal fencing tokens: numbered reigns whose recipients reject messages from older reigns (Raft terms, ZAB epochs, Kafka leader epochs, Paxos proposal numbers).
- **STONITH** — "Shoot The Other Node In The Head": forcibly powering off the old primary via an out-of-band channel before promoting a new one.
- **Witness / tiebreaker node** — a minimal third node that lets one side of a two-node partition form a majority.
- **Compare-and-set (CAS)** — an atomic conditional operation ("write only if the current value/version matches X"); the natural primitive for implementing the resource-side token check.

## Going deeper

- **Kleppmann, DDIA ch. 8** ("The Trouble with Distributed Systems") — the definitive treatment of process pauses, unreliable clocks, and the lease/fencing scenario this lesson is built on; ch. 9 connects it back to consensus.
- **Kleppmann, "How to do distributed locking"** (blog post) — the widely-cited critique of the Redlock algorithm; the sharpest short argument for why expiry-based locks without fencing are unsafe, plus the ensuing debate with Redlock's author is a masterclass in safety-vs-liveness reasoning.
- **Gray & Cheriton, "Leases: An Efficient Fault-Tolerant Mechanism for Distributed File Cache Consistency"** (1989) — where the lease concept originates.
- **Burrows, "The Chubby lock service for loosely-coupled distributed systems"** (2006) — Google's lock service paper; note its "sequencer" mechanism, which is a fencing token by another name, and its frank discussion of how clients misuse locks.
- **Ongaro & Ousterhout, Raft paper, section 5.1** — reread the term mechanics from rung 6 through this lesson's lens: terms as internal fencing tokens.
- **ZooKeeper documentation on zxid and recipes for locks** — see how the recipe's correctness discussion quietly assumes downstream fencing.
- Forward hook: rung 10 examines where etcd, ZooKeeper, Postgres, and Kafka each keep their leader, quorum, and fence — this lesson supplies the "fence" third of that reading frame.

## Check yourself

1. Define split brain precisely. Why does a deposed leader that merely *believes* it is still leader not yet constitute split brain?
2. Walk through the stale-lease-holder scenario from memory: five steps, starting with client 1 acquiring the lease and ending with corruption. Where exactly must the pause fall?
3. Why can no client-side check — however frequent, however close to the write — make an expiry-based lock safe on its own? Name the structural gap.
4. Your storage layer validates fencing tokens, but it validates the token in one request and applies the write in a second request. What classic mistake is this, and why does it fail?
5. Name the fencing-token analogue in each of: Raft, single-decree Paxos, ZooKeeper's ZAB, Kafka partition leadership. Who performs the recency check in each?

<details><summary>Answers</summary>

1. Split brain: two or more nodes simultaneously *acting* in a role that correctness requires to be exclusive, with their effects reaching shared state. Mere belief isn't split brain because no shared state has been touched — stale belief is unavoidable and harmless; stale *effects* are the failure. Fencing exploits exactly this distinction: it lets the belief persist while blocking the effects.

2. (1) Client 1 acquires the lease and checks it's valid. (2) Client 1 enters a stop-the-world pause longer than the lease duration — the pause must fall *between the validity check and the protected write*. (3) The lock service correctly expires the unrenewed lease. (4) Client 2 correctly acquires the lease and writes. (5) Client 1 resumes at the write instruction and its stale write lands, corrupting the resource.

3. Any client-side protocol has the form verify-then-act, and there is always a window between the verify and the act. A pause (GC, VM stall) or network delay can stretch that window arbitrarily, so the verified condition can be false by the time the action takes effect. Since no bound on pause/delay length can be assumed, no client-side check closes the window. Safety requires the check to be atomic with the effect, which only the resource itself can provide.

4. It recreates the check-then-act gap one hop downstream: between the validation request and the write request, a higher-token write can be accepted, after which the already-validated stale write still lands. The token comparison and the mutation must happen as one atomic operation inside the resource (same CAS or same transaction).

5. Raft: the term, checked by every server on every RPC (old-term messages rejected). Paxos: the proposal number, checked by acceptors, who promise to ignore lower-numbered proposals. ZAB: the epoch (high bits of the zxid), checked by followers, who reject proposals from an old epoch's leader. Kafka: the partition leader epoch, checked by replicas/brokers, which reject requests from a stale leader. In every case the *receiver* of the command enforces recency — the sender is never trusted about its own authority.

</details>

## TL;DR

- Split brain = two nodes *acting* in a role that must be exclusive, with effects reaching shared state; stale belief alone is harmless.
- A lease is a lock with expiry — expiry buys liveness (crashed holders get superseded) but creates the stale-holder hazard.
- Processes lose arbitrary time without noticing: GC pauses, VM stalls, swapping, SIGSTOP, and network delay on the request itself.
- Kleppmann's scenario: pause lands between "lease valid?" and the write; the lease expires, another client takes over, then the ghost's write lands.
- No client-side check can fix this — every verify-then-act sequence has a stretchable window. Lease duration is a liveness knob, never a safety mechanism.
- Fencing token: strictly increasing number issued with each grant; holder stamps every request; the *resource* rejects any token below the max it has seen.
- The check must be atomic with the effect, inside the downstream resource — and every mutation path must carry it.
- Raft terms, Paxos proposal numbers, ZAB epochs, and Kafka leader epochs are the same idea inside the protocols: number the reigns, receiver rejects old reigns.
- Resources that can't check tokens can't be fenced: front them with a checking proxy, make operations idempotent, or document the residual window (and consider STONITH).
- Rejection is the deposition signal: on a fenced write, abdicate immediately — never retry.
