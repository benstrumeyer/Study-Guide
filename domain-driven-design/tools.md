# Domain-Driven Design: Tools

> The staff engineer's instrument panel — the concrete techniques you reach for to find the boundaries, name the language, and prove the model before a line of code hardens around it.

DDD is a discipline, not a runtime, so its "tools" are not CLIs and profilers. They are the instruments you use to *see the domain clearly*: workshops that surface events off the experts' own account, canvases that force an aggregate's invariant into the open, maps that make coupling visible, and glossaries that keep the language from decaying. The staff move is knowing which instrument answers which question, and reaching for the cheap paper-and-sticky-note tool *before* the expensive code-and-deploy one. A boundary drawn wrong in an afternoon workshop costs an afternoon; the same boundary discovered wrong after it became three services costs a quarter.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Event storming** | "What actually happens in this business, in what order, and where do the seams fall?" | The very start — before you have contexts, when the domain is fog and you need the experts to draw it for you. |
| **Ubiquitous-language glossary** | "Does every important term have exactly one agreed meaning here?" | Continuously, but especially the moment you hear two words for one thing (or one word for two) in a meeting. |
| **Subdomain classification (core / supporting / generic)** | "Where does modeling effort actually pay off, and what should we just buy?" | Before allocating engineering time — to stop rich aggregates from landing on a notifications module. |
| **Bounded-context canvas** | "What is this context responsible for, what's its language, and how does it talk to its neighbors?" | Once candidate contexts emerge from event storming and you need to pin each one down. |
| **Context map** | "Who integrates with whom, who controls the contract, and where does translation live?" | The moment you have two or more contexts that must exchange data. |
| **Aggregate design canvas** | "What invariant does this cluster protect, and is the boundary drawn small enough?" | When turning a context's nouns into tactical building blocks — the tactical heart. |
| **Domain-event catalog** | "What facts cross our seams, and which are published contracts we can never break?" | When contexts must react to each other without binding their schedules together. |
| **The spend map** | "Are we over-investing in generic plumbing and starving the core?" | Periodically, and at any review where someone is gold-plating the wrong subdomain. |

---

## Core tools, deeply

### Event storming

**What it is.** A facilitated workshop where engineers and domain experts stand at a very long wall and stick orange notes for *domain events* — things that happened, past tense (`OrderPlaced`, `PaymentCaptured`) — along a timeline, then layer on the commands that caused them, the aggregates the commands land on, the actors, and the policies that link one event to the next command. The wall becomes a moving picture of how the business actually runs, told in the experts' own words.

**How a staff engineer actually uses it.** The tutorial framing treats event storming as a modeling exercise that outputs aggregates. In real use, you run it as a *boundary-discovery instrument and a disagreement detector*. You watch for two tells that no diagram would ever show you: the places where the timeline goes quiet because nobody in the room actually knows what happens there (that silence is either an unowned seam or a missing expert), and the moments two experts argue about the ordering or the meaning of an event (that argument is a bounded-context edge trying to surface). You are not there to be right; you are there to make the experts externalize the model they already carry and to catch the exact points where their internal models diverge.

**One power move.** When the wall gets crowded, look for the vertical lines where the *vocabulary shifts* — where "order" stops meaning a shopping cart and starts meaning a fulfillment manifest. Draw a pen line straight down the timeline there. Those vertical lines are your first, cheapest hypothesis for bounded-context boundaries, discovered from linguistic friction exactly as Rung 5 describes, and you got them for the price of a morning.

**Its blind spot.** Event storming shows you the *happy-path flow and the language*, but it systematically under-represents the hard parts: it will not tell you your delivery guarantees, your consistency windows, or whether a downstream handler is idempotent. A wall full of confident orange notes can hide the fact that two of those events race, or that one of them is a dual-write waiting to lose data. The wall is a hypothesis about structure, never a guarantee about behavior under failure.

### The ubiquitous-language glossary

**What it is.** A living list where each important term carries its one agreed meaning — the word the expert uses, which becomes the class name and the method verb in code. See [L02: ubiquitous language](./lessons/L02-ubiquitous-language.md).

