# Versioning & the Long Game
> A public API is a promise with a decade-long payment plan — versioning policy and deprecation lifecycle are how you keep the promise without going bankrupt.

**Tier:** 10/10 - Versioning & the Long Game | **Lesson handle:** `versioning-and-the-long-game`

## Intuition

Every other lesson in this guide taught you how to build a good door into your system: a clean contract, credentials, scopes, rate limits, webhooks, docs. This lesson is about what happens after strangers walk through that door and start living in the house.

Internal code has one property that makes change easy: you can find every caller. Grep the monorepo, see every call site, change the signature, fix the callers, ship. A public API destroys that property on purpose — the whole point of tier 1's "one-way door" was to let strangers integrate without asking permission. That means you can never again see every caller. Some integrator wired your API into a script four years ago, the person who wrote it left the company, and it still runs every night at 3am pulling data your business depends on them trusting.

Versioning and deprecation are the discipline of changing a system you can't fully see the users of, without breaking the ones you can't see. It's not a technical problem first — it's a governance problem. The technical mechanisms (a version header, a sunset date, a changelog entry) are cheap. The hard part is deciding, as an organization, what you owe the people who built on you, and holding that line for years after the engineer who made the promise has moved to a different team.

This is the architect-level rung of the ladder because the audience shifts. Tiers 3-9 taught individual mechanisms an integrator interacts with directly. This tier is aimed at the platform owner deciding policy: what counts as a breaking change, how long a deprecated version stays alive, who gets told and how, and how much of the org's future roadmap gets mortgaged to old commitments.

## What's actually happening

**A version is a compatibility promise, not a release label.** Internally, "version 2.3.1 of the billing service" might just mean "whatever's currently deployed." Externally, "API v2" means "this shape, these fields, these semantics, until we tell you otherwise, with enough notice to migrate." The number is a contract boundary, not a changelog entry.

**Breaking vs. non-breaking is a strict definitional line, not a judgment call.** You need a written rule your whole team applies the same way, or engineers will each draw the line differently and integrators will get bitten by "safe" changes that weren't. A reasonable baseline, adapted to your API's actual shape:

Non-breaking (ship anytime, same version):
- Adding a new optional field to a response
- Adding a new endpoint
- Adding a new optional request parameter with a sensible default
- Adding a new enum value *if and only if* you've told integrators up front that enums may grow (many teams don't, and get burned)
- Loosening a validation rule (accepting something that used to 400)

Breaking (requires a new version):
- Removing or renaming a field
- Changing a field's type or semantic meaning (a `status` field that used to be a string becoming an object)
- Changing a field from optional to required in a request
- Changing default behavior
- Tightening validation (something that used to succeed now fails)
- Changing error codes or status codes for existing conditions
- Changing pagination behavior, sort order, or anything an integrator could be silently depending on

That last bullet is where teams get burned. Sort order that was never contractually promised but has been stable for two years is, in practice, part of the contract — Hyrum's Law: with enough users, every observable behavior of your system will be depended on by somebody, regardless of what you promised.

> **Common misconception:** "We didn't promise that in the docs, so changing it isn't breaking." What you document is what you promise; what integrators observe is what they build against. If a field has been present and non-null for two years, some integrator has code that assumes it. Undocumented != safe to change.

**A versioning scheme is a mechanism, and there are really only three that matter.** Don't invent a fourth.

1. **URI versioning** (`/v1/orders`, `/v2/orders`). Highly visible, cache-friendly, trivial for integrators to see what they're pinned to. Downside: implies whole-resource-tree versions bump together, which encourages big-bang version jumps.
2. **Header versioning** (`Api-Version: 2026-07-14` or `Api-Version: 2`). Keeps URIs stable, allows finer-grained or date-based versioning. Downside: invisible in browser bars and easy to forget — integrators who don't set the header get *some* default, and that default becomes a silent trap.
3. **Media-type versioning** (`Accept: application/vnd.yourapi.v2+json`). Most "correct" from a REST-purist standpoint, least used in practice because it's unfamiliar to integrators and painful to test with a browser or curl one-liner.

