# Rung 10 — Composing the Whole Domain Architecture

> **Synthesis is its own skill**: individually correct decisions can compose into a fragile, expensive system — the master's job is coherence, not just correctness.

**Tier:** Master  ·  **Lesson handle:** An end-to-end domain architecture dossier for a non-trivial business: subdomain classification, a context map with integration patterns and directions, per-context tactical investment decisions, key domain and integration events, an explicit cost-and-duplication statement, and a 3–5 paragraph defense that includes the conditions that would force redrawing the boundaries.

---

## Intuition

Picture a symphony orchestra on opening night. The string section has spent months on its part and plays it flawlessly — precise tempo, clean intonation, expressive dynamics. The brass section has done the same. So has the woodwind choir, the percussion, the harp. Each section, measured in isolation, deserves five stars. And yet, if each section practiced in a different key, or treated "the beat" as a local approximation, or decided unilaterally when to crescendo, the result is not music. It is expensive noise. The audience paid for a symphony and got a demonstration that individual excellence is necessary but not sufficient.

A domain architecture works exactly this way. A team draws a crisp bounded context around their Billing subdomain — excellent call. Another team builds an anti-corruption layer between Orders and the legacy CRM — textbook move. A third team publishes a clean integration event when a subscription renews — exactly right. Each decision, reviewed in isolation, earns praise. But if the Billing context secretly reintroduces a canonical Customer model that every team starts depending on, the ACL is bypassed by a convenience API endpoint, and the renewal event carries fields that encode Shipping's internal vocabulary, then the three correct local decisions have composed into a system where every context is coupled to every other context through a web of implicit shared assumptions. You have paid all the costs of DDD — the modeling workshops, the duplicated concepts, the translation layers — while recovering none of the benefit: independent change.

The architect's job at rung 10 is to be the conductor. Not to play every instrument, but to hold the full score and enforce that local correctness adds up to global coherence. That means knowing what coherence actually looks like, having a method for achieving it across a real organization, being honest about what it costs, and — critically — knowing when the score is longer than the music warrants and you should just hum.

---

## What's actually happening

### The composition task in full

Composing a domain architecture is not one decision; it is a sequence of decisions with dependencies between them. Get the sequence wrong and later decisions are made on a shaky foundation. The full task has six interlocking layers:

**Layer 1 — Partition the business into subdomains by competitive value.**
Before drawing a single context boundary, you need an honest read of where the business competes. A subdomain is a distinct area of the overall domain, and the classification — core, supporting, or generic — determines how much modeling investment each area deserves. This classification is not a technical judgment; it comes from the business. What do customers pay you to do better than competitors? That is your core domain. What must exist but does not differentiate you? Supporting and generic. A logistics company's routing optimization algorithm is core. Its employee expense system is generic. Getting this wrong corrupts everything downstream: you will over-engineer what should be bought and under-invest in what actually matters.

**Layer 2 — Draw bounded contexts and the context map.**
Subdomains and bounded contexts are not the same thing. A subdomain is a slice of the problem space; a bounded context is a boundary in the solution space. In a small system they may be one-to-one. In a large system a core subdomain may have multiple contexts (perhaps a write-heavy command side and a read-optimized reporting side), and a generic subdomain might be served by a single off-the-shelf tool with no context boundary at all. The context map then documents every integration relationship: who is upstream, who is downstream, which pattern governs the seam (shared kernel, customer/supplier, conformist, anti-corruption layer, open-host/published language, separate ways), and in which direction. This map is the nervous system of the architecture. Without it, teams operate on assumptions, and the assumptions diverge.

**Layer 3 — Assign contexts to teams.**
Conway's Law is not a recommendation; it is a description of gravity. Your organization will tend to produce software that mirrors its communication structure whether you want it to or not. The prescriptive flip of Conway's Law says: use this. Deliberately align context ownership with team structure so that the natural communication within a team reinforces the model inside that context, and the deliberate, governed communication between teams enforces the seams on the map. One team per context is the target. Contexts shared by two teams without a formal shared-kernel agreement are seams-in-waiting. Team splits and context splits should be planned together, not independently.

