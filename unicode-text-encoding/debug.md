# Unicode & Text Encoding: Debugging at Staff Level

> Text bugs lie better than any other bug, because the evidence rewrites itself — every terminal, editor, and log viewer between you and the truth silently re-decodes the string. Staff-level debugging here is the discipline of getting to the bytes before the layers get to you.

The defining feature of this domain is that the bug is *usually already invisible by the time you see it*. A byte got decoded wrong three hops upstream, stored, retrieved, re-decoded, and rendered — and now you're staring at `Ã©` or `�` or nothing at all, trying to reason backward through a chain of custody where every link had a chance to lie. The engineers who are slow at these bugs guess at encodings and toggle config until the symptom moves. The engineers who are fast do the opposite: they refuse to trust any rendering, get the raw bytes, and *replay the crime* until the exact garbage reproduces. When your reproduction matches the report byte-for-byte, you have not just a theory — you have the fingerprint.

## How this layer fails

The failure modes here are specific and, once you've named them, recognizable on sight. This is a taxonomy worth memorizing, because in this domain the *shape of the garbage names the cause*.

- **Decode-under-wrong-charset (classic mojibake).** Correct bytes, wrong decoder ring. UTF-8 bytes read as Latin-1 or Windows-1252 gives the signature `Ã©`, `Ã¨`, `â€™`, `â€œ`. The bytes are innocent; a declaration lied. This is the most common failure in the domain and the most reversible.

- **Double encoding.** The output of one wrong-decode gets re-encoded and stored, so `é` becomes `Ã©` becomes `Ã‚Â©`-style sludge. Each round adds a layer of `Ã` prefixes. Recognizable because the garbage is garbage-of-garbage — regular, nested, and reversible *if* you unwind it the exact number of times it was wound.

- **Information-destroying corruption (U+FFFD).** A decoder hit bytes it couldn't interpret and substituted the replacement character `�`. Unlike mojibake, this is *lossy* — the original bytes are gone, overwritten by U+FFFD. No transcode brings them back. The single most important early distinction you make is mojibake (reversible) vs replacement damage (not).

- **The BOM as an invisible first character.** A UTF-8 BOM (`ef bb bf`, U+FEFF) rides at the front of a file and shows up as an invisible character that breaks JSON parsers, corrupts the first CSV header, or makes a string comparison fail for no visible reason. The bug is a character you literally cannot see in any rendering — only in the hex.

- **Ruler mismatch (the four lengths).** Code measures a string with the wrong unit: a "max 20 characters" limit counts UTF-16 code units and rejects a valid 12-emoji name; a substring splits a surrogate pair and produces a lone surrogate; a truncation cuts through a grapheme cluster and orphans a combining mark or a ZWJ. The string is fine; the *measurement* is wrong. See [L05](./lessons/L05-grapheme-clusters.md).

- **Normalization drift.** Two strings that render identically won't compare equal, deduplicate, or match a lookup, because one is NFC (`é` = U+00E9) and the other is NFD (`e` + U+0301). Filenames from macOS arrive decomposed; user input arrives composed; your index has both and thinks they're different people. See [L06](./lessons/L06-normalization-nfc-nfd.md).

- **Locale-sensitive casing and collation bugs.** A locale-less `toLowerCase` mangles the Turkish `i`/`İ` and lets `admin` and `admın`-style tricks through, or code-point sort order puts `Z` before `a` and every non-ASCII name at the bottom. The operation ran; it ran under the wrong locale opinion. See [L07](./lessons/L07-case-folding-and-collation.md).

- **The emoji stress fracture.** Multi-code-point emoji — ZWJ families, skin-tone modifiers, flags, keycaps — expose every latent ruler and normalization bug at once. A reversed string mangles the joiners, a database column max-length rejects a flag, a cursor lands in the middle of a family. Emoji don't introduce new bugs so much as detonate the ones you already had. See [L08](./lessons/L08-emoji-and-zwj-sequences.md).

