# Gender, Context & select
> A lonely string is a guess translators have to make blind — `select` and real context turn that guess into a fact.

**Tier:** 5/10 - Gender, Context & select | **Lesson handle:** `gender-context-and-select`

## Intuition

You already learned, in the pluralization lesson, that "how many items" is a fact about grammar, not a fact you can fake with an `if item_count == 1`. This lesson is the same move applied to a second grammatical fact: agreement. Many languages change a word's form depending on who or what it refers to — the gender of the subject, the formality of the audience, the grammatical case, whether the noun is animate. English mostly hides this (it has "he/she/they" but few other agreement markers), which is exactly why English-speaking engineers under-build for it. The moment your string touches French, German, Spanish, Russian, Polish, Arabic, or Hebrew, adjectives, past participles, and articles can all need to change shape depending on a variable your code already has sitting in a database column.

The second half of this lesson is a different problem that rhymes with the first: the word "post" in English can mean a mailbox delivery, a blog entry, or the act of publishing something. A translator handed the bare string `"Post"` with no surrounding information cannot know which meaning you intended, and in most target languages those three meanings are three completely different words. Two failure modes, one root cause — the catalog entry didn't carry enough information for a human (or a formatter) to produce a grammatically and semantically correct sentence. The fix for both is the same discipline: stop collapsing distinct meanings into one key, and start attaching the context that meaning requires — either structurally, via ICU `select`, or informationally, via a comment or screenshot next to the key.

## What's actually happening

### Gender/agreement is a closed set, just like plural categories

Recall from Lesson 4 that CLDR defines a finite set of plural categories per language, and ICU `plural` lets the catalog branch on that fact without code involvement. `select` is ICU MessageFormat's general-purpose sibling: it branches a message on the value of *any* enumerated variable, not just count. Grammatical gender is the classic use, but `select` covers any closed set — formality register (tu/vous), audience type, item category, whatever your target languages need to agree on.