**Layer 4 — Choose an integration pattern per seam.**
Not all seams are equal. Some are between a core domain and a generic tool you just licensed; you conform, because the tool has no interest in your domain concepts. Some are between two core contexts where both teams have genuine leverage; that is the customer/supplier conversation. Some are between your clean new model and a legacy system whose data model is a museum of bad decisions; that is the ACL case. The pattern is not a style preference — it follows directly from the power relationship, the quality of the upstream model, and the cost of translation. Choosing wrong here creates the worst kinds of coupling: invisible assumptions baked into integration code that no one owns.

**Layer 5 — Set tactical rigor per context.**
This is where strategic DDD meets tactical DDD. Not every context deserves aggregates, rich entities, and value objects. The core domain does. Gnarly invariants anywhere do. A supporting subdomain with modest complexity might be a transaction script. A generic subdomain is a library call or a SaaS integration. The mistake in both directions is expensive: over-engineering a generic subdomain with full tactical DDD wastes months; under-engineering the core domain with an anemic model accumulates a debt that compounds with every business rule change.

**Layer 6 — Design the event flows.**
Events are the connective tissue. Within a context, domain events let aggregates communicate without tight coupling. Across context seams, integration events become versioned contracts. The event flow design answers three questions for every significant business moment: Who publishes? Who subscribes? What version contract governs the payload? The outbox pattern sits wherever a state change and an event publication must be atomic. Idempotency sits at every consumer. These are not implementation details to figure out later; they are architectural decisions that determine whether the system degrades gracefully or collapses under duplicate delivery.

### Coherence: the test of mastery

Coherence is the architect-level property that individually correct decisions combine without creating a global problem. It has several observable sub-properties:

**Boundaries fall where the business flexes.** The right context boundary sits between two parts of the system that change for different reasons, at different rates, in response to different business events. If two contexts always change together, they are probably one context split prematurely. If one context is changing for reasons that belong to another, the boundary is in the wrong place.

**Seams sit where coupling is genuinely low.** A seam on the context map is a bet that this is a low-coupling point in the business. If the integration event between two contexts carries fifty fields, many of which encode the internal model of the upstream, that is not a seam — it is a tunnel. The downstream context will model its behavior around the upstream's internal structure, and the seam will amplify coupling rather than contain it.

**No locally clever decision creates a global problem.** The most dangerous failure mode in large DDD systems is exactly this: a team makes a reasonable, convenient local decision that reaches across boundaries. The classic form is canonical-model re-coupling — a shared library that encodes one true Customer, one true Order, pulled in by every service because it's convenient. Each team that adds it makes a reasonable decision. The composed result is every team coupled to the same model, meaning every change to that model requires every team to act. DDD bought you nothing.

**Every decision traces to an explicit tradeoff.** A coherent architecture is one where you can point at any seam, any pattern choice, any tactical investment level, and explain exactly what it costs and what it buys. If you cannot explain why this context uses an ACL and that one conforms, the choices were aesthetic, not architectural.

### Sequencing: what locks in first

Not all architectural decisions are equally reversible. Some boundaries, once deployed and integrated against, become nearly impossible to move without a coordinated multi-team migration. Others can be quietly refactored inside a single team over a sprint.

The least-reversible decisions should be settled first and with the most rigor:

- **External-facing published languages** are the hardest to change. If you expose an open-host service to outside consumers, the published language is a public contract. Get it right before publishing it; versioning helps but does not eliminate the migration cost.
- **Core-domain context boundaries** that are integrated against by many downstream contexts. Once five teams build against your Orders context, moving something out of it requires coordination across all five.
- **Team ownership boundaries.** Organizational changes are expensive and political. Decide context-to-team alignment deliberately early, not as an afterthought when the codebase has hardened.

More reversible decisions can wait:

- **Tactical choices inside a context** (aggregate design, value object decomposition) affect only one team and can be refactored with standard coding discipline.
- **Integration patterns between two-team seams** where both teams are in-house can be renegotiated, as long as the event contracts have versioning.
- **Subdomain classification of gray areas.** When in doubt whether something is core or supporting, start with modest investment and upgrade if it starts to differentiate.

The sequencing principle: decisions that propagate outward and create dependencies in other teams are the ones to get right first. Decisions that stay inside one team's boundary can be refined continuously.

