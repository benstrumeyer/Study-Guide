# Locale-Aware Dates, Numbers & Currency
> Store the canonical machine value once; format it for a locale only at the last possible moment, with a CLDR-backed library doing the work.

**Tier:** 6/10 - Locale-Aware Dates, Numbers & Currency | **Lesson handle:** `dates-numbers-and-currency`

## Intuition

Picture a number on a screen: `1.234,56`. Is that one thousand two hundred thirty-four point five six, or one point two three four thousand fifty-six? In the US it's the former read with the wrong punctuation; in Germany it's exactly what it looks like — a thousands separator of `.` and a decimal comma. Same digits, opposite meaning, depending entirely on who's looking at the screen.

Dates have the same trap in a more dangerous shape. `03/04/2026` is March 4th to an American and April 3rd to almost everyone else. That's not a cosmetic quibble — it's a support ticket, a missed flight, a medication taken on the wrong day, an invoice with the wrong due date.

The lesson from rung 3 was: never assemble a sentence with string concatenation, because grammar varies by language. This lesson is the numeric sibling of that idea: never assemble a date or number by hand — with manual separators, manual month names, manual currency symbols — because *formatting conventions* vary by locale exactly as much as grammar does. The fix has the same shape too: push formatting to the edge, and let a library that actually knows the rules do it.

The twist that trips people up is that this isn't only a display problem. It's also a **storage** problem. If you format early and store the formatted string, you've baked one locale's assumptions into your data forever. The rule this lesson teaches: store the canonical, unambiguous, machine-readable value; format it fresh, in the viewer's locale, every single time it's rendered.

## What's actually happening

There are three conventions that differ by locale, and they differ *independently* of each other — a locale's date order doesn't predict its number separators, and its number separators don't predict its currency symbol placement:

1. **Date order and format.** Month-day-year (US) vs day-month-year (most of the world) vs year-month-day (ISO, and the convention in much of East Asia). Separators vary too (`/`, `.`, `-`). Written-out month names obviously need translation, but even numeric-only dates aren't safe to eyeball across locales.
2. **Number formatting.** The decimal separator and the digit-grouping (thousands) separator swap between `.` and `,` across locales (`1,234.56` vs `1.234,56` vs `1 234,56` with a space). Some locales group digits in threes throughout; others (e.g. the Indian numbering system) group differently after the first three digits (`12,34,567`).
3. **Currency.** The symbol, its position (before or after the number), whether there's a space, and — critically — the number of decimal places are all locale- and currency-dependent, and the *currency* and the *locale* are two separate axes. A US-based site showing a price to a user in Tokyo might legitimately need to show `¥1,000` with zero decimal places (yen doesn't subdivide in practice) formatted with Japanese conventions, or it might need to show a USD price formatted for a Japanese reader (`$1,000.00`, still Japanese digit-grouping habits, but the dollar sign and two decimals belong to the currency, not the locale). Locale governs *how the number looks*; currency code governs *what the number means and how many decimal places are correct*. Conflating them is the single most common bug in this space.

The engineering answer to all three is CLDR — the **Unicode Common Locale Data Repository**, the same data source that defines the plural categories from rung 4. CLDR is a giant, continuously maintained dataset that answers "how does locale X format a date/number/currency" so that no application developer has to hand-maintain that knowledge. You don't consume CLDR directly; you consume it through a library that wraps it. In JavaScript that's the built-in `Intl` object (`Intl.DateTimeFormat`, `Intl.NumberFormat`); most other ecosystems have an equivalent (ICU4J for Java, ICU4C/related bindings elsewhere, `babel` in Python, etc.).

The architectural principle underneath all of this:

- **Store** the canonical machine value — an ISO 8601 timestamp/date string, or a numeric type with an explicit unit (a number of minor currency units, or a decimal with an explicit currency code attached). Never store a pre-formatted string as your source of truth.
- **Format** only at the presentation edge, using the CLDR-backed library, fed by (a) the value, (b) the target locale, and (c) for currency, the currency code.
- **Never** hand-roll separators, hand-roll month names, or hand-roll currency symbols. If you're writing a `switch` statement on locale to decide whether to put a comma or a period, you have re-implemented a worse, incomplete copy of CLDR and it will drift out of date and miss locales you didn't think to test.

This is the same "capability vs content" split from rung 1, applied to numbers: your code builds the *capability* to format for any locale (by delegating to `Intl`), and the *locale itself* supplies which convention wins at render time.

