# Grapheme Clusters
> Text has four different lengths at once — bytes, code units, code points, graphemes — and every operation that "moves through" a string must pick the right ruler or it will cut characters in half.

**Tier:** 5/10 - Grapheme Reality | **Lesson handle:** `grapheme-clusters`

## Intuition

Imagine a freight train. You can measure it four ways:

- **Bolts** — every fastener holding the train together. Thousands of them. (Bytes.)
- **Wheels** — a coarser unit, but still hardware. (Code units.)
- **Cars** — the individually numbered units the railroad tracks in its inventory. (Code points.)
- **Shipments** — what the *customer* thinks the train carries. One shipment might span three coupled cars: a tractor on one flatbed, its trailer on the next, a "do not separate" placard linking them. (Grapheme clusters.)

If you're told "split the train in half," splitting by bolts destroys a wheel. Splitting by wheels tips over a car. Splitting by cars separates a tractor from its trailer — the shipment arrives broken even though every car is intact.

That's exactly what happens when you truncate a string at 20 "characters" using `str.length` in JavaScript, or slice at a byte offset in a UTF-8 buffer, or reverse a string code point by code point. Each lower-level ruler is *valid for its own layer* — byte counts for storage, code units for the language's string API, code points for Unicode algorithms — but the moment your operation is about what a *human* perceives as one character (cursor movement, backspace, character counting, truncation with an ellipsis, reversal), only the top ruler is safe. Unicode calls that top unit the **grapheme cluster**, and it has an actual spec — you don't get to eyeball it.

The previous rungs built the lower layers: Lesson 1 gave you bytes, Lesson 3 gave you UTF-8's byte sequences, Lesson 4 gave you UTF-16 code units and surrogate pairs. This rung stacks the final layer on top and — more importantly — gives you the decision rule for which layer each operation belongs to.

## What's actually happening

### The four rulers, precisely defined

For any Unicode string, there are four defensible answers to "how long is it?":

1. **Bytes** — the length of the string's serialized form *in a specific encoding*. The same string has different byte lengths in UTF-8 vs UTF-16 vs UTF-32. Byte length is a property of (string, encoding), never of the string alone.
2. **Code units** — the atoms of a specific encoding form: 8-bit units in UTF-8, 16-bit units in UTF-16, 32-bit units in UTF-32. This is what most legacy string APIs count. JavaScript's `.length`, Java's `String.length()`, and C#'s `String.Length` all count UTF-16 code units.
3. **Code points** — the Unicode scalar values themselves, encoding-independent. `U+0041`, `U+1F600`, and so on. Python 3's `len()` counts these. Rust's `str::chars()` iterates them.
4. **Extended grapheme clusters** — "user-perceived characters," as defined by the rules in Unicode Standard Annex #29 (*Unicode Text Segmentation*). This is what a user believes one press of the arrow key should traverse and one press of backspace should delete.

The crucial mental shift: **none of these is "the real length."** They are answers to four different questions:

| Ruler | Question it answers | Typical use |
|---|---|---|
| Bytes | How much storage/bandwidth? | Database column limits, network payloads, file sizes, protocol length prefixes |
| Code units | How far apart are two positions in *this language's* string API? | Indexing/slicing in JS/Java/C#, offsets in UTF-16 APIs |
| Code points | How many Unicode scalars? | Unicode algorithms (normalization, collation input), escaping, code-point-level validation |
| Graphemes | How many characters does a *human* see? | Cursor movement, backspace, character counters, truncation, reversal, monospace-ish width estimates (imperfectly) |

**This table is the lesson: four questions, four rulers — pick by question, not by habit.**

### One string, four measurements

