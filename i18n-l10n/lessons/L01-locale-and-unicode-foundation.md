# Locale, Unicode & the i18n/l10n Split
> Text is bytes that must survive as UTF-8, a locale is a who-and-where (not a language), and i18n (build the capability) is a different job from l10n (supply a place's content).

**Tier:** 1/10 - Locale, Unicode & the i18n/l10n Split | **Lesson handle:** `locale-and-unicode-foundation`

## Intuition

Picture a support ticket: a user in Brazil says a name field mangled "José" into "JosÃ©" the moment it round-tripped through your API. Nothing about pluralization, translation, or layout is involved yet — this is a foundation crack. Somewhere between the browser, the network, the database, and the screen, someone assumed text was a fixed-width string of familiar characters, and someone else assumed it was a raw byte stream in a different encoding. Both assumptions are wrong, and the bug shows up as garbage characters ("mojibake") long before anyone gets to write a single translated sentence.

This lesson is about fixing the ground before you build the house. Two ideas, learned together because they're usually confused together:

1. **Unicode/UTF-8 is a data-integrity problem.** Text must survive being stored, transmitted, and displayed without corruption, regardless of which human language it represents. This isn't an i18n nicety — it's the same category of bug as an off-by-one error or a dropped transaction. It matters even if your product will only ever ship in English, the moment a user can type their own name.
2. **A locale is not a language.** It's a *who-and-where*: a language paired with a region and (optionally) other preferences, expressed in a standard format (BCP 47, e.g. `en-US`, `pt-BR`, `zh-Hant-TW`). Two people who both "speak English" may disagree on date order, currency symbol, and even spelling (`color` vs `colour`) because they're in different locales. Conflating "language" with "locale" is the seed of half the i18n bugs you'll see later in this guide.

Once those two ideas are solid, the rest of the ladder — catalogs, plurals, dates, RTL — is just applying them consistently. Skip this lesson's discipline and every later lesson inherits a foundation crack.

> **Common misconception:** "Our app only ships in English, so encoding doesn't matter yet." Encoding correctness is not an i18n feature you add later — it's baseline data integrity. An English-only app with a `VARCHAR(255)` column, a `latin1` database connection, or a hand-rolled string-truncation function will corrupt a user's name, a pasted emoji, or an address the first time non-ASCII text enters the system, with zero translation involved.

## What's actually happening

### Text is bytes, and someone has to agree on the mapping

A computer stores text as a sequence of bytes. To turn those bytes back into characters, every system touching the text — the browser, the HTTP layer, the application, the database driver, the database column itself, the file on disk, the log pipeline — has to agree on the *encoding*: the rulebook that maps byte sequences to characters.

**Unicode** is the character set: a single, enormous catalog assigning every character in (almost) every writing system a unique number, called a *code point* (e.g. `U+00E9` for "é", `U+1F600` for 😀). Unicode itself doesn't say how to store those numbers as bytes — that's the job of an *encoding*.

**UTF-8** is the encoding that has effectively won for text interchange. It maps code points to a variable number of bytes (1 to 4), is backward-compatible with ASCII (any pure-ASCII file is already valid UTF-8), and is the default or required encoding for HTML5, JSON, most modern APIs, and most databases' recommended configuration.

The bug in the intuition example — "José" becoming "JosÃ©" — is a textbook symptom: UTF-8 bytes for "é" (`0xC3 0xA9`) got *decoded* as if they were Latin-1 (a single-byte encoding where `0xC3` is "Ã" and `0xA9` is "©"). The bytes never changed; the *interpretation* did, at some boundary where the encoding assumption flipped. This class of bug is called **mojibake**, and it is caused exclusively by an encoding mismatch somewhere in the pipeline — never by "the language being weird."

```mermaid
flowchart TD
    A[User types 'José' in browser] -->|UTF-8 bytes: 4a 6f 73 c3 a9| B[HTTP request]
    B -->|Content-Type charset must say utf-8| C[App server]
    C -->|DB driver connection charset| D[(Database column)]
    D -->|column charset e.g. utf8mb4| E[Stored bytes]
    E -->|Read back, same charset assumed| F[App server]
    F -->|Response header charset| G[Browser renders]
    G --> H{Every hop agreed on UTF-8?}
    H -->|Yes| I["José"]
    H -->|No, one hop assumed Latin-1| J["JosÃ©  -- mojibake"]
```
**One wrong charset assumption at any single hop corrupts the text — encoding must be UTF-8 end to end, not just at the edges.**

The practical rule: **UTF-8 everywhere, declared explicitly, at every boundary.** That means:

- HTML: `<meta charset="utf-8">` and the HTTP `Content-Type` header both saying `charset=utf-8`.
- Database: the connection charset *and* the column/table charset both set to a full UTF-8 variant (MySQL/MariaDB famously has a legacy `utf8` charset that is NOT full UTF-8 — it caps at 3 bytes and silently truncates 4-byte code points like most emoji and some CJK extension characters; you want `utf8mb4`).
- Files: save and read source files and data files as UTF-8, not the OS default (Windows has historically defaulted many tools to a legacy code page).
- APIs: JSON is defined to be Unicode text; just don't let anything downstream re-encode it.

### A code point is not a "character" you can safely count

Even within Unicode, there's a second, subtler trap: some things that look like one visual character are actually multiple code points combined. An emoji with a skin-tone modifier, an accented letter built from a base letter plus a combining accent mark, a flag made of two "regional indicator" code points — these are one **grapheme cluster** (what a user perceives as one character) made of several code points. Naive string-length or substring operations that count code points (or worse, UTF-16 code units, which is what JavaScript's `.length` does) can split a grapheme cluster in half, producing a broken glyph or a corrupted emoji. This isn't pluralization or translation — it's the same "text is not a flat array of familiar characters" lesson, one level deeper. You don't need to master grapheme-cluster algorithms in this lesson; you need to *know the trap exists* so "just truncate the string at 100 characters" never ships unquestioned.

