# Lesson 1 — The Model Is the Point

> **The folder called "services" does not know what your company does**: DDD organizes code around the business domain rather than technical layers, and the model — a deliberate, purposeful simplification — is what makes that possible.

**Tier:** Beginner  ·  **Lesson handle:** A half-page that names a system's domain, sketches its 5–8 core model concepts, and classifies each major area as core, supporting, or generic with a one-sentence justification.

---

## Intuition

Imagine you are a tourist in a city you have never visited. You pull up a map on your phone, and you get two choices. The first is a satellite image — every rooftop, every alley, every parking garage rendered in full photographic detail. The second is a subway map — color-coded lines, labeled stops, little circles where you transfer, and almost nothing else.

If you want to know whether there is a skylight on the building at the corner of Fifth and Main, you need the satellite image. But if you want to know how to get from the airport to the museum district, the satellite image will bury you. The subway map is useful *because* it discards the streets. The cartographer made a deliberate choice about what matters for the purpose at hand — getting from A to B on the rail network — and threw out everything else. The map is not wrong about the city. It is a purposeful simplification of the city, built for a specific job.

A domain model is a subway map. It is not a complete or perfectly accurate picture of the business. It is the set of concepts, rules, and relationships the code needs to embody in order to do its job. Pick the wrong things to include, and the code will be confused and rigid. Pick the right things — with the help of the people who actually understand the business — and the code will feel like it was grown in the same soil as the problem it solves.

The alternative to a deliberate model is not "no model." It is an accidental one. When you organize code into `controllers/`, `services/`, and `repositories/` and put the business logic wherever it fits, you do produce a model — it is just a model of your database schema and your HTTP request cycle, not your domain. Business concepts get smeared across every layer. The concept of a "loan application moving through underwriting" does not live anywhere you can point to. It lives in a chain of calls across a controller, three service methods, and a handful of SQL queries, stitched together by nothing except the programmer's memory.

That is the problem DDD exists to solve.

---

## What's actually happening

### Domain versus model

These two words get conflated constantly, and the distinction matters from the start.

The **domain** is the problem space. It is the real-world activity the software is meant to support: lending money, routing parcels, processing insurance claims, scheduling medical appointments. The domain exists whether you write software or not. Banks were lending money before computers existed. The domain is out there in the world, with its own rules, its own vocabulary, its own practitioners.

The **model** is the chosen representation. It is the set of concepts you decide to make explicit in the code — the entities, the rules, the relationships, the processes — selected and shaped for the specific purposes of your software. The model lives inside the codebase. It is not the whole domain; it cannot be. It is a specific angle on the domain, chosen deliberately.

This distinction matters for a practical reason: you cannot model everything. Every choice to include a concept in the model is also a choice to simplify or exclude something else. A medical scheduling system might model "appointment slots" as simple time blocks, ignoring the physical room layout entirely — until the day a new requirement arrives about rooms with specialized equipment. At that point, the model needs to grow. The domain always had rooms. The model chose not to represent them until they became relevant.

The discipline of domain-driven design is largely the discipline of making those choices consciously, in collaboration with the people who understand the domain, and revisiting them as the software's purposes evolve.

### The technical-layer trap

Most developers learn to structure code in layers: presentation, application, domain (sometimes), infrastructure. There is nothing wrong with layers as a tool for managing dependencies. The trap is when the layer names become the organizing principle for *thinking about the system*, and the business concepts become second-class citizens that have to fit themselves into whatever the layer structure allows.

You have seen this codebase. It has a `UserService` that handles registration, login, profile updates, password reset, subscription billing, and the logic for what a user is allowed to see. It has an `OrderService` that handles order creation, payment, fulfillment, cancellation, and the special rules about backorders. None of the business concepts — a user's subscription state, the conditions under which an order can be cancelled — have a home. They are behavior attached to a data-bag class, or worse, a static method on a util class nobody owns.

When someone asks "where does the rule that a premium subscriber gets a 48-hour cancellation window live?" the answer is "somewhere in `OrderService`, around line 340, unless some of it is in `UserService` — check both." That is the translation tax being charged, in developer time and in bugs.

DDD flips the organizing principle. The question is not "which service handles this HTTP request?" The question is "what concept from the domain does this belong to, and what are the rules around it?" The layer structure still exists — you still need something to handle HTTP, and something to talk to the database — but it serves the model rather than owning it.

### The payoff: localized change

