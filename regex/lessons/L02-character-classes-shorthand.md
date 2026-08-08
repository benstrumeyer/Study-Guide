# Rung 2 — Character Classes and Shorthand

> **The dot is a sledgehammer, a class is a scalpel**: trade any-character imprecision for exactly-one-character-from-this-set precision — and watch accidental matches vanish.

**Tier:** Beginner  ·  **Lesson handle:** A set of character-class patterns — a positive class, a range, a negated class, one of each shorthand — tested against matching and non-matching input, with a note on why `[.]` is a literal dot while a bare `.` matches almost anything.

---

## Intuition

Picture a nightclub door with a bouncer holding a clipboard.

The bouncer's job is to inspect one person at a time — exactly one — and make a binary call: in or out. The clipboard is the character class. If your name is on the list, you get in. If it is not, you do not. The bouncer does not care about the person who came before or the person who comes after. Each inspection is independent and consumes exactly one slot in the queue.

A bare dot (`.`) is a bouncer who lost the clipboard. Anyone gets in — literally anyone, with only the narrow exception of a newline character. That is occasionally what you want, but most of the time it is sloppy. "Any character" means you will also wave in spaces, punctuation, tabs, the dollar sign, and the Chinese ideograph for "dragon" if they happen to show up. When a pattern over-matches, bugs show up in production in the form of data that slipped through validation it should have failed, or extracted fields that contain garbage.

A character class is a bouncer with a very specific clipboard. `[aeiou]` — in only if you are a lowercase vowel. `[0-9]` — in only if you are a decimal digit. `[^;,]` — in only if you are *not* a semicolon or comma. The precision is surgical: you are describing exactly which one character may occupy this position in the match.

The shorthands `\d`, `\w`, and `\s` are pre-printed clipboards the engine supplies for the most common cases — digit, word character, whitespace. They save typing, but they are still character classes under the hood: one character, tested against a fixed set.

Keep the bouncer analogy in mind throughout this lesson. Every class construct — square brackets, range, negation, shorthand — is one bouncer inspecting one person at one door. No exceptions.

---

## What's actually happening

### The bracket construct

A character class is written as a pair of square brackets enclosing a specification: `[...]`. When the engine reaches this token in its pattern scan, it reads exactly one character from the input and asks: "Is this character a member of the specified set?" If yes, the engine advances past both the class in the pattern and the character in the input, and continues. If no, the match attempt at this position fails.

```
Pattern:  [aeiou]
Input:    "hello"
           h  →  not in {a,e,i,o,u}  →  fail at position 0
            e  →  in {a,e,i,o,u}     →  match at position 1
```

The engine does not read two characters for one class. It does not skip whitespace before deciding. It reads precisely one, makes its decision, and moves on. This one-character invariant is the most important property to internalize: a class, no matter how many characters are listed inside the brackets, always matches exactly one character from the input.

That constraint is also what makes classes composable. To match a two-digit number you write two adjacent classes: `[0-9][0-9]`. Each one handles one digit. To match a letter followed by a digit you write `[A-Za-z][0-9]`. The pattern is just a left-to-right sequence of per-position requirements, each one consuming one character.

### Ranges

Listing every digit as `[0123456789]` is legal but tedious. The range shorthand lets you write `[0-9]` to mean the same thing. A hyphen between two characters inside a class denotes "all characters whose code-point value falls between these two endpoints, inclusive." The ordering follows the encoding — in ASCII and Unicode, digits 0–9 are contiguous, uppercase letters A–Z are contiguous, lowercase letters a–z are contiguous. That gives you the three workhorse ranges:

- `[0-9]` — the ten decimal digits
- `[a-z]` — the 26 lowercase ASCII letters
- `[A-Z]` — the 26 uppercase ASCII letters

You can stack multiple ranges and individual characters inside one pair of brackets with no delimiter between them:

```
[A-Za-z0-9]   — any letter (upper or lower) or digit
[a-fA-F0-9]   — a hexadecimal digit (both cases)
[a-z_]        — a lowercase letter or an underscore
```

The hyphen only means "range" when it appears between two characters. When it is placed at the very start or very end of the class — `[-az]` or `[az-]` — the engine reads it as a literal hyphen, not a range operator. Many style guides suggest putting it at the end to make the intent explicit: `[a-z0-9-]` matches a lowercase letter, digit, or literal hyphen.

