# Internationalization & Localization: Tools

> The staff engineer's instrument panel for i18n — what each instrument answers, how a senior actually reaches for it, and what to wire in *before* the missing-translation ticket lands.

Most of what breaks in i18n is invisible in English. Your dev machine is `en-US`, your test data is ASCII, and your eyes are the wrong instrument for catching a hardcoded string, a plural that only breaks in Polish, or a layout that shatters when German runs 35% long. This page is the toolbox that makes those invisible failures *visible* — and, more importantly, makes them visible *on your machine, before a translator is ever hired*. The recurring staff move throughout: don't wait for the locale to exist to find out whether your code respects it.

A grounding assumption from [the concepts ladder](./concepts.md): text is data keyed by ID (Rung 2), sentences are whole messages with named holes (Rung 3), and every formatted value is a machine value formatted at the edge (Rung 6). The tools below are how you *enforce* those disciplines instead of hoping every engineer remembers them on every PR.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|------|--------------------------|----------------------|
| **The `Intl` APIs** (`Intl.NumberFormat`, `Intl.DateTimeFormat`, `Intl.RelativeTimeFormat`, `Intl.ListFormat`, `Intl.PluralRules`) | "What does this number / date / list *look like* in this locale?" | Any time you're about to format a value for display — before you ever type a comma or a slash by hand |
| **ICU MessageFormat** (the message syntax + a runtime that renders it) | "How does this *sentence* vary by count, gender, or case, in this language?" | Any message with a placeholder that pluralizes, gendered, or branches (Rungs 4–5) |
| **The extraction / catalog tool** (the thing that walks source for `t(...)` calls and syncs the catalog) | "Which strings exist, which are new, which are stale, which are still hardcoded?" | Every build, and every time you audit whether the code and catalog agree |
| **Pseudo-localization** (a generated fake locale: accented, padded, bracketed) | "Would this screen survive a real translation — expansion, un-externalized text, truncation?" | Before any real locale exists; as a permanent CI/manual test state |
| **The i18n lint rule** (hardcoded-string / missing-key detector) | "Did someone just merge English into the source?" | On every PR, as a CI gate — the automatic conscience |
| **`dir` + CSS logical properties** (`dir="rtl"`/`dir="auto"`, `margin-inline-start`, `text-align: start`) | "Does my layout mirror, or did I weld it to left-to-right?" | Whenever you write layout CSS; audited by flipping `dir` on the root |
| **The TMS** (translation management system) | "Where are the strings in the human pipeline — translated, in review, missing?" | Managing the source→translator→catalog supply chain (Rung 9) |
| **CLDR** (the Unicode locale data the above are all backed by) | "What are the *actual* rules for this locale?" | Indirectly, always — it's the data under `Intl`, ICU plural rules, and formatting |

## Core tools, deeply

### The `Intl` APIs

**What it is.** A family of locale-aware formatters built into the JavaScript runtime (browser and Node), backed by CLDR data. You hand it a locale and a *description* of what you want — a currency amount, a medium date, a percent, a relative time ("3 days ago"), a grammatical list ("A, B, and C") — and it produces the correctly formatted string for that place: right separators, right symbol position, right digit shapes, right calendar quirks.

