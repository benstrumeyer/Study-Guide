# Vendor and Dependency Risk Across the Supply Chain

> **Modern software is assembled as much as it is built**: every external dependency is a channel through which risk flows into your project — and most teams have no map of how wide those channels are.

**Tier:** Expert  ·  **Lesson handle:** For the three most significant external dependencies of a known project: ratings on criticality, substitutability, and provider health; the one that worries you most gets a chosen response and a two-or-three-step sketched exit plan for if it disappears or turns hostile.

---

## Intuition

Picture a restaurant that has built its reputation around one dish — a slow-braised short rib that takes fourteen hours and a very specific cut of beef from a single ranch supplier two states away. The dish is on every review. It is the reason regulars come back. The kitchen staff have spent a year perfecting the technique.

Now picture the call that comes in on a Thursday afternoon: the ranch is closing. The owner is retiring. The last shipment arrives in six weeks.

The restaurant is not in crisis because it uses beef. It is in crisis because of three compounding facts: the dish is on the critical path of the entire business model (high criticality), no other ranch produces this cut at the quality the kitchen has calibrated to (low substitutability), and the owner's retirement was not a rumor anyone tracked until the decision was already made (provider health was not monitored). Six weeks is not enough time to retool the menu, find an alternative supplier, and re-train the kitchen.

The restaurant could have seen this coming years earlier. Not the exact date, but the shape of the risk. They could have asked: what happens if this supplier stops delivering? They could have kept loose relationships with two alternative ranches. They could have built a second signature dish that did not depend on this supplier at all. The cost of that insurance would have been modest. The cost of ignoring it is potentially the restaurant's identity.

Your software stack is the restaurant. Every cloud provider, every open-source library, every third-party API, every upstream team that your service calls — each one is a supplier. Some of them are huge, diversified, and almost certainly still there next year. Some of them are a single developer maintaining a codebase in their spare time. Some of them are healthy, funded, and actively improving. Some of them last had a commit two years ago and have three open CVEs that nobody has acknowledged.

You do not need to be paranoid about every dependency. You need to be clear-eyed about which ones would hurt if they disappeared, how hard they would be to replace, and whether the people behind them are still showing up.

---

## What's actually happening

### The dependency graph as risk surface

Every software project has a dependency graph: the set of external things it relies on to function. Some of those dependencies are direct — you consciously chose them, you import them, you write code against their API. Some are transitive — they are dependencies of your dependencies, invisible until something breaks.

The dependency graph is part of your risk surface. Risk surface means all the places from which a risk can enter your project. Your own code is part of the risk surface. So is the infrastructure it runs on. And so is every node in the dependency graph, because if a node becomes unavailable, behaves differently than you expect, or turns hostile (changes its pricing, pulls its API, changes its license), the blast lands inside your project.

Most teams have a decent intuitive map of their direct dependencies. Almost no teams have a clear map of their transitive ones — or a systematic view of the health and replaceability of either.

The goal of this lesson is not to make you audit every transitive dependency weekly. It is to give you a framework that lets you find the ones that matter most, rate them honestly, and decide how much insurance to carry for each one.

### The five assessment dimensions

When you are evaluating a dependency for risk, you are asking five questions.

**Criticality: could you function without this?**

Not "would it be inconvenient" — could your core system function? A dependency is high criticality if its absence would prevent the system from doing its primary job. A payment processing library is high criticality for an e-commerce service. A charting library might be medium criticality — the service still works, but an important dashboard goes dark. A logging sink might be low criticality — you lose observability but the core flow is intact.

Criticality has a time dimension too. Something might be low criticality right now but high criticality during the period of peak load when you need all your monitoring in place. Be honest about when criticality spikes.

**Substitutability: is there a real alternative, or are you locked in?**

This is different from criticality. A dependency can be high criticality and high substitutability — you need it, but if it goes away you can replace it in a week. Or it can be high criticality and low substitutability — you need it, and there is nothing else that does what it does, or the cost of switching is enormous.