### The central tradeoff stated plainly

Domain-Driven Design, when applied with strategic and tactical rigor, buys you one thing: the ability to change one part of the domain without breaking five other parts. That is the product. It is valuable when a business has genuinely distinct, independently evolving parts, when multiple teams are working on the same system, and when the cost of cross-team breakage is higher than the cost of maintaining seams.

The price is real and should be stated honestly before you commit:

- **Upfront modeling cost.** Before you write the first line of code in a properly modeled context, you have run discovery workshops, built a ubiquitous language, negotiated context boundaries, and drawn a context map. This is weeks, not hours. In a high-uncertainty early stage, you may be modeling the wrong thing with rigor.
- **Deliberate duplication.** The same real-world concept — Customer, Product, Order — will be modeled differently in different contexts, on purpose. Billing's Customer has a payment method and a credit limit. Shipping's Customer has a delivery address and a signature preference. These are different models of the same underlying entity. You will write, maintain, and translate between both. This is not waste — it is the mechanism by which the contexts remain independent — but it is real work, and non-technical stakeholders will find it baffling at first.
- **Translation layers at every seam.** Every integration point on the context map has code that converts between two models. This code must be written, tested, maintained, and updated whenever either model evolves. In a system with many seams, this is a non-trivial ongoing cost.

These costs are not implementation bugs. They are the structural price of the benefit. When someone asks "why do we have two Customer models?", the correct answer is not "because of DDD." The correct answer is "because Billing's rules about a customer change for different reasons than Shipping's rules about a customer, and we decided that the cost of those two models is less than the cost of a change in Billing's rules causing a bug in Shipping."

### When the trade is not worth it

The strongest version of the objection to DDD goes like this: most software systems do not have genuinely warring domain models. Most systems have one team, one product, and a shared understanding of what "customer" means. Introducing context boundaries, translation layers, and ubiquitous-language workshops into that system adds cost without adding benefit. A clean, well-factored CRUD application with a sensible schema, clear service boundaries, and good test coverage will outperform a poorly-executed DDD system in every dimension, and will be easier to change because it is easier to understand.

Steelman this objection, because it is often correct. A five-person startup building its first product should almost certainly build a modular monolith with clean layering, name things consistently, and revisit the architecture when a second business domain emerges or when teams start blocking each other. The modeling overhead is disproportionate to the benefit. The right DDD advice for this team is: name things carefully, keep the domain logic out of your HTTP handlers, and watch for the signals that boundaries are needed.

The conditions under which the "just build CRUD" argument wins:

- Single team with shared understanding of the domain
- One product with no meaningful subdomain separation
- Low rate of change in business rules
- No legacy integrations with alien models
- Startup stage where discovering the right model matters more than protecting a wrong one

A master practitioner can say "just build CRUD" without flinching, and can defend that recommendation in an architecture review. The failure mode to avoid is applying DDD because it is intellectually satisfying, not because the problem calls for it.

### When the trade is worth it

The conditions that flip the calculus:

- **Warring "customer" definitions.** When the Sales team, the Billing team, the Shipping team, and the Support team all have a different mental model of what a Customer is — different attributes, different lifecycle, different invariants — and they are all trying to modify the same shared Customer table, you have already paid a high coordination cost. The question is whether to pay it explicitly (context boundaries, translation layers) or implicitly (bugs, deployment coordination, meetings).
- **Multiple teams blocking each other.** When a change in one team's area requires sign-off from three other teams because the code is entangled, DDD's seams are the specific remedy.
- **Sustained, high-velocity change in the core domain.** When the business is actively competing on its core domain, the domain model will change frequently. Protecting it from the coupling drag of integrated systems has compounding returns.
- **Integration with legacy systems or third-party platforms.** When you cannot control an upstream model and it is genuinely alien to your domain, the ACL is not overhead — it is the only way to keep your model clean as the upstream evolves.
- **Regulatory or compliance separation.** When two parts of the system have legally mandated separation of concerns, explicit context boundaries make the separation auditable.

### Observable redraw signals

Context boundaries are not permanent fixtures. They are hypotheses about where the business flexes, validated over time. The following signals tell you a hypothesis is wrong:

**Recurring cross-team breakage at the same seam.** If two teams' changes consistently step on each other at a particular boundary, the boundary is in the wrong place. Either it is too tight (the teams share an invariant that belongs inside one context) or too loose (they have been lumped together when they should be separate).

**Linguistic drift inside a context.** When the team working inside a context starts using two different terms for the same concept, or the same term for two different things, the context has grown to contain two subdomain concepts that are pulling apart. The context boundary needs to move.

**A generic or supporting subdomain becoming a competitive differentiator.** When the routing algorithm you built to satisfy a table-stakes requirement starts winning you enterprise contracts, it has crossed from supporting to core. The investment level should change. The context may need to be elevated, given more rigor, and owned by a more senior team.

**A shared kernel silently turning into a canonical model.** When the small shared piece of two teams' model starts attracting additions because "it's already shared," it is on its way to becoming the god-object. Audit shared kernels for creep regularly.

### Leading the effort

A domain architecture cannot be produced by one architect in a room. The ubiquitous language comes from domain experts. The context boundaries are validated against operational reality. The event flows must match the actual sequence of business operations. The tactical model must reflect the real invariants that the business enforces.

This means the discovery process is collaborative by design. Event storming is the canonical workshop format: engineers and domain experts map the domain's events, aggregates, and context seams together, using a physical wall or shared digital surface. The value is not in the artifact produced — it is in the shared understanding built across disciplines.

When leading this effort, the architect's responsibilities are:

- **Hold the full picture.** Each team naturally advocates for its own context. The architect tracks global coherence: "This decision solves your problem but re-introduces coupling at this other seam."
- **Steelman dissent.** When a team resists a proposed boundary, they often have operational knowledge that the architecture does not yet reflect. Treat "I disagree with this boundary" as data. Ask: what change would this boundary make hard? That is probably a real risk.
- **Separate disagreement from wrongness.** A team may prefer a different boundary because it is simpler for them to implement, not because the proposed boundary is architecturally wrong. These are different objections requiring different responses.
- **Name the cost explicitly.** Never leave a meeting where a boundary was agreed without naming the duplication and translation it implies. Implicit costs become resentments.

---

## The workflow (copy this)

This is the sequence for producing a domain architecture dossier for a non-trivial system. Each step produces an artifact that feeds the next.

**Step 1 — Classify subdomains.**
Interview domain experts and the business stakeholders who set competitive strategy. For each distinct area of the domain, ask: "Is this something we compete on?" and "Could we buy this?" Produce a table: subdomain name, classification (core / supporting / generic), one-sentence rationale, and investment tier (high / moderate / minimal).

**Step 2 — Identify bounded contexts.**
For each subdomain, decide whether one or more bounded contexts should model it. Use rate-of-change and linguistic friction as the primary signals. Name each context in the language of its domain. Confirm that within each context, every significant noun has one unambiguous meaning.

**Step 3 — Draw the context map.**
For each pair of contexts that must communicate, identify the upstream and the downstream, choose an integration pattern, and write one sentence of rationale. Common pattern triggers: the upstream is a legacy system with an alien model (ACL); the downstream has no leverage (conformist); the upstream serves many consumers with a stable contract (open-host / published language); two teams share a small, jointly-owned fragment (shared kernel).

**Step 4 — Assign contexts to teams.**
Map each context to one owning team. Flag any context without a clear owner. Flag any team that owns more than one context and decide whether that is temporary or permanent. Check for Conway's Law violations: if two teams that rarely communicate own a shared kernel, the coordination cost will undermine it.

**Step 5 — Set tactical rigor per context.**
For each context, record the appropriate tactical investment level: full DDD (aggregates, entities, value objects, domain events, repositories), moderate (entities and a thin service layer), or minimal (transaction scripts or a library call). Rationale must tie back to subdomain classification and invariant complexity.

**Step 6 — Design the event flows.**
For each significant business moment, name the domain event (past tense) and its owning context. For events that cross context boundaries, name the integration event, its publisher, its consumers, and its version contract. Record outbox pattern requirements (anywhere a state change and a publication must be atomic) and idempotency requirements (every cross-boundary consumer).

