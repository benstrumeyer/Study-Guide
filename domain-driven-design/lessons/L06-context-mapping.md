# Lesson 6: Context Mapping & Integration Patterns

> **The seams are where DDD projects live or die**: drawing clean bounded contexts is only half the work — now they have to talk, and every integration edge is a design decision with real consequences.

**Tier:** Intermediate  ·  **Lesson handle:** A context map for a system with 4+ contexts: every integration edge labeled with its pattern and upstream/downstream direction, plus a paragraph justifying whether an anti-corruption layer is worth its cost on one edge.

---

## Intuition

Picture a world map, but instead of countries it shows the bounded contexts in your system. Each country has its own language, laws, and way of doing business. Most of the time a country operates entirely within its own borders and nobody outside needs to care what happens inside. But eventually countries trade, share infrastructure, or one country acquires a territory from another. The moment two countries start exchanging goods, they have to work out the rules of that exchange — and those rules are not symmetric.

Some neighboring countries share a currency. They hammered out a joint monetary framework decades ago and both governments are obligated to maintain it together. If one side wants to change how interest rates are expressed, both sides must agree. That is a **shared kernel**: high coupling, high coordination cost, real power-sharing. It works as long as both countries are roughly equal partners who can afford to coordinate continuously.

Some smaller countries trade almost entirely with one large neighbor. The big neighbor sets the import standards, the labeling requirements, the payment terms. The small country can petition — "please change the voltage standard so our appliances work on your grid" — and sometimes the big neighbor listens because it values the relationship. That is **customer/supplier**: the downstream has influence on the upstream's roadmap, but the upstream still controls the contract.

Then there are tiny states that have essentially no leverage. They trade with the giant next door, and the giant says: here are our APIs, here are our data formats, take it or leave it. The tiny state simply adopts the giant's model wholesale because the cost of fighting is higher than the cost of conforming. That is the **conformist** pattern. It is not shameful — it is sometimes the rational choice — but it has a hidden price: every time the giant changes its standards, the tiny state must change too.

Now imagine a country that once had a trade agreement with an old empire that no longer exists. The empire's bureaucracy is still partially running — legacy systems, paper forms, an inscrutable taxonomy of product codes invented in the 1970s. The modern country still needs to exchange goods with this vestigial apparatus, but it cannot let the empire's Byzantine classification system infect its own clean modern economy. So it builds a customs bureau specifically designed to translate incoming empire documents into its own modern format, and outgoing modern orders into the empire's ancient forms. The customs bureau is expensive to staff and maintain. But it is absolutely worth it, because without it the empire's chaos would slowly colonize the modern country's own economy. That customs bureau is the **anti-corruption layer**.

Other countries build something different: they are large exporters and they serve many trading partners. Rather than negotiating a bespoke deal with each one, they publish a clear, versioned trade protocol — "here is what we export, here is the format, here is the versioning policy" — and anyone who wants to trade simply implements the protocol. That is the **open-host service** with a **published language**: stable, documented, designed for consumption by many.

Finally, some countries just decide not to trade. The cost of establishing a border crossing, negotiating exchange rates, dealing with each other's regulations: it all exceeds what they'd get from the trade. They stay separate. That is **separate ways** — a deliberate non-integration — and it is underused because teams assume everything must integrate.

This is the shape of context mapping. The patterns are not academic classifications. They describe the actual power dynamics and coupling decisions your system is already living, whether you've made them consciously or not. Making them conscious is most of the value.

---

## What's actually happening

### The context map is a political document

When you draw a context map, you are not describing technology. You are describing who controls what, who has leverage over whom, and where translation has to live. Two teams can have identical codebases but completely different integration patterns depending on who owns the contract.

The upstream context is the one that sets the contract. The downstream context is the one that must live with it. This is not a technical relationship — it is an organizational one. In practice, "upstream" usually means: whichever team can make a breaking change without asking the other team's permission. That framing cuts through a lot of confusion. If Team A can rename a field in their API and Team B's code breaks, Team A is upstream.

The arrow on a context map conventionally points from upstream to downstream — the direction of dependency, the direction that changes flow. When you read a map, you read it as: "this context depends on that one, and influence flows in this direction."

### The pattern catalogue in full

Each pattern is a combination of who controls the contract and how much translation the downstream does.

**Shared Kernel**

Two teams jointly own a small, explicitly delineated portion of the model. Think: the core `Money` type, the shared `ProductCatalog` definitions, the cross-context notion of `OrderId`. Neither team can change it unilaterally — any change requires coordination and mutual agreement.

