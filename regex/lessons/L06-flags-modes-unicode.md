# L06 — Flags, Modes, and the Unicode Reality

> **The pattern is only half the story**: the flags you attach reshape what every metacharacter means — and ignoring Unicode mode will silently drop real-world text.

**Tier:** Intermediate  ·  **Lesson handle:** The same pattern run with and without `i`, `m`, and `s` to show each flag's effect (especially `^`/`$` under `m` and `.` under `s`), plus a note showing `\w` failing on a non-ASCII letter under default settings and what Unicode mode or `\p{L}` does about it.

---

## Intuition

Think of your regex pattern as a photographer's camera body — solid, tested, ready to shoot. Flags are the camera settings: ISO, aperture, white balance. The scene in front of you does not change. The sensor does not change. But flip from daylight to tungsten white balance and that orange wall suddenly renders as neutral grey. Crank the ISO and shadows that were invisible become grainy-but-visible. Use a long exposure and a river that appeared still in a fast-shutter shot becomes a silky blur.

Flags work exactly like this. The pattern `^hello$` is the camera body. Run it with no flags against a multi-line string and the `^` and `$` only see the very beginning and very end of the entire string — like a fast shutter that freezes one frame. Flip on the multiline flag `m` and suddenly `^` and `$` trigger at every newline boundary, like a long exposure catching every moment in the string. Flip on the dot-all flag `s` and the dot `.` which normally "can't see" newlines — like a lens that won't focus in the dark — now sees them too.

The Unicode reality extends this analogy further. Default `\w` and `\d` are like a camera calibrated only for one kind of light. Point it at an "é" or a "José" or a "七" and the meter reads nothing — those characters are invisible to the default ASCII sensor. Unicode mode is swapping in a full-spectrum sensor. It does not change your composition; it changes what the sensor is even capable of registering.

This is the core lesson: your pattern may be completely correct, and your flags may be completely wrong. Before blaming the pattern, check the settings.

---

## What's actually happening

### The case-insensitive flag: `i`

The `i` flag instructs the engine to treat every letter match in the pattern as case-folded. When the engine compares a literal `A` in the pattern against a character in the input, it normalizes both to a canonical form before comparing. The result: `Hello` matches `hello`, `HELLO`, `HeLLo`, and every mixed-case variant.

What `i` does not do is affect non-letter tokens. The pattern `\d`, the anchors `^` and `$`, the dot — none of these are touched by `i`. It is a purely letter-centric setting.

One subtlety worth knowing: case folding in Unicode is not always a simple upper/lower swap. German "ß" case-folds to "SS" — it is a single character that maps to two characters in uppercase. In engines with full Unicode case folding enabled alongside `i`, matching "ß" with the pattern `ss` (case-insensitive) can succeed depending on the engine's implementation depth. For most practical purposes you will not hit this, but it is a reminder that "case-insensitive" hides layers once you leave ASCII.

The `i` flag is the most universally supported flag across all major engines and flavors. If you need only one flag, you will always find `i`.

```python
import re

# Python: flags combine with bitwise OR, passed to compile/search
pattern = re.compile(r'^error:', re.IGNORECASE | re.MULTILINE)
pattern.findall("INFO: ok\nError: disk full\nerror: retrying")
# => ['Error:', 'error:']
```

```js
// JavaScript: flags are a literal suffix on the pattern
const pattern = /^error:/gim;
"INFO: ok\nError: disk full\nerror: retrying".match(pattern);
// => ["Error:", "error:"]
```

### The global flag: `g`

The `g` flag does not change what a single match attempt does — it changes how many attempts the engine makes and how the result is returned.

Without `g`, the engine finds the first match and stops. The return value in most host languages is either a single match object or null. With `g`, the engine is told to resume after each successful match and keep searching until it exhausts the string. The return value is typically all matches collected.

This is also the foundation of replace-all operations. When you call a string replacement method and pass a pattern with `g`, the substitution fires for every match in the string rather than just the first. Without `g`, only the first occurrence is replaced — a bug that can be surprisingly hard to spot in production because the first case looks correct.

