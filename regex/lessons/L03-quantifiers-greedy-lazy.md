# Rung 3 — Quantifiers and Greedy-vs-Lazy

> **The engine defaults to maximum appetite**: quantifiers grab as much as they can and hand pieces back only when forced — knowing this one fact defuses the most common class of regex bugs.

**Tier:** Novice  ·  **Lesson handle:** A side-by-side demonstration of `<.*>` vs `<.*?>` over the input `<a><b>`, annotated with the captured spans and the moment backtracking fires, plus one pattern using an explicit `{n,m}` count.

---

## Intuition

Picture a seven-year-old at a birthday party standing in front of a bowl of wrapped candy. The rule is: *take as many as you want, but you must leave at least some for your little sister.* What does the kid do? They sweep their arm across the bowl and take everything in one motion. Then their parent taps them on the shoulder and says "that's too many" — so the kid puts one piece back. Still too many? One more piece back. And again, until the parent nods.

That is a greedy quantifier. It grabs the maximum possible on the first lunge. Then it hands pieces back one at a time — *backtracks* — only when the overall match would fail without doing so. The kid is not stupid; they are following a perfectly rational local strategy: start at maximum and retreat only under pressure.

Now picture the kid's little sister, who is shy and unsure. She takes one piece, glances at her parent, takes another only when they nod, and stops the moment permission is withheld. That is a lazy quantifier. She expands one step at a time and stops as soon as the overall match succeeds.

Neither child is wrong. They are answering different questions. The greedy kid answers: "how much can I have?" The shy sister answers: "how little do I need?" When you understand which question your pattern is actually asking, choosing the right quantifier becomes obvious.

The reason this matters beyond party candy is that the greedy default produces astonishing bugs when your target text contains multiple occurrences of the delimiter you think the quantifier will stop at. The engine does not know what a "tag" is. It sees characters. And on the first lunge it will happily sail past every `>` it encounters until it hits the last one — leaving you with a match you never intended.

---

## What's actually happening

### The quantifier zoo

Every quantifier modifies the token immediately to its left: a literal character, a dot, a shorthand class like `\d`, or a character class like `[a-z]`. That token is called the *quantified atom*. The quantifier says how many times that atom must appear for the position to count as a match.

**`*` — zero or more.** The most permissive quantifier. The atom is entirely optional; the quantifier matches even if the atom appears zero times. This is why `a*` matches the empty string: zero repetitions of `a` is valid. The engine will match as many as it can find, but it will never refuse to match because there are none.

**`+` — one or more.** Like `*` but requires at least one occurrence. `a+` will not match the empty string or a string with no `a`. In practice `+` is more useful than `*` for most data patterns because "zero instances" is usually a logic error you want to surface rather than silently accept.

**`?` — zero or one.** Makes the atom optional: either it appears exactly once or not at all. You use this for genuinely optional pieces: `colou?r` matches both `color` and `colour`. Note carefully that `?` has two distinct jobs: it is a standalone quantifier (zero-or-one) AND it is the *laziness modifier* appended to another quantifier (`*?`, `+?`, `??`). This dual personality is one of the pitfalls discussed later.

**`{n}` — exactly n times.** The atom must appear exactly that many times, no more, no fewer. `\d{4}` matches exactly four digits. This is the most precise quantifier and the one you should reach for when you know the exact length of a field.

**`{n,}` — n or more times.** A lower bound with no upper bound. `\d{3,}` matches any run of three or more digits. The comma is mandatory; `{3}` and `{3,}` are different patterns.

**`{n,m}` — at least n, at most m times.** A bounded range. `\d{2,4}` matches two, three, or four digits. The greedy engine will always try to match `m` first and backtrack toward `n` if the overall match requires it.

All six of these are greedy by default. Append `?` to any of them to make it lazy: `*?`, `+?`, `??`, `{n}?` (trivially lazy since `{n}` has no range), `{n,}?`, `{n,m}?`.

### The greedy contract: grab max, backtrack under pressure

