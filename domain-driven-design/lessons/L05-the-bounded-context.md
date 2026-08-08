# L05 — The Bounded Context

> **The strategic heart of DDD**: a bounded context is the explicit boundary within which one model and its language are authoritative — and the same word legitimately means different things on either side of that line.

**Tier:** Intermediate  ·  **Lesson handle:** A proposal of 3–5 bounded contexts for a domain where a core noun means different things to different parts of the business: each context named, its local definition of the shared noun, and a justification from linguistic friction, ownership, or rate of change.

---

## Intuition

Picture the word "bank."

A fisherman stands at the river's edge and says "I need to find a good bank." He means the sloping ground where the water meets land — a physical feature you can step on, dig into, prop a rod against.

A pilot flying a small plane into a crosswind says "I'm going to bank left." She means to tilt the aircraft around its longitudinal axis — to roll, to lean into the turn. There is no ground involved. There is no water.

A teller at a financial institution says "the bank closes at five." She means the entire organization — the building, the accounts, the charter, the vault, the staff. It is a legal entity with a routing number.

All three are using the word "bank" correctly. None of them is confused. Context does the disambiguation work automatically in ordinary human communication — we know which conversation we are in, and we apply the right meaning without thinking about it.

Now imagine you tried to build one unified definition of "bank" that served all three usages simultaneously. You would need a monster type: it would have a `slope_angle`, a `roll_degrees`, and a `routing_number`. It would carry fields meaningful to the fisherman that mean nothing to the pilot. It would carry fields meaningful to the teller that mean nothing to either. Every time the aviation authority changes the regulations around roll maneuvers, you would have to carefully not break the financial institution's deposit logic. Every time the financial institution adds a new account type, you would have to carefully not break the river-geography calculations.

That is the canonical-model trap. And it is exactly what happens to the concept of "customer" inside a growing software company — or "order," or "product," or "account" — unless you deliberately draw bounded contexts.

---

## What's actually happening

### The problem: one word, three concepts

Consider a real-world business — say, a software company that sells subscriptions. The word "customer" appears everywhere. But sit down with the people who use that word all day and you will find they are talking about subtly different things.

To the **sales team**, a customer is a lead who has moved through a pipeline. They care about the stage — is this prospect qualified? Have they seen a demo? Did they sign? The attributes that matter are the deal size, the sales rep assigned, the probability of close, and the contract terms being negotiated. A customer in sales might not have paid a single dollar yet. They are defined by their relationship to the funnel.

To the **billing team**, a customer is a payment method attached to an address attached to a subscription plan. They need to know which credit card to charge, whether it expired, what the billing cycle is, and what the invoice history looks like. They do not care about the pipeline stage. They do not care about which sales rep closed the deal. They care about whether the charge will succeed on the fifteenth.

To the **support team**, a customer is a ticket history and an entitlement. They need to know which product tier this person is on (so they know what SLAs apply), whether they have any open issues, and what their usage pattern looks like (so they can diagnose problems). They do not care about the credit card. They do not care about the pipeline stage.

These are not three views of the same thing. They are three genuinely different concepts that happen to share an English word. The attributes differ. The invariants differ. The lifecycle events differ. The team responsible for each differs. The rate at which each changes differs.

```json
// Sales context
{ "leadId": "L-2291", "pipelineStage": "Demo", "dealSize": 48000, "repId": "U-11" }

// Billing context
{ "accountId": "A-2291", "paymentMethod": { "last4": "4242" }, "billingCycle": "monthly" }

// Support context
{ "supportAccountId": "S-2291", "entitlementTier": "Pro", "openTickets": 2 }
```
*Three shapes, one English word — each is a complete and correct model of "customer" inside its own context.*

### The definition

A **bounded context** is an explicit boundary within which a single model and its ubiquitous language are consistent and authoritative, and outside which they do not apply.

Inside the Sales context, "customer" means the lead-with-pipeline-stage. That definition is precise, agreed upon, enforced in the code, and used by everyone who works inside that context. Nobody inside the Sales context is confused about what a customer is.

Inside the Billing context, "customer" means the payment-method-with-subscription. That definition is equally precise, equally enforced, and equally unambiguous — within Billing.

The key insight is that both definitions are correct. There is no contradiction. The word carries different meaning in different contexts, exactly as "bank" does for the fisherman and the teller. The bounded context is the mechanism that makes this legitimate rather than chaotic. It gives you a place to say "within here, this word means this, and we mean it rigorously."