The `g` flag also has a stateful side effect in certain engines — most notably JavaScript's `RegExp` object. A regex object with `g` tracks a `lastIndex` property that records where the previous match ended. On the next call to `exec()` or `test()`, the engine picks up from `lastIndex` rather than from position zero. This is what enables manual iteration over all matches with a loop. But it also means if you reuse a `g`-flagged regex object across different strings, or call `test()` where you only cared about a boolean, `lastIndex` can be in an unexpected position and the next match will start from the wrong place. This is one of the most common subtle bugs involving flags and it will be covered in the Pitfalls section.

### The multiline flag: `m`

By default, `^` means "the very start of the entire input string" and `$` means "the very end of the entire input string" (or just before a trailing newline, in some engines). There is exactly one position each anchor matches. The number of lines in the string is irrelevant — there is still only one start and one end.

The `m` flag redefines `^` and `$` to match at the start and end of each line within the string. A "line" is delineated by `\n` characters (and `\r\n` pairs in some engines). With `m` on, if your string has five lines, `^` has five positions where it can match, and `$` has five positions where it can match.

This makes `m` essential for line-oriented operations: extracting lines that start with a keyword, validating that every line in a block ends with a semicolon, finding the last field on each CSV row. Without `m`, patterns meant to be line-anchored silently fail on multi-line input — they only match if the very first or very last character of the entire string satisfies the condition.

A critical clarification: `m` affects `^` and `$` only. It does absolutely nothing to the dot `.`. A common misconception is that "multiline mode makes the dot match newlines" — that is the job of the completely separate `s` flag. Mixing up `m` and `s` is one of the most frequent intermediate-level bugs.

### The dot-all / single-line flag: `s`

The dot `.` has one exception in its "match any character" promise: newlines. By default, `.` will not match `\n`. This is intentional and usually helpful — most patterns are meant to operate within a single line, and having `.` skip newlines prevents accidental cross-line over-matching.

But sometimes you genuinely want `.` to cross line boundaries. The canonical example is matching a multi-line block: an HTML comment `<!-- ... -->` where the content inside spans several lines, or a multi-line log entry that starts with a timestamp and ends with a blank line. Without `s`, a pattern like `<!--.*?-->` will fail to match any comment whose content contains a newline.

The `s` flag (dot-all, also called single-line in some documentation) removes the newline exception from `.`. With `s` on, `.` truly means any character, including `\n`.

Note that the `s` flag is named "single-line" in some flavors (confusingly, since it is about making `.` more permissive, not about operating on a single line). In Python's `re` module it is called `re.DOTALL`. In JavaScript it is `s`. In some older flavors it was unavailable entirely, and the workaround was to use `[\s\S]` — a character class that matches whitespace or non-whitespace, which together cover every character including newlines — instead of a plain dot.

### The compound effect: using multiple flags together

Flags compose. The pattern `^\w+$` with both `i` and `m` will match every "word-only line" in a multi-line string, case-insensitively. The pattern `<!--[\s\S]*?-->` (or with `s`, `<!--.*?-->`) with `g` will collect every HTML comment in a document. The pattern `^[A-Z]` with `i` and `m` will match lines that start with any letter regardless of case.

The only thing to watch for is redundancy and contradiction. `i` and `m` are orthogonal — they touch different mechanisms. `m` and `s` are orthogonal too, which is why people confuse them: they sound related but affect completely different things. You can safely use all four flags at once when your task genuinely requires all four behaviors.

### The spectrum: only use what the job needs

Flags are not free. Every flag you add is something a future reader of your pattern must understand, and a potential source of bugs. `i` on a pattern that never uses letters wastes nothing but adds confusion. `g` on a pattern used in a boolean-only context introduces the stateful `lastIndex` hazard. `m` on a pattern that only matches a single-line value adds zero value and may mask bugs if `^`/`$` were meant to anchor the whole string.

The discipline is: reach for each flag only when you can name exactly what job it is doing. "I'll add `i` just in case" is a smell. "I need `i` because user input may be capitalized" is a reason.

---

### The Unicode reality: `\w` and `\d` are ASCII-first

Here is where many intermediate practitioners hit a wall they did not know existed.

The shorthand `\w` is defined as "a word character." In the vast majority of regex engines, the default definition of "word character" is `[A-Za-z0-9_]` — twenty-six lowercase letters, twenty-six uppercase letters, ten digits, one underscore. That is it. That is the whole set.

