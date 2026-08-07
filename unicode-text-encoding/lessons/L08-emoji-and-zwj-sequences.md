# Emoji and ZWJ Sequences
> One visible emoji can be seven code points, eleven UTF-16 code units, and twenty-five UTF-8 bytes — emoji are the harshest stress test your text code will ever face.

**Tier:** 8/10 - Emoji Machinery | **Lesson handle:** `emoji-and-zwj-sequences`

## Intuition

Think of modern emoji as LEGO builds, not stickers.

In the early days, an emoji really was a sticker: one code point, one picture. 🐶 is U+1F436 DOG FACE, and that's the whole story. But the Unicode Consortium faced a combinatorial explosion: people wanted families of every composition, professions of every gender, hands of every skin tone, flags for every country. Minting a fresh code point for every combination would have burned through the codespace and forced fonts to ship a bespoke drawing for millions of variants.

So Unicode chose composition instead. A small set of building bricks — base emoji, skin-tone modifiers, a "glue" character, presentation selectors, and letter-like flag pieces — snap together into sequences. The font layer looks at the assembled sequence and, if it recognizes the build, draws a single fused glyph. If it doesn't recognize it, the bricks fall apart and you see the pieces laid side by side.

The glue is U+200D ZERO WIDTH JOINER (ZWJ) — an invisible character whose entire job is to say "the things on either side of me want to fuse." 👨 + ZWJ + 👩 + ZWJ + 👧 + ZWJ + 👦 is a request: please render these four people as one family. Whether you get one picture or four is up to the renderer.

This is why emoji are the ultimate stress test from the guide's earlier rungs: they are astral-plane code points (Lesson 2), multi-byte UTF-8 (Lesson 3), surrogate pairs in UTF-16 (Lesson 4), and multi-code-point grapheme clusters (Lesson 5) — all at once, in strings your users type every day.

## What's actually happening

### The five brick types

Modern emoji sequences are built from a small vocabulary:

1. **Base emoji** — ordinary code points with emoji semantics, mostly in the astral planes (U+1F300 and up), plus older BMP characters like U+2764 HEAVY BLACK HEART and U+2695 STAFF OF AESCULAPIUS that predate emoji entirely.
2. **U+200D ZERO WIDTH JOINER (ZWJ)** — the glue. Invisible, zero-width, borrowed from complex-script typography (it was originally for controlling joining behavior in scripts like Arabic). Between two emoji it requests a fused glyph.
3. **Variation selectors** — U+FE0F VARIATION SELECTOR-16 (VS16) requests *emoji presentation* (colorful picture); U+FE0E VARIATION SELECTOR-15 (VS15) requests *text presentation* (monochrome, text-style glyph). These matter for old dual-natured characters: U+2764 alone is a text-style heart in many contexts; U+2764 U+FE0F is the red emoji heart ❤️.
4. **Emoji modifiers (skin tones)** — U+1F3FB through U+1F3FF, the five EMOJI MODIFIER FITZPATRICK TYPE characters (named for the Fitzpatrick dermatology scale). Placed *immediately after* a modifier-base emoji, they recolor it: 👍 U+1F44D + U+1F3FD → 👍🏽.
5. **Regional indicator symbols** — U+1F1E6 through U+1F1FF, a 26-letter shadow alphabet (A–Z). A *pair* of them spelling an ISO 3166 country code renders as a flag: U+1F1FA (U) + U+1F1F8 (S) → 🇺🇸. No flag has its own code point — this was a deliberate political dodge so Unicode never has to rule on what counts as a country; vendors decide which pairs get flag glyphs.

There is also a sixth, rarer mechanism: **tag sequences** for subdivision flags. The Scotland flag 🏴󠁧󠁢󠁳󠁣󠁴󠁿 is U+1F3F4 WAVING BLACK FLAG followed by invisible "tag" characters spelling `gbsct` (from plane 14, U+E0061–U+E007A) and terminated by U+E007F CANCEL TAG. Seven code points for one flag.

### Worked example: the family, byte by byte

Take 👨‍👩‍👧‍👦 (family: man, woman, girl, boy). It decomposes as:

| # | Code point | Name | UTF-16 units | UTF-8 bytes |
|---|-----------|------|--------------|-------------|
| 1 | U+1F468 | MAN | `D83D DC68` | `F0 9F 91 A8` |
| 2 | U+200D | ZERO WIDTH JOINER | `200D` | `E2 80 8D` |
| 3 | U+1F469 | WOMAN | `D83D DC69` | `F0 9F 91 A9` |
| 4 | U+200D | ZERO WIDTH JOINER | `200D` | `E2 80 8D` |
| 5 | U+1F467 | GIRL | `D83D DC67` | `F0 9F 91 A7` |
| 6 | U+200D | ZERO WIDTH JOINER | `200D` | `E2 80 8D` |
| 7 | U+1F466 | BOY | `D83D DC66` | `F0 9F 91 A6` |

Now measure it with all four rulers from Lesson 5:

| Ruler | Count | Why |
|-------|-------|-----|
| Grapheme clusters | **1** | The whole ZWJ sequence is one extended grapheme cluster |
| Code points | **7** | 4 people + 3 joiners |
| UTF-16 code units | **11** | 4 surrogate pairs (2 each) + 3 BMP joiners (1 each) |
| UTF-8 bytes | **25** | 4 × 4 bytes + 3 × 3 bytes |

So in JavaScript, `'👨‍👩‍👧‍👦'.length` is `11`; `[...'👨‍👩‍👧‍👦'].length` is `7`; and only `Intl.Segmenter` (grapheme granularity) tells you the truth a user would recognize: `1`.

Verify one of those UTF-8 encodings by hand, Lesson 3 style. U+1F468 is 0x1F468 = binary `0 0001 1111 0100 0110 1000` — 17 significant bits, so it needs the 4-byte pattern `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` (21 payload bits). Zero-pad to 21 bits and slice 3/6/6/6:

```
U+1F468 = 000 011111 010001 101000
          ↓      ↓      ↓      ↓
11110000 10011111 10010001 10101000
   F0       9F       91       A8
```

And the surrogate pair, Lesson 4 style: 0x1F468 − 0x10000 = 0xF468 = `0000111101 0001101000` (20 bits). High 10 bits 0x03D + 0xD800 = **0xD83D**; low 10 bits 0x068 + 0xDC00 = **0xDC68**.

### Fallback: when the LEGO build isn't recognized

