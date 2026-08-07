# Golden-path docs
> The road signs that make the paved road findable, trustworthy, and copy-paste-correct.

**Tier:** 7/10 - Golden-path docs | **Lesson handle:** `golden-path-docs`

## Intuition

You built the self-service provisioning button (Tier 3). You built the service template that scaffolds a production-ready service in minutes (Tier 4). You wired up local/prod parity (Tier 5) and a CI/CD pipeline engineers trust (Tier 6). All of that infrastructure is a paved road — smooth, fast, guardrailed.

Now put yourself in the seat of an engineer who has never touched any of it. It's their first week. They need to stand up a new service. Does the road have signs? Or do they have to already know the road exists, already know its name, already know which of the eleven Slack channels to ask in?

A paved road nobody can find is not a paved road. It's a rumor. The docs are not an afterthought bolted onto the platform — they are the interface through which the platform is discovered, understood, and used correctly the first time, without a Slack message. If the road has no signs, engineers either wander into the wilderness (build their own thing, badly, again) or they flag down a person and ask for directions (a ticket, a DM, a tap on the shoulder) — which is exactly the toil Tier 3 was supposed to eliminate. Bad docs quietly reopen every ticket queue you closed.

> **Common misconception:** "We built the golden path, the docs will follow." In practice, docs written after the fact, by whoever has five minutes, describe the platform as its builders understand it — not as a newcomer experiences it. Docs-as-product means writing and testing the docs as part of shipping the paved road, not as a wrap-up chore.

## What's actually happening

Golden-path docs are a product with a job: get someone with zero context to a running, correct, production-shaped service through copy-paste steps that actually work. That's a narrower and harder job than "documentation" in general, and it implies specific properties:

**Task-oriented, not reference-oriented.** A reference doc answers "what does this flag do?" A golden-path doc answers "how do I ship a new Go service that talks to Postgres, with CI, monitoring, and an on-call rotation already wired up?" The reader arrives with a goal, not a question about an API surface. Structure the doc around the goal — "Get a new service to prod" — and let it link out to reference material, rather than trying to be the reference material itself.

**Copy-paste-correct.** Every command block in a golden-path doc is a promise. If a reader pastes it and it fails — a stale flag, a renamed env var, a directory that no longer exists — the doc has taught them, once and permanently, "don't trust the docs, verify everything first." That lesson generalizes to the whole platform, not just that one page. This is why docs-as-product treats staleness as a production incident, not a cosmetic issue: a broken command block is a bug in the platform's UI, same severity class as a broken CLI flag.

**Discoverable from where the engineer already is.** Nobody starts their day by opening a documentation wiki out of curiosity. They start from a Slack question, a `git clone`, a new-hire onboarding checklist, or a service template's generated README. Golden-path docs work by being reachable from those entry points — linked in the scaffolding output, surfaced by the portal (Tier 8) search, referenced in the CI failure message itself — not by living correctly-written but undiscoverable in a wiki nobody opens.

**Owned, not orphaned.** Someone's name is on the doc, and that someone gets pinged when it drifts. Docs without an owner rot the same way code without an owner rots: silently, until someone hits the rot and loses an afternoon. The rot is worse for docs, though, because unlike code there's no compiler or CI to catch a doc that no longer matches reality — the only signal is a confused human, and by the time you hear from them, they've already lost trust.

The single-source-of-truth trap is the other direction docs fail: multiple docs about the same thing (a wiki page, a README, a Slack pinned message, a Confluence doc from two reorgs ago) drift out of sync with each other, and now the reader has to reconcile *contradicting* correct-sounding instructions with no way to know which one is current. One canonical doc per journey, linked from everywhere else, beats five docs that each say something slightly different.

```mermaid
flowchart TD
    A[Engineer needs to: ship new service] --> B{Docs findable from here?}
    B -->|No| C[Wilderness: ask around, guess, DM someone]
    C --> D[Ticket reopens / tribal knowledge only]
    B -->|Yes| E{Copy-paste steps work as written?}
    E -->|No, stale| F[Trust broken: 'never trust the docs again']
    F --> C
    E -->|Yes| G[Service shipped correctly, first try, no human needed]
```

**One broken link in the chain — unfindable OR untrustworthy — sends the engineer back to asking a human, which is the exact cost the paved road exists to remove.**

## The workflow (copy this)

A repeatable process for producing and maintaining golden-path docs, not a one-time writing exercise.