**Step 7 — Write the cost statement.**
In plain language, enumerate: (a) which concepts are deliberately duplicated across which contexts; (b) which translation layers exist at which seams; (c) what the upfront modeling investment was and what ongoing maintenance it implies. This is not a justification — it is an accounting. If the costs cannot be named, the architecture is not understood.

**Step 8 — Write the defense.**
In 3–5 paragraphs, defend the architecture against the strongest version of the CRUD objection. Address: why these subdomains are genuinely independent, why these context boundaries fall at real flex points, what would have to change for the architecture to be wrong, and what the specific observable signals are that would trigger a redraw.

**Step 9 — List redraw triggers.**
Write a short list of observable conditions — specific, not vague — that would indicate a context boundary needs to move. Each trigger should be testable: "If two teams' release coordination requests cite the same seam more than N times in a quarter, the boundary between these two contexts is a candidate for review."

---

## Produce the artifact

The domain architecture dossier. Adjust the table widths and heading levels to your documentation system; the structure and content are what matter.

```markdown
# Domain Architecture Dossier — [System Name]
_Version [n] · [Date] · Owners: [names]_

---

## 1. Subdomain Classification

| Subdomain | Classification | Rationale | Investment Tier |
|-----------|---------------|-----------|-----------------|
| [Name]    | Core / Supporting / Generic | [one sentence] | High / Moderate / Minimal |

---

## 2. Bounded Contexts

For each context:

### [Context Name]
- **Subdomain(s) served:** [name(s)]
- **Language authority:** This context is the authoritative definition of: [list key terms]
- **Owning team:** [team name]
- **Tactical rigor:** Full DDD / Moderate / Minimal — [one-sentence rationale]

---

## 3. Context Map

| Upstream Context | Downstream Context | Pattern | Direction | Rationale |
|------------------|--------------------|---------|-----------|-----------|
| [Name]           | [Name]             | ACL / Conformist / Customer-Supplier / Open-Host / Shared Kernel / Separate Ways | Upstream → Downstream | [one sentence] |

_Diagram: [link to or embed the context map diagram]_

---

## 4. Event Flows

### Domain Events (within-context)
| Event Name (past tense) | Owning Context | Publisher Aggregate | Internal Subscribers |
|-------------------------|---------------|---------------------|----------------------|
| [OrderPlaced]           | [Orders]      | [Order]             | [InventoryPolicy]    |

### Integration Events (cross-context)
| Event Name | Publishing Context | Consuming Context(s) | Version | Outbox Required | Idempotency Required |
|------------|--------------------|----------------------|---------|-----------------|----------------------|
| [SubscriptionRenewed] | [Billing] | [Notifications, Reporting] | v1 | Yes | Yes |

---

## 5. Cost Statement

**Deliberate duplication:**
- [Concept X] is modeled separately in [Context A] and [Context B] because [rationale].
- [List all such duplications.]

**Translation layers:**
- Seam [A → B]: translates [A's model concept] into [B's model concept]; maintained by [team].
- [List all seams with translation layers.]

**Upfront modeling cost:**
- [N] discovery workshops, [N] days of domain expert time, [N] weeks of design work.

**Ongoing maintenance cost:**
- [N] translation layers requiring update when either adjacent model changes.
- Shared kernel between [A] and [B] requiring joint review on any modification.

---

## 6. Defense

[3–5 paragraphs defending the architecture against the CRUD objection and explaining
why these specific boundaries were chosen over alternatives. Must address:
(a) why the subdomains are genuinely independent;
(b) why the context boundaries fall at real flex points;
(c) what would have to be true for the architecture to be wrong;
(d) the conditions that would make a simpler approach win.]

---

## 7. Redraw Triggers

Observable signals that indicate a boundary should be reviewed:

1. [Specific, testable condition] → candidate boundary to review: [seam name]
2. [Specific, testable condition] → candidate boundary to review: [seam name]
3. [Specific, testable condition] → candidate boundary to review: [seam name]

Review cadence: [e.g., quarterly context map review with all team leads]
```

---

## Pitfalls