This means that when a user named "José" submits a form and your validation pattern says `^\w+$`, it will fail. Not because José is not a word — plainly he is — but because "é" is not in `[A-Za-z0-9_]`. The same applies to "Müller", "Søren", "Николай", "山田", and every other name or word that uses any script other than ASCII.

The same problem applies to `\d`. The Unicode standard includes digit characters from many scripts — Arabic-Indic digits, Devanagari digits, fullwidth digits, and many others. Default `\d` in most engines recognizes only `[0-9]`. If you receive numeric input from a globalized form and pass it to `\d`-based validation without Unicode mode, non-ASCII digit characters will silently fail even though they are genuine digit characters by Unicode's own definition.

This is not a corner case. Any application that accepts text from real users — names, addresses, search queries, comments — will encounter non-ASCII characters. The ASCII-centric defaults are a historical artifact from a time when regex engines were designed for English-centric use. They are now a trap.

### What Unicode mode actually does

Different engines expose Unicode-aware regex in different ways.

In JavaScript, the `u` flag (or the newer `v` flag in more recent implementations) enables Unicode mode. With `u` on, the engine processes the string as Unicode code points rather than as raw code units, which affects how characters outside the Basic Multilingual Plane (including most emoji) are measured and matched. It also enables Unicode property escapes (discussed below).

In Python's `re` module, `\w` and `\d` are Unicode-aware by default for Python 3 string patterns — they match letters and digits from any Unicode script. If you explicitly use a byte string pattern, you revert to ASCII behavior. Python also offers the `re.ASCII` (or `re.A`) flag to force ASCII-only matching when you want it.

In Perl and PCRE-based engines, Unicode properties are available via `\p{...}` syntax (see below) and Unicode mode can be enabled with flags or pragmas.

The important takeaway is not the exact flag name for each engine — that changes per flavor and you should check the documentation for the one you are actually using — but the mental model: by default, assume `\w` and `\d` are ASCII-only. Verify the behavior of your specific engine against a non-ASCII test character before shipping any user-facing validation.

### Unicode property escapes: `\p{L}`, `\p{N}`, and friends

Where available — JavaScript with `u`/`v` flag, Python's `regex` module (not `re`), PCRE, Perl — Unicode property escapes let you match characters by their Unicode category rather than by explicit enumeration.

`\p{L}` matches any character whose Unicode category is "Letter" — covering letters from every script on earth. `\p{N}` matches any Unicode number/digit character. `\p{Lu}` matches uppercase letters specifically. `\p{Ll}` matches lowercase letters. `\p{Script=Latin}` matches characters in the Latin script. `\p{Emoji}` matches emoji characters.

The `\p{...}` syntax is the right tool for "match any letter in any language." It is far more correct than `\w` for multilingual input, and far more maintainable than hand-rolling `[A-Za-zÀ-ÖØ-öø-ÿÄäÖöÜüß...]` which would still miss thousands of valid characters.

The counterpart `\P{L}` (uppercase P) matches any character that is NOT in the specified category.

Where the `regex` module is available (Python) and where JavaScript's `u` or `v` flag is supported, prefer `\p{L}\p{N}` over `\w` for any pattern that may touch human-entered text.

### The deeper layer: code points are not user characters

Even with Unicode mode correctly enabled, there is a further complication: one visible character on screen may be composed of more than one Unicode code point.

Consider "é". This character can be represented two ways in Unicode: as a single precomposed code point U+00E9 (LATIN SMALL LETTER E WITH ACUTE), or as two code points — U+0065 (LATIN SMALL LETTER E) followed by U+0301 (COMBINING ACUTE ACCENT). Both sequences render identically on screen. Both are valid Unicode. But a regex matching a single character may match the first form and fail on the second, because in the second form what looks like one character is actually two code points, and a `.` or `\p{L}` matches one code point at a time.

This phenomenon is called normalization, and the two forms are called NFC (composed) and NFD (decomposed). A correct solution for matching user-visible characters in composed or decomposed text is to normalize the string to a single form before matching. In many languages, a string normalization function is available in the standard library. Apply it before regex, and the ambiguity disappears.

