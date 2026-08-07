# Unicode & Text Encoding — Dictionary

## A

**ASCII** — A 7-bit character encoding from 1963 that maps 128 values (0–127) to English letters, digits, punctuation, and control codes. It is the common ancestor of most modern encodings; UTF-8 was deliberately designed so that any pure-ASCII file is already valid UTF-8.

## B

**Basic Multilingual Plane (BMP)** — Plane 0 of Unicode, covering code points U+0000 through U+FFFF. It holds most characters in everyday use for living languages, which is why 16-bit encodings once seemed sufficient — and why UTF-16 needed surrogates when Unicode outgrew it.

**bidi override (Trojan Source)** — Unicode bidirectional control characters (like U+202E RIGHT-TO-LEFT OVERRIDE) that force text to render in a different order than it is stored. The "Trojan Source" attack embeds them in source code so that what a human reviewer sees differs from what the compiler executes.

**byte** — An 8-bit unit of storage, the atom of files and network streams. Bytes are not characters: a single character may occupy one to four bytes in UTF-8, and interpreting bytes as text always requires knowing the encoding.

**byte order mark (BOM)** — The code point U+FEFF placed at the start of a text stream to signal encoding and byte order. It is essential for distinguishing UTF-16LE from UTF-16BE, optional and often unwanted in UTF-8 (where it appears as the bytes EF BB BF and can break scripts, JSON parsers, and shebang lines).

## C

**canonical equivalence** — The Unicode relationship between sequences that represent the exact same abstract character and should be indistinguishable, such as precomposed é (U+00E9) and e + combining acute (U+0065 U+0301). Canonically equivalent strings should display and behave identically, but naive byte comparison sees them as different.

**case folding** — Mapping text to a canonical caseless form for case-insensitive comparison. It resembles lowercasing but is a distinct, more aggressive operation defined by Unicode (e.g., German ß folds to "ss"), and unlike case mapping it is designed to be locale-independent by default.

**case mapping** — Converting characters between uppercase, lowercase, and titlecase forms. Unlike ASCII's simple ±32 trick, Unicode case mapping is context- and locale-sensitive, can change string length (ß → SS), and is not always round-trippable.

**character encoding** — A scheme for representing characters as bytes. Conceptually two layers: a mapping from characters to numbers (the coded character set, e.g., Unicode) and a mapping from those numbers to byte sequences (the encoding form, e.g., UTF-8). "Plain text" without a known encoding is just bytes.

**CLDR (Common Locale Data Repository)** — The Unicode Consortium's database of locale-specific rules and data: how each language sorts, formats dates and numbers, names months, pluralizes, and more. It supplies the per-locale tailorings that the Unicode Collation Algorithm applies on top of its default ordering.

**code page** — A legacy vendor-specific table mapping the 256 possible byte values to characters (e.g., IBM/DOS code page 437, Windows code page 1252). Different code pages assign different characters to the same bytes, which is the root cause of classic mojibake.

**code point** — A number in Unicode's range 0 to 0x10FFFF assigned (or reserved) for a character, written like U+0041. It identifies an entry in the Unicode codespace, independent of how it is stored in bytes; one on-screen "character" may be several code points.

**code unit** — The minimal unit a particular encoding form works in: 8 bits for UTF-8, 16 bits for UTF-16, 32 bits for UTF-32. A single code point may need multiple code units — this gap is exactly why JavaScript's `"💩".length` is 2.

**collation** — Determining the sort order of strings. Correct collation is language-dependent (Swedish sorts ö after z; German sorts it near o) and cannot be done by comparing code points or bytes; that only yields "binary order," which no human alphabet follows.

**combining mark** — A code point that modifies the preceding base character rather than standing alone, such as U+0301 COMBINING ACUTE ACCENT. Combining marks let Unicode compose accented and decorated characters instead of encoding every combination, and multiple marks can stack on one base.

**compatibility equivalence** — A weaker Unicode equivalence between characters that represent the same abstract content but with formatting or stylistic differences, such as ﬁ (the ligature U+FB01) and "fi", or superscript ² and 2. Compatibility normalization (NFKC/NFKD) erases these distinctions — useful for searching, lossy for display.