A ZWJ sequence is a *request*, not a command. Rendering goes through a pipeline: your code produces code points → the shaping engine and emoji font look up the sequence → if the font has a ligature-like entry for the whole sequence, you get one fused glyph; if not, the ZWJs render as nothing (they're zero-width) and you see the pieces: 👨 👩 👧 👦 as four separate emoji.

This graceful degradation is by design. It means a new composed emoji "works" — legibly, if uglily — on old systems. It also means **what the user sees depends on their platform**, which is why the same message can look different on iOS, Android, Windows, and a terminal. Unicode publishes the set of **RGI sequences** ("Recommended for General Interchange") in its emoji data files (`emoji-zwj-sequences.txt` and friends) — the sequences vendors are expected to support with fused glyphs. Nothing stops you from inventing a non-RGI sequence like 🐢 ZWJ 🚀; it's well-formed Unicode, it just won't fuse anywhere.

```mermaid
graph TD
    A["Code points in memory<br/>U+1F468 U+200D U+1F469 U+200D U+1F467 U+200D U+1F466"] --> B{"Does the emoji font have<br/>a glyph for the full sequence?"}
    B -- yes --> C["One fused glyph: 👨‍👩‍👧‍👦"]
    B -- no --> D["ZWJs render as nothing;<br/>fallback: 👨👩👧👦 (four glyphs)"]
    C --> E["Either way: still ONE<br/>grapheme cluster to the cursor,<br/>7 code points, 25 UTF-8 bytes"]
    D --> E
```

**The same bytes render as one glyph or four depending on font support — but the underlying string, and how your code must treat it, never changes.**

### The grammar of composed emoji

The common RGI shapes, with real examples you can decompose:

- **Skin tone:** base + modifier. 👍🏽 = U+1F44D U+1F3FD. Two code points, one grapheme. The modifier is *not* preceded by ZWJ.
- **Emoji presentation:** base + VS16. ❤️ = U+2764 U+FE0F (`E2 9D A4` + `EF B8 8F` in UTF-8).
- **Profession/role:** person + ZWJ + object. 👩‍🚒 (woman firefighter) = U+1F469 U+200D U+1F692.
- **Role with a BMP symbol needing VS16 inside the sequence:** 👩‍⚕️ (woman health worker) = U+1F469 U+200D U+2695 U+FE0F — note the variation selector sits *inside* the ZWJ sequence, after the dual-natured U+2695.
- **Gendering:** emoji + ZWJ + U+2640/U+2642 + VS16. 🏃‍♀️ (woman running) = U+1F3C3 U+200D U+2640 U+FE0F.
- **Concept mashup:** 🐻‍❄️ (polar bear) = U+1F43B U+200D U+2744 U+FE0F — a bear glued to a snowflake. 🏳️‍🌈 (rainbow flag) = U+1F3F3 U+FE0F U+200D U+1F308 — white flag (with VS16) glued to a rainbow.
- **Combined:** skin tone *and* ZWJ *and* gender can stack: 🧑🏾‍💻, 👮🏻‍♀️, and family emoji where each member carries a tone.
- **Keycaps:** digit + VS16 + U+20E3 COMBINING ENCLOSING KEYCAP. 1️⃣ = U+0031 U+FE0F U+20E3 — an ASCII digit is the base!
- **Flags:** exactly two regional indicators. 🇫🇷 = U+1F1EB U+1F1F7.

### Why flags are the cruelest case

Regional indicators break the usual "look at the neighboring character" logic, because *every* regional indicator looks the same class-wise. Given the stream `🇺🇸🇫🇷` — four regional indicators U+1F1FA U+1F1F8 U+1F1EB U+1F1F7 — the only way to know the boundaries is to **count pairs from the start of the RI run**. Unicode's grapheme rules (GB12/GB13 in UAX #29) say: break only after an *even* number of regional indicators. Chop the stream at the wrong spot and U+1F1F8 U+1F1EB (S + F) suddenly wants to render... whatever the vendor does with "SF" — and the following flags all shift. One deleted character can silently rewrite every flag after it. This is why flag emoji are the classic torture test for text editors, terminal emulators, and truncation code.

Similarly, UAX #29's rule GB11 is what keeps ZWJ sequences whole: don't break between an Extended_Pictographic character and a following Extended_Pictographic when a ZWJ (plus any extend characters) sits between them. Skin-tone modifiers and variation selectors are Extend characters, so they never start a new cluster.

```mermaid
flowchart TD
    S["Next code point after<br/>current emoji cluster"] --> Q1{"Is it U+FE0F / U+FE0E<br/>or a skin-tone modifier<br/>U+1F3FB..U+1F3FF?"}
    Q1 -- yes --> EXT["Extend: same grapheme cluster"]
    Q1 -- no --> Q2{"Is it U+200D ZWJ?"}
    Q2 -- yes --> Q3{"Is the code point after<br/>the ZWJ Extended_Pictographic?"}
    Q3 -- yes --> EXT
    Q3 -- no --> BRK["Boundary: new cluster"]
    Q2 -- no --> Q4{"Regional indicator following<br/>an ODD run of regional indicators?"}
    Q4 -- yes --> EXT
    Q4 -- no --> BRK
```

**A code point joins the current emoji cluster if it's a modifier/selector, if it rides in on a ZWJ, or if it completes a flag pair — otherwise it starts a new grapheme.**

> **Common misconception:** "The ZWJ sequences that render as one glyph are single characters that Unicode added." No — the whole point is that they are *not* single code points. There is no code point for 👨‍👩‍👧‍👦, no code point for 👩‍⚕️, no code point for 🇺🇸. They exist only as sequences, fused (or not) at render time. If you write code assuming one visible emoji ⇒ one code point — or worse, one `char` — composed emoji will break it. The related trap: assuming the set of valid emoji is fixed. Vendors and Unicode add new RGI sequences regularly, often from *existing* code points, so a "list of all emoji" baked into your validator rots.

### What this does to real code

Every earlier rung's lie compounds here:

- **Length checks.** A tweet-style "280 characters" counter that counts UTF-16 units charges a user 11 for one family. Counting code points charges 7. Only grapheme counting charges 1. (Counting *bytes* for a database column limit is yet another answer: 25.)
- **Truncation.** Cutting a string after N bytes/units/code points can slice mid-surrogate (ill-formed string), mid-sequence (family becomes "man ZWJ woman ZWJ girl" + orphan), or mid-flag-pair (all following flags shift). Truncate at grapheme boundaries, then re-measure in your storage unit.
- **Reversal / iteration.** Reversing by code point turns 👍🏽 (U+1F44D U+1F3FD) into U+1F3FD U+1F44D — a floating skin-tone swatch followed by a default-yellow thumb. Modifiers only bind *backward*.
- **Search and dedupe.** ❤ (U+2764) and ❤️ (U+2764 U+FE0F) are different strings that usually look near-identical. 👍 and 👍🏽 differ by one invisible-to-the-untrained-eye modifier. Decide explicitly whether your matching strips VS16 and skin tones.
- **Sanitizers and filters.** Naïve "strip invisible characters" passes that delete U+200D or U+FE0F don't clean the string — they *change which emoji it is*. A profanity/PII filter that iterates code units can also split pairs and emit U+FFFD garbage downstream (foreshadowing Lesson 9).

## The workflow (copy this)

When an emoji-bearing string does something weird, decompose before you theorize:

1. **Dump code points.** In a JS console or Node REPL:
   ```js
   const s = '👨‍👩‍👧‍👦';
   [...s].map(c => 'U+' + c.codePointAt(0).toString(16).toUpperCase().padStart(4, '0'));
   // ['U+1F468','U+200D','U+1F469','U+200D','U+1F467','U+200D','U+1F466']
   ```
   In Python: `[f'U+{ord(c):04X}' for c in s]`.
2. **Measure with all four rulers.**
   ```js
   s.length;                                          // UTF-16 code units
   [...s].length;                                     // code points
   new TextEncoder().encode(s).length;                // UTF-8 bytes
   [...new Intl.Segmenter('en', {granularity: 'grapheme'}).segment(s)].length; // graphemes
   ```
3. **Classify each code point** against the brick vocabulary: base? ZWJ (U+200D)? VS16/VS15 (U+FE0F/U+FE0E)? Skin modifier (U+1F3FB–U+1F3FF)? Regional indicator (U+1F1E6–U+1F1FF)? Tag character (plane 14)?
4. **Reconstruct the intended sequence grammar** (base [modifier] [VS16] (ZWJ base [modifier] [VS16])\*) and check it against Unicode's published emoji sequence data if you need to know whether it's RGI.
5. **Locate the bug class.** Wrong count → wrong ruler. Pieces displayed separately → font lacks the sequence (or a sanitizer ate the ZWJ/VS16). Corrupted rendering after edit → a split mid-cluster (check flags and surrogates first). Two "identical" strings unequal → VS16/modifier/ZWJ differences (hex-dump both).
6. **Fix at the grapheme layer.** Any user-facing count, cursor move, deletion, or truncation goes through a grapheme segmenter (`Intl.Segmenter` in JS, ICU `BreakIterator` elsewhere, `unicode-segmentation` in Rust, `grapheme` packages in Go/Python). Never hand-roll the rules.

## Produce the artifact

Build an **emoji dissector** — a small script (Node or Python, ~60 lines) that takes a string and prints a forensic table. Requirements:

1. For each code point: the `U+XXXX` value, its UTF-8 bytes in hex, its UTF-16 code unit(s) in hex, and a classification (`BASE`, `ZWJ`, `VS16`, `VS15`, `SKIN-1-2`…`SKIN-6`, `REGIONAL(letter)`, `TAG`, `KEYCAP`, `OTHER`) — the ranges in this lesson are enough, no library needed for classification.
2. A footer with the four-ruler measurement: graphemes (use `Intl.Segmenter` or an equivalent library — this part you don't hand-roll), code points, UTF-16 units, UTF-8 bytes.
3. Run it on at least these six inputs and save the output as `emoji-dissection.txt`:
   - 👨‍👩‍👧‍👦 (ZWJ family)
   - 👍🏽 (skin tone)
   - ❤️ vs ❤ (VS16 pair — show they differ)
   - 🇺🇸🇫🇷 (adjacent flags)
   - 👩‍⚕️ (ZWJ + VS16 inside one sequence)
   - 1️⃣ (keycap — note the ASCII base)
4. Add three sentences at the bottom of the file answering: which input has the biggest gap between `length`-style count and grapheme count, which input would be silently corrupted by "remove invisible characters," and which input changes meaning if you delete one code point from the middle.

Done = the table's UTF-8 bytes for U+1F468 read `F0 9F 91 A8` and your family row count matches 1/7/11/25.

## Pitfalls

- **Counting emoji with `.length`.** Every composed emoji inflates it. Any user-facing limit enforced in UTF-16 units or bytes will feel arbitrary and unfair to emoji-heavy users; conversely, grapheme-based limits can hide huge byte payloads (one family emoji ≈ 25 bytes), so enforce storage limits in bytes *and* display limits in graphemes, separately.
- **Stripping "zero-width junk."** Security-minded sanitizers love deleting zero-width characters (a legitimate concern — wait for Lesson 10). Deleting U+200D or U+FE0F blindly shatters every composed emoji in the input. Whitelist them in emoji context or strip only outside Extended_Pictographic runs.
- **Splitting a regional-indicator run at an odd offset.** Truncation, pagination, or diffing that lands between the two halves of a flag re-pairs every flag after the cut. Always segment RI runs in pairs from the run start.
- **Assuming rendering equals identity.** ❤ and ❤️ compare unequal; 👍 and 👍🏽 compare unequal; a fused family and four separate people can be the *same* string on two devices. Never eyeball emoji equality; hex-dump.
- **Testing only on your own platform.** A non-RGI or newly minted sequence can fuse on your Mac and shatter on the user's Android. If exact appearance matters (branding, moderation screenshots), treat emoji rendering as platform-dependent output, not string content.
- **Normalization surprises don't apply — but that breeds false confidence.** NFC/NFD (Lesson 6) leave emoji sequences alone (there are no canonical decompositions in play), so "we normalize everything" does nothing to unify ❤ vs ❤️ or tone variants. Emoji equivalence is a *separate* policy you must define yourself.
- **Regexing emoji with `.` or `[\u{1F300}-\u{1FAFF}]`.** A single `.` matches one code *point* at best (with the `u` flag) — never a whole cluster. Matching "one emoji" correctly requires the emoji-sequence grammar or a library; in modern JS, `/\p{RGI_Emoji}/v` exists for exactly this.

## Terms used

- **ZWJ (U+200D, Zero Width Joiner):** invisible glue character requesting that adjacent emoji fuse into one glyph.
- **ZWJ sequence:** two or more emoji joined by ZWJs, rendered as a single glyph when supported (👨‍👩‍👧‍👦, 👩‍⚕️).
- **Variation selector (VS15 U+FE0E / VS16 U+FE0F):** invisible suffix selecting text vs emoji presentation for dual-natured characters.
- **Emoji modifier:** the five skin-tone characters U+1F3FB–U+1F3FF (Fitzpatrick scale), binding to the immediately preceding modifier-base emoji.
- **Regional indicator symbols:** the 26 characters U+1F1E6–U+1F1FF; a pair spelling an ISO country code renders as a flag.
- **Tag sequence:** plane-14 tag characters after U+1F3F4, spelling a subdivision code (e.g. `gbsct`), terminated by U+E007F CANCEL TAG.
- **RGI (Recommended for General Interchange):** the Unicode-published set of emoji sequences vendors are expected to render fused.
- **Extended_Pictographic:** the Unicode property marking emoji-capable characters, used by grapheme rule GB11 to keep ZWJ sequences unbroken.
- **Fallback rendering:** displaying an unsupported ZWJ sequence as its component emoji side by side.

## Going deeper

- **UTS #51, "Unicode Emoji"** — the definitive spec for emoji properties, sequence grammar (ED-14 through ED-17), presentation selectors, modifiers, and RGI; its data files (`emoji-zwj-sequences.txt`, `emoji-sequences.txt`, `emoji-test.txt`) are the ground truth your dissector can be checked against.
- **UAX #29, "Unicode Text Segmentation"** — the extended grapheme cluster rules, including GB11 (ZWJ) and GB12/GB13 (regional-indicator pairing), referenced throughout this lesson.
- **Unicode's emoji charts at unicode.org/emoji/charts/** — browsable lists of every RGI sequence with per-vendor glyph renderings; the fastest way to see fallback and platform divergence with your own eyes.
- **Mathias Bynens, "JavaScript has a Unicode problem"** — the classic essay on JS string lies, extended naturally by emoji; pairs with Lesson 4.
- **UTS #35 / CLDR emoji annotations** — where emoji names and keywords for search/palettes come from, if you build emoji pickers.

## Check yourself

1. Decompose 👨‍👩‍👧‍👦 from memory: how many code points, UTF-16 code units, UTF-8 bytes, and grapheme clusters, and why those numbers?
2. What is the difference in role between U+200D and U+FE0F, and what breaks if a sanitizer strips each one?
3. Why does no country flag have its own code point, and what does that imply about splitting a run of regional indicator symbols?
4. A user reports that your app shows "👩 ⚕" where their friend typed a single woman-health-worker emoji. Name two distinct causes and how you'd tell them apart.
5. Why doesn't NFC normalization make ❤ and ❤️ compare equal, and what does that mean for deduplicating emoji reactions?

<details><summary>Answers</summary>

1. **7 code points** (MAN, WOMAN, GIRL, BOY + 3 ZWJs), **11 UTF-16 units** (four astral emoji = 4 surrogate pairs = 8 units, plus 3 single-unit BMP ZWJs), **25 UTF-8 bytes** (4 × 4-byte emoji + 3 × 3-byte ZWJs), **1 grapheme cluster** (GB11 keeps ZWJ-joined pictographs together).
2. U+200D ZWJ glues two emoji into one requested glyph; U+FE0F VS16 selects emoji (colorful) presentation for a dual-natured character. Stripping ZWJ shatters composed emoji into their components (family → four people). Stripping VS16 flips presentation, turning ❤️ into text-style ❤ and breaking sequences like 👩‍⚕️ that carry VS16 internally.
3. Unicode deliberately avoided encoding flags directly so it never has to adjudicate what is a country; flags are pairs of regional indicator symbols mapped to ISO 3166 codes by vendors. Because every RI looks the same to segmentation, boundaries are determined only by counting pairs from the start of the run — cutting at an odd offset re-pairs and rewrites every subsequent flag.
4. Cause A: the string is intact (U+1F469 U+200D U+2695 U+FE0F) but the viewer's font/platform lacks the RGI sequence, so it falls back to components — hex-dump shows the ZWJ still present. Cause B: something in your pipeline (sanitizer, truncation, code-unit processing) removed the ZWJ or VS16 — hex-dump shows the glue missing. Same symptom, opposite fix: one is display-side, one is data corruption.
5. NFC/NFD only apply canonical decompositions/compositions, and there is no canonical equivalence between a base character and base+VS16 — they are simply different sequences. So emoji-variant unification (ignoring VS16, ignoring skin tones, treating fallback and fused as equal) is an application-level policy you must implement explicitly, e.g. by stripping VS16 and modifiers in a comparison key.

</details>

## TL;DR

- Modern emoji are **composed sequences**, not single code points: base emoji + ZWJ glue + variation selectors + skin-tone modifiers + regional-indicator pairs + tag characters.
- 👨‍👩‍👧‍👦 = 7 code points = 11 UTF-16 units = 25 UTF-8 bytes = **1 grapheme** — know all four numbers and which ruler each API uses.
- U+200D ZWJ *requests* fusion; unsupported sequences **fall back** to side-by-side components, so the same string looks different across platforms.
- U+FE0F (VS16) selects emoji presentation; ❤ vs ❤️ are different strings that normalization will never unify.
- Skin tones U+1F3FB–U+1F3FF bind to the preceding emoji; reversing by code point orphans them.
- Flags are **pairs** of regional indicators (U+1F1E6–U+1F1FF); cut a run at an odd offset and every following flag silently changes.
- Grapheme rules GB11 (ZWJ) and GB12/13 (RI pairs) from UAX #29 are what keep clusters whole — use `Intl.Segmenter`/ICU, never hand-rolled logic.
- Sanitizers that strip "invisible" characters (ZWJ, VS16) don't clean emoji — they *change* them.
- Enforce byte limits and grapheme limits as **separate** policies; RGI data in UTS #51 defines which sequences vendors support.
- Debugging method: hex-dump code points first, classify each brick, then decide display bug vs data corruption.