Whichever you pick, the important design decision isn't the mechanism — it's the **granularity**. Do you version the whole API as one number (simple to reason about, forces you to bundle unrelated changes together and support N whole-API versions), or version individual resources/endpoints (flexible, but now you have a compatibility matrix instead of a single number, and integrators have to track which endpoint is on which version). Most platforms start with whole-API versioning because it's easier to communicate, and only split it once the pain of bundling becomes real.

**Date-based versioning deserves a specific mention** because it solves a real problem the integer scheme doesn't: it lets you ship a breaking change to *new* integrators immediately while existing integrators stay pinned to the version they first integrated against, without you ever having to formally "cut v3." Each account gets a default version pinned to their signup date; anyone can opt into a newer date via the header. This trades a single global deprecation clock for a rolling one — you still eventually retire old dates, just with more of them in flight at once.

**Deprecation is a lifecycle, not an announcement.** "We're deprecating v1" is not a plan — it's a wish. The plan has stages, each with an owner and an exit criterion:

```mermaid
stateDiagram-v2
    [*] --> Current: version ships
    Current --> Deprecated: successor version ships,\nsunset date announced
    Deprecated --> SunsetWarning: sunset date approaches\n(automated reminders to active callers)
    SunsetWarning --> Retired: sunset date reached
    Retired --> [*]: requests rejected /\nrouted to new version's shape

    Deprecated --> Current: extended if migration\nblocked on platform side
```
**A version is never just "on" or "off" — it moves through announced, warned, and enforced states, each needing its own comms and its own metrics.**

The stage that gets skipped most often is "SunsetWarning" — actively going and finding the accounts still calling the deprecated version and telling *them specifically*, not just posting a changelog entry nobody reads. Your access logs already have the answer to "who is still on v1" — use it. A changelog post is necessary but not sufficient; a targeted email to the 40 accounts still sending `Api-Version: 1` requests, sent to the account owner, is what actually moves migration.

