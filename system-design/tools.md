# System Design: Tools

> The instruments a staff engineer actually reaches for at the whiteboard and in the design doc — the number-sense, the diagram, the access-pattern lens, and the tradeoff ledger — plus the one rule underneath them all: every scaling tool buys throughput by surrendering consistency, simplicity, or cost, so name which.

System design has no compiler and no CLI. Its "tools" are instruments of thought and communication: the estimation you do out loud, the diagram you draw, the lens you choose a store through, and the ledger where you write down what each decision costs. A junior engineer treats these as ceremony to get past before the "real" design. A staff engineer knows they *are* the design — the diagram is the artifact a team builds against, the estimate is the criterion every later choice is judged by, and the tradeoff ledger is the thing that makes a skeptical principal engineer trust you. This page is the panel of instruments, when to reach for each, and the blind spot every one of them hides.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Back-of-envelope estimation | "How big is this actually — QPS, storage, read:write?" | First, before any component. Numbers decide whether you even have a scaling problem. |
| The box-and-arrow diagram | "What are the parts and what crosses each arrow?" | The moment words get vague. Draw before you argue. |
| The requirements & non-goals sheet | "What must this do, what must it never need to do, and which 2-3 targets drive it?" | Before estimation. You size the scoped problem, not the imagined one. |
| The access-pattern lens | "What store fits the way this data is actually read and written?" | At the store-choice fork — Rung 3 — and every time someone says a database name before saying an access pattern. |
| Latency & powers-of-two number table | "Is this estimate off by a thousandfold? Is this fast enough?" | Whenever a number appears. It's the sanity check on every other number. |
| The tradeoff ledger ("buys X, surrenders Y") | "What did this component cost us?" | Every time you add a cache, replica, shard, queue, or CDN. Non-negotiable. |
| The whiteboard method (the sequence) | "In what order do I drive this so it holds together?" | Under time pressure, in interviews and design reviews, when the room is looking at you. |

## Core tools, deeply

### Back-of-envelope estimation — the number sense

**What it is.** Turning words into orders of magnitude, out loud: users times actions gives writes per day; divide by 86,400 seconds gives average QPS; multiply average by a peak factor gives the QPS you actually provision for; objects times bytes gives storage; the read-to-write ratio tells you which side of the system is under real load.

**How a staff engineer uses it.** Not to be precise — to be *directionally decisive*. The estimate exists to answer one question: is this a single-box problem or a distributed problem? Most systems, honestly estimated, need far less than the candidate assumes, and the staff move is often to *stop scaling* because the numbers don't justify it. When the numbers do bite, they point at the exact bottleneck — a read:write ratio of 1000:1 tells you to spend your design budget on the read path and leave writes boring. The estimate is done aloud so the room sees the assumptions, because the assumption is where the argument actually lives.

**Power move.** Carry the read:write ratio as a first-class number, not a footnote. It is the single fact that most shapes the design — it justifies (or kills) the cache, the read replicas, the fan-out choice — and stating it early lets every later decision inherit its authority.

**Blind spot.** Estimation tells you the *average* and the *total*. It is blind to distribution — the hot key, the celebrity, the viral spike, the tail latency that a mean hides. A system that is comfortable on average numbers can still be on fire at p99 or at one overloaded shard. Estimation sizes the ocean; it cannot see the wave.

### The box-and-arrow diagram — the shared picture

**What it is.** Boxes for the parts (client, load balancer, app server, database, cache, queue, CDN) and arrows for what travels between them. The unit of the whole discipline: everything from Rung 1 onward is the story of one box that can no longer do its job, and what you split, copy, or place in front of it.

**How a staff engineer uses it.** As the forcing function for honesty. You cannot hand-wave on a diagram — either the arrow from app server to cache exists or it doesn't, and if it does you must say what crosses it and what happens on a miss. A staff engineer draws the single-box version first and narrates one request end to end before adding a single scaling component, because a diagram you can't trace a request through is a decoration, not a design. Every box added later has to earn its place against a named bottleneck.

**Power move.** Draw two arrows for every stateful box — the read path and the write path — in different strokes. Most design bugs (replication lag, cache staleness, write-through vs write-behind) live in the *difference* between those two paths, and separating them on the board makes the bug visible before it's built.

**Blind spot.** The diagram shows structure, not behavior under stress. It cannot show you the 200ms of replication lag on that follower arrow, the retry storm when a box is slow, or the backlog growing in that queue. A clean diagram can describe a system that thrashes. Structure is necessary; it is not sufficient.

### The access-pattern lens — choosing the store

**What it is.** The discipline of choosing a datastore from *how the data is read and written*, never from which database you happen to know. Relational earns its place when data has relationships, you need transactions, and queries are ad-hoc; key-value or document earns its place when the dominant access is a lookup by a known key at enormous scale. (See [L03](./lessons/L03-picking-the-store-and-modeling-data.md).)

**How a staff engineer uses it.** They refuse to let a product name a database before it names its dominant access pattern in one sentence. "Given a short code, return the long URL, billions of times" is a store decision made for you. The lens also drives the data model: you model around the query you run most, not the query that's easiest to imagine, and you write that dominant access pattern down so the model can be checked against it.

**Power move.** Force the dominant access pattern into a single sentence — subject, key, cardinality, frequency — and pin it above the data model. If a proposed store can't serve that one sentence in one hop, it's the wrong store, and the sentence tells you before you've written a schema.

**Blind spot.** The lens optimizes for the *dominant* pattern and quietly discounts the secondary ones. The store that's perfect for the billion-times lookup may be miserable for the occasional analytics query, the admin's ad-hoc filter, or tomorrow's feature. It answers "what fits today's hot path," not "what will hurt when the second access pattern arrives."

