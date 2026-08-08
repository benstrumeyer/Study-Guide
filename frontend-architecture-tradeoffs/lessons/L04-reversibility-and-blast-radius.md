# Reversibility, Blast Radius, and Decision Records
> **Calibrate your rigor to the cost of being wrong**: one-way doors earn the full evaluation method; two-way doors get decided fast and revisited cheaply.

**Tier:** Novice  ·  **Lesson handle:** Classify three decisions from your app as one-way or two-way doors with blast-radius estimates, then write a complete ADR for the most irreversible one.

---

## Intuition

Imagine you are hiking in an unfamiliar forest. You reach a fork. The left path has a sign: "Trail loops back to this junction in 20 minutes." The right path has a sign: "Rope bridge over canyon — one-way, bridge removed after crossing."

You do not need to deliberate for forty-five minutes at the left fork. Walk down it, see what is there, walk back if you dislike it. The cost of being wrong is twenty minutes.

At the right fork you stop. You ask questions. You check your water supply, your daylight, whether anyone knows where you went. You write a note. The cost of being wrong is not twenty minutes — it is a canyon.

Architecture decisions work exactly the same way. Some are the left fork: you pick an answer, ship it, and swap it out next sprint if it turns out to be wrong. Others are the right fork: once you cross, extracting yourself is months of pain, migration risk, and probably some customer-visible breakage.

Jeff Bezos named this distinction publicly in 2015 in a shareholder letter. He called them **Type 1 decisions** (one-way doors, slow down, be careful) and **Type 2 decisions** (two-way doors, decide fast, iterate). The framing stuck in engineering culture because it solves a real failure mode: teams that treat every decision like a one-way door become slow and paralyzed by process; teams that treat every decision like a two-way door accumulate irreversible debt that eventually forces a rewrite.

The second concept this lesson introduces is **blast radius**: not just "can we reverse this?" but "if we get this wrong and have to fix it, who and what gets dragged into the repair?" A decision that affects one module has a small blast radius. A decision that is encoded into your URL structure, your data model, your authentication contracts, and your deployment pipeline simultaneously has a blast radius that spans teams, codebases, and possibly end-user–facing breaking changes.

Reversibility and blast radius together tell you how much time to spend deciding and how carefully to document the outcome. That is the whole lesson.

---

## What's Actually Happening

### The two-door taxonomy

A **two-way door** is a decision you can walk back in a day or a week without material harm. Characteristics:

- The decision is **localized**: it lives in one file, one module, one service boundary, and its effects do not leak across many surfaces.
- **Reversion is mechanical**: you can swap the implementation without touching public contracts, stored data, or anything a consumer depends on.
- The **cost of delay** often exceeds the cost of a wrong choice. Waiting another sprint to pick a local state management pattern costs more in blocked work than just picking one and changing it later if it is wrong.

A **one-way door** is a decision whose reversion is expensive enough to matter in a planning conversation. Characteristics:

- The decision is **load-bearing**: it constrains many other decisions. Choosing a rendering model constrains your deployment target, your data-fetching patterns, your SEO approach, and your caching strategy simultaneously.
- **Reversion requires migration**: changing your mind means converting stored data, updating public URLs, renegotiating API contracts, or rewriting large surface areas.
- The **cost of a wrong choice** is measured in weeks or months of future engineering time, not hours.

Neither category is a moral judgment. Most frontend decisions are two-way doors. That is healthy — it means you can move fast in most directions. The problem is treating one-way doors as two-way doors because that feels faster right now.

### Blast radius

Blast radius is the answer to: "If this decision turns out to be wrong, what is the total scope of the repair?"

You estimate blast radius along three axes:

**Surface area:** How many files, modules, components, or services encode this decision? A CSS-in-JS choice that lives inside a design system package has a smaller surface area than the same choice scattered across 400 component files. A URL routing scheme is in every link, every redirect, every server config, every analytics event, every email you have ever sent — its surface area is the entire product.

**Coupling:** How many other decisions does this one constrain? A choice of rendering strategy (server-side vs. client-side) is highly coupled: it affects where data fetching happens, how you handle authentication, what your CDN configuration looks like, and what your build pipeline produces. A choice of icon library is almost entirely uncoupled.

**External commitment:** Have you made a public contract with this decision? API routes, publicly shared URLs, and cookie names are examples. Once a user has bookmarked a URL or another team's service depends on an API shape, reversing that decision requires coordination outside your codebase — and often outside your company.