Substitutability is not a binary. It is a spectrum with several axes:

- Are there other providers that offer equivalent functionality? (market alternatives)
- How much of your codebase has been written directly against this provider's proprietary interface versus an abstraction you control? (interface depth)
- How much data or configuration is stored in this provider's proprietary format that would have to be migrated? (data portability)
- How long would a replacement realistically take — days, months, or a full quarter? (switching time)

The combination of criticality and substitutability gives you the most important signal. High criticality plus low substitutability is where your exits plans live. High criticality plus high substitutability tells you to invest in the abstraction layer. Low criticality plus low substitutability tells you to consciously accept the dependency and document why.

**Provider health: is this still being maintained and is the maintainer still around?**

Provider health is the dimension teams most often skip. It includes:

- Is this actively maintained? When was the last commit? Are issues being responded to?
- Is this a one-person OSS project, a small team, a well-funded company, or an arm of a large organization?
- Are there signs of abandonment — open critical bugs with no response, a deprecation notice, a maintainer who has posted that they are stepping back?
- Is the company financially viable? Have there been layoffs, a pivot, a change in ownership?
- Has the license changed recently, or is there active discussion about changing it?

A healthy, well-funded, actively-developed dependency with strong market position is a different risk than a beloved but unmaintained library that is the only thing doing what it does. Both might have the same criticality rating. The second one has a far higher probability of going wrong in a way you cannot predict.

The risk calculus is: criticality × (1 - substitutability) × probability of provider failure. You do not need to put numbers on this. You need to think through each axis so you are not surprised.

**Concentration: how much of your stack lives under one vendor?**

Concentration risk in a dependency portfolio mirrors bus factor in a team. If three of your five critical dependencies are all products of the same cloud provider, or are all backed by the same VC firm, or are all maintained by the same small open-source collective, then a single event that affects that provider affects a disproportionate fraction of your stack at once.

This is a risk that is invisible if you assess dependencies one at a time. You have to look across the whole list and ask: are there correlated failure modes? If this provider has an outage, a pricing change, or a policy change, how many of my critical dependencies fail together?

Concentration is not always avoidable — especially with a major cloud provider where compute, storage, database, and queuing may all be under one roof. But it should be a deliberate, priced decision rather than an accident.

**Contract and SLA: what does the provider actually promise, and what are you assuming?**

This is the dimension where the gap between assumption and reality is most common. Teams often operate with an assumed SLA — a rough sense that a dependency will be available and fast — without ever reading the actual service level agreement.

Actual SLAs frequently contain surprises:

- The uptime guarantee applies only to the API endpoint, not to specific features you depend on
- The SLA excludes scheduled maintenance windows, which can be announced with 24 hours' notice
- The compensation for a breach is credit against future service, not a penalty proportional to your downside
- There is no SLA at all for the open-source library — you are on your own if it has a critical bug

Operating with an assumed SLA rather than the actual SLA is a known risk. You might be fine. You might discover during an incident that the provider met their contractual obligation while your service was fully down.

Read the actual SLA. Note where your assumptions exceed what is promised. That gap is a risk to be named and either mitigated or consciously accepted.

### Lock-in is a risk to be priced, not a word to fear

"Lock-in" has developed a reflexive negative charge in engineering culture. The word conjures cautionary tales of enterprises trapped in expensive contracts, unable to move because their entire stack depends on a single proprietary platform.

Those stories are real. But they are stories about lock-in that was backed into unnoticed, not about lock-in that was consciously weighed.

Some lock-in is a genuinely good trade. A managed database service that handles backups, replication, scaling, and security patches might be worth significant lock-in if the alternative is building and operating all of that yourself. A payment processing provider might have a proprietary API that would take months to move away from — but they also handle PCI compliance, fraud detection, and a decade of edge cases your team would have to reproduce. The lock-in buys real value.

