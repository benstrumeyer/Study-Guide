# Choosing, and Living With the Choice

> The platform decision defended over years: coupled versus headless honestly, MACH as contested position, migration as a content problem, and true cost of ownership.

**Tier:** Master
**Lesson handle:** content-management-systems/L10-choosing-and-living-with-the-choice

## Intuition

Picking a CMS is not like picking a text editor. It's like picking which country you're going to become a citizen of. Today's decision is about today's tax rate and today's weather — how nice the editor UI feels in the demo, how fast you can stand up a proof of concept, whether the sales engineer answered your questions. But citizenship isn't a today decision. It's a decision about the legal system you'll be subject to for years, the exit visa process if you ever want to leave, and whether the country's five-year plan still looks like a place you want to live when year three arrives and the government has changed. Nobody reads the exit-visa rules before they move. Everybody wishes they had, the one time they needed to leave.

That's the posture this rung asks you to hold. Every other rung in this guide taught you how a CMS works — the tree, the content types, the composition model, the lifecycle, the delivery contract, the caching, the extension seams. This rung asks a different question: knowing all of that, would you sign the contract? Not "is this platform good" — every platform in this guide is good at something — but "is this platform good *for this organization, doing this work, for the next five years*, and can I stand in front of a room of skeptics and defend having chosen it?"

Here's the second analogy, because the first one undersells how expensive changing your mind is. Choosing coupled versus headless is like choosing whether to buy a house with a fixed floor plan from a builder who also handles the plumbing, the electrical and the landscaping as one bundled service — or to buy a bare lot and hire your own architect, your own plumber, your own electrician, coordinating them yourself. The bundled builder is faster to move into and someone else owns the plumbing failures. The bare lot gives you a house that's exactly yours, in exchange for you now being the general contractor forever, including at 2 a.m. when a pipe bursts and there's no single number to call. Both are legitimate ways to end up with a house. The mistake is picking the bare lot because you liked the aesthetic photos, without asking yourself whether you actually want to be a general contractor. That's the mistake this rung exists to prevent.

## What's actually happening

### The coupled-versus-headless trade, stated without a sales pitch

Every vendor's marketing page will tell you their approach solves the other approach's problems. Ignore that framing entirely and look at what each one actually does with your money and your team's time.

A **coupled** CMS — Optimizely, Sitecore, Umbraco, in the .NET world this guide has focused on — is one application that both authors and delivers content. Because it's one application, a long list of hard problems come pre-solved: preview is the same rendering path as production, so it can't drift. In-context editing lets an editor click on the live page and change the paragraph they're looking at. Personalisation and link resolution are internal function calls, not integration work. Composition — rung 3's content areas and blocks — renders through the same template pipeline the editor is previewing. You are buying a finished house. The price is that your rendering, your runtime version and your release cadence are now tied to the vendor's release cadence. Rung 9 showed you exactly what that bill looks like when a major version lands: a forced .NET runtime bump, a restructured package graph, a search product that stops being supported, entire features removed outright. You didn't choose any of that work. It arrived because you're a tenant in someone else's building and they decided to renovate.

A **headless** CMS — Contentful, Strapi, Sanity, Payload — stores and serves content over an API and renders nothing. You are buying the lot and the architect's plans. Your front end owns routing, layout composition, link resolution, preview mode, error states, empty states — everything downstream of the fetch, forever, as your own code that your own team maintains. The payoff is real: genuine multi-channel reuse (the same Article feeds a website, a mobile app and a partner feed without three copies of the content), independent deployment (front end and content store release on different clocks), and freedom from any single vendor's opinion about what a page looks like. But that freedom is only real if you have a front-end team capable of exercising it. A headless CMS handed to a team with no bandwidth to build and maintain a rendering layer isn't freedom — it's an unfinished house with the plumbing exposed, and everyone living in it will notice.