### The canonical-model trap

The tempting alternative is to build one universal customer schema. Call it the Master Customer Record. It starts reasonable: a name, an email, a billing address. Then sales wants to add pipeline fields. Fine. Then billing wants to add payment methods. Fine. Then support wants to add ticket counters. Fine. Then product wants to add feature flags. Then analytics wants to add cohort assignments. Then legal wants to add consent records.

Within six months you have a table with sixty columns and a corresponding domain object with sixty fields, most of which are null for any given use case. Every team has to coordinate every schema migration with every other team because they all touch the same table. A change to the billing address validation logic has to be carefully reviewed to make sure it does not break the pipeline stage transitions. A new sales field has to be deployed in a way that does not disrupt the nightly billing run.

This is the **canonical model**, also called the god-object. It couples every team through a shared data structure. It serves no one particularly well because it is trying to serve everyone simultaneously. The thing that was supposed to simplify — one model, one truth — has become the most fragile part of the architecture.

The bounded context is the cure. Instead of one model that grows to serve everyone, you have several smaller models, each of which serves its own context exactly right, with translation happening at the seams between them. Yes, that means the word "customer" lives in three places. That is not a mistake. That is the deliberate duplication that buys you independent evolution.

### Semantic boundary first, deployment boundary second

This is one of the most important — and most misunderstood — points in all of DDD.

A bounded context is a **semantic boundary**. It is defined by meaning and language. It is the boundary within which one vocabulary is consistent and one model is authoritative.

A bounded context is not inherently a service. It is not a microservice, a container, a database, or a deployment unit. It might eventually become one — and in many architectures it does. But that is a separate decision, made later, for operational reasons.

A bounded context can be a cleanly separated module inside a monolith. It can be a package, a namespace, a folder with hard internal conventions. The Sales module and the Billing module can live in the same codebase, deployed together, sharing a process — as long as the code inside each module does not reach across the boundary to use the other's internal model directly.

The value of the context is the isolation of meaning, not the isolation of deployment. If you draw semantic boundaries well inside a monolith, you can later extract a context into its own service along exactly those seams — and the extraction will be clean, because the seam was real. If you try to create microservices without first establishing real semantic boundaries, you get a distributed monolith: services that are physically separate but still tightly coupled through a shared model, paying all the operational cost of distribution with none of the isolation benefit.

Start by asking: "where does this word mean something different?" Draw the boundary there. Decide about deployment separately, later, when you have operational reasons.

### Signals: where to draw the lines

Three signals reliably indicate that a context boundary belongs here.

**Linguistic friction** is the most direct signal. When the same term means different things to different people — or when different teams use different terms for what is nominally the same thing — there is a seam. You feel this in meetings. Someone says "customer" and someone else says "wait, do you mean an active subscriber or someone in the trial?" That moment of disambiguation is the boundary making itself known. Write it down.

**Team ownership** is the second signal. If a genuinely separate team is responsible for a part of the domain — they own the roadmap, they do the deployments, they are paged when something breaks — that is a natural context boundary. Conway's Law tells us that software architecture tends to mirror team structure. You can use that prescriptively: align your context boundaries with team boundaries, and let each team own one coherent model.

**Rate of change** is the third signal. If one part of the domain changes rapidly (sales strategy changes quarterly as the business experiments with pricing) and another part changes slowly (core billing logic is stable for years), they have different change cadences. Keeping them in the same model means the fast-changing part constantly disturbs the stable part. Separate them, and each can evolve at its own pace.

These signals often arrive together. The part of the domain with the most linguistic friction tends to be the part with distinct team ownership and a different rate of change. When all three signals point at the same place, you have found a real seam.

### The trade, stated plainly

Drawing bounded contexts is not free. It is a deliberate exchange.

What you **buy**: each context can evolve its model independently. The Billing team can add a new payment provider without touching the Sales team's pipeline logic. The Support team can restructure ticket history without running it past Billing. Changes are local. Teams move faster because their sphere of concern is smaller and cleaner.

What you **pay**: the shared concept now exists in several places. The word "customer" lives in three models. When something changes about the fundamental identity of a customer — say, the company merges with another and customer IDs need to be reconciled — that change has to be made in three places and translated across the seams between them. You also pay the cost of building and maintaining those translation layers. You pay the cognitive cost of knowing which model you are working in at any moment.

