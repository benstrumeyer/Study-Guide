# UTF-8 by Hand
> Encode any code point into UTF-8 bytes with pencil and paper, and understand why the scheme's self-describing byte shapes made it the encoding that ate the world.

**Tier:** 3/10 - UTF-8 Mechanic | **Lesson handle:** `utf8-by-hand`

## Intuition

Imagine a convoy of trucks carrying one shipment split across several trailers. Every lead truck has a sign on its roof saying exactly how many trailers follow it — one stripe for a solo truck, two stripes for "me plus one trailer," three stripes for "me plus two." And every trailer has its own unmistakable trailer-shaped silhouette, so even if you parachute into the middle of the highway with no idea what came before, one glance tells you: "I'm looking at a trailer — walk forward a couple of vehicles and I'll find the lead truck, or the start of the next convoy."

That is UTF-8. Every byte in a UTF-8 stream wears a uniform that announces its role — *I start a 1-byte character*, *I start a 3-byte character*, *I'm a continuation, keep walking* — using nothing but its own high-order bits. No external table, no byte-order marker, no state carried from the beginning of the file. The payload (the code point's bits, from Lesson 2) is chopped up and stuffed into the leftover bit-slots of these uniformed bytes.

Once you've hand-encoded three characters, the whole scheme stops being trivia and becomes something you can reconstruct from scratch on a whiteboard. That's the goal of this rung.

## What's actually happening

### The four templates

UTF-8 encodes each Unicode scalar value (U+0000 through U+10FFFF, excluding surrogates) into 1 to 4 bytes. Which template you use depends only on the magnitude of the code point:

| Code point range | Bytes | Byte template (x = payload bits) | Payload capacity |
|---|---|---|---|
| U+0000 – U+007F | 1 | `0xxxxxxx` | 7 bits |
| U+0080 – U+07FF | 2 | `110xxxxx 10xxxxxx` | 5 + 6 = 11 bits |
| U+0800 – U+FFFF | 3 | `1110xxxx 10xxxxxx 10xxxxxx` | 4 + 6 + 6 = 16 bits |
| U+10000 – U+10FFFF | 4 | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` | 3 + 6 + 6 + 6 = 21 bits |

Read the templates' fixed bits as the truck signs:

- `0.......` — a solo ASCII byte. All 128 ASCII characters are one byte, and those bytes are *identical* to ASCII. An ASCII file is already a valid UTF-8 file.
- `110.....` — lead byte of a 2-byte sequence. The number of leading 1-bits equals the total sequence length.
- `1110....` — lead byte of a 3-byte sequence.
- `11110...` — lead byte of a 4-byte sequence.
- `10......` — continuation byte. Never starts a character. Carries 6 payload bits.

The encoding procedure is mechanical: take the code point's binary value, pick the template row from the range column, right-align the bits into the `x` slots (padding the left with zeros), and read off the bytes.

### Worked example 1: é (U+00E9)

1. U+00E9 = decimal 233. Binary: `11101001` — 8 bits.
2. 0xE9 falls in U+0080–U+07FF → 2-byte template, 11 payload slots.
3. Pad to 11 bits: `000 1110 1001` → `00011101001`.
4. Split 5 + 6 for the template slots: `00011` | `101001`.
5. Fill the templates:
   - `110` + `00011` = `11000011` = **0xC3**
   - `10` + `101001` = `10101001` = **0xA9**

So é is `C3 A9`. File this pair away permanently: when a UTF-8 é gets misread as Latin-1, byte 0xC3 renders as `Ã` and 0xA9 as `©`-ish/`©`-adjacent glyphs — the classic `Ã©` mojibake you'll dissect in Lesson 9 starts exactly here.

### Worked example 2: € (U+20AC)

1. U+20AC binary: `0010 0000 1010 1100` — 16 bits (hex digits map 1:1 to nibbles, which is why hex is the working notation).
2. 0x20AC falls in U+0800–U+FFFF → 3-byte template, 16 payload slots. It fits exactly, no padding needed.
3. Split 4 + 6 + 6: `0010` | `000010` | `101100`.
4. Fill:
   - `1110` + `0010` = `11100010` = **0xE2**
   - `10` + `000010` = `10000010` = **0x82**
   - `10` + `101100` = `10101100` = **0xAC**

€ is `E2 82 AC`. Notice a pleasant accident: the last byte 0xAC echoes the code point's low byte only because the low 6 bits happened to line up — don't expect the bytes to visually resemble the code point in general.

### Worked example 3: 😀 (U+1F600)

Astral plane, so this is the 4-byte case that trips up UTF-16 systems (Lesson 4's territory — here it's just another row of the table).

1. U+1F600 binary: `1 1111 0110 0000 0000` — 17 bits.
2. Beyond U+FFFF → 4-byte template, 21 payload slots. Pad to 21: `000011111011000000000`.
3. Split 3 + 6 + 6 + 6: `000` | `011111` | `011000` | `000000`.
4. Fill:
   - `11110` + `000` = `11110000` = **0xF0**
   - `10` + `011111` = `10011111` = **0x9F**
   - `10` + `011000` = `10011000` = **0x98**
   - `10` + `000000` = `10000000` = **0x80**

😀 is `F0 9F 98 80`. Almost every emoji you meet starts with `F0 9F` for exactly this reason: the entire emoji-heavy region of Plane 1 shares those high bits.

```mermaid
flowchart TD
    A["Code point U+XXXX<br/>(scalar value)"] --> B{Magnitude?}
    B -->|"≤ U+007F"| C["1 byte: 0xxxxxxx<br/>= the ASCII byte itself"]
    B -->|"U+0080 – U+07FF"| D["2 bytes: 110xxxxx 10xxxxxx<br/>pad payload to 11 bits, split 5+6"]
    B -->|"U+0800 – U+FFFF"| E["3 bytes: 1110xxxx 10xxxxxx 10xxxxxx<br/>pad to 16 bits, split 4+6+6"]
    B -->|"U+10000 – U+10FFFF"| F["4 bytes: 11110xxx 10xxxxxx ×3<br/>pad to 21 bits, split 3+6+6+6"]
    C --> G["Write bytes in hex"]
    D --> G
    E --> G
    F --> G