```mermaid
flowchart TD
    A[Raw value created] --> B{What is it?}
    B -->|Date/time| C["Store as ISO 8601 UTC instant\ne.g. 2026-07-14T18:30:00Z"]
    B -->|Number| D["Store as plain number\ne.g. 1234.5"]
    B -->|Money| E["Store minor units + ISO 4217 code\ne.g. 123456, 'JPY'"]
    C --> F[Render time: pick viewer locale]
    D --> F
    E --> F
    F --> G["Intl.DateTimeFormat(locale).format(value)"]
    F --> H["Intl.NumberFormat(locale).format(value)"]
    F --> I["Intl.NumberFormat(locale, {style:'currency', currency}).format(value)"]
    G --> J[Locale-correct output string]
    H --> J
    I --> J
```
**One canonical value, many correct-looking outputs — formatting is a pure function of (value, locale) applied only at render time.**

> **Common misconception:** "I'll just detect the user's country and hard-code the right format for that country." Locale is not country, and users move, travel, and use multi-lingual devices (rung 1 covered this). A French-speaking user with their OS set to `fr-CA` browsing from a Tokyo hotel wifi should see French-Canadian number formatting, not Japanese formatting inferred from IP geolocation. Read the *locale* — from the `Accept-Language` header, an explicit user preference, or the platform's locale API — not the network location.

> **Common misconception:** "Currency formatting is just number formatting with a `$` glued on the front." The symbol's position, the decimal-place count, and even whether the currency code or the symbol is shown at all are locale-dependent even for the *same* currency. USD shown to a US reader is `$1,234.56`; USD shown to a German reader is often `1.234,56 $`. The currency doesn't move — the locale changes how it's dressed.

## The workflow (copy this)