The danger is not choosing a deeply integrated dependency. The danger is choosing it without asking: what would it cost to leave? That question should be asked before you commit, not after you have spent two years building against a proprietary interface.

When you price lock-in consciously, you are doing the same calculation you would do for any risk:

- What is the probability that this dependency becomes hostile or unavailable in your planning horizon?
- What would the impact be if that happened?
- What would it cost to maintain the optionality to leave — an abstraction layer, a periodic migration drill, a maintained alternative integration?
- Is the value you get from the deep integration worth the cost of that optionality, or should you carry the insurance?

Sometimes the answer is: this is a core infrastructure provider with a decade-long track record, we will be on their platform longer than our current product exists, the cost of an abstraction layer is pure overhead, and we accept this lock-in deliberately. That is a fine answer. Write it down.

Sometimes the answer is: this is a relatively new API-based service, the market is moving fast, we have seen pricing changes in this space before, and we should put a thin abstraction layer between our code and their interface so we can swap if we need to. That is also a fine answer. Write that down too.

What is not fine is a codebase where every feature is written directly against a provider's proprietary SDK, nobody on the team has asked what it would take to move, and the answer when the question eventually comes up is: "I don't know, but it would probably take six months." That is backed-into lock-in. That is the restaurant that never thought about what happens when the ranch stops delivering.

### Applying the four responses to dependencies

The four responses from Rung 4 — avoid, mitigate, transfer, accept — map cleanly onto dependency risk.

**Mitigate: abstract behind your own interface.**

You do not remove the dependency. You put a seam between your business logic and the dependency's specifics. Your code calls your abstraction; the abstraction calls the provider. If the provider changes or needs to be replaced, you update the abstraction, not the hundred call sites scattered across your codebase.

This is not free. You pay the cost of designing and maintaining the abstraction. The interface has to be designed at the right altitude — too thin and it leaks provider-specific concepts through anyway; too thick and it becomes a second framework you are responsible for. Done well, it reduces the cost of switching and forces your team to think about the boundary between your logic and the external world.

Abstraction is worth the most when substitutability is medium — there are alternatives, but switching would be painful without it.

**Transfer: choose a managed service with a real SLA.**

For some dependencies, the right response is to pay for a higher tier of service that includes contractual uptime guarantees, support, and defined response times. You are not eliminating the dependency risk; you are transferring some of the downside to the provider's contractual obligations.

Read the SLA. Understand what you are actually getting. A real SLA from a credible provider changes the risk profile meaningfully — not because outages become impossible, but because there is now a defined response commitment, and in some cases, financial accountability for breaches.

This works best for infrastructure dependencies where the provider has strong incentives to maintain the guarantee and the means to do so.

**Avoid: build it yourself.**

For some dependencies, the right answer is to internalize the capability — stop depending on an external provider and own the implementation. This trades dependency risk for ownership cost. You are now responsible for every bug, every security patch, every scaling concern that the external provider was handling.

Building it yourself makes sense when the dependency is uniquely critical, has no credible external alternatives, and the capability is core enough to your domain that owning it is genuinely reasonable. It almost never makes sense for undifferentiated infrastructure: authentication, queuing, caching, storage. You should not be building your own TLS implementation. You should not be building your own relational database. The ownership cost of those things is staggering.

The temptation to build-it-yourself in order to avoid a specific dependency is one of the most common ways teams create a worse version of the risk they were trying to avoid. The external dependency had a team of engineers dedicated to it. Your in-house replacement has you, whenever you have time.

**Accept: consciously acknowledge a healthy, low-criticality, high-substitutability dependency.**

Not every dependency needs a mitigation. A well-maintained, widely-used, permissively-licensed library with multiple active maintainers, a large community, and no meaningful lock-in is a dependency you can accept without much ceremony. Write it down as accepted. Note why. Review it occasionally to confirm the health conditions still hold.

Acceptance without documentation is just not thinking about it. Acceptance with documentation is a deliberate decision that can be revisited.

### The sketched exit plan as cheap insurance

