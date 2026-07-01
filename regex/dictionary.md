# Regex & Text Processing — The Underrated Force Multiplier — Dictionary

Every term used across the ten lessons, defined in plain English and listed roughly alphabetically for quick lookup.

---

- **Alternation**: The `|` operator meaning "this pattern or that pattern." Because `|` has very low precedence, it is almost always placed inside a group — `(cat|dog)` — to prevent it from splitting the entire pattern on both sides.

- **Anchor**: A zero-width token that pins a match to a specific position in the string rather than consuming characters. `^` matches the start of the string (or line, under the multiline flag); `$` matches the end. Anchors are what turn a loose search pattern into a strict validator.

- **Atomic group**: Written `(?>...)`, a group that commits to whatever it matched and refuses to hand characters back to the engine during backtracking. Atomic groups are one of the primary tools for defusing catastrophic backtracking, though support varies by flavor.

- **Backreference**: A token such as `\1` or `\k<name>` inside the pattern itself that requires the engine to match the same literal text that a prior capture group already matched — not just the same shape, but the exact same characters. Useful for detecting repeated words or balanced delimiters.

- **Backtracking**: The process where the engine, having failed to find a match at some point further along the string, gives back characters it already claimed and tries a different path through the pattern. It is the mechanism that makes greedy quantifiers and alternation work, and the source of catastrophic-blowup bugs when overused.

- **Capture group**: A pair of unescaped parentheses `(...)` that both groups its contents and records the substring it matched. Groups are numbered left to right by their opening parenthesis, starting at 1, and their text is accessible after a match for extraction or substitution.

- **Case-insensitive flag (i)**: A flag that tells the engine to treat uppercase and lowercase letters as interchangeable throughout the pattern. The letter `A` in the pattern matches both `A` and `a` in the input.

- **Catastrophic backtracking**: An exponential explosion in matching time caused by nested or mutually overlapping quantifiers — such as `(a+)+` — when applied to long input that nearly matches but ultimately fails. The engine tries an astronomically large number of paths before giving up.

- **Character class**: A bracketed construct `[...]` that matches exactly one character from the set of characters listed inside. It is a scalpel compared to the sledgehammer dot: you specify precisely which characters are acceptable at that position.

- **Code point**: A single scalar value in the Unicode standard, identified by a number such as U+00E9. One visible character as a human perceives it (a glyph, an emoji) may be composed of multiple code points, which matters when writing character classes or measuring string length.

- **Dot (`.`)**: A metacharacter that matches any single character except a newline by default. Under the dot-all (s) flag it also matches newlines. The dot is deliberately broad; prefer a character class when you mean something more specific.

- **Dot-all / single-line flag (s)**: A flag that expands the meaning of `.` to include newline characters, so a pattern like `<div>.*</div>` can span multiple lines. It is distinct from the multiline flag, which affects `^` and `$`.

- **Dry run**: Executing a find-and-replace transform in a reporting mode that shows what would change without actually writing any files. A dry run is the safety gate before committing a migration script to production data.

