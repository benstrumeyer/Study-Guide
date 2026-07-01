# Rung 4 — Anchors, Boundaries, and Groups

> **The pattern is no longer a wanderer**: anchors and boundaries pin it to an exact position, while groups give alternation and quantifiers a unit to work on — together they are what turns a fuzzy searcher into a precise validator.

**Tier:** Novice  ·  **Lesson handle:** Three artifacts — (1) a `\b`-anchored word pattern that matches the standalone word but not the same letters buried in a longer word, (2) a grouped-alternation pattern `^(cat|dog)$` that accepts either animal and nothing else, and (3) a before/after pair showing an unanchored validator that accepts garbage around a valid core versus the `^...$`-anchored version that rejects it.

---

## Intuition

Imagine a wall made of bricks. Each brick is a character. The patterns you have written so far — literals, character classes, quantifiers — are all about bricks. They match individual bricks or runs of bricks: this shape, this color, this many in a row.

But a wall also has *seams* — the thin mortar lines between bricks, the gap at the very left edge before the first brick, the gap at the very right edge after the last. A seam is not a brick. You cannot paint it, pick it up, or put it in your pocket. It is a *position*, a zero-thickness line that exists between things.

Anchors and word boundaries are seam-matchers. They do not consume a character. They ask a yes/no question about the position the engine is currently sitting at: "Are you at the start of the string? Are you at the end? Are you at the transition point between a word character and a non-word character?" If the answer is yes, the engine advances to the next token in the pattern without moving forward through the input. If the answer is no, the match fails at this position and the engine moves on to try the next position in the string.

This is what *zero-width assertion* means. Zero width: no characters consumed. Assertion: a condition that must be true right here, right now, at this exact cursor position.

Before anchors, a pattern like `cat` is a wanderer. It will find `cat` anywhere — at the start of the string, in the middle, at the end, as part of `concatenate`, inside `wildcat`, even straddling a word boundary if you accidentally write it that way. The pattern does not care where it is, only that three consecutive characters with those values appear somewhere.

Add `^` and `$` and you stop the wandering. The pattern is no longer looking for a cat anywhere in the city; it is looking for a cat standing exactly in a marked doorway.

Grouping with parentheses is a different but equally foundational idea. Right now, when you write `ab+` you mean "one `a` followed by one or more `b`s" because the `+` only applies to the token immediately before it — the `b`. But what if you want "one or more `ab` pairs"? You need to give the quantifier a *unit* to repeat. Parentheses create that unit: `(ab)+` says "the pair `ab`, repeated one or more times." Parentheses also fence alternation, which would otherwise eat as much of the pattern as it can in a way that almost always surprises beginners.

These two ideas — position testing (zero-width assertions) and unit scoping (groups) — are the vocabulary the rest of the ladder builds on. Lookaheads and lookbehinds (Rung 7) are zero-width assertions that look further than a single seam. Named captures (Rung 5) are groups with labels. Every advanced construct is one of these two things, dressed up.

---

## What's actually happening

### The cursor model

To understand anchors you need a mental model of how the engine works at a low level. The engine maintains a *cursor* — a position index into the input string. At any moment the cursor sits between two characters, or before the first character, or after the last.

When you write a literal like `c`, the engine checks: "Is the character at the current cursor position the letter `c`?" If yes, it advances the cursor by one and moves to the next token in the pattern. If no, the match fails at this position.

When you write an anchor like `^`, the engine checks: "Is the current cursor position at the start of the string?" It does *not* advance the cursor by one. The cursor stays exactly where it is. This is the zero-width property made concrete.

The engine tries the pattern at every starting position in the string, left to right, until either a match succeeds or every position has been exhausted. An anchor in the pattern restricts which starting positions can ever succeed — effectively, `^` means "only position zero can ever work," and `$` means "the last token in the pattern must land exactly at the end of the string."

### ^ — start of string

`^` asserts: the cursor is at position 0, before the first character of the input.

```
Pattern:  ^hello
Input:    "hello world"   → match (cursor starts at 0, h is there)
Input:    "say hello"     → no match (position 0 is 's', not 'h'; by the time 'h' appears, the cursor is no longer at position 0)
```

Note carefully: `^` is a *different character* when it appears inside a character class. Inside `[^abc]` it negates the class. Outside brackets, at the start of a pattern or sub-expression, it is the start-of-string anchor. Same glyph, two distinct meanings depending on context.

### $ — end of string