Neither of these is the "senior" choice and neither is the "junior" choice. A principal engineer who reflexively reaches for headless because it sounds more modern has made the same category of mistake as one who reflexively reaches for coupled because it's what they know. The only mistake available at this rung is picking the wrong one for *this* organization's editorial needs, channel count, and front-end staffing — and the tell that you've made that mistake is usually visible within a year: editors filing tickets asking why preview doesn't match production, or a front-end team quietly rebuilding routing and link resolution from scratch because nobody budgeted for it up front.

### MACH: a real acronym describing a contested position, not a settled consensus

**MACH** stands for **Microservices, API-first, Cloud-native, Headless** — a composable architecture philosophy where you assemble best-of-breed products (a headless CMS, a separate search product, a separate personalisation product, a separate commerce engine) rather than buying one vendor's integrated suite. It was pitched, correctly, as an antidote to monolithic vendor lock-in: no single company controls your entire stack, and you can swap any one piece without touching the others.

Treat that pitch as one side of a real argument, not as the final word, because the industry itself is now openly arguing the other side. There's a documented failure mode with an actual name — the **MACH monolith** — where the orchestration layer gluing all those best-of-breed products together becomes its own tangled, load-bearing, hard-to-replace system, which is exactly the coupling MACH promised to remove. There's a documented pattern of **MACH-washing**, where vendors relabel an existing product with MACH terminology without meaningfully changing its architecture. And there's a documented pattern of **composable regret** — teams that adopted a fully composable stack and found themselves maintaining more integration surface than the monolith they left ever required of them.

None of that means MACH is wrong for your project. It means the honest move is arithmetic, not vibes: count the seams. Every additional independently-versioned vendor in your stack is an integration you own, a failure mode you must handle when that vendor has an outage or ships a breaking change on their own schedule, and a contract renewal you must survive on your own negotiating leverage. A stack with three well-integrated best-of-breed products can be a genuine improvement over a bloated monolith. A stack with nine loosely-coordinated products, each administered by a different vendor's support queue, is not composable — it's just distributed lock-in with extra steps. Adoption survey numbers projecting how much of the industry "will be MACH-based" belong to the vendor consortium promoting the term; cite them, if you cite them at all, as marketing, not as evidence about your specific decision.

```mermaid
flowchart TD
    A["Composable / MACH stack proposal"] --> B{"How many independently<br/>versioned vendors does<br/>this actually require?"}
    B -- "2-3, each earning<br/>its place" --> C["Likely a real win:<br/>best-of-breed without<br/>excess glue code"]
    B -- "5+, glued together<br/>by custom orchestration" --> D["Warning sign:<br/>the orchestration layer<br/>is becoming the monolith"]
    D --> E{"Who owns the<br/>orchestration layer<br/>when it breaks at 2am?"}
    E -- "A named team,<br/>with a runbook" --> C
    E -- "Nobody, it grew<br/>organically" --> F["This is a MACH monolith.<br/>You have reintroduced<br/>the coupling you were<br/>trying to remove"]
    C --> G["Re-count in 18 months.<br/>Vendor sprawl accretes<br/>quietly"]
    F --> G
```

### Migration is a content problem wearing a tooling costume

When people estimate a CMS migration, they estimate the tooling: write a script, hit the old API, hit the new API, done in a sprint. That estimate is wrong almost every time, and it's wrong for the same reason rung 5 warned you about: **the hard part is the model, not the pipe**.

Every fact that a previous team buried inside rich text — the price, the date, the spec sheet, the speaker's name — has to be extracted by hand or by a parser you write, because the source system never asserted that it was a price, a date, or a name. It asserted that it was a paragraph. You are doing archaeology on your own organization's past shortcuts, at scale, under a deadline. That's rung 5's sin coming due, exactly as promised.

Beyond the model mapping itself, a real migration has to solve, in roughly this order:

1. **Stable identity across the move** — does the same logical piece of content keep an identifier anyone can trace from old system to new, or does history quietly become unrecoverable the moment you cut over?
2. **URL redirects at scale** — every published URL the old system ever served, mapped to its new home, because a migration that breaks inbound links and search rankings is a migration that costs the business measurable traffic on day one.
3. **Media and its metadata** — not just the binaries, but the alt text, the rights expiry, the credit line rung 7 taught you to model as first-class fields, none of which survives a naive file copy.
4. **Version history** — usually sacrificed, because carrying every draft and revision across a system boundary is expensive and rarely automated by either vendor. That should be a decision made out loud, with someone signing off on the loss, not a fact discovered three months later when legal asks for a revision that no longer exists.
5. **Editorial retraining** — the people who make this system valuable every day are about to have their daily tool replaced out from under them, and a technically flawless migration that leaves editors unable to do their jobs on day one is still a failed migration.
6. **The cutover strategy** — big-bang (everything moves at once, on one date) versus phased (sections or content types move over time, with both systems live simultaneously). Phased is usually gentler on the organization and meaner on the engineering, because now you're running two systems' worth of publish, cache and search infrastructure at once, and you have to keep them from disagreeing about what's live. Rung 9's warning about a coupled platform's major-version Graph incompatibility is exactly this trap in miniature: two versions of the same product that can't share one search/delivery index make "run them side by side for six months while we migrate section by section" a much harder promise to keep than it sounds on a slide.

```mermaid
flowchart LR
    A["Old CMS content"] --> B["Model mapping<br/>(extract facts buried<br/>in rich text)"]
    B --> C["Stable ID scheme<br/>across both systems"]
    C --> D["URL redirect map<br/>at scale"]
    D --> E["Media + rights metadata<br/>carried forward"]
    E --> F{"Version history:<br/>carry it or<br/>sacrifice it?"}
    F -- "Carry it" --> G["Explicit migration<br/>engineering cost"]
    F -- "Sacrifice it" --> H["Explicit sign-off,<br/>not a silent loss"]
    G --> I["Editorial retraining"]
    H --> I
    I --> J{"Cutover strategy"}
    J -- "Big bang" --> K["One date, one risk window,<br/>simpler infra during the move"]
    J -- "Phased" --> L["Gentler on the org,<br/>harder on engineering:<br/>two systems live at once,<br/>must not disagree"]
```

Treat every migration-tooling claim — "we auto-migrate from any CMS," "our codemod handles the whole rewrite" — the way rung 6 taught you to treat vendor feature claims generally: verify against current documentation before you plan a timeline around it, because the gap between "the tool rewrites 90% of call sites" and "the tool handles your migration" is exactly the 10% that eats the schedule.

### True cost of ownership: price the whole life, not the licence

The number on the vendor's pricing page is the least useful number you will use in this decision, because it prices the day you sign, not the five years you live with the choice. The real cost of ownership has at least five components, and most organizations only ever price the first one:

- **Licence and hosting.** The number everyone starts with, and the smallest piece of the real total.
- **Upgrade cadence, and who pays for it.** Rung 9 gave you a worked example: a major version can force a runtime bump, a restructured package graph, a rewritten search integration, and a redesign of any feature the vendor removed outright. That's not a one-time migration cost — it recurs on the vendor's schedule, not yours, for as long as you run the platform.
- **Runtime lifecycle.** A CMS pinned to a runtime that has reached end of support is not a hypothetical risk, it's a security problem with a delivery date already printed on a calendar somewhere. Track the runtime's support window as carefully as you track the CMS vendor's own roadmap, because the two clocks don't always tick together.
- **The talent pool for the platform in your hiring market.** A platform with a thin local talent pool means every hire is a training investment and every departure is a knowledge-loss event. This is invisible in a demo and decisive three years in.
- **Vendor direction.** Where is the company actually investing? A platform that still technically works but is no longer where the vendor puts its engineering effort is a slow, entirely predictable cost — support tickets that used to get fixed now get triaged into a backlog, and the feature you need next never quite ships, because the roadmap moved to the vendor's new bundled product. A rebrand, a leadership change, an acquisition, a product renamed and folded into a bigger suite — none of these are neutral events for a five-year-old deployment. They're signals about which system will get the vendor's attention when something breaks, and which one won't.

