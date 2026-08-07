# Internationalization & Localization — The Complete Mini-Course

This is a standalone, ten-part course covering the full climb from "our text doesn't corrupt" to "our organization can't accidentally ship English-only UI." It's meant to be read start to finish, or dropped into a voice conversation and quizzed on part by part — every part is self-contained enough to discuss on its own, but they build on each other in the order given, because that's the order the assumptions actually get layered in real software.

The whole subject in one sentence: **software written for one language quietly encodes a hundred assumptions** — about word order, about how plurals work, about which way text flows, about what "3/4/25" means, about when "today" starts — and internationalization is the discipline of pulling those assumptions out of the code so a translator, or a formatting library, can supply the right answer per place without an engineer touching the source again.

Two words get used constantly and are easy to blur, so nail them down now. **Internationalization (i18n)** — the "18" counts the letters between the "i" and the "n" in "internationalization" — is *engineering* work: building the capability for software to run correctly in any locale. You do it once. **Localization (l10n)** — 10 letters between "l" and "n" in "localization" — is *content* work: supplying the actual translations and regional conventions for one specific place. You do it repeatedly, once per market, and it should be cheap and boring if the i18n underneath it was done right. The relationship only runs one direction: good i18n makes l10n possible; no amount of l10n effort can fix bad i18n. If a date is hardcoded as the English string `"March 3, 2026"` somewhere in your application logic, there's no translator on earth who can turn that into `3 mars 2026` — the value isn't parameterized, there's nothing to localize. That's why i18n has to happen even for a product that will only ever ship in English at launch, the moment there's any chance a second market ever gets added.

---

## Part 1 — Locale, Unicode & the i18n/l10n Split

**Handle:** A locale is a *who-and-where*, not a language — and before you translate a single word, every byte in the pipe must survive as Unicode.

### The mechanism

Two foundational ideas, usually confused together because they surface at the same time in a bug report, but they're actually independent problems.

**Foundation one: encoding is a data-integrity problem, not an i18n nicety.** A computer only ever stores bytes. To turn bytes back into characters, every layer touching the text — browser, HTTP transport, application server, database driver, the database column itself, the file on disk — has to agree on the *encoding*, the rulebook mapping byte sequences to characters. **Unicode** is the character catalog: a single enormous table assigning every character in (almost) every writing system a unique number called a **code point** — `U+00E9` for "é", `U+1F600` for the grinning-face emoji. Unicode doesn't say how to store those numbers as bytes; that's the job of an *encoding*. **UTF-8** is the encoding that has won: it's backward-compatible with ASCII, it handles every script, and it's the default or required encoding for HTML5, JSON, and essentially every modern API and database.

The classic bug this produces, when it goes wrong, is called **mojibake**: a user types "José," and it comes back as "JosÃ©." Nothing about translation is involved. What happened is that the UTF-8 bytes for "é" — two bytes, `0xC3 0xA9` — got *decoded* somewhere as if they were Latin-1, a single-byte encoding where `0xC3` happens to mean "Ã" and `0xA9` happens to mean "©". The bytes themselves never changed; the *interpretation* flipped at some hop in the pipeline where the encoding assumption didn't match. This is why the practical rule is "UTF-8 everywhere, declared explicitly, at every boundary" — HTML `<meta charset="utf-8">` and matching HTTP headers, a database connection charset *and* column charset both on full UTF-8 (MySQL/MariaDB's legacy `utf8` charset is a trap here — it caps at 3 bytes and silently truncates 4-byte code points like most emoji, so you want `utf8mb4` specifically), and source/data files saved as UTF-8 rather than an OS default code page.