### Locale: a who-and-where, not a language

Once text survives intact, the next foundational confusion is treating **locale** and **language** as synonyms. They're not.

A **language** is what's being spoken/written: English, Portuguese, Chinese.

A **locale** is a language *plus a set of regional/cultural conventions* — and optionally more axes (script, currency, calendar). The standard for identifying one is **BCP 47** (the IETF spec that also underlies HTML's `lang` attribute and most platform locale APIs). A BCP 47 tag is built from subtags, most commonly:

```
language[-Script][-REGION][-variant]
```

Examples:
- `en-US` — English, United States conventions (MM/DD/YYYY, `$`, imperial-adjacent norms)
- `en-GB` — English, United Kingdom conventions (DD/MM/YYYY, `£`, "colour")
- `pt-BR` vs `pt-PT` — Portuguese, but Brazil and Portugal disagree on vocabulary, some grammar, and formatting
- `zh-Hans-CN` — Chinese, Simplified script, mainland China
- `zh-Hant-TW` — Chinese, Traditional script, Taiwan

Same language, different locale, different correct output. This is why "we support English" is not a well-formed requirement — English alone doesn't tell you whether to render `12/31/2026` or `31/12/2026`, `$1,000.00` or `$1.000,00`-style grouping (some English locales in the Caribbean and elsewhere vary too), or which spelling convention to use.

```mermaid
graph TD
    L[Locale = who + where] --> A[Language subtag<br/>en, pt, zh]
    L --> B["Script subtag (optional)<br/>Hans, Hant, Latn"]
    L --> C[Region subtag<br/>US, GB, BR, TW]
    L --> D["Variant/extension (optional)<br/>calendar, currency override"]
    A -.same language, different region.-> E["en-US vs en-GB<br/>different date order, spelling"]
    C -.same region idea, different script.-> F["zh-Hans-CN vs zh-Hant-TW<br/>different writing system"]
```
**Locale is a bundle of language + region (+ script) — collapsing it to just "language" throws away the region-specific conventions your formatting code depends on.**

### i18n and l10n: two different jobs, two different owners

The split this lesson exists to teach:

- **Internationalization (i18n)** — engineering work. You build the *capability* for the software to operate in any locale: no hardcoded strings, no hardcoded date/number formats, layout that can flex for longer text or RTL, encoding that doesn't corrupt any script. i18n is done once, by engineers, and it doesn't require knowing any target language — it requires knowing that *a* target language/locale will eventually exist and not architecturally foreclosing it.
- **Localization (l10n)** — content work. You *supply* the actual translated strings, region-correct formats, and culturally-appropriate assets for one specific locale. l10n is done per-locale, repeatedly, often by translators or a translation vendor, and it depends entirely on i18n having been done correctly first — you cannot localize into a locale that the code can't represent.

The relationship is asymmetric and one-directional: **good i18n makes l10n possible; l10n cannot fix bad i18n.** If a date is hardcoded as `"March 3, 2026"` in application logic, no translator, no matter how skilled, can turn that into a correct `3 mars 2026` or `2026年3月3日` — the string isn't parameterized, the underlying date value isn't preserved, there's nothing to localize. This is why i18n has to happen before l10n even for a product that will only ever ship in one locale at launch: retrofitting i18n into code written without it is a rewrite, not a translation pass.

The numeral convention reflects this: **i18n** = i + 18 letters + n ("internationalization" has 20 letters, 18 between the i and the n). **l10n** = l + 10 letters + n ("localization" has 12 letters, 10 between the l and the n). Trivial to remember once you've counted it, and useful because both words get typed constantly in tickets and PR titles.

> **Common misconception:** "We'll internationalize when we localize for our second market." This treats i18n as a per-locale task like l10n. It isn't — i18n is a one-time architectural property (externalized strings, non-hardcoded formatting, UTF-8 everywhere, locale-aware code paths) that, once built, supports *any number* of locales at near-zero marginal engineering cost. Localizing for market #2 without ever having done i18n means paying the full rewrite cost that should have been paid once, up front — and paying it again, worse, for market #3.

### Where this fits in the guide

Every later lesson in this ladder assumes the two ideas from this lesson are already true of your codebase:

| Later lesson | Depends on this lesson's idea |
|---|---|
| Message catalogs & extraction (L2) | Strings are stored as clean UTF-8 text keyed by ID — corrupted or hardcoded text can't be extracted or catalog-driven |
| Pluralization & ICU (L4) | The plural rule is selected *by locale*, not by "language" — `en` and `pt-BR` differ from languages with more plural categories |
| Dates, numbers, currency (L6) | Formatting is a *function of locale*, using BCP 47 tags as the input to `Intl`/CLDR-backed APIs |
| Timezone display (L7) | Locale (where the *viewer* is) is distinct from timezone (what UTC offset applies) — don't conflate them either |
| Translation workflow & fallback (L9) | Fallback chains walk from specific locale (`pt-BR`) to general (`pt`) to default — only meaningful once locale is understood as a structured tag, not a flat string |

## The workflow (copy this)

A pragmatic checklist to run once, at the start of any project (or as an audit on an existing one), to make sure the foundation is sound before any translation work begins:

1. **Pick UTF-8 everywhere, and verify each boundary explicitly.** Don't assume — check the HTTP response header, the HTML meta tag, the database connection charset, the database column/table charset, and the file encoding your editor/CI use to save source and data files. For MySQL/MariaDB specifically, confirm you're on `utf8mb4`, not the legacy `utf8` alias.
2. **Write one round-trip test with real multi-script text.** Take a string that includes accented Latin (é, ñ), CJK characters, an RTL script sample (Arabic or Hebrew), and at least one emoji with a modifier (e.g. 👍🏽). Send it through your full pipeline — form submit → API → database → API → render — and assert the output is byte-for-byte identical to the input. This single test catches most encoding-boundary bugs immediately, and it doesn't require any i18n infrastructure to exist yet.
3. **Never treat `.length` or naive substring/truncation as character-safe.** If you must truncate or measure user-facing text, use a library or platform API aware of grapheme clusters rather than raw code units — or, more simply, avoid truncating at an arbitrary character count at all when you can.
4. **Standardize on BCP 47 tags for locale, not a bespoke "language" enum.** Wherever the codebase currently has a "language" field with values like `english`, `spanish` — flag it. It should be a locale tag (`en-US`, `es-MX`) supplied by (in priority order) an explicit user preference, then the `Accept-Language` header / platform locale API, then a documented default.
5. **Audit for locale/language conflation in existing code.** Grep for places that branch on language ("if lang == 'en'") when what's actually needed is region-specific formatting — those are latent bugs waiting for your first `en-GB` or `pt-PT` user.
6. **Confirm the i18n/l10n ownership split is understood by the team, not just the engineers.** i18n is engineering backlog work, scoped and estimated like any other capability. l10n is content/vendor work that happens per-locale and can be paused, resumed, or partially completed without touching code — if a PM is estimating "add French" as a code change, that's a sign i18n wasn't actually finished.

## Produce the artifact

Write a one-page **i18n Foundation Audit** for your current (or a hypothetical) project. It should contain:

1. **Encoding chain diagram or table** — list every hop text travels through (client input → transport → app → storage → app → render) and the confirmed encoding at each hop. Mark any hop you couldn't verify as `UNKNOWN` — that's your action item list, not a thing to guess at.
2. **The multi-script round-trip test result** — did the test in step 2 above pass? If you don't have this test yet, writing it is the artifact's most valuable line item.
3. **Locale tag inventory** — every place in the system that currently stores or branches on "language," rewritten as what BCP 47 locale tag it should actually be, with the source of truth for where that tag comes from (user setting, header, default).
4. **One paragraph, in your own words**, distinguishing what your team's i18n backlog looks like (one-time, engineering-owned) versus what your l10n backlog looks like (recurring, per-locale, content-owned) for this specific product.

This artifact becomes the reference point for L2 (message catalogs) — you can't externalize strings sensibly into a catalog until you know which locale tags that catalog needs to key against.

## Pitfalls

- **Treating "UTF-8 on the frontend" as sufficient.** The most common gap is a browser correctly sending UTF-8 while a database connection or an intermediate service defaults to Latin-1 or a legacy code page. Encoding has to be verified at *every* hop, not just the one you can see in dev tools.
- **Confusing "locale" with "country."** A country can contain multiple locales (Canada has `en-CA` and `fr-CA`; Switzerland has four). A locale isn't strictly a country either — a diaspora community may prefer a locale variant tied to their heritage region while living elsewhere. BCP 47's region subtag is a strong signal, not a guarantee of physical location.
- **Guessing locale from IP geolocation alone.** IP geolocation tells you roughly where a request originated, not what the user prefers to read. Use it as a low-priority fallback, never as an override of an explicit user setting or a browser `Accept-Language` header.
- **Assuming `Accept-Language` is reliably set or well-formed.** It's a good default signal but is sometimes missing, spoofed by corporate proxies, or lists locales your product doesn't support — always have a documented, deterministic default at the end of the fallback chain (covered in depth in L9).
- **Truncating strings by raw length for storage limits or UI ellipsis.** As covered above, this can split a grapheme cluster and corrupt a character. If a limit is truly needed, measure and truncate at a grapheme-aware boundary, or better, avoid hard truncation of user-authored text entirely.
- **Assuming English is "no locale" or a neutral default.** English is a locale like any other (usually `en-US` by convention, but not universally) — it has its own date order, currency symbol, and pluralization rule. Code that formats dates "the normal way" without going through a locale-aware path is not neutral, it's silently `en-US`-only.
- **Deferring i18n because "we're not translating yet."** As established above, i18n is architecture; l10n is content. The cost of skipping i18n doesn't disappear when you skip translation — it just gets paid later, as a rewrite, at a worse time.

## Terms used

- **Code point** — a single number assigned to a character by the Unicode standard (e.g. `U+00E9`).
- **Encoding** — the rulebook mapping code points to bytes for storage/transmission (e.g. UTF-8, Latin-1, UTF-16).
- **UTF-8** — the dominant variable-width Unicode encoding, ASCII-backward-compatible, the de facto standard for text interchange on the web.
- **Mojibake** — visibly garbled text caused by decoding bytes with the wrong encoding at some point in the pipeline.
- **Grapheme cluster** — one or more Unicode code points that a user perceives as a single visual character (e.g. an emoji plus a skin-tone modifier).
- **Locale** — a language plus regional/cultural conventions (and optionally script, calendar, currency preference), identified by a BCP 47 tag.
- **BCP 47** — the IETF standard format for locale/language tags, structured as `language[-Script][-REGION][-variant]`.
- **Internationalization (i18n)** — the engineering work of building software capable of operating correctly in any locale, done once.
- **Localization (l10n)** — the content work of supplying translated strings and locale-specific conventions for one specific locale, done repeatedly.
- **`Accept-Language`** — the HTTP header a browser sends indicating the user's preferred language/locale order; a useful signal, not a guaranteed-correct source of truth.

## Going deeper

- The Unicode Consortium's own site (unicode.org) is the primary source for the standard itself, including the Unicode glossary — useful for precise definitions of "code point," "grapheme cluster," and related terms if you want the formal wording rather than this lesson's plain-English gloss.
- CLDR (the Unicode Common Locale Data Repository) is the dataset that platform `Intl`-style APIs draw on for locale-specific formatting — it's introduced properly in L6, but worth knowing it exists and is the same underlying data source most mature i18n libraries wrap.
- IETF BCP 47 is the actual specification for locale/language tags; if you ever need to parse or validate a tag rigorously (versus just recognizing common examples like `pt-BR`), that's the normative reference.
- If your stack is JavaScript, be aware that `String.prototype.length` counts UTF-16 code units, not code points or grapheme clusters — this is a frequent source of "why did this string get cut in half" bugs and is worth confirming for whatever language/runtime you're actually using, since the unit `.length` counts in varies by platform.

## Check yourself

<details>
<summary>Answers</summary>

1. **What's the difference between Unicode and UTF-8, and why does calling something "just a Unicode problem" undersell the bug?**
   Unicode is the character *set* (numbers assigned to characters); UTF-8 is one *encoding* (a way of mapping those numbers to bytes). A mojibake bug is specifically an *encoding mismatch* at some boundary in the pipeline — calling it "a Unicode problem" is vague; the actionable fix is finding which hop assumed the wrong encoding.

2. **A teammate says "we support English, so we don't need to worry about locale yet." What's wrong with that statement?**
   English is a locale like any other — `en-US` and `en-GB` disagree on date order, currency, and spelling. "English" names a language, not a locale, and even single-language products need locale-aware formatting the moment they have users in more than one region.

3. **Why can't a translator fix a hardcoded string like `"Welcome, " + userName + "!"` no matter how good their translation is?**
   Because the sentence structure itself is baked into code as concatenation, not as a parameterized template in a catalog — there's nothing for the translator to reorder or adapt to a different grammar. This is an i18n (architecture) gap, not an l10n (content) gap; l10n can't retroactively fix it.

4. **What's the practical risk of truncating a user-facing string at a fixed character count using `.length`?**
   Some visually-single characters (emoji with modifiers, accented characters formed from combining marks) are made of multiple code points or code units. A naive length-based cut can split one of these grapheme clusters in half, corrupting the character or producing a broken glyph — independent of any language/translation concern.

5. **Why is "good i18n makes l10n possible, but l10n can't fix bad i18n" true in practice, not just in theory?**
   i18n is architectural: externalized strings, locale-aware formatting, encoding integrity. l10n is supplying content into that architecture. If the architecture doesn't parameterize a value (a date, a plural, a name), there's no slot for a translator to fill correctly — the only fix is engineering work (a rewrite of that code path), which is exactly the i18n work that should have happened first.

</details>

## TL;DR

- Text is bytes; every hop in your pipeline (client, transport, app, database, files) must agree on UTF-8, or you get mojibake — verify this explicitly, don't assume it.
- Unicode is the character catalog (code points); UTF-8 is the dominant encoding that turns code points into bytes; a grapheme cluster is what a user perceives as "one character" and may be multiple code points.
- Don't truncate or measure user-facing text by raw `.length`/code-unit count — it can split a grapheme cluster and corrupt characters.
- A **locale** is a who-and-where (language + region, + optional script/variant), identified by a **BCP 47** tag like `pt-BR` or `zh-Hant-TW` — not a synonym for "language."
- Same language, different locale, different correct output: date order, currency symbol, spelling, and more all vary by locale even within one language.
- **i18n** (internationalization) is engineering work done once: build the capability to operate in any locale.
- **l10n** (localization) is content work done per-locale, repeatedly: supply the actual translated strings and regional conventions.
- Good i18n makes l10n possible; l10n cannot fix bad i18n — retrofitting i18n later is a rewrite, not a translation pass.
- English is a locale too (commonly `en-US`), not a neutral default — code that isn't locale-aware is silently locked to one locale's conventions.
- Run a multi-script round-trip test (accented Latin + CJK + RTL + emoji-with-modifier) through your whole pipeline before building any translation feature on top of a shaky foundation.
