# Content Management Systems: Debugging at Staff Level

> A CMS bug is rarely a stack trace. It's an editor insisting they published, a page showing yesterday's copy, a field that renders as `null` on a page that has been live for a year, or a translation that quietly fell back to English. Debugging this layer means figuring out *which of several disagreeing systems is lying* — the content store, the cache, the search index, the editor's browser — and why they stopped agreeing.

Most debugging teaches you to find the broken line. In a CMS the line is usually correct — a template that renders a property exactly as told, a cache that expired exactly on schedule, a fallback rule that fired exactly as configured. The fault lives in the *gap* between systems that are each behaving individually and disagreeing collectively: the content store says one thing, the CDN says another, and the editor is staring at a third. This playbook is how you find which one is wrong, and how you stop guessing before you've even classified the symptom.

The instruments this playbook assumes — the content-diff/version-history view, the publish/event log, cache headers and purge tooling, and the delivery API's own response — are the ordinary tooling any CMS ships; this guide does not assume a specific vendor's console. If a symptom can't be reproduced because nobody can see version history or publish events, that gap in observability is itself the first finding.

---

## How this layer fails

CMS failures cluster into a small number of recognizable shapes, each tied to a rung of the [concepts ladder](./concepts.md):

- **Publish didn't reach delivery.** The editor clicked publish, the version promoted in the content store, and the public site still shows the old copy. This is the single most common CMS support ticket, and it can be caused by almost anything downstream of the [content lifecycle](./lessons/L04-the-content-lifecycle.md) — a stale cache layer, a failed sync to a search or Graph index, or (rarer, worse) a publish that silently failed validation and never actually promoted.
- **Preview lies.** What the editor sees while drafting does not match what delivery will eventually serve — a different template picked up the content, a personalization rule that only applies on the live path, or a [preview boundary](./lessons/L04-the-content-lifecycle.md) that is quietly fetching the *published* version instead of the draft. This is worse than it sounds, because once editors stop trusting preview they start "publishing to check," which turns every edit into a live incident.
- **Model drift.** A [content type](./lessons/L02-content-types-as-code.md) changed — a property renamed, removed, or its kind changed — and templates or a second consumer (an app, a partner feed) now read a value that no longer exists, or exists under a different key. The symptom is a blank field, a rendering exception, or a second channel silently going stale, and it can lie dormant for months until someone opens the one old content item that never got backfilled.
- **Composition breakage.** A [shared block](./lessons/L03-blocks-composition-and-the-editing-surface.md) was edited or deleted, and every page referencing it changed or broke at once — or, the opposite failure, an editor expected "edit once, change everywhere" and instead got a page-local copy that silently diverged. Either direction produces the same panicked ticket: "I changed one thing and forty pages moved" or "I changed one thing and nothing moved."
- **Cache/CDN disagreement with the content store.** The [invalidation chain](./lessons/L08-delivery-caching-and-invalidation.md) a publish must traverse has a weak link — the app cache purged but the edge didn't, or a search index reindexed on a schedule that lags the publish by minutes. The content store is right and the world downstream of it is wrong, and nothing in the content store itself will tell you that.
- **Locale/fallback surprise.** A [localisation](./lessons/L07-localisation-media-and-assets.md) rule fires in a way nobody predicted — a mixed-language page where some fields fell back to the default locale and others didn't, or a whole page 404ing in one market because a translator hasn't touched it yet. The fallback behavior is usually vendor-specific and was "verified" once at project start and never revisited.
- **Headless contract mismatch.** In a [decoupled setup](./lessons/L06-headless-and-the-delivery-contract.md), the front end and the content API drifted — a field the front end expects is missing from the API response, a query shape changed, or the front end is silently rendering a default because a fetch failed and nobody surfaced the error. Nothing in the CMS itself is broken; the *contract* between two independently-deployed systems is.

---

## The triage sequence — the first fifteen minutes

Order matters because each step either localizes the fault or rules out an entire class before you spend real attention on it.

**First: reproduce and pin down exactly what "wrong" means.** Is content missing, stale, mixed-language, or rendering an outright error? Is it wrong for one item or many, one locale or all, one user or everyone? "The page is broken" and "the page shows yesterday's headline" send you down completely different paths, and editors reporting a bug will describe the *symptom they felt*, not the failure shape — your first job is translating their words into one of the shapes above.

**Second: check the content store's own truth.** Open the item in the editing UI and look at its version history: is the version marked published the one you'd expect, with the content you'd expect? This single check splits the entire investigation in two. If the content store itself is wrong — the wrong version is marked published, or the edit never saved — the bug is upstream, in the authoring/lifecycle layer. If the content store is right and the public page is still wrong, the bug is downstream, somewhere in the delivery, cache, or index chain, and the content store is no longer a suspect.

**Third: bypass every cache layer you can and hit the origin directly.** If you have a way to fetch the delivery API or render path with caching disabled — a cache-busting request, a direct-to-origin path, a preview/no-cache mode — do it. If the correct content appears with caching bypassed, you've confirmed the content store and template are fine and localized the fault to a specific cache or index tier. If the wrong content still appears with caching bypassed, every cache layer is innocent and the bug is in the template, the model, or the content itself.

