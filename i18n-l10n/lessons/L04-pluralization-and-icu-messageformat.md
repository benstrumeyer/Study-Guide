# Pluralization & ICU MessageFormat
> The number of plural forms a language has is a linguistic fact, not a design choice — so plural logic belongs in the catalog as data, never in code as a ternary.

**Tier:** 4/10 - Pluralization & ICU MessageFormat | **Lesson handle:** `pluralization-and-icu-messageformat`

## Intuition

You already know the bug. Somewhere in a codebase there's a line like:

```js
`${count} item${count !== 1 ? 's' : ''}`
```

It works for English. It works, in fact, for exactly one language's plural system, and English happens to have the simplest one on Earth: two forms, singular and plural, split at the number 1. The moment this string reaches a translator working in Polish, Arabic, or Russian, the `!== 1` check becomes a lie about how their language works.

Here's the reframe this lesson is built on: **pluralization is not a UI feature you implement, it's a grammatical fact you look up.** Every language has a fixed, enumerable set of plural categories, and which category a given number falls into is determined by rules that are already documented, standardized, and machine-readable. Your job is never to invent plural logic — it's to write a template for each category that exists in the target language, and let a formatting engine pick the right one at runtime. Lesson 2 taught you to pull strings out of code into a catalog. This lesson teaches you what goes *inside* the catalog entry when the string has a number in it.

## What's actually happening

### The plural-category catalog is called CLDR