The concrete promise of domain-centric design is not that the code is prettier or that it follows some aesthetic principle. The promise is that *a business change becomes a localized code change*.

Take a billing system. The initial requirement: customers pay monthly. The new requirement: customers can now choose annual billing, with a 10% discount.

In a system organized around technical layers, this change touches: the UI form (add a toggle), the request handler (parse the new field), the user service (store the preference), the subscription service (calculate differently), the billing service (charge differently), the invoice service (display differently), the email service (notify differently), the reporting queries (aggregate differently). Each of those is a different file, a different team, a different pull request, a different opportunity for a bug to hide in the seam.

In a system organized around the domain, the concept "billing cycle" is a first-class model concept. It has a home. The rules about how the discount is calculated live there. Many of those downstream consumers — the invoice display, the email, the reporting — consume the model's output rather than recalculating it themselves. The change is still not trivial, but it has a center of gravity. You know where to start.

This is not magic. It is a consequence of the code's structure reflecting the business's structure. When business structure changes, code structure changes with it, and the boundary of the change is bounded by the boundary of the concept.

### A spectrum, not a binary

Domain-centric design is not a switch you flip. There is a spectrum, and most real systems sit somewhere in the middle.

At one end is the **anemic domain model**. The objects that represent domain concepts — `Order`, `Customer`, `Invoice` — are pure data bags: fields, getters, setters, and nothing else. All of the actual behavior lives in service classes. The objects are just DTOs that happen to have the right names. This approach is common because it maps directly onto a database schema, it is easy to understand at a glance, and it feels "clean" at small scale. The cost is that business rules have no home. They scatter.

At the other end is a **rich domain model** where domain objects contain their own behavior. An `Order` knows how to apply a discount. A `LoanApplication` knows how to advance through its approval states. A `Shipment` knows whether it is late. The rules live with the things they are rules about. This approach requires more upfront thinking about what the concepts are and what they do. It pays off when the rules are complex and likely to change.

In between are many practical middle grounds. A system might have rich models for its most complex concepts and use simple CRUD patterns for simpler ones. That is not inconsistency — it is appropriate investment. The goal is never "apply every DDD pattern everywhere." The goal is "give business concepts a clear home, proportional to their complexity and importance."

Understanding this spectrum is important because it helps you avoid two opposite mistakes. The first is concluding that because your system uses data classes and service methods, DDD is irrelevant to you. The spectrum insight says: you can start moving toward model-centricity incrementally, wherever the cost of anemia is highest. The second mistake is concluding that because you are doing DDD, every object needs rich behavior. It does not. Simple things should stay simple.

### Subdomain classification: the most important strategic decision you make early

A large system almost never has one uniform domain. Even a company that does one thing has different *areas* of that one thing, and those areas have very different characters. DDD calls these areas **subdomains**, and classifying them is the highest-leverage early decision you can make, because it tells you where to spend your modeling effort.

**Core domain** is the part of the business the company actually competes on. It is what makes the company different from its competitors. For a lending company, it might be the risk-scoring model and the loan origination workflow. For a logistics company, it might be the route-optimization and fulfillment choreography. The core domain is almost always smaller than people expect. It is rarely the whole system. But it is where complexity is essential, where the rules are subtle and subject to expert disagreement, and where getting the model wrong costs money in a direct and visible way. This is where you invest in a rich model, in deep collaboration with domain experts, in careful naming, in ongoing refinement.

**Supporting subdomain** is necessary but not differentiating. It is custom work — you cannot just buy it off the shelf — but it does not make you better than your competitors. In a lending system, the customer notification system might be a supporting subdomain: it needs to be built, it has some business-specific logic about what triggers what, but no one chooses your loan product because of how good your emails are. Invest here proportionally. Get it working correctly. Do not over-engineer it. A transaction script or a simple CRUD module is often the right answer for a supporting subdomain.

**Generic subdomain** is a necessary capability that is completely undifferentiated. Authentication, PDF generation, email delivery, CSV export, audit logging. These are things every software system needs, but no one competes on them. The right answer for a generic subdomain is almost always "buy it" — use an existing library, a SaaS provider, a platform service. If you must build it, keep it as thin and boring as possible. A generic subdomain that gets treated like a core domain is a common and expensive mistake. It consumes modeling energy that would pay off much more in the core.