1. **Decide the canonical storage shape before you write any formatting code.**
   - Dates/times: ISO 8601, stored as a UTC instant if it represents a moment in time (ties into rung 7 on timezones), or as a plain `YYYY-MM-DD` if it represents a date with no time component (a birthday, a deadline that's genuinely date-only).
   - Plain numbers: a numeric type, no separators, no symbols, decimal point only (this is a machine format, not a display format — never locale-sensitive at rest).
   - Money: never a float. Store an integer count of minor units (cents) alongside an ISO 4217 currency code (`"USD"`, `"JPY"`, `"EUR"`), or a fixed-point/decimal type designed for money if your stack has one. Two fields, always together — an amount without a currency code is meaningless, and a currency code without knowing the minor-unit convention (JPY has none; most have two; a few have three) will silently misplace a decimal point.
2. **Never format at write time.** If you're tempted to format a date "just to save it looking nice," stop — that's the concatenation anti-pattern's numeric twin. The formatted string is disposable output, regenerated on every render.
3. **At render time, get the viewer's locale from a real signal**: browser/OS locale API, `Accept-Language` header (parsed properly, taking quality values into account), or an explicit stored user preference — in that order of precedence, typically with explicit preference winning if set.
4. **Call the CLDR-backed formatter with the value, the locale, and (for money) the currency code together.** Don't split the job — don't manually prepend a symbol you looked up in a table while calling `Intl.NumberFormat` for the digit grouping. Let one call own the whole formatted string.
5. **Test with a non-default locale early**, the same way pseudo-localization forces UI bugs to surface (previewed here, covered fully in rung 10). Format a large four-digit number and a currency value in at least one locale that uses `,` for decimals and one that uses non-Latin digit systems if your product supports them, and eyeball the output — don't just trust that the API call "worked" because it didn't throw.
6. **Never build a date or currency string by hand for anything the user sees.** If a teammate writes `` `${month}/${day}/${year}` `` or `` `$${amount.toFixed(2)}` `` anywhere in UI-facing code, that's the same category of bug as the concatenated-sentence anti-pattern — it happens to work for one locale and silently misrenders for every other one.

```mermaid
flowchart TD
    Start([Value needs to be shown to a user]) --> Q1{Is it a date,\nplain number,\nor money?}
    Q1 -->|Date| D1[Intl.DateTimeFormat viewer_locale]
    Q1 -->|Plain number| D2[Intl.NumberFormat viewer_locale]
    Q1 -->|Money| D3{Do you have\nboth amount AND\ncurrency code?}
    D3 -->|No| Fix[Stop: fetch/attach\nthe currency code first]
    D3 -->|Yes| D4["Intl.NumberFormat(locale, {style:'currency', currency: code})"]
    D1 --> Out([Render formatted string])
    D2 --> Out
    D4 --> Out
    Fix --> D3
```
**Money is never formattable from the amount alone — the currency code is a required input, not an afterthought.**

## Produce the artifact

Build a small, concrete formatting utility — this is the artifact for this lesson, and it's the piece of code most teams actually end up with in production.

**Scenario:** an e-commerce order summary needs to show an order date and a line-item price to users in different locales. The canonical data coming back from the API looks like this:

```json
{
  "orderDate": "2026-07-14T18:30:00Z",
  "lineItem": {
    "amountMinorUnits": 129900,
    "currency": "JPY"
  }
}
```

Note: `129900` minor units of JPY is *not* ¥1,299.00 — JPY has zero minor units in practice, so this is ¥129,900. This is exactly the kind of bug that a naive `amount / 100` assumption produces; the minor-unit count is a property of the currency, and `Intl.NumberFormat`'s currency formatter already knows it, which is one more reason to let the library own this rather than hand-rolling it.

```javascript
// formatting.js — the only place in the app allowed to touch date/number display

function formatOrderDate(isoInstant, locale) {
  const date = new Date(isoInstant);
  return new Intl.DateTimeFormat(locale, {
    year: "numeric",
    month: "long",
    day: "numeric",
  }).format(date);
}

function formatMoney(amountMinorUnits, currencyCode, locale) {
  // Intl derives the correct minor-unit divisor from the currency code itself —
  // do not hard-code "divide by 100" anywhere.
  const majorUnits = amountMinorUnits / minorUnitDivisor(currencyCode);
  return new Intl.NumberFormat(locale, {
    style: "currency",
    currency: currencyCode,
  }).format(majorUnits);
}

function minorUnitDivisor(currencyCode) {
  // Ask Intl what it would print for 1 unit's worth of minor-unit precision,
  // or maintain via Intl.NumberFormat(...).resolvedOptions().maximumFractionDigits
  const digits = new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: currencyCode,
  }).resolvedOptions().maximumFractionDigits;
  return 10 ** digits;
}
```

Rendered for three viewers looking at the *same stored record*, no branching logic in the app beyond passing the locale through:

| Viewer locale | `formatOrderDate` output | `formatMoney` output |
|---|---|---|
| `en-US` | July 14, 2026 | ¥129,900 |
| `de-DE` | 14. Juli 2026 | 129.900 ¥ |
| `ja-JP` | 2026年7月14日 | ¥129,900 |

Same two stored fields, three correct renderings, zero locale-specific code in the application beyond "pass the locale string through." That's the artifact: one storage shape, one formatting call site, formatting delegated entirely to the CLDR-backed library.

## Pitfalls

- **Storing the formatted string instead of the canonical value.** Once `"03/04/2026"` is in the database with no indication of which convention produced it, it's ambiguous forever — you cannot safely reformat it for another locale because you don't know if it means March 4 or April 3.
- **Using a float for money.** Floating-point binary representation cannot exactly represent most decimal fractions, so repeated arithmetic on float currency values accumulates rounding error. Use integer minor units or a proper decimal/fixed-point type.
- **Hard-coding "divide by 100."** Not every currency has two minor-unit digits — JPY has zero, and a handful of currencies have three. Derive the divisor from the currency code, don't assume.
- **Conflating locale and currency.** The locale controls *how digits are grouped and where the symbol sits*; the currency code controls *what the symbol/code is and how many decimals are correct*. They're independent inputs to the same formatting call — never infer one from the other (don't assume a `de-DE` locale means the amount is in EUR).
- **Deriving locale from IP geolocation or server timezone.** Neither is the user's actual language/formatting preference. Use a real locale signal (browser/OS setting, `Accept-Language`, explicit user preference).
- **Parsing dates with locale-naive string splitting.** Given `"03/04/2026"`, `split("/")` tells you nothing about which field is the month. If you must parse a display-formatted date (avoid this if at all possible), you need to know the locale it was formatted in, or better, receive/require ISO 8601 at every system boundary instead.
- **Trusting that "it renders without an error" means it's correct.** `Intl.NumberFormat("xx-XX", {...})` for a malformed or unsupported locale tag will often silently fall back rather than throw, and a fallback locale can produce plausible-looking but wrong output. Actually read the rendered string during testing, in more than one locale.
- **Formatting on the backend and shipping a formatted string to the frontend.** This forces the backend to know the viewer's locale (often it doesn't, or only weakly does via headers) and prevents the client from reformatting on locale change (e.g., a user switching language mid-session). Prefer shipping the canonical value and formatting client-side, unless there's a specific reason (e.g., server-rendered SEO pages) to do otherwise — and even then, pass the locale through explicitly rather than guessing.

## Terms used