This trade is real. It is not a magic trick where you get independent evolution for free. The price is deliberate duplication and explicit translation. Most teams who feel the pain of the canonical god-object find that the trade is worth it — but you should go in with eyes open.

### The spectrum: one model to many

The right number of contexts is not "as many as possible." There is a spectrum, and both extremes have costs.

At one end: a single monolithic model covering the whole domain. This is simple when the domain is small, when a single team owns everything, and when the vocabulary is genuinely consistent throughout. A two-person startup building their first product often has no real linguistic friction — "customer" means the same thing to everyone because everyone is sitting at the same table. Splitting into contexts before that friction exists is premature and adds complexity without benefit.

At the other end: extremely fine-grained contexts, one for every subdomain, every team, every service. This can produce contexts so small that their models are almost trivial, while the translation overhead between them becomes substantial. The cost of keeping twenty integration contracts synchronized can exceed the benefit of independent evolution.

The right answer is to draw boundaries where the signals are real. When you feel genuine linguistic friction, when a genuinely separate team owns a piece, when the change rates genuinely diverge — draw the line. Where those signals are absent, keep things together.

### How this connects to earlier rungs

Entities, value objects, and aggregates — the building blocks from Rungs 3 and 4 — are always defined **inside a context**. There is no globally correct answer to whether "customer" is an entity or a value object, or what invariants it must maintain. Those answers depend on which context you are in.

In the Sales context, a customer (the lead) is almost certainly an entity: it has a continuous identity, it moves through pipeline stages, it accumulates a history of interactions. The deal has its own aggregate with its own invariants.

In the Billing context, the customer-as-payment-method might look quite different. The payment method itself might be modeled as a value object (defined purely by its attributes — card number, expiry, CVV), while the billing account is an entity.

In the Support context, the customer-as-ticket-history is an entity, but the invariants enforced around it are completely different from either of the above.

The same business concept produces different models in different contexts. This is not inconsistency. It is precision. Each model is exactly right for its context, rather than approximately right for all contexts.

---

## The workflow (copy this)

Use this sequence whenever you are trying to draw bounded context boundaries for a domain.

**Step 1: Find the overloaded core noun.**
Start by identifying a concept that appears everywhere in conversation about the domain and seems to mean something slightly different depending on who you are talking to. "Customer," "order," "account," "product," and "user" are common suspects. You do not need to find all of them at once. Start with one.

**Step 2: List its incompatible meanings.**
Interview or observe the different teams or domain experts who use this word. For each group, write down: what attributes matter to them about this concept? What events in its lifecycle matter? What invariants must hold? What decisions do they make about it? Do not try to reconcile the meanings yet. Just collect them honestly.

**Step 3: Group meanings by team, language, and change rate.**
Now look at the list of meanings and apply the three signals. Which meanings belong to the same team? Which groups of attributes form a coherent vocabulary that makes sense without borrowing from another group? Which meanings change together and which change independently? Draw circles around the groups.

**Step 4: Name the contexts.**
Give each group a short, clear name that describes what that part of the business does. "Sales," "Billing," "Support," "Fulfillment," "Catalog," "Identity" — names that a business person would recognize. Avoid technical names ("UserService," "DataLayer") because bounded contexts are business concepts, not technical layers.

**Step 5: Write each context's local definition.**
For each context, write one or two sentences defining what the shared noun means inside that context. Be specific about the attributes that matter and the invariants that hold. This local definition becomes part of the context's ubiquitous language.

**Step 6: Justify each boundary.**
For each boundary you have drawn, write one sentence justifying it using the signals: linguistic friction, team ownership, or rate of change. If you cannot write that sentence, the boundary may not be real — reconsider whether two contexts should be one.

**Step 7: Identify the seams.**
Look at each context boundary and ask: where does one context need information from another? That is a seam. Mark it. You will design the integration across each seam in the next rung.

---

## Produce the artifact

The artifact for this lesson is a bounded context proposal. Here is the template:

```
BOUNDED CONTEXT PROPOSAL
Domain: [name of the domain you are working in]
Shared noun under analysis: [the overloaded term, e.g. "Customer"]

---

Context 1: [Context Name]
Local definition of "[shared noun]":
  [1-3 sentences. What does this concept mean here? What attributes matter?
   What lifecycle events? What invariants?]

Justification:
  [1-2 sentences. Which signal(s) apply — linguistic friction, team ownership,
   rate of change — and why does this boundary belong here?]

---

Context 2: [Context Name]
Local definition of "[shared noun]":
  [...]

Justification:
  [...]

---

Context 3: [Context Name]  (add Context 4, 5 as needed)
Local definition of "[shared noun]":
  [...]

Justification:
  [...]

---

Known seams (where contexts must integrate):
  - [Context A] needs [what] from [Context B] when [triggering event]
  - [Context B] needs [what] from [Context C] when [triggering event]
  (These will be designed in Rung 6.)
```

