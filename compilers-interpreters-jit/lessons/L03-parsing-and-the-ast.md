# Parsing and the AST
> Turn the flat token stream into the program's true tree structure with a grammar you can read and a recursive-descent parser you can write by hand.

**Tier:** 3/10 - Parser Builder | **Lesson handle:** `parsing-and-the-ast`

## Intuition

The lexer gave you words. Parsing gives you sentences — and, crucially, *sentence structure*.

Consider the English sentence "the old man the boats." Every word is a valid English word; a lexer would pass it happily. But your brain initially mis-parses it: it wants "the old man" to be a noun phrase, then hits "the boats" and has nowhere to go. The correct parse is that "the old" is the noun ("old people") and "man" is the *verb* ("to man the boats"). Same words, radically different structure, radically different meaning.

Source code has the same property. The token stream `1 - 2 - 3` could in principle mean `(1 - 2) - 3` (which is `-4`) or `1 - (2 - 3)` (which is `2`). The tokens don't tell you which. The *grammar* does — subtraction is left-associative, so it's `(1 - 2) - 3`. A parser is the machine that takes a flat sequence of tokens and recovers the one structure the grammar says it has, or reports an error if no such structure exists.

The output is a tree, because expression and statement structure *is* a tree: operators have operands, which may themselves be operations. `1 + 2 * 3` isn't a list of five tokens — it's a `+` node whose left child is `1` and whose right child is a `*` node holding `2` and `3`. That tree — the **abstract syntax tree (AST)** — is the first data structure in the pipeline that actually captures what the program *means*. Everything downstream — the tree-walking interpreter in Lesson 4, the bytecode compiler in Lesson 5, and conceptually even TurboFan's optimizing pipeline — consumes structure, not text. Parsing is where structure is born.

## What's actually happening

### Grammars: the spec for structure

A **context-free grammar** (CFG) is a set of rules describing every string of tokens that counts as a valid program, and — implicitly — the tree structure of each one. Each rule (a **production**) says "this kind of thing expands into this sequence of other things." Names of rules are **nonterminals**; actual tokens are **terminals**.

Here's the expression grammar for our tiny language, in the EBNF-ish notation Nystrom uses in *Crafting Interpreters* (`*` means zero-or-more, `|` means alternatives, `?` means optional):

```
expression → equality ;
equality   → comparison ( ( "!=" | "==" ) comparison )* ;
comparison → term ( ( ">" | ">=" | "<" | "<=" ) term )* ;
term       → factor ( ( "-" | "+" ) factor )* ;
factor     → unary ( ( "/" | "*" ) unary )* ;
unary      → ( "!" | "-" ) unary | primary ;
primary    → NUMBER | STRING | "true" | "false" | "nil"
           | IDENTIFIER | "(" expression ")" ;
```

Read `term → factor ( ( "-" | "+" ) factor )*` as: "a term is a factor, followed by zero or more (plus-or-minus, factor) pairs." So `1 + 2 - 3` is one term containing three factors.

Two things are hiding in this grammar's shape, and they're the whole trick:

**Precedence is encoded by layering.** Notice the chain: `equality` is built from `comparison`s, which are built from `term`s, which are built from `factor`s, and so on down to `primary`. Each rule only ever references rules of *higher* precedence beneath it. That means a `*` can live *inside* an operand of `+`, but a bare `+` can never live inside an operand of `*` without parentheses. When you parse `1 + 2 * 3`, the `term` rule parses `1` as its first factor, sees `+`, then parses its next factor — and the `factor` rule greedily consumes `2 * 3` as a unit. Multiplication binds tighter *because it lives lower in the grammar*, closer to the atoms. Nobody writes an `if (op == '*') ...` precedence check anywhere; the stratification does it.

