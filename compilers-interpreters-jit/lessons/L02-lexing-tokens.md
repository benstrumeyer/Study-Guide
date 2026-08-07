# Lexing: Text into Tokens
> The lexer reads raw characters and emits labeled words — it does spelling, not grammar — and by the end of this lesson you will have built the one for our tiny language.

**Tier:** 2/10 - Lexer Builder | **Lesson handle:** `lexing-tokens`

## Intuition

Read this out loud: `letx=10;`

You almost certainly said "let x equals ten" — but look at what was actually on the page: nine characters with no spaces. Your brain performed a small miracle without asking permission. It grouped `l`, `e`, `t` into a word, decided the `x` was a *separate* word even though nothing separated them... wait, no it didn't. Read it again. `letx` is one word. Is that the keyword `let` followed by variable `x`, or a single variable named `letx`? You genuinely cannot tell from the characters alone — and neither can a computer. That ambiguity, and the rules that resolve it, are the entire job of the **lexer**.

A lexer (also called a **scanner** or **tokenizer**) is the machine that turns a stream of *characters* into a stream of *words*. Think of it as the person at a telegraph office receiving Morse code: dots and dashes arrive one at a time, and the operator's whole job is to chunk them into letters and words before anyone even thinks about what the message *means*. The operator doesn't care whether the telegram is grammatically correct or whether it's asking for money — that's someone else's problem (the parser's, and then the interpreter's). The operator cares about exactly one thing: where does one word end and the next begin, and what kind of word is it?

Concretely: the lexer receives `let x = 10 + 25;` and produces something like:

```
LET  IDENTIFIER("x")  EQUAL  NUMBER(10)  PLUS  NUMBER(25)  SEMICOLON
```

Seven tokens. The whitespace is gone. The characters `2` and `5` have been fused into the single value 25. The word `let` has been recognized as a keyword, while `x` — built from the same kind of letters — has been recognized as a name. Everything downstream of this point (the parser in rung 3, the interpreter in rung 4, the VM in rung 5) operates on this token stream and never touches raw characters again. That's the deal: the lexer handles spelling once, so no one else ever has to.

## What's actually happening

### Tokens, lexemes, and token types

Three words that sound interchangeable but aren't:

- A **lexeme** is the raw substring of source text: the literal characters `let`, or `x`, or `10`, or `!=`.
- A **token type** is the category the lexer assigns: `LET`, `IDENTIFIER`, `NUMBER`, `BANG_EQUAL`.
- A **token** is the bundle: the type, the lexeme, plus any extras — for literals, the *converted value* (the number 10, not the string "10"), and bookkeeping like the line number so error messages can point somewhere useful.

The distinction earns its keep immediately. The parser will make decisions based on token *types* ("is the next token a `LET`? then this is a variable declaration") without ever re-examining characters. The interpreter will use token *values* (the actual number 10) without re-parsing digit strings. And error reporting uses the lexeme and line ("Unexpected token `@` on line 3"). One pass over the characters, three different consumers served.

A token in our implementation is just a tiny object:

```js
{ type: "NUMBER", lexeme: "10", value: 10, line: 1 }
```

### The scanner loop: one token at a time

The heart of every hand-written lexer is a loop that looks like this: *while there are characters left, skip anything meaningless, then consume exactly one token, starting from the current character.* The lexer maintains a small amount of state:

- `source` — the entire input string.
- `start` — index where the current token began.
- `current` — index of the next character to examine.
- `line` — current line number, incremented on every `\n`.

The characters between `start` and `current` are always the lexeme-in-progress. When a token is finished, the lexer slices that range out, wraps it in a token object, resets `start = current`, and goes around again. Two primitive operations do almost all the work:

- `advance()` — consume the current character and move forward.
- `peek()` — look at the current character *without* consuming it (and `peekNext()` for one more character of lookahead).

