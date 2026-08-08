# Lesson 8 — Strategic vs Tactical, and Where to Spend

> **Effort spent exactly backwards**: the team that builds beautiful aggregates for its notification system while shipping its core pricing engine as a bag of getters and setters has learned the patterns but missed the point.

**Tier:** Advanced  ·  **Lesson handle:** A spend map — every subdomain and bounded context in your system classified as core, supporting, or generic, with an assigned tactical investment level (rich model / transaction script / buy), and every place the current code over- or under-invests flagged.

---

## Intuition

Imagine a restaurant that insists on hand-sewing its own linen napkins, growing its own wheat for bread, and distilling its own cleaning products — but then buys frozen, pre-portioned entrees from a catering wholesaler and heats them in a microwave before the plate hits the table. The napkins are exquisite. The cleaning chemicals work. But the thing the restaurant actually competes on — the food — is an afterthought.

The absurdity is obvious in the restaurant, but it plays out constantly in software teams that have discovered Domain-Driven Design. The team reads about aggregates. Aggregates are satisfying. They have clear rules: one root, one transaction, one invariant. So the team writes an `EmailNotification` aggregate with a proper repository, a carefully guarded root entity, and a `NotificationSentEvent` that fires down a domain event bus. It's beautiful. It's correct. Then you look at the pricing engine — the thing that actually determines whether the company wins or loses a sale — and it is a `PricingService.java` with twelve public methods each two hundred lines long, calling the database directly, with business rules spread across utility classes and controller layers and a few critical constants buried in a config file that only one senior engineer knows about.

The investment is inverted. The napkins are hand-sewn. The entrée is frozen.

DDD gives you two distinct toolkits. The strategic toolkit is about orientation: where are the boundaries, which parts matter most, how do teams relate to the model? The tactical toolkit is about construction: what exact shapes do you use inside a boundary? Both are real and both matter. The senior mistake — the one that characterizes a team that has learned DDD from books but not from production — is to reach for the tactical toolkit everywhere, because it is concrete and teachable, while treating the strategic questions as vague management concerns.

This lesson is about learning to spend.

---

## What's actually happening

### The two halves of DDD

**Strategic DDD** is the high-leverage half. It answers: what is the shape of the whole domain? Where are the distinct areas of the business? Which areas does the company actually compete on? Where should the explicit boundaries be drawn? How do those boundaries relate to each other? Which teams own which pieces?

Strategic tools include subdomain classification (core / supporting / generic), bounded contexts, the context map, and deliberate team-context alignment. None of these produce a single class or interface. They produce decisions about how the system is organized, and those decisions determine whether the whole architecture compounds over time or turns into a tangle.

**Tactical DDD** is the building-block half. It answers: given that we are inside this particular bounded context, what shapes do we use to represent and enforce the business rules here? Tactical tools include entities, value objects, aggregates, repositories, and domain events — all the patterns covered in rungs three through seven of this guide.

The two halves are not in competition. Strategic decisions tell you where to apply tactical rigor and at what intensity. Tactical patterns are the payoff when you are in the right place. But strategic thinking is the prerequisite, and it is the one teams most often skip.

### Why tactical patterns are seductive

Tactical patterns have a property that strategic thinking lacks: they are learnable in a day and demonstrable in an hour. You can read about entities and value objects, write some code, show it to a colleague, and get instant feedback. "Look, here is a `Money` value object — it has no identity, it is immutable, you compare it by value." Everyone nods. There is a rightness to it that feels productive.

Strategic decisions are murkier. "Is this subdomain part of our core domain or is it supporting?" requires a business conversation that may not have a clean answer today, may change in six months as the company's competitive position shifts, and produces no artifact the team can point to immediately. It also requires domain expertise that developers often do not feel they have the authority to wield. It is much easier to open a code editor.

This asymmetry lures effort into the wrong place. A team discovers aggregates and spends two weeks refactoring its `UserProfile` entity — a near-generic piece of infrastructure that any SaaS product needs — into a careful DDD model with proper invariants and a slick repository. Meanwhile, the actual core domain (the claims adjudication logic, the recommendation engine, the risk pricing model — whatever this particular company actually competes on) stays as procedural spaghetti because nobody has drawn a boundary around it, named its concepts carefully, or given the domain expert a seat at the design table.

