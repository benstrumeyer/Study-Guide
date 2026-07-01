# Domain-Driven Design & Bounded Contexts — Aligning Code to the Business — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and ordered roughly alphabetically.

---

- **ACL** — see *Anti-corruption layer*.

- **Aggregate** — a cluster of entities and value objects treated as a single transactional unit for enforcing one business invariant, with one designated root as the only legal entry point from the outside. Nothing outside the aggregate may hold a direct object reference into its interior; external access always goes through the root.

- **Aggregate root** — the single entity through which all external access to an aggregate flows, enabling it to guarantee the aggregate's invariants. The root is the public face; callers load it from a repository, call methods on it, and persist it back as a whole.

- **Aliasing** — a bug where two references share one mutable object, so changing it through one reference unexpectedly changes it when read through the other. Immutable value objects eliminate aliasing by making copies rather than sharing state.

- **Anemic domain model** — a model whose objects hold data but contain no behavior, with all logic spilled into surrounding service classes. It is a smell in the core domain where rich invariants deserve encapsulation, though it can be acceptable in trivially simple areas.

- **Anti-corruption layer (ACL)** — a translation shell a downstream context builds to keep an alien, legacy, or third-party model from leaking into and corrupting its own clean model. The ACL converts incoming data into the downstream context's own concepts so that the downstream team never has to speak the upstream's language inside its own codebase.

- **Bounded context** — an explicit boundary within which a single model and its ubiquitous language are consistent and authoritative, and outside which they do not apply. Within the boundary every term means exactly one thing; crossing the boundary requires conscious translation.

- **Canonical model (god-object)** — the anti-pattern of forcing one universal model of a shared concept (one true "Customer" shared across every team) across the whole company, coupling every context to every other. Changes to the shared model ripple everywhere, and no single team can evolve its part of the domain freely.

- **Central tradeoff** — DDD buys the ability to change one domain area without breaking five others, paid for with upfront modeling cost, deliberate duplication of shared concepts across contexts, and translation layers at every seam. Recognizing this tradeoff honestly determines whether DDD is the right investment for a given situation.

- **Cohesion** — the degree to which the parts inside a boundary belong together and change together for the same business reason. High cohesion within a context means a single change request touches one place rather than scattering across many.

- **Conformist** — an integration pattern where a downstream context simply accepts the upstream's model as-is because it has no leverage to negotiate changes. The downstream team maps directly onto the upstream's concepts, forgoing a clean model in exchange for low integration cost.

- **Consistency boundary** — the scope within which data is kept transactionally consistent in a single operation. In DDD, the aggregate is the consistency boundary; crossing aggregates in one operation is a design smell.

- **Context map** — a diagram and written description of every integration relationship between bounded contexts in a system, labeled with a pattern (ACL, conformist, shared kernel, etc.) and a direction (upstream/downstream). It is the strategic overview that makes the seams between teams and their models visible.

- **Conway's Law** — the observation that an organization produces software whose communication structure mirrors its own team communication structure. Used prescriptively in DDD, it means you should align context ownership with teams rather than fight the invisible force that shapes architecture.

- **Core domain** — the part of the business the company actually competes on, where deep modeling investment returns the most value. The core domain is where the uniqueness lives; a logistics company's route-optimization engine is its core, its authentication screen is not.

- **Coupling** — the degree to which things across a boundary depend on each other's internals. Low coupling across a context seam is what allows one context to change without forcing changes in its neighbors.

- **Customer/supplier** — an integration pattern where the downstream context has genuine negotiating influence over the upstream context's roadmap. The downstream can raise requirements and the upstream takes them into account, though the upstream still sets the final contract.

- **Decomposition seam** — the boundary along which a monolith is split into services or micro-frontends. A seam is only real if it coincides with a true bounded context boundary; splitting along a line that is not a genuine semantic seam produces a distributed monolith.

- **Deliberate duplication** — the intentional repetition of a shared concept (such as a "Customer" summary) across multiple bounded contexts rather than sharing one canonical model. This duplication is accepted as the price of keeping each context free to evolve independently.

- **Distributed folder structure** — a derisive term for a service or micro-frontend split that does not fall on a real context boundary, keeping all the coupling of the original monolith while adding network latency, operational complexity, and deployment overhead.

- **Distributed monolith** — the anti-pattern of services that are physically separate deployments but are still tightly coupled through shared databases, shared libraries, or synchronous chains. It pays the full cost of distribution with none of the independence benefits.

- **Domain** — the problem space the software serves — the real-world activity (lending, shipping, insurance claims) the system is about, as distinct from the code that models it. The domain exists whether or not any software does.

- **Domain architecture** — the composed whole: subdomain classifications, bounded contexts, the context map, per-context modeling rigor, integration patterns, and event flows assembled into one coherent system. A domain architecture is a set of deliberate decisions, not an emergent accident.