Put a number, even a rough one, on all five, for a five-year horizon, before you sign. The vendor's number is the entry fee. These five are the rent.

## The workflow (copy this)

1. **Inventory the editorial reality, not the wishlist.** How often does non-technical staff need to compose new layouts themselves, right now, this quarter? Not "might want to someday" — actually need, today. This answers rung 10's first fork: heavy in-context composition pulls you toward coupled; content that mainly feeds apps and channels pulls you toward headless.
2. **Inventory the channels the content must reach.** One website only, or website plus app plus partner feed plus email? More channels raise headless's value, because reuse is its whole argument.
3. **Inventory the front-end team's actual bandwidth**, not its stated ambition. Headless's freedom is only real value if a team exists that will build and maintain routing, preview, link resolution and composition. If that team doesn't exist, headless is a trap dressed as an upgrade.
4. **Count every independently-versioned vendor the proposed stack requires.** Write the number down. If it's five or more, name who owns the orchestration layer between them before you proceed — not "the platform team," a specific accountable group.
5. **Price the five-year total cost of ownership**, using all five components above, not just the licence line. Put this number next to the vendor's quoted price and notice the gap.
6. **Write the strongest honest case against the choice you're leaning toward.** Not a strawman — the real objection a skeptical principal engineer would raise, in their words, with the actual weak points named.
7. **Write the migration and exit plan before you sign**, not after you regret it. If you can't sketch how you'd get content *out* of this system in three years, you don't understand what you're committing to.
8. **Decide, and write the decision down** with the reasoning attached, so that year-three you — or your successor — can see why year-one you chose this, instead of re-litigating it from scratch under pressure.

## Produce the artifact

Two documents, both real, both defensible to a skeptical reader.

**Document one: the case against.** Pick the CMS you know best — the one you'd reach for by default. Write the strongest honest argument against using it for a new project, in a form a skeptical principal engineer would sign off on as fair. Not a token concession followed by a rebuttal — an argument that, if you read only this document, would talk someone out of the platform. Name the real cost: the upgrade treadmill if it's coupled, the integration debt if it's headless, the seam count if it's composable, the talent-pool risk, the vendor-direction risk. If you can't write a genuinely convincing case against your own default, you don't understand its tradeoffs well enough to have earned the default.

**Document two: the decision.** For a real project — a real client, a real product, or a stand-in you can defend in specific detail — write the platform decision itself. It must include:

- The editorial-composition and channel-count reasoning that drove the coupled-versus-headless call.
- The seam count if any composable/MACH elements are involved, and who owns the orchestration.
- A five-year total-cost-of-ownership estimate covering licence, upgrade cadence, runtime lifecycle, talent pool and vendor direction.
- A migration and exit plan — how content, identity, URLs, media and history would move if this decision needs to be reversed in three years.
- One paragraph, written as if speaking to a skeptical principal engineer, and one paragraph, written as if speaking to a skeptical marketing director, both defending the same decision in each reader's own terms.

Then actually defend it, out loud, to someone who prefers the other answer. If you can't hold both rooms — the engineers who reject decisions made without them, and the editors who reject architectures that make their daily work worse — the decision isn't finished. It's a future replatform with a longer fuse, and you'll be the one explaining it in year three.

## Pitfalls

**Deciding on a feature checklist instead of an organizational fit.** Every CMS in this guide can, technically, do almost everything the others can do, with enough custom code. The question was never "can it," it's "who builds and maintains the part it can't do out of the box, and do we have that team." A checklist hides that question behind a column of green checkmarks.