The critical design decision is: **the variable being selected on is a fact your application already has** (a user's stated pronoun, a grammatical gender attribute stored per noun in your content model, a formality setting). `select` doesn't invent that fact — it gives the catalog a place to branch on it that a translator can see and edit per-locale, instead of that branching logic living in application code where a translator can never reach it and a code reviewer has no way to know which languages need it.

```
{gender, select,
  female {She updated the invoice}
  male {He updated the invoice}
  other {They updated the invoice}
}
```

This looks almost too simple in English, which is precisely the trap: an English-only reviewer sees three cases that all say roughly the same thing and wonders why the machinery exists. The payoff shows up in the French translation of that same key, where "updated" (a past participle) has to agree with the subject's gender — `mise à jour` vs `mis à jour` — a distinction English doesn't make at all. If the translator only gets one flat string with no `select`, they have no legal place to encode that agreement; they either guess a gender, refuse the string, or the PM ships it wrong for half the userbase.

### `select` and `plural` nest, because grammar doesn't respect your abstraction boundaries

Real messages are frequently gendered *and* counted *and* selected on audience, all in the same sentence. ICU MessageFormat lets you nest `select` inside `plural` inside `select`, because the underlying grammars require it — a Slavic language might need a different plural category depending on grammatical gender of the counted noun. This is not gold-plating; it's the actual shape of the linguistic fact you're modeling. The discipline from Lesson 4 still applies: this branching lives in the catalog, authored or reviewed by someone who knows the target grammar, never replicated as string-typed logic in application code.

```
{gender, select,
  female {
    {count, plural,
      one {She has one new follower}
      other {She has # new followers}
    }
  }
  male {
    {count, plural,
      one {He has one new follower}
      other {He has # new followers}
    }
  }
  other {
    {count, plural,
      one {They have one new follower}
      other {They have # new followers}
    }
  }
}
```

> **Common misconception:** "I'll just use `they` for everyone and skip the gendered branches — it's inclusive and it's less work." Two separate problems hide in that shortcut. First, `they` as a genderless default is itself an English-specific convention; plenty of target languages have no equivalent genderless pronoun, so the translator is handed the same missing fact you refused to encode, just later. Second, `select` isn't only about people's pronouns — verb agreement, article choice, and adjective endings can be forced by the grammatical gender of a *thing* (a product, a document, an app feature) that has no personal pronoun at all. Skipping `select` doesn't dodge the grammar; it just moves the guess downstream to someone with less context than you had.

### `other` is not "the English case" — it is the CLDR-guaranteed fallback

Same rule as Lesson 4's plural categories: every `select` needs an `other` branch, and it must be present even when you're confident you've enumerated every value your variable can take today. `other` is what the ICU formatter falls back to for any value that doesn't match a named branch — a new gender value added later, a data-entry typo, a locale where the category set differs from what you assumed. Treat `other` as the safety net it is, not as a synonym for "the default/English behavior," because in a language with three grammatical genders, "the English behavior" isn't even a coherent concept to translate.

### Context is the same problem when the ambiguity is meaning, not grammar

`select` solves ambiguity that's *structural* — the code has the variable, it just needs a legal branch point in the catalog. But a lot of translation ambiguity is *semantic*: the string is grammatically complete and unambiguous to the person who wrote it, and completely opaque to someone who only sees the bare key and value.

```json
{ "post_noun": "Post", "post_verb": "Post" }
```

Both entries hold the literal string `"Post"`. In German, one becomes `Beitrag` (a thing) and the other becomes `Veröffentlichen` (an action) — entirely different words, and no algorithm can tell them apart from the string alone. This is why distinct meanings get distinct keys even when the English text is identical: the key `post_noun` vs `post_verb` is metadata that survives into the translation file, while a shared key `post` used in two UI locations for two different senses will eventually get "helpfully" deduplicated by someone who didn't know the meanings diverged, and one of the two surfaces silently breaks.

Beyond the key split, translators work better — and guess less — with a **comment attached to the key** describing where and how the string is used ("button label, appears on the compose screen, means 'publish this draft'"), and ideally a **screenshot or link to the live UI** for strings where layout, tone, or surrounding text matters. Most catalog formats support a comment field for exactly this reason (`_comment` conventions in JSON-based tools, `<!-- -->` before an entry in gettext `.po` files, "developer notes" fields in the TMS). An extraction pipeline (Lesson 2) that pulls the string but drops the surrounding comment has thrown away the one piece of information that would have kept the translation correct.

```mermaid
flowchart TD
    A[Ambiguity in a catalog entry] --> B{What kind of ambiguity?}
    B -->|Grammar must branch on a variable already known at runtime<br/>gender, formality, case| C[Use ICU select in the message template]
    B -->|Meaning is unclear from the bare string alone<br/>homonym, unclear UI role, tone| D[Split into a distinct key + add translator context]
    C --> E[Branches live in the catalog per locale]
    D --> F[Comment / screenshot ships with the key to the TMS]
    E --> G[Translator edits grammar without touching code]
    F --> G
```
**Two different ambiguity problems, two different fixes — but both keep the decision out of application code and inside the catalog where a human translator can see and correct it.**

## The workflow (copy this)

1. **Identify variables that force grammatical agreement.** Ask, for every message with a subject: does this language's target set include languages where the verb, adjective, or article changes shape based on that subject's gender, formality, or category? If the answer is "for at least one target locale, yes," that's a `select` candidate, not a code-level `if`.
2. **Write the message as one ICU `select` template, not a branch in code.** Put the branching inside the catalog string, keyed on a variable name your application already populates (`gender`, `formality`, `audience`). Nest `plural` inside `select` (or vice versa) if both facts vary independently in the same sentence.
3. **Always include an `other` branch**, even if you believe the variable's domain is fully enumerated. Treat it as CLDR's escape hatch, not as "the English case."
4. **Audit every existing key for hidden polysemy.** Search the catalog for strings that are reused across more than one UI location or more than one grammatical role (noun vs. verb, adjective vs. label). Split any key where the *meaning* diverges by location, even if the English text is byte-identical.
5. **Attach a translator comment to every key that isn't self-explanatory from the string alone.** State where it appears, what UI element it is, and what it means if the plain word is ambiguous (homonyms, abbreviations, brand terms).
6. **Attach a screenshot or a link to the live surface for layout-sensitive or tone-sensitive strings** — buttons, headlines, anything where surrounding whitespace or a nearby image changes what "correct" translation looks like. Most TMS platforms have a field for this; use it rather than relying on the translator to go find the screen themselves.
7. **Review nested `select`/`plural` templates with someone who reads the target grammar**, or at minimum verify against CLDR's documented category set for that locale — don't guess grammatical gender rules for a language you don't speak.

## Produce the artifact

Take one message from your own project (or the example below) that varies by a person's gender or role, and produce two things: the ICU `select` template, and the catalog-entry-plus-comment pair for a *separate*, ambiguous key nearby.

**1. The `select` template**, in your catalog format (JSON shown, with an ICU MessageFormat value):

```json
{
  "profile_updated_notification": "{gender, select, female {She updated her profile} male {He updated his profile} other {They updated their profile}}"
}
```

**2. A translator-context entry for an ambiguous key.** Pick a real homonym or role-ambiguous string from your UI — not a hypothetical — and write the comment a translator would actually need:

```json
{
  "share_label": {
    "value": "Share",
    "_comment": "Verb, imperative — button label on the post detail screen. User taps this to open the share sheet. Not the noun 'a share' (finance) or 'a share' (portion)."
  }
}
```

If your catalog tooling supports a linked screenshot field, note the field name and the asset path you'd attach (e.g., `screenshot: ./context/share_label_button.png`) — you don't need to produce the actual image for this exercise, just show where it plugs into the pipeline.

**Verify:** for the `select` template, confirm every named branch category is one your target locale's CLDR data actually defines (don't invent a category), and confirm `other` is present. For the comment, confirm a stranger with zero access to your codebase could translate the string correctly using only the value plus the comment.

