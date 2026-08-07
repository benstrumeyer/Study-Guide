# Internationalization & Localization — Shipping Software That Isn't English-Only, Designed In Not Bolted On

The route up. A guided ladder from the byte level to governing multilingual software across a whole product. Each rung names a concept cluster, gives you a **Handle** (a one-line mental model to carry in your head), and links to its lesson. Work them in order — the later rungs lean hard on the earlier ones. You cannot format a due date correctly for a user in Cairo at Rung 7 until locale (Rung 1), externalized strings (Rung 2), and the anti-concatenation instinct (Rung 3) are reflexes. The throughline: **software written for one language quietly encodes a hundred assumptions** — about word order, about how plurals work, about which way text flows, about what "3/4/25" means, about when "today" starts — and internationalization is the discipline of pulling those assumptions out of the code so a localizer can supply the right answer for each place, without a developer touching the source again.

A vocabulary note used throughout: **internationalization (i18n)** is the engineering work of making a product *capable* of being adapted — no hardcoded text, no baked-in formats. **Localization (l10n)** is the act of adapting it for one specific **locale** — translating the strings, choosing the formats. You do i18n once, well; l10n then happens N times, cheaply. Most of this ladder is really about doing the i18n so well that each l10n is boring.

---

## Rung 1 — [Beginner] Locale, Unicode & the i18n/l10n Split

**Cluster: What "not English-only" actually means, from the byte up**

Before any translation, two foundations have to be solid or nothing above them stands. The first is **encoding**: text is bytes, and unless every layer of your stack agrees that those bytes are **UTF-8** (or another Unicode encoding), a name like "José" or "北京" or "مرحبا" turns into mojibake — question marks, garbage, truncation mid-character. Unicode gives every character in every writing system a **code point**; UTF-8 is how those code points become bytes. Getting this right end-to-end (database, transport, files, fonts) is the price of admission; a product that corrupts non-ASCII input is not "mostly internationalized," it's broken.

The second foundation is the concept of a **locale**. A locale is not a language — it's a *who-and-where*: a **BCP 47 language tag** like `en-US`, `pt-BR`, `zh-Hant-TW` that can carry a language, a region/territory, and even a script. `en-US` and `en-GB` share a language but differ on spelling, date order, and vocabulary; `zh-Hans` and `zh-Hant` share a language but use different characters. The locale is the key everything else on this ladder looks up: which translation to show, which plural rules apply, how to format a number, which way text flows. And running underneath it all is **i18n vs l10n** — the split between building the *capability* (your job, in the code) and supplying the *content* for a place (the localizer's job, in the catalog).

**Handle:** A locale is a *who-and-where*, not a language — and before you translate a single word, every byte in the pipe must survive as Unicode.

[Lesson → ./lessons/L01-locale-and-unicode-foundation.md](./lessons/L01-locale-and-unicode-foundation.md)

---

## Rung 2 — [Beginner] Externalizing Strings — Message Catalogs & Extraction

**Cluster: Getting the words out of the code**

The single move that turns monolingual code into translatable code is **externalization**: every human-readable string leaves the source and moves into a **message catalog** — a file that maps a stable **message key** to a piece of text. The code no longer says `"Save changes"`; it says `t("editor.save")` and looks the translation up at runtime by locale. Now a translator can edit `editor.save` in a `fr.json` without ever opening your codebase, and adding a language means adding a file, not a code branch. The catalog format varies — key/value **JSON**, GNU **gettext** `.po` files, industry-standard **XLIFF** — but the principle is identical: text lives in data, keyed by ID.

The counterpart to externalization is **extraction**: tooling that walks your source, finds every `t(...)` call, and produces or updates the catalog automatically so nothing is forgotten and no stale keys linger. This rung is also where you first meet the discipline of **keys** — should they be namespaced by feature (`checkout.cart.empty`) or be the source English itself? — and the humbling realization of how *many* strings a real app has, and how easy it is to leave a few hardcoded. The competence here is boring and total: no user-visible English lives in a `.js`/`.jsx`/`.ts` file; it all lives in the catalog, and a machine can prove it.

**Handle:** Text is data, not code — every visible string moves out of the source and into a catalog keyed by a stable ID.

[Lesson → ./lessons/L02-message-catalogs-and-extraction.md](./lessons/L02-message-catalogs-and-extraction.md)

---

## Rung 3 — [Novice] The Concatenation Anti-Pattern & Interpolation