A decision can be low reversibility (hard to walk back mechanically) but small blast radius if it is contained. A decision can be high reversibility (mechanically easy to change) but large blast radius if changing it requires touching hundreds of files. The interesting cases are the ones that combine low reversibility with large blast radius: those are the decisions that sink projects.

### The coupling matrix

A useful mental model is to lay decisions out on two axes:

```
                High blast radius
                       |
  Easy to reverse      |       Hard to reverse
  (can migrate fast)   |       (migration is costly)
                       |
  [Warn and track]     |     [Full method + ADR]
  ———————————————————————————————————————————————
  [Decide and ship]    |     [Decide fast, document well]
                       |
                Low blast radius
```

Top-right quadrant (hard to reverse, high blast radius): these are your irreversible one-way doors. Run the full evaluation method from L03. Write an ADR. Revisit with a scheduled trigger.

Top-left quadrant (easy to reverse, high blast radius): these feel reversible, but a reversion would be expensive simply because of surface area. Decide deliberately but not agonizingly. Document the decision so a future engineer can run the reversal mechanically without archaeology.

Bottom-right quadrant (hard to reverse, small blast radius): pick carefully, but if you are wrong the containment is manageable. Write a lightweight record.

Bottom-left quadrant (easy to reverse, small blast radius): decide in fifteen minutes, ship it, move on. Do not write an ADR for this.

### Architecture Decision Records

An **ADR** (Architecture Decision Record) is a short document that captures one significant architectural decision: the context it was made in, the options considered, the choice made, and the consequences — including the tradeoffs accepted. The format was formalized by Michael Nygard in 2011 and has been a standard practice in engineering organizations ever since.

The critical insight in Nygard's framing is that the context is as important as the decision. A future maintainer reading "we chose GraphQL" without context cannot evaluate whether to revisit that choice. A future maintainer reading "we chose GraphQL because we had three consumer teams each needing different field subsets and REST was producing massive over-fetching; we accepted the complexity of a schema registry and the operational burden of a GraphQL gateway" can evaluate whether those conditions still hold.

ADRs are not meant to be long. They are meant to be honest. A good ADR captures the moment a decision was made well enough that a future engineer can decide whether reality has shifted enough to revisit it.

ADRs live in your repository, versioned alongside the code they govern. Common conventions place them in `docs/adr/` or `docs/decisions/`. They are numbered sequentially (`ADR-001`, `ADR-002`, ...) so they can be referenced from code comments, pull requests, and onboarding docs. Once an ADR is superseded, you do not delete it — you update its status to `Superseded by ADR-NNN` and write a new one explaining the change.

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Accepted
    Accepted --> Superseded
    Accepted --> Deprecated
    Superseded --> [*]
    Deprecated --> [*]
```

*An ADR is always in exactly one status; superseding never deletes the record, it links forward to the new one.*

---

## The Workflow (Copy This)

Run this procedure whenever you are about to make or document a significant frontend decision.

**Step 1: Name the decision.**
Write it as a single question with a verb: "How should we handle client-side authentication state?" or "What rendering strategy will we use for the product listing page?" A named decision is one you can classify. An unnamed decision is one that happens implicitly and gets regretted later.

**Step 2: Classify the door type.**
Ask two questions:
- "If we pick the wrong answer and have to change it in six months, how many days of engineering work is the reversal?" Under two days: probably two-way. Over ten days: probably one-way. Between two and ten: look at blast radius.
- "Does this decision constrain other decisions?" If it forces your hand on three or more other choices, it is more likely one-way.

**Step 3: Estimate blast radius.**
List the surfaces this decision touches: files, modules, services, public contracts, downstream teams, stored data. Assign a rough scope: contained (one module), distributed (many files in one repo), cross-boundary (API contracts, stored data, or other teams).

**Step 4: Choose your rigor level.**
- Two-way door, small blast radius: decide in fifteen minutes with your current information. No ADR required. Leave a brief comment in the code if the choice is non-obvious.
- Two-way door, large blast radius: run a quick option compare (see L03), pick, and leave a short note either inline or in a lightweight doc. You do not need the full ADR format, but the "why" should be findable.
- One-way door, any blast radius: run the full evaluation method. Write a full ADR before committing.

**Step 5: Write the ADR (for one-way doors).**
Use the template in the next section. Fill every field. Be honest about the downsides of the option you chose — an ADR with no listed cons is a sign someone was writing advocacy rather than a decision record.

**Step 6: Set a revisit trigger.**
The moment you write the ADR, add one sentence under "Consequences" that reads: "Revisit this decision if [specific condition]." Examples: "if our team grows beyond 10 frontend engineers", "if time-to-interactive on low-end devices exceeds 5 seconds", "if a third consumer team requires a different data shape." This is the circuit breaker that prevents ADRs from becoming stale dogma.

**Step 7: Link the ADR to the code.**
Add a comment at the relevant entry point — the root layout, the auth provider, the routing config — that points to the ADR: `// See docs/adr/ADR-003 for why we chose X over Y`. Future engineers will thank you.

