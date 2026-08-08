Compilers Interpreters Jit. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/high-level-lesson.md)
5. [Source To Execution](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/lessons/L01-source-to-execution.md)
6. [Lexing Tokens](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/lessons/L02-lexing-tokens.md)
7. [Parsing And The Ast](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/lessons/L03-parsing-and-the-ast.md)
8. [Tree Walking Interpreter](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/lessons/L04-tree-walking-interpreter.md)
9. [Bytecode And The Vm](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/lessons/L05-bytecode-and-the-vm.md)
10. [Jit Tiers And Osr](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/lessons/L06-jit-tiers-and-osr.md)
11. [The V8 Pipeline](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/lessons/L07-the-v8-pipeline.md)
12. [Hidden Classes Inline Caches](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/lessons/L08-hidden-classes-inline-caches.md)
13. [Deoptimization](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/lessons/L09-deoptimization.md)
14. [Aot Vs Jit And Benchmarks](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/lessons/L10-aot-vs-jit-and-benchmarks.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/compilers-interpreters-jit/dictionary.md)


Part 1. Index.

Compilers, Interpreters & JIT.
From "your program is just a string" to reading V8 deopt logs, a 10 rung ladder through lexing, parsing, interpretation, bytecode VMs, and the JIT machinery that makes dynamic languages fast.
Rubric
Concepts
Dictionary
High Level Lesson

Lessons.


Part 2. Rubric.

Rate Yourself 1 10, Compilers, Interpreters and JIT.

Read each level top to bottom. Your level is the highest rung where every descriptor is true without looking anything up. Be honest, the ladder only works if you start on the rung you're actually standing on.

Level 1, First Principles.
You can explain, in one paragraph, the difference between a compiler and an interpreter.
You know that "JavaScript is interpreted" and "C is compiled" are simplifications, even if you can't yet say why.
You can name at least two stages code passes through between source text and execution (e.g. "it gets parsed, then run").

Level 2, Lexer Builder.
You can define token, lexeme, and lexer without notes.
Given a line like, you can write out the token stream by hand.
You could write a working lexer for a small language (numbers, identifiers, operators, keywords) in an afternoon.
You know why lexing is separate from parsing (and could argue the tradeoff).

Level 3, Parser Builder.
You can sketch the AST for and explain why binds tighter.
You can explain what a grammar is and read simple BNF style rules.
You could hand write a recursive descent parser for expressions with correct precedence and associativity.
You know what a syntax error actually is: input the grammar can't derive.

Level 4, Interpreter Author.
You have written (or could write, unaided) a tree walking interpreter: evaluate an AST with an environment for variables and scopes.
You can explain how nested scopes and variable shadowing work via environment chains.
You can explain the idea of a metacircular evaluator (SICP ch. 4): an evaluator for a language written in that language, built from eval and apply.
You can say concretely why tree walking is slow (pointer chasing, per node dispatch overhead).

Level 5, VM Builder.
You can explain what bytecode is and why compiling an AST to bytecode beats walking the tree.
You can hand trace a stack machine executing something like.
You know the difference between a stack machine and a register machine and one reason to pick each.
You could write a small bytecode compiler + VM dispatch loop for the interpreter from Level 4.

Level 6, JIT Literate.
You can explain what a JIT compiler is and why runtimes use tiers (fast to start vs fast to run).
You can explain how a runtime decides a function is "hot" (invocation counters, profiling).
You can explain on stack replacement: swapping to optimized code in the middle of a running loop, and why it's needed at all.
You understand that optimized code is built on speculation about types and shapes.

Level 7, V8 Navigator.
You can name V8's execution tiers in order, Ignition, Sparkplug, Maglev, TurboFan, and say qualitatively what each does.
You can describe the journey of a function: parsed once, interpreted as bytecode, promoted through tiers as it gets hot.
You can explain why Sparkplug exists even though Ignition and TurboFan already did (cheap baseline machine code without optimization cost).
You can explain why type feedback collected in lower tiers is the fuel for the higher tiers.

Level 8, Shape Whisperer.
You can explain hidden classes / shapes: how the engine gives dynamic objects a structure it can rely on.
You can explain inline caches and the monomorphic becomes polymorphic becomes megamorphic progression at a call or property site.
You can look at two object literals and say whether they share a shape, and why property insertion order matters.
You write and review code with shape stability in mind (consistent constructors, no ad hoc property addition on hot paths), and know when it doesn't matter.

Level 9, Deopt Detective.
You can explain deoptimization: the engine throwing away optimized code when a speculation fails, and falling back to a lower tier.
You can list concrete deopt/slowdown triggers: type unstable variables, megamorphic sites, changing an object's shape mid flight.
You can use engine tooling (e.g., profiler output) to find where and why deopts happen in real code.
You can distinguish "this deopt matters" from "this deopt is noise" in a production profile.

Level 10, Performance Architect.
You can argue AOT vs JIT for a concrete system (CLI tool vs long running server vs mobile app) with real tradeoffs: startup, warmup, peak throughput, memory, predictability.
You can explain at least three specific ways microbenchmarks lie (dead code elimination, unrealistically monomorphic call sites, measuring warmup vs steady state) and design a benchmark that avoids them.
Given a performance claim about "the JIT" or "interpreted languages", you can tell whether it's true, outdated, or benchmark shaped fiction.
You can decide when engine sympathy micro tuning is worth it and when algorithmic or architectural change dominates, and you're usually right.


Part 3. Concepts.

The Route Up, Compilers, Interpreters and JIT.

Ten rungs from "code just runs somehow" to architect level judgment about how it runs, how fast, and why. The running artifact is a tiny interpreter you build rung by rung (Nystrom's Crafting Interpreters is the canon here): lexer at rung 2, parser at rung 3, tree walker at rung 4, bytecode VM at rung 5. From rung 6 up, you stop building and start reading the machines the pros built, chiefly V8.

Each rung assumes only the rungs below it.

Rung 1, First Principles.

Concepts: what a compiler is, what an interpreter is, why the line between them is blurry; the pipeline overview, source text becomes tokens becomes AST becomes bytecode/machine code becomes execution; "compiled vs interpreted" is a property of implementations, not languages.

Handle: Every program is just text until something translates it, the only question is when and how often the translation happens.

Lesson: L01, From Source Text to Execution

Rung 2, Lexer Builder.

Concepts: tokens, lexemes, token types; scanning character by character; keywords vs identifiers; literals; skipping whitespace and comments; maximal munch; lexical errors. Artifact: the lexer for our tiny language.

Handle: The lexer turns a stream of characters into a stream of words, it does spelling, not grammar.

Lesson: L02, Lexing: Text into Tokens

Rung 3, Parser Builder.

Concepts: grammars and production rules (informal BNF); the AST as the program's true structure; recursive descent; operator precedence and associativity; statements vs expressions; syntax errors and basic recovery. Artifact: a recursive descent parser producing an AST.

Handle: The parser does grammar: it turns a flat list of words into a tree that says who belongs to whom.

Lesson: L03, Parsing and the AST

Rung 4, Interpreter Author.

Concepts: tree walking evaluation; environments and scope chains; variable declaration, lookup, shadowing; functions and closures; the metacircular evaluator idea from SICP ch. 4 (eval/apply as the heart of every interpreter); why tree walking is slow. Artifact: a working tree walking interpreter, the tiny language now runs.

Handle: An interpreter is just eval and apply chasing each other around a tree, with an environment tagging along.

Lesson: L04, The Tree Walking Interpreter

Rung 5, VM Builder.

Concepts: bytecode as a compact, linear instruction format; compiling the AST to bytecode; stack machines vs register machines; the dispatch loop; constants tables; why bytecode wins over tree walking (locality, cheap dispatch). Artifact: bytecode compiler + stack VM for the tiny language.

Handle: Bytecode is the AST flattened into a to do list a dumb, fast loop can chew through.

Lesson: L05, Bytecode and the Virtual Machine

Rung 6, JIT Literate.

Concepts: JIT compilation; tiered execution (start fast, get fast); profiling and hotness counters; type feedback; speculative optimization; on stack replacement (entering optimized code mid loop); the interpreter as profiler for the compiler.

Handle: A JIT is a bet: "this code will keep behaving the way I've watched it behave", tiers decide how big a bet to place.

Lesson: L06, JIT Tiers and On Stack Replacement

Rung 7, V8 Navigator.

Concepts: the V8 pipeline qualitatively (per the V8 blog): Ignition (bytecode interpreter, collects feedback), Sparkplug (fast baseline compiler, no optimization), Maglev (mid tier optimizing compiler), TurboFan (top tier optimizing compiler); how a function is promoted and why each tier earns its place; lazy parsing/compilation.

Handle: V8 is four gearboxes bolted to one engine: each gear costs more to shift into and goes faster once you're in it.

Lesson: L07, The V8 Pipeline: Ignition to TurboFan

Rung 8, Shape Whisperer.

Concepts: hidden classes / shapes / maps, imposing static structure on dynamic objects; shape transitions and why property insertion order matters; inline caches at property and call sites; monomorphic becomes polymorphic becomes megamorphic; what shape stable code looks like in practice.

Handle: The engine secretly writes a class definition for every object you make, keep making the "same" object and it only has to write one.

Lesson: L08, Hidden Classes and Inline Caches

Rung 9, Deopt Detective.

Concepts: deoptimization, bailing out of optimized code when speculation fails; what breaks optimization: type unstable variables, megamorphic sites, mid flight shape changes; deopt loops; observing the engine (, profilers); judging which deopts matter.

Handle: Optimized code is a house of cards built on guesses, a deopt is the engine calmly picking the cards up and rebuilding smaller.

Lesson: L09, Deoptimization and What Breaks It

Rung 10, Performance Architect.

Concepts: AOT vs JIT tradeoffs (startup, warmup, peak throughput, memory, predictability) applied to real system types; why microbenchmarks lie, dead code elimination, warmup vs steady state, artificially monomorphic sites, unrealistic data; designing honest benchmarks; when engine sympathy is worth it vs when architecture dominates.

Handle: A microbenchmark measures the benchmark, not your program, the JIT optimizes exactly what you showed it, which is exactly what production won't look like.

Lesson: L10, AOT vs JIT and Why Microbenchmarks Lie


Part 4. High Level Lesson.

Compilers, Interpreters & JIT, The Full Ladder in One Lesson.

Every program you have ever run started life as plain text. Something turned that text into behavior, and the entire discipline of compilers, interpreters, and JITs is the study of when that translation happens, how many times it happens, and how much the translator is allowed to bet on what it has seen so far. This lesson walks the whole route: from characters to tokens to trees, from trees to bytecode, from bytecode to speculative machine code inside V8, and finally up to architect level judgment about AOT versus JIT and why microbenchmarks are professional liars. The canon underneath it: Nystrom's Crafting Interpreters for rungs one through five, the eval/apply idea from SICP chapter four at the heart of rung four, and the V8 team's own blog for rungs six through nine.

By the end you will be able to: explain why "compiled versus interpreted" is a property of implementations, not languages; describe every stage of the pipeline from source text to execution; build a mental lexer, parser, tree walker, and bytecode VM; explain what a JIT tier is, why engines have several, and how on stack replacement swaps code under a running loop; walk V8's four tier pipeline by name and purpose; explain hidden classes and inline caches well enough to write shape friendly code; diagnose deoptimization and know which deopts matter; and argue the AOT versus JIT tradeoff for a concrete system while explaining exactly why a ten line benchmark says nothing about production.

How to use this lesson: it is one self contained mini course, ten parts, one per rung of the ladder, each assuming only the rungs below it. Read it top to bottom once; afterward treat each part as a quiz surface, ask me to drill any part, go deeper, or role play an interview question against it.

The 10 Part Map.

Part 1, First Principles: From Source Text to Execution.

The Handle: Every program is just text until something translates it, the only question is when and how often the translation happens.

Start with the thing everyone "knows" that is wrong: languages are not compiled or interpreted. Implementations are. C is usually compiled ahead of time, but C interpreters exist. JavaScript was born interpreted, yet every modern JS engine compiles it to machine code while it runs. Python compiles to bytecode before interpreting it. The language is a specification of meaning; the implementation chooses a translation strategy, and the strategies form a spectrum, not two camps.

The spectrum is organized by one pipeline that essentially every implementation shares, whole or in part. First, lexing (also called scanning) turns the raw character stream into tokens, the words of the language. Second, parsing turns the flat token stream into an abstract syntax tree, or AST, a tree that captures the grammatical structure: which operator applies to which operands, which statements live inside which blocks. Third, some implementations stop there and execute the tree directly, a tree walking interpreter. Others keep translating: they flatten the AST into bytecode, a compact linear instruction list for an imaginary machine, and run it on a virtual machine, a loop that reads instructions and does what they say. Still others translate all the way to native machine code, either ahead of time (an AOT compiler like a C compiler, doing all translation before the program ever runs) or just in time (a JIT, translating hot pieces to machine code during execution, using what it observes at runtime to translate better).

So "when does translation happen?" has at least four answers: at build time (AOT), at load time (bytecode compilation when a file is first loaded), at run time on demand (JIT), or never fully (pure tree walking, where the "translation" is re done implicitly on every visit to every node). And "how often?" matters just as much: an AOT compiler translates once and commits forever; a JIT may translate the same function several times, each time with better information and bigger bets, that is the whole story of parts six through nine.

One more framing worth holding onto. Interpretation and compilation differ in what the translator produces. A compiler produces a program in a lower level language, output you run later. An interpreter produces behavior, it does the thing now. A bytecode VM blurs this beautifully: the front half compiles (source to bytecode), the back half interprets (bytecode to behavior). Most real systems are hybrids like this, and the hybrid is the point: each stage trades translation effort now against execution speed later.

Worked example. Trace through the pipeline. The lexer emits tokens: let, identifier x, equals, number, plus, number, semicolon. The parser builds a tree: a let declaration node whose initializer is a plus node with two number children. A tree walker would visit the plus node, recurse into both children, get 2 and 3, add them, and bind x to 5 in the environment. A bytecode compiler would instead emit something like: push constant 2, push constant 3, add, store into slot for x, and a dumb loop executes those four instructions. A JIT that has seen this line run ten thousand times might compile it down to a single machine instruction, or notice the operands are constants and fold it to "store 5" at compile time. Same text, four translation depths, identical meaning.

Self quiz:
Why is "Python is an interpreted language" a category error, and what would be the precise statement?
Name the four main stages of the pipeline from source text to execution, and say which stages a tree walking interpreter skips.
What is the fundamental difference between what a compiler produces and what an interpreter produces?

Part 2, Lexer Builder: Text into Tokens.

The Handle: The lexer turns a stream of characters into a stream of words, it does spelling, not grammar.

A lexer's job is deliberately small. It reads the source one character at a time and groups characters into tokens: the smallest meaningful units of the language. A token carries a type (NUMBER, IDENTIFIER, PLUS, LEFT PAREN, keyword LET), the lexeme (the exact substring of source it came from, like or count), usually a decoded literal value for numbers and strings, and a line number for error reporting. The lexer knows nothing about structure. It will happily tokenize without complaint, every word is spelled fine; the sentence is gibberish, and gibberish is the parser's department. Keeping that division sharp is what makes both components simple.

The mechanism is a loop with a cursor. Look at the current character and dispatch. Single character tokens are trivial: see, emit LEFT PAREN, advance. Some tokens need one character of lookahead: when you see, peek at the next character, if it is, consume both and emit BANG EQUAL; otherwise emit BANG alone. This is the rule of maximal munch: when two tokenizations are possible, take the longest one. is one less or equal token, never a less than followed by equals; likewise. Maximal munch is also why letter lexes as one identifier rather than the keyword let followed by ter, you keep consuming while characters qualify, and only then decide what you have.

That decision, keyword or identifier, is the classic lexer idiom. You cannot know let is a keyword until you have consumed the whole word, because it might continue into lettuce. So: consume the full run of alphanumeric characters, then check the finished lexeme against a keyword table. Present in the table, emit the keyword token; absent, emit IDENTIFIER. Numbers work similarly: consume digits, optionally a decimal point followed by more digits, then convert the lexeme to an actual numeric value stored on the token. Strings: see an opening quote, consume until the closing quote, and store the contents (minus quotes) as the literal value, hitting end of file first is a lexical error, an unterminated string.

Two categories of input produce no tokens at all. Whitespace is silently skipped, it exists only to separate tokens (in whitespace insensitive languages). Comments are skipped the same way: see two slashes, consume to the end of the line, emit nothing. This is why comments are truly free at runtime, they never survive the first stage of the pipeline. And lexical errors are rare and shallow, because so little can be misspelled: an unterminated string, or a character the language simply has no use for, like a stray. Good lexers report the error with its line number and keep scanning, so one typo yields one error rather than a cascade.

When the input is exhausted, the lexer appends a final EOF token. That small courtesy lets the parser check "am I at the end?" the same way it checks everything else, by looking at the current token's type, instead of special casing the end of input everywhere.

Worked example. Lex. The lexer emits: keyword WHILE (matched the whole word while, found it in the keyword table), LEFT PAREN, IDENTIFIER count, LESS EQUAL (saw, peeked, saw, munched both), NUMBER 10, RIGHT PAREN, LEFT BRACE, IDENTIFIER sum, EQUAL, IDENTIFIER sum, PLUS, IDENTIFIER count, SEMICOLON, RIGHT BRACE, and then the comment is consumed to end of line and vanishes, followed by EOF. Sixteen characters of structure, one comment gone, and every token stamped with line 1. Notice count and in: the whitespace around was skipped, but without it, lexes identically, maximal munch and the token boundaries do all the work.

Self quiz:
Why can't the lexer decide whether it has a keyword until the whole word is consumed, and what is the general name of the rule at work?
What happens to comments and whitespace in the token stream, and what does that imply about their runtime cost?
The lexer accepts without any error. Why is that correct behavior?

Part 3, Parser Builder: Tokens into an AST.

The Handle: The parser does grammar: it turns a flat list of words into a tree that says who belongs to whom.

Tokens are a flat sequence, but a program's meaning is nested, an if inside a while inside a function. The parser recovers that nesting. Its output is the abstract syntax tree: one node per meaningful construct, children for sub parts. becomes a plus node whose left child is the literal 1 and whose right child is a times node holding 2 and 3. The tree is the answer to every precedence question, parentheses in source exist only to steer the parser and leave no trace in the tree, which is what "abstract" means: the tree abstracts away punctuation and keeps pure structure.

To build the tree, you first need a grammar, a set of production rules saying what shapes are legal. Informally, in BNF style: an expression is an equality; an equality is a comparison optionally followed by equality operators and more comparisons; a comparison is a term with optional comparison operators; a term is a factor with plus or minus; a factor is a unary with times or divide; a unary is optionally a bang or minus followed by a unary, otherwise a primary; a primary is a literal, an identifier, or a parenthesized expression. That cascade of rules is not bureaucracy, the layering encodes precedence. Multiplication binds tighter than addition precisely because the factor rule sits below the term rule: by the time a plus is being assembled, its operand has already greedily consumed any multiplications inside it.

The technique for turning that grammar into code is recursive descent, the strategy behind most handwritten parsers including production ones (V8's own parser and clang's are recursive descent). Each grammar rule becomes a function. The term function calls the factor function to get its left operand, then loops: while the current token is plus or minus, consume the operator, call factor again for the right operand, and wrap both in a binary node. That loop shape gives left associativity for free, builds as (1 − 2) − 3 because each new operator wraps the tree built so far as its left child. Right associative constructs like assignment recurse instead of looping: parse the target, and if you see equals, recursively parse a whole assignment as the right side, so nests rightward. The parser's entire state is one cursor into the token list plus the host call stack, the recursion depth mirrors the tree depth mirrors the nesting in the source. Three matching shapes, one mechanism.

Statements versus expressions is the other structural line. Expressions compute values; statements do things, declare, print, loop, and a program is a list of statements. The parser has a statement level dispatch: see the LET token, parse a let declaration; see WHILE, parse a while loop with its parenthesized condition and body; see LEFT BRACE, parse a block, which is just a list of statements until the matching RIGHT BRACE; otherwise parse an expression statement.

Finally, syntax errors. When the current token cannot continue any rule, say, a missing closing parenthesis, the parser reports the error with the offending token and line. The subtle part is recovering to find more errors instead of dying on the first: the standard move is panic mode synchronization, throw away tokens until reaching a likely statement boundary (a semicolon, or a keyword like LET or WHILE that starts a statement), then resume parsing fresh. One typo, one error message, and the rest of the file still gets checked.

Worked example. Parse. Assignment parses first: target x, then the right side descends. Comparison calls term; term calls factor and gets 1; term sees plus, so it needs a right operand from factor, and factor greedily assembles into a times node before returning, because times lives at factor level, below plus. Term wraps: plus node of 1 and the times node. Comparison now sees, grabs another term (the literal 20), and wraps everything in a less than node. Final tree, root to leaves: assign x from less than( plus( 1, times( 2, 3 ) ), 20 ). Nobody ever "decided" precedence at runtime; the grammar's layer cake decided it while the tree was being built.

Self quiz:
How does a recursive descent parser encode operator precedence without any explicit precedence table?
Why does a loop in a rule's function produce left associativity, while recursion into the same rule produces right associativity?
After reporting a syntax error, why does the parser skip tokens to a statement boundary instead of stopping or continuing token by token?

Part 4, Interpreter Author: The Tree Walking Interpreter.

The Handle: An interpreter is just eval and apply chasing each other around a tree, with an environment tagging along.

The AST is not a description of the program, it is the program, in structural form. A tree walking interpreter runs it directly: one big recursive function, call it, that switches on the node's type. A number literal returns its value. An identifier looks its name up in the environment. A binary node recursively evaluates its left child, then its right, then combines, for plus, add; for less than, compare. An if node evaluates its condition and then evaluates exactly one branch. Answers flow up the tree; the recursion order is the evaluation order. Notice what is absent: no instruction pointer, no explicit stack, no next statement bookkeeping. The host language's call stack is the interpreter's control state, while the times node waits for its children, its pending state sits in a host stack frame. That borrowed machinery is why a tree walker is astonishingly short to write, and also why deep recursion in the interpreted program can overflow the host's stack.

The second character is the environment: a map from names to values plus a pointer to a parent environment. Lookup walks the chain outward, check this scope, then the enclosing one, then the one enclosing that, until found or you throw "undefined variable." Two operations must stay distinct. Define  always creates a binding in the current environment, even when an outer x exists, that is shadowing, and the outer binding is untouched and waiting when the inner scope ends. Assign (bare ) walks outward to find an existing binding and mutates it in place, erroring if none exists. Languages that blur the two, old JavaScript silently creating globals on assignment, are widely regretted. Entering a block creates a fresh child environment chained to the current one; leaving the block discards it, and every let inside vanishes with it.

Functions make the environment story pay off. A function value is a pair: the function's code (its AST) plus the environment where it was defined. Calling it, the apply half of the dance, creates a new environment whose parent is that captured definition environment (not the caller's environment: that is the difference between lexical and dynamic scope), binds parameters to argument values there, and evaluates the body via eval. So eval and apply call each other endlessly: eval hits a call node and hands off to apply; apply sets up an environment and hands the body back to eval. SICP chapter four names this loop as the essential core of every interpreter, and the same book's metacircular evaluator shows the whole thing is a page of code when the host language is doing the heavy lifting. A closure falls out for free: because the function value captured its birth environment, it can be called from anywhere, long after the defining scope "ended", and still see its own variables. A counter function returned from a maker keeps incrementing its private count, because that count lives in the captured environment, kept alive by the reference.

Now the cost. Tree walking is slow, and slow for reasons worth naming because every later rung is an answer to one of them. First, dispatch overhead: every single node visit is a type switch and a recursive host function call, for, you pay several dispatches to do one addition. Second, pointer chasing: AST nodes are heap objects scattered across memory, linked by pointers; walking the tree hops unpredictably, defeating the CPU cache. Third, environment lookups: every variable read is a chain of hash map probes. Fourth, everything is a boxed, tagged value that must be checked and unwrapped at every operation. Typical tree walkers run tens to hundreds of times slower than native code. That gap is the motivation for part five.

Worked example. Run: define returning a function that returns, then call and. Evaluating the makeAdder call creates environment E1 (parent: globals) with, evaluates the body, and produces a function value capturing E1. That value is bound to add5, and E1 lives on, referenced by the closure. Calling creates E2 with parent E1, binds, and evaluates: x is found in E2, n is not, so the chain walk finds it in E1, 5. Result 8. The caller's environment was never consulted; the closure brought its own.

Self quiz:
What exactly does a closure capture, and why must apply chain the new call environment to the function's definition environment rather than the caller's?
Why must define and assign be different operations, and what bug class appears when a language conflates them?
Name three distinct reasons tree walking is slow, which one does bytecode (part 5) most directly fix?

Part 5, VM Builder: Bytecode and the Virtual Machine.

The Handle: Bytecode is the AST flattened into a to do list a dumb, fast loop can chew through.

Everything a tree walker computes is fixed before execution starts: the shape of the tree never changes, the visit order for any given control path never changes. So why re discover it with recursive dispatch on every pass through a loop body? Bytecode does that discovery once, up front. A small compiler walks the AST a single time and emits a flat array of instructions for an imaginary machine, then a virtual machine executes that array with the dumbest, fastest loop imaginable: fetch the byte at the instruction pointer, switch on it, do the tiny thing it says, advance. Compile once, run cheap forever.

Our VM, like the JVM, like CPython's, like Nystrom's clox, is a stack machine: instructions take operands from and leave results on an explicit value stack. Add pops two, pushes their sum. Constants live in a per chunk constants table; the instruction "load constant 3" pushes entry three of that table. The alternative design is a register machine, where instructions name their operands directly, "add r1, r2 into r3." Register code needs fewer instructions (no push/pop shuffling) at the cost of wider ones and a more complex compiler; Lua switched to registers for speed, and V8's Ignition is register based to keep bytecode compact. Stack machines win on simplicity of both compiler and VM, which is why they are the teaching default and a common production choice.

Compiling expressions to a stack machine is almost mechanical, because a post order walk of the AST is exactly stack order: emit code for the left child (leaves its value on the stack), emit code for the right child (leaves its value on top of that), then emit the operator instruction, which consumes both and leaves one. Statements compile to instructions that leave nothing on the stack, an expression statement emits the expression's code then a pop; the statement/expression line from part three becomes a stack balance invariant here. Control flow, which the tree walker got free from host recursion, must now be explicit: an if compiles to a conditional jump instruction whose operand is a byte offset to skip the then branch when the condition is false; a while ends with an unconditional jump backward to re test the condition. The compiler emits forward jumps before knowing their target, so it leaves a placeholder and backpatches the real offset once it gets there.

Why is this so much faster than tree walking, commonly an order of magnitude? Three of part four's costs collapse at once. Dispatch shrinks from a recursive call per node to one switch per instruction, in a single loop the CPU's branch predictor learns. Locality flips from pointer chasing scattered heap nodes to marching linearly through a dense byte array that lives in cache; the value stack is a contiguous array too. And variable access gets cheaper: the compiler can resolve local variables to fixed stack slots at compile time, so a local read becomes an indexed array access instead of hash map probes up an environment chain. The environment chain survives only where closures genuinely need it.

One more framing to carry upward: the bytecode VM is still an interpreter, the front half compiles, the back half interprets, and the pair is the standard middle of the spectrum from part one. Every serious dynamic language runtime starts here. What it cannot fix is that each bytecode instruction still does dynamic language work: check the tags of both operands, unbox, add, rebox, push. A native add is one instruction; our OP ADD is dozens. Closing that gap requires knowing the types, which the VM only discovers at runtime. Holding that thought is exactly what part six is for.

Worked example. Compile. Post order walk: constant 1 becomes emit LOAD CONST 0 (constants table: 1, 2, 3 ). Then the right subtree: LOAD CONST 1, LOAD CONST 2, MULTIPLY, stack now holds 1, then 6. Then ADD, stack holds 7. Then PRINT pops and prints. Six instructions in a flat array, executed by a loop that never recurses and never touches an AST. Now wrap it in a while loop that runs a million times: the tree walker re dispatches over the whole subtree every iteration; the VM re runs six adjacent bytes already sitting in L1 cache. Same semantics, radically different constant factor.

Self quiz:
Why does a post order AST walk emit correct stack machine code, and what invariant distinguishes compiled statements from compiled expressions?
Give the three main reasons bytecode beats tree walking, and name the one dynamic language cost bytecode does not remove.
What is backpatching and why do forward jumps force it?

Part 6, JIT Literate: Tiers, Type Feedback, and On Stack Replacement.

The Handle: A JIT is a bet: "this code will keep behaving the way I've watched it behave", tiers decide how big a bet to place.

The bytecode VM's remaining tax is genericity: OP ADD must handle numbers, strings, anything, so every execution re checks types that, in real programs, almost never change. A just in time compiler removes the tax by compiling bytecode to native machine code during execution, specialized to the types actually observed. The word "bet" is precise. If has been called ten thousand times with two small integers, the JIT emits machine code that assumes integers: check the tags once at entry, then do a raw machine add. That is speculative optimization, the code is only correct for the cases it was specialized to, so every assumption is protected by a cheap guard check that bails out (part nine) if reality diverges.

Where does the evidence for the bet come from? The interpreter doubles as a profiler. While running bytecode, it maintains hotness counters, per function, and per loop back edge, because a function called once that loops a billion times is exactly as hot as a billion call function, and it records type feedback: at each operation site, which types showed up; at each call site, which functions were called. When a counter crosses a threshold, the runtime hands the function plus its recorded feedback to the compiler. This is the deep symbiosis of modern VMs: the interpreter is not the JIT's fallback, it is the JIT's data collection instrument. Bytecode from part five is not a stepping stone that JITs made obsolete, it is the substrate that makes JITs possible.

Why tiers? Because compilation quality and compilation cost trade off, and code differs wildly in how much it deserves. Most functions run a handful of times, spending ten milliseconds optimizing a function that will execute for ten microseconds is a net loss. A tiny minority of functions dominate runtime and repay any effort spent on them. So engines ladder it: start everything in a cheap tier (interpreter, nearly zero startup cost, slow execution), promote warm code to a baseline compiler (fast, nearly optimization free translation of bytecode to native code, cuts dispatch overhead, changes nothing semantically), and promote genuinely hot code to an optimizing compiler that spends real time using type feedback: inlining callees, specializing arithmetic, keeping values unboxed in registers, hoisting invariant work out of loops. Each tier costs more to enter and runs faster once entered. The tier ladder is the engine solving an economics problem: invest compilation effort proportional to observed importance, under uncertainty, while the program is running.

The last mechanism is the strangest: on stack replacement, or OSR. Suppose a function is entered once and contains a loop that runs ten million iterations. Promotion normally happens at the next call, but there is no next call; the interpreter is stuck inside the loop right now. OSR fixes this: the engine compiles an optimized version, then, at a loop back edge (a safe point where the live state is well understood), it pauses the interpreted frame, rebuilds an equivalent native frame, mapping interpreter locals and stack into the optimized code's registers and slots, and resumes inside the optimized code mid loop. The function's execution began in one tier and finishes in another without returning. OSR also runs in reverse: deoptimization (part nine) is the same frame surgery performed downward, rebuilding an interpreter frame from an optimized one when a guard fails. Tier transitions are bidirectional, and both directions happen with frames live on the stack.

Worked example. A function loops over an array summing p.x. First iterations: interpreted; feedback records that points is an array of objects with a consistent layout and p.x is always a small integer; the loop's back edge counter climbs. Threshold crossed mid loop, the optimizer compiles a version assuming those facts: unboxed integer accumulator in a register, direct offset load for behind a shape guard. OSR swaps the running frame into it; iterations ten thousand through ten million run at near native speed. If a later call ever passes objects with a different layout, the guard fails, execution drops back to the interpreter, feedback updates, and the engine may recompile with the broader assumption. The bet, the evidence, the tiers, and both directions of frame surgery, all in one loop.

Self quiz:
Why do engines count loop back edges and not just function calls, and which mechanism does that requirement lead directly to?
What two kinds of information does the interpreter collect for the JIT, and what is each used for?
Why is a nearly optimization free baseline tier worth building at all, given the interpreter already works and the optimizer already exists?

Part 7, V8 Navigator: Ignition to TurboFan.

The Handle: V8 is four gearboxes bolted to one engine: each gear costs more to shift into and goes faster once you're in it.

Part six's economics, made concrete: V8, the engine in Chrome and Node, currently runs your JavaScript through up to four execution tiers, each one a deliberate answer to a measured problem. The names to know, bottom to top: Ignition, Sparkplug, Maglev, TurboFan.

Before any tier runs, V8 is lazy. Lazy parsing means functions are only fully parsed when first called; at load time most code gets a fast pre parse that just finds function boundaries and checks for syntax errors. Web pages ship megabytes of JavaScript of which large fractions never execute, parsing it all eagerly would tax startup for nothing. Compilation is equally lazy: nothing is compiled until needed, and nothing is optimized until proven hot.

Ignition is the register based bytecode interpreter, every function's first tier. It exists for the reason part five taught: compact bytecode plus a fast dispatch loop is the right cost point for code that may run once. Ignition's bytecode is deliberately dense (memory was a driving constraint, V8 once compiled everything to native code and the code space cost on mobile was brutal), and while interpreting, Ignition populates each function's feedback vector: the per site type and shape observations everything above it consumes. Ignition is the instrument; the upper tiers are the consumers.

Sparkplug (added 2021) is the baseline compiler: it translates Ignition bytecode to machine code almost one to one, no optimization, no type speculation, not even an intermediate representation; it walks the bytecode and spits out code in a single linear pass, which makes compilation nearly free. What it buys is purely the elimination of interpretive dispatch overhead, the fetch switch loop itself, which turns out to be a meaningful chunk of Ignition's cost. Because it keeps the same stack layout and keeps using the same inline caches and feedback machinery, switching between Ignition and Sparkplug is trivial. Think of Sparkplug as Ignition's bytecode "unrolled" into native code.

Maglev (added 2023) is the mid tier optimizing compiler, and it exists because the gap between Sparkplug and TurboFan was too wide: many functions are hot enough that unoptimized code wastes real time, but not hot enough to repay TurboFan's expensive analysis. Maglev builds a proper intermediate representation and does consume type feedback and speculate, specialized arithmetic, direct field access behind shape guards, some inlining, but it deliberately skips the heaviest analyses to compile roughly an order of magnitude faster than TurboFan. Most functions that get optimized at all peak in Maglev and never go higher.

TurboFan is the top tier: a full optimizing compiler with a sea of nodes style IR, aggressive inlining, escape analysis (proving an object never leaks so it can live entirely in registers and never be allocated), redundancy elimination, precise unboxing of floating point values, and machine level scheduling and register allocation. It is reserved for the very hottest code because its compile times are long, the whole reason Maglev and Sparkplug exist is to keep code running well while TurboFan's price is not yet justified.