**Cluster: Whole sentences, never assembled fragments**

Now the first real trap, and the one that quietly ruins more translations than anything else: **building sentences by concatenation**. `t("You have") + " " + count + " " + t("new messages")` looks harmless in English and is a disaster everywhere else, because it hardcodes English *word order* and English *grammar* into the code. Other languages put the number elsewhere, put the verb last, inflect the noun based on the number, or need the fragments in a completely different sequence — and the translator, handed three disconnected scraps, cannot fix any of it because the order is welded into your `+` operators. The rule is absolute: **one message = one complete sentence**, translated as a unit.

The correct tool is **interpolation**: the message is a whole template with named **placeholders** — `t("inbox.unread", { count })` where the catalog holds `"You have {count} new messages"` — and the translator is free to move `{count}` anywhere the target grammar demands. Placeholders must be **named**, not positional, so a translator reading `{count}` and `{name}` knows what each is and can reorder them safely. This rung is a mindset shift as much as a technique: you stop thinking of UI text as string-building and start thinking of it as *messages with holes* that the localizer fills and rearranges. Everything above this rung — plurals, gender, dates — is just richer kinds of holes.

**Handle:** Never build a sentence with `+`; hand the translator one whole message with named holes and let them move the pieces.

[Lesson → ./lessons/L03-concatenation-and-interpolation.md](./lessons/L03-concatenation-and-interpolation.md)

---

## Rung 4 — [Novice] Pluralization & ICU MessageFormat

**Cluster: "1 item" / "2 items" is a lie in most languages**

English has two plural forms — one and other — so developers reach for `count === 1 ? "item" : "items"`. That ternary is wrong in most of the world. **CLDR plural rules** define up to six **plural categories** — `zero`, `one`, `two`, `few`, `many`, `other` — and which apply depends on the language: Polish uses `one`/`few`/`many`/`other` with rules driven by the last digits; Arabic uses all six; Japanese has just `other`. You cannot encode this with an `if` in your code, because the *number of branches and the rule for choosing them belongs to the language*, i.e. to the translator, not to you.

The answer is **ICU MessageFormat**, the de-facto standard syntax for messages that vary. Its `plural` construct lets the catalog itself carry every form: `{count, plural, one {# item} other {# items}}`, and the Polish translator can add `few` and `many` branches your English message never had. The `#` slots the number back in, formatted for the locale. You'll also meet **`selectordinal`** for ordinals ("1st", "2nd", "3rd" — themselves locale-specific) and the important subtlety that the plural category depends on the *actual formatted number and its locale*, not just the integer value. The competence: you never write a plural branch in code again — you write one ICU message and let each locale's rules and each translator's forms live in the catalog.

**Handle:** How many plural forms a sentence has is a fact about the *language*, so it lives in the message (ICU `plural`), never in your `if`.

[Lesson → ./lessons/L04-pluralization-and-icu-messageformat.md](./lessons/L04-pluralization-and-icu-messageformat.md)

---

## Rung 5 — [Intermediate] Gender, Context & select

**Cluster: Same English word, different translations — and grammar that agrees**

Two problems that English hides but most languages force into the open. First, **grammatical gender and agreement**: "Welcome, {name}" may need a masculine or feminine form of "welcome" depending on the user; "{name} shared a photo" may inflect the verb by the sharer's gender. English shrugs; French, Spanish, Russian, Hebrew, and Arabic do not. ICU's **`select`** construct handles this — `{gender, select, female {...} male {...} other {...}}` — letting the message branch on a variable the code passes in, with the branches (and which ones exist) owned by the translator. Crucially you must *provide the data* (a gender or a formality signal) and always supply an inclusive `other` fallback.

Second, **context and disambiguation**. The same source string can mean different things — "Post" the button vs "Post" the noun, "May" the month vs "may" the verb, "Open" the state vs "Open" the command — and a translator staring at one word in a catalog has no way to know which. Two mechanisms fix this: **distinct keys per usage** (never collapse two meanings onto one key just because the English matches), and **translator context** — comments/notes and message descriptions extracted alongside the string, plus screenshots or **in-context** tools, so the translator sees *where and how* the text appears. This rung is where you start designing for the translator as a real, non-omniscient human collaborator.

**Handle:** English collapses distinctions other languages need — so pass the branching variable (ICU `select`) and never make a translator guess what a lonely word means.

[Lesson → ./lessons/L05-gender-context-and-select.md](./lessons/L05-gender-context-and-select.md)