For your critical, least-substitutable dependencies — the ones where criticality is high and substitutability is low — you want a sketched exit plan. Not a detailed migration plan. Not a runbook. A sketch.

A sketched exit plan answers three questions:

1. If this dependency disappeared tomorrow or became untenable, what would we actually do?
2. What are the two or three main steps of that path?
3. How long would it realistically take?

The act of sketching the plan does several things. First, it forces you to find out whether an exit actually exists. Sometimes the answer is "we genuinely cannot replace this in under a year, and that's important to know." Second, it surfaces what would be hardest — the data migration, the interface rewrite, the staff retraining — so you can decide whether to make those things cheaper now. Third, it prevents paralysis in a crisis. When the dependency actually disappears, the team has a starting point instead of starting from zero.

A sketched exit plan is not a commitment to leave. It is insurance. You hope you never need it. You carry it because the cost is low and the value in a crisis is high.

### The quiet deeply-embedded dependency

The most dangerous dependency is not the obvious one you have thought about. It is the one that is deeply embedded in your stack, has been there since the beginning, does something subtle but essential, and has not been consciously evaluated in years.

These often look like:

- A small, single-purpose library that handles one tricky piece of logic — date parsing, a file format decoder, a protocol implementation — that every other part of the stack implicitly assumes is correct
- A transitive dependency you did not choose directly, pulled in by something else, that now has a critical CVE or an abandoned maintainer
- An internal shared service maintained by another team that has slowly become essential to your service's critical path without any formal dependency being declared
- A cloud feature that is not the main product but is load-bearing — a specific configuration API, an event format, a quota behavior — that the provider could change without it appearing in any release notes

These quiet dependencies tend to surface in the worst possible way: in an incident, when you discover that something everyone assumed was stable is either broken, changed, or gone. The countermeasure is systematic enumeration — not just the dependencies you consciously chose, but a walk through the dependency graph asking "what else does this thing need to run?"

---

## The workflow (copy this)

This is a repeatable process for assessing and managing dependency risk on a real project.

**Step 1: Enumerate your dependencies with a wide aperture.**

List everything your service relies on that is not code your team wrote and owns. Include:
- Third-party libraries and packages (direct and key transitive ones)
- External APIs and services (payment processors, identity providers, communication platforms, analytics)
- Cloud infrastructure services (compute, storage, database, queuing, CDN, DNS)
- Internal services owned by other teams that you call at runtime
- Build and deployment tooling that would block a release if it failed

You do not need to list every transitive package — that is noise. But you should go one or two levels below the obvious direct dependencies and ask whether there is anything transitive that is doing something uniquely critical.

**Step 2: Rate each dependency on the three primary dimensions.**

For each dependency, assign a rating on a coarse three-point scale (High / Medium / Low) for:

- **Criticality:** what is the impact on your service if this is unavailable?
- **Substitutability:** how difficult and expensive would it be to replace this?
- **Provider health:** how confident are you that this will still be healthy in two years?

Add a one-line note on each rating that makes the reasoning visible — not just "High" but "High — payment flow stops without this."

**Step 3: Note the actual SLA versus your assumed SLA.**

For dependencies where you have been operating with an assumed SLA, go read the actual one. Write down where the assumption exceeds the contract. These gaps are named risks.

**Step 4: Check for concentration.**

Look across your rated list and ask: are multiple high-criticality dependencies correlated — same provider, same maintainer, same underlying infrastructure? Name any concentrations you find.

**Step 5: Identify your worry.**

Based on the ratings, pick the dependency that worries you most. This is usually the intersection of high criticality, low substitutability, and medium-or-lower provider health. If there is a tie, pick the one where the exit plan is least clear.

**Step 6: Choose a response.**

For your top worry, choose one of: abstract behind an interface (mitigate), invest in a real SLA tier (transfer), build it yourself (avoid), or consciously accept with documented reasoning. Document the choice and the reasoning.