A subtler trap sits one layer down: some things that *look* like one character to a user are actually several code points glued together — an emoji plus a skin-tone modifier, an accented letter built from a base letter plus a combining mark, a flag made of two "regional indicator" code points. This bundle is called a **grapheme cluster** — what a user perceives as one character. Naive string-length or truncation logic that counts raw code points (or, in JavaScript's case, UTF-16 code units, which is what `.length` actually counts) can slice a grapheme cluster in half and corrupt it. You don't need to master the grapheme-cluster algorithms; you need to know never to truncate user-facing text at an arbitrary character count without a grapheme-aware library, because "just cut it at 100 characters" is a landmine.

**Foundation two: a locale is not a language.** A **language** is what's spoken — English, Portuguese, Chinese. A **locale** is a language *plus* a bundle of regional and cultural conventions, identified by a standard tag format called **BCP 47**: `language[-Script][-REGION][-variant]`. `en-US` and `en-GB` are the same language but disagree on date order (MM/DD vs DD/MM), currency symbol placement, and spelling ("color" vs "colour"). `pt-BR` and `pt-PT` disagree on vocabulary and some grammar. `zh-Hans-CN` (Simplified script, mainland China) and `zh-Hant-TW` (Traditional script, Taiwan) are "the same language" in a loose sense but use different characters entirely. "We support English" is therefore not a well-formed requirement — it doesn't tell you whether to render `12/31/2026` or `31/12/2026`. Every later concept in this course — which translation to show, which plural rule applies, how to format a number, which way text flows — is looked up *by locale*, not by language, so collapsing the two is the seed of a huge fraction of the bugs that show up on every later rung.

### Worked example

A support ticket comes in: a Brazilian user's name field shows "JosÃ©" instead of "José" after saving. You trace the pipeline: the browser sends UTF-8 bytes correctly (confirmed in dev tools), the API accepts them fine, but the database connection was configured with a default charset of `latin1`. The database driver decoded the incoming UTF-8 bytes as Latin-1 characters on write, and re-encoded them as UTF-8 on read — corrupting the round-trip exactly once, at exactly that hop. The fix isn't a translation fix; it's flipping the connection charset (and confirming the column charset) to `utf8mb4` and adding a round-trip test with mixed-script text (accented Latin + CJK + an emoji with a modifier) that would have caught this before a real user did.

Separately, that same product has a `language` field on the user's profile with values like `english`, `spanish`. A PM asks to "add English (UK) support." The field can't represent that — it's a language enum, not a locale tag — so the fix is replacing it with a BCP 47 tag (`en-US`, `en-GB`, `es-MX`) sourced from, in priority order, an explicit user setting, then the browser's `Accept-Language` header, then a documented default. This single schema change is what lets every later rung (plural rules, date formats, currency) key correctly off "where is this person, not just what language do they read."

### Self-quiz

1. Why is it wrong to say a mojibake bug is "a Unicode problem"? What's the more precise, more actionable way to describe it?
2. A teammate says "we only ship English, so we don't need to think about locale yet." What's the flaw in that reasoning, using `en-US` vs `en-GB` as the example?
3. Why can't a translator, no matter how skilled, fix a string built as `"Welcome, " + userName + "!"` in code — and what category of gap does that failure represent (i18n or l10n)?

---

## Part 2 — Externalizing Strings: Message Catalogs & Extraction

**Handle:** Text is data, not code — every visible string moves out of the source and into a catalog keyed by a stable ID.

### The mechanism

The single move that converts monolingual code into translatable code is **externalization**. Every human-readable string leaves the source file and moves into a **message catalog** — a data file mapping a stable **message key** to a piece of text. Instead of code that says `"Save changes"` directly, the code says something like `t("editor.save")`, and a runtime lookup fetches the actual text for whatever locale is active. This single change is what unlocks everything: a translator can now open `fr.json`, edit the string next to key `editor.save`, and never touch your codebase — and adding a tenth language means adding a tenth catalog file, not writing a tenth `if` branch.

Catalog *format* varies by ecosystem but the principle is constant. Common choices: flat or nested **JSON** (`{"editor": {"save": "Save changes"}}`), GNU's **gettext** `.po` files (older, widely supported across many languages, uses the source string itself as part of the lookup key in some workflows), and **XLIFF** (XML Localization Interchange File Format — the industry-standard interchange format that translation vendors and translation-management tools speak natively, so it shows up heavily at the workflow rung later in this course). Whichever format, the shape is the same: an ID, and text keyed to it, looked up by locale at runtime.

The counterpart to externalization is **extraction**: automated tooling that walks your source code, finds every call to your translation function (`t(...)`, `i18n.t(...)`, whatever your library's convention is), and produces or updates the catalog automatically. This matters for two reasons. First, it proves completeness — you can run extraction and diff it against the catalog to prove *nothing* is hardcoded, rather than trusting engineers to remember. Second, it removes drift — a key referenced in code but missing from the catalog, or a key sitting unused in the catalog after the code path was deleted, both become mechanically detectable instead of silent rot.

This rung also raises a design question you'll live with for the life of the project: how do you name keys? Two dominant conventions. **Namespaced/structural keys** (`checkout.cart.empty`, `editor.save.button`) describe *where* the string lives in the product, are stable even if the English wording changes, and scale cleanly across a large app — but they're opaque to read in isolation, so tooling and translator context become more important. **Source-string keys** (the key *is* the English text, e.g. `t("Save changes")`) are self-documenting and low-friction for small apps, but they break the moment two different UI locations need the same English wording translated two different ways (a "Post" button vs. the noun "Post" — you'll meet this exact collision again at the gender/context rung), and they churn every key whenever a copywriter tweaks the English. Most production i18n setups at any real scale land on namespaced keys for this reason.

### Worked example

A mid-size React app has grown organically: some strings are in a catalog already, but a code review finds `<button>{"Cancel"}</button>` hardcoded in three different components, plus a toast message built as a plain JS template literal with English words baked in. Running an extraction tool (most JS i18n libraries — `react-intl`, `i18next`, `lingui` — ship one) against the source produces a report: it finds every `t(...)` call and generates a catalog diff, but it can't find the three hardcoded `Cancel` buttons because they never went through `t()` in the first place — extraction can only see what's already externalized, it can't discover what wasn't. The team adds an ESLint rule (`i18next/no-literal-string` or similar) that flags any raw string literal rendered in JSX, which *does* catch the three hardcoded buttons at lint time, closing the gap extraction alone couldn't close. This pairing — extraction tooling to keep the catalog in sync, plus a lint rule to catch strings that never made it into a `t()` call at all — is the standard belt-and-suspenders setup, and it reappears at the governance rung (Part 10) as a CI gate.

### Self-quiz

1. What's the difference between what extraction tooling can catch and what a "no hardcoded string" lint rule can catch — and why do you need both?
2. Give one concrete reason a large app would prefer namespaced keys (`checkout.cart.empty`) over using the English source text as the key.
3. A translator asks to edit a string without touching the codebase. What has to be true about how that string is stored for that request to be possible?

---

## Part 3 — The Concatenation Anti-Pattern & Interpolation

**Handle:** Never build a sentence with `+`; hand the translator one whole message with named holes and let them move the pieces.

### The mechanism

Here's the trap that quietly ruins more translations than any other single mistake: **building a sentence by concatenating translated fragments.** Something like:

```js
t("You have") + " " + count + " " + t("new messages")
```

This looks completely harmless in English, and that's exactly the problem — it *works* in English because it hardcodes English word order and English grammar directly into the shape of the code. Other languages put the number somewhere else in the sentence, put the verb at the end, need the noun's form to change based on the number, or need the pieces reordered entirely — and the translator, handed three disconnected fragments ("You have", the number, "new messages") with no visibility into how they get glued together, cannot fix any of it, because the order is welded into your `+` operators, not into anything they can edit. This is the exact mechanism behind the `"Welcome, " + userName + "!"` example from Part 1 — it's the same bug, generalized.

The rule that fixes it is absolute and simple to state: **one message equals one complete sentence, translated as a single unit.** The correct tool for the variable part is **interpolation**: instead of assembling fragments, you write the message as one whole template containing **named placeholders**. In code: `t("inbox.unread", { count })`. In the catalog: `"You have {count} new messages"`. The translator receives the entire sentence, sees exactly where `{count}` sits, and is free to move it anywhere their language's grammar demands — including changing the verb, the article, or the surrounding words to agree with it.

Two details matter about the placeholders themselves. First, they must be **named**, not positional (`{count}` and `{name}`, not `%1` and `%2`) — a translator staring at a bare `%1` has no idea what value fills it, while `{count}` is self-documenting even without extra context. Second, named placeholders let a translator *reorder* them freely: `"{name} sent you {count} messages"` in English can become a translation that puts `{count}` before `{name}` if the target grammar wants that, because the placeholder is a semantic hole, not a fixed position in a sequence.

This rung is as much a mindset shift as a technique. Once it clicks, you stop thinking of UI text as "assembling a string" and start thinking of it as "writing a message with holes that the localizer fills in and rearranges." Every richer mechanism later in this course — plural branches, gender branches, date formatting — is just a fancier kind of hole inside the same whole-message template. Nothing above this rung ever goes back to concatenation; it just adds more sophisticated things that can live inside `{}`.

### Worked example

A notification feature originally reads:

```js
const msg = t("Hey") + " " + user.name + ", " + t("your order") + " #" + order.id + " " + t("has shipped");
```

This is four separate translated fragments stitched with commas and a raw `#`. Rewritten as one message with named holes:

```
// catalog/en.json
"order.shipped": "Hey {userName}, your order #{orderId} has shipped"

// code
t("order.shipped", { userName: user.name, orderId: order.id })
```

Now a German translation can restructure the whole sentence around its own grammar — verb placement, capitalization rules for nouns, whatever German needs — while `{userName}` and `{orderId}` stay exactly where the translator decides to put them, still correctly filled at runtime. The English source string is also now something a copywriter can review and revise as one coherent sentence instead of four scattered fragments spread across the codebase.

### Self-quiz

1. Why does `t("You have") + count + t("items")` work in English but break for most other languages — what specifically does the `+` operator bake in that shouldn't be baked in?
2. Why are named placeholders (`{count}`) preferable to positional ones (`%1`), for a translator who has never seen your codebase?
3. If plurals, gender, and dates are all "richer kinds of holes" inside the same interpolation mechanism, what does that tell you about the underlying skill you're actually building at this rung?

---

## Part 4 — Pluralization & ICU MessageFormat

**Handle:** How many plural forms a sentence has is a fact about the *language*, so it lives in the message (ICU `plural`), never in your `if`.

### The mechanism

You already know the bug, even if you've never named it:

```js
`${count} item${count !== 1 ? 's' : ''}`
```

This works — but it works for exactly one language's plural system, and English happens to have the simplest one on Earth: two forms, split cleanly at the number 1. The moment this pattern reaches a translator working in Polish, Arabic, or Russian, the `!== 1` check is simply a lie about how their language works.

The reframe this rung is built on: **pluralization is not a UI feature you implement — it's a grammatical fact you look up.** Every language has a fixed, enumerable set of **plural categories**, and which category a given number falls into is determined by rules that are already documented and standardized, not something a developer invents. The shared, versioned dataset that holds these rules is the **Unicode CLDR** (Common Locale Data Repository) — the same dataset that browsers, phones, and every serious i18n library draw from for dates, currency, and RTL flags too; it recurs constantly throughout this course. CLDR defines up to six plural categories: `zero`, `one`, `two`, `few`, `many`, `other`. Critically, the category *names* are mnemonic labels, not descriptions — `few` doesn't mean "a small number" in any language-independent sense; it's an opaque bucket whose actual numeric boundaries are fixed per language and often don't match English intuition at all. English uses only `one` (the number 1) and `other` (everything else, including 0 and 2.5). Polish uses `one`, `few`, `many`, `other` — with `few` covering 2 through 4, `many` covering 5 through 21, and then the pattern *repeating* (22-24 are `few` again). There is no ternary, and no hand-written if-else chain, that expresses that correctly — not because it's technically hard to code, but because it's not the developer's information to encode. It's linguistic data, and it belongs in CLDR, consulted at runtime, never guessed at in application code.

The syntax that carries this into your catalog is **ICU MessageFormat**, the de facto standard for messages that branch. A plural entry looks like this:

```
{count, plural,
  one {# item}
  other {# items}
}
```

`count` is the placeholder variable being tested (same named-placeholder mechanism as Part 3). `plural` tells the formatter "branch using this locale's CLDR plural rules for this number." `one {...}` and `other {...}` are literal blocks — one per category *the current locale actually needs*; English needs exactly two, but the Polish catalog entry for the identical key needs four branches, because Polish structurally requires more of them:

```
{count, plural,
  one {# element}
  few {# elementy}
  many {# elementów}
  other {# elementu}
}
```

Same key, same placeholder, structurally different template — because the *language*, not the developer, decides how many branches exist. `#` inside a branch is shorthand for the formatted number itself, so you never re-interpolate `count` by hand (doing so both risks drift from the number actually tested and bypasses number formatting like thousands separators, which is covered properly in Part 6). Your application code never knows or cares how many branches a given locale's entry has — it hands the formatter a locale and a count, and gets back the correct string; in JavaScript this resolution runs on `Intl.PluralRules` under the hood, but you almost never call that API directly — your i18n library's `t()`/`plural()` wraps it.

One category is worth flagging on its own: `other` is *mandatory* in every CLDR locale — it's the guaranteed fallback for any number that falls outside a language's more specific categories, and for locales you haven't fully translated yet. And `zero` is commonly misunderstood: it's a *grammatical* form some languages (Arabic, Latvian) use for the literal number 0 within a sentence — it is not a hook for "no items, show an empty state." Empty-state copy is a separate string, driven by product logic, not by CLDR.

### Worked example

A notifications feature needs "N unread messages." Source (English) catalog entry:

```
"notifications.unread": "{count, plural, one {# unread message} other {# unread messages}}"
```

Application code calls the formatter identically regardless of locale:

```
formatMessage('notifications.unread', { count: unreadCount }, currentLocale)
```

For `en`, count 1 → `"1 unread message"`; count 5 → `"5 unread messages"`. Once translated into Polish, the same key gains `few` and `many` branches the English source never had:

```
"notifications.unread": "{count, plural, one {# nieprzeczytana wiadomość} few {# nieprzeczytane wiadomości} many {# nieprzeczytanych wiadomości} other {# nieprzeczytanej wiadomości}}"
```

For `pl`, count 2 resolves to `few` → `"2 nieprzeczytane wiadomości"`; count 5 resolves to `many` → `"5 nieprzeczytanych wiadomości"`. Notice the developer wrote the formatter call exactly once and never touched it again — every branch, in every language, lives entirely inside the catalog.

### Self-quiz

1. Why is "Polish `few` means a small number" a wrong mental model, even though it's a natural guess from the English word "few"?
2. What is the one plural category every CLDR locale is guaranteed to define, and what does the formatter do with it when no more specific category matches?
3. A teammate argues "we only ship English, so we don't need to worry about `few`/`many` branches in our catalog structure." What breaks the day the product localizes into Russian, and whose fault is it — the translator's or the original catalog design's?

---

## Part 5 — Gender, Context & select

**Handle:** English collapses distinctions other languages need — so pass the branching variable (ICU `select`) and never make a translator guess what a lonely word means.

### The mechanism

Two separate problems live at this rung, both stemming from the same root cause: English hides distinctions that most other languages are grammatically forced to make explicit.

**Problem one: grammatical gender and agreement.** "Welcome, {name}" might need a masculine or feminine form of "welcome" depending on the named person's gender; "{name} shared a photo" might need the verb itself to inflect based on the sharer's gender. English shrugs — "welcome" and "shared" don't change. French, Spanish, Russian, Hebrew, and Arabic do not get to shrug; their grammar requires agreement. ICU MessageFormat's answer is the **`select`** construct, structurally a sibling of `plural` from Part 4 but branching on an arbitrary category instead of a number:

```
{gender, select,
  female {She updated the document}
  male {He updated the document}
  other {They updated the document}
}
```

Two disciplines are non-negotiable here. First, **you must supply the branching data** — the code has to pass an actual `gender` value in, sourced from wherever your product legitimately knows it (a user profile field, never guessed from a name). Second, **an inclusive `other` branch is mandatory**, both because some users won't have a specified gender and because forcing a binary choice on every message is itself a design failure for many products; `other` should read naturally, not as a degraded fallback — "They updated the document" is a perfectly normal English sentence, not an error state.

**Problem two: context and disambiguation.** The identical English source string can mean genuinely different things depending on where it appears: "Post" the button people click vs. "Post" the noun referring to a blog entry; "May" the month vs. "may" the verb of permission; "Open" a state descriptor vs. "Open" a command. A translator staring at the bare word "Post" in a catalog file has no way to know which meaning applies — and in most other languages, those two meanings translate to *completely different words*, so guessing wrong isn't a stylistic nitpick, it's a wrong translation shipped to production. Two mechanisms fix this, and you need both. The structural fix is **distinct keys per meaning** — never collapse two different meanings onto one key just because the English text happens to be identical (`post.action.button` vs. `post.noun.label`, not one shared `"Post"` key doing double duty). The informational fix is **translator context**: comments and message descriptions extracted alongside the string ("this is a button label triggering the publish action," "this is the noun for a single blog entry in a list"), plus screenshots or in-context translation tools that let a translator see *where and how* the string actually renders before they commit to a word.

This rung is where "translator" stops being an abstract downstream step and becomes a real, non-omniscient collaborator you're designing *for*. Every earlier rung assumed the translator had enough information to do their job correctly; this rung is where you actively verify that assumption instead of just hoping it holds.

### Worked example

A social feed feature has two uses of the English word "Follow": a button (`"Follow"` as an imperative verb, click to start following someone) and a status label (`"Follow"` — no wait, actually the status uses "Following," so this pair doesn't collide) — a cleaner real collision: "Like" the button (verb, imperative, "tap to like this") vs. "Likes" the count label (noun, "42 Likes"). If both are extracted under a shared key `t("like")` because the source text overlaps, a French translator has no way to know one needs `"J'aime"` (the idiomatic verb-phrase button label) and the other needs `"J'aime"` used as a noun count differently pluralized (`"42 mentions J'aime"`). Splitting into `social.button.like` (with a translator comment: "button label, imperative, appears on a post card, triggers the like action") and `social.count.likes` (with comment: "count label showing total likes, e.g. '42 Likes', uses plural rules from Part 4") gives the translator everything needed to produce two correct, distinct translations instead of one guessed compromise.

For the gender case: a "shared a photo" activity-feed message is rewritten from a flat `"{name} shared a photo"` to:

```
"{name} {gender, select, female {shared} male {shared} other {shared}} a photo"
```

In English this looks pointless — all three branches read identically, because English doesn't inflect "shared" by gender. But the *structure* now exists for a Spanish translation to write `compartió` unchanged (Spanish doesn't inflect this particular verb by subject gender either, as it happens) while a different message elsewhere in the same app — one that *does* need gendered agreement in Spanish, like an adjective describing the user — has the branching data available to use.

### Self-quiz

1. Why is providing an `other` branch in a `select` gender construct not just a technical requirement but also a product-design necessity?
2. Two UI strings both read "Open" in English — one is a button, one is a status badge. What two things does a translator need in order to translate them correctly, and which one is structural vs. informational?
3. Why can't a translator infer a string's intended meaning just by reading the English word in isolation, even when it seems obvious to the developer who wrote it?

---

## Part 6 — Locale-Aware Dates, Numbers & Currency

**Handle:** A number, date, or price is a machine value stored raw and formatted only at the edge — by CLDR/`Intl`, for the user's locale, never by your string code.

### The mechanism

Text isn't the only thing that varies by locale — every *formatted value* does too, and the failure mode is structurally identical to the concatenation anti-pattern from Part 3: baking one locale's conventions directly into code. `1,234.56` in the US is `1.234,56` in Germany and `1 234,56` in France (different decimal separators, different grouping separators, even different grouping characters). `03/04/2025` reads as March 4th to an American and as April 3rd to almost everyone else on Earth — the same digit sequence is a genuinely different date depending on locale, not just a different display. `$1,000` needs the right symbol, the right position (before or after the number — locale-dependent), and the right decimal conventions for the specific currency, which don't uniformly follow the surrounding locale's number formatting (the Japanese yen has no minor unit at all; most currencies have two decimal digits; a few have three).

Hand-rolling any of this — string manipulation, a fixed `MM/DD/YYYY` format string, manually inserting a `$` — is the numeric equivalent of concatenating translated fragments. It works for exactly one locale and silently breaks for every other one, and worse, it often breaks *silently correctly-looking*: `03/04/2025` isn't an error message or a garbled string, it's a plausible-looking wrong date that a user might act on without noticing.

The discipline that fixes this is to **delegate all value formatting to a locale-aware library driven by CLDR** — the same dataset that supplied plural rules in Part 4 also carries number, date, and currency formatting conventions per locale. In the browser and in Node, that's the **`Intl`** family of APIs: `Intl.NumberFormat`, `Intl.DateTimeFormat`, `Intl.RelativeTimeFormat` ("3 days ago" / "in 2 hours," itself locale-and-grammar-sensitive), `Intl.ListFormat` ("Alice, Bob, and Carol" vs. the Oxford-comma-less or differently-conjoined equivalents elsewhere). Every serious platform has an equivalent (ICU underlies most of them directly). You pass the locale and a description of *what you want* — a currency amount in USD, a medium-length date, a percentage — and the library returns a correctly formatted string for that place: separators, symbols, digit shapes (some locales use non-Western digit glyphs), calendar quirks, all handled by data you didn't have to encode.

Two rules anchor this rung and both generalize a rule you've already seen. **Format at the edge**: store canonical machine values — a `number`, an ISO-8601 date string or timestamp, a currency amount as a number plus a separate currency-code field — and format *only* for display, as late as possible, using the viewer's locale at render time. This is the same "store the neutral value, apply the locale-specific presentation only when rendering" pattern as message catalogs storing keys instead of pre-rendered English. **Never parse a formatted string back** as if its format were fixed — a value that was displayed as `"3/4/2025"` for one user cannot be safely re-parsed assuming that order, because the same digits mean something different for a different locale; if you need the value again, you should already have the canonical form stored, not be reverse-engineering it from a rendering.

Currency deserves one extra warning beyond ordinary number formatting: **amount and currency code are both data you must carry together**, and formatting only ever chooses the *presentation* — it never performs conversion. `Intl.NumberFormat` with a `currency` style will render `1000` as `"$1,000.00"` or `"1.000,00 $"` correctly depending on locale, but it has no idea whether `1000` means US dollars or Japanese yen unless you also pass the currency code — and it will never convert USD to EUR for you; that's an entirely separate exchange-rate concern your business logic owns.

### Worked example

An expense-report feature originally formats a total like this:

```js
const formatted = "$" + amount.toFixed(2).replace(/\B(?=(\d{3})+(?!\d))/g, ",");
```

This hardcodes the dollar sign, hardcodes the position (prefix), hardcodes comma grouping, and hardcodes two decimal digits — four separate locale assumptions welded into one regex. Rewritten:

```js
new Intl.NumberFormat(userLocale, { style: 'currency', currency: expenseCurrencyCode }).format(amount)
```

For `userLocale = 'en-US'`, `currency = 'USD'`, `amount = 1000` → `"$1,000.00"`. For `userLocale = 'de-DE'`, same amount and currency → `"1.000,00 $"` (note: still USD, just formatted with German grouping/decimal conventions and symbol placement — this is the amount/currency-vs-formatting distinction in action; converting the *value* to euros would be a completely separate step). For `userLocale = 'ja-JP'`, `currency = 'JPY'`, `amount = 1000` → `"¥1,000"` (no decimal digits — the formatter already knows yen has no minor unit; the original hand-rolled code would have wrongly forced `.00` onto it).

### Self-quiz

1. Why is `"03/04/2025"` a more dangerous bug than a garbled string or an error message?
2. What's the difference between "amount" and "currency" as data, and why must `Intl.NumberFormat` be given both to render a price correctly?
3. What specifically goes wrong if you store a value as an already-formatted string (`"$1,000.00"`) instead of a canonical number plus currency code — think about what a later screen, in a different locale, would need to do with it.

---

## Part 7 — Timezone-Correct Time Display

**Handle:** Store the instant in UTC, render it in the viewer's IANA zone — because "what day is it" is a question only a location can answer.

### The mechanism

Dates and times earn their own rung because they hide the nastiest bug category in this whole discipline: a bare timestamp is meaningless without knowing what **time zone** it's being interpreted in, and the *same instant* is a different wall-clock time — and sometimes a different *calendar day entirely* — depending on where the viewer stands. This is a different problem from Part 6's formatting concern; formatting decides how a date *looks*, timezone decides which *moment* a stored value even refers to.

The load-bearing rule is: **store in UTC, display in the user's zone.** Persist an unambiguous instant — UTC, or ISO-8601 with an explicit offset — and convert to the viewer's specific **IANA time zone** identifier (`America/New_York`, `Asia/Kolkata`, `Europe/Berlin` — never a bare offset like `UTC-5`) only at the moment you render it. If instead you store a "naive" local time with no zone attached (just `"2026-03-04 14:30"` and an implicit assumption about whose clock that is), you have permanently thrown away the information needed to ever display that moment correctly to anyone else, or even correctly to the same person after they travel.

Three complications separate a working implementation from a broken one, and each is where seniority actually shows up in code review.

**Daylight Saving Time** means a zone's UTC offset isn't constant through the year — and it isn't even constant across years, because the rules themselves are set by political decree and change periodically (a country can abolish or adopt DST, or shift its transition dates, with real-world notice periods measured in months). This is exactly why you use the maintained **IANA time zone database** (the "tz database," updated multiple times a year to track real-world political changes) rather than hardcoding an offset — `America/New_York` correctly resolves to UTC-5 in January and UTC-4 in July, and continues resolving correctly after the next DST rule change without a code deploy, because the database updates independently of your application logic.

**"What day is it" is a zone-relative question, not an absolute one.** A report that buckets events "by day" — daily active users, a due-today filter, a "created this week" query — gives genuinely different, both-correct answers for a user in Los Angeles and a user in Tokyo, because midnight happens at different UTC instants for each of them. There is no locale-independent answer to "is this due today"; the question only has an answer once you fix *whose* today you're asking about.

**Offsets aren't always whole hours.** India is UTC+5:30, Nepal is UTC+5:45 — code that assumes offsets are always round hours (common in hand-rolled date math) will silently produce wrong times for a meaningful fraction of the world's population.

A final distinction, subtle but essential: an **absolute instant** (a log timestamp, "this payment was captured at exactly this moment" — the same instant for everyone, everywhere) is a fundamentally different kind of value from a **floating local time** ("the daily standup is at 9:00 AM," meaning 9am wherever *each attendee* happens to be, not one fixed UTC instant that gets converted per viewer). These two need to be stored and rendered with opposite logic: an absolute instant is stored once in UTC and converted per-viewer at render time; a floating local time is stored as a wall-clock time with no fixed UTC equivalent at all, and is *re-anchored* to each viewer's own current zone at render time — a recurring "9 AM standup" should still say 9 AM to someone who changes time zones, not shift to whatever 9 AM-in-the-original-zone now converts to. Conflating these two is a common, subtle production bug: treating a recurring calendar event as an absolute instant makes it drift to the wrong local hour for travelers; treating a payment timestamp as a floating local time makes financial records ambiguous across zones.

This rung deliberately stays at the *display and storage discipline* level; the deep mechanics of DST edge cases, leap seconds, and calendar arithmetic belong to a dedicated timezone-focused study guide (cross-linked as `time-clocks-timezones` in the parent ladder this course summarizes) — what you need here is the i18n-specific framing: locale tells you *how* to format, timezone tells you *which moment* you're even formatting, and they are independent axes that both have to be right.

### Worked example

A support dashboard shows "Ticket opened: 2026-03-04 14:30." A customer in Tokyo and a support agent in Chicago both look at the same ticket and both see this exact string — because it was stored as a naive local time with no zone information, inheriting whatever server timezone happened to write it. The Tokyo customer reads it as their own local 2:30 PM; it was actually captured at 2:30 PM Chicago time, which is 4:30 AM the next calendar day in Tokyo. Neither party can tell there's a problem because the string looks complete and plausible to both of them.

The fix: store the instant as UTC (`2026-03-04T20:30:00Z`, assuming the Chicago capture happened during CDT, UTC-5 — the point standing regardless is that the stored value carries an explicit, unambiguous UTC anchor). At render time, the dashboard converts that UTC instant into each viewer's own IANA zone: the Chicago agent sees "2:30 PM CDT," the Tokyo customer sees "4:30 AM JST (next day)" — both correct, both derived from one shared, unambiguous stored instant, with the *day* itself correctly differing between them because it genuinely is a different calendar day in each place at that moment.

### Self-quiz

1. Why does storing "2026-03-04 14:30" with no timezone attached make it impossible to *ever* correctly recover the right moment, even if you later find out which server wrote it?
2. Why is a hardcoded `UTC-5` offset a worse choice than an IANA zone identifier like `America/Chicago`, specifically with respect to DST and future political rule changes?
3. A recurring "9 AM daily standup" and a "payment captured at" timestamp both involve a time. Why do they need to be stored and rendered with genuinely opposite logic?

---

## Part 8 — RTL & Bidirectional Layout

**Handle:** Direction is a property of the locale, not your CSS — write to *start/end*, flip one `dir`, and let the layout mirror instead of hardcoding "left."

### The mechanism

Arabic, Hebrew, Persian, and Urdu are written **right-to-left**, and supporting them is not fundamentally a translation task — it's a *layout* task, and most codebases fail it because direction gets hardcoded into CSS from day one. In an RTL locale, the entire interface needs to **mirror**: text aligns right, the reading order reverses, a "back" navigation chevron points right instead of left, a progress bar fills leftward, a checkbox sits to the right of its label instead of the left, and any padding or margin that was conceptually "on the left" needs to become "on the start" — a direction-relative concept, not a fixed physical side.

Three distinct mechanisms cooperate here, at three different scopes, and most RTL bugs come from conflating them.

**Document/element direction — the `dir` attribute.** This is a coarse, structural switch: setting `dir="rtl"` on `<html>` (or a locale-specific subtree) flips the browser's default rendering — text alignment defaults to right, block layout mirrors, form controls mirror. It's an HTML attribute rather than pure CSS (there's a CSS `direction` property too, but `dir` is preferred because it also sets the base direction for the bidi algorithm below, which CSS alone doesn't).

**Logical CSS properties.** Historically CSS was written in *physical* terms — `margin-left`, `padding-right`, `text-align: left`. Every one of these is wrong under `dir="rtl"` unless separately overridden. **Logical properties** replace the physical axis with a flow-relative one: `margin-inline-start` instead of `margin-left`, `padding-inline-end` instead of `padding-right`, `text-align: start` instead of `text-align: left`, `inset-inline-start` instead of `left`. Write `margin-inline-start: 16px` once, and it resolves to `margin-left` under `dir="ltr"` and `margin-right` under `dir="rtl"` — automatically, with zero per-locale override files and zero JavaScript flip logic. This is the mechanical core of the entire rung: **write the layout once, in logical terms, and the single `dir` flip does the mirroring for you.**

**The Unicode Bidirectional Algorithm (UBA).** This operates *inside* a single line of text, a different scope from the box-level mirroring above. Real RTL text is rarely pure RTL — an Arabic sentence containing an English product name, a Hebrew string with an embedded phone number. Every character has an implicit bidi class (strongly LTR, strongly RTL, or neutral/weak — digits and punctuation are neutral), and the UBA walks a line and works out which runs need to visually reverse and which stay put, reconciled against the paragraph's base direction (which is exactly what `dir` supplies). You essentially never implement this yourself — the browser's text renderer runs it — but you need to know it exists, because it explains a behavior that looks like a bug and isn't: a number embedded in RTL text stays left-to-right (`2024` never renders as `4202`) while the RTL words around it still flow right-to-left. When the algorithm hits an ambiguous boundary — commonly a dash, colon, or parenthesis next to a number — you get visibly wrong ordering, which is what Unicode's directional-hint characters (LRM, RLM, and the FSI/PDI isolate pair, or the HTML `<bdi>` element) exist to fix by giving the algorithm an explicit steer.

A concept adjacent to but distinct from RTL, which disproportionately gets tangled up with it during testing because both surface as "the translated build looks broken": **text expansion.** German and Finnish strings routinely run 30-40% longer than their English source for equivalent meaning; Arabic headline text often needs *more* horizontal room too, partly because Arabic has no letter-case compression trick equivalent to English all-caps. A button sized with a fixed `width: 60px` to fit "Save" will truncate or overflow once it becomes "Enregistrer" or a longer Arabic phrase — this is a layout-flexibility bug, not a direction bug, and it affects LTR languages just as much as RTL ones, but it gets caught in the same "does the localized build look right" testing pass. The fix mirrors the logical-properties discipline: `min-width` instead of fixed `width`, flexible grid/flex layout instead of fixed columns, and testing against the longest realistic string rather than the English source.

Finally: **not everything should mirror**, and blind "flip everything" scripts create bugs of their own. Navigational chevrons and item ordering follow reading direction and should flip. Media playback controls (play/pause/skip), progress bars and scrubbers, brand logos, and numerals generally should *not* flip — they're grounded in a universal or physical convention (motion, identity, media transport) rather than in reading direction. Apple's Human Interface Guidelines and Google's Material Design both publish explicit mirroring tables; the judgment call is real and worth checking against platform convention rather than a blanket rule.

### Worked example

A toolbar is styled with `margin-left: 16px` on the search bar and `float: right` on the avatar menu, and the team ships `dir="rtl"` for Arabic. The layout does *not* mirror — the search bar keeps its 16px gap on the *physical* left regardless of `dir`, because `margin-left` is a physical property that ignores direction entirely; only `margin-inline-start` would have resolved differently under `rtl`. The fix is a full audit-and-convert pass: grep for `margin-left`, `margin-right`, `padding-left`, `padding-right`, `left:`, `right:`, `text-align: left/right`, `float: left/right`, and convert each hit to its logical equivalent (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`, restructuring floats into flexbox where possible). After the conversion, the identical `dir="rtl"` flip that failed before now correctly mirrors the whole toolbar with no additional per-locale CSS file.

Separately, a checkout page displays a Hebrew confirmation sentence containing a credit-card number and an English payment-provider brand name. The Hebrew words correctly flow right-to-left following the page's base direction; the digits of the card number stay in normal left-to-right order (numerals are a neutral/weak bidi class, rendering LTR regardless of surrounding context); the English brand name also renders left-to-right internally (a strong-LTR run) — but exactly *where* that LTR run sits within the surrounding RTL sentence is what the UBA resolves by looking at the neutral characters (spaces, punctuation) around it. If a dash next to the card number causes the algorithm to misplace it, wrapping the number in `<bdi>` gives an explicit isolation hint rather than fighting the ordering with manual character insertion.

### Self-quiz

1. Why does setting `dir="rtl"` on `<html>` alone fail to fix a page built with `margin-left`/`padding-right` throughout — what's the specific mechanical reason those properties don't respond to `dir`?
2. A button holding "Save" is styled with a fixed `width: 60px`. Once localized, this can break two different ways that look similar in a screenshot but need different fixes. What are they, and why are they actually unrelated bugs?
3. Name one UI element that should mirror in RTL and one that shouldn't, and state the general principle that decides which category an element falls into.

---

## Part 9 — The Translation Workflow, Fallback Locales & Content vs UI Strings

**Handle:** Translation is a supply chain (source → TMS → memory → catalog) with a fallback chain behind it — and UI strings and body content ride *different* pipelines.

### The mechanism

Every rung so far has quietly assumed the translations already exist in the catalog. This rung is both the *pipeline* that actually produces them and the *runtime behavior* that has to survive their gaps.

**The translation workflow, as an actual supply chain.** Developers write source-language strings into the catalog (Part 2's externalization). Extraction tooling pushes new and changed strings to a **TMS** — a translation management system — which is the operational hub translators actually work in. Translators draft target-language strings, aided by two accelerants that matter a lot at any real scale: **translation memory** (a database of previously translated segments that gets fuzzy-matched against new strings, so "Save changes" translated once doesn't get re-translated from scratch every time it reappears in a new feature) and a **glossary/termbase** (an enforced list of how specific product or domain terms must be translated consistently — "workspace," "dashboard," your product's proper nouns — so two different translators, or the same translator six months apart, don't drift into inconsistent terminology). Completed translations flow back into the catalog and ship with the next release. The standard interchange format moving strings in and out of a TMS is **XLIFF** (introduced in Part 2), because it's what most translation vendors and tools speak natively regardless of your app's own catalog format.

Two operational disciplines keep this loop functioning at team scale rather than becoming a bottleneck before every release. **String freeze**: a cutoff point before a release after which source strings stop changing, giving translators a stable target instead of chasing a moving one. **Continuous localization**: instead of a big-bang translation push before every release (which recreates the freeze problem constantly and creates release-blocking dependencies on translator turnaround), strings flow to the TMS continuously as they're written, and translations flow back continuously as they're completed — turning localization from a project-phase into a background process. Both disciplines depend on the same underlying design choice from Part 2: stable keys and good translator context (comments, screenshots) mean less has to be re-negotiated every cycle.

**Fallback locales and locale negotiation.** A user's browser requests `pt-BR`, but your product only ships a generic `pt` catalog — or ships `pt-BR` but is missing one specific key because a translator hasn't gotten to it yet. The system needs a **fallback chain**: `pt-BR` → `pt` → a documented default (usually the source language, `en`). This isn't optional plumbing — without it, a missing key either renders blank (invisible, confusing) or renders the raw key itself (`checkout.cart.empty` shown literally to a user, which is arguably worse because it looks like a bug rather than a gap). A well-built fallback chain degrades gracefully to a *readable* language instead. Adjacent to this is **locale negotiation**: matching a user's `Accept-Language` header (an ordered preference list, e.g. `pt-BR, pt;q=0.8, en;q=0.5`) against the actual set of locales your product ships, and picking the best available match rather than either the first-listed preference blindly or your default blindly.

**Content vs. UI strings — two different pipelines, not one.** Your UI chrome — buttons, labels, error messages, tooltips — is a bounded, enumerable set living in message catalogs, owned by engineering, extracted mechanically, and flowing through the TMS pipeline just described. But **user-generated and editorial content** — CMS articles, product descriptions, help-center pages, user comments — is fundamentally unbounded, changes continuously outside any release cycle, and needs a *different* pipeline entirely: typically a CMS with per-field locale variants, an editorial workflow with human review, and sometimes machine translation as a first draft with human post-editing rather than a message-catalog key at all. This distinction isn't a technicality — trying to force an evolving 2,000-word article into a message-catalog key (versioned with your app releases, extracted like a button label) or, in the other direction, trying to route a UI button label through a CMS built for editorial review, is a recurring architecture mistake. The tell is usually cadence and ownership: if a string changes on an engineering release cycle and is owned by engineering, it's a catalog string; if it changes on an editorial cadence and is owned by content/marketing, it needs the CMS pipeline instead.

### Worked example

A product ships `en`, `es`, and `pt-BR`. A new feature ships a string that, due to a TMS sync delay, hasn't been translated into `pt-BR` yet. A user with browser preference `pt-BR, pt;q=0.8, en;q=0.5` loads the page. Locale negotiation matches `pt-BR` as the best available exact match for the *locale* (not necessarily every key). For the *specific missing key*, the fallback chain kicks in: the app looks for the key in `pt-BR` (not found), falls back to a generic `pt` catalog if one exists (also not found, since the product only ships `pt-BR` specifically, not a generic `pt`), and finally falls back to `en` (found) — the user sees this one string in English inside an otherwise fully Portuguese interface. That's the intended, graceful degradation: one readable but untranslated string, not a blank space and not a raw `feature.newBadge.label` key rendered literally.

Separately, the same product has a marketing blog with long-form articles. Early on, an engineer proposes storing article bodies as entries in the same JSON message catalog used for UI strings, reasoning "it's just text, and we already have a translation pipeline." This breaks almost immediately: articles are edited far more often than a release cycle allows, are owned by content editors who don't have (and shouldn't need) codebase access, don't benefit from translation-memory fuzzy-matching the way short reused UI strings do, and don't need extraction tooling scanning for hardcoded strings — a 2,000-word article isn't "hardcoded," it's supposed to live in a content system. The fix is routing articles through the CMS's own locale-variant mechanism instead, with the message-catalog pipeline reserved strictly for UI chrome.

### Self-quiz

1. Why does a fallback chain (`pt-BR` → `pt` → `en`) produce a better user experience than either rendering nothing or rendering the raw catalog key when a translation is missing?
2. What's the practical difference between translation memory and a glossary/termbase — what problem does each one solve?
3. Give the "tell" that distinguishes a string that belongs in a message catalog from content that belongs in a CMS, in terms of cadence and ownership rather than just "is it long."

---

## Part 10 — Testing, Pseudo-localization & i18n as a Governed System

**Handle:** Pseudo-localize to make i18n bugs visible before a translator exists, then wire the discipline into CI so English-only code can't merge.

### The mechanism

Every rung in this course composes into a system that has to *stay* internationalized under the ordinary pressure of a shipping team — because relying on each individual engineer to remember nine separate disciplines on every single PR is exactly how a product silently regresses back toward English-only, one rushed commit at a time. This final rung is about making that regression structurally hard rather than merely discouraged.

**Pseudo-localization** is the signature technique, and it solves a real chicken-and-egg problem: you want to catch i18n bugs *before* a translator exists to catch them for you, on your own machine, in a language you can read. A pseudo-localization tool generates a fake locale by transforming your *source* strings through a small set of deliberate distortions, without any actual translation involved:

- **Accenting every character** — `Account` becomes something like `Àççôûñţ`. This does two things at once: it instantly reveals any string that *isn't* accented on screen, which means it wasn't run through your catalog/formatter pipeline at all — a hardcoded string, caught visually, in seconds, with zero translator involvement.
- **Padding length by roughly 30-40%** — deliberately mimicking the text-expansion behavior from Part 8's German/Arabic example, so a layout bug that would only surface after a real translation ships gets caught in pseudo-loc instead, on day one, by whichever engineer is looking at their own screen.
- **Bracketing the whole string** — `[!! Àççôûñţ ##]` — so truncation and clipped concatenation become visually obvious: if you ever see a stray `[!!` with no matching `##]`, something got cut off or a string got assembled from fragments the pseudo-loc pass couldn't see as one unit (which, not coincidentally, is also a symptom of the Part 3 concatenation anti-pattern resurfacing).

The result: pseudo-loc turns i18n bugs into *visible*, immediately reproducible bugs, on a developer's own machine, without needing a translator, a second language, or a second reviewer — which is exactly why it belongs early in a development cycle rather than as a pre-release checklist item.

**Governance is what makes the whole discipline durable rather than aspirational.** The mature state isn't "the team knows the rules" — individual knowledge decays under deadline pressure and turnover. It's an **i18n-by-default framework** paired with automated gates that structurally block regressions:

- **Lint rules that fail CI on a hardcoded string** — the ESLint-rule pairing introduced back in Part 2, now wired as a merge-blocking check rather than a suggestion.
- **Extraction wired into the build** so the catalog literally cannot drift from the source — a build that references a key with no catalog entry, or a catalog entry for a key no longer referenced, fails rather than merges silently wrong.
- **Pseudo-loc and RTL as testable, screenshot-diffable states** — treating the pseudo-locale and an RTL locale (Part 8) as real automated test targets, with visual regression diffing, not just a manual QA pass someone might skip under deadline pressure.
- **A defined ownership model** spanning three distinct groups introduced piecemeal across this course: engineering owns the i18n *plumbing* (catalogs, extraction, formatting APIs, RTL layout — Parts 2 through 8); localization/vendors own the *translations* flowing through the TMS (Part 9); content owns the *editorial* pipeline for unbounded content (also Part 9). Confusing these ownership boundaries — an engineer hand-editing a translation, a translator being handed raw source code — is where process breaks down even when the technical architecture is sound.

Mastery at this rung also means owning the *strategic* frame, not just the mechanical one: which locales are worth investing in and why (a cost-benefit call, not a purely technical one), what the marginal cost of adding a new language actually is once the i18n plumbing is solid (it should be close to "translator cost only," which is the entire payoff of doing Parts 1 through 8 correctly), how translation quality gets measured (linguistic QA passes, in-context review using the same tooling that gives translators screenshots), and how external requirements — an RTL market opening up, a currency your formatting layer doesn't yet support, a data-format regulation in a new jurisdiction — turn into a scoped engineering roadmap item rather than a fire drill. The end state mirrors every other "governed system" maturity model: an organization where shipping *un*-internationalized UI is *harder*, structurally, than shipping the internationalized version — not because everyone remembers the rules, but because the tooling won't let the shortcut merge.

### Worked example

A team ships a new settings page. In development, an engineer hardcodes one label — `<span>Notifications</span>` — meaning to externalize it "before merge" and forgetting. Two independent safety nets exist, and this walks through what happens if each fires (or doesn't):

*Without governance*: the PR merges. The English build looks fine (hardcoded English text and translated English text are visually identical). Weeks later, during the next translation cycle, a translator opens the catalog, doesn't find a key for this label anywhere, and either the label ships in English inside an otherwise-French settings page (confusing, unprofessional, easy to miss in a busy interface) or a QA pass catches it manually, late, expensively, right before a release.

*With governance*: the lint rule (raw-string-in-JSX detector) fails the PR at CI time, before merge, with a specific file and line number — the fix costs one line of code, at the cheapest possible point in the lifecycle. Separately, even if that specific lint rule had a gap, the pseudo-localization build would render this one label as plain `Notifications` while every correctly externalized string around it renders as `[!! Ñôţîƒîçàţîôñš ##]` — the visual mismatch is immediately obvious to anyone glancing at the pseudo-loc screenshot in a routine visual-regression check, with no translator, no second language, and no late-cycle fire drill required.

### Self-quiz

1. What specific visual signal does pseudo-localization use to reveal a hardcoded string, and why does that signal work without needing an actual translator?
2. Why does "extraction wired into the build" (a CI gate) provide a structurally different guarantee than "extraction tooling exists and the team knows to run it" (a manual step)?
3. In the three-way ownership model (engineering / localization-vendors / content), which group owns a mistranslated button label versus a stale marketing blog post in the wrong language — and why does routing each through the *other* group's pipeline cause real process breakdown, not just inefficiency?

---

## Closing thread

Read top to bottom, the ten parts trace one continuous argument. Part 1 establishes that text and place are both structured data (Unicode, BCP 47), not loose conventions. Parts 2 and 3 get every string out of code and into whole, holed templates instead of concatenated fragments. Parts 4 and 5 fill those holes with the two richest kinds of linguistic branching — count and gender/context — always as data in the catalog, never as logic in code. Part 6 extends the same "format only at the edge" discipline from text to numbers, dates, and money. Part 7 adds the one axis that isn't about language at all — the viewer's physical location in time — and shows why it needs the same "store neutral, render local" treatment. Part 8 turns from values to layout, showing that RTL is geometry, not vocabulary. Part 9 zooms out from any single string to the supply chain that produces translations at scale and the runtime behavior that survives their gaps. Part 10 closes the loop by making all nine previous disciplines self-enforcing rather than something a tired engineer has to remember on a Friday afternoon.

The single sentence this whole course exists to justify: an internationalized product is not "translated" — it's *built* so that translation, formatting, direction, and time zone are all late-bound decisions made from data supplied per place, rather than choices frozen into the code by whoever happened to write the first version in one language.
