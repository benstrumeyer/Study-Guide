# L10: Staff-Level Backend Judgment — Designing and Operating Whole Systems

You can now build every piece of a backend. You can wire a route to a handler and reason about the concurrency model underneath it (L2). You can design an API as a contract that survives a year of changes (L3). You can model data relationally with real integrity, and know when to reach past the relational model for a store shaped around your access pattern, with a cache in front of it (L4, L5). You can decide who is allowed to do what and defend the boundary against the standard attacks (L6). You can get slow or bursty work off the request path without losing or duplicating it (L7). You can structure the whole thing — monolith, modular monolith, or a deliberately extracted service — and make it fast, keep it up, and see inside it in production (L8, L9).

This level does not add a new technical skill. It asks you to hold all of the above in your head *at once*, in service of a single decision: given an ambiguous business problem, what should this system actually look like, and why? That is the job difference between a senior engineer and a staff engineer. A senior engineer, handed "design a URL shortener" or "we need a notification service," can implement any piece competently. A staff engineer is the one in the room who says "before we pick a database, what's the write volume, and does a link ever change once it's created?" — because that question determines three other decisions downstream, and skipping it produces a system either overbuilt for problems it doesn't have or undersized for the one it does. Staff-level judgment is not more facts. It's knowing which facts are load-bearing, in what order to ask for them, and the discipline to choose the plainest design that satisfies the real requirements instead of the most impressive one.

Everything in this lesson is about *sequencing* the levels below you into a repeatable design method, plus the handful of new ideas — capacity estimation, phased evolution, Conway's law, fitness functions, cost-awareness — that only show up once you're accountable for a whole system rather than a component of one.

## Requirements-driven design: deriving instead of pattern-matching

The single biggest tell separating a staff-level design from a mid-level one is where it starts. A mid-level design starts from a technology ("we'll use Kafka and microservices") because that's the shape of the last system the engineer worked on, or the blog post they read. A staff-level design starts from requirements and lets the technology fall out of them.

The requirements that matter, every time:

- **Traffic shape.** Not just "how many requests per second" but the *shape*: steady or spiky (a flash sale, a viral link)? Read-heavy or write-heavy? A URL shortener is overwhelmingly read-heavy — every short link gets clicked far more often than it gets created — and that single fact should already be steering you toward caching and read replicas before you've written a line of schema.
- **Data volume and its growth curve.** Ten thousand rows and ten billion rows are different systems, not the same system at different sizes. The growth curve matters more than the current number: a system growing 10% a year tolerates decisions a system doubling every quarter cannot.
- **Consistency needs.** Does a stale read for two seconds cost you money (a double-booked seat) or cost you nothing (a view counter that's off by a few)? This determines whether you can reach for eventual consistency and caching freely, or need a transaction boundary and must pay its cost.
- **Latency budget.** What does "fast" mean, concretely, at which percentile? A search-as-you-type endpoint budgets in tens of milliseconds; a nightly batch reconciliation budgets in minutes. The budget determines which architectural moves (extra network hop, extra service boundary, sync vs. async) you can afford.
- **Failure tolerance.** What actually happens if this is down for five minutes? For a payment processor that's a business incident; for an internal analytics dashboard it's a shrug. This directly sets how much redundancy, failover, and reliability engineering (L9) is worth paying for.
- **Team size and topology.** How many engineers will build and operate this, and how are they organized? A two-person team maintaining a modular monolith is more productive and more reliable than a two-person team maintaining six microservices, because the operational tax (L8) of distribution doesn't shrink with team size — if anything it bites harder, with no one to spare for the on-call rotation of six things instead of one.
- **Cost.** Every architectural decision has a dollar cost — infrastructure spend, but also engineering time, the more expensive resource in most organizations. A staff engineer treats cost as a first-class requirement, not an afterthought raised in a budget review after the design is built.

The discipline is to write these down explicitly, even under time pressure, even when the prompt is deliberately vague ("design a notification service"). If the prompt doesn't give you numbers, state your assumptions ("I'll assume 10M users, 5% daily active, average 3 notifications/day") and design against them, flagging that they're assumptions you'd confirm with a real stakeholder. What you must never do is silently design against no numbers at all — that's how a system gets built for the imagined general case instead of the actual one, and general-case systems are usually both slower and more complex than a system built for real, specific numbers.

## Back-of-the-envelope capacity estimation

Once you have rough requirements, convert them into rough numbers — on purpose, without precision. The point of a back-of-the-envelope estimate is not to be right to three significant figures; it's to find out, in five minutes, whether you're building a system that needs to worry about a problem at all. If your estimate says 50 requests per second, you don't need sharding, and an hour spent designing a sharding strategy is pure waste. If it says 500,000 requests per second, you need to know that on page one, because it changes almost every subsequent decision.

> **Common misconception:** capacity estimates need to be accurate to be useful. They don't — they need to be *order-of-magnitude* right. An estimate that's off by 2x almost never changes the design; being off by 100x (or never estimating at all) does.

The estimate has a few standard shapes, and you should be fluent enough to produce them live:

**QPS (queries per second).** Take a daily or monthly figure and divide down. "10 million users, 20% daily active, 5 requests per session" gives 10M × 0.2 × 5 = 10M requests/day; dividing by ~86,400 seconds gives roughly 116 requests/second average. Then — the step people skip — multiply by a peak factor, because traffic is never flat; 3-10x for daily peak is a reasonable default absent better data, so you might design for 500-1000 QPS at peak even though the average is 116. Average-based reasoning misleads you here the same way average latency misleads you in L9: the peak is what breaks you.

**Storage.** Estimate the size of one record, multiply by the count, project forward. A URL shortener storing a short code, long URL, user id, and timestamp might be roughly 200-500 bytes per row; at 100 million links that's tens of gigabytes — trivially small for a single relational database, which immediately tells you not to reach for a distributed store on storage-size grounds. Contrast a system logging every click with metadata: if each of those 100 million links gets clicked 100 times, you have 10 billion click-event rows — a different order of problem that might justify a wide-column or time-series-shaped store for the click log specifically, even while the link table stays comfortably relational.

**Bandwidth.** Multiply request/response size by QPS. A JSON API returning a few kilobytes per response at a few hundred QPS is a rounding error on modern networking; a service streaming video or serving large downloads is a completely different bandwidth conversation and might dominate the entire cost model.

**Cost.** Roughly translate compute, storage, and bandwidth into dollars using current provider pricing as an order-of-magnitude check, not a quote. The purpose is to catch the design that is accidentally expensive — say, an architecture that fans out one incoming event into ten expensive downstream calls per user, which looks fine on a whiteboard and then produces a bill that gets someone fired.

The craft here is proportionality: spend real time estimating the number actually in question (if the ticket says "at 10M users," size for that), and don't burn the conversation deriving digits nobody asked for. A staff engineer's estimate is fast, visibly reasoned (show the arithmetic, state the assumptions), and stops the instant it has told you what you needed to know: what breaks first.

## The full-stack system design method

With requirements and rough numbers in hand, you walk the stack in a deliberate order, because each layer constrains the ones after it. This is where L1 through L9 stop being separate lessons and become one method.

1. **API contract (L3).** Define the resources and the shape of the interface first, because it's what other teams and clients build against, and it forces you to be concrete about what the system does before you argue about how.
2. **Data model and store selection (L4/L5).** Given the access patterns implied by that API and the consistency requirements you wrote down, choose the store(s). Most real systems aren't "relational or NoSQL" — they're relational for the source of truth plus a cache plus maybe a specialized store for one hot access pattern (search, time-series, graph traversal). Justify each store by naming the specific query it serves that the others serve worse.
3. **Consistency and transaction boundaries.** Once you know the stores, decide where a transaction has to span multiple writes atomically and where eventual consistency is acceptable. This determines whether a flow needs a saga (L7/L8) or a single database transaction (L4).
4. **Auth and threat model (L6).** Bring the security posture in as a design input, not an afterthought bolted on at the end. Who can call this API, what can they see, and what's the blast radius if a credential leaks.
5. **Sync vs. async decomposition (L7).** Decide what must happen inside the request/response cycle and what can be handed to a queue and a worker — usually driven directly by the latency budget from the requirements phase.
6. **Architectural style (L8).** Only now, with the API, data, consistency, security, and sync/async shape known, do you decide the deployment topology — modular monolith, one or two extracted services, event bus at a seam. Choosing this first is the classic mistake that produces an over-engineered distributed system solving a problem that didn't require distribution.
7. **Performance, reliability, observability plan (L9).** Bake in the SLOs, the reliability patterns on external dependencies, and the instrumentation from day one rather than as a post-launch cleanup project — cheaper to design in than to retrofit, the same way security is.
8. **What breaks first, and the phased evolution path.** Given your capacity estimate, name the specific component that hits its limit first as the system grows, and sketch the concrete next step when it does — a real trigger signal and a real next move, not a hypothetical rewrite.

```mermaid
flowchart TD
    R[Requirements + capacity estimate] --> A["1. API contract (L3)"]
    A --> D["2. Data model + store selection (L4/L5)"]
    D --> C["3. Consistency + transaction boundaries"]
    C --> S["4. Auth + threat model (L6)"]
    S --> Q["5. Sync vs async split (L7)"]
    Q --> T["6. Architectural style (L8)"]
    T --> P["7. Perf / reliability / observability plan (L9)"]
    P --> E["8. What breaks first + phased evolution"]
```

**The design order is a dependency chain: each step needs the outputs of the ones above it, which is why "pick the architecture first" fails.**

Walking in this order isn't dogma — later steps genuinely depend on earlier ones. You cannot sensibly choose a data store before you know the access pattern the API implies. You cannot choose sync vs. async before you know the latency budget. You cannot choose microservices before you know whether the data even needs to be split. Staff engineers internalize this order so deeply that in a live design conversation they naturally interrupt a jump to "so we'll use microservices with Kafka" with "hold on — what's the read/write ratio and how bad is a stale read here?" That interruption is not obstruction. It's the method working.

## Choosing the data model and store per access pattern (synthesizing L4/L5)

By Level 10 you already know the individual stores. What's new is the synthesis: real production systems are polyglot on purpose, and the staff-level skill is drawing the line between "this data belongs in the relational source of truth" and "this data or access pattern earns its own store" — and defending that line with a specific query, not a vibe.

A concrete worked example: the URL shortener. The core mapping — short code to long URL — is small, simple, read-dominated, and needs strong consistency on write (you cannot serve two different long URLs for the same short code). That's a textbook case for a relational table, or even a plain key-value store, with a cache in front, because reads outnumber writes by orders of magnitude and a cache-aside layer (L5) absorbs almost all of that traffic before it reaches the database. Click analytics on those links, by contrast, is write-heavy, high-volume, tolerant of eventual consistency (nobody needs the click counter accurate to the millisecond), and queried in aggregate rather than by exact key — a much better fit for a wide-column or time-series-shaped store, queried in batch off the request path. One system, two data stores, each justified by its own access pattern. That is what "polyglot persistence" (L5) looks like when it's driven by requirements instead of resume-building.

The failure mode to watch for — in yourself and in reviews — is choosing a store because it's trendy or familiar, then reverse-engineering a justification. The tell is a design document that names a store before it names the query that store needs to serve well. Reverse the order: name the query, then let the query pick the store.

## Consistency and transaction boundaries across services

Inside one database, you have ACID transactions (L4) to make a multi-step write atomic. The moment your design spans two data stores or two services — which most staff-level designs eventually do — that guarantee disappears, and you have to consciously decide what replaces it.

The questions to ask, in order: Does this flow need atomicity across stores at all, or can it tolerate a brief window where one side is updated and the other isn't? If it truly cannot (a payment charged but no order created is a real business problem), you need either a single transaction touching one store with the other side updated asynchronously and idempotently from an outbox (L7), or a saga with named compensating actions for every step that can fail after a prior step has committed (L8). If it can tolerate that window — most flows can, once you interrogate them honestly — you design for eventual consistency deliberately, and you write down where the lag becomes visible to a user (e.g., "the notification count badge may lag the actual unread count by up to two seconds") so it's a documented tradeoff, not a bug someone discovers in production.

The staff-level habit is drawing this boundary explicitly on a diagram before writing any code: a dotted line around what one transaction covers, with every write outside that line called out as eventually consistent and its compensating or reconciling mechanism named next to it. A design document that never draws this line is one where "we'll figure out consistency later" is quietly hiding a saga's worth of undesigned failure modes.

## Threat modeling and security posture as a design input

Level 6 taught you to build the authentication and authorization layer and defend the OWASP baseline. At the staff level, security stops being a layer you add and becomes an input to the shape of the system. Before you draw a single box on the architecture diagram, ask: what is the sensitive data here, who legitimately needs to touch it, and what does an attacker gain by compromising each component?

This changes real decisions. If a service holds payment credentials, that argues for isolating it as its own component with its own tightly scoped database and credentials, specifically so that a compromise of the marketing-content service next door can't reach it — a legitimate "real signal" for a service boundary (L8) that has nothing to do with scaling and everything to do with blast radius. If a design has one shared database accessed by every component with the same superuser credentials, that's a threat-modeling failure baked into the architecture, not a bug you can patch afterward with an authorization check.

A lightweight threat model at design time is three questions per component: what can this component read or do, what happens if it's compromised, and does that blast radius match how much you trust the code and the team running it. You don't need a formal STRIDE exercise for every project, but you do need to have asked the question before the design is final — the same way you do capacity estimation before the design is final. Both catch expensive mistakes while they're still cheap to fix.

## Async vs. sync decomposition, at the level of the whole system

Level 7 taught you the mechanics of queues and workers. At the staff level, the decision of what goes on the request path is made once, deliberately, for the whole system, driven by the latency budget from your requirements phase — not handler by handler as an implementation afterthought.

The test is simple to state and easy to skip: does the user (or calling service) need the result of this work before they can proceed, and can it complete within the latency budget? If yes to both, it's synchronous. If either answer is no — the work is slow, or the caller doesn't need to wait, or it's fine to run three seconds or three minutes later — it goes onto a queue. A notification service is the canonical example: the API call that triggers a notification should return as soon as the intent is durably recorded (written to a table or dropped on a queue), and the actual send — email, push, SMS — happens in a worker afterward, because the caller does not need to wait for a third-party email provider's round trip to know their action succeeded.

The staff-level nuance is that this decision has consistency consequences you already reasoned about above: if you record "notification queued" and then fail to actually send it, is that visible and correctable, or silently lost? That's exactly the dual-write problem from L7, and the outbox pattern is frequently the concrete mechanism that makes a sync/async boundary safe rather than just fast.

## Architectural style selection and blending

This is the level where L8's spectrum — monolith, modular monolith, extracted microservice, event-driven — stops being a menu you pick one item from and becomes a palette you blend. Real systems at scale are almost never purely one style. The staff-level move is to draw the boundary at exactly the seam where a real signal exists, and leave everything else as a well-structured monolith.

Concretely: most of a system's business logic — the API, the core data model, the bulk of the workflow — lives in one modular monolith, because that's genuinely the simplest thing that satisfies most requirements, and the modules already have enforced boundaries (L8), so extracting one later, if a real signal appears, is a mechanical move rather than a rewrite. Then, at one or two specific seams where an unambiguous signal exists — a component needing a completely different scaling profile (a video transcoding pipeline versus a CRUD API), a component a separate team owns and deploys on its own schedule, a component with a genuinely different runtime need (a Python ML inference service next to a primarily typed-language API) — you extract a service, accept the operational tax, and connect it back through an explicit, narrow interface: an API call, or better, an event on a bus if the coupling can tolerate being asynchronous.

```mermaid
flowchart TD
    Q{"Can you name, specifically:<br/>an independent scaling need,<br/>an independent deploy cadence,<br/>or an autonomous team boundary?"}
    Q -->|Yes — name it in the design doc| E["Extract the service.<br/>Accept the operational tax.<br/>Narrow interface: API call or event."]
    Q -->|No| M["Keep it a module<br/>in the modular monolith."]
```

**Extraction requires one of three nameable signals — "it feels big enough" is never one of them.**

> **Common misconception:** microservices are what "mature" or "scalable" systems look like, so extracting services is progress by default. The signal is never "this feels big enough to be its own service" — it's one of the three concrete things named in L8: independent scaling need, independent deploy cadence, or an autonomous team boundary. If you can't point to one and name it specifically, the extraction is aesthetic, not architectural, and you should not pay the network's tax for it.

## Designing for performance, reliability, and observability from the start

Level 9 gave you the toolbox: percentile-based measurement, horizontal scaling, timeouts and retries with backoff and jitter, circuit breakers, bulkheads, graceful degradation, and the three pillars of observability. The staff-level shift is timing: these are not things you add once the system is slow or has fallen over. They are part of the initial design document, with specific numbers attached, because retrofitting reliability and observability onto a system never built to expose them is dramatically more expensive than building them in.

Concretely, your design document should state an SLO before the system is built ("99.9% of link-resolution requests succeed under 50ms"), because that number is what tells you, later, whether the read-cache design you chose is actually sufficient, and it's what an on-call engineer alerts against instead of guessing at "healthy." It should name, for every external dependency, which of the L9 reliability patterns applies and why — a payment provider call gets a timeout, a retry with backoff and jitter, and a circuit breaker, with a defined fallback (queue it for later reconciliation) if the breaker trips. And it should name, up front, what gets logged, what gets a metric, and what gets a trace span, with a correlation id designed into the request from the very first hop — bolting a correlation id onto three existing services is a multi-sprint project; including it in the first service you write is a few lines.

## Hybrid architectures and phased evolution

No real system reaches its final shape in one deployment, and pretending otherwise produces the second classic staff-level mistake: over-building day-one infrastructure for scale you don't have yet, on the theory that you're saving future work. You almost never are — you're paying operational tax today against a hypothetical future that may never arrive, or may arrive shaped differently than you guessed. The staff-level answer is to design the *simplest system that meets today's real requirements*, and write down, explicitly, the phased plan for evolving it — because "we'll deal with it later" without a plan is how systems ossify into an accidental architecture nobody chose on purpose.

A good phased-evolution plan names three things per anticipated pressure point:

- **The trigger signal.** Not a vague "if we get bigger," but a specific, measurable condition: "when write QPS on the links table exceeds roughly 5,000/sec sustained" or "when the on-call team can no longer safely deploy without coordinating with the recommendations team." A trigger you can't observe is a trigger you'll miss until you're already in pain.
- **The next step.** What you actually do when the trigger fires — add a read replica, then shard by a specific key, then extract the analytics pipeline into its own service. Named concretely enough that a different engineer, two years later, could execute it from the document alone.
- **The rollback cost.** How expensive is it to undo this step if it turns out wrong? Adding a cache is nearly free to remove. Undoing a sharding decision after data has diverged across shards for a year is one of the most expensive mistakes in backend engineering. Rollback cost should directly influence how much evidence you demand before taking a step: cheap-to-reverse steps you can take on a hunch; expensive-to-reverse steps you take only once the trigger signal has fired for real, not in anticipation of it.

The strangler-fig pattern (incrementally routing slices of behavior from an old implementation to a new one, running both in parallel until the old one can be retired) is the standard technique for executing a phased migration without a risky big-bang cutover, and it's worth naming explicitly in any evolution plan that involves replacing a component rather than just scaling it.

## Blast radius, reversibility, and Conway's law used prescriptively

Two lenses, beyond the individual reliability patterns of L9, that a staff engineer applies to the *whole* design rather than to one component.

**Blast radius and reversibility.** For every major decision, ask: if this is wrong, how much does it cost to find out, and how much does it cost to undo? A decision with a small blast radius and low reversibility cost (adding an index, introducing a cache) you can make quickly and correct later. A decision with a large blast radius and high reversibility cost (choosing your primary data store, picking a sharding key, committing to a specific message broker as the backbone of your event flow) deserves disproportionately more up-front scrutiny — more requirements-gathering, more prototyping, more review — precisely because getting it wrong is expensive to fix. This is the same instinct as "don't eliminate every single point of failure, push it further out" from L9, generalized: engineering effort should be spent in proportion to (cost of being wrong) × (cost of discovering you're wrong late), not spread evenly across every decision.

**Conway's law, used prescriptively.** Conway's law observes that a system's structure tends to mirror the communication structure of the team that builds it. Most engineers learn this as a warning — "your org chart will leak into your architecture whether you like it or not." A staff engineer uses it the other direction: if you want a particular set of system boundaries, propose the team structure that will naturally produce them. If you want the notifications component to be genuinely independent — its own deploy cadence, its own data, a clean interface — the most reliable way to get there is not a heroic act of architectural discipline fighting organizational gravity; it's giving notifications its own team with its own on-call and its own roadmap, and letting Conway's law do the enforcing for you. This is a genuinely different tool than anything in L1-L9: architecture practiced through org design, and a mark of staff-plus thinking to reach for it explicitly.

## Architecture decision records and fitness functions

Two habits that make staff-level judgment durable instead of tribal knowledge that leaves when you do.

An **architecture decision record (ADR)** is a short, dated document capturing one significant decision: the context that forced it, the options considered, the choice made, and — the part people skip and the part that matters most — the conditions under which you'd revisit it. "We chose a monolith over microservices on 2026-07-04 because the team is four engineers and traffic is under 200 QPS; revisit if the team grows past ten or a component needs independent scaling." Six months later, when someone (possibly you) proposes splitting the system, the ADR either confirms the trigger has fired or reveals that the proposal is aesthetic rather than justified. Without ADRs, every architectural argument is re-litigated from scratch by whoever's in the room that day, using whatever they read last week.

A **fitness function** is the automated version of the same discipline: a test that fails the build the moment an architectural property you care about is violated. An import-graph test that fails if the domain module imports directly from the database adapter enforces the dependency-inversion boundary (L8) mechanically, forever, regardless of who's on the team. A latency-budget assertion in a load test that fails if p99 crosses your stated SLO turns "we designed for this" into "we continuously verify this." The staff-level insight is that architectural intent stated only in a document decays — new engineers don't read old ADRs, deadlines pressure shortcuts — while architectural intent encoded as a fitness function is enforced by the same CI pipeline that already gates every merge.

## Cost-awareness and build-vs-buy

Every component you design has an alternative: pay a vendor for it instead of building it. A staff engineer treats this as a live question at every layer, not a foregone conclusion in either direction. Building your own message broker, auth system, or observability stack is rarely the right call when a managed queue, an identity provider, or a hosted metrics platform does the job — the engineering time saved is usually worth far more than the subscription cost, and "not invented here" pride is not a requirement. Conversely, buying a bespoke platform for something genuinely core to your competitive differentiation, or something cheap and simple to build yourself, can be the wrong trade the other way — you end up paying recurring cost and losing control over something that would have taken a day to build.

The heuristic: build the things that are your actual product and your genuine differentiation; buy the undifferentiated heavy lifting (payments processing, email deliverability, identity federation, log aggregation) that a specialist does better and cheaper than you will, especially at your current scale. State this reasoning explicitly in the design document — "we're using a managed queue rather than self-hosting Kafka because nobody on this team needs to become a Kafka operator this year" — so the decision is visible and revisitable rather than assumed.

## The discipline of choosing simplicity, and knowing when to revisit

Every idea in this lesson points at the same conclusion from a different angle: the hardest and most senior skill in backend engineering is not knowing more patterns, it's having the judgment and the nerve to *not use* most of them on any given system. A staff engineer who has mastered queues, sagas, sharding, and event-driven architecture and then designs a plain CRUD API backed by a single Postgres database with a cache in front, because that's what the requirements call for, has exercised more judgment than one who reaches for all four patterns because they can. Complexity is not neutral — it's a liability that has to be justified by a real requirement, the same way a dependency has to be justified before you add it, the same way a microservice boundary has to be justified by one of L8's three real signals before you draw it.

> **Common misconception:** choosing the simple design means you lack the sophistication for the complex one. In a design review or interview, the reverse is true — restraint backed by a written "revisit if..." trigger reads as more senior than deploying every pattern you know, because it shows you understand complexity's cost, not just its mechanics.

This doesn't mean simplicity is a permanent commitment. The other half of the discipline is knowing the conditions under which you'd revisit a decision — which is exactly what the ADR's "revisit if..." clause and the phased-evolution plan's trigger signals are for. A staff engineer isn't someone who refuses to build a microservice, ever; they're someone who can tell you, specifically, what would need to be true before they would, and who is honest when that condition has actually arrived versus when it's just fashion or anxiety pushing for premature complexity. Holding both of these at once — bias toward the simplest design that satisfies today's real, stated requirements, and a concrete, written trigger for when to change your mind — is what the rest of this ladder was building toward.

## Prove it

Given an ambiguous prompt — "design the backend for a link shortener," "a ticket-booking system," or "a notification service at 10M users" — produce a full design document that:

- Clarifies requirements and non-functional targets explicitly, stating your assumptions where the prompt doesn't specify (traffic shape, data volume/growth, consistency needs, latency budget, failure tolerance, team size, cost).
- Does the back-of-the-envelope capacity math — rough QPS (average and peak), storage growth, bandwidth, and an order-of-magnitude cost check — and states what it tells you about what breaks first.
- Chooses and justifies the data store(s) and consistency model, tying each store choice to a specific access pattern rather than a default, and draws the transaction/consistency boundary explicitly where the design spans more than one store.
- Defines the API contract and the auth/threat posture as inputs to the design, not afterthoughts.
- Decides the sync/async split and the architectural-style split (monolith core plus any justified extractions), naming the specific real signal behind any extraction.
- Specifies the performance, reliability, and observability plan with concrete numbers — an SLO, the reliability patterns applied to each external dependency, and what gets logged/metriced/traced.
- Identifies what breaks first as the system scales and lays out the phased evolution path: trigger signal, next step, and rollback cost for each anticipated pressure point.
- Ends with an explicit paragraph naming where you deliberately chose the simpler option over the more sophisticated one, and why — the paragraph that proves you understand that restraint, not coverage, is the point.

Completing this demonstrates that you can take a business problem with no given architecture and derive one — coherently, in the right order, with every choice traceable to a stated requirement — and that you can defend not just what you built, but what you deliberately chose not to build yet.

## Check yourself

1. What seven requirements should you nail down (or state assumptions for) before proposing any architecture, and why is designing "against no numbers at all" the cardinal sin?
2. Walk the eight steps of the full-stack design method in order. Why can't step 6 (architectural style) come first?
3. What are the only three legitimate signals for extracting a service from a monolith? What do you do when someone proposes an extraction without one?
4. For a decision like picking a sharding key, how do blast radius and reversibility change how much up-front scrutiny it deserves compared to adding a cache?
5. What does an ADR capture that a fitness function can't, and vice versa?

<details><summary>Answers</summary>

1. Traffic shape (steady/spiky, read/write ratio), data volume + growth curve, consistency needs, latency budget, failure tolerance, team size/topology, and cost. Designing with no numbers builds for an imagined general case, which is usually slower and more complex than a system built for the real, specific numbers. If the prompt gives none, state assumptions explicitly and flag them.
2. API contract (L3) → data model + store selection (L4/L5) → consistency/transaction boundaries → auth + threat model (L6) → sync vs. async split (L7) → architectural style (L8) → perf/reliability/observability plan (L9) → what breaks first + phased evolution. Style can't come first because it depends on everything above it: you can't know whether the data needs to be split, or where a service seam is safe, before you know the access patterns, consistency boundaries, and latency budget.
3. Independent scaling need, independent deploy cadence, or an autonomous team boundary. Without one named specifically, the extraction is aesthetic, not architectural — keep it a module and don't pay the network's operational tax.
4. Scrutiny should scale with (cost of being wrong) × (cost of discovering it late). A cache is cheap to remove, so take it on a hunch; a sharding key is enormously expensive to undo after data diverges across shards, so it deserves more requirements-gathering, prototyping, and review, and should only be acted on once the trigger signal has fired for real.
5. An ADR captures context, options considered, and the conditions for revisiting a decision — human reasoning that prevents re-litigating arguments from scratch. A fitness function mechanically enforces an architectural property in CI (import-graph boundaries, p99 vs. SLO) forever, which matters because documented intent decays while automated checks don't. You want both: the ADR says why, the fitness function makes it stick.

</details>

## TL;DR

- Staff-level design starts from requirements — traffic shape, data volume/growth, consistency, latency budget, failure tolerance, team topology, cost — never from a technology. No numbers given? State assumptions; never design against none.
- Back-of-the-envelope estimates (QPS with a 3-10x peak factor, storage, bandwidth, dollars) exist to tell you in five minutes what breaks first — order-of-magnitude, not precision.
- Walk the stack in dependency order: API → stores → consistency boundaries → auth/threat model → sync/async → architectural style → perf/reliability/observability → phased evolution. Style comes seventh, not first.
- Pick each store by naming the query it serves; draw the transaction/eventual-consistency line on the diagram before writing code.
- Extract a service only for one of three nameable signals: independent scaling, independent deploy cadence, or team autonomy. Anything else is aesthetic.
- SLOs, reliability patterns per external dependency, and correlation ids go in the initial design doc — retrofitting them is a multi-sprint project.
- Every anticipated pressure point gets a phased-evolution entry: measurable trigger signal, concrete next step, rollback cost. Strangler-fig for replacements.
- Scrutiny scales with blast radius × irreversibility; Conway's law can be used prescriptively — shape teams to produce the boundaries you want.
- ADRs record the "revisit if..." conditions; fitness functions enforce architectural intent in CI after the document is forgotten.
- Build your differentiation, buy the undifferentiated heavy lifting — and the most senior move is choosing the plainest design that meets today's stated requirements, with a written trigger for changing your mind.