---

## Rung 6 — [Intermediate] Locale-Aware Dates, Numbers & Currency

**Cluster: Never hand-format a number, date, or price again**

Text isn't the only thing that changes across locales — so does every *formatted value*. `1,234.56` in the US is `1.234,56` in Germany and `1 234,56` in France; `03/04/2025` is March 4th to an American and April 3rd to almost everyone else; `$1,000` needs the right symbol, the right position (before or after the number), and the right decimal conventions for each currency and locale. Hand-rolling these with string manipulation or a fixed format string is the number/date equivalent of the concatenation anti-pattern: it bakes one locale's conventions into code.

The discipline is to **delegate all value formatting to a locale-aware library** driven by **CLDR** data — in the browser and Node that's the **`Intl`** APIs (`Intl.NumberFormat`, `Intl.DateTimeFormat`, `Intl.RelativeTimeFormat`, `Intl.ListFormat`), with equivalents in every platform. You pass the locale and a description of *what* you want (a currency amount, a medium-length date, a percent), and the library produces the correctly formatted string for that place — separators, symbols, digit shapes, calendar quirks, and all. Two rules anchor the rung: **format at the edge** (store canonical machine values — a number, an ISO date — and format only for display), and **never parse a formatted string back** as if the format were fixed. Currency carries an extra warning: the *amount* and the *currency code* are data you must both carry; formatting chooses the presentation, never the conversion.

**Handle:** A number, date, or price is a machine value stored raw and formatted only at the edge — by CLDR/`Intl`, for the user's locale, never by your string code.

[Lesson → ./lessons/L06-dates-numbers-and-currency.md](./lessons/L06-dates-numbers-and-currency.md)

---

## Rung 7 — [Advanced] Timezone-Correct Time Display

**Cluster: When "today" starts depends on where you're standing**

Dates and times get their own rung because they hide the nastiest bug in i18n: a timestamp is meaningless without a **time zone**, and the same instant is a different wall-clock time — and sometimes a different *calendar day* — for two users. The load-bearing rule is **store in UTC, display in the user's zone**: persist an unambiguous instant (UTC / ISO-8601 with offset), and convert to the viewer's **IANA time zone** (`America/New_York`, `Asia/Kolkata`) only at render time. Store a naive local time and you have thrown away the information needed to ever display it correctly again.

The complications are where seniority shows. **Daylight Saving Time** means a zone's offset changes through the year (and some places don't observe it, and the rules change by political decree — which is why you use the maintained **IANA tz database**, never a hardcoded `UTC-5`). "Midnight," "start of day," and "is this due today?" are all **zone-relative** — a report that buckets events "by day" gives different answers for a user in Los Angeles and one in Tokyo. Offsets aren't whole hours everywhere (India is +5:30, Nepal +5:45). And you must distinguish an *absolute instant* (a log timestamp — same moment for everyone) from a *floating local time* (a "9:00 AM daily standup" that means 9am wherever the user is) — they store and render differently. This rung cross-links the dedicated **time-clocks-timezones** guide for the deep mechanics; here the focus is the *display* discipline that i18n owns.

**Handle:** Store the instant in UTC, render it in the viewer's IANA zone — because "what day is it" is a question only a location can answer.

[Lesson → ./lessons/L07-timezone-correct-display.md](./lessons/L07-timezone-correct-display.md)

---

## Rung 8 — [Advanced] RTL & Bidirectional Layout

**Cluster: Text that flows the other way, and layouts that mirror**

Arabic, Hebrew, Persian, and Urdu are written **right-to-left**, and supporting them is not a translation task — it's a *layout* task that most codebases fail because they hardcoded direction into CSS. In an RTL locale the whole interface **mirrors**: text aligns right, the reading order reverses, the back arrow points right, the progress bar fills leftward, a checkbox sits to the right of its label, and padding/margins that were "on the left" must now be "on the start." The fix is **CSS logical properties** — `margin-inline-start` instead of `margin-left`, `padding-inline-end`, `text-align: start` — plus a single `dir="rtl"` (or `dir="auto"`) on the root that flips the whole coordinate system, rather than a pile of RTL overrides.

