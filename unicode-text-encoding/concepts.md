# The Route Up — Unicode & Text Encoding

Ten rungs from "text is just letters, right?" to setting text policy for whole systems. Each rung assumes only the rungs below it. Canon along the way: the Unicode core spec's conceptual model, the Pike/Thompson UTF-8 origin story, and Spolsky's "Absolute Minimum". Heavy on worked byte-level examples throughout.

## Rung 1 — Bytes vs Text
**Concepts:** bytes vs characters; there is no plain text; ASCII (0-127) and its history; pre-Unicode code pages (Latin-1, Windows-1252, Shift-JIS) and why they collide; encoding as the decoder ring between bytes and characters; what happens when sender and receiver disagree.
**Handle:** *A file never contains text — it contains bytes plus a rumor about the encoding.*
Lesson: [L01 — Bytes Are Not Text](./lessons/L01-bytes-are-not-text.md)

## Rung 2 — The Codespace
**Concepts:** Unicode as a giant numbering, not an encoding; code points and U+ notation; Unicode scalar values; the 17 planes and the ~1.1M codespace; the BMP vs supplementary (astral) planes; character properties and the character/glyph distinction; encodings (UTF-8/16/32) as separate serialization layers.
**Handle:** *Unicode assigns numbers to characters; encodings argue about how to write the numbers down.*
Lesson: [L02 — Code Points and Planes](./lessons/L02-code-points-and-planes.md)

## Rung 3 — UTF-8 Mechanic
**Concepts:** the UTF-8 bit-packing scheme (1-4 bytes); lead bytes vs continuation bytes; hand-encoding U+00E9, U+20AC, U+1F600 to bytes and back; self-synchronization (resync from any byte); ASCII compatibility; overlong encodings and why they're banned; the Pike/Thompson placemat design story and why UTF-8 won the web.
**Handle:** *UTF-8 bytes wear name tags: 0xxxxxxx solo, 110/1110/11110 leaders, 10xxxxxx followers — so you can never get lost mid-stream.*
Lesson: [L03 — UTF-8 by Hand](./lessons/L03-utf8-by-hand.md)

## Rung 4 — Surrogate Territory
**Concepts:** UTF-16 as fixed-width-that-wasn't (UCS-2 legacy); code units vs code points; high and low surrogates (D800-DBFF / DC00-DFFF); computing a surrogate pair by hand for U+1F600; why "😀".length === 2 in JavaScript (and Java/C#); lone surrogates and ill-formed strings; where UTF-16 still lives (JS, Java, Windows APIs, ICU).
**Handle:** *JS strings don't count characters — they count UTF-16 code units, and astral characters cost two.*
Lesson: [L04 — UTF-16, Surrogates, and JS Lies](./lessons/L04-utf16-surrogates-and-js-lies.md)

## Rung 5 — Grapheme Reality
**Concepts:** the four rulers for measuring text — bytes, code units, code points, grapheme clusters; combining marks and precomposed forms ("é" one way or two); extended grapheme clusters as the user-perceived character; why reversing, truncating, slicing, and cursor movement must use grapheme segmentation; tools per language (Intl.Segmenter, ICU BreakIterator, Swift Character).
**Handle:** *Ask "how long is this string?" and the honest answer is "in which of the four units?"*
Lesson: [L05 — Grapheme Clusters](./lessons/L05-grapheme-clusters.md)

## Rung 6 — Normal Forms
**Concepts:** canonical equivalence vs compatibility equivalence; composition and decomposition; NFC, NFD, NFKC, NFKD and when each is right; why visually identical strings fail equality; normalize-at-the-boundary system design; NFC as the web's de facto form; macOS/HFS+ NFD filenames; NFKC's lossiness (ﬁ → fi, ² → 2) and its use in identifiers.
**Handle:** *Normalize is a spelling reform: pick one canonical spelling at the border, or every comparison inside is a coin flip.*
Lesson: [L06 — Normalization: NFC and Friends](./lessons/L06-normalization-nfc-nfd.md)

## Rung 7 — Sorting & Case
**Concepts:** why code-point order is not alphabetical order; collation and the Unicode Collation Algorithm; multi-level comparison (base letter, accents, case); CLDR locale tailorings (Swedish ö vs German ö); case mapping vs case folding; the Turkish dotless-i trap; locale-sensitive lowercasing bugs; Intl.Collator / ICU instead of hand-rolled comparisons.
**Handle:** *Sorting and casing are locale opinions, not string operations — never compare what you haven't folded, never sort what you haven't collated.*
Lesson: [L07 — Case Folding and Collation](./lessons/L07-case-folding-and-collation.md)

## Rung 8 — Emoji Machinery
**Concepts:** emoji as multi-code-point machines; ZWJ sequences (family, profession emoji) decomposed byte-by-byte; skin-tone modifiers (Fitzpatrick); variation selectors (text vs emoji presentation, VS16); regional indicator pairs as flags; keycap sequences; why emoji are the ultimate stress test for lengths, cursors, and databases; grapheme segmentation as the fix.
**Handle:** *An emoji is a tiny sentence: base + joiners + modifiers that render as one glyph — split it anywhere and the sentence collapses.*
Lesson: [L08 — Emoji and ZWJ Sequences](./lessons/L08-emoji-and-zwj-sequences.md)

## Rung 9 — Bug Forensics
**Concepts:** mojibake taxonomy and reverse-engineering ("Ã©" = UTF-8 read as Latin-1, "â€™" = UTF-8 curly quote through Windows-1252); double encoding; the BOM (U+FEFF): byte order in UTF-16, the UTF-8 BOM controversy, invisible-first-character bugs; U+FFFD replacement damage and which corruptions are reversible; charset declaration layers (HTTP, meta, database, terminal) and how they disagree; a diagnostic method: get the raw bytes first.
**Handle:** *Mojibake is a receipt — the exact garbage tells you exactly which decoder lied, so read the bytes and replay the crime.*
Lesson: [L09 — Mojibake and BOM Forensics](./lessons/L09-mojibake-and-bom-forensics.md)

## Rung 10 — Text Security Architect
**Concepts:** homoglyphs and the confusables table; IDN spoofing and punycode display policy; script mixing restrictions and skeleton comparison (UTS #39); username/identifier squatting; bidi-override attacks (Trojan Source) and invisible characters in source code; NFKC + case folding in identifier pipelines; designing a system-wide text policy — encoding at rest, normalization boundaries, comparison rules, and where NOT to normalize (passwords, signatures, raw payloads).
**Handle:** *To a computer "paypal" and "pаypal" differ by one code point; to a human they don't — security lives in that gap, and policy is how you close it.*
Lesson: [L10 — Homoglyphs and Text Security](./lessons/L10-homoglyphs-and-text-security.md)