The classification drives everything downstream. It tells you how much modeling discipline to apply in each area. It tells you which parts of the codebase warrant slow, careful design sessions with domain experts and which parts warrant a one-hour implementation. It tells you, when resources are constrained, where to cut and where to hold firm. Rung 8 of this ladder returns to this question in depth — by then you will have the full vocabulary of strategic versus tactical DDD to reason about it precisely. But the intuition is simple: **not all code is equally important to the business, and the code structure should reflect that.**

### What DDD is not

A few common misconceptions, cleared early so they do not cause confusion later.

DDD is not a framework. There is no library you install that makes your code domain-driven. The patterns described in the DDD literature — entities, value objects, aggregates, repositories, domain services — are design patterns, not framework features. They require judgment about when to apply them, not a configuration file.

DDD is not a folder layout. Renaming `services/` to `domain/` does not make your code domain-driven. The substance is in what the objects know and do and how the concepts relate, not in the directory names.

DDD is not a mandate to use every pattern. The patterns are a toolkit. A beginner mistake is to apply all of them everywhere because the book says so. The expert move is to know which patterns solve which problems and apply them proportionally. Simple CRUD is a legitimate and often correct design for simple things.

DDD is not a one-time activity. The model is a hypothesis about what the domain requires. As the software and the business evolve, the model should evolve with it. A model that was right two years ago may have been right for the domain then and wrong for the domain now. The ongoing work of refining the model in response to new understanding is as much a part of DDD as the initial design.

---

## The workflow (copy this)

Use this sequence the first time you encounter a new system or codebase, or when you are starting something from scratch.

1. **Name the domain in one sentence.** Not the system — the domain. "The domain is residential mortgage lending, specifically the process of application, underwriting, and closing." If you cannot name it without referencing the technology, try again.

2. **Spend 30–60 minutes with someone who knows the business.** Ask them to walk you through what happens, in their words. Do not map their words onto your database schema or your existing class names. Listen for the nouns they use repeatedly, the verbs that describe state changes, the conditions and exceptions that govern decisions. Write them down verbatim.

3. **List 5–8 candidate model concepts in the expert's vocabulary.** Not `UserRecord` or `OrderDTO` — those are technical artifacts. The expert's vocabulary: `LoanApplication`, `UnderwritingDecision`, `BorrowerProfile`, `PropertyAppraisal`, `ClosingPackage`. If you cannot get 5–8 distinct concepts, you either have not talked to the right person yet or the domain is genuinely simple (in which case DDD may be overkill).

4. **Sketch the high-level boundaries.** Look at the list and ask: which of these belong together because they change for the same reasons and are governed by the same rules? Which feel like they belong to different parts of the business? Draw loose circles around clusters. These are your first-draft subdomain sketches — they will change, but having something explicit is better than nothing.

5. **Classify each cluster.** For each sketched boundary, ask three questions: Does this area differentiate the business from competitors? Could we buy an off-the-shelf solution for this? How much would a mistake here cost in real business outcomes? Core domains score high on the first question and the third, low on the second. Generic subdomains score high on the second. Supporting subdomains land in the middle.

6. **Write down the classification with a justification.** One sentence per area explaining why it is core, supporting, or generic. This forces you to be honest. "Risk scoring is core because it is the primary determinant of our loan pricing, and our proprietary model is the main reason borrowers choose us" is a real justification. "We called it core because it seemed important" is not.

7. **Sanity-check against team intuition.** Show the classification to two or three other people on the project, including at least one non-engineer if possible. The classification should not be surprising to people who understand the business. If someone says "wait, you put document management as generic? We have a whole team dedicated to it," that is a signal worth investigating.

---

## Produce the artifact

The deliverable for this lesson is a domain sketch: one half-page that names the domain, lists the core model concepts, and classifies each major area. Here is a template.

```
DOMAIN SKETCH
=============

Domain (one sentence):
  [The domain is _______, specifically _______.]

Core Model Concepts (5–8, in the domain expert's words):
  1. [Concept name] — [one-sentence description of what it represents]
  2. [Concept name] — [one-sentence description]
  3. [Concept name] — [one-sentence description]
  4. [Concept name] — [one-sentence description]
  5. [Concept name] — [one-sentence description]
  (add up to 3 more as needed)

Subdomain Classification:

  Area                 | Class      | Justification (one sentence)
  ---------------------|------------|-------------------------------
  [Name of area]       | Core       | [Why it differentiates]
  [Name of area]       | Supporting | [Why it is custom but not differentiating]
  [Name of area]       | Generic    | [Why it should be bought or kept trivial]
  (add rows as needed)

Notes / open questions:
  - [Anything that felt unclear during this exercise]
  - [Concepts that came up in expert conversation but did not fit neatly]
```