---

## Produce the Artifact

### Part A: The classification table

Take three decisions from your current or most recent frontend project. For each one, fill in this table. If you do not have an active project, use the reference scenario at the bottom of this section.

```
| # | Decision                          | Door type  | Reversal cost (days) | Blast radius scope | Surfaces touched                    | Rigor needed   |
|---|-----------------------------------|------------|----------------------|--------------------|-------------------------------------|----------------|
| 1 | <name the decision>               | One-way /  | ~N days              | Contained /        | <list: files, contracts, teams>     | Full ADR /     |
|   |                                   | Two-way    |                      | Distributed /      |                                     | Quick note /   |
|   |                                   |            |                      | Cross-boundary     |                                     | Decide & ship  |
| 2 | ...                               | ...        | ...                  | ...                | ...                                 | ...            |
| 3 | ...                               | ...        | ...                  | ...                | ...                                 | ...            |
```

**Reference scenario (use this if you have no active project):**

You are building a medium-sized e-commerce storefront: a product catalog, a cart, a checkout flow, and a user account section. You are a team of four engineers. The site will be public-facing and SEO matters. You are three weeks into the project.

Decisions to classify:
1. Whether to store cart state in `localStorage`, a server-side session, or a React context that resets on page reload.
2. Whether to use CSS Modules or Tailwind CSS for component styling.
3. Whether to render product listing pages server-side (SSR/SSG) or client-side (SPA with API calls).

Work through the classification table for these three before reading the worked example below.

---

**Worked example for the reference scenario:**

Decision 1 — Cart state storage:

Cart state stored in `localStorage` survives page reloads and browser closes, which has UX implications. Cart state on the server is accessible across devices and enables server-side cart validation. Cart state in React context only is lost on reload.

- Reversal cost: If you start with `localStorage` and migrate to server-side sessions, you need to: write a migration path for existing carts, add server infrastructure, update every cart read/write call. Call it 8–12 days.
- Blast radius: Distributed to cross-boundary. The cart is touched by the product listing page (add to cart), the cart page, the checkout flow, the header (cart count badge), and the server if you later add validation. If you also expose a cart API to a mobile app, you have crossed a boundary.
- Classification: One-way door with distributed-to-cross-boundary blast radius. Full ADR required.

Decision 2 — CSS Modules vs. Tailwind CSS:

- Reversal cost: This is mostly find-and-replace work. A component written in CSS Modules has a `.module.css` file alongside it; a component written in Tailwind has utility classes inline. Migrating 100 components is tedious but mechanical. Call it 3–5 days of someone's time, no risk of breaking behavior.
- Blast radius: Distributed (touches every component file) but no external contracts, no stored data, no other teams.
- Classification: Two-way door, large blast radius (because of surface area). Run a quick option compare, write a brief rationale in the repo (a one-paragraph `docs/decisions/styling.md` is enough), then ship it.

Decision 3 — SSR vs. client-side rendering for product listings:

- Reversal cost: The rendering strategy is encoded in your framework configuration, your deployment target (a Node server vs. a static CDN), your data-fetching patterns (`getServerSideProps` vs. `useEffect` + API call), your caching strategy, and your SEO metadata approach. Changing from SSR to CSR or vice versa means restructuring data fetching in every page, redeploying to a different infrastructure target, and potentially rewriting your caching layer. Call it 15–25 days plus deployment risk.
- Blast radius: Cross-boundary. Touches framework config, deployment config, every product page, SEO meta tags, CDN rules, and potentially your analytics setup (server-side rendering events fire differently than client-side events).
- Classification: One-way door with cross-boundary blast radius. Full ADR required.

