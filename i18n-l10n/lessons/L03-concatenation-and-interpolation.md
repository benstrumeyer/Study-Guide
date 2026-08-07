# The Concatenation Anti-Pattern & Interpolation
> Never assemble a sentence with `+`; write each message as one whole template with named placeholders so the translator can reorder the pieces for the target grammar.

**Tier:** 3/10 - The Concatenation Anti-Pattern & Interpolation | **Lesson handle:** `concatenation-and-interpolation`

## Intuition

You already externalized your strings into a catalog last lesson. Good — but externalizing a *broken* sentence just gives you a catalog full of broken sentences. There's a specific way of writing UI text in code that quietly poisons everything downstream of it, and it's so natural to reach for that almost every codebase has it somewhere:

```js
const msg = "You have " + count + " new messages";
```

This looks harmless. It works. It reads fine in English. The bug isn't in the output — it's in the *shape*. You've taken a single idea ("N new messages") and split it into three separate pieces of code: a literal, a variable, a literal. English grammar happens to let you glue them back together in that order and have it come out grammatical. Most languages do not have that luck.

The fix isn't "translate the two string literals." The fix is a completely different mental model: a message is not built, it is *filled in*. You write one whole template — `"You have {count} new messages"` — hand the translator the entire sentence, and let them reorder, inflect, and restructure everything around the placeholder however their grammar demands. The code's job shrinks to exactly one thing: supply the value for `{count}`. It has no opinion about word order anymore.

## What's actually happening

Concatenation is a symptom of thinking about UI text as a *construction* — assembled at runtime from movable parts you control — instead of a *translation target* — a fixed unit handed to someone who controls none of your code's parts, only the words.

Here's the exact failure. Say your app supports German. In English:

```
You have 3 new messages
```

In German, the natural sentence is:

```
Sie haben 3 neue Nachrichten
```

Now look at what a concatenated implementation forces on the translator:

```js
"You have " + count + " new messages"
```

The translator can change `"You have "` and `" new messages"` independently, but the *value* `count` sits between them, immovable, always in that exact position, always in English word order. German happens to also put the number in the middle here, so this particular example survives — but push it slightly further and it collapses. Consider a message with two variables:

```js
"Show " + itemName + " to " + userName
```

If the target language's natural word order puts the recipient before the object — "Show to Ana the report" isn't idiomatic anywhere, but plenty of languages *do* reorder objects and indirect objects relative to English — the translator is stuck. They can't move `itemName` before `userName` because in the code, `itemName` is hardcoded to interpolate first. The sentence structure is welded into the source code, and the translator's only tool is editing two string literals that are no longer even adjacent to each other in the file. They cannot fix the grammar without either shipping wrong grammar or asking an engineer to restructure the code — for every single language, for every single message like this, forever.

There's a second, subtler failure even in single-variable cases: capitalization, spacing, and punctuation rules differ by language, and half of those rules now live in your code's string literals instead of in a translatable unit. A translator editing `" new messages"` has to remember there's an invisible leading space, has to not touch it, has to know the sentence started earlier in a completely different literal they may not even see in their translation tool (most translation memory systems extract *strings*, not source code — concatenated pieces frequently get pulled out of context and translated in isolation, with no way to know they're fragments of one sentence).

The fix is to flip the ownership. A message is **one string, one template, one translatable unit**, with **named placeholders** marking where dynamic values slot in:

```js
// catalog: en.json
{ "unreadCount": "You have {count} new messages" }

// catalog: de.json
{ "unreadCount": "Sie haben {count} neue Nachrichten" }
```

Now the translator owns the *entire sentence* — every word, every space, every bit of grammar — and the code owns exactly one thing: providing `count`. The template's placeholder can appear anywhere in the translated string, because the interpolation function reads the template and substitutes wherever `{count}` occurs, not at a position the code decided in advance.

```mermaid
flowchart TD
    A["Two approaches to the same message"] --> B["Concatenation:<br/>code decides word order"]
    A --> C["Template + interpolation:<br/>translator decides word order"]
    B --> D["'You have ' + count + ' new messages'"]
    D --> E["Translator can only edit fragments<br/>Word order locked to English"]
    C --> F["'You have {count} new messages'"]
    F --> G["Translator rewrites the whole sentence<br/>Placeholder can move anywhere"]
    E --> H["Breaks on reorder-required languages"]
    G --> I["Survives any word order"]
```
**Concatenation locks word order into the code; templates hand word order to the translator.**