The [Unicode CLDR](https://cldr.unicode.org/) (Common Locale Data Repository) is the shared, versioned dataset that browsers, phones, and every serious i18n library pull from. Among many other things — date formats, currency symbols, RTL flags — CLDR ships **plural rules**: for every locale, a function from "a number" to "one of a small closed set of category names."

The categories are:

| Category | Meaning | Example languages that use it |
|---|---|---|
| `zero` | a distinct form for zero | Arabic, Latvian |
| `one` | the "singular-like" form | English, French, most languages |
| `two` | a distinct dual form | Arabic, Welsh |
| `few` | small counts (language-specific range) | Polish, Russian, Arabic |
| `many` | larger counts (language-specific range) | Polish, Russian, Arabic |
| `other` | the catch-all / default | every language (mandatory) |

Critically: **which of these a language uses, and which numbers map to which category, is fixed per language — not something you decide.** English uses only `one` and `other` (1 is `one`, everything else including 0 and 2.5 is `other`). Arabic uses all six. Polish uses `one`, `few`, `many`, and `other`, with boundaries that don't map onto "1 vs. not-1" at all — 2, 3, and 4 are `few`; 5 through 21 are `many`; 22-24 are `few` again. There is no ternary that expresses that. There's no *if-else chain* a developer should hand-write that expresses that correctly, either — not because it's hard to code, but because it's not the developer's information to encode. It's linguistic data, and it lives in CLDR, not in your `if` statement.

> **Common misconception:** "Category `few` means a small number and `many` means a big number, so I can guess the boundaries." No — the category *names* are mnemonic, not descriptive. `few` and `many` are opaque labels for whichever number ranges the language groups together; they don't correspond to English intuitions about "few" and "many," and the exact numeric ranges differ per language. Never hand-derive them. Always look them up (the formatting library does this for you).

### ICU MessageFormat: the syntax that carries this into the catalog

[ICU MessageFormat](https://unicode-org.github.io/icu/userguide/format_parse/messages/) is the standard string-template syntax that lets a catalog entry branch on plural category without any code involvement. A plural entry looks like this:

```
{count, plural,
  one {# item}
  other {# items}
}
```

Breaking that down:
- `count` — the placeholder variable being tested (this is also the named-placeholder pattern from Lesson 3 — interpolation and pluralization share the same mechanism).
- `plural` — tells the formatter "branch using this locale's CLDR plural rules."
- `one {...}`, `other {...}` — one literal block per category *the current locale needs*. English needs two. Polish's catalog entry for the same key needs four.
- `#` — inside a plural block, `#` is shorthand for the formatted number itself, so you don't have to re-interpolate `count`.

The same key, translated into Polish, might look like:

```
{count, plural,
  one {# element}
  few {# elementy}
  many {# elementów}
  other {# elementu}
}
```

Same key. Same placeholder. Structurally different template, because Polish structurally needs more branches. This is the entire point: **the catalog format has to be expressive enough to hold what each language actually requires**, and ICU MessageFormat is that format. Your application code doesn't know or care how many branches exist — it hands the formatter a locale and a count, and gets back the right string.

### Where this sits in your pipeline

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Catalog as Catalog (ICU MessageFormat)
    participant CLDR as CLDR plural rules
    participant Fmt as Formatter (e.g. Intl.PluralRules / ICU lib)
    participant UI as Rendered UI

    Dev->>Catalog: writes one {count, plural, one{} other{}} entry
    Note over Catalog: Translator later adds few/many branches<br/>for locales that need them
    UI->>Fmt: format(key="cart.items", count=3, locale="pl-PL")
    Fmt->>CLDR: which category is 3 in pl-PL?
    CLDR-->>Fmt: "few"
    Fmt->>Catalog: fetch "few" branch for cart.items
    Catalog-->>Fmt: "# elementy"
    Fmt-->>UI: "3 elementy"
```
**The developer writes the template once; the formatter consults CLDR at runtime to pick the branch — no plural logic ever ships in application code.**

Notice what never appears in that diagram: a code path in the application that says `if (count === 1)`. The count flows into a formatter, the formatter consults CLDR for that locale, and the catalog supplies the branch. The developer's only job was writing an ICU MessageFormat string with an `other` fallback and letting translators fill in whatever additional branches their language needs.

## The workflow (copy this)

1. **Never write a plural check in application code.** If you see `count === 1 ? x : y`, or a switch on count ranges, that's a signal the string needs to move into the catalog as an ICU `plural` block instead.
2. **Write the source-language entry with `plural` and at minimum `other`.** `other` is mandatory in every locale (it's the required fallback CLDR guarantees exists). Add `one` if your source language has it (English does).
   ```
   "cart.itemCount": "{count, plural, one {# item in cart} other {# items in cart}}"
   ```
3. **Use `#` for the number itself inside branches**, and named placeholders (Lesson 3) for anything else in the sentence:
   ```
   "cart.itemCount.named": "{userName} has {count, plural, one {# item} other {# items}} in their cart"
   ```
4. **Let the formatting library resolve locale to category — don't hand-roll it.** In JS, that's `Intl.PluralRules` under the hood (`new Intl.PluralRules('pl-PL').select(3) → "few"`), typically wrapped by your i18n library's `plural`/`t()` call so you never call `Intl.PluralRules` yourself in feature code.
5. **When a string ships to translation, the translator — not you — adds whatever CLDR categories their locale requires.** Your extraction tooling (Lesson 2) should flag if a locale's catalog is missing a category CLDR says that locale needs; that's a translation bug, not a code bug.
6. **Test with a locale that has more than two categories.** English will never catch a missing `few`/`many` branch because English doesn't have them. Arabic or Polish will.
7. **Never concatenate the number outside the plural block** in a way that breaks word order — some languages put the count after the noun, or need the noun's form to change based on the category (see `#` usage above; it's positioned inside each branch precisely so translators can put the number wherever their grammar needs it).

## Produce the artifact

Take one plural-bearing string from a real or hypothetical feature — e.g., "5 comments" / "1 comment" — and produce:

1. **The ICU MessageFormat catalog entry** for your source locale (English), with correct `one`/`other` branches.
2. **A second locale's version** of the same key using a language with a 3+ category system (Polish, Russian, or Arabic are good choices — you don't need to speak the language, just correctly label which numbers CLDR assigns to which category, which you can verify via the [CLDR plural rules chart](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html) or by asking a translator).
3. **The formatter call** in pseudocode showing count and locale going in, and the resolved string coming out — no branching logic of your own.