That's it. Our tiny language — like Lox in Nystrom's *Crafting Interpreters*, and like most real languages at the lexical level — needs at most **two characters of lookahead** to decide what any token is. This is not an accident; language designers deliberately keep lexical grammars simple enough that a dumb loop with a peek or two can scan them at high speed. (Formally, lexical grammars are usually *regular* — recognizable by a finite state machine — while the syntactic grammar the parser handles in rung 3 is more powerful. The lexer/parser split exists precisely because the two jobs need different amounts of machinery.)

### The dispatch: what kind of token starts here?

Every iteration, the lexer looks at one character and dispatches:

```mermaid
flowchart TD
    A[Look at current character] --> B{What is it?}
    B -->|space, tab, newline| C[Skip it - bump line count on newline]
    B -->|"single-symbol: ( ) { } , ; + - *"| D[Emit that token immediately]
    B -->|"maybe-double: ! = < >"| E{Is the NEXT char '='?}
    E -->|yes| F["Consume both, emit != == <= >="]
    E -->|no| G["Emit just ! = < >"]
    B -->|"/"| H{Next char also '/'?}
    H -->|yes| I[Comment: skip to end of line]
    H -->|no| J[Emit SLASH token]
    B -->|quote| K[Scan string literal until closing quote]
    B -->|digit| L[Scan number: digits, optional . digits]
    B -->|letter or _| M[Scan identifier, then check keyword table]
    B -->|anything else| N[Lexical error: report char + line, keep going]
    C --> A
    D --> A
    F --> A
    G --> A
    I --> A
    J --> A
    K --> A
    L --> A
    M --> A
    N --> A
```

**The entire lexer is this one decision, made once per token, driven by the token's first character.**

Walk through the interesting branches:

**Single-character tokens** are trivial: see `(`, emit `LEFT_PAREN`, done. No lookahead needed because no other token in the language starts with `(`.

**One-or-two-character operators** are where lookahead first matters. When the lexer sees `!`, the token might be `!` (logical not) or `!=` (not-equal). It peeks at the next character: if it's `=`, consume it and emit `BANG_EQUAL`; otherwise emit `BANG` alone. Same dance for `=`/`==`, `<`/`<=`, `>`/`>=`.

**Slash** is the awkward one, because `/` begins both division and (in our language) the `//` line comment. Peek: if the next character is also `/`, it's a comment — consume characters until the next newline *without emitting any token at all*. Comments and whitespace are the two things the lexer eats silently; they exist for humans, and the parser never sees them.

**String literals**: on seeing `"`, keep consuming until the closing `"`. The token's *value* is the text between the quotes (quotes stripped). If the input ends before a closing quote appears, that's a lexical error: "Unterminated string." Note what the lexer is *not* doing: it isn't asking whether the string makes sense, or whether it's used correctly. Spelling, not grammar.

**Numbers**: on seeing a digit, consume digits greedily. If the next character is `.` *and the one after that is a digit*, consume the dot and keep consuming digits. That two-character peek is why we need `peekNext()`: given `123.abs`, the lexer must emit `NUMBER(123)`, `DOT`, `IDENTIFIER(abs)` — it must not eat the dot into the number and then choke on `abs`. The finished lexeme gets converted to an actual numeric value right here (`Number(lexeme)` in JavaScript), so downstream code never handles digit strings.

**Identifiers and keywords** — the branch with the most important idea in this lesson, which deserves its own section.

### Maximal munch: the rule that resolves `letx`

Back to the puzzle from the intuition. When the lexer sees `l`, it starts consuming "identifier-ish" characters (letters, digits, underscores) and it does **not stop at the first point where it has a valid token**. It keeps going as long as the characters could still extend the current token, and only stops when the next character couldn't possibly belong.

This rule is called **maximal munch** (or "longest match"): *when two lexical rules can both match the text at the current position, the one that matches the most characters wins.*

So `letx` is scanned as the four-character identifier `letx` — not the keyword `let` followed by `x` — because four characters beat three. `<=` is one token, not `<` then `=`. `123` is one number, not three. `orchid` is an identifier, not the keyword `or` glued to `chid`. Every mainstream language you've used follows this rule, which is why you've never had to think about it: it matches what your eye does naturally.

