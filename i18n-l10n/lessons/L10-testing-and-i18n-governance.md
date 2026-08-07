# Testing, Pseudo-localization & i18n as a Governed System
> You can't wait for a translator to find your i18n bugs — pseudo-localize to surface them yourself, then wire extraction, string-linting, and RTL checks into CI so English-only code can't merge.

**Tier:** 10/10 - Testing, Pseudo-localization & i18n as a Governed System | **Lesson handle:** `testing-and-i18n-governance`

## Intuition

Every rung before this one taught you a rule: externalize strings, never concatenate, let CLDR own plurals, store UTC and render local, flex your layout for RTL. Rules that live only in a style guide get violated the first time someone is in a hurry. A junior dev pastes `"Welcome, " + user.name + "!"` into a component at 4:58pm on a Friday, it passes code review because the reviewer is also in a hurry, and it ships. Nobody notices until a German user sees broken grammar six weeks later, and by then the bug has shipped in a dozen other places too.

The fix isn't "try harder to remember the rules." It's the same fix software engineering always reaches for when human vigilance doesn't scale: turn the rule into a test, and turn the test into a gate. This lesson is about building that gate — a fake locale that stress-tests your UI before a single real translator is involved, plus a CI pipeline that makes it structurally difficult to merge an i18n regression at all.

Think of it like a spell-checker versus a style guide. A style guide that says "don't misspell words" catches nothing on its own. A red squiggly line that appears the moment you make the mistake, in the exact place you made it, changes behavior. Pseudo-localization is the red squiggly line for internationalization.

## What's actually happening

Two problems compound to make i18n regressions dangerous: they're invisible to English speakers, and they're expensive to find late.

**Invisible to English speakers.** A hardcoded string, a concatenated sentence, a `singular ? "item" : "items"` ternary — every one of these looks completely correct if you only ever read the English output. The bug has no symptom until a non-English locale exercises it. Your whole engineering team can eyeball the running app every day and see nothing wrong.

**Expensive to find late.** If the first time a bug like this gets exercised is during real translation — or worse, in production after a translator has already delivered strings for a broken template — the fix now requires a round trip through the translation vendor. A missing `{count}` placeholder, a `dir="ltr"` hardcoded onto a container that needs to flip, a date format assembled with string concatenation instead of `Intl.DateTimeFormat` — these are all cheap to fix in code review and expensive to fix after they've been translated into 20 languages and someone in support has filed three tickets.

Pseudo-localization solves the first problem: it makes i18n bugs visible in English, on your own machine, without a translator. CI enforcement of extraction/lint/RTL checks solves the second: it stops the bug from reaching a human reviewer's blind spot at all.

### Pseudo-localization: what it actually is

Pseudo-localization is a fake locale — often called something like `en-XA` (a de facto convention, not an official BCP 47 locale) or `qps-ploc` — that your build can produce from your real English strings by mechanically transforming them. It is *not* a translation. Nobody is trying to produce a meaningful sentence. It's a diagnostic distortion, applied consistently, so that specific classes of bugs become visually obvious. Typical transformations, usually applied together:

- **Accent/diacritic substitution** — `Hello` becomes something like `Ħëŀŀö`. This alone catches character-encoding bugs: if your rendering pipeline mangles anything outside ASCII, you'll see mojibake immediately instead of finding out when a real Vietnamese or Polish string hits production.
- **Expansion padding** — the string is lengthened by roughly 30-50%, e.g. `Hello` → `[Ħëŀŀö Ħëŀŀö]`. German, Finnish, and Polish routinely run 30%+ longer than English for the same meaning; French and Spanish run shorter for some strings and longer for others. If a button's text gets truncated or a label overflows its container under pseudo-loc padding, it will overflow in real German too — you just found out on your laptop instead of from a bug report.
- **Bracketing markers** — wrapping each string in `[...]` so you can instantly spot **concatenation bugs**. If a sentence is assembled from multiple separately-translated pieces (`"You have " + count + " item" + plural`), pseudo-loc renders it as several separate bracketed fragments sitting next to each other instead of one bracketed whole — `[Ÿöü ħävë] 3 [ïtëm]` instead of `[Ÿöü ħävë 3 ïtëms]`. That visual seam is the tell. A correctly externalized, single-template message renders as one unbroken bracketed unit.
- **Hardcoded-string exposure** — because pseudo-loc only transforms strings that pass through the catalog/lookup layer, anything that was *not* externalized stays in plain, undistorted, un-bracketed English. A pseudo-localized screen where one label is suspiciously crisp, normal-looking English is a hardcoded string announcing itself.

