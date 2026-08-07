# Mojibake and BOM Forensics

> Every garbled string is a crime scene with the bytes still in it — learn to read `Ã©`, `â€™`, `ï»¿`, and `�` the way a detective reads fingerprints, and to reverse the damage when it's reversible.

**Tier:** 9/10 - Bug Forensics | **Lesson handle:** `mojibake-bom-forensics`

## Intuition

Mojibake (文字化け, Japanese for "character transformation") is not random corruption. It is a *deterministic misreading*: perfectly good bytes decoded with the wrong codebook. Imagine a spy writes a message in Cipher A and the receiver, certain it's Cipher B, "decrypts" it anyway. The output is garbage — but it's *systematic* garbage. If you know both cipherbooks, you can look at the garbage and deduce exactly which two were confused, and often recover the original message perfectly.

That's the whole game of this lesson. `café` becoming `cafÃ©` is not noise. It is the two UTF-8 bytes of `é` being read one-at-a-time through the Windows-1252 codebook. The pattern is so regular that experienced engineers sight-read it: two junk characters starting with `Ã` means "UTF-8 read as a legacy single-byte encoding," the same way a doctor sight-reads a rash. By the end of this rung you'll diagnose from the rendered garbage, confirm from the hex dump, name the exact encode/decode chain that produced it, and know — before you try — whether the damage is reversible.

One rule above all, and it's the rung's motto: **the rendered text is testimony; the bytes are evidence.** Witnesses lie. Hex dumps don't.

## What's actually happening

### The anatomy of a mojibake event

Every mojibake incident is the same three-step machine:

1. **Producer encodes** text into bytes using encoding A.
2. **Consumer decodes** those bytes using encoding B ≠ A.
3. Often, the consumer then **re-encodes** the misdecoded text and stores or forwards it — baking the damage in.

Step 3 is what separates a display glitch from data corruption. If the bytes on disk are still the originals and only the *viewer* is misconfigured, nothing is broken — fix the viewer's encoding setting and the text snaps back. If the misdecoded string was saved back, the stored data itself is now mojibake, and you need byte surgery to undo it.

```mermaid
sequenceDiagram
    participant P as Producer (UTF-8)
    participant W as Wire / File
    participant C as Consumer (assumes cp1252)
    participant DB as Database
    P->>W: "café" → 63 61 66 C3 A9
    W->>C: bytes 63 61 66 C3 A9
    Note over C: decodes C3→Ã, A9→©
    C->>C: string is now "cafÃ©"
    C->>DB: re-encodes as UTF-8 → 63 61 66 C3 83 C2 A9
    Note over DB: damage is now stored.<br/>Original bytes are gone from this path.
```

**The caption in one line: mojibake becomes permanent only at the re-encode step — before that, it's just a wrong pair of glasses.**

### Why `é` becomes exactly `Ã©`: the worked example

Take `é`, U+00E9. Its UTF-8 encoding (from the rung-3 mechanic) is two bytes:

```
U+00E9 = 0xE9 = 0000 0000 1110 1001
UTF-8 two-byte template: 110xxxxx 10xxxxxx
fill with 000 1110 1001 → 11000011 10101001 = C3 A9
```

Now a consumer decodes `C3 A9` as **Windows-1252** (cp1252), a single-byte encoding where every byte is one character:

- `0xC3` → U+00C3 `Ã` (Latin capital A with tilde)
- `0xA9` → U+00A9 `©` (copyright sign)

So `café` renders as `cafÃ©`. One accented character became two junk characters. That "one becomes two" (or three, or four) inflation is the first fingerprint: **UTF-8 multibyte sequences read as a single-byte encoding always expand into as many junk characters as there were bytes.**

And the junk isn't arbitrary. Every UTF-8 lead byte for the U+0080–U+07FF range is `0xC2` or `0xC3` (for Latin-1-range characters specifically), which in cp1252 are `Â` and `Ã`. That is *why* mojibake so often features Ã and Â: they are the cp1252 faces of UTF-8's most common lead bytes for Western European text. Three-byte sequences (U+0800–U+FFFF) have lead bytes `0xE0`–`0xEF`, which land on cp1252's accented lowercase letters — `â`, `ã`, `é`, `ï`, and friends.

The famous curly-quote case: U+2019 RIGHT SINGLE QUOTATION MARK (the apostrophe every word processor auto-inserts) is UTF-8 `E2 80 99`. Through cp1252 glasses:

- `0xE2` → `â`
- `0x80` → `€` (euro sign)
- `0x99` → `™` (trademark sign)

So `don't` becomes `don't` → `donâ€™t`. If you have ever seen `â€™` mid-sentence on a website — and you have — you now know its exact etiology, byte by byte.

### The reference table of fingerprints

| You see | Original char | Original UTF-8 bytes | Misread as | Diagnosis |
|---|---|---|---|---|
| `Ã©` | `é` U+00E9 | `C3 A9` | cp1252/Latin-1 | UTF-8 → single-byte decode |
| `Ã±` | `ñ` U+00F1 | `C3 B1` | cp1252/Latin-1 | same |
| `â€™` | `'` U+2019 | `E2 80 99` | cp1252 | same (3-byte char → 3 junk chars) |
| `â€œ` / `â€` | `"` `"` U+201C/D | `E2 80 9C` / `E2 80 9D` | cp1252 | same; note `0x9D` is *undefined* in cp1252 — the closing quote often loses a character |
| `â€“` / `â€”` | `–` `—` U+2013/14 | `E2 80 93` / `E2 80 94` | cp1252 | same |
| `ÃƒÂ©` | `é` | `C3 83 C2 A9` | — | **double encoding** (see below) |
| `ï»¿` at start of text | (BOM) U+FEFF | `EF BB BF` | cp1252 | UTF-8 BOM leaked into display |
| `ï¿½` | `�` U+FFFD | `EF BF BD` | cp1252 | a replacement char was itself re-mangled |
| `�` | anything | — | — | lossy decode already happened: original bytes were invalid in the decoder used and got replaced |
| `caf�` | `café` in cp1252 | `63 61 66 E9` | UTF-8 | **reverse direction**: legacy bytes decoded as UTF-8; lone `E9` is ill-formed UTF-8 |

Every row in that table was verified by actually running the encode/decode chains; you should re-derive a few by hand in the artifact section.

Notice the last row — the *reverse* direction. When cp1252 bytes are decoded as UTF-8, you don't get systematic junk; you get `U+FFFD REPLACEMENT CHARACTER` (`�`), because `0xE9` standing alone is ill-formed UTF-8 (it's a three-byte lead with no continuations — self-synchronization from rung 3 catches it). This asymmetry is diagnostic gold:

- **UTF-8 misread as legacy** → inflation into `Ã`/`â`-flavored junk. **Reversible** (usually).
- **Legacy misread as UTF-8** → `�` replacement characters. **Lossy** — the decoder already threw the original byte away, unless the original bytes still exist somewhere upstream.

### Double encoding: mojibake of mojibake

The nastiest common case. Walk it:

1. `é` stored correctly as UTF-8: `C3 A9`.
2. Some layer misdecodes as cp1252: string becomes `Ã©`.
3. That layer re-encodes *the wrong string* as UTF-8: `Ã` (U+00C3) → `C3 83`, `©` (U+00A9) → `C2 A9`. Stored bytes: `C3 83 C2 A9`. Two bytes became four.
4. A downstream viewer decodes those four bytes as UTF-8 — *correctly!* — and displays `Ã©`.

The evil part of step 4: the bytes are now **valid UTF-8**. No decoder raises an error, no `�` appears, encoding sniffers report "UTF-8, high confidence." The corruption is invisible to every validity check because the mojibake has been faithfully, correctly encoded. Only a human (or a pattern-matcher like the `ftfy` library) looking at the *content* notices that `Ã©` is not a word any language wants.

Each additional round trip through the broken layer doubles again: `é` → `Ã©` → `ÃƒÂ©` → `ÃƒÆ'Ã‚Â©`-style expanding sludge. If you see text where the junk grows geometrically toward the end of a column's history, you're looking at a repeatedly-executed broken pipeline (classically: a cron job that re-imports its own output).

Recovery is the exact inverse chain, applied as many times as the damage was applied:

```python
>>> "cafÃ©".encode("cp1252").decode("utf-8")
'café'
>>> "ÃƒÂ©".encode("cp1252").decode("utf-8").encode("cp1252").decode("utf-8")
'é'
```

Encode with the codebook the bad decode *used*, decode with the codebook the producer *meant*. That regenerates the original bytes and reads them correctly.

