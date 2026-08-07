# Happens-Before, Lamport and Vector Clocks
> When physical clocks can't be trusted, order events by what could have caused what — count messages, not seconds.

**Tier:** 8/10 - Logical Time: Happens-Before, Lamport and Vector Clocks | **Lesson handle:** `happens-before-lamport-vector-clocks`

## Intuition

Rungs 6 and 7 ended on a grim note: every machine's wall clock is a little wrong, NTP can only make it *less* wrong, and comparing timestamps across machines is a loaded gun. So how does a distributed system decide which of two events came first?

Lamport's 1978 answer — one of the most-cited moves in computer science — is to change the question. Stop asking *"when did it happen?"* and start asking *"what could have caused what?"*

Think about how you order events in ordinary life without a stopwatch. You know your friend read your text *after* you sent it — not because you compared clocks, but because the text couldn't have been read before it existed. Causality gives you ordering for free, no clock required. If I hand you a note and you act on it, my writing came before your acting, period, even if my watch says 3:00 and yours says 2:45.

Now the uncomfortable part. Causality only orders events that are *connected* — by being on the same timeline (same process) or by a message passing between them. Two events on different machines with no chain of messages between them have **no order at all**. Not "we don't know the order" — there genuinely isn't one that matters. They're *concurrent*, and pretending otherwise is where data-loss bugs come from.

So logical time gives you two instruments:

- **Lamport clocks** — a single counter per node that produces a number consistent with causality. Cheap, compact, and one-directional: it can prove "a can't have caused b," but it can't detect concurrency.
- **Vector clocks** — a counter *per node*, carried around as a vector. Heavier, but they can tell you the one thing Lamport clocks can't: "these two events are concurrent, and if you overwrite one with the other you are destroying data."

The villain of this lesson is **wall-clock last-write-wins (LWW)**: "keep the write with the biggest timestamp." It sounds reasonable. It is a silent data shredder, and by the end of this lesson you'll be able to explain exactly why, and what real systems (Dynamo-style stores, CRDTs) do instead.

## What's actually happening

### The happens-before relation

Lamport defines a relation written `a → b`, read "a happens before b." It is deliberately narrow. `a → b` holds if and only if one of three things is true:

1. **Same process:** a and b happen on the same node, and a comes earlier in that node's own execution order. A single process knows its own sequence — that much is free.
2. **Message send/receive:** a is the sending of a message and b is the receipt of that same message. Information physically traveled from a to b.
3. **Transitivity:** there is some chain — `a → c` and `c → b` implies `a → b`.

That's it. Notice what's *not* in the definition: wall-clock time appears nowhere. Happens-before is built entirely from process order and message flow. It captures **potential causality** — if `a → b`, then information *could* have flowed from a to b, so a could have influenced b. If `a ↛ b` and `b ↛ a`, no information could have flowed either way, and we say a and b are **concurrent**, written `a ∥ b`.

Two things to internalize about concurrency:

- **Concurrent does not mean simultaneous.** Two events can be hours apart on the wall clock and still be concurrent in this sense, if no message chain connects them. A user in Tokyo editing a doc at 09:00 and a user in Berlin editing the same doc at 11:00 — if neither replica heard about the other's edit before making its own, those edits are concurrent. Causally, each was made in ignorance of the other.
- **Concurrency is a real category, not an edge case.** Any system with more than one writer and any replication delay produces concurrent events constantly. A design that has no answer for "what do we do with two concurrent writes to the same key" doesn't have a rare bug; it has a policy of silent data loss it hasn't admitted to yet.

### Partial order vs total order

Happens-before is a **partial order**: some pairs of events are ordered (`a → b`), and some pairs simply aren't (`a ∥ b`). Contrast with a **total order**, where every pair is comparable — like integers, where for any two distinct numbers one is bigger.

Wall-clock timestamps *impose* a total order on events (every pair of timestamps is comparable), and that's exactly the problem: they manufacture an ordering for pairs of events that have no causal order, and the manufactured order is decided by whichever node's quartz crystal drifted less that day. A total order isn't wrong to want — databases often need one to converge — but you must know when the order between two events is *real* (causal) versus *arbitrary* (a tiebreak), because concurrent writes need merging, not silent tiebreaking.