### Subdomain classification: the allocation skill

The foundational strategic act is classifying each subdomain. The three categories are not arbitrary labels; they have direct implications for how much you invest.

A **core domain** is the part of the business where the company actually differentiates itself. It is what the company would be embarrassed to outsource or buy off the shelf, because it is genuinely proprietary. If you are an insurance company, your risk pricing model is almost certainly core. If you are a logistics company, your routing and dispatch optimization is core. If you are a fintech, your credit decision engine is core. Core domains are where modeling investment pays off most directly: careful ubiquitous language, rich aggregates, close collaboration with domain experts, and the tactical patterns applied with full rigor.

A **supporting subdomain** is a necessary, somewhat custom area that does not differentiate the business. You could not simply buy it off the shelf (it has enough specificity to your domain), but winning or losing in the market does not hinge on how elegant its code is. Customer onboarding flows, internal reporting dashboards, audit logging — these are often supporting. They deserve care and correctness, but not the full weight of DDD's tactical machinery. A clean transaction script, a few simple services, a straightforward database schema — that is often the right investment level.

A **generic subdomain** is a necessary but undifferentiated capability that the entire software industry needs. Authentication, PDF generation, email delivery, payments, search indexing — these are solved problems. The right answer for a generic subdomain is almost always: buy it, use a SaaS, use a library. If you are writing your own authentication system from scratch, you are almost certainly misspending. If you are building elaborate aggregates around your PDF generation service, you have inverted the restaurant's priorities.

The classification is not always clean, and it is not permanent. A subdomain that was generic five years ago may have become core as the company found its competitive edge. A subdomain you thought was core may turn out to be generic once you understand the market better. Treat classification as a living judgment, not a one-time labeling exercise.

### Assigning tactical investment

Once you have classified each subdomain, you assign an investment level. Think of this as a dial with three positions, not a binary switch.

**Rich model** means: invest in proper DDD tactical patterns. Name concepts carefully. Collaborate with domain experts to develop and maintain the ubiquitous language. Build aggregates around the real business invariants. Use value objects for the concepts that are defined by their attributes. Write domain events for the things that actually matter to the business. Maintain a repository per aggregate root. This is the full stack of DDD machinery, applied deliberately. Reserve it for the core domain and for any bounded context in a supporting subdomain where the invariants are genuinely gnarly — where getting the rules wrong causes real business damage.

**Transaction script** means: write a clean procedural handler. One procedure receives a request, does its work, and finishes. No elaborate type hierarchy, no aggregates, no rich domain model. The data goes in, the data comes out, and the logic lives in a straightforward sequence of steps. This is not a failure mode or a compromise — it is a legitimate, cheaper design choice that is perfectly appropriate for simple supporting subdomains. Martin Fowler's original framing in Patterns of Enterprise Application Architecture is worth internalizing: transaction scripts are not bad code, they are the right code for domains where the business logic is simple enough that a richer model buys nothing.

The transaction script gets a bad reputation because it is associated with big-ball-of-mud codebases where it has spread into areas that deserved more rigor. But that is not an argument against transaction scripts — it is an argument for strategic clarity about where they belong.

```typescript
// Notification preferences: a supporting subdomain with no gnarly invariant.
// One procedure, no aggregate, no repository per root — and that's correct here.
async function updateNotificationPreferences(userId: string, prefs: PreferenceInput) {
  const row = await db.notificationPreferences.findOne({ userId });
  if (!row) await db.notificationPreferences.insert({ userId, ...prefs });
  else await db.notificationPreferences.update({ userId }, prefs);
}
```
*Data in, data out, one function — the right amount of ceremony for a subdomain nobody competes on.*

**Buy** means: do not write this code at all. Use a purchased service, a SaaS product, an open-source library with a well-understood contract. Your job is to integrate it behind an anti-corruption layer so the vendor's model does not leak into your core domain — a clean wrapper that speaks your language internally and translates at the seam.