- **Domain event** — a record that something meaningful happened in the domain, named in the past tense (OrderPlaced, PaymentCaptured). Domain events may be handled in-process within a context or published across boundaries as integration events.

- **Domain expert** — a person who deeply understands the business domain and whose vocabulary the ubiquitous language is harvested from. Effective DDD requires ongoing collaboration with domain experts, not a one-time interview.

- **Dual-write problem** — the trap where a state change and its event publication are two separate writes that can diverge if one succeeds and the other fails, producing inconsistency between the stored state and the event log. The outbox pattern solves it.

- **Duplicate delivery** — the situation where the same event is delivered to a consumer more than once, typically under at-least-once delivery guarantees. Handlers must be idempotent to absorb duplicate delivery safely.

- **Entity** — a domain object with a continuous thread of identity that persists through changes to its attributes. Two entities with the same attribute values are still different things if they have different identities; an Order remains the same Order whether it is Pending or Shipped.

- **Eventual consistency** — the deliberate acceptance that data across aggregate or context boundaries becomes consistent after a delay rather than instantly. It is the price of keeping aggregates small and contexts decoupled; event-driven integration is the usual mechanism.

- **Event storming** — a collaborative workshop where engineers and domain experts map the domain's events, commands, aggregates, and context seams together on a physical or virtual wall. It is one of the fastest ways to discover context boundaries and core domain concepts.

- **Generic subdomain** — a necessary but undifferentiated capability (authentication, PDF generation, notifications) that the company does not compete on and that is best bought off the shelf or kept deliberately trivial. Over-engineering a generic subdomain wastes investment that belongs in the core.

- **Identity** — the property by which an entity remains the same thing across changes to its attributes, independent of the values of any particular attribute. Identity is typically represented by a stable, surrogate ID assigned at creation.

- **Idempotency** — the property that performing the same operation more than once has exactly the same net effect as performing it once. Idempotency is required in event handlers operating under at-least-once delivery to absorb duplicate messages safely.

- **Immutability** — the property of an object that cannot change its state after construction. Immutability is the default design for value objects; it prevents aliasing bugs and makes objects safe to share freely.

- **Integration event** — the published version of a domain event that crosses a bounded context boundary, becoming a versioned contract that must not be broken casually. Integration events are the public API of a context's event stream.

- **Invariant** — a business rule that must always hold true, such as "an order total must equal the sum of its line items." An aggregate is the boundary inside which one invariant (or a tightly related set) is enforced atomically within a single transaction.

- **Linguistic friction** — the practical signal that a context boundary is needed: the same term meaning different things in different parts of the business, or two teams using different words for the same concept. Friction in language usually reveals a real seam in the domain.

- **Micro-frontend** — a frontend application decomposed along bounded-context lines into independently owned and deployable pieces. The split is only genuinely valuable if it falls on a true context boundary; a micro-frontend split on an artificial line is distributed folder structure.

- **Model** — a deliberately simplified picture of the domain that the code embodies — a purpose-built selection of concepts, rules, and relationships, never a complete replica of reality. A model is always a hypothesis about which simplifications are safe enough to build on.

- **Modeling-as-hypothesis** — the stance that discovered context boundaries and aggregate designs are hypotheses to validate against real change patterns rather than permanent commandments. DDD models evolve; the question is always whether the current boundaries make change easier or harder.

- **Modular monolith** — a single deployable codebase that is cleanly separated into modules along bounded-context lines, with enforced boundaries between modules. It is the honest middle ground that captures much of DDD's isolation benefit without yet paying the full operational cost of distribution.

- **Open-host service** — an integration pattern where an upstream context exposes a stable, well-documented protocol for all downstream consumers rather than negotiating a custom integration with each. The protocol is public and versioned so consumers can build against it with confidence.

- **Outbox pattern** — the practice of writing an event record into an outbox table within the same database transaction as the state change, then relaying that record to the message bus afterward in a separate step. It solves the dual-write problem by making the two actions atomic at the database level.

- **Overloaded term** — a single word that carries multiple distinct meanings across different parts of the business or codebase. A ubiquitous-language effort resolves an overloaded term into sharper, distinct terms, each with one clear meaning.

- **Past-tense naming** — the convention of naming domain and integration events as accomplished facts (PaymentCaptured, OrderShipped) rather than as commands or present-tense states. Past-tense names make clear that the fact has already occurred and cannot be undone.

- **Primitive obsession** — the code smell of modeling meaningful domain concepts with raw primitive types (a Money amount as a bare decimal, a postal code as an unvalidated string) instead of purpose-built value objects that carry meaning and enforce their own validity.

- **Published language** — a stable, documented, shared interchange format offered by an open-host service for integration. The published language is the upstream's public data contract; downstream contexts consume it without depending on internal implementation details.