Why this order: pinning the symptom shape first stops you investigating the wrong failure family entirely; checking the content store's own truth splits authoring-side bugs from delivery-side bugs in one look; bypassing caches localizes a delivery-side bug to a specific tier before you touch any dashboard. Skip step one and you chase staleness when the real bug is a broken fallback. Skip step two and you spend an hour debugging a CDN that was never wrong. Skip step three and you guess which of four cache layers to purge.

---

## Localising the fault — cutting the search space in half

A CMS delivery path is a chain: content store → publish event → cache/index sync → app or edge cache → CDN → browser. Bisect it; don't walk it end to end.

```mermaid
flowchart LR
    A["Content store<br/>(source of truth)"] --> B["Publish event / webhook"]
    B --> C["Search index / Graph sync"]
    B --> D["App or output cache"]
    D --> E["CDN / edge"]
    E --> F["Browser"]
    C -.->|"feeds a second<br/>read path"| F
```

**Bisect the delivery chain by vantage point.** Fetch the same item from as many points in that chain as you can reach: the content store directly, the delivery API with cache disabled, the delivery API as normal, the CDN edge. The first point where the wrong answer *appears* is the layer holding the fault — everything upstream of it is innocent, everything downstream is now your suspect list.

**Bisect by locale.** If the bug is locale-specific, check whether it reproduces in the default/fallback locale alone. A bug that only appears in a *variant* locale is almost always a fallback-semantics or translation-workflow issue; a bug that appears in the default locale too is a model or template problem wearing a localisation costume.

**Bisect by content age.** Reproduce against the item that just changed and, separately, against an item that has been untouched for a year. A [model-drift](./lessons/L02-content-types-as-code.md) bug reliably shows up on old content and not new — the property in question didn't exist when the old item was created. A bug that hits new and old content equally is not a drift bug; look at the template or the delivery contract instead.

**Bisect shared-versus-local for composition breakage.** When "one edit changed forty pages" or "one edit changed nothing," the fastest cut is checking whether the block in question is a shared reference or a page-owned instance. That single flag answers the whole question in one look — you do not need to diff forty pages to find the fault, you need to read one property.

**Bisect the publish event itself.** For "publish didn't reach delivery," check whether the publish event fired at all before assuming a downstream consumer dropped it. If the event log shows nothing for that publish, the fault is upstream (the publish itself, or a validation gate that silently blocked it) and every downstream cache or index is innocent. If the event fired and a downstream consumer never acted on it, you've now isolated *which* consumer.

---

## The genuinely hard bugs

These are the ones that eat days. Each has a signature and a way to corner it.

**The stale-item-that-published-fine.** An editor swears they published, the version history agrees a new version is marked published, and the live page still shows the old content — but only for this one item, not systematically. This is the classic invalidation-gap: the publish event fired, most consumers acted on it, but one specific cache entry or index shard never got the memo, often because its key was computed differently (a query-string variant, a locale-qualified cache key that didn't match the purge's key) than the one the purge targeted. You corner it by comparing the exact cache key or purge target used against the exact key the request that's serving stale content is hitting — they are almost never identical once you look character by character, and that mismatch is the bug.

**The mixed-language page.** Some fields on a page render in the default locale, some in the variant locale, and nobody can explain why the split falls where it does. This happens when field-level fallback and page-level fallback disagree, or when a translator partially completed a variant and the system's per-field fallback rule (rather than an all-or-nothing rule) filled the gaps individually. It is a nightmare because it *looks* like data corruption but is actually every subsystem behaving exactly as configured — you corner it by finding the fallback rule's documentation for your specific platform and verifying it against this one item field by field, because assumed fallback behavior is wrong more often than it's right.

**The property that vanished from old content only.** A template throws, or silently renders blank, but only on content created before a specific date. This is [model drift](./lessons/L02-content-types-as-code.md): a property was added, renamed, or had its kind changed, and content created before that change has no value — not a default, an absence. It's genuinely hard because the bug report rarely mentions "old content," it just says "this one page is broken," and the fix that works in every test (every test item was created after the property existed) fails in production the first time it hits an item that predates it. You corner it by deliberately opening the oldest live item of that content type and checking whether the property in question has a value at all.

**The shared block that silently forked.** An editor edited what they believed was the single shared instance of a promo block, expecting every page to update — and only one page changed. Somewhere along the way, that block was duplicated into a page-owned copy (often by a "duplicate page" or "copy content" action that cloned the block instance instead of preserving the reference), and the editor has been editing a fork for weeks without knowing it. This is hard because both the shared original and the fork *look identical* in the editor UI — you corner it by checking the block's identity/reference, not its rendered content, on the page in question versus a page that's still correctly wired to the shared instance.