`$` asserts: the cursor is at the very end of the string (or, in some engines, just before a final newline at the very end — behavior varies slightly but the conceptual meaning is the same).

```
Pattern:  world$
Input:    "hello world"   → match
Input:    "world peace"   → no match
```

`^` and `$` together form a full-string envelope. `^hello world$` will match the string `"hello world"` and *only* that string, character for character. Any extra characters before or after cause a failure.

### \b — the word boundary

The word boundary is a seam between a word character (`\w`: letter, digit, or underscore) and a non-word character (`\W`), or the seam between the start/end of the string and a word character. Concretely, there is a word boundary:

- Between position 0 and the first character, if that character is `\w`
- Between the last character and the end of the string, if that character is `\w`
- Between any `\w` character and the adjacent `\W` character (in either order)

There is *no* word boundary between two `\w` characters or between two `\W` characters.

The practical consequence is powerful:

```
Pattern:  \bcat\b
Input:    "I have a cat."         → match  (cat is surrounded by word boundaries)
Input:    "the category is wide"  → no match (no \b before 'c' in 'category', because 'e' before it is also \w)
Input:    "wildcat territory"     → no match (\b after 't' in 'wildcat' is a boundary, but there's no \b before 'c' inside 'wildcat')
```

Without `\b`, the pattern `cat` matches all three strings — it will find the letters `c`, `a`, `t` anywhere they appear consecutively. With `\b` on both sides, you are demanding that `cat` appear as a standalone word, surrounded by non-word material (spaces, punctuation, string edges).

**The word boundary is defined by \w and \W.** This has an important corollary: it is entirely ASCII-aware by default in most engines. The character `é` is not `\w` in a plain ASCII engine, so the boundary between `naïve` and a space may not fall where you expect. This is covered at Rung 6; for now, just know the boundary is only as good as the engine's definition of "word character."

### How \b counts as zero-width

`\bcat\b` does not consume the space before or after `cat`. The pattern matches only the three characters `c`, `a`, `t`. The boundaries themselves are invisible — they exist in the gaps. If you capture the match, you get `"cat"`, not `" cat "`. This is what makes `\b` composable: you can wrap other tokens around it freely without eating extra characters.

### Groups — giving quantifiers and alternation a unit

Parentheses `(...)` group tokens into a single unit. Without grouping, every quantifier and the alternation operator apply to the immediately preceding *single token* only.

```
ab+    — one 'a', followed by one or more 'b' characters
(ab)+  — one or more repetitions of the pair 'ab'

gray|grey   — 'gray' or 'grey' (alternation between full strings, fine here)
gr(a|e)y    — 'gr', then either 'a' or 'e', then 'y' — identical meaning, more explicit
```

The second line of the second block is actually cleaner because the scope of `|` is obvious. Without grouping, `|` has the *lowest precedence* of all regex operators — lower than concatenation, lower than quantifiers. That means it splits the entire expression on its left from the entire expression on its right. Which brings us to the most common beginner trap in all of regex.

### The alternation precedence trap

Suppose you want to validate that a string is either `cat` or `dog`, nothing else. You write:

```
^cat|dog$
```

This does *not* mean what you intend. Because `|` has lower precedence than concatenation, the engine parses it as:

```
(^cat) | (dog$)
```

Which means: "either the string starts with `cat` (and can have anything after), or the string ends with `dog` (and can have anything before)." It accepts `"catalog"`, `"hotdog"`, `"catfish tastes like dog"` — none of which are what you wanted.

What you want is:

```
^(cat|dog)$
```

Which the engine parses as:

```
^ (cat|dog) $
```

"Start of string, then either `cat` or `dog`, then end of string." Now it accepts exactly `"cat"` and `"dog"` and nothing else.

The rule of thumb: whenever you write `|`, ask yourself what you actually intend to alternate. If you intend to alternate two full sub-patterns within a larger pattern, wrap them in a group. If you want to alternate between two complete standalone patterns (say, in a tool that accepts multiple patterns), then ungrouped `|` may be fine — but inside a single regex, grouping is almost always the right move.

### The validation rule: ^ and $ are not optional for validators

This is the most consequential practical point in this lesson. A regex pattern without `^` and `$` is a *search* pattern: it succeeds if the input contains a match anywhere. A regex pattern with `^` and `$` is a *validation* pattern: it succeeds only if the entire input matches.

Consider a naive email validator (deliberately simplified — real email validation is a Rung 9 problem):

