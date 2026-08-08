# Lookahead, Lookbehind, and Zero-Width Assertions

> **The invisible checkpoint**: A lookaround tests whether a condition is true at a position — without moving the cursor a single character forward or back.

**Tier:** Advanced  ·  **Lesson handle:** A validation pattern using two or more stacked lookaheads (require-a-digit and require-an-uppercase without fixing position), a negative-lookbehind pattern matching a token only when not preceded by a given character, and a note on engine support and width restrictions.

---

## Intuition

Picture a detective walking a hallway. Every time she wants to check a room, she has two choices. She can walk through the door — which takes time, uses energy, and means she's now inside the room. Or she can crack the door, peer inside, nod or shake her head, and then step back to exactly the spot she left from. The hallway position never changed. No evidence was moved. She just has information about what's in that room.

Lookaheads and lookbehinds are the crack-the-door version of regex matching. The engine pauses at a cursor position in the string, checks a sub-pattern in one direction or the other, and then — regardless of whether that check passes or fails — the cursor does not move. The characters the lookaround examined are not "consumed." They are not part of the match result. They are not handed to a capture group (unless you explicitly place one inside the lookaround). They are simply information: yes or no, the condition is met.

This is what "zero-width" means. The assertion has no width in the match. It occupies zero characters. A successful `(?=\d)` at position 5 of a string leaves the cursor still sitting at position 5. Whatever the real pattern does next starts consuming from position 5, not position 6.

The intuition that unlocks everything: you can stack multiple zero-width assertions at the same position. They all peer out from the same spot. None of them moves the cursor. So you can ask, simultaneously, "is there a digit somewhere ahead of me?" AND "is there an uppercase letter somewhere ahead of me?" AND "am I not currently standing right after a dollar sign?" — all before the pattern takes a single real step forward. That is a level of conditional expressiveness that character-eating patterns simply cannot reach, because a character-eating pattern can only ask questions about what it has already consumed.

---

## What's Actually Happening

### The zero-width family recap

You already know anchors from rung 4. The caret `^` and dollar `$` test position — start-of-string, end-of-string — without consuming anything. The word boundary `\b` tests the seam between a word character and a non-word character, again without consuming. These are all zero-width assertions. They are questions the engine asks about the current position. They contribute nothing to the match's length.

Lookaheads and lookbehinds extend this family. They are not just questions about position (am I at the start?), but questions about the content on either side of the cursor (what does the string look like ahead from here? what does it look like behind me?). That is a strictly more powerful instrument than a position-only check, and it opens up a whole class of patterns that are otherwise awkward or impossible.

### Positive lookahead: (?=...)

The syntax `(?=pattern)` means: at the current cursor position, try to match `pattern` starting here. If it succeeds — the content ahead matches — the overall assertion passes, and the cursor stays where it is. If it fails, the overall assertion fails, potentially triggering backtracking in the surrounding pattern.

Consider the string `foobar`. At position 0, `(?=foo)` passes — the content ahead is `foo`. At position 3, `(?=foo)` fails — the content ahead is `bar`. In neither case does the engine advance the cursor as a result of the lookahead.

The most common use: require something to exist somewhere in a substring without specifying exactly where. `(?=.*\d)` at position 0 asks "is there at least one digit anywhere from here to the end of the string?" The `.*` is doing the work of scanning ahead, but the whole thing is wrapped in a lookahead, so after the check the cursor is still at position 0.

### Negative lookahead: (?!...)

Flip the logic: `(?!pattern)` passes when `pattern` does NOT match ahead. It is the assertion of absence rather than presence.

`(?!\d)` at position 5 passes if the character at position 5 is not a digit. It fails if it is. Again, zero characters are consumed either way.

A typical use: exclude a word from a match. `\b(?!stop\b)\w+` would match any whole word except the literal word "stop". The `(?!stop\b)` fires at the start of each potential word match and rejects any word that begins with "stop". The word boundary `\b` at the end of the exclusion prevents "stopping" from being wrongly excluded — `stop` followed by `ping` does not match `stop\b`.

### Lookbehind: (?<=...) and (?<!...)

Lookbehind is the mirror image. Instead of peering ahead from the cursor, it peers behind — at text the cursor has already passed over.

`(?<=pattern)` is positive lookbehind: the current position passes if `pattern` ends exactly at this cursor position, i.e., if the text immediately behind the cursor matches. `(?<!pattern)` is negative lookbehind: the current position passes if that text does NOT appear immediately behind.