Emoji compound the problem further. Many emoji that appear as a single glyph are actually sequences of multiple code points: a base emoji followed by modifier code points (skin tone selectors, for example), or multiple emoji joined by Zero Width Joiners. A regex `.` or `\p{Emoji}` may match only part of what a user perceives as a single emoji character.

For most everyday validation and extraction tasks, you will not need to solve the full grapheme-cluster problem. But you should know it exists. If you are working on a system that measures string length, truncates text, counts characters, or allows users to input emoji and processes it character-by-character — you need to think in grapheme clusters, not code points, and most regex engines are not natively grapheme-cluster-aware.

The practical rule: for simple extraction and validation of ASCII or largely Latin text, Unicode mode plus `\p{L}` gets you most of the way there. For text processing systems that handle arbitrary international input and care about character count or positions, you need normalization and possibly grapheme-cluster-aware tooling.

---

## The workflow (copy this)

1. **Write the pattern first, flags last.** Get the matching logic right on a simple test case before worrying about flags. Adding flags before you have a working pattern muddies the debugging.

2. **Ask: does case matter?** If the input may be mixed-case and your pattern uses literal letters, add `i`. If the input is normalized to a known case (you lowercased it before matching), skip `i`.

3. **Ask: is your input single-line or multi-line?** If it is a single field (email, username, SKU), no multiline flag is needed — `^` and `$` already anchor the whole string. If it is a block of text and your pattern intends to match at line boundaries, add `m`.

4. **Ask: does your pattern need `.` to cross line boundaries?** If the content you are matching may span multiple lines and you are relying on `.` to cover the gap, add `s`. If you are matching within single lines, leave `s` off.

5. **Ask: do you need all matches or just the first?** If you are extracting or replacing all occurrences, add `g`. If you only need to know whether the pattern matches at all, or you only want the first match, skip `g`. Be especially careful with `g` if you are reusing the same regex object across calls.

6. **Sanity-check with a non-ASCII test case.** Before shipping any validator that touches human-entered text — names, addresses, free-text fields — run the pattern against "José", "Müller", or a string with a Chinese or Arabic character. If `\w` or `\d` is in the pattern, check whether it matches. If it does not, either enable Unicode mode or replace `\w`/`\d` with `\p{L}`/`\p{N}` where your engine supports it.

7. **Normalize before matching if your domain requires it.** If you are working with text that might arrive in NFC or NFD form, normalize to one canonical form before applying the regex. This is a pre-processing step, not a regex flag, but it belongs in your workflow.

8. **Document flags inline where possible.** Many engines support inline flag syntax — `(?i)` at the start of a pattern, or `(?im)` — that embeds the flags in the pattern string itself. This makes the pattern self-documenting and portable: when the pattern is logged or passed across system boundaries, the flags travel with it.

---

## Produce the artifact

The lesson handle is a concrete demonstration: the same pattern run with and without flags, showing what each setting changes.

```
PATTERN (base): ^hello.world$

--- Case insensitive (i) ---
Input: "Hello.World"
Without i: NO MATCH   (H ≠ h, W ≠ w)
With i:    MATCH      (case folded)

--- Multiline (m) ---
Input (3-line string):
  "line one\nhello.world\nline three"
Without m: NO MATCH   (^ only matches start of whole string; "hello" is not at position 0)
With m:    MATCH      (^ matches start of second line)

--- Dot-all (s) ---
Pattern: ^hello.world$   (the dot is now key)
Input: "hello\nworld"    (newline between hello and world)
Without s: NO MATCH   (. does not match \n by default)
With s:    MATCH      (. matches the \n)

--- NOTE: m does NOT help here ---
Input: "hello\nworld"
With m only (no s): NO MATCH  (m changes ^ and $ behavior, NOT dot behavior)
With s only:        MATCH

--- Unicode reality ---
Pattern: ^\w+$
Input: "José"
Default (ASCII \w = [A-Za-z0-9_]):  NO MATCH  (é is not in [A-Za-z0-9_])
Unicode mode (\w expanded):          MATCH     (engine-dependent — verify your flavor)
\p{L}+ with u/unicode flag:          MATCH     (explicit Unicode letter category)

--- \p{L} vs \w ---
Input: "Müller"
\w+ (default):  matches "M", skips "ü", matches "ller" — fragmented, wrong
\p{L}+ (u flag, JS): MATCH — full name captured
```

