# Internationalization & Localization — Dictionary

**absolute instant vs floating time** — An absolute instant is a specific point on the universal timeline (e.g., a UTC timestamp) that means the same moment everywhere; floating (or "local") time is a wall-clock time with no fixed zone attached (e.g., "9:00 AM" for a recurring meeting), which is meant to shift with each viewer's zone or a chosen zone at render time. Conflating the two is a common source of off-by-hours bugs.

**agreement** — The grammatical requirement that words (adjectives, verbs, articles) change form to match the gender, number, or case of the noun they modify. Interpolating a raw noun into a templated sentence can break agreement in languages that have it (French, German, Russian, etc.), which is why naive string concatenation fails across locales.

**BCP 47 language tag** — The standardized identifier format for a locale (e.g., `en-US`, `zh-Hant-TW`, `pt-BR`), composed of a language subtag plus optional script, region, and variant subtags joined by hyphens. It's the tag format used by HTTP `Accept-Language`, HTML `lang`, and the JavaScript `Intl` API.

**bidirectional (bidi) algorithm** — The Unicode algorithm (UAX #9) that determines the visual display order of mixed left-to-right and right-to-left text (e.g., an English word embedded in an Arabic sentence) by assigning each character a directionality and resolving runs. Text renderers implement this so mixed-direction text displays correctly without manual reordering.

**CLDR** — Common Locale Data Repository: a Unicode-maintained dataset of locale-specific data (date/time formats, number formats, plural rules, currency symbols, translated names of languages/regions, etc.) that underlies most i18n libraries, including ICU.

**CLDR plural rules** — The per-language rule sets in CLDR that map a number to a plural category (one, few, many, other, etc.) based on that language's actual grammar, not just "singular vs plural." Used by ICU MessageFormat's `plural` argument type to pick the right message form.

**code point** — A single numeric value in the Unicode standard (e.g., U+0041 for "A"), the basic addressable unit of Unicode text. A code point is not always a full user-visible character — some are combined with others to form one grapheme.

**content vs UI strings** — The distinction between chrome strings (button labels, error messages, navigation — owned by the product/engineering team and localized through the standard i18n pipeline) and content strings (articles, user-generated text, marketing copy — often owned by a separate content/CMS workflow with its own translation process). Treating both the same way often causes either UI strings to be missed by translators or content to be mishandled by developer-facing tooling.

**continuous localization** — A workflow where new or changed source strings are extracted and pushed to translators (or machine translation) automatically and continuously as part of the normal development/release cycle, rather than in large batched string-freeze cycles. Typically wired into CI and a TMS.

**CSS logical properties** — CSS properties like `margin-inline-start` or `padding-block-end` that describe layout relative to text flow direction (start/end, block/inline) rather than fixed physical sides (left/right, top/bottom). They let the same stylesheet work correctly in both LTR and RTL layouts without a mirrored override.

**currency code** — The ISO 4217 three-letter code identifying a currency (e.g., `USD`, `JPY`, `EUR`), used by locale-aware currency formatters to select the symbol, position, and decimal conventions for displaying a monetary amount.

**daylight saving time (DST)** — The practice, in some regions, of shifting clocks forward and back seasonally. It means a given IANA time zone can have two different UTC offsets depending on the date, and the offset transition dates themselves can change by government decree — a reason to store time zone identifiers, not fixed offsets.

**decimal / grouping separator** — The locale-specific characters used to mark the fractional part of a number (decimal separator, e.g., `.` in the US vs `,` in Germany) and to visually group digits (grouping/thousands separator, e.g., `,` vs `.` vs a thin space). Hardcoding either breaks number readability for other locales.

**dir attribute** — The HTML attribute (`dir="ltr"`, `dir="rtl"`, or `dir="auto"`) set on an element to declare its base text direction, which the browser uses together with the bidi algorithm to render the element's text and, in many browsers, to mirror certain layout behavior.

**fallback chain** — The ordered sequence of locales a system tries when looking up a translation, from most specific to least (e.g., `fr-CA` → `fr` → `en` as the final fallback), stopping at the first locale where a translation exists.

**fallback locale** — The locale used when no translation exists for the user's requested locale — either a single specified default (often the source language) or the next link in a fallback chain.

**gettext** — A longstanding GNU internationalization system and toolchain (originating in C/Unix) for extracting translatable strings from source code into `.po`/`.pot` files and looking them up at runtime; the term is also used loosely to describe its function-call convention (wrapping strings in a call like `gettext()` or its alias `_()`).

**glossary / termbase** — A curated list of approved translations for specific terms (product names, domain jargon, UI labels) that translators and machine-translation systems are required to use consistently, to prevent the same term being translated differently in different places.

**grammatical gender** — A noun classification system in many languages (masculine/feminine/neuter, or more categories) that affects the form of associated articles, adjectives, and sometimes verbs. Distinct from natural/social gender; it affects translation of even gender-neutral English sentences.

**grapheme** — A user-perceived character — what a reader would call "one letter or symbol" — which may be composed of one or more Unicode code points (e.g., an emoji with a skin-tone modifier, or a base letter plus a combining accent). String length, cursor movement, and truncation should generally operate on graphemes, not raw code points, to avoid splitting visible characters.

**IANA tz database** — The community-maintained reference database (also called tzdata or the Olson database) of time zone identifiers (e.g., `America/New_York`) and their historical and current UTC offset/DST rules. It's the standard backing data for time zone-aware software and is updated whenever a government changes its DST or offset rules.

**ICU** — International Components for Unicode: a mature, widely used open-source library (with C/C++, Java, and JS implementations) providing locale-aware formatting, collation, pluralization, and the ICU MessageFormat syntax; the reference implementation many i18n libraries build on or mimic.

**ICU MessageFormat** — A message templating syntax (part of ICU) that supports variable interpolation, pluralization, gender/general selection, and nested formatting inside a single translatable string, e.g. `{count, plural, one {# item} other {# items}}`. It lets translators handle grammar variation within one message rather than needing separate code branches per language.

**in-context translation** — A translation workflow or tool feature that shows translators the string rendered in its actual UI location (screenshot or live preview) rather than as an isolated line of text, so they can see length constraints and surrounding context while translating.

**Intl API** — The built-in JavaScript namespace (`Intl`) providing locale-aware formatting and comparison objects — `Intl.NumberFormat`, `Intl.DateTimeFormat`, `Intl.RelativeTimeFormat`, `Intl.Collator`, `Intl.PluralRules`, `Intl.ListFormat`, etc. — backed by CLDR data built into the JS engine, so apps don't need to ship their own locale data for basic formatting.

**Intl.DateTimeFormat** — The `Intl` API object that formats dates and times according to a given locale and options (or a skeleton-like set of component options), producing locale-appropriate ordering, separators, month names, and calendar conventions.

**Intl.NumberFormat** — The `Intl` API object that formats numbers according to a given locale and options, handling grouping/decimal separators, percentage, currency, and unit formatting without manual string manipulation.

**Intl.RelativeTimeFormat** — The `Intl` API object that formats relative time expressions ("3 days ago", "in 2 hours") in a locale-appropriate way, including correct pluralization for the time unit.

**ISO 8601** — The international standard for representing dates, times, and durations as unambiguous, sortable strings (e.g., `2026-07-14T15:30:00Z`), commonly used for machine-readable timestamps and APIs precisely because it avoids locale-dependent ambiguity (unlike `07/14/26`).

**JSON catalog** — A message catalog format that stores translation keys and their translated strings as a JSON object (often one file per locale), popular in JavaScript/web i18n libraries as a lighter-weight alternative to PO or XLIFF.

**language subtag** — The primary component of a BCP 47 tag identifying the language itself (e.g., `en`, `zh`, `es`), using ISO 639 codes.

**left-to-right (LTR)** — The base text direction used by most Latin, Cyrillic, and CJK-derived scripts, where reading and default layout flow from left to right.

**locale** — An identifier representing a set of user preferences and conventions — language, region, and sometimes script or additional variants — that together determine translated text, date/number/currency formatting, sort order, and other culturally specific behavior. A locale is more than "a language": `en-US` and `en-GB` are different locales with different date and spelling conventions.

**locale negotiation** — The process of resolving a user's requested locale(s) (e.g., from browser `Accept-Language` headers or app settings) against the set of locales the application actually supports, picking the best available match and falling back per the fallback chain when there's no exact match.

**localization (l10n)** — The process of adapting an internationalized product for a specific locale: translating text, adjusting formats, and sometimes changing imagery, layout, or content to fit local conventions and expectations. Localization is the per-locale work that internationalization makes possible.

**machine translation** — Automated translation performed by software (statistical or neural models) rather than a human translator, often used as a fast first pass, a fallback for untranslated strings, or a productivity aid feeding a human post-editing step.

**message catalog** — A file or data structure holding all translatable strings for an application, keyed by identifier, with one catalog per supported locale (or one catalog file containing all locales). PO files, JSON catalogs, XLIFF, and resource bundles are all message catalog formats.

**message context / disambiguation** — Extra information (a context tag or key qualifier) attached to a translatable string to distinguish otherwise-identical source text that means different things in different places (e.g., the English word "Close" as a verb action vs. an adjective describing proximity), since translators need to know which meaning to translate.

**message key** — The stable identifier used to look up a specific translated string in a message catalog (e.g., `checkout.submit_button`), used in code instead of embedding the literal source-language text, so the lookup doesn't depend on the source string's exact wording.

**mirroring** — The practice of flipping certain UI elements (icons like arrows or chevrons, some layout structures) horizontally when displaying in an RTL locale, since their meaning is directional. Not all icons should mirror — icons like a play button or a clock generally should not.

**mojibake** — Garbled, unreadable text that results from decoding a byte sequence with the wrong character encoding (e.g., reading UTF-8 bytes as Latin-1), producing strings of nonsense or replacement characters instead of the intended text.

**named argument** — A placeholder in a message template referenced by name rather than position (e.g., `{userName}` instead of `%1` or `{0}`), which makes translated strings more robust to reordering, since translators can move the named placeholder to fit target-language word order without breaking anything.

**ordinal** — A number used to express rank or position (1st, 2nd, 3rd) rather than quantity; ordinal pluralization rules (via ICU's `selectordinal`) differ from cardinal plural rules and vary by language.

**pluralization** — The practice of selecting a different grammatical form of a word or message based on a numeric quantity, driven by CLDR plural rules rather than a simple singular/plural binary, since many languages have more plural categories (or none) than English.

**placeholder** — A token embedded in a translatable string that will be replaced at runtime with dynamic content (e.g., `{name}`, `%s`), allowing the surrounding text to be translated while the dynamic value is inserted afterward.

**PO file** — Portable Object file: the plain-text translation file format used by gettext, containing pairs of source strings (`msgid`) and their translations (`msgstr`), plus optional comments, context, and plural forms; `.pot` is the corresponding template file with untranslated entries.

**pseudo-localization** — A testing technique that automatically transforms source strings into a fake "locale" (e.g., adding accents, padding length, wrapping in brackets, or reversing direction) without doing real translation, so developers can catch i18n bugs — untranslated hardcoded text, truncation, layout breakage — before real translations exist.

**region/territory subtag** — The BCP 47 component identifying a country or region (e.g., `US`, `BR`, `419` for Latin America), using ISO 3166-1 codes or UN M.49 numeric codes, used to distinguish regional variants of a language.

**resource bundle** — A locale-specific collection of localized resources (strings, and sometimes images or other assets) loaded by an application at runtime for the active locale; the term is used generically and specifically (e.g., Java's `ResourceBundle` class).

**right-to-left (RTL)** — The base text direction used by scripts such as Arabic and Hebrew, where reading and default layout flow from right to left, requiring mirrored layout and bidi-aware text rendering.

**script subtag** — The BCP 47 component identifying the writing system used (e.g., `Hans` for Simplified Han, `Hant` for Traditional Han, `Cyrl` for Cyrillic), used when a language is written in more than one script.

**select (ICU)** — An ICU MessageFormat argument type that branches a message on an arbitrary category value (commonly grammatical gender, but usable for any enumerated case) rather than a number, e.g. `{gender, select, male {He} female {She} other {They}}`.

**selectordinal** — An ICU MessageFormat argument type that selects a message form based on a number's ordinal plural category (1st, 2nd, 3rd, other) rather than its cardinal (quantity) category, using CLDR's ordinal plural rules.

**skeleton pattern** — A locale-independent description of which date/time or number components to show (e.g., "year, abbreviated month, day") without specifying exact ordering or separators, which the formatting library then renders into the correct locale-specific pattern — contrasted with hardcoding a literal format string.

**string concatenation anti-pattern** — Building a user-facing sentence by gluing together translated fragments and interpolated values with `+` (e.g., `"You have " + count + " items"`), which breaks under translation because word order, pluralization, and grammatical agreement differ by language; the fix is to translate the whole sentence as one templated message (e.g., via ICU MessageFormat) instead of assembling it from parts.

**string extraction** — The process (often tool-automated) of scanning source code to find translatable string literals and pull them out into a message catalog for translation, typically driven by conventions like wrapping strings in a marker function (`t()`, `gettext()`, `i18n.t()`).

**string externalization** — The broader practice of moving all user-facing text out of source code into external, translatable resources (catalogs/resource bundles) rather than hardcoding strings inline, which is the prerequisite for both extraction and translation.

**string freeze** — A point in a release cycle after which no more source-language strings may be added or changed, giving translators a stable, finite set of text to translate before the release ships; contrasted with continuous localization, which avoids a discrete freeze.

**testing i18n (pseudo-localization)** — See pseudo-localization; the general practice of automated and manual testing specifically aimed at catching internationalization defects (truncation, hardcoded strings, RTL layout breaks, wrong date/number formats) rather than relying on native-speaker review alone to catch them.

**text expansion** — The tendency for translated text to be longer (or occasionally shorter) than the source string — commonly 30-100% longer when translating short English UI strings into languages like German or Finnish — which can break layouts sized to fit the original text.

**time zone** — A region that observes a consistent standard time, identified unambiguously by an IANA tz database name (e.g., `Europe/Berlin`) rather than a fixed offset, since the offset for that region can change with DST or legislation.

**translation management system (TMS)** — A platform (e.g., Lokalise, Crowdin, Phrase) that manages the end-to-end localization workflow — string upload/extraction, assignment to translators, translation memory and glossary integration, review, and delivery of translated catalogs back to the codebase.

**translation memory (TM)** — A database of previously translated segments (source text paired with its human translation) that a TMS reuses to suggest or auto-fill translations for identical or similar new strings, improving consistency and reducing translator workload.

**Unicode** — The universal character encoding standard that assigns a unique code point to essentially every character used in human writing systems, providing the common foundation that lets text in any language be represented, stored, and exchanged consistently.

**UTC** — Coordinated Universal Time: the time standard that all time zones are defined as an offset from, and the zone-independent reference used for absolute timestamps.

**UTF-8** — The dominant byte-level encoding of Unicode code points, using 1 to 4 bytes per code point and backward-compatible with ASCII for the first 128 code points; the de facto standard encoding for text on the web and in most modern software.

**XLIFF** — XML Localization Interchange File Format: an XML-based standard message catalog/interchange format designed for passing translatable content between different translation tools and vendors, richer in metadata (state, notes, context) than a plain PO or JSON file.