A common error is building a range between characters that are not adjacent in the encoding, for example `[Z-a]`, which would technically include the punctuation characters that live between uppercase Z and lowercase a in ASCII. The engine will accept it, but the set it produces is probably not what you intended. When in doubt, specify ranges that correspond to clearly contiguous blocks: letters, digits — and nothing else.

### Negated classes

Prefix the class with a caret directly after the opening bracket — `[^...]` — and the semantics flip: match any single character that is *not* in the listed set. The result is still exactly one character consumed; it just must be absent from the list rather than present.

```
[^aeiou]   — any single character that is not a lowercase vowel
[^0-9]     — any single character that is not a decimal digit
[^;,\n]    — any single character that is not a semicolon, comma, or newline
```

Negated classes are surprisingly powerful for parsing delimited text. A CSV parser that grabs "everything up to the next comma" in a field can describe that with `[^,]+` — one or more characters that are not commas. The negation encodes the stopping condition directly in the character class, without needing a lookahead or a more complex construct.

The caret is a metacharacter in two completely different roles depending on position. Outside a class, it is an anchor meaning "start of string." Inside a class, only at position zero after `[`, it is a negation operator. In every other position inside a class — `[a^z]`, `[ab^]` — it is a literal caret character. Context determines meaning, and this context-sensitivity is a recurring theme in regex syntax that trips up beginners who have only seen caret in one context.

### The shorthands: \d, \w, \s

The three core shorthands are condensed names for sets too common to write out every time.

**`\d` — digit.** Equivalent to `[0-9]` in ASCII-default mode. Matches the ten decimal digit characters and nothing else. It does not match a decimal point, a plus sign, or a space — only the digit glyphs 0 through 9.

**`\w` — word character.** Equivalent to `[A-Za-z0-9_]` in ASCII-default mode — that is, the 52 ASCII letters, the 10 digits, and the underscore. The underscore is included because word characters were originally designed for matching identifiers in source code, where underscores are common. `\w` notably does not include hyphens, spaces, or any punctuation other than underscore.

**`\s` — whitespace.** Matches the space character, tab (`\t`), newline (`\n`), carriage return (`\r`), form feed (`\f`), and vertical tab (`\v`). The exact set varies slightly by engine, but these six are universally included. A non-breaking space (Unicode U+00A0) is often *not* matched by `\s` in engines that default to ASCII mode — another source of subtle bugs in real-world text processing.

Each shorthand has a negated counterpart formed by capitalizing the letter:

- `\D` — any single character that is *not* a digit; equivalent to `[^0-9]`
- `\W` — any single character that is *not* a word character; equivalent to `[^A-Za-z0-9_]`
- `\S` — any single character that is *not* whitespace

You can mix shorthands and literal characters inside a class: `[\w-]` matches any word character or a hyphen. `[\d.]` matches a digit or a literal period. When a shorthand appears inside a class it expands to its full set and is combined with the other listed characters via union.

```python
import re

# Extract a hex color code like "#1a2b3c" — precision over the bare dot
m = re.search(r'#[0-9a-fA-F]{6}\b', "background: #1a2b3c;")
m.group()  # => "#1a2b3c"
```

### Context changes meaning: metacharacters inside a class

One of the most disorienting moments for a regex beginner is discovering that `.` inside a character class is not a metacharacter — it is just a literal period.

```
Pattern:  [.]
Input:    "a.b"
           a  →  not a period  →  fail
            .  →  is a period  →  match
             b  →  not a period  →  fail
```

Inside a class, the only characters that retain special meaning are:

- `]` — closes the class (must be escaped with `\]` to include literally)
- `\` — the escape character (write `\\` for a literal backslash)
- `^` — negation, but only when it is the very first character
- `-` — range, but only when it sits between two characters

Almost everything else — the dot, the asterisk, the plus, the question mark, parentheses, the pipe — is literal inside a class. So `[.*+?()]` is a class containing six literal punctuation characters. This is actually convenient: it means you can write `[.]` as a deliberate, readable way to express "a literal period and nothing else" — a character class containing exactly one member. Some developers prefer this style for its explicitness, though `\.` (an escaped dot outside a class) achieves the same result.

### The precision spectrum: dot vs. shorthand vs. class

Think of these three options as sitting on a precision dial.

At one extreme is the bare dot — maximum breadth, minimum precision. Use it when you genuinely mean "any character here and I do not care which."

The shorthands sit in the middle — named, well-understood sets. Use them when the set they define matches your intent exactly: digits, word characters, whitespace.

A hand-written character class `[...]` sits at the other extreme — you define the set yourself, so it matches your intent precisely and nothing else. Use a class when the shorthand is too broad or no shorthand exists for what you need. For example, if you are matching a hexadecimal digit, `[0-9a-fA-F]` is more precise than `\w`, which would also accept underscores and letters beyond F.

The rule of thumb is: always choose the tightest set that admits all valid inputs and rejects all invalid inputs. A pattern that over-accepts is a security or data-quality bug waiting to happen. A pattern that over-rejects is a usability bug — valid input that fails for no good reason. Both directions of error are real.

### Early Unicode caution

A word of warning that will be developed fully in Rung 6: in most engines, `\d`, `\w`, and `\s` are ASCII-centric by default.

`\w` does not match é, ü, ñ, ß, 你, or any of the thousands of non-ASCII letters in Unicode. If your input contains names like "Müller" or "García" and you use `\w+` to match a name, the match will stop at the first non-ASCII character. `\d` does not match the Arabic-Indic digit ٣ or the fullwidth digit ３ — only the plain ASCII 0–9.

This is not a bug in your code; it is the documented behavior of ASCII-mode engines. The failure mode is silent: the pattern appears to work on test data composed of ASCII strings, then breaks when it encounters international text in production.

The fix (covered in Rung 6) involves either a Unicode flag, a Unicode property escape like `\p{L}`, or a carefully constructed explicit class. For now, simply be aware of the limitation: treat `\w` as a shorthand for `[A-Za-z0-9_]` and nothing more, and use explicit classes when you know the valid character set precisely.

---

## The workflow (copy this)

Follow these steps any time you are writing a character class for a new purpose.

1. **Name the valid character set in English first.** Before touching syntax, write out in plain words what characters are allowed at this position. "A lowercase hex digit." "Any character that is not a slash or a newline." "A decimal digit or a decimal point."

2. **Check whether a shorthand covers it exactly.** If the valid set is exactly {digits}, use `\d`. If exactly {word characters}, use `\w`. If exactly {whitespace}, use `\s`. If the shorthand is too broad (e.g., `\w` includes underscore but you do not want underscore), do not use it — write an explicit class instead.

3. **Write the explicit class if needed.** Put the characters inside `[...]`. Use ranges for contiguous runs. Put the hyphen at the start or end if you need a literal hyphen. Add `^` immediately after `[` if you need negation.

4. **Test with one known match.** Pick a character that should match and run the class against just that single character. Confirm it matches.

5. **Test with one known non-match.** Pick a character that should *not* match — preferably one that is adjacent in character value to a valid character, since those are the most common boundary errors. Confirm it does not match.

6. **Test with a boundary case.** For ranges: test the two endpoints explicitly. For negated classes: test a character that is in the excluded set and a character that is just outside it.

7. **Ask: is this class too broad?** Would it accept characters you did not intend? If yes, tighten it. The usual culprit is a range that is wider than you realized: `[A-z]` covers not just letters but also the six punctuation characters between Z and a in ASCII.

8. **Document the intent in a comment if the class is non-obvious.** `[a-fA-F0-9]` is recognizable to most developers. `[!-/]` (which covers a range of ASCII punctuation by code point) is not — write a comment.

---

## Produce the artifact

Write the following five patterns in your language of choice, test each against both a matching and a non-matching string, and add the annotated comment block below each one. This is your Rung 2 handle.

```
# 1. Positive class — exactly the characters you list
pattern_positive = /[aeiou]/
# Matches: "e" in "hello"
# Does NOT match: "h", "l", "o" (wait — "o" IS a vowel; replace with "p" for a non-match)
# Does NOT match: "p", "3", " "

# 2. Range — contiguous span
pattern_range = /[a-z]/
# Matches: any single lowercase ASCII letter
# Does NOT match: "A", "Z", "3", "_", " "

# 3. Negated class — any character except the listed ones
pattern_negated = /[^,;\n]/
# Matches: any single character that is not a comma, semicolon, or newline
# Does NOT match: ",", ";", "\n"

# 4. \d shorthand — decimal digit (ASCII 0-9)
pattern_digit = /\d/
# Matches: "0", "5", "9"
# Does NOT match: "a", ".", " ", "-"

# 5. \w shorthand — word character ([A-Za-z0-9_])
pattern_word = /\w/
# Matches: "a", "Z", "0", "_"
# Does NOT match: "-", " ", ".", "é"  ← note: accented letter is NOT matched

# 6. \s shorthand — whitespace
pattern_space = /\s/
# Matches: " ", "\t", "\n"
# Does NOT match: "a", "0", "_", " " (non-breaking space — engine-dependent)

# Annotation note on [.] vs .
# /[.]/ matches ONLY a literal period
# /./  matches any character except newline
# They are not the same. [.] is the precise tool; . is the blunt one.
```

Run this block (adapting syntax for your language) and record which inputs match and which do not. If a result surprises you, that surprise is a data point — write it down and trace it back to the mechanics above.

---

## Pitfalls

**Pitfall 1: The hyphen in the middle — range vs. literal**

The tell: you wrote `[a-z0-9-_]` meaning "letter, digit, hyphen, or underscore," but your pattern is behaving oddly on input with underscores or characters near the hyphen-to-underscore range.

Fix: the hyphen between `9` and `_` is being interpreted as a range from ASCII 57 ('9') to ASCII 95 ('_'), which includes the characters `:;<=>?@A-Z[\]^` — a much larger set than you intended. Move the hyphen to the end of the class: `[a-z0-9_-]`. Now it is unambiguously a literal hyphen. Alternatively, escape it: `[a-z0-9\-_]`. Either approach eliminates the ambiguity. As a general rule, whenever you need a literal hyphen in a class, place it at the very start (`[-a-z]`) or very end (`[a-z-]`).

**Pitfall 2: The caret is only negation in position zero**

The tell: you wrote `[a-z^]` expecting to match a lowercase letter or a literal caret, and it seems to work, but you are unsure. Or you wrote `[^a-z]` expecting to match any lowercase letter that is "not something" — and you are getting zero matches on clearly lowercase input.

Fix: `[^...]` negates the class only when `^` is the very first character inside the brackets, immediately after `[`. `[a-z^]` matches a lowercase letter or a literal caret — the `^` is literal here because it is not in position zero. `[^a-z]` matches any character that is *not* a lowercase letter — the `^` in position zero flips the whole class. These are two completely different patterns. If you want a literal caret, put it anywhere after position zero, or escape it: `[\^a-z]`.

**Pitfall 3: Assuming \w matches accented or non-Latin letters**

The tell: your pattern `\w+` works perfectly in testing, then silently under-matches on production data containing names like "Renée", "Ångström", "Jürgen", or "Łukasz." The match stops at the first non-ASCII character and you get a truncated result.

Fix: recognize that in most engines with ASCII-default mode, `\w` is exactly `[A-Za-z0-9_]`. It knows nothing about Unicode letters outside ASCII. If your input may contain non-ASCII letters, you have a few options: use an explicit class that covers the characters you actually expect, enable Unicode mode and use `\p{L}` or `\p{Word}` if your engine supports it (covered in Rung 6), or pre-normalize your input to ASCII for matching purposes. Never assume `\w` covers "any letter a human would write."

**Pitfall 4: A class is always exactly one character — forgotten when combining**

The tell: you write `[abc]+` to match "one or more of a, b, or c" and it works, but then you write `[abc]` (without a quantifier) and are surprised when it only matches a single character, not a sequence. Or you think `[hello]` will match the word "hello."

Fix: a class is one character, full stop. `[hello]` matches any single character from the set {h, e, l, o} — it is equivalent to `[ehlo]`. It does not match the string "hello." To match a literal sequence you either write the characters adjacently without brackets (`hello`) or use multiple classes (`[h][e][l][l][o]`, which is just `hello` with extra steps). The brackets define a set to draw one character from; they are not a grouping mechanism for sequences. Quantifiers (Rung 3) are what you add when you need one character repeated.

**Pitfall 5: An over-broad range admitting unintended characters**

The tell: you wrote `[A-z]` (uppercase A to lowercase z) expecting to match all ASCII letters. It matches more than letters on some inputs — characters like `[`, `\`, `]`, `^`, `_`, and `` ` `` are all getting matched.

Fix: in ASCII, the code points between 'Z' (90) and 'a' (97) include six punctuation characters. The range `[A-z]` spans all of them. The correct way to match all ASCII letters is `[A-Za-z]` — two separate contiguous ranges joined in one class. Similarly, `[A-Z0-9]` (uppercase plus digits) does not accidentally include anything in between because in ASCII, the code points of '9' (57) and 'A' (65) have some punctuation between them — always check the range endpoints before assuming a range is clean.

**Pitfall 6: Using a bare dot where a class would be precise**

The tell: your pattern appears to match correctly in all your test cases, but you later discover it also matched inputs you considered invalid — a URL pattern with `.` between domain segments is also matching strings where the dot is replaced by a space or a newline.

Fix: ask yourself whether you actually mean "any character" or whether you mean "a specific subset." For separators in structured formats — file extension dots, IP address dots, domain name dots — you almost never mean "any character." Write `[.]` or `\.` to match a literal period. Reserve the bare dot for positions where the character genuinely could be anything — free-text fragments, catch-all positions at the end of a line, and similar contexts. Being deliberate about dot vs. class is one of the clearest signals that a pattern was written thoughtfully rather than hastily.

---

## Terms used

- **Character class**: a bracketed set `[...]` that matches exactly one character from the listed characters or ranges.

- **Range**: a hyphenated span inside a class such as `[a-z]` or `[0-9]` denoting all characters between two endpoints, inclusive, ordered by code-point value.

- **Negated class**: a class beginning with `[^...]` that matches any single character *not* in the specified set.

- **Shorthand class**: predefined abbreviations `\d` (digit), `\w` (word character), `\s` (whitespace) and their negations `\D`, `\W`, `\S`.

- **Word character**: in `\w`, a letter, digit, or underscore — ASCII-only by default in most engines; does not include accented letters or non-Latin scripts without Unicode mode.

- **Dot (`.`)**: a metacharacter matching any single character except a newline by default. Inside a character class it is a literal period.

- **Literal**: a character in a pattern that matches itself, as opposed to a metacharacter that carries special meaning.

- **Metacharacter**: a character with special meaning in a pattern — `.`, `*`, `+`, `?`, `[`, `]`, `(`, `)`, `{`, `}`, `^`, `$`, `|`, `\`. Most metacharacters lose their special meaning inside a character class.

- **Escape**: placing a backslash before a character to alter its interpretation — stripping special meaning from a metacharacter (`\.` for a literal dot) or adding special meaning to a letter (`\d` for the digit shorthand).

- **Regex engine**: the program that interprets a pattern and runs it against input. Engines differ in which features they support and in details of how shorthands behave.

- **Flavor**: a particular engine's dialect of regex (PCRE, JavaScript, Python `re`, Go RE2, POSIX ERE, Java) with its own feature subset and syntax nuances.

- **Unicode mode**: an engine setting that makes shorthands and matching treat the full Unicode character set rather than ASCII only — relevant when `\w`, `\d`, and `\s` need to cover non-ASCII characters.

---

## Going deeper

**Read:**
After this rung you can write patterns that match specific character sets at specific positions. The gap you will immediately notice is that one character is rarely enough — you need sequences, repetitions, optional sections. That is the subject of Rung 3.

**Practice:**
Take five real strings from data you work with — log lines, filenames, identifiers, addresses, anything. For each one, pick a single interesting position (a delimiter, a digit field, a letter-only token) and write a class that matches exactly the characters that should appear there. Test it against three inputs that should match and three that should not. Pay particular attention to boundary characters — the one just outside the valid set.

Also do this exercise: take the pattern `/\w+/` and run it against a string containing at least one accented character (e.g., `"naïve"` or `"café"`). Observe where the match ends. Then write an explicit class that covers the characters you actually need for your language and run it again.

**Bridge to Rung 3 — Quantifiers:**
A character class answers the question "which character?" A quantifier answers the question "how many of them?" Rung 3 introduces `*` (zero or more), `+` (one or more), `?` (zero or one), and `{n,m}` (a counted range). It also introduces the central tension of regex performance and correctness: quantifiers are *greedy* by default, meaning they grab as many characters as possible, and that greediness is the source of a whole family of over-matching bugs. The concepts you built here — tight character sets, deliberate precision — become even more important when quantifiers enter the picture, because a broad class under a greedy quantifier can swallow far more input than you intend.
