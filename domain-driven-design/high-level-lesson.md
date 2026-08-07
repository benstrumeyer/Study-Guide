# Domain-Driven Design & Bounded Contexts — A Complete Mini-Course

Domain-Driven Design (DDD) is a way of building software where the code's structure mirrors the structure of the business it serves, instead of mirroring technical layers (controllers/services/repositories) or a database schema. Its central bet: when the code is organized around the *domain* — the real problem being solved (lending money, routing shipments, adjudicating claims) — a business change tends to become a localized code change. When it isn't, one business change ripples through five unrelated files that were never designed to flex there.

By the end of level 10 you'll be able to: take a whole business, split it into subdomains ranked by competitive value, draw the semantic boundaries (bounded contexts) where the same word legitimately means different things, map how those contexts integrate and who has the power in each relationship, decide per-context how much tactical rigor (rich domain models vs. simple scripts vs. buying off the shelf) is warranted, design event flows that let contexts collaborate without fusing, and defend the whole design — including admitting when a simple CRUD app beats DDD entirely.

The ten levels build strictly on each other. Levels 1–4 are tactical foundations happening *inside* one model (what is a model, what vocabulary describes it, what are its two kinds of objects, how do you draw consistency boundaries around business rules). Levels 5–7 are strategic: where does one model end and another begin, how do separate models talk, how do they talk without becoming synchronously glued together. Levels 8–10 are judgment: where to spend effort, how org structure interacts with all of this, and how to compose everything into one coherent, defensible architecture.

## How to use this lesson

Read it top to bottom once for the full arc, then use it as a reference during conversation — ask to go deeper on any level's concepts, request worked examples for your own domain, or ask to be quizzed against the rubric capability at each level. Every term is defined in the Glossary at the end; if a word is unfamiliar mid-lesson, it's there.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Organize code around the business domain, not technical layers; classify subdomains as core/supporting/generic |
| 2 | Beginner | Build a ubiquitous language — one rigorous shared vocabulary between devs and domain experts, in the code itself |
| 3 | Novice | Classify domain nouns as entities (identity-tracked) vs. value objects (attribute-defined); make value objects immutable and self-validating |
| 4 | Novice | Draw small aggregates around real invariants, with one root as sole entry point, referencing other aggregates by identity |
| 5 | Intermediate | Draw bounded contexts — semantic boundaries where one model and language are authoritative, justified by linguistic friction, ownership, or rate of change |
| 6 | Intermediate | Map integration relationships between contexts (shared kernel, customer/supplier, conformist, ACL, open-host/published language, separate ways) with upstream/downstream direction |
| 7 | Advanced | Design domain/integration events that let contexts react without synchronous coupling; handle duplicate delivery, ordering, and the dual-write problem via the outbox pattern |
| 8 | Advanced | Allocate modeling effort correctly: strategic (subdomains, contexts, maps, teams) vs. tactical (entities, value objects, aggregates); discover boundaries via event storming |
| 9 | Expert | Apply Conway's Law prescriptively — align context ownership with team boundaries; sequence a real monolith decomposition and spot fake "distributed folder structure" splits |
| 10 | Master | Compose subdomain classification, context map, team assignment, tactical investment, and event flows into one coherent, defensible domain architecture — including knowing when DDD isn't worth it |

---

## Level 1 — The Model Is the Point

**Capability:** Explain that DDD organizes software around the business domain rather than technical layers, and that the payoff is being able to change one part of the business without breaking five others.

**Concepts in this cluster:** domain vs. model, the technical-layer trap, the payoff of localized change, the anemic-vs-rich domain model spectrum, subdomain classification (core/supporting/generic).

### Teaching

A **domain** is the problem space — the real-world activity software supports (lending, shipping, claims). It exists whether or not anyone writes code for it. A **model** is the deliberately simplified picture of that domain the code embodies: a purpose-built selection of concepts, rules, and relationships, never the whole truth. Think of a subway map versus a satellite photo — the subway map is useful *because* it discards the streets. A model is designed, not discovered; it's a hypothesis about what the domain requires, and different teams modeling the same domain legitimately produce different models.

The **technical-layer trap** is organizing code by `controllers/`, `services/`, `repositories/` and letting business logic smear across all of them. A `UserService` handles registration, billing, and permissions; nobody can point to where "the rule that premium subscribers get a 48-hour cancellation window" lives. That's the **translation tax** being paid in bugs and onboarding time. DDD flips the question from "which service handles this HTTP request?" to "what domain concept does this belong to, and what are its rules?"

The concrete **payoff** is localized change. Add annual billing to a technically-layered system and you touch the UI, request handler, user service, subscription service, billing service, invoice service, email service, and reporting queries — eight seams, eight chances for a bug. If "billing cycle" is a first-class model concept, it has one home, and downstream consumers (invoices, emails, reports) consume its output rather than recalculating it.

This is a spectrum, not a binary. An **anemic domain model** has objects that are pure data bags (fields, getters, setters) with all behavior in service classes — common, easy to map to a schema, but business rules have no home and scatter. A **rich domain model** has objects that carry their own behavior (an `Order` that knows how to apply a discount). Neither extreme is universally right — richness should be proportional to a concept's complexity and importance, not applied uniformly everywhere.

