# Bytes Are Not Text
> There is no such thing as plain text: every string on disk or on the wire is just bytes, and those bytes only become text when someone applies an encoding — and everything breaks when sender and receiver disagree about which one.

**Tier:** 1/10 - Bytes vs Text | **Lesson handle:** `bytes-are-not-text`

## Intuition

Imagine you receive a locker number scrawled on a napkin: **233**.

Which locker? That depends entirely on which building you're standing in. In the gym, locker 233 holds your friend's bag. In the airport, locker 233 holds a stranger's suitcase. In the library, there is no locker 233 at all, and the attendant just shrugs at you.

The number is real, unambiguous, and perfectly preserved. The *meaning* is not in the number. The meaning lives in the agreement about which building's numbering scheme you're using.

A file is a sequence of numbers — bytes, each one a value from 0 to 255. When you open a "text file," your software looks at byte value 233 and has to decide what character that is. In one scheme (Latin-1), 233 is `é`. In another (KOI8-R, used for Russian), 233 is `И`. In another (the old IBM PC's code page 437), 233 is `Θ`. In UTF-8, a lone byte 233 isn't even a complete character — it's a fragment, an error.

Same byte. Four different answers. The byte never changed; only the building did.

That's the entire lesson, and arguably the entire foundation of this guide: **bytes are not text. Bytes plus an agreed-upon encoding are text.** "Plain text" is a myth people believe right up until the day their app prints `Ã©` in production.

## What's actually happening

### A file is numbers, full stop

Storage and networks deal in bytes: 8-bit values, 0–255 (0x00–0xFF in hex). That's the whole physical reality. When you `cat` a file, when a browser downloads an HTML page, when a database returns a `VARCHAR` — at the bottom of every one of those, a stream of byte values arrives, and *something* must translate byte values into characters before a human can read them.

That translation table — the mapping between characters and byte values — is a **character encoding**. The critical fact is that the encoding is *not stored in the bytes themselves*. A file does not carry a little flag saying "I am Latin-1." Bytes are just bytes. The encoding is metadata, and metadata has to travel out-of-band: in an HTTP header, in an HTML meta tag, in a database column definition, in a convention ("everything in this system is UTF-8"), or — worst of all — in someone's head.

When the decoder's assumption doesn't match the encoder's intent, you don't get an error, usually. You get *wrong characters, silently*. That silence is why encoding bugs are so nasty: the data is fine, the code is "working," and the output is garbage.

### ASCII: the 128-character treaty

The story starts with **ASCII** (American Standard Code for Information Interchange), standardized in 1963. ASCII assigns numbers 0 through 127 to characters:

- 0–31 and 127: control characters (newline is 10 / 0x0A, carriage return 13 / 0x0D, tab 9 / 0x09, the bell character 7, etc.)
- 32: space
- 48–57: digits `0`–`9`
- 65–90: uppercase `A`–`Z`
- 97–122: lowercase `a`–`z`
- plus punctuation scattered around

So the text `Hi!` is, in ASCII:

```
character:   H     i     !
decimal:     72    105   33
hex:         0x48  0x69  0x21
binary:      01001000  01101001  00100001
```

Notice the design elegance baked in: `A` is 65 (0x41) and `a` is 97 (0x61) — they differ by exactly one bit (0x20), which made case conversion a single bit-flip on 1960s hardware. Digit characters `0`–`9` are 0x30–0x39, so converting a digit character to its numeric value is just subtracting 0x30.

ASCII is a **7-bit** code: 128 values. But bytes are 8 bits, giving 256 possible values. ASCII only defines the bottom half. The top half — values 128 to 255 — was left undefined.

That undefined top half is where thirty years of chaos lived.

### The code page era: 128 free slots, a thousand claimants

Every vendor, country, and platform looked at bytes 128–255 and said: *free real estate.* Each defined their own mapping for the top half (while nearly everyone kept ASCII in the bottom half, which is important — more on that later). These competing mappings were called **code pages** or **extended ASCII** variants:

- **IBM PC code page 437**: the original American IBM PC character set — box-drawing characters for text-mode UIs, some accented letters, Greek letters for math. Byte 0xE9 (233) here is `Θ`.
- **ISO 8859-1 (Latin-1)**: a Western European standard — `é`, `ñ`, `ü`, `ß`, and friends. Byte 0xE9 is `é`.
- **Windows-1252**: Microsoft's near-superset of Latin-1. It hijacks the 0x80–0x9F range (which ISO 8859-1 reserves for control codes) for typographic goodies: curly quotes, the em dash, the euro sign `€` at 0x80, the trademark sign. This is why "smart quotes" from Word documents famously turned into junk on other systems.
- **ISO 8859-5 / KOI8-R / Windows-1251**: three *mutually incompatible* ways of putting Cyrillic in the top half. Russian text in the 1990s was a roulette wheel.
- **ISO 8859-7**: Greek. **ISO 8859-8**: Hebrew. **ISO 8859-9**: Turkish. And so on through more than a dozen ISO 8859 parts.

Meanwhile, mainframes ran **EBCDIC**, an IBM encoding that doesn't even agree with ASCII about the bottom half — the letters aren't even contiguous. And East Asia had a harder problem: Japanese, Chinese, and Korean need thousands of characters, which cannot fit in one byte at all. So they invented **multi-byte encodings** like Shift-JIS (Japan), Big5 (Taiwan), and GB2312/EUC-CN (mainland China), where some characters take one byte and others take two, with intricate rules about which byte values start a two-byte sequence.

Here's the concrete disaster this created. Take the byte sequence:

```
0xE9 0x74 0xE9
```

- Decoded as **Latin-1**: `été` (French for "summer"). Three bytes, three characters.
- Decoded as **KOI8-R**: `ИtИ`. Nonsense.
- Decoded as **code page 437**: `ΘtΘ`. Different nonsense.
- Decoded as **UTF-8**: invalid — 0xE9 promises a multi-byte sequence that 0x74 fails to continue, so a strict decoder errors out, and a lenient one substitutes replacement characters: `�t�`.

Every one of those decoders is functioning perfectly. The bytes are intact. There is simply no fact of the matter about what characters these bytes represent *until you know the encoding* — exactly like locker 233 and the building.

```mermaid
flowchart TD
    B["bytes on disk / wire:<br/>0xE9 0x74 0xE9"] --> D{"decoder's assumed<br/>encoding?"}
    D -->|Latin-1| L1["été ✓ (what the sender meant)"]
    D -->|KOI8-R| K["ИtИ ✗ silent garbage"]
    D -->|CP437| C4["ΘtΘ ✗ silent garbage"]
    D -->|UTF-8 strict| E["DecodeError ✗ loud failure"]
    D -->|UTF-8 lenient| R["�t� ✗ data destroyed"]
```

**One byte sequence, five outcomes — the meaning of bytes lives entirely in the decoder's assumption, not in the bytes.**

> **Common misconception:** "ASCII files are plain text, so *those* at least are safe and universal." Almost — and the *almost* is the interesting part. Bytes 0–127 mean the same thing in ASCII, Latin-1, all the ISO 8859 family, Windows-1252, and UTF-8, so pure-ASCII content really does survive being passed between those systems. This backward compatibility is deliberate (and it's the single biggest reason UTF-8 won, as Lesson 3 covers). But the safety evaporates the instant a single non-ASCII character appears — one `é` in a name, one curly quote pasted from Word, one em dash — and it never applied to EBCDIC or UTF-16 systems at all. "It works because our test data is English" is the classic setup for a production incident the day a customer named José signs up.

### Why "what encoding is this file?" is unanswerable in general

Since bytes carry no label, software that receives bytes has exactly three options:

1. **Be told** the encoding out-of-band: HTTP's `Content-Type: text/html; charset=utf-8` header, HTML's `<meta charset="utf-8">`, XML's declaration, a database column's collation/charset setting, a protocol spec that mandates one encoding.
2. **Assume** an encoding: "this platform's default." This is where bugs breed, because defaults differ — classic Windows tools historically defaulted to the system's legacy code page (like Windows-1252 on US systems), while Linux and macOS settled on UTF-8. The same file, moved between machines, decodes differently.
3. **Guess** by statistical analysis of the bytes (what browsers historically did for unlabeled pages, and what tools like `chardet` do). Guessing works surprisingly often and fails hilariously sometimes — the most famous failure being an old Windows Notepad bug ("Bush hid the facts") where a short ASCII file was mis-sniffed as UTF-16 and displayed as Chinese characters.

There is no fourth option where the bytes just tell you. (The BOM — a byte-order mark some tools prepend — is a partial, problem-laden attempt at one; Lesson 9 dissects it.)

### What actually breaks, mechanically

Let's trace the canonical failure end to end, byte by byte, because this exact pattern — this one, specifically — is behind an enormous fraction of real-world text bugs.

A French user types `café` into a web form. Their browser encodes the form submission as UTF-8 (the modern default). In UTF-8, ASCII characters are one byte each and `é` (which Unicode numbers as U+00E9 — take that notation on faith until Lesson 2) is two bytes, `0xC3 0xA9`:

```
c     a     f     é
0x63  0x61  0x66  0xC3 0xA9      ← 5 bytes total, 4 characters
```

Those five bytes travel to a server, land in a database, and later some component — a legacy report generator, a misconfigured connection, an old library — reads them back and decodes them as **Windows-1252** instead of UTF-8. It looks up each byte independently in the Windows-1252 table:

```
0x63 → c
0x61 → a
0x66 → f
0xC3 → Ã     (capital A with tilde)
0xA9 → ©     (copyright sign)
```

Output: `cafÃ©`. The two bytes that jointly meant one character in UTF-8 got read as two separate one-byte characters. This is **mojibake** — garbage characters from an encoding mismatch — and the `Ã` + something pattern is its most recognizable fingerprint, because most UTF-8 sequences for Western European letters start with 0xC3, and 0xC3 in Windows-1252/Latin-1 is `Ã`.

Note the direction matters. Run the mismatch the other way — bytes written as Windows-1252 (`é` = single byte 0xE9), read as UTF-8 — and instead of quiet garbage you often get a hard decode error or `caf�`, because 0xE9 followed by end-of-string is *structurally invalid* UTF-8. So:

- UTF-8 bytes misread as a legacy single-byte encoding → **silent mojibake** (every byte value is "valid," just wrong).
- Legacy single-byte bytes misread as UTF-8 → **loud errors or replacement characters** (UTF-8 has structure that random top-half bytes violate).

And it compounds. If some helpful middle layer sees `cafÃ©`, believes it's genuine text, and *re-encodes it* as UTF-8, you get `cafÃƒÂ©` — double-encoded mojibake, each corruption layering on the last. Lesson 9 teaches you to unwind these onion layers forensically; for now you just need to understand the mechanism that creates them.

```mermaid
sequenceDiagram
    participant U as User's browser
    participant S as Server
    participant DB as Database
    participant R as Report tool
    U->>S: "café" encoded as UTF-8<br/>63 61 66 C3 A9
    S->>DB: stores the 5 bytes (bytes are preserved fine)
    Note over DB: data at rest is CORRECT —<br/>the bytes never got damaged
    DB->>R: returns 63 61 66 C3 A9
    Note over R: decodes assuming Windows-1252
    R->>R: 0xC3→"Ã", 0xA9→"©"
    R-->>U: report shows "cafÃ©" ✗
```

**The bytes were never corrupted — the bug is a disagreement between the encoder at one edge and the decoder at another.**

This diagram is worth internalizing because it dictates how you debug: when text looks wrong, the question is never "where did the data get corrupted?" but "**which component decoded with a different assumption than the encoder used?**" The data is usually pristine. Fixing the *display* while leaving the byte-level disagreement in place just relocates the bug.

### Encode and decode are the only two verbs

Get this vocabulary exact now and the rest of the guide gets easier:

- **Encoding (verb):** text → bytes. You encode *when writing out*: to a file, a socket, a database.
- **Decoding (verb):** bytes → text. You decode *when reading in*.
- **An encoding (noun):** the named scheme both operations use (UTF-8, Windows-1252, Shift-JIS…).

Inside a modern program, strings are an abstract sequence of characters (implementation details vary and will occupy Lessons 4 and 5 — don't worry about them yet). Bytes appear only at the borders: I/O. So the professional discipline has a name — the **Unicode sandwich**, popularized in the Python community: **decode at the input boundary, work with text in the middle, encode at the output boundary.** Bytes on the outside, text on the inside, and never let the two mix in the same variable, function signature, or database column without knowing which one you're holding.

Languages differ in how much they help you keep the layers straight. Python 3 makes `bytes` and `str` different types and throws a `TypeError` if you mix them — annoying and correct. Python 2 auto-converted between them using ASCII as the default, which worked in every demo and exploded on the first real user; that design mistake is a significant part of why the Python 2→3 migration was so painful. C hands you `char*` and wishes you luck. Whatever your language, the *mental* model must be: **every time bytes become text or text becomes bytes, an encoding is being applied — by you explicitly, or by a default implicitly.** The bugs live in the implicit ones.

### Where the implicit conversions hide

An incomplete tour of places an encoding assumption is being made on your behalf, today, in systems you run:

- **HTTP:** the `charset` in `Content-Type`. If absent, the receiver guesses or applies a spec default.
- **HTML:** `<meta charset>`; modern spec strongly pushes UTF-8.
- **Databases:** per-server, per-database, per-table, and per-column character set settings — *plus a separate encoding on the client connection*. MySQL's legacy `latin1` default and its infamous `utf8` alias (a crippled 3-byte-max variant; the real thing is `utf8mb4`) have produced decades of mojibake. The connection setting mismatching the column setting is the classic silent corruptor.
- **Source code files:** your compiler/interpreter decodes them with some assumed encoding before it even parses.
- **Terminals:** the terminal emulator decodes the byte stream your program writes; locale environment variables (`LANG`, `LC_ALL` on Unix) tell programs what to emit.
- **File systems:** filenames are byte strings on Linux (encoding by convention only) but are Unicode-ish on Windows and macOS — a genuinely different model per OS.
- **CSV files:** no encoding declaration in the format at all. Excel's historical habit of writing/reading CSVs in the local legacy code page instead of UTF-8 is legendary among data engineers.
- **Email:** MIME headers declare charsets per-part; ancient infrastructure assumed 7-bit ASCII, which is why encodings like quoted-printable and base64 exist.

You don't need to memorize this list. You need the reflex it trains: whenever text crosses a boundary, ask *who is encoding, who is decoding, and where is the agreement recorded?* If you can't point at the agreement, you've found either a latent bug or an undocumented assumption.

### Why this rung comes first

Everything in the rest of the ladder stands on this: Unicode (Lesson 2) is a scheme for *numbering characters* that is deliberately separate from any byte representation; UTF-8 (Lesson 3) and UTF-16 (Lesson 4) are competing answers to "how do we serialize those numbers to bytes"; mojibake forensics (Lesson 9) is applied archaeology on exactly the mismatches you just watched happen. If "bytes and text are different things connected only by an encoding" is fully load-bearing in your head, the rest of the guide is details. If it isn't, the rest of the guide is memorization.

## The workflow (copy this)

The rung-1 skill is: **given any text artifact, drop from characters to bytes and identify the encoding assumption in play.** Here's the procedure.

**Step 1 — Get the raw bytes, bypassing all text rendering.** Use a hex dump tool so nothing decodes for you:

```bash
# Linux / macOS / Git Bash:
printf 'café' | xxd
# PowerShell:
Format-Hex -Path .\somefile.txt
# Python, from a REPL:
open('somefile.txt', 'rb').read()[:64]
```

The `-b`/`'rb'` (binary) discipline matters: you want bytes, not someone's decoded opinion of them.

**Step 2 — Classify each byte: ASCII range or top half?**
- All bytes ≤ 0x7F → pure ASCII; nearly every encoding agrees on this content; boring and safe.
- Any byte ≥ 0x80 → an encoding assumption is now load-bearing. Note where those bytes are.

**Step 3 — Decode the same bytes under the candidate encodings and compare.** Python is the ideal bench for this:

```python
data = bytes([0x63, 0x61, 0x66, 0xC3, 0xA9])
data.decode('utf-8')          # 'café'
data.decode('latin-1')        # 'cafÃ©'
data.decode('cp1252')         # 'cafÃ©'
data.decode('cp437')          # 'caf├⌐'
bytes([0x63,0x61,0x66,0xE9]).decode('utf-8')   # UnicodeDecodeError
```

**Step 4 — Identify who wrote the bytes and what they intended.** Check the out-of-band channels in order: explicit declaration (header, meta tag, column charset) → producing tool's documented default → platform default at time of writing. Write down the verdict.

**Step 5 — Round-trip to confirm.** If you believe the file is encoding X, then `bytes → decode as X → encode as X` must reproduce the identical bytes, and the decoded text must be *plausible in the document's language*. Latin-1 will happily "successfully" decode literally any byte sequence (all 256 values are defined), so success alone proves nothing — plausibility is part of the test.

**Step 6 — When writing text anywhere, state the encoding explicitly.** Never rely on the platform default: pass `encoding='utf-8'` to file opens, set charset on HTTP responses, set `utf8mb4` on database columns and connections. Every explicit declaration is one fewer place for a future mismatch.

This six-step loop — *hex dump, classify, candidate-decode, attribute, round-trip, declare* — is the same loop you'll run at Lesson 9 speed against gnarly double-encoded production data. Learn it slow now.

## Produce the artifact

Build a **one-page "byte autopsy" of a single word**, proving you can move between characters and bytes in multiple encodings by hand and predict mojibake before running anything.

1. Pick a short word containing exactly one non-ASCII character from a Western European language: `café`, `señor`, `über`, `Ærø` — your choice.
2. In a scratch file or REPL, produce and record:
   - the hex bytes of the word encoded as **UTF-8**
   - the hex bytes encoded as **Latin-1** (or cp1252)
   - byte counts for both (they will differ — say exactly which bytes account for the difference)
3. **Predict on paper, before executing:** what string appears if the UTF-8 bytes are decoded as cp1252? What happens if the Latin-1 bytes are decoded as UTF-8 (error, or output — and why)? Write both predictions down.
4. Execute both cross-decodings. Score your predictions.
5. Take the mojibake output from step 4, encode *it* as UTF-8, and decode as cp1252 again — one round of double encoding. Record the progressively mangled result.
6. Write a five-line summary at the top: word, correct bytes in each encoding, the mojibake fingerprint you produced, and one sentence stating why the corruption is deterministic and reversible.

Keep this page. It's your rung-1 credential: you have personally manufactured, predicted, and explained the exact bug class this whole guide exists to make you immune to. (When you reach Lesson 9 you'll run this process backwards on data you *didn't* corrupt yourself.)

## Pitfalls

- **Believing in "plain text."** Every time you open, save, send, or store text, an encoding is chosen — by you or for you. "Plain text" always means "text in some encoding somebody didn't write down."
- **Testing only with ASCII data.** English-only test fixtures make encoding bugs invisible by construction. Put `é`, `ü`, `ñ`, and (looking ahead) an emoji in your standard test strings from day one.
- **Fixing mojibake at the display layer.** Search-and-replacing `Ã©`→`é` in output treats the symptom while the encoder/decoder disagreement keeps corrupting new data. Find the mismatched boundary.
- **Trusting a successful decode as proof of correct decode.** Single-byte encodings like Latin-1 decode *anything* without error. No exception ≠ right answer; check plausibility.
- **Trusting platform defaults.** The same code that works on your UTF-8-default Linux box can misread files on a legacy-code-page Windows machine. Always pass the encoding explicitly at I/O boundaries.
- **Assuming the bytes got corrupted.** In encoding bugs the stored bytes are almost always intact; the disagreement is between components. Diff the bytes, not the rendered strings, before blaming storage or transport.
- **Conflating the two failure smells.** Silent lookalike garbage (`Ã©`) means UTF-8 read as a legacy encoding; errors/`�` mean legacy (or damaged) bytes read as UTF-8. The smell tells you the direction of the mismatch — that's diagnostic signal, not noise.

## Terms used

- **Byte** — an 8-bit value, 0–255; the unit of storage and transmission. Files and network streams are sequences of bytes, nothing more.
- **Character encoding** — a named scheme mapping characters to byte sequences and back (ASCII, Latin-1, UTF-8…).
- **Encode / decode** — text→bytes (writing out) / bytes→text (reading in).
- **ASCII** — the 1963 7-bit standard defining 128 characters at byte values 0–127; the common bottom-half shared by most later encodings.
- **Code page / extended ASCII** — a legacy 8-bit encoding that keeps ASCII in 0–127 and defines its own characters in 128–255 (cp437, ISO 8859-1, Windows-1252…).
- **ISO 8859-1 (Latin-1)** — the standard Western European single-byte encoding; defines all 256 byte values, hence decodes anything "successfully."
- **Windows-1252** — Microsoft's Latin-1 variant that puts printable characters (curly quotes, `€`, em dash) in 0x80–0x9F.
- **Multi-byte encoding** — an encoding where characters may span more than one byte (Shift-JIS, Big5, UTF-8).
- **Mojibake** — garbage text produced by decoding bytes with the wrong encoding (from Japanese, "character transformation"); fingerprint pattern `Ã©` for UTF-8-read-as-Latin-1.
- **Replacement character (�)** — U+FFFD, substituted by lenient decoders for byte sequences that are invalid in the assumed encoding; a sign of destroyed (not just misread) data.
- **Unicode sandwich** — the discipline of decoding at input boundaries, handling only text internally, and encoding at output boundaries.
- **Out-of-band metadata** — encoding information carried outside the byte stream itself (HTTP headers, meta tags, column charsets, conventions).

## Going deeper

- **Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets (No Excuses!)"** (2003, joelonsoftware.com) — the canonical short essay on exactly this rung; its refrain "there ain't no such thing as plain text" is this lesson's thesis.
- **The Unicode Standard, Core Specification, Chapter 1–2** (unicode.org) — the formal framing of characters as abstract entities separate from their encoded representation; you'll read into it properly from Lesson 2 onward.
- **David C. Zentgraf, "What Every Programmer Absolutely, Positively Needs to Know About Encodings and Character Sets to Work With Text"** (kunststube.net) — a longer, byte-example-heavy companion to Spolsky, closer to this guide's style.
- **Ned Batchelder, "Pragmatic Unicode, or, How Do I Stop the Pain?"** (PyCon 2012 talk + transcript, nedbatchelder.com) — origin of the "Unicode sandwich" framing and a superb tour of the practical discipline.
- **Rob Pike & Ken Thompson, "Hello World or Καλημέρα κόσμε or こんにちは 世界"** (USENIX 1993) — the Plan 9 UTF-8 paper; teed up here, star of Lesson 3.

## Check yourself

1. A file contains the single byte 0xE9. What character is it? Explain why the question is unanswerable as stated, and what additional fact resolves it.
2. Walk through mechanically why `café` sent as UTF-8 renders as `cafÃ©` when decoded as Windows-1252 — which bytes map to which characters?
3. Why does mismatching in one direction (UTF-8 bytes read as Latin-1) produce silent garbage, while the other direction (Latin-1 bytes read as UTF-8) tends to produce errors or `�`?
4. Where can a program legitimately learn the encoding of incoming bytes? Name the three options and which one breeds the most bugs.
5. Pure-ASCII data usually survives encoding mismatches unscathed. Why exactly — and why is that a trap for test suites?

<details><summary>Answers</summary>

1. Unanswerable because bytes carry no encoding label; 0xE9 is `é` in Latin-1/cp1252, `И` in KOI8-R, `Θ` in cp437, and an invalid truncated sequence in UTF-8. The resolving fact is the encoding the *writer* used, which must come from out-of-band metadata or context.
2. UTF-8 for `café` is `63 61 66 C3 A9` — `é` (U+00E9) takes the two bytes C3 A9. A cp1252 decoder reads each byte as one character: 63→c, 61→a, 66→f, C3→Ã, A9→©, yielding `cafÃ©`. The two-byte UTF-8 unit was split into two one-byte characters.
3. Latin-1/cp1252 assign a character to (essentially) every byte value, so any byte stream decodes "successfully" — just wrongly. UTF-8 has structural rules (specific lead-byte and continuation-byte patterns), so legacy top-half bytes like a lone 0xE9 usually violate them, causing a strict decoder to raise an error or a lenient one to emit U+FFFD `�`.
4. (a) Be told out-of-band — HTTP `charset`, HTML `<meta charset>`, DB column settings, protocol mandates; (b) assume a platform/library default; (c) statistically guess from byte patterns. Defaults breed the most bugs because they differ across OSes, tools, and eras while looking like "no assumption at all."
5. Because virtually all major encodings (Latin-1, all ISO 8859 parts, Windows-1252, UTF-8) deliberately keep bytes 0x00–0x7F identical to ASCII, ASCII-only content is invariant across the mismatches that matter. It's a trap because English-only test data therefore cannot detect encoding bugs — everything passes until the first real-world non-ASCII character arrives.

</details>

## TL;DR

- Files, sockets, and databases hold **bytes** (0–255). Bytes become text only when a decoder applies a **character encoding** — and the bytes themselves never say which one.
- **ASCII** (1963) defines 0–127; everyone kept it as the shared bottom half. The top half (128–255) spawned dozens of incompatible **code pages** (Latin-1, Windows-1252, KOI8-R, cp437…) plus multi-byte schemes for East Asia.
- Same bytes, different decoder assumption → different text, usually **silently**: `0xE9 0x74 0xE9` is `été`, `ИtИ`, or `ΘtΘ` depending on nothing but the assumed table.
- The canonical modern bug: UTF-8 bytes (`é` = C3 A9) decoded as cp1252 → `Ã©` — **mojibake**. The reverse mismatch produces decode errors or `�` instead.
- In encoding bugs the stored bytes are almost always intact; the defect is a **disagreement between encoder and decoder at different boundaries**. Debug with a hex dump, not with rendered strings.
- Encodings are learned only three ways: told out-of-band, assumed by default, or guessed. Implicit defaults are where the bugs live — declare encodings explicitly at every I/O boundary.
- Discipline: the **Unicode sandwich** — decode at input, pure text inside, encode at output.
- Put non-ASCII characters in your test data; ASCII-only tests are structurally incapable of catching this bug class.
- Next rung: Unicode separates "which character" (a number) from "which bytes" (an encoding) — the design that ends the code-page wars.
