I18n L10n. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/high-level-lesson.md)
5. [Locale And Unicode Foundation](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/lessons/L01-locale-and-unicode-foundation.md)
6. [Message Catalogs And Extraction](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/lessons/L02-message-catalogs-and-extraction.md)
7. [Concatenation And Interpolation](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/lessons/L03-concatenation-and-interpolation.md)
8. [Pluralization And Icu Messageformat](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/lessons/L04-pluralization-and-icu-messageformat.md)
9. [Gender Context And Select](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/lessons/L05-gender-context-and-select.md)
10. [Dates Numbers And Currency](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/lessons/L06-dates-numbers-and-currency.md)
11. [Timezone Correct Display](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/lessons/L07-timezone-correct-display.md)
12. [Rtl And Bidirectional Layout](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/lessons/L08-rtl-and-bidirectional-layout.md)
13. [Translation Workflow And Fallback](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/lessons/L09-translation-workflow-and-fallback.md)
14. [Testing And I18n Governance](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/lessons/L10-testing-and-i18n-governance.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/i18n-l10n/dictionary.md)


Part 1. Index.

Internationalization & Localization.
Software that is not English only.

A 10 rung ladder from beginner to mastery.
Rate yourself
The route up (concepts)
Dictionary
High level lesson (mobile mini course)

Lessons.


Part 2. Rubric.

Internationalization & Localization, Shipping Software That Isn't English Only, Designed In Not Bolted On.

Self Assessment Rubric (1, 10).

Rate yourself by what you can produce on demand, in front of a real codebase and a real second locale, not by whether you've "used i18next once" or wrapped a few strings in t. Internationalization is an engineering discipline, not a translation task you outsource at the end: it is the difference between software that silently excludes every user who doesn't read English, doesn't count plurals the way English does, reads right to left, or lives in a different time zone, and software where adding a language is a boring afternoon of supplying data. Almost every item below is invisible on your own machine in your own language; it only surfaces the day someone tries to ship Polish, Arabic, or Japanese. Be honest. If you inflate your score you will keep concatenating sentences, hardcoding date formats, and storing naive local times, and you will discover it not in review but from a furious localizer three weeks before launch, when the fix is expensive and the source is frozen. Each level is a set of observable moves you can make and defend.


Part 3. Concepts.

Internationalization & Localization, Shipping Software That Isn't English Only, Designed In Not Bolted On.

The route up. A guided ladder from the byte level to governing multilingual software across a whole product. Each rung names a concept cluster, gives you a Handle (a one line mental model to carry in your head), and links to its lesson. Work them in order, the later rungs lean hard on the earlier ones. You cannot format a due date correctly for a user in Cairo at Rung 7 until locale (Rung 1), externalized strings (Rung 2), and the anti concatenation instinct (Rung 3) are reflexes. The throughline: software written for one language quietly encodes a hundred assumptions, about word order, about how plurals work, about which way text flows, about what "3/4/25" means, about when "today" starts, and internationalization is the discipline of pulling those assumptions out of the code so a localizer can supply the right answer for each place, without a developer touching the source again.

A vocabulary note used throughout: internationalization (i18n) is the engineering work of making a product capable of being adapted, no hardcoded text, no baked in formats. Localization (l10n) is the act of adapting it for one specific locale, translating the strings, choosing the formats. You do i18n once, well; l10n then happens N times, cheaply. Most of this ladder is really about doing the i18n so well that each l10n is boring.

Rung 1, Beginner Locale, Unicode & the i18n/l10n Split.

Cluster: What "not English only" actually means, from the byte up

Before any translation, two foundations have to be solid or nothing above them stands. The first is encoding: text is bytes, and unless every layer of your stack agrees that those bytes are UTF 8 (or another Unicode encoding), a name like "José" or "北京" or "مرحبا" turns into mojibake, question marks, garbage, truncation mid character. Unicode gives every character in every writing system a code point; UTF 8 is how those code points become bytes. Getting this right end to end (database, transport, files, fonts) is the price of admission; a product that corrupts non ASCII input is not "mostly internationalized," it's broken.

The second foundation is the concept of a locale. A locale is not a language, it's a who and where: a BCP 47 language tag like, that can carry a language, a region/territory, and even a script. and share a language but differ on spelling, date order, and vocabulary; and share a language but use different characters. The locale is the key everything else on this ladder looks up: which translation to show, which plural rules apply, how to format a number, which way text flows. And running underneath it all is i18n vs l10n, the split between building the capability (your job, in the code) and supplying the content for a place (the localizer's job, in the catalog).

Handle: A locale is a who and where, not a language, and before you translate a single word, every byte in the pipe must survive as Unicode.

Lesson becomes./lessons/L01 locale and unicode foundation.md

Rung 2, Beginner Externalizing Strings, Message Catalogs & Extraction.

Cluster: Getting the words out of the code

The single move that turns monolingual code into translatable code is externalization: every human readable string leaves the source and moves into a message catalog, a file that maps a stable message key to a piece of text. The code no longer says; it says and looks the translation up at runtime by locale. Now a translator can edit editor.save in a fr.json without ever opening your codebase, and adding a language means adding a file, not a code branch. The catalog format varies, key/value JSON, GNU gettext files, industry standard XLIFF, but the principle is identical: text lives in data, keyed by ID.

The counterpart to externalization is extraction: tooling that walks your source, finds every call, and produces or updates the catalog automatically so nothing is forgotten and no stale keys linger. This rung is also where you first meet the discipline of keys, should they be namespaced by feature (checkout.cart.empty) or be the source English itself?, and the humbling realization of how many strings a real app has, and how easy it is to leave a few hardcoded. The competence here is boring and total: no user visible English lives in a // file; it all lives in the catalog, and a machine can prove it.

Handle: Text is data, not code, every visible string moves out of the source and into a catalog keyed by a stable ID.

Lesson becomes./lessons/L02 message catalogs and extraction.md

Rung 3, Novice The Concatenation Anti Pattern & Interpolation.

Cluster: Whole sentences, never assembled fragments

Now the first real trap, and the one that quietly ruins more translations than anything else: building sentences by concatenation. looks harmless in English and is a disaster everywhere else, because it hardcodes English word order and English grammar into the code. Other languages put the number elsewhere, put the verb last, inflect the noun based on the number, or need the fragments in a completely different sequence, and the translator, handed three disconnected scraps, cannot fix any of it because the order is welded into your operators. The rule is absolute: one message = one complete sentence, translated as a unit.

The correct tool is interpolation: the message is a whole template with named placeholders, where the catalog holds, and the translator is free to move anywhere the target grammar demands. Placeholders must be named, not positional, so a translator reading and knows what each is and can reorder them safely. This rung is a mindset shift as much as a technique: you stop thinking of UI text as string building and start thinking of it as messages with holes that the localizer fills and rearranges. Everything above this rung, plurals, gender, dates, is just richer kinds of holes.

Handle: Never build a sentence with; hand the translator one whole message with named holes and let them move the pieces.

Lesson becomes./lessons/L03 concatenation and interpolation.md

Rung 4, Novice Pluralization & ICU MessageFormat.

Cluster: "1 item" / "2 items" is a lie in most languages

English has two plural forms, one and other, so developers reach for. That ternary is wrong in most of the world. CLDR plural rules define up to six plural categories, zero, one, two, few, many, other, and which apply depends on the language: Polish uses one/few/many/other with rules driven by the last digits; Arabic uses all six; Japanese has just other. You cannot encode this with an if in your code, because the number of branches and the rule for choosing them belongs to the language, i.e. to the translator, not to you.

The answer is ICU MessageFormat, the de facto standard syntax for messages that vary. Its plural construct lets the catalog itself carry every form, and the Polish translator can add few and many branches your English message never had. The slots the number back in, formatted for the locale. You'll also meet selectordinal for ordinals ("1st", "2nd", "3rd", themselves locale specific) and the important subtlety that the plural category depends on the actual formatted number and its locale, not just the integer value. The competence: you never write a plural branch in code again, you write one ICU message and let each locale's rules and each translator's forms live in the catalog.

Handle: How many plural forms a sentence has is a fact about the language, so it lives in the message (ICU plural), never in your if.

Lesson becomes./lessons/L04 pluralization and icu messageformat.md

Rung 5, Intermediate Gender, Context & select.

Cluster: Same English word, different translations, and grammar that agrees

Two problems that English hides but most languages force into the open. First, grammatical gender and agreement: "Welcome, name " may need a masculine or feminine form of "welcome" depending on the user; " name shared a photo" may inflect the verb by the sharer's gender. English shrugs; French, Spanish, Russian, Hebrew, and Arabic do not. ICU's select construct handles this, letting the message branch on a variable the code passes in, with the branches (and which ones exist) owned by the translator. Crucially you must provide the data (a gender or a formality signal) and always supply an inclusive other fallback.

Second, context and disambiguation. The same source string can mean different things, "Post" the button vs "Post" the noun, "May" the month vs "may" the verb, "Open" the state vs "Open" the command, and a translator staring at one word in a catalog has no way to know which. Two mechanisms fix this: distinct keys per usage (never collapse two meanings onto one key just because the English matches), and translator context, comments/notes and message descriptions extracted alongside the string, plus screenshots or in context tools, so the translator sees where and how the text appears. This rung is where you start designing for the translator as a real, non omniscient human collaborator.

Handle: English collapses distinctions other languages need, so pass the branching variable (ICU select) and never make a translator guess what a lonely word means.

Lesson becomes./lessons/L05 gender context and select.md

Rung 6, Intermediate Locale Aware Dates, Numbers & Currency.

Cluster: Never hand format a number, date, or price again

Text isn't the only thing that changes across locales, so does every formatted value. in the US is in Germany and in France; is March 4th to an American and April 3rd to almost everyone else; needs the right symbol, the right position (before or after the number), and the right decimal conventions for each currency and locale. Hand rolling these with string manipulation or a fixed format string is the number/date equivalent of the concatenation anti pattern: it bakes one locale's conventions into code.

The discipline is to delegate all value formatting to a locale aware library driven by CLDR data, in the browser and Node that's the Intl APIs (Intl.NumberFormat, Intl.DateTimeFormat, Intl.RelativeTimeFormat, Intl.ListFormat), with equivalents in every platform. You pass the locale and a description of what you want (a currency amount, a medium length date, a percent), and the library produces the correctly formatted string for that place, separators, symbols, digit shapes, calendar quirks, and all. Two rules anchor the rung: format at the edge (store canonical machine values, a number, an ISO date, and format only for display), and never parse a formatted string back as if the format were fixed. Currency carries an extra warning: the amount and the currency code are data you must both carry; formatting chooses the presentation, never the conversion.

Handle: A number, date, or price is a machine value stored raw and formatted only at the edge, by CLDR/Intl, for the user's locale, never by your string code.

Lesson becomes./lessons/L06 dates numbers and currency.md

Rung 7, Advanced Timezone Correct Time Display.

Cluster: When "today" starts depends on where you're standing

Dates and times get their own rung because they hide the nastiest bug in i18n: a timestamp is meaningless without a time zone, and the same instant is a different wall clock time, and sometimes a different calendar day, for two users. The load bearing rule is store in UTC, display in the user's zone: persist an unambiguous instant (UTC / ISO 8601 with offset), and convert to the viewer's IANA time zone  only at render time. Store a naive local time and you have thrown away the information needed to ever display it correctly again.

The complications are where seniority shows. Daylight Saving Time means a zone's offset changes through the year (and some places don't observe it, and the rules change by political decree, which is why you use the maintained IANA tz database, never a hardcoded ). "Midnight," "start of day," and "is this due today?" are all zone relative, a report that buckets events "by day" gives different answers for a user in Los Angeles and one in Tokyo. Offsets aren't whole hours everywhere (India is +5:30, Nepal +5:45). And you must distinguish an absolute instant (a log timestamp, same moment for everyone) from a floating local time (a "9:00 AM daily standup" that means 9am wherever the user is), they store and render differently. This rung cross links the dedicated time clocks timezones guide for the deep mechanics; here the focus is the display discipline that i18n owns.

Handle: Store the instant in UTC, render it in the viewer's IANA zone, because "what day is it" is a question only a location can answer.

Lesson becomes./lessons/L07 timezone correct display.md

Rung 8, Advanced RTL & Bidirectional Layout.

Cluster: Text that flows the other way, and layouts that mirror

Arabic, Hebrew, Persian, and Urdu are written right to left, and supporting them is not a translation task, it's a layout task that most codebases fail because they hardcoded direction into CSS. In an RTL locale the whole interface mirrors: text aligns right, the reading order reverses, the back arrow points right, the progress bar fills leftward, a checkbox sits to the right of its label, and padding/margins that were "on the left" must now be "on the start." The fix is CSS logical properties, instead of, plus a single (or ) on the root that flips the whole coordinate system, rather than a pile of RTL overrides.

Two deeper realities live here. Bidirectional (bidi) text: RTL and LTR runs mix in one line, an Arabic sentence containing an English brand name or a phone number, and the Unicode bidi algorithm decides the visual order, which you sometimes must guide with isolation (, Unicode isolate marks) so interpolated user data doesn't scramble the surrounding text. And not everything mirrors: logos, clock faces, media playback controls, and checkmarks generally stay put, so mirroring is a design judgment, not a blind flip. Adjacent to direction is text expansion, German runs 35% longer than English, some languages shorter, so layouts must flex; fixed width buttons and single line assumptions are latent bugs a longer or reversed language exposes.

Handle: Direction is a property of the locale, not your CSS, write to start/end, flip one dir, and let the layout mirror instead of hardcoding "left."

Lesson becomes./lessons/L08 rtl and bidirectional layout.md

Rung 9, Expert The Translation Workflow, Fallback Locales & Content vs UI Strings.

Cluster: How words actually get translated, shipped, and gracefully missing

Everything below assumed the translations exist. This rung is the pipeline that produces them and the runtime that survives their gaps. The translation workflow: developers write source strings becomes extraction pushes them to a TMS (translation management system) becomes translators (aided by translation memory that recycles past work and a glossary/termbase that enforces consistent terms) produce the target catalogs becomes those flow back and ship. The interchange is usually XLIFF; the operational disciplines are string freeze before a release, keeping context/screenshots attached, and continuous localization so translation isn't a big bang step. You design so the loop is smooth: stable keys, good comments, no last minute source churn.

Two hard runtime realities complete the rung. Fallback locales and negotiation: a user requests but you only have pt, or a key is untranslated, you need a fallback chain ( becomes pt becomes en) and a locale negotiation step that matches the user's accepted languages against what you actually ship, so a missing string degrades to a readable language rather than a blank or a raw key. And the content vs UI strings distinction: your UI chrome (buttons, labels, errors) is a bounded set living in catalogs owned by engineering and the TMS, but user generated and editorial content (CMS articles, product descriptions, user comments) is unbounded, flows through a different pipeline (a CMS, per field locale variants, sometimes machine translation), and is governed by editors, not developers. Conflating the two, trying to jam an article into a message catalog, or a button into the CMS, is a classic architecture mistake this rung teaches you to avoid.

Handle: Translation is a supply chain (source becomes TMS becomes memory becomes catalog) with a fallback chain behind it, and UI strings and body content ride different pipelines.

Lesson becomes./lessons/L09 translation workflow and fallback.md

Rung 10, Master Testing, Pseudo localization & i18n as a Governed System.

Cluster: Making internationalized the default state, and proving it before a translator is hired

The capstone composes every rung below into a system that stays internationalized under the pressure of a shipping team, because relying on each engineer to remember nine rungs on every PR is how products silently regress to English only. The signature technique is pseudo localization: before any real translation exists, you generate a fake locale that replaces Account with something like, accented so you can spot un externalized (hardcoded) strings instantly, padded 30, 40% longer to expose layouts that will break under text expansion, and bracketed to reveal truncation and clipped concatenations. Pseudo loc turns i18n bugs into visible bugs a developer catches on their own machine, in their own language, on day one, no translator required.

Mastery then makes the whole discipline governed and automatic: an i18n by default framework and lint rules that fail CI on a hardcoded string or a missing key; extraction wired into the build so the catalog can't drift from the source; pseudo loc and RTL as testable, screenshot diffable states; and a defined ownership model across engineering (the i18n plumbing), localization/vendors (the translations), and content (the editorial pipeline). The master also owns the strategic frame: which locales to invest in and why, the cost model of adding a language, how quality is measured (linguistic QA, in context review), and how legal/market requirements (an RTL market, a currency, a data format regulation) turn into an engineering roadmap. The goal state mirrors every other mastery rung on the shelf: an organization where shipping un internationalized UI is harder than shipping the internationalized kind.

Handle: Pseudo localize to make i18n bugs visible before a translator exists, then wire the discipline into CI so English only code can't merge.

Lesson becomes./lessons/L10 testing and i18n governance.md


Part 4. High Level Lesson.

Internationalization & Localization, The Complete Mini Course.

This is a standalone, ten part course covering the full climb from "our text doesn't corrupt" to "our organization can't accidentally ship English only UI." It's meant to be read start to finish, or dropped into a voice conversation and quizzed on part by part, every part is self contained enough to discuss on its own, but they build on each other in the order given, because that's the order the assumptions actually get layered in real software.

The whole subject in one sentence: software written for one language quietly encodes a hundred assumptions, about word order, about how plurals work, about which way text flows, about what "3/4/25" means, about when "today" starts, and internationalization is the discipline of pulling those assumptions out of the code so a translator, or a formatting library, can supply the right answer per place without an engineer touching the source again.

Two words get used constantly and are easy to blur, so nail them down now. Internationalization (i18n), the "18" counts the letters between the "i" and the "n" in "internationalization", is engineering work: building the capability for software to run correctly in any locale. You do it once. Localization (l10n), 10 letters between "l" and "n" in "localization", is content work: supplying the actual translations and regional conventions for one specific place. You do it repeatedly, once per market, and it should be cheap and boring if the i18n underneath it was done right. The relationship only runs one direction: good i18n makes l10n possible; no amount of l10n effort can fix bad i18n. If a date is hardcoded as the English string somewhere in your application logic, there's no translator on earth who can turn that into, the value isn't parameterized, there's nothing to localize. That's why i18n has to happen even for a product that will only ever ship in English at launch, the moment there's any chance a second market ever gets added.

Part 1, Locale, Unicode & the i18n/l10n Split.

Handle: A locale is a who and where, not a language, and before you translate a single word, every byte in the pipe must survive as Unicode.

The mechanism.

Two foundational ideas, usually confused together because they surface at the same time in a bug report, but they're actually independent problems.

Foundation one: encoding is a data integrity problem, not an i18n nicety. A computer only ever stores bytes. To turn bytes back into characters, every layer touching the text, browser, HTTP transport, application server, database driver, the database column itself, the file on disk, has to agree on the encoding, the rulebook mapping byte sequences to characters. Unicode is the character catalog: a single enormous table assigning every character in (almost) every writing system a unique number called a code point, for "é", for the grinning face emoji. Unicode doesn't say how to store those numbers as bytes; that's the job of an encoding. UTF 8 is the encoding that has won: it's backward compatible with ASCII, it handles every script, and it's the default or required encoding for HTML5, JSON, and essentially every modern API and database.

The classic bug this produces, when it goes wrong, is called mojibake: a user types "José," and it comes back as "JosÃ©." Nothing about translation is involved. What happened is that the UTF 8 bytes for "é", two bytes, got decoded somewhere as if they were Latin 1, a single byte encoding where happens to mean "Ã" and happens to mean "©". The bytes themselves never changed; the interpretation flipped at some hop in the pipeline where the encoding assumption didn't match. This is why the practical rule is "UTF 8 everywhere, declared explicitly, at every boundary", HTML and matching HTTP headers, a database connection charset and column charset both on full UTF 8 (MySQL/MariaDB's legacy utf8 charset is a trap here, it caps at 3 bytes and silently truncates 4 byte code points like most emoji, so you want utf8mb4 specifically), and source/data files saved as UTF 8 rather than an OS default code page.

