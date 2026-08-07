# Unicode & Text Encoding

> From raw bytes to emoji forensics: a ten-rung ladder that turns "text just works" into a model you can debug, encode by hand, and threat-model.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Bytes Are Not Text](./lessons/L01-bytes-are-not-text.md) | There is no plain text — bytes only become text via an encoding, and everything breaks when sender and receiver disagree. |
| 2 | [Code Points and Planes](./lessons/L02-code-points-and-planes.md) | Unicode as a giant numbering scheme — a phone book, not a file format — that everything else hangs off of. |
| 3 | [UTF-8 by Hand](./lessons/L03-utf8-by-hand.md) | Encode any code point into UTF-8 bytes with pencil and paper, and see why its self-describing byte shapes ate the world. |
| 4 | [UTF-16, Surrogates, and JS Lies](./lessons/L04-utf16-surrogates-and-js-lies.md) | How surrogate pairs paper over UTF-16's fixed-width past, and why JS/Java/C# report code units where you expect characters. |
| 5 | [Grapheme Clusters](./lessons/L05-grapheme-clusters.md) | Text has four lengths at once — bytes, code units, code points, graphemes — and every string operation must pick the right ruler. |
| 6 | [Normalization: NFC and Friends](./lessons/L06-normalization-nfc-nfd.md) | Some characters have multiple valid spellings; normalization picks one so equal-looking strings are actually equal. |
| 7 | [Case Folding and Collation](./lessons/L07-case-folding-and-collation.md) | Casing and alphabetical order are locale-dependent editorial policies — and the Unicode machinery (case folding, UCA, CLDR) that encodes them. |
| 8 | [Emoji and ZWJ Sequences](./lessons/L08-emoji-and-zwj-sequences.md) | One visible emoji can be seven code points and twenty-five UTF-8 bytes — the harshest stress test your text code will face. |
| 9 | [Mojibake and BOM Forensics](./lessons/L09-mojibake-and-bom-forensics.md) | Read `Ã©`, `â€™`, `ï»¿`, and `�` like fingerprints at a crime scene, and reverse the damage when it's reversible. |
| 10 | [Homoglyphs and Text Security](./lessons/L10-homoglyphs-and-text-security.md) | Threat-model the string itself: characters that lie about what they are, and the policies that stop them. |
