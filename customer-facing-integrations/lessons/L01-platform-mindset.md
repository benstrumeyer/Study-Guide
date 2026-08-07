# Platform Mindset
> A public API turns strangers' code into your customer base — and every endpoint you ship is a promise you can't quietly take back.

**Tier:** 1/10 - Platform Mindset | **Lesson handle:** `platform-mindset`

## Intuition

When you build a feature for your own product, you know every caller. If you rename a field, you grep the codebase, fix the call sites, ship. If something breaks, you get a Slack message from a teammate before lunch.

A public API breaks that loop. The moment you publish `api.yourproduct.com`, the callers are no longer people you employ or can see. They're a payroll system a customer's contractor wired up eighteen months ago and then left the company. They're a Zapier integration a solo founder built on a weekend and now depends on for their whole business. They're a script some enterprise IT team scheduled in cron and forgot exists. None of them are in your Slack. None of them filed a support ticket saying "hey, I'm calling `/v1/invoices` every night at 2am." You find out they exist only when you change something and their system quietly starts failing — often days or weeks later, when someone finally notices the reports stopped generating.

This is the core shift of this whole guide: everything internal is reversible with effort. Everything public is a contract. The rest of this ladder — keys, OAuth, scopes, rate limits, webhooks, versioning — are all just techniques for managing the fact that you've made a promise to people you'll never meet and can't call back.

## What's actually happening

Two properties make a public API categorically different from an internal one, and both compound with time.

**Invisible customers.** Your internal consumers are a known, enumerable set — other services, other teams, code you can `grep` for. Your API's consumers are an open set. You don't know how many there are, what they built, how deeply integrated they are, or whether the person who wrote the integration still works there. A field you consider "obviously deprecated and unused" might be load-bearing for a single customer's finance pipeline, and you will not know that until it breaks and they escalate — possibly publicly, on Twitter/X or Hacker News, where a broken integration reads as "this company doesn't respect its API."

**One-way doors.** Internally, a bad decision costs you a refactor. Publicly, a bad decision costs you forever, or costs you a deprecation project measured in quarters. Every field you add, every endpoint you expose, every behavior you don't explicitly reserve the right to change becomes something someone, somewhere, will depend on — including behaviors you never intended to guarantee. This is sometimes called Hyrum's Law: with enough consumers of an API, it does not matter what you promised in the contract; all observable behavior of your system will eventually be depended on by somebody. Return an array in a particular order "by coincidence of implementation," and within a year some integrator's code silently assumes that order is guaranteed. You didn't promise it. They depend on it anyway. You break it, they break, and from their side it looks exactly like you broke a promise — because functionally, you did.

The two properties feed each other. Because you can't see your customers, you can't warn them individually before a change. Because every change is a one-way door, you can't safely guess who's affected and skip warning them. The only way out is to treat the API surface itself — not just your internal implementation — as the product, and to design and change it with the discipline you'd apply to a legal document, not a code file.

```mermaid
flowchart TD
    A[You ship an endpoint] --> B{Who calls it?}
    B --> C[Known: internal services]
    B --> D[Unknown: third-party integrators]
    C --> E["You can grep, message, coordinate.\nChange freely with a heads-up."]
    D --> F["You cannot see them, message them,\nor know their assumptions."]
    F --> G[Any change is a guess about who breaks]
    G --> H["Treat the endpoint as published\nthe moment strangers can reach it"]
```
**Takeaway: internal callers are a known set you can coordinate with; public callers are an unknown set you can only design carefully for in advance.**