- **CLDR (Common Locale Data Repository):** Unicode's dataset of locale-specific formatting rules — date patterns, number separators, currency symbols and placement, plural rules (rung 4), and more. The authoritative source almost every i18n library wraps rather than reimplements.
- **`Intl`:** The built-in JavaScript API (`Intl.DateTimeFormat`, `Intl.NumberFormat`, etc.) that wraps CLDR data to produce locale-correct formatted strings without a third-party library. Other languages/runtimes have their own CLDR-backed equivalents.
- **ISO 8601:** The international standard for representing dates and times unambiguously as text (e.g., `2026-07-14T18:30:00Z`), independent of any locale's display convention. The correct format for canonical storage and machine-to-machine exchange.
- **ISO 4217:** The international standard three-letter currency code system (`USD`, `JPY`, `EUR`). Always store this alongside any monetary amount.
- **Minor units:** The smallest denomination of a currency for accounting purposes (cents for USD, and notably *none* for JPY). The divisor between a currency's "major" display unit and its stored integer amount.
- **Locale negotiation:** Determining which locale to actually use for a given user/request, typically from an ordered list of preferences (browser setting, `Accept-Language`, saved preference) rather than a single hard-coded guess. Covered more fully in rung 9.

## Going deeper

- Read the actual output of `Intl.NumberFormat(locale, {style: 'currency', currency: 'JPY'}).resolvedOptions()` in a browser console for a handful of locales — seeing the `maximumFractionDigits` field change per currency (not per locale) makes the locale/currency split concrete.
- Look at how your money type is modeled in your own codebase or ORM right now — if it's a float or decimal without an attached currency code stored alongside it, that's a latent bug waiting for a non-USD customer.
- CLDR itself is publicly browsable; skimming the raw date-pattern or number-pattern data for a few contrasting locales (e.g., `en-US`, `de-DE`, `ar-EG`) is a fast way to internalize just how much varies that code should never hard-code.
- This lesson deliberately stayed inside "what day/number is displayed," treating instants as already-correct UTC values. The separate question of *which day it is right now for this viewer* — DST, odd UTC offsets, and timezone conversion — is rung 7, Timezone-Correct Time Display.

## Check yourself

1. Why is storing a pre-formatted date string like `"03/04/2026"` a problem, even if it displayed correctly for the user who created it?
2. What two pieces of information does a monetary amount require to be formattable, and why is one insufficient without the other?
3. Why shouldn't you hard-code "amounts are in cents, divide by 100" as a universal rule for currency display?
4. What's wrong with inferring a user's locale from their IP address or server timezone?
5. Explain, in your own words, the difference between what "locale" controls and what "currency code" controls in a formatted price string.

<details>
<summary>Answers</summary>

1. The format is ambiguous without knowing which convention produced it (month-first vs day-first). Once stored, you can't safely reformat it for a different locale because you can't determine whether it means March 4 or April 3 — the information about which convention was used wasn't preserved.
2. The numeric amount and the ISO 4217 currency code. The amount alone doesn't tell you what currency it's in, and the currency code alone tells you the minor-unit convention and symbol but not the value — both are required inputs to a correct formatting call.
3. Not all currencies use two minor-unit digits — JPY effectively uses zero, and some currencies use three. Hard-coding a divide-by-100 misplaces the decimal point for those currencies. The minor-unit count should be derived from the currency code (e.g., via the CLDR-backed library), not assumed.
4. IP address and server timezone reflect network location or server location, not the user's actual language/formatting preference — a traveling user or one on VPN/hotel wifi would get formatting for the wrong place. Locale should come from a real preference signal: OS/browser setting, `Accept-Language`, or an explicit stored user choice.
5. Locale controls *how* the number looks — digit grouping, decimal separator, symbol position/spacing. Currency code controls *what* the number means — which symbol/code is shown and how many decimal places are correct for that currency. They're independent axes; the same currency can be displayed differently across locales, and the same locale can display different currencies.

</details>

## TL;DR

- Store canonical, unambiguous machine values — ISO 8601 for dates/times, integer minor units + ISO 4217 code for money — never a pre-formatted display string.
- Format only at render time, using a CLDR-backed library (`Intl` in JavaScript, or your platform's equivalent) — never hand-roll separators, month names, or currency symbols.
- Locale and currency are independent inputs: locale governs *how* a number looks, currency code governs *what* it means and how many decimals are correct.
- Never hard-code "divide by 100" for money — derive the minor-unit divisor from the currency code.
- Get the viewer's locale from a real signal (OS/browser setting, `Accept-Language`, explicit preference) — never from IP geolocation or server timezone.
- Money should never be a float; use integer minor units or a proper decimal type, paired with its currency code.
- One stored record, formatted correctly for many viewers, with zero locale-specific branching in application code — that's the architectural payoff.
- Test formatting output in more than one locale; a formatter call that doesn't throw is not proof it's correct.