- **Rate of change** — how quickly a particular part of the model evolves relative to other parts. Differing rates of change are a reliable signal for drawing a context boundary, because forcing fast-moving and slow-moving concepts into the same model creates unnecessary churn.

- **Redraw trigger** — an observable condition that signals a context boundary should be reconsidered: recurring cross-team breakage, linguistic drift, a previously generic subdomain becoming a competitive differentiator, or a team growing too large to own one context cleanly.

- **Reference-by-identity** — the practice of holding another aggregate's stable identifier (a customerId field) rather than a direct in-memory object reference. This keeps aggregate boundaries clean and prevents one aggregate from inadvertently modifying another's state.

- **Repository** — the persistence boundary that loads and stores whole aggregates by their root identity, presenting the domain model with a collection-like interface while abstracting the database. The domain never knows about SQL or document stores; it only knows about repositories.

- **Reversibility / sequencing** — the architectural principle of ordering decisions so the least-reversible and most-depended-upon boundaries are settled first, and cheaper, more local decisions are deferred until the cost of being wrong is low.

- **Semantic boundary** — a boundary defined by meaning and language rather than by deployment topology. A bounded context is a semantic boundary first; whether it becomes a deployment boundary (a separate service) is a later, separate decision.

- **Self-validation** — the design where a type enforces its own invariant at construction time, refusing to be created in an invalid state (e.g., a DateRange that throws if end precedes start). Self-validation removes the need for scattered defensive checks throughout the codebase.

- **Separate ways** — the deliberate decision that two contexts will not integrate with each other at all, because the cost of integration exceeds its benefit and each context can solve the overlapping need independently. It is a legitimate, under-used option on the context map.

- **Shared kernel** — an integration pattern where two bounded contexts jointly own a small shared model or library. The high coupling of shared ownership requires tight coordination and a joint deployment process; it is justified only when the shared concepts are genuinely inseparable.

- **Steelmanning** — stating an opposing position (such as "just build a CRUD app") in its strongest and most honest form before deciding whether it wins. Steelmanning guards against over-applying DDD where a transaction script would be cheaper and simpler.

- **Strategic DDD** — the high-leverage half of Domain-Driven Design: identifying subdomains and their competitive classification, drawing bounded contexts, building the context map, and aligning context ownership with team structure. Strategic DDD is where the largest architectural returns come from.

- **Subdomain** — a distinct, coherent area within the overall domain, classified by its competitive value to the business as core, supporting, or generic. Subdomain classification guides where to invest deep modeling effort and where to buy or simplify.

- **Supporting subdomain** — a necessary, somewhat custom area of the domain that does not differentiate the business; it supports the core but is not the source of competitive advantage. It deserves real investment but not the depth of modeling reserved for the core domain.

- **Tactical DDD** — the building-block patterns of Domain-Driven Design: entities, value objects, aggregates, repositories, and domain events. Tactical rigor pays off in the core domain; applying it uniformly to generic or supporting subdomains is usually over-engineering.

- **Team topology** — the deliberate arrangement of team ownership and communication paths so that, given Conway's Law, the resulting software architecture matches the desired context map. Team topology is the organizational lever for strategic DDD.

- **Temporal coupling** — the dependency created when one component must be available at the exact same moment as another, as in a synchronous HTTP call. Temporal coupling makes systems fragile under partial failure and is one reason domain events and async integration are preferred across context boundaries.

- **The central tradeoff** — see *Central tradeoff*.

- **Transaction script** — a simpler, procedural design where a single procedure handles a use case end-to-end without a rich domain model. It is a legitimate, cheaper alternative in areas where the invariants are trivial and the modeling investment would not pay off.

- **Translation layer** — code at a context seam that converts data and concepts between two contexts' models. Translation layers are the recurring cost of having multiple models; an anti-corruption layer is a translation layer with deliberate defensive intent.

- **Translation tax** — the recurring cost paid whenever the same concept is named differently across PM speech, the database schema, the API contract, and the code, with bugs hiding in the gaps between names. The ubiquitous language eliminates this tax by forcing one term to be used everywhere.

- **Ubiquitous language** — a single rigorous vocabulary shared by developers and domain experts, where each term has one agreed meaning and that exact term appears in the code, the tests, the documentation, and conversation. It is valid within one bounded context; the same word may legitimately carry a different meaning in another context.

- **Upstream/downstream** — the direction of a context-to-context relationship: the upstream context sets the contract or model, and the downstream context lives with it. The upstream has more power in the relationship; the patterns (conformist, customer/supplier, ACL) describe how the downstream manages that asymmetry.

- **Value object** — a domain object defined wholly by its attributes, interchangeable with any other value object that has the same attribute values, ideally immutable, and compared by value rather than by identity. A Money value of $10 USD is the same as any other $10 USD; there is no meaningful "which one."
