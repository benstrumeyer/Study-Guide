# L05 — Capturing, Named Groups, and Backreferences

> **Parentheses do double duty**: they group tokens for quantifiers and alternation, and they secretly record whatever they match — turning a yes/no test into a data extractor.

**Tier:** Intermediate  ·  **Lesson handle:** An extraction pattern with two or three named/numbered capture groups read out individually, a non-capturing group used purely for grouping, a backreference detecting a doubled word, and a find-and-replace reordering captures (YYYY-MM-DD into MM/DD/YYYY).

---

## Intuition

Picture a conveyor belt moving through a post office sorting facility. The belt carries a single long roll of text — one continuous ribbon. As the ribbon passes by, workers stationed along the belt each hold a labeled bucket. When a worker's assigned sequence of characters slides past, the worker snatches that segment and drops it into the bucket. At the end of the line, you walk up to the row of buckets and pull out what each worker caught: bucket 1 has the year, bucket 2 has the month, bucket 3 has the day.

That is exactly what capture groups do. The regex engine runs the ribbon of text past the pattern. Every time it encounters an open parenthesis, it starts a new bucket and begins filling it. When it hits the matching close parenthesis, the bucket is sealed with whatever text got consumed between those two parens. The buckets are numbered left to right by their opening parenthesis — bucket 1 is `\1`, bucket 2 is `\2`, and so on.

Before this lesson, regex was a flashlight: you pointed it at text and it said "found it" or "didn't find it." After this lesson, regex becomes a set of labeled tongs: it grabs specific fragments and hands them to you individually. That is the leap from pure matching to data extraction, and it is where regex starts paying serious dividends in real-world text processing.

---

## What's actually happening

### Every `(...)` is a capture group by default

The moment you type an open parenthesis, the engine assigns it a group number. Group numbers are determined by counting opening parentheses from left to right, starting at 1. Group 0 is special: it is always the entire match, the whole thing the pattern caught — not any one group, but the whole result.

Consider this pattern against the string `"2024-03-15"`:

```
(\d{4})-(\d{2})-(\d{2})
```

As the engine runs:

- It opens group 1 when it hits `(`, matches `2024`, closes group 1.
- It matches the literal `-`.
- It opens group 2, matches `03`, closes group 2.
- It matches another `-`.
- It opens group 3, matches `15`, closes group 3.

After the match, the result object in any language has three extractable substrings. In Python: `m.group(1)` is `"2024"`, `m.group(2)` is `"03"`, `m.group(3)` is `"15"`. In JavaScript: `m[1]`, `m[2]`, `m[3]`. The API varies by language, but the concept is identical: one result object, multiple numbered slots.

This is the core mechanic. Everything else in this lesson builds on it.

### Reading captures from a match result

Every mainstream regex API provides access to captured groups in a consistent shape. The match result is not just a boolean — it is a container. The zeroth slot (`group(0)` in Python, `m[0]` in JavaScript) holds the entire matched text. Subsequent slots hold individual groups in order.

The date extraction pattern in full use:

```python
import re

pattern = r'(\d{4})-(\d{2})-(\d{2})'
text = "Invoice dated 2024-03-15 is overdue."

m = re.search(pattern, text)
if m:
    full_match = m.group(0)   # "2024-03-15"
    year       = m.group(1)   # "2024"
    month      = m.group(2)   # "03"
    day        = m.group(3)   # "15"
```

The string `"Invoice dated "` and `" is overdue."` were never captured — the engine matched them positionally but only recorded what the parentheses told it to record. That selectivity is the point: you declare exactly which substrings you care about, and the engine hands those to you cleanly.

In JavaScript the shape is slightly different (the match array itself carries the slots), but the numbered indexing is the same:

```js
const m = "Invoice dated 2024-03-15 is overdue.".match(/(\d{4})-(\d{2})-(\d{2})/);
// m[0] => "2024-03-15", m[1] => "2024", m[2] => "03", m[3] => "15"
```

The shape of that returned object, spelled out, is what makes "container, not boolean" concrete:

```js
{
  0: "2024-03-15",
  1: "2024",
  2: "03",
  3: "15",
  index: 14,
  input: "Invoice dated 2024-03-15 is overdue.",
  groups: undefined   // populated only when the pattern uses named groups
}
```

### Non-capturing groups: `(?:...)`

Here is a common problem. You have a pattern like this — matching a full date or just a year:

```
(\d{4})-(\d{2})-(\d{2})|(\d{4})
```

Now group 1 might be the year from the full date, or it might be undefined while group 4 holds the standalone year. That is awkward. Alternatively, suppose you need a group purely for quantifier scoping — you want to match `"ha"` repeated two or more times, so you write `(ha){2,}` — but you do not actually want the `"ha"` in a capture slot.

The solution is `(?:...)`, the non-capturing group. It groups tokens for quantifiers and alternation exactly the way `(...)` does, but it does not increment the capture counter and does not record a slot.

```
(?:ha){2,}
```

This matches `"haha"`, `"hahaha"`, etc., and groups for the quantifier, but produces zero captures. Your group numbering for other captures is not polluted.

The rule of thumb: use `(...)` only when you intend to extract that text. Use `(?:...)` everywhere else you need grouping. In a moderately complex pattern this discipline keeps your capture list short and your code readable.

### Named groups: `(?<name>...)`

As patterns grow past three or four groups, numbered references become fragile. If you insert a new group early in the pattern, every downstream reference shifts by one. Named groups solve this by letting you attach a label to a group.

Syntax varies by flavor, but the most common forms are:

- `(?<name>...)` — used in PCRE, Python (as `(?P<name>...)`), JavaScript (ES2018+), .NET, and many others
- `(?P<name>...)` — Python's original syntax, also accepted by some PCRE-based engines
- `(?'name'...)` — .NET alternate form

The date pattern with names:

```
(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})
```

Reading by name in Python:

```python
m = re.search(r'(?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})', text)
year  = m.group('year')
month = m.group('month')
day   = m.group('day')
```

Named groups still have numbers — they are both. You can reference them by name or by position. The names survive pattern refactoring: add a new group before `year` and the name `year` still points to the right slot. Code that reads `m.group('year')` does not break; code that reads `m.group(1)` might.

Use named groups whenever a pattern will be maintained over time or read by other people. Use numbered groups for quick one-off extractions or when your engine does not support named groups.

### Backreferences inside the pattern: `\1` and `\k<name>`

Here is where capturing crosses into a fundamentally different level of expressiveness.

A backreference inside the pattern does not mean "match some text like the group did." It means "match the exact same characters the group already matched." The engine does not re-run the group's subpattern at that position. It takes the literal string that was captured and requires the current position to match that string character for character.

The canonical example: detecting a doubled word.

```
\b(\w+)\s+\1\b
```

Walking through this against `"the the sky is blue"`:

1. `\b` — at a word boundary.
2. `(\w+)` — group 1 captures `"the"`.
3. `\s+` — matches one or more whitespace characters.
4. `\1` — the engine now requires the text `"the"` (the exact string, not the pattern `\w+`). It reads ahead: `"the"`. Match.
5. `\b` — word boundary after the second `"the"`.

This matches the doubled word. It would also catch `"very very"`, `"it it"`, `"to to"` — any word that appears consecutively with whitespace between.

Now consider what this means theoretically. A plain regular expression (in the formal sense) cannot match `"any word followed by that same word"` because the set of all such pairs is not a regular language. A pattern that can require repetition of a variable-length string has left the world of finite-state machines. Backreferences make PCRE-style engines genuinely more powerful than strict regular expressions — and also more expensive to match: the engine may need to backtrack over the backreference when the captured text does not match at the current position.

This is worth noting as a clue pointing toward rung 8: some engines (Go's `regexp`, Rust's `regex`) deliberately exclude backreferences to guarantee linear-time matching. If you use a backreference in a pattern destined for one of those engines, it will fail — not silently misbehave, but refuse to compile. More on that in the pitfalls section.

Another classic backreference: matching consistently quoted strings where the opening and closing quote must be the same character.

```
(['"]).*?\1
```

Group 1 captures either `'` or `"`. The `.*?` matches the content lazily. Then `\1` requires the same quote character that opened. This correctly matches `'hello'` and `"world"` but does not match `'mismatched"`. Without the backreference you could only match one quote style at a time or accept mismatched delimiters.

Named backreference syntax: `\k<name>` (PCRE, JavaScript, .NET) or `(?P=name)` (Python). Same semantics, more readable in complex patterns.

### The `\1`-in-pattern vs `$1`-in-replacement distinction

This is one of the most reliable sources of confusion for intermediate regex users, and it is worth stating plainly.