Produce this artifact by running your own engine's equivalent of each test. The goal is to see each effect with your own eyes in the language you are working in, not just read about it. The moment you watch `\w` choke on "é" in a live console, you will never forget it.

---

## Pitfalls

**Pitfall 1: Assuming `m` makes `.` match newlines**
The tell: you have multi-line input, your `.+` or `.*` pattern fails to match across lines, and you add `m` — still fails.
Fix: `m` only reassigns `^` and `$`. To make `.` cross lines, you need `s` (dot-all). Or if your engine lacks `s`, use `[\s\S]` as a drop-in for "any character including newline."

**Pitfall 2: Stateful `lastIndex` with the `g` flag**
The tell: a regex with `g` mysteriously fails every other call in a loop, or starts matching from the middle of a string after the first match. In JavaScript this often surfaces as `regex.test(str)` alternating between `true` and `false` on the same input.
Fix: Either reset `lastIndex` to zero on the regex object before each use (`regex.lastIndex = 0`), or — better — don't reuse a `g`-flagged regex object for independent boolean tests. Use `String.prototype.match()` or create a fresh regex each time if you only want a boolean. If you are iterating, use `matchAll` or a `while` loop that explicitly consumes `lastIndex`.

**Pitfall 3: Forgetting Unicode mode in validators**
The tell: internationalized user input silently fails validation — names with accents, diacritics, or non-Latin scripts are rejected as "invalid" even though they are perfectly legitimate. No error is thrown; the user just sees a validation failure with no explanation.
Fix: Test every validator against a non-ASCII name before shipping. If `\w` is in the pattern, decide deliberately: is this field supposed to be ASCII-only (log tokens, usernames in a restricted system) or human-text (names, free-text fields)? Use `\p{L}` or enable Unicode mode for the latter.

**Pitfall 4: Dot-all named inconsistently across flavors**
The tell: you copy a pattern from one language's documentation, the `s` flag is listed, but your engine either ignores it or errors. Some documentation calls it "single-line mode" which sounds like it should mean something about operating on one line — and some developers enable `m` instead thinking that's the one they need.
Fix: Check the documentation for your specific engine. Python calls it `re.DOTALL`. JavaScript calls it `s`. Older PCRE-based tools may call it "single-line" with `/s`. If in doubt, test: apply `s` (or its equivalent) and check whether `.` matches a newline. If the engine lacks `s`, use `[\s\S]` as the workaround.

**Pitfall 5: Treating code points as user-perceived characters**
The tell: your pattern `^.{8,}$` (minimum 8 characters) accepts a password that looks 8 characters long to the user but your system counts it as 10, or rejects a string the user sees as 10 characters because it only counts 8 code points. Emoji and composed accents are the usual culprits.
Fix: For length-based validation that must match user perception, count grapheme clusters, not code points or code units. Most standard library regex engines do not do this natively. Either use a grapheme-cluster-aware library, or acknowledge that your character count may differ from the user's. For most validation purposes (email format, numeric fields) this does not arise — but for "minimum character count" rules on free-text fields, it does.

**Pitfall 6: Adding `i` to a pattern that uses `[A-Z]` explicitly**
The tell: the pattern works without `i`, and someone adds `i` to "make sure it's case-insensitive" — now `[A-Z]` matches both `A–Z` and `a–z`, which was already the intent, so the flag is redundant. But more dangerously, an explicit `[A-Z]` range that was intentionally uppercase-only (say, matching country codes or enum values in a known format) is now silently broken.
Fix: Be explicit about intent. If the input is normalized to a known case upstream, normalize and skip `i`. If you must use `i`, remove the redundant explicit case variants from character classes and document why the flag is there.

---

## Terms used