Use this when: two contexts are genuinely inseparable in some narrow slice, both teams are in close communication (same company, possibly same floor), and the shared piece is small and stable enough that coordination overhead is manageable. The danger is that the shared kernel grows. Every time it's convenient to add another concept to the shared piece, someone will suggest it, and gravity will pull the kernel toward becoming a canonical god-model. Protect it with an explicit definition of what is and is not in scope.

The shared kernel is the tightest possible integration short of full model unification. Reserve it for things that genuinely cannot diverge.

**Customer/Supplier**

The upstream team supplies a service; the downstream team depends on it. But the downstream team has enough organizational standing to influence what the upstream builds. The downstream can file formal requests against the upstream's roadmap, can block releases pending negotiation, can escalate to shared management.

Use this when: both teams are inside the same organization and there is a functioning product management process that connects them. The relationship requires deliberate maintenance — someone must regularly facilitate the negotiation between the teams, or the downstream quietly loses its influence and the relationship slides into conformist.

**Conformist**

The downstream team accepts the upstream model exactly as-is, translating nothing. If the upstream says a customer has `firstName` and `lastName`, the downstream uses those field names in its own domain model. If the upstream changes them to `givenName` and `familyName`, the downstream updates accordingly.

Use this when: the upstream is an external system you do not control (a SaaS platform, a partner API), the upstream's model is a reasonable fit for your domain, and the cost of building and maintaining a translation layer exceeds the pain of coupling. Conformist is also rational when the downstream is a supporting or generic subdomain — if you are just building a thin notification service that sits on top of an email platform's model, conforming to the email platform is fine.

The hidden cost is invisible coupling. Every time the upstream changes, you change. If the upstream's model starts drifting in a direction that creates semantic friction for your domain — their concept of "customer" starts meaning something slightly different from yours — you will feel it as slow-growing confusion before you can name it as a problem.

**Anti-Corruption Layer (ACL)**

The downstream team builds an explicit translation shell between the upstream's model and its own. The ACL is not a thin wrapper — it is a deliberate boundary with its own types, its own vocabulary, its own tests. Upstream concepts are translated into downstream domain concepts at the entry point and never allowed further in.

Use this when: the upstream model is alien, legacy, or poorly designed, and you cannot afford to let it infect your clean domain model. The classic cases are: integrating with a decades-old ERP or mainframe system, consuming a third-party API that uses its own idiosyncratic domain vocabulary, or absorbing a recently acquired company whose data model reflects completely different business assumptions.

The ACL has a cost: code you must write and maintain. It is a translation layer you own. The upstream can still change and break the translation — you now have one more piece of code to update. But crucially, the blast radius of that change is bounded to the ACL. Your domain model itself is insulated. The rest of your codebase does not need to know that some upstream system calls a customer a "client account" with a "party identification number."

**Open-Host Service + Published Language**

An upstream context with many downstream consumers builds a stable, documented protocol for integration. Rather than negotiating a bespoke API for each consumer, it publishes a versioned interface that any consumer can implement against.

The open-host service is the upstream's architectural commitment: "we will serve many, and we will maintain a documented public surface." The published language is the format that interface uses — it may be a schema, a set of event types, an API contract — defined explicitly and versioned deliberately.

Use this when: you are the upstream and you have or expect many downstream consumers. The investment in making the protocol stable and documented pays for itself by reducing per-consumer negotiation. The published language must be genuinely stable and versioned, or it provides false security — a "published language" that breaks with every sprint is just a chaotic API with extra marketing.

**Separate Ways**

Two contexts decide not to integrate at all. Each solves its own problem independently, with no shared code and no shared data flow.

This is underused. Teams default to "we should integrate" without asking whether the integration cost is worth the benefit. Separate ways is the right call when: the overlap between two contexts is small and infrequent, the cost of maintaining an integration (keeping contracts, handling version drift, testing the seam) exceeds the value of the integration, or the two contexts serve genuinely different parts of the organization that do not actually need to share real-time data.

The question to ask is: "If these two systems never talked, what would actually break for users?" If the answer is "honestly, not much — someone could look it up or copy-paste the occasional value," separate ways may be correct.

### Conformist vs. ACL: the central trade

This is the decision that comes up most often, and it is worth dwelling on.