### The latency & powers-of-two number table — the calibration

**What it is.** The internalized rough magnitudes: memory reads in nanoseconds, an SSD in tens of microseconds, a same-datacenter round trip in a fraction of a millisecond, a cross-continent round trip in the low hundreds of milliseconds; and the powers of two that turn "a few billion rows at a hundred-odd bytes" into a storage number without a calculator. Numbers described in prose here on purpose — memorize the magnitudes, not fake exact constants.

**How a staff engineer uses it.** As a lie detector for their own estimates and everyone else's. An estimate that lands a thousandfold off — storage in petabytes for a URL table, or a latency budget that assumes a cross-region hop is free — gets caught in the moment because the magnitudes don't feel right. It also grounds the non-functional targets: "under 100ms" means something specific about how many sequential network hops and disk seeks you can afford on the hot path.

**Power move.** Budget the hot path in round trips, not milliseconds. Count the sequential hops a request must make — client to edge, to app, to cache, on miss to DB, to a follower — and multiply by the honest per-hop latency. If the count blows the target, you've found the thing to cache or collapse before you've tuned anything.

**Blind spot.** These are steady-state, uncontended numbers. Under load, queueing dominates — a resource at 90% utilization has wait times that no per-operation latency figure predicts (that's [queueing-theory-capacity-planning](../queueing-theory-capacity-planning/_index.md)'s whole subject). The table tells you the cost of one operation in a quiet system, not the cost of the millionth concurrent one.

### The tradeoff ledger — the spine of the discipline

**What it is.** A running commentary, spoken in the same breath as every scaling decision, of the form *"this buys X by surrendering Y,"* where Y is always consistency, simplicity, or cost. It is the thread through all ten rungs and the single habit that separates a master from someone decorating a board with components.

**How a staff engineer uses it.** Reflexively, out loud, for the components they *decline* as rigorously as the ones they keep. Adding a cache? It buys read latency and backend relief by surrendering freshness — now say how stale is tolerable for *this* product. Adding read replicas? Buys read capacity by surrendering read-your-writes consistency. Sharding? Buys unbounded scale by surrendering easy cross-node joins and transactions. The ledger is what lets a skeptical senior engineer trust that you are trading deliberately rather than pattern-matching.

**Power move.** For every scaling component, also state the *trigger* and the *revisit condition*: what bottleneck justifies it now, and what change in the numbers would make you tear it out. "Cache because reads are 1000:1 and the mapping rarely changes; revisit if writes climb or the data needs to be read-after-write fresh." A decision with a trigger and an exit is an argument; one without is a decoration.

**Blind spot.** The ledger disciplines *how* you decide, not *whether the number behind the decision is real*. It will happily let you make a beautifully-reasoned tradeoff on a fabricated estimate. It's downstream of honest estimation — garbage in, elegantly-justified garbage out.

## Choosing under pressure — which instrument first

- **"Design me a system for X" (cold start, interview or doc).** Requirements & non-goals sheet first, then estimation, then the box-and-arrow diagram — in that order, always. Scope before size, size before structure. Reaching for a component before you've scoped and sized is the single most common and most expensive mistake ([L02](./lessons/L02-requirements-and-back-of-envelope.md)).
- **"Which database should we use?"** The access-pattern lens, before any product name is spoken. Make them state the dominant access pattern in one sentence; the store usually falls out of it. If two stores still tie, the tradeoff ledger breaks the tie.
- **"It's too slow / it won't scale."** Estimation and the number table first — locate the actual bottleneck in the read:write mix and the hop budget before adding anything. Then the diagram's read path to see where the hot query lives. You do not add a cache because slowness is vaguely in the air; you add it at the specific box the numbers indict.
- **"Someone proposed a big architecture — is it right?"** The tradeoff ledger, run as an audit. For every component on their diagram, ask what it buys and what it surrenders and what bottleneck triggered it. Components with no trigger are the ones to cut; the discipline is defending the simple design and refusing to over-build.

## Setup that pays rent — instrument before you need it

The staff move is that none of this is invented at the whiteboard under pressure — it's *practiced cold* so it's available warm. The incident is not the time to develop number sense; the interview is not the time to first try narrating a tradeoff.

- **Memorize the magnitudes, not the trivia.** Have the latency numbers and powers-of-two in muscle memory so estimation is fluent and interruption-proof. You can't derive them mid-sentence while also reasoning about fan-out.
- **Keep a personal library of reference estimates.** Rough QPS, storage, and read:write shapes for a handful of canonical products (a shortener, a feed, a chat, a ride matcher). New problems anchor against known ones far faster than they estimate from zero.
- **Rehearse the tradeoff sentence until it's automatic.** "This buys ___ by surrendering ___; I'd revisit if ___." When it's a reflex, it fires even when the rest of your attention is on a hard sub-problem — and that reflex is what reads as seniority.
- **Pre-draw the running design.** Because this guide takes one product up the rungs, keep the current diagram warm between sessions so each new component lands on a design you can already trace end to end, not one you're re-deriving.
- **Own the read and write paths as separate objects in your head.** Most of the hard bugs (see [./debug.md](./debug.md)) live in their difference; keeping them distinct by default means you spot lag, staleness, and ordering problems as you draw, not after they ship.

## See also

- [Concepts ladder](./concepts.md) — the ten rungs these instruments serve.
- [Dictionary](./dictionary.md) — every term used above, defined.
- [Debugging at staff level](./debug.md) — what to do when the design (or the system it became) is going wrong.
- [Queueing theory & capacity planning](../queueing-theory-capacity-planning/_index.md) — the math behind why utilization, not per-op latency, decides your tail.
- [Staff-level thinking](../staff-level-thinking/_index.md) — the judgment layer under "name the trade" and "refuse to over-build."