### The anemic domain model: smell or acceptable?

An anemic domain model is a model whose objects hold data but no behavior. All the logic lives in service classes that operate on dumb data containers. If you have a `Order` class with nothing but getters and setters, and an `OrderService` with methods like `applyDiscount`, `validateLineItems`, `calculateTotal` — that is the anemic model.

In the core domain, anemia is a genuine smell. It means the business rules are floating free, not attached to the concepts they govern. When you need to find the rule that says "a promotional discount cannot be applied to items already on sale," you have to grep through services and utilities and controllers hoping you find all the places it might be enforced. A rich model puts that rule on the `Order` aggregate where it belongs, enforced at the only legal entry point, invisible to callers.

But in a trivial supporting subdomain, anemia may be perfectly acceptable — not as a smell that you have not gotten around to fixing, but as a deliberate choice that matches the investment level the subdomain warrants. If you have a simple notification-preference service that stores a user's email and SMS preferences and retrieves them on request, an anemic `NotificationPreferences` class with getters and setters and a service that saves it to the database is probably the right code. There is no gnarly invariant here. There is no business rule that requires encapsulation to survive. A rich model would add complexity without buying safety.

The diagnostic question is: are there business invariants here that can be violated? If yes, the model should protect them, and anemia is a smell. If the area is genuinely CRUD — create, read, update, delete with no rules beyond "the data must be valid" — then anemia is not a smell; it is a straightforward match between complexity and solution.

### Discovering boundaries collaboratively: event storming

One of the most reliable ways to surface the strategic shape of a domain is **event storming** — a workshop format where engineers and domain experts work together at a large wall (physical or virtual) to map out what happens in the business.

The format starts with domain events: meaningful, past-tense facts the business cares about. OrderPlaced. PaymentCaptured. ClaimDenied. PolicyRenewed. Participants write these on sticky notes (conventionally orange) and arrange them in rough temporal order along the wall. No structure is imposed initially; the goal is to get the raw vocabulary of the business onto the surface.

From there, the workshop can go deeper: what commands triggered each event? What aggregate or system handled the command? Where do participants disagree about what a term means, or where do they reach for a different word for the same thing? These disagreements and frictions are not problems to resolve quickly — they are signals that a context boundary might belong there.

Event storming is valuable precisely because it puts developers and domain experts at the same wall, using the domain's own vocabulary. Developers learn what the business actually cares about. Domain experts see their own knowledge reflected back in terms that will eventually appear in code. The resulting picture is not a UML diagram — it is a joint map of the domain's events, the concepts they involve, and the places where the language starts to fracture.

After a big-picture event storming session, you often have a draft context map: rough areas of the wall that feel cohesive, with visible seams where the language shifts or two different teams have clearly been describing overlapping territory in incompatible terms.

### Boundaries as hypotheses, not commandments

This is a crucial and often missed point: the boundaries you draw from an event storming session, or from any modeling exercise, are hypotheses. They are your best current guess about where the seams should be, given what you know now. They are not permanent truths.

A boundary hypothesis gets validated against real change. If you have drawn a boundary between your `Pricing` context and your `Catalog` context, the hypothesis is that changes to pricing logic will not require coordinated changes to the catalog model, and vice versa. If, after six months, every pricing change still requires touching the catalog, the boundary was wrong — or the coupling you thought you broke is still there in a different form.

Treating boundaries as commandments leads to expensive over-investment in early architecture. Treating them as working hypotheses leads to a healthier posture: draw the best boundary you can, instrument it so you can tell whether it is serving its purpose, and be willing to redraw it when the evidence says so.

The same applies to subdomain classification. A company might start with a fairly generic email-delivery capability, outsource it to a SaaS, and discover two years later that the specific communication patterns — the timing, the personalization, the suppression logic — have become a genuine competitive differentiator. At that point, the subdomain has migrated from generic toward core, and the investment level should migrate with it.

### The spend map as the strategic output

All of this strategic thinking should produce something concrete: a spend map. The spend map is a table or diagram that lists every major subdomain and bounded context in the system, assigns each a classification (core / supporting / generic), assigns each a current investment level (rich model / transaction script / buy), and flags the mismatches.