## Pitfalls

- **Writing the gender/formality branch in application code instead of the catalog.** `if (user.gender === 'female') { text = "She updated..." }` hides the branch from translators entirely and forces every new locale's linguistic requirements to be re-implemented as new code branches instead of new catalog entries.
- **Treating `they`/singular-they as a universal genderless fallback.** It solves an English UX problem but doesn't remove the underlying grammatical fact for languages that lack an equivalent — the `other` branch still has to be a real, reviewed translation, not an assumption that it maps cleanly.
- **Reusing one key for two meanings because the English text is identical.** This is the single most common way homonym bugs ship — "Post," "Share," "Book," "Right," "Close" all have multiple senses in English that fan out into unrelated words elsewhere. Different meaning, different key, always.
- **Extraction tooling that strips comments.** If your Lesson 2 extraction pipeline pulls the string value but not an adjacent `_comment` or `//` note, that context never reaches the TMS, and you've silently reverted to "lonely string, guess required."
- **Skipping the `other` branch in `select`** because you're sure you've listed every gender/category value today. New values get added (a new user-selectable pronoun option, a new content category) and `other` is what keeps the app from throwing or displaying a raw key instead of falling back gracefully.
- **Assuming grammatical gender only applies to people.** Many languages assign grammatical gender to inanimate nouns too (a product, a document, an error) — `select` branches on whatever categorical variable the grammar needs, not exclusively on a human user's identity.
- **Confusing formality/register with gender as "the same kind of thing" and hardcoding one specific solution for both.** They're both `select`-shaped problems but they're different variables with different value sets per locale (some languages have no formality distinction; some have three or more registers) — don't assume a `select` template designed for gender can be trivially repurposed for formality without checking that locale's actual category set.

## Terms used

