# Normalization: NFC and Friends

> Unicode gives some characters more than one valid spelling; normalization picks one spelling so that equal-looking strings are actually equal.

**Tier:** 6/10 - Normal Forms | **Lesson handle:** `normalization-nfc-nfd`

## Intuition

Think of street addresses. "42 W. Main St.", "42 West Main Street", and "42 w main street" all point at the same house. If your database stores whichever spelling each person typed, then "find all orders shipped to this house" silently fails — string equality says these are three different addresses. The fix in the postal world is address canonicalization: run every address through a formatter that produces one blessed spelling, then compare the blessed spellings.

Unicode has exactly this problem, baked into the standard on purpose. The character `é` can legitimately be written two ways:

- as **one** code point: U+00E9 LATIN SMALL LETTER E WITH ACUTE (the *precomposed* form), or
- as **two** code points: U+0065 LATIN SMALL LETTER E followed by U+0301 COMBINING ACUTE ACCENT (the *decomposed* form).

Both render identically. Both are correct Unicode. And `"café" === "café"` is `false` when one side is precomposed and the other is decomposed, because string equality in every mainstream language compares code units, not meanings. Normalization is the address formatter: a deterministic function that maps every string in an equivalence class to one canonical representative, so that "same text" and "same bytes" line up again.

Why does Unicode allow duplicate spellings at all? Because rung 2's history demanded it. Unicode promised round-trip compatibility with the legacy encodings that preceded it. Latin-1 had a precomposed `é` at 0xE9, so Unicode needed U+00E9. But the combining-mark system (base letter + accents stacked on) is the general mechanism — it's what lets Unicode support thousands of letter-plus-diacritic combinations, including ones nobody pre-assigned a code point for. Two mechanisms, one visual result, duplicates forever. The standard's answer is not "we'll remove the duplicates" (stability rules forbid that) but "here are four algorithms for collapsing them."

## What's actually happening

### Two kinds of "the same"

Unicode defines two distinct equivalence relations, and the entire NFC/NFD/NFKC/NFKD naming scheme falls out of which relation you use and which direction you go.

**Canonical equivalence**: two sequences are canonically equivalent when they represent *the same abstract character* and should be indistinguishable in appearance and meaning. U+00E9 vs U+0065 U+0301 is the classic pair. Another: U+212B ANGSTROM SIGN is canonically equivalent to U+00C5 LATIN CAPITAL LETTER A WITH RING ABOVE — the Ångström sign got its own code point for legacy round-trip reasons, but it *is* the letter Å. Canonical equivalence is safe to collapse everywhere: no information any user cares about is lost.

**Compatibility equivalence**: two sequences represent the same *underlying* character but may differ in appearance, formatting, or usage. U+FB01 LATIN SMALL LIGATURE FI (`ﬁ`) is compatibility-equivalent to the two letters `fi`. U+00B2 SUPERSCRIPT TWO (`²`) is compatibility-equivalent to plain `2`. U+2460 CIRCLED DIGIT ONE (`①`) is compatibility-equivalent to `1`. Collapsing these **loses information**: `x²` and `x2` do not mean the same thing in a physics paper. Compatibility equivalence is a one-way, lossy flattening you apply only when you deliberately want looser matching.

Every code point may carry a *decomposition mapping* in the Unicode Character Database: canonical decompositions (U+00E9 → U+0065 U+0301; U+212B → U+00C5) and compatibility decompositions (U+FB01 → `f` `i`, tagged `<compat>`; U+00B2 → `2`, tagged `<super>`). The four normal forms are built from these mappings.

### The four forms

| Form | Decompose using | Then recompose? | Character count tendency | Lossy? |
|------|-----------------|-----------------|--------------------------|--------|
| **NFD** | canonical mappings only | no | longer (accents split out) | no |
| **NFC** | canonical mappings only | yes (canonical composition) | shorter (precomposed where possible) | no |
| **NFKD** | canonical + compatibility | no | longest | **yes** |
| **NFKC** | canonical + compatibility | yes (canonical composition) | short, flattened | **yes** |

Mnemonics: **D** = Decomposed, **C** = Composed, **K** = Kompatibility (C was taken). NFC and NFD are interchangeable in information content — you can convert between them freely. NFKC and NFKD destroy formatting distinctions permanently; there is no "de-normalize."

