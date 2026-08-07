# Code Points and Planes

> Unicode is a giant numbering scheme for characters — a phone book, not a file format — and everything else in this guide hangs off that separation.

**Tier:** 2/10 - The Codespace | **Lesson handle:** `code-points-and-planes`

## Intuition

Think of Unicode as a library catalog for every character humanity writes.

A library catalog assigns each book a catalog number. The number is not the book, it is not the shelf, and it is not the shape of the book's cover. It is an abstract identity: "catalog #88,231 = *Moby Dick*, 1851 edition." How the library physically stores the book — hardcover, microfilm, PDF — is a completely separate decision from what number it has.

Unicode does exactly this for characters. It says: "the Latin small letter a is number 97," "the Greek small letter pi is number 960," "the grinning face emoji is number 128,512." That's it. That's the whole core idea. Unicode at its heart is an agreement about *which character gets which number* — nothing more.

The previous lesson showed the chaos of code pages: byte `0xE9` meant é in Latin-1, щ in some Cyrillic pages, and something else again in Greek pages. The fix Unicode made was not "a better byte layout." The fix was to *split the problem in two*:

1. **Numbering:** assign every character in every script one universal number (this lesson).
2. **Serialization:** define separate, swappable schemes for turning those numbers into bytes (lessons 3 and 4: UTF-8, UTF-16).

If you keep those two layers mentally separate — the catalog vs. the shelving system — most Unicode confusion evaporates. When someone says "Unicode is a 16-bit encoding," they are collapsing the layers (and they're wrong on both counts, as we'll see). When JavaScript tells you an emoji has length 2, that's a shelving-system artifact, not a catalog fact. The catalog is this lesson. Learn its shape well, because rungs 3 through 10 all stand on it.

## What's actually happening

### The code point: a number with a name

Unicode assigns characters to integers called **code points**. The range of possible code points — the **codespace** — runs from 0 to 1,114,111 (hexadecimal 0x10FFFF). That is the entire universe: 1,114,112 possible slots.

A code point is written in **U+ notation**: the letters "U+" followed by the code point's value in hexadecimal, using at least four hex digits (pad with leading zeros if needed), and up to six.

| Character | Code point | Decimal | Notes |
|---|---|---|---|
| A | U+0041 | 65 | Same value as ASCII — deliberate |
| é | U+00E9 | 233 | Same value as Latin-1 — also deliberate |
| π | U+03C0 | 960 | Greek small letter pi |
| ‚ | U+201A | 8218 | Single low-9 quotation mark — looks like a comma, isn't one |
| 中 | U+4E2D | 20013 | CJK ideograph "middle" |
| 😀 | U+1F600 | 128512 | Grinning face — note five hex digits |
| 𝕏 | U+1D54F | 120143 | Mathematical double-struck capital X |

Two design decisions in that table are worth pausing on. First, Unicode's first 128 code points are exactly ASCII, and its first 256 are exactly ISO 8859-1 (Latin-1). This was a compatibility bridge: any ASCII interpretation of a character's identity carries straight into Unicode. Second, notice that 😀 needs five hex digits. That single fact — code points above U+FFFF exist — is the seed of nearly every "string length is wrong" bug you will ever debug, and it's why lesson 4 exists.

Alongside the number, every assigned code point gets an official, immutable **character name** in the Unicode Character Database: U+0041 is LATIN CAPITAL LETTER A, U+1F600 is GRINNING FACE. Names are unique, all-caps, and — by the Unicode stability policy — never changed once published, even when they're wrong. (A famous example: U+FE18's name misspells "BRACKET" as "BRAKCET." It will be misspelled forever; a formal alias notes the correction.) When you communicate about characters in bug reports or code review, use the U+ number and the name. "The weird quote" is ambiguous; "U+201B SINGLE HIGH-REVERSED-9 QUOTATION MARK" is not.

### Not every code point is a character

Here's where precision starts paying rent. The 1,114,112 code points are not all characters, and the distinctions matter:

- **Assigned graphic characters** — letters, digits, punctuation, symbols, emoji. The vast majority of assigned code points. Unicode has assigned characters to well over 150,000 code points as of recent versions, and each annual version adds more — meaning roughly 85% of the codespace is still *unassigned*, reserved for the future.
- **Format characters** — invisible characters that affect processing: U+200D ZERO WIDTH JOINER (star of lesson 8), U+200F RIGHT-TO-LEFT MARK, U+FEFF when used as a byte-order mark (lesson 9's villain).
- **Control characters** — U+0000 through U+001F and U+007F through U+009F, inherited from ASCII and Latin-1.
- **Private-use code points** — 137,468 code points (U+E000–U+F8FF plus planes 15 and 16) that Unicode promises *never* to assign. Companies and communities use them for in-house symbols: icon fonts, Klingon, corporate logos. Two parties can use them by private agreement; there is no public meaning.
- **Noncharacters** — exactly 66 code points (U+FDD0–U+FDEF, plus the last two code points of every plane, e.g. U+FFFE and U+FFFF) that are permanently reserved for internal use and are never valid for open interchange.
- **Surrogate code points** — U+D800 through U+DFFF, a block of 2,048 code points reserved for UTF-16's pair mechanism (lesson 4). These can *never* be assigned characters and can never legally appear alone in well-formed text.

That last category creates the most important vocabulary distinction of this lesson: a **Unicode scalar value** is any code point *except* the surrogates — that is, the ranges U+0000–U+D7FF and U+E000–U+10FFFF. Scalar values are what encodings actually encode. When the UTF-8 spec says it encodes "scalar values," it is saying: surrogates are structurally impossible to represent in well-formed UTF-8. Do the arithmetic once so it sticks: 1,114,112 total code points minus 2,048 surrogates = **1,112,064 scalar values**. That is the true size of Unicode's character universe.

```mermaid
graph TD
    CS["Codespace: 1,114,112 code points<br/>U+0000 – U+10FFFF"] --> SV["Scalar values: 1,112,064<br/>(everything except surrogates)"]
    CS --> SUR["Surrogates: 2,048<br/>U+D800 – U+DFFF<br/>reserved for UTF-16 mechanics"]
    SV --> AS["Assigned<br/>graphic, format & control characters"]
    SV --> PU["Private use: 137,468<br/>U+E000–U+F8FF + planes 15–16"]
    SV --> NC["Noncharacters: 66<br/>internal use only"]
    SV --> UN["Unassigned<br/>reserved for future versions"]
```

**The codespace is a taxonomy, not a flat list: encodings serialize scalar values only, and surrogates are carved out at the top level.**

> **Common misconception:** "Unicode is a 16-bit character set with 65,536 characters." This was *briefly* true of Unicode 1.0 (1991), and the belief fossilized into Java, JavaScript, Windows, and a generation of programmers' heads. Unicode 2.0 (1996) expanded the codespace to 0x10FFFF, and characters beyond U+FFFF have been assigned since Unicode 3.1 (2001). Today the most-used characters in the world's chat apps — emoji — live beyond U+FFFF. Any code that assumes a character fits in 16 bits is wrong in the most user-visible way possible.

### The 17 planes

The codespace is divided into 17 **planes** of 65,536 (0x10000) code points each. A code point's plane is simply its value shifted right by 16 bits — or, visually, everything before the last four hex digits of its U+ number. U+4E2D has nothing before its last four digits: plane 0. U+1F600 has a "1": plane 1. U+E0041 has an "E": plane 14. The 17 planes run from plane 0 through plane 16 (0x0 through 0x10 — which is exactly why the codespace tops out at 0x10FFFF: plane 16's last code point).

| Plane | Range | Name | What lives there |
|---|---|---|---|
| 0 | U+0000–U+FFFF | **BMP** — Basic Multilingual Plane | Nearly all modern scripts: Latin, Greek, Cyrillic, Arabic, Hebrew, Devanagari, Thai, Hangul, kana, the most common tens of thousands of CJK ideographs, general punctuation, currency, math symbols |
| 1 | U+10000–U+1FFFF | **SMP** — Supplementary Multilingual Plane | Emoji, historic scripts (Linear B, Egyptian hieroglyphs, cuneiform), math alphanumerics (𝕏), music notation, playing cards, domino tiles |
| 2 | U+20000–U+2FFFF | **SIP** — Supplementary Ideographic Plane | Rare and historic CJK ideographs (CJK Extension B onward) |
| 3 | U+30000–U+3FFFF | **TIP** — Tertiary Ideographic Plane | More CJK extensions, oracle-bone-era characters |
| 4–13 | U+40000–U+DFFFF | (unassigned) | Entirely empty — room for centuries of growth |
| 14 | U+E0000–U+EFFFF | **SSP** — Supplementary Special-purpose Plane | Obscure format characters: tag characters (which got a second life inside some flag emoji), variation selector supplements |
| 15–16 | U+F0000–U+10FFFF | **PUA-A, PUA-B** | Supplementary private use — two full planes of "never assigned, use as you like" |