**Pitfall 1: Local optima that fight globally**
The tell: every individual context looks well-designed, but changes that should be local keep requiring multi-team coordination. A "customer" concept surfaces in integration events from three different contexts, each slightly different. An "order status" field gets duplicated across a shared library because it is convenient.
Fix: conduct a periodic global coherence review — not a code review, an architecture review — where someone holds the full context map and asks: "Which local decisions are creating global coupling?" Look specifically for shared libraries, shared database schemas, and integration events that carry upstream-internal fields.

**Pitfall 2: Applying DDD where CRUD suffices**
The tell: the team spends two sprints building aggregates and domain events for a configuration management screen where users update their notification preferences. The model has no meaningful invariants. The "domain events" are just audit logs. Everyone is confused about why this is complex.
Fix: apply the invariant test before committing to tactical DDD. Ask: what rule must always hold within this boundary, and what breaks if it doesn't? If the honest answer is "nothing critical," the area is a CRUD form and should be built as one.

**Pitfall 3: Canonical-model creep at the seams**
The tell: a "shared kernel" between two contexts grows over time. New fields get added because they are "close enough" to be shared. Other teams start depending on it. Within a year, the shared kernel is a god-object and every context is coupled through it.
Fix: treat the shared kernel as a strict contract with a change-management process equivalent to a public API. Every proposed addition requires justification and sign-off from both owning teams. When you find yourself adding a field "just for convenience," that is the moment to ask whether the field belongs in a translation layer instead.

**Pitfall 4: Defending boundaries as permanent rather than as hypotheses**
The tell: a redraw signal — recurring cross-team breakage, linguistic drift inside a context — has been visible for two quarters. The team that owns the boundary resists revisiting it because "we worked hard to get this right." The architecture is treated as a monument rather than a model.
Fix: make redraw triggers explicit in the dossier (Section 7 of the artifact above) and review them on a cadence. Separate the question "is this boundary wrong?" from "was the original decision bad?" A boundary can have been correct at the time and now be wrong because the business changed. This is expected behavior, not failure.

**Pitfall 5: Failing to price the duplication honestly**
The tell: stakeholders approve a context map but are blindsided six months later when two nearly-identical Customer classes must be updated in two different services for every new compliance requirement. "Why do we have this duplication?" is asked in a tone that implies it was an oversight.
Fix: the cost statement (Section 5 of the dossier) must be read and signed off by product and engineering leadership, not just the architecture team. Duplication is a deliberate architectural decision. If stakeholders do not understand it as a cost with a corresponding benefit, they will experience it as waste and try to eliminate it in ways that destroy the boundary.

**Pitfall 6: Design by architect alone with no expert input**
The tell: the context map is produced by a senior engineer in a four-hour session reading existing code and documentation. The event flows are designed based on how the current system works, not on how the business actually operates. Domain experts review the result and flag that "OrderPlaced" does not match anything anyone in the business actually calls a meaningful moment.
Fix: discovery is not optional overhead on the way to the real work; it is the work. Treat event storming or equivalent workshops as load-bearing. Budget domain expert time explicitly. A domain architecture built without deep expert input models the code's current assumptions, not the business's actual structure.

---

## Terms used