```mermaid
sequenceDiagram
    participant A as Node A
    participant B as Node B
    participant C as Node C
    Note over A: a1: write x=1
    A->>B: m1 (carries x=1)
    Note over B: b1: receive m1
    Note over B: b2: write y=2
    Note over C: c1: write z=9
    B->>C: m2 (carries y=2)
    Note over C: c2: receive m2
    Note over A,C: a1 → b1 → b2 → c2 (message chains)<br/>but c1 ∥ a1, c1 ∥ b1, c1 ∥ b2 (no chain touches c1 before c2)
```
**A message chain creates order (a1 → b2 → c2); an event no chain reaches, like c1, is concurrent with all of them — there is no fact of the matter about "which came first."**

### Lamport clocks: a number consistent with causality

A Lamport clock is embarrassingly simple. Each node keeps one integer counter `L`, starting at 0, and follows two rules:

1. **On every local event** (including sends): increment `L`, and stamp the event with the new value.
2. **On receiving a message** carrying the sender's timestamp `L_msg`: set `L = max(L, L_msg) + 1`, and stamp the receive event with the new value.

The `max` in rule 2 is the whole trick. When a message arrives from a node that's "ahead," the receiver leaps forward past it. This guarantees that timestamps never decrease along any causal chain: every hop — local step or message — strictly increases the number.

That gives you the **Lamport clock guarantee**, and you must memorize its direction:

> If `a → b`, then `L(a) < L(b)`.

The converse is **false**. `L(a) < L(b)` does *not* imply `a → b`. Two concurrent events get whatever numbers their nodes happened to be at — one will be smaller, and that tells you nothing. Concretely: in the diagram above, c1 might carry timestamp 1 while b2 carries timestamp 3. `1 < 3`, but c1 did not happen before b2; they're concurrent. The numbers can't distinguish "c1 causally preceded b2" from "c1 is unrelated to b2."

So what *can* you do with a Lamport timestamp? Read the guarantee in contrapositive form: if `L(a) ≥ L(b)`, then a definitely did *not* happen before b. Lamport clocks are a causality *ruler-out*, not a causality *detector*.