```mermaid
flowchart TD
    S["input string"] --> D1{"which decomposition\nmappings?"}
    D1 -->|"canonical only\n(lossless)"| CD["fully decompose\ncanonically"]
    D1 -->|"canonical + compatibility\n(lossy: ﬁ→fi, ²→2)"| KD["fully decompose,\nincluding compat mappings"]
    CD --> O1["sort combining marks\n(canonical ordering)"]
    KD --> O2["sort combining marks\n(canonical ordering)"]
    O1 -->|stop here| NFD["NFD"]
    O1 -->|"recompose pairs\n(canonical composition)"| NFC["NFC"]
    O2 -->|stop here| NFKD["NFKD"]
    O2 -->|"recompose pairs"| NFKC["NFKC"]
```

**The four normal forms are two decisions: which decomposition table you use (canonical vs compatibility), and whether you recompose afterward.**

### The algorithm, honestly

All four forms share the same skeleton:

**Step 1 — Full decomposition.** Replace every code point with its decomposition mapping, recursively, until nothing decomposes further. For NFD/NFC use only canonical mappings; for NFKD/NFKC use canonical *and* compatibility mappings. Hangul syllables (like 한 U+D55C) decompose algorithmically into their component jamo rather than via table lookup — the standard gives an arithmetic formula because listing all eleven-thousand-plus syllables would be silly.