**confusables** — Characters or sequences that look alike to humans, as catalogued in Unicode's confusables data (e.g., Latin "a" and Cyrillic "а"). Security-sensitive systems use confusables data to detect spoofed identifiers, usernames, and domain names.

**continuation byte** — In UTF-8, a trailing byte of a multi-byte sequence, always of the form 10xxxxxx (0x80–0xBF). Because this bit pattern can never begin a character, a decoder can tell at any byte whether it is mid-character — the key to UTF-8's self-synchronization.

## D

**decoding** — Converting bytes back into characters using a specified encoding. Decoding with the wrong encoding is how mojibake is born; decoding invalid sequences typically produces U+FFFD replacement characters or an error, depending on the error policy.

**double encoding** — Encoding already-encoded text a second time, classically decoding UTF-8 bytes as Latin-1 and then re-encoding the garbage as UTF-8. It turns é (C3 A9) into Ã© (C3 83 C2 A9), and each extra round doubles the damage: é → Ã© → Ã‒Â©-style debris.

## E

**emoji modifier (skin tone)** — One of the five Fitzpatrick-scale code points (U+1F3FB–U+1F3FF) that, placed after a human emoji, changes its skin tone. 👋🏽 is two code points rendering as one glyph — another reason emoji break length and slicing assumptions.

**encoding (verb)** — Converting characters into bytes under a specific encoding scheme, the inverse of decoding. A string in memory has no bytes until you encode it; "save as UTF-8" is an encoding step.

**endianness** — The order in which a multi-byte value's bytes are stored: big-endian (most significant first) or little-endian (least significant first). It matters for UTF-16 and UTF-32, where the same code point yields different byte sequences on different architectures — hence the BOM. UTF-8 has no endianness problem because its code unit is one byte.