```
Pattern:  \w+@\w+\.\w+
```

You expect this to accept `ben@example.com` and reject `notanemail`. But because the pattern is unanchored, the engine just needs to find `\w+@\w+\.\w+` *somewhere* in the string. It will happily accept:

```
"garbage ben@example.com more garbage"
"INJECTION<script>ben@example.com</script>"
"   \n\n ben@example.com \0\0\0"
```

All of these contain a valid-looking email fragment surrounded by junk. An unanchored pattern says "I found what I was looking for somewhere in here" — which is fine for search, catastrophic for validation.

The anchored version:

```
Pattern:  ^\w+@\w+\.\w+$
```

Now the match must span the entire string from position 0 to the end. The garbage examples above all fail immediately because `^` demands the first character be a `\w`, and `$` demands the last character be a `\w` — no surrounding noise is permitted.

This is not an edge case. It is the single most common regex security and correctness bug in production code. When you write a validator, anchoring is not a nice-to-have — it is definitional.

### Alternation inside a validator

Combine the two rules:

```
^cat|dog$   — broken (precedence trap)
^(cat|dog)$ — correct (group scopes the alternation before the anchors apply)
```

The pattern `^(cat|dog)$` is your canonical template for "validate that the entire string is one of these exact options." You will use this shape — anchors wrapping a grouped alternation — constantly: validating that a status field is one of `active|inactive|pending`, that a method is one of `GET|POST|PUT|DELETE`, that a log level is one of `DEBUG|INFO|WARN|ERROR`.

### Zero-width assertions as a foundational concept

You have now seen three zero-width assertions: `^`, `$`, and `\b`. None of them consume a character. All of them test a condition at a position. This pattern — "test context without consuming" — recurs throughout the upper ladder.

At Rung 7, lookahead `(?=...)` says "I will succeed here only if this sub-pattern appears immediately ahead of the cursor — but I won't consume the characters of that sub-pattern." Lookbehind `(?<=...)` says the same thing in the backward direction. They are zero-width assertions that test an arbitrarily complex sub-pattern rather than a simple position property.

Everything you learn about anchors here transfers directly to lookarounds. The cursor model is identical. The zero-width property is identical. The composability — the fact that you can stack these assertions at the same position — is identical. Mastering anchors now means lookarounds at Rung 7 will feel like a natural extension rather than a new concept.

---

## The workflow (copy this)

Use this decision procedure every time you write a regex. Answer three questions before you type the first character of the pattern.

**Step 1: Am I searching or validating?**

- *Searching* (find occurrences of something within a larger string): anchors are optional and often wrong. `\bcat\b` in a log search is fine without `^` and `$`.
- *Validating* (confirm that an entire input conforms to a required shape): `^` and `$` are mandatory. No exceptions.

**Step 2: What is the unit of "whole string"?**

- Single-line input (one value, one field, one token): `^...$` with no flags.
- Multi-line input where you want to match whole lines: `^...$` with the multiline flag (`m`). This changes what `^` and `$` mean — they match at line starts/ends rather than string start/end. (Full treatment at Rung 6; just know the flag exists and that you need it deliberately.)

**Step 3: Does my alternation `|` have the right scope?**

- Write the pattern without `|` first.
- Add the alternatives.
- Ask: "Is the `|` alternating exactly the tokens I want?" If the alternatives are anything other than single tokens, wrap them in `(...)`.
- Re-read the anchored version and mentally simulate: does position 0 have to match the first token of my pattern? Does the last position have to match the last token? If both are yes, the anchoring is correct.

**Step 4: Word boundaries — do I need them?**

- Am I looking for a whole word, not a substring? Use `\b` on both sides of the word portion.
- Is my input entirely non-ASCII or mixed-script? Note the `\b` limitation and flag it for Rung 6.

**Step 5: Groups — scope check**

- Every quantifier applies to the token immediately before it. If you want a quantifier to apply to multiple tokens, they must be grouped.
- Every `|` splits the expression as wide as possible. If you want narrow alternation, group it.
- After writing the pattern, read it left to right and ask "what does this quantifier apply to?" and "what does this `|` separate?" If the answers surprise you, add groups.

---

## Produce the artifact

Three concrete patterns constitute this rung's handle. Build all three.