Here is a filled example for a hypothetical residential lending platform:

```
DOMAIN SKETCH
=============

Domain (one sentence):
  The domain is residential mortgage origination — the process by which
  a borrower applies for a home loan, is assessed for creditworthiness,
  and receives a loan decision and closing package.

Core Model Concepts:
  1. LoanApplication — the borrower's request for a mortgage, with
     all supporting data, progressing through workflow stages.
  2. UnderwritingDecision — the formal assessment of risk and the
     approve/deny/counter-offer outcome.
  3. BorrowerProfile — the credit and financial snapshot of the
     individual seeking the loan.
  4. PropertyAppraisal — the estimated value and condition of the
     collateral property.
  5. RateLock — the borrower's right to a specific interest rate for
     a defined window.
  6. ClosingPackage — the set of documents executed at settlement
     to transfer ownership and establish the lien.

Subdomain Classification:

  Area                   | Class      | Justification
  -----------------------|------------|--------------------------------------------
  Loan origination       | Core       | Proprietary risk model drives pricing
                         |            | advantage; complex, expert-defined rules.
  Document management    | Supporting | Custom workflow needed, but document
                         |            | storage is not a competitive differentiator.
  Borrower notifications | Supporting | Business-specific triggers, but no one
                         |            | picks us for email quality.
  Authentication & IAM   | Generic    | Standard OAuth flows; should use a
                         |            | managed identity provider.
  PDF generation         | Generic    | Off-the-shelf; no custom rules involved.

Notes / open questions:
  - "Rate lock" came up repeatedly in expert conversation; unclear whether
    it belongs inside LoanApplication or is its own aggregate — revisit.
  - Compliance reporting was mentioned but not classified; may be its own
    supporting subdomain once we understand the rules better.
```

The artifact does not need to be polished. It needs to be honest and explicit. The open questions section is as valuable as the classifications, because it surfaces what you do not yet know.

---

## Pitfalls

**Pitfall 1: Treating the model as the data schema.**
The model and the database schema are not the same thing, and conflating them is one of the most common and costly mistakes in early DDD work. The schema is an implementation detail that serves the model, not the other way around. If you find yourself deciding that a concept does not belong in the model because "there is no table for it," you have the relationship backwards. The model should drive what gets stored, not the other way around.
*The tell:* your class names end in `Record`, `Row`, or `Entity` (in the JPA sense), and they map one-to-one with database tables.
*Fix:* name model concepts after what they represent in the domain — `LoanApplication`, not `LoanApplicationRecord` — and derive the schema from the model, not the reverse.

**Pitfall 2: Gold-plating a generic subdomain.**
It is easy to fall in love with a problem that is familiar or technically interesting, even when it is not what the business competes on. Developers who have built notification systems before may find themselves designing a sophisticated rules engine for email triggers when a simple config-driven mailer would do.
*The tell:* you are writing a requirements doc for a subdomain that could be replaced by a third-party service tomorrow, and the doc is longer than the one for your core domain.
*Fix:* apply the classification question ruthlessly — "could we buy this?" — and if yes, seriously explore buying it. The hours saved fund deeper work on the core.

**Pitfall 3: Assuming everything is core.**
Every team wants to believe their work is critical and differentiating. This produces over-investment across the board and under-investment where it matters. A system where every subdomain is "core" is a system where the signal has been lost.
*The tell:* when you show your classification to a business stakeholder, they cannot name which area the company competes on — everything sounds equally important.
*Fix:* ask a sharper question: "If we were behind on delivery and had to cut corners somewhere, where would the business feel the pain last?" That area is probably not core.

**Pitfall 4: Confusing domain (problem) with model (representation).**
The domain is fixed by what the business does. The model is a choice you make about how to represent it in code. Treating them as the same leads to the belief that the model is "discovered" rather than "designed" — that there is one correct model waiting to be uncovered if you just talk to enough experts. In reality, different teams modeling the same domain will produce different models, all of them valid for their purposes.
*The tell:* phrases like "the real model" or "the correct domain model" — as if there were one true answer.
*Fix:* think of the model as a hypothesis. "This is our current best understanding of what the domain requires." Revisit it. Expect it to be wrong in some ways. That is normal and healthy.