- **Flag (modifier):** A setting that changes how a whole pattern is interpreted — case-insensitive `i`, global `g`, multiline `m`, dot-all `s`. Applied outside the pattern delimiters in most syntaxes (e.g., `/pattern/gim`) or via constants in a function call.
- **Case-insensitive flag (`i`):** Makes letter matching ignore upper/lower case. Affects literal letters and letter-containing character classes in the pattern; does not affect anchors, dot, or other metacharacters.
- **Global flag (`g`):** Instructs the engine to find all matches rather than just the first; underlies replace-all and match iteration. In some engines (JavaScript's `RegExp`), introduces stateful `lastIndex` tracking on the regex object.
- **Multiline flag (`m`):** Makes `^` and `$` match at the start and end of each line (newline-delimited) rather than only the whole string. Does not affect the dot.
- **Dot-all / single-line flag (`s`):** Makes the dot `.` also match newline characters. Named `re.DOTALL` in Python, `s` in JavaScript, "single-line" in some other documentation.
- **Dot (`.`):** A metacharacter matching any single character except a newline by default (including newline when `s` is on).
- **Anchor:** A zero-width token fixing a match to a position — `^` (start of string/line) and `$` (end of string/line). Behavior of `^`/`$` is altered by the `m` flag.
- **Unicode mode:** An engine setting that makes shorthands and matching treat the full Unicode character set rather than ASCII only. In JavaScript, enabled by the `u` or `v` flag. In Python 3, the default for string patterns.
- **Unicode property escape:** `\p{...}` (e.g., `\p{L}` for any letter, `\p{N}` for any number) matching characters by Unicode category, where supported by the engine.
- **Shorthand class:** Predefined abbreviations `\d` (digit), `\w` (word character), `\s` (whitespace) and their negations. ASCII-only by default in many engines.
- **Word character:** In `\w`, a letter, digit, or underscore — ASCII-only (`[A-Za-z0-9_]`) by default in many engines.
- **Code point:** A single Unicode scalar value. One user-perceived character (a grapheme cluster) may be composed of several code points — e.g., "é" as e + combining acute accent.
- **Flavor:** A particular engine's dialect of regex (PCRE, JavaScript, Python `re`, Go RE2, POSIX ERE, Java) with its own feature subset and syntax. Flag names and availability vary by flavor.
- **Regex engine:** The program that interprets a pattern and runs it against input.
- **Metacharacter:** A character with special meaning in a pattern — `.`, `*`, `+`, `?`, `[`, `]`, `(`, `)`, `{`, `}`, `^`, `$`, `|`, `\` — rather than matching itself.
- **Character class:** A bracketed set `[...]` that matches exactly one character from the listed characters or ranges.

---

## Going deeper

**Read:** Your engine's documentation section on flags — specifically, what each flag is named, how to apply it in code (some engines accept a flags bitmask, some accept a string, some embed flags inline), and whether `\w`/`\d` in your engine default to ASCII or Unicode. Never assume. Run the "José" test.

**Practice:** Take a real multi-line text file — a log, a configuration file, a page of prose. Write three patterns:
1. One that uses `^` and `$` without `m`, applied to the whole multi-line string. Note what it does and does not match.
2. The same pattern with `m` added. Note how many lines now participate.
3. A pattern using `.+` without `s` on a string known to have embedded newlines. Then add `s`. Observe the difference.

Then find a name with an accent or a non-ASCII script in a real dataset (any internationalized form submission or address file works), paste it into a regex tester, and watch `\w` fail on it. Then switch to `\p{L}` (if your engine supports it) or enable Unicode mode. The muscle memory of seeing the failure firsthand is worth more than any amount of reading.

**Bridge to Rung 7 — Lookahead, Lookbehind, and Zero-Width Assertions:**

Rung 6 introduced flags as tools that reshape what each position and token means across the whole pattern. Rung 7 introduces a different kind of position-awareness: zero-width assertions that let you test what is ahead of or behind the current cursor position without consuming those characters. A lookahead says "match here only if the next N characters look like X" — not by eating those characters, but by peeking at them. A lookbehind peeks in the other direction.

The connection to flags is real: multiline mode changes where `^` and `$` fire. Lookaheads and lookbehinds are the next level of that same idea — conditions you can attach to a position that are not about what you are consuming, but about the context surrounding what you are consuming. They are the tool you reach for when a linear character-eating pattern cannot express "this word only when it appears at the start of a sentence and is followed by a colon." After Rung 6, you can reshape your whole pattern's interpretation with flags. After Rung 7, you can attach surgical contextual conditions to individual positions within it.