**extended grapheme cluster** — The precise Unicode-defined (UAX #29) unit corresponding to a user-perceived character: a base code point plus everything bound to it — combining marks, ZWJ sequences, emoji modifiers, regional indicator pairs. This is what should count as "one character" for cursor movement, deletion, and string reversal.

## G

**grapheme cluster** — The informal name for a user-perceived character that may span multiple code points, such as é as e + combining accent, or a family emoji built from several code points joined by ZWJs. "Extended grapheme cluster" is the exact modern definition; in practice the terms are used interchangeably.

**grapheme segmentation** — The process of splitting a string into grapheme clusters, specified by Unicode UAX #29. Required for correct character counting, truncation, and reversal; exposed in libraries like ICU and JavaScript's `Intl.Segmenter` because naive code-unit slicing can cut characters in half.

## H

**high surrogate** — A UTF-16 code unit in the range U+D800–U+DBFF, the first half of a surrogate pair. It carries the upper 10 bits of the offset above U+FFFF and is meaningless on its own.

**homoglyph** — A character that is visually identical or near-identical to another, such as Cyrillic а (U+0430) versus Latin a (U+0061), or the digit 0 versus letter O. Homoglyphs enable spoofing attacks on domains, usernames, and code identifiers.

## I

**IDN (Internationalized Domain Name)** — A domain name containing non-ASCII characters, such as münchen.de. Because DNS itself only handles ASCII, IDNs are transmitted in Punycode form (xn--mnchen-3ya.de), and their existence created the homoglyph phishing problem (е.g., "аpple.com" with a Cyrillic а).

## L

**Latin-1 (ISO 8859-1)** — An 8-bit encoding extending ASCII with Western European characters in 0xA0–0xFF. Notable because its 256 byte values map exactly to Unicode's first 256 code points, and because it is frequently confused with Windows-1252, which differs in the 0x80–0x9F range.

**lead byte** — In UTF-8, the first byte of a character's sequence. Its high bits announce the sequence length: 0xxxxxxx is a complete 1-byte (ASCII) character, 110xxxxx starts a 2-byte sequence, 1110xxxx a 3-byte, 11110xxx a 4-byte.

**locale** — An identifier bundling language, region, and optional variants (like en-US, tr-TR, de-DE) that selects culture-specific behavior: sorting, casing, date and number formats. Many text operations that look universal — collation, case mapping — are actually locale-dependent.

**lone surrogate** — A surrogate code unit appearing without its partner, typically produced by slicing a UTF-16/JavaScript string in the middle of a surrogate pair. Lone surrogates are ill-formed: they cannot be encoded to valid UTF-8 and usually become U+FFFD when converted.

**low surrogate** — A UTF-16 code unit in the range U+DC00–U+DFFF, the second half of a surrogate pair, carrying the lower 10 bits of the offset above U+FFFF.

## M

**mojibake** — Garbled text produced by decoding bytes with the wrong encoding — the classic symptom being "Ã©" where "é" was intended (UTF-8 bytes read as Latin-1/Windows-1252). The word is Japanese for "character transformation," coined by users who saw it constantly in the code-page era.

## N

**NFC (Normalization Form C)** — Canonical decomposition followed by canonical composition: combining sequences are recombined into precomposed characters where possible (e + ´ becomes é, U+00E9). The dominant form on the web and the usual right answer for storage and interchange.

**NFD (Normalization Form D)** — Canonical decomposition: precomposed characters are split into base + combining marks in canonical order (é becomes e + U+0301). Used internally by some systems — notably classic macOS HFS+ filenames — which is why files round-tripped through a Mac can compare unequal to their NFC twins.

**NFKC (Normalization Form KC)** — Compatibility decomposition followed by canonical composition: in addition to NFC's work, it erases formatting distinctions — ligature ﬁ becomes fi, fullwidth Ａ becomes A, ² becomes 2. Lossy by design; appropriate for identifiers, search keys, and security checks, not for preserving text.

**NFKD (Normalization Form KD)** — Compatibility decomposition without recomposition: the fully decomposed, compatibility-flattened form. The decomposed counterpart of NFKC.

**normalization** — Converting a string to one of the four standard Unicode forms (NFC, NFD, NFKC, NFKD) so that equivalent strings become byte-identical and comparable. Without it, "café" can fail to equal "café" because one uses a precomposed é and the other a combining sequence.

## O

**overlong encoding** — An ill-formed UTF-8 sequence that encodes a code point in more bytes than necessary, such as C0 AF for "/" instead of 2F. The spec bans them because decoders that accepted overlongs let attackers smuggle characters (like path separators or NUL) past byte-level security filters.

## P

**plane** — One of 17 blocks of 65,536 code points that partition the Unicode codespace (planes 0–16, U+0000 to U+10FFFF). Plane 0 is the BMP; planes 1–16 are the supplementary planes.

**precomposed character** — A single code point representing a base character plus diacritic(s), like é (U+00E9) or ñ (U+00F1), included in Unicode largely for round-trip compatibility with legacy encodings. Each has a canonical decomposition into base + combining marks.

**punycode** — The ASCII-compatible encoding (RFC 3492) that represents Unicode domain labels using only letters, digits, and hyphens, prefixed with "xn--". It is how IDNs travel through ASCII-only DNS: münchen becomes xn--mnchen-3ya.

## R

**regional indicator** — One of the 26 code points U+1F1E6–U+1F1FF representing letters A–Z; a pair of them forms a country flag emoji (🇫 + 🇷 renders as the French flag). A single regional indicator is valid but flagless, and segmentation must pair them correctly or flags split in half.

**replacement character (U+FFFD)** — The black diamond with a question mark (�) that decoders substitute for bytes they cannot interpret. Seeing it means data was already damaged or misdecoded upstream; the W3C/WHATWG best practice is one U+FFFD per maximal bad subsequence rather than per bad byte.

## S

**self-synchronizing** — The UTF-8 property that character boundaries are detectable from any position in the stream, because lead bytes and continuation bytes have disjoint bit patterns. A decoder that lands mid-character can resynchronize by skipping at most three bytes, corruption stays local, and byte-oriented tools (grep, strchr on ASCII delimiters) keep working — central to why UTF-8 won.

**supplementary (astral) planes** — Planes 1–16, holding code points above U+FFFF (U+10000–U+10FFFF): most emoji, historic scripts, rare CJK ideographs, mathematical alphanumerics. "Astral" is informal jargon. These are the characters that require surrogate pairs in UTF-16 and 4 bytes in UTF-8.

**surrogate pair** — Two 16-bit UTF-16 code units — a high surrogate followed by a low surrogate — that together encode one supplementary-plane code point. Example: U+1F600 😀 is D83D DE00. The pair mechanism encodes the code point's offset from U+10000 in 10+10 bits.

## T

**Turkish dotless i** — The canonical example of locale-sensitive casing: Turkish has both dotted i/İ and dotless ı/I, so lowercasing "I" gives "ı" in a Turkish locale but "i" elsewhere. Programs that call locale-default case functions on protocol strings (like "MAIL" or file paths) have shipped real bugs — and at least one security vulnerability class — because of it.

## U

**U+ notation** — The standard way to name a code point: "U+" followed by four to six uppercase hex digits, e.g., U+0041 for A, U+1F4A9 for 💩. It names the abstract code point, saying nothing about its byte representation.

**Unicode** — The universal character set assigning a code point to essentially every character in every writing system, plus symbols and emoji, maintained by the Unicode Consortium. It is a character repertoire and a body of rules (normalization, segmentation, bidi, collation) — not itself a byte encoding; that is the job of UTF-8/16/32.

**Unicode Collation Algorithm (UCA)** — The Unicode standard (UTS #10) for sorting strings using multi-level comparison: base letters first, then accents, then case, then tie-breakers. It provides a default ordering table (DUCET) that locales tailor via CLDR data; ICU is the reference-quality implementation.

**Unicode scalar value** — Any code point except the surrogate range U+D800–U+DFFF: the values that may legally be encoded in UTF-8/16/32. Rust's `char` and well-formed text APIs are defined over scalar values; JavaScript strings, being arbitrary sequences of 16-bit units, are not.

**UTF-8** — The variable-width encoding (1–4 bytes per scalar value) designed by Ken Thompson and Rob Pike in 1992 — famously sketched on a placemat — for Plan 9. ASCII bytes encode themselves, no byte of a multi-byte character is a valid ASCII byte, it is self-synchronizing and endianness-free, and it now dominates the web (~98% of pages). Example: é is C3 A9; 💩 is F0 9F 92 A9.

**UTF-16** — The variable-width encoding using one 16-bit code unit for BMP characters and a surrogate pair for everything else. It is the internal string representation of JavaScript, Java, Windows, and C#, a legacy of the era when Unicode was believed to fit in 16 bits (UCS-2) — the root cause of `length`, indexing, and slicing lies in those languages.

**UTF-32** — The fixed-width encoding: every scalar value is one 32-bit code unit. It gives O(1) code point indexing at the cost of 4 bytes per character, but constant-time code points still do not give you constant-time grapheme clusters, so its practical advantage is smaller than it looks. Rarely used for storage or interchange.

## V

**variation selector** — An invisible code point (U+FE00–U+FE0F) that requests a specific rendering of the preceding character. The important ones for emoji: U+FE0F (VS16) requests colorful emoji presentation and U+FE0E (VS15) requests plain text presentation — why ☂ and ☂️ differ by one hidden code point.

## W

**Windows-1252** — Microsoft's superset of Latin-1 that fills the 0x80–0x9F control range with printable characters: curly quotes, em dash, €, ™. Web browsers deliberately treat labels claiming "ISO-8859-1" as Windows-1252; the classic "â€™" mojibake is a UTF-8 right single quote (E2 80 99) decoded as Windows-1252.

## Z

**zero-width joiner (ZWJ)** — The invisible code point U+200D that requests adjacent characters be rendered as a joined form. It glues emoji into composite glyphs: 👨 + ZWJ + 👩 + ZWJ + 👧 renders as a single family emoji 👨‍👩‍👧 — one grapheme cluster, seven code points, and a stress test for every string API.
