# Unicode & Text Encoding: Tools

> Your instruments for reading bytes, replaying the crime, and proving which decoder lied — because in this domain the answer is never "the string looks wrong," it's "these exact bytes decoded under that exact charset."

Every hard text bug in this guide comes down to a disagreement about which of the four rulers you're holding (bytes, code units, code points, graphemes) and which encoding turned one into another. The tools below exist to collapse that ambiguity fast. The staff move is not knowing the tools — it's reaching for the *raw bytes* first, always, before you trust any rendering. A terminal, an editor, a browser, and a database will each lie to you in a different dialect. A hex dump does not.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| Hex dump (`xxd`, `hexdump -C`, `od -An -tx1`) | What are the *actual bytes*, before anything decoded them? | First move on any mojibake, BOM, or "invisible character" bug. The ground truth. |
| `iconv` | If I decode these bytes as X and re-encode as Y, what comes out — and does it round-trip? | Reproducing a corruption, testing a repair, confirming a source charset. |
| `file -i` / `chardetect` | What does a heuristic *guess* this file's encoding is? | A lead, never a verdict — a starting hypothesis when you have no charset metadata. |
| `unicode` / `uniname` / an inspector site | What code point is this, and what are its properties (category, name, combining class)? | Identifying a homoglyph, a combining mark, a lone ZWJ, a variation selector. |
| Language runtime REPL (`node`, `python3`) | How does *this platform* count, normalize, and segment this string? | Confirming code-unit vs code-point vs grapheme behavior; reproducing a length/slice bug. |
| ICU (`icu`, `PyICU`, `Intl.*`) | What is the *correct* normalization / collation / segmentation, per the standard? | The authority when hand-rolled logic disagrees with Unicode. |
| Normalization + segmentation probes (`String.prototype.normalize`, `Intl.Segmenter`, `unicodedata`) | Are these two strings canonically equal? Where do the real character boundaries fall? | Equality-that-should-hold-but-doesn't; truncation that splits a glyph. |
| Charset-declaration audit (HTTP headers, `<meta charset>`, DB/connection charset, `locale`) | Who is *claiming* what encoding at each layer of the pipeline? | Every mojibake bug is ultimately a disagreement between two of these declarations. |

## Core tools, deeply

### The hex dump — your ground truth

**What it is.** `xxd`, `hexdump -C`, `od -An -tx1` — anything that shows you bytes as bytes, with an ASCII gutter. This is the single most important instrument in the domain, because it is the one thing in your entire stack that does not decode.

**How a staff engineer actually uses it.** Not "let me glance at the file." You dump the *specific bytes* around the corruption and read them against the UTF-8 bit-packing scheme from [L03](./lessons/L03-utf8-by-hand.md) in your head. You see `c3 a9` and you know instantly: lead byte `110xxxxx` + continuation `10xxxxxx`, two-byte sequence, U+00E9, `é` — correctly encoded UTF-8. You see `c3 83 c2 a9` and you know you're looking at double-encoded `é` (the `c3 a9` got itself re-run through UTF-8 as if it were two Latin-1 characters). The hex is a receipt; the byte patterns are signatures. You pipe the exact failing field through a dump before you form any theory. When someone shows you a screenshot of garbage, your first sentence is "get me the bytes."

**One power move.** When a bug report says "there's an invisible character breaking my parser," dump the region and scan the ASCII gutter for `ef bb bf` at the very start (UTF-8 BOM, U+FEFF — the classic invisible-first-character bug from [L09](./lessons/L09-mojibake-and-bom-forensics.md)) or for `e2 80` sequences (the U+2000-block: non-breaking spaces, directional marks, the ZWJ `e2 80 8d`). The eye that has memorized a dozen byte prefixes solves in ten seconds what a debugger never surfaces, because the debugger prints the *decoded* string and the whole point is that the character is invisible once decoded.