Everything above plane 0 is collectively called the **supplementary planes**, or colloquially the **astral planes** — and characters there are "astral characters." The nickname is informal but ubiquitous in JavaScript circles, because astral characters are exactly the ones that break naive JS string handling.

The practical weight distribution: the BMP holds nearly all text most software will ever process — every living script's core repertoire was deliberately packed into plane 0. But "nearly all" is a trap. Emoji live in plane 1, and emoji are *everywhere*: usernames, comments, commit messages, database keys if you're unlucky. Rare CJK ideographs in plane 2 appear in real people's legal names — a Japanese or Chinese government system that mishandles astral characters mishandles actual citizens. The engineering rule that falls out: **your code must treat BMP and astral code points identically**, because your users won't warn you before typing 😀 or 𠮷.

Why do planes exist at all, mechanically? Because UTF-16 (lesson 4) can address exactly 16 supplementary planes' worth of code points with its surrogate-pair scheme: 1,024 high surrogates × 1,024 low surrogates = 1,048,576 = 16 × 65,536. The codespace's odd ceiling of 0x10FFFF isn't numerology — it's the outer limit of what UTF-16 can reach, adopted as the permanent boundary for all encodings so they'd agree on the universe's size. The catalog's size was set by one shelving system's reach. File that away; lesson 4 makes it concrete.

### Character vs. glyph: the catalog is not the ink

One more layer separation, and it's the one that trips up even experienced engineers: a Unicode **character** is an abstract unit of textual meaning; a **glyph** is a concrete visual shape a font draws. Unicode encodes characters. Fonts supply glyphs. The mapping between them is *many-to-many* in both directions:

- **One character, many glyphs.** U+0061 LATIN SMALL LETTER A is rendered with a double-story "a" in most serif fonts and a single-story "ɑ"-like shape in many geometric or italic fonts. Same character, same code point, different ink. Arabic letters take up to four different glyph forms (isolated, initial, medial, final) depending on position in the word — one character each, chosen at render time.
- **Many characters, one glyph.** The sequence f + i (U+0066, U+0069) is drawn by high-quality fonts as a single "fi" ligature glyph. Two characters, one shape.
- **Different characters, near-identical glyphs.** Latin A (U+0041), Greek Α (U+0391), and Cyrillic А (U+0410) look identical in most fonts but are three distinct characters that sort differently, case-fold differently, and match differently in search. This is the raw material of homoglyph attacks — lesson 10's entire subject starts right here.
- **One character, zero glyphs.** U+200D ZERO WIDTH JOINER and friends render as nothing at all, yet profoundly change text behavior.

The consequence for you as an engineer: **what the user sees is evidence, not truth.** Two strings that look identical on screen can differ at the code point level (Greek vs. Latin A; composed vs. decomposed é, coming in lesson 6). Two strings that look different can compare equal after normalization. Every time you reason about text equality, search, or security, you must drop below the glyph layer to the code points — which is exactly the workflow below.

One extra wrinkle worth naming now (fully treated in lesson 5): what a *user* perceives as "one character" — say é built from e + combining accent, or a family emoji built from four emoji joined by ZWJs — can be *multiple code points*. So the full ladder of "how big is this text" has four rungs: bytes, code units, code points, grapheme clusters. This lesson nails down the code point rung; treat the others as reserved words for now.