1. **Pick the journey, not the feature.** Don't write "docs for the Terraform module." Write "docs for: I need a new Postgres database for my service." Name the journey from the engineer's goal.
2. **Walk the journey yourself, on a clean environment, and write down every step as you do it.** Don't write from memory or from what "should" work. If you can't get a fresh laptop or a clean container to test with, at minimum walk through it with someone who has never done it before, watching over their shoulder.
3. **Write the doc as the literal transcript of that walk** — the exact commands, the exact flags, the exact expected output — with the "why" as brief side-notes, not as the main text. Task first, explanation second.
4. **Put a working example at the top**, before the conceptual explanation. Most readers want the copy-paste block; the ones who want to understand why will scroll down for it.
5. **Link the doc from every entry point where someone would plausibly land**: the scaffolded service's generated README, the portal's service catalog, the CI failure message if relevant, the onboarding checklist.
6. **Assign an owner and a staleness check.** Tie the doc to the thing it describes (the template version, the CLI version) so a version bump is a trigger to re-verify the doc, not a silent fork.
7. **Test the doc in CI where you can.** If the doc's code blocks are runnable, run them as part of the platform's own test suite so a broken command fails a build instead of failing a human.
8. **Retire the doc when the journey no longer exists**, rather than leaving a working-when-written page live as a trap for the next reader.

```mermaid
sequenceDiagram
    participant P as Platform engineer
    participant D as Doc
    participant N as New reader (fresh env)
    P->>P: Walk the journey on a clean environment
    P->>D: Write transcript-based doc (example first, then why)
    P->>D: Link from README, portal, onboarding
    N->>D: Follow doc, copy-paste commands
    D->>N: Commands work as written
    N->>P: (no ticket, no DM needed)
    Note over P,D: CI runs doc's code blocks on template/CLI version bump
```

**The doc is verified the same way the platform is verified — by someone unfamiliar with it running it end to end, ideally automatically.**

## Produce the artifact