A worked example for the software subscription company:

```
BOUNDED CONTEXT PROPOSAL
Domain: Software subscription business
Shared noun under analysis: "Customer"

---

Context 1: Sales
Local definition of "Customer":
  A prospect or account that has moved through the sales pipeline. Defined
  by pipeline stage (Lead, Qualified, Demo, Negotiation, Closed-Won,
  Churned), assigned sales rep, deal size, and contract terms. May not
  have made any payment. Invariant: a customer cannot move backward in
  the pipeline without an explicit rep action recorded.

Justification:
  Linguistic friction — sales staff define "customer" entirely around
  funnel position, a concept meaningless to billing or support. Owned by
  the sales team, whose roadmap evolves rapidly with go-to-market strategy.

---

Context 2: Billing
Local definition of "Customer":
  A billing account with one or more active payment methods, a subscription
  plan, and an invoice history. Defined by the ability to be charged
  successfully on the billing cycle. Invariant: a billing account must
  have at least one non-expired payment method to remain in "active" status.

Justification:
  Linguistic friction — billing staff do not think in terms of pipeline
  stages; they think in terms of charge success and subscription state.
  Owned by the finance/billing team. Changes slowly relative to sales;
  billing logic is stable for years.

---

Context 3: Support
Local definition of "Customer":
  A support account with an entitlement tier, a ticket history, and a usage
  profile. Defined by which product features they are entitled to (determines
  SLA) and their history of issues. Invariant: entitlement tier must
  correspond to a valid active subscription in Billing (validated at ticket
  open, not stored locally).

Justification:
  Linguistic friction — support engineers think in terms of entitlements
  and issue history, not payment methods or pipeline stages. Owned by the
  support engineering team. Evolves at its own rate as support tooling and
  SLA tiers change.

---

Known seams:
  - Sales needs customer identity confirmed by Billing when a deal closes
    (to confirm the account was actually created and billed)
  - Support needs entitlement tier from Billing when a ticket opens
    (to determine SLA)
  - Billing needs no information from Sales or Support to do its core work,
    but publishes "SubscriptionActivated" and "SubscriptionCancelled" events
    that both consume
```

---

## Pitfalls

**Pitfall 1: The canonical god-object** — "We should have one true Customer so there's a single source of truth."

The tell: every team's needs are accommodated by adding more nullable columns to a shared schema. Migrations require cross-team coordination. The object has dozens of fields that are null for any given use case.

