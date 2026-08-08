Unicode Text Encoding. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/high-level-lesson.md)
5. [Bytes Are Not Text](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/lessons/L01-bytes-are-not-text.md)
6. [Code Points And Planes](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/lessons/L02-code-points-and-planes.md)
7. [Utf8 By Hand](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/lessons/L03-utf8-by-hand.md)
8. [Utf16 Surrogates And Js Lies](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/lessons/L04-utf16-surrogates-and-js-lies.md)
9. [Grapheme Clusters](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/lessons/L05-grapheme-clusters.md)
10. [Normalization Nfc Nfd](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/lessons/L06-normalization-nfc-nfd.md)
11. [Case Folding And Collation](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/lessons/L07-case-folding-and-collation.md)
12. [Emoji And Zwj Sequences](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/lessons/L08-emoji-and-zwj-sequences.md)
13. [Mojibake And Bom Forensics](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/lessons/L09-mojibake-and-bom-forensics.md)
14. [Homoglyphs And Text Security](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/lessons/L10-homoglyphs-and-text-security.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/unicode-text-encoding/dictionary.md)


Part 1. Index.

Unicode & Text Encoding.
From raw bytes to emoji forensics: a ten rung ladder that turns "text just works" into a model you can debug, encode by hand, and threat model.
Rubric
Concepts
Dictionary
High Level Lesson

Lessons.


Part 2. Rubric.

Rate Yourself 1 10, Unicode & Text Encoding.

Read each level top to bottom. Your level is the highest one where every descriptor is true without looking anything up. Be honest, this guide works best when you start one rung below where your ego wants to.

Level 1, Bytes vs Text.
You know that a file is bytes, not "text", and that you need an encoding to turn bytes into characters.
You can explain what ASCII is and roughly what range it covers (0 127).
You've heard that "plain text" doesn't really exist but couldn't defend the claim in detail.

Level 2, The Codespace.
You can read U+ notation (e.g. U+00E9) and explain what a code point is.
You know Unicode is a numbering of characters, separate from any byte encoding.
You can say what the BMP is and that emoji live outside it in supplementary planes.

Level 3, UTF 8 Mechanic.
You can hand encode a code point like U+00E9 or U+20AC into UTF 8 bytes on paper.
You can look at a byte like 0xC3 or 0x82 and say whether it's ASCII, a lead byte, or a continuation byte.
You can explain why UTF 8 is self synchronizing and why that plus ASCII compatibility made it win.
You know the 1/2/3/4 byte ranges of UTF 8 and why overlong encodings are forbidden.

Level 4, Surrogate Territory.
You can explain why "😀".length is 2 in JavaScript and what a surrogate pair is.
You can compute the surrogate pair for an astral code point (or at least walk the algorithm).
You know the difference between code units and code points, and which one JS/Java/C strings index by.
You know what a lone surrogate is and why it makes a string ill formed.

Level 5, Grapheme Reality.
You can explain why "é" can be one code point or two, and why "👍🏽" is one grapheme but many code units.
You know that "reverse a string" and "truncate to N characters" are trick questions, and what the correct unit usually is.
You can name grapheme clusters as the thing users perceive as characters, and know your language's tool for iterating them.

Level 6, Normal Forms.
You can explain canonical vs compatibility equivalence and place NFC, NFD, NFKC, NFKD on that map.
You know why two visually identical strings can fail an equality check, and where in a system you'd normalize to fix it.
You can say which form the web mostly uses (NFC), what macOS filenames historically did (NFD ish), and why NFKC is lossy.

Level 7, Sorting & Case.
You can explain why byte order sort is wrong for humans and what collation adds.
You know the Turkish i problem and why lowercase/uppercase is locale sensitive.
You can distinguish case mapping from case folding and know which to use for case insensitive comparison.
You've used or can describe locale aware comparison (UCA/CLDR, ICU, Intl.Collator) rather than rolling your own.

Level 8, Emoji Machinery.
You can decompose a family emoji or a flag into its constituent code points (ZWJ sequences, regional indicators).
You know what variation selectors and skin tone modifiers do at the code point level.
You can predict where naive length/segmentation code breaks on emoji and how grapheme segmentation handles it.

Level 9, Bug Forensics.
Shown mojibake like "Ã©" or "â€™", you can reverse engineer the exact mis decode chain that produced it.
You can explain what a BOM is, when it appears, and the bugs it causes (and the rare cases it helps).
You can diagnose double encoding and replacement character (U+FFFD) damage and say which corruptions are reversible.

Level 10, Text Security Architect.
You can threat model homoglyph/confusable attacks (IDN spoofing, username squatting) and pick the right defense (skeleton comparison, script restriction, punycode display).
You know bidi override tricks (Trojan Source) and where invisible characters can hide in code and identifiers.
You can set encoding, normalization, comparison, and storage policy for a whole system, and justify every choice, including where NOT to normalize.
Colleagues bring you their weirdest text bugs, and you have a systematic method rather than folklore.


Part 3. Concepts.

The Route Up, Unicode & Text Encoding.

Ten rungs from "text is just letters, right?" to setting text policy for whole systems. Each rung assumes only the rungs below it. Canon along the way: the Unicode core spec's conceptual model, the Pike/Thompson UTF 8 origin story, and Spolsky's "Absolute Minimum". Heavy on worked byte level examples throughout.

Rung 1, Bytes vs Text.

Concepts: bytes vs characters; there is no plain text; ASCII (0 127) and its history; pre Unicode code pages (Latin 1, Windows 1252, Shift JIS) and why they collide; encoding as the decoder ring between bytes and characters; what happens when sender and receiver disagree.
Handle: A file never contains text, it contains bytes plus a rumor about the encoding.
Lesson: L01, Bytes Are Not Text

Rung 2, The Codespace.

Concepts: Unicode as a giant numbering, not an encoding; code points and U+ notation; Unicode scalar values; the 17 planes and the 1.1M codespace; the BMP vs supplementary (astral) planes; character properties and the character/glyph distinction; encodings (UTF 8/16/32) as separate serialization layers.
Handle: Unicode assigns numbers to characters; encodings argue about how to write the numbers down.
Lesson: L02, Code Points and Planes

Rung 3, UTF 8 Mechanic.

Concepts: the UTF 8 bit packing scheme (1 4 bytes); lead bytes vs continuation bytes; hand encoding U+00E9, U+20AC, U+1F600 to bytes and back; self synchronization (resync from any byte); ASCII compatibility; overlong encodings and why they're banned; the Pike/Thompson placemat design story and why UTF 8 won the web.
Handle: UTF 8 bytes wear name tags: 0xxxxxxx solo, 110/1110/11110 leaders, 10xxxxxx followers, so you can never get lost mid stream.
Lesson: L03, UTF 8 by Hand

Rung 4, Surrogate Territory.

Concepts: UTF 16 as fixed width that wasn't (UCS 2 legacy); code units vs code points; high and low surrogates (D800 DBFF / DC00 DFFF); computing a surrogate pair by hand for U+1F600; why "😀".length === 2 in JavaScript (and Java/C ); lone surrogates and ill formed strings; where UTF 16 still lives (JS, Java, Windows APIs, ICU).
Handle: JS strings don't count characters, they count UTF 16 code units, and astral characters cost two.
Lesson: L04, UTF 16, Surrogates, and JS Lies

Rung 5, Grapheme Reality.

Concepts: the four rulers for measuring text, bytes, code units, code points, grapheme clusters; combining marks and precomposed forms ("é" one way or two); extended grapheme clusters as the user perceived character; why reversing, truncating, slicing, and cursor movement must use grapheme segmentation; tools per language (Intl.Segmenter, ICU BreakIterator, Swift Character).
Handle: Ask "how long is this string?" and the honest answer is "in which of the four units?"
Lesson: L05, Grapheme Clusters

Rung 6, Normal Forms.

Concepts: canonical equivalence vs compatibility equivalence; composition and decomposition; NFC, NFD, NFKC, NFKD and when each is right; why visually identical strings fail equality; normalize at the boundary system design; NFC as the web's de facto form; macOS/HFS+ NFD filenames; NFKC's lossiness (ﬁ becomes fi, ² becomes 2) and its use in identifiers.
Handle: Normalize is a spelling reform: pick one canonical spelling at the border, or every comparison inside is a coin flip.
Lesson: L06, Normalization: NFC and Friends

Rung 7, Sorting & Case.

Concepts: why code point order is not alphabetical order; collation and the Unicode Collation Algorithm; multi level comparison (base letter, accents, case); CLDR locale tailorings (Swedish ö vs German ö); case mapping vs case folding; the Turkish dotless i trap; locale sensitive lowercasing bugs; Intl.Collator / ICU instead of hand rolled comparisons.
Handle: Sorting and casing are locale opinions, not string operations, never compare what you haven't folded, never sort what you haven't collated.
Lesson: L07, Case Folding and Collation

Rung 8, Emoji Machinery.

Concepts: emoji as multi code point machines; ZWJ sequences (family, profession emoji) decomposed byte by byte; skin tone modifiers (Fitzpatrick); variation selectors (text vs emoji presentation, VS16); regional indicator pairs as flags; keycap sequences; why emoji are the ultimate stress test for lengths, cursors, and databases; grapheme segmentation as the fix.
Handle: An emoji is a tiny sentence: base + joiners + modifiers that render as one glyph, split it anywhere and the sentence collapses.
Lesson: L08, Emoji and ZWJ Sequences

Rung 9, Bug Forensics.

Concepts: mojibake taxonomy and reverse engineering ("Ã©" = UTF 8 read as Latin 1, "â€™" = UTF 8 curly quote through Windows 1252); double encoding; the BOM (U+FEFF): byte order in UTF 16, the UTF 8 BOM controversy, invisible first character bugs; U+FFFD replacement damage and which corruptions are reversible; charset declaration layers (HTTP, meta, database, terminal) and how they disagree; a diagnostic method: get the raw bytes first.
Handle: Mojibake is a receipt, the exact garbage tells you exactly which decoder lied, so read the bytes and replay the crime.
Lesson: L09, Mojibake and BOM Forensics

Rung 10, Text Security Architect.

Concepts: homoglyphs and the confusables table; IDN spoofing and punycode display policy; script mixing restrictions and skeleton comparison (UTS number 39); username/identifier squatting; bidi override attacks (Trojan Source) and invisible characters in source code; NFKC + case folding in identifier pipelines; designing a system wide text policy, encoding at rest, normalization boundaries, comparison rules, and where NOT to normalize (passwords, signatures, raw payloads).
Handle: To a computer "paypal" and "pаypal" differ by one code point; to a human they don't, security lives in that gap, and policy is how you close it.
Lesson: L10, Homoglyphs and Text Security


Part 4. High Level Lesson.

Unicode & Text Encoding, The High Level Lesson.

Text is the most handled data type in software and the least understood. Every engineer believes they know what a string is, and almost none can say what happens between a keystroke in Tokyo and a byte on a disk in Virginia, which is why text bugs are the cockroaches of production systems: mangled names, duplicate usernames that look identical, search that can't find a file that's plainly there, a two character emoji that crashes a length check, a phishing domain that renders pixel for pixel like your bank's. None of these are exotic. All of them fall out of a small set of ideas that fit in one lesson.

This is that lesson: a complete mini course over the whole ten rung ladder, in one self contained file, written to be read aloud or quizzed from. The arc runs from "a file is bytes plus a rumor" up to "you set the text policy for a whole system." The canon underneath it: the Unicode core specification's conceptual model, Rob Pike's first hand history of how Ken Thompson designed UTF 8 on a diner placemat, and Joel Spolsky's "Absolute Minimum Every Software Developer Must Know About Unicode." Wherever possible the mechanism is worked at the byte level, by hand, because the whole subject stops being mystical the first time you personally turn é into 0xC3 0xA9 with pencil arithmetic.

The through line, stated once and echoed at every rung: "text" is a stack of layers, bytes, code points, code units, grapheme clusters, equivalence classes, locale rules, and nearly every text bug is someone doing an operation at the wrong layer. Length at the wrong layer, equality at the wrong layer, sorting at the wrong layer, security at the wrong layer. Learn which layer each question belongs to and the bugs become predictable, then preventable.

How to use this lesson: read it top to bottom once for the arc, then treat each part as a quiz deck. Every part gives you a Handle, a one sentence mental model worth memorizing verbatim, then the mechanism, one worked example, and self quiz questions. Say the answers out loud; this file is designed for voice.

The 10 Part Map.

Part 1, Bytes vs Text: There Is No Plain Text.

The Handle: A file never contains text, it contains bytes plus a rumor about the encoding.

Start with the physical truth. Storage and networks carry exactly one thing: bytes, numbers from 0 to 255. A byte has no inherent letter ness. The byte 0xE9 is not the letter é; it is the number 233, and it only becomes a letter when some decoder applies a rule that says "in this scheme, 233 means é." That rule is an encoding, and it is the decoder ring between the byte world and the character world. Crucially, the file itself usually does not say which decoder ring to use. The encoding is metadata that lives somewhere else, an HTTP header, a database column setting, a convention, a guess, and when the writer's ring and the reader's ring disagree, you get garbage. That's the entire mechanism of every "weird characters" bug you have ever seen.

The history explains the mess. ASCII, standardized in the 1960s, assigned the numbers 0 through 127 to English letters, digits, punctuation, and control codes, seven bits, leaving the eighth bit of every byte unused. Every vendor on Earth then independently colonized the values 128 through 255. IBM PCs put box drawing characters there; Western Europe got Latin 1 (ISO 8859 1) with é at 0xE9; Windows shipped Windows 1252, which is Latin 1 plus curly quotes and the euro adjacent symbols stuffed into the 0x80, 0x9F range that Latin 1 left as control codes; Russia had KOI8 R; Japan needed thousands of characters, so Shift JIS used pairs of bytes for kanji, with lead bytes and trail bytes whose ranges overlapped confusingly. These schemes are called code pages, and the fatal property is that the same byte means a different character on every page. A byte stream is meaningless without knowing which page wrote it. Before Unicode, an email from Tokyo to Munich was a coin flip.

The practical discipline this rung installs: whenever text looks wrong, your first move is never to squint at the rendered garbage, it is to get the raw bytes. xxd on a file, in Python, a Buffer dump in Node. The bytes are ground truth; every rendering of them is an interpretation. And the professional habit that follows: every API boundary that passes text must state its encoding explicitly. "It's just text" is not a contract; "UTF 8, no BOM" is.

Worked example. Take the word saved by a 1990s French Windows machine: bytes. Six bytes, six characters, because Windows 1252 spends one byte per character and puts é at 0xE9. Now a modern tool reads those bytes assuming UTF 8. The UTF 8 decoder hits 0xE9 and, as you'll be able to verify by hand after Part 3, 0xE9 announces "I'm the first byte of a three byte sequence", but the bytes that follow (, the letters s and u) don't have the continuation shape it demands. Decode error. The tool either dies or substitutes the replacement character �, and the user sees. Same bytes, two readings, one lie. Run the mistake the other direction, write UTF 8, read as Latin 1, and é's two UTF 8 bytes render as two junk characters instead. Both failure shapes are diagnosable purely from the bytes, which is Part 9's whole game.

Self quiz:
Why is the phrase "plain text file" a lie, and what two things does a text file actually consist of?
A byte 0xE9 appears in a file. Name two different characters it could represent under two different encodings, and explain what determines which one is correct.
When text renders as garbage, what is the first diagnostic step, and why is looking at the rendered characters insufficient?

Part 2, The Codespace: Numbers First, Bytes Later.

The Handle: Unicode assigns numbers to characters; encodings argue about how to write the numbers down.

Unicode's founding move was to split one problem into two. Problem one: agree, globally, on a single numbering of every character humans write, one number per character, independent of any computer representation. Problem two, deliberately separate: decide how to serialize those numbers into bytes. Unicode itself is the answer to problem one only. It is a giant phone book, not an encoding. The numbers are called code points, written U+ followed by hexadecimal: U+0041 is A, U+00E9 is é, U+20AC is €, U+1F600 is 😀. When someone says "the Unicode for é," they mean the code point; the bytes come later and vary by encoding.

The codespace runs from U+0000 to U+10FFFF, about 1.1 million slots, organized into 17 planes of 65,536 code points each. Plane 0, code points U+0000 through U+FFFF, is the Basic Multilingual Plane (BMP): nearly every character in live daily use for the world's major languages, Latin, Cyrillic, Greek, Arabic, Hebrew, Devanagari, the main CJK ideographs, Hangul syllables. Planes 1 through 16 are the supplementary planes, informally the astral planes: historic scripts, mathematical alphabets, rare CJK extensions, and, the reason astral characters stopped being ignorable, emoji, which live mostly in Plane 1. The nickname matters operationally: "astral" characters are exactly the ones that need four bytes in UTF 8 and a surrogate pair in UTF 16, so they are exactly where lazy code breaks. Note the ceiling: 17 planes is not a round number; Part 4 explains that U+10FFFF is precisely as far as UTF 16's surrogate mechanism can reach, and the codespace was capped to match.

Two refinements you need for later parts. First, not every number in the range is a legal character value: the range U+D800 through U+DFFF is reserved for UTF 16's surrogate mechanism and can never be a character. Code points excluding the surrogate range are called Unicode scalar values, and encodings encode scalar values only. Second, a code point is an abstract character, not a picture. The picture is a glyph, supplied by a font. One character, many glyphs (every font draws "a" differently); and confusingly, one glyph can serve visually for multiple characters, Latin a and Cyrillic а are distinct code points that most fonts draw identically, which is the seed of Part 10's security problems. Each code point also carries properties in the Unicode Character Database: its name, category (letter, digit, mark, symbol), numeric value, casing behavior, combining class. Real text algorithms consult properties, never hardcoded ranges.

Above this sits the layer split that organizes the whole subject: UTF 8, UTF 16, and UTF 32 are three serialization formats for the same code points. UTF 32 writes each scalar value as a fixed four bytes, simple, fat, rarely stored. UTF 16 uses two bytes for BMP characters and four (a surrogate pair) for astral ones. UTF 8 uses one to four bytes, magnitude dependent. Same phone book, three ways to write the phone numbers down.

Worked example. Place 😀 precisely. Its code point is U+1F600. Is it BMP or astral? The BMP ends at U+FFFF, and 0x1F600 is bigger, so astral, specifically Plane 1, because each plane spans 0x10000 code points and 0x1F600 divided by 0x10000 is 1. Within Plane 1 its offset is 0xF600. From this one placement you can already predict its cost everywhere: four bytes in UTF 8 (astral), a surrogate pair in UTF 16 so JavaScript reports length 2 (Part 4), four bytes in UTF 32 like everything else. One number, consulted against one boundary, U+FFFF, predicts the character's behavior across every system you'll touch.

Self quiz:
What is the difference between a code point and an encoding, and why did Unicode separate them?
What are the surrogate range and the scalar values, and why does the codespace stop at exactly U+10FFFF?
Given code point U+2603 (snowman) and U+1F680 (rocket), which is astral, and what does that predict about each one's size in UTF 8 and UTF 16?

Part 3, UTF 8 by Hand: Bytes That Wear Name Tags.

The Handle: UTF 8 bytes wear name tags: 0xxxxxxx solo, 110/1110/11110 leaders, 10xxxxxx followers, so you can never get lost mid stream.

UTF 8 encodes each scalar value into one to four bytes, chosen purely by the code point's magnitude, using four templates. One byte, template, for U+0000 through U+007F, seven payload bits, and those bytes are bit identical to ASCII, so every ASCII file already is valid UTF 8. Two bytes, for U+0080 through U+07FF, five plus six, eleven payload bits. Three bytes, for U+0800 through U+FFFF, sixteen payload bits, the whole rest of the BMP. Four bytes, plus three continuation bytes, for U+10000 through U+10FFFF, twenty one payload bits, the astral planes. Read the fixed bits as roof signs: a lead byte's count of leading 1 bits announces the total sequence length; every continuation byte has the unmistakable silhouette and can never start a character. Encoding is mechanical: convert the code point to binary, pick the template row by range, left pad the bits to the row's capacity, split them into the slots, prefix the template bits, read off hex.

Worked example, all three sizes. For é, U+00E9: 233 in binary is, eight bits, in the two byte range. Pad to eleven bits, split five and six: and. Prefix: + gives 0xC3; + gives 0xA9. é is C3 A9, memorize this pair; it is the skeleton key to mojibake forensics. For €, U+20AC: binary, sixteen bits exactly, three byte range. Split four six six. Prefix each: E2 82 AC. For 😀, U+1F600: seventeen bits, astral, four byte template. Pad to twenty one bits, split three six six six. Prefix: F0 9F 98 80. That's why nearly every emoji's bytes start F0 9F, the emoji block of Plane 1 shares those high bits.

Now the property that makes UTF 8 great rather than merely clever: self synchronization. Because every byte's role is stamped in its own top bits, a reader dropped at any offset in a stream knows instantly whether it's at a character boundary. See or a lead? You're at a boundary. See? You're mid character, skip forward at most three bytes to resync. Corruption or a mid file seek costs at most one character, never the rest of the stream; older multibyte encodings like Shift JIS could stay desynchronized indefinitely because trail bytes and lead bytes overlapped. Two more gifts follow from the same bit design. ASCII bytes can never appear inside a multibyte sequence, continuations and leads all have the high bit set, so C's NUL terminated strings, Unix path splitting on, and dumb bytewise search all work on UTF 8 unmodified. And UTF 8 has no byte order problem: its unit is the byte, so there's no little endian/big endian variant and no need for a byte order mark.

One rule carries security weight: shortest form is law. The bit mechanics would happily let you encode (U+002F) with the two byte template as C0 AF, an overlong encoding, and both spellings would bit decode to the same slash. The spec forbids it: every scalar value has exactly one valid encoding, the shortest. Why: if a security filter scans raw bytes for to block path traversal but a later decoder accepts C0 AF as a slash, attackers walk straight through, the actual mechanism of the Microsoft IIS traversal worms circa 2000. Consequences: bytes 0xC0 and 0xC1 never appear in valid UTF 8 at all, 0xF5, 0xFF never appear (four byte sequences cap at U+10FFFF), and encodings of surrogates are banned. RFC 3629 also capped UTF 8 at four bytes, the original 1993 design's five and six byte templates are dead.

The history is worth telling because it explains the design pressure. September 1992: X/Open circulates FSS UTF, "File System Safe UTF," seeking a byte oriented Unicode encoding that wouldn't embed bytes like NUL or slash inside characters. Ken Thompson, with Rob Pike at Bell Labs building Plan 9, sketched the leading ones count the length scheme at a New Jersey diner, famously on a placemat, adding the self synchronization the draft lacked. Within days Plan 9 ran UTF 8 end to end, the first OS to do so. UTF 8 then beat the "wide character" consensus of UTF 16 and UTF 32 for one pragmatic reason: it was the only design that let the entire installed base of byte oriented software, C, Unix, SMTP, HTTP, adopt Unicode without rewrites. Today the web is UTF 8 in the high ninety percent range and WHATWG requires it for new HTML.

Self quiz:
Recite the four UTF 8 templates and their code point ranges, then hand encode ñ, U+00F1.
You land on byte 0x9C at a random offset in a huge log file. What do you know, what do you do, and why couldn't you do this in Shift JIS?
What is an overlong encoding, why is C0 AF rejected even though it bit decodes cleanly, and what attack class does the shortest form rule prevent?

Part 4, Surrogate Territory: UTF 16 and the Length That Lies.

The Handle: JS strings don't count characters, they count UTF 16 code units, and astral characters cost two.

UTF 16 is the fossil record of a broken promise. Early Unicode believed 65,536 code points would suffice for all human writing, so the early 90s systems, Java, JavaScript, Windows NT, later C and Cocoa, adopted UCS 2: every character exactly one 16 bit unit, fixed width, clean. Then Unicode admitted it needed more than the BMP, and all those platforms had 16 bit characters welded into their ABIs and string types. The retrofit is the surrogate mechanism: carve 2,048 values out of the BMP, U+D800 through U+DBFF called high surrogates, U+DC00 through U+DFFF called low surrogates, and represent each astral code point as a pair, high then low. That's UTF 16: BMP characters are one 16 bit code unit; astral characters are two. And this is why the codespace ends at U+10FFFF: 1,024 high values times 1,024 low values yields exactly 1,048,576 astral code points, sixteen supplementary planes, plus the BMP makes seventeen. The surrogate carve out is also why those values can never be characters in any encoding: they're structural, like continuation bytes.

Here the vocabulary earns its keep. A code point is the abstract number, U+1F600. A code unit is the fixed size chunk an encoding is built from: 8 bits in UTF 8, 16 in UTF 16, 32 in UTF 32. Every UTF 16 era language exposes strings as arrays of code units while calling them characters, and, indexing, charAt, substring, and slicing all operate on code units. Hence the famous lie: in JavaScript, and equally in Java and C. Index into the middle and you get a lone surrogate, half a character, an ill formed string that will choke a strict UTF 8 encoder downstream (well formed UTF 8 refuses to carry surrogates; encoders either throw or emit replacement characters). Slice a string at an arbitrary code unit index and you can literally cut a character in half. Modern escape hatches exist, JavaScript's string iterator, spread, and for.of walk code points, codePointAt reads a whole pair, String.fromCodePoint builds one, but the default surface everywhere is code units, and code review must know it.

Worked example: compute 😀's surrogate pair by hand. The algorithm: subtract 0x10000 from the code point, leaving a 20 bit number; split it into two 10 bit halves; add the high half to 0xD800 and the low half to 0xDC00. For U+1F600: subtract 0x10000 to get 0xF600, binary padded to twenty bits. High ten bits: = 0x3D; low ten bits: = 0x200. High surrogate: 0xD800 + 0x3D = 0xD83D. Low surrogate: 0xDC00 + 0x200 = 0xDE00. So in JavaScript, is 0xD83D, is 0xDE00, is 2, and reassembles 0x1F600. If you've seen in JSON or logs, you've been reading surrogate pairs all along. Decoding reverses it: subtract the bases, glue the ten bit halves, add 0x10000.

Where UTF 16 still lives, so you know when to care: JavaScript and the entire web platform's string layer, Java, C /.NET, Windows APIs (the W suffixed functions), ICU's internal representation, and consequently many database drivers and text stacks in between. UTF 16 files also come in two byte orders, UTF 16LE and UTF 16BE, which is the original reason the byte order mark exists: U+FEFF at the start of a stream reads as FF FE or FE FF depending on endianness, telling the reader which flavor it holds. Keep that in your pocket for Part 9.

Self quiz:
Why does return 2 in JavaScript, and what is the general rule for which characters cost two code units?
Walk the surrogate pair algorithm for U+1F680 (rocket): what are the high and low surrogates? (Answer: D83D DE80.)
What is a lone surrogate, how does one get created in real code, and what happens when it meets a strict UTF 8 encoder?

Part 5, Grapheme Reality: The Four Rulers.

The Handle: Ask "how long is this string?" and the honest answer is "in which of the four units?"

You now hold three rulers: bytes (encoding dependent storage cost), code units (the encoding's chunks, what JS/Java counts), and code points (Unicode's numbers). This part adds the fourth and most human: the grapheme cluster, what a reader would call "one character," what one arrow key press should traverse, what one backspace should delete. The four give different answers on the same string, and every "length" bug is code using one ruler where the situation demanded another. Storage quotas want bytes. Database column limits usually mean bytes or code units, check which. UTF 16 index arithmetic wants code units. And anything user facing, visible length limits, truncation, reversal, cursor movement, wants graphemes, accept no substitutes.

The mechanism forcing the fourth ruler: Unicode builds some user perceived characters out of several code points. Combining marks are the original case, U+0301 COMBINING ACUTE ACCENT is a code point that renders as an accent stacked onto the preceding base letter. So é can be one code point (precomposed U+00E9) or two (e plus combining acute), and either way a user sees one character. Beyond Latin accents: Devanagari and other Indic scripts combine consonants with vowel signs; Hangul can be spelled as individual jamo; Arabic carries optional vowel points; and emoji (Part 8) chain half a dozen code points into one glyph. Unicode's formal object for "one user perceived character" is the extended grapheme cluster, defined in annex UAX number 29 by a rulebook of the form "don't break between X and Y": don't break between a base and a following combining mark, between a surrogate pair's halves (automatic, segmentation works on code points), between regional indicator pairs, across a zero width joiner, and so on. The rules are data driven from character properties and updated with Unicode versions, which is the practical argument for using a maintained library instead of hand rolling: JavaScript's built in Intl.Segmenter with granularity "grapheme," ICU's BreakIterator everywhere ICU reaches, Swift, alone among mainstream languages, making String natively a collection of grapheme clusters so count just tells the truth.

Now the operations that go wrong without it. Reversal: reverse "café" (decomposed) by code point and the accent, which binds to the preceding character, ends up on the wrong letter, "éfac" becomes accent on nothing then c garbage. Truncation: chop a string at 20 code units for a preview and you can split a surrogate pair (producing a lone surrogate and a � downstream) or orphan a combining mark onto the ellipsis. Character counting: a tweet style visible length limit counted in code units charges a user four "characters" for one emoji. Cursor movement and backspace: an input widget stepping by code point makes the caret land inside a grapheme, and backspace deletes an invisible piece while the visible character stays, users report "the delete key is broken." Every one of these fixes the same way: segment into graphemes first, then operate on whole clusters.

Worked example: one string, four rulers. Take "café" spelled with a decomposed é, followed by one 😀, the code points are c, a, f, e, U+0301, U+1F600. Ruler four, graphemes: 5, the user sees c, a, f, é, and one emoji. Ruler three, code points: 6, the accent is its own code point. Ruler two, UTF 16 code units: 7, five BMP code points at one unit each plus the emoji's surrogate pair; that's what JavaScript says. Ruler one, UTF 8 bytes: 10, four ASCII bytes, two for the combining accent (CC 81), four for the emoji (F0 9F 98 80). Four rulers, four different numbers, 5, 6, 7, 10, on one short string, and each number is the correct answer to a different question. The interview grade skill is hearing "how long is the string" and asking "for what purpose?"

Self quiz:
Name the four rulers and one concrete engineering decision that each ruler is the right tool for.
Why does reversing or truncating by code point corrupt text? Give one failure involving a combining mark and one involving a surrogate pair.
What is an extended grapheme cluster, where is it defined, and what tools give you grapheme segmentation in JavaScript and in ICU based stacks?

Part 6, Normal Forms: One Spelling per Word.

The Handle: Normalize is a spelling reform: pick one canonical spelling at the border, or every comparison inside is a coin flip.

Part 5 revealed that é has two legal spellings, precomposed U+00E9, or e plus combining U+0301. Both are correct Unicode, both render identically, and is false when the sides spell é differently, because equality in every mainstream language compares code units, not meanings. Unicode can't remove the duplicates, round trip compatibility with legacy encodings required the precomposed forms, the combining mark system is the general mechanism, and stability rules forbid unassigning anything. Its answer is normalization: deterministic functions that map every string in an equivalence class to one canonical representative, so "same text" and "same bytes" line up again.

Two equivalence relations, and the four forms fall out of them. Canonical equivalence means "the same abstract character, indistinguishable in meaning and appearance", precomposed vs decomposed é; U+212B ANGSTROM SIGN vs U+00C5 Å. Collapsing it loses nothing and is safe everywhere. Compatibility equivalence is looser and lossy: "same underlying character, different formatting", the ﬁ ligature vs the letters fi, superscript ² vs plain 2, circled ① vs 1, fullwidth ａ vs a. Collapsing that destroys meaning: x² and x2 differ in a physics paper. Cross the two decomposition tables with the choice to recompose or not and you get the four forms. NFD: decompose canonically, stop, accents split out. NFC: decompose canonically, then recompose into precomposed forms, the compact form, the web's de facto standard. NFKD/NFKC: same, but decompose through compatibility mappings too, lossy by design, one way. Mnemonic: D decomposed, C composed, K kompatibility. The algorithm's subtle middle step is canonical ordering: when a base carries multiple combining marks (Vietnamese ệ: circumflex above, dot below), typing order varies, so each mark carries a Canonical Combining Class number and runs of marks are stably sorted by it, dot below's class 220 sorts before above marks' 230, making mark order deterministic before any recomposition. Useful properties: all four forms are idempotent; two strings are canonically equivalent exactly when their normalized forms are code point identical; normalized strings stay normalized under future Unicode versions; but NFC is not preserved by concatenation, joining "e" with a lone combining accent yields a string whose NFC is U+00E9, so re normalize joins.

Worked example at the byte level. "café" in NFC: four code points, five UTF 8 bytes, 63 61 66 C3 A9. The same word in NFD: five code points, six bytes, 63 61 66 65 CC 81 (plain e, then the combining accent's two bytes). Same word to every human; different lengths under every ruler, different SHA 256, different B tree keys. A unique index on username happily admits both spellings as two accounts. And the lossy forms on nastier input: NFC leaves "ﬁle²" untouched (ligature and superscript have only compatibility mappings), while NFKC flattens it to "file2". Whether that flattening is corruption or defense depends entirely on what the string is for, which is the design question.

The placement rule, which is what production incidents actually hinge on: normalize at trust and storage boundaries, once, and make the form part of the data contract. Content, prose, posts, documents, gets NFC at ingress: lossless, compact, what most keyboards already emit. Identifiers, usernames, hostnames, tags, keys, get the lossy hammer, NFKC plus case folding per UAX number 31 or the IETF PRECIS framework, at validation time, because for identifiers the formatting distinctions are pure attack surface: you do not want ﬁle and file to be two registered users. Never NFKC content: turning every mc² into mc2 is data corruption with a standards document attached. Normalize before hashing, signing, or unique indexing, and pin the form in the spec, a signature over NFD bytes will not verify against NFC bytes of the "same" text. The canonical real world leak: Apple's HFS+ filesystem stored filenames decomposed, so files created on Macs arrive via git and zip archives spelled NFD while everything else assumes NFC, the classic "ls shows the file, open says not found."

Self quiz:
Two strings both render as "noël" but compare unequal. What are the two likely code point sequences, and what single operation fixes the comparison?
Distinguish canonical from compatibility equivalence with one example pair each, and state which normal forms are lossy and why.
State the placement policy: which form for content, which for identifiers, applied where, and why is normalizing at every comparison site instead a losing strategy?

Part 7, Sorting & Case: Locale Opinions, Not String Operations.

The Handle: Sorting and casing are locale opinions, not string operations, never compare what you haven't folded, never sort what you haven't collated.

The naive belief: sorting text means comparing code points, and case insensitive matching means lowercasing both sides. Both are wrong in ways users notice immediately. Code point order puts all uppercase before all lowercase ("Zebra" before "apple"), exiles every accented letter past z ("étude" after "zulu", U+00E9 is bigger than U+007A), and scatters non Latin scripts by the historical accident of block assignment. Code point order isn't alphabetical order in any language; it's warehouse shelf order. Worse, there is no single correct alphabetical order to fall back on, because languages genuinely disagree about the same characters: Swedish alphabetizes ö as a distinct letter after z, German sorts ö as a variant of o, so the same customer list sorts differently, correctly differently, in Stockholm and Berlin.

The real machinery is collation, specified by the Unicode Collation Algorithm (UTS number 10). Instead of comparing code points, you convert each string to a multi level sort key and compare those. Level one compares base letters only, a vs b, ignoring accents and case, so "cafe" and "café" tie. Level two breaks level one ties by accents, café sorts after cafe. Level three breaks remaining ties by case. This multilevel design encodes the human intuition that accent differences only matter between words whose letters are otherwise identical, you never want the accent to outvote the base letter, which is exactly what code point comparison does. On top of the default ordering, the CLDR locale data supplies per language tailorings: the Swedish rule that ö follows z, traditional Spanish treating ch specially, and hundreds more. In practice you never hand roll any of this: JavaScript has Intl.Collator (and localeCompare), everything JVM/ICU adjacent has ICU collators, and databases expose collations per column, the engineering task is choosing the locale and, for databases, choosing an ICU collation deliberately rather than inheriting whatever bytewise default the instance shipped with. One legitimate exception: internal, never shown to users ordering (B tree keys, canonical serialization) may use plain code point order for speed and stability, a nicety of UTF 8 being that bytewise sort equals code point sort. The sin is showing that order to a human.

Case has the same shape: it looks like a table lookup and is actually a locale operation. Distinguish two different jobs. Case mapping is for display, producing the uppercase or lowercase text a user sees, and it's context and locale sensitive: German ß uppercases to SS (changing the string's length, breaking any "casing preserves length" assumption), Greek sigma lowercases to ς at word end but σ elsewhere. Case folding is for matching, a canonicalization that erases case distinctions so you can compare, and it's deliberately locale independent so that stored folded keys mean the same thing everywhere. Fold both sides (in real pipelines: normalize, then fold), compare the folds; never compare toLowerCase outputs and call it correctness.