Example: you want to match a number that represents a plain quantity, not a currency amount. You want `42` to match, but not `$42`. The pattern `(?<!\$)\d+` says: match one or more digits, but only at a position where the character immediately behind is not a dollar sign. On the string `costs $42 or maybe 42 coins`, the second `42` matches; the first does not.

The lookbehind only examines the text immediately behind the cursor at match time. "Immediately behind" is key: `(?<!\$)\d+` would still reject `$42` but would happily match the `2` in `$42` starting at position 3 (since the character immediately behind position 3 is `4`, not `$`). If you need to reject the entire number after a dollar sign, you need to be precise: anchor to a word boundary or use a more complete pattern.

### The password example: stacking conditions at one position

The canonical demonstration of lookahead stacking is password validation. A password must be at least 8 characters, contain at least one digit, and contain at least one uppercase letter. You do not care where in the string the digit and uppercase appear — they just have to be somewhere.

```
^(?=.*\d)(?=.*[A-Z]).{8,}$
```

Dissect this:

- `^` — anchor at start of string.
- `(?=.*\d)` — lookahead from position 0: is there a digit anywhere in the string from here forward? The `.*` matches any characters until a `\d` is found. If no digit exists, this fails and the whole pattern rejects.
- `(?=.*[A-Z])` — lookahead from position 0 (cursor still at 0!): is there an uppercase letter anywhere from here forward? Same structure.
- `.{8,}` — now the cursor actually moves: match 8 or more of any character.
- `$` — anchor at end.

Both lookaheads fire from position 0, before a single real character is consumed. The `.*` inside each lookahead scans ahead as far as needed, but when the lookahead exits, the cursor snaps back. So both conditions are evaluated against the full string, independently, from the same starting position. Then `.{8,}` does the actual work of confirming length and consuming the string.

You could add a third condition with no structural changes: `^(?=.*\d)(?=.*[A-Z])(?=.*[^a-zA-Z0-9]).{8,}$` — now also requiring at least one non-alphanumeric character. Each additional requirement is just another lookahead prepended at position 0. They compose cleanly. A normal character-eating pattern would need to enumerate every possible ordering of the required characters, which grows factorially and becomes unreadable fast.

### Context-sensitive splitting and replacing

Lookarounds shine in substitution contexts where you want to split or insert at a boundary that is defined by context, not by a character you want to consume.

Suppose you want to split a CamelCase string into words: `CamelCaseWord` → `Camel Case Word`. The split should happen wherever a lowercase letter is immediately followed by an uppercase letter. The problem: a simple split on `[a-z][A-Z]` would eat those two characters, and they belong to the words, not the gap between them.

The lookaround version: split on `(?<=[a-z])(?=[A-Z])`. This matches the zero-width position between a lowercase and an uppercase letter. The lookbehind confirms a lowercase letter ends just before this position; the lookahead confirms an uppercase starts just after. The split lands exactly in the seam, consuming nothing. Both letters stay in their respective tokens.

```js
"CamelCaseWord".split(/(?<=[a-z])(?=[A-Z])/);
// => ["Camel", "Case", "Word"]  — both boundary letters survive intact
```

Similarly in replacement: inserting a comma every three digits in a large number without consuming the digits themselves. The position before each group of three digits can be asserted with a lookahead like `(?=(\d{3})+$)` while a lookbehind `(?<=\d)` ensures there is a preceding digit (to avoid inserting a leading comma).

### The portability caveat: engine support and width restrictions

This is where the lesson gets a firm warning label.

Lookahead — both positive and negative — is broadly supported across major engines: JavaScript, Python, Java, PCRE, .NET, Ruby. If your engine supports PCRE-style regex at all, lookahead is almost certainly available.

Lookbehind is a different story. Support is engine-dependent, and within supported engines, there are width restrictions that vary.

**Fixed-width lookbehind** is the most portable form. The pattern inside the lookbehind matches a fixed number of characters — no quantifiers with variable length. `(?<=\$)` is fixed-width (one character). `(?<=USD)` is fixed-width (three characters). Most engines that support lookbehind at all support fixed-width.

**Variable-width lookbehind** — using quantifiers like `\d+`, `.*`, `(foo|foobar)` inside the lookbehind — is where engines diverge sharply.

- **PCRE / PHP**: supports variable-width lookbehind up to a practical limit; some versions are more permissive than others.
- **.NET**: genuinely supports arbitrary variable-width lookbehind, including unbounded quantifiers inside the lookbehind. This is one of .NET's more distinctive regex features.
- **Python `re`**: lookbehind must be fixed-width. `(?<=\d+)` raises an error.
- **Python `regex` module** (third-party): supports variable-width lookbehind.
- **JavaScript (ECMAScript 2018+)**: lookbehind was added in ES2018 (not available in older environments). Variable-width lookbehind is generally supported in modern V8-based engines, but confirm the target runtime.
- **Java**: supports fixed-width lookbehind and some variable-width cases; behavior can be version-dependent.
- **Go `regexp`**: uses RE2 semantics, which does not support lookaheads or lookbehinds at all. If you write Go and reach for a lookaround, you will get a compile-time error from the `regexp` package.