The highest-leverage early decision is **subdomain classification**. A **core domain** is what the company actually competes on — usually smaller than expected, where deep modeling investment (careful naming, expert collaboration, rich models) pays off directly. A **supporting subdomain** is necessary and custom but not differentiating (a notification system with business-specific triggers but no one picks you for your emails) — invest enough to work correctly, no more. A **generic subdomain** is a necessary, totally undifferentiated capability (auth, PDF generation, email delivery) — buy it or keep it trivial; treating it like core wastes effort that should go to the core. This classification tells you, area by area, how much rigor is warranted — a question levels 8 and 10 return to at full strength.

DDD is not a framework, not a folder layout, not a mandate to use every pattern everywhere, and not a one-time activity — the model should evolve as understanding evolves.

**Prove it:** A half-page naming a real system's domain in plain English, sketching 5–8 model concepts in the domain expert's vocabulary, and classifying each major area as core/supporting/generic with a one-sentence justification for each.

---

## Level 2 — Ubiquitous Language

**Capability:** Build and enforce one rigorous shared vocabulary between developers and domain experts, harvested from conversation, that appears in the code itself.

**Concepts in this cluster:** ubiquitous language, translation tax, overloaded terms, harvesting vs. inventing vocabulary, the code-conversation loop, decay signals, the local-to-a-context caveat.

### Teaching

A **ubiquitous language** is a single vocabulary where every domain concept has exactly one name, that name is chosen by listening to domain experts (not invented by developers), and it appears identically everywhere — conversation, whiteboards, class names, method names, event names, API fields, database columns. The word "ubiquitous" is load-bearing: not "mostly consistent," but *everywhere*.

Without it you pay the **translation tax**: a PM says "policy," the schema says `coverage_record`, the API says `PlanItem`. Every conversation, bug report, and onboarding requires a silent mental currency exchange, and defects breed exactly in those seams.

The language is **harvested, not invented**. Developers are good at naming things in code, bad at naming things in an unfamiliar business domain. Get into a room with a domain expert, listen to the terms they actually use, and when they correct you ("that's not a *claim*, that's a *notice of loss*") capture the distinction precisely.

The hardest and most valuable move is resolving **overloaded terms** — one word carrying multiple genuinely distinct meanings. "Shipment" might mean the physical box (warehouse), the legal consignment (compliance), or the tracking record (support) — three different lifecycles hiding behind one noun. Walk through concrete scenarios where the meanings diverge and let the expert's own vocabulary surface the split (Consignment / Fulfillment / TrackingRecord).

The **code-conversation loop** means the language is a live agreement, not a document written once. When code says `Policy` and Jira tickets start saying "product" because a new PM came from elsewhere, that drift is a defect, not a cosmetic mismatch — fix the naming or update the model, don't let it silently diverge.

Two **decay signals** to listen for in any planning meeting: two people using two different words for one thing (silent translation happening in everyone's head), or one word covering two things nobody has noticed are different (worse, because it's invisible and the conflated code will have edge-case bugs). A healthy team interrupts and disambiguates on the spot.

The crucial caveat, foreshadowing level 5: ubiquitous language is valid **within one bounded context**. "Customer" can and should mean something different in Sales versus Billing — forcing one universal definition across the whole company is its own kind of damage. The language is a local agreement, not a company-wide dictionary.

**Prove it:** A 10–15 term glossary harvested from a real or realistic domain-expert conversation, each term with its one agreed meaning, with at least two entries showing an overloaded word resolved into sharper distinct terms.

---

## Level 3 — Entities, Value Objects, and Identity

**Capability:** Classify every domain noun as an entity or a value object, and model value objects as immutable and self-validating.

**Concepts in this cluster:** entity, value object, identity, the "does it matter that it's THIS one" question, aliasing bugs, accidental lifecycle complexity, immutability, self-validation, primitive obsession, the entity/value-object spectrum.

### Teaching

An **entity** is a domain object with a continuous thread of **identity** that survives attribute changes — a customer who changes their address is still that customer. Identity is typically a stable ID assigned at creation. Three consequences follow: entities are **mutable** (designed to absorb lifecycle changes), compared **by identity** (same ID = same entity, even if every other field matches or differs), and have a **lifecycle** (created, updated, sometimes archived).

A **value object** is defined wholly by its attributes, with no meaningful identity — a $10 bill is interchangeable with any other $10 bill. Consequences: value objects should be **immutable** (an "update" produces a new instance, never mutates in place), carry their own invariants via **self-validation** (a constructor that refuses an end-date before a start-date makes an invalid `DateRange` structurally impossible to create), and are compared **by value** (attribute-by-attribute equality, no ID lookup).

The classification question that cuts through ambiguity: *does it matter that it's THIS one specifically, or just what it holds?* "This specific customer" → entity. "Fifty dollars, don't care which fifty dollars" → value object.

Getting this wrong produces two distinct bug categories. **Aliasing** happens when something that should be an immutable value object is instead a shared mutable object — a `ShippingLabel` holds a reference to a customer's mutable `address` object; the customer updates their address; the label silently reflects the change and the package ships to the wrong place. Immutability eliminates this by forcing copies instead of shared references. **Accidental lifecycle complexity** happens the other way: giving something an ID and a repository "because it might be useful" when the domain never asked for identity — now you're answering invented questions like "does updating an address create a new row or update the existing one?"

**Self-validation** collapses scattered defensive checks (`if (end <= start) throw...` repeated in three services) into one place: the constructor. Every downstream consumer of a `DateRange` can trust it's valid without re-checking.

**Primitive obsession** is the most common failure mode: reaching for a raw `number` or `string` where a value object belongs — a bare `price: number` that can't distinguish a percentage discount from a flat one, an unvalidated email string flowing through five layers. Extracting a value object is cheap; the benefit (centralized invariants, domain-specific equality, richer type signatures) compounds across the whole codebase. Extract one for any concept with a structural invariant, domain-specific equality, or shared behavior.