The mismatches are where the real work is. If your core domain is currently a transaction script, that is a flag to start a modeling effort. If a generic subdomain has elaborate aggregates and a hand-rolled implementation, that is a flag to simplify or replace. If a supporting subdomain that was simple five years ago has accumulated enough gnarly business rules that it now deserves richer modeling, the spend map surfaces that drift.

The spend map is not a product backlog. It does not directly produce tickets. It is a strategic orientation document — the thing that lets a team answer "where should we focus our modeling effort this quarter?" with something better than a shrug.

### Investment level as a dial, not a binary

One last nuance: the three investment levels are not discrete boxes. They are points on a continuous dial that you set deliberately for each area, and you can move them over time.

A context that starts as a transaction script might grow gnarlier business rules and graduate toward a richer model. A context that was modeled richly in the early days of a company might be replaced by a SaaS purchase as the market matures and the capability becomes commoditized. The goal is not to classify once and commit — it is to make the investment level explicit so the team is never accidentally spending rich-model effort on a buy-this-off-the-shelf problem.

---

## The workflow (copy this)

1. **List your subdomains.** Start from the business, not the code. Ask: what distinct areas of activity does this system support? Name them in business terms (Pricing, Claims Adjudication, Customer Onboarding, Notification Delivery, Fraud Detection). Try to get to between five and fifteen; fewer suggests you haven't looked carefully, more suggests you may be conflating subdomains with features.

2. **Classify each subdomain.** For each one, ask honestly: does the company compete on this? Could we buy a credible off-the-shelf solution for this? Is this bespoke enough that we cannot buy it, but not a competitive differentiator? Label each core, supporting, or generic. If you are unsure, note the uncertainty — the uncertainty itself is information.

3. **Map subdomains to bounded contexts.** Sometimes they are one-to-one. Sometimes a single subdomain spans multiple contexts, or one context covers a slice of two subdomains. The context is the code boundary; the subdomain is the business concept. Note the mapping.

4. **Assign a target investment level.** For each context, given its subdomain classification: should this be a rich model, a transaction script, or a purchase/SaaS? Write it down. If a context is core, the target is almost always rich model. If it is generic, the target is almost always buy. If it is supporting, use judgment about how gnarly the invariants are.

5. **Assess the current state of the code.** For each context, characterize what the code actually looks like today. Is it a rich model with proper aggregates and ubiquitous language? A clean transaction script? An elaborate hand-rolled system for something that could be purchased? An anemic blob that should be a rich model? Be honest — this is for the team, not for a presentation.

6. **Flag the mismatches.** Where does the current state diverge from the target investment level? Each mismatch is a candidate for action. Over-invested areas (rich model where transaction script belongs, or hand-rolled where you should buy) are candidates for simplification or replacement. Under-invested areas (anemic blob in the core domain) are candidates for a modeling effort.

7. **Prioritize.** Not all mismatches matter equally. A slightly over-engineered supporting context is a minor waste. An anemic core domain is a strategic liability. Order the mismatches by impact: how frequently does this area change? How many bugs come from here? How much does it slow down the people who work on it?

8. **Treat the result as a living document.** Revisit the spend map every quarter, or whenever the competitive landscape shifts, or whenever the team starts feeling pain in a new area. Let it evolve as the classification of subdomains evolves.

---

## Produce the artifact

The spend map for your system. Fill in every row honestly.