---

### Part B: The ADR

Write a full ADR for the most irreversible decision you identified. Use this template verbatim:

```markdown
# ADR-[NNN]: [Short noun-phrase title, e.g., "Server-Side Rendering for Product Listing Pages"]

**Date:** YYYY-MM-DD
**Status:** Proposed | Accepted | Superseded by ADR-NNN | Deprecated

---

## Context

What is the situation that makes this decision necessary? Describe the system as it stands now, the pressures or requirements driving this choice, and any constraints (technical, organizational, time) that shape the option space. Write this in the present tense as if capturing a snapshot: a future reader should understand the world as it was when this decision was made.

Include:
- What the system does (briefly)
- What specific need or problem is forcing a choice now
- Any non-negotiable constraints
- The criteria being optimized for (refer to L02 outputs if you ran that exercise)

---

## Options considered

List every serious option. For each one, give two to four bullet points covering the realistic upsides and downsides against your criteria. Do not pad this section with options you never seriously considered — that is advocacy theater. But do not omit options you rejected early — a future reader who finds the same options needs to know why you ruled them out.

### Option A: [Name]
- Pro: ...
- Pro: ...
- Con: ...
- Con: ...

### Option B: [Name]
- Pro: ...
- Pro: ...
- Con: ...
- Con: ...

### Option C: [Name] (if applicable)
- ...

---

## Decision

State the choice in one sentence. Then explain the reasoning in two to five sentences. The reasoning should name which criteria tipped the balance and why the cons of the chosen option are acceptable given the current context.

---

## Consequences

### What this enables
Bullet list. What does this choice make easier, faster, or possible?

### What this constrains
Bullet list. What does this choice make harder, slower, or impossible? Be honest. If it creates technical debt, name the debt.

### What we are accepting
Write one to three sentences about the downside you are knowingly tolerating and why that tradeoff is acceptable at this stage.

### Revisit trigger
"Revisit this decision if [specific measurable condition changes]."

---

## References
- Link to relevant criteria doc (L02 output), evaluation scorecard (L03 output), or external reading.
```

---

**Worked ADR for Decision 3 from the reference scenario:**

