# Internationalization & Localization

> Software that is not English-only.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Locale, Unicode & the i18n/l10n Split](./lessons/L01-locale-and-unicode-foundation.md) | Text is bytes that must survive as UTF-8, a locale is a who-and-where (BCP 47) not a language, and i18n (build the capability) is distinct from l10n (supply a place's content). |
| 2 | [Externalizing Strings — Message Catalogs & Extraction](./lessons/L02-message-catalogs-and-extraction.md) | Move every user-visible string out of the source into a catalog keyed by a stable ID, looked up at runtime by locale, with extraction tooling proving nothing is hardcoded. |
| 3 | [The Concatenation Anti-Pattern & Interpolation](./lessons/L03-concatenation-and-interpolation.md) | Never assemble a sentence with +; write each message as one whole template with named placeholders so the translator can reorder the pieces for the target grammar. |
| 4 | [Pluralization & ICU MessageFormat](./lessons/L04-pluralization-and-icu-messageformat.md) | The number of plural forms is a fact about the language (CLDR categories zero/one/two/few/many/other), so plurals live in ICU MessageFormat in the catalog, never in a code ternary. |
| 5 | [Gender, Context & select](./lessons/L05-gender-context-and-select.md) | Use ICU select for grammatical gender and agreement, keep distinct keys per meaning, and give translators real context (comments, screenshots) so a lonely word isn't a guess. |
| 6 | [Locale-Aware Dates, Numbers & Currency](./lessons/L06-dates-numbers-and-currency.md) | Store canonical machine values and format only at the edge with a CLDR-backed library (Intl), because separators, date order, and currency conventions all vary by locale. |
| 7 | [Timezone-Correct Time Display](./lessons/L07-timezone-correct-display.md) | Store instants in UTC and render them in the viewer's IANA time zone, handling DST, odd offsets, and the fact that 'what day is it' is a zone-relative question. |
| 8 | [RTL & Bidirectional Layout](./lessons/L08-rtl-and-bidirectional-layout.md) | Support right-to-left locales as a layout task: CSS logical properties and one dir flip mirror the UI, the bidi algorithm handles mixed runs, and layouts must flex for text expansion. |
| 9 | [The Translation Workflow, Fallback Locales & Content vs UI Strings](./lessons/L09-translation-workflow-and-fallback.md) | Design the source-to-TMS-to-catalog supply chain with fallback chains and locale negotiation, and route bounded UI strings and unbounded editorial content through different pipelines. |
| 10 | [Testing, Pseudo-localization & i18n as a Governed System](./lessons/L10-testing-and-i18n-governance.md) | Pseudo-localize to make i18n bugs visible before any translator exists, then wire extraction, hardcoded-string linting, and RTL checks into CI so English-only code can't merge. |