**Step 2 — Canonical ordering.** Here's the subtlety most explanations skip. When a base letter carries *multiple* combining marks, the marks can arrive in different orders. `ệ` (e with circumflex and dot below, used in Vietnamese) could be typed as e + circumflex + dot-below or e + dot-below + circumflex. Are those the same? Visually yes — the circumflex goes above, the dot goes below; they don't interact. Unicode assigns every code point a **Canonical Combining Class (ccc)**, a number from 0 to 254. Base characters have ccc = 0. Marks that attach below get classes like 220 (U+0323 COMBINING DOT BELOW); marks above get 230 (U+0301 acute, U+0302 circumflex). Canonical ordering does a stable sort of each run of nonzero-ccc marks by their class number. Marks with *different* classes get a defined order (they can't visually interfere, so order is arbitrary but must be fixed); marks with the *same* class keep their input order (they stack, and stacking order is meaningful — two accents above a letter render in sequence).

So NFD of `ệ`, regardless of typing order, is always:

```
U+0065 (e, ccc=0)  U+0323 (dot below, ccc=220)  U+0302 (circumflex, ccc=230)
```

Dot below sorts before circumflex because 220 < 230. This step is why normalization solves not just "precomposed vs decomposed" but also "same marks, different order."

**Step 3 — Canonical composition (NFC/NFKC only).** Walk the decomposed, sorted sequence and greedily recombine base + mark pairs back into precomposed code points, wherever a *primary composite* exists. `e` + circumflex + dot-below... the algorithm pairs the base with each following mark that isn't "blocked" by an intervening mark of the same class, checking the composition table each time. For `ệ` the end result is the single code point U+1EC7 LATIN SMALL LETTER E WITH CIRCUMFLEX AND DOT BELOW, because Vietnamese precomposed letters exist in Unicode. Some decompositions are deliberately *excluded* from recomposition (the composition exclusion list): singletons like U+212B ANGSTROM SIGN never come back — NFC of U+212B is U+00C5, not U+212B. That's the point: one representative per equivalence class.

### A worked byte-level example

Take the string `café` and trace it through both lossless forms, down to UTF-8 bytes (rung 3 skills assumed):

**NFC** — 4 code points, 5 bytes:

```
c        U+0063    63
a        U+0061    61
f        U+0066    66
é        U+00E9    C3 A9
```

**NFD** — 5 code points, 6 bytes:

```
c        U+0063    63
a        U+0061    61
f        U+0066    66
e        U+0065    65
◌́        U+0301    CC 81
```

Same text. Different lengths by every ruler you own: code point count differs (4 vs 5), UTF-8 byte count differs (5 vs 6), UTF-16 code unit count differs (4 vs 5). A SHA-256 of the two differs completely. A B-tree index sees two distinct keys. A unique constraint on `username` happily admits both. If you remember one image from this lesson, make it those two byte dumps: **this is the same word.**

Now the lossy forms, on a nastier input: `ﬁle²` (ligature fi + l + e + superscript two):

```
input:  U+FB01 U+006C U+0065 U+00B2      "ﬁle²"
NFC:    U+FB01 U+006C U+0065 U+00B2      unchanged — ligature and superscript
                                          have only COMPATIBILITY mappings,
                                          and NFC ignores those
NFKC:   U+0066 U+0069 U+006C U+0065 U+0032   "file2"
```

NFC leaves `ﬁ` and `²` alone; NFKC flattens them to `fi` and `2`. Whether that's a bug or a feature depends entirely on what the string is *for* — which is the architectural question the next section answers.

Two more compatibility flattenings worth having in your head, because they show up in real bug reports:

- U+00BD VULGAR FRACTION ONE HALF (`½`) → NFKD gives `1` + U+2044 FRACTION SLASH + `2` — note it's the fraction slash, not ASCII `/`.
- The mathematical styled alphabets, e.g. `𝕬` U+1D56C MATHEMATICAL BOLD FRAKTUR CAPITAL A → `A` under NFKC. This is why NFKC is a spoofing-defense tool: `𝓅𝒶𝓎𝓅𝒶𝓁` NFKC-folds to `paypal`. (Full homoglyph treatment is rung 10; note here only that NFKC catches the lookalikes Unicode *formally* declared equivalent, and none of the ones it didn't — Cyrillic `а` vs Latin `a` survives NFKC untouched.)

### Properties you can lean on

- **Idempotence**: `NFC(NFC(x)) = NFC(x)` for all four forms. Normalizing twice is wasteful but harmless.
- **Uniqueness**: two strings are canonically equivalent iff their NFD forms (equivalently, NFC forms) are code-point-identical. Normalization *is* the equality test for canonical equivalence.
- **Stability**: Unicode's normalization stability policy guarantees that a string containing only assigned code points, once normalized, stays normalized under all future Unicode versions. Your NFC-normalized database column will not rot when the Unicode version ticks over. (Strings containing *unassigned* code points can change once those code points get assigned — one more reason not to store them.)
- **Not closed under concatenation**: `NFC(a) + NFC(b)` is not necessarily NFC. Concatenate `"e"` (NFC) with `"́"` (NFC — a lone combining acute is its own normal form) and you get `e` + U+0301, whose NFC is U+00E9. If you build strings from normalized pieces and the joint matters, re-normalize the result.
- **Most real text is already NFC.** Keyboards, IMEs, and web content overwhelmingly produce NFC already, which is why the W3C recommends NFC for content interchange and why normalizing at boundaries is cheap in practice — the common case is a fast verify-only scan. The famous exception: Apple's HFS+ filesystem stored filenames in a *decomposed* (NFD-variant) form, so filenames that crossed from a Mac — via git repos, rsync, zip files — arrived decomposed and collided with composed spellings elsewhere. (APFS relaxed this, but decomposed filenames from that era still circulate in git histories and archives.)

> **Common misconception:** "Normalization makes strings that look the same compare equal." No — it makes strings that are *canonically or compatibility equivalent* compare equal, which is a much narrower promise. Cyrillic `а` (U+0430) and Latin `a` (U+0061) look pixel-identical in most fonts and are equivalent under **no** normalization form — they are different letters in different scripts, and NFC/NFKC will never merge them. Normalization also does nothing about case (`A` vs `a`) or whitespace variants. Equality-of-appearance is the *confusables* problem (rung 10); equality-of-casing is case folding (rung 7). Normalization only collapses Unicode's own declared duplicate spellings.

### Where in the system to normalize

This is the part interviews and production incidents actually hinge on. The four forms are mechanical; the judgment call is placement.

**The rule: normalize at trust and storage boundaries, to NFC, once — and treat normalization form as part of your data contract.**

```mermaid
flowchart TD
    A["string enters your system\n(user input, API, file, filename)"] --> B{"is it an identifier?\n(username, email local part,\nhostname, tag, key)"}
    B -->|yes| C["NFKC + case fold at\nvalidation time\n(follow UAX 31 / PRECIS profile)"]
    B -->|no, it's content| D["NFC at the boundary,\nstore NFC"]
    C --> E["store the folded form as the\ncanonical key; optionally keep\nthe original for display"]
    D --> F{"comparing / hashing /\nindexing later?"}
    F -->|"inputs all passed the boundary"| G["compare bytes directly —\nalready NFC"]
    F -->|"input of unknown origin\n(old data, third-party feed)"| H["re-normalize before\ncomparing or hashing"]
```

**Identifiers get the lossy hammer (NFKC) at validation time; content gets the lossless one (NFC) at the storage boundary; after the boundary, plain byte comparison is correct.**

Reasoning for each edge of that flowchart:

- **NFC for content** because it's lossless, it's what most input already is, it's the W3C's recommendation for the web, and it's the compact form (nice for storage and for indexes). NFD is the right *internal* form for some text-processing pipelines — stripping accents for search is trivial in NFD (decompose, drop the combining marks, though know this is a blunt instrument that's wrong for some languages) — but decompose internally and transiently; store NFC.
- **NFKC for identifiers** because for a username or hostname, the formatting distinctions compatibility equivalence preserves are pure attack surface: you do not want `ﬁle` and `file` to be two different registered usernames, or `admin` and `𝖺𝖽𝗆𝗂𝗇` to coexist. This is the direction the standards point: UAX #31 (identifiers) and the IETF PRECIS framework (RFC 8264) both build identifier profiles on NFKC or NFC plus case folding and character-class restrictions. Don't invent your own identifier profile; adopt one.
- **Never NFKC content.** A physics forum that NFKC-normalizes posts turns `E = mc²` into `E = mc2`, `ℌ` into `H`, and every carefully typed `①②③` list into digits. Lossy normalization of user prose is data corruption with a standards document attached.
- **Normalize before you hash, sign, or index — and pin the form.** A signature over the NFD bytes will not verify against the NFC bytes of the "same" text. Any system that hashes text (dedup, content addressing, signatures, cache keys) must declare a normalization form as part of the format, or equality becomes platform-dependent (thanks, macOS filenames).
- **Don't normalize on every comparison as a lifestyle.** Normalizing lazily at each compare site means (a) you pay repeatedly, (b) you *will* miss a site, and (c) your stored bytes still collide-or-not unpredictably at the database layer, where unique indexes compare bytes, not equivalence classes. Push it to the boundary; make the interior of the system a normalized zone where `==` is trustworthy.
- **Databases are boundary components too.** If the application normalizes but a second writer (a migration script, another service, a manual `INSERT`) doesn't, the invariant is fiction. Enforce at the schema edge if your stack allows (a CHECK/trigger, or a generated normalized column that carries the unique index), or at minimum funnel all writes through the normalizing layer.

In code, the primitive is everywhere and cheap to reach: JavaScript `str.normalize('NFC')` (default is NFC), Python `unicodedata.normalize('NFC', s)`, Java `java.text.Normalizer.normalize(s, Form.NFC)`, ICU's `Normalizer2` for C/C++ and everything else. The hard part was never calling the function; it was deciding who calls it, where, with which form — and writing that decision down.

## The workflow (copy this)

When you're designing or auditing a system's text handling, run this procedure:

1. **Inventory the string classes.** List every kind of string the system stores or compares: usernames, emails, file paths, search queries, document bodies, tags, URLs. For each, label it *identifier* (matched for security/uniqueness) or *content* (displayed to humans, meaning preserved).
2. **Assign a form per class.** Content → NFC. Identifiers → an NFKC-based profile (UAX #31 / PRECIS style: NFKC + case fold + reject disallowed characters), applied at validation. Write the assignment into the data contract / schema docs.
3. **Find the boundaries.** Every ingress: HTTP handlers, message consumers, file importers, CLI args, filenames from the OS. Normalization happens exactly there — after decoding bytes to a string (rung 1's job), before any validation, storage, or comparison.
4. **Verify with a hostile fixture set.** Build a test fixture file containing: `é` both ways, `ệ` with marks in both orders, `Å` three ways (U+00C5, U+212B, A + U+030A), `ﬁ`, `²`, `½`, a Hangul syllable precomposed and as jamo, and a fullwidth `ａｄｍｉｎ`. Assert: content paths preserve `²`; identifier paths reject-or-fold everything to one canonical registrant; equality and uniqueness hold across all spellings of the same text.
5. **Audit the hash/sign/index sites.** grep for hashing, signing, cache-key construction, and unique indexes over text columns. Each one must be downstream of normalization or perform it explicitly. Any that aren't are latent duplicate-key or verification-failure bugs.
6. **Check the concatenation seams.** Anywhere normalized fragments are joined and the result is re-compared or re-hashed, re-normalize the joint.
7. **Interrogate legacy data.** Existing rows predate the policy. Write a one-off scan: `SELECT` rows where `col != normalize(col)` (via a script if the DB lacks the function). Decide explicitly: migrate in place, normalize-on-read until rewritten, or accept and document.

## Produce the artifact

Build a **normalization forensics report** — a small script plus a written table proving you can predict and verify all four forms.

1. In any language with normalization built in (Python's `unicodedata` is the lowest-friction choice), write a script `nfc_lab.py` that takes a string and prints, for each of NFD/NFC/NFKD/NFKC: the code points (`U+XXXX NAME` per character, via `unicodedata.name`), the code point count, and the UTF-8 hex bytes.
2. Run it on this fixture set: `café` (typed normally), `café` (built as `"café"`), `ệ` built as `"ẹ́"` (marks deliberately in the *wrong* order), `Å` as U+212B, `ﬁle²`, `½`, and `한` built from jamo `"한"`.
3. **Before running each case, write down your prediction** of the NFC and NFKC output code points. Then run and mark each prediction right or wrong. The `ệ` case must show canonical reordering (dot below before circumflex in NFD) and full composition to U+1EC7 in NFC; the U+212B case must show it never returns under NFC.
4. Finish the report with a five-line "policy for my current project" section: which string classes exist in a real system you work on, which form each gets, and at which code boundary. Name actual files/endpoints.

You've proven the rung when your predictions are right (or you can explain each miss via combining classes or composition exclusions) and the policy section names real code locations, not abstractions.

## Pitfalls

- **Normalizing at comparison sites instead of boundaries.** You'll miss one — usually the database unique index, which compares raw bytes and cheerfully stores both spellings of the same username.
- **Using NFKC on content.** `mc²` becomes `mc2`, `ﬁ` ligatures in typeset text silently unligature, `½ cup` becomes `1⁄2 cup` with a fraction slash your downstream parser has never met. NFKC is for matching, not for storage of prose.
- **Believing normalization solves lookalikes.** It only merges what Unicode declared equivalent. Cross-script homoglyphs (Cyrillic/Latin), and case variants, pass straight through. Security matching needs NFKC *plus* case folding *plus* confusable detection (rung 10).
- **Hashing or signing un-normalized text.** Same document, different platform, different digest. If a spec involving text hashing doesn't name a normalization form, that's a spec bug — file it.
- **Forgetting concatenation breaks the invariant.** Joining two NFC strings can produce a non-NFC string when the second begins with a combining mark. Rare in benign data, reliably reachable by attackers.
- **Assuming filenames are normalized like your data.** Classic incident shape: repo cloned on a Mac, filename `résumé.pdf` stored decomposed by HFS+, CI on Linux looks up the composed spelling, file "not found" while `ls` shows it plainly. Compare filenames normalized; never assume the OS did it for you.
- **Normalizing before decoding is settled.** Normalization operates on code points. If you're still at the "is this UTF-8 or Latin-1?" stage (rung 1 / rung 9 territory), normalizing garbage just produces normalized garbage. Bytes → decode → normalize, in that order, always.
- **Treating NFC↔NFD as the whole story and skipping canonical ordering.** Multi-accent scripts (Vietnamese, Hebrew, Arabic, polytonic Greek) hit the mark-reordering path constantly. If your mental model is only "composed vs decomposed," `ẹ́` vs `ẹ́` will still surprise you.

## Terms used

- **Canonical equivalence** — Unicode's relation between sequences that represent the identical abstract character and must be treated as indistinguishable (é precomposed vs decomposed).
- **Compatibility equivalence** — the looser, lossy relation between sequences with the same underlying character but different formatting/appearance (ﬁ vs fi, ² vs 2).
- **Decomposition mapping** — per-code-point data in the Unicode Character Database giving its canonical or compatibility expansion.
- **NFD / NFC** — canonical decomposition, without / with canonical recomposition. Lossless.
- **NFKD / NFKC** — compatibility decomposition, without / with canonical recomposition. Lossy by design.
- **Canonical Combining Class (ccc)** — the 0–254 number driving the stable sort of combining marks; 0 marks a base/starter character.
- **Canonical ordering** — the sort of adjacent nonzero-ccc marks that makes mark order deterministic.
- **Composition exclusion** — a code point (e.g. U+212B) whose decomposition exists but which is never re-produced by composition; keeps one representative per class.
- **Precomposed character** — a single code point encoding a base-plus-marks combination (U+1EC7 ệ).
- **Stability policy** — Unicode's guarantee that normalized strings of assigned code points stay normalized in future versions.
- **UAX #31 / PRECIS** — the Unicode identifier spec and the IETF framework (RFC 8264) defining NFKC/NFC-based profiles for usernames and similar identifiers.

## Going deeper

- **UAX #15, "Unicode Normalization Forms"** — the normative definition of all four forms, the algorithm, and the stability guarantees. Dense but the worked examples in its tables are excellent.
- **The Unicode Standard, Core Specification, ch. 2 & 3** — canonical/compatibility equivalence, combining classes, and the conformance requirement that processes treat canonically equivalent sequences identically.
- **UAX #31, "Unicode Identifiers and Syntax"** and **RFC 8264 (PRECIS)** — the standards to copy instead of inventing your own identifier normalization policy.
- **W3C, "Character Model for the World Wide Web: String Matching"** — the web-architecture view on why NFC is the interchange recommendation and where matching should happen.
- **Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets"** — the guide canon; predates deep normalization coverage but frames the encoding-vs-meaning split this lesson builds on.
- **ICU documentation, `Normalizer2`** — the reference implementation most languages' normalizers wrap or imitate; its docs discuss the fast "quick check" path (UAX #15's `isNormalized`-style properties) for verifying already-NFC text cheaply.

## Check yourself

1. Two strings render identically as `noël`, but equality returns false. Name the two likely code point sequences and the exact operation that makes them compare equal.
2. What does canonical ordering do, what property drives it, and why is it needed *in addition to* composition/decomposition?
3. Your product manager wants user posts normalized with NFKC "to be thorough." Give two concrete corruptions this causes, and state the correct form and placement for content.
4. Why does NFC(U+212B ANGSTROM SIGN) yield U+00C5 rather than staying U+212B, given that NFC is the *composing* form?
5. A signed JSON document verifies on Linux but fails verification after round-tripping through a macOS checkout. Explain the mechanism and the spec-level fix.

<details><summary>Answers</summary>

1. One is `n o e U+0308-combining-diaeresis l` (decomposed), the other `n o U+00EB l` (precomposed ë). Applying the same normalization form to both — e.g. `normalize('NFC')` — maps them to identical code point sequences, after which ordinary equality works.
2. Canonical ordering stable-sorts each run of combining marks (characters with nonzero Canonical Combining Class) by their ccc value. It's needed because a base with multiple non-interacting marks (dot below + circumflex) can be entered in either order; without a defined order, two canonically equivalent strings would still differ code-point-wise even after decomposition, and composition alone wouldn't fix it.
3. NFKC turns `mc²` into `mc2`, `ﬁ` into `fi`, `½` into `1⁄2` (fraction slash), circled numbers into digits — all silent meaning/formatting loss in user prose. Content should get NFC (lossless), applied once at the input/storage boundary; NFKC is reserved for identifier matching.
4. U+212B is on the composition exclusion list: its canonical decomposition (to U+00C5) is applied, but composition never re-produces excluded characters. This guarantees a single representative (U+00C5) for the equivalence class — otherwise NFC would have two possible outputs for the same abstract character.
5. HFS+-era macOS decomposes filenames (and tooling that touched them may have propagated decomposed text), so the bytes of a path or of text incorporating it changed from NFC to NFD while remaining canonically equivalent; the signature covers bytes, so verification fails. Fix: the format/spec must pin a normalization form (typically NFC) applied immediately before hashing/signing and before verification.

</details>

## TL;DR

- Unicode legally spells some characters multiple ways: precomposed (U+00E9) vs base+combining marks (U+0065 U+0301). String equality compares code units, so identical-looking text can compare unequal.
- Canonical equivalence = same character, safe to collapse everywhere. Compatibility equivalence = same underlying character, different formatting (ﬁ/fi, ²/2) — collapsing it is lossy.
- Four forms = two switches: decomposition table (canonical → NFD/NFC; +compatibility → NFKD/NFKC) × recompose or not (C vs D).
- The algorithm is decompose fully → sort combining marks by Canonical Combining Class → (for C forms) recompose, skipping composition exclusions.
- `café`: NFC is 4 code points / 5 UTF-8 bytes; NFD is 5 / 6. Different hashes, different index keys, same word.
- Normalized forms are idempotent and stable across Unicode versions, but NOT preserved by concatenation — re-normalize joins.
- Policy: content → NFC at ingress/storage boundaries; identifiers → NFKC + case fold per UAX #31/PRECIS at validation; never NFKC prose.
- Normalize before hashing, signing, or unique-indexing, and pin the form in the spec.
- Normalization does not merge cross-script homoglyphs or case variants — that's case folding (rung 7) and confusables (rung 10).
- macOS HFS+ stored filenames decomposed: the canonical real-world source of NFD sneaking into NFC-assuming systems.