**How a staff engineer actually uses it.** Juniors write a glossary once and let it rot in a wiki. The staff engineer treats it as a *drift alarm wired into the daily flow of work*. You keep it where the code lives, you review PRs against it, and when a new column called `coverage_record` shows up for a thing everyone calls a "policy," you treat that mismatch as a defect ticket, not a style nit — because the seam between the two names is precisely where the next bug will breed. The glossary is not documentation; it is a contract you actively enforce.

**One power move.** Scope the glossary *per bounded context*, never globally. The single most valuable entries are the deliberate collisions: "customer" appears in the Sales glossary and the Billing glossary with two openly different definitions and a note that they are not the same concept. That one act of writing the same word twice, on purpose, is what stops the whole team from sliding toward the canonical-model god-object.

**Its blind spot.** A glossary tells you what words *should* mean; it cannot tell you whether the running code still honors them. Language and implementation drift silently, and the glossary looks perfectly healthy right up until you grep the codebase and find three names for the agreed term still in production.

### Subdomain classification and the spend map

**What they are.** Classification sorts every area of the business into *core* (what you compete on), *supporting* (necessary, specific to you, but not a differentiator), and *generic* (everybody needs it; buy it). The spend map then assigns each area a tactical investment level — rich aggregates, a simple transaction script, or an off-the-shelf purchase. See [L08: strategic vs tactical](./lessons/L08-strategic-vs-tactical.md).

**How a staff engineer actually uses it.** This is the tool you bring to *planning and review*, not to a whiteboard alone. Its real job is to be the artifact you point at when someone is about to spend three sprints hand-crafting immaculate value objects for a PDF-export module. You use it to redirect effort toward the core domain that's currently rotting as an anemic data-bag, and to defend the decision to *not* build — to buy auth, to keep notifications a trivial CRUD script. The classification is a budgeting instrument; treat "how much rigor does this earn" as a spending decision with a fixed pot.

**One power move.** Re-run the classification whenever the business changes, because subdomains migrate. A generic subdomain that suddenly becomes how you win — a recommendation engine, a fraud model — has just become core, and the spend map is where you catch that promotion and redirect investment *before* a competitor does.

**Its blind spot.** Classification is a judgment about competitive value, and it is only as good as your read of the business strategy. It says nothing about *technical* difficulty: a generic subdomain can still be a genuine engineering hazard (billing math, timezone handling), and the map will happily tell you to under-invest in something that will hurt you.

### The context map

**What it is.** A diagram naming every pair of contexts that integrate, each edge labeled with a pattern — shared kernel, customer/supplier, conformist, anti-corruption layer, open-host/published language, or separate ways — and a direction, upstream (sets the terms) to downstream (lives with them). See [L06: context mapping](./lessons/L06-context-mapping.md).

**How a staff engineer actually uses it.** Beginners read a context map as a topology ("who calls whom"). You read it as a *power-and-cost map*: who controls each contract, and where the expensive translation work is forced to live. When you see a conformist edge into a volatile upstream you don't control, you know your team is one upstream refactor away from a fire drill, and you weigh building an anti-corruption layer to buy back your freedom. The map is how you make coupling and leverage visible enough to argue about in a room.

**One power move.** Annotate each edge with *rate of change* and *who owns the upstream*. A downstream context conformed to a fast-moving, externally-owned upstream is your highest-priority place to install an ACL — the map turns "this feels fragile" into a ranked list of where translation shells will actually pay for themselves.

**Its blind spot.** The map shows structure and direction, not *volume or latency*. Two contexts joined by a thin, well-labeled edge might be exchanging millions of events an hour under a tight consistency deadline; the pattern label says nothing about whether the seam can bear that load, and a clean-looking map can still describe a system that melts under traffic.

### The aggregate design canvas

**What it is.** A single-page template you fill in per candidate aggregate: its name and root, the one invariant it protects, its state transitions, the commands it accepts, the events it emits, and its references to *other* aggregates by identity only. See [L04: aggregates and invariants](./lessons/L04-aggregates-and-invariants.md).

**How a staff engineer actually uses it.** The canvas exists to make *one specific failure* impossible to hide: the giant aggregate. By forcing you to write down the single invariant this cluster protects, it exposes the aggregate that's protecting four unrelated rules and therefore should be four aggregates. You use it as a *smallness forcing function* — every field you're tempted to pull in gets the test "does the root's invariant actually need this to be consistent in the same transaction?" If not, it becomes an identity reference and eventual consistency across the seam.