- **ICU MessageFormat `select`** — the ICU syntax construct that branches a message template on the value of a caller-supplied variable, matching against named categories with a mandatory `other` fallback.
- **Grammatical gender/agreement** — a language rule requiring verbs, adjectives, articles, or participles to change form based on the gender (or other class) of the noun or subject they refer to; distinct from a person's real-world gender identity, though the two interact in messages about people.
- **Formality/register** — the linguistic distinction between formal and informal address (e.g., French tu/vous, Japanese honorific levels), another closed-set variable that can be modeled with `select`.
- **CLDR category set** — the Unicode Common Locale Data Repository's documented, per-locale enumeration of valid values for a `select`-able linguistic fact (e.g., which plural categories, which grammatical genders a language distinguishes).
- **Homonym / polysemous string** — one written word or phrase that carries two or more distinct meanings depending on context (e.g., "Post" as noun vs. verb), which typically require separate catalog keys because they translate to different words.
- **Translator comment / developer note** — metadata attached to a catalog key (via `_comment`, `.po` comment lines, or a TMS's notes field) describing where and how a string is used, so a translator without codebase access can disambiguate it correctly.
- **TMS (Translation Management System)** — the platform (covered in depth in Lesson 9) that translators work in; it's the destination for both the extracted string and any comment/screenshot context attached to it.

## Going deeper

- The Unicode ICU MessageFormat guide documents the full `select` and nested `plural`/`select` syntax, including worked multi-language examples — the authoritative reference for exact syntax and edge cases beyond what's shown here.
- CLDR's locale data (browsable via the Unicode CLDR site) lists the actual grammatical gender and plural category sets per language — consult it rather than guessing when writing or reviewing a `select` template for a language you don't speak.
- Lesson 4 (Pluralization & ICU MessageFormat) is the direct prerequisite for the nesting patterns shown here — if `plural` inside `select` felt unfamiliar, revisit that lesson's ICU syntax section first.
- Lesson 9 (Translation Workflow, Fallback Locales & Content vs UI Strings) covers where translator comments and screenshots actually live in a production pipeline — this lesson covers *why* they matter; that one covers the *system* that carries them from your catalog to a human translator.

## Check yourself

1. Why does `select` need a mandatory `other` branch even when you're confident you've enumerated every value the variable can currently take?
2. A UI has a button labeled "Close" that appears both on a modal dialog (meaning "dismiss this") and on a listing for a finished auction (meaning "this listing has ended / is closed"). Should these share one catalog key or use two? Why?
3. What real-world fact must already exist in your application's data model before you can write a `select` template branching on grammatical gender — and what happens if that fact isn't actually available at the point where the message is formatted?
4. Why is hardcoding `if (user.gender === 'female') {...}` in application code worse than putting the equivalent branch inside an ICU `select` template in the catalog, even though both technically "handle" the gender case?
5. Name two kinds of context (beyond the bare string value) a translator might need to correctly translate an ambiguous UI label, and where each typically lives in a catalog/TMS pipeline.

<details><summary>Answers</summary>

1. `other` is the guaranteed fallback for any value that doesn't match a named branch — new categories get added later (a new pronoun option, a new content class), and without `other` the formatter has nothing safe to fall back to, risking a crash or a raw unformatted key showing on screen.
2. Two keys. Even though the English word "Close" is identical in both places, the *meaning* differs (an action/verb vs. a state/adjective describing the listing), and most target languages use entirely different words for those two senses — collapsing them into one key means whichever translation is chosen will be wrong on one of the two screens.
3. The application needs the actual gender/category value as data before formatting the message — e.g., a stored user attribute or a content-model field — not just a hope that "we'll add it later." If that fact isn't available at format time, the code has nothing to pass as the `select` variable and will either fail or fall through to `other`, which is why `other` must be a real, reviewed translation and not a placeholder.
4. The code-level `if` hides the linguistic branching from the translator entirely — every new locale's grammar needs get re-implemented as new code paths instead of new catalog entries a translator can edit directly, and a code reviewer with no linguistics background has no way to know which languages are affected or whether the branch is even complete.
5. A developer/translator comment describing where and how the string is used (lives as a `_comment`/`.po` comment/TMS notes field attached to the key), and a screenshot or link to the live UI surface for layout- or tone-sensitive strings (lives as an attached asset or URL field in the TMS, carried alongside the extracted string).

</details>

## TL;DR

- Grammatical agreement (gender, formality, case) is a closed-set linguistic fact, just like plural category — model it with ICU `select` in the catalog, never as a branch in application code.
- `select` branches on a variable your application already has (stored gender, formality setting, category) — it doesn't invent the fact, it gives the catalog a legal place to branch on it.
- `select` and `plural` nest freely because real grammars require it; the branching still lives entirely in the catalog, reviewable by someone who knows the target language.
- Every `select` needs a mandatory `other` branch — treat it as CLDR's safety net, not as "the English default."
- Singular-they is not a universal fix for the gender problem — it solves an English UX preference, not the grammatical fact other languages still need encoded.
- A bare string is ambiguous the moment it has more than one plausible meaning (homonyms, noun/verb splits, unclear UI role) — split ambiguous meanings into distinct keys even when the English text is identical.
- Attach a translator comment (where/how the string is used) and, for layout- or tone-sensitive strings, a screenshot — this context has to survive extraction and ship with the key to the TMS.
- The underlying discipline is identical across both halves of this lesson: keep every branching decision and every disambiguating fact inside the catalog/TMS pipeline, where a human translator can see and correct it — never buried in code or silently assumed.