```mermaid
flowchart TD
    Q["You're looking at some text.<br/>Which layer are you reasoning about?"] --> A{"Is it about<br/>visual shape?"}
    A -- yes --> G["GLYPH layer<br/>font's business, not Unicode's<br/>(ligatures, positional forms, styles)"]
    A -- no --> B{"Is it about identity —<br/>which character this is?"}
    B -- yes --> C["CODE POINT layer<br/>U+XXXX, the catalog number<br/>(equality, search, security live here)"]
    B -- no --> D{"Is it about<br/>storage or wire bytes?"}
    D -- yes --> E["ENCODING layer<br/>UTF-8 / UTF-16 — lessons 3 & 4"]
    D -- no --> F["USER-PERCEIVED layer<br/>grapheme clusters — lesson 5"]
```

**Every text question belongs to exactly one layer — misdiagnosed bugs almost always come from answering at the wrong layer.**

### Where the numbers come from: versions and stability

The catalog is maintained by the Unicode Consortium and grows through numbered versions (roughly one per year). Three stability guarantees make the whole system trustworthy as an engineering foundation:

1. **Assigned code points are never reassigned or removed.** Once U+1F600 means GRINNING FACE, it means that forever.
2. **Character names never change** (misspellings get aliases, as noted above).
3. **The codespace will never grow past U+10FFFF.** The consortium has committed to this ceiling, so encodings designed around it are future-proof.

This is why hard-coding a code point in your source (`'\u{1F600}'`) is safe in a way that hard-coding rendering assumptions never is. The catalog is bedrock; everything above it shifts.

## The workflow (copy this)

The core skill of this rung: given any character — pasted into a bug report, lurking in a filename, breaking a regex — identify its code point(s), plane, and identity. Here's the drill, using tools you already have.

**Step 1 — Extract the code points.** In a Python REPL (any recent Python 3):

```python
s = "café 😀"
[(c, f"U+{ord(c):04X}") for c in s]
# [('c', 'U+0063'), ('a', 'U+0061'), ('f', 'U+0066'),
#  ('é', 'U+00E9'), (' ', 'U+0020'), ('😀', 'U+1F600')]
```

Python iterates strings by code point, so this listing is honest. In JavaScript, you must use the code-point-aware API — `codePointAt` plus iterator, *not* `charCodeAt`:

```js
[...("café 😀")].map(c => "U+" + c.codePointAt(0).toString(16).toUpperCase().padStart(4, "0"))
// ["U+0063", "U+0061", "U+0066", "U+00E9", "U+0020", "U+1F600"]
```

(The spread `[...]` iterates by code point; indexing with `s[i]` does not. Lesson 4 explains exactly why.)

**Step 2 — Get the official name.** Python's `unicodedata` module ships the Unicode Character Database:

```python
import unicodedata
unicodedata.name("😀")   # 'GRINNING FACE'
unicodedata.name("é")    # 'LATIN SMALL LETTER E WITH ACUTE'
unicodedata.category("😀") # 'So' — Symbol, other
```

**Step 3 — Compute the plane.** Integer-divide the code point by 0x10000, or just read the hex digits before the last four:

```python
ord("😀") // 0x10000   # 1 → SMP, astral
ord("中") // 0x10000   # 0 → BMP
```

**Step 4 — Classify it.** Ask, in order: Is it a surrogate (U+D800–DFFF)? Then the string is ill-formed — something upstream broke (lesson 4 territory). Is it private-use? Then its meaning is whatever some private agreement says — expect tofu boxes elsewhere. Is it a format/control character? Then it's invisible and may be the *entire* bug. Otherwise it's a normal graphic character; check whether it's the character you *think* it is (Cyrillic А masquerading as Latin A?).

**Step 5 — Communicate in U+ notation.** In the bug report, commit message, or code comment, write `U+201A SINGLE LOW-9 QUOTATION MARK`, never "a weird comma thing." This habit alone will put you ahead of most engineers who touch text bugs.

For one-off lookups without a REPL, the UniView web tool and the official Unicode Character Database charts at unicode.org serve the same role — but the REPL drill is what builds the reflex.

## Produce the artifact

**Build a code point inspector and run it on hostile input.** Write a small script (Python recommended; JS fine if you use code-point iteration) that takes a string and prints, one row per code point: the character (or a placeholder if invisible), its U+ notation, its official name, its general category, its plane number, and whether it's BMP or astral.

Then feed it this exact test string — type or paste it carefully:

```
Аpple café 𠮷野家 😀 ﬁle
```

