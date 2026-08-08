# Regex Cheatsheet

## The one screen

```pcre
# ---- character classes ----
.            any char except \n (unless /s)      \d \w \s      digit / word / whitespace
\D \W \S     negated versions                    [abc] [^abc]  set / negated set
[a-z0-9_]    range inside a set                  [\d\s]        classes combine inside [ ]
[[:alpha:]]  POSIX class (POSIX/PCRE, not JS)

# ---- quantifiers: greedy by default, add ? to make lazy ----
*  +  ?      0+, 1+, 0-1            {n} {n,} {n,m}     exact / at-least / range
.*x          greedy — grabs to the LAST x         .*?x   lazy — stops at the FIRST x
a{2,4}?      lazy range                            *+ ++ ?+   possessive (PCRE) — no backtrack

# ---- anchors & boundaries ----
^  $         start / end of string (or line, with /m)     \A \z   absolute start/end (PCRE, no /m effect)
\b  \B       word boundary / non-boundary

# ---- groups ----
(abc)        capturing group           (?:abc)     non-capturing
(?<name>abc) named capture             \1  \k<name>   backreference

# ---- alternation ----
cat|dog      first match wins, left to right — order matters

# ---- lookaround (zero-width, no backtrack into it) ----
(?=abc)      lookahead — must be followed by     (?!abc)   negative lookahead
(?<=abc)     lookbehind — must be preceded by    (?<!abc)  negative lookbehind

# ---- flags ----
/i /m /s /x /g            case-insensitive, multiline ^$, dotall, extended(whitespace+comments), global(JS)

# ---- practical patterns ----
^\s+|\s+$                          # trim (or use .strip()/.trim() — don't reinvent this)
(?<!\\),                           # split on commas NOT preceded by a backslash
^\d{3}-\d{2}-\d{4}$                # validate a structured string (SSN-shaped)
"(?:[^"\\]|\\.)*"                  # a quoted string, escapes allowed, no catastrophic blowup

# ---- catastrophic backtracking: nested quantifiers over overlapping chars ----
(a+)+b       against "aaaaaaaaaaaaaaaaaaaaaaaaaaaa!"   # exponential — hangs the process
# fix: atomic group (?>a+) or possessive a++, or rewrite to avoid the nested repetition
```

**Three answers that separate senior from junior:** greedy vs lazy is not "which one is more correct" — it's "which one matches the actual data shape," and reaching for `.*?` reflexively often just hides a bug; lookaround is zero-width and doesn't backtrack the way a normal group does, so it's the right tool for "assert but don't consume"; and catastrophic backtracking comes from **nested quantifiers with overlapping alternatives** (`(a+)+`, `(a|a)*`, `(a*)*`) — it's not a rare edge case, it's a specific shape you should recognize on sight before it takes down a service on attacker-controlled input.

---

*Full reference below.*

## Character classes

| Token | Matches | Notes |
|---|---|---|
| `.` | any char except `\n` | with `/s` (dotall), matches `\n` too |
| `\d` / `\D` | digit / non-digit | ASCII `[0-9]` in most engines by default |
| `\w` / `\W` | word char / non | `[A-Za-z0-9_]` |
| `\s` / `\S` | whitespace / non | space, tab, newline, etc. |
| `[abc]` | any of a, b, c | |
| `[^abc]` | none of a, b, c | `^` must be first char in the set |
| `[a-z]` | range | `-` is literal if first/last in the set |
| `[[:alpha:]]` | POSIX class | POSIX ERE / PCRE only — **not JS** |

## Quantifiers & greediness vs laziness

| Quantifier | Meaning |
|---|---|
| `*` | 0 or more |
| `+` | 1 or more |
| `?` | 0 or 1 |
| `{n}` | exactly n |
| `{n,}` | n or more |
| `{n,m}` | between n and m |

All of the above are **greedy** by default — they consume as much as possible, then backtrack if needed. Append `?` to make any of them **lazy** (match as little as possible, expand only if the rest of the pattern fails).