**The headless contract that drifted without a deploy.** A field the front end reads has been returning `null` for a week, but nobody deployed either the CMS or the front end in that window. The content model changed — a field was renamed or its structure changed inside the CMS's own model editor, no code deploy required — and the [delivery API](./lessons/L06-headless-and-the-delivery-contract.md) contract silently broke without a single commit on either side. This is the hardest one on this list because your usual first move, correlating the failure against a deploy, comes up empty. You corner it by checking the content-type change history in the CMS itself, not your git log — the model editor has its own audit trail, and it is the one place this bug leaves a footprint.

---

## False trails

These symptoms reliably send people at the wrong cause. Knowing them in advance saves the wasted hour.

- **"The cache is stale, just purge it."** Purging fixes almost any stale-content symptom *temporarily*, regardless of the actual cause — including cases where the real bug is a publish that never fired an invalidation event in the first place. If the same item goes stale again on its own next edit, you treated the symptom; go find why the invalidation didn't fire.
- **"It's broken for everyone, so it can't be a locale issue."** A default-locale bug and an all-locales bug look identical from a support ticket that doesn't mention locale at all. Always check the locale of the report before ruling localisation out — "broken for everyone I've checked" often means "broken for everyone on the one locale support happens to test in."
- **"The template is throwing, so the template is broken."** A template dereferencing a property that's simply absent on old content throws exactly like a genuinely broken template. Before touching the template, check whether the item under test predates the property — the fix might be a null guard in the template, or it might be that the template is fine and every *other* old item is a ticking time bomb too.
- **"Nothing deployed, so nothing changed."** Content-type and model changes in a coupled or headless CMS ship without a code deploy. Treat a content-model edit exactly like a deploy for timeline-correlation purposes — check the CMS's own change history, not just your CI/CD log.
- **"The editor is wrong, they didn't actually publish."** Sometimes true, often not. A publish that silently failed validation, or promoted a version other than the one the editor was looking at, produces exactly the behavior an editor reports as "I definitely published and it's still wrong." Check the version history before concluding the editor made a mistake — it costs a minute and preserves trust that's expensive to rebuild once lost.
- **"It works in staging, so it's an infra problem in prod."** Staging usually has one locale populated, a handful of content items, no real cache tiers, and a search index rebuilt on every deploy. None of that reproduces staleness, fallback edge cases, or drift on genuinely old content. Staging passing tells you the code path is fine; it tells you very little about the content-shaped bugs above.

---

## When to stop debugging

The staff-level judgment here is knowing when the honest fix is not "keep root-causing" but "mitigate, then decide this is a design problem, not a bug."

**Mitigate first when content is visibly wrong to real users.** A stale or wrong page live on the public site does not need to be *understood* before it's fixed — republish the item, force a purge at every layer you can reach, or roll the page back to its last-known-good version. Root-cause the invalidation gap afterward, from logs and cache keys, once the public-facing wrongness is gone.

**Stop and check the platform's documented fallback/invalidation behavior before you keep guessing.** A large share of "hard" CMS bugs are not bugs at all — they are the vendor's actual, documented behavior, encountered for the first time. Before spending another hour bisecting, verify what the platform is *supposed* to do here against its current documentation for your version. If it's doing exactly what it's documented to do, the fix is a design or configuration change, not further debugging.

**Recognize model drift as a migration problem, not a debugging problem.** If the root cause is a property that changed shape and old content never got backfilled, further debugging just finds the next old item with the same gap. The actual fix is a deliberate backfill or an [expand/contract](./lessons/L02-content-types-as-code.md) migration across every affected item — a one-off template patch treats the symptom on this item and leaves the same landmine under every other one you haven't opened yet.

**Escalate a headless contract drift to a process fix, not a code fix.** If the CMS model and the front end drifted because nothing forces them to change together, patching this one field mismatch does not prevent the next one. The durable fix is a contract check — a schema validation step, a typed client generated from the current model — run before either side ships. Debugging the individual symptom without addressing that absence means you'll be back here on the next unrelated field rename.

**Know when it's a permissions or workflow question, not a technical one.** "The editor published and it's still wrong" sometimes resolves to "the editor doesn't have publish rights on this branch of the tree and doesn't know it" or "there's an approval gate they didn't realize existed." That's not a bug in any system — it's a mismatch between what the editor believes their access does and what it actually does, and the fix is communication and permissions review, not another hour in the trace.

---

## See also

- [Concepts](./concepts.md) — the ten-rung ladder every failure family above maps back to
- [Rubric](./rubric.md) — rate yourself 1–10
- [Dictionary](./dictionary.md) — every term used here, defined
- [Tools](./tools.md) — the instrument panel this playbook assumes
- [L04: The Content Lifecycle](./lessons/L04-the-content-lifecycle.md) — draft, publish, preview as a security boundary
- [L06: Headless and the Delivery Contract](./lessons/L06-headless-and-the-delivery-contract.md) — what the front end owns once the CMS stops rendering
- [L08: Delivery, Caching, and Invalidation](./lessons/L08-delivery-caching-and-invalidation.md) — the invalidation chain a publish must traverse
- Sibling guides: [Caching](../caching/_index.md) — invalidation mechanics in full · [i18n & l10n](../i18n-l10n/_index.md) — fallback semantics from first principles
