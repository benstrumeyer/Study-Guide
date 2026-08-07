# Externalizing Strings — Message Catalogs & Extraction
> Every user-visible string leaves the source code and lives in a catalog, keyed by a stable ID, looked up at runtime by locale.

**Tier:** 2/10 - Message Catalogs & Extraction | **Lesson handle:** `message-catalogs-and-extraction`

## Intuition

Imagine your codebase is a restaurant, and every string you print to the screen is something a server says to a customer. Right now, the servers are improvising: "Your table is ready" is hardcoded into the greeting script, "Add to cart" is welded into the button component, "3 items in your order" is stitched together in a function nobody remembers writing. If you hired a French-speaking server tomorrow, they'd have nothing to work from — the words the customer hears are fused to the logic of when to say them.

A message catalog is the fix: you write down every single thing your app says, once, in a book — one book per language — and you give each line a name instead of embedding the words in the code. The code no longer says `"Your table is ready"`. It says "say line `table.ready`, whatever the current book has for it." Swap the book, swap the language, and nothing else about the app changes.

This lesson is about building that book and proving it's complete. Not translating it yet — that's Lesson 9's supply chain. Not handling the fact that "3 items" needs different grammar in Polish — that's Lesson 4's plurals. Just: get every string out of the source, into a catalog, keyed by something durable, loaded by locale at runtime, with tooling that catches you if you slip back into old habits.

## What's actually happening

Three separate things have to be true simultaneously for i18n to work, and it's worth naming them because teams routinely nail one and miss the other two.

**1. Strings must not live in source code.** A string embedded in a `.tsx` or `.py` file is invisible to translators, invisible to any pipeline, and requires a code deploy to change even in the *original* language. The fix is a **catalog** — typically JSON, YAML, `.po`/`.pot` (gettext), ICU-flavored `.properties`, or ARB files — one file (or set of files) per locale, sitting outside the compiled logic.

**2. Every string needs a stable key.** This is the part people get wrong first. The key is not the English text. It is an identifier that never changes even when the English wording does. `"Welcome back!"` is a bad key — the day a copywriter changes it to `"Good to see you again!"`, every translation silently breaks or falls back to English, because the key *was* the string. `home.welcome_message` is a good key — it names the *slot*, not the *content*. Translators translate against the key + the English source value + context; the key itself is contract, not prose.

There are two dominant key philosophies and it matters which one your team commits to:

- **Semantic keys** (`checkout.submit_button`, `error.invalid_email`) — describe *where* and *what*. Self-documenting, but two unrelated UI spots that happen to need the same English word ("Close") get two different keys, because they might need different words in another language (closing a modal vs. closing an account). This is correct, not duplication — collapsing them is the "reuse trap" covered below.
- **Content-hash keys** (gettext's default: the key *is* the source English string, e.g., `msgid "Save changes"`) — zero key-naming bikeshedding, and tooling can auto-detect "this English string already exists, reuse its translations." But rewording the English breaks the link to existing translations (a new msgid means retranslation), and two unrelated "Save" buttons collide into one entry unless you add msgctxt (a context qualifier).

Neither is "correct" — gettext-family ecosystems (Python, PHP, many CLI tools) default to content-hash keys with msgctxt for disambiguation; most modern web stacks (react-intl, i18next, vue-i18n, Fluent) default to semantic keys with a namespace hierarchy. What matters is picking one and applying it consistently, because mixing philosophies inside one catalog produces exactly the collisions both systems were designed to avoid.

**3. Lookup must happen at runtime, keyed by locale.** The code calls something like `t('home.welcome_message')`, and a runtime library resolves that key against whichever locale's catalog is currently active — decided by user preference, `Accept-Language`, URL segment, or account setting. This is the machinery that makes "one codebase, many languages" possible without branching logic (`if (locale === 'fr') ...`) anywhere in application code. The lookup function (commonly called `t()`, `i18n.t()`, `gettext()`, or `formatMessage()`) is the *only* place a raw string should ever reach the screen.

**4. Extraction tooling closes the loop.** Writing catalog entries by hand and hoping developers remember to use `t()` instead of a literal string does not scale past a few screens. Extraction tools scan source code, find every call to the translation function, and mechanically build (or update) the catalog's source-locale file from what they find. Crucially, this also means extraction can find what *isn't* wrapped — a hardcoded string sitting outside any `t()` call is invisible to the extractor, which is precisely why a *second* tool (a lint rule, not the extractor) is needed to catch those. Extraction proves the catalog is in sync with the code; linting proves nothing was left out of the catalog in the first place. Confusing these two jobs is a common gap — covered in Pitfalls.

Here's the flow end to end:

```mermaid
flowchart TD
    A[Developer writes UI code] --> B{New user-visible string?}
    B -->|Yes| C["Wrap it: t('namespace.key')"]
    B -->|No, reused string| D["Reference existing key"]
    C --> E[Run extraction tool]
    D --> E
    E --> F[Source catalog updated<br/>en.json / messages.pot]
    F --> G[Lint: hardcoded-string check]
    G -->|Fails: raw string found outside t| B
    G -->|Passes| H[Catalog sent downstream<br/>to translators — Lesson 9]
    H --> I[Locale catalogs: fr.json, ja.json, ...]
    I --> J["Runtime: t(key) resolves<br/>against active locale's catalog"]
    J --> K[Rendered UI in user's language]
```
**Takeaway: extraction keeps the catalog in sync with code; linting catches what never got wrapped in the first place — they are two different safety nets, not one.**

## The workflow (copy this)

This is the concrete loop for taking a screen from hardcoded strings to a working catalog, using an i18next-style setup as the running example (the same shape applies to react-intl, Fluent, gettext, or vue-i18n — only the function names and file formats change).

1. **Pick your key convention before writing a single key.** Decide: semantic or content-hash. Decide the namespace shape (`feature.component.element`, or flat with dots, or nested JSON). Write this down somewhere a new engineer can find it — this decision is expensive to reverse once hundreds of keys exist.

2. **Set up the source-locale catalog and the runtime lookup.** One file per locale (`locales/en/common.json`), a library that loads the active locale's file and exposes `t(key)`. Confirm `t('home.welcome_message')` renders the English string end to end before touching any other locale.

3. **Sweep the codebase for literal user-visible strings.** Grep for quoted strings inside JSX/templates, button labels, alt text, aria-labels, placeholder text, error messages, toast/notification text, email templates, push notification bodies. Don't forget the "boring" categories: validation messages, empty-state copy, tooltips, page `<title>` tags, meta descriptions.

4. **Replace each one with a `t()` call and a catalog entry.** For each string: choose or confirm the key, add `"home.welcome_message": "Welcome back!"` to the source-locale JSON, replace the literal with `t('home.welcome_message')`. Leave a comment or a sibling `_comment` key when the string is ambiguous out of context ("Close" the door vs. "Close" the account) — translators will need this in Lesson 5 and 9, but the habit starts here.

5. **Run the extraction tool and diff it.** Tools like `i18next-parser`, `formatjs extract` (react-intl), or `xgettext` (gettext family) scan the source for `t()`/`formatMessage()`/`gettext()` calls and regenerate the source catalog. Run it, then `git diff` the catalog file — every new key you expect should appear; nothing should appear that you didn't intend (a sign of an accidental duplicate key or a copy-pasted `t()` call with the wrong argument).

6. **Run (or add) a hardcoded-string lint rule.** This is a separate, static-analysis pass — `eslint-plugin-i18next`'s `no-literal-string`, a custom ESLint rule, or a regex-based CI script — that flags any JSX text node or string literal in a "should be translated" position that is *not* wrapped in `t()`. This is what catches the string the extraction tool structurally cannot: one that was never wrapped at all.

7. **Verify runtime switching works with a second, even fake, locale.** Duplicate the source catalog to a throwaway locale, mangle every value (prefix with `[XX]`), switch the app's locale to it, and confirm every string on the screen changed. Anything that *didn't* change is a string that bypassed the catalog — go find it. (This is a lightweight preview of pseudo-localization, formalized in Lesson 10.)

8. **Commit the catalog alongside the code change.** The source-locale catalog is source code. It should be reviewed in the same PR as the feature that introduced the strings, not bolted on afterward.

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant Code as Source Code
    participant Extract as Extraction Tool
    participant Cat as Source Catalog (en.json)
    participant Lint as Lint / CI
    participant Runtime as t() at runtime

    Dev->>Code: Write t('cart.item_count')
    Dev->>Extract: Run extraction
    Extract->>Code: Scan for t()/formatMessage() calls
    Extract->>Cat: Add/update key + default value
    Dev->>Lint: Run hardcoded-string check
    Lint->>Code: Scan for raw string literals in UI
    Lint-->>Dev: Fail if any found outside t()
    Cat->>Runtime: Loaded at app start per locale
    Runtime-->>Dev: t('cart.item_count') resolves correctly
```
**Takeaway: extraction reads code to build the catalog; linting reads code to guard the catalog — run both, in that order, every time.**

## Produce the artifact

Take a small real screen from a project you have — or invent a 3-string login form if you don't — and produce these three files.

**1. `locales/en/login.json`** (source catalog, semantic keys):
```json
{
  "login.title": "Sign in to your account",
  "login.email_label": "Email address",
  "login.password_label": "Password",
  "login.submit_button": "Sign in",
  "login.error.invalid_credentials": "Incorrect email or password.",
  "login.forgot_password_link": "Forgot your password?"
}
```

**2. The component, with every literal replaced:**
```jsx
function LoginForm() {
  const { t } = useTranslation('login');
  return (
    <form>
      <h1>{t('login.title')}</h1>
      <label>{t('login.email_label')}</label>
      <input type="email" />
      <label>{t('login.password_label')}</label>
      <input type="password" />
      <button type="submit">{t('login.submit_button')}</button>
      <a href="/reset">{t('login.forgot_password_link')}</a>
    </form>
  );
}
```

**3. A one-page key-convention note** (the artifact a teammate would actually read):
- Key philosophy: semantic, `<screen>.<element>[.<state>]`
- File layout: one JSON file per screen per locale, under `locales/<locale>/<screen>.json`
- Extraction command and when it runs (pre-commit hook, or CI check)
- Lint rule name and what it flags
- Who owns adding new locale directories (this is scaffolding for Lesson 9, don't build the pipeline yet — just note the seam)

Run your extraction tool against the component and confirm the regenerated `login.json` matches what you hand-wrote — that agreement is the proof the loop closes.

## Pitfalls

- **Using the English string as the key with a semantic-key mindset.** If your team believes it's using semantic keys but actually keys off `"Sign in"`, you've silently adopted content-hash semantics without the tooling (msgctxt, fuzzy-matching) that makes that approach safe. Changing the button copy later breaks the translation link with no warning.

- **The reuse trap: collapsing two different meanings into one key because the English word matches.** "Close" for a modal and "Close" for a bank account are different keys even though the English text is identical today — languages that inflect by grammatical object (many do) will need different words, and you can't retrofit that once translators have translated one key used in two unrelated places.

- **Trusting the extraction tool as a completeness check.** Extraction only finds strings that are *already* wrapped in `t()`. A raw `<button>Submit</button>` is invisible to it — the tool has nothing to extract because there's no `t()` call to scan. This is why Step 6 (a separate lint pass) is not optional; conflating "I ran extraction" with "I found all the strings" is the single most common gap in real i18n rollouts.

- **Forgetting the "boring" string categories.** Validation errors, `alt` text, `aria-label`, `<title>`, meta descriptions, email subject lines, push notification bodies, CSV export headers, PDF templates, and log messages *shown to end users* (not developer logs) all count as user-visible strings. Teams typically catalog visible UI copy and miss these for months.

- **Baking pluralization or interpolation into the string before the catalog is even wired up.** Don't write `"item_count": "3 items"` — you'll cover ICU plural syntax properly in Lesson 4. For this lesson, it's fine (even correct) to leave a TODO or a placeholder-only string; don't reach for a ternary in code to fake it, since that's the exact anti-pattern Lesson 3 exists to kill.

- **Catalog sprawl with no namespace discipline.** One giant `en.json` with 2,000 flat keys becomes unmanageable and merge-conflict-prone. Split by screen or feature (`login.json`, `checkout.json`) early — restructuring 2,000 keys later is a miserable, error-prone migration.

> **Common misconception:** "If I wrapped every string in `t()`, my extraction tool guarantees I have full i18n coverage." Extraction guarantees the catalog matches what's wrapped — it says nothing about what was never wrapped at all. Coverage is proven by the lint rule (or pseudo-localization pass), not by extraction.

## Terms used

- **Message catalog** — the file or set of files, one per locale, holding every user-visible string keyed by ID.
- **Key** (or **message ID** / **msgid**) — the stable identifier used to look up a string, independent of its current wording.
- **Semantic key** — a key describing the string's location/purpose (`checkout.submit_button`) rather than its content.
- **Content-hash key** — a key that *is* the source-language string itself, as in gettext's `msgid`.
- **msgctxt** — gettext's context qualifier, used to disambiguate two entries that share the same msgid but mean different things.
- **Extraction (tooling)** — static analysis that scans source code for translation-function calls and generates/updates the source-locale catalog from them.
- **`t()` / `formatMessage()` / `gettext()`** — the runtime lookup function; the sole sanctioned path from a key to displayed text.
- **Source locale** — the locale (usually `en` or `en-US`) that developers author strings in directly; every other locale's catalog is derived from it downstream.
- **Namespace** — a grouping mechanism (by feature, screen, or file) that keeps a large catalog navigable and reduces merge conflicts.
- **Hardcoded-string lint rule** — a CI/lint check (distinct from extraction) that flags literal strings appearing outside a `t()` call.

## Going deeper

- **gettext manual** (GNU) — the original and still-dominant catalog format for C, Python, PHP; read the sections on `msgid`/`msgstr`/`msgctxt` to see the content-hash-key philosophy in its most mature form.
- **Project Fluent** (Mozilla) — a catalog format designed key-first, with translation logic (including plurals and selects) allowed to live inside the catalog entry rather than only in code; useful contrast to ICU-in-JSON approaches.
- **react-intl / FormatJS `extract` CLI docs** — a concrete, widely used extraction tool to try the workflow above against a real React codebase.
- **i18next / `i18next-parser` docs** — the equivalent extraction tool for the i18next ecosystem, plus its namespace and interpolation conventions.
- **CLDR** (Unicode Common Locale Data Repository) — not extraction-specific, but worth knowing it exists now: it's the data source that later lessons (4, 6, 7) pull plural rules, date formats, and more from. Catalogs hold your *strings*; CLDR holds locale *facts*.

## Check yourself

1. Why is `"Welcome back!"` a worse catalog key than `home.welcome_message`, even though both "work" today?
2. Your extraction tool ran clean with zero errors. Does that prove every user-visible string in the app is in the catalog? Why or why not?
3. Two buttons both currently say "Close" in English. Under a semantic-key philosophy, should they share one key or have two? What could go wrong if they share one?
4. Name three categories of user-visible text that teams commonly forget to externalize, beyond visible UI copy.
5. What is the difference in *purpose* between the extraction tool and the hardcoded-string lint rule — why do you need both?

<details><summary>Answers</summary>

1. `"Welcome back!"` fuses the *identity* of the message to its *current wording*. If the English copy changes, a content-hash-style key changes with it, silently breaking the link to every existing translation. `home.welcome_message` names the slot, not the sentence, so the wording can change freely without affecting the key or the translation pipeline.
2. No. Extraction only scans for calls to the translation function (`t()`, `formatMessage()`, etc.) and reports on *those*. A string that was never wrapped in `t()` in the first place — a raw literal in a template — produces no extraction error because there's nothing for the extractor to find. Completeness requires a separate lint/static-analysis pass.
3. They should have two distinct keys (e.g., `modal.close_button` and `account.close_button`), because although the English word is identical today, other languages may need grammatically different words depending on what's being closed. Sharing one key risks a mistranslation being correct in one location and wrong in the other, with no way to fix just one.
4. Any three of: validation/error messages, `alt`/`aria-label` text, `<title>`/meta descriptions, email subject lines and bodies, push notification text, CSV/export headers, PDF or print templates, user-facing log or status messages.
5. Extraction is a *sync* tool — it keeps the catalog aligned with whatever is already wrapped in `t()` calls in the code. Linting is a *coverage* tool — it hunts for strings that were never wrapped at all. Extraction can't do linting's job because an un-wrapped string is invisible to it by construction; you need both to actually guarantee nothing user-visible is hardcoded.

</details>

## TL;DR

- Every user-visible string moves out of source code into a **message catalog** — one file (or set of files) per locale.
- Each string gets a **stable key**, not the raw text itself; pick **semantic** (`screen.element`) or **content-hash** (gettext `msgid`) key philosophy deliberately, and don't mix them.
- Runtime lookup goes through one gate — `t()` / `formatMessage()` / `gettext()` — that resolves a key against the currently active locale's catalog.
- **Extraction tooling** scans code for translation-function calls and regenerates the source catalog — it proves the catalog is *in sync* with wrapped strings.
- Extraction cannot prove *completeness* — a raw literal outside `t()` is invisible to it. A separate **hardcoded-string lint rule** is required to catch that.
- Don't collapse two different meanings into one key just because the English word matches today ("Close" a modal vs. "Close" an account) — that's the reuse trap.
- Don't forget the boring categories: alt text, aria-labels, validation errors, email/notification copy, CSV/PDF templates.
- Leave pluralization and interpolation-as-concatenation alone for now — those are Lessons 3 and 4; this lesson is purely about getting strings out and keyed.
- Verify the loop by mangling a throwaway locale's catalog and confirming every visible string changes when you switch to it.
- The source-locale catalog is source code: review it in the same PR as the feature, don't bolt it on later.