```
# Artifact 1: \b-anchored word match
# Goal: match the word "error" as a standalone word, not inside "terrorize" or "erroneously"

Pattern:   \berror\b

Test cases:
  "an error occurred"          → match    (error surrounded by spaces)
  "error: file not found"      → match    (error at start, followed by colon which is \W)
  "terrorizeerror"             → match    (error at the end: 'e' preceded by 'r' which is \w — wait, this FAILS \b before 'e' because the char before is \w)
  "terrorizeerror"             → no match (no word boundary before the 'e' in 'error' because it's preceded by 'e', a \w character)
  "terrorize error"            → match    (space before 'e' is \W, so there IS a boundary)
  "errorFile"                  → no match (\b after 'r' in 'error': 'F' is \w, so no boundary between them)

# Artifact 2: grouped-alternation validator
# Goal: accept exactly "cat" or "dog", reject everything else

Pattern:   ^(cat|dog)$

Test cases:
  "cat"          → match
  "dog"          → match
  "Cat"          → no match  (case-sensitive by default)
  "catalog"      → no match  (extra characters after 'cat')
  "hotdog"       → no match  (extra characters before 'dog')
  "cat or dog"   → no match  (space and extra text)
  ""             → no match  (empty string)

# Artifact 3: unanchored vs anchored validator — the garbage test
# Goal: validate a simplified token of the form WORD-digits

# BROKEN — unanchored:
Pattern (bad):   \w+-\d+

  "abc-123"                  → match  (correct)
  "abc-123 and more stuff"   → match  (WRONG — garbage after is accepted)
  "prefix abc-123"           → match  (WRONG — garbage before is accepted)
  "<script>abc-123</script>" → match  (WRONG — injection around valid core)

# FIXED — anchored:
Pattern (good):  ^\w+-\d+$

  "abc-123"                  → match  (correct)
  "abc-123 and more stuff"   → no match  (correct — $ rejects trailing garbage)
  "prefix abc-123"           → no match  (correct — ^ rejects leading garbage)
  "<script>abc-123</script>" → no match  (correct — ^ rejects the leading <)
```

---

## Pitfalls

**Pitfall 1: Forgetting anchors in a validator**
The tell: your test suite passes because you only tested clean inputs. In production, `"  valid_token  "` (with leading/trailing spaces), `"valid_token\nsome_other_line"`, or `"xyzvalid_tokenxyz"` all match when they should not. Fix: as a reflex, every time you write a regex whose purpose is "confirm this entire string is valid," type `^` first and `$` last, before filling in the middle.

**Pitfall 2: `^` and `$` behave differently under the multiline flag**
The tell: you add the `m` flag to handle multi-line text, and suddenly `^` matches at the start of every line, not just the start of the whole string — your "whole-string validator" now accepts any single line of a multi-line input as valid. Fix: understand the flag before you use it. If you need to validate each line individually, use `m` intentionally. If you need to validate the whole string, don't use `m`. The two modes are not interchangeable. Full treatment at Rung 6.

