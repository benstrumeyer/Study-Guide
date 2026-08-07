# Templating and Localization
> A template is a contract between your data and your reader's eyes — keep content and data apart, ship plain-text next to HTML, and localize the formatting, not just the words.

**Tier:** 5/10 - Templating and Localization | **Lesson handle:** `templating-and-localization`

## Intuition

You've traced a notification from event to delivery provider (Lesson 4). Somewhere in that pipeline, a template turned `{user, order, amount}` into "Hi Sarah, your order #4471 for $89.20 has shipped." That sentence looks trivial. It is not.

Think of a template the way you'd think of a form letter at a government office. The form has blanks — name, date, amount — and fixed text around the blanks. The clerk who filled it out didn't write new prose for every citizen; they filled in fields. Two things make that form letter work: the blanks are unambiguous (the clerk always knows what goes where), and the fixed text is written once, reviewed once, and trusted every time it's reused.

A notification template is that form letter, except the "clerk" is code running thousands of times a second across dozens of languages, timezones, and number formats, with zero human proofreading pass before it hits an inbox. Every assumption you don't make explicit — "amounts always have two decimal places," "names always fit on one line," "this reads left-to-right" — becomes a bug the moment it's wrong, and by the time it's wrong it's already in front of a customer.

The discipline in this lesson is: separate what varies (data) from what's fixed (content), and separate what's universal (the underlying value, like a timestamp or a currency amount) from what's local (how that value is displayed to a specific human). Get that separation right and translation, formatting, and A/B testing on copy become configuration changes. Get it wrong and every new locale, every currency, every copy edit is a code deploy — or worse, a silent mistranslation nobody catches until a user complains.

## What's actually happening

### Content vs. data: the separation that matters most

A template has two kinds of content mixed together, and conflating them is the root of almost every templating bug:

1. **Structure and copy** — the words, the layout, the conditional logic ("show this block only if there's a discount"). This is authored by a human (often not an engineer — a marketer, a support lead, a PM) and should be editable without a code deploy.
2. **Data** — the actual values for *this* notification: this user's name, this order's total, this timestamp. This comes from your event payload and should never be hand-typed into the template.

The failure mode when these blur together is string concatenation: `"Hi " + user.name + ", your order for $" + order.total + " has shipped."` This looks fine until `user.name` is null, `order.total` is `89.2` instead of `"89.20"`, or a translator needs to reorder the sentence because the target language puts the amount before the verb. Concatenated strings can't be safely translated — a translator working on "Hi " and ", your order for $" as separate fragments has no idea they're two halves of one sentence, and many languages need to reorder clauses that English keeps fixed.

The fix is a template *engine* (Handlebars, Jinja, MJML+Handlebars, react-email, or your ESP's own template language) that takes a **template string plus a data object** and never lets raw data flow in as trusted markup:

```
Subject: Your order {{order.id}} has shipped
Body: Hi {{user.firstName}}, your order for {{order.total | currency(user.locale)}} has shipped.
Tracking: {{order.trackingUrl}}
```

The template owns wording and structure. The data object owns values. The engine's job is substitution plus escaping — and escaping is not optional. If `user.firstName` is attacker- or user-controlled (a display name someone set to `<script>...`), an engine that doesn't HTML-escape by default turns your welcome email into a stored XSS vector rendered in every recipient's mail client. Use an engine with auto-escaping on, and treat any "raw/unescaped" helper as a loaded gun you reach for only for content you've already sanitized (like a pre-rendered HTML block from a CMS).

### Two renders per message: HTML and plain-text

Every transactional or marketing email needs **two bodies**: an HTML version and a plain-text version, sent together in a `multipart/alternative` MIME message. The recipient's client picks one to display — plain-text if HTML is disabled or unsupported, HTML otherwise.

This isn't a nice-to-have:

- **Deliverability**: mail filters use HTML-to-text ratio as a spam signal. An HTML-only email with no plain-text alternative looks more like spam to Gmail's and Outlook's filters than one that ships both.
- **Accessibility**: screen readers and text-based clients degrade gracefully to plain-text.
- **Robustness**: HTML rendering can break (a malformed template, a missing image, an email client that strips `<style>` blocks). Plain-text is a floor that (almost) never fails to render legible content.

The trap is generating plain-text by mechanically stripping HTML tags from the rendered HTML. That produces garbage — nav bars become word soup, `alt` text vanishes, layout tables leave stray whitespace. The correct approach is to author plain-text as its **own template**, sharing the same data object as the HTML template but with independent wording and layout:

```
HTML template:  <h1>Order Shipped</h1><p>Hi {{user.firstName}}, ...</p>
                <a href="{{order.trackingUrl}}">Track your package</a>

Text template:  ORDER SHIPPED
                Hi {{user.firstName}}, ...
                Track your package: {{order.trackingUrl}}
```

Some teams generate a *reasonable-quality* plain-text draft from a structured intermediate representation (not raw HTML) and hand-edit it — that's fine. The rule isn't "never automate," it's "never ship raw-tag-stripped output as your plain-text alternative."

### Localization is not translation

"Localize the copy" is the easy 20% of the problem. The hard 80% is that most of what makes a notification feel foreign isn't the words — it's the *shape* of the data around the words. Four categories, none of which a translator fixes by translating strings:

**Dates and times.** `3/4/2026` means March 4th in the US and April 3rd almost everywhere else. `2:00 PM` means nothing to a user who reads 24-hour time. "3 days ago" needs pluralization and pattern rules a native English speaker glosses over — many languages don't have a single plural form, they have several (a "few" form, a "many" form). Never hand-format a date with string concatenation; use a locale-aware date/time library (`Intl.DateTimeFormat` in JS, `Intl` equivalents in other runtimes, or your ESP's locale helpers) and always resolve to the **recipient's** timezone, not the server's or the sender's.