When you write `\1` inside a pattern (in the part you are searching with), it is a backreference: it requires the matched text to repeat what group 1 captured.

When you write `$1` (or sometimes `\1`) in a replacement string (the part that specifies what to insert), it is a replacement reference: it inserts the captured text into the output. It has no matching semantics at all — it is just a slot in a template.

The two contexts are completely different:

| Context | Notation | Meaning |
|---|---|---|
| Pattern (the search side) | `\1`, `\k<name>` | Match the same text group 1 already caught |
| Replacement (the output side) | `$1`, `\1`, `${name}`, `\g<name>` | Insert what group 1 caught into the output |

The most practical use of replacement references is reordering captured fields. The date reorder — converting `YYYY-MM-DD` to `MM/DD/YYYY` — uses this:

Search pattern:

```
(\d{4})-(\d{2})-(\d{2})
```

Replacement string:

```
$2/$3/$1
```

The replacement string does not run the regex engine. It is a template: wherever the engine finds `$1`, it inserts the text group 1 captured; `$2` inserts group 2; `$3` inserts group 3. The order in the replacement is independent of the capture order in the pattern. You are free to omit groups, repeat groups, add literal text around them.

With named groups the replacement becomes self-documenting:

Search pattern:

```
(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})
```

Replacement (Python `re.sub`):

```
\g<month>/\g<day>/\g<year>
```

Replacement (JavaScript `.replace()`):

```
$<month>/$<day>/$<year>
```

The semantics are identical; only the syntax varies by engine.

### The principle: capture only what you will use

Every capture group has a small cost. The engine must track when the group opened and what it matched, especially through backtracking — if the engine has to back up and rematch, it may update the capture slots multiple times before settling on a final value. In most patterns this cost is negligible, but in long patterns with many groups it adds up mentally, not just computationally. A capture list with twelve numbered slots is harder to maintain than one with three named slots.

The practical discipline:

1. Start with `(...)` when building a pattern exploratorily.
2. Once you know which groups you actually read downstream, convert the purely structural ones to `(?:...)`.
3. If the pattern is more than a few groups or will outlive a one-off script, name the surviving captures.

---

## The workflow (copy this)

1. **Identify what you need to extract.** List the specific substrings: year, month, day; username; extension; whatever. This list becomes your capture groups.

2. **Write the surrounding skeleton first.** Get the pattern matching the full structure without any parentheses. Confirm it matches where you expect.

3. **Add `(...)` around each extraction target.** Run the pattern; confirm matches. Check that group numbers align: count opening parens left to right.

4. **Convert purely structural groups to `(?:...)`.** Any group used only for a quantifier or alternation but not extracted: add `?:` after the open paren.

5. **Name the groups.** For any pattern you will maintain or share: upgrade `(...)` to `(?<name>...)`. Update your extraction code to use `m.group('name')`.

6. **If you need a backreference:** write the group first, confirm it captures the right text, then add `\1` (or `\k<name>`) after the structure that should repeat the value. Test with a case that should match and one that should not.

7. **For find-and-replace:** write the replacement string separately from the pattern. Sketch it out as a template: `$2/$3/$1` or `${month}/${day}/${year}`. Read the template aloud: "month slash day slash year." Confirm the capture numbering in the pattern matches what you wrote in the template.

8. **Test three scenarios:** a clean match that works, an intentional near-miss that should not match, and a string with the target embedded in surrounding noise to confirm positional anchoring behaves correctly.

---

## Produce the artifact

Below is the canonical artifact for this rung. Copy it into your environment and run all five tests.

```
PATTERN A — Date extraction (numbered groups)
Search:      (\d{4})-(\d{2})-(\d{2})
Input:       "Invoice dated 2024-03-15 is due."
group(0) =>  "2024-03-15"
group(1) =>  "2024"
group(2) =>  "03"
group(3) =>  "15"

---

PATTERN B — Date extraction (named groups)
Search:      (?P<year>\d{4})-(?P<month>\d{2})-(?P<day>\d{2})
             [JS/PCRE: (?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})]
Input:       "Invoice dated 2024-03-15 is due."
group('year')  =>  "2024"
group('month') =>  "03"
group('day')   =>  "15"

---

PATTERN C — Non-capturing group (structural grouping only)
Search:      (?:\d{4}-){1,2}\d{4}
             (matches e.g. "1234-5678" or "1234-5678-9012")
Input:       "Card: 1234-5678-9012"
Capture slots: 0   (no groups numbered 1+)

---

PATTERN D — Backreference detecting doubled word
Search:      \b(\w+)\s+\1\b
Input A:     "the the sky is blue"   => MATCH: "the the"
Input B:     "the sky is blue"       => NO MATCH

---

PATTERN E — Find-and-replace date reorder YYYY-MM-DD → MM/DD/YYYY
Search:      (\d{4})-(\d{2})-(\d{2})
Replace:     $2/$3/$1
             [Python re.sub: \g<2>/\g<3>/\g<1> or with named: \g<month>/\g<day>/\g<year>]
Input:       "2024-03-15"
Output:      "03/15/2024"
```