Worked example: the Turkish dotless i. Turkish has four distinct i letters: dotless ı and its uppercase I, dotted i and its uppercase İ. So in a Turkish locale, the uppercase of i is İ (I with dot), and the lowercase of I is ı (no dot), the ASCII pairing of i and I simply doesn't hold. Now the classic bug: code does, or uppercases a protocol keyword like "MAIL" for comparison, running on a machine whose default locale is Turkish. "MAIL".toLowerCase yields "maıl", dotless, which doesn't equal "mail"; conversely checks can be bypassed when İ lowercases into a plain i that a blocklist missed. Real CVEs have this exact anatomy. The fix is choosing the right tool per job: locale sensitive mapping only for text displayed to that locale's users; for any protocol, identifier, or security comparison, use case folding or an explicit root/invariant locale (Java's.NET's invariant culture comparisons). The deeper habit: any code path where a machine compares strings must be scrubbed of implicit default locale casing.

Self quiz:
Give three concrete ways code point order sorting violates what users expect from an alphabetical list.
Describe the UCA's three comparison levels and explain why Swedish and German legitimately sort ö differently.
Explain the Turkish i bug: what code pattern triggers it, what goes wrong in each direction, and what are the two correct alternatives depending on whether you're displaying or matching?

Part 8, Emoji Machinery: Tiny Sentences That Render as One Glyph.

The Handle: An emoji is a tiny sentence: base + joiners + modifiers that render as one glyph, split it anywhere and the sentence collapses.

Emoji look like the frivolous corner of Unicode and are actually its most demanding stress test, because modern emoji are composed, not encoded, built at render time from sequences of code points glued by invisible operators. Learn five mechanisms and every emoji on your phone decomposes on sight.

First, ZWJ sequences. U+200D ZERO WIDTH JOINER is an invisible code point that requests fusion: emoji ZWJ emoji asks the font to render one combined glyph. The family emoji 👨‍👩‍👧 is literally man U+1F468, ZWJ, woman U+1F469, ZWJ, girl U+1F467, five code points, one picture. Professions are ZWJ arithmetic: woman + ZWJ + laptop computer renders as "woman technologist"; man + ZWJ + microphone is "man singer." If the font or platform doesn't support a given sequence, rendering falls back to showing the pieces side by side, that's why old devices show a family as four separate heads. Second, skin tone modifiers: five code points U+1F3FB through U+1F3FF, the Fitzpatrick scale, which immediately follow a human emoji and recolor it, 👍🏽 is thumbs up plus U+1F3FD, two code points, one glyph. Third, variation selectors: many characters predate emoji and have both a text presentation and a colorful emoji presentation; invisible U+FE0F (VS16) after a character requests emoji style, U+FE0E requests text style. That's why a heart ❤️ is usually two code points, U+2764 plus VS16, and why some emoji "work" in one app and render as monochrome dingbats in another. Fourth, flags: there are no flag code points per country. There are 26 regional indicator symbols, U+1F1E6 through U+1F1FF, mapping to A, Z; two of them spell an ISO country code and the font substitutes the flag. 🇺🇸 is regional indicator U plus regional indicator S. Nothing but convention pairs them, which is why segmentation rules pair regional indicators two by two, and why deleting "half a flag" leaves a lone letter symbol. Fifth, keycaps: 1️⃣ is digit one, VS16, U+20E3 COMBINING ENCLOSING KEYCAP, three code points.

Why this matters beyond trivia: emoji route maximal stress onto every layer from Parts 4, 6. They're astral, so each component costs a surrogate pair in UTF 16. They chain, so grapheme clusters get long. Any code that slices, truncates, reverses, or counts by code unit or code point will eventually eat a ZWJ sequence and corrupt it, truncating after the third code point of a family emoji doesn't shorten the family, it changes the picture into different, complete looking emoji (a couple, then a stray child), which is silent data corruption of user meaning. Length limits count one emoji as anywhere from 2 to 20 plus "characters" depending on the ruler. Databases and old MySQL deployments add a classic wrinkle: MySQL's misnamed "utf8" charset (utf8mb3) capped sequences at three bytes, so every four byte astral character, every emoji, failed to store; the fix was the honestly named utf8mb4. The universal remedy is Part 5's: segment by extended grapheme cluster (whose rules explicitly forbid breaking within ZWJ sequences, before modifiers and variation selectors, and between paired regional indicators) and operate on whole clusters.

Worked example: decompose 👩‍👩‍👧 completely. The two mothers one daughter family is woman U+1F469, ZWJ U+200D, woman U+1F469, ZWJ, girl U+1F467, five code points. Code units: each woman/girl is astral (surrogate pair, 2 units) and each ZWJ is a BMP character (1 unit), so 2+1+2+1+2 = 8 UTF 16 code units, that's JavaScript's for one visible glyph. Bytes: each astral component is four UTF 8 bytes, each ZWJ three (E2 80 8D), so 4+3+4+3+4 = 18 UTF 8 bytes. Graphemes: 1. One glyph measuring 1, 5, 8, or 18 depending on the ruler, the four rulers lesson in a single character. Add a skin tone to each person and the totals climb again without the glyph count moving.

Self quiz:
Spell out the exact code point sequence for a family emoji and for the 🇺🇸 flag, and explain what the ZWJ and regional indicators each do.
Why does truncating a ZWJ sequence mid way produce valid looking but different emoji, and why is that worse than visible corruption?
A user's emoji post fails to save on a legacy MySQL "utf8" column. Explain the mechanism and the fix.

Part 9, Bug Forensics: Reading Mojibake Like a Receipt.

The Handle: Mojibake is a receipt, the exact garbage tells you exactly which decoder lied, so read the bytes and replay the crime.

Mojibake, Japanese for "character transformation", is what renders when bytes written under one encoding are decoded under another. The forensic insight is that the garbage isn't noise: each mismatch of writer encoding and reader encoding produces a distinctive fingerprint, and you can invert it. Method, always the same three steps: get the raw bytes (never trust the rendering); hypothesize the write encoding and the wrong read encoding; replay the transformation and confirm it reproduces the exact garbage.

Learn the classic fingerprints. UTF 8 read as Latin 1/Windows 1252: every non ASCII character explodes into two or more junk characters, typically starting with Ã or Â, é (C3 A9) renders as Ã©, since C3 is Ã and A9 is © in Latin 1. The right single quote U+2019 (E2 80 99) becomes the infamous â€™ in Windows 1252, memorize that triple; it's the most common mojibake string on the internet. The € (E2 82 AC) becomes â‚¬. Signature: garbage is longer than the original, ASCII survives untouched. Latin 1 read as UTF 8: the reverse crime, lone high bytes like E9 aren't valid UTF 8 sequences, so you get decode errors or U+FFFD � replacement characters: r�sum�. Signature: replacement characters mean the reader knew the bytes were invalid; unlike mojibake proper, once a byte has been squashed to U+FFFD the original is unrecoverable, corruption by replacement is lossy, while misdecoded but preserved mojibake usually reverses cleanly (encode the garbage back to Latin 1 bytes, decode as UTF 8, original restored). Double encoding: UTF 8 bytes get misread as Latin 1 and then re encoded as UTF 8, so Ã© itself becomes UTF 8 bytes C3 83 C2 A9; render that through Latin 1 and you see the four character Ã© with Â shrapnel monsters like Ã©. Signature: each round of double encoding roughly doubles the junk per character. It reverses by unwinding the layers in order, decode encode decode.

Then there's the BOM. U+FEFF at the start of a stream is the byte order mark: in UTF 16 it's load bearing, distinguishing little endian (FF FE) from big endian (FE FF). In UTF 8 there is no byte order, so a BOM serves no structural purpose, but Windows tooling historically prepends the three bytes EF BB BF as an encoding signature anyway, and that habit ships bugs: an invisible first "character" that breaks Unix shebang lines (the kernel demands as the literal first two bytes), poisons JSON parsers and strict comparators, corrupts the first cell of CSV imports, and sneaks into concatenated files as a mid stream U+FEFF (whose legacy meaning, zero width no break space, renders as nothing while still breaking string equality). Diagnostic: any "the file looks identical but the parser rejects it / the first key doesn't match" bug gets an looking for EF BB BF. Policy: emit UTF 8 without BOM; tolerate and strip a leading BOM on input.

Last layer of the forensics kit: charset declarations disagree with each other. A web response's encoding can be claimed in the HTTP Content Type header, again in a meta tag inside the HTML, while the database column that produced the text has its own charset, the connection between app and database another, and the terminal you're debugging in yet another. Any layer can lie, and the rendered result reflects whichever claim won. This is why byte level ground truth beats every declaration: the declarations are testimony, the bytes are the crime scene. When you fix a mojibake bug, fix the layer that lied, don't add a compensating second lie (the "decode then re encode on the way out" patch), which turns the next engineer's incident into an archaeology dig.

Worked example: replay the Ã© crime end to end. A user types é into a form. The app, correctly, stores UTF 8: C3 A9. A reporting service reads the column over a connection configured as Latin 1, so it decodes C3 A9 as two characters: Ã and ©. It then helpfully stores its output as UTF 8, encoding Ã (U+00C3) as C3 83 and © (U+00A9) as C2 A9, four bytes now, C3 83 C2 A9: the double encode. The dashboard renders Ã©. Recovery: encode "Ã©" back through Latin 1 to bytes C3 A9, decode those bytes as UTF 8, and é returns intact. Every hop was mechanical, every hop is invertible because nothing got replaced by U+FFFD, and the fix belongs at the misconfigured connection, not in the dashboard.

Self quiz:
You see â€™ in a webpage. Name the original character, the write encoding, the wrong read encoding, and the exact three bytes involved.
Which corruption is reversible, mojibake by misdecoding, or U+FFFD replacement, and why? What does the presence of � tell you about the reader?
A Python script with a correct shebang fails with "no such file or directory" on Linux after being edited on Windows. What's the likely first three bytes diagnosis and the general BOM policy?

Part 10, Text Security Architect: Closing the Human/Machine Gap.

The Handle: To a computer "paypal" and "pаypal" differ by one code point; to a human they don't, security lives in that gap, and policy is how you close it.

Every previous part built machinery for machines to agree with each other about text. The final rung is about the places where machines agree and humans are the ones deceived. A homoglyph is a character that renders indistinguishably from another: Cyrillic а (U+0430) vs Latin a (U+0061), Greek ο vs Latin o, the digit vs letter classics. These are distinct code points in distinct scripts, no normalization form merges them, because they aren't equivalent; they're merely confusable. Unicode ships the data to fight this: UTS number 39, the security mechanisms annex, publishes the confusables table, and the operational tool is the skeleton algorithm, map every character in a string to its canonical confusable representative and compare skeletons: if skeleton(x) equals skeleton(y) but x doesn't equal y, you've found a spoof pair. That's how a registration system detects that a new username "pаypal" (Cyrillic а) collides visually with an existing "paypal." Alongside it, restriction levels: most legitimate identifiers are single script, so rejecting or flagging mixed script strings (Latin plus Cyrillic in one label) removes most of the attack surface at a stroke, with carve outs for legitimately mixed writing like Japanese.

The famous battlefield is the DNS. Internationalized domain names encode Unicode labels as ASCII via punycode, the wire form xn pypal 4ve style, and an IDN homograph attack registers a domain whose Unicode rendering mimics a brand. Browsers responded with display policy: show the pretty Unicode form only when the label passes safety checks (single script, or matches the user's configured languages); otherwise display raw punycode, making the spoof visible. The lesson generalizes beyond browsers: display policy is a security control. Wherever your product renders identifiers other users chose, usernames, package names, repo names, you own the same decision. The 2021 Trojan Source disclosure extended the battlefield to source code itself: Unicode's bidirectional override control characters (RLO, LRI and friends), embedded in comments or string literals, can make source code render in an order different from the order compilers parse, reviewed and approved code that does something other than what the reviewer read. Same family: invisible characters (zero width spaces, ZWJ from Part 8) hiding in identifiers so two "identical" names differ. Defenses are mechanical: compilers and code review tools now warn on bidi controls; CI can grep for the short list of dangerous invisibles in source.

For identifiers, the parts assemble into one pipeline, standardized so you don't invent it: per UAX number 31 and IETF PRECIS (RFC 8264), an incoming username is validated against an allowed character profile, NFKC normalized (folding the fullwidth ａｄｍｉｎ and mathematical alphabet 𝖺𝖽𝗆𝗂𝗇 lookalikes that are formally equivalent, Part 6's lossy hammer earning its keep), case folded (Part 7), then screened with skeleton comparison and script mixing rules for the confusables that survive, and the result is stored as the canonical key (keep the original for display if you like). Each stage catches what the previous can't: normalization catches declared equivalents, folding catches case, skeletons catch mere lookalikes.

The capstone is writing all of this down as a system wide text policy, one page that ends the per incident improvisation. Its sections: Encoding at rest and in transit, UTF 8 everywhere, no BOM, reject ill formed sequences at ingress (Part 3's overlong lesson: validate after decoding, never before). Normalization boundaries, content to NFC at ingress; identifiers through the NFKC plus fold plus confusables pipeline at validation; the form pinned in every spec that hashes or signs text (Part 6). Comparison rules, machine comparisons use folded, normalized keys, never default locale casing (Part 7's Turkish i); human facing ordering uses locale collation. Counting rules, which ruler for which limit (Part 5). And, easy to miss, where NOT to normalize: passwords (normalize or not is a deliberate, documented choice, silently normalizing changes what secret is stored; many standards say normalize precisely so the same passphrase typed on different keyboards matches, but it must be chosen, versioned, and never "improved" later), cryptographic payloads and anything signed (you verify the bytes you received, not a prettied up copy), and raw forensic data (Part 9: normalizing evidence destroys the receipt).

Worked example. A registration request arrives for "pаypal", six characters, but position two is Cyrillic а, U+0430. NFC: unchanged, it's already composed. NFKC: unchanged, Cyrillic а has no compatibility mapping to Latin a; they are different letters, and this is the proof that normalization is not a spoofing defense by itself. Case fold: unchanged. Script analysis: the string mixes Cyrillic and Latin in one identifier, flag. Skeleton: skeleton("pаypal") is "paypal", which collides with an existing account's skeleton, reject or escalate. Every earlier rung fired in sequence, and only the UTS number 39 layer caught the attack. That layering, and knowing which layer catches which trick, is the whole difference between having read about Unicode and being the person who sets text policy.

Self quiz:
Why does no normalization form merge Cyrillic а with Latin a, and what two UTS number 39 mechanisms catch the spoof instead?
Describe the Trojan Source attack: what characters does it abuse, what property of rendering vs parsing does it exploit, and what are two defenses?
Name three places in a system where you should not normalize text, and give the reason for each.

Closing: The Layered Answer to Every Text Question.

Compress the ladder into the reflexes it should leave behind. What is this file? Bytes plus a claimed encoding, verify the claim at the byte level (Part 1, Part 9). What is this character? A code point, an abstract number with properties, living in one of 17 planes; its bytes depend on the encoding (Part 2). How is it stored? In UTF 8, one to four self labeling bytes, shortest form only, a design that won the world by being backward compatible with it (Part 3). In UTF 16, one code unit or a surrogate pair, and your language's counts those units (Part 4). How long is the string? Wrong question until you name the ruler: bytes for storage, code units for indexing, code points for the spec, graphemes for humans (Parts 5, 8). Are these equal? Not until you've normalized to the pinned form, and for identifiers, folded and skeleton checked too (Parts 6, 7, 10). What order do they go in? Whatever the user's locale says, via a real collator (Part 7). Why is it garbage? Read the bytes; the garbage is a receipt naming the lying decoder (Part 9). Is it safe? Only after you've closed the gap between what machines compare and what humans see (Part 10).

If you retain only three sentences: a file never contains text, only bytes plus a rumor. Every length, equality, sort, and security question must name its layer before it can have a correct answer. And when text goes wrong, the bytes are the crime scene, go read them.

Glossary (rapid fire).
Encoding, the rule mapping bytes to characters and back; the decoder ring.
Code page, a pre Unicode 8 bit or multibyte mapping (Latin 1, Windows 1252, Shift JIS); same byte, different character per page.
Code point, a Unicode number, U+0000 to U+10FFFF, naming one abstract character.
Scalar value, any code point except the surrogate range; the only things encodings encode.
Plane, a 65,536 code point block; Plane 0 is the BMP, Planes 1, 16 are supplementary ("astral").
Code unit, an encoding's fixed chunk: 8 bits in UTF 8, 16 in UTF 16; what JS/Java counts.
Lead / continuation byte, UTF 8 roles: leading ones count the length; bytes follow and never start a character.
Self synchronization, any UTF 8 byte reveals its role in isolation; decoders resync from any offset.
Overlong encoding, a code point written with more bytes than minimal; ill formed, rejected for security.
Surrogate pair, high (D800, DBFF) plus low (DC00, DFFF) UTF 16 units encoding one astral code point.
Lone surrogate, half a pair, produced by bad slicing; makes a string ill formed.
Grapheme cluster, the user perceived character, per UAX number 29; the unit for cursors, backspace, visible length.
Combining mark, a code point (like U+0301) that stacks onto the preceding base character.
NFC / NFD, canonical composition / decomposition; lossless normal forms.
NFKC / NFKD, compatibility forms; lossy (ﬁ becomes fi, ² becomes 2); for identifier matching, never prose.
Canonical Combining Class, the number that orders stacked marks deterministically.
Collation, locale aware multi level ordering (UCA/UTS number 10, tailored by CLDR); how humans expect lists sorted.
Case folding, locale independent canonicalization for case insensitive matching; distinct from display case mapping.
ZWJ, U+200D zero width joiner; fuses emoji into composed glyphs.
Variation selector (VS16), U+FE0F; requests emoji presentation for a dual nature character.
Regional indicators, 26 symbols spelling country codes; pairs render as flags.
Mojibake, garbage from decoding bytes with the wrong encoding; distinctive per encoding pair, usually reversible.
BOM, U+FEFF; byte order signal for UTF 16, unnecessary signature (EF BB BF) in UTF 8, frequent invisible first character bug.
U+FFFD, the replacement character �; marks bytes the decoder rejected; irreversibly lossy.
Homoglyph / confusable, visually indistinguishable but distinct characters (Cyrillic а vs Latin a); handled by UTS number 39 skeletons, not normalization.
Punycode, ASCII wire form of internationalized domain labels (xn.); browsers display it when a label looks spoofy.
Trojan Source, bidi override controls making code render differently than it parses.
UAX number 31 / PRECIS, the standards for identifier profiles: allowed characters, NFKC, case folding.


Part 5. Bytes Are Not Text.

Bytes Are Not Text.
There is no such thing as plain text: every string on disk or on the wire is just bytes, and those bytes only become text when someone applies an encoding, and everything breaks when sender and receiver disagree about which one.

Tier: 1/10 Bytes vs Text Lesson handle:

Intuition.

Imagine you receive a locker number scrawled on a napkin: 233.

Which locker? That depends entirely on which building you're standing in. In the gym, locker 233 holds your friend's bag. In the airport, locker 233 holds a stranger's suitcase. In the library, there is no locker 233 at all, and the attendant just shrugs at you.

The number is real, unambiguous, and perfectly preserved. The meaning is not in the number. The meaning lives in the agreement about which building's numbering scheme you're using.