**Numbers and currency.** `1,234.56` in the US is `1.234,56` in Germany and `1 234,56` in France — same value, different decimal and thousands separators. Currency symbol placement varies (`$10.00` vs `10,00 €`), and some currencies have zero decimal places (Japanese yen) while others round to weird denominations. Use `Intl.NumberFormat` (or equivalent) with the recipient's locale and the transaction's actual currency — never assume USD, never hardcode `$`.

**Pluralization.** English has two plural forms (1 item / 2 items). Many languages have more — Polish and Russian have distinct forms for "one," "a few," and "many" counts, each with different grammar. A template that does `count + (count === 1 ? " item" : " items")` is an English-only hack. Real localization uses ICU MessageFormat plural rules (`{count, plural, one {# item} few {# items} many {# items} other {# items}}`), which most template engines and translation platforms support natively — the plural category names and counts are looked up per-locale by the library, not hardcoded by you.

**Text direction and layout.** Arabic and Hebrew are right-to-left (RTL). An HTML email template built LTR-only will misrender for RTL locales — buttons on the wrong side, icons pointing the wrong way, text alignment flipped. If you support RTL locales at all, your HTML template needs a `dir="rtl"` variant (or CSS logical properties that flip automatically) — this is a structural template concern, not a translation-string concern, and it's easy to miss because it never shows up in an English-only test send.

> **Common misconception:** "Localization means running our English strings through a translation API/service and swapping them in." Translating the words is necessary but not sufficient. If dates, numbers, plurals, and currency aren't locale-aware, a "localized" email still reads as broken or foreign to the recipient — often *more* jarring than an untranslated one, because a wrong date format looks like a bug, not a language.

### Where locale comes from

The recipient's locale (language + region, e.g., `pt-BR`, `en-GB`) and timezone are **user attributes**, not request attributes — store them on the user profile (from signup preference, browser `Accept-Language` at signup, or explicit account settings), and pass them into every template render as part of the data object. Don't infer locale from the sending server's environment, and don't assume the account owner's browser locale at request time reflects the notification's *recipient* — for multi-recipient notifications (a shared invoice, a team alert) each recipient may need their own localized render.

### Assembling the render: template + data + locale -> two bodies

```mermaid
flowchart TD
    A[Event + data payload] --> B{Look up template by<br/>notification type}
    B --> C[Resolve recipient locale<br/>+ timezone from user profile]
    C --> D[Format locale-sensitive values:<br/>dates, numbers, currency, plurals]
    D --> E[Render HTML template]
    D --> F[Render plain-text template]
    E --> G[Assemble multipart/alternative message]
    F --> G
    G --> H[Hand off to delivery provider]
```
**Takeaway: locale-sensitive formatting happens once, before either body renders, so HTML and text never disagree on what a date or amount says.**

Note the ordering: formatting (step D) happens *before* the two renders branch, not inside each template independently. If the HTML template and the text template each independently call a date formatter, you risk them drifting — one gets updated to fix a bug, the other doesn't, and now your HTML and plain-text versions disagree on the delivery date. Format once into a locale-ready data object, then feed that same object to both templates.