**Associativity is encoded by the loop (or the recursion).** `( ( "-" | "+" ) factor )*` is a flat repetition. When we implement it as a loop that repeatedly wraps the accumulated result as the *left* operand of a new node, we get left-associativity: `1 - 2 - 3` becomes `(- (- 1 2) 3)`. Contrast `unary → ( "!" | "-" ) unary | primary` — that rule references *itself* on the right, so `!!x` nests rightward: `(! (! x))`. Right-recursive rule, right-associative operator. (When our language grows assignment, `a = b = c` will use the same right-recursive shape, because assignment is right-associative.)

> **Common misconception:** "The parser decides precedence when it sees the operators, by comparing their priority numbers at runtime." In a recursive-descent parser there is no priority table and no comparison — precedence is *frozen into the call structure of the grammar*. `term()` calls `factor()`, never the reverse (except through the parenthesized-expression escape hatch in `primary`). If your mental model has the parser "deciding," you'll be confused the first time you trace one; if your model is "each rule is a floor of a building and tokens fall to the lowest floor that accepts them," the trace becomes obvious. (There *is* a real technique that uses priority numbers at parse time — Pratt / operator-precedence parsing, which Nystrom uses for clox — but classic recursive descent is not it.)

### Parse trees vs. ASTs

If you followed the grammar literally, `1 + 2` would produce a tower: an `expression` node containing an `equality` node containing a `comparison` node containing a `term` node containing two `factor`s each containing a `unary` containing a `primary`... That fully faithful tree is the **parse tree** (or concrete syntax tree). It's what the grammar formally derives, and it's almost useless — most nodes are single-child pass-throughs that exist only to encode precedence, which has already done its job by the time the tree exists.

The **abstract** syntax tree throws all that away. `1 + 2` is just:

```
Binary(op: '+', left: Literal(1), right: Literal(2))
```

Three nodes. No `equality`, no `factor`, no parentheses nodes either — `(1 + 2) * 3` keeps no record of the parens, because the tree *shape* already says the addition happens first. The AST keeps exactly the structure that later stages need and nothing else. This is why it's called abstract: it abstracts away the syntactic scaffolding.

Our tiny language needs a small zoo of node types. For expressions: `Literal`, `Grouping` is optional (many ASTs skip it; Nystrom keeps it and so will we, because it makes the printer clearer and costs one tiny class), `Unary`, `Binary`, `Variable`. For statements: `ExpressionStmt`, `PrintStmt`, `VarDecl`, `Block`. In JavaScript we don't need classes with visitors — plain tagged objects work fine:

```js
{ type: 'Binary', op: '+', left: {...}, right: {...} }
```

```mermaid
graph TD
    A["Binary  op: -"] --> B["Binary  op: +"]
    A --> C["Binary  op: *"]
    B --> D["Literal 1"]
    B --> E["Literal 2"]
    C --> F["Literal 3"]
    C --> G["Unary  op: -"]
    G --> H["Literal 4"]
```

**The AST for `1 + 2 - 3 * -4`: precedence and associativity are now *shape* — the outer node is the last, loosest operation, and every question about evaluation order is answered by parent-child structure alone.**

Note what the diagram shows: the root is `-` (the *last* operation to run, because left-associativity made it the outermost wrap), `*` grabbed `3` and `-4` before `+`/`-` could, and unary minus nested inside multiplication because `unary` sits below `factor` in the grammar.

### Recursive descent: the grammar, transliterated

**Recursive descent** is the technique of turning each grammar rule into one function, where alternatives become `if`/`switch`, repetition becomes `while`, and rule references become function calls. It's called "descent" because it walks *down* the grammar from the coarsest rule toward the atoms, and "recursive" because rules refer to each other (and to themselves) cyclically — `primary` can loop back up to `expression` through parentheses, which is exactly how `(1 + 2) * 3` works.