Write a golden-path doc for one real journey on your platform (or a platform you're designing). Use this skeleton — it's deliberately task-first:

```markdown
# Ship a new service to production

**Time to complete:** ~10 minutes
**You'll end up with:** a running service in staging, with CI, logs, and
on-call already wired up.

## Quick start (copy-paste)

    npx create-service my-widget-api --template=go-http
    cd my-widget-api
    git push origin main
    # Watch it deploy: <link to CI run>
    # It's live at: https://my-widget-api.staging.internal

## What just happened

- `create-service` scaffolded a repo from the `go-http` template (see:
  Service templates & scaffolding)
- Pushing to `main` triggered the standard pipeline (see: CI/CD as a product)
- The service registered itself in the catalog automatically (see: The
  internal developer portal)

## If something went wrong

- **Push rejected:** you need repo-create permission — see <link>
- **Deploy failed at "build" step:** check <link to CI/CD doc>
- **Service not in catalog after 5 min:** file <link>, tag #platform-team

## Owner
@your-name — last verified: <date>, against template v3.2
```

Notice what's absent: no architecture essay, no history of why the template exists, no exhaustive flag reference. Those belong elsewhere, linked, not inline. The artifact's job is to get someone from zero to a running service without needing you.

## Pitfalls

- **Writing the doc from memory instead of walking it.** The gap between "how I remember it working" and "how it actually works today" is exactly where copy-paste failures live.
- **Burying the working example under paragraphs of context.** Most readers want the commands first; put the "why" below the fold or in a linked doc.
- **No owner, no staleness signal.** A doc with nobody's name on it is a doc nobody will notice has drifted until a reader does — and by then, trust is already spent.
- **Multiple sources of truth for the same journey.** A wiki page, a README, and a pinned Slack message that each describe "how to ship a service" slightly differently is worse than one doc, because now the reader has to arbitrate.
- **Documenting the feature instead of the journey.** A page titled "Terraform module reference" doesn't help someone who just wants a database; a page titled "Get a database for your service" does, and it can link to the reference for people who need more.
- **Treating docs as done at publish time.** Docs decay the moment the thing they describe changes. Without a mechanism tying doc review to version bumps, decay is silent and cumulative.
- **Optimizing for completeness over the specific journey.** A doc that tries to cover every edge case and every flag becomes a wall of text the target reader bounces off; link the edge cases out, keep the main path narrow.
- **Skipping the "why" entirely.** Some readers do need to understand what's happening to adapt the journey to their edge case — don't strip explanation down to zero, just don't lead with it.

## Terms used

- **Golden path / paved road** — the supported, guardrailed way of doing something on the platform (see Tier 2).
- **Docs-as-product** — treating documentation with the same ownership, testing, and iteration discipline as the software it describes, rather than as an unmaintained artifact.
- **Copy-paste-correct** — the property that a reader can paste a doc's commands verbatim and get the documented result, with no hidden manual steps.
- **Journey (in docs)** — a task framed from the reader's goal ("ship a service") rather than from the system's structure ("the Terraform module").
- **Staleness / doc rot** — the state where a doc no longer matches the system it describes, usually invisible until a reader hits the mismatch.
- **Single source of truth** — one canonical, owned doc per journey, linked from other surfaces rather than duplicated across them.
- **Internal developer portal** — the front-door UI referenced in Tier 8 where golden-path docs are commonly surfaced alongside the service catalog and templates.

## Going deeper

- Read the doc yourself as if you'd never seen the system, right after writing it — the gap between what you meant and what you wrote is usually visible within a day, before you've re-memorized your own assumptions.
- Look at how your team currently answers repeat questions in Slack; each recurring question is a candidate golden-path doc you don't have yet, and the phrasing of the question is a hint at the journey title.
- If your platform has a template or CLI with versioning, investigate whether doc verification can be wired into your CI/CD pipeline (Tier 6) so a version bump forces a doc re-check rather than a silent drift.
- Read up on the "docs as code" practice (docs living in version control, reviewed via pull request like code) as one mechanism for keeping docs and the systems they describe in the same change-review loop.

## Check yourself

<details>
<summary>1. Why is "the docs will follow after we ship the platform" a risky sequencing choice?</summary>

Docs written after the fact tend to describe the system as its builders understand it, not as a newcomer experiences it, and there's no forcing function to test them against a fresh perspective — so they're more likely to be subtly wrong or to skip steps that feel "obvious" to the author.
</details>

<details>
<summary>2. What's the difference between task-oriented and reference-oriented documentation, and why does golden-path docs need the former?</summary>

Reference docs answer "what does this do?"; task-oriented docs answer "how do I accomplish my goal?" A golden-path doc's reader arrives with a goal (ship a service, get a database), not a question about an API surface, so structuring around the journey gets them to success faster than a complete reference would.
</details>

<details>
<summary>3. A reader pastes a command from your doc and it fails because the flag was renamed two months ago. What's the actual cost of this, beyond that one failed command?</summary>

The reader learns not to trust the docs at all, which means next time they'll verify everything manually or just ask a human — reopening the exact ticket-queue toil the self-service platform was built to eliminate. One broken command block can undo the value of dozens of correct ones.
</details>

<details>
<summary>4. Why is having a wiki page, a README, and a pinned Slack message all describing "how to ship a service" worse than having just one of them, even if all three are individually well-written?</summary>

When they drift out of sync with each other (as they will, since only one gets updated when the process changes), the reader has no way to know which is current — they have to reconcile contradicting correct-sounding instructions, which is worse than a single doc that's merely a little stale, because at least a single doc's staleness is discoverable and fixable in one place.
</details>

<details>
<summary>5. What does it mean to "test" a golden-path doc, and why is walking it on a clean environment better than reviewing it at your desk?</summary>

Testing means having someone (or a fresh environment) actually execute the documented steps and confirm the outcome matches what's promised. Reviewing at your desk relies on your own memory and assumptions about the system, which are exactly the assumptions likely to be stale or to skip a step that's "obvious" to you but not to a newcomer — a clean environment surfaces the gaps a desk review can't.
</details>

## TL;DR

- Golden-path docs are the interface through which the platform is discovered and used correctly — no signs, no paved road, no matter how good the infrastructure underneath is.
- Structure docs around the reader's journey/goal, not the system's internal feature list.
- Put the working, copy-paste example first; explanation and edge cases come after or link out.
- A broken command block is a platform bug, not a cosmetic doc issue — it teaches readers to distrust the whole platform.
- Write docs by walking the journey on a clean environment, not from memory.
- Link docs from every real entry point (scaffolded README, portal, CI failure messages, onboarding) — don't rely on a wiki nobody opens.
- One owned, canonical doc per journey beats several drifting, contradicting ones.
- Assign an owner and tie doc review to version bumps so staleness has a trigger, not silence.
- Where possible, run the doc's own code blocks in CI so drift fails a build instead of a human's afternoon.
- Retire journeys that no longer exist rather than leaving stale pages as traps.
