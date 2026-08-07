# The Translation Workflow, Fallback Locales & Content vs UI Strings
> The catalog file is the last stop in a supply chain — design the pipeline that fills it, the fallback chain that covers its gaps, and the fork between UI strings and editorial content that feeds it differently.

**Tier:** 9/10 - Translation Workflow, Fallback Locales & Content vs UI Strings | **Lesson handle:** `translation-workflow-and-fallback`

## Intuition

Every lesson so far has treated the catalog as a given — a JSON or PO file that already has the right key mapped to the right ICU MessageFormat string in the right locale. Lesson 2 showed you how to extract keys into it. Lessons 3-8 showed you how to write good values for it. This lesson asks the question those lessons quietly skipped: **how does the value get there, and what happens when it isn't there yet?**

Two different things get confused under the word "translation," and the confusion causes real damage:

1. **UI strings** — "Save changes," "3 items in cart," "Delete this project?" Small, bounded, reused across the app, tightly coupled to code (they live next to a button, a form, an error state). There are maybe a few hundred to a few thousand of them, and they change on every release.
2. **Editorial / content** — a blog post, a help-center article, a legal terms page, a product description written by a marketing team. Large, unbounded, loosely coupled to code (it lives in a CMS, not a repo), and it changes on its own publishing schedule, independent of deploys.

Treat these as one pipeline and you get a mess: engineers waiting on a translation vendor to approve a button label, or a CMS trying to force a 4,000-word article through a developer's pull-request review. They need **different supply chains** feeding the **same underlying idea** — a locale-keyed lookup, with a defined fallback when the specific locale you need isn't covered yet.

That fallback is the second half of this lesson. No product launches with simultaneous translation into every locale on day one. The workflow you design has to answer, precisely and in code: when a user asks for `fr-CA` and you only have `fr-FR` and `en`, what do they see, and does the app ever silently show them nothing?

## What's actually happening

### The supply chain, end to end

A translated string doesn't teleport into your app. It travels through a pipeline with distinct stages, and the workflow you build is really a decision about where automation ends and a human (or a review gate) begins.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Repo as Source Repo
    participant TMS as Translation Management System
    participant Vendor as Translator / MT engine
    participant Cat as Locale Catalogs
    participant App as Running App

    Dev->>Repo: Add/change source string (en)
    Repo->>TMS: Extraction job pushes new/changed keys
    TMS->>Vendor: Assigns strings for translation (with context)
    Vendor->>TMS: Returns translated strings per locale
    TMS->>Repo: Pushes translated catalogs back (PR or direct commit)
    Repo->>Cat: CI builds/bundles catalogs per locale
    App->>Cat: Runtime loads catalog for negotiated locale
    Note over App,Cat: Missing key/locale falls back per fallback chain