Fix: accept that the shared concept legitimately has different meanings in different contexts. Name the contexts. Write separate models. Build translation at the seams. "Single source of truth" is a goal worth having for facts that are genuinely shared (a customer's legal name, their account ID); it is not a reason to merge models that are genuinely different.

---

**Pitfall 2: Drawing contexts by technical layer instead of language** — "We have a frontend context, a backend context, and a database context."

The tell: your context names are "API," "Service," "Repository," "Frontend," or similar technical terms. The same business concept appears identically in all of them.

Fix: contexts are business concepts, not technical layers. A layered architecture (controller, service, repository) is fine, but layers are not contexts. Ask where the language changes, not where the technology changes.

---

**Pitfall 3: Treating context equals microservice, prematurely** — "We have four bounded contexts, so we should have four microservices."

The tell: you begin extracting services before you have stable boundaries, clean seams, and operational maturity. The result is services that share a database or call each other synchronously on every request — a distributed monolith.

Fix: start with a modular monolith. Get the semantic boundaries right inside one codebase. Prove they are real by watching changes stay local. Extract to services only when you have independent deployment, team, or scaling requirements that justify the operational overhead.

---

**Pitfall 4: Ignoring team ownership** — "The boundaries look right on the whiteboard, but two different teams own code on both sides of the line."

The tell: context boundaries cut across team ownership, so changes to one model require coordination with the other team anyway, defeating the purpose of the boundary.

Fix: Conway's Law is real. A context boundary that does not align with a team ownership boundary will be eroded by the daily reality of who reviews whose pull requests. Align contexts with teams, or align teams with contexts — but they must match.

---

**Pitfall 5: One shared database re-coupling "separate" contexts** — "We have separate services, but they share a PostgreSQL database with foreign keys across the tables."

The tell: the Sales service has a foreign key referencing the Billing service's `customers` table. Schema migrations to the billing table break the sales service. You cannot deploy them independently.

Fix: each context should own its own persistence. Other contexts reference by identity (a customer ID as a value object) rather than by a database-level foreign key. The context boundary extends into the data layer. Duplication of some data across contexts is the explicit price of the boundary; it is not a mistake to be fixed.

---

**Pitfall 6: Over-splitting into too many fine-grained contexts** — "Every aggregate should be its own context."

The tell: you have fifteen contexts in a domain that four engineers own, with integration contracts that take more time to maintain than the business logic inside each context.

Fix: draw boundaries only where the signals are strong. Linguistic friction, team ownership, and rate of change should all be present. A context with no genuine linguistic friction from its neighbors, owned by the same team, changing at the same rate — that is not a separate context. Keep it together.

---

## Terms used

- **Bounded context** — an explicit boundary within which a single model and its ubiquitous language are consistent and authoritative, and outside which they do not apply. The central organizational concept of strategic DDD.

- **Canonical model (god-object)** — the anti-pattern of forcing one universal model of a shared concept across the whole organization. Coupling every team through a shared data structure, it serves no one well and makes change expensive everywhere.

- **Semantic boundary** — a boundary defined by meaning and language rather than by deployment or technical layer. A bounded context is a semantic boundary first; whether it becomes a deployment boundary is a separate, later question.

- **Linguistic friction** — the signal that a context boundary is needed: the same term meaning different things, or different terms for what is nominally the same thing, across different parts of the business. Felt as the need to disambiguate in conversation.

- **Rate of change** — how quickly a part of the model evolves. Differing rates between two parts of the domain are a signal that a context boundary belongs between them, so the fast-changing part does not disturb the stable one.

- **Deliberate duplication** — the intentional repetition of a shared concept across multiple contexts, accepted as the price of independent evolution. Not a mistake; a design decision.

- **Modular monolith** — a single deployable unit cleanly separated into modules along bounded-context lines. The honest intermediate step: semantic isolation without the operational overhead of distribution.

- **Distributed monolith** — the anti-pattern of services that are physically separate but still tightly coupled through a shared model or database. Pays all the cost of distribution with none of the isolation benefit.

- **Ubiquitous language** — the single rigorous vocabulary shared by developers and domain experts inside one bounded context, where each term has one agreed meaning and that exact term appears in the code.

- **Translation layer** — code at a context seam that converts one context's model into the form another context needs. The recurring maintenance cost of having multiple models.

- **Conway's Law** — the observation that an organization produces software whose structure mirrors its communication structure. Used prescriptively: align context boundaries with team boundaries to make the architecture stable.

- **The central tradeoff** — bounded contexts buy the ability to change one domain area without breaking others, paid for with upfront modeling cost, deliberate duplication, and translation at the seams.

---

## Going deeper

**Read:**
The concept of bounded contexts is laid out in Eric Evans's *Domain-Driven Design* (the "Blue Book"), particularly the chapters on context mapping. Vaughn Vernon's *Implementing Domain-Driven Design* treats the same material with more explicit implementation guidance. The essay collection *Domain-Driven Design Distilled* (also Vernon) is a shorter entry point.

**Practice:**
Take a domain you know well — your current codebase, a side project, a business you are familiar with — and identify one overloaded noun. Write the bounded context proposal using the template above. Do not worry about whether you will implement the boundaries yet. Just practice the act of naming meanings, grouping them by signal, and writing local definitions.

Then look at an existing codebase and ask: where does the current code treat one concept as though it has a single universal meaning? What would the model look like if you split it along the seams you find?

**Bridge to Rung 6:**
You now have contexts with local models. Those contexts do not exist in isolation — they must exchange information. The Sales context needs to tell the Billing context when a deal closes. The Support context needs to know the entitlement tier that Billing controls. These integration relationships are the subject of context mapping. Rung 6 introduces the vocabulary for describing those relationships — upstream and downstream, shared kernel, customer/supplier, conformist, anti-corruption layer — and the crucial question of how to prevent one context's model from leaking into and corrupting another's. That translation at the seam is not free, and it is not arbitrary; there are standard patterns for it, and choosing the right one depends on the power dynamic between teams and the stability of the interface.