**One power move.** Fill in the "references other aggregates by identity" row *first*, before the internals. Deciding up front that an order holds a `customerId` rather than a `Customer` immediately shrinks the boundary and surfaces exactly which consistency you're deferring to eventual — the decision that keeps writes from locking half the database.

**Its blind spot.** The canvas reasons about *one* aggregate in isolation. It cannot show you a cross-aggregate saga going wrong, an ordering hazard between two emitters, or a workflow that spans five aggregates and has no single owner. Correct-looking canvases can still compose into an incoherent process.

---

## Choosing under pressure

**The domain is fog — nobody agrees what the system even does.** Event storming, first and always. Do not draw contexts, do not write aggregates, do not open an editor. You cannot map boundaries you cannot yet see, and the experts are the only source of truth. Everything else is downstream of the wall.

**Two teams keep breaking each other on a shared "customer" (or "order," or "account").** Reach for the ubiquitous-language glossary scoped per context, then the context map. The recurring breakage is almost always a canonical-model collision — one word doing two jobs — and the fix is to name the two meanings openly and label the integration edge with an honest pattern and direction, not to unify the schema harder.

**Someone is about to gold-plate a module — or the core is rotting while plumbing shines.** The subdomain classification and spend map. This is a budgeting problem wearing an engineering costume; the tool's whole purpose is to make "this earns rich modeling, that earns a CRUD script, this we buy" a decision you can point at in review.

**A single write is locking too much and contention is climbing.** The aggregate design canvas. Contention that tracks a specific write almost always means one aggregate is too big — pulling unrelated entities into one transaction. Redraw it around its one true invariant and push the rest to identity references and eventual consistency.

---

## Setup that pays rent

The staff move in a *code* domain is "the incident is not the time to add logging." The equivalent here is: **the redraw is not the time to discover you had no way to see the boundary drifting.** You instrument the *practice* the same way you'd instrument a service — before you need it.

- **Wire the glossary into the code review path, not a wiki.** Put the ubiquitous language where PRs can be checked against it, so a new name for an agreed term gets caught at review as a defect. A glossary nobody reviews against is a glossary that's already lying to you. This is your single cheapest early-warning system for linguistic drift.

- **Give every published integration event an explicit, versioned contract from day one.** The moment an event crosses a context boundary it stops being cheap-to-change and becomes a promise (Rung 7). If you don't pin down its schema and versioning discipline *before* three teams depend on it, you'll be forced to break a contract during the exact incident where you can least afford to. Treat the domain-event catalog as a registry of promises, and mark which events are internal (free to change) versus published (frozen).

- **Record the context map as a checked-in artifact, and put a date on every boundary.** Boundaries are hypotheses to validate against real change, not commandments. If the map lives only in someone's head, you can't tell an intentional boundary from an accident, and you can't see a context quietly fusing with its neighbor until it's already one tangled module. A dated, versioned map lets you diff reality against intent.

- **Instrument the seams for cross-boundary breakage before you split anything.** Conway's Law (Rung 9) guarantees that a context owned by two teams will fracture and two contexts owned by one team will fuse. If you're heading toward a service or micro-frontend decomposition, stand up the ability to *measure* cross-context change coupling first — how often a change to context A forces a synchronized change to context B. That number is the difference between a real boundary and "distributed folder structure," and you want it in hand *before* you pay the network tax, not after.

- **Capture the spend map's rationale, not just its verdict.** Write the one-line justification for every core/supporting/generic call. When a subdomain's competitive value shifts and someone asks "why is this a CRUD script?", the recorded reasoning is what lets you re-classify deliberately instead of re-litigating from scratch.

---

## See also

- [Concepts ladder](./concepts.md) — the ten-rung route these instruments serve.
- [Debugging at staff level](./debug.md) — what to do when the model itself is going wrong.
- [Dictionary](./dictionary.md) — every term, defined once.
- [Event-driven architecture](../event-driven-architecture/_index.md) — the mechanics behind the domain-event catalog and its seams.
- [Microservices](../microservices/_index.md) — where context boundaries do or don't become service boundaries.
- [Design docs & ADRs](../design-docs-adrs/_index.md) — where a context map and its rationale get written down and defended.