Your inspector should reveal at least four traps hiding in that innocent-looking line:

1. The first "letter A" is **U+0410 CYRILLIC CAPITAL LETTER A**, not Latin — a homoglyph.
2. 𠮷 is **U+20BB7**, plane 2 (SIP), an astral CJK ideograph that appears in real Japanese surnames.
3. 😀 is **U+1F600**, plane 1 — your second astral character.
4. ﬁ is **U+FB01 LATIN SMALL LIGATURE FI** — a single compatibility character that *looks* like two letters (normalization, lesson 6, will care deeply).

The artifact proving this rung: your inspector's output table, plus a two-sentence note per trap explaining what a naive "it's just letters" reading would have missed. Keep the inspector script — it becomes your forensics tool for lessons 6, 8, and 9, where you'll point it at normalization pairs, ZWJ emoji sequences, and mojibake.

Acceptance test: without re-running the script, you should be able to state from memory which of the six-plus visible "characters" are astral, and why the Cyrillic А would defeat a `[A-Za-z]` regex.

## Pitfalls

- **Saying "Unicode" when you mean "UTF-8."** "Save it as Unicode" is a category error — Unicode is the catalog; UTF-8/UTF-16/UTF-32 are byte serializations of it. The confusion is entrenched (Windows dialogs historically used "Unicode" to mean UTF-16LE), so be the person on your team who keeps the layers straight.
- **The 16-bit fossil.** Assuming every character fits in one 16-bit unit. Every emoji your users type falsifies this. Audit any code that does `charCodeAt`, `charAt`, or index arithmetic on strings.
- **Testing only with ASCII (or only with BMP).** A test suite whose most exotic string is "héllo" has not tested astral handling at all. Put 😀 and 𠮷 in your fixtures today.
- **Trusting your eyes.** Identical-looking glyphs can be different code points; different-looking renderings can be the same code point in different fonts. Equality, search, and validation must operate on code points (after normalization — lesson 6), never on "what it looks like."
- **Treating private-use and unassigned code points as safe to repurpose.** Unassigned code points *will* be assigned in a future Unicode version; text you stamp with them today may silently acquire meaning later. If you need custom symbols, that's what the PUA is for — with the understanding that outside your system they render as tofu (□).
- **Emitting surrogate code points as if they were characters.** If your language lets you construct a string containing a lone U+D800-range value (JavaScript does), you have an ill-formed string that will explode at the first honest UTF-8 encoder. Detecting these is a lesson 4 skill; for now, know that surrogates are catalog plumbing, never content.
- **Confusing "code point count" with "what the user sees."** ord()/codePointAt gives you the catalog view. A user's "one character" may be several code points (é as e + accent, family emoji). Don't ship cursor movement or truncation logic on code points alone — that's lesson 5's rung.

## Terms used

- **Code point** — an integer in the range U+0000–U+10FFFF; a slot in the Unicode codespace.
- **Codespace** — the full range of 1,114,112 code points.
- **U+ notation** — the standard way to write a code point: "U+" plus at least four uppercase hex digits.
- **Unicode scalar value** — any code point except the 2,048 surrogates; the values encodings actually encode (1,112,064 total).
- **Surrogate code points** — U+D800–U+DFFF, reserved exclusively for UTF-16's pairing mechanism; never characters.
- **Plane** — a block of 65,536 contiguous code points; there are 17, numbered 0–16.
- **BMP (Basic Multilingual Plane)** — plane 0; home of nearly all modern scripts' core characters.
- **Supplementary / astral planes** — planes 1–16; "astral character" = any code point above U+FFFF.
- **Private Use Area (PUA)** — code points Unicode promises never to assign (U+E000–U+F8FF plus planes 15–16); meaning is by private agreement only.
- **Noncharacter** — one of 66 code points permanently reserved for internal use, invalid for interchange.
- **Character (abstract character)** — a unit of textual meaning assigned to a code point.
- **Glyph** — a visual shape a font renders; related to characters many-to-many.
- **Unicode Character Database (UCD)** — the machine-readable data files defining every code point's name, category, and properties.

## Going deeper