**Pitfall 3: Alternation precedence without grouping — `^cat|dog$`**
The tell: your pattern seems to match things it should reject, or rejects things it should accept, in an asymmetric way (one alternative works, the other doesn't). Fix: when in doubt, always group: `^(cat|dog)$`. Read the pattern out loud: "start, then cat-or-dog, then end." If you have to think about whether the `^` and `$` apply to both alternatives, add the group — the cost is two characters and the benefit is unambiguous semantics.

**Pitfall 4: `\b` on non-ASCII or punctuation-heavy text**
The tell: you use `\bword\b` on input that contains accented characters, Unicode letters, or emoji, and the boundary fires in unexpected places — `\bnaïve\b` may not match `naïve` as a whole word because `ï` may not be classified as `\w` in a plain ASCII engine, causing a spurious boundary inside the word. Fix: for ASCII-only data, `\b` is reliable. For Unicode text, check whether your engine supports a Unicode word boundary (often via a Unicode mode flag or `\p{L}` property escapes). Flag this as a Rung 6 concern and test explicitly with your actual input corpus.

**Pitfall 5: Confusing `\b` (word boundary) with `\b` (backspace)**
The tell: in some contexts — particularly inside character classes or in string literals in some languages — `\b` means the backspace control character (ASCII 0x08), not a word boundary. A bare `\b` in a pattern is a word boundary. A `\b` inside `[...]` is a backspace in several flavors. Fix: never write `[\b]` intending a word boundary inside a character class. Use word boundaries outside of character classes only. If you see unexpected match failures in a character class, check whether `\b` is being interpreted as backspace.

**Pitfall 6: `(ab)+` vs `ab+` — the grouping-scope confusion**
The tell: you want to match repeated pairs or multi-character units, but the quantifier is silently applying only to the last character in the sequence. `ab+` matches `abbb`, not `ababab`. Fix: before adding any quantifier to a multi-character sequence, ask: "do these characters form a unit I want to repeat?" If yes, wrap them: `(ab)+`. Make it a habit to say the pattern out loud: "`a` followed by one-or-more `b`" versus "one-or-more repetitions of `ab`."

---

## Terms used

- **Anchor**: a zero-width token fixing a match to a position — `^` (start of string/line) and `$` (end of string/line). Neither consumes a character; both assert a positional condition.

- **Word boundary (`\b`)**: a zero-width assertion matching the seam between a word character (`\w`) and a non-word character (`\W`), or the seam between the start/end of the string and a word character. Defined entirely by the engine's definition of `\w`, which is ASCII-only by default in many flavors.

- **Zero-width assertion**: a construct that tests a condition at a position without consuming any characters. `^`, `$`, and `\b` are the three zero-width assertions introduced at this rung. Lookaheads and lookbehinds (Rung 7) are the more powerful members of the same family.

- **Group**: parentheses `(...)` that bundle tokens so a quantifier or alternation applies to the whole unit rather than just the immediately preceding single token.

- **Alternation**: the `|` operator meaning "this or that." It has lower precedence than concatenation, so without grouping it splits the widest possible expressions on each side.

- **Precedence**: the rule determining how operators bind. Concatenation binds tighter than `|`, so `^cat|dog$` means `(^cat)|(dog$)`, not `^(cat|dog)$`.

- **Validation**: using an anchored pattern (`^...$`) to confirm an entire string conforms to a required shape, as opposed to searching for a match anywhere within a string.

- **Metacharacter**: a character with special meaning in a pattern — `^`, `$`, `.`, `*`, `+`, `?`, `[`, `]`, `(`, `)`, `{`, `}`, `|`, `\` — rather than matching itself.

- **Capture group**: a `(...)` group that records the substring it matched for later extraction. Every group introduced in this lesson is a capture group; Rung 5 introduces non-capturing groups `(?:...)` and named groups `(?<name>...)`.

- **Multiline flag (`m`)**: a setting that makes `^` and `$` match at the start and end of each line rather than only the start and end of the whole string. Covered fully at Rung 6; referenced here as the reason `^` and `$` are not unconditionally "whole string" anchors.

- **Literal**: a character in a pattern that matches itself. Most of `cat` in `^(cat|dog)$` is literals.

- **Shorthand class**: predefined abbreviations `\w` (word character), `\d` (digit), `\s` (whitespace), used in the artifact patterns above.

---

## Going deeper

**Read:**
The concepts of zero-width assertion, cursor position, and alternation precedence are explained in nearly every major regex tutorial. Jeffrey Friedl's *Mastering Regular Expressions* (O'Reilly) gives the deepest treatment of the engine model and is worth reading even if you only cover the first three chapters. The MDN JavaScript regex documentation, Python `re` module documentation, and PCRE2 manual all describe `^`, `$`, and `\b` behavior for their respective flavors — compare them side by side to notice where they agree and where they quietly diverge.

**Practice:**
Use regex101.com (or a similar interactive sandbox that shows match positions and a debugger panel). Build Artifact 1, 2, and 3 from this lesson. Then try to break them: feed edge cases (empty string, all-whitespace, Unicode letters, very long input). Observe where `\b` fires unexpectedly on non-ASCII input. Deliberately misplace the `^` and `$` and watch the garbage cases start matching. The visual debugger will show you the cursor stepping through positions — watch it skip `^` without moving forward in the input.

**Bridge to Rung 5:**
Every `(...)` group you have written in this lesson silently does double duty: it also *captures* the text that it matched. When you write `^(cat|dog)$` against the input `"dog"`, the engine records the substring `"dog"` in capture group 1. You have not used that captured text yet — but at Rung 5, capturing is the whole point. You will learn to extract data out of a match using numbered captures (`$1`, `\1`) and named captures (`(?<name>...)`), suppress capturing when you just want grouping via non-capturing groups `(?:...)`, and reference an earlier group's matched text inside the same pattern using backreferences. Everything about groups you learned here carries forward; Rung 5 simply adds the data-extraction layer on top of what is already a scoping mechanism.