**Step 7: Sketch the exit plan.**

For the dependency you are worrying about most — and any other High-criticality / Low-substitutability combination — write a two-or-three-step sketch of what you would do if this dependency became untenable. Include a rough time estimate.

**Step 8: Put it in the risk register and schedule a review.**

Dependencies are not a one-time assessment. Provider health changes. Alternatives emerge. Your service's critical path shifts. Add the top dependency risks to your risk register with an owner and a review date. Re-rate them on a cadence that matches how fast the ecosystem moves — quarterly for active cloud services, annually for stable well-maintained libraries.

---

## Produce the artifact

Below is the template for the dependency assessment table and exit plan. Fill one row per dependency for all dependencies you enumerate. Complete the exit plan block for your top worry and any other High/Low combinations.

```
## Dependency Assessment — [Project Name]
Date: YYYY-MM-DD   Assessed by: [Name]

| Dependency | Type | Criticality | Substitutability | Provider Health | Actual SLA vs Assumed | Notes |
|---|---|---|---|---|---|---|
| [name] | [library/API/infra/internal] | H/M/L | H/M/L | H/M/L | [gap or "matches"] | [one-line reasoning] |
| [name] | | | | | | |
| [name] | | | | | | |
| [name] | | | | | | |
| [name] | | | | | | |

Concentration check:
[Note any correlated high-criticality dependencies under the same provider or maintainer]

---

## Top Worry: [Dependency Name]

Criticality: [H/M/L] — [one sentence reason]
Substitutability: [H/M/L] — [one sentence reason]
Provider health: [H/M/L] — [one sentence reason]
SLA gap: [describe the gap between assumed and actual, or "none found"]

Chosen response: [Mitigate / Transfer / Avoid / Accept]
Rationale: [1-3 sentences on why this response fits]

### Sketched Exit Plan (if response is Mitigate or contingency backup)

Trigger: [what event would cause us to execute this exit]

Step 1: [describe the first major action — e.g., "evaluate the two alternative providers identified below and run a proof-of-concept against our core use cases"]
Step 2: [describe the second major action — e.g., "refactor the three service modules that call this dependency directly to use the abstraction layer we will build"]
Step 3: [describe the final action if needed — e.g., "migrate stored data from provider-proprietary format to our normalized schema; estimated volume: X"]

Rough time estimate: [e.g., "4-8 weeks with one focused engineer, longer if data migration is large"]
What would make this cheaper to execute: [e.g., "build the abstraction layer now, before we accumulate more direct call sites"]

---

## Secondary Exit Plans (High criticality / Low substitutability)

[Repeat the exit plan block for any other dependency that is High criticality and Low substitutability]

---

## Accepted Dependencies (no action required)

| Dependency | Reason for acceptance |
|---|---|
| [name] | [e.g., "Permissively licensed, 5+ maintainers, 10yr track record, no lock-in"] |
```

---

## Pitfalls

**Pitfall 1: Assuming the SLA says what you hope**

The tell: your team can confidently state what uptime the service guarantees, but nobody has read the actual SLA document in the past year — or ever.

Fix: read the actual SLA before a critical dependency discussion. Take fifteen minutes. Note the exclusions, the definition of "uptime," the compensation terms, and the notice period for changes. Then write down where your assumption exceeds the contract. That gap is a named risk, not a background assumption.

---

**Pitfall 2: Fearing all lock-in equally instead of pricing it**

The tell: engineering discussions about dependency choices center on "we should avoid lock-in" without any analysis of how likely exit is, what it would cost, or what value the deep integration provides. Teams end up building elaborate abstraction layers for stable, commodity dependencies, and building nothing for genuinely risky ones.

Fix: for every significant dependency, ask two questions explicitly: how much lock-in does this create, and what does the lock-in buy us? Answer both before deciding whether to invest in optionality. A managed service that saves three engineer-months per year of operational work might be worth significant lock-in. A small utility library with a few alternatives might not warrant any abstraction at all.