Work through each pattern by hand before running it. Trace the group numbering. Predict the output. Then run it and compare.

---

## Pitfalls

**Pitfall 1: Miscounting group numbers after edits**

The tell: you add a new group early in a long pattern, then run it and find your downstream code pulling the wrong field — the year comes back as a two-digit number, or the extension is empty. The problem is that group numbers are not stable identifiers: they recalculate every time the count of opening parentheses changes. Adding `(foo)` at position 1 shifts every group that followed it.

Fix: use named groups in any pattern you edit. `m.group('year')` is immune to insertion of new groups elsewhere in the pattern. `m.group(1)` is not. If you must use numbered groups, add a comment next to the pattern listing each group's number and meaning, and treat it as documentation you must update on every edit.

---

**Pitfall 2: Forgetting that `(?:...)` shifts numbering if you later convert it back**

The tell: you converted several groups to non-capturing during cleanup, the pattern worked, then later you needed to extract one of those groups again and changed `(?:...)` back to `(...)` — and suddenly the downstream group numbers are wrong again.

Fix: this is the same root cause as pitfall 1. Non-capturing groups do not consume a slot, so when you promote one to capturing, every group that follows it shifts. The only durable solution is named groups for anything you reference by name elsewhere. Keep a habit of reviewing all references (`m.group(...)`, `$1`, `\1`) whenever you change group structure.

---

**Pitfall 3: Named-group syntax varying by engine**

The tell: your pattern uses `(?<name>...)` and it works fine in JavaScript, but Python raises a compile error; or it works in Python with `(?P<name>...)` but fails in Go. Named groups are not part of POSIX and their syntax is not universal.