Conformist is a bet that the upstream model will stay compatible with your domain, or that you are in a subdomain where it does not matter much either way. You pay nothing today. You bet that future coupling pain will be small or rare.

ACL is a bet that the upstream model is or will become incompatible with your domain, and that insulation is worth its cost today. You pay now — in code, in tests, in maintenance surface — to stay free later.

The decisive factors:

**Do you control the upstream?** If yes, conformist is lower risk — you can change the upstream when its model drifts. If no, you have no such option.

**Is the upstream model well-designed, or is it an accretion of decades of business logic baked into a schema?** A well-designed modern API from a reputable external service might be a fine model to conform to. A mainframe system where "customer" is a 47-field record whose semantics were settled by a committee in 1987 is not.

**Is this your core domain?** If you are conforming in the core domain — the place where your company actually competes — you are coupling your competitive differentiation to someone else's model. That is a high-risk bet. In a generic subdomain, conformist is often fine.

**How frequently does the upstream change?** An upstream that releases breaking changes several times a year punishes conformists heavily. An upstream that has been API-stable for three years is a reasonable candidate for conformist.

A practical heuristic: if you find yourself writing code in your core domain that uses the upstream's vocabulary and you feel a small, nagging wrongness — "this field is called `account_type_code` but we're a hospital, not a bank" — that wrongness is the linguistic friction telling you that an ACL is due.

### The coupling spectrum

From tightest to loosest:

1. **Shared kernel** — both teams own and maintain shared code together
2. **Customer/supplier** — downstream influences upstream roadmap; tight organizational coupling even if technical coupling is moderate
3. **Conformist** — downstream is fully coupled to upstream model; changes propagate automatically
4. **Anti-corruption layer** — downstream is coupled to upstream structure but insulates its own model via translation
5. **Open-host / published language** — upstream offers a stable surface; downstream depends on a versioned protocol rather than internal details
6. **Separate ways** — no coupling at all

Notice that ACL sits in a nuanced position: it does not reduce the fact that you must respond when the upstream changes, but it limits where that response lives. The insulation is worth the maintenance cost when the upstream model is genuinely alien to yours.

### Reading a map

When you look at a context map, the two questions that matter most are:

**Who controls the contract at each edge?** Find the upstream. That team can change first; the downstream must absorb the consequences. If you are the downstream and the upstream is outside your organization, you have zero control.

**Where does the expensive translation have to live?** If you have drawn a conformist relationship, the translation is implicit — your code just uses the upstream's model directly, and the "translation" is scattered through your own code as assumptions. If you have drawn an ACL, you have made the translation explicit and localized. If you have drawn an open-host, the upstream has taken on the translation burden so downstream consumers do not have to.

Maps also reveal clusters of risk. A single context that is downstream of three others, all conformist, is fragile — it must change whenever any of those three change. A context with an ACL on every inbound edge may have overbuilt its defenses and incurred translation maintenance it does not need.

---

## The workflow (copy this)

This is the procedure for building a context map from scratch, or auditing one that exists implicitly in your system.

**Step 1: List all bounded contexts in scope.**
Write down every distinct model-and-language boundary in the system you are mapping. If you are not sure what counts, look for places where the same business word means different things — those are context boundaries. Name each context after the capability it provides and the team that owns it.

**Step 2: List every integration pair.**
For each pair of contexts that exchange data or behavior, write down the edge: "Context A ↔ Context B." Do this exhaustively. It is common to discover implicit integrations — a shared database table, a direct function call that crosses what should be a boundary — that were never made explicit.

**Step 3: Assign direction to each edge.**
For each edge, decide: which context is upstream (sets the contract) and which is downstream (lives with it)? Ask: "If Team A changes their data model, does Team B's code break without Team B's consent?" If yes, Team A is upstream. Write the edge as "A → B" (upstream to downstream).

**Step 4: Pick the pattern that matches the power and control reality.**
For each directed edge, apply the pattern that describes what is actually happening — not what you wish were happening. Ask the following questions in order:
- Are both teams jointly maintaining a shared piece of code? → Shared kernel
- Is the downstream inside the same org and does it have roadmap influence? → Customer/supplier
- Is the downstream accepting the upstream model wholesale? → Conformist
- Is the downstream building a translation shell to protect its model? → Anti-corruption layer
- Is the upstream serving many consumers via a documented stable protocol? → Open-host / published language
- Are these two contexts deciding to not integrate? → Separate ways