Example artifact:

```
// catalog/en.json
"notifications.unread": "{count, plural, one {# unread message} other {# unread messages}}"

// catalog/pl.json
"notifications.unread": "{count, plural, one {# nieprzeczytana wiadomość} few {# nieprzeczytane wiadomości} many {# nieprzeczytanych wiadomości} other {# nieprzeczytanej wiadomości}}"

// application code — same call for every locale
formatMessage('notifications.unread', { count: unreadCount }, currentLocale)
// en, count=1 -> "1 unread message"
// en, count=5 -> "5 unread messages"
// pl, count=2 -> "2 nieprzeczytane wiadomości"   (few)
// pl, count=5 -> "5 nieprzeczytanych wiadomości" (many)
```

## Pitfalls

- **Writing `count === 1` in code instead of `plural` in the catalog.** This is the anti-pattern this whole lesson exists to kill. It silently caps your app at English's plural system.
- **Assuming two categories is universal.** Some languages have exactly one category (`other` only — no distinction at all, e.g. many East Asian languages); others have up to six. Don't hardcode an assumed branch count anywhere, including in UI layout that assumes plural strings are short.
- **Renaming or repurposing `zero` as "empty state."** CLDR's `zero` category is a *grammatical* form some languages use for the number 0 in running text (Arabic, Latvian) — it is not a hook for "no items, show empty state." Empty-state copy is a separate string/key, decided by product logic, not by CLDR.
- **Forgetting `#` and re-concatenating the number by hand** inside a branch (`"{count} items"` inside a plural block instead of `"# items"`) — this reintroduces manual interpolation that can drift from the count actually tested and bypasses formatting (thousands separators, etc. — see Lesson 6).
- **Skipping the `other` category.** It's mandatory — the formatter needs a guaranteed fallback for numbers that fall outside every specific category, and for locales you haven't fully translated yet.
- **Only testing in the source locale.** English's two categories won't reveal a missing `few` or `many` branch. Always exercise at least one 3+ category locale, or use pseudo-localization strategies (Lesson 10) that stress plural branches specifically.
- **Treating decimal and ordinal numbers the same as cardinal plurals.** "1st, 2nd, 3rd" uses a *different* CLDR rule set (ordinal, `select-ordinal` in ICU) from "1 item, 2 items" (cardinal, `plural`). Don't reuse cardinal categories for ordinal text.
- **Building the plural string, then wrapping it in more concatenation.** `plural + " remaining"` outside the ICU block reintroduces Lesson 3's anti-pattern one level up. The whole sentence, plural block included, should be one catalog entry.

## Terms used

- **CLDR (Common Locale Data Repository)** — Unicode's shared dataset of locale-specific rules (plurals, dates, currency, and more) that i18n libraries consume rather than reinvent.
- **Plural category** — one of a language's fixed grammatical number-agreement classes: `zero`, `one`, `two`, `few`, `many`, `other`. Which categories a language has, and which numbers map to which category, is defined by CLDR per locale.
- **ICU MessageFormat** — a standardized string-template syntax (from the International Components for Unicode project) supporting placeholders, `plural`, `select` (Lesson 5), and nesting, used as the catalog's storage format.
- **`plural` argument type** — the ICU MessageFormat construct `{var, plural, category {...} ...}` that branches on a number's CLDR category.
- **`#`** — inside an ICU `plural` block, shorthand that inserts the formatted number being tested.
- **`Intl.PluralRules`** — the JavaScript built-in (part of the ECMAScript Internationalization API) that resolves a number + locale to a CLDR plural category; most i18n libraries use this internally so you rarely call it directly.
- **Ordinal vs. cardinal plurals** — cardinal plurals count quantity ("1 item"); ordinal plurals mark position ("1st place") and use a separate CLDR rule set and ICU's `select-ordinal`.
- **`other`** — the mandatory catch-all plural category every CLDR locale defines, guaranteeing a fallback branch always exists.