The classification isn't fixed to the real-world concept — it's fixed to the *model's purpose*. An `Address` is a value object in most e-commerce systems but an entity in a real-estate system tracking a specific property's history. A `Seat` is an entity to an airline (seat 14A, occupied, boarding-pass-linked) but might be a value object in a maintenance-crew inventory view. The same object, different models, different classifications — evidence the model is doing its job, not a contradiction.

**Prove it:** A classification table of every glossary noun as entity or value object with one-line justifications, plus one fully specified value object (attributes, the invariant its constructor enforces, and why equality is by value, not identity).

---

## Level 4 — Aggregates and Invariants

**Capability:** Draw small aggregate boundaries around real business invariants, with one root as the only legal entry point, referencing other aggregates by identity and accepting eventual consistency between them.

**Concepts in this cluster:** aggregate, aggregate root, invariant, consistency boundary, the cardinal rule (design small), reference-by-identity, eventual consistency, consistency-now vs. consistency-soon, repository.

### Teaching

An **aggregate** is a cluster of entities and value objects treated as a single transactional unit for enforcing one **invariant** — a rule that must *always* hold, like "an order's total must equal the sum of its line items." The **aggregate root** is the single entity through which all external access flows; nothing outside the cluster holds a direct reference to its interior. Because the root is the only gate, it can check every proposed change against the invariant before applying it, atomically, in one transaction.

The **consistency boundary** is exactly the aggregate: inside it, changes happen together in one transaction; outside it, consistency is only eventual. The cardinal rule — the single most important and most-ignored piece of tactical advice — is **design aggregates small**. The natural instinct is to cluster everything that "seems related" (customer + all their orders + all line items + payments), but that means every write locks the whole cluster, causing contention, deadlocks, and timeouts. Ask: what specific invariant requires these objects to be consistent *at the same moment*? If you can't name one, they don't belong in the same aggregate.

Cross-aggregate references should be **by identity, not object pointer** — an `Order` holds a `customerId: CustomerId`, not a `Customer` object. This keeps the boundary honest, avoids accidentally expanding the transaction scope, and prevents "loading the world" (eager-loading an entire referenced aggregate graph just to touch one field).

Because aggregates are small, rules spanning two aggregates (e.g., "placing an order must decrement inventory") cannot be enforced atomically without merging them — which you don't want. You accept **eventual consistency**: one transaction changes one aggregate, and a domain event (level 7) updates the other aggregate afterward, in its own transaction, on its own time. The rule of thumb: *one transaction modifies one aggregate*; if you're writing a transaction touching two aggregate roots, you've either found a missing invariant (merge them) or an unacknowledged eventual-consistency seam (make it explicit).

Deciding **consistency-now vs. consistency-soon** per rule is a business decision, not a technical one: ask whether a brief window where the rule doesn't hold is catastrophic or tolerable. "Order total must match line items right now" is a now-rule (inside the aggregate). "Send a confirmation email" is naturally eventual (nobody expects it inside the same transaction).

A **repository** loads and persists whole aggregates by root identity, speaking the domain's language rather than SQL. Each aggregate root gets exactly one repository; you never partially load an aggregate, because a partial load can't safely check its own invariants. Repositories stay thin — persistence only, no business-rule decisions (that's the root's job).

**Prove it:** For a domain with at least three interacting rules, propose aggregate boundaries: each aggregate and its root, the one invariant each protects, a place where you reference another aggregate by identity, and one deliberately-accepted eventual-consistency boundary with a safety justification.

---

## Level 5 — The Bounded Context

**Capability:** Draw explicit semantic boundaries — bounded contexts — within which one model and language are authoritative, justified by linguistic friction, team ownership, or rate of change.

**Concepts in this cluster:** bounded context, the canonical-model trap (god-object), semantic boundary vs. deployment boundary, the three signals (linguistic friction, ownership, rate of change), the central trade of contexts, modular monolith vs. distributed monolith.

### Teaching

A **bounded context** is an explicit boundary within which a single model and its ubiquitous language are consistent and authoritative — and outside of which they simply don't apply. The insight: the same word, like "bank" to a fisherman, a pilot, and a teller, means genuinely different things depending on who's using it, and none of them are wrong. In a growing company, "customer" is a lead-with-pipeline-stage to Sales, a payment-method-with-subscription to Billing, and a ticket-history-with-entitlement to Support. These aren't three views of one true customer — they're three different concepts sharing an English word.

The tempting alternative is the **canonical model** (god-object): one universal "Customer" schema that every team adds fields to until it has sixty mostly-null columns, and every team's migration requires coordinating with every other team. It couples everyone to everyone and serves no one particularly well. The bounded context is the cure: several smaller models, each exactly right for its own context, with **deliberate duplication** of the shared concept accepted as the price of independent evolution.

Critically, a bounded context is a **semantic boundary first, a deployment boundary second** (or never). It can be a cleanly separated module inside a monolith long before — or instead of — becoming a separate service. The value is isolation of *meaning*, not isolation of *deployment*. Extracting to a service along a real semantic seam is clean; trying to microservice-ify before real boundaries exist produces a **distributed monolith** — physically separate services still tightly coupled through a shared model, paying all the operational cost of distribution with none of the benefit.