**How a staff engineer actually uses it.** Not as a per-call convenience. The tutorial shows you `new Intl.NumberFormat('de-DE').format(x)` inline; the staff move is to treat `Intl` as the *only* sanctioned formatting boundary in the codebase and to build a thin, memoized layer over it so formatters are constructed once (they're expensive) and so there is a single choke point where locale flows in. You never see a raw `.toFixed(2)`, a `+ '%'`, or a `.split('/')` on a date in reviewed code — those are the tells of hand-formatting, and you grep for them. The senior also reaches past the obvious two: `Intl.RelativeTimeFormat` for "in 5 minutes," `Intl.ListFormat` so "and"/"、"/"، " is never concatenated, and `Intl.PluralRules` when you need to know a locale's plural *category* outside of a message (e.g., to pick an icon or validate that a catalog covers every category the language needs).

**One power move.** Ask a constructed formatter to *tell you its own decisions*. The `Intl` formatters expose a way to resolve the options they actually settled on and to break a formatted value into its typed parts — so you can programmatically discover "in this locale the currency symbol comes *after* the number" or "this locale uses a non-Gregorian calendar" without eyeballing output. That turns "does this locale do something weird?" from a manual inspection into a test assertion.

**Its blind spot.** `Intl` formats *values*; it knows nothing about your *sentences*. It will faithfully format `1` and `2`, but it will not tell you that "1 item"/"2 items" needs six plural forms in Arabic — that's ICU's job. It also cannot tell you whether the value you handed it is even the right one: give it a UTC instant with the wrong target zone and it produces a perfectly formatted *wrong* time. And its available locale data depends on the runtime build — a stripped-down Node or an old browser may not carry every locale, and it will silently fall back rather than error. Format quality is only as good as the data the runtime shipped.

### ICU MessageFormat

**What it is.** The de-facto standard syntax for messages that *vary*, plus a runtime that renders it. A single catalog string carries all its own variation: `{count, plural, one {# item} other {# items}}`, `{gender, select, female {…} male {…} other {…}}`, and nested combinations. The number of branches — and which categories exist — belongs to the language and lives in the message, exactly as the concatenation and pluralization rungs (3–5) demand.

**How a staff engineer actually uses it.** The tutorial teaches ICU as "how to write a plural." The staff engineer uses ICU as the *contract between engineering and the translator*. You author the source (English) message with the minimum structure English needs — often just `one`/`other` — and you understand that the Polish or Arabic translator will *add* `few`/`many` branches your message never had, and that your runtime and catalog format must let them. So the real skill is designing messages that are *safe to elaborate*: passing the raw `count` (not a pre-formatted string) so `#` can be re-formatted per locale, passing a `gender`/formality variable *as data from the code* so `select` has something to branch on, and never flattening a varying message into pre-composed fragments that strip the translator's ability to restructure. You also police the anti-pattern of ICU-as-mini-programming-language: deeply nested plural-inside-select-inside-plural messages are technically legal and a nightmare to translate — a staff reviewer pushes back on those the way they'd push back on a 200-line function.

**One power move.** Wire the ICU syntax into your extraction/CI so that *malformed or non-round-trippable* messages fail the build. A translator who accidentally deletes the `other` branch, unbalances a brace, or drops a placeholder should break CI, not production — the message format is machine-checkable, so check it mechanically on every catalog change.

**Its blind spot.** ICU expresses *how a message varies given the data you pass* — it cannot invent data you didn't provide. If the code never passes a gender, no `select` can gender the sentence; if you pass a formatted string instead of a number, the plural category may be computed wrong. It also says nothing about *context*: ICU cannot tell the translator whether "Post" is the button or the noun — that's the job of distinct keys and translator comments (Rung 5), not the message syntax. And ICU is silent on whether a translation is *correct* or even present; a missing translation is a workflow/fallback problem (Rung 9), not something the format catches.

### Pseudo-localization

**What it is.** A generated fake locale you can turn on with no translators involved. It transforms every externalized string three ways at once: **accents** the characters (`Account` → `Àççôûñţ`) so any *un*-transformed text on screen is provably hardcoded; **pads** it ~30–40% longer to simulate the text expansion real languages cause; and **brackets** it (`[!! … ##]`) so truncation and clipped concatenations jump out. It is the single highest-leverage i18n test technique, because it converts i18n bugs into *visible* bugs a developer catches in their own language on their own machine (Rung 10).

**How a staff engineer actually uses it.** Not as a one-time gimmick — as a *permanent, first-class runtime state*, on par with light/dark mode. The staff engineer makes pseudo-loc trivially toggleable in dev and, crucially, a **screenshot-diffable state in CI**, so a PR that introduces a hardcoded string or a rigid fixed-width button *changes a pixel* and fails review. The mental reframe they instill in the team: you don't "test i18n" as a separate phase — you *develop in pseudo-loc*, so English is the odd mode and internationalized is the default one. Any plain-Latin text glaring back at you in a pseudo-loc screen is a bug you own before anyone else sees it.

**One power move.** Tune the pseudo-loc *transform itself* to the failure you're hunting. Crank the padding well past 40% to stress-test a dense dashboard for the worst-case language; add leading/trailing brackets specifically to reveal single-line truncation; include a few RTL-marked or wide CJK glyphs to smoke-test bidi isolation and font coverage in the same pass. The transform is yours to weaponize against your specific layout risks.

**Its blind spot.** Pseudo-loc proves your *plumbing* — externalization, expansion tolerance, truncation, roughly bidi — but it says nothing about *linguistic correctness*. It cannot tell you a real translation is accurate, natural, or contextually right; a screen can be flawless in pseudo-loc and still be gibberish to a native speaker because a plural form is wrong or a term is off. It also under-tests true RTL mirroring (accented Latin still flows left-to-right) and real font/shaping issues for complex scripts. It is a *developer's* instrument for i18n readiness, not a substitute for linguistic QA.

### The extraction / catalog tooling

**What it is.** The tool that statically walks your source, finds every message call (`t("editor.save")` and friends), and produces or updates the catalog — surfacing new keys, orphaned keys no longer referenced, and (with lint) user-visible strings that never got externalized at all. It is what makes "no English lives in the source" a *provable* claim instead of a hope (Rung 2).

**How a staff engineer actually uses it.** As a **build-time invariant, not a manual chore.** The junior runs extraction by hand before a release and merges the diff. The staff engineer wires extraction into the pipeline so the catalog *cannot drift* from the source: the extracted set is compared against the committed catalog, and a mismatch — a new key not added, a dead key not removed, a hardcoded string not caught — fails CI. They also own the *key strategy* that makes extraction trustworthy: stable, namespaced keys (`checkout.cart.empty`) so renaming UI doesn't churn translations, and structured comments/descriptions attached at the call site so extraction carries *context* to the translator, not just the raw string.

**One power move.** Make extraction emit and diff the **translator context** (developer comments, the source description, and where possible a screenshot reference), not just keys and English. The difference between a good and a bad localization budget is largely how much a translator has to *guess*; automating context out of the source and into the catalog is a staff-level lever that pays every release.

**Its blind spot.** Extraction sees what it can *statically* find. A message key computed at runtime (`t("errors." + code)`) is invisible to it — it can neither extract those keys nor prove they're all translated, which is exactly why staff engineers ban or tightly constrain dynamic keys. It also can't judge whether a string *should* have been externalized versus is legitimately non-user-facing (a log line, a machine token) — that boundary is a human call the tool can only assist. And a green extraction run proves the *keys* line up; it says nothing about whether the *translations* are present or correct.

## Choosing under pressure

Four situations you'll actually be in, and the first instrument to grab:

- **"A string is showing up in English in the German build."** Reach for **pseudo-loc first**, not the German catalog. Turn on the fake locale; the offending string will be the only un-accented text on the screen, which tells you instantly it's *hardcoded* (never externalized) rather than merely *untranslated*. That one observation forks the entire investigation — hardcoded is a source/extraction bug, untranslated is a workflow/fallback bug — and pseudo-loc answers it in seconds without needing any real translation to exist.

- **"The plural / gendered sentence reads wrong in one language."** Go to the **ICU message** in the catalog, not the formatting code — because a correct i18n codebase has *no* plural or gender logic in code to look at. Check whether the message has the plural categories or `select` branches that language needs, and whether the code is passing the raw `count`/`gender` *data* the message requires. Nine times out of ten the bug is a missing branch or a pre-formatted value handed in where a raw one belongs.

- **"A number, price, or date is formatted wrong for a locale."** Grep for hand-formatting **before** you touch `Intl`. A wrong separator or date order almost always means someone bypassed the formatting layer with `.toFixed`, a template literal, or a fixed format string. Find the bypass; route it through the `Intl` layer. If it's *already* going through `Intl`, then the bug is upstream — usually the wrong locale being threaded in, or (for dates) the wrong time zone, not the formatter.

- **"The Arabic/Hebrew layout is broken — arrows point the wrong way, padding is on the wrong side."** This is a **`dir` + logical-properties** problem, not a translation problem. Flip `dir="rtl"` on the root and audit for physical CSS (`margin-left`, `text-align: left`, `left:`) that should be logical (`margin-inline-start`, `text-align: start`, `inset-inline-start`). The breakage is direction welded into CSS, and no amount of correct Arabic text fixes a layout that can't mirror.

## Setup that pays rent

The staff move is that the incident is never the time to add the instrument. Wire these in *before* you need them:

- **Pseudo-loc as a switchable dev/CI state from day one.** If you can't turn on a fake locale until a real one exists, you've deferred every i18n bug to translation time — the most expensive moment to find them. Make it a first-class toggle and a screenshot-diffed CI state early, so expansion and hardcoded-string regressions are caught on the PR that introduces them.

- **The hardcoded-string / missing-key lint as a CI gate.** Relying on reviewers to spot raw English by eye guarantees leaks. A lint rule that *fails the build* on an un-externalized user-visible string or a referenced-but-missing key turns "please remember nine rungs on every PR" into an automatic invariant — the difference between a discipline and a hope (Rung 10).

- **A single, memoized formatting boundary over `Intl`.** Stand up the one thin layer through which all number/date/currency formatting flows *before* the codebase sprawls, so locale threads through one place and hand-formatting has nowhere to hide. Retrofitting this after a thousand inline `.toFixed`s is a migration; doing it first is a convention.

- **CSS logical properties as the house style, not a cleanup.** Adopt `*-inline-start/end` and `start/end` alignment from the first stylesheet. Converting a mature codebase of physical CSS to logical for a new RTL market is a large, error-prone sweep; writing it logical from the start makes the first RTL locale nearly free.

- **A fallback chain and locale negotiation, configured before the first gap.** Decide up front how `pt-BR` degrades to `pt` to `en` and how the user's accepted languages are matched against what you ship (Rung 9). A missing string should always resolve to a *readable* language, never a blank or a raw key — and that behavior must exist *before* the first untranslated string ships, because the first person to see the gap will be a user.

- **Extraction wired into the build, with context attached.** Make catalog-vs-source drift a build failure and make the pipeline carry developer comments and descriptions into the catalog. Both are cheap to establish early and painful to bolt on once the catalog and the code have already diverged.

## See also

- [Tools](./tools.md) — you're here.
- [The route up (concepts)](./concepts.md) — the 10-rung ladder these instruments serve.
- [Debugging at Staff Level](./debug.md) — the playbook for when i18n breaks in production.
- [../time-clocks-timezones/_index.md](../time-clocks-timezones/_index.md) — the deep mechanics behind Rung 7's UTC-store/zone-render discipline.
- [../unicode-text-encoding/_index.md](../unicode-text-encoding/_index.md) — the byte-level foundation under Rung 1's "every byte must survive as Unicode."
- [../accessibility/_index.md](../accessibility/_index.md) — the sibling layout discipline; `dir`, logical properties, and expansion tolerance overlap heavily.
