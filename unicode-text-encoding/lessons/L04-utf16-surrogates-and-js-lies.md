# UTF-16, Surrogates, and JS Lies
> UTF-16 papers over its fixed-width past with surrogate pairs — and every language that adopted it early (JavaScript, Java, C#) now reports code units where you expect characters.

**Tier:** 4/10 - Surrogate Territory | **Lesson handle:** `utf16-surrogates-and-js-lies`

## Intuition

Imagine a hotel that opened with exactly 65,536 rooms and printed room keys with four-digit hex numbers. For years, every guest got one key, one room. Simple. Then the hotel needed to house a million more guests — but the key-printing machine could not be replaced. It only prints four-hex-digit keys.

The solution: the hotel had, by luck and a little foresight, kept a block of 2,048 rooms permanently vacant — rooms D800 through DFFF. Nobody was ever allowed to check into those. So management invented a trick: a guest in the *annex* (the buildings beyond the original tower) gets **two** keys. The first key is always from the D800–DBFF block, the second always from the DC00–DFFF block. Neither key opens a real room by itself. Together, the pair of keys arithmetically encodes an annex room number.

Now here is the trap this lesson exists to teach you. The hotel's occupancy counter counts *keys issued*, not *guests*. A guest in the old tower counts as 1. A guest in the annex counts as 2. Every system that asks the hotel "how many guests?" and gets back the key count is being lied to — politely, consistently, and in a way that only shows up when annex guests arrive.

That hotel is UTF-16. The keys are 16-bit **code units**. The guests are **code points**. The annex is the supplementary planes (U+10000 and beyond) you met in Lesson 2. And JavaScript's `.length` is the occupancy counter that counts keys.

## What's actually happening

### UCS-2: the fixed-width dream that died

Early Unicode (late 1980s, early 1990s) believed 16 bits would be enough for every character humanity needed. This gave rise to **UCS-2**: every character is exactly one 16-bit value, 0x0000 through 0xFFFF. Fixed width. Indexing is O(1). Length is trivial. It was a beautiful design for the world as it was believed to be.

A generation of foundational platforms bet on it while the dream was still alive: Windows NT's native string type, Java's `char` and `String`, and JavaScript's string semantics (Netscape, 1995) all baked in "one character = one 16-bit unit."

Then the dream died. Unicode's scope grew — historic scripts, ideographs beyond the initial CJK set, and eventually emoji — and 65,536 slots were not enough. Unicode 2.0 (1996) formalized the escape hatch: the codespace grew to 17 planes ending at U+10FFFF, and **UTF-16** replaced UCS-2. UTF-16 is UCS-2 plus one amendment: code points beyond U+FFFF are represented as a **surrogate pair** — two 16-bit code units drawn from a reserved range that UCS-2 had never assigned to characters.

The platforms that had bet on UCS-2 could not change their string APIs without breaking the world. So they kept their APIs — which speak in 16-bit code units — and quietly reinterpreted the contents as UTF-16. That is the entire origin of the "JS lies" in this lesson's title: the APIs are honest about code units and silent about code points.

### The vocabulary that makes everything click

Get these three straight and the whole lesson is arithmetic:

| Term | What it is | In UTF-16 |
|---|---|---|
| **Code point** | The abstract Unicode number, U+0000..U+10FFFF (Lesson 2) | What you *mean* |
| **Code unit** | The minimal chunk of the encoding form | A 16-bit value |
| **Surrogate pair** | Two code units jointly encoding one supplementary code point | high surrogate + low surrogate |

A **Unicode scalar value** is any code point *except* the surrogates — that is, U+0000..U+D7FF and U+E000..U+10FFFF. Well-formed UTF-8, UTF-16, and UTF-32 encode sequences of scalar values only. Surrogate code points exist in the codespace, but they are not characters and never will be; they are encoding machinery for UTF-16 alone.

The reserved blocks:

- **High surrogates (also "lead"):** U+D800..U+DBFF — 1,024 values
- **Low surrogates (also "trail"):** U+DC00..U+DFFF — 1,024 values

1,024 × 1,024 = 1,048,576 pairs — exactly enough to address the 16 supplementary planes (16 × 65,536 = 1,048,576 code points, U+10000..U+10FFFF). That is not a coincidence; it is why the codespace *stops* at U+10FFFF. UTF-16 is the reason Unicode has 17 planes and not more — the constraint you learned as a fact in Lesson 2 is derived here.

### The surrogate pair algorithm, by hand

To encode a supplementary code point C (where C ≥ 0x10000) into UTF-16:

1. Compute `C' = C − 0x10000`. Because C ≤ 0x10FFFF, C' fits in exactly **20 bits** (0x00000..0xFFFFF).
2. Split C' into two 10-bit halves: the high 10 bits `H` and the low 10 bits `L`.
3. High surrogate = `0xD800 + H`. Low surrogate = `0xDC00 + L`.

Decoding reverses it: given high surrogate `hi` and low surrogate `lo`,

```
C = 0x10000 + ((hi − 0xD800) << 10) + (lo − 0xDC00)
```

**Worked example: U+1F600 (😀, GRINNING FACE).** Let's do every bit.

```
C        = 0x1F600
C − 0x10000 = 0xF600

0xF600 as 20 bits:
  0000 1111 0110 0000 0000

Split into two 10-bit halves:
  high 10 bits: 00 0011 1101   = 0x03D
  low  10 bits: 10 0000 0000   = 0x200

High surrogate: 0xD800 + 0x03D = 0xD83D
Low surrogate:  0xDC00 + 0x200 = 0xDE00
```

So 😀 in UTF-16 is the code unit sequence `D83D DE00`. In JavaScript source you can write it either way and they are the same string:

```js
'\u{1F600}' === '😀'   // true
```

As **bytes**, UTF-16 comes in two flavors: UTF-16BE writes each code unit big-endian (`D8 3D DE 00`), UTF-16LE little-endian (`3D D8 00 DE`). Byte order is a Lesson 9 problem (BOM forensics); inside a running program you deal in code units and endianness is invisible.

**Verify the decode direction** with the same numbers:

```
hi = 0xD83D → hi − 0xD800 = 0x3D
lo = 0xDE00 → lo − 0xDC00 = 0x200
C  = 0x10000 + (0x3D << 10) + 0x200
   = 0x10000 + 0xF400 + 0x200
   = 0x1F600 ✓
```

**Second example, less famous: U+1D54F (𝕏, MATHEMATICAL DOUBLE-STRUCK CAPITAL X).**

```
0x1D54F − 0x10000 = 0xD54F
0xD54F as 20 bits: 0000 1101 0101 0100 1111
  high 10: 00 0011 0101 = 0x035 → 0xD800 + 0x35  = 0xD835
  low  10: 01 0100 1111 = 0x14F → 0xDC00 + 0x14F = 0xDD4F
```

So 𝕏 is `𝕏`. Any mathematical alphanumeric symbol, any emoji, most modern CJK Extension ideographs, Gothic, cuneiform, Deseret — all of Plane 1 and beyond — costs two code units.

```mermaid
flowchart TD
    A["Code point C to encode"] --> B{"C ≤ 0xFFFF?"}
    B -- "yes (BMP)" --> C["Emit C as one 16-bit code unit\n(must not be in D800–DFFF)"]
    B -- "no (supplementary)" --> D["C' = C − 0x10000\n(20 bits)"]
    D --> E["hi = 0xD800 + top 10 bits of C'"]
    D --> F["lo = 0xDC00 + bottom 10 bits of C'"]
    E --> G["Emit hi, then lo"]
    F --> G
```

**One rule decides everything in UTF-16: BMP code points are one unit, everything else is a subtract-split-add surrogate pair.**

### Self-identification: UTF-16's weaker cousin of self-synchronization

UTF-8's lead/continuation bytes (Lesson 3) let you resynchronize from any byte. UTF-16 has a similar but weaker property at the *code unit* level: every code unit self-identifies its role.

- In `0xD800–0xDBFF`? It's a high surrogate — a pair starts here.
- In `0xDC00–0xDFFF`? It's a low surrogate — you're mid-pair; back up one unit.
- Anything else? A complete BMP character on its own.

So given a random offset into a valid UTF-16 code unit stream, you can find the nearest character boundary by inspecting at most one unit. This is why the surrogate ranges must stay forever unassigned: assign a real character to U+D800 and this property — plus the decodability of every existing UTF-16 stream — collapses. Note the property holds only at code-unit granularity; at raw *byte* granularity UTF-16 is not self-synchronizing (any byte can appear in either position), which is one more reason UTF-8 won the interchange war.

### Where the lies begin: JavaScript

JavaScript strings are, per the ECMAScript spec, sequences of 16-bit code units — not code points, not characters. Every legacy string API is honest about units and says nothing about what you probably meant:

```js
const s = '😀';

s.length          // 2      ← code units, not characters
s[0]              // '\uD83D'  a lone high surrogate masquerading as a "character"
s.charCodeAt(0)   // 0xD83D  ← the code unit
s.charCodeAt(1)   // 0xDE00
s.slice(0, 1)     // '\uD83D' ← you just cut a character in half
s.indexOf('\uDE00') // 1     ← substring search happily matches half a character
```

And the newer, surrogate-aware layer that ES6 (2015) and later added:

```js
s.codePointAt(0)          // 0x1F600  ← reads the full pair
[...s].length             // 1        ← spread uses the string iterator (code points)
for (const ch of s) { }   // iterates code points, 1 iteration
String.fromCodePoint(0x1F600)  // '😀'
/^.$/u.test(s)            // true — the /u flag makes . match a full code point
'\u{1F600}'               // code point escape syntax
```

The mental model: JavaScript has **two coexisting string APIs**. The 1995 layer (`length`, indexing, `charCodeAt`, `charAt`, `slice` positions, non-`u` regexes) speaks code units. The 2015+ layer (`codePointAt`, `String.fromCodePoint`, the string iterator, `\u{...}` escapes, `/u` and `/v` regex flags) speaks code points. Neither is wrong; they answer different questions. Bugs come from asking the 1995 layer a 2015 question.

The same split exists across the UTF-16 family: Java's `String.length()` counts `char`s (code units) while `codePointCount()` counts code points; C#'s `string.Length` counts `System.Char` units while `StringInfo` and runes see further. Windows' `wchar_t` APIs are UTF-16 throughout. If a platform's string type dates from the 1990s and its unit is 16 bits, assume UCS-2 heritage and audit accordingly.

> **Common misconception:** "`[...s].length` gives me the real character count." It gives you the **code point** count, which fixes the surrogate lie but not the next one up the ladder: `'é'` as U+0065 + U+0301 is 2 code points, and family emoji are 7+. Code points still are not user-perceived characters — that is grapheme clusters, Lesson 5. Each rung of byte/unit/point/grapheme fixes one lie and leaves the next intact.

### Lone surrogates and ill-formed strings

Here is where UTF-16-heritage languages get genuinely weird. Because JS/Java strings are defined as "any sequence of 16-bit code units," nothing stops a string from containing a high surrogate with no low surrogate after it (or vice versa). Such a **lone surrogate** corresponds to no scalar value; a string containing one is **ill-formed** as UTF-16 — it cannot be losslessly converted to any legitimate Unicode encoding.

You don't need exotic input to create one. The standard library hands them out:

```js
const s = '😀!';
const cut = s.slice(0, 1);   // '\uD83D' — lone high surrogate
s.charAt(1);                 // '\uDE00' — lone low surrogate
s.split('');                 // ['\uD83D', '\uDE00', '!'] — pair severed
'ab'.substring(0,1) + '😀'.charAt(1)  // arbitrary Frankenstein strings
```

Any position-based operation using code-unit indices — truncation to a max length, taking the "first character," chunking a string for storage or transmission — can sever a pair. The string still "works" inside JS. The damage surfaces at the **boundaries**, where the ill-formed string must become real bytes or interoperate with systems that demand well-formed Unicode:

- `new TextEncoder().encode('\uD83D')` → the bytes `EF BF BD`, i.e. U+FFFD REPLACEMENT CHARACTER. The encoder cannot emit UTF-8 for a non-scalar, so it substitutes. Your data is silently, irreversibly changed.
- `JSON.stringify('\uD83D')` → `'"\ud83d"'` — since the ES2019 well-formed-JSON.stringify change, lone surrogates are output as `\uXXXX` escape sequences rather than raw ill-formed text, precisely so the output stays valid UTF-8-encodable JSON.
- Send a lone surrogate to a database, a Rust or Python service, or any strict UTF-8 pipeline, and you get a replacement character, an exception, or a rejected request — depending on the receiver's mood.

ES2024 finally gave JS first-class tools for this:

```js
'\uD83D'.isWellFormed()    // false
'😀'.isWellFormed()        // true
'\uD83Dabc'.toWellFormed() // '�abc' — lone surrogates → U+FFFD, explicitly
```

`toWellFormed()` does the same substitution `TextEncoder` would do, but on purpose and visibly, at a point you choose.

Two boundary-adjacent facts worth knowing by name:

- **WTF-8** ("Wobbly Transformation Format", Simon Sapin's spec — yes, really) is a deliberate UTF-8 extension that *can* encode lone surrogates, used internally by systems that must round-trip arbitrary JS/Windows strings (e.g., serializing JS strings without loss). It is an internal format; emitting WTF-8 on the wire as "UTF-8" is a bug.
- **CESU-8** is a legacy mongrel you'll meet in old MySQL (`utf8mb3` adjacency) and some Java serialization: supplementary characters encoded as UTF-8-of-the-surrogate-pair — six bytes instead of four. If you ever see 😀 as `ED A0 BD ED B8 80` instead of `F0 9F 98 80`, something CESU-8-shaped happened.

```mermaid
flowchart TD
    A["16-bit code unit u at index i"] --> B{"u in D800–DBFF?"}
    B -- no --> C{"u in DC00–DFFF?"}
    C -- no --> D["BMP scalar — done, 1 unit"]
    C -- yes --> E["Lone LOW surrogate\n→ string is ill-formed"]
    B -- yes --> F{"unit at i+1 exists and\nis in DC00–DFFF?"}
    F -- yes --> G["Valid pair → decode:\n0x10000 + ((u−D800)<<10) + (next−DC00)"]
    F -- no --> H["Lone HIGH surrogate\n→ string is ill-formed"]
    E --> I["At boundaries: U+FFFD, escape,\nexception, or rejection"]
    H --> I
```

**Every code unit classifies itself in one comparison — and both lone-surrogate branches end in data damage at the nearest encoder.**

### Why UTF-16 persists anyway

If UTF-8 won (Lesson 3), why does this lesson exist? Because UTF-16 won *first*, indoors. Windows NT, Java, JavaScript, C#/.NET, Qt, and ICU all committed to 16-bit strings before UTF-8's dominance was clear, and API compatibility is forever. The result is today's standard architecture: **UTF-8 on the wire and on disk, UTF-16 in the memory of half the world's runtimes**, with transcoding at every boundary. You will spend your career at those boundaries. This lesson is the boundary survival kit.

## The workflow (copy this)

**Encoding a code point to UTF-16 by hand:**

1. Is C ≤ 0xFFFF? Emit it as one code unit; done. (If it's in D800–DFFF, stop — that's not a scalar value and cannot be encoded.)
2. Subtract 0x10000. Write the result as 20 bits (pad left with zeros).
3. Top 10 bits + 0xD800 → high surrogate. Bottom 10 bits + 0xDC00 → low surrogate.
4. Sanity checks: high must land in D800–DBFF, low in DC00–DFFF, and decoding back must reproduce C. If any check fails, redo the bit split — the off-by-one is always in the split.

**Reading a hex dump of UTF-16 code units:**

1. Any unit outside D800–DFFF: standalone BMP character.
2. D8xx–DBxx: expect the *next* unit to be DCxx–DFxx; decode the pair with `0x10000 + ((hi−0xD800)<<10) + (lo−0xDC00)`.
3. A low surrogate with no preceding high, or a high with no following low: flag it — the data is ill-formed; find out which string operation severed it.

**Auditing JavaScript (or Java/C#) code for surrogate safety:**

1. Grep for `.length`, `[i]` indexing, `charAt`, `charCodeAt`, `slice`/`substring`/`substr` with computed indices, and `split('')` on strings that can contain user text. Each is a code-unit operation; ask of each: "what happens when index i lands mid-pair?"
2. Replace character iteration with `for...of` or `[...s]`; replace `charCodeAt` with `codePointAt`; add `/u` to regexes that use `.`, ranges, or case-insensitivity on user text.
3. For truncation specifically: never cut at a raw code-unit index. Minimum fix: check `isWellFormed()` after the cut or back up one unit if you land on a low surrogate. Real fix: truncate on grapheme boundaries (Lesson 5).
4. At every serialization boundary (network, storage, IPC), decide the ill-formed policy explicitly: reject (`if (!s.isWellFormed()) throw`) or repair (`s = s.toWellFormed()`). Silent is the only wrong choice.

## Produce the artifact

Build **`surrogate-workbench.md`** plus a verification script — proof you can do surrogate arithmetic without a library, then confirm the library agrees.

1. **Hand-encode** these four code points to UTF-16 surrogate pairs, showing the 20-bit split for each (as in the 😀 worked example): U+10400 (𐐀 DESERET CAPITAL LONG I), U+1F3B8 (🎸), U+20BB7 (𠮷, a CJK Ext B ideograph), U+10FFFF (the last code point). Record every step in the markdown file.
2. **Hand-decode** these two pairs back to code points: `D801 DC37` and `DBFF DFFD`. Show the arithmetic.
3. **Verify with Node** (no dependencies):

```js
// verify.js — run: node verify.js
const cases = [0x10400, 0x1F3B8, 0x20BB7, 0x10FFFF];
for (const cp of cases) {
  const s = String.fromCodePoint(cp);
  console.log(
    'U+' + cp.toString(16).toUpperCase().padStart(4, '0'),
    'units:', [...s].map(c => c).length === 1 ? s.length : '?',
    'pair:', s.charCodeAt(0).toString(16), s.charCodeAt(1)?.toString(16),
    'roundtrip:', s.codePointAt(0) === cp
  );
}
// Lone surrogate damage demo:
const cut = '😀'.slice(0, 1);
console.log('cut is well-formed?', cut.isWellFormed());        // false
console.log('UTF-8 of cut:', new TextEncoder().encode(cut));   // EF BF BD
console.log('repaired:', cut.toWellFormed());                  // U+FFFD
```

4. In the workbench file, record one sentence per case comparing your hand result to the script output, and a closing paragraph explaining (from memory) why `'😀'.slice(0,1)` UTF-8-encodes to `EF BF BD`.

Done = all six hand computations match the script, and your closing paragraph correctly names the lone surrogate → non-scalar → U+FFFD substitution chain.

## Pitfalls

- **Validating "max 10 characters" with `.length`.** A user enters five emoji; your check sees 10 and passes, or sees 10 and truncates — severing a pair either way. Length limits in code units are meaningless to users and dangerous to data.
- **Truncating at a byte/unit budget without boundary checks.** `s.slice(0, 255)` for a database column is the classic lone-surrogate factory. Check the last unit; if it's in D800–DBFF, drop it.
- **Reversing a string with `s.split('').reverse().join('')`.** Reverses code units, turning every surrogate pair into a garbage low-high sequence. (And even code-point reversal breaks combining marks — Lesson 5.)
- **Regex without `/u`.** A non-`u` `.` matches one code unit, so `/^.$/.test('😀')` is false; character classes like `[😀-😆]` without `/u` are parsed as ranges over surrogate halves and match nonsense.
- **Assuming `codePointAt(i)` indexes by code point.** The *index* is still in code units; only the *return value* is a code point. `'😀x'.codePointAt(1)` returns 0xDE00 (the lone low surrogate), not 'x'. Iterate with `for...of` if you want point-wise traversal.
- **Confusing surrogate pairs (UTF-16 mechanics) with combining sequences (Unicode semantics).** Surrogates are an encoding artifact that normalization (Lesson 6) neither creates nor removes; é-as-two-code-points is a different phenomenon on a different layer.
- **Letting ill-formed strings cross a boundary silently.** Every `TextEncoder`/`Buffer`/serializer substitutes U+FFFD without telling you. Decide reject-or-repair explicitly at the edge.

## Terms used

- **UCS-2** — the obsolete fixed-width 16-bit encoding; UTF-16's ancestor, BMP-only.
- **UTF-16** — variable-width encoding form: 1 code unit for BMP scalars, 2 (a surrogate pair) for supplementary.
- **Code unit** — the atomic chunk of an encoding form; 16 bits in UTF-16, 8 in UTF-8.
- **High/low surrogate** — code points U+D800–DBFF / U+DC00–DFFF, reserved forever; meaningful only as a pair in UTF-16.
- **Surrogate pair** — high+low unit sequence encoding one supplementary code point via `0x10000 + ((hi−0xD800)<<10) + (lo−0xDC00)`.
- **Unicode scalar value** — any code point except surrogates; the only things well-formed encodings may encode.
- **Lone surrogate** — a surrogate code unit without its partner; makes a string ill-formed.
- **Ill-formed string** — a code-unit sequence that is not valid UTF-16; representable in JS/Java memory but not in interchange.
- **U+FFFD (REPLACEMENT CHARACTER)** — the substitute encoders/decoders emit for unencodable or undecodable input.
- **WTF-8 / CESU-8** — non-standard UTF-8 relatives that tolerate lone surrogates / encode supplementary characters as surrogate-pair-UTF-8; internal-use and legacy formats respectively.

## Going deeper

- **The Unicode Standard, Core Specification, Chapter 3 (Conformance)** — definitions D71–D91: code units, encoding forms, well-formedness, and the formal UTF-16 bit distribution table. The normative source for everything in this lesson.
- **Unicode FAQ: "UTF-8, UTF-16, UTF-32 & BOM"** (unicode.org) — the standard's own plain-language treatment of surrogate mechanics and the UCS-2 → UTF-16 transition.
- **ECMAScript Language Specification, "ECMAScript Language Types — The String Type"** — the sentence that defines JS strings as sequences of 16-bit unsigned integers with no well-formedness requirement; also the `String.prototype.isWellFormed` / `toWellFormed` entries (ES2024).
- **Joel Spolsky, "The Absolute Minimum Every Software Developer Absolutely, Positively Must Know About Unicode and Character Sets (No Excuses!)" (2003)** — the classic developer wake-up call; its "there is no such thing as plain text" thesis anchors this whole guide.
- **Mathias Bynens, "JavaScript has a Unicode problem" (2013)** — the definitive tour of JS's code-unit APIs, astral-plane failures, and the ES6 fixes; the practical companion to this lesson.
- **Simon Sapin, "The WTF-8 encoding"** — short spec explaining exactly why lossless serialization of potentially-ill-formed UTF-16 strings requires stepping outside standard UTF-8.

## Check yourself

1. From memory: encode U+1F4A9 to a UTF-16 surrogate pair, showing the subtract-split-add steps.
2. Why does Unicode's codespace end at exactly U+10FFFF, and what does that have to do with this lesson?
3. `'𝄞'.length` is 2 and `'𝄞'[0]` is not an error. What is `'𝄞'[0]`, why is it legal in JS, and what happens if you pass it to `TextEncoder`?
4. You see the code unit `0xDC37` at a random offset in a UTF-16 stream. What do you know immediately, and what do you do to find the character boundary?
5. Name the two JS API "layers" for strings and give two members of each.

<details><summary>Answers</summary>

1. 0x1F4A9 − 0x10000 = 0xF4A9 = `0000 1111 0100 1010 1001` (20 bits). High 10 bits `0000111101` = 0x3D → 0xD800 + 0x3D = **0xD83D**. Low 10 bits `0010101001` = 0xA9 → 0xDC00 + 0xA9 = **0xDCA9**. Pair: `D83D DCA9`.
2. Surrogate pairs can address exactly 1,024 × 1,024 = 1,048,576 supplementary code points — 16 planes beyond the BMP. Anything past U+10FFFF would be unreachable in UTF-16, so the codespace was capped there. UTF-16's mechanics define Unicode's size.
3. `'𝄞'[0]` is a lone high surrogate (`\uD834`) — legal because the ECMAScript spec defines strings as arbitrary 16-bit code unit sequences with no well-formedness requirement. `TextEncoder` cannot encode a non-scalar, so it emits U+FFFD's UTF-8 bytes `EF BF BD`, silently corrupting the data.
4. 0xDC37 is in DC00–DFFF, so it is a low surrogate: you are looking at the second unit of a pair (or at ill-formed data). Back up one unit; if the previous unit is in D800–DBFF, the pair starts there and you decode it; if not, the stream is ill-formed at this point.
5. The 1995 code-unit layer: `length`, `[i]`/`charAt`, `charCodeAt`, `slice`/`substring`, non-`u` regexes. The 2015+ code-point layer: `codePointAt`, `String.fromCodePoint`, the string iterator (`for...of`, spread), `\u{...}` escapes, `/u`//`/v` regex flags, and (ES2024) `isWellFormed`/`toWellFormed`.

</details>

## TL;DR

- UTF-16 is UCS-2's compatibility patch: BMP scalars are one 16-bit code unit; everything above U+FFFF is a **surrogate pair**.
- Encode: subtract 0x10000, split the 20 bits into two 10-bit halves, add 0xD800 (high) and 0xDC00 (low). 😀 U+1F600 → `D83D DE00`.
- Decode: `0x10000 + ((hi−0xD800)<<10) + (lo−0xDC00)`. Every code unit self-identifies its role by range in one comparison.
- 1,024 × 1,024 pairs = 1,048,576 supplementary code points — the arithmetic reason Unicode stops at U+10FFFF.
- JS, Java, and C# strings are code-unit sequences; `.length`, indexing, `slice`, and `charCodeAt` count/address units, so `'😀'.length === 2`.
- The code-point layer — `for...of`, spread, `codePointAt`, `String.fromCodePoint`, `/u` regexes — fixes the surrogate lie (but not the grapheme lie; that's Lesson 5).
- `slice`/`charAt`/`split('')` at unit indices can sever pairs, producing **lone surrogates** — legal in memory, ill-formed for interchange.
- At boundaries, lone surrogates become U+FFFD (`TextEncoder`), `\uXXXX` escapes (`JSON.stringify`), or errors — silently, unless you check `isWellFormed()` / repair with `toWellFormed()`.
- Never truncate, reverse, or measure user-visible text in code units.
- Architecture reality: UTF-8 on the wire, UTF-16 in legacy runtime memory — you live at the transcoding boundary.