```

**The entire UTF-8 encoder is one range check plus bit-stuffing — the code point's magnitude alone picks the template.**

### Decoding, and the self-synchronization property

Decoding runs the machine in reverse: read a byte, count its leading 1-bits to learn the sequence length, verify the right number of `10xxxxxx` continuation bytes follow, concatenate the payload bits, and you have the code point back.

The killer property is what happens when you *don't* start at a character boundary. Every byte's role is stamped into its own top bits:

```mermaid
flowchart TD
    A["Byte at an arbitrary offset"] --> B{Top bits?}
    B -->|"0xxxxxxx"| C["ASCII character —<br/>you are AT a boundary"]
    B -->|"110 / 1110 / 11110"| D["Lead byte —<br/>you are AT a boundary,<br/>length is the count of leading 1s"]
    B -->|"10xxxxxx"| E["Continuation —<br/>mid-character; skip forward<br/>at most 3 bytes to resync"]
    E --> A
```

**Any single byte, inspected in isolation, tells you whether you're at a character boundary — corruption or a mid-stream seek costs you at most one character, never the rest of the file.**

This is *self-synchronization*, and it has three consequences worth internalizing:

1. **Local damage stays local.** A flipped or dropped byte garbles one character; the decoder finds the next lead byte and recovers. Many pre-UTF-8 multibyte encodings (like Shift-JIS) lacked this — losing sync could corrupt everything downstream, because a trailing byte of one character was indistinguishable from the lead byte of another.
2. **You can search bytewise.** Because an ASCII byte (`0xxxxxxx`) can *never* appear inside a multibyte sequence — continuations and leads all have the high bit set — searching UTF-8 for `/`, `\0`, `"`, or `\n` with a dumb byte scanner is exactly correct. `strchr`, `strtok`, and every path-splitting routine in Unix work on UTF-8 unmodified. The same holds for whole multibyte sequences: the bytes of one character can never be a substring of another character's bytes.
3. **No byte-order problem.** UTF-8's unit is the byte. There is no UTF-8LE/UTF-8BE, and no need for a byte-order mark (files sometimes carry `EF BB BF` anyway, a habit you'll curse in Lesson 9).