When a greedy quantifier fires, the engine performs the following sequence in order:

1. Advance through the input, matching the atom as many times as possible. The engine does not think ahead; it just keeps consuming until the atom no longer matches. Call this position P.
2. Attempt to match the rest of the pattern from P.
3. If the rest succeeds, done — the whole match succeeds.
4. If the rest fails, *backtrack*: give up one repetition (move from P back one atom's width) and try the rest of the pattern again from the new position.
5. Repeat step 4 until either the rest succeeds or there are no repetitions left to give back (in which case the overall match fails at this starting position).

The critical insight is step 1: the engine commits to maximum greedily, sight unseen. It has no lookahead at this stage. The backtracking in steps 4-5 is the correction mechanism, but it only fires after the initial overreach.

```mermaid
flowchart TD
    A["Match the atom as many times as possible<br/>(commit to position P)"] --> B{"Does the rest of the<br/>pattern match from P?"}
    B -->|Yes| C["Match succeeds"]
    B -->|No| D{"Any repetitions left<br/>to give back?"}
    D -->|Yes| E["Backtrack one repetition<br/>(retreat from P)"]
    E --> B
    D -->|No| F["Match fails at this<br/>starting position"]
```

*The greedy engine's backtrack loop: commit to the maximum first, retreat one repetition at a time only when the rest of the pattern demands it.*

This is cheap when the input is short and the pattern is simple. It becomes expensive when quantifiers can nest or overlap — that cost is the subject of Rung 8. For now, understand the shape: commit forward, retreat under pressure.

### The lazy contract: grab min, expand under pressure

A lazy quantifier inverts the order:

1. Match the atom the minimum number of times (zero for `*?` and `??`, one for `+?`, n for `{n,m}?`). Call this position P.
2. Attempt to match the rest of the pattern from P.
3. If the rest succeeds, done.
4. If the rest fails, *expand*: match one more repetition of the atom and try the rest again.
5. Repeat step 4 until either the rest succeeds or the atom no longer matches.

The lazy engine expands forward reluctantly, one step at a time. It stops the moment the whole match can succeed, which means it finds the *shortest* possible match that satisfies the overall pattern.

### The canonical bug: `<.*>` over `<a><b>`

This example belongs in a museum because it cleanly demonstrates everything.

Input: `<a><b>`

Pattern: `<.*>`

Walk through the greedy execution:

- The engine finds `<` at position 0. Match.
- `.*` fires. It grabs everything it can: `a><b>`. The cursor is now past the final `>`, at the end of the string.
- The engine needs to match `>` but is at the end. Fail.
- Backtrack: give up the final character, `>`. Now `.*` covers `a><b`. Cursor at `>`.
- Try matching `>`. It matches!
- Overall match: `<a><b>` — the entire input from `<` at position 0 to `>` at position 5.

The engine matched a span that crosses the boundary between two separate tags. If you were trying to extract individual tags, you got exactly the wrong thing.

Now the lazy version:

Pattern: `<.*?>`

- The engine finds `<` at position 0. Match.
- `.*?` fires with minimum repetitions: zero. Cursor stays after `<`, at position 1.
- Try matching `>` at position 1. The character is `a`. Fail.
- Expand: match one more character, `a`. Cursor at position 2.
- Try matching `>` at position 2. The character is `>`. Match!
- Overall match: `<a>` — the shortest valid tag.

If you then advance and run again (using the global flag, Rung 6), you get `<b>` next. You extracted the two tags individually.

### Greediness is not a bug — it is a choice

It is tempting to conclude "greedy bad, lazy good" from the canonical example. That conclusion is wrong. Greedy is correct for a wide range of patterns. If you are matching a run of digits at the start of a log line and you want the entire number, greedy is exactly right: `\d+` should consume all contiguous digits. A lazy `\d+?` would match only the first digit and stop, producing wrong results.

The right question is: *what boundary marks the end of the thing I want to match?*

- If the boundary is a specific delimiter character that cannot appear inside the thing (like `>` cannot appear inside a well-formed HTML attribute value, in a simplified model), a **negated character class** is often the cleanest answer: `<[^>]*>` uses `[^>]*` — zero or more non-`>` characters — and is both correct and unambiguous. It does not need lazy evaluation at all.
- If the thing can contain the delimiter but should stop at the *first* occurrence, lazy is the right tool.
- If the thing should consume everything up to the *last* occurrence, greedy is the right tool (rare, but it comes up when dealing with trailing delimiters).

Lazy is slower than greedy in the average case because the engine must expand repeatedly rather than backtrack from one initial position. The difference is usually negligible at human-scale input sizes, but it is a reason not to default to lazy everywhere "just to be safe."

### Backtracking: a foreshadowing

The backtracking mechanism described above is linear for simple patterns. The engine tries one direction, retreats, tries again. But when you have nested quantifiers — a quantifier inside a quantifier — the number of paths to explore can grow exponentially. The crafted-input attack that exploits this is called ReDoS. Rung 8 covers it in depth. For now, just hold this seed: backtracking is the engine's correction mechanism, and quantifier nesting is where it can turn catastrophic.

### Brace counts and practical sizing

`{n,m}` is underused by beginners who reach for `+` or `*` by habit. When you know the shape of a field, brace counts make patterns self-documenting and safer:

- A four-digit year: `\d{4}` refuses to match `99` or `10000`.
- A North American phone area code: `\d{3}` is precise.
- A password between 8 and 64 characters: `\S{8,64}` bounds the match.

The off-by-one trap: `{n,m}` is inclusive on both ends. `{2,4}` matches 2, 3, or 4 — not "up to but not including 4." Many people write brace counts expecting exclusive upper bounds because programming languages like Python use exclusive ranges. Regex does not.

---

## The workflow (copy this)

Use this decision procedure every time you write a quantifier.

**Step 1: Identify the atom.**
What is the thing being repeated? A single character, a dot, a character class, or (after Rung 4) a group? Name it explicitly before adding a quantifier.

**Step 2: Count the required repetitions.**
Is there a known exact count? Use `{n}`. Is there a known bounded range? Use `{n,m}`. Is there a known lower bound only? Use `{n,}` or the shorthand (`+` for one or more, `*` for zero or more).

**Step 3: Ask the boundary question.**
"What character or pattern marks the end of the thing I am trying to match?" If the answer is a specific character that cannot appear inside the match, use a negated class instead of a quantifier. If the answer is "the first occurrence of the delimiter," use lazy. If the answer is "the last occurrence" or "consume as much as I can," use greedy.

**Step 4: Spell out the expected match span.**
Before running the pattern, write down: given this specific input, the match should start at character X and end at character Y, covering exactly this substring. This forces you to think concretely.

**Step 5: Test with a minimal example that includes the edge case.**
For a lazy pattern, include input with multiple occurrences of the delimiter. For a greedy pattern, include input where the atom could match more than you intend. Confirm the span, not just whether the match succeeded.

**Step 6: If surprised, trace the greedy/lazy logic by hand.**
Write out what the engine does: where does the initial grab land? What causes the first backtrack or expansion? Tracing one example by hand cements the mental model faster than running a dozen tests.

---

## Produce the artifact

The artifact for this rung is a side-by-side span comparison. Reproduce this comment block in your notes or a scratch file, fill in the blank lines as you run the patterns, and save it as your reference.

```
# Greedy vs. Lazy span comparison — Rung 3 artifact
# Input string (6 characters, 0-indexed):
#   Index:  0 1 2 3 4 5
#   Char:   < a > < b >

INPUT = "<a><b>"

# --- Pattern A: greedy ---
PATTERN_A = "<.*>"

# Trace:
#   1. '<' matches at index 0.
#   2. '.*' (greedy) consumes 'a><b>' — cursor at index 6 (end of string).
#   3. '>' needed; end of string. Backtrack.
#   4. Give back '>': '.*' now covers 'a><b', cursor at index 5.
#   5. '>' at index 5 matches.
# Match span: [0, 6)  →  matched text: "<a><b>"

# --- Pattern B: lazy ---
PATTERN_B = "<.*?>"

# Trace:
#   1. '<' matches at index 0.
#   2. '.*?' (lazy) matches zero characters — cursor at index 1.
#   3. '>' needed; index 1 is 'a'. Fail. Expand.
#   4. '.*?' matches 'a' — cursor at index 2.
#   5. '>' at index 2 matches.
# Match span: [0, 3)  →  matched text: "<a>"
# (Running globally, next match: [3, 6) → "<b>")

# --- Pattern C: negated class (often better than lazy) ---
PATTERN_C = "<[^>]*>"

# Trace:
#   1. '<' matches at index 0.
#   2. '[^>]*' matches 'a' (stops before '>'): cursor at index 2.
#   3. '>' at index 2 matches.
# Match span: [0, 3)  →  matched text: "<a>"
# Same result as lazy, but no backtracking/expansion at all.

# --- Pattern D: brace count ---
PATTERN_D = "\d{2,4}"
# Over input "Year: 2024 or 99 or 123456"
# Matches: "2024" (4 digits, max consumed greedily)
#          "99"   (2 digits)
#          "1234" (greedy takes 4; leaves "56" unmatched by this instance)
# Note: "56" is a separate match if you run globally.
```

---

## Pitfalls

**Pitfall 1: Assuming greedy will stop at the natural delimiter.**
The tell: your match spans from the first opening delimiter all the way to the last closing delimiter in the input, crossing everything in between. You wrote `".*"` to match a quoted string and got a match from the first `"` to the very last `"` on the line.
Fix: Either use a lazy form (`".*?"`) or — often better — use a negated class (`"[^"]*"`) to explicitly say "match any character that is not a closing quote." The negated class is faster and is unambiguous about intent.

**Pitfall 2: Confusing the two jobs of `?`.**
The tell: you write `\d+?` expecting it to mean "one or more digits, optionally" and are confused when it matches only a single digit. Or you write `colou?r?` intending lazy behavior on `colo` and are surprised it still behaves greedily.
Fix: Memorize the two roles. Standalone `?` after an atom means "zero or one." Trailing `?` after another quantifier (`*?`, `+?`, `{n,m}?`) means "lazy." They look similar but are entirely different operations. When in doubt, read aloud: "`\\d+?`" is "one-or-more digits, lazily."

**Pitfall 3: Using lazy everywhere as a blanket safety measure.**
The tell: a codebase where every `.*` has been changed to `.*?` "just to be safe," even in patterns where it produces wrong results or unnecessary expansion overhead.
Fix: Apply the boundary question from the workflow. Lazy is correct when you want the shortest match up to the first delimiter. It is wrong when you want to consume a maximal run of a character class or when the "delimiter" can vary. Default to greedy; reach for lazy only when the boundary analysis shows you need it.

**Pitfall 4: Off-by-one in `{n,m}` bounds.**
The tell: `{3,5}` matches strings of length 3 through 5, but you thought the upper bound was exclusive — so you wrote `{3,6}` to get "up to 5" and got matches of length 6 you did not expect.
Fix: Both bounds are inclusive. `{3,5}` means exactly 3, 4, or 5. Write the actual maximum you want as the upper bound. When anchoring a full-string validation, always pair `{n,m}` with `^` and `$` (Rung 4) so no extra characters can slip through.

**Pitfall 5: Thinking lazy fixes the HTML-parsing problem.**
The tell: you replace `<.*>` with `<.*?>` and declare the tag-extraction problem solved, then discover that nested tags, attribute values containing `>`, and multi-line tags all break the pattern in new ways.
Fix: Lazy makes `<.*?>` stop at the first `>`, which is correct for simple cases but wrong the moment your input has any complexity. For real HTML, use an HTML parser. Regex is appropriate for tokenizing flat, well-constrained input; it cannot handle recursive structure. This is the territory of Rung 9.

**Pitfall 6: Treating `+` and `*` as interchangeable.**
The tell: a pattern uses `*` where a minimum of one occurrence is semantically required, and it silently matches the empty string in an edge-case input, producing a match at a position where there should be none.
Fix: Ask whether zero occurrences of the atom make semantic sense in your domain. A sequence of digits in a phone number? Minimum one — use `+`. A sequence of optional path segments? Zero is valid — use `*`. Using the semantically precise quantifier makes the pattern self-documenting and catches malformed input early.

---

## Terms used

- **Quantifier** — a token specifying repetition: `*` (zero or more), `+` (one or more), `?` (zero or one), `{n}` (exactly n), `{n,}` (at least n), `{n,m}` (between n and m inclusive). Every quantifier is greedy by default.

- **Greedy** — the default quantifier behavior of matching as much as possible on the first attempt, then backtracking one step at a time to let the overall match succeed.

- **Lazy (non-greedy / reluctant)** — a quantifier modified with a trailing `?` (e.g., `.*?`) that matches as little as possible, expanding only as needed for the overall match to succeed.

- **Backtracking** — the engine giving back already-matched characters one at a time and retrying the remainder of the pattern from the new position, in response to a failed match further along.

- **Dot (`.`)** — a metacharacter matching any single character except a newline by default. Combined with `*` or `+`, it forms the most common source of over-matching bugs.

- **Metacharacter** — a character with special meaning in a pattern (`*`, `+`, `?`, `.`, `[`, `]`, `(`, `)`, `{`, `}`, `^`, `$`, `|`, `\`) rather than matching itself.

- **Negated class** — a character class beginning with `[^...]` that matches any single character not in the listed set; often a more precise and faster alternative to lazy quantifiers when the delimiter is a known character.

- **Literal** — a character in a pattern that matches itself, carrying no special meaning.

- **Character class** — a bracketed expression `[...]` matching exactly one character from the listed set or ranges.

- **Shorthand class** — predefined abbreviations `\d` (digit), `\w` (word character), `\s` (whitespace) and their negations; each matches exactly one character.

- **Regex engine** — the program that interprets a pattern and runs it against input; the backtracking behavior described in this lesson is characteristic of NFA-based engines (PCRE, JavaScript, Python `re`, Java), which power most mainstream languages.

- **Catastrophic backtracking** — exponential blowup in match time caused by nested or overlapping quantifiers; foreshadowed here, fully addressed in Rung 8.

- **Anchor** — a zero-width token fixing a match to a position (`^` for start, `$` for end); essential for validation patterns using `{n,m}` and introduced in Rung 4.

---

## Going deeper

**Read:**
The "Quantifiers" chapter of Jeffrey Friedl's *Mastering Regular Expressions* (any edition) is the authoritative source on greedy vs. lazy mechanics and the NFA engine model that underlies them. Even a single chapter read will deepen your model substantially.

**Practice:**
Open a regex playground (regex101.com is a good choice) and run `<.*>` over `<a><b><c>`. Watch the match. Then toggle to `<.*?>` and watch again. Then try `<[^>]*>` and compare the step counts the debugger shows — the negated class will show far fewer steps. This single experiment will make the intuition permanent.

Work through these three patterns over the same input and record the exact span each produces:
1. `\d+` over `abc123def456`
2. `\d+?` over the same input
3. `\d{2,3}` over `1 22 333 4444`

Make sure you can predict each result before you run it.

**Bridge to Rung 4:**
Everything in this lesson assumes the engine can start a match anywhere in the string and has no constraint on where it ends. That is fine for extraction, but the moment you write a *validation* pattern — confirming that a string is exactly a four-digit year, or exactly a valid email, or exactly a phone number — you need to pin the match to the start and end of the string. A pattern like `\d{4}` will match inside `abc12345xyz` because it finds four consecutive digits in the middle. The anchors `^` and `$` are what close that gap. Rung 4 covers anchors, word boundaries, and grouping — the tools that turn an extraction pattern into a watertight validator.