```markdown
# ADR-001: Server-Side Rendering for Product Listing Pages

**Date:** 2025-03-15
**Status:** Accepted

---

## Context

We are building a public-facing e-commerce storefront for a mid-market outdoor gear retailer. The product catalog has approximately 4,000 SKUs across 80 categories, updated nightly via a supplier feed. Traffic is primarily organic search (SEO is a primary acquisition channel). The engineering team is four people, all comfortable with React; two have prior Next.js experience.

We are choosing a rendering strategy for the product listing pages (PLPs) — the category pages that show a grid of products with filtering, sorting, and pagination. This choice must be made now because it determines our deployment target, data-fetching patterns, and CDN caching configuration, all of which block the first sprint of PLP development.

Constraints:
- Google indexability is non-negotiable: PLPs are the primary SEO landing surface.
- Infrastructure must be deployable by a team of four with no dedicated DevOps; we cannot operate a complex microservices backend.
- First Contentful Paint on a mid-range mobile device should be under 2.5 seconds on a 4G connection.
- Time-to-first-feature is approximately 3 weeks; we cannot afford a large up-front infrastructure investment.

---

## Options considered

### Option A: Static Site Generation (SSG) with incremental revalidation
- Pro: Fastest possible TTFB — pages are pre-rendered HTML served from CDN edge.
- Pro: Zero server compute cost per request; scales to any traffic level with no ops overhead.
- Pro: Google indexes pre-rendered HTML with no complications.
- Con: Inventory and pricing data can be stale by up to the revalidation window; if the window is short (< 1 minute), build load is high.
- Con: Personalization (e.g., user-specific pricing tiers) requires client-side hydration on top of the static shell, adding complexity.

### Option B: Server-Side Rendering (SSR) on each request
- Pro: Data is always fresh; no stale inventory or pricing shown to users.
- Pro: Server can apply user-specific context (geo-pricing, logged-in state) before the first byte is sent.
- Pro: Google indexes fully rendered HTML.
- Con: Requires a running Node server (or serverless functions), adding deployment complexity and per-request compute cost.
- Con: TTFB is higher than SSG; caching must be managed explicitly.

### Option C: Client-Side Rendering (SPA with API calls)
- Pro: Simplest deployment — just static files on a CDN.
- Pro: Rich interactivity (filtering, sorting) has no round-trip cost after the initial load.
- Con: Google crawls a mostly empty HTML shell; effective SEO for PLPs would require a separate prerender service, adding significant complexity.
- Con: First Contentful Paint is delayed until JS downloads, parses, and fetches data — likely 3–5 seconds on mid-range mobile on 4G, failing our performance constraint.

---

## Decision

We will use SSG with incremental revalidation (Option A), with a revalidation window of 5 minutes for pricing and availability, and a fallback to SSR for pages not yet built (Next.js `fallback: 'blocking'`). SSG meets the performance constraint, eliminates server ops burden, and satisfies Google indexability. The 5-minute staleness window is acceptable because our catalog changes nightly in bulk rather than in real-time; we are not an auction or flash-sale platform. Personalization is out of scope for v1, removing SSG's main weakness in this context.

---

## Consequences

### What this enables
- Product listing pages load from CDN edge, meeting the < 2.5 s FCP target on mid-range mobile.
- Zero per-request compute cost; CDN handles traffic spikes without ops intervention.
- Google indexes fully rendered HTML with product names, descriptions, and structured data.
- No Node server to operate; deployable to Vercel or Netlify by a four-person team.

### What this constrains
- Real-time inventory accuracy is not possible; maximum freshness is 5 minutes.
- User-specific pricing or personalized listing order requires client-side hydration after the static shell loads (added complexity if we need it in v2).
- Each revalidation cycle rebuilds affected pages; if the catalog grows to 100,000 SKUs or revalidation windows shrink below 60 seconds, build infrastructure will need revisiting.

### What we are accepting
We are accepting up to 5 minutes of stale pricing and availability data in exchange for CDN-edge performance and zero server ops burden. This is acceptable because our supplier feed updates nightly and our pricing does not change intraday. If either of those assumptions changes, this tradeoff becomes untenable.

### Revisit trigger
Revisit this decision if: (a) we introduce real-time inventory (e.g., limited-quantity flash sales), (b) we introduce user-specific pricing tiers that must be server-enforced, (c) catalog size exceeds 50,000 SKUs and revalidation latency begins affecting perceived freshness, or (d) time-to-interactive on mid-range mobile exceeds 3 seconds in production RUM data.

---

## References
- L02 criteria extraction: see `docs/decisions/criteria-2025-03.md`
- L03 evaluation scorecard: see `docs/decisions/rendering-scorecard-2025-03.md`
- Next.js ISR documentation: https://nextjs.org/docs/pages/building-your-application/data-fetching/incremental-static-regeneration
```

---

## Pitfalls

**Pitfall 1: Classifying every decision as a two-way door to move faster.**

The failure mode: a team that is under delivery pressure labels every decision "we can change it later" and ships without ADRs. Then six months in, the product is built on three or four quietly irreversible choices that no one documented, the original engineers have moved to other teams, and no one knows why things are the way they are.

The fix: Before labeling a decision two-way, ask explicitly: "What would the reversal actually require?" If you cannot answer that question concretely in two sentences, it is probably a one-way door.

**Pitfall 2: Writing an ADR that documents the decision but not the rejected options.**

The failure mode: "We chose GraphQL. It gives us flexible queries and reduces over-fetching." A future engineer considering a migration to tRPC cannot evaluate whether the GraphQL choice was made for reasons that still apply.

The fix: For every option you rejected, write at least one sentence about why. "We rejected REST because three consumer teams needed different field subsets and maintaining three versioned endpoints was going to be a coordination burden we could not absorb at our team size." That one sentence is the archaeology a future engineer needs.

**Pitfall 3: Writing ADR cons as soft hedges rather than real costs.**

The failure mode: "Con: GraphQL adds some complexity." This is not useful. It sounds like a disclaimer appended to make the ADR look balanced.

The fix: Name the concrete cost. "Con: GraphQL requires a schema registry, a gateway service, and team familiarity with resolver patterns; we estimate 3–4 sprints of setup before the efficiency gains appear." Now a future reader can evaluate whether that cost was worth paying.

**Pitfall 4: Setting no revisit trigger.**

The failure mode: An ADR written in year one is still treated as authoritative in year three even though the team has tripled in size, the traffic has changed by an order of magnitude, and the original constraints no longer exist. Stale ADRs become cargo cult architecture — the team keeps doing something because the doc says to, but no one can defend why.