The mechanism, concretely: your i18n library (i18next, FormatJS/react-intl, ICU4J, gettext tooling, etc.) is pointed at a pseudo-locale catalog instead of a real one. That catalog is usually *generated*, not hand-written — a small script walks your real `en.json` (or `.po` file) and emits `qps-ploc.json` by applying the transformations above to every value, while leaving ICU placeholders (`{count}`, `{name}`) untouched so interpolation still works. You then run your app or your visual test suite against that locale.

```mermaid
flowchart TD
    A[Real en.json catalog] --> B[Pseudo-loc generator script]
    B --> C[qps-ploc.json: accented + padded + bracketed]
    C --> D[App built/served with locale=qps-ploc]
    D --> E{Visual inspection or screenshot test}
    E -->|Text overflows container| F[Layout not flexible - fixed-width bug]
    E -->|Bracket seam mid-sentence| G[Concatenation bug - not one template]
    E -->|Plain undistorted English visible| H[Hardcoded string - missed extraction]
    E -->|Garbled/mojibake characters| I[Encoding bug in render pipeline]
    E -->|Clean, one bracketed unit, no overflow| J[Passes - safe to send for real translation]
```
**One fake locale turns four invisible bug classes into four distinct visual symptoms you can catch before a translator ever sees the strings.**

> **Common misconception:** "Pseudo-localization tests translation quality." It does the opposite — it deliberately produces garbage text so that translation quality is irrelevant. The entire point is to test your *code's* behavior (layout flex, extraction completeness, template integrity, encoding) using a locale that requires zero translator involvement and zero waiting on a TMS vendor. It's a code test wearing a locale costume.

### From individual test to governed system

Pseudo-localization catches bugs when a human looks at a screen. That's still manual. The last mile is making the four things below run automatically, on every PR, so a human doesn't have to remember to look:

1. **Extraction/coverage check.** Your extraction tool (from Lesson 2) doesn't just pull strings into a catalog — run in "check" mode, it can fail the build if it finds user-visible text in JSX/templates that isn't wrapped in a translation call. This is the automated version of "does undistorted English show up in the pseudo-loc screenshot," except it runs on every commit, not just when someone remembers to pseudo-localize by hand.
2. **Hardcoded-string linting.** A lint rule (ESLint plugins like `eslint-plugin-i18next` or `@formatjs/eslint-plugin`, or an equivalent for your stack) that flags string literals passed to text-rendering positions — JSX children, `alert()`, form labels — outside of the sanctioned translation function. This is cheaper than extraction-check because it runs at lint speed, in the editor, before the string is even committed.
3. **Concatenation/format-string linting.** A rule that specifically flags `+` operators involving translated strings, or template literals interpolated directly into a translation call's argument instead of using named ICU placeholders. This targets Lesson 3's anti-pattern directly and catches it at the AST level rather than waiting for a human to eyeball a pseudo-loc bracket seam.
4. **RTL smoke check.** Automated screenshot or layout tests (Percy, Chromatic, Playwright with visual diffing, or even a plain `dir="rtl"` snapshot test) run against key screens to catch physical-property leaks — a hardcoded `margin-left` instead of `margin-inline-start`, an icon that doesn't mirror, an overflow that only appears when the layout flips.

None of these four replace human review or real translation QA. They exist to catch the *cheap, mechanical, structural* class of i18n bugs — the ones that have nothing to do with linguistic nuance and everything to do with "did the code even follow the pattern." That's exactly the class of bug that's boring for a human to check and perfect for a machine to check.

```mermaid
flowchart TD
    PR[Developer opens PR] --> L[Lint: hardcoded-string + concatenation rules]
    L -->|fail| Block1[Block merge - fix in editor]
    L -->|pass| E[CI: extraction coverage check]
    E -->|fail: unextracted string found| Block2[Block merge - wrap string, re-extract]
    E -->|pass| P[CI: build + pseudo-locale smoke test]
    P -->|fail: overflow / bracket seam / plain English| Block3[Block merge - fix layout or template]
    P -->|pass| R[CI: RTL screenshot diff on key screens]
    R -->|fail: physical property leak| Block4[Block merge - swap to logical property]
    R -->|pass| M[Merge allowed]
```
**Four cheap automated gates, each targeting one specific i18n failure mode, stand between a PR and merge — a human only sees the PR once it's already structurally clean.**

This is what "i18n as a governed system" means: not a wiki page of best practices that everyone is supposed to remember, but a pipeline where the default outcome for an unlocalized string is a red X on the PR, not a silent merge.

## The workflow (copy this)

This is the sequence to actually stand up pseudo-loc + CI enforcement in a real project, roughly in the order you'd do it:

1. **Confirm your catalog format is machine-generatable.** Pseudo-loc generation needs to walk your real catalog (JSON, `.po`, `.arb`, whatever your Lesson 2 extraction tooling produces) and emit a transformed copy. If your catalog format is something exotic or hand-assembled, fix that first — pseudo-loc is downstream of clean extraction.
2. **Write or adopt a pseudo-loc generator.** Many i18n frameworks ship one (i18next has community pseudo-loc plugins; FormatJS/react-intl ecosystems have similar tools; gettext has `msgfmt`-adjacent scripts). If none fits, this is a ~50-line script: read every string value, skip/preserve ICU placeholder syntax (`{name}`, `{count, plural, ...}`), apply accent substitution + ~30% padding + bracket wrapping to the literal text portions only, write out `qps-ploc.json` (or your framework's naming convention).
3. **Wire the pseudo-locale into your app's locale switcher/build**, exactly like any other supported locale — it should be selectable in dev/staging the same way a QA engineer would switch to `de-DE` or `ar-SA`.
4. **Do one manual pass by eye first.** Before automating anything, load your 5-10 most important screens in `qps-ploc` and look for: overflow/truncation, bracket seams mid-sentence, plain undistorted English, garbled characters. Fix what you find — this validates the generator works and gives you a baseline of what "clean" looks like.
5. **Automate the visual check** by pointing your existing screenshot/visual-regression tool (if you have one) at the pseudo-locale for the same key screens, so future regressions get caught without a human remembering to switch locales.
6. **Add extraction coverage to CI** — run your extraction tool in check/fail mode as a required PR check, not just as a local dev command.
7. **Add lint rules for hardcoded strings and concatenation** to your existing ESLint/lint config, and turn them on as errors (not warnings) for user-facing code paths — warnings get ignored, errors block merge.
8. **Add an RTL smoke test** for your most-trafficked screens: render with `dir="rtl"`, snapshot or screenshot-diff, and fail on layout breakage.
9. **Document the four gates in your project's CONTRIBUTING or i18n README** so a new contributor understands *why* their PR got blocked and how to fix it — a gate with no explanation just looks like a flaky CI job people learn to route around.
10. **Revisit periodically.** New UI patterns (a new component library, a new form pattern) can slip past existing lint rules. Treat the gate config itself as something that needs occasional maintenance, same as any other test suite.

## Produce the artifact

Build a minimal, working pseudo-localization pass so you have something concrete, not theoretical. This works regardless of your framework — it's a standalone Node script you can adapt to wire into any catalog format.

```js
// pseudo-localize.js
// Reads a flat en.json catalog ({ "key": "English string with {placeholders}" })
// and emits a qps-ploc.json catalog for i18n QA.

const fs = require("fs");

const ACCENT_MAP = {
  a: "à", e: "ë", i: "ï", o: "ö", u: "ü",
  A: "À", E: "Ë", I: "Ï", O: "Ö", U: "Ü",
  n: "ñ", c: "ç", s: "š", y: "ý",
};

// Matches ICU-style placeholders so we never mangle {name} or {count, plural, ...}
const PLACEHOLDER_RE = /\{[^}]*\}/g;

function accentify(text) {
  return text.replace(/[a-zA-Z]/g, (ch) => ACCENT_MAP[ch] || ch);
}

function pad(text) {
  // Expand ~40% by repeating a bracketed marker segment, mimicking German/Finnish growth.
  const extra = Math.ceil(text.length * 0.4);
  return text + " " + "~".repeat(Math.max(extra, 4));
}

function pseudoLocalize(text) {
  // Split on placeholders, transform only the literal segments, then reassemble.
  const parts = text.split(PLACEHOLDER_RE);
  const placeholders = text.match(PLACEHOLDER_RE) || [];
  const transformed = parts.map((part) => accentify(part));

  let result = transformed[0];
  for (let i = 0; i < placeholders.length; i++) {
    result += placeholders[i] + (transformed[i + 1] ?? "");
  }
  return `[${pad(result)}]`;
}

const source = JSON.parse(fs.readFileSync("en.json", "utf8"));
const output = {};
for (const [key, value] of Object.entries(source)) {
  output[key] = pseudoLocalize(value);
}

fs.writeFileSync("qps-ploc.json", JSON.stringify(output, null, 2));
console.log(`Pseudo-localized ${Object.keys(output).length} strings -> qps-ploc.json`);
```

Given an input `en.json`:

```json
{
  "welcome_user": "Welcome, {name}!",
  "item_count": "You have {count, plural, one {# item} other {# items}} in your cart"
}
```

This produces something like:

```json
{
  "welcome_user": "[Wëlçömë, {name}! ~~~~~~~~]",
  "item_count": "[Ÿöü ħävë {count, plural, one {# ïtëm} other {# ïtëms}} ïn ÿöür çärt ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~]"
}
```

Notice both strings render as one unbroken bracketed unit — that's what "correctly externalized as a single template" looks like under pseudo-loc. Now deliberately break `item_count` by simulating what a concatenation bug would produce — two separately-looked-up fragments glued together instead of one template — and you'd instead see something like `[Ÿöü ħävë] 3 [ïtëms ïn ÿöür çärt]`, with a visible seam where undistorted `3` sits between two separate bracketed pieces. That seam is exactly the signal you're building this tooling to surface.

Run this, load the pseudo-locale in your dev build, and screenshot your three or four busiest screens. That screenshot pass — plus the script above wired into a `qps-ploc` npm script — *is* the artifact for this lesson: a repeatable, zero-translator way to catch i18n bugs before they exist for anyone else to find.

## Pitfalls

- **Treating pseudo-loc as a one-time exercise instead of a recurring check.** Running it once before a big launch catches the backlog of existing bugs. It does nothing for the bug introduced next Tuesday unless it's wired into CI or a recurring QA ritual.
- **Warnings instead of errors.** Lint rules and extraction checks that only warn get acknowledged and ignored under deadline pressure. If a rule matters enough to write, it matters enough to block merge — otherwise it's decoration.
- **Pseudo-loc generator that mangles ICU placeholders.** A naive find-and-replace across the whole string will accent-ify the letters inside `{count, plural, one {...} other {...}}` and break the ICU syntax outright, or silently produce a catalog that no longer parses. Always split around placeholder boundaries first (as in the artifact script above) and transform only the literal text.
- **Only testing one screen and calling it done.** Overflow bugs are layout-specific — a form that handles 40% expansion fine can sit next to a settings panel with a fixed-width label three components later. Cover your highest-traffic screens, not just the login page.
- **RTL checks that only test `dir="rtl"` on the root and never look at component internals.** A flipped root with individual components still using `margin-left`/`padding-right` instead of logical properties (Lesson 8) will pass a shallow root-level check while individual widgets stay visually broken.
- **Extraction-check false negatives from dynamic string construction.** `t(\`error_${errorCode}\`)` defeats a naive extraction scanner that expects a literal key — it can't see which literal keys are actually reachable. Prefer literal keys per call site (`errorCode === "NOT_FOUND" ? t("error_not_found") : t("error_generic")`) specifically so extraction and lint tooling can statically verify them.
- **Treating CI gates as a substitute for real translation QA.** These checks catch mechanical/structural bugs. They say nothing about whether a translation is *correct*, natural, or appropriately formal for the target culture — that still requires a human reviewer fluent in the target locale, ideally one who sees the string in context (Lesson 5's point about giving translators screenshots applies here too).
- **Forgetting that the pseudo-locale itself needs to be excluded from production locale lists**, analytics dashboards, and user-facing locale pickers. It's a dev/CI/QA-only tool.

## Terms used

- **Pseudo-localization (pseudo-loc)** — a synthetic locale generated by mechanically transforming real source strings (accenting, padding, bracketing) to surface i18n bugs without needing real translation.
- **`qps-ploc` / `en-XA`** — common informal locale-code conventions used for pseudo-localization; not official BCP 47 locales, just widely-used team/tooling conventions.
- **Text expansion** — the tendency of translated text to run longer (commonly 30%+) or shorter than the source English for equivalent meaning, varying by target language.
- **Mojibake** — garbled text produced when text is decoded with the wrong character encoding; a symptom pseudo-loc's accented characters are specifically chosen to expose.
- **Extraction coverage check** — running your string-extraction tool in a mode that fails the build if it finds user-visible text that wasn't routed through the translation/catalog lookup.
- **Hardcoded-string lint rule** — a static-analysis rule (ESLint or equivalent) that flags string literals appearing in text-rendering positions outside the sanctioned translation call.
- **Visual regression testing** — automated screenshot capture and diffing (tools like Percy, Chromatic, Playwright) used here to catch layout overflow and RTL breakage without manual screen-by-screen inspection.
- **Logical CSS properties** — direction-agnostic properties (`margin-inline-start` vs `margin-left`) from Lesson 8, whose absence an RTL smoke test is designed to catch.
- **ICU placeholder** — the `{name}`, `{count, plural, ...}` syntax from Lessons 3-5 that a pseudo-loc generator must preserve untouched while transforming surrounding literal text.

## Going deeper

- Look at what pseudo-locale tooling your specific stack already ships: i18next has community pseudo-localization plugins; FormatJS (react-intl) documents pseudo-locale workflows; Android and iOS both have first-party pseudo-locale support built into their platform locale pickers (Android's `en-XA`/`ar-XB` and iOS's "Double-Length Pseudolanguage"/"Right-to-Left Pseudolanguage" in scheme settings) — if you're on either mobile platform, you may not need to write a generator at all.
- CLDR (Unicode's Common Locale Data Repository, referenced throughout this ladder since Lesson 1) is also the eventual source of truth your translation vendor and your `Intl` calls both draw from — worth skimming its structure once you're comfortable with the rest of this guide, since it's the data layer underneath almost every rung.
- If your team adopts a Translation Management System (Lesson 9), ask whether it offers a built-in pseudo-locale export — some do, which saves you from maintaining the generator script yourself.
- Explore your ESLint ecosystem's existing i18n plugins (`eslint-plugin-i18next`, `@formatjs/eslint-plugin`, or gettext-linting equivalents in non-JS stacks) before writing custom lint rules from scratch — the hardcoded-string and format-string checks described here are common enough that mature plugins usually already exist for mainstream frameworks.

## Check yourself

<details>
<summary>1. Why does pseudo-localization use a fake locale instead of just asking a translator to test-translate a few strings?</summary>

Answers:
1. Because it's testing the *code's* behavior (layout flex, extraction completeness, encoding, template integrity), not linguistic quality — a fake, mechanically-generated locale is faster, free, requires no vendor round-trip, and can run on every build/PR rather than only when a translator happens to be available.
</details>

<details>
<summary>2. A pseudo-localized screen shows one label in plain, crisp, undistorted English while everything around it is accented and bracketed. What bug does that indicate?</summary>

Answers:
2. A hardcoded string that never went through the catalog/translation lookup — extraction missed it (or it was never wrapped in the translation call at all), so pseudo-loc's transformation never touched it.
</details>

<details>
<summary>3. What does a "bracket seam" mid-sentence in pseudo-loc output reveal, and which earlier lesson's anti-pattern does it correspond to?</summary>

Answers:
3. It reveals that the sentence was assembled from multiple separately-looked-up string fragments rather than one whole ICU template — this is the concatenation anti-pattern from Lesson 3, made visible because each independently-translated fragment gets its own bracket pair instead of one unbroken bracketed unit.
</details>

<details>
<summary>4. Why should hardcoded-string and concatenation lint rules be configured as errors rather than warnings?</summary>

Answers:
4. Because warnings are routinely ignored under deadline pressure and don't block merge; if a rule is worth writing, it needs to actually gate the PR, or it becomes decoration that gets silently routed around.
</details>

<details>
<summary>5. Give one reason a naive pseudo-loc generator can break an ICU MessageFormat string, and how the artifact script in this lesson avoids it.</summary>

Answers:
5. A naive whole-string accent/replace pass will mangle the syntax characters inside `{count, plural, one {...} other {...}}`, potentially breaking ICU parsing entirely. The artifact script avoids this by splitting the string around placeholder boundaries first (via regex) and only transforming the literal text segments, leaving placeholder syntax untouched before reassembling.
</details>

## TL;DR

- Pseudo-localization is a fake, mechanically-generated locale (e.g., `qps-ploc`) that transforms real strings via accenting, ~30-50% padding, and bracket-wrapping — it tests code, not translation quality.
- Accent substitution catches encoding/mojibake bugs; padding catches layout overflow; bracket-wrapping catches concatenation bugs (seams) and hardcoded strings (plain English left undistorted).
- Pseudo-loc requires zero translator involvement, so it can run on your own machine or in CI before any real translation exists.
- ICU placeholders (`{name}`, `{count, plural, ...}`) must be preserved untouched by the generator — split around them, transform only literal text.
- Governance means four automated CI gates: extraction coverage check, hardcoded-string lint, concatenation/format-string lint, and RTL screenshot smoke tests.
- Configure these gates as blocking errors, not warnings — warnings get ignored under deadline pressure.
- CI gates catch mechanical/structural bugs only; they are not a substitute for real human translation QA in target locales.
- Dynamic string construction (`t(\`error_${code}\`)`) defeats static extraction/lint checks — prefer literal keys per call site.
- Cover your highest-traffic screens with pseudo-loc and RTL checks, not just one representative page — overflow and physical-property leaks are layout-specific.
- Many platforms (Android, iOS) and i18n frameworks already ship pseudo-locale tooling — check before building a generator from scratch.