**Pitfall 5: Copying another company's model.**
A competitor or an industry-standard reference architecture gives you a model that worked for someone else's purposes. Cargo-culting it into your system without understanding why those concepts were chosen can leave you with a model that does not fit your actual domain, and a codebase that speaks a language your domain experts do not recognize.
*The tell:* "We use the [Industry Standard] data model because that's the standard" — without anyone being able to explain why the standard's concepts match your specific situation.
*Fix:* use reference models as a starting point for conversation with your domain experts, not as a conclusion. Let the experts' vocabulary push back on the reference model. Where they diverge, prefer the expert.

**Pitfall 6: Skipping the domain expert conversation entirely.**
It is tempting to look at an existing codebase, read the database schema, and produce a domain sketch from that. The schema was written by engineers who had their own understanding of the domain, filtered through the requirements they received, filtered through the data model they were comfortable with. Every layer of translation lost information.
*The tell:* your domain sketch uses words that no one in the business uses. Your "LoanStatusTransitionRecord" is their "underwriting queue."
*Fix:* before finalizing any domain sketch, read it back to a domain expert sentence by sentence. Every concept they do not recognize is a signal that you are modeling the software rather than the domain.

---

## Terms used

- **Domain** — the problem space the software serves; the real-world activity the system is about, as distinct from the code that models it. A domain exists whether or not there is software: banks were making lending decisions before computers.

- **Model** — a deliberately simplified picture of the domain that the code embodies; a purpose-built selection of concepts, rules, and relationships, never the whole truth. The model is designed, not discovered; it is a hypothesis about what the domain requires.

- **Subdomain** — a distinct area within the overall domain, classified by its competitive value to the business. Most non-trivial systems have several subdomains with different characters and warranting different levels of investment.

- **Core domain** — the part of the business the company actually competes on, where modeling investment pays off most. Typically smaller than expected, always characterized by essential complexity, and always worth deep collaboration with domain experts.

- **Supporting subdomain** — a necessary, somewhat custom area that does not differentiate the business from competitors. Deserves enough investment to work correctly; does not warrant the same rigor as the core.

- **Generic subdomain** — a necessary but undifferentiated capability — auth, PDF generation, notifications — best satisfied by buying an existing solution or keeping the implementation trivially simple. Treating a generic subdomain as core is a common and costly mistake.

- **Anemic domain model** — a model whose objects hold data but no behavior, with all logic spilled into service classes; objects are data bags and services are procedure libraries. A smell in the core domain where rules are complex; sometimes a legitimate and efficient approach in simpler areas.

- **Translation tax** — the recurring cost paid whenever the same concept is named differently across layers or across teams, with bugs hiding in the mismatched seams. Model-centric design eliminates this within the model boundary.

---

## Going deeper

**Read:** The canonical introduction to these ideas is Eric Evans' *Domain-Driven Design: Tackling Complexity in the Heart of Software* — the introduction and Part I ("Putting the Domain Model to Work") cover exactly the ground of this lesson. Vaughn Vernon's *Implementing Domain-Driven Design* offers a more accessible entry point with concrete examples. For subdomain classification specifically, Vernon's *Domain-Driven Design Distilled* has a concise chapter that is worth reading alongside this lesson.

**Practice:** Take a system you have worked on recently — even a simple one — and fill out the domain sketch template from this lesson. Do not look at the code first. Write down what you *think* the domain is, the concepts you expect to find, and a classification guess. Then look at the code and see how closely the structure matches your sketch. The gap is instructive. What did the code choose to emphasize that surprised you? What did it ignore that you expected to see?

**Reflect:** Pick one service class in a system you know well and ask: "What domain concept does this class represent, and does it actually embody that concept, or does it just carry out operations on data bags?" If the class is called `SubscriptionService` but it mainly does database reads and writes with no domain logic visible, you are looking at the anemic model pattern in the wild. What would it look like if the concept of a subscription held its own rules?

**Bridge to Rung 2:** The domain sketch you just produced is expressed in words — "LoanApplication," "UnderwritingDecision," "RateLock." But which words? If you asked three engineers and two underwriters to each produce a domain sketch independently, you would get five slightly different vocabularies for the same domain. That divergence is not a curiosity. It is a tax that compounds over years. Every time a product manager says "approval" and an engineer hears "status flag" and a database column says `is_approved`, a bug can live in the gap. The next lesson — Rung 2, Ubiquitous Language — is about why the specific vocabulary of the model matters, how to forge one shared language between technical and domain experts, and what it means for that exact vocabulary to appear in the code itself.