- **Ill-formed strings.** Lone surrogates (from a bad UTF-16 slice), overlong UTF-8 encodings, or unpaired code units that are technically not valid Unicode but got stored anyway. These blow up at the *next* boundary that validates strictly — a serializer, a database, a different language runtime — far from where they were created.

## The triage sequence

The first fifteen minutes decide whether this is a twenty-minute bug or a two-day one. The order below is not arbitrary; each step either produces the ground truth the next step needs, or rules out an entire branch of the taxonomy.

**First: get the raw bytes of the failing string. Nothing before this.** Hex-dump the exact field, not a screenshot of it, not a copy-paste through three clipboards (which re-encode). Everything downstream is a theory; the bytes are the fact. If you cannot get the bytes out of the system, that is your first problem to solve, before the actual bug. You do this first because *every other diagnostic tool decodes*, and decoding is precisely the operation under suspicion.

**Second: classify reversible vs lossy.** Scan the bytes for `ef bf bd` (U+FFFD, the replacement character in UTF-8). If replacement characters are baked into the stored bytes, the original information is *gone* — this is now a data-recovery and prevent-recurrence problem, not a repair problem, and you should stop hunting for a transcode that will never exist. If there are no replacement characters, the data is likely intact and reversible, and the rest of triage is about finding which decode to apply. You make this cut second because it determines whether the remaining twelve minutes are even worth spending on repair.

**Third: match the byte pattern to a named crime.** `Ã`-prefixed pairs → UTF-8 as Latin-1. `â€` sequences → UTF-8 curly-quotes/dashes through Windows-1252. `ef bb bf` at offset zero → UTF-8 BOM. Nested `Ã‚` → double encoding. Reading the bytes against the taxonomy in [L09](./lessons/L09-mojibake-and-bom-forensics.md) usually names the exact wrong-decode in under a minute. You do this third because a named crime tells you *where* to look in the pipeline — you now know the two encodings involved and can go find the hop where they disagree.

**Fourth (only if the bytes look correct): suspect the non-byte layer.** If the hex dump shows well-formed UTF-8 and no BOM, the problem is not encoding — it's normalization, ruler-mismatch, or collation. Pivot to a REPL and enumerate code points and the four lengths. This is the branch where "the bytes are fine but the string still misbehaves" lives, and starting here when the bytes are *not* fine wastes the whole session. That's why it's fourth: you only reach it after the byte layer is cleared.

## Localizing the fault

The search space in a text bug is the *pipeline*, and the winning move is always to cut it in half by comparing bytes at two points and asking "was it already wrong here?"

**Bisect the chain of custody.** Bytes travel producer → transport → storage → retrieval → render. Capture the raw bytes at the midpoint of that chain and compare them to the source. If the midpoint is already corrupt, the crime happened upstream; if it's still clean, downstream. Two dumps halve the pipeline. Repeat. This is binary search over hops, and it converges in log time on the single boundary where clean bytes became garbage — which is nearly always *one* hop, not a diffuse rot.

**Bisect the declaration stack.** Every hop *declares* an encoding: HTTP charset, `<meta>`, DB charset, connection charset, terminal locale. Walk them and find the two that disagree. The corruption is at the seam between a layer that wrote UTF-8 and the next layer that read it as something else. You don't need to inspect the data at every hop if you can catch the *declarations* lying to each other — the mismatch localizes the fault by itself.

**Bisect the ruler.** For length/slice/truncation bugs, print all four lengths (bytes, code units, code points, graphemes) of the offending string in a REPL. The length that disagrees with what your code assumed *is* the bug's location — you now know exactly which operation is holding the wrong ruler, and you go find that one call.

**Bisect the input, not just the code.** When a batch job corrupts *some* rows, binary-search the *data*: which specific characters trigger it? It's almost always the astral-plane characters (emoji, rare CJK — the four-byte UTF-8 sequences), the combining marks, or the RTL/bidi characters. Narrowing to the triggering character class tells you the failure mode (surrogate handling, three-byte-`utf8` column, normalization) before you've read a line of the code.