- **Domain architecture** — the composed whole: subdomains, contexts, the context map, integration patterns, per-context tactical investment, and event flows assembled into one coherent system.
- **Coherence** — the architect-level property that individually correct decisions combine without creating a global problem; the primary quality criterion at this rung.
- **Subdomain** — a distinct area within the overall domain, classified as core, supporting, or generic based on competitive value.
- **Core domain** — the part of the business the company actually competes on, where full modeling investment pays off most.
- **Supporting subdomain** — a necessary but non-differentiating area warranting modest investment.
- **Generic subdomain** — an undifferentiated capability best bought off the shelf or kept trivial.
- **Bounded context** — an explicit boundary within which one model and its ubiquitous language are consistent and authoritative.
- **Context map** — a diagram and description of every integration relationship between bounded contexts, labeled with a pattern and a direction.
- **Upstream / downstream** — the direction of a context relationship; the upstream sets the contract, the downstream lives with it.
- **Anti-corruption layer (ACL)** — a translation shell a downstream context builds to keep an alien model from leaking into its own.
- **Open-host service** — an upstream context that exposes a stable, well-documented protocol for all downstream consumers.
- **Published language** — a stable, documented interchange format offered by an open-host service.
- **Shared kernel** — an integration pattern where two teams jointly own a small piece of shared model; requires tight coordination.
- **Conformist** — an integration pattern where the downstream simply accepts the upstream's model as-is.
- **Separate ways** — the deliberate decision that two contexts will not integrate at all.
- **Strategic DDD** — the high-leverage half of DDD: subdomain classification, bounded contexts, context maps, and team alignment.
- **Tactical DDD** — the building-block patterns: entities, value objects, aggregates, repositories, and domain events.
- **Domain event** — a past-tense record that something meaningful happened within a context.
- **Integration event** — the published version of a domain event crossing a context boundary, versioned as a stable contract.
- **Outbox pattern** — writing an event into an outbox table within the same transaction as the state change to solve the dual-write problem.
- **Idempotency** — the property that handling the same event more than once produces the same result as handling it once.
- **Conway's Law** — the observation that organizations produce software mirroring their communication structure; used prescriptively to align contexts with teams.
- **The central tradeoff** — DDD buys the ability to change one domain without breaking five, paid for with upfront modeling cost, deliberate duplication, and translation layers.
- **Deliberate duplication** — the intentional repetition of a shared concept across multiple contexts, accepted as the price of independent evolution.
- **Translation layer** — code at a context seam that converts between two contexts' models; the recurring cost of multiple models.
- **Reversibility / sequencing** — the discipline of settling least-reversible, most-depended-on boundaries first and deferring cheaper ones.
- **Redraw trigger** — an observable, specific condition that signals a context boundary should be reviewed and possibly moved.
- **Steelmanning** — stating an opposing argument in its strongest form before deciding whether it wins; required before recommending DDD over a simpler approach.
- **Canonical model / god-object** — the anti-pattern of forcing one universal model of a shared concept across the whole system, coupling every team.
- **Modeling-as-hypothesis** — treating discovered boundaries as hypotheses to validate against real change rather than as fixed commandments.
- **Event storming** — a collaborative workshop where engineers and domain experts map the domain's events, aggregates, and context seams together.
- **Distributed folder structure** — a derisive term for a service split that does not fall on a real context boundary, paying distribution costs without gaining isolation.
- **Transaction script** — a simpler procedural design where a single procedure handles a request; a legitimate cheaper alternative in low-complexity areas.
- **Aggregate** — a cluster of entities and value objects treated as a single consistency unit, entered only through its root.
- **Ubiquitous language** — a single rigorous vocabulary shared by developers and domain experts, with the exact terms appearing in the code.

---

## Going deeper

**Read:**
The chapters on strategic design in Eric Evans's original book — particularly the context map patterns — remain the clearest treatment of how to pick between conformist, ACL, and open-host. Vernon's *Implementing Domain-Driven Design* adds operational detail on event flows and aggregate design. For the team-topology dimension, Skelton and Pais's *Team Topologies* is the companion text; the stream-aligned team and platform team patterns map directly onto context ownership structures.

**Practice:**
Take a system you know well — even a personal project — and retroactively produce the dossier above. Classify the subdomains honestly. Draw the context map even if it only has two contexts. Write the cost statement. Then write the defense. The exercise of naming the costs and defending the boundaries exposes gaps that code review never surfaces.

**Bridge to ongoing mastery:**
Rung 10 is not a destination; it is a stance. The master practitioner returns to the dossier as the system evolves and asks, at each significant business change: does this redraw a boundary? Does this change the subdomain classification? Does this flip the CRUD-vs-DDD calculus? The architecture that earns its keep is not the one that was correct on the day it was drawn — it is the one whose owners treat it as a living hypothesis, priced honestly, defended rigorously, and revised without ego when the business tells them they were wrong.

The capstone skill this rung develops is not a technical one. It is the ability to hold a room of skeptical engineers and domain experts, put the full context map on the wall, name every cost the architecture imposes, and explain — in plain English, without jargon — why those costs are worth paying for this business, right now. That is what it means to compose a whole domain architecture rather than just a collection of well-meaning local decisions.