**Its blind spot.** A hex dump tells you the bytes and nothing about *intent*. It cannot tell you what encoding the author meant, only what the bytes are consistent with — and many byte sequences are valid under several encodings. `e9` alone is `é` in Latin-1 and an ill-formed lead byte in UTF-8; the dump shows you `e9` and shrugs. It also can't tell you whether corruption already happened upstream of the file you're holding. Ground truth, yes — but ground truth about *this* artifact, not the whole pipeline.

### `iconv` — the crime reconstruction rig

**What it is.** A command-line transcoder: decode bytes as one charset, re-encode as another. The lab bench where you replay corruptions and test repairs.

**How a staff engineer actually uses it.** Mojibake is a two-step crime: the right bytes got decoded under the wrong charset, then often re-encoded and stored. `iconv` lets you replay both steps and the inverse. You have `Ã©` on screen and you suspect "UTF-8 bytes read as Latin-1." You take the *displayed* text, encode it back to Latin-1 bytes, then decode those bytes as UTF-8 — if `é` falls out, your theory is proven and you now know the exact repair. This is the disciplined version of guessing: you don't eyeball it, you round-trip it and watch it either reconstruct clean text or produce more garbage.

**One power move.** Use `iconv` to *confirm reversibility before you attempt a bulk repair*. Run the candidate decode over a sample of the corrupted column and check that re-encoding reproduces the stored bytes exactly. If it round-trips losslessly, the damage is reversible and you can fix the whole table with confidence. If it doesn't — if U+FFFD replacement characters have already been baked in — you know the information is *gone* and no transcode will bring it back (see the false trails below). Proving reversibility first is what separates a repair from making it worse.

**Its blind spot.** `iconv` operates purely on bytes and named charsets. It has no idea about normalization forms, grapheme boundaries, or collation — a string can transcode perfectly and still be "wrong" because it's NFD where your database expects NFC. It also can't detect the *original* encoding for you; you supply the hypothesis, it only tests it. And once replacement characters or double-encoding have destroyed information, `iconv` will cheerfully transcode the damage without a word of warning.

### The runtime REPL — where the platform confesses

**What it is.** A live `node` or `python3` session. The fastest way to see how *your actual runtime* measures and mangles a string, as opposed to how the standard says it should.

**How a staff engineer actually uses it.** The four-rulers problem from [L05](./lessons/L05-grapheme-clusters.md) is invisible until you make a platform show its work. You paste the emoji or accented string into a REPL and ask it every length at once: byte length of the UTF-8 encoding, `.length` (which in JS is UTF-16 code units — the lie from [L04](./lessons/L04-utf16-surrogates-and-js-lies.md)), spread-into-array length (code points), and segmenter length (graphemes). Four different numbers for one visible string is not a bug, it's the whole domain in one screen. You reproduce the customer's "my 10-character limit rejected a 3-emoji name" bug in fifteen seconds because you can see the field is measuring the wrong ruler.

**One power move.** Keep a two-line probe ready that prints all four lengths plus the code points in `U+` notation for any input. When a bug lands, you paste the offending string and the diagnosis is on screen before you've finished reading the ticket — you can see the lone surrogate, the trailing combining mark, the unexpected variation selector. The staff engineer doesn't reason about what the string *might* contain; they make the runtime enumerate it.

**Its blind spot.** A REPL shows you *one platform's* behavior, and platforms disagree loudly — JS counts UTF-16 code units, Python 3 counts code points, Go ranges over runes, Swift over graphemes. The bug may only exist at the seam *between* two of them, which no single REPL reveals. And REPLs happily normalize or re-encode on paste (your terminal, clipboard, and font all get a vote), so a character can change identity between the ticket and your prompt — which is exactly why the hex dump, not the REPL, is the ground truth.

### ICU and the standard-library Unicode services

**What it is.** ICU (International Components for Unicode) and its platform surfaces — `Intl.Collator`, `Intl.Segmenter`, `String.prototype.normalize`, Python's `unicodedata`, ICU's `BreakIterator` and `Normalizer`. The reference implementation of the algorithms in [L06](./lessons/L06-normalization-nfc-nfd.md), [L07](./lessons/L07-case-folding-and-collation.md), and [L08](./lessons/L08-emoji-and-zwj-sequences.md).