The elegant consequence for implementation: **you don't check for keywords while scanning**. You scan the *whole* identifier first, munching maximally, and only then look the finished lexeme up in a keyword table:

```mermaid
stateDiagram-v2
    [*] --> Scanning : first char is letter or _
    Scanning --> Scanning : next char is letter, digit, or _
    Scanning --> Finished : next char is anything else (do not consume it)
    Finished --> Keyword : lexeme found in keyword table -> emit LET, IF, WHILE...
    Finished --> Identifier : lexeme not in table -> emit IDENTIFIER
    Keyword --> [*]
    Identifier --> [*]
```

**Scan the whole word greedily first; only classify it as keyword-vs-identifier after you know where it ends.**

This is also why keywords are called **reserved words**: because `let` is in the table, no user variable can ever be named `let` — the lexer will always classify that lexeme as the keyword. The alternative (deciding "keyword!" the moment you've seen `l`-`e`-`t`) breaks instantly: it would misread `letter` as `let` + `ter`.

> **Common misconception:** "The lexer understands the structure of the program." It doesn't — not even slightly. The lexer will happily tokenize `) let ; ; = 3 while (` into a perfectly valid token stream: `RIGHT_PAREN LET SEMICOLON SEMICOLON EQUAL NUMBER(3) WHILE LEFT_PAREN`. Every token is well-spelled, so the lexer is satisfied. It's the *parser's* job (rung 3) to look at that stream and object that it's grammatical nonsense. If you find yourself wanting the lexer to know "are we inside a function?" or "was there a matching open paren?", you've drifted a rung up the ladder. Keep the lexer dumb; its dumbness is what makes it simple, fast, and finished in an afternoon.

### Lexical errors: the only things a lexer can reject

Since the lexer only does spelling, only spelling can fail. In our tiny language exactly two things are lexical errors:

1. A character that can't start any token — `@`, `#`, `$`, `~` and friends.
2. An unterminated string — a `"` with no closing `"` before end of input.

Good error hygiene, even at this toy scale: report the error with its line number, then **keep scanning**. Don't abort on the first bad character. If the user pasted something with three stray `@` signs, tell them about all three in one run rather than making them fix-and-rerun three times. The standard trick is an `hadError` flag: errors are reported as they're found, scanning continues, and the caller checks the flag afterward to decide whether to hand the tokens to the parser.

### The EOF token

When the loop runs out of characters, the lexer appends one final synthetic token: `EOF` (end of file). It corresponds to no source text at all. It exists purely as a courtesy to the parser, which can then always ask "what's the next token?" and get a real answer instead of falling off the end of an array. Small thing, saves a dozen bounds checks later. Do it.

### Why this design and not regexes-and-split?

A tempting shortcut: `source.split(/\s+/)` or a big alternation regex. It even sort of works for toy inputs — until it doesn't. Splitting on whitespace fails the moment tokens aren't whitespace-separated (`x=10` is three tokens, zero spaces; `"hello world"` is *one* token containing a space). A giant regex alternation can be made to work — regexes are, after all, exactly the formalism for lexical grammars — and lexer *generators* like Lex/Flex build real scanners from regex specifications. But hand-rolling the loop is the canon path here (it's what *Crafting Interpreters* does) for good reasons: the loop is barely longer than the regex spec, it produces vastly better error messages, it's trivially debuggable, and — most relevant to this guide — it's the same shape as the scanners inside production language implementations, which are overwhelmingly hand-written for speed and error-quality. You're not just building a lexer; you're building the intuition for reading real ones.

## The workflow (copy this)

The order matters: each step gives you a working, testable lexer that the next step extends. Never write the whole thing and then test.

1. **Define the token type list first.** Write out every token type your language needs as a flat list of names. For our tiny language: the single-char symbols (`LEFT_PAREN RIGHT_PAREN LEFT_BRACE RIGHT_BRACE COMMA DOT SEMICOLON PLUS MINUS STAR SLASH`), the one-or-two-char operators (`BANG BANG_EQUAL EQUAL EQUAL_EQUAL LESS LESS_EQUAL GREATER GREATER_EQUAL`), the literals (`IDENTIFIER STRING NUMBER`), the keywords (`AND OR IF ELSE WHILE FUN RETURN LET TRUE FALSE NIL PRINT`), and `EOF`. → verify: the list covers every character sequence in a sample program you write by hand.
2. **Build the skeleton: state + loop + EOF.** `start`, `current`, `line`, the `while (!atEnd())` loop, `advance()`, `peek()`, and the final EOF token. Wire in a `scanToken()` that only throws "unexpected character" for now. → verify: lexing the empty string yields exactly `[EOF]`.
3. **Add single-character tokens.** One `switch` case each. → verify: `(){};,+-*` produces nine tokens plus EOF, correct types, correct lexemes.
4. **Add two-character operators with `match()`.** Write `match(expected)` — a conditional advance: consumes the next char only if it equals `expected`, returns whether it did. → verify: `! != = == < <= > >=` lexes to eight operator tokens; `!=` is ONE token, not two.
5. **Add whitespace skipping and `//` comments.** Spaces/tabs/carriage returns: ignore. Newline: ignore but `line++`. `//`: consume to end of line, emit nothing. → verify: a program with comments and blank lines produces the same token stream as the same program with them stripped, and line numbers are right.
6. **Add strings.** Consume to closing quote, store the unquoted value, error on unterminated. → verify: `"hi there"` is one STRING token with value `hi there`; an unclosed quote reports an error with the right line and scanning continues after it.
7. **Add numbers.** Digits, then optionally `.` + digits — using `peekNext()` so a trailing dot is not consumed. Convert the lexeme to a real number for the token's value. → verify: `123 45.67` yields values `123` and `45.67`; `123.` yields NUMBER then DOT (not an error, not `123.0`).
8. **Add identifiers + the keyword table.** Munch letters/digits/underscores maximally; look the finished lexeme up in the table; keyword type if found, `IDENTIFIER` otherwise. → verify: `let letx or orchid` yields `LET IDENTIFIER(letx) OR IDENTIFIER(orchid)`.
9. **Run the gauntlet** (the artifact below) and keep a torture-test file forever — you will re-run it every time you touch the lexer in later rungs.

## Produce the artifact

**Build the lexer for our tiny language, in JavaScript, runnable with `node lexer.js <file>`.** This is the first quarter of the interpreter this whole guide assembles — the parser in rung 3 consumes exactly what you emit here, so the token objects you define now are load-bearing.

Requirements:

1. A `Token` shape: `{ type, lexeme, value, line }` (`value` is `null` except for STRING and NUMBER).
2. A `Lexer` class (or closure) with the `start/current/line` state and the loop from the workflow, exposing `scanTokens()` → array of tokens ending in EOF.
3. Full token support: all single-char symbols, all one-or-two-char operators, `//` comments, strings, numbers (integer and decimal), identifiers, and the keyword set `and or if else while fun return let true false nil print`.
4. Error handling: unexpected characters and unterminated strings report `[line N] Error: ...` to stderr, set a flag, and scanning continues.
5. A driver that reads a file, lexes it, and prints one token per line as `TYPE lexeme value`.

**The gauntlet** — your lexer must produce correct output for this file (write the expected token list *by hand first*, then diff against your lexer's output; that hand-written expectation is the real exercise):

```
// the gauntlet: every branch of the lexer in one file
let letx = 10;          // maximal munch: letx is ONE identifier
let y = letx <= 42;     // <= is ONE token
let msg = "he said // not a comment";
let pi = 3.14159;
let trailing = 5. ;     // NUMBER(5) DOT SEMICOLON — three tokens after =
if (y != false and letx == 10) {
  print msg;
}
fun orchid() { return nil; }   // orchid is not 'or' + 'chid'
while(letx>0){letx=letx-1;}    // zero whitespace, must still lex
```

Stretch goals (each one is small and teaches something): (a) add `/* ... */` block comments — decide and document what happens when one is unterminated; (b) track column numbers, not just lines; (c) count how many characters of lookahead each branch of your lexer actually uses, and confirm the maximum is 2.

Proof of the rung: the gauntlet passes, and you can explain — without notes — why `letx` lexes as one token and what would go wrong if keyword-checking happened before the munch finished.

## Pitfalls

- **Checking for keywords mid-munch.** Emitting `LET` the moment you've consumed `l`,`e`,`t` breaks every identifier that *starts with* a keyword (`letter`, `iffy`, `format`, `nilly`). Scan the whole word, *then* classify. This is the single most common hand-rolled-lexer bug.
- **First match instead of longest match on operators.** Emitting `<` and then separately `=` for the input `<=`. Symptom appears one rung later: the parser sees `x < = 5` and reports a baffling syntax error on perfectly good code. When rung-3-you hits a weird parse error, suspect rung-2-you first.
- **Consuming the character that ends a token.** When munching the identifier in `letx=10`, the `=` is what tells you the identifier is over — but the `=` belongs to the *next* token. Peek to decide, advance to consume; mixing these up eats one character out of every following token and produces spectacularly confusing output.
- **Forgetting `peekNext()` on numbers.** Greedily consuming the dot in `5.` and then either crashing or emitting a malformed number. Two characters of lookahead, exactly here, is why `peekNext()` exists.
- **Stopping at the first lexical error.** One stray character shouldn't hide the other four errors in the file. Report, flag, continue.
- **Losing line numbers.** If you skip newlines without incrementing `line`, every error message in every later rung points at line 1. You will not enjoy debugging the parser that way. Also remember strings can *contain* newlines (if you allow multi-line strings, count them there too).
- **Making the lexer smart.** Trying to balance parens, track scopes, or validate that `let` is followed by an identifier. All of that is the parser's job. A lexer with opinions about grammar is a lexer with bugs about grammar.
- **Treating whitespace as a token.** Whitespace *separates* tokens; it isn't one (in our language — Python's significant indentation is a real exception, where the lexer emits synthetic INDENT/DEDENT tokens; interesting, but not this rung).

## Terms used

- **Lexer / scanner / tokenizer** — three names for the same machine: converts a character stream into a token stream.
- **Token** — the unit the lexer emits: token type + lexeme + optional value + source position.
- **Lexeme** — the raw substring of source text that a token was scanned from.
- **Token type** — the category label (`NUMBER`, `IDENTIFIER`, `LET`) the parser will make decisions on.
- **Literal** — a token whose lexeme encodes a runtime value (string, number); the lexer converts it once and stores the value on the token.
- **Keyword / reserved word** — an identifier-shaped lexeme claimed by the language (`let`, `if`); reserved because the lexer always classifies it as the keyword, never as a user name.
- **Maximal munch** — the longest-match rule: when multiple tokens could match at the current position, the longest one wins.
- **Lookahead** — examining upcoming characters without consuming them (`peek`, `peekNext`); our language needs at most two.
- **Lexical error** — a spelling failure: a character no token can start with, or an unterminated string.
- **EOF token** — synthetic final token marking end of input, emitted so the parser never has to bounds-check.
- **Lexical grammar** — the set of rules defining valid tokens; typically regular (finite-state), which is what makes the simple scanning loop sufficient.

## Going deeper

- **Robert Nystrom, *Crafting Interpreters*, ch. 4 "Scanning"** — the canonical walkthrough of exactly this lexer (for Lox, in Java); our tiny language's lexer is structurally the same machine. Free online at craftinginterpreters.com. Chapter 16 ("Scanning on Demand") revisits lexing for the C bytecode VM and shows a lexer that hands out tokens one at a time instead of building a list — a preview of how rung 5's compiler will want to consume them.
- **Aho, Lam, Sethi, Ullman, *Compilers: Principles, Techniques, and Tools* (the Dragon Book), ch. 3 "Lexical Analysis"** — the formal treatment: regular expressions, finite automata, and the theory of why lexical grammars are scannable by a state machine. Heavier than you need for this rung; the reference when you want the math.
- **Lex/Flex documentation** — the classic lexer *generators*: you write the lexical grammar as regexes, they generate the scanner. Worth skimming to see the same maximal-munch and longest-match rules stated as tool guarantees.
- **Abelson & Sussman, *SICP*** — notably *doesn't* have a lexing chapter: Scheme's syntax is so uniform that `read` gets s-expressions almost for free. Realizing *why* SICP can skip what cost us a whole rung is its own little lesson about syntax design.

## Check yourself

1. Define lexeme, token type, and token, and explain why the parser cares about types while the interpreter cares about values.
2. State the maximal munch rule and use it to explain how `letx`, `<=`, and `orchid` are each lexed.
3. Why must keyword classification happen *after* the identifier is fully scanned, not during? Give a concrete input that breaks the other order.
4. Your rung-3 parser reports a syntax error on the valid program `if (x >= 3) print x;`. Name two lexer bugs from this lesson that could cause that, and how you'd distinguish them from the token dump.
5. What are the only two lexical errors in our tiny language, and what should the lexer do after finding one?

<details><summary>Answers</summary>

1. The **lexeme** is the raw source substring (`10`); the **token type** is its category (`NUMBER`); the **token** bundles type + lexeme + converted value + line. The parser makes structural decisions ("declaration or expression?") purely from the type sequence, never re-reading characters; the interpreter needs the actual runtime value (the number 10), which the lexer converted once so nobody downstream re-parses digit strings.
2. Maximal munch: when multiple tokens could match at the current position, the longest match wins. `letx` — identifier rules can match all four characters, which beats the three-character keyword `let`, so it's one `IDENTIFIER`. `<=` — the two-character operator beats `<` alone, so it's one `LESS_EQUAL`. `orchid` — six identifier characters beat the two-character keyword `or`, so it's one `IDENTIFIER`.
3. Because keyword-vs-identifier is decided by the *complete* lexeme, and mid-scan you don't yet know where the lexeme ends. If you classify on `l`-`e`-`t` seen so far, the input `letter` wrongly lexes as `LET` + `IDENTIFIER(ter)`. Correct order: munch maximally, then look the finished lexeme up in the keyword table.
4. (a) First-match-instead-of-longest on operators: `>=` emitted as `GREATER` then `EQUAL`, so the parser sees `x > = 3`. In the token dump you'd see two operator tokens where one belongs. (b) Off-by-one consumption at a token boundary (consuming the char that ended the previous token): a character goes missing from a following token, so the dump shows a mangled lexeme like `IDENTIFIER(rint)` or a swallowed paren. Both are visible immediately in the token dump — which is why the dump-tokens driver is worth keeping.
5. An unexpected character (one that can't start any token, like `@`) and an unterminated string. In both cases: report the error with its line number to stderr, set the had-error flag, and *continue scanning* so all lexical errors in the file surface in one run; the caller checks the flag before handing tokens to the parser.

</details>

## TL;DR

- The lexer turns a **character stream into a token stream** — spelling only, zero grammar; it will happily tokenize structural nonsense.
- A **token** = type + lexeme + optional converted value + line number; the parser consumes types, the interpreter consumes values, errors use lexeme + line.
- The whole machine is one loop: skip whitespace/comments, then dispatch on the **first character** of the next token.
- **Maximal munch**: longest match wins — `letx` is one identifier, `<=` is one operator; this is the rule that resolves every "where does the word end?" ambiguity.
- **Keywords are checked after the munch**, by table lookup on the finished lexeme — never mid-scan.
- At most **two characters of lookahead** (`peek`, `peekNext`) suffice, because lexical grammars are kept deliberately simple (regular).
- Only two lexical errors exist here: unexpected character and unterminated string — **report, flag, keep scanning**.
- Emit a synthetic **EOF token** so the parser never bounds-checks.
- Artifact: `lexer.js` for the tiny language, proven against a hand-checked gauntlet file — rung 3's parser consumes exactly these tokens.