Two deeper realities live here. **Bidirectional (bidi) text**: RTL and LTR runs mix in one line — an Arabic sentence containing an English brand name or a phone number — and the Unicode **bidi algorithm** decides the visual order, which you sometimes must guide with isolation (`dir="auto"`, `<bdi>`, Unicode isolate marks) so interpolated user data doesn't scramble the surrounding text. And **not everything mirrors**: logos, clock faces, media playback controls, and checkmarks generally stay put, so mirroring is a design judgment, not a blind flip. Adjacent to direction is **text expansion** — German runs ~35% longer than English, some languages shorter — so layouts must flex; fixed-width buttons and single-line assumptions are latent bugs a longer or reversed language exposes.

**Handle:** Direction is a property of the locale, not your CSS — write to *start/end*, flip one `dir`, and let the layout mirror instead of hardcoding "left."

[Lesson → ./lessons/L08-rtl-and-bidirectional-layout.md](./lessons/L08-rtl-and-bidirectional-layout.md)

---

## Rung 9 — [Expert] The Translation Workflow, Fallback Locales & Content vs UI Strings

**Cluster: How words actually get translated, shipped, and gracefully missing**

Everything below assumed the translations exist. This rung is the *pipeline* that produces them and the runtime that survives their gaps. The **translation workflow**: developers write source strings → extraction pushes them to a **TMS (translation management system)** → translators (aided by **translation memory** that recycles past work and a **glossary/termbase** that enforces consistent terms) produce the target catalogs → those flow back and ship. The interchange is usually **XLIFF**; the operational disciplines are **string freeze** before a release, keeping context/screenshots attached, and continuous localization so translation isn't a big-bang step. You design so the loop is smooth: stable keys, good comments, no last-minute source churn.

Two hard runtime realities complete the rung. **Fallback locales and negotiation**: a user requests `pt-BR` but you only have `pt`, or a key is untranslated — you need a **fallback chain** (`pt-BR` → `pt` → `en`) and a **locale-negotiation** step that matches the user's accepted languages against what you actually ship, so a missing string degrades to a *readable* language rather than a blank or a raw key. And the **content vs UI strings** distinction: your *UI chrome* (buttons, labels, errors) is a bounded set living in catalogs owned by engineering and the TMS, but *user-generated and editorial content* (CMS articles, product descriptions, user comments) is unbounded, flows through a different pipeline (a CMS, per-field locale variants, sometimes machine translation), and is governed by editors, not developers. Conflating the two — trying to jam an article into a message catalog, or a button into the CMS — is a classic architecture mistake this rung teaches you to avoid.

**Handle:** Translation is a supply chain (source → TMS → memory → catalog) with a fallback chain behind it — and UI strings and body content ride *different* pipelines.

[Lesson → ./lessons/L09-translation-workflow-and-fallback.md](./lessons/L09-translation-workflow-and-fallback.md)

---

## Rung 10 — [Master] Testing, Pseudo-localization & i18n as a Governed System

**Cluster: Making internationalized the default state, and proving it before a translator is hired**

The capstone composes every rung below into a system that *stays* internationalized under the pressure of a shipping team — because relying on each engineer to remember nine rungs on every PR is how products silently regress to English-only. The signature technique is **pseudo-localization**: before any real translation exists, you generate a fake locale that replaces `Account` with something like `[!! Àççôûñţ ##]` — accented so you can spot un-externalized (hardcoded) strings instantly, padded ~30–40% longer to expose layouts that will break under text expansion, and bracketed to reveal truncation and clipped concatenations. Pseudo-loc turns i18n bugs into *visible* bugs a developer catches on their own machine, in their own language, on day one — no translator required.

Mastery then makes the whole discipline **governed and automatic**: an i18n-by-default framework and lint rules that **fail CI on a hardcoded string** or a missing key; extraction wired into the build so the catalog can't drift from the source; pseudo-loc and RTL as testable, screenshot-diffable states; and a defined ownership model across engineering (the i18n plumbing), localization/vendors (the translations), and content (the editorial pipeline). The master also owns the strategic frame: which locales to invest in and why, the cost model of adding a language, how quality is measured (linguistic QA, in-context review), and how legal/market requirements (an RTL market, a currency, a data-format regulation) turn into an engineering roadmap. The goal state mirrors every other mastery rung on the shelf: an organization where shipping *un*-internationalized UI is *harder* than shipping the internationalized kind.

**Handle:** Pseudo-localize to make i18n bugs visible before a translator exists, then wire the discipline into CI so English-only code can't merge.

[Lesson → ./lessons/L10-testing-and-i18n-governance.md](./lessons/L10-testing-and-i18n-governance.md)