- **The Unicode Standard, Core Specification, Chapter 2 "General Structure"** (Unicode Consortium) — the canonical statement of code points, scalar values, planes, and the character/glyph distinction; Section 2.4 "Code Points and Characters" and 2.8 "Unicode Allocation" cover this lesson's exact ground. Free at unicode.org.
- **Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets (No Excuses!)"** (2003) — the classic essay hammering the "there is no plain text" and "Unicode is not 16 bits" points; dated in spots but the mental model holds.
- **Unicode Technical Report #17, "Unicode Character Encoding Model"** — the formal layering of abstract character → code point → code unit → byte; the precise version of this lesson's catalog/shelving metaphor.
- **Mathias Bynens, "JavaScript has a Unicode problem"** — the best practical tour of astral characters colliding with a BMP-era language; bridge reading into lesson 4.
- **The Unicode Character Database and code charts at unicode.org/charts** — the primary source for any code point's name, properties, and representative glyph.

## Check yourself

1. What is the difference between a code point and a Unicode scalar value, and exactly which code points are in one but not the other?
2. How many planes are there, what is plane 0 called, and how do you determine a code point's plane from its U+ notation?
3. Why is the codespace ceiling exactly U+10FFFF and not a rounder number like U+FFFFFF?
4. Give two concrete reasons "what the string looks like on screen" cannot be trusted for equality or security decisions.
5. A colleague says "we support Unicode — we store everything as 16-bit characters." Name two things wrong with that sentence.

<details><summary>Answers</summary>

1. A code point is any integer in U+0000–U+10FFFF (1,114,112 values). A scalar value is any code point *except* the surrogate range U+D800–U+DFFF (2,048 values), leaving 1,112,064. Surrogates are code points but not scalar values; encodings encode only scalar values.
2. Seventeen planes (0–16), each 65,536 code points. Plane 0 is the Basic Multilingual Plane (BMP). The plane is the code point divided by 0x10000 — visually, the hex digits before the last four (U+1F600 → plane 1; U+4E2D → plane 0).
3. Because UTF-16's surrogate-pair mechanism can address exactly 1,024 × 1,024 = 1,048,576 supplementary code points — 16 planes beyond the BMP. The codespace was capped at the limit of UTF-16's reach so all encodings agree on the same universe, and the Unicode Consortium has committed to never exceeding it.
4. (a) Distinct code points can render as near-identical glyphs — Latin A U+0041 vs. Cyrillic А U+0410 — enabling homoglyph spoofing and defeating naive validation. (b) The same code point renders as different glyphs in different fonts (single- vs. double-story a, Arabic positional forms), and multiple code points can render as one glyph (fi ligature), so visual comparison both over- and under-matches. Only code-point-level (and later, normalized) comparison is reliable.
5. First, "Unicode" isn't a storage format — they'd be storing UTF-16 (or UCS-2), a particular encoding of Unicode. Second, characters above U+FFFF (all emoji, rare CJK in real names) don't fit in one 16-bit unit; in UTF-16 they take a surrogate pair, so "16-bit characters" either breaks on astral characters or silently miscounts them.

</details>

## TL;DR

- Unicode's core is a numbering: every character gets one integer **code point**, written **U+hex** (min four digits). Encoding to bytes is a separate, later decision.
- The **codespace** is U+0000–U+10FFFF: 1,114,112 code points across **17 planes** of 65,536 each.
- **Plane 0 (BMP)** holds nearly all modern text; **planes 1–16 (astral)** hold emoji, rare CJK, historic scripts — and your code must handle them identically, because users type emoji.
- **Scalar values** = all code points minus the 2,048 **surrogates** (U+D800–DFFF, UTF-16 plumbing): 1,112,064 encodable values.
- Not all code points are characters: private-use, noncharacters, format/control characters, and a vast unassigned reserve all exist and behave differently.
- The ceiling U+10FFFF is the outer limit of UTF-16's surrogate scheme, adopted permanently for all encodings.
- **Character ≠ glyph**: fonts map code points to shapes many-to-many; identical-looking strings can be different code points (homoglyphs), so equality and security decisions live at the code point layer, never the visual layer.
- Stability guarantees (no reassignment, no renames, no growth past U+10FFFF) make code points safe to hard-code.
- Workflow reflex: `ord()`/`codePointAt` → U+ notation → official name → plane → classification; communicate in U+ names, always test with astral characters.