```
# Spend Map — [System Name]
# Date: [YYYY-MM-DD]
# Team: [team name or names]

## Subdomain / Context Table

| Subdomain            | Bounded Context(s)          | Classification | Target Investment  | Current State             | Mismatch? | Notes                                          |
|----------------------|-----------------------------|----------------|--------------------|---------------------------|-----------|------------------------------------------------|
| [Subdomain name]     | [Context name(s)]           | Core           | Rich model         | Anemic service blob       | YES ⚠     | Core domain; needs modeling effort Q3          |
| [Subdomain name]     | [Context name(s)]           | Supporting     | Transaction script | Clean TS, low complexity  | No        | Healthy                                        |
| [Subdomain name]     | [Context name(s)]           | Generic        | Buy (SaaS)         | Hand-rolled, 3 engineers  | YES ⚠     | Should evaluate SendGrid / similar             |
| [Subdomain name]     | [Context name(s)]           | Supporting     | Transaction script | Over-engineered aggregates| YES ⚠     | Aggregates add no protection; simplify         |
| [Subdomain name]     | [Context name(s)]           | Core           | Rich model         | Rich model, good language | No        | Healthy; protect from scope creep             |

## Mismatch Summary

### Under-invested (core domain not getting modeling rigor)
- [Context]: [one sentence on the risk]

### Over-invested (richer model than the subdomain warrants)
- [Context]: [one sentence on the waste]

### Wrong approach (hand-rolling what should be bought)
- [Context]: [one sentence on the replacement candidate]

## Priority Actions

1. [Highest-impact mismatch] — [proposed action] — [rough effort]
2. [Next mismatch] — [proposed action] — [rough effort]
3. ...

## Classification Uncertainties
- [Subdomain]: currently classified [X], but may shift to [Y] if [condition]
```

When filling this in, resist the temptation to classify everything as core. Most systems have one to three genuinely core subdomains. If you have ten, either the company competes on ten things (unlikely) or you are calling things core because it feels more important, not because the business actually differentiates there.

---

## Pitfalls

**Pitfall 1: Tactical rigor on a generic subdomain**
The tell: a team has built a hand-crafted notification system with `EmailAggregate`, `SmsAggregate`, a `NotificationRepository`, and carefully guarded invariants about delivery state. It took three engineers three months.
Fix: ask the classification question before building. If this is generic — and notification delivery almost always is — buy the capability, wrap it behind an ACL so the vendor's model does not leak in, and spend the three engineers on the core domain.

**Pitfall 2: Anemic core domain**
The tell: the part of the system the company actually competes on is a collection of service classes with long procedural methods, business rules scattered across layers, and no ubiquitous language in sight. Domain experts call the concepts one thing; the code calls them something else.
Fix: identify the core domain explicitly. Run an event storming session with domain experts. Start building the ubiquitous language and let the aggregates emerge from the invariants rather than from a class hierarchy exercise.

**Pitfall 3: Building what you should buy**
The tell: the team is proud of its PDF generator, its authentication system, its full-text search engine, its email delivery infrastructure. Each of these is a solved problem with a mature commercial or open-source solution.
Fix: ask "could a company that sells exactly this capability do it better and cheaper than us?" For generic subdomains, the answer is almost always yes. Integrate behind an ACL. Redeploy the engineering effort.

**Pitfall 4: Treating event storming output as gospel**
The tell: the team runs a big-picture event storming workshop, produces a context map on day one, and immediately begins restructuring the entire codebase to match it. Months later, the restructure is painful and incomplete because the initial map missed important nuances.
Fix: treat the workshop output as a hypothesis. Begin with the most confident boundaries — the seams where the linguistic friction is clear and the teams are already separate. Leave uncertain areas as one context until real change patterns give you evidence for or against splitting.

**Pitfall 5: Uniform investment everywhere**
The tell: the architecture review document says "all services follow the DDD tactical patterns" as a standard. Every team is expected to produce aggregates, repositories, and domain events regardless of what the service does.
Fix: make investment level a deliberate per-context decision. The standard should be "investment level matches subdomain classification," not "every service gets the full tactical stack." A rule that says all services must have aggregates is a rule that guarantees over-investment in generic subdomains and imposes bureaucratic overhead on simple supporting ones.

**Pitfall 6: Pattern cargo-culting**
The tell: the team uses the vocabulary of DDD — aggregates, bounded contexts, domain events — but the classes do not enforce real business invariants, the language is not shared with domain experts, and the "bounded contexts" are drawn around technical layers (a "persistence context," a "UI context") rather than around distinct areas of the business model.
Fix: go back to first principles. An aggregate is only an aggregate if it enforces a real invariant atomically. A bounded context is only a context if it has a distinct ubiquitous language and a real model. Using the words without the underlying discipline produces code that is more complex than the procedural code it replaced, with none of the benefits.