## The workflow (copy this)

1. **Separate template from data at the source.** Store templates (subject, HTML body, text body) versioned in your codebase or a template-management system — never inline-constructed strings in application code that also handles business logic.
2. **Define the data contract per notification type.** For "order shipped," the contract might be `{user: {firstName, locale, timezone}, order: {id, total, currency, trackingUrl, shippedAt}}`. Document required vs. optional fields; a template render with a missing required field should fail loudly in a preview/test environment, not silently omit content in production.
3. **Choose a template engine with auto-escaping on by default.** Confirm raw/unescaped-output helpers are opt-in and used only for pre-sanitized content.
4. **Author HTML and plain-text as sibling templates sharing one data contract**, not as one generated from the other via tag-stripping.
5. **Route every locale-sensitive value through a locale-aware formatter** (`Intl.DateTimeFormat`, `Intl.NumberFormat`, ICU MessageFormat plurals) keyed to the *recipient's* locale, timezone, and the transaction's actual currency — resolved once, upstream of both template renders.
6. **Store locale and timezone as user profile attributes**, populated at signup or from account settings, and pass them explicitly into every render call.
7. **Preview and test in at least one RTL locale and one high-plural-complexity locale** (e.g., Polish or Arabic) before considering localization done — an English-plus-Spanish test suite will not catch plural or direction bugs.
8. **Send as `multipart/alternative`** with HTML and plain-text parts together, and verify the plain-text part is genuinely readable on its own (open it without HTML rendering and read it as a human would).

## Produce the artifact

Sketch (or write, if you have a codebase handy) a template + data contract for one notification type from your own product — "password reset," "invoice paid," "comment reply," anything with at least one date, one number, and one pluralized count. Produce:

1. The **data contract** (a small schema/object shape) — what fields, and which are required.
2. The **HTML template** and **plain-text template**, sharing that data contract, with locale-sensitive fields marked (e.g., `{{order.shippedAt | localDate}}`, `{{count, plural, ...}}`) rather than pre-formatted strings.
3. A one-paragraph note on where `locale` and `timezone` come from for this notification's recipient, and what happens if they're missing (a sane default — but name it explicitly; don't let it be undefined behavior).

This is the artifact a real team would put in a PR description or design doc before building the sender — it forces the content/data separation and the locale-source question into the open before code gets written.

## Pitfalls

- **String concatenation instead of templating.** Once wording and data are joined with `+`, you can't translate the sentence structure, and every edit risks touching code owned by engineers instead of copy owned by whoever writes the messaging.
- **Generating plain-text by stripping HTML tags.** Produces broken, unreadable output and increases the odds you ship a version nobody proofread.
- **Unescaped interpolation of user-controlled data.** A display name or free-text field rendered raw into HTML email is a stored XSS vector, not just a formatting bug.
- **Hardcoding date/number formats.** `MM/DD/YYYY` and `$` symbols baked into template strings silently break for every non-US recipient; they don't error, they just read wrong.
- **Formatting dates in the server's timezone.** "Your delivery arrives at 3 PM" is meaningless — or wrong — if it's 3 PM UTC and the recipient is in Tokyo.
- **English-only pluralization logic** (`count === 1 ? "item" : "items"`) that can't express the plural categories other languages need.
- **Treating locale as a request-time guess** (Accept-Language header on this particular API call) instead of a stored user preference, especially for async notifications where there's no "current request" from the recipient at send time.
- **Testing localization only in languages structurally similar to English** (French, Spanish) and never in an RTL or high-plural-complexity locale, so direction and plural bugs ship unnoticed.
- **Letting the HTML and text templates format the same value independently**, risking drift if one is updated and the other isn't.
- **No fallback for missing locale/timezone.** If a user record predates locale being collected, know what default applies (and log it) rather than crashing or rendering `undefined`.

## Terms used

- **Template engine** — software that merges a template (structure + copy with placeholders) and a data object into final output; e.g., Handlebars, Jinja2, MJML+Handlebars, react-email.
- **Auto-escaping** — a template engine's default behavior of HTML-encoding interpolated values so they render as text, not markup, preventing injection.
- **`multipart/alternative`** — a MIME message structure carrying multiple representations of the same content (HTML and plain-text) so the recipient's client picks the best one it can render.
- **Locale** — a language-plus-region identifier (e.g., `en-US`, `pt-BR`) that determines translation, formatting conventions, and pluralization rules.
- **`Intl.DateTimeFormat` / `Intl.NumberFormat`** — JavaScript's built-in locale-aware formatters for dates and numbers respectively (most languages/runtimes have an equivalent, often backed by the same ICU data).
- **ICU MessageFormat** — a standardized syntax (from the International Components for Unicode project) for expressing pluralization, gender, and select-based branching in translatable strings.
- **RTL (right-to-left)** — text direction used by languages like Arabic and Hebrew, requiring layout mirroring, not just translated text.
- **CSS logical properties** — CSS properties (e.g., `margin-inline-start` instead of `margin-left`) that automatically flip for RTL layouts instead of requiring a separate stylesheet.
- **Data contract** — the documented shape of the data object a template expects, including which fields are required.

## Going deeper

- Read your chosen template engine's escaping documentation closely enough to know exactly which helper, filter, or syntax opts *out* of auto-escaping — and grep your codebase for it.
- Look up ICU MessageFormat's plural categories (`zero`, `one`, `two`, `few`, `many`, `other`) and which languages use which subset — you don't need to memorize them, just know they exist and that hardcoded `count === 1` logic can't express them.
- If your product ships HTML email, look into MJML or a similar email-specific templating layer — raw hand-written HTML email is notoriously fragile across mail clients (Outlook's rendering engine in particular diverges from browser rendering), and a framework built for email absorbs a lot of that pain.
- Skim CAN-SPAM's requirements around physical address and unsubscribe visibility in the *template itself* — this lesson covers structure, but every marketing template also carries compliance content, which the next lesson (Preferences and Consent) covers in depth.

## Check yourself

1. Why does string concatenation of copy and data break translation, beyond just being "messy code"?
2. Name three things "localization" changes beyond word translation, and give a concrete example of each going wrong if ignored.
3. Why should plain-text be authored as its own template rather than generated by stripping tags from the HTML version?
4. Where should a notification's recipient locale and timezone come from, and why is inferring them from the current request often wrong?
5. What's the security risk of a template engine that doesn't auto-escape interpolated data, and give a realistic example of user data that could trigger it?

<details><summary>Answers</summary>

1. Concatenated fragments ("Hi " + name + ", your order...") give a translator disconnected pieces with no sentence-level context, and many languages need to reorder clauses that English keeps in fixed positions — you can't reorder fragments that are glued together in code.
2. Dates/times (timezone and format, e.g., MM/DD vs DD/MM misread as the wrong date), numbers/currency (decimal/thousands separators and symbol placement, e.g., "1.234,56" misread as ~1.2 by a US reader), and pluralization (languages with more than two plural forms breaking under English-only `count === 1` logic) — RTL/direction is a fourth valid answer (layout mirroring for Arabic/Hebrew).
3. Tag-stripping produces unreadable garbage (nav soup, missing alt text, stray whitespace from layout markup) because HTML structure doesn't map cleanly to readable plain-text; authoring it separately from the same data contract lets it be deliberately worded and laid out for a text-only reader.
4. From the recipient's stored user profile (set at signup or account settings), not the current request — because async notifications often have no "current request" from the recipient, and for multi-recipient notifications each person may need their own locale/timezone.
5. Without auto-escaping, interpolated data (like a user's self-set display name containing `<script>` or other markup) renders as live HTML/script in the recipient's mail client — a stored XSS vector delivered via email rather than a web page.

</details>

## TL;DR

- Separate **content** (structure/copy, human-editable) from **data** (values from the event payload) — never concatenate strings; use a template engine with auto-escaping on.
- Ship **HTML and plain-text as sibling templates** sharing one data contract, sent together as `multipart/alternative` — never generate plain-text by stripping HTML tags.
- Localization means formatting **dates, numbers, currency, and plurals** for the recipient's locale — translating words is necessary but nowhere near sufficient.
- Use locale-aware formatters (`Intl.DateTimeFormat`, `Intl.NumberFormat`, ICU MessageFormat plurals) and resolve them **once, upstream**, before HTML and text renders branch, so the two bodies never disagree.
- **RTL languages** need layout, not just text, to flip — test this explicitly, it won't show up in an English-only preview.
- Locale and timezone are **stored user attributes**, resolved per-recipient, never inferred from the current request or the sending server's environment.
- Unescaped interpolation of user-controlled data (like a display name) is a real XSS risk in HTML email — auto-escaping is not optional.
- Test localization in at least one RTL locale and one complex-plural locale, not just languages structurally similar to English.
