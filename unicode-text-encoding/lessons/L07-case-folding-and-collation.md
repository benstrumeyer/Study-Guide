# Case Folding and Collation
> Uppercasing, lowercasing, and alphabetical order are not math — they are locale-dependent editorial policies, and Unicode ships the machinery (case mapping, case folding, the UCA, CLDR tailorings) to encode those policies correctly.

**Tier:** 7/10 - Sorting & Case | **Lesson handle:** `case-folding-and-collation`

## Intuition

Imagine two phone books printed from the exact same list of names — one in Stockholm, one in Berlin. In the Swedish book, everyone named **Öberg** is near the *end*, because Swedish treats ö as a distinct letter that comes after z. In the German book, **Öberg** sits among the O's, because German treats ö as "o with decoration" (and the old German phone-book tradition went further, sorting ö as if it were spelled *oe*). Same bytes. Same names. Two correct orderings.

That is the whole lesson in one image: **alphabetical order is not a property of strings. It is a property of a reader.** The string `"Öberg"` doesn't know where it sorts, any more than the word "football" knows whether it means soccer. Sorting is an opinion, and locales are the people holding it.

Casing is the same kind of opinion wearing a different hat. You think "lowercase the letter I" is a fact — until a user in Istanbul runs your code, where lowercase `I` is `ı` (no dot) and lowercase of the *dotted* capital `İ` is `i`. Turkish has four distinct I-letters where English has two, and every "case-insensitive" comparison written with English assumptions quietly breaks there.

Once you accept that casing and ordering are *policies*, the engineering question becomes tractable: whose policy applies, at which layer, implemented by which Unicode mechanism? This lesson gives you the three mechanisms — **case mapping** (for display), **case folding** (for comparison), and **collation** (for ordering) — and drills the reflex of never confusing them.

## What's actually happening

### Three operations that look like one

English lets you conflate three genuinely different operations because for ASCII they happen to coincide:

| Operation | Question it answers | Unicode machinery | Locale-sensitive? |
|---|---|---|---|
| **Case mapping** | "How do I *display* this in upper/lower/title case?" | `UnicodeData.txt` simple mappings + `SpecialCasing.txt` | Yes (Turkish, Lithuanian, Greek contexts) |
| **Case folding** | "Are these two strings *the same*, ignoring case?" | `CaseFolding.txt` | Mostly no (deliberately — it's for stable comparison) |
| **Collation** | "Which of these strings comes *first*?" | UCA (UTS #10) + DUCET + CLDR tailorings | Emphatically yes |

For `"HELLO"` vs `"hello"`, all three roads lead to the same place, which is why most programmers never learn they are different roads. Outside ASCII they diverge immediately.

### Case mapping: display casing, and why it's not a bijection

The mental model to destroy first: *"uppercase and lowercase are paired one-to-one, so `lower(upper(x)) == x`."* False in at least four independent ways.

**1. Mapping can change the length of the string.** The German sharp s **ß** (U+00DF) has no single-character uppercase in traditional orthography, so its uppercase mapping is the two-letter sequence **SS**:

```
lower:  s t r a ß e            → 6 code points
upper:  S T R A S S E          → 7 code points
```

`"straße".toUpperCase()` in JavaScript returns `"STRASSE"`. Now lowercase that: you get `"strasse"`, not `"straße"`. Round trip broken. (Unicode does encode a capital sharp s, **ẞ** U+1E9E, and German orthography now permits it, but the default Unicode uppercase mapping of ß remains "SS" — stability rules forbid changing it.) Ligature compatibility characters do the same thing: **ﬁ** (U+FB01) uppercases to the two letters **FI**.

**2. Mapping can be context-sensitive.** Greek capital sigma **Σ** lowercases to **σ** normally but to final sigma **ς** at the end of a word: ΟΔΥΣΣΕΥΣ → οδυσσεύς — two different lowercase sigmas produced from identical capitals, chosen by position. These context rules live in `SpecialCasing.txt`, which is exactly why "just look up the lowercase in a table" is not a complete algorithm.

**3. Mapping can be locale-sensitive.** The star exhibit is Turkish and Azerbaijani, covered in its own section below.

**4. Case is not even total.** Most of the world's scripts — Chinese, Japanese, Korean, Arabic, Hebrew, Thai, Devanagari — are **unicameral**: they have no case at all. Case operations pass those characters through untouched, which means "uppercase the string" is a no-op for the majority of humanity's text and any logic that *depends* on casing changing something is already parochial.

### The Turkish dotless-i trap

English has one I-letter in two cases. Turkish has **two I-letters** in two cases each, and the pairing is what trips everyone:

| | Dotless family | Dotted family |
|---|---|---|
| **Uppercase** | I (U+0049) | İ (U+0130) |
| **Lowercase** | ı (U+0131) | i (U+0069) |

In Turkish, the dot is *phonemically meaningful* — `ı` and `i` are different vowels — so the dot must survive case changes. Uppercasing `i` yields `İ`, and lowercasing `I` yields `ı`.

Now watch a "harmless" English-brained check explode under a Turkish locale:

```java
// Java: toUpperCase() with NO locale argument uses the JVM's DEFAULT locale.
if (command.toUpperCase().equals("EXIT")) { ... }
// Default locale = tr_TR, command = "exit"
// → "exit".toUpperCase() == "EXİT"  (dotted capital İ!)
// → equals("EXIT") is FALSE. The command is never recognized.
```

The mirror-image bug: `"MAIL".toLowerCase()` under a Turkish locale yields `"maıl"` — dotless — which fails a comparison against `"mail"`. This is a real, recurring bug *class*, not a curiosity: keyword checks, protocol-token comparisons, file-extension checks (`name.toLowerCase().endsWith(".jpg")`), and security checks (`role.toUpperCase().equals("ADMIN")`) have all fallen to it in production software, because Java's and .NET's no-argument case methods are locale-sensitive *by default*. The fix is never "detect Turkish" — it's **stop using display casing for comparison at all** (use folding, below), or when you truly need locale-independent mapping of machine tokens, say so explicitly: `toUpperCase(Locale.ROOT)` in Java, `ToUpperInvariant()` in .NET.

One more wrinkle so you recognize it in hex dumps: outside Turkish locales, **İ** (U+0130) lowercases to the two-code-point sequence `i` + U+0307 (combining dot above) — a length-changing, non-obvious result straight out of `SpecialCasing.txt` — because a generic consumer must not silently destroy the dot distinction.

> **Common misconception:** "Case-insensitive comparison means calling `toLowerCase()` on both sides and comparing." No — `toLowerCase()` is a *display* operation: it can be locale-sensitive (Turkish), context-sensitive (Greek sigma), and it doesn't commute with itself across scripts. Two strings can be caselessly equal while their lowercase forms differ, and vice versa. The comparison operation is **case folding**, a separate algorithm published in a separate data file precisely because mapping is the wrong tool.

### Case folding: casing built for comparison

**Case folding** answers one question: *do these strings match, ignoring case?* It is defined in `CaseFolding.txt` and engineered with different priorities than mapping:

- **It is deliberately locale-independent** (with the Turkish variants isolated behind explicit optional `T` entries, off by default), because a caseless *match* must give the same answer on every machine. An identifier table that matches differently in Istanbul than in London is a security hole, not a feature.
- **It is idempotent and order-erasing, not pretty.** Folded output is a canonical *comparison key*, mostly lowercase-shaped, and is never meant to be shown to users. Both σ and final ς fold to σ. Cherokee is a famous surprise: its folded forms come out as *uppercase* Cherokee letters (mapping direction chosen for stability when the lowercase letters were added later) — a loud reminder that folding output is a key, not a rendering.
- **Full vs simple folding:** *full* folding may grow the string — ß folds to `ss`, ﬁ folds to `fi` — while *simple* folding maps one code point to one code point (ß simple-folds to itself) for implementations that can't change string length. Full folding is the correct default; simple folding is a compromise, and mixing the two across systems yields strings that match on one side and not the other.

Folding alone still isn't the whole equality story: `é` as one code point and `e` + combining accent fold to *different* sequences. Real caseless matching per the Unicode Standard is **normalize + fold** (and for identifiers, the standard defines the derived operation **NFKC_Casefold**, used for example in IDNA-style identifier comparison — it folds case, applies NFKC, and strips default-ignorable characters). This is the bridge to Lesson 6: normalization handles the accent-composition axis, folding handles the case axis, and robust equality needs both.

```mermaid
flowchart TD
    A[I need to process case] --> B{What for?}
    B -->|Show text to a user| C[Case MAPPING<br/>upper/lower/titlecase]
    C --> C1{Whose text?}
    C1 -->|User-language content| C2[Locale-aware mapping<br/>toLocaleUpperCase, ICU with locale]
    C1 -->|Machine tokens: HTTP headers,<br/>keywords, file extensions| C3[Root/invariant locale mapping<br/>Locale.ROOT / ToUpperInvariant]
    B -->|Test two strings for equality| D[Case FOLDING<br/>never toLowerCase]
    D --> D1[Normalize NFC/NFD + full case fold<br/>identifiers: NFKC_Casefold]
    B -->|Put strings in order| E[COLLATION<br/>UCA + locale tailoring<br/>Intl.Collator / ICU / DB collation]
```

**The one decision that prevents this whole bug class: displaying → map, comparing → fold, ordering → collate — and never substitute one for another.**

### Collation: the Unicode Collation Algorithm

Now ordering. The naive sort — compare code points numerically — is what `strcmp`, `sort()` on strings, and `ORDER BY` under a `C`/binary collation all do. It is fast, stable, deterministic... and linguistically absurd the moment you leave lowercase ASCII:

- `"Zebra" < "apple"` — because `Z` is 0x5A and `a` is 0x61; *all* uppercase sorts before *all* lowercase.
- `"côte"` lands after `"cz..."` — accented Latin letters live above U+00C0, past the entire ASCII block.
- `"item10" < "item2"` — lexicographic digits, the screenshot-of-shame in every file browser.

The **Unicode Collation Algorithm** (UCA, UTS #10) replaces "compare the numbers" with "compare what a human reader considers significant, in order of significance." The key idea is **multi-level weights**. Each character (really, each collation element) carries several weights:

- **Primary (L1):** the base letter identity. `a` vs `b`. Differences here dominate everything.
- **Secondary (L2):** accents/diacritics. `e` vs `é`. Only consulted if all primaries tie.
- **Tertiary (L3):** case (and some variant distinctions). `e` vs `E`. Only consulted if L1 and L2 tie.
- (Higher levels exist for punctuation-sensitive and tie-breaking-by-code-point behavior.)

The algorithm: normalize the string (NFD), map it through the weight table to a sequence of collation elements, then concatenate *all* the L1 weights, a separator, all the L2 weights, a separator, all the L3 weights — producing a **sort key**, a byte string with the property that plain binary comparison of sort keys equals correct linguistic comparison of the originals. That's the trick that makes UCA practical: you pay the linguistic analysis once per string, then databases and sort routines compare flat bytes as usual.

```mermaid
flowchart LR
    S["'côte'"] --> N[Normalize to NFD<br/>c o ◌̂ t e]
    N --> M[Map to collation elements<br/>via DUCET + tailoring]
    M --> W["Weights per element<br/>L1: c o t e<br/>L2: minus circumflex on o<br/>L3: all lowercase"]
    W --> K["Sort key bytes:<br/>[all L1] 00 [all L2] 00 [all L3]"]
    K --> C[Binary memcmp between sort keys<br/>= correct linguistic order]
```

**A sort key front-loads every base letter before any accent before any case bit — so 'a' vs 'b' always outranks 'e' vs 'é', which always outranks 'e' vs 'E'.**

Worked consequence, using the canonical UCA demo set `cote, coté, côte, côté`:

- **Binary/code-point order:** `cote, coté, côte, côté` — but only by luck of where é and ô sit numerically, and it collapses the moment forms are decomposed.
- **UCA default (and English):** `cote, coté, côte, côté` — all four share primaries `c-o-t-e`, so the decision drops to level 2, comparing accents left-to-right: no-accent < accent-on-last < accent-on-o.
- **French tailoring (backward secondary):** `cote, côte, coté, côté` — traditional French dictionaries compare accents from the *end* of the word backward, so the accent on the final é outweighs the accent on the earlier ô. Same algorithm, one tailoring switch, different (and locally correct) order.

The default weight table is the **DUCET** (Default Unicode Collation Element Table) — a reasonable planet-wide compromise. But no single table can be right everywhere, because languages *disagree about the alphabet itself*:

| Locale opinion | What it does | Example consequence |
|---|---|---|
| Swedish (sv) | ä, ö are distinct letters *after* z | `Öberg` sorts after `Zorn` |
| German dictionary (de) | ä, ö, ü are a/o/u with a secondary accent difference | `Öberg` sorts among the O's |
| German phonebook (de, `co=phonebk`) | ä = ae, ö = oe, ü = ue at the primary level | `Öberg` interleaves with `Oe...` names |
| Danish/Norwegian (da/no) | å after z; historically `aa` treated as å | `Aarhus` can sort at the *end* |
| Slovak/Czech tradition | digraph `ch` is its own letter after h | `chlieb` sorts after `hora` |
| Spanish (traditional, pre-1994) | `ch`, `ll` were separate letters | `chico` after `cordero` (modern Spanish dropped this) |

These per-locale rule packs are **CLDR tailorings** — the Common Locale Data Repository maintains them, ICU implements them, and virtually everything you touch (browsers via `Intl.Collator`, Android, iOS/macOS, Java, PostgreSQL's ICU collations) consumes them from that one lineage. A tailoring is a *diff against DUCET*: "move ö after z at the primary level," not a whole new table.

Practical collation knobs you will actually set (names from JS `Intl.Collator`; ICU has equivalents):

- **`sensitivity`** — which weight levels count for *equality*: `"base"` (é = e = E), `"accent"` (é ≠ e, e = E), `"case"` (é = e, e ≠ E), `"variant"` (all differ). This is how you get accent-insensitive search without butchering the data.
- **`numeric: true`** — compares digit runs by numeric value: `item2 < item10`. The single cheapest UX upgrade in this lesson.
- **`caseFirst`** — whether uppercase or lowercase wins ties (some locales/conventions want `"upper"` first).
- **`usage: "search"`** — tailors the comparator for filtering/matching rather than total ordering.

### Where collation bites infrastructure

Two facts about collation make it an *operational* concern, not just a UX one:

1. **Collation order is versioned data, not math.** CLDR and the DUCET evolve; ICU releases change orderings; glibc's locale data changed substantially in glibc 2.28. Any on-disk structure built in sorted order — most famously **PostgreSQL B-tree indexes over text columns** — silently depends on the collation library's exact version. Upgrade the OS under the database and an index built with the old ordering is now *wrong* per the new comparator: lookups miss rows that exist, unique constraints admit duplicates. This is why Postgres tracks collation versions and warns on mismatch, and why "reindex after a glibc/ICU upgrade" is standard operating procedure. If you need an ordering that never shifts under your feet — protocol canonical forms, signature inputs, sorted keys in a KV store — use **binary code-point order on purpose** and keep human collation strictly at the presentation layer.
2. **Sort keys don't travel.** A UCA sort key is only comparable against sort keys from the same table, tailoring, and version. Persist them as a cache if you like, but treat them like any derived index: rebuildable, never exchanged between systems as if they were the string.

## The workflow (copy this)

When text needs casing or ordering, walk this checklist:

1. **Classify the operation.** Displaying? → case mapping. Testing equality/membership? → case folding. Ordering/searching a list for a human? → collation. Producing a canonical byte order for machines? → binary code-point order, explicitly and documented.
2. **For display casing, pick the locale deliberately.** User-language content: locale-aware API with the *user's* locale (`str.toLocaleUpperCase(userLocale)`, ICU with locale). Machine tokens (headers, enum names, extensions): invariant/root locale (`Locale.ROOT`, `ToUpperInvariant`). Grep your codebase for bare `toUpperCase()`/`toLowerCase()` in comparisons — in Java/.NET each one is a latent Turkish bug.
3. **For caseless equality, normalize then full-case-fold both sides** — never compare `lower(a) == lower(b)`. For identifiers/usernames, use NFKC_Casefold semantics and do it **once at the boundary** (registration/ingest), storing the folded key alongside the display form — the same "normalize at the edges" placement rule as Lesson 6.
4. **For user-facing sort/search, use a real collator with an explicit locale** — `new Intl.Collator(locale, {numeric: true, sensitivity: ...})` in JS, ICU elsewhere, `ICU` collations in Postgres. Turn on `numeric` for anything with trailing numbers. Never `array.sort()` on raw strings for a UI.
5. **For databases, choose collation per column with intent** and record the decision: linguistic ICU collation for human-sorted columns, `C`/binary for join keys and canonical identifiers. Put "REINDEX text indexes" in the runbook for any libc/ICU upgrade.
6. **Test with the four horsemen:** a Turkish `i` case, a `ß` string, an accented set like `cote/côte/coté/côté`, and a numbered list (`item2`/`item10`). If those four behave, you've exercised mapping, folding, tailoring, and numeric collation.

## Produce the artifact

Build `casefile.mjs` (Node 18+ — `Intl.Collator` and `toLocaleLowerCase` are built in) that prints a **casing-and-collation evidence table**:

1. **Turkish trap, demonstrated:** print code points (via `codePointAt`, in `U+XXXX` form) for `"MAIL".toLowerCase()`, `"MAIL".toLocaleLowerCase("tr")`, `"quit".toUpperCase()`, `"quit".toLocaleUpperCase("tr")`. Show the boolean `"MAIL".toLocaleLowerCase("tr") === "mail"` (expect `false`) and identify the culprit code point (U+0131).
2. **Round-trip failure:** show `"straße".toUpperCase()` then `.toLowerCase()` and print whether the round trip returned the original (expect `false`). Bonus: show `"İ".toLowerCase()` yields two code points (U+0069 U+0307).
3. **Fold vs map:** implement `caselessEq(a, b)` as `a.normalize("NFC")` vs `b.normalize("NFC")` compared with `localeCompare(..., undefined, {sensitivity: "accent"})` (JS's practical stand-in for case-folded comparison), and show a pair where `caselessEq` is true but `toLowerCase()` equality is false.
4. **One list, three phone books:** sort `["Zorn", "apple", "Öberg", "Ostrow", "item10", "item2", "cote", "côte", "coté", "côté"]` four ways — default `.sort()`, `Intl.Collator("en", {numeric:true})`, `Intl.Collator("sv")`, `Intl.Collator("de")` — and print the four orderings side by side, flagging every row where they disagree.

Run it, paste the output into a comment block at the bottom of the file, and write one sentence per section explaining *which mechanism* produced the difference. That annotated file is the rung artifact: proof you can predict, not just observe, locale-dependent text behavior.

## Pitfalls

- **`toLowerCase()` as a comparison tool.** The root sin. It's display casing; under a Turkish default locale in Java/.NET your keyword/role/extension checks fail or, worse, pass when they shouldn't. Compare with folding; case-map only to render.
- **Assuming case round-trips.** ß→SS→ss, İ→i+U+0307, ﬁ→FI: length changes and information loss are normal. Never use `upper(x)` as a reversible canonical form, and never assume `len(upper(x)) == len(x)` when sizing buffers.
- **Folding without normalizing.** Case folding doesn't unify `é` with `e`+combining accent. Caseless equality is *normalize + fold*, or you've only fixed half the bug.
- **Sorting a UI with raw `sort()`/`strcmp`.** Users see `Zebra` before `apple` and `item10` before `item2` and file a bug titled "sorting is broken," because for them it is.
- **One global collation for everything.** Join keys and unique constraints want stable binary order; the customer-list screen wants the *viewer's* locale. Forcing either to use the other's ordering produces subtle wrongness in both directions.
- **Forgetting collation is versioned.** Text indexes built under one glibc/ICU version are corrupt-by-definition under another's ordering. Track collation versions; reindex on upgrade; keep durable canonical orderings on binary comparison.
- **Testing only in English.** Every bug in this lesson is invisible on an en-US developer machine. If your CI never runs a Turkish-locale case test or a Swedish sort assertion, you have no evidence, only habit.

## Terms used

- **Case mapping** — transforming text to upper/lower/title case for *display*; locale- and context-sensitive (`SpecialCasing.txt`).
- **Case folding** — locale-independent transformation producing a comparison key for caseless *matching* (`CaseFolding.txt`).
- **Full vs simple folding** — full folding may change string length (ß→ss); simple folding is 1:1 code point mapping.
- **NFKC_Casefold** — Unicode-defined combo (NFKC + case fold + drop default-ignorables) for identifier comparison.
- **Unicameral script** — a script with no case distinction (Chinese, Arabic, Hebrew, Thai, ...).
- **Collation** — determining the relative order of strings.
- **UCA** — Unicode Collation Algorithm (UTS #10): multi-level weights → sort keys → binary comparison.
- **Primary/secondary/tertiary weights** — base letter / accent / case significance levels in UCA.
- **Sort key** — derived byte string whose binary order equals the collated order; version- and tailoring-specific.
- **DUCET** — Default Unicode Collation Element Table, the UCA's baseline weight table.
- **Tailoring** — a locale's set of modifications to the default ordering (e.g., Swedish ö after z).
- **CLDR** — Common Locale Data Repository; where tailorings and locale data live, implemented by ICU.
- **Dotless i (ı) / dotted capital İ** — the Turkish/Azerbaijani letters that make I↔i case pairing locale-dependent.

## Going deeper

- **UTS #10, "Unicode Collation Algorithm"** — the collation spec itself; its introduction (with the `cote/côte` example set and the multi-level comparison table) is unusually readable.
- **The Unicode Standard, Default Case Algorithms chapter (Chapter 3) + `SpecialCasing.txt` and `CaseFolding.txt`** in the Unicode Character Database — the ground truth for every mapping claim in this lesson.
- **UTS #35 (LDML) and the CLDR project** — how tailorings are expressed and where locale collation data actually comes from.
- **ICU User Guide, "Collation" section** — the implementer's view: strength levels, sort keys, customization syntax.
- **Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets"** — the guide-wide canon; this lesson is the "there ain't no such thing as plain text" argument applied to *ordering and casing*.
- **PostgreSQL documentation, "Collation Support"** — the clearest operational writeup of libc vs ICU collations, collation versioning, and why indexes need rebuilding after locale-library upgrades.
- **MDN: `Intl.Collator`, `String.prototype.localeCompare`, `toLocaleLowerCase`** — the JS surface you'll actually call.

## Check yourself

1. Why is `a.toLowerCase() == b.toLowerCase()` the wrong way to do case-insensitive comparison? Name two distinct failure modes.
2. A Java service deployed in Istanbul stops recognizing the command `"exit"` after someone calls `command.toUpperCase().equals("EXIT")`. Walk through exactly which code points appear and why the check fails.
3. In the UCA, why does `"côte"` sort before `"coté"` under default settings but *after* it under French tailoring?
4. Your Postgres text indexes passed every test, then the ops team upgraded the base OS image and unique constraints started admitting duplicates. What happened, and what's the fix?
5. When *should* you sort with plain binary code-point order instead of a collator?

<details><summary>Answers</summary>

1. First, lowercase mapping is locale-sensitive: under a Turkish locale, `"MAIL".toLowerCase()` is `"maıl"` (dotless ı), so the same call gives different answers on different machines. Second, mapping doesn't unify everything folding does — context-sensitive results (Greek final sigma) and length-changing mappings (ß) mean caselessly-equal strings can lowercase to different sequences. The correct operation is normalization plus full case folding, which is locale-independent and designed for matching.
2. Under the default `tr_TR` locale, `toUpperCase()` uses Turkish rules: `e→E`, `x→X`, `i→İ` (U+0130, dotted capital), `t→T`. The result is `"EXİT"`, which contains U+0130 where the literal `"EXIT"` has U+0049, so `equals` returns false. Fix: `toUpperCase(Locale.ROOT)` for machine tokens, or better, compare with a caseless/folded comparison instead of display casing.
3. All four strings share the primary weights c-o-t-e, so comparison falls to the secondary (accent) level. Default UCA compares secondary weights left to right, and the first difference decides: at the second letter, `coté` has a plain `o` while `côte` has an accented `ô`, and plain sorts before accented — so `coté` < `côte`, giving the default order `cote, coté, côte, côté`. French tailoring compares secondary weights from the *end* of the string backward, so the first difference seen is at the last letter, where `coté`'s accented `é` loses to `côte`'s plain `e` — giving `cote, côte, coté, côté`.
4. The OS upgrade brought a new version of the collation library (glibc locale data or ICU), which changed the comparison order for some strings. B-tree indexes are physically laid out in the *old* order, so under the new comparator they are inconsistent: lookups descend the tree to the wrong place, missing existing entries — which lets "duplicate" keys slip past unique constraints. Fix: `REINDEX` all affected text indexes (and going forward, track collation versions and reindex as part of any libc/ICU upgrade, or pin canonical/key columns to the `C` collation).
5. When the ordering is consumed by machines and must be stable forever across platforms and library versions: canonical serialization (e.g., sorted JSON keys for signing), protocol-defined orderings, internal join/index keys, deterministic test fixtures. Binary order is linguistically meaningless but eternally reproducible; collated order is humane but versioned. Use each where its consumer lives.

</details>

## TL;DR

- Casing and alphabetical order are **locale policies**, not string properties — same bytes, different correct answers per reader.
- Three distinct operations: **case mapping** (display), **case folding** (comparison), **collation** (ordering). Never substitute one for another.
- Case mapping isn't a bijection: ß→SS changes length, Σ→σ/ς depends on position, most scripts have no case at all — so `lower(upper(x)) == x` is false in general.
- The **Turkish dotless i**: tr/az locales pair I↔ı and İ↔i; bare `toUpperCase()`/`toLowerCase()` in Java/.NET use the default locale, so `"exit"→"EXİT"` breaks token checks. Use `Locale.ROOT`/invariant for machine tokens.
- Caseless equality = **normalize + full case fold** (identifiers: NFKC_Casefold), applied once at the system boundary.
- The **UCA** sorts by layered weights — primary (letter) > secondary (accent) > tertiary (case) — flattened into binary-comparable **sort keys**.
- **CLDR tailorings** encode locale disagreements: Swedish ö after z, German phonebook ö=oe, French backward accents, Slovak ch as a letter.
- Use `Intl.Collator`/ICU with an explicit locale for UI sorting; turn on `numeric: true` so `item2 < item10`.
- Collation is **versioned data**: glibc/ICU upgrades reorder strings — reindex database text indexes, and keep forever-stable orderings on binary comparison.
- Test with the four horsemen: Turkish i, ß, `cote/côte/coté/côté`, and `item2`/`item10`.