```
**Takeaway: a string's path from your editor to the user's screen has five handoffs, and each one is a place work queues up and goes stale.**

The **Translation Management System (TMS)** — tools like Phrase, Lokalise, Crowdin, Smartling — is the thing that turns "someone has to translate this" from a manual email-and-spreadsheet process into a tracked pipeline: it diffs source strings, assigns them to translators or machine-translation (MT) engines, tracks review status per locale, and pushes results back in a format your build can consume. You don't have to use one — a small project can manage PO files by hand — but at any real scale, "translation happens in a spreadsheet someone forgets to check" is the default failure mode a TMS exists to prevent.

The critical design decision is **where extraction meets the TMS and where the TMS meets your repo**. Two common shapes:

- **Push model**: your CI pipeline runs the extractor (Lesson 2) on every merge to main, and pushes new/changed source keys to the TMS via its API. Translations flow back as a separate PR (often bot-authored) that a localization lead approves and merges.
- **Pull model**: the TMS polls your repo (or you trigger a sync manually) on a release cadence — daily, weekly, or per-release-branch — rather than on every commit.

Push-on-every-merge keeps translators working continuously and shrinks the backlog, but it means translation lag becomes a per-string problem instead of a batch problem — some strings ship in English for days while others are already localized. Pull-on-release-branch batches everything into one predictable go/no-go gate before a release, at the cost of translators getting a big pile of work right before each release instead of a trickle.

> **Common misconception:** "We'll just machine-translate everything and ship it." MT (including LLM-based translation) is a legitimate and increasingly good tier of this pipeline, but it is a *stage*, not the whole workflow — it still needs the same catalog structure, the same ICU plural/select syntax preserved untouched, and ideally a human review pass for anything user-facing and permanent (legal text, onboarding, anything a brand voice guide covers). MT with no review pass in the loop is how you end up with a plural rule that's grammatically wrong in Russian shipped to production, because nothing in the pipeline checked it.

### Locale negotiation: turning "what the user wants" into "what you have"

A user's browser or OS reports a locale preference — often not one locale, but a ranked list via the `Accept-Language` header (e.g., `fr-CA, fr;q=0.9, en;q=0.8`) or the equivalent OS setting. Your app almost never has an exact catalog for every locale a user might report. **Locale negotiation** is the algorithm that maps "what the user asked for" to "what catalog we actually load."

This is a real algorithm with edge cases, not a vibe. The two standard strategies:

- **Lookup**: walk the user's requested locale down its own specificity chain (`fr-CA` → `fr` → default) until you find a catalog you have. This is what most apps want — it respects the user's actual preference before falling back to a related but less specific locale.
- **Best fit**: use available metadata (region, script, common substitutes) to pick the *closest* available locale even if it's not a strict prefix match — e.g., serving `es-419` (Latin American Spanish) content to a user who asked for `es-MX`, because you have the former but not the latter and they're a much closer match than plain `es-ES`.

The JavaScript `Intl` APIs expose both (`localeMatcher: "lookup"` vs `"best fit"`) precisely because this is a real, named tradeoff, not an implementation detail.

### The fallback chain

Locale negotiation picks which catalog to *try first*. The **fallback chain** is what happens *within* that catalog when a specific key is missing — because translation coverage is never uniform. You shipped a new feature last week; the `fr-FR` catalog has it, but the `fr-CA` catalog (translated by a different, smaller vendor budget) doesn't yet.

```mermaid
flowchart TD
    A[Look up key in fr-CA catalog] --> B{Key present?}
    B -- yes --> C[Render fr-CA value]
    B -- no --> D[Look up key in fr catalog]
    D --> E{Key present?}
    E -- yes --> F[Render fr value]
    E -- no --> G[Look up key in default locale, e.g. en]
    G --> H{Key present?}
    H -- yes --> I[Render en value — mark/log as fallback]
    H -- no --> J[Missing-key placeholder + error log — never blank]