The takeaway: before deploying a pattern with lookbehind, check two things — (1) does the target engine support lookbehind at all, and (2) if your lookbehind uses a quantifier, is variable-width supported? For maximum portability, keep lookbehinds fixed-width. If you are writing for a known single environment like Python or Java, check the specific docs for that version.

### When to reach for a lookaround vs. when not to

Lookarounds are not always the right tool. They are the right tool when the condition is about context that should not appear in the match result, or when you need to stack multiple independent conditions at a single position.

They are the wrong tool when a simpler structure already works. `\b\w+(?=ing)\w*` — match a word that contains "ing" somewhere — is more confusing than just matching the word and testing programmatically. The lookaround buys you nothing there; it adds cognitive overhead without removing a real problem.

Reach for a lookaround when:
- You need to assert the presence or absence of a context character without including it in the match.
- You need multiple independent requirements that do not have a fixed positional relationship (like the password constraints).
- You are splitting or replacing at a logical boundary defined by the characters on either side, and you want to keep both characters.

Step back from a lookaround when:
- The condition could be expressed with anchors, character classes, or a simple structural pattern.
- You would be nesting lookaheads several levels deep; that is usually a sign the regex is solving the wrong problem.
- You are in an RE2 or POSIX environment where lookaheads do not exist.

---

## The Workflow (copy this)

1. **Identify the condition that does not belong in the match.** Ask: "Is there something about the context — what comes before or after — that must be true, but I do not want that context to appear in the match result or be consumed?"

2. **Choose direction.** If the condition is about what comes after the cursor at the match point: lookahead. If it is about what comes immediately before: lookbehind.

3. **Choose polarity.** If the condition must be present: positive (`(?=...)` / `(?<=...)`). If it must be absent: negative (`(?!...)` / `(?<!...)`).

4. **Write the lookaround sub-pattern.** Keep it as simple as possible. For "there is at least one digit anywhere ahead," use `(?=.*\d)`. For "not immediately preceded by a dollar sign," use `(?<!\$)`.

5. **Place the lookaround.** Lookaheads almost always go at the spot in the pattern where you want the condition to be true — often at the start of the overall pattern for global requirements, or immediately before the token the condition governs. Lookbehinds go immediately before the token they gate.

6. **Stack additional lookaheads if needed.** Each one fires at the same position, independently. Order does not affect the final match, but putting the most likely-to-fail condition first can help the engine short-circuit faster.

7. **Check engine support.** If you are using lookbehind with a variable-length sub-pattern, check your target engine's documentation. If targeting a Go or POSIX environment, remove all lookarounds and rewrite.

8. **Test on both valid and invalid cases.** For a stacked-lookahead validation, test strings that fail each condition individually, not just a string that fails all of them. Each lookahead leg needs its own rejection test.

---

## Produce the Artifact

```
# Artifact: stacked-lookahead validation + negative lookbehind

# --- PATTERN 1: Stacked lookahead validation (password-style) ---
#
# Validates that a string:
#   - Contains at least one digit
#   - Contains at least one uppercase letter
#   - Is at least 8 characters long
#
# ^                  anchor at start
# (?=.*\d)           lookahead: digit exists somewhere
# (?=.*[A-Z])        lookahead: uppercase exists somewhere
# .{8,}              consume: 8+ characters of any kind
# $                  anchor at end
#
Pattern: ^(?=.*\d)(?=.*[A-Z]).{8,}$

Test cases:
  PASS  "Password1"       — has uppercase P, has digit 1, length 9
  PASS  "abc1DEFGH"       — has digit 1, has uppercase D/E/F/G/H, length 9
  FAIL  "password1"       — no uppercase
  FAIL  "PASSWORD"        — no digit
  FAIL  "P1short"         — too short (7 chars)


# --- PATTERN 2: Negative lookbehind — match digits not preceded by $ ---
#
# Matches a run of digits that does NOT immediately follow a dollar sign.
# Useful for: extract plain quantities but not currency values.
#
# (?<!\$)    lookbehind: the character immediately before is NOT $
# \d+        consume: one or more digits
#
Pattern: (?<!\$)\d+

Test cases (input: "costs $42 but weighs 42 grams and is item #100"):
  NO MATCH  "$42"   — preceded by $
  MATCH     "42"    (grams quantity)
  MATCH     "100"   — preceded by #, not $

ENGINE SUPPORT NOTE:
  - Lookahead (?=...) / (?!...):  available in PCRE, Python re, JavaScript, Java, .NET, Ruby.
  - Lookbehind (?<=...) / (?<!...):
      - Fixed-width (e.g., (?<!\$)): broadly supported in the engines above.
      - Variable-width (e.g., (?<=\d+)): supported in .NET broadly;
        Python re raises an error (use third-party `regex` module);
        JavaScript requires ES2018+ (V8-based runtimes are fine, IE is not);
        PCRE supports it with some limits.
      - Go regexp (RE2): NO lookbehind (and no lookahead). Rewrite required.
      - POSIX ERE: NO lookahead or lookbehind. Rewrite required.
  Always check your target engine's documentation before deploying variable-width lookbehind.
```