```pcre
<.+>     # greedy: matches "<a><b>" as ONE match, from first < to last >
<.+?>    # lazy: matches "<a>" and "<b>" separately
```

**Possessive quantifiers** (`*+ ++ ?+ {n,m}+`, PCRE only) match greedily and **never give back** — no backtracking into them at all. Use them (or an atomic group `(?>...)`) to cut off catastrophic backtracking, not to change what matches.

## Anchors and word boundaries

| Token | Meaning |
|---|---|
| `^` | start of string, or start of line with `/m` |
| `$` | end of string, or end of line with `/m` |
| `\A` | absolute start of string (PCRE; unaffected by `/m`) |
| `\z` | absolute end of string (PCRE; unaffected by `/m`) |
| `\Z` | end of string, or before trailing `\n` |
| `\b` | word boundary — transition between `\w` and non-`\w` |
| `\B` | not a word boundary |

`\b` is common source of confusion: it's zero-width, matches at the *edge*, not on a character. `\bcat\b` matches "cat" in "the cat sat" but not in "category".

## Groups

| Syntax | Kind | Notes |
|---|---|---|
| `(abc)` | capturing | numbered `\1`, `\2`, ... in match order (by opening paren) |
| `(?:abc)` | non-capturing | groups for quantifier/alternation scope without capturing |
| `(?<name>abc)` | named capture | reference with `\k<name>` (PCRE) or `\1` (still numbered too) |
| `(?>abc)` | atomic (PCRE) | once matched, never backtracked into |

```pcre
(\d{4})-(\d{2})-(\d{2})              # capture year, month, day
(?<year>\d{4})-(?<month>\d{2})       # named — clearer than \1 \2 downstream
(?:https?|ftp)://                    # group for alternation, discard the match
```

## Alternation

```pcre
cat|dog|bird       # matches any one — leftmost alternative that succeeds wins, not "longest"
gr(a|e)y           # scope alternation with a group, or the whole pattern applies
```

Order matters when alternatives overlap: `a|ab` against "ab" matches just `"a"`, because the engine takes the first alternative that succeeds and doesn't look further unless forced to backtrack.

## Backreferences

```pcre
(\w+)\s+\1         # repeated word: "the the"
(['"]).*?\1        # matching quote pairs, whichever quote opened
```

Backreferences refer to what a group **actually matched**, not the pattern — `(\w+)\1` requires the literal captured text to repeat.

## Lookahead and lookbehind

| Syntax | Kind | Notes |
|---|---|---|
| `(?=abc)` | positive lookahead | zero-width, doesn't consume |
| `(?!abc)` | negative lookahead | |
| `(?<=abc)` | positive lookbehind | PCRE/JS(modern)/Python; must be fixed-width in some engines |
| `(?<!abc)` | negative lookbehind | |

```pcre
\d+(?=px)          # digits, only if followed by "px" — "px" itself not captured
(?<!\$)\d+          # digits not preceded by "$"
(?=.*[A-Z])(?=.*\d).{8,}   # password rule: chained lookaheads, all must pass
```

Lookaround doesn't move the match position — you can chain several at the same spot to AND multiple conditions together.

## Flags

| Flag | Meaning | PCRE | JS | Python |
|---|---|---|---|---|
| case-insensitive | ignore case | `/i` | `i` | `re.I` |
| multiline `^$` | `^`/`$` match line boundaries | `/m` | `m` | `re.M` |
| dotall | `.` matches `\n` | `/s` | `s` | `re.S` |
| extended | ignore whitespace, allow `#` comments | `/x` | — (no native support) | `re.X` |
| global | find all matches, not just first | implicit (PCRE has no `/g`; use `preg_match_all`) | `g` | implicit (`re.findall`/`finditer`) |
| unicode | full Unicode `\d \w \p{...}` handling | `/u` (UTF mode) | `u` / `v` | Unicode by default in Python 3 |

## Flavour differences (PCRE baseline)