**Minimize to the shortest reproducing string.** Strip the input down to the fewest code points that still reproduce. A bug that needs exactly "base letter + combining mark" is a normalization bug; one that needs exactly a surrogate pair is a UTF-16 bug; one that needs a ZWJ is a segmentation bug. The minimal reproduction *is* the diagnosis.

## The hard bugs

**The double-encoding onion.** Someone "fixed" a mojibake bug by adding a compensating re-decode downstream instead of fixing the layer that lied. Now text is decoded wrong, then decoded wrong-again to compensate, and the two errors *sometimes* cancel — so it looks fine for ASCII and shatters on the first accented character or emoji. The nightmare is that every layer looks locally correct and the bug only exists in the composition. **How you corner it:** dump bytes at every hop and find where the *count* of `Ã` prefixes changes. Each encode/decode adds or removes exactly one layer of the onion. You don't reason about it — you count the layers in the hex and remove the compensating hack at its source, then fix the *original* lying declaration. Never add a third re-decode; that's how the onion grew.

**The intermittent astral-plane failure.** A system works for months, then corrupts or crashes on specific rows. The trigger is four-byte UTF-8 — an emoji, a rare CJK character, an astral-plane code point — hitting a layer that only handles the BMP: a MySQL `utf8` column (three-byte max), a UCS-2-era API, a regex that assumed one code unit per character. It's prod-only and data-dependent because your test fixtures were all ASCII and Latin-1. **How you corner it:** the moment a bug is "only some rows," you suspect the astral plane and grep the failing rows for four-byte sequences. The fix is at the layer that truncated or rejected them — a real four-byte-capable column, surrogate-aware slicing per [L04](./lessons/L04-utf16-surrogates-and-js-lies.md) — and the prevention is emoji in your fixtures forever after.

**The normalization heisenbug in the equality path.** A user can't log in, a dedup silently keeps two "identical" records, a cache never hits — because one code path normalizes and another doesn't, so canonically-equal strings compare unequal. It's a heisenbug because the moment you print both strings to investigate, your terminal or editor may normalize them on the way to the screen and they look *identical*, hiding the exact difference you're chasing. **How you corner it:** never trust the rendered strings — enumerate both in `U+` notation in a REPL, where U+00E9 vs `U+0065 U+0301` is impossible to miss. Then find the one boundary that failed to normalize and move normalization to where *all* paths pass through it, per [L06](./lessons/L06-normalization-nfc-nfd.md). The bug is never "normalize harder"; it's "normalize consistently, at one place."

**The Turkish-i class of locale bugs.** Authentication or uniqueness checks that work everywhere except one locale, because a locale-sensitive case operation mapped a character differently — the Turkish dotless-i is the archetype, where `I`.toLowerCase() is not `i` under a Turkish locale. It's prod-only-in-one-region and nearly impossible to reproduce if your dev machine's locale differs from the server's. **How you corner it:** when a string bug correlates with *geography or server locale*, suspect a locale-less or wrong-locale casing/collation call in the path. Reproduce by forcing the locale, then move every identity comparison to locale-independent case folding, never locale-sensitive lowercasing, per [L07](./lessons/L07-case-folding-and-collation.md).

**The invisible-character parser break.** A file parses fine locally and fails in the pipeline — or vice versa — because of a character with zero visible width: a UTF-8 BOM at offset zero, a zero-width space pasted from a rich-text source, a stray ZWJ, a non-breaking space where a regular space was expected. The nightmare is that the character is invisible in *every* editor, so diffs, code review, and screenshots all show two identical-looking strings. **How you corner it:** the instant a bug is "these two look the same but behave differently," you stop looking and dump the bytes. The invisible character is loud in hex (`ef bb bf`, `e2 80 8b`, `c2 a0`) and silent everywhere else. This is the purest example of why the byte dump is always the first move.

## False trails