**How a staff engineer actually uses it.** As the *authority you defer to*, not code you reimplement. When two strings that look identical won't compare equal, you don't write a character loop — you normalize both to NFC and compare, and you trust ICU's normalization over any intuition. When sort order looks wrong, you reach for a locale-aware collator instead of `<` on raw code points, because you know code-point order is not alphabetical order and never was. When you need to truncate a display name safely, you segment with a grapheme break iterator rather than slicing by index. The whole posture is: Unicode already solved this correctly and painfully; your job is to call the right service with the right locale, not to relitigate the Turkish dotless-i trap by hand.

**One power move.** Pin normalization and case folding to the *boundary* of your system and route every comparison through ICU with an explicit locale. The staff instinct is that casing and collation are locale opinions, not string operations — so you never call a locale-less `toLowerCase` in a security or identity path (that's how the Turkish `i`/`İ` bug ships), and you never compare what you haven't folded. Making ICU the single chokepoint for these operations is the setup that prevents a whole class of bugs from ever being written.

**Its blind spot.** ICU tells you what's *correct per the Unicode standard and CLDR data*, which is not always what your legacy data or your peer systems actually did. Its correctness is also versioned: normalization is stable, but segmentation rules and emoji sequences evolve with Unicode releases, so two services on different ICU/CLDR versions can segment the same emoji family differently. And ICU says nothing about the byte layer — it operates on already-decoded strings, so it is useless for the mojibake and BOM problems where the corruption happened *before* anything became a string.

### The charset-declaration audit

**What it is.** Not one tool but a discipline: walking every layer that *declares* an encoding — the HTTP `Content-Type` charset, the document's `<meta charset>`, the database and connection charset, the file's BOM, the terminal's locale — and checking whether they agree.

**How a staff engineer actually uses it.** Every mojibake bug from [L09](./lessons/L09-mojibake-and-bom-forensics.md) is ultimately two layers declaring different encodings and one of them winning silently. So when garbage appears, you don't stare at the garbage — you enumerate the declarations along the path the bytes traveled and look for the disagreement. Bytes were written as UTF-8 but the connection charset says latin1? There's your crime scene. The database column is `utf8` (which in MySQL famously means three-byte-max, not real UTF-8) so a four-byte emoji got truncated or rejected? There's your crime scene. You treat the pipeline as a chain of custody and find the link where the label stops matching the contents.

**One power move.** Draw the byte's journey as a line — producer, transport, storage, retrieval, render — and annotate each hop with the encoding it *declares* and the encoding the bytes *actually are*. The disagreement is almost always at a single hop, and once you can see the whole chain the fix is obvious: make the lying layer tell the truth, don't add a compensating re-decode downstream (compensating hacks are how you get double-encoding).

**Its blind spot.** Declarations are claims, and claims can be absent or wrong — plenty of systems send no charset at all and lean on a default, or send `utf-8` while writing Windows-1252. The audit tells you what each layer *promises*, not what it *did*; only the hex dump closes that gap. And it can't see corruption that happened inside a black-box component you don't control, where bytes went in clean and came out mojibake with every visible declaration still saying UTF-8.

## Choosing under pressure

**"Text is showing up as garbage (`Ã©`, `â€™`, `�`)."** Hex dump first — get the raw bytes of the failing field. Match the byte pattern against the mojibake taxonomy in [L09](./lessons/L09-mojibake-and-bom-forensics.md) to name the crime. Then `iconv` to prove the decode chain and test the repair. Only *after* you know the bytes do you touch the charset-declaration audit to find *where* the wrong decode happened. Never start by editing config to "try utf-8" — you'll paper over the symptom and often double-encode.

**"Two strings look identical but won't compare equal."** This is a normalization problem, not an encoding problem — skip the hex dump instinct. Drop into a REPL, print both strings' code points in `U+` notation, and you'll see one is precomposed (`é` = U+00E9) and the other decomposed (`e` + U+0301). Normalize both to NFC via ICU and compare. If they're *still* unequal, look for invisible characters — a trailing ZWJ, a variation selector, a stray BOM — again visible only in the code-point enumeration.

**"My length check / truncation / slice is behaving weirdly with emoji or accents."** REPL, immediately, printing all four lengths. The number that surprises you tells you which ruler your code is wrongly using. The fix is almost always to switch that operation to grapheme segmentation via `Intl.Segmenter` or ICU `BreakIterator`, per [L05](./lessons/L05-grapheme-clusters.md) and [L08](./lessons/L08-emoji-and-zwj-sequences.md). Do not "fix" it by rejecting the input.

**"Is this username / domain / identifier trying to spoof another one?"** Inspect the code points first — a character inspector reveals the Cyrillic `а` (U+0430) hiding among Latin letters. Then reach for the standard's confusables and skeleton machinery (UTS #39) via ICU rather than eyeballing, and apply the NFKC + case-fold identifier pipeline from [L10](./lessons/L10-homoglyphs-and-text-security.md). The eye is exactly the wrong instrument here; that's the entire attack.

## Setup that pays rent

The incident is not the time to discover you can't see your own bytes. Instrument before you need it.

- **Make raw bytes reachable in production paths.** A debug endpoint, log formatter, or admin view that can render the *hex* of a stored field on demand. The single most common reason a text incident drags on is that nobody can get the raw bytes out of the running system, so everyone argues over decoded screenshots. Build the byte-peek before you need it.

- **Pin encoding at every boundary, explicitly, and log the decision.** UTF-8 at rest, UTF-8 on the wire, `<meta charset="utf-8">`, a database and connection charset that means *real* four-byte UTF-8 (on MySQL that's `utf8mb4`, not `utf8` — a config key worth getting exactly right). Never rely on a platform default, because defaults differ by OS locale and that's a bug that only reproduces on one machine. Log the charset you decoded with at each ingest point so the chain of custody is in your logs, not your memory.

- **Normalize at the border, once, and record where.** Choose NFC as the canonical stored form (the web's de facto form from [L06](./lessons/L06-normalization-nfc-nfd.md)), normalize on the way in, and document the boundary so future engineers don't double-normalize or normalize in the middle. Equally important: write down where you must *not* normalize — passwords, cryptographic signatures, and raw payloads, per [L10](./lessons/L10-homoglyphs-and-text-security.md) — because a well-meaning normalize in an auth path silently changes what users typed.

- **Route all comparison, casing, and sorting through one locale-aware chokepoint.** A single module that owns `fold`, `collate`, and `segment`, backed by ICU, so no one ever calls a locale-less `toLowerCase` in an identity check and ships the Turkish-i bug. Centralizing these operations means the correct behavior is the *default* behavior, and the dangerous primitives are one lint rule away from being caught.

- **Add emoji and combining marks to your test fixtures now.** Seed test data with a ZWJ family emoji, a skin-tone-modified profession, a flag (regional indicator pair), a decomposed accented name, and a right-to-left string. These are the harshest stress tests your text code will face ([L08](./lessons/L08-emoji-and-zwj-sequences.md)), and finding out your length limits, cursor logic, and database columns break on them is a fixture you write, not a customer you lose.

## See also

- [Concepts](./concepts.md) — the ten-rung ladder these tools operate on.
- [Debugging at Staff Level](./debug.md) — the playbook these instruments feed.
- [L09 — Mojibake and BOM Forensics](./lessons/L09-mojibake-and-bom-forensics.md) — the byte-signature reading these tools automate.
- [i18n & Localization](../i18n-l10n/_index.md) — where encoding, collation, and normalization become product requirements.
- [Input Validation & Output Encoding](../input-validation-output-encoding/_index.md) — the security-facing sibling of the charset-declaration discipline.
