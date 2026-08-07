# Paxos Made Simple, Qualitatively

> Before proposing your value, ask a majority what they've already promised — and if anyone accepted something, that becomes your value.

**Tier:** 8/10 - Paxos, Qualitatively | **Lesson handle:** `paxos-made-simple`

## Intuition

You already know Raft (rungs 6-7): a leader is elected, the leader dictates the log, a majority acknowledgment means committed. Raft feels like a *system design*. Paxos is the thing underneath — the minimal protocol for getting a set of unreliable machines to agree on **one value, once, forever**, even while messages get delayed, reordered, or lost, and machines crash and come back.

Here is the core intuition, stripped of all machinery. Suppose five people are trying to agree on where to have dinner, but they can only communicate by unreliable mail, and any of them might fall asleep mid-conversation. The naive approach — "whoever shouts first wins" — fails because two people can shout at nearly the same time and different subsets of the group hear different shouts. The group ends up split, with some believing "sushi was chosen" and others believing "pizza was chosen." That is the disaster consensus exists to prevent: two different values both looking chosen.

Paxos's fix is a two-step courtship:

1. **Ask before you propose.** Before pushing your value, contact a majority and ask: "Has anyone already accepted something? And will you promise to ignore proposals older than mine?"
2. **Adopt what you hear.** If anyone in that majority already accepted a value, you *abandon your own value* and propose theirs instead — specifically, the one attached to the highest-numbered proposal among the responses.

That second rule is the entire soul of Paxos. It means that once a value has been accepted by a majority, every later proposer is forced to discover it (majorities overlap — rung 5's argument again) and re-propose *that same value*. The chosen value becomes sticky: later rounds can re-decide it, but they can never decide something else. Proposers change; the value, once chosen, does not.

Everything else in the paper — proposal numbers, promises, the two phases — is scaffolding to make that one rule work under arbitrary message delays and crashes.

One framing to carry through this lesson: **Raft answers "who is in charge?" first, then replicates a log. Paxos answers "what is the value?" directly, and leadership emerges later as an optimization.** Same safety core (majority overlap), opposite decomposition.

## What's actually happening

### The cast: proposers, acceptors, learners

Lamport's *Paxos Made Simple* splits the participants into three roles. In practice one server usually plays all three, but keeping them separate makes the protocol legible:

- **Proposers** want to get a value chosen. Think: a client-facing server that received a write and wants the cluster to agree on it.
- **Acceptors** are the memory of the system. They vote. A value is **chosen** when a majority of acceptors have **accepted** the same proposal. Acceptors must persist their state to stable storage — a rebooted acceptor that forgets its promises breaks everything.
- **Learners** just need to find out what was chosen. They don't vote.

Single-decree Paxos decides exactly **one value**. Not a log, not a sequence — one slot, one value, decided once and immutable forever. Keep that firmly in mind; the "but databases need a log!" objection is answered by Multi-Paxos, below.

### Proposal numbers

Every proposal carries a number *n*. Proposal numbers must be **unique across all proposers** and **totally ordered**. A standard trick: each proposer draws numbers from a disjoint set (e.g., a counter concatenated with its server ID), so no two proposers ever use the same *n*. Higher numbers are "newer" — they take precedence — but note carefully: a higher number wins the right to *drive a round*, not the right to *pick a fresh value*. The adoption rule strips that freedom away.

Proposal numbers play the same logical-clock role that terms play in Raft: they order attempts, and stale attempts get rejected. But where Raft ties a term to a single elected leader, Paxos lets anyone grab a higher number at any time. That freedom is where Paxos's liveness problems come from.

### Phase 1: Prepare / Promise

A proposer that wants value *v* chosen picks a proposal number *n* higher than any it has used, and sends **prepare(n)** to (at least) a majority of acceptors.

An acceptor receiving prepare(n) checks the highest-numbered prepare it has already responded to:

- If *n* is higher than anything it has promised before, it replies with a **promise**: "I will never accept any proposal numbered less than *n*." Crucially, the promise also reports **the highest-numbered proposal the acceptor has already accepted, if any** — both its number and its value.
- If the acceptor has already promised some *n' > n*, it ignores (or NACKs) the prepare.

Two things are happening in one message. The promise is a *lock against the past*: it freezes out lower-numbered proposals so they can't sneak in mid-round. The report is a *confession about the past*: it tells the proposer what may already have been chosen.

### Phase 2: Accept

If the proposer collects promises from a majority, it sends **accept(n, value)** to those acceptors. But which value? This is **the key rule**:

> If any acceptor in the promise responses reported an already-accepted proposal, the proposer MUST use the value of the **highest-numbered** accepted proposal among those responses. Only if *no* acceptor reported anything may the proposer use its own value.

An acceptor receiving accept(n, v) accepts it — records (n, v) to stable storage — **unless** it has meanwhile promised some higher n'. (Promises made after the prepare can still kill the accept; that's legal and safe, just wasted work.)