This reframes the job. Designing a public API isn't "expose the internal model over HTTP." It's product design for a customer segment that can't give you real-time feedback, can't be interviewed before you ship, and communicates almost exclusively through silence (it works) or breakage (it doesn't). Your job is to make correct usage easy and incorrect assumptions hard to accidentally form — because you won't be there to correct them.

> **Common misconception:** "It's just an internal API that we also expose externally, so I can treat it the same way." Once external code depends on it, the cost of change goes from "recompile and redeploy" to "coordinate a deprecation across an unknown, unreachable population, over a timeline measured in months." Same-looking endpoint, completely different cost structure the instant a stranger's code calls it. The internal/external line isn't about who *can* call it — it's about who you can *reach* when you need to change it.

## The workflow (copy this)

A practical checklist for approaching any new public-facing surface with a platform mindset, before you write the first route handler:

1. **Ask "who can't I see?"** — Before designing an endpoint, assume it will be called by someone you will never talk to, running code you will never read, for a use case you didn't anticipate. Design defensively for that unknown caller, not just for your own frontend's current needs.
2. **Write the contract before the implementation.** Decide what you're promising (response shape, status codes, field meanings, error semantics) separately from how you built it. If you can't write it down in plain language, you're not ready to publish it. (Rung 2, The Public Contract, covers this in depth.)
3. **Never expose anything "temporarily."** There is no such thing as a temporary public field. If it's reachable, someone will build on it, and "temporary" becomes "load-bearing" the moment the first integrator ships. If it's not ready to be a permanent promise, don't expose it — put it behind an internal-only flag or a clearly marked unstable/beta namespace with its own explicit disclaimer.
4. **Default to hiding, not showing.** Every field, endpoint, and behavior you expose is something you now maintain forever or must formally deprecate. Start minimal. It is trivial to add a field later; it is a multi-quarter project to safely remove one.
5. **Assume silence means it's still in use.** No support tickets, no complaints, no visible traffic drop-off you trust — none of that means an endpoint is safe to change. Low or zero traffic in the metrics you can see does not mean zero real users; it can mean your metrics are wrong, or the one integrator who uses it calls it rarely but critically (e.g., a monthly billing reconciliation job).
6. **Put a version and a policy on it from day one.** Decide, before your first external caller, how you will communicate breaking changes and how long you will support old versions. Retrofitting a versioning policy after you have live integrators is far more painful than starting with one. (Rung 10 covers the full lifecycle; the point here is that the decision to *have* a policy happens now, at rung 1.)
7. **Write down what "supported" means.** Distinguish, explicitly, stable/documented/supported behavior from incidental implementation detail. Anything not explicitly documented as guaranteed should be treated internally as "may change" — and ideally your docs say so outright, so integrators know not to depend on it.

## Produce the artifact

Before writing any code for a public API, produce a one-page **Platform Commitment Memo**. This isn't the technical contract (that's rung 2) — it's the higher-level decision record that a product or engineering lead should sign off on before the first external developer gets a key. It should answer, in plain prose:

- **Why are we becoming a platform?** (e.g., "let customers automate their own workflows," "let partners embed our data," "reduce support load from manual CSV exports"). If you can't state the reason, you can't later decide what's in scope to expose and what isn't.
- **Who is the audience?** Internal customers building automations for themselves? Third-party ISVs building products on top of you? Enterprise IT teams? This shapes almost every later decision (auth model, docs depth, support tier).
- **What are we willing to support for how long?** A rough, honest answer — even "we commit to a minimum of 12 months' notice before removing any documented field" is enough to start. This becomes the seed of the versioning policy in rung 10.
- **What is explicitly out of scope for v1?** Name the things you will deliberately not expose yet (e.g., write access, bulk export, webhooks) so the surface area stays small and intentional rather than "everything the internal API happens to have."
- **Who owns the pager for this?** A public API that breaks at 2am for a customer in another timezone needs an owner. Naming them now, before launch, avoids the scramble later.

Keep this memo to about half a page. Its value isn't length — it's forcing the "this is a product with its own customers" conversation to happen deliberately, before the URL is live, rather than being discovered by the team six months in when the first breaking-change incident happens.

## Pitfalls

- **Treating "nobody's supposed to use this" as protection.** If a URL is reachable and returns useful data, someone will eventually find and depend on it — through your own docs, through a support engineer sharing it informally, or through simple discovery (browser dev tools, API explorers, curious integrators poking at your domain). "Unsupported" is not the same as "unused."
- **Shipping fast internally, then flipping a flag to make it public.** An endpoint built for your own frontend's convenience often bakes in assumptions (auth context, error handling, field meanings) that are fine for code you control and dangerous for code you don't. Making something public isn't a permissions toggle — it's a design review.
- **Assuming low usage means low risk.** The integrator with the fewest calls per day can be the one with the highest blast radius — a nightly reconciliation job, a compliance export, a billing sync. Call volume is not a proxy for importance.
- **Confusing "we can technically still see the field" with "we're still allowed to change it."** Once it's public, the question is never "do we still need this internally," it's "has any external caller come to depend on it" — and you usually can't fully answer that.
- **Waiting for complaints as your deprecation signal.** By the time integrators complain, they're often already broken in production. A platform mindset means proactively communicating changes (changelogs, deprecation headers, advance notice) rather than treating silence as consent and complaints as your only feedback channel.
- **Believing a beta or "v0" label lowers the stakes.** In practice, labeling something "beta" changes almost nothing about integrator behavior — people build on beta APIs constantly, especially if there's no stable alternative yet. The label reduces your legal/political cover, not the actual number of people who will be upset when it changes.

## Terms used