Three signals tell you where to draw the line, and they usually arrive together: **linguistic friction** (the same term meaning different things, felt as the need to disambiguate mid-meeting), **team ownership** (a genuinely separate team already owns this piece — Conway's Law, previewed here and expanded at level 9), and **rate of change** (fast-moving sales strategy vs. stable billing logic shouldn't share a model, or the fast part constantly disturbs the stable part).

The **trade, stated plainly**: what you buy is that each context evolves its model independently — Billing adds a payment provider without touching Sales. What you pay is that the shared concept now exists in several places and must be translated at every seam; when the fundamental notion of "customer" changes (a merger, say), you change it in three places, not one. This is a real, deliberate exchange, not a free lunch — and a two-person startup with no linguistic friction should usually *not* pay it yet.

Entities, value objects, and aggregates (levels 3–4) are always defined **inside** a context — there's no global answer to whether "customer" is an entity or value object; it depends which context you're standing in.

**Prove it:** For a domain where a core noun (customer, product, account, order) means different things to different parts of the business, propose 3–5 bounded contexts: name each, give its local definition of the shared noun, and justify the boundary from linguistic friction, ownership, or rate of change.

---

## Level 6 — Context Mapping & Integration Patterns

**Capability:** Draw a context map naming every integration edge between bounded contexts, with a standard pattern and an upstream/downstream direction.

**Concepts in this cluster:** context map, upstream/downstream, shared kernel, customer/supplier, conformist, anti-corruption layer (ACL), open-host service + published language, separate ways, the conformist-vs-ACL trade.

### Teaching

Once you have multiple contexts, the real pain and value live at the seams. A **context map** names every pair of contexts that integrate and labels the relationship with a pattern and a **direction**: **upstream** sets the terms, **downstream** lives with them. Practically: whichever team can make a breaking change without asking permission is upstream. This is an organizational relationship, not a technical one — the arrow points in the direction of dependency and control, not necessarily the direction data flows.

The pattern catalogue:

- **Shared kernel** — two teams jointly own a small, explicitly-scoped model (a `Money` type, a shared `OrderId`). High coupling, requires continuous coordination. Justified only when the shared piece is small and genuinely inseparable; it tends to grow toward a god-object unless its scope is written down and defended at every proposed addition.
- **Customer/supplier** — downstream has real negotiating power over upstream's roadmap (can file requests, block releases). Requires an active process maintaining that voice, or it silently slides into conformist.
- **Conformist** — downstream accepts upstream's model wholesale, no translation. Rational when upstream is external and uncontrollable, its model is a reasonable fit, and building a translation layer costs more than the coupling. The hidden cost is invisible: every upstream change becomes your change, and it's dangerous in your *core* domain.
- **Anti-corruption layer (ACL)** — downstream builds an explicit translation shell converting the upstream's alien/legacy model into its own clean concepts at the boundary, never letting the foreign vocabulary leak further in. Worth its real cost (code you write and maintain) precisely when the upstream is alien, legacy, or third-party, you don't control it, and it's touching your core domain.
- **Open-host service + published language** — upstream with many consumers exposes one stable, versioned, documented protocol instead of negotiating bespoke integrations per consumer. Only valuable if the published language is *actually* stable and versioned — otherwise it's just an undocumented API with marketing.
- **Separate ways** — two contexts deliberately decide not to integrate at all. Underused; ask "if these never talked, what would actually break?" — if the answer is "not much," this is the right, legitimate choice.