If the reality does not match any one pattern cleanly, that is worth noting — it may mean the relationship is in transition, or that two patterns apply (for example, an open-host service that a downstream team has decided to consume via an ACL).

```mermaid
flowchart TD
    A["Downstream needs data<br/>from an upstream context"] --> B{"Both teams jointly<br/>maintain the shared piece?"}
    B -->|yes| SK["Shared Kernel"]
    B -->|no| C{"Downstream has roadmap<br/>influence over upstream?"}
    C -->|yes| CS["Customer / Supplier"]
    C -->|no| D{"Downstream accepts upstream<br/>model wholesale?"}
    D -->|yes| CF["Conformist"]
    D -->|no| E{"Is upstream model<br/>alien or legacy?"}
    E -->|yes| ACL["Anti-Corruption Layer"]
    E -->|no| F{"Does upstream serve many<br/>consumers via a stable,<br/>documented protocol?"}
    F -->|yes| OHS["Open-Host + Published Language"]
    F -->|no| SW["Separate Ways"]
```
*The pattern-selection order from Step 4 — walk it top to bottom for each directed edge on the map.*

```typescript
// Anti-corruption layer: translates the legacy ERP's order into our clean domain model
function toDomainOrder(erpRecord: LegacyErpOrder): Order {
  return new Order(
    OrderId.of(erpRecord.order_no),
    CustomerId.of(erpRecord.party_id),
    erpRecord.line_items.map(li => new LineItem(
      ProductId.of(li.sku_cd),
      li.qty,
      Money.of(li.unit_price_cents / 100, "USD"),
    )),
  );
}
```
*The translation lives once, at the edge — the erp's `party_id` and `sku_cd` never appear past this function.*

**Step 5: Mark every edge where an ACL is needed but absent.**
Go through the conformist edges. For each one, apply the decisive factors above: Is this core domain? Is the upstream model alien or legacy? Is the upstream outside your control? If two or more of those are yes, flag the edge as "conformist — ACL recommended" and note why.

**Step 6: Draw the map.**
Produce a diagram. Boxes for contexts, arrows for integration edges pointing upstream → downstream, pattern label on each arrow, and a legend. No special tooling required — a whiteboard photo is fine for a working artifact. The map should be readable by anyone on the engineering team in under five minutes.

**Step 7: Write the justification note.**
Pick one edge where the ACL decision is interesting — either you are recommending building one where none exists, or you are defending the decision not to build one. Write a paragraph: what is the upstream, what is the downstream, what model is being exchanged, why an ACL is or is not worth its cost in this case.

---

## Produce the artifact

Below is a template for the context map document. Fill it in for your system.

```
# Context Map: [System Name]
Date: [YYYY-MM-DD]
Author: [Name]

## Contexts in Scope

| Context Name       | Owning Team          | Core / Supporting / Generic |
|--------------------|----------------------|-----------------------------|
| [ContextA]         | [Team A]             | Core                        |
| [ContextB]         | [Team B]             | Supporting                  |
| [ContextC]         | [Team C]             | Generic                     |
| [ContextD]         | External / [Vendor]  | —                           |

## Integration Edges

| Upstream           | Downstream          | Pattern                          | Notes                                    |
|--------------------|---------------------|----------------------------------|------------------------------------------|
| [ContextA]         | [ContextB]          | Customer/Supplier                | B has quarterly roadmap influence over A |
| [ContextC]         | [ContextA]          | Open-Host / Published Language   | C publishes versioned event schema       |
| [ContextD]         | [ContextA]          | Conformist → ACL recommended     | D is legacy ERP, alien model, no control |
| [ContextB]         | [ContextC]          | Conformist                       | C is SaaS email platform, model is fine  |

## Diagram

[ASCII / embedded image / link to Miro board]

[ContextD] ──(Conformist/ACL)──→ [ContextA] ──(Customer/Supplier)──→ [ContextB]
                                         ↑
                              (Open-Host/Published Lang)
                                    [ContextC]

## ACL Justification: [ContextD → ContextA]

[ContextD] is a legacy ERP system acquired three years ago. Its model of an "order"
is a 62-field record whose structure reflects the acquiring company's original 
manufacturing line, not our e-commerce domain. We do not control the ERP's schema —
the vendor makes breaking changes roughly twice a year with 30 days notice. Our
core domain ([ContextA]) models an order as a first-class entity with clean
value-object subtypes.

An anti-corruption layer is warranted here because: (1) this is core domain — the
order concept is central to our competitive differentiation; (2) the upstream model
is alien and poorly aligned; (3) we have zero control over upstream changes; and
(4) without an ACL, every ERP schema change would require changes throughout our
core order model, not just at the integration boundary.

The ACL cost (estimated: one engineer-week to build, ongoing maintenance for
upstream changes) is clearly less than the cost of coupling our core model to a
legacy schema we do not control.
```