- **Public API** — An API surface reachable by parties outside your own engineering organization, including customers, partners, and third-party developers, as opposed to a service-to-service API used only internally.
- **Invisible customer** — A consumer of your API you cannot enumerate, contact, or observe directly; you only learn about their existence and needs indirectly, through traffic patterns or breakage.
- **One-way door** — A decision that is expensive or practically impossible to reverse once made; contrasted with a "two-way door," a decision you can cheaply undo. Publishing an API surface is treated as a one-way door because removing or changing it after external adoption carries real cost and risk.
- **Hyrum's Law** — The observation that with a sufficient number of consumers of an API, all observable behavior of the system — whether documented as a guarantee or not — will eventually be depended upon by someone, making even "undocumented implementation detail" effectively part of the contract in practice.
- **Deprecation** — The formal process of announcing that a public API element will be removed or changed, giving integrators advance notice and a migration path, rather than removing it without warning. (Covered in depth in rung 10.)
- **Platform** — A product designed to be built upon by others, where the primary value delivered to at least some customers is the ability to integrate, automate, or extend, rather than direct end-user use of your own interface.

## Going deeper

- Look up "Hyrum's Law" (the general form of the observation described above) for further reading on why undocumented behavior becomes a de facto contract at scale — useful vocabulary for internal conversations about why a "small" change is riskier than it looks.
- Read the public API documentation and changelog of any large developer platform you already use (payment processors, cloud providers, and CRM vendors are common examples) and specifically look for their deprecation policy or "API versioning" page. Compare the tone and specificity of their commitments to your own team's current (possibly nonexistent) policy — this is a fast way to calibrate what "taking this seriously" looks like at a mature company.
- Rung 2 (The Public Contract) picks up directly from here: once you've accepted that publishing is a one-way door, the natural next question is exactly what surface — resources, identifiers, pagination — you commit to and what you keep hidden.
- Rung 10 (Versioning & the Long Game) is the other bookend: it turns the informal commitments in this lesson's memo into a formal, governed policy with a real deprecation lifecycle.

## Check yourself

1. Why is "nobody complained, so it's probably not being used" an unreliable signal for whether it's safe to change or remove a public API field?
2. What does it mean to say publishing an API is a "one-way door," and how is that different from shipping an internal-only feature that turns out to be wrong?
3. Explain Hyrum's Law in your own words, using an example that isn't in this lesson.
4. Your team wants to expose a `debug_info` field on API responses "just for a couple weeks while we investigate an issue." Using the ideas in this lesson, what's wrong with that plan, and what would you do instead?
5. What's the difference between "documented as stable" and "technically observable" in a public API response, and why does that distinction matter?

<details><summary>Answers</summary>

1. Low or zero visible traffic isn't proof of low usage — your metrics might not capture the caller, or the caller might use the field rarely but critically (e.g., a monthly billing job). Silence in your dashboards is not the same as silence from every real integrator; you cannot see the ones who haven't complained yet because they haven't been affected yet, not because they don't exist.
2. A one-way door means the decision is expensive or practically impossible to reverse — once external, unreachable parties build on a public surface, removing or changing it risks breaking their systems and requires a formal, often months-long deprecation process. An internal-only feature that's wrong can usually just be fixed or rolled back quickly because you control (or can reach) every caller.
3. Hyrum's Law: with enough users of an API, every observable behavior — even ones you never explicitly promised — will end up being depended on by someone. Example (any reasonable one counts): if an API happens to always return results in insertion order without documenting that guarantee, eventually some integrator's code will assume that order and break silently when you optimize the query and the order changes.
4. The problem is that "temporary" and "public" don't mix — once `debug_info` is reachable, someone can start depending on it within days, and removing it later requires the same deprecation discipline as any other public field, regardless of your original intent. Instead: keep the debug information out of the public response entirely — log it server-side, put it behind an internal-only auth scope, or gate it behind a clearly-labeled unstable namespace with an explicit "not supported, may disappear without notice" disclaimer if it truly must be externally visible.
5. "Documented as stable" is what you've explicitly promised to maintain and give notice before changing. "Technically observable" is everything a caller can actually see or infer from a response, whether or not you intended to promise it. The distinction matters because, per Hyrum's Law, integrators will eventually depend on observable-but-undocumented behavior too — so the practical scope of your contract is often larger than the scope you think you've committed to.

</details>

## TL;DR

- A public API has customers you can't enumerate, can't contact, and can't observe directly — design for the caller you'll never meet.
- Publishing an API surface is a one-way door: cheap to add, expensive or impossible to cleanly remove once strangers depend on it.
- Hyrum's Law: given enough consumers, all observable behavior — documented or not — becomes something someone depends on.
- Low visible usage is not evidence of low risk; the quietest integrator can have the highest blast radius.
- There is no such thing as a "temporary" public field — anything reachable will get built on.
- Default to hiding, not exposing; it's trivial to add a field later, brutal to safely remove one.
- Decide your versioning and deprecation-notice policy before your first external caller, not after.
- Write a short Platform Commitment Memo (why, audience, support commitment, out-of-scope, owner) before writing the first public route.
- "Beta" and "unsupported" labels reduce your cover, not the number of people who will actually build on it.
- Treat silence from integrators as "still depending on it," not as consent to change.