---

**Pitfall 3: Ignoring the tiny unmaintained library at the core**

The tell: the biggest dependencies are well-understood and discussed regularly. Nobody has looked at the medium and small ones. One of them is a parser or codec or protocol implementation that is quietly doing something irreplaceable — and it was last updated four years ago.

Fix: run a periodic health check across your dependency list specifically looking for the combination of small, unmaintained, and load-bearing. Something that is doing something unique, has no active maintainer, and has been embedded for years without anyone thinking about it. When you find one, it does not automatically need to be replaced — but it needs to be consciously evaluated and tracked, not invisible.

---

**Pitfall 4: No exit plan for the most critical dependency**

The tell: when someone asks "what would we do if [critical provider] shut down or tripled their prices next month?" the answer is a long pause followed by "I mean, we'd figure it out." There is no starting point, no known path, no estimate.

Fix: write the sketch. It does not have to be perfect. It does not have to be exhaustive. It just has to answer: what do we actually do, in what order, and how long does it realistically take? Two hours of thinking now prevents three weeks of paralysis later.

---

**Pitfall 5: Building-it-yourself and underpricing the ownership burden**

The tell: a team decides to build a capability in-house to avoid a specific dependency. The decision is made by comparing the cost of the external dependency to the estimated effort to build the replacement — not to the ongoing cost of owning it.

Fix: when you are evaluating build-it-yourself as the avoid response, the analysis must include ongoing ownership: security patches, compatibility updates as the ecosystem evolves, operational monitoring, the cost of fixing bugs, and the opportunity cost of the engineers who will maintain it instead of building product. External dependencies are often much cheaper than they appear once the full cost of the internal alternative is accounted for. Sometimes building it yourself is still the right answer — but it should win on the full accounting, not just the upfront build cost.

---

**Pitfall 6: Assessing dependencies once and treating it as permanent**

The tell: a thorough dependency review was done eighteen months ago. Since then, one major library has changed its license, a key API provider has changed pricing, and an upstream internal service has been deprecated — none of which triggered a re-evaluation.

Fix: dependency risk is not static. Provider health changes. Alternatives emerge. Your service's use of a dependency deepens over time, increasing criticality. Put high-concern dependencies on your risk register with an owner and a review date. The review does not have to be exhaustive each time — a ten-minute health check per dependency per quarter is enough to catch the signals before they become crises.

---

## Terms used

**Dependency:** An external capability your service relies on to function — a library, a service, a platform, or an internal system owned by someone else. Your service does not control the dependency's behavior, availability, or continued existence.

**Vendor risk:** The portion of dependency risk that flows from the organization (commercial or community) behind a dependency — their financial health, maintenance commitment, pricing decisions, and policy choices.

**Criticality:** A rating of how severe the impact would be on your system if this dependency were unavailable. High criticality means core functionality stops. Low criticality means degraded experience or lost instrumentation, but the primary flow continues.

**Substitutability:** A rating of how feasible it is to replace a dependency with an alternative. High substitutability means equivalents exist and switching is a matter of weeks. Low substitutability means the market has no real equivalents, or switching would require months of rewrite and migration.

**Provider health:** An assessment of the likelihood that the entity behind a dependency will continue to maintain and provide it at acceptable quality. Factors include maintenance activity, organizational size and stability, financial health, and signals of abandonment or hostility.

**Lock-in:** The degree to which a system is coupled to a specific provider's proprietary interfaces, data formats, or platform capabilities in a way that makes switching costly. Lock-in is a risk to be consciously priced, not a condition to be reflexively avoided.

**SLA (Service level agreement):** A formal commitment from a provider to a consumer specifying availability, performance, support response times, and remedies for breach. The actual SLA is what the provider has committed to in writing; the assumed SLA is what your team believes it to be.

**Concentration risk:** The risk that a single failure event affects a disproportionate number of your critical dependencies — because multiple dependencies share the same provider, maintainer, or underlying infrastructure.