---

## Pitfalls

**Pitfall 1: The shared kernel that quietly becomes a shared everything.**

The tell: The shared kernel starts as a small `Money` type and a couple of identifier classes. Six months later it contains validation logic, status enumerations, notification preferences, and a third of the data model. Every context depends on it. Any change to any concept requires a cross-team meeting.

Fix: Give the shared kernel an explicit written scope: "This kernel contains only [list]. Nothing else belongs here regardless of convenience." Enforce this at code review. When someone proposes adding a concept, the default answer is no — make them argue why that concept genuinely cannot exist independently in each context. If you are already past this point, start extracting: move concepts to the owning context and give each downstream consumer a copy of the concept they need.

**Pitfall 2: Conformist by accident, not by decision.**

The tell: Nobody consciously decided to adopt the upstream model wholesale. It happened gradually because copying the upstream's types was faster than designing your own. The downstream codebase is now full of upstream vocabulary — field names, status codes, identifier formats — with no explicit policy about whether this is intentional.

Fix: Make the decision explicit. Write a one-paragraph ADR (architecture decision record) that says: "For the [upstream] integration, we are conformist. The rationale is [reason]. The accepted risk is [coupling risk]." This forces the team to think about it consciously and creates a revisit trigger if conditions change. Accidental conformist is the same as intentional conformist in terms of coupling, but it is worse because the team does not know it is making a bet.

**Pitfall 3: ACL skipped to save time, then the legacy model leaks into core.**

The tell: "We'll add the translation layer later, for now just map their fields to ours." The upstream's field names start appearing in your entity classes. The upstream's status codes start appearing in your business logic. A year later, your core domain model has a field called `legacy_account_type_code` whose semantics nobody fully understands, and changing anything near it is dangerous.

Fix: Build the ACL before writing the first line of integration code, not after. The translation boundary is cheapest to establish when the surface area is small and the coupling has not yet spread. If you are already past this point, the fix is tedious but mechanical: audit everywhere the upstream model vocabulary appears in the core domain, replace each occurrence with proper domain concepts, and push the translation out to the edge. This is a refactoring measured in days or weeks depending on how far the leak has spread.

**Pitfall 4: Open-host published language that is never actually stable or versioned.**

The tell: The context map proudly labels an integration as "Open-Host / Published Language," but the protocol changes with every sprint and there is no versioning scheme. Downstream consumers find out about breaking changes when their tests start failing.

Fix: A published language is a contract, and a contract requires versioning policy. Before labeling something as open-host, define: how is the schema versioned, what constitutes a breaking vs. non-breaking change, how much notice do downstream consumers get before a breaking change ships, and is there a deprecation window where old and new versions coexist? If you cannot answer those questions, what you have is just an API — label it customer/supplier at best.

**Pitfall 5: Integrating contexts that should be separate ways.**

The tell: Two teams maintain a fragile, rarely-used integration that takes significant effort to keep working across both teams' release cycles. When asked what breaks if the integration disappears, the answer is: "A report that runs monthly, and probably someone could export a CSV instead."

Fix: Conduct a "cost of absence" exercise. If this integration did not exist, what would users have to do differently? How often? How much would that cost them? Compare that to the ongoing integration maintenance cost. If the absence cost is low and infrequent, propose separate ways formally, get both teams' buy-in, and remove the integration. The code that disappears is pure maintenance savings forever.

**Pitfall 6: Direction arrows on the context map pointing the wrong way.**

The tell: The map shows Context A → Context B (A is upstream, B is downstream), but in practice Team B makes decisions about the shared interface and Team A implements to match. The arrows reflect technical data flow (A sends data to B) rather than contractual control (who sets the terms).

Fix: Separate direction-of-data-flow from direction-of-contract-control in your mental model. The upstream/downstream arrow is about control, not about which service calls which. Audit your map by asking for each edge: "If Team X made a breaking change to this interface without asking, whose code would break?" Whoever would break is downstream. Redraw accordingly.

---

## Terms used