The **conformist-vs-ACL** decision is the one that recurs most. Conformist bets the upstream model stays compatible; you pay nothing today, betting future pain will be small. ACL bets the model is or will become incompatible; you pay now (translation code) to stay free later. Decisive factors: do you control the upstream? Is its model well-designed or a decades-old accretion? Is this your core domain (coupling your differentiation to someone else's model is high-risk)? How often does the upstream break compatibility?

Reading a map well means asking two questions per edge: who controls the contract, and where does the expensive translation actually live (explicit and localized in an ACL, implicit and scattered in a conformist relationship, or pushed onto the upstream in an open-host design)?

**Prove it:** Draw a context map for a system with 4+ contexts: every edge labeled with pattern and upstream/downstream direction, plus a paragraph justifying whether an ACL is or isn't worth its cost on one specific edge.

---

## Level 7 — Domain Events & Decoupling the Seams

**Capability:** Design event-driven interactions across contexts that respect aggregate boundaries, with idempotent handlers and the outbox pattern solving the dual-write problem.

**Concepts in this cluster:** domain event, integration event, past-tense naming, duplicate delivery, idempotency, ordering, the dual-write problem, outbox pattern, sync vs. async tradeoff, event-driven theater.

### Teaching

A **domain event** is a record that something meaningful happened, named in the past tense as an accomplished fact — `OrderPlaced`, `PaymentCaptured`, `ShipmentDispatched` — not a command like `PlaceOrder` that can be refused. **Past-tense naming** enforces real discipline: it forces the emitting context to acknowledge the thing already happened and that any number of parties may react in any number of ways, none of which the emitter needs to know about. A lean payload carries just enough — the aggregate's identity, a timestamp, whatever attributes downstream needs — not a full serialized dump.

Inside one context, a domain event can be renamed or reshaped freely; the moment it crosses a context boundary it becomes an **integration event** — a versioned, published contract you cannot break casually. Treat its schema with the same stability discipline as a public API: additive changes (new optional fields) are safe; non-additive changes need a version bump (`OrderPlaced.v2`), a transition period, and a sunset plan.

Events respect **aggregate boundaries**: one transaction mutates one aggregate and, in that same transaction, records that the event occurred; downstream contexts react eventually, in their own transactions — the concrete inter-context manifestation of the eventual consistency introduced at level 4. If the emitting context actually needs to know whether a downstream operation succeeded before proceeding, that's a signal the interaction is synchronous at heart — use a direct call, not an event. Forcing everything into events because it "feels modern" is a design mistake, not a virtue.

Three hard, honest problems come with asynchronous events. **Duplicate delivery**: most brokers guarantee at-least-once delivery, meaning the same event can arrive twice (network blips, broker restarts, consumer crash-restarts). Handlers must be **idempotent** — processing the event twice produces the same outcome as once — via a processed-event-ID dedupe table or a naturally idempotent mutation (upsert, state-machine no-op). **Ordering**: some brokers don't guarantee cross-partition order, so a `ShipmentDispatched` might arrive before its preceding `OrderPlaced`; design handlers to converge correctly regardless of arrival order, or pick a broker configuration that guarantees the order you need. The **dual-write problem**: writing to your database and publishing to a broker are two separate operations; if one succeeds and the other fails, state and event log silently diverge.

The **outbox pattern** eliminates the dual-write problem structurally: write the event into an outbox table in the *same database transaction* as the state change (atomic by construction), then have a separate relay process read the outbox and publish to the broker asynchronously, retrying on failure. This makes delivery at-least-once by nature — which is why idempotent handlers aren't optional, they're the unavoidable price of reliable delivery without distributed transactions.

Choosing **synchronous vs. asynchronous** per interaction is a judgment call, not a style default: does the caller need the result before proceeding (favor sync)? Can the business tolerate the intermediate inconsistency async implies (if not, sync or a saga with compensation is required)?

**Event-driven theater** is the antipattern of putting a queue between two services that remain tightly coupled anyway — the producer blocks waiting for a reply, or a business invariant forces synchronous-equivalent behavior. You've added latency and operational complexity and removed zero coupling. A queue is not automatically decoupling; true decoupling means the emitting context genuinely doesn't care what happens downstream.

**Prove it:** Design an event-driven interaction across two contexts: the event named in past tense with a stable payload contract, the aggregate that emits it in one transaction, an idempotent downstream handler under duplicate delivery, and the dual-write risk addressed by the outbox pattern.

---

## Level 8 — Strategic vs. Tactical, and Where to Spend

**Capability:** Allocate DDD's two toolkits correctly — spend tactical rigor where subdomain classification says it pays off, and discover boundaries collaboratively rather than guessing alone.

**Concepts in this cluster:** strategic DDD, tactical DDD, the seductiveness of tactical patterns, investment levels (rich model / transaction script / buy), anemic model as smell vs. acceptable choice, event storming, modeling-as-hypothesis, the spend map.

### Teaching

DDD splits into two halves. **Strategic DDD** answers "what is the shape of the whole domain?" — subdomain classification, bounded contexts, the context map, team alignment. It produces organizational decisions, not classes. **Tactical DDD** answers "given we're inside this context, what shapes do we use?" — entities, value objects, aggregates, repositories, domain events (levels 3–7). Strategic decisions tell you *where* to apply tactical rigor and at what intensity; tactical patterns are the payoff once you're in the right place.

Tactical patterns are **seductive** because they're learnable in a day and demonstrable in an hour — "here's a `Money` value object, immutable, compared by value" gets an instant nod. Strategic questions ("is this core or supporting?") require a business conversation with no clean answer today, so effort drifts to where it's easiest to produce something concrete, which is exactly backwards: a team spends two weeks perfecting a `UserProfile` aggregate (near-generic) while the actual pricing engine — the thing the company competes on — stays procedural spaghetti because nobody drew a boundary around it.

**Investment levels are a dial, not a switch, per context**: **rich model** (full tactical machinery: careful language, aggregates around real invariants, value objects, domain events) for the core domain and any context with genuinely gnarly invariants; **transaction script** (a clean procedural handler, no rich model) — a legitimate, cheaper, non-failure choice for simple supporting subdomains; **buy** (SaaS, library, purchased service, wrapped behind an ACL) for generic subdomains. The investment level can and should migrate as classification migrates — a subdomain that becomes a competitive differentiator should graduate from transaction-script to rich model.

The **anemic domain model** (objects with data but no behavior, logic spilled into services) is a genuine smell in the core domain — rules float free of the concepts they govern, and you have to grep across services hoping to find every place a rule is enforced. But in a genuinely trivial supporting subdomain (simple notification preferences, pure CRUD), anemia is a deliberate, correct match of complexity to solution, not a shortcut you "haven't gotten around to fixing." The diagnostic: are there invariants here that can be violated? If yes, protect them with a rich model. If it's genuinely CRUD with no rules beyond "the data must be valid," anemia is fine.

**Event storming** is the most reliable collaborative way to surface strategic shape: engineers and domain experts at a wall (physical or virtual), writing past-tense domain events on sticky notes in rough temporal order, then working outward to commands, aggregates, and — crucially — the places where the language fractures or two teams have been describing overlapping territory in incompatible terms. Those frictions are candidate context boundaries surfacing from the experts' own account of the business, not guessed at alone.

Boundaries and classifications discovered this way are **hypotheses, not commandments** (**modeling-as-hypothesis**). A boundary between Pricing and Catalog is a bet that changes to one won't require touching the other; if six months later every pricing change still touches the catalog, the boundary was wrong, or the coupling you thought you broke persists in a different form — redraw it.

All of this strategic work should produce a **spend map**: every subdomain/context, its classification, its target investment level, its *current* code state, and every mismatch flagged (over-invested generic subdomains, under-invested anemic core domains, hand-rolled things that should be bought). The mismatches, not the map itself, are where the real prioritized action lives.

**Prove it:** For a system of your choice, produce a spend map — every subdomain/context classified core/supporting/generic, an assigned tactical investment level with a one-line justification, and any place the current code over- or under-invests relative to your map flagged explicitly.

---

## Level 9 — Conway, Team Topology, and Evolving Boundaries

**Capability:** Apply Conway's Law prescriptively — align context ownership with team boundaries — and sequence a real service/micro-frontend decomposition, distinguishing genuine seams from "distributed folder structure."

**Concepts in this cluster:** Conway's Law, the inverse Conway maneuver, the two corollaries (context with two owners fractures; two contexts with one owner fuse), one-team-one-context heuristic, the four properties of a real split, distributed folder structure / distributed monolith, sequencing a decomposition (map → assign → ACL → database → redraw), modular monolith.

### Teaching

**Conway's Law**: an organization produces software whose structure mirrors its communication structure — not a failure mode, a description of physics. If you design a system structure that doesn't match your communication structure, the mismatch resolves itself, and it resolves toward the org, not toward the diagram: developers add integration points where they naturally talk and let interfaces fray where they don't, because a developer can only keep code coherent to the extent they understand its neighbors.

Used prescriptively — the **inverse Conway maneuver** — you deliberately design team ownership to *produce* the architecture you want. Want a clean boundary between two contexts? Put two separate teams on either side; the interface stays clean because there's no casual "let me just reach over here" coupling. Want two things to stay one coherent context? Put one team on both; they'll keep it coherent because they understand it whole.

Two **corollaries** follow directly, and both are predictions, not moral judgments: **a context owned by two teams will fracture** along the team seam (inconsistent naming, implicit undeclared coupling at the handoff, deployments needing cross-team coordination) — the fix is to draw the context boundary at the actual team seam and put a real integration contract on it, not to demand better cross-team process. **Two contexts owned by one team will fuse** — the boundary blurs because the team has no incentive to pay formal-interface overhead against itself, and there's no Conway pressure maintaining the seam.

The default heuristic: **one team, one context.** Deviations (a small startup team owning several contexts in a modular monolith, a platform team spanning several generic subdomains) are legitimate but should be deliberate, known-cost exceptions, not accidents.

When you do decompose a monolith into services (or a frontend into micro-frontends), the **bounded context is the correct unit** to split along — not layers, not data entities, not team headcount — because a real context has four properties that make a good service boundary: an independent model, an independent language, low cross-seam coupling (only through published interfaces, no shared object graphs or databases), and independent deployability. Get all four and the split is a real improvement; get none and you have **distributed folder structure** / a **distributed monolith** — physically separated, network-latent, operationally taxed, but keeping every bit of the original coupling because the seam wasn't real.

**Sequencing a real decomposition**: (1) map contexts from domain analysis first, before touching the existing monolith's folder structure — don't map the existing coupling and call it the architecture; (2) assign ownership, flagging any context with ambiguous or split ownership as high-risk; (3) pick the first extraction candidate by high cohesion (narrow outbound coupling, nothing else notices much if it's pulled out) and clear single-team ownership — not by "most important" or "hardest"; (4) stand up a **transitional anti-corruption layer inside the monolith before splitting anything** — it forces you to discover all the real coupling while it's still cheap to fix, and becomes the over-the-wire boundary later with no code change to the extracted context; (5) split the shared database *last and carefully* — own the tables (only this context writes), then own the schema, then own the deployment, a multi-sprint process, not a single migration; (6) recognize and **redraw wrong boundaries while still in the monolith** — vastly cheaper than after extraction into separate services with separate databases and teams.

The **modular monolith** — one deployable, cleanly separated into modules along real bounded-context lines with enforced no-cross-module-database-reads rules — is not merely a waypoint to microservices. For many systems at many stages, it is the correct, final destination: all the semantic isolation, none of the distribution tax, until a concrete operational need (independent scaling, genuine deployment-cadence conflict, security isolation) justifies paying that tax.

**Prove it:** A monolith decomposition plan: bounded contexts identified and assigned to teams, the first extraction candidate justified from coupling and ownership, the anti-corruption layer protecting it during transition, and one tempting split explicitly named as "distributed folder structure" with the reason it isn't a real boundary.

---

## Level 10 — Composing the Whole Domain Architecture

**Capability:** Compose subdomain classification, bounded contexts, team assignment, integration patterns, tactical investment, and event flows into one coherent architecture — and defend it, including knowing when it isn't worth doing at all.

**Concepts in this cluster:** the six composition layers, coherence as the test of mastery, sequencing/reversibility, the central tradeoff stated plainly, when the trade isn't worth it (steelmanning CRUD), when it is worth it, observable redraw triggers, leading the effort.

### Teaching

Rung 10 is not a new pattern — it's the discipline of composing everything below into a system where locally correct decisions don't add up to a global problem, like an orchestra where every section plays flawlessly but in different keys. The composition happens in six interlocking layers: (1) **partition into subdomains** by competitive value — an honest business read, not a technical judgment; (2) **draw contexts and the context map** — note subdomains and contexts aren't the same thing; a core subdomain might have multiple contexts, a generic one might have none (just a purchased tool); (3) **assign contexts to teams**, using Conway's Law prescriptively, planning team splits and context splits together; (4) **choose an integration pattern per seam** based on the actual power relationship and upstream-model quality, never as a style preference; (5) **set tactical rigor per context** — the core domain and gnarly invariants earn rich models, generic subdomains earn a library call; (6) **design the event flows** — who publishes, who subscribes, what version contract, where the outbox and idempotency requirements sit.

**Coherence** is the observable test of mastery, with four sub-properties: boundaries fall where the business genuinely flexes (if two contexts always change together, they were probably split prematurely); seams sit where coupling is genuinely low (an integration event carrying fifty internal-upstream fields is a tunnel, not a seam); no locally clever decision creates a global problem (the classic failure: a "convenient" shared library re-encodes one true Customer that every team pulls in, quietly recreating the canonical-model trap that DDD was supposed to prevent); and every decision traces to an explicit, statable tradeoff.

Not all decisions are equally reversible, so **sequence by reversibility**: settle the least-reversible, most-depended-upon decisions first and with the most rigor — external-facing published languages (a public contract, expensive to change even with versioning), core-domain context boundaries many other contexts integrate against, and team-ownership boundaries (organizationally expensive to redo). More reversible decisions — tactical choices inside one context, integration patterns between two in-house teams with versioned contracts, gray-area subdomain classification — can be refined continuously; start modest and upgrade if warranted.

The **central tradeoff, stated plainly and out loud**: DDD buys the ability to change one domain area without breaking five others. It's paid for with (a) real upfront modeling cost — discovery workshops, ubiquitous-language negotiation, context-map drawing, measured in weeks not hours; (b) **deliberate duplication** — the same real concept modeled differently on purpose in different contexts, which must be written, maintained, and translated; (c) **translation layers at every seam**, an ongoing maintenance cost. None of these are implementation bugs to be optimized away — they are the structural price of the benefit, and when a stakeholder asks "why do we have two Customer models," the correct answer names the actual business reason, not "because of DDD."

**When the trade is not worth it** — steelman this honestly: a single team, one product, low rate of change in business rules, no alien legacy integrations, early-stage discovery-matters-more-than-protection. A five-person startup should build a clean, well-factored CRUD app, name things carefully, keep domain logic out of HTTP handlers, and watch for the signals that boundaries are needed later. Applying DDD because it's intellectually satisfying, not because the problem calls for it, is the failure mode to avoid.

**When it is worth it**: warring definitions of a shared concept across teams that are all fighting over the same table; multiple teams routinely blocking each other because the code is entangled; sustained high-velocity change specifically in the core domain; unavoidable integration with an alien legacy or third-party model; regulatory/compliance-mandated separation.

Because boundaries are **hypotheses, not permanent fixtures**, watch for **observable redraw triggers**: recurring cross-team breakage at the same seam; linguistic drift inside a context (two terms for one thing, or vice versa, emerging where there weren't before); a generic or supporting subdomain quietly becoming a genuine competitive differentiator; a shared kernel creeping toward a canonical model as "convenient" additions accumulate. Each should be specific and testable, not vague — and reviewed on a real cadence.

**Leading the effort** is collaborative by necessity — event storming, engineers and domain experts at one wall — and the architect's job is to hold the whole picture: track global coherence while each team advocates locally, steelman dissent (a team resisting a boundary often knows an operational reality the map doesn't yet reflect), separate genuine disagreement from mere implementation-convenience preference, and never leave a room having agreed to a boundary without naming its duplication and translation cost out loud.

**Prove it:** An end-to-end domain architecture dossier for a non-trivial business: subdomain classification (core/supporting/generic), a bounded-context map with every edge's pattern and direction, per-context tactical investment levels, the key domain/integration events across seams, an explicit statement of the upfront-cost-and-duplication price and why it's worth paying here, and a 3–5 paragraph written defense — including the specific conditions that would force you to redraw the boundaries.

---

## Glossary

- **ACL** — see Anti-corruption layer.
- **Aggregate** — a cluster of entities and value objects treated as a single transactional unit for enforcing one business invariant, with one root as the only legal entry point.
- **Aggregate root** — the single entity through which all external access to an aggregate flows; guarantees the aggregate's invariants.
- **Aliasing** — a bug where two references share one mutable object, so a change through one reference unexpectedly appears through the other. Immutable value objects eliminate it.
- **Anemic domain model** — a model whose objects hold data but no behavior, with all logic in service classes. A smell in the core domain; sometimes acceptable in trivial areas.
- **Anti-corruption layer (ACL)** — a translation shell a downstream context builds to keep an alien, legacy, or third-party model from corrupting its own.
- **Bounded context** — an explicit boundary within which one model and its ubiquitous language are consistent and authoritative.
- **Canonical model (god-object)** — the anti-pattern of forcing one universal model of a shared concept across a whole company, coupling every team to every other.
- **Central tradeoff** — DDD buys the ability to change one domain area without breaking five others, paid for with upfront modeling cost, deliberate duplication, and translation layers.
- **Cohesion** — the degree to which parts inside a boundary belong together and change together for the same reason.
- **Conformist** — an integration pattern where downstream accepts upstream's model as-is, with no leverage to negotiate.
- **Consistency boundary** — the scope within which data is kept transactionally consistent in one operation; the aggregate is DDD's consistency boundary.
- **Context map** — a diagram/description of every integration relationship between bounded contexts, labeled with pattern and direction.
- **Conway's Law** — an organization ships software whose structure mirrors its own communication structure; used prescriptively to align contexts with teams.
- **Core domain** — the part of the business the company actually competes on; where deep modeling investment pays off most.
- **Coupling** — the degree to which things across a boundary depend on each other's internals; low coupling across a seam enables independent change.
- **Customer/supplier** — an integration pattern where downstream has genuine negotiating influence over upstream's roadmap.
- **Decomposition seam** — the boundary along which a monolith splits into services; only real if it coincides with a true bounded context.
- **Deliberate duplication** — intentionally repeating a shared concept across contexts rather than sharing one canonical model, as the price of independent evolution.
- **Distributed folder structure** — a service/micro-frontend split not on a real context boundary; keeps all the original coupling while adding network and deploy cost.
- **Distributed monolith** — services that are physically separate deployments but still tightly coupled via shared databases/libraries/sync chains.
- **Domain** — the real-world problem space the software serves, existing independent of any code.
- **Domain architecture** — the composed whole: subdomain classifications, contexts, context map, tactical rigor, and event flows assembled into one coherent system.
- **Domain event** — a record that something meaningful happened, named in the past tense; may be handled in-process or published across boundaries.
- **Domain expert** — a person who deeply understands the business domain; the source the ubiquitous language is harvested from.
- **Dual-write problem** — the trap where a state change and its event publication are two separate writes that can diverge if one succeeds and the other fails.
- **Duplicate delivery** — the same event delivered to a consumer more than once under at-least-once guarantees; requires idempotent handlers.
- **Entity** — a domain object with a continuous thread of identity persisting through attribute changes.
- **Eventual consistency** — the deliberate acceptance that data across aggregate/context boundaries becomes consistent after a delay rather than instantly.
- **Event storming** — a collaborative workshop mapping the domain's events, commands, aggregates, and context seams on a wall with domain experts and engineers.
- **Generic subdomain** — a necessary, undifferentiated capability (auth, PDF generation) best bought or kept trivial.
- **Identity** — the property by which an entity remains the same thing across attribute changes.
- **Idempotency** — performing the same operation more than once has the same net effect as performing it once; required for event handlers under at-least-once delivery.
- **Immutability** — an object cannot change state after construction; the default design for value objects.
- **Integration event** — the published version of a domain event crossing a context boundary, becoming a versioned contract.
- **Invariant** — a business rule that must always hold true; an aggregate is the boundary inside which one invariant is enforced atomically.
- **Linguistic friction** — the signal that a context boundary is needed: the same term meaning different things, or different terms for the same thing.
- **Micro-frontend** — a frontend decomposed along bounded-context lines into independently owned, deployable pieces.
- **Model** — a deliberately simplified picture of the domain the code embodies; a purpose-built selection, never a complete replica.
- **Modeling-as-hypothesis** — treating discovered boundaries and aggregate designs as hypotheses to validate against real change, not permanent commandments.
- **Modular monolith** — a single deployable cleanly separated into modules along bounded-context lines with enforced boundaries.
- **Open-host service** — an integration pattern where upstream exposes a stable, well-documented protocol for all consumers.
- **Outbox pattern** — writing an event record into an outbox table in the same transaction as the state change, then relaying it afterward; solves the dual-write problem.
- **Overloaded term** — a single word carrying multiple distinct meanings across parts of the business; resolved into sharper distinct terms.
- **Past-tense naming** — naming events as accomplished facts (`PaymentCaptured`) rather than commands.
- **Primitive obsession** — modeling meaningful domain concepts with raw primitives instead of value objects that carry meaning and enforce validity.
- **Published language** — the stable, documented, versioned interchange format offered by an open-host service.
- **Rate of change** — how quickly a part of the model evolves relative to other parts; a signal for drawing a context boundary.
- **Redraw trigger** — an observable condition signaling a context boundary should be reconsidered.
- **Reference-by-identity** — holding another aggregate's stable identifier rather than a direct object reference.
- **Repository** — the persistence boundary that loads/stores whole aggregates by root identity.
- **Reversibility/sequencing** — ordering decisions so the least-reversible, most-depended-upon boundaries are settled first.
- **Semantic boundary** — a boundary defined by meaning and language rather than deployment topology; a bounded context is this first.
- **Self-validation** — a type enforcing its own invariant at construction, refusing to be created invalid.
- **Separate ways** — the deliberate decision that two contexts will not integrate at all.
- **Shared kernel** — two bounded contexts jointly owning a small shared model requiring tight coordination.
- **Steelmanning** — stating an opposing position in its strongest form before deciding whether it wins.
- **Strategic DDD** — subdomain classification, bounded contexts, context maps, team alignment; the high-leverage half of DDD.
- **Subdomain** — a distinct, coherent area within the domain, classified core/supporting/generic.
- **Supporting subdomain** — a necessary, somewhat custom area that does not differentiate the business.
- **Tactical DDD** — entities, value objects, aggregates, repositories, domain events; the building-block half of DDD.
- **Team topology** — the deliberate arrangement of team ownership so the resulting architecture matches the desired context map.
- **Temporal coupling** — the dependency created when one component must be available at the same moment as another, as in synchronous calls.
- **Transaction script** — a simpler procedural design handling a use case end-to-end without a rich domain model; legitimate for simple areas.
- **Translation layer** — code at a context seam converting between two contexts' models.
- **Translation tax** — the recurring cost paid when the same concept is named differently across layers/teams, with bugs hiding in the gaps.
- **Ubiquitous language** — a single rigorous vocabulary shared by developers and domain experts, valid within one bounded context.
- **Upstream/downstream** — the direction of a context relationship: upstream sets the contract, downstream lives with it.
- **Value object** — a domain object defined wholly by its attributes, interchangeable when equal, ideally immutable, compared by value.