Fix: before deploying a named-group pattern to a new environment, check the engine's flavor. The main forms: Python uses `(?P<name>...)` for declaration and `(?P=name)` for backreference; PCRE / Perl / JavaScript (ES2018+) / .NET all support `(?<name>...)` with `\k<name>` as backreference; .NET also accepts `(?'name'...')`; Python also accepts `(?<name>...)` from version 3.7 onward (it was quietly added). When in doubt, test a minimal example before embedding the pattern in production code.

---

**Pitfall 4: Mixing up `\1` in the pattern and `$1` in the replacement**

The tell: you write `$1` inside the search pattern expecting it to match what group 1 captured — it does not; instead the engine treats `$` as an end-of-string anchor (or a literal `$` depending on context) followed by `1`. Or conversely, you write `\1` in the replacement string of a language that expects `$1` and get a literal backslash-one in your output.

Fix: remember the hard rule: `\1` (or `\k<name>`) belongs in the search pattern; `$1` (or `\g<1>`, or the engine's equivalent) belongs in the replacement string. They look similar but live in entirely separate namespaces. Before you write either one, ask yourself: "Am I currently writing the pattern that searches? Or the template that describes the output?" Let your answer determine which syntax you use.

---

**Pitfall 5: Assuming backreferences work on RE2-family engines**

The tell: you write a doubled-word detector or a matching-quote pattern, it passes your tests locally (you are running Python's `re` or JavaScript), and then it fails at compile time — or produces wrong results — when the same pattern is deployed in a Go service, a Rust microservice, or a C++ RE2 consumer.

Fix: backreferences are not supported in RE2-family engines. These engines guarantee linear-time matching by refusing features that require backtracking over captured state, and backreferences are the clearest such feature. If your pattern uses `\1`, it will not compile in Go's `regexp` package or in Rust's `regex` crate. The workaround is either: run the pattern on a PCRE engine (available in both languages as a separate library), or restructure the logic — often you can catch duplicates with two passes (match first, compare fields in application code) rather than one regex. Rung 8 covers this trade-off in depth when discussing catastrophic backtracking and engine selection.

---

**Pitfall 6: Capture groups inside repeated quantifiers give only the last iteration**

The tell: you write `(\d{2}){3}` to capture three two-digit pairs, then find `m.group(1)` only gives the last one — the engine captured the group three times but only the final value survives in the slot.

Fix: regex capture groups do not accumulate repeated matches into a list. The slot gets overwritten on each repetition of the quantifier. If you need all three values separately, write three explicit groups: `(\d{2})(\d{2})(\d{2})`. If you need to capture a variable number of repetitions, collect all matches with a global search or use application-level string splitting after matching the whole block.

---

## Terms used

- **Capture group** — a `(...)` group that records the substring it matched, numbered left to right by opening parenthesis, accessible from the match result.
- **Non-capturing group** — `(?:...)`, which groups tokens for quantifiers or alternation without incrementing the capture counter or recording a slot.
- **Named group** — a capture group with a label, e.g. `(?<year>...)`, allowing extraction by name instead of by position number. Syntax varies by flavor.
- **Group** — the general term for parentheses bundling tokens; may or may not capture.
- **Backreference** — `\1` or `\k<name>` inside a pattern, requiring the text at the current position to be the same literal string a prior group already matched.
- **Replacement reference** — `$1`, `\g<1>`, or the engine-equivalent notation used in a substitution/replacement string to insert a captured group's text into the output.
- **Flavor** — a particular engine's dialect of regex (PCRE, JavaScript, Python `re`, Go RE2, .NET, Java) with its own feature subset and syntax for named groups, backreferences, etc.
- **Regex engine** — the program that interprets a pattern and runs it against input; determines which features are supported.
- **Match result** — the object returned by a successful match, containing group(0) for the full match and group(1), group(2), etc. (or named equivalents) for each capture.
- **RE2-family engine** — a backtracking-free engine (e.g. Go's `regexp`, Rust's `regex`) guaranteeing linear-time matching at the cost of features including backreferences.
- **Alternation** — the `|` operator meaning "this or that"; often placed inside a group to control which tokens it applies to.
- **Quantifier** — a token specifying repetition (`*`, `+`, `?`, `{n,m}`); scoped by a group when the quantifier should apply to multiple tokens together.
- **Metacharacter** — a character with special meaning in a pattern (`(`, `)`, `?`, `:`, `<`, `\`, `$`, etc.) rather than matching itself.
- **Escape** — a backslash before a metacharacter to match it literally.
- **Anchor** — a zero-width token fixing a match to a position; `^` (start) and `$` (end) are the most common.
- **Word boundary (`\b`)** — a zero-width assertion matching the seam between a word character and a non-word character or string edge.

---

## Going deeper

**Read:**

The Python `re` module documentation covers all named-group and backreference syntax for that flavor. For JavaScript, the MDN page on Regular Expressions is authoritative and has been updated for the ES2018 named-capture additions. For PCRE, the official PCRE2 documentation covers every feature in this lesson exhaustively.

**Practice:**

1. Take a log line with three or four fields (timestamp, severity, message) and write a named-group extraction pattern. Print each field individually.
2. Write a pattern that detects HTML-style tags where the closing tag must match the opening — `<b>...</b>` yes, `<b>...</i>` no. Use a backreference.
3. Write a find-and-replace that turns `"Last, First"` name format into `"First Last"`. Use two capture groups and a replacement string.
4. Open your language's REPL and deliberately introduce a miscount — number a group as if there are four groups when there are only three. Observe the error or undefined behavior. Then fix it with named groups and observe the improvement.

**Bridge to Rung 6:**

Everything in this lesson assumed the engine was running in its default mode: case-sensitive, single-match, treating `^` and `$` as start and end of the whole string, and treating `.` as any-character-except-newline. All of those defaults can be changed with flags. The global flag `g` is what makes a replacement string reorder every date in a file rather than just the first one. The multiline flag `m` redefines where `^` and `$` match. The dot-all flag `s` makes `.` cross line boundaries. And behind all of these is a more unsettling issue: `\w` and `\d` are ASCII-centric in most engines by default, which silently mishandles names, numbers, and text in non-Latin scripts unless you explicitly enable Unicode mode. Rung 6 maps all of these flags and what they really change — and explains why you almost always need to think about at least two of them (`g` and the Unicode question) in any production text-processing pattern.