- **Escape**: Placing a backslash `\` before a metacharacter — for example `\.` or `\(` — to strip its special meaning and make the engine treat it as a literal character. Escaping is also how special sequences like `\d` or `\n` are introduced.

- **Finite-state machine**: A theoretical model of computation with a fixed set of states and no external stack or heap memory. A pure finite-state machine can recognize exactly the class of regular languages; it cannot count arbitrarily deep nesting, which is why regex cannot parse recursive structure like HTML or JSON.

- **Flag (modifier)**: A setting applied to an entire pattern (or a section of it, via inline syntax) that changes fundamental interpretation rules. Common flags are `i` (case-insensitive), `g` (global/find-all), `m` (multiline), and `s` (dot-all). Flags are specified either after the closing delimiter (`/pattern/gi`) or as a second argument to the regex constructor.

- **Flavor**: A particular engine's dialect of the regex syntax — PCRE, JavaScript, Python `re`, Go RE2, Java, POSIX ERE, and others. Flavors differ in which features they support (lookaround, possessive quantifiers, Unicode properties, backreferences) and sometimes in subtle syntax details. A pattern correct in one flavor may be invalid or behave differently in another.

- **Global flag (g)**: An instruction to the engine to find every non-overlapping match in the input rather than stopping after the first. It underlies replace-all operations and match-iteration APIs, and interacts with stateful `lastIndex` tracking in some engines (notably JavaScript).

- **Grammar**: The rule set that defines how a parser assembles flat tokens into nested structure. Grammars express recursion — rules that refer to themselves — which is precisely what a finite-state machine and a regex cannot represent.

- **Greedy**: The default behavior of quantifiers: match as many characters as possible, then backtrack just enough to allow the rest of the pattern to succeed. Greedy matching is usually what you want, but it causes over-matching when delimiters appear inside the matched span.

- **Group**: Parentheses `(...)` that treat their contents as a single unit for the purposes of quantifiers and alternation. Groups may be capturing, non-capturing, or named depending on their opening syntax.

- **Hit / miss / match**: Informal terms for the outcome of running a pattern against input. A hit (match) means the engine found a position where the full pattern succeeds; a miss (no match) means it did not. The word "match" is also used as a noun for the substring the engine found.

- **Idempotent**: A property of a transform where applying it a second time to its own output produces no further change. A well-written migration script should be idempotent so that re-running it on already-migrated data is safe.

- **Lazy (non-greedy / reluctant)**: A quantifier variant created by appending `?` — for example `*?`, `+?`, `??` — that matches as few characters as possible and expands only as needed for the rest of the pattern to succeed. Lazy quantifiers are the antidote to greedy over-matching across delimiters.

- **Literal**: A character in a pattern that stands for itself and matches only that exact character in the input. Most characters are literals; the exceptions are the metacharacters.

- **Log mining**: The practice of extracting structured fields (timestamps, severities, request IDs) from raw unstructured log lines using streaming reads plus anchored capture-group patterns. Regex is well-suited to log mining because log lines are flat, predictably formatted, and do not nest.

- **Lookahead**: A zero-width assertion `(?=...)` (positive) or `(?!...)` (negative) that tests whether the sub-pattern inside it does or does not appear immediately ahead of the current cursor position, without consuming any characters. Lookaheads let you add conditions to a match without changing what gets captured.

- **Lookbehind**: A zero-width assertion `(?<=...)` (positive) or `(?<!...)` (negative) that tests what appears immediately before the current cursor position. Lookbehinds are widely supported but some engines impose restrictions on variable-width lookbehinds; Go's RE2 does not support them at all.

- **Metacharacter**: A character that carries special meaning inside a regex pattern rather than matching itself. The standard metacharacters are `. * + ? [ ] ( ) { } ^ $ | \`. When you need to match one of these literally, you escape it with a backslash.

- **Migration / refactoring script**: A bulk find-and-replace transform applied across a codebase or dataset, typically in a pipeline of: dry-run inspection, corpus test, apply, verify idempotency, commit the diff. Regex is often the find-and-replace engine; anchoring and narrow patterns are what keep it safe.

- **Multiline flag (m)**: A flag that redefines `^` and `$` to match at the start and end of each line within the string (before and after each `\n`), rather than only at the very start and end of the entire string. It does not change what `.` matches.

- **Named group**: A capture group with a human-readable label, written `(?<name>...)` in most modern flavors or `(?P<name>...)` in Python. The captured text is accessible by name rather than by position, making complex patterns more readable and resilient to reordering.

- **Negated class**: A character class beginning with a caret inside the brackets `[^...]`, which matches any single character that is not in the listed set. For example, `[^"]` matches any character except a double quote.

- **Non-capturing group**: Written `(?:...)`, a group that scopes quantifiers and alternation without recording what it matched as a capture. Use it whenever you need grouping mechanics but do not need to extract the text, to keep capture numbering clean.

- **Parser**: A program that reads structured input according to a formal grammar, using a stack to handle recursive nesting. HTML parsers, JSON parsers, and language compilers are examples. When input can be nested arbitrarily deeply, a parser is the correct tool; regex is not.

- **Possessive quantifier**: A variant such as `a++` or `[^"]*+` that matches greedily and then permanently refuses to give back any characters, eliminating a class of backtracking paths. Possessive quantifiers are available in PCRE and Java but not in all flavors, and they are one of the tools for preventing catastrophic backtracking.

- **Precedence**: The binding order of regex operators, analogous to order of operations in arithmetic. Quantifiers bind tightest (to a single token), then concatenation (tokens in sequence), then alternation (lowest). This is why `^cat|dog$` means `(^cat)|(dog$)` rather than `^(cat|dog)$` — alternation splits the entire expression unless you add a group.

- **Quantifier**: A token that specifies how many times the preceding element must appear. `*` is zero or more, `+` is one or more, `?` is zero or one, `{n}` is exactly n, `{n,}` is at least n, `{n,m}` is between n and m inclusive. Quantifiers are greedy by default.

- **Range**: A hyphenated shorthand inside a character class — such as `[a-z]`, `[A-Z]`, or `[0-9]` — that includes every character whose code point falls between the two endpoints. Ranges must be in ascending code-point order or the engine raises an error.

- **RE2-family engine**: A class of regex engines (including Go's `regexp` package and Google's RE2 library) built on an NFA-to-DFA construction that guarantees linear-time matching regardless of input content. The tradeoff is that features requiring backtracking — backreferences, lookbehind in most forms — are not supported.

- **ReDoS (Regular-expression Denial of Service)**: A security vulnerability in which an attacker supplies crafted input that triggers catastrophic backtracking in a server-side regex, consuming CPU to the point of denial of service. Any regex with nested or overlapping quantifiers run against untrusted input is a potential ReDoS target.

- **Regular expression (regex)**: A compact textual notation that describes a pattern against which strings are tested. The engine reads the pattern and the input and reports whether — and at which positions — the pattern matches. Regex is the standard tool for search, validation, extraction, and text transformation in nearly every programming language.

- **Regular language**: The formal class of languages recognizable by a finite-state machine with no auxiliary memory. Standard regex (without backreferences or recursion extensions) describes exactly this class. Nested recursive structures like arithmetic expressions, HTML, and most programming languages are outside this class.

- **Replacement reference**: A token such as `$1`, `\1`, or `${name}` used in the replacement string of a substitution operation, not in the pattern itself. It inserts the text matched by the corresponding capture group into the output string.

- **Shorthand class**: Predefined single-character abbreviations for common character classes: `\d` (any digit, equivalent to `[0-9]` in ASCII mode), `\w` (any word character: letter, digit, or underscore), `\s` (any whitespace character). Their uppercase negations `\D`, `\W`, `\S` match any character not in the respective set.

- **Streaming**: Processing a file or data source one line or chunk at a time rather than loading the entire content into memory. Streaming keeps memory usage flat regardless of file size and is the standard approach for regex-based log mining and large-file transforms.

- **Tokenizer / lexer**: The first stage of a parser pipeline that splits raw text into a flat sequence of labeled tokens (numbers, identifiers, keywords, punctuation). Regex is the natural and correct tool for tokenizing, because individual tokens are flat patterns without recursive structure.

- **Unicode mode**: An engine configuration (flag or compile option) that causes shorthands like `\w`, `\d`, and `.` to consider the full Unicode character space rather than ASCII only. Without it, `\w` typically misses accented letters, CJK characters, and other non-ASCII word characters.

- **Unicode property escape**: Written `\p{Property}` — for example `\p{L}` for any Unicode letter or `\p{N}` for any Unicode number — a syntax that matches characters by their Unicode category rather than by explicit enumeration. Support is widespread in modern engines (PCRE, JavaScript ES2018+, Java, .NET) but absent in Go RE2.

- **Validation**: Using a fully anchored pattern — `^...$` — to assert that an entire input string (not merely a substring of it) conforms to a required shape. Without anchors a pattern can pass input that merely contains the target shape amid surrounding garbage.

- **Word boundary (`\b`)**: A zero-width assertion that matches the seam between a word character (`\w`) and a non-word character or a string edge. It does not consume a character; it only checks the transition. `\bfoo\b` matches the word "foo" as a whole word but not as a substring of "foobar."

- **Word character**: In the definition of `\w`, any character that is a letter, a digit, or an underscore. In ASCII-only mode this is exactly `[A-Za-z0-9_]`. In Unicode mode it expands to include letters and digits from all scripts.

- **Zero-width assertion**: Any construct that tests a condition at the current cursor position without advancing it or consuming characters — anchors (`^`, `$`), word boundaries (`\b`), lookaheads, and lookbehinds all fall in this category. They add conditions to a match without contributing to the matched span.