Their other superpower is building a **total order that respects causality**. Take `(L, node_id)` pairs and compare lexicographically — timestamp first, node ID as tiebreak. Every event now has a unique position, and this total order never contradicts happens-before (causally later events always sort later). It *invents* an order for concurrent events, but it invents it consistently, which is exactly what you need for things like: all replicas applying operations in the same sequence, distributed mutual exclusion (the use case in Lamport's original paper), or generating IDs that respect "you can't reference a thing before it exists." The invented order is arbitrary — but sometimes an arbitrary-yet-consistent order is precisely the requirement.

What Lamport clocks can never do is answer "were these two writes concurrent?" — the number pair `(3, 5)` looks identical whether the events were causally chained or totally unrelated. For that you need to spend more bytes.

### Vector clocks: paying for concurrency detection

A vector clock replaces the single counter with an **array of counters, one slot per node**. Node i keeps vector `V`, all zeros initially, and follows rules that echo Lamport's:

1. **On every local event:** increment your own slot, `V[i] += 1`, and stamp the event with a copy of the whole vector.
2. **On send:** increment your slot, attach the full vector to the message.
3. **On receive** of a message with vector `V_msg`: merge element-wise — `V[j] = max(V[j], V_msg[j])` for every j — then increment your own slot `V[i] += 1`.

The interpretation is what makes it click: **`V[j] = k` means "I have heard about the first k events of node j."** A vector clock is a summary of everything in your causal past, node by node. That's why it can detect concurrency — it doesn't just carry a magnitude, it carries *provenance*.

Comparing two vectors `V` and `W`:

- `V ≤ W` iff `V[j] ≤ W[j]` for **every** slot j.
- `V < W` (V happened before W) iff `V ≤ W` and they differ in at least one slot.
- If neither `V ≤ W` nor `W ≤ V` — each is ahead in some slot — the events are **concurrent**.

And now the guarantee is a full if-and-only-if, which is the upgrade you paid for:

> `a → b` **if and only if** `V(a) < V(b)`.

Worked comparison with three nodes (slots ordered A, B, C):

| Event | Vector | vs `[2,1,0]` | Verdict |
|---|---|---|---|
| p | [2,1,0] | — | reference |
| q | [3,1,0] | every slot ≥, one greater | p → q |
| r | [1,1,0] | every slot ≤, one smaller | r → p |
| s | [1,2,0] | A-slot smaller, B-slot bigger | s ∥ p — **concurrent** |
| t | [2,1,4] | every slot ≥, C-slot greater | p → t |

Event s is the interesting row: p has seen more of A's history, s has seen more of B's history, so neither could have known about the other. No single number could have told you that — it takes the per-node breakdown.

The cost: each timestamp is O(number of nodes), vectors ride along on every message and every stored version, and in systems where "nodes" are actually *clients* (as in Dynamo-style stores that use client IDs in the vector), the vectors grow with the number of writers ever seen and need pruning schemes — which is why you'll see real systems truncate old entries and accept a small chance of false concurrency.

### The villain: wall-clock last-write-wins

Now the payoff. Here's the bug this whole rung exists to inoculate you against.

Setup: a replicated key-value store, two replicas R1 and R2, multi-leader or leaderless (both accept writes). Conflict policy: **last write wins by wall-clock timestamp** — when two versions of a key meet, keep the one with the bigger timestamp, discard the other.

The scenario:

1. Client X writes `cart = [book]` to R1. R1 stamps it with its wall clock: `10:00:00.100`.
2. Concurrently — before replication catches up — client Y writes `cart = [lamp]` to R2. R2's clock runs a bit *behind* (rung 6: skew of tens of milliseconds is routine even with healthy NTP): it stamps `10:00:00.020`.
3. Replication runs. Both replicas now hold both versions. LWW compares: `100 > 020`, so `[book]` wins everywhere. `[lamp]` is discarded.
4. Nobody is told. No error, no conflict record, no log line. Client Y got a successful write acknowledgment, and the data is simply gone.

Three separate things went wrong, and it's worth prying them apart:

- **The order was fabricated.** The writes were concurrent — neither client knew about the other's write. There was no true "last." LWW invented an order using numbers we know (rung 6) are skewed.
- **The loss is silent.** LWW's contract is "one of the concurrent writes will be destroyed, and no one will be notified." Even with *perfect* clocks, LWW on concurrent writes drops one of them — perfect clocks would only make the choice of victim less arbitrary, not less lossy.
- **Skew makes it adversarial.** A replica with a fast clock wins every conflict for a while; a node whose clock steps backward after an NTP correction can have its fresh writes lose to *stale* ones. Kleppmann (DDIA ch. 8) flags exactly this: LWW plus clock skew means writes can vanish in ways that are extraordinarily hard to debug, because everything *looks* healthy.

What correct systems do instead — this is where logical time lives in production:

- **Dynamo-style stores** (the Amazon Dynamo design; Riak followed it): tag each version with a vector clock (per-writer version vectors). When versions meet, compare vectors. If one dominates, the smaller is genuinely obsolete — safe to discard, this is causal overwriting, not data loss. If they're **concurrent, keep both** as siblings and surface them: either the client merges them on next read (the famous shopping-cart merge — union the carts) or an application-supplied merge function runs. The vector comparison is what distinguishes "safe to discard" from "must merge," and that distinction is *the* entire point of vector clocks.
- **CRDTs** (conflict-free replicated data types) bake the merge in: the data structure itself is designed so any two concurrent states merge deterministically (sets that union, counters that sum per-node contributions). Under the hood, CRDT implementations lean on the same machinery — version vectors and per-replica counters — to track which operations each replica has seen and to establish ancestry between states.
- Note the honest fine print: some mainstream stores (Cassandra chose this deliberately) still use LWW because siblings and merge logic push real complexity onto applications. That's a legitimate engineering trade **if chosen knowingly** — e.g., keys written by a single writer, or data where dropping a concurrent write is acceptable. The sin isn't LWW; the sin is LWW *by default, without naming the failure mode*.

```mermaid
flowchart TD
    A[Two versions of the same key meet] --> B{Compare their vector clocks}
    B -->|"V1 < V2 (V2 dominates)"| C[Discard V1 - it is in V2's causal past.<br/>Safe: V2 was written knowing V1.]
    B -->|"V2 < V1 (V1 dominates)"| D[Discard V2 - same logic, mirrored]
    B -->|"Neither dominates: concurrent"| E[DO NOT pick a winner]
    E --> F[Keep both as siblings /<br/>run merge function /<br/>CRDT join]
```
**The decision rule vector clocks buy you: discard only what is provably in the survivor's causal past; anything concurrent must be merged, never silently dropped.**

### Choosing between the three tools

| | Wall-clock timestamp | Lamport clock | Vector clock |
|---|---|---|---|
| Size per stamp | constant (1 number) | constant (1 number + node ID) | O(nodes) |
| `a → b` implies stamp(a) < stamp(b)? | **No** — skew can invert causal order | Yes | Yes |
| Detects concurrency? | No — fabricates an order | No — fabricates an order (but consistently) | **Yes** — the only one |
| Gives a total order? | Yes (untrustworthy) | Yes, with node-ID tiebreak (causality-respecting) | No — partial order (extend with tiebreak if needed) |
| Human-meaningful? | Yes | No | No |
| Right job | display, logs for humans, coarse ordering where loss is acceptable | consistent total order across replicas; "definitely didn't cause" checks; ID generation respecting causality | conflict detection in multi-writer replication; CRDT/version ancestry |

**One row matters above all: only the vector clock can answer "were these concurrent?" — everything else answers a question you didn't ask.**

## The workflow (copy this)

When you're designing or auditing any feature where multiple writers touch shared state, run this drill:

1. **Draw the message diagram.** Nodes as vertical lines, events as dots, messages as arrows. Ten minutes with boxes and arrows beats an hour of prose. → *verify: every event is on exactly one node's line; every cross-node influence is an explicit arrow.*
2. **Classify every interesting pair of events.** For the pairs that matter (two writes to the same key, a read and the write it should see), trace chains: same-line order or arrow-chains mean `→`; no chain either way means `∥`. → *verify: for each pair you claim is ordered, you can point at the specific chain of arrows.*
3. **Ask: what does the system DO with concurrent pairs?** This is the audit question. If the answer involves comparing wall-clock timestamps to pick a winner, you've found a silent-data-loss policy. Write down whose write gets destroyed and whether anyone is told. → *verify: you can complete the sentence "when two concurrent writes to the same key meet, the system ___, and the losing writer finds out by ___."*
4. **Pick the cheapest tool that answers your actual question.**
   - Need only "a consistent order all replicas agree on, ties broken arbitrarily"? Lamport timestamps with node-ID tiebreak.
   - Need "detect concurrent versions so we can merge instead of drop"? Vector clocks (or a CRDT that embeds them).
   - Need "humans read this in a log"? Wall clock is fine — for *display*. Never for cross-node ordering decisions.
5. **Name the merge.** If you chose concurrency detection, decide what happens to siblings *now*, at design time: union? application callback? surface to the user? "We'll figure out merging later" degenerates into LWW under deadline pressure. → *verify: the merge function is written down and someone has checked it's commutative (merge(a,b) = merge(b,a)) — otherwise replicas can diverge.*
6. **Dry-run the clock rules by hand once.** Take your diagram from step 1 and stamp every event with Lamport values, then vector values, on paper. This is the single highest-transfer exercise in this lesson — the rules only feel obvious after you've applied `max(...)+1` and element-wise merge yourself.

## Produce the artifact

Build a **hand-stamped causality worksheet** for the following execution, then answer the questions. Do it on paper or in a text file — no code.

Three nodes A, B, C. Events in real-time order (but remember, real time is not what we're measuring):

1. A: local write `a1`
2. A → B: message `m1` (send event `a2`, receive event `b1`)
3. C: local write `c1`
4. B: local write `b2`
5. B → C: message `m2` (send event `b3`, receive event `c2`)
6. C → A: message `m3` (send event `c3`, receive event `a3`)

Your worksheet must contain:

1. **The diagram** — three lifelines, all nine events, three arrows.
2. **Lamport stamps** for all nine events (each node starts at 0; sends are events too).
3. **Vector stamps** for all nine events (order slots [A,B,C]).
4. **Answers, justified from the stamps:**
   - Is `c1 ∥ b2`? Show it two ways: no message chain, and vector comparison.
   - Find a pair where `L(x) < L(y)` but `x ∥ y` — the Lamport false positive, live.
   - Does `a1 → c2` hold? Name the chain.
   - After `a3`, what does A's vector claim A knows about each node's history — in words ("A has heard about the first N events of B"), not just numbers.

Spot-check when done: `b1` should be `L=3`, `V=[2,1,0]` — wait, careful: `b1` is a *receive*, so B merges A's send vector `[2,0,0]` then increments its own slot, giving `[2,1,0]`, and Lamport `max(0,2)+1 = 3`. If you got that, your rules are wired correctly; finish the rest. If you build one of these worksheets from scratch, the comparison rules stop being formulas and become obvious.

## Pitfalls

- **Reading the Lamport guarantee backwards.** `L(a) < L(b)` proves nothing about causality. The implication runs one way: causality forces the numbers, numbers don't reveal causality. Half of all logical-clock confusion is this single arrow flipped.
- **Believing "concurrent" means "at the same instant."** Concurrent means *causally unconnected* — no message chain either way. Events days apart can be concurrent (offline edits syncing later are the canonical case). If you think of concurrency as a photo-finish tie, offline/multi-writer scenarios will keep surprising you.
- **Shipping LWW without saying the quiet part.** LWW on concurrent writes = one write is destroyed silently. Sometimes acceptable! But it must be a sentence in the design doc ("concurrent writes to the same key: newest wall-clock stamp wins, loser dropped without notification"), not an accident of choosing a default.
- **Forgetting the receive-side increment on vector clocks.** On receive you merge element-wise *and then* increment your own slot. Skip the increment and two different events on the same node can carry identical vectors, breaking the iff.
- **Assuming vector clocks resolve conflicts.** They only *detect* them. "Neither dominates" hands you two siblings and a problem; the merge policy is still your job. Systems that adopted vector clocks but punted on merge UX ended up either pushing pain to clients or quietly retreating to LWW.
- **Letting vectors grow unboundedly.** One slot per writer-ever is real storage on hot keys with many clients. Real systems prune (drop oldest entries past a size cap), trading a small chance of treating causally-ordered versions as concurrent — a safe direction to err (you merge unnecessarily) but still a cost to plan for.
- **Using logical clocks where humans need wall time.** Lamport stamp 4183 means nothing in an incident review. Logs and UIs keep wall-clock timestamps *for display*; ordering decisions across nodes use logical machinery. The two coexist — different questions, different instruments.

> **Common misconception:** "With good enough clock sync — NTP tuned, or even GPS receivers — timestamps become accurate enough that last-write-wins is safe." Two errors stacked. First, skew never reaches zero, so causally-ordered writes closer together than your residual skew can still be stamped in the wrong order — a *causality violation*, not just imprecision. Second, and more fundamental: even with *perfect* clocks, concurrent writes have no true order for the timestamp to discover. LWW would still pick one and destroy the other — the destruction just gets a more confident-looking justification. Ordering concurrent writes isn't a precision problem; it's a category error. (Rung 9 shows the one honest escape: a clock that reports its own uncertainty and *waits it out* — but that buys ordering for *non*-concurrent transactions, not a merge policy for concurrent ones.)

## Terms used

- **happens-before (→)** — Lamport's partial order: same-process sequence, message send→receive, and transitive chains thereof. Captures potential causality.
- **concurrent (∥)** — neither `a → b` nor `b → a`; no causal path either way. Says nothing about wall-clock proximity.
- **partial order** — an ordering where some pairs are incomparable. Happens-before is one.
- **total order** — every pair comparable. Wall clocks fake one; Lamport-plus-node-ID builds a trustworthy (if partly arbitrary) one.
- **Lamport clock / timestamp** — per-node counter: increment on local events, `max(local, received)+1` on receive. Guarantees `a → b ⇒ L(a) < L(b)`, converse false.
- **vector clock** — per-node array of counters; slot j = "how much of node j's history I've heard about." Gives `a → b ⇔ V(a) < V(b)`; incomparable vectors = concurrent.
- **version vector** — the vector-clock variant used to track versions of a data item per replica/writer; the form actually deployed in Dynamo-style stores.
- **last-write-wins (LWW)** — conflict policy keeping the version with the largest timestamp, silently discarding others. Destroys one of every pair of concurrent writes.
- **siblings** — concurrent versions of the same key kept side-by-side (Dynamo/Riak term) awaiting merge instead of being dropped.
- **CRDT** — conflict-free replicated data type; a structure whose concurrent states merge deterministically, with version-vector-style machinery tracking ancestry underneath.
- **causality violation** — a system behaving as if b preceded a when actually `a → b` — e.g., skewed wall clocks stamping a reply earlier than the message it answers.

## Going deeper

- Lamport, *"Time, Clocks, and the Ordering of Events in a Distributed System"* (CACM, 1978) — the primary source, and unusually readable. The mutual-exclusion algorithm in it is worth working through once; note how the paper's framing (special relativity: no privileged observer) mirrors this lesson's Intuition.
- Kleppmann, *DDIA*, ch. 5 (multi-leader/leaderless conflict handling, version vectors, the shopping-cart example) and ch. 8 (why timestamps can't order events safely). Chapter 5's "Detecting Concurrent Writes" section is the practical companion to this lesson.
- The Amazon Dynamo paper (DeCandia et al., 2007) — see how vector clocks, sibling reconciliation, and pruning show up in a production design, including their honest discussion of vector-size truncation.
- Fidge and Mattern independently introduced vector clocks (both 1988) — skim either paper's comparison rules to see the iff proven.
- Look ahead: rung 9 (TrueTime) is the *other* answer to untrustworthy clocks — instead of abandoning physical time for causality, Spanner bounds physical time's error and waits it out. Hybrid logical clocks (HLC) splice the two ideas; rung 10 decides between all of them per feature.
- Exercise beyond the artifact: pick any multi-writer system you actually use (a note-syncing app, a shared doc, a KV store at work) and try to determine — from docs or behavior — what it does with concurrent writes. The answers are enlightening and occasionally alarming.

## Check yourself

1. State the three clauses of the happens-before definition. Which everyday intuition does the message clause encode?
2. The Lamport guarantee is one-directional. State it precisely, state the useful contrapositive, and give a concrete reason the converse fails.
3. Two versions of a key carry vectors [3,1,0] and [2,2,0]. Ordered or concurrent? What must the store do, and what would LWW have done?
4. Why does last-write-wins lose data even with perfectly synchronized clocks?
5. You need all replicas to apply operations in the same sequence, and you don't care how ties between unrelated operations break. Lamport or vector clocks — and why is the cheaper one sufficient here?

<details><summary>Answers</summary>

1. (i) Same process, earlier in its execution order; (ii) sending a message happens-before receiving that message; (iii) transitivity through chains. The message clause encodes "you can't read a text before it was sent" — information must exist before it can influence.
2. Guarantee: if `a → b` then `L(a) < L(b)`. Contrapositive: if `L(a) ≥ L(b)`, then a did not happen before b — a ruler-out. Converse fails because concurrent events get whatever counter values their nodes were at; one is necessarily smaller, encoding nothing causal.
3. Concurrent: first vector is ahead in slot A (3>2), second is ahead in slot B (2>1), so neither dominates. The store must keep both as siblings and merge (client-side reconcile or CRDT join). LWW would have compared wall-clock stamps and silently destroyed one.
4. Because concurrent writes have no true order for a timestamp to discover — each writer acted without knowledge of the other. Perfect clocks make the winner-picking deterministic, not lossless: one concurrent write is still discarded without notice. Precision can't fix a category error.
5. Lamport timestamps with node-ID tiebreak. They yield a total order consistent with causality, which is exactly the requirement; concurrency *detection* isn't needed because ties may break arbitrarily, so paying O(nodes) per stamp for vectors buys nothing here.

</details>

## TL;DR

- Happens-before (`a → b`): same-process order, message send→receive, transitive chains. Built from information flow — no wall clock anywhere.
- No chain either way = **concurrent** (`a ∥ b`): a real, common category — not "simultaneous," but *causally unconnected*. Multi-writer systems produce it constantly.
- Lamport clock: one counter, `max(local, received)+1` on receive. Guarantees `a → b ⇒ L(a) < L(b)`; **converse false** — cannot detect concurrency, but `(L, node_id)` gives a cheap causality-respecting total order.
- Vector clock: one slot per node, element-wise max on merge, increment own slot. Full iff: `a → b ⇔ V(a) < V(b)`; incomparable vectors = concurrent. Cost: O(nodes) per stamp, plus pruning.
- Vector rule for replicas: dominated version → safe to discard; incomparable versions → **merge, never drop** (siblings, merge functions, CRDTs).
- Wall-clock LWW on concurrent writes silently destroys one write — with skewed clocks the victim is arbitrary; with perfect clocks it's still a victim. Acceptable only as an explicit, named trade.
- Audit question for any multi-writer feature: "when two concurrent writes to the same key meet, the system ___, and the loser finds out by ___." If you can't fill the blanks, the answer is "loses data, silently."
- Wall clocks for display; logical clocks for cross-node ordering decisions. Different questions, different instruments.