One more free gift: sorting UTF-8 strings by naive byte comparison yields the same order as sorting by code point. (Not *linguistically* correct order — that's Lesson 7 — but consistent with code-point order, which is what B-trees and databases need for internal consistency.)

### Overlong encodings: the forbidden templates

Here's the subtle part that separates people who've memorized the table from people who understand it. Nothing in the bit mechanics *stops* you from encoding a small code point with a bigger template. Take `/` (U+002F, binary `101111`):

- Correct: 1-byte template → `00101111` = **0x2F**.
- Overlong: 2-byte template, pad to 11 bits `00000101111`, split `00000`|`101111` → `11000000 10101111` = **0xC0 0xAF**.

Both bit-decode to U+002F. The second is called an **overlong encoding**, and the UTF-8 specification flatly forbids it: every code point has exactly one valid encoding, the shortest one. Decoders MUST reject overlong forms as ill-formed.

Why so strict? Security. If a validator scans bytes for `/` (0x2F) to block directory traversal, but a later decoding layer happily accepts `C0 AF` as `/`, an attacker writes `..%c0%af..%c0%af` and walks right past the filter. This is not hypothetical — the Microsoft IIS unicode path-traversal vulnerabilities around 2000-2001, exploited by worms of that era, hinged on exactly this trick: an overlong-encoded slash sneaking past a check that ran before decoding. The general lesson (validate after decoding, or reject non-shortest forms outright) recurs in Lesson 10.

The overlong ban has a neat visible consequence: the bytes **0xC0 and 0xC1 can never appear in valid UTF-8 at all** (any 2-byte sequence they'd start would encode ≤ U+007F, which must be 1 byte). Likewise **0xF5–0xFF** never appear, because 4-byte sequences are capped at U+10FFFF. And **0xED followed by 0xA0–0xBF** is banned because it would encode the surrogate range U+D800–U+DFFF, which are not scalar values (Lesson 4 explains what surrogates are for; UTF-8 simply refuses to carry them). A well-formed-UTF-8 validator is a small table of these constraints — the Unicode Standard publishes it as the "well-formed byte sequences" table in Chapter 3.

> **Common misconception:** "UTF-8 characters are 1 to 6 bytes." The *original* 1993 design ran to 6 bytes (covering a 31-bit codespace), and you'll still find 5- and 6-byte templates in old documentation and Wikipedia history sections. But when Unicode capped the codespace at U+10FFFF, RFC 3629 (2003) capped UTF-8 at **4 bytes**, and 5-/6-byte sequences are ill-formed today. If your hand-rolled decoder accepts them, it's wrong — and probably insecure.

### The placemat story: why UTF-8 won

The history matters because it explains the design pressure behind every property above. The canonical source is Rob Pike's widely-circulated 2003 email, "UTF-8 history" (preserved on Pike's site and mirrored everywhere).

In September 1992, the X/Open consortium was circulating a proposal called FSS-UTF ("File System Safe UTF") for a byte-oriented Unicode encoding — one that, unlike the earlier UTF-1, wouldn't put bytes like `/` or NUL inside multibyte sequences, so Unix filesystems and C string handling would survive contact with it. The proposal on the table did the file-system-safe part, but was not self-synchronizing: land in the middle of a stream and you couldn't tell where characters began.

Ken Thompson and Rob Pike, then building Plan 9 at Bell Labs, were asked for input. As Pike tells it, Thompson sketched the bit-packing scheme — the leading-1s-count-the-length lead bytes, the uniform `10` continuation bytes, the self-synchronization — at a New Jersey diner one evening, famously on a placemat. Within days they had implemented it throughout Plan 9, making it the first operating system to use UTF-8 natively end-to-end, and they presented the results in the paper "Hello World or Καλημέρα κόσμε or こんにちは 世界" (Pike & Thompson, USENIX Winter 1993).

Why did *this* design win over UTF-16 and UCS-4/UTF-32, which had the backing of the "wide character" consensus of the early 90s?

| Pressure | UTF-8 | UTF-16 | UTF-32 |
|---|---|---|---|
| Existing ASCII files/protocols still valid? | Yes, byte-identical | No | No |
| Embedded NUL bytes in ordinary text? | Never (only for U+0000 itself) | Constantly (every ASCII char) | Constantly |
| C strings, Unix paths, existing byte APIs work? | Yes | No | No |
| Byte-order ambiguity / BOM needed? | No | Yes (LE/BE) | Yes (LE/BE) |
| Self-synchronizing at byte level? | Yes | At 16-bit unit level only | Trivially (fixed width) |
| English/markup/source-code size | 1 byte per ASCII char | 2 bytes | 4 bytes |

**UTF-8 won because it was the only encoding that let the entire installed base of byte-oriented software — C, Unix, SMTP, HTTP — adopt Unicode without being rewritten.**

The adoption story bears that out: IETF made UTF-8 the preferred encoding for internet protocol text (RFC 2277 declared charset support mandatory with UTF-8 required); the WHATWG HTML standard requires UTF-8 for new documents; and W3Techs' ongoing survey has measured UTF-8 usage on the web in the high-90-percent range for years. Go (Pike and Thompson again, with Robert Griesemer) bakes UTF-8 into the language's source encoding and string model. The pragmatic, compatibility-first design beat the "cleaner" fixed-width designs decisively.

## The workflow (copy this)

**To encode a code point by hand:**

1. Write the code point in hex, convert to binary nibble-by-nibble (each hex digit = 4 bits).
2. Range-check the code point against the four rows of the template table; select the row. (Refuse surrogates U+D800–U+DFFF — not scalar values.)
3. Left-pad the binary with zeros to the row's payload capacity (7, 11, 16, or 21 bits).
4. Split the padded bits into the template's slot sizes (7 | 5+6 | 4+6+6 | 3+6+6+6).
5. Prefix each chunk with its template bits (`0`, `110`/`1110`/`11110` for the lead, `10` for each continuation).
6. Convert each 8-bit result back to hex.
7. **Verify**: the lead byte's count of leading 1-bits must equal the total byte count, and re-check you used the smallest possible template (shortest form).

**To decode bytes by hand:**

1. Look at the first byte's leading bits: `0` → done, it's ASCII; `110`/`1110`/`11110` → expect 1/2/3 continuation bytes; `10` → error, you're mid-character (or the stream is corrupt).
2. Check every expected continuation byte matches `10xxxxxx`. Any mismatch → ill-formed; emit U+FFFD and resync at the next lead/ASCII byte.
3. Strip template bits, concatenate payload bits, read the code point.
4. **Validate**: reject if the result could have used a shorter template (overlong), is a surrogate, or exceeds U+10FFFF.

**To verify with tooling** (pick your poison):

```
# Python: code point -> bytes and back
>>> '€'.encode('utf-8').hex(' ')
'e2 82 ac'
>>> bytes.fromhex('f0 9f 98 80').decode('utf-8')
'😀'

# Shell: dump any file's raw bytes
$ printf 'é' | xxd
00000000: c3a9

# Node:
> Buffer.from('é', 'utf8')
<Buffer c3 a9>
```

## Produce the artifact

Create `utf8-worksheet.md` (or a notebook) containing your **hand computations first, tool verification second** — the point is to catch your own arithmetic, so do not peek.

**Part A — encode by hand (show the bit-splitting work for each):**

1. `~` U+007E
2. `ñ` U+00F1
3. `ह` U+0939 (Devanagari HA)
4. `한` U+D55C (Hangul syllable HAN — mind the range check; it is *not* a surrogate, but it's close enough to make you check)
5. `𝄞` U+1D11E (musical G clef — astral)

**Part B — decode by hand:** the byte stream `48 C3 A5 E2 9C 93 F0 9F 8E 89 21`. Recover every code point and name the characters. (It contains one 1-byte, one 2-byte, one 3-byte, and one 4-byte character plus ASCII bookends.)

**Part C — forensics:** for each of these byte sequences, state *why* it is ill-formed, citing the specific rule: `C0 AF` · `E2 82` (end of stream) · `ED A0 80` · `F5 80 80 80` · `80`.

**Part D — verify** every answer with Python/Node/xxd and record any discrepancies plus the arithmetic slip that caused them.

Done when: all of A and B match tool output, and every item in C names the correct rule (overlong / truncated / surrogate / above U+10FFFF / bare continuation).

## Pitfalls

- **Padding to the wrong width.** The payload must be left-padded with zeros to *exactly* the template's capacity before splitting. Splitting the unpadded bits from the left gives garbage. Always pad first, then split from the right in 6-bit chunks (the leftover goes in the lead byte).
- **Choosing the template by bit-length instead of by range.** U+0800 needs 12 significant bits but you might sloppily count 11 and pick the 2-byte template — producing an overlong encoding. The range columns are the law; the bit counts are just capacity.
- **Accepting overlong forms in a hand-rolled decoder.** If you ever write a parser that "just masks off the template bits," you've built the IIS bug. Shortest-form validation is not optional.
- **Believing UTF-8 goes to 6 bytes.** RFC 3629 capped it at 4. Related: encoders that emit 5/6-byte sequences or encode surrogates (producing CESU-8-ish output) create data other systems will reject.
- **Treating the BOM as required.** UTF-8 needs no byte-order mark. Some Windows tools prepend `EF BB BF` anyway; that's a signature convention, not part of the encoding, and it breaks shebang lines, JSON parsers, and string comparisons (Lesson 9).
- **Confusing "byte count" with "character count."** After this lesson it's tempting to think `len(bytes)/something` gives characters. It doesn't, and even code-point count isn't what users mean by "characters" — that's graphemes, Lesson 5.

## Terms used

- **Lead byte** — first byte of a UTF-8 sequence; its count of leading 1-bits (0 meaning ASCII) announces the sequence length.
- **Continuation byte** — a `10xxxxxx` byte; carries 6 payload bits, can never start a character.
- **Payload bits** — the code point's binary value, distributed into the `x` slots of the templates.
- **Self-synchronization** — the property that any byte's role is determinable in isolation, so a decoder can find the next character boundary from any offset.
- **Overlong encoding** — encoding a code point with more bytes than the minimum; bit-decodable but ill-formed and rejected for security.
- **Shortest form** — the requirement that each scalar value has exactly one valid UTF-8 encoding, the minimal-length one.
- **Ill-formed sequence** — bytes that violate the UTF-8 well-formedness rules (overlong, truncated, surrogate-encoding, > U+10FFFF, bare continuation); conforming decoders replace or reject, typically substituting U+FFFD.
- **FSS-UTF** — "File System Safe UTF," the 1992 X/Open proposal lineage that Thompson's design transformed into UTF-8.
- **BOM (byte-order mark)** — U+FEFF used as an encoding signature; unnecessary in UTF-8 but sometimes present as `EF BB BF`.

## Going deeper

- **Rob Pike, "UTF-8 history" (2003 email)** — the first-hand account of the diner placemat, the FSS-UTF timeline, and Plan 9's conversion. Short and delightful; read the primary source rather than retellings.
- **Rob Pike & Ken Thompson, "Hello World or Καλημέρα κόσμε or こんにちは 世界" (USENIX Winter 1993)** — the paper describing Plan 9 as the first OS built on UTF-8 end to end.
- **RFC 3629, "UTF-8, a transformation format of ISO 10646" (Yergeau, 2003)** — the normative internet definition: the 4-byte cap, shortest-form requirement, and security considerations section (worth reading verbatim).
- **The Unicode Standard, Chapter 3 ("Conformance")** — definitions D76–D92 and the well-formed UTF-8 byte-sequence table; the authoritative list of exactly which byte ranges may follow which lead bytes.
- **Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets" (2003)** — the classic motivational tour; its UTF-8 section pairs well with having just done the encoding by hand.
- **Rob Pike & Ken Thompson's design carried into Go:** "Strings, bytes, runes and characters in Go" (Go blog) shows the same byte-level thinking surfacing in a modern language's string model.

## Check yourself

1. From memory, write the four UTF-8 byte templates and the code-point range each covers.
2. Hand-encode `ø` U+00F8 into UTF-8 bytes, showing the padding and split.
3. You seek to a random offset in a 2 GB UTF-8 log file and read the byte `0x9C`. What do you know, and what do you do next? Why couldn't you do this in Shift-JIS-era encodings?
4. Why must a conforming decoder reject `C0 AF` even though masking off the template bits yields a perfectly good code point? Name the class of vulnerability this prevents.
5. Give three concrete compatibility properties that let 1990s byte-oriented software (C strings, Unix paths, grep-style scanning) run on UTF-8 unmodified — and explain which template bit-pattern guarantees each.

<details><summary>Answers</summary>

1. `0xxxxxxx` for U+0000–U+007F; `110xxxxx 10xxxxxx` for U+0080–U+07FF; `1110xxxx 10xxxxxx 10xxxxxx` for U+0800–U+FFFF; `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` for U+10000–U+10FFFF.
2. U+00F8 = `11111000` (8 bits) → 2-byte range → pad to 11: `00011111000` → split 5+6: `00011` | `111000` → `11000011` `10111000` = **0xC3 0xB8**.
3. `0x9C` = `10011100`, top bits `10` → continuation byte, so you're mid-character. Scan forward at most 3 bytes until a byte matching `0xxxxxxx` or `11xxxxxx` appears — that's a character boundary; you've lost at most one character. In encodings like Shift-JIS, trail bytes overlapped the lead-byte range, so a mid-stream reader couldn't tell roles apart and could stay desynchronized indefinitely.
4. `C0 AF` is an overlong encoding of U+002F `/`, which must be 1 byte (0x2F). Accepting it means two different byte strings decode to the same character, so a security check scanning bytes *before* decoding (e.g., for `/` in a path) can be bypassed — the overlong-slash directory-traversal class of vulnerability, exploited against IIS circa 2000-2001. Shortest-form rejection restores the one-encoding-per-character invariant.
5. (a) ASCII files are already valid UTF-8, because template 1 *is* ASCII — no conversion of the installed base. (b) NUL (and every ASCII byte, including `/`) never appears inside a multibyte sequence, because continuations and leads all have the high bit set — so C's NUL-terminated strings and Unix path splitting work untouched. (c) Bytewise substring search finds only true character matches, because no character's byte sequence can appear inside another's — so grep-style byte scanners are correct without decoding.

</details>

## TL;DR

- UTF-8 encodes each scalar value into 1–4 bytes chosen purely by magnitude: ≤U+007F → 1 byte, ≤U+07FF → 2, ≤U+FFFF → 3, ≤U+10FFFF → 4.
- Templates: `0xxxxxxx` · `110xxxxx 10xxxxxx` · `1110xxxx 10xxxxxx 10xxxxxx` · `11110xxx` + three `10xxxxxx`. Leading 1-count on the lead byte = sequence length.
- Encoding = pad code point to 7/11/16/21 bits, split into slots, prefix template bits. é→`C3 A9`, €→`E2 82 AC`, 😀→`F0 9F 98 80`.
- Every byte self-identifies (ASCII / lead / continuation), so decoders resync from any offset losing at most one character — self-synchronization.
- ASCII bytes never occur inside multibyte sequences → C strings, Unix paths, and byte-level search work on UTF-8 unmodified. No BOM, no byte order, bytewise sort matches code-point sort.
- Shortest form is law: overlong encodings like `C0 AF` for `/` are ill-formed; accepting them enables filter-bypass attacks. Bytes 0xC0, 0xC1, 0xF5–0xFF never appear in valid UTF-8.
- RFC 3629 caps UTF-8 at 4 bytes and bans surrogate encodings; the old 5/6-byte forms are dead.
- Ken Thompson sketched the scheme on a New Jersey diner placemat in September 1992 (Rob Pike's "UTF-8 history" tells it); Plan 9 adopted it wholesale, and backward compatibility with the byte-oriented world is why it beat UTF-16/UTF-32 to become the web's default.