A file is a sequence of numbers, bytes, each one a value from 0 to 255. When you open a "text file," your software looks at byte value 233 and has to decide what character that is. In one scheme (Latin 1), 233 is. In another (KOI8 R, used for Russian), 233 is. In another (the old IBM PC's code page 437), 233 is. In UTF 8, a lone byte 233 isn't even a complete character, it's a fragment, an error.

Same byte. Four different answers. The byte never changed; only the building did.

That's the entire lesson, and arguably the entire foundation of this guide: bytes are not text. Bytes plus an agreed upon encoding are text. "Plain text" is a myth people believe right up until the day their app prints in production.

What's actually happening.

A file is numbers, full stop.

Storage and networks deal in bytes: 8 bit values, 0, 255 (0x00, 0xFF in hex). That's the whole physical reality. When you cat a file, when a browser downloads an HTML page, when a database returns a VARCHAR, at the bottom of every one of those, a stream of byte values arrives, and something must translate byte values into characters before a human can read them.

That translation table, the mapping between characters and byte values, is a character encoding. The critical fact is that the encoding is not stored in the bytes themselves. A file does not carry a little flag saying "I am Latin 1." Bytes are just bytes. The encoding is metadata, and metadata has to travel out of band: in an HTTP header, in an HTML meta tag, in a database column definition, in a convention ("everything in this system is UTF 8"), or, worst of all, in someone's head.

When the decoder's assumption doesn't match the encoder's intent, you don't get an error, usually. You get wrong characters, silently. That silence is why encoding bugs are so nasty: the data is fine, the code is "working," and the output is garbage.

ASCII: the 128 character treaty.

The story starts with ASCII (American Standard Code for Information Interchange), standardized in 1963. ASCII assigns numbers 0 through 127 to characters:
0, 31 and 127: control characters (newline is 10 / 0x0A, carriage return 13 / 0x0D, tab 9 / 0x09, the bell character 7, etc.)
32: space
48, 57: digits, 65, 90: uppercase A, Z
97, 122: lowercase a, z
plus punctuation scattered around

So the text is, in ASCII:

Notice the design elegance baked in: A is 65 (0x41) and a is 97 (0x61), they differ by exactly one bit (0x20), which made case conversion a single bit flip on 1960s hardware. Digit characters, are 0x30, 0x39, so converting a digit character to its numeric value is just subtracting 0x30.

ASCII is a 7 bit code: 128 values. But bytes are 8 bits, giving 256 possible values. ASCII only defines the bottom half. The top half, values 128 to 255, was left undefined.

That undefined top half is where thirty years of chaos lived.

The code page era: 128 free slots, a thousand claimants.

Every vendor, country, and platform looked at bytes 128, 255 and said: free real estate. Each defined their own mapping for the top half (while nearly everyone kept ASCII in the bottom half, which is important, more on that later). These competing mappings were called code pages or extended ASCII variants:
IBM PC code page 437: the original American IBM PC character set, box drawing characters for text mode UIs, some accented letters, Greek letters for math. Byte 0xE9 (233) here is.
ISO 8859 1 (Latin 1): a Western European standard, and friends. Byte 0xE9 is.
Windows 1252: Microsoft's near superset of Latin 1. It hijacks the 0x80, 0x9F range (which ISO 8859 1 reserves for control codes) for typographic goodies: curly quotes, the em dash, the euro sign at 0x80, the trademark sign. This is why "smart quotes" from Word documents famously turned into junk on other systems.
ISO 8859 5 / KOI8 R / Windows 1251: three mutually incompatible ways of putting Cyrillic in the top half. Russian text in the 1990s was a roulette wheel.
ISO 8859 7: Greek. ISO 8859 8: Hebrew. ISO 8859 9: Turkish. And so on through more than a dozen ISO 8859 parts.

Meanwhile, mainframes ran EBCDIC, an IBM encoding that doesn't even agree with ASCII about the bottom half, the letters aren't even contiguous. And East Asia had a harder problem: Japanese, Chinese, and Korean need thousands of characters, which cannot fit in one byte at all. So they invented multi byte encodings like Shift JIS (Japan), Big5 (Taiwan), and GB2312/EUC CN (mainland China), where some characters take one byte and others take two, with intricate rules about which byte values start a two byte sequence.

Here's the concrete disaster this created. Take the byte sequence:
Decoded as Latin 1: (French for "summer"). Three bytes, three characters.
Decoded as KOI8 R. Nonsense.
Decoded as code page 437. Different nonsense.
Decoded as UTF 8: invalid, 0xE9 promises a multi byte sequence that 0x74 fails to continue, so a strict decoder errors out, and a lenient one substitutes replacement characters.

Every one of those decoders is functioning perfectly. The bytes are intact. There is simply no fact of the matter about what characters these bytes represent until you know the encoding, exactly like locker 233 and the building.

One byte sequence, five outcomes, the meaning of bytes lives entirely in the decoder's assumption, not in the bytes.
Common misconception: "ASCII files are plain text, so those at least are safe and universal." Almost, and the almost is the interesting part. Bytes 0, 127 mean the same thing in ASCII, Latin 1, all the ISO 8859 family, Windows 1252, and UTF 8, so pure ASCII content really does survive being passed between those systems. This backward compatibility is deliberate (and it's the single biggest reason UTF 8 won, as Lesson 3 covers). But the safety evaporates the instant a single non ASCII character appears, one in a name, one curly quote pasted from Word, one em dash, and it never applied to EBCDIC or UTF 16 systems at all. "It works because our test data is English" is the classic setup for a production incident the day a customer named José signs up.

Why "what encoding is this file?" is unanswerable in general.

Since bytes carry no label, software that receives bytes has exactly three options:
Be told the encoding out of band: HTTP's header, HTML's, XML's declaration, a database column's collation/charset setting, a protocol spec that mandates one encoding.
Assume an encoding: "this platform's default." This is where bugs breed, because defaults differ, classic Windows tools historically defaulted to the system's legacy code page (like Windows 1252 on US systems), while Linux and macOS settled on UTF 8. The same file, moved between machines, decodes differently.
Guess by statistical analysis of the bytes (what browsers historically did for unlabeled pages, and what tools like chardet do). Guessing works surprisingly often and fails hilariously sometimes, the most famous failure being an old Windows Notepad bug ("Bush hid the facts") where a short ASCII file was mis sniffed as UTF 16 and displayed as Chinese characters.

There is no fourth option where the bytes just tell you. (The BOM, a byte order mark some tools prepend, is a partial, problem laden attempt at one; Lesson 9 dissects it.)

What actually breaks, mechanically.

Let's trace the canonical failure end to end, byte by byte, because this exact pattern, this one, specifically, is behind an enormous fraction of real world text bugs.

A French user types into a web form. Their browser encodes the form submission as UTF 8 (the modern default). In UTF 8, ASCII characters are one byte each and (which Unicode numbers as U+00E9, take that notation on faith until Lesson 2) is two bytes:

Those five bytes travel to a server, land in a database, and later some component, a legacy report generator, a misconfigured connection, an old library, reads them back and decodes them as Windows 1252 instead of UTF 8. It looks up each byte independently in the Windows 1252 table:

Output. The two bytes that jointly meant one character in UTF 8 got read as two separate one byte characters. This is mojibake, garbage characters from an encoding mismatch, and the + something pattern is its most recognizable fingerprint, because most UTF 8 sequences for Western European letters start with 0xC3, and 0xC3 in Windows 1252/Latin 1 is.

Note the direction matters. Run the mismatch the other way, bytes written as Windows 1252 ( = single byte 0xE9), read as UTF 8, and instead of quiet garbage you often get a hard decode error or, because 0xE9 followed by end of string is structurally invalid UTF 8. So:
UTF 8 bytes misread as a legacy single byte encoding becomes silent mojibake (every byte value is "valid," just wrong).
Legacy single byte bytes misread as UTF 8 becomes loud errors or replacement characters (UTF 8 has structure that random top half bytes violate).

And it compounds. If some helpful middle layer sees, believes it's genuine text, and re encodes it as UTF 8, you get, double encoded mojibake, each corruption layering on the last. Lesson 9 teaches you to unwind these onion layers forensically; for now you just need to understand the mechanism that creates them.

The bytes were never corrupted, the bug is a disagreement between the encoder at one edge and the decoder at another.

This diagram is worth internalizing because it dictates how you debug: when text looks wrong, the question is never "where did the data get corrupted?" but "which component decoded with a different assumption than the encoder used?" The data is usually pristine. Fixing the display while leaving the byte level disagreement in place just relocates the bug.

Encode and decode are the only two verbs.

Get this vocabulary exact now and the rest of the guide gets easier:
Encoding (verb): text becomes bytes. You encode when writing out: to a file, a socket, a database.
Decoding (verb): bytes becomes text. You decode when reading in.
An encoding (noun): the named scheme both operations use (UTF 8, Windows 1252, Shift JIS.).

Inside a modern program, strings are an abstract sequence of characters (implementation details vary and will occupy Lessons 4 and 5, don't worry about them yet). Bytes appear only at the borders: I/O. So the professional discipline has a name, the Unicode sandwich, popularized in the Python community: decode at the input boundary, work with text in the middle, encode at the output boundary. Bytes on the outside, text on the inside, and never let the two mix in the same variable, function signature, or database column without knowing which one you're holding.

Languages differ in how much they help you keep the layers straight. Python 3 makes bytes and str different types and throws a TypeError if you mix them, annoying and correct. Python 2 auto converted between them using ASCII as the default, which worked in every demo and exploded on the first real user; that design mistake is a significant part of why the Python 2 becomes 3 migration was so painful. C hands you and wishes you luck. Whatever your language, the mental model must be: every time bytes become text or text becomes bytes, an encoding is being applied, by you explicitly, or by a default implicitly. The bugs live in the implicit ones.

Where the implicit conversions hide.

An incomplete tour of places an encoding assumption is being made on your behalf, today, in systems you run:
HTTP: the charset in. If absent, the receiver guesses or applies a spec default.
HTML; modern spec strongly pushes UTF 8.
Databases: per server, per database, per table, and per column character set settings, plus a separate encoding on the client connection. MySQL's legacy latin1 default and its infamous utf8 alias (a crippled 3 byte max variant; the real thing is utf8mb4) have produced decades of mojibake. The connection setting mismatching the column setting is the classic silent corruptor.
Source code files: your compiler/interpreter decodes them with some assumed encoding before it even parses.
Terminals: the terminal emulator decodes the byte stream your program writes; locale environment variables (LANG, LC ALL on Unix) tell programs what to emit.
File systems: filenames are byte strings on Linux (encoding by convention only) but are Unicode ish on Windows and macOS, a genuinely different model per OS.
CSV files: no encoding declaration in the format at all. Excel's historical habit of writing/reading CSVs in the local legacy code page instead of UTF 8 is legendary among data engineers.
Email: MIME headers declare charsets per part; ancient infrastructure assumed 7 bit ASCII, which is why encodings like quoted printable and base64 exist.

You don't need to memorize this list. You need the reflex it trains: whenever text crosses a boundary, ask who is encoding, who is decoding, and where is the agreement recorded? If you can't point at the agreement, you've found either a latent bug or an undocumented assumption.

Why this rung comes first.

Everything in the rest of the ladder stands on this: Unicode (Lesson 2) is a scheme for numbering characters that is deliberately separate from any byte representation; UTF 8 (Lesson 3) and UTF 16 (Lesson 4) are competing answers to "how do we serialize those numbers to bytes"; mojibake forensics (Lesson 9) is applied archaeology on exactly the mismatches you just watched happen. If "bytes and text are different things connected only by an encoding" is fully load bearing in your head, the rest of the guide is details. If it isn't, the rest of the guide is memorization.

The workflow (copy this).

The rung 1 skill is: given any text artifact, drop from characters to bytes and identify the encoding assumption in play. Here's the procedure.

Step 1, Get the raw bytes, bypassing all text rendering. Use a hex dump tool so nothing decodes for you:

The / (binary) discipline matters: you want bytes, not someone's decoded opinion of them.

Step 2, Classify each byte: ASCII range or top half?
All bytes ≤ 0x7F becomes pure ASCII; nearly every encoding agrees on this content; boring and safe.
Any byte ≥ 0x80 becomes an encoding assumption is now load bearing. Note where those bytes are.

Step 3, Decode the same bytes under the candidate encodings and compare. Python is the ideal bench for this:

Step 4, Identify who wrote the bytes and what they intended. Check the out of band channels in order: explicit declaration (header, meta tag, column charset) becomes producing tool's documented default becomes platform default at time of writing. Write down the verdict.

Step 5, Round trip to confirm. If you believe the file is encoding X, then must reproduce the identical bytes, and the decoded text must be plausible in the document's language. Latin 1 will happily "successfully" decode literally any byte sequence (all 256 values are defined), so success alone proves nothing, plausibility is part of the test.

Step 6, When writing text anywhere, state the encoding explicitly. Never rely on the platform default: pass to file opens, set charset on HTTP responses, set utf8mb4 on database columns and connections. Every explicit declaration is one fewer place for a future mismatch.

This six step loop, hex dump, classify, candidate decode, attribute, round trip, declare, is the same loop you'll run at Lesson 9 speed against gnarly double encoded production data. Learn it slow now.

Produce the artifact.

Build a one page "byte autopsy" of a single word, proving you can move between characters and bytes in multiple encodings by hand and predict mojibake before running anything.
Pick a short word containing exactly one non ASCII character from a Western European language, your choice.
In a scratch file or REPL, produce and record:
the hex bytes of the word encoded as UTF 8
the hex bytes encoded as Latin 1 (or cp1252)
byte counts for both (they will differ, say exactly which bytes account for the difference)
Predict on paper, before executing: what string appears if the UTF 8 bytes are decoded as cp1252? What happens if the Latin 1 bytes are decoded as UTF 8 (error, or output, and why)? Write both predictions down.
Execute both cross decodings. Score your predictions.
Take the mojibake output from step 4, encode it as UTF 8, and decode as cp1252 again, one round of double encoding. Record the progressively mangled result.
Write a five line summary at the top: word, correct bytes in each encoding, the mojibake fingerprint you produced, and one sentence stating why the corruption is deterministic and reversible.

Keep this page. It's your rung 1 credential: you have personally manufactured, predicted, and explained the exact bug class this whole guide exists to make you immune to. (When you reach Lesson 9 you'll run this process backwards on data you didn't corrupt yourself.)

Pitfalls.
Believing in "plain text." Every time you open, save, send, or store text, an encoding is chosen, by you or for you. "Plain text" always means "text in some encoding somebody didn't write down."
Testing only with ASCII data. English only test fixtures make encoding bugs invisible by construction. Put, and (looking ahead) an emoji in your standard test strings from day one.
Fixing mojibake at the display layer. Search and replacing becomes in output treats the symptom while the encoder/decoder disagreement keeps corrupting new data. Find the mismatched boundary.
Trusting a successful decode as proof of correct decode. Single byte encodings like Latin 1 decode anything without error. No exception ≠ right answer; check plausibility.
Trusting platform defaults. The same code that works on your UTF 8 default Linux box can misread files on a legacy code page Windows machine. Always pass the encoding explicitly at I/O boundaries.
Assuming the bytes got corrupted. In encoding bugs the stored bytes are almost always intact; the disagreement is between components. Diff the bytes, not the rendered strings, before blaming storage or transport.
Conflating the two failure smells. Silent lookalike garbage  means UTF 8 read as a legacy encoding; errors/ mean legacy (or damaged) bytes read as UTF 8. The smell tells you the direction of the mismatch, that's diagnostic signal, not noise.

Terms used.
Byte, an 8 bit value, 0, 255; the unit of storage and transmission. Files and network streams are sequences of bytes, nothing more.
Character encoding, a named scheme mapping characters to byte sequences and back (ASCII, Latin 1, UTF 8.).
Encode / decode, text becomes bytes (writing out) / bytes becomes text (reading in).
ASCII, the 1963 7 bit standard defining 128 characters at byte values 0, 127; the common bottom half shared by most later encodings.
Code page / extended ASCII, a legacy 8 bit encoding that keeps ASCII in 0, 127 and defines its own characters in 128, 255 (cp437, ISO 8859 1, Windows 1252.).
ISO 8859 1 (Latin 1), the standard Western European single byte encoding; defines all 256 byte values, hence decodes anything "successfully."
Windows 1252, Microsoft's Latin 1 variant that puts printable characters (curly quotes, em dash) in 0x80, 0x9F.
Multi byte encoding, an encoding where characters may span more than one byte (Shift JIS, Big5, UTF 8).
Mojibake, garbage text produced by decoding bytes with the wrong encoding (from Japanese, "character transformation"); fingerprint pattern for UTF 8 read as Latin 1.
Replacement character (�), U+FFFD, substituted by lenient decoders for byte sequences that are invalid in the assumed encoding; a sign of destroyed (not just misread) data.
Unicode sandwich, the discipline of decoding at input boundaries, handling only text internally, and encoding at output boundaries.
Out of band metadata, encoding information carried outside the byte stream itself (HTTP headers, meta tags, column charsets, conventions).

Going deeper.
Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets (No Excuses!)" (2003, joelonsoftware.com), the canonical short essay on exactly this rung; its refrain "there ain't no such thing as plain text" is this lesson's thesis.
The Unicode Standard, Core Specification, Chapter 1, 2 (unicode.org), the formal framing of characters as abstract entities separate from their encoded representation; you'll read into it properly from Lesson 2 onward.
David C. Zentgraf, "What Every Programmer Absolutely, Positively Needs to Know About Encodings and Character Sets to Work With Text" (kunststube.net), a longer, byte example heavy companion to Spolsky, closer to this guide's style.
Ned Batchelder, "Pragmatic Unicode, or, How Do I Stop the Pain?" (PyCon 2012 talk + transcript, nedbatchelder.com), origin of the "Unicode sandwich" framing and a superb tour of the practical discipline.
Rob Pike & Ken Thompson, "Hello World or Καλημέρα κόσμε or こんにちは 世界" (USENIX 1993), the Plan 9 UTF 8 paper; teed up here, star of Lesson 3.

Check yourself.
A file contains the single byte 0xE9. What character is it? Explain why the question is unanswerable as stated, and what additional fact resolves it.
Walk through mechanically why sent as UTF 8 renders as when decoded as Windows 1252, which bytes map to which characters?
Why does mismatching in one direction (UTF 8 bytes read as Latin 1) produce silent garbage, while the other direction (Latin 1 bytes read as UTF 8) tends to produce errors or?
Where can a program legitimately learn the encoding of incoming bytes? Name the three options and which one breeds the most bugs.
Pure ASCII data usually survives encoding mismatches unscathed. Why exactly, and why is that a trap for test suites?

Answers
Unanswerable because bytes carry no encoding label; 0xE9 is in Latin 1/cp1252, in KOI8 R, in cp437, and an invalid truncated sequence in UTF 8. The resolving fact is the encoding the writer used, which must come from out of band metadata or context.
UTF 8 for is, (U+00E9) takes the two bytes C3 A9. A cp1252 decoder reads each byte as one character: 63 becomes c, 61 becomes a, 66 becomes f, C3 becomes Ã, A9 becomes ©, yielding. The two byte UTF 8 unit was split into two one byte characters.
Latin 1/cp1252 assign a character to (essentially) every byte value, so any byte stream decodes "successfully", just wrongly. UTF 8 has structural rules (specific lead byte and continuation byte patterns), so legacy top half bytes like a lone 0xE9 usually violate them, causing a strict decoder to raise an error or a lenient one to emit U+FFFD.
(a) Be told out of band, HTTP charset, HTML, DB column settings, protocol mandates; (b) assume a platform/library default; (c) statistically guess from byte patterns. Defaults breed the most bugs because they differ across OSes, tools, and eras while looking like "no assumption at all."
Because virtually all major encodings (Latin 1, all ISO 8859 parts, Windows 1252, UTF 8) deliberately keep bytes 0x00, 0x7F identical to ASCII, ASCII only content is invariant across the mismatches that matter. It's a trap because English only test data therefore cannot detect encoding bugs, everything passes until the first real world non ASCII character arrives.

TL;DR.
Files, sockets, and databases hold bytes (0, 255). Bytes become text only when a decoder applies a character encoding, and the bytes themselves never say which one.
ASCII (1963) defines 0, 127; everyone kept it as the shared bottom half. The top half (128, 255) spawned dozens of incompatible code pages (Latin 1, Windows 1252, KOI8 R, cp437.) plus multi byte schemes for East Asia.
Same bytes, different decoder assumption becomes different text, usually silently: is, or depending on nothing but the assumed table.
The canonical modern bug: UTF 8 bytes ( = C3 A9) decoded as cp1252 becomes, mojibake. The reverse mismatch produces decode errors or instead.
In encoding bugs the stored bytes are almost always intact; the defect is a disagreement between encoder and decoder at different boundaries. Debug with a hex dump, not with rendered strings.
Encodings are learned only three ways: told out of band, assumed by default, or guessed. Implicit defaults are where the bugs live, declare encodings explicitly at every I/O boundary.
Discipline: the Unicode sandwich, decode at input, pure text inside, encode at output.
Put non ASCII characters in your test data; ASCII only tests are structurally incapable of catching this bug class.
Next rung: Unicode separates "which character" (a number) from "which bytes" (an encoding), the design that ends the code page wars.


Part 6. Code Points And Planes.

Code Points and Planes.
Unicode is a giant numbering scheme for characters, a phone book, not a file format, and everything else in this guide hangs off that separation.

Tier: 2/10 The Codespace Lesson handle:

Intuition.

Think of Unicode as a library catalog for every character humanity writes.

A library catalog assigns each book a catalog number. The number is not the book, it is not the shelf, and it is not the shape of the book's cover. It is an abstract identity: "catalog number 88,231 = Moby Dick, 1851 edition." How the library physically stores the book, hardcover, microfilm, PDF, is a completely separate decision from what number it has.

Unicode does exactly this for characters. It says: "the Latin small letter a is number 97," "the Greek small letter pi is number 960," "the grinning face emoji is number 128,512." That's it. That's the whole core idea. Unicode at its heart is an agreement about which character gets which number, nothing more.

The previous lesson showed the chaos of code pages: byte meant é in Latin 1, щ in some Cyrillic pages, and something else again in Greek pages. The fix Unicode made was not "a better byte layout." The fix was to split the problem in two:
Numbering: assign every character in every script one universal number (this lesson).
Serialization: define separate, swappable schemes for turning those numbers into bytes (lessons 3 and 4: UTF 8, UTF 16).

If you keep those two layers mentally separate, the catalog vs. the shelving system, most Unicode confusion evaporates. When someone says "Unicode is a 16 bit encoding," they are collapsing the layers (and they're wrong on both counts, as we'll see). When JavaScript tells you an emoji has length 2, that's a shelving system artifact, not a catalog fact. The catalog is this lesson. Learn its shape well, because rungs 3 through 10 all stand on it.

What's actually happening.

The code point: a number with a name.

Unicode assigns characters to integers called code points. The range of possible code points, the codespace, runs from 0 to 1,114,111 (hexadecimal 0x10FFFF). That is the entire universe: 1,114,112 possible slots.

A code point is written in U+ notation: the letters "U+" followed by the code point's value in hexadecimal, using at least four hex digits (pad with leading zeros if needed), and up to six.

Two design decisions in that table are worth pausing on. First, Unicode's first 128 code points are exactly ASCII, and its first 256 are exactly ISO 8859 1 (Latin 1). This was a compatibility bridge: any ASCII interpretation of a character's identity carries straight into Unicode. Second, notice that 😀 needs five hex digits. That single fact, code points above U+FFFF exist, is the seed of nearly every "string length is wrong" bug you will ever debug, and it's why lesson 4 exists.

Alongside the number, every assigned code point gets an official, immutable character name in the Unicode Character Database: U+0041 is LATIN CAPITAL LETTER A, U+1F600 is GRINNING FACE. Names are unique, all caps, and, by the Unicode stability policy, never changed once published, even when they're wrong. (A famous example: U+FE18's name misspells "BRACKET" as "BRAKCET." It will be misspelled forever; a formal alias notes the correction.) When you communicate about characters in bug reports or code review, use the U+ number and the name. "The weird quote" is ambiguous; "U+201B SINGLE HIGH REVERSED 9 QUOTATION MARK" is not.

Not every code point is a character.

Here's where precision starts paying rent. The 1,114,112 code points are not all characters, and the distinctions matter:
Assigned graphic characters, letters, digits, punctuation, symbols, emoji. The vast majority of assigned code points. Unicode has assigned characters to well over 150,000 code points as of recent versions, and each annual version adds more, meaning roughly 85% of the codespace is still unassigned, reserved for the future.
Format characters, invisible characters that affect processing: U+200D ZERO WIDTH JOINER (star of lesson 8), U+200F RIGHT TO LEFT MARK, U+FEFF when used as a byte order mark (lesson 9's villain).
Control characters, U+0000 through U+001F and U+007F through U+009F, inherited from ASCII and Latin 1.
Private use code points, 137,468 code points (U+E000, U+F8FF plus planes 15 and 16) that Unicode promises never to assign. Companies and communities use them for in house symbols: icon fonts, Klingon, corporate logos. Two parties can use them by private agreement; there is no public meaning.
Noncharacters, exactly 66 code points (U+FDD0, U+FDEF, plus the last two code points of every plane, e.g. U+FFFE and U+FFFF) that are permanently reserved for internal use and are never valid for open interchange.
Surrogate code points, U+D800 through U+DFFF, a block of 2,048 code points reserved for UTF 16's pair mechanism (lesson 4). These can never be assigned characters and can never legally appear alone in well formed text.

That last category creates the most important vocabulary distinction of this lesson: a Unicode scalar value is any code point except the surrogates, that is, the ranges U+0000, U+D7FF and U+E000, U+10FFFF. Scalar values are what encodings actually encode. When the UTF 8 spec says it encodes "scalar values," it is saying: surrogates are structurally impossible to represent in well formed UTF 8. Do the arithmetic once so it sticks: 1,114,112 total code points minus 2,048 surrogates = 1,112,064 scalar values. That is the true size of Unicode's character universe.

The codespace is a taxonomy, not a flat list: encodings serialize scalar values only, and surrogates are carved out at the top level.
Common misconception: "Unicode is a 16 bit character set with 65,536 characters." This was briefly true of Unicode 1.0 (1991), and the belief fossilized into Java, JavaScript, Windows, and a generation of programmers' heads. Unicode 2.0 (1996) expanded the codespace to 0x10FFFF, and characters beyond U+FFFF have been assigned since Unicode 3.1 (2001). Today the most used characters in the world's chat apps, emoji, live beyond U+FFFF. Any code that assumes a character fits in 16 bits is wrong in the most user visible way possible.

The 17 planes.

The codespace is divided into 17 planes of 65,536 (0x10000) code points each. A code point's plane is simply its value shifted right by 16 bits, or, visually, everything before the last four hex digits of its U+ number. U+4E2D has nothing before its last four digits: plane 0. U+1F600 has a "1": plane 1. U+E0041 has an "E": plane 14. The 17 planes run from plane 0 through plane 16 (0x0 through 0x10, which is exactly why the codespace tops out at 0x10FFFF: plane 16's last code point).

Everything above plane 0 is collectively called the supplementary planes, or colloquially the astral planes, and characters there are "astral characters." The nickname is informal but ubiquitous in JavaScript circles, because astral characters are exactly the ones that break naive JS string handling.

The practical weight distribution: the BMP holds nearly all text most software will ever process, every living script's core repertoire was deliberately packed into plane 0. But "nearly all" is a trap. Emoji live in plane 1, and emoji are everywhere: usernames, comments, commit messages, database keys if you're unlucky. Rare CJK ideographs in plane 2 appear in real people's legal names, a Japanese or Chinese government system that mishandles astral characters mishandles actual citizens. The engineering rule that falls out: your code must treat BMP and astral code points identically, because your users won't warn you before typing 😀 or 𠮷.

Why do planes exist at all, mechanically? Because UTF 16 (lesson 4) can address exactly 16 supplementary planes' worth of code points with its surrogate pair scheme: 1,024 high surrogates no 1,024 low surrogates = 1,048,576 = 16 no 65,536. The codespace's odd ceiling of 0x10FFFF isn't numerology, it's the outer limit of what UTF 16 can reach, adopted as the permanent boundary for all encodings so they'd agree on the universe's size. The catalog's size was set by one shelving system's reach. File that away; lesson 4 makes it concrete.

Character vs. glyph: the catalog is not the ink.

One more layer separation, and it's the one that trips up even experienced engineers: a Unicode character is an abstract unit of textual meaning; a glyph is a concrete visual shape a font draws. Unicode encodes characters. Fonts supply glyphs. The mapping between them is many to many in both directions:
One character, many glyphs. U+0061 LATIN SMALL LETTER A is rendered with a double story "a" in most serif fonts and a single story "ɑ" like shape in many geometric or italic fonts. Same character, same code point, different ink. Arabic letters take up to four different glyph forms (isolated, initial, medial, final) depending on position in the word, one character each, chosen at render time.
Many characters, one glyph. The sequence f + i (U+0066, U+0069) is drawn by high quality fonts as a single "fi" ligature glyph. Two characters, one shape.
Different characters, near identical glyphs. Latin A (U+0041), Greek Α (U+0391), and Cyrillic А (U+0410) look identical in most fonts but are three distinct characters that sort differently, case fold differently, and match differently in search. This is the raw material of homoglyph attacks, lesson 10's entire subject starts right here.
One character, zero glyphs. U+200D ZERO WIDTH JOINER and friends render as nothing at all, yet profoundly change text behavior.

The consequence for you as an engineer: what the user sees is evidence, not truth. Two strings that look identical on screen can differ at the code point level (Greek vs. Latin A; composed vs. decomposed é, coming in lesson 6). Two strings that look different can compare equal after normalization. Every time you reason about text equality, search, or security, you must drop below the glyph layer to the code points, which is exactly the workflow below.

One extra wrinkle worth naming now (fully treated in lesson 5): what a user perceives as "one character", say é built from e + combining accent, or a family emoji built from four emoji joined by ZWJs, can be multiple code points. So the full ladder of "how big is this text" has four rungs: bytes, code units, code points, grapheme clusters. This lesson nails down the code point rung; treat the others as reserved words for now.

Every text question belongs to exactly one layer, misdiagnosed bugs almost always come from answering at the wrong layer.

Where the numbers come from: versions and stability.

The catalog is maintained by the Unicode Consortium and grows through numbered versions (roughly one per year). Three stability guarantees make the whole system trustworthy as an engineering foundation:
Assigned code points are never reassigned or removed. Once U+1F600 means GRINNING FACE, it means that forever.
Character names never change (misspellings get aliases, as noted above).
The codespace will never grow past U+10FFFF. The consortium has committed to this ceiling, so encodings designed around it are future proof.

This is why hard coding a code point in your source  is safe in a way that hard coding rendering assumptions never is. The catalog is bedrock; everything above it shifts.

The workflow (copy this).

The core skill of this rung: given any character, pasted into a bug report, lurking in a filename, breaking a regex, identify its code point(s), plane, and identity. Here's the drill, using tools you already have.

Step 1, Extract the code points. In a Python REPL (any recent Python 3):

Python iterates strings by code point, so this listing is honest. In JavaScript, you must use the code point aware API, codePointAt plus iterator, not charCodeAt:

(The spread iterates by code point; indexing with does not. Lesson 4 explains exactly why.)

Step 2, Get the official name. Python's unicodedata module ships the Unicode Character Database:

Step 3, Compute the plane. Integer divide the code point by 0x10000, or just read the hex digits before the last four:

Step 4, Classify it. Ask, in order: Is it a surrogate (U+D800, DFFF)? Then the string is ill formed, something upstream broke (lesson 4 territory). Is it private use? Then its meaning is whatever some private agreement says, expect tofu boxes elsewhere. Is it a format/control character? Then it's invisible and may be the entire bug. Otherwise it's a normal graphic character; check whether it's the character you think it is (Cyrillic А masquerading as Latin A?).

Step 5, Communicate in U+ notation. In the bug report, commit message, or code comment, write, never "a weird comma thing." This habit alone will put you ahead of most engineers who touch text bugs.

For one off lookups without a REPL, the UniView web tool and the official Unicode Character Database charts at unicode.org serve the same role, but the REPL drill is what builds the reflex.

Produce the artifact.

Build a code point inspector and run it on hostile input. Write a small script (Python recommended; JS fine if you use code point iteration) that takes a string and prints, one row per code point: the character (or a placeholder if invisible), its U+ notation, its official name, its general category, its plane number, and whether it's BMP or astral.

Then feed it this exact test string, type or paste it carefully:

Your inspector should reveal at least four traps hiding in that innocent looking line:
The first "letter A" is U+0410 CYRILLIC CAPITAL LETTER A, not Latin, a homoglyph.
𠮷 is U+20BB7, plane 2 (SIP), an astral CJK ideograph that appears in real Japanese surnames.
😀 is U+1F600, plane 1, your second astral character.
ﬁ is U+FB01 LATIN SMALL LIGATURE FI, a single compatibility character that looks like two letters (normalization, lesson 6, will care deeply).

The artifact proving this rung: your inspector's output table, plus a two sentence note per trap explaining what a naive "it's just letters" reading would have missed. Keep the inspector script, it becomes your forensics tool for lessons 6, 8, and 9, where you'll point it at normalization pairs, ZWJ emoji sequences, and mojibake.

Acceptance test: without re running the script, you should be able to state from memory which of the six plus visible "characters" are astral, and why the Cyrillic А would defeat a regex.

Pitfalls.
Saying "Unicode" when you mean "UTF 8." "Save it as Unicode" is a category error, Unicode is the catalog; UTF 8/UTF 16/UTF 32 are byte serializations of it. The confusion is entrenched (Windows dialogs historically used "Unicode" to mean UTF 16LE), so be the person on your team who keeps the layers straight.
The 16 bit fossil. Assuming every character fits in one 16 bit unit. Every emoji your users type falsifies this. Audit any code that does charCodeAt, charAt, or index arithmetic on strings.
Testing only with ASCII (or only with BMP). A test suite whose most exotic string is "héllo" has not tested astral handling at all. Put 😀 and 𠮷 in your fixtures today.
Trusting your eyes. Identical looking glyphs can be different code points; different looking renderings can be the same code point in different fonts. Equality, search, and validation must operate on code points (after normalization, lesson 6), never on "what it looks like."
Treating private use and unassigned code points as safe to repurpose. Unassigned code points will be assigned in a future Unicode version; text you stamp with them today may silently acquire meaning later. If you need custom symbols, that's what the PUA is for, with the understanding that outside your system they render as tofu (□).
Emitting surrogate code points as if they were characters. If your language lets you construct a string containing a lone U+D800 range value (JavaScript does), you have an ill formed string that will explode at the first honest UTF 8 encoder. Detecting these is a lesson 4 skill; for now, know that surrogates are catalog plumbing, never content.
Confusing "code point count" with "what the user sees." ord/codePointAt gives you the catalog view. A user's "one character" may be several code points (é as e + accent, family emoji). Don't ship cursor movement or truncation logic on code points alone, that's lesson 5's rung.

Terms used.
Code point, an integer in the range U+0000, U+10FFFF; a slot in the Unicode codespace.
Codespace, the full range of 1,114,112 code points.
U+ notation, the standard way to write a code point: "U+" plus at least four uppercase hex digits.
Unicode scalar value, any code point except the 2,048 surrogates; the values encodings actually encode (1,112,064 total).
Surrogate code points, U+D800, U+DFFF, reserved exclusively for UTF 16's pairing mechanism; never characters.
Plane, a block of 65,536 contiguous code points; there are 17, numbered 0, 16.
BMP (Basic Multilingual Plane), plane 0; home of nearly all modern scripts' core characters.
Supplementary / astral planes, planes 1, 16; "astral character" = any code point above U+FFFF.
Private Use Area (PUA), code points Unicode promises never to assign (U+E000, U+F8FF plus planes 15, 16); meaning is by private agreement only.
Noncharacter, one of 66 code points permanently reserved for internal use, invalid for interchange.
Character (abstract character), a unit of textual meaning assigned to a code point.
Glyph, a visual shape a font renders; related to characters many to many.
Unicode Character Database (UCD), the machine readable data files defining every code point's name, category, and properties.

Going deeper.
The Unicode Standard, Core Specification, Chapter 2 "General Structure" (Unicode Consortium), the canonical statement of code points, scalar values, planes, and the character/glyph distinction; Section 2.4 "Code Points and Characters" and 2.8 "Unicode Allocation" cover this lesson's exact ground. Free at unicode.org.
Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets (No Excuses!)" (2003), the classic essay hammering the "there is no plain text" and "Unicode is not 16 bits" points; dated in spots but the mental model holds.
Unicode Technical Report number 17, "Unicode Character Encoding Model", the formal layering of abstract character becomes code point becomes code unit becomes byte; the precise version of this lesson's catalog/shelving metaphor.
Mathias Bynens, "JavaScript has a Unicode problem", the best practical tour of astral characters colliding with a BMP era language; bridge reading into lesson 4.
The Unicode Character Database and code charts at unicode.org/charts, the primary source for any code point's name, properties, and representative glyph.

Check yourself.
What is the difference between a code point and a Unicode scalar value, and exactly which code points are in one but not the other?
How many planes are there, what is plane 0 called, and how do you determine a code point's plane from its U+ notation?
Why is the codespace ceiling exactly U+10FFFF and not a rounder number like U+FFFFFF?
Give two concrete reasons "what the string looks like on screen" cannot be trusted for equality or security decisions.
A colleague says "we support Unicode, we store everything as 16 bit characters." Name two things wrong with that sentence.

Answers
A code point is any integer in U+0000, U+10FFFF (1,114,112 values). A scalar value is any code point except the surrogate range U+D800, U+DFFF (2,048 values), leaving 1,112,064. Surrogates are code points but not scalar values; encodings encode only scalar values.
Seventeen planes (0, 16), each 65,536 code points. Plane 0 is the Basic Multilingual Plane (BMP). The plane is the code point divided by 0x10000, visually, the hex digits before the last four (U+1F600 becomes plane 1; U+4E2D becomes plane 0).
Because UTF 16's surrogate pair mechanism can address exactly 1,024 no 1,024 = 1,048,576 supplementary code points, 16 planes beyond the BMP. The codespace was capped at the limit of UTF 16's reach so all encodings agree on the same universe, and the Unicode Consortium has committed to never exceeding it.
(a) Distinct code points can render as near identical glyphs, Latin A U+0041 vs. Cyrillic А U+0410, enabling homoglyph spoofing and defeating naive validation. (b) The same code point renders as different glyphs in different fonts (single vs. double story a, Arabic positional forms), and multiple code points can render as one glyph (fi ligature), so visual comparison both over and under matches. Only code point level (and later, normalized) comparison is reliable.
First, "Unicode" isn't a storage format, they'd be storing UTF 16 (or UCS 2), a particular encoding of Unicode. Second, characters above U+FFFF (all emoji, rare CJK in real names) don't fit in one 16 bit unit; in UTF 16 they take a surrogate pair, so "16 bit characters" either breaks on astral characters or silently miscounts them.

TL;DR.
Unicode's core is a numbering: every character gets one integer code point, written U+hex (min four digits). Encoding to bytes is a separate, later decision.
The codespace is U+0000, U+10FFFF: 1,114,112 code points across 17 planes of 65,536 each.
Plane 0 (BMP) holds nearly all modern text; planes 1, 16 (astral) hold emoji, rare CJK, historic scripts, and your code must handle them identically, because users type emoji.
Scalar values = all code points minus the 2,048 surrogates (U+D800, DFFF, UTF 16 plumbing): 1,112,064 encodable values.
Not all code points are characters: private use, noncharacters, format/control characters, and a vast unassigned reserve all exist and behave differently.
The ceiling U+10FFFF is the outer limit of UTF 16's surrogate scheme, adopted permanently for all encodings.
Character ≠ glyph: fonts map code points to shapes many to many; identical looking strings can be different code points (homoglyphs), so equality and security decisions live at the code point layer, never the visual layer.
Stability guarantees (no reassignment, no renames, no growth past U+10FFFF) make code points safe to hard code.
Workflow reflex: ord/codePointAt becomes U+ notation becomes official name becomes plane becomes classification; communicate in U+ names, always test with astral characters.


Part 7. Utf8 By Hand.

UTF 8 by Hand.
Encode any code point into UTF 8 bytes with pencil and paper, and understand why the scheme's self describing byte shapes made it the encoding that ate the world.

Tier: 3/10 UTF 8 Mechanic Lesson handle:

Intuition.

Imagine a convoy of trucks carrying one shipment split across several trailers. Every lead truck has a sign on its roof saying exactly how many trailers follow it, one stripe for a solo truck, two stripes for "me plus one trailer," three stripes for "me plus two." And every trailer has its own unmistakable trailer shaped silhouette, so even if you parachute into the middle of the highway with no idea what came before, one glance tells you: "I'm looking at a trailer, walk forward a couple of vehicles and I'll find the lead truck, or the start of the next convoy."

That is UTF 8. Every byte in a UTF 8 stream wears a uniform that announces its role, I start a 1 byte character, I start a 3 byte character, I'm a continuation, keep walking, using nothing but its own high order bits. No external table, no byte order marker, no state carried from the beginning of the file. The payload (the code point's bits, from Lesson 2) is chopped up and stuffed into the leftover bit slots of these uniformed bytes.

Once you've hand encoded three characters, the whole scheme stops being trivia and becomes something you can reconstruct from scratch on a whiteboard. That's the goal of this rung.

What's actually happening.

The four templates.

UTF 8 encodes each Unicode scalar value (U+0000 through U+10FFFF, excluding surrogates) into 1 to 4 bytes. Which template you use depends only on the magnitude of the code point:

Read the templates' fixed bits as the truck signs, a solo ASCII byte. All 128 ASCII characters are one byte, and those bytes are identical to ASCII. An ASCII file is already a valid UTF 8 file., lead byte of a 2 byte sequence. The number of leading 1 bits equals the total sequence length., lead byte of a 3 byte sequence., lead byte of a 4 byte sequence., continuation byte. Never starts a character. Carries 6 payload bits.

The encoding procedure is mechanical: take the code point's binary value, pick the template row from the range column, right align the bits into the x slots (padding the left with zeros), and read off the bytes.

Worked example 1: é (U+00E9).
U+00E9 = decimal 233. Binary, 8 bits.
0xE9 falls in U+0080, U+07FF becomes 2 byte template, 11 payload slots.
Pad to 11 bits: becomes.
Split 5 + 6 for the template slots.
Fill the templates:
+ = = 0xC3
+ = = 0xA9

So é is. File this pair away permanently: when a UTF 8 é gets misread as Latin 1, byte 0xC3 renders as and 0xA9 as ish/ adjacent glyphs, the classic mojibake you'll dissect in Lesson 9 starts exactly here.

Worked example 2: € (U+20AC).
U+20AC binary, 16 bits (hex digits map 1:1 to nibbles, which is why hex is the working notation).
0x20AC falls in U+0800, U+FFFF becomes 3 byte template, 16 payload slots. It fits exactly, no padding needed.
Split 4 + 6 + 6.
Fill:
+ = = 0xE2
+ = = 0x82
+ = = 0xAC

€ is. Notice a pleasant accident: the last byte 0xAC echoes the code point's low byte only because the low 6 bits happened to line up, don't expect the bytes to visually resemble the code point in general.

Worked example 3: 😀 (U+1F600).

Astral plane, so this is the 4 byte case that trips up UTF 16 systems (Lesson 4's territory, here it's just another row of the table).
U+1F600 binary, 17 bits.
Beyond U+FFFF becomes 4 byte template, 21 payload slots. Pad to 21.
Split 3 + 6 + 6 + 6.
Fill:
+ = = 0xF0
+ = = 0x9F
+ = = 0x98
+ = = 0x80

😀 is. Almost every emoji you meet starts with for exactly this reason: the entire emoji heavy region of Plane 1 shares those high bits.

The entire UTF 8 encoder is one range check plus bit stuffing, the code point's magnitude alone picks the template.

Decoding, and the self synchronization property.

Decoding runs the machine in reverse: read a byte, count its leading 1 bits to learn the sequence length, verify the right number of continuation bytes follow, concatenate the payload bits, and you have the code point back.

The killer property is what happens when you don't start at a character boundary. Every byte's role is stamped into its own top bits:

Any single byte, inspected in isolation, tells you whether you're at a character boundary, corruption or a mid stream seek costs you at most one character, never the rest of the file.

This is self synchronization, and it has three consequences worth internalizing:
Local damage stays local. A flipped or dropped byte garbles one character; the decoder finds the next lead byte and recovers. Many pre UTF 8 multibyte encodings (like Shift JIS) lacked this, losing sync could corrupt everything downstream, because a trailing byte of one character was indistinguishable from the lead byte of another.
You can search bytewise. Because an ASCII byte  can never appear inside a multibyte sequence, continuations and leads all have the high bit set, searching UTF 8 for, or with a dumb byte scanner is exactly correct. strchr, strtok, and every path splitting routine in Unix work on UTF 8 unmodified. The same holds for whole multibyte sequences: the bytes of one character can never be a substring of another character's bytes.
No byte order problem. UTF 8's unit is the byte. There is no UTF 8LE/UTF 8BE, and no need for a byte order mark (files sometimes carry anyway, a habit you'll curse in Lesson 9).