| Feature | PCRE | JavaScript | Python `re` | POSIX ERE |
|---|---|---|---|---|
| Lookbehind | yes, variable-length in newer PCRE | yes (ES2018+) | yes, but **fixed-width only** | no |
| Named groups | `(?<name>...)` | `(?<name>...)` | `(?P<name>...)` | no |
| Possessive quantifiers | yes (`++`, `*+`) | no | no | no |
| Atomic groups | `(?>...)` | no (some engines emulate with lookahead trick) | no | no |
| POSIX classes `[[:alpha:]]` | yes | no | no | yes |
| `\d` Unicode-aware | opt-in via `/u` | opt-in via `u`/`v` flag | yes by default (Py3, str) | no (ASCII only) |
| Global match built in | no — separate function | `g` flag + `.matchAll()` | `re.findall`/`finditer` | no |

## Practical patterns worth memorising

```pcre
# trim leading/trailing whitespace — but prefer str.trim() when the stdlib has it
^\s+|\s+$

# split on a delimiter that isn't escaped (e.g. CSV-ish, comma not preceded by \)
(?<!\\),

# validate a structured string end to end — always anchor both ends
^[A-Z]{2}\d{6}$              # e.g. license plate shaped: AB123456

# email — good-enough, not RFC-complete (don't hand-roll RFC 5322)
^[\w.+-]+@[\w-]+\.[a-zA-Z]{2,}$

# a quoted string with escapes, non-catastrophic
"(?:[^"\\]|\\.)*"

# strip HTML-ish tags — fine for known-safe input, NOT for untrusted HTML (use a real parser)
<[^>]+>
```

## Catastrophic backtracking

The shape to recognize: **a quantifier wrapping a group that itself matches a variable-length, overlapping range of the same characters.**

```pcre
(a+)+b        # nested quantifiers over the same char class
(a|a)*b       # alternation with overlapping branches, repeated
(a|ab)*c      # ambiguous alternation, repeated
([a-zA-Z]+)*  # classic "ReDoS" shape
```

Against input like `"aaaaaaaaaaaaaaaaaaaaaaaaaaaa!"` (no trailing match), the engine tries every way to partition the a's between the inner and outer `+`/`*` before giving up — that's exponential (`2^n`) work for a linear-looking pattern.

**Fixes:**
- Rewrite to remove the ambiguity: `(a+)+b` → `a+b` (usually the nested group was pointless).
- Use an atomic group: `(?>a+)+b` — once the inner group matches, no backtracking into it.
- Use a possessive quantifier (PCRE): `a++`.
- Anchor and bound with `{n,m}` instead of unbounded `+`/`*` where the data has a known max length.
- If the pattern comes from user input (regex-as-a-service, search boxes), set a timeout or use an engine with linear-time guarantees (e.g. RE2, or Rust's `regex` crate) instead of a backtracking engine.

## Gotchas

- **Greedy is the default everywhere** — `.*` will over-match past the first plausible stopping point unless you make it lazy or, better, use a negated character class (`[^"]*` instead of `.*?"` inside quotes — usually faster and unambiguous).
- **`^`/`$` mean different things with and without `/m`.** Forgetting the flag is a classic "works on one line, breaks on multiline input" bug.
- **Lookbehind must be fixed-width in Python's `re`** (use the third-party `regex` module for variable-width). PCRE and JS support variable-width lookbehind.
- **`.` doesn't match newline by default.** A pattern that "should" match across lines silently fails until you add `/s`.
- **Unescaped special chars in dynamic patterns are an injection vector** — building a regex from user input without escaping (`.`, `*`, `(`, etc.) changes its meaning; use your language's escape function (e.g. JS has no built-in one — write a small helper; Python has `re.escape`).
- **POSIX EREs have no lazy quantifiers, no lookaround, no backreferences** — "leftmost-longest" matching semantics differ from PCRE's "leftmost, first-alternative-wins."
- **`\d`, `\w`, `\s` are ASCII-only unless Unicode mode is on** — `\d` won't match Arabic-Indic digits without `/u` (PCRE) or the right flag/engine default.
- **A capturing group inside a quantified group only keeps its last iteration's value** — `(\d,)+` after matching "1,2,3," only captures "3," in group 1.