Promotion is driven by the counters and feedback from part six, and OSR works between tiers so hot loops can shift gears mid flight. Demotion, deoptimization, drops from an optimizing tier back down (to Sparkplug or Ignition), because Maglev and TurboFan code is speculative and their guards can fail; Ignition and Sparkplug, which speculate on nothing, are always safe to land on. Read the whole pipeline as one sentence: observe cheaply, then pay for optimization only where observation proves it will pay back. And note the historical arc: V8 did not begin with four tiers, Sparkplug and Maglev were inserted later into the gaps that profiling real workloads revealed. Tier count itself is an empirical answer, not a design axiom.

Worked example. A Node server starts and loads a big dependency tree, lazy parsing skims thousands of functions, fully parsing only those actually called during boot; everything that runs starts in Ignition. Within the first seconds, the request handling paths warm up and Sparkplug converts them to baseline code, same behavior, no dispatch tax. Under sustained traffic, the JSON shaping function at the heart of every response crosses Maglev's threshold and gets feedback driven optimized code with inlined property access. One inner scoring loop, a few percent of the code, half the CPU time, eventually earns TurboFan: its callees are inlined away, its temporary objects vanish via escape analysis, its floats live unboxed in registers. Four gears, one engine, and each function settles in exactly the gear its measured hotness deserves.

Self quiz:
What does Sparkplug eliminate, what does it deliberately not do, and why does that restraint make it so cheap to run?
Why did V8 add Maglev when Ignition, Sparkplug, and TurboFan already existed?
When optimized code deoptimizes, why is it safe to land in Ignition or Sparkplug but not in Maglev or TurboFan?

Part 8, Shape Whisperer: Hidden Classes and Inline Caches.

The Handle: The engine secretly writes a class definition for every object you make, keep making the "same" object and it only has to write one.

The spec says a JavaScript object is essentially a dictionary: property access is a lookup by string key. Taken literally, that means hashing the key and probing buckets on every p.x, dozens of instructions, where C's point.x is a single load at a fixed offset the compiler knew at compile time. The whole edifice of this part exists to recover the struct without giving up the dynamism, and it rests on one empirical bet, sometimes phrased as dynamic languages are mostly static: real programs create thousands of objects from a handful of construction patterns, and a given access site almost always sees objects of one layout.

Trick one: hidden classes, V8 calls them maps; other engines say shapes or structures. The engine watches how each object is built and attaches a shared layout descriptor: which properties exist, in what order, at which fixed slot offsets. The object itself holds only values in slots; all naming and offset metadata lives in the hidden class. Hidden classes form a transition tree: an empty object gets class C0; adding x follows (or creates) the edge to C1 "x at slot 0"; adding y follows the edge to C2 "x at slot 0, y at slot 1." The first object through a construction pattern builds the classes; every subsequent object down the same path reuses them. A million points from one constructor, one shared C2, which is also a large memory win, since the per object property table has been factored out. The classic gotcha falls straight out of the tree: insertion order defines shape. Build in one place and in another and they sit on different branches forever, same properties, different hidden classes. And if you abuse an object, delete properties, pile on huge numbers of keys, treat it as a random keyed table, the engine gives up and drops it to genuine hash table dictionary mode, which works but forfeits everything in this part. That is what Map is for: use it when you mean dictionary.

Trick two: inline caches, or ICs, the idea dates to 1984 Smalltalk, with polymorphic ICs from the early nineties Self project whose alumni built V8; shapes plus ICs is the Self playbook applied to JavaScript. The unit of caching is the access site: one specific obj.x in the code, with its own slot in the function's feedback vector. Protocol on each execution: load the object's hidden class pointer; compare with the class(es) this site saw before; on a hit, use the cached offset, one compare, one load, no name lookup at all; on a miss, do the slow generic lookup and record the (class becomes offset) pair for next time. Each site walks a one way state ladder: monomorphic (one shape cached, the state you design for), polymorphic (a small list, historically up to four in V8, checked in order, still decent), megamorphic (past the cap, the site gives up tracking shapes and routes through a shared global stub cache; far slower, and sticky, because the engine has no cheap way to learn your shape zoo has closed). Two framings prevent most confusion: the state belongs to the site, not the object, one hot helper fed twenty layouts goes megamorphic even if every caller is individually consistent, and megamorphism is per site history, so it does not heal.

Why the optimizing tiers care so much: ICs began as an interpreter accelerator, but their bigger modern job is feeding speculation. When Maglev or TurboFan compiles a hot function, monomorphic feedback lets it emit a guarded raw load, check the map, else deoptimize; load slot 0, and then get compounding wins: consecutive accesses under the same map need only one check; known shapes let values flow unboxed through registers. A polymorphic site becomes a small dispatch tree, acceptable. A megamorphic site becomes a call into the generic runtime, an optimization black hole that also blocks surrounding optimizations. One misconception to bury: hidden classes are not your ES6 class. They track layout history, not declared type, two instances of the same diverge the moment you tack an extra property onto one, and V8's maps even track field representations, so storing a float into a slot that had only ever held integers forces a shape adjacent generalization. class syntax encourages shape stability by centralizing construction; it neither guarantees it nor is required for it.

Worked example. A rendering loop calls returning the square root of a million times. Version one: every point comes from one factory that assigns x then y. Both access sites in dist are monomorphic on C2; optimized code does one map check and two direct loads, values stay unboxed, near C speed. Version two: half the points come from a different code path that assigns y first, and a debugging patch added to some points after construction. Now three plus hidden classes flow through the same two sites: polymorphic dispatch at best, megamorphic at worst, and the optimizer's tight guarded loads are gone. Nothing about the algorithm changed, only construction consistency, and the difference is easily several fold. The fix is boring and total: one construction path, same properties, same order, all assigned up front.

Self quiz:
Why do and an object built by assigning y before x never share a hidden class, and what data structure explains it?
Walk the IC state ladder, what distinguishes monomorphic, polymorphic, and megamorphic, and why is megamorphic sticky?
Why does a monomorphic site help the optimizing compiler beyond just speeding up the interpreter?

Part 9, Deopt Detective: Deoptimization and What Breaks It.

The Handle: Optimized code is a house of cards built on guesses, a deopt is the engine calmly picking the cards up and rebuilding smaller.

Every speculative optimization from parts six through eight carries a debt: the optimized code is only correct while its assumptions hold, and each assumption is patrolled by a guard, a cheap runtime check compiled into the fast path. Map check before a direct field load; small integer check before raw arithmetic; a code dependency that the function being inlined has not been redefined. When a guard fails, the engine deoptimizes: it abandons the optimized frame mid execution and resumes in a lower tier, Ignition or Sparkplug, the tiers that assume nothing, at the exact corresponding bytecode position. This is OSR from part six running downward, and it is the harder direction: the optimizer aggressively rearranged reality, values live in registers, objects were never allocated thanks to escape analysis, whole inlined callees have no frames of their own, so the compiler must have recorded, at every point where a deopt is possible, a recipe for reconstructing the interpreter's state: which register or constant holds each local, how to materialize the objects escape analysis elided, how to rebuild the frames of inlined functions. Deopt metadata is a large fraction of what makes optimized code expensive to hold in memory.

First calibration: a deopt is not an error, and the program never misbehaves. Semantics are preserved exactly; only speed changes. Speculation requires a safe exit, an engine that could not bail out could never bet in the first place. A handful of deopts during warmup is the system working as designed: the engine guessed from early evidence, learned more, recompiled with better assumptions. What you are hunting as a detective is not deopts, but patterns of deopts in hot code.

What breaks optimization, concretely, the usual suspects, all reducible to "the feedback stopped predicting the future":
Type unstable variables and operations. A site that saw integers ten thousand times gets a float, a string, or undefined. Classic sources: a variable that holds a number or null; arithmetic that overflows the small integer range; an array of integers that one code path pushes a floating point value into (changing the array's internal elements kind, itself a shape like transition).
Shape changes in flight, part eight's whole catalog: new construction paths reaching old sites, properties added after construction, delete, field representation generalizations.
Megamorphic call and access sites, which do not so much deopt as prevent good code from being generated at all, and which block inlining, the optimization that unlocks the others.
Rug pulls on global assumptions: redefining a function that was inlined, patching a builtin, or touching exotic features (some uses of eval, with, or reflective mutation) that invalidate dependencies whole groups of optimized functions were compiled against.

The pathology to actually fear is the deopt loop: hot function gets optimized, guard fails, deopt; the engine re optimizes, but the feedback still says the same thing, or the code is inherently type alternating, so the new code makes the same bet and fails again. Optimize, deopt, optimize, deopt, you pay compile time and run in the slow tier, worse than never optimizing. Engines defend themselves: they track deopt counts per function and per reason, widen assumptions on re optimization ("this site is int or float now"), and after repeated failures mark the function ineligible, permanently unoptimized, quietly slow forever.

The detective's tools: run Node or V8 with and and read the story, which function, which tier, and crucially the deopt reason ("wrong map," "not a Smi," "insufficient type feedback") plus the bailout location; a profiler then tells you whether that function matters at all. Judgment rule: a deopt in code that runs twice is noise; a deopt loop in the hottest function on the flame graph is the whole performance bug. Fix the input stability, one construction path, consistent types, split polymorphic helpers, rather than cargo culting syntax tricks.

Worked example. A metrics pipeline's hot runs millions of times and profiles slow despite "being optimized." shows a cycle: optimized by Maglev, deopt "wrong map" at the sample.value access, reoptimized, deopt again, a deopt loop. Cause: ninety five percent of samples come from collector A; five percent from collector B, which builds the same fields in a different order and sometimes attaches an extra debugInfo property. Every B sample that arrives kills the A specialized code. Fixes, in order of honesty: normalize at the boundary, one function constructs every sample with identical fields in identical order (best); or split the paths so each site stays monomorphic; or accept polymorphic code by ensuring exactly two stable shapes. After normalizing, goes quiet, the function stays in Maglev, and throughput roughly doubles, no algorithm changed, only the predictability of the data.

Self quiz:
Why is deoptimization strictly necessary in a speculating engine, and why does it never change program behavior?
What is a deopt loop, why is it worse than never optimizing, and what do engines do after repeated re optimization failures?
You see thousands of deopts in during the first two seconds of a server's life and none after. Problem or not, and why?

Part 10, Performance Architect: AOT vs JIT, and Why Microbenchmarks Lie.

The Handle: A microbenchmark measures the benchmark, not your program, the JIT optimizes exactly what you showed it, which is exactly what production won't look like.

Two summit judgments. First: AOT versus JIT is not a quality contest but a schedule for spending the same translation effort, with different information available at each slot. AOT (C, Rust, Go) translates everything before the program ships. It buys: instant startup, no warmup, first execution is already fast; predictability, no tiers shifting, no deopt cliffs, the same code every run; lower memory, no compiler in the process, no feedback vectors, no deopt metadata, one copy of the code instead of a function's bytecode plus baseline plus optimized forms; and a smaller attack/complexity surface. It pays: optimization without runtime knowledge, it must be correct for all inputs, so it cannot specialize on the types, shapes, and branch biases only execution reveals (profile guided optimization recovers a slice of this by feeding a recorded profile back into an AOT build, a JIT's evidence on an AOT's schedule). JIT buys the mirror image: speculation on observed behavior can inline through dynamic dispatch, unbox aggressively, and, for dynamic languages like JavaScript, reach performance no AOT strategy can, because in such languages almost nothing is knowable statically. It pays with warmup time, memory overhead, tail latency wobble (compilation and deopts happen sometime, on someone's request), and nondeterminism.

Map it to systems and the choice usually makes itself. Long running server: warmup amortizes to nothing over days of uptime; JIT peak throughput wins. CLI tool that lives eighty milliseconds: warmup is the runtime; AOT wins outright. Serverless functions cold starting constantly: JIT's worst case, pay warmup, harvest nothing, which is why that world grows snapshotting and AOT flavored escape hatches. Hard real time or latency SLO critical paths: predictability beats peak; a deopt during the wrong millisecond is a violation, so AOT (or pinned/pre warmed tiers) wins. Mobile and embedded: memory and battery penalize carrying a compiler at runtime. And remember the option is per layer, not per company: V8 itself is an AOT compiled C++ program hosting a JIT.