---

## Pitfalls

**Pitfall 1: Assuming lookbehind is universally available**

The tell: you write a lookbehind pattern, test it in your local Python or JavaScript environment, and then deploy to a service running Go or a POSIX `grep`. It blows up at runtime — or silently produces no matches because the pattern failed to compile.

Fix: add an engine-support check to your pattern-writing checklist. Any time you write `(?<=` or `(?<!`, ask: what engine will run this? Is lookbehind supported? If the deployment environment is unknown, document the requirement explicitly.

**Pitfall 2: Variable-width lookbehind in a fixed-width-only engine**

The tell: your lookbehind contains a quantifier — `(?<=\d+)`, `(?<=[A-Z]*)`, `(?<=foo|foobar)` where the alternatives differ in length. In Python's `re`, this raises `error: look-behind requires fixed width pattern`. In Java it may work or silently misbehave depending on version.

Fix: If you need variable-width lookbehind in Python, switch to the third-party `regex` module (a drop-in replacement). If you are stuck with `re`, restructure: move the variable-width part into a capturing group that precedes the main pattern, then extract the relevant portion from the match, rather than asserting it as a lookbehind.

**Pitfall 3: Confusing assertion (no consume) with capture (consumes)**

The tell: you want to extract a word that appears after "Name:" and you write `(?<=Name:)(\w+)`. You are confused when you get the word but nothing else — or when you try to write `(?<=Name:\s*)(\w+)` and Python rejects it. The deeper confusion is writing `(Name:)(\w+)` and expecting the first group to not consume the colon — but of course it does.

Fix: burn in the distinction. Anything inside a lookaround is a test; it produces no output and consumes no input, regardless of how complex it is. Anything inside a regular group is a match; it consumes input and records capture. If you want context in the result, use a regular group. If you want context as a condition without it appearing in the result, use a lookaround.

**Pitfall 4: Performance of repeated lookaheads with `.*` on long strings**

The tell: you stack several `(?=.*\d)(?=.*[A-Z])(?=.*[!@#])` conditions and apply the pattern in a loop over thousands of long strings. The match is noticeably slow. Each `.*` inside each lookahead scans from position 0 potentially to the end of the string. With three lookaheads on a 10,000-character string and a pathological input, this is three full string scans just for the assertions, before the real pattern even starts.

Fix: for validation tasks on long strings, consider splitting the check. Run the structural pattern (`.{8,}`) separately from the lookahead assertions, or run the lookaheads once from a known start anchor. Alternatively, for pure validation, pre-compute individual character-class checks programmatically in the host language rather than stacking regex assertions — especially when you control the code and the readability gain is marginal. Lookaheads are not free; each one is a sub-match attempt that can internally backtrack.

**Pitfall 5: Using a lookaround where a simpler pattern is clearer**

The tell: a colleague reads your pattern and asks why there is a `(?=...)` in there. You explain the logic, and they point out that a straightforward character class or a slightly restructured pattern achieves the same thing with less complexity.

Fix: apply the simplicity test. Could this be expressed as a character class? A non-capturing group? A two-step operation in the host language (match, then test a property of the match)? Lookarounds are powerful but they are also a readability cost. If the simpler form expresses the intent equally well, use it. Reserve lookarounds for the cases where they genuinely eliminate a combinatorial mess — like the stacked-condition validation above — rather than reaching for them by default once you have learned them.

**Pitfall 6: Negative lookahead without a word boundary, causing partial-match confusion**