**When recovery fails.** The inverse chain breaks in two places. First, five bytes are undefined in cp1252 — `0x81, 0x8D, 0x8F, 0x90, 0x9D` — so if the original UTF-8 contained any of them (e.g. `"` U+201D ends in `9D`), the forward mangling already dropped or replaced a character and the round trip won't reassemble. (This is also how you distinguish cp1252 from ISO-8859-1 damage: ISO-8859-1 defines all 256 bytes — bytes `0x80–0x9F` become invisible C1 control characters instead of failing — so Latin-1 mojibake round-trips more cleanly but *displays* with gaps.) Second, if any layer used a lossy decode and substituted `U+FFFD`, the original byte is simply gone; `�` is a tombstone, not a cipher. You cannot un-replace a replacement character. Your only move then is to find an upstream copy of the pre-damage bytes — backups, source-of-truth systems, the original upload.

A practical note on the cp1252/Latin-1 confusion: the WHATWG Encoding Standard, which browsers implement, deliberately treats the label `ISO-8859-1` as an alias for `windows-1252`. So in web contexts, "Latin-1 mojibake" is almost always actually cp1252 mojibake, which is why `€` and `™` (cp1252-only characters) show up in it.

### BOM forensics

The byte order mark is U+FEFF. In UTF-16 it is genuinely useful: the bytes `FF FE` at the start of a file announce little-endian, `FE FF` big-endian — without it, `00 48` could be `H` or a Han character. In UTF-8 the BOM encodes to `EF BB BF` and serves no byte-order purpose (UTF-8 has no byte order); it survives purely as a signature saying "this file is UTF-8." The Unicode Standard permits it but does not recommend it for UTF-8, and it causes a familiar family of bugs:

- **The `ï»¿` leak.** A UTF-8 BOM displayed through cp1252 glasses is `ï»¿` — three junk characters at the very start of output. Seeing them at position zero is a one-glance diagnosis.
- **Shebang murder.** A Unix script starting `EF BB BF 23 21` (`#!` with BOM prefix) fails, because the kernel looks for the literal bytes `#!` at offset 0. Error messages are unhelpfully generic.
- **The `﻿id` column.** A CSV with a BOM parsed by BOM-naive code yields a first column named `﻿id` instead of `id`. Lookups by column name silently fail. Meanwhile — the standing tension — Excel historically *needs* the BOM to recognize a CSV as UTF-8 rather than assuming the local legacy code page. Producers targeting Excel add it; consumers not expecting it choke. Both sides are behaving "reasonably."
- **Interior BOMs.** Concatenate BOM-prefixed files (`cat a.txt b.txt`) and you get U+FEFF in the middle of the stream, where it is interpreted as its legacy meaning, ZERO WIDTH NO-BREAK SPACE — an invisible character that breaks string equality, JSON key matching, and grep, while displaying as nothing at all.
- **Tooling defaults disagree.** Historically, Windows tooling (Notepad, older PowerShell) leaned toward writing BOMs or non-UTF-8 defaults, while Unix tooling assumed BOM-less UTF-8. Modern versions have converged on BOM-less UTF-8 defaults, but files created by older tools are still everywhere, so a mixed repo is the norm, not the exception.

Forensically, the first bytes of a file are a free identification field. `EF BB BF` → UTF-8 with BOM. `FF FE` → UTF-16LE (and if the rest alternates ASCII-with-`00`-bytes, definitely so). `FE FF` → UTF-16BE. No BOM proves nothing — UTF-8 without BOM is the most common encoding on earth.

> **Common misconception:** "The file *is* mojibake — the data is corrupted." Usually false on first contact. Until a re-encode has happened, the bytes are pristine and only the decode step is wrong; changing the viewer/parser encoding recovers everything with zero data loss. The instinct to immediately "fix the text" with search-and-replace (`Ã©` → `é`) is how reversible display bugs get converted into a permanently poisoned dataset with *mixed* damage — some rows hand-patched, some double-encoded, some still original. Diagnose the pipeline first; touch the data last.

### The diagnostic decision tree