The fix: Every ADR must have a revisit trigger. The trigger should be specific and measurable: a team size threshold, a traffic number, a feature flag being enabled, a dependency being deprecated. Vague triggers ("revisit if the architecture does not scale") are worthless because "does not scale" is never officially declared.

**Pitfall 5: Confusing blast radius with complexity.**

The failure mode: A developer says "this decision has a high blast radius" when what they mean is "this is technically complicated." Blast radius is about scope of repair after a wrong choice, not about how hard the implementation is. A technically simple decision (e.g., the format of your URL slugs: `/products/[slug]` vs. `/p/[id]`) can have enormous blast radius because it is encoded in billions of indexed URLs, every marketing email ever sent, and every external site that has linked to you.

The fix: Estimate blast radius by asking "if we changed this, what would we have to touch?" not "how hard is this to implement?"

**Pitfall 6: Filing ADRs in a place no one will find them.**

The failure mode: ADRs live in a Confluence space that was last visited in 2022, or in a Notion database that only two people have access to, or in a folder that is not linked from the README.

The fix: ADRs belong in the repository, in a directory mentioned in the project README. They version alongside the code. A future engineer checking out the repo finds them in `docs/adr/` and can read the history of why things are the way they are.

---

## Terms Used

**Two-way door:** A decision that can be reversed with low cost and low risk; should be made quickly and revisited freely. Characterized by localized scope and mechanical reversibility.

**One-way door:** A decision whose reversal is expensive in time, risk, or coordination; earns deliberate evaluation and durable documentation before committing.

**Blast radius:** The scope of impact if a decision turns out to be wrong. Estimated across three axes: surface area (how many files/modules/services encode it), coupling (how many other decisions it constrains), and external commitment (whether public contracts exist).

**Surface area:** The count of code locations, files, or services that must change if a decision is reversed.

**Coupling:** The degree to which one decision forces or forecloses other decisions. High-coupling decisions constrain multiple other choices simultaneously.

**External commitment:** A public contract made by a decision — a published URL, an API contract, a cookie name — that requires coordination outside the codebase to change.

**ADR (Architecture Decision Record):** A short document capturing one significant architectural decision, including the context at decision time, the options considered, the choice made, the consequences, and a revisit trigger. Stored in version control alongside the code it governs.

**Revisit trigger:** A specific, measurable condition written into an ADR that, if it becomes true, signals that the decision should be re-evaluated. Prevents ADRs from becoming stale dogma.

**Status (of an ADR):** The lifecycle state of a decision record: Proposed (under discussion), Accepted (in force), Superseded (replaced by a newer ADR), or Deprecated (no longer relevant because the system it governed no longer exists).

**ISR (Incremental Static Regeneration):** A Next.js rendering mode where static pages are regenerated in the background at a configured interval, combining CDN-edge performance with bounded data staleness. Used in the worked example as the chosen rendering strategy.

---

## Going Deeper

**Practice:** Take the project you used in L03 (the evaluation scorecard exercise). Look at the option you chose. Write its ADR from memory — pretend you are the engineer who made the call. Then ask a colleague to read only the ADR and tell you what questions it leaves unanswered. Those gaps are the parts of your architectural thinking that have not yet become explicit.

**Reading:**
- Michael Nygard's original 2011 blog post on ADRs ("Documenting Architecture Decisions") remains the best introduction to the format. It is short and precise.
- The `adr-tools` CLI (GitHub: npryce/adr-tools) automates ADR numbering and status updates; worth knowing exists even if you do not use it.
- Amazon's "one-way door / two-way door" framing in Bezos's 2015 shareholder letter is worth reading in full — it is a concise argument for why decision speed and decision quality are not opposites.
- RFC 2119 ("Key words for use in RFCs") is the origin of "MUST", "SHOULD", "MAY" in technical writing and is useful when writing the "Decision" section of an ADR so that commitments are stated with the right level of obligation.

**Bridge to L05:** Now that you know how to classify decisions by reversibility and document them durably, the next question is how to choose the *position* on a decision deliberately rather than by default. L05 introduces the Ship-Faster-vs-Harden dial: the same option space exists on every decision, and staff engineers choose where to sit on it consciously, name the debt the fast end incurs, and ensure that debt gets tracked and paid.