- **"The database is corrupting my data."** Usually the database is storing your bytes faithfully and the *connection charset* is decoding them wrong on the way out — or worse, the column type silently truncated a four-byte character. The data at rest is often fine; the retrieval declaration lied. Dump the stored bytes directly before you blame storage.

- **"The font is broken / this character doesn't exist."** A tofu box (□) or missing glyph looks like corruption but often means the bytes and code point are *perfectly correct* — the font just has no glyph for that code point. This is a rendering gap, not an encoding bug, and no amount of transcoding fixes it. Check whether the code point is right *before* you touch the encoding pipeline.

- **"Just set everything to UTF-8 and it'll be fixed."** Toggling config to UTF-8 *after* corruption has occurred often makes it worse — it can double-encode already-mojibaked text or lock in replacement damage. Encoding config prevents *future* corruption; it does not repair *past* corruption. Those are two different jobs and conflating them is the most common way a text incident gets worse during the fix.

- **"It's fine, it works on my machine."** The most reliable false negative in the domain. Your machine's OS locale, terminal encoding, and default charset differ from production's, so the exact same code takes a different decode path. "Works locally" is nearly meaningless for text bugs; only "works with identical locale and charset config" counts.

- **"The length looks right to me."** A human eye counts graphemes; the code counts code units or code points; the two agree for ASCII and diverge exactly on the characters in the bug report. Trusting your visual character count over the four-ruler enumeration sends you looking for a phantom off-by-one in logic that is actually measuring correctly for the wrong unit.

## When to stop debugging

Text corruption has a brutal asymmetry: **if replacement characters (U+FFFD) are already in your stored data, the information is gone, and no amount of root-causing recovers it.** The instant triage shows lossy damage, the job changes from "recover" to "stop the bleeding and prevent recurrence" — because every minute the broken pipeline keeps running, more good bytes turn into `�`. That's a stabilize-first situation: cut off the corrupting write path (pause the import, roll back the deploy that changed a charset, fail closed) before you spend another minute on forensics. The corruption rate, not the elegance of the root cause, sets your clock.

The mitigate-first judgment call: if a charset or normalization change shipped and text is actively corrupting on write, **roll back first, root-cause second.** A rollback stops new damage and buys you a calm window to do the byte-level forensics properly, whereas debugging live means the evidence pool is growing more polluted by the second. The staff move is recognizing that ongoing corruption is a data-loss event, and data-loss events are stabilized before they're understood.

But stabilize *without destroying evidence* — text bugs are uniquely easy to erase while "fixing." Before you re-run an import, migrate a column, or bulk-transcode a table, **snapshot the raw bytes of the affected data first.** The corrupted bytes are your only fingerprint of what the wrong decode was; a well-meaning repair that overwrites them in place leaves you unable to prove reversibility or to unwind a double-encoding, because you've destroyed the very layers you needed to count. Preserve the raw bytes, reproduce the exact garbage in a sandbox from those bytes, prove the repair round-trips losslessly on the sample — *then* apply it to production. The order is: stop the bleeding, snapshot the wound, reproduce in the lab, prove the fix reverses cleanly, apply. Skipping the snapshot to save five minutes is how a recoverable mojibake bug becomes permanent data loss.

## See also

- [Tools](./tools.md) — the instrument panel this playbook runs on.
- [Concepts](./concepts.md) — the ten-rung ladder every failure mode here maps back to.
- [L09 — Mojibake and BOM Forensics](./lessons/L09-mojibake-and-bom-forensics.md) — the byte-signature forensics at the heart of the triage sequence.
- [L05 — Grapheme Clusters](./lessons/L05-grapheme-clusters.md) — the four-ruler thinking behind every length and truncation bug.
- [Debugging](../debugging/_index.md) — the general systematic-debugging discipline this specializes.
- [Input Validation & Output Encoding](../input-validation-output-encoding/_index.md) — where ill-formed and adversarial strings become a security problem.
- [Regex](../regex/_index.md) — where Unicode-awareness (or its absence) quietly breaks pattern matching.