```
**Takeaway: fallback walks a chain of increasingly general locales, and the chain must always terminate in a locale you are certain is 100% complete.**

That last box matters more than it looks. Your default locale — almost always the source locale strings are authored in (commonly `en` or `en-US`) — is the one catalog that **must never be allowed to have a missing key**, because it's the floor everything else falls onto. If a key exists in code but isn't in the default catalog, that's not a "translation gap," that's a bug, and CI should catch it the same way a missing import would be caught (this is the same extraction tooling from Lesson 2, run in "verify nothing is orphaned" mode).

Three failure modes to design against explicitly:

1. **Silent blank string** — the worst outcome. A missing key renders as empty space where a button label should be. The user has no idea what the control does. Never let this happen; always fall back to *something* visible.
2. **Key leakage** — the app shows the raw key (`cart.checkout.button`) instead of any human text. Better than blank, bad for trust — looks broken to the user even though it's technically informative to you in a bug report.
3. **Silent wrong-language mixing** — half the screen in French, half in English, with no visual or semantic signal that a fallback occurred. This is the actual normal state of a partially-translated app and is *fine*, as long as it's the fallback chain working as designed rather than a bug — the goal isn't zero fallback, it's *correct, deliberate* fallback.

Whichever locale a string falls back to, log it (sampled, not every render) so you have real data on which locales have coverage gaps — that data is what tells your localization lead where to spend the next translation budget, rather than guessing.

### Content vs UI strings need two different pipelines

This is the fork the lesson brief calls out, and it's worth being blunt about why collapsing it fails.

| | UI strings | Editorial content |
|---|---|---|
| **Volume** | Hundreds–thousands of short strings | Unbounded — grows with every article/page published |
| **Owner** | Engineering (lives beside the code that uses it) | Marketing / content / legal (lives in a CMS) |
| **Change cadence** | Tied to code releases | Independent, continuous publishing |
| **Format** | Structured catalog, ICU MessageFormat, stable keys | Free-form rich text/markdown, per-document |
| **Translation trigger** | New/changed source string in a PR | New/changed CMS document, published or updated |
| **Review gate** | Localization lead approves catalog PR before merge | Content workflow (often a "translated draft" state in the CMS itself) |
| **Fallback behavior** | Fall back to source locale UI string, transparently | Often *no* fallback — show "not yet available in your language" rather than silently serving English editorial copy under a French URL |
| **Tooling** | TMS + code-adjacent catalog files | TMS *or* CMS-native localization fields; sometimes bypasses a TMS entirely |

The reason editorial content usually gets a *different* fallback policy than UI strings deserves its own sentence: a button falling back to English is a minor friction — the user still completes the task. A blog post silently rendering in English when the URL and surrounding chrome say "français" is a **credibility problem** — it looks like the site lied about supporting the locale. Many products deliberately choose "show an explicit not-yet-translated notice, with a link to the English original" for content, while UI chrome falls back silently and transparently. That's not an inconsistency; it's the correct response to two different failure costs.

Don't let this fork become an excuse to build a translation pipeline once and duct-tape the other kind onto it. A CMS with per-locale document fields and its own review workflow is a completely legitimate design — it doesn't need to route through the same extraction tooling that watches your source code.

## The workflow (copy this)

A minimal, defensible source-to-catalog pipeline for **UI strings**:

1. **Author in source locale.** Every new user-facing string is added to the source catalog (Lesson 2's extraction target) in the default locale, with a stable key and a translator comment/context.
2. **CI extraction gate.** On every PR, run the extractor in check mode: fail the build if a string literal reaches a user-visible sink without going through the catalog lookup (this is Lesson 10's job, but it's what feeds this pipeline honest input).
3. **Push to TMS on merge to main.** New/changed keys sync automatically; nothing is translated by hand-editing catalog files directly (that's how catalogs drift out of sync with the TMS's own record of what's translated).
4. **Translation + review in the TMS.** Vendor or MT does a first pass; a reviewer (in-house speaker or a second vendor pass) approves before a key is marked "ready."
5. **TMS pushes translated catalogs back as a PR.** A human (localization lead, or an engineer who can spot a broken ICU token) approves and merges it — never auto-merge translated content into production without at least one gate, because a bad automated push can corrupt syntax (mismatched `{}` in an ICU string) that then throws at render time.
6. **Runtime locale negotiation + fallback chain.** The app picks a catalog via lookup/best-fit negotiation, and falls back key-by-key through the chain (specific → general → default) — never blank.
7. **Log fallback hits, sampled.** Feed that data back to the localization lead as the backlog signal for what to translate next.

For **editorial content**, the workflow is intentionally lighter and CMS-native:

1. Author publishes source-locale content in the CMS.
2. CMS (or the TMS integration bolted onto it) flags the document as needing translation for each target locale the product supports.
3. Translator works in the CMS's own translated-field UI (or exports/imports through the TMS) — same content model, different-language fields.
4. Content team reviews and publishes the translated version independently — it does not wait for or block a code release.
5. Front end queries "give me this document in locale X"; if absent, the front end shows an explicit not-yet-translated state (not a silent English fallback) unless product has decided otherwise for that content type.

## Produce the artifact

Sketch your own pipeline in two parts before you touch any TMS vendor docs. Answer these for your actual product:

**Part A — UI string pipeline**
- What's your default/source locale, and who owns catalog completeness for it?
- Push or pull sync with the TMS — and why, given your release cadence?
- What's your fallback chain, in order, for your two lowest-priority-but-shipped locales?
- Where does a missing key get logged, and who looks at that log?

**Part B — Content pipeline**
- What CMS or content system holds editorial copy, and does it already have per-locale fields?
- For a document with no translation yet in the requested locale: silent fallback to source, or an explicit "not available" state? Justify the choice for *your* content (a legal terms page and a marketing blog post may reasonably get different answers).
- Does content translation ever block a code deploy? (It shouldn't — write down why, so a future PM doesn't accidentally couple them.)

Writing these six-to-eight answers down, even in bullet form, is the artifact — it's the design doc a localization lead or a TMS vendor conversation would actually need from you on day one.

## Pitfalls

- **Editing translated catalog files by hand.** The moment someone hand-edits a TMS-managed catalog directly in the repo, the TMS's record of "what's translated" desyncs from reality, and the next sync silently overwrites the hand edit or flags a false conflict.
- **No default-locale completeness check.** If the source/default locale catalog is allowed to have gaps, your entire fallback chain is built on sand — the "floor" isn't actually solid.
- **Auto-merging TMS pushes with no review.** A vendor or MT pipeline can corrupt ICU syntax (drop a `{count}` placeholder, mismatch plural braces). If that lands straight to production, you get a runtime crash or a garbled string in front of real users, in a language your on-call engineer may not read.
- **One fallback policy for both UI and content.** Silently serving English editorial content under a translated URL erodes trust in a way a silently-English button label doesn't. Decide the two policies separately.
- **Locale negotiation with no explicit terminal fallback.** If your lookup chain doesn't guarantee it ends somewhere, a locale your negotiation code didn't anticipate (a browser reporting a script-tagged tag, a private-use subtag) can fall through to nothing.
- **Treating "100% translated" as a launch gate for every locale simultaneously.** Fallback chains exist so you *can* ship a locale at 60% coverage and backfill — refusing to ship anything short of full coverage just delays every locale to match your slowest one.
- **No sampled logging of fallback hits.** Without this, "which locale needs translation budget next" becomes a guess instead of a number.

## Terms used

- **TMS (Translation Management System)** — software (Phrase, Lokalise, Crowdin, Smartling, etc.) that tracks strings, assigns them to translators/MT, and manages per-locale translation status; the hub between your repo and your translators.
- **MT (Machine Translation)** — automated translation, including LLM-based; a pipeline stage, not a substitute for the pipeline.
- **Locale negotiation** — the algorithm mapping a user's requested locale (often a ranked list) to an available catalog; commonly `lookup` (strict prefix walk) or `best fit` (closest available match).
- **Fallback chain** — the ordered sequence of locales tried for a single missing key, terminating in a guaranteed-complete default locale.
- **Push model / pull model** — whether the TMS sync is triggered per-commit (push) or on a batch cadence like a release branch (pull).
- **Source locale / default locale** — the locale strings are authored in first; the terminal, must-be-complete link in every fallback chain.
- **CMS (Content Management System)** — the editorial content store (often separate from the codebase) with its own per-locale publishing workflow.

## Going deeper

- CLDR and the `Intl` locale-matching algorithms (referenced in Lesson 6) define `lookup` vs `best fit` precisely — worth reading the spec section once if you're implementing negotiation yourself rather than using a library default.
- Major TMS vendors (Phrase, Lokalise, Crowdin) each publish their own docs on push/pull integration patterns, translation memory, and glossary management — glossary/translation-memory features are what keep repeated terms ("Save," "Cancel") consistent across a huge catalog without a human re-deciding every time.
- BCP 47 (Lesson 1) is what both locale negotiation and fallback chains walk across — revisit it if the specificity-chain idea (`fr-CA` → `fr` → default) feels unfamiliar.

## Check yourself

<details>
<summary>Q1: Why do UI strings and editorial content need different pipelines instead of one shared TMS flow?</summary>
</details>

- What's the difference in volume, ownership, and change cadence that drives the two different pipelines?
- Why might their fallback policies differ even though the underlying "locale lookup" idea is the same?

<details>
<summary>Answers</summary>

1. UI strings are small in volume, owned by engineering, tightly coupled to code releases, and structured (stable keys, ICU MessageFormat). Editorial content is unbounded, owned by a content/marketing team, published independently of code, and free-form. Forcing content through a code-release-gated pipeline blocks publishing; forcing UI strings through a CMS loses the stable-key/ICU structure code depends on.
2. A missing UI string falling back to English is minor friction — the button still works. A blog post silently rendering in English under a French URL looks like the product lied about supporting the locale — a credibility problem, not just friction. That's why content often shows an explicit "not yet translated" state instead of silent fallback.

</details>

<details>
<summary>Q2: What must be true about the default/source locale catalog, and why?</summary>
</details>

<details>
<summary>Answer</summary>

It must be 100% complete — every key that exists in code must have a value in the default locale catalog. It's the terminal link every fallback chain walks to; if it has gaps, there's no guaranteed floor, and a missing key can fall all the way through to a blank string with nothing left to fall back to. CI should treat a missing default-locale key as a build-breaking bug, not a translation gap.

</details>

<details>
<summary>Q3: What's the difference between "lookup" and "best fit" locale negotiation, and when might you prefer one over the other?</summary>
</details>

<details>
<summary>Answer</summary>

Lookup walks the user's exact requested locale down its own specificity chain (`fr-CA` → `fr` → default) and stops at the first match you actually have — it respects the user's literal preference. Best fit uses locale metadata to find the closest available match even if it's not a strict prefix of what was requested (e.g., serving `es-419` for a requested `es-MX`). Lookup is more predictable and is the sane default; best fit is useful when you have several related regional variants and want the closest one rather than falling all the way to a generic default.

</details>

<details>
<summary>Q4: Why is auto-merging TMS-pushed translations into production without a review gate risky?</summary>
</details>

<details>
<summary>Answer</summary>

A vendor or MT pipeline can corrupt ICU MessageFormat syntax — drop a placeholder, mismatch plural braces — and if that lands straight to production it either crashes at render time or displays garbled text to users in a language the on-call engineer may not even read, making the bug hard to catch and hard to diagnose quickly.

</details>

<details>
<summary>Q5: Name the three silent-failure modes for a missing catalog key, and which is worst.</summary>
</details>

<details>
<summary>Answer</summary>

(1) Silent blank string — worst, the user gets no information at all. (2) Key leakage — the raw key like `cart.checkout.button` is shown, ugly but at least informative for debugging. (3) Silent wrong-language mixing — part of the screen falls back to a different locale with no signal; this is actually an acceptable, expected state of a partially-translated app as long as it's a deliberate, working fallback chain rather than a bug.

</details>

## TL;DR

- The catalog is the *end* of a supply chain: source string → extraction → TMS → translator/MT → review → catalog push → runtime negotiation. Design where automation ends and a human review gate sits.
- Push-on-merge keeps translators continuously fed but staggers per-string lag; pull-on-release-branch batches everything to one predictable gate. Pick based on release cadence.
- **Locale negotiation** picks which catalog to try (`lookup` = strict specificity walk; `best fit` = closest available match).
- The **fallback chain** then walks that catalog's gaps (specific locale → less specific → default) for any single missing key.
- The default/source locale catalog must be 100% complete — CI-enforced — because it's the floor every fallback chain lands on.
- Never let a missing key render as blank. Fall back visibly, and log fallback hits (sampled) to drive translation-budget decisions.
- **UI strings** (bounded, code-coupled, structured, ICU-formatted) and **editorial content** (unbounded, CMS-owned, free-form, independently published) need separate pipelines, not one shared flow.
- Content's fallback policy is often stricter than UI's: an explicit "not yet translated" notice beats silently serving English copy under a localized URL — a credibility problem, not just friction.
- Never auto-merge TMS-pushed translations without a review gate; corrupted ICU syntax reaching production crashes renders or ships garbled text.
- Shipping a locale at partial coverage and backfilling via the fallback chain is normal and correct — don't gate launch on 100% coverage everywhere at once.