## Going deeper

- The [CLDR plural rules chart](https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html) lets you look up exactly which categories and numeric ranges any given language uses — bookmark it rather than memorizing examples.
- MDN's [`Intl.PluralRules`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/PluralRules) reference shows the underlying browser API most JS i18n libraries wrap.
- The [ICU MessageFormat guide](https://unicode-org.github.io/icu/userguide/format_parse/messages/) documents the full syntax, including `select` (next lesson) and nested arguments, beyond just `plural`.
- Lesson 3 (Concatenation Anti-Pattern & Interpolation) is the direct prerequisite here — plural blocks are placeholders with extra branching, not a separate mechanism.
- Lesson 5 (Gender, Context & select) extends the same "branch-in-the-catalog" idea to grammatical gender and arbitrary categories, using ICU's `select` construct instead of `plural`.
- Lesson 10 (Testing & Pseudo-localization) covers how to catch missing plural branches in CI before a translator ever sees the string.

## Check yourself

1. Why can't a single `count === 1 ? '' : 's'` ternary correctly pluralize a Polish or Arabic string, even in principle?
2. What is the one plural category every CLDR locale is guaranteed to define, and why does the formatter need it?
3. In `{count, plural, one {# file} other {# files}}`, what does the `#` do, and what would break if you replaced it with a hand-written `{count}` reference instead?
4. A teammate says "our app doesn't need `few` or `many` branches because we only ship English." What breaks the first time the product localizes into Russian, if the catalog structure wasn't built to hold those branches?
5. Why is `select-ordinal` a different ICU construct from `plural`, even though both take a number?

<details><summary>Answers</summary>

1. Because "1 vs. not-1" is an English-specific split. Polish and Arabic have three to six grammatically distinct plural categories with numeric boundaries that don't align with a single 1-vs-rest cutoff (e.g., Polish `few` covers 2-4, `many` covers 5-21, then the pattern repeats) — no two-way ternary can express that branching, regardless of how it's written.
2. `other` — it's the mandatory fallback category in every CLDR locale, so the formatter always has a branch to fall back to for numbers outside the language's more specific categories, or for locales not yet fully translated.
3. `#` inserts the already-formatted number being tested by the `plural` block. Replacing it with a manually re-interpolated `{count}` risks the displayed number diverging from the number that was actually tested against CLDR rules, and bypasses number formatting (grouping separators, etc.) that `#` gets for free.
4. If the catalog only ever stored a source/target string pair (English's `one`/`other`), there's no structural place to put Russian's `few`/`many` branches — the catalog format itself, not just the translation, has to support an arbitrary number of category branches per key from day one (ICU MessageFormat provides this).
5. `plural` and `select-ordinal` consult two different CLDR rule tables for the same locale — cardinal quantity ("2 items") and ordinal position ("2nd item") are grammatically distinct in many languages and don't share category boundaries, so they're modeled as separate ICU constructs even though both take a numeric input.

</details>

## TL;DR

- Plural forms are a linguistic fact (CLDR), not a design decision — never hardcode plural logic in application code.
- CLDR defines up to six plural categories per language: `zero`, `one`, `two`, `few`, `many`, `other`; `other` is always mandatory.
- ICU MessageFormat's `{var, plural, category {...} ...}` syntax stores every category a language needs directly in the catalog entry.
- `#` inside a plural branch inserts the formatted number — don't re-interpolate it by hand.
- The app calls one formatter with `count` + `locale`; CLDR resolves the category; the catalog supplies the matching branch. No `if`, no `switch`, no ternary in feature code.
- English's two categories can hide missing branches — always test against a 3+ category locale like Polish, Russian, or Arabic.
- Ordinal numbers ("1st, 2nd") use a separate CLDR rule set and ICU's `select-ordinal`, not `plural`.
- `zero` is a grammatical form some languages use for the literal number 0 in a sentence — it is not a UI empty-state hook.
- The whole sentence, plural block included, is one catalog entry — don't concatenate anything around it.