```mermaid
flowchart TD
    A[Garbled text reported] --> B{Get the RAW BYTES<br/>hexdump at the earliest<br/>point you can reach}
    B --> C{What does the<br/>rendered junk look like?}
    C -->|"Ã/Â/â clusters, 2-4 junk<br/>chars per original char"| D[UTF-8 decoded as<br/>cp1252 or Latin-1]
    C -->|"ÃƒÂ / Ãƒâ€ sludge,<br/>expanding junk"| E[Double or triple<br/>encoding - count rounds]
    C -->|"� replacement chars"| F[Lossy decode already ran:<br/>legacy or binary bytes<br/>were fed to a UTF-8 decoder]
    C -->|"ï»¿ at position 0,<br/>or invisible break mid-string"| G[BOM leak or<br/>interior U+FEFF]
    D --> H{Were the misdecoded<br/>strings re-encoded<br/>and stored?}
    E --> H
    H -->|No| I[Fix the decoder config.<br/>Data untouched. Done.]
    H -->|Yes| J["Reverse chain:<br/>encode(bad codec) then<br/>decode(true codec), per round"]
    F --> K[Find upstream copy of<br/>original bytes - the FFFD<br/>positions are unrecoverable]
    G --> L[Strip/handle BOM at ingest;<br/>set explicit encoding policy]
```

**The caption in one line: the junk's visual signature picks the branch, and "were the wrong strings saved back?" decides whether you fix config or perform byte surgery.**

## The workflow (copy this)

A bytes-first method you can run on any "weird characters" ticket:

1. **Capture the bytes, not the rendering.** Get a hex view at the earliest pipeline stage you can access — the file on disk, the HTTP body, the DB column's raw bytes.
   - File: `xxd file.txt | head` (or `Format-Hex` in PowerShell).
   - Python: `open('file.txt','rb').read(64)`.
   - Copy-pasted string: `s.encode('utf-8').hex(' ')` in Python — though beware, a pasted string has already been decoded once by your terminal or browser; prefer the true source.
2. **Check offset zero.** `EF BB BF`, `FF FE`, or `FE FF`? Note it; it constrains everything downstream.
3. **Classify the visual pattern** against the fingerprint table: `Ã`-inflation, `ÃƒÂ` sludge, `�` tombstones, or `ï»¿` leaks.
4. **Name the chain.** Write it out explicitly, e.g. "UTF-8 producer → cp1252 decode in the report generator → UTF-8 re-encode into the warehouse." A chain you can't write down is a diagnosis you don't have. Confirm by simulating it: take a known original like `é`, run the suspected chain in a REPL, and check it produces byte-for-byte what you observe.
5. **Determine reversibility.** No re-encode happened → config fix only. Re-encode happened and no `�` / no undefined-byte gaps → the inverse chain (`encode(wrong).decode(right)`, once per round) restores originals. Any `U+FFFD` present → that character is gone; hunt for upstream copies.
6. **Fix the leak before repairing the lake.** Patch the misconfigured decode (add the `charset` parameter, set the DB connection encoding, declare the file encoding explicitly) *first*, then run the repair over stored data. Repairing while the leak is open guarantees mixed-generation damage.
7. **Repair with a tested inverse, not regex.** For bulk historical cleanup, the `ftfy` Python library (Robyn Speer) automates exactly this inverse-chain search — it detects which encode/decode chain produces the observed text and applies the inverse. For surgical fixes, hand-write the two-line round trip and unit-test it against known-good pairs before touching production.
8. **Add a tripwire.** After repair, assert at the boundary: reject or flag input containing `U+FFFD`, `Ã©`-class bigrams in fields where they're implausible, or interior U+FEFF. Encoding bugs recur; make the next one page you in minutes, not months.

## Produce the artifact

Build a **mojibake forensics bench**: a script plus a short case-report that proves you can both manufacture and reverse every damage class in this lesson.

Write `mojibake_bench.py` that, for the input corpus `["café", "naïve", "don't — "smart" quotes", "łódź", "日本語"]`:

1. **Manufactures** four damage classes per string and prints original bytes, damaged string, and damaged bytes in hex:
   - single mojibake: `s.encode('utf-8').decode('cp1252', errors='replace')`
   - double encoding: encode-decode-encode-decode one more round
   - lossy: `s.encode('cp1252', errors='replace').decode('utf-8', errors='replace')` (watch what happens to `łódź` and `日本語`, which don't fit in cp1252 at all)
   - BOM leak: `('﻿' + s).encode('utf-8').decode('cp1252', errors='replace')`
2. **Repairs** the single and double cases with the inverse chain and asserts round-trip equality with the original — and *documents where the assertion fails* (the `"` whose final byte `0x9D` is undefined in cp1252, and everything in the lossy class).
3. **Diagnoses blind:** have the script emit three damaged strings to a file without labels; close the script, open the file cold, and write a five-line case report for each — observed pattern → hypothesized chain → verification command → reversibility verdict → fix. That report, with the hypotheses confirmed in a REPL, is the artifact.

Passing bar: all reversible cases round-trip byte-identically; every irreversible case is *predicted* as irreversible before you run the repair, with the specific reason (U+FFFD tombstone vs. undefined cp1252 byte) named in advance.

## Pitfalls

- **Trusting the rendering.** The same bytes render differently in your terminal, your editor, your browser, and your DB GUI, each applying its own decode. Two tools "showing different data" for one row is itself evidence of a decode-layer problem, not data weirdness. Always drop to hex before concluding anything.
- **Regex-patching symptoms.** Replacing `Ã©` with `é` fixes one bigram of one character in one damage generation, misses the other 100k mangled sequences, and destroys your ability to run the systematic inverse later. It also can't distinguish real mojibake from a legitimate `Ã©` (rare, but "Ã" is a real letter in Portuguese).
- **Repairing while the leak is open.** Cleaning the table while the broken importer still runs gives you rows in three states: original, damaged, repaired-then-redamaged. Mixed-generation corruption is dramatically harder to reverse than uniform corruption. Stop the bleeding first.
- **Assuming `�` can be reversed.** U+FFFD means a decoder already discarded bytes. Chasing an inverse chain for it wastes hours; the correct move is immediately upstream, to wherever pre-decode bytes might survive.
- **Blaming ISO-8859-1 when it's cp1252.** If the junk contains `€`, `™`, `œ`, or curly quotes, the decode was cp1252 — those characters live in `0x80–0x9F`, which ISO-8859-1 reserves for control codes. Using the wrong codec in your inverse chain produces a repair that *almost* works, which is worse than one that fails loudly.
- **Stripping BOMs blindly at every layer.** U+FEFF mid-stream (from concatenation) should be handled at ingest, once, per policy — a "strip all U+FEFF everywhere" pass also deletes legitimate zero-width no-break spaces in the rare data that uses them, and hides the pipeline bug that inserted them.
- **Encoding sniffers as oracles.** Chardet-style detection is statistical guessing, useful for triage on unlabeled legacy files, but it happily certifies double-encoded text as "valid UTF-8" (because it is) and confuses cp1252 with its many cousins. Sniffing is a hypothesis generator; the hex dump plus a simulated chain is the confirmation.

## Terms used

- **Mojibake** — systematically garbled text produced by decoding bytes with a different encoding than they were encoded with.
- **Windows-1252 (cp1252)** — Microsoft's single-byte superset of ISO-8859-1 that puts printable characters (€, ™, curly quotes) in `0x80–0x9F`; the codebook behind most Western mojibake.
- **Double encoding** — re-encoding already-misdecoded text, producing valid-but-wrong UTF-8; compounds per round trip.
- **BOM (byte order mark)** — U+FEFF at stream start; byte-order signal in UTF-16, optional signature `EF BB BF` in UTF-8.
- **U+FFFD REPLACEMENT CHARACTER (`�`)** — the substitute a lossy decoder emits for bytes it couldn't interpret; a tombstone marking permanently lost data.
- **Inverse chain** — the repair recipe `encode(wrong codec).decode(right codec)`, applied once per damage round.
- **Encoding sniffing** — statistical guessing of an unlabeled byte stream's encoding (e.g. chardet); triage tool, not proof.
- **ftfy** — "fixes text for you," Robyn Speer's Python library that detects and inverts common mojibake chains automatically.

## Going deeper

- **The Unicode Standard**, "Specials" block documentation and the FAQ on the BOM (unicode.org) — the authoritative word on U+FEFF's dual life and U+FFFD's intended use, including the recommended practice for how many `�` to emit per ill-formed subsequence.
- **Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets (No Excuses!)"** (2003) — the canonical rant whose core law ("it does not make sense to have a string without knowing what encoding it uses") is this lesson's entire diagnostic method in one sentence.
- **WHATWG Encoding Standard** (encoding.spec.whatwg.org) — why browsers treat `ISO-8859-1` as windows-1252, and the exhaustive cp1252 index you'll use to verify fingerprints.
- **ftfy documentation** (Robyn Speer) — readable explanations of each mojibake chain it can invert; effectively a field guide to damage classes beyond the cp1252 family (KOI8-R, Shift-JIS crossovers).
- **Rob Pike and Ken Thompson, "Hello World or Καλημέρα κόσμε or こんにちは 世界"** (USENIX 1993) — from rung 3, worth rereading here: UTF-8's self-synchronization is precisely the property that makes the lossy-decode branch *detectable* instead of silent.

## Check yourself

1. `café` displays as `cafÃ©`. Reconstruct the exact byte sequence involved and the two-codec chain that produced it. Is the data necessarily corrupted?
2. You see `ÃƒÂ©` where `é` should be. What happened, mechanically, and what two-line Python expression recovers the original?
3. Why is text containing `�` fundamentally different, forensically, from text containing `Ã©`?
4. A teammate's Python script dies parsing a CSV whose first column comes back as `﻿id`. What are the three bytes at the start of the file, why are they there, and why might the file's producer refuse to remove them?
5. The garbage contains `€` and `™` characters. What does that tell you about which codec did the misreading, and why does it matter for the repair?

<details><summary>Answers</summary>

1. `é` is U+00E9, UTF-8 bytes `C3 A9`. A consumer decoded those bytes as cp1252 (or Latin-1): `C3`→`Ã`, `A9`→`©`. The stored data is *not* necessarily corrupted — if no re-encode happened, the bytes are intact and only the viewer's decode is wrong; fixing the declared/configured encoding recovers everything.
2. Double encoding: UTF-8 `C3 A9` was misdecoded as cp1252 to `Ã©`, then re-encoded as UTF-8 to `C3 83 C2 A9`, which decodes (correctly!) as `ÃƒÂ©`. Recovery: `"ÃƒÂ©".encode("cp1252").decode("utf-8")` yields `Ã©`, and one more round yields `é` — one inverse per damage round.
3. `Ã©` is a *reversible transformation* — the original bytes are recoverable by the inverse chain. `�` (U+FFFD) means a decoder already hit ill-formed input and *replaced* it; the original bytes were discarded at that moment. No inverse exists; recovery requires an upstream copy of the pre-decode bytes.
4. `EF BB BF` — the UTF-8 encoding of U+FEFF, a BOM. The parser decoded it but didn't treat it as a signature, so it stuck to the first column name. The producer may need it because Excel uses the BOM to recognize a CSV as UTF-8 instead of assuming the local legacy code page.
5. The misreading codec was Windows-1252, not ISO-8859-1: `€` (`0x80`) and `™` (`0x99`) live in the `0x80–0x9F` range, which ISO-8859-1 assigns to invisible control characters but cp1252 assigns printable glyphs. It matters because the inverse chain must encode with exactly the codec that misread — `encode("cp1252")` — or the repair produces near-miss garbage.

</details>

## TL;DR

- Mojibake is deterministic: good bytes, wrong codebook. The rendered junk is testimony; the hex dump is evidence — always drop to bytes first.
- `é` (UTF-8 `C3 A9`) read as cp1252 = `Ã©`. `'` (`E2 80 99`) = `â€™`. One char inflates into one junk char per byte; `Ã`/`Â`/`â` are the cp1252 faces of UTF-8 lead bytes.
- Reverse direction is asymmetric: legacy bytes fed to a UTF-8 decoder produce `�` — and `�` means the data at that position is *already gone*.
- Double encoding (`ÃƒÂ©`) is valid UTF-8 of wrong text — invisible to validators, growing per round trip; invert with `encode("cp1252").decode("utf-8")` once per round.
- Damage becomes permanent only when the misdecoded string is re-encoded and stored; before that it's a viewer-config fix with zero data loss.
- `ï»¿` at position 0 is a leaked UTF-8 BOM (`EF BB BF`); BOMs break shebangs and CSV headers but Excel wants them — set an explicit boundary policy either way.
- cp1252 vs ISO-8859-1: `€ ™ œ " "` in the junk proves cp1252; browsers alias the Latin-1 label to cp1252 anyway (WHATWG).
- Repair order: name the chain → simulate it on a known char → stop the leak → run the tested inverse → add tripwires. Never regex-patch symptoms.
- Recovery fails on U+FFFD tombstones and on the five cp1252-undefined bytes (`81 8D 8F 90 9D`); everything else round-trips byte-identically.
- Bulk historical cleanup: `ftfy` automates inverse-chain detection; hand-verify a sample against hex before trusting any automated repair.