This generalizes past word order. Named placeholders — `{count}`, `{userName}`, `{itemName}` — instead of positional ones (`%s`, `%s`, `%s` or `{0}`, `{1}`) matter for the same reason: if two values are both `{0}` and `{1}`, a translator reordering the sentence has to also track which number means which meaning, in a language they may not be fluent-reading the source code of. Named placeholders are self-documenting *and* reorder-safe — `{userName}` still means "user name" no matter where in the translated sentence it lands.

> **Common misconception:** "My interpolation is fine because I'm using template literals / string formatting, not `+`." Using `` `You have ${count} new messages` `` in JavaScript is *still* concatenation in every way that matters here. The backticks don't make it translatable — that template literal is baked into the source file, not looked up from a catalog by locale, and its word order is exactly as fixed as `"You have " + count`. The anti-pattern isn't the `+` operator specifically; it's *any* sentence assembled from separately-positioned fragments that a translator can't rearrange as a whole, whether those fragments are joined with `+`, template literals, `.join()`, or string formatting with positional args.

## The workflow (copy this)

1. **Find the whole sentence first, not the variable.** Before writing any code, write out the full English sentence with a placeholder marker, e.g. `You have {count} new messages`. Do this even for one-variable cases — it's the unit you'll hand to a catalog key, not a runtime expression.
2. **Put the entire template in the catalog as one string**, keyed by a stable ID (per Lesson 2's extraction discipline):
   ```json
   { "inbox.unreadCount": "You have {count} new messages" }
   ```
3. **Use named placeholders, never positional ones.** `{count}`, not `{0}`; `{userName}`, not `%s`. A translator — or you, six months later — should be able to tell what each placeholder means without reading the call site.
4. **Interpolate through a library that reads the template and fills placeholders wherever they appear** — never by concatenating in code. In JS ecosystems this is typically `i18next`, `FormatJS` (`intl-messageformat`), or similar; the mechanism is: pass the whole template string plus a values object, get back the filled string.
   ```js
   t("inbox.unreadCount", { count: unreadMessages });
   ```
5. **Never split one idea across two catalog keys** to "reuse" a fragment. `"You have "` and `" new messages"` as two separate catalog entries is concatenation wearing a catalog disguise — the moment you glue two keys' outputs together in code, you've reintroduced the exact same word-order lock, just one layer removed.
6. **If a value needs formatting (currency, date, plural count), interpolate the *already-formatted* string into the placeholder** — don't format inside the template string itself. (Full formatting rules are Lesson 6; for this lesson, the placeholder just needs to receive a value, formatted or not, without the template caring how.)
7. **Sanity-check by imagining a language that reorders.** For every message with 2+ placeholders, ask: "if the target language needed `{userName}` to come before `{itemName}`, could the translator do that by editing only the catalog entry?" If the answer requires touching code, it's not done yet.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Cat as Catalog (en.json)
    participant Lib as i18n library
    participant Tr as Translator
    participant CatDE as Catalog (de.json)

    Dev->>Cat: Write whole template: "You have {count} new messages"
    Dev->>Lib: t("inbox.unreadCount", { count: 3 })
    Lib->>Cat: Look up template by key
    Cat-->>Lib: "You have {count} new messages"
    Lib-->>Dev: "You have 3 new messages"

    Tr->>CatDE: Translate whole sentence freely
    CatDE-->>Lib: "Sie haben {count} neue Nachrichten"
    Lib->>CatDE: Look up template by key (locale=de)
    Lib-->>Dev: "Sie haben 3 neue Nachrichten"
```
**The code never touches word order — it only ever passes values into a lookup; the translator owns the sentence.**

## Produce the artifact

Take one real concatenated string from a codebase you have access to (or write one from scratch if you don't have one handy — e.g. a notification, an error message, a confirmation dialog). Produce:

1. **The before**, showing the concatenation as it would actually appear in code:
   ```js
   const message = "Hi " + firstName + ", you have " + orderCount + " orders ready for pickup at " + storeName + ".";
   ```
2. **The after**, as a catalog entry with named placeholders:
   ```json
   { "pickup.ready": "Hi {firstName}, you have {orderCount} orders ready for pickup at {storeName}." }
   ```
3. **The call site**, using an interpolation call instead of concatenation:
   ```js
   t("pickup.ready", { firstName, orderCount, storeName });
   ```
4. **A one-paragraph note** on which of the three placeholders you'd expect a reorder-heavy language to move, and why (e.g. some languages front-load the location or the recipient rather than the greeting). You don't need to know the target language fluently — the point is demonstrating that you understand *why* the template form survives that reorder and the concatenated form doesn't.

If you did Lesson 2's extraction pass on a real project, look for `+` operators or template literals adjacent to a translated string call (`t(...)`, `i18n.t(...)`, `formatMessage(...)`) — that adjacency is exactly the smell this lesson targets: an already-externalized string that then gets concatenated with *another* externalized string or a raw value outside the template.

## Pitfalls

- **Concatenating around an interpolated call.** `t("greeting", { name }) + "!"` looks innocent because the inner call is "properly" internationalized — but the trailing `"!"` is a hardcoded, unlocalized fragment glued onto a translated one. Some languages use different terminal punctuation or none at all. Put the `!` inside the template.
- **Positional placeholders in multi-variable messages.** `"{0} sent {1} to {2}"` forces the translator to hold three ambiguous numbers in their head and cross-reference the code to know what each means, and reordering is error-prone (swap `{0}` and `{1}` in the wrong spot and you've silently swapped meaning, not just position). Always name them.
- **Reusing a "prefix" string across multiple messages.** Building a small library of fragments like `"You have "`, `" items"`, `" remaining"` to mix and match feels DRY, but each combination is a different sentence with different grammar needs in the target language. DRY belongs in the *code that calls* the catalog, not in the *sentences* the catalog stores. One idea, one template, even if it's ten characters longer than a shared fragment would be.
- **Splitting a sentence across two catalog keys because "it's basically the same string with a suffix."** Two keys glued together in a `t() + t()` call is concatenation with extra steps — it has the exact same word-order lock as `"literal" + var + "literal"`, just moved one layer up.
- **Assuming the plural form is a separate concern you can concatenate around.** `"You have " + count + (count === 1 ? " message" : " messages")` combines two anti-patterns at once — concatenation *and* pluralization logic in code (that's Lesson 4's territory, but the fix starts the same way: it must be one whole template, this time with plural-aware branching *inside* the catalog entry via ICU MessageFormat, not built with a ternary in code).
- **Trusting that "it looks fine in English" means it's fine.** The entire danger of this anti-pattern is that it's invisible in the source language. English word order is permissive enough that concatenation frequently reads naturally. The bug only appears once a translator hits a language where it doesn't — which, if you didn't test with pseudo-localization or an actual reorder-heavy language (Lesson 10), might be never, until a real user complains.

## Terms used

- **Concatenation anti-pattern** — building a user-facing string at runtime by joining literals and variables (with `+`, template literals, `.join()`, or positional format specifiers) instead of using one whole, catalog-stored template.
- **Interpolation** — the mechanism by which an i18n library takes a template string containing placeholders and a values object, and produces the final string by substituting values into the placeholders wherever they appear in the template.
- **Named placeholder** — a substitution marker in a template identified by a meaningful name (`{count}`, `{userName}`) rather than a position (`{0}`, `%s`), so its meaning is legible independent of order.
- **Positional placeholder** — a substitution marker identified only by argument order (`{0}`, `{1}`, `%s`); fragile under reordering because meaning is implicit in position, not name.
- **Word order** — the grammatical sequencing of sentence elements (subject, object, verb, modifiers), which varies by language and is exactly what a translator needs freedom to change; concatenation removes that freedom by fixing sequence in source code.
- **Template (message template)** — the full, single string form of a user-facing message as stored in the catalog, containing static text and placeholders together as one translatable unit.

## Going deeper

- Read your i18n library's interpolation docs directly (e.g. `i18next` interpolation, `FormatJS`/`intl-messageformat` argument syntax) to see the exact placeholder syntax it expects — conventions differ (`{count}` vs `{{count}}` vs `%{count}`), and getting this right end-to-end matters more than the abstract principle.
- Look at how your current codebase's `t()` or `formatMessage()` calls are used at call sites that pass 2+ variables — that's the highest-yield place to find hidden concatenation, because multi-variable messages are where reorder problems actually bite.
- Preview: Lesson 4 extends this same "one whole template" principle to counts, where the *number* of plural forms a language has (not just word order) becomes a fact the catalog has to encode, not the code.

## Check yourself

<details>
<summary>Q1: Why does `` `You have ${count} messages` `` (a JS template literal) still count as the concatenation anti-pattern, even though it doesn't use `+`?</summary>
Because the operator isn't the problem — the *location and mutability* of the string is. A template literal written inline in source code is not looked up from a locale-keyed catalog, so its word order and punctuation are fixed at that one call site in English, exactly like `"You have " + count + " messages"` would be. The fix requires moving the whole sentence into the catalog as a lookup-able template, not just changing which JS syntax joins the pieces.
</details>

<details>
<summary>Q2: What's wrong with `"{0} sent {1} a message"` as a catalog entry, even though it's a single catalog string (not concatenated in code)?</summary>
It uses positional placeholders. Even inside a single catalog entry, `{0}` and `{1}` require the translator to know, from context outside the string itself, which number means "sender" and which means "recipient" — and if the translator reorders them (common when translating into a language with different argument order for this kind of sentence), they have to correctly track which number goes where, with no self-documentation. Named placeholders (`{senderName}`, `{recipientName}`) fix this without changing anything else about the approach.
</details>

<details>
<summary>Q3: A message needs to say "Show {reportName} to {reviewerName}" and you're told the target language naturally puts the indirect object first ("To {reviewerName}, show {reportName}"). Does the translator need an engineer's help to fix this, assuming it was implemented as a single catalog template with named placeholders?</summary>
No — that's exactly the case this pattern is built for. The translator edits only the catalog string for that locale, moving `{reviewerName}` before `{reportName}` in the translated text. The interpolation call in code (`t("show.report", { reportName, reviewerName })`) doesn't change at all, because it never assumed an order — it just supplies both named values and lets the template (whichever locale's template gets loaded) decide where each one goes.
</details>

<details>
<summary>Q4: Why is splitting one sentence into two separate catalog keys (e.g. `"greeting.prefix": "Hi "` and `"greeting.suffix": ", welcome back"`) still a form of the concatenation anti-pattern?</summary>
Because the two keys still get glued together at a call site (`t("greeting.prefix") + name + t("greeting.suffix")`), which reintroduces a fixed order between the two catalog outputs and the interpolated name. Splitting a single idea across multiple catalog keys just moves the concatenation problem from string literals to catalog lookups — the translator still can't reorder across the two pieces, because each piece is translated independently, without seeing that it's actually half of one sentence.
</details>

## TL;DR

- Concatenation (`+`, template literals, `.join()`, positional formatting) builds a sentence from fragments whose order is fixed in source code — most languages need to reorder those fragments, and concatenation makes that impossible.
- The fix: write **one whole template per message**, stored as a single string in the catalog, with the entire sentence translatable as one unit.
- Use **named placeholders** (`{count}`, `{userName}`), never positional ones (`{0}`, `%s`) — names are self-documenting and safe to reorder.
- Interpolation means the library reads the template and fills placeholders wherever they appear — the code just supplies values, never sequence.
- Never split one sentence across two catalog keys "for reuse" — that's concatenation with extra steps, and it locks the same word order it was trying to avoid.
- Template literals in JS (`` `${var}` ``) are not automatically safe — if the string isn't sourced from a locale-keyed catalog, it's just concatenation with prettier syntax.
- Trailing/leading fragments glued onto an otherwise-correct `t()` call (`t("x") + "!"`) are a common half-fixed version of this bug — the whole sentence, punctuation included, belongs inside the template.
- Sanity check: for any multi-placeholder message, could a translator reorder the placeholders by editing only the catalog entry? If not, it's not done.