When a majority of acceptors accept proposal (n, v), the value v is **chosen**. No acceptor necessarily *knows* it's chosen at that instant — chosenness is a global fact about the set of acceptors, discovered later by learners (commonly: acceptors notify a distinguished learner, or the proposer counts accept acknowledgments).

```mermaid
sequenceDiagram
    participant P as Proposer (wants v = "sushi")
    participant A1 as Acceptor 1
    participant A2 as Acceptor 2
    participant A3 as Acceptor 3
    P->>A1: prepare(n=5)
    P->>A2: prepare(n=5)
    P->>A3: prepare(n=5)
    A1-->>P: promise(5), nothing accepted
    A2-->>P: promise(5), accepted (3, "pizza")
    A3-->>P: promise(5), nothing accepted
    Note over P: Highest reported accepted proposal is (3, "pizza")<br/>MUST adopt "pizza", abandon "sushi"
    P->>A1: accept(5, "pizza")
    P->>A2: accept(5, "pizza")
    P->>A3: accept(5, "pizza")
    A1-->>P: accepted
    A2-->>P: accepted
    A3-->>P: accepted
    Note over A1,A3: Majority accepted (5, "pizza") — "pizza" is chosen (again/still)
```

**The proposer wanted sushi but was forced to propose pizza, because one acceptor confessed a prior acceptance — this adoption rule is what makes chosen values permanent.**

### Why chosen values stick: the overlap argument