- **Context map** — a diagram and description of every integration relationship between bounded contexts, labeled with a pattern and a direction. The map externalizes power dynamics and coupling decisions that otherwise exist only as implicit assumptions.

- **Upstream/downstream** — the direction of a context relationship: the upstream context sets the contract; the downstream context lives with it. Upstream and downstream describe contractual control, not data flow direction.

- **Shared kernel** — an integration pattern where two teams jointly own a small, explicitly delineated shared model. High coupling; requires tight and continuous coordination. Best reserved for a narrow, stable slice that genuinely cannot diverge.

- **Customer/supplier** — an integration pattern where the downstream context has negotiating influence over the upstream's roadmap. The upstream still controls the contract, but the downstream is not powerless. Requires an organizational process that maintains the downstream's voice.

- **Conformist** — an integration pattern where the downstream simply accepts the upstream's model as-is, adopting its vocabulary and structure wholesale, because the downstream has no leverage or the upstream model is a reasonable fit. Pays nothing today; couples the downstream to every upstream change.

- **Anti-corruption layer (ACL)** — a translation shell the downstream builds to keep an alien, legacy, or third-party model from leaking into and corrupting its own clean model. The ACL is code you own and maintain; its value is bounding the blast radius of upstream changes to the edge of your system.

- **Open-host service** — an integration pattern where an upstream context exposes a stable, well-documented protocol for all downstream consumers. The upstream takes on the work of designing a general interface rather than negotiating bespoke integrations.

- **Published language** — the stable, documented, versioned interchange format offered by an open-host service. A published language is a contract with an explicit versioning policy and deprecation window; without those properties it is just an undocumented API.

- **Separate ways** — the deliberate decision that two contexts will not integrate at all. Underused, because teams assume integration is always required. The right choice when the integration cost exceeds the value of what the integration provides.

- **Translation layer** — code at a context seam that converts between two contexts' models. The ACL is a deliberate, localized translation layer; conformist relationships have an implicit, scattered translation layer (or none, because the downstream uses the upstream's model directly).

- **Linguistic friction** — the signal that a context boundary or ACL is needed: the same term meaning different things, or the wrong vocabulary appearing in code that should be model-clean.

- **Canonical model (god-object)** — the anti-pattern of forcing one universal model of a shared concept across the whole company. A shared kernel that grows unchecked trends toward this. The context map is the tool for preventing it by making each context's model authoritative within its own boundary.

- **Deliberate duplication** — the intentional repetition of a concept across multiple contexts, accepted as the price of independent evolution. A customer in the Sales context and a customer in the Billing context may have different fields and different meanings; duplicating the concept lets each context evolve independently.

---

## Going deeper

**Read:** Evans's original DDD book dedicates significant space to context mapping and the relationship patterns. The patterns were developed by observing real organizational dynamics, so the organizational framing matters as much as the technical one. Read the pattern descriptions with your org chart in mind.

**Read:** Vaughn Vernon's "Implementing Domain-Driven Design" has expanded treatment of the ACL pattern with concrete implementation guidance. The discussion of what belongs in the translation layer versus what belongs in the application layer is particularly useful.

**Practice:** Take a system you know well — even a modest one with three or four services — and draw the actual context map without aspirational corrections. Label every edge with what the relationship genuinely is, not what you wish it were. Count the conformist relationships and ask whether any of them should have ACLs. Count the shared kernels and ask whether any are growing toward god-object territory. The act of drawing honestly is itself the practice.

**Practice:** Pick one integration edge in a current system and write the ACL justification paragraph from the artifact template. The discipline of writing it down forces you to name the upstream, name the downstream, describe what model is being exchanged, and make a real argument for or against the translation cost. If you find you cannot make the argument clearly, that is a signal the edge has not been thought through.

**Bridge to Rung 7:** The patterns in this lesson describe structural relationships between contexts. But every structural relationship still has to handle the moment when something happens — when an order is placed, when a payment is captured, when an account is closed. Synchronous integration across context seams creates **temporal coupling**: both contexts must be available simultaneously, and the caller must wait. The lowest-coupling way to cross a seam is often to let the upstream emit a past-tense **domain event** — "OrderPlaced", "PaymentCaptured" — that the downstream consumes asynchronously. This decouples timing, lets contexts evolve independently, and turns the integration from a direct call into a versioned contract. Rung 7 takes up domain events and integration events in full: how they are named, how they cross context boundaries as versioned contracts, and how the outbox pattern solves the dual-write problem that comes with any event-based integration.