**Dependency graph:** The full map of things your service depends on, including transitive dependencies — what your dependencies depend on.

**Risk surface:** All the places from which a risk can enter your project. Includes your own code, your infrastructure, and every node in the dependency graph.

**Exit plan:** A sketched sequence of steps your team would take if a dependency became unavailable or untenable. A sketch is sufficient — its value is ensuring an exit path exists and has been thought through, not documenting every detail.

**Abstraction interface:** A layer of code your team owns that sits between your business logic and a dependency's specifics. Your code calls the abstraction; the abstraction calls the provider. Reduces the cost of substitution by limiting how deep provider-specific concepts penetrate the codebase.

**Managed service:** A dependency where a provider handles operational concerns (availability, scaling, patching, backups) in exchange for a fee and, usually, a contractual SLA. Trading some cost and some lock-in for reduced operational risk.

**Transitive dependency:** A dependency of a dependency — something your service relies on indirectly because one of your direct dependencies relies on it.

**Accept:** A deliberate risk response in which you acknowledge a risk and choose to take no active mitigation because the probability, impact, or cost of mitigation does not justify action. Acceptance requires documentation; it is not the same as ignoring.

**Mitigate:** A risk response that reduces the likelihood or impact of a risk materializing. For dependency risk, the primary mitigation is building an abstraction layer that reduces the cost of substitution.

**Transfer:** A risk response that shifts the financial or operational downside of a risk to another party — typically through contract, insurance, or SLA. For dependency risk, choosing a managed service with a real SLA is the common form.

**Avoid:** A risk response that eliminates a risk by choosing not to take the action that creates it. For dependency risk, this means building a capability in-house rather than depending on an external provider — trading dependency risk for ownership cost.

**Risk register:** A living document that records identified risks with owners, responses, ratings, and last-reviewed dates. Dependency risks belong in the register alongside technical and schedule risks.

**Leading indicator:** An observable signal that a risk is moving toward materializing, visible before the impact lands. For dependency risk, examples include declining commit frequency, unanswered issues, layoff news, pricing-change announcements, or license discussion threads.

---

## Going deeper

**Read:**

- The academic literature on supply chain risk in software rarely uses that phrase, but anything written about software composition analysis (SCA) and dependency vulnerability management covers the health dimension well. Your package ecosystem's security advisories feed are a practical starting point.
- For the lock-in pricing mental model, the classic framing comes from platform economics and switching cost theory — the question is always: what is the switching cost today, and how does it grow with continued investment?
- License risk is a specific sub-domain of provider health risk. Read your organization's open-source policy if you have one; if you do not, treat license changes in critical dependencies as a concrete threat to put in the register.

**Practice:**

- Pick one real project you work on. Enumerate its top ten dependencies using Step 1 of the workflow. Then rate each on the three dimensions using Step 2. The exercise itself, even done roughly in an hour, tends to produce one or two surprises about what is in the stack.
- Find the oldest, least-maintained library in your dependency tree. Read its commit history and open issues. Ask yourself: is this doing something irreplaceable? If it were abandoned tomorrow, what would you do?
- Read the actual SLA for the most critical cloud service your project uses. Write down the top three ways it differs from what your team assumes.

**Bridge to Rung 10:**

This lesson has been about developing a clear-eyed picture of your dependency risk and making deliberate choices about how to manage it. But that picture lives in your head and your artifact until you communicate it.

Rung 10 is about the hardest part of risk management: telling the truth about what you have found to stakeholders who may not want to hear it, calibrating the urgency and format of that communication to the audience, and — when the evidence demands it — holding the judgment to pause or stop an effort entirely rather than letting sunk cost carry you forward into a known disaster.

The dependency assessment you produce here is only as valuable as the conversation it enables. A risk register entry that no one reads is just a file. An exit plan that no one knows exists is not insurance — it is archaeology. Rung 10 completes the loop: analysis into communication, communication into decision, decision into action or the courage to stop.