One more free gift: sorting UTF 8 strings by naive byte comparison yields the same order as sorting by code point. (Not linguistically correct order, that's Lesson 7, but consistent with code point order, which is what B trees and databases need for internal consistency.)

Overlong encodings: the forbidden templates.

Here's the subtle part that separates people who've memorized the table from people who understand it. Nothing in the bit mechanics stops you from encoding a small code point with a bigger template. Take (U+002F, binary ):
Correct: 1 byte template becomes = 0x2F.
Overlong: 2 byte template, pad to 11 bits, split becomes = 0xC0 0xAF.

Both bit decode to U+002F. The second is called an overlong encoding, and the UTF 8 specification flatly forbids it: every code point has exactly one valid encoding, the shortest one. Decoders MUST reject overlong forms as ill formed.

Why so strict? Security. If a validator scans bytes for (0x2F) to block directory traversal, but a later decoding layer happily accepts as, an attacker writes and walks right past the filter. This is not hypothetical, the Microsoft IIS unicode path traversal vulnerabilities around 2000 2001, exploited by worms of that era, hinged on exactly this trick: an overlong encoded slash sneaking past a check that ran before decoding. The general lesson (validate after decoding, or reject non shortest forms outright) recurs in Lesson 10.

The overlong ban has a neat visible consequence: the bytes 0xC0 and 0xC1 can never appear in valid UTF 8 at all (any 2 byte sequence they'd start would encode ≤ U+007F, which must be 1 byte). Likewise 0xF5, 0xFF never appear, because 4 byte sequences are capped at U+10FFFF. And 0xED followed by 0xA0, 0xBF is banned because it would encode the surrogate range U+D800, U+DFFF, which are not scalar values (Lesson 4 explains what surrogates are for; UTF 8 simply refuses to carry them). A well formed UTF 8 validator is a small table of these constraints, the Unicode Standard publishes it as the "well formed byte sequences" table in Chapter 3.
Common misconception: "UTF 8 characters are 1 to 6 bytes." The original 1993 design ran to 6 bytes (covering a 31 bit codespace), and you'll still find 5 and 6 byte templates in old documentation and Wikipedia history sections. But when Unicode capped the codespace at U+10FFFF, RFC 3629 (2003) capped UTF 8 at 4 bytes, and 5 /6 byte sequences are ill formed today. If your hand rolled decoder accepts them, it's wrong, and probably insecure.

The placemat story: why UTF 8 won.

The history matters because it explains the design pressure behind every property above. The canonical source is Rob Pike's widely circulated 2003 email, "UTF 8 history" (preserved on Pike's site and mirrored everywhere).

In September 1992, the X/Open consortium was circulating a proposal called FSS UTF ("File System Safe UTF") for a byte oriented Unicode encoding, one that, unlike the earlier UTF 1, wouldn't put bytes like or NUL inside multibyte sequences, so Unix filesystems and C string handling would survive contact with it. The proposal on the table did the file system safe part, but was not self synchronizing: land in the middle of a stream and you couldn't tell where characters began.

Ken Thompson and Rob Pike, then building Plan 9 at Bell Labs, were asked for input. As Pike tells it, Thompson sketched the bit packing scheme, the leading 1s count the length lead bytes, the uniform continuation bytes, the self synchronization, at a New Jersey diner one evening, famously on a placemat. Within days they had implemented it throughout Plan 9, making it the first operating system to use UTF 8 natively end to end, and they presented the results in the paper "Hello World or Καλημέρα κόσμε or こんにちは 世界" (Pike & Thompson, USENIX Winter 1993).

Why did this design win over UTF 16 and UCS 4/UTF 32, which had the backing of the "wide character" consensus of the early 90s?

UTF 8 won because it was the only encoding that let the entire installed base of byte oriented software, C, Unix, SMTP, HTTP, adopt Unicode without being rewritten.

The adoption story bears that out: IETF made UTF 8 the preferred encoding for internet protocol text (RFC 2277 declared charset support mandatory with UTF 8 required); the WHATWG HTML standard requires UTF 8 for new documents; and W3Techs' ongoing survey has measured UTF 8 usage on the web in the high 90 percent range for years. Go (Pike and Thompson again, with Robert Griesemer) bakes UTF 8 into the language's source encoding and string model. The pragmatic, compatibility first design beat the "cleaner" fixed width designs decisively.

The workflow (copy this).

To encode a code point by hand:
Write the code point in hex, convert to binary nibble by nibble (each hex digit = 4 bits).
Range check the code point against the four rows of the template table; select the row. (Refuse surrogates U+D800, U+DFFF, not scalar values.)
Left pad the binary with zeros to the row's payload capacity (7, 11, 16, or 21 bits).
Split the padded bits into the template's slot sizes (7 5+6 4+6+6 3+6+6+6).
Prefix each chunk with its template bits (, // for the lead, for each continuation).
Convert each 8 bit result back to hex.
Verify: the lead byte's count of leading 1 bits must equal the total byte count, and re check you used the smallest possible template (shortest form).

To decode bytes by hand:
Look at the first byte's leading bits: becomes done, it's ASCII; // becomes expect 1/2/3 continuation bytes; becomes error, you're mid character (or the stream is corrupt).
Check every expected continuation byte matches. Any mismatch becomes ill formed; emit U+FFFD and resync at the next lead/ASCII byte.
Strip template bits, concatenate payload bits, read the code point.
Validate: reject if the result could have used a shorter template (overlong), is a surrogate, or exceeds U+10FFFF.

To verify with tooling (pick your poison):

Produce the artifact.

Create (or a notebook) containing your hand computations first, tool verification second, the point is to catch your own arithmetic, so do not peek.

Part A, encode by hand (show the bit splitting work for each):
U+007E
U+00F1
U+0939 (Devanagari HA)
U+D55C (Hangul syllable HAN, mind the range check; it is not a surrogate, but it's close enough to make you check)
U+1D11E (musical G clef, astral)

Part B, decode by hand: the byte stream. Recover every code point and name the characters. (It contains one 1 byte, one 2 byte, one 3 byte, and one 4 byte character plus ASCII bookends.)

Part C, forensics: for each of these byte sequences, state why it is ill formed, citing the specific rule: (end of stream).

Part D, verify every answer with Python/Node/xxd and record any discrepancies plus the arithmetic slip that caused them.

Done when: all of A and B match tool output, and every item in C names the correct rule (overlong / truncated / surrogate / above U+10FFFF / bare continuation).

Pitfalls.
Padding to the wrong width. The payload must be left padded with zeros to exactly the template's capacity before splitting. Splitting the unpadded bits from the left gives garbage. Always pad first, then split from the right in 6 bit chunks (the leftover goes in the lead byte).
Choosing the template by bit length instead of by range. U+0800 needs 12 significant bits but you might sloppily count 11 and pick the 2 byte template, producing an overlong encoding. The range columns are the law; the bit counts are just capacity.
Accepting overlong forms in a hand rolled decoder. If you ever write a parser that "just masks off the template bits," you've built the IIS bug. Shortest form validation is not optional.
Believing UTF 8 goes to 6 bytes. RFC 3629 capped it at 4. Related: encoders that emit 5/6 byte sequences or encode surrogates (producing CESU 8 ish output) create data other systems will reject.
Treating the BOM as required. UTF 8 needs no byte order mark. Some Windows tools prepend anyway; that's a signature convention, not part of the encoding, and it breaks shebang lines, JSON parsers, and string comparisons (Lesson 9).
Confusing "byte count" with "character count." After this lesson it's tempting to think gives characters. It doesn't, and even code point count isn't what users mean by "characters", that's graphemes, Lesson 5.

Terms used.
Lead byte, first byte of a UTF 8 sequence; its count of leading 1 bits (0 meaning ASCII) announces the sequence length.
Continuation byte, a byte; carries 6 payload bits, can never start a character.
Payload bits, the code point's binary value, distributed into the x slots of the templates.
Self synchronization, the property that any byte's role is determinable in isolation, so a decoder can find the next character boundary from any offset.
Overlong encoding, encoding a code point with more bytes than the minimum; bit decodable but ill formed and rejected for security.
Shortest form, the requirement that each scalar value has exactly one valid UTF 8 encoding, the minimal length one.
Ill formed sequence, bytes that violate the UTF 8 well formedness rules (overlong, truncated, surrogate encoding, U+10FFFF, bare continuation); conforming decoders replace or reject, typically substituting U+FFFD.
FSS UTF, "File System Safe UTF," the 1992 X/Open proposal lineage that Thompson's design transformed into UTF 8.
BOM (byte order mark), U+FEFF used as an encoding signature; unnecessary in UTF 8 but sometimes present as.

Going deeper.
Rob Pike, "UTF 8 history" (2003 email), the first hand account of the diner placemat, the FSS UTF timeline, and Plan 9's conversion. Short and delightful; read the primary source rather than retellings.
Rob Pike & Ken Thompson, "Hello World or Καλημέρα κόσμε or こんにちは 世界" (USENIX Winter 1993), the paper describing Plan 9 as the first OS built on UTF 8 end to end.
RFC 3629, "UTF 8, a transformation format of ISO 10646" (Yergeau, 2003), the normative internet definition: the 4 byte cap, shortest form requirement, and security considerations section (worth reading verbatim).
The Unicode Standard, Chapter 3 ("Conformance"), definitions D76, D92 and the well formed UTF 8 byte sequence table; the authoritative list of exactly which byte ranges may follow which lead bytes.
Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets" (2003), the classic motivational tour; its UTF 8 section pairs well with having just done the encoding by hand.
Rob Pike & Ken Thompson's design carried into Go: "Strings, bytes, runes and characters in Go" (Go blog) shows the same byte level thinking surfacing in a modern language's string model.

Check yourself.
From memory, write the four UTF 8 byte templates and the code point range each covers.
Hand encode U+00F8 into UTF 8 bytes, showing the padding and split.
You seek to a random offset in a 2 GB UTF 8 log file and read the byte. What do you know, and what do you do next? Why couldn't you do this in Shift JIS era encodings?
Why must a conforming decoder reject even though masking off the template bits yields a perfectly good code point? Name the class of vulnerability this prevents.
Give three concrete compatibility properties that let 1990s byte oriented software (C strings, Unix paths, grep style scanning) run on UTF 8 unmodified, and explain which template bit pattern guarantees each.

Answers
for U+0000, U+007F; for U+0080, U+07FF; for U+0800, U+FFFF; for U+10000, U+10FFFF.
U+00F8 = (8 bits) becomes 2 byte range becomes pad to 11: becomes split 5+6: becomes = 0xC3 0xB8.
=, top bits becomes continuation byte, so you're mid character. Scan forward at most 3 bytes until a byte matching or appears, that's a character boundary; you've lost at most one character. In encodings like Shift JIS, trail bytes overlapped the lead byte range, so a mid stream reader couldn't tell roles apart and could stay desynchronized indefinitely.
is an overlong encoding of U+002F, which must be 1 byte (0x2F). Accepting it means two different byte strings decode to the same character, so a security check scanning bytes before decoding (e.g., for in a path) can be bypassed, the overlong slash directory traversal class of vulnerability, exploited against IIS circa 2000 2001. Shortest form rejection restores the one encoding per character invariant.
(a) ASCII files are already valid UTF 8, because template 1 is ASCII, no conversion of the installed base. (b) NUL (and every ASCII byte, including ) never appears inside a multibyte sequence, because continuations and leads all have the high bit set, so C's NUL terminated strings and Unix path splitting work untouched. (c) Bytewise substring search finds only true character matches, because no character's byte sequence can appear inside another's, so grep style byte scanners are correct without decoding.

TL;DR.
UTF 8 encodes each scalar value into 1, 4 bytes chosen purely by magnitude: ≤U+007F becomes 1 byte, ≤U+07FF becomes 2, ≤U+FFFF becomes 3, ≤U+10FFFF becomes 4.
Templates: + three. Leading 1 count on the lead byte = sequence length.
Encoding = pad code point to 7/11/16/21 bits, split into slots, prefix template bits. é becomes, € becomes, 😀 becomes.
Every byte self identifies (ASCII / lead / continuation), so decoders resync from any offset losing at most one character, self synchronization.
ASCII bytes never occur inside multibyte sequences becomes C strings, Unix paths, and byte level search work on UTF 8 unmodified. No BOM, no byte order, bytewise sort matches code point sort.
Shortest form is law: overlong encodings like for are ill formed; accepting them enables filter bypass attacks. Bytes 0xC0, 0xC1, 0xF5, 0xFF never appear in valid UTF 8.
RFC 3629 caps UTF 8 at 4 bytes and bans surrogate encodings; the old 5/6 byte forms are dead.
Ken Thompson sketched the scheme on a New Jersey diner placemat in September 1992 (Rob Pike's "UTF 8 history" tells it); Plan 9 adopted it wholesale, and backward compatibility with the byte oriented world is why it beat UTF 16/UTF 32 to become the web's default.


Part 8. Utf16 Surrogates And Js Lies.

UTF 16, Surrogates, and JS Lies.
UTF 16 papers over its fixed width past with surrogate pairs, and every language that adopted it early (JavaScript, Java, C ) now reports code units where you expect characters.

Tier: 4/10 Surrogate Territory Lesson handle:

Intuition.

Imagine a hotel that opened with exactly 65,536 rooms and printed room keys with four digit hex numbers. For years, every guest got one key, one room. Simple. Then the hotel needed to house a million more guests, but the key printing machine could not be replaced. It only prints four hex digit keys.

The solution: the hotel had, by luck and a little foresight, kept a block of 2,048 rooms permanently vacant, rooms D800 through DFFF. Nobody was ever allowed to check into those. So management invented a trick: a guest in the annex (the buildings beyond the original tower) gets two keys. The first key is always from the D800, DBFF block, the second always from the DC00, DFFF block. Neither key opens a real room by itself. Together, the pair of keys arithmetically encodes an annex room number.

Now here is the trap this lesson exists to teach you. The hotel's occupancy counter counts keys issued, not guests. A guest in the old tower counts as 1. A guest in the annex counts as 2. Every system that asks the hotel "how many guests?" and gets back the key count is being lied to, politely, consistently, and in a way that only shows up when annex guests arrive.

That hotel is UTF 16. The keys are 16 bit code units. The guests are code points. The annex is the supplementary planes (U+10000 and beyond) you met in Lesson 2. And JavaScript's is the occupancy counter that counts keys.

What's actually happening.

UCS 2: the fixed width dream that died.

Early Unicode (late 1980s, early 1990s) believed 16 bits would be enough for every character humanity needed. This gave rise to UCS 2: every character is exactly one 16 bit value, 0x0000 through 0xFFFF. Fixed width. Indexing is O(1). Length is trivial. It was a beautiful design for the world as it was believed to be.

A generation of foundational platforms bet on it while the dream was still alive: Windows NT's native string type, Java's char and String, and JavaScript's string semantics (Netscape, 1995) all baked in "one character = one 16 bit unit."

Then the dream died. Unicode's scope grew, historic scripts, ideographs beyond the initial CJK set, and eventually emoji, and 65,536 slots were not enough. Unicode 2.0 (1996) formalized the escape hatch: the codespace grew to 17 planes ending at U+10FFFF, and UTF 16 replaced UCS 2. UTF 16 is UCS 2 plus one amendment: code points beyond U+FFFF are represented as a surrogate pair, two 16 bit code units drawn from a reserved range that UCS 2 had never assigned to characters.

The platforms that had bet on UCS 2 could not change their string APIs without breaking the world. So they kept their APIs, which speak in 16 bit code units, and quietly reinterpreted the contents as UTF 16. That is the entire origin of the "JS lies" in this lesson's title: the APIs are honest about code units and silent about code points.

The vocabulary that makes everything click.

Get these three straight and the whole lesson is arithmetic:

A Unicode scalar value is any code point except the surrogates, that is, U+0000.U+D7FF and U+E000.U+10FFFF. Well formed UTF 8, UTF 16, and UTF 32 encode sequences of scalar values only. Surrogate code points exist in the codespace, but they are not characters and never will be; they are encoding machinery for UTF 16 alone.

The reserved blocks:
High surrogates (also "lead"): U+D800.U+DBFF, 1,024 values
Low surrogates (also "trail"): U+DC00.U+DFFF, 1,024 values

1,024 no 1,024 = 1,048,576 pairs, exactly enough to address the 16 supplementary planes (16 no 65,536 = 1,048,576 code points, U+10000.U+10FFFF). That is not a coincidence; it is why the codespace stops at U+10FFFF. UTF 16 is the reason Unicode has 17 planes and not more, the constraint you learned as a fact in Lesson 2 is derived here.

The surrogate pair algorithm, by hand.

To encode a supplementary code point C (where C ≥ 0x10000) into UTF 16:
Compute. Because C ≤ 0x10FFFF, C' fits in exactly 20 bits (0x00000.0xFFFFF).
Split C' into two 10 bit halves: the high 10 bits H and the low 10 bits L.
High surrogate =. Low surrogate =.

Decoding reverses it: given high surrogate hi and low surrogate lo,

Worked example: U+1F600 (😀, GRINNING FACE). Let's do every bit.

So 😀 in UTF 16 is the code unit sequence. In JavaScript source you can write it either way and they are the same string:

As bytes, UTF 16 comes in two flavors: UTF 16BE writes each code unit big endian, UTF 16LE little endian. Byte order is a Lesson 9 problem (BOM forensics); inside a running program you deal in code units and endianness is invisible.

Verify the decode direction with the same numbers:

Second example, less famous: U+1D54F (𝕏, MATHEMATICAL DOUBLE STRUCK CAPITAL X).

So 𝕏 is. Any mathematical alphanumeric symbol, any emoji, most modern CJK Extension ideographs, Gothic, cuneiform, Deseret, all of Plane 1 and beyond, costs two code units.

One rule decides everything in UTF 16: BMP code points are one unit, everything else is a subtract split add surrogate pair.

Self identification: UTF 16's weaker cousin of self synchronization.

UTF 8's lead/continuation bytes (Lesson 3) let you resynchronize from any byte. UTF 16 has a similar but weaker property at the code unit level: every code unit self identifies its role.
In? It's a high surrogate, a pair starts here.
In? It's a low surrogate, you're mid pair; back up one unit.
Anything else? A complete BMP character on its own.

So given a random offset into a valid UTF 16 code unit stream, you can find the nearest character boundary by inspecting at most one unit. This is why the surrogate ranges must stay forever unassigned: assign a real character to U+D800 and this property, plus the decodability of every existing UTF 16 stream, collapses. Note the property holds only at code unit granularity; at raw byte granularity UTF 16 is not self synchronizing (any byte can appear in either position), which is one more reason UTF 8 won the interchange war.

Where the lies begin: JavaScript.

JavaScript strings are, per the ECMAScript spec, sequences of 16 bit code units, not code points, not characters. Every legacy string API is honest about units and says nothing about what you probably meant:

And the newer, surrogate aware layer that ES6 (2015) and later added:

The mental model: JavaScript has two coexisting string APIs. The 1995 layer (length, indexing, charCodeAt, charAt, slice positions, non u regexes) speaks code units. The 2015+ layer (codePointAt, String.fromCodePoint, the string iterator, escapes, and regex flags) speaks code points. Neither is wrong; they answer different questions. Bugs come from asking the 1995 layer a 2015 question.

The same split exists across the UTF 16 family: Java's counts chars (code units) while codePointCount counts code points; C 's string.Length counts System.Char units while StringInfo and runes see further. Windows' wchar t APIs are UTF 16 throughout. If a platform's string type dates from the 1990s and its unit is 16 bits, assume UCS 2 heritage and audit accordingly.
Common misconception: " gives me the real character count." It gives you the code point count, which fixes the surrogate lie but not the next one up the ladder: as U+0065 + U+0301 is 2 code points, and family emoji are 7+. Code points still are not user perceived characters, that is grapheme clusters, Lesson 5. Each rung of byte/unit/point/grapheme fixes one lie and leaves the next intact.

Lone surrogates and ill formed strings.

Here is where UTF 16 heritage languages get genuinely weird. Because JS/Java strings are defined as "any sequence of 16 bit code units," nothing stops a string from containing a high surrogate with no low surrogate after it (or vice versa). Such a lone surrogate corresponds to no scalar value; a string containing one is ill formed as UTF 16, it cannot be losslessly converted to any legitimate Unicode encoding.

You don't need exotic input to create one. The standard library hands them out:

Any position based operation using code unit indices, truncation to a max length, taking the "first character," chunking a string for storage or transmission, can sever a pair. The string still "works" inside JS. The damage surfaces at the boundaries, where the ill formed string must become real bytes or interoperate with systems that demand well formed Unicode:
becomes the bytes, i.e. U+FFFD REPLACEMENT CHARACTER. The encoder cannot emit UTF 8 for a non scalar, so it substitutes. Your data is silently, irreversibly changed.
becomes, since the ES2019 well formed JSON.stringify change, lone surrogates are output as escape sequences rather than raw ill formed text, precisely so the output stays valid UTF 8 encodable JSON.
Send a lone surrogate to a database, a Rust or Python service, or any strict UTF 8 pipeline, and you get a replacement character, an exception, or a rejected request, depending on the receiver's mood.

ES2024 finally gave JS first class tools for this:

toWellFormed does the same substitution TextEncoder would do, but on purpose and visibly, at a point you choose.

Two boundary adjacent facts worth knowing by name:
WTF 8 ("Wobbly Transformation Format", Simon Sapin's spec, yes, really) is a deliberate UTF 8 extension that can encode lone surrogates, used internally by systems that must round trip arbitrary JS/Windows strings (e.g., serializing JS strings without loss). It is an internal format; emitting WTF 8 on the wire as "UTF 8" is a bug.
CESU 8 is a legacy mongrel you'll meet in old MySQL (utf8mb3 adjacency) and some Java serialization: supplementary characters encoded as UTF 8 of the surrogate pair, six bytes instead of four. If you ever see 😀 as instead of, something CESU 8 shaped happened.

Every code unit classifies itself in one comparison, and both lone surrogate branches end in data damage at the nearest encoder.

Why UTF 16 persists anyway.

If UTF 8 won (Lesson 3), why does this lesson exist? Because UTF 16 won first, indoors. Windows NT, Java, JavaScript, C /.NET, Qt, and ICU all committed to 16 bit strings before UTF 8's dominance was clear, and API compatibility is forever. The result is today's standard architecture: UTF 8 on the wire and on disk, UTF 16 in the memory of half the world's runtimes, with transcoding at every boundary. You will spend your career at those boundaries. This lesson is the boundary survival kit.

The workflow (copy this).

Encoding a code point to UTF 16 by hand:
Is C ≤ 0xFFFF? Emit it as one code unit; done. (If it's in D800, DFFF, stop, that's not a scalar value and cannot be encoded.)
Subtract 0x10000. Write the result as 20 bits (pad left with zeros).
Top 10 bits + 0xD800 becomes high surrogate. Bottom 10 bits + 0xDC00 becomes low surrogate.
Sanity checks: high must land in D800, DBFF, low in DC00, DFFF, and decoding back must reproduce C. If any check fails, redo the bit split, the off by one is always in the split.

Reading a hex dump of UTF 16 code units:
Any unit outside D800, DFFF: standalone BMP character.
D8xx, DBxx: expect the next unit to be DCxx, DFxx; decode the pair with.
A low surrogate with no preceding high, or a high with no following low: flag it, the data is ill formed; find out which string operation severed it.

Auditing JavaScript (or Java/C ) code for surrogate safety:
Grep for, indexing, charAt, charCodeAt, slice/substring/substr with computed indices, and on strings that can contain user text. Each is a code unit operation; ask of each: "what happens when index i lands mid pair?"
Replace character iteration with for.of or; replace charCodeAt with codePointAt; add to regexes that use, ranges, or case insensitivity on user text.
For truncation specifically: never cut at a raw code unit index. Minimum fix: check isWellFormed after the cut or back up one unit if you land on a low surrogate. Real fix: truncate on grapheme boundaries (Lesson 5).
At every serialization boundary (network, storage, IPC), decide the ill formed policy explicitly: reject  or repair. Silent is the only wrong choice.

Produce the artifact.

Build plus a verification script, proof you can do surrogate arithmetic without a library, then confirm the library agrees.
Hand encode these four code points to UTF 16 surrogate pairs, showing the 20 bit split for each (as in the 😀 worked example): U+10400 (𐐀 DESERET CAPITAL LONG I), U+1F3B8 (🎸), U+20BB7 (𠮷, a CJK Ext B ideograph), U+10FFFF (the last code point). Record every step in the markdown file.
Hand decode these two pairs back to code points: and. Show the arithmetic.
Verify with Node (no dependencies):
In the workbench file, record one sentence per case comparing your hand result to the script output, and a closing paragraph explaining (from memory) why UTF 8 encodes to.

Done = all six hand computations match the script, and your closing paragraph correctly names the lone surrogate becomes non scalar becomes U+FFFD substitution chain.

Pitfalls.
Validating "max 10 characters" with. A user enters five emoji; your check sees 10 and passes, or sees 10 and truncates, severing a pair either way. Length limits in code units are meaningless to users and dangerous to data.
Truncating at a byte/unit budget without boundary checks. for a database column is the classic lone surrogate factory. Check the last unit; if it's in D800, DBFF, drop it.
Reversing a string with. Reverses code units, turning every surrogate pair into a garbage low high sequence. (And even code point reversal breaks combining marks, Lesson 5.)
Regex without. A non u matches one code unit, so is false; character classes like without are parsed as ranges over surrogate halves and match nonsense.
Assuming indexes by code point. The index is still in code units; only the return value is a code point. returns 0xDE00 (the lone low surrogate), not 'x'. Iterate with for.of if you want point wise traversal.
Confusing surrogate pairs (UTF 16 mechanics) with combining sequences (Unicode semantics). Surrogates are an encoding artifact that normalization (Lesson 6) neither creates nor removes; é as two code points is a different phenomenon on a different layer.
Letting ill formed strings cross a boundary silently. Every TextEncoder/Buffer/serializer substitutes U+FFFD without telling you. Decide reject or repair explicitly at the edge.

Terms used.
UCS 2, the obsolete fixed width 16 bit encoding; UTF 16's ancestor, BMP only.
UTF 16, variable width encoding form: 1 code unit for BMP scalars, 2 (a surrogate pair) for supplementary.
Code unit, the atomic chunk of an encoding form; 16 bits in UTF 16, 8 in UTF 8.
High/low surrogate, code points U+D800, DBFF / U+DC00, DFFF, reserved forever; meaningful only as a pair in UTF 16.
Surrogate pair, high+low unit sequence encoding one supplementary code point via.
Unicode scalar value, any code point except surrogates; the only things well formed encodings may encode.
Lone surrogate, a surrogate code unit without its partner; makes a string ill formed.
Ill formed string, a code unit sequence that is not valid UTF 16; representable in JS/Java memory but not in interchange.
U+FFFD (REPLACEMENT CHARACTER), the substitute encoders/decoders emit for unencodable or undecodable input.
WTF 8 / CESU 8, non standard UTF 8 relatives that tolerate lone surrogates / encode supplementary characters as surrogate pair UTF 8; internal use and legacy formats respectively.

Going deeper.
The Unicode Standard, Core Specification, Chapter 3 (Conformance), definitions D71, D91: code units, encoding forms, well formedness, and the formal UTF 16 bit distribution table. The normative source for everything in this lesson.
Unicode FAQ: "UTF 8, UTF 16, UTF 32 & BOM" (unicode.org), the standard's own plain language treatment of surrogate mechanics and the UCS 2 becomes UTF 16 transition.
ECMAScript Language Specification, "ECMAScript Language Types, The String Type", the sentence that defines JS strings as sequences of 16 bit unsigned integers with no well formedness requirement; also the String.prototype.isWellFormed / toWellFormed entries (ES2024).
Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets (No Excuses!)" (2003), the classic developer wake up call; its "there is no such thing as plain text" thesis anchors this whole guide.
Mathias Bynens, "JavaScript has a Unicode problem" (2013), the definitive tour of JS's code unit APIs, astral plane failures, and the ES6 fixes; the practical companion to this lesson.
Simon Sapin, "The WTF 8 encoding", short spec explaining exactly why lossless serialization of potentially ill formed UTF 16 strings requires stepping outside standard UTF 8.

Check yourself.
From memory: encode U+1F4A9 to a UTF 16 surrogate pair, showing the subtract split add steps.
Why does Unicode's codespace end at exactly U+10FFFF, and what does that have to do with this lesson?
is 2 and is not an error. What is, why is it legal in JS, and what happens if you pass it to TextEncoder?
You see the code unit at a random offset in a UTF 16 stream. What do you know immediately, and what do you do to find the character boundary?
Name the two JS API "layers" for strings and give two members of each.

Answers
0x1F4A9 − 0x10000 = 0xF4A9 = (20 bits). High 10 bits = 0x3D becomes 0xD800 + 0x3D = 0xD83D. Low 10 bits = 0xA9 becomes 0xDC00 + 0xA9 = 0xDCA9. Pair.
Surrogate pairs can address exactly 1,024 no 1,024 = 1,048,576 supplementary code points, 16 planes beyond the BMP. Anything past U+10FFFF would be unreachable in UTF 16, so the codespace was capped there. UTF 16's mechanics define Unicode's size.
is a lone high surrogate, legal because the ECMAScript spec defines strings as arbitrary 16 bit code unit sequences with no well formedness requirement. TextEncoder cannot encode a non scalar, so it emits U+FFFD's UTF 8 bytes, silently corrupting the data.
0xDC37 is in DC00, DFFF, so it is a low surrogate: you are looking at the second unit of a pair (or at ill formed data). Back up one unit; if the previous unit is in D800, DBFF, the pair starts there and you decode it; if not, the stream is ill formed at this point.
The 1995 code unit layer: length, /charAt, charCodeAt, slice/substring, non u regexes. The 2015+ code point layer: codePointAt, String.fromCodePoint, the string iterator (for.of, spread), escapes, // regex flags, and (ES2024) isWellFormed/toWellFormed.

TL;DR.
UTF 16 is UCS 2's compatibility patch: BMP scalars are one 16 bit code unit; everything above U+FFFF is a surrogate pair.
Encode: subtract 0x10000, split the 20 bits into two 10 bit halves, add 0xD800 (high) and 0xDC00 (low). 😀 U+1F600 becomes.
Decode. Every code unit self identifies its role by range in one comparison.
1,024 no 1,024 pairs = 1,048,576 supplementary code points, the arithmetic reason Unicode stops at U+10FFFF.
JS, Java, and C strings are code unit sequences, indexing, slice, and charCodeAt count/address units, so.
The code point layer, for.of, spread, codePointAt, String.fromCodePoint, regexes, fixes the surrogate lie (but not the grapheme lie; that's Lesson 5).
slice/charAt/ at unit indices can sever pairs, producing lone surrogates, legal in memory, ill formed for interchange.
At boundaries, lone surrogates become U+FFFD (TextEncoder), escapes (JSON.stringify), or errors, silently, unless you check isWellFormed / repair with toWellFormed.
Never truncate, reverse, or measure user visible text in code units.
Architecture reality: UTF 8 on the wire, UTF 16 in legacy runtime memory, you live at the transcoding boundary.


Part 9. Grapheme Clusters.

Grapheme Clusters.
Text has four different lengths at once, bytes, code units, code points, graphemes, and every operation that "moves through" a string must pick the right ruler or it will cut characters in half.

Tier: 5/10 Grapheme Reality Lesson handle:

Intuition.

Imagine a freight train. You can measure it four ways:
Bolts, every fastener holding the train together. Thousands of them. (Bytes.)
Wheels, a coarser unit, but still hardware. (Code units.)
Cars, the individually numbered units the railroad tracks in its inventory. (Code points.)
Shipments, what the customer thinks the train carries. One shipment might span three coupled cars: a tractor on one flatbed, its trailer on the next, a "do not separate" placard linking them. (Grapheme clusters.)

If you're told "split the train in half," splitting by bolts destroys a wheel. Splitting by wheels tips over a car. Splitting by cars separates a tractor from its trailer, the shipment arrives broken even though every car is intact.

That's exactly what happens when you truncate a string at 20 "characters" using str.length in JavaScript, or slice at a byte offset in a UTF 8 buffer, or reverse a string code point by code point. Each lower level ruler is valid for its own layer, byte counts for storage, code units for the language's string API, code points for Unicode algorithms, but the moment your operation is about what a human perceives as one character (cursor movement, backspace, character counting, truncation with an ellipsis, reversal), only the top ruler is safe. Unicode calls that top unit the grapheme cluster, and it has an actual spec, you don't get to eyeball it.

The previous rungs built the lower layers: Lesson 1 gave you bytes, Lesson 3 gave you UTF 8's byte sequences, Lesson 4 gave you UTF 16 code units and surrogate pairs. This rung stacks the final layer on top and, more importantly, gives you the decision rule for which layer each operation belongs to.

What's actually happening.

The four rulers, precisely defined.

For any Unicode string, there are four defensible answers to "how long is it?":
Bytes, the length of the string's serialized form in a specific encoding. The same string has different byte lengths in UTF 8 vs UTF 16 vs UTF 32. Byte length is a property of (string, encoding), never of the string alone.
Code units, the atoms of a specific encoding form: 8 bit units in UTF 8, 16 bit units in UTF 16, 32 bit units in UTF 32. This is what most legacy string APIs count. JavaScript's, Java's, and C 's String.Length all count UTF 16 code units.
Code points, the Unicode scalar values themselves, encoding independent., and so on. Python 3's len counts these. Rust's iterates them.
Extended grapheme clusters, "user perceived characters," as defined by the rules in Unicode Standard Annex number 29 (Unicode Text Segmentation). This is what a user believes one press of the arrow key should traverse and one press of backspace should delete.

The crucial mental shift: none of these is "the real length." They are answers to four different questions:

This table is the lesson: four questions, four rulers, pick by question, not by habit.

One string, four measurements.

Take the string where the is stored decomposed (NFD, from Lesson 6's territory but we only need the fact): i followed by. Let's measure every piece. All byte/unit arithmetic below follows directly from the UTF 8 rules of Lesson 3 (1 byte below U+0080, 2 bytes to U+07FF, 3 bytes to U+FFFF, 4 bytes above) and the surrogate rules of Lesson 4 (BMP = 1 UTF 16 unit, astral = 2).

Piece 1: (decomposed), 6 code points

Bytes (UTF 8): 7. Code units (UTF 16): 6. Code points: 6. Graphemes: 5, because fuses into one user perceived. UAX number 29's rule here (GB9) says: never break before a character with Grapheme Extend, combining marks glue to whatever precedes them.

Piece 2, the US flag, 2 code points

Bytes: 8. Code units: 4. Code points: 2. Graphemes: 1. Flags are pairs of regional indicator code points; UAX number 29 (rule GB12/GB13) joins regional indicators in pairs. Lesson 8 dissects flags fully, here they're just Exhibit B for "code points ≠ characters."

Piece 3, family emoji, 7 code points

Bytes: 4+3+4+3+4+3+4 = 25. Code units: 2+1+2+1+2+1+2 = 11. Code points: 7. Graphemes: 1, the ZERO WIDTH JOINER (U+200D) welds emoji into a single cluster (UAX number 29 rule GB11), and fonts that support the sequence render one glyph.

Totals for (including the space, and no space between flag and family):

Four rulers, four honest answers: 41, 22, 16, 8. Ask a JavaScript developer, a Python developer, a DBA, and the end user "how long is this string?" and they will all disagree, and all be right for their layer.

One string, four layers: each layer is a lossless regrouping of the one below, and each layer has operations that belong to it alone.

Where the grapheme rules come from: UAX number 29.

"User perceived character" sounds hopelessly subjective, but Unicode pins it down mechanically. UAX number 29 defines extended grapheme cluster boundaries as a set of numbered rules (GB1, GB999) evaluated between every pair of adjacent code points, driven by a Grapheme Cluster Break property assigned to every code point in the Unicode Character Database. The flavor of the main rules:
GB3: Don't break between CR and LF, is one cluster.
GB6, GB8: Don't break inside Hangul syllable sequences, the jamo (U+1100, U+1161, U+11A8) form one cluster, the syllable 각, even without precomposition. Three code points, one grapheme.
GB9/GB9a: Don't break before extending characters (combining marks) or spacing marks, this is the rule, and also why a Devanagari consonant plus its vowel sign stays together.
GB11: Don't break within emoji ZWJ sequences (extended pictographic + ZWJ + extended pictographic).
GB12/GB13: Don't break between the first and second regional indicator of a pair, flags.
GB999: Otherwise, break everywhere.

Two consequences matter for engineering:

First, grapheme segmentation requires Unicode property data. You cannot compute cluster boundaries from byte patterns or arithmetic the way you could decode UTF 8 by hand in Lesson 3. You need tables. That's why "just iterate carefully" is not a substitute for a real segmenter, use Intl.Segmenter (JavaScript), ICU BreakIterator (C/C++/Java), Swift's native Character, or the crate (Rust). Python's built in len/slicing is code point level; for graphemes you need a third party library such as regex (with ) or grapheme.

Second, the rules evolve. Grapheme cluster boundaries are not stable across Unicode versions, the Unicode Consortium explicitly does not guarantee that. Emoji ZWJ handling reshaped the rules in the late 2010s, and newer versions refined clustering for Indic conjuncts (e.g., Devanagari क्षि can segment differently depending on the Unicode version your library implements). Engineering consequence: never persist grapheme indices as durable references into text (store byte or code point offsets plus the text itself), and don't expect two systems on different Unicode versions to always agree on cluster counts for exotic sequences.
Common misconception: "Code points are the real characters, once I handle surrogate pairs correctly, I'm iterating characters." No. Code points are the third ruler, not the fourth. Iterating code points correctly (e.g., in JavaScript) fixes the surrogate pair lie from Lesson 4 but still splits into i + combining mark, splits every flag into two regional indicators, and shatters a family emoji into seven pieces. Handling surrogates gets you from ruler 2 to ruler 3. Only UAX number 29 segmentation gets you to ruler 4.

Why the classic operations break.

Reversal. The famous interview answer reverses UTF 16 code units, it tears surrogate pairs apart and produces ill formed strings (Lesson 4's lone surrogates, rendered as �). The "fixed" version reverses code points, no lone surrogates, but now (NFD) reverses to something where U+0308 precedes the i and therefore lands on the v: you get style diacritic migration, the umlaut jumps to a different letter. And reverses to. which is the flag of Suriname. Only reversing the grapheme sequence preserves what a human would call "the same characters, backwards." (Real systems rarely need reversal, but it's the perfect unit test for whether a codebase understands its rulers.)

Truncation. "Show the first 20 characters and an ellipsis." Truncate at 20 UTF 16 units and you can cut a surrogate pair in half, the string now ends in a lone surrogate, which is ill formed UTF 16; serializing it to well formed UTF 8 forces replacement (U+FFFD �), and some APIs will reject the string outright. Truncate at 20 code points and you can cut between a base and its combining mark (the accent silently vanishes or attaches to the ellipsis), or mid ZWJ sequence (family of four becomes woman + woman + girl, boy deleted, a meaning changing edit, not just cosmetic). Truncate at 20 graphemes and the result is always well formed and always ends on a whole user perceived character.

Cursor movement and backspace. When the user presses becomes the cursor must jump one grapheme, not one code unit, otherwise the cursor visibly lands "inside" an emoji and the next keystroke corrupts it. Backspace is subtler and platform divergent by design choice: most editors delete a whole grapheme per backspace for European scripts (one backspace kills even if stored as two code points), but many input systems for other scripts, and many terminals, delete code point by code point, e.g., backspacing a Korean syllable mid composition removes the last jamo, not the whole syllable, because that matches how the user typed it. The point isn't that one behavior is universally right; the point is that this is a deliberate segmentation decision, and code unit backspace is always wrong.

Length limits and counting. Twitter famously counts a tweet's length in NFC code points (with URL and CJK range special casing) rather than bytes or UTF 16 units, because billing users different amounts of "length" for depending on normalization form, or charging 2 for every emoji, felt broken. Databases meanwhile enforce limits in bytes (a in MySQL's utf8mb4 can hold as few as 63 four byte emoji characters. measured in code points, fewer still in graphemes). A form that validates "max 100 characters" in the browser using graphemes, against a backend that enforces 100 bytes, will accept input the database rejects. Length validation must name its ruler, end to end.

The decision rule: classify the operation by whose reality it lives in, the disk's, the runtime's, Unicode's, or the user's, and the ruler falls out.

What your language hands you by default.

Swift is the outlier that made ruler 4 the default: a Swift Character is an extended grapheme cluster, and consequently Swift strings don't support O(1) integer subscripting, an honest admission that "the nth character" is a linear scan question. Every other mainstream language defaults to ruler 1, 2, or 3 for historical reasons, and it's on you to reach for the segmenter when the operation is user facing.

Note the trap hidden in this table: the same source code idea ("loop over the string, take the first n") means UTF 16 units in JavaScript, code points in Python, and bytes in Go. Porting string handling code between languages without re deriving the ruler is a classic source of off by a layer bugs.

The workflow (copy this).

When you touch any string operation involving position, length, or per character iteration:
Name the operation's layer out loud. Storage/wire becomes bytes. API offset becomes code units. Unicode algorithm becomes code points. User perceived becomes graphemes. Write the ruler into the variable name or the comment: maxBytes. Ambiguous names like maxLength are the bug's front door.
Check what your language's defaults count (table above). Assume nothing when switching languages.
For user facing operations, use a real segmenter. JavaScript: and iterate the segments. Never regex your way to cluster boundaries by hand (with the narrow exception of an engine provided ).
For storage limits, measure encoded bytes: in JS, in Python, and if you must truncate to a byte budget, truncate at a grapheme boundary whose byte offset fits (walk graphemes, accumulate encoded byte lengths, stop before exceeding the budget). Never slice the byte array directly.
Keep validation rulers consistent end to end. If the DB enforces bytes, the frontend counter must measure bytes (of the same encoding!), not graphemes, or the backend limit must be provisioned as in UTF 8 so no code point valid input can overflow it.
Never persist grapheme indices as long lived references into text; segmentation rules shift across Unicode versions. Persist byte or code point offsets alongside the exact text they index into.
Test with the hostile trio: a decomposed accent (i + U+0308), a flag (two regional indicators), and a ZWJ family emoji. If reversal, truncation, and counting survive those three, most real world text will pass.

Produce the artifact.

Build, a measurement and safe truncation tool that proves you can operate at all four layers (Node 16+; Intl.Segmenter ships with V8's ICU).

Requirements:
A function returning using, respectively, s.length, and a count of Intl.Segmenter grapheme segments.
A function that returns the first n grapheme clusters (concatenate the first n segments, do not slice by index).
A function that returns the longest grapheme boundary prefix whose UTF 8 encoding is ≤ maxBytes (walk segments, accumulating encoded lengths).
A demo run over exactly these strings, built as, and the combined, printed as a table.

Acceptance criteria (verify each):
prints, matching the hand computation in this lesson. If any number differs, one of us is wrong; find out which by re deriving the byte counts with Lesson 3's rules.
returns the intact family emoji, not a lone woman.
returns (the single grapheme needs 25 bytes, it must not be split), and returns.
Naive comparison: print next to your truncateGraphemes result and observe the � or lone woman damage the naive slice causes.

Keep the finished script; Lesson 8 will reuse it to dissect emoji sequences byte by byte.

Pitfalls.
Fixing surrogates and declaring victory. Moving from / to spread/for.of upgrades you from code units to code points, and people stop there because emoji without modifiers now work. Flags, skin tones, ZWJ sequences, and decomposed accents still break. Ruler 3 is not ruler 4.
Validating with one ruler, enforcing with another. Frontend counts graphemes, backend counts code points, database enforces bytes. Users with names like (decomposed) or emoji in bios hit "invalid input" errors nobody can reproduce with ASCII test data.
Hand rolling segmentation. "A grapheme is a base character plus following combining marks" is maybe 80% of UAX number 29 and fails on exactly the inputs users care about: Hangul jamo, flags, ZWJ emoji, CRLF. Use the platform segmenter.
Assuming grapheme = rendered width. One grapheme is not one terminal column or one pixel width unit: CJK graphemes are typically double width in terminals, and proportional fonts make width a rendering question entirely. Grapheme count is the right ruler for editing semantics, not layout.
Persisting grapheme indices. Cluster boundaries can shift between Unicode versions; an annotation stored as "graphemes 10, 14" may point at different text after a library upgrade. Store byte or code point offsets with the text snapshot.
Forgetting that byte length depends on the encoding. "The string is 41 bytes" is meaningless without "in UTF 8." The same example string is 44 bytes in UTF 16 (22 units no 2), before any BOM.
Performance naivety in the other direction. Grapheme iteration is table driven and linear; don't run a segmenter over megabytes of machine generated ASCII logs to count "characters" when byte count is both correct and free. The four ruler discipline cuts both ways: user facing becomes graphemes, machine facing becomes cheaper rulers.

Terms used.
Grapheme cluster (extended grapheme cluster): a sequence of one or more code points that a user perceives as a single character, as delimited by the boundary rules of UAX number 29.
UAX number 29: Unicode Standard Annex number 29, Unicode Text Segmentation, defines grapheme, word, and sentence boundary rules.
Grapheme Cluster Break property: the per code point classification (Extend, ZWJ, Regional Indicator, L/V/T for Hangul, etc.) that drives the boundary rules.
Combining mark: a code point (e.g., U+0308 COMBINING DIAERESIS) that modifies the preceding base character and never stands alone visually.
ZWJ (Zero Width Joiner, U+200D): an invisible code point that requests fusion of adjacent characters; the glue inside multi person emoji.
Regional indicator: one of 26 code points (U+1F1E6, U+1F1FF) used in pairs to encode flag emoji.
Code unit / code point: the encoding form atom (8/16/32 bit) vs. the abstract Unicode scalar number, rulers 2 and 3 (Lessons 4 and 2).
Segmenter: a library implementing UAX number 29 boundary rules (Intl.Segmenter, ICU BreakIterator, ).

Going deeper.
Unicode Standard Annex number 29, "Unicode Text Segmentation" (unicode.org/reports/tr29), the normative grapheme/word/sentence boundary rules; read the grapheme cluster boundary rule table (GB1, GB999) at least once in full.
The Unicode Standard, Core Specification, Chapter 2 ("General Structure"), where the abstract character / encoded character / glyph distinctions this ladder relies on are laid out.
Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets (No Excuses!)" (2003), predates emoji ZWJ chaos but nails the "there is no plain text" mindset that this lesson extends upward from code points to graphemes.
Manish Goregaokar, "Breaking Our Latin 1 Assumptions" and "Let's Stop Ascribing Meaning to Code Points", sharp essays from the author of Rust's on exactly the ruler confusion this lesson targets.
Swift documentation, "Strings and Characters", the clearest mainstream language articulation of grapheme first string design, and honest about the costs (no integer subscripting).
UTS number 51, "Unicode Emoji", the emoji sequence side of clustering; the deep dive comes in Lesson 8.

Check yourself.
A string containing exactly one family ZWJ emoji is measured by all four rulers. Give all four numbers (UTF 8 bytes, UTF 16 code units, code points, graphemes) and show the arithmetic.
never produces lone surrogates, so why is it still wrong for stored in decomposed form, and what does the output look like?
Why can't you compute grapheme cluster boundaries with pure byte or code point level arithmetic, the way you decoded UTF 8 in Lesson 3? What extra input does the algorithm need?
Your frontend limits a bio to "200 characters" by grapheme count; the column is MySQL (200 code points. encoded, with byte capacity for them). Describe a user input that passes the frontend and could still be mangled or rejected, and name the two rulers in conflict.
Why is it unsafe to store "the annotation covers graphemes 3 through 7 of this document" in a database that will outlive your current ICU version?

Answers
Code points: 7 (4 person emoji + 3 ZWJs). UTF 16 units: each person emoji is astral becomes surrogate pair (2 units), ZWJ is BMP (1 unit): 4 no 2 + 3 no 1 = 11. UTF 8 bytes: astral code points are 4 bytes, ZWJ (U+200D, 3 byte range) is 3: 4 no 4 + 3 no 3 = 25. Graphemes: 1, GB11 forbids breaking within an emoji ZWJ sequence.
Spread iterates code points, so surrogate pairs stay intact, but decomposed is two code points (i, U+0308). Reversal makes U+0308 land after a different base letter (it follows v in the reversed order. attaching the diaeresis to the wrong letter), so the output reads like, accents migrate. Combining marks must travel with their base, which only grapheme level reversal guarantees.
Boundary decisions depend on each code point's Grapheme Cluster Break property (Extend, ZWJ, Regional Indicator, Hangul L/V/T.), which is arbitrary per character data from the Unicode Character Database, there's no arithmetic pattern in the code point values that encodes it. You need property tables (a segmenter library), not bit tricks.
Any 200 grapheme bio containing multi code point clusters: e.g., 200 family emoji = 200 graphemes but 1,400 code points, far over the column's 200 code point limit, so the insert fails or truncates mid cluster. Rulers in conflict: graphemes (frontend) vs. code points/bytes (database).
Grapheme cluster boundaries are not guaranteed stable across Unicode versions, rules and character properties change (emoji ZWJ handling, Indic conjunct clustering). After a library upgrade, "graphemes 3, 7" can denote different underlying code points. Durable references should use byte or code point offsets bound to the exact stored text.

TL;DR.
Every string has four lengths at once: bytes (per encoding), code units (per encoding form / language API), code points (Unicode scalars), graphemes (user perceived characters per UAX number 29). None is "the" length.
Worked anchor: (decomposed) = 41 UTF 8 bytes / 22 UTF 16 units / 16 code points / 8 graphemes.
Pick the ruler by the operation's layer: storage becomes bytes; API offsets becomes code units; Unicode algorithms becomes code points; cursor/backspace/truncate/reverse/count for humans becomes graphemes.
Fixing surrogate pairs only gets you to code points, flags, ZWJ emoji, Hangul jamo, and combining marks still require UAX number 29 segmentation.
Grapheme boundaries come from per code point property tables, so use a real segmenter (Intl.Segmenter, ICU, ), never hand roll.
Truncate at grapheme boundaries even when the budget is in bytes: walk clusters, accumulate encoded sizes, stop before the limit.
Keep one ruler consistent across frontend validation, backend validation, and storage limits, or provision the stricter layer for the worst case.
Don't persist grapheme indices long term; boundaries can shift across Unicode versions. Store byte/code point offsets with the text.
Grapheme count ≠ display width; layout is a rendering question.
Test everything with the hostile trio: decomposed accent, flag pair, ZWJ family.


Part 10. Normalization Nfc Nfd.

Normalization: NFC and Friends.
Unicode gives some characters more than one valid spelling; normalization picks one spelling so that equal looking strings are actually equal.

Tier: 6/10 Normal Forms Lesson handle:

Intuition.

Think of street addresses. "42 W. Main St.", "42 West Main Street", and "42 w main street" all point at the same house. If your database stores whichever spelling each person typed, then "find all orders shipped to this house" silently fails, string equality says these are three different addresses. The fix in the postal world is address canonicalization: run every address through a formatter that produces one blessed spelling, then compare the blessed spellings.

Unicode has exactly this problem, baked into the standard on purpose. The character can legitimately be written two ways:
as one code point: U+00E9 LATIN SMALL LETTER E WITH ACUTE (the precomposed form), or
as two code points: U+0065 LATIN SMALL LETTER E followed by U+0301 COMBINING ACUTE ACCENT (the decomposed form).

Both render identically. Both are correct Unicode. And is false when one side is precomposed and the other is decomposed, because string equality in every mainstream language compares code units, not meanings. Normalization is the address formatter: a deterministic function that maps every string in an equivalence class to one canonical representative, so that "same text" and "same bytes" line up again.

Why does Unicode allow duplicate spellings at all? Because rung 2's history demanded it. Unicode promised round trip compatibility with the legacy encodings that preceded it. Latin 1 had a precomposed at 0xE9, so Unicode needed U+00E9. But the combining mark system (base letter + accents stacked on) is the general mechanism, it's what lets Unicode support thousands of letter plus diacritic combinations, including ones nobody pre assigned a code point for. Two mechanisms, one visual result, duplicates forever. The standard's answer is not "we'll remove the duplicates" (stability rules forbid that) but "here are four algorithms for collapsing them."

What's actually happening.

Two kinds of "the same".

Unicode defines two distinct equivalence relations, and the entire NFC/NFD/NFKC/NFKD naming scheme falls out of which relation you use and which direction you go.

Canonical equivalence: two sequences are canonically equivalent when they represent the same abstract character and should be indistinguishable in appearance and meaning. U+00E9 vs U+0065 U+0301 is the classic pair. Another: U+212B ANGSTROM SIGN is canonically equivalent to U+00C5 LATIN CAPITAL LETTER A WITH RING ABOVE, the Ångström sign got its own code point for legacy round trip reasons, but it is the letter Å. Canonical equivalence is safe to collapse everywhere: no information any user cares about is lost.

Compatibility equivalence: two sequences represent the same underlying character but may differ in appearance, formatting, or usage. U+FB01 LATIN SMALL LIGATURE FI  is compatibility equivalent to the two letters fi. U+00B2 SUPERSCRIPT TWO  is compatibility equivalent to plain. U+2460 CIRCLED DIGIT ONE  is compatibility equivalent to. Collapsing these loses information: and x2 do not mean the same thing in a physics paper. Compatibility equivalence is a one way, lossy flattening you apply only when you deliberately want looser matching.

Every code point may carry a decomposition mapping in the Unicode Character Database: canonical decompositions (U+00E9 becomes U+0065 U+0301; U+212B becomes U+00C5) and compatibility decompositions (U+FB01 becomes f i, tagged; U+00B2 becomes, tagged ). The four normal forms are built from these mappings.

The four forms.

Mnemonics: D = Decomposed, C = Composed, K = Kompatibility (C was taken). NFC and NFD are interchangeable in information content, you can convert between them freely. NFKC and NFKD destroy formatting distinctions permanently; there is no "de normalize."

The four normal forms are two decisions: which decomposition table you use (canonical vs compatibility), and whether you recompose afterward.

The algorithm, honestly.

All four forms share the same skeleton:

Step 1, Full decomposition. Replace every code point with its decomposition mapping, recursively, until nothing decomposes further. For NFD/NFC use only canonical mappings; for NFKD/NFKC use canonical and compatibility mappings. Hangul syllables (like 한 U+D55C) decompose algorithmically into their component jamo rather than via table lookup, the standard gives an arithmetic formula because listing all eleven thousand plus syllables would be silly.

Step 2, Canonical ordering. Here's the subtlety most explanations skip. When a base letter carries multiple combining marks, the marks can arrive in different orders. (e with circumflex and dot below, used in Vietnamese) could be typed as e + circumflex + dot below or e + dot below + circumflex. Are those the same? Visually yes, the circumflex goes above, the dot goes below; they don't interact. Unicode assigns every code point a Canonical Combining Class (ccc), a number from 0 to 254. Base characters have ccc = 0. Marks that attach below get classes like 220 (U+0323 COMBINING DOT BELOW); marks above get 230 (U+0301 acute, U+0302 circumflex). Canonical ordering does a stable sort of each run of nonzero ccc marks by their class number. Marks with different classes get a defined order (they can't visually interfere, so order is arbitrary but must be fixed); marks with the same class keep their input order (they stack, and stacking order is meaningful, two accents above a letter render in sequence).

So NFD of, regardless of typing order, is always:

Dot below sorts before circumflex because 220 230. This step is why normalization solves not just "precomposed vs decomposed" but also "same marks, different order."

Step 3, Canonical composition (NFC/NFKC only). Walk the decomposed, sorted sequence and greedily recombine base + mark pairs back into precomposed code points, wherever a primary composite exists. e + circumflex + dot below. the algorithm pairs the base with each following mark that isn't "blocked" by an intervening mark of the same class, checking the composition table each time. For the end result is the single code point U+1EC7 LATIN SMALL LETTER E WITH CIRCUMFLEX AND DOT BELOW, because Vietnamese precomposed letters exist in Unicode. Some decompositions are deliberately excluded from recomposition (the composition exclusion list): singletons like U+212B ANGSTROM SIGN never come back, NFC of U+212B is U+00C5, not U+212B. That's the point: one representative per equivalence class.

A worked byte level example.

Take the string and trace it through both lossless forms, down to UTF 8 bytes (rung 3 skills assumed):

NFC, 4 code points, 5 bytes:

NFD, 5 code points, 6 bytes:

Same text. Different lengths by every ruler you own: code point count differs (4 vs 5), UTF 8 byte count differs (5 vs 6), UTF 16 code unit count differs (4 vs 5). A SHA 256 of the two differs completely. A B tree index sees two distinct keys. A unique constraint on username happily admits both. If you remember one image from this lesson, make it those two byte dumps: this is the same word.

Now the lossy forms, on a nastier input: (ligature fi + l + e + superscript two):

NFC leaves and alone; NFKC flattens them to fi and. Whether that's a bug or a feature depends entirely on what the string is for, which is the architectural question the next section answers.

Two more compatibility flattenings worth having in your head, because they show up in real bug reports:
U+00BD VULGAR FRACTION ONE HALF  becomes NFKD gives + U+2044 FRACTION SLASH +, note it's the fraction slash, not ASCII.
The mathematical styled alphabets, e.g. U+1D56C MATHEMATICAL BOLD FRAKTUR CAPITAL A becomes A under NFKC. This is why NFKC is a spoofing defense tool: NFKC folds to paypal. (Full homoglyph treatment is rung 10; note here only that NFKC catches the lookalikes Unicode formally declared equivalent, and none of the ones it didn't, Cyrillic vs Latin a survives NFKC untouched.)

Properties you can lean on.
Idempotence: for all four forms. Normalizing twice is wasteful but harmless.
Uniqueness: two strings are canonically equivalent iff their NFD forms (equivalently, NFC forms) are code point identical. Normalization is the equality test for canonical equivalence.
Stability: Unicode's normalization stability policy guarantees that a string containing only assigned code points, once normalized, stays normalized under all future Unicode versions. Your NFC normalized database column will not rot when the Unicode version ticks over. (Strings containing unassigned code points can change once those code points get assigned, one more reason not to store them.)
Not closed under concatenation: is not necessarily NFC. Concatenate (NFC) with (NFC, a lone combining acute is its own normal form) and you get e + U+0301, whose NFC is U+00E9. If you build strings from normalized pieces and the joint matters, re normalize the result.
Most real text is already NFC. Keyboards, IMEs, and web content overwhelmingly produce NFC already, which is why the W3C recommends NFC for content interchange and why normalizing at boundaries is cheap in practice, the common case is a fast verify only scan. The famous exception: Apple's HFS+ filesystem stored filenames in a decomposed (NFD variant) form, so filenames that crossed from a Mac, via git repos, rsync, zip files, arrived decomposed and collided with composed spellings elsewhere. (APFS relaxed this, but decomposed filenames from that era still circulate in git histories and archives.)
Common misconception: "Normalization makes strings that look the same compare equal." No, it makes strings that are canonically or compatibility equivalent compare equal, which is a much narrower promise. Cyrillic (U+0430) and Latin a (U+0061) look pixel identical in most fonts and are equivalent under no normalization form, they are different letters in different scripts, and NFC/NFKC will never merge them. Normalization also does nothing about case (A vs a) or whitespace variants. Equality of appearance is the confusables problem (rung 10); equality of casing is case folding (rung 7). Normalization only collapses Unicode's own declared duplicate spellings.

Where in the system to normalize.

This is the part interviews and production incidents actually hinge on. The four forms are mechanical; the judgment call is placement.

The rule: normalize at trust and storage boundaries, to NFC, once, and treat normalization form as part of your data contract.

Identifiers get the lossy hammer (NFKC) at validation time; content gets the lossless one (NFC) at the storage boundary; after the boundary, plain byte comparison is correct.

Reasoning for each edge of that flowchart:
NFC for content because it's lossless, it's what most input already is, it's the W3C's recommendation for the web, and it's the compact form (nice for storage and for indexes). NFD is the right internal form for some text processing pipelines, stripping accents for search is trivial in NFD (decompose, drop the combining marks, though know this is a blunt instrument that's wrong for some languages), but decompose internally and transiently; store NFC.
NFKC for identifiers because for a username or hostname, the formatting distinctions compatibility equivalence preserves are pure attack surface: you do not want and file to be two different registered usernames, or admin and to coexist. This is the direction the standards point: UAX number 31 (identifiers) and the IETF PRECIS framework (RFC 8264) both build identifier profiles on NFKC or NFC plus case folding and character class restrictions. Don't invent your own identifier profile; adopt one.
Never NFKC content. A physics forum that NFKC normalizes posts turns into, into H, and every carefully typed list into digits. Lossy normalization of user prose is data corruption with a standards document attached.
Normalize before you hash, sign, or index, and pin the form. A signature over the NFD bytes will not verify against the NFC bytes of the "same" text. Any system that hashes text (dedup, content addressing, signatures, cache keys) must declare a normalization form as part of the format, or equality becomes platform dependent (thanks, macOS filenames).
Don't normalize on every comparison as a lifestyle. Normalizing lazily at each compare site means (a) you pay repeatedly, (b) you will miss a site, and (c) your stored bytes still collide or not unpredictably at the database layer, where unique indexes compare bytes, not equivalence classes. Push it to the boundary; make the interior of the system a normalized zone where is trustworthy.
Databases are boundary components too. If the application normalizes but a second writer (a migration script, another service, a manual INSERT) doesn't, the invariant is fiction. Enforce at the schema edge if your stack allows (a CHECK/trigger, or a generated normalized column that carries the unique index), or at minimum funnel all writes through the normalizing layer.

In code, the primitive is everywhere and cheap to reach: JavaScript (default is NFC), Python, Java, ICU's Normalizer2 for C/C++ and everything else. The hard part was never calling the function; it was deciding who calls it, where, with which form, and writing that decision down.

The workflow (copy this).

When you're designing or auditing a system's text handling, run this procedure:
Inventory the string classes. List every kind of string the system stores or compares: usernames, emails, file paths, search queries, document bodies, tags, URLs. For each, label it identifier (matched for security/uniqueness) or content (displayed to humans, meaning preserved).
Assign a form per class. Content becomes NFC. Identifiers becomes an NFKC based profile (UAX number 31 / PRECIS style: NFKC + case fold + reject disallowed characters), applied at validation. Write the assignment into the data contract / schema docs.
Find the boundaries. Every ingress: HTTP handlers, message consumers, file importers, CLI args, filenames from the OS. Normalization happens exactly there, after decoding bytes to a string (rung 1's job), before any validation, storage, or comparison.
Verify with a hostile fixture set. Build a test fixture file containing: both ways, with marks in both orders, three ways (U+00C5, U+212B, A + U+030A), a Hangul syllable precomposed and as jamo, and a fullwidth. Assert: content paths preserve; identifier paths reject or fold everything to one canonical registrant; equality and uniqueness hold across all spellings of the same text.
Audit the hash/sign/index sites. grep for hashing, signing, cache key construction, and unique indexes over text columns. Each one must be downstream of normalization or perform it explicitly. Any that aren't are latent duplicate key or verification failure bugs.
Check the concatenation seams. Anywhere normalized fragments are joined and the result is re compared or re hashed, re normalize the joint.
Interrogate legacy data. Existing rows predate the policy. Write a one off scan: SELECT rows where (via a script if the DB lacks the function). Decide explicitly: migrate in place, normalize on read until rewritten, or accept and document.

Produce the artifact.

Build a normalization forensics report, a small script plus a written table proving you can predict and verify all four forms.
In any language with normalization built in (Python's unicodedata is the lowest friction choice), write a script nfc lab.py that takes a string and prints, for each of NFD/NFC/NFKD/NFKC: the code points ( per character, via unicodedata.name), the code point count, and the UTF 8 hex bytes.
Run it on this fixture set: (typed normally), (built as ), built as (marks deliberately in the wrong order), as U+212B, and built from jamo.
Before running each case, write down your prediction of the NFC and NFKC output code points. Then run and mark each prediction right or wrong. The case must show canonical reordering (dot below before circumflex in NFD) and full composition to U+1EC7 in NFC; the U+212B case must show it never returns under NFC.
Finish the report with a five line "policy for my current project" section: which string classes exist in a real system you work on, which form each gets, and at which code boundary. Name actual files/endpoints.

You've proven the rung when your predictions are right (or you can explain each miss via combining classes or composition exclusions) and the policy section names real code locations, not abstractions.

Pitfalls.
Normalizing at comparison sites instead of boundaries. You'll miss one, usually the database unique index, which compares raw bytes and cheerfully stores both spellings of the same username.
Using NFKC on content. becomes mc2, ligatures in typeset text silently unligature, becomes with a fraction slash your downstream parser has never met. NFKC is for matching, not for storage of prose.
Believing normalization solves lookalikes. It only merges what Unicode declared equivalent. Cross script homoglyphs (Cyrillic/Latin), and case variants, pass straight through. Security matching needs NFKC plus case folding plus confusable detection (rung 10).
Hashing or signing un normalized text. Same document, different platform, different digest. If a spec involving text hashing doesn't name a normalization form, that's a spec bug, file it.
Forgetting concatenation breaks the invariant. Joining two NFC strings can produce a non NFC string when the second begins with a combining mark. Rare in benign data, reliably reachable by attackers.
Assuming filenames are normalized like your data. Classic incident shape: repo cloned on a Mac, filename stored decomposed by HFS+, CI on Linux looks up the composed spelling, file "not found" while ls shows it plainly. Compare filenames normalized; never assume the OS did it for you.
Normalizing before decoding is settled. Normalization operates on code points. If you're still at the "is this UTF 8 or Latin 1?" stage (rung 1 / rung 9 territory), normalizing garbage just produces normalized garbage. Bytes becomes decode becomes normalize, in that order, always.
Treating NFC and NFD as the whole story and skipping canonical ordering. Multi accent scripts (Vietnamese, Hebrew, Arabic, polytonic Greek) hit the mark reordering path constantly. If your mental model is only "composed vs decomposed," vs will still surprise you.

Terms used.
Canonical equivalence, Unicode's relation between sequences that represent the identical abstract character and must be treated as indistinguishable (é precomposed vs decomposed).
Compatibility equivalence, the looser, lossy relation between sequences with the same underlying character but different formatting/appearance (ﬁ vs fi, ² vs 2).
Decomposition mapping, per code point data in the Unicode Character Database giving its canonical or compatibility expansion.
NFD / NFC, canonical decomposition, without / with canonical recomposition. Lossless.
NFKD / NFKC, compatibility decomposition, without / with canonical recomposition. Lossy by design.
Canonical Combining Class (ccc), the 0, 254 number driving the stable sort of combining marks; 0 marks a base/starter character.
Canonical ordering, the sort of adjacent nonzero ccc marks that makes mark order deterministic.
Composition exclusion, a code point (e.g. U+212B) whose decomposition exists but which is never re produced by composition; keeps one representative per class.
Precomposed character, a single code point encoding a base plus marks combination (U+1EC7 ệ).
Stability policy, Unicode's guarantee that normalized strings of assigned code points stay normalized in future versions.
UAX number 31 / PRECIS, the Unicode identifier spec and the IETF framework (RFC 8264) defining NFKC/NFC based profiles for usernames and similar identifiers.

Going deeper.
UAX number 15, "Unicode Normalization Forms", the normative definition of all four forms, the algorithm, and the stability guarantees. Dense but the worked examples in its tables are excellent.
The Unicode Standard, Core Specification, ch. 2 & 3, canonical/compatibility equivalence, combining classes, and the conformance requirement that processes treat canonically equivalent sequences identically.
UAX number 31, "Unicode Identifiers and Syntax" and RFC 8264 (PRECIS), the standards to copy instead of inventing your own identifier normalization policy.
W3C, "Character Model for the World Wide Web: String Matching", the web architecture view on why NFC is the interchange recommendation and where matching should happen.
Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets", the guide canon; predates deep normalization coverage but frames the encoding vs meaning split this lesson builds on.
ICU documentation, Normalizer2, the reference implementation most languages' normalizers wrap or imitate; its docs discuss the fast "quick check" path (UAX number 15's isNormalized style properties) for verifying already NFC text cheaply.

Check yourself.
Two strings render identically as, but equality returns false. Name the two likely code point sequences and the exact operation that makes them compare equal.
What does canonical ordering do, what property drives it, and why is it needed in addition to composition/decomposition?
Your product manager wants user posts normalized with NFKC "to be thorough." Give two concrete corruptions this causes, and state the correct form and placement for content.
Why does NFC(U+212B ANGSTROM SIGN) yield U+00C5 rather than staying U+212B, given that NFC is the composing form?
A signed JSON document verifies on Linux but fails verification after round tripping through a macOS checkout. Explain the mechanism and the spec level fix.

Answers
One is (decomposed), the other (precomposed ë). Applying the same normalization form to both, e.g., maps them to identical code point sequences, after which ordinary equality works.
Canonical ordering stable sorts each run of combining marks (characters with nonzero Canonical Combining Class) by their ccc value. It's needed because a base with multiple non interacting marks (dot below + circumflex) can be entered in either order; without a defined order, two canonically equivalent strings would still differ code point wise even after decomposition, and composition alone wouldn't fix it.
NFKC turns into mc2, into fi, into (fraction slash), circled numbers into digits, all silent meaning/formatting loss in user prose. Content should get NFC (lossless), applied once at the input/storage boundary; NFKC is reserved for identifier matching.
U+212B is on the composition exclusion list: its canonical decomposition (to U+00C5) is applied, but composition never re produces excluded characters. This guarantees a single representative (U+00C5) for the equivalence class, otherwise NFC would have two possible outputs for the same abstract character.
HFS+ era macOS decomposes filenames (and tooling that touched them may have propagated decomposed text), so the bytes of a path or of text incorporating it changed from NFC to NFD while remaining canonically equivalent; the signature covers bytes, so verification fails. Fix: the format/spec must pin a normalization form (typically NFC) applied immediately before hashing/signing and before verification.

TL;DR.
Unicode legally spells some characters multiple ways: precomposed (U+00E9) vs base+combining marks (U+0065 U+0301). String equality compares code units, so identical looking text can compare unequal.
Canonical equivalence = same character, safe to collapse everywhere. Compatibility equivalence = same underlying character, different formatting (ﬁ/fi, ²/2), collapsing it is lossy.
Four forms = two switches: decomposition table (canonical becomes NFD/NFC; +compatibility becomes NFKD/NFKC) no recompose or not (C vs D).
The algorithm is decompose fully becomes sort combining marks by Canonical Combining Class becomes (for C forms) recompose, skipping composition exclusions.: NFC is 4 code points / 5 UTF 8 bytes; NFD is 5 / 6. Different hashes, different index keys, same word.
Normalized forms are idempotent and stable across Unicode versions, but NOT preserved by concatenation, re normalize joins.
Policy: content becomes NFC at ingress/storage boundaries; identifiers becomes NFKC + case fold per UAX number 31/PRECIS at validation; never NFKC prose.
Normalize before hashing, signing, or unique indexing, and pin the form in the spec.
Normalization does not merge cross script homoglyphs or case variants, that's case folding (rung 7) and confusables (rung 10).
macOS HFS+ stored filenames decomposed: the canonical real world source of NFD sneaking into NFC assuming systems.


Part 11. Case Folding And Collation.

Case Folding and Collation.
Uppercasing, lowercasing, and alphabetical order are not math, they are locale dependent editorial policies, and Unicode ships the machinery (case mapping, case folding, the UCA, CLDR tailorings) to encode those policies correctly.

Tier: 7/10 Sorting & Case Lesson handle:

Intuition.

Imagine two phone books printed from the exact same list of names, one in Stockholm, one in Berlin. In the Swedish book, everyone named Öberg is near the end, because Swedish treats ö as a distinct letter that comes after z. In the German book, Öberg sits among the O's, because German treats ö as "o with decoration" (and the old German phone book tradition went further, sorting ö as if it were spelled oe). Same bytes. Same names. Two correct orderings.

That is the whole lesson in one image: alphabetical order is not a property of strings. It is a property of a reader. The string doesn't know where it sorts, any more than the word "football" knows whether it means soccer. Sorting is an opinion, and locales are the people holding it.

Casing is the same kind of opinion wearing a different hat. You think "lowercase the letter I" is a fact, until a user in Istanbul runs your code, where lowercase I is (no dot) and lowercase of the dotted capital is i. Turkish has four distinct I letters where English has two, and every "case insensitive" comparison written with English assumptions quietly breaks there.

Once you accept that casing and ordering are policies, the engineering question becomes tractable: whose policy applies, at which layer, implemented by which Unicode mechanism? This lesson gives you the three mechanisms, case mapping (for display), case folding (for comparison), and collation (for ordering), and drills the reflex of never confusing them.

What's actually happening.

Three operations that look like one.

English lets you conflate three genuinely different operations because for ASCII they happen to coincide:

For vs, all three roads lead to the same place, which is why most programmers never learn they are different roads. Outside ASCII they diverge immediately.

Case mapping: display casing, and why it's not a bijection.

The mental model to destroy first: "uppercase and lowercase are paired one to one, so." False in at least four independent ways.

1. Mapping can change the length of the string. The German sharp s ß (U+00DF) has no single character uppercase in traditional orthography, so its uppercase mapping is the two letter sequence SS:

in JavaScript returns. Now lowercase that: you get, not. Round trip broken. (Unicode does encode a capital sharp s, ẞ U+1E9E, and German orthography now permits it, but the default Unicode uppercase mapping of ß remains "SS", stability rules forbid changing it.) Ligature compatibility characters do the same thing: ﬁ (U+FB01) uppercases to the two letters FI.

2. Mapping can be context sensitive. Greek capital sigma Σ lowercases to σ normally but to final sigma ς at the end of a word: ΟΔΥΣΣΕΥΣ becomes οδυσσεύς, two different lowercase sigmas produced from identical capitals, chosen by position. These context rules live in SpecialCasing.txt, which is exactly why "just look up the lowercase in a table" is not a complete algorithm.

3. Mapping can be locale sensitive. The star exhibit is Turkish and Azerbaijani, covered in its own section below.

4. Case is not even total. Most of the world's scripts, Chinese, Japanese, Korean, Arabic, Hebrew, Thai, Devanagari, are unicameral: they have no case at all. Case operations pass those characters through untouched, which means "uppercase the string" is a no op for the majority of humanity's text and any logic that depends on casing changing something is already parochial.

The Turkish dotless i trap.

English has one I letter in two cases. Turkish has two I letters in two cases each, and the pairing is what trips everyone:

In Turkish, the dot is phonemically meaningful, and i are different vowels, so the dot must survive case changes. Uppercasing i yields, and lowercasing I yields.

Now watch a "harmless" English brained check explode under a Turkish locale:

The mirror image bug: under a Turkish locale yields, dotless, which fails a comparison against. This is a real, recurring bug class, not a curiosity: keyword checks, protocol token comparisons, file extension checks, and security checks  have all fallen to it in production software, because Java's and.NET's no argument case methods are locale sensitive by default. The fix is never "detect Turkish", it's stop using display casing for comparison at all (use folding, below), or when you truly need locale independent mapping of machine tokens, say so explicitly: in Java, ToUpperInvariant in.NET.

One more wrinkle so you recognize it in hex dumps: outside Turkish locales, İ (U+0130) lowercases to the two code point sequence i + U+0307 (combining dot above), a length changing, non obvious result straight out of SpecialCasing.txt, because a generic consumer must not silently destroy the dot distinction.
Common misconception: "Case insensitive comparison means calling toLowerCase on both sides and comparing." No, toLowerCase is a display operation: it can be locale sensitive (Turkish), context sensitive (Greek sigma), and it doesn't commute with itself across scripts. Two strings can be caselessly equal while their lowercase forms differ, and vice versa. The comparison operation is case folding, a separate algorithm published in a separate data file precisely because mapping is the wrong tool.

Case folding: casing built for comparison.

Case folding answers one question: do these strings match, ignoring case? It is defined in CaseFolding.txt and engineered with different priorities than mapping:
It is deliberately locale independent (with the Turkish variants isolated behind explicit optional T entries, off by default), because a caseless match must give the same answer on every machine. An identifier table that matches differently in Istanbul than in London is a security hole, not a feature.
It is idempotent and order erasing, not pretty. Folded output is a canonical comparison key, mostly lowercase shaped, and is never meant to be shown to users. Both σ and final ς fold to σ. Cherokee is a famous surprise: its folded forms come out as uppercase Cherokee letters (mapping direction chosen for stability when the lowercase letters were added later), a loud reminder that folding output is a key, not a rendering.
Full vs simple folding: full folding may grow the string, ß folds to ss, ﬁ folds to fi, while simple folding maps one code point to one code point (ß simple folds to itself) for implementations that can't change string length. Full folding is the correct default; simple folding is a compromise, and mixing the two across systems yields strings that match on one side and not the other.

Folding alone still isn't the whole equality story: as one code point and e + combining accent fold to different sequences. Real caseless matching per the Unicode Standard is normalize + fold (and for identifiers, the standard defines the derived operation NFKC Casefold, used for example in IDNA style identifier comparison, it folds case, applies NFKC, and strips default ignorable characters). This is the bridge to Lesson 6: normalization handles the accent composition axis, folding handles the case axis, and robust equality needs both.

The one decision that prevents this whole bug class: displaying becomes map, comparing becomes fold, ordering becomes collate, and never substitute one for another.

Collation: the Unicode Collation Algorithm.

Now ordering. The naive sort, compare code points numerically, is what strcmp, sort on strings, and under a C/binary collation all do. It is fast, stable, deterministic. and linguistically absurd the moment you leave lowercase ASCII, because Z is 0x5A and a is 0x61; all uppercase sorts before all lowercase.
lands after, accented Latin letters live above U+00C0, past the entire ASCII block., lexicographic digits, the screenshot of shame in every file browser.

The Unicode Collation Algorithm (UCA, UTS number 10) replaces "compare the numbers" with "compare what a human reader considers significant, in order of significance." The key idea is multi level weights. Each character (really, each collation element) carries several weights:
Primary (L1): the base letter identity. a vs b. Differences here dominate everything.
Secondary (L2): accents/diacritics. e vs. Only consulted if all primaries tie.
Tertiary (L3): case (and some variant distinctions). e vs E. Only consulted if L1 and L2 tie.
(Higher levels exist for punctuation sensitive and tie breaking by code point behavior.)

The algorithm: normalize the string (NFD), map it through the weight table to a sequence of collation elements, then concatenate all the L1 weights, a separator, all the L2 weights, a separator, all the L3 weights, producing a sort key, a byte string with the property that plain binary comparison of sort keys equals correct linguistic comparison of the originals. That's the trick that makes UCA practical: you pay the linguistic analysis once per string, then databases and sort routines compare flat bytes as usual.

A sort key front loads every base letter before any accent before any case bit, so 'a' vs 'b' always outranks 'e' vs 'é', which always outranks 'e' vs 'E'.

Worked consequence, using the canonical UCA demo set:
Binary/code point order, but only by luck of where é and ô sit numerically, and it collapses the moment forms are decomposed.
UCA default (and English), all four share primaries, so the decision drops to level 2, comparing accents left to right: no accent accent on last accent on o.
French tailoring (backward secondary), traditional French dictionaries compare accents from the end of the word backward, so the accent on the final é outweighs the accent on the earlier ô. Same algorithm, one tailoring switch, different (and locally correct) order.

The default weight table is the DUCET (Default Unicode Collation Element Table), a reasonable planet wide compromise. But no single table can be right everywhere, because languages disagree about the alphabet itself:

These per locale rule packs are CLDR tailorings, the Common Locale Data Repository maintains them, ICU implements them, and virtually everything you touch (browsers via Intl.Collator, Android, iOS/macOS, Java, PostgreSQL's ICU collations) consumes them from that one lineage. A tailoring is a diff against DUCET: "move ö after z at the primary level," not a whole new table.

Practical collation knobs you will actually set (names from JS Intl.Collator; ICU has equivalents):
sensitivity, which weight levels count for equality: (é = e = E), (é ≠ e, e = E), (é = e, e ≠ E), (all differ). This is how you get accent insensitive search without butchering the data., compares digit runs by numeric value. The single cheapest UX upgrade in this lesson.
caseFirst, whether uppercase or lowercase wins ties (some locales/conventions want first)., tailors the comparator for filtering/matching rather than total ordering.

Where collation bites infrastructure.

Two facts about collation make it an operational concern, not just a UX one:
Collation order is versioned data, not math. CLDR and the DUCET evolve; ICU releases change orderings; glibc's locale data changed substantially in glibc 2.28. Any on disk structure built in sorted order, most famously PostgreSQL B tree indexes over text columns, silently depends on the collation library's exact version. Upgrade the OS under the database and an index built with the old ordering is now wrong per the new comparator: lookups miss rows that exist, unique constraints admit duplicates. This is why Postgres tracks collation versions and warns on mismatch, and why "reindex after a glibc/ICU upgrade" is standard operating procedure. If you need an ordering that never shifts under your feet, protocol canonical forms, signature inputs, sorted keys in a KV store, use binary code point order on purpose and keep human collation strictly at the presentation layer.
Sort keys don't travel. A UCA sort key is only comparable against sort keys from the same table, tailoring, and version. Persist them as a cache if you like, but treat them like any derived index: rebuildable, never exchanged between systems as if they were the string.

The workflow (copy this).

When text needs casing or ordering, walk this checklist:
Classify the operation. Displaying? becomes case mapping. Testing equality/membership? becomes case folding. Ordering/searching a list for a human? becomes collation. Producing a canonical byte order for machines? becomes binary code point order, explicitly and documented.
For display casing, pick the locale deliberately. User language content: locale aware API with the user's locale (, ICU with locale). Machine tokens (headers, enum names, extensions): invariant/root locale (Locale.ROOT, ToUpperInvariant). Grep your codebase for bare toUpperCase/toLowerCase in comparisons, in Java/.NET each one is a latent Turkish bug.
For caseless equality, normalize then full case fold both sides, never compare. For identifiers/usernames, use NFKC Casefold semantics and do it once at the boundary (registration/ingest), storing the folded key alongside the display form, the same "normalize at the edges" placement rule as Lesson 6.
For user facing sort/search, use a real collator with an explicit locale, in JS, ICU elsewhere, ICU collations in Postgres. Turn on numeric for anything with trailing numbers. Never on raw strings for a UI.
For databases, choose collation per column with intent and record the decision: linguistic ICU collation for human sorted columns, C/binary for join keys and canonical identifiers. Put "REINDEX text indexes" in the runbook for any libc/ICU upgrade.
Test with the four horsemen: a Turkish i case, a string, an accented set like, and a numbered list (item2/item10). If those four behave, you've exercised mapping, folding, tailoring, and numeric collation.

Produce the artifact.

Build casefile.mjs (Node 18+, Intl.Collator and toLocaleLowerCase are built in) that prints a casing and collation evidence table:
Turkish trap, demonstrated: print code points (via codePointAt, in form) for. Show the boolean (expect false) and identify the culprit code point (U+0131).
Round trip failure: show then and print whether the round trip returned the original (expect false). Bonus: show yields two code points (U+0069 U+0307).
Fold vs map: implement as vs compared with (JS's practical stand in for case folded comparison), and show a pair where caselessEq is true but toLowerCase equality is false.
One list, three phone books: sort four ways, default, and print the four orderings side by side, flagging every row where they disagree.

Run it, paste the output into a comment block at the bottom of the file, and write one sentence per section explaining which mechanism produced the difference. That annotated file is the rung artifact: proof you can predict, not just observe, locale dependent text behavior.

Pitfalls.
toLowerCase as a comparison tool. The root sin. It's display casing; under a Turkish default locale in Java/.NET your keyword/role/extension checks fail or, worse, pass when they shouldn't. Compare with folding; case map only to render.
Assuming case round trips. ß becomes SS becomes ss, İ becomes i+U+0307, ﬁ becomes FI: length changes and information loss are normal. Never use as a reversible canonical form, and never assume when sizing buffers.
Folding without normalizing. Case folding doesn't unify with e+combining accent. Caseless equality is normalize + fold, or you've only fixed half the bug.
Sorting a UI with raw sort/strcmp. Users see Zebra before apple and item10 before item2 and file a bug titled "sorting is broken," because for them it is.
One global collation for everything. Join keys and unique constraints want stable binary order; the customer list screen wants the viewer's locale. Forcing either to use the other's ordering produces subtle wrongness in both directions.
Forgetting collation is versioned. Text indexes built under one glibc/ICU version are corrupt by definition under another's ordering. Track collation versions; reindex on upgrade; keep durable canonical orderings on binary comparison.
Testing only in English. Every bug in this lesson is invisible on an en US developer machine. If your CI never runs a Turkish locale case test or a Swedish sort assertion, you have no evidence, only habit.

Terms used.
Case mapping, transforming text to upper/lower/title case for display; locale and context sensitive (SpecialCasing.txt).
Case folding, locale independent transformation producing a comparison key for caseless matching (CaseFolding.txt).
Full vs simple folding, full folding may change string length (ß becomes ss); simple folding is 1:1 code point mapping.
NFKC Casefold, Unicode defined combo (NFKC + case fold + drop default ignorables) for identifier comparison.
Unicameral script, a script with no case distinction (Chinese, Arabic, Hebrew, Thai.).
Collation, determining the relative order of strings.
UCA, Unicode Collation Algorithm (UTS number 10): multi level weights becomes sort keys becomes binary comparison.
Primary/secondary/tertiary weights, base letter / accent / case significance levels in UCA.
Sort key, derived byte string whose binary order equals the collated order; version and tailoring specific.
DUCET, Default Unicode Collation Element Table, the UCA's baseline weight table.
Tailoring, a locale's set of modifications to the default ordering (e.g., Swedish ö after z).
CLDR, Common Locale Data Repository; where tailorings and locale data live, implemented by ICU.
Dotless i (ı) / dotted capital İ, the Turkish/Azerbaijani letters that make I and i case pairing locale dependent.

Going deeper.
UTS number 10, "Unicode Collation Algorithm", the collation spec itself; its introduction (with the example set and the multi level comparison table) is unusually readable.
The Unicode Standard, Default Case Algorithms chapter (Chapter 3) + SpecialCasing.txt and CaseFolding.txt in the Unicode Character Database, the ground truth for every mapping claim in this lesson.
UTS number 35 (LDML) and the CLDR project, how tailorings are expressed and where locale collation data actually comes from.
ICU User Guide, "Collation" section, the implementer's view: strength levels, sort keys, customization syntax.
Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets", the guide wide canon; this lesson is the "there ain't no such thing as plain text" argument applied to ordering and casing.
PostgreSQL documentation, "Collation Support", the clearest operational writeup of libc vs ICU collations, collation versioning, and why indexes need rebuilding after locale library upgrades.
MDN: Intl.Collator, String.prototype.localeCompare, toLocaleLowerCase, the JS surface you'll actually call.

Check yourself.
Why is the wrong way to do case insensitive comparison? Name two distinct failure modes.
A Java service deployed in Istanbul stops recognizing the command after someone calls. Walk through exactly which code points appear and why the check fails.
In the UCA, why does sort before under default settings but after it under French tailoring?
Your Postgres text indexes passed every test, then the ops team upgraded the base OS image and unique constraints started admitting duplicates. What happened, and what's the fix?
When should you sort with plain binary code point order instead of a collator?

Answers
First, lowercase mapping is locale sensitive: under a Turkish locale, is (dotless ı), so the same call gives different answers on different machines. Second, mapping doesn't unify everything folding does, context sensitive results (Greek final sigma) and length changing mappings (ß) mean caselessly equal strings can lowercase to different sequences. The correct operation is normalization plus full case folding, which is locale independent and designed for matching.
Under the default tr TR locale, toUpperCase uses Turkish rules, (U+0130, dotted capital). The result is, which contains U+0130 where the literal has U+0049, so equals returns false. Fix: for machine tokens, or better, compare with a caseless/folded comparison instead of display casing.
All four strings share the primary weights c o t e, so comparison falls to the secondary (accent) level. Default UCA compares secondary weights left to right, and the first difference decides: at the second letter, has a plain o while has an accented, and plain sorts before accented, so, giving the default order. French tailoring compares secondary weights from the end of the string backward, so the first difference seen is at the last letter, where 's accented loses to 's plain e, giving.
The OS upgrade brought a new version of the collation library (glibc locale data or ICU), which changed the comparison order for some strings. B tree indexes are physically laid out in the old order, so under the new comparator they are inconsistent: lookups descend the tree to the wrong place, missing existing entries, which lets "duplicate" keys slip past unique constraints. Fix: REINDEX all affected text indexes (and going forward, track collation versions and reindex as part of any libc/ICU upgrade, or pin canonical/key columns to the C collation).
When the ordering is consumed by machines and must be stable forever across platforms and library versions: canonical serialization (e.g., sorted JSON keys for signing), protocol defined orderings, internal join/index keys, deterministic test fixtures. Binary order is linguistically meaningless but eternally reproducible; collated order is humane but versioned. Use each where its consumer lives.

TL;DR.
Casing and alphabetical order are locale policies, not string properties, same bytes, different correct answers per reader.
Three distinct operations: case mapping (display), case folding (comparison), collation (ordering). Never substitute one for another.
Case mapping isn't a bijection: ß becomes SS changes length, Σ becomes σ/ς depends on position, most scripts have no case at all, so is false in general.
The Turkish dotless i: tr/az locales pair I and ı and İ and i; bare toUpperCase/toLowerCase in Java/.NET use the default locale, so breaks token checks. Use Locale.ROOT/invariant for machine tokens.
Caseless equality = normalize + full case fold (identifiers: NFKC Casefold), applied once at the system boundary.
The UCA sorts by layered weights, primary (letter) secondary (accent) tertiary (case), flattened into binary comparable sort keys.
CLDR tailorings encode locale disagreements: Swedish ö after z, German phonebook ö=oe, French backward accents, Slovak ch as a letter.
Use Intl.Collator/ICU with an explicit locale for UI sorting; turn on so.
Collation is versioned data: glibc/ICU upgrades reorder strings, reindex database text indexes, and keep forever stable orderings on binary comparison.
Test with the four horsemen: Turkish i, ß, and item2/item10.


Part 12. Emoji And Zwj Sequences.

Emoji and ZWJ Sequences.
One visible emoji can be seven code points, eleven UTF 16 code units, and twenty five UTF 8 bytes, emoji are the harshest stress test your text code will ever face.

Tier: 8/10 Emoji Machinery Lesson handle:

Intuition.

Think of modern emoji as LEGO builds, not stickers.

In the early days, an emoji really was a sticker: one code point, one picture. 🐶 is U+1F436 DOG FACE, and that's the whole story. But the Unicode Consortium faced a combinatorial explosion: people wanted families of every composition, professions of every gender, hands of every skin tone, flags for every country. Minting a fresh code point for every combination would have burned through the codespace and forced fonts to ship a bespoke drawing for millions of variants.

So Unicode chose composition instead. A small set of building bricks, base emoji, skin tone modifiers, a "glue" character, presentation selectors, and letter like flag pieces, snap together into sequences. The font layer looks at the assembled sequence and, if it recognizes the build, draws a single fused glyph. If it doesn't recognize it, the bricks fall apart and you see the pieces laid side by side.

The glue is U+200D ZERO WIDTH JOINER (ZWJ), an invisible character whose entire job is to say "the things on either side of me want to fuse." 👨 + ZWJ + 👩 + ZWJ + 👧 + ZWJ + 👦 is a request: please render these four people as one family. Whether you get one picture or four is up to the renderer.

This is why emoji are the ultimate stress test from the guide's earlier rungs: they are astral plane code points (Lesson 2), multi byte UTF 8 (Lesson 3), surrogate pairs in UTF 16 (Lesson 4), and multi code point grapheme clusters (Lesson 5), all at once, in strings your users type every day.

What's actually happening.

The five brick types.

Modern emoji sequences are built from a small vocabulary:
Base emoji, ordinary code points with emoji semantics, mostly in the astral planes (U+1F300 and up), plus older BMP characters like U+2764 HEAVY BLACK HEART and U+2695 STAFF OF AESCULAPIUS that predate emoji entirely.
U+200D ZERO WIDTH JOINER (ZWJ), the glue. Invisible, zero width, borrowed from complex script typography (it was originally for controlling joining behavior in scripts like Arabic). Between two emoji it requests a fused glyph.
Variation selectors, U+FE0F VARIATION SELECTOR 16 (VS16) requests emoji presentation (colorful picture); U+FE0E VARIATION SELECTOR 15 (VS15) requests text presentation (monochrome, text style glyph). These matter for old dual natured characters: U+2764 alone is a text style heart in many contexts; U+2764 U+FE0F is the red emoji heart ❤️.
Emoji modifiers (skin tones), U+1F3FB through U+1F3FF, the five EMOJI MODIFIER FITZPATRICK TYPE characters (named for the Fitzpatrick dermatology scale). Placed immediately after a modifier base emoji, they recolor it: 👍 U+1F44D + U+1F3FD becomes 👍🏽.
Regional indicator symbols, U+1F1E6 through U+1F1FF, a 26 letter shadow alphabet (A, Z). A pair of them spelling an ISO 3166 country code renders as a flag: U+1F1FA (U) + U+1F1F8 (S) becomes 🇺🇸. No flag has its own code point, this was a deliberate political dodge so Unicode never has to rule on what counts as a country; vendors decide which pairs get flag glyphs.

There is also a sixth, rarer mechanism: tag sequences for subdivision flags. The Scotland flag 🏴󠁧󠁢󠁳󠁣󠁴󠁿 is U+1F3F4 WAVING BLACK FLAG followed by invisible "tag" characters spelling gbsct (from plane 14, U+E0061, U+E007A) and terminated by U+E007F CANCEL TAG. Seven code points for one flag.

Worked example: the family, byte by byte.

Take 👨‍👩‍👧‍👦 (family: man, woman, girl, boy). It decomposes as:

Now measure it with all four rulers from Lesson 5:

So in JavaScript, is; is; and only Intl.Segmenter (grapheme granularity) tells you the truth a user would recognize.

Verify one of those UTF 8 encodings by hand, Lesson 3 style. U+1F468 is 0x1F468 = binary, 17 significant bits, so it needs the 4 byte pattern (21 payload bits). Zero pad to 21 bits and slice 3/6/6/6:

And the surrogate pair, Lesson 4 style: 0x1F468 − 0x10000 = 0xF468 = (20 bits). High 10 bits 0x03D + 0xD800 = 0xD83D; low 10 bits 0x068 + 0xDC00 = 0xDC68.

Fallback: when the LEGO build isn't recognized.

A ZWJ sequence is a request, not a command. Rendering goes through a pipeline: your code produces code points becomes the shaping engine and emoji font look up the sequence becomes if the font has a ligature like entry for the whole sequence, you get one fused glyph; if not, the ZWJs render as nothing (they're zero width) and you see the pieces: 👨 👩 👧 👦 as four separate emoji.

This graceful degradation is by design. It means a new composed emoji "works", legibly, if uglily, on old systems. It also means what the user sees depends on their platform, which is why the same message can look different on iOS, Android, Windows, and a terminal. Unicode publishes the set of RGI sequences ("Recommended for General Interchange") in its emoji data files ( and friends), the sequences vendors are expected to support with fused glyphs. Nothing stops you from inventing a non RGI sequence like 🐢 ZWJ 🚀; it's well formed Unicode, it just won't fuse anywhere.

The same bytes render as one glyph or four depending on font support, but the underlying string, and how your code must treat it, never changes.

The grammar of composed emoji.

The common RGI shapes, with real examples you can decompose:
Skin tone: base + modifier. 👍🏽 = U+1F44D U+1F3FD. Two code points, one grapheme. The modifier is not preceded by ZWJ.
Emoji presentation: base + VS16. ❤️ = U+2764 U+FE0F ( + in UTF 8).
Profession/role: person + ZWJ + object. 👩‍🚒 (woman firefighter) = U+1F469 U+200D U+1F692.
Role with a BMP symbol needing VS16 inside the sequence: 👩‍⚕️ (woman health worker) = U+1F469 U+200D U+2695 U+FE0F, note the variation selector sits inside the ZWJ sequence, after the dual natured U+2695.
Gendering: emoji + ZWJ + U+2640/U+2642 + VS16. 🏃‍♀️ (woman running) = U+1F3C3 U+200D U+2640 U+FE0F.
Concept mashup: 🐻‍❄️ (polar bear) = U+1F43B U+200D U+2744 U+FE0F, a bear glued to a snowflake. 🏳️‍🌈 (rainbow flag) = U+1F3F3 U+FE0F U+200D U+1F308, white flag (with VS16) glued to a rainbow.
Combined: skin tone and ZWJ and gender can stack: 🧑🏾‍💻, 👮🏻‍♀️, and family emoji where each member carries a tone.
Keycaps: digit + VS16 + U+20E3 COMBINING ENCLOSING KEYCAP. 1️⃣ = U+0031 U+FE0F U+20E3, an ASCII digit is the base!
Flags: exactly two regional indicators. 🇫🇷 = U+1F1EB U+1F1F7.

Why flags are the cruelest case.

Regional indicators break the usual "look at the neighboring character" logic, because every regional indicator looks the same class wise. Given the stream, four regional indicators U+1F1FA U+1F1F8 U+1F1EB U+1F1F7, the only way to know the boundaries is to count pairs from the start of the RI run. Unicode's grapheme rules (GB12/GB13 in UAX number 29) say: break only after an even number of regional indicators. Chop the stream at the wrong spot and U+1F1F8 U+1F1EB (S + F) suddenly wants to render. whatever the vendor does with "SF", and the following flags all shift. One deleted character can silently rewrite every flag after it. This is why flag emoji are the classic torture test for text editors, terminal emulators, and truncation code.

Similarly, UAX number 29's rule GB11 is what keeps ZWJ sequences whole: don't break between an Extended Pictographic character and a following Extended Pictographic when a ZWJ (plus any extend characters) sits between them. Skin tone modifiers and variation selectors are Extend characters, so they never start a new cluster.

A code point joins the current emoji cluster if it's a modifier/selector, if it rides in on a ZWJ, or if it completes a flag pair, otherwise it starts a new grapheme.
Common misconception: "The ZWJ sequences that render as one glyph are single characters that Unicode added." No, the whole point is that they are not single code points. There is no code point for 👨‍👩‍👧‍👦, no code point for 👩‍⚕️, no code point for 🇺🇸. They exist only as sequences, fused (or not) at render time. If you write code assuming one visible emoji becomes one code point, or worse, one char, composed emoji will break it. The related trap: assuming the set of valid emoji is fixed. Vendors and Unicode add new RGI sequences regularly, often from existing code points, so a "list of all emoji" baked into your validator rots.

What this does to real code.

Every earlier rung's lie compounds here:
Length checks. A tweet style "280 characters" counter that counts UTF 16 units charges a user 11 for one family. Counting code points charges 7. Only grapheme counting charges 1. (Counting bytes for a database column limit is yet another answer: 25.)
Truncation. Cutting a string after N bytes/units/code points can slice mid surrogate (ill formed string), mid sequence (family becomes "man ZWJ woman ZWJ girl" + orphan), or mid flag pair (all following flags shift). Truncate at grapheme boundaries, then re measure in your storage unit.
Reversal / iteration. Reversing by code point turns 👍🏽 (U+1F44D U+1F3FD) into U+1F3FD U+1F44D, a floating skin tone swatch followed by a default yellow thumb. Modifiers only bind backward.
Search and dedupe. ❤ (U+2764) and ❤️ (U+2764 U+FE0F) are different strings that usually look near identical. 👍 and 👍🏽 differ by one invisible to the untrained eye modifier. Decide explicitly whether your matching strips VS16 and skin tones.
Sanitizers and filters. Naïve "strip invisible characters" passes that delete U+200D or U+FE0F don't clean the string, they change which emoji it is. A profanity/PII filter that iterates code units can also split pairs and emit U+FFFD garbage downstream (foreshadowing Lesson 9).

The workflow (copy this).

When an emoji bearing string does something weird, decompose before you theorize:
Dump code points. In a JS console or Node REPL:

In Python.
Measure with all four rulers.
Classify each code point against the brick vocabulary: base? ZWJ (U+200D)? VS16/VS15 (U+FE0F/U+FE0E)? Skin modifier (U+1F3FB, U+1F3FF)? Regional indicator (U+1F1E6, U+1F1FF)? Tag character (plane 14)?
Reconstruct the intended sequence grammar (base modifier VS16 (ZWJ base modifier VS16 ) ) and check it against Unicode's published emoji sequence data if you need to know whether it's RGI.
Locate the bug class. Wrong count becomes wrong ruler. Pieces displayed separately becomes font lacks the sequence (or a sanitizer ate the ZWJ/VS16). Corrupted rendering after edit becomes a split mid cluster (check flags and surrogates first). Two "identical" strings unequal becomes VS16/modifier/ZWJ differences (hex dump both).
Fix at the grapheme layer. Any user facing count, cursor move, deletion, or truncation goes through a grapheme segmenter (Intl.Segmenter in JS, ICU BreakIterator elsewhere, in Rust, grapheme packages in Go/Python). Never hand roll the rules.

Produce the artifact.

Build an emoji dissector, a small script (Node or Python, 60 lines) that takes a string and prints a forensic table. Requirements:
For each code point: the value, its UTF 8 bytes in hex, its UTF 16 code unit(s) in hex, and a classification (BASE, ZWJ, VS16, VS15., TAG, KEYCAP, OTHER), the ranges in this lesson are enough, no library needed for classification.
A footer with the four ruler measurement: graphemes (use Intl.Segmenter or an equivalent library, this part you don't hand roll), code points, UTF 16 units, UTF 8 bytes.
Run it on at least these six inputs and save the output as:
👨‍👩‍👧‍👦 (ZWJ family)
👍🏽 (skin tone)
❤️ vs ❤ (VS16 pair, show they differ)
🇺🇸🇫🇷 (adjacent flags)
👩‍⚕️ (ZWJ + VS16 inside one sequence)
1️⃣ (keycap, note the ASCII base)
Add three sentences at the bottom of the file answering: which input has the biggest gap between length style count and grapheme count, which input would be silently corrupted by "remove invisible characters," and which input changes meaning if you delete one code point from the middle.

Done = the table's UTF 8 bytes for U+1F468 read and your family row count matches 1/7/11/25.

Pitfalls.
Counting emoji with. Every composed emoji inflates it. Any user facing limit enforced in UTF 16 units or bytes will feel arbitrary and unfair to emoji heavy users; conversely, grapheme based limits can hide huge byte payloads (one family emoji ≈ 25 bytes), so enforce storage limits in bytes and display limits in graphemes, separately.
Stripping "zero width junk." Security minded sanitizers love deleting zero width characters (a legitimate concern, wait for Lesson 10). Deleting U+200D or U+FE0F blindly shatters every composed emoji in the input. Whitelist them in emoji context or strip only outside Extended Pictographic runs.
Splitting a regional indicator run at an odd offset. Truncation, pagination, or diffing that lands between the two halves of a flag re pairs every flag after the cut. Always segment RI runs in pairs from the run start.
Assuming rendering equals identity. ❤ and ❤️ compare unequal; 👍 and 👍🏽 compare unequal; a fused family and four separate people can be the same string on two devices. Never eyeball emoji equality; hex dump.
Testing only on your own platform. A non RGI or newly minted sequence can fuse on your Mac and shatter on the user's Android. If exact appearance matters (branding, moderation screenshots), treat emoji rendering as platform dependent output, not string content.
Normalization surprises don't apply, but that breeds false confidence. NFC/NFD (Lesson 6) leave emoji sequences alone (there are no canonical decompositions in play), so "we normalize everything" does nothing to unify ❤ vs ❤️ or tone variants. Emoji equivalence is a separate policy you must define yourself.
Regexing emoji with or. A single matches one code point at best (with the u flag), never a whole cluster. Matching "one emoji" correctly requires the emoji sequence grammar or a library; in modern JS, exists for exactly this.

Terms used.
ZWJ (U+200D, Zero Width Joiner): invisible glue character requesting that adjacent emoji fuse into one glyph.
ZWJ sequence: two or more emoji joined by ZWJs, rendered as a single glyph when supported (👨‍👩‍👧‍👦, 👩‍⚕️).
Variation selector (VS15 U+FE0E / VS16 U+FE0F): invisible suffix selecting text vs emoji presentation for dual natured characters.
Emoji modifier: the five skin tone characters U+1F3FB, U+1F3FF (Fitzpatrick scale), binding to the immediately preceding modifier base emoji.
Regional indicator symbols: the 26 characters U+1F1E6, U+1F1FF; a pair spelling an ISO country code renders as a flag.
Tag sequence: plane 14 tag characters after U+1F3F4, spelling a subdivision code (e.g. gbsct), terminated by U+E007F CANCEL TAG.
RGI (Recommended for General Interchange): the Unicode published set of emoji sequences vendors are expected to render fused.
Extended Pictographic: the Unicode property marking emoji capable characters, used by grapheme rule GB11 to keep ZWJ sequences unbroken.
Fallback rendering: displaying an unsupported ZWJ sequence as its component emoji side by side.

Going deeper.
UTS number 51, "Unicode Emoji", the definitive spec for emoji properties, sequence grammar (ED 14 through ED 17), presentation selectors, modifiers, and RGI; its data files (, ) are the ground truth your dissector can be checked against.
UAX number 29, "Unicode Text Segmentation", the extended grapheme cluster rules, including GB11 (ZWJ) and GB12/GB13 (regional indicator pairing), referenced throughout this lesson.
Unicode's emoji charts at unicode.org/emoji/charts/, browsable lists of every RGI sequence with per vendor glyph renderings; the fastest way to see fallback and platform divergence with your own eyes.
Mathias Bynens, "JavaScript has a Unicode problem", the classic essay on JS string lies, extended naturally by emoji; pairs with Lesson 4.
UTS number 35 / CLDR emoji annotations, where emoji names and keywords for search/palettes come from, if you build emoji pickers.

Check yourself.
Decompose 👨‍👩‍👧‍👦 from memory: how many code points, UTF 16 code units, UTF 8 bytes, and grapheme clusters, and why those numbers?
What is the difference in role between U+200D and U+FE0F, and what breaks if a sanitizer strips each one?
Why does no country flag have its own code point, and what does that imply about splitting a run of regional indicator symbols?
A user reports that your app shows "👩 ⚕" where their friend typed a single woman health worker emoji. Name two distinct causes and how you'd tell them apart.
Why doesn't NFC normalization make ❤ and ❤️ compare equal, and what does that mean for deduplicating emoji reactions?

Answers
7 code points (MAN, WOMAN, GIRL, BOY + 3 ZWJs), 11 UTF 16 units (four astral emoji = 4 surrogate pairs = 8 units, plus 3 single unit BMP ZWJs), 25 UTF 8 bytes (4 no 4 byte emoji + 3 no 3 byte ZWJs), 1 grapheme cluster (GB11 keeps ZWJ joined pictographs together).
U+200D ZWJ glues two emoji into one requested glyph; U+FE0F VS16 selects emoji (colorful) presentation for a dual natured character. Stripping ZWJ shatters composed emoji into their components (family becomes four people). Stripping VS16 flips presentation, turning ❤️ into text style ❤ and breaking sequences like 👩‍⚕️ that carry VS16 internally.
Unicode deliberately avoided encoding flags directly so it never has to adjudicate what is a country; flags are pairs of regional indicator symbols mapped to ISO 3166 codes by vendors. Because every RI looks the same to segmentation, boundaries are determined only by counting pairs from the start of the run, cutting at an odd offset re pairs and rewrites every subsequent flag.
Cause A: the string is intact (U+1F469 U+200D U+2695 U+FE0F) but the viewer's font/platform lacks the RGI sequence, so it falls back to components, hex dump shows the ZWJ still present. Cause B: something in your pipeline (sanitizer, truncation, code unit processing) removed the ZWJ or VS16, hex dump shows the glue missing. Same symptom, opposite fix: one is display side, one is data corruption.
NFC/NFD only apply canonical decompositions/compositions, and there is no canonical equivalence between a base character and base+VS16, they are simply different sequences. So emoji variant unification (ignoring VS16, ignoring skin tones, treating fallback and fused as equal) is an application level policy you must implement explicitly, e.g. by stripping VS16 and modifiers in a comparison key.

TL;DR.
Modern emoji are composed sequences, not single code points: base emoji + ZWJ glue + variation selectors + skin tone modifiers + regional indicator pairs + tag characters.
👨‍👩‍👧‍👦 = 7 code points = 11 UTF 16 units = 25 UTF 8 bytes = 1 grapheme, know all four numbers and which ruler each API uses.
U+200D ZWJ requests fusion; unsupported sequences fall back to side by side components, so the same string looks different across platforms.
U+FE0F (VS16) selects emoji presentation; ❤ vs ❤️ are different strings that normalization will never unify.
Skin tones U+1F3FB, U+1F3FF bind to the preceding emoji; reversing by code point orphans them.
Flags are pairs of regional indicators (U+1F1E6, U+1F1FF); cut a run at an odd offset and every following flag silently changes.
Grapheme rules GB11 (ZWJ) and GB12/13 (RI pairs) from UAX number 29 are what keep clusters whole, use Intl.Segmenter/ICU, never hand rolled logic.
Sanitizers that strip "invisible" characters (ZWJ, VS16) don't clean emoji, they change them.
Enforce byte limits and grapheme limits as separate policies; RGI data in UTS number 51 defines which sequences vendors support.
Debugging method: hex dump code points first, classify each brick, then decide display bug vs data corruption.


Part 13. Mojibake And Bom Forensics.

Mojibake and BOM Forensics.
Every garbled string is a crime scene with the bytes still in it, learn to read, and the way a detective reads fingerprints, and to reverse the damage when it's reversible.

Tier: 9/10 Bug Forensics Lesson handle:

Intuition.

Mojibake (文字化け, Japanese for "character transformation") is not random corruption. It is a deterministic misreading: perfectly good bytes decoded with the wrong codebook. Imagine a spy writes a message in Cipher A and the receiver, certain it's Cipher B, "decrypts" it anyway. The output is garbage, but it's systematic garbage. If you know both cipherbooks, you can look at the garbage and deduce exactly which two were confused, and often recover the original message perfectly.

That's the whole game of this lesson. becoming is not noise. It is the two UTF 8 bytes of being read one at a time through the Windows 1252 codebook. The pattern is so regular that experienced engineers sight read it: two junk characters starting with means "UTF 8 read as a legacy single byte encoding," the same way a doctor sight reads a rash. By the end of this rung you'll diagnose from the rendered garbage, confirm from the hex dump, name the exact encode/decode chain that produced it, and know, before you try, whether the damage is reversible.

One rule above all, and it's the rung's motto: the rendered text is testimony; the bytes are evidence. Witnesses lie. Hex dumps don't.

What's actually happening.

The anatomy of a mojibake event.

Every mojibake incident is the same three step machine:
Producer encodes text into bytes using encoding A.
Consumer decodes those bytes using encoding B ≠ A.
Often, the consumer then re encodes the misdecoded text and stores or forwards it, baking the damage in.

Step 3 is what separates a display glitch from data corruption. If the bytes on disk are still the originals and only the viewer is misconfigured, nothing is broken, fix the viewer's encoding setting and the text snaps back. If the misdecoded string was saved back, the stored data itself is now mojibake, and you need byte surgery to undo it.

The caption in one line: mojibake becomes permanent only at the re encode step, before that, it's just a wrong pair of glasses.

Why becomes exactly: the worked example.

Take, U+00E9. Its UTF 8 encoding (from the rung 3 mechanic) is two bytes:

Now a consumer decodes as Windows 1252 (cp1252), a single byte encoding where every byte is one character:
becomes U+00C3 (Latin capital A with tilde)
becomes U+00A9 (copyright sign)

So renders as. One accented character became two junk characters. That "one becomes two" (or three, or four) inflation is the first fingerprint: UTF 8 multibyte sequences read as a single byte encoding always expand into as many junk characters as there were bytes.

And the junk isn't arbitrary. Every UTF 8 lead byte for the U+0080, U+07FF range is or (for Latin 1 range characters specifically), which in cp1252 are and. That is why mojibake so often features Ã and Â: they are the cp1252 faces of UTF 8's most common lead bytes for Western European text. Three byte sequences (U+0800, U+FFFF) have lead bytes, which land on cp1252's accented lowercase letters, and friends.

The famous curly quote case: U+2019 RIGHT SINGLE QUOTATION MARK (the apostrophe every word processor auto inserts) is UTF 8. Through cp1252 glasses:
becomes
becomes (euro sign)
becomes (trademark sign)

So becomes becomes. If you have ever seen mid sentence on a website, and you have, you now know its exact etiology, byte by byte.

The reference table of fingerprints.

Every row in that table was verified by actually running the encode/decode chains; you should re derive a few by hand in the artifact section.

Notice the last row, the reverse direction. When cp1252 bytes are decoded as UTF 8, you don't get systematic junk; you get, because standing alone is ill formed UTF 8 (it's a three byte lead with no continuations, self synchronization from rung 3 catches it). This asymmetry is diagnostic gold:
UTF 8 misread as legacy becomes inflation into / flavored junk. Reversible (usually).
Legacy misread as UTF 8 becomes replacement characters. Lossy, the decoder already threw the original byte away, unless the original bytes still exist somewhere upstream.

Double encoding: mojibake of mojibake.

The nastiest common case. Walk it:
stored correctly as UTF 8.
Some layer misdecodes as cp1252: string becomes.
That layer re encodes the wrong string as UTF 8: (U+00C3) becomes, (U+00A9) becomes. Stored bytes. Two bytes became four.
A downstream viewer decodes those four bytes as UTF 8, correctly!, and displays.

The evil part of step 4: the bytes are now valid UTF 8. No decoder raises an error, no appears, encoding sniffers report "UTF 8, high confidence." The corruption is invisible to every validity check because the mojibake has been faithfully, correctly encoded. Only a human (or a pattern matcher like the ftfy library) looking at the content notices that is not a word any language wants.

Each additional round trip through the broken layer doubles again: becomes becomes becomes style expanding sludge. If you see text where the junk grows geometrically toward the end of a column's history, you're looking at a repeatedly executed broken pipeline (classically: a cron job that re imports its own output).

Recovery is the exact inverse chain, applied as many times as the damage was applied:

Encode with the codebook the bad decode used, decode with the codebook the producer meant. That regenerates the original bytes and reads them correctly.

When recovery fails. The inverse chain breaks in two places. First, five bytes are undefined in cp1252, so if the original UTF 8 contained any of them (e.g. U+201D ends in ), the forward mangling already dropped or replaced a character and the round trip won't reassemble. (This is also how you distinguish cp1252 from ISO 8859 1 damage: ISO 8859 1 defines all 256 bytes, bytes become invisible C1 control characters instead of failing, so Latin 1 mojibake round trips more cleanly but displays with gaps.) Second, if any layer used a lossy decode and substituted, the original byte is simply gone; is a tombstone, not a cipher. You cannot un replace a replacement character. Your only move then is to find an upstream copy of the pre damage bytes, backups, source of truth systems, the original upload.

A practical note on the cp1252/Latin 1 confusion: the WHATWG Encoding Standard, which browsers implement, deliberately treats the label as an alias for. So in web contexts, "Latin 1 mojibake" is almost always actually cp1252 mojibake, which is why and (cp1252 only characters) show up in it.

BOM forensics.

The byte order mark is U+FEFF. In UTF 16 it is genuinely useful: the bytes at the start of a file announce little endian, big endian, without it, could be H or a Han character. In UTF 8 the BOM encodes to and serves no byte order purpose (UTF 8 has no byte order); it survives purely as a signature saying "this file is UTF 8." The Unicode Standard permits it but does not recommend it for UTF 8, and it causes a familiar family of bugs:
The leak. A UTF 8 BOM displayed through cp1252 glasses is, three junk characters at the very start of output. Seeing them at position zero is a one glance diagnosis.
Shebang murder. A Unix script starting ( with BOM prefix) fails, because the kernel looks for the literal bytes at offset 0. Error messages are unhelpfully generic.
The id column. A CSV with a BOM parsed by BOM naive code yields a first column named id instead of id. Lookups by column name silently fail. Meanwhile, the standing tension, Excel historically needs the BOM to recognize a CSV as UTF 8 rather than assuming the local legacy code page. Producers targeting Excel add it; consumers not expecting it choke. Both sides are behaving "reasonably."
Interior BOMs. Concatenate BOM prefixed files  and you get U+FEFF in the middle of the stream, where it is interpreted as its legacy meaning, ZERO WIDTH NO BREAK SPACE, an invisible character that breaks string equality, JSON key matching, and grep, while displaying as nothing at all.
Tooling defaults disagree. Historically, Windows tooling (Notepad, older PowerShell) leaned toward writing BOMs or non UTF 8 defaults, while Unix tooling assumed BOM less UTF 8. Modern versions have converged on BOM less UTF 8 defaults, but files created by older tools are still everywhere, so a mixed repo is the norm, not the exception.

Forensically, the first bytes of a file are a free identification field. becomes UTF 8 with BOM. becomes UTF 16LE (and if the rest alternates ASCII with bytes, definitely so). becomes UTF 16BE. No BOM proves nothing, UTF 8 without BOM is the most common encoding on earth.
Common misconception: "The file is mojibake, the data is corrupted." Usually false on first contact. Until a re encode has happened, the bytes are pristine and only the decode step is wrong; changing the viewer/parser encoding recovers everything with zero data loss. The instinct to immediately "fix the text" with search and replace  is how reversible display bugs get converted into a permanently poisoned dataset with mixed damage, some rows hand patched, some double encoded, some still original. Diagnose the pipeline first; touch the data last.

The diagnostic decision tree.

The caption in one line: the junk's visual signature picks the branch, and "were the wrong strings saved back?" decides whether you fix config or perform byte surgery.

The workflow (copy this).

A bytes first method you can run on any "weird characters" ticket:
Capture the bytes, not the rendering. Get a hex view at the earliest pipeline stage you can access, the file on disk, the HTTP body, the DB column's raw bytes.
File: (or in PowerShell).
Python.
Copy pasted string: in Python, though beware, a pasted string has already been decoded once by your terminal or browser; prefer the true source.
Check offset zero., or? Note it; it constrains everything downstream.
Classify the visual pattern against the fingerprint table: inflation, sludge, tombstones, or leaks.
Name the chain. Write it out explicitly, e.g. "UTF 8 producer becomes cp1252 decode in the report generator becomes UTF 8 re encode into the warehouse." A chain you can't write down is a diagnosis you don't have. Confirm by simulating it: take a known original like, run the suspected chain in a REPL, and check it produces byte for byte what you observe.
Determine reversibility. No re encode happened becomes config fix only. Re encode happened and no / no undefined byte gaps becomes the inverse chain (, once per round) restores originals. Any present becomes that character is gone; hunt for upstream copies.
Fix the leak before repairing the lake. Patch the misconfigured decode (add the charset parameter, set the DB connection encoding, declare the file encoding explicitly) first, then run the repair over stored data. Repairing while the leak is open guarantees mixed generation damage.
Repair with a tested inverse, not regex. For bulk historical cleanup, the ftfy Python library (Robyn Speer) automates exactly this inverse chain search, it detects which encode/decode chain produces the observed text and applies the inverse. For surgical fixes, hand write the two line round trip and unit test it against known good pairs before touching production.
Add a tripwire. After repair, assert at the boundary: reject or flag input containing, class bigrams in fields where they're implausible, or interior U+FEFF. Encoding bugs recur; make the next one page you in minutes, not months.

Produce the artifact.

Build a mojibake forensics bench: a script plus a short case report that proves you can both manufacture and reverse every damage class in this lesson.

Write mojibake bench.py that, for the input corpus:
Manufactures four damage classes per string and prints original bytes, damaged string, and damaged bytes in hex:
single mojibake:
double encoding: encode decode encode decode one more round
lossy: (watch what happens to and, which don't fit in cp1252 at all)
BOM leak:
Repairs the single and double cases with the inverse chain and asserts round trip equality with the original, and documents where the assertion fails (the whose final byte is undefined in cp1252, and everything in the lossy class).
Diagnoses blind: have the script emit three damaged strings to a file without labels; close the script, open the file cold, and write a five line case report for each, observed pattern becomes hypothesized chain becomes verification command becomes reversibility verdict becomes fix. That report, with the hypotheses confirmed in a REPL, is the artifact.

Passing bar: all reversible cases round trip byte identically; every irreversible case is predicted as irreversible before you run the repair, with the specific reason (U+FFFD tombstone vs. undefined cp1252 byte) named in advance.

Pitfalls.
Trusting the rendering. The same bytes render differently in your terminal, your editor, your browser, and your DB GUI, each applying its own decode. Two tools "showing different data" for one row is itself evidence of a decode layer problem, not data weirdness. Always drop to hex before concluding anything.
Regex patching symptoms. Replacing with fixes one bigram of one character in one damage generation, misses the other 100k mangled sequences, and destroys your ability to run the systematic inverse later. It also can't distinguish real mojibake from a legitimate (rare, but "Ã" is a real letter in Portuguese).
Repairing while the leak is open. Cleaning the table while the broken importer still runs gives you rows in three states: original, damaged, repaired then redamaged. Mixed generation corruption is dramatically harder to reverse than uniform corruption. Stop the bleeding first.
Assuming can be reversed. U+FFFD means a decoder already discarded bytes. Chasing an inverse chain for it wastes hours; the correct move is immediately upstream, to wherever pre decode bytes might survive.
Blaming ISO 8859 1 when it's cp1252. If the junk contains, or curly quotes, the decode was cp1252, those characters live in, which ISO 8859 1 reserves for control codes. Using the wrong codec in your inverse chain produces a repair that almost works, which is worse than one that fails loudly.
Stripping BOMs blindly at every layer. U+FEFF mid stream (from concatenation) should be handled at ingest, once, per policy, a "strip all U+FEFF everywhere" pass also deletes legitimate zero width no break spaces in the rare data that uses them, and hides the pipeline bug that inserted them.
Encoding sniffers as oracles. Chardet style detection is statistical guessing, useful for triage on unlabeled legacy files, but it happily certifies double encoded text as "valid UTF 8" (because it is) and confuses cp1252 with its many cousins. Sniffing is a hypothesis generator; the hex dump plus a simulated chain is the confirmation.

Terms used.
Mojibake, systematically garbled text produced by decoding bytes with a different encoding than they were encoded with.
Windows 1252 (cp1252), Microsoft's single byte superset of ISO 8859 1 that puts printable characters (€, ™, curly quotes) in; the codebook behind most Western mojibake.
Double encoding, re encoding already misdecoded text, producing valid but wrong UTF 8; compounds per round trip.
BOM (byte order mark), U+FEFF at stream start; byte order signal in UTF 16, optional signature in UTF 8.
U+FFFD REPLACEMENT CHARACTER, the substitute a lossy decoder emits for bytes it couldn't interpret; a tombstone marking permanently lost data.
Inverse chain, the repair recipe, applied once per damage round.
Encoding sniffing, statistical guessing of an unlabeled byte stream's encoding (e.g. chardet); triage tool, not proof.
ftfy, "fixes text for you," Robyn Speer's Python library that detects and inverts common mojibake chains automatically.

Going deeper.
The Unicode Standard, "Specials" block documentation and the FAQ on the BOM (unicode.org), the authoritative word on U+FEFF's dual life and U+FFFD's intended use, including the recommended practice for how many to emit per ill formed subsequence.
Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets (No Excuses!)" (2003), the canonical rant whose core law ("it does not make sense to have a string without knowing what encoding it uses") is this lesson's entire diagnostic method in one sentence.
WHATWG Encoding Standard (encoding.spec.whatwg.org), why browsers treat as windows 1252, and the exhaustive cp1252 index you'll use to verify fingerprints.
ftfy documentation (Robyn Speer), readable explanations of each mojibake chain it can invert; effectively a field guide to damage classes beyond the cp1252 family (KOI8 R, Shift JIS crossovers).
Rob Pike and Ken Thompson, "Hello World or Καλημέρα κόσμε or こんにちは 世界" (USENIX 1993), from rung 3, worth rereading here: UTF 8's self synchronization is precisely the property that makes the lossy decode branch detectable instead of silent.

Check yourself.
displays as. Reconstruct the exact byte sequence involved and the two codec chain that produced it. Is the data necessarily corrupted?
You see where should be. What happened, mechanically, and what two line Python expression recovers the original?
Why is text containing fundamentally different, forensically, from text containing?
A teammate's Python script dies parsing a CSV whose first column comes back as id. What are the three bytes at the start of the file, why are they there, and why might the file's producer refuse to remove them?
The garbage contains and characters. What does that tell you about which codec did the misreading, and why does it matter for the repair?

Answers
is U+00E9, UTF 8 bytes. A consumer decoded those bytes as cp1252 (or Latin 1): C3 becomes, A9 becomes. The stored data is not necessarily corrupted, if no re encode happened, the bytes are intact and only the viewer's decode is wrong; fixing the declared/configured encoding recovers everything.
Double encoding: UTF 8 was misdecoded as cp1252 to, then re encoded as UTF 8 to, which decodes (correctly!) as. Recovery: yields, and one more round yields, one inverse per damage round.
is a reversible transformation, the original bytes are recoverable by the inverse chain. (U+FFFD) means a decoder already hit ill formed input and replaced it; the original bytes were discarded at that moment. No inverse exists; recovery requires an upstream copy of the pre decode bytes., the UTF 8 encoding of U+FEFF, a BOM. The parser decoded it but didn't treat it as a signature, so it stuck to the first column name. The producer may need it because Excel uses the BOM to recognize a CSV as UTF 8 instead of assuming the local legacy code page.
The misreading codec was Windows 1252, not ISO 8859 1:  and  live in the range, which ISO 8859 1 assigns to invisible control characters but cp1252 assigns printable glyphs. It matters because the inverse chain must encode with exactly the codec that misread, or the repair produces near miss garbage.

TL;DR.
Mojibake is deterministic: good bytes, wrong codebook. The rendered junk is testimony; the hex dump is evidence, always drop to bytes first.
(UTF 8 ) read as cp1252 =.  =. One char inflates into one junk char per byte; // are the cp1252 faces of UTF 8 lead bytes.
Reverse direction is asymmetric: legacy bytes fed to a UTF 8 decoder produce, and means the data at that position is already gone.
Double encoding  is valid UTF 8 of wrong text, invisible to validators, growing per round trip; invert with once per round.
Damage becomes permanent only when the misdecoded string is re encoded and stored; before that it's a viewer config fix with zero data loss.
at position 0 is a leaked UTF 8 BOM; BOMs break shebangs and CSV headers but Excel wants them, set an explicit boundary policy either way.
cp1252 vs ISO 8859 1: in the junk proves cp1252; browsers alias the Latin 1 label to cp1252 anyway (WHATWG).
Repair order: name the chain becomes simulate it on a known char becomes stop the leak becomes run the tested inverse becomes add tripwires. Never regex patch symptoms.
Recovery fails on U+FFFD tombstones and on the five cp1252 undefined bytes; everything else round trips byte identically.
Bulk historical cleanup: ftfy automates inverse chain detection; hand verify a sample against hex before trusting any automated repair.


Part 14. Homoglyphs And Text Security.

Homoglyphs and Text Security.
Text isn't just data to render, it's an attack surface. This lesson threat models the string itself: characters that lie about what they are, and the policies that stop them.

Tier: 10/10 Text Security Architect Lesson handle:

Intuition.

You've spent nine lessons learning that "the same text" can be many different byte sequences. This last lesson flips the threat model: attackers exploit the reverse, different text that looks like the same thing.

Think of counterfeit currency. A forged bill works not because it is legal tender but because it reads as legal tender to a human glancing at it. The eye does the authentication, and the eye is coarse. Unicode gives an attacker a printing press with tens of thousands of glyphs, many of which render as pixel perfect twins of the letters your users trust. A Cyrillic "а" (U+0430) and a Latin "a" (U+0061) are different code points, sort differently, hash differently, and are indistinguishable in almost every font.

So the security question is never "what does this string look like?" It's "what does this string look like to the human, and does that match what the machine will do with it?" Every text security bug lives in the gap between those two.

What's actually happening.

Three distinct attack families exploit that gap. They share a root cause but need different defenses.
Homoglyph / confusable spoofing.

A homoglyph is a character that renders identically (or near identically) to another. A confusable is Unicode's formal term for the same idea, defined in UTS number 39 (Unicode Security Mechanisms).

The classic targets:

That last row matters: confusability isn't one to one. rn at small sizes reads as m, so rnicrosoft.com can pass for microsoft.com with zero non ASCII characters. Confusability is about rendered shape, not code point count.

The skeleton algorithm. UTS number 39 defines a confusable mapping and a derived skeleton function. The skeleton of a string replaces each character (or sequence) with a canonical representative of its confusability class. Two strings are "confusable" if. This is your detection primitive: you don't compare against a blocklist of known bad strings, you compute the skeleton of the untrusted string and check whether it collides with the skeleton of something you protect (a brand name, an existing username, a domain).
Common misconception: "I'll just strip non ASCII and I'm safe." No. Confusables exist within ASCII (l//I, /O, rn/m), and stripping non ASCII destroys legitimate names, José, Müller, 北京, turning an internationalization feature into a bug. The skeleton algorithm exists precisely because "just use ASCII" is both insufficient and unacceptable.
IDN homograph attacks (spoofed domains).

Domain names were ASCII only until Internationalized Domain Names (IDN) allowed Unicode. Since DNS itself stays ASCII, Unicode labels are encoded to Punycode (RFC 3492) with an prefix. becomes.

The attack: register where the first letter is Cyrillic U+0430. It's a different domain from apple.com at the byte level, resolves to your server, but renders identically in the address bar. This is the IDN homograph attack.

Browsers show Punycode when a label mixes scripts suspiciously, defeating the visual spoof.

The defense browsers converged on is a script mixing policy, drawn from UTS number 39 and the IDNA processing rules in UTS number 46: display a label as Unicode only if it passes restriction checks (roughly: single script, or one of a small set of allowed combinations like Latin+Han+Hiragana for Japanese). Otherwise show the raw Punycode so the spoof becomes visible gibberish. Registries add their own defense by refusing to register labels that mix scripts within one label.
Trojan Source (bidi override attacks).

This one targets source code review, not end users. Disclosed in 2021 as CVE 2021 42574 by Nicholas Boucher and Ross Anderson at Cambridge, under the name "Trojan Source."

Unicode has bidirectional (bidi) control characters for legitimately mixing left to right (Latin) and right to left (Arabic, Hebrew) text. Among them:
RLO U+202E, Right to Left Override
LRO U+202D, Left to Right Override
PDF U+202C, Pop Directional Formatting
RLI/LRI/PDI U+2066, 2069, isolates

These characters reorder how text is displayed without changing its logical byte order. A compiler reads logical order; a human reads display order. Insert bidi overrides inside comments or string literals and you can make code that executes one way but displays another, for example, a line that a reviewer reads as a harmless comment but that the compiler sees as live code, or an that renders as if the condition were reversed. The reviewer approves what they see; the machine runs what's really there.

Trojan Source works because the reviewer authenticates the display and the compiler executes the bytes, and bidi overrides split the two apart.

The defense is blunt and effective: ban bidi control characters (and other invisible formatting) in source code unless explicitly justified, and make your linter/CI fail on their presence. Related invisibles to watch: zero width space U+200B, zero width non joiner/joiner U+200C/U+200D (legitimate in emoji and some scripts, suspicious in identifiers), and the invisible mathematical operators.

The unifying frame.

All three attacks are identity confusion: an attacker makes string X pass as string Y for some authenticator (a human eye, a naive string compare, a code reviewer). Defense is always the same two moves, normalize to a canonical form, then compare or restrict on that canonical form, plus make the invisible visible at trust boundaries.

The workflow (copy this).

When you own a system that accepts identifiers from untrusted sources (usernames, display names, domains, package names, filenames, source code), set policy at each boundary:
Classify the field. Is this a machine identifier (must be unique, compared, routed on) or human display text (shown, never authenticated on)? The rules differ sharply.
For machine identifiers, define an allowed profile. Start from UTS number 39's identifier profile and UAX number 31 (identifier syntax). Decide: which scripts, whether mixing is allowed, whether digits/punctuation are allowed. Reject anything outside the profile at input time with a clear error, don't silently mangle it.
Normalize before storing or comparing. Apply NFC (Lesson 6) as the baseline. For case insensitive identifiers, apply Unicode case folding (Lesson 7), not naive toLowerCase.
Compute the confusable skeleton and check for collisions. Before accepting a new identifier, compute and query whether it collides with the skeleton of any existing identifier or any protected name. Collision becomes reject or flag for review. This is how you stop (Cyrillic) from registering next to apple.
Strip or reject invisible controls. Bidi overrides, zero width characters, and other default ignorable code points have no place in identifiers. In source code, fail CI on them.
At the display boundary, decide render as Unicode vs render as escape. Follow the browser precedent: single script or trusted mix renders natively; suspicious mixes render as Punycode/escaped/highlighted. Never render untrusted mixed script text as if it were trusted.
Log the raw bytes, not the rendering. Your audit trail must record what the machine saw (code points / hex), because the rendering is exactly what the attacker controlled.

The pipeline is a funnel: profile check, then normalize, then invisibility check, then skeleton collision check, reject early, store both the raw form and its skeleton.

Produce the artifact.

Build a confusable collision detector and run it against a real username table. Language agnostic; here's the shape in JavaScript using the / built in Intl where available, but the logic is what matters:

Your artifact is complete when you can feed it a list containing paypal, (Cyrillic а), paypa1 (digit one), and rnicrosoft/microsoft, and it reports every colliding pair with the shared skeleton. Then write the one paragraph policy note that must accompany it: which fields it guards, what happens on collision (hard reject vs human review), and why you log raw code points. If you can produce the detector and the policy note, you've proven the Text Security Architect rung, you can threaten model text and set system wide policy, not just decode it.

Pitfalls.
Blocklisting known bad strings instead of computing skeletons. The attacker space is combinatorially huge; you cannot enumerate it. Detect structurally (skeleton collision), never by list.
Normalizing for display but comparing raw (or vice versa). Pick one canonical form and use it for both storage and comparison. Mismatched normalization is itself a bypass: an attacker submits a form your comparison misses but your renderer collapses.
Using toLowerCase for case insensitive identity. It's locale dependent and not the same as Unicode case folding (the Turkish dotless i trap from Lesson 7 bites here). Use case folding.
Stripping all non ASCII as a "fix." Breaks legitimate international names and lulls you into false safety while ASCII only confusables (l/, rn/m) sail through.
Treating NFKC as a security control on its own. Compatibility normalization folds some confusables (e.g. fullwidth forms) but is not the confusables table and misses cross script twins. NFKC is a helper, not the detector.
Forgetting the display boundary. You can validate perfectly on input and still phish users if your UI renders untrusted mixed script text natively. Render decision is a separate control from input validation.
Letting bidi/zero width controls into source, logs, or terminals. Trojan Source generalizes: any place a human reviews text a machine will act on is vulnerable. Lint source; sanitize log rendering.

Terms used.
Homoglyph / confusable, characters that render identically or near identically; "confusable" is the formal Unicode term (UTS number 39).
Skeleton, canonical representative of a string's confusability class; two strings are confusable iff their skeletons are equal.
IDN (Internationalized Domain Name), a domain name containing non ASCII characters.
Punycode, the ASCII encoding of a Unicode domain label, prefixed (RFC 3492).
IDN homograph attack, registering a look alike domain using confusable characters.
Script mixing policy, rule that a label/identifier must be single script or a small allowed combination; the core IDN spoofing defense.
Bidi control characters, Unicode formatting codes (RLO U+202E, LRO, PDF, isolates) that reorder display without changing logical byte order.
Trojan Source (CVE 2021 42574), attack using bidi overrides to make source code display differently from how it compiles.
Default ignorable code points, characters (zero width spaces, joiners, some controls) meant to have no visible glyph; suspicious in identifiers.
UAX number 31, Unicode Annex on identifier syntax (what may start/continue an identifier).
UTS number 39, Unicode Technical Standard on Security Mechanisms (confusables, skeletons, restriction levels).
UTS number 46, Unicode IDNA Compatibility Processing (how to map/validate domain labels).

Going deeper.
UTS number 39, Unicode Security Mechanisms, the normative source for the confusables data file (confusables.txt), the skeleton algorithm, and identifier restriction levels. Start here for any real implementation.
UAX number 31, Unicode Identifier and Pattern Syntax, defines what a well formed identifier is; the profile you constrain usernames/code identifiers to.
UTS number 46, Unicode IDNA Compatibility Processing, the domain label mapping and validation rules browsers and registries implement.
"Trojan Source: Invisible Vulnerabilities" by Nicholas Boucher and Ross Anderson (University of Cambridge, 2021), the paper that disclosed CVE 2021 42574 and CVE 2021 42694; read it for the bidi and homoglyph in source threat model.
RFC 3492 (Punycode) and RFC 5890/5891 (IDNA2008), the domain encoding and internationalization specs underneath the machinery.
The Unicode "confusables.txt" data file itself, the actual mapping table; skim it once to see how coarse and how large the confusability space really is.

Check yourself.
Why is "reject all non ASCII" both insufficient and harmful as an anti spoofing policy?
What is a skeleton, and why do you compare skeletons instead of maintaining a blocklist of known bad strings?
How does a browser's script mixing policy defeat an IDN homograph attack, and what does the user actually see when it triggers?
In a Trojan Source attack, what exactly is the mismatch being exploited, what does the reviewer authenticate versus what runs?
You accept international usernames. Name the ordered stages of the input pipeline that guard against confusable collisions.

Answers
Insufficient because dangerous confusables exist within ASCII (l//I, /O, rn becomes m), so an all ASCII string can still spoof. Harmful because it breaks legitimate non ASCII names (José, Müller, 北京), turning i18n support into a bug, and creates false confidence.
A skeleton is the canonical representative of a string's confusability class (per UTS number 39): map each character to a prototype and renormalize. Two strings are confusable iff their skeletons are equal. You compute skeletons rather than blocklist because the attacker space is combinatorially enormous and cannot be enumerated, structural detection scales, lists don't.
The browser renders a label as native Unicode only if it's single script (or an allowed trusted mix); a suspicious mix like Latin+Cyrillic fails the check and is shown as raw Punycode. The user sees gibberish instead of apple.com, so the visual spoof collapses.
The reviewer authenticates the display order (what the editor shows after applying bidi controls); the compiler executes the logical byte order. Bidi override characters (e.g. U+202E) split the two so the same bytes read as benign to the human and malicious to the machine.
(a) Profile check, allowed scripts/chars per UAX number 31 + UTS number 39; (b) normalize, NFC plus Unicode case folding; (c) invisibility check, reject bidi/zero width/default ignorable controls; (d) skeleton collision check against existing and protected names; (e) accept, storing both the raw code points and the skeleton, and log raw bytes.

TL;DR.
Text security is identity confusion: an attacker makes string X pass as string Y for some authenticator (human eye, naive compare, code reviewer).
Homoglyphs/confusables (UTS number 39) render alike across scripts, and even within ASCII (l/, rn/m). Detect with the skeleton algorithm, never a blocklist.
IDN homograph attacks register look alike domains; browsers defend with a script mixing policy, showing suspicious labels as Punycode.
Trojan Source (CVE 2021 42574) uses bidi override characters so source code displays benign but compiles malicious. Ban bidi/invisible controls in code; fail CI on them.
Universal defense: normalize to a canonical form, compare/restrict on it, and make the invisible visible at trust boundaries.
Pipeline for untrusted identifiers: profile check becomes NFC + case fold becomes strip invisibles becomes skeleton collision check becomes store raw + skeleton, log bytes not renderings.
Distinguish machine identifiers (authenticated on, strict) from display text (shown, never authenticated, lenient but escaped when untrusted).
Canon: UTS number 39, UAX number 31, UTS number 46; Boucher & Anderson's Trojan Source; RFC 3492 Punycode.


Part 15. Debug.

Unicode & Text Encoding: Debugging at Staff Level.
Text bugs lie better than any other bug, because the evidence rewrites itself, every terminal, editor, and log viewer between you and the truth silently re decodes the string. Staff level debugging here is the discipline of getting to the bytes before the layers get to you.

The defining feature of this domain is that the bug is usually already invisible by the time you see it. A byte got decoded wrong three hops upstream, stored, retrieved, re decoded, and rendered, and now you're staring at or or nothing at all, trying to reason backward through a chain of custody where every link had a chance to lie. The engineers who are slow at these bugs guess at encodings and toggle config until the symptom moves. The engineers who are fast do the opposite: they refuse to trust any rendering, get the raw bytes, and replay the crime until the exact garbage reproduces. When your reproduction matches the report byte for byte, you have not just a theory, you have the fingerprint.

How this layer fails.

The failure modes here are specific and, once you've named them, recognizable on sight. This is a taxonomy worth memorizing, because in this domain the shape of the garbage names the cause.
Decode under wrong charset (classic mojibake). Correct bytes, wrong decoder ring. UTF 8 bytes read as Latin 1 or Windows 1252 gives the signature. The bytes are innocent; a declaration lied. This is the most common failure in the domain and the most reversible.
Double encoding. The output of one wrong decode gets re encoded and stored, so becomes becomes style sludge. Each round adds a layer of prefixes. Recognizable because the garbage is garbage of garbage, regular, nested, and reversible if you unwind it the exact number of times it was wound.
Information destroying corruption (U+FFFD). A decoder hit bytes it couldn't interpret and substituted the replacement character. Unlike mojibake, this is lossy, the original bytes are gone, overwritten by U+FFFD. No transcode brings them back. The single most important early distinction you make is mojibake (reversible) vs replacement damage (not).
The BOM as an invisible first character. A UTF 8 BOM (, U+FEFF) rides at the front of a file and shows up as an invisible character that breaks JSON parsers, corrupts the first CSV header, or makes a string comparison fail for no visible reason. The bug is a character you literally cannot see in any rendering, only in the hex.
Ruler mismatch (the four lengths). Code measures a string with the wrong unit: a "max 20 characters" limit counts UTF 16 code units and rejects a valid 12 emoji name; a substring splits a surrogate pair and produces a lone surrogate; a truncation cuts through a grapheme cluster and orphans a combining mark or a ZWJ. The string is fine; the measurement is wrong. See L05.
Normalization drift. Two strings that render identically won't compare equal, deduplicate, or match a lookup, because one is NFC ( = U+00E9) and the other is NFD (e + U+0301). Filenames from macOS arrive decomposed; user input arrives composed; your index has both and thinks they're different people. See L06.
Locale sensitive casing and collation bugs. A locale less toLowerCase mangles the Turkish i/ and lets admin and style tricks through, or code point sort order puts Z before a and every non ASCII name at the bottom. The operation ran; it ran under the wrong locale opinion. See L07.
The emoji stress fracture. Multi code point emoji, ZWJ families, skin tone modifiers, flags, keycaps, expose every latent ruler and normalization bug at once. A reversed string mangles the joiners, a database column max length rejects a flag, a cursor lands in the middle of a family. Emoji don't introduce new bugs so much as detonate the ones you already had. See L08.
Ill formed strings. Lone surrogates (from a bad UTF 16 slice), overlong UTF 8 encodings, or unpaired code units that are technically not valid Unicode but got stored anyway. These blow up at the next boundary that validates strictly, a serializer, a database, a different language runtime, far from where they were created.

The triage sequence.

The first fifteen minutes decide whether this is a twenty minute bug or a two day one. The order below is not arbitrary; each step either produces the ground truth the next step needs, or rules out an entire branch of the taxonomy.

First: get the raw bytes of the failing string. Nothing before this. Hex dump the exact field, not a screenshot of it, not a copy paste through three clipboards (which re encode). Everything downstream is a theory; the bytes are the fact. If you cannot get the bytes out of the system, that is your first problem to solve, before the actual bug. You do this first because every other diagnostic tool decodes, and decoding is precisely the operation under suspicion.

Second: classify reversible vs lossy. Scan the bytes for (U+FFFD, the replacement character in UTF 8). If replacement characters are baked into the stored bytes, the original information is gone, this is now a data recovery and prevent recurrence problem, not a repair problem, and you should stop hunting for a transcode that will never exist. If there are no replacement characters, the data is likely intact and reversible, and the rest of triage is about finding which decode to apply. You make this cut second because it determines whether the remaining twelve minutes are even worth spending on repair.

Third: match the byte pattern to a named crime. prefixed pairs becomes UTF 8 as Latin 1. sequences becomes UTF 8 curly quotes/dashes through Windows 1252. at offset zero becomes UTF 8 BOM. Nested becomes double encoding. Reading the bytes against the taxonomy in L09 usually names the exact wrong decode in under a minute. You do this third because a named crime tells you where to look in the pipeline, you now know the two encodings involved and can go find the hop where they disagree.

Fourth (only if the bytes look correct): suspect the non byte layer. If the hex dump shows well formed UTF 8 and no BOM, the problem is not encoding, it's normalization, ruler mismatch, or collation. Pivot to a REPL and enumerate code points and the four lengths. This is the branch where "the bytes are fine but the string still misbehaves" lives, and starting here when the bytes are not fine wastes the whole session. That's why it's fourth: you only reach it after the byte layer is cleared.

Localizing the fault.

The search space in a text bug is the pipeline, and the winning move is always to cut it in half by comparing bytes at two points and asking "was it already wrong here?"

Bisect the chain of custody. Bytes travel producer becomes transport becomes storage becomes retrieval becomes render. Capture the raw bytes at the midpoint of that chain and compare them to the source. If the midpoint is already corrupt, the crime happened upstream; if it's still clean, downstream. Two dumps halve the pipeline. Repeat. This is binary search over hops, and it converges in log time on the single boundary where clean bytes became garbage, which is nearly always one hop, not a diffuse rot.

Bisect the declaration stack. Every hop declares an encoding: HTTP charset, DB charset, connection charset, terminal locale. Walk them and find the two that disagree. The corruption is at the seam between a layer that wrote UTF 8 and the next layer that read it as something else. You don't need to inspect the data at every hop if you can catch the declarations lying to each other, the mismatch localizes the fault by itself.

Bisect the ruler. For length/slice/truncation bugs, print all four lengths (bytes, code units, code points, graphemes) of the offending string in a REPL. The length that disagrees with what your code assumed is the bug's location, you now know exactly which operation is holding the wrong ruler, and you go find that one call.

Bisect the input, not just the code. When a batch job corrupts some rows, binary search the data: which specific characters trigger it? It's almost always the astral plane characters (emoji, rare CJK, the four byte UTF 8 sequences), the combining marks, or the RTL/bidi characters. Narrowing to the triggering character class tells you the failure mode (surrogate handling, three byte utf8 column, normalization) before you've read a line of the code.

Minimize to the shortest reproducing string. Strip the input down to the fewest code points that still reproduce. A bug that needs exactly "base letter + combining mark" is a normalization bug; one that needs exactly a surrogate pair is a UTF 16 bug; one that needs a ZWJ is a segmentation bug. The minimal reproduction is the diagnosis.

The hard bugs.

The double encoding onion. Someone "fixed" a mojibake bug by adding a compensating re decode downstream instead of fixing the layer that lied. Now text is decoded wrong, then decoded wrong again to compensate, and the two errors sometimes cancel, so it looks fine for ASCII and shatters on the first accented character or emoji. The nightmare is that every layer looks locally correct and the bug only exists in the composition. How you corner it: dump bytes at every hop and find where the count of prefixes changes. Each encode/decode adds or removes exactly one layer of the onion. You don't reason about it, you count the layers in the hex and remove the compensating hack at its source, then fix the original lying declaration. Never add a third re decode; that's how the onion grew.

The intermittent astral plane failure. A system works for months, then corrupts or crashes on specific rows. The trigger is four byte UTF 8, an emoji, a rare CJK character, an astral plane code point, hitting a layer that only handles the BMP: a MySQL utf8 column (three byte max), a UCS 2 era API, a regex that assumed one code unit per character. It's prod only and data dependent because your test fixtures were all ASCII and Latin 1. How you corner it: the moment a bug is "only some rows," you suspect the astral plane and grep the failing rows for four byte sequences. The fix is at the layer that truncated or rejected them, a real four byte capable column, surrogate aware slicing per L04, and the prevention is emoji in your fixtures forever after.

The normalization heisenbug in the equality path. A user can't log in, a dedup silently keeps two "identical" records, a cache never hits, because one code path normalizes and another doesn't, so canonically equal strings compare unequal. It's a heisenbug because the moment you print both strings to investigate, your terminal or editor may normalize them on the way to the screen and they look identical, hiding the exact difference you're chasing. How you corner it: never trust the rendered strings, enumerate both in notation in a REPL, where U+00E9 vs is impossible to miss. Then find the one boundary that failed to normalize and move normalization to where all paths pass through it, per L06. The bug is never "normalize harder"; it's "normalize consistently, at one place."

The Turkish i class of locale bugs. Authentication or uniqueness checks that work everywhere except one locale, because a locale sensitive case operation mapped a character differently, the Turkish dotless i is the archetype, where I.toLowerCase is not i under a Turkish locale. It's prod only in one region and nearly impossible to reproduce if your dev machine's locale differs from the server's. How you corner it: when a string bug correlates with geography or server locale, suspect a locale less or wrong locale casing/collation call in the path. Reproduce by forcing the locale, then move every identity comparison to locale independent case folding, never locale sensitive lowercasing, per L07.

The invisible character parser break. A file parses fine locally and fails in the pipeline, or vice versa, because of a character with zero visible width: a UTF 8 BOM at offset zero, a zero width space pasted from a rich text source, a stray ZWJ, a non breaking space where a regular space was expected. The nightmare is that the character is invisible in every editor, so diffs, code review, and screenshots all show two identical looking strings. How you corner it: the instant a bug is "these two look the same but behave differently," you stop looking and dump the bytes. The invisible character is loud in hex (, ) and silent everywhere else. This is the purest example of why the byte dump is always the first move.

False trails.
"The database is corrupting my data." Usually the database is storing your bytes faithfully and the connection charset is decoding them wrong on the way out, or worse, the column type silently truncated a four byte character. The data at rest is often fine; the retrieval declaration lied. Dump the stored bytes directly before you blame storage.
"The font is broken / this character doesn't exist." A tofu box (□) or missing glyph looks like corruption but often means the bytes and code point are perfectly correct, the font just has no glyph for that code point. This is a rendering gap, not an encoding bug, and no amount of transcoding fixes it. Check whether the code point is right before you touch the encoding pipeline.
"Just set everything to UTF 8 and it'll be fixed." Toggling config to UTF 8 after corruption has occurred often makes it worse, it can double encode already mojibaked text or lock in replacement damage. Encoding config prevents future corruption; it does not repair past corruption. Those are two different jobs and conflating them is the most common way a text incident gets worse during the fix.
"It's fine, it works on my machine." The most reliable false negative in the domain. Your machine's OS locale, terminal encoding, and default charset differ from production's, so the exact same code takes a different decode path. "Works locally" is nearly meaningless for text bugs; only "works with identical locale and charset config" counts.
"The length looks right to me." A human eye counts graphemes; the code counts code units or code points; the two agree for ASCII and diverge exactly on the characters in the bug report. Trusting your visual character count over the four ruler enumeration sends you looking for a phantom off by one in logic that is actually measuring correctly for the wrong unit.

When to stop debugging.

Text corruption has a brutal asymmetry: if replacement characters (U+FFFD) are already in your stored data, the information is gone, and no amount of root causing recovers it. The instant triage shows lossy damage, the job changes from "recover" to "stop the bleeding and prevent recurrence", because every minute the broken pipeline keeps running, more good bytes turn into. That's a stabilize first situation: cut off the corrupting write path (pause the import, roll back the deploy that changed a charset, fail closed) before you spend another minute on forensics. The corruption rate, not the elegance of the root cause, sets your clock.

The mitigate first judgment call: if a charset or normalization change shipped and text is actively corrupting on write, roll back first, root cause second. A rollback stops new damage and buys you a calm window to do the byte level forensics properly, whereas debugging live means the evidence pool is growing more polluted by the second. The staff move is recognizing that ongoing corruption is a data loss event, and data loss events are stabilized before they're understood.

But stabilize without destroying evidence, text bugs are uniquely easy to erase while "fixing." Before you re run an import, migrate a column, or bulk transcode a table, snapshot the raw bytes of the affected data first. The corrupted bytes are your only fingerprint of what the wrong decode was; a well meaning repair that overwrites them in place leaves you unable to prove reversibility or to unwind a double encoding, because you've destroyed the very layers you needed to count. Preserve the raw bytes, reproduce the exact garbage in a sandbox from those bytes, prove the repair round trips losslessly on the sample, then apply it to production. The order is: stop the bleeding, snapshot the wound, reproduce in the lab, prove the fix reverses cleanly, apply. Skipping the snapshot to save five minutes is how a recoverable mojibake bug becomes permanent data loss.

See also.
Tools, the instrument panel this playbook runs on.
Concepts, the ten rung ladder every failure mode here maps back to.
L09, Mojibake and BOM Forensics, the byte signature forensics at the heart of the triage sequence.
L05, Grapheme Clusters, the four ruler thinking behind every length and truncation bug.
Debugging, the general systematic debugging discipline this specializes.
Input Validation & Output Encoding, where ill formed and adversarial strings become a security problem.
Regex, where Unicode awareness (or its absence) quietly breaks pattern matching.


Part 16. Tools.

Unicode & Text Encoding: Tools.
Your instruments for reading bytes, replaying the crime, and proving which decoder lied, because in this domain the answer is never "the string looks wrong," it's "these exact bytes decoded under that exact charset."

Every hard text bug in this guide comes down to a disagreement about which of the four rulers you're holding (bytes, code units, code points, graphemes) and which encoding turned one into another. The tools below exist to collapse that ambiguity fast. The staff move is not knowing the tools, it's reaching for the raw bytes first, always, before you trust any rendering. A terminal, an editor, a browser, and a database will each lie to you in a different dialect. A hex dump does not.

The toolbox at a glance.

Core tools, deeply.

The hex dump, your ground truth.

What it is. xxd, anything that shows you bytes as bytes, with an ASCII gutter. This is the single most important instrument in the domain, because it is the one thing in your entire stack that does not decode.

How a staff engineer actually uses it. Not "let me glance at the file." You dump the specific bytes around the corruption and read them against the UTF 8 bit packing scheme from L03 in your head. You see and you know instantly: lead byte + continuation, two byte sequence, U+00E9, correctly encoded UTF 8. You see and you know you're looking at double encoded (the got itself re run through UTF 8 as if it were two Latin 1 characters). The hex is a receipt; the byte patterns are signatures. You pipe the exact failing field through a dump before you form any theory. When someone shows you a screenshot of garbage, your first sentence is "get me the bytes."

One power move. When a bug report says "there's an invisible character breaking my parser," dump the region and scan the ASCII gutter for at the very start (UTF 8 BOM, U+FEFF, the classic invisible first character bug from L09) or for sequences (the U+2000 block: non breaking spaces, directional marks, the ZWJ ). The eye that has memorized a dozen byte prefixes solves in ten seconds what a debugger never surfaces, because the debugger prints the decoded string and the whole point is that the character is invisible once decoded.

Its blind spot. A hex dump tells you the bytes and nothing about intent. It cannot tell you what encoding the author meant, only what the bytes are consistent with, and many byte sequences are valid under several encodings. e9 alone is in Latin 1 and an ill formed lead byte in UTF 8; the dump shows you e9 and shrugs. It also can't tell you whether corruption already happened upstream of the file you're holding. Ground truth, yes, but ground truth about this artifact, not the whole pipeline.

iconv, the crime reconstruction rig.

What it is. A command line transcoder: decode bytes as one charset, re encode as another. The lab bench where you replay corruptions and test repairs.

How a staff engineer actually uses it. Mojibake is a two step crime: the right bytes got decoded under the wrong charset, then often re encoded and stored. iconv lets you replay both steps and the inverse. You have on screen and you suspect "UTF 8 bytes read as Latin 1." You take the displayed text, encode it back to Latin 1 bytes, then decode those bytes as UTF 8, if falls out, your theory is proven and you now know the exact repair. This is the disciplined version of guessing: you don't eyeball it, you round trip it and watch it either reconstruct clean text or produce more garbage.

One power move. Use iconv to confirm reversibility before you attempt a bulk repair. Run the candidate decode over a sample of the corrupted column and check that re encoding reproduces the stored bytes exactly. If it round trips losslessly, the damage is reversible and you can fix the whole table with confidence. If it doesn't, if U+FFFD replacement characters have already been baked in, you know the information is gone and no transcode will bring it back (see the false trails below). Proving reversibility first is what separates a repair from making it worse.

Its blind spot. iconv operates purely on bytes and named charsets. It has no idea about normalization forms, grapheme boundaries, or collation, a string can transcode perfectly and still be "wrong" because it's NFD where your database expects NFC. It also can't detect the original encoding for you; you supply the hypothesis, it only tests it. And once replacement characters or double encoding have destroyed information, iconv will cheerfully transcode the damage without a word of warning.

The runtime REPL, where the platform confesses.

What it is. A live node or python3 session. The fastest way to see how your actual runtime measures and mangles a string, as opposed to how the standard says it should.

How a staff engineer actually uses it. The four rulers problem from L05 is invisible until you make a platform show its work. You paste the emoji or accented string into a REPL and ask it every length at once: byte length of the UTF 8 encoding, (which in JS is UTF 16 code units, the lie from L04), spread into array length (code points), and segmenter length (graphemes). Four different numbers for one visible string is not a bug, it's the whole domain in one screen. You reproduce the customer's "my 10 character limit rejected a 3 emoji name" bug in fifteen seconds because you can see the field is measuring the wrong ruler.

One power move. Keep a two line probe ready that prints all four lengths plus the code points in notation for any input. When a bug lands, you paste the offending string and the diagnosis is on screen before you've finished reading the ticket, you can see the lone surrogate, the trailing combining mark, the unexpected variation selector. The staff engineer doesn't reason about what the string might contain; they make the runtime enumerate it.

Its blind spot. A REPL shows you one platform's behavior, and platforms disagree loudly, JS counts UTF 16 code units, Python 3 counts code points, Go ranges over runes, Swift over graphemes. The bug may only exist at the seam between two of them, which no single REPL reveals. And REPLs happily normalize or re encode on paste (your terminal, clipboard, and font all get a vote), so a character can change identity between the ticket and your prompt, which is exactly why the hex dump, not the REPL, is the ground truth.

ICU and the standard library Unicode services.

What it is. ICU (International Components for Unicode) and its platform surfaces, Intl.Collator, Intl.Segmenter, String.prototype.normalize, Python's unicodedata, ICU's BreakIterator and Normalizer. The reference implementation of the algorithms in L06, L07, and L08.

How a staff engineer actually uses it. As the authority you defer to, not code you reimplement. When two strings that look identical won't compare equal, you don't write a character loop, you normalize both to NFC and compare, and you trust ICU's normalization over any intuition. When sort order looks wrong, you reach for a locale aware collator instead of on raw code points, because you know code point order is not alphabetical order and never was. When you need to truncate a display name safely, you segment with a grapheme break iterator rather than slicing by index. The whole posture is: Unicode already solved this correctly and painfully; your job is to call the right service with the right locale, not to relitigate the Turkish dotless i trap by hand.

One power move. Pin normalization and case folding to the boundary of your system and route every comparison through ICU with an explicit locale. The staff instinct is that casing and collation are locale opinions, not string operations, so you never call a locale less toLowerCase in a security or identity path (that's how the Turkish i/ bug ships), and you never compare what you haven't folded. Making ICU the single chokepoint for these operations is the setup that prevents a whole class of bugs from ever being written.

Its blind spot. ICU tells you what's correct per the Unicode standard and CLDR data, which is not always what your legacy data or your peer systems actually did. Its correctness is also versioned: normalization is stable, but segmentation rules and emoji sequences evolve with Unicode releases, so two services on different ICU/CLDR versions can segment the same emoji family differently. And ICU says nothing about the byte layer, it operates on already decoded strings, so it is useless for the mojibake and BOM problems where the corruption happened before anything became a string.

The charset declaration audit.

What it is. Not one tool but a discipline: walking every layer that declares an encoding, the HTTP charset, the document's, the database and connection charset, the file's BOM, the terminal's locale, and checking whether they agree.

How a staff engineer actually uses it. Every mojibake bug from L09 is ultimately two layers declaring different encodings and one of them winning silently. So when garbage appears, you don't stare at the garbage, you enumerate the declarations along the path the bytes traveled and look for the disagreement. Bytes were written as UTF 8 but the connection charset says latin1? There's your crime scene. The database column is utf8 (which in MySQL famously means three byte max, not real UTF 8) so a four byte emoji got truncated or rejected? There's your crime scene. You treat the pipeline as a chain of custody and find the link where the label stops matching the contents.

One power move. Draw the byte's journey as a line, producer, transport, storage, retrieval, render, and annotate each hop with the encoding it declares and the encoding the bytes actually are. The disagreement is almost always at a single hop, and once you can see the whole chain the fix is obvious: make the lying layer tell the truth, don't add a compensating re decode downstream (compensating hacks are how you get double encoding).

Its blind spot. Declarations are claims, and claims can be absent or wrong, plenty of systems send no charset at all and lean on a default, or send while writing Windows 1252. The audit tells you what each layer promises, not what it did; only the hex dump closes that gap. And it can't see corruption that happened inside a black box component you don't control, where bytes went in clean and came out mojibake with every visible declaration still saying UTF 8.

Choosing under pressure.

"Text is showing up as garbage (, )." Hex dump first, get the raw bytes of the failing field. Match the byte pattern against the mojibake taxonomy in L09 to name the crime. Then iconv to prove the decode chain and test the repair. Only after you know the bytes do you touch the charset declaration audit to find where the wrong decode happened. Never start by editing config to "try utf 8", you'll paper over the symptom and often double encode.

"Two strings look identical but won't compare equal." This is a normalization problem, not an encoding problem, skip the hex dump instinct. Drop into a REPL, print both strings' code points in notation, and you'll see one is precomposed ( = U+00E9) and the other decomposed (e + U+0301). Normalize both to NFC via ICU and compare. If they're still unequal, look for invisible characters, a trailing ZWJ, a variation selector, a stray BOM, again visible only in the code point enumeration.

"My length check / truncation / slice is behaving weirdly with emoji or accents." REPL, immediately, printing all four lengths. The number that surprises you tells you which ruler your code is wrongly using. The fix is almost always to switch that operation to grapheme segmentation via Intl.Segmenter or ICU BreakIterator, per L05 and L08. Do not "fix" it by rejecting the input.

"Is this username / domain / identifier trying to spoof another one?" Inspect the code points first, a character inspector reveals the Cyrillic (U+0430) hiding among Latin letters. Then reach for the standard's confusables and skeleton machinery (UTS number 39) via ICU rather than eyeballing, and apply the NFKC + case fold identifier pipeline from L10. The eye is exactly the wrong instrument here; that's the entire attack.

Setup that pays rent.

The incident is not the time to discover you can't see your own bytes. Instrument before you need it.
Make raw bytes reachable in production paths. A debug endpoint, log formatter, or admin view that can render the hex of a stored field on demand. The single most common reason a text incident drags on is that nobody can get the raw bytes out of the running system, so everyone argues over decoded screenshots. Build the byte peek before you need it.
Pin encoding at every boundary, explicitly, and log the decision. UTF 8 at rest, UTF 8 on the wire, a database and connection charset that means real four byte UTF 8 (on MySQL that's utf8mb4, not utf8, a config key worth getting exactly right). Never rely on a platform default, because defaults differ by OS locale and that's a bug that only reproduces on one machine. Log the charset you decoded with at each ingest point so the chain of custody is in your logs, not your memory.
Normalize at the border, once, and record where. Choose NFC as the canonical stored form (the web's de facto form from L06), normalize on the way in, and document the boundary so future engineers don't double normalize or normalize in the middle. Equally important: write down where you must not normalize, passwords, cryptographic signatures, and raw payloads, per L10, because a well meaning normalize in an auth path silently changes what users typed.
Route all comparison, casing, and sorting through one locale aware chokepoint. A single module that owns fold, collate, and segment, backed by ICU, so no one ever calls a locale less toLowerCase in an identity check and ships the Turkish i bug. Centralizing these operations means the correct behavior is the default behavior, and the dangerous primitives are one lint rule away from being caught.
Add emoji and combining marks to your test fixtures now. Seed test data with a ZWJ family emoji, a skin tone modified profession, a flag (regional indicator pair), a decomposed accented name, and a right to left string. These are the harshest stress tests your text code will face (L08), and finding out your length limits, cursor logic, and database columns break on them is a fixture you write, not a customer you lose.

See also.
Concepts, the ten rung ladder these tools operate on.
Debugging at Staff Level, the playbook these instruments feed.
L09, Mojibake and BOM Forensics, the byte signature reading these tools automate.
i18n & Localization, where encoding, collation, and normalization become product requirements.
Input Validation & Output Encoding, the security facing sibling of the charset declaration discipline.


Part 17. Dictionary.

Unicode & Text Encoding, Dictionary.

A.

ASCII, A 7 bit character encoding from 1963 that maps 128 values (0, 127) to English letters, digits, punctuation, and control codes. It is the common ancestor of most modern encodings; UTF 8 was deliberately designed so that any pure ASCII file is already valid UTF 8.

B.

Basic Multilingual Plane (BMP), Plane 0 of Unicode, covering code points U+0000 through U+FFFF. It holds most characters in everyday use for living languages, which is why 16 bit encodings once seemed sufficient, and why UTF 16 needed surrogates when Unicode outgrew it.

bidi override (Trojan Source), Unicode bidirectional control characters (like U+202E RIGHT TO LEFT OVERRIDE) that force text to render in a different order than it is stored. The "Trojan Source" attack embeds them in source code so that what a human reviewer sees differs from what the compiler executes.

byte, An 8 bit unit of storage, the atom of files and network streams. Bytes are not characters: a single character may occupy one to four bytes in UTF 8, and interpreting bytes as text always requires knowing the encoding.

byte order mark (BOM), The code point U+FEFF placed at the start of a text stream to signal encoding and byte order. It is essential for distinguishing UTF 16LE from UTF 16BE, optional and often unwanted in UTF 8 (where it appears as the bytes EF BB BF and can break scripts, JSON parsers, and shebang lines).

C.

canonical equivalence, The Unicode relationship between sequences that represent the exact same abstract character and should be indistinguishable, such as precomposed é (U+00E9) and e + combining acute (U+0065 U+0301). Canonically equivalent strings should display and behave identically, but naive byte comparison sees them as different.

case folding, Mapping text to a canonical caseless form for case insensitive comparison. It resembles lowercasing but is a distinct, more aggressive operation defined by Unicode (e.g., German ß folds to "ss"), and unlike case mapping it is designed to be locale independent by default.

case mapping, Converting characters between uppercase, lowercase, and titlecase forms. Unlike ASCII's simple ±32 trick, Unicode case mapping is context and locale sensitive, can change string length (ß becomes SS), and is not always round trippable.

character encoding, A scheme for representing characters as bytes. Conceptually two layers: a mapping from characters to numbers (the coded character set, e.g., Unicode) and a mapping from those numbers to byte sequences (the encoding form, e.g., UTF 8). "Plain text" without a known encoding is just bytes.

CLDR (Common Locale Data Repository), The Unicode Consortium's database of locale specific rules and data: how each language sorts, formats dates and numbers, names months, pluralizes, and more. It supplies the per locale tailorings that the Unicode Collation Algorithm applies on top of its default ordering.

code page, A legacy vendor specific table mapping the 256 possible byte values to characters (e.g., IBM/DOS code page 437, Windows code page 1252). Different code pages assign different characters to the same bytes, which is the root cause of classic mojibake.

code point, A number in Unicode's range 0 to 0x10FFFF assigned (or reserved) for a character, written like U+0041. It identifies an entry in the Unicode codespace, independent of how it is stored in bytes; one on screen "character" may be several code points.

code unit, The minimal unit a particular encoding form works in: 8 bits for UTF 8, 16 bits for UTF 16, 32 bits for UTF 32. A single code point may need multiple code units, this gap is exactly why JavaScript's is 2.

collation, Determining the sort order of strings. Correct collation is language dependent (Swedish sorts ö after z; German sorts it near o) and cannot be done by comparing code points or bytes; that only yields "binary order," which no human alphabet follows.

combining mark, A code point that modifies the preceding base character rather than standing alone, such as U+0301 COMBINING ACUTE ACCENT. Combining marks let Unicode compose accented and decorated characters instead of encoding every combination, and multiple marks can stack on one base.

compatibility equivalence, A weaker Unicode equivalence between characters that represent the same abstract content but with formatting or stylistic differences, such as ﬁ (the ligature U+FB01) and "fi", or superscript ² and 2. Compatibility normalization (NFKC/NFKD) erases these distinctions, useful for searching, lossy for display.

confusables, Characters or sequences that look alike to humans, as catalogued in Unicode's confusables data (e.g., Latin "a" and Cyrillic "а"). Security sensitive systems use confusables data to detect spoofed identifiers, usernames, and domain names.

continuation byte, In UTF 8, a trailing byte of a multi byte sequence, always of the form 10xxxxxx (0x80, 0xBF). Because this bit pattern can never begin a character, a decoder can tell at any byte whether it is mid character, the key to UTF 8's self synchronization.

D.

decoding, Converting bytes back into characters using a specified encoding. Decoding with the wrong encoding is how mojibake is born; decoding invalid sequences typically produces U+FFFD replacement characters or an error, depending on the error policy.

double encoding, Encoding already encoded text a second time, classically decoding UTF 8 bytes as Latin 1 and then re encoding the garbage as UTF 8. It turns é (C3 A9) into Ã© (C3 83 C2 A9), and each extra round doubles the damage: é becomes Ã© becomes Ã‒Â© style debris.

E.

emoji modifier (skin tone), One of the five Fitzpatrick scale code points (U+1F3FB, U+1F3FF) that, placed after a human emoji, changes its skin tone. 👋🏽 is two code points rendering as one glyph, another reason emoji break length and slicing assumptions.

encoding (verb), Converting characters into bytes under a specific encoding scheme, the inverse of decoding. A string in memory has no bytes until you encode it; "save as UTF 8" is an encoding step.

endianness, The order in which a multi byte value's bytes are stored: big endian (most significant first) or little endian (least significant first). It matters for UTF 16 and UTF 32, where the same code point yields different byte sequences on different architectures, hence the BOM. UTF 8 has no endianness problem because its code unit is one byte.

extended grapheme cluster, The precise Unicode defined (UAX number 29) unit corresponding to a user perceived character: a base code point plus everything bound to it, combining marks, ZWJ sequences, emoji modifiers, regional indicator pairs. This is what should count as "one character" for cursor movement, deletion, and string reversal.

G.

grapheme cluster, The informal name for a user perceived character that may span multiple code points, such as é as e + combining accent, or a family emoji built from several code points joined by ZWJs. "Extended grapheme cluster" is the exact modern definition; in practice the terms are used interchangeably.

grapheme segmentation, The process of splitting a string into grapheme clusters, specified by Unicode UAX number 29. Required for correct character counting, truncation, and reversal; exposed in libraries like ICU and JavaScript's Intl.Segmenter because naive code unit slicing can cut characters in half.

H.

high surrogate, A UTF 16 code unit in the range U+D800, U+DBFF, the first half of a surrogate pair. It carries the upper 10 bits of the offset above U+FFFF and is meaningless on its own.

homoglyph, A character that is visually identical or near identical to another, such as Cyrillic а (U+0430) versus Latin a (U+0061), or the digit 0 versus letter O. Homoglyphs enable spoofing attacks on domains, usernames, and code identifiers.

I.

IDN (Internationalized Domain Name), A domain name containing non ASCII characters, such as münchen.de. Because DNS itself only handles ASCII, IDNs are transmitted in Punycode form (xn mnchen 3ya.de), and their existence created the homoglyph phishing problem (е.g., "аpple.com" with a Cyrillic а).

L.

Latin 1 (ISO 8859 1), An 8 bit encoding extending ASCII with Western European characters in 0xA0, 0xFF. Notable because its 256 byte values map exactly to Unicode's first 256 code points, and because it is frequently confused with Windows 1252, which differs in the 0x80, 0x9F range.

lead byte, In UTF 8, the first byte of a character's sequence. Its high bits announce the sequence length: 0xxxxxxx is a complete 1 byte (ASCII) character, 110xxxxx starts a 2 byte sequence, 1110xxxx a 3 byte, 11110xxx a 4 byte.

locale, An identifier bundling language, region, and optional variants (like en US, tr TR, de DE) that selects culture specific behavior: sorting, casing, date and number formats. Many text operations that look universal, collation, case mapping, are actually locale dependent.

lone surrogate, A surrogate code unit appearing without its partner, typically produced by slicing a UTF 16/JavaScript string in the middle of a surrogate pair. Lone surrogates are ill formed: they cannot be encoded to valid UTF 8 and usually become U+FFFD when converted.

low surrogate, A UTF 16 code unit in the range U+DC00, U+DFFF, the second half of a surrogate pair, carrying the lower 10 bits of the offset above U+FFFF.

M.

mojibake, Garbled text produced by decoding bytes with the wrong encoding, the classic symptom being "Ã©" where "é" was intended (UTF 8 bytes read as Latin 1/Windows 1252). The word is Japanese for "character transformation," coined by users who saw it constantly in the code page era.

N.

NFC (Normalization Form C), Canonical decomposition followed by canonical composition: combining sequences are recombined into precomposed characters where possible (e + ´ becomes é, U+00E9). The dominant form on the web and the usual right answer for storage and interchange.

NFD (Normalization Form D), Canonical decomposition: precomposed characters are split into base + combining marks in canonical order (é becomes e + U+0301). Used internally by some systems, notably classic macOS HFS+ filenames, which is why files round tripped through a Mac can compare unequal to their NFC twins.

NFKC (Normalization Form KC), Compatibility decomposition followed by canonical composition: in addition to NFC's work, it erases formatting distinctions, ligature ﬁ becomes fi, fullwidth Ａ becomes A, ² becomes 2. Lossy by design; appropriate for identifiers, search keys, and security checks, not for preserving text.

NFKD (Normalization Form KD), Compatibility decomposition without recomposition: the fully decomposed, compatibility flattened form. The decomposed counterpart of NFKC.

normalization, Converting a string to one of the four standard Unicode forms (NFC, NFD, NFKC, NFKD) so that equivalent strings become byte identical and comparable. Without it, "café" can fail to equal "café" because one uses a precomposed é and the other a combining sequence.

O.

overlong encoding, An ill formed UTF 8 sequence that encodes a code point in more bytes than necessary, such as C0 AF for "/" instead of 2F. The spec bans them because decoders that accepted overlongs let attackers smuggle characters (like path separators or NUL) past byte level security filters.

P.

plane, One of 17 blocks of 65,536 code points that partition the Unicode codespace (planes 0, 16, U+0000 to U+10FFFF). Plane 0 is the BMP; planes 1, 16 are the supplementary planes.

precomposed character, A single code point representing a base character plus diacritic(s), like é (U+00E9) or ñ (U+00F1), included in Unicode largely for round trip compatibility with legacy encodings. Each has a canonical decomposition into base + combining marks.

punycode, The ASCII compatible encoding (RFC 3492) that represents Unicode domain labels using only letters, digits, and hyphens, prefixed with "xn ". It is how IDNs travel through ASCII only DNS: münchen becomes xn mnchen 3ya.

R.

regional indicator, One of the 26 code points U+1F1E6, U+1F1FF representing letters A, Z; a pair of them forms a country flag emoji (🇫 + 🇷 renders as the French flag). A single regional indicator is valid but flagless, and segmentation must pair them correctly or flags split in half.

replacement character (U+FFFD), The black diamond with a question mark (�) that decoders substitute for bytes they cannot interpret. Seeing it means data was already damaged or misdecoded upstream; the W3C/WHATWG best practice is one U+FFFD per maximal bad subsequence rather than per bad byte.

S.

self synchronizing, The UTF 8 property that character boundaries are detectable from any position in the stream, because lead bytes and continuation bytes have disjoint bit patterns. A decoder that lands mid character can resynchronize by skipping at most three bytes, corruption stays local, and byte oriented tools (grep, strchr on ASCII delimiters) keep working, central to why UTF 8 won.

supplementary (astral) planes, Planes 1, 16, holding code points above U+FFFF (U+10000, U+10FFFF): most emoji, historic scripts, rare CJK ideographs, mathematical alphanumerics. "Astral" is informal jargon. These are the characters that require surrogate pairs in UTF 16 and 4 bytes in UTF 8.

surrogate pair, Two 16 bit UTF 16 code units, a high surrogate followed by a low surrogate, that together encode one supplementary plane code point. Example: U+1F600 😀 is D83D DE00. The pair mechanism encodes the code point's offset from U+10000 in 10+10 bits.

T.

Turkish dotless i, The canonical example of locale sensitive casing: Turkish has both dotted i/İ and dotless ı/I, so lowercasing "I" gives "ı" in a Turkish locale but "i" elsewhere. Programs that call locale default case functions on protocol strings (like "MAIL" or file paths) have shipped real bugs, and at least one security vulnerability class, because of it.

U.

U+ notation, The standard way to name a code point: "U+" followed by four to six uppercase hex digits, e.g., U+0041 for A, U+1F4A9 for 💩. It names the abstract code point, saying nothing about its byte representation.

Unicode, The universal character set assigning a code point to essentially every character in every writing system, plus symbols and emoji, maintained by the Unicode Consortium. It is a character repertoire and a body of rules (normalization, segmentation, bidi, collation), not itself a byte encoding; that is the job of UTF 8/16/32.

Unicode Collation Algorithm (UCA), The Unicode standard (UTS number 10) for sorting strings using multi level comparison: base letters first, then accents, then case, then tie breakers. It provides a default ordering table (DUCET) that locales tailor via CLDR data; ICU is the reference quality implementation.

Unicode scalar value, Any code point except the surrogate range U+D800, U+DFFF: the values that may legally be encoded in UTF 8/16/32. Rust's char and well formed text APIs are defined over scalar values; JavaScript strings, being arbitrary sequences of 16 bit units, are not.

UTF 8, The variable width encoding (1, 4 bytes per scalar value) designed by Ken Thompson and Rob Pike in 1992, famously sketched on a placemat, for Plan 9. ASCII bytes encode themselves, no byte of a multi byte character is a valid ASCII byte, it is self synchronizing and endianness free, and it now dominates the web ( 98% of pages). Example: é is C3 A9; 💩 is F0 9F 92 A9.

UTF 16, The variable width encoding using one 16 bit code unit for BMP characters and a surrogate pair for everything else. It is the internal string representation of JavaScript, Java, Windows, and C, a legacy of the era when Unicode was believed to fit in 16 bits (UCS 2), the root cause of length, indexing, and slicing lies in those languages.

UTF 32, The fixed width encoding: every scalar value is one 32 bit code unit. It gives O(1) code point indexing at the cost of 4 bytes per character, but constant time code points still do not give you constant time grapheme clusters, so its practical advantage is smaller than it looks. Rarely used for storage or interchange.

V.

variation selector, An invisible code point (U+FE00, U+FE0F) that requests a specific rendering of the preceding character. The important ones for emoji: U+FE0F (VS16) requests colorful emoji presentation and U+FE0E (VS15) requests plain text presentation, why ☂ and ☂️ differ by one hidden code point.

W.

Windows 1252, Microsoft's superset of Latin 1 that fills the 0x80, 0x9F control range with printable characters: curly quotes, em dash, €, ™. Web browsers deliberately treat labels claiming "ISO 8859 1" as Windows 1252; the classic "â€™" mojibake is a UTF 8 right single quote (E2 80 99) decoded as Windows 1252.

Z.

zero width joiner (ZWJ), The invisible code point U+200D that requests adjacent characters be rendered as a joined form. It glues emoji into composite glyphs: 👨 + ZWJ + 👩 + ZWJ + 👧 renders as a single family emoji 👨‍👩‍👧, one grapheme cluster, seven code points, and a stress test for every string API.