**Pricing the licence and stopping there.** The licence is the smallest number in the real total. Skipping the upgrade-cadence, runtime-lifecycle, talent-pool and vendor-direction components produces a total-cost estimate that will be wrong by a wide margin, discovered piecemeal, over years, by whoever inherits the decision.

**Treating a MACH adoption-percentage survey as evidence about your project.** A number describing what a vendor consortium says the industry will do next year says nothing about whether your organization has the team to run five independently-versioned vendors without the orchestration layer becoming its own monolith.

**Skipping the migration plan because "we're not migrating anytime soon."** The plan you never wrote is the plan you're forced to improvise under pressure, mid-outage or mid-vendor-crisis, three years from now — precisely when you have the least slack to design it carefully.

**Letting only engineers, or only editors, make the call.** A decision only one of those groups endorses isn't a decision. It's a future replatform, because the group that was excluded will eventually generate enough friction — support tickets, workarounds, quiet rebellion — to force a reconsideration.

**Assuming a phased migration is automatically safer than a big-bang one.** Phased migrations are gentler on the organization but can be meaner on engineering, especially when the old and new systems can't cleanly coexist — rung 9's warning about incompatible search/delivery indexes across major versions is exactly this trap. "Phased" is a real strategy, not a free safety option; it has its own failure modes and its own cost.

**Confusing "the vendor hasn't announced an end-of-life date" with "this platform has no clock running on it."** Silence about a formal deprecation date is not the same as active investment. Watch where the vendor's engineering effort and forward roadmap are actually going, not just what they haven't officially killed yet.

## Terms used

- **Coupled CMS** — a system where the authoring application and the delivery application are the same application; it renders the page it lets editors compose and preview.
- **Headless CMS** — a system that stores and serves content over an API and renders nothing; the front end owns everything downstream of the fetch.
- **MACH** — Microservices, API-first, Cloud-native, Headless: a composable architecture philosophy of assembling best-of-breed products rather than one integrated suite.
- **MACH monolith** — the failure mode where the custom orchestration layer gluing a composable stack together becomes its own tangled, hard-to-replace system, reintroducing the coupling MACH was meant to remove.
- **MACH-washing** — relabeling an existing product with MACH terminology without meaningfully changing its architecture.
- **Composable regret** — the documented pattern of teams adopting a fully composable stack and ending up maintaining more integration surface than the monolith they left.
- **Seam** — an integration point where one vendor's product meets another, or where custom code meets a platform's supported extension point; every seam is something you own when it breaks.
- **Total cost of ownership (TCO)** — the full multi-year cost of a platform decision: licence, hosting, upgrade cadence, runtime lifecycle, talent pool and vendor direction, not just the quoted price.
- **Vendor lock-in** — dependency on a specific vendor's product, release cadence or pricing such that switching away carries a real, often underestimated, cost.
- **Cutover strategy** — the plan for how and when traffic and editorial work move from an old system to a new one: big-bang (all at once) or phased (incrementally, with both systems live simultaneously).
- **Stable identity** — a content item keeping a traceable identifier across a system migration, so history and references don't silently break at the boundary.

## Going deeper

- [Rung 9 — Extending the Platform Without Fighting It](./L09-extending-without-fighting-the-platform.md) — the seam-versus-off-seam judgment and the upgrade-treadmill example this rung's TCO argument builds on.
- [Rung 6 — Headless and the Delivery Contract](./L06-headless-and-the-delivery-contract.md) — the capability list you take back when you go headless, priced honestly here.
- [Rung 8 — Delivery, Caching, and Invalidation](./L08-delivery-caching-and-invalidation.md) — where personalisation and experimentation architecture decisions feed into the platform choice.
- [Concepts](../concepts.md) — the full ladder this lesson sits atop.
- [Rubric](../rubric.md) — self-rate your judgment at this rung.
- [Dictionary](../dictionary.md) — every term defined once, in one place.
- [Tools](../tools.md) — the vendor landscape referenced throughout this rung.