The tell: you write `(?!foo)\w+` expecting to match any word that is not "foo". But it matches `foobar` because `(?!foo)` at position 0 of "foobar" does fail (there is "foo" ahead), but at position 1 of "foobar" the lookahead passes (the text ahead is "oobar", not "foo"), so the engine backtracks and finds a match starting at position 1. Or you use it anchored but forget that `(?!foo)` does not mean "this word is not foo" — it means "foo does not start at this position."

Fix: pair negative lookaheads with word boundaries and end-of-token assertions to make the exclusion precise. `\b(?!foo\b)\w+` is the correct form: the outer `\b` ensures you start at a word boundary, `(?!foo\b)` excludes the exact word "foo" (not words that start with "foo"), and `\w+` matches the word.

---

## Terms Used

- **Zero-width assertion**: a construct that tests a condition at a position without consuming any characters — anchors, word boundaries, and lookarounds all belong to this family.
- **Lookahead**: a zero-width assertion `(?=...)` (positive) or `(?!...)` (negative) that tests whether a sub-pattern does or does not appear ahead of the current cursor position.
- **Lookbehind**: a zero-width assertion `(?<=...)` (positive) or `(?<!...)` (negative) that tests what appears immediately behind the current cursor position; support and width limits vary sharply by engine.
- **Anchor**: a zero-width token fixing a match to a position — `^` (start of string/line) and `$` (end of string/line); part of the same zero-width family as lookarounds.
- **Word boundary (`\b`)**: a zero-width assertion matching the seam between a word character and a non-word character or string edge.
- **Capture group**: a `(...)` group that records the substring it matched; contrast with a lookaround, which tests but does not record or consume.
- **Non-capturing group**: `(?:...)`, which groups tokens for quantifiers or alternation without recording a capture; different from a lookaround because it still consumes characters.
- **Metacharacter**: a character with special meaning in a pattern — lookaround delimiters `(?=`, `(?!`, `(?<=`, `(?<!` are metacharacter sequences.
- **Flavor**: a particular engine's dialect of regex (PCRE, JavaScript, Python re, Go RE2, .NET, Java) with its own feature subset; lookbehind support is one of the starkest differences between flavors.
- **RE2-family engine**: a backtracking-free engine (e.g., Go's `regexp`) that guarantees linear-time matching but does not support lookaheads, lookbehinds, or backreferences.
- **Fixed-width lookbehind**: a lookbehind whose sub-pattern matches a known, constant number of characters — the most portable form of lookbehind.
- **Variable-width lookbehind**: a lookbehind whose sub-pattern can match differing numbers of characters; supported in .NET broadly, partially in PCRE and JavaScript (ES2018+), unsupported in Python `re` and Go `regexp`.
- **Backtracking**: the engine giving back already-matched characters and trying alternatives when a match attempt fails further along; each lookahead containing `.*` has its own internal backtracking budget.
- **Validation**: using an anchored pattern (`^...$`) to confirm an entire string conforms to a required shape; stacked lookaheads are a clean way to express multi-constraint validation.
- **Greedy**: the default quantifier behavior of matching as much as possible; the `.*` inside a lookahead is greedy and will scan to the end of the string before backtracking to find the required character.

---

## Going Deeper

**Read:** the documentation for your primary language's regex engine — specifically the section on lookbehind — and note whether it lists "fixed-width only," "variable-width supported," or no lookbehind at all. This single piece of knowledge will save you more debugging time than almost anything else at this rung.

**Practice:** take the stacked-lookahead password pattern and add a third condition: at least one character from the set `[!@#$%^&*]`. Then test it against ten strings, making sure you have at least one case that fails each of the three conditions in isolation. This ensures you are actually testing all three assertions rather than one incidentally passing because another condition happened to be met.

**Practice:** write a pattern that splits a dot-notation string like `version.major.minor.patch` at each dot using a lookbehind and a lookahead so neither the dot nor the surrounding letters are consumed. Compare this to a split on `\.` and observe how the zero-width version differs in the resulting tokens.

**Bridge to rung 8:** Lookaheads with `.*` inside them are, in a well-behaved input, harmless. But you have now introduced sub-patterns with their own internal quantifiers and backtracking. When the engine hits crafted input that almost-but-not-quite satisfies an inner quantifier, that internal backtracking can multiply with the outer pattern's backtracking — sometimes catastrophically. Rung 8 is about exactly this failure mode: how nested quantifiers produce exponential time on adversarial input, what a ReDoS vulnerability looks like in practice, and the concrete techniques — atomic groups, possessive quantifiers, input bounds, or a linear engine — that prevent it. After rung 7, you have the full expressive power of the major regex features; rung 8 is about using that power without handing an attacker a CPU-exhaustion weapon.