Take the string `"naïve 🇺🇸👩‍👩‍👧‍👦"` where the `ï` is stored *decomposed* (NFD, from Lesson 6's territory but we only need the fact): `i` followed by `U+0308 COMBINING DIAERESIS`. Let's measure every piece. All byte/unit arithmetic below follows directly from the UTF-8 rules of Lesson 3 (1 byte below U+0080, 2 bytes to U+07FF, 3 bytes to U+FFFF, 4 bytes above) and the surrogate rules of Lesson 4 (BMP = 1 UTF-16 unit, astral = 2).

**Piece 1: `naïve` (decomposed) — 6 code points**

```
n        U+006E   UTF-8: 6E             UTF-16 units: 1
a        U+0061   UTF-8: 61             UTF-16 units: 1
i        U+0069   UTF-8: 69             UTF-16 units: 1
◌̈        U+0308   UTF-8: CC 88          UTF-16 units: 1   (combining mark)
v        U+0076   UTF-8: 76             UTF-16 units: 1
e        U+0065   UTF-8: 65             UTF-16 units: 1
```

Bytes (UTF-8): 7. Code units (UTF-16): 6. Code points: 6. Graphemes: **5** — because `i + U+0308` fuses into one user-perceived `ï`. UAX #29's rule here (GB9) says: never break before a character with `Grapheme_Extend` — combining marks glue to whatever precedes them.

**Piece 2: `🇺🇸` — the US flag, 2 code points**

```
🇺  U+1F1FA REGIONAL INDICATOR SYMBOL LETTER U   UTF-8: F0 9F 87 BA   UTF-16: D83C DDFA
🇸  U+1F1F8 REGIONAL INDICATOR SYMBOL LETTER S   UTF-8: F0 9F 87 B8   UTF-16: D83C DDF8
```

Bytes: 8. Code units: 4. Code points: 2. Graphemes: **1**. Flags are *pairs* of regional-indicator code points; UAX #29 (rule GB12/GB13) joins regional indicators in pairs. Lesson 8 dissects flags fully — here they're just Exhibit B for "code points ≠ characters."

**Piece 3: `👩‍👩‍👧‍👦` — family emoji, 7 code points**

```
👩  U+1F469 WOMAN   UTF-8: F0 9F 91 A9 (4 bytes)   UTF-16: D83D DC69 (2 units)
‍   U+200D ZERO WIDTH JOINER   UTF-8: E2 80 8D (3)  UTF-16: 200D (1)
👩  U+1F469 WOMAN                    (4)                        (2)
‍   U+200D                           (3)                        (1)
👧  U+1F467 GIRL    F0 9F 91 A7     (4)             D83D DC67  (2)
‍   U+200D                           (3)                        (1)
👦  U+1F466 BOY     F0 9F 91 A6     (4)             D83D DC66  (2)
```

Bytes: 4+3+4+3+4+3+4 = **25**. Code units: 2+1+2+1+2+1+2 = **11**. Code points: **7**. Graphemes: **1** — the ZERO WIDTH JOINER (U+200D) welds emoji into a single cluster (UAX #29 rule GB11), and fonts that support the sequence render one glyph.

**Totals for `naïve 🇺🇸👩‍👩‍👧‍👦`** (including the space, and no space between flag and family):

| Ruler | Count |
|---|---|
| UTF-8 bytes | 7 + 1 + 8 + 25 = **41** |
| UTF-16 code units | 6 + 1 + 4 + 11 = **22** |
| Code points | 6 + 1 + 2 + 7 = **16** |
| Grapheme clusters | 5 + 1 + 1 + 1 = **8** |

Four rulers, four honest answers: 41, 22, 16, 8. Ask a JavaScript developer, a Python developer, a DBA, and the end user "how long is this string?" and they will all disagree — and all be right for their layer.

```mermaid
graph TD
    G["GRAPHEMES (8): n·a·ï·v·e·␣·🇺🇸·👩‍👩‍👧‍👦 — what the user sees"]
    P["CODE POINTS (16): ï is 2 (i + U+0308), flag is 2, family is 7"]
    U["UTF-16 CODE UNITS (22): each astral emoji code point splits into a surrogate pair"]
    B["UTF-8 BYTES (41): ASCII ×1, combining mark ×2, ZWJ ×3, emoji ×4"]
    G -->|"UAX #29 segmentation groups them"| P
    P -->|"UTF-16 encoding form"| U
    P -->|"UTF-8 encoding form"| B
```

**One string, four layers: each layer is a lossless regrouping of the one below, and each layer has operations that belong to it alone.**

### Where the grapheme rules come from: UAX #29

"User-perceived character" sounds hopelessly subjective, but Unicode pins it down mechanically. UAX #29 defines **extended grapheme cluster boundaries** as a set of numbered rules (GB1–GB999) evaluated between every pair of adjacent code points, driven by a `Grapheme_Cluster_Break` property assigned to every code point in the Unicode Character Database. The flavor of the main rules:

- **GB3:** Don't break between CR and LF — `\r\n` is one cluster.
- **GB6–GB8:** Don't break inside Hangul syllable sequences — the jamo `ᄀ + ᅡ + ᆨ` (U+1100, U+1161, U+11A8) form one cluster, the syllable 각, even without precomposition. Three code points, one grapheme.
- **GB9/GB9a:** Don't break before extending characters (combining marks) or spacing marks — this is the `i + ◌̈` rule, and also why a Devanagari consonant plus its vowel sign stays together.
- **GB11:** Don't break within emoji ZWJ sequences (extended-pictographic + ZWJ + extended-pictographic).
- **GB12/GB13:** Don't break between the first and second regional indicator of a pair — flags.
- **GB999:** Otherwise, break everywhere.

Two consequences matter for engineering:

**First, grapheme segmentation requires Unicode property data.** You cannot compute cluster boundaries from byte patterns or arithmetic the way you could decode UTF-8 by hand in Lesson 3. You need tables. That's why "just iterate carefully" is not a substitute for a real segmenter — use `Intl.Segmenter` (JavaScript), ICU `BreakIterator` (C/C++/Java), Swift's native `Character`, or the `unicode-segmentation` crate (Rust). Python's built-in `len`/slicing is code-point level; for graphemes you need a third-party library such as `regex` (with `\X`) or `grapheme`.

**Second, the rules evolve.** Grapheme cluster boundaries are *not* stable across Unicode versions — the Unicode Consortium explicitly does not guarantee that. Emoji ZWJ handling reshaped the rules in the late 2010s, and newer versions refined clustering for Indic conjuncts (e.g., Devanagari क्षि can segment differently depending on the Unicode version your library implements). Engineering consequence: never persist grapheme *indices* as durable references into text (store byte or code-point offsets plus the text itself), and don't expect two systems on different Unicode versions to always agree on cluster counts for exotic sequences.

> **Common misconception:** "Code points are the real characters — once I handle surrogate pairs correctly, I'm iterating characters." No. Code points are the *third* ruler, not the fourth. Iterating code points correctly (e.g., `for (const cp of str)` in JavaScript) fixes the surrogate-pair lie from Lesson 4 but still splits `ï` into `i` + combining mark, splits every flag into two regional indicators, and shatters a family emoji into seven pieces. Handling surrogates gets you from ruler 2 to ruler 3. Only UAX #29 segmentation gets you to ruler 4.

### Why the classic operations break

**Reversal.** The famous interview answer `s.split('').reverse().join('')` reverses UTF-16 code units — it tears surrogate pairs apart and produces ill-formed strings (Lesson 4's lone surrogates, rendered as �). The "fixed" version `[...s].reverse().join('')` reverses code points — no lone surrogates, but now `"naïve"` (NFD) reverses to something where U+0308 precedes the `i` and therefore lands on the *`v`*: you get `evïan`-style diacritic migration — the umlaut jumps to a different letter. And `🇺🇸` reverses to `🇸🇺`... which is the flag of Suriname. Only reversing the *grapheme sequence* preserves what a human would call "the same characters, backwards." (Real systems rarely need reversal — but it's the perfect unit test for whether a codebase understands its rulers.)

**Truncation.** "Show the first 20 characters and an ellipsis." Truncate at 20 UTF-16 units and you can cut a surrogate pair in half — the string now ends in a lone surrogate, which is ill-formed UTF-16; serializing it to well-formed UTF-8 forces replacement (U+FFFD �), and some APIs will reject the string outright. Truncate at 20 code points and you can cut between a base and its combining mark (the accent silently vanishes or attaches to the ellipsis), or mid-ZWJ-sequence (family of four becomes woman + woman + girl, boy deleted — a *meaning-changing* edit, not just cosmetic). Truncate at 20 graphemes and the result is always well-formed and always ends on a whole user-perceived character.

**Cursor movement and backspace.** When the user presses → the cursor must jump one *grapheme*, not one code unit — otherwise the cursor visibly lands "inside" an emoji and the next keystroke corrupts it. Backspace is subtler and platform-divergent by design choice: most editors delete a whole grapheme per backspace for European scripts (one backspace kills `ï` even if stored as two code points), but many input systems for other scripts, and many terminals, delete code point by code point — e.g., backspacing a Korean syllable mid-composition removes the last jamo, not the whole syllable, because that matches how the user *typed* it. The point isn't that one behavior is universally right; the point is that this is a deliberate segmentation decision, and code-unit backspace is *always* wrong.

**Length limits and counting.** Twitter famously counts a tweet's length in NFC code points (with URL and CJK-range special-casing) rather than bytes or UTF-16 units — because billing users different amounts of "length" for `é` depending on normalization form, or charging 2 for every emoji, felt broken. Databases meanwhile enforce limits in *bytes* (a `VARCHAR(255)` in MySQL's `utf8mb4` can hold as few as 63 four-byte-emoji characters... measured in code points — fewer still in graphemes). A form that validates "max 100 characters" in the browser using graphemes, against a backend that enforces 100 *bytes*, will accept input the database rejects. Length validation must name its ruler, end to end.

```mermaid
flowchart TD
    Q[What is the operation about?] --> S[Storage, quotas, wire size,<br/>DB column limits]
    Q --> I[Indexing/offsets inside one<br/>language runtime or API]
    Q --> A[Unicode algorithms: normalize,<br/>collate, escape, validate scalars]
    Q --> H[Anything the USER perceives:<br/>cursor, backspace, truncate,<br/>reverse, character count]
    S --> RB["Ruler: BYTES<br/>(in a named encoding)"]
    I --> RU["Ruler: CODE UNITS<br/>(know your API's unit!)"]
    A --> RP["Ruler: CODE POINTS<br/>(scalar values)"]
    H --> RG["Ruler: GRAPHEMES<br/>(UAX #29 segmenter, never by hand)"]
```

**The decision rule: classify the operation by whose reality it lives in — the disk's, the runtime's, Unicode's, or the user's — and the ruler falls out.**

### What your language hands you by default

| Language | Default "length"/index | Code-point access | Grapheme access |
|---|---|---|---|
| JavaScript | UTF-16 code units (`.length`, `[i]`) | `for...of`, `[...s]`, `codePointAt` | `Intl.Segmenter` (`granularity: 'grapheme'`) |
| Java / C# | UTF-16 code units | `codePoints()` stream / `char.ConvertToUtf32` | ICU `BreakIterator` / `StringInfo.GetTextElementEnumerator` |
| Python 3 | Code points (`len`, `s[i]`) | built-in | third-party (`regex` module's `\X`, `grapheme` pkg) |
| Rust | Bytes (`s.len()`, byte slicing) | `s.chars()` | `unicode-segmentation` crate |
| Go | Bytes (`len(s)`) | `for range` iterates runes | `golang.org/x/text` (or `rivo/uniseg`) |
| Swift | **Graphemes** (`s.count`, `Character`) | `s.unicodeScalars` | built-in — the default |

Swift is the outlier that made ruler 4 the default: a Swift `Character` *is* an extended grapheme cluster, `"👩‍👩‍👧‍👦".count == 1`, and consequently Swift strings don't support O(1) integer subscripting — an honest admission that "the nth character" is a linear-scan question. Every other mainstream language defaults to ruler 1, 2, or 3 for historical reasons, and it's on you to reach for the segmenter when the operation is user-facing.

Note the trap hidden in this table: the *same source code idea* ("loop over the string, take the first n") means UTF-16 units in JavaScript, code points in Python, and bytes in Go. Porting string-handling code between languages without re-deriving the ruler is a classic source of off-by-a-layer bugs.

## The workflow (copy this)

When you touch any string operation involving position, length, or per-character iteration:

1. **Name the operation's layer out loud.** Storage/wire → bytes. API offset → code units. Unicode algorithm → code points. User-perceived → graphemes. Write the ruler into the variable name or the comment: `maxBytes`, `truncateGraphemes(s, n)`. Ambiguous names like `maxLength` are the bug's front door.
2. **Check what your language's defaults count** (table above). Assume nothing when switching languages.
3. **For user-facing operations, use a real segmenter.** JavaScript: `new Intl.Segmenter(undefined, { granularity: 'grapheme' }).segment(s)` and iterate the segments. Never regex your way to cluster boundaries by hand (with the narrow exception of an engine-provided `\X`).
4. **For storage limits, measure encoded bytes**: `new TextEncoder().encode(s).length` in JS, `len(s.encode('utf-8'))` in Python — and if you must truncate to a byte budget, truncate at a *grapheme* boundary whose byte offset fits (walk graphemes, accumulate encoded byte lengths, stop before exceeding the budget). Never slice the byte array directly.
5. **Keep validation rulers consistent end to end.** If the DB enforces bytes, the frontend counter must measure bytes (of the same encoding!), not graphemes — or the backend limit must be provisioned as `4 × (code point budget)` in UTF-8 so no code-point-valid input can overflow it.
6. **Never persist grapheme indices** as long-lived references into text; segmentation rules shift across Unicode versions. Persist byte or code-point offsets alongside the exact text they index into.
7. **Test with the hostile trio**: a decomposed accent (`i` + U+0308), a flag (two regional indicators), and a ZWJ family emoji. If reversal, truncation, and counting survive those three, most real-world text will pass.

## Produce the artifact

Build **`four-rulers.mjs`** — a measurement and safe-truncation tool that proves you can operate at all four layers (Node 16+; `Intl.Segmenter` ships with V8's ICU).

Requirements:

1. A function `measure(s)` returning `{ bytesUtf8, codeUnits, codePoints, graphemes }` using, respectively: `new TextEncoder().encode(s).length`, `s.length`, `[...s].length`, and a count of `Intl.Segmenter` grapheme segments.
2. A function `truncateGraphemes(s, n)` that returns the first `n` grapheme clusters (concatenate the first `n` segments — do not slice by index).
3. A function `truncateToBytes(s, maxBytes)` that returns the longest grapheme-boundary prefix whose UTF-8 encoding is ≤ `maxBytes` (walk segments, accumulating encoded lengths).
4. A demo run over exactly these strings: `"hello"`, `"naïve"` built as `"naïve"`, `"🇺🇸"`, `"👩‍👩‍👧‍👦"`, and the combined `"naïve 🇺🇸👩‍👩‍👧‍👦"` — printed as a table.

**Acceptance criteria (verify each):**
- `measure("naïve 🇺🇸👩‍👩‍👧‍👦")` prints `41 / 22 / 16 / 8` — matching the hand computation in this lesson. If any number differs, one of us is wrong; find out which by re-deriving the byte counts with Lesson 3's rules.
- `truncateGraphemes("👩‍👩‍👧‍👦x", 1)` returns the intact family emoji, not a lone woman.
- `truncateToBytes("👩‍👩‍👧‍👦", 24)` returns `""` (the single grapheme needs 25 bytes — it must not be split), and `truncateToBytes("a👩‍👩‍👧‍👦", 26)` returns `"a👩‍👩‍👧‍👦"`.
- Naive comparison: print `"👩‍👩‍👧‍👦".slice(0, 2)` next to your `truncateGraphemes` result and observe the � or lone-woman damage the naive slice causes.

Keep the finished script; Lesson 8 will reuse it to dissect emoji sequences byte by byte.

## Pitfalls

- **Fixing surrogates and declaring victory.** Moving from `.length`/`.split('')` to spread/`for...of` upgrades you from code units to code points — and people stop there because emoji *without* modifiers now work. Flags, skin tones, ZWJ sequences, and decomposed accents still break. Ruler 3 is not ruler 4.
- **Validating with one ruler, enforcing with another.** Frontend counts graphemes, backend counts code points, database enforces bytes. Users with names like `José` (decomposed) or emoji in bios hit "invalid input" errors nobody can reproduce with ASCII test data.
- **Hand-rolling segmentation.** "A grapheme is a base character plus following combining marks" is maybe 80% of UAX #29 and fails on exactly the inputs users care about: Hangul jamo, flags, ZWJ emoji, CRLF. Use the platform segmenter.
- **Assuming grapheme = rendered width.** One grapheme is not one terminal column or one pixel-width unit: CJK graphemes are typically double-width in terminals, and proportional fonts make width a rendering question entirely. Grapheme count is the right ruler for *editing semantics*, not layout.
- **Persisting grapheme indices.** Cluster boundaries can shift between Unicode versions; an annotation stored as "graphemes 10–14" may point at different text after a library upgrade. Store byte or code-point offsets with the text snapshot.
- **Forgetting that byte length depends on the encoding.** "The string is 41 bytes" is meaningless without "in UTF-8." The same example string is 44 bytes in UTF-16 (22 units × 2) — before any BOM.
- **Performance naivety in the other direction.** Grapheme iteration is table-driven and linear; don't run a segmenter over megabytes of machine-generated ASCII logs to count "characters" when byte count is both correct and free. The four-ruler discipline cuts both ways: user-facing → graphemes, machine-facing → cheaper rulers.

## Terms used

- **Grapheme cluster (extended grapheme cluster):** a sequence of one or more code points that a user perceives as a single character, as delimited by the boundary rules of UAX #29.
- **UAX #29:** Unicode Standard Annex #29, *Unicode Text Segmentation* — defines grapheme, word, and sentence boundary rules.
- **Grapheme_Cluster_Break property:** the per-code-point classification (Extend, ZWJ, Regional_Indicator, L/V/T for Hangul, etc.) that drives the boundary rules.
- **Combining mark:** a code point (e.g., U+0308 COMBINING DIAERESIS) that modifies the preceding base character and never stands alone visually.
- **ZWJ (Zero Width Joiner, U+200D):** an invisible code point that requests fusion of adjacent characters; the glue inside multi-person emoji.
- **Regional indicator:** one of 26 code points (U+1F1E6–U+1F1FF) used in pairs to encode flag emoji.
- **Code unit / code point:** the encoding-form atom (8/16/32-bit) vs. the abstract Unicode scalar number — rulers 2 and 3 (Lessons 4 and 2).
- **Segmenter:** a library implementing UAX #29 boundary rules (`Intl.Segmenter`, ICU `BreakIterator`, `unicode-segmentation`).

## Going deeper

- **Unicode Standard Annex #29, "Unicode Text Segmentation"** (unicode.org/reports/tr29) — the normative grapheme/word/sentence boundary rules; read the grapheme cluster boundary rule table (GB1–GB999) at least once in full.
- **The Unicode Standard, Core Specification, Chapter 2** ("General Structure") — where the abstract-character / encoded-character / glyph distinctions this ladder relies on are laid out.
- **Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets (No Excuses!)"** (2003) — predates emoji ZWJ chaos but nails the "there is no plain text" mindset that this lesson extends upward from code points to graphemes.
- **Manish Goregaokar, "Breaking Our Latin-1 Assumptions" and "Let's Stop Ascribing Meaning to Code Points"** — sharp essays from the author of Rust's `unicode-segmentation` on exactly the ruler-confusion this lesson targets.
- **Swift documentation, "Strings and Characters"** — the clearest mainstream-language articulation of grapheme-first string design, and honest about the costs (no integer subscripting).
- **UTS #51, "Unicode Emoji"** — the emoji-sequence side of clustering; the deep dive comes in Lesson 8.

## Check yourself

1. A string containing exactly one family ZWJ emoji `👩‍👩‍👧‍👦` is measured by all four rulers. Give all four numbers (UTF-8 bytes, UTF-16 code units, code points, graphemes) and show the arithmetic.
2. `[...s].reverse().join('')` never produces lone surrogates — so why is it still wrong for `"naïve"` stored in decomposed form, and what does the output look like?
3. Why can't you compute grapheme cluster boundaries with pure byte- or code-point-level arithmetic, the way you decoded UTF-8 in Lesson 3? What extra input does the algorithm need?
4. Your frontend limits a bio to "200 characters" by grapheme count; the column is MySQL `utf8mb4 VARCHAR(200)` (200 *code points*... encoded, with byte capacity for them). Describe a user input that passes the frontend and could still be mangled or rejected, and name the two rulers in conflict.
5. Why is it unsafe to store "the annotation covers graphemes 3 through 7 of this document" in a database that will outlive your current ICU version?

<details><summary>Answers</summary>

1. Code points: 7 (4 person emoji + 3 ZWJs). UTF-16 units: each person emoji is astral → surrogate pair (2 units), ZWJ is BMP (1 unit): 4×2 + 3×1 = 11. UTF-8 bytes: astral code points are 4 bytes, ZWJ (U+200D, 3-byte range) is 3: 4×4 + 3×3 = 25. Graphemes: 1 — GB11 forbids breaking within an emoji ZWJ sequence.
2. Spread iterates code points, so surrogate pairs stay intact — but decomposed `ï` is two code points (`i`, U+0308). Reversal makes U+0308 land *after* a different base letter (it follows `v` in the reversed order... attaching the diaeresis to the wrong letter), so the output reads like `evïan` — accents migrate. Combining marks must travel with their base, which only grapheme-level reversal guarantees.
3. Boundary decisions depend on each code point's `Grapheme_Cluster_Break` property (Extend, ZWJ, Regional_Indicator, Hangul L/V/T, ...), which is arbitrary per-character data from the Unicode Character Database — there's no arithmetic pattern in the code point values that encodes it. You need property tables (a segmenter library), not bit tricks.
4. Any 200-grapheme bio containing multi-code-point clusters: e.g., 200 family emoji = 200 graphemes but 1,400 code points — far over the column's 200-code-point limit, so the insert fails or truncates mid-cluster. Rulers in conflict: graphemes (frontend) vs. code points/bytes (database).
5. Grapheme cluster boundaries are not guaranteed stable across Unicode versions — rules and character properties change (emoji ZWJ handling, Indic conjunct clustering). After a library upgrade, "graphemes 3–7" can denote different underlying code points. Durable references should use byte or code-point offsets bound to the exact stored text.

</details>

## TL;DR

- Every string has four lengths at once: **bytes** (per encoding), **code units** (per encoding form / language API), **code points** (Unicode scalars), **graphemes** (user-perceived characters per UAX #29). None is "the" length.
- Worked anchor: `naïve 🇺🇸👩‍👩‍👧‍👦` (decomposed) = 41 UTF-8 bytes / 22 UTF-16 units / 16 code points / 8 graphemes.
- Pick the ruler by the operation's layer: storage → bytes; API offsets → code units; Unicode algorithms → code points; cursor/backspace/truncate/reverse/count-for-humans → graphemes.
- Fixing surrogate pairs only gets you to code points — flags, ZWJ emoji, Hangul jamo, and combining marks still require UAX #29 segmentation.
- Grapheme boundaries come from per-code-point property tables, so use a real segmenter (`Intl.Segmenter`, ICU, `unicode-segmentation`) — never hand-roll.
- Truncate at grapheme boundaries even when the budget is in bytes: walk clusters, accumulate encoded sizes, stop before the limit.
- Keep one ruler consistent across frontend validation, backend validation, and storage limits — or provision the stricter layer for the worst case.
- Don't persist grapheme indices long-term; boundaries can shift across Unicode versions. Store byte/code-point offsets with the text.
- Grapheme count ≠ display width; layout is a rendering question.
- Test everything with the hostile trio: decomposed accent, flag pair, ZWJ family.