It is a **top-down, predictive** parser: at each point it decides what to do by peeking at the current token (one token of lookahead is enough for our grammar — it's LL(1)-ish in spirit, though hand-written parsers cheat freely when they need to). It's the technique behind many production front ends — GCC's C++ parser and V8's JavaScript parser are hand-written recursive descent — precisely because it's fast, debuggable with an ordinary stack trace, and gives you total control over error messages.

The parser object holds the token array and a cursor, exactly like the lexer held the character array and a cursor. One rung up the ladder, same skeleton:

```js
class Parser {
  constructor(tokens) { this.tokens = tokens; this.current = 0; }

  peek()      { return this.tokens[this.current]; }
  previous()  { return this.tokens[this.current - 1]; }
  isAtEnd()   { return this.peek().type === 'EOF'; }
  advance()   { if (!this.isAtEnd()) this.current++; return this.previous(); }
  check(type) { return !this.isAtEnd() && this.peek().type === type; }

  match(...types) {            // if next token is one of these, consume it
    for (const t of types) {
      if (this.check(t)) { this.advance(); return true; }
    }
    return false;
  }

  consume(type, message) {     // demand a specific token or die loudly
    if (this.check(type)) return this.advance();
    throw new ParseError(this.peek(), message);
  }
}
```

Now the rules. Watch how mechanically each production becomes code:

```js
  expression() { return this.equality(); }

  equality() {
    let expr = this.comparison();
    while (this.match('BANG_EQUAL', 'EQUAL_EQUAL')) {
      const op = this.previous();
      const right = this.comparison();
      expr = { type: 'Binary', op: op.lexeme, left: expr, right };
    }
    return expr;
  }

  comparison() {
    let expr = this.term();
    while (this.match('GREATER', 'GREATER_EQUAL', 'LESS', 'LESS_EQUAL')) {
      const op = this.previous();
      const right = this.term();
      expr = { type: 'Binary', op: op.lexeme, left: expr, right };
    }
    return expr;
  }

  term() {
    let expr = this.factor();
    while (this.match('MINUS', 'PLUS')) {
      const op = this.previous();
      const right = this.factor();
      expr = { type: 'Binary', op: op.lexeme, left: expr, right };
    }
    return expr;
  }

  factor() {
    let expr = this.unary();
    while (this.match('SLASH', 'STAR')) {
      const op = this.previous();
      const right = this.unary();
      expr = { type: 'Binary', op: op.lexeme, left: expr, right };
    }
    return expr;
  }

  unary() {
    if (this.match('BANG', 'MINUS')) {
      const op = this.previous();
      return { type: 'Unary', op: op.lexeme, operand: this.unary() };
    }
    return this.primary();
  }

  primary() {
    if (this.match('NUMBER', 'STRING')) return { type: 'Literal', value: this.previous().literal };
    if (this.match('TRUE'))  return { type: 'Literal', value: true };
    if (this.match('FALSE')) return { type: 'Literal', value: false };
    if (this.match('NIL'))   return { type: 'Literal', value: null };
    if (this.match('IDENTIFIER')) return { type: 'Variable', name: this.previous().lexeme };
    if (this.match('LEFT_PAREN')) {
      const expr = this.expression();
      this.consume('RIGHT_PAREN', "Expect ')' after expression.");
      return { type: 'Grouping', expr };
    }
    throw new ParseError(this.peek(), 'Expect expression.');
  }
```

Look at the left-associativity mechanism in `term()`: each loop iteration takes the *entire tree built so far* and makes it the `left` of a new node. That is the `(1-2)-3` shape, produced by a `while` loop, no recursion needed. And look at `unary()`: it calls *itself* for the operand, so `--x` nests rightward. Loop for left-assoc, self-recursion for right-assoc — that's the whole rule.

Trace `2 * (1 + 3)` and the call structure *is* the derivation:

```mermaid
sequenceDiagram
    participant E as expression/…/term
    participant F as factor
    participant U as unary/primary
    participant E2 as expression (inner)
    E->>F: parse a factor
    F->>U: parse operand → Literal 2
    U-->>F: 2
    Note over F: sees STAR, loops
    F->>U: parse right operand
    U->>E2: '(' → recurse to top!
    E2-->>U: Binary(+, 1, 3)
    Note over U: consume ')'
    U-->>F: Grouping(1+3)
    F-->>E: Binary(*, 2, Grouping(1+3))
```

**The parenthesis in `primary` is a wormhole back to the top of the grammar — that single recursive edge is what lets expressions nest to any depth.**

### Why not just… other ways?

Recursive descent has one classic landmine: **left recursion**. The "natural" grammar rule `term → term "+" factor` (a term is a term plus a factor) transliterates into `term() { this.term(); ... }` — infinite recursion, instant stack overflow, before consuming a single token. That's why our grammar uses the `factor ( "+" factor )*` repetition form instead: same language, same left-leaning trees (thanks to the loop), no left recursion. Bottom-up parsers (LR, LALR — the yacc/bison family) handle left recursion natively and accept a strictly larger class of grammars, but you don't write them by hand; a generator writes a table-driven automaton for you. The industry has drifted heavily toward hand-written recursive descent anyway, because error recovery and diagnostics — the things users actually feel — are much easier to craft by hand. There's also **Pratt parsing** (top-down operator precedence), which collapses the whole `equality`→…→`factor` tower into one loop plus a table of binding powers; it shines when you have dozens of operators. Nystrom covers it in the clox half of *Crafting Interpreters*. For six precedence levels, the tower is clearer, so we use the tower.

### Statements and error recovery

Expressions alone don't make a language. The statement grammar sits *above* the expression grammar:

```
program    → declaration* EOF ;
declaration→ varDecl | statement ;
varDecl    → "var" IDENTIFIER ( "=" expression )? ";" ;
statement  → printStmt | block | exprStmt ;
printStmt  → "print" expression ";" ;
block      → "{" declaration* "}" ;
exprStmt   → expression ";" ;
```

Statements introduce the parser's second job: **surviving errors**. When `primary()` finds garbage, throwing away the whole file after reporting one error makes for a miserable tool — real compilers report *many* errors per run. The standard hand-rolled technique is **panic-mode recovery with synchronization**: on error, throw an exception to unwind out of whatever half-parsed rule you're in, catch it at the statement level, then *synchronize* — discard tokens until you reach something that looks like a statement boundary (a `;` behind you, or a keyword like `var`/`print`/`if` ahead of you) — and resume parsing the next statement fresh.

```js
  parse() {                       // program → declaration* EOF
    const statements = [];
    while (!this.isAtEnd()) {
      const stmt = this.declaration();   // catches & synchronizes inside
      if (stmt) statements.push(stmt);
    }
    return statements;
  }

  declaration() {
    try {
      if (this.match('VAR')) return this.varDeclaration();
      return this.statement();
    } catch (e) {
      if (!(e instanceof ParseError)) throw e;
      this.errors.push(e);
      this.synchronize();
      return null;
    }
  }

  synchronize() {
    this.advance();
    while (!this.isAtEnd()) {
      if (this.previous().type === 'SEMICOLON') return;
      switch (this.peek().type) {
        case 'VAR': case 'PRINT': case 'IF':
        case 'WHILE': case 'FUN': case 'RETURN':
          return;
      }
      this.advance();
    }
  }
```

Synchronization is a heuristic, not a proof — after an error the parser may misread a few tokens and emit one or two *cascade errors* that aren't real. That's an accepted tradeoff; the goal is "report most of the real errors, few fake ones," not perfection.

```mermaid
flowchart TD
    A[Parse next declaration] --> B{ParseError thrown?}
    B -- no --> C[Append stmt to program] --> A
    B -- yes --> D[Record error message]
    D --> E[Discard tokens until ; behind\nor stmt keyword ahead]
    E --> A
```

**Panic-mode recovery: one bad statement costs you that statement, not the rest of the file.**

## The workflow (copy this)

The order matters: grammar first, on paper, before any code. Writing parser code against a grammar you haven't pinned down is how you end up with a parser that encodes precedence three different ways in three places.

1. **Write the grammar in EBNF, comment-block it at the top of `parser.js`.** One precedence level per rule, loosest at the top, atoms at the bottom. → *Verify:* hand-derive `1 + 2 * 3` on paper from the grammar; the derivation should force `*` deeper than `+` with no judgment calls on your part.
2. **Check for left recursion.** Scan every rule: does any alternative start with the rule's own name (directly or through a chain)? Rewrite as `operand ( op operand )*`. → *Verify:* no rule's first symbol reaches itself.
3. **Define AST node shapes** — one plain-object shape per construct, `type` tag plus payload fields. Keep the token (or at least its line number) on nodes; you will want it for error messages in Lesson 4. → *Verify:* you can write the node for `-x * 3` by hand.
4. **Build the parser skeleton:** token array, cursor, and the five helpers (`peek`, `advance`, `check`, `match`, `consume`). → *Verify:* unit-test `match` consumes on hit and doesn't on miss.
5. **Transliterate rules top-down**, one function per rule, testing each level as you go: get `primary` working on literals, then `unary`, then `factor`… → *Verify at each level:* parse an input that exercises just that level and inspect the tree.
6. **Write the AST printer** (parenthesized prefix form, next section) — this is your microscope for everything after. → *Verify:* `1 + 2 * 3` prints `(+ 1 (* 2 3))`.
7. **Add statements and synchronization.** → *Verify:* a file with a syntax error in statement 2 of 4 still reports the error *and* parses statements 3 and 4.
8. **Throw your Lesson 2 torture inputs at it**, plus new structural ones: deep nesting `((((1))))`, mixed associativity `1-2-3+4`, chained unary `!!-x`, and every malformed thing you can think of: `(1 + 2`, `1 + + 2`, `var = 5;`, a stray `)`. → *Verify:* every valid input has the tree you predicted *before* running; every invalid input produces an error naming the right token, never a crash or a silent wrong tree.

## Produce the artifact

**Build `parser.js` + `astprint.js` for the tiny language, with a written test transcript.** This extends the Lesson 2 repo; the lexer's token stream is your input.

Requirements:

1. **Full expression grammar** as given above: equality, comparison, term, factor, unary, primary, grouping, plus `Variable` for identifiers.
2. **Statements:** `var` declarations (with optional initializer), `print` statements, expression statements, and `{ }` blocks. `parse()` returns an array of statement nodes.
3. **AST printer** that renders any tree in parenthesized prefix notation — `print 1 + 2 * 3;` renders as `(print (+ 1 (* 2 3)))`. Twenty lines, and it's the single highest-leverage debugging tool you'll build in this guide: Lessons 4 and 5 both start from "print the tree, then make the next stage agree with it."
4. **Error recovery:** panic-mode with `synchronize()`. Errors carry the offending token's line and lexeme.
5. **The transcript** (`tests/parse-transcript.md`): at least 12 inputs. For each, write down the tree you *expect* (prefix form) **before** running, then paste actual output. Must include: one input proving `*` beats `+`; one proving `-` is left-associative (`8-4-2` → `(- (- 8 4) 2)`, i.e. 2, not 6); one proving unary right-associativity; one proving parens override precedence; three malformed inputs showing recovery (multiple errors from one file); and this ambiguity probe: `-3 * 4` — is it `(* (- 3) 4)` or `(- (* 3 4))`? Predict from the grammar, then check. (The grammar says `unary` is below `factor`, so the negation binds to `3` alone: `(* (- 3) 4)`. If you predicted that from the rule stack without running it, the rung is yours.)

**Definition of done:** a teammate could pipe any tiny-language source through `lex → parse → astprint` and see the program's structure; wrong programs produce per-statement errors, not crashes; and your transcript shows predictions matching outputs, including at least one prediction you got wrong initially and corrected (if you got all 12 right first try, add harder cases until something surprises you — the surprise is the learning).

## Pitfalls

- **Left recursion by transliteration.** You write the associativity-natural rule `term → term "+" factor` directly into code and blow the stack on the first token. Always convert to the loop form; get left-associativity from the "wrap the accumulated expr as left child" pattern, not from grammar left recursion.
- **Encoding precedence twice.** Half the levels in the grammar tower, plus an ad-hoc `if (nextOpBindsTighter())` check in code "just to be safe." Now you have two sources of truth and they will disagree. The tower alone is sufficient; delete the checks.
- **Confusing the parse tree with the AST.** Building a node per grammar rule gives you towers of single-child `Equality → Comparison → Term…` wrappers that every later stage must tediously skip. The grammar rules are *instructions for the parser*, not node types. Emit only meaningful nodes.
- **`match` vs `consume` confusion.** `match` is *optional* ("if there's a `+` here, take it"); `consume` is *mandatory* ("there had better be a `)` here"). Using `match` where you need `consume` silently swallows syntax errors — `(1 + 2` parses "fine" and the missing paren surfaces as a bizarre error three statements later.
- **Forgetting the token position on AST nodes.** The parser is the last stage that knows line numbers cheaply. If nodes don't carry them, Lesson 4's runtime errors become "type error: somewhere." Stash `line` (or the whole token) on every node now.
- **Synchronizing too eagerly or not at all.** No synchronization → one typo produces 40 cascade errors. Synchronizing to the very next token → you re-enter the error state immediately and loop. Statement boundaries (semicolons, statement keywords) are the sweet spot.
- **Testing only valid inputs.** A parser's quality is mostly its behavior on *invalid* input — that's what users feed it all day. Half your test transcript should be malformed programs.

## Terms used

- **Context-free grammar (CFG):** a set of production rules defining which token sequences are valid and what structure they have.
- **Production / nonterminal / terminal:** one grammar rule / a rule name that expands further / an actual token that appears in the input.
- **Precedence:** which operator binds tighter (`*` over `+`); encoded by the layering of grammar rules.
- **Associativity:** how same-precedence operators group (`1-2-3` → left: `(1-2)-3`); encoded by loop-and-wrap (left) or self-recursion (right).
- **Parse tree (concrete syntax tree):** the tree that follows the grammar literally, one node per rule application; mostly scaffolding.
- **Abstract syntax tree (AST):** the condensed tree keeping only semantically meaningful structure; the pipeline's central data structure.
- **Recursive descent:** top-down parsing technique — one function per grammar rule, lookahead decides alternatives.
- **Lookahead:** the not-yet-consumed token(s) the parser peeks at to decide what to do; ours uses one.
- **Left recursion:** a rule whose expansion begins with itself; fatal to recursive descent, rewritten as repetition.
- **Panic-mode recovery / synchronization:** on error, unwind to a statement boundary, discard tokens to a likely-safe point, resume; enables multiple errors per run.
- **Pratt parsing:** an alternative top-down technique using per-operator binding powers instead of a rule tower; used in clox.

## Going deeper

- **Robert Nystrom, *Crafting Interpreters*** — chapters "Representing Code" (context-free grammars, AST design, the parse-tree-vs-AST distinction) and "Parsing Expressions" (this exact recursive-descent tower, plus panic-mode recovery); later, "Compiling Expressions" in the clox half presents the Pratt-parsing alternative. This lesson is deliberately close to jlox's parser so the book can be your second pass.
- **Abelson & Sussman, *Structure and Interpretation of Computer Programs*, ch. 4** — instructive by contrast: the metacircular evaluator has almost *no* parser, because Lisp programmers write the AST directly as parenthesized lists. Seeing a language where parsing nearly vanishes sharpens your sense of what parsing is *for*.
- **Aho, Lam, Sethi & Ullman, *Compilers: Principles, Techniques, and Tools* (the Dragon Book), chs. 2 & 4** — the formal treatment: grammar classes, FIRST/FOLLOW sets, LL vs LR, table-driven parsing. Reference material, not a first read.
- **Vaughan Pratt, "Top Down Operator Precedence" (1973)** — the original Pratt-parsing paper; Nystrom's blog post "Pratt Parsers: Expression Parsing Made Easy" is the friendly modern rendition.

## Check yourself

1. In the grammar tower, `factor` (which handles `*` and `/`) sits *below* `term` (which handles `+` and `-`). Explain, in terms of what the running parser actually does, why that placement makes `*` bind tighter than `+` in `1 + 2 * 3`.
2. Why does the "natural" rule `term → term "+" factor` crash a recursive-descent parser, and what's the standard rewrite? How do you still get a left-leaning tree from the rewrite?
3. Your parser produced `(- 1 (- 2 3))` for `1 - 2 - 3`. What does that tree evaluate to, what should it evaluate to, and which specific implementation mistake produces this shape?
4. What's the difference between a parse tree and an AST, and give one concrete piece of information the AST deliberately throws away.
5. Describe panic-mode recovery: what triggers it, what "synchronizing" means concretely, and why we accept that it sometimes reports errors that aren't real.

<details><summary>Answers</summary>

1. `term()` parses `1` via `factor()`, sees `+`, and calls `factor()` for the right operand. `factor()` doesn't just grab `2` — it runs its own loop, sees `*`, and consumes `2 * 3` as a complete unit before returning. So the `*` node is fully built *inside* the recursive call and comes back as a finished subtree, which `term()` installs as the right child of `+`. Lower in the tower = parsed deeper in the call stack = deeper in the tree = binds tighter.
2. `term()` would begin by calling `this.term()` before consuming any token — infinite recursion, stack overflow. The rewrite is repetition: `term → factor ( "+" factor )*`, implemented as a loop. Left-leaning trees come from the wrapping pattern inside the loop: each iteration builds a new Binary node whose *left* child is the entire expression accumulated so far.
3. `(- 1 (- 2 3))` = `1 - (-1)` = `2`; correct is `(1-2)-3` = `-4`. That right-leaning shape comes from implementing the rule with self-recursion for the right operand — e.g. `term() { let l = factor(); if (match(PLUS/MINUS)) return Binary(op, l, this.term()); }` — instead of a loop that wraps leftward. Recursion on the rule itself gives right-associativity; the loop gives left.
4. The parse tree records every grammar-rule application, including single-child pass-through nodes (`equality → comparison → term → …`) whose only job was encoding precedence during parsing. The AST keeps only meaningful nodes. Concrete discards: the pass-through rule nodes, and parentheses — `(1+2)*3`'s grouping survives only as tree shape (mostly; a lightweight `Grouping` node is an optional convenience).
5. Triggered when the parser demands a token that isn't there (`consume` fails) or finds no valid alternative (`primary` falls through). It throws, unwinding out of the half-parsed statement to the `declaration()` catch. Synchronizing = discarding tokens until just past a `;` or just before a statement keyword (`var`, `print`, `if`…), then resuming with the next statement. Because the parser guesses where the "next statement" starts, a bad guess can misparse a few tokens and emit cascade errors — accepted, because reporting many real errors per run beats stopping at the first one.

</details>

## TL;DR

- Parsing recovers the tree structure a flat token stream implies; the AST is that tree with all syntactic scaffolding removed — the first artifact that captures meaning.
- A grammar's *layering* encodes precedence: each rule references only tighter-binding rules below it; `*` beats `+` because `factor` sits below `term`.
- Associativity is mechanical: loop-and-wrap-left for left-associative operators, self-recursion for right-associative ones.
- Recursive descent = one function per rule; alternatives → `if`, repetition → `while`, rule reference → call. It's what V8 and GCC use, hand-written.
- The parenthesis in `primary` recursing back to `expression` is the single edge that enables arbitrary nesting.
- Left recursion (`term → term + factor`) kills recursive descent instantly; rewrite as repetition.
- `match` = optional consume; `consume` = mandatory-or-error. Mixing them up swallows syntax errors.
- Error recovery is panic-mode: throw, catch at the statement level, discard to a statement boundary, continue — many errors per run, occasional cascades accepted.
- Artifact: `parser.js` + `astprint.js` + a prediction-first test transcript; `8-4-2` must print `(- (- 8 4) 2)` and `-3 * 4` must print `(* (- 3) 4)`.
- The AST printer is your microscope for Lessons 4-5; the tree it shows is exactly what the interpreter walks and the bytecode compiler flattens.