**The backward-compatibility commitment is a business decision disguised as an engineering one.** How long do you support a deprecated version? There's no universally correct number — it's a tradeoff between integrator trust (long windows = you're safe to build on us) and engineering cost (every supported version is code paths, test suites, and on-call surface you maintain forever). What matters is that the commitment is *written down and honored*, not that it's any particular length. A short, reliably-honored window builds more trust than a long window you blow through under pressure. The worst position is publishing "12 months" and quietly extending v1 support because a large customer complained — now every integrator on every version has learned your dates are theater, and future deprecations get ignored until you actually break them.

**Never ship a breaking change silently, even to fix a bug.** If existing behavior was wrong but integrators are relying on it, fixing it *is* a breaking change from their point of view, and it goes through the same version-bump process as any other breaking change — no matter how much you want to just patch it in place because "it was always a bug."

## The workflow (copy this)

1. **Write the compatibility contract before you need it.** One page, public, linked from your docs: what counts as breaking, what doesn't, minimum notice period before a breaking change ships, minimum support window for a deprecated version, where deprecation notices get posted. Do this before your first breaking change, not during the scramble of your first breaking change.
2. **Pick a versioning scheme and a granularity, and default to whole-API + header or URI versioning unless you have a specific reason not to.** Simpler schemes are easier for both your team and integrators to reason about; only add granularity once bundling actually hurts.
3. **When a breaking change is needed, design the new version, then design the compatibility shim.** Can you translate old-version requests into new-version logic at the edge, so you maintain one implementation with a translation layer instead of two full parallel implementations? This is usually the highest-leverage engineering investment in this whole lesson — it turns "N supported versions" from "N codebases" into "N thin adapters."
4. **Ship the new version alongside the old one — never a hard cutover.** Both must be live and correct at the same time for the entire deprecation window.
5. **Announce the deprecation with a concrete sunset date, in the changelog, in the docs, and via direct outreach to active callers of the old version.** "Deprecated" with no date is not deprecated — it's a note nobody plans around.
6. **Instrument usage of the deprecated version so you can see the decline curve**, and so you know, near the sunset date, exactly which accounts still haven't migrated.
7. **Warn again, individually, as the sunset date nears** — not just once at announcement time. A second and third touch, closer to the deadline, is what converts stragglers.
8. **On sunset day, retire the old version** (reject its requests with a clear error pointing at the new version and the migration guide, don't just 404 it into confusion) and remove the shim/old code path once you've confirmed zero traffic for a safety window.
9. **Retrospect on the deprecation** — how long did the long tail actually take, did the sunset date need to move, what would make the next one smoother — and feed that back into the written contract in step 1.

## Produce the artifact

Write your API's versioning and deprecation policy as a real document you'd publish. Fill in every bracket with an actual decision, not a placeholder — if you don't know yet, that's the thing to resolve first.

```markdown
# [Your API] Versioning & Deprecation Policy

## Versioning scheme
We version the [whole API / individual resources] using [URI path segment /
request header / media type]: [example request showing the mechanism].

Current version: [v2]
Supported versions: [v1 (deprecated, sunsets 2027-01-15), v2 (current)]

## What counts as a breaking change
Breaking (new version required):
- [Removing or renaming a field]
- [Changing a field's type or meaning]
- [...]

Non-breaking (ships anytime within a version):
- [Adding an optional field]
- [Adding a new endpoint]
- [...]

## Minimum notice
We give at least [X months] notice before a breaking change ships, and at
least [Y months] before a deprecated version's sunset date, measured from
the day we email active callers of the affected version.

## Deprecation lifecycle
1. Current — actively developed, recommended for new integrations.
2. Deprecated — still fully functional, sunset date published, no new
   features land here, active callers notified.
3. Sunset warning — [Z weeks] before sunset, direct outreach to every
   account with traffic on this version in the last 30 days.
4. Retired — requests rejected with [error code] and a link to the
   migration guide.

## How we notify integrators
- Changelog entry at [URL] on every version change, deprecation, and sunset.
- Direct email to the account owner of any account with traffic on a
  deprecated version, at announcement, at [Z] weeks before sunset, and at
  [1 week] before sunset.
- [Deprecation header returned on every response from a deprecated version,
  e.g. `Sunset: Wed, 15 Jan 2027 00:00:00 GMT`.]

## Migration support
[Migration guide per breaking change, mapping old shape to new shape.
Sandbox access to the new version before it's current. Support channel
for migration questions.]
```

## Pitfalls

- **Treating "deprecated" as an announcement instead of a tracked, enforced lifecycle.** If nobody is instrumenting who's still calling the old version, "deprecated" quietly becomes "deprecated forever," and you're now supporting three versions indefinitely.
- **No written definition of breaking change**, so each engineer decides case-by-case whether their change needs a version bump, and integrators get broken by things your own team called "not breaking."
- **Bundling unrelated changes into one version bump** because the versioning granularity is too coarse, forcing integrators who only cared about one small change to re-test their entire integration.
- **Skipping the compatibility shim and maintaining full parallel implementations** of every supported version, which makes each version linearly more expensive to keep alive and creates pressure to sunset early out of engineering fatigue rather than integrator readiness — which then damages trust in your stated support windows.
- **Announcing a sunset date and then moving it under pressure from one big customer**, without moving it for everyone. This is individually reasonable and collectively corrosive: every other integrator now knows dates are negotiable if you complain loudly enough, and stops taking your migration deadlines seriously.
- **No direct outreach, only a changelog post.** Nobody reads changelogs proactively; they read them when something breaks. Your access logs know exactly which accounts are still on the old version — use that list.
- **Silently "fixing" a bug that integrators depend on**, reasoning that since it was never correct, fixing it isn't breaking. From the integrator's side, behavior is behavior, documented or not.
- **Underestimating the support burden of each additional live version.** Every supported version is a codebase (or at minimum a shim) that needs security patches, that shows up in every incident's scope, and that new engineers need to learn before they can safely touch the platform. This is the direct, ongoing cost of the "one-way door" from tier 1 — the door doesn't just stay open, someone has to keep paying rent on every room behind it.
- **No sandbox on the new version before it becomes current** (tier 9), so integrators can't start migrating until the version is already live in production, compressing their real migration window even though your calendar window looks generous.

## Terms used

- **Breaking change** — any change that could cause a correctly-written existing integration to behave incorrectly or fail. Defined by policy, not by intent.
- **Version** — a named, frozen compatibility contract for the API surface (or a slice of it), not a build or release label.
- **Deprecation** — the state between "still fully supported" and "retired," during which a version keeps working but carries a published end date.
- **Sunset date** — the date a deprecated version stops being served.
- **Compatibility shim** — a translation layer that lets old-version requests be served by new-version logic, avoiding a full parallel implementation.
- **Hyrum's Law** — with enough users of an API, every observable behavior of the system (documented or not) will end up depended on by someone.
- **Support window** — the minimum published duration a version is guaranteed to remain live after being deprecated.
- **Long tail** — the small, slow-to-move set of integrations still on a deprecated version as the sunset date approaches, usually the ones that determine how painful the retirement actually is.

## Going deeper

- Search "Stripe API versioning" and "Stripe API changelog" to see a date-based versioning scheme running in production for years, including how they handle per-account version pinning.
- Search "Hyrum's Law" for the original formulation — it reframes almost every pitfall in this lesson as a single underlying force.
- Read your own API's access logs, filtered by version header/path, for the oldest version you currently support. If you can't easily answer "which accounts are still on this version," that's the first gap to close — before writing any policy document, build the query that answers it.
- Compare your drafted breaking-vs-non-breaking list against a real production incident (yours or a postmortem you can find) where a "non-breaking" change broke someone — it usually reveals a category the list didn't cover.

## Check yourself

1. Why is Hyrum's Law a stronger argument for what you must treat as a compatibility promise than your own API documentation is?
2. A teammate wants to skip the "sunset warning" outreach step because "we already posted it in the changelog three months ago." What's wrong with relying on that alone?
3. What's the actual engineering payoff of building a compatibility shim between two versions instead of maintaining two full parallel implementations?
4. Your team ships a bug fix that changes a response field from always-present to sometimes-null. Under the definitions in this lesson, is that breaking? Why does it matter that the change fixed a real bug?
5. Why does moving a published sunset date for one large complaining customer damage trust with integrators who never asked for an extension?

<details><summary>Answers</summary>

1. Documentation states intent; Hyrum's Law says usage creates obligation regardless of intent. With enough integrators, any stable observable behavior — documented or not — becomes something someone's code depends on, so the real contract is "everything integrators can currently observe," not "everything we wrote down."
2. A changelog is read reactively, when something already broke — not proactively, months before a deadline. Without direct outreach to accounts still showing traffic on the deprecated version, you have no signal on who's actually at risk and no lever to move stragglers before the sunset date arrives.
3. It converts "N versions supported" from "N codebases to maintain, patch, and reason about in every incident" into "one current implementation plus N thin translation layers," which is dramatically cheaper to keep correct and secure over the multi-year lifespan a public API commitment implies.
4. Yes — it's breaking. Whether the old behavior was a bug is irrelevant to whether integrators built against it; if code depended on the field always being present, this change can crash or corrupt their integration. It ships as a new version with notice, not a silent patch, regardless of the underlying motivation being a legitimate fix.
5. Every other integrator learns, by observation, that published dates are negotiable under enough pressure. That destroys the value of the entire policy — integrators stop planning migrations around your stated deadlines and instead wait until something actually breaks, which is precisely the behavior a written, honored policy exists to prevent.

</details>

## TL;DR

- A version is a compatibility promise you're committing to hold for years, not a release label.
- Write down, in advance, exactly what counts as a breaking change — undocumented-but-stable behavior counts too (Hyrum's Law).
- Pick one versioning mechanism (URI, header, or media-type) and one granularity (whole-API is the sane default); don't invent more schemes than you need.
- Deprecation is a multi-stage lifecycle — current, deprecated, sunset-warning, retired — not a single announcement.
- Instrument who's still calling old versions; a changelog post alone doesn't move the long tail, direct outreach does.
- Build compatibility shims instead of maintaining full parallel implementations per version wherever you can.
- Never move a published sunset date for one customer without moving it for everyone — inconsistency destroys trust in every future date you publish.
- Never ship a breaking change silently, even as a "bug fix" — if integrators depend on the behavior, changing it is breaking.
- Every supported version is ongoing engineering cost: security patches, incident scope, and onboarding burden for new engineers, for as long as it stays alive.
- The written, honored policy is the actual product here — the version number and sunset header are just its enforcement mechanism.