Suppose value v was chosen: a majority M accepted proposal (n, v). Now some later proposer runs prepare(n') with n' > n. To proceed, it needs promises from a majority M'. Any two majorities intersect, so some acceptor a is in both M and M'.

Walk through what a does. Either a accepted (n, v) before promising n', in which case its promise *reports* (n, v) and the new proposer sees it; or a promised n' first — but then a would have refused the accept(n, …) at the lower number n, contradicting a ∈ M. So if v was truly chosen, every subsequent successful phase 1 hears about a proposal numbered ≥ n carrying value v (an easy induction extends this: any acceptance numbered above n also carries v). The adoption rule then forces the new proposer to carry v forward. Different proposal *numbers* keep getting chosen; the *value* is pinned forever.

Notice the shape of the argument: it's the same **majority-overlap** reasoning as quorum reads (rung 5) and Raft's election restriction (rung 7). The read set (promises) must intersect the write set (acceptances), and the intersection carries the truth forward. Paxos's phase 1 is, in a real sense, a *quorum read of the protocol's own history* performed before every write.

A subtle beauty here: the proposer might adopt a value that was accepted by only ONE acceptor and never actually chosen. That's fine — safety only requires that *if* something was chosen it survives; re-proposing a merely-accepted value is harmless, it just means that proposal attempt finishes the job an earlier proposer started. Paxos proposers are janitors as much as authors: half the protocol's elegance is that "helping an old proposal finish" and "making a new proposal" are the same code path.

### Dueling proposers: safety forever, progress maybe

Paxos never violates safety — but it can fail to *finish*. The classic livelock:

1. Proposer P1 completes phase 1 with n=1.
2. Proposer P2 completes phase 1 with n=2 — acceptors' promises to n=2 now doom P1's accepts.
3. P1's accept(1, …) is rejected. P1 retries with n=3, dooming P2's accepts.
4. P2 retries with n=4… forever.

Two proposers can leapfrog each other indefinitely, each phase-1-ing the other's phase 2 to death. Nothing wrong ever gets chosen; nothing ever gets chosen at all.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Phase1 : proposer picks n, sends prepare(n)
    Phase1 --> Phase2 : promises from majority
    Phase1 --> Idle : NACKed / higher n seen — back off, retry higher
    Phase2 --> Chosen : majority accepts (n, v)
    Phase2 --> Idle : accepts rejected (higher promise arrived) — retry
    Chosen --> [*]
    note right of Phase2
        Adopted value = highest-numbered
        accepted value from promises,
        else proposer's own value
    end note
```

**A proposal round can be knocked back to Idle from either phase by a higher-numbered rival — safety survives every such knockback, but progress requires the dueling to stop.**

The standard fix is to elect a **distinguished proposer** — a leader — and have everyone else stand down, plus randomized backoff so duels self-resolve. And here Lamport is honest in the paper itself: reliable leader election in an asynchronous system is exactly the kind of problem that can't be solved with guaranteed termination…

### FLP, stated carefully

The Fischer–Lynch–Paterson impossibility result (1985) says: **in a fully asynchronous system (no bounds on message delay or processing speed), no deterministic consensus protocol can guarantee termination if even one process may crash.** The intuition: with unbounded delays you can never distinguish "that node crashed" from "its message is slow," and an adversarial scheduler can exploit that ambiguity forever, always keeping the system one delayed message away from deciding.

Read the fine print, because people constantly misquote this:

- It does **not** say consensus is impossible. Paxos and Raft exist and are safe.
- It does **not** say termination is impossible in practice. It says *guaranteed* termination is impossible for a *deterministic* protocol under *fully asynchronous* assumptions.
- The escape hatches are exactly what real systems use: **timeouts** (partial synchrony — assume delays are usually bounded, and progress resumes whenever the network behaves for long enough) and **randomness** (randomized backoff / randomized election timeouts break symmetry with probability 1).

So the division of labor in both Paxos and Raft is identical: **safety is unconditional** — no timing assumption, no clock, no luck is ever needed to prevent two values being chosen. **Liveness is conditional** — you make progress when the network is calm enough for one proposer/leader to complete a round uncontested. Raft's randomized election timeouts and Paxos's distinguished-proposer-plus-backoff are the same FLP escape hatch wearing different clothes.

### Multi-Paxos: amortize phase 1, and squint — it's Raft

Single-decree Paxos costs two round trips (prepare, accept) to decide one value. A database needs a *sequence* of decisions — a log. Naive approach: run an independent Paxos instance per log slot. Correct, but every write pays phase 1, and dueling proposers can stall any slot.

**Multi-Paxos** is the optimization everyone actually deploys: elect a stable distinguished proposer (a leader), have it run phase 1 **once** for its proposal number covering *all future log slots at once* — think of it as one bulk prepare for the infinite suffix of undecided slots — and then decide each subsequent slot with phase 2 alone. One round trip per write, through one node that orders everything.

Now hold Multi-Paxos and Raft side by side:

| | Multi-Paxos | Raft |
|---|---|---|
| Safety core | majority overlap on acceptances | majority overlap on votes + log entries |
| Epoch marker | proposal number | term |
| Steady state | leader runs phase 2 per slot | leader runs AppendEntries per entry |
| "Phase 1" | bulk prepare when leadership changes | election (RequestVote) when leadership changes |
| Old-value recovery | new leader adopts highest-numbered accepted values per slot | election restriction: only up-to-date logs can win |
| Log shape | slots can be decided out of order; holes possible, filled on recovery | log is strictly contiguous; no holes ever |
| Spec status | family of ideas; each system fills gaps differently | one prescriptive, complete recipe |

**Same engine, different assembly: Paxos derives the minimal per-value protocol and bolts a leader on top for efficiency; Raft starts from the leader and never lets the log get holes.**

The honest comparison, then. They are **equivalent in safety power** and nearly equivalent in steady-state message cost. The real differences:

- **Decomposition.** Paxos is bottom-up: one bulletproof primitive (single-decree), composed into a log, with leadership as an optimization layer. Raft is top-down: strong leader first, and the log is *defined* as whatever the leader says, which eliminates whole categories of states (holes, out-of-order decisions) from ever existing.
- **Where recovery complexity lives.** In Multi-Paxos, a new leader may find a swiss-cheese log — some slots decided, some merely accepted somewhere, some empty — and must run adoption per slot to repair it. In Raft, the election restriction (rung 7) ensures the winner's log already contains everything committed, so recovery is "overwrite followers to match me."
- **Specification completeness.** *Paxos Made Simple* proves the core in a few pages but leaves leader election, log management, and reconfiguration as exercises — so real Paxos systems each fill the gaps differently. Ongaro & Ousterhout's stated motivation for Raft was understandability, and its paper reads like an implementation manual. This is why new systems overwhelmingly pick Raft, while Paxos lineage persists in older/hyperscale systems (Google's Chubby lock service is the famous published example of a Multi-Paxos production system, described in the "Paxos Made Live" experience paper).

Don't absorb the folklore that "Paxos is broken and Raft fixed it." Paxos is the *proof*; Raft is the *engineering write-up*. Understanding single-decree Paxos is what lets you verify Raft's claims instead of taking them on faith — the figure-8 commit rule from rung 7, for instance, is exactly Paxos's "a merely-accepted old value might resurface" phenomenon in Raft clothing.

## The workflow (copy this)

Use this drill whenever you need to reason about a Paxos round — an interview whiteboard, a paper, or a postmortem of a Paxos-family system. The discipline is to track **acceptor state**, because acceptors are the only memory that matters.

1. **Draw the acceptor table.** One row per acceptor, three columns: `promised_n` (highest prepare responded to), `accepted_n`, `accepted_v`. Initialize all to none. This table IS the system state; proposers are stateless drivers.
2. **For each prepare(n):** for every acceptor that receives it, compare n to `promised_n`. If higher: set `promised_n = n` and record what that acceptor reports back — its current (`accepted_n`, `accepted_v`) or "nothing." If lower or equal: the acceptor ignores it. Mark lost messages explicitly; Paxos only ever needs a majority to respond.
3. **Compute the proposer's forced value.** Among the majority of promises collected, find the highest `accepted_n` reported. If any exists, the proposer's value is *forced* to that `accepted_v`. Write it down before moving on — this is the step people fumble.
4. **For each accept(n, v):** for every receiving acceptor, if n ≥ `promised_n`, set `accepted_n = n`, `accepted_v = v`. Otherwise the accept is rejected.
5. **Check chosenness.** Scan the table: is there any (n, v) accepted by a majority? If yes, v is chosen — and from now on, every correctly-executed future round must re-derive v at step 3. If you ever produce a trace where step 3 yields a different value after chosenness, you made a bookkeeping error; find it.
6. **Stress the trace.** Re-run with an adversarial schedule: delay one accept until after a later prepare; crash the proposer between phases; deliver messages to different majority subsets. Safety must hold in every interleaving — that's the point of the exercise.

## Produce the artifact

Hand-trace this scenario on paper (or in a text file) using the workflow above. Five acceptors A1–A5; majority = 3.

**Scenario: the interrupted round.**

1. Proposer P1 (value "X") sends prepare(1) to A1, A2, A3. All promise. None report anything. P1 computes: free to use "X".
2. P1 sends accept(1, "X") — but only A1's copy arrives. A1 records accepted (1, "X"). Then P1 crashes.
3. Proposer P2 (value "Y") sends prepare(2) to A2, A3, A4. All promise; none report anything (A1 wasn't asked!). P2 is free to use "Y".
4. P2 sends accept(2, "Y") to A2, A3, A4. All accept. **"Y" is chosen** (3 of 5).
5. P1 recovers, retries: prepare(3) to A1, A3, A5. A1 reports (1, "X"); A3 reports (2, "Y"); A5 reports nothing.
6. Your task: what MUST P1 propose in accept(3, …)? Complete the round and confirm the final state.

Deliverables for your trace:

- The acceptor table after every numbered step.
- The answer to step 6 with a one-sentence justification citing the adoption rule ("highest-numbered accepted value among promises" — note 2 > 1, so "Y" outranks "X" even though "X" was accepted first in wall-clock order... which is exactly why the rule uses proposal numbers, not time).
- A two-sentence explanation of why step 3 was *safe* even though P2 never learned about A1's accepted "X": was "X" ever chosen? Could it have been, given the messages that were actually delivered?
- Bonus: modify step 2 so that P1's accept(1, "X") reaches A1, A2, A3 before crashing. Now re-run steps 3-6 and show that "X" survives — including the detail that P2's prepare(2) at A2/A3 now reports (1, "X") and forces P2's hand.

If your bonus trace ends with "Y" chosen anywhere, you've broken safety and mis-applied a rule — audit step 3 of the workflow.

## Pitfalls

- **Thinking the highest proposal number wins the value.** The highest number wins *control of the round*, and the round's value is then forced by the adoption rule. New proposers are frequently just couriers for old values. If your mental model has "n=9 overwrites what n=5 did," invert it: n=9 *finds out* what n≤8 did and carries it forward.
- **Confusing "accepted" with "chosen."** An acceptor accepting (n, v) is one vote. Chosen = majority accepted the same proposal. A single acceptance can be superseded (the artifact's step 5 shows "X" accepted-then-abandoned... wait — check your trace: it's not abandoned by deletion, it's *outranked* by a higher-numbered acceptance elsewhere and simply loses the adoption comparison). Nothing is ever erased in Paxos; old acceptances just stop being the highest.
- **Forgetting that promises must survive crashes.** `promised_n` and (`accepted_n`, `accepted_v`) must be on disk before the acceptor responds. An acceptor that reboots amnesiac can promise n=2 after having accepted under a regime it swore to uphold, and two values can end up chosen. Same reason Raft persists currentTerm and votedFor.
- **Believing FLP means "consensus is impossible" or that Paxos "solves" FLP.** Paxos is safe always, live only under partial synchrony — it lives *within* FLP's boundaries, it doesn't cross them. Any vendor claiming guaranteed-termination deterministic async consensus is selling you a violation of a theorem.
- **Treating Paxos vs Raft as a religious war.** They share the majority-overlap safety core. Choose Raft for new implementations (complete spec, ecosystem); understand Paxos to reason about correctness and about systems (Chubby/Spanner lineage, some ZooKeeper-adjacent literature) described in Paxos vocabulary.
- **Assuming a proposer needs responses from the same acceptors in both phases.** It needs *a* majority of promises and *a* majority of acceptances — the sets may differ. The overlap argument does the work, not set identity.

> **Common misconception:** "Phase 1 is leader election." It is not — phase 1 is a *per-proposal* information-gathering round: freeze out lower numbers, learn what may already be accepted. Nothing about completing phase 1 makes you a leader; another proposer can immediately run a higher-numbered phase 1 and void yours. Leadership in Multi-Paxos is an *optimization layered on top* (a distinguished proposer who bulk-runs phase 1 once), not a property of the core protocol. If you carry the Raft idea "first win an election, then you're in charge for the term" into single-decree Paxos, the dueling-proposers livelock will look like a bug to you instead of the expected cost of leaderlessness.

## Terms used

- **Proposer** — role that drives rounds, trying to get a value chosen.
- **Acceptor** — voting role; persists promises and acceptances; majorities of acceptors define truth.
- **Learner** — role that discovers the chosen value without voting.
- **Proposal number (n)** — globally unique, totally ordered round identifier; higher preempts lower. Raft analog: term.
- **Prepare / Promise (phase 1)** — proposer asks a majority to bar lower-numbered proposals; acceptors respond with a promise plus their highest accepted proposal, if any.
- **Accept (phase 2)** — proposer asks acceptors to record (n, v); succeeds at an acceptor unless a higher promise intervened.
- **Adoption rule** — the proposer must propose the value of the highest-numbered accepted proposal reported in phase 1; own value only if none reported.
- **Chosen** — a majority of acceptors accepted the same proposal; permanent from that instant.
- **Single-decree Paxos** — the protocol deciding exactly one value.
- **Multi-Paxos** — stable leader + per-slot phase 2 over a log of Paxos instances; phase 1 amortized across slots.
- **Distinguished proposer** — the elected sole proposer that makes Multi-Paxos efficient and duel-free.
- **Dueling proposers** — livelock where alternating higher-numbered prepares void each other's accepts forever.
- **FLP impossibility** — no deterministic protocol guarantees consensus termination in a fully asynchronous system with one possible crash; safety unaffected.
- **Partial synchrony** — assumption that the network eventually behaves for long enough; the practical escape from FLP via timeouts.

## Going deeper

- Leslie Lamport, **"Paxos Made Simple"** (2001) — the primary text for this rung; short, prose-only, and worth reading now that you have the map. Watch how every rule is derived backwards from the safety requirement.
- Ongaro & Ousterhout, **"In Search of an Understandable Consensus Algorithm"** (Raft, 2014) — re-read section comparing to Paxos with this lesson's table in hand.
- Chandra, Griesemer & Redstone, **"Paxos Made Live"** (2007) — Google's account of turning the algorithm into Chubby; the canonical "the paper leaves the hard parts out" testimony.
- Fischer, Lynch & Paterson, **"Impossibility of Distributed Consensus with One Faulty Process"** (1985) — the FLP paper; the proof technique (bivalent configurations) is worth one careful pass.
- Kleppmann, **DDIA ch. 9** — situates Paxos among consensus/total-order-broadcast siblings (Raft, ZAB, Viewstamped Replication).
- Lamport's original **"The Part-Time Parliament"** (1998) — the allegorical version; historically interesting, famously the reason "Paxos Made Simple" had to exist.
- Rung 9 next: consensus gives you leases and epochs; fencing tokens are how the outside world enforces them.

## Check yourself

1. An acceptor receives prepare(7). It previously promised n=5 and accepted (5, "B"). What exactly does it reply, and what two commitments does that reply encode?
2. Why can a value, once chosen, never be un-chosen — even by a proposer with a much higher proposal number? Sketch the overlap argument.
3. A proposer completes phase 1 with promises from acceptors {A1, A2, A3}: A1 reports accepted (4, "P"), A2 reports accepted (6, "Q"), A3 reports nothing. The proposer's own value is "R". What must it send in phase 2, and why?
4. What precisely does FLP forbid, and name the two escape hatches real systems use.
5. In what sense is Multi-Paxos "Raft with the pieces glued in a different order"? Name one structural difference between their logs.

<details><summary>Answers</summary>

1. It replies promise(7) reporting accepted proposal (5, "B"). Commitments: (a) it will never accept any proposal numbered below 7 from now on; (b) it has disclosed its highest acceptance so the proposer can apply the adoption rule.
2. If v was chosen, a majority M accepted it. Any later phase 1 needs promises from a majority M', and M ∩ M' is non-empty, so at least one promise reports a proposal (numbered ≥ the choosing proposal, by induction) carrying v. The adoption rule forces the new proposer to propose v again. Higher numbers can only re-decide v, never replace it.
3. accept(n, "Q") — the adoption rule requires the value of the *highest-numbered* reported acceptance; 6 > 4, so "Q" beats "P", and the proposer's own "R" is only usable when no acceptance is reported at all.
4. FLP: in a fully asynchronous system with even one potentially-crashing process, no *deterministic* protocol can *guarantee termination* of consensus. It does not forbid safety, nor termination in practice. Escapes: timeouts/partial synchrony, and randomization.
5. Both rest on majority overlap with an epoch number (proposal number ≈ term); Multi-Paxos elects a distinguished proposer and amortizes phase 1 exactly as Raft elects a leader and then streams AppendEntries. Structural difference: Multi-Paxos log slots can be decided out of order (holes possible, repaired by a new leader per slot); Raft's log is contiguous by construction and the election restriction makes the new leader's log already complete.

</details>

## TL;DR

- Single-decree Paxos gets a majority of **acceptors** to permanently agree on **one value**; proposers drive, learners observe.
- **Phase 1** (prepare/promise): grab a proposal number n, ask a majority to bar lower numbers and confess prior acceptances.
- **Phase 2** (accept): propose a value — but the **adoption rule** forces you to use the highest-numbered accepted value reported, if any. Your own value only on a clean slate.
- Chosen = majority accepted the same proposal. Majority overlap + adoption rule ⇒ chosen values are permanent; later rounds can only re-decide them.
- Acceptor state (`promised_n`, `accepted_n`, `accepted_v`) must survive crashes — it's the system's only memory.
- Dueling proposers can livelock forever: safety is unconditional, liveness needs a distinguished proposer + backoff.
- **FLP**: deterministic async consensus can't guarantee termination with one possible crash — hence timeouts and randomness in every real system.
- **Multi-Paxos** = stable leader + one bulk phase 1 + per-slot phase 2 ≈ Raft with a different decomposition (value-first vs leader-first; holey log vs contiguous log).
- Paxos is the proof; Raft is the engineering manual. Learn Paxos to verify, pick Raft to build.
