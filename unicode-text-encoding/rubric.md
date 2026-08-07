# Rate Yourself 1-10 — Unicode & Text Encoding

Read each level top to bottom. Your level is the highest one where **every** descriptor is true without looking anything up. Be honest — this guide works best when you start one rung below where your ego wants to.

## Level 1 — Bytes vs Text
- You know that a file is bytes, not "text", and that you need an encoding to turn bytes into characters.
- You can explain what ASCII is and roughly what range it covers (0-127).
- You've heard that "plain text" doesn't really exist but couldn't defend the claim in detail.

## Level 2 — The Codespace
- You can read U+ notation (e.g. U+00E9) and explain what a code point is.
- You know Unicode is a numbering of characters, separate from any byte encoding.
- You can say what the BMP is and that emoji live outside it in supplementary planes.

## Level 3 — UTF-8 Mechanic
- You can hand-encode a code point like U+00E9 or U+20AC into UTF-8 bytes on paper.
- You can look at a byte like 0xC3 or 0x82 and say whether it's ASCII, a lead byte, or a continuation byte.
- You can explain why UTF-8 is self-synchronizing and why that plus ASCII-compatibility made it win.
- You know the 1/2/3/4-byte ranges of UTF-8 and why overlong encodings are forbidden.

## Level 4 — Surrogate Territory
- You can explain why "😀".length is 2 in JavaScript and what a surrogate pair is.
- You can compute the surrogate pair for an astral code point (or at least walk the algorithm).
- You know the difference between code units and code points, and which one JS/Java/C# strings index by.
- You know what a lone surrogate is and why it makes a string ill-formed.

## Level 5 — Grapheme Reality
- You can explain why "é" can be one code point or two, and why "👍🏽" is one grapheme but many code units.
- You know that "reverse a string" and "truncate to N characters" are trick questions, and what the correct unit usually is.
- You can name grapheme clusters as the thing users perceive as characters, and know your language's tool for iterating them.

## Level 6 — Normal Forms
- You can explain canonical vs compatibility equivalence and place NFC, NFD, NFKC, NFKD on that map.
- You know why two visually identical strings can fail an equality check, and where in a system you'd normalize to fix it.
- You can say which form the web mostly uses (NFC), what macOS filenames historically did (NFD-ish), and why NFKC is lossy.

## Level 7 — Sorting & Case
- You can explain why byte-order sort is wrong for humans and what collation adds.
- You know the Turkish-i problem and why lowercase()/uppercase() is locale-sensitive.
- You can distinguish case mapping from case folding and know which to use for case-insensitive comparison.
- You've used or can describe locale-aware comparison (UCA/CLDR, ICU, Intl.Collator) rather than rolling your own.

## Level 8 — Emoji Machinery
- You can decompose a family emoji or a flag into its constituent code points (ZWJ sequences, regional indicators).
- You know what variation selectors and skin-tone modifiers do at the code-point level.
- You can predict where naive length/segmentation code breaks on emoji and how grapheme segmentation handles it.

## Level 9 — Bug Forensics
- Shown mojibake like "Ã©" or "â€™", you can reverse-engineer the exact mis-decode chain that produced it.
- You can explain what a BOM is, when it appears, and the bugs it causes (and the rare cases it helps).
- You can diagnose double-encoding and replacement-character (U+FFFD) damage and say which corruptions are reversible.

## Level 10 — Text Security Architect
- You can threat-model homoglyph/confusable attacks (IDN spoofing, username squatting) and pick the right defense (skeleton comparison, script restriction, punycode display).
- You know bidi-override tricks (Trojan Source) and where invisible characters can hide in code and identifiers.
- You can set encoding, normalization, comparison, and storage policy for a whole system — and justify every choice, including where NOT to normalize.
- Colleagues bring you their weirdest text bugs, and you have a systematic method rather than folklore.