Second judgment: why microbenchmarks lie. Not "are imprecise", systematically, structurally mislead, because everything from parts six through nine conspires against tiny loops. The classic failure modes, each traceable to a mechanism you now own:
Dead code elimination. Your loop computes a value nobody reads; the optimizer, escape analysis, redundancy elimination, deletes the work, and you clock an empty loop, reporting a billion "operations" per second of nothing. Antidote: consume every result in a way the optimizer cannot see through (accumulate and print, or use a harness's blackhole).
Warmup conflation. Measure from iteration one and you are averaging interpreter, baseline, compile pauses, and peak code into one meaningless number, or worse, measuring only the pre optimization tier of code that in production lives its whole life optimized. Antidote: warm up, then measure steady state, and report warmup separately if startup matters for your system.
Artificial monomorphism, the subtlest and the one part eight armed you for. Your benchmark constructs ten thousand identical objects in one tidy loop and feeds them to one call site: perfectly monomorphic, ICs all hit, speculation never fails. Production feeds that same code twelve shapes from six modules and the occasional undefined; the site is polymorphic to megamorphic and the real cost is several times your measured number. The benchmark did not measure your function, it measured the JIT's best case for your function.
Unrealistic data and branch patterns. Sorted input, uniform sizes, cache resident working sets, branches that always go one way. The JIT and the CPU's branch predictor both specialize to exactly that, and production resembles none of it.

The antidote discipline: benchmark realistic workloads at realistic scale, captured production data, the honest shape mix, the true call site polymorphism; use a serious harness (statistics across many runs, not one hot loop); measure warmup and steady state as separate quantities; and cross check every microbenchmark verdict against a macro measurement, a profile of the real system, before believing it. Final calibration, the architect's ranking: architecture dominates engine sympathy. An O(n²) algorithm, a chatty network protocol, a missing cache, or a wrong data model costs multiples that no monomorphism discipline claws back. Engine sympathy, shape stability, type stability, deopt hygiene, is the last few fold, worth real money precisely and only in code a profiler has proven hot. Reach for parts eight and nine after the profiler points, never before.

Worked example. A team must choose between two serialization libraries. Library A's README benchmark: 4x faster. The benchmark: serialize the same eight field object ten million times, result unused. Run under scrutiny: without a result consumer, half of A's advantage evaporates (dead code elimination was serializing nothing); fed the team's actual payload corpus, forty shapes, nested arrays, occasional nulls, A's hot path goes megamorphic and the libraries land within ten percent; measured cold, A warms up three hundred milliseconds slower, which matters because the service autoscales and cold starts constantly. The team picks B, then profiles the real service and discovers serialization was four percent of CPU anyway, the actual win was batching the upstream calls. Every step of that story is a part of this lesson doing its job.

Self quiz:
Give three costs a JIT based runtime pays that an AOT binary does not, and name one system context where each cost is decisive.
Explain, mechanically, how a microbenchmark can be artificially monomorphic and why that inflates the result relative to production.
Your microbenchmark says the optimized function runs a billion iterations per second. What is the first sanity check you run before believing it, and which optimization are you checking for?

Closing the Ladder.

Ten rungs, one arc. Text becomes tokens becomes a tree, spelling, then grammar. The tree can run directly, with eval and apply chasing each other and environments carrying scope, elegant, slow. Flattening the tree into bytecode buys an order of magnitude by paying translation once. Everything above that is one idea compounding: watch the program run, then bet on what you saw, tiers to size the bets, hidden classes and inline caches to make dynamic objects predictable enough to bet on, deoptimization to make the bets safe, and V8's four gearboxes as the production grade embodiment. The final rung is knowing when the whole casino is the wrong building: AOT when startup, memory, or predictability rule; and always, always distrust a benchmark that showed the JIT a prettier world than production will. Quiz me on any part.


Part 5. Source To Execution.

From Source Text to Execution.
Your program is just a string, this lesson maps every transformation between that string and actual machine behavior, and shows why "compiler vs interpreter" is a spectrum, not a binary.

Tier: 1/10 First Principles Lesson handle:

Intuition.

Imagine handing a recipe written in French to a kitchen full of cooks who only speak English.

You have options. You could hire a translator to sit down beforehand and rewrite the whole recipe in English once. That takes time up front, but afterward the cooks work at full speed with no translator in the room. That's ahead of time compilation.

Or you could hire an interpreter to stand in the kitchen and translate line by line, live: "Now dice the onions. now deglaze the pan." The cooks start instantly, no waiting for a full translation, but every single step passes through the interpreter's mouth, forever. If step 4 runs in a loop ("stir 300 times"), the interpreter says "stir" 300 times. That's interpretation.

Now the option nobody tells beginners about: a clever interpreter who notices, around stir number 20, that this loop keeps repeating, so she scribbles a quick English translation of just that step on a sticky note, hands it to the cooks, and stops translating it live. The rest of the recipe stays interpreted. That's a just in time (JIT) compiler, and it's how JavaScript, Java, and C actually run.

Here's the deeper point this lesson exists to plant: all three kitchens are doing the same job, transforming one representation of the recipe into another, until some machine (cook or CPU) can act on it directly. Compilers and interpreters are not different species. They're the same pipeline with different stopping points.

What's actually happening.

Your program is a string.

Start with something almost offensively concrete. Here is a program:

To you, that's a variable declaration with arithmetic. To the machine, it's this:

A flat sequence of character codes. There is no "variable" in there. No "multiplication happens before addition." No structure at all. Every bit of meaning you perceive has to be recovered by software, in stages, before anything can execute. The entire field of language implementation is the study of those stages.

The pipeline, stage by stage.

Nystrom's Crafting Interpreters opens with a map of this territory, a mountain you climb up one side (analysis) and descend down the other (synthesis). Here is the version we'll use for this whole guide:

The front end (lex, parse, analyze) is shared by every language implementation; strategies only diverge at the back end, and all roads still end at program behavior.

Walk through the stages with our one liner:

1. Lexing (scanning). The lexer reads raw characters and groups them into tokens, the "words" of the language. Our string becomes roughly:

Whitespace is discarded. hours stops being five characters and becomes one unit. This is Lesson 2, where you'll build one.

2. Parsing. The parser reads the token stream and builds a tree, the abstract syntax tree (AST), that mirrors the grammatical structure of the language. Critically, this is where "multiplication before addition" gets baked into the shape of the data:

The node sits below the node, so any later stage that processes children before parents gets precedence right for free. The tree is the meaning of the operator precedence rules. That's Lesson 3.

3. Static analysis. Now the implementation starts asking questions the syntax alone can't answer. Where is hours defined, which scope does it live in? Is rate a number, and is multiplying it legal? Statically typed languages (C, Rust, Java) do heavy checking here and reject programs before they ever run. Dynamically typed languages (JavaScript, Python, Lua) defer most of these checks to runtime, a decision with enormous performance consequences we'll spend Lessons 6, 9 unpacking.

Everything up to here is the front end: it's about understanding what the program means, and it's essentially the same whether you're building GCC or a 500 line toy interpreter.

4. The fork: three ways to execute. With an analyzed AST in hand, the implementer chooses a back end strategy:
Tree walking interpreter. Execute the AST directly: recursively visit each node and do what it says. To evaluate the node, first evaluate its two children, then add the results. This is the simplest possible strategy, it's what Lesson 4 builds, it's what Ruby did before version 1.9, and it's the essence of SICP's metacircular evaluator: an eval function that dispatches on expression type, and an apply function that invokes procedures, calling each other in a loop. Simple, and slow, every execution step is a pointer chasing walk through heap allocated tree nodes.
Compile to bytecode, run on a virtual machine. Instead of walking a tree, first flatten the AST into a dense linear list of instructions for an imaginary, idealized machine, bytecode, then execute it with a virtual machine: a loop that reads one instruction at a time and does what it says. Our line becomes something like:

CPython does this. Lua does this. Java's javac does this (producing files). It's dramatically faster than tree walking because the instructions are compact, sequential, and cache friendly. That's Lesson 5.
Compile to native machine code. Translate all the way down to the instructions a real CPU executes, no software layer left between program and silicon. This is GCC, Clang, Rust, Go. Maximum speed, but now you're doing register allocation and instruction selection per target architecture, and compilation itself takes real time.

5. The hybrid: JIT compilation. Modern engines refuse to pick one. V8 (JavaScript), the JVM (HotSpot), and.NET (RyuJIT) start by interpreting bytecode, instant startup, like the live kitchen interpreter, while profiling: counting which functions and loops run hot. When something crosses a hotness threshold, the engine compiles just that code to optimized native machine code at runtime, using the type information it observed while interpreting. The cold 95% of your program stays cheaply interpreted; the hot 5% runs at near native speed. Lessons 6 and 7 are entirely about this machinery.

Why "compiled vs interpreted language" is a category error.

Here is the claim you should walk away from this lesson able to defend at a whiteboard: "compiled" and "interpreted" describe implementations, not languages.
CPython compiles Python to bytecode (you've seen the files), then interprets that bytecode. PyPy takes the same Python language and JIT compiles it to machine code.
"Interpreted" JavaScript is, in V8, compiled to bytecode by Ignition and, when hot, compiled again to optimized machine code by TurboFan. There is a full optimizing compiler running inside your browser tab.
"Compiled" Java produces bytecode that starts life interpreted inside the JVM.
C is overwhelmingly compiled ahead of time, but C interpreters exist (Cling interprets C++ interactively). Nothing about C's definition mandates compilation; it's just the sensible implementation choice for a language designed for static analysis.

The useful distinctions are about when translation happens and how far down it goes:

Read the columns as tradeoff axes: every strategy is buying speed in one column by paying in another, no row dominates.

And a definition worth keeping precise: a compiler is any program that translates source in one form to another form, usually lower level, without executing it. An interpreter takes source (in whatever form) and executes it, producing the program's behavior. By that definition, CPython contains both a compiler (source becomes bytecode) and an interpreter (bytecode becomes behavior), and so does V8. The blur isn't sloppiness; it's that real systems compose both.
Common misconception: "Interpreters execute the source text directly, line by line." Almost no real interpreter does this. Even the most modest production interpreters lex and parse the entire file into tokens and an AST (or bytecode) before executing anything, that's why a syntax error on line 900 of a Python file prevents line 1 from running. The "line by line" mental model comes from old BASICs and interactive shells, and it will actively mislead you about error handling, scoping, and performance. What interpreters skip isn't analysis, it's translation to machine code.

Why the stages exist at all.

A fair question: why this baroque multi stage pipeline? Why not one clever pass from characters to behavior?

Because each stage exists to discard irrelevant detail and make one kind of structure explicit, so the next stage can be simple:
The lexer discards whitespace, comments, and character level noise so the parser never thinks about them. Try writing a parser that handles, and identically at the character level, and you'll invent a lexer by Tuesday.
The parser discards linear token order in favor of hierarchy, so evaluation never re derives precedence. Once is a child of, no downstream code contains the rule "multiplication binds tighter", the tree already said it.
Bytecode discards the tree's pointer structure in favor of a flat array, because CPUs (and their caches) love flat arrays and hate pointer chasing.
Machine code discards the fiction of the virtual machine entirely.

Each representation answers a question the previous one couldn't answer cheaply. That's the single design principle underneath the entire pipeline, and you'll feel it in your hands as you build each stage in Lessons 2, 5.

The running artifact: Lox, miniaturized.

Through this guide you'll build a tiny interpreter for a small language in the spirit of Nystrom's Lox, variables, arithmetic, if/while, functions, closures. Lesson by lesson it grows a lexer (L2), parser (L3), tree walking evaluator (L4), and bytecode VM (L5); then Lessons 6, 10 use it as the reference point for understanding what V8 does that your interpreter doesn't. Today's artifact (below) is stage zero: proving you can see the pipeline inside a real engine before you build your own.

Here's the lifecycle your tiny interpreter will impose on every program it runs, the same lifecycle, minus the JIT stages, that V8 imposes on every script your browser loads:

Every program passes through the same representation states in order, and errors are classified by which state transition rejected them, syntax errors before execution ever starts, runtime errors during it.

That last point deserves one more beat, because it's your first practical payoff. When you see an error, you can now diagnose which stage produced it, the parser rejected the token stream. Nothing ran., the lexer couldn't even form tokens., lexing and parsing succeeded; execution reached the variable lookup and the environment had no binding.
A type error at compile time in Rust vs. a TypeError at runtime in Python, same kind of check, different stage, which is exactly the static vs dynamic divide.

Stack traces, error messages, and even editor red squiggles all make more sense once you know which mountain stage emitted them.

The workflow (copy this).

When you meet any language implementation, a new language, a config DSL, a template engine, a database's query planner, orient yourself with this checklist:
Find the front end. What does it lex and parse into? (Nearly everything has an AST; many tools will dump it for you, see the artifact below.)
Find the executable representation. Does it walk the AST? Compile to bytecode? To native code? Look for terms like "VM," "bytecode," ".pyc/.class files," or "codegen" in the docs.
Ask when translation happens. At build time (AOT)? At load time? Continuously at runtime (JIT)? This single fact predicts startup behavior, warmup behavior, and deployment shape.
Ask what's checked when. Which errors can it report before running (static), and which only surface during execution (dynamic)?
Classify any error you hit by stage. Lexer, parser, static analysis, or runtime? The message's vocabulary ("unexpected token" vs. "is not defined") tells you.

Run this checklist twice on languages you already use and the "compiled vs interpreted" question dissolves into the four precise questions it always was.

Produce the artifact.

Goal: a short write up (half a page, in your notes) with real command output, proving you can observe the pipeline stages inside two production language implementations. You need Node.js and Python installed, nothing else.

Part 1, Watch Python compile. Python is "interpreted," so let's catch it compiling. Run:

You'll see genuine bytecode, instructions like LOAD NAME for hours and rate, a multiply, a LOAD CONST for, an add, a STORE NAME for pay. (Exact opcode names vary by Python version; the shape doesn't.) Note two things in your write up: (a) the operations appear in an order that respects precedence, multiply before add, even though the source text has appearing after only incidentally; (b) whitespace and the sign are gone. The string is gone. You're looking at the executable representation.

Part 2, Watch a parser build the tree. Run:

You'll see the AST printed as nested nodes: an Assign whose value is a BinOp with Add, whose left child is a BinOp with Mult. Confirm in your write up: the Mult node is inside the Add node. Precedence is now shape.

Part 3, Catch the stage boundary. Create a file stagetest.py:

Run it. Then answer in your write up: did print? (It won't.) Which stage rejected the file, and why does that prove Python is not executing "line by line"? Then contrast with:

Now the print does execute before the error. Name the stage that raised each error.

Part 4, Peek at V8. Run:

You'll see Ignition bytecode for the pay function (register machine style, Mul, AddSmi, etc., different in flavor from CPython's stack machine bytecode, a distinction we'll return to in Lesson 5). In your write up: JavaScript is the poster child of "interpreted languages," yet here is its compiler output. One sentence on why the label was wrong.

Done when: your notes contain all four outputs plus the stage classification of both Python errors. That write up is the rung 1 artifact, evidence you can locate pipeline stages in the wild, before building your own in Lesson 2.

Pitfalls.
Believing the language/implementation conflation. Saying "Python is slow because it's interpreted" confuses a language with CPython, one implementation of it. PyPy runs the same language with a JIT. Precision here isn't pedantry, it's what stops you from "fixing" performance problems by rewriting in another language when switching implementations (or waiting for warmup) was the actual lever.
The line by line mental model. Covered in the misconception box above, but it bites concretely: people are surprised that a syntax error anywhere in a file prevents all of it from running, or that a function with a bug inside parses fine and only fails when called. Both are obvious once you separate the parse stage from the execute stage.
Assuming AOT compiled means fast and interpreted means slow, unconditionally. The table in this lesson is a set of tradeoffs, not a ranking. A JIT that has warmed up can beat naive AOT code on hot paths because it optimized against observed runtime behavior; an AOT binary destroys a JIT on startup time and memory footprint. "Which is faster" is meaningless without asking "at what point in the process lifecycle, for what workload", the question Lesson 10 is built around.
Skipping the front end because it seems like bookkeeping. Learners eager for JIT internals skim lexing and parsing. But every advanced topic in this guide bottoms out in representations the front end builds, you cannot reason about "the engine speculates on types flowing through this AST node / bytecode instruction" if tokens, trees, and bytecode are vague shapes to you. The mountain is climbed from the bottom.
Treating error messages as noise instead of stage reports. Every error message tells you which pipeline stage emitted it. Developers who don't know the stages read errors as "it's broken"; developers who do read them as coordinates.

Terms used.
Lexer (scanner): the stage that groups raw characters into tokens.
Token: the smallest meaningful unit of source, an identifier, keyword, number, or operator symbol.
Parser: the stage that turns the token stream into a tree reflecting the language's grammar.
AST (abstract syntax tree): the tree representation of a program's grammatical structure, with syntactic noise (punctuation, grouping parens) dropped.
Static analysis: work done on the program without running it, name resolution, type checking.
Compiler: a translator from one program representation to another (usually lower level); it does not execute the program.
Interpreter: a component that executes a program representation, producing its behavior.
Tree walking interpreter: an interpreter that executes by recursively visiting AST nodes.
Bytecode: a compact, linear instruction format for a virtual machine rather than a physical CPU.
Virtual machine (VM): software that executes bytecode via a fetch decode dispatch loop.
AOT (ahead of time) compilation: translating fully to machine code before the program runs.
JIT (just in time) compilation: compiling code to machine code during execution, typically only the hot parts, guided by runtime profiling.
Hot code: code that executes frequently enough that optimizing it pays for the cost of optimization.

Going deeper.
Robert Nystrom, Crafting Interpreters, the backbone text for Lessons 1, 5. Chapter 2, "A Map of the Territory," is this lesson's direct canonical source, including the mountain metaphor and the honest treatment of why "compiler vs interpreter" is blurry. Free online at craftinginterpreters.com.
Abelson & Sussman, Structure and Interpretation of Computer Programs, Chapter 4, the metacircular evaluator: a Scheme interpreter written in Scheme, built around the mutually recursive eval and apply. The purest possible statement of what an interpreter is; we engage with it properly in Lesson 4.
The V8 blog (v8.dev/blog), first party posts on Ignition, Sparkplug, Maglev, and TurboFan; the canonical source for Lessons 7, 9. For now, skim any pipeline overview post just to see the vocabulary from this lesson used in anger.
Aho, Lam, Sethi & Ullman, Compilers: Principles, Techniques, and Tools (the Dragon Book), the classical academic treatment of the front end and optimizing back ends. Reference, not required reading, for this guide's purposes.

Check yourself.
A colleague says "Python is an interpreted language, so there's no compiler involved." Give the two sentence correction, naming the concrete evidence CPython leaves on disk.
In the pipeline, which stage is responsible for the fact that evaluates to 14 rather than 20, and how does it encode that fact?
Why does a syntax error on the last line of a script prevent the first line from executing, in essentially every real interpreter?
Define "compiler" and "interpreter" in a way that makes it coherent for one system (like V8 or CPython) to contain both.
What does a JIT know at compile time that an AOT compiler cannot know, and what does it pay for that knowledge?

Answers
CPython compiles Python source to bytecode before executing anything, then interprets that bytecode on a virtual machine, the compiler's output is cached on disk as files. "Interpreted" describes one part of one implementation's strategy, not the language.
The parser. It encodes precedence structurally: the operation becomes a child node of the node in the AST, so any evaluation order that processes children before parents multiplies first. No later stage contains a precedence rule; the tree's shape is the rule.
Because real interpreters lex and parse the entire file into a complete representation (AST or bytecode) before executing any of it. Execution is a separate stage that only begins after the front end accepts the whole input, so a parse failure anywhere aborts before stage transition, and nothing runs.
A compiler translates a program from one representation to another without executing it; an interpreter executes a representation, producing the program's behavior. CPython contains a compiler (source becomes bytecode) feeding an interpreter (bytecode becomes behavior); V8 contains a bytecode compiler, a bytecode interpreter (Ignition), and further compilers to machine code, composition, not contradiction.
A JIT observes the actual runtime behavior of this run, which code is hot, and what values/types actually flow through it, and can optimize speculatively against those observations. It pays with warmup time, runtime CPU/memory spent compiling and profiling, and the risk of having to throw optimized code away when its assumptions break (deoptimization, Lesson 9).

TL;DR.
Source code is a flat string; all structure and meaning must be recovered by pipeline stages: lex becomes parse becomes analyze becomes execute or translate.
The lexer makes tokens (words); the parser makes an AST (grammar as tree shape); precedence lives in the tree's shape, not in later code.
Back end strategies form a spectrum: tree walking interpreter (simple, slow) becomes bytecode VM (flat, cache friendly) becomes JIT (interpret + compile hot code at runtime) becomes AOT native (all translation before shipping).
"Compiled vs interpreted" describes implementations, not languages, CPython compiles, V8 interprets, C interpreters exist.
Precise definitions: a compiler translates without executing; an interpreter executes. Real engines compose both.
Each pipeline stage exists to discard irrelevant detail so the next stage stays simple.
Errors carry stage coordinates: "unexpected token" = parser; "is not defined" = runtime. Whole file parse before execute is why one syntax error stops everything.
JITs trade warmup and memory for optimizations informed by observed runtime behavior; AOT trades adaptability for instant, predictable startup.
You verified all of this empirically today with dis, ast.dump, staged error tests, and, the pipeline is observable, not folklore.
Next rung: build the lexer.


Part 6. Lexing Tokens.

Lexing: Text into Tokens.
The lexer reads raw characters and emits labeled words, it does spelling, not grammar, and by the end of this lesson you will have built the one for our tiny language.

Tier: 2/10 Lexer Builder Lesson handle:

Intuition.

Read this out loud:

You almost certainly said "let x equals ten", but look at what was actually on the page: nine characters with no spaces. Your brain performed a small miracle without asking permission. It grouped l, e, t into a word, decided the x was a separate word even though nothing separated them. wait, no it didn't. Read it again. letx is one word. Is that the keyword let followed by variable x, or a single variable named letx? You genuinely cannot tell from the characters alone, and neither can a computer. That ambiguity, and the rules that resolve it, are the entire job of the lexer.

A lexer (also called a scanner or tokenizer) is the machine that turns a stream of characters into a stream of words. Think of it as the person at a telegraph office receiving Morse code: dots and dashes arrive one at a time, and the operator's whole job is to chunk them into letters and words before anyone even thinks about what the message means. The operator doesn't care whether the telegram is grammatically correct or whether it's asking for money, that's someone else's problem (the parser's, and then the interpreter's). The operator cares about exactly one thing: where does one word end and the next begin, and what kind of word is it?

Concretely: the lexer receives and produces something like:

Seven tokens. The whitespace is gone. The characters and have been fused into the single value 25. The word let has been recognized as a keyword, while x, built from the same kind of letters, has been recognized as a name. Everything downstream of this point (the parser in rung 3, the interpreter in rung 4, the VM in rung 5) operates on this token stream and never touches raw characters again. That's the deal: the lexer handles spelling once, so no one else ever has to.

What's actually happening.

Tokens, lexemes, and token types.

Three words that sound interchangeable but aren't:
A lexeme is the raw substring of source text: the literal characters let, or x, or, or.
A token type is the category the lexer assigns: LET, IDENTIFIER, NUMBER, BANG EQUAL.
A token is the bundle: the type, the lexeme, plus any extras, for literals, the converted value (the number 10, not the string "10"), and bookkeeping like the line number so error messages can point somewhere useful.

The distinction earns its keep immediately. The parser will make decisions based on token types ("is the next token a LET? then this is a variable declaration") without ever re examining characters. The interpreter will use token values (the actual number 10) without re parsing digit strings. And error reporting uses the lexeme and line ("Unexpected token on line 3"). One pass over the characters, three different consumers served.

A token in our implementation is just a tiny object:

The scanner loop: one token at a time.

The heart of every hand written lexer is a loop that looks like this: while there are characters left, skip anything meaningless, then consume exactly one token, starting from the current character. The lexer maintains a small amount of state:
source, the entire input string.
start, index where the current token began.
current, index of the next character to examine.
line, current line number, incremented on every.

The characters between start and current are always the lexeme in progress. When a token is finished, the lexer slices that range out, wraps it in a token object, resets, and goes around again. Two primitive operations do almost all the work:
advance, consume the current character and move forward.
peek, look at the current character without consuming it (and peekNext for one more character of lookahead).

That's it. Our tiny language, like Lox in Nystrom's Crafting Interpreters, and like most real languages at the lexical level, needs at most two characters of lookahead to decide what any token is. This is not an accident; language designers deliberately keep lexical grammars simple enough that a dumb loop with a peek or two can scan them at high speed. (Formally, lexical grammars are usually regular, recognizable by a finite state machine, while the syntactic grammar the parser handles in rung 3 is more powerful. The lexer/parser split exists precisely because the two jobs need different amounts of machinery.)

The dispatch: what kind of token starts here?.

Every iteration, the lexer looks at one character and dispatches:

The entire lexer is this one decision, made once per token, driven by the token's first character.

Walk through the interesting branches:

Single character tokens are trivial: see, emit LEFT PAREN, done. No lookahead needed because no other token in the language starts with.

One or two character operators are where lookahead first matters. When the lexer sees, the token might be (logical not) or (not equal). It peeks at the next character: if it's, consume it and emit BANG EQUAL; otherwise emit BANG alone. Same dance for /, /, /.

Slash is the awkward one, because begins both division and (in our language) the line comment. Peek: if the next character is also, it's a comment, consume characters until the next newline without emitting any token at all. Comments and whitespace are the two things the lexer eats silently; they exist for humans, and the parser never sees them.

String literals: on seeing, keep consuming until the closing. The token's value is the text between the quotes (quotes stripped). If the input ends before a closing quote appears, that's a lexical error: "Unterminated string." Note what the lexer is not doing: it isn't asking whether the string makes sense, or whether it's used correctly. Spelling, not grammar.

Numbers: on seeing a digit, consume digits greedily. If the next character is and the one after that is a digit, consume the dot and keep consuming digits. That two character peek is why we need peekNext: given, the lexer must emit, DOT, it must not eat the dot into the number and then choke on abs. The finished lexeme gets converted to an actual numeric value right here ( in JavaScript), so downstream code never handles digit strings.

Identifiers and keywords, the branch with the most important idea in this lesson, which deserves its own section.

Maximal munch: the rule that resolves letx.

Back to the puzzle from the intuition. When the lexer sees l, it starts consuming "identifier ish" characters (letters, digits, underscores) and it does not stop at the first point where it has a valid token. It keeps going as long as the characters could still extend the current token, and only stops when the next character couldn't possibly belong.

This rule is called maximal munch (or "longest match"): when two lexical rules can both match the text at the current position, the one that matches the most characters wins.

So letx is scanned as the four character identifier letx, not the keyword let followed by x, because four characters beat three. is one token, not then. is one number, not three. orchid is an identifier, not the keyword or glued to chid. Every mainstream language you've used follows this rule, which is why you've never had to think about it: it matches what your eye does naturally.

The elegant consequence for implementation: you don't check for keywords while scanning. You scan the whole identifier first, munching maximally, and only then look the finished lexeme up in a keyword table:

Scan the whole word greedily first; only classify it as keyword vs identifier after you know where it ends.

This is also why keywords are called reserved words: because let is in the table, no user variable can ever be named let, the lexer will always classify that lexeme as the keyword. The alternative (deciding "keyword!" the moment you've seen l e t) breaks instantly: it would misread letter as let + ter.
Common misconception: "The lexer understands the structure of the program." It doesn't, not even slightly. The lexer will happily tokenize into a perfectly valid token stream. Every token is well spelled, so the lexer is satisfied. It's the parser's job (rung 3) to look at that stream and object that it's grammatical nonsense. If you find yourself wanting the lexer to know "are we inside a function?" or "was there a matching open paren?", you've drifted a rung up the ladder. Keep the lexer dumb; its dumbness is what makes it simple, fast, and finished in an afternoon.

Lexical errors: the only things a lexer can reject.

Since the lexer only does spelling, only spelling can fail. In our tiny language exactly two things are lexical errors:
A character that can't start any token, $, and friends.
An unterminated string, a with no closing before end of input.

Good error hygiene, even at this toy scale: report the error with its line number, then keep scanning. Don't abort on the first bad character. If the user pasted something with three stray signs, tell them about all three in one run rather than making them fix and rerun three times. The standard trick is an hadError flag: errors are reported as they're found, scanning continues, and the caller checks the flag afterward to decide whether to hand the tokens to the parser.

The EOF token.

When the loop runs out of characters, the lexer appends one final synthetic token: EOF (end of file). It corresponds to no source text at all. It exists purely as a courtesy to the parser, which can then always ask "what's the next token?" and get a real answer instead of falling off the end of an array. Small thing, saves a dozen bounds checks later. Do it.

Why this design and not regexes and split?.

A tempting shortcut: or a big alternation regex. It even sort of works for toy inputs, until it doesn't. Splitting on whitespace fails the moment tokens aren't whitespace separated ( is three tokens, zero spaces; is one token containing a space). A giant regex alternation can be made to work, regexes are, after all, exactly the formalism for lexical grammars, and lexer generators like Lex/Flex build real scanners from regex specifications. But hand rolling the loop is the canon path here (it's what Crafting Interpreters does) for good reasons: the loop is barely longer than the regex spec, it produces vastly better error messages, it's trivially debuggable, and, most relevant to this guide, it's the same shape as the scanners inside production language implementations, which are overwhelmingly hand written for speed and error quality. You're not just building a lexer; you're building the intuition for reading real ones.

The workflow (copy this).

The order matters: each step gives you a working, testable lexer that the next step extends. Never write the whole thing and then test.
Define the token type list first. Write out every token type your language needs as a flat list of names. For our tiny language: the single char symbols, the one or two char operators, the literals, the keywords, and EOF. becomes verify: the list covers every character sequence in a sample program you write by hand.
Build the skeleton: state + loop + EOF. start, current, line, the loop, advance, peek, and the final EOF token. Wire in a scanToken that only throws "unexpected character" for now. becomes verify: lexing the empty string yields exactly.
Add single character tokens. One switch case each. becomes verify: produces nine tokens plus EOF, correct types, correct lexemes.
Add two character operators with match. Write, a conditional advance: consumes the next char only if it equals expected, returns whether it did. becomes verify: lexes to eight operator tokens; is ONE token, not two.
Add whitespace skipping and comments. Spaces/tabs/carriage returns: ignore. Newline: ignore but.: consume to end of line, emit nothing. becomes verify: a program with comments and blank lines produces the same token stream as the same program with them stripped, and line numbers are right.
Add strings. Consume to closing quote, store the unquoted value, error on unterminated. becomes verify: is one STRING token with value; an unclosed quote reports an error with the right line and scanning continues after it.
Add numbers. Digits, then optionally + digits, using peekNext so a trailing dot is not consumed. Convert the lexeme to a real number for the token's value. becomes verify: yields values and; yields NUMBER then DOT (not an error, not ).
Add identifiers + the keyword table. Munch letters/digits/underscores maximally; look the finished lexeme up in the table; keyword type if found, IDENTIFIER otherwise. becomes verify: yields.
Run the gauntlet (the artifact below) and keep a torture test file forever, you will re run it every time you touch the lexer in later rungs.

Produce the artifact.

Build the lexer for our tiny language, in JavaScript, runnable with. This is the first quarter of the interpreter this whole guide assembles, the parser in rung 3 consumes exactly what you emit here, so the token objects you define now are load bearing.

Requirements:
A Token shape: (value is null except for STRING and NUMBER).
A Lexer class (or closure) with the state and the loop from the workflow, exposing scanTokens becomes array of tokens ending in EOF.
Full token support: all single char symbols, all one or two char operators, comments, strings, numbers (integer and decimal), identifiers, and the keyword set.
Error handling: unexpected characters and unterminated strings report to stderr, set a flag, and scanning continues.
A driver that reads a file, lexes it, and prints one token per line as.

The gauntlet, your lexer must produce correct output for this file (write the expected token list by hand first, then diff against your lexer's output; that hand written expectation is the real exercise):

Stretch goals (each one is small and teaches something): (a) add block comments, decide and document what happens when one is unterminated; (b) track column numbers, not just lines; (c) count how many characters of lookahead each branch of your lexer actually uses, and confirm the maximum is 2.

Proof of the rung: the gauntlet passes, and you can explain, without notes, why letx lexes as one token and what would go wrong if keyword checking happened before the munch finished.

Pitfalls.
Checking for keywords mid munch. Emitting LET the moment you've consumed l,e,t breaks every identifier that starts with a keyword (letter, iffy, format, nilly). Scan the whole word, then classify. This is the single most common hand rolled lexer bug.
First match instead of longest match on operators. Emitting and then separately for the input. Symptom appears one rung later: the parser sees and reports a baffling syntax error on perfectly good code. When rung 3 you hits a weird parse error, suspect rung 2 you first.
Consuming the character that ends a token. When munching the identifier in, the is what tells you the identifier is over, but the belongs to the next token. Peek to decide, advance to consume; mixing these up eats one character out of every following token and produces spectacularly confusing output.
Forgetting peekNext on numbers. Greedily consuming the dot in and then either crashing or emitting a malformed number. Two characters of lookahead, exactly here, is why peekNext exists.
Stopping at the first lexical error. One stray character shouldn't hide the other four errors in the file. Report, flag, continue.
Losing line numbers. If you skip newlines without incrementing line, every error message in every later rung points at line 1. You will not enjoy debugging the parser that way. Also remember strings can contain newlines (if you allow multi line strings, count them there too).
Making the lexer smart. Trying to balance parens, track scopes, or validate that let is followed by an identifier. All of that is the parser's job. A lexer with opinions about grammar is a lexer with bugs about grammar.
Treating whitespace as a token. Whitespace separates tokens; it isn't one (in our language, Python's significant indentation is a real exception, where the lexer emits synthetic INDENT/DEDENT tokens; interesting, but not this rung).

Terms used.
Lexer / scanner / tokenizer, three names for the same machine: converts a character stream into a token stream.
Token, the unit the lexer emits: token type + lexeme + optional value + source position.
Lexeme, the raw substring of source text that a token was scanned from.
Token type, the category label (NUMBER, IDENTIFIER, LET) the parser will make decisions on.
Literal, a token whose lexeme encodes a runtime value (string, number); the lexer converts it once and stores the value on the token.
Keyword / reserved word, an identifier shaped lexeme claimed by the language (let, if); reserved because the lexer always classifies it as the keyword, never as a user name.
Maximal munch, the longest match rule: when multiple tokens could match at the current position, the longest one wins.
Lookahead, examining upcoming characters without consuming them (peek, peekNext); our language needs at most two.
Lexical error, a spelling failure: a character no token can start with, or an unterminated string.
EOF token, synthetic final token marking end of input, emitted so the parser never has to bounds check.
Lexical grammar, the set of rules defining valid tokens; typically regular (finite state), which is what makes the simple scanning loop sufficient.

Going deeper.
Robert Nystrom, Crafting Interpreters, ch. 4 "Scanning", the canonical walkthrough of exactly this lexer (for Lox, in Java); our tiny language's lexer is structurally the same machine. Free online at craftinginterpreters.com. Chapter 16 ("Scanning on Demand") revisits lexing for the C bytecode VM and shows a lexer that hands out tokens one at a time instead of building a list, a preview of how rung 5's compiler will want to consume them.
Aho, Lam, Sethi, Ullman, Compilers: Principles, Techniques, and Tools (the Dragon Book), ch. 3 "Lexical Analysis", the formal treatment: regular expressions, finite automata, and the theory of why lexical grammars are scannable by a state machine. Heavier than you need for this rung; the reference when you want the math.
Lex/Flex documentation, the classic lexer generators: you write the lexical grammar as regexes, they generate the scanner. Worth skimming to see the same maximal munch and longest match rules stated as tool guarantees.
Abelson & Sussman, SICP, notably doesn't have a lexing chapter: Scheme's syntax is so uniform that read gets s expressions almost for free. Realizing why SICP can skip what cost us a whole rung is its own little lesson about syntax design.

Check yourself.
Define lexeme, token type, and token, and explain why the parser cares about types while the interpreter cares about values.
State the maximal munch rule and use it to explain how letx, and orchid are each lexed.
Why must keyword classification happen after the identifier is fully scanned, not during? Give a concrete input that breaks the other order.
Your rung 3 parser reports a syntax error on the valid program. Name two lexer bugs from this lesson that could cause that, and how you'd distinguish them from the token dump.
What are the only two lexical errors in our tiny language, and what should the lexer do after finding one?

Answers
The lexeme is the raw source substring; the token type is its category (NUMBER); the token bundles type + lexeme + converted value + line. The parser makes structural decisions ("declaration or expression?") purely from the type sequence, never re reading characters; the interpreter needs the actual runtime value (the number 10), which the lexer converted once so nobody downstream re parses digit strings.
Maximal munch: when multiple tokens could match at the current position, the longest match wins. letx, identifier rules can match all four characters, which beats the three character keyword let, so it's one IDENTIFIER., the two character operator beats alone, so it's one LESS EQUAL. orchid, six identifier characters beat the two character keyword or, so it's one IDENTIFIER.
Because keyword vs identifier is decided by the complete lexeme, and mid scan you don't yet know where the lexeme ends. If you classify on l e t seen so far, the input letter wrongly lexes as LET +. Correct order: munch maximally, then look the finished lexeme up in the keyword table.
(a) First match instead of longest on operators: emitted as GREATER then EQUAL, so the parser sees. In the token dump you'd see two operator tokens where one belongs. (b) Off by one consumption at a token boundary (consuming the char that ended the previous token): a character goes missing from a following token, so the dump shows a mangled lexeme like or a swallowed paren. Both are visible immediately in the token dump, which is why the dump tokens driver is worth keeping.
An unexpected character (one that can't start any token, like ) and an unterminated string. In both cases: report the error with its line number to stderr, set the had error flag, and continue scanning so all lexical errors in the file surface in one run; the caller checks the flag before handing tokens to the parser.

TL;DR.
The lexer turns a character stream into a token stream, spelling only, zero grammar; it will happily tokenize structural nonsense.
A token = type + lexeme + optional converted value + line number; the parser consumes types, the interpreter consumes values, errors use lexeme + line.
The whole machine is one loop: skip whitespace/comments, then dispatch on the first character of the next token.
Maximal munch: longest match wins, letx is one identifier, is one operator; this is the rule that resolves every "where does the word end?" ambiguity.
Keywords are checked after the munch, by table lookup on the finished lexeme, never mid scan.
At most two characters of lookahead (peek, peekNext) suffice, because lexical grammars are kept deliberately simple (regular).
Only two lexical errors exist here: unexpected character and unterminated string, report, flag, keep scanning.
Emit a synthetic EOF token so the parser never bounds checks.
Artifact: lexer.js for the tiny language, proven against a hand checked gauntlet file, rung 3's parser consumes exactly these tokens.


Part 7. Parsing And The Ast.

Parsing and the AST.
Turn the flat token stream into the program's true tree structure with a grammar you can read and a recursive descent parser you can write by hand.

Tier: 3/10 Parser Builder Lesson handle:

Intuition.

The lexer gave you words. Parsing gives you sentences, and, crucially, sentence structure.

Consider the English sentence "the old man the boats." Every word is a valid English word; a lexer would pass it happily. But your brain initially mis parses it: it wants "the old man" to be a noun phrase, then hits "the boats" and has nowhere to go. The correct parse is that "the old" is the noun ("old people") and "man" is the verb ("to man the boats"). Same words, radically different structure, radically different meaning.

Source code has the same property. The token stream could in principle mean (which is ) or (which is ). The tokens don't tell you which. The grammar does, subtraction is left associative, so it's. A parser is the machine that takes a flat sequence of tokens and recovers the one structure the grammar says it has, or reports an error if no such structure exists.

The output is a tree, because expression and statement structure is a tree: operators have operands, which may themselves be operations. isn't a list of five tokens, it's a node whose left child is and whose right child is a node holding and. That tree, the abstract syntax tree (AST), is the first data structure in the pipeline that actually captures what the program means. Everything downstream, the tree walking interpreter in Lesson 4, the bytecode compiler in Lesson 5, and conceptually even TurboFan's optimizing pipeline, consumes structure, not text. Parsing is where structure is born.

What's actually happening.

Grammars: the spec for structure.

A context free grammar (CFG) is a set of rules describing every string of tokens that counts as a valid program, and, implicitly, the tree structure of each one. Each rule (a production) says "this kind of thing expands into this sequence of other things." Names of rules are nonterminals; actual tokens are terminals.

Here's the expression grammar for our tiny language, in the EBNF ish notation Nystrom uses in Crafting Interpreters ( means zero or more, means alternatives, means optional):

Read as: "a term is a factor, followed by zero or more (plus or minus, factor) pairs." So is one term containing three factors.

Two things are hiding in this grammar's shape, and they're the whole trick:

Precedence is encoded by layering. Notice the chain: equality is built from comparisons, which are built from terms, which are built from factors, and so on down to primary. Each rule only ever references rules of higher precedence beneath it. That means a can live inside an operand of, but a bare can never live inside an operand of without parentheses. When you parse, the term rule parses as its first factor, sees, then parses its next factor, and the factor rule greedily consumes as a unit. Multiplication binds tighter because it lives lower in the grammar, closer to the atoms. Nobody writes an precedence check anywhere; the stratification does it.

Associativity is encoded by the loop (or the recursion). is a flat repetition. When we implement it as a loop that repeatedly wraps the accumulated result as the left operand of a new node, we get left associativity: becomes. Contrast, that rule references itself on the right, so nests rightward. Right recursive rule, right associative operator. (When our language grows assignment, will use the same right recursive shape, because assignment is right associative.)
Common misconception: "The parser decides precedence when it sees the operators, by comparing their priority numbers at runtime." In a recursive descent parser there is no priority table and no comparison, precedence is frozen into the call structure of the grammar. term calls factor, never the reverse (except through the parenthesized expression escape hatch in primary). If your mental model has the parser "deciding," you'll be confused the first time you trace one; if your model is "each rule is a floor of a building and tokens fall to the lowest floor that accepts them," the trace becomes obvious. (There is a real technique that uses priority numbers at parse time, Pratt / operator precedence parsing, which Nystrom uses for clox, but classic recursive descent is not it.)

Parse trees vs. ASTs.

If you followed the grammar literally, would produce a tower: an expression node containing an equality node containing a comparison node containing a term node containing two factors each containing a unary containing a primary. That fully faithful tree is the parse tree (or concrete syntax tree). It's what the grammar formally derives, and it's almost useless, most nodes are single child pass throughs that exist only to encode precedence, which has already done its job by the time the tree exists.

The abstract syntax tree throws all that away. is just:

Three nodes. No equality, no factor, no parentheses nodes either, keeps no record of the parens, because the tree shape already says the addition happens first. The AST keeps exactly the structure that later stages need and nothing else. This is why it's called abstract: it abstracts away the syntactic scaffolding.

Our tiny language needs a small zoo of node types. For expressions: Literal, Grouping is optional (many ASTs skip it; Nystrom keeps it and so will we, because it makes the printer clearer and costs one tiny class), Unary, Binary, Variable. For statements: ExpressionStmt, PrintStmt, VarDecl, Block. In JavaScript we don't need classes with visitors, plain tagged objects work fine:

The AST for: precedence and associativity are now shape, the outer node is the last, loosest operation, and every question about evaluation order is answered by parent child structure alone.

Note what the diagram shows: the root is (the last operation to run, because left associativity made it the outermost wrap), grabbed and before / could, and unary minus nested inside multiplication because unary sits below factor in the grammar.

Recursive descent: the grammar, transliterated.

Recursive descent is the technique of turning each grammar rule into one function, where alternatives become if/switch, repetition becomes while, and rule references become function calls. It's called "descent" because it walks down the grammar from the coarsest rule toward the atoms, and "recursive" because rules refer to each other (and to themselves) cyclically, primary can loop back up to expression through parentheses, which is exactly how works.

It is a top down, predictive parser: at each point it decides what to do by peeking at the current token (one token of lookahead is enough for our grammar, it's LL(1) ish in spirit, though hand written parsers cheat freely when they need to). It's the technique behind many production front ends, GCC's C++ parser and V8's JavaScript parser are hand written recursive descent, precisely because it's fast, debuggable with an ordinary stack trace, and gives you total control over error messages.

The parser object holds the token array and a cursor, exactly like the lexer held the character array and a cursor. One rung up the ladder, same skeleton:

Now the rules. Watch how mechanically each production becomes code:

Look at the left associativity mechanism in term: each loop iteration takes the entire tree built so far and makes it the left of a new node. That is the shape, produced by a while loop, no recursion needed. And look at unary: it calls itself for the operand, so nests rightward. Loop for left assoc, self recursion for right assoc, that's the whole rule.

Trace and the call structure is the derivation:

The parenthesis in primary is a wormhole back to the top of the grammar, that single recursive edge is what lets expressions nest to any depth.

Why not just. other ways?.

Recursive descent has one classic landmine: left recursion. The "natural" grammar rule (a term is a term plus a factor) transliterates into, infinite recursion, instant stack overflow, before consuming a single token. That's why our grammar uses the repetition form instead: same language, same left leaning trees (thanks to the loop), no left recursion. Bottom up parsers (LR, LALR, the yacc/bison family) handle left recursion natively and accept a strictly larger class of grammars, but you don't write them by hand; a generator writes a table driven automaton for you. The industry has drifted heavily toward hand written recursive descent anyway, because error recovery and diagnostics, the things users actually feel, are much easier to craft by hand. There's also Pratt parsing (top down operator precedence), which collapses the whole equality becomes. becomes factor tower into one loop plus a table of binding powers; it shines when you have dozens of operators. Nystrom covers it in the clox half of Crafting Interpreters. For six precedence levels, the tower is clearer, so we use the tower.

Statements and error recovery.

Expressions alone don't make a language. The statement grammar sits above the expression grammar:

Statements introduce the parser's second job: surviving errors. When primary finds garbage, throwing away the whole file after reporting one error makes for a miserable tool, real compilers report many errors per run. The standard hand rolled technique is panic mode recovery with synchronization: on error, throw an exception to unwind out of whatever half parsed rule you're in, catch it at the statement level, then synchronize, discard tokens until you reach something that looks like a statement boundary (a behind you, or a keyword like var/print/if ahead of you), and resume parsing the next statement fresh.

Synchronization is a heuristic, not a proof, after an error the parser may misread a few tokens and emit one or two cascade errors that aren't real. That's an accepted tradeoff; the goal is "report most of the real errors, few fake ones," not perfection.

Panic mode recovery: one bad statement costs you that statement, not the rest of the file.

The workflow (copy this).

The order matters: grammar first, on paper, before any code. Writing parser code against a grammar you haven't pinned down is how you end up with a parser that encodes precedence three different ways in three places.
Write the grammar in EBNF, comment block it at the top of parser.js. One precedence level per rule, loosest at the top, atoms at the bottom. becomes Verify: hand derive on paper from the grammar; the derivation should force deeper than with no judgment calls on your part.
Check for left recursion. Scan every rule: does any alternative start with the rule's own name (directly or through a chain)? Rewrite as. becomes Verify: no rule's first symbol reaches itself.
Define AST node shapes, one plain object shape per construct, type tag plus payload fields. Keep the token (or at least its line number) on nodes; you will want it for error messages in Lesson 4. becomes Verify: you can write the node for by hand.
Build the parser skeleton: token array, cursor, and the five helpers (peek, advance, check, match, consume). becomes Verify: unit test match consumes on hit and doesn't on miss.
Transliterate rules top down, one function per rule, testing each level as you go: get primary working on literals, then unary, then factor. becomes Verify at each level: parse an input that exercises just that level and inspect the tree.
Write the AST printer (parenthesized prefix form, next section), this is your microscope for everything after. becomes Verify: prints.
Add statements and synchronization. becomes Verify: a file with a syntax error in statement 2 of 4 still reports the error and parses statements 3 and 4.
Throw your Lesson 2 torture inputs at it, plus new structural ones: deep nesting, mixed associativity, chained unary, and every malformed thing you can think of, a stray. becomes Verify: every valid input has the tree you predicted before running; every invalid input produces an error naming the right token, never a crash or a silent wrong tree.

Produce the artifact.

Build parser.js + astprint.js for the tiny language, with a written test transcript. This extends the Lesson 2 repo; the lexer's token stream is your input.

Requirements:
Full expression grammar as given above: equality, comparison, term, factor, unary, primary, grouping, plus Variable for identifiers.
Statements: var declarations (with optional initializer), print statements, expression statements, and blocks. parse returns an array of statement nodes.
AST printer that renders any tree in parenthesized prefix notation, renders as. Twenty lines, and it's the single highest leverage debugging tool you'll build in this guide: Lessons 4 and 5 both start from "print the tree, then make the next stage agree with it."
Error recovery: panic mode with synchronize. Errors carry the offending token's line and lexeme.
The transcript: at least 12 inputs. For each, write down the tree you expect (prefix form) before running, then paste actual output. Must include: one input proving beats; one proving is left associative ( becomes, i.e. 2, not 6); one proving unary right associativity; one proving parens override precedence; three malformed inputs showing recovery (multiple errors from one file); and this ambiguity probe, is it or? Predict from the grammar, then check. (The grammar says unary is below factor, so the negation binds to alone. If you predicted that from the rule stack without running it, the rung is yours.)

Definition of done: a teammate could pipe any tiny language source through and see the program's structure; wrong programs produce per statement errors, not crashes; and your transcript shows predictions matching outputs, including at least one prediction you got wrong initially and corrected (if you got all 12 right first try, add harder cases until something surprises you, the surprise is the learning).

Pitfalls.
Left recursion by transliteration. You write the associativity natural rule directly into code and blow the stack on the first token. Always convert to the loop form; get left associativity from the "wrap the accumulated expr as left child" pattern, not from grammar left recursion.
Encoding precedence twice. Half the levels in the grammar tower, plus an ad hoc check in code "just to be safe." Now you have two sources of truth and they will disagree. The tower alone is sufficient; delete the checks.
Confusing the parse tree with the AST. Building a node per grammar rule gives you towers of single child wrappers that every later stage must tediously skip. The grammar rules are instructions for the parser, not node types. Emit only meaningful nodes.
match vs consume confusion. match is optional ("if there's a here, take it"); consume is mandatory ("there had better be a here"). Using match where you need consume silently swallows syntax errors, parses "fine" and the missing paren surfaces as a bizarre error three statements later.
Forgetting the token position on AST nodes. The parser is the last stage that knows line numbers cheaply. If nodes don't carry them, Lesson 4's runtime errors become "type error: somewhere." Stash line (or the whole token) on every node now.
Synchronizing too eagerly or not at all. No synchronization becomes one typo produces 40 cascade errors. Synchronizing to the very next token becomes you re enter the error state immediately and loop. Statement boundaries (semicolons, statement keywords) are the sweet spot.
Testing only valid inputs. A parser's quality is mostly its behavior on invalid input, that's what users feed it all day. Half your test transcript should be malformed programs.

Terms used.
Context free grammar (CFG): a set of production rules defining which token sequences are valid and what structure they have.
Production / nonterminal / terminal: one grammar rule / a rule name that expands further / an actual token that appears in the input.
Precedence: which operator binds tighter ( over ); encoded by the layering of grammar rules.
Associativity: how same precedence operators group ( becomes left: ); encoded by loop and wrap (left) or self recursion (right).
Parse tree (concrete syntax tree): the tree that follows the grammar literally, one node per rule application; mostly scaffolding.
Abstract syntax tree (AST): the condensed tree keeping only semantically meaningful structure; the pipeline's central data structure.
Recursive descent: top down parsing technique, one function per grammar rule, lookahead decides alternatives.
Lookahead: the not yet consumed token(s) the parser peeks at to decide what to do; ours uses one.
Left recursion: a rule whose expansion begins with itself; fatal to recursive descent, rewritten as repetition.
Panic mode recovery / synchronization: on error, unwind to a statement boundary, discard tokens to a likely safe point, resume; enables multiple errors per run.
Pratt parsing: an alternative top down technique using per operator binding powers instead of a rule tower; used in clox.

Going deeper.
Robert Nystrom, Crafting Interpreters, chapters "Representing Code" (context free grammars, AST design, the parse tree vs AST distinction) and "Parsing Expressions" (this exact recursive descent tower, plus panic mode recovery); later, "Compiling Expressions" in the clox half presents the Pratt parsing alternative. This lesson is deliberately close to jlox's parser so the book can be your second pass.
Abelson & Sussman, Structure and Interpretation of Computer Programs, ch. 4, instructive by contrast: the metacircular evaluator has almost no parser, because Lisp programmers write the AST directly as parenthesized lists. Seeing a language where parsing nearly vanishes sharpens your sense of what parsing is for.
Aho, Lam, Sethi & Ullman, Compilers: Principles, Techniques, and Tools (the Dragon Book), chs. 2 & 4, the formal treatment: grammar classes, FIRST/FOLLOW sets, LL vs LR, table driven parsing. Reference material, not a first read.
Vaughan Pratt, "Top Down Operator Precedence" (1973), the original Pratt parsing paper; Nystrom's blog post "Pratt Parsers: Expression Parsing Made Easy" is the friendly modern rendition.

Check yourself.
In the grammar tower, factor (which handles and ) sits below term (which handles and ). Explain, in terms of what the running parser actually does, why that placement makes bind tighter than in.
Why does the "natural" rule crash a recursive descent parser, and what's the standard rewrite? How do you still get a left leaning tree from the rewrite?
Your parser produced for. What does that tree evaluate to, what should it evaluate to, and which specific implementation mistake produces this shape?
What's the difference between a parse tree and an AST, and give one concrete piece of information the AST deliberately throws away.
Describe panic mode recovery: what triggers it, what "synchronizing" means concretely, and why we accept that it sometimes reports errors that aren't real.

Answers
term parses via factor, sees, and calls factor for the right operand. factor doesn't just grab, it runs its own loop, sees, and consumes as a complete unit before returning. So the node is fully built inside the recursive call and comes back as a finished subtree, which term installs as the right child of. Lower in the tower = parsed deeper in the call stack = deeper in the tree = binds tighter.
term would begin by calling before consuming any token, infinite recursion, stack overflow. The rewrite is repetition, implemented as a loop. Left leaning trees come from the wrapping pattern inside the loop: each iteration builds a new Binary node whose left child is the entire expression accumulated so far.
= =; correct is =. That right leaning shape comes from implementing the rule with self recursion for the right operand, e.g., instead of a loop that wraps leftward. Recursion on the rule itself gives right associativity; the loop gives left.
The parse tree records every grammar rule application, including single child pass through nodes  whose only job was encoding precedence during parsing. The AST keeps only meaningful nodes. Concrete discards: the pass through rule nodes, and parentheses, 's grouping survives only as tree shape (mostly; a lightweight Grouping node is an optional convenience).
Triggered when the parser demands a token that isn't there (consume fails) or finds no valid alternative (primary falls through). It throws, unwinding out of the half parsed statement to the declaration catch. Synchronizing = discarding tokens until just past a or just before a statement keyword (var, print, if.), then resuming with the next statement. Because the parser guesses where the "next statement" starts, a bad guess can misparse a few tokens and emit cascade errors, accepted, because reporting many real errors per run beats stopping at the first one.

TL;DR.
Parsing recovers the tree structure a flat token stream implies; the AST is that tree with all syntactic scaffolding removed, the first artifact that captures meaning.
A grammar's layering encodes precedence: each rule references only tighter binding rules below it; beats because factor sits below term.
Associativity is mechanical: loop and wrap left for left associative operators, self recursion for right associative ones.
Recursive descent = one function per rule; alternatives becomes if, repetition becomes while, rule reference becomes call. It's what V8 and GCC use, hand written.
The parenthesis in primary recursing back to expression is the single edge that enables arbitrary nesting.
Left recursion  kills recursive descent instantly; rewrite as repetition.
match = optional consume; consume = mandatory or error. Mixing them up swallows syntax errors.
Error recovery is panic mode: throw, catch at the statement level, discard to a statement boundary, continue, many errors per run, occasional cascades accepted.
Artifact: parser.js + astprint.js + a prediction first test transcript; must print and must print.
The AST printer is your microscope for Lessons 4 5; the tree it shows is exactly what the interpreter walks and the bytecode compiler flattens.


Part 8. Tree Walking Interpreter.

The Tree Walking Interpreter.
Evaluate the AST directly with a recursive eval, environments for scope, and closures that capture their birth environment, then see precisely why this elegant design is slow.

Tier: 4/10 Interpreter Author Lesson handle:

In lesson 3 you built a parser that turns tokens into an AST. That tree is not a description of a program, it is the program, in structural form. This lesson makes it run. No bytecode, no VM, no machine code: we walk the tree and compute as we go. This is the simplest complete strategy for executing a language, it's the one Nystrom's Crafting Interpreters spends its entire first half on (jlox), and it's the conceptual ancestor of every fancier technique in rungs 5 10. You cannot understand what bytecode buys you (lesson 5) until you've felt what tree walking costs.

Intuition.

Imagine you're a bureaucrat executing a company policy document. The policy is a nested outline: section 3 says "compute the bonus as defined in subsection 3.2, then apply the cap from subsection 3.4." You don't read the document left to right like prose, you traverse it. To resolve section 3 you must first recurse into 3.2, get an answer, carry it back up, recurse into 3.4, and combine. Every nested clause is a sub errand; you finish the outer errand only after all the inner ones report back.

That's a tree walking interpreter: the AST is the outline, and eval is the bureaucrat. Evaluating means visiting the node, which cannot answer until it visits the node, which cannot answer until it visits and. Answers flow up the tree; the recursion order is the evaluation order.

Now add the second character: the bureaucrat carries a rolodex of name to value bindings, the environment. When the policy says "the bonus," the bureaucrat looks up "bonus" in the rolodex. When execution enters a new block or function, the bureaucrat starts a fresh page in the rolodex that is stapled on top of the old one: new names go on the new page, but lookups fall through to the pages underneath. That stapling, a chain of environments, each pointing to its parent, is the entire mechanism behind scope, shadowing, and closures.

And the punchline for closures: when a function is created, the bureaucrat photographs which rolodex was open at that moment and staples the photo to the function. When the function is later called, maybe from a completely different office, it reopens that rolodex, not the caller's. A closure is just a function value that remembers its birth environment.

What's actually happening.

eval: one big recursive dispatch.

The core of a tree walker is a single recursive function, call it, that switches on the node's type and returns a value. Every case is a small, honest rule:

Notice what's not here: no instruction pointer, no explicit stack, no "next statement" bookkeeping. The host language's call stack is the interpreter's control state. When evaluate recurses into node.left, the pending Binary case sits in a JavaScript stack frame waiting. Your language's evaluation order is inherited directly from the host's recursion order. This is why a tree walker is so short to write, you're borrowing the host's control machinery for free, and it's also why deep recursion in the interpreted program can blow the host's stack. (Nystrom's jlox has exactly this property.)

Two kinds of tree nodes get treated differently, and it's worth being crisp about it:
Expressions produce a value.
Statements produce an effect. They evaluate to nothing (or a unit/null value) but mutate the environment or the world.

In Crafting Interpreters this split shows up as two visitor interfaces (Expr vs Stmt); in a dynamically typed host you can fold both into one evaluate, but keep the conceptual line sharp, it matters again in lesson 5 when statements compile to instructions that leave nothing on the VM stack.

Environments: scope as a linked chain of maps.

An environment is a map from names to values plus a pointer to an enclosing environment:

Three deliberate design choices are hiding in those 20 lines:
define vs assign are different operations. creates a binding in the current scope even if an outer x exists, that's shadowing. walks outward to find an existing binding and mutates it. Languages that conflate these (pre JavaScript silently creating globals on assignment) are widely regretted.
Lookup is a chain walk. get is O(depth of scope nesting), and each hop is a hash map probe. Remember this; it's one of the named costs in the "why slow" section.
A block creates a child environment. Evaluating builds, runs the statements inside it, and discards it after. Inner lets vanish when the block ends; outer names remain visible the whole time.

Note the While case: the interpreted loop is implemented by a host language loop. Again, borrowed machinery.

The chain structure is the whole story of lexical scope, so look at it once as a picture:

Every name lookup walks parent pointers outward, and a closure is a function value holding a private pointer into this chain.

Closures: functions that carry their birth environment.

Here is the single most important mechanism in this lesson. A function declaration evaluates to a function value, and that value stores two things: the code (the AST of parameters and body) and the environment that was current at declaration time:

The load bearing line is. The call's environment is a child of the environment where the function was defined, not where it was called. That one choice gives you lexical (static) scope. Chain to env instead, the caller's environment, and you get dynamic scope, where a function sees whatever variables its caller happens to have. Early Lisps did this by accident of implementation; Scheme's insistence on lexical scope (which SICP inherits and champions) is one of the field's decisive corrections.

Watch it work:

When makeCounter runs, a call environment is created holding. tick is declared inside it, so tick.closure points at that environment. makeCounter returns and its stack frame is gone, but the environment object survives, because tick holds a reference to it. Each c creates a fresh call env whose parent is that captured env, finds count one hop up, and mutates it. The counter's state lives in a heap allocated environment that outlived the call that created it. In a tree walker, closures fall out of two decisions: environments are heap objects, and functions capture a pointer to one. No extra mechanism needed.

Also note the ReturnSignal trick: return deep inside nested blocks needs to unwind to the nearest call boundary, and the cheapest honest way in a tree walker is to throw a sentinel exception and catch it in Call. Crafting Interpreters does exactly this in jlox. It's not a hack; it's using the host's stack unwinding for your language's control flow, the same borrowing pattern as before.

The metacircular view: eval and apply.

Step back and squint at what you built, because SICP (chapter 4) gives it a beautiful shape. There are really only two functions:
eval(expression, environment), dispatch on the expression's form. Literals are themselves; variables are looked up; special forms (if, let, fn) follow their own rules; and a call form evaluates the operator and operands, then hands off to, apply(function, arguments), extend the function's captured environment with parameter bindings, then eval the body in that new environment.

Eval calls apply for every function call; apply calls eval to run the body. The pair recurses in mutual embrace, and that loop is the interpreter. Everything else, the environment class, the value representations, the error handling, is supporting cast.

The eval/apply handshake, eval dispatches on syntax, apply extends the closure's environment and re enters eval, is the entire engine.

SICP's version is metacircular: a Scheme interpreter written in Scheme, where the tower gets philosophically interesting (the host's eval is itself the same shape as the one you're writing). You don't need the full metacircular construction for this rung, but you should recognize that your evaluate + your Call case are eval and apply, and that this two function skeleton is the common ancestor of every interpreter you'll ever read.
Common misconception: "A closure copies the values of the variables it uses." No, it captures a reference to the environment, not a snapshot of values. That's why two closures created in the same scope share mutations (makeCounter returning both tick and peek would show them agreeing), and why the classic loop bug exists: create three closures inside a loop that shares one environment for the loop variable, and all three see the final value. JavaScript's var in a loop bug and the reason let per iteration bindings fixed it is exactly this distinction, playing out in a real engine.

Why tree walking is slow, the honest itemized bill.

A tree walker is typically slower than a bytecode VM for the same language, often by a large integer factor, and slower than optimized native code by orders of magnitude. (Nystrom reports his C bytecode VM, clox, dramatically outperforming the Java tree walker jlox; exact ratios depend on workload and hosts, so treat any single number you see with lesson 10 suspicion.) The costs are specific and worth naming individually, because lessons 5 8 are, one by one, the antidotes:
Pointer chasing kills locality. AST nodes are individually heap allocated objects scattered across memory. Walking the tree means following child pointers to unpredictable addresses, cache miss after cache miss. A bytecode VM replaces the tree with a flat, dense array of instructions read sequentially, which is what caches and prefetchers are built for. (Lesson 5's headline.)
Dispatch overhead per node. Every single node visit pays for a switch on node type (or a virtual method call in the visitor pattern). Evaluating costs three dispatches plus recursion bookkeeping for what native code does in one add instruction. The work per unit of overhead is tiny.
Host stack recursion instead of a flat loop. Each node visit is a real host function call: frame setup, argument passing, return handling. A VM's dispatch loop is one function running a tight loop, no per node call overhead, and your language's recursion depth stops being hostage to the host's stack limit.
Environment lookups are hash probes on a chain. Every variable read walks parent pointers doing map lookups keyed by string name, every time, even though the variable's location never changes after parsing. A VM resolves locals to array slot indices at compile time, a lookup becomes. (And lesson 8's inline caches are the same idea applied to object properties.)
Everything re derived, nothing remembered. The tree walker re inspects the same nodes and re decides the same types on every loop iteration. It learns nothing from execution. Tiered JITs (lessons 6 7) exist precisely because remembering what you observed, types, hot paths, shapes, is where the big wins live.

Every box is per node overhead paid on every execution, the flat bytecode loop of lesson 5 deletes the pointer chases and host calls; slot indexed locals delete the hash probes.

So why does anyone ship a tree walker? Because it's correct, small, and fast to build, the perfect reference implementation, DSL engine, or config language evaluator. Early Ruby (pre 1.9, "MRI") was a tree walking interpreter powering enormous production systems; Ruby 1.9 moved to a bytecode VM (YARV) for the reasons itemized above. Speed is a feature you buy when the language earns it.

The workflow (copy this).

The order matters: each step is testable before the next exists.
Define your value domain. Decide what runtime values exist (numbers, booleans, strings, null, functions) and how truthiness works (e.g., Lox's rule: false and nil are falsey, everything else truthy). Write isTruthy and an equals. becomes verify: unit test these two functions alone.
Evaluate expressions, no variables. Literals, grouping, unary, binary. Wire a REPL: read a line, lex, parse, evaluate, print. becomes verify: prints; prints (precedence from lesson 3 survives evaluation).
Add runtime errors. A RuntimeError type carrying the offending token/position; catch it at the REPL top level. Adding a number to a boolean should report a clean error with a location, not crash the host. becomes verify: produces one friendly line.
Add the Environment class and statements. let, assign, print, expression statements. Global scope only. becomes verify: prints; assigning to an undeclared name errors.
Add blocks and nesting. Block creates a child environment. becomes verify: the shadowing gauntlet, an inner that shadows, prints, and disappears when the block ends.
Add control flow. if/else, while, logical and/or with short circuit (evaluate the right side only when needed, this is a semantic requirement, not an optimization). becomes verify: a while loop counts to 10; does not call explode.
Add functions and returns. Function values capturing env, the Call case chaining to callee.closure, arity checking, ReturnSignal. becomes verify: recursive returns, recursion exercises call envs, returns, and arithmetic at once.
Prove closures. Run makeCounter. If c prints then, your environments are heap lived and capture works. If it prints then, you're creating the call env from the wrong parent or copying instead of referencing. becomes verify: the counter counts.
Only then, measure. Time or a million iteration loop in your interpreter vs. the host language directly. Don't record the ratio as a truth about interpreters (lesson 10 will explain why); record it as a felt cost you'll compare against your own lesson 5 VM on the same programs.

Produce the artifact.

Build the tree walking evaluator for the tiny language you've been growing since lesson 2, and prove the rung with a closure demo and a written slowness audit.

Requirements:
covering: literals, unary/binary operators, grouping, variable declaration/read/assignment, blocks, if/else, while, logical operators with short circuit, function declarations, calls with arity checking, return, and a print statement.
An Environment class with define / get / assign and parent chaining, plus runtime errors that carry source positions from your lesson 2 tokens.
A REPL and a file runner mode.
The acceptance suite, commit these as test programs with expected output:
fib.tiny, recursive Fibonacci, becomes.
counter.tiny, makeCounter; two calls print.
shadow.tiny, three nesting levels of, printing at each level on the way in and out, demonstrating shadowing and restoration., the discriminator: declare, define, call show, then inside a new block declare and call show again. A lexically scoped interpreter prints outer twice. If yours prints inner the second time, you've built dynamic scope by accident, the Call case is chaining to the caller's env instead of callee.closure. This one test catches the single most common tree walker bug.
A slowness audit (half a page, in the repo's README): run one loop heavy program under your interpreter, then walk your own code and mark the five cost centers from this lesson, where the pointer chases happen, where the dispatches are, where hash lookups occur per iteration. This audit becomes your before picture for lesson 5.

Done means: all four test programs produce their expected output, prints outer twice, and the audit names concrete lines in your own source.

Pitfalls.
Chaining the call environment to the caller instead of the closure. The dynamic scope bug. It passes every test that doesn't specifically discriminate, recursion works, counters often work, and then breaks bizarrely when a function is called from a scope with clashing names. exists to catch it.
One environment per function instead of per call. If you create the parameter environment once when the function is defined, recursive calls stomp each other's arguments and fib returns garbage. Every call gets a fresh.
Forgetting that blocks need their own environment. Skipping the child env for Block makes inner lets leak outward; shadowing then overwrites instead of shadowing, and the outer variable is corrupted after the block exits.
Evaluating both sides of and/or before deciding. Treating logical operators like arithmetic ones evaluates the right operand unconditionally, breaking short circuit semantics, now crashes on null. Special case them in evaluate; they cannot be ordinary binary ops.
Letting host exceptions leak as your error story. A bad program should yield your runtime error with your source position, not a host stack trace. Distinguish your RuntimeError (catch at the REPL) from genuine interpreter bugs (let those crash loudly, they're yours to fix).
Using the return exception for more than returns. The ReturnSignal throw must be caught only by the Call case. If a generic catch in your Block or loop handling swallows it, return inside a loop silently stops working.
Premature optimization of the tree walker. Caching environment lookups, interning names, flattening hot nodes, you're now hand building a worse version of lesson 5. Keep the tree walker simple and correct; it's about to become your reference implementation for validating the bytecode VM's behavior.

Terms used.
Tree walking interpreter, an interpreter that executes a program by recursively traversing its AST, computing each node's result directly.
Environment, a runtime map from variable names to values, with a pointer to an enclosing (parent) environment.
Environment chain / scope chain, the linked sequence of environments walked outward during name lookup.
Shadowing, an inner scope binding with the same name as an outer one, hiding it for the inner scope's duration.
Lexical (static) scope, name resolution determined by where code is written; a function sees the environment of its definition site.
Dynamic scope, name resolution determined by who calls; a function sees its caller's variables. Almost always a bug in modern language design.
Closure, a function value paired with a reference to the environment where it was created.
eval/apply, SICP's two mutually recursive halves of an interpreter: eval dispatches on expression form; apply binds arguments in an extended environment and evals the body.
Metacircular evaluator, an interpreter for a language written in that same language (SICP ch. 4's Scheme in Scheme).
Special form, a syntactic construct (like if or and) whose subexpressions are not all evaluated eagerly; it has its own evaluation rule.
Truthiness, the language's rule for which values count as true in a condition.
Arity, the number of arguments a function expects; checked at call time in dynamic languages.
Locality (cache locality), how tightly memory accesses cluster; sequential access is fast, pointer chasing scattered heap objects is slow.

Going deeper.
Robert Nystrom, Crafting Interpreters, Part II (jlox, Java): the chapters "Evaluating Expressions," "Statements and State," "Functions," and "Resolving and Binding." That last chapter adds a resolver pass that computes each variable's scope distance at parse time, a taste of lesson 5's compile time thinking, and his fix for a subtle closure/mutation edge case worth reading even if your tiny language dodges it.
Abelson & Sussman, Structure and Interpretation of Computer Programs, chapter 4, the metacircular evaluator. Read 4.1 for eval/apply in its purest form; skim 4.1.5's "data as programs" discussion for the philosophical payoff.
Nystrom's "Baby's First Garbage Collector" (blog post), your closures keep environments alive; in a host with GC you got memory management for free. This post shows what you'd owe in a non GC host.
Ruby YARV history, Koichi Sasada's work replacing Ruby's tree walker with a bytecode VM in Ruby 1.9 is the best documented real world case of exactly the lesson 4 to lesson 5 transition you're about to make.

Check yourself.
When evaluate handles a function call, which environment does the new call environment take as its parent, and what scoping discipline results if you pick the other option?
Explain, mechanism by mechanism, why makeCounter's counter keeps counting after makeCounter has returned. What object survives, and who keeps it alive?
What is the difference between define and assign in the Environment class, and what language misfeature results from conflating them?
Name at least three distinct reasons tree walking is slow, and for each, say which later rung of this ladder addresses it.
In SICP's terms, which parts of your interpreter are "eval" and which are "apply," and how do they recurse into each other?

Answers
The parent must be callee.closure, the environment captured when the function was defined. That gives lexical scope: the function sees the variables of its definition site. Chaining to the caller's env instead gives dynamic scope, where the function sees whatever its caller has in scope, name clashes at call sites silently change behavior.
When makeCounter runs, its call creates an Environment holding count. tick is defined inside it, so the function value stores a reference to that environment (closure). When makeCounter returns, its host stack frame dies, but the Environment is a heap object kept alive by tick's reference (and tick is kept alive by the variable c). Each call to c makes a fresh call env whose parent is the captured one; walks one hop up and mutates the shared, surviving binding.
define creates a new binding in the current environment (enabling shadowing); assign walks the chain to find an existing binding and mutates it, erroring if none exists. Conflating them means assignment to an undeclared name silently creates a variable (classically: a global), sloppy mode JavaScript's most notorious footgun.
(a) Pointer chasing scattered AST nodes wrecks cache locality, lesson 5's flat bytecode array fixes it. (b) Per node dispatch and host function call overhead, lesson 5's single dispatch loop fixes it. (c) Variable lookup as string keyed hash probes along a chain, compile time slot indices (lesson 5) and, for object properties, inline caches (lesson 8) fix it. (d) Nothing is learned from execution, profiling, type feedback, and tiered compilation (lessons 6 7) fix it.
Eval is the big evaluate switch: it dispatches on node type, handles literals/variables/special forms, and evaluates operator and arguments at a call site. Apply is the body of the Call case: given a function value and argument values, it extends the function's captured environment with parameter bindings and calls eval on the body. Eval invokes apply at every call; apply invokes eval to run the body, the mutual recursion is the interpreter's engine.

TL;DR.
A tree walker executes the AST directly: one recursive dispatching on node type; answers flow up the tree; the host's call stack is your control state.
Environments are heap allocated maps chained by parent pointers; blocks and calls push child environments; name lookup walks the chain outward.
define creates in the current scope (shadowing); assign mutates an existing binding found by chain walk, keep them distinct.
Closures = function value + reference to its definition site environment. The call env's parent is callee.closure, never the caller's env, that one line is lexical vs. dynamic scope.
Closures capture the environment by reference, not values by copy, shared mutation and the classic loop variable bug both follow from this.
return unwinds via a sentinel exception caught only at the Call boundary; short circuit and/or are special forms, not ordinary binary ops.
Your evaluate + Call case are SICP's eval and apply, two mutually recursive functions that are the interpreter.
Tree walking is slow for named reasons: pointer chasing (no locality), per node dispatch, host call overhead, string keyed chained lookups, and zero learning from execution, lessons 5 8 fix these one by one.
It's still the right tool for reference implementations, DSLs, and configs: smallest correct interpreter you can build.
Artifact: full evaluator + fib / counter / shadow / test programs (the last one catches accidental dynamic scope) + a written slowness audit of your own code.


Part 9. Bytecode And The Vm.

Bytecode and the Virtual Machine.
Flatten the AST into a linear instruction stream and run it on a stack machine, trading pointer chasing for a tight fetch decode execute loop.

Tier: 5/10 VM Builder Lesson handle:

Intuition.

In the last lesson you cooked from a recipe written as a family tree. To make pancakes, your tree walking interpreter stood at the root node ("make pancakes"), asked its first child ("prepare batter") what to do, which asked its children ("crack eggs", "add flour"), each of which lived on a different page of a different notebook scattered around the kitchen. Every single step required walking to another notebook, reading a note that mostly said "go read another note," and walking back. The recipe worked, you proved that in Lesson 4, but you spent most of your time commuting between notebooks instead of cooking.

Bytecode compilation is what happens when you sit down the night before and transcribe the whole scattered tree into one flat list of numbered steps on a single card: No more "go ask the child node." No more decisions about what kind of step this is, you decided all of that while transcribing. In the morning you just run your finger down the card. Your finger is the instruction pointer. The card is bytecode. The counter space where you set down intermediate results, a cracked egg here, a mixed bowl there, always grabbing the most recent thing you set down, is the value stack. And you, mechanically executing step after step without ever re deriving the recipe's structure, are the virtual machine.

The profound part: nothing about the recipe changed. Same semantics, same result. You just paid the cost of understanding the tree once, ahead of time, instead of re paying it on every execution. That is the entire trick of this lesson, and it is the same trick, at a grander scale, that every serious language VM plays: CPython, the JVM, Lua, and V8's Ignition all run bytecode on exactly this kind of loop.

What's actually happening.

Why the tree is slow: a memory story.

Recall the shape of the tree walker from Lesson 4. To evaluate, you call, which recursively calls evaluate on the left child, dispatches on the node's type (a switch, a method lookup, or a visitor call), recurses into the right child, another Binary node, dispatches again, recurses twice more for the literals, then unwinds. Every node visit involves:
A pointer dereference to reach the child node, which lives wherever the allocator happened to put it. Nodes allocated at parse time are scattered across the heap, so each hop is a potential cache miss, the CPU stalls waiting for main memory, which costs on the order of a hundred times more than reading something already in L1 cache. (Keep that qualitative: the exact ratio varies by hardware, but "orders of magnitude" is the right mental unit.)
A type dispatch, the interpreter must rediscover, at runtime, what kind of node this is, even though that fact was fixed the moment the parser built it and will never change.
A host language function call, stack frame setup, argument passing, return handling, for every node, including trivial ones like a literal.

Notice that costs 2 and 3 are pure re derivation of static facts. The tree's structure never changes between runs of a loop body, yet the tree walker re traverses and re dispatches on it every single iteration. A loop that runs a million times pays the "figure out what this program means" tax a million times.

The bytecode compiler's insight: do the traversal once, and record its result as a flat program. Walking the tree in the right order and emitting an instruction at each step is itself just a tree walk, one final tree walk, whose output makes all future tree walks unnecessary.

What bytecode is.

Bytecode is a dense, linear array of instructions for an imaginary processor, one you design to fit your language rather than any physical chip. Each instruction is an opcode (typically one byte, hence the name) optionally followed by operands (constant table indices, jump offsets, slot numbers). Your tiny language needs maybe fifteen opcodes:

Two design choices here deserve scrutiny, because they are choices, not laws:

Stack machine vs. register machine. Our instructions take no explicit source/destination arguments for values, they implicitly operate on the top of a value stack. OP ADD means "pop two, push one." The alternative is a register machine, where instructions name their operands. Stack machines have simpler compilers (you never think about where values live; expression evaluation order is stack discipline) and denser code per instruction, but need more instructions for the same work, because values must be shuffled to and from the stack top. Register machines need fewer, fatter instructions, fewer trips through the dispatch loop. Real systems split on this: the JVM and CPython's VM are stack machines; Lua switched from a stack to a register machine in Lua 5.0 (the authors document this in "The Implementation of Lua 5.0"), and V8's Ignition is a register machine. For a first VM, build the stack machine, the compiler is dramatically simpler, and every concept transfers.

Constants live in a side table. A literal like or doesn't get inlined into the instruction stream; the compiler appends it to a per chunk constant pool and emits OP CONST with an index. This keeps instructions uniform and tiny, and lets identical constants be shared. The JVM's files have exactly this structure (they call it the constant pool too), as does CPython's co consts tuple on every code object.

The unit of compiled output, instruction array plus constant pool (plus, ideally, a parallel array of source line numbers for error reporting), is conventionally called a chunk (Nystrom's term) or a code object (CPython's).

The compiler: one last tree walk.

The bytecode compiler is structurally the same code as your Lesson 4 evaluator, a post order walk with a case per node type, except that where the evaluator computed a value, the compiler emits the instructions that will compute it later. This correspondence is the load bearing insight of the lesson:

Post order traversal of an expression tree emits exactly stack machine order. (parsed, per Lesson 3, with binding tighter) compiles to:

You may recognize this as Reverse Polish Notation, because it is. A stack machine's instruction stream is RPN with control flow bolted on.

Control flow is where the compiler earns its keep, because a flat instruction list has no if, only jumps. And here the compiler hits a bootstrapping problem: when it emits OP JUMP IF FALSE for an if, it hasn't compiled the then branch yet, so it doesn't know how far to jump. The standard fix is backpatching: emit the jump with a placeholder offset, remember the placeholder's position, compile the branch, then go back and overwrite the placeholder with the now known distance. Backpatching feels like a hack the first time and like breathing the tenth time; every real single pass code generator does it.

An becomes two forward jumps whose targets are patched in after each branch's length is known.

Locals become stack slots.

The tree walker resolved a variable by walking a chain of environment hash maps, a lookup per access, per iteration. The bytecode compiler can do better because it sees the whole scope structure at compile time: it assigns each local variable a fixed slot number, its offset from the current frame's base on the value stack, and emits instead of "hash the string x and probe a map." Variable access collapses from a hash lookup to an array index. This is one of the biggest single wins over the tree walker, and it's a preview of a theme that dominates the rest of this guide: the more facts you can pin down before execution, the less you re derive during it. (Globals, closures, and upvalues complicate this picture; Nystrom's chapters 21, 25 handle them beautifully, and our tiny artifact below sidesteps them by supporting locals only.)

The VM: fetch, decode, execute.

The virtual machine itself is almost embarrassingly small. Its entire state:
ip, the instruction pointer, an index (or raw pointer) into the chunk's code array
stack, the value stack, plus a stack top index
the chunk being executed

Its entire behavior is one loop:

This is a fetch decode execute loop, the same architecture as a hardware CPU, emulated in software. Fetch the byte at ip, decode it via the switch, execute its handler, repeat. Nothing in this loop ever asks "what kind of AST node is this?", that question was asked and answered, once, at compile time.

Compile once, then the hot loop touches only the flat code array and the flat stack, no tree, no dispatch on node types, no environment maps.

Why this is genuinely faster.

Be precise about where the win comes from, because "bytecode is faster" hides four separate mechanisms:
Locality. The code array and the value stack are contiguous memory, marched through mostly sequentially. The CPU's caches and prefetcher love this. The AST was pointer spaghetti; the chunk is a conveyor belt.
Amortized dispatch. Node type dispatch happened per node, per execution. Opcode dispatch still happens per instruction, but an opcode dispatch (index a byte, switch) is far cheaper than a polymorphic node visit, and everything else the tree walker did per node (child pointer loads, host function calls, environment lookups) is simply gone.
Precomputed answers. Operator precedence, scope resolution, branch structure, all frozen into the instruction stream. The VM never re derives them.
No host call stack abuse. The tree walker used the host language's call stack for recursion into subexpressions. The VM replaces that with its own explicit stack of plain values, no frame setup per subexpression.

How much faster, in numbers? It depends on the program, the host language, and how naive the tree walker was, so this lesson refuses to hand you a number. The honest qualitative claim, consistent with what Nystrom reports for jlox vs. clox and with the folklore around CPython and Lua: a bytecode VM over the same language is typically integer multiple faster than a straightforward tree walker, not percent faster and not thousand times faster. You'll measure your own multiple in the artifact below, and in Lesson 10 you'll learn why even your own measurement deserves suspicion.

And be equally precise about what bytecode does not buy you: it is still interpretation. Every OP ADD still runs a dozen ish host operations to perform one addition. The dispatch loop itself, fetch, switch, branch, is now the dominant overhead, which is exactly the observation that motivates JIT compilation in Lesson 6: what if, for hot code, we eliminated the loop entirely and emitted real machine instructions? Hold that thought.
Common misconception: "A virtual machine like this is the same kind of thing as VMware or a Docker VM." No. A language VM (or process VM) is a software CPU for a made up instruction set, executing one program's bytecode, the JVM, CPython's VM, your clox. A system VM virtualizes an entire physical computer, hardware, OS and all. They share a name and the fetch decode execute idea and essentially nothing else. When compiler people say "the VM," they mean the dispatch loop you just read.
Common misconception (second, subtler): "Compiled means machine code, interpreted means source code, and bytecode VMs are 'interpreted languages.'" As Lesson 1 warned, the line is blurry, and here you're standing on it. Your pipeline compiles (source becomes bytecode is real compilation: full translation to another language) and then interprets (the VM executes bytecode directly). CPython, the classic "interpreted language," does exactly this, those files are cached bytecode. Compilation and interpretation are things implementations do, in combination, not disjoint categories languages belong to.

A note on real world kin.

Everything above scales up with remarkably little conceptual change. CPython compiles to bytecode on code objects and runs a giant switch shaped loop in ceval.c (you can watch it: disassembles any Python function, do this, it's five seconds of effort and permanently demystifying). The JVM's javac emits stack machine bytecode into files with a constant pool ( disassembles it). Lua compiles to register based bytecode. V8's Ignition compiles JavaScript to register based bytecode as the first tier of the pipeline you'll tour in Lesson 7 ( shows it). Production VMs add tricks yours won't need, CPython 3.11+ uses inline cached, specialized "adaptive" instructions; many C interpreters use computed goto dispatch instead of a switch because it gives the CPU's branch predictor one predictor site per opcode handler instead of one for the whole loop, but those are optimizations of this architecture, not departures from it.

The workflow (copy this).

The repeatable procedure for adding a VM behind any AST you already have:
Design the instruction set on paper first. List your AST node types; for each, write the instruction(s) it should lower to. Every expression node must leave exactly one value on the stack; every statement node must leave the stack exactly as it found it. Write those two invariants at the top of the page, they are your conservation laws.
Build the chunk type. A growable byte (or int) array for code, a constant pool array, and a parallel line number array for error messages.
Write the disassembler BEFORE the VM. A function that prints a chunk as human readable mnemonics. This feels backwards and is the single highest leverage debugging decision you will make: you cannot debug a compiler whose output you cannot read. Nystrom does it in this order for exactly this reason.
Write the compiler as a tree walk that emits. Copy your Lesson 4 evaluator's structure; replace every "compute" with an "emit." Do expressions first, verify with the disassembler, then statements, then locals (slot allocation), then control flow (backpatching).
Write the VM loop. Stack, ip, switch. Implement opcodes in the same order you emitted them: constants and arithmetic becomes print/pop becomes locals becomes jumps.
Add a trace mode. A flag that makes the VM print each instruction and the full stack contents before executing it. Ten lines of code; turns "it printed the wrong number" mysteries into "aha, the stack had two values before OP JUMP" facts.
Verify by differential testing. You own a second interpreter for the same language, the Lesson 4 tree walker. Run every test program through both; outputs must match exactly. Any divergence is a bug in one of them, and the trace mode plus disassembler will tell you which. This is the professional technique (real engine teams fuzz their tiers against each other, differentially) shrunk to desk size.
Then, and only then, race them. Time both interpreters on a loop heavy program. Same program, same host, wall clock, several runs.

Produce the artifact.

Build tinyvm: a bytecode compiler + stack VM for the language you've been growing since Lesson 2, then beat your own tree walker with it.

Requirements:
Language subset: number and boolean literals, arithmetic (, unary ), comparisons, local variables (, assignment), print, blocks, and while. This is exactly enough to write real loops and nothing more.
Deliverable A, the chunk pipeline: where a chunk holds a code array, a constant pool, and line numbers.
Deliverable B, the disassembler: printing one instruction per line with offsets, mnemonics, operands, and resolved constants. Commit its output for the program below into your repo as fib.bytecode.txt, that file is the proof of rung.
Deliverable C, the VM: with an optional trace flag printing per step.
The test program (or its equivalent in your syntax), iterative Fibonacci, chosen because it is loop and locals heavy, exactly where the VM shines:
Differential check: run this and at least five smaller programs (one per feature: precedence, unary, if/else both arms, nested blocks with shadowing, while with assignment) through both your Lesson 4 tree walker and tinyvm. Identical output, all cases. Automate it as a script that exits nonzero on divergence.
The race: wrap the Fibonacci loop's n up until the run takes a comfortably measurable time (hundreds of milliseconds at least) on the tree walker, then time both implementations across several runs and record the ratio in a short RESULTS.md: host language, program, methodology, numbers, and one paragraph on where you believe the difference comes from in terms of the four mechanisms from this lesson. No target ratio is prescribed, the artifact is the measurement plus the explanation, not a specific speedup.

Done means: the differential script passes, fib.bytecode.txt exists and you can read every line of it aloud and explain it, and RESULTS.md contains your measured ratio with attribution. Stretch goal, optional but strongly recommended before Lesson 6: add an flag that tallies how many times each opcode executes in a run. Congratulations, you just built a profiler, which is precisely the "hotness" instrument JIT tiers are built on.

Pitfalls.
Writing the VM before the disassembler. You will emit wrong bytecode (everyone does, usually a jump offset), and without the disassembler you'll debug it by staring at integer arrays. Tooling first.
Popping in the wrong order. OP SUB pops the right operand first (it was pushed last), then the left. Getting this backwards makes yield, and worse, makes commutative operators pass your tests while and and silently lie. Test with non commutative operators early.
Off by one jump offsets. Is the offset relative to the byte after the operand, or the operand itself? Does ip already point past the instruction when you apply it? Either convention works; pick one, write it as a comment at the top of the VM, and honor it everywhere. Nearly every VM bug you'll have in this project is this bug wearing different clothes.
Forgetting OP POP after expression statements. An expression statement computes a value nobody uses; if you don't pop it, the stack grows by one per statement and your "stack effect zero for statements" invariant dies quietly, often surfacing much later as a wrong local slot read. If your stack is deeper at loop bottom than loop top, you have a leak; assert it in debug builds.
Letting locals and the stack fight. In this design, locals live on the value stack at fixed slots below the temporaries. If a block ends without popping its locals, or a statement leaks a temporary below a live local, slot numbers stop meaning anything. The compiler's scope exit code must emit pops for every local the block declared.
Benchmarking with print in the loop, or a smart host. I/O in the hot loop measures your terminal, not your VM. And if your host language is itself JIT compiled (JavaScript, Java, C ), the host's optimizer may treat your two interpreters unequally across warmup, take multiple runs, use a big enough workload, and hold your conclusion loosely until Lesson 10 gives you the full skeptic's toolkit.
Skipping the differential test because "the outputs look right." You have two implementations of one semantics. That's a rare luxury; exploit it mechanically, not by eyeball.

Terms used.
Bytecode, a compact, linear encoding of a program as instructions for a software defined machine; typically one byte opcodes plus operands.
Opcode, the numeric code identifying which operation an instruction performs.
Operand, extra bytes following an opcode: a constant index, a jump offset, a local slot.
Chunk / code object, the unit of compiled output: instruction array + constant pool + debug info.
Constant pool, a per chunk table of literal values referenced by index from the instruction stream.
Virtual machine (process/language VM), a software fetch decode execute loop that executes bytecode; distinct from a system VM (whole computer virtualization).
Instruction pointer (ip / pc), the index of the next instruction to fetch.
Value stack, the VM's explicit stack of operands; expression evaluation pushes and pops here instead of using host recursion.
Stack machine, a VM whose instructions implicitly operate on the value stack top (JVM, CPython).
Register machine, a VM whose instructions name their operand slots explicitly (Lua 5.x, V8's Ignition); fewer, wider instructions.
Stack effect, the net change an instruction or construct makes to stack depth; expressions are +1, statements are 0.
Backpatching, emitting a jump with a placeholder offset and filling in the real target once it's known.
Dispatch loop, the fetch decode execute switch at the VM's heart; its per instruction overhead is the cost JITs exist to remove.
Disassembler, a tool printing bytecode as readable mnemonics; your window into the compiler's output.
Differential testing, validating two implementations of the same semantics by requiring identical outputs on shared inputs.
Computed goto dispatch, a C interpreter technique replacing the switch with per opcode jump targets to help branch prediction; an optimization of, not a replacement for, the dispatch loop.

Going deeper.
Robert Nystrom, Crafting Interpreters, Part III ("A Bytecode Virtual Machine"), especially ch. 14 "Chunks of Bytecode," ch. 15 "A Virtual Machine," ch. 17 "Compiling Expressions," ch. 22 "Local Variables," and ch. 23 "Jumping Back and Forth", the canonical walkthrough of exactly this lesson's build, in C, with the disassembler first discipline this lesson borrows. Free online at craftinginterpreters.com.
CPython's own tooling: the dis module documentation, plus the CPython source's, a production stack machine dispatch loop you can read this afternoon. The CPython Developer's Guide has a readable internals section on the compiler and code objects.
Roberto Ierusalimschy, Luiz Henrique de Figueiredo, Waldemar Celes, "The Implementation of Lua 5.0", the classic short paper explaining, among other things, why Lua moved from a stack machine to a register machine.
The V8 blog's Ignition material (e.g., "Ignition: an interpreter for V8" and the Ignition design docs linked from v8.dev), how these exact ideas appear as the bottom tier of a production JavaScript engine; direct setup for Lesson 7.
Tim Lindholm et al., The Java Virtual Machine Specification, chapter 4 (the class file format, constant pool) and chapter 6 (the instruction set) show a fully specified industrial stack machine; skim, don't read.
SICP ch. 5 (not ch. 4, which you met last lesson), Abelson & Sussman go one level further and build a register machine plus a compiler targeting it; the natural sequel once tinyvm works.

Check yourself.
Name the three per node costs a tree walking interpreter pays on every visit, and state which of them the bytecode VM eliminates entirely versus merely makes cheaper.
Your compiler is a tree walk and your Lesson 4 evaluator is a tree walk. What is the one sentence difference between them, and why does that difference move work from every execution to once?
What are the two stack effect invariants for expressions and statements, and what bug does violating the statement invariant typically cause?
Why does compiling an require backpatching? Walk through the order of emits and patches.
Your VM runs and prints. Everything else passes. What's the bug, and why did addition and multiplication tests fail to catch it?

Answers
(a) Pointer dereferences to scattered heap nodes (cache hostile), (b) runtime type dispatch on the node kind, (c) a host language function call per node. The VM eliminates (b) and (c) for program structure, node kinds and traversal order are frozen into the instruction stream at compile time. It replaces (a) with sequential reads of a contiguous code array (cheap, cache friendly). Per instruction dispatch still exists (the switch on opcodes), but it's one cheap operation instead of a polymorphic visit, that residual dispatch cost is what JITs later remove.
The evaluator computes each node's value now; the compiler emits the instructions that will compute it later. Because the emitted instructions fully encode traversal order, precedence, scope slots, and branch structure, those facts are derived once at compile time and never re derived, no matter how many times (or iterations) the code runs.
Every expression leaves net +1 value on the stack; every statement leaves net 0. Violating the statement invariant (classically: forgetting OP POP after an expression statement, or not popping block locals at scope exit) leaks values onto the stack, which silently shifts local slot positions or grows the stack per loop iteration, corrupting variable reads far from the actual bug.
When the compiler emits OP JUMP IF FALSE after the condition, the then branch hasn't been compiled yet, so the jump distance is unknown. So: emit the jump with a placeholder and record its position; compile the then branch; emit an unconditional OP JUMP (also placeholder) to skip the else; patch the first jump to land here; compile the else branch; patch the second jump to land after it.
The operand pop order is reversed: the VM is computing because the right operand was pushed last and popped first, and the code subtracts them in pop order. Addition and multiplication are commutative, so they produce correct results even with swapped operands, which is why non commutative operators (, ) must be in your earliest tests.

TL;DR.
The tree walker re derives static facts (node types, traversal order, scope lookups) on every execution; bytecode compilation derives them once and freezes the answers into a flat instruction list.
Bytecode = linear array of one byte opcodes + operands; literals live in a per chunk constant pool; the compiled unit is a chunk.
The compiler is structurally your Lesson 4 evaluator with "compute" replaced by "emit"; post order emission of an expression tree yields stack machine (RPN) order automatically.
The VM is a fetch decode execute loop over an ip, a value stack, and a switch, a software CPU. Locals live at fixed stack slots (array index, not hash lookup); control flow is jumps, wired up via backpatching.
Invariants: expressions net +1 on the stack, statements net 0. Most VM bugs are pop order or jump offset off by ones; build the disassembler and trace mode before debugging anything.
The speedup comes from four mechanisms: cache friendly locality, cheaper dispatch, precomputed structure, and no host call stack abuse, expect an integer multiple over your own tree walker, and measure it yourself rather than trusting anyone's number.
Bytecode is still interpretation: dispatch overhead per instruction remains, and that residual is exactly what JIT tiers (Lesson 6) exist to remove.
This architecture is CPython, the JVM, Lua, and V8's Ignition tier, stack vs. register machine is the main axis on which they differ.
Prove the rung: build tinyvm, differential test it against your tree walker, commit the disassembly of iterative Fibonacci, and record your measured ratio with an explanation.


Part 10. Jit Tiers And Osr.

JIT Tiers and On Stack Replacement.
Engines run your code slow first, watch it, then gamble: they compile hot functions with type assumptions baked in, and can swap optimized code in mid loop without stopping the world.

Tier: 6/10 JIT Literate Lesson handle:

Intuition.

Think of a commuter deciding how to get to a new office.

Day one, they walk. Walking needs zero preparation, you just go. It's slow, but if this turns out to be a one time trip, walking was the right call: any other option would have cost more in setup than it saved in travel.

By week two, they've made the trip forty times. Now it's worth buying a bike. The bike costs money and assembly time up front, but the per trip cost drops.

By month three, they know the route cold: same roads, same time of day, no surprises in months. Now it's worth buying a car and memorizing the one specific route, not learning to drive everywhere, just optimizing this exact commute under the assumption that conditions stay as observed. If the bridge on that route closes one morning, the specialized plan is worthless and they fall back to the bike or their feet, annoyed, but not stranded.

That is tiered JIT compilation, almost exactly:
Walking is the interpreter: zero startup cost, terrible per operation cost.
The bike is a baseline compiler: modest up front investment, decent per operation cost, no assumptions.
The car with the memorized route is the optimizing compiler: expensive to invoke, blazing per operation cost, and valid only while the observed conditions hold.
The bridge closing is a failed speculation, and the fallback is deoptimization (the subject of Lesson 9, here we just need to know the escape hatch exists, because speculation is only safe if you can undo it).

There's one more trick the commuter analogy needs a stretch for. Imagine the commuter is mid walk, halfway to the office, when the car becomes available, and instead of finishing the walk, a helicopter drops the car next to them on the road, they climb in at that exact point on the route, and continue. That's on stack replacement (OSR): swapping from interpreted code to optimized code in the middle of an executing function, typically in the middle of a hot loop, without waiting for the function to return and be called again.

What's actually happening.

The core economics: compile time is a loan against execution time.

Everything in this lesson falls out of one budget equation, stated qualitatively:
total cost = (time spent compiling) + (time spent executing the code you produced)

An interpreter minimizes the first term (zero) and maximizes the second. An aggressive optimizing compiler does the reverse. Neither extreme wins in general, because real programs are wildly skewed: a small fraction of the code accounts for the overwhelming majority of execution time (the classic "hot spot" observation that gave Sun's HotSpot JVM its name). Compiling everything aggressively wastes compile time on code that runs once; interpreting everything wastes execution time on the loop that runs a billion times.

The tiered design is the industry's answer: spend compilation effort in proportion to observed execution frequency. Every serious managed runtime converged on some version of it, the JVM (interpreter becomes C1 becomes C2 in HotSpot's classic configuration), JavaScript engines (V8's four tiers, which Lesson 7 tours in detail; SpiderMonkey and JavaScriptCore have analogous ladders), and.NET's tiered compilation. The tier counts and names differ; the shape is the same:

A tradeoff table, not a diagram, because this is a tradeoff: each row trades startup latency for steady state speed, and the runtime moves code down the table only when profiling proves it's worth it.

Hotness: how the engine decides to tier up.

The engine doesn't know in advance what's hot. It measures. The near universal mechanism is counters, in two flavors:
Invocation counters, incremented each time a function is called. A function called thousands of times is worth compiling: the next thousands of calls will use the better code.
Back edge counters, incremented each time a loop branches backward to its own header. This is the crucial second signal, because a function called once that contains a loop iterating a million times is just as hot as a function called a million times, but an invocation counter alone would never notice it.

When a counter crosses a threshold, the function (or loop) is queued for compilation at the next tier. Real engines tune these thresholds empirically and often compile concurrently on background threads, so the interpreter keeps making progress while the optimizer works, the tier up appears asynchronously.

A design subtlety worth internalizing: the threshold is a bet sizing decision. Set it too low and you compile lukewarm code, paying compile time (and memory, compiled code is much larger than bytecode) for functions that were about to go cold. Set it too high and you leave the hot loop crawling in the interpreter for too long. There is no universally right number, which is one reason engines have multiple tiers: a cheap baseline tier can afford a low threshold, while the expensive optimizer waits for stronger evidence.

Type feedback: the interpreter as a profiler.

Here is the deep idea that separates JavaScript style JITs from classic static compilers: in a dynamic language, the interpreter's most valuable output is not the computation's result, it's the record of what it observed.

Consider in JavaScript (or in the tiny language you've been building since Lesson 2). Statically, the compiler knows almost nothing: might be number addition, string concatenation, or (in JS) a chain of coercions through valueOf/toString. A compiler forced to handle all cases emits a slow, branchy blob for every single.

But dynamically, most individual call sites are boring. A given in a given function almost always sees the same types on every execution, numbers here, strings there. So while the interpreter (or baseline tier) executes, it records, per site: "this add saw number+number, 4,000 times, and nothing else." These per site records are type feedback. (In V8 they live in a per function feedback vector; the inline cache machinery that populates it is Lesson 8's whole subject, for now, treat it as "the interpreter writes down what types it saw, per operation.")

When the optimizing tier compiles the function, it reads the feedback and makes a speculation: assume this add is number+number. It then emits roughly:

The two checks are guards. Everything downstream of a guard is compiled as if the guarded fact were a static truth, which unlocks the entire classic optimization arsenal: the values can live untagged in machine registers, the add is one instruction, redundant checks get eliminated, the whole thing can be constant folded or hoisted or inlined into a caller. Speculation is what lets a compiler for a dynamic language generate code that looks like it came from a static one.

And the bail out path? If a guard fails, this add suddenly sees a string, the optimized code cannot continue, because everything after the guard assumed numbers. The engine deoptimizes: it reconstructs the interpreter's state (which variables held which values, which bytecode offset execution had reached) from a mapping the compiler recorded at each guard, and resumes in the interpreter as if the optimized code had never existed. The optimized code may then be thrown away and the feedback updated, so a future recompile speculates less aggressively. Lesson 9 lives entirely in this failure path; here the load bearing point is:

Speculation is only legal because deoptimization exists. The guard + bail out pair is what makes an unsound looking assumption sound. The optimized code isn't "correct code for all inputs", it's "correct code for the inputs we bet on, plus a proof preserving exit for everything else."

A function climbs tiers as evidence accumulates, and falls all the way back down the moment a speculation is contradicted.
Common misconception: "The JIT compiles my code to machine code once, and from then on it just runs fast." No, tier up is per function (even per loop), driven by runtime counters; a program's functions are simultaneously spread across every tier; optimized code carries live assumptions and can be invalidated at any moment; and after deoptimization the same function may be re profiled and re compiled with different assumptions. Compilation in a JIT is a continuous, revisable process, not a phase.

On stack replacement: tiering up a function that never returns.

Counters plus background compilation handle the common case cleanly: function gets hot, compiler produces optimized code, and the next call to the function enters through the optimized version. Swapping at a call boundary is easy because a fresh call builds a fresh stack frame, the new code just lays out its own frame its own way.

But consider the case the invocation counter world can't handle:

main is called once. If the engine can only switch tiers at call entry, main runs its entire hundred million iteration loop in the interpreter, because there is never a "next call" to enter optimized code through. The hottest code in the program would be permanently stuck in the slowest tier. (Note the loop body isn't the problem, if compute is a separate function it gets hot by invocation count and tiers up normally. The problem is the looping frame itself: the dispatch overhead, the counter arithmetic, everything in main's own bytecode.)

On stack replacement is the fix: replace the code a stack frame is executing while that frame is live. Mechanically, when a back edge counter in an interpreted loop crosses the OSR threshold:
The engine compiles an optimized version of the function with a special OSR entry point, an entry that corresponds not to the top of the function but to the loop header mid function.
At a safe point (the loop's back edge, a place where the interpreter's state is well defined and enumerable), the engine captures the interpreter frame's complete state: the values of every live local and temporary, and the current bytecode position.
It builds the optimized frame: each interpreter level value is moved to wherever the optimized code expects it, a specific machine register, a specific stack slot, possibly untagged into a raw machine integer if the optimized code speculated on its type.
Execution jumps to the OSR entry. The loop continues from iteration N in optimized code. Nothing restarts; total and i carry their current values across the swap.

OSR is a live frame transplant: interpreter state is captured at a safe point and re materialized in the optimized code's layout, mid loop.

Two things make OSR genuinely hard for engine implementers (and worth knowing about even as a user):
The state mapping must be exact. The compiler has to know, for the OSR entry, precisely which interpreter values map to which machine locations, including values the optimizer would normally have eliminated. This constrains optimization around the entry point; OSR compiled code is sometimes slightly worse than regular entry compiled code for this reason, and engines may later replace it with a clean full compile.
It runs in both directions. Tiering up mid frame is often called OSR in; deoptimization is the mirror image, OSR out, where an optimized frame's state (registers, untagged values, values reconstructed from eliminated computations) is mapped back into an interpreter frame at a guard failure. Same machinery, opposite direction, and the mapping metadata the compiler records at every guard is exactly what makes it possible.

Where the tiny interpreter meets all this.

You've built the real substrate for this lesson already: Lesson 5's bytecode VM is Tier 0. Its dispatch loop is precisely where a production engine hangs its profiling hooks:
The call opcode is where an invocation counter lives.
The backward jump opcode is where a back edge counter lives, the loop instruction literally tells you a loop iterated.
Each operator opcode (ADD, LESS.) is where type feedback gets recorded: before executing, note the operand types you saw.

We won't build a machine code backend (that's an engine sized project), but we can build the decision layer honestly, counters, thresholds, feedback, a specialized guarded fast path, and a real mid loop tier up, in the artifact below. The mechanism you'll implement, replacing a generic instruction with a type specialized one based on observed feedback, is a real technique: interpreter quickening, the humblest member of the same family that ends in TurboFan.

The workflow (copy this).

This is the reasoning procedure for thinking about any tiered runtime, reading engine blog posts, debugging warmup behavior, or designing your own tiering (as you will in the artifact):
Identify the tiers and their entry costs. For the runtime in front of you: how many tiers, what does each cost to enter (compile time, memory), and what does each cost per operation? If you can't name the tiers, you can't reason about warmup.
Find the counters. What events promote code? Invocation counts, back edge counts, both? Roughly where are the thresholds (qualitatively: "a few calls" vs "sustained heat")? This tells you how much execution happens at each tier before promotion.
Find the feedback. What does the lower tier record that the upper tier consumes? Per site type observations, call target observations, branch bias? Speculation quality is bounded by feedback quality, code compiled from thin or polluted feedback speculates badly.
Enumerate the speculations and their guards. For a given hot function: what is the optimized code assuming, and where are the checks? Every guard is a potential trapdoor back to the interpreter.
Check the OSR story. Can this runtime tier up a long running loop mid frame, or only at call boundaries? (This matters practically: it's why a main with one big loop can still get fast.)
Trace the failure path. When a guard fails, what happens, deopt to which tier, is the optimized code discarded, does the feedback update, can the function re optimize? A runtime's behavior under changing type patterns is determined entirely by this path.
Only then reason about performance. Warmup complaints are usually a tier threshold story; "it was fast then got slow" is usually a deopt story; "it's fast in the benchmark but not in production" is usually a feedback pollution story (Lesson 10 will weaponize this).

Produce the artifact.

Goal: extend your Lesson 5 bytecode VM into a two tier runtime with profiling, speculative specialization, guards with fall back, and mid loop tier up, then produce a trace log proving each mechanism fired.

Work in your interpreter repo. The steps assume the Lesson 5 shape (a Chunk of bytecode, a dispatch loop, a value representation that distinguishes numbers from strings), but adapt freely.

Step 1, Add the counters.
Give each function (or the top level chunk) an invocationCount, incremented in your call logic.
Give each backward jump a per site backEdgeCount. Key it by the jump instruction's offset in the chunk, you already know an instruction is a back edge when its jump target is less than its own offset.
Verify: run a program with a loop; print both counters at exit; confirm the back edge counter equals the iteration count.

Step 2, Record type feedback at ADD sites.
Create a feedback table keyed by instruction offset. On every ADD, before executing, record the observed operand type pair, or other.
Represent each site's state as: uninitialized becomes (first observation) becomes that single kind becomes (conflicting observation) becomes polymorphic. This tiny lattice is the honest heart of type feedback.
Verify: a numeric loop leaves its ADD site in state; a program that adds numbers and strings at the same site leaves it polymorphic.

Step 3, Implement the "optimized tier" as quickening with a guard.
Add a new opcode ADD NUM: pops two values, guards that both are numbers, and if so does the raw numeric add with no type dispatch (skip whatever generic type branching your ADD does).
If the guard fails: this is your deopt. Rewrite the instruction back to generic ADD, mark the site's feedback polymorphic (so it is never re quickened), log, and re execute the instruction as generic ADD, the program must produce the identical result it would have without any of this machinery.
Verify correctness first: your full Lesson 5 test suite must pass with tiering enabled. Semantics preservation is non negotiable; a JIT that changes program output is just a bug generator.

Step 4, Wire tier up to hotness (the OSR moment).
When a back edge counter crosses a threshold you choose (make it a constant, e.g. TIER UP THRESHOLD), scan the loop's body (the offsets between jump target and the back edge) and rewrite every ADD whose feedback is monomorphic into ADD NUM. Log.
Notice what you just did: you changed the code a live, mid loop frame is executing, and iteration N+1 runs the new instructions with all locals intact. Because your "tiers" share the interpreter's frame layout, the hard part of real OSR, the state mapping between different frame layouts, is trivially the identity map here. Write a short comment in the code stating exactly that, and what a machine code tier would additionally need (the explicit value location mapping from section above). Naming the simplification is part of the artifact.
Verify: run a long numeric loop and confirm the log shows tier up at the threshold iteration, and that all iterations before and after produce the same running total as the untiered VM.

Step 5, The proving trace. Write one test program that exercises the full lifecycle, e.g.: a loop that adds numbers for many iterations (heats up, tiers up), then, via a value read from input or a phase flag, the same add site suddenly receives a string (guard fails, deopt, permanent fallback), then keeps running correctly. Capture the run's log.

Definition of done, the artifact is the trace. Your log must show, in order, with offsets and iteration numbers: (1) feedback transitioning at a named site; (2) at the threshold back edge count; (3) iterations executing ADD NUM; (4) DEOPT at the site with the observed kinds; (5) continued correct execution on the generic path; and (6) byte identical program output versus the VM with tiering disabled. Commit the VM changes, the test program, and the captured trace.

Stretch (optional): add a second threshold below the first where ADD merely starts recording feedback instead of recording from the first execution, you've now built a three tier system and will feel, concretely, why engines stage their profiling too (profiling itself costs something on every operation).

Pitfalls.
Treating tier up as free. Compilation costs time and memory, and profiling costs a counter bump on every call and back edge. Engines are stingy with tiers because every promotion is a bet that future executions repay the cost. If you find yourself thinking "why not just optimize everything immediately?", re read the budget equation, that design exists, it's called AOT, and it pays a different set of costs (Lesson 10).
Forgetting that speculation must be reversible. The classic homebrew mistake (and the classic reading comprehension mistake about real engines): emitting a fast path without a correct, state preserving exit. A guard that fails must land the program in a state indistinguishable from never having optimized. In your artifact, that's why the failed ADD NUM re executes as generic ADD, swallowing or fudging the operation would corrupt the program.
Thinking OSR only goes one way. People learn OSR as "tier up mid loop" and then can't place deoptimization, but deopt is OSR downward, using the same frame state mapping machinery. Holding them as one mechanism with two directions makes Lesson 9 almost obvious.
Assuming invocation counts are enough. Any hotness design without back edge counting silently dooms called once functions with big loops. If your mental model of an engine doesn't include loop counters, you'll misdiagnose exactly the programs where performance matters most.
Benchmarking during warmup and calling it steady state. A tiered runtime's first N executions of anything are, by design, unrepresentative of executions N+1 onward, they're running in lower tiers and paying profiling and compilation costs. Timing a fresh process for a few milliseconds measures the tiering policy, not your code. (This is one of the specific ways microbenchmarks lie; Lesson 10 makes a full inventory.)
Re optimizing forever on unstable feedback. If a site's types genuinely alternate, naive tiering oscillates: optimize becomes deopt becomes re profile becomes optimize becomes deopt. Real engines detect repeated deopts at the same site and give up (staying generic), which is exactly what your artifact's "polymorphic sites are never re quickened" rule implements in miniature.

Terms used.
Tiered compilation, running the same code through a ladder of execution engines (interpreter becomes baseline becomes optimizing), promoting code as evidence of hotness accumulates.
Hotness, how frequently a piece of code executes, as measured by runtime counters; the promotion signal.
Invocation counter, per function counter of calls; promotes frequently called functions.
Back edge counter, per loop counter of backward jumps; promotes long running loops, including in called once functions.
Baseline compiler, a cheap JIT tier producing unoptimized machine code quickly, mainly to eliminate interpreter dispatch overhead.
Type feedback, per site records of observed operand types (and call targets), gathered by lower tiers, consumed by the optimizer to choose speculations.
Speculative optimization, compiling under assumptions taken from feedback rather than proven statically, protected by guards.
Guard, a cheap runtime check that a speculated fact still holds; failure triggers deoptimization.
Deoptimization (bail out), abandoning optimized code at a guard failure and reconstructing equivalent interpreter state to continue correctly.
On stack replacement (OSR), swapping the code a live stack frame executes, by mapping frame state between the two tiers' layouts; upward at hot loop headers (OSR in), downward at guard failures (OSR out).
Safe point, a program position where the runtime can fully enumerate a frame's state, making a tier transition possible.
Quickening, rewriting a bytecode instruction into a specialized variant based on observed behavior; the interpreter level ancestor of JIT specialization.
Warmup, the initial execution period before hot code reaches its final tier, during which performance is unrepresentative of steady state.

Going deeper.
Robert Nystrom, Crafting Interpreters, Part III's clox VM is the substrate this lesson's artifact extends; Nystrom's closing chapter discusses where a real JIT would bolt on. (The book deliberately stops before JIT, this lesson is that next step in miniature.)
The V8 blog (v8.dev), the primary source for how a production engine does everything here; the posts introducing Ignition, Sparkplug, and Maglev each explain why that tier earns its place, which is the tiering budget argument from this lesson made concrete. Lesson 7 tours it.
Urs Hölzle, Craig Chambers, David Ungar, the SELF papers (e.g., "Optimizing Dynamically Typed Object Oriented Languages With Polymorphic Inline Caches," ECOOP 1991, and Hölzle's thesis work on adaptive optimization and deoptimization), the research lineage where type feedback, speculative optimization, and deoptimization were worked out; V8 and the JVM are direct descendants.
HotSpot JVM documentation and talks on tiered compilation, the JVM's interpreter/C1/C2 ladder with invocation and back edge counters is the longest lived production implementation of this lesson's ideas, and its terminology ("on stack replacement" included) is the field's lingua franca.
SICP, Chapter 4, no JIT there, but the metacircular evaluator you met in Lesson 4 is the cleanest statement of what the semantics are that every tier must preserve; a JIT is only correct relative to that reference.

Check yourself.
Why do engines need back edge counters in addition to invocation counters? Give the specific program shape that invocation counters alone mishandle.
What is type feedback, which tier produces it, and why is the optimizing compiler's output quality bounded by it?
Explain why speculative optimization would be unsound without deoptimization, and what a guard contributes to making it sound.
Walk through what happens, step by step, when a back edge counter crosses the OSR threshold in an interpreted loop, including what state must be mapped and to where.
In your artifact, what plays the role of (a) the optimizing tier, (b) a guard, (c) deoptimization, and (d) which hard part of real OSR did your design get "for free," and why?

Answers
Invocation counters only measure calls, so a function called once containing a very long loop never looks hot to them, yet it may dominate the program's runtime. Back edge counters count loop iterations directly, catching exactly this shape (the main with one big loop program). Without them, the hottest code could be stuck in the interpreter forever, since there's no "next call" at which to enter optimized code.
Type feedback is the per site record of observed operand types (and call targets) that the interpreter and baseline tiers write down as they execute, e.g., "this add saw number+number every time." The optimizing compiler reads it to choose speculations. If feedback is thin (site barely executed) or polluted (site saw mixed types), the compiler must speculate weakly or not at all, so the optimized code is generic and slow: speculation quality can't exceed observation quality.
Speculative code is compiled as if an observed fact (e.g., "operands are numbers") were a universal truth; on any input violating it, the downstream code is simply wrong, it would misinterpret raw bits. Deoptimization provides the exit: the guard checks the fact at runtime, and on failure the engine reconstructs exact interpreter state and continues generically, so the program's observable behavior is identical to never having optimized. Guard + reconstructable exit converts an unsound assumption into a sound, conditional fast path.
The engine compiles an optimized version of the function with a special OSR entry corresponding to the loop header (often on a background thread while the interpreter keeps iterating). At the next back edge, a safe point where frame state is fully enumerable, it captures the interpreter frame: every live local/temporary and the bytecode offset. Each value is mapped into the location the optimized code expects (register, stack slot, possibly untagged per its speculated type), the optimized frame replaces the interpreter frame, and execution jumps to the OSR entry, continuing the loop from the current iteration with all values intact.
(a) The quickened ADD NUM opcode is the optimized tier; (b) its number check before the raw add is the guard; (c) on guard failure, rewriting back to generic ADD, marking the site polymorphic, and re executing generically is deoptimization; (d) the frame state mapping came for free, both "tiers" run on the same interpreter frame layout, so the OSR state map is the identity, whereas a machine code tier must explicitly map every live value between the interpreter's layout and registers/slots (and reverse the map at deopt).

TL;DR.
Tiering exists because compile time is a loan repaid by future executions: interpret everything, compile only what proves hot, optimize only what stays hot.
Hotness is measured by invocation counters (calls) and back edge counters (loop iterations); the second exists because a called once function with a huge loop is hot too.
In dynamic languages the lower tiers double as profilers: per site type feedback records what types each operation actually saw.
The optimizing tier speculates on that feedback, assumes the observed types, guards the assumption, and compiles everything downstream as if it were static truth.
Speculation is only sound because deoptimization exists: a failed guard reconstructs exact interpreter state and continues generically, preserving semantics.
OSR swaps the code of a live frame at a safe point by mapping frame state between tier layouts, upward at hot loop headers (so big loops needn't wait for a next call), downward at guard failures (deopt is OSR out).
Practical consequences: warmup is real (early executions measure the tiering policy, not your code), and unstable types cause optimize/deopt churn until the engine gives up and stays generic.
Your artifact is the whole story in miniature: counters on calls and back edges, feedback at ADD sites, a guarded ADD NUM fast path, mid loop quickening as OSR in, and rewrite back to generic as deopt, proven by a trace log and identical output to the untiered VM.


Part 11. The V8 Pipeline.

The V8 Pipeline: Ignition to TurboFan.
V8 runs your JavaScript through up to four execution tiers, Ignition, Sparkplug, Maglev, TurboFan, each trading more compile time for faster code, and each earning its place in the gearbox.

Tier: 7/10 V8 Navigator Lesson handle:

Intuition.

Think of a car's gearbox. First gear gets you moving instantly from a standstill, huge torque, terrible top speed. Fourth gear is useless at a stoplight but unbeatable on the highway. Nobody asks "which gear is best?" because the question is malformed: the best gear depends on how fast you're already going.

V8 is a four speed gearbox for JavaScript functions. When a function first runs, V8 doesn't know anything about it, how often it'll be called, what types flow through it, whether it's a one shot config parser or the inner loop of a physics engine. So it starts in first gear: Ignition, the bytecode interpreter, which can start executing almost immediately. If the function keeps running, V8 shifts up: Sparkplug (cheap baseline machine code), then Maglev (fast mid tier optimizing compiler), then TurboFan (the heavyweight optimizer that produces the fastest code but takes the longest to produce it).

The crucial insight from the previous lesson still governs everything: tiering is a bet on the future paid for with observations of the past. What's new in this lesson is seeing how a production engine, the one inside Chrome, Node.js, Deno, and Electron, actually arranges those bets, and why it needs four gears instead of the two (interpreter + optimizer) that older designs used.

One more framing before the mechanics. Most real world JavaScript, page loads, CLI startup, serverless cold starts, is cold code: run once or a handful of times, then never again. For cold code, any time spent compiling is pure waste. Only a small fraction of functions ever get hot enough to matter for throughput. The four tier design exists because those two populations of code want opposite things, and a smooth ramp between them beats any single compromise.

What's actually happening.

The pipeline at a glance.

Every JavaScript function V8 executes takes some prefix of this journey:

Every function starts in Ignition and only climbs as high as its hotness justifies; failed speculation drops it back to the interpreter.

Three structural facts to hold onto:
Bytecode is the source of truth. Ignition's bytecode is not a throwaway artifact, it is the canonical representation of the function for the rest of its life. Sparkplug compiles from the bytecode, Maglev and TurboFan build their intermediate representations from the bytecode plus feedback, and when optimized code deoptimizes, execution resumes in the bytecode. The AST is discarded after bytecode generation; the bytecode stays.
Feedback flows upward. The lower tiers (Ignition, and Sparkplug via the same mechanism) record what they observe, which types hit each operation, which object shapes appear at each property access, into per function feedback vectors. The optimizing tiers read those vectors to decide what to speculate on. No feedback, no speculation, no optimization worth the name.
Deoptimization flows downward. When Maglev or TurboFan code discovers its assumptions were wrong, execution bails out to Ignition at the equivalent bytecode position. The interpreter is the safety net under every high wire act above it. (Lesson 9 dissects deopt; here we just need the arrow.)

Tier 1, Ignition: the register machine interpreter.

Ignition is V8's bytecode interpreter, and it's the tier your Lesson 5 VM most resembles, with one architectural difference worth knowing: where your VM was a stack machine (operands pushed and popped from an operand stack), Ignition is a register machine. Its bytecodes name explicit registers, slots in the function's frame, plus a special accumulator register that most instructions implicitly read from or write to. means "add register r1 to the accumulator, leave the result in the accumulator." This keeps bytecodes compact (many operands are implicit) while avoiding some of the push/pop traffic of a pure stack design.

Why does V8 interpret at all, when it's had the ability to compile everything to machine code since day one? (Early V8 actually did exactly that, a baseline compiler called Full codegen compiled every function to machine code on first call.) Three reasons, and they're the same ones that motivated the industry wide shift to interpreters as tier one:
Memory. Bytecode is far more compact than machine code for the same function. Multiply by tens of thousands of functions on a big web page and machine code for everything becomes a serious memory cost, especially painful on mobile devices, which is precisely the context V8's team cited when they introduced Ignition.
Startup. Generating bytecode is much cheaper than generating machine code. For code that runs once, the interpreter wins outright.
A stable deopt target. Optimized code needs somewhere well defined to land when speculation fails. Bytecode, with its explicit registers and clear per instruction state, is a much cleaner bailout target than another compiler's machine code.

While Ignition runs, it feeds the feedback vector: every property load, call site, and arithmetic op has a slot recording what it has seen. This is the raw material for everything above.

Tier 2, Sparkplug: the "cheat" baseline compiler.

Sparkplug (shipped in 2021) is a non optimizing compiler, and its design is a beautiful lesson in engineering restraint. It performs no optimization, builds no intermediate representation at all, and doesn't even re examine the AST. It walks the bytecode in a single linear pass and emits, for each bytecode, a corresponding blob of machine code, often just a call into the same built in routine the interpreter would have dispatched to.

So what does it actually buy, if the generated code mostly does what the interpreter does? It deletes the interpreter overhead: the fetch decode dispatch loop you built in Lesson 5. The work per operation is similar; the ceremony around each operation is gone. That's a solid constant factor win for near zero compile cost.

The second clever trick: Sparkplug maintains a stack frame layout compatible with Ignition's. It keeps the interpreter's register file in the same place in the frame. Consequence: switching a function between Ignition and Sparkplug mid execution is nearly trivial, the frame doesn't need to be rebuilt or remapped. Cheap tier transitions mean V8 can afford to be aggressive about when it shifts into second gear.

Sparkplug code still writes to the same feedback vectors, so profiling continues while running faster.

Tier 3, Maglev: the mid tier optimizer.

For years V8 ran with a gap in the gearbox: functions went from baseline code straight to TurboFan. The problem is that TurboFan is slow to compile, thorough optimization takes real time, so there was a painful window where a function was clearly hot, feedback was ready, but you either paid TurboFan's full compile cost early (wasted if the function cools off, and slow to arrive regardless) or lingered in baseline code. Maglev (shipped in 2023) fills that gap.

Maglev is a genuine optimizing compiler, unlike Sparkplug, it builds a real SSA based intermediate representation over a control flow graph, and it uses the feedback vectors to speculate: if the feedback says a property access has only ever seen one object shape, Maglev emits a fast shape checked access rather than a generic lookup. It does the highest value optimizations, feedback driven type specialization, redundancy elimination, decent register allocation, while deliberately skipping the expensive deep analyses TurboFan performs. The design goal is a compiler roughly in the spirit of an "optimizes well enough, compiles fast" middle gear: code much faster than Sparkplug's, produced far quicker and cheaper than TurboFan's.

Because Maglev speculates, Maglev code can deoptimize. That's the price of admission to the optimizing tiers.

Tier 4, TurboFan: the top gear.

TurboFan is where V8 spends real compile time to get the best code it can. It builds a rich intermediate representation (historically a "sea of nodes" graph; V8 has more recently been migrating parts of the pipeline to a newer CFG based IR called Turboshaft, the architectural role is what matters here, not the internal IR fashion), runs many optimization passes, and leans hard on the feedback: aggressive inlining of callees into callers (which then unlocks optimizations across the old call boundary), escape analysis (proving an object never leaves the function so it can live in registers instead of the heap), redundancy elimination, loop optimizations, and careful instruction selection and register allocation per target architecture.

TurboFan's output is the fastest code V8 produces, for hot numeric loops, code competitive with what you'd expect from a statically compiled language, provided the speculation holds. Every one of those optimizations is guarded by assumptions harvested from feedback: this add only sees small integers, this load only sees this shape, this call only reaches this function. Violate one at runtime and the code bails to Ignition, exactly as Lesson 6 described in the abstract.

And yes, on stack replacement works here too: a long running loop can be tiered up mid execution, with the interpreter frame translated into an optimized frame at a loop back edge, so a hot loop doesn't have to finish (or be re entered) to benefit.

Why four tiers and not two?.

This is the real question of the lesson, and the answer is an economics argument, not a technology one. Each adjacent pair of tiers exists because there's a population of functions for which the lower tier is too slow and the higher tier's compile cost doesn't pay for itself:

Each tier is the profitable choice for a different band of function hotness; remove any one and some band of real world code gets measurably worse.

The gearbox metaphor pays off one more time here: the tiers aren't redundant implementations of the same idea, they're points along a smooth cost curve. A browser cares about all the bands at once, page load is dominated by cold code (Ignition's territory), interactivity by warm code (Sparkplug/Maglev), and long running apps and benchmarks by hot code (TurboFan). A two tier engine forces a single cliff somewhere in that spectrum; four tiers turn the cliff into a ramp.

A function's lifecycle: climb the tiers as hotness justifies, fall back to Ignition when speculation fails, climb again with better information.
Common misconception: "V8 compiles my whole program with TurboFan once it warms up." No, tiering is per function (and via OSR, effectively per hot loop), and most functions never leave the bottom tiers. In a typical application, the overwhelming majority of functions execute only in Ignition or Sparkplug forever; TurboFan touches only the small hot core. That's not a failure of the engine, it's the design working as intended, because compiling cold code with TurboFan would make the program slower end to end, not faster.

What "feedback" concretely is (bridge to Lesson 8).

We've said "feedback vectors" several times, so let's make it one notch more concrete without stealing Lesson 8's material. Every function gets a side table, the feedback vector, with one slot per "interesting" bytecode: property loads and stores, calls, binary operations. When Ignition executes, it records the shape of obj it saw in that slot. Next time, if the same shape shows up, there's a cached fast path. When Maglev or TurboFan later compiles the function, it reads the slot: one shape ever seen becomes emit a single guarded fast access (monomorphic); a few shapes becomes a small guarded set (polymorphic); many becomes give up and emit the generic path (megamorphic). Those shapes are V8's hidden classes, and those per site caches are inline caches, the entire subject of the next lesson. For now the takeaway is: the tiers are the engine, but feedback is the fuel, and the quality of the fuel (how stable and few the observed types/shapes are) determines how fast the top gears can actually go.

The workflow (copy this).

When you want to reason about, or observe, how V8 is tiering your code, work through this sequence. Flag names below are current as of recent Node/V8 versions but do drift; run to confirm on your install.
Identify the function you care about, and name it. Anonymous arrows are hard to spot in traces. Give hot functions names before investigating.
Look at its bytecode first. shows exactly what Ignition executes. This is the ground truth every higher tier compiles from, and after Lesson 5, you can actually read it.
Watch tier up decisions. Run with (and optionally, previewing Lesson 9). You'll see lines announcing when functions are queued and compiled for optimization, and by which compiler.
Interrogate a function's current status. With, call from your script (it returns a bitfield; the interesting question is usually just "interpreted / baseline / optimized, and by which tier"). This is an internal, version sensitive API, fine for exploration, never for production code.
Isolate tiers when experimenting. V8 exposes flags to disable tiers (e.g. to forbid optimizing compilers, and flags to toggle Sparkplug/Maglev, check for the current spellings). Comparing the same workload with tiers disabled is the honest way to feel what each gear contributes.
Force the issue only to learn, not to "optimize." (again under ) lets you skip the warmup in experiments. Understand that in doing so you've replaced V8's judgment with yours, useful in a lab, meaningless as a performance strategy.
Interpret what you see with the economics table. If your function never tiers up: is it actually hot? If it tiers up and falls back down repeatedly: your types or shapes are unstable (Lessons 8 9). If it sits happily in Maglev/TurboFan: the engine considers its bet safe.

Produce the artifact.

Your artifact for this rung is an observed tier up log for your own code, with your annotations. You'll watch V8 climb the gearbox in real time.
Create tierup.js:
Inspect the bytecode. Save the output. Annotate at least five bytecodes with what they do, using your Lesson 5 vocabulary (note the register machine style: Ldar, Star, the accumulator).
Watch the tiering: (add for completeness). Capture the lines mentioning smallLoop. Depending on your Node version you should see it marked for optimization and compiled, note which compiler(s) the trace names (on current Node you can expect to see Maglev and/or TurboFan mentioned).
Interrogate status directly. Add at the end of the script:

Record the bitfield before the hot loop and after it, and note that it changed.
Now sabotage it. Change phase 2 so every other call is, a string instead of a number, rerun with, and record what changes in the trace. Don't fully analyze it (that's Lesson 9's job); just capture the evidence that type instability altered the engine's behavior.
Write the artifact: a short markdown note containing (a) your annotated bytecode excerpt, (b) the captured tier up trace lines with one sentence each explaining them, (c) the before/after optimization status, and (d) two sentences on what the sabotage run changed. Done means: someone who has read Lessons 1 6 can look at your note and narrate the function's trip through the gearbox.

Pitfalls.
Treating tier names as stable API. Sparkplug shipped in 2021, Maglev in 2023, Turboshaft is progressively replacing TurboFan internals. The four tier shape and its economics are the durable knowledge; specific names, thresholds, and flags churn. Never hardcode reasoning like "after N calls it optimizes", thresholds are internal, adaptive, and version dependent.
Optimizing for the optimizer. Contorting code because "TurboFan likes it" is fragile: the engine changes, and today's fast pattern is tomorrow's neutral one. Write shape stable, type stable, boring code (the durable advice, which Lessons 8 9 justify) and let the tiers do their job.
Benchmarking a different tier than production runs. A microbenchmark hammers one function until it's sitting in TurboFan, then declares it "fast." In production that same function may live its whole life in Ignition or Sparkplug. You measured fourth gear; your users drive in first. (Lesson 10 is entirely about this class of lie.)
Assuming the interpreter is the "bad" tier. Ignition is not a fallback for weak hardware, it's the memory efficient, instant start, deopt target foundation the whole system rests on. Engines added interpreters after years of compile everything designs, on purpose.
Expecting console.log style observation to be free. Debug flags  and natives syntax change timing and sometimes behavior. Observe with them; measure without them.
Generalizing V8's exact design to every engine. JavaScriptCore (Safari) and SpiderMonkey (Firefox) are also multi tier engines with interpreters, baseline compilers, and optimizing JITs, the pattern is universal, but the tier count, names, and boundaries differ. Learn V8 as a canonical instance, not a spec.

Terms used.
Ignition, V8's tier 1 register machine bytecode interpreter; generates and executes bytecode, records type feedback.
Sparkplug, V8's tier 2 baseline compiler; single pass over bytecode to machine code, no IR, no optimization, interpreter compatible stack frames.
Maglev, V8's tier 3 mid tier optimizing JIT; SSA based IR, feedback driven speculation, tuned for fast compilation.
TurboFan, V8's tier 4 optimizing JIT; deep analysis (inlining, escape analysis, etc.) for peak speed code at high compile cost.
Turboshaft, newer CFG based IR gradually replacing parts of TurboFan's internal pipeline; same architectural role.
Register machine (bytecode), bytecode style where instructions name explicit registers (plus V8's implicit accumulator), versus the stack machine you built in Lesson 5.
Accumulator, Ignition's implicit register that most bytecodes read and/or write, keeping instructions compact.
Feedback vector, per function side table where lower tiers record observed types/shapes/call targets per site; the input to speculative optimization.
Monomorphic / polymorphic / megamorphic, a site that has seen one / a few / many shapes or types; previewed here, defined properly in Lesson 8.
Baseline compiler, a non optimizing compiler whose only job is removing interpreter dispatch overhead cheaply.
Full codegen, V8's retired original baseline compiler from the compile everything era, replaced by the Ignition based pipeline.

Going deeper.
The V8 blog (v8.dev/blog), the primary source for all of this, written by the engineers themselves. The essential entries for this lesson: "Ignition: An Interpreter for V8" (also see the linked Ignition design docs), "Sparkplug, a non optimizing JavaScript compiler" (Leszek Swirski, 2021), "Maglev, V8's Fastest Optimizing JIT" (2023), and "Launching Ignition and TurboFan" (2017) for the historical pivot away from Full codegen/Crankshaft.
Franziska Hinkelmann, "Understanding V8's Bytecode", a readable walkthrough of Ignition bytecode that pairs perfectly with your output.
Benedikt Meurer's blog and talks (former V8 TurboFan lead), deep, honest material on how the optimizing pipeline and feedback interact; his "JavaScript engine fundamentals" talks with Mathias Bynens (also published on Mathias's site) explicitly compare V8's tiers with JavaScriptCore's and SpiderMonkey's.
Robert Nystrom, Crafting Interpreters, Part III (clox), while it stops before JIT, the bytecode VM chapters are the best preparation for reading Ignition's design docs; you'll recognize every concept.
V8 source and design docs (chromium.googlesource.com/v8), when the blog isn't enough, the Maglev and Turboshaft design docs are public.

Check yourself.
Bytecode in V8 is not a temporary artifact on the way to machine code. Name two roles Ignition's bytecode plays for the other tiers.
Sparkplug performs no optimization and mostly emits calls to the same routines the interpreter uses. Where does its speedup come from, and what design choice makes tiering into Sparkplug nearly free?
Why did V8 add Maglev when it already had Sparkplug below and TurboFan above? What population of functions was being poorly served?
A colleague says "we should force TurboFan on all our code at startup so everything runs at peak speed." Give two distinct reasons this would likely make the application slower or worse overall.
What is a feedback vector, which tiers write to it, and which tiers consume it?

Answers
It is (a) the compilation input for every higher tier, Sparkplug translates it directly and Maglev/TurboFan build their IRs from it plus feedback, and (b) the deoptimization target: when optimized code's assumptions fail, execution resumes in the interpreter at the equivalent bytecode position. (Also acceptable: it's the compact canonical representation kept in memory instead of machine code.)
The speedup comes from eliminating the interpreter's fetch decode dispatch overhead, the per instruction ceremony, while doing similar work per operation. The key design choice: Sparkplug keeps its stack frame layout compatible with Ignition's (the interpreter's register file lives in the same place), so switching tiers doesn't require rebuilding frames.
Functions that were hot enough that baseline code was leaving real performance on the table, but not hot enough (or not long lived enough) to repay TurboFan's high compile cost, and even for functions headed to TurboFan, there was a long window waiting for its slow compile. Maglev delivers genuinely optimized, speculation based code quickly and cheaply, filling the gap.
(a) Compile cost: most functions are cold; TurboFan compiling them costs far more time (and memory for the machine code) than interpretation ever would, startup gets much worse. (b) No feedback: TurboFan's power comes from speculating on observed types and shapes; at startup there are no observations, so it must emit generic code (little benefit) or guess (and mass deoptimize). Either answer plus memory bloat is acceptable.
A per function side table with a slot per interesting operation (property accesses, calls, binary ops) recording observed shapes/types/call targets. Ignition writes it (and Sparkplug code keeps feeding the same mechanism); Maglev and TurboFan read it to decide what to speculate on.

TL;DR.
V8 runs each function through up to four tiers: Ignition (interpreter) becomes Sparkplug (baseline) becomes Maglev (mid tier optimizer) becomes TurboFan (top optimizer), a gearbox, shifting per function as hotness justifies.
Ignition is a register machine bytecode interpreter; its bytecode is the canonical form: compiled from by every higher tier and returned to on every deopt.
Sparkplug does zero optimization, one linear pass over bytecode to machine code, winning by deleting interpreter dispatch overhead, with Ignition compatible frames making tier up nearly free.
Maglev is the "good code, fast" middle gear: real SSA IR plus feedback driven speculation, filling the painful gap between baseline code and TurboFan's slow, expensive compiles.
TurboFan spends heavily (inlining, escape analysis, deep passes) for peak speed code, worth it only for the small hot core that dominates runtime.
Feedback vectors are the fuel: lower tiers record observed types/shapes per site; optimizing tiers speculate on them; violated speculation deopts back to Ignition.
Most functions never leave the bottom tiers, and that's the design working, since compiling cold code is pure loss.
Tier names, thresholds, and flags churn (Turboshaft is already reshaping TurboFan internals); the durable knowledge is the economics: each tier is the profitable choice for a different hotness band.
Observe it yourself with, and, but measure performance without the debug flags on.


Part 12. Hidden Classes Inline Caches.

Hidden Classes and Inline Caches.
Engines secretly rebuild C struct style layouts under your dynamic objects, and inline caches let property access ride those layouts at near native speed, until you feed one site too many shapes.

Tier: 8/10 Shape Whisperer Lesson handle:

Intuition.

Imagine a mailroom clerk sorting envelopes for a giant office building. Every envelope says something like "deliver to the x desk in whatever department this is." The naive clerk handles each envelope by walking to the department, reading the full directory posted on the wall, finding the x desk, and delivering. Every envelope. Every time. Even when ten thousand envelopes in a row go to identically laid out departments.

A smart clerk notices the pattern: "the last 500 envelopes all went to departments with the same floor plan, and in that floor plan, the x desk is always the third desk from the door." So the clerk stops reading directories. For each new envelope, they do one quick check, "same floor plan as before?", and if yes, walk straight to desk three. That's an inline cache: a per call site memo of "last time, the answer was here."

But the memo only works because departments have floor plans at all. In a dynamic language, objects are nominally free form, any property, added anytime, in any order. The engine's first trick, before any caching, is to impose floor plans anyway: it watches how objects get built and assigns every object a hidden class (V8 calls them maps, SpiderMonkey and JavaScriptCore call them shapes or structures) describing exactly which properties it has and at what fixed offsets. Objects constructed the same way share the same hidden class, so "same floor plan?" becomes a single pointer comparison.

The whole edifice rests on one empirical bet, sometimes called the dynamic languages are mostly static observation: real programs create thousands of objects from a handful of construction patterns, and a given property access almost always sees objects of one shape. When that bet pays, property access costs a compare and a load. When it fails, one access site sees many different shapes, the clerk's memo pad overflows, and you're back to reading directories. That's the slide from monomorphic bliss to megamorphic despair.

What's actually happening.

The problem: dictionaries are slow, structs are fast.

In C, point.x compiles to "load 4 bytes at offset 8 from the base pointer", the compiler knows the struct layout at compile time. In JavaScript (or our tiny language, once we give it objects), the spec says an object is essentially a dictionary: property access is a hash lookup by string key. A hash lookup means hashing the key, probing buckets, comparing strings. That's dozens of instructions and unpredictable memory traffic, versus one load instruction. Naive dictionary semantics is a huge part of why "dynamic language" historically meant "slow."

Hidden classes exist to recover the struct. The engine cannot know layouts ahead of time, so it discovers them at runtime and attaches a layout descriptor to every object.

Hidden classes: layouts discovered by watching construction.

Every object carries a pointer to its hidden class. The hidden class records, for each property name, where that property lives (e.g., "inline slot 0," "inline slot 1," "element 3 of the out of line properties array") plus attributes (writable, enumerable, etc.). Crucially, the object itself stores only values in slots; all the naming and offset metadata lives in the shared hidden class.

Hidden classes form a transition tree. Walk through what V8 does for:

The first time this runs, the engine creates C1 and C2 and records the transitions. The second time, adding x to a C0 object finds the existing transition edge and reuses C1. Every point built by this function ends up with the same hidden class C2. A million points, one shared layout descriptor, this is also a large memory win, because per object property tables would otherwise dominate the heap.

Caption: hidden classes form a transition tree keyed by property addition order, and end up as different leaves (C2 vs C5) even though they "have the same properties."

That last point is the classic gotcha: insertion order defines shape. Two objects with identical property sets but built in different orders sit on different branches of the tree and never share a hidden class.

A few more real world mechanics, stated qualitatively:
Inline slots vs overflow. Engines reserve a few in object slots (V8 estimates how many from constructor feedback); properties beyond that spill into a separate backing store. Same idea, one extra indirection.
Dictionary mode. If you abuse an object, delete properties, add huge numbers of properties, use it as a random keyed map, engines give up on shapes for that object and switch it to genuine hash table ("dictionary" / "slow") mode. It still works; it just loses every optimization in this lesson. This is why Map exists: use it when you mean dictionary.
Types can ride along. V8's maps also track field representations (e.g., "this slot has only ever held small integers"), which is extra fuel for the optimizing tiers you met in lessons 6 7. Storing a float or object into a field that was believed integer only triggers a map/field generalization, a shape adjacent change that can invalidate optimized code (lesson 9's territory).

Inline caches: memoizing the lookup per call site.

Hidden classes make layouts comparable; inline caches (ICs) make them exploitable. The technique long predates JavaScript, inline caches come from a 1984 Smalltalk paper by L. Peter Deutsch and Allan Schiffman, and polymorphic inline caches from Urs Hölzle, Craig Chambers, and David Ungar's 1991 work on the Self language. V8's founders came out of that lineage, and shapes + ICs are exactly the Self playbook applied to JavaScript.

The unit of caching is the access site, one specific spot in the code, like the obj.x inside a particular function. Each such site in the bytecode gets a feedback slot (V8 keeps these in a per function feedback vector). The IC protocol on every execution:
Load the object's hidden class pointer.
Compare it against the hidden class(es) the site has seen before.
Hit: use the cached offset, one compare + one load, no name lookup at all.
Miss: fall back to the slow generic lookup, then record (hidden class becomes offset) in the feedback slot for next time.

The site's state machine:

Caption: each access site independently degrades from monomorphic (one shape, fastest) through polymorphic (a few shapes, small scan) to megamorphic (too many shapes, gives up caching), and once megamorphic, a site does not recover.
Monomorphic, one shape cached. This is the state you design for: one compare, one load, and the optimizing compiler can go further (below).
Polymorphic, a small list of (shape, offset) pairs, checked in order. Still fast, mildly slower, and it dilutes what the optimizer can assume. Engines cap the list at a small fixed number (in V8 it has historically been four) before giving up.
Megamorphic, past the cap, the site stops tracking individual shapes and routes through a generic lookup path (V8 uses a shared global stub cache keyed by shape+name, which helps, but it's far from a monomorphic hit and it pollutes a resource shared by the whole program). Practically: a megamorphic site is a permanent toll booth.

Two framings that keep people out of trouble:
The state belongs to the site, not the object or the function as a whole. One hot obj.x inside a utility called with twenty object layouts goes megamorphic even if every caller is individually consistent.
IC states are per site history, so megamorphism is sticky: the engine has no cheap way to know your shape zoo has closed.

Why the optimizer cares: feedback becomes speculation.

ICs started life as a pure interpreter accelerator, but in a tiered engine (lesson 6) their bigger job is type feedback collection. When Maglev or TurboFan compiles a hot function, it reads the feedback vector. A monomorphic p.x site lets it emit roughly, a guarded raw memory load. Better: if several accesses in a row are guarded by the same map, the compiler proves the later checks redundant and eliminates them, so may cost one map check and two loads. Better still, known shapes let values flow unboxed through registers. This is the compounding payoff of shape discipline: monomorphic feedback doesn't just speed the interpreter, it licenses the aggressive machine code that makes JS competitive.

A polymorphic site becomes a small dispatch tree in optimized code, acceptable. A megamorphic site becomes a call into the generic runtime lookup, an optimization black hole that also blocks surrounding optimizations. And a site whose feedback turns out to be a lie (the shape zoo grew after compilation) triggers deoptimization, which is the entire subject of lesson 9.
Common misconception: "Hidden classes are like the object's type or its ES6 class, so as long as all my objects come from the same, I'm safe." Not quite, in two directions. First, hidden classes track layout history, not declared type: two Point instances diverge into different hidden classes the moment you tack an extra property onto one of them, or even (via field representation tracking) when you store a float into a field that had only ever held integers. Second, objects from different constructors can be equally fine at a given site, the site doesn't care what class name produced the object, only that the map pointer matches. class syntax encourages shape stability (all construction in one place, same order), but it neither guarantees it nor is required for it.

What this means for our tiny language.

Everything above is portable. If our tiny interpreter grows objects, the naive implementation is (or a JS Map) per object, exactly the slow dictionary. The upgrade path mirrors V8 in miniature:
Give each object a shape pointer and a flat slots array.
A Shape holds plus a table; adding a new property walks/extends the transition tree.
In the VM from lesson 5, give each GET PROP instruction one extra operand: an index into a feedback array storing. On execution, compare shapes; hit becomes, miss becomes dictionary lookup through the shape, then cache.

That's a real monomorphic IC in maybe sixty lines, and it's the artifact below.

The workflow (copy this).

The applied skill of this rung is twofold: write shape friendly code by default, and verify shapes empirically instead of guessing.

Writing for shapes:
Initialize every property in the constructor (or object literal), always in the same order. No conditional property addition; if a field is sometimes absent, initialize it to null explicitly so the shape is identical either way.
Never delete. Set to null/undefined instead; delete is a fast route to dictionary mode.
Don't add properties after construction, no tacking onto objects mid flight in hot code.
Keep fields type stable. A field that holds integers should not sometimes hold strings or floats; use separate fields or normalize at the boundary.
Use Map for map shaped data. If keys are dynamic/unbounded, you want a dictionary, reach for Map and leave objects to be structs.
At hot polymorphic sites, consider monomorphizing: split the call site (separate loops per type), or normalize inputs to one shape at the boundary. Only do this where profiling says it matters.

Verifying shapes (Node or d8, with natives syntax enabled):
Run (or build/download d8).
Use to test whether two objects share a hidden class, this is the ground truth oracle for every "do these share a shape?" question. ( functions are V8 internal, unstable across versions, and for experiments only, never ship code that depends on them.)
Use in d8 (debug builds print full map/transition details) to inspect an object's map, its instance layout, and the transition chain.
To see IC state changes, run d8 with and inspect the log: entries show each IC's transitions between states (uninitialized, monomorphic, polymorphic, megamorphic). Flag spellings and tooling change between V8 versions, so treat the exact output format as unstable.
For "is my function's feedback sane" at a higher level, on the function or (lesson 9) close the loop from shapes to optimization outcomes.

Produce the artifact.

Artifact: shapes + monomorphic inline caches in your tiny VM, plus an empirical V8 shape report. Two parts; part A is the core.

Part A, retrofit your lesson 5 VM. Add object support if you haven't, then optimize it:
Baseline: implement OBJ NEW, where each object is a plain hash map. Write a benchmark script in your tiny language: build 100k two field objects in a loop, then loop 1M times summing. Record wall time.
Shapes: add a Shape class, and a single shared EMPTY SHAPE root. Objects become. SET PROP of a new name follows or creates a transition edge; GET PROP consults shape.fields. Verify with an assertion in the host: two objects built with the same property order share the same shape object (pointer equality), and reversed order yields a different shape.
ICs: allocate a feedback array with one entry per GET PROP/SET PROP instruction (assign feedback indices at compile time). Each entry caches; on execution compare the object's shape pointer, hit becomes direct slot access, miss becomes shape table lookup + re cache. Add hit/miss counters.
Prove the states: write three tiny language programs, (a) all objects one shape (expect hit rate near 100% after warmup), (b) two shapes alternating through one access site (your single entry IC will thrash: near 0% hits, extend the entry to a 4 way polymorphic list and watch it recover), (c) ten shapes through one site (even the polymorphic list fails: this is megamorphism, at your own dinner table). Print a table: variant, IC hits, IC misses, wall time vs the step 1 baseline.

Done = the table shows the monomorphic case beating the dictionary baseline and the ten shape case collapsing back toward it, with hit rates explaining why.

Part B, interrogate V8. A short JS script run under:
Prove order matters: vs becomes false; two literals in the same order becomes true.
Prove post construction addition forks shapes: two same constructor objects, add to one becomes false.
Prove delete is destructive: create, delete a property, compare against a fresh same shape object becomes false (the deleted one has typically gone to dictionary mode).
Write one sentence per result explaining it in transition tree terms.

Keep both parts in your guide repo; the shape/IC diff to the VM is the proof of the rung.

Pitfalls.
Optimizing shapes nobody profiles. Shape discipline is nearly free to adopt as a style (consistent constructors cost nothing), but contorting an architecture to monomorphize a lukewarm call site is wasted complexity. Fix megamorphic sites that profiling shows are hot; shrug at the rest.
Conditional construction. quietly forks every downstream site into polymorphism. Always assign with a default instead.
Believing "same properties" means "same shape." Order, deletions, field representation history, and post construction additions all fork shapes. is the oracle; intuition is not.
Blaming the object when the site is the problem. A generic helper like fed every entity type in your app is megamorphic no matter how disciplined each entity's construction is. The fix is at the call site/architecture level (split the site, or normalize to one shape), not in any single constructor.
Using objects as dictionaries. Unbounded dynamic keys on a plain object guarantees dictionary mode plus megamorphic access sites. That workload is a hash table, use Map and stop fighting the engine.
Treating engine internals as API. IC list caps, when dictionary mode kicks in, output formats, function behavior, all unstable across versions and engines. Encode the principles (stable shapes, monomorphic hot sites) in your code, verify with tools when it matters, and don't hard code folklore numbers into your mental model as guarantees.
Forgetting other engines differ in detail. JavaScriptCore's structures and SpiderMonkey's shapes follow the same playbook with different tuning. Shape friendly code is portable; version specific tricks are not.

Terms used.
Hidden class (map / shape / structure), engine internal descriptor of an object's exact property layout (names becomes slots + attributes); objects built identically share one.
Transition (tree), the edge from one hidden class to its successor when a property is added; all shapes in a program form a tree rooted at the empty shape.
Inline cache (IC), per access site memo of the shape(s) seen there and the corresponding slot offsets, letting repeat accesses skip name lookup.
Feedback vector / feedback slot, per function array (V8) holding each site's IC state; doubles as the type feedback source for optimizing compilers.
Monomorphic / polymorphic / megamorphic, a site having seen one / a few / too many distinct shapes; fastest / fast / gives up caching respectively.
Dictionary (slow) mode, per object fallback where the engine abandons shapes and stores properties in an actual hash table (triggered by delete, huge property counts, etc.).
Stub cache, V8's shared global cache backing megamorphic sites; better than nothing, far worse than a monomorphic hit.
Map check / shape guard, the compare emitted by optimized code before a raw offset load; failing it triggers deoptimization.
Field representation, per slot value kind tracking (e.g., small integer vs double vs tagged) piggybacking on V8 maps; changing it generalizes the field and can invalidate code.

Going deeper.
Deutsch & Schiffman, "Efficient Implementation of the Smalltalk 80 System" (POPL 1984), the original inline cache.
Hölzle, Chambers & Ungar, "Optimizing Dynamically Typed Object Oriented Languages With Polymorphic Inline Caches" (ECOOP 1991), PICs, from the Self project that V8 descends from intellectually.
V8 blog & docs, "Fast properties in V8" (Camillo Bruni) for maps, transitions, inline vs dictionary properties; "What's up with monomorphism?" (Vyacheslav Egorov, mrale.ph), the classic deep dive on IC states with; Egorov's mrale.ph generally is the richest source on this topic.
Mathias Bynens & Benedikt Meurer, "JavaScript engine fundamentals: Shapes and Inline Caches", cross engine treatment (V8 vs JSC vs SpiderMonkey terminology and mechanics).
Nystrom, Crafting Interpreters, ch. 20 (Hash Tables), the baseline you're beating; the book stops at dictionaries, which is exactly why this lesson's artifact extends clox style objects with shapes.

Check yourself.
Why does the order of property assignment affect whether two objects share a hidden class, even when the final property sets are identical?
Walk through what happens, step by step, the first three times a single obj.x bytecode instruction executes against objects of the same shape. What is stored where, and what work is skipped on execution three?
A colleague says "this function is megamorphic." What's imprecise about that sentence, and why does the correction matter for fixing the problem?
How does a monomorphic IC state end up making optimized machine code faster, beyond speeding up the interpreter? Name two distinct mechanisms.
You suspect two code paths produce differently shaped objects that should be identical. What exact tool/incantation gives you ground truth, and what are two construction differences (besides property set) that could explain a "different shapes" answer?

Answers
Hidden classes live in a transition tree keyed by successive property additions from the empty shape. and walk different branches and land on different leaf shapes; the engine identifies shapes by construction path, not by final property set, because that's what makes shape reuse a cheap pointer following operation during construction.
Execution 1: the site's feedback slot is uninitialized; the VM does the full generic lookup (through the shape's field table or dictionary), finds the slot offset, and records in the feedback slot, the site is now monomorphic. Execution 2: compare incoming object's shape pointer to the cached shape, equal, load directly from the cached slot offset; the entire by name lookup is skipped. Execution 3: identical to 2. All state lives in the per site feedback slot, not on the object.
IC state attaches to individual access sites (specific property loads/stores/calls in the bytecode), not to whole functions or to objects. A function contains many sites in different states. The correction matters because the fix is site local: find which access sees many shapes, then either split that call site per type or normalize its inputs to one shape, constructor discipline elsewhere won't help a site that legitimately receives twenty layouts.
(a) The optimizing compiler reads monomorphic feedback and compiles the access as a shape guard plus a raw fixed offset load, replacing any runtime lookup; (b) redundant guard elimination, consecutive accesses dominated by the same map check need only one check total (and known shapes further enable unboxing/register allocation of field values). Polymorphic feedback instead forces dispatch trees, and megamorphic feedback forces generic runtime calls that also block surrounding optimizations.
Run under (or d8) and compare with; in d8 shows the maps and transitions themselves. Beyond differing property sets: different property insertion order; a delete (dictionary mode); a post construction property addition on one path; or differing field representation history (e.g., one path stored a double where the other only ever stored small integers).

TL;DR.
Naive dynamic objects are hash tables; hash lookups per property access are why dynamic languages were slow. Engines fix this by discovering struct layouts at runtime.
A hidden class (map/shape/structure) records property names becomes fixed slot offsets; identically constructed objects share one, via a transition tree rooted at the empty shape.
Insertion order, delete, post construction additions, and field type history all fork shapes; "same properties" ≠ "same shape."
An inline cache memoizes, per access site, the shape(s) seen and their offsets: hit = one pointer compare + one load.
Sites degrade monomorphic becomes polymorphic (small cached list) becomes megamorphic (cap exceeded; permanent generic lookup). Megamorphism is sticky and belongs to the site, not the object.
IC feedback is also the optimizer's fuel: monomorphic sites compile to shape guard + raw load with redundant guards eliminated; megamorphic sites are optimization black holes; wrong feedback later means deopt (lesson 9).
Style that's free and always right: initialize all fields in the constructor in one order, never delete, keep fields type stable, use Map for dictionary workloads.
Verify, don't guess: +, d8's and.
The playbook is 1980s Smalltalk/Self (Deutsch Schiffman ICs, Hölzle et al. PICs) applied to JS, and small enough that you just built shapes + ICs into your own VM.


Part 13. Deoptimization.

Deoptimization and What Breaks It.
When the JIT's bets go bad, the engine must unwind optimized code mid flight and fall back to the interpreter, this lesson teaches you to see those bailouts, name their causes, and fix them.

Tier: 9/10 Deopt Detective Lesson handle: deoptimization

Intuition.

An optimizing JIT is a bank that issues loans on speculation. TurboFan looks at your function's history, "this parameter has been a small integer 10,000 times in a row", and lends you machine code priced as if that will stay true forever. The loan document has fine print: guard checks, tiny comparisons baked into the optimized code that verify the assumptions on every entry or at key points inside.

Deoptimization is the margin call. The guard fails, a string shows up where integers lived, an object arrives wearing an unfamiliar shape, and the engine forecloses immediately. It cannot just crash or compute garbage; JavaScript semantics must hold no matter what. So the engine performs one of the most remarkable maneuvers in systems programming: it takes the current machine state, registers, spilled stack slots, values that were never even materialized because the optimizer proved it didn't need them yet, and reconstructs the interpreter's world as if the optimized code had never run. Bytecode offset, accumulator, register file, stack frames for every inlined function: rebuilt from a recipe the compiler wrote down at compile time. Then execution resumes in Ignition at exactly the right bytecode, and the program never notices.

This is the mirror image of the on stack replacement you met in lesson 6. OSR climbs into optimized code mid loop; deopt climbs back out. Both are frame transplants. Deopt is the one that happens when you lied to the compiler.

The cost model matters more than the mechanism: a single deopt is a blip, some wasted compile time, a stretch of slow interpretation, likely a re optimization later. A deopt loop, optimize, deopt, re optimize on the same bad assumption, deopt again, is a performance disaster, because you pay optimizing compile costs repeatedly and never get to keep the fast code. Engines defend themselves by tracking deopt counts per function and eventually refusing to optimize ("disabled for optimization"), which leaves you permanently in a lower tier. The Deopt Detective's job is to find these sites and remove the lie.

What's actually happening.

The anatomy of a speculation.

Recall the chain from lessons 6, 8: Ignition executes bytecode and records type feedback in the feedback vector, which maps flowed through each property access, which operand types hit each. Maglev and TurboFan read that feedback and specialize: "this is Smi addition," "this obj.x is a load at offset 12 for hidden class C1." Every such specialization is only valid conditionally, so the compiler emits the condition as a runtime check:
Smi check, is this value a tagged small integer? (V8 tags Smis with a low bit so the check is a single test instruction.)
Map check, does this object's hidden class pointer equal the expected map?
Bounds check, is the index inside the array?
Hole check, did this array load actually return an element, or the hole marker from a sparse array?

When a check fails, execution jumps to a deoptimization exit. What lives there is not the slow path, it's a trampoline into the engine's Deoptimizer with an ID pointing at metadata.

Frame translation: the compiler's confession.

Here's the deep part. Optimized code doesn't keep values where the interpreter would. It keeps them in machine registers, spills them to arbitrary stack slots, keeps numbers untagged (raw doubles or raw int32s rather than heap boxed values), and, via escape analysis, may not have allocated some objects at all, keeping their fields as loose scalars because it proved the object never escaped.

So for every point where a deopt can occur, the optimizing compiler records translation metadata: a recipe saying, "to rebuild the interpreter frame at bytecode offset N: interpreter register r0 comes from machine register rax, r1 is the constant 42, r2 is stack slot 3 retagged as a heap number, and r3 is an object of map C1 that must now be materialized, actually allocated, with field x from register rbx." If the optimizer inlined three functions into one blob of machine code, the recipe rebuilds three separate interpreter frames, because from the interpreter's perspective those calls really happened.

This metadata is why deoptimization support is expensive to build and why "the optimizer can do anything it wants" is false: it can only do transformations it knows how to undo describe. It's also why deopt points constrain optimization, the compiler must keep enough information alive to reconstruct state at every one.

Eager, lazy, and soft.

V8 distinguishes flavors of bailout (names have shifted slightly across versions; the concepts are stable):
Eager deopt, a guard fails inside the running optimized code; the function bails out on the spot. This is the "you lied about types" case.
Lazy deopt, the code wasn't wrong when it ran, but something elsewhere invalidated an assumption it depends on, say, another script modified a prototype the code had specialized against, or a field everyone assumed was constant got written. The engine can't rip code out from under a running frame safely at arbitrary points, so it patches the affected code's return sites / marks the code for bailout, and the deopt happens when execution next returns into it. This is the mechanism behind code dependencies: optimized code registers itself as depending on facts ("this map is stable," "this prototype chain is unchanged"), and mutating those facts deoptimizes every dependent.
Soft deopt, not a failure at all: the optimized code reaches a path it has no type feedback for (the profiler never saw it run). Rather than compile blind, the compiler planted a bailout that says "go run this in the interpreter and collect feedback." You'll see reasons like "insufficient type feedback" in traces; these are normal during warmup.

The lifecycle that matters: a function can cycle between tiers a few times, but repeated deopts get it permanently benched in the slow tier.

Two more distinctions worth carrying:
After a deopt, the feedback that caused it is now wider, the site that was monomorphic on Smi is now polymorphic on Smi or string. Re optimized code will handle both, be somewhat slower, but stop deopting on that cause. Feedback generally only widens; it doesn't forget (until the engine flushes feedback for cold functions).
Deopt counts are tracked. Cross the threshold and V8 marks the function as not optimizable, the worst steady state, because you keep interpreter costs forever.

The three big breakers.

1. Type instability. A variable, parameter, or arithmetic site that sees different primitive types across calls. called with integers, then doubles, then strings forces progressively more generic code, and each transition can be a deopt. The classic subtle version: an integer counter that overflows Smi range and becomes a heap double, or an array of integers that receives one NaN or fractional value and transitions its elements kind (V8 tracks arrays as e.g. packed Smi becomes packed double becomes generic, and holey variants; transitions are one way toward generic). Code specialized for the old kind deopts or, worse, all future arrays from the same site start life in the slower kind.

2. Shape changes (lesson 8's hidden classes, now weaponized). A map check guards every specialized property access. Things that change or fragment maps:
adding properties in different orders on different code paths;
adding properties after construction instead of in the constructor;
(typically drops the object to dictionary mode, no hidden class at all, no IC fast path);
changing a field's representation (a field that always held Smis receives a double or an object, V8 generalizes the field, invalidating code that depended on the old representation: a lazy deopt for every function that specialized on it);
mutating prototypes after code has specialized against the prototype chain.

3. Megamorphic sites. Strictly, megamorphism (an IC that has seen more than 4 maps, in V8's current design) is not itself a deopt, it's a downgrade. The IC gives up on caching per map and goes through a generic lookup path (a shared stub cache probe, then runtime lookup). The optimizer, seeing megamorphic feedback, doesn't speculate at all: it emits the generic path directly. No deopt, but also no fast path, you've pre surrendered. Megamorphic sites matter to the Deopt Detective for two reasons: they're often the residue of past deopts (feedback widened until it saturated), and a polymorphic heading to megamorphic site deopts repeatedly on its way down.
Common misconception: "Deoptimization means my code is permanently slow now." No, a deopt is a transition, not a verdict. The function drops to the interpreter, gathers broader feedback, and usually gets re optimized into slightly more general (still fast) code. The real pathologies are the deopt loop, same cause firing every time, re optimization never sticking, and the endgame where the engine disables optimization for the function entirely. One deopt in a trace is noise; the same deopt reason at the same source position appearing again and again is your case file.

What deopt reasons actually look like.

When you run Node or d8 with, each bailout prints the function, the deopt kind (eager/lazy/soft), the bytecode offset, and a human readable reason string. Reasons you will actually meet in the wild include (wording varies by V8 version):
/ Smi, a value expected to be a small integer wasn't (or was, where a heap object was expected)., map check failure: object shape differs from the specialized one., an inlined or specialized call site got a different function than expected., soft deopt; the path had never run when the function was compiled., array index speculation failed.
hole, loaded the hole from a holey array where packed was assumed.
variants and dependency invalidations for the lazy cases (field representation changed, prototype changed).

The trace also shows the source position, which is what turns a reason string into a diagnosis.

The workflow (copy this).

The triage loop, using stock Node.js (which embeds V8 and passes these flags straight through):

Step 1, Reproduce under load. Deopts only happen to optimized code, and code only optimizes when hot. Run the real workload or a driver that calls the suspect path tens of thousands of times. A function called twice will never deopt because it will never be optimized.

Step 2, Capture a deopt trace.

Optionally add to also see when functions get optimized (and re optimized, the deopt loop signature is opt/deopt/opt/deopt for the same function).

Step 3, Filter for repeat offenders. Ignore one off soft deopts during warmup. Sort by (function, reason, source position) and count. Anything firing more than a handful of times, or any function that appears in both and output repeatedly, is a suspect.

Step 4, Classify the reason.

Diagnosis is a lookup table: the reason string tells you which of four root causes to hunt.

Step 5, Confirm the shape/IC story if needed. For cases, (lesson 8's tool) shows the IC at that source position marching (mono becomes poly becomes megamorphic). That confirms multiple shapes are reaching the site and often reveals which shapes, so you can find their construction sites.

Step 6, For interactive spelunking, use natives syntax. With you get intrinsics for controlled experiments:

These intrinsics are unstable internal APIs for experimentation only, never ship code that depends on them. They exist so you can force optimization deterministically instead of hammering a loop and hoping.

Step 7, Use a visual tool for big traces. Raw output on a real app is a firehose. Deopt Explorer (a VS Code extension from Microsoft, built around V8's logging) and similar community viewers ingest a V8 log and map deopts and IC states onto your source. For engine level work, V8's own log ( / style workflows) and the d8 shell give finer control. Tool names churn; the underlying flags, are the stable substrate.

Step 8, Fix the source, re run, verify the trace goes quiet. The success criterion is not "feels faster", it's "the recurring (function, reason, position) triple no longer appears, and shows the function optimizing once and staying optimized."

Produce the artifact.

Build a deopt lab: one file, three induced deopts, each observed, explained, and fixed. This is the rung's proof, not that you avoided deopts, but that you can summon, read, and dispel them.

Create:

Your deliverables, in a short lab notebook  alongside the script:
The raw trace lines for each case, pasted verbatim, with the reason string highlighted. (Reason wording differs across Node versions, record your version with; part of the exercise is learning that the strings are version flavored but the taxonomy isn't.)
A one paragraph explanation per case: which guard failed, what feedback the function had, what the feedback becomes afterward. Use before and after to show the tier change.
The fixed versions: sum split into sumNums/concatStrings call sites (or fed one type); makeB rewritten to build properties in the same order as makeA; the holey case fixed by never assigning past the end. Re run and show the trace is quiet, function optimizes and stays optimized through all calls.
One deopt loop demonstration: alternate and in a loop with and capture the opt/deopt churn, then note what the engine eventually does (feedback widens to handle both, or optimization is disabled). Describe what you observe rather than what you expected.

Stretch goal, closing the loop with your running artifact: your bytecode VM from lesson 5 executes unconditionally generic opcodes, so it cannot deopt, there's no speculation to fail. Write a paragraph in the notebook specifying what your VM would need to support deopt if you added a speculative ADD SMI opcode: (a) a guard, (b) a fallback generic path, (c) where the interpreter visible state lives at the guard so nothing is lost bailing out. If you can name those three requirements for your own VM, you understand deoptimization better than most working engineers.

Pitfalls.
Treating every trace line as a bug. Soft deopts ("insufficient type feedback") during startup are the system working as designed. Triage by recurrence, not existence.
Fixing the deopt site instead of the producer. A deopt in getX is almost never fixed in getX, the bug is at the construction sites producing differently shaped objects. Detectives follow the shapes upstream.
Micro fixing into unreadable code. Splitting one clean polymorphic function into five monomorphic clones can be the right call on a proven hot path and vandalism everywhere else. Deopt hygiene is for the hot 1%; profile first (lesson 10 makes this precise).
Benchmarking with and calling it real. Natives syntax forces states the production heuristics might never reach. It's a microscope, not a load test.
Forgetting lazy deopts exist. If a function deopts without any bad value flowing through it, look for external mutation: a library patching a prototype, a config write changing a field's representation, Object.defineProperty on a shared object. The crime scene and the criminal are in different files.
Assuming reason strings and thresholds are stable API. IC polymorphism limits, deopt count limits, and message wording are internal details that move between V8 versions. Reason categories (type check, map check, bounds, feedback missing, dependency) are the durable knowledge.
Deleting properties on hot objects. delete is the fastest route to dictionary mode. Set the field to undefined/null if the shape must live on.

Terms used.
Deoptimization (bailout), abandoning optimized machine code mid execution and resuming in a lower tier at the equivalent bytecode position.
Guard (check), a runtime test compiled into optimized code that validates a speculation (Smi check, map check, bounds check).
Deopt exit / deopt point, the location in optimized code where a failed guard transfers control to the Deoptimizer.
Translation metadata, compiler recorded recipe for reconstructing interpreter frames (registers, stack, inlined frames) from optimized frame state.
Materialization, allocating, at deopt time, an object the optimizer had eliminated via escape analysis.
Eager deopt, bailout triggered by a guard failing inside the running code.
Lazy deopt, bailout of code invalidated externally (a dependency broke); takes effect when execution next returns into that code.
Soft deopt, planned bailout on a path compiled without type feedback; collects feedback rather than signaling failure.
Code dependency, a registered assumption (stable map, unchanged prototype) whose violation invalidates dependent optimized code.
Deopt loop, repeated optimize becomes deopt cycles on the same cause; the engine eventually disables optimization for the function.
Elements kind, V8's internal classification of array storage (packed vs holey, Smi vs double vs generic); transitions are one way toward generic.
Dictionary mode, hash table fallback representation for objects that abandoned hidden classes (e.g., after delete).
Megamorphic site, an IC that saw too many maps and fell back to generic lookup; the optimizer stops speculating there.

Going deeper.
V8 blog (v8.dev/blog), the primary source. "TurboFan" and tiering posts cover speculative optimization and bailouts; the Sparkplug and Maglev announcement posts explain what each tier does and doesn't speculate on.
Franziska Hinkelmann, "JavaScript engine fundamentals" era talks and posts on V8 internals, clear treatment of hidden classes, ICs, and deopt from a V8 team member.
Mathias Bynens & Benedikt Meurer, "JavaScript engine fundamentals: Shapes and Inline Caches" and their JSConf talks, the canonical cross engine (V8/SpiderMonkey/JSC/Chakra) explanation of shapes, ICs, and why megamorphism hurts.
Benedikt Meurer's blog, deep dives on TurboFan's speculation and deopt behavior written while he worked on it.
V8 source, is surprisingly readable: the Deoptimizer class, translation opcodes, and materialization live there. Reading code makes "frame reconstruction" concrete.
Deopt Explorer (Microsoft, VS Code extension) and its introductory write up, a worked tour of using V8 logs to hunt real deopts in TypeScript/JavaScript codebases.
Nystrom, Crafting Interpreters, no JIT, but chapter 30's optimization discussion frames why unconditional (non speculative) fast paths are the design alternative to guarded speculation.

Check yourself.
Optimized code has values in registers, untagged doubles on the stack, and an object that was never allocated thanks to escape analysis. Walk through what must happen for this code to deopt safely back to the interpreter.
Explain the difference between an eager deopt and a lazy deopt, and give a concrete JavaScript action that causes each.
Why is a megamorphic property access not a deopt, and in what sense is it worse than one?
A colleague's trace shows deopts at startup and they're rewriting code to eliminate them. What do you tell them?
deopts with "wrong map" even though every object passed to it has an x property. Name two distinct construction site causes, and say where the fix goes.

Answers
The guard fails and jumps to a deopt exit, which invokes the Deoptimizer with an ID into translation metadata recorded at compile time. The metadata maps each interpreter visible slot to its current location: registers are read out, untagged doubles are re boxed as heap numbers, and the escape analyzed object is materialized, allocated now and its fields filled from the scattered scalars. If functions were inlined, one machine frame is expanded into multiple interpreter frames. Execution then resumes in the interpreter at the recorded bytecode offset, with semantics identical to never having optimized.
Eager: a guard inside the running code fails on a live value, e.g., passing a string to a function whose was Smi specialized. Lazy: the code was fine, but an external mutation broke a registered dependency, e.g., another module assigns to a prototype, or a write changes a field's representation from Smi to double; the dependent code is marked invalid and bails out when next returned into.
With megamorphic feedback the optimizer never speculates at that site, it compiles the generic lookup path directly, so there's no guard to fail and nothing to bail out of. It's worse in the sense that a deopt is a transition (you usually get re optimized fast code), whereas megamorphism is a steady state: every execution pays the generic path forever, invisibly, with no trace line to flag it (you need, not, to see it).
Those are soft deopts: the function was optimized before some paths ever executed, so the compiler planted feedback collecting bailouts on the cold paths. They fire once or twice during warmup, feedback fills in, and re optimized code covers the paths. Triage by recurrence, only reasons repeating at the same site under steady state load are worth code changes.
(a) Two construction sites add the same properties in different orders ( vs y then x), yielding different hidden classes; (b) one path adds x in an object literal / constructor and another adds it after creation (or something deletes a property, dropping objects to dictionary mode), again different shapes reaching the same IC. The fix goes at the construction sites, not in getX: one canonical initialization order, all fields initialized at construction, no deletes.

TL;DR.
Optimized code is a bet plus guards; deoptimization is the engine paying out when a guard fails, reconstructing interpreter frames (registers, inlined frames, even never allocated objects) from compiler recorded translation metadata and resuming in bytecode.
Three flavors: eager (guard fails on a live value), lazy (an external mutation broke a dependency; bails on next return into the code), soft (cold path with no feedback, normal warmup, not a bug).
The three breakers: type instability (mixed primitive types / Smi becomes double overflow / elements kind transitions), shape changes (property order, post construction adds, delete, prototype mutation, field representation widening), and megamorphic sites (not a deopt, a permanent pre surrender to the generic path).
One deopt is a transition; a deopt loop is the disease, and enough deopts get the function disabled for optimization permanently.
Tooling: (+ for loop detection, for shape confirmation), intrinsics for deterministic experiments, Deopt Explorer for real codebases.
Triage by (function, reason, source position) recurrence, classify by reason category, and fix the producer (construction sites, callers), not the deopt site.
Reason strings and thresholds are version flavored internals; the taxonomy (type check / map check / bounds / feedback missing / dependency) is the durable knowledge.
Your lesson 5 VM can't deopt because it never speculates, speculation, guards, and reconstructible state are a package deal.


Part 14. Aot Vs Jit And Benchmarks.

AOT vs JIT and Why Microbenchmarks Lie.
The last rung: reason like an architect about startup vs warmup vs peak throughput, and learn the specific mechanisms by which microbenchmarks produce confident, wrong answers.

Tier: 10/10 Performance Architect Lesson handle:

Intuition.

Think of two chefs entering a cooking competition.

The AOT chef spent the week before the competition prepping. Every sauce is reduced, every vegetable is julienned, every station is laid out. The moment the clock starts, plates go out. But all that prep was done blind, the chef guessed what the judges would order. If the judges ask for something off menu, there's no time to adapt; the prep is frozen.

The JIT chef shows up with raw ingredients and a knife. The first few plates are slow, embarrassingly slow, because the chef is prepping while cooking. But this chef watches the judges eat. "They're ignoring the garnish. They keep asking for more of the spicy one." By the second hour, the JIT chef has reorganized the entire kitchen around what the judges actually want, and plates are flying out faster than the AOT chef could ever manage, because the AOT chef optimized for a guess, and the JIT chef optimized for reality.

Now the punchline that makes this lesson necessary: a food critic walks in, tastes one bite from each kitchen in the first five minutes, and publishes a definitive ranking.

That critic is a microbenchmark. The first five minutes measure the AOT chef's prep and the JIT chef's chaos. The ranking is real data, and it tells you almost nothing about a full dinner service. Every lie microbenchmarks tell is some version of this: measuring a window of execution that doesn't represent the execution you actually care about, of a system that is actively watching you measure it.

What's actually happening.

You've built the whole gearbox by now: a tree walker (lesson 4), a bytecode VM (lesson 5), and you understand how a JIT layers speculative machine code on top (lessons 6, 9). This lesson is about the decision layer above all of that: when do you want compilation to happen, and how do you measure any of it without fooling yourself?

The three currencies: startup, warmup, peak.

Every execution strategy is a trade across three distinct costs, and conflating them is the root architectural error.
Startup, time from "process launched" to "first useful work done." AOT compiled binaries win here almost by definition: the machine code already exists on disk. A JIT based runtime has to load, parse or verify its input, initialize its tiers, and begin executing in its slowest tier.
Warmup, time from "first useful work" to "steady state performance." This is the JIT's tuition period: profiling counters ticking up, type feedback accumulating in inline caches (lesson 8), hot functions climbing the tiers (lessons 6, 7). During warmup, the system is spending CPU on compilation in the hope of earning it back later.
Peak throughput, sustained performance once everything hot has been compiled at the top tier. Here the JIT holds a structural advantage it can (not must) cash in: it optimizes against observed behavior, the actual types that flowed, the actual branches taken, the actual call targets, while an AOT compiler optimizes against all possible behavior, or against a profile gathered on some earlier, possibly unrepresentative run.

The architect's question is never "which is faster?" It is "which currency does my deployment actually spend?"

The table is the decision: pick the strategy by which currency your deployment actually spends, not by any single "X is faster than Y" claim.

Why the JIT can win peak, and why "can" is doing real work.

A JIT's structural advantages at peak are exactly the mechanisms from lessons 6, 9:
Speculation on observed types. An inline cache that has seen only one shape lets the JIT compile a property access as a check plus load instead of a hash lookup. AOT compilers for dynamic languages cannot do this without whole program analysis or profiles.
Speculative inlining across dynamic calls. If the call site has one observed target, inline it, guard it, and unlock every downstream optimization inlining enables.
Optimizing across the actual configuration. Flags read at startup, plugins loaded, feature toggles, a JIT sees their runtime values and can constant fold entire branches away. AOT sees variables.
Deopt as a safety net. The JIT can be aggressive because it can bail out (lesson 9). An AOT compiler must be correct for every input forever, which forces conservatism.

But the JIT also pays structural taxes: compilation happens on your CPU at runtime; profiling instrumentation costs even in the baseline tiers; multiple compiled versions of code plus profiling metadata inflate memory; and performance becomes less predictable, the same program can run at visibly different speeds depending on what warmed up in what order, whether a deopt storm hit, whether a megamorphic site poisoned an inline cache.

AOT's mirror image virtue is determinism: the code that runs is the code that shipped. No warmup cliff, no deopt, no performance dependent on input order. For latency sensitive systems, predictable and slightly slower routinely beats fast on average with cliffs.

The middle of the spectrum.

The AOT/JIT line is as blurry as the compiler/interpreter line from lesson 1, and real systems live in the middle:
Profile guided optimization (PGO): run the AOT compiled program on representative input, record a profile, recompile using it. This buys AOT some of the JIT's "optimize for reality" advantage, but only for the reality captured in the profile. If production traffic drifts from the profiling run, the optimizations quietly stop matching.
AOT with closed world assumptions: ahead of time native compilation of traditionally JIT languages (GraalVM Native Image for Java is the canonical example) trades away dynamic loading and some reflection freedom for fast startup and low footprint, a re spend of the three currencies, not a free win.
Snapshotting and caching: V8 uses heap snapshots to skip re initializing built ins, and engines cache bytecode and even optimized code between runs, attacking warmup without giving up JIT peak.
Baseline only strategies: ship a fast non optimizing compiler (a Sparkplug like tier, lesson 7) and skip the expensive tiers where warmup can't be amortized.

The lesson: AOT vs JIT is not a binary. It's a dial over when compilation work happens and what information it gets to use.

Why microbenchmarks lie: the specific mechanisms.

Now the second half of the rung. A microbenchmark is a tiny loop timed in isolation. Against a modern JIT runtime, it fails in specific, nameable ways. Learn the names and you can spot each failure in the wild.

Lie 1: Dead code elimination, you benchmarked nothing.
Your loop computes a value nobody reads. An optimizing tier proves the result unused and deletes the computation, possibly the whole loop. You then publish an astonishing throughput number for code that no longer exists. The fix is sinking results: accumulate them, write them somewhere the compiler must treat as observable, or use a benchmark harness's blackhole facility. This is the most common microbenchmark death, and it flatters exactly the systems with the best optimizers.

Lie 2: Constant folding, you benchmarked a lookup table.
Your inputs are compile time (or JIT observable) constants. The optimizer computes the answer once and your loop measures "load precomputed constant." Real code gets unpredictable inputs. Fix: source inputs from something the compiler cannot see through, read them from state initialized outside the measured region, in a way that stays opaque.

Lie 3: Unrepresentative type feedback, the monomorphic mirage.
This is the deep, engine specific lie, and lessons 8, 9 armed you to see it. Your microbenchmark calls the function with one shape of input, so every inline cache goes monomorphic and the JIT compiles the fastest possible specialization. In production, that same call site sees five shapes, goes megamorphic, and runs a fundamentally different (slower) code path. The microbenchmark wasn't noisy, it was precisely measuring a different program than the one production runs. The reverse also happens: benchmark harnesses that run many workloads through one shared harness function can poison its inline caches into megamorphism, making everything look uniformly slow.

Lie 4: Warmup mismeasured, or assumed.
Include the first iterations and you're averaging interpreter, baseline tier, and optimized code into one meaningless number. Exclude "warmup" naively and you assume the system reaches a steady state at all. The empirical study Virtual Machine Warmup Blows Hot and Cold (Barrett, Bolz Tereick, Diekmann, Hughes, Tratt; OOPSLA 2017) tested that assumption across major VMs and found that a substantial fraction of benchmark/VM pairs never stabilize the way "warmup then steady state" folklore predicts, some slow down over time, some oscillate indefinitely. The honest response is not a magic warmup count; it's plotting the per iteration time series and looking at it.

Lie 5: OSR distortion.
A single long running hot loop gets optimized via on stack replacement (lesson 6). OSR compiled loops can be optimized differently than the same code entered through a normal function call, the compiler enters the loop mid flight with less context. A microbenchmark structured as one giant loop may measure the OSR flavored compilation of code that production always enters through regular calls. Fix: put the measured work in a function called many times, not one loop iterated forever.

Lie 6: Environmental noise wearing a lab coat.
GC pauses landing inside (or conveniently outside) your timing window; CPU frequency scaling and thermal throttling; other processes; the allocator having a warm heap for whichever variant ran second. Run order alone can flip a comparison's winner. Fixes: interleave and randomize run order, use fresh processes per configuration, run many iterations, and report distributions, not a single mean. Statistically Rigorous Java Performance Evaluation (Georges, Buytaert, Eeckhout; OOPSLA 2007) showed that prevailing "best practice" methodologies could yield contradictory conclusions from the same data, and argued for confidence intervals over point numbers.

Lie 7: The harness measures itself.
Timer call overhead around a nanosecond scale operation; the loop counter and branch dominating the loop body; the benchmark framework's own indirection getting inlined (or not) differently per variant. If the thing you measure is smaller than the machinery measuring it, you have a machinery benchmark.

Triage a benchmark claim by walking these gates in order, most numbers die at the first two.

The lifecycle you are actually sampling.

Every timing you take is a sample from somewhere on this lifecycle, and honesty means knowing where:

A benchmark number is meaningless until you can point at which state of this lifecycle it sampled, and short lived processes may live and die entirely in the cold states.

Note the back edge: steady state is not permanent. A workload phase change (the nightly batch job starts, a new request type arrives) can invalidate speculation, trigger deopts, and send the system back into warmup. Long running server benchmarks that never exercise a phase change overstate stability.
Common misconception: "Microbenchmarks are just noisy, run them longer and the truth averages out." No. Noise averages out; bias does not. Dead code elimination, constant folding, and monomorphic inline caches are not noise, they are the runtime systematically executing a different program than the one production runs. A biased benchmark run for a million iterations gives you the wrong answer with beautiful error bars. More repetition tightens your confidence interval around the wrong value.

What honest measurement looks like.

Flip each lie into a design rule and you get the honest benchmark checklist:
Decide which currency you're measuring, startup, warmup, or peak, and design a separate measurement for each. One number cannot report three currencies.
Benchmark the workload, not the operation, whenever the decision is architectural. Operation level microbenchmarks are for explaining differences you already observed at workload level, not for discovering them.
Sink every result; make every input opaque.
Feed production shaped data, the real mix of types, shapes, sizes, and orderings, because lesson 8 taught you the engine specializes to exactly that mix.
Plot per iteration times for the full run before summarizing anything. The shape of the curve (flat? still descending? sawtooth? bimodal?) is more informative than any statistic derived from it.
Multiple fresh processes per configuration, randomized/interleaved order, distributions reported (median and spread, not just mean, means are hostage to GC outliers).
In JS land, use engine tooling to verify what actually ran: the deopt/IC tracing flags from lesson 9 tell you whether the benchmarked code was optimized, deoptimized, or quietly running in the interpreter the whole time.
State the scope of the claim. An honest conclusion sounds like: "On this machine, this engine version, this input distribution, steady state median of X differs from Y by Z%." Anything broader is extrapolation, and engine updates routinely invalidate it, this is why V8 retired the Octane benchmark suite in 2017, publicly noting that engines (V8 included) had accumulated optimizations tuned to Octane's specific code patterns that didn't help, and sometimes hurt, real web pages. Even the engine vendors got benchmark gamed by their own suite. That episode, plus Goodhart's law, is the whole story: when a benchmark becomes a target, it stops measuring what you cared about.

The workflow (copy this).

When you face a "which is faster / which strategy" question, run this procedure:
Name the deployment's dominant currency. Short lived process? Startup. Server? Peak plus tail latency. Interactive? Startup and responsiveness. Write it down; it decides everything downstream. becomes verify: you can state in one sentence which currency wins ties.
Choose the measurement level. Architectural decision becomes macro/workload benchmark. Explaining a known regression becomes microbenchmark of the suspect operation, with the lies defended against. becomes verify: the benchmark's shape matches the question's shape.
Build the harness against the checklist: results sunk, inputs opaque, production shaped data, function call structure (not one mega loop), fresh process per configuration.
Run and plot the per iteration time series first. Classify the curve: flat after descent (steady state reached), still descending (undermeasured), sawtooth (GC or deopt cycling), bimodal (two code paths, investigate with IC/deopt tracing). Only after classifying may you summarize.
Summarize as distributions, median, percentiles, spread, across multiple process runs with randomized order.
Cross examine with runtime tooling: confirm the hot code actually reached the tier you think you measured; check for deopts and megamorphic ICs inside the measured region.
Write the claim with its scope attached (machine, runtime version, input distribution, lifecycle phase). If the sentence feels too hedged, that's the correct amount of hedging.

Produce the artifact.

Your running artifact is the tiny language with two engines: the tree walking interpreter (lesson 4) and the bytecode VM (lesson 5). You will now benchmark them against each other honestly, and produce a one page benchmark report, the Performance Architect's proof.

Part 1, the naive benchmark (build the lie on purpose).
Write a script that runs one workload program (e.g., the recursive fibonacci or loop heavy program you've used throughout) once through each engine, timed with a single start/stop timestamp, and prints two numbers. Note the winner. This is your control: the food critic's one bite.

Part 2, the honest benchmark.
Rebuild the measurement following the workflow:
Run each engine in a fresh process per trial, multiple trials, alternating order.
Inside each process, execute the workload many times in a loop of function calls, recording per iteration wall time into an array; consume each result (accumulate outputs and print the accumulator at the end so nothing can be argued away as dead).
Emit the per iteration series as CSV.
Plot both series (any plotting tool). Classify each curve. Your tree walker and VM are not JITs, but you are running them on one (Node/V8 if your implementation language is JS), so the curves will still show V8 warming up on your interpreter's own hot loops: your dispatch loop is the code being tiered up. Seeing your own interpreter get JIT compiled underneath you is the point.
Report median and spread per engine, per lifecycle phase (early iterations vs late iterations), not one number.

Part 3, the report.
One page, four sections: (1) the naive numbers and the honest numbers side by side, with the naive methodology's specific lies named; (2) the two time series plots with the curve shapes classified; (3) the scoped claim ("on this machine, engine X's steady state median is."); (4) one paragraph answering: for which deployment shape would the tree walker still be the right choice despite losing on peak? (Hint: revisit the startup currency, the VM pays a compile to bytecode cost before its first instruction runs.)

Done when: the report exists, the naive and honest benchmarks disagree in some meaningful way (magnitude, stability, or even winner in early iterations), and you can explain the disagreement using the named lies. That explanation is the rung.

Pitfalls.
Reporting one number for a three currency question. "Engine A is 2x faster" without saying startup/warmup/peak is not a finding; it's a slogan.
Trusting a benchmark you didn't watch warm up. If you never plotted the time series, you don't know what phase you sampled. Summary statistics computed over an unexamined series launder bias into precision.
Letting the optimizer delete your benchmark. Any measured computation whose result is provably unused is a candidate for elimination. Sink everything.
Benchmarking monomorphic code to predict polymorphic production. The engine compiled a different program for your benchmark than it will for your users. Feed the real shape mix.
Averaging across lifecycle phases. A mean over interpreter iterations and optimized iterations describes neither.
Assuming steady state exists. Some benchmark/VM pairs oscillate or degrade indefinitely (the OOPSLA 2017 warmup study's core finding). Check, don't assume.
Comparing across machines, versions, or flags and attributing the difference to the code. Engine version bumps alone can move results; scope every claim.
Goodhart ing yourself. Once you start optimizing your program to improve the benchmark's number, verify the benchmark still tracks the user visible metric it was a proxy for. V8's own Octane retirement is the cautionary tale.
Extrapolating microbenchmark ratios to application speedups. A 3x win on an operation that is 2% of the profile is a 2% win, best case. Amdahl's law is undefeated.

Terms used.
AOT (ahead of time) compilation, translating a program to machine code before it ships/runs, with no runtime compilation.
JIT (just in time) compilation, compiling at runtime, using observed behavior to guide optimization.
Startup / warmup / peak throughput, the three cost currencies: time to first work, time from first work to stable performance, and the stable performance itself.
Steady state, the (hoped for) phase where hot code is fully optimized and per iteration performance is stable; not guaranteed to exist.
Profile guided optimization (PGO), AOT compilation informed by a profile recorded from an earlier run.
Dead code elimination (DCE), optimizer removal of computation whose result is never used; benchmark killer number 1.
Constant folding, computing constant expressions at compile time; benchmark killer number 2.
Result sinking / blackhole, forcing a benchmark result to be observable so DCE can't remove the work.
Monomorphic mirage, a microbenchmark whose single input shape produces monomorphic inline caches and thus faster compiled code than production's mixed shapes will ever see.
OSR (on stack replacement), swapping optimized code into a running loop; can produce differently optimized code than normal function entry.
Goodhart's law, when a measure becomes a target, it ceases to be a good measure; the fate of every long lived benchmark suite.
Macro/workload benchmark, a benchmark that exercises a realistic end to end workload rather than one isolated operation.

Going deeper.
Robert Nystrom, Crafting Interpreters, the closing chapters of Part III discuss performance and measurement for the bytecode VM you built; Nystrom's benchmarking commentary is a model of appropriately scoped claims.
Barrett, Bolz Tereick, Diekmann, Hughes, Tratt, "Virtual Machine Warmup Blows Hot and Cold" (OOPSLA 2017), the empirical demolition of the "warmup then steady state" assumption across major VMs; read it before you ever discard "warmup iterations" again.
Georges, Buytaert, Eeckhout, "Statistically Rigorous Java Performance Evaluation" (OOPSLA 2007), why point numbers mislead and how to report managed runtime performance with confidence intervals.
Aleksey Shipilëv, JMH (Java Microbenchmark Harness) and its sample suite, the JMH samples are an annotated museum of microbenchmark lies (DCE, folding, loop hoisting) and their defenses; the concepts transfer directly to JS even though the tool is Java's.
The V8 blog, "Retiring Octane" (2017), the engine team's own account of a benchmark suite becoming a Goodhart target, with examples of Octane tuned optimizations that didn't serve real pages.
V8 blog posts on Sparkplug, Maglev, and snapshots, primary sources on how the tier system and startup engineering respend the three currencies (continuity with lesson 7).
SICP, chapter 4, for the conceptual bookend: the metacircular evaluator is the maximally late bound end of the compilation timing dial this lesson closed.

Check yourself.
Name the three performance currencies and, for each, one deployment shape where it dominates the AOT vs JIT decision.
Explain the mechanism by which a JIT can beat AOT compiled code at peak throughput on a dynamic language, and name two structural taxes the JIT pays for that possibility.
A colleague's microbenchmark shows an operation running "faster than a single memory access could possibly be." Which two lies are the leading suspects, and what one change to the harness tests for each?
Why does running a biased microbenchmark for ten times longer not make it more truthful? Use the noise vs bias distinction.
Your benchmark feeds a function objects of one shape; production feeds it objects of six shapes. Using lesson 8's vocabulary, explain why the benchmark measures a different program than production runs.

Answers
Startup (time to first useful work), dominates CLI tools and serverless cold starts. Warmup (time to stable performance), dominates short lived batch jobs that may exit before the top tier engages. Peak throughput (stable optimized performance), dominates long running servers, where hours of runtime amortize any warmup cost.
The JIT optimizes against observed behavior: monomorphic inline caches let it compile property accesses as guard plus load, speculatively inline dynamic call sites with one observed target, and constant fold runtime configuration, all backed by deoptimization as a safety net, so it can be aggressive where AOT must be conservative for all possible inputs. Taxes: compilation and profiling consume runtime CPU; memory footprint grows with multiple code versions plus profiling metadata; and performance becomes less predictable (warmup cliffs, deopt storms, IC state sensitivity).
Dead code elimination (the work was deleted because its result was unused), test by sinking the result into an accumulator that is printed/consumed, and see if the number collapses to something physical. Constant folding (the inputs were compiler visible constants, so the answer was precomputed), test by sourcing inputs from state the compiler can't see through, e.g., initialized outside the measured region from runtime data.
Repetition shrinks the variance of the estimate, it averages out noise. But DCE, folding, monomorphic ICs, and OSR distortion are bias: the runtime is systematically executing a different program than production runs. Longer runs converge more tightly on the biased value, the wrong answer with better error bars.
With one shape, every inline cache at the function's property accesses goes and stays monomorphic, so the optimizing tier compiles shape check plus direct load fast paths. With six shapes, those sites go polymorphic or megamorphic, and the engine emits fundamentally different code, cascading checks or generic lookups, and may abandon some speculation entirely. The benchmark and production therefore execute different machine code for the same source; the benchmark's number describes code production will never run.

TL;DR.
AOT vs JIT is a dial over when compilation happens and what information it gets, traded across three currencies: startup, warmup, peak throughput.
Pick the strategy by your deployment's dominant currency: short lived becomes AOT/fast baseline; long running becomes JIT or PGO; memory or policy constrained becomes AOT.
JITs can beat AOT at peak by specializing to observed types, call targets, and configuration, paid for with runtime compile cost, memory, and unpredictability; AOT's counter virtue is determinism.
The middle is real: PGO, closed world native images, snapshots, and code caching all re spend the currencies.
Microbenchmarks lie by mechanism, not just noise: dead code elimination, constant folding, monomorphic IC mirage, mismeasured warmup, OSR distortion, environmental noise, and self measuring harnesses.
Bias does not average out, longer runs of a biased benchmark give the wrong answer with tighter error bars.
Honest method: name the currency, sink results, opaque inputs, production shaped data, plot the per iteration series before summarizing, fresh processes in randomized order, report distributions, verify with deopt/IC tracing, and scope every claim.
Steady state is an assumption, not a law, some VM/benchmark pairs never stabilize (OOPSLA 2017 warmup study).
When a benchmark becomes a target it stops measuring what you cared about, V8 retired its own Octane suite for exactly this.
Artifact: naive vs honest benchmark of your tree walker vs bytecode VM, time series plots, and a scoped one page report naming the lies the naive version told.


Part 15. Debug.

Compilers, Interpreters & JIT: Debugging at Staff Level.
A JIT bug is a machine changing its mind about your code while you watch, this is how you catch it in the act, name the cause, and decide whether to fix the engine's mind or just take the bet off the table.

Debugging in this domain is unlike almost anywhere else in the stack, because the thing executing your code is not your code, it's a speculative, self rewriting engine that runs the same function four different ways over its lifetime and can silently downgrade it back to slow at any moment. Your source didn't change; the machine's opinion of it did. The staff skill here is refusing to debug the source in isolation and instead making the engine narrate its own decisions, then reading that narration like a detective reads a timeline.

How this layer fails.

The failure modes here are specific and they rhyme with the rungs. Learn to recognize them by shape:
The deopt loop. A hot function optimizes, hits a guard failure, deoptimizes, gets hot again, re optimizes with the same doomed assumption, and repeats forever (rung 9). The symptom is a function that's slower than if you'd never optimized it, burning CPU on repeated compilation. This is the single most common serious JIT bug.
Silent megamorphism. A call site or property access sees too many hidden classes and the inline cache gives up, falling back to slow generic lookup (rung 8). Nothing errors, nothing deopts, the code is just quietly 5, 20 no slower at that site, and it stays that way. This is the quietest failure mode and the easiest to miss.
Shape forking. Two code paths build "the same" object but add properties in different orders, so instances end up with different hidden classes (rung 8). Every downstream site that touches those objects degrades toward polymorphic or megamorphic. The bug is at construction; the pain is everywhere the objects are read.
Type instability. A variable, field, or return value flips between types over time, sometimes a small integer, sometimes a double, sometimes undefined. It pollutes type feedback and triggers / deopts (rung 9). Often introduced by a rare input, a nullable field, or arithmetic that occasionally overflows integer range into floats.
Warmup masquerading as steady state. The code isn't broken, it's just being measured before optimization kicked in (rung 10). Common in short lived processes and in benchmarks. The "bug" is in the measurement, not the code, and chasing it in the code wastes days.
Optimizer surprises. Inlining, dead code elimination, or type specialization change behavior in ways that look impossible from the source, a benchmark that measures nothing because its result was eliminated, or timing that changes when you add an unrelated line that happens to break an inlining budget (rung 10). Rare, disorienting, and specific to optimizing tiers.

Notice what's not here: crashes and wrong answers are vanishingly rare. Engine correctness is extremely well tested. Nearly every bug you'll chase is a performance bug where the code is correct but the engine stopped being fast, which is why your instruments are traces and profilers, not a debugger with breakpoints.

The triage sequence.

The first fifteen minutes have an order, and the order matters because each step tells you whether the next step is even worth taking.
Confirm it's CPU, and confirm it's this layer. Profile first ( or the DevTools Performance panel). Before you say "JIT problem," rule out GC (heavy time in the GC bucket becomes this is an allocation problem, go to the garbage collection guide), I/O, and time spent in C++ builtins. A huge fraction of "the JIT is slow" reports are actually GC pressure or a hot native call. Why first: every downstream tool assumes you already know the hot function; picking the wrong suspect wastes the whole investigation.
Check the tier. Look at the profiler's optimized vs unoptimized breakdown for the hot function. If a hot function is living in the unoptimized bucket, that's your headline, it's either never getting promoted or it's deopt looping. Why second: it splits the problem cleanly in two. Unoptimized when it should be hot becomes deopt investigation. Optimized but still slow becomes shape/IC or algorithmic investigation.
Turn on and count. For the suspect function, run the realistic workload and cluster the deopt lines by function and reason. One deopt in warmup is healthy. A cluster of the same function deopting in steady state is your bug, and the reason string  is your lead into rung 8 or rung 9. Why third: it converts "slow" into a named mechanism with a bytecode offset, and the reason string dictates which specialized tool comes next.

Only after these three do you reach for bytecode dumps, IC traces, or deoptigate, those are precision instruments, useless until you know which function and which mechanism you're chasing.

Localizing the fault.

The core question is always: how do I cut the search space in half? This domain has several bisections that are much faster than reading code.
Bisect the JIT itself. Run the workload under. If it gets faster, the optimizer is the culprit, you're in a deopt loop or paying warmup for code that never reaches steady state, and you've just halved the problem to "the optimizing tier." If it gets slower, the optimizer was helping and your bug is elsewhere (megamorphism, algorithm, GC). This one flag routinely saves hours.
Bisect by tier, not by line. The tier breakdown in the profiler already partitions your time. Attack the biggest unoptimized hot function first; ignore optimized hot functions unless nothing else explains the time, because an optimized hot function is usually just doing necessary work.
Bisect the input distribution. JIT bugs are frequently triggered by a minority of inputs, the one request that carries a null field, the one array that mixes integers and floats. Split your workload's inputs in half and run each; the half that reproduces the deopt cluster contains the poisoning shape or type. This is how you find the rare input that's polluting type feedback for everything.
Bisect construction vs. consumption. For shape problems, the deopt fires where objects are read but the bug is where they're built. Localize by asking deoptigate which sites are megamorphic, then trace those object types back to every place they're constructed, the fork is in the constructor set, not the read site.
Minimal repro in d8. When you suspect a specific shape or deopt behavior, rebuild it in twenty lines in d8, away from the framework. If the isolated version doesn't reproduce, the trigger is an interaction with something you removed, which is itself a bisection result.

The hard bugs.

The deopt loop. The nightmare because it looks like the engine is trying to help. You corner it by pairing and and looking for the same function name alternating between the two streams. The reason string names the doomed assumption; the fix is to make that assumption stop failing, stabilize the type, fix the shape, or hoist the polymorphic operation out of the hot path. If the assumption genuinely can't hold (the function truly sees two types), sometimes the right move is to split the function so each copy is monomorphic, or to accept baseline and stop the loop with style resignation for that path. Engines cap re optimization attempts to escape the worst loops, but a function bouncing at the cap is still bleeding CPU.

Silent megamorphism. The heisenbug of quietness, no error, no deopt, no signal in any log unless you go looking. You corner it with deoptigate or, hunting specifically for sites that reached megamorphic state. The trap is that you'll only find it if you suspect it, so the tell is a hot site that's correct, never deopts, but is stubbornly slower than its arithmetic justifies. The fix is upstream: reduce the number of distinct shapes flowing through the site, usually by stabilizing how the objects are built.

Shape forking from property order. Classic and counterintuitive: two objects with identical properties can have different hidden classes purely because the properties were added in different orders (rung 8). The bug hides in constructors and conditional property assignment. You corner it with or deoptigate showing more hidden classes than you have logical object types. The fix is to always initialize every property, in a fixed order, in one place, so every instance walks the same transition chain.

Warmup vs steady state deception. Not a code bug at all, which is exactly why it eats days. The code is fine; you measured it during warmup. You corner it by explicitly separating the phases, warm the function to steady state (forcing optimization with the natives syntax harness if you need determinism), then measure, and compare against the cold number. If the two are wildly different and your production process is short lived, the "bug" is that steady state performance is irrelevant to your workload and you should optimize startup instead (rung 10).

The optimizer surprise. Rare and disorienting: behavior that changes with an edit that "can't matter." A benchmark reads as instant because the optimizer dead code eliminated its unused result; a function gets slower when you add a log line because the added code pushed it past an inlining budget. You corner these by making the result observable (so it can't be eliminated) and by checking to see whether an inlining decision flipped. The meta lesson: on optimizing tiers, "this line can't affect performance" is a hypothesis, not a fact.

False trails.

Symptoms in this domain that reliably send people at the wrong cause:
"It's slow, so the algorithm is bad." Often it's a correct O(n) algorithm running unoptimized because of a deopt loop. Check the tier before you rewrite the logic, you may be optimizing an algorithm that was never the problem.
"The benchmark says X is faster." The benchmark may be measuring warmup, or dead code eliminating the work, or running an artificially monomorphic loop that production polymorphism will destroy (rung 10). A microbenchmark measures the benchmark. Distrust any speed claim not made against realistic, polymorphic, steady state data.
"The deopt is here, so the bug is here." The deopt fires where a guard fails, where the object is read, but the shape was forked where it was built. Chasing the read site leads nowhere; the fix is at construction.
"Adding logging made it faster/slower, so my logging is the bottleneck." More likely you perturbed an inlining decision or changed the timing enough to cross a warmup boundary. The logging is a probe that disturbed the system, not the cause.
"GC time means I have a memory leak." Heavy GC in a JIT heavy workload is usually allocation rate, not a leak, too many short lived objects, often from a shape problem forcing megamorphic slow paths that allocate. Follow it to the garbage collection guide, but don't assume "leak."
"It's fast on my machine." Your dev inputs are cleaner and more monomorphic than production's. The shape distribution that triggers megamorphism only exists under real traffic. Reproduce with production shaped data or you'll conclude there's no bug.

When to stop debugging.

Root causing a JIT problem can consume an arbitrary amount of time, and a staff engineer knows that a firing incident is not a research project. The judgment call is mitigate first, understand later, but do it without destroying the evidence.

Stabilize when: the deopt loop or megamorphic site is actively burning production CPU, and you have a mechanical mitigation that doesn't require understanding the exact root cause. The fastest levers: roll back the deploy that introduced the regression (a deopt regression almost always traces to a specific change in how objects are built or typed); or, for a genuinely un optimizable path, take the JIT out of the equation for that workload rather than fighting it. Startup bound and short lived processes sometimes run better with optimization dialed down, if the numbers say so, ship that and move on.

Preserve evidence while you stabilize:
Capture the traces before you roll back. A / log and a profiler capture of the broken state are the whole case file. Once you roll back, the reproduction may be gone, take the capture first, roll back second.
Save the offending input. JIT bugs are input triggered; the request or dataset that poisons type feedback is the reproduction. Log and stash it before it scrolls away.
Diff against your healthy baseline. This is why you kept a baseline trace of the fast system (see the tools page's "setup that pays rent"). Root causing after the fact is a diff, "what deopts now that didn't before", and you can only diff if you saved the before.
Write down the timeline. Which deploy, which tier, which reason string, which input. A deopt investigation resumed a week later from a good timeline is an afternoon; resumed from memory it's a restart.

The line to hold: mitigation buys you the calm to root cause properly, but only if you preserved enough to reproduce. Roll back to stop the bleeding, keep the traces to finish the diagnosis, and never let "it's stable now" become "we never found out why."

See also.
Tools: the instrument panel, every diagnostic named here, in depth.
Concepts: the 10 rung ladder, the model these failures are failures of.
L09, Deoptimization and What Breaks It, the rung this playbook leans on hardest.
L08, Hidden Classes and Inline Caches, where shape and megamorphism bugs are born.
Profiling & Benchmarking, the general triage discipline behind step one.
Garbage Collection, where the trail leads when the hot bucket is GC, not code.


Part 16. Tools.

Compilers, Interpreters & JIT: Tools.
The instruments that let you watch a language engine think, turning "it got slow" into "TurboFan deoptimized this function 40 times because total kept flipping between Smi and double."

Everywhere else in this guide you reason about the pipeline from the outside: source becomes tokens, tokens become a tree, the tree becomes bytecode, bytecode gets watched and gambled on. This page is about prying the lid off a real engine, almost always V8 via Node or d8, and reading what it is actually doing to your code. The whole game is making an invisible, speculative, self modifying machine emit a running commentary you can act on.

A warning before you touch a single flag: most of these are internal V8 diagnostics, not a stable public API. Flag names drift between versions, output formats change, and the prefixed intrinsics are debugging hooks, not language features. Treat the capability as durable and the exact spelling as version specific, always confirm against the V8 version bundled with your Node build  rather than trusting a blog from three years ago.

The toolbox at a glance.

Core tools, deeply., reading Ignition's output.

What it is. V8 compiles every function to Ignition bytecode before anything runs it (rung 7). This flag dumps that bytecode: the register machine instructions, the constants table, and the feedback vector slots reserved for type feedback.

How a staff engineer actually uses it. Not to admire the disassembly, to falsify assumptions about what the engine sees. You think your hot loop is a clean integer add; the bytecode shows a property load and a call because you wrote and every iteration is a keyed access plus an inline cache slot. The tutorial reads bytecode to learn the ISA. You read it to confirm that the source you wrote and the work the engine does are the same shape, they frequently aren't, because desugaring, closures, and property access hide real instructions behind innocent syntax. Narrow it to one function; the full dump for a real module is unreadable.

One power move. Diff the bytecode of two spellings of the same logic, a for loop versus, a destructured parameter versus positional, before you argue about which is faster. The bytecode difference tells you whether there's any mechanism for a difference at all, which kills most "this is faster" folklore in ten seconds.

Its blind spot. Bytecode is the unoptimized tier. It tells you nothing about what TurboFan will do, inlining, dead code elimination, and type specialization all happen far downstream. A function with ugly bytecode may run beautifully once optimized, and a clean one may deoptimize forever. Bytecode is the floor, not the ceiling.

/, watching the bets get placed and lost.

What it is. The two most important flags in this whole domain. logs every time the engine promotes a function to an optimizing tier; logs every bailout, the function name, the bytecode offset, and a reason string like or.

How a staff engineer actually uses it. You don't read the stream top to bottom, you count and cluster. Pipe the output to a file, then look for the same function name appearing in both traces repeatedly. Optimized then deopted then optimized on the same function is the signature of a deopt loop (rung 9), which is worse than never optimizing at all. The reason string is the lead: points you at shape instability (rung 8); or points at type instability (a variable flipping between integer and float or string). You are turning a vague "slow" into a named cause with a bytecode offset you can map back to a source line.

One power move. Combine with a workload that runs the suspect path a few thousand times, then grep the log for the function name and tally the reasons. One deopt during warmup is normal and healthy, the engine should speculate and occasionally be wrong. Twenty deopts of the same function in steady state is a bug you can fix. The count is the whole signal; a single line is noise.

Its blind spot. It tells you a function deoptimized and gives a terse reason, but not which value violated the guard or where that value came from. says a shape guard failed; it won't say that the offending object was constructed in a different function that adds properties in a different order. You get the symptom's location, not the root cause's, that's the bridge you cross with and deoptigate.

and the intrinsics, interrogating one function.

What it is. This flag enables a set of prefixed runtime functions, V8 internals exposed to script for testing only. The ones that matter here let you ask whether a function is currently optimized and force the engine's hand so you can test deterministically instead of waiting for natural warmup.

How a staff engineer actually uses it. Natural warmup is nondeterministic, tiers promote on timers and counters you don't control, so a naive "call it a million times and measure" conflates warmup with steady state. The intrinsics let you stage the experiment: warm the function with representative inputs, ask V8 to optimize it on its next call, run it once more, then query its optimization status. If it's still optimized afterward, the shape you fed it is stable; if querying shows it fell back, you just reproduced a deopt on demand. Note that modern V8 requires you to prepare a function for optimization before forcing it, the exact intrinsic names and required ordering vary by V8 version, so confirm them against your build rather than copying an old snippet. The status result is a bitmask, not a boolean; decode it against your V8 version rather than assuming a value.

One power move. Wrap "warm it, force optimize it, run it, assert it's still optimized" into a tiny harness and run each candidate implementation through it. This converts "which is faster", a benchmark that lies (rung 10), into "which one stays optimized under realistic inputs," which is the property you actually want and which benchmarks routinely hide behind artificially monomorphic loops.

Its blind spot. These intrinsics change behavior by existing, forcing optimization is not what production does, and a function that survives forced optimization on your hand picked inputs can still go megamorphic in production when it meets the real distribution of shapes. The harness proves a function can be fast, not that it will be under production polymorphism., and deoptigate, the shape toolkit.

What it is. logs hidden class creation and transitions; logs inline cache state changes at each site (monomorphic becomes polymorphic becomes megamorphic). deoptigate is a community tool (by Thorsten Lorenz) that ingests these traces and renders them as an annotated, browsable view of your source, every site colored by its IC state and every deopt attributed to a line.

How a staff engineer actually uses it. The raw / output is a firehose, thousands of lines, useful only to grep for one known site. deoptigate is what you reach for when you don't yet know the site: it collapses the firehose into "these three property accesses went megamorphic and these two functions deopt," painted onto your actual code. You use it to answer rung 8 questions directly, is this object construction forking the hidden class tree? Is this polymorphic call site the one poisoning type feedback?, without reading a single line of raw trace.

One power move. Run deoptigate over a before/after of a targeted fix (e.g. initializing all object properties in the constructor in a fixed order, so every instance walks the same shape transition). A site flipping from red megamorphic to green monomorphic is proof the fix worked at the mechanism level, far stronger evidence than a benchmark delta, which could move for a dozen unrelated reasons.

Its blind spot. Shape and IC tooling shows you the engine's view, layouts, transitions, cache states. It cannot tell you whether the megamorphic site actually costs you anything. A megamorphic call in cold code that runs twice per request is invisible in production; the tool will still light it up red. Always cross check against a profiler before optimizing a scary looking IC state that isn't on a hot path.

and the DevTools Performance panel, where time actually goes.

What it is. writes a V8 tick log, statistical samples of what was executing, which renders into a report bucketed by tier (JavaScript, optimized vs. not, C++, GC). The Chrome DevTools Performance panel is the same idea with a flame chart and call tree, plus the ability to see interpreted vs optimized frames when you enable native frame attribution.

How a staff engineer actually uses it. This is the first tool, not the last, you profile before you trace, because tracing without a hot suspect is spelunking. The profiler answers "what's expensive"; the trace flags answer "why is this specific thing expensive." A staff move is reading the tier breakdown: heavy time in the "not optimized" bucket means functions that should be hot aren't getting promoted (a deopt loop, or a function too polymorphic to optimize); heavy time in GC means allocation pressure, which sends you to the garbage collection guide, not the JIT.

One power move. When profiling interpreted heavy code, enable native frame attribution so the profiler stops lumping all Ignition execution into one opaque block and instead attributes it to real function names. Without it, a tree walking heavy or warmup heavy profile looks like a single mysterious hot spot; with it, you see which functions never left the interpreter.

Its blind spot. A sampling profiler tells you where time goes, never why, it shows a function is hot but not that it's hot because it deoptimizes on every call. And it under samples very short, very frequent functions whose cost hides between samples. The profiler picks the suspect; the trace flags convict it.

d8 and the JIT off switches, controlled experiments.

What it is. d8 is V8's standalone developer shell, a bare REPL with every diagnostic flag and none of Node's runtime around it. disables the JIT entirely (interpreter only); keeps baseline compilation but disables the optimizing tiers.

How a staff engineer actually uses it. These are bisection tools for the engine itself. Flip: if your workload gets faster, the optimizer was hurting you, you're in a deopt loop or paying warmup cost for code that never reaches steady state (classic for short lived CLIs). Flip: if performance barely changes, the JIT was never the bottleneck and you're chasing the wrong layer entirely. d8 is where you reproduce a shape or deopt behavior in twenty lines, away from your framework, your allocator, and your I/O, the same instinct as a minimal repro for any bug.

One power move. Before spending a day on engine sympathy micro tuning, run the whole workload once under. If the number doesn't move much, the JIT is not your problem and architecture is, you just saved yourself a day of polishing a path that doesn't dominate (rung 10's central lesson).

Its blind spot. These switches measure the JIT's aggregate contribution to one workload, not the behavior of any single function, and they change global behavior, a run tells you nothing about which function would have optimized well. They answer "does the JIT matter here at all," a yes/no, and hand off everything finer to the trace flags.

Choosing under pressure.
"This endpoint got slow after a deploy." Profiler first ( or DevTools) to confirm it's CPU and locate the hot function. Then on that path, a new deopt cluster is the most common regression cause. Do not open bytecode or IC traces until the profiler has named a suspect.
"CPU is fine but this function is 10 no slower than it should be." Straight to / for that function. Slow but not CPU dominant usually means it's stuck unoptimized, either never getting hot or deopt looping. The reason string is your next move.
"I refactored my object model and everything regressed." deoptigate (backed by /). This is a shape problem by construction, you changed how objects are built, which changed their hidden class transitions and poisoned the inline caches downstream.
"Is the JIT even helping this workload?", then, as a two step bisection before any detailed tracing. For startup bound or short lived processes the honest answer is often "no," and that reframes the entire investigation away from engine sympathy.

Setup that pays rent.

The staff move is that the incident is not the time to start instrumenting, a JIT problem you can't reproduce with tracing on is a problem you can't fix. Configure the observability before you need it.
Keep a warmed, representative benchmark harness in the repo, not a microbenchmark (rung 10 explains why those lie), but a driver that runs the real hot path against realistic, polymorphic data long enough to reach steady state. Its value is that you can slap on it the instant a regression lands, instead of trying to reconstruct the conditions live.
Know your V8 version and pin it in the harness. Flag names and intrinsic signatures drift; a harness that documents the exact V8 it was validated against saves you an afternoon of "why does this flag do nothing now."
Wire a profiling entry point into the service, a way to capture a log or a DevTools trace from a running instance without redeploying. Reproducing a JIT regression often requires production's actual shape distribution, which your dev inputs won't have.
Save baseline traces of the healthy system. A / capture of the hot path when it's fast is worth more than any dashboard during an incident, deopt investigation is fundamentally a diff ("what deopts now that didn't before"), and you can't diff against a baseline you never took.
Add tier level counters to your metrics if the workload is JIT sensitive. Even a coarse "time in GC vs. optimized vs. unoptimized" signal, sampled periodically, turns "it feels slow" into a direction before you ever attach a debugger.

See also.
Tools' companion: the debugging playbook, how to run an actual JIT investigation with these instruments.
Concepts: the 10 rung ladder, the model everything here rests on.
Profiling & Benchmarking, the general discipline these engine specific tools specialize.
Garbage Collection, where you go when the profiler's hot bucket is GC, not code.
Memory Hierarchy & CPU Caches, why bytecode locality and shape stable layouts matter at the hardware level.


Part 17. Dictionary.

Compilers, Interpreters & JIT, Dictionary.

A.

abstract syntax tree (AST), A tree representation of a program's structure where each node is a language construct (an expression, a statement, a declaration) and irrelevant syntax like parentheses and semicolons has been discarded. It is what the parser produces and what later stages (interpreters, compilers) consume.

AOT (ahead of time compilation), Compiling source code fully to machine code before the program runs, as C, Rust, and Go do. You pay compile time once up front and get fast, predictable startup, but you cannot use runtime information (actual types seen, hot paths) to guide optimization.

associativity, The rule deciding how operators of the same precedence group: left associative means parses as; right associative means parses as. Parsers must encode this, typically in how they recurse.

B.

bailout, The act of abandoning optimized machine code at runtime because an assumption it was built on turned out false, falling back to slower but always correct code (interpreter or baseline tier). Often used interchangeably with deoptimization.

baseline compiler, A compiler tier that translates bytecode to machine code quickly with little or no optimization, just to remove interpreter dispatch overhead. V8's Sparkplug is one: it compiles fast, produces mediocre code, and buys time for the profiler to gather data.

BNF (Backus, Naur Form), A notation for writing grammars: each rule names a construct and lists the forms it can take, e.g. Language specs and Crafting Interpreters both use variants of it to define syntax precisely.

bytecode, A compact, portable instruction set for a virtual machine rather than a real CPU, e.g., ADD. Compiling an AST to bytecode makes interpretation much faster than walking the tree, because each instruction is a small integer dispatched in a tight loop.

C.

closure, A function bundled together with the environment it was defined in, so it can still access variables from enclosing scopes after those scopes have returned. Implementing closures correctly is one of the classic hurdles in writing an interpreter.

compiler, A program that translates source code from one language into another (usually a lower level one, like machine code or bytecode) without executing it. The output is run later; contrast with an interpreter, which executes directly.

constants table, A per function array holding the literal values (numbers, strings) that its bytecode refers to by index, so instructions stay small: means "push the third entry of this function's constants table."

D.

dead code elimination, An optimization that removes code whose result is never used or that can never execute. JITs do this aggressively after inlining, because inlining often exposes branches that are provably never taken for the types actually seen.

deopt loop, A pathological cycle where the JIT optimizes a function, an assumption fails, it deoptimizes, gets hot again, re optimizes with the same doomed assumption, and repeats. The result is worse than never optimizing; engines cap re optimization attempts to escape it.

deoptimization, Throwing away speculatively optimized machine code and transferring execution (mid function if needed) back to the interpreter or baseline tier, reconstructing its expected state. It happens when a guard fails, e.g. a value shows up with a type the optimizer bet against.

dispatch loop, The core of a bytecode interpreter: read the next instruction, branch to the code that handles it, repeat. Its overhead (fetch, decode, branch misprediction) is the main cost interpreters pay per instruction, and the main thing baseline compilation removes.

E.

environment, The runtime data structure mapping variable names to their current values. In a tree walking interpreter it is typically a chain of dictionaries, one per active scope, with lookups walking outward.

eval/apply, The mutually recursive core of a Lisp style interpreter, as presented in SICP's metacircular evaluator: eval evaluates an expression in an environment; when the expression is a function call, it calls apply, which binds arguments in a new environment and calls eval on the body.

G.

grammar, The formal set of rules defining which sequences of tokens form valid programs in a language, and what structure they have. The parser is essentially an executable form of the grammar.

H.

hidden class (shape/map), An internal descriptor a JS engine attaches to objects recording which properties they have and at what memory offsets, so objects created the same way share one layout. V8 calls them maps, others say shapes; they are what makes property access on dynamic objects fast enough to compile like struct field access.

hot function, A function the runtime's profiler has observed executing often enough (by call count or loop iterations) to be worth the cost of optimizing compilation. "Hot" is the trigger for promotion up the JIT tiers.

I.

Ignition, V8's bytecode interpreter, the first execution tier. It compiles JS to compact bytecode, executes it, and collects the type feedback that later tiers rely on.

inline cache, A per call site or per property access site cache remembering which hidden class(es) were seen there and the precomputed lookup result (e.g. the property's offset). If the same shape shows up again, the common case, the operation skips the full lookup.

inlining, Replacing a function call with a copy of the callee's body. It removes call overhead but, more importantly, lets the optimizer see across the call boundary and specialize the combined code; it is the enabling optimization for most others.

interpreter, A program that executes source code (or an intermediate form of it) directly, producing the program's effects as it reads it, rather than translating it to machine code first.

J.

JIT (just in time compilation), Compiling code to machine code at runtime, while the program executes, guided by what the runtime has actually observed. It trades startup work and memory for the ability to optimize using real type and hotness information that AOT compilers never see.

L.

lazy parsing, Skipping the full parse of function bodies at load time (doing only a cheap "pre parse" to find their boundaries and check for hard errors), then parsing them properly only when first called. V8 does this because most functions on a page never run.

lexeme, The actual slice of source text that a token corresponds to, for a number token, the characters; for an identifier token, the characters count.

lexer, The first stage of a language pipeline (also called scanner or tokenizer): it reads raw characters and groups them into tokens, discarding whitespace and comments. It turns into something like.

M.

Maglev, V8's mid tier optimizing compiler, added between Sparkplug and TurboFan. It uses type feedback to generate genuinely optimized code, but with much less compile time effort than TurboFan, a middle point on the compile cost vs code quality curve.

maximal munch, The lexing rule that when multiple tokens could match, the lexer takes the longest one: is one token, not then; forever is an identifier, not the keyword for followed by ever.

megamorphic, Describes a call site or property access that has seen so many different hidden classes (typically more than 4 or so) that the inline cache gives up on caching specific shapes and falls back to a slow generic lookup. Megamorphic sites resist optimization and are a classic hidden performance cliff.

metacircular evaluator, An interpreter for a language written in that same language, as in SICP chapter 4's Scheme in Scheme. Its value is pedagogical: with parsing and data representation inherited from the host, the eval/apply core of interpretation stands out in a few dozen lines.

microbenchmark, A tiny benchmark measuring one operation in isolation, in a loop. On JITed runtimes they routinely lie: the loop may measure warmup instead of steady state, the optimizer may dead code eliminate work whose result is unused, and a monomorphic toy loop hides the polymorphism real code would have.

monomorphic, Describes a site that has only ever seen one hidden class or one function type. This is the best case for inline caches and the JIT: the operation compiles down to a cheap guard plus a direct load or call.

O.

on stack replacement (OSR), Swapping a function's executing code for a different tier's version while it is running, mid loop, without returning first. It is how a long running hot loop gets optimized code before the function exits, and (in reverse) how deoptimization drops back into the interpreter mid function.

operator precedence, The ranking that determines which operators bind tighter: is because outranks. In a recursive descent parser, precedence is encoded as one grammar rule (and one function) per level.

optimizing compiler, A JIT tier that spends real compile time producing fast machine code, using the type feedback gathered by earlier tiers to specialize and speculate. TurboFan is V8's; its code is fast precisely because it embeds assumptions that may later force deoptimization.

P.

parser, The stage that consumes the lexer's token stream and builds a structured representation (usually an AST) according to the grammar, reporting syntax errors when the tokens don't fit any rule.

polymorphic, Describes a site that has seen a small number (2, 4ish) of different hidden classes. Inline caches handle it with a short chain of shape checks, slower than monomorphic, still far better than megamorphic.

profiling, Runtime measurement of where execution time goes, which functions are called how often, which loops iterate most. In a JIT runtime, lightweight built in profiling (counters in the interpreter) decides which code is hot enough to promote to a higher tier.

R.

recursive descent, A parsing technique where each grammar rule becomes a function that consumes tokens and calls the functions for its sub rules; the call stack mirrors the tree being built. Hand written, easy to debug, gives good error messages, and is what most production parsers (including V8's) actually use.

register machine, A VM design whose instructions name explicit (virtual) registers for operands. Fewer instructions than a stack machine per operation, each instruction larger; Lua's VM and V8's Ignition are register machines.

S.

scope chain, The nesting of environments from innermost scope outward to global; resolving a variable means walking this chain until a binding is found. It is the runtime shadow of the source code's lexical nesting.

shape transition, The move an object makes from one hidden class to another when a property is added (or its layout otherwise changes). Objects that gain the same properties in the same order walk the same transition chain and end up sharing a shape; adding properties in differing orders forks the chain and hurts inline caches.

source code, The human written text of a program, the input to the whole pipeline. Everything downstream, tokens, AST, bytecode, machine code, is a progressively more machine convenient encoding of what it says.

Sparkplug, V8's baseline compiler: it translates Ignition bytecode to machine code in a single linear pass with essentially no optimization, purely to eliminate interpreter dispatch overhead cheaply.

speculative optimization, Compiling code under assumptions the runtime has observed but cannot prove, "this variable is always a small integer," "this call always hits this function", guarded by cheap runtime checks. When a guard fails, the code deoptimizes; the bet is that the fast path pays for the occasional bailout.

stack machine, A VM design where instructions push and pop an operand stack: to add. Simple to generate code for and to implement (the JVM, CPython, and Crafting Interpreters' clox all use it), at the cost of more instructions than a register machine.

steady state, The performance regime a JITed program reaches after warmup: hot code is optimized, caches are populated, and per operation timings stabilize. Benchmarks of long running services should measure this; benchmarks of CLIs and page loads arguably should not.

syntax error, An error where the token stream doesn't match the grammar, the parser cannot make sense of the structure, as opposed to a runtime error in a program that parsed fine. Good parsers recover and keep going so they can report several syntax errors in one pass.

T.

tiered execution, Running code through a ladder of execution engines, interpreter first, then progressively more aggressive compilers, promoting code up tiers as it proves hot. Each tier trades more compile time for faster output; the tiering means you only pay expensive compilation for code that earns it.

token, One atomic unit of the language as classified by the lexer: a kind (NUMBER, IDENTIFIER, PLUS.) plus its lexeme and usually a source position. Tokens are the vocabulary the parser reads.

tree walking interpreter, An interpreter that executes a program by recursively walking its AST, evaluating each node directly (jlox in Crafting Interpreters). Simplest possible design and great for learning, but slow: every operation pays pointer chasing and dynamic dispatch overhead.

TurboFan, V8's top tier optimizing compiler. It takes bytecode plus type feedback, builds an intermediate representation, and applies heavyweight optimizations (inlining, dead code elimination, type specialization) to produce the fastest code V8 makes, and the code most dependent on speculation holding.

type feedback, The record, gathered by lower tiers (largely via inline caches), of which types and shapes actually flowed through each operation. It is the raw material for speculative optimization: the optimizer specializes for what was seen, not for everything the language allows.

type instability, When a variable, property, or call site keeps seeing different types over time, a field that's sometimes a number and sometimes a string, an array that switches element kinds. It pollutes type feedback, degrades inline caches toward megamorphic, and triggers deoptimization.

V.

virtual machine, A software defined execution engine with its own instruction set (bytecode), stack or registers, and dispatch loop, a fake CPU designed for the language rather than the hardware. The JVM, CPython's VM, and clox are all virtual machines.

W.

warmup, The initial phase of a JITed program's life before optimization kicks in: code runs interpreted or baseline compiled, profiles accumulate, compilers run in the background. Performance during warmup is far below steady state, which is one of the main ways naive microbenchmarks mislead.