---

## Terms used

- **Strategic DDD** — the high-leverage half of DDD: subdomain classification, bounded contexts, context maps, and aligning contexts with teams. Produces organizational and architectural decisions rather than classes.

- **Tactical DDD** — the building-block patterns of DDD: entities, value objects, aggregates, repositories, and domain events. Applied inside a bounded context once the strategic shape is clear.

- **Core domain** — the part of the business the company actually competes on, where modeling investment pays off most. Deserves rich models, careful ubiquitous language, and close collaboration with domain experts.

- **Supporting subdomain** — a necessary, somewhat custom area that does not differentiate the business. Deserves care and correctness at a more modest investment level; a clean transaction script is often appropriate.

- **Generic subdomain** — a necessary but undifferentiated capability best bought or kept trivial. Authentication, PDF generation, email delivery. The right answer is usually: do not build this.

- **Transaction script** — a simpler procedural design where a single procedure handles a request end-to-end. A legitimate, cheaper alternative to a rich model in simple areas; not a failure mode, a deliberate choice.

- **Anemic domain model** — a model whose objects hold data but no behavior, with all logic spilled into service classes. A smell in the core domain where invariants need protecting; sometimes acceptable in trivially simple supporting areas.

- **Event storming** — a collaborative workshop where engineers and domain experts map the domain's events, aggregates, and context seams together on a wall or virtual surface. Surfaces linguistic friction and candidate context boundaries from the experts' own account of the business.

- **Modeling-as-hypothesis** — treating discovered boundaries and aggregates as hypotheses to validate against real change rather than fixed commandments. Boundaries that do not survive contact with real change patterns should be redrawn.

- **Subdomain classification** — the act of labeling each subdomain as core, supporting, or generic, with direct implications for how much tactical investment is warranted.

- **Spend map** — the artifact produced by this lesson: a table of subdomains and bounded contexts with their classification, target investment level, current state, and flagged mismatches.

- **Ubiquitous language** — a single rigorous vocabulary shared by developers and domain experts, where each term has one agreed meaning and that exact term appears in the code; valid within one bounded context.

- **Anti-corruption layer (ACL)** — a translation shell a downstream context builds to keep an alien, legacy, or third-party model from leaking into its own clean model. Used when integrating a purchased or outsourced generic subdomain.

- **Domain expert** — a person who deeply understands the business domain and whose vocabulary the ubiquitous language is harvested from. A prerequisite collaborator for identifying the core domain.

- **Invariant** — a business rule that must always hold true; an aggregate is the boundary inside which one invariant is enforced atomically. The presence of gnarly invariants is a signal that a richer model is warranted.

---

## Going deeper

**Read:** Eric Evans' original treatment of the core domain in "Domain-Driven Design" (the "Distillation" chapter) is one of the most actionable sections in the book. Vaughn Vernon's "Implementing Domain-Driven Design" covers subdomain classification in practical terms. Alberto Brandolini's writing on event storming — both the book-length treatment and his blog posts — is the authoritative source on the workshop format.

**Practice:** Take the system you know best and produce a spend map. Do not look at the code first — start from the business, classify the subdomains, assign target investment levels, and only then open the codebase to assess the current state. The gap between target and current is usually more visible when you form the target independently.

**Practice:** Sketch a big-picture event storming session for a domain you know well, alone or with a colleague. Write past-tense events on sticky notes in sequence. Look for the places the language shifts, where you find yourself reaching for a different word, or where two areas feel like they belong to different parts of the organization. Those are your candidate context seams.

**Bridge to Rung 9:** The spend map treats context boundaries as an architectural artifact. But there is a second force that shapes those boundaries, one that does not appear in any model diagram: the organization itself. Conway's Law observes that the software a team produces will mirror the communication structure of that team. Which means the question of where to draw a context boundary is inseparable from the question of which team owns it. Rung 9 takes the boundaries you have learned to draw and asks what it means to align real teams to them — and what happens when the alignment is wrong.