A subtler trap sits one layer down: some things that look like one character to a user are actually several code points glued together, an emoji plus a skin tone modifier, an accented letter built from a base letter plus a combining mark, a flag made of two "regional indicator" code points. This bundle is called a grapheme cluster, what a user perceives as one character. Naive string length or truncation logic that counts raw code points (or, in JavaScript's case, UTF 16 code units, which is what actually counts) can slice a grapheme cluster in half and corrupt it. You don't need to master the grapheme cluster algorithms; you need to know never to truncate user facing text at an arbitrary character count without a grapheme aware library, because "just cut it at 100 characters" is a landmine.

Foundation two: a locale is not a language. A language is what's spoken, English, Portuguese, Chinese. A locale is a language plus a bundle of regional and cultural conventions, identified by a standard tag format called BCP 47. and are the same language but disagree on date order (MM/DD vs DD/MM), currency symbol placement, and spelling ("color" vs "colour"). and disagree on vocabulary and some grammar. (Simplified script, mainland China) and (Traditional script, Taiwan) are "the same language" in a loose sense but use different characters entirely. "We support English" is therefore not a well formed requirement, it doesn't tell you whether to render or. Every later concept in this course, which translation to show, which plural rule applies, how to format a number, which way text flows, is looked up by locale, not by language, so collapsing the two is the seed of a huge fraction of the bugs that show up on every later rung.

Worked example.

A support ticket comes in: a Brazilian user's name field shows "JosÃ©" instead of "José" after saving. You trace the pipeline: the browser sends UTF 8 bytes correctly (confirmed in dev tools), the API accepts them fine, but the database connection was configured with a default charset of latin1. The database driver decoded the incoming UTF 8 bytes as Latin 1 characters on write, and re encoded them as UTF 8 on read, corrupting the round trip exactly once, at exactly that hop. The fix isn't a translation fix; it's flipping the connection charset (and confirming the column charset) to utf8mb4 and adding a round trip test with mixed script text (accented Latin + CJK + an emoji with a modifier) that would have caught this before a real user did.

Separately, that same product has a language field on the user's profile with values like english, spanish. A PM asks to "add English (UK) support." The field can't represent that, it's a language enum, not a locale tag, so the fix is replacing it with a BCP 47 tag (, ) sourced from, in priority order, an explicit user setting, then the browser's header, then a documented default. This single schema change is what lets every later rung (plural rules, date formats, currency) key correctly off "where is this person, not just what language do they read."

Self quiz.
Why is it wrong to say a mojibake bug is "a Unicode problem"? What's the more precise, more actionable way to describe it?
A teammate says "we only ship English, so we don't need to think about locale yet." What's the flaw in that reasoning, using vs as the example?
Why can't a translator, no matter how skilled, fix a string built as in code, and what category of gap does that failure represent (i18n or l10n)?

Part 2, Externalizing Strings: Message Catalogs & Extraction.

Handle: Text is data, not code, every visible string moves out of the source and into a catalog keyed by a stable ID.

The mechanism.

The single move that converts monolingual code into translatable code is externalization. Every human readable string leaves the source file and moves into a message catalog, a data file mapping a stable message key to a piece of text. Instead of code that says directly, the code says something like, and a runtime lookup fetches the actual text for whatever locale is active. This single change is what unlocks everything: a translator can now open fr.json, edit the string next to key editor.save, and never touch your codebase, and adding a tenth language means adding a tenth catalog file, not writing a tenth if branch.

Catalog format varies by ecosystem but the principle is constant. Common choices: flat or nested JSON, GNU's gettext files (older, widely supported across many languages, uses the source string itself as part of the lookup key in some workflows), and XLIFF (XML Localization Interchange File Format, the industry standard interchange format that translation vendors and translation management tools speak natively, so it shows up heavily at the workflow rung later in this course). Whichever format, the shape is the same: an ID, and text keyed to it, looked up by locale at runtime.

The counterpart to externalization is extraction: automated tooling that walks your source code, finds every call to your translation function (, whatever your library's convention is), and produces or updates the catalog automatically. This matters for two reasons. First, it proves completeness, you can run extraction and diff it against the catalog to prove nothing is hardcoded, rather than trusting engineers to remember. Second, it removes drift, a key referenced in code but missing from the catalog, or a key sitting unused in the catalog after the code path was deleted, both become mechanically detectable instead of silent rot.

This rung also raises a design question you'll live with for the life of the project: how do you name keys? Two dominant conventions. Namespaced/structural keys (checkout.cart.empty, editor.save.button) describe where the string lives in the product, are stable even if the English wording changes, and scale cleanly across a large app, but they're opaque to read in isolation, so tooling and translator context become more important. Source string keys (the key is the English text, e.g. ) are self documenting and low friction for small apps, but they break the moment two different UI locations need the same English wording translated two different ways (a "Post" button vs. the noun "Post", you'll meet this exact collision again at the gender/context rung), and they churn every key whenever a copywriter tweaks the English. Most production i18n setups at any real scale land on namespaced keys for this reason.

Worked example.

A mid size React app has grown organically: some strings are in a catalog already, but a code review finds hardcoded in three different components, plus a toast message built as a plain JS template literal with English words baked in. Running an extraction tool (most JS i18n libraries, i18next, lingui, ship one) against the source produces a report: it finds every call and generates a catalog diff, but it can't find the three hardcoded Cancel buttons because they never went through t in the first place, extraction can only see what's already externalized, it can't discover what wasn't. The team adds an ESLint rule ( or similar) that flags any raw string literal rendered in JSX, which does catch the three hardcoded buttons at lint time, closing the gap extraction alone couldn't close. This pairing, extraction tooling to keep the catalog in sync, plus a lint rule to catch strings that never made it into a t call at all, is the standard belt and suspenders setup, and it reappears at the governance rung (Part 10) as a CI gate.

Self quiz.
What's the difference between what extraction tooling can catch and what a "no hardcoded string" lint rule can catch, and why do you need both?
Give one concrete reason a large app would prefer namespaced keys (checkout.cart.empty) over using the English source text as the key.
A translator asks to edit a string without touching the codebase. What has to be true about how that string is stored for that request to be possible?

Part 3, The Concatenation Anti Pattern & Interpolation.

Handle: Never build a sentence with; hand the translator one whole message with named holes and let them move the pieces.

The mechanism.

Here's the trap that quietly ruins more translations than any other single mistake: building a sentence by concatenating translated fragments. Something like:

This looks completely harmless in English, and that's exactly the problem, it works in English because it hardcodes English word order and English grammar directly into the shape of the code. Other languages put the number somewhere else in the sentence, put the verb at the end, need the noun's form to change based on the number, or need the pieces reordered entirely, and the translator, handed three disconnected fragments ("You have", the number, "new messages") with no visibility into how they get glued together, cannot fix any of it, because the order is welded into your operators, not into anything they can edit. This is the exact mechanism behind the example from Part 1, it's the same bug, generalized.

The rule that fixes it is absolute and simple to state: one message equals one complete sentence, translated as a single unit. The correct tool for the variable part is interpolation: instead of assembling fragments, you write the message as one whole template containing named placeholders. In code. In the catalog. The translator receives the entire sentence, sees exactly where sits, and is free to move it anywhere their language's grammar demands, including changing the verb, the article, or the surrounding words to agree with it.

Two details matter about the placeholders themselves. First, they must be named, not positional ( and, not and ), a translator staring at a bare has no idea what value fills it, while is self documenting even without extra context. Second, named placeholders let a translator reorder them freely: in English can become a translation that puts before if the target grammar wants that, because the placeholder is a semantic hole, not a fixed position in a sequence.

This rung is as much a mindset shift as a technique. Once it clicks, you stop thinking of UI text as "assembling a string" and start thinking of it as "writing a message with holes that the localizer fills in and rearranges." Every richer mechanism later in this course, plural branches, gender branches, date formatting, is just a fancier kind of hole inside the same whole message template. Nothing above this rung ever goes back to concatenation; it just adds more sophisticated things that can live inside.

Worked example.

A notification feature originally reads:

This is four separate translated fragments stitched with commas and a raw. Rewritten as one message with named holes:

Now a German translation can restructure the whole sentence around its own grammar, verb placement, capitalization rules for nouns, whatever German needs, while and stay exactly where the translator decides to put them, still correctly filled at runtime. The English source string is also now something a copywriter can review and revise as one coherent sentence instead of four scattered fragments spread across the codebase.

Self quiz.
Why does work in English but break for most other languages, what specifically does the operator bake in that shouldn't be baked in?
Why are named placeholders  preferable to positional ones, for a translator who has never seen your codebase?
If plurals, gender, and dates are all "richer kinds of holes" inside the same interpolation mechanism, what does that tell you about the underlying skill you're actually building at this rung?

Part 4, Pluralization & ICU MessageFormat.

Handle: How many plural forms a sentence has is a fact about the language, so it lives in the message (ICU plural), never in your if.

The mechanism.

You already know the bug, even if you've never named it:

This works, but it works for exactly one language's plural system, and English happens to have the simplest one on Earth: two forms, split cleanly at the number 1. The moment this pattern reaches a translator working in Polish, Arabic, or Russian, the check is simply a lie about how their language works.

The reframe this rung is built on: pluralization is not a UI feature you implement, it's a grammatical fact you look up. Every language has a fixed, enumerable set of plural categories, and which category a given number falls into is determined by rules that are already documented and standardized, not something a developer invents. The shared, versioned dataset that holds these rules is the Unicode CLDR (Common Locale Data Repository), the same dataset that browsers, phones, and every serious i18n library draw from for dates, currency, and RTL flags too; it recurs constantly throughout this course. CLDR defines up to six plural categories: zero, one, two, few, many, other. Critically, the category names are mnemonic labels, not descriptions, few doesn't mean "a small number" in any language independent sense; it's an opaque bucket whose actual numeric boundaries are fixed per language and often don't match English intuition at all. English uses only one (the number 1) and other (everything else, including 0 and 2.5). Polish uses one, few, many, other, with few covering 2 through 4, many covering 5 through 21, and then the pattern repeating (22 24 are few again). There is no ternary, and no hand written if else chain, that expresses that correctly, not because it's technically hard to code, but because it's not the developer's information to encode. It's linguistic data, and it belongs in CLDR, consulted at runtime, never guessed at in application code.

The syntax that carries this into your catalog is ICU MessageFormat, the de facto standard for messages that branch. A plural entry looks like this:

count is the placeholder variable being tested (same named placeholder mechanism as Part 3). plural tells the formatter "branch using this locale's CLDR plural rules for this number." and are literal blocks, one per category the current locale actually needs; English needs exactly two, but the Polish catalog entry for the identical key needs four branches, because Polish structurally requires more of them:

Same key, same placeholder, structurally different template, because the language, not the developer, decides how many branches exist. inside a branch is shorthand for the formatted number itself, so you never re interpolate count by hand (doing so both risks drift from the number actually tested and bypasses number formatting like thousands separators, which is covered properly in Part 6). Your application code never knows or cares how many branches a given locale's entry has, it hands the formatter a locale and a count, and gets back the correct string; in JavaScript this resolution runs on Intl.PluralRules under the hood, but you almost never call that API directly, your i18n library's t/plural wraps it.

One category is worth flagging on its own: other is mandatory in every CLDR locale, it's the guaranteed fallback for any number that falls outside a language's more specific categories, and for locales you haven't fully translated yet. And zero is commonly misunderstood: it's a grammatical form some languages (Arabic, Latvian) use for the literal number 0 within a sentence, it is not a hook for "no items, show an empty state." Empty state copy is a separate string, driven by product logic, not by CLDR.

Worked example.

A notifications feature needs "N unread messages." Source (English) catalog entry:

Application code calls the formatter identically regardless of locale:

For en, count 1 becomes; count 5 becomes. Once translated into Polish, the same key gains few and many branches the English source never had:

For pl, count 2 resolves to few becomes; count 5 resolves to many becomes. Notice the developer wrote the formatter call exactly once and never touched it again, every branch, in every language, lives entirely inside the catalog.

Self quiz.
Why is "Polish few means a small number" a wrong mental model, even though it's a natural guess from the English word "few"?
What is the one plural category every CLDR locale is guaranteed to define, and what does the formatter do with it when no more specific category matches?
A teammate argues "we only ship English, so we don't need to worry about few/many branches in our catalog structure." What breaks the day the product localizes into Russian, and whose fault is it, the translator's or the original catalog design's?

Part 5, Gender, Context & select.

Handle: English collapses distinctions other languages need, so pass the branching variable (ICU select) and never make a translator guess what a lonely word means.

The mechanism.

Two separate problems live at this rung, both stemming from the same root cause: English hides distinctions that most other languages are grammatically forced to make explicit.

Problem one: grammatical gender and agreement. "Welcome, name " might need a masculine or feminine form of "welcome" depending on the named person's gender; " name shared a photo" might need the verb itself to inflect based on the sharer's gender. English shrugs, "welcome" and "shared" don't change. French, Spanish, Russian, Hebrew, and Arabic do not get to shrug; their grammar requires agreement. ICU MessageFormat's answer is the select construct, structurally a sibling of plural from Part 4 but branching on an arbitrary category instead of a number:

Two disciplines are non negotiable here. First, you must supply the branching data, the code has to pass an actual gender value in, sourced from wherever your product legitimately knows it (a user profile field, never guessed from a name). Second, an inclusive other branch is mandatory, both because some users won't have a specified gender and because forcing a binary choice on every message is itself a design failure for many products; other should read naturally, not as a degraded fallback, "They updated the document" is a perfectly normal English sentence, not an error state.

Problem two: context and disambiguation. The identical English source string can mean genuinely different things depending on where it appears: "Post" the button people click vs. "Post" the noun referring to a blog entry; "May" the month vs. "may" the verb of permission; "Open" a state descriptor vs. "Open" a command. A translator staring at the bare word "Post" in a catalog file has no way to know which meaning applies, and in most other languages, those two meanings translate to completely different words, so guessing wrong isn't a stylistic nitpick, it's a wrong translation shipped to production. Two mechanisms fix this, and you need both. The structural fix is distinct keys per meaning, never collapse two different meanings onto one key just because the English text happens to be identical (post.action.button vs. post.noun.label, not one shared key doing double duty). The informational fix is translator context: comments and message descriptions extracted alongside the string ("this is a button label triggering the publish action," "this is the noun for a single blog entry in a list"), plus screenshots or in context translation tools that let a translator see where and how the string actually renders before they commit to a word.

This rung is where "translator" stops being an abstract downstream step and becomes a real, non omniscient collaborator you're designing for. Every earlier rung assumed the translator had enough information to do their job correctly; this rung is where you actively verify that assumption instead of just hoping it holds.

Worked example.

A social feed feature has two uses of the English word "Follow": a button ( as an imperative verb, click to start following someone) and a status label (, no wait, actually the status uses "Following," so this pair doesn't collide), a cleaner real collision: "Like" the button (verb, imperative, "tap to like this") vs. "Likes" the count label (noun, "42 Likes"). If both are extracted under a shared key because the source text overlaps, a French translator has no way to know one needs (the idiomatic verb phrase button label) and the other needs used as a noun count differently pluralized. Splitting into social.button.like (with a translator comment: "button label, imperative, appears on a post card, triggers the like action") and social.count.likes (with comment: "count label showing total likes, e.g. '42 Likes', uses plural rules from Part 4") gives the translator everything needed to produce two correct, distinct translations instead of one guessed compromise.

For the gender case: a "shared a photo" activity feed message is rewritten from a flat to:

In English this looks pointless, all three branches read identically, because English doesn't inflect "shared" by gender. But the structure now exists for a Spanish translation to write unchanged (Spanish doesn't inflect this particular verb by subject gender either, as it happens) while a different message elsewhere in the same app, one that does need gendered agreement in Spanish, like an adjective describing the user, has the branching data available to use.

Self quiz.
Why is providing an other branch in a select gender construct not just a technical requirement but also a product design necessity?
Two UI strings both read "Open" in English, one is a button, one is a status badge. What two things does a translator need in order to translate them correctly, and which one is structural vs. informational?
Why can't a translator infer a string's intended meaning just by reading the English word in isolation, even when it seems obvious to the developer who wrote it?

Part 6, Locale Aware Dates, Numbers & Currency.

Handle: A number, date, or price is a machine value stored raw and formatted only at the edge, by CLDR/Intl, for the user's locale, never by your string code.

The mechanism.

Text isn't the only thing that varies by locale, every formatted value does too, and the failure mode is structurally identical to the concatenation anti pattern from Part 3: baking one locale's conventions directly into code. in the US is in Germany and in France (different decimal separators, different grouping separators, even different grouping characters). reads as March 4th to an American and as April 3rd to almost everyone else on Earth, the same digit sequence is a genuinely different date depending on locale, not just a different display. needs the right symbol, the right position (before or after the number, locale dependent), and the right decimal conventions for the specific currency, which don't uniformly follow the surrounding locale's number formatting (the Japanese yen has no minor unit at all; most currencies have two decimal digits; a few have three).

Hand rolling any of this, string manipulation, a fixed format string, manually inserting a $, is the numeric equivalent of concatenating translated fragments. It works for exactly one locale and silently breaks for every other one, and worse, it often breaks silently correctly looking: isn't an error message or a garbled string, it's a plausible looking wrong date that a user might act on without noticing.

The discipline that fixes this is to delegate all value formatting to a locale aware library driven by CLDR, the same dataset that supplied plural rules in Part 4 also carries number, date, and currency formatting conventions per locale. In the browser and in Node, that's the Intl family of APIs: Intl.NumberFormat, Intl.DateTimeFormat, Intl.RelativeTimeFormat ("3 days ago" / "in 2 hours," itself locale and grammar sensitive), Intl.ListFormat ("Alice, Bob, and Carol" vs. the Oxford comma less or differently conjoined equivalents elsewhere). Every serious platform has an equivalent (ICU underlies most of them directly). You pass the locale and a description of what you want, a currency amount in USD, a medium length date, a percentage, and the library returns a correctly formatted string for that place: separators, symbols, digit shapes (some locales use non Western digit glyphs), calendar quirks, all handled by data you didn't have to encode.

Two rules anchor this rung and both generalize a rule you've already seen. Format at the edge: store canonical machine values, a number, an ISO 8601 date string or timestamp, a currency amount as a number plus a separate currency code field, and format only for display, as late as possible, using the viewer's locale at render time. This is the same "store the neutral value, apply the locale specific presentation only when rendering" pattern as message catalogs storing keys instead of pre rendered English. Never parse a formatted string back as if its format were fixed, a value that was displayed as for one user cannot be safely re parsed assuming that order, because the same digits mean something different for a different locale; if you need the value again, you should already have the canonical form stored, not be reverse engineering it from a rendering.

Currency deserves one extra warning beyond ordinary number formatting: amount and currency code are both data you must carry together, and formatting only ever chooses the presentation, it never performs conversion. Intl.NumberFormat with a currency style will render as or correctly depending on locale, but it has no idea whether means US dollars or Japanese yen unless you also pass the currency code, and it will never convert USD to EUR for you; that's an entirely separate exchange rate concern your business logic owns.

Worked example.

An expense report feature originally formats a total like this:

This hardcodes the dollar sign, hardcodes the position (prefix), hardcodes comma grouping, and hardcodes two decimal digits, four separate locale assumptions welded into one regex. Rewritten:

For, becomes. For, same amount and currency becomes (note: still USD, just formatted with German grouping/decimal conventions and symbol placement, this is the amount/currency vs formatting distinction in action; converting the value to euros would be a completely separate step). For, becomes (no decimal digits, the formatter already knows yen has no minor unit; the original hand rolled code would have wrongly forced onto it).

Self quiz.
Why is a more dangerous bug than a garbled string or an error message?
What's the difference between "amount" and "currency" as data, and why must Intl.NumberFormat be given both to render a price correctly?
What specifically goes wrong if you store a value as an already formatted string  instead of a canonical number plus currency code, think about what a later screen, in a different locale, would need to do with it.

Part 7, Timezone Correct Time Display.

Handle: Store the instant in UTC, render it in the viewer's IANA zone, because "what day is it" is a question only a location can answer.

The mechanism.

Dates and times earn their own rung because they hide the nastiest bug category in this whole discipline: a bare timestamp is meaningless without knowing what time zone it's being interpreted in, and the same instant is a different wall clock time, and sometimes a different calendar day entirely, depending on where the viewer stands. This is a different problem from Part 6's formatting concern; formatting decides how a date looks, timezone decides which moment a stored value even refers to.

The load bearing rule is: store in UTC, display in the user's zone. Persist an unambiguous instant, UTC, or ISO 8601 with an explicit offset, and convert to the viewer's specific IANA time zone identifier (, never a bare offset like ) only at the moment you render it. If instead you store a "naive" local time with no zone attached (just and an implicit assumption about whose clock that is), you have permanently thrown away the information needed to ever display that moment correctly to anyone else, or even correctly to the same person after they travel.

Three complications separate a working implementation from a broken one, and each is where seniority actually shows up in code review.

Daylight Saving Time means a zone's UTC offset isn't constant through the year, and it isn't even constant across years, because the rules themselves are set by political decree and change periodically (a country can abolish or adopt DST, or shift its transition dates, with real world notice periods measured in months). This is exactly why you use the maintained IANA time zone database (the "tz database," updated multiple times a year to track real world political changes) rather than hardcoding an offset, correctly resolves to UTC 5 in January and UTC 4 in July, and continues resolving correctly after the next DST rule change without a code deploy, because the database updates independently of your application logic.

"What day is it" is a zone relative question, not an absolute one. A report that buckets events "by day", daily active users, a due today filter, a "created this week" query, gives genuinely different, both correct answers for a user in Los Angeles and a user in Tokyo, because midnight happens at different UTC instants for each of them. There is no locale independent answer to "is this due today"; the question only has an answer once you fix whose today you're asking about.

Offsets aren't always whole hours. India is UTC+5:30, Nepal is UTC+5:45, code that assumes offsets are always round hours (common in hand rolled date math) will silently produce wrong times for a meaningful fraction of the world's population.

A final distinction, subtle but essential: an absolute instant (a log timestamp, "this payment was captured at exactly this moment", the same instant for everyone, everywhere) is a fundamentally different kind of value from a floating local time ("the daily standup is at 9:00 AM," meaning 9am wherever each attendee happens to be, not one fixed UTC instant that gets converted per viewer). These two need to be stored and rendered with opposite logic: an absolute instant is stored once in UTC and converted per viewer at render time; a floating local time is stored as a wall clock time with no fixed UTC equivalent at all, and is re anchored to each viewer's own current zone at render time, a recurring "9 AM standup" should still say 9 AM to someone who changes time zones, not shift to whatever 9 AM in the original zone now converts to. Conflating these two is a common, subtle production bug: treating a recurring calendar event as an absolute instant makes it drift to the wrong local hour for travelers; treating a payment timestamp as a floating local time makes financial records ambiguous across zones.

This rung deliberately stays at the display and storage discipline level; the deep mechanics of DST edge cases, leap seconds, and calendar arithmetic belong to a dedicated timezone focused study guide (cross linked as in the parent ladder this course summarizes), what you need here is the i18n specific framing: locale tells you how to format, timezone tells you which moment you're even formatting, and they are independent axes that both have to be right.

Worked example.

A support dashboard shows "Ticket opened: 2026 03 04 14:30." A customer in Tokyo and a support agent in Chicago both look at the same ticket and both see this exact string, because it was stored as a naive local time with no zone information, inheriting whatever server timezone happened to write it. The Tokyo customer reads it as their own local 2:30 PM; it was actually captured at 2:30 PM Chicago time, which is 4:30 AM the next calendar day in Tokyo. Neither party can tell there's a problem because the string looks complete and plausible to both of them.

The fix: store the instant as UTC (, assuming the Chicago capture happened during CDT, UTC 5, the point standing regardless is that the stored value carries an explicit, unambiguous UTC anchor). At render time, the dashboard converts that UTC instant into each viewer's own IANA zone: the Chicago agent sees "2:30 PM CDT," the Tokyo customer sees "4:30 AM JST (next day)", both correct, both derived from one shared, unambiguous stored instant, with the day itself correctly differing between them because it genuinely is a different calendar day in each place at that moment.

Self quiz.
Why does storing "2026 03 04 14:30" with no timezone attached make it impossible to ever correctly recover the right moment, even if you later find out which server wrote it?
Why is a hardcoded offset a worse choice than an IANA zone identifier like, specifically with respect to DST and future political rule changes?
A recurring "9 AM daily standup" and a "payment captured at" timestamp both involve a time. Why do they need to be stored and rendered with genuinely opposite logic?

Part 8, RTL & Bidirectional Layout.

Handle: Direction is a property of the locale, not your CSS, write to start/end, flip one dir, and let the layout mirror instead of hardcoding "left."

The mechanism.

Arabic, Hebrew, Persian, and Urdu are written right to left, and supporting them is not fundamentally a translation task, it's a layout task, and most codebases fail it because direction gets hardcoded into CSS from day one. In an RTL locale, the entire interface needs to mirror: text aligns right, the reading order reverses, a "back" navigation chevron points right instead of left, a progress bar fills leftward, a checkbox sits to the right of its label instead of the left, and any padding or margin that was conceptually "on the left" needs to become "on the start", a direction relative concept, not a fixed physical side.

Three distinct mechanisms cooperate here, at three different scopes, and most RTL bugs come from conflating them.

Document/element direction, the dir attribute. This is a coarse, structural switch: setting on (or a locale specific subtree) flips the browser's default rendering, text alignment defaults to right, block layout mirrors, form controls mirror. It's an HTML attribute rather than pure CSS (there's a CSS direction property too, but dir is preferred because it also sets the base direction for the bidi algorithm below, which CSS alone doesn't).

Logical CSS properties. Historically CSS was written in physical terms. Every one of these is wrong under unless separately overridden. Logical properties replace the physical axis with a flow relative one: instead of, instead of, instead of, instead of left. Write once, and it resolves to under and under, automatically, with zero per locale override files and zero JavaScript flip logic. This is the mechanical core of the entire rung: write the layout once, in logical terms, and the single dir flip does the mirroring for you.

The Unicode Bidirectional Algorithm (UBA). This operates inside a single line of text, a different scope from the box level mirroring above. Real RTL text is rarely pure RTL, an Arabic sentence containing an English product name, a Hebrew string with an embedded phone number. Every character has an implicit bidi class (strongly LTR, strongly RTL, or neutral/weak, digits and punctuation are neutral), and the UBA walks a line and works out which runs need to visually reverse and which stay put, reconciled against the paragraph's base direction (which is exactly what dir supplies). You essentially never implement this yourself, the browser's text renderer runs it, but you need to know it exists, because it explains a behavior that looks like a bug and isn't: a number embedded in RTL text stays left to right ( never renders as ) while the RTL words around it still flow right to left. When the algorithm hits an ambiguous boundary, commonly a dash, colon, or parenthesis next to a number, you get visibly wrong ordering, which is what Unicode's directional hint characters (LRM, RLM, and the FSI/PDI isolate pair, or the HTML element) exist to fix by giving the algorithm an explicit steer.

A concept adjacent to but distinct from RTL, which disproportionately gets tangled up with it during testing because both surface as "the translated build looks broken": text expansion. German and Finnish strings routinely run 30 40% longer than their English source for equivalent meaning; Arabic headline text often needs more horizontal room too, partly because Arabic has no letter case compression trick equivalent to English all caps. A button sized with a fixed to fit "Save" will truncate or overflow once it becomes "Enregistrer" or a longer Arabic phrase, this is a layout flexibility bug, not a direction bug, and it affects LTR languages just as much as RTL ones, but it gets caught in the same "does the localized build look right" testing pass. The fix mirrors the logical properties discipline: instead of fixed width, flexible grid/flex layout instead of fixed columns, and testing against the longest realistic string rather than the English source.

Finally: not everything should mirror, and blind "flip everything" scripts create bugs of their own. Navigational chevrons and item ordering follow reading direction and should flip. Media playback controls (play/pause/skip), progress bars and scrubbers, brand logos, and numerals generally should not flip, they're grounded in a universal or physical convention (motion, identity, media transport) rather than in reading direction. Apple's Human Interface Guidelines and Google's Material Design both publish explicit mirroring tables; the judgment call is real and worth checking against platform convention rather than a blanket rule.

Worked example.

A toolbar is styled with on the search bar and on the avatar menu, and the team ships for Arabic. The layout does not mirror, the search bar keeps its 16px gap on the physical left regardless of dir, because is a physical property that ignores direction entirely; only would have resolved differently under rtl. The fix is a full audit and convert pass: grep for, and convert each hit to its logical equivalent (, restructuring floats into flexbox where possible). After the conversion, the identical flip that failed before now correctly mirrors the whole toolbar with no additional per locale CSS file.

Separately, a checkout page displays a Hebrew confirmation sentence containing a credit card number and an English payment provider brand name. The Hebrew words correctly flow right to left following the page's base direction; the digits of the card number stay in normal left to right order (numerals are a neutral/weak bidi class, rendering LTR regardless of surrounding context); the English brand name also renders left to right internally (a strong LTR run), but exactly where that LTR run sits within the surrounding RTL sentence is what the UBA resolves by looking at the neutral characters (spaces, punctuation) around it. If a dash next to the card number causes the algorithm to misplace it, wrapping the number in gives an explicit isolation hint rather than fighting the ordering with manual character insertion.

Self quiz.
Why does setting on alone fail to fix a page built with / throughout, what's the specific mechanical reason those properties don't respond to dir?
A button holding "Save" is styled with a fixed. Once localized, this can break two different ways that look similar in a screenshot but need different fixes. What are they, and why are they actually unrelated bugs?
Name one UI element that should mirror in RTL and one that shouldn't, and state the general principle that decides which category an element falls into.

Part 9, The Translation Workflow, Fallback Locales & Content vs UI Strings.

Handle: Translation is a supply chain (source becomes TMS becomes memory becomes catalog) with a fallback chain behind it, and UI strings and body content ride different pipelines.

The mechanism.

Every rung so far has quietly assumed the translations already exist in the catalog. This rung is both the pipeline that actually produces them and the runtime behavior that has to survive their gaps.

The translation workflow, as an actual supply chain. Developers write source language strings into the catalog (Part 2's externalization). Extraction tooling pushes new and changed strings to a TMS, a translation management system, which is the operational hub translators actually work in. Translators draft target language strings, aided by two accelerants that matter a lot at any real scale: translation memory (a database of previously translated segments that gets fuzzy matched against new strings, so "Save changes" translated once doesn't get re translated from scratch every time it reappears in a new feature) and a glossary/termbase (an enforced list of how specific product or domain terms must be translated consistently, "workspace," "dashboard," your product's proper nouns, so two different translators, or the same translator six months apart, don't drift into inconsistent terminology). Completed translations flow back into the catalog and ship with the next release. The standard interchange format moving strings in and out of a TMS is XLIFF (introduced in Part 2), because it's what most translation vendors and tools speak natively regardless of your app's own catalog format.

Two operational disciplines keep this loop functioning at team scale rather than becoming a bottleneck before every release. String freeze: a cutoff point before a release after which source strings stop changing, giving translators a stable target instead of chasing a moving one. Continuous localization: instead of a big bang translation push before every release (which recreates the freeze problem constantly and creates release blocking dependencies on translator turnaround), strings flow to the TMS continuously as they're written, and translations flow back continuously as they're completed, turning localization from a project phase into a background process. Both disciplines depend on the same underlying design choice from Part 2: stable keys and good translator context (comments, screenshots) mean less has to be re negotiated every cycle.

Fallback locales and locale negotiation. A user's browser requests, but your product only ships a generic pt catalog, or ships but is missing one specific key because a translator hasn't gotten to it yet. The system needs a fallback chain: becomes pt becomes a documented default (usually the source language, en). This isn't optional plumbing, without it, a missing key either renders blank (invisible, confusing) or renders the raw key itself (checkout.cart.empty shown literally to a user, which is arguably worse because it looks like a bug rather than a gap). A well built fallback chain degrades gracefully to a readable language instead. Adjacent to this is locale negotiation: matching a user's header (an ordered preference list, e.g. ) against the actual set of locales your product ships, and picking the best available match rather than either the first listed preference blindly or your default blindly.

Content vs. UI strings, two different pipelines, not one. Your UI chrome, buttons, labels, error messages, tooltips, is a bounded, enumerable set living in message catalogs, owned by engineering, extracted mechanically, and flowing through the TMS pipeline just described. But user generated and editorial content, CMS articles, product descriptions, help center pages, user comments, is fundamentally unbounded, changes continuously outside any release cycle, and needs a different pipeline entirely: typically a CMS with per field locale variants, an editorial workflow with human review, and sometimes machine translation as a first draft with human post editing rather than a message catalog key at all. This distinction isn't a technicality, trying to force an evolving 2,000 word article into a message catalog key (versioned with your app releases, extracted like a button label) or, in the other direction, trying to route a UI button label through a CMS built for editorial review, is a recurring architecture mistake. The tell is usually cadence and ownership: if a string changes on an engineering release cycle and is owned by engineering, it's a catalog string; if it changes on an editorial cadence and is owned by content/marketing, it needs the CMS pipeline instead.

Worked example.

A product ships en, es, and. A new feature ships a string that, due to a TMS sync delay, hasn't been translated into yet. A user with browser preference loads the page. Locale negotiation matches as the best available exact match for the locale (not necessarily every key). For the specific missing key, the fallback chain kicks in: the app looks for the key in (not found), falls back to a generic pt catalog if one exists (also not found, since the product only ships specifically, not a generic pt), and finally falls back to en (found), the user sees this one string in English inside an otherwise fully Portuguese interface. That's the intended, graceful degradation: one readable but untranslated string, not a blank space and not a raw feature.newBadge.label key rendered literally.

Separately, the same product has a marketing blog with long form articles. Early on, an engineer proposes storing article bodies as entries in the same JSON message catalog used for UI strings, reasoning "it's just text, and we already have a translation pipeline." This breaks almost immediately: articles are edited far more often than a release cycle allows, are owned by content editors who don't have (and shouldn't need) codebase access, don't benefit from translation memory fuzzy matching the way short reused UI strings do, and don't need extraction tooling scanning for hardcoded strings, a 2,000 word article isn't "hardcoded," it's supposed to live in a content system. The fix is routing articles through the CMS's own locale variant mechanism instead, with the message catalog pipeline reserved strictly for UI chrome.

Self quiz.
Why does a fallback chain ( becomes pt becomes en) produce a better user experience than either rendering nothing or rendering the raw catalog key when a translation is missing?
What's the practical difference between translation memory and a glossary/termbase, what problem does each one solve?
Give the "tell" that distinguishes a string that belongs in a message catalog from content that belongs in a CMS, in terms of cadence and ownership rather than just "is it long."

Part 10, Testing, Pseudo localization & i18n as a Governed System.

Handle: Pseudo localize to make i18n bugs visible before a translator exists, then wire the discipline into CI so English only code can't merge.

The mechanism.

Every rung in this course composes into a system that has to stay internationalized under the ordinary pressure of a shipping team, because relying on each individual engineer to remember nine separate disciplines on every single PR is exactly how a product silently regresses back toward English only, one rushed commit at a time. This final rung is about making that regression structurally hard rather than merely discouraged.

Pseudo localization is the signature technique, and it solves a real chicken and egg problem: you want to catch i18n bugs before a translator exists to catch them for you, on your own machine, in a language you can read. A pseudo localization tool generates a fake locale by transforming your source strings through a small set of deliberate distortions, without any actual translation involved:
Accenting every character, Account becomes something like. This does two things at once: it instantly reveals any string that isn't accented on screen, which means it wasn't run through your catalog/formatter pipeline at all, a hardcoded string, caught visually, in seconds, with zero translator involvement.
Padding length by roughly 30 40%, deliberately mimicking the text expansion behavior from Part 8's German/Arabic example, so a layout bug that would only surface after a real translation ships gets caught in pseudo loc instead, on day one, by whichever engineer is looking at their own screen.
Bracketing the whole string, so truncation and clipped concatenation become visually obvious: if you ever see a stray with no matching, something got cut off or a string got assembled from fragments the pseudo loc pass couldn't see as one unit (which, not coincidentally, is also a symptom of the Part 3 concatenation anti pattern resurfacing).

The result: pseudo loc turns i18n bugs into visible, immediately reproducible bugs, on a developer's own machine, without needing a translator, a second language, or a second reviewer, which is exactly why it belongs early in a development cycle rather than as a pre release checklist item.

Governance is what makes the whole discipline durable rather than aspirational. The mature state isn't "the team knows the rules", individual knowledge decays under deadline pressure and turnover. It's an i18n by default framework paired with automated gates that structurally block regressions:
Lint rules that fail CI on a hardcoded string, the ESLint rule pairing introduced back in Part 2, now wired as a merge blocking check rather than a suggestion.
Extraction wired into the build so the catalog literally cannot drift from the source, a build that references a key with no catalog entry, or a catalog entry for a key no longer referenced, fails rather than merges silently wrong.
Pseudo loc and RTL as testable, screenshot diffable states, treating the pseudo locale and an RTL locale (Part 8) as real automated test targets, with visual regression diffing, not just a manual QA pass someone might skip under deadline pressure.
A defined ownership model spanning three distinct groups introduced piecemeal across this course: engineering owns the i18n plumbing (catalogs, extraction, formatting APIs, RTL layout, Parts 2 through 8); localization/vendors own the translations flowing through the TMS (Part 9); content owns the editorial pipeline for unbounded content (also Part 9). Confusing these ownership boundaries, an engineer hand editing a translation, a translator being handed raw source code, is where process breaks down even when the technical architecture is sound.

Mastery at this rung also means owning the strategic frame, not just the mechanical one: which locales are worth investing in and why (a cost benefit call, not a purely technical one), what the marginal cost of adding a new language actually is once the i18n plumbing is solid (it should be close to "translator cost only," which is the entire payoff of doing Parts 1 through 8 correctly), how translation quality gets measured (linguistic QA passes, in context review using the same tooling that gives translators screenshots), and how external requirements, an RTL market opening up, a currency your formatting layer doesn't yet support, a data format regulation in a new jurisdiction, turn into a scoped engineering roadmap item rather than a fire drill. The end state mirrors every other "governed system" maturity model: an organization where shipping un internationalized UI is harder, structurally, than shipping the internationalized version, not because everyone remembers the rules, but because the tooling won't let the shortcut merge.

Worked example.

A team ships a new settings page. In development, an engineer hardcodes one label, meaning to externalize it "before merge" and forgetting. Two independent safety nets exist, and this walks through what happens if each fires (or doesn't):

Without governance: the PR merges. The English build looks fine (hardcoded English text and translated English text are visually identical). Weeks later, during the next translation cycle, a translator opens the catalog, doesn't find a key for this label anywhere, and either the label ships in English inside an otherwise French settings page (confusing, unprofessional, easy to miss in a busy interface) or a QA pass catches it manually, late, expensively, right before a release.

With governance: the lint rule (raw string in JSX detector) fails the PR at CI time, before merge, with a specific file and line number, the fix costs one line of code, at the cheapest possible point in the lifecycle. Separately, even if that specific lint rule had a gap, the pseudo localization build would render this one label as plain Notifications while every correctly externalized string around it renders as, the visual mismatch is immediately obvious to anyone glancing at the pseudo loc screenshot in a routine visual regression check, with no translator, no second language, and no late cycle fire drill required.

Self quiz.
What specific visual signal does pseudo localization use to reveal a hardcoded string, and why does that signal work without needing an actual translator?
Why does "extraction wired into the build" (a CI gate) provide a structurally different guarantee than "extraction tooling exists and the team knows to run it" (a manual step)?
In the three way ownership model (engineering / localization vendors / content), which group owns a mistranslated button label versus a stale marketing blog post in the wrong language, and why does routing each through the other group's pipeline cause real process breakdown, not just inefficiency?

Closing thread.

Read top to bottom, the ten parts trace one continuous argument. Part 1 establishes that text and place are both structured data (Unicode, BCP 47), not loose conventions. Parts 2 and 3 get every string out of code and into whole, holed templates instead of concatenated fragments. Parts 4 and 5 fill those holes with the two richest kinds of linguistic branching, count and gender/context, always as data in the catalog, never as logic in code. Part 6 extends the same "format only at the edge" discipline from text to numbers, dates, and money. Part 7 adds the one axis that isn't about language at all, the viewer's physical location in time, and shows why it needs the same "store neutral, render local" treatment. Part 8 turns from values to layout, showing that RTL is geometry, not vocabulary. Part 9 zooms out from any single string to the supply chain that produces translations at scale and the runtime behavior that survives their gaps. Part 10 closes the loop by making all nine previous disciplines self enforcing rather than something a tired engineer has to remember on a Friday afternoon.

The single sentence this whole course exists to justify: an internationalized product is not "translated", it's built so that translation, formatting, direction, and time zone are all late bound decisions made from data supplied per place, rather than choices frozen into the code by whoever happened to write the first version in one language.


Part 5. Locale And Unicode Foundation.

Locale, Unicode & the i18n/l10n Split.
Text is bytes that must survive as UTF 8, a locale is a who and where (not a language), and i18n (build the capability) is a different job from l10n (supply a place's content).

Tier: 1/10 Locale, Unicode & the i18n/l10n Split Lesson handle:

Intuition.

Picture a support ticket: a user in Brazil says a name field mangled "José" into "JosÃ©" the moment it round tripped through your API. Nothing about pluralization, translation, or layout is involved yet, this is a foundation crack. Somewhere between the browser, the network, the database, and the screen, someone assumed text was a fixed width string of familiar characters, and someone else assumed it was a raw byte stream in a different encoding. Both assumptions are wrong, and the bug shows up as garbage characters ("mojibake") long before anyone gets to write a single translated sentence.

This lesson is about fixing the ground before you build the house. Two ideas, learned together because they're usually confused together:
Unicode/UTF 8 is a data integrity problem. Text must survive being stored, transmitted, and displayed without corruption, regardless of which human language it represents. This isn't an i18n nicety, it's the same category of bug as an off by one error or a dropped transaction. It matters even if your product will only ever ship in English, the moment a user can type their own name.
A locale is not a language. It's a who and where: a language paired with a region and (optionally) other preferences, expressed in a standard format (BCP 47, e.g., ). Two people who both "speak English" may disagree on date order, currency symbol, and even spelling (color vs colour) because they're in different locales. Conflating "language" with "locale" is the seed of half the i18n bugs you'll see later in this guide.

Once those two ideas are solid, the rest of the ladder, catalogs, plurals, dates, RTL, is just applying them consistently. Skip this lesson's discipline and every later lesson inherits a foundation crack.
Common misconception: "Our app only ships in English, so encoding doesn't matter yet." Encoding correctness is not an i18n feature you add later, it's baseline data integrity. An English only app with a column, a latin1 database connection, or a hand rolled string truncation function will corrupt a user's name, a pasted emoji, or an address the first time non ASCII text enters the system, with zero translation involved.

What's actually happening.

Text is bytes, and someone has to agree on the mapping.

A computer stores text as a sequence of bytes. To turn those bytes back into characters, every system touching the text, the browser, the HTTP layer, the application, the database driver, the database column itself, the file on disk, the log pipeline, has to agree on the encoding: the rulebook that maps byte sequences to characters.

Unicode is the character set: a single, enormous catalog assigning every character in (almost) every writing system a unique number, called a code point (e.g. for "é", for 😀). Unicode itself doesn't say how to store those numbers as bytes, that's the job of an encoding.

UTF 8 is the encoding that has effectively won for text interchange. It maps code points to a variable number of bytes (1 to 4), is backward compatible with ASCII (any pure ASCII file is already valid UTF 8), and is the default or required encoding for HTML5, JSON, most modern APIs, and most databases' recommended configuration.

The bug in the intuition example, "José" becoming "JosÃ©", is a textbook symptom: UTF 8 bytes for "é"  got decoded as if they were Latin 1 (a single byte encoding where is "Ã" and is "©"). The bytes never changed; the interpretation did, at some boundary where the encoding assumption flipped. This class of bug is called mojibake, and it is caused exclusively by an encoding mismatch somewhere in the pipeline, never by "the language being weird."

One wrong charset assumption at any single hop corrupts the text, encoding must be UTF 8 end to end, not just at the edges.

The practical rule: UTF 8 everywhere, declared explicitly, at every boundary. That means:
HTML: and the HTTP header both saying.
Database: the connection charset and the column/table charset both set to a full UTF 8 variant (MySQL/MariaDB famously has a legacy utf8 charset that is NOT full UTF 8, it caps at 3 bytes and silently truncates 4 byte code points like most emoji and some CJK extension characters; you want utf8mb4).
Files: save and read source files and data files as UTF 8, not the OS default (Windows has historically defaulted many tools to a legacy code page).
APIs: JSON is defined to be Unicode text; just don't let anything downstream re encode it.

A code point is not a "character" you can safely count.

Even within Unicode, there's a second, subtler trap: some things that look like one visual character are actually multiple code points combined. An emoji with a skin tone modifier, an accented letter built from a base letter plus a combining accent mark, a flag made of two "regional indicator" code points, these are one grapheme cluster (what a user perceives as one character) made of several code points. Naive string length or substring operations that count code points (or worse, UTF 16 code units, which is what JavaScript's does) can split a grapheme cluster in half, producing a broken glyph or a corrupted emoji. This isn't pluralization or translation, it's the same "text is not a flat array of familiar characters" lesson, one level deeper. You don't need to master grapheme cluster algorithms in this lesson; you need to know the trap exists so "just truncate the string at 100 characters" never ships unquestioned.

Locale: a who and where, not a language.

Once text survives intact, the next foundational confusion is treating locale and language as synonyms. They're not.

A language is what's being spoken/written: English, Portuguese, Chinese.

A locale is a language plus a set of regional/cultural conventions, and optionally more axes (script, currency, calendar). The standard for identifying one is BCP 47 (the IETF spec that also underlies HTML's lang attribute and most platform locale APIs). A BCP 47 tag is built from subtags, most commonly:

Examples, English, United States conventions (MM/DD/YYYY, $, imperial adjacent norms), English, United Kingdom conventions (DD/MM/YYYY, "colour")
vs, Portuguese, but Brazil and Portugal disagree on vocabulary, some grammar, and formatting, Chinese, Simplified script, mainland China, Chinese, Traditional script, Taiwan

Same language, different locale, different correct output. This is why "we support English" is not a well formed requirement, English alone doesn't tell you whether to render or, or style grouping (some English locales in the Caribbean and elsewhere vary too), or which spelling convention to use.

Locale is a bundle of language + region (+ script), collapsing it to just "language" throws away the region specific conventions your formatting code depends on.

i18n and l10n: two different jobs, two different owners.

The split this lesson exists to teach:
Internationalization (i18n), engineering work. You build the capability for the software to operate in any locale: no hardcoded strings, no hardcoded date/number formats, layout that can flex for longer text or RTL, encoding that doesn't corrupt any script. i18n is done once, by engineers, and it doesn't require knowing any target language, it requires knowing that a target language/locale will eventually exist and not architecturally foreclosing it.
Localization (l10n), content work. You supply the actual translated strings, region correct formats, and culturally appropriate assets for one specific locale. l10n is done per locale, repeatedly, often by translators or a translation vendor, and it depends entirely on i18n having been done correctly first, you cannot localize into a locale that the code can't represent.

The relationship is asymmetric and one directional: good i18n makes l10n possible; l10n cannot fix bad i18n. If a date is hardcoded as in application logic, no translator, no matter how skilled, can turn that into a correct or, the string isn't parameterized, the underlying date value isn't preserved, there's nothing to localize. This is why i18n has to happen before l10n even for a product that will only ever ship in one locale at launch: retrofitting i18n into code written without it is a rewrite, not a translation pass.

The numeral convention reflects this: i18n = i + 18 letters + n ("internationalization" has 20 letters, 18 between the i and the n). l10n = l + 10 letters + n ("localization" has 12 letters, 10 between the l and the n). Trivial to remember once you've counted it, and useful because both words get typed constantly in tickets and PR titles.
Common misconception: "We'll internationalize when we localize for our second market." This treats i18n as a per locale task like l10n. It isn't, i18n is a one time architectural property (externalized strings, non hardcoded formatting, UTF 8 everywhere, locale aware code paths) that, once built, supports any number of locales at near zero marginal engineering cost. Localizing for market number 2 without ever having done i18n means paying the full rewrite cost that should have been paid once, up front, and paying it again, worse, for market number 3.

Where this fits in the guide.

Every later lesson in this ladder assumes the two ideas from this lesson are already true of your codebase:

The workflow (copy this).

A pragmatic checklist to run once, at the start of any project (or as an audit on an existing one), to make sure the foundation is sound before any translation work begins:
Pick UTF 8 everywhere, and verify each boundary explicitly. Don't assume, check the HTTP response header, the HTML meta tag, the database connection charset, the database column/table charset, and the file encoding your editor/CI use to save source and data files. For MySQL/MariaDB specifically, confirm you're on utf8mb4, not the legacy utf8 alias.
Write one round trip test with real multi script text. Take a string that includes accented Latin (é, ñ), CJK characters, an RTL script sample (Arabic or Hebrew), and at least one emoji with a modifier (e.g. 👍🏽). Send it through your full pipeline, form submit becomes API becomes database becomes API becomes render, and assert the output is byte for byte identical to the input. This single test catches most encoding boundary bugs immediately, and it doesn't require any i18n infrastructure to exist yet.
Never treat or naive substring/truncation as character safe. If you must truncate or measure user facing text, use a library or platform API aware of grapheme clusters rather than raw code units, or, more simply, avoid truncating at an arbitrary character count at all when you can.
Standardize on BCP 47 tags for locale, not a bespoke "language" enum. Wherever the codebase currently has a "language" field with values like english, spanish, flag it. It should be a locale tag  supplied by (in priority order) an explicit user preference, then the header / platform locale API, then a documented default.
Audit for locale/language conflation in existing code. Grep for places that branch on language ("if lang == 'en'") when what's actually needed is region specific formatting, those are latent bugs waiting for your first or user.
Confirm the i18n/l10n ownership split is understood by the team, not just the engineers. i18n is engineering backlog work, scoped and estimated like any other capability. l10n is content/vendor work that happens per locale and can be paused, resumed, or partially completed without touching code, if a PM is estimating "add French" as a code change, that's a sign i18n wasn't actually finished.

Produce the artifact.

Write a one page i18n Foundation Audit for your current (or a hypothetical) project. It should contain:
Encoding chain diagram or table, list every hop text travels through (client input becomes transport becomes app becomes storage becomes app becomes render) and the confirmed encoding at each hop. Mark any hop you couldn't verify as UNKNOWN, that's your action item list, not a thing to guess at.
The multi script round trip test result, did the test in step 2 above pass? If you don't have this test yet, writing it is the artifact's most valuable line item.
Locale tag inventory, every place in the system that currently stores or branches on "language," rewritten as what BCP 47 locale tag it should actually be, with the source of truth for where that tag comes from (user setting, header, default).
One paragraph, in your own words, distinguishing what your team's i18n backlog looks like (one time, engineering owned) versus what your l10n backlog looks like (recurring, per locale, content owned) for this specific product.

This artifact becomes the reference point for L2 (message catalogs), you can't externalize strings sensibly into a catalog until you know which locale tags that catalog needs to key against.

Pitfalls.
Treating "UTF 8 on the frontend" as sufficient. The most common gap is a browser correctly sending UTF 8 while a database connection or an intermediate service defaults to Latin 1 or a legacy code page. Encoding has to be verified at every hop, not just the one you can see in dev tools.
Confusing "locale" with "country." A country can contain multiple locales (Canada has and; Switzerland has four). A locale isn't strictly a country either, a diaspora community may prefer a locale variant tied to their heritage region while living elsewhere. BCP 47's region subtag is a strong signal, not a guarantee of physical location.
Guessing locale from IP geolocation alone. IP geolocation tells you roughly where a request originated, not what the user prefers to read. Use it as a low priority fallback, never as an override of an explicit user setting or a browser header.
Assuming is reliably set or well formed. It's a good default signal but is sometimes missing, spoofed by corporate proxies, or lists locales your product doesn't support, always have a documented, deterministic default at the end of the fallback chain (covered in depth in L9).
Truncating strings by raw length for storage limits or UI ellipsis. As covered above, this can split a grapheme cluster and corrupt a character. If a limit is truly needed, measure and truncate at a grapheme aware boundary, or better, avoid hard truncation of user authored text entirely.
Assuming English is "no locale" or a neutral default. English is a locale like any other (usually by convention, but not universally), it has its own date order, currency symbol, and pluralization rule. Code that formats dates "the normal way" without going through a locale aware path is not neutral, it's silently only.
Deferring i18n because "we're not translating yet." As established above, i18n is architecture; l10n is content. The cost of skipping i18n doesn't disappear when you skip translation, it just gets paid later, as a rewrite, at a worse time.

Terms used.
Code point, a single number assigned to a character by the Unicode standard (e.g. ).
Encoding, the rulebook mapping code points to bytes for storage/transmission (e.g. UTF 8, Latin 1, UTF 16).
UTF 8, the dominant variable width Unicode encoding, ASCII backward compatible, the de facto standard for text interchange on the web.
Mojibake, visibly garbled text caused by decoding bytes with the wrong encoding at some point in the pipeline.
Grapheme cluster, one or more Unicode code points that a user perceives as a single visual character (e.g. an emoji plus a skin tone modifier).
Locale, a language plus regional/cultural conventions (and optionally script, calendar, currency preference), identified by a BCP 47 tag.
BCP 47, the IETF standard format for locale/language tags, structured as.
Internationalization (i18n), the engineering work of building software capable of operating correctly in any locale, done once.
Localization (l10n), the content work of supplying translated strings and locale specific conventions for one specific locale, done repeatedly., the HTTP header a browser sends indicating the user's preferred language/locale order; a useful signal, not a guaranteed correct source of truth.

Going deeper.
The Unicode Consortium's own site (unicode.org) is the primary source for the standard itself, including the Unicode glossary, useful for precise definitions of "code point," "grapheme cluster," and related terms if you want the formal wording rather than this lesson's plain English gloss.
CLDR (the Unicode Common Locale Data Repository) is the dataset that platform Intl style APIs draw on for locale specific formatting, it's introduced properly in L6, but worth knowing it exists and is the same underlying data source most mature i18n libraries wrap.
IETF BCP 47 is the actual specification for locale/language tags; if you ever need to parse or validate a tag rigorously (versus just recognizing common examples like ), that's the normative reference.
If your stack is JavaScript, be aware that String.prototype.length counts UTF 16 code units, not code points or grapheme clusters, this is a frequent source of "why did this string get cut in half" bugs and is worth confirming for whatever language/runtime you're actually using, since the unit counts in varies by platform.

Check yourself.

Answers
What's the difference between Unicode and UTF 8, and why does calling something "just a Unicode problem" undersell the bug?
Unicode is the character set (numbers assigned to characters); UTF 8 is one encoding (a way of mapping those numbers to bytes). A mojibake bug is specifically an encoding mismatch at some boundary in the pipeline, calling it "a Unicode problem" is vague; the actionable fix is finding which hop assumed the wrong encoding.
A teammate says "we support English, so we don't need to worry about locale yet." What's wrong with that statement?
English is a locale like any other, and disagree on date order, currency, and spelling. "English" names a language, not a locale, and even single language products need locale aware formatting the moment they have users in more than one region.
Why can't a translator fix a hardcoded string like no matter how good their translation is?
Because the sentence structure itself is baked into code as concatenation, not as a parameterized template in a catalog, there's nothing for the translator to reorder or adapt to a different grammar. This is an i18n (architecture) gap, not an l10n (content) gap; l10n can't retroactively fix it.
What's the practical risk of truncating a user facing string at a fixed character count using?
Some visually single characters (emoji with modifiers, accented characters formed from combining marks) are made of multiple code points or code units. A naive length based cut can split one of these grapheme clusters in half, corrupting the character or producing a broken glyph, independent of any language/translation concern.
Why is "good i18n makes l10n possible, but l10n can't fix bad i18n" true in practice, not just in theory?
i18n is architectural: externalized strings, locale aware formatting, encoding integrity. l10n is supplying content into that architecture. If the architecture doesn't parameterize a value (a date, a plural, a name), there's no slot for a translator to fill correctly, the only fix is engineering work (a rewrite of that code path), which is exactly the i18n work that should have happened first.

TL;DR.
Text is bytes; every hop in your pipeline (client, transport, app, database, files) must agree on UTF 8, or you get mojibake, verify this explicitly, don't assume it.
Unicode is the character catalog (code points); UTF 8 is the dominant encoding that turns code points into bytes; a grapheme cluster is what a user perceives as "one character" and may be multiple code points.
Don't truncate or measure user facing text by raw /code unit count, it can split a grapheme cluster and corrupt characters.
A locale is a who and where (language + region, + optional script/variant), identified by a BCP 47 tag like or, not a synonym for "language."
Same language, different locale, different correct output: date order, currency symbol, spelling, and more all vary by locale even within one language.
i18n (internationalization) is engineering work done once: build the capability to operate in any locale.
l10n (localization) is content work done per locale, repeatedly: supply the actual translated strings and regional conventions.
Good i18n makes l10n possible; l10n cannot fix bad i18n, retrofitting i18n later is a rewrite, not a translation pass.
English is a locale too (commonly ), not a neutral default, code that isn't locale aware is silently locked to one locale's conventions.
Run a multi script round trip test (accented Latin + CJK + RTL + emoji with modifier) through your whole pipeline before building any translation feature on top of a shaky foundation.


Part 6. Message Catalogs And Extraction.

Externalizing Strings, Message Catalogs & Extraction.
Every user visible string leaves the source code and lives in a catalog, keyed by a stable ID, looked up at runtime by locale.

Tier: 2/10 Message Catalogs & Extraction Lesson handle:

Intuition.

Imagine your codebase is a restaurant, and every string you print to the screen is something a server says to a customer. Right now, the servers are improvising: "Your table is ready" is hardcoded into the greeting script, "Add to cart" is welded into the button component, "3 items in your order" is stitched together in a function nobody remembers writing. If you hired a French speaking server tomorrow, they'd have nothing to work from, the words the customer hears are fused to the logic of when to say them.

A message catalog is the fix: you write down every single thing your app says, once, in a book, one book per language, and you give each line a name instead of embedding the words in the code. The code no longer says. It says "say line table.ready, whatever the current book has for it." Swap the book, swap the language, and nothing else about the app changes.

This lesson is about building that book and proving it's complete. Not translating it yet, that's Lesson 9's supply chain. Not handling the fact that "3 items" needs different grammar in Polish, that's Lesson 4's plurals. Just: get every string out of the source, into a catalog, keyed by something durable, loaded by locale at runtime, with tooling that catches you if you slip back into old habits.

What's actually happening.

Three separate things have to be true simultaneously for i18n to work, and it's worth naming them because teams routinely nail one and miss the other two.

1. Strings must not live in source code. A string embedded in a or file is invisible to translators, invisible to any pipeline, and requires a code deploy to change even in the original language. The fix is a catalog, typically JSON, YAML, / (gettext), ICU flavored, or ARB files, one file (or set of files) per locale, sitting outside the compiled logic.

2. Every string needs a stable key. This is the part people get wrong first. The key is not the English text. It is an identifier that never changes even when the English wording does. is a bad key, the day a copywriter changes it to, every translation silently breaks or falls back to English, because the key was the string. home.welcome message is a good key, it names the slot, not the content. Translators translate against the key + the English source value + context; the key itself is contract, not prose.

There are two dominant key philosophies and it matters which one your team commits to:
Semantic keys (checkout.submit button, error.invalid email), describe where and what. Self documenting, but two unrelated UI spots that happen to need the same English word ("Close") get two different keys, because they might need different words in another language (closing a modal vs. closing an account). This is correct, not duplication, collapsing them is the "reuse trap" covered below.
Content hash keys (gettext's default: the key is the source English string, e.g., ), zero key naming bikeshedding, and tooling can auto detect "this English string already exists, reuse its translations." But rewording the English breaks the link to existing translations (a new msgid means retranslation), and two unrelated "Save" buttons collide into one entry unless you add msgctxt (a context qualifier).

Neither is "correct", gettext family ecosystems (Python, PHP, many CLI tools) default to content hash keys with msgctxt for disambiguation; most modern web stacks (react intl, i18next, vue i18n, Fluent) default to semantic keys with a namespace hierarchy. What matters is picking one and applying it consistently, because mixing philosophies inside one catalog produces exactly the collisions both systems were designed to avoid.

3. Lookup must happen at runtime, keyed by locale. The code calls something like, and a runtime library resolves that key against whichever locale's catalog is currently active, decided by user preference, URL segment, or account setting. This is the machinery that makes "one codebase, many languages" possible without branching logic  anywhere in application code. The lookup function (commonly called t, gettext, or formatMessage) is the only place a raw string should ever reach the screen.

4. Extraction tooling closes the loop. Writing catalog entries by hand and hoping developers remember to use t instead of a literal string does not scale past a few screens. Extraction tools scan source code, find every call to the translation function, and mechanically build (or update) the catalog's source locale file from what they find. Crucially, this also means extraction can find what isn't wrapped, a hardcoded string sitting outside any t call is invisible to the extractor, which is precisely why a second tool (a lint rule, not the extractor) is needed to catch those. Extraction proves the catalog is in sync with the code; linting proves nothing was left out of the catalog in the first place. Confusing these two jobs is a common gap, covered in Pitfalls.

Here's the flow end to end:

Takeaway: extraction keeps the catalog in sync with code; linting catches what never got wrapped in the first place, they are two different safety nets, not one.

The workflow (copy this).

This is the concrete loop for taking a screen from hardcoded strings to a working catalog, using an i18next style setup as the running example (the same shape applies to react intl, Fluent, gettext, or vue i18n, only the function names and file formats change).
Pick your key convention before writing a single key. Decide: semantic or content hash. Decide the namespace shape (feature.component.element, or flat with dots, or nested JSON). Write this down somewhere a new engineer can find it, this decision is expensive to reverse once hundreds of keys exist.
Set up the source locale catalog and the runtime lookup. One file per locale, a library that loads the active locale's file and exposes. Confirm renders the English string end to end before touching any other locale.
Sweep the codebase for literal user visible strings. Grep for quoted strings inside JSX/templates, button labels, alt text, aria labels, placeholder text, error messages, toast/notification text, email templates, push notification bodies. Don't forget the "boring" categories: validation messages, empty state copy, tooltips, page tags, meta descriptions.
Replace each one with a t call and a catalog entry. For each string: choose or confirm the key, add to the source locale JSON, replace the literal with. Leave a comment or a sibling comment key when the string is ambiguous out of context ("Close" the door vs. "Close" the account), translators will need this in Lesson 5 and 9, but the habit starts here.
Run the extraction tool and diff it. Tools like, (react intl), or xgettext (gettext family) scan the source for t/formatMessage/gettext calls and regenerate the source catalog. Run it, then the catalog file, every new key you expect should appear; nothing should appear that you didn't intend (a sign of an accidental duplicate key or a copy pasted t call with the wrong argument).
Run (or add) a hardcoded string lint rule. This is a separate, static analysis pass, 's, a custom ESLint rule, or a regex based CI script, that flags any JSX text node or string literal in a "should be translated" position that is not wrapped in t. This is what catches the string the extraction tool structurally cannot: one that was never wrapped at all.
Verify runtime switching works with a second, even fake, locale. Duplicate the source catalog to a throwaway locale, mangle every value (prefix with ), switch the app's locale to it, and confirm every string on the screen changed. Anything that didn't change is a string that bypassed the catalog, go find it. (This is a lightweight preview of pseudo localization, formalized in Lesson 10.)
Commit the catalog alongside the code change. The source locale catalog is source code. It should be reviewed in the same PR as the feature that introduced the strings, not bolted on afterward.

Takeaway: extraction reads code to build the catalog; linting reads code to guard the catalog, run both, in that order, every time.

Produce the artifact.

Take a small real screen from a project you have, or invent a 3 string login form if you don't, and produce these three files.

1. (source catalog, semantic keys):

2. The component, with every literal replaced:

3. A one page key convention note (the artifact a teammate would actually read):
Key philosophy: semantic,
File layout: one JSON file per screen per locale, under
Extraction command and when it runs (pre commit hook, or CI check)
Lint rule name and what it flags
Who owns adding new locale directories (this is scaffolding for Lesson 9, don't build the pipeline yet, just note the seam)

Run your extraction tool against the component and confirm the regenerated login.json matches what you hand wrote, that agreement is the proof the loop closes.

Pitfalls.
Using the English string as the key with a semantic key mindset. If your team believes it's using semantic keys but actually keys off, you've silently adopted content hash semantics without the tooling (msgctxt, fuzzy matching) that makes that approach safe. Changing the button copy later breaks the translation link with no warning.
The reuse trap: collapsing two different meanings into one key because the English word matches. "Close" for a modal and "Close" for a bank account are different keys even though the English text is identical today, languages that inflect by grammatical object (many do) will need different words, and you can't retrofit that once translators have translated one key used in two unrelated places.
Trusting the extraction tool as a completeness check. Extraction only finds strings that are already wrapped in t. A raw is invisible to it, the tool has nothing to extract because there's no t call to scan. This is why Step 6 (a separate lint pass) is not optional; conflating "I ran extraction" with "I found all the strings" is the single most common gap in real i18n rollouts.
Forgetting the "boring" string categories. Validation errors, alt text, meta descriptions, email subject lines, push notification bodies, CSV export headers, PDF templates, and log messages shown to end users (not developer logs) all count as user visible strings. Teams typically catalog visible UI copy and miss these for months.
Baking pluralization or interpolation into the string before the catalog is even wired up. Don't write, you'll cover ICU plural syntax properly in Lesson 4. For this lesson, it's fine (even correct) to leave a TODO or a placeholder only string; don't reach for a ternary in code to fake it, since that's the exact anti pattern Lesson 3 exists to kill.
Catalog sprawl with no namespace discipline. One giant en.json with 2,000 flat keys becomes unmanageable and merge conflict prone. Split by screen or feature (login.json, checkout.json) early, restructuring 2,000 keys later is a miserable, error prone migration.
Common misconception: "If I wrapped every string in t, my extraction tool guarantees I have full i18n coverage." Extraction guarantees the catalog matches what's wrapped, it says nothing about what was never wrapped at all. Coverage is proven by the lint rule (or pseudo localization pass), not by extraction.

Terms used.
Message catalog, the file or set of files, one per locale, holding every user visible string keyed by ID.
Key (or message ID / msgid), the stable identifier used to look up a string, independent of its current wording.
Semantic key, a key describing the string's location/purpose (checkout.submit button) rather than its content.
Content hash key, a key that is the source language string itself, as in gettext's msgid.
msgctxt, gettext's context qualifier, used to disambiguate two entries that share the same msgid but mean different things.
Extraction (tooling), static analysis that scans source code for translation function calls and generates/updates the source locale catalog from them.
t / formatMessage / gettext, the runtime lookup function; the sole sanctioned path from a key to displayed text.
Source locale, the locale (usually en or ) that developers author strings in directly; every other locale's catalog is derived from it downstream.
Namespace, a grouping mechanism (by feature, screen, or file) that keeps a large catalog navigable and reduces merge conflicts.
Hardcoded string lint rule, a CI/lint check (distinct from extraction) that flags literal strings appearing outside a t call.

Going deeper.
gettext manual (GNU), the original and still dominant catalog format for C, Python, PHP; read the sections on msgid/msgstr/msgctxt to see the content hash key philosophy in its most mature form.
Project Fluent (Mozilla), a catalog format designed key first, with translation logic (including plurals and selects) allowed to live inside the catalog entry rather than only in code; useful contrast to ICU in JSON approaches.
react intl / FormatJS extract CLI docs, a concrete, widely used extraction tool to try the workflow above against a real React codebase.
i18next / docs, the equivalent extraction tool for the i18next ecosystem, plus its namespace and interpolation conventions.
CLDR (Unicode Common Locale Data Repository), not extraction specific, but worth knowing it exists now: it's the data source that later lessons (4, 6, 7) pull plural rules, date formats, and more from. Catalogs hold your strings; CLDR holds locale facts.

Check yourself.
Why is a worse catalog key than home.welcome message, even though both "work" today?
Your extraction tool ran clean with zero errors. Does that prove every user visible string in the app is in the catalog? Why or why not?
Two buttons both currently say "Close" in English. Under a semantic key philosophy, should they share one key or have two? What could go wrong if they share one?
Name three categories of user visible text that teams commonly forget to externalize, beyond visible UI copy.
What is the difference in purpose between the extraction tool and the hardcoded string lint rule, why do you need both?

Answers
fuses the identity of the message to its current wording. If the English copy changes, a content hash style key changes with it, silently breaking the link to every existing translation. home.welcome message names the slot, not the sentence, so the wording can change freely without affecting the key or the translation pipeline.
No. Extraction only scans for calls to the translation function (t, formatMessage, etc.) and reports on those. A string that was never wrapped in t in the first place, a raw literal in a template, produces no extraction error because there's nothing for the extractor to find. Completeness requires a separate lint/static analysis pass.
They should have two distinct keys (e.g., modal.close button and account.close button), because although the English word is identical today, other languages may need grammatically different words depending on what's being closed. Sharing one key risks a mistranslation being correct in one location and wrong in the other, with no way to fix just one.
Any three of: validation/error messages, alt/ text, /meta descriptions, email subject lines and bodies, push notification text, CSV/export headers, PDF or print templates, user facing log or status messages.
Extraction is a sync tool, it keeps the catalog aligned with whatever is already wrapped in t calls in the code. Linting is a coverage tool, it hunts for strings that were never wrapped at all. Extraction can't do linting's job because an un wrapped string is invisible to it by construction; you need both to actually guarantee nothing user visible is hardcoded.

TL;DR.
Every user visible string moves out of source code into a message catalog, one file (or set of files) per locale.
Each string gets a stable key, not the raw text itself; pick semantic (screen.element) or content hash (gettext msgid) key philosophy deliberately, and don't mix them.
Runtime lookup goes through one gate, t / formatMessage / gettext, that resolves a key against the currently active locale's catalog.
Extraction tooling scans code for translation function calls and regenerates the source catalog, it proves the catalog is in sync with wrapped strings.
Extraction cannot prove completeness, a raw literal outside t is invisible to it. A separate hardcoded string lint rule is required to catch that.
Don't collapse two different meanings into one key just because the English word matches today ("Close" a modal vs. "Close" an account), that's the reuse trap.
Don't forget the boring categories: alt text, aria labels, validation errors, email/notification copy, CSV/PDF templates.
Leave pluralization and interpolation as concatenation alone for now, those are Lessons 3 and 4; this lesson is purely about getting strings out and keyed.
Verify the loop by mangling a throwaway locale's catalog and confirming every visible string changes when you switch to it.
The source locale catalog is source code: review it in the same PR as the feature, don't bolt it on later.


Part 7. Concatenation And Interpolation.

The Concatenation Anti Pattern & Interpolation.
Never assemble a sentence with; write each message as one whole template with named placeholders so the translator can reorder the pieces for the target grammar.

Tier: 3/10 The Concatenation Anti Pattern & Interpolation Lesson handle:

Intuition.

You already externalized your strings into a catalog last lesson. Good, but externalizing a broken sentence just gives you a catalog full of broken sentences. There's a specific way of writing UI text in code that quietly poisons everything downstream of it, and it's so natural to reach for that almost every codebase has it somewhere:

This looks harmless. It works. It reads fine in English. The bug isn't in the output, it's in the shape. You've taken a single idea ("N new messages") and split it into three separate pieces of code: a literal, a variable, a literal. English grammar happens to let you glue them back together in that order and have it come out grammatical. Most languages do not have that luck.

The fix isn't "translate the two string literals." The fix is a completely different mental model: a message is not built, it is filled in. You write one whole template, hand the translator the entire sentence, and let them reorder, inflect, and restructure everything around the placeholder however their grammar demands. The code's job shrinks to exactly one thing: supply the value for. It has no opinion about word order anymore.

What's actually happening.

Concatenation is a symptom of thinking about UI text as a construction, assembled at runtime from movable parts you control, instead of a translation target, a fixed unit handed to someone who controls none of your code's parts, only the words.

Here's the exact failure. Say your app supports German. In English:

In German, the natural sentence is:

Now look at what a concatenated implementation forces on the translator:

The translator can change and independently, but the value count sits between them, immovable, always in that exact position, always in English word order. German happens to also put the number in the middle here, so this particular example survives, but push it slightly further and it collapses. Consider a message with two variables:

If the target language's natural word order puts the recipient before the object, "Show to Ana the report" isn't idiomatic anywhere, but plenty of languages do reorder objects and indirect objects relative to English, the translator is stuck. They can't move itemName before userName because in the code, itemName is hardcoded to interpolate first. The sentence structure is welded into the source code, and the translator's only tool is editing two string literals that are no longer even adjacent to each other in the file. They cannot fix the grammar without either shipping wrong grammar or asking an engineer to restructure the code, for every single language, for every single message like this, forever.

There's a second, subtler failure even in single variable cases: capitalization, spacing, and punctuation rules differ by language, and half of those rules now live in your code's string literals instead of in a translatable unit. A translator editing has to remember there's an invisible leading space, has to not touch it, has to know the sentence started earlier in a completely different literal they may not even see in their translation tool (most translation memory systems extract strings, not source code, concatenated pieces frequently get pulled out of context and translated in isolation, with no way to know they're fragments of one sentence).

The fix is to flip the ownership. A message is one string, one template, one translatable unit, with named placeholders marking where dynamic values slot in:

Now the translator owns the entire sentence, every word, every space, every bit of grammar, and the code owns exactly one thing: providing count. The template's placeholder can appear anywhere in the translated string, because the interpolation function reads the template and substitutes wherever occurs, not at a position the code decided in advance.

Concatenation locks word order into the code; templates hand word order to the translator.

This generalizes past word order. Named placeholders, instead of positional ones (, or, ) matter for the same reason: if two values are both and, a translator reordering the sentence has to also track which number means which meaning, in a language they may not be fluent reading the source code of. Named placeholders are self documenting and reorder safe, still means "user name" no matter where in the translated sentence it lands.
Common misconception: "My interpolation is fine because I'm using template literals / string formatting, not." Using You have $ count new messages"You have " + count++.join, or string formatting with positional args.

The workflow (copy this).
Find the whole sentence first, not the variable. Before writing any code, write out the full English sentence with a placeholder marker, e.g. Do this even for one variable cases, it's the unit you'll hand to a catalog key, not a runtime expression.
Put the entire template in the catalog as one string, keyed by a stable ID (per Lesson 2's extraction discipline):
Use named placeholders, never positional ones., not, not. A translator, or you, six months later, should be able to tell what each placeholder means without reading the call site.
Interpolate through a library that reads the template and fills placeholders wherever they appear, never by concatenating in code. In JS ecosystems this is typically i18next, FormatJS, or similar; the mechanism is: pass the whole template string plus a values object, get back the filled string.
Never split one idea across two catalog keys to "reuse" a fragment. and as two separate catalog entries is concatenation wearing a catalog disguise, the moment you glue two keys' outputs together in code, you've reintroduced the exact same word order lock, just one layer removed.
If a value needs formatting (currency, date, plural count), interpolate the already formatted string into the placeholder, don't format inside the template string itself. (Full formatting rules are Lesson 6; for this lesson, the placeholder just needs to receive a value, formatted or not, without the template caring how.)
Sanity check by imagining a language that reorders. For every message with 2+ placeholders, ask: "if the target language needed to come before, could the translator do that by editing only the catalog entry?" If the answer requires touching code, it's not done yet.

The code never touches word order, it only ever passes values into a lookup; the translator owns the sentence.

Produce the artifact.

Take one real concatenated string from a codebase you have access to (or write one from scratch if you don't have one handy, e.g. a notification, an error message, a confirmation dialog). Produce:
The before, showing the concatenation as it would actually appear in code:
The after, as a catalog entry with named placeholders:
The call site, using an interpolation call instead of concatenation:
A one paragraph note on which of the three placeholders you'd expect a reorder heavy language to move, and why (e.g. some languages front load the location or the recipient rather than the greeting). You don't need to know the target language fluently, the point is demonstrating that you understand why the template form survives that reorder and the concatenated form doesn't.

If you did Lesson 2's extraction pass on a real project, look for operators or template literals adjacent to a translated string call (, ), that adjacency is exactly the smell this lesson targets: an already externalized string that then gets concatenated with another externalized string or a raw value outside the template.

Pitfalls.
Concatenating around an interpolated call. looks innocent because the inner call is "properly" internationalized, but the trailing is a hardcoded, unlocalized fragment glued onto a translated one. Some languages use different terminal punctuation or none at all. Put the inside the template.
Positional placeholders in multi variable messages. forces the translator to hold three ambiguous numbers in their head and cross reference the code to know what each means, and reordering is error prone (swap and in the wrong spot and you've silently swapped meaning, not just position). Always name them.
Reusing a "prefix" string across multiple messages. Building a small library of fragments like, to mix and match feels DRY, but each combination is a different sentence with different grammar needs in the target language. DRY belongs in the code that calls the catalog, not in the sentences the catalog stores. One idea, one template, even if it's ten characters longer than a shared fragment would be.
Splitting a sentence across two catalog keys because "it's basically the same string with a suffix." Two keys glued together in a call is concatenation with extra steps, it has the exact same word order lock as, just moved one layer up.
Assuming the plural form is a separate concern you can concatenate around. combines two anti patterns at once, concatenation and pluralization logic in code (that's Lesson 4's territory, but the fix starts the same way: it must be one whole template, this time with plural aware branching inside the catalog entry via ICU MessageFormat, not built with a ternary in code).
Trusting that "it looks fine in English" means it's fine. The entire danger of this anti pattern is that it's invisible in the source language. English word order is permissive enough that concatenation frequently reads naturally. The bug only appears once a translator hits a language where it doesn't, which, if you didn't test with pseudo localization or an actual reorder heavy language (Lesson 10), might be never, until a real user complains.

Terms used.
Concatenation anti pattern, building a user facing string at runtime by joining literals and variables (with, template literals, or positional format specifiers) instead of using one whole, catalog stored template.
Interpolation, the mechanism by which an i18n library takes a template string containing placeholders and a values object, and produces the final string by substituting values into the placeholders wherever they appear in the template.
Named placeholder, a substitution marker in a template identified by a meaningful name  rather than a position, so its meaning is legible independent of order.
Positional placeholder, a substitution marker identified only by argument order (, ); fragile under reordering because meaning is implicit in position, not name.
Word order, the grammatical sequencing of sentence elements (subject, object, verb, modifiers), which varies by language and is exactly what a translator needs freedom to change; concatenation removes that freedom by fixing sequence in source code.
Template (message template), the full, single string form of a user facing message as stored in the catalog, containing static text and placeholders together as one translatable unit.

Going deeper.
Read your i18n library's interpolation docs directly (e.g. i18next interpolation, FormatJS/ argument syntax) to see the exact placeholder syntax it expects, conventions differ ( vs vs ), and getting this right end to end matters more than the abstract principle.
Look at how your current codebase's t or formatMessage calls are used at call sites that pass 2+ variables, that's the highest yield place to find hidden concatenation, because multi variable messages are where reorder problems actually bite.
Preview: Lesson 4 extends this same "one whole template" principle to counts, where the number of plural forms a language has (not just word order) becomes a fact the catalog has to encode, not the code.

Check yourself.

Q1: Why does You have $ count messages+?
Because the operator isn't the problem, the location and mutability of the string is. A template literal written inline in source code is not looked up from a locale keyed catalog, so its word order and punctuation are fixed at that one call site in English, exactly like would be. The fix requires moving the whole sentence into the catalog as a lookup able template, not just changing which JS syntax joins the pieces.

Q2: What's wrong with as a catalog entry, even though it's a single catalog string (not concatenated in code)?
It uses positional placeholders. Even inside a single catalog entry, and require the translator to know, from context outside the string itself, which number means "sender" and which means "recipient", and if the translator reorders them (common when translating into a language with different argument order for this kind of sentence), they have to correctly track which number goes where, with no self documentation. Named placeholders  fix this without changing anything else about the approach.

Q3: A message needs to say "Show reportName to reviewerName " and you're told the target language naturally puts the indirect object first ("To reviewerName, show reportName "). Does the translator need an engineer's help to fix this, assuming it was implemented as a single catalog template with named placeholders?
No, that's exactly the case this pattern is built for. The translator edits only the catalog string for that locale, moving before in the translated text. The interpolation call in code  doesn't change at all, because it never assumed an order, it just supplies both named values and lets the template (whichever locale's template gets loaded) decide where each one goes.

Q4: Why is splitting one sentence into two separate catalog keys (e.g. and ) still a form of the concatenation anti pattern?
Because the two keys still get glued together at a call site, which reintroduces a fixed order between the two catalog outputs and the interpolated name. Splitting a single idea across multiple catalog keys just moves the concatenation problem from string literals to catalog lookups, the translator still can't reorder across the two pieces, because each piece is translated independently, without seeing that it's actually half of one sentence.

TL;DR.
Concatenation (, template literals, positional formatting) builds a sentence from fragments whose order is fixed in source code, most languages need to reorder those fragments, and concatenation makes that impossible.
The fix: write one whole template per message, stored as a single string in the catalog, with the entire sentence translatable as one unit.
Use named placeholders, never positional ones, names are self documenting and safe to reorder.
Interpolation means the library reads the template and fills placeholders wherever they appear, the code just supplies values, never sequence.
Never split one sentence across two catalog keys "for reuse", that's concatenation with extra steps, and it locks the same word order it was trying to avoid.
Template literals in JS ($ var ) are not automatically safe, if the string isn't sourced from a locale keyed catalog, it's just concatenation with prettier syntax.
Trailing/leading fragments glued onto an otherwise correct t call  are a common half fixed version of this bug, the whole sentence, punctuation included, belongs inside the template.
Sanity check: for any multi placeholder message, could a translator reorder the placeholders by editing only the catalog entry? If not, it's not done.


Part 8. Pluralization And Icu Messageformat.

Pluralization & ICU MessageFormat.
The number of plural forms a language has is a linguistic fact, not a design choice, so plural logic belongs in the catalog as data, never in code as a ternary.

Tier: 4/10 Pluralization & ICU MessageFormat Lesson handle:

Intuition.

You already know the bug. Somewhere in a codebase there's a line like:

It works for English. It works, in fact, for exactly one language's plural system, and English happens to have the simplest one on Earth: two forms, singular and plural, split at the number 1. The moment this string reaches a translator working in Polish, Arabic, or Russian, the check becomes a lie about how their language works.

Here's the reframe this lesson is built on: pluralization is not a UI feature you implement, it's a grammatical fact you look up. Every language has a fixed, enumerable set of plural categories, and which category a given number falls into is determined by rules that are already documented, standardized, and machine readable. Your job is never to invent plural logic, it's to write a template for each category that exists in the target language, and let a formatting engine pick the right one at runtime. Lesson 2 taught you to pull strings out of code into a catalog. This lesson teaches you what goes inside the catalog entry when the string has a number in it.

What's actually happening.

The plural category catalog is called CLDR.

The Unicode CLDR (Common Locale Data Repository) is the shared, versioned dataset that browsers, phones, and every serious i18n library pull from. Among many other things, date formats, currency symbols, RTL flags, CLDR ships plural rules: for every locale, a function from "a number" to "one of a small closed set of category names."

The categories are:

Critically: which of these a language uses, and which numbers map to which category, is fixed per language, not something you decide. English uses only one and other (1 is one, everything else including 0 and 2.5 is other). Arabic uses all six. Polish uses one, few, many, and other, with boundaries that don't map onto "1 vs. not 1" at all, 2, 3, and 4 are few; 5 through 21 are many; 22 24 are few again. There is no ternary that expresses that. There's no if else chain a developer should hand write that expresses that correctly, either, not because it's hard to code, but because it's not the developer's information to encode. It's linguistic data, and it lives in CLDR, not in your if statement.
Common misconception: "Category few means a small number and many means a big number, so I can guess the boundaries." No, the category names are mnemonic, not descriptive. few and many are opaque labels for whichever number ranges the language groups together; they don't correspond to English intuitions about "few" and "many," and the exact numeric ranges differ per language. Never hand derive them. Always look them up (the formatting library does this for you).

ICU MessageFormat: the syntax that carries this into the catalog.

ICU MessageFormat is the standard string template syntax that lets a catalog entry branch on plural category without any code involvement. A plural entry looks like this:

Breaking that down:
count, the placeholder variable being tested (this is also the named placeholder pattern from Lesson 3, interpolation and pluralization share the same mechanism).
plural, tells the formatter "branch using this locale's CLDR plural rules.", one literal block per category the current locale needs. English needs two. Polish's catalog entry for the same key needs four., inside a plural block, is shorthand for the formatted number itself, so you don't have to re interpolate count.

The same key, translated into Polish, might look like:

Same key. Same placeholder. Structurally different template, because Polish structurally needs more branches. This is the entire point: the catalog format has to be expressive enough to hold what each language actually requires, and ICU MessageFormat is that format. Your application code doesn't know or care how many branches exist, it hands the formatter a locale and a count, and gets back the right string.

Where this sits in your pipeline.

The developer writes the template once; the formatter consults CLDR at runtime to pick the branch, no plural logic ever ships in application code.

Notice what never appears in that diagram: a code path in the application that says. The count flows into a formatter, the formatter consults CLDR for that locale, and the catalog supplies the branch. The developer's only job was writing an ICU MessageFormat string with an other fallback and letting translators fill in whatever additional branches their language needs.

The workflow (copy this).
Never write a plural check in application code. If you see, or a switch on count ranges, that's a signal the string needs to move into the catalog as an ICU plural block instead.
Write the source language entry with plural and at minimum other. other is mandatory in every locale (it's the required fallback CLDR guarantees exists). Add one if your source language has it (English does).
Use for the number itself inside branches, and named placeholders (Lesson 3) for anything else in the sentence:
Let the formatting library resolve locale to category, don't hand roll it. In JS, that's Intl.PluralRules under the hood, typically wrapped by your i18n library's plural/t call so you never call Intl.PluralRules yourself in feature code.
When a string ships to translation, the translator, not you, adds whatever CLDR categories their locale requires. Your extraction tooling (Lesson 2) should flag if a locale's catalog is missing a category CLDR says that locale needs; that's a translation bug, not a code bug.
Test with a locale that has more than two categories. English will never catch a missing few/many branch because English doesn't have them. Arabic or Polish will.
Never concatenate the number outside the plural block in a way that breaks word order, some languages put the count after the noun, or need the noun's form to change based on the category (see usage above; it's positioned inside each branch precisely so translators can put the number wherever their grammar needs it).

Produce the artifact.

Take one plural bearing string from a real or hypothetical feature, e.g., "5 comments" / "1 comment", and produce:
The ICU MessageFormat catalog entry for your source locale (English), with correct one/other branches.
A second locale's version of the same key using a language with a 3+ category system (Polish, Russian, or Arabic are good choices, you don't need to speak the language, just correctly label which numbers CLDR assigns to which category, which you can verify via the CLDR plural rules chart or by asking a translator).
The formatter call in pseudocode showing count and locale going in, and the resolved string coming out, no branching logic of your own.

Example artifact:

Pitfalls.
Writing in code instead of plural in the catalog. This is the anti pattern this whole lesson exists to kill. It silently caps your app at English's plural system.
Assuming two categories is universal. Some languages have exactly one category (other only, no distinction at all, e.g. many East Asian languages); others have up to six. Don't hardcode an assumed branch count anywhere, including in UI layout that assumes plural strings are short.
Renaming or repurposing zero as "empty state." CLDR's zero category is a grammatical form some languages use for the number 0 in running text (Arabic, Latvian), it is not a hook for "no items, show empty state." Empty state copy is a separate string/key, decided by product logic, not by CLDR.
Forgetting and re concatenating the number by hand inside a branch ( inside a plural block instead of ), this reintroduces manual interpolation that can drift from the count actually tested and bypasses formatting (thousands separators, etc., see Lesson 6).
Skipping the other category. It's mandatory, the formatter needs a guaranteed fallback for numbers that fall outside every specific category, and for locales you haven't fully translated yet.
Only testing in the source locale. English's two categories won't reveal a missing few or many branch. Always exercise at least one 3+ category locale, or use pseudo localization strategies (Lesson 10) that stress plural branches specifically.
Treating decimal and ordinal numbers the same as cardinal plurals. "1st, 2nd, 3rd" uses a different CLDR rule set (ordinal, in ICU) from "1 item, 2 items" (cardinal, plural). Don't reuse cardinal categories for ordinal text.
Building the plural string, then wrapping it in more concatenation. outside the ICU block reintroduces Lesson 3's anti pattern one level up. The whole sentence, plural block included, should be one catalog entry.

Terms used.
CLDR (Common Locale Data Repository), Unicode's shared dataset of locale specific rules (plurals, dates, currency, and more) that i18n libraries consume rather than reinvent.
Plural category, one of a language's fixed grammatical number agreement classes: zero, one, two, few, many, other. Which categories a language has, and which numbers map to which category, is defined by CLDR per locale.
ICU MessageFormat, a standardized string template syntax (from the International Components for Unicode project) supporting placeholders, plural, select (Lesson 5), and nesting, used as the catalog's storage format.
plural argument type, the ICU MessageFormat construct that branches on a number's CLDR category., inside an ICU plural block, shorthand that inserts the formatted number being tested.
Intl.PluralRules, the JavaScript built in (part of the ECMAScript Internationalization API) that resolves a number + locale to a CLDR plural category; most i18n libraries use this internally so you rarely call it directly.
Ordinal vs. cardinal plurals, cardinal plurals count quantity ("1 item"); ordinal plurals mark position ("1st place") and use a separate CLDR rule set and ICU's.
other, the mandatory catch all plural category every CLDR locale defines, guaranteeing a fallback branch always exists.

Going deeper.
The CLDR plural rules chart lets you look up exactly which categories and numeric ranges any given language uses, bookmark it rather than memorizing examples.
MDN's Intl.PluralRules reference shows the underlying browser API most JS i18n libraries wrap.
The ICU MessageFormat guide documents the full syntax, including select (next lesson) and nested arguments, beyond just plural.
Lesson 3 (Concatenation Anti Pattern & Interpolation) is the direct prerequisite here, plural blocks are placeholders with extra branching, not a separate mechanism.
Lesson 5 (Gender, Context & select) extends the same "branch in the catalog" idea to grammatical gender and arbitrary categories, using ICU's select construct instead of plural.
Lesson 10 (Testing & Pseudo localization) covers how to catch missing plural branches in CI before a translator ever sees the string.

Check yourself.
Why can't a single ternary correctly pluralize a Polish or Arabic string, even in principle?
What is the one plural category every CLDR locale is guaranteed to define, and why does the formatter need it?
In, what does the do, and what would break if you replaced it with a hand written reference instead?
A teammate says "our app doesn't need few or many branches because we only ship English." What breaks the first time the product localizes into Russian, if the catalog structure wasn't built to hold those branches?
Why is a different ICU construct from plural, even though both take a number?

Answers
Because "1 vs. not 1" is an English specific split. Polish and Arabic have three to six grammatically distinct plural categories with numeric boundaries that don't align with a single 1 vs rest cutoff (e.g., Polish few covers 2 4, many covers 5 21, then the pattern repeats), no two way ternary can express that branching, regardless of how it's written.
other, it's the mandatory fallback category in every CLDR locale, so the formatter always has a branch to fall back to for numbers outside the language's more specific categories, or for locales not yet fully translated.
inserts the already formatted number being tested by the plural block. Replacing it with a manually re interpolated risks the displayed number diverging from the number that was actually tested against CLDR rules, and bypasses number formatting (grouping separators, etc.) that gets for free.
If the catalog only ever stored a source/target string pair (English's one/other), there's no structural place to put Russian's few/many branches, the catalog format itself, not just the translation, has to support an arbitrary number of category branches per key from day one (ICU MessageFormat provides this).
plural and consult two different CLDR rule tables for the same locale, cardinal quantity ("2 items") and ordinal position ("2nd item") are grammatically distinct in many languages and don't share category boundaries, so they're modeled as separate ICU constructs even though both take a numeric input.

TL;DR.
Plural forms are a linguistic fact (CLDR), not a design decision, never hardcode plural logic in application code.
CLDR defines up to six plural categories per language: zero, one, two, few, many, other; other is always mandatory.
ICU MessageFormat's syntax stores every category a language needs directly in the catalog entry.
inside a plural branch inserts the formatted number, don't re interpolate it by hand.
The app calls one formatter with count + locale; CLDR resolves the category; the catalog supplies the matching branch. No if, no switch, no ternary in feature code.
English's two categories can hide missing branches, always test against a 3+ category locale like Polish, Russian, or Arabic.
Ordinal numbers ("1st, 2nd") use a separate CLDR rule set and ICU's, not plural.
zero is a grammatical form some languages use for the literal number 0 in a sentence, it is not a UI empty state hook.
The whole sentence, plural block included, is one catalog entry, don't concatenate anything around it.


Part 9. Gender Context And Select.

Gender, Context & select.
A lonely string is a guess translators have to make blind, select and real context turn that guess into a fact.

Tier: 5/10 Gender, Context & select Lesson handle:

Intuition.

You already learned, in the pluralization lesson, that "how many items" is a fact about grammar, not a fact you can fake with an. This lesson is the same move applied to a second grammatical fact: agreement. Many languages change a word's form depending on who or what it refers to, the gender of the subject, the formality of the audience, the grammatical case, whether the noun is animate. English mostly hides this (it has "he/she/they" but few other agreement markers), which is exactly why English speaking engineers under build for it. The moment your string touches French, German, Spanish, Russian, Polish, Arabic, or Hebrew, adjectives, past participles, and articles can all need to change shape depending on a variable your code already has sitting in a database column.

The second half of this lesson is a different problem that rhymes with the first: the word "post" in English can mean a mailbox delivery, a blog entry, or the act of publishing something. A translator handed the bare string with no surrounding information cannot know which meaning you intended, and in most target languages those three meanings are three completely different words. Two failure modes, one root cause, the catalog entry didn't carry enough information for a human (or a formatter) to produce a grammatically and semantically correct sentence. The fix for both is the same discipline: stop collapsing distinct meanings into one key, and start attaching the context that meaning requires, either structurally, via ICU select, or informationally, via a comment or screenshot next to the key.

What's actually happening.

Gender/agreement is a closed set, just like plural categories.

Recall from Lesson 4 that CLDR defines a finite set of plural categories per language, and ICU plural lets the catalog branch on that fact without code involvement. select is ICU MessageFormat's general purpose sibling: it branches a message on the value of any enumerated variable, not just count. Grammatical gender is the classic use, but select covers any closed set, formality register (tu/vous), audience type, item category, whatever your target languages need to agree on.

The critical design decision is: the variable being selected on is a fact your application already has (a user's stated pronoun, a grammatical gender attribute stored per noun in your content model, a formality setting). select doesn't invent that fact, it gives the catalog a place to branch on it that a translator can see and edit per locale, instead of that branching logic living in application code where a translator can never reach it and a code reviewer has no way to know which languages need it.

This looks almost too simple in English, which is precisely the trap: an English only reviewer sees three cases that all say roughly the same thing and wonders why the machinery exists. The payoff shows up in the French translation of that same key, where "updated" (a past participle) has to agree with the subject's gender, vs, a distinction English doesn't make at all. If the translator only gets one flat string with no select, they have no legal place to encode that agreement; they either guess a gender, refuse the string, or the PM ships it wrong for half the userbase.

select and plural nest, because grammar doesn't respect your abstraction boundaries.

Real messages are frequently gendered and counted and selected on audience, all in the same sentence. ICU MessageFormat lets you nest select inside plural inside select, because the underlying grammars require it, a Slavic language might need a different plural category depending on grammatical gender of the counted noun. This is not gold plating; it's the actual shape of the linguistic fact you're modeling. The discipline from Lesson 4 still applies: this branching lives in the catalog, authored or reviewed by someone who knows the target grammar, never replicated as string typed logic in application code.
Common misconception: "I'll just use they for everyone and skip the gendered branches, it's inclusive and it's less work." Two separate problems hide in that shortcut. First, they as a genderless default is itself an English specific convention; plenty of target languages have no equivalent genderless pronoun, so the translator is handed the same missing fact you refused to encode, just later. Second, select isn't only about people's pronouns, verb agreement, article choice, and adjective endings can be forced by the grammatical gender of a thing (a product, a document, an app feature) that has no personal pronoun at all. Skipping select doesn't dodge the grammar; it just moves the guess downstream to someone with less context than you had.

other is not "the English case", it is the CLDR guaranteed fallback.

Same rule as Lesson 4's plural categories: every select needs an other branch, and it must be present even when you're confident you've enumerated every value your variable can take today. other is what the ICU formatter falls back to for any value that doesn't match a named branch, a new gender value added later, a data entry typo, a locale where the category set differs from what you assumed. Treat other as the safety net it is, not as a synonym for "the default/English behavior," because in a language with three grammatical genders, "the English behavior" isn't even a coherent concept to translate.

Context is the same problem when the ambiguity is meaning, not grammar.

select solves ambiguity that's structural, the code has the variable, it just needs a legal branch point in the catalog. But a lot of translation ambiguity is semantic: the string is grammatically complete and unambiguous to the person who wrote it, and completely opaque to someone who only sees the bare key and value.

Both entries hold the literal string. In German, one becomes Beitrag (a thing) and the other becomes (an action), entirely different words, and no algorithm can tell them apart from the string alone. This is why distinct meanings get distinct keys even when the English text is identical: the key post noun vs post verb is metadata that survives into the translation file, while a shared key post used in two UI locations for two different senses will eventually get "helpfully" deduplicated by someone who didn't know the meanings diverged, and one of the two surfaces silently breaks.

Beyond the key split, translators work better, and guess less, with a comment attached to the key describing where and how the string is used ("button label, appears on the compose screen, means 'publish this draft'"), and ideally a screenshot or link to the live UI for strings where layout, tone, or surrounding text matters. Most catalog formats support a comment field for exactly this reason ( comment conventions in JSON based tools, before an entry in gettext files, "developer notes" fields in the TMS). An extraction pipeline (Lesson 2) that pulls the string but drops the surrounding comment has thrown away the one piece of information that would have kept the translation correct.

Two different ambiguity problems, two different fixes, but both keep the decision out of application code and inside the catalog where a human translator can see and correct it.

The workflow (copy this).
Identify variables that force grammatical agreement. Ask, for every message with a subject: does this language's target set include languages where the verb, adjective, or article changes shape based on that subject's gender, formality, or category? If the answer is "for at least one target locale, yes," that's a select candidate, not a code level if.
Write the message as one ICU select template, not a branch in code. Put the branching inside the catalog string, keyed on a variable name your application already populates (gender, formality, audience). Nest plural inside select (or vice versa) if both facts vary independently in the same sentence.
Always include an other branch, even if you believe the variable's domain is fully enumerated. Treat it as CLDR's escape hatch, not as "the English case."
Audit every existing key for hidden polysemy. Search the catalog for strings that are reused across more than one UI location or more than one grammatical role (noun vs. verb, adjective vs. label). Split any key where the meaning diverges by location, even if the English text is byte identical.
Attach a translator comment to every key that isn't self explanatory from the string alone. State where it appears, what UI element it is, and what it means if the plain word is ambiguous (homonyms, abbreviations, brand terms).
Attach a screenshot or a link to the live surface for layout sensitive or tone sensitive strings, buttons, headlines, anything where surrounding whitespace or a nearby image changes what "correct" translation looks like. Most TMS platforms have a field for this; use it rather than relying on the translator to go find the screen themselves.
Review nested select/plural templates with someone who reads the target grammar, or at minimum verify against CLDR's documented category set for that locale, don't guess grammatical gender rules for a language you don't speak.

Produce the artifact.

Take one message from your own project (or the example below) that varies by a person's gender or role, and produce two things: the ICU select template, and the catalog entry plus comment pair for a separate, ambiguous key nearby.

1. The select template, in your catalog format (JSON shown, with an ICU MessageFormat value):

2. A translator context entry for an ambiguous key. Pick a real homonym or role ambiguous string from your UI, not a hypothetical, and write the comment a translator would actually need:

If your catalog tooling supports a linked screenshot field, note the field name and the asset path you'd attach (e.g., ), you don't need to produce the actual image for this exercise, just show where it plugs into the pipeline.

Verify: for the select template, confirm every named branch category is one your target locale's CLDR data actually defines (don't invent a category), and confirm other is present. For the comment, confirm a stranger with zero access to your codebase could translate the string correctly using only the value plus the comment.

Pitfalls.
Writing the gender/formality branch in application code instead of the catalog. hides the branch from translators entirely and forces every new locale's linguistic requirements to be re implemented as new code branches instead of new catalog entries.
Treating they/singular they as a universal genderless fallback. It solves an English UX problem but doesn't remove the underlying grammatical fact for languages that lack an equivalent, the other branch still has to be a real, reviewed translation, not an assumption that it maps cleanly.
Reusing one key for two meanings because the English text is identical. This is the single most common way homonym bugs ship, "Post," "Share," "Book," "Right," "Close" all have multiple senses in English that fan out into unrelated words elsewhere. Different meaning, different key, always.
Extraction tooling that strips comments. If your Lesson 2 extraction pipeline pulls the string value but not an adjacent comment or note, that context never reaches the TMS, and you've silently reverted to "lonely string, guess required."
Skipping the other branch in select because you're sure you've listed every gender/category value today. New values get added (a new user selectable pronoun option, a new content category) and other is what keeps the app from throwing or displaying a raw key instead of falling back gracefully.
Assuming grammatical gender only applies to people. Many languages assign grammatical gender to inanimate nouns too (a product, a document, an error), select branches on whatever categorical variable the grammar needs, not exclusively on a human user's identity.
Confusing formality/register with gender as "the same kind of thing" and hardcoding one specific solution for both. They're both select shaped problems but they're different variables with different value sets per locale (some languages have no formality distinction; some have three or more registers), don't assume a select template designed for gender can be trivially repurposed for formality without checking that locale's actual category set.

Terms used.
ICU MessageFormat select, the ICU syntax construct that branches a message template on the value of a caller supplied variable, matching against named categories with a mandatory other fallback.
Grammatical gender/agreement, a language rule requiring verbs, adjectives, articles, or participles to change form based on the gender (or other class) of the noun or subject they refer to; distinct from a person's real world gender identity, though the two interact in messages about people.
Formality/register, the linguistic distinction between formal and informal address (e.g., French tu/vous, Japanese honorific levels), another closed set variable that can be modeled with select.
CLDR category set, the Unicode Common Locale Data Repository's documented, per locale enumeration of valid values for a select able linguistic fact (e.g., which plural categories, which grammatical genders a language distinguishes).
Homonym / polysemous string, one written word or phrase that carries two or more distinct meanings depending on context (e.g., "Post" as noun vs. verb), which typically require separate catalog keys because they translate to different words.
Translator comment / developer note, metadata attached to a catalog key (via comment, comment lines, or a TMS's notes field) describing where and how a string is used, so a translator without codebase access can disambiguate it correctly.
TMS (Translation Management System), the platform (covered in depth in Lesson 9) that translators work in; it's the destination for both the extracted string and any comment/screenshot context attached to it.

Going deeper.
The Unicode ICU MessageFormat guide documents the full select and nested plural/select syntax, including worked multi language examples, the authoritative reference for exact syntax and edge cases beyond what's shown here.
CLDR's locale data (browsable via the Unicode CLDR site) lists the actual grammatical gender and plural category sets per language, consult it rather than guessing when writing or reviewing a select template for a language you don't speak.
Lesson 4 (Pluralization & ICU MessageFormat) is the direct prerequisite for the nesting patterns shown here, if plural inside select felt unfamiliar, revisit that lesson's ICU syntax section first.
Lesson 9 (Translation Workflow, Fallback Locales & Content vs UI Strings) covers where translator comments and screenshots actually live in a production pipeline, this lesson covers why they matter; that one covers the system that carries them from your catalog to a human translator.

Check yourself.
Why does select need a mandatory other branch even when you're confident you've enumerated every value the variable can currently take?
A UI has a button labeled "Close" that appears both on a modal dialog (meaning "dismiss this") and on a listing for a finished auction (meaning "this listing has ended / is closed"). Should these share one catalog key or use two? Why?
What real world fact must already exist in your application's data model before you can write a select template branching on grammatical gender, and what happens if that fact isn't actually available at the point where the message is formatted?
Why is hardcoding in application code worse than putting the equivalent branch inside an ICU select template in the catalog, even though both technically "handle" the gender case?
Name two kinds of context (beyond the bare string value) a translator might need to correctly translate an ambiguous UI label, and where each typically lives in a catalog/TMS pipeline.

Answers
other is the guaranteed fallback for any value that doesn't match a named branch, new categories get added later (a new pronoun option, a new content class), and without other the formatter has nothing safe to fall back to, risking a crash or a raw unformatted key showing on screen.
Two keys. Even though the English word "Close" is identical in both places, the meaning differs (an action/verb vs. a state/adjective describing the listing), and most target languages use entirely different words for those two senses, collapsing them into one key means whichever translation is chosen will be wrong on one of the two screens.
The application needs the actual gender/category value as data before formatting the message, e.g., a stored user attribute or a content model field, not just a hope that "we'll add it later." If that fact isn't available at format time, the code has nothing to pass as the select variable and will either fail or fall through to other, which is why other must be a real, reviewed translation and not a placeholder.
The code level if hides the linguistic branching from the translator entirely, every new locale's grammar needs get re implemented as new code paths instead of new catalog entries a translator can edit directly, and a code reviewer with no linguistics background has no way to know which languages are affected or whether the branch is even complete.
A developer/translator comment describing where and how the string is used (lives as a comment/ comment/TMS notes field attached to the key), and a screenshot or link to the live UI surface for layout or tone sensitive strings (lives as an attached asset or URL field in the TMS, carried alongside the extracted string).

TL;DR.
Grammatical agreement (gender, formality, case) is a closed set linguistic fact, just like plural category, model it with ICU select in the catalog, never as a branch in application code.
select branches on a variable your application already has (stored gender, formality setting, category), it doesn't invent the fact, it gives the catalog a legal place to branch on it.
select and plural nest freely because real grammars require it; the branching still lives entirely in the catalog, reviewable by someone who knows the target language.
Every select needs a mandatory other branch, treat it as CLDR's safety net, not as "the English default."
Singular they is not a universal fix for the gender problem, it solves an English UX preference, not the grammatical fact other languages still need encoded.
A bare string is ambiguous the moment it has more than one plausible meaning (homonyms, noun/verb splits, unclear UI role), split ambiguous meanings into distinct keys even when the English text is identical.
Attach a translator comment (where/how the string is used) and, for layout or tone sensitive strings, a screenshot, this context has to survive extraction and ship with the key to the TMS.
The underlying discipline is identical across both halves of this lesson: keep every branching decision and every disambiguating fact inside the catalog/TMS pipeline, where a human translator can see and correct it, never buried in code or silently assumed.


Part 10. Dates Numbers And Currency.

Locale Aware Dates, Numbers & Currency.
Store the canonical machine value once; format it for a locale only at the last possible moment, with a CLDR backed library doing the work.

Tier: 6/10 Locale Aware Dates, Numbers & Currency Lesson handle:

Intuition.

Picture a number on a screen. Is that one thousand two hundred thirty four point five six, or one point two three four thousand fifty six? In the US it's the former read with the wrong punctuation; in Germany it's exactly what it looks like, a thousands separator of and a decimal comma. Same digits, opposite meaning, depending entirely on who's looking at the screen.

Dates have the same trap in a more dangerous shape. is March 4th to an American and April 3rd to almost everyone else. That's not a cosmetic quibble, it's a support ticket, a missed flight, a medication taken on the wrong day, an invoice with the wrong due date.

The lesson from rung 3 was: never assemble a sentence with string concatenation, because grammar varies by language. This lesson is the numeric sibling of that idea: never assemble a date or number by hand, with manual separators, manual month names, manual currency symbols, because formatting conventions vary by locale exactly as much as grammar does. The fix has the same shape too: push formatting to the edge, and let a library that actually knows the rules do it.

The twist that trips people up is that this isn't only a display problem. It's also a storage problem. If you format early and store the formatted string, you've baked one locale's assumptions into your data forever. The rule this lesson teaches: store the canonical, unambiguous, machine readable value; format it fresh, in the viewer's locale, every single time it's rendered.

What's actually happening.

There are three conventions that differ by locale, and they differ independently of each other, a locale's date order doesn't predict its number separators, and its number separators don't predict its currency symbol placement:
Date order and format. Month day year (US) vs day month year (most of the world) vs year month day (ISO, and the convention in much of East Asia). Separators vary too (, ). Written out month names obviously need translation, but even numeric only dates aren't safe to eyeball across locales.
Number formatting. The decimal separator and the digit grouping (thousands) separator swap between and across locales ( vs vs with a space). Some locales group digits in threes throughout; others (e.g. the Indian numbering system) group differently after the first three digits.
Currency. The symbol, its position (before or after the number), whether there's a space, and, critically, the number of decimal places are all locale and currency dependent, and the currency and the locale are two separate axes. A US based site showing a price to a user in Tokyo might legitimately need to show with zero decimal places (yen doesn't subdivide in practice) formatted with Japanese conventions, or it might need to show a USD price formatted for a Japanese reader (, still Japanese digit grouping habits, but the dollar sign and two decimals belong to the currency, not the locale). Locale governs how the number looks; currency code governs what the number means and how many decimal places are correct. Conflating them is the single most common bug in this space.

The engineering answer to all three is CLDR, the Unicode Common Locale Data Repository, the same data source that defines the plural categories from rung 4. CLDR is a giant, continuously maintained dataset that answers "how does locale X format a date/number/currency" so that no application developer has to hand maintain that knowledge. You don't consume CLDR directly; you consume it through a library that wraps it. In JavaScript that's the built in Intl object (Intl.DateTimeFormat, Intl.NumberFormat); most other ecosystems have an equivalent (ICU4J for Java, ICU4C/related bindings elsewhere, babel in Python, etc.).

The architectural principle underneath all of this:
Store the canonical machine value, an ISO 8601 timestamp/date string, or a numeric type with an explicit unit (a number of minor currency units, or a decimal with an explicit currency code attached). Never store a pre formatted string as your source of truth.
Format only at the presentation edge, using the CLDR backed library, fed by (a) the value, (b) the target locale, and (c) for currency, the currency code.
Never hand roll separators, hand roll month names, or hand roll currency symbols. If you're writing a switch statement on locale to decide whether to put a comma or a period, you have re implemented a worse, incomplete copy of CLDR and it will drift out of date and miss locales you didn't think to test.

This is the same "capability vs content" split from rung 1, applied to numbers: your code builds the capability to format for any locale (by delegating to Intl), and the locale itself supplies which convention wins at render time.

One canonical value, many correct looking outputs, formatting is a pure function of (value, locale) applied only at render time.
Common misconception: "I'll just detect the user's country and hard code the right format for that country." Locale is not country, and users move, travel, and use multi lingual devices (rung 1 covered this). A French speaking user with their OS set to browsing from a Tokyo hotel wifi should see French Canadian number formatting, not Japanese formatting inferred from IP geolocation. Read the locale, from the header, an explicit user preference, or the platform's locale API, not the network location.
Common misconception: "Currency formatting is just number formatting with a $ glued on the front." The symbol's position, the decimal place count, and even whether the currency code or the symbol is shown at all are locale dependent even for the same currency. USD shown to a US reader is; USD shown to a German reader is often. The currency doesn't move, the locale changes how it's dressed.

The workflow (copy this).
Decide the canonical storage shape before you write any formatting code.
Dates/times: ISO 8601, stored as a UTC instant if it represents a moment in time (ties into rung 7 on timezones), or as a plain if it represents a date with no time component (a birthday, a deadline that's genuinely date only).
Plain numbers: a numeric type, no separators, no symbols, decimal point only (this is a machine format, not a display format, never locale sensitive at rest).
Money: never a float. Store an integer count of minor units (cents) alongside an ISO 4217 currency code (, ), or a fixed point/decimal type designed for money if your stack has one. Two fields, always together, an amount without a currency code is meaningless, and a currency code without knowing the minor unit convention (JPY has none; most have two; a few have three) will silently misplace a decimal point.
Never format at write time. If you're tempted to format a date "just to save it looking nice," stop, that's the concatenation anti pattern's numeric twin. The formatted string is disposable output, regenerated on every render.
At render time, get the viewer's locale from a real signal: browser/OS locale API, header (parsed properly, taking quality values into account), or an explicit stored user preference, in that order of precedence, typically with explicit preference winning if set.
Call the CLDR backed formatter with the value, the locale, and (for money) the currency code together. Don't split the job, don't manually prepend a symbol you looked up in a table while calling Intl.NumberFormat for the digit grouping. Let one call own the whole formatted string.
Test with a non default locale early, the same way pseudo localization forces UI bugs to surface (previewed here, covered fully in rung 10). Format a large four digit number and a currency value in at least one locale that uses for decimals and one that uses non Latin digit systems if your product supports them, and eyeball the output, don't just trust that the API call "worked" because it didn't throw.
Never build a date or currency string by hand for anything the user sees. If a teammate writes $ month /$ day /$ year or$$ amount.toFixed(2) anywhere in UI facing code, that's the same category of bug as the concatenated sentence anti pattern, it happens to work for one locale and silently misrenders for every other one.

Money is never formattable from the amount alone, the currency code is a required input, not an afterthought.

Produce the artifact.

Build a small, concrete formatting utility, this is the artifact for this lesson, and it's the piece of code most teams actually end up with in production.

Scenario: an e commerce order summary needs to show an order date and a line item price to users in different locales. The canonical data coming back from the API looks like this:

Note: minor units of JPY is not ¥1,299.00, JPY has zero minor units in practice, so this is ¥129,900. This is exactly the kind of bug that a naive assumption produces; the minor unit count is a property of the currency, and Intl.NumberFormat's currency formatter already knows it, which is one more reason to let the library own this rather than hand rolling it.

Rendered for three viewers looking at the same stored record, no branching logic in the app beyond passing the locale through:

Same two stored fields, three correct renderings, zero locale specific code in the application beyond "pass the locale string through." That's the artifact: one storage shape, one formatting call site, formatting delegated entirely to the CLDR backed library.

Pitfalls.
Storing the formatted string instead of the canonical value. Once is in the database with no indication of which convention produced it, it's ambiguous forever, you cannot safely reformat it for another locale because you don't know if it means March 4 or April 3.
Using a float for money. Floating point binary representation cannot exactly represent most decimal fractions, so repeated arithmetic on float currency values accumulates rounding error. Use integer minor units or a proper decimal/fixed point type.
Hard coding "divide by 100." Not every currency has two minor unit digits, JPY has zero, and a handful of currencies have three. Derive the divisor from the currency code, don't assume.
Conflating locale and currency. The locale controls how digits are grouped and where the symbol sits; the currency code controls what the symbol/code is and how many decimals are correct. They're independent inputs to the same formatting call, never infer one from the other (don't assume a locale means the amount is in EUR).
Deriving locale from IP geolocation or server timezone. Neither is the user's actual language/formatting preference. Use a real locale signal (browser/OS setting, explicit user preference).
Parsing dates with locale naive string splitting. Given, tells you nothing about which field is the month. If you must parse a display formatted date (avoid this if at all possible), you need to know the locale it was formatted in, or better, receive/require ISO 8601 at every system boundary instead.
Trusting that "it renders without an error" means it's correct. for a malformed or unsupported locale tag will often silently fall back rather than throw, and a fallback locale can produce plausible looking but wrong output. Actually read the rendered string during testing, in more than one locale.
Formatting on the backend and shipping a formatted string to the frontend. This forces the backend to know the viewer's locale (often it doesn't, or only weakly does via headers) and prevents the client from reformatting on locale change (e.g., a user switching language mid session). Prefer shipping the canonical value and formatting client side, unless there's a specific reason (e.g., server rendered SEO pages) to do otherwise, and even then, pass the locale through explicitly rather than guessing.

Terms used.
CLDR (Common Locale Data Repository): Unicode's dataset of locale specific formatting rules, date patterns, number separators, currency symbols and placement, plural rules (rung 4), and more. The authoritative source almost every i18n library wraps rather than reimplements.
Intl: The built in JavaScript API (Intl.DateTimeFormat, Intl.NumberFormat, etc.) that wraps CLDR data to produce locale correct formatted strings without a third party library. Other languages/runtimes have their own CLDR backed equivalents.
ISO 8601: The international standard for representing dates and times unambiguously as text (e.g., ), independent of any locale's display convention. The correct format for canonical storage and machine to machine exchange.
ISO 4217: The international standard three letter currency code system (USD, JPY, EUR). Always store this alongside any monetary amount.
Minor units: The smallest denomination of a currency for accounting purposes (cents for USD, and notably none for JPY). The divisor between a currency's "major" display unit and its stored integer amount.
Locale negotiation: Determining which locale to actually use for a given user/request, typically from an ordered list of preferences (browser setting, saved preference) rather than a single hard coded guess. Covered more fully in rung 9.

Going deeper.
Read the actual output of in a browser console for a handful of locales, seeing the maximumFractionDigits field change per currency (not per locale) makes the locale/currency split concrete.
Look at how your money type is modeled in your own codebase or ORM right now, if it's a float or decimal without an attached currency code stored alongside it, that's a latent bug waiting for a non USD customer.
CLDR itself is publicly browsable; skimming the raw date pattern or number pattern data for a few contrasting locales (e.g., ) is a fast way to internalize just how much varies that code should never hard code.
This lesson deliberately stayed inside "what day/number is displayed," treating instants as already correct UTC values. The separate question of which day it is right now for this viewer, DST, odd UTC offsets, and timezone conversion, is rung 7, Timezone Correct Time Display.

Check yourself.
Why is storing a pre formatted date string like a problem, even if it displayed correctly for the user who created it?
What two pieces of information does a monetary amount require to be formattable, and why is one insufficient without the other?
Why shouldn't you hard code "amounts are in cents, divide by 100" as a universal rule for currency display?
What's wrong with inferring a user's locale from their IP address or server timezone?
Explain, in your own words, the difference between what "locale" controls and what "currency code" controls in a formatted price string.

Answers
The format is ambiguous without knowing which convention produced it (month first vs day first). Once stored, you can't safely reformat it for a different locale because you can't determine whether it means March 4 or April 3, the information about which convention was used wasn't preserved.
The numeric amount and the ISO 4217 currency code. The amount alone doesn't tell you what currency it's in, and the currency code alone tells you the minor unit convention and symbol but not the value, both are required inputs to a correct formatting call.
Not all currencies use two minor unit digits, JPY effectively uses zero, and some currencies use three. Hard coding a divide by 100 misplaces the decimal point for those currencies. The minor unit count should be derived from the currency code (e.g., via the CLDR backed library), not assumed.
IP address and server timezone reflect network location or server location, not the user's actual language/formatting preference, a traveling user or one on VPN/hotel wifi would get formatting for the wrong place. Locale should come from a real preference signal: OS/browser setting, or an explicit stored user choice.
Locale controls how the number looks, digit grouping, decimal separator, symbol position/spacing. Currency code controls what the number means, which symbol/code is shown and how many decimal places are correct for that currency. They're independent axes; the same currency can be displayed differently across locales, and the same locale can display different currencies.

TL;DR.
Store canonical, unambiguous machine values, ISO 8601 for dates/times, integer minor units + ISO 4217 code for money, never a pre formatted display string.
Format only at render time, using a CLDR backed library (Intl in JavaScript, or your platform's equivalent), never hand roll separators, month names, or currency symbols.
Locale and currency are independent inputs: locale governs how a number looks, currency code governs what it means and how many decimals are correct.
Never hard code "divide by 100" for money, derive the minor unit divisor from the currency code.
Get the viewer's locale from a real signal (OS/browser setting, explicit preference), never from IP geolocation or server timezone.
Money should never be a float; use integer minor units or a proper decimal type, paired with its currency code.
One stored record, formatted correctly for many viewers, with zero locale specific branching in application code, that's the architectural payoff.
Test formatting output in more than one locale; a formatter call that doesn't throw is not proof it's correct.


Part 11. Timezone Correct Display.

Timezone Correct Time Display.
Store instants in UTC, render them in the viewer's IANA zone, and treat "what day is it" as a question with no answer until you name a place.

Tier: 7/10 Timezone Correct Time Display Lesson handle:

Intuition.

Two people finish the same video call. One writes "great meeting, see you at 3pm tomorrow" from Auckland. The other reads it in Denver and shows up at 3pm Denver time, twenty one hours late. Nobody's clock was broken. The message just didn't survive the trip, because "3pm tomorrow" isn't a fact about the world. It's a fact about a place.

This is the whole lesson in one sentence: a moment in time is a single, universal fact, the call ended when it ended, everywhere, at once, but the label we hang on that moment (3:00 PM, Tuesday) is local. It depends on which patch of the globe you're standing in, and which political jurisdiction decided that patch should be UTC+13 today but UTC+12 in three months because of daylight saving.

Software gets this wrong constantly because the two concepts share a data type. A Date object, a timestamp column, a datetime in your favorite language, they all look like they hold "a time." Some of them hold an instant (an unambiguous point on the universal timeline). Some of them hold a local, zone less reading (a wall clock face with no country attached). Mixing the two is like mixing "the temperature is 20" with "20 degrees Celsius vs Fahrenheit", the number means nothing until you know which system it's in, and if you silently assume the wrong one, you get a plausible looking, completely wrong answer. This lesson is about keeping those two categories apart from database column to pixel on screen.

What's actually happening.

There are exactly two kinds of time value, and every bug in this lesson comes from confusing them.

An instant is a point on the universal timeline, the actual moment something happened, independent of any observer. "The payment was captured at instant X" is true in Tokyo, true in Toronto, true on the International Space Station. The standard, boring, always correct way to store an instant is UTC (Coordinated Universal Time, the zone less reference line all other zones are offsets from), either as an ISO 8601 string with a Z or explicit offset, or as an epoch number (seconds/milliseconds since 1970 01 01T00:00:00Z). Both are unambiguous. Neither cares what zone you're in when you write them.

A local/civil/"wall clock" time is a reading with no zone attached, "3:00 PM" or "July 14th" with nothing else. It's not wrong, it's just incomplete: it's a label that needs a zone to become a real point in time. "The store closes at 9pm" is inherently local, it means 9pm wherever the store is, forever, even after that location's offset from UTC changes twice a year for daylight saving. If you "helpfully" convert that 9pm to UTC and store it as a fixed instant, you've silently baked in today's offset, and the store will start closing at the wrong wall clock hour the next time DST flips.

So the first design decision on any time shaped field is: is this an instant, or is this a civil time? Get that wrong and no amount of clever formatting saves you.

Takeaway: the store vs render split is the whole architecture, decide instant or civil once at write time, then always resolve the zone at render time, never bake it in early.

Why an offset is not a timezone.

tells you the current gap between a place and UTC. It does not tell you the rule for how that gap changes. New York is in January and in July, same city, same identity, two different offsets, because of daylight saving. If you store "the user is in UTC 05:00," you've frozen a snapshot of a rule that changes twice a year, and every date you compute for that user drifts wrong the moment DST flips.

The fix is to store an IANA time zone identifier, a name like, pulled from the IANA Time Zone Database (tzdb), the canonical, versioned registry of every zone's full historical and future DST rule set (governments change these rules, new entries ship in tzdb updates). The name is the durable fact; the offset is a derived value you recompute for any given instant. knows it's in January and in July, and it knows the exact date the switch happens, including edge cases like a country abolishing DST mid year. Naive offsets know none of that.
Common misconception: "I'll just store the UTC offset the user is currently in, like, and use that from now on." This is the single most common timezone bug in software. An offset is a fact about right now; a zone identifier is a rule about forever. Six months later the offset is stale and every scheduled or recurring time computed from it is wrong by an hour, silently, with no error thrown.

DST is not an edge case, it's the normal case.

Roughly 40% of the world's countries observe some form of daylight saving or seasonal offset change, and even the ones that don't still shift historically (countries have abolished, reinstated, and re abolished DST inside the same decade). Practically, this means:
The "spring forward" gap. When clocks jump from 1:59:59 AM to 3:00:00 AM, the wall clock time 2:30 AM does not exist that day in that zone. If a user schedules a reminder for "2:30 AM" on that date, your library needs a defined policy, most (Java's java.time, Python's zoneinfo via libraries like dateutil) shift it forward to the first valid instant, but you should know what your stack does rather than assume.
The "fall back" ambiguity. When clocks repeat 1:00, 1:59 AM twice, "1:30 AM" is genuinely ambiguous, it happened twice, an hour apart. A duration calculation ("how long between 12:30 AM and 1:30 AM") is either 1 hour or 2 hours depending on which 1:30 you mean, and there's no way to know without extra information (most zone aware datetime types carry a disambiguation flag or an explicit UTC offset for exactly this reason).
Elapsed time math must run in UTC, never in local time. "Add 24 hours" and "add one calendar day" are different operations across a DST boundary. Twenty four hours after 6:00 PM the day before a fall back is 5:00 PM the next day in local wall clock terms, not 6:00 PM, because one of those hours got repeated. If you need "the same time tomorrow," do the calendar day arithmetic in the local calendar (zone aware) and let the library resolve the resulting wall clock time back to an instant. If you need "24 real hours from now," do the arithmetic on the UTC instant. These are different questions with different correct answers, pick deliberately.

"What day is it" is a zone relative question.

At any given instant, it's genuinely a different calendar date in different parts of the world, up to two different dates simultaneously, separated by the International Date Line. This breaks intuitions that feel like they should be timezone independent:
A "daily" report, digest email, or usage cutoff ("billed as of end of day") has to declare whose day it means: the server's? The user's? UTC's? These give three different answers, and a global product with the wrong choice will show users an activity log that seems to lose or duplicate a day's worth of events near midnight.
"Today" in a UI has no meaning until resolved against a viewer's zone. A form pre filled with "today's date" server side, then rendered client side, is a classic off by one day bug for anyone whose local date has already rolled over relative to the server (or hasn't yet), most visible for users near the date line or simply on the opposite side of the planet from wherever the server happens to sit.
Recurring events anchored to "the 1st of the month" or "every Monday" are civil calendar concepts, not instant concepts, they belong in the local/civil time bucket from the store vs render decision above, resolved to an instant fresh at render/trigger time using the current zone rule, not computed once and frozen.

The workflow (copy this).
Classify every time shaped field as instant or civil before you write a single line of storage code. Ask: "does this refer to one fixed moment, or a recurring wall clock rule tied to a place?" Payment timestamps, log entries, message sent times becomes instant. Store hours, alarms, "remind me every day at 8am," birthdays becomes civil + place.
Store instants as UTC, as epoch millis/seconds or ISO 8601 with an explicit Z/offset. Never store an instant as unqualified local time with no zone attached, that value can never be correctly converted later, because the information needed to convert it was thrown away at write time.
Store civil times as (wall clock value, IANA zone identifier) pairs, or resolve them to an instant at the moment they're needed using the zone's current rule, not a cached offset.
Never invent your own DST math. Use your platform's zone aware datetime library (Intl.DateTimeFormat / Temporal in JS, java.time.ZonedDateTime in Java, zoneinfo/pytz successor in Python, etc.) backed by the IANA tzdb. Handwritten "add the offset" logic is where every bug in this lesson gets reintroduced.
Detect the viewer's IANA zone at render time, don't ask them to type it. in a browser reads it straight from the OS. Let users override it (frequent flyers, people scheduling across zones on purpose) but default to autodetected.
Render by converting the stored UTC instant into the viewer's zone at display time, using the CLDR backed formatting stack from Locale Aware Dates, Numbers & Currency so the date/number conventions also match the viewer's locale, not just the offset.
For anything cross zone sensitive in the UI (a meeting time, a deadline, a "this offer expires at"), show the zone abbreviation or a relative phrase ("in 3 hours") alongside the absolute time, and consider showing both parties' local times explicitly when scheduling between people ("3:00 PM your time / 6:00 PM their time") rather than trusting either side to do the math.
Audit for the anti patterns below before shipping: any place doing manual offset arithmetic, any place storing an offset instead of a zone name, any "add 24 hours" that should be "add 1 day," any server side "today" leaking into a global UI.

Takeaway: the instant crosses the wire once as UTC; every viewer converts it locally at render time, so the underlying fact never has to be re derived or guessed.

Produce the artifact.

Take one time shaped feature from a real or hypothetical product (a "scheduled post," a "subscription renews on," a "support hours," anything with a clock in it) and write a one page Timezone Decision Record with these sections:
Field name and description.
Instant or civil? State which, and why, in one sentence.
Storage format. Exact type/format (e.g., "epoch millis, UTC" or "local time string + IANA zone column").
DST behavior required. What should happen at spring forward and fall back for this specific field? (E.g.: "support hours: if the gap swallows the opening time, open at the first valid instant that day.")
Render rule. What zone is used to display it, and is that zone auto detected, fixed to the record's own place, or user overridable?
One failure mode this design prevents, phrased as a concrete before/after scenario like the Auckland/Denver one above.

This is deliberately small, the discipline is in being forced to answer all six questions for a real field, not in writing a lot of prose.

Pitfalls.
Storing local time with no zone, "because the server's in one zone anyway." Works until the product has a second user, a second data center, or the server's zone setting changes. The stored value becomes permanently ambiguous, there is no way to recover which instant it meant.
Storing a UTC offset instead of an IANA zone name. Covered above, an offset is a stale snapshot, a zone name is a rule. If you only have room to store one string, store the zone name.
Doing date arithmetic on local time when you mean elapsed real time, or vice versa. "24 hours from now" and "this time tomorrow" cross a DST boundary differently. Pick the one the feature actually needs.
Trusting client clocks for anything security or billing sensitive. A device's local clock can be wrong, spoofed, or simply in the wrong zone from a stale setting. Timestamp security critical events (token issuance, payment captures) server side in UTC.
Formatting instants without converting zones first. Calling a date formatting function directly on a raw UTC instant and displaying the result as if it were local time, the classic bug of showing to a Denver user as if it read their time, six hours off.
Comparing/sorting timestamps that mix formats, some rows stored as UTC epoch, others as unzoned local strings from an older code path, both in the same column after a schema migration that didn't backfill correctly. Sorts and range queries silently produce wrong order for the mismatched rows.
Testing only in the developer's own zone. A bug that only appears for zones with positive UTC offsets, or only near a DST transition date, will never surface in CI or manual testing unless you deliberately test with multiple zones and multiple dates (this connects to pseudo localization and systematic i18n testing in Testing & i18n Governance).
Treating a fixed offset like as equivalent to a real zone for scheduling recurring events. Fine for a one off instant; wrong for anything recurring, because it never picks up future DST rule changes for that region.

Terms used.
Instant, an unambiguous, universal point on the timeline, independent of any observer's location; the same instant is "the same moment" everywhere.
Civil time / wall clock time / local time, a date and time reading with no zone attached (e.g., "3:00 PM"); incomplete until paired with a zone or place.
UTC (Coordinated Universal Time), the zone less reference timeline that all time zones are defined as an offset from; the correct storage format for instants.
UTC offset, the current gap between a zone and UTC (e.g., ); derived and time varying, not a stable identity.
IANA time zone identifier / tzdb, a name like from the IANA Time Zone Database, encoding a region's full historical and future DST rule set; the correct value to store for civil times tied to a place.
DST (Daylight Saving Time), a seasonal shift in a zone's offset from UTC, observed by many but not all regions, on dates that themselves can change by law.
Spring forward gap, the nonexistent wall clock interval skipped when clocks jump ahead for DST.
Fall back ambiguity, the wall clock interval that occurs twice when clocks are set back for DST.
Epoch time, an instant expressed as a count of seconds or milliseconds since 1970 01 01T00:00:00 UTC.

Going deeper.
The IANA Time Zone Database itself (search "IANA tzdb" / ) is worth skimming once, seeing the raw historical rule changes (countries that added, dropped, and re added DST) makes the "offset is not identity" point viscerally clear.
Your platform's zone aware datetime API docs are the actual reference you'll use day to day: Temporal (the modern JS date/time proposal built to fix Date's zone problems) or Intl.DateTimeFormat for now, java.time in Java, zoneinfo in modern Python. Read the section on ambiguous/skipped local times specifically, that's where the design decisions in this lesson get made concrete in API form.
Cross link forward to Locale Aware Dates, Numbers & Currency for the formatting convention half of this problem (date order, separators), this lesson is about which instant, that one is about how to write it once you have it.

Check yourself.
Why is storing a UTC offset (like ) instead of an IANA zone name (like ) a bug waiting to happen?
A recurring "store closes at 9pm" rule, should it be stored as a UTC instant or as civil time + zone? Why?
What's the difference between "add 24 hours" and "add 1 day" across a DST boundary, and when would you want each?
A user in Auckland and a user in Denver open the same event page. What should be the same between what they see, and what should differ?
Why can't a server side "today's date," computed once and sent to all clients, be correct for every viewer?

Answers
An offset is a snapshot of the current gap between a zone and UTC; it doesn't encode the rule for when that gap changes (DST transitions). Six months later the real offset for that zone may differ, but the stored value never updates, so any computation using it silently drifts wrong.
Civil time + zone. The intent is "9pm in that place's local sense," which must stay 9pm local even as the zone's UTC offset shifts twice a year for DST. Storing it as a fixed UTC instant bakes in today's offset and makes the store close at the wrong wall clock hour after the next DST change.
"Add 24 hours" is real elapsed time math and should run on the UTC instant. "Add 1 day" is calendar math and should run on the local civil date, letting the zone rule resolve the resulting wall clock time back to an instant, because a calendar day can be 23, 24, or 25 real hours long across a DST transition.
The underlying instant (the actual UTC moment the event occurs) is identical for both, that's the whole point of storing instants in UTC. What differs is the rendered wall clock label, because each client converts the same instant into its own detected IANA zone at display time.
Because "today" is a civil calendar concept that depends on which zone you're standing in, at any given instant, it can already be tomorrow in one zone and still yesterday in another. A single server computed "today" applies one zone's answer to everyone, producing an off by one day result for viewers whose local date hasn't rolled over yet, or already has.

TL;DR.
Every time value is either an instant (a fixed universal moment) or civil time (a zone less wall clock reading), classify each field before storing it.
Store instants as UTC (epoch or ISO 8601 with explicit offset/Z). Never store an unqualified local time for something meant to be a fixed moment.
Store civil, place tied rules (store hours, recurring reminders) as wall clock value + IANA zone identifier, resolve to an instant fresh at render/trigger time.
An offset is not a zone: is a stale snapshot; is a durable rule that already knows every past and future DST transition.
DST is the normal case, not an edge case, expect spring forward gaps (a wall clock time that never happens) and fall back ambiguity (a wall clock time that happens twice).
Do elapsed time math ("24 hours from now") in UTC; do calendar math ("same time tomorrow") in local civil time, they diverge across DST boundaries.
"What day is it" has no answer until you name a zone, a single server side "today" is wrong for viewers on the other side of the date rollover.
Always convert to the viewer's zone at render time, using platform zone aware libraries backed by the IANA tzdb, never hand roll offset arithmetic.
Detect the viewer's IANA zone automatically (e.g. ), and allow override for cross zone scheduling use cases.
Test with multiple zones and dates near DST transitions, a developer testing only in their own zone will never see these bugs locally.


Part 12. Rtl And Bidirectional Layout.

RTL & Bidirectional Layout.
Flipping a UI for Arabic or Hebrew is a layout problem with a known solution, not a per screen art project.

Tier: 8/10 RTL & Bidirectional Layout Lesson handle:

Intuition.

Picture your app's toolbar: logo on the left, search bar in the middle, avatar menu on the right. Now picture a native Arabic or Hebrew reader looking at that toolbar. Their eyes start at the right edge, same as they'd start reading a sentence. If your layout doesn't flip, the "start" of their visual scan lands on your avatar menu, the least important thing on the bar, and the logo, the thing that should anchor their orientation, is buried at the far end of their reading direction.

The instinct many teams have is to treat this as a translation problem: ship Arabic strings, call it done. But RTL isn't about the words, it's about the geometry. Margins, padding, icon direction, the order of items in a nav bar, where the scrollbar sits, which way a "back" chevron points, where a progress bar fills from, all of it has to mirror. If you hardcode everywhere, you haven't shipped Arabic, you've shipped English text glued into an English shaped box, which is unreadable and looks broken even to someone who doesn't speak a word of your UI.

The good news is that this isn't a screen by screen art project. Browsers and native UI frameworks have a single global switch, set (or the platform equivalent) and most of the geometry inverts automatically, provided you wrote your CSS in direction agnostic terms in the first place. The lesson here is really two lessons stacked: (1) stop writing physical CSS (left/right) and start writing logical CSS (start/end), so the one global flip actually works, and (2) understand that not everything flips, numbers, embedded English brand names, and phone numbers stay LTR even inside an RTL sentence, and that's what the Unicode bidi algorithm exists to sort out automatically within a line of mixed text.

What's actually happening.

There are three separate mechanisms in play, and conflating them is where most RTL bugs come from.

1. Document/element direction (dir attribute). This is a coarse, structural setting. You set on (or a locale specific subtree) and the browser's default rendering engine changes: text alignment defaults to right, block level layout mirrors, form controls mirror. This is not CSS, it's an HTML attribute (there's a CSS direction property that does similar work, but dir is preferred because it also affects the Unicode bidi algorithm's base direction, which pure CSS doesn't).

2. Logical CSS properties. Historically CSS was written in physical terms. Every one of those is wrong in an RTL context unless you also write a mirrored override. Logical properties replace the physical axis (left/right, top/bottom) with a flow relative axis (/, /) that automatically resolves to the correct physical side based on dir. Write once, and it's in English and in Arabic, no override needed, no per locale CSS file, no JavaScript flip logic. This is the mechanical core of the whole lesson: you write the layout once, in logical terms, and the browser mirrors it for you.

3. The Unicode Bidirectional Algorithm (UBA). This is the piece that operates inside a single line of text, not at the layout level. Real world RTL text is rarely pure, an Arabic sentence containing an English product name, a Hebrew UI string with an embedded phone number, a mixed URL. Each character in Unicode has an implicit bidi class (strongly LTR, strongly RTL, or neutral/weak like digits and punctuation), and the UBA walks the text run and figures out which runs of characters need to visually reverse and which stay put, then reconciles it against the paragraph's base direction. You almost never implement this yourself, the browser's text renderer does it, but you need to know it exists, because it explains behavior that looks like a bug and isn't: numbers inside RTL text stay left to right (2024 doesn't render as 4202), while the RTL words around them still flow right to left. When the algorithm gets confused, usually at a boundary between a strong direction run and a neutral character like a dash or parenthesis, you get visibly wrong ordering, and that's what the Unicode control characters ( LRM, RLM, and the isolate characters, ) exist to fix by giving the algorithm an explicit hint.

These three mechanisms operate at different scopes, document, box, and character run, and a working RTL implementation needs all three to cooperate: dir sets the base direction, logical properties make the box model obey it, and the UBA (mostly automatic, occasionally hinted) handles the text itself.

One dir flip only pays off if your CSS is logical; text level ordering is a separate, mostly automatic algorithm that occasionally needs an explicit hint.

The other half of "actually happening" is text expansion and contraction, and it's not RTL specific but it's inseparable from this lesson because RTL locales are disproportionately where it bites. German and Finnish UI strings routinely run 30 40% longer than their English source for the same meaning; Arabic and Hebrew can run shorter or longer depending on the phrase, but headline/label text in Arabic frequently needs more horizontal room because Arabic script has no letter case (no all caps compression trick) and certain UI conventions (justified text, letter spacing) behave differently. A button sized to fit "Save" in English with and no wrap allowance will truncate or overflow the moment it becomes "Enregistrer" or "حفظ المستند". The fix is the same discipline as logical properties: don't hardcode fixed pixel widths on anything that holds translated text, let containers grow ( not width, flexbox/grid with not fixed columns), and test with the longest realistic string, not the English one.
Common misconception: "RTL support means mirroring the text direction." No, text direction is what the UBA and dir already handle mostly for free. The actual work is mirroring the layout: nav order, icon direction (a "next" chevron must point left in RTL), alignment, iconography that implies directionality (an arrow pointing at a value), and scrollbars. Teams that translate strings into Arabic and ship without flipping dir or auditing physical CSS produce something that reads right to left inside boxes still shaped for left to right, which is worse than not translating at all, it signals "we didn't actually build this for you."

A second misconception worth flagging separately: not everything should mirror. Numerals stay LTR. A phone number stays LTR. Logos and brand marks with an inherent orientation don't flip. Media player controls are contested, some platforms mirror play/skip icons in RTL, others (notably video/audio timelines) deliberately keep the same left to right progress direction because "progress" is a universal physical concept, not a reading direction concept. There's no single universal rule here; check platform conventions (Apple's Human Interface Guidelines and Material Design both publish explicit RTL mirroring tables) rather than mirroring everything reflexively.

The workflow (copy this).
Audit for physical CSS. Grep the codebase for. Every hit is a candidate for conversion to a logical equivalent.
Convert to logical properties. / becomes /. / becomes /. left/right (in positioned layout) becomes /. becomes. becomes. For flexbox, prefer (which already respects dir) over manual hacks.
Set dir at the right scope. Usually driven by the resolved locale, set server side or at app shell hydration so there's no flash of wrong direction. If a page has isolated LTR content inside an RTL page (e.g., a code snippet, a URL, a user's English name), wrap it in explicitly rather than relying on the UBA to guess.
Audit iconography and directional affordances. Chevrons, arrows, "back"/"forward" controls, drag handles, before/after image sliders, decide per icon whether it should mirror (most navigational icons: yes) or stay fixed (play/pause, most media timelines, brand logos: usually no). Use CSS scoped to for the ones that should flip, rather than shipping two icon sets.
Give translated strings room to grow. Replace fixed width containers holding translated text with + flexible layout. Test buttons, labels, nav items, and table headers against your longest realistic translation, not just the English string.
Test with a real RTL locale, not just mirrored CSS. Set and load actual Arabic or Hebrew content (or pseudo RTL text, see the next lesson) and walk every screen. Automated logical property conversion catches structure; it doesn't catch a hardcoded icon or a JS computed inline style that bypasses CSS entirely.
Handle mixed direction edge cases explicitly. Numbers, phone numbers, code, URLs, and product names embedded in RTL sentences: verify they render left to right within the right to left flow. If the UBA gets a boundary wrong (common with dashes, colons, and parentheses next to numbers), insert a Unicode directional mark or, better, wrap the neutral content in an explicit isolate ( in HTML, or the FSI/PDI control characters) rather than fighting it with visual hacks.

Produce the artifact.

Two artifacts: a logical CSS conversion checklist you'd run as a lint pass, and a directional icon audit table.

1. CSS property mapping (paste as a reference or a codemod input)

2. Directional icon audit

Run the property mapping as a real grep across a target codebase before calling RTL "supported," and keep the icon table as a design review checklist for every new directional icon added afterward.

Pitfalls.
Global CSS overrides fighting the logical system. Some teams "support RTL" by shipping a second stylesheet with every left/right value manually swapped. This duplicates every layout decision, drifts out of sync the moment someone edits only the LTR file, and is exactly the maintenance burden logical properties exist to eliminate. If you're maintaining two parallel stylesheets for direction, you've solved the problem the hard way.
used to mean "align with the start of a sentence" instead of "align to the physical left edge." In RTL this renders text flush against the wrong edge, e.g., a right to left paragraph left aligned looks like a ransom note. Always reach for start/end, never left/right, for text alignment.
Forgetting inline (non CSS) styles and JS computed positioning. A set via JavaScript, or a canvas/SVG element positioned with absolute pixel math, bypasses dir and logical CSS entirely. These need explicit direction aware logic (check document.dir or the resolved locale) since the browser can't rescue you here.
Mirroring things that shouldn't mirror. Flipping a play button, a checkmark, or a "thumbs up" icon looks broken to everyone, RTL readers included, those symbols aren't reading direction dependent, they're universal or physically grounded. Blind "flip everything" scripts create this bug as often as they fix the real one.
Assuming RTL is only Arabic. Hebrew, Farsi/Persian, Urdu, and Divehi are also RTL, each with its own script and typography quirks (Hebrew has no letter joining like Arabic does; Urdu is often set in Nastaliq, a script with distinct line height needs). "RTL support" tested only against Arabic can still break for Hebrew if, say, you assumed all RTL scripts need extra line height for descenders.
Testing RTL only via a browser dev tool "flip" toggle without a real translation. The toggle proves your logical CSS works structurally, but it won't catch a string that's actually too long, a UBA ordering bug around a real Arabic numeral formatting convention, or a font that doesn't have the right Arabic glyphs. You need at least one pass with genuine target language content.
Ignoring that Arabic numerals in most Arabic speaking UI contexts are the same as Western numerals (0 9), while some contexts use Eastern Arabic numeral glyphs (٠١٢٣). Which one to use is a locale configuration decision (often surfaced by the number formatting library from the locale aware formatting lesson, not something to hardcode), and getting it wrong doesn't crash anything, it just looks foreign to the reader in a way they can't quite name.
Not budgeting layout width for languages that expand. This isn't RTL specific, but because it's evaluated in the same "does the translated build look right" pass, teams conflate "RTL is broken" with "this button is too narrow for German," when they're two distinct bugs needing two distinct fixes (direction vs. flexible sizing).

Terms used.
dir attribute, HTML attribute (ltr, rtl, or auto) that sets the base text direction for an element and its descendants; also feeds the Unicode Bidi Algorithm's base direction.
Logical CSS properties, Flow relative properties (, etc.) that resolve to the correct physical side automatically based on dir and writing mode, replacing left/right based physical properties.
Inline axis / block axis, The flow relative equivalents of horizontal/vertical: inline is the direction text flows within a line (left to right or right to left), block is the direction lines stack (normally top to bottom).
Unicode Bidirectional Algorithm (UBA / bidi algorithm), The Unicode Standard Annex number 9 algorithm that determines the visual ordering of mixed direction text within a line, resolving each character's directional class against the paragraph's base direction.
Bidi control characters, Invisible Unicode characters (LRM, RLM, and the isolate pair FSI/PDI /) used to give the UBA an explicit hint when the automatic ordering of a mixed direction boundary is ambiguous.
element, HTML element that isolates a span of text from the surrounding bidi context, useful for user generated content (like a username) embedded in a sentence of a different direction.
Mirroring, The practice of flipping a UI element's visual orientation (icon direction, layout order, alignment) to match the reading direction of the active locale.
Text expansion/contraction, The tendency of translated strings to be longer or shorter than the source language string for equivalent meaning, requiring layouts sized flexibly rather than to the source string's exact width.
Writing mode, The CSS concept (and property ) governing whether text flows horizontally or vertically and in which direction; RTL is a horizontal writing mode with a right to left inline axis, distinct from vertical writing modes used in some CJK typography.

Going deeper.
W3C/WHATWG documentation on the dir global attribute and the direction CSS property, the canonical source for how base direction propagates and interacts with the bidi algorithm.
MDN's CSS Logical Properties and Values reference, the full property mapping table (inline start/end, block start/end) beyond the subset covered here, including logical border radius and logical sizing properties.
Unicode Standard Annex number 9 (The Bidirectional Algorithm), the formal specification, useful if you ever need to debug a genuinely pathological mixed direction ordering bug rather than just apply the standard fixes.
Platform mirroring guidelines: Apple's Human Interface Guidelines section on Right to Left languages, and Google's Material Design bidirectionality guidance, both publish concrete tables of which icons/components mirror and which don't, more authoritative than any single team's internal convention.
CSS Writing Modes specification, relevant if the product ever needs to support vertical scripts, a distinct problem from RTL horizontal mirroring but adjacent in the same "layout must adapt to script" family.

Check yourself.
Why does setting on alone not fully "RTL ify" a page that was written with / throughout?
A checkout page shows a Hebrew sentence containing a credit card number and an English brand name. Which parts of that line does the Unicode Bidi Algorithm reorder, and which stay put, and why?
Give two examples of icons or UI elements that should mirror in RTL, and two that should not, and explain the distinguishing principle.
A button holding the English word "Save" has fixed. Name two distinct bugs this can produce once localized, and explain why they need different fixes even though they might look similar in a screenshot.
What's the difference between the dir attribute and the UBA in terms of scope, what does each one actually control?

Answers
sets the base direction and flips direction aware defaults (default text alignment, form control mirroring), but it does not retroactively change hardcoded physical CSS. still means "16px on the physical left side" regardless of dir, only logical properties  resolve relative to direction. The two mechanisms are independent; you need both dir set correctly and logical properties used throughout.
The Hebrew words reorder to flow right to left, following the paragraph's RTL base direction. The credit card number stays in its normal left to right digit order (numerals are a weak/neutral bidi class that renders LTR regardless of surrounding context), and the English brand name also stays left to right internally (it's a strong LTR run), though where that whole LTR run sits within the RTL sentence is determined by the UBA's resolution of the surrounding neutral characters (spaces, punctuation).
Should mirror: back/forward navigation chevrons (point toward reading direction "previous"/"next"), nav bar item ordering (follows start to end reading order). Should not mirror: play/pause icons (media convention, not reading direction), a brand logo (fixed identity mark unrelated to text flow). The distinguishing principle: does the element's meaning derive from reading direction (mirror it) or from a universal/physical convention like motion, identity, or media transport (leave it fixed)?
Bug one: a hardcoded pixel width causes RTL layout breakage if the box was also styled with physical (not logical) CSS, a direction bug. Bug two: even with correct logical CSS and correct direction, a fixed width truncates or overflows once the string is a longer translation like "Enregistrer" or "حفظ المستند", a text expansion bug, unrelated to direction, that also affects LTR languages like German. They can look identical in a screenshot (text doesn't fit) but the first is fixed by converting to logical properties/setting dir correctly, the second is fixed by making the container flexible (, flex/grid) regardless of direction.
dir operates at the document/element (box model and default alignment) scope, it decides how blocks and inline containers lay out and mirror. The UBA operates at the character/text run scope within a line, it decides, given dir's base direction, how individual runs of differently directioned characters (Arabic words vs. embedded digits vs. an English name) order themselves visually inside that one line of text. dir sets the stage; the UBA blocks the actors within it.

TL;DR.
RTL support is a layout problem, not a translation problem: geometry (margins, alignment, icon direction, item order) must mirror, not just text direction.
Set at the document or subtree level to establish base direction, it drives both CSS default behavior and the bidi algorithm's base direction.
Write CSS in logical properties (, ) instead of physical ones  so the single dir flip actually mirrors your layout with zero per locale overrides.
The Unicode Bidirectional Algorithm handles mixed direction text within a line automatically (numbers, embedded English, URLs stay LTR inside RTL sentences); use bidi control characters or only when it gets an ambiguous boundary wrong.
Not everything mirrors: navigational icons and reading order layout should flip; media transport controls, brand marks, and numerals generally should not, check platform HIG/Material guidelines rather than guessing.
Inline styles and JS computed positioning bypass dir/logical CSS entirely and need explicit direction aware handling.
Text expansion/contraction is a separate but adjacent bug class: size containers flexibly (, flex/grid) rather than to a fixed pixel width, and test with your longest realistic translated string.
A real RTL locale pass (not just a dev tool direction toggle) is required to catch font, glyph, and genuine content bugs that structural testing alone won't surface.


Part 13. Translation Workflow And Fallback.

The Translation Workflow, Fallback Locales & Content vs UI Strings.
The catalog file is the last stop in a supply chain, design the pipeline that fills it, the fallback chain that covers its gaps, and the fork between UI strings and editorial content that feeds it differently.

Tier: 9/10 Translation Workflow, Fallback Locales & Content vs UI Strings Lesson handle:

Intuition.

Every lesson so far has treated the catalog as a given, a JSON or PO file that already has the right key mapped to the right ICU MessageFormat string in the right locale. Lesson 2 showed you how to extract keys into it. Lessons 3 8 showed you how to write good values for it. This lesson asks the question those lessons quietly skipped: how does the value get there, and what happens when it isn't there yet?

Two different things get confused under the word "translation," and the confusion causes real damage:
UI strings, "Save changes," "3 items in cart," "Delete this project?" Small, bounded, reused across the app, tightly coupled to code (they live next to a button, a form, an error state). There are maybe a few hundred to a few thousand of them, and they change on every release.
Editorial / content, a blog post, a help center article, a legal terms page, a product description written by a marketing team. Large, unbounded, loosely coupled to code (it lives in a CMS, not a repo), and it changes on its own publishing schedule, independent of deploys.

Treat these as one pipeline and you get a mess: engineers waiting on a translation vendor to approve a button label, or a CMS trying to force a 4,000 word article through a developer's pull request review. They need different supply chains feeding the same underlying idea, a locale keyed lookup, with a defined fallback when the specific locale you need isn't covered yet.

That fallback is the second half of this lesson. No product launches with simultaneous translation into every locale on day one. The workflow you design has to answer, precisely and in code: when a user asks for and you only have and en, what do they see, and does the app ever silently show them nothing?

What's actually happening.

The supply chain, end to end.

A translated string doesn't teleport into your app. It travels through a pipeline with distinct stages, and the workflow you build is really a decision about where automation ends and a human (or a review gate) begins.

Takeaway: a string's path from your editor to the user's screen has five handoffs, and each one is a place work queues up and goes stale.

The Translation Management System (TMS), tools like Phrase, Lokalise, Crowdin, Smartling, is the thing that turns "someone has to translate this" from a manual email and spreadsheet process into a tracked pipeline: it diffs source strings, assigns them to translators or machine translation (MT) engines, tracks review status per locale, and pushes results back in a format your build can consume. You don't have to use one, a small project can manage PO files by hand, but at any real scale, "translation happens in a spreadsheet someone forgets to check" is the default failure mode a TMS exists to prevent.

The critical design decision is where extraction meets the TMS and where the TMS meets your repo. Two common shapes:
Push model: your CI pipeline runs the extractor (Lesson 2) on every merge to main, and pushes new/changed source keys to the TMS via its API. Translations flow back as a separate PR (often bot authored) that a localization lead approves and merges.
Pull model: the TMS polls your repo (or you trigger a sync manually) on a release cadence, daily, weekly, or per release branch, rather than on every commit.

Push on every merge keeps translators working continuously and shrinks the backlog, but it means translation lag becomes a per string problem instead of a batch problem, some strings ship in English for days while others are already localized. Pull on release branch batches everything into one predictable go/no go gate before a release, at the cost of translators getting a big pile of work right before each release instead of a trickle.
Common misconception: "We'll just machine translate everything and ship it." MT (including LLM based translation) is a legitimate and increasingly good tier of this pipeline, but it is a stage, not the whole workflow, it still needs the same catalog structure, the same ICU plural/select syntax preserved untouched, and ideally a human review pass for anything user facing and permanent (legal text, onboarding, anything a brand voice guide covers). MT with no review pass in the loop is how you end up with a plural rule that's grammatically wrong in Russian shipped to production, because nothing in the pipeline checked it.

Locale negotiation: turning "what the user wants" into "what you have".

A user's browser or OS reports a locale preference, often not one locale, but a ranked list via the header (e.g., ) or the equivalent OS setting. Your app almost never has an exact catalog for every locale a user might report. Locale negotiation is the algorithm that maps "what the user asked for" to "what catalog we actually load."

This is a real algorithm with edge cases, not a vibe. The two standard strategies:
Lookup: walk the user's requested locale down its own specificity chain ( becomes fr becomes default) until you find a catalog you have. This is what most apps want, it respects the user's actual preference before falling back to a related but less specific locale.
Best fit: use available metadata (region, script, common substitutes) to pick the closest available locale even if it's not a strict prefix match, e.g., serving (Latin American Spanish) content to a user who asked for, because you have the former but not the latter and they're a much closer match than plain.

The JavaScript Intl APIs expose both ( vs ) precisely because this is a real, named tradeoff, not an implementation detail.

The fallback chain.

Locale negotiation picks which catalog to try first. The fallback chain is what happens within that catalog when a specific key is missing, because translation coverage is never uniform. You shipped a new feature last week; the catalog has it, but the catalog (translated by a different, smaller vendor budget) doesn't yet.

Takeaway: fallback walks a chain of increasingly general locales, and the chain must always terminate in a locale you are certain is 100% complete.

That last box matters more than it looks. Your default locale, almost always the source locale strings are authored in (commonly en or ), is the one catalog that must never be allowed to have a missing key, because it's the floor everything else falls onto. If a key exists in code but isn't in the default catalog, that's not a "translation gap," that's a bug, and CI should catch it the same way a missing import would be caught (this is the same extraction tooling from Lesson 2, run in "verify nothing is orphaned" mode).

Three failure modes to design against explicitly:
Silent blank string, the worst outcome. A missing key renders as empty space where a button label should be. The user has no idea what the control does. Never let this happen; always fall back to something visible.
Key leakage, the app shows the raw key (cart.checkout.button) instead of any human text. Better than blank, bad for trust, looks broken to the user even though it's technically informative to you in a bug report.
Silent wrong language mixing, half the screen in French, half in English, with no visual or semantic signal that a fallback occurred. This is the actual normal state of a partially translated app and is fine, as long as it's the fallback chain working as designed rather than a bug, the goal isn't zero fallback, it's correct, deliberate fallback.

Whichever locale a string falls back to, log it (sampled, not every render) so you have real data on which locales have coverage gaps, that data is what tells your localization lead where to spend the next translation budget, rather than guessing.

Content vs UI strings need two different pipelines.

This is the fork the lesson brief calls out, and it's worth being blunt about why collapsing it fails.

The reason editorial content usually gets a different fallback policy than UI strings deserves its own sentence: a button falling back to English is a minor friction, the user still completes the task. A blog post silently rendering in English when the URL and surrounding chrome say "français" is a credibility problem, it looks like the site lied about supporting the locale. Many products deliberately choose "show an explicit not yet translated notice, with a link to the English original" for content, while UI chrome falls back silently and transparently. That's not an inconsistency; it's the correct response to two different failure costs.

Don't let this fork become an excuse to build a translation pipeline once and duct tape the other kind onto it. A CMS with per locale document fields and its own review workflow is a completely legitimate design, it doesn't need to route through the same extraction tooling that watches your source code.

The workflow (copy this).

A minimal, defensible source to catalog pipeline for UI strings:
Author in source locale. Every new user facing string is added to the source catalog (Lesson 2's extraction target) in the default locale, with a stable key and a translator comment/context.
CI extraction gate. On every PR, run the extractor in check mode: fail the build if a string literal reaches a user visible sink without going through the catalog lookup (this is Lesson 10's job, but it's what feeds this pipeline honest input).
Push to TMS on merge to main. New/changed keys sync automatically; nothing is translated by hand editing catalog files directly (that's how catalogs drift out of sync with the TMS's own record of what's translated).
Translation + review in the TMS. Vendor or MT does a first pass; a reviewer (in house speaker or a second vendor pass) approves before a key is marked "ready."
TMS pushes translated catalogs back as a PR. A human (localization lead, or an engineer who can spot a broken ICU token) approves and merges it, never auto merge translated content into production without at least one gate, because a bad automated push can corrupt syntax (mismatched in an ICU string) that then throws at render time.
Runtime locale negotiation + fallback chain. The app picks a catalog via lookup/best fit negotiation, and falls back key by key through the chain (specific becomes general becomes default), never blank.
Log fallback hits, sampled. Feed that data back to the localization lead as the backlog signal for what to translate next.

For editorial content, the workflow is intentionally lighter and CMS native:
Author publishes source locale content in the CMS.
CMS (or the TMS integration bolted onto it) flags the document as needing translation for each target locale the product supports.
Translator works in the CMS's own translated field UI (or exports/imports through the TMS), same content model, different language fields.
Content team reviews and publishes the translated version independently, it does not wait for or block a code release.
Front end queries "give me this document in locale X"; if absent, the front end shows an explicit not yet translated state (not a silent English fallback) unless product has decided otherwise for that content type.

Produce the artifact.

Sketch your own pipeline in two parts before you touch any TMS vendor docs. Answer these for your actual product:

Part A, UI string pipeline
What's your default/source locale, and who owns catalog completeness for it?
Push or pull sync with the TMS, and why, given your release cadence?
What's your fallback chain, in order, for your two lowest priority but shipped locales?
Where does a missing key get logged, and who looks at that log?

Part B, Content pipeline
What CMS or content system holds editorial copy, and does it already have per locale fields?
For a document with no translation yet in the requested locale: silent fallback to source, or an explicit "not available" state? Justify the choice for your content (a legal terms page and a marketing blog post may reasonably get different answers).
Does content translation ever block a code deploy? (It shouldn't, write down why, so a future PM doesn't accidentally couple them.)

Writing these six to eight answers down, even in bullet form, is the artifact, it's the design doc a localization lead or a TMS vendor conversation would actually need from you on day one.

Pitfalls.
Editing translated catalog files by hand. The moment someone hand edits a TMS managed catalog directly in the repo, the TMS's record of "what's translated" desyncs from reality, and the next sync silently overwrites the hand edit or flags a false conflict.
No default locale completeness check. If the source/default locale catalog is allowed to have gaps, your entire fallback chain is built on sand, the "floor" isn't actually solid.
Auto merging TMS pushes with no review. A vendor or MT pipeline can corrupt ICU syntax (drop a placeholder, mismatch plural braces). If that lands straight to production, you get a runtime crash or a garbled string in front of real users, in a language your on call engineer may not read.
One fallback policy for both UI and content. Silently serving English editorial content under a translated URL erodes trust in a way a silently English button label doesn't. Decide the two policies separately.
Locale negotiation with no explicit terminal fallback. If your lookup chain doesn't guarantee it ends somewhere, a locale your negotiation code didn't anticipate (a browser reporting a script tagged tag, a private use subtag) can fall through to nothing.
Treating "100% translated" as a launch gate for every locale simultaneously. Fallback chains exist so you can ship a locale at 60% coverage and backfill, refusing to ship anything short of full coverage just delays every locale to match your slowest one.
No sampled logging of fallback hits. Without this, "which locale needs translation budget next" becomes a guess instead of a number.

Terms used.
TMS (Translation Management System), software (Phrase, Lokalise, Crowdin, Smartling, etc.) that tracks strings, assigns them to translators/MT, and manages per locale translation status; the hub between your repo and your translators.
MT (Machine Translation), automated translation, including LLM based; a pipeline stage, not a substitute for the pipeline.
Locale negotiation, the algorithm mapping a user's requested locale (often a ranked list) to an available catalog; commonly lookup (strict prefix walk) or (closest available match).
Fallback chain, the ordered sequence of locales tried for a single missing key, terminating in a guaranteed complete default locale.
Push model / pull model, whether the TMS sync is triggered per commit (push) or on a batch cadence like a release branch (pull).
Source locale / default locale, the locale strings are authored in first; the terminal, must be complete link in every fallback chain.
CMS (Content Management System), the editorial content store (often separate from the codebase) with its own per locale publishing workflow.

Going deeper.
CLDR and the Intl locale matching algorithms (referenced in Lesson 6) define lookup vs precisely, worth reading the spec section once if you're implementing negotiation yourself rather than using a library default.
Major TMS vendors (Phrase, Lokalise, Crowdin) each publish their own docs on push/pull integration patterns, translation memory, and glossary management, glossary/translation memory features are what keep repeated terms ("Save," "Cancel") consistent across a huge catalog without a human re deciding every time.
BCP 47 (Lesson 1) is what both locale negotiation and fallback chains walk across, revisit it if the specificity chain idea ( becomes fr becomes default) feels unfamiliar.

Check yourself.

Q1: Why do UI strings and editorial content need different pipelines instead of one shared TMS flow?
What's the difference in volume, ownership, and change cadence that drives the two different pipelines?
Why might their fallback policies differ even though the underlying "locale lookup" idea is the same?

Answers
UI strings are small in volume, owned by engineering, tightly coupled to code releases, and structured (stable keys, ICU MessageFormat). Editorial content is unbounded, owned by a content/marketing team, published independently of code, and free form. Forcing content through a code release gated pipeline blocks publishing; forcing UI strings through a CMS loses the stable key/ICU structure code depends on.
A missing UI string falling back to English is minor friction, the button still works. A blog post silently rendering in English under a French URL looks like the product lied about supporting the locale, a credibility problem, not just friction. That's why content often shows an explicit "not yet translated" state instead of silent fallback.

Q2: What must be true about the default/source locale catalog, and why?

Answer

It must be 100% complete, every key that exists in code must have a value in the default locale catalog. It's the terminal link every fallback chain walks to; if it has gaps, there's no guaranteed floor, and a missing key can fall all the way through to a blank string with nothing left to fall back to. CI should treat a missing default locale key as a build breaking bug, not a translation gap.

Q3: What's the difference between "lookup" and "best fit" locale negotiation, and when might you prefer one over the other?

Answer

Lookup walks the user's exact requested locale down its own specificity chain ( becomes fr becomes default) and stops at the first match you actually have, it respects the user's literal preference. Best fit uses locale metadata to find the closest available match even if it's not a strict prefix of what was requested (e.g., serving for a requested ). Lookup is more predictable and is the sane default; best fit is useful when you have several related regional variants and want the closest one rather than falling all the way to a generic default.

Q4: Why is auto merging TMS pushed translations into production without a review gate risky?

Answer

A vendor or MT pipeline can corrupt ICU MessageFormat syntax, drop a placeholder, mismatch plural braces, and if that lands straight to production it either crashes at render time or displays garbled text to users in a language the on call engineer may not even read, making the bug hard to catch and hard to diagnose quickly.

Q5: Name the three silent failure modes for a missing catalog key, and which is worst.

Answer

(1) Silent blank string, worst, the user gets no information at all. (2) Key leakage, the raw key like cart.checkout.button is shown, ugly but at least informative for debugging. (3) Silent wrong language mixing, part of the screen falls back to a different locale with no signal; this is actually an acceptable, expected state of a partially translated app as long as it's a deliberate, working fallback chain rather than a bug.

TL;DR.
The catalog is the end of a supply chain: source string becomes extraction becomes TMS becomes translator/MT becomes review becomes catalog push becomes runtime negotiation. Design where automation ends and a human review gate sits.
Push on merge keeps translators continuously fed but staggers per string lag; pull on release branch batches everything to one predictable gate. Pick based on release cadence.
Locale negotiation picks which catalog to try (lookup = strict specificity walk; = closest available match).
The fallback chain then walks that catalog's gaps (specific locale becomes less specific becomes default) for any single missing key.
The default/source locale catalog must be 100% complete, CI enforced, because it's the floor every fallback chain lands on.
Never let a missing key render as blank. Fall back visibly, and log fallback hits (sampled) to drive translation budget decisions.
UI strings (bounded, code coupled, structured, ICU formatted) and editorial content (unbounded, CMS owned, free form, independently published) need separate pipelines, not one shared flow.
Content's fallback policy is often stricter than UI's: an explicit "not yet translated" notice beats silently serving English copy under a localized URL, a credibility problem, not just friction.
Never auto merge TMS pushed translations without a review gate; corrupted ICU syntax reaching production crashes renders or ships garbled text.
Shipping a locale at partial coverage and backfilling via the fallback chain is normal and correct, don't gate launch on 100% coverage everywhere at once.


Part 14. Testing And I18n Governance.

Testing, Pseudo localization & i18n as a Governed System.
You can't wait for a translator to find your i18n bugs, pseudo localize to surface them yourself, then wire extraction, string linting, and RTL checks into CI so English only code can't merge.

Tier: 10/10 Testing, Pseudo localization & i18n as a Governed System Lesson handle:

Intuition.

Every rung before this one taught you a rule: externalize strings, never concatenate, let CLDR own plurals, store UTC and render local, flex your layout for RTL. Rules that live only in a style guide get violated the first time someone is in a hurry. A junior dev pastes into a component at 4:58pm on a Friday, it passes code review because the reviewer is also in a hurry, and it ships. Nobody notices until a German user sees broken grammar six weeks later, and by then the bug has shipped in a dozen other places too.

The fix isn't "try harder to remember the rules." It's the same fix software engineering always reaches for when human vigilance doesn't scale: turn the rule into a test, and turn the test into a gate. This lesson is about building that gate, a fake locale that stress tests your UI before a single real translator is involved, plus a CI pipeline that makes it structurally difficult to merge an i18n regression at all.

Think of it like a spell checker versus a style guide. A style guide that says "don't misspell words" catches nothing on its own. A red squiggly line that appears the moment you make the mistake, in the exact place you made it, changes behavior. Pseudo localization is the red squiggly line for internationalization.

What's actually happening.

Two problems compound to make i18n regressions dangerous: they're invisible to English speakers, and they're expensive to find late.

Invisible to English speakers. A hardcoded string, a concatenated sentence, a ternary, every one of these looks completely correct if you only ever read the English output. The bug has no symptom until a non English locale exercises it. Your whole engineering team can eyeball the running app every day and see nothing wrong.

Expensive to find late. If the first time a bug like this gets exercised is during real translation, or worse, in production after a translator has already delivered strings for a broken template, the fix now requires a round trip through the translation vendor. A missing placeholder, a hardcoded onto a container that needs to flip, a date format assembled with string concatenation instead of Intl.DateTimeFormat, these are all cheap to fix in code review and expensive to fix after they've been translated into 20 languages and someone in support has filed three tickets.

Pseudo localization solves the first problem: it makes i18n bugs visible in English, on your own machine, without a translator. CI enforcement of extraction/lint/RTL checks solves the second: it stops the bug from reaching a human reviewer's blind spot at all.

Pseudo localization: what it actually is.

Pseudo localization is a fake locale, often called something like (a de facto convention, not an official BCP 47 locale) or, that your build can produce from your real English strings by mechanically transforming them. It is not a translation. Nobody is trying to produce a meaningful sentence. It's a diagnostic distortion, applied consistently, so that specific classes of bugs become visually obvious. Typical transformations, usually applied together:
Accent/diacritic substitution, Hello becomes something like. This alone catches character encoding bugs: if your rendering pipeline mangles anything outside ASCII, you'll see mojibake immediately instead of finding out when a real Vietnamese or Polish string hits production.
Expansion padding, the string is lengthened by roughly 30 50%, e.g. Hello becomes. German, Finnish, and Polish routinely run 30%+ longer than English for the same meaning; French and Spanish run shorter for some strings and longer for others. If a button's text gets truncated or a label overflows its container under pseudo loc padding, it will overflow in real German too, you just found out on your laptop instead of from a bug report.
Bracketing markers, wrapping each string in so you can instantly spot concatenation bugs. If a sentence is assembled from multiple separately translated pieces, pseudo loc renders it as several separate bracketed fragments sitting next to each other instead of one bracketed whole, instead of. That visual seam is the tell. A correctly externalized, single template message renders as one unbroken bracketed unit.
Hardcoded string exposure, because pseudo loc only transforms strings that pass through the catalog/lookup layer, anything that was not externalized stays in plain, undistorted, un bracketed English. A pseudo localized screen where one label is suspiciously crisp, normal looking English is a hardcoded string announcing itself.

The mechanism, concretely: your i18n library (i18next, FormatJS/react intl, ICU4J, gettext tooling, etc.) is pointed at a pseudo locale catalog instead of a real one. That catalog is usually generated, not hand written, a small script walks your real en.json (or file) and emits by applying the transformations above to every value, while leaving ICU placeholders  untouched so interpolation still works. You then run your app or your visual test suite against that locale.

One fake locale turns four invisible bug classes into four distinct visual symptoms you can catch before a translator ever sees the strings.
Common misconception: "Pseudo localization tests translation quality." It does the opposite, it deliberately produces garbage text so that translation quality is irrelevant. The entire point is to test your code's behavior (layout flex, extraction completeness, template integrity, encoding) using a locale that requires zero translator involvement and zero waiting on a TMS vendor. It's a code test wearing a locale costume.

From individual test to governed system.

Pseudo localization catches bugs when a human looks at a screen. That's still manual. The last mile is making the four things below run automatically, on every PR, so a human doesn't have to remember to look:
Extraction/coverage check. Your extraction tool (from Lesson 2) doesn't just pull strings into a catalog, run in "check" mode, it can fail the build if it finds user visible text in JSX/templates that isn't wrapped in a translation call. This is the automated version of "does undistorted English show up in the pseudo loc screenshot," except it runs on every commit, not just when someone remembers to pseudo localize by hand.
Hardcoded string linting. A lint rule (ESLint plugins like or, or an equivalent for your stack) that flags string literals passed to text rendering positions, JSX children, alert, form labels, outside of the sanctioned translation function. This is cheaper than extraction check because it runs at lint speed, in the editor, before the string is even committed.
Concatenation/format string linting. A rule that specifically flags operators involving translated strings, or template literals interpolated directly into a translation call's argument instead of using named ICU placeholders. This targets Lesson 3's anti pattern directly and catches it at the AST level rather than waiting for a human to eyeball a pseudo loc bracket seam.
RTL smoke check. Automated screenshot or layout tests (Percy, Chromatic, Playwright with visual diffing, or even a plain snapshot test) run against key screens to catch physical property leaks, a hardcoded instead of, an icon that doesn't mirror, an overflow that only appears when the layout flips.

None of these four replace human review or real translation QA. They exist to catch the cheap, mechanical, structural class of i18n bugs, the ones that have nothing to do with linguistic nuance and everything to do with "did the code even follow the pattern." That's exactly the class of bug that's boring for a human to check and perfect for a machine to check.

Four cheap automated gates, each targeting one specific i18n failure mode, stand between a PR and merge, a human only sees the PR once it's already structurally clean.

This is what "i18n as a governed system" means: not a wiki page of best practices that everyone is supposed to remember, but a pipeline where the default outcome for an unlocalized string is a red X on the PR, not a silent merge.

The workflow (copy this).

This is the sequence to actually stand up pseudo loc + CI enforcement in a real project, roughly in the order you'd do it:
Confirm your catalog format is machine generatable. Pseudo loc generation needs to walk your real catalog (JSON, whatever your Lesson 2 extraction tooling produces) and emit a transformed copy. If your catalog format is something exotic or hand assembled, fix that first, pseudo loc is downstream of clean extraction.
Write or adopt a pseudo loc generator. Many i18n frameworks ship one (i18next has community pseudo loc plugins; FormatJS/react intl ecosystems have similar tools; gettext has msgfmt adjacent scripts). If none fits, this is a 50 line script: read every string value, skip/preserve ICU placeholder syntax, apply accent substitution + 30% padding + bracket wrapping to the literal text portions only, write out (or your framework's naming convention).
Wire the pseudo locale into your app's locale switcher/build, exactly like any other supported locale, it should be selectable in dev/staging the same way a QA engineer would switch to or.
Do one manual pass by eye first. Before automating anything, load your 5 10 most important screens in and look for: overflow/truncation, bracket seams mid sentence, plain undistorted English, garbled characters. Fix what you find, this validates the generator works and gives you a baseline of what "clean" looks like.
Automate the visual check by pointing your existing screenshot/visual regression tool (if you have one) at the pseudo locale for the same key screens, so future regressions get caught without a human remembering to switch locales.
Add extraction coverage to CI, run your extraction tool in check/fail mode as a required PR check, not just as a local dev command.
Add lint rules for hardcoded strings and concatenation to your existing ESLint/lint config, and turn them on as errors (not warnings) for user facing code paths, warnings get ignored, errors block merge.
Add an RTL smoke test for your most trafficked screens: render with, snapshot or screenshot diff, and fail on layout breakage.
Document the four gates in your project's CONTRIBUTING or i18n README so a new contributor understands why their PR got blocked and how to fix it, a gate with no explanation just looks like a flaky CI job people learn to route around.
Revisit periodically. New UI patterns (a new component library, a new form pattern) can slip past existing lint rules. Treat the gate config itself as something that needs occasional maintenance, same as any other test suite.

Produce the artifact.

Build a minimal, working pseudo localization pass so you have something concrete, not theoretical. This works regardless of your framework, it's a standalone Node script you can adapt to wire into any catalog format.

Given an input en.json:

This produces something like:

Notice both strings render as one unbroken bracketed unit, that's what "correctly externalized as a single template" looks like under pseudo loc. Now deliberately break item count by simulating what a concatenation bug would produce, two separately looked up fragments glued together instead of one template, and you'd instead see something like, with a visible seam where undistorted sits between two separate bracketed pieces. That seam is exactly the signal you're building this tooling to surface.

Run this, load the pseudo locale in your dev build, and screenshot your three or four busiest screens. That screenshot pass, plus the script above wired into a npm script, is the artifact for this lesson: a repeatable, zero translator way to catch i18n bugs before they exist for anyone else to find.

Pitfalls.
Treating pseudo loc as a one time exercise instead of a recurring check. Running it once before a big launch catches the backlog of existing bugs. It does nothing for the bug introduced next Tuesday unless it's wired into CI or a recurring QA ritual.
Warnings instead of errors. Lint rules and extraction checks that only warn get acknowledged and ignored under deadline pressure. If a rule matters enough to write, it matters enough to block merge, otherwise it's decoration.
Pseudo loc generator that mangles ICU placeholders. A naive find and replace across the whole string will accent ify the letters inside and break the ICU syntax outright, or silently produce a catalog that no longer parses. Always split around placeholder boundaries first (as in the artifact script above) and transform only the literal text.
Only testing one screen and calling it done. Overflow bugs are layout specific, a form that handles 40% expansion fine can sit next to a settings panel with a fixed width label three components later. Cover your highest traffic screens, not just the login page.
RTL checks that only test on the root and never look at component internals. A flipped root with individual components still using / instead of logical properties (Lesson 8) will pass a shallow root level check while individual widgets stay visually broken.
Extraction check false negatives from dynamic string construction. error $ errorCode defeats a naive extraction scanner that expects a literal key, it can't see which literal keys are actually reachable. Prefer literal keys per call site  specifically so extraction and lint tooling can statically verify them.
Treating CI gates as a substitute for real translation QA. These checks catch mechanical/structural bugs. They say nothing about whether a translation is correct, natural, or appropriately formal for the target culture, that still requires a human reviewer fluent in the target locale, ideally one who sees the string in context (Lesson 5's point about giving translators screenshots applies here too).
Forgetting that the pseudo locale itself needs to be excluded from production locale lists, analytics dashboards, and user facing locale pickers. It's a dev/CI/QA only tool.

Terms used.
Pseudo localization (pseudo loc), a synthetic locale generated by mechanically transforming real source strings (accenting, padding, bracketing) to surface i18n bugs without needing real translation.
/, common informal locale code conventions used for pseudo localization; not official BCP 47 locales, just widely used team/tooling conventions.
Text expansion, the tendency of translated text to run longer (commonly 30%+) or shorter than the source English for equivalent meaning, varying by target language.
Mojibake, garbled text produced when text is decoded with the wrong character encoding; a symptom pseudo loc's accented characters are specifically chosen to expose.
Extraction coverage check, running your string extraction tool in a mode that fails the build if it finds user visible text that wasn't routed through the translation/catalog lookup.
Hardcoded string lint rule, a static analysis rule (ESLint or equivalent) that flags string literals appearing in text rendering positions outside the sanctioned translation call.
Visual regression testing, automated screenshot capture and diffing (tools like Percy, Chromatic, Playwright) used here to catch layout overflow and RTL breakage without manual screen by screen inspection.
Logical CSS properties, direction agnostic properties ( vs ) from Lesson 8, whose absence an RTL smoke test is designed to catch.
ICU placeholder, the, syntax from Lessons 3 5 that a pseudo loc generator must preserve untouched while transforming surrounding literal text.

Going deeper.
Look at what pseudo locale tooling your specific stack already ships: i18next has community pseudo localization plugins; FormatJS (react intl) documents pseudo locale workflows; Android and iOS both have first party pseudo locale support built into their platform locale pickers (Android's / and iOS's "Double Length Pseudolanguage"/"Right to Left Pseudolanguage" in scheme settings), if you're on either mobile platform, you may not need to write a generator at all.
CLDR (Unicode's Common Locale Data Repository, referenced throughout this ladder since Lesson 1) is also the eventual source of truth your translation vendor and your Intl calls both draw from, worth skimming its structure once you're comfortable with the rest of this guide, since it's the data layer underneath almost every rung.
If your team adopts a Translation Management System (Lesson 9), ask whether it offers a built in pseudo locale export, some do, which saves you from maintaining the generator script yourself.
Explore your ESLint ecosystem's existing i18n plugins (, or gettext linting equivalents in non JS stacks) before writing custom lint rules from scratch, the hardcoded string and format string checks described here are common enough that mature plugins usually already exist for mainstream frameworks.

Check yourself.
Why does pseudo localization use a fake locale instead of just asking a translator to test translate a few strings?

Answers:
Because it's testing the code's behavior (layout flex, extraction completeness, encoding, template integrity), not linguistic quality, a fake, mechanically generated locale is faster, free, requires no vendor round trip, and can run on every build/PR rather than only when a translator happens to be available.
A pseudo localized screen shows one label in plain, crisp, undistorted English while everything around it is accented and bracketed. What bug does that indicate?

Answers:
A hardcoded string that never went through the catalog/translation lookup, extraction missed it (or it was never wrapped in the translation call at all), so pseudo loc's transformation never touched it.
What does a "bracket seam" mid sentence in pseudo loc output reveal, and which earlier lesson's anti pattern does it correspond to?

Answers:
It reveals that the sentence was assembled from multiple separately looked up string fragments rather than one whole ICU template, this is the concatenation anti pattern from Lesson 3, made visible because each independently translated fragment gets its own bracket pair instead of one unbroken bracketed unit.
Why should hardcoded string and concatenation lint rules be configured as errors rather than warnings?

Answers:
Because warnings are routinely ignored under deadline pressure and don't block merge; if a rule is worth writing, it needs to actually gate the PR, or it becomes decoration that gets silently routed around.
Give one reason a naive pseudo loc generator can break an ICU MessageFormat string, and how the artifact script in this lesson avoids it.

Answers:
A naive whole string accent/replace pass will mangle the syntax characters inside, potentially breaking ICU parsing entirely. The artifact script avoids this by splitting the string around placeholder boundaries first (via regex) and only transforming the literal text segments, leaving placeholder syntax untouched before reassembling.

TL;DR.
Pseudo localization is a fake, mechanically generated locale (e.g., ) that transforms real strings via accenting, 30 50% padding, and bracket wrapping, it tests code, not translation quality.
Accent substitution catches encoding/mojibake bugs; padding catches layout overflow; bracket wrapping catches concatenation bugs (seams) and hardcoded strings (plain English left undistorted).
Pseudo loc requires zero translator involvement, so it can run on your own machine or in CI before any real translation exists.
ICU placeholders  must be preserved untouched by the generator, split around them, transform only literal text.
Governance means four automated CI gates: extraction coverage check, hardcoded string lint, concatenation/format string lint, and RTL screenshot smoke tests.
Configure these gates as blocking errors, not warnings, warnings get ignored under deadline pressure.
CI gates catch mechanical/structural bugs only; they are not a substitute for real human translation QA in target locales.
Dynamic string construction (error $ code ) defeats static extraction/lint checks, prefer literal keys per call site.
Cover your highest traffic screens with pseudo loc and RTL checks, not just one representative page, overflow and physical property leaks are layout specific.
Many platforms (Android, iOS) and i18n frameworks already ship pseudo locale tooling, check before building a generator from scratch.


Part 15. Debug.

Internationalization & Localization: Debugging at Staff Level.
How i18n actually fails in production, the order you look at things, and when a staff engineer stops root causing a garbled screen and just pins the locale to stabilize it.

i18n bugs have a signature that makes them uniquely nasty: they are almost never reproducible in the environment where you write the code. Your machine is, ASCII, Gregorian, left to right, and in your own time zone, which is precisely the one configuration under which every i18n bug hides. The failure lives in a locale you don't run, a script you can't read, a plural form English doesn't have, or a time zone twelve hours away. So staff level debugging here is less about a debugger and more about reconstructing the exact locale conditions under which the bug is true, fast, and then bisecting along the axis (encoding, catalog, format, or zone) the symptom points to. This page assumes the vocabulary of the concepts ladder and the instruments on the tools page.

How this layer fails.

The characteristic failure modes of i18n, specific to this domain:
Mojibake and encoding corruption. A name like "José," "北京," or "مرحبا" arrives as, question marks, boxes, or truncates mid character. This is an encoding failure (Rung 1): some layer in the pipe, DB column, connection charset, HTTP header, file read, font, disagreed that the bytes were UTF 8. The tell is that it's byte consistent: the same input always corrupts the same way, and pure ASCII input is fine.
The un externalized string. A user visible string is hardcoded in the source, so it never enters the catalog, never reaches a translator, and shows up in English (or your dev language) in every other locale (Rung 2). Silent, common, and invisible in English.
The concatenation scramble. A sentence assembled with reads backwards, ungrammatical, or nonsensical in a language with different word order, because English order was welded into the code (Rung 3). The fragments are all "translated," yet the sentence is wrong.
The wrong plural form. "1 items," or a Polish/Arabic/Russian sentence using the wrong form for a given count, because the plural was a code ternary or the ICU message lacks the categories that language needs (Rung 4).
The formatted value error. where a German expects; March 4th read as April 3rd; a currency symbol on the wrong side or the wrong symbol entirely, hand formatting, or the wrong locale threaded into Intl (Rung 6).
The time zone / day boundary bug. An event shows the wrong wall clock time, or lands on the wrong calendar day, for a user in another zone, because something stored a naive local time, hardcoded an offset, or bucketed "by day" in the server's zone instead of the viewer's (Rung 7).
The RTL layout break. In Arabic/Hebrew the interface doesn't mirror: arrows point the wrong way, padding is on the wrong side, bidi text scrambles when an English brand name sits inside an Arabic sentence, because direction was hardcoded into CSS (Rung 8).
The missing translation / bad fallback. A key resolves to a blank, a raw key string (checkout.cart.empty), or an unexpected language, because the fallback chain or locale negotiation is wrong (Rung 9).
Text expansion breakage. A layout that's fine in English clips, overflows, or wraps ugly in German ( 35% longer) or a longer language, a latent layout bug a different language merely exposed.

The triage sequence, the first fifteen minutes.

Order matters because the axes are stacked: an encoding failure will masquerade as a translation failure, and a wrong locale will masquerade as a wrong formatter. Work from the most foundational axis up.
First, pin down the exact locale, and confirm the reporter's locale ≠ yours. The single most wasted hour in i18n debugging is trying to reproduce in. Get the precise BCP 47 tag, the time zone, and ideally a screenshot. If you can't see it, you can't fix it, reproduce in that locale before touching code. This step is first because it gates everything: half of "bugs" evaporate or transform the instant you actually run the reported locale.
Second, ask "is this corruption, or is it wrong content?" Look at the characters themselves. Garbled bytes / question marks / boxes becomes encoding axis (Rung 1), go straight to the pipeline, not the catalog. Legible but wrong text becomes content/format axis. This fork is second because encoding sits underneath translation: a mojibake string is not a translation bug no matter how much it looks like one, and chasing it in the catalog is pure waste.
Third, if it's wrong content, ask "is it hardcoded or mistranslated?" Turn on pseudo localization. If the offending string stays plain (un accented) while everything around it transforms, it was never externalized, it's a source bug (Rung 2). If it pseudo localizes but the real translation is wrong/missing, it's a catalog/workflow bug (Rung 9). This one observation, third because it's nearly free once you're in the right locale, splits the entire remaining search space cleanly in two.
Fourth, match the symptom to its axis and stop widening. Wrong number/date/currency becomes formatting (Rung 6); wrong plural/gender becomes the ICU message (Rungs 4, 5); wrong time or day becomes zone (Rung 7); mirrored/scrambled layout becomes RTL/bidi (Rung 8). By now the first three steps have told you which axis; resist the urge to keep looking everywhere.

Localizing the fault, cutting the search space in half.

i18n has unusually clean bisection axes because the layers are orthogonal. Use them:
Bisect the encoding pipeline by re inspecting the bytes at each hop. Mojibake is a relay race where one runner dropped the baton. Check the value as it sits in the database, as it comes over the wire, and as it renders, the corruption appears at exactly one boundary, and everything upstream of that boundary is clean. That single transition (e.g., clean in the DB, garbled after the API) halves the problem to one layer's charset config. ASCII vs non ASCII is itself a bisector: if ASCII is fine and only accented/CJK/RTL input breaks, it's categorically encoding, not logic.
Bisect content vs plumbing with pseudo loc. As above, pseudo loc is a binary probe that separates "the code failed to externalize/format this" from "the translation content is wrong." Almost nothing else lets you cut cleanly along that seam without a real translation existing.
Bisect a bad value from its formatting by inspecting the raw value first. For a wrong date/number/time, always ask: is the underlying machine value correct, and only the presentation wrong, or is the value itself wrong? Format at the edge means the raw value (an ISO instant, a number) should be inspectable before formatting. If the raw UTC instant is right and only the displayed time is off becomes formatting/zone selection. If the stored value is already wrong becomes the bug is upstream at write time, and no formatting fix will save it. This split saves you from "fixing" a formatter that was innocent.
Bisect locale threading by forcing a locale explicitly. When formatting is wrong, hard pin the locale at the formatting call and see if it corrects. If forcing fixes it, the formatter is fine and the bug is that the wrong locale was being threaded in (negotiation/fallback). If forcing the locale doesn't fix it, the formatter itself is being bypassed by hand formatting.
Bisect a day boundary bug by comparing two zones deliberately. For "wrong day" bugs, render the same instant in the reporter's zone and in UTC. If they disagree across a midnight, you've confirmed a zone relative bucketing bug and localized it to where the day boundary is computed, server zone vs viewer zone, rather than to the timestamp itself.

The hard bugs.

The classic nightmares of this domain, and how a staff engineer corners each:
The double encoding / round trip mojibake. Text that's been decoded as the wrong charset and re encoded as UTF 8, so it's now "validly" stored garbage, not a transient display glitch. It's a heisenbug because a naive "view" may re corrupt or accidentally correct it, and because it often only bites a subset of rows written during one misconfigured window. Corner it by inspecting the actual bytes (not a rendered view) of a known bad value and identifying the exact wrong charset that produces that byte pattern, the corruption is deterministic and reversible if you can name both the wrong and right encodings. Then the real question is data remediation, not display: how many rows, written when, and can they be losslessly repaired.
The plural bug that only exists in one language. Your English one/other message looks complete and passes every test you wrote, because you wrote them in English. It's a prod only bug in Polish or Arabic because those languages need few/many branches your message never had, and the category depends on the actual formatted number and locale, not the integer. Corner it with Intl.PluralRules: enumerate the categories the target language actually requires and assert the catalog message covers every one. Never debug it by reading the English source, the source is, by construction, the place the bug is invisible.
The DST / "wrong day" heisenbug. An event fires or displays an hour off, or on the wrong day, but only for part of the year, or only for users in certain zones, or only around the DST transition, because someone hardcoded an offset  instead of using the IANA zone, or computed "start of day" in the wrong zone. It's a clock related heisenbug: it fixes itself when DST flips and comes back six months later. Corner it by reconstructing the exact instant, the exact IANA zone, and the exact moment relative to that zone's DST rules, then reproduce by pinning the clock to that instant. The fix is almost always "stop storing/deriving local time; store the UTC instant and convert with the tz database at render" (Rung 7).
The bidi injection scramble. An Arabic sentence with an interpolated English brand name, phone number, or user supplied value renders in visually jumbled order, the neighboring text's direction gets "infected" by the run you dropped in. It's maddening because the strings are all correct; only their visual arrangement is wrong, and it depends on the specific mix of directional characters at runtime. Corner it by isolating the interpolated run (, or Unicode isolate marks) so a placeholder's direction can't leak into the sentence around it, and reproduce it deterministically by feeding the exact real world value (the actual Arabic + Latin mix) rather than a clean test string.
The layout that only breaks in a language you didn't test. English fits; German clips a button; a longer language overflows a fixed width container; RTL exposes a hardcoded left. It's insidious because the CSS is "correct" and the bug is latent until a specific language's length or direction triggers it. Corner it with pseudo loc padded hard and an RTL screenshot diff in CI, so worst case expansion and mirroring become tested states rather than surprises a market discovers for you (Rung 10).

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
Mojibake looks like a translation bug, it isn't. The instinct is to "fix the translation" for garbled non English text. But corruption is an encoding failure below the translation layer; the catalog is innocent. Chasing it in the TMS wastes the whole session. The tell: pure ASCII input is unaffected.
A missing translation looks identical to a hardcoded string, but they live in opposite systems. Both show English in a French build. One is a source/extraction bug (the string never left the code); the other is a workflow bug (the string is externalized but untranslated, or the fallback resolved to English). Pseudo loc distinguishes them instantly; guessing sends you to the wrong system.
"The formatter is broken" usually means "the wrong locale reached the formatter." Intl is CLDR backed and almost never wrong. When a number or date formats wrong, the overwhelmingly likely cause is that the wrong locale (or wrong time zone) was threaded in, or that hand formatting bypassed Intl entirely, not a defect in the formatter. Force pinning the locale reveals which in one step.
A plural bug tempts you to add an if in code, the exact anti pattern. Under pressure, "just special case the count" feels like a fix. It re introduces language logic into code, which is wrong in the next language you didn't think of. The fix belongs in the ICU message's categories, owned by the translator (Rung 4).
A time off by one screams "DST bug" but is often a storage bug. A wrong time looks clock related, so people dive into DST rules. Frequently the real cause is that a naive local time was stored in the first place, throwing away the zone, so no rendering fix can recover it. Check whether the stored value is an unambiguous instant before blaming the conversion.
"It works on my machine" is not evidence of anything in i18n. Your machine is the one locale where every i18n bug hides. A green local run in proves nothing about the reported locale; treating it as reassurance is how these bugs reach production in the first place.

When to stop debugging.

i18n has an unusually clean mitigation available that makes the mitigate first judgment easier than in many domains: you can almost always pin the locale. If a specific locale is producing garbled, scrambled, or broken output that's actively harming users, mojibake in checkout, a scrambled RTL flow, a wrong currency, a staff engineer stops root causing and stabilizes by falling that locale back to a known good one (typically the source language or the nearest well tested locale) via the fallback chain, so users see readable, correct if untranslated UI instead of broken UI. A readable English screen beats a garbled French one. This is the same move as rolling back a bad deploy: you make the harm stop first, then diagnose at leisure.

You reach for this when: the blast radius is user facing and ongoing (not a cosmetic edge case), the root cause spans layers you can't safely fix hot (an encoding pipeline change, a data remediation job), or the broken locale is a small fraction of traffic that a fallback serves acceptably. You don't pin and forget when the corruption is at write time, because every minute of a double encoding or naive local time bug that keeps writing poisons more data, and there mitigation means stopping the writes (pause the ingest, block the path), not just the display.

Preserving evidence while you stabilize is non negotiable, because i18n bugs are hard to reproduce later:
Capture the exact locale, zone, and a screenshot before you flip the fallback, once you pin to the source language, the reproduction conditions are gone, and you cannot re derive the reporter's locale from a fallen back screen.
Snapshot the raw bytes / raw stored value of a corrupted record before any remediation runs, so you can name the exact wrong encoding transform and prove the repair is lossless.
Record the instant and the DST relative timing of a clock bug, because it may not recur until the next transition six months out.
Note which axis you'd confirmed (encoding vs catalog vs format vs zone) so the root cause session doesn't restart triage from zero.

The staff framing: mitigation and root cause are not competing, they're sequenced. Pin the locale (or halt the poisoned writes) to stop the bleeding, preserve the evidence that makes the bug reproducible, then diagnose the axis you'd already localized, calmly, off the critical path, in the locale you finally know how to reproduce.

See also.
Tools, the instruments this playbook reaches for.
The route up (concepts), the 10 rung ladder these failures map back to.
Timezone correct display lesson, the deep dive behind the DST/day boundary nightmares.
Testing & i18n governance lesson, pseudo loc and CI gates that stop these bugs before prod./time clocks timezones/ index.md, the mechanics behind the clock related hard bugs./unicode text encoding/ index.md, the byte level layer under every mojibake bug.


Part 16. Tools.

Internationalization & Localization: Tools.
The staff engineer's instrument panel for i18n, what each instrument answers, how a senior actually reaches for it, and what to wire in before the missing translation ticket lands.

Most of what breaks in i18n is invisible in English. Your dev machine is, your test data is ASCII, and your eyes are the wrong instrument for catching a hardcoded string, a plural that only breaks in Polish, or a layout that shatters when German runs 35% long. This page is the toolbox that makes those invisible failures visible, and, more importantly, makes them visible on your machine, before a translator is ever hired. The recurring staff move throughout: don't wait for the locale to exist to find out whether your code respects it.

A grounding assumption from the concepts ladder: text is data keyed by ID (Rung 2), sentences are whole messages with named holes (Rung 3), and every formatted value is a machine value formatted at the edge (Rung 6). The tools below are how you enforce those disciplines instead of hoping every engineer remembers them on every PR.

The toolbox at a glance.

Core tools, deeply.

The Intl APIs.

What it is. A family of locale aware formatters built into the JavaScript runtime (browser and Node), backed by CLDR data. You hand it a locale and a description of what you want, a currency amount, a medium date, a percent, a relative time ("3 days ago"), a grammatical list ("A, B, and C"), and it produces the correctly formatted string for that place: right separators, right symbol position, right digit shapes, right calendar quirks.

How a staff engineer actually uses it. Not as a per call convenience. The tutorial shows you inline; the staff move is to treat Intl as the only sanctioned formatting boundary in the codebase and to build a thin, memoized layer over it so formatters are constructed once (they're expensive) and so there is a single choke point where locale flows in. You never see a raw, a, or a on a date in reviewed code, those are the tells of hand formatting, and you grep for them. The senior also reaches past the obvious two: Intl.RelativeTimeFormat for "in 5 minutes," Intl.ListFormat so "and"/"、"/"، " is never concatenated, and Intl.PluralRules when you need to know a locale's plural category outside of a message (e.g., to pick an icon or validate that a catalog covers every category the language needs).

One power move. Ask a constructed formatter to tell you its own decisions. The Intl formatters expose a way to resolve the options they actually settled on and to break a formatted value into its typed parts, so you can programmatically discover "in this locale the currency symbol comes after the number" or "this locale uses a non Gregorian calendar" without eyeballing output. That turns "does this locale do something weird?" from a manual inspection into a test assertion.

Its blind spot. Intl formats values; it knows nothing about your sentences. It will faithfully format and, but it will not tell you that "1 item"/"2 items" needs six plural forms in Arabic, that's ICU's job. It also cannot tell you whether the value you handed it is even the right one: give it a UTC instant with the wrong target zone and it produces a perfectly formatted wrong time. And its available locale data depends on the runtime build, a stripped down Node or an old browser may not carry every locale, and it will silently fall back rather than error. Format quality is only as good as the data the runtime shipped.

ICU MessageFormat.

What it is. The de facto standard syntax for messages that vary, plus a runtime that renders it. A single catalog string carries all its own variation, and nested combinations. The number of branches, and which categories exist, belongs to the language and lives in the message, exactly as the concatenation and pluralization rungs (3, 5) demand.

How a staff engineer actually uses it. The tutorial teaches ICU as "how to write a plural." The staff engineer uses ICU as the contract between engineering and the translator. You author the source (English) message with the minimum structure English needs, often just one/other, and you understand that the Polish or Arabic translator will add few/many branches your message never had, and that your runtime and catalog format must let them. So the real skill is designing messages that are safe to elaborate: passing the raw count (not a pre formatted string) so can be re formatted per locale, passing a gender/formality variable as data from the code so select has something to branch on, and never flattening a varying message into pre composed fragments that strip the translator's ability to restructure. You also police the anti pattern of ICU as mini programming language: deeply nested plural inside select inside plural messages are technically legal and a nightmare to translate, a staff reviewer pushes back on those the way they'd push back on a 200 line function.

One power move. Wire the ICU syntax into your extraction/CI so that malformed or non round trippable messages fail the build. A translator who accidentally deletes the other branch, unbalances a brace, or drops a placeholder should break CI, not production, the message format is machine checkable, so check it mechanically on every catalog change.

Its blind spot. ICU expresses how a message varies given the data you pass, it cannot invent data you didn't provide. If the code never passes a gender, no select can gender the sentence; if you pass a formatted string instead of a number, the plural category may be computed wrong. It also says nothing about context: ICU cannot tell the translator whether "Post" is the button or the noun, that's the job of distinct keys and translator comments (Rung 5), not the message syntax. And ICU is silent on whether a translation is correct or even present; a missing translation is a workflow/fallback problem (Rung 9), not something the format catches.

Pseudo localization.

What it is. A generated fake locale you can turn on with no translators involved. It transforms every externalized string three ways at once: accents the characters (Account becomes ) so any un transformed text on screen is provably hardcoded; pads it 30, 40% longer to simulate the text expansion real languages cause; and brackets it  so truncation and clipped concatenations jump out. It is the single highest leverage i18n test technique, because it converts i18n bugs into visible bugs a developer catches in their own language on their own machine (Rung 10).

How a staff engineer actually uses it. Not as a one time gimmick, as a permanent, first class runtime state, on par with light/dark mode. The staff engineer makes pseudo loc trivially toggleable in dev and, crucially, a screenshot diffable state in CI, so a PR that introduces a hardcoded string or a rigid fixed width button changes a pixel and fails review. The mental reframe they instill in the team: you don't "test i18n" as a separate phase, you develop in pseudo loc, so English is the odd mode and internationalized is the default one. Any plain Latin text glaring back at you in a pseudo loc screen is a bug you own before anyone else sees it.

One power move. Tune the pseudo loc transform itself to the failure you're hunting. Crank the padding well past 40% to stress test a dense dashboard for the worst case language; add leading/trailing brackets specifically to reveal single line truncation; include a few RTL marked or wide CJK glyphs to smoke test bidi isolation and font coverage in the same pass. The transform is yours to weaponize against your specific layout risks.

Its blind spot. Pseudo loc proves your plumbing, externalization, expansion tolerance, truncation, roughly bidi, but it says nothing about linguistic correctness. It cannot tell you a real translation is accurate, natural, or contextually right; a screen can be flawless in pseudo loc and still be gibberish to a native speaker because a plural form is wrong or a term is off. It also under tests true RTL mirroring (accented Latin still flows left to right) and real font/shaping issues for complex scripts. It is a developer's instrument for i18n readiness, not a substitute for linguistic QA.

The extraction / catalog tooling.

What it is. The tool that statically walks your source, finds every message call ( and friends), and produces or updates the catalog, surfacing new keys, orphaned keys no longer referenced, and (with lint) user visible strings that never got externalized at all. It is what makes "no English lives in the source" a provable claim instead of a hope (Rung 2).

How a staff engineer actually uses it. As a build time invariant, not a manual chore. The junior runs extraction by hand before a release and merges the diff. The staff engineer wires extraction into the pipeline so the catalog cannot drift from the source: the extracted set is compared against the committed catalog, and a mismatch, a new key not added, a dead key not removed, a hardcoded string not caught, fails CI. They also own the key strategy that makes extraction trustworthy: stable, namespaced keys (checkout.cart.empty) so renaming UI doesn't churn translations, and structured comments/descriptions attached at the call site so extraction carries context to the translator, not just the raw string.

One power move. Make extraction emit and diff the translator context (developer comments, the source description, and where possible a screenshot reference), not just keys and English. The difference between a good and a bad localization budget is largely how much a translator has to guess; automating context out of the source and into the catalog is a staff level lever that pays every release.

Its blind spot. Extraction sees what it can statically find. A message key computed at runtime  is invisible to it, it can neither extract those keys nor prove they're all translated, which is exactly why staff engineers ban or tightly constrain dynamic keys. It also can't judge whether a string should have been externalized versus is legitimately non user facing (a log line, a machine token), that boundary is a human call the tool can only assist. And a green extraction run proves the keys line up; it says nothing about whether the translations are present or correct.

Choosing under pressure.

Four situations you'll actually be in, and the first instrument to grab:
"A string is showing up in English in the German build." Reach for pseudo loc first, not the German catalog. Turn on the fake locale; the offending string will be the only un accented text on the screen, which tells you instantly it's hardcoded (never externalized) rather than merely untranslated. That one observation forks the entire investigation, hardcoded is a source/extraction bug, untranslated is a workflow/fallback bug, and pseudo loc answers it in seconds without needing any real translation to exist.
"The plural / gendered sentence reads wrong in one language." Go to the ICU message in the catalog, not the formatting code, because a correct i18n codebase has no plural or gender logic in code to look at. Check whether the message has the plural categories or select branches that language needs, and whether the code is passing the raw count/gender data the message requires. Nine times out of ten the bug is a missing branch or a pre formatted value handed in where a raw one belongs.
"A number, price, or date is formatted wrong for a locale." Grep for hand formatting before you touch Intl. A wrong separator or date order almost always means someone bypassed the formatting layer with, a template literal, or a fixed format string. Find the bypass; route it through the Intl layer. If it's already going through Intl, then the bug is upstream, usually the wrong locale being threaded in, or (for dates) the wrong time zone, not the formatter.
"The Arabic/Hebrew layout is broken, arrows point the wrong way, padding is on the wrong side." This is a dir + logical properties problem, not a translation problem. Flip on the root and audit for physical CSS (, ) that should be logical (, ). The breakage is direction welded into CSS, and no amount of correct Arabic text fixes a layout that can't mirror.

Setup that pays rent.

The staff move is that the incident is never the time to add the instrument. Wire these in before you need them:
Pseudo loc as a switchable dev/CI state from day one. If you can't turn on a fake locale until a real one exists, you've deferred every i18n bug to translation time, the most expensive moment to find them. Make it a first class toggle and a screenshot diffed CI state early, so expansion and hardcoded string regressions are caught on the PR that introduces them.
The hardcoded string / missing key lint as a CI gate. Relying on reviewers to spot raw English by eye guarantees leaks. A lint rule that fails the build on an un externalized user visible string or a referenced but missing key turns "please remember nine rungs on every PR" into an automatic invariant, the difference between a discipline and a hope (Rung 10).
A single, memoized formatting boundary over Intl. Stand up the one thin layer through which all number/date/currency formatting flows before the codebase sprawls, so locale threads through one place and hand formatting has nowhere to hide. Retrofitting this after a thousand inline s is a migration; doing it first is a convention.
CSS logical properties as the house style, not a cleanup. Adopt and alignment from the first stylesheet. Converting a mature codebase of physical CSS to logical for a new RTL market is a large, error prone sweep; writing it logical from the start makes the first RTL locale nearly free.
A fallback chain and locale negotiation, configured before the first gap. Decide up front how degrades to pt to en and how the user's accepted languages are matched against what you ship (Rung 9). A missing string should always resolve to a readable language, never a blank or a raw key, and that behavior must exist before the first untranslated string ships, because the first person to see the gap will be a user.
Extraction wired into the build, with context attached. Make catalog vs source drift a build failure and make the pipeline carry developer comments and descriptions into the catalog. Both are cheap to establish early and painful to bolt on once the catalog and the code have already diverged.

See also.
Tools, you're here.
The route up (concepts), the 10 rung ladder these instruments serve.
Debugging at Staff Level, the playbook for when i18n breaks in production./time clocks timezones/ index.md, the deep mechanics behind Rung 7's UTC store/zone render discipline./unicode text encoding/ index.md, the byte level foundation under Rung 1's "every byte must survive as Unicode."./accessibility/ index.md, the sibling layout discipline; dir, logical properties, and expansion tolerance overlap heavily.


Part 17. Dictionary.

Internationalization & Localization, Dictionary.

absolute instant vs floating time, An absolute instant is a specific point on the universal timeline (e.g., a UTC timestamp) that means the same moment everywhere; floating (or "local") time is a wall clock time with no fixed zone attached (e.g., "9:00 AM" for a recurring meeting), which is meant to shift with each viewer's zone or a chosen zone at render time. Conflating the two is a common source of off by hours bugs.

agreement, The grammatical requirement that words (adjectives, verbs, articles) change form to match the gender, number, or case of the noun they modify. Interpolating a raw noun into a templated sentence can break agreement in languages that have it (French, German, Russian, etc.), which is why naive string concatenation fails across locales.

BCP 47 language tag, The standardized identifier format for a locale (e.g., ), composed of a language subtag plus optional script, region, and variant subtags joined by hyphens. It's the tag format used by HTTP, HTML lang, and the JavaScript Intl API.

bidirectional (bidi) algorithm, The Unicode algorithm (UAX number 9) that determines the visual display order of mixed left to right and right to left text (e.g., an English word embedded in an Arabic sentence) by assigning each character a directionality and resolving runs. Text renderers implement this so mixed direction text displays correctly without manual reordering.

CLDR, Common Locale Data Repository: a Unicode maintained dataset of locale specific data (date/time formats, number formats, plural rules, currency symbols, translated names of languages/regions, etc.) that underlies most i18n libraries, including ICU.

CLDR plural rules, The per language rule sets in CLDR that map a number to a plural category (one, few, many, other, etc.) based on that language's actual grammar, not just "singular vs plural." Used by ICU MessageFormat's plural argument type to pick the right message form.

code point, A single numeric value in the Unicode standard (e.g., U+0041 for "A"), the basic addressable unit of Unicode text. A code point is not always a full user visible character, some are combined with others to form one grapheme.

content vs UI strings, The distinction between chrome strings (button labels, error messages, navigation, owned by the product/engineering team and localized through the standard i18n pipeline) and content strings (articles, user generated text, marketing copy, often owned by a separate content/CMS workflow with its own translation process). Treating both the same way often causes either UI strings to be missed by translators or content to be mishandled by developer facing tooling.

continuous localization, A workflow where new or changed source strings are extracted and pushed to translators (or machine translation) automatically and continuously as part of the normal development/release cycle, rather than in large batched string freeze cycles. Typically wired into CI and a TMS.

CSS logical properties, CSS properties like or that describe layout relative to text flow direction (start/end, block/inline) rather than fixed physical sides (left/right, top/bottom). They let the same stylesheet work correctly in both LTR and RTL layouts without a mirrored override.

currency code, The ISO 4217 three letter code identifying a currency (e.g., USD, JPY, EUR), used by locale aware currency formatters to select the symbol, position, and decimal conventions for displaying a monetary amount.

daylight saving time (DST), The practice, in some regions, of shifting clocks forward and back seasonally. It means a given IANA time zone can have two different UTC offsets depending on the date, and the offset transition dates themselves can change by government decree, a reason to store time zone identifiers, not fixed offsets.

decimal / grouping separator, The locale specific characters used to mark the fractional part of a number (decimal separator, e.g., in the US vs in Germany) and to visually group digits (grouping/thousands separator, e.g., vs vs a thin space). Hardcoding either breaks number readability for other locales.

dir attribute, The HTML attribute (, or ) set on an element to declare its base text direction, which the browser uses together with the bidi algorithm to render the element's text and, in many browsers, to mirror certain layout behavior.

fallback chain, The ordered sequence of locales a system tries when looking up a translation, from most specific to least (e.g., becomes fr becomes en as the final fallback), stopping at the first locale where a translation exists.

fallback locale, The locale used when no translation exists for the user's requested locale, either a single specified default (often the source language) or the next link in a fallback chain.

gettext, A longstanding GNU internationalization system and toolchain (originating in C/Unix) for extracting translatable strings from source code into / files and looking them up at runtime; the term is also used loosely to describe its function call convention (wrapping strings in a call like gettext or its alias ).

glossary / termbase, A curated list of approved translations for specific terms (product names, domain jargon, UI labels) that translators and machine translation systems are required to use consistently, to prevent the same term being translated differently in different places.

grammatical gender, A noun classification system in many languages (masculine/feminine/neuter, or more categories) that affects the form of associated articles, adjectives, and sometimes verbs. Distinct from natural/social gender; it affects translation of even gender neutral English sentences.

grapheme, A user perceived character, what a reader would call "one letter or symbol", which may be composed of one or more Unicode code points (e.g., an emoji with a skin tone modifier, or a base letter plus a combining accent). String length, cursor movement, and truncation should generally operate on graphemes, not raw code points, to avoid splitting visible characters.

IANA tz database, The community maintained reference database (also called tzdata or the Olson database) of time zone identifiers (e.g., ) and their historical and current UTC offset/DST rules. It's the standard backing data for time zone aware software and is updated whenever a government changes its DST or offset rules.

ICU, International Components for Unicode: a mature, widely used open source library (with C/C++, Java, and JS implementations) providing locale aware formatting, collation, pluralization, and the ICU MessageFormat syntax; the reference implementation many i18n libraries build on or mimic.

ICU MessageFormat, A message templating syntax (part of ICU) that supports variable interpolation, pluralization, gender/general selection, and nested formatting inside a single translatable string, e.g. It lets translators handle grammar variation within one message rather than needing separate code branches per language.

in context translation, A translation workflow or tool feature that shows translators the string rendered in its actual UI location (screenshot or live preview) rather than as an isolated line of text, so they can see length constraints and surrounding context while translating.

Intl API, The built in JavaScript namespace (Intl) providing locale aware formatting and comparison objects, Intl.NumberFormat, Intl.DateTimeFormat, Intl.RelativeTimeFormat, Intl.Collator, Intl.PluralRules, Intl.ListFormat, etc., backed by CLDR data built into the JS engine, so apps don't need to ship their own locale data for basic formatting.

Intl.DateTimeFormat, The Intl API object that formats dates and times according to a given locale and options (or a skeleton like set of component options), producing locale appropriate ordering, separators, month names, and calendar conventions.

Intl.NumberFormat, The Intl API object that formats numbers according to a given locale and options, handling grouping/decimal separators, percentage, currency, and unit formatting without manual string manipulation.

Intl.RelativeTimeFormat, The Intl API object that formats relative time expressions ("3 days ago", "in 2 hours") in a locale appropriate way, including correct pluralization for the time unit.

ISO 8601, The international standard for representing dates, times, and durations as unambiguous, sortable strings (e.g., ), commonly used for machine readable timestamps and APIs precisely because it avoids locale dependent ambiguity (unlike ).

JSON catalog, A message catalog format that stores translation keys and their translated strings as a JSON object (often one file per locale), popular in JavaScript/web i18n libraries as a lighter weight alternative to PO or XLIFF.

language subtag, The primary component of a BCP 47 tag identifying the language itself (e.g., en, zh, es), using ISO 639 codes.

left to right (LTR), The base text direction used by most Latin, Cyrillic, and CJK derived scripts, where reading and default layout flow from left to right.

locale, An identifier representing a set of user preferences and conventions, language, region, and sometimes script or additional variants, that together determine translated text, date/number/currency formatting, sort order, and other culturally specific behavior. A locale is more than "a language": and are different locales with different date and spelling conventions.

locale negotiation, The process of resolving a user's requested locale(s) (e.g., from browser headers or app settings) against the set of locales the application actually supports, picking the best available match and falling back per the fallback chain when there's no exact match.

localization (l10n), The process of adapting an internationalized product for a specific locale: translating text, adjusting formats, and sometimes changing imagery, layout, or content to fit local conventions and expectations. Localization is the per locale work that internationalization makes possible.

machine translation, Automated translation performed by software (statistical or neural models) rather than a human translator, often used as a fast first pass, a fallback for untranslated strings, or a productivity aid feeding a human post editing step.

message catalog, A file or data structure holding all translatable strings for an application, keyed by identifier, with one catalog per supported locale (or one catalog file containing all locales). PO files, JSON catalogs, XLIFF, and resource bundles are all message catalog formats.

message context / disambiguation, Extra information (a context tag or key qualifier) attached to a translatable string to distinguish otherwise identical source text that means different things in different places (e.g., the English word "Close" as a verb action vs. an adjective describing proximity), since translators need to know which meaning to translate.

message key, The stable identifier used to look up a specific translated string in a message catalog (e.g., checkout.submit button), used in code instead of embedding the literal source language text, so the lookup doesn't depend on the source string's exact wording.

mirroring, The practice of flipping certain UI elements (icons like arrows or chevrons, some layout structures) horizontally when displaying in an RTL locale, since their meaning is directional. Not all icons should mirror, icons like a play button or a clock generally should not.

mojibake, Garbled, unreadable text that results from decoding a byte sequence with the wrong character encoding (e.g., reading UTF 8 bytes as Latin 1), producing strings of nonsense or replacement characters instead of the intended text.

named argument, A placeholder in a message template referenced by name rather than position (e.g., instead of or ), which makes translated strings more robust to reordering, since translators can move the named placeholder to fit target language word order without breaking anything.

ordinal, A number used to express rank or position (1st, 2nd, 3rd) rather than quantity; ordinal pluralization rules (via ICU's selectordinal) differ from cardinal plural rules and vary by language.

pluralization, The practice of selecting a different grammatical form of a word or message based on a numeric quantity, driven by CLDR plural rules rather than a simple singular/plural binary, since many languages have more plural categories (or none) than English.

placeholder, A token embedded in a translatable string that will be replaced at runtime with dynamic content (e.g., ), allowing the surrounding text to be translated while the dynamic value is inserted afterward.

PO file, Portable Object file: the plain text translation file format used by gettext, containing pairs of source strings (msgid) and their translations (msgstr), plus optional comments, context, and plural forms; is the corresponding template file with untranslated entries.

pseudo localization, A testing technique that automatically transforms source strings into a fake "locale" (e.g., adding accents, padding length, wrapping in brackets, or reversing direction) without doing real translation, so developers can catch i18n bugs, untranslated hardcoded text, truncation, layout breakage, before real translations exist.

region/territory subtag, The BCP 47 component identifying a country or region (e.g., US, BR, for Latin America), using ISO 3166 1 codes or UN M.49 numeric codes, used to distinguish regional variants of a language.

resource bundle, A locale specific collection of localized resources (strings, and sometimes images or other assets) loaded by an application at runtime for the active locale; the term is used generically and specifically (e.g., Java's ResourceBundle class).

right to left (RTL), The base text direction used by scripts such as Arabic and Hebrew, where reading and default layout flow from right to left, requiring mirrored layout and bidi aware text rendering.

script subtag, The BCP 47 component identifying the writing system used (e.g., Hans for Simplified Han, Hant for Traditional Han, Cyrl for Cyrillic), used when a language is written in more than one script.

select (ICU), An ICU MessageFormat argument type that branches a message on an arbitrary category value (commonly grammatical gender, but usable for any enumerated case) rather than a number, e.g.

selectordinal, An ICU MessageFormat argument type that selects a message form based on a number's ordinal plural category (1st, 2nd, 3rd, other) rather than its cardinal (quantity) category, using CLDR's ordinal plural rules.

skeleton pattern, A locale independent description of which date/time or number components to show (e.g., "year, abbreviated month, day") without specifying exact ordering or separators, which the formatting library then renders into the correct locale specific pattern, contrasted with hardcoding a literal format string.

string concatenation anti pattern, Building a user facing sentence by gluing together translated fragments and interpolated values with (e.g., ), which breaks under translation because word order, pluralization, and grammatical agreement differ by language; the fix is to translate the whole sentence as one templated message (e.g., via ICU MessageFormat) instead of assembling it from parts.

string extraction, The process (often tool automated) of scanning source code to find translatable string literals and pull them out into a message catalog for translation, typically driven by conventions like wrapping strings in a marker function (t, gettext, ).

string externalization, The broader practice of moving all user facing text out of source code into external, translatable resources (catalogs/resource bundles) rather than hardcoding strings inline, which is the prerequisite for both extraction and translation.

string freeze, A point in a release cycle after which no more source language strings may be added or changed, giving translators a stable, finite set of text to translate before the release ships; contrasted with continuous localization, which avoids a discrete freeze.

testing i18n (pseudo localization), See pseudo localization; the general practice of automated and manual testing specifically aimed at catching internationalization defects (truncation, hardcoded strings, RTL layout breaks, wrong date/number formats) rather than relying on native speaker review alone to catch them.

text expansion, The tendency for translated text to be longer (or occasionally shorter) than the source string, commonly 30 100% longer when translating short English UI strings into languages like German or Finnish, which can break layouts sized to fit the original text.

time zone, A region that observes a consistent standard time, identified unambiguously by an IANA tz database name (e.g., ) rather than a fixed offset, since the offset for that region can change with DST or legislation.

translation management system (TMS), A platform (e.g., Lokalise, Crowdin, Phrase) that manages the end to end localization workflow, string upload/extraction, assignment to translators, translation memory and glossary integration, review, and delivery of translated catalogs back to the codebase.

translation memory (TM), A database of previously translated segments (source text paired with its human translation) that a TMS reuses to suggest or auto fill translations for identical or similar new strings, improving consistency and reducing translator workload.

Unicode, The universal character encoding standard that assigns a unique code point to essentially every character used in human writing systems, providing the common foundation that lets text in any language be represented, stored, and exchanged consistently.

UTC, Coordinated Universal Time: the time standard that all time zones are defined as an offset from, and the zone independent reference used for absolute timestamps.

UTF 8, The dominant byte level encoding of Unicode code points, using 1 to 4 bytes per code point and backward compatible with ASCII for the first 128 code points; the de facto standard encoding for text on the web and in most modern software.

XLIFF, XML Localization Interchange File Format: an XML based standard message catalog/interchange format designed for passing translatable content between different translation tools and vendors, richer in metadata (state, notes, context) than a plain PO or JSON file.
